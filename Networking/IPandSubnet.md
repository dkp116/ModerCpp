# IP Addresses and Subnetting

## 1. What is an IP address?

An **IP (Internet Protocol) address** is a numerical identifier assigned to a device's network interface. It allows devices to identify each other and communicate across a network, including the internet.

There are two main versions of IP addresses:

- **IPv4:** Uses 32 bits and is written as four decimal numbers separated by full stops. Example: `192.168.1.1`.
- **IPv6:** Uses 128 bits and is written using hexadecimal numbers. Example: `2001:db8::1`.

IP addresses allow devices to communicate with each other. However, an IP address does not necessarily have to be unique across the entire internet, as private IP addresses can be reused in different local networks.

## 2. What is a subnet?

A **subnet (subnetwork)** is a smaller logical network within a larger network.

Subnets divide networks into smaller sections, making it easier to organise devices and manage network traffic.

Each subnet has a range of IP addresses that devices can use.

For example, a home network might contain:
- Router: `192.168.1.1`
- Laptop: `192.168.1.2`
- Phone: `192.168.1.3`
- Printer: `192.168.1.4`

These devices can communicate with each other because they belong to the same subnet.

## 3. What is a subnet mask?

A **subnet mask** determines which part of an IP address represents the network portion and which part represents the host portion.

- **Network portion:** Identifies which network/subnet the device belongs to.
- **Host portion:** Identifies an individual device within that subnet.

Subnet masks are used to determine the range of IP addresses available within a subnet.

## 4. Understanding CIDR notation

CIDR stands for **Classless Inter-Domain Routing**.

An example of an IP address with CIDR notation is:

`192.168.1.1/12`

The `/12` is called the CIDR prefix.

IPv4 addresses contain 32 bits in total.

The `/12` means:
- First 12 bits = Network portion.
- Remaining 20 bits = Host portion.

The subnet mask is therefore:

**Binary:**
`11111111.11110000.00000000.00000000`

**Decimal:**
`255.240.0.0`

The number after the `/` tells us how many bits are allocated to the network portion.

## 5. Calculating the network address

The **network address** identifies the subnet that an IP address belongs to.

To calculate it, we perform a bitwise AND operation between the IP address and the subnet mask.

Example:

IP address: `192.168.1.1/12`

Subnet mask: `255.240.0.0`

We need to perform the AND operation on each corresponding binary bit.

For the second octet:

```text
IP:       168 = 10101000
Mask:     240 = 11110000
                    --------
AND result:         10100000
```

The AND operation follows one simple rule:

**The result is 1 only when BOTH bits are 1. Otherwise, the result is 0.**

Convert the binary result back into decimal:

`10100000 = 128 + 32 = 160`

Therefore, the network address is:

**192.160.0.0**

## 6. Calculating the broadcast address

A **broadcast address** is used to send a message to all devices within a particular subnet.

To calculate the broadcast address:

1. Start with the network address.
2. Keep all network bits unchanged.
3. Change all host bits to 1.

Our example uses `/12`, meaning:
- First 12 bits = Network portion.
- Remaining 20 bits = Host portion.

Network address in binary:

```text
11000000.1010|0000.00000000.00000000
```

Change all host bits to 1:

```text
11000000.1010|1111.11111111.11111111
```

Convert back into decimal:

**Broadcast address: 192.175.255.255**

## 7. Calculating the usable IP address range

We now know:

- Network address: `192.160.0.0`
- Broadcast address: `192.175.255.255`

The usable IP address range is everything between these two addresses.

| Description | IP address |
|---|---|
| Network address | `192.160.0.0` |
| First usable IP | `192.160.0.1` |
| Last usable IP | `192.175.255.254` |
| Broadcast address | `192.175.255.255` |

The network address and broadcast address are normally reserved and cannot be assigned to individual devices in a standard IPv4 subnet.

A `/12` subnet contains:
- 1,048,576 total IP addresses.
- 1,048,574 usable host addresses.

## 8. Understanding the difference between the three addresses

A useful analogy is to imagine a road with lots of houses.

- **IP address:** Identifies an individual house.
- **Network address:** Identifies the road that the house belongs to.
- **Broadcast address:** Sends a message to every house on that road.

In networking:
- The network address identifies the subnet.
- An individual IP address identifies a device's network interface.
- The broadcast address allows a message to be sent to all devices within that subnet.

**Remember:**
- Network address = Identifies the subnet.
- IP address = Identifies an individual device.
- Broadcast address = Communicates with all devices in the subnet.

This allows you to find the private ip of you device and then via NAT Network Address Translation from the router we get a public ipadreess.