# Network Defence

## Module 0: Intro

### Packet Tracer - Logical and Physical Mode Exploration

Packet Tracer Tutored Activity (PTTA) has features that provide hints throughout the activity, at the level that you specify. practice your troubleshooting skills with minimal guidance.
Complete the following objectives:

- Part 1: Investigate the Bottom Toolbar
- Part 2: Investigate Devices in a Wiring Closet
- Part 3: Connect End Devices to Networking Devices
- Part 4: Install a Backup Router
- Part 5: Configure a Hostname
- Part 6: Explore the Rest of the Network

to switch between these modes at any time to compare the differences by clicking the Logical (Shift+L) and Physical (Shift+P) buttons.

## Module 1: Understanding Defence

### Defense-in-Depth

#### Assets, Vulnerabilities, Threats

Cybersecurity analysts must prepare for any type of attack. It is their job to secure the assets of the organization’s network. To do this, cybersecurity analysts must first identify:

- Assets - Anything of value to an organization that must be protected including servers, infrastructure devices, end devices, and the greatest asset, data.
- Vulnerabilities - A weakness in a system or its design that could be exploited by a threat actor.
- Threats - Any potential danger to an asset.

#### Identify Assets

As an organization grows, so do its assets. Consider the number of assets a large organization would have to protect. It may also acquire other assets through mergers with other companies. The result is that many organizations only have a general idea of the assets that need to be protected.
The collection of all the devices and information owned or managed by the organization are assets. The assets constitute the attack surface that threat actors could target. These assets must be inventoried and assessed for the level of protection needed to thwart potential attacks.
Asset management consists of inventorying all assets, and then developing and implementing policies and procedures to protect them. This task can be daunting considering many organizations must protect internal users and resources, mobile workers, and cloud-based and virtual services.
organizations need to identify where critical information assets are stored, and how access is gained to that information. Information assets vary, as do the threats against them. For example, a retail business may store customer credit card information. An engineering firm will store competition-sensitive designs and software. A bank will store customer data, account information, and other sensitive financial information. Each of these assets can attract different threat actors who have different skill levels and motivations.

#### Asset Classification

Asset classification assigns an organization’s resources into groups based on common characteristics. The most critical information needs to receive the highest level of protection and may even require special handling.
A labeling system can be used to determine how valuable, how sensitive, and how critical the information is.

Step 1
Determine the proper asset identification category:

- Information assets
- Software assets
- Physical assets
- Services

Step 2
Establish asset accountability by identifying the owner of each information asset and each piece of software:

- Identify the owner for all information assets.
- Identify the owner for all application software.

Step 3
Determine the criteria for classification.

- Confidentiality
- Value
- Time
- Access rights
- Destruction

Step 4
Implement a classification schema:

- Adopt a consistent way of identifying information to ensure uniform protection and easier monitoring.

#### Asset Standardization

Asset standards identify specific hardware and software products used by an organization.
When a failure occurs, prompt action helps to maintain both access and security. If an organization does not standardize its hardware selection, personnel may need to scramble to find a replacement component. Non-standard environments require more expertise to manage, and they increase the cost of maintenance contracts and inventory.

#### Asset Lifecycle Stages

For cybersecurity specialists, part of the job is to manage information assets and related systems throughout that asset’s lifecycle.
Select the headings to find out more about each stage of an asset’s lifecycle.

##### Procurement

The organization purchases the assets based on the needs identified from data gathered to justify the purchase.
The asset is added to the organization’s inventory.

##### Deployment

The asset is assembled and inspected to check for defects or other problems. Staff perform tests and install tags or barcodes for tracking purposes.
The asset moves from inventory to in-use.Utilization

##### Utilisation

This is the longest stage of the cycle. The asset’s performance is continuously checked. Upgrades, patch fixes, new license purchases and compliance audits are all part of the utilization stage.

##### Maintenance

Maintenance helps to extend an asset’s productive life. Staff may modify or upgrade the asset.

##### Disposal

At the end of the asset’s productive life, it must be disposed of. All data must be wiped from the asset. Disposal may include dismantling an asset for parts. Any parts that can cause an environmental hazard must be disposed of according to local guidelines.

