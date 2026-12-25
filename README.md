# NetPractice

## Description

NetPractice is an introduction to the basics of computer networking. The project is a browser-based training interface that simulates small networks (hosts, routers, switches and the links between them). Each level shows a broken network diagram and one or more goals, for example "host A must be able to communicate with host C".

The goal is to make every network work by editing only the unshaded fields of the diagram:

- the **IP address** of each interface,
- the **subnet mask** of each interface,
- the **routing table** of each host and router (destination network => gateway).

The networks are fictitious and simulated. No real network is configured. The project covers 10 levels of increasing difficulty, and the exported configuration of each solved level is included in this repository.

### Concepts practised

- Reading and writing IPv4 addresses and subnet masks (dotted decimal and CIDR notation).
- Computing the network address, broadcast address and range of usable host addresses.
- Making sure two devices on the same link share the same subnet, and that each has a unique address.
- Configuring a default gateway and static routes so traffic can leave a subnet.
- Understanding how routers connect different networks and how switches connect devices within one network.

## Instructions

### 1. Run the training interface

1. Open the folder of the NetPractice training interface.
2. In that folder, run:

   ```sh
   ./run.sh
   ```

   This starts a local web server and opens the interface in your browser.
3. If `run.sh` does not work, start the server manually and open the page yourself:

   ```sh
   python3 -m http.server 49242
   ```

   Then go to `http://localhost:49242` (you may choose another port).

### 2. Solve the levels

1. In the **Training** tab, enter a login (`mmubina` here). This is required, because the configuration is generated and checked for this login.
2. Edit the unshaded fields until the goals at the top of the page are met.
3. Click **Check again** to verify your configuration. The log at the bottom of the page explains what is wrong (missing gateway, invalid IP, no matching route, etc.).
4. Click **Next level** once the level is solved.

The **Evaluation** tab generates random levels and is useful for extra practice.

### 3. Export the configurations

After solving each level, and **before** moving to the next one, click **Get my config** to download the configuration file for that level.

### 4. Repository contents

- `level1.json` to `level10.json`: the exported configuration of each solved level.
- `net_practice/` and `net_practice.1.9.tgz`: the training interface, which is third-party software with its own licence (`net_practice/License`).

## Resources

### Networking concepts studied

- **TCP/IP addressing**: IPv4 addresses, network and host portions, private and public ranges.
- **Subnet masks**: dotted-decimal and CIDR notation (for example `/24` = `255.255.255.0`, `/30` = `255.255.255.252`), network address, broadcast address, usable host range.
- **Default gateways**: the router interface used by a host to reach other networks (route `0.0.0.0/0`), which must be in the same subnet as the host.
- **Routers and switches**: routers forward packets between different networks using routing tables; switches connect devices inside one network.
- **Routing tables**: static routes made of a destination network and a next-hop gateway.
- **OSI layers**: the OSI model and how IP addressing (layer 3) and routing relate to the layers above and below it.

### References

- RFC 791, *Internet Protocol*: https://www.rfc-editor.org/rfc/rfc791
- RFC 1918, *Address Allocation for Private Internets*: https://www.rfc-editor.org/rfc/rfc1918
- RFC 4632, *Classless Inter-domain Routing (CIDR)*: https://www.rfc-editor.org/rfc/rfc4632
- Wikipedia, *Subnetwork*: https://en.wikipedia.org/wiki/Subnetwork
- Wikipedia, *Default gateway*: https://en.wikipedia.org/wiki/Default_gateway
- Wikipedia, *OSI model*: https://en.wikipedia.org/wiki/OSI_model

### Use of AI

AI (Claude) was used for:

- Summarising the project requirements and explaining what has to be done.
- Explaining networking concepts (subnet masks, gateways, routing) so that they could be studied and then understood without the tool.
- Drafting the structure of this README.

AI was **not** used to solve the levels or to produce the exported configuration files. The configurations were worked out by hand in the training interface. All AI-generated text was reviewed, and everything in this repository can be explained by its author.
