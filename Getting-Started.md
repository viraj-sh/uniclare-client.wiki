# Installation and Deployment Guide

This guide explains every available method for installing and running **uniclare-client**. Both beginners and advanced users can follow it easily.

---

## Overview

The client can be used in several ways:

1. [**Prebuilt Releases**](#prebuilt-releases) – Easiest option for **Windows**, **Linux**, **macOS**
2. [**Running From Source**](#running-from-source) – For developers and contributors
3. [**Build From Source**](#building-from-source) – For users who want to generate their **own distributable build**.
4. [**Docker Deployment**](#docker-deployment) – Portable, isolated, or production-like environments
5. [**One-Click Hosting (Render)**](#one-click-deployment-render) – Fast deployment without managing servers

[Releases](https://github.com/viraj-sh/uniclare-client/releases/latest) are be available for **Windows**, **Linux**, and **macOS**.

---

## 1. Prebuilt Releases

Prebuilt binaries let you run the client instantly without installing compilers, runtimes, or dependencies.

[![Windows (.exe)](https://img.shields.io/badge/Windows_\(.exe\)-x64-blue?style=flat-square)](https://github.com/viraj-sh/uniclare-client/releases/download/v1.2.0/uniclare-client-v1.2.0-win-x64.exe)
[![Linux (.tar.gz)](https://img.shields.io/badge/Linux-x86__64-orange?style=flat-square)](https://github.com/viraj-sh/uniclare-client/releases/download/v1.2.0/uniclare-client-v1.2.0-linux-x86__64)
[![macOS (.zip)](https://img.shields.io/badge/macOS-arm64-lightgrey?style=flat-square)](https://github.com/viraj-sh/uniclare-client/releases/download/v1.2.0/uniclare-client-v1.2.0-macos-arm64)


- **Windows (x64)** – `.exe` file
- **Linux (x86_64)** – script
- **macOS (arm64)** – script

<h4>Instructions per OS</h4>

<details>
  <summary><strong>Windows</strong></summary>
  <ul>
    <li>
      Download
      <a href="https://github.com/viraj-sh/uniclare-client/releases/latest">
        <code>uniclare-client-win-x64.exe</code>
      </a>
    </li>
    <li>Double-click to run</li>
    <li>If SmartScreen appears, choose <em>More Info → Run Anyway</em></li>
    <li>Client automatically starts the server and logs in the terminal</li>
  </ul>
</details>

<details>
  <summary><strong>Linux</strong></summary>
  <ul>
    <li>
      Download 
      <a href="https://github.com/viraj-sh/uniclare-client/releases/latest">
        <code>uniclare-client-linux-x86_64</code>
      </a>
    </li>
    <li>Make it executable and run:</li>
  </ul>

  <pre><code>chmod +x uniclare-client-linux-x86_64
./uniclare-client-linux-x86_64</code></pre>
</details>

<details>
  <summary><strong>macOS</strong></summary>
  <ul>
    <li>
      Download 
      <a href="https://github.com/viraj-sh/uniclare-client/releases/latest">
        <code>uniclare-client-macos-arm64</code>
      </a>
    </li>
    <li>
      If macOS blocks it, allow it in:<br>
      <strong>System Settings → Privacy &amp; Security → Allow Anyway</strong>
    </li>
    <li>Run it normally (double-click or from terminal):</li>
  </ul>

  <pre><code>chmod +x uniclare-client-macos-arm64
./uniclare-client-macos-arm64</code></pre>
</details>


---

## 2. Running From Source

For developers or contributors who want to modify the client.


```bash
git clone https://github.com/viraj-sh/uniclare-client
cd uniclare-client

python -m venv venv
venv\Scripts\activate   # Windows
source venv/bin/activate   # macOS/Linux

pip install --upgrade pip
pip install -r requirements/base.txt

python app.py   # use --debug for logs (default: --quiet)
```

---

## 3. Building From Source

For users who want to generate their **own distributable build** (same as the releases provided).

```bash
git clone https://github.com/viraj-sh/uniclare-client
cd uniclare-client

# Create virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS/Linux

# Install dependencies
pip install --upgrade pip
pip install -r requirements/dev.txt

# Build the client using the spec file
pyinstaller specs/win_x64.spec # for windows
pyinstaller specs/macos_arm64.spec # for macOS
pyinstaller specs/linux_x86_64.spec # for linux
# Final build output will appear in:
# dist/uniclare-client/
```

---

## 4. Docker Deployment

Run the client in a consistent environment on any OS.
<details>

<summary>1. Using Prebuilt Image (Docker Hub)</summary>

    docker pull virajsh/uniclare-client:latest
    docker run -p 8000:8000 virajsh/uniclare-client:latest


* Backend & frontend start automatically
* App available at **[http://localhost:8000](http://localhost:8000)**
</details>

<details>

<summary>2. Build the Image Yourself (From Source)</summary>

Clone the repository and build locally:

    git clone https://github.com/viraj-sh/uniclare-client.git
    cd uniclare-client
    docker build -t uniclare-client .
    docker run -p 8000:8000 uniclare-client

* Backend & frontend start automatically
* App available at **[http://localhost:8000](http://localhost:8000)**
</details>

<details>

<summary>3. Using Docker Compose (Works With Either Local or Hub Image)</summary>

You can use the `docker-compose.yaml` provided in the repo root.

#### **Using the prebuilt image (default in compose file):**


    docker compose up


#### **Using your locally built image:**


    docker build -t uniclare-client .
    docker compose up


(Compose will pick up the local image automatically if the names match.)

* Backend & frontend start automatically
* App available at **[http://localhost:8000](http://localhost:8000)**
</details>

---

## 5. One-Click Deployment (Render)

1. Click the **Deploy to Render** button:

   [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/viraj-sh/uniclare-client)

2. Render detects the app and configures deployment
3. After the build, your client is online

---

## Available Services

- **Frontend:** [http://localhost:8000](http://localhost:8000)
- **MCP Server:** [http://localhost:8000/mcp](http://localhost:8000/mcp)
- **API Server:** [http://localhost:8000/api](http://127.0.0.1:8000/api)
- **API Docs:** [http://localhost:8000/docs](http://127.0.0.1:8000/docs)

---

## Troubleshooting

<details>
<summary>Port Already in Use</summary>

- Stop the app running on current port, **and**
- Run client on another port using the `--port` flag:

```bash
uniclare-client --port 9000
```

</details>

<details>
<summary>macOS / Windows Blocking the App</summary>

- Windows: _More Info → Run Anyway_
- macOS: **System Settings → Privacy & Security → Allow**

</details>

<details>
<summary>Docker Issues</summary>

Clean caches and rebuild:

```bash
docker system prune -af
```

</details>
