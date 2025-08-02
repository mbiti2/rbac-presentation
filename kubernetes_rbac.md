# RBAC Lab Session

### Practical Session: Comprehensive RBAC in Kubernetes (Step-by-Step)

### **Goal:**

- Set up a 3-node Kubernetes cluster (1 Control Plane, 2 Worker Nodes) using `kubeadm` in Multipass.
- All Kubernetes-related commands, certificate generation, `kubeconfig` creation, and user simulations will be performed inside the `k8s-master` Multipass VM.
- Define and demonstrate `Roles`, `RoleBindings`, `ClusterRoles`, `ClusterRoleBindings`, and `ServiceAccounts`.

**Prerequisites (on your local machine):**

1. **Multipass:** Ensure Multipass is installed.
    - [Multipass Installation Guide](https://www.google.com/search?q=https://multipass.run/docs/install-on-linux)
2. **Internet Connection:** Required for VM provisioning and package/image downloads.

---

### Phase 1: Multipass & Kubeadm Cluster Setup

**Run these commands on your Local Machine's Terminal:**

1. **Launch Multipass Instances:**
    
    ```bash
    multipass launch --name k8s-master --cpus 2 --memory 3G --disk 20G 22.04
    ```
    
    (Wait for the prompt to return before proceeding)
    
    ```bash
    multipass launch --name k8s-worker1 --cpus 1 --memory 2G --disk 20G 22.04
    ```
    
    (Wait for the prompt to return before proceeding)
    
    ```bash
    multipass launch --name k8s-worker2 --cpus 1 --memory 2G --disk 20G 22.04
    ```
    
    (Wait for the prompt to return before proceeding)
    
    *You now have three Ubuntu 22.04 VMs launched.*
    
2. **Access `k8s-master` VM:**
    
    ```bash
    multipass shell k8s-master
    ```
    
    *You are now inside the `k8s-master` VM shell. All subsequent commands (unless otherwise noted) will be run here.*
    

**Inside `k8s-master` VM shell:**

1. **Disable Swap:**
    
    ```bash
    sudo swapoff -a
    ```
    
    ```bash
    sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
    ```
    
2. **Install Docker (Container Runtime):**
    
    ```bash
    sudo apt update
    ```
    
    ```bash
    sudo apt install -y apt-transport-https ca-certificates curl gnupg lsb-release
    ```
    
    ```bash
    sudo mkdir -p /etc/apt/keyrings
    ```
    
    ```bash
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    ```
    
    ```bash
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```
    
    ```bash
    sudo apt update
    ```
    
    ```bash
    sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    ```
    
3. **Configure containerd for Kubernetes:**
    
    ```bash
    sudo mkdir -p /etc/containerd
    ```
    
    ```bash
    sudo containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
    ```
    
    ```bash
    sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
    ```
    
    ```bash
    sudo systemctl restart containerd
    ```
    
    ```bash
    sudo systemctl enable docker.service
    ```
    
    ```bash
    sudo systemctl enable containerd.service
    ```
    
4. **Install kubelet, kubeadm, kubectl:**
    
    ```bash
    curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
    ```
    
    ```bash
    echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
    ```
    
    ```bash
    sudo apt update
    ```
    
    ```bash
    sudo apt install -y kubelet kubeadm kubectl
    ```
    
    ```bash
    sudo apt-mark hold kubelet kubeadm kubectl
    ```
    
    ```bash
    sudo systemctl enable --now kubelet
    ```
    
5. **Set IP Forwarding:**
    
    ```bash
    sudo modprobe overlay
    ```
    
    ```bash
    sudo modprobe br_netfilter
    ```
    
    ```bash
    echo "overlay" | sudo tee /etc/modules-load.d/k8s.conf
    ```
    
    ```bash
    echo "br_netfilter" | sudo tee -a /etc/modules-load.d/k8s.conf
    ```
    
    ```bash
    echo "net.bridge.bridge-nf-call-iptables  = 1" | sudo tee /etc/sysctl.d/k8s.conf
    ```
    
    ```bash
    echo "net.bridge.bridge-nf-call-ip6tables = 1" | sudo tee -a /etc/sysctl.d/k8s.conf
    ```
    
    ```bash
    echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.d/k8s.conf
    ```
    
    ```bash
    sudo sysctl --system
    ```
    
    *You have now configured all Kubernetes dependencies on the master node.*
    
6. **Initialize Kubernetes on the Control Plane:**
    
    ```bash
    sudo kubeadm init --pod-network-cidr=10.244.0.0/16
    ```
    
    *This command will take a few minutes. **Carefully copy the `kubeadm join` command** that appears in the output. It will look similar to this:*
    
    ```bash
    kubeadm join 192.168.64.X:6443 --token abcdef.0123456789abcdef --discovery-token-ca-cert-hash sha256:somehashhere
    ```
    
    *Keep this command handy, you'll need it shortly.*
    
7. **Configure `kubectl` for the `multipass` user:**
    
    ```bash
    mkdir -p $HOME/.kube
    ```
    
    ```bash
    sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    ```
    
    ```bash
    sudo chown $(id -u):$(id -g) $HOME/.kube/config
    ```
    
8. **Install a Pod Network Add-on (Calico):**
    
    ```bash
    kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml
    ```
    
    *This will deploy Calico components to your cluster.*
    

**Exit `k8s-master` VM shell and go back to your Local Machine's Terminal:**

```bash
exit
```

**Back on your Local Machine's Terminal:**

1. **Access `k8s-worker1` VM:**
    
    ```bash
    multipass shell k8s-worker1
    ```
    

**Inside `k8s-worker1` VM shell:**

1. **Disable Swap (same as master):**
    
    ```bash
    sudo swapoff -a
    ```
    
    ```bash
    sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
    ```
    
2. **Install Docker (same as master):**
    
    ```bash
    sudo apt update
    ```
    
    ```bash
    sudo apt install -y apt-transport-https ca-certificates curl gnupg lsb-release
    ```
    
    ```bash
    sudo mkdir -p /etc/apt/keyrings
    ```
    
    ```bash
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    ```
    
    ```bash
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```
    
    ```bash
    sudo apt update
    ```
    
    ```bash
    sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    ```
    
3. **Configure containerd for Kubernetes (same as master):**
    
    ```bash
    sudo mkdir -p /etc/containerd
    ```
    
    ```bash
    sudo containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
    ```
    
    ```bash
    sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
    ```
    
    ```bash
    sudo systemctl restart containerd
    ```
    
    ```bash
    sudo systemctl enable docker.service
    ```
    
    ```bash
    sudo systemctl enable containerd.service
    ```
    
4. **Install kubelet, kubeadm, kubectl (same as master):**
    
    ```bash
    curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
    ```
    
    ```bash
    echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
    ```
    
    ```bash
    sudo apt update
    ```
    
    ```bash
    sudo apt install -y kubelet kubeadm kubectl
    ```
    
    ```bash
    sudo apt-mark hold kubelet kubeadm kubectl
    ```
    
    ```bash
    sudo systemctl enable --now kubelet
    ```
    
5. **Set IP Forwarding (same as master):**
    
    ```bash
    sudo modprobe overlay
    ```
    
    ```bash
    sudo modprobe br_netfilter
    ```
    
    ```bash
    echo "overlay" | sudo tee /etc/modules-load.d/k8s.conf
    ```
    
    ```bash
    echo "br_netfilter" | sudo tee -a /etc/modules-load.d/k8s.conf
    ```
    
    ```bash
    echo "net.bridge.bridge-nf-call-iptables  = 1" | sudo tee /etc/sysctl.d/k8s.conf
    ```
    
    ```bash
    echo "net.bridge.bridge-nf-call-ip6tables = 1" | sudo tee -a /etc/sysctl.d/k8s.conf
    ```
    
    ```bash
    echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.d/k8s.conf
    ```
    
    ```bash
    sudo sysctl --system
    ```
    
6. **Join `k8s-worker1` to the cluster:**
    
    ```bash
    sudo <PASTE_YOUR_KUBEADM_JOIN_COMMAND_HERE>
    ```
    
    *Replace `<PASTE_YOUR_KUBEADM_JOIN_COMMAND_HERE>` with the actual command you copied from `kubeadm init` output.*
    

**Exit `k8s-worker1` VM shell and go back to your Local Machine's Terminal:**

```bash
exit
```

**Back on your Local Machine's Terminal:**

1. **Access `k8s-worker2` VM:**
    
    ```bash
    multipass shell k8s-worker2
    ```
    

**Inside `k8s-worker2` VM shell:**

1. **Repeat Steps 12-16 (Disable Swap, Install Docker, Configure containerd, Install K8s components, Set IP Forwarding) for `k8s-worker2`**
    
    *Instead of pasting all commands here again, assume you repeat them as listed for `k8s-worker1`.*
    
2. **Join `k8s-worker2` to the cluster:**
    
    ```bash
    sudo <PASTE_YOUR_KUBEADM_JOIN_COMMAND_HERE>
    ```
    
    *Again, replace with your copied `kubeadm join` command.*
    

**Exit `k8s-worker2` VM shell and go back to your Local Machine's Terminal:**

```bash
exit
```

**Back on your Local Machine's Terminal:**

1. **Access `k8s-master` VM again:**
    
    ```bash
    multipass shell k8s-master
    ```
    

**Inside `k8s-master` VM shell (**This is where all subsequent Kubernetes operations will happen**):**

1. **Verify Cluster Status:**
    
    ```bash
    kubectl get nodes
    ```
    
    *Wait until all three nodes (`k8s-master`, `k8s-worker1`, `k8s-worker2`) show as `Ready`. This might take a few minutes as Calico initializes on the workers.*
    

---

### Phase 2: RBAC User Setup & Kubeconfig Generation

**Inside `k8s-master` VM shell:**

1. **Create a Working Directory:**
    
    ```bash
    mkdir rbac-demo
    ```
    
    ```bash
    cd rbac-demo
    ```
    
2. **Copy CA Certificate and Key:**
    
    ```bash
    sudo cp /etc/kubernetes/pki/ca.crt .
    ```
    
    ```bash
    sudo cp /etc/kubernetes/pki/ca.key .
    ```
    
    ```bash
    sudo chown ubuntu:ubuntu ca.crt ca.key
    ```
    
3. **Generate Certificates for `dev-user`:**
    
    ```bash
    openssl genrsa -out dev-user.key 2048
    ```
    
    ```bash
    openssl req -new -key dev-user.key -out dev-user.csr -subj "/CN=dev-user/O=developers"
    ```
    
    ```bash
    openssl x509 -req -in dev-user.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out dev-user.crt -days 365
    ```
    
4. **Generate Certificates for `qa-user`:**
    
    ```bash
    openssl genrsa -out qa-user.key 2048
    ```
    
    ```bash
    openssl req -new -key qa-user.key -out qa-user.csr -subj "/CN=qa-user/O=qa-team"
    ```
    
    ```bash
    openssl x509 -req -in qa-user.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out qa-user.crt -days 365
    ```
    
    *Certificates generated for dev-user and qa-user.*
    
5. **Get Cluster Details for Kubeconfig Files:**
    
    ```bash
    CLUSTER_NAME=$(kubectl config view --minify -o jsonpath='{.clusters[0].name}')
    ```
    
    ```bash
    CLUSTER_CA_DATA=$(kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')
    ```
    
    ```bash
    CLUSTER_SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
    ```
    
6. **Create `kubeconfig` File for `dev-user`:**
    
    ```bash
    cat <<EOF > dev-user-kubeconfig.yaml
    apiVersion: v1
    clusters:
    - cluster:
        certificate-authority-data: ${CLUSTER_CA_DATA}
        server: ${CLUSTER_SERVER}
      name: ${CLUSTER_NAME}
    contexts:
    - context:
        cluster: ${CLUSTER_NAME}
        user: dev-user
      name: dev-user-context
    current-context: dev-user-context
    kind: Config
    preferences: {}
    users:
    - name: dev-user
      user:
        client-certificate-data: $(base64 -w 0 dev-user.crt)
        client-key-data: $(base64 -w 0 dev-user.key)
    EOF
    ```
    
7. **Create `kubeconfig` File for `qa-user`:**
    
    ```bash
    cat <<EOF > qa-user-kubeconfig.yaml
    apiVersion: v1
    clusters:
    - cluster:
        certificate-authority-data: ${CLUSTER_CA_DATA}
        server: ${CLUSTER_SERVER}
      name: ${CLUSTER_NAME}
    contexts:
    - context:
        cluster: ${CLUSTER_NAME}
        user: qa-user
      name: qa-user-context
    current-context: qa-user-context
    kind: Config
    preferences: {}
    users:
    - name: qa-user
      user:
        client-certificate-data: $(base64 -w 0 qa-user.crt)
        client-key-data: $(base64 -w 0 qa-user.key)
    EOF
    ```
    
    *Kubeconfig files created for dev-user and qa-user.*
    

---

### Phase 3: RBAC Resource Definition

**Inside `k8s-master` VM shell:**

1. **Create Dedicated Namespace `dev-ns`:**
    
    ```bash
    kubectl create namespace dev-ns
    ```
    
    ```bash
    kubectl get ns dev-ns
    ```
    
2. **Create `role-pod-reader.yaml`:**
    
    ```bash
    cat <<EOF > role-pod-reader.yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: Role
    metadata:
      name: pod-reader
      namespace: dev-ns
    rules:
    - apiGroups: [""]
      resources: ["pods", "pods/log"]
      verbs: ["get", "list", "watch"]
    EOF
    ```
    
3. **Create `rolebinding-qa-user.yaml`:**
    
    ```bash
    cat <<EOF > rolebinding-qa-user.yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: RoleBinding
    metadata:
      name: qa-user-pod-reader-binding
      namespace: dev-ns
    subjects:
    - kind: User
      name: qa-user
      apiGroup: rbac.authorization.k8s.io
    roleRef:
      kind: Role
      name: pod-reader
      apiGroup: rbac.authorization.k8s.io
    EOF
    ```
    
4. **Create `role-deployment-editor.yaml`:**
    
    ```bash
    cat <<EOF > role-deployment-editor.yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: Role
    metadata:
      name: deployment-editor
      namespace: dev-ns
    rules:
    - apiGroups: ["apps"]
      resources: ["deployments", "replicasets"]
      verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
    - apiGroups: [""]
      resources: ["pods", "pods/log", "services"]
      verbs: ["get", "list", "watch"]
    EOF
    ```
    
5. **Create `rolebinding-dev-user.yaml`:**
    
    ```bash
    cat <<EOF > rolebinding-dev-user.yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: RoleBinding
    metadata:
      name: dev-user-deployment-editor-binding
      namespace: dev-ns
    subjects:
    - kind: User
      name: dev-user
      apiGroup: rbac.authorization.k8s.io
    roleRef:
      kind: Role
      name: deployment-editor
      apiGroup: rbac.authorization.k8s.io
    EOF
    ```
    
6. **Create `serviceaccount-my-app.yaml`:**
    
    ```bash
    cat <<EOF > serviceaccount-my-app.yaml
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: my-app-sa
      namespace: dev-ns
    EOF
    ```
    
7. **Create `role-app-permissions.yaml`:**
    
    ```bash
    cat <<EOF > role-app-permissions.yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: Role
    metadata:
      name: app-permissions
      namespace: dev-ns
    rules:
    - apiGroups: [""]
      resources: ["configmaps"]
      verbs: ["get", "list", "watch"]
    - apiGroups: [""]
      resources: ["events"]
      verbs: ["create", "patch"]
    EOF
    ```
    
8. **Create `rolebinding-my-app-sa.yaml`:**
    
    ```bash
    cat <<EOF > rolebinding-my-app-sa.yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: RoleBinding
    metadata:
      name: my-app-sa-binding
      namespace: dev-ns
    subjects:
    - kind: ServiceAccount
      name: my-app-sa
      namespace: dev-ns
    
    roleRef:
      kind: Role
      name: app-permissions
      apiGroup: rbac.authorization.k8s.io
    EOF
    ```
    
9. **Create `clusterrole-all-namespaces-viewer.yaml`:**
    
    ```bash
    cat <<EOF > clusterrole-all-namespaces-viewer.yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRole
    metadata:
      name: all-namespaces-viewer
    rules:
    - apiGroups: [""]
      resources: ["pods", "nodes", "namespaces", "configmaps"]
      verbs: ["get", "list", "watch"]
    - apiGroups: ["apps"]
      resources: ["deployments"]
      verbs: ["get", "list", "watch"]
    EOF
    ```
    
10. **Create `clusterrolebinding-qa-group.yaml`:**
    
    ```bash
    cat <<EOF > clusterrolebinding-qa-group.yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRoleBinding
    metadata:
      name: qa-team-all-namespaces-viewer-binding
    subjects:
    - kind: Group
      name: qa-team
      apiGroup: rbac.authorization.k8s.io
    roleRef:
      kind: ClusterRole
      name: all-namespaces-viewer
      apiGroup: rbac.authorization.k8s.io
    EOF
    ```
    
11. **Apply all RBAC YAML files:**
    
    ```bash
    kubectl apply -f role-pod-reader.yaml
    ```
    
    ```bash
    kubectl apply -f rolebinding-qa-user.yaml
    ```
    
    ```bash
    kubectl apply -f role-deployment-editor.yaml
    ```
    
    ```bash
    kubectl apply -f rolebinding-dev-user.yaml
    ```
    
    ```bash
    kubectl apply -f serviceaccount-my-app.yaml
    ```
    
    ```bash
    kubectl apply -f role-app-permissions.yaml
    ```
    
    ```bash
    kubectl apply -f rolebinding-my-app-sa.yaml
    ```
    
    ```bash
    kubectl apply -f clusterrole-all-namespaces-viewer.yaml
    ```
    
    ```bash
    kubectl apply -f clusterrolebinding-qa-group.yaml
    ```
    

---

### Phase 4: Test RBAC Permissions

**Inside `k8s-master` VM shell:**

1. **Test as `admin-user` (default `KUBECONFIG`):**
    
    ```bash
    kubectl get pods --all-namespaces
    ```
    
    ```bash
    kubectl delete namespace dev-ns
    ```
    
    *This demonstrates the admin user's full privileges.*
    
    *Now, we need to recreate the namespace and RBAC resources for the subsequent tests.*
    
    ```bash
    kubectl create namespace dev-ns
    ```
    
    ```bash
    kubectl apply -f role-pod-reader.yaml
    ```
    
    ```bash
    kubectl apply -f rolebinding-qa-user.yaml
    ```
    
    ```bash
    kubectl apply -f role-deployment-editor.yaml
    ```
    
    ```bash
    kubectl apply -f rolebinding-dev-user.yaml
    ```
    
    ```bash
    kubectl apply -f serviceaccount-my-app.yaml
    ```
    
    ```bash
    kubectl apply -f role-app-permissions.yaml
    ```
    
    ```bash
    kubectl apply -f rolebinding-my-app-sa.yaml
    ```
    
    ```bash
    kubectl apply -f clusterrole-all-namespaces-viewer.yaml
    ```
    
    ```bash
    kubectl apply -f clusterrolebinding-qa-group.yaml
    ```
    
2. **Test as `qa-user` (`qa-user-kubeconfig.yaml`):**
    
    ```bash
    KUBECONFIG=qa-user-kubeconfig.yaml kubectl get pods -n dev-ns
    ```
    
    ```bash
    KUBECONFIG=qa-user-kubeconfig.yaml kubectl run dummy-pod --image=busybox --restart=Never -n dev-ns
    ```
    
    ```bash
    KUBECONFIG=qa-user-kubeconfig.yaml kubectl get deployments -n dev-ns
    ```
    
    ```bash
    KUBECONFIG=qa-user-kubeconfig.yaml kubectl delete pod dummy-pod -n dev-ns --ignore-not-found
    ```
    
    ```bash
    KUBECONFIG=qa-user-kubeconfig.yaml kubectl get pods -n default
    ```
    
    ```bash
    KUBECONFIG=qa-user-kubeconfig.yaml kubectl get nodes
    ```
    
3. **Test as `dev-user` (`dev-user-kubeconfig.yaml`):**
    
    ```bash
    KUBECONFIG=dev-user-kubeconfig.yaml kubectl get pods -n dev-ns
    ```
    
    ```bash
    KUBECONFIG=dev-user-kubeconfig.yaml kubectl create deployment my-nginx --image=nginx -n dev-ns
    ```
    
    ```bash
    KUBECONFIG=dev-user-kubeconfig.yaml kubectl get deployments,pods -n dev-ns
    ```
    
    ```bash
    KUBECONFIG=dev-user-kubeconfig.yaml kubectl delete deployment my-nginx -n dev-ns
    ```
    
    ```bash
    KUBECONFIG=dev-user-kubeconfig.yaml kubectl get pods -n default
    ```
    
    ```bash
    KUBECONFIG=dev-user-kubeconfig.yaml kubectl get nodes
    ```
    
4. **Test Service Account Permissions (using `kubectl auth can-i`):**
    
    ```bash
    kubectl create configmap my-test-config --from-literal=key1=value1 -n dev-ns
    ```
    
    ```bash
    kubectl auth can-i get configmaps --as=system:serviceaccount:dev-ns:my-app-sa -n dev-ns
    ```
    
    ```bash
    kubectl auth can-i create events --as=system:serviceaccount:dev-ns:my-app-sa -n dev-ns
    ```
    
    ```bash
    kubectl auth can-i delete pods --as=system:serviceaccount:dev-ns:my-app-sa -n dev-ns
    ```
    
    ```bash
    kubectl auth can-i get nodes --as=system:serviceaccount:dev-ns:my-app-sa
    ```
    
    ```bash
    kubectl delete configmap my-test-config -n dev-ns
    ```
    

---

### Phase 5: Clean Up

**Inside `k8s-master` VM shell:**

1. **Delete all created RBAC resources:**
    
    ```bash
    kubectl delete -f role-pod-reader.yaml
    ```
    
    ```bash
    kubectl delete -f rolebinding-qa-user.yaml
    ```
    
    ```bash
    kubectl delete -f role-deployment-editor.yaml
    ```
    
    ```bash
    kubectl delete -f rolebinding-dev-user.yaml
    ```
    
    ```bash
    kubectl delete -f serviceaccount-my-app.yaml
    ```
    
    ```bash
    kubectl delete -f role-app-permissions.yaml
    ```
    
    ```bash
    kubectl delete -f rolebinding-my-app-sa.yaml
    ```
    
    ```bash
    kubectl delete -f clusterrole-all-namespaces-viewer.yaml
    ```
    
    ```bash
    kubectl delete -f clusterrolebinding-qa-group.yaml
    ```
    
    *RBAC resources deleted.*
    
2. **Delete the `dev-ns` namespace:**
    
    ```bash
    kubectl delete namespace dev-ns
    ```
    
3. **Clean up certificate and kubeconfig files:**
    
    ```bash
    rm -f *.crt *.csr *.key *.srl *.yaml ca.crt ca.key
    ```
    
4. **Reset Kubernetes on the master node:**
    
    ```bash
    sudo kubeadm reset -f
    ```
    
    ```bash
    cd /home/ubuntu
    ```
    
    ```bash
    rm -rf rbac-demo
    ```
    
    ```bash
    exit
    ```
    

**Back on your Local Machine's Terminal:**

1. **Reset Kubernetes on `k8s-worker1`:**
    
    ```bash
    multipass exec k8s-worker1 -- sudo kubeadm reset -f
    ```
    
2. **Reset Kubernetes on `k8s-worker2`:**
    
    ```bash
    multipass exec k8s-worker2 -- sudo kubeadm reset -f
    ```
    
3. **Delete Multipass VMs:**
    
    ```bash
    multipass delete k8s-master --purge
    ```
    
    ```bash
    multipass delete k8s-worker1 --purge
    ```
    
    ```bash
    multipass delete k8s-worker2 --purge
    ```
    
    *All Multipass VMs cleaned up.*
    

---

*And with that, we conclude our comprehensive hands-on session on Kubernetes RBAC. Thank you for your active participation and attention throughout this session.*