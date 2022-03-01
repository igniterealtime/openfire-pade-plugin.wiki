## Background
https://github.com/igniterealtime/openfire-pade-plugin/discussions/206#discussioncomment-1843253

## Configuration
If any the Openfire server cluster nodes does not have a public static IP address and is behind a firewall with network settings for the local/private IP address and public address, then the settings for each node has to be made in the openfire.xml file for each node.

This is required because the settings in the UI will be stored in the database which is shared by all nodes. Each node needs to store its own settings locally in the openfire.xml file on the node server.

Configure **network.interface** with the local/private IP address of the server node
Configure **network.interface_public** with the public IP address of the server node

```
    <network>
        <interface>192.168.1.250</interface>
        <interface_public>98.103.56.250</interface_public>
    </network>
```