#### Identify Vulnerabilities

Identified e-banking Threats
Threat identification provides an organization with a list of likely threats for a particular environment. When identifying threats, it is important to ask several questions:
• What are the possible vulnerabilities of a system?
• Who may want to exploit those vulnerabilities to access specific information assets?
• What are the consequences if system vulnerabilities are exploited and assets are lost?

Types of eBanking threats

- Insider Attack on the System
- Internal System Compromise
- Stolen Customer Data
- Data Center Destruction
- Data Input Errors
- Phony Transactions

The threat identification for an e-banking system would include:

- Internal system compromise - The attacker uses the exposed e-banking servers to break into an internal bank system.
- Stolen customer data - An attacker steals the personal and financial data of bank customers from the customer database.
- Phony transactions from an external server - An attacker alters the code of the e-banking application and makes transactions by impersonating a legitimate user.
- Phony transactions using a stolen customer PIN or smart card - An attacker steals the identity of a customer and completes malicious transactions from the compromised account.
- Insider attack on the system - A bank employee finds a flaw in the system from which to mount an attack.
- Data input errors - A user inputs incorrect data or makes incorrect transaction requests.
- Data center destruction - A cataclysmic event severely damages or destroys the data center.

Identifying vulnerabilities on a network requires an understanding of the important applications that are used, as well as the different vulnerabilities of that application and hardware. This can require a significant amount of research on the part of the network administrator.

#### Identify Threats

**Defense-in-Depth Approach**
Organizations must use a defense-in-depth approach to identify threats and secure vulnerable assets. This approach uses multiple layers of security at the network edge, within the network, and on network endpoints.
For an example, refer to the figure.
**Defense-in-Depth Approach**
The figure shows an internet cloud connected to router R1 that connects to a firewall. On the other side of the firewall is router R2 that also connects to a cloud labeled lan 1 192 dot 168 dot 2 dot 0. Words at the bottom: A router first screens the traffic before forwarding it to a dedicated firewall appliance, for example, the Cisco ASA.

```diagram
Internet -> R1 -> Firewall -> R2 -> LAN 1 192.168.2.0
```

A router first screens the traffic before forwarding it to a dedicated firewall appliance, for example, the Cisco ASA.

The figure displays a simple topology of a defense-in-depth approach:

- Edge router - The first line of defense is known as an edge router (R1 in the figure). The edge router has a set of rules specifying which traffic it allows or denies. It passes all connections that are intended for the internal LAN to the firewall.
- Firewall - The second line of defense is the firewall. The firewall is a checkpoint device that performs additional filtering and tracks the state of the connections. It denies the initiation of connections from the outside (untrusted) networks to the inside (trusted) network while enabling internal users to establish two-way connections to the untrusted networks. It can also perform user authentication (authentication proxy) to grant external remote users access to internal network resources.
- Internal router - Another line of defense is the internal router (R2 in the figure). It can apply final filtering rules on the traffic before it is forwarded to its destination.

Routers and firewalls are not the only devices that are used in a defense-in-depth approach. Other security devices include Intrusion Prevention Systems (IPS), Advanced Malware Protection (AMP), web and email content security systems, identity services, network access controls and more.
In the layered defense-in-depth security approach, the different layers work together to create a security architecture in which the failure of one safeguard does not affect the effectiveness of the other safeguards.

#### The Security Onion and The Security Artichoke

There are two common analogies that are used to describe a defense-in-depth approach.

##### Security Onion

A common analogy used to describe a defense-in-depth approach is called “the security onion.” As illustrated in figure, a threat actor would have to peel away at a network’s defenses layer by layer in a manner similar to peeling an onion. Only after penetrating each layer would the threat actor reach the target data or system.

Note: The security onion described on this page is a way of visualizing defense-in-depth. This is not to be confused with the Security Onion suite of network security tools.

##### Security Artichoke

The changing landscape of networking, such as the evolution of borderless networks, has changed this analogy to the “security artichoke”, which benefits the threat actor.

Threat actors no longer have to peel away each layer. They only need to remove certain “artichoke leaves.” The bonus is that each “leaf” of the network may reveal sensitive data that is not well secured.

