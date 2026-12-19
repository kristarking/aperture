# END-TO-END LIVE DEPLOYMENT GUIDE

## Deploy a Portfolio Website with Nginx & Free SSL (Certbot)

**Server:** Ubuntu Linux VM | **Domain:** kris.name.ng | **Port:** 80 -> 443 (HTTPS)

**NOTE: USE YOUR DOMAIN NAME INSTEAD OF kris.name.ng. YOU CAN USE ANOTHER FOLDER NAME ASIDE (/var/www/kris) AND OPEN PORT 443 (NSG)**

In this guide, you will take a brand-new Ubuntu virtual machine (VM), install the Nginx web server, download a real portfolio website from GitHub, connect your custom domain name (kris.name.ng), and secure it with a free SSL certificate using Certbot so that all traffic automatically redirects from HTTP (Port 80) to HTTPS (Port 443).

## Before You Start (Quick Checklist)

| Requirement | What You Need |
|---|---|
| Cloud Firewall / NSG | Make sure Ports 22 (SSH), 80 (HTTP), and 443 (HTTPS) are open in your cloud provider. |
| Domain DNS Mapping | In your domain provider, point an A Record for @ and www to your VM's Public IP. |
| Repository URL | https://github.com/kristarking/aperture.git |

## STEP 1: Update Your Server & Install Tools (Nginx & Git)

**Why you are doing this:** Every new Ubuntu server starts with slightly outdated software lists. Updating first ensures you get the latest security patches and makes sure Ubuntu can find the exact packages you need. You are installing Nginx (the web server that serves your website to visitors) and Git (the tool that downloads code from GitHub).

Copy and run this command:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install nginx git -y
```

Check that Nginx is running:

```bash
sudo systemctl status nginx --no-pager
```

**What to Look For:** You should see green text saying 'active (running)'. You can also paste your VM's Public IP address into your browser right now to see the default 'Welcome to nginx!' page.

## STEP 2: Allow Web Traffic Through the Ubuntu Firewall (UFW)

**Why you are doing this:** Even if your cloud provider allows Port 80 and 443, Ubuntu can have its own internal firewall (UFW). Allowing OpenSSH ensures you do not lock yourself out of the server, and 'Nginx Full' opens both Port 80 (HTTP) and Port 443 (HTTPS) for your visitors.

Copy and run these commands:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw status
```

## STEP 3: Download Your Portfolio Website from GitHub

**Why you are doing this:** Instead of writing HTML by hand on the server, you are cloning an existing portfolio project from GitHub. You will store it in /var/www/kris, which is the standard Linux folder for hosting live websites. Putting it in its own named folder keeps your server clean and easy to manage if you add more sites later.

Copy and run these commands:

```bash
sudo mkdir -p /var/www/kris
sudo git clone https://github.com/kristarking/aperture.git /var/www/kris
ls -la /var/www/kris
```

Set the correct folder ownership and permissions:

**Why you are doing this:** Nginx runs as a built-in user called www-data. Giving www-data ownership and read access (755) ensures Nginx can safely read and serve your HTML, CSS, and image files without permission errors.

```bash
sudo chown -R www-data:www-data /var/www/kris
sudo chmod -R 755 /var/www/kris
```

## STEP 4: Configure Nginx to Serve Your Website on Port 80

**Why you are doing this:** Right now, Nginx is still pointing to its default welcome page. You are creating a dedicated server block file (also called a virtual host) that tells Nginx: 'Whenever someone visits kristarking.name.ng or www.kristarking.name.ng on Port 80, show them the files inside /var/www/kris.'

Create the Nginx configuration file (copy and paste the entire block):

```bash
sudo tee /etc/nginx/sites-available/kris.name.ng > /dev/null <<'EOF'
server {
    listen 80;
    listen [::]:80;

    server_name your.webname.ng www.your.webname.ng;

    root /var/www/kris;
    index index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
```

Enable your new site, disable the default page, test, and reload Nginx:

**Why you are doing this:** Files in sites-available are stored drafts; linking them into sites-enabled activates them. Always run 'nginx -t' before reloading so you catch any typos before applying changes.

