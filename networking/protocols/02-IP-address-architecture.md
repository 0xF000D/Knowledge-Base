- When devices are connected to global internet, they are assigned an address that must be coordinated so as not to duplicate other addresses in use on the network.
- For private networks, the address assigned to any machine must be unique within that private network.
- Normal individual users typically receive IP addresses from ISPs (Internet Service Provider).
- IPv4 -- 32 bits (4 bytes) -- each byte separated by a dot -- 0-255

### IPv6
- IPv6 -- 128 bits (16 bytes) -- 4x Ipv4 -- blocks separated by colon `:` -- 8 blocks -- each block contains 4 hexadecimal characters -- Some rules when writing IPv6 addresses:
  - leading zeros need not be written -- 0800 --> 800.
  - blocks of all zeros can be omitted and replaced by the notation `::` -- this should be used only once in the address
  - IPv4-mapped IPv6 address: `::ffff:10.0.0.1` represents the IPv4 address `10.0.0.1` -- block immediately preceding the IPv4 part of the address has the value `ffff`
  - A conventional notation: the low-order 32 bits of the IPv6 address can be written using the dotted-quad notation -- The IPv6 address `::0102:f001` is therfore equivalent to the address `::1.2.240.1` -- This is called IPv4-compatible IPv6 address.
- `http://[2001:0db8:85a3:08d3:1319:8a2e:0370:7344]:443/` -- `[]` brackets are used so that the `:` colons of IPv6 address are not confused with the colon between IP address and port
- In IPv6 addresses, hexadecimal characters must be lowercase
- IP address which is assigned to the network interface card of a PC and is unique in the world is called unicast address.

### Classful addressing
- IPv4 addresses are divided into classes A-E -- Each class is identified by the initial bits of the address (0 for class A, 10 for class B, 110 for class C and so on)
 - Class D is for multicast addresses
 - Class E remains reserved
 - Classes A, B and C are for unicast addresses
 - Class A -- no. of networks: 128 -- no. of hosts in each network: 16,777,216 -- initial 8 bits for network and the last 24 bits for hosts -- 0.0.0.0–127.255.255.255
 - Class B -- no. of networks: 16,384 -- no. of hosts in each network: 65,536 -- 128.0.0.0–191.255.255.255
 - Class C -- no. of networks: 2,097,152 -- no. of hosts in each network: 256 -- 192.0.0.0–223.255.255.255
- In general, the first and last address of any network range is not available -- the first address is default gateway and the last address is broadcast address

### Subnet addressing
- A network number is assigned which is then divided into subnetworks by site admins
- In the earlier days (1980s), the problem was that we have to assign a complete network of one of the three classes (A, B and C) which was then divided into subnetworks by site admins. i.e. There was no mechanism to assign half or some part of class A network to someone.
  - A Class B network can have 65,536 hosts. Let's say we have someone who has 100,00 hosts so class B network is not sufficient for him so we have to assign him class A network but class A network has more than 16M hosts which is a waste of a lot IP addresses
- Each subnet can support `[2^(no. of host bits) - 2]` hosts. The first and last address are not available generally. The first is for default gateway and the last is for broadcast
- In subnet addressing, a site admin can reserve some host bits for subnet ID and allow the remaining bits for hosts. For example: 

![Class B subnetting example](images/class-B-subnetting.png)

![Another example for class B subnetting](images/another-class-B-subnetting-example.png)

- Subnet mask is the thing that tells you how many bits are for network ID and how many bits are for host ID. The bits of IP address corresponding to 1 bits in subnet mask form network ID and bits of the IP address corresponding to the 0 bits in subnet mask are for host ID. For example: a subnet mask of 255.255.255.0 says that the first 24 bits are for network ID and the last 8 bits are for host ID.
- The router must be aware of where to find the subnet ID in the IP address. This is where subnet masks are used.

![IPv4 subnet mask examples in various formats](images/IPv4-subnet-masks-examples.png)

- Subnet masks are a purely local matter at the site.

### Variable-length Subnet masks

![Variable length subnet masks](images/variable-length-subnet-masks.png)

### Broadcast Addresses
- In each IPv4 network/subnetwork, a special address is reserved to be the subnet broadcast address. It is the last address of that network/subnetwork. All the host bits are set to 1.
- For example: the subnet broadcast address for the subnet `128.32.1.0/24` is `128.32.1.255`. A datagram using this type of address as its destination address has also been known as *Directed Broadcast*.
- Directed broadcasts were found to be a big problem from security point of view.
- In addition to the subnet broadcast address, the *special-use* address `255.255.255.255` is reserved as the *local net broadcast* (also called *limited broadcast*), which is never forwarded by routers.

### Scope of an IPv6 address
- The scope of an IPv6 address refers to the portion of the network where it can be used.
- Examples of scopes include:
  - **Node-local**: The address can be used only for communication on the same computer.
  - **Link-local**: Used only among nodes on the same network link or IPv6 prefix.
  - **Global**: Internet-wide.

### CIDR (Classless Inter-Domain Routing)
- Solved the problem that we have to assign entire network of some class to someone as it was wasting a lot of addresses.
- CIDR masks are not limited to a site but are instead visible to the global routing system.

![CIDR Examples](images/CIDR-examples.png)

- Removing the classful structure of IP addresses made it possible to allocate IP address blocks in a wider variety of sizes.

### Hierarchical Routing
- This is the technique to keep the routing tables in the router, small and yet they maintain the shortest-path routes to all destinations in the internet.

![Hierarchical Routing](images/hierarchical-routing.png)

- The top router on the left, in order to know a next hop for every possible destination, it needs an entry for all the routers "below" it in the tree. For any other destination, it simply routes to the cloud labeled "Other parts of the network". This results in a total of 9 entries.
- While any router on the right (including the top one) require only three entries.

### Aggregation
- In the internet context, the hierarchical routing idea can be used in a specific way to reduce the number of internet routing entries that would be required otherwise. This is accomplished by a procedure known as *route aggregation*. It works by joining multiple numerically adjacent IP prefixes into a single shorter prefix (called an *aggregate* or *summary*) that cover more address space.

![Aggregation](images/aggregation.png)

### Special-Use addresses

![Special-Use addresses table](images/special-use-addresses.png)

### Private IPv4 addresses
- The IPv4 private addresses are very common in home networks and for the internal networks of moderately sized and large enterprises. They are frequently used in combination with *Network Address Translation(NAT)*, which rewrites IP addresses inside IP datagrams as they enter the internet.

### IPv4-embedded IPv6 Addresses

![IPv4-embedded IPv6 addresses](images/IPv4-embedded-IPv6-address.png)

- Embedding the IPv4 address `198.51.100.16` with the well-known prefix produces the address `64:ff9b::198.51.100.16`.

### Multicast Addresses
-
