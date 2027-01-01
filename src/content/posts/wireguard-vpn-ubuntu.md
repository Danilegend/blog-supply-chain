---
title: "Your Own VPN in 20 Minutes: WireGuard on Ubuntu (Beginner Guide)"
description: "Set up a fast, private WireGuard VPN on an Ubuntu server, connect your phone or laptop, and fix the common problems. Simple steps, no extra software to buy."
pubDate: 2027-01-01
affiliateDisclosure: false
tags: ["ubuntu", "devops", "security"]
draft: false
---

## Why run your own VPN?

A VPN makes a private, encrypted tunnel between your device and a server. On café, hotel, or airport Wi-Fi, other people on the same network cannot read your traffic. Websites see your server's IP address, not your local one.

You can pay a VPN company for this. Or you can run your own with **WireGuard**: free, open source, fast, and much simpler to set up than older VPN tools like OpenVPN. One small Ubuntu server is enough.

Honest note: your own VPN does not make you anonymous. Your server provider can see the server, and websites still know you when you log in. It protects you on untrusted networks and gives you a private way back to your own server. For many beginners, that is exactly the job.

## What you need before you start

- An Ubuntu server with a public IP address (a small VPS is enough)
- SSH access with `sudo`
- UDP port **51820** open in your cloud provider's firewall, if it has one
- The WireGuard app on your phone, or WireGuard installed on your laptop

