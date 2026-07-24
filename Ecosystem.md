This page collects external projects that use ION or are in the ION ecosystem.

<!--
Might break these categories up more
Might need more columns in some of these
-->

## Remote access

### Command execution

| Name | Description | ION version |
| --- | --- | --- |
| [bpsh][ion-dtn-contrib] | An SSH-like remote shell that runs commands on a remote node over BPv7, in the spirit of `ssh` but built for store-and-forward DTN links. | 4.1.4 |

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

### MQTT

| Source | ION version |
| --- | --- |
| [ION-DTN-CONTRIB/mqtt] | 4.1.4 |
| [samograsic][ion-mqttcla] | ? |

### QUIC

| Source | ION version |
| --- | --- |
| [ION-DTN-CONTRIB/quic] | 4.1.4 |

<!-- Keep these sorted alphabetically -->
[dtnc]: https://github.com/250MHz/dtnc
[dtnnr]: https://github.com/nasa-jpl/dtnnr
[ion-config-tool]: https://github.com/nasa-jpl/ion-config-tool
[ion-net-model]: https://github.com/nasa-jpl/ion-network-model
[ion-dtn-contrib]: https://github.com/zebastian/ION-DTN-CONTRIB
[ion-dtn-contrib/mqtt]: https://github.com/zebastian/ION-DTN-CONTRIB/tree/master/CLA/mqtt
[ion-dtn-contrib/quic]: https://github.com/zebastian/ION-DTN-CONTRIB/tree/master/CLA/quic
[ion-mqttcla]: https://github.com/samograsic/ion-mqttcla
[spacezilla]: https://github.com/Cal-State-LA-Capstone/SpaceZilla-DTN-OVER-CFDP