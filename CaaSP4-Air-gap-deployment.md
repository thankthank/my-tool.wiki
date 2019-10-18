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
* Every commands below run with root user.


## Download package , charts and images.
You can request SUSE APAC team, we will give you the tar file which include all repositories, container image and helm chart for CaaSP4 and all above deployments. This is a 13GB file.

## Deploy Basic setup for Air-gap deployment.
* OS installation
  * deploy OS only with the first SLES 15 SP1 DVD for management, master and worker nodes. No second DVD is needed.
    * No SWAP partition, no kdump and no firewall configuration. Other than that everything will go with default configuration.
    * If you deployed OS on hypervisor, you can deploy one OS and clone it many times.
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
* Configure hostlist file for automation
  * `cp /root/local_repo/my-tool/hostlist /root/hostlist`
  * vim /root/hostlist
  * Change ip addresses and save the file
```
##Master
192.168.37.36
192.168.37.37
192.168.37.38
##Worker
192.168.37.39
192.168.37.40
192.168.37.41
##Management
192.168.37.71
```
  * Check with the command below if automation setup configured well.\
the command will be run in each host in the /root/hostlist
```
# cm- hostname
##########################
Running 192.168.37.36
caasp-master1
Done


##########################
Running 192.168.37.37
caasp-master2
Done
.
.
```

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
  
  * Run the functions of the script one by one. 
    * Open the script with `vim /usr/bin/cm-scp_caasp_deployment`
    * After the comment “## Here to run”, you can find commented functions as follows.
    * Save it. and run the script as follows.
      * `#cm-scp_scp_caasp`
    * If the script ask question, answer y and keep running it.

 ```
## Do not Remove Below '## Here to run'. This will be used for target setting
## Here to run

#####################################################
## Manual Preparation for cm-scp_caasp_deployment
## in the $LOCAL_REPO_DIR, my-tool, cert, RPM repo and docker_images_file need to be located
# 1. ssh-keygen and ssh-copy-id the pub_key from management to client nodes
# 2. Local_repo copy and my-tool setup
# 3. Setup repositories on client nodes

#EtcHosts_on_All
#Basic_Network_on_All
#Basic_Configuration_on_All

########################################
### Manual configuration for Hostname and static network (IP, Subnet MASK). Reboot required
# ssh caasp-master1 'echo caasp-master1 > /etc/hostname'
# ssh caasp-worker1 'echo caasp-worker1 > /etc/hostname'

#Chrony_for_ntp_server_on_Management
#Chrony_for_ntp_client_on_CaaSP

## CaaSP deployment
#CreateSlesUser_on_Management
#Create_a_user_for_skuba_on_All
```
  * * You will uncomment the first function, EtcHosts_on_All, as the following.
```
.
.
# 3. Setup repositories on client nodes

EtcHosts_on_All
#Basic_Network_on_All
.
.
```

  * * Save it. and run the script as follows.
      * `#cm-scp_scp_caasp`
      * If the script ask question, answer y and keep running it.
  * * Keep doing this process for each functions. The script will stop at each command where it will run, so you will be able to know what you are running.

## Demo
* This demo starts from the function, Initialize_the_cluster_on_Management.
* Demo screen has two panels. The first one(upper panel) is showing the script by `vim /usr/bin/cm-scp_caasp_deployment`.\
The second one is showing command line where actually we will run the script.\
\
Demo Link! : https://asciinema.org/a/275234

 
