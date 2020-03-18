# CaaSP 4.1 Airgapped deployment

## After you finish this, You will have your own systems as the following picture.
![Demo](https://github.com/thankthank/image/blob/master/2020-03-18_093034.jpg)

## Requirements
* Hardware(VM or baremetal)
  * Management : 2 cores, 6 GB ram, 1 network interface, 100GB hard drive.
  * Master node 1 ~ 3 : 2 cores, 6 GB ram, 1 network interface, 50GB hard drive.\
The number of master nodes should be odd number so it should be one or three.
  * Worker node 1 ~ 3 : 2 cores, 3 GB ram, 1 network interface, 50GB hard drive.
* SUSE Enterprise storage\
This is not mandatory. If you don't have SES, you can skip Ceph Storage Class, Grafana and Prometheus deployments.
* Every commands below run with root user. Non-root user is also possible however it will require some manual steps.


## Download package , charts and images.
You will need big tar files(total size about 17GB) and a deployment script which include all repositories, container images and helm charts for all deployments above. 

## Basic OS deployment for all nodes
* OS installation
  * deploy OS only with the first SLES 15 SP1 DVD for management, master and worker nodes. No second DVD is needed.
    * No SWAP partition, no kdump and no firewall configuration. Other than that everything will go with default 
    * Follow [**the CaaSP OS installation guide link**](https://documentation.suse.com/suse-caasp/4/single-html/caasp-configurationdeployment/#_suse_linux_enterprise_server_installation) to install OS.
  * If you deployed OS on hypervisor, you can deploy one OS and clone it many times.

* Configure just IP address and subnet mask for each node.\
If IP address is configured by DHCP, you can skip this. If not, Run the command below on each node.
    * `ip addr add <ip address of the node>/24 brd +`


## Deploy local package repositories and the deployment script on the management server.
* Locate the tar files and the deployment script in a directory on the management server.
* Move to the directory where you located files
  * `cd <the directory name>`
* Run the script in the directory.
  * `./cm-scp_caasp_deployment`
![Demo](https://github.com/thankthank/image/blob/master/deployment_script.png)
  * NOTE : ignore No such file or directory message.

## Deploy a local registry, a local helm chart repository, CaaSP4 and all by running the deployment script 
* Open the script
  * `#vim /usr/local/bin/cm-scp_caasp_deployment`
* Change global values 
  * The list of global value example below you need to change in the script.
* Save the script by inputing keys below in VIM.  
    * `:w`
 
```
######################
## USER jobs Begins ##
######################
## Variables below need to be adapted to the deployment environment.
## IP addresses which are configured on target nodes.
MGMT_IP="192.168.37.71"
MASTER_IP=(192.168.37.23 192.168.37.24 192.168.37.25)
WORKER_IP=(192.168.37.26 192.168.37.27 192.168.37.28)

## Network configuration variables. Hostnames you want to configure on target nodes. Even if you already configured hostname, put the configured hostnames here and skip the hostname configuration function.
MGMT="caasp-lb"
DOMAIN="example.com" # DOMAIN name for this lab.
MGMT_FQDN="$MGMT.$DOMAIN" #This is also FQDN of registry
MASTER=(caasp-master1 caasp-master2 caasp-master3)
WORKER=(caasp-worker1 caasp-worker2 caasp-worker3)

## Functionis Configuration variables : Variables which are used by functions
DNS_SERVER="168.126.63.1"
GATEWAY="192.168.37.254"
NTP_CLIENT_NET="192.168.0.0/16"
LB_IP="192.168.37.72"
SWAP_DEV="sda2" #If you have SWAP partition with this device, it will be removed. If you don't have SWAP partition ignore it.
## Hostnames and IPs which will be used monitoring stack. You don't want to change the value below.
MONITORING_IP=(${WORKER_IP[0]} ${WORKER_IP[0]} ${WORKER_IP[0]} ${WORKER_IP[0]})
MONITORING=(monitoring prometheus prometheus-alertmanager grafana)
## Storage class and pvc with ceph rbd
## The exsiting ceph cluster information.
STORAGECLASS="ceph-rbd"
CEPH_PORT="6789"
CEPH_ADMIN_IP="192.168.37.75"
CEPH_MONITOR_IP_PORT1="192.168.37.78:$CEPH_PORT"
CEPH_MONITOR_IP_PORT2="192.168.37.76:$CEPH_PORT"
CEPH_MONITOR_IP_PORT2="192.168.37.77:$CEPH_PORT"

######################
## USER jobs Ends   ##
######################
```
  
* Run the functions of the script one by one. 
  * After the comment “## Here to run”, you can find commented functions as follows.
  * Uncomment the first function, save the script by inputting below in VIM
    * `:w`
  * Run the script by inputting below in VIM
    * :!cm-scp_caasp_deployment
  * NOTE : Any lines with two hash mark, "##", are for description, not functions. 
```
## Here to run
## SCP_RUN Framework Ends    ##

######################
## USER jobs Begins ##
######################


## Run the function below when ssh access with key is not implemented.
## If you want to use different public/private keys you can locate the keys in $froLOCAL_REPO_DIR/keys before runnig the function below..
#TempSshAccessForDeployment_on_All

#RegisterRepositories_on_CaaSP
#SshKnownhost_on_Management
#MyToolDeployment_on_Management

## Network and System Configuation functions
#EtcHosts_on_All
#Basic_Network_on_All
#Basic_Configuration_on_All

########################################
### Manual tasks below
## 1. Configure for Hostname and static network (IP, Subnet MASK) using Yast or networkfile for each node.
## 2. Reboot all nodes
##
## If you use the network interface, eth0, you can run the function below to configure static network and hostname instead of manual network configuration.
#NetworkInterfaceAndHostname_on_All

#Chrony_for_ntp_server_on_Management
#Chrony_for_ntp_client_on_CaaSP

## CaaSP deployment
## sles user creation for skuba
#CreateUserWithKeyAccess_on_All

#Registry_proxy_on_CaaSP

#Create_Certificate_on_Management
#Local_registry_deployment_on_Management
#Local_registry_load_images_on_Management
#HelmLocalChartRepoDeployment_on_Management
#LoadbalancerDeployment_on_Management

## K8s cluster deployment
#Initialize_the_cluster_on_Management

## From here, tasks need to be done one by one slowly!!!!!!!!!!!!!!!
## Watch pod deployment status with 'kubectl -n kube-system get pods -o wide -w --all-namespaces'. Once pods deployment on each node is finished, proceed next step.
#Bootstrap_the_cluster_on_Management
#Setup_kubectl_on_Management

## Add the second master node
#Addtional_node_on_Management master ${MASTER[1]}
## Add the third master node
#Addtional_node_on_Management master ${MASTER[2]}
## Add the first worker node
#Addtional_node_on_Management worker ${WORKER[0]}
## Add the second worker node
#Addtional_node_on_Management worker ${WORKER[1]}
## Add the third worker node
#Addtional_node_on_Management worker ${WORKER[2]}
.
.
```

* Keep doing this process for each functions. The script will stop at each command where it will run, so you will be able to know what you are running.\
![demo](https://github.com/thankthank/image/blob/master/cmd.png)


## Result screen shots
  * Kubectl get node
![demo](https://github.com/thankthank/image/blob/master/2020-03-17_155159.jpg)
    * NOTE : I turned off one of mater nodes intentionally.
  * k8s dashboard
![demo](https://github.com/thankthank/image/blob/master/dashboard.png)
  * Grafana
![demo](https://github.com/thankthank/image/blob/master/grafana.png)
  * Prometheus
![demo](https://github.com/thankthank/image/blob/master/prometheus.png)


## Demo
* This demo starts right after basic OS deployment.
* Demo screen has two panels. The first one(upper panel) is showing the script by `vim /usr/bin/cm-scp_caasp_deployment`.\
The second one is showing the pod deployment status.
* NOTE : This demo ran on 32G memory host machine. Because of lack of memory, the management turned off during deployment. I turned off one of master nodes and turn on the management node and proceeded the rest of deployment procedure.   
* Demo 
  * Part 1 : https://asciinema.org/a/310924
  * Part 2 : https://asciinema.org/a/310925
    * This video starts after 32 mininutes. Move forward to 00:32:00 and starts the video.

 
