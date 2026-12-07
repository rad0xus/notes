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





