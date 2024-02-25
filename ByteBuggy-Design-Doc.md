<div class="block block-h1" data-pm-slice="1 1 []"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><h1 data-id="829876b9-dbda-45a3-9944-dab849431a4f"><strong>

Software Design Documentation

</strong></h1></div></div><div class="block block-table"><div class="block-tool-drag" draggable="true"></div><div class="block-content">
Product Name ByteBuggy| Design Document: Ethical Hacking Mobile IoT Device
-- | --
Date Updated | 08FEB24
Written By | Eddie Brito, Luca Freitas, Subhan Mohammad, Nick Rudd

</div></div><div class="block block-h2"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><h2 data-id="59b1247a-655b-48d6-b5d7-74ff1de95865"><strong>

Introduction

</strong></h2></div></div><div class="block block-ul"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><ul><li><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p><strong>

Purpose:</strong> Describe the project's goal to demonstrate the vulnerabilities in IoT devices through ethical hacking practices.

</p></div></div></li><li><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p><strong>

Scope:</strong> Outline the project's scope, including WiFi penetration, Man-in-the-Middle (MitM) attacks, and controlling a compromised IoT device.

</p></div></div></li><li><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p><strong>

Audience:

</strong> 

Cybersecurity students, professionals, and ethical hackers.

</p></div></div></li></ul></div></div><div class="block block-h2"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><h2 data-id="d6d78350-c699-4828-8b2b-af56ec11dde2"><strong>

Legal and Ethical Considerations

</strong></h2></div></div><div class="block block-ul"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><ul><li><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p><strong>

Compliance:

</strong> 

Detail the legal requirements and ethical guidelines governing the project.

</p></div></div></li><li><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p><strong>

Permissions:

</strong> 

Explain the process for obtaining consent from all involved parties.

</p></div></div></li><li><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p><strong>

Security Measures:

</strong> 

Describe precautions to prevent unauthorized use and ensure the project does not harm any unintended targets.

</p></div></div></li></ul></div></div><div class="block block-h2"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><h2 data-id="d70285a6-9792-40dd-9e71-264f70edbfa0"><strong>

Project Requirements

</strong></h2></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Hardware Requirements:

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>        

Raspberry Pi (Model specifications)

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>        

RC car chassis

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>        

External WiFi dongle (Model specifications)

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>        

Power bank (Capacity and output specifications)

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Software Requirements:

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>        

Raspberry Kali OS

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>        

Aircrack-ng

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>        

Node-RED

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>        

Drivers for the WiFi dongle

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Functional Requirements:

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>        

Ability to scan and identify vulnerable WiFi networks.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>        

Capability to conduct MitM attacks.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>        

Interface for controlling compromised IoT devices.

</p></div></div><div class="block block-h2"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><h2 data-id="8ddbe445-119f-4963-8977-380a2953e49e"><strong>

System Architecture

</strong></h2></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Overview: Provide a high-level diagram of the system's architecture, showing the Raspberry Pi's connection to the RC car, WiFi dongle, and power bank.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Component Interaction: Explain how the Raspberry Pi communicates with the WiFi dongle, conducts attacks, and interfaces with Node-RED for device control.

</p></div></div><div class="block block-h2"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><h2 data-id="555cab68-82b9-4acf-9c35-8a8d19579543"><strong>

Implementation Plan

</strong></h2></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Setup and Configuration: Step-by-step instructions for assembling the hardware, installing software, and configuring tools.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

WiFi Penetration: Algorithm or pseudocode for the script using Aircrack-ng to hack WiFi networks.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

MitM Attack: Overview of the MitM attack strategy, including packet interception and modification.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Node-RED Control: Guide for setting up Node-RED flows to control the hacked IoT device.

</p></div></div><div class="block block-h2"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><h2 data-id="cd2fc3c8-c651-4a50-92fb-5f4b50a5211d"><strong>

Testing and Validation

</strong></h2></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Testing Strategy: Outline the approach for testing each component and the entire system.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Validation Criteria: Define success criteria for each test, including successful WiFi penetration, MitM attack execution, and IoT device control.

</p></div></div><div class="block block-h2"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><h2 data-id="7f8c1d21-5368-47dd-b60b-b00e9cee315a"><strong>

User Documentation

</strong></h2></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Operation Manual: Provide detailed instructions for operating the system, including ethical hacking guidelines.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Troubleshooting Guide: Offer solutions for common issues encountered during setup or operation.

</p></div></div><div class="block block-h2"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><h2 data-id="7b621396-cbf3-4608-8932-d57433614e1c"><strong>

Security and Safety Measures

</strong></h2></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Project Security: Describe measures taken to secure the project from unauthorized access or misuse.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Safety Protocols: Detail protocols to ensure the project does not inadvertently harm networks or devices.

</p></div></div><div class="block block-h2"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><h2 data-id="5b16fdf2-694e-4c01-8ad9-9a3919e55dec"><strong>

Conclusion

</strong></h2></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Summary: Recap the project's objectives, highlighting its importance in cybersecurity education.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

Future Work: Discuss potential expansions or iterations, including new techniques or technologies to explore.

</p></div></div><div class="block block-h2"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><h2 data-id="070f164f-5982-4862-9435-78c0b2b8a212"><strong>

Appendices

</strong></h2></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

A: Legal and Ethical Guidelines: Document with detailed legal and ethical standards relevant to the project.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

B: Hardware and Software Specifications: Detailed list of all hardware and software used, including models, versions, and configurations.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p>    

C: Reference Materials: List of resources, tutorials, and documentation referenced during the project development.

</p></div></div><div class="block block-p"><div class="block-tool-drag" draggable="true"></div><div class="block-content"><p></p></div></div>