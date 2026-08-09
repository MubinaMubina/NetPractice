*This project has been created as part of the 42 curriculum by mmubina.*

# NetPractice

## Description

NetPractice is an introduction to the basics of **TCP/IP networking**. Through a
browser-based training interface, you configure a series of small-scale (simulated)
networks so that they function correctly. Each level presents a non-functioning
network diagram with one or more objectives stated at the top of the page; you edit
the unshaded fields — **IP addresses**, **subnet masks**, and **routes/default
gateways** — until every device can communicate as required.

The project is solved entirely in the interface (no code to write). The goal is to
build a working understanding of how addressing, subnetting, and routing make a
network function.

There are **10 levels** to complete, and one exported configuration file per level
is submitted.

## Instructions

### Running the training interface

1. Download the project archive from the project's page and extract it into any
   folder.
2. From that folder, run the launcher:

   ```sh
   ./run.sh
   ```

   This starts a local web server and opens the interface in your browser.

3. If `run.sh` does not work, start the server manually and open the page yourself:

   ```sh
   python3 -m http.server 49242        # any free port works
   ```

   Then visit `http://localhost:49242` in your browser.

### Solving the levels

- Enter your **42 intra login** (`mmubina`) on the start page, or use the
  **Evaluation** tab to generate a random configuration.
- For each level, read the objective(s) at the top, then modify the editable
  (unshaded) fields until the network works.
- Click **Check again** to verify your configuration. The logs at the bottom of
  the page explain why a configuration fails (e.g. a missing gateway or an invalid
  IP address).
- When a level is solved, a **Next level** button appears.

### Exporting configurations

> ⚠️ Before moving on from a level, click **Get my config** to download that
> level's configuration, and add it to this repository.

## Submission

- This repository must contain **10 exported configuration files**, one per level,
  placed at the **root** of the repository.
- Only the work in the repository is evaluated.
- You **must** enter your login in the interface before exporting.
- During the defense you must complete **three random levels** within a limited
  time, with **no external tools** allowed (a simple calculator such as `bc` is
  the only tolerated exception).

## Resources

### Networking concepts to study

- **TCP/IP addressing** — IPv4 address structure (32-bit, four octets), binary
  representation, and the network/host split.
- **Subnet masks & CIDR** — how a mask separates the network part from the host
  part; computing network address, broadcast address, and the range of usable
  host addresses; prefix notation (e.g. `/24`).
- **Default gateway & routing** — how a host decides whether a destination is
  local (same subnet) or must be sent to a router; reading and writing routing
  table entries, including the default route `0.0.0.0/0`.
- **Routers and switches** — the difference between forwarding within a subnet
  (switch, layer 2) and routing between subnets (router, layer 3).
- **OSI / TCP-IP layers** — where addressing and routing sit in the model.

### References

- RFC 791 — Internet Protocol — https://www.rfc-editor.org/rfc/rfc791
- RFC 1918 — Address Allocation for Private Internets — https://www.rfc-editor.org/rfc/rfc1918
- Subnetting / CIDR primer — https://en.wikipedia.org/wiki/Subnetwork
- A subnet calculator for practice (training only — **not allowed during defense**) — https://www.subnet-calculator.com/

### Use of AI

AI assistance was used to draft and structure this README and to explain
networking concepts (subnetting, gateway logic, route resolution) while learning.
All level configurations were reasoned through and solved manually in the
interface; AI was not used to auto-generate submitted configuration files, and
every solution can be explained and reproduced by hand.
