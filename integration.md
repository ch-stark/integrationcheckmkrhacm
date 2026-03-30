# Integration Guide: Checkmk & Red Hat Advanced Cluster Management (RHACM)

This guide outlines the technical steps to integrate **Checkmk** with **RHACM** for centralized, multi-cluster monitoring in 2026.

---

## 1. Architecture Overview
In an RHACM environment, you have a **Hub Cluster** (the manager) and multiple **Managed Clusters**. The integration follows a two-tier approach:
1.  **Hub Level:** Monitor the health of the RHACM engine itself.
2.  **Fleet Level:** Automatically discover and monitor managed clusters as they are provisioned.



---

## 2. Phase 1: Monitoring the RHACM Hub
The Hub cluster is an OpenShift environment. Checkmk uses the **Kubernetes Special Agent** to pull metrics.

### A. Create a Service Account
Run these commands on the Hub cluster to provide Checkmk with the necessary access:

```bash
# Create namespace
oc create namespace checkmk-monitoring

# Create ServiceAccount
oc create sa checkmk-agent -n checkmk-monitoring

# Grant cluster-reader permissions
oc create clusterrolebinding checkmk-agent-binding \
  --clusterrole=cluster-reader \
  --serviceaccount=checkmk-monitoring:checkmk-agent


### 3. Phase 2: Monitoring Managed Clusters (The Modern Policy Way)
To ensure every cluster managed by RHACM is automatically monitored, use a **ConfigurationPolicy**. This replaces the deprecated Subscription/Channel model.

#### Updated Automating Agent Deployment
This policy targets all clusters with the label `usage=production`. It ensures the Checkmk namespace exists and uses the **Policy Generator** or a **Manifest** to deploy the agent.

```yaml
apiVersion: policy.open-cluster-management.io/v1
kind: Policy
metadata:
  name: deploy-checkmk-agent
  annotations:
    policy.open-cluster-management.io/categories: CM-Configuration-Management
spec:
  remediationAction: enforce
  disabled: false
  policy-templates:
    - objectDefinition:
        apiVersion: policy.open-cluster-management.io/v1
        kind: ConfigurationPolicy
        metadata:
          name: checkmk-agent-config
        spec:
          remediationAction: enforce # Automatically remediates drift
          severity: low
          object-templates:
            - complianceType: musthave
              objectDefinition:
                apiVersion: v1
                kind: Namespace
                metadata:
                  name: checkmk-monitoring
            - complianceType: musthave
              objectDefinition:
                # Deployment of the Checkmk Node Collector
                apiVersion: apps/v1
                kind: DaemonSet
                metadata:
                  name: checkmk-node-collector
                  namespace: checkmk-monitoring
                spec:
                  # ... standard Checkmk collector spec here ...
Alternative: The GitOps Way (Recommended for 2026)
If you are using OpenShift GitOps (Argo CD) integrated with RHACM, the "Subscription" model is replaced by an ApplicationSet.

This is now the preferred method for deploying "Platform Services" across a fleet:

YAML

apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: checkmk-agent-deploy
  namespace: openshift-gitops
spec:
  generators:
    - clusterDecisionResource:
        configMapRef: acm-placement
        labelSelector:
          matchLabels:
            cluster.open-cluster-management.io/placement: production-clusters
        requeueAfterSeconds: 180
  template:
    metadata:
      name: '{{name}}-checkmk-agent'
    spec:
      project: default
      source:
        repoURL: '[https://github.com/your-org/monitoring-config.git](https://github.com/your-org/monitoring-config.git)'
        targetRevision: HEAD
        path: charts/checkmk-agent
      destination:
        server: '{{server}}'
        namespace: checkmk-monitoring
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