For example, it’s easier for a threat actor to compromise a mobile device than it is to compromise an internal computer or server that is protected by layers of defense. Each mobile device is a leaf. And leaf after leaf, it all leads the hacker to more data. The heart of the artichoke is where the most confidential data is found. Each leaf provides a layer of protection while simultaneously providing a path to attack.

Not every leaf needs to be removed in order to get at the heart of the artichoke. The hacker chips away at the security armor along the perimeter to get to the “heart” of the enterprise.

While internet-facing systems are usually very well protected and boundary protections are typically solid, persistent hackers, aided by a mix of skill and luck, do eventually find a gap in that hard-core exterior through which they can enter and go where they please.

#### Defense in Depth Strategies

If an organization only has one security measure in place to protect data and information, then cybercriminals only need to get past that one single defense to steal information or cause other harm. To make sure data and infrastructure remain secure, an organization should create different layers of protection.
Select the headings to explore each defense strategy.

**Layering**
To make sure data and information remains available, an organization must set up different layers of protection, creating a barrier of multiple defenses that work together to prevent attacks. A good example of layering is an organization storing its top-secret documents on a password-protected server in a locked building that is surrounded by an electric fence.
A layered approach provides the most comprehensive protection because, even if cybercriminals penetrate one layer, they still must contend with several more defenses. Ideally, each layer should be more complicated to overcome!
Defense in depth does not provide an impenetrable shield, but it will help an organization minimize risk by staying one step ahead of cybercriminals.

**Limiting**
Limiting access to data and information reduces the possibility of a security threat. An organization should restrict access so that each user only has the level of access required to do their job.
An organization should have the right tools and settings, such as file permissions, in place to limit access, as well as the right procedural measures, which define specific steps for doing anything that can affect security. For example, a limiting procedure which requires employees to always consult sensitive documents in a room which has CCTV, ensures that they would never remove such documents from the premises.Diversity

**Diversity**
If all defense layers were the same, it would not be very difficult for cybercriminals to succeed in an attack. The layers must be different so that if one layer is penetrated, the same technique will not work on all the others which would compromise the whole system. Furthermore, an organization will normally use different encryption algorithms and authentication systems to protect data in different states.
To accomplish the goal of diversity in defenses, organizations can use security products by different companies as different factors of authentication, such as a swipe card from one company and a fingerprint reader manufactured by a different company — as well as varied security measures, such as time-delay locks on cabinets and supervision by a security staff member upon unlocking it.
Obscurity
Obscuring information can also protect data and information. An organization should not reveal any information that cybercriminals can use to identify which Operating System (OS) a server is running, or the type or make of equipment or software it uses.
Error messages or system information should not contain any details that a cybercriminal could use to determine what vulnerabilities are present. Concealing certain types of information makes it more difficult for cybercriminals to attack.
Simplicity
Complexity does not necessarily guarantee security. If an organization implements complex systems that are hard to understand and troubleshoot, this may backfire. If employees do not understand how to configure a solution properly, such as setting up their account using an unnecessarily complex process, this may make it just as easy for cybercriminals to compromise those systems.
A security solution should be simple from the inside, but complex on the outside.

### Cybersecurity Operations Management

#### Configuration Management

Configuration management refers to identifying, controlling and auditing the implementation and any changes made to a system’s established baseline.
The baseline configuration includes all the settings that you configure for a system which provide the foundation for all similar systems — like a template of sorts.
For instance, those responsible for deploying Windows workstations to users must install the required applications and set up the system settings according to a documented configuration. This is the baseline configuration for Windows workstations within this organization.

Documented configuration resources might include the following:

- Network maps, cabling and wiring diagrams, application configuration specifications
- Standard naming conventions used for computers
- IP schema to track IP addresses

Hardening the operating system is an important part of making sure that systems have secure configurations. Configuring log files along with auditing, changing default account names and passwords, and implementing account policies and file-level access control are all used to create a secure OS.

#### Log Files

A log records all events as they occur. Log entries make up a log file, with each log entry containing all the information related to a specific event. Accurate and complete logs are very important in cybersecurity.
For example, an audit log tracks user authentication attempts, while an access log records details on requests for specific files on a system. Monitoring system logs will therefore help us determine how an attack occurred and which of the defenses deployed were successful — and which were not.
As an increasing number of log files are generated for computer security purposes, organizations should consider a log management process. Management of computer security log data should determine the procedures for the following:

