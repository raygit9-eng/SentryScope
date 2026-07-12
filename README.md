🛡️ SentryScope

«Professional Security Assessment Tool for Authorized Testing»

SentryScope is a modern Python-based security assessment toolkit built for penetration testers, security professionals, and system administrators. It performs comprehensive reconnaissance and security analysis on systems you are explicitly authorized to test.

---

✨ Features

Category| Capabilities
🌍 Target Information| IP Address, Reverse DNS, WHOIS, ASN, ISP, Geolocation
📡 DNS Enumeration| A, AAAA, MX, TXT, NS, CNAME, SOA
🌐 HTTP Analysis| Headers, Cookies, Redirects, HTTP Methods, Technology Detection
🔒 SSL/TLS| Certificate Details, Expiration, TLS Versions, Cipher Information
🚪 Port Scanning| Fast Scan, Full Scan, Service Detection, Version Detection, Optional OS Detection
🛡️ Security Audit| Security Headers, HSTS, CSP, Clickjacking Protection, Referrer Policy
⚡ Performance| DNS Time, TLS Handshake, Response Time, Page Size
📊 Reporting| HTML, JSON, TXT Reports with Security Summary
📜 History| Stores Previous Scan Results

---

📂 Project Structure

Directory| Purpose
"core/"| Scan engine and report generation
"modules/"| Individual scanning modules
"utils/"| Helper utilities and validation
"reports/"| Generated reports
"tests/"| Unit tests
"assets/"| Logos and static resources

---

💻 Requirements

Requirement| Version
Python| 3.11+
Nmap| Latest Stable
Operating System| Linux, macOS, Windows

---

🚀 Quick Start

git clone https://github.com/yourusername/SentryScope.git
cd SentryScope
pip install -r requirements.txt
python main.py

---

📄 Output Formats

Format| Supported
HTML| ✅
JSON| ✅
TXT| ✅

---

⚖️ Legal Notice

SentryScope is intended exclusively for authorized security assessments.

The project does not include:

Offensive Capability| Included
Exploitation Modules| ❌
Payload Generation| ❌
Privilege Escalation| ❌
Credential Attacks| ❌
Evasion Techniques| ❌

Always obtain explicit authorization before scanning any target.

---

🛠️ Technology Stack

Technology| Usage
Python| Core application
Rich| Terminal interface
Nmap| Network discovery
Requests| HTTP communication
dnspython| DNS analysis
python-whois| WHOIS lookups
OpenSSL| SSL/TLS inspection

---

⭐ Current Status

Feature| Status
Core Engine| ✅ Stable
Reporting| ✅ Stable
CLI Interface| ✅ Stable
Unit Tests| ✅ Available
Plugin System| 🚧 Planned
License System| 🚧 Planned
Automatic Updates| 🚧 Planned

---

Built for defenders. Designed for professionals. Used with authorization.
