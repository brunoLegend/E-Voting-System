# E-Voting System

![E-voting system component flow](voting-system-flow.svg)

A coursework implementation of a distributed voting workflow with a web interface. The project materials are in `SD META2/`.

## System components

The project includes a primary and backup RMI server, multicast voting-table servers, terminals, and an administration console. The central RMI server coordinates departments; multicast addresses distinguish voting tables. The available notes do not specify replication or automatic failover between the RMI servers.

## Start-up notes

The project notes specify starting the central server before Tomcat for the milestone workflow. Follow the instructions in `SD META2/README.txt` and inspect the source before running the application.

> Security note: this is an academic prototype. Do not use it for real elections. Review the source configuration and replace any hard-coded credentials before running it outside a disposable local environment.

## Takeaway

The project illustrates a trade-off in distributed systems: RMI provides a central coordination point, while multicast can deliver table-specific updates to several terminals. That topology also makes reliable startup, address configuration, authentication, and failure handling important parts of the design.