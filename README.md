# DVWA + SafeLine WAF Security Lab

## 📖 Project Overview
This project demonstrates how a **Web Application Firewall (SafeLine)** can be deployed in front of a deliberately vulnerable web application (**DVWA**) using a **reverse proxy architecture**.

All incoming user traffic is routed through **SafeLine (HTTPS :443)**, where requests are inspected and malicious payloads are blocked **before reaching** the DVWA backend hosted on **Apache (port 8080)**.

---

## 🧱 Architecture

```
Attacker / User (Kali Linux)
        |
        | HTTPS (443)
        v
   SafeLine WAF
        |
        | HTTP (8080)
        v
   DVWA (Apache Backend)
```

- Users only access SafeLine  
- The DVWA backend is hidden from direct access  

---

## 🛠 Lab Environment

- **Hypervisor:** VirtualBox  
- **Attacker:** Kali Linux  
- **Target:** Ubuntu  
- **Application:** Damn Vulnerable Web Application (DVWA)  
- **Web Server:** Apache  
- **WAF:** SafeLine (Docker-based)

---

## 🌐 Network Configuration

- Host-only network for internal lab communication  
- NAT adapter for internet access  
- Only port **443** exposed externally  
- Backend application hosted on **port 8080**

---

## 🔐 WAF Deployment Details

- Apache serves DVWA internally on port **8080**
- SafeLine WAF runs as a reverse proxy on port **443**
- All incoming requests pass through the WAF for inspection
- Malicious traffic is blocked before reaching DVWA

---

## ⚔ Attacks Demonstrated

The following attacks were performed from the Kali attacker machine:

- SQL Injection
- Cross-Site Scripting (XSS)
- Command Injection

### ✅ Results
- Direct backend access allows exploitation
- When traffic is routed through SafeLine:
  - Attacks are detected
  - Requests are blocked
  - Events are logged in the WAF dashboard

---

## 🎯 Key Learnings

- HTTPS does **not** provide security by itself
- WAFs must be placed **inline** to be effective
- Reverse proxy architecture is critical for web defense
- Backend services must remain hidden
- Traffic flow determines security effectiveness

---

## 🎥 Video Demonstration

A recorded video demonstration is included showing:
- SafeLine deployed in front of DVWA
- Successful blocking of SQL injection attacks

📹 **Demo Video:**  
_https://youtu.be/NP-7vzjoFww_

---

## 📂 Repository Structure

```
dvwa-safeline-waf-lab/
├── README.md
├── DVWA_SafeLine_WAF_Lab.docx
├── apache-config/
│   └── dvwa.conf
└── screenshots/
```

---

## ✅ Conclusion

This project replicates a **real-world web security deployment** using SafeLine WAF to protect a vulnerable application.  
It demonstrates how proper architecture and traffic routing are essential for effective security.

---

## 👤 Author

**Parth Shethia**  
Cybersecurity Enthusiast
