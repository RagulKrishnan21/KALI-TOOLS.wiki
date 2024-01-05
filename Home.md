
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
















