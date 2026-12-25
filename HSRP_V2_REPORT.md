# LAB REPORT: HSRPv2 Configuration and Gateway Redundancy

## 1. Experiment Title
**Configuration and Verification of Hot Standby Router Protocol (HSRP) Version 2**

## 2. Objective

The objectives of this experiment are:

- Understand the working principle of HSRP.
- Configure HSRPv2 between two routers (R1 and R2).
- Configure a Virtual IP (VIP) address to act as the default gateway for end devices.
- Establish router priority and preemption.
- Verify gateway redundancy through router failure and recovery.
- Understand the relationship between HSRP, ARP, and virtual MAC addresses.

## 3. Tools and Requirements

| Component | Specification |
|---|---|
| Simulation software | Cisco Packet Tracer |
| Routers | 3 × Cisco 2911 |
| Switches | 4 × Cisco 2960-24TT |
| End devices | 2 × PC |
| Redundancy protocol | HSRPv2 |
| Network | 10.0.1.0/24 |

## 4. Network Topology and IP Addressing

The topology consists of two gateway routers (R1 and R2), interconnected through multiple switches. Both routers provide gateway redundancy for the same LAN.

A third router (R3) provides the upstream network connection.

### IP Addressing Scheme

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0 | 10.0.1.253 |
| R2 | G0/0 | 10.0.1.252 |
| HSRP Virtual IP | — | 10.0.1.254 |
| PC1 | NIC | 10.0.1.1 |
| PC2 | NIC | 10.0.1.2 |
| R1 | G0/1 | 203.0.113.1/30 |
| R2 | G0/1 | 203.0.113.5/30 |
| R3 | G0/1 | 203.0.113.2/30 |
| R3 | G0/0 | 203.0.113.6/30 |

**LAN subnet:** 10.0.1.0/24

**Default gateway:** 10.0.1.254 (HSRP Virtual IP)

## 5. Theory

### 5.1 What is HSRP?

Hot Standby Router Protocol (HSRP) is a Cisco-developed First Hop Redundancy Protocol (FHRP) that provides gateway redundancy in an IP network.

Normally, end devices are configured with a single default gateway. If that gateway router fails, devices may lose connectivity to external networks.

HSRP addresses this problem by allowing multiple routers to share a virtual IP address and virtual MAC address.

One router operates as the Active router, forwarding packets, while another operates as the Standby router, waiting to take over if the Active router becomes unavailable.

### 5.2 HSRP Router Roles

- **Active Router:** Forwards packets on behalf of the virtual gateway.
- **Standby Router:** Monitors the Active router and takes over when necessary.
- **Virtual IP:** Shared gateway IP configured on end devices.
- **Virtual MAC:** Virtual Layer 2 address associated with the HSRP group.

### 5.3 HSRP Priority

HSRP uses priority to determine which router becomes Active.

- Default priority: 100.
- Higher priority wins the Active election.
- Lower priority makes a router less preferred.
- Preemption allows a higher-priority router to take over the Active role after recovering.

### 5.4 HSRPv2

HSRP Version 2 provides improvements over Version 1, including an expanded group number range and a different virtual MAC address format.

It uses multicast address 224.0.0.102 for hello messages.

## 6. Experimental Procedure

### Step 1: Verify Initial Connectivity

1. Configure IP addresses on PC1 and PC2.
2. Verify connectivity between the PCs and their respective gateway routers.
3. Attempt to ping the external server at 8.8.8.8.
4. Identify the default gateway currently configured on the PCs.

**Observation:** Record whether external connectivity is successful and identify the gateway used.

### Step 2: Configure HSRPv2

Configure HSRPv2 on R1 and R2.

1. Enable HSRPv2 on the relevant LAN interfaces.
2. Configure the same HSRP group on both routers.
3. Assign the virtual IP address 10.0.1.254.
4. Configure R1 with a priority higher than the default priority of 100.
5. Configure R2 with a priority lower than 100.
6. Enable preemption on both routers.

**Expected result:** R1 should become the Active router, while R2 should operate as the Standby router.

### Step 3: Configure the Virtual IP as the Default Gateway

1. Configure 10.0.1.254 as the default gateway on PC1 and PC2.
2. Ping 8.8.8.8 from both PCs.
3. Verify the HSRP virtual MAC address through the ARP table.

**Observation:** Record the MAC address associated with 10.0.1.254.

### Step 4: Test Active Router Failure

1. Save the configuration on R1.
2. Shut down R1.
3. Wait for HSRP to detect the failure and initiate failover.
4. Ping 8.8.8.8 from PC1 again.
5. Verify whether R2 has assumed the Active role.

**Expected result:** R2 should take over the Active role and continue providing gateway services through the same virtual IP address.

### Step 5: Test Router Recovery

1. Restore R1.
2. Allow HSRP to exchange hello messages and evaluate router priorities.
3. Check the Active and Standby router roles.

**Expected result:** Since R1 has a higher priority and preemption is enabled, it should reclaim the Active role after recovery.

## 7. Verification Commands

The following commands can be used to verify HSRP operation.

| Command | Purpose |
|---|---|
| `show standby brief` | Displays HSRP groups and router states |
| `show standby` | Displays detailed HSRP information |
| `show ip interface brief` | Checks interface status and IP addresses |
| `show ip route` | Displays the routing table |
| `show arp` | Displays IP-to-MAC address mappings |
| `ping 8.8.8.8` | Tests external connectivity |
| `tracert 8.8.8.8` | Examines the packet path |

## 8. Expected Observations

| Test | Expected Observation |
|---|---|
| Initial connectivity | External connectivity depends on the initial gateway configuration |
| HSRP election | R1 becomes Active; R2 becomes Standby |
| Virtual gateway | Both PCs use 10.0.1.254 |
| ARP verification | Virtual IP maps to the HSRP virtual MAC |
| R1 failure | R2 becomes Active |
| Connectivity after failure | PCs retain gateway access through R2 |
| R1 recovery | R1 reclaims Active status because of higher priority and preemption |

## 9. Important Concepts Learned

1. HSRP provides first-hop gateway redundancy.
2. A virtual IP address allows end devices to use a consistent default gateway.
3. Router priority determines the preferred Active router.
4. Preemption allows a higher-priority router to reclaim the Active role.
5. The virtual MAC address allows end devices to communicate with the virtual gateway without needing to know which physical router is currently Active.
6. HSRP failover improves network availability by reducing dependence on a single gateway router.

## 10. Conclusion

This experiment demonstrates the configuration and operation of HSRPv2 using two Cisco routers in a redundant gateway architecture.

By configuring a shared virtual IP address, router priorities, and preemption, gateway redundancy can be achieved without requiring changes to the default gateway configuration of end devices.

The failure and recovery tests demonstrate how HSRP enables another router to assume the Active role when the primary router becomes unavailable and how priority-based preemption restores the preferred router's Active role after recovery.

**Final Result:** To be confirmed after completing the connectivity, ARP, failover, and recovery tests in Cisco Packet Tracer.
