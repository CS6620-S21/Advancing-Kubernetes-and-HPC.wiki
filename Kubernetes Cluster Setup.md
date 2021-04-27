# Kubernetes Cluster Setup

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

7. Copy and run `kubeadm join` instruction  given as the output of the successful execution of `keubadm init` to join the cluster.

8. Enable the user by executing the following commands

   For root use:

   ```bash
   mkdir -p $HOME/.kube
   cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
   chown $(id -u):$(id -g) $HOME/.kube/config
   ```

   For sudo enabled user modify the last two commands to use sudo as shown:

   ```bash
   sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
   sudo chown $(id -u):$(id -g) $HOME/.kube/config
   ```

9. Confirm that `kubectl` is working as expected by running

```bash
kubectl get nodes
```

It should indicate that the master node is not yet ready since we do not yet have an overlay network initialized.

10. Setup a simple Weavenet overlay network:

    ```bash
    export kubever=$(kubectl version | base64 | tr -d '\n')
    kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$kubever
    ```

Now running the command in step 9 should indicate that the master node is ready.

11. Repeat steps 1 - 5 on  each of the worker nodes. 