# Cisco Packet Tracer Network Assignments

This repository contains two Cisco Packet Tracer practice files for
building and testing computer networks.

## Project files

  File                 Description
  -------------------- ------------------------------------------
  `assignment_1.pkt`   Cisco Packet Tracer network assignment 1
  `assignment_2.pkt`   Cisco Packet Tracer network assignment 2

The `.pkt` files contain the network topologies and device
configurations saved in Cisco Packet Tracer. Open each file in Packet
Tracer to view the exact devices, connections, and settings.

## Requirements

-   Cisco Packet Tracer (a compatible version)
-   A Windows, macOS, or Linux computer that can run Packet Tracer

## How to open and use

1.  Download or clone this repository.
2.  Open Cisco Packet Tracer.
3.  Select **File → Open**.
4.  Choose `assignment_1.pkt` or `assignment_2.pkt`.
5.  Review the topology and inspect the IP configuration of each PC and
    network device.
6.  To test connectivity, open a PC and select **Desktop → Command
    Prompt**.
7.  Run `ping <destination-IP>` using the IP address of another device
    in the topology.
8.  To view packet movement visually, use **Simulation** mode and the
    **Add Simple PDU** tool.

## Basic connectivity checks

From a PC's Command Prompt, use:

``` bash
ipconfig
ping <destination-IP>
```

-   `ipconfig` displays the PC's network configuration.
-   `ping` tests whether the destination device can be reached.

A successful ping usually displays replies from the destination. If it
fails, check the IP address, subnet mask, default gateway (when
required), cable connections, switch/router interfaces, and device power
state.

## Notes

-   IP addresses and device configurations may differ between the two
    assignment files. Check the settings saved in each `.pkt` file
    rather than assuming that both use the same addressing scheme.
-   A successful ping confirms IP connectivity; it does not send a
    custom text/chat message.
-   Save a copy before making changes if you want to preserve the
    original assignment.

## Author

Add your name, course, institution, and submission date here if
required.

## License

These files are shared for learning and educational purposes. Add a
license only if you have the rights to distribute the project files.
