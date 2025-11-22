# Alfido_task_4
Packet Analysis with wireshark
🟦 Packet Analysis with Wireshark (Simple Words)

Packet analysis means checking the data that travels in a network.
Wireshark helps you capture, watch, and understand these packets.

Think of it as a microscope for network traffic

🟩 1. What Wireshark Does (Very Simple)

Wireshark shows:

🟦 Who is sending data (Source IP)

🟩 Who is receiving data (Destination IP)

🟨 Which protocol is used (HTTP, DNS, TCP, ARP...)

🟥 What the packet contains (request, response, message)

🟩 2. Steps to Do Packet Analysis

✅ Step 1: Start Wireshark

Open Wireshark and you will see all available network interfaces:

Wi-Fi

Ethernet

Loopback


Choose the one you want to capture.

✅ Step 2: Start Capture

Click Start.

Packets will start appearing in a scrolling list.

Each packet has:

Time,Source,Destination,Protocol,Info

✅ Step 3: Apply Filters

Filters make analysis easier.

⭐ Common Filters:

Purpose	Filter

Show only HTTP	http
Show only DNS	dns
Show traffic from a specific IP	ip.src == 192.168.1.5
Show traffic to a specific IP	ip.dst == 192.168.1.10
Show only TCP	tcp
Show only UDP	udp
Show only ICMP (ping)	icmp

