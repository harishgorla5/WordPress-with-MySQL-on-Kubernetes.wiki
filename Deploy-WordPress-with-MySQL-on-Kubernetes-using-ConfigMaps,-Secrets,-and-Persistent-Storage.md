## Prerequisites Before Kubernetes Setup
### 1. 🧱 Provision VM with Correct Disk Size

When creating the VM (e.g. EC2, VirtualBox, VMware, or any cloud provider):
Set the disk size to 30GB or more (to allow for system + container overhead).
This ensures /dev/root gets at least 20GB mounted space.

### 2. ⚙️ Verify After Boot
Once the VM is ready, SSH into it and check:
df -kh
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        20G   3G   17G   15% /

### 3. 📦 Suggested Minimum System Requirements

* Component          * Minimum Requirment
* Disk (/dev/root)   * 20GB
* Memory [RAM]       * 4GB
* VCPU               * 2Core
* OS                 * Ubuntu

# Description
Before 
This task involves deploying a WordPress application backed by a MySQL database in a Kubernetes cluster. The configuration is modular and secure, utilizing:
ConfigMaps for non-sensitive data
Secrets for sensitive credentials
PersistentVolumeClaims for data storage
Kubernetes Deployments and Services for WordPress and MySQL

## STEP 1: Prepare Storage Paths on Node [perform this on both nodes]
SSH into the node (master or worker, depending on your pod scheduling) and run:

* sudo mkdir -p /mnt/data/mysql`
* sudo mkdir -p /mnt/data/wordpress`
* sudo chmod 777 /mnt/data/mysql /mnt/data/wordpress`

## STEP 2: Create PersistentVolumes (PV)
* kubectl apply -f https://github.com/harishgorla5/WordPress-with-MySQL-on-Kubernetes/blob/main/mysql-deployment.yaml

## STEP 3: Create Secrets and ConfigMap

* kubectl apply -f https://github.com/harishgorla5/WordPress-with-MySQL-on-Kubernetes/blob/main/wordpress-secret.yaml
* kubectl apply -f https://github.com/harishgorla5/WordPress-with-MySQL-on-Kubernetes/blob/main/wordpress-configmap.yaml

## STEP 4: MySQL Deployment + PVC

* kubectl apply -f https://github.com/harishgorla5/WordPress-with-MySQL-on-Kubernetes/blob/main/mysql-deployment.yaml

## STEP 5: WordPress Deployment + PVC

* kubectl apply -f https://github.com/harishgorla5/WordPress-with-MySQL-on-Kubernetes/blob/main/wordpress-deployment.yaml

## STEP 6: Check Status

* kubectl get pv
* kubectl get pvc
* kubectl get pods

All PVCs should be Bound and Pods Running. If not, run:
* kubectl describe pod <pod-name>

## STEP 7: Access WordPress
* kubectl port-forward svc/wordpress-service 8080:80

## STEP 8: Should be able to see the below page 

![image](https://github.com/user-attachments/assets/7b6922f8-ca4c-4d75-9330-1a21ea5a23f2)
 


