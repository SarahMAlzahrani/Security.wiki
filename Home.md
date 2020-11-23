# literature survey
list good resources for deep understand the research area
`Keywords: OS hardening, Internet-of-Things, and security enhancement.
info obtain through google scholar  `

## 5 top journal/conferences: 
1. ACM Symposium on Computer and Communications Security
2. IEEE Transactions on Information Forensics and Security	
3. USENIX Security Symposium
4.  IEEE Symposium on Security and Privacy	
5.  Network and Distributed System Security Symposium (NDSS)

## 5 top papers (citations)
1. [Deep Learning with Differential Privacy](https://scholar.google.com/scholar?oi=bibs&cluster=11431158613977668861&btnI=1&hl=en) 1074
2. [Making Smart Contracts Smarter](https://scholar.google.com/scholar?oi=bibs&cluster=6432151063640337580&btnI=1&hl=en) 842
3. [Privacy-Preserving Deep Learning](https://scholar.google.com/scholar?oi=bibs&cluster=13974194320253379739&btnI=1&hl=en) 713
4. [On the Security and Performance of Proof of Work Blockchains](https://scholar.google.com/scholar?oi=bibs&cluster=2633281357893947888&btnI=1&hl=en) 713
5. [Model Inversion Attacks that Exploit Confidence Information and Basic Countermeasures](https://scholar.google.com/scholar?oi=bibs&cluster=10385497389494553370&btnI=1&hl=en) 581

## 5 top researchers (H Index) (label:computer_security)
1. [Dan Boneh](https://scholar.google.com/citations?hl=en&user=MwLqCs4AAAAJ)
2. [Detmar Straub](https://scholar.google.com/citations?hl=en&user=YMWhx1gAAAAJ)
3. [Adrian Perrig](https://scholar.google.com/citations?hl=en&user=n-Oret4AAAAJ)
4. [Jonathan Smith](https://scholar.google.com/citations?hl=en&user=aF8rREMAAAAJ)
5. [David Wagner](https://scholar.google.com/citations?hl=en&user=67kghxAAAAAJ)


# 5 research papers to be reviewed 
* [Building Hardened Internet-of-Things Clients with Language-Theoretic Security](https://ieeexplore.ieee.org/abstract/document/8227297)
* [System Hardening and Security Monitoring for IoT Devices to Mitigate IoT Security Vulnerabilities and Threats](http://itiis.org/digital-library/manuscript/file/21691/TIISVol12No2-22.pdf)
* [Protecting IoT from Mirai botnets; IoT device hardening](http://proc.conisar.org/2017/pdf/4518.pdf)
* [Testing And Hardening IoT Devices Against the Mirai Botnet](https://ieeexplore.ieee.org/abstract/document/9138887)
* [Internet of Things Device Hardening Using Shodan.io and ShoVAT: A Survey](https://ieeexplore.ieee.org/abstract/document/8834072)


***
[Building Hardened Internet-of-Things Clients with Language-Theoretic Security](https://ieeexplore.ieee.org/abstract/document/8227297)

### Problems/Pains
 Unprincipled input handling in IoT clients has caused vulnerabilities
### Aims/Objectives
Build LangSeccompliant IoT clients in order to build secure input-handling 
### Methodology/Approach
Applying the Language-theoretic Security (LangSec) philosophy
### Implementation/prototyping or data collection/access
### Validation and outcome
After experience the implementation, it is efficient to  handle large datasets of sequential XMPP and MQTT messages
### Contribution


# Review of a research paper
In the paper, " Building Hardened Internet-of-Things Clients with Language-theoretic Security," the authors discuss about unprincipled input handling that has caused vulnerabilities in the Internet of Things (IoT). They tried to address this problem by presenting a methodology to build secure input-handling functionality for application-layer IoT protocols by applying the Language-theoretic Security (LangSec) philosophy. Finally, they tested their client on the XMPP and MQTT protocols. Their client correctly recognizes all valid messages with respect to CPU time. From my perspective, this paper is well addressing the widespread problem of unprincipled input handling in IoT clients where they focused on the popular application-layer IoT protocols and the recently known vulnerabilities in IoT protocols.