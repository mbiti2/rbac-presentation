# ✅ Role-Based Access Control (RBAC) in Kubernetes

## 📘 Overview

**Role-Based Access Control (RBAC)** is a key security mechanism in Kubernetes used to regulate access to cluster resources based on the roles of individual users or service accounts. It determines **who can do what** within a Kubernetes cluster.

## 🧱 Key Concepts

### 1. Subjects (Who?)
Entities that request access to resources:
- **User** – typically a human identity
- **Group** – a collection of users
- **ServiceAccount** – used by pods

### 2. Verbs (What Action?)
Operations a subject can perform:
- `get`, `list`, `watch`
- `create`, `update`, `patch`, `delete`
- `exec`, `bind`, `impersonate`

### 3. Resources (On What?)
Examples:
- Core: `pods`, `services`, `configmaps`
- Namespaced: `pods`, `secrets`
- Cluster-scoped: `nodes`, `namespaces`

### 4. API Groups
- `""` → core group
- `"apps"` → workloads like `deployments`
- `"rbac.authorization.k8s.io"` → RBAC resources

## 🔐 RBAC Resources (YAML Definitions)

### Role (namespaced)
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
```

### ClusterRole (cluster-wide or reusable)
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch"]
```

### RoleBinding (namespace scope)
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: dev
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### ClusterRoleBinding (cluster-wide)
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-admin-binding
subjects:
- kind: User
  name: admin
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
```

## ⚖️ RBAC vs ABAC vs Webhook Authorization

| Feature        | RBAC        | ABAC           | Webhook Authz     |
|----------------|-------------|----------------|--------------------|
| Format         | YAML        | JSON           | HTTP webhook       |
| Dynamic        | Yes         | No             | Yes                |
| Flexibility    | Moderate    | High           | Very High          |
| Use Case       | Recommended | Legacy         | Custom logic       |

## ✅ Built-in ClusterRoles

| ClusterRole     | Description                            |
|------------------|----------------------------------------|
| `cluster-admin`  | Full access to the cluster             |
| `admin`          | Admin of a namespace                  |
| `edit`           | Edit resources in namespace (no RBAC) |
| `view`           | Read-only namespace access             |

## 📌 Best Practices

- ✅ Follow **Principle of Least Privilege**
- ✅ Prefer **RoleBinding** over ClusterRoleBinding
- ✅ Avoid binding `cluster-admin` to users
- ✅ Use **groups** instead of individual users
- ✅ Regularly audit your RBAC policies

## 🛠️ Management Tools

- `kubectl auth can-i` – Check permissions
- Tools: rakkess, kubeaudit, RBAC Manager

## ⚙️ Role Aggregation

Combine roles using labels:

```yaml
aggregationRule:
  clusterRoleSelectors:
    - matchLabels:
        rbac.example.com/aggregate-to-monitoring: "true"
```

## 📚 Example Scenario

User "developer1" needs to list and watch pods in `dev` namespace.

### 1. Role
```yaml
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
```

### 2. RoleBinding
```yaml
kind: RoleBinding
metadata:
  name: bind-dev
  namespace: dev
subjects:
- kind: User
  name: developer1
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

## 🧪 Testing Access

```bash
kubectl auth can-i create deployment --as=developer1 --namespace=dev
kubectl auth can-i list pods --as=developer1 --namespace=dev
```

## 🚨 Common Mistakes

| Mistake                                | Explanation                                        |
|----------------------------------------|----------------------------------------------------|
| ClusterRoleBinding for namespaced roles | Too broad                                          |
| Missing `apiGroup`                     | Invalid policies                                   |
| Overuse of `*`                         | Violates least privilege                           |
| Confusing Role vs ClusterRole          | Role = namespaced; ClusterRole = cluster-wide      |

## 🧠 How RBAC Works

1. Authenticate the user
2. Check all applicable RoleBindings/ClusterRoleBindings
3. If a matching rule is found, **access is granted**; otherwise, denied

## 📌 Summary

| Component         | Description                                |
|-------------------|--------------------------------------------|
| Role              | Namespaced permissions                     |
| ClusterRole       | Cluster-wide or shared permissions         |
| RoleBinding       | Binds Role to subjects in a namespace      |
| ClusterRoleBinding| Binds ClusterRole across all namespaces    |
| Best Practice     | Follow PoLP and audit regularly            |

## 📚 Resources

- [Kubernetes RBAC Docs](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Kubernetes Authorization](https://kubernetes.io/docs/reference/access-authn-authz/authorization/)
- [RBAC Cheat Sheet](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#cheat-sheet)
