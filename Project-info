# project description

the project simulates a company with two branches: HQ and Branch Office

Head office (HQ)

hq contains 6 departments

it :50 devices
hr :20 devices
sales :100 devices
guests :60 devices
managment :5 devices
servers :10 devices

from servers there is dhcp & dns server and http server

branch office

branch office contains 2 departments

it branch : 5 devices

sales : 30 devices

# Simulation Note

for simplicity i used only 2 PCs per department and 2 servers for servers department 
to demonstrate the network design, VLANs, communication, and routing without creating a large topology

#project objectives

isolate each department using VLANs

enable communication between different departments

connect the branch office to the HQ 

connect the HQ to the ISP router

use VLSM to efficiently allocate IP

the project start with the network 192.168.0.0/23

# Challenges Faced

# challenge 1:VLAN Configuration

After dividing the network into VLANs I needed to divide router interface into subinterfaces according to thw number of VLANs

Each sub-interface had its own IP to allow communication between different networks

another challenge was configuring a separate DHCP Pool for each VLAN

# challenge2: VLSM Subnetting

initially i allocated the subnets randomly

i later realized that the correct way is to allocate subnets in descending order

starting with largest network and ending with smallest that help to reduce ip address wastage

because each subnet block must start at a valid network address based on its block size

# challenge 3 :connecting different networks

one of the challenges was connecting the different networks through routers

each interface connecting two routers must have an ip address belonging to the same subnet as the nightboring router's interface

also instead of using OSPF i used static routing

this required configuring 

the destination network
the next hop ip address of the router connected to that network

The same routing information had to be configured in the opposite direction to ensure return connectivity

# Lessons Learned

Always allocate VLSM subnets in descending order
starting with the largest network to minimize IP address wastage

When designing VLANs
account for the router's subinterface IP address as an additional host address

Make sure to configure the required router subinterfaces according to the number of VLANs

When configuring DHCP pools
make sure the starting IP address is at least one address higher than the default gateway

Always ensure that interfaces connecting two routers belong to the same subnet
