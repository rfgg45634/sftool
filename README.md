# 🔍 Login Security Tester

> 一个基于 Python 开发的 Web 登录安全测试辅助工具

用于授权环境下的登录接口安全评估，通过多线程任务调度、HTTP 会话管理、响应差异分析等技术，辅助检测系统弱口令风险。

⚠️ **本项目仅用于合法授权的安全测试、漏洞验证和安全研究，禁止用于未经授权的目标。**

---

## ✨ Features

| 功能 | 描述 |
| :--- | :--- |
| 🚀 多线程测试 | 支持自定义线程数量，提高字典检测效率 |
| 🌐 Session 管理 | 基于 requests.Session，自动维护 Cookie |
| 📊 响应分析 | 对比状态码、响应长度、页面内容判断异常 |
| 💾 异步保存 | 独立写入线程，减少 IO 对测试影响 |
| 🔤 编码识别 | 自动识别字典文件编码 |
| ⚙️ 灵活配置 | 支持命令行参数和 JSON 配置文件 |

---

# 📦 Installation

## 环境要求


Python >= 3.9


## 安装依赖

```bash
pip install requests charset-normalizer
🚀 Quick Start
命令行模式
python main.py \
-u http://example.com/login \
-i password.txt \
-o result.txt \
-th 10

参数：

参数	说明
-u	登录接口地址
-i	字典文件
-o	输出文件
-t	请求超时时间
-th	工作线程数量
-c	JSON配置文件
⚙️ Configuration

支持 JSON 配置运行。

示例：

{
    "passwd": {
        "url": "http://example.com/login",
        "input": "password.txt",
        "output": "result.txt",
        "timeout": 5,
        "thread": 10
    }
}

运行：

python main.py -c config.json
📂 Project Structure
Login-Security-Tester
│
├── main.py              # 主程序
├── config.json           # 配置文件
├── password.txt          # 测试字典
├── result.txt            # 输出结果
└── README.md
🔄 Workflow
             密码字典
                 |
                 v
        +----------------+
        | 读取字典文件    |
        +----------------+
                 |
                 v
        +----------------+
        | 获取基准响应    |
        +----------------+
                 |
                 v
        +----------------+
        | 创建任务队列    |
        +----------------+
                 |
                 v
        +----------------+
        | 多线程请求      |
        +----------------+
                 |
                 v
        +----------------+
        | 响应差异分析    |
        +----------------+
                 |
                 v
             输出结果
🧩 Technical Design
1. 多线程任务模型
             Main Thread

                 |
                 v

           Task Queue

        -----------------

        |       |       |

        v       v       v

     Worker  Worker  Worker

        |

        v

      HTTP Request

通过 Queue 管理任务分发：

主线程负责生成任务
Worker 线程负责执行请求
队列保证线程安全
2. Thread Local Session

使用：

threading.local()

实现线程隔离。

优势：

每个线程拥有独立 Session
避免 Cookie 冲突
提高请求稳定性
3. Response Difference Detection

程序首先发送基准请求：

username=admin
password=1

记录：

error_text

后续请求通过：

HTTP Status
+
Response Length
+
Response Content

进行差异判断。

📖 Example Output
[+] 检测编码:utf-8

[+] 加载数量:5000


1/5000

测试:123456

状态码:200

长度:1024

响应:
用户名或密码错误

异常结果：

------可能结果------

25/5000

测试:admin123

状态码:200

长度:2048

响应:
登录成功
🛡️ Security Statement

本工具不会：

❌ 绕过验证码
❌ 绕过认证机制
❌ 自动攻击目标系统
❌ 执行未经授权测试

适用场景：

✅ 企业内部安全检测
✅ 渗透测试授权任务
✅ Web 安全学习
✅ 靶场环境测试
✅ 登录安全评估
📝 Roadmap
Version 1.x

当前已实现：

 多线程任务调度
 Session 管理
 JSON 配置
 编码自动识别
 异步结果保存
 响应差异检测
Future

计划：

 自定义 POST/GET 参数
 Header 自定义
 Cookie 登录状态支持
 CSRF Token 自动处理
 动态成功规则
 响应相似度算法
 代理池支持
 Burp 数据导入
 Web 管理界面
🧰 Tech Stack
技术	用途
Python	核心开发
Requests	HTTP 请求
Threading	多线程
Queue	任务管理
Charset-Normalizer	编码检测
Argparse	参数解析
JSON	配置管理
🤝 Contribution

欢迎提交：

Issue
Feature Request
Pull Request
📄 License

MIT License

⭐ 如果这个项目对你的安全学习和研究有所帮助，欢迎 Star 支持持续更新。