- Generating log files
- Transmitting log files
- Storing log files
- Analyzing log data
- Disposing of log data

#### Operating System Logs and Application Security Logs

Select the headings to find out more about these two types of log files.

Operating System Logs
Operating system logs record events that are linked to actions that have to do with the operating system. System events include the following:

- Client requests and server responses such as successful user authentications
- Usage information that contains the number and size of transactions in a given period of time

Application Security Logs
Organizations use network-based and/or system-based security software to detect malicious activity.
This software generates a security log to provide computer security data. These logs are useful for performing auditing analysis and identifying trends and long-term problems. Logs also enable an organization to provide documentation showing that it complies with laws and regulatory requirements.

#### Protocol Analyzers

e.g. wireshark, EtherApe, TCPdump Ntop, Ettercap, Ngrep, Kismet
Packet analyzers, otherwise known as packet sniffers, intercept and log network traffic.
The packet analyzer captures each packet, looks at the values of various fields in the packet and analyzes its content. It can capture network traffic on both wired and wireless networks.
Packet analyzers perform the following functions:

- Traffic logging
- Network problem analysis
- Detection of network misuse
- Detection of network intrusion attempts
- Isolation of exploited systems

### Security Policies, Regulations, and Standards

#### Business Policies

Business policies are the guidelines that are developed by an organization to govern its actions. The policies define standards of correct behavior for the business and its employees. In networking, policies define the activities that are allowed on the network. This sets a baseline of acceptable use. If behavior that violates business policy is detected on the network, it is possible that a security breach has occurred.

##### Company Policies

An organization may have several guiding policies
These policies establish the rules of conduct and the responsibilities of both employees and employers.
Policies protect the rights of workers as well as the business interests of employers.
Depending on the needs of the organization, various policies and procedures establish rules regarding employee conduct, attendance, dress code, privacy and other areas related to the terms and conditions of employment.

##### Employee Policies

These policies are created and maintained by human resources staff to identify employee salary, pay schedule, employee benefits, work schedule, vacations, and more.
They are often provided to new employees to review and sign.

##### Security Policies

These policies identify a set of security objectives for a company, define the rules of behavior for users and administrators, and specify system requirements.
These objectives, rules, and requirements collectively ensure the security of a network and the computer systems in an organization.
Much like a continuity plan, a security policy is a constantly evolving document based on changes in the threat landscape, vulnerabilities, and business and employee requirements.

#### Security Policy

A comprehensive security policy has a number of benefits, including the following:
• Demonstrates an organization’s commitment to security
• Sets the rules for expected behavior
• Ensures consistency in system operations, software and hardware acquisition and use, and maintenance
• Defines the legal consequences of violations
• Gives security staff the backing of management

Security policies are used to inform users, staff, and managers of an organization’s requirements for protecting technology and information assets. A security policy also specifies the mechanisms that are needed to meet security requirements and provides a baseline from which to acquire, configure, and audit computer systems and networks for compliance.

One of the most common security policy components is an AUP. This can also be referred to as an appropriate use policy. This component defines what users are allowed and not allowed to do on the various system components. This includes the type of traffic that is allowed on the network. The AUP should be as explicit as possible to avoid misunderstanding.
For example, an AUP might list specific websites, newsgroups, or bandwidth intensive applications that are prohibited from being accessed by company computers or from the company network. Every employee should be required to sign an AUP, and the signed AUPs should be retained for the duration of employment.

#### BYOD Policies

Many organizations must now also support Bring Your Own Device (BYOD). This enables employees to use their own mobile devices to access company systems, software, networks, or information. BYOD provides several key benefits to enterprises, including increased productivity, reduced IT and operating costs, better mobility for employees, and greater appeal when it comes to hiring and retaining employees.
However, these benefits also bring an increased information security risk because BYOD can lead to data breaches and greater liability for the organization.
A BYOD security policy should be developed to accomplish the following:
• Specify the goals of the BYOD program.
• Identify which employees can bring their own devices.
• Identify which devices will be supported.
• Identify the level of access employees are granted when using personal devices.
• Describe the rights to access and activities permitted to security personnel on the device.
• Identify which regulations must be adhered to when using employee devices.
• Identify safeguards to put in place if a device is compromised.

