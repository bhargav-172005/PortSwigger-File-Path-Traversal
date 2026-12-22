# PortSwigger – File Path Traversal

# About This Project
This project demonstrates a File Path Traversal vulnerability through a practical lab completed on PortSwigger Web Security Academy.

# Objective
To understand how improper file path validation can allow unauthorized access to files outside the intended application directory.

# Tools Used
- Burp Suite
- PortSwigger Web Security Academy

# Vulnerability
File Path Traversal

# Practical Implementation
1. Configured FoxyProxy with Burp Suite.
2. Intercepted the product image HTTP request.
3. Sent the request to Burp Suite Repeater.
4. Modified the filename parameter.
5. Tested the path traversal payload.
6. Retrieved the Linux `/etc/passwd` file.
7. Verified successful lab completion.

# Results
Successfully demonstrated the File Path Traversal vulnerability and completed the PortSwigger lab.

# Project Evidence

Lab Report:  
[View PDF Report](./File_Path_Traversal_Lab_Report.pdf)

Screenshots:
[View Practical Screenshots](./screenshots/)

# Learning Outcomes
- HTTP request interception
- Burp Suite Repeater
- Web application security testing
- File Path Traversal
- Secure input validation


