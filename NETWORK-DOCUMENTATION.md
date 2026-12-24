## 5. VLAN Configuration

### Objective

The main objective of VLAN implementation was to logically separate the company's departments into different networks using VLANs.

Each department was assigned a separate VLAN ID to organize network traffic and create network segmentation.

### VLAN Assignment

| VLAN ID | Department | Assigned Ports |
|---|---|---|
| 10 | IT | Fa0/1 - Fa0/2 |
| 20 | HR | Fa0/3 - Fa0/4 |
| 30 | Sales | Fa0/5 - Fa0/6 |
| 40 | Guests | Fa0/7 - Fa0/8 |
| 50 | Management | Fa0/9 - Fa0/10 |
| 60 | Servers | Fa0/11 - Fa0/12 |

### Verification

The following command was used to verify VLAN creation and port assignments:

```
show vlan brief
```

All six VLANs were successfully created and showed an active status.

### Result

Each department was assigned to its own VLAN, providing logical network segmentation at the switch level.

![image alt](https://github.com/Mark-Azmy/Networking-project---packet-tracer/blob/main/Screenshot%202026-12-25%20005524.png)

### Trunk Configuration

Port `Fa0/13` was configured as a trunk port to carry traffic from multiple VLANs over a single physical link.

**Trunk Details:**

- Port: Fa0/13
- Encapsulation: IEEE 802.1Q
- Native VLAN: 1
- Status: Trunking
- Allowed and Active VLANs: 1, 10, 20, 30, 40, 50, 60

**Verification:**

```bash
show interfaces trunk
```

The output confirmed that the trunk was operational and all required VLANs were active and forwarding.
![image alt](https://github.com/Mark-Azmy/Networking-project---packet-tracer/blob/main/Screenshot%202026-12-25%20005653.png)


### Inter-VLAN Routing (Router-on-a-Stick)

To enable communication between different VLANs, Router-on-a-Stick was implemented on the HQ router.

Six subinterfaces were configured on the physical interface `GigabitEthernet0/0`, with each subinterface assigned to a specific VLAN.

#### Subinterface Configuration

| Subinterface | IP Address | VLAN ID |
|---|---|---|
| G0/0.10 | 192.168.0.1 | 10 |
| G0/0.20 | 192.168.0.65 | 20 |
| G0/0.30 | 192.168.0.129 | 30 |
| G0/0.40 | 192.168.1.65 | 40 |
| G0/0.50 | 192.168.1.129 | 50 |
| G0/0.60 | 192.168.1.145 | 60 |

Each subinterface acts as the default gateway for its corresponding VLAN.

#### Verification

The following command was used to verify the interface status and assigned IP addresses:

```bash
show ip interface brief
```

All six subinterfaces showed an `up/up` status, confirming that their interfaces and line protocols were operational.

![image alt](https://github.com/Mark-Azmy/Networking-project---packet-tracer/blob/main/Screenshot%202026-12-25%20005859.png)

## DHCP Configuration

### Objective

A centralized DHCP server was configured at the Head Office to automatically assign IP addresses and network configuration to devices across the different departments in both branches.

### DHCP Pool Configuration

Separate DHCP pools were created for each department.

Each pool contains:
- Default Gateway.
- DNS Server Address.
- Starting IP Address.
- Subnet Mask.
- Maximum Number of Users.

### DNS Configuration

All DHCP pools were configured to provide the DNS server address:

`192.168.1.146`

### Verification

The DHCP configuration was verified by checking the assigned IP addresses and network settings on client devices.

The purpose was to ensure that devices receive the correct IP address, subnet mask, default gateway, and DNS server according to their assigned network.

![image alt](https://github.com/Mark-Azmy/Networking-project---packet-tracer/blob/main/Screenshot%202026-12-25%20010130.png)

### DHCP Verification

DHCP functionality was tested using a client device in the HR department.

The client was configured to obtain its network settings automatically using DHCP.

**Assigned Network Configuration:**

| Parameter | Assigned Value |
|---|---|
| IP Address | 192.168.0.67 |
| Subnet Mask | 255.255.255.224 |
| Default Gateway | 192.168.0.65 |
| DNS Server | 192.168.1.146 |

**Result:**

The client successfully obtained its network configuration from the DHCP server, confirming that the HR DHCP pool was working correctly.

![image alt](https://github.com/Mark-Azmy/Networking-project---packet-tracer/blob/main/Screenshot%202026-12-25%20010411.png)

## DNS & HTTP Configuration and Verification

### DNS Configuration

A DNS server was configured at the Head Office to resolve the domain name:

`www.markazmy.com`

The domain was mapped to the IP address of the hosted web server.

### HTTP Configuration

An HTTP server was configured to host a simple HTML webpage named:

`mark.html`

### Verification

The test was performed from a client device in the HR department using the Packet Tracer web browser.

The following URL was entered:

`http://www.markazmy.com/mark.html`

### Result

The webpage was successfully loaded and displayed the message "HELLO".

This confirmed successful DNS resolution, HTTP connectivity, and communication between the HR VLAN and the Servers VLAN.
![image alt](https://github.com/Mark-Azmy/Networking-project---packet-tracer/blob/main/Screenshot%202026-12-25%20010559.png)


## Branch-to-HQ Connectivity Testing

### Objective

The purpose of this test was to verify network connectivity between the IT department in the Branch Office and the IT department at the Head Office.

### Test Details

- Source: IT Branch
- Destination: IT Department (HQ)
- Destination IP: `192.168.0.3`
- Test Command: `ping 192.168.0.3`

### Results

| Parameter | Result |
|---|---|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packet Loss | 0% |
| Connectivity | Successful |

### Conclusion

The test confirmed successful communication between the Branch Office and the Head Office, demonstrating that routing between the two networks was functioning correctly.

![image alt](https://github.com/Mark-Azmy/Networking-project---packet-tracer/blob/main/Screenshot%202026-12-25%20010919.png)

### HQ-to-Branch Connectivity Test

A reverse connectivity test was performed from the IT department at the Head Office to a device in the Branch Office.

**Test Details:**
- Source: IT Department (HQ).
- Destination: IT Branch.
- Destination IP: `192.168.1.195`.
- Command: `ping 192.168.1.195`.

**Results:**

| Parameter | Result |
|---|---|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packet Loss | 0% |
| Connectivity | Successful |

**Conclusion:**

The successful reverse ping test confirmed bidirectional connectivity between the Head Office and the Branch Office.

![image alt](https://github.com/Mark-Azmy/Networking-project---packet-tracer/blob/main/Screenshot%202026-12-25%20011035.png)



