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


## Download package repositories, helm charts and container images.
You need to run [**the script in this link**](https://github.com/thankthank/local_repo_tool/blob/master/top_create_repos.sh) in servers with internet to download all required files.\
\
Scripts are simple but it is really adjusted to my test environment. So if you request SUSE APAC team, we will give you the tar file which include all repositories, container image and helm chart for CaaSP4 and all above deployments. This is a 13GB file.


## Deploy Basic setup for Air-gap deployment.
* OS installation
  * deploy OS only with the first SLES 15 SP1 DVD for Management, Master and worker nodes. No second DVD is needed.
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
    * The List of global value you need to change it.


  
  * After the comment “## Here to run”, you can find commented line as follows. Uncomment it one by one and run the script.	 
  * It is a series  of bash function. So you what to check the bash function in upper part of the script. You can also pick and run part of it for your environment.


## Demo
This is how I provided Demo with this script.
