# 🧪 test-your-proxy

A simple Python script to test a list of HTTP(S) proxies for connectivity, response speed, and basic functionality.

Whether you're scraping, automating tests, or just validating free proxy lists — this tool helps you identify **working** proxies from any raw list (e.g., from sites like `free-proxy-list.net`).

---

## 🔧 Features

- ✅ Tests HTTP & HTTPS proxy support
- ⚡ Measures proxy response time
- 🛑 Filters out unreachable or broken proxies
- 📂 Saves working proxies to a `.txt` file
- 🔁 Easy to integrate into scraping/automation pipelines

---

## 📦 Requirements

- Python 3.7+
- `requests` library

Install dependencies:

```bash
pip install requests
```
#### Usages:

Clone the repository

```bash

git clone https://github.com/IsaacTalb/test-your-proxy.git
cd test-your-proxy
```
Add your proxy list

Edit the script and paste your proxies into the proxy_list section, or load from a file if desired (future update).

#### Run the script:
```bash
python test_proxies.py

```
#### Check the results:

Working proxies are printed to console and optionally saved to working_proxies.txt.

### 🧪 Sample Output
```text
[✅] WORKING: 107.173.137.169:6423 ➜ Returned IP: 107.173.137.169
[❌] ERROR: 92.113.7.3:6729 ➜ ConnectTimeout
[❌] ERROR: 92.113.7.106:6832 ➜ ProxyError
```

###💡 Use Cases
Validating free proxy lists

Filtering good proxies for scraping tools

Learning about networking, HTTP, and automation

Safe and ethical development/testing environments

### ⚠️ Disclaimer
This tool is for educational and ethical testing purposes only. Do not use it to access unauthorized services, bypass regional restrictions, or engage in any form of abuse or scraping that violates terms of service.

Use proxies responsibly and legally.

📄 License
MIT License

### 🤝 Contributions
Pull requests and improvements welcome! If you want to add support for SOCKS proxies, threaded testing, or file input — feel free to contribute. You can also add more proxy ip as well. 

---

### 🔍 Suggested Repo Description

> ⚡ Quickly test large lists of free HTTP(S) proxies to find working ones. Built in Python, ideal for scraping, automation, and educational projects.

---