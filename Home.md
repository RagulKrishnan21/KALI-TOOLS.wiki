
**KALI TOOLS:**

**INFORMATION GATHERING**

**N-MAP:**

Nmap (“Network Mapper”) is an open source tool for network exploration and security auditing. It was designed to rapidly scan large networks, although it works fine against single hosts.
N-map uses raw IP packets in novel ways to determine what hosts are available on the network, what services (application name and version) those hosts are offering, what operating systems (and OS versions) they are running, what type of packet filters/firewalls are in use, and dozens of other characteristics.


![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/374096f1-590c-4430-a47c-73270036fd81)

-sV: This flag represents version, flag which will put forward the version of the software running in the specific port.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/d36e7377-35a0-4aec-b165-8ea6e142db8c)

-p: Displays the actual version of a specific port.

**LEGION:**

It is a comprehensive security toolset specifically developed for pentesting purposes.
Legion is not only a single tool but rather a collection of various security tools and scripts that are packaged together to facilitate penetration testing, vulnerability analysis, and security assessments.
It's often used by security professionals and ethical hackers to identify weaknesses in systems and networks, helping organizations improve their security posture by addressing these vulnerabilities.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/2a7f1e64-77e9-4b06-92af-94d23fefcf1f)

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/ee3a0b5e-3c18-4c7a-9437-9f41eedad70c)

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/b71546a4-f1b2-478a-95fb-08573d27801e)

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/5d01300e-518b-4e7c-9633-cee1593a2724)

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/abc04ef2-da01-4943-9616-7955735f0939)

**Vulnerability Scanning:**

**Nikto Tool:**

Nikto is a widely-used open-source web server scanner, renowned for its capability to uncover potential security vulnerabilities on web servers. Its purpose is to conduct thorough examinations of web servers, aiming to identify prevalent issues and misconfigurations that could be exploited by malicious actors. The tool is specifically crafted to assess the security posture of web servers, pinpointing common vulnerabilities and potential points of exploitation.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/1208cdd9-4183-482a-a783-01b9bce2de4a)

To test the https secure website, we need to add the flag -ssl and to export the scan result we need to add -o flag.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/c44526e7-5b68-402c-aed3-9827b37a90d0)

**Nmap Scripting Engine (NSE):**

The Nmap Scripting Engine (NSE) serves as a robust element within the Nmap (Network Mapper) tool, offering users the ability to automate diverse tasks during network exploration and security scans. NSE enhances Nmap's capabilities by empowering users to execute scripts, extending functionality beyond conventional port scanning. These scripts prove instrumental in acquiring extra details about targeted systems, identifying potential vulnerabilities, and, in some instances, automating the exploitation process. Notably, Nmap Scripts are crafted using the Lua programming language.

Nmap script scan can be done by adding -sC flag to the nmap command.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/60e8a8e5-2d2c-4d9c-9901-e790a357dccf)

**Social Engineering Tools**

The Social Engineering Toolkit (SET) is an open-source framework designed for ethical hacking and penetration testing. It automates various social engineering attacks, including phishing, credential harvesting, and malicious website creation. SET provides a user-friendly interface to perform targeted attacks, helping security professionals assess the susceptibility of individuals or organizations to social engineering tactics. Its features include payload creation, email and SMS spoofing, making it a comprehensive tool for testing and improving security awareness.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/e9a5aeca-cb80-45c2-a327-e546020a5a73)

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/24019c9c-8849-45e7-b963-537bac7fd472)

**Maltego**

Maltego is a powerful open-source intelligence (OSINT) and data visualization tool used for link analysis and information gathering. It enables users to visualize complex relationships between entities on the internet, such as people, organizations, and websites. Maltego aggregates data from various sources, including public databases and social networks, providing a comprehensive view of interconnected information.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/5797a57f-3f10-4ed4-9699-a10abe0584e8)

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/4b97434d-726f-4c3d-a449-2c38613125b6)

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/527ec887-bd0e-47a8-b0a4-b3cb8a49e0c3)

***


**Reporting Tools**

**Pipal**

Pipal serves as a tool for studying and analyzing password data, offering insights into password security by examining lists and patterns. Its functionality aids in recognizing common or weak passwords, contributing to the assessment of overall password strength and potential vulnerabilities..

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/bc18f0eb-3853-487e-a8a8-547d514033e8)

Creating a wordlist password.txt and performing its evaluation using pipal tool.

pipal password.txt

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/a8f6008b-a95a-4361-96d8-b0f2397f3611)

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/7b14a683-6160-41e0-9174-f44f449bc158)

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/aa31e13c-b3fb-483f-a4ef-aa4c7a7c4d48)

**Cutycapt**

Cutycapt is a command-line utility that allows users to capture screenshots of web pages. It utilizes the WebKit rendering engine to convert HTML or web pages into various image formats. Cutycapt is commonly used in scripting and automated processes for generating website thumbnails, monitoring web content, or creating visual archives.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/fa840141-f881-470c-bd23-988c64feed6a)

cutycapt --url=www.google.com --out=google.png

display google.png

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/34a83348-3ed8-4fc7-8803-7cecb2c8e3c0)

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/aac787d8-14b1-45fb-8a53-9c36c53aedbe)

**RecordMyDesktop**

RecordMyDesktop is a screen recording application for Linux that allows users to capture desktop activities and create video recordings. It offers options for recording the entire screen or a specific area, along with audio capture. RecordMyDesktop produces output in the Ogg Theora format and is popular for creating tutorials, demonstrations, or sharing desktop sessions on Linux platforms.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/8c133422-8ec9-40fd-8dba-1198811c24d4)


***
**Forensics**

**Scalpel**

