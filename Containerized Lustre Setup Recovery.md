# Containerized Lustre Setup, Filesystem Check & Recovery 

## Setup

We use Helm to simplify the process of setting up containerized Lustre.

1. Install Helm:

   ```bash
   curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3
   chmod 700 get_helm.sh
   ./get_helm.sh
   ```

2. Download the scripts for:

   - [Lustre MGS startup](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/6179ddae1e8f1107be3766d25f14364390935e0a/kubernetes_lustre_config/lustre-mgs-startup.sh)
   - [Lustre MDS startup](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/6179ddae1e8f1107be3766d25f14364390935e0a/kubernetes_lustre_config/lustre-mds-startup.sh)
   - [Lustre OSS startup](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/6179ddae1e8f1107be3766d25f14364390935e0a/kubernetes_lustre_config/lustre-oss-startup.sh)
   - [Lustre Client startup](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/6179ddae1e8f1107be3766d25f14364390935e0a/kubernetes_lustre_config/lustre-client-startup.sh)

   In all these files, change the SSH_PUB_KEY value to the public key value you used for your master node setup. 

3. Download all the files in this [location](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/tree/main/charts/lustre-operator), and extract it to a directory of your choice, say `./lustre-operator`.

4. Now execute the following command to install the lustre operator: 

   ```bash
   helm install lustre-operator ./lustre-operator/
   ```

   

## Lustre Filesystem Check

1. Obtain the IP address of the client

```
kubectl get vmis
```

2. SSH onto the Client VM

```
ssh <IP>
```

3. Check Lustre components' connections status

```
sudo lctl dl
```

4. Validate the mounted Lustre Filesystem

```
df -h /lustrefs
```

5. Check Lustre Filesystem utilization status

```
sudo lfs df -h
```

6. Write any content to the Lustre Filesystem (as root):

```
cd /lustrefs
echo "Hi! From Client1" > demo.txt
```



## Recovery

If you want to check whether the recovery operator is working as expected, first obtain a log by executing the following. You might want to change the pod name.

```bash
kubectl logs --follow <pod full name:xxxx>
```

Now, keep the operator pod log, go ahead and delete an OSS VM. 

```bash
kubectl delete vmis <oss vm name:lustre-oss>
```

The recovery process will kick in and create a new OSS VM instance.  This can be seen using the command given below.

```bash
kubectl get vmis -w
```

It takes approximately 10 minutes to create the new VM and mount the file system. You can check the Lustre Filesystem utilization status anytime using:

```bash
sudo lfs df -h
```



