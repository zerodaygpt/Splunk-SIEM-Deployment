# Splunk SIEM Deployment & Detect Brute Force Attack
This project focused on using Splunk to collect, index, search, and analyze logs from a Linux operating system to monitor system health, detect threats, and improve incident response readiness. The goal was to simulate real-world log management and analysis as part of a Blue Team operation.

1. OBJECTIVE
    To configure a centralized logging solution using Splunk and perform log analysis on Linux systems by collecting system, authentication, and service logs. The project aimed to develop skills in log parsing, filtering, threat detection, and dashboard creation
   
2. YOUR ROLE
    Act as a Junior SOC Analyst / Log Management Specialist, responsible for configuring log sources, installing the Splunk Universal Forwarder, creating log filters and queries, and presenting actionable insights from the collected logs.

3. STEP-BY-STEP OF YOUR ROLE ACTIVITIES
    1. Installed and configured Splunk Universal Forwarder on the Linux system
        ```bash
        wget -O splunkforwarder-9.4.1-e3bdab203ac8-linux-amd64.tgz
        tar xvzf splunkforwarder.tgz

        # The above command will install all required files in the folder splunkforwarder. Next, we will
        # move this folder to /opt/ path with the command mv splunkforwarder /opt/.
        ```
    2. Set up log forwarding for:
        - /var/log/auth.log (authentication attempts)
        - /var/log/syslog (system logs)
    3. Connected the forwarder to the Splunk Indexer/Search Head
   <img width="800" height="400" alt="image-20250807180321-9f89d69" src="https://github.com/user-attachments/assets/dc6d3d96-491a-4f2b-bc52-9007f150c11a" />

4. Created SPL (Search Processing Language) queries to detect:
    - Failed login attempts
   <img width="800" height="400" alt="image-20250807182105-6onj79d" src="https://github.com/user-attachments/assets/93692909-dfd1-4f98-87f1-8d8ecf5be01b" />

5. Built dashboards to visualize:
   - Password Tagcloud
   <img width="600" height="300" alt="image-20250807183035-e6tb4aj" src="https://github.com/user-attachments/assets/7722298c-2811-4ce5-8c81-a8eee406d659" />
   
   - Top 10 Src IPs
   <img width="300" height="600" alt="image-20250807182942-7zba0ak" src="https://github.com/user-attachments/assets/f1556a40-c13c-4df9-b81b-afb9a7b06ee9" />
   
    - Log volume by source and type
   <img width="300" height="300" alt="image-20250807183225-1ir5dwn" src="https://github.com/user-attachments/assets/3f55794c-31b9-4ab5-a343-58b43a0db23d" />
   <img width="500" height="500" alt="image-20250807183258-2vo6hx2" src="https://github.com/user-attachments/assets/0dd0814b-007b-4b1e-a4cc-06f1e26e74c8" />
7. Generated alerts for unusual patterns
    - 10 failed logins from the same IP in 1 minute
    - GEO location outside a specific area/country
8. KEY TECHNOLOGIES USED
    - Splunk Enterprise / Splunk Free
    - Splunk Universal Forwarder
    - Linux (Ubuntu)
    - Log Files: /var/log/auth.log, /var/log/syslog
    - SPL (Search Processing Language)
9. EVALUATION
    - Successfully detected and visualized failed login attempts.
    - Configured dashboards and alerts in Splunk.
    - Demonstrated understanding of Linux log formats and log parsing.
    - Met project expectations in log ingestion, filtering, and reporting.
10. WHAT WENT WELL?
     - Smooth installation of Splunk forwarder and log forwarding.
     - Effective use of SPL for real-time queries and dashboards.
     - Identified brute force login attempts and suspicious system activity.
11. WHAT WERE THE MAIN CHALLENGES?
     - Tuning out log noise and irrelevant system events
     - Define a threshold to trigger the alert in terms of business need
     - Building meaning and visualizing a one-stop dashboard
12. MAIN LEARNING POINTS
     - Understanding how Linux logs work and where critical security events are stored
     - Gaining hands-on experience in configuring Splunk and using SPL queries
     - Learning the fundamentals of log-based threat detection and monitoring