#### Regulatory and Standards Compliance

There are also external regulations regarding network security. Network security professionals must be familiar with the laws and codes of ethics that are binding on Information Systems Security (INFOSEC) professionals.
Many organizations are mandated to develop and implement security policies. Compliance regulations define what organizations are responsible for providing and the liability if they fail to comply. The compliance regulations that an organization is obligated to follow depend on the type of organization and the data that the organization handles. Specific compliance regulations will be discussed later in the course.

#### Lab - Document Enterprise Cybersecurity Issues

complete the following objectives:
• Part 1: Record your assessment of Athena's cybersecurity issues.
• Part 2: Record the different types of assets owned by Athena.
• Part 3: List the threats for each asset type.
• Part 4: Recommend mitigation techniques to address each threat.

Scenario
Athena Learning Incorporated is an educational service provider. Athena has two major lines of business: course content creation and online learning services. Athena creates learning content and hosts learning content. Athena also provides internet sales services that enable its partners to charge their students to attend their courses.
Athena employs about 100 people in its headquarters office, and about 5 people each in its London and Singapore offices. Because it provides content and delivery services globally, Athena must comply with diverse privacy and security standards.
Athena serves as custodian for its own content and content that belongs to its partners. That content includes text, graphic, video, and interactive assets. This content is the essential intellectual property of the company. It also manages student account information including student registration, authentication, records, and payment information. Athena manages its own SQL databases, some of which are connected to web portals.
The Athena network consists of mostly MS Windows and Apple IOS clients with a mix of Microsoft and Linux servers to store business and employee records, learning content assets, and financial information, including customer data. The hosts include various PC brands and models of varying age. Different versions of operating systems are in use. Athena uses cloud services to deliver courses to the public, but must house assembled courses on the internal network for creation and editing. When the courses become available, they are mirrored to the cloud. Employees are permitted to use their personal phones and tablets for work. In addition, some employees work from home, but require full network access to do so. Athena also hosts its own DNS, email, and intranet services.
Athena employees use common office application software, custom applications, and tools that have been created internally.
Athena provides access to parts of its internal network to its partners through a secure web portal. Clients are able to preview their course content and deliver course assets to Athena for assembly in the Athena learning management system. Students interact with the cloud-managed learning platform through their web account logins.
In this lab, you will apply your knowledge of cybersecurity threats and mitigation techniques to a corporate setting. You will read about a business, classify its assets, and then list the potential vulnerabilities and threats that the business faces. Finally, you will recommend threat mitigation measures for the threats that you identify.

Instructions

##### Part 1: Record your assessment of Athena's cybersecurity issues.

Study the Scenario above about Athena Learning Incorporated. Focus on identifying the data, software, hardware, and network assets that need to be protected to ensure that company is not impacted by various types of threats that have been discussed in the course so far.
Information/Data Assets
Threats
Mitigation

| Software Assets | Threats | Mitigation |
| --------------- | ------- | ---------- |
|                 |         |            |

| Physical Assets | Threats | Mitigation |
| --------------- | ------- | ---------- |
|                 |         |            |

| Network Assets | Threats | Mitigation |
| -------------- | ------- | ---------- |
|                |         |            |

##### Part 2: Record the different typesof assets owned by Athena.

From the information in the Scenario, and your knowledge of business in general, fill in the first columns of each table with the relevant assets that are owned by Athena. You should have at least three entries in each table.
The different types of assets are defined as follows:
• Information/Data Assets - any data that is used by the company, in any of the three states of data. This data could be Athena’s business data, Athena’s learning content, student sales and learning data, or partner data.
• Software Assets - any software that is used by Athena, including commercial business applications, operating systems, server software, database software, and custom software.
• Physical Assets - the physical devices, equipment, and other property that are used by Athena in the course of their business.
• Network Assets - the types of networks and network connections that are hosted or used by Athena in the course of its business.

##### Part 3: List the threats for each asset type.

