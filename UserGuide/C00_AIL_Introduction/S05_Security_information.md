---
doctype: UserGuide
part: "Getting started"
chapter: AIL_Introduction
section: Security_information
module_tag: null
product: Aurora-Imaging-Library-user-guide
version: 1200
path: "UserGuide / Getting started / AIL_Introduction / Security information"
---

# Security information

This section provides security information for Aurora Imaging Library.

## Distributed Aurora Imaging Library

To help maintain secure communication when using [Distributed Aurora Imaging Library](../C66_Distributed_AIL/ChapterInformation.md), it is recommended to use an SSH tunnel (SSH tunneling is also known as SSH port forwarding). SSH tunnels securely forward network traffic through an encrypted connection between a client and a server using the Secure Shell (SSH) protocol. Services and ports can be relayed through this encrypted tunnel.

When using a local connection with Distributed Aurora Imaging Library, it is recommended to use the shared memory option instead of a TCP/IP connection.

## Default open ports and firewalls

The following table lists the default open ports and firewall information for Aurora Imaging Library. Based on the installation options you select, Aurora Imaging Library automatically creates the required rules in the default Windows firewall. If you use a different or third-party firewall, you must open these ports yourself. Although some ports are configurable (you can override the default), it is recommended to keep the default settings when possible. If you change a port, update your firewall rules accordingly.

