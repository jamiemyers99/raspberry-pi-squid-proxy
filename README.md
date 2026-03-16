# 🦑 Squid Proxy Server on Raspberry Pi

> **LabMaker 201 — Group Report (Parts B & C)**  
> A complete step-by-step guide to installing and configuring a Squid caching proxy server on a Raspberry Pi, with content filtering via SquidGuard and GUI management via Webmin.

**Team:** Jamie Myers · Michael Zuk · Michael Mc Gonagle · Edward Mc Donagh · Joshua Osho · Tyler Haxell

---

## 📋 Table of Contents

**Part B — Setup & Configuration**
- [Introduction](#-introduction)
- [Updating & Upgrading the Pi](#-updating--upgrading-the-pi)
- [Installing Squid](#-installing-squid)
- [Configuring Squid](#️-configuring-squid)
- [Advantages of Squid](#-advantages-of-squid)
- [Installing Webmin](#️-installing-webmin)
- [Installing Firefox & Configuring the Proxy](#-installing-firefox--configuring-the-proxy)
- [Monitoring Traffic](#-monitoring-traffic)

**Part C — Prototype Build**
- [Connecting to the Network](#-connecting-to-the-network)
- [Installing SquidGuard](#️-installing-squidguard)
- [Configuring Domain Blocking](#️-configuring-domain-blocking)
- [Setting Up a Block Page with Apache](#-setting-up-a-block-page-with-apache)
- [Applying Permissions & Restarting](#-applying-permissions--restarting)
- [Configuring the Client Device](#-configuring-the-client-device)
- [Testing the Proxy](#-testing-the-proxy)
- [Summary of Commands](#-summary-of-commands)

---

## 📖 Introduction

### What is Squid?

**Squid** is an open-source caching proxy server widely used for web content delivery. It is primarily used to:

- Improve web browsing performance
- Reduce bandwidth usage
- Provide control over internet access

Originally developed for UNIX systems, Squid is now compatible with a range of operating systems, including Linux-based platforms like the Raspberry Pi.

### Why Use Squid on a Raspberry Pi?

| Benefit | Description |
|--------|-------------|
| 💰 Cost-Effective | Low-cost, energy-efficient hardware ideal for small-scale proxy server applications |
| 📦 Content Caching | Stores frequently accessed web content to reduce load times and bandwidth usage |
| 🌐 Network Management | Controls internet access on local networks — perfect for schools, businesses, or home networks |
| 🔒 Privacy & Security | Anonymises and secures internet traffic through filtering and access control |
| 🎓 Learning Platform | Hands-on way to learn about networking, proxies, and server management |

### How Does Squid Work?

Squid acts as an intermediary between devices on a network and the internet. The Raspberry Pi running Squid processes requests, fetches content, and caches it locally. When a device requests cached content, Squid serves it directly — speeding up delivery and reducing bandwidth usage.

### Project Goals

1. **Set Up** — Install and configure Squid on the Raspberry Pi
2. **Customise** — Configure cache, access controls, and filtering settings
3. **Test** — Measure the effectiveness in speeding up content delivery and managing access
4. **Analyse** — Evaluate the benefits of using Squid on a low-power device

---

# Part B — Setup & Configuration

## 🔄 Updating & Upgrading the Pi

Before installing anything, we ensured the Raspberry Pi was fully up to date.

### Step 1 — Download update files

```bash
sudo apt update
```

![sudo apt update](images/image1.jpeg)

### Step 2 — Install the downloaded updates

```bash
sudo apt upgrade
```

![sudo apt upgrade](images/image2.jpeg)

![Upgrade in progress](images/image3.jpeg)

![Upgrade in progress](images/image4.jpeg)

### Step 3 — Full distribution upgrade

This installs or removes any packages necessary to complete the upgrade:

```bash
sudo apt dist-upgrade
```

![dist-upgrade running](images/image5.jpeg)

![dist-upgrade complete](images/image6.jpeg)

### Step 4 — Reboot to apply all changes

```bash
sudo reboot
```

![sudo reboot](images/image7.jpeg)

---

## 🦑 Installing Squid

### Step 1 — Install Squid

```bash
sudo apt install squid
```

When prompted to continue, type `Y` and press Enter.

![Installing Squid](images/image8.jpeg)

![Squid installation prompt](images/image9.jpeg)

![Squid files being written and installed](images/image10.jpeg)

### Step 2 — Verify Squid is running

```bash
sudo systemctl status squid.service
```

![Squid status check](images/image11.jpeg)

![Squid active and running](images/image12.jpeg)

> ✅ Squid is confirmed running when you see **`Active: active (running)`** highlighted in green, along with the current date and time.

---

## ⚙️ Configuring Squid

### Step 1 — Create a backup of the original config

Before making any changes, create a restore point:

```bash
sudo cp /etc/squid/squid.conf /etc/squid/squidoriginal.conf.bak
```

![Creating original backup](images/image13.jpeg)

### Step 2 — Open the config file for editing

```bash
sudo nano /etc/squid/squid.conf
```

![Opening squid.conf in nano](images/image14.jpeg)

> 💡 Use **`Ctrl + W`** to search within the file. Remove the `#` at the start of a line to uncomment it. Lines change from **cyan to white** when successfully uncommented.

![Nano search function](images/image15.jpeg)

### Step 3 — Uncomment `cache_mem`

Search for `cache_mem 256 MB` and remove the `#`:

![Finding cache_mem](images/image16.jpeg)

![cache_mem uncommented — line turns white](images/image17.jpeg)

### Step 4 — Verify `acl localhost` lines

Search for `acl localhost`. All lines should already be uncommented (white). If any are cyan, remove the leading `#`:

![Checking acl localhost lines](images/image18.jpeg)

### Step 5 — Enable `dns_v4_first`

Search for `dns_v4_first off`, uncomment the line, and change `off` to `on`:

![Finding dns_v4_first](images/image19.jpeg)

![dns_v4_first uncommented](images/image20.jpeg)

![dns_v4_first changed to on](images/image21.png)

### Step 6 — Uncomment `maximum_object_size_in_memory`

Search for `maximum_object_size_in_m` and uncomment the line:

![Finding maximum_object_size](images/image24.jpeg)

![maximum_object_size uncommented](images/image25.jpeg)

### Step 7 — Set the object size to 8192 KB, then save and exit

```
maximum_object_size_in_memory 8192 KB
```

- **`Ctrl + O`** — Save
- **Enter** — Confirm
- **`Ctrl + X`** — Exit nano

![Setting object size to 8192 KB](images/image26.jpeg)

![Saving and exiting nano](images/image27.jpeg)

### Step 8 — Create a new post-edit backup

```bash
sudo cp /etc/squid/squid.conf /etc/squid/mysquid.conf.bak
```

![Creating post-edit backup](images/image28.jpeg)

### Step 9 — Confirm Squid is still running

```bash
sudo systemctl status squid.service
```

![Squid still active after config changes](images/image29.jpeg)

> ✅ `Active: active (running)` in green confirms the service is healthy after our changes.

---

## ✅ Advantages of Squid

| Feature | Benefit |
|---------|---------|
| ⚡ Caching | Stores copies of frequently accessed pages locally, reducing latency and improving load times |
| 📉 Bandwidth Savings | Minimises repetitive downloads, conserving bandwidth and reducing costs |
| 🛡️ Content Filtering | Allows administrators to block specific websites and manage access policies |
| 🕵️ Privacy & Anonymity | Hides client IP addresses from destination websites |
| 🔁 Performance | Cached content is delivered instantly for frequently visited sites |
| 🔧 Customisable | Extensive configuration options for caching, security, and access control |
| 🔐 SSL/TLS Interception | Can inspect encrypted traffic to enforce security policies |
| 💸 Free & Open Source | No licensing cost, with a large community providing support and updates |

---

## 🖥️ Installing Webmin

Webmin is a web-based GUI that lets us view Pi stats and configure Squid from a browser. SSH must be enabled on the Pi.

### Step 1 — Fix any broken dependencies

```bash
sudo apt -f install
```

![Fix broken dependencies](images/image30.jpeg)

### Step 2 — Install MariaDB

```bash
sudo apt install mariadb-client mariadb-server
```

![Installing MariaDB](images/image31.jpeg)

### Step 3 — Install Apache and supporting packages

```bash
sudo apt -y install apache2 apache2-suexec-custom libnet-ssleay-perl libauthen-pam-perl libio-pty-perl apt-show-versions samba bind9 webalizer locate mariadb-server
```

![Installing Apache and dependencies](images/image32.jpeg)

| Package | Purpose |
|---------|---------|
| `apache2` | Apache HTTP web server |
| `apache2-suexec-custom` | Run CGI scripts with user-specific permissions |
| `libnet-ssleay-perl` | Perl SSL support |
| `libauthen-pam-perl` | Perl PAM authentication module |
| `libio-pty-perl` | Perl pseudo-TTY interface |
| `apt-show-versions` | Show installed and available package versions |
| `samba` | File sharing between Linux and Windows |
| `bind9` | BIND9 DNS server |
| `webalizer` | Web log analysis tool |
| `locate` | Fast file search |
| `mariadb-server` | MariaDB relational database |

### Step 4 — Install Squid CGI

```bash
sudo apt install squid-cgi
```

![Installing Squid CGI](images/image33.jpeg)

![Squid CGI installation complete](images/image34.jpeg)

### Step 5 — Navigate to home directory and create a packages folder

```bash
cd
pwd
sudo mkdir installed-packages
ls
```

![Checking directory and creating folder](images/image35.png)

![Verifying directory was created](images/image36.jpeg)

### Step 6 — Change into the new directory

```bash
cd installed-packages
```

![Changing into installed-packages](images/image38.jpeg)

### Step 7 — Download the Webmin package

```bash
sudo wget http://www.webmin.com/download/deb/webmin-current.deb
```

![Downloading Webmin](images/image39.jpeg)

![Webmin download complete](images/image40.jpeg)

### Step 8 — Note your IP address

```bash
ifconfig
```

![Running ifconfig to get IP](images/image41.jpeg)

### Step 9 — Install the Webmin .deb package

```bash
sudo dpkg -i webmin-current.deb
```

![Installing Webmin](images/image42.jpeg)

![Webmin unpacking and installing](images/image43.jpeg)

![Webmin installation complete](images/image44.jpeg)

### Step 10 — Access Webmin in the browser

Open Chromium and go to:

```
https://<your-pi-ip>:10000
```

*(e.g. `https://192.168.234.167:10000`)*

![Navigating to Webmin URL](images/image45.jpeg)

You may see a browser privacy warning. Click **Advanced** → **Continue**:

![Privacy warning](images/image46.jpeg)

![Proceeding past the warning](images/image47.jpeg)

### Step 11 — Log in with Pi credentials

![Webmin login screen](images/image48.jpeg)

Once logged in, you have access to system stats, recent logins, network interfaces, and disk usage:

![Webmin dashboard](images/image49.jpeg)

![Webmin dashboard detail](images/image50.jpeg)

---

## 🦊 Installing Firefox & Configuring the Proxy

### Step 1 — Update the Pi before installing Firefox

```bash
sudo apt update
```

![Running update](images/image51.jpeg)

![Update complete](images/image53.jpeg)

### Step 2 — Install Firefox ESR

```bash
sudo apt install firefox-esr
```

Installation progress is visible in the bottom-left corner of the terminal:

![Installing Firefox ESR](images/image55.jpeg)

### Step 3 — Open Firefox

**Pi Menu → Internet → Firefox**

![Opening Firefox from the Pi menu](images/image56.jpeg)

### Step 4 — Configure the manual proxy

Go to **☰ → Settings → Network Settings → Settings**, then select **Manual proxy configuration**:

- **HTTP Proxy:** your Raspberry Pi's IP address
- **Port:** `3128`

Click **OK**.

![Firefox network settings](images/image57.jpeg)

![Firefox proxy settings](images/image58.jpeg)

![Manual proxy configuration entered](images/image59.jpeg)

![Proxy settings saved](images/image60.jpeg)

---

## 📡 Monitoring Traffic

Monitor all traffic passing through the proxy server in real time:

```bash
sudo tail -f /var/log/squid/access.log
```

![Monitoring Squid access log](images/image61.jpeg)

![Live proxy traffic log](images/image62.jpeg)

---

# Part C — Prototype Build

## 📶 Connecting to the Network

We turned on WiFi on the Pi and connected it to our mobile hotspot. This network acts as the host for the proxy server:

![Pi connected to hotspot](images/c_image1.jpeg)

---

## 🛡️ Installing SquidGuard

SquidGuard is a URL redirector and filter plugin that works alongside Squid to block specific domains.

### Step 1 — Install SquidGuard

```bash
sudo apt install squidguard
```

> `sudo` grants administrative rights to install applications and modify the system.

![Opening the terminal](images/c_image2.jpeg)

![Running the install command](images/c_image3.jpeg)

### Step 2 — Confirm installation when prompted

Type `Y` and press Enter:

![Confirming SquidGuard installation](images/c_image4.jpeg)

---

## 🗂️ Configuring Domain Blocking

### Step 1 — Navigate to the SquidGuard database directory

```bash
cd /var/lib/squidguard/db
```

![Navigating to squidguard/db](images/c_image5.jpeg)

### Step 2 — Create a domain blocklist file

```bash
sudo touch testdomains
```

> The `touch` command creates a new empty file. This file will hold the domains we want to block.

![Creating the testdomains file](images/c_image6.jpeg)

### Step 3 — Edit the blocklist

```bash
sudo nano testdomains
```

Add the domains to block, one per line. We blocked:

```
bing.com
yahoo.com
```

![Opening testdomains in nano](images/c_image7.jpeg)

![Domains entered in the blocklist](images/c_image8.jpeg)

Save with **`Ctrl + O`** → Enter → **`Ctrl + X`** to exit:

![Saving and exiting nano](images/c_image9.jpeg)

### Step 4 — Navigate to the SquidGuard config directory

```bash
cd /etc/squidguard
```

![Navigating to squidguard config folder](images/c_image10.jpeg)

### Step 5 — Back up the SquidGuard config

```bash
sudo cp squidGuard.conf squidGuard.conf.bak
```

> Always back up config files before editing. The `cp` command copies a file and its contents.

![Creating config backup](images/c_image11.jpeg)

Verify the backup exists:

```bash
ls
```

![Verifying backup with ls](images/c_image12.jpeg)

### Step 6 — Edit the SquidGuard config file

```bash
sudo nano -c /etc/squidguard/squidGuard.conf
```

![Opening squidGuard.conf in nano](images/c_image13.jpeg)

**Add a destination block** to link the `testdomains` file. Any domain in `testdomains` will now be blocked:

```
dest test {
    domainlist testdomains
}
```

![Adding dest test block](images/c_image14.jpeg)

**Enable content filtering** by commenting out this line:

```
# pass good !in-addr !porn any
```

![Commenting out the pass line](images/c_image15.jpeg)

**Set up a redirect** for blocked domains in the `default` section. This sends clients to Google when they hit a blocked domain:

```
pass !test any redirect http://google.com
```

![Adding the redirect rule](images/c_image16.jpeg)

Save with **`Ctrl + O`** and exit with **`Ctrl + X`**.

---

## 🌐 Setting Up a Block Page with Apache

We installed Apache2 to serve a custom HTML page when a blocked domain is accessed.

### Step 1 — Install Apache2

```bash
sudo apt-get install apache2
```

> Apache2 is a web server that accepts HTTP requests and serves web pages in response.

![Installing Apache2](images/c_image17.jpeg)

![Apache installation complete](images/c_image18.jpeg)

### Step 2 — Navigate to the web root

```bash
cd /var/www/html
```

![Navigating to web root](images/c_image19.jpeg)

### Step 3 — Create the block page file

```bash
sudo touch blocked.html
```

![Creating blocked.html](images/c_image20.jpeg)

### Step 4 — Add HTML content to the block page

```bash
sudo nano blocked.html
```

Enter the following:

```html
<html>
  <head>
    <title>Blocked</title>
  </head>
  <body>
    <h1>You have been blocked by Raspberry Pi administrator</h1>
  </body>
</html>
```

![Editing blocked.html in nano](images/c_image21.jpeg)

![HTML content in blocked.html](images/c_image22.jpeg)

Save with **`Ctrl + O`** and exit with **`Ctrl + X`**.

---

## 🔑 Applying Permissions & Restarting

### Step 1 — Compile the SquidGuard database

```bash
sudo squidGuard -C all
```

![Running squidGuard -C all](images/c_image23.jpeg)

### Step 2 — Set correct file permissions

```bash
sudo chown -R proxy:proxy /usr/bin/squidguard/db
sudo chown -R proxy:proxy /usr/bin/squidGuard
```

> This grants the proxy process read permissions over the SquidGuard files.

![Setting file ownership](images/c_image24.png)

![Permissions confirmed](images/c_image25.jpeg)

### Step 3 — Restart Squid to deploy all changes

```bash
sudo service squid restart
```

![Restarting Squid service](images/c_image26.jpeg)

### Step 4 — Verify the service is running

```bash
sudo systemctl status squid.service
```

> ✅ Look for `Active: active (running)` to confirm the service started successfully after the restart.

---

## 💻 Configuring the Client Device

### Step 1 — Open Firefox on the client and go to Network Settings

**☰ → Settings → scroll to Network Settings → Settings**

![Firefox on client device](images/c_image27.jpeg)

![Firefox network settings](images/c_image28.jpeg)

### Step 2 — Note the proxy IP and port

![Client network settings showing IP and port](images/c_image29.jpeg)

### Step 3 — Verify the Pi's IP address

On the Raspberry Pi, run:

```bash
ifconfig
```

Our Pi's IP address was **192.168.166.167**:

![ifconfig on the Pi](images/c_image30.jpeg)

![IP address confirmed](images/c_image31.jpeg)

### Step 4 — Connect the client to the same hotspot as the Pi

![Client device connecting to hotspot](images/c_image32.jpeg)

### Step 5 — Enter proxy details on the client

Set the proxy to the Pi's IP address with port `3128` (the default Squid port):

![Configuring proxy on client](images/c_image33.jpeg)

![Proxy details entered — ready to test](images/c_image34.jpeg)

![Client proxy fully configured](images/c_image35.jpeg)

---

## 🧪 Testing the Proxy

### The Test

We opened a browser on the client and attempted to navigate to **yahoo.com** — one of our blocked domains:

![Attempting to browse yahoo.com](images/c_image36.jpeg)

### The Result ✅

The browser was automatically **redirected to google.com** instead of loading yahoo.com, exactly as configured:

![Successfully redirected to google.com](images/c_image37.jpeg)

> **The proxy is working correctly.** Blocked domains are intercepted and clients are transparently redirected to `google.com`.

---

## 📝 Summary of Commands

### Part B — Core Setup

| Command | Purpose |
|---------|---------|
| `sudo apt update` | Download package update information |
| `sudo apt upgrade` | Install downloaded updates |
| `sudo apt dist-upgrade` | Full distribution upgrade |
| `sudo reboot` | Restart the Pi |
| `sudo apt install squid` | Install Squid proxy server |
| `sudo systemctl status squid.service` | Check Squid service status |
| `sudo cp /etc/squid/squid.conf /etc/squid/squid.conf.bak` | Backup Squid config |
| `sudo nano /etc/squid/squid.conf` | Edit Squid configuration |
| `sudo apt install mariadb-client mariadb-server` | Install MariaDB |
| `sudo apt install squid-cgi` | Install Squid CGI scripts |
| `sudo wget http://www.webmin.com/download/deb/webmin-current.deb` | Download Webmin |
| `ifconfig` | Display network interfaces and IP address |
| `sudo dpkg -i webmin-current.deb` | Install Webmin |
| `sudo apt install firefox-esr` | Install Firefox browser |
| `sudo tail -f /var/log/squid/access.log` | Monitor live proxy traffic |

### Part C — SquidGuard & Prototype

| Command | Purpose |
|---------|---------|
| `sudo apt install squidguard` | Install SquidGuard content filter |
| `cd /var/lib/squidguard/db` | Navigate to SquidGuard database directory |
| `sudo touch testdomains` | Create domain blocklist file |
| `sudo nano testdomains` | Edit the blocklist |
| `sudo cp squidGuard.conf squidGuard.conf.bak` | Backup SquidGuard config |
| `sudo nano /etc/squidguard/squidGuard.conf` | Edit SquidGuard configuration |
| `sudo apt-get install apache2` | Install Apache web server |
| `sudo touch blocked.html` | Create custom block page |
| `sudo nano blocked.html` | Edit block page HTML |
| `sudo squidGuard -C all` | Compile SquidGuard database |
| `sudo chown -R proxy:proxy /usr/bin/squidguard/db` | Set file permissions |
| `sudo service squid restart` | Restart Squid to apply changes |
| `sudo systemctl status squid.service` | Verify service is running |
| `ifconfig` | Get Pi IP address for client configuration |
