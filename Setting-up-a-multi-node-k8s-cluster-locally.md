In this article we will see how to setup a kubernetes cluster locally with one master node and two workeer nodes.

We are going to use the virtual machines for our nodes. 

1. Create three RHEL 7 VM (you need to have the RHEL 7 iso present on the disk for the VMs to be created).
2. Configure networking so the VMs have IP address. To configure networking see Configuring Network in RHEL VM

3. Create a local yum repository. Follow [setting up local yum repo](https://askoracledba.com/setting-up-local-yum-repository-using-linux-dvd-or-iso-on-oel-6-rhel-6/) to configure a local yum repo.

