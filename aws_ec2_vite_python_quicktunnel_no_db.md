# Beginner Deployment Lab: Vite + FastAPI + Nginx + Cloudflare

**Three lessons | AWS EC2 (Ubuntu) | No database | No domain**

**Goal:** Make a JavaScript website and Python API accessible at a temporary HTTPS URL.

```text
Browser → Cloudflare Quick Tunnel → Nginx (127.0.0.1:8080)
                                          ├── /       → Vite-built frontend
                                          └── /api/*  → FastAPI (127.0.0.1:8000)
```

## Instructor setup (before class)

- Prepare an Ubuntu EC2 instance for each student or team; confirm that AWS Free Tier credits/limits are understood.
- Preconfigure **AWS Systems Manager Session Manager** so students can open the EC2 terminal. Keep **all EC2 inbound security-group rules closed**; provide the outbound internet connectivity needed by AWS and Cloudflare.
- Provide a GitHub repository containing `frontend/` (Vite) and `backend/main.py` (FastAPI). Example backend and frontend code appear at the end.
- Students do **not** configure IAM, SSH, databases, systemd application services, SSL certificates, or CDN cache rules.

**Assumption:** Commands below use the Linux user `ubuntu` and the project path `/srv/class-app/project`. Replace the GitHub repository URL with the real one.

---

## Lesson 1 — Put the frontend on EC2

**Concepts:** cloud server, Git clone, build, static files, Nginx.

### 1. Connect

AWS Console → **Systems Manager → Session Manager → Start session**.

```bash
sudo -iu ubuntu
```

### 2. Install tools

```bash
sudo apt update
sudo apt install -y git curl nginx rsync python3 python3-venv
sudo systemctl enable --now nginx
```

Install Node.js (for the Vite *build*, not as the production web server):

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
nvm install --lts
```

### 3. Get the project and build the frontend

```bash
sudo mkdir -p /srv/class-app /var/www/class-app
sudo chown ubuntu:ubuntu /srv/class-app
cd /srv/class-app
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git project
cd /srv/class-app/project/frontend
npm ci
npm run buil
sudo rsync -a --delete dist/ /var/www/class-app/
```

If the repository has no `package-lock.json`, use `npm install` instead of `npm ci`.

### 4. Tell Nginx where the files are

```bash
sudo nano /etc/nginx/sites-available/class-app
```

Paste:

```nginx
server {
    listen 8080 default_server;
    server_name _;

    root /var/www/class-app;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Enable it:

```bash
sudo ln -sfn /etc/nginx/sites-available/class-app /etc/nginx/sites-enabled/class-app
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

**Lesson outcome:** Vite is built into files, and Nginx serves them on EC2's local port 8080. Public access comes in Lesson 3.

---

## Lesson 2 — Add a Python backend

**Concepts:** Python virtual environment, HTTP API, ports, reverse proxy.

### 1. Install FastAPI

```bash
cd /srv/class-app/project/backend
python3 -m venv .venv
source .venv/bin/activate
pip install fastapi 'uvicorn[standard]'
```

If your starter project has other Python dependencies, also install them from its `requirements.txt`.

Your `backend/main.py` should define an `app` and an `/api/hello` endpoint (see example at the end).

### 2. Let Nginx forward API requests

```bash
sudo nano /etc/nginx/sites-available/class-app
```

Replace the configuration with:

```nginx
server {
    listen 8080 default_server;
    server_name _;

    root /var/www/class-app;
    index index.html;

    location /api/ {
        proxy_pass http://127.0.0.1:8000;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Apply it:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

### 3. Start FastAPI — keep this terminal open

```bash
cd /srv/class-app/project/backend
source .venv/bin/activate
uvicorn main:app --host 127.0.0.1 --port 8000
```

**Lesson outcome:** Nginx returns frontend files for `/` and forwards `/api/hello` to FastAPI at port 8000.

---

## Lesson 3 — Make the website public with AWS CloudFront

**Concepts:** reverse proxy, HTTPS, CDN, security groups, public URL.

### 1. Allow CloudFront to reach port 8080 (EC2 Security Group)

1. Open **AWS Console → EC2 → Instances**, select your instance, go to the **Security** tab, and click your **Security Group**.
2. Click **Edit inbound rules → Add rule**:
   - **Type:** Custom TCP
   - **Port range:** `8080`
   - **Source:** Custom → type `cloudfront` and select `com.amazonaws.global.cloudfront.origin-facing`
3. Click **Save rules**.

### 2. Create a CloudFront Distribution

1. Open **AWS Console → CloudFront → Create distribution**.
2. **Origin domain:** Paste your EC2 **Public IPv4 DNS** (e.g., `ec2-xx-xx-xx-xx.compute-1.amazonaws.com`).
3. **Protocol:** `HTTP only` → **HTTP port:** `8080`.
4. **Viewer protocol policy:** `Redirect HTTP to HTTPS`.
5. **Allowed HTTP methods:** `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`.
6. **Cache policy:** `CachingDisabled` (so `/api/` responses aren't cached).
7. Click **Create distribution** and wait ~2–5 minutes for it to deploy.

Open the **Distribution domain name** (`https://dxxxxxxxxxxxxx.cloudfront.net`) in your browser. The page should load; `/api/hello` should return JSON. A frontend button can also call `fetch('/api/hello')`.


---
Add the `backend/main.py` file beside `frontend/`, commit both folders to GitHub, and give students the repository URL.

---

## After the lesson

- Stop FastAPI with `Ctrl+C` in Terminal 1 (unless running as a systemd service).
- **Instructor:** Terminate unused EC2 instances, delete unused CloudFront distributions, and check AWS billing; Free Tier eligibility does not mean unlimited free use.
- Next topics (not part of this first lab): permanent services, authentication, Django deployment, databases, full CDN caching rules, and production security.

**References:** [Vite build](https://vite.dev/guide/build) · [FastAPI](https://fastapi.tiangolo.com/tutorial/first-steps/) · [AWS CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
