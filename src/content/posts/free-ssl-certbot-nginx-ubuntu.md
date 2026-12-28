---
title: "Free SSL That Renews Itself: Certbot + Nginx on Ubuntu (Beginner Guide)"
description: "Get free HTTPS for your website with Let's Encrypt and Certbot on Ubuntu, and test automatic renewal so your certificate never expires. Simple steps for beginners."
pubDate: 2026-12-28
linkedinSummary: "Your website shows 'Not secure'? You do not need to pay for SSL. In this beginner guide I show how to get free HTTPS with Let's Encrypt and Certbot on Ubuntu + Nginx, and how to test automatic renewal with one safe command, so your certificate renews itself before it expires. Simple English, exact steps, common problems fixed. Read the full guide:"
affiliateDisclosure: false
tags: ["ubuntu", "devops", "automation"]
draft: false
images:
  - "https://images.pexels.com/photos/60504/security-protection-anti-virus-software-60504.jpeg?auto=compress&cs=tinysrgb&h=650&w=940"
---

## Why your website needs HTTPS

When a visitor opens your website, HTTPS protects the connection between their browser and your server. Without it, browsers show a scary "Not secure" warning, and Google trusts your site less.

The good news: you do not need to pay for this. **Let's Encrypt** gives free certificates, and **Certbot** is the tool that gets the certificate and renews it for you, automatically.

One important detail: Let's Encrypt certificates are short. They last 90 days today, and from February 2027 new certificates last 64 days. That is not a problem if renewal is automatic — and in this guide we test that it really works.

## What you need before you start

- An Ubuntu server (a small VPS is enough)
- Nginx installed and running
- A domain name pointing to your server's IP address
- Ports 80 (HTTP) and 443 (HTTPS) open in your firewall

If you already deployed an app with Nginx, like in my [FastAPI on Ubuntu VPS guide](https://danilegend.github.io/blog-supply-chain/blog/deploying-fastapi-on-ubuntu-vps-with-docker-nginx-github-actions/), you are ready.

## Step 1: Install Certbot

Update your server and install Certbot with the Nginx plugin:

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx
```

The plugin is important: it lets Certbot change your Nginx config for you, so you do not edit SSL settings by hand.

## Step 2: Get your first certificate

Run this command and replace the domain with yours:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Certbot will ask for your email (for expiry warnings), ask you to agree to the terms, and then do three things:

1. Prove to Let's Encrypt that the domain is yours
2. Download the certificate
3. Update your Nginx config to use HTTPS

When it finishes, open `https://example.com` in your browser. You should see the padlock icon. 🔒

## Step 3: Check the auto-renew timer

Certbot installs a system timer that checks twice a day if your certificate needs renewal. Confirm it exists:

```bash
systemctl list-timers | grep certbot
```

If you see a `certbot.timer` line, automatic renewal is set up.

## Step 4: Test renewal safely (do not skip this)

A timer existing is not proof. Test the full renewal now, without changing your real certificate:

```bash
sudo certbot renew --dry-run
```

`--dry-run` means "practice only". If you see **"Congratulations, all simulated renewals succeeded"**, your site will renew itself before expiry. You can relax.

## Common problems and fixes

**"Connection refused" or timeout during verification**
Port 80 is probably blocked. Open it in your firewall and check your cloud provider's firewall too:

```bash
sudo ufw allow 80
sudo ufw allow 443
```

**"Nginx plugin is not installed"**
Install the plugin package: `sudo apt install python3-certbot-nginx`, then run the command again.

**Browser still shows the old certificate**
Reload Nginx so it picks up the new certificate:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

**Domain does not point to the server yet**
DNS changes can take time. Check where your domain points:

```bash
dig +short example.com
```

The answer should be your server's IP address. If not, fix the DNS A record first and wait.

## Checklist

- [ ] Certbot + Nginx plugin installed
- [ ] Certificate created with `certbot --nginx`
- [ ] Padlock visible on `https://` version
- [ ] `certbot.timer` exists
- [ ] `sudo certbot renew --dry-run` succeeded

That is it. Free HTTPS, renewing itself, tested with your own eyes.

Do you run your own server, or do you use a platform that handles SSL for you? Tell me in the comments on LinkedIn.
