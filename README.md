Networking Task 02: Network Devices & IP Addressing

intern:Unnati sonawane

Objective
Understand common network devices, IP addressing concepts, and how data travels within a network.

Part A: Network Devices Research

1. Router
- Purpose: Connects different networks together and directs (routes) data between them — typically connects your home network to the internet.
- How it works:It examines the destination IP address of each data packet and decides the best path to send it. It uses routing tables to make these decisions.
- Real-world usage: The Wi-Fi box provided by your ISP at home. Example brands: TP-Link, Netgear, D-Link.

2. Switch
- Purpose:Connects multiple devices within the same local network (LAN) so they can communicate with each other.
- How it works:It uses MAC addresses to identify which device is connected to which port and sends data only to the intended device — unlike a hub that broadcasts to everyone.
- Real-world usage: In offices, a switch connects computers, printers, and servers together on the same floor/network.

 3. Hub
- Purpose: An older, basic device that connects multiple computers in a network.
- How it works: When it receives data, it broadcasts (sends) that data to ALL connected devices, regardless of who the intended recipient is. This wastes bandwidth.
- Real-world usage: Largely obsolete today, replaced by switches. Was used in early office and home networks.

 4. Access Point (AP)
- Purpose: Extends a wired network by adding Wi-Fi (wireless) connectivity.
- How it works: It connects to a router or switch via an Ethernet cable and then broadcasts a wireless signal so devices can connect without cables.
- Real-world usage: In large buildings or offices where a single router's Wi-Fi doesn't reach everywhere. Example: airport or hotel Wi-Fi hotspots.

5. Firewall
-Purpose: Protects a network by monitoring and filtering incoming and outgoing traffic based on security rules.
- How it works: It acts as a barrier between your trusted internal network and untrusted external networks (internet). It blocks suspicious or unauthorized traffic.
- Real-world usage: Every organization uses firewalls. Windows has a built-in software firewall. Cisco ASA is a popular hardware firewall.

6. Modem
- Purpose: Converts the signal from your ISP (which comes via telephone line, cable, or fiber) into a digital signal your router/computer can understand.
- How it works: "Modulates" outgoing digital signals into analog (for transmission) and "demodulates" incoming analog signals back to digital — hence the name MOdulator-DEModulator.
- Real-world usage: The device your ISP installs at home that connects to the telephone/cable line. Often combined with a router in a single unit.

 Part B: IP Address Classification

| IP Address | Type | Reason |
|------------|------|--------|
| 192.168.1.10 | Private | Falls in 192.168.0.0 – 192.168.255.255 range |
| 10.0.0.5 | private | Falls in 10.0.0.0 – 10.255.255.255 range |
| 172.16.5.20 | Private | Falls in 172.16.0.0 – 172.31.255.255 range |
| 8.8.8.8 | Public| Not in any private range; this is Google's DNS server |
| 1.1.1.1 | Public | Not in any private range; this is Cloudflare's DNS server |
| 192.168.100.1 | Private | Falls in 192.168.0.0 – 192.168.255.255 range |

 Private IP Ranges (RFC 1918):
- `10.0.0.0 – 10.255.255.255`
- `172.16.0.0 – 172.31.255.255`
- `192.168.0.0 – 192.168.255.255`


Part C: Understanding Your Network

Device Network Info:
| Field | Value |
|-------|-------|
| IPv4 Address | 192.168.1.5 |
| Default Gateway | 192.168.1.1 |
| DNS Server | 8.8.8.8 |

 Answers:
1. Which IP range does your device belong to? 192.168.x.x range (Class C Private)
2. Is it Public or Private? Private
3. What role does your router play in your network? The router acts as the central hub of the home network. It assigns private IP addresses to devices via DHCP, routes traffic between devices, and connects the local network to the internet using a single public IP address (provided by the ISP).
4. What would happen if the DNS server stopped working? We would not be able to access websites using domain names (like google.com). The internet connection itself would still work, but browsers would fail to load pages because they couldn't translate domain names into IP addresses. We could still connect using direct IP addresses.



 Part D: Network Communication Flow
What happens when you open www.google.com:

Your Device
    ↓ (1) You type www.google.com in the browser
Router (192.168.1.1)
    ↓ (2) Router forwards the DNS request to the internet
DNS Server (8.8.8.8)
    ↓ (3) DNS returns Google's IP address (e.g., 142.250.80.46)
Google's Server (142.250.80.46)
    ↓ (4) Google sends back the webpage data
Your Device
    ✓ (5) Browser displays Google's homepage


Step-by-step Explanation:
1. Your Device → Router: You type google.com. Your browser doesn't know its IP address, so it asks the DNS server. The request first goes to your router.
2. Router → DNS Server:Your router forwards the DNS query to the configured DNS server (e.g., 8.8.8.8 — Google's public DNS).
3. DNS Server → Your Device: The DNS server looks up google.com and returns its IP address (e.g., 142.250.80.46) back to your device.
4. Your Device → Google Server: Now knowing the IP, your browser sends an HTTP/HTTPS request to Google's server at that IP address.
5. Google Server → Your Device: Google's server processes the request and sends back the HTML/CSS/JS data for the webpage, which your browser renders and displays.

Part E: Practical Command Exercise

Commands Run:
```bash
# Windows
ipconfig /all
nslookup google.com
ping google.com

Results:
1. What IP address did DNS return for Google? `142.250.80.46` (may vary by location/time)
2. Was the ping successful? Yes — received 4 replies with ~12ms average response time.
3. Why is DNS important before communication begins? DNS translates human-readable domain names into machine-readable IP addresses. Without DNS resolution first, the computer would not know where to send the request. It's the essential first step — like looking up a phone number before you can make a call.

- `screenshots/` — Screenshots of ipconfig /all, nslookup, ping outputs
- `network_diagram.png` — Network communication flow diagram
1` 
