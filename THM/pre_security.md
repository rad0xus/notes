Client Sever Model: Client Requests and Server Serves. Request and Response
Protocol: How the client can communicate to a server. Which commands client and server understand. How request is structured. What syntax is used. What response to give to which type of request. What response to give to faulty requests.
Port: Identify the service running on the system.
DNS: Domain Name service

Web Communication:
HTTPS: Hypertext Transfer Protocol, is a stateless client server protocol. Session identifiers create statefulness. RFC specs define 9 commands for HTTP: GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS, CONNECT, TRACE. 
GET Request: Used to retrieve resource from web server. Click Network Tab in devtools and reload the page to see GET requests. It consists of scheme, host, filename, address, status. Scheme means protocol HTTP/HTTPS. Host means from the name of the host we request from. Filename means which file we requested from host. Address means the IP address of the hosted website. Status success 200 OK.
Request and Response: When we request, we get response. Response is divided into response header and response body. Response header contains metadata of the response, response body contains requested content. Click response tab for response body.

Virtualisation:
Multiple applications sharing same physical server.
Hypervisor: core technology behind Virtualisation. It is software that manages resources for each machine separately. Divides physical computer into virtual ones isolated with own CPU, memory and storage. Manages lifecyle: start, stop, pause, clone, delete.
Type 1: Faster - they run directly on physical hardware.
Type 2: Run in existing OS.
Use cases of Type 1: Production server, database server, Data Center
Use cases of Type 2: Test malicious files, software testing, Linux distributions.
Containers: Lightweight isolated environments that run single application and all necessary components that support it. Containers borrow the core by running on kernel which communicates with hardware. Containers share kernel. Host system type (linux/windows) must match. Docker helps to deploy containers. Containers help run multiple applications in the same VM.

Cloud Computing:
Goal is to transition from physical servers to cloud servers having use on demand and high scalability, security and high availability.
Deployment Types: Public cloud, private cloud, hybrid cloud. Public is used by startups as easy to scale, private is by banks and healthcare, hybrid by ecommerce.
IAAS->PAAS->SAAS.
IAAS: We have to manage OS, provider manages hardware. Rent virtual servers, storage and networking.
PAAS: We have to manage building, deploying and managing applications. Cloud provider manages, infrastructure and OS.
SAAS: Use a whole application provider manages rest everything.
Major cloud providers: Microsoft Azure, Google Cloud Platform, IBM cloud, oracle cloud.
EC2: Elastic Cloud Compute: Represents virtual computer in cloud. When we add EC2 instance we are adding a computer in our environment.
Instance type: t2,t3 or m5. Describes power of virtual computer.

Operating Systems:
OS sits between user applications and hardware.
System Privileges layers: Kernel space, user space
Kernel Space: Privileged locked down core of the operating system. Kernel runs here to manage the hardware directly.
User space: Where all the applications run. Applications make request via system calls to the kernel.
Operating System Duties:
Process Management - Creates, schedules, prioritizes running programs. 
Memory Management - Allocation of RAM to processes.
File System Management - Organizes directories, paths and metadata
User Management - Handles multiple user accounts, authentication and permission.
Device Management- Loads drivers and provides universal interface (hardware abstraction layer)
OS parts: GUI and CLI	
File Systems: /dev/root: file type is ext4

Windows Operating System:
Account Types: Guest, Standard, Administrator.
Windows Security: Virus and Threat Protection, Firewall and Network Protection, App and browser control, device security
Windows Security: Scan files for virus.
Windows Defender Firewall: Built in firewall to protect from unauthorized network traffic. It monitors network and applies rules to allow or disallow connections.
Network Profiles:
Domain: Used when system is connected to organization domain network
Private: intended for trusted networks
public: used for untrusted networks like public wifi.

Linux CLI:
Current Working Directory: pwd
Hidden Files: ls -la
Find Command
whoami
uname
Check disk storage info: df -h
/dev/root is the main disk of the system
tmpfs entries are temporary filesystems stored in RAM, not on the physical disk.
/dev/shm is a shared memory area
/run/user/114 is similar temporary storage for another system user
Linux stores configuration and informational files in /etc directory
cat /etc/os-release (more detailed than uname -a)
uname -a: [system] [hostname] [kernel] [hardware-platform x86/64] [OS Type]

Windows CLI:
Current Working Directory: cd
Hidden files: dir /a
Search across all subfolders: dir /s filename.txt
Read File: type filename.txt
username: whoami (Comes in format: hostname\username)
Name of computer: hostname
Version of windows: systeminfo (Focus on OS Name, version and system type)
Network Information: ipconfig (Focus on IPv4 Address and Default Gateway)

