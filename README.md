🛡️ SafeLine WAF Home Lab (DVWA + Kali Linux)
📌 Overview
This project demonstrates how a Web Application Firewall (WAF) protects a vulnerable web application from real-world attacks.
In this lab, I deployed DVWA (Damn Vulnerable Web Application) on an Ubuntu server, launched attacks from Kali Linux, and secured the application using SafeLine WAF.
________________________________________
🎯 Objectives
•	Deploy a vulnerable web application (DVWA)
•	Perform SQL Injection attacks
•	Configure SafeLine WAF as a reverse proxy
•	Analyze and block malicious traffic
•	Understand real-world web security concepts
________________________________________
🏗️ Lab Architecture
Kali Linux (Attacker)
        ↓
SafeLine WAF (Defense Layer)
        ↓
DVWA (Ubuntu Server - Target)
📌 (Optional: You can replace this with a diagram from draw.io later)
________________________________________
⚙️ Technologies Used
•	Kali Linux
•	Ubuntu Server
•	DVWA
•	SafeLine WAF
•	Apache (Web Server)
•	MySQL (Database)
•	PHP
________________________________________
🚀 Setup Summary
•	Installed and configured LAMP stack (Apache, MySQL, PHP)
•	Deployed DVWA on Ubuntu (Port 8080)
•	Configured database and users
•	Installed SafeLine WAF
•	Set up WAF as reverse proxy
•	Enabled HTTPS using self-signed certificate
________________________________________
📸 Screenshots
🔹 DVWA Setup
<img width="1208" height="1130" alt="image" src="https://github.com/user-attachments/assets/afc59595-1967-4474-a7ee-5bd60ea850ec" />

 ![DVWA Setup](screenshots/dvwa-setup.png)
________________________________________
🔹 SQL Injection Attack (Without WAF)
<img width="1150" height="1042" alt="image" src="https://github.com/user-attachments/assets/6f90bb68-2eb2-4a55-96e7-8a818dc17250" />
<img width="1600" height="1373" alt="image" src="https://github.com/user-attachments/assets/bbc9aa8a-a83d-4ab5-9af5-8a49e764d376" />


 ![SQL Injection Success](screenshots/sql-injection-success.png)
________________________________________
🔹 WAF Blocking Attack
<img width="1165" height="1126" alt="image" src="https://github.com/user-attachments/assets/010d459b-6f4f-4a60-9d06-d1fb57b0321d" />

 ![WAF Block](screenshots/waf-block.png)
________________________________________
🔹 WAF Logs / Dashboard
 <img width="1272" height="1200" alt="image" src="https://github.com/user-attachments/assets/9e6369ca-dd59-447a-b526-14d5d21839c8" />

![WAF Logs](screenshots/waf-logs.png)
________________________________________
💥 Attack Demonstration
SQL Injection Payload Used:
admin' OR 1=1; --
Results:
•	❌ Without WAF: Login bypass successful
•	✅ With WAF: Request blocked
________________________________________
🛡️ WAF Protection Features
•	SQL Injection Detection & Blocking
•	HTTP Flood / DoS Protection
•	Custom IP Blocking Rules
•	Reverse Proxy Security Layer
•	HTTPS Encryption Support
________________________________________
📊 Key Learnings
•	How Web Application Firewalls work in real environments
•	Importance of securing web applications
•	Understanding SQL Injection attacks
•	Implementing defense-in-depth strategy
•	Monitoring and analyzing attack logs
________________________________________
🔥 Future Improvements
•	Add XSS attack testing
•	Implement brute force protection
•	Integrate with SIEM tools
•	Deploy additional vulnerable apps (e.g., OWASP Juice Shop)
________________________________________
📁 Project Structure
safeline-waf-homelab/
│
├── README.md
├── screenshots/
│   ├── dvwa-setup.png
│   ├── sql-injection-success.png
│   ├── waf-block.png
│   └── waf-logs.png
└── docs/
    ├── setup-guide.md
    └── attack-demo.md
________________________________________
🙌 Author
Golam Tanvir Rahman
________________________________________
⭐ If you found this project useful
Give it a star ⭐ on GitHub!

