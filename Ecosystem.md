This page collects external projects that use ION or are in the ION ecosystem.

<!--
Might break these categories up more
Might need more columns in some of these
-->

## Remote access

### Command execution

| Name | Description | ION version |
| --- | --- | --- |
| [bpsh][ion-dtn-contrib/bpsh] | An SSH-like remote shell that runs commands on a remote node over BPv7, in the spirit of `ssh` but built for store-and-forward DTN links. | 4.0.0 - 4.2.0 |
| [bpcmd][ion-dtn-contrib/bpcmd] | An `inetd`-style daemon that treats each delivered bundle payload as a command line, runs it if a whitelist permits, and returns its standard output to the sender. | 4.0.0 - 4.2.0 |
| [bptun][ion-dtn-contrib/bptun] | IP over Bundle Protocol through a TUN interface. | 4.0.0 - 4.2.0 |

## Data transfer

### File transfer

| Name | Description | ION version |
| --- | --- | --- |
| [SpaceZilla] | A PySide6 GUI application for managing DTN file transfers using CFDP. | 4.1.4-a.2 |

### Raw data

| Name | Description | ION version |
| --- | --- | --- |
| [dtnc] | A utility reminiscent of OpenBSD netcat. | 4.1.4 |

## Configuration

| Name | Description |
| --- | --- |
| [DTN Node Registry][dtnnr] | Database to track general characteristics of nodes with an HTTP API and web app. |
| [ION Config Tool][ion-config-tool] | Command line and browser interfaces for creating and editing configuration files. |
| [ION Network Model][ion-net-model] | Graphical tool to create and edit a network of hosts, IP address assignment, and connections and captures them in a JSON model file which can be read by the ION Config Tool. |

## Convergence Layer Adapters

### Mail (SMTP/POP3)

| Name | Description | ION version |
| --- | --- | --- |
| [ION-DTN-CONTRIB/mail] | A Bundle Protocol v7 convergence layer adapter pair that carries bundles as email: bundles are sent with SMTP and received by polling a POP3 mailbox. This enables store-and-forward delivery over ordinary mail infrastructure, including intermittently-connected mailboxes. The design follows IBR-DTN's e-mail convergence layer, adapted to ION and BPv7. mailclo — output daemon (SMTP sender); mailcli — input daemon (POP3 poller) | 4.0.0 - 4.2.0 |

### MQTT

| Name | Description | ION version |
| --- | --- | --- |
| [ION-DTN-CONTRIB/mqtt] | A Bundle Protocol v7 convergence layer adapter pair that carries bundles over an MQTT broker, enabling direct or store-and-forward delivery through standard MQTT infrastructure. | 4.0.0 - 4.2.0 |
| [samograsic][ion-mqttcla] | A fully functional MQTT-based Convergence Layer Adapter (CLA) for NASA/JPL's ION Delay-Tolerant Networking (DTN) implementation. This adapter enables DTN bundle transmission and reception over MQTT protocol. | ? |

### MySQL / MariaDB

| Name | Description | ION version |
| --- | --- | --- |
| [ION-DTN-CONTRIB/mysql] | A Bundle Protocol v7 convergence layer adapter pair that uses a MySQL/MariaDB server as a shared bundle mailbox. Several ION nodes can point at one server; each node picks up only the bundles addressed to it, so a single pair of tables multiplexes many links. | 4.0.0 - 4.2.0 |

### QUIC

| Name | Description | ION version |
| --- | --- | --- |
| [ION-DTN-CONTRIB/quic] | A Bundle Protocol v7 convergence layer adapter that carries bundles over QUIC, implementing the QUICCL protocol of [draft-caini-dtn-quiccl](https://datatracker.ietf.org/doc/draft-caini-dtn-quiccl/) (QUICCLv1). Built on [ngtcp2](https://github.com/ngtcp2/ngtcp2) with the GnuTLS crypto backend. | 4.0.0 - 4.2.0 |

### TCPV4

| Name | Description | ION version |
| --- | --- | --- |
| [ION-DTN-CONTRIB/tcpv4] | A Bundle Protocol v7 convergence layer adapter implementing TCPCL version 4, [RFC 9174](https://www.rfc-editor.org/rfc/rfc9174.html), over TLS 1.3 (GnuTLS or Mbed TLS). | 4.0.0 - 4.2.0 |

<!-- Keep these sorted alphabetically -->
[dtnc]: https://github.com/250MHz/dtnc
[dtnnr]: https://github.com/nasa-jpl/dtnnr
[ion-config-tool]: https://github.com/nasa-jpl/ion-config-tool
[ion-net-model]: https://github.com/nasa-jpl/ion-network-model
[ion-dtn-contrib]: https://github.com/zebastian/ION-DTN-CONTRIB
[ion-dtn-contrib/bpcmd]: https://github.com/zebastian/ION-DTN-CONTRIB/tree/master/APP/bpcmd
[ion-dtn-contrib/bpsh]: https://github.com/zebastian/ION-DTN-CONTRIB/tree/master/APP/bpsh
[ion-dtn-contrib/bptun]: https://github.com/zebastian/ION-DTN-CONTRIB/tree/master/APP/bptun
[ion-dtn-contrib/mail]: https://github.com/zebastian/ION-DTN-CONTRIB/tree/master/CLA/mail
[ion-dtn-contrib/mqtt]: https://github.com/zebastian/ION-DTN-CONTRIB/tree/master/CLA/mqtt
[ion-dtn-contrib/quic]: https://github.com/zebastian/ION-DTN-CONTRIB/tree/master/CLA/quic
[ion-dtn-contrib/mysql]: https://github.com/zebastian/ION-DTN-CONTRIB/tree/master/CLA/mysql
[ion-dtn-contrib/tcpv4]: https://github.com/zebastian/ION-DTN-CONTRIB/tree/master/CLA/tcpv4
[ion-mqttcla]: https://github.com/samograsic/ion-mqttcla
[spacezilla]: https://github.com/Cal-State-LA-Capstone/SpaceZilla-DTN-OVER-CFDP