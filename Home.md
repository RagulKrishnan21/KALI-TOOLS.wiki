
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











