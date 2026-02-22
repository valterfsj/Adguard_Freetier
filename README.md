# Guide: Free-Tier AdGuard DNS Server on Google Cloud

This guide details the creation of a fully private, encrypted, and free DNS ad-blocking server using Google Cloud Platform (GCP), AdGuard Home, and Nginx. 

This setup avoids VPN requirements, utilizing DNS-over-HTTPS (DoH) and DNS-over-TLS (DoT) for system-wide protection on Android, iOS, and Windows.

---

## Phase 1: Infrastructure Setup (Google Cloud & Domain)

### 1. Create the Free-Tier VM
1. Log in to the Google Cloud Console and navigate to Compute Engine.
2. Create an instance with the following specifications to qualify for the Always Free tier:
   - **Machine Type:** `e2-micro`
   - **Region:** `us-central1`, `us-east1`, or `us-west1`
   - **Boot Disk:** Minimum 10GB Standard Persistent Disk (Debian 12 Bookworm recommended).
3. **Network Settings:** Reserve a **Static External IP address** and assign it to your VM.

### 2. Configure Dynamic DNS (Domain)
1. Go to a dynamic DNS provider (e.g., [DuckDNS](https://www.duckdns.org)).
2. Create a free subdomain (e.g., `yourdomain.duckdns.org`).
3. Point the domain to the **Static External IP** of your GCP VM.

### 3. Configure GCP Firewall Rules
Open Google Cloud Shell (the terminal icon in the top right) and run the following command to open the necessary ports:
```bash
gcloud compute firewall-rules create adguard-master-rule \
    --direction=INGRESS \
    --priority=1000 \
    --network=default \
    --action=ALLOW \
    --rules=tcp:80,tcp:443,tcp:853,tcp:3000,tcp:4433,udp:53,tcp:53 \
    --source-ranges=0.0.0.0/0
```
*(Note: Port 53 is opened temporarily for initial testing and Windows DoH bootstrapping, but will be closed later for security).*

---

## Phase 2: Server Configuration (VM Setup)

Connecting to your VM via SSH to begin the installation.

### 1. Disable System Resolver (Free Port 53)
Debian utilizes `systemd-resolved`, which occupies port 53. It must be disabled for AdGuard to function as a DNS server.
```bash
sudo systemctl stop systemd-resolved
sudo systemctl disable systemd-resolved
sudo rm /etc/resolv.conf
echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf
```

### 2. Install Dependencies
```bash
sudo apt-get update
sudo apt-get install -y certbot nginx
```

### 3. Install AdGuard Home
```bash
curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sudo sh -s -- -v
```

### 4. Generate SSL Certificates (Let's Encrypt)
Ensure port 80 is free, then request the certificate. *Replace `yourdomain.duckdns.org` with your actual domain.*
```bash
sudo systemctl stop nginx
sudo kill -9 $(sudo lsof -t -i:80) 2>/dev/null
sudo certbot certonly --standalone -d yourdomain.duckdns.org --non-interactive --agree-tos --register-unsafely-without-email
```
*Note the certificate paths provided in the output (typically `/etc/letsencrypt/live/yourdomain.duckdns.org/fullchain.pem` and `privkey.pem`).*

---

## Phase 3: AdGuard Home Configuration

### 1. Initial Setup via SSH Tunnel
To securely access the initial setup wizard on Port 3000, create an SSH tunnel from your local machine to the VM:
```bash
ssh -L 3000:localhost:3000 your_username@vm_ip
```
1. Open `http://localhost:3000` in your local web browser.
2. Complete the setup wizard:
   - **Admin Web Interface:** Listen on Port `3000`.
   - **DNS Server:** Listen on Port `53`.

### 2. Configure Encryption
Log into the AdGuard dashboard and navigate to **Settings -> Encryption Settings**.
1. **Enable Encryption:** Checked.
2. **Server Name:** `yourdomain.duckdns.org`
3. **HTTPS Port:** Set to `4433` *(Crucial: This avoids conflicts with Nginx on 443)*.
4. **DNS-over-TLS (DoT) Port:** Set to `853`.
5. **Certificates:** Enter the file paths from the Certbot step:
   - Certificate path: `/etc/letsencrypt/live/yourdomain.duckdns.org/fullchain.pem`
   - Private key path: `/etc/letsencrypt/live/yourdomain.duckdns.org/privkey.pem`
6. Click **Save**.

---

## Phase 4: Nginx Reverse Proxy Setup

Nginx acts as a secure reverse proxy for the Web UI on Port 443, while AdGuard handles DoH and DoT natively (ports 4433 and 853, respectively).

Write the following configuration to `/etc/nginx/nginx.conf`:

```nginx
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;

events {
    worker_connections 768;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    server {
        listen 443 ssl http2;
        server_name yourdomain.duckdns.org; # REPLACE THIS

        ssl_certificate /etc/letsencrypt/live/yourdomain.duckdns.org/fullchain.pem; # REPLACE THIS
        ssl_certificate_key /etc/letsencrypt/live/yourdomain.duckdns.org/privkey.pem; # REPLACE THIS

        # Proxy the Web UI (Port 3000)
        location / {
            proxy_pass http://127.0.0.1:3000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }

        # Proxy DoH (DNS-over-HTTPS) to AdGuard's native HTTPS port (4433)
        location /dns-query {
            proxy_pass https://127.0.0.1:4433/dns-query;
            proxy_ssl_verify off;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
        }
    }
}
```
Test and apply the configuration:
```bash
sudo nginx -t && sudo systemctl restart nginx
```

---

## Phase 5: Hardening the Server

To prevent your server from functioning as an "Open Resolver" (which can be exploited for DNS amplification attacks), port 53 must be closed to the public internet.

Run this command in Google Cloud Shell to update your firewall rule:
```bash
gcloud compute firewall-rules update adguard-master-rule \
    --rules=tcp:80,tcp:443,tcp:853,tcp:3000,tcp:4433
```
*Note: `udp:53` and `tcp:53` have been removed. DNS resolution is now purely encrypted.*

---

## Phase 6: Client Configuration

### 1. Android (Native DoT)
1. Navigate to Settings -> Network & Internet -> Private DNS.
2. Select **Private DNS provider hostname**.
3. Enter: `yourdomain.duckdns.org`

### 2. Windows 11 (Native DoH)
To utilize DoH natively when port 53 is closed, the server must be registered in Windows via PowerShell.
1. Clean existing connections (Open **PowerShell as Administrator**):
   ```powershell
   Set-DnsClientServerAddress -InterfaceAlias "Wi-Fi" -ResetServerAddresses
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses
   ```
2. Register the DoH provider:
   ```powershell
   Add-DnsClientDohServerAddress -ServerAddress "YOUR_VM_IP" -DohTemplate "https://yourdomain.duckdns.org/dns-query/ClientName" -AllowFallbackToUdp $false -AutoUpgrade $true
   ```
3. Apply settings via the Windows GUI:
   - Go to Windows Network Settings -> DNS Server Assignment -> Edit.
   - Set to **Manual**, toggle IPv4 **On**.
   - **Preferred DNS:** `YOUR_VM_IP`
   - **DNS over HTTPS:** Select **"Encrypted ONLY (DNS over HTTPS)"** (or "On (manual template)").
   - **Template:** `https://yourdomain.duckdns.org/dns-query/ClientName`
   - Save the settings.

### 3. Client Targeting & Redundancy
- **Client IDs:** By appending `/DeviceName` to the DoH URL (e.g., `https://yourdomain.duckdns.org/dns-query/Laptop01`), specific devices can be tracked and managed independently in the AdGuard Query Log.
- **Resiliency:** In Windows Network Settings, add a trusted third-party DoH provider (e.g., Cloudflare `1.1.1.1`) as the Alternative DNS to ensure internet connectivity if the VM experiences downtime.

---

## Phase 7: Recommended Blocklists

Within the AdGuard Home dashboard, navigate to **Filters -> DNS Blocklists** and add the following professional lists for optimal protection:

1. **OISD (Big):** `https://big.oisd.nl` (High false-positive resistance, safe for general use)
2. **Hagezi Multi Normal:** `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/multi.txt` (Comprehensive tracker and telemetry blocking)
3. **Steven Black's Unified:** `https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts` (Malware, adware, and scam shield)