If you already run a server for a website, like in my [Certbot + Nginx guide](https://danilegend.github.io/blog-supply-chain/blog/free-ssl-certbot-nginx-ubuntu/), you can use the same server.

In this guide the VPN network is `10.8.0.0/24`. The server is `10.8.0.1` and your first device is `10.8.0.2`. Every device gets its own address and its own keys.

## Step 1: Install WireGuard on the server

```bash
sudo apt update
sudo apt install wireguard
```

## Step 2: Create the server keys

Keys are the heart of WireGuard. The **private key** stays secret on the device that owns it. The **public key** is safe to share with the other side.

```bash
cd /etc/wireguard
sudo sh -c 'umask 077; wg genkey | tee server_private.key | wg pubkey > server_public.key'
sudo cat server_public.key
```

Copy the public key somewhere safe. You need it for the client config later. Never share `server_private.key` with anyone.

## Step 3: Allow traffic forwarding

Your server must forward packets from the VPN to the internet:

```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl --system
```

Check it worked — the answer should be `1`:

```bash
sysctl net.ipv4.ip_forward
```

## Step 4: Find your internet interface name

The server needs NAT so VPN traffic can go out to the internet. First find the name of the server's main network interface:

```bash
ip route show default
```

You will see something like `default via 203.0.113.1 dev eth0`. In that example the interface is `eth0`. Yours may be `ens3` or similar — use your real name in the next step.

## Step 5: Create the server config

Create `/etc/wireguard/wg0.conf`:

```bash
sudo nano /etc/wireguard/wg0.conf
```

Paste this, and replace `SERVER_PRIVATE_KEY` with the content of `server_private.key`, and `eth0` with your interface name from Step 4:

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = SERVER_PRIVATE_KEY
PostUp = iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
```

Protect the file, because it contains a private key:

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
```

## Step 6: Open the firewall and start WireGuard

If you use UFW:

```bash
sudo ufw allow 51820/udp
```

Also open UDP 51820 in your cloud provider's firewall panel, if there is one. This is the step beginners forget most often.

Now start WireGuard and make it start automatically after reboot:

```bash
sudo systemctl enable --now wg-quick@wg0
sudo wg show
```

You should see the `wg0` interface listening on port 51820. No peers yet — that is normal.

## Step 7: Create keys for your first device

On your laptop, install WireGuard, then generate a key pair for that device. On Ubuntu:

```bash
umask 077
wg genkey | tee client_private.key | wg pubkey > client_public.key
cat client_public.key
```

For a phone, the WireGuard app can create the tunnel from a QR code later, but the keys still follow the same rule: **one key pair per device**. Never copy the same private key to your phone and laptop. If one device is lost, you remove only that device.

## Step 8: Add your device to the server

Edit `/etc/wireguard/wg0.conf` again and add a `[Peer]` section at the end. Replace `CLIENT_PUBLIC_KEY` with the public key from Step 7:

```ini
[Peer]
# My laptop
PublicKey = CLIENT_PUBLIC_KEY
AllowedIPs = 10.8.0.2/32
```

Restart WireGuard to load the new peer:

```bash
sudo systemctl restart wg-quick@wg0
```

## Step 9: Create the client config

On your device, create a tunnel config like this. Replace the keys and the server IP:

```ini
[Interface]
PrivateKey = CLIENT_PRIVATE_KEY
Address = 10.8.0.2/24
DNS = 1.1.1.1

[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = YOUR_SERVER_IP:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

What the important lines mean:

- `AllowedIPs = 0.0.0.0/0` sends **all** your internet traffic through the VPN. This is called a full tunnel.
- `DNS = 1.1.1.1` makes DNS queries go through the tunnel too, so the local network cannot see which sites you look up.
- `PersistentKeepalive = 25` keeps the connection alive through home routers and mobile networks.

Import this config into the WireGuard app and turn the tunnel on.

**Phone tip:** you can turn a client config into a QR code and scan it with the WireGuard app:

```bash
sudo apt install qrencode
qrencode -t ansiutf8 < client.conf
```

Treat that QR code like a password — anyone who scans it gets your private key. Never post a screenshot of it.

## Step 10: Test that it really works

Do not trust the green switch alone. Test three things:

1. On the server, check the handshake:

```bash
sudo wg show
```

You should see your peer with a recent **latest handshake** and some transferred bytes.

2. On your device, open a site that shows your IP address, for example `ifconfig.me`. It should show your **server's** IP, not your home or mobile IP.

3. Open a few normal websites. If pages load and the IP is the server's, your VPN works. 🎉

## Add more devices

Repeat Steps 7–9 for each device, with a new key pair and the next free address: `10.8.0.3/32`, `10.8.0.4/32`, and so on. Add one `[Peer]` section per device on the server, with a comment so you remember which is which.

To remove a lost or old device, delete its `[Peer]` section from `wg0.conf` and restart WireGuard. That device can never connect again with those keys.

## Security checklist

- [ ] Private keys never shared, never in screenshots, never in Git
- [ ] One key pair per device, so you can revoke one device at a time
- [ ] `wg0.conf` permissions are `600`
- [ ] Server updates installed regularly: `sudo apt update && sudo apt upgrade`
- [ ] SSH uses key login, not only a password
- [ ] Only the ports you need are open — for the VPN, just UDP 51820

WireGuard itself is quiet by design: it does not answer strangers who do not have a valid key, so port scanners see almost nothing. That is one reason beginners and experts both like it.

## Common problems and fixes

**No handshake at all**
The client cannot reach the server. Check UDP 51820 in both firewalls: UFW on the server and your cloud provider's panel. Also confirm the `Endpoint` IP is correct and WireGuard is running: `sudo systemctl status wg-quick@wg0`.

**Handshake works, but no internet**
Usually forwarding or NAT. Check `sysctl net.ipv4.ip_forward` returns `1`, and that the interface name in the `PostUp` line matches your real interface from `ip route show default`.

**Internet works, but DNS fails or leaks**
Make sure the client config has the `DNS =` line, and test again after reconnecting. Some apps cache old DNS answers, so toggle the tunnel off and on.

**Connection drops on mobile data**
Keep `PersistentKeepalive = 25` in the client config. If some networks block UDP 51820, you can change `ListenPort` and the client `Endpoint` port to another UDP port, for example 53 or 443, and open that port in the firewall instead.

**Some websites load slowly or not at all**
This can be an MTU problem, common on mobile and PPPoE connections. Try adding `MTU = 1280` under `[Interface]` in the client config and test again.

**"Permission denied" reading the config**
That is the `600` protection doing its job. Use `sudo` to edit server files, and do not loosen permissions to fix it.

## Checklist

- [ ] WireGuard installed on the server
- [ ] Server and client keys created, private keys kept secret
- [ ] IP forwarding on, NAT rule with the correct interface
- [ ] UDP 51820 open in server and cloud firewalls
- [ ] `wg-quick@wg0` enabled and running
- [ ] Handshake visible in `sudo wg show`
- [ ] Public IP on the device shows the server's IP

That is it. Your own fast VPN, on your own server, with no monthly VPN subscription.

Do you use a VPN on public Wi-Fi, or do you trust the network? Tell me what you think.