```bash
sudo ln -s /etc/nginx/sites-available/kris.name.ng /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

## STEP 5: Verify Your Domain Name Mapping (DNS Check)

**Why you are doing this:** Before you ask Certbot for an SSL certificate, the internet must know that kristarking.name.ng points to your VM's Public IP address. Let's Encrypt uses this to verify you actually own the domain.

Check your VM's Public IP and test DNS resolution:

```bash
curl -s ifconfig.me; echo
getent hosts kris.name.ng
```

**Important Check:** The IP address printed by 'getent hosts' must match the IP printed by 'curl -s ifconfig.me'. If they do not match yet, wait a few minutes for DNS propagation before running Step 6.

## STEP 6: Install Certbot & Enable HTTPS (Port 80 -> 443 Redirect)

**Why you are doing this:** HTTP (Port 80) sends data in plain text, which browsers label as 'Not Secure'. Certbot is a free tool that requests a trusted SSL/TLS certificate from Let's Encrypt, installs it into Nginx, and automatically edits your Nginx config to redirect every Port 80 visitor to encrypted HTTPS on Port 443.

Install Certbot and its Nginx plugin:

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Request the SSL certificate and enable automatic HTTP-to-HTTPS redirect:

**Why you are doing this:** The --nginx flag tells Certbot to automatically configure Nginx. The --redirect flag enforces that anyone typing http://kristarking.name.ng is automatically sent to https://kristarking.name.ng. Replace your-email@example.com with your real email address for renewal notices.

```bash
sudo certbot --nginx -d kris.name.ng -d www.kris.name.ng \
  --non-interactive --agree-tos -m your-email@example.com --redirect
```

**What Certbot Just Did Behind the Scenes:** 1) Verified you control kristarking.name.ng. 2) Downloaded your free SSL certificate files. 3) Updated /etc/nginx/sites-available/kristarking.name.ng to listen on Port 443 with SSL and return a 301 redirect on Port 80.

## STEP 7: Test Your Live Site & Verify Automatic SSL Renewal

**Why you are doing this:** Let's Encrypt certificates expire every 90 days for security. Certbot automatically sets up a background timer to renew them for you. Running a dry-run test confirms that auto-renewal will work without errors.

Test the Port 80 to 443 redirect from the terminal:

```bash
curl -I http://kris.name.ng
```

Expected output: HTTP/1.1 301 Moved Permanently and Location: https://kristarking.name.ng/

Test automatic SSL renewal (dry run):

```bash
sudo certbot renew --dry-run
```

## STEP Bonus: All-in-One Automation Script (For Future Deployments)

**Why you are doing this:** Now that you understand every step individually, here is a single bash script that puts the entire deployment together. You can save this on a fresh Ubuntu VM whenever you want to deploy fast.

```bash
cat <<'SCRIPT' > deploy_portfolio.sh
#!/bin/bash
set -e

DOMAIN="kristarking.name.ng"
EMAIL="your-email@example.com"
REPO="https://github.com/Subuthai/VerySimplePortfolio.git"
WEB_ROOT="/var/www/kristarking"

sudo apt update && sudo apt install -y nginx git certbot python3-certbot-nginx
sudo ufw allow OpenSSH && sudo ufw allow 'Nginx Full'

sudo rm -rf "$WEB_ROOT" && sudo mkdir -p "$WEB_ROOT"
sudo git clone "$REPO" "$WEB_ROOT"
sudo chown -R www-data:www-data "$WEB_ROOT"
sudo chmod -R 755 "$WEB_ROOT"

sudo tee "/etc/nginx/sites-available/$DOMAIN" > /dev/null <<EOF
server {
    listen 80;
    listen [::]:80;
    server_name $DOMAIN www.$DOMAIN;
    root $WEB_ROOT;
    index index.html index.htm;
    location / { try_files \$uri \$uri/ =404; }
}
EOF

sudo ln -sf "/etc/nginx/sites-available/$DOMAIN" /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx

sudo certbot --nginx -d "$DOMAIN" -d "www.$DOMAIN" \
  --non-interactive --agree-tos -m "$EMAIL" --redirect
echo "Deployment complete: https://$DOMAIN"
SCRIPT
chmod +x deploy_portfolio.sh
```

**End of Demo Guide | Open https://kristarking.name.ng in your browser to see your live secured portfolio!**
