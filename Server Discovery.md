This document describes how server discovery works for Eduras?. It covers LAN networks as well as the Internet.

The central component on the client side is the ServerSearcher class. It is basically a thread that repeatedly sends discovery messages on LAN as well on the Internet.

Discovery on LAN
================

Discovery in LAN networks is done via broadcast messages. The ServerSearcher sends "EDURAS\_SERVER\_REQUEST" to port 9876 on all available network interfaces. An Eduras? server's ServerDiscoveryListener is a thread that listens to those request messages on the specified port. It answers with an "EDURAS\_SERVER\_ANSWER" message, giving additional information about the server's state as you can see in the table below. The server's IP is directly derived from the source of the UDP packet(s) containing the server's answer.

Discovery in Internet
=====================

There is a designated server on the Internet which has a static IP (or static domain). That server runs the thread found in MetaServer class. Eduras? servers can register themselves at the MetaServer. A client can then request a list of all Eduras? servers currently registered at the MetaServer. An Eduras? server has to renew its registration every so often in order to make sure that the information the MetaServer has about the respective Eduras? server are relatively up-to-date. If the server doesn't renew his registration, a client won't get any information about the server when requesting at the MetaServer.

Table of messages
=================

Below you find a table of all messages that are sent during the discovery mechanism is going on with all parameters, origins and destinations and a description for the messages each. A message for LAN discovery is structered like this: \#\#messageIdentifier\#argument1\#...\#argumentN\#\#. The MetaServer mechanism uses the EventingServer mechanism.

| message identifier         | description                                                                                                | source         | destination                    | arg1                                          | arg2                            | arg3                                  | arg4                                      | arg5                             | arg6                          | arg7                  | arg8                    |
|----------------------------|------------------------------------------------------------------------------------------------------------|----------------|--------------------------------|-----------------------------------------------|---------------------------------|---------------------------------------|-------------------------------------------|----------------------------------|-------------------------------|-----------------------|-------------------------|------------------|-----|
| EDURAS\_SERVER\_REQUEST    | Denotes that a client would like information about a server.                                               | Client         | Eduras? server (via broadcast) |
| EDURAS\_SERVER\_ANSWER     | Is sent when an Eduras? server receives an EDURAS\_SERVER\_REQUEST. Contains information about the server. | server         | client                         | server's name                                 | server's port running Eduras?   | Eduras? version running on the server | number of players currently on the server | game mode running on server      | map running on server         |
| 1 (GET\_SERVERS\_REQUEST)  | Denotes that a client would like to get a list of all Eduras? servers registered                           | client         | MetaServer                     | EventingServer client id of requesting client |
| 2 (REGISTER\_REQUEST)      | Indicates that an Eduras? server wants to register at the MetaServer.                                      | Eduras? server | MetaServer                     | EventingServer client id of Eduras? server    | name of server to register with | IP of server to register with         | port of server to register with           | Eduras? version to register with | number of players             | game mode running     | map running             |
| 3 (DEREGISTER\_REQUEST)    | Indicates that a server wants to delete its registration from MetaServer                                   | Eduras? server | MetaServer                     | EventingServer client id of Eduras? server    |
| 4 (GET\_SERVERS\_RESPONSE) | Gives information about available EdurasServers to a client                                                | MetaServer     | Eduras? client                 | number of servers available                   | name of server 1                | ip of server 1                        | port of server 1                          | version of server 1              | number of players on server 1 | game mode on server 1 | map running on server 1 | name of server 2 | ... |


