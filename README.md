# Kubernetes Storage & Volumes Lab 🚀

This project demonstrates hands-on Kubernetes storage concepts including:

- emptyDir
- hostPath
- PersistentVolume (PV)
- PersistentVolumeClaim (PVC)
- Multi-volume Pod (emptyDir + PVC + ConfigMap)

---

## 🏗️ Architecture Overview

Kubernetes does not store data inside containers permanently.

Instead, it uses volumes:

Pod → Volume → Storage Backend

We implemented:

- Ephemeral storage → emptyDir  
- Node-based storage → hostPath  
- Cluster storage → PV + PVC  
- Configuration → ConfigMap  

---

## 📁 Project Structure

```
.
├── 01-emptydir-volume.yaml
├── 02-hostpath-volume.yaml
├── 03-persistentvolume.yaml
├── 04-persistentvolumeclaim.yaml
├── 05-pod-with-pvc.yaml
├── 06-app-pvc.yaml
├── 06-app-pv.yaml
├── 07-multi-volume-pod.yaml
└── README.md

```
---

## 🧪 Labs Breakdown

### 1️⃣ emptyDir Volume

- Shared storage between containers in the same Pod  
- Data is deleted when the Pod is deleted  

📸 **Output:**

![emptyDir](screenshots/emptydir.png)

---

### 2️⃣ hostPath Volume

- Mounts a directory from the Node  
- Changes on the node reflect immediately inside the Pod  

📸 **Before / After Update:**

![hostPath](screenshots/hostpath.png)

---

### 3️⃣ PersistentVolume (PV)

- Pre-provisioned storage inside the cluster  
- Independent from Pods lifecycle  

📸 **PV Created:**

![pv](screenshots/pv.png)

---

### 4️⃣ PersistentVolumeClaim (PVC)

- Requests storage from PV  
- Automatically binds when conditions match  

📸 **PV + PVC Bound:**

![pvc](screenshots/pv-pvc.png)

---

### 5️⃣ Pod with PVC

- Data persists even after Pod deletion  
- Demonstrates real persistent storage  

📸 **Data Persistence:**

![persistence](screenshots/pvc-persistence.png)

---

### 6️⃣ Multi-Volume Pod

Pod uses 3 types of storage:

- emptyDir → temporary cache  
- PVC → persistent data  
- ConfigMap → configuration  

📸 **Multi Volume Output:**

![multi](screenshots/multi-volume.png)

---

## ⚙️ Key Commands

```bash
kubectl apply -f .
kubectl get pods
kubectl get pv,pvc
kubectl describe pod <pod-name>
kubectl exec <pod> -- ls
```

🧠 Key Concepts

emptyDir → temporary storage

hostPath → node-level storage

PV → cluster storage resource

PVC → storage request

ConfigMap → configuration injection

🎯 What I Learned

How Kubernetes handles storage layers

Difference between ephemeral and persistent storage

Real-world usage of PV and PVC

Multi-volume architecture design

👨‍💻 Author

Ahmed Amr
DevOps Engineer
