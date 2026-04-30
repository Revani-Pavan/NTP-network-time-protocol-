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
step-1 &&2
setting the clock  and timezoneon R1,R2,R3

<img width="1003" height="238" alt="image" src="https://github.com/user-attachments/assets/b134ceb1-9229-4e79-8aad-4fb55a0c4d4d" />
<img width="1093" height="318" alt="image" src="https://github.com/user-attachments/assets/0a76fa1f-af97-434f-9a9c-c49bdbc5e87c" />
<img width="1287" height="269" alt="image" src="https://github.com/user-attachments/assets/e725a7d2-8461-44a4-bbd9-17b54fb70661" />

step -3
<img width="1344" height="483" alt="image" src="https://github.com/user-attachments/assets/b90ab13e-eb62-4af9-ab37-c643a1e11330" />
startum of 1.1.1.1  is 1 and R1 is 2

step -4
<img width="1509" height="377" alt="image" src="https://github.com/user-attachments/assets/83cd8d9e-15ea-4fd7-9350-10c75448f23a" />
<img width="1419" height="932" alt="Screenshot 2026-04-30 110911" src="https://github.com/user-attachments/assets/f4f7e7e8-9b20-4ef1-98bb-6a03ebe2a369" />
<img width="1592" height="730" alt="image" src="https://github.com/user-attachments/assets/2b065244-8f86-4143-ab29-7569d19c11c2" />