| Port | Protocol | Program | Description |
| --- | --- | --- | --- |
| 51142 | TCP | centralserver.exe | This is the default port for the Aurora Imaging Library license server (network licensing). For more information, refer to the [License server](../C72_Distribution_and_licensing/S11_Additional_licensing_notes_License_server.md) topic. This port is configurable. To override the default, use the setup command line on the server and Aurora Imaging Configurator (AILConfig) for clients. |
| 51100 - 54100 | TCP | localclient.exe | This is the default range of ports for the local license client (licensing for Aurora Imaging Library applications on that computer). For more information, see [License server](../C72_Distribution_and_licensing/S11_Additional_licensing_notes_License_server.md). This port defaults to 51100 and is assigned dynamically, trying each port in the 51100-54100 range until an available one is found. This range of ports is not configurable. |
| 57000-57009 | TCP | ailnetworkserver.exe | This is the default range of ports for multiple cluster mode, which lets the Distributed Aurora Imaging Library server connect to several independent controlling applications. In this mode, the server uses this range of ports for connections made after the initial connection. For more information, see [Cluster modes and port range](../C66_Distributed_AIL/S03_Preparing_computers_for_Distributed_AIL.md). This range of ports is configurable. To override the default, use Aurora Imaging Configurator (AILConfig). |
| 57010 | TCP | ailnetworkserver.exe | This is the default port for control mode. When in the controlling configuration, the Distributed Aurora Imaging Library server listens on this port for new connection requests, such as to fetch system information (sysinfo) through Distributed Aurora Imaging Library (DAIL). For more information, see [Managing network connections and ports](../C66_Distributed_AIL/S03_Preparing_computers_for_Distributed_AIL.md). This port is configurable. To override the default, use Aurora Imaging Configurator (AILConfig). |
| 57020 | TCP | ailnetworkserver.exe | This is the default port for monitoring mode. The Distributed Aurora Imaging Library server listens on this port for new connection requests when in the monitoring configuration. For more information, see [Managing network connections and ports](../C66_Distributed_AIL/S03_Preparing_computers_for_Distributed_AIL.md). This port is configurable. To override the default, use Aurora Imaging Configurator (AILConfig). |
| 57030 | TCP | dailclustermanager.exe | This is the default port for the cluster numbering manager, which keeps Aurora Imaging Library application context identifiers unique within a Distributed Aurora Imaging Library monitoring configuration cluster. For more information, see [Cluster manager](../C66_Distributed_AIL/S05_Monitoring_configuration.md). This port is configurable. To override the default, use Aurora Imaging Configurator (AILConfig). |
| Dynamic 49152-65535 | TCP | AILGigeService.exe | This is the default range of ports for the GigE Vision device discovery service. This port is assigned dynamically from the ephemeral port range. This range of ports is not configurable. |
| 7681 | TCP | ailwebserver.dll | This is the default port for the WebSocket server DLL. This port is configurable. To override the default, use [`MappControl`](../../Reference/app/MappControl.md) with [`M_WEB_CONNECTION_PORT`](../../Reference/app/MappControl.md). |
| 8080 | TCP | ailhttpserver.dll | This is the default port for the file HTTP server DLL. This port is configurable. To override the default, use [`MobjControl`](../../Reference/obj/MobjControl.md) with [`M_HTTP_PORT`](../../Reference/obj/MobjControl.md). |
| Dynamic 49152-65535 | TCP | FeatureBrowser.exe | This is the default range of ports for Feature Browser WebSocket communication. By default, this port is assigned dynamically from the ephemeral port range. This range of ports is configurable. To override the default, use a command-line argument when launching Feature Browser, as follows. When Feature Browser runs locally, specify the port: `--WebSocketPort=&lt;Port>` When Feature Browser runs remotely with Distributed Aurora Imaging Library (DAIL), specify the IP address and port: `--Url=&lt;Ip>:&lt;Port>` |
| 502 | TCP | MCOM | This is the default port for using Aurora Imaging Library with the Modbus industrial communication protocol. For more information, see [Industrial communication with Modbus](../C60_Industrial_communication/S07_Industrial_communication_with_Modbus.md). This port is not configurable. |
| 2222 | UDP | MCOM | This is the default port for using Aurora Imaging Library with the EtherNet/IP industrial communication protocol (implicit messaging). For more information, see [Industrial communication with EtherNet/IP](../C60_Industrial_communication/S08_Industrial_communication_with_EthernetIP.md). This port is not configurable. |
| 44818 | TCP | MCOM | This is the default port for using Aurora Imaging Library with the EtherNet/IP industrial communication protocol (explicit messaging). For more information, see [Industrial communication with EtherNet/IP](../C60_Industrial_communication/S08_Industrial_communication_with_EthernetIP.md). This port is not configurable. |
| 20000 | UDP | MCOM | This is the default port for using Aurora Imaging Library with the CC-Link industrial communication protocol (SLMP). For more information, see [Industrial communication with CC-Link IE Field Basic](../C60_Industrial_communication/S09_Industrial_communication_with_CC_Link_IE_Field_Basic.md). This port is not configurable. |
| 45237 | UDP | MCOM | This is the default port for using Aurora Imaging Library with the CC-Link industrial communication protocol, for Base SLMP messaging (GetCommunicationSetting). For more information, see [Industrial communication with CC-Link IE Field Basic](../C60_Industrial_communication/S09_Industrial_communication_with_CC_Link_IE_Field_Basic.md). This port is not configurable. |
| 61450 | UDP | MCOM | This is the default port for using Aurora Imaging Library with the CC-Link industrial communication protocol (Cyclic request/response messages). For more information, see [Industrial communication with CC-Link IE Field Basic](../C60_Industrial_communication/S09_Industrial_communication_with_CC_Link_IE_Field_Basic.md). This port is not configurable. |
| 61451 | UDP | MCOM | This is the default port for using Aurora Imaging Library with the CC-Link industrial communication protocol (NodeSearch and IPAddressSet messages). For more information, see [Industrial communication with CC-Link IE Field Basic](../C60_Industrial_communication/S09_Industrial_communication_with_CC_Link_IE_Field_Basic.md). This port is not configurable. |
| 2001 | TCP | MCOM | This is the default port for Aurora Imaging Library's industrial communication with robots. This port is configurable. To override the default, use [`McomControl`](../../Reference/com/McomControl.md) with [`M_COM_REMOTE_PORT`](../../Reference/com/McomControl.md), or use [`McomAlloc`](../../Reference/com/McomAlloc.md) with [`DeviceDescription`](../../Reference/com/McomAlloc.md) set to the IP address and port on the robot controller. For more information, see [Industrial communication with robots](../C60_Industrial_communication/S04_Industrial_communication_with_robots.md). |
| 22350 | UDP | CodeMeter.exe | This is the default port for CodeMeter, a third-party product from Wibu-Systems used for dongle-based licensing. This port is not configurable. |
