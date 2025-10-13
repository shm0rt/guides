# Kubernetes & Helm Comprehensive Cheatsheet

*A complete command reference for Kubernetes and Helm operations:*

---

## Table of Contents

1. [Quick Reference](#quick-reference)
2. [Kubectl Cheatsheet](#kubectl-cheatsheet)
3. [Helm Cheatsheet](#helm-cheatsheet)

---

## Quick Command Reference

### Top 20 Most Used Kubectl Commands

```bash
kubectl get pods                                    # List pods
kubectl get all                                     # List all resources
kubectl describe pod <pod>                          # Describe pod
kubectl logs -f <pod>                               # Follow logs
kubectl exec -it <pod> -- /bin/sh                   # Shell into pod
kubectl apply -f <file>                             # Apply manifest
kubectl delete pod <pod>                            # Delete pod
kubectl get pods -A                                 # Pods in all namespaces
kubectl port-forward <pod> 8080:80                  # Forward port
kubectl get events --sort-by=.metadata.creationTimestamp  # Recent events
kubectl top pods                                    # Pod resource usage
kubectl scale deployment <name> --replicas=3        # Scale deployment
kubectl rollout status deployment/<name>            # Rollout status
kubectl get services                                # List services
kubectl get nodes                                   # List nodes
kubectl config get-contexts                         # List contexts
kubectl config use-context <context>                # Switch context
kubectl create namespace <name>                     # Create namespace
kubectl get pod <pod> -o yaml                       # Get pod YAML
kubectl edit deployment <name>                      # Edit deployment
```

### Top 20 Most Used Helm Commands

```bash
helm install <name> <chart>                         # Install chart
helm upgrade <name> <chart>                         # Upgrade release
helm upgrade --install <name> <chart>               # Upgrade or install
helm list                                           # List releases
helm status <name>                                  # Release status
helm uninstall <name>                               # Uninstall release
helm rollback <name>                                # Rollback release
helm repo add <name> <url>                          # Add repository
helm repo update                                    # Update repositories
helm search repo <keyword>                          # Search repos
helm show values <chart>                            # Show values
helm get values <name>                              # Get release values
helm history <name>                                 # Release history
helm template <name> <chart>                        # Render templates
helm lint <path>                                    # Lint chart
helm create <name>                                  # Create chart
helm package <path>                                 # Package chart
helm install <name> <chart> -f values.yaml          # Install with values
helm upgrade <name> <chart> --set key=value         # Upgrade with set
helm install <name> <chart> --dry-run --debug       # Dry run install
```

---

## Additional Resources

- [Official Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubectl Reference](https://kubernetes.io/docs/reference/kubectl/)
- [Official Helm Documentation](https://helm.sh/docs/)
- [Artifact Hub](https://artifacthub.io/)
- [Kubernetes GitHub](https://github.com/kubernetes/kubernetes)
- [Helm GitHub](https://github.com/helm/helm)

## Quick Reference

### Essential Setup

#### Kubectl Autocompletion

```bash
# Bash
source <(kubectl completion bash)
echo "source <(kubectl completion bash)" >> ~/.bashrc
alias k=kubectl
complete -o default -F __start_kubectl k

# Zsh
source <(kubectl completion zsh)
echo '[[ $commands[kubectl] ]] && source <(kubectl completion zsh)' >> ~/.zshrc

# Fish
kubectl completion fish | source
```

#### Helm Autocompletion

```bash
# Bash
source <(helm completion bash)
echo 'source <(helm completion bash)' >> ~/.bashrc

# Zsh
source <(helm completion zsh)
echo 'source <(helm completion zsh)' >> ~/.zshrc

# Fish
helm completion fish | source
```

### Common Aliases

```bash
# Kubectl aliases
alias k=kubectl
alias kgp='kubectl get pods'
alias kgs='kubectl get services'
alias kgd='kubectl get deployments'
alias kgn='kubectl get nodes'
alias kaf='kubectl apply -f'
alias kdp='kubectl describe pod'
alias klf='kubectl logs -f'

# Helm aliases
alias h=helm
alias hl='helm list'
alias hi='helm install'
alias hu='helm upgrade'
alias hr='helm rollback'
alias hs='helm status'
```

### Resource Type Shortcuts

| Full Name | Short | Full Name | Short |
|-----------|-------|-----------|-------|
| pods | po | services | svc |
| deployments | deploy | replicasets | rs |
| namespaces | ns | nodes | no |
| persistentvolumes | pv | persistentvolumeclaims | pvc |
| configmaps | cm | secrets | secret |
| serviceaccounts | sa | daemonsets | ds |
| statefulsets | sts | ingresses | ing |
| networkpolicies | netpol | storageclasses | sc |

### Essential Flags

| Flag | Description | Example |
|------|-------------|---------|
| `-n, --namespace` | Specify namespace | `kubectl get pods -n production` |
| `-A, --all-namespaces` | All namespaces | `kubectl get pods -A` |
| `-o, --output` | Output format (json/yaml/wide/name) | `kubectl get pods -o yaml`|
| `-w, --watch` | Watch for changes | `kubectl get pods -w` |
| `-l, --selector` | Label selector | `kubectl get pods -l app=nginx` |
| `--dry-run=client` | Client-side dry run | `kubectl apply -f pod.yaml --dry-run=client`|
| `--dry-run=server` | Server-side dry run | `kubectl apply -f pod.yaml --dry-run=server`|
| `-f, --filename` | File or directory | `kubectl apply -f manifests/` |
| `--force` | Force operation | `kubectl delete pod nginx --force` |

### Context & Configuration

| Command | Description |
|---------|-------------|
| `kubectl config view` | Show merged config |
| `kubectl config current-context` | Show current context |
| `kubectl config get-contexts` | List all contexts |
| `kubectl config use-context <name>` | Switch context |
| `kubectl config set-context --current --namespace=<ns>` | Set default namespace|
| `kubectl cluster-info` | Display cluster info |

---

## Kubectl Cheatsheet

### Core Resource Management

#### Creating Resources

| Command | Description | [Example](#creating-resources-examples) |
|---------|-------------|---------|
| `kubectl apply -f <file>` | Apply configuration from file | [→](#apply-from-file) |
| `kubectl apply -f <directory>` | Apply all manifests in directory | [→](#apply-from-directory) |
| `kubectl apply -f <url>` | Apply from URL | [→](#apply-from-url) |
| `kubectl create deployment <name> --image=<image>` | Create deployment | [→](#create-deployment) |
| `kubectl run <name> --image=<image>` | Create pod | [→](#create-pod) |
| `kubectl expose deployment <name> --port=<port>` | Expose deployment as service | [→](#expose-deployment) |
| `kubectl create namespace <name>` | Create namespace | [→](#create-namespace) |
| `kubectl create configmap <name> --from-literal=<key>=<value>` | Create configmap | [→](#create-configmap) |
| `kubectl create secret generic <name> --from-literal=<key>=<value>` | Create secret | [→](#create-secret) |

#### Viewing Resources

| Command | Description | [Example](#viewing-resources-examples) |
|---------|-------------|---------|
| `kubectl get all` | List all resources | [→](#get-all-resources) |
| `kubectl get pods` | List pods | [→](#get-pods) |
| `kubectl get pods -o wide` | List pods with more details | [→](#get-pods-wide) |
| `kubectl get pods -A` | List pods in all namespaces | [→](#get-pods-all-namespaces) |
| `kubectl get pods -l <label>` | List pods by label | [→](#get-pods-by-label) |
| `kubectl get pods --field-selector=<field>` | Filter by field | [→](#get-pods-field-selector) |
| `kubectl get pods --sort-by=<field>` | Sort output | [→](#get-pods-sorted) |
| `kubectl describe <resource> <name>` | Show detailed info | [→](#describe-resource) |
| `kubectl get <resource> <name> -o yaml` | Get resource as YAML | [→](#get-resource-yaml) |
| `kubectl get <resource> <name> -o json` | Get resource as JSON | [→](#get-resource-json) |

#### Updating Resources

| Command | Description | [Example](#updating-resources-examples) |
|---------|-------------|---------|
| `kubectl set image deployment/<name> <container>=<image>` | Update image | [→](#update-image) |
| `kubectl edit <resource> <name>` | Edit resource interactively | [→](#edit-resource) |
| `kubectl patch <resource> <name> -p '<json>'` | Patch resource | [→](#patch-resource) |
| `kubectl replace -f <file>` | Replace resource | [→](#replace-resource) |
| `kubectl label <resource> <name> <key>=<value>` | Add/update label | [→](#label-resource) |
| `kubectl annotate <resource> <name> <key>=<value>` | Add/update annotation | [→](#annotate-resource) |
| `kubectl scale deployment <name> --replicas=<n>` | Scale deployment | [→](#scale-deployment) |

#### Deleting Resources

| Command | Description | [Example](#deleting-resources-examples) |
|---------|-------------|---------|
| `kubectl delete <resource> <name>` | Delete resource | [→](#delete-resource) |
| `kubectl delete -f <file>` | Delete from file | [→](#delete-from-file) |
| `kubectl delete pods -l <label>` | Delete by label | [→](#delete-by-label) |
| `kubectl delete pods --all` | Delete all pods | [→](#delete-all-pods) |
| `kubectl delete pods --field-selector=<field>` | Delete by field | [→](#delete-by-field) |

### Pod Operations

#### Pod Lifecycle

| Command | Description | [Example](#pod-lifecycle-examples) |
|---------|-------------|---------|
| `kubectl logs <pod>` | View pod logs | [→](#view-logs) |
| `kubectl logs -f <pod>` | Follow logs | [→](#follow-logs) |
| `kubectl logs <pod> -c <container>` | Logs from specific container | [→](#logs-container) |
| `kubectl logs <pod> --previous` | Logs from previous instance | [→](#logs-previous) |
| `kubectl logs -l <label>` | Logs by label selector | [→](#logs-label) |
| `kubectl exec <pod> -- <command>` | Execute command | [→](#exec-command) |
| `kubectl exec -it <pod> -- /bin/sh` | Interactive shell | [→](#exec-shell) |
| `kubectl exec -it <pod> -c <container> -- /bin/sh` | Shell in specific container | [→](#exec-shell-container) |
| `kubectl port-forward <pod> <local>:<remote>` | Forward port | [→](#port-forward) |
| `kubectl cp <pod>:<path> <local-path>` | Copy from pod | [→](#copy-from-pod) |
| `kubectl cp <local-path> <pod>:<path>` | Copy to pod | [→](#copy-to-pod) |
| `kubectl attach <pod> -i` | Attach to pod | [→](#attach-pod) |
| `kubectl top pod <pod>` | Show resource usage | [→](#top-pod) |

#### Pod Debugging

| Command | Description | [Example](#pod-debugging-examples) |
|---------|-------------|---------|
| `kubectl describe pod <pod>` | Detailed pod info | [→](#describe-pod) |
| `kubectl get events --field-selector involvedObject.name=<pod>` | Pod events | [→](#pod-events) |
| `kubectl debug <pod> -it --image=<image>` | Debug with ephemeral container | [→](#debug-ephemeral) |
| `kubectl debug node/<node> -it --image=<image>` | Debug node | [→](#debug-node) |
| `kubectl get pod <pod> -o jsonpath='{.status.phase}'` | Get pod phase | [→](#pod-phase) |
| `kubectl get pods --field-selector=status.phase=Running` | Filter by phase | [→](#pods-by-phase) |

### Deployment Management

| Command | Description | [Example](#deployment-examples) |
|---------|-------------|---------|
| `kubectl rollout status deployment/<name>` | Check rollout status | [→](#rollout-status) |
| `kubectl rollout history deployment/<name>` | View rollout history | [→](#rollout-history) |
| `kubectl rollout undo deployment/<name>` | Rollback to previous | [→](#rollout-undo) |
| `kubectl rollout undo deployment/<name> --to-revision=<n>` | Rollback to specific revision | [→](#rollout-undo-revision) |
| `kubectl rollout pause deployment/<name>` | Pause rollout | [→](#rollout-pause) |
| `kubectl rollout resume deployment/<name>` | Resume rollout | [→](#rollout-resume) |
| `kubectl rollout restart deployment/<name>` | Restart deployment | [→](#rollout-restart) |
| `kubectl autoscale deployment <name> --min=<n> --max=<n>` | Autoscale deployment | [→](#autoscale-deployment) |

### Service & Networking

| Command | Description | [Example](#service-examples) |
|---------|-------------|---------|
| `kubectl expose deployment <name> --port=<port>` | Create ClusterIP service | [→](#expose-clusterip) |
| `kubectl expose deployment <name> --type=NodePort --port=<port>` | Create NodePort service | [→](#expose-nodeport) |
| `kubectl expose deployment <name> --type=LoadBalancer --port=<port>` | Create LoadBalancer service | [→](#expose-loadbalancer) |
| `kubectl get endpoints` | List endpoints | [→](#get-endpoints) |
| `kubectl get ingress` | List ingress resources | [→](#get-ingress) |
| `kubectl port-forward svc/<service> <local>:<remote>` | Forward to service | [→](#port-forward-service) |

### Namespace Management

| Command | Description | [Example](#namespace-examples) |
|---------|-------------|---------|
| `kubectl get namespaces` | List namespaces | [→](#get-namespaces) |
| `kubectl create namespace <name>` | Create namespace | [→](#create-namespace-cmd) |
| `kubectl delete namespace <name>` | Delete namespace | [→](#delete-namespace) |
| `kubectl config set-context --current --namespace=<name>` | Set default namespace | [→](#set-default-namespace) |

### Node Management

| Command | Description | [Example](#node-examples) |
|---------|-------------|---------|
| `kubectl get nodes` | List nodes | [→](#get-nodes) |
| `kubectl get nodes -o wide` | List nodes with details | [→](#get-nodes-wide) |
| `kubectl describe node <node>` | Node details | [→](#describe-node) |
| `kubectl top nodes` | Node resource usage | [→](#top-nodes) |
| `kubectl cordon <node>` | Mark node unschedulable | [→](#cordon-node) |
| `kubectl uncordon <node>` | Mark node schedulable | [→](#uncordon-node) |
| `kubectl drain <node> --ignore-daemonsets` | Drain node | [→](#drain-node) |
| `kubectl label node <node> <key>=<value>` | Label node | [→](#label-node) |
| `kubectl taint nodes <node> <key>=<value>:<effect>` | Taint node | [→](#taint-node) |

### ConfigMaps & Secrets

| Command | Description | [Example](#configmap-examples) |
|---------|-------------|---------|
| `kubectl create configmap <name> --from-literal=<k>=<v>` | Create from literal | [→](#cm-from-literal) |
| `kubectl create configmap <name> --from-file=<file>` | Create from file | [→](#cm-from-file) |
| `kubectl create configmap <name> --from-env-file=<file>` | Create from env file | [→](#cm-from-env-file) |
| `kubectl get configmap <name> -o yaml` | Get configmap | [→](#get-cm) |
| `kubectl create secret generic <name> --from-literal=<k>=<v>` | Create secret from literal | [→](#secret-from-literal) |
| `kubectl create secret generic <name> --from-file=<file>` | Create secret from file | [→](#secret-from-file) |
| `kubectl create secret docker-registry <name> --docker-server=<server> --docker-username=<user> --docker-password=<pass>` | Create docker secret | [→](#secret-docker) |
| `kubectl get secret <name> -o jsonpath='{.data.<key>}' \| base64 -d` | Decode secret | [→](#decode-secret) |

### Storage

| Command | Description | [Example](#storage-examples) |
|---------|-------------|---------|
| `kubectl get pv` | List persistent volumes | [→](#get-pv) |
| `kubectl get pvc` | List persistent volume claims | [→](#get-pvc) |
| `kubectl get storageclass` | List storage classes | [→](#get-storageclass) |
| `kubectl describe pv <name>` | PV details | [→](#describe-pv) |
| `kubectl describe pvc <name>` | PVC details | [→](#describe-pvc) |

### RBAC & Security

| Command | Description | [Example](#rbac-examples) |
|---------|-------------|---------|
| `kubectl get serviceaccounts` | List service accounts | [→](#get-sa) |
| `kubectl create serviceaccount <name>` | Create service account | [→](#create-sa) |
| `kubectl create token <sa>` | Create token for SA | [→](#create-token) |
| `kubectl create role <name> --verb=<verbs> --resource=<resources>` | Create role | [→](#create-role) |
| `kubectl create rolebinding <name> --role=<role> --serviceaccount=<ns>:<sa>` | Create role binding | [→](#create-rolebinding) |
| `kubectl create clusterrole <name> --verb=<verbs> --resource=<resources>` | Create cluster role | [→](#create-clusterrole) |
| `kubectl create clusterrolebinding <name> --clusterrole=<role> --serviceaccount=<ns>:<sa>` | Create cluster role binding | [→](#create-clusterrolebinding) |
| `kubectl auth can-i <verb> <resource>` | Check permissions | [→](#auth-can-i) |
| `kubectl auth can-i --list` | List permissions | [→](#auth-can-i-list) |

### Monitoring & Events

| Command | Description | [Example](#monitoring-examples) |
|---------|-------------|---------|
| `kubectl get events` | List events | [→](#get-events) |
| `kubectl get events --sort-by=.metadata.creationTimestamp` | Events sorted | [→](#events-sorted) |
| `kubectl get events --field-selector type=Warning` | Warning events only | [→](#events-warnings) |
| `kubectl top nodes` | Node metrics | [→](#top-nodes-cmd) |
| `kubectl top pods` | Pod metrics | [→](#top-pods-cmd) |
| `kubectl top pod <pod> --containers` | Container metrics | [→](#top-containers) |

### Advanced Operations

#### Jobs & CronJobs

| Command | Description | [Example](#job-examples) |
|---------|-------------|---------|
| `kubectl create job <name> --image=<image> -- <command>` | Create job | [→](#create-job) |
| `kubectl create cronjob <name> --image=<image> --schedule="<cron>" -- <command>` | Create cronjob | [→](#create-cronjob) |
| `kubectl get jobs` | List jobs | [→](#get-jobs) |
| `kubectl get cronjobs` | List cronjobs | [→](#get-cronjobs) |
| `kubectl create job --from=cronjob/<cronjob> <job>` | Create job from cronjob | [→](#job-from-cronjob) |

#### DaemonSets & StatefulSets

| Command | Description | [Example](#advanced-workload-examples) |
|---------|-------------|---------|
| `kubectl get daemonsets` | List daemonsets | [→](#get-daemonsets) |
| `kubectl get statefulsets` | List statefulsets | [→](#get-statefulsets) |
| `kubectl scale statefulset <name> --replicas=<n>` | Scale statefulset | [→](#scale-statefulset) |
| `kubectl rollout status statefulset/<name>` | StatefulSet rollout status | [→](#statefulset-rollout) |

### JSONPath & Output Formatting

| Command | Description | [Example](#jsonpath-examples) |
|---------|-------------|---------|
| `kubectl get pods -o jsonpath='{.items[*].metadata.name}'` | Get pod names | [→](#jsonpath-names) |
| `kubectl get pods -o jsonpath='{.items[*].status.podIP}'` | Get pod IPs | [→](#jsonpath-ips) |
| `kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'` | Custom format | [→](#jsonpath-range) |
| `kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase` | Custom columns | [→](#custom-columns) |
| `kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="ExternalIP")].address}'` | Filter JSONPath | [→](#jsonpath-filter) |

---

## Helm Cheatsheet

### Repository Management

| Command | Description | [Example](#helm-repo-examples) |
|---------|-------------|---------|
| `helm repo add <name> <url>` | Add repository | [→](#helm-add-repo) |
| `helm repo list` | List repositories | [→](#helm-list-repos) |
| `helm repo update` | Update repositories | [→](#helm-update-repos) |
| `helm repo remove <name>` | Remove repository | [→](#helm-remove-repo) |
| `helm search repo <keyword>` | Search repositories | [→](#helm-search-repo) |
| `helm search hub <keyword>` | Search Artifact Hub | [→](#helm-search-hub) |

### Chart Management

| Command | Description | [Example](#helm-chart-examples) |
|---------|-------------|---------|
| `helm show values <chart>` | Show chart values | [→](#helm-show-values) |
| `helm show chart <chart>` | Show chart metadata | [→](#helm-show-chart) |
| `helm show all <chart>` | Show all chart info | [→](#helm-show-all) |
| `helm pull <chart>` | Download chart | [→](#helm-pull) |
| `helm pull <chart> --untar` | Download and extract | [→](#helm-pull-untar) |
| `helm create <name>` | Create new chart | [→](#helm-create) |
| `helm package <path>` | Package chart | [→](#helm-package) |
| `helm lint <path>` | Validate chart | [→](#helm-lint) |
| `helm template <name> <chart>` | Render templates | [→](#helm-template) |

### Release Management

#### Installing

| Command | Description | [Example](#helm-install-examples) |
|---------|-------------|---------|
| `helm install <name> <chart>` | Install release | [→](#helm-install-basic) |
| `helm install <name> <chart> -f <values.yaml>` | Install with values file | [→](#helm-install-values) |
| `helm install <name> <chart> --set <key>=<value>` | Install with set values | [→](#helm-install-set) |
| `helm install <name> <chart> -n <namespace> --create-namespace` | Install in namespace | [→](#helm-install-namespace) |
| `helm install <name> <chart> --dry-run --debug` | Dry run install | [→](#helm-install-dry-run) |
| `helm install <name> <chart> --wait` | Wait for resources | [→](#helm-install-wait) |
| `helm install <name> <chart> --atomic` | Atomic install | [→](#helm-install-atomic) |
| `helm install <name> <chart> --version <version>` | Install specific version | [→](#helm-install-version) |

#### Upgrading

| Command | Description | [Example](#helm-upgrade-examples) |
|---------|-------------|---------|
| `helm upgrade <name> <chart>` | Upgrade release | [→](#helm-upgrade-basic) |
| `helm upgrade <name> <chart> -f <values.yaml>` | Upgrade with values | [→](#helm-upgrade-values) |
| `helm upgrade <name> <chart> --set <key>=<value>` | Upgrade with set | [→](#helm-upgrade-set) |
| `helm upgrade --install <name> <chart>` | Upgrade or install | [→](#helm-upgrade-install) |
| `helm upgrade <name> <chart> --atomic` | Atomic upgrade | [→](#helm-upgrade-atomic) |
| `helm upgrade <name> <chart> --force` | Force upgrade | [→](#helm-upgrade-force) |
| `helm upgrade <name> <chart> --reuse-values` | Reuse existing values | [→](#helm-upgrade-reuse) |
| `helm upgrade <name> <chart> --reset-values` | Reset to defaults | [→](#helm-upgrade-reset) |

#### Viewing & Managing

| Command | Description | [Example](#helm-list-examples) |
|---------|-------------|---------|
| `helm list` | List releases | [→](#helm-list-basic) |
| `helm list -A` | List releases in all namespaces | [→](#helm-list-all) |
| `helm list -n <namespace>` | List in namespace | [→](#helm-list-namespace) |
| `helm status <name>` | Show release status | [→](#helm-status) |
| `helm history <name>` | Show release history | [→](#helm-history) |
| `helm get values <name>` | Get release values | [→](#helm-get-values) |
| `helm get values <name> --all` | Get all values | [→](#helm-get-values-all) |
| `helm get manifest <name>` | Get release manifest | [→](#helm-get-manifest) |
| `helm get all <name>` | Get all release info | [→](#helm-get-all) |
| `helm get notes <name>` | Get release notes | [→](#helm-get-notes) |

#### Rolling Back

| Command | Description | [Example](#helm-rollback-examples) |
|---------|-------------|---------|
| `helm rollback <name>` | Rollback to previous | [→](#helm-rollback-basic) |
| `helm rollback <name> <revision>` | Rollback to revision | [→](#helm-rollback-revision) |
| `helm rollback <name> <revision> --wait` | Rollback with wait | [→](#helm-rollback-wait) |
| `helm rollback <name> <revision> --force` | Force rollback | [→](#helm-rollback-force) |

#### Uninstalling

| Command | Description | [Example](#helm-uninstall-examples) |
|---------|-------------|---------|
| `helm uninstall <name>` | Uninstall release | [→](#helm-uninstall-basic) |
| `helm uninstall <name> -n <namespace>` | Uninstall in namespace | [→](#helm-uninstall-namespace) |
| `helm uninstall <name> --keep-history` | Keep history | [→](#helm-uninstall-keep) |
| `helm uninstall <name> --wait` | Wait for deletion | [→](#helm-uninstall-wait) |

### Testing & Debugging

| Command | Description | [Example](#helm-test-examples) |
|---------|-------------|---------|
| `helm test <name>` | Run release tests | [→](#helm-test-basic) |
| `helm test <name> --logs` | Test with logs | [→](#helm-test-logs) |
| `helm template <name> <chart>` | Render templates locally | [→](#helm-template-basic) |
| `helm template <name> <chart> --debug` | Render with debug | [→](#helm-template-debug) |
| `helm template <name> <chart> --show-only <template>` | Show specific template | [→](#helm-template-show-only) |
| `helm lint <path>` | Lint chart | [→](#helm-lint-basic) |
| `helm lint <path> --strict` | Strict linting | [→](#helm-lint-strict) |

### Dependencies

| Command | Description | [Example](#helm-dependency-examples) |
|---------|-------------|---------|
| `helm dependency update <path>` | Update dependencies | [→](#helm-dep-update) |
| `helm dependency build <path>` | Build dependencies | [→](#helm-dep-build) |
| `helm dependency list <path>` | List dependencies | [→](#helm-dep-list) |

### Plugin Management

| Command | Description | [Example](#helm-plugin-examples) |
|---------|-------------|---------|
| `helm plugin install <url>` | Install plugin | [→](#helm-plugin-install) |
| `helm plugin list` | List plugins | [→](#helm-plugin-list) |
| `helm plugin update <name>` | Update plugin | [→](#helm-plugin-update) |
| `helm plugin uninstall <name>` | Uninstall plugin | [→](#helm-plugin-uninstall) |

---

## Examples

### Creating Resources Examples

#### Apply from File

```bash
# Apply single file
kubectl apply -f deployment.yaml

# Apply and save configuration
kubectl apply -f deployment.yaml --save-config
```

#### Apply from Directory

```bash
# Apply all manifests in directory
kubectl apply -f ./manifests/

# Apply recursively
kubectl apply -f ./manifests/ -R
```

#### Apply from URL

```bash
# Apply from URL
kubectl apply -f https://raw.githubusercontent.com/example/app/main/deployment.yaml

# Apply multiple URLs
kubectl apply -f https://example.com/deploy1.yaml -f https://example.com/deploy2.yaml
```

#### Create Deployment

```bash
# Basic deployment
kubectl create deployment nginx --image=nginx

# With replicas
kubectl create deployment nginx --image=nginx --replicas=3

# With port
kubectl create deployment nginx --image=nginx --port=80

# Generate YAML without creating
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > deployment.yaml
```

#### Create Pod

```bash
# Simple pod
kubectl run nginx --image=nginx

# With labels
kubectl run nginx --image=nginx --labels="app=nginx,env=prod"

# With environment variables
kubectl run nginx --image=nginx --env="KEY=value"

# With resource limits
kubectl run nginx --image=nginx --limits='cpu=200m,memory=512Mi'

# Interactive pod (temporary)
kubectl run -it --rm debug --image=busybox --restart=Never -- sh
```

#### Expose Deployment

```bash
# Expose as ClusterIP (default)
kubectl expose deployment nginx --port=80 --target-port=8080

# Expose as NodePort
kubectl expose deployment nginx --type=NodePort --port=80

# Expose as LoadBalancer
kubectl expose deployment nginx --type=LoadBalancer --port=80

# With name
kubectl expose deployment nginx --name=nginx-service --port=80
```

#### Create Namespace

```bash
# Create namespace
kubectl create namespace development

# Generate YAML
kubectl create namespace development --dry-run=client -o yaml > namespace.yaml
```

#### Create ConfigMap

```bash
# From literal values
kubectl create configmap app-config --from-literal=key1=value1 --from-literal=key2=value2

# From file
kubectl create configmap app-config --from-file=config.properties

# From directory
kubectl create configmap app-config --from-file=configs/

# From env file
kubectl create configmap app-config --from-env-file=config.env
```

#### Create Secret

```bash
# Generic secret from literal
kubectl create secret generic db-secret --from-literal=username=admin --from-literal=password=secret123

# From file
kubectl create secret generic ssh-key --from-file=id_rsa=~/.ssh/id_rsa

# TLS secret
kubectl create secret tls tls-secret --cert=path/to/cert.crt --key=path/to/key.key

# Docker registry secret
kubectl create secret docker-registry regcred \
  --docker-server=myregistry.io \
  --docker-username=user \
  --docker-password=pass \
  --docker-email=email@example.com
```

### Viewing Resources Examples

#### Get All Resources

```bash
# Get all in current namespace
kubectl get all

# Get all in all namespaces
kubectl get all -A

# Get all in specific namespace
kubectl get all -n production
```

#### Get Pods

```bash
# List pods
kubectl get pods

# With labels
kubectl get pods --show-labels

# Watch pods
kubectl get pods --watch
kubectl get pods -w
```

#### Get Pods Wide

```bash
# More details including node and IP
kubectl get pods -o wide
```

#### Get Pods All Namespaces

```bash
# All namespaces
kubectl get pods -A
kubectl get pods --all-namespaces

# With namespace column
kubectl get pods -A -o wide
```

#### Get Pods by Label

```bash
# Single label
kubectl get pods -l app=nginx

# Multiple labels
kubectl get pods -l app=nginx,env=production

# Label exists
kubectl get pods -l environment

# Set-based
kubectl get pods -l 'environment in (production,staging)'
kubectl get pods -l 'tier notin (frontend,backend)'
```

#### Get Pods Field Selector

```bash
# Running pods
kubectl get pods --field-selector=status.phase=Running

# Pods on specific node
kubectl get pods --field-selector=spec.nodeName=node1

# Multiple fields
kubectl get pods --field-selector=status.phase=Running,spec.restartPolicy=Always
```

#### Get Pods Sorted

```bash
# Sort by name
kubectl get pods --sort-by=.metadata.name

# Sort by creation time
kubectl get pods --sort-by=.metadata.creationTimestamp

# Sort by restart count
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'
```

#### Describe Resource

```bash
# Describe pod
kubectl describe pod nginx

# Describe node
kubectl describe node worker-1

# Describe service
kubectl describe service nginx

# Describe deployment
kubectl describe deployment nginx
```

#### Get Resource YAML

```bash
# Get pod as YAML
kubectl get pod nginx -o yaml

# Get deployment as YAML
kubectl get deployment nginx -o yaml

# Save to file
kubectl get pod nginx -o yaml > pod.yaml
```

#### Get Resource JSON

```bash
# Get pod as JSON
kubectl get pod nginx -o json

# Pretty print with jq
kubectl get pod nginx -o json | jq
```

### Updating Resources Examples

#### Update Image

```bash
# Update deployment image
kubectl set image deployment/nginx nginx=nginx:1.19

# Update multiple containers
kubectl set image deployment/app container1=image1:v2 container2=image2:v2

# Record the change
kubectl set image deployment/nginx nginx=nginx:1.19 --record
```

#### Edit Resource

```bash
# Edit deployment
kubectl edit deployment nginx

# Edit with specific editor
KUBE_EDITOR="nano" kubectl edit deployment nginx

# Edit service
kubectl edit service nginx
```

#### Patch Resource

```bash
# Patch deployment
kubectl patch deployment nginx -p '{"spec":{"replicas":5}}'

# JSON patch
kubectl patch pod nginx --type='json' -p='[{"op":"replace","path":"/spec/containers/0/image","value":"nginx:1.19"}]'

# Strategic merge patch
kubectl patch deployment nginx --type='strategic' -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","image":"nginx:1.19"}]}}}}'
```

#### Replace Resource

```bash
# Replace from file
kubectl replace -f deployment.yaml

# Force replace (delete and recreate)
kubectl replace --force -f deployment.yaml
```

#### Label Resource

```bash
# Add label to pod
kubectl label pod nginx env=production

# Update existing label
kubectl label pod nginx env=staging --overwrite

# Remove label
kubectl label pod nginx env-

# Label multiple pods
kubectl label pods -l app=nginx tier=frontend
```

#### Annotate Resource

```bash
# Add annotation
kubectl annotate pod nginx description="Web server"

# Update annotation
kubectl annotate pod nginx description="Updated description" --overwrite

# Remove annotation
kubectl annotate pod nginx description-
```

#### Scale Deployment

```bash
# Scale to 5 replicas
kubectl scale deployment nginx --replicas=5

# Conditional scaling
kubectl scale deployment nginx --current-replicas=3 --replicas=5

# Scale multiple
kubectl scale deployment nginx backend --replicas=3
```

### Deleting Resources Examples

#### Delete Resource

```bash
# Delete pod
kubectl delete pod nginx

# Delete deployment
kubectl delete deployment nginx

# Force delete
kubectl delete pod nginx --force --grace-period=0

# Delete immediately
kubectl delete pod nginx --now
```

#### Delete from File

```bash
# Delete resources defined in file
kubectl delete -f deployment.yaml

# Delete from multiple files
kubectl delete -f deployment.yaml -f service.yaml

# Delete from directory
kubectl delete -f ./manifests/
```

#### Delete by Label

```bash
# Delete pods with label
kubectl delete pods -l app=nginx

# Delete multiple resource types
kubectl delete pods,services -l app=nginx
```

#### Delete All Pods

```bash
# Delete all pods in namespace
kubectl delete pods --all

# Delete all pods in specific namespace
kubectl delete pods --all -n development
```

#### Delete by Field

```bash
# Delete completed pods
kubectl delete pods --field-selector=status.phase==Succeeded

# Delete failed pods
kubectl delete pods --field-selector=status.phase==Failed
```

### Pod Lifecycle Examples

#### View Logs

```bash
# View logs
kubectl logs nginx

# Last N lines
kubectl logs nginx --tail=50

# Logs since duration
kubectl logs nginx --since=1h
kubectl logs nginx --since=10m

# With timestamps
kubectl logs nginx --timestamps
```

#### Follow Logs

```bash
# Follow logs (stream)
kubectl logs -f nginx

# Follow with tail
kubectl logs -f nginx --tail=20
```

#### Logs Container

```bash
# Logs from specific container in multi-container pod
kubectl logs nginx -c sidecar

# Follow specific container
kubectl logs -f nginx -c sidecar
```

#### Logs Previous

```bash
# Logs from previous container instance (if crashed)
kubectl logs nginx --previous

# Previous container in multi-container pod
kubectl logs nginx -c sidecar --previous
```

#### Logs Label

```bash
# Logs from pods with label
kubectl logs -l app=nginx

# Follow logs from labeled pods
kubectl logs -f -l app=nginx

# Logs from all containers in labeled pods
kubectl logs -l app=nginx --all-containers
```

#### Exec Command

```bash
# Execute command
kubectl exec nginx -- ls /usr/share/nginx/html

# Execute with multiple args
kubectl exec nginx -- /bin/sh -c "ls -la && pwd"

# Execute with environment variables
kubectl exec nginx -- env
```

#### Exec Shell

```bash
# Interactive shell
kubectl exec -it nginx -- /bin/sh
kubectl exec -it nginx -- /bin/bash

# Execute as specific user
kubectl exec -it nginx -- su - appuser
```

#### Exec Shell Container

```bash
# Shell in specific container
kubectl exec -it nginx -c sidecar -- /bin/sh
```

#### Port Forward

```bash
# Forward local port 8080 to pod port 80
kubectl port-forward nginx 8080:80

# Forward with specific address
kubectl port-forward --address 0.0.0.0 nginx 8080:80

# Forward multiple ports
kubectl port-forward nginx 8080:80 8443:443
```

#### Copy from Pod

```bash
# Copy file from pod
kubectl cp nginx:/tmp/file.txt ./file.txt

# Copy directory
kubectl cp nginx:/tmp/data ./data

# Copy from specific container
kubectl cp nginx:/tmp/file.txt ./file.txt -c sidecar
```

#### Copy to Pod

```bash
# Copy file to pod
kubectl cp ./file.txt nginx:/tmp/file.txt

# Copy directory
kubectl cp ./data nginx:/tmp/data
```

#### Attach Pod

```bash
# Attach to pod
kubectl attach nginx -i

# Attach with TTY
kubectl attach nginx -it

# Attach to specific container
kubectl attach nginx -c sidecar -it
```

#### Top Pod

```bash
# Show pod resource usage
kubectl top pod nginx

# Show all pods
kubectl top pods

# Show with containers
kubectl top pod nginx --containers

# Sort by CPU
kubectl top pods --sort-by=cpu

# Sort by memory
kubectl top pods --sort-by=memory
```

### Pod Debugging Examples

#### Describe Pod

```bash
# Detailed pod information
kubectl describe pod nginx

# Check specific sections
kubectl describe pod nginx | grep -A 10 Events
kubectl describe pod nginx | grep -A 5 Conditions
```

#### Pod Events

```bash
# Get events for specific pod
kubectl get events --field-selector involvedObject.name=nginx

# Sorted by time
kubectl get events --field-selector involvedObject.name=nginx --sort-by='.lastTimestamp'
```

#### Debug Ephemeral

```bash
# Debug pod with busybox
kubectl debug nginx -it --image=busybox

# Debug with ubuntu
kubectl debug nginx -it --image=ubuntu -- bash

# Copy pod and debug
kubectl debug nginx -it --copy-to=nginx-debug --container=nginx
```

#### Debug Node

```bash
# Debug node
kubectl debug node/worker-1 -it --image=ubuntu

# Run specific command on node
kubectl debug node/worker-1 -it --image=ubuntu -- bash
```

#### Pod Phase

```bash
# Get pod phase
kubectl get pod nginx -o jsonpath='{.status.phase}'

# Get phases for all pods
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'
```

#### Pods by Phase

```bash
# Running pods only
kubectl get pods --field-selector=status.phase=Running

# Pending pods
kubectl get pods --field-selector=status.phase=Pending

# Failed pods
kubectl get pods --field-selector=status.phase=Failed
```

### Deployment Examples

#### Rollout Status

```bash
# Check rollout status
kubectl rollout status deployment/nginx

# Watch rollout
kubectl rollout status -w deployment/nginx
```

#### Rollout History

```bash
# View rollout history
kubectl rollout history deployment/nginx

# View specific revision details
kubectl rollout history deployment/nginx --revision=2
```

#### Rollout Undo

```bash
# Rollback to previous revision
kubectl rollout undo deployment/nginx

# Dry run rollback
kubectl rollout undo deployment/nginx --dry-run
```

#### Rollout Undo Revision

```bash
# Rollback to specific revision
kubectl rollout undo deployment/nginx --to-revision=2
```

#### Rollout Pause

```bash
# Pause rollout
kubectl rollout pause deployment/nginx
```

#### Rollout Resume

```bash
# Resume rollout
kubectl rollout resume deployment/nginx
```

#### Rollout Restart

```bash
# Restart deployment (rolling restart)
kubectl rollout restart deployment/nginx

# Restart statefulset
kubectl rollout restart statefulset/web
```

#### Autoscale Deployment

```bash
# Autoscale based on CPU
kubectl autoscale deployment nginx --min=2 --max=10 --cpu-percent=80

# Autoscale with custom metrics
kubectl autoscale deployment nginx --min=2 --max=10
```

### Service Examples

#### Expose ClusterIP

```bash
# Expose deployment as ClusterIP
kubectl expose deployment nginx --port=80 --target-port=8080

# With name
kubectl expose deployment nginx --name=nginx-service --port=80
```

#### Expose NodePort

```bash
# Expose as NodePort
kubectl expose deployment nginx --type=NodePort --port=80

# With specific node port
kubectl expose deployment nginx --type=NodePort --port=80 --node-port=30080
```

#### Expose LoadBalancer

```bash
# Expose as LoadBalancer
kubectl expose deployment nginx --type=LoadBalancer --port=80

# With annotations
kubectl expose deployment nginx --type=LoadBalancer --port=80
```

#### Get Endpoints

```bash
# List all endpoints
kubectl get endpoints

# Get specific service endpoints
kubectl get endpoints nginx

# Describe endpoints
kubectl describe endpoints nginx
```

#### Get Ingress

```bash
# List ingress resources
kubectl get ingress

# Get with details
kubectl get ingress -o wide

# Describe ingress
kubectl describe ingress nginx
```

#### Port Forward Service

```bash
# Forward to service
kubectl port-forward svc/nginx 8080:80

# Forward with address
kubectl port-forward --address 0.0.0.0 svc/nginx 8080:80
```

### Namespace Examples

#### Get Namespaces

```bash
# List namespaces
kubectl get namespaces
kubectl get ns

# With labels
kubectl get ns --show-labels
```

#### Create Namespace Cmd

```bash
# Create namespace
kubectl create namespace development

# With labels
kubectl create namespace development --dry-run=client -o yaml | \
  kubectl label --local -f - environment=dev --dry-run=client -o yaml | \
  kubectl apply -f -
```

#### Delete Namespace

```bash
# Delete namespace (deletes all resources in it)
kubectl delete namespace development

# Force delete stuck namespace
kubectl delete namespace development --grace-period=0 --force
```

#### Set Default Namespace

```bash
# Set default namespace for current context
kubectl config set-context --current --namespace=production

# Verify
kubectl config view --minify | grep namespace:
```

### Node Examples

#### Get Nodes

```bash
# List nodes
kubectl get nodes

# With labels
kubectl get nodes --show-labels
```

#### Get Nodes Wide

```bash
# List with more details
kubectl get nodes -o wide
```

#### Describe Node

```bash
# Detailed node information
kubectl describe node worker-1

# Check allocated resources
kubectl describe node worker-1 | grep -A 5 "Allocated resources"
```

#### Top Nodes

```bash
# Show node resource usage
kubectl top nodes

# Sort by CPU
kubectl top nodes --sort-by=cpu

# Sort by memory
kubectl top nodes --sort-by=memory
```

#### Cordon Node

```bash
# Mark node as unschedulable
kubectl cordon worker-1

# Verify
kubectl get nodes
```

#### Uncordon Node

```bash
# Mark node as schedulable
kubectl uncordon worker-1
```

#### Drain Node

```bash
# Drain node for maintenance
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data

# With grace period
kubectl drain worker-1 --grace-period=300 --ignore-daemonsets

# Force drain
kubectl drain worker-1 --force --ignore-daemonsets
```

#### Label Node

```bash
# Add label to node
kubectl label node worker-1 disktype=ssd

# Remove label
kubectl label node worker-1 disktype-

# Update label
kubectl label node worker-1 disktype=hdd --overwrite
```

#### Taint Node

```bash
# Add taint
kubectl taint nodes worker-1 key=value:NoSchedule

# Different effects
kubectl taint nodes worker-1 key=value:NoExecute
kubectl taint nodes worker-1 key=value:PreferNoSchedule

# Remove taint
kubectl taint nodes worker-1 key:NoSchedule-
```

### ConfigMap Examples

#### CM from Literal

```bash
# Create configmap from literal values
kubectl create configmap app-config \
  --from-literal=database.host=localhost \
  --from-literal=database.port=3306
```

#### CM from File

```bash
# Create from single file
kubectl create configmap app-config --from-file=config.properties

# Create with custom key
kubectl create configmap app-config --from-file=mykey=config.properties

# Create from multiple files
kubectl create configmap app-config \
  --from-file=config1.properties \
  --from-file=config2.properties
```

#### CM from Env File

```bash
# Create from env file
kubectl create configmap app-config --from-env-file=config.env
```

#### Get CM

```bash
# Get configmap as YAML
kubectl get configmap app-config -o yaml

# Get specific key
kubectl get configmap app-config -o jsonpath='{.data.database\.host}'
```

#### Secret from Literal

```bash
# Create secret from literal values
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=secret123
```

#### Secret from File

```bash
# Create from file
kubectl create secret generic ssh-key --from-file=id_rsa=~/.ssh/id_rsa

# Create from multiple files
kubectl create secret generic app-secret \
  --from-file=cert.pem \
  --from-file=key.pem
```

#### Secret Docker

```bash
# Create docker registry secret
kubectl create secret docker-registry regcred \
  --docker-server=myregistry.io \
  --docker-username=myuser \
  --docker-password=mypass \
  --docker-email=myemail@example.com
```

#### Decode Secret

```bash
# Decode specific key
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d

# Decode all keys
kubectl get secret db-secret -o json | \
  jq '.data | map_values(@base64d)'
```

### Storage Examples

#### Get PV

```bash
# List persistent volumes
kubectl get pv

# Sort by capacity
kubectl get pv --sort-by=.spec.capacity.storage

# Get with custom columns
kubectl get pv -o custom-columns=NAME:.metadata.name,CAPACITY:.spec.capacity.storage,STATUS:.status.phase
```

#### Get PVC

```bash
# List persistent volume claims
kubectl get pvc

# In all namespaces
kubectl get pvc -A

# Get with details
kubectl get pvc -o wide
```

#### Get StorageClass

```bash
# List storage classes
kubectl get storageclass
kubectl get sc

# Get default storage class
kubectl get sc -o jsonpath='{.items[?(@.metadata.annotations.storageclass\.kubernetes\.io/is-default-class=="true")].metadata.name}'
```

#### Describe PV

```bash
# Describe persistent volume
kubectl describe pv pv-name

# Check status and claim
kubectl describe pv pv-name | grep -E "Status|Claim"
```

#### Describe PVC

```bash
# Describe persistent volume claim
kubectl describe pvc pvc-name

# Check bound volume
kubectl describe pvc pvc-name | grep -E "Status|Volume"
```

### RBAC Examples

#### Get SA

```bash
# List service accounts
kubectl get serviceaccounts
kubectl get sa

# In specific namespace
kubectl get sa -n kube-system
```

#### Create SA

```bash
# Create service account
kubectl create serviceaccount my-sa

# In specific namespace
kubectl create serviceaccount my-sa -n development
```

#### Create Token

```bash
# Create token for service account
kubectl create token my-sa

# With expiration
kubectl create token my-sa --duration=24h

# In specific namespace
kubectl create token my-sa -n development
```

#### Create Role

```bash
# Create role
kubectl create role pod-reader \
  --verb=get,list,watch \
  --resource=pods

# Multiple resources
kubectl create role developer \
  --verb=get,list,create,update,delete \
  --resource=pods,deployments,services
```

#### Create RoleBinding

```bash
# Bind role to user
kubectl create rolebinding pod-reader-binding \
  --role=pod-reader \
  --user=jane

# Bind to service account
kubectl create rolebinding pod-reader-binding \
  --role=pod-reader \
  --serviceaccount=default:my-sa

# Bind to group
kubectl create rolebinding pod-reader-binding \
  --role=pod-reader \
  --group=developers
```

#### Create ClusterRole

```bash
# Create cluster role
kubectl create clusterrole node-reader \
  --verb=get,list,watch \
  --resource=nodes

# For all resources
kubectl create clusterrole admin \
  --verb='*' \
  --resource='*'
```

#### Create ClusterRoleBinding

```bash
# Bind cluster role to user
kubectl create clusterrolebinding node-reader-binding \
  --clusterrole=node-reader \
  --user=jane

# Bind to service account
kubectl create clusterrolebinding node-reader-binding \
  --clusterrole=node-reader \
  --serviceaccount=kube-system:my-sa
```

#### Auth Can I

```bash
# Check if you can perform action
kubectl auth can-i create pods
kubectl auth can-i delete nodes
kubectl auth can-i '*' '*'

# Check as different user
kubectl auth can-i create pods --as=jane
kubectl auth can-i delete nodes --as=system:serviceaccount:default:my-sa

# In specific namespace
kubectl auth can-i create pods -n production
```

#### Auth Can I List

```bash
# List what you can do
kubectl auth can-i --list

# In specific namespace
kubectl auth can-i --list -n production

# As different user
kubectl auth can-i --list --as=jane
```

### Monitoring Examples

#### Get Events

```bash
# List all events
kubectl get events

# In all namespaces
kubectl get events -A

# For specific resource
kubectl get events --field-selector involvedObject.name=nginx
```

#### Events Sorted

```bash
# Sort by timestamp
kubectl get events --sort-by=.metadata.creationTimestamp

# Sort descending (most recent first)
kubectl get events --sort-by=.lastTimestamp
```

#### Events Warnings

```bash
# Show only warnings
kubectl get events --field-selector type=Warning

# Warnings in all namespaces
kubectl get events -A --field-selector type=Warning
```

#### Top Nodes Cmd

```bash
# Show node metrics
kubectl top nodes

# Sort by CPU
kubectl top nodes --sort-by=cpu

# Sort by memory
kubectl top nodes --sort-by=memory
```

#### Top Pods Cmd

```bash
# Show pod metrics
kubectl top pods

# In all namespaces
kubectl top pods -A

# Sort by CPU
kubectl top pods --sort-by=cpu

# Sort by memory
kubectl top pods --sort-by=memory
```

#### Top Containers

```bash
# Show container metrics
kubectl top pod nginx --containers

# For all pods
kubectl top pods --containers

# Sort containers by memory
kubectl top pods --containers --sort-by=memory
```

### Job Examples

#### Create Job

```bash
# Create job
kubectl create job hello --image=busybox:1.28 -- echo "Hello World"

# Job with command
kubectl create job pi --image=perl:5.34 -- perl -Mbignum=bpi -wle 'print bpi(2000)'
```

#### Get Jobs

```bash
# List jobs
kubectl get jobs

# With completion status
kubectl get jobs -o wide

# Watch jobs
kubectl get jobs -w
```

#### Create CronJob

```bash
# Create cronjob (every minute)
kubectl create cronjob hello \
  --image=busybox:1.28 \
  --schedule="*/1 * * * *" \
  -- echo "Hello World"

# Every hour
kubectl create cronjob backup \
  --image=backup-tool \
  --schedule="0 * * * *" \
  -- /backup.sh

# Daily at 2am
kubectl create cronjob daily-job \
  --image=daily-task \
  --schedule="0 2 * * *" \
  -- /daily.sh
```

#### Get CronJobs

```bash
# List cronjobs
kubectl get cronjobs
kubectl get cj

# With schedule
kubectl get cronjobs -o wide
```

#### Job from CronJob

```bash
# Create job from cronjob manually
kubectl create job --from=cronjob/hello hello-manual-001
```

### Advanced Workload Examples

#### Get DaemonSets

```bash
# List daemonsets
kubectl get daemonsets
kubectl get ds

# In all namespaces
kubectl get ds -A

# Describe daemonset
kubectl describe ds fluentd
```

#### Get StatefulSets

```bash
# List statefulsets
kubectl get statefulsets
kubectl get sts

# With replicas status
kubectl get sts -o wide
```

#### Scale StatefulSet

```bash
# Scale statefulset
kubectl scale statefulset web --replicas=5

# View scaling
kubectl get sts web -w
```

#### StatefulSet Rollout

```bash
# Check rollout status
kubectl rollout status statefulset/web

# Restart statefulset
kubectl rollout restart statefulset/web
```

### JSONPath Examples

#### JSONPath Names

```bash
# Get all pod names
kubectl get pods -o jsonpath='{.items[*].metadata.name}'

# Get all node names
kubectl get nodes -o jsonpath='{.items[*].metadata.name}'

# Newline separated
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}'
```

#### JSONPath IPs

```bash
# Get pod IPs
kubectl get pods -o jsonpath='{.items[*].status.podIP}'

# With pod names
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'
```

#### JSONPath Range

```bash
# Custom format with range
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\t"}{.spec.nodeName}{"\n"}{end}'

# With headers
kubectl get pods -o jsonpath=$'NAME\tSTATUS\tNODE\n{range .items[*]}{.metadata.name}\t{.status.phase}\t{.spec.nodeName}\n{end}'
```

#### Custom Columns

```bash
# Custom columns
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,IP:.status.podIP

# Deployments with images
kubectl get deployments -o custom-columns='NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image,REPLICAS:.status.readyReplicas'

# Nodes with capacity
kubectl get nodes -o custom-columns='NAME:.metadata.name,CPU:.status.capacity.cpu,MEMORY:.status.capacity.memory'
```

#### JSONPath Filter

```bash
# Filter by condition
kubectl get pods -o jsonpath='{.items[?(@.status.phase=="Running")].metadata.name}'

# Get external IPs
kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="ExternalIP")].address}'

# Filter by label
kubectl get pods -o jsonpath='{.items[?(@.metadata.labels.app=="nginx")].metadata.name}'

# Multiple conditions
kubectl get pods -o jsonpath='{.items[?(@.status.phase=="Running")][?(@.metadata.labels.app=="nginx")].metadata.name}'
```

---

## Helm Examples

### Helm Repo Examples

#### Helm Add Repo

```bash
# Add bitnami repository
helm repo add bitnami https://charts.bitnami.com/bitnami

# Add multiple repos
helm repo add stable https://charts.helm.sh/stable
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add jetstack https://charts.jetstack.io

# Add with authentication
helm repo add myrepo https://charts.example.com \
  --username admin \
  --password secret123
```

#### Helm List Repos

```bash
# List all repositories
helm repo list

# Output as YAML
helm repo list -o yaml
```

#### Helm Update Repos

```bash
# Update all repositories
helm repo update

# Update specific repository
helm repo update bitnami
```

#### Helm Remove Repo

```bash
# Remove repository
helm repo remove bitnami

# Remove multiple
helm repo remove stable prometheus-community
```

#### Helm Search Repo

```bash
# Search in all repos
helm search repo nginx

# Search in specific repo
helm search repo bitnami/nginx

# Show all versions
helm search repo nginx --versions

# Search with version constraint
helm search repo nginx --version ">=1.0.0"
```

#### Helm Search Hub

```bash
# Search Artifact Hub
helm search hub nginx

# With details
helm search hub nginx --max-col-width 0
```

### Helm Chart Examples

#### Helm Show Values

```bash
# Show default values
helm show values bitnami/nginx

# Save to file
helm show values bitnami/nginx > values.yaml

# Show specific version
helm show values bitnami/nginx --version 15.0.0
```

#### Helm Show Chart

```bash
# Show chart metadata
helm show chart bitnami/nginx

# Show as JSON
helm show chart bitnami/nginx -o json
```

#### Helm Show All

```bash
# Show all chart information
helm show all bitnami/nginx

# Save to file
helm show all bitnami/nginx > chart-info.txt
```

#### Helm Pull

```bash
# Download chart
helm pull bitnami/nginx

# Specific version
helm pull bitnami/nginx --version 15.0.0

# Save to specific directory
helm pull bitnami/nginx --destination /tmp/charts
```

#### Helm Pull Untar

```bash
# Download and extract
helm pull bitnami/nginx --untar

# To specific directory
helm pull bitnami/nginx --untar --untardir ./charts
```

#### Helm Create

```bash
# Create new chart
helm create mychart

# Creates directory structure:
# mychart/
# ├── Chart.yaml
# ├── values.yaml
# ├── charts/
# └── templates/
```

#### Helm Package

```bash
# Package chart
helm package mychart

# With specific version
helm package mychart --version 1.0.0

# To specific directory
helm package mychart --destination /tmp/charts

# Sign package
helm package mychart --sign --key mykey --keyring ~/.gnupg/secring.gpg
```

#### Helm Lint

```bash
# Lint chart
helm lint mychart

# With custom values
helm lint mychart --values custom-values.yaml

# Quiet mode
helm lint mychart --quiet
```

#### Helm Template

```bash
# Render templates
helm template myrelease mychart

# With custom values
helm template myrelease mychart --values custom-values.yaml

# With set values
helm template myrelease mychart --set replicaCount=3

# Output to file
helm template myrelease mychart > output.yaml
```

### Helm Install Examples

#### Helm Install Basic

```bash
# Install chart
helm install myrelease bitnami/nginx

# Auto-generate name
helm install bitnami/nginx --generate-name

# From local chart
helm install myrelease ./mychart

# From .tgz file
helm install myrelease mychart-1.0.0.tgz

# From URL
helm install myrelease https://example.com/charts/mychart-1.0.0.tgz
```

#### Helm Install Values

```bash
# Install with values file
helm install myrelease bitnami/nginx -f custom-values.yaml

# Multiple values files (last wins)
helm install myrelease bitnami/nginx \
  -f base-values.yaml \
  -f prod-values.yaml
```

#### Helm Install Set

```bash
# Install with set values
helm install myrelease bitnami/nginx --set replicaCount=3

# Multiple values
helm install myrelease bitnami/nginx \
  --set replicaCount=3 \
  --set service.type=LoadBalancer \
  --set image.tag=1.25.0

# Nested values
helm install myrelease bitnami/nginx \
  --set ingress.enabled=true \
  --set ingress.hosts[0].host=example.com

# Combine file and set
helm install myrelease bitnami/nginx \
  -f values.yaml \
  --set replicaCount=5
```

#### Helm Install Namespace

```bash
# Install in specific namespace
helm install myrelease bitnami/nginx -n production

# Create namespace if doesn't exist
helm install myrelease bitnami/nginx -n production --create-namespace
```

#### Helm Install Dry Run

```bash
# Dry run (simulate)
helm install myrelease bitnami/nginx --dry-run

# With debug output
helm install myrelease bitnami/nginx --dry-run --debug
```

#### Helm Install Wait

```bash
# Wait for resources to be ready
helm install myrelease bitnami/nginx --wait

# With timeout
helm install myrelease bitnami/nginx --wait --timeout 10m
```

#### Helm Install Atomic

```bash
# Atomic install (rollback on failure)
helm install myrelease bitnami/nginx --atomic

# With timeout
helm install myrelease bitnami/nginx --atomic --timeout 10m
```

#### Helm Install Version

```bash
# Install specific version
helm install myrelease bitnami/nginx --version 15.0.0

# Check available versions
helm search repo bitnami/nginx --versions
```

### Helm Upgrade Examples

#### Helm Upgrade Basic

```bash
# Upgrade release
helm upgrade myrelease bitnami/nginx

# Force upgrade
helm upgrade myrelease bitnami/nginx --force

# Cleanup on fail
helm upgrade myrelease bitnami/nginx --cleanup-on-fail
```

#### Helm Upgrade Values

```bash
# Upgrade with new values
helm upgrade myrelease bitnami/nginx -f new-values.yaml

# Multiple values files
helm upgrade myrelease bitnami/nginx \
  -f base-values.yaml \
  -f new-values.yaml
```

#### Helm Upgrade Set

```bash
# Upgrade with set values
helm upgrade myrelease bitnami/nginx --set replicaCount=5

# Multiple set values
helm upgrade myrelease bitnami/nginx \
  --set replicaCount=5 \
  --set service.type=LoadBalancer
```

#### Helm Upgrade Install

```bash
# Install if not exists, upgrade if exists
helm upgrade --install myrelease bitnami/nginx

# With values
helm upgrade --install myrelease bitnami/nginx -f values.yaml

# With namespace creation
helm upgrade --install myrelease bitnami/nginx \
  -n production \
  --create-namespace
```

#### Helm Upgrade Atomic

```bash
# Atomic upgrade (auto-rollback on failure)
helm upgrade myrelease bitnami/nginx --atomic

# With timeout
helm upgrade myrelease bitnami/nginx --atomic --timeout 10m
```

#### Helm Upgrade Force

```bash
# Force resource update (replace)
helm upgrade myrelease bitnami/nginx --force

# Force with wait
helm upgrade myrelease bitnami/nginx --force --wait
```

#### Helm Upgrade Reuse

```bash
# Reuse existing values
helm upgrade myrelease bitnami/nginx --reuse-values

# Reuse and override specific values
helm upgrade myrelease bitnami/nginx \
  --reuse-values \
  --set image.tag=1.26.0
```

#### Helm Upgrade Reset

```bash
# Reset values to chart defaults
helm upgrade myrelease bitnami/nginx --reset-values

# Reset and set new values
helm upgrade myrelease bitnami/nginx \
  --reset-values \
  -f new-values.yaml
```

### Helm List Examples

#### Helm List Basic

```bash
# List releases in current namespace
helm list

# Short output
helm list --short
helm list -q
```

#### Helm List All

```bash
# List releases in all namespaces
helm list --all-namespaces
helm list -A

# Include uninstalled
helm list --all
helm list -a
```

#### Helm List Namespace

```bash
# List releases in specific namespace
helm list -n production

# All releases in namespace
helm list -n production --all
```

#### Helm Status

```bash
# Show release status
helm status myrelease

# In specific namespace
helm status myrelease -n production

# Show resources
helm status myrelease --show-resources

# Output as JSON
helm status myrelease -o json
```

#### Helm History

```bash
# Show release history
helm history myrelease

# Max revisions to show
helm history myrelease --max 5

# Output as JSON
helm history myrelease -o json
```

#### Helm Get Values

```bash
# Get values used in release
helm get values myrelease

# Output as JSON
helm get values myrelease -o json

# For specific revision
helm get values myrelease --revision 2
```

#### Helm Get Values All

```bash
# Get all values (including defaults)
helm get values myrelease --all

# Save to file
helm get values myrelease --all > current-values.yaml
```

#### Helm Get Manifest

```bash
# Get release manifest (Kubernetes resources)
helm get manifest myrelease

# Save to file
helm get manifest myrelease > manifest.yaml

# For specific revision
helm get manifest myrelease --revision 2
```

#### Helm Get All

```bash
# Get all release information
helm get all myrelease

# Save to file
helm get all myrelease > release-info.txt
```

#### Helm Get Notes

```bash
# Get release notes
helm get notes myrelease

# For specific revision
helm get notes myrelease --revision 2
```

### Helm Rollback Examples

#### Helm Rollback Basic

```bash
# Rollback to previous revision
helm rollback myrelease

# Dry run
helm rollback myrelease --dry-run
```

#### Helm Rollback Revision

```bash
# Rollback to specific revision
helm rollback myrelease 2

# Check revision number first
helm history myrelease
```

#### Helm Rollback Wait

```bash
# Rollback with wait
helm rollback myrelease 2 --wait

# With timeout
helm rollback myrelease 2 --wait --timeout 10m
```

#### Helm Rollback Force

```bash
# Force rollback (replace resources)
helm rollback myrelease 2 --force

# Force with cleanup
helm rollback myrelease 2 --force --cleanup-on-fail
```

### Helm Uninstall Examples

#### Helm Uninstall Basic

```bash
# Uninstall release
helm uninstall myrelease

# Dry run
helm uninstall myrelease --dry-run
```

#### Helm Uninstall Namespace

```bash
# Uninstall from specific namespace
helm uninstall myrelease -n production

# Uninstall multiple
helm uninstall release1 release2 -n production
```

#### Helm Uninstall Keep

```bash
# Keep history for rollback
helm uninstall myrelease --keep-history

# Can reinstall or rollback later
helm install myrelease bitnami/nginx
```

#### Helm Uninstall Wait

```bash
# Wait for resources to be deleted
helm uninstall myrelease --wait

# With timeout
helm uninstall myrelease --wait --timeout 5m
```

### Helm Test Examples

#### Helm Test Basic

```bash
# Run tests defined in chart
helm test myrelease

# Test in specific namespace
helm test myrelease -n production
```

#### Helm Test Logs

```bash
# Run tests and show logs
helm test myrelease --logs

# With timeout
helm test myrelease --logs --timeout 5m
```

#### Helm Template Basic

```bash
# Render templates locally
helm template myrelease ./mychart

# With namespace
helm template myrelease ./mychart --namespace production
```

#### Helm Template Debug

```bash
# Render with debug info
helm template myrelease ./mychart --debug

# Verbose output
helm template myrelease ./mychart --debug > output.log 2>&1
```

#### Helm Template Show Only

```bash
# Show specific template
helm template myrelease ./mychart --show-only templates/deployment.yaml

# Multiple templates
helm template myrelease ./mychart \
  --show-only templates/deployment.yaml \
  --show-only templates/service.yaml
```

#### Helm Lint Basic

```bash
# Lint chart for issues
helm lint ./mychart

# Multiple charts
helm lint ./mychart ./anotherchart
```

#### Helm Lint Strict

```bash
# Strict mode (warnings as errors)
helm lint ./mychart --strict

# With custom values
helm lint ./mychart --strict --values custom-values.yaml
```

### Helm Dependency Examples

#### Helm Dep Update

```bash
# Update dependencies
helm dependency update ./mychart

# Downloads dependencies to charts/ directory
```

#### Helm Dep Build

```bash
# Build dependencies (from charts/ dir)
helm dependency build ./mychart
```

#### Helm Dep List

```bash
# List dependencies
helm dependency list ./mychart

# Shows status (ok/missing/unpacked)
```

### Helm Plugin Examples

#### Helm Plugin Install

```bash
# Install helm-diff plugin
helm plugin install https://github.com/databus23/helm-diff

# Install specific version
helm plugin install https://github.com/helm/helm-2to3 --version 0.10.0
```

#### Helm Plugin List

```bash
# List installed plugins
helm plugin list
```

#### Helm Plugin Update

```bash
# Update plugin
helm plugin update diff

# Update all plugins
helm plugin update --all
```

#### Helm Plugin Uninstall

```bash
# Uninstall plugin
helm plugin uninstall diff
```

---

## Best Practices

### General Best Practices

1. **Use declarative configuration (`kubectl apply`)** for production
2. **Use namespaces** for environment separation (dev/staging/prod)
3. **Label everything** consistently (app, version, environment, team)
4. **Set resource requests and limits** on all containers
5. **Implement health checks** (liveness, readiness, startup probes)
6. **Use secrets** for sensitive data, never plain configmaps
7. **Enable RBAC** and follow least privilege principle
8. **Run containers as non-root** users
9. **Keep images updated** and scan for vulnerabilities
10. **Use specific image tags**, avoid `:latest`

### Kubectl Best Practices

1. **Use dry-run** before applying changes: `--dry-run=server`
2. **Preview changes** with `kubectl diff -f file.yaml`
3. **Use field selectors** for efficient filtering
4. **Save important outputs** to files for documentation
5. **Use `--watch`** to monitor resource changes in real-time
6. **Leverage aliases** for frequently used commands
7. **Use JSONPath** for complex data extraction
8. **Check events first** when troubleshooting

### Helm Best Practices

1. **Use version constraints** in Chart.yaml dependencies
2. **Always test charts** with `helm template` and `helm lint`
3. **Use `--atomic`** for production deployments (auto-rollback)
4. **Keep release history** with `--keep-history` on uninstall
5. **Use multiple values files** (base + environment-specific)
6. **Document values** in values.yaml with comments
7. **Implement chart tests** for validation
8. **Use `helm diff` plugin** to preview upgrades
9. **Pin chart versions** in production
10. **Regular repository updates**: `helm repo update`

### Security Best Practices

1. **Never commit secrets** to version control
2. **Use Kubernetes secrets** or external secret management
3. **Rotate credentials** regularly
4. **Scan container images** for vulnerabilities
5. **Implement network policies** to control pod-to-pod traffic
6. **Use service accounts** with minimal permissions
7. **Enable Pod Security Standards**
8. **Audit RBAC permissions** regularly
9. **Use TLS** for ingress and inter-service communication
10. **Monitor and log** all cluster activities
