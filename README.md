Overview
This project simulates a real-world enterprise Active Directory environment using Windows Server.  
It demonstrates how to design, deploy, and manage a multi-domain infrastructure with enterprise-grade services
Project Scenario
- Designed a multi-domain Active Directory topology:
  - Primary Domain Controller: `abc.local`
  - Additional Domain Controller for redundancy
  - Child Domain for branch structure  

- Configured core services:
  - DNS for name resolution
  - Group Policy Objects (GPOs) for security enforcement
  - RDP (Remote Desktop Protocol) for remote access

- Deployed a Web Server (IIS)hosting an internal application.
 ⚙️ Features Implemented
- Centralized user authentication and identity management  
- Organizational Units (OUs) with tailored security policies  
- GPOs applied:
  - Desktop background policy  
  - Deny Control Panel access  
  - Deny removable devices
  -  Fixed desktop background wallpaper policy 
- Installed required applications (e.g., Firefox for clients)  
- Enabled Remote Desktop Access to the web server  

---

 🌐 Outcome
The project reflects enterprise IT practices by integrating:
- Identity and access management  
- Service availability and redundancy  
- Centralized security enforcement  
- Web application hosting  

This provides a scalable and secure environment similar to what is used in real organizations.
