# Inter-AS MPLS Lab Option B

This repository contains an Inter-AS MPLS topology built and tested in EVE-NG.  
The lab demonstrates Option B for Inter-AS MPLS using ASBRs with next-hop-self and label exchange.  

## How to Use
1. Download the `.unl` file.  
2. Import it into your EVE-NG server.  
3. Start the lab.  
4. Routers will boot with the pre-configured MPLS and BGP settings.  

## Lab Highlights
- MPLS core with OSPF IGP for label distribution  
- Inter-AS Option B with MP-BGP VPNv4 route exchange  
- Use of next-hop-self to simplify reachability between ASBRs  
- Configs demonstrate VRFs, route-target import/export, and redistribution points  

## Learning Goals
- Understand how Inter-AS MPLS Option B is structured  
- Practice troubleshooting BGP route exchange across multiple ASes  
- Visualize how labels and VPNv4 routes are passed between providers  

## Requirements
- EVE-NG Community or Pro edition  
- Cisco vIOS images  
- Basic understanding of MPLS and BGP  

## Author
Patrick Ukponu  
Network Engineer | CCNP | MSc Cybersecurity  
Exploring MPLS, BGP, SD-WAN and NetDevOps automation  