Operating System Security: 
Operating System is layer between applications and hardware.
Security concerns with attacks against CIA triad.
weak AuthN: act of verifying identity. Achieved using - Something you know like password, something you are like fingerprint, something you have like ph. number. Weak AuthN means bruteforce/wordlist attack.
Weak file permissions: follow principle of least privilege - who can access what. Weak file permissions affects confidentiality (unauthorized access) and integrity (unauthorized changes)
malicious programs: trojan horses, ransomwares

Brute Force SSH passwords:
Tool: Hydra
Command: hydra -l USERNAME -P passwords.txt ssh://TARGET_IP

Software basics:
Binary, hexadecimal representations
ASCII, Unicode. ASCII is 7 bit standard. Unicode is U+ABCDE... where ABCDE... is in hex.
U+1F525 for example: takes 17 bits in binary: 1 1111 0101 0010 0101. hence it uses 4 bytes.

Python and Javascript demos were given.

Javascript Demo:
node index.js
try - catch -finally
named imports, object literals - both use {} representations
import * as readline from "node:readline/promises";
import {stdin, stdout} from "node: process";
const rl  = readline.createInterface(){stdin, stdout});
parseInt() - converts input to int

Introduction to networking.
IPv4 uses ICMP protocol
Mac spoofing.
What address is used to identify the start of a network? - Network Address
What address for identify devices in network - host address.
What is the name used to identify the device responsible for sending data to another network? Default Gateway
ARP allows a device to associate its MAC address with an IP address on the network. There is log for this called ARP table.
ARP working: ARP cache.
ARP request, reply.
DHCP : device automatically assigned ip address. 
Start - device has no ip address assigned manually
DHCP Discover - device to DHCP SERVER / SERVERS
DHCP Offer - Server replies back with IP address the device could use

DHCP cycle: DHCP Disover -> DHCP offer -> DHCP request (AFTER IP IS OFFERED) -> DHCP ack
OSI Model
Pieces of info added to data is called data encapsulation.
Inside every network-enabled computer is a Network Interface Card (NIC) which comes with a unique MAC address to identify it.
network layer:
For optimal path use : OSPF + RIP protocols

Transport Layer: TCP / UDP

TCP has error checking in design. Data is sent in small chunks in session layer 5 has been received and reassembled in the same order

UDP is used in ARP and DHCP or video streaming.

Successful connection is called session - session layer

Presentation Layer - format standardisation and translator from one user format to receiver format, data encryption (HTTPS)

Application layer - GUI

Packets and Frames:
Packet - Contains IP header and Payload
Frame - encapsulation with MAC address
IP header: TTL, checksum, source address, destination address
TCP three way handshake - connection based, integrity, synchronization
TCP header: source port, destination port, source IP, destination IP, sequence number, ack anumber, Checksum, data, flag - SYN, ACK, FIN, RST..
FIN-ACK cycle in 4 steps. 
UDP is stateless connection

Port forwarding is configured at the router of a network.
Firewall: Determines what traffic is allowed to enter and exit
Stateful firewalls - entire info from a connection is used. For example - allow first parts of TCP handshake and reject later. If connection from host is bad it will block entire device.
Stateless firewall - Works on individual packets based on static rules set
SNORT software for firewall

VPN - virtual private network
VPN technologies : 
PPP - Used for PPTP, allow authentication and provide encryption of data. VPN work by using private and public certificate (like SSH) - a private key and cert must match for you to connect. 
PPTP - Point to Point Tunneling protocol - allows data from PPP to travel and leave the network
PPTP - easy to setup and supported by most devices, but weakly encrypted
IPSec - encrypt data using IP framework - strong encryption but difficult to setup.

DNS - domain name system
TLD - top level domain - gTLD, ccTLD 
SLD - second level domain tryhackme.com -> tryhackme (63 chars + a-z,0-9,hypen)
subdomain - admin.acd.aff -> admin is subdomain -> 63 chars,a-z,0-9,hyphen 
multiple subdomains split admin.xyz.acd.adff but subdomain length -> 253 chars or less
DNS record types - 
A -> ipv4 , AAAA -> ipv6, CNAME -> resolve another domain : store.xyz.efg -> shops.shopify.com
MX -> mail exchange resolve address of servers handling email for the domain to be queried
TXT records -> potential detect spam/spoof emails

DNS request:
computer -> check local cache if not request to recursive DNS server
recursive DNS server provided by ISP 
if result found send to comp if not query root server
root server -> TLD
TTL determines DNS record time store
An authoritative DNS server is the server that is responsible for storing the DNS records for a particular domain name and where any updates to your domain name DNS records would be made.

Use nslookup to find the CNAME etc record types for the subdomains
Example: nslookup --type=CNAME shop.website.thm
nslookup --type=MX website.thm
Here the mail priority number will be shown. If number is big then it is tried later like backup

