# Kubevirt Setup

1. Execute this [script](https://github.com/CS6620-S21/Advancing-Kubernetes-and-HPC/blob/6179ddae1e8f1107be3766d25f14364390935e0a/dev-environment-setup/kubevirt-setup.sh) to install Kubevirt. The setup takes about 2-4 minutes. 

2. Check whether the Kubevirt pods are ready by executing:

   ```bash
   kubectl get pods -n kubevirt
   ```

   