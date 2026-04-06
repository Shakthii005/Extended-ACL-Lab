# Extended ACL Lab — Traffic Filtering & Network Security

## 🔹 Overview
Designed and troubleshot a multi-router network implementing Extended ACLs to control and filter traffic between internal networks and simulated external servers.

## 🔹 Topology
![Topology](topology.png) <img width="1903" height="819" alt="image" src="https://github.com/user-attachments/assets/af926116-a6bf-4d88-a5ba-6d58c40b5fc3" />

## 🔹 Network Design
- Multiple LAN segments → 10.x.x.x, 11.x.x.x, 172.16–172.20.x
- External Servers:
  - Instagram → 180.0.0.10
  - Facebook → 180.0.0.20
- Multi-router topology (R1–R6)

## 🔹 Key Configurations
- Extended ACLs based on:
  - Source IP
  - Destination IP
  - Protocol (ICMP, TCP, etc.)
- Applied ACLs on router interfaces (inbound/outbound)

## 🔹 Verification
![Verification](verification.png) <img width="1244" height="705" alt="image" src="https://github.com/user-attachments/assets/f0438b85-22a1-44d8-b5cb-fd606c6f2391" />
<img width="1261" height="698" alt="image" src="https://github.com/user-attachments/assets/cfcdf847-ee1a-4127-bf72-077a0ba56d0f" />
<img width="1245" height="690" alt="image" src="https://github.com/user-attachments/assets/0488692e-4436-4b10-9dcc-7b44ffe3a3c0" />
<img width="1248" height="731" alt="image" src="https://github.com/user-attachments/assets/2ce115df-86df-4ca1-9894-f584ac21930b" />



- Allowed traffic successfully reaches permitted servers
- Blocked traffic denied as per ACL rules
- Connectivity validated using ping tests

## 🔹 Troubleshooting Performed
- Used `show access-lists` to verify ACL hit counts
- Identified incorrect rule placement/order
- Debugged packet drops using traffic flow analysis
- Verified correct interface placement of ACLs

## 🔹 Learning Outcome
- Gained strong understanding of ACL logic and rule processing
- Learned importance of ACL placement (close to source)
- Developed skills in debugging network security policies
