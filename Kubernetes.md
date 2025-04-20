# kubernetes

## kubespray

### resetting k8s

	ansible-playbook -i inventory/mycluster/hosts.yaml reset.yml

**Note:** make sure the change `mycluster` to the name of your inventory.

## calico

### Removing calico

Delete the Calico Components Run the following commands to remove Calico:

	kubectl delete daemonset -n kube-system calico-node
	kubectl delete deployment -n kube-system calico-kube-controllers
	kubectl delete configmap -n kube-system calico-config
	kubectl delete serviceaccount -n kube-system calico-node
	kubectl delete serviceaccount -n kube-system calico-kube-controllers

Remove Calico Custom Resource Definitions (CRDs):

	kubectl delete crd networkpolicies.crd.projectcalico.org \
	  ippools.crd.projectcalico.org \
	  felixconfigurations.crd.projectcalico.org \
	  bgppeers.crd.projectcalico.org \
	  bgpconfigurations.crd.projectcalico.org

Delete Calico Network Interfaces:

- Check for any leftover interfaces created by Calico and delete them:

	sudo ip link delete <interface-name>

- Example:

	sudo ip link delete vxlan.calico

## Cilium

### Install Cilium Using Helm

Add the Cilium Helm Repository:

	helm repo add cilium https://helm.cilium.io/
	helm repo update

Install Cilium: Install Cilium in the kube-system namespace with cluster-pool IPAM:

	helm install cilium cilium/cilium \
	  --namespace kube-system \
	  --set ipam.mode=cluster-pool \
	  --set operator.replicas=1

You can customize the installation with additional Helm values depending on your environment:

	--set hubble.relay.enabled=true \
	--set hubble.ui.enabled=true

### Verify the Cilium Installation:

After the installation completes, verify that the Cilium components are running:

	kubectl get pods -n kube-system -l k8s-app=cilium

### Validate Cilium:

Run the Cilium status command to confirm that Cilium is properly installed and functioning:

	cilium status

## cronjob

### manually run cronjob

	kubectl create job --from=cronjob/velero-cleanup velero-cleanup-manual

## Taints:

To list all the taints on nodes:

    kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints[*].key

To remove a taint from a node:

    kubectl taint nodes master-node node-role.kubernetes.io/master-

## Cluster

### View All API Resources Available in Your Cluster

    kubectl api-resources

Lists all Kubernetes objects, including CRDs, services, and secrets.

### Reset kube on a node

    sudo kubeadm reset -f

### Generate command to join a cluster

    sudo kubeadm token create --print-join-command

## Namespaces:

To force delete of namespace "cadvisor":

1. kubectl get namespace cadvisor -o json > tempfile.json

2. edit tempfile.json to remove everything from the "finalizers" array.

3. kubectl replace --raw "/api/v1/namespaces/cadvisor/finalize" -f ./tempfile.json

4. verify that namespace has gone with kubectl get ns

### Automated namespace deletion script

```bash
#!/bin/bash

# Check if namespace name is provided
if [ -z "$1" ]; then
  echo "Please provide a namespace name"
  echo "Usage: $0 <namespace-name>"
  exit 1
fi

NAMESPACE=$1

# Check if the namespace exists
if ! kubectl get namespace "$NAMESPACE" &> /dev/null; then
  echo "Namespace $NAMESPACE does not exist"
  exit 1
fi

echo "Removing finalizers from namespace $NAMESPACE..."

# Get the namespace definition, remove finalizers, and apply
kubectl get namespace "$NAMESPACE" -o json | jq '.spec.finalizers = []' | kubectl replace --raw "/api/v1/namespaces/$NAMESPACE/finalize" -f -

# Verify that the namespace is gone
if ! kubectl get namespace "$NAMESPACE" &> /dev/null; then
  echo "Namespace $NAMESPACE successfully removed"
else
  echo "Namespace $NAMESPACE still exists"
  exit 1
fi
```

To use this script:

1. Save it to a file, for example, `delete-namespace.sh`
2. Make it executable with `chmod +x delete-namespace.sh`
3. Run it with `./delete-namespace.sh cadvisor` (or whatever namespace you want to delete)

The script requires `jq` to be installed for JSON manipulation.

## Pods

### Restarting a pod

Could just detele the pod:

    kubectl delete pod/sonarqube-659567f49d-xsrw2 -n sonarqube 

Or restart the rollout:

    kubectl rollout restart -n sonarqube deployment sonarqube 

### Force Delete Stuck Pods

Since kubectl delete is usually not effective without a namespace, try force-deleting each pod by specifying --grace-period=0 and --force. This bypasses any waiting period and removes the pods immediately:

    kubectl delete pod sonarqube-d5d7d8fc5-52djk -n sonarqube --grace-period=0 --force

### Executing shell on pod

To execute shell on 1st pod in explicitly named pod

    kubectl exec -it -n sonarqube $(kubectl get pods -n sonarqube -o=jsonpath='{.items[0].metadata.name}') -- /bin/sh

Could configure namespace to use to reduce repetition

    kubectl config set-context --current --namespace=sonarqube
    kubectl exec -it -n $(kubectl get pods -o=jsonpath='{.items[0].metadata.name}') -- /bin/sh

### Running a pod for debugging

    kubectl run debug-pod --rm -it --image=busybox -- /bin/sh

Launches a temporary debugging pod that auto-deletes when you exit.

### Get Real-Time Resource Usage of Pods

   kubectl top pod -n <namespace>

Displays CPU & memory usage of all running pods in a namespace.
