```c++
#include <iostream>
#include <string>
#include <fstream>
#include <cstdio>
#include <cstring>
#include <unistd.h>
#include <ctime>
#include <vector>
#include <algorithm>
#include <filesystem>

namespace fs = std::filesystem;
constexpr size_t MAX_PKT = 65520;

// ==================== [日志模块] ====================
#ifdef ENABLE_LOG
std::ofstream log_file;
#endif

void init_log() {
#ifdef ENABLE_LOG
    log_file.open("/tmp/git-lfs-transfer.log", std::ios::app);
    if (!log_file.is_open()) {
        fs::create_directories("/tmp");
        log_file.open("/tmp/git-lfs-transfer.log", std::ios::app);
    }
#endif
}

void log(const std::string& msg) {
#ifdef ENABLE_LOG
    if (!log_file.is_open()) return;
    std::time_t now = std::time(nullptr);
    char time_buf[20];
    std::strftime(time_buf, sizeof(time_buf), "%H:%M:%S", std::localtime(&now));
    log_file << "[" << time_buf << " PID=" << getpid() << "] " << msg << std::endl;
    log_file.flush();
#else
    (void)msg; // 防止编译器报 "unused parameter" 警告
#endif
}

// ==================== [Pkt-line 协议底层封装] ====================

// 移除行尾/行首的空白字符与换行符
void trim_line(std::string& s) {
    while (!s.empty() && (s.back() == '\n' || s.back() == '\r' || s.back() == ' '))
        s.pop_back();
    size_t start = s.find_first_not_of(" \r\n");
    if (start != std::string::npos && start > 0)
        s = s.substr(start);
}

void pkt_write(const std::string& str) {
    if (str.empty()) return;
    size_t total_len = str.length() + 4;
    char header[5];
    std::snprintf(header, sizeof(header), "%04zx", total_len);
    std::cout.write(header, 4);
    std::cout.write(str.data(), str.length());
    std::cout.flush();
}

void pkt_flush() { std::cout.write("0000", 4); std::cout.flush(); }
void pkt_delim() { std::cout.write("0001", 4); std::cout.flush(); }

// 读取一条 Pkt-line 数据块。返回负数表示错误/断开，0表示Flush，1表示Delim，大于1表示数据长度
int pkt_read(std::string& buf) {
    char header[5] = {0};
    if (std::fread(header, 1, 4, stdin) != 4) return -1;
    int len = static_cast<int>(strtol(header, nullptr, 16));
    if (len == 0) return 0;
    if (len == 1) { buf.clear(); return 1; }
    if (len < 4 || len > static_cast<int>(MAX_PKT + 4)) return -1;

    size_t data_len = len - 4;
    buf.resize(data_len);
    if (std::fread(buf.data(), 1, data_len, stdin) != data_len) return -1;
    return static_cast<int>(data_len);
}

// 辅助函数：连续读取输入直到收到 Flush(0) 或发生错误
bool consume_until_flush() {
    std::string line;
    while (true) {
        int n = pkt_read(line);
        if (n < 0) return false;
        if (n == 0) return true;
    }
}

// ==================== [Git LFS 基础设施] ====================

struct LfsObject { 
    std::string oid; 
    size_t size = 0; 
};

bool parse_object_line(const std::string& s, LfsObject& obj) {
    size_t space = s.find(' ');
    if (space == std::string::npos || space < 40) return false;
    obj.oid = s.substr(0, space);
    try { 
        obj.size = std::stoull(s.substr(space + 1)); 
    } catch (...) { 
        return false; 
    }
    return true;
}

std::string get_lfs_object_path(const std::string& base_dir, const std::string& oid) {
    if (oid.length() < 4) return "";
    return base_dir + "/" + oid.substr(0, 2) + "/" + oid.substr(2, 2) + "/" + oid;
}

bool is_bare_repo(const std::string& repo_path) {
    std::error_code ec;
    if (repo_path.size() >= 4 && repo_path.compare(repo_path.size() - 4, 4, ".git") == 0) {
        if (fs::is_directory(repo_path, ec) && !fs::exists(repo_path + "/.git", ec)) {
            return true;
        }
    }
    return false;
}

// ==================== [业务逻辑拆分函数] ====================

// 处理握手协议
bool handle_handshake() {
    pkt_write("version=1\n"); 
    pkt_flush();
    
    std::string line;
    if (pkt_read(line) <= 0) {
        log("No version request");
        return false;
    }
    trim_line(line);
    if (line != "version 1" || !consume_until_flush()) {
        pkt_write("status 400\n"); 
        pkt_flush();
        return false;
    }
    pkt_write("status 200\n"); 
    pkt_flush();
    log("Handshake complete");
    return true;
}

// 处理锁命令 (list-lock / lock / unlock)
bool handle_lock_cmds(const std::string& cmd) {
    if (!consume_until_flush()) return false;
    if (cmd == "list-lock") { 
        pkt_write("status 200\n"); pkt_delim(); pkt_flush(); 
    } else if (cmd == "lock") { 
        pkt_write("status 201\n"); pkt_flush(); 
    } else { 
        pkt_write("status 200\n"); pkt_flush(); 
    }
    return true;
}

// 处理 batch 命令
bool handle_batch(const std::string& objects_dir) {
    std::string line;
    int n;
    // 1. 读取参数段 (以 Delim 结束)
    while (true) { 
        n = pkt_read(line); 
        if (n == 1) break; 
        if (n <= 0) return false; 
    }

    // 2. 读取 OID 对象列表 (以 Flush 结束)
    std::vector<LfsObject> objs;
    while (true) {
        n = pkt_read(line);
        if (n == 0) break;
        if (n <= 0) return false;
        if (n == 1) continue;
        trim_line(line);
        LfsObject o;
        if (parse_object_line(line, o)) objs.push_back(o);
    }

    // 3. 响应状态与查询结果
    pkt_write("status 200\n"); 
    pkt_write("hash-algo=sha256\n"); 
    pkt_delim();
    
    std::error_code ec;
    for (auto& o : objs) {
        std::string target_path = get_lfs_object_path(objects_dir, o.oid);
        std::string action = fs::exists(target_path, ec) ? "noop" : "upload";
        pkt_write(o.oid + " " + std::to_string(o.size) + " " + action + "\n");
    }
    pkt_flush();
    log("Batch response sent");
    return true;
}

// 处理 put-object 命令
bool handle_put_object(const std::string& cmd, const std::string& objects_dir) {
    std::string oid = cmd.substr(11); 
    trim_line(oid);
    size_t expected_size = 0;
    std::string line;
    int n;

    // 1. 读取头部参数直到 Delim
    while (true) {
        n = pkt_read(line);
        if (n == 1) break;
        if (n <= 0) return false;
        trim_line(line);
        if (line.rfind("size=", 0) == 0) {
            try { expected_size = std::stoull(line.substr(5)); } catch(...) {}
        }
    }

    std::string path = get_lfs_object_path(objects_dir, oid);
    log("put-object oid=" + oid + " size=" + std::to_string(expected_size) + " -> " + path);
    pkt_write("status 200\n"); 
    pkt_flush();

    // 2. 创建分级存储目录并写入二进制数据
    std::error_code ec;
    fs::create_directories(fs::path(path).parent_path(), ec);
    if (ec) {
        log("DIR CREATE FAIL: " + ec.message());
        pkt_write("status 500\n"); pkt_flush();
        consume_until_flush();
        return true;
    }

    std::ofstream ofs(path, std::ios::binary);
    if (!ofs) {
        log("FILE OPEN FAIL: " + path);
        pkt_write("status 500\n"); pkt_flush();
        consume_until_flush();
        return true;
    }

    size_t received = 0;
    while (true) {
        n = pkt_read(line);
        if (n == 0) break; // Flush 结束
        if (n < 0) return false;
        if (n == 1) continue;
        ofs.write(line.data(), line.size());
        received += line.size();
    }
    ofs.close();

    log("Stored object: " + path + " (" + std::to_string(received) + " bytes)");
    pkt_write("status 200\n"); pkt_delim(); pkt_flush();
    return true;
}

// ==================== [主程序控制流] ====================

int main(int argc, char** argv) {
    init_log();
    log("=== git-lfs-transfer STARTED ===");

    if (argc < 3) { 
        log("Usage incorrect"); 
        return 1; 
    }

    const std::string repo = argv[1];
    const std::string op = argv[2];
    log("repo=" + repo + ", op=" + op);

    // 1. 确定并创建 LFS 对象存储根目录
    std::string objects_dir = is_bare_repo(repo) ? repo + "/lfs/objects" : repo + "/.git/lfs/objects";
    log("Detected directory, objects dir: " + objects_dir);
    
    std::error_code ec;
    fs::create_directories(objects_dir, ec);

    // 2. 协议握手
    if (!handle_handshake()) return 1;

    // 3. 主命令循环分发
    bool running = true;
    try {
        std::string line;
        while (running) {
            int n = pkt_read(line);
            if (n < 0) { log("Connection closed"); break; }
            if (n == 0 || n == 1) continue;

            trim_line(line);
            std::string cmd = line;
            log("RECV command: " + cmd);

            if (cmd == "list-lock" || cmd == "lock" || cmd == "unlock") {
                if (!handle_lock_cmds(cmd)) break;
            } 
            else if (cmd == "batch") {
                if (!handle_batch(objects_dir)) break;
            } 
            else if (cmd.rfind("put-object ", 0) == 0) {
                if (!handle_put_object(cmd, objects_dir)) break;
            } 
            else if (cmd.rfind("verify-object ", 0) == 0) {
                if (!consume_until_flush()) break;
                log("verify-object " + cmd.substr(14));
                pkt_write("status 200\n"); pkt_flush();
            } 
            else if (cmd == "quit") {
                if (!consume_until_flush()) break;
                pkt_write("status 200\n"); pkt_flush();
                log("Received quit"); 
                running = false;
            } 
            else {
                log("Unknown cmd: " + cmd);
                if (!consume_until_flush()) break;
                pkt_write("status 200\n"); pkt_flush();
            }
        }
    } 
    catch (const std::exception& e) { log(std::string("EXCEPTION: ") + e.what()); return 1; }
    catch (...) { log("UNKNOWN EXCEPTION"); return 1; }

    log("=== git-lfs-transfer TERMINATED ===");
    return 0;
}
```