URL format:
[scheme][user][host/domain][port][path][query-string][fragment]
http://user:password@tryhackme.com:80/view-room?id=1#task3

Request: [request-method][http-protocol-version]
Example: GET / HTTP/1.1

HTTP requests always end with a blank line to inform the web server that the request has finished.
GET / HTTP/1.1

Host: tryhackme.com
User-Agent: Mozilla/5.0 Firefox/87.0
Referer: https://tryhackme.com/

HTTP Status Codes:
100-199 - Information Response
200-299 - Success
300-399 - Redirection
400-499 - Client Errors
500-599 - Server Errors

IMPORTANT RESPONSE CODES TO REMEMBER:
201 - Created
301 - Moved Permanently
302 - Found
401 - Not Authorised
403 - Forbidden
405 - Method Not Allowed
500 - Internal Service Error
503 - Service Unavailable

Headers:
Request headers:
Host
User-Agent
Content-Length
Accept-Encoding
Cookie

Response Headers:
Set-Cookie
Cache-Control
Content-Type
Content-Encoding

Cookies

Websites:
HTML, Javascript
<script src>
document.getElementById("").innerHTML = ""
HTML Injection: <a href="http://hacker.com"></a>

Load Balancers: 
High traffic. 
Algorithms: round-robin (send request to each server in turn), weighted (checks how many requests a server is currently dealing with and sends to least busy server). 
Health Check- period checks to server to ensure correct running (traffic management)

CDN (Content Delivery Network):
CDN cuts down traffic, hosts staic files for website (JS, images,etc) and host on 1000s of servers
User request -> CDN work to fetch nearest server

Databases: MongoDB, MySQL, MSSQL, Postgres

WAF (Web Application Firewall):
Protect from hacking, DOS, bot-request-prevention. 
Rate limiting

Web Server:
Examples: Apache, Nginx, IIS, NodeJS
Delivers files from root directory 
Nginx, Apache /var/www/html (Linux)
IIS C:\inetpub\wwwroot
Example: Request to http://www.example.com/picture.jpg -> request -> /var/www/html/picture.jpg

Virtual Hosts:
Web server -> host multiple websites with different domain names
Virtual hosts: text based config files
webserver checks hostname requesrted from HTTP HEADERS and matches that against virtual hosts
virtual hosts root directory: different locations

Backend languages: PHP, Python, Ruby, NodeJS, Perl etc.

Basics of PHP:
<? php echo $_GET["name"]; ?>

CIA Triad
System Logs Deleted To Hide Activity => Integrity

Cryptography:
Symmetric Encryption: Same Key used for both encryption and decryption
Example: Alice Encrypts with a shared secret key.
Bob decrypts with the same shared secret key

Assymetric Encryption: Uses a key pair - public and private key
What one key encrypts, the corresponding key can decryption

Example:
Alice Encrypts the message with Bob's Public Key
Bob decrypts the message with Bob's private key
Bob encrypts the message with Alice's Public key
Alice decrypts the message with Alice's Private Key

Rule: 
Encryption = Recipient's Public Key
Decryption = Recipient's Private Key

Asymmetric keys solve the problem of key distribution

hydra -l admin -P passlist.txt www.onlineshop.thm http-post-form
"/login:username=^USER^&password=^PASS^:F=incorrect" -V

Defensive Security:
Prevention: put security controls in place - firewalls, antivirus software, regular patching
Visibility: The ability to see and monitor activity across systems to spot potential issues
Detection: Monitor systems to identify suspicious records, malware, logs, alerts
Mitigation: Action taken during security incident like blocking traffic, isolating affected systems or disabling compromised accounts
Analysis: Investigating what happened, how it happened, which systems were affected by checking logs and evidence
Response: Recovering from incident, improving defenses and reduce the risk of similar attacks in future
Threat: A potential danger, such as a hacker or malware, that could harm systems or data
Risk: The likelihood and potential impact of a threat successfully harming an organizatio


1. Map Client's infrastructure & know what exists
2. Understand how systems could be abused
3. Apply protections to reduce risk

Defender Terms:
1. Threat Anticipation: Review systems aim to protect. Ask - WHAT IF
2. Attack Awareness: Study common attack chains and frameworks
3. Risk Prioritization: Find high value systems and targets
4. Continuous adaptation: threats evolve -> defenses stronger

Map infrastructure:
1. Employee Devices - what if : someone downloads bad software - use antivirus software + regular updates
2. Web server - what if: attackers try to break websites - allow secure communication + safe traffic (filtering)
3. Mail Server - what if : attackers try sending malicious or fake mails - spam filter + scan attachments
4. Firewall - waht if: attackers try to break in - use firewall rules + blocking
5. Outside Internet - what if : external threats come - restrict inbound traffic + monitoring







