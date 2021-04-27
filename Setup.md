## Setup

Our project focused on the operation part, not included the RDMA. you can also follow the instruction from last semester: https://github.com/BU-CLOUD-F20/Realizing_Microservices_HPC/wiki/Installation,-setup,-initialization-and-execution-guide, which we will cover from step ``1. Cloud Setup ``to ``5. Operator Setup``

1. Cloud Setup

2. Kubernetes Cluser Setup

3. Kubevirt Setup

4. Helm setup (Containerized Lustre Setup)

5. Operator Setup (to do auto scale up/down)

   

#### Infrastructure Setup

1. Folllow [this guide](https://docs.massopen.cloud/en/latest/openstack/OpenStack-Tutorial-Index.html) to setup the network, configure external access and to create and connect to the VMs.

2. Network Setup

   Go to  ``Network  > Networks > Create Network``

   We shall also create an internal network for the nodes to connect with each other.  The screenshots below illustrate the process, step by step. 

   ![InternalNetwork01](wiki.assets/InternalNetwork01.png)

   

   ![InternalNetwork02](wiki.assets/InternalNetwork02.png)

   

   ![InternalNetwork03](wiki.assets/InternalNetwork03.png)

   

   

   

   Create Router for internal network to external network: ``Network  > Routers > Create Router``

   ![CreateRouter](wiki.assets/CreateRouter.png)

   

   - For the network, we used one floating IP, which can be obtained by going to `Network > Floating IPs` and then clicking on `Allocate IP to Project`.
   - This IP obtained  is assigned to the master node by going to `Compute > Instances` and then clicking on the drop down arrow next to `Create Snapshot` and then selecting `Associate Floating IP` .
   - The worker nodes are all on an internal network which is connected to the external network via a router. Basic principles of networking knowlegde is required to set this up. If used in conjunction with the guide specifed above, the MassOpenCloud web dashboard is intuitive enough for anyone with the basic knowledge of networking to set this up.
   - Refer [this](https://docs.massopen.cloud/en/latest/openstack/Set-up-a-Private-Network.html) in case of any doubts. 

3. Security Groups

   - The security group for the master node is the default one. But for the worker nodes, create an additional security group from `Network > Security Group` and clicking on `Create Security Group`. Configure it to allow SSH access by clicking on `Manage Rules` and adding a rule to allow SSH traffic from the default security group to the newly created (this) security group. The screenshot below illustrates the exact options to be selected.

     ![SSHAddRule](wiki.assets/SSHAddRule.png)

4. Create and configure the instances. It is important to use the same node names, if you plan to use our scripts, unless you are planning to modify those to reflect the new names that you choose to use.

   - The specs and other details for the setup process that we used is summarized below:

     ```markdown
     Operating System / Image:
     	centos-8-x86_64
     Create New Volume Option
     	No
     Flavor used:
     	Master: m1.s2.xlarge, 8 VCPUS, 16 GB RAM, 25 GB Total Disk, 25 GB Root Disk 
     	Worker: m1.s2.large,  4 VCPUS,  8 GB RAM, 25 GB Total Disk, 25 GB Root Disk 
     Names 
     	Kubernetes master node: masterstb
     	Worker node 1: nodestb01
     	Worker node 2: nodestb02
     ```

5. An SSH key has to be generated and uploaded during instance creation for the master node to enable access from your local machine. Use `ssh-keygen` for this, if necessary. Or, you could use your existing key-pair.

6. The key-pair to access the worker nodes is to be generated after you ssh into the master using `ssh-keygen`. Copy the public key and specify that as the access key during initial instance launch of the worker nodes. This can be done from `Compute > Instances > Launch Instance > Key Pairs ` to choose from already imported/ created keys. 

   - Key-pairs can be imported to MOC by navigating to `Compute > Key Pairs` and then clicking on `Import Public Key`.



#### Kubernetes Cluster Setup

1. Run this [shellscript](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/6179ddae1e8f1107be3766d25f14364390935e0a/dev-environment-setup/kubernetes-setup.sh) to install Kubernetes and Kubeadm/kubelet. In case of any issues, you may want to refer this guide this [guide](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/). 
2. Execute the command given below to update DNS. Change the IP address values to correspond to your network setup.
```bash
cat <<EOF>> /etc/hosts 192.168.0.52 masterstb 192.168.0.140 nodestb01 worker-node-1 192.168.100.255 nodestb02 worker-node-2 EOF
```

3. Run the following commands to permanatly disable SELINUX, to allow containers to access the host filesystem. The pod network and other related systems cannot function without this. You must have super user privileges to do this.
   ``` bash
   setenforce 0
   sed -i --follow-symlinks 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/sysconfig/selinux`
   reboot
   ```
   
4. Configure firewall rules to open the ports required to run Kubernetes. Use this [script](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/6179ddae1e8f1107be3766d25f14364390935e0a/dev-environment-setup/firewall-config.sh) for this.

5. Install and enable docker using this [script](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/6179ddae1e8f1107be3766d25f14364390935e0a/dev-environment-setup/docker-setup.sh). 

6. Initialize the cluster by running the following commands:

   ```bash
   swapoff -a
   kubeadm init
   ```
7. 

#### Kubevirt Setup



4. Helm setup lustre-operator (Containerized Lustre Setup)

In ``/kubernetes_lustre_config/lustre-mgs-startup.sh, /lustre-mds-startup.sh,  /lustre-oss-startup.sh,  /lustre-client-startup.sh``, change the SSH_PUB_KEY to be ``masterKeyPair``.

install helm, run command to install lustre-operator from local folder:

``helm install lustre-operator ./lustre-operator/``

check the setup-operator created by the helm:

``kubectl get pods``

check the vm instances created by the operator:

``kubectl get vmis``

check the pod log:

``kubectl logs --follow <pod full name: setup-operator-575df6ff4f-cwcwf>``

once the vm gets the full IP, ssh into the vm from centos user:

``ssh -i ~/.ssh/stbm_rsa 10.32.0.7``

![image-20210427135154537](/Users/yvetteli/Library/Application Support/typora-user-images/image-20210427135154537.png)

(Figure: operator logs on the left, vmis situation on the right)

In all vm:

Check Lustre components' connections status:
`sudo lctl dl`

In the client vm:

Validate the mounted Lustre Filesystem:
`df -h /lustrefs`

Check Lustre Filesystem utilization status:
`sudo lfs df -h`

Write any content to the Lustre Filesystem (as root):
`cd /lustrefs`
`echo "Hi! From Client1" > demo.txt`



keep the operator pod log, you can try to delete an OSS vm, the operator will detect and create a new one automatically:

``kubectl delete vmis <oss vm name:lustre-oss>``

Check the oss already deleted and keep watching, the pod log also shows the recovery process:

``kubectl get vmis -w``

it takes 10 minutes to create the new vm and mount the file system, check Lustre Filesystem utilization status again:
`sudo lfs df -h`



please follow the steps from last semester:

5. Operator Setup

