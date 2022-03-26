## Background
https://github.com/igniterealtime/openfire-pade-plugin/discussions/206#discussioncomment-1843253

## Configuration
If any the Openfire server cluster nodes does not have a public static IP address and is behind a firewall with network settings for the local/private IP address and public address, then the settings for each node has to be made in the openfire.xml file for each node.

This is required because the settings in the UI will be stored in the database which is shared by all nodes. Each node needs to store its own settings locally in the openfire.xml file on the node server.

- Configure **ofmeet.local_address** with the local/private IP address of the server node.
- Configure **ofmeet.public_address** with the public IP address of the server node.
- Configure **octo_id** with an identifier of the node instance, used for the purpose of generating conference IDs unique across the cluster.

By defining the octo-id the username of the jvb changes in the settings section. In our case we have integrated openfire with ldap so pade is looking to authenticate with a user that has a username of jvb+the octo id which does not exist on the domain. So for node1 pade tries to authenticate jvb1 and for node2 pade tries to authenticate with jvb2. I have created these new users in the domain now and I will post back with my findings. This change in the account name happens automatically once you define the octo-id and is visible from the settings section.

```
  <ofmeet> 
    <local_address>192.168.1.251</local_address>  
    <public_address>93.184.216.34</public_address> 
    <octo_id>1</octo_id> 
  </ofmeet>  
```