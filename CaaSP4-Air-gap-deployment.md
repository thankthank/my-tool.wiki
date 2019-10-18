# CaaSP4 Air-gap deployment

## After you finish this, You will have your own systems as the following picture.
![Demo](https://filr.microfocus.com/ssf/s/readFile/share/162943/1415715764320853899/publicLink/2019-10-18_145925.jpg)

## Requirements
* Hardware(VM or baremetal)
  * Management : 2 cores, 6 GB ram, 1 network interface, 100GB hard drive.
  * Master node 1 ~ 3 : 2 cores, 6 GB ram, 1 network interface, 50GB hard drive.\
The number of master nodes should be odd number so it should be one or three.
  * Worker node 1 ~ 3 : 2 cores, 3 GB ram, 1 network interface, 50GB hard drive.
* SUSE Enterprise storage\
You need a SUSE Enterprise storage for k8s storageclass(dynamic storage provisioning). If you don't have SES, you can skip Ceph Storage Class, Grafana and Prometheus deployments.


## Download package , charts and images.
You can request SUSE APAC team, we will give you the tar file which include all repositories, container image and helm chart for CaaSP4 and all above deployments. This is a 13GB file.

## Deploy Basic setup for Air-gap deployment.
* OS installation
  * deploy OS only with the first SLES 15 SP1 DVD for management, master and worker nodes. No second DVD is needed.
    * No SWAP partition, no kdump and no firewall configuration. Other than that everything will go with default configuration.
    * Follow [**the CaaSP OS installation guide link**](https://documentation.suse.com/suse-caasp/4/single-html/caasp-deployment/#_suse_linux_enterprise_server_installation) to install OS.
   
  * Configure just IP address and subnet mask for node.\
If IP address is configured by default, you can skip this. If not, Run the command below on each node.
    * `ip addr add <ip address of the node>/24 brd +`
* Copy the tar file SUSE APAC team provided and untar at /root/ dir as the following command in the management node.
  * `#tar xvf caasp4_airgap.tar –C /root`
* Deploy repository in management server
  * `#/root/local_repo/deploy_repos.sh`\
If the script ask question, answer yes.
* Configure all nodes to be accessed by the management node’s root key 
  * On management node
    * `#ssh-keygen`
    * `#ssh-copy-id <management node ip address>`
    * `#ssh-copy-id <master1 node ip address>`
    * `#ssh-copy-id <master2 node ip address>`\
.\
.\
.
* Register repositories on master and worker nodes
  * Copy /root/local_repo/register_client.sh and created_repo_list on the management node to master and worker nodes at /root directory as the following command.
    * On Management node
      * `for i in <master1 ipaddress> <master2 ipaddress> <master3 ip address> <worker1 ip address> <worker 2 ip address> <worker3 ipaddress>;do scp /root/local_repo/register_client.sh /root/local_repo/created_repo_list $i:/root/`
  * On master and  worker node, run the command below to register repositories. 
    * `#/root/register_client.sh <management node ip address>`

## Deploy a local registry, a helm local chart repo and CaaSP4 
You will run [**the script**](https://github.com/thankthank/my-tool/blob/master/cm-scp_caasp_deployment), /root/local_repo/my-tool/cm-scp_caasp_deployment, to deploy CaaSP4 as follows.
  * Copy scripts into /usr/bin
    * `#cp /root/local_repo/my-tool/cm-* /usr/bin`  
  * Open the script and configure global values.
    * `#zypper --non-interactive in vim`
    * `#vim /root/local_repo/my-tool/cm-scp_caasp_deployment`
    * Change global values and save the script.
    * The List of global value example below you need to change in the script. You also want to check comments for each value. 
```
# DOMAIN name for this lab.
DOMAIN="suse.su" 

# The location where caasp4_airgap.tar are untared. You don't have to change this if you followed the guide.
LOCAL_REPO_DIR="/root/local_repo" DNS_SERVER="8.8.8.8" # Any public DNS server Ip in internet.

# Gateway ip address for your test environment. At least you need to put a fake gateway ip address even though you don't have gateway. It not, deployment will fail.
GATEWAY="192.168.37.254" 

#the hostname of Management node.
MGMT="caasp-lb" 

#The ip address of management node
MGMT_IP="192.168.37.71" 

# The hostnames for master nodes
MASTER=(caasp-master1 caasp-master2 caasp-master3) 

# The IP addresss for master nodes
MASTER_IP=(192.168.37.36 192.168.37.37 192.168.37.38) 

# The hostnames for worker nodes and monitoring.
# Regarding monitoring hostname, put monitoring, prometheus, prometheus-alertmanager and grafana mandatorily
WORKER=(caasp-worker1 caasp-worker2 caasp-worker3 monitoring prometheus prometheus-alertmanager grafana) 

# The IP addresses for worker nodes and monitoring.
# Regarding ip address for monitoring, put any ip address of worker nodes. It is just for client access. 
WORKER_IP=(192.168.37.39 192.168.37.40 192.168.37.41 192.168.37.39 192.168.37.39 192.168.37.39 192.168.37.39) 

# IP address for Load Balancer
LB_IP="192.168.37.72" 

# NTP client ip address range for NTP server
NTP_CLIENT_NET="192.168.0.0/16" 

#If you have SWAP partition with this device, it will be removed. If you don't have SWAP partition ignore it.
SWAP_DEV="sda2" 

# Storage class and pvc with ceph rbd
STORAGECLASS="ceph-rbd"
CEPH_PORT="6789"
CEPH_ADMIN_IP="192.168.37.75"
CEPH_MONITOR_IP_PORT1="192.168.37.78:$CEPH_PORT"
CEPH_MONITOR_IP_PORT2="192.168.37.76:$CEPH_PORT"
CEPH_MONITOR_IP_PORT2="192.168.37.77:$CEPH_PORT"
```
  
  * After the comment “## Here to run”, you can find commented line as follows. Uncomment it one by one and run the script.	 
  * It is a series  of bash function. So you what to check the bash function in upper part of the script. You can also pick and run part of it for your environment.


## Demo
This demo starts from the function, Initialize_the_cluster_on_Management.
 
