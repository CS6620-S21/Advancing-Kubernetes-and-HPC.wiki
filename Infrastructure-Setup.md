# Infrastructure Setup

1. Folllow [this guide](https://docs.massopen.cloud/en/latest/openstack/OpenStack-Tutorial-Index.html) to setup the network, configure external access and to create and connect to the VMs.

2. Network Setup

   Go to  ``Network  > Networks > Create Network``

   We shall also create an internal network for the nodes to connect with each other.  The screenshots below illustrate the process, step by step. 

![](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/dbd85b867c7df0f929e1fcdddc0e640ba675aa77/wiki.assets/InternalNetwork01.png)

![](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/dbd85b867c7df0f929e1fcdddc0e640ba675aa77/wiki.assets/InternalNetwork02.png)

![](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/dbd85b867c7df0f929e1fcdddc0e640ba675aa77/wiki.assets/InternalNetwork03.png)


   Create Router for internal network to external network: ``Network  > Routers > Create Router``
![](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/dbd85b867c7df0f929e1fcdddc0e640ba675aa77/wiki.assets/CreateRouter.png)


   - For the network, we used one floating IP, which can be obtained by going to `Network > Floating IPs` and then clicking on `Allocate IP to Project`.
   - This IP obtained  is assigned to the master node by going to `Compute > Instances` and then clicking on the drop down arrow next to `Create Snapshot` and then selecting `Associate Floating IP` .
   - The worker nodes are all on an internal network which is connected to the external network via a router. Basic principles of networking knowlegde is required to set this up. If used in conjunction with the guide specifed above, the MassOpenCloud web dashboard is intuitive enough for anyone with the basic knowledge of networking to set this up.
   - Refer [this](https://docs.massopen.cloud/en/latest/openstack/Set-up-a-Private-Network.html) in case of any doubts. 

3. Security Groups

   - The security group for the master node is the default one. But for the worker nodes, create an additional security group from `Network > Security Group` and clicking on `Create Security Group`. Configure it to allow SSH access by clicking on `Manage Rules` and adding a rule to allow SSH traffic from the default security group to the newly created (this) security group. The screenshot below illustrates the exact options to be selected.

     ![](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/dbd85b867c7df0f929e1fcdddc0e640ba675aa77/wiki.assets/SSHAddRule.png)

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