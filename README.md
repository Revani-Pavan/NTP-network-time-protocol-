# NTP-network-time-protocol-

NTP: The Heartbeat of Network Consistency

Overview

In a distributed network, having a different time on every device is a recipe for chaos. Network Time Protocol (NTP) is the industry standard for synchronizing the clocks of network devices to a single, accurate time source. It operates on UDP port 123.

Why Do We Use NTP?

Without accurate time, managing and securing a network becomes nearly impossible. Here is why it is a non-negotiable requirement for any enterprise:

Log Correlation & Digital Forensics: If an attack occurs at 10:00 AM, but your firewall says 9:45 AM and your server says 10:15 AM, you cannot reconstruct the timeline. For forensic investigations, synchronized timestamps are the only way to prove the sequence of events.

Security Certificates: Digital certificates (used for HTTPS, VPNs, and 802.1X) have strict "valid from" and "expiration" dates. If a router’s clock is off, it might reject a perfectly valid certificate, breaking your encrypted tunnels.

Authentication Protocols: Protocols like Kerberos rely on timestamps to prevent "replay attacks." If clocks drift more than a few minutes apart, users will be unable to log in to the domain.

Network Maintenance: Automated backups, scheduled script executions, and update windows rely on a consistent clock to trigger correctly across the entire infrastructure.

<img width="1303" height="812" alt="Screenshot 2026-04-30 100234" src="https://github.com/user-attachments/assets/d7b45cab-4bf9-467a-b05f-bb09b30d4a73" />

LAB
<img width="1517" height="1020" alt="image" src="https://github.com/user-attachments/assets/640f2995-0047-43c8-9182-eabc669c8741" />
step-1
setting the clock on R1,R2,R3
<img width="773" height="276" alt="image" src="https://github.com/user-attachments/assets/079782d9-911a-41de-a1b2-a600be174fd5" />

step -2