a.  Review the information that you have learned in this pathway regarding vulnerabilities and threats.
b.  Complete the second column of the table with threats that could exploit vulnerabilities for each asset that you listed. There is usually more than one threat to each asset.

##### Part 4: Recommend mitigation techniques to address each threat.

Review the information that you have learned so far about ways to mitigate various cybersecurity threats. Complete the third column of the table with mitigation techniques that can be done to avoid or limit the damage caused by each potential threat.
Reflection

1.  Why is it useful to categorize assets when identifying threats and mitigation techniques?
Answer Area

2.  Do some threats have the same or similar mitigation measures? Why is it important to note this?
Answer Area

3.  What have you learned about the application of knowledge of cybersecurity threats and mitigation techniques to the context of a simulated organization?
Answer Area

### Understanding Defence - Summary

#### Defense-in-depth

To prepare for any type of attack, cybersecurity technicians must first identify assets, vulnerabilities, and threats. The collection of all the devices and information owned or managed by the organization are assets. The assets constitute the attack surface that threat actors could target. There are four steps to asset identification and classification: 1. Determine the proper asset identification category., 2. Establish asset accountability by identifying the owner of each information asset and each piece of software., 3. Determine the criteria for classification., and 4. Implement a classification schema. Asset standards identify specific hardware and software products used by an organization. The stages of an assets lifecycle are procurement, deployment, utilization, maintenance, and disposal. Identifying vulnerabilities on a network requires an understanding of the important applications that are used, as well as the different vulnerabilities of that application and hardware. Organizations must use a defense-in-depth approach to identify threats and secure vulnerable assets. This approach uses multiple layers of security at the network edge, within the network, and on network endpoints. There are two common analogies that are used to describe a defense-in-depth approach: the Security Onion and the Security Artichoke. To make sure data and infrastructure remain secure, an organization should create different layers of protection including layering, limiting, diversity, obscurity, and simplicity.

#### Cybersecurity Operations Management

Configuration management refers to identifying, controlling, and auditing the implementation and any changes made to a system’s established baseline. Documented configuration resources can include network maps, cabling/wiring diagrams, app configuration standards, naming conventions and an IP schema. Configuring log files along with auditing, changing default account names and passwords, and implementing account policies and file-level access control are all used to create a secure OS. Management of computer security log data should determine the procedures for the following: generating, transmitting, and storing log files, as well as analyzing and disposing of log data. Operating system logs record events that are linked to actions that have to do with the OS. Organizations use network-based and/or system-based security software to detect malicious activity. This software generates security logs which are useful for performing auditing analysis and identifying trends and long-term problems. Logs also enable an organization to provide documentation showing that it complies with laws and regulatory requirements. Packet analyzers, otherwise known as packet sniffers, intercept and log network traffic. Packet analyzers perform the following functions: traffic logging, network problem analysis, detection of network misuse, detection of network intrusion attempts, and isolation of exploited systems.

#### Security Policies, Regulations and Standards

Business policies define standards of correct behavior for the business and its employees. In networking, policies define the activities that are allowed on the network, setting a baseline of acceptable use. If behavior that violates business policy is detected on the network, it is possible that a security breach has occurred. Most organizations will have company policies, employee policies, and security policies. Security policies are made up of a variety of policies including: Identification and authentication, passwords, Acceptable Use, remote access, network maintenance, and incident handling. BYOD policies are made up of best practices including: password protected access, manual control of wireless connectivity, patches and updates are current, backups are current, enable “Find my Device”, use antivirus software, and use MDM. There are also external regulations regarding network security. Network security professionals must be familiar with the laws and codes of ethics that are binding on Information Systems Security (INFOSEC) professionals.

### Understanding Defence Quiz

## Module 2: System and Network Defence

## Module 3: Access Control

## Module 4:Access Control lists

## Checkpoint Exam 1:

## Module 5: Firewall Technologies

## Module 6: Zone-Based Policy Firewall

## Module 7: Cloud Security

## Module 8: Cryptography

## Checkpoint Exam 2:

## Module 9: Technologies and Protocols

## Module 10: Network Security Data

## Module 11: Evaluating Alerts

## Checkpoint Exam 3:

## Network Defence (NetDef) Course Final Exam
