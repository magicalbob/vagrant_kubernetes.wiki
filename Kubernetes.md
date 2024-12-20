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
