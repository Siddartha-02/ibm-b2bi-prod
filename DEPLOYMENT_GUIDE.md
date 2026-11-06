# IBM Sterling B2B Integrator (B2Bi) - Complete Deployment Guide & Troubleshooting Runbook

This runbook documents the complete end-to-end deployment of **IBM Sterling B2B Integrator (Certified Container)** on **AWS EKS** (Kubernetes v1.31) with an **AWS RDS Microsoft SQL Server 2019 Express** backend. It details every prerequisite, architecture decision, configuration file, exact command executed, issue encountered, and applied resolution.

---

## 📑 Table of Contents
1. [Architecture & Topology Overview](#1-architecture--topology-overview)
2. [Prerequisites & Environment State](#2-prerequisites--environment-state)
3. [Phase 1: AWS RDS SQL Server Setup & Network Security](#phase-1-aws-rds-sql-server-setup--network-security)
4. [Phase 2: EKS Storage Provisioning & AWS EBS CSI Driver](#phase-2-eks-storage-provisioning--aws-ebs-csi-driver)
5. [Phase 3: Kubernetes Secrets & Container Registries](#phase-3-kubernetes-secrets--container-registries)
6. [Phase 4: Helm Chart Adjustments & Schema Validation](#phase-4-helm-chart-adjustments--schema-validation)
7. [Phase 5: Resolving Database TLS Handshake Failures](#phase-5-resolving-database-tls-handshake-failures)
8. [Phase 6: Database Initialization Job & Node Sizing Strategy](#phase-6-database-initialization-job--node-sizing-strategy)
9. [Phase 7: Application Health Probes & Startup Tuning](#phase-7-application-health-probes--startup-tuning)
10. [Phase 8: AWS Load Balancer Health Check & Dashboard Verification](#phase-8-aws-load-balancer-health-check--dashboard-verification)
11. [Master Issue & Resolution Reference Table](#master-issue--resolution-reference-table)
12. [Commands Quick Reference Cheat Sheet](#commands-quick-reference-cheat-sheet)

---

## 1. Architecture & Topology Overview

```
                      +---------------------------------------+
                      |         AWS Classic ELB (L4)          |
                      |  TCP 35000 (HTTP) / TCP 35001 (HTTPS) |
                      +-------------------+-------------------+
                                          |
                      +-------------------v-------------------+
                      |      AWS EKS Cluster Node (m7i)       |
                      |   NodePort 30000 / NodePort 30001     |
                      +-------------------+-------------------+
                                          |
                   +----------------------v----------------------+
                   |      Namespace: b2bi                        |
                   |                                             |
                   |  +---------------------------------------+  |
                   |  |  Pod: b2bi-release-b2bi-asi-server-0  |  |
                   |  |  - Container Ports: 50000 / 50001     |  |
                   |  |  - Mounted PVC: b2bi-resources-pvc    |  |
                   |  |    (/ibm/resources/mssql-jdbc.jar)    |  |
                   |  +-------------------+-------------------+  |
                   +----------------------|----------------------+
                                          | JDBC over TLS 1.2 (Port 1433)
                   +----------------------v----------------------+
                   |    AWS RDS Microsoft SQL Server 2019        |
                   |    Instance: b2bi-mssql-db (db.t3.micro)    |
                   |    Database: b2bidb                         |
                   +---------------------------------------------+
```

### Component Details
* **Kubernetes**: AWS EKS v1.31 (`demo-eks-cluster`, Region: `ap-south-1`)
* **Node Group**: `ng-m7i-nodes` with 1 instance of `m7i-flex.large` (2 vCPU, 8 GiB RAM, 50 GiB gp3 root disk)
* **Application Images**:
  * B2Bi Application: `docker.io/siddartha02/b2b-si:latest`
  * B2Bi Database Setup: `docker.io/siddartha1905/b2b-db:latest`
* **Database**: AWS RDS SQL Server Express Edition (`sqlserver-ex` v15.00.4500.2.v1, 30 GB gp2 storage)
* **Storage**: AWS EBS CSI Driver with 1 GiB gp2 PersistentVolume for `mssql-jdbc.jar`
* **Ingress / Exposure**: AWS Classic Elastic Load Balancer (ELB) directly routing to Kubernetes Service NodePorts

---

## 2. Prerequisites & Environment State

Ensure the AWS CLI, `kubectl`, and `helm` are installed and authenticated.

```bash
# Verify AWS CLI authentication and default region
aws sts get-caller-identity
aws configure set default.region ap-south-1

# Verify Kubernetes cluster connectivity
kubectl get nodes -o wide
helm version --short
```

Create the target namespace:
```bash
kubectl create namespace b2bi
```

---

## Phase 1: AWS RDS SQL Server Setup & Network Security

### 1.1 Discover EKS Network Configuration
Retrieve VPC ID and subnets used by the EKS cluster to place RDS in the same VPC:
```bash
VPC_ID=$(aws eks describe-cluster --name demo-eks-cluster --region ap-south-1 --query 'cluster.resourcesVpcConfig.vpcId' --output text)
SUBNET_IDS=$(aws eks describe-cluster --name demo-eks-cluster --region ap-south-1 --query 'cluster.resourcesVpcConfig.subnetIds' --output text)

echo "EKS VPC: $VPC_ID"
echo "Subnets: $SUBNET_IDS"
```

### 1.2 Create DB Subnet Group
```bash
aws rds create-db-subnet-group \
  --db-subnet-group-name b2bi-db-subnet-group \
  --db-subnet-group-description "DB Subnet Group for B2Bi MSSQL RDS" \
  --subnet-ids subnet-0fdbb13fa9aaa8a7e subnet-0bf5d3e74659be94e subnet-02e63010c4adc7bed \
  --region ap-south-1
```

### 1.3 Create RDS Security Group and Allow EKS Worker Ingress
```bash
# Create Security Group
RDS_SG_ID=$(aws ec2 create-security-group \
  --group-name b2bi-rds-mssql-sg \
  --description "Security Group for B2Bi MSSQL RDS" \
  --vpc-id $VPC_ID \
  --region ap-south-1 \
  --output text --query 'GroupId')

echo "Created RDS SG: $RDS_SG_ID"

# Authorize Port 1433 ingress from EKS Node Security Group
NODE_SG_ID="sg-0062b146445f09623"
aws ec2 authorize-security-group-ingress \
  --group-id $RDS_SG_ID \
  --protocol tcp \
  --port 1433 \
  --source-group $NODE_SG_ID \
  --region ap-south-1
```

### 1.4 Provision the RDS SQL Server Express Instance
```bash
aws rds create-db-instance \
  --db-instance-identifier b2bi-mssql-db \
  --db-instance-class db.t3.micro \
  --engine sqlserver-ex \
  --engine-version 15.00.4500.2.v1 \
  --allocated-storage 30 \
  --storage-type gp2 \
  --no-multi-az \
  --master-username sa_admin \
  --master-user-password 'B2Bi#Admin2026_xP9q' \
  --db-subnet-group-name b2bi-db-subnet-group \
  --vpc-security-group-ids $RDS_SG_ID \
  --backup-retention-period 1 \
  --no-publicly-accessible \
  --region ap-south-1
```

Wait until the instance status reports `available`:
```bash
aws rds wait db-instance-available --db-instance-identifier b2bi-mssql-db --region ap-south-1
```

Endpoint acquired: `b2bi-mssql-db.clwemgueom5b.ap-south-1.rds.amazonaws.com:1433`

### 1.5 Pre-create Database `b2bidb`
SQL Server Express does not automatically create custom user databases on launch. Run a lightweight initialization pod to execute `CREATE DATABASE b2bidb`:
```bash
kubectl run test-init-db --rm -i --restart=Never --image=mcr.microsoft.com/mssql-tools \
  -- /opt/mssql-tools/bin/sqlcmd \
  -S b2bi-mssql-db.clwemgueom5b.ap-south-1.rds.amazonaws.com,1433 \
  -U sa_admin -P 'B2Bi#Admin2026_xP9q' \
  -Q "IF NOT EXISTS (SELECT name FROM sys.databases WHERE name = N'b2bidb') CREATE DATABASE b2bidb;"
```

---

## Phase 2: EKS Storage Provisioning & AWS EBS CSI Driver

### ⚠️ Issue Faced: Pods Stuck in `Pending` due to Missing CSI Driver
When attempting to mount PVC `b2bi-resources-pvc` or copy `mssql-jdbc.jar` using a helper pod:
```text
Error from server (BadRequest): pod helper-pvc does not have a host assigned
Events: Waiting for a volume to be created either by the external provisioner 'ebs.csi.aws.com'
```

#### Root Cause:
AWS EKS v1.23+ removed the in-tree Kubernetes AWS cloud provider storage plugin. The default `gp2` StorageClass relies on the external `aws-ebs-csi-driver`, which was not installed.

#### Applied Resolution:
1. **Attach EBS CSI IAM Policy to the Worker Node Instance Role**:
   ```bash
   aws iam attach-role-policy \
     --role-name eksctl-demo-eks-cluster-nodegroup--NodeInstanceRole-wCd6ryWtbZb1 \
     --policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy
   ```

2. **Install the AWS EBS CSI Driver Add-On**:
   ```bash
   aws eks create-addon \
     --cluster-name demo-eks-cluster \
     --addon-name aws-ebs-csi-driver \
     --region ap-south-1
   ```

3. **Verify CSI Driver Pods**:
   ```bash
   kubectl wait --for=condition=Ready pod -l app.kubernetes.io/name=aws-ebs-csi-driver -n kube-system --timeout=180s
   ```

### 2.2 Provision PVC and Stage `mssql-jdbc.jar`
1. **Apply PVC Manifest** ([pvc.yaml](file:///home/ubuntu/ibm-b2bi-prod/pvc.yaml)):
   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: b2bi-resources-pvc
     namespace: b2bi
   spec:
     accessModes:
       - ReadWriteOnce
     storageClassName: gp2
     resources:
       requests:
         storage: 1Gi
   ```
   ```bash
   kubectl apply -f /home/ubuntu/ibm-b2bi-prod/pvc.yaml
   ```

2. **Launch Temporary Pod to Stage Driver**:
   ```bash
   cat << 'EOF' | kubectl apply -f -
   apiVersion: v1
   kind: Pod
   metadata:
     name: helper-pvc
     namespace: b2bi
   spec:
     containers:
     - name: helper
       image: busybox
       command: ["sh", "-c", "mkdir -p /ibm/resources && sleep 3600"]
       volumeMounts:
       - name: resources
         mountPath: /ibm/resources
     volumes:
     - name: resources
       persistentVolumeClaim:
         claimName: b2bi-resources-pvc
   EOF

   kubectl wait --for=condition=Ready pod/helper-pvc -n b2bi --timeout=120s
   ```

3. **Copy `mssql-jdbc.jar` and Verify**:
   ```bash
   kubectl cp /home/ubuntu/mssql-jdbc.jar b2bi/helper-pvc:/ibm/resources/mssql-jdbc.jar
   kubectl exec -n b2bi helper-pvc -- ls -lh /ibm/resources/mssql-jdbc.jar
   kubectl delete pod helper-pvc -n b2bi
   ```

---

## Phase 3: Kubernetes Secrets & Container Registries

### 3.1 Docker Hub Image Pull Secrets
Images are hosted across two separate private Docker Hub accounts:
1. `siddartha02/b2b-si:latest` (Application)
2. `siddartha1905/b2b-db:latest` (DB Setup)

Create the pull secrets:
```bash
# Secret for siddartha02 (B2Bi ASI Image)
kubectl create secret docker-registry dockerhub-secret-b2bi-image \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=siddartha02 \
  --docker-password='<DOCKER_PASSWORD>' \
  --docker-email='<EMAIL>' \
  -n b2bi

# Secret for siddartha1905 (DB Setup Image)
kubectl create secret docker-registry dockerhub-secret-db-image \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=siddartha1905 \
  --docker-password='<DOCKER_PASSWORD>' \
  --docker-email='<EMAIL>' \
  -n b2bi
```

### 3.2 Database & System Passphrase Secrets
```bash
# Database credentials secret
kubectl create secret generic b2b-db-secret \
  --from-literal=dbUser=sa_admin \
  --from-literal=dbPassword='B2Bi#Admin2026_xP9q' \
  -n b2bi

# System Passphrase secret
kubectl create secret generic b2b-system-passphrase-secret \
  --from-literal=systemPassphrase='B2Bi#Admin2026_xP9q' \
  -n b2bi
```

### 3.3 Pre-Generate Frontend TLS Secret
Prevent race conditions with the pre-install certificate hook:
```bash
openssl req -x509 -nodes -sha256 -subj "/CN=b2bi-release-b2bi-asi-frontend-svc.b2bi.svc" \
  -days 730 -newkey rsa:2048 -keyout /tmp/tls.key -out /tmp/tls.crt

kubectl create secret tls b2bi-release-b2bi-asi-frontend-svc \
  --key /tmp/tls.key \
  --cert /tmp/tls.crt \
  -n b2bi

rm -f /tmp/tls.key /tmp/tls.crt
```

### 3.4 Grant Default ServiceAccount RBAC Permissions
```bash
kubectl create role default-sa-role \
  --verb=* \
  --resource=secrets,pods,configmaps,jobs \
  -n b2bi

kubectl create rolebinding default-sa-rolebinding \
  --role=default-sa-role \
  --serviceaccount=b2bi:default \
  -n b2bi
```

---

## Phase 4: Helm Chart Adjustments & Schema Validation

### ⚠️ Issue 1: Helm SemVer Constraint on EKS Build Suffix
* **Symptom**:
  ```text
  Error: INSTALLATION FAILED: chart requires kubeVersion: >=1.21 which is incompatible with Kubernetes v1.31.14-eks-577a51e
  ```
* **Root Cause**: Helm's SemVer parser treats the hyphenated `-eks-` build metadata as a pre-release tag. Standard constraints (e.g. `>=1.21`) exclude pre-release builds unless explicitly formatted.
* **Resolution**: In [`Chart.yaml`](file:///home/ubuntu/ibm-b2bi-prod/Chart.yaml#L31), changed:
  ```yaml
  # From:
  kubeVersion: '>=1.21'
  # To:
  kubeVersion: '>=1.21.0-0'
  ```

### ⚠️ Issue 2: AWS ELB Incompatible `sessionAffinity: ClientIP`
* **Symptom**: AWS Classic ELB creation errors or erratic routing with TCP listeners.
* **Root Cause**: Standard L4 Classic ELBs do not support `sessionAffinity: ClientIP` without specialized annotations.
* **Resolution**: In [`templates/asi-frontend-service.yaml`](file:///home/ubuntu/ibm-b2bi-prod/templates/asi-frontend-service.yaml#L73), changed:
  ```yaml
  sessionAffinity: None
  ```

### 4.3 Custom Values Configuration
Create [`b2bi-custom-values.yaml`](file:///home/ubuntu/ibm-b2bi-prod/b2bi-custom-values.yaml) with the following exact configuration:

```yaml
global:
  license: true
  image:
    repository: "siddartha02/b2b-si"
    tag: "latest"
    digest: ""                        # Must be blank when using Docker Hub tags
    pullPolicy: "IfNotPresent"
    pullSecret: "dockerhub-secret-b2bi-image"

arch:
  amd64: "3 - Most preferred"
  ppc64le: "0 - Do not use"
  s390x: "0 - Do not use"

serviceAccount:
  name: default

asi:
  replicaCount: 1
  env:
    jvmOptions: "-Dcom.ibm.jsse2.overrideDefaultTLS=true -Djdk.tls.client.protocols=TLSv1.2"
  startupProbe:
    command: "/bin/sh"
    arg:
      - "-c"
      - "/ibm/b2bi/install/bin/b2biLivelinessCheck.sh asi"
    initialDelaySeconds: 60
    timeoutSeconds: 30
    periodSeconds: 30
    failureThreshold: 30
  readinessProbe:
    command: "/bin/sh"
    arg:
      - "-c"
      - "/ibm/b2bi/install/bin/b2biLivelinessCheck.sh asi"
    initialDelaySeconds: 10
    timeoutSeconds: 30
    periodSeconds: 30
  resources:
    requests:
      cpu: "1000m"
      memory: "4Gi"
      ephemeral-storage: "2Gi"
    limits:
      cpu: "1800m"
      memory: "6Gi"
      ephemeral-storage: "4Gi"
  autoscaling:
    enabled: false
  frontendService:
    type: LoadBalancer
    ports:
      http:
        name: http
        port: 35000
        targetPort: http
        protocol: TCP
      https:
        name: https
        port: 35001
        targetPort: https
        protocol: TCP
  backendService:
    type: ClusterIP
    ports:
      - name: adapter-1
        port: 30201
        targetPort: 30201
        protocol: TCP

# Scale unused components to 0 to conserve resources
ac:
  replicaCount: 0

api:
  replicaCount: 0

logs:
  enableAppLogOnConsole: true

persistence:
  enabled: true
  useDynamicProvisioning: true

appResourcesPVC:
  enabled: true
  storageClassName: "gp2"
  accessMode: "ReadWriteOnce"
  size: "1Gi"
  preDefinedResourcePVCName: "b2bi-resources-pvc"

appDocumentsPVC:
  enabled: false

ingress:
  enabled: false

setupCfg:
  basePort: 50000
  defaultDocumentStorageType: DB
  systemPassphraseSecret: "b2b-system-passphrase-secret"
  dbVendor: "MSSQL"
  dbHost: "b2bi-mssql-db.clwemgueom5b.ap-south-1.rds.amazonaws.com"
  dbPort: 1433
  dbData: "b2bidb"
  dbDrivers: "mssql-jdbc.jar"
  dbSecret: "b2b-db-secret"
  dbCreateSchema: true
  usessl: false
  tlsVersion: "TLSv1.2"
  mssqlTrustServerCertificate: "true"
  adminEmailAddress: "admin@example.com"
  smtpHost: "localhost"
  enableFipsMode: false
  nistComplianceMode: "off"
  licenseAcceptEnableSfg: false
  licenseAcceptEnableEbics: false
  licenseAcceptEnableFinancialServices: false
  licenseAcceptEnableFileOperation: false

env:
  extraEnvs:
    - name: IBM_JAVA_OPTIONS
      value: "-Dcom.ibm.jsse2.overrideDefaultTLS=true -Djdk.tls.client.protocols=TLSv1.2"

dataSetup:
  enabled: false
  upgrade: false
  image:
    repository: "siddartha1905/b2b-db"
    tag: "latest"
    digest: ""
    pullPolicy: "IfNotPresent"
    pullSecret: "dockerhub-secret-db-image"

test:
  image:
    repository: "docker.io/bitnami"
    name: "kubectl"
    tag: "latest"
    digest: ""
    pullPolicy: "IfNotPresent"

purge:
  enabled: false
```

---

## Phase 5: Resolving Database TLS Handshake Failures

### ⚠️ Issue Faced: `Failed to get a connection` / SSL Protocol Rejection
* **Symptom**:
  ```text
  Failed to get a connection.
  The driver couldn't establish a secure connection to SQL Server using SSL encryption.
  ```
* **Root Cause**:
  * IBM container classes (`SIDockerSetupBootstrapper` and `DatabaseUtil`) default to TLS 1.0 when negotiating JDBC connections.
  * AWS RDS SQL Server strictly mandates **TLS 1.2** and drops older handshake attempts immediately.
* **Applied Resolution**:
  1. Add `tlsVersion: "TLSv1.2"` and `mssqlTrustServerCertificate: "true"` into `setupCfg` in [`b2bi-custom-values.yaml`](file:///home/ubuntu/ibm-b2bi-prod/b2bi-custom-values.yaml). The Helm template converts these into:
     ```properties
     TLS_VERSION=TLSv1.2
     MSSQL_TRUST_SERVER_CERTIFICATE=true
     ```
  2. Inject system JVM options into the container runtime:
     ```properties
     -Dcom.ibm.jsse2.overrideDefaultTLS=true -Djdk.tls.client.protocols=TLSv1.2
     ```
     configured in `env.extraEnvs[0]` (`IBM_JAVA_OPTIONS`) and `asi.env.jvmOptions`.

---

## Phase 6: Database Initialization Job & Node Sizing Strategy

### ⚠️ Issue Faced: Node Resource Deadlock
* **Symptom**: `db-setup-job` pod remained `Pending` indefinitely (`0/1 nodes available: Insufficient cpu / memory`).
* **Root Cause**: The cluster runs a single `m7i-flex.large` node (2 vCPU, 8 GiB). The `asi-server-0` pod was claiming 4 GiB RAM and 1 CPU, leaving insufficient headroom for the `db-setup` pod (requesting another 4 GiB RAM and 1 CPU).

### Applied Resolution (Sequential Staging):
1. **Scale ASI Server to 0**:
   ```bash
   kubectl scale statefulset b2bi-release-b2bi-asi --replicas=0 -n b2bi
   ```

2. **Trigger Database Setup Job via Helm Upgrade**:
   Temporarily enable `dataSetup.enabled=true` in [`b2bi-custom-values.yaml`](file:///home/ubuntu/ibm-b2bi-prod/b2bi-custom-values.yaml):
   ```bash
   helm upgrade b2bi-release /home/ubuntu/ibm-b2bi-prod \
     -f /home/ubuntu/ibm-b2bi-prod/b2bi-custom-values.yaml \
     --set dataSetup.enabled=true \
     -n b2bi --timeout 30m
   ```

3. **Monitor Schema & Factory Seed Execution**:
   ```bash
   # Follow logs of the DB initialization job
   kubectl logs -f job/b2bi-release-b2bi-db-setup -n b2bi
   ```
   *Execution stages witnessed*:
   - Table and index generation: **Completed** (~400 tables)
   - Entity source generation & compilation: **Completed** (1,880 Java source files compiled)
   - Factory setup & migration: **Completed**
   - Final log: `DB setup has completed successfully` (Exit code 0).

4. **Cleanup DB Job and Set `dataSetup.enabled=false`**:
   ```bash
   kubectl delete job b2bi-release-b2bi-db-setup -n b2bi
   ```
   Update [`b2bi-custom-values.yaml`](file:///home/ubuntu/ibm-b2bi-prod/b2bi-custom-values.yaml) to ensure `dataSetup.enabled: false`.

---

## Phase 7: Application Health Probes & Startup Tuning

### ⚠️ Issue Faced: Pod CrashLoop from Failed HTTPS Probe
* **Symptom**: `asi-server-0` restarted every ~5 minutes during startup.
* **Root Cause**:
  * Default chart configured `httpGet` against port `50001` with path `/dashboard/`.
  * The node Kubelet failed the TLS handshake against the internal self-signed certificate.
  * Building UI WAR files (`admin.war`, `dashboard.war`) takes ~3–4 minutes, during which HTTP listeners are not active.

### Applied Resolution:
1. **Update Probe Template**:
   Modified [`templates/asi-statefulset.yaml`](file:///home/ubuntu/ibm-b2bi-prod/templates/asi-statefulset.yaml#L622-L648) to support `exec` commands:
   ```yaml
   startupProbe:
   {{- if .Values.asi.startupProbe.command }}
     exec:
       command:
       - {{ .Values.asi.startupProbe.command }}
   {{- range $i, $arg := .Values.asi.startupProbe.arg }}
       - {{ $arg }}
   {{- end }}
   {{- else }}
     httpGet:
       ...
   {{- end }}
   ```
2. **Update Schema**:
   Allowed `command` and `arg` under `startupProbe` in [`values.schema.json`](file:///home/ubuntu/ibm-b2bi-prod/values.schema.json).
3. **Configure Exec Probes in Values**:
   Use IBM's certified CLI utility:
   ```yaml
   asi:
     startupProbe:
       command: "/bin/sh"
       arg:
         - "-c"
         - "/ibm/b2bi/install/bin/b2biLivelinessCheck.sh asi"
       initialDelaySeconds: 60
       timeoutSeconds: 30
       periodSeconds: 30
       failureThreshold: 30
     readinessProbe:
       command: "/bin/sh"
       arg:
         - "-c"
         - "/ibm/b2bi/install/bin/b2biLivelinessCheck.sh asi"
       initialDelaySeconds: 10
       timeoutSeconds: 30
       periodSeconds: 30
   ```

4. **Deploy Application Server**:
   ```bash
   helm upgrade b2bi-release /home/ubuntu/ibm-b2bi-prod \
     -f /home/ubuntu/ibm-b2bi-prod/b2bi-custom-values.yaml \
     -n b2bi
   ```

---

## Phase 8: AWS Load Balancer Health Check & Dashboard Verification

### ⚠️ Issue Faced: ELB Reports `OutOfService`
* **Symptom**: Browser requests to the ELB timed out.
* **Root Cause**: The default ELB health check pointed to an HTTP path expecting 200 OK, while the backend pod was listening exclusively on HTTPS / specialized ports.

### Applied Resolution:
1. Identify the Classic Load Balancer name:
   ```bash
   aws elb describe-load-balancers --region ap-south-1 --query 'LoadBalancerDescriptions[*].LoadBalancerName'
   ```
2. Reconfigure ELB health check to use TCP port `30001` (mapped to pod HTTPS port `50001`):
   ```bash
   aws elb configure-health-check \
     --load-balancer-name ab6158e484f2a41c88c8fe6299c78efb \
     --health-check Target=TCP:30001,Interval=10,Timeout=5,UnhealthyThreshold=3,HealthyThreshold=2 \
     --region ap-south-1
   ```
3. Verify ELB instance health:
   ```bash
   aws elb describe-instance-health \
     --load-balancer-name ab6158e484f2a41c88c8fe6299c78efb \
     --region ap-south-1
   ```
   *Status*: `InService`

---

## Master Issue & Resolution Reference Table

| # | Component | Error / Symptom | Root Cause | Resolution |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **EKS Storage** | `pod helper-pvc does not have a host assigned` (PVC stuck `Pending`) | EKS v1.23+ lacks in-tree EBS driver; `gp2` needs `aws-ebs-csi-driver` add-on. | Attached `AmazonEBSCSIDriverPolicy` IAM policy; installed `aws-ebs-csi-driver` add-on. |
| **2** | **Helm / SemVer** | `chart requires kubeVersion: >=1.21 incompatible with 1.31.14-eks-577a51e` | Hyphenated `-eks-` build string is treated as pre-release tag by Helm SemVer parser. | Changed constraint in [`Chart.yaml`](file:///home/ubuntu/ibm-b2bi-prod/Chart.yaml#L31) to `kubeVersion: '>=1.21.0-0'`. |
| **3** | **Chart Validation** | Template failure on `dbPort`, `opencontent` digests, and missing properties | Strict constraints in [`values.schema.json`](file:///home/ubuntu/ibm-b2bi-prod/values.schema.json) and `validation.tpl`. | Cleared image digests, typed port as integer, added mandatory email and secret values. |
| **4** | **RBAC** | Pre-install hook job failed to query or create TLS secrets | Default ServiceAccount in `b2bi` namespace had no secret permissions. | Created `Role` and `RoleBinding` granting full resource permissions to `default` SA in `b2bi`. |
| **5** | **Kubernetes Service** | `sessionAffinity: ClientIP` conflict on LoadBalancer service | AWS Classic ELB (TCP/L4) does not support ClientIP session affinity without annotations. | Changed `sessionAffinity: None` in [`templates/asi-frontend-service.yaml`](file:///home/ubuntu/ibm-b2bi-prod/templates/asi-frontend-service.yaml#L73). |
| **6** | **Database TLS** | `Failed to get a connection` / SSL handshake failure with RDS SQL Server | B2Bi runtime defaulted to TLS 1.0; AWS RDS SQL Server strictly enforces TLS 1.2. | Injected `tlsVersion: TLSv1.2` in `setupCfg` and `-Dcom.ibm.jsse2.overrideDefaultTLS=true -Djdk.tls.client.protocols=TLSv1.2` in JVM options. |
| **7** | **RDS Schema** | Database `b2bidb` not found during initial table creation | SQL Server Express does not auto-create custom databases on instance launch. | Pre-created `b2bidb` using a temporary pod running `sqlcmd`. |
| **8** | **Node Scheduling** | `db-setup-job` stuck in `Pending` (`Insufficient cpu / memory`) | Single `m7i-flex.large` node cannot run both ASI (4G) and DB Setup (4G) simultaneously. | Scaled `asi-server` to 0, executed DB setup to completion, then scaled ASI back to 1. |
| **9** | **Kubelet Probes** | `asi-server-0` repeatedly killed during startup | Kubelet HTTPS probe failed self-signed TLS handshake during WAR compilation. | Updated template to support `exec` probes; configured `/ibm/b2bi/install/bin/b2biLivelinessCheck.sh asi`. |
| **10** | **AWS ELB** | ELB instances `OutOfService`; dashboard unreachable | Classic ELB HTTP health check failed on container TLS port. | Reconfigured ELB health check to `TCP:30001` (mapped to container port 50001). |

---

## Commands Quick Reference Cheat Sheet

```bash
# 1. Check Pods and PVC Status
kubectl get pods,pvc,svc -n b2bi -o wide

# 2. View ASI Application Logs
kubectl logs -f b2bi-release-b2bi-asi-server-0 -n b2bi

# 3. Test In-Cluster Certified Health Check
kubectl exec -it b2bi-release-b2bi-asi-server-0 -n b2bi -- \
  /ibm/b2bi/install/bin/b2biLivelinessCheck.sh asi

# 4. Dry Run Helm Upgrade
helm upgrade b2bi-release /home/ubuntu/ibm-b2bi-prod \
  -f /home/ubuntu/ibm-b2bi-prod/b2bi-custom-values.yaml \
  -n b2bi --dry-run

# 5. Apply Helm Upgrade
helm upgrade b2bi-release /home/ubuntu/ibm-b2bi-prod \
  -f /home/ubuntu/ibm-b2bi-prod/b2bi-custom-values.yaml \
  -n b2bi

# 6. Check AWS ELB Instance Health
aws elb describe-instance-health \
  --load-balancer-name ab6158e484f2a41c88c8fe6299c78efb \
  --region ap-south-1
```

---

## Verification & Active Endpoints

* **Admin Dashboard HTTPS URL**:
  `https://ab6158e484f2a41c88c8fe6299c78efb-1703485510.ap-south-1.elb.amazonaws.com:35001/dashboard/`
* **Default Credentials**: Username `admin`, Password `password` (or master system passphrase)
* **RDS SQL Server Host**: `b2bi-mssql-db.clwemgueom5b.ap-south-1.rds.amazonaws.com:1433`
* **Target Database**: `b2bidb`
