*This project has been created as part of the 42 curriculum by luida-cu.*

# NetPractice

## Description

NetPractice is a hands-on networking project that introduces the fundamentals of TCP/IP addressing through a series of simulated network configuration exercises. The goal is to build a solid understanding of how IP addresses, subnet masks, default gateways, and routing work together to enable communication between hosts across different networks.

The project consists of 10 progressive levels. Each level presents a non-functioning network diagram and one or more objectives (for example, "host A must be able to reach host B"). The task is to identify the misconfigurations and fix them by editing the available fields — IP addresses, subnet masks, and entries in routing tables — until the network behaves as required.

No code is written for this project. The whole exercise is about reasoning correctly about addressing and routing.

## Instructions

### Running the training interface

1. Download the archive attached to the project's page on the intranet.
2. Extract the files into a folder of your choice.
3. From that folder, run the launch script:
   ```sh
   ./run.sh
   ```
4. A local web server starts and the NetPractice interface opens automatically in the default browser.

If `run.sh` does not work for any reason, the server can be started manually with Python:
```sh
python3 -m http.server 49242
```
Then open `http://localhost:49242` in the browser. The port number is arbitrary; any free port can be used.

### Solving and exporting each level

- Enter the intranet login in the field provided on the welcome page. This is required so that the moulinette can verify the configuration against the user's own generated levels.
- For each level, modify the unshaded (editable) fields until the configuration is correct.
- Use the **Check again** button to validate the current configuration. The logs panel at the bottom of the page explains why a configuration is rejected (missing gateway, unreachable network, duplicate IP, multiple interface match, etc.).
- Once a level is solved, click **Get my config** to download the configuration file for that level.
- A **Next level** button appears after each successful level.

### Submission

- The 10 exported configuration files (one per level) must be placed at the root of this Git repository.
- The login entered in the training interface must match the intranet login of the author.
- Only files inside the repository will be evaluated during the defense.

During the defense, three random levels must be solved live within a limited amount of time, without external tools (a basic calculator such as `bc` is tolerated).

## Resources

### Networking concepts studied

- **TCP/IP addressing**: the structure of an IPv4 address (four octets, 32 bits), the separation between network and host parts, the distinction between private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) and public ranges, and reserved ranges that cannot be assigned to hosts (loopback `127.0.0.0/8`, link-local `169.254.0.0/16`, multicast, etc.).
- **Subnet masks and CIDR notation**: the relationship `block size = 256 - mask octet`, how to derive the network address, the broadcast address and the usable host range from an IP and a mask, and how to recognise when two addresses are in the same subnet.
- **Default gateways**: how a host decides whether a destination is on its own subnet (delivered directly) or off-subnet (forwarded to its gateway), and the requirement that the gateway must itself be on the host's own subnet.
- **Routers and switches**: the role of each device — switches operate within a single broadcast domain at Layer 2, while routers connect different IP networks at Layer 3. The fundamental rule that all interfaces of a single router must be in different, non-overlapping IP networks.
- **Static routing**: routing tables made of `(destination prefix, gateway)` entries, the longest-prefix match rule, and the distinction between specific routes and the default route `0.0.0.0/0`. Route aggregation (supernetting) when several adjacent networks can be summarised in a single entry.
- **OSI model layers**: a working understanding of Layer 2 (Ethernet, switches, broadcast domains) and Layer 3 (IP, routers, routing decisions), and how a packet traverses both as it moves across a network.

### External references

- RFC 791 — Internet Protocol specification.
- RFC 1918 — Address Allocation for Private Internets.
- Cisco Networking Academy introductory material on subnetting and routing fundamentals.
- The "Get my config" output of each NetPractice level itself, which is invaluable for understanding the simulator's view of the network.

### Use of AI

AI tools (Claude) were used during this project for:

- Clarifying TCP/IP and subnetting concepts that were not fully covered in the assignment material, in particular the arithmetic behind non-trivial masks (/25, /26, /27, /28, /29, /30) and how to identify which "block" an IP falls into.
- Reading the simulator's log output and explaining what each error message means (`destination does not match any route`, `multiple interface match`, `duplicate IP`, `invalid default route`, `loop detected`, etc.) so that I could correct the configuration myself rather than guess.
- Reviewing alternative correct solutions and reasoning about which one is more elegant or more realistic (for example, comparing route aggregation against multiple specific routes, or choosing between different mask sizes for a point-to-point link).

AI was not used to produce final configurations blindly. Every level was solved by reasoning through the topology, and the resulting configurations can be reproduced and explained manually during the defense.
