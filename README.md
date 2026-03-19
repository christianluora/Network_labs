LAB REQUIREMENTS
  1) 3 access switches
  2) 2 distribution switches
  3) 1 router

OBJECTIVES
Create a 3 tier network which is reliable, secure and scale as per required. The lab empahsizes on both layer 2 switching 
at the end host and distribution layer and layer3 routing at the core 
The major point of focus on the layer2 is between the access and distribution layer 
  -Spanning Tree Protcol to be used effectively to ensure common layer 2 problems are rarely reoccuring i.e Broadcast storms
  -VLANs at the end host to separate traffic from diffrent vlans 
  -Spanning tree ToolKit features like root guard, loopguard, portfast and bpdu guard where they apply and the role they play
  -Ether Channel between the distribution layer to improve bandwidth capacity and how STP interacts with it
  -Inter VLAN routing between hosts in diffrent departments
Layer 3 though not implemented yet will emphasize on the following:
  -OSPF within a single area 
  -ACLS to separate what kind of traffic can access certain services 
  -NAT translation of IP address from private to public and vice versa 
  -DHCP for leasing of IP addresss

CASE STUDY
While the three tier architecture is widely used in organisations, network architectures have evolved to cope with the challenges
that the old three tier architecture causes.One of the major challenges with the three tier architecture is the layer 2 switches used 
at end host are limited to only switching, so the size of layer2 in the network remains big and hard to solve incases where we have
broadcast storms which can span across all the switches creating a huge downtime on the users 
To resolve the issues with the old 3 tier achitecture here are some of the new trends
-Pushing layer 3 to access
-Reduce STP depedency
-Use ECMP at core 

CHALLENGES IN THE LAB
The lab itself is not complete the challenge now is at access and distribution where STP is not working as expected. The vlans have 
been load balanced but you will observe that all the links on the distribution are blocking especially the ones that are carrying 
traffic of that respective vlan.

SUMMARY
I intend to do another lab with the new 3 tier design architecture to highlight some of the mjor benefits of the new architecture
compared to the current lab design.

#Topology and configuration will be added as the lab evolves



  

