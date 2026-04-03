
<img width="1646" height="646" alt="Screenshot_2025_05_24_013951_92ebf3b1a8" src="https://github.com/user-attachments/assets/fe5749d3-c647-4c11-94ee-19b75b0fcfd0" />

# 🤖 n8n Social Media Automation Workflow

> **Automatically find trending topics → research them → post to Facebook, LinkedIn & Twitter/X — all on autopilot.**

[![n8n](https://img.shields.io/badge/n8n-Workflow-orange?logo=n8n)](https://n8n.io)
[![AWS](https://img.shields.io/badge/Deploy-AWS-yellow?logo=amazonaws)](https://aws.amazon.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📖 Table of Contents

- [What This Does](#-what-this-does)
- [Workflow Architecture](#-workflow-architecture)
- [Prerequisites](#-prerequisites)
- [Quick Start (Local)](#-quick-start-local)
- [AWS Deployment Guide](#-aws-deployment-guide)
- [Node-by-Node Configuration](#-node-by-node-configuration)
- [Environment Variables](#-environment-variables)
- [Configuration Files](#-configuration-files)
- [Troubleshooting](#-troubleshooting)
- [FAQ](#-faq)

---

## 🚀 What This Does

This n8n workflow runs on a **schedule** and fully automates your social media content pipeline:

1. **Fetches Google Trends** — Finds what people are searching for right now
2. **Picks Top 2 Trending Topics** — Filters the most relevant ones
3. **Finds High-Volume Keywords** — Extracts SEO-friendly keywords using SerpAPI
4. **AI Chooses the Blog Topic** — ChatGPT (GPT-4) selects the best angle
5. **Deep Research via Perplexity** — Gathers facts, stats, and references
6. **Waits & Splits** — Adds a delay, then fans out to multiple platforms
7. **Posts to 3 Social Networks simultaneously:**
   - 📘 Facebook (via Graph API)
   - 💼 LinkedIn
   - 🐦 Twitter / X
8. **Logs to Google Sheets** — Records every post for tracking & analytics

---

## 🗺 Workflow Architecture

```
Schedule Trigger
      │
      ▼
[Find Trend]
  ├── Google Trends (SerpAPI)
  └── Extract 2 Most Trending Topics
      │
      ▼
[High Volume Keywords]
  └── Filter High-Search-Volume Keywords (JSON Transform)
      │
      ▼
[Choosing Blog Topic]
  └── ChatGPT / Claude — Picks Best Topic + Writes Social Copy
      │
      ▼
[Research]
  └── Perplexity API — Deep Research on Chosen Topic
      │
      ▼
[Wait Node] ── Adds delay to avoid rate limits
      │
      ▼
[Split Out] ── Fans out to 3 parallel branches
      │
  ┌───┼───┐
  ▼   ▼   ▼
 FB  LI   X
      │
      ▼
[Status Update]
  └── Google Sheets — Log all posts
```

---

## ✅ Prerequisites

Before you begin, make sure you have accounts and API keys for:

| Service | Purpose | Free Tier? |
|---|---|---|
| [n8n](https://n8n.io) | Workflow engine | ✅ Self-hosted free |
| [SerpAPI](https://serpapi.com) | Google Trends + Keywords | ✅ 100 searches/month |
| [OpenAI](https://platform.openai.com) | GPT-4 topic selection | Paid (cheap) |
| [Perplexity AI](https://www.perplexity.ai/api) | Research | Paid |
| [Facebook Graph API](https://developers.facebook.com) | FB posting | Free |
| [LinkedIn API](https://developer.linkedin.com) | LinkedIn posting | Free |
| [Twitter/X API](https://developer.twitter.com) | X posting | Free (Basic) |
| [Google Sheets API](https://console.cloud.google.com) | Logging | Free |

---

## ⚡ Quick Start (Local)

### Step 1 — Install n8n

```bash
# Using npm (recommended)
npm install -g n8n

# Or using Docker
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

### Step 2 — Start n8n

```bash
n8n start
# Open http://localhost:5678
```

### Step 3 — Import the Workflow

1. Download [`workflow.json`](./workflow.json) from this repo
2. In n8n UI → **Workflows** → **Import from File**
3. Select `workflow.json`

### Step 4 — Add Your Credentials

Go to **Settings → Credentials** and add:

- `SerpAPI Key`
- `OpenAI API Key`
- `Perplexity API Key`
- `Facebook Graph API Token`
- `LinkedIn OAuth2`
- `Twitter/X OAuth2`
- `Google Sheets OAuth2`

### Step 5 — Activate

Toggle the workflow **Active** — it will now run on the configured schedule!

---

## ☁️ AWS Deployment Guide

Deploy n8n on AWS so it runs 24/7 in the cloud.

### Architecture Overview

```
Internet → ALB (HTTPS) → EC2 (n8n) → RDS PostgreSQL
                                   → S3 (backups)
```

### Option A: EC2 (Simplest)

#### 1. Launch an EC2 Instance

```bash
# Recommended: t3.small or t3.medium
# AMI: Ubuntu 22.04 LTS
# Security Group: Open ports 22 (SSH), 80, 443, 5678
```

#### 2. SSH into your instance

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

#### 3. Install Node.js & n8n

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js 18
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install n8n globally
sudo npm install -g n8n

# Verify installation
n8n --version
```

#### 4. Set Environment Variables

```bash
# Create environment file
sudo nano /etc/n8n.env
```

Paste the contents of [`.env.example`](./.env.example) with your real values.

#### 5. Create a Systemd Service

```bash
sudo nano /etc/systemd/system/n8n.service
```

Paste this content:

```ini
[Unit]
Description=n8n workflow automation
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu
EnvironmentFile=/etc/n8n.env
ExecStart=/usr/bin/n8n start
Restart=on-failure
RestartSec=5
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=n8n

[Install]
WantedBy=multi-user.target
```

```bash
# Enable and start the service
sudo systemctl daemon-reload
sudo systemctl enable n8n
sudo systemctl start n8n
sudo systemctl status n8n
```

#### 6. Set Up NGINX Reverse Proxy (for HTTPS)

```bash
sudo apt install nginx certbot python3-certbot-nginx -y

sudo nano /etc/nginx/sites-available/n8n
```

Paste:

```nginx
server {
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:5678;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/n8n /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx

# Get SSL certificate (replace with your domain)
sudo certbot --nginx -d your-domain.com
```

### Option B: Docker on EC2 (Recommended for Production)

```bash
# Install Docker
sudo apt update
sudo apt install docker.io docker-compose -y
sudo usermod -aG docker ubuntu
newgrp docker

# Create project directory
mkdir ~/n8n-automation && cd ~/n8n-automation

# Copy docker-compose.yml from this repo
# Then start
docker-compose up -d
```

#### `docker-compose.yml` (included in this repo):

```yaml
version: '3.8'

services:
  n8n:
    image: n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=${N8N_USER}
      - N8N_BASIC_AUTH_PASSWORD=${N8N_PASSWORD}
      - N8N_HOST=${N8N_HOST}
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://${N8N_HOST}/
      - GENERIC_TIMEZONE=${TIMEZONE}
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=${POSTGRES_USER}
      - DB_POSTGRESDB_PASSWORD=${POSTGRES_PASSWORD}
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      - postgres

  postgres:
    image: postgres:15
    restart: always
    environment:
      - POSTGRES_DB=n8n
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  n8n_data:
  postgres_data:
```

### AWS Cost Estimate

| Resource | Type | Est. Monthly Cost |
|---|---|---|
| EC2 | t3.small | ~$15 |
| Storage | 20GB EBS | ~$2 |
| Data Transfer | Minimal | ~$1 |
| **Total** | | **~$18/month** |

---

## 🔧 Node-by-Node Configuration

### 1. Schedule Trigger
- **When:** Every day at 9:00 AM (configurable)
- **Settings:** Cron Expression — `0 9 * * *`
- Adjust to your preferred posting time

### 2. Google Trends (SerpAPI)
- **Method:** GET
- **URL:** `https://serpapi.com/search`
- **Params:**
  ```
  engine: google_trends
  q: technology,AI,business,health
  data_type: TIMESERIES
  api_key: YOUR_SERPAPI_KEY
  ```

### 3. 2 Most Trending (Code Node)
- Parses SerpAPI response
- Sorts by interest value
- Returns top 2 trending topics

### 4. High Volume Keywords (JSON Transform)
- Calls SerpAPI for keyword data
- Filters keywords with search volume > 1000
- Formats for AI prompt input

### 5. Choosing Topic (ChatGPT / Message Model)
- **Model:** `gpt-4` or `claude-3-sonnet`
- **System Prompt:**
  ```
  You are a social media content strategist.
  Given trending topics and keywords, choose the BEST topic 
  for a social media post and write platform-specific content 
  for Facebook, LinkedIn, and Twitter/X.
  Return JSON with keys: topic, facebook_post, linkedin_post, twitter_post
  ```

### 6. Research Topic — Perplexity
- **Method:** POST
- **URL:** `https://api.perplexity.ai/chat/completions`
- **Headers:** `Authorization: Bearer YOUR_PERPLEXITY_KEY`
- **Body:**
  ```json
  {
    "model": "llama-3.1-sonar-large-128k-online",
    "messages": [{"role": "user", "content": "Research this topic: {{topic}}"}]
  }
  ```

### 7. Wait Node
- **Duration:** 30 seconds
- Prevents API rate limit errors

### 8. Split Out
- Splits the single item into 3 parallel execution branches (one per platform)

### 9. Facebook Graph API
- **Method:** POST
- **URL:** `https://graph.facebook.com/v18.0/YOUR_PAGE_ID/feed`
- **Body:** `{ "message": "{{facebook_post}}", "access_token": "YOUR_TOKEN" }`

### 10. LinkedIn
- Uses **LinkedIn OAuth2** credential
- **Operation:** Create Post
- **Visibility:** PUBLIC

### 11. X1 (Twitter/X)
- Uses **Twitter OAuth2** credential
- **Operation:** Create Tweet
- **Text:** `{{twitter_post}}`

### 12. Google Sheets2
- **Operation:** Append Row
- **Columns:** `Date | Topic | Facebook | LinkedIn | Twitter | Status`

---

## 🔐 Environment Variables

Create a `.env` file in your project root (never commit this to git!):

```env
# n8n Core
N8N_HOST=your-domain.com
N8N_USER=admin
N8N_PASSWORD=your-strong-password-here
TIMEZONE=Asia/Kolkata

# Database (for production)
POSTGRES_USER=n8n_user
POSTGRES_PASSWORD=your-db-password

# API Keys (set in n8n Credentials UI, not here)
# SERPAPI_KEY=...
# OPENAI_API_KEY=...
# PERPLEXITY_API_KEY=...
```

> ⚠️ **Security Note:** Never put social media tokens in `.env`. Always use n8n's built-in **Credentials** manager for OAuth tokens.

---

## 📁 Configuration Files

See:
- [`workflow.json`](./workflow.json) — Import this into n8n
- [`docker-compose.yml`](./docker-compose.yml) — Docker deployment
- [`.env.example`](./.env.example) — Environment variable template
- [`nginx.conf`](./nginx.conf) — NGINX reverse proxy config

---

## 🐛 Troubleshooting

| Problem | Solution |
|---|---|
| Facebook post fails (⚠️ red icon) | Token expired — regenerate Page Access Token in Meta Developer Console |
| Twitter/X fails (⚠️ red icon) | Re-authenticate OAuth2 in n8n Credentials |
| SerpAPI returns empty | Check your API quota at serpapi.com/dashboard |
| Perplexity timeout | Increase Wait node duration to 60s |
| n8n crashes on AWS | Check logs: `sudo journalctl -u n8n -f` |
| Posts duplicate | Enable "Deduplication" or add a Google Sheets check |

---

## ❓ FAQ

**Q: How often does it post?**
A: Default is once daily. Change the Schedule Trigger cron to post more often (e.g., `0 9,15,20 * * *` for 3x/day).

**Q: Can I add Instagram?**
A: Yes! Instagram posts through the Facebook Graph API. Add an Instagram node after the Split Out.

**Q: What if I don't want to use all 3 platforms?**
A: Just disable (not delete) the nodes you don't need.

**Q: Is SerpAPI free?**
A: 100 free searches/month. This workflow uses ~2 per run, so ~60 runs free per month.

**Q: How do I back up my workflows?**
A: In n8n UI → Settings → Export. Or set up automated S3 backups with a cron job on your EC2.

---

## 📄 License

MIT License — free to use, modify, and share.

---

## 🙌 Contributing

Pull requests welcome! For major changes, open an issue first.

---

*Built with ❤️ using [n8n](https://n8n.io) — the fair-code workflow automation platform*
