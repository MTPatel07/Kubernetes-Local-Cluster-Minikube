# Kubernetes Hands-On Learning Project
## Local Multi-Tier App Stack with Minikube

[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28+-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Minikube](https://img.shields.io/badge/Minikube-Local_Cluster-F5A800?style=for-the-badge&logo=kubernetes&logoColor=white)](https://minikube.sigs.k8s.io/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://mysql.com/)
[![Nginx](https://img.shields.io/badge/Nginx-Alpine-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)

A **production-pattern Kubernetes learning project** that deploys a resilient, self-healing multi-tier application stack locally using Minikube. Demonstrates persistence, self-healing, rolling deployments, secrets management, and chaos engineering.

---

## 📋 Table of Contents

- [Architecture Overview](#-architecture-overview)
- [File Structure](#-file-structure)
- [Kubernetes Concepts Used](#-kubernetes-concepts-used)
- [Prerequisites](#-prerequisites)
- [Step-by-Step Setup](#-step-by-step-setup)
- [Explore the Running Cluster](#-explore-the-running-cluster)
- [Chaos Engineering Tests](#-chaos-engineering-tests)
- [Data Persistence Validation](#-data-persistence-validation)
- [Rolling Update Demo](#-rolling-update-demo)
- [Debugging Cheat Sheet](#-debugging-cheat-sheet)
- [Teardown](#-teardown)

---

## 🏗 Architecture Overview

```
                        ┌─────────────────────────────────────────────┐
                        │           MINIKUBE CLUSTER                  │
                        │                                             │
  External Browser      │  ┌──────────────────────────────────────┐   │
  http://               │  │      web-app-service (NodePort)       │   │
  <minikube-ip>:30080   │  │      Port: 30080 → Pod Port: 80       │   │
        │               │  └────────────┬─────────────────────────┘   │
        │               │               │ Load Balances (round-robin)  │
        │               │    ┌──────────▼─────────────────────────┐   │
        │               │    │   web-app-deployment (3 replicas)  │   │
        └──────────────►│    │  ┌──────────┐ ┌──────────┐ ┌────┐  │   │
                        │    │  │ nginx    │ │ nginx    │ │ .. │  │   │
                        │    │  │ Pod #1   │ │ Pod #2   │ │    │  │   │
                        │    │  │ :80      │ │ :80      │ │    │  │   │
                        │    │  └──────────┘ └──────────┘ └────┘  │   │
                        │    │    envFrom: app-config (ConfigMap)  │   │
                        │    └───────────────┬────────────────────┘   │
                        │                    │                         │
                        │    ┌───────────────▼────────────────────┐   │
                        │    │   mysql-service (ClusterIP :3306)  │   │
                        │    └───────────────┬────────────────────┘   │
                        │                    │                         │
                        │    ┌───────────────▼────────────────────┐   │
                        │    │     mysql-deployment (1 replica)   │   │
                        │    │  MYSQL_ROOT_PASSWORD ← Secret      │   │
                        │    │  /var/lib/mysql ← PVC (mysql-pvc)  │   │
                        │    └───────────────┬────────────────────┘   │
                        │                    │                         │
                        │    ┌───────────────▼────────────────────┐   │
                        │    │  mysql-pvc → mysql-pv              │   │
                        │    │  → /mnt/data/mysql (Minikube disk) │   │
                        │    └────────────────────────────────────┘   │
                        └─────────────────────────────────────────────┘
```

---

## 📁 File Structure

```
Kubernetes Local Cluster (Minikube)/
└── k8s/
    ├── 01-storage.yaml     # PersistentVolume (hostPath) + PersistentVolumeClaim
    ├── 02-config.yaml      # Secret (MySQL password) + ConfigMap (app env vars)
    ├── 03-database.yaml    # MySQL Deployment + ClusterIP Service
    ├── 04-web-app.yaml     # Nginx Deployment (3 replicas) + NodePort Service
    └── README.md           # This file
```

### Apply Order Matters!

```
01-storage  →  02-config  →  03-database  →  04-web-app
(PV/PVC)      (Secret/CM)    (MySQL)          (Nginx)
```

Each layer depends on the previous one being available first.

---

## 🧠 Kubernetes Concepts Used

| Concept | File | What It Demonstrates |
|---|---|---|
| **PersistentVolume** | 01-storage.yaml | Static storage provisioning on Minikube |
| **PersistentVolumeClaim** | 01-storage.yaml | How pods request and bind storage |
| **Secret** | 02-config.yaml | Storing sensitive data (never in plain YAML) |
| **ConfigMap** | 02-config.yaml | Externalizing app configuration from images |
| **Deployment** | 03, 04 | Declarative pod management + self-healing |
| **ReplicaSet** (implicit) | 03, 04 | Maintaining the desired number of pods |
| **Init Container** | 03-database.yaml | Pre-flight cleanup before main container |
| **Liveness Probe** | 03, 04 | Auto-restart unhealthy containers |
| **Readiness Probe** | 03, 04 | Gate traffic to only healthy pods |
| **Startup Probe** | 04-web-app.yaml | Give slow containers time to initialize |
| **Rolling Update** | 04-web-app.yaml | Zero-downtime deployments |
| **ClusterIP Service** | 03-database.yaml | Internal service discovery (DB) |
| **NodePort Service** | 04-web-app.yaml | External access to web app |
| **Resource Limits** | 03, 04 | Prevent pods from starving the node |
| **Pod Anti-Affinity** | 04-web-app.yaml | Spread replicas across nodes |
| **envFrom (ConfigMap)** | 04-web-app.yaml | Bulk-inject config as environment variables |
| **secretKeyRef** | 03-database.yaml | Inject individual secret values |
| **lifecycle.postStart** | 04-web-app.yaml | Run script after container starts |

---

## ⚙️ Prerequisites

Install all three tools before proceeding:

### 1. Docker Desktop
> Required as the container runtime backend for Minikube.

- Windows/Mac: [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
- Verify: `docker --version`

### 2. Minikube
> Runs a single-node Kubernetes cluster locally inside Docker.

```powershell
# Windows (using winget)
winget install Kubernetes.minikube

# macOS
brew install minikube
```

- Verify: `minikube version`

### 3. kubectl
> The command-line tool for communicating with the Kubernetes cluster.

```powershell
# Windows (using winget)
winget install Kubernetes.kubectl

# macOS
brew install kubectl
```

- Verify: `kubectl version --client`

---

## 🚀 Step-by-Step Setup

### Step 1 — Start Minikube

```bash
# Start Minikube with Docker driver, allocate 2 CPUs and 4GB RAM
minikube start --driver=docker --cpus=2 --memory=4096

# Verify the cluster is running
minikube status
```

Expected output:
```
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

```bash
# Confirm kubectl is pointed at Minikube
kubectl cluster-info
```

---

### Step 2 — Apply the Manifests (in order!)

Navigate to the `k8s/` directory:

```bash
cd "E:\mahek-sem7\Kubernetes Local Cluster (Minikube)\k8s"
```

**Apply each file one by one:**

```bash
# Layer 1: Storage (PV + PVC — must exist before MySQL)
kubectl apply -f 01-storage.yaml
```
```
persistentvolume/mysql-pv created
persistentvolumeclaim/mysql-pvc created
```

```bash
# Layer 2: Config (Secret + ConfigMap — must exist before pods reference them)
kubectl apply -f 02-config.yaml
```
```
secret/mysql-secrets created
configmap/app-config created
```

```bash
# Layer 3: Database (MySQL Deployment + ClusterIP Service)
kubectl apply -f 03-database.yaml
```
```
deployment.apps/mysql-deployment created
service/mysql-service created
```

```bash
# Layer 4: Web Application (Nginx Deployment + NodePort Service)
kubectl apply -f 04-web-app.yaml
```
```
deployment.apps/web-app-deployment created
service/web-app-service created
```

**Or apply all at once after first sequential setup:**
```bash
kubectl apply -f .
```

---

### Step 3 — Wait for Pods to be Ready

```bash
# Watch pods in real-time (press Ctrl+C when all are Running)
kubectl get pods --watch
```

Expected final state:
```
NAME                                   READY   STATUS    RESTARTS   AGE
mysql-deployment-XXXXXXXXXX-XXXXX      1/1     Running   0          2m
web-app-deployment-XXXXXXXXXX-XXXXX    1/1     Running   0          1m
web-app-deployment-XXXXXXXXXX-YYYYY    1/1     Running   0          1m
web-app-deployment-XXXXXXXXXX-ZZZZZ    1/1     Running   0          1m
```

> ⏳ MySQL takes ~30-45 seconds to fully initialize. The init container (busybox cleanup) runs first, then the main MySQL container starts.

---

### Step 4 — Open the Web App in Your Browser

**Method A: Automatic tunnel (easiest)**

```bash
minikube service web-app-service
# Opens the browser automatically and prints the URL
```

**Method B: Get URL manually**

```bash
minikube service web-app-service --url
# Prints: http://127.0.0.1:XXXXX

# OR use Minikube IP + NodePort
minikube ip
# Example: 192.168.49.2
# Then open: http://192.168.49.2:30080
```

**Method C: kubectl port-forward**

```bash
kubectl port-forward service/web-app-service 8080:80
# Open: http://localhost:8080
```

You should see the **Kubernetes Demo page** — a dark-themed status page confirming the app is running inside Minikube.

---

## 🔍 Explore the Running Cluster

```bash
# ── Full Overview ─────────────────────────────────────────────
kubectl get all                          # All resources in default namespace
kubectl get pv,pvc                       # Storage: PV and PVC status
kubectl get secret,configmap             # Config: Secrets and ConfigMaps

# ── Pods ──────────────────────────────────────────────────────
kubectl get pods -o wide                 # Shows pod IPs and which node they run on
kubectl describe pod <pod-name>          # Full details: events, probes, env vars

# ── Services ──────────────────────────────────────────────────
kubectl get services
kubectl describe service web-app-service # NodePort details (check nodePort: 30080)
kubectl describe service mysql-service   # ClusterIP details

# ── Deployments ───────────────────────────────────────────────
kubectl get deployments
kubectl describe deployment web-app-deployment

# ── Inspect Config Values ─────────────────────────────────────
kubectl describe configmap app-config
# Shows: DB_HOST=mysql-service, DB_USER=root, APP_ENV=development

# ── Decode the Secret ─────────────────────────────────────────
kubectl get secret mysql-secrets -o jsonpath='{.data.db-root-password}' | base64 --decode
# Output: SuperSecretPassword123

# ── Logs ──────────────────────────────────────────────────────
kubectl logs -l app=web-app --all-containers   # All web-app pod logs
kubectl logs -l app=mysql                      # MySQL logs
kubectl logs <pod-name> --previous             # Logs from a previously crashed container

# ── Cluster Events ────────────────────────────────────────────
kubectl get events --sort-by='.lastTimestamp'
```

---

## 🔥 Chaos Engineering Tests

### Test 1: Self-Healing — Delete a Web App Pod

This test proves Kubernetes automatically replaces failed pods.

```bash
# Terminal 1: List pods and pick one to delete
kubectl get pods -l app=web-app

# Terminal 2: Watch pods in real-time
kubectl get pods -l app=web-app --watch

# Terminal 1: Delete a pod (replace with actual name from above)
kubectl delete pod web-app-deployment-XXXXXXXXXX-XXXXX
```

**What you see in Terminal 2:**
```
web-app-deployment-XXXXXXX-XXXXX   1/1   Terminating       0   5m
web-app-deployment-XXXXXXX-NEWXX   0/1   Pending           0   0s
web-app-deployment-XXXXXXX-NEWXX   0/1   ContainerCreating 0   1s
web-app-deployment-XXXXXXX-NEWXX   1/1   Running           0   8s
```

**What happened?**
1. Pod deleted → actual count (2) < desired count (3).
2. ReplicaSet controller created a new pod immediately.
3. The web app **never went below 2 replicas** — traffic was uninterrupted.

**Prove traffic never stopped (run this before deleting the pod):**

```bash
# On Windows PowerShell:
while ($true) { try { $r = Invoke-WebRequest -Uri "http://$(minikube ip):30080" -UseBasicParsing; Write-Host "$(Get-Date -Format HH:mm:ss) → $($r.StatusCode)" } catch { Write-Host "$(Get-Date -Format HH:mm:ss) → FAILED" }; Start-Sleep 1 }

# On macOS/Linux:
while true; do curl -s -o /dev/null -w "%{http_code}\n" http://$(minikube ip):30080; sleep 1; done
# Should always print 200 — never fails!
```

---

### Test 2: Make a Pod Fail its Liveness Probe

```bash
# Stop Nginx's main process inside a pod
kubectl exec -it <web-app-pod-name> -- nginx -s stop

# Watch Kubernetes detect the failure and restart the container
kubectl get pods -l app=web-app --watch
# After ~3 failures × 20s interval = ~60s, Kubernetes restarts the container
# RESTARTS column will increment from 0 to 1
```

---

### Test 3: Stress Test with Multiple Deletes

```bash
# Delete ALL web-app pods at once — Kubernetes recreates all 3
kubectl delete pods -l app=web-app

# Watch them all come back
kubectl get pods -l app=web-app --watch
```

---

## 💾 Data Persistence Validation

This test proves MySQL data survives pod restarts because it lives on the PV (host disk), not inside the container.

### Step 1: Write Data to MySQL

```bash
# Connect to the MySQL pod (the $() command auto-selects the pod name)
kubectl exec -it $(kubectl get pod -l app=mysql -o jsonpath='{.items[0].metadata.name}') -- \
  mysql -u root -pSuperSecretPassword123
```

Inside the MySQL shell:

```sql
-- Switch to the default database
USE appdb;

-- Create a test table
CREATE TABLE students (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(100) NOT NULL,
  course     VARCHAR(100) NOT NULL,
  enrolled   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert some data
INSERT INTO students (name, course) VALUES
  ('Mahek Patel',   'Cloud & DevOps'),
  ('Aksha Shah',    'Kubernetes & Docker'),
  ('Ravi Mehta',    'AWS & Terraform');

-- Verify data exists
SELECT * FROM students;

EXIT;
```

### Step 2: Verify Data Before Kill

```bash
kubectl exec -it $(kubectl get pod -l app=mysql -o jsonpath='{.items[0].metadata.name}') -- \
  mysql -u root -pSuperSecretPassword123 -e "SELECT * FROM appdb.students;"
```

### Step 3: Kill the MySQL Pod

```bash
# Force-delete the MySQL pod
kubectl delete pod $(kubectl get pod -l app=mysql -o jsonpath='{.items[0].metadata.name}')

# Watch the new pod start (takes ~45-60s for MySQL to fully initialize)
kubectl get pods -l app=mysql --watch
# States: Terminating → Pending → Init:0/1 → PodInitializing → Running → 1/1
```

### Step 4: Query Data from the NEW Pod

```bash
# MySQL is running in a BRAND NEW pod with a different pod name and IP
# But the data is still there because the PVC was re-mounted!
kubectl exec -it $(kubectl get pod -l app=mysql -o jsonpath='{.items[0].metadata.name}') -- \
  mysql -u root -pSuperSecretPassword123 -e "SELECT * FROM appdb.students;"
```

Expected output:
```
+----+--------------+---------------------+---------------------+
| id | name         | course              | enrolled            |
+----+--------------+---------------------+---------------------+
|  1 | Mahek Patel  | Cloud & DevOps      | 2026-06-15 ...      |
|  2 | Aksha Shah   | Kubernetes & Docker | 2026-06-15 ...      |
|  3 | Ravi Mehta   | AWS & Terraform     | 2026-06-15 ...      |
+----+--------------+---------------------+---------------------+
```

✅ **Data survived!** Why? Because it was stored on `/mnt/data/mysql` on the Minikube VM's disk — not inside the container.

**Confirm on the host VM:**
```bash
minikube ssh "ls -la /mnt/data/mysql"
# Shows actual MySQL data files: ibdata1, mysql/, appdb/, #innodb_temp/, etc.
```

---

## 🔄 Rolling Update Demo

See zero-downtime deployments in action — HTTP traffic never drops.

### Step 1: Start a Traffic Monitor

```bash
# macOS/Linux
while true; do
  code=$(curl -s -o /dev/null -w "%{http_code}" http://$(minikube ip):30080)
  echo "$(date +%H:%M:%S) → HTTP $code"
  sleep 0.5
done

# Windows PowerShell
while ($true) {
  try { $r = Invoke-WebRequest -Uri "http://$(minikube ip):30080" -UseBasicParsing; Write-Host "$(Get-Date -Format HH:mm:ss) → $($r.StatusCode)" }
  catch { Write-Host "$(Get-Date -Format HH:mm:ss) → FAILED" }
  Start-Sleep -Milliseconds 500
}
```

### Step 2: Trigger a Rolling Update

```bash
# In a new terminal — change the image tag to trigger a rolling update
kubectl set image deployment/web-app-deployment web-app=nginx:stable-alpine
```

### Step 3: Watch Pods Being Replaced

```bash
kubectl get pods -l app=web-app --watch
# 1 new pod created (4 total), 1 old terminated, repeat until done
```

```bash
# Check rollout progress
kubectl rollout status deployment/web-app-deployment
# Output: deployment "web-app-deployment" successfully rolled out
```

**Traffic monitor always shows HTTP 200** — zero downtime!

### Step 4: Rollback if Needed

```bash
# See rollout history
kubectl rollout history deployment/web-app-deployment

# Roll back to the previous version
kubectl rollout undo deployment/web-app-deployment

# Roll back to a specific revision number
kubectl rollout undo deployment/web-app-deployment --to-revision=1
```

---

## 🐛 Debugging Cheat Sheet

| Symptom | Command | Common Cause |
|---|---|---|
| Pod stuck in `Pending` | `kubectl describe pod <name>` | Insufficient memory or unschedulable node |
| Pod in `CrashLoopBackOff` | `kubectl logs <name> --previous` | App crash, check exit code in describe |
| Pod in `ImagePullBackOff` | `kubectl describe pod <name>` | Wrong image name or tag |
| PVC stuck in `Pending` | `kubectl describe pvc mysql-pvc` | PV storageClassName mismatch |
| Service not routing | `kubectl get endpoints <svc>` | Pod labels don't match service selector |
| App can't reach MySQL | `kubectl exec -it <web-pod> -- env \| grep DB` | ConfigMap not applied |

```bash
# Exec into a running pod for interactive debugging
kubectl exec -it <pod-name> -- /bin/sh        # Alpine-based (Nginx)
kubectl exec -it <pod-name> -- /bin/bash      # Debian-based (MySQL)

# Check what environment variables the pod actually received
kubectl exec -it <web-app-pod> -- env | grep -E "DB_|APP_|POD_"

# Check resource usage (requires metrics-server)
minikube addons enable metrics-server
kubectl top pods
kubectl top nodes

# Minikube dashboard (full visual UI)
minikube dashboard
```

---

## 🗑️ Teardown

### Delete Application Only (keep Minikube)

```bash
# Delete all resources defined in the manifest files
kubectl delete -f "E:\mahek-sem7\Kubernetes Local Cluster (Minikube)\k8s"

# Verify everything removed
kubectl get all
kubectl get pv,pvc
```

### Full Cleanup (delete the Minikube cluster)

```bash
minikube delete
# Deletes the Minikube VM, all containers, and all cluster data
```

---

## 📚 What to Learn Next

| Topic | How to Try |
|---|---|
| **Kubernetes Dashboard** | `minikube dashboard` |
| **Horizontal Pod Autoscaler** | `kubectl autoscale deployment web-app-deployment --cpu-percent=50 --min=3 --max=10` |
| **Ingress Controller** | `minikube addons enable ingress` then create an Ingress resource |
| **Namespaces** | Add `namespace: staging` to separate environments |
| **StatefulSet** | Convert MySQL to a StatefulSet for proper HA with stable pod names |
| **Network Policies** | Restrict which pods can communicate with MySQL |
| **Helm Charts** | Package these manifests into a reusable Helm chart |
| **Resource Quotas** | Add LimitRange and ResourceQuota to the namespace |
| **ConfigMap hot-reload** | Update ConfigMap and watch the app pick up changes |

---

<div align="center">

**Built for learning Kubernetes the right way — with real patterns, not toy examples.**

</div>