Scalpel is an open-source file carving and data recovery tool used to extract specific file types from corrupted or damaged storage media. Operating at a low level, Scalpel searches for file signatures and headers to reconstruct files, making it effective in retrieving data from fragmented or partially overwritten storage. It is commonly employed in digital forensics and data recovery scenarios where the file system is compromised or inaccessible.

scalpel -h

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/5a5c3fdd-5ae9-44ca-b84b-040bc8cb8d5f)

**Binwalk**

Binwalk is a command-line tool designed for analyzing and extracting information from binary files, including firmware images and other embedded systems data. It identifies file signatures, compression, and encryption within binaries, aiding in reverse engineering and vulnerability analysis. Binwalk is widely used in cybersecurity for examining firmware, identifying hidden files, and uncovering potential security issues in embedded systems and IoT devices.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/8ef10998-fff8-4115-8a0b-9da0d5262c43)

**Bulk Extractor**

Bulk Extractor is a digital forensics tool designed for extracting valuable information from large datasets. It automatically scans files and unstructured data to identify and catalog artifacts such as email addresses, credit card numbers, and other potential evidence. Bulk Extractor is commonly used in cybersecurity and law enforcement investigations to streamline the process of locating critical information within digital evidence.

bulk_extractor -h

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/c68e7f86-419b-4fcf-bff7-80b06d4efab0)

***

***


**Sniffing and Spoofing**

**macchanger**

Macchanger is a command-line tool for changing the MAC (Media Access Control) address of a network interface on a Linux system. It helps enhance privacy and security by allowing users to disguise their device's identity on a network. Macchanger can randomly generate or set a specific MAC address, providing a simple way to avoid tracking and mitigate certain network security risks.

To View the current MAC Address of eth0 type the following command: macchanger -s eth0

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/c795e540-7b88-4bfa-beca-bd7bfc56b900)

To Change the MAC Address of the interface eth0 we need to turn down the eth0 interface, type the following command to perform the mentioned operation: sudo ifconfig eth0 down

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/2f74176e-1d9a-4845-9156-c483b9e56bbe)

To change the Random MAC Address type the following command: macchanger -r eth0

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/396a84cf-5076-4d33-9fab-99c665a7a50f)

To change into specific MAC Address type the following command: sudo macchanger -m 08:00:27:50:85:c8 eth0

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/9951bae9-20a8-4442-be50-db7aea3705d1)


***

**tcpdump**

Tcpdump is a command-line packet analyzer for Unix-like operating systems. It captures and displays network traffic in real-time or saves it to a file for later analysis. Tcpdump allows users to inspect and filter network packets based on various criteria such as protocols, IP addresses, and ports.

To display the total interfaces available in the system, type the following command: tcpdump -D

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/507ed4ab-3fcb-4c34-b319-0d181824fdfc)

To Choose a following interface and capture traffic and save the traffic, type the following command:tcpdump -i eth0 -w sample.pcap

To Display the Captured Packets, type the following command: sudo tcpdump -r sample.pcap

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/2923390b-e4ad-4a80-a421-50cd15f5d3a3)


***


**Wireshark**

Wireshark is a graphical network protocol analyzer that captures and inspects packets on a network in real-time. It provides a user-friendly interface to analyze and display detailed information about the data exchanged between devices. Wireshark supports various protocols, allowing users to troubleshoot network issues, identify security threats, and gain insights into network communication

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/6d9c9f6e-0e6b-47f4-8422-1dc43d6aeeed)

We can any Interface from the list and capture the live network traffic.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/da0b488d-20f1-4bb2-8315-8c4dbabbaab0)

***







***


**Wireless Attacks**

**Wifite**

Wifite is a Python script used for automated wireless auditing and cracking of WEP, WPA, and WPS encrypted networks. It streamlines the process of scanning and attacking wireless networks by automating tasks like capturing handshakes and performing dictionary or brute-force attacks on password security.

![image](https://github.com/RagulKrishnan21/KALI-TOOLS/assets/140303514/f6d72d32-5a5f-4e88-9e5b-923bf4c80f8b)

The Above command will list all the wireless devices we need to choose the device and it performs deauth attack on the clients then captures the handshake and try to crack the password by brute force method.

**Aircrack-ng**

Aircrack-ng is a powerful suite of tools for assessing and cracking Wi-Fi security. It includes utilities for capturing wireless packets, analyzing WEP and WPA/WPA2 handshakes, and performing dictionary or brute-force attacks to recover Wi-Fi passwords. Aircrack-ng is widely used by security professionals and ethical hackers to test the vulnerability of wireless networks, helping improve their security.

First step is to change the wireless adapter to monitor mode, type the following command: airmon-ng start wlan0 

To list all the available networks, type the following command: airodump-ng

We can see Various wifi with BSSID Channel Number, etc. We can select any BSSID and we can monitor it by typing the command: airodump-ng -c 10 --bssid of the network -w interface name

It is showing the information about the station that is connected to us can send the deauthentication codes and capture the handshake. For sending the deauthentication following the command: aireplay-ng -0 2 -a _STATION BSSID_ -c _NETWORK BSSID_ wireless interface. It waits and capture the packet and using the .pcap file we can crack the password.

**Reaver**

Reaver is a command-line tool designed for brute-force attacks on Wi-Fi Protected Setup (WPS) enabled routers. It exploits vulnerabilities in the WPS protocol to recover the router's WPA/WPA2 passphrase. Reaver automates the process by attempting numerous PIN combinations, making it effective against routers with weak or default WPS PINs.

To list all the available networks, type the following command: sudo airodump-ng wlan0mon

From the list of Available devices, Choose and Device with BSSID and we give the input to the reaver and tries to brute force the password.

sudo reaver -i wlan0mon -b 7C:45:D0:0B:60:E8 -v this command will bruteforce password.



