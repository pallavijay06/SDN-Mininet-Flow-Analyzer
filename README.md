# SDN Mininet Flow Table Analyzer

## Student Details
- Name: Pallavi J  (PES1UG24CS313) 

## Objective
To implement and analyze Software Defined Networking (SDN) using Mininet and POX controller, and observe flow table behavior.

## Tools Used
- Mininet  
- POX Controller  
- Open vSwitch  
- Ubuntu 22.04  

## Implementation Steps

### 1. Start Controller
python3 pox.py openflow.of_01 forwarding.l2_learning

### 2. Start Mininet (Single Switch)
sudo mn --controller=remote

### 3. Generate Traffic
pingall / h1 ping h2

### 4. Check Flow Table
sudo ovs-ofctl dump-flows s1

## Multi-Switch Topology
sudo mn --topo linear,3 --controller=remote --switch ovs,protocols=OpenFlow10

### Generate Traffic:
h1 ping h3

### Check Flow Tables:
sudo ovs-ofctl dump-flows s1
sudo ovs-ofctl dump-flows s2
sudo ovs-ofctl dump-flows s3

## Observations
- Initially, the flow table is empty  
- After traffic, flow rules are dynamically installed  
- Packet count (n_packets) shows active rules  
- In multi-switch topology, each switch installs rules based on its role  

## Conclusion
This project demonstrates how SDN controllers dynamically manage network behavior through flow rules, improving flexibility and control in networking.

## Output
Screenshots of:
- Flow table before traffic  
- Flow table after traffic  
- Multi-switch topology  
- Flow tables of s1, s2, s3
  
## Key Learning
- Understanding SDN architecture  
- Flow table analysis  
- Controller-switch interaction  
- Multi-switch communication  
