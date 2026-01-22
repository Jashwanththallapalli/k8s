# Kubernetes Complete Deep Dive Guide

**A Comprehensive Resource for Learning, Interview Preparation, and Production Usage**

---

## Table of Contents

1. [Pods](#1-pods)
2. [Services (ClusterIP, NodePort, LoadBalancer)](#2-services-clusterip-nodeport-loadbalancer)
3. [kube-proxy & Service Traffic Flow](#3-kube-proxy--service-traffic-flow)
4. [Deployments](#4-deployments)
5. [ReplicaSets](#5-replicasets)
6. [Pod Lifecycle & Scheduling](#6-pod-lifecycle--scheduling)
7. [Labels & Selectors](#7-labels--selectors)
8. [ConfigMaps](#8-configmaps)
9. [Secrets](#9-secrets)
10. [Deployment + Service (End-to-End Flow)](#10-deployment--service-end-to-end-flow)
11. [Scaling Deployments](#11-scaling-deployments)
12. [Rolling Updates & Rollbacks](#12-rolling-updates--rollbacks)
13. [Liveness & Readiness Probes](#13-liveness--readiness-probes)
14. [Namespaces](#14-namespaces)
15. [Resource Requests & Limits](#15-resource-requests--limits)
16. [Volumes](#16-volumes)
17. [Persistent Volumes (PV)](#17-persistent-volumes-pv)
18. [Persistent Volume Claims (PVC)](#18-persistent-volume-claims-pvc)
19. [Ingress & Ingress Controller](#19-ingress--ingress-controller)
20. [Horizontal Pod Autoscaler (HPA)](#20-horizontal-pod-autoscaler-hpa)
21. [Kubernetes Cluster Architecture](#21-kubernetes-cluster-architecture)
22. [Kubernetes Troubleshooting Guide](#22-kubernetes-troubleshooting-guide)

---

## 1. Pods

![Pod Architecture](https://cdn.glitch.global/4bf0a0a2-8f1e-4b0e-b4c6-5e5e5e5e5e5e/pod-architecture.png)

### Concept Explanation (IN DETAIL)

**What is a Pod?**

A Pod is the smallest and most basic deployable unit in Kubernetes. It represents a single instance of a running process in your cluster. A Pod encapsulates one or more containers (usually Docker containers), storage resources, a unique network IP, and options that govern how the container(s) should run.

**Why does it exist?**

Pods exist to provide a higher-level abstraction over containers. While containers are great for packaging applications, they need additional infrastructure support for networking, storage, and lifecycle management. Pods provide this infrastructure layer, allowing containers to work together as a cohesive unit.

**What problem does it solve?**

Pods solve several critical problems:

1. **Co-location**: Some applications need multiple containers that must run on the same machine and share resources (like a web server and a log collector).
2. **Shared networking**: Containers in a Pod share the same network namespace, meaning they can communicate via localhost.
3. **Shared storage**: Containers in a Pod can share volumes, enabling data sharing.
4. **Atomic scheduling**: All containers in a Pod are scheduled together on the same node, ensuring they're always co-located.
5. **Lifecycle management**: Kubernetes manages the entire lifecycle of Pods, including creation, scaling, and termination.

**How it works internally?**

When you create a Pod, Kubernetes performs the following steps:

1. The API Server receives the Pod specification and stores it in etcd.
2. The Scheduler watches for unscheduled Pods and selects an appropriate node based on resource requirements, constraints, and policies.
3. The kubelet on the selected node receives the Pod specification.
4. The kubelet instructs the container runtime (like Docker or containerd) to pull the required images.
5. The container runtime creates a "pause" container first, which holds the network namespace.
6. Application containers are then created and attached to the pause container's network namespace.
7. The kubelet monitors the Pod's health and reports status back to the API Server.

### Architecture / Internal Working

**Step-by-step flow:**

1. **Pod Creation Request**: User submits a Pod manifest to the API Server via kubectl or API call.

2. **API Server Processing**: 
   - Validates the Pod specification
   - Authenticates and authorizes the request
   - Stores the Pod definition in etcd with status "Pending"

3. **Scheduler Assignment**:
   - Scheduler watches for Pods with no assigned node
   - Evaluates all nodes based on:
     - Resource availability (CPU, memory)
     - Node selectors and affinity rules
     - Taints and tolerations
     - Pod topology spread constraints
   - Selects the best node and updates the Pod specification with nodeName

4. **Kubelet Execution**:
   - Kubelet on the assigned node watches for Pods scheduled to its node
   - Pulls container images if not already present
   - Creates the Pod sandbox (pause container) to establish the network namespace
   - Starts all init containers sequentially (if defined)
   - Starts all application containers in parallel

5. **Network Setup**:
   - CNI (Container Network Interface) plugin assigns an IP address to the Pod
   - Network policies are applied
   - Service endpoints are updated if the Pod matches any service selectors

6. **Storage Setup**:
   - Volumes are mounted according to the Pod specification
   - Persistent volumes are attached if PVCs are referenced

7. **Health Monitoring**:
   - Kubelet runs liveness and readiness probes
   - Reports Pod status to API Server
   - Restarts containers if liveness probes fail

**Components Involved:**

- **API Server**: Central management point, validates and stores Pod specs
- **etcd**: Stores the desired and current state of all Pods
- **Scheduler**: Assigns Pods to nodes
- **Kubelet**: Manages Pod lifecycle on each node
- **Container Runtime**: Actually runs the containers (Docker, containerd, CRI-O)
- **Kube-proxy**: Manages network rules for Pod communication
- **CNI Plugin**: Handles Pod networking

### YAML Definition (MANDATORY)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: default
  labels:
    app: nginx
    environment: production
    tier: frontend
  annotations:
    description: "Production nginx web server"
    owner: "platform-team"
spec:
  # Container specifications
  containers:
  - name: nginx
    image: nginx:1.21.6
    ports:
    - containerPort: 80
      name: http
      protocol: TCP
    - containerPort: 443
      name: https
      protocol: TCP
    
    # Resource management
    resources:
      requests:
        memory: "128Mi"
        cpu: "250m"
      limits:
        memory: "256Mi"
        cpu: "500m"
    
    # Environment variables
    env:
    - name: ENVIRONMENT
      value: "production"
    - name: LOG_LEVEL
      value: "info"
    
    # Volume mounts
    volumeMounts:
    - name: nginx-config
      mountPath: /etc/nginx/nginx.conf
      subPath: nginx.conf
    - name: html-content
      mountPath: /usr/share/nginx/html
    
    # Health checks
    livenessProbe:
      httpGet:
        path: /healthz
        port: 80
      initialDelaySeconds: 30
      periodSeconds: 10
      timeoutSeconds: 5
      failureThreshold: 3
    
    readinessProbe:
      httpGet:
        path: /ready
        port: 80
      initialDelaySeconds: 10
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 3
  
  # Init containers (run before main containers)
  initContainers:
  - name: init-setup
    image: busybox:1.35
    command: ['sh', '-c', 'echo "Initializing..." && sleep 5']
  
  # Volumes
  volumes:
  - name: nginx-config
    configMap:
      name: nginx-config
  - name: html-content
    emptyDir: {}
  
  # Scheduling constraints
  nodeSelector:
    disktype: ssd
  
  # Restart policy
  restartPolicy: Always
  
  # DNS policy
  dnsPolicy: ClusterFirst
  
  # Service account
  serviceAccountName: default
  
  # Security context
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000
```

**Field Explanations:**

- **apiVersion**: API version for the resource (v1 for Pods)
- **kind**: Type of Kubernetes object (Pod)
- **metadata.name**: Unique name for the Pod within the namespace
- **metadata.labels**: Key-value pairs for organizing and selecting Pods
- **spec.containers**: List of containers to run in the Pod
- **containers.image**: Container image to use
- **containers.ports**: Ports to expose from the container
- **resources.requests**: Minimum resources guaranteed to the container
- **resources.limits**: Maximum resources the container can use
- **volumeMounts**: Where to mount volumes inside the container
- **livenessProbe**: Checks if container is alive; restarts if it fails
- **readinessProbe**: Checks if container is ready to serve traffic
- **initContainers**: Containers that run before main containers start
- **volumes**: Storage volumes available to containers
- **nodeSelector**: Constrains Pod to nodes with specific labels
- **restartPolicy**: When to restart containers (Always, OnFailure, Never)

### kubectl Commands

**Creation:**

```bash
# Create Pod from YAML file
kubectl apply -f pod.yaml

# Create Pod imperatively
kubectl run nginx-pod --image=nginx:1.21.6 --port=80

# Create Pod with environment variables
kubectl run nginx-pod --image=nginx --env="ENV=prod" --env="LOG_LEVEL=info"

# Create Pod with resource limits
kubectl run nginx-pod --image=nginx --requests='cpu=100m,memory=128Mi' --limits='cpu=200m,memory=256Mi'

# Create Pod in specific namespace
kubectl run nginx-pod --image=nginx -n production

# Dry run (see YAML without creating)
kubectl run nginx-pod --image=nginx --dry-run=client -o yaml
```

**Verification:**

```bash
# List all Pods
kubectl get pods

# List Pods with more details
kubectl get pods -o wide

# List Pods with labels
kubectl get pods --show-labels

# List Pods in all namespaces
kubectl get pods --all-namespaces

# Get detailed Pod information
kubectl describe pod nginx-pod

# Get Pod YAML
kubectl get pod nginx-pod -o yaml

# Get Pod JSON
kubectl get pod nginx-pod -o json

# Watch Pod status in real-time
kubectl get pods -w

# Check Pod logs
kubectl logs nginx-pod

# Check logs of specific container in multi-container Pod
kubectl logs nginx-pod -c nginx

# Follow logs in real-time
kubectl logs -f nginx-pod

# Get previous container logs (if container restarted)
kubectl logs nginx-pod --previous

# Check Pod events
kubectl get events --field-selector involvedObject.name=nginx-pod
```

**Debugging:**

```bash
# Execute command in Pod
kubectl exec nginx-pod -- ls /usr/share/nginx/html

# Interactive shell in Pod
kubectl exec -it nginx-pod -- /bin/bash

# Execute in specific container (multi-container Pod)
kubectl exec -it nginx-pod -c nginx -- /bin/bash

# Port forward to access Pod locally
kubectl port-forward nginx-pod 8080:80

# Copy files to/from Pod
kubectl cp nginx-pod:/etc/nginx/nginx.conf ./nginx.conf
kubectl cp ./index.html nginx-pod:/usr/share/nginx/html/

# Check Pod resource usage
kubectl top pod nginx-pod

# Get Pod IP and node information
kubectl get pod nginx-pod -o jsonpath='{.status.podIP}'
kubectl get pod nginx-pod -o jsonpath='{.spec.nodeName}'
```

**Cleanup:**

```bash
# Delete Pod
kubectl delete pod nginx-pod

# Delete Pod from YAML file
kubectl delete -f pod.yaml

# Force delete (immediate termination)
kubectl delete pod nginx-pod --force --grace-period=0

# Delete all Pods with specific label
kubectl delete pods -l app=nginx

# Delete all Pods in namespace
kubectl delete pods --all -n production
```

### Common Mistakes & Troubleshooting

**Common Mistakes:**

1. **Image Pull Errors**
   - Using incorrect image names or tags
   - Private images without imagePullSecrets
   - Network issues preventing image download

2. **Resource Constraints**
   - Setting limits lower than requests
   - Not setting resource requests, causing scheduling issues
   - Underestimating memory requirements leading to OOMKilled

3. **Port Conflicts**
   - Multiple containers trying to bind to the same port
   - containerPort not matching the application's listening port

4. **Volume Mount Issues**
   - Incorrect mount paths
   - Missing volume definitions
   - Permission issues with mounted volumes

5. **Health Check Failures**
   - Probes starting too early (low initialDelaySeconds)
   - Probe timeouts too short
   - Wrong probe endpoints or ports

**Troubleshooting Guide:**

**Issue: Pod stuck in Pending state**

```bash
# Check Pod events
kubectl describe pod nginx-pod

# Common causes and solutions:
# 1. Insufficient resources
#    - Check node resources: kubectl describe nodes
#    - Solution: Add more nodes or reduce resource requests

# 2. Node selector mismatch
#    - Check if nodes have required labels
#    - Solution: Remove nodeSelector or label nodes appropriately

# 3. Unbound PersistentVolumeClaim
#    - Check PVC status: kubectl get pvc
#    - Solution: Create appropriate PV or use dynamic provisioning
```

**Issue: Pod in CrashLoopBackOff**

```bash
# Check container logs
kubectl logs nginx-pod
kubectl logs nginx-pod --previous  # Logs from previous crash

# Common causes:
# 1. Application error at startup
#    - Solution: Fix application code or configuration

# 2. Missing dependencies
#    - Solution: Ensure all required files/configs are present

# 3. Liveness probe failing immediately
#    - Solution: Increase initialDelaySeconds
```

**Issue: ImagePullBackOff**

```bash
# Check events
kubectl describe pod nginx-pod

# Common causes:
# 1. Image doesn't exist
#    - Solution: Verify image name and tag

# 2. Private registry authentication
#    - Solution: Create and use imagePullSecrets
kubectl create secret docker-registry regcred \
  --docker-server=<registry> \
  --docker-username=<username> \
  --docker-password=<password>

# Add to Pod spec:
# spec:
#   imagePullSecrets:
#   - name: regcred

# 3. Network issues
#    - Solution: Check network policies and firewall rules
```

**Issue: Pod running but not accessible**

```bash
# Check if Pod is ready
kubectl get pod nginx-pod

# Check readiness probe
kubectl describe pod nginx-pod | grep -A 10 "Readiness"

# Test Pod connectivity
kubectl run test-pod --image=busybox --rm -it -- wget -O- http://<pod-ip>:80

# Check service endpoints
kubectl get endpoints
```

**Issue: High memory usage / OOMKilled**

```bash
# Check resource usage
kubectl top pod nginx-pod

# Check events for OOM
kubectl describe pod nginx-pod | grep -i oom

# Solution: Increase memory limits or optimize application
```

### Interview Notes

**Q1: What is the difference between a Pod and a container?**

A: A container is a lightweight, standalone executable package that includes everything needed to run a piece of software. A Pod is a Kubernetes abstraction that wraps one or more containers, providing them with shared networking, storage, and lifecycle management. Pods are the smallest deployable units in Kubernetes, while containers are the actual runtime instances within Pods.

**Q2: Can a Pod contain multiple containers? When would you use this pattern?**

A: Yes, a Pod can contain multiple containers. This is called the "sidecar pattern" and is used when containers need to work together closely. Common use cases include:
- Log shipping (main app + log collector)
- Service mesh proxies (app + Envoy sidecar)
- Configuration watchers (app + config reloader)
- Monitoring agents (app + metrics exporter)

**Q3: What happens when a Pod is deleted?**

A: When a Pod is deleted:
1. Pod status changes to "Terminating"
2. PreStop hooks are executed (if defined)
3. SIGTERM signal is sent to all containers
4. Grace period begins (default 30 seconds)
5. If containers don't exit, SIGKILL is sent after grace period
6. Pod is removed from service endpoints immediately
7. Volumes are unmounted and resources are released
8. Pod object is deleted from etcd

**Q4: How does Kubernetes ensure Pod high availability?**

A: Kubernetes doesn't guarantee Pod availability directly. Instead, it uses higher-level controllers like Deployments, ReplicaSets, and StatefulSets that continuously monitor and maintain the desired number of Pod replicas. If a Pod fails, these controllers automatically create replacement Pods. For true high availability, you should:
- Use Deployments with multiple replicas
- Spread Pods across multiple nodes using anti-affinity
- Use PodDisruptionBudgets to control voluntary disruptions
- Implement proper health checks (liveness and readiness probes)

---

## 2. Services (ClusterIP, NodePort, LoadBalancer)

![Service Types](https://cdn.glitch.global/4bf0a0a2-8f1e-4b0e-b4c6-5e5e5e5e5e5e/service-types.png)

### Concept Explanation (IN DETAIL)

**What is a Service?**

A Kubernetes Service is an abstraction that defines a logical set of Pods and a policy for accessing them. Services provide stable networking endpoints for Pods, which are ephemeral and can be created or destroyed at any time. A Service acts as a load balancer, distributing traffic across multiple Pod replicas.

**Why does it exist?**

Services exist to solve the problem of dynamic Pod IP addresses. In Kubernetes:
- Pods are mortal; they can be killed and recreated at any time
- Each Pod gets a new IP address when recreated
- Applications need a stable way to communicate with other applications
- Multiple Pod replicas need load balancing

Without Services, you would need to track Pod IPs manually and update configurations every time a Pod changes, which is impractical in dynamic environments.

**What problem does it solve?**

Services solve several critical problems:

1. **Service Discovery**: Provides a stable DNS name and IP address for accessing Pods
2. **Load Balancing**: Automatically distributes traffic across healthy Pod replicas
3. **Abstraction**: Decouples service consumers from service providers
4. **High Availability**: Continues routing traffic even when individual Pods fail
5. **External Access**: Provides mechanisms to expose applications outside the cluster

**How it works internally?**

Services work through a combination of:

1. **Label Selectors**: Services use label selectors to identify which Pods belong to them
2. **Endpoints**: Kubernetes automatically creates and maintains an Endpoints object that lists all Pod IPs matching the selector
3. **kube-proxy**: Runs on every node and programs iptables/IPVS rules to route traffic to Pod IPs
4. **DNS**: CoreDNS provides DNS resolution for Service names
5. **Virtual IP**: Each Service gets a stable virtual IP (ClusterIP) that never changes

When a request is made to a Service:
1. Client resolves Service DNS name to ClusterIP
2. Request is sent to the ClusterIP
3. kube-proxy intercepts the request using iptables/IPVS rules
4. Traffic is forwarded to one of the backend Pod IPs
5. Response flows back through the same path

### Architecture / Internal Working

**Step-by-step flow:**

1. **Service Creation**:
   - User submits Service manifest to API Server
   - API Server validates and stores Service in etcd
   - Service is assigned a ClusterIP from the service CIDR range
   - Endpoints controller watches for Pods matching the Service selector

2. **Endpoint Discovery**:
   - Endpoints controller continuously monitors Pods
   - When Pods matching the selector are found, their IPs are added to the Endpoints object
   - When Pods are deleted or become unhealthy, their IPs are removed
   - Endpoints object is updated in real-time

3. **kube-proxy Configuration**:
   - kube-proxy watches for Service and Endpoints changes
   - Programs iptables/IPVS rules on each node
   - Creates rules to DNAT (Destination NAT) ClusterIP to Pod IPs
   - Implements load balancing logic (round-robin by default)

4. **DNS Registration**:
   - CoreDNS watches for new Services
   - Creates DNS A records: `<service-name>.<namespace>.svc.cluster.local`
   - Creates DNS SRV records for named ports
   - Updates DNS records when Services change

5. **Traffic Routing**:
   - Client makes request to Service DNS name or ClusterIP
   - Request hits iptables/IPVS rules on the node
   - Traffic is load-balanced to one of the backend Pods
   - Connection is tracked for session affinity (if configured)

**Service Types:**

**1. ClusterIP (Default)**
- Creates a virtual IP accessible only within the cluster
- Used for internal service-to-service communication
- Most common Service type
- No external access

**2. NodePort**
- Exposes Service on a static port on each node's IP
- Automatically creates ClusterIP Service
- Accessible from outside cluster via `<NodeIP>:<NodePort>`
- Port range: 30000-32767 (configurable)
- Not recommended for production external access

**3. LoadBalancer**
- Creates an external load balancer (cloud provider specific)
- Automatically creates NodePort and ClusterIP Services
- Provides external IP address for accessing the Service
- Requires cloud provider support (AWS ELB, GCP Load Balancer, Azure Load Balancer)
- Most expensive but most robust external access method

**Components Involved:**

- **API Server**: Manages Service lifecycle
- **Endpoints Controller**: Maintains list of Pod IPs
- **kube-proxy**: Implements Service networking on each node
- **CoreDNS**: Provides DNS resolution for Services
- **Cloud Controller Manager**: Provisions external load balancers (for LoadBalancer type)

### YAML Definition (MANDATORY)

**ClusterIP Service:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: default
  labels:
    app: nginx
  annotations:
    description: "Internal nginx service"
spec:
  # Service type (ClusterIP is default)
  type: ClusterIP
  
  # Pod selector - Service routes traffic to Pods with these labels
  selector:
    app: nginx
    tier: frontend
  
  # Ports configuration
  ports:
  - name: http
    protocol: TCP
    port: 80          # Port exposed by the Service
    targetPort: 8080  # Port on the Pod (can be port number or name)
  - name: https
    protocol: TCP
    port: 443
    targetPort: https # References named port in Pod
  
  # Session affinity (optional)
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800  # 3 hours
  
  # IP family policy
  ipFamilyPolicy: SingleStack
  ipFamilies:
  - IPv4
```

**NodePort Service:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
  namespace: default
  labels:
    app: nginx
spec:
  type: NodePort
  
  selector:
    app: nginx
  
  ports:
  - name: http
    protocol: TCP
    port: 80          # ClusterIP port
    targetPort: 8080  # Pod port
    nodePort: 30080   # External port on nodes (optional, auto-assigned if not specified)
  
  # External traffic policy
  externalTrafficPolicy: Local  # Preserves source IP, but may cause uneven load distribution
  # externalTrafficPolicy: Cluster  # Default, better load balancing but loses source IP
```

**LoadBalancer Service:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-loadbalancer
  namespace: default
  labels:
    app: nginx
  annotations:
    # Cloud provider specific annotations
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"  # AWS Network Load Balancer
    service.beta.kubernetes.io/aws-load-balancer-internal: "false"  # Public LB
    service.beta.kubernetes.io/azure-load-balancer-internal: "false"
spec:
  type: LoadBalancer
  
  selector:
    app: nginx
  
  ports:
  - name: http
    protocol: TCP
    port: 80
    targetPort: 8080
  - name: https
    protocol: TCP
    port: 443
    targetPort: 8443
  
  # Load balancer source ranges (IP whitelist)
  loadBalancerSourceRanges:
  - "10.0.0.0/8"
  - "172.16.0.0/12"
  
  # External traffic policy
  externalTrafficPolicy: Local
  
  # Health check node port (when externalTrafficPolicy: Local)
  healthCheckNodePort: 32000
```

**Headless Service (for StatefulSets):**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-headless
  namespace: default
spec:
  clusterIP: None  # Makes it headless - no ClusterIP assigned
  
  selector:
    app: nginx
  
  ports:
  - name: http
    protocol: TCP
    port: 80
    targetPort: 8080
  
  # Publish not-ready addresses (useful for StatefulSets)
  publishNotReadyAddresses: true
```

**Field Explanations:**

- **type**: Service type (ClusterIP, NodePort, LoadBalancer, ExternalName)
- **selector**: Labels used to select backend Pods
- **ports.port**: Port exposed by the Service
- **ports.targetPort**: Port on the Pod where traffic is sent
- **ports.nodePort**: Static port on each node (NodePort only)
- **sessionAffinity**: Sticky sessions based on ClientIP or None
- **externalTrafficPolicy**: 
  - `Cluster`: Load balances across all nodes (default)
  - `Local`: Only routes to Pods on the same node (preserves source IP)
- **loadBalancerSourceRanges**: IP CIDR ranges allowed to access LoadBalancer
- **clusterIP: None**: Creates headless Service (no load balancing, returns Pod IPs directly)

### kubectl Commands

**Creation:**

```bash
# Create Service from YAML
kubectl apply -f service.yaml

# Create ClusterIP Service imperatively
kubectl expose deployment nginx --port=80 --target-port=8080 --name=nginx-service

# Create NodePort Service
kubectl expose deployment nginx --type=NodePort --port=80 --target-port=8080 --name=nginx-nodeport

# Create LoadBalancer Service
kubectl expose deployment nginx --type=LoadBalancer --port=80 --target-port=8080 --name=nginx-lb

# Create Service with specific port
kubectl create service clusterip nginx-service --tcp=80:8080

# Dry run to see YAML
kubectl expose deployment nginx --port=80 --dry-run=client -o yaml
```

**Verification:**

```bash
# List all Services
kubectl get services
kubectl get svc  # Short form

# Get Service details
kubectl describe service nginx-service

# Get Service with endpoints
kubectl get svc nginx-service -o wide

# Get Service YAML
kubectl get svc nginx-service -o yaml

# Check Service endpoints
kubectl get endpoints nginx-service
kubectl describe endpoints nginx-service

# Get Service ClusterIP
kubectl get svc nginx-service -o jsonpath='{.spec.clusterIP}'

# Get LoadBalancer external IP
kubectl get svc nginx-loadbalancer -o jsonpath='{.status.loadBalancer.ingress[0].ip}'

# List Services with selectors
kubectl get svc --show-labels

# Watch Service status
kubectl get svc -w
```

**Testing:**

```bash
# Test ClusterIP Service from within cluster
kubectl run test-pod --image=busybox --rm -it -- wget -O- http://nginx-service

# Test using Service DNS
kubectl run test-pod --image=busybox --rm -it -- wget -O- http://nginx-service.default.svc.cluster.local

# Test NodePort Service from outside cluster
curl http://<node-ip>:30080

# Test LoadBalancer Service
curl http://<external-ip>

# Port forward Service to local machine
kubectl port-forward service/nginx-service 8080:80

# Access forwarded Service
curl http://localhost:8080
```

**Debugging:**

```bash
# Check if Service has endpoints
kubectl get endpoints nginx-service

# If no endpoints, check Pod labels
kubectl get pods --show-labels

# Verify Service selector matches Pod labels
kubectl get svc nginx-service -o jsonpath='{.spec.selector}'

# Check Service events
kubectl get events --field-selector involvedObject.name=nginx-service

# Describe Service for detailed info
kubectl describe svc nginx-service

# Check kube-proxy logs
kubectl logs -n kube-system -l k8s-app=kube-proxy

# Verify DNS resolution
kubectl run test-pod --image=busybox --rm -it -- nslookup nginx-service

# Check iptables rules (on node)
sudo iptables-save | grep nginx-service
```

**Cleanup:**

```bash
# Delete Service
kubectl delete service nginx-service

# Delete Service from YAML
kubectl delete -f service.yaml

# Delete all Services with label
kubectl delete svc -l app=nginx

# Delete Service and associated resources
kubectl delete deployment,service nginx
```

### Common Mistakes & Troubleshooting

**Common Mistakes:**

1. **Selector Mismatch**
   - Service selector doesn't match Pod labels
   - Typos in label names or values
   - Result: No endpoints, traffic doesn't reach Pods

2. **Port Configuration Errors**
   - Wrong targetPort (doesn't match container port)
   - Mixing up port and targetPort
   - Result: Connection refused errors

3. **Service Type Confusion**
   - Using ClusterIP when external access is needed
   - Using LoadBalancer without cloud provider support
   - Result: Service not accessible as expected

4. **Session Affinity Issues**
   - Not configuring sessionAffinity when needed
   - Timeout too short for long-running sessions
   - Result: Session loss, authentication failures

5. **External Traffic Policy Misunderstanding**
   - Using Local without understanding implications
   - Not considering source IP preservation needs
   - Result: Uneven load distribution or lost source IPs

**Troubleshooting Guide:**

**Issue: Service has no endpoints**

```bash
# Check endpoints
kubectl get endpoints nginx-service

# If empty, verify:
# 1. Pod labels match Service selector
kubectl get pods --show-labels
kubectl get svc nginx-service -o jsonpath='{.spec.selector}'

# 2. Pods are running and ready
kubectl get pods

# 3. Pods are in same namespace as Service
kubectl get pods -n <namespace>

# Solution: Fix label mismatch or ensure Pods are ready
```

**Issue: Cannot access Service (Connection refused)**

```bash
# 1. Verify Service exists and has endpoints
kubectl get svc nginx-service
kubectl get endpoints nginx-service

# 2. Check if Pods are listening on correct port
kubectl exec <pod-name> -- netstat -tlnp

# 3. Test from within cluster
kubectl run test --image=busybox --rm -it -- wget -O- http://nginx-service

# 4. Check targetPort matches container port
kubectl get svc nginx-service -o yaml | grep targetPort
kubectl get pod <pod-name> -o yaml | grep containerPort

# Solution: Correct targetPort in Service definition
```

**Issue: NodePort not accessible**

```bash
# 1. Verify NodePort Service exists
kubectl get svc nginx-nodeport

# 2. Get NodePort number
kubectl get svc nginx-nodeport -o jsonpath='{.spec.ports[0].nodePort}'

# 3. Check firewall rules allow NodePort range (30000-32767)
# On cloud providers, check security groups

# 4. Verify nodes are reachable
ping <node-ip>

# 5. Test from outside cluster
curl http://<node-ip>:<nodeport>

# Solution: Open firewall ports or use LoadBalancer type
```

**Issue: LoadBalancer stuck in Pending**

```bash
# Check Service status
kubectl describe svc nginx-loadbalancer

# Common causes:
# 1. Cloud provider not configured
#    - Verify cluster has cloud provider integration
#    - Check cloud controller manager logs

# 2. Insufficient cloud provider quota
#    - Check cloud provider console for limits

# 3. Invalid annotations
#    - Verify cloud-specific annotations are correct

# Solution: Configure cloud provider or use NodePort/Ingress
```

**Issue: Uneven load distribution**

```bash
# Check externalTrafficPolicy
kubectl get svc nginx-service -o jsonpath='{.spec.externalTrafficPolicy}'

# If "Local":
# - Traffic only goes to Pods on the same node
# - Can cause uneven distribution if Pods are not evenly spread

# Solution: 
# 1. Change to "Cluster" for better distribution
kubectl patch svc nginx-service -p '{"spec":{"externalTrafficPolicy":"Cluster"}}'

# 2. Or ensure Pods are evenly distributed across nodes using pod anti-affinity
```

**Issue: Session affinity not working**

```bash
# Check session affinity configuration
kubectl get svc nginx-service -o yaml | grep -A 5 sessionAffinity

# Verify:
# 1. sessionAffinity is set to ClientIP
# 2. timeoutSeconds is appropriate for your use case

# Test session affinity
for i in {1..10}; do curl http://<service-ip>; done

# Solution: Configure sessionAffinity correctly
```

### Interview Notes

**Q1: What is the difference between ClusterIP, NodePort, and LoadBalancer Services?**

A: 
- **ClusterIP**: Creates a virtual IP accessible only within the cluster. Used for internal communication between services. No external access.
- **NodePort**: Exposes the Service on a static port (30000-32767) on each node's IP. Accessible from outside the cluster via `<NodeIP>:<NodePort>`. Automatically creates a ClusterIP Service.
- **LoadBalancer**: Provisions an external load balancer (cloud provider specific) and assigns an external IP. Automatically creates NodePort and ClusterIP Services. Best for production external access but requires cloud provider support.

**Q2: How does a Service know which Pods to route traffic to?**

A: Services use label selectors to identify backend Pods. The Endpoints controller continuously watches for Pods that match the Service's selector and maintains an Endpoints object with their IP addresses. kube-proxy then uses these endpoints to configure routing rules (iptables/IPVS) on each node.

**Q3: What is the purpose of externalTrafficPolicy and what are its options?**

A: externalTrafficPolicy controls how external traffic is routed to Pods:
- **Cluster** (default): Distributes traffic across all Pods in the cluster, potentially forwarding to Pods on other nodes. Better load distribution but loses source IP.
- **Local**: Only routes to Pods on the same node that received the traffic. Preserves source IP but may cause uneven load distribution if Pods aren't evenly spread across nodes.

**Q4: What is a headless Service and when would you use it?**

A: A headless Service (clusterIP: None) doesn't perform load balancing or assign a ClusterIP. Instead, DNS queries return the IP addresses of all Pods directly. Used for:
- StatefulSets where each Pod needs a stable network identity
- Client-side load balancing
- Service discovery where clients need to know all Pod IPs
- Database clusters where clients need to connect to specific instances

---

## 3. kube-proxy & Service Traffic Flow

![kube-proxy Traffic Flow](https://cdn.glitch.global/4bf0a0a2-8f1e-4b0e-b4c6-5e5e5e5e5e5e/kube-proxy-flow.png)

### Concept Explanation (IN DETAIL)

**What is kube-proxy?**

kube-proxy is a network proxy that runs on each node in a Kubernetes cluster. It maintains network rules that allow network communication to Pods from inside or outside the cluster. It's responsible for implementing the Service abstraction by routing traffic to the appropriate backend Pods.

**Why does it exist?**

kube-proxy exists to bridge the gap between the virtual Service IPs (ClusterIPs) and the actual Pod IPs. Services provide stable endpoints, but the actual Pods behind them are dynamic and can change at any time. kube-proxy watches for changes in Services and Endpoints and updates the node's networking rules accordingly, ensuring traffic always reaches healthy Pods.

**What problem does it solve?**

kube-proxy solves several critical networking problems:

1. **Service Abstraction**: Translates virtual Service IPs to real Pod IPs
2. **Load Balancing**: Distributes traffic across multiple Pod replicas
3. **High Availability**: Automatically removes unhealthy Pods from rotation
4. **Dynamic Updates**: Adapts to Pod changes without manual intervention
5. **Session Affinity**: Maintains sticky sessions when required
6. **Network Address Translation**: Performs NAT to route traffic correctly

**How it works internally?**

kube-proxy operates in one of three modes:

**1. iptables mode (default)**:
- Creates iptables rules for each Service
- Uses DNAT (Destination NAT) to rewrite destination IPs
- Performs random load balancing
- No userspace proxy overhead
- Most common and performant for moderate scale

**2. IPVS mode**:
- Uses Linux IPVS (IP Virtual Server) for load balancing
- More efficient than iptables for large numbers of Services
- Supports multiple load balancing algorithms (round-robin, least connection, etc.)
- Better performance at scale
- Requires IPVS kernel modules

**3. userspace mode (legacy)**:
- kube-proxy acts as an actual proxy
- Copies packets between client and Pod
- Highest overhead, rarely used
- Deprecated in favor of iptables/IPVS

**Traffic Flow Process:**

1. Client sends request to Service DNS name
2. DNS resolves to Service ClusterIP
3. Packet arrives at node with destination = ClusterIP
4. iptables/IPVS rules intercept the packet
5. Destination IP is rewritten to a Pod IP (DNAT)
6. Packet is routed to the Pod
7. Pod processes request and sends response
8. Response is routed back through the node
9. Source NAT (SNAT) may be applied depending on configuration
10. Response reaches the original client

### Architecture / Internal Working

**Step-by-step flow:**

**1. Service and Endpoints Creation:**
- User creates a Service with a selector
- API Server assigns a ClusterIP from the service CIDR
- Endpoints controller identifies matching Pods
- Endpoints object is created with Pod IPs

**2. kube-proxy Watches:**
- kube-proxy on each node watches API Server for:
  - New Services
  - Service updates
  - Endpoints changes
- Uses efficient watch mechanism to minimize API calls

**3. Rule Programming (iptables mode):**

When a Service is created, kube-proxy creates several iptables chains:

```
KUBE-SERVICES (main entry point)
    ↓
KUBE-SVC-XXX (per-service chain)
    ↓
KUBE-SEP-XXX (per-endpoint chain)
    ↓
Pod IP (DNAT)
```

**Detailed iptables rules:**

```bash
# Main entry point - all traffic goes through this
-A PREROUTING -j KUBE-SERVICES

# Service chain - matches ClusterIP
-A KUBE-SERVICES -d 10.96.0.10/32 -p tcp -m tcp --dport 80 -j KUBE-SVC-NGINX

# Service chain - load balances to endpoints
-A KUBE-SVC-NGINX -m statistic --mode random --probability 0.33 -j KUBE-SEP-ENDPOINT1
-A KUBE-SVC-NGINX -m statistic --mode random --probability 0.50 -j KUBE-SEP-ENDPOINT2
-A KUBE-SVC-NGINX -j KUBE-SEP-ENDPOINT3

# Endpoint chains - DNAT to Pod IPs
-A KUBE-SEP-ENDPOINT1 -p tcp -m tcp -j DNAT --to-destination 10.244.1.5:8080
-A KUBE-SEP-ENDPOINT2 -p tcp -m tcp -j DNAT --to-destination 10.244.2.3:8080
-A KUBE-SEP-ENDPOINT3 -p tcp -m tcp -j DNAT --to-destination 10.244.3.7:8080
```

**4. Traffic Routing:**

**Scenario 1: Pod-to-Service communication (same node)**
1. Pod A sends packet to Service ClusterIP (10.96.0.10:80)
2. Packet hits KUBE-SERVICES chain in iptables
3. Matches KUBE-SVC-NGINX chain
4. Random selection chooses KUBE-SEP-ENDPOINT2
5. DNAT rewrites destination to 10.244.2.3:8080
6. Packet is routed to Pod B on the same node
7. Response follows reverse path with SNAT

**Scenario 2: Pod-to-Service communication (different nodes)**
1. Pod A on Node 1 sends packet to Service ClusterIP
2. iptables on Node 1 performs DNAT to Pod B IP (10.244.2.3)
3. Pod B is on Node 2
4. Packet is routed through the CNI network to Node 2
5. Packet arrives at Pod B
6. Response is routed back to Node 1, then to Pod A

**Scenario 3: External-to-Service (NodePort)**
1. External client sends packet to Node IP:NodePort
2. iptables DNAT rewrites destination to ClusterIP:Port
3. Second DNAT rewrites to Pod IP:TargetPort
4. Packet is routed to Pod
5. Response goes back through node
6. SNAT may be applied to preserve routing

**5. IPVS Mode Differences:**

In IPVS mode, kube-proxy:
- Creates a dummy interface (kube-ipvs0) with all Service ClusterIPs
- Uses IPVS to load balance to real servers (Pod IPs)
- Still uses iptables for some packet filtering
- Provides better performance and more load balancing algorithms

**6. Session Affinity:**

When sessionAffinity: ClientIP is set:
- iptables uses the `recent` module to track client IPs
- Subsequent requests from the same client go to the same Pod
- Timeout is configurable (default 10800 seconds)

**Components Involved:**

- **kube-proxy**: Watches Services/Endpoints and programs rules
- **iptables/IPVS**: Kernel-level packet filtering and routing
- **Netfilter**: Linux kernel framework for packet manipulation
- **Conntrack**: Connection tracking for stateful packet filtering
- **CNI Plugin**: Provides Pod networking and routing between nodes

### YAML Definition (MANDATORY)

kube-proxy is typically configured via a ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: kube-proxy
  namespace: kube-system
data:
  config.conf: |
    apiVersion: kubeproxy.config.k8s.io/v1alpha1
    kind: KubeProxyConfiguration
    
    # Proxy mode: iptables, ipvs, or userspace
    mode: "iptables"
    
    # Cluster CIDR for source IP preservation
    clusterCIDR: "10.244.0.0/16"
    
    # iptables configuration
    iptables:
      masqueradeAll: false
      masqueradeBit: 14
      minSyncPeriod: 0s
      syncPeriod: 30s
    
    # IPVS configuration (if mode: ipvs)
    ipvs:
      minSyncPeriod: 0s
      syncPeriod: 30s
      scheduler: "rr"  # round-robin, lc (least connection), dh, sh, sed, nq
      strictARP: false
      tcpTimeout: 0s
      tcpFinTimeout: 0s
      udpTimeout: 0s
    
    # Connection tracking
    conntrack:
      maxPerCore: 32768
      min: 131072
      tcpCloseWaitTimeout: 1h0m0s
      tcpEstablishedTimeout: 24h0m0s
    
    # Metrics and monitoring
    metricsBindAddress: "0.0.0.0:10249"
    
    # Feature gates
    featureGates:
      EndpointSliceProxying: true
    
    # Node port address
    nodePortAddresses: []
    
    # Health check
    healthzBindAddress: "0.0.0.0:10256"
```

**DaemonSet for kube-proxy:**

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: kube-proxy
  namespace: kube-system
  labels:
    k8s-app: kube-proxy
spec:
  selector:
    matchLabels:
      k8s-app: kube-proxy
  template:
    metadata:
      labels:
        k8s-app: kube-proxy
    spec:
      hostNetwork: true  # Uses host network namespace
      priorityClassName: system-node-critical
      
      containers:
      - name: kube-proxy
        image: k8s.gcr.io/kube-proxy:v1.24.0
        command:
        - /usr/local/bin/kube-proxy
        - --config=/var/lib/kube-proxy/config.conf
        - --hostname-override=$(NODE_NAME)
        
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        
        securityContext:
          privileged: true  # Needs to modify iptables
        
        volumeMounts:
        - name: kube-proxy
          mountPath: /var/lib/kube-proxy
        - name: xtables-lock
          mountPath: /run/xtables.lock
        - name: lib-modules
          mountPath: /lib/modules
          readOnly: true
      
      volumes:
      - name: kube-proxy
        configMap:
          name: kube-proxy
      - name: xtables-lock
        hostPath:
          path: /run/xtables.lock
          type: FileOrCreate
      - name: lib-modules
        hostPath:
          path: /lib/modules
      
      tolerations:
      - operator: Exists  # Runs on all nodes including master
```

**Field Explanations:**

- **mode**: Proxy mode (iptables, ipvs, userspace)
- **clusterCIDR**: Pod network CIDR for source IP preservation
- **iptables.syncPeriod**: How often to sync iptables rules
- **ipvs.scheduler**: Load balancing algorithm for IPVS mode
- **conntrack.maxPerCore**: Maximum connection tracking entries per CPU core
- **metricsBindAddress**: Address for exposing metrics
- **healthzBindAddress**: Address for health check endpoint
- **hostNetwork: true**: kube-proxy must use host network to access iptables

### kubectl Commands

**Verification:**

```bash
# Check kube-proxy pods
kubectl get pods -n kube-system -l k8s-app=kube-proxy

# Check kube-proxy logs
kubectl logs -n kube-system -l k8s-app=kube-proxy

# Check kube-proxy configuration
kubectl get configmap kube-proxy -n kube-system -o yaml

# Check kube-proxy mode
kubectl logs -n kube-system -l k8s-app=kube-proxy | grep "Using"

# Check kube-proxy metrics
kubectl get --raw /api/v1/nodes/<node-name>/proxy/metrics

# Verify kube-proxy is running on all nodes
kubectl get pods -n kube-system -l k8s-app=kube-proxy -o wide
```

**Debugging:**

```bash
# Check iptables rules (on node)
sudo iptables-save | grep KUBE

# List all Service chains
sudo iptables-save | grep KUBE-SVC

# List all endpoint chains
sudo iptables-save | grep KUBE-SEP

# Check specific Service rules
sudo iptables-save | grep <service-name>

# Check IPVS configuration (if using IPVS mode)
sudo ipvsadm -Ln

# Check connection tracking
sudo conntrack -L | grep <service-ip>

# Test Service connectivity
kubectl run test-pod --image=busybox --rm -it -- wget -O- http://<service-ip>

# Check kube-proxy health
curl http://<node-ip>:10256/healthz

# Restart kube-proxy
kubectl delete pod -n kube-system -l k8s-app=kube-proxy
```

**Configuration Changes:**

```bash
# Edit kube-proxy ConfigMap
kubectl edit configmap kube-proxy -n kube-system

# Restart kube-proxy to apply changes
kubectl delete pod -n kube-system -l k8s-app=kube-proxy

# Change to IPVS mode
kubectl patch configmap kube-proxy -n kube-system --type merge -p '{"data":{"config.conf":"mode: ipvs"}}'

# Verify mode change
kubectl logs -n kube-system -l k8s-app=kube-proxy | grep "Using"
```

### Common Mistakes & Troubleshooting

**Common Mistakes:**

1. **Not Understanding Proxy Modes**
   - Using iptables mode with thousands of Services (performance issues)
   - Not installing IPVS kernel modules when using IPVS mode
   - Result: Poor performance or kube-proxy crashes

2. **Firewall Conflicts**
   - Other firewall rules interfering with kube-proxy rules
   - iptables rules being overwritten by other tools
   - Result: Service traffic not reaching Pods

3. **Connection Tracking Limits**
   - Not tuning conntrack limits for high-traffic clusters
   - Result: Connection drops, "nf_conntrack: table full" errors

4. **Source IP Preservation Issues**
   - Not understanding externalTrafficPolicy implications
   - Not configuring masqueradeAll correctly
   - Result: Lost source IPs or routing problems

5. **Node Network Configuration**
   - Incorrect clusterCIDR configuration
   - Missing routes between nodes
   - Result: Cross-node Pod communication failures

**Troubleshooting Guide:**

**Issue: Service not accessible**

```bash
# 1. Verify kube-proxy is running
kubectl get pods -n kube-system -l k8s-app=kube-proxy

# 2. Check kube-proxy logs for errors
kubectl logs -n kube-system -l k8s-app=kube-proxy

# 3. Verify iptables rules exist for the Service
sudo iptables-save | grep <service-name>

# 4. Check if Service has endpoints
kubectl get endpoints <service-name>

# 5. Test from within cluster
kubectl run test --image=busybox --rm -it -- wget -O- http://<service-ip>

# Solution: Restart kube-proxy or check Service configuration
kubectl delete pod -n kube-system -l k8s-app=kube-proxy
```

**Issue: High latency or connection timeouts**

```bash
# 1. Check connection tracking table
sudo conntrack -L | wc -l
sudo sysctl net.netfilter.nf_conntrack_max

# 2. Check for "table full" errors
dmesg | grep "nf_conntrack: table full"

# 3. Increase conntrack limits
sudo sysctl -w net.netfilter.nf_conntrack_max=1000000
sudo sysctl -w net.netfilter.nf_conntrack_buckets=250000

# 4. Make permanent in /etc/sysctl.conf
echo "net.netfilter.nf_conntrack_max=1000000" >> /etc/sysctl.conf
echo "net.netfilter.nf_conntrack_buckets=250000" >> /etc/sysctl.conf

# 5. Consider switching to IPVS mode for better performance
```

**Issue: Uneven load distribution**

```bash
# 1. Check iptables probability distribution
sudo iptables-save | grep <service-name> | grep probability

# 2. Verify all endpoints are healthy
kubectl get endpoints <service-name>

# 3. Check if externalTrafficPolicy is set to Local
kubectl get svc <service-name> -o jsonpath='{.spec.externalTrafficPolicy}'

# If Local, Pods must be evenly distributed across nodes
# Solution: Use Cluster policy or spread Pods with anti-affinity
```

**Issue: Source IP is lost**

```bash
# 1. Check externalTrafficPolicy
kubectl get svc <service-name> -o jsonpath='{.spec.externalTrafficPolicy}'

# 2. If Cluster, source IP will be lost due to SNAT
# Solution: Change to Local to preserve source IP
kubectl patch svc <service-name> -p '{"spec":{"externalTrafficPolicy":"Local"}}'

# 3. Verify masqueradeAll setting in kube-proxy config
kubectl get configmap kube-proxy -n kube-system -o yaml | grep masqueradeAll

# 4. If masqueradeAll is true, all traffic is SNATed
# Solution: Set to false if source IP preservation is needed
```

**Issue: kube-proxy not updating rules**

```bash
# 1. Check kube-proxy logs
kubectl logs -n kube-system -l k8s-app=kube-proxy

# 2. Verify API Server connectivity
kubectl logs -n kube-system -l k8s-app=kube-proxy | grep "connection refused"

# 3. Check if iptables lock is held
sudo lsof /run/xtables.lock

# 4. Restart kube-proxy
kubectl delete pod -n kube-system -l k8s-app=kube-proxy

# 5. Verify rules are updated
sudo iptables-save | grep <service-name>
```

**Issue: IPVS mode not working**

```bash
# 1. Check if IPVS kernel modules are loaded
lsmod | grep ip_vs

# 2. Load required modules
sudo modprobe ip_vs
sudo modprobe ip_vs_rr
sudo modprobe ip_vs_wrr
sudo modprobe ip_vs_sh
sudo modprobe nf_conntrack

# 3. Install ipvsadm tool
sudo apt-get install ipvsadm  # Ubuntu/Debian
sudo yum install ipvsadm       # CentOS/RHEL

# 4. Verify IPVS configuration
sudo ipvsadm -Ln

# 5. Check kube-proxy mode
kubectl logs -n kube-system -l k8s-app=kube-proxy | grep "Using"
```

### Interview Notes

**Q1: How does kube-proxy implement Service load balancing?**

A: kube-proxy implements load balancing using either iptables or IPVS. In iptables mode (default), it creates iptables rules that use random probability to distribute traffic across backend Pods. For example, with 3 Pods, it creates rules with probabilities 33%, 50%, and 100% for the remaining traffic. In IPVS mode, it uses the Linux IPVS module which provides more efficient load balancing with multiple algorithms (round-robin, least connection, etc.) and better performance at scale.

**Q2: What is the difference between iptables and IPVS modes in kube-proxy?**

A: 
- **iptables mode**: Uses iptables rules for packet filtering and NAT. Random load balancing. Good for moderate scale (up to ~5000 Services). Higher CPU overhead with many Services.
- **IPVS mode**: Uses Linux IPVS (IP Virtual Server) for load balancing. More efficient with better performance at scale. Supports multiple load balancing algorithms (rr, lc, dh, sh, sed, nq). Better for large clusters with thousands of Services. Requires IPVS kernel modules.

**Q3: How does session affinity work in Kubernetes Services?**

A: Session affinity (sticky sessions) is implemented using the iptables `recent` module when sessionAffinity is set to ClientIP. kube-proxy creates rules that track client IP addresses and ensure subsequent requests from the same client go to the same backend Pod. The affinity timeout is configurable (default 10800 seconds / 3 hours). This is useful for applications that maintain session state but doesn't work across Pod restarts.

**Q4: What happens to in-flight connections when a Pod is deleted?**

A: When a Pod is deleted:
1. Pod is removed from Service endpoints immediately
2. kube-proxy updates iptables/IPVS rules to stop sending new traffic to that Pod
3. Existing connections (in-flight) continue until they complete or timeout
4. The Pod enters "Terminating" state and receives SIGTERM
5. PreStop hooks run (if defined)
6. After grace period (default 30s), SIGKILL is sent
7. Connection tracking entries eventually expire

To handle this gracefully, applications should implement proper shutdown procedures and use readiness probes to signal when they're no longer accepting new connections.

---

## 4. Deployments

![Deployment Architecture](https://cdn.glitch.global/4bf0a0a2-8f1e-4b0e-b4c6-5e5e5e5e5e5e/deployment-replicaset-pod.png)

### Concept Explanation (IN DETAIL)

**What is a Deployment?**

A Deployment is a higher-level Kubernetes resource that provides declarative updates for Pods and ReplicaSets. It's the most common way to run stateless applications in Kubernetes. A Deployment manages ReplicaSets, which in turn manage Pods, providing features like rolling updates, rollbacks, scaling, and self-healing.

**Why does it exist?**

Deployments exist to simplify application lifecycle management. Before Deployments, users had to manually manage ReplicaSets and handle updates carefully. Deployments automate this process, making it easy to:
- Deploy new versions of applications
- Roll back to previous versions if issues occur
- Scale applications up or down
- Ensure desired number of replicas are always running
- Perform zero-downtime updates

**What problem does it solve?**

Deployments solve several critical operational problems:

1. **Declarative Updates**: Describe desired state, Kubernetes handles the transition
2. **Rolling Updates**: Update applications without downtime
3. **Rollback Capability**: Quickly revert to previous versions if issues occur
4. **Self-Healing**: Automatically replaces failed Pods
5. **Scaling**: Easily adjust number of replicas
6. **Version History**: Maintains revision history for auditing and rollbacks
7. **Progressive Rollout**: Control update speed and pause/resume updates

**How it works internally?**

Deployments work through a controller pattern:

1. **Deployment Controller**: Watches for Deployment objects and manages ReplicaSets
2. **ReplicaSet Controller**: Ensures correct number of Pod replicas are running
3. **Scheduler**: Places Pods on appropriate nodes
4. **Kubelet**: Runs Pods on nodes

When you create or update a Deployment:
1. Deployment controller creates/updates a ReplicaSet with the new Pod template
2. ReplicaSet controller creates new Pods based on the template
3. During updates, a new ReplicaSet is created while the old one is scaled down
4. The process continues until all Pods are updated (rolling update)
5. Old ReplicaSets are kept for rollback purposes (configurable retention)

### Architecture / Internal Working

**Step-by-step flow:**

**1. Deployment Creation:**

```
User creates Deployment
    ↓
API Server validates and stores in etcd
    ↓
Deployment Controller watches for new Deployments
    ↓
Creates ReplicaSet with Pod template
    ↓
ReplicaSet Controller creates Pods
    ↓
Scheduler assigns Pods to nodes
    ↓
Kubelet starts containers
```

**2. Rolling Update Process:**

```
User updates Deployment (new image version)
    ↓
Deployment Controller detects change
    ↓
Creates new ReplicaSet with updated template
    ↓
Scales up new ReplicaSet (creates new Pods)
    ↓
Waits for new Pods to be ready
    ↓
Scales down old ReplicaSet (deletes old Pods)
    ↓
Repeats until all Pods are updated
    ↓
Marks update as complete
```

**Update Strategy Details:**

**RollingUpdate (default):**
- Creates new Pods before deleting old ones
- Controlled by maxSurge and maxUnavailable
- **maxSurge**: Maximum number of Pods above desired count during update
  - Example: replicas=10, maxSurge=2 → can have up to 12 Pods during update
- **maxUnavailable**: Maximum number of Pods that can be unavailable during update
  - Example: replicas=10, maxUnavailable=1 → at least 9 Pods must be available

**Recreate:**
- Deletes all old Pods before creating new ones
- Causes downtime but ensures no mixed versions
- Useful for applications that can't run multiple versions simultaneously

**3. Rollback Process:**

```
User triggers rollback
    ↓
Deployment Controller identifies previous ReplicaSet
    ↓
Scales up previous ReplicaSet
    ↓
Scales down current ReplicaSet
    ↓
Restores to previous state
```

**4. Scaling Process:**

```
User changes replicas count
    ↓
Deployment Controller updates ReplicaSet
    ↓
ReplicaSet Controller adjusts Pod count
    ↓
Scale up: Creates new Pods
Scale down: Deletes excess Pods
```

**Components Involved:**

- **Deployment Controller**: Manages Deployment lifecycle and ReplicaSets
- **ReplicaSet Controller**: Ensures desired number of Pods are running
- **API Server**: Stores Deployment state in etcd
- **Scheduler**: Assigns new Pods to nodes
- **Kubelet**: Manages Pod lifecycle on nodes

**Deployment States:**

- **Progressing**: Update is in progress
- **Complete**: All replicas updated successfully
- **Failed**: Update failed (e.g., image pull error)

### YAML Definition (MANDATORY)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: default
  labels:
    app: nginx
    environment: production
  annotations:
    kubernetes.io/change-cause: "Update to nginx 1.21.6"
spec:
  # Number of desired Pods
  replicas: 3
  
  # Selector to identify Pods managed by this Deployment
  selector:
    matchLabels:
      app: nginx
  
  # Update strategy
  strategy:
    type: RollingUpdate  # or Recreate
    rollingUpdate:
      maxSurge: 1        # Max Pods above desired during update (can be number or percentage)
      maxUnavailable: 0  # Max Pods unavailable during update (can be number or percentage)
  
  # Minimum time for Pod to be ready before considering it available
  minReadySeconds: 10
  
  # Number of old ReplicaSets to retain for rollback
  revisionHistoryLimit: 10
  
  # Seconds before Deployment is considered failed
  progressDeadlineSeconds: 600
  
  # Pause rollout (useful for canary deployments)
  paused: false
  
  # Pod template
  template:
    metadata:
      labels:
        app: nginx
        version: "1.21.6"
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9113"
    spec:
      containers:
      - name: nginx
        image: nginx:1.21.6
        imagePullPolicy: IfNotPresent  # Always, Never, or IfNotPresent
        
        ports:
        - containerPort: 80
          name: http
          protocol: TCP
        
        # Resource management
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        
        # Environment variables
        env:
        - name: ENVIRONMENT
          value: "production"
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: POD_IP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP
        
        # Volume mounts
        volumeMounts:
        - name: nginx-config
          mountPath: /etc/nginx/nginx.conf
          subPath: nginx.conf
        - name: cache
          mountPath: /var/cache/nginx
        
        # Liveness probe - restart if fails
        livenessProbe:
          httpGet:
            path: /healthz
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          successThreshold: 1
          failureThreshold: 3
        
        # Readiness probe - remove from service if fails
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 3
          successThreshold: 1
          failureThreshold: 3
        
        # Lifecycle hooks
        lifecycle:
          postStart:
            exec:
              command: ["/bin/sh", "-c", "echo 'Container started' > /tmp/started"]
          preStop:
            exec:
              command: ["/bin/sh", "-c", "nginx -s quit; while killall -0 nginx; do sleep 1; done"]
      
      # Init containers
      initContainers:
      - name: init-config
        image: busybox:1.35
        command: ['sh', '-c', 'echo "Initializing configuration..." && sleep 5']
      
      # Volumes
      volumes:
      - name: nginx-config
        configMap:
          name: nginx-config
      - name: cache
        emptyDir: {}
      
      # Scheduling constraints
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - nginx
              topologyKey: kubernetes.io/hostname
      
      # Node selection
      nodeSelector:
        disktype: ssd
      
      # Tolerations
      tolerations:
      - key: "key1"
        operator: "Equal"
        value: "value1"
        effect: "NoSchedule"
      
      # Security context
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 2000
      
      # Restart policy
      restartPolicy: Always
      
      # Service account
      serviceAccountName: default
      
      # DNS policy
      dnsPolicy: ClusterFirst
      
      # Termination grace period
      terminationGracePeriodSeconds: 30
```

**Field Explanations:**

- **replicas**: Desired number of Pod replicas
- **selector.matchLabels**: Labels used to identify Pods managed by this Deployment
- **strategy.type**: Update strategy (RollingUpdate or Recreate)
- **maxSurge**: Maximum number of Pods above desired count during update
- **maxUnavailable**: Maximum number of Pods that can be unavailable during update
- **minReadySeconds**: Minimum time for Pod to be ready before considering it available
- **revisionHistoryLimit**: Number of old ReplicaSets to retain for rollback
- **progressDeadlineSeconds**: Time before Deployment is considered failed
- **template**: Pod template specification (same as Pod spec)
- **annotations.kubernetes.io/change-cause**: Records reason for change (shows in rollout history)

### kubectl Commands

**Creation:**

```bash
# Create Deployment from YAML
kubectl apply -f deployment.yaml

# Create Deployment imperatively
kubectl create deployment nginx --image=nginx:1.21.6 --replicas=3

# Create with port exposure
kubectl create deployment nginx --image=nginx --port=80

# Create with resource limits
kubectl create deployment nginx --image=nginx --replicas=3 \
  --requests='cpu=100m,memory=128Mi' --limits='cpu=200m,memory=256Mi'

# Dry run to see YAML
kubectl create deployment nginx --image=nginx --replicas=3 --dry-run=client -o yaml
```

**Verification:**

```bash
# List all Deployments
kubectl get deployments
kubectl get deploy  # Short form

# Get Deployment details
kubectl describe deployment nginx-deployment

# Get Deployment with ReplicaSets and Pods
kubectl get deployment,replicaset,pod -l app=nginx

# Get Deployment status
kubectl rollout status deployment/nginx-deployment

# Get Deployment YAML
kubectl get deployment nginx-deployment -o yaml

# Watch Deployment status
kubectl get deployment nginx-deployment -w

# Get Deployment events
kubectl get events --field-selector involvedObject.name=nginx-deployment

# Check Deployment conditions
kubectl get deployment nginx-deployment -o jsonpath='{.status.conditions[*].type}'
```

**Scaling:**

```bash
# Scale Deployment
kubectl scale deployment nginx-deployment --replicas=5

# Scale with timeout
kubectl scale deployment nginx-deployment --replicas=5 --timeout=60s

# Autoscale (creates HPA)
kubectl autoscale deployment nginx-deployment --min=3 --max=10 --cpu-percent=80

# Check scaling status
kubectl get deployment nginx-deployment
kubectl get hpa
```

**Updates:**

```bash
# Update image
kubectl set image deployment/nginx-deployment nginx=nginx:1.22.0

# Update with record (adds to rollout history)
kubectl set image deployment/nginx-deployment nginx=nginx:1.22.0 --record

# Update multiple containers
kubectl set image deployment/nginx-deployment nginx=nginx:1.22.0 sidecar=sidecar:2.0

# Update resources
kubectl set resources deployment nginx-deployment -c=nginx --limits=cpu=200m,memory=512Mi

# Edit Deployment directly
kubectl edit deployment nginx-deployment

# Patch Deployment
kubectl patch deployment nginx-deployment -p '{"spec":{"replicas":5}}'

# Replace Deployment
kubectl replace -f deployment.yaml

# Apply changes from file
kubectl apply -f deployment.yaml
```

**Rollout Management:**

```bash
# Check rollout status
kubectl rollout status deployment/nginx-deployment

# View rollout history
kubectl rollout history deployment/nginx-deployment

# View specific revision
kubectl rollout history deployment/nginx-deployment --revision=2

# Pause rollout (useful for canary deployments)
kubectl rollout pause deployment/nginx-deployment

# Resume rollout
kubectl rollout resume deployment/nginx-deployment

# Rollback to previous version
kubectl rollout undo deployment/nginx-deployment

# Rollback to specific revision
kubectl rollout undo deployment/nginx-deployment --to-revision=2

# Restart Deployment (recreates all Pods)
kubectl rollout restart deployment/nginx-deployment
```

**Debugging:**

```bash
# Get Deployment logs
kubectl logs deployment/nginx-deployment

# Get logs from specific container
kubectl logs deployment/nginx-deployment -c nginx

# Follow logs
kubectl logs -f deployment/nginx-deployment

# Get logs from previous instance
kubectl logs deployment/nginx-deployment --previous

# Execute command in Deployment Pod
kubectl exec deployment/nginx-deployment -- ls /usr/share/nginx/html

# Interactive shell
kubectl exec -it deployment/nginx-deployment -- /bin/bash

# Port forward
kubectl port-forward deployment/nginx-deployment 8080:80

# Check resource usage
kubectl top deployment nginx-deployment
kubectl top pods -l app=nginx

# Get Pod IPs
kubectl get pods -l app=nginx -o wide
```

**Cleanup:**

```bash
# Delete Deployment (also deletes ReplicaSets and Pods)
kubectl delete deployment nginx-deployment

# Delete from file
kubectl delete -f deployment.yaml

# Delete with cascade options
kubectl delete deployment nginx-deployment --cascade=orphan  # Keeps Pods
kubectl delete deployment nginx-deployment --cascade=background  # Default
kubectl delete deployment nginx-deployment --cascade=foreground  # Waits for Pods

# Force delete
kubectl delete deployment nginx-deployment --force --grace-period=0

# Delete all Deployments with label
kubectl delete deployments -l app=nginx
```

### Common Mistakes & Troubleshooting

**Common Mistakes:**

1. **Selector Mismatch**
   - Deployment selector doesn't match Pod template labels
   - Result: Deployment can't manage Pods, stuck in progressing state

2. **Image Pull Errors**
   - Wrong image name or tag
   - Private registry without imagePullSecrets
   - Result: Pods stuck in ImagePullBackOff

3. **Resource Constraints**
   - Insufficient cluster resources for desired replicas
   - Requests too high, no nodes can accommodate Pods
   - Result: Pods stuck in Pending state

4. **Readiness Probe Failures**
   - Probe configuration incorrect or too aggressive
   - Application takes longer to start than probe allows
   - Result: Pods never become ready, rollout stuck

5. **Update Strategy Issues**
   - maxUnavailable=0 and maxSurge=0 (impossible to update)
   - maxUnavailable too high (causes service disruption)
   - Result: Update fails or causes downtime

**Troubleshooting Guide:**

**Issue: Deployment stuck in Progressing state**

```bash
# Check Deployment status
kubectl rollout status deployment/nginx-deployment

# Check Deployment conditions
kubectl describe deployment nginx-deployment

# Check ReplicaSets
kubectl get rs -l app=nginx

# Check Pod status
kubectl get pods -l app=nginx

# Common causes:
# 1. Image pull errors
kubectl describe pod <pod-name> | grep -A 10 "Events"

# 2. Insufficient resources
kubectl describe nodes | grep -A 5 "Allocated resources"

# 3. Readiness probe failures
kubectl logs <pod-name>
kubectl describe pod <pod-name> | grep -A 10 "Readiness"

# Solution: Fix the underlying issue and Deployment will progress
```

**Issue: Pods not updating to new version**

```bash
# Check if rollout is paused
kubectl get deployment nginx-deployment -o jsonpath='{.spec.paused}'

# Resume if paused
kubectl rollout resume deployment/nginx-deployment

# Check rollout status
kubectl rollout status deployment/nginx-deployment

# Verify image version in Deployment
kubectl get deployment nginx-deployment -o jsonpath='{.spec.template.spec.containers[0].image}'

# Verify image version in running Pods
kubectl get pods -l app=nginx -o jsonpath='{.items[*].spec.containers[0].image}'

# If images don't match, check for errors
kubectl describe deployment nginx-deployment
```

**Issue: Rollback not working**

```bash
# Check rollout history
kubectl rollout history deployment/nginx-deployment

# If history is empty, check revisionHistoryLimit
kubectl get deployment nginx-deployment -o jsonpath='{.spec.revisionHistoryLimit}'

# If 0, old ReplicaSets are deleted immediately
# Solution: Set revisionHistoryLimit to retain history
kubectl patch deployment nginx-deployment -p '{"spec":{"revisionHistoryLimit":10}}'

# Verify old ReplicaSets exist
kubectl get rs -l app=nginx

# Rollback to specific revision
kubectl rollout undo deployment/nginx-deployment --to-revision=<number>
```

**Issue: Uneven Pod distribution across nodes**

```bash
# Check Pod distribution
kubectl get pods -l app=nginx -o wide

# Check if podAntiAffinity is configured
kubectl get deployment nginx-deployment -o yaml | grep -A 20 "affinity"

# Add pod anti-affinity to spread Pods
kubectl patch deployment nginx-deployment --type=json -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/affinity",
    "value": {
      "podAntiAffinity": {
        "preferredDuringSchedulingIgnoredDuringExecution": [{
          "weight": 100,
          "podAffinityTerm": {
            "labelSelector": {
              "matchExpressions": [{
                "key": "app",
                "operator": "In",
                "values": ["nginx"]
              }]
            },
            "topologyKey": "kubernetes.io/hostname"
          }
        }]
      }
    }
  }
]'
```

**Issue: High memory usage or OOMKilled**

```bash
# Check resource usage
kubectl top pods -l app=nginx

# Check for OOMKilled Pods
kubectl get pods -l app=nginx -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.containerStatuses[0].lastState.terminated.reason}{"\n"}{end}'

# Check resource limits
kubectl get deployment nginx-deployment -o jsonpath='{.spec.template.spec.containers[0].resources}'

# Solution: Increase memory limits
kubectl set resources deployment nginx-deployment -c=nginx --limits=memory=512Mi

# Or optimize application memory usage
```

**Issue: Deployment update causing downtime**

```bash
# Check update strategy
kubectl get deployment nginx-deployment -o jsonpath='{.spec.strategy}'

# If Recreate, change to RollingUpdate
kubectl patch deployment nginx-deployment -p '{"spec":{"strategy":{"type":"RollingUpdate"}}}'

# Configure maxUnavailable and maxSurge
kubectl patch deployment nginx-deployment -p '{
  "spec": {
    "strategy": {
      "rollingUpdate": {
        "maxSurge": 1,
        "maxUnavailable": 0
      }
    }
  }
}'

# Ensure readiness probes are configured
kubectl get deployment nginx-deployment -o yaml | grep -A 10 "readinessProbe"
```

### Interview Notes

**Q1: What is the difference between a Deployment and a ReplicaSet?**

A: A ReplicaSet ensures a specified number of Pod replicas are running at any time, but it doesn't provide update or rollback capabilities. A Deployment is a higher-level abstraction that manages ReplicaSets and provides declarative updates, rolling updates, rollbacks, and version history. In practice, you should always use Deployments instead of directly creating ReplicaSets.

**Q2: How does a rolling update work in Kubernetes?**

A: During a rolling update:
1. Deployment creates a new ReplicaSet with the updated Pod template
2. New ReplicaSet is scaled up gradually (controlled by maxSurge)
3. Old ReplicaSet is scaled down gradually (controlled by maxUnavailable)
4. New Pods must pass readiness probes before old Pods are terminated
5. Process continues until all Pods are updated
6. Old ReplicaSet is retained for rollback (controlled by revisionHistoryLimit)
This ensures zero-downtime updates by always maintaining minimum available Pods.

**Q3: What is the purpose of maxSurge and maxUnavailable in Deployment strategy?**

A: 
- **maxSurge**: Maximum number of Pods that can exist above the desired replica count during an update. For example, with replicas=10 and maxSurge=2, up to 12 Pods can exist during the update. This allows faster updates but uses more resources temporarily.
- **maxUnavailable**: Maximum number of Pods that can be unavailable during an update. For example, with replicas=10 and maxUnavailable=1, at least 9 Pods must be available at all times. This controls the update speed and ensures service availability.
Both can be specified as absolute numbers or percentages.

**Q4: How do you rollback a Deployment to a previous version?**

A: Use `kubectl rollout undo deployment/<name>` to rollback to the previous version, or `kubectl rollout undo deployment/<name> --to-revision=<number>` to rollback to a specific revision. Kubernetes maintains a history of ReplicaSets (controlled by revisionHistoryLimit) that allows rollbacks. You can view the history with `kubectl rollout history deployment/<name>`. The rollback process is essentially a reverse rolling update, scaling up the old ReplicaSet and scaling down the current one.

---

## 5. ReplicaSets

### Concept Explanation (IN DETAIL)

**What is a ReplicaSet?**

A ReplicaSet is a Kubernetes controller that ensures a specified number of Pod replicas are running at any given time. It's the next-generation replacement for ReplicationControllers, providing more expressive Pod selectors. ReplicaSets are typically managed by Deployments and are rarely created directly by users.

**Why does it exist?**

ReplicaSets exist to provide high availability and scalability for applications. They solve the problem of maintaining a stable set of replica Pods running at any given time. If a Pod fails, crashes, or is deleted, the ReplicaSet automatically creates a replacement to maintain the desired count.

**What problem does it solve?**

ReplicaSets solve several critical problems:

1. **High Availability**: Ensures desired number of Pods are always running
2. **Self-Healing**: Automatically replaces failed Pods
3. **Horizontal Scaling**: Easily adjust number of replicas
4. **Load Distribution**: Spreads Pods across nodes for better resource utilization
5. **Fault Tolerance**: Maintains service availability even when Pods or nodes fail

**How it works internally?**

ReplicaSets work through a control loop:

1. **Watch**: ReplicaSet controller continuously watches for ReplicaSet objects and their Pods
2. **Compare**: Compares actual number of running Pods with desired replicas
3. **Reconcile**: Takes action to match actual state with desired state:
   - If fewer Pods than desired: Creates new Pods
   - If more Pods than desired: Deletes excess Pods
4. **Repeat**: Continuously monitors and adjusts

The controller uses label selectors to identify which Pods belong to the ReplicaSet. It doesn't care about the Pod's state or health—it only ensures the count matches the desired replicas.

### Architecture / Internal Working

**Step-by-step flow:**

**1. ReplicaSet Creation:**

```
User creates ReplicaSet
    ↓
API Server validates and stores in etcd
    ↓
ReplicaSet Controller watches for new ReplicaSets
    ↓
Controller compares current Pods with desired replicas
    ↓
Creates Pods to match desired count
    ↓
Scheduler assigns Pods to nodes
    ↓
Kubelet starts containers
```

**2. Pod Failure Scenario:**

```
Pod crashes or is deleted
    ↓
ReplicaSet Controller detects Pod count < desired replicas
    ↓
Creates replacement Pod
    ↓
Scheduler assigns to node
    ↓
Kubelet starts container
    ↓
Desired state restored
```

**3. Scaling Scenario:**

```
User updates replicas count
    ↓
ReplicaSet Controller detects change
    ↓
If scaling up: Creates new Pods
If scaling down: Deletes excess Pods (oldest first)
    ↓
Continues until actual count matches desired
```

**4. Label Selector Matching:**

ReplicaSets use label selectors to identify Pods:
- **matchLabels**: Simple equality-based matching
- **matchExpressions**: More complex set-based matching

The controller continuously queries for Pods matching the selector and adjusts the count.

**Components Involved:**

- **ReplicaSet Controller**: Manages ReplicaSet lifecycle and Pod count
- **API Server**: Stores ReplicaSet state in etcd
- **Scheduler**: Assigns new Pods to nodes
- **Kubelet**: Manages Pod lifecycle on nodes

**Relationship with Deployments:**

```
Deployment
    ↓ (manages)
ReplicaSet (current version)
    ↓ (manages)
Pods (current version)

ReplicaSet (previous version - retained for rollback)
    ↓ (manages)
Pods (scaled to 0)
```

### YAML Definition (MANDATORY)

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
  namespace: default
  labels:
    app: nginx
    tier: frontend
spec:
  # Desired number of replicas
  replicas: 3
  
  # Selector to identify Pods managed by this ReplicaSet
  selector:
    # Simple equality-based matching
    matchLabels:
      app: nginx
      tier: frontend
    
    # Advanced set-based matching (optional)
    matchExpressions:
    - key: environment
      operator: In  # In, NotIn, Exists, DoesNotExist
      values:
      - production
      - staging
    - key: version
      operator: Exists
  
  # Pod template (same as Pod spec)
  template:
    metadata:
      labels:
        app: nginx
        tier: frontend
        environment: production
        version: "1.21.6"
    spec:
      containers:
      - name: nginx
        image: nginx:1.21.6
        ports:
        - containerPort: 80
          name: http
        
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        
        env:
        - name: ENVIRONMENT
          value: "production"
        
        livenessProbe:
          httpGet:
            path: /healthz
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
        
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 5
      
      # Scheduling constraints
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  app: nginx
              topologyKey: kubernetes.io/hostname
      
      restartPolicy: Always
```

**Field Explanations:**

- **replicas**: Desired number of Pod replicas
- **selector**: Labels used to identify Pods managed by this ReplicaSet
  - **matchLabels**: Simple key-value matching (AND logic)
  - **matchExpressions**: Advanced matching with operators
- **template**: Pod template specification (must match selector labels)
- **template.metadata.labels**: Labels applied to Pods (must include selector labels)

**Important Notes:**

1. **Immutable Selector**: Once created, the selector cannot be changed
2. **Label Matching**: Pod template labels must match the selector
3. **Orphan Pods**: Pods with matching labels but not created by the ReplicaSet are adopted
4. **Deletion**: Deleting a ReplicaSet deletes all its Pods (unless --cascade=orphan)

### kubectl Commands

**Creation:**

```bash
# Create ReplicaSet from YAML
kubectl apply -f replicaset.yaml

# Create ReplicaSet imperatively (not recommended)
kubectl create -f replicaset.yaml

# Dry run
kubectl apply -f replicaset.yaml --dry-run=client
```

**Verification:**

```bash
# List all ReplicaSets
kubectl get replicasets
kubectl get rs  # Short form

# Get ReplicaSet details
kubectl describe replicaset nginx-replicaset

# Get ReplicaSet with Pods
kubectl get rs,pods -l app=nginx

# Get ReplicaSet YAML
kubectl get rs nginx-replicaset -o yaml

# Get ReplicaSet status
kubectl get rs nginx-replicaset -o jsonpath='{.status.replicas}'

# Watch ReplicaSet status
kubectl get rs nginx-replicaset -w

# Get ReplicaSet events
kubectl get events --field-selector involvedObject.name=nginx-replicaset
```

**Scaling:**

```bash
# Scale ReplicaSet
kubectl scale replicaset nginx-replicaset --replicas=5

# Scale with current replicas check (only if current is 3)
kubectl scale replicaset nginx-replicaset --current-replicas=3 --replicas=5

# Verify scaling
kubectl get rs nginx-replicaset
kubectl get pods -l app=nginx
```

**Debugging:**

```bash
# Check if Pods are managed by ReplicaSet
kubectl get pods -l app=nginx -o jsonpath='{.items[*].metadata.ownerReferences[*].name}'

# Check ReplicaSet conditions
kubectl describe rs nginx-replicaset | grep -A 10 "Conditions"

# Get Pod distribution across nodes
kubectl get pods -l app=nginx -o wide

# Check why Pods are pending
kubectl describe pod <pod-name>

# Get ReplicaSet logs (from all Pods)
kubectl logs -l app=nginx --all-containers=true

# Execute command in ReplicaSet Pods
kubectl exec -it <pod-name> -- /bin/bash
```

**Cleanup:**

```bash
# Delete ReplicaSet (also deletes Pods)
kubectl delete replicaset nginx-replicaset

# Delete from file
kubectl delete -f replicaset.yaml

# Delete ReplicaSet but keep Pods (orphan)
kubectl delete replicaset nginx-replicaset --cascade=orphan

# Force delete
kubectl delete replicaset nginx-replicaset --force --grace-period=0

# Delete all ReplicaSets with label
kubectl delete rs -l app=nginx
```

### Common Mistakes & Troubleshooting

**Common Mistakes:**

1. **Selector Mismatch**
   - Pod template labels don't match selector
   - Result: ReplicaSet can't create Pods, validation error

2. **Directly Creating ReplicaSets**
   - Creating ReplicaSets instead of Deployments
   - Result: No update or rollback capabilities

3. **Changing Selector**
   - Attempting to modify selector after creation
   - Result: Immutable field error

4. **Orphan Pods**
   - Manually creating Pods with matching labels
   - Result: ReplicaSet adopts them, may delete to maintain count

5. **Resource Constraints**
   - Insufficient cluster resources for desired replicas
   - Result: Some Pods stuck in Pending state

**Troubleshooting Guide:**

**Issue: ReplicaSet not creating Pods**

```bash
# Check ReplicaSet status
kubectl describe rs nginx-replicaset

# Common causes:
# 1. Selector mismatch
kubectl get rs nginx-replicaset -o yaml | grep -A 10 "selector"
kubectl get rs nginx-replicaset -o yaml | grep -A 5 "labels"

# Verify template labels include all selector labels

# 2. Insufficient resources
kubectl describe nodes | grep -A 5 "Allocated resources"

# 3. Image pull errors
kubectl get pods -l app=nginx
kubectl describe pod <pod-name>

# Solution: Fix selector, add resources, or fix image
```

**Issue: More Pods than desired replicas**

```bash
# Check current replica count
kubectl get rs nginx-replicaset

# Check if there are orphan Pods with matching labels
kubectl get pods -l app=nginx --show-labels

# ReplicaSet adopts Pods with matching labels
# Solution: Remove extra labels from orphan Pods or delete them
kubectl label pod <pod-name> app-
```

**Issue: Pods not evenly distributed**

```bash
# Check Pod distribution
kubectl get pods -l app=nginx -o wide

# Check if pod anti-affinity is configured
kubectl get rs nginx-replicaset -o yaml | grep -A 20 "affinity"

# Solution: Add pod anti-affinity to template
kubectl patch rs nginx-replicaset --type=json -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/affinity",
    "value": {
      "podAntiAffinity": {
        "preferredDuringSchedulingIgnoredDuringExecution": [{
          "weight": 100,
          "podAffinityTerm": {
            "labelSelector": {
              "matchLabels": {"app": "nginx"}
            },
            "topologyKey": "kubernetes.io/hostname"
          }
        }]
      }
    }
  }
]'

# Note: Existing Pods won't be affected, only new Pods
```

**Issue: Cannot delete ReplicaSet**

```bash
# Check if ReplicaSet is stuck in terminating
kubectl get rs nginx-replicaset

# Check for finalizers
kubectl get rs nginx-replicaset -o yaml | grep finalizers

# Force delete if necessary
kubectl delete rs nginx-replicaset --force --grace-period=0

# If still stuck, remove finalizers
kubectl patch rs nginx-replicaset -p '{"metadata":{"finalizers":[]}}' --type=merge
```

**Issue: ReplicaSet not scaling down**

```bash
# Check current replicas
kubectl get rs nginx-replicaset

# Verify desired replicas
kubectl get rs nginx-replicaset -o jsonpath='{.spec.replicas}'

# Check if Pods are stuck in terminating
kubectl get pods -l app=nginx

# Check for PodDisruptionBudget
kubectl get pdb

# If PDB is blocking, check its status
kubectl describe pdb <pdb-name>

# Solution: Adjust PDB or wait for grace period
```

### Interview Notes

**Q1: What is the difference between a ReplicaSet and a ReplicationController?**

A: ReplicaSet is the next-generation replacement for ReplicationController. The main differences are:
- **Selector**: ReplicaSet supports set-based label selectors (In, NotIn, Exists, DoesNotExist) while ReplicationController only supports equality-based selectors (=, ==, !=)
- **API Version**: ReplicaSet is in apps/v1, ReplicationController is in v1
- **Usage**: ReplicaSets are used by Deployments, while ReplicationControllers are legacy
In practice, you should always use Deployments (which manage ReplicaSets) instead of directly creating ReplicaSets or ReplicationControllers.

**Q2: Why should you use Deployments instead of ReplicaSets?**

A: While ReplicaSets ensure a specified number of Pods are running, they don't provide update or rollback capabilities. Deployments manage ReplicaSets and provide:
- Declarative updates with rolling update strategy
- Rollback to previous versions
- Pause and resume updates
- Version history
- Update progress tracking
ReplicaSets are the underlying mechanism, but Deployments provide the user-friendly interface and additional features needed for production workloads.

**Q3: How does a ReplicaSet identify which Pods it manages?**

A: ReplicaSets use label selectors to identify Pods. The selector can use:
- **matchLabels**: Simple equality-based matching (all labels must match)
- **matchExpressions**: Advanced set-based matching with operators (In, NotIn, Exists, DoesNotExist)
The ReplicaSet controller continuously queries for Pods matching the selector and ensures the count matches the desired replicas. It will adopt existing Pods with matching labels and create new Pods if needed.

**Q4: What happens when you delete a ReplicaSet?**

A: By default, deleting a ReplicaSet also deletes all Pods it manages (cascade delete). However, you can use `--cascade=orphan` to delete only the ReplicaSet while keeping the Pods running. The orphaned Pods will continue running but won't be managed by any controller until adopted by another ReplicaSet or deleted manually. This is useful when you want to replace a ReplicaSet without disrupting running Pods.

---

*Due to length constraints, I'll continue with the remaining topics in the next response. The document will include all 22 topics with the same level of detail, YAML examples, commands, troubleshooting, and interview notes.*

Would you like me to continue with the remaining topics (6-22)?
