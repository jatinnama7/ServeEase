# 🌐 ServeEase

> **AI-Enhanced Multi-Tenant Web Hosting Platform** <br>
> Seamlessly host static & dynamic websites with built-in **AI-powered SEO optimization**, **high availability**, and **enterprise-grade security**.

<br>

<p align="center">
  <img src="https://img.shields.io/badge/OS-RHEL%209-red?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/WebServer-Apache-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/LoadBalancer-HAProxy-yellowgreen?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Database-MariaDB-blueviolet?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/AI-Transformers-orange?style=for-the-badge"/>
</p>

---

## ✨ Features

* ⚡ **High Availability** – HAProxy load-balancing across multiple web servers.
* 🌍 **Multi-Tenant Hosting** – Host multiple websites under one platform.
* 📂 **ZIP Uploads** – Users upload and deploy sites instantly.
* 🤖 **AI-Powered SEO** – Generates & injects SEO meta-descriptions automatically.
* 🛡 **Enterprise Security** – SELinux, Firewalld, SSL certificates.
* 💾 **Database Ready** – Auto-provisions MariaDB when schema is provided.
* 🔄 **Self-Healing** – Cron/systemd scripts auto-restart failed services.

---

## 🏗️ Architecture

<p align="center">
  <img src="https://img.icons8.com/fluency/96/server.png" width="70"/>
  <img src="https://img.icons8.com/fluency/96/database.png" width="70"/>
</p>

```mermaid
flowchart TD
    User[User Browser] --> LB[HAProxy Load Balancer]
    LB --> Web1[Apache Web Server 1]
    LB --> Web2[Apache Web Server 2]
    Web1 --> AI[AI SEO Optimizer]
    Web2 --> AI
    Web1 --> DB[(MariaDB)]
    Web2 --> DB


```

---

## 🚀 How It Works

1️⃣ User uploads a **ZIP file** with their website.
2️⃣ **Provisioning script** unpacks it into `/var/www/sites/<sitename>/`.
3️⃣ If `db_schema.sql` exists → a database & user are auto-created.
4️⃣ **AI script** extracts text → generates SEO meta-description → injects into HTML `<head>`.
5️⃣ Apache reloads → site goes live at `http://<LB-IP>/<sitename>/`.

---

<details>
<summary>📂 Example Directory Structure</summary>

```
/var/www/sites/
 ├── siteA/
 │    ├── index.html
 │    ├── styles.css
 │    ├── db_config.php (auto-generated if DB needed)
 │    └── README.md (AI summary)
 ├── siteB/
 └── siteC/
```

</details>

---

## 🧠 AI SEO Injection Example

```html
<head>
  <title>My Blog</title>
  <meta name="description" content="AI-generated: A personal blog sharing thoughts, stories, and tutorials on technology and innovation.">
</head>
```

---

## 🔐 Security Highlights

* 🔒 SELinux in enforcing mode
* 🚧 FirewallD (only HTTP/HTTPS open)
* ✅ Automated SSL via Let’s Encrypt
* ♻️ Health-check cron jobs for auto-restart

---

## 🛠 Tech Stack

| Layer         | Technology Used                     |
| ------------- | ----------------------------------- |
| OS            | RHEL 9                              |
| Load Balancer | HAProxy                             |
| Web Tier      | Apache HTTPD                        |
| Database      | MariaDB                             |
| AI Component  | Python, Transformers, BeautifulSoup |
| Security      | SELinux, FirewallD, SSL             |

---

## 📌 Future Enhancements

* 🐳 Containerized app hosting (Podman with Dockerfile uploads)
* ⚙️ Automated DB provisioning through the frontend form
* 📊 Monitoring dashboard (Grafana + Prometheus)

---

<p align="center">
  <b>🚀 ServeEase makes hosting as easy as uploading a ZIP!</b>
</p>

---

