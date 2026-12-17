# Kubernetes in Action, Second Edition: Level 3 extract (key concepts)

*Marko Lukša and Kevin Conner, Manning. Personal study notes, written in my own words: bullet notes per section with definitions, frameworks, diagrams described in words and short illustrative snippets. The snippets are minimal generic examples, not the book's listings.*

---

# Part 1: Getting started

## 1. Introducing Kubernetes

### 1.1 Introducing Kubernetes
- **What it is:** an open source system that automates deploying and running containerized apps across a cluster of machines. The name is Greek for "helmsman". kubectl is pronounced "kube-control".
- **Core idea:** you describe the desired state of the app in a manifest. Kubernetes works out how to reach that state and keeps it there.
- **History:** it grew out of Google's internal systems (Borg, Omega) and was open-sourced in 2014. The CNCF now hosts it, with thousands of contributors.
- **Why it caught on:**
  - Microservices multiply the number of deployable units, so manual operations stop scaling.
  - Containers give a consistent package, and Kubernetes gives a consistent place to run it.
  - It offers the same API on-premises and on every major cloud.

### 1.2 Understanding Kubernetes
- **The cluster as one computer:** Kubernetes abstracts away individual nodes, much like an OS abstracts CPU and memory. Apps don't care which machine they land on.
- **Benefits:**
  - Developers deploy without filing ops tickets (self-service).
  - Bin-packing pods onto nodes raises hardware utilization.
  - Workloads scale automatically with load.
  - Failed containers are restarted and pods on dead nodes are rescheduled (self-healing).
- **Architecture, described as a diagram:** a box labelled control plane holds the API server, etcd, the scheduler and the controller manager. Below it are several worker node boxes, each running the kubelet, a container runtime and kube-proxy. All components talk only to the API server.
  - **API server:** REST front end. It is the only component that reads and writes etcd.
  - **etcd:** distributed key-value store that holds all cluster state.
  - **Scheduler:** picks a node for each new pod.
  - **Controllers:** reconcile the desired state with the actual state.
  - **kubelet:** node agent that runs the pod's containers through the runtime and reports their status.
  - **kube-proxy:** programs the node's networking for Services.
- **How an app runs:** you submit a manifest. The API server stores it, the controllers create pods, the scheduler assigns a node, and that node's kubelet pulls the images and starts the containers.

### 1.3 Introducing Kubernetes into your organization
- **On-premises vs cloud:** cloud gives you elastic nodes; on-prem needs capacity planning.
- **Managed vs self-managed:** running the control plane well (upgrades, etcd backups, security) is hard. A managed offering such as GKE, EKS or AKS removes that work.
- **Vanilla vs extended:** distributions like OpenShift add developer tooling and stricter security defaults on top of upstream Kubernetes.
- **Should you use it?** It brings real complexity. It is worth it with many services, frequent deploys or a need for portability, and often overkill for a few static apps or a small team.

---

## 2. Understanding containers and containerized applications

### 2.1 Introducing containers
- **Containers vs VMs:** a VM runs a full guest OS on a hypervisor. A container is an isolated process on the host kernel.
  - Containers start in milliseconds and add little overhead.
  - Because they share the kernel, isolation is weaker, and you can't run a different OS kernel inside one.
- **Docker platform:** three concepts.
  - An **image** is a layered filesystem plus metadata.
  - A **registry** stores and distributes images (Docker Hub, Quay, GHCR).
  - A **container** is a running instance of an image.
- **Layers:** each layer is a set of filesystem changes. Images share common layers, which saves disk and transfer. A running container adds a thin writable layer on top (copy-on-write).
- **OCI:** the Open Container Initiative standardizes the image and runtime formats. Alternatives to Docker include Podman, containerd, CRI-O and runc. Kubernetes talks to runtimes through the CRI.
- **Hello world:** `docker run busybox echo "Hello world"` pulls the image if needed, then creates and runs the container.

### 2.2 Deploying the Kubernetes in Action demo application
- **Kiada:** the book's running example, a small Node.js web app that later becomes a suite of services (Kiada, Quote, Quiz).
- **Build:** a Dockerfile lists the base image, the files to copy and the start command.
  ```dockerfile
  FROM node:22-alpine
  COPY app.js /app.js
  ENTRYPOINT ["node", "/app.js"]
  ```
  `docker build -t myapp:1.0 .`
- **Run:** `docker run --name myapp -p 1234:8080 -d myapp:1.0` publishes a container port on the host.
- **Distribute:** `docker tag` the image with the registry path, then `docker push`.
- **Lifecycle:** `docker stop`, `docker start`, `docker rm`, and `docker rmi` for images.

### 2.3 Understanding containers
- **Linux namespaces** give a process its own view of a resource. The kinds are mount, PID, network, IPC, UTS (hostname), user, cgroup and time.
- Inside a container the app sees itself as PID 1, with its own hostname and network interfaces. On the host it is just another process with a different PID.
- **cgroups** cap how much CPU, memory and other resources a process can use (`docker run --cpus`, `--memory`).
- **Extra hardening:**
  - Capabilities split root's powers into small grants that can be dropped.
  - seccomp filters which system calls are allowed.
  - AppArmor and SELinux add mandatory access control.
  - Avoid `--privileged`, which turns most of these protections off.

---

## 3. Deploying your first application on Kubernetes

### 3.1 Deploying a Kubernetes cluster
- **Local options:**
  - **Docker Desktop** has a built-in single-node cluster you switch on in settings.
  - **Minikube** runs a cluster in a VM or container: `minikube start`.
  - **kind** (Kubernetes in Docker) runs each node as a container, so multi-node clusters are cheap: `kind create cluster --config ...`.
- **Managed:** GKE (`gcloud container clusters create`) or EKS (`eksctl create cluster`). Remember to delete clusters you aren't using, because they cost money.
- **From scratch:** possible with kubeadm, or "the hard way" as a learning exercise. It isn't needed for this book.

### 3.2 Interacting with Kubernetes
- **kubectl** sends REST calls to the API server.
- **kubeconfig** (`~/.kube/config`) defines clusters, users and contexts. A context is a cluster plus a user plus a default namespace. Switch with `kubectl config use-context`.
- **Productivity:** `alias k=kubectl` and shell completion (`source <(kubectl completion bash)`).
- **Core verbs:** `get`, `describe`, `create`, `apply`, `delete`, `logs`, `exec`.
- **Dashboards:** the web dashboard exists but lags behind kubectl, so treat it as secondary.

### 3.3 Running your first application on Kubernetes
- **Deploy:** `kubectl create deployment kiada --image=<image>` creates a Deployment, which creates a ReplicaSet, which creates a Pod.
- **Expose:** `kubectl expose deployment kiada --type=LoadBalancer --port 8080` creates a Service. On a cloud cluster, an external load balancer and public IP are provisioned.
- **Scale:** `kubectl scale deployment kiada --replicas=3`. The Service spreads requests across all the pods.
- **Picture of the deployed app:** the Deployment sits at the top and owns a ReplicaSet, which owns three pods spread over the nodes. A Service with a stable IP sits in front of them, and an external load balancer forwards to the Service.
- Kubernetes deploys pods, not containers. A pod is the unit of scheduling and scaling.

---

## 4. Navigating the Kubernetes API and object model

### 4.1 Getting familiar with the Kubernetes API
- **RESTful API:** every object lives at a URL path such as `/api/v1/namespaces/default/pods/my-pod`, or `/apis/apps/v1/...` for objects in API groups.
- A **resource** is an endpoint and an **object** is an instance. One object can be exposed through several resources and API versions.
- **Manifest structure:**
  ```yaml
  apiVersion: v1          # group/version
  kind: Pod               # object type
  metadata:               # name, namespace, labels, annotations, uid, ...
    name: example
  spec: {}                # desired state, written by you
  status: {}              # actual state, written by controllers
  ```
- Some objects, like ConfigMaps, have no spec or status. They only hold data.

### 4.2 Examining an object's individual properties
- `kubectl get node <name> -o yaml` shows the full manifest. The Node status includes addresses, capacity and allocatable resources, node info (kernel, runtime, kubelet version) and cached images.
- `kubectl explain pod.spec.containers` documents any field from the command line. Add `--recursive` to see the whole tree.
- **Status conditions** are a standard pattern: each has a `type`, a `status` (True, False or Unknown), a `reason`, a `message` and timestamps. Node conditions include Ready, MemoryPressure, DiskPressure and PIDPressure.
- `kubectl describe` gives a human-friendly summary and pulls related information together, such as the pods running on a node and recent events.

### 4.3 Observing cluster events via Event objects
- **Controller loop:** watch the spec, act on the cluster, update the status, and emit Events along the way.
- An **Event** object records what happened, with a type (Normal or Warning), a reason, a message, the object it involves, a count and timestamps.
- `kubectl get events` lists them; add `--field-selector type=Warning` to see only problems. Events are kept only for a short time (one hour by default).
- When something is broken, events are the first place to look.

---

# Part 2: Running applications in Kubernetes

## 5. Running applications with pods

### 5.1 Understanding pods
- **Pod:** a group of one or more containers that always run together on the same node. They share network namespace (one IP, one port space, `localhost` between them), the UTS namespace and optionally IPC, and they can share volumes.
- **Why not one container with many processes?** A container should run one main process so its logs, restarts and resource limits stay clean. The pod is the layer that groups closely related containers.
- **Placement rule:** put containers in one pod only if they must run together, scale together and share files or localhost. A frontend and a database belong in separate pods.
- **Patterns:** a main container plus *sidecars* (proxy, log shipper, config reloader).

### 5.2 Creating pods from YAML or JSON files
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kiada
spec:
  containers:
  - name: kiada
    image: example/kiada:0.1
    ports:
    - containerPort: 8080
```
- Create with `kubectl apply -f pod.yaml` (declarative, can be re-applied) or `kubectl create -f` (create only).
- Check with `kubectl get pod kiada -o wide` (shows IP and node) and `kubectl describe pod kiada` (shows events).

### 5.3 Interacting with the application and the pod
- **Reach the app:**
  - From another pod: `kubectl run tmp --rm -it --image=curlimages/curl -- curl <podIP>:8080`.
  - From your machine: `kubectl port-forward kiada 8080:8080`.
- **Logs:** `kubectl logs kiada`. Useful flags: `-f` (follow), `--timestamps`, `--since=2m`, `-c <container>`, `--previous` (the crashed instance), `--all-containers`. The node rotates log files.
- **Attach:** `kubectl attach` connects to the main process's stdin and stdout (`-i` to send input; needs `stdin: true`).
- **Exec:** `kubectl exec -it kiada -- sh` runs a command in the running container.
- **Copy files:** `kubectl cp kiada:/path/file ./file`. Requires `tar` in the image.
- **Ephemeral containers:** `kubectl debug kiada -it --image=busybox --target=kiada` adds a temporary debug container to a running pod. Useful for minimal images that have no shell.

### 5.4 Running multiple containers in a pod
- **Example:** put an Envoy reverse proxy next to the app to add TLS and an admin interface without touching the app's code.
- Both containers share the pod IP: Envoy listens on its own ports and forwards to the app on `localhost:8080`.
- Name the container when it is ambiguous: `kubectl logs kiada-ssl -c envoy`, `kubectl exec ... -c envoy`.

### 5.5 Running additional containers at pod startup
- **Init containers** (`spec.initContainers`) run one at a time, in order, and each must succeed before the next starts. The main containers start only after all of them finish.
- **Uses:** prepare files or config, wait for a dependency (a DB or a network check), register with an external system, or run privileged setup so the main container doesn't need privileges.
- **Inspect:** `kubectl logs <pod> -c <init-container>`. While they run, the status shows `Init:0/2`.
- **Native sidecars:** an init container with `restartPolicy: Always`. It starts before the main containers, keeps running alongside them, and stops after them. This fixes old problems where sidecars started too late or kept Jobs from finishing.
  ```yaml
  initContainers:
  - name: proxy
    image: envoyproxy/envoy
    restartPolicy: Always
  ```

### 5.6 Deleting pods and other objects
- `kubectl delete pod kiada` sends SIGTERM to the containers, waits out the grace period (30 s by default), then kills them.
- `kubectl delete -f file.yaml` deletes whatever the file defines. Also works on a directory.
- `kubectl delete pod --all` deletes every pod in the namespace. Pods owned by a controller are recreated.
- `kubectl delete all --all` removes most object types (pods, services, deployments...), but not ConfigMaps, Secrets or PVCs.

---

## 6. Managing the pod life cycle and container health

### 6.1 Understanding the pod's status
- **Phase:** `Pending`, then `Running`, then `Succeeded` or `Failed`. `Unknown` means the node stopped reporting.
- **Conditions:** `PodScheduled`, `Initialized`, `ContainersReady`, `Ready` (plus a sandbox/network-ready condition). Read them with `kubectl get pod -o json | jq .status.conditions`.
- **Container state:**
  - `Waiting`, with a reason such as `ContainerCreating`, `CrashLoopBackOff` or `ImagePullBackOff`.
  - `Running`.
  - `Terminated`, with an exit code and reason such as `Completed`, `Error` or `OOMKilled`.
- The status also records `restartCount` and `lastState`.

### 6.2 Keeping containers healthy
- **restartPolicy:** `Always` (the default), `OnFailure` or `Never`. It applies to every container in the pod.
- A "restart" actually creates a new container. Anything written to the container's filesystem is lost unless it is on a volume.
- **CrashLoopBackOff:** the delay before each restart doubles, 0 s, 10 s, 20 s and so on up to 5 minutes. It resets after 10 minutes of healthy running.
- **Liveness probe:** a periodic check. When it fails, the kubelet restarts the container.
  - `httpGet`: healthy if the response code is 2xx or 3xx.
  - `exec`: healthy if the command exits with 0.
  - `tcpSocket`: healthy if the connection opens.
  - `grpc`: uses the gRPC health protocol.
  ```yaml
  livenessProbe:
    httpGet: { path: /healthz, port: 8080 }
    initialDelaySeconds: 10
    periodSeconds: 5
    timeoutSeconds: 2
    failureThreshold: 3
  ```
- **Startup probe:** for slow-starting apps. Liveness checks don't begin until it succeeds. Give it generous `failureThreshold × periodSeconds`.
- **Good liveness handlers:**
  - Check only the app's own internal health, never its dependencies; a DB outage shouldn't restart every frontend.
  - Keep them cheap and fast.
  - Don't implement retries inside the handler.

### 6.3 Executing actions at container start-up and shutdown
- **postStart hook:** runs alongside the main process as the container starts, as `exec` or `httpGet`. The container isn't marked Running until the hook completes. If it fails, the container is killed.
  - Useful for warm-up or for adding behavior when you can't change the image. Its output isn't in `kubectl logs`, so failures show only in events.
- **preStop hook:** runs before SIGTERM when the container is being stopped. Use it for graceful shutdown when the app ignores SIGTERM, or to delay shutdown briefly.
  - The hook's time counts against the termination grace period.

### 6.4 Understanding the pod life cycle
- **Initialization stage:** pull the images (with exponential back-off on failure, per `imagePullPolicy`: `Always`, `IfNotPresent` or `Never`), then run the init containers in order.
- **Run stage:** start the main containers in the order listed (if postStart hooks exist, each waits for its hook). Then probes and restarts take over.
- **Termination stage:** the deletion timestamp is set, then each container runs preStop, gets SIGTERM, and is killed with SIGKILL when the grace period ends.
  - Regular containers stop in parallel. Native sidecars stop afterward, in reverse order.
  - `terminationGracePeriodSeconds` sets the grace period per pod; `kubectl delete --grace-period=N` overrides it.
- **Timeline, described as a diagram:** image pulls, then init containers one after another, then main containers with postStart, then the running period with liveness probes, then on deletion preStop, SIGTERM and SIGKILL.
- If shutdown is slow, add a SIGTERM handler to the app rather than shrinking the grace period.

---

## 7. Organizing pods and other resources using namespaces and labels

### 7.1 Organizing objects into namespaces
- A **namespace** is a scope for object names. Names must be unique within a namespace but can repeat across namespaces.
- Built-in namespaces: `default`, `kube-system`, `kube-public`, `kube-node-lease`.
- Some objects are cluster-scoped (Nodes, PersistentVolumes, Namespaces, StorageClasses); `kubectl api-resources --namespaced=false` lists them.
- **Use:** `kubectl get pods -n kiada`, `--all-namespaces` (`-A`), or `kubectl config set-context --current --namespace=kiada`. Create one with `kubectl create ns kiada` or a manifest.
- **Isolation is limited:** pods can still reach pods in other namespaces over the network, and nodes are shared. Real isolation needs NetworkPolicies, RBAC and ResourceQuotas.
- **Deleting a namespace** deletes everything inside it. Finalizers can leave it stuck in `Terminating`.

### 7.2 Organizing pods with labels
- A **label** is a key-value pair in `metadata.labels`. Labels are for identifying and grouping objects.
- Common dimensions: `app`, `rel` (stable/canary), `env`, `tier`.
- Commands: `kubectl label pod kiada app=kiada`; `--overwrite` to change a value; `kubectl label pod kiada app-` to remove. `kubectl get pods -L app,rel` shows labels as columns.
- **Syntax:** the key is an optional DNS prefix plus a name of up to 63 characters (`example.com/team`). Values are up to 63 alphanumeric characters plus `-_.`.
- **Standard keys:** `app.kubernetes.io/name`, `/instance`, `/version`, `/component`, `/part-of`, `/managed-by`.

### 7.3 Filtering objects with label selectors
- **Equality-based:** `app=kiada`, `app!=kiada`.
- **Set-based:** `app in (kiada,quote)`, `app notin (...)`, `app` (key exists), `!app` (key absent).
- Several requirements separated by commas must all match (AND).
- Act on many objects at once: `kubectl delete pods -l rel=canary`.
- **In manifests:**
  - `matchLabels` / `matchExpressions` in Deployments and similar objects.
  - `nodeSelector` in a pod schedules it only onto nodes with matching labels.
  ```yaml
  spec:
    nodeSelector:
      gpu: "true"
  ```

### 7.4 Filtering objects with field selectors
- Filter on manifest fields: `kubectl get pods --field-selector spec.nodeName=node1,status.phase=Running`.
- Only a limited set of fields per resource is supported; `metadata.name` and `metadata.namespace` work everywhere. Annotations can't be used.
- Also used in manifests, for example by the Downward API and some controllers.

### 7.5 Annotating objects
- **Annotations** are key-value pairs in `metadata.annotations` for metadata that isn't used for selection.
- They can be large (up to 256 KB in total) and contain any characters.
- Uses: build info, contact details, tool configuration (ingress options, `kubectl.kubernetes.io/last-applied-configuration`), and alpha features before they get real API fields.
- `kubectl annotate pod kiada owner="team-a"`. Use `--overwrite` to update and `key-` to remove.

---

# Part 3: Application configuration and storage

## 8. Configuring applications with ConfigMaps and Secrets

### 8.1 Setting the command, arguments, and environment variables
- **Image vs pod fields:** Docker's `ENTRYPOINT` corresponds to `command` in the pod spec, and `CMD` corresponds to `args`. Setting them in the pod overrides the image.
  ```yaml
  containers:
  - name: app
    image: example/app
    command: ["node", "app.js"]
    args: ["--listen-port", "9090"]
    env:
    - name: LOG_LEVEL
      value: debug
    - name: POD_ADDR
      value: "$(POD_IP):9090"   # $(VAR) refers to an env var defined earlier in the list
  ```
- `$(VAR)` references are expanded in `command`, `args` and `value`. Use `$$` to escape. Shell-style `$VAR` only works if you run a shell.
- Environment variables are fixed when the container starts. Changing them means replacing the pod.

### 8.2 Using a ConfigMap to decouple configuration from the pod manifest
- A **ConfigMap** is a key-value object for non-sensitive config. Values can be short strings or whole files. Keeping it separate means one pod manifest can be reused across environments.
- **Create:**
  - `kubectl create configmap app-config --from-literal=greeting=hello`
  - `--from-file=config.json` or `--from-file=dir/`
  - Or write a YAML manifest with a `data:` section (`binaryData:` for binary).
- **Inject:**
  - One key at a time: `env.valueFrom.configMapKeyRef: {name: app-config, key: greeting}`.
  - All keys at once: `envFrom: [{configMapRef: {name: app-config}, prefix: CFG_}]`.
  - Use `optional: true` so a missing ConfigMap doesn't block the pod from starting.
- **Update:** `kubectl edit cm app-config`. Environment variables don't change until the pod restarts. Files in a configMap volume do update (see 9.5).
- `immutable: true` blocks changes and lightens the load on the API server.

### 8.3 Using Secrets to pass sensitive data to containers
- A **Secret** is like a ConfigMap for credentials, keys and certificates. Values are base64-encoded under `data:` (or plain text under `stringData:`).
- **Types:** `Opaque`, `kubernetes.io/tls`, `kubernetes.io/dockerconfigjson`, `kubernetes.io/service-account-token`, basic-auth, ssh-auth.
- **Create:**
  - `kubectl create secret generic db --from-literal=password=...`
  - `kubectl create secret tls site --cert=... --key=...`
  - `kubectl create secret docker-registry ...`
- **Use:** `secretKeyRef` or `secretRef` in env, or mount as a volume (preferred over env vars, which can leak through logs and child processes).
- **Private registries:** `spec.imagePullSecrets: [{name: regcred}]`.
- **Why Secrets aren't always secure:**
  - Base64 is not encryption.
  - In etcd they are stored in plain form unless encryption at rest is configured.
  - Anyone who can read Secrets or create pods in the namespace can get at them.
  - Mitigations: RBAC, encryption at rest, and an external secret store (Vault, a cloud KMS, External Secrets).

### 8.4 Exposing metadata to containers via the Downward API
- The **Downward API** gives the app information about its own pod without calling the API server.
- `fieldRef` can expose `metadata.name`, `metadata.namespace`, `metadata.uid`, labels and annotations (one key at a time), `spec.nodeName`, `spec.serviceAccountName`, `status.podIP`, `status.hostIP`.
- `resourceFieldRef` exposes the container's resource requests and limits, such as `limits.memory`, with a `divisor`.
  ```yaml
  env:
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
  - name: MEM_LIMIT
    valueFrom: { resourceFieldRef: { resource: limits.memory, divisor: 1Mi } }
  ```

---

## 9. Adding volumes for storage, configuration, and metadata

### 9.1 Introducing volumes
- **The problem:** a container's filesystem comes from its image plus a writable layer, and the layer is lost whenever the container is replaced.
- **Volumes** are defined at pod level and mounted into containers with `volumeMounts`. They last as long as the pod, or longer for persistent types.
- **Uses:**
  - Keep data across container restarts.
  - Share files between containers in a pod.
  - Bring in config or secrets as files.
  - Attach persistent storage that outlives the pod.
- **Mount options:** `mountPath`, `readOnly`, `subPath` (mount a single file or subfolder), `mountPropagation`.
  ```yaml
  spec:
    volumes:
    - name: data
      emptyDir: {}
    containers:
    - name: app
      volumeMounts:
      - name: data
        mountPath: /var/data
  ```

### 9.2 Using an emptyDir volume
- **emptyDir** starts as an empty directory when the pod is assigned to a node and is deleted when the pod goes away. It survives container restarts.
- `medium: Memory` backs it with tmpfs (RAM). `sizeLimit` caps its size.
- **Initializing:** an init container can fill the volume (copy seed data, render config) before the main containers start.
- **Sharing:** for example, a content generator writes files into the volume and a web server serves them from the same volume.

### 9.3 Mounting a container image as a volume
- An **image volume** mounts the contents of an OCI image or artifact read-only. It suits large static data such as ML models, datasets or plugins that are released separately from the app image.
  ```yaml
  volumes:
  - name: model
    image:
      reference: registry.example/model:v3
      pullPolicy: IfNotPresent
  ```

### 9.4 Accessing files on the worker node's filesystem
- **hostPath** mounts a file or directory from the node. Its `type` can be `Directory`, `DirectoryOrCreate`, `File`, `Socket` and others.
- **Legitimate uses:** node agents in DaemonSets, such as log collectors reading `/var/log` or tools needing the container runtime socket.
- **Dangers:** a hostPath can be used to take over the node, and data on it is tied to that node. Pod Security standards should forbid it for ordinary apps.

### 9.5 ConfigMap, Secret, Downward API, and projected volumes
- A **configMap volume** turns each key into a file. `items` picks specific keys and file names. `subPath` mounts a single file without hiding the rest of the directory.
- **How it works:** the files are symlinks to a timestamped directory, and the kubelet swaps the symlink atomically when the ConfigMap changes, after a short delay. Mounts using `subPath` don't update.
- **secret volumes** are the same idea, stored in tmpfs so they never touch the node's disk.
- **Permissions:** `defaultMode` or a per-item `mode` (for example `0400`). File ownership comes from the pod's `securityContext.fsGroup`.
- A **downwardAPI volume** exposes pod fields as files. Unlike environment variables, labels and annotations update live.
- A **projected volume** combines configMap, secret, downwardAPI, serviceAccountToken and clusterTrustBundle sources in one directory. This is how the service account token is mounted into every pod.

### 9.6 Other volume types at a glance
- Many old in-tree types (awsElasticBlockStore, gcePersistentDisk, nfs, iscsi and so on) are deprecated or moved to CSI drivers.
- The modern approach is a `persistentVolumeClaim`, a generic `ephemeral` volume or an inline `csi` volume.

---

## 10. Persisting data with PersistentVolumes

### 10.1 Introducing persistent storage in Kubernetes
- **Separation of roles:**
  - A **PersistentVolume (PV)** is a cluster-scoped object for a real piece of storage.
  - A **PersistentVolumeClaim (PVC)** is a namespaced request for storage made by an app.
  - The pod refers to the claim, never to the PV.
- **Picture:** a pod points to a PVC, the PVC binds one-to-one to a PV, and the PV points to a disk in the backend (cloud disk, NFS, local SSD).
- **Static provisioning:** an admin creates PVs ahead of time and claims bind to whichever matches.
- **Dynamic provisioning:** a StorageClass and its provisioner create a new PV on demand for each claim. This is the normal approach today.

### 10.2 Dynamically provisioning a PersistentVolume
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: data }
spec:
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 1Gi } }
  storageClassName: standard   # leave out to use the default class
---
# in the pod spec:
volumes:
- name: data
  persistentVolumeClaim: { claimName: data }
```
- **Binding:** the claim goes from `Pending` to `Bound`. With `volumeBindingMode: WaitForFirstConsumer`, the volume isn't provisioned until a pod using it is scheduled, so it lands in the right zone.
- **Deleting:** the PV's `persistentVolumeReclaimPolicy` decides what happens. `Delete` (the dynamic default) removes the PV and its disk. `Retain` keeps them. Deletion of a PVC still in use is held back by finalizers.
- **Access modes:**
  - `ReadWriteOnce` (RWO): read-write, mounted by one node.
  - `ReadOnlyMany` (ROX).
  - `ReadWriteMany` (RWX): needs shared storage such as NFS or CephFS.
  - `ReadWriteOncePod` (RWOP): only one pod.
  - Modes describe what's allowed by nodes or pods; they don't make the storage support it.
- A **StorageClass** names a provisioner (a CSI driver) and its parameters (disk type, IOPS), plus `reclaimPolicy`, `allowVolumeExpansion` and `volumeBindingMode`. The annotation `storageclass.kubernetes.io/is-default-class` marks the default.
- A **CSI driver** is the plugin that actually creates, attaches and mounts volumes. It runs as a controller plus a node DaemonSet.

### 10.3 Statically provisioning a PersistentVolume
- **Node-local PV:** `local: {path: /mnt/disk1}` plus a required `nodeAffinity` that names the node. Use a StorageClass with `provisioner: kubernetes.io/no-provisioner` and `WaitForFirstConsumer`.
- A claim binds to a pre-made PV by matching class, size and access mode. You can force a pairing with `volumeName`.
- **Pods using local PVs are pinned** to that node. If the node dies, the pod can't run anywhere else.
- **Release and reuse:** after the PVC is deleted, a `Retain` PV is `Released`. It isn't reusable until an admin cleans the data and removes `spec.claimRef`. The old `Recycle` policy is deprecated.

### 10.4 Managing PersistentVolumes
- **Resize:** increase `spec.resources.requests.storage` in the PVC. The StorageClass needs `allowVolumeExpansion: true`. Volumes can't be shrunk, and some drivers need the pod restarted to grow the filesystem.
- **Snapshot:** create a `VolumeSnapshot` that refers to a PVC and a `VolumeSnapshotClass`. Behind it sits a `VolumeSnapshotContent` (the same claim/volume split as PVCs and PVs).
- **Restore or clone:** a new PVC with `dataSource` (a snapshot or another PVC) or `dataSourceRef` (any supported populator) starts out with that data.

### 10.5 Creating ephemeral PersistentVolumes for individual pods
- A **generic ephemeral volume** puts a claim template inside the pod. A PVC named `<pod>-<volume>` is created with the pod and deleted with it.
  ```yaml
  volumes:
  - name: scratch
    ephemeral:
      volumeClaimTemplate:
        spec:
          accessModes: [ReadWriteOnce]
          resources: { requests: { storage: 10Gi } }
  ```
- **Benefits over emptyDir:** a size guarantee, a chosen StorageClass (fast SSD), and snapshot or clone features, while living only as long as the pod.

---

# Part 4: Connecting and exposing applications

## 11. Exposing pods with services

### 11.1 Exposing pods via services
- **Network model:** every pod gets its own IP in one flat network. Any pod can reach any other pod without NAT, whichever node it is on.
- **The problem:** pod IPs change whenever pods are replaced, and clients need one address for a whole group of pods.
- A **Service** has a stable virtual IP (the ClusterIP) and DNS name, and spreads connections across the pods its selector matches.
  ```yaml
  apiVersion: v1
  kind: Service
  metadata: { name: quote }
  spec:
    selector: { app: quote }
    ports:
    - name: http
      port: 80          # port of the service
      targetPort: 8080  # container port; can be a named port
  ```
- `kubectl expose` is a shortcut for creating one. Use named `targetPort`s so the container port can change without editing the Service.
- **Reaching it from inside the cluster:** `curl http://quote` (same namespace), `quote.kiada`, or the full name `quote.kiada.svc.cluster.local`. Environment variables (`QUOTE_SERVICE_HOST`) exist only for Services created before the pod.
- Load balancing is per connection, done by kube-proxy (iptables/IPVS/nftables) or the CNI. It's L4, so a keep-alive connection sticks to one pod. `sessionAffinity: ClientIP` pins a client IP to one pod.
- The ClusterIP is virtual: it can't be pinged, only reached on the service's ports.

### 11.2 Exposing services externally
- **NodePort:** opens the same port (30000–32767) on every node. Traffic to `<anyNodeIP>:<nodePort>` reaches the service.
- **LoadBalancer:** builds on NodePort and asks the cloud provider for an external load balancer with a public IP (in `status.loadBalancer.ingress`). On bare metal, something like MetalLB provides it.
- **externalTrafficPolicy:**
  - `Cluster` (default): traffic can hop to a pod on another node, which adds a hop and replaces the client's source IP.
  - `Local`: traffic only goes to pods on the receiving node. The client IP is kept, but load can spread unevenly, and nodes with no pod fail the load balancer's health check.
- **Diagram in words:** client, then cloud load balancer, then a NodePort on some node, then kube-proxy rules, then a pod on any node (Cluster) or on the same node (Local).

### 11.3 Managing service endpoints
- **Endpoints** (the legacy object) is a single list of the ready pod IPs and ports behind a service. It gets too large for big services.
- **EndpointSlice** holds up to 100 endpoints per slice by default, includes topology information (node, zone) and readiness conditions (ready, serving, terminating), and supports dual-stack. Everything uses it now.
- **Manual endpoints:** a Service with no selector plus your own EndpointSlice (labelled `kubernetes.io/service-name`) points the service at IPs outside the cluster.

### 11.4 Understanding DNS records for Service objects
- **CoreDNS** gives each service an A or AAAA record (name to ClusterIP) and SRV records for named ports (`_http._tcp.quote.kiada.svc.cluster.local`).
- **Headless service:** `clusterIP: None`. DNS returns the IPs of all ready pods, so clients connect to pods directly and can do their own balancing or discovery. Add `publishNotReadyAddresses: true` to include pods that aren't ready.
- **ExternalName:** `type: ExternalName` with `externalName: api.example.com` creates a DNS CNAME, so in-cluster clients can use a local name for an external host. There's no proxying and no ClusterIP.

### 11.5 Configuring services to route traffic to nearby endpoints
- `internalTrafficPolicy: Local` sends traffic from a pod only to service endpoints on the same node. If there are none, the traffic is dropped. Typical for talking to node agents.
- **Topology-aware routing** (hints): the EndpointSlice controller adds zone hints so kube-proxy prefers endpoints in the client's zone. It's enabled with the `service.kubernetes.io/topology-mode: Auto` annotation (newer versions add a `trafficDistribution: PreferClose` field). This reduces cross-zone cost and latency, and only kicks in when endpoints are spread evenly enough across zones.

### 11.6 Managing the inclusion of a pod in service endpoints
- A **readiness probe** decides whether a pod receives service traffic. When it fails, the pod is removed from the endpoints but **not restarted**. That's the difference from a liveness probe.
- Probe types and timing fields are the same as for liveness probes (6.2).
  ```yaml
  readinessProbe:
    httpGet: { path: /ready, port: 8080 }
    periodSeconds: 5
    failureThreshold: 3
  ```
- **Real-world guidance:**
  - Report not-ready during warm-up and during shutdown, once SIGTERM has arrived.
  - Decide carefully about dependencies: if every pod fails its readiness check because the DB is down, the service has no endpoints at all.
  - Use a pod's endpoint conditions (`serving`, `terminating`) for graceful connection draining.

---

## 12. Using Ingress to route traffic to services

### 12.1 Introducing Ingresses
- An **Ingress** is an L7 (HTTP) entry point that routes requests to services by host and path. One public IP covers many services, instead of one load balancer per LoadBalancer Service.
- **Two parts:**
  - The **Ingress object** holds the routing rules.
  - The **ingress controller** watches those objects and configures a reverse proxy (NGINX, Traefik, HAProxy, Envoy-based, or a cloud L7 load balancer).
- Kubernetes doesn't ship a controller; you install one, for example the ingress-nginx Helm chart or `minikube addons enable ingress`.
- The proxy usually sends traffic straight to pod endpoints, skipping the service's ClusterIP.

### 12.2 Creating and using Ingress objects
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: { name: kiada }
spec:
  ingressClassName: nginx
  rules:
  - host: kiada.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend: { service: { name: kiada, port: { number: 80 } } }
      - path: /quote
        pathType: Exact
        backend: { service: { name: quote, port: { name: http } } }
  defaultBackend:
    service: { name: fallback, port: { number: 80 } }
```
- **DNS:** point the host name at the ingress IP (or add an `/etc/hosts` entry for testing). Test with `curl --resolve kiada.example.com:80:<ip> http://kiada.example.com`.
- **pathType:**
  - `Exact`: the path must match exactly.
  - `Prefix`: matches by path segments, and the longest match wins.
  - `ImplementationSpecific`: the controller decides.
- **Multiple rules:** one rule per host, and hosts can use a wildcard (`*.example.com`). A rule without a host matches any host.
- **defaultBackend** catches requests that match no rule.

### 12.3 Configuring TLS for an Ingress
- **Terminating TLS** at the ingress: create a `kubernetes.io/tls` Secret and list it under `spec.tls: [{hosts: [...], secretName: ...}]`. The proxy decrypts and forwards plain HTTP to the pods. cert-manager can issue and renew the certificates automatically.
- **TLS passthrough:** the proxy routes by SNI without decrypting, so the pod handles TLS end to end. This isn't in the Ingress spec; it's enabled with a controller-specific annotation.

### 12.4 Additional Ingress configuration options
- **Annotations** for controller-specific settings, for example `nginx.ingress.kubernetes.io/rewrite-target`, CORS, rate limits, auth and timeouts. They aren't portable between controllers.
- **Additional API objects:** some controllers define custom resources for richer configuration, such as a policy object attached to an Ingress.

### 12.5 Using multiple ingress controllers
- An **IngressClass** object names a controller (`spec.controller`). Each Ingress picks one with `ingressClassName`.
- The annotation `ingressclass.kubernetes.io/is-default-class` marks the class used when an Ingress names none.
- `spec.parameters` points to a controller-specific configuration object, at cluster or namespace scope.

### 12.6 Using custom resources instead of services as backends
- `backend.resource` (`apiGroup`, `kind`, `name`) can route to a non-Service object, such as a storage bucket for static content, if the controller supports it. It can't be combined with `backend.service`.

---

## 13. Routing traffic using the Gateway API

### 13.1 Introducing the Gateway API
- **Why it replaces Ingress:** Ingress is HTTP-only, relies on non-portable annotations, and has one object mixing infrastructure and routing concerns.
- **Gateway API:**
  - Role-oriented: the infrastructure provider manages GatewayClass, the cluster operator manages Gateway, app developers manage Routes.
  - Expressive: header and method matching, traffic splitting, filters.
  - Multi-protocol: HTTP, TLS, TCP, UDP, gRPC.
  - Extensible, and portable through conformance levels.
- **Object model, described as a diagram:** a GatewayClass at the top is referenced by one or more Gateways (listeners on ports and protocols). Routes attach to a Gateway through `parentRefs` and point at backend Services through `backendRefs`.
- **Implementations:** the CRDs and a controller must be installed (Istio, Envoy Gateway, Cilium, NGINX Gateway Fabric, cloud versions). The book uses Istio (`istioctl install`).

### 13.2 Deploying a Gateway
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata: { name: kiada-gw }
spec:
  gatewayClassName: istio
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    hostname: "*.example.com"
```
- **GatewayClass** is cluster-scoped, names `controllerName`, and can carry `parametersRef`.
- Creating a Gateway usually makes the controller deploy a proxy Deployment plus a LoadBalancer Service for it.
- **Status:** `Accepted` and `Programmed` conditions, the assigned `addresses`, and per-listener `attachedRoutes`. Check them when routes don't work.

### 13.3 Exposing HTTP services using HTTPRoute
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: kiada }
spec:
  parentRefs: [{ name: kiada-gw }]
  hostnames: [kiada.example.com]
  rules:
  - matches: [{ path: { type: PathPrefix, value: /quote } }]
    backendRefs: [{ name: quote, port: 80 }]
  - backendRefs:
    - { name: kiada-stable, port: 80, weight: 90 }
    - { name: kiada-canary, port: 80, weight: 10 }
```
- **Traffic splitting:** `weight` on each `backendRef` gives canary releases without extra tooling.
- **Matching:**
  - Paths can be `Exact`, `PathPrefix` or `RegularExpression`.
  - `headers`, `queryParams` and `method` can also be matched.
  - Several fields inside one match must all hold (AND). Several matches in a list mean any one is enough (OR).
- **Filters:**
  - `RequestHeaderModifier` and `ResponseHeaderModifier` (set, add or remove headers).
  - `URLRewrite` (hostname or path prefix).
  - `RequestRedirect` (for example, HTTP to HTTPS with a 301).
  - `RequestMirror` (send a copy of traffic to another backend, useful for shadow testing).

### 13.4 Configuring a gateway for TLS
- **Terminate at the gateway:** a listener with `protocol: HTTPS`, `tls.mode: Terminate` and `certificateRefs` pointing to a TLS Secret. HTTPRoutes attach as usual.
- **Passthrough:** a listener with `protocol: TLS`, `tls.mode: Passthrough`, and a **TLSRoute** that routes by SNI hostname to a backend that does its own TLS, giving end-to-end encryption.

### 13.5 Exposing other types of services
- **TCPRoute:** the listener uses `protocol: TCP` on a port, and the route forwards raw TCP (for example a database). There's no host matching; routing is by listener port.
- **UDPRoute:** the same for UDP, such as DNS or game servers.
- **GRPCRoute:** matches on gRPC `service` and `method` plus headers, with filters like HTTPRoute.
- Some of these route types are still in the experimental channel; check what your implementation supports.

### 13.6 Using Gateway API resources across namespaces
- **Sharing a gateway:** a listener's `allowedRoutes.namespaces.from` (`Same`, `All` or `Selector`) controls which namespaces can attach routes. A platform team owns the gateway while app teams own their routes.
- **Cross-namespace backends:** a Route in namespace A can point at a Service in namespace B only if B contains a **ReferenceGrant** allowing it. Both sides have to agree.

### 13.7 From ingress gateways to service mesh
- The same Route objects can be attached to a Service (the GAMMA initiative), which applies routing to east-west traffic inside the cluster.
- A service mesh (Istio, Linkerd) adds sidecar or ambient proxies for mTLS, retries, observability and traffic policy between services.

---

# Part 5: Managing applications at scale

## 14. Scaling and maintaining pods with ReplicaSets

### 14.1 Introducing ReplicaSets
- A **ReplicaSet** keeps N identical pods running. It has three key fields: `replicas`, `selector` and `template` (a pod template whose labels must match the selector).
  ```yaml
  apiVersion: apps/v1
  kind: ReplicaSet
  metadata: { name: quote }
  spec:
    replicas: 3
    selector: { matchLabels: { app: quote } }
    template:
      metadata: { labels: { app: quote } }
      spec:
        containers: [{ name: quote, image: example/quote:1.0 }]
  ```
- **Inspect:** `kubectl get rs` shows DESIRED, CURRENT and READY. The pods get generated names (`quote-xxxxx`).
- **Ownership:** each pod's `metadata.ownerReferences` points to the ReplicaSet (with `controller: true`). A ReplicaSet also adopts existing orphan pods that match its selector.

### 14.2 Updating a ReplicaSet
- **Scale:** `kubectl scale rs quote --replicas=5`, or edit `spec.replicas`. Scaling is fully declarative.
- **Changing the template** only affects pods created afterwards. Existing pods keep the old spec until they're deleted. This gap is why Deployments exist.

### 14.3 Understanding the operation of the ReplicaSet controller
- **Reconciliation loop:** watch the objects, compare desired with actual, act to close the gap, and repeat. Almost every Kubernetes controller works this way.
- **Diagram in words:** the controller watches ReplicaSets and Pods. It counts the pods matching the selector; if there are too few it creates pods from the template, and if there are too many it deletes some.
- **Reactions:**
  - A deleted pod is replaced.
  - A pod on a failed node is replaced once it's marked gone.
  - A pod that keeps crashing is not replaced; the kubelet restarts it in place.
  - Adding an extra matching pod by hand causes one to be deleted.
- **Removing a pod from control:** change its labels so it no longer matches. The ReplicaSet releases it and creates a replacement, and you can debug the released pod in peace.

### 14.4 Deleting a ReplicaSet
- `kubectl delete rs quote` removes its pods too (cascading deletion via the garbage collector, which follows owner references).
- `--cascade=orphan` keeps the pods running without an owner. A new ReplicaSet with a matching selector will adopt them.
- Cascade modes: `background` (default), `foreground` (the owner waits for its dependents) and `orphan`.

---

## 15. Automating application updates with Deployments

### 15.1 Introducing Deployments
- **Deployment, then ReplicaSet, then Pods.** The Deployment manages ReplicaSets, one per pod template version. The pod-template-hash label keeps their pods apart.
- Its spec looks like a ReplicaSet's plus `strategy`, `minReadySeconds`, `revisionHistoryLimit` and `progressDeadlineSeconds`.
- **Scale** with `kubectl scale deploy` or by setting `replicas`. If an autoscaler (HPA) manages the replica count, leave `replicas` out of the manifest.
- **Delete:** cascades to its ReplicaSets and pods unless you orphan them.

### 15.2 Updating a Deployment
- **Trigger:** any change to the pod template, such as `kubectl set image deploy/kiada kiada=img:2.0`, an edit, or an apply. Changing replicas only scales; it doesn't roll out.
- **Recreate:** scale the old ReplicaSet to 0, then bring up the new one. Simple, but causes downtime. Use it when two versions can't run side by side.
- **RollingUpdate** (default): the new ReplicaSet scales up while the old one scales down.
  - `maxSurge` is how many pods above the desired count are allowed.
  - `maxUnavailable` is how many pods below it are allowed.
  - Both accept a number or a percentage (default 25% each).
  - Example: `maxSurge: 1, maxUnavailable: 0` means always full capacity, one extra pod at a time.
- **Watch:** `kubectl rollout status deploy/kiada`. `kubectl rollout history` lists revisions; the `kubernetes.io/change-cause` annotation labels them.
- **Pause and resume:** `kubectl rollout pause` / `resume`. Useful for a manual canary, or to batch several changes into one rollout.
- **Guarding against bad versions:**
  - Readiness probes hold back the rollout, because new pods must become ready before old ones are removed.
  - `minReadySeconds` requires a pod to stay ready for a while before it counts.
  - `progressDeadlineSeconds` marks the rollout as failed (`Progressing=False`, reason `ProgressDeadlineExceeded`); it does **not** roll back automatically.
- **Roll back:** `kubectl rollout undo deploy/kiada`, optionally with `--to-revision=N`. Old ReplicaSets, scaled to 0, are kept (`revisionHistoryLimit`, default 10) so this is possible.

### 15.3 Implementing other deployment strategies
- **Canary:** run a small second Deployment with the new version behind the same Service selector, or use weighted routes. Watch it, then promote.
- **A/B:** route specific users (by header or cookie) to version B using Ingress or Gateway API matching.
- **Blue/green:** run both versions in full and flip the Service selector (or route) from blue to green all at once. Rollback is instant, at the cost of double capacity.
- **Traffic shadowing:** mirror live requests to the new version and discard its responses. Done with Gateway `RequestMirror` or a mesh.
- For automation, tools such as Argo Rollouts and Flagger implement these strategies.

---

## 16. Handling stateful applications with StatefulSets

### 16.1 Introducing StatefulSets
- **What stateful replicas need:**
  - A stable identity: a fixed name and DNS name.
  - Their own storage that follows them, not a single shared volume.
  - Sometimes an ordered startup.
- **Pets vs cattle:** Deployment pods are interchangeable cattle with random names. StatefulSet pods are pets, named with an ordinal: `quiz-0`, `quiz-1`.
  ```yaml
  apiVersion: apps/v1
  kind: StatefulSet
  metadata: { name: quiz }
  spec:
    serviceName: quiz-pods        # headless service
    replicas: 3
    selector: { matchLabels: { app: quiz } }
    template: { ... }
    volumeClaimTemplates:
    - metadata: { name: data }
      spec:
        accessModes: [ReadWriteOnce]
        resources: { requests: { storage: 1Gi } }
  ```
- **Inspect:** each pod gets its own PVC named `data-quiz-0`, `data-quiz-1` and so on. The claims are created by the StatefulSet and are not deleted with the pods.
- **The headless Service** (`clusterIP: None`, named in `serviceName`) gives each pod a DNS record, `quiz-0.quiz-pods.<ns>.svc.cluster.local`, that stays valid when the pod moves and gets a new IP. SRV records let members discover their peers.

### 16.2 Understanding StatefulSet behavior
- **Replacing missing pods:** a recreated pod gets the same name and is reattached to the same PVC.
- **Node failures:** the controller won't create a replacement while the old pod might still be running, since two pods with one identity could corrupt data (at-most-one semantics).
  - Someone has to confirm the node is gone: delete the Node, force-delete the pod (`--grace-period=0 --force`), or rely on non-graceful node shutdown handling (an out-of-service taint).
- **Scaling:** scaling up adds the next ordinal. Scaling down removes the highest ordinal first.
- **PVC retention policy** (`persistentVolumeClaimRetentionPolicy`): `whenScaled` and `whenDeleted` can each be `Retain` (default) or `Delete`.
- **Pod management policy:**
  - `OrderedReady` (default): pods are created in order 0→N, each waiting for the previous one to be ready, and deleted in reverse. A stuck pod blocks scaling.
  - `Parallel`: all at once. Faster, and fine for most clustered apps.

### 16.3 Updating a StatefulSet
- **RollingUpdate:** pods are replaced one at a time from the highest ordinal down, each waiting for the previous one to be ready. `maxUnavailable` can speed this up.
- **Partition:** `rollingUpdate.partition: K` updates only pods with ordinal ≥ K. This allows staged or canary updates; lower K step by step to continue.
- **OnDelete:** the controller never replaces pods on its own. You delete each pod when it's safe, and it comes back with the new template.

### 16.4 Managing stateful applications with Kubernetes Operators
- StatefulSets don't know app-level procedures such as cluster membership, leader election, backups and version upgrades.
- An **Operator** is a custom resource definition plus a controller that encodes operational knowledge. You create, say, a database custom object, and the operator creates the StatefulSet, Services and Secrets and runs day-2 tasks.
- **Book example:** the MongoDB Community Operator. Install the CRDs and operator, create a MongoDB custom resource, and get a replica set.

---

## 17. Deploying per-node workloads with DaemonSets

### 17.1 Introducing DaemonSets
- A **DaemonSet** runs one pod on every eligible node. It adds a pod when a node joins and removes it when the node leaves.
- **Uses:** log collectors, monitoring exporters, CNI and network agents, kube-proxy, storage (CSI node plugins), node configuration.
- The spec looks like a Deployment's without `replicas`. The DaemonSet controller places the pods by setting node affinity, and the scheduler still binds them.
- **Subset of nodes:** a `nodeSelector` (or node affinity) in the template. Relabelling a node adds or removes its daemon pod.
- **Control plane nodes** are tainted, so daemon pods need a matching **toleration** to run there.
- **Updates:**
  - `RollingUpdate` (default) with `maxUnavailable` (default 1) and optionally `maxSurge`, which can only be used with `maxUnavailable: 0`.
  - `OnDelete` for manual updates.
- **Delete:** cascades to the daemon pods.

### 17.2 Special features in pods running node agents and daemons
- **Kernel access:** `securityContext.privileged: true`, or better, only the needed `capabilities.add` (for example `NET_ADMIN`, `SYS_TIME`).
- **Node filesystem:** hostPath volumes (`/var/log`, `/proc`, `/sys`, container runtime sockets).
- **Node namespaces:** `hostNetwork: true` (use the node's network stack and IP), `hostPID: true`, `hostIPC: true`.
- **Critical pods:** set a high `priorityClassName`, such as `system-node-critical` or your own PriorityClass, so ordinary pods are evicted first when the node runs short.

### 17.3 Communicating with the local daemon Pod
- **hostPort:** the container port is also bound on the node's IP. Clients reach `$(NODE_IP):port`, with the node IP injected through the Downward API (`status.hostIP`). Only one pod per node can use a given hostPort.
- **hostNetwork:** the daemon listens directly on the node's interfaces, reached the same way through the node IP.
- **Local Service:** a regular Service with `internalTrafficPolicy: Local`, so every client reaches the daemon on its own node through a normal DNS name. It's the cleanest option because no host network access is needed.

---

## 18. Batch processing with Jobs and CronJobs

### 18.1 Running tasks with the Job resource
- A **Job** runs pods until they **complete successfully**, unlike Deployments, which keep pods running forever.
- The template's `restartPolicy` must be `OnFailure` or `Never`. If a node fails, the Job recreates the pod elsewhere.
  ```yaml
  apiVersion: batch/v1
  kind: Job
  metadata: { name: report }
  spec:
    completions: 5
    parallelism: 2
    backoffLimit: 4
    activeDeadlineSeconds: 600
    ttlSecondsAfterFinished: 3600
    template:
      spec:
        restartPolicy: OnFailure
        containers: [{ name: run, image: example/report }]
  ```
- **Status:** `kubectl get jobs` shows COMPLETIONS (for example `3/5`) and DURATION. The conditions are `Complete`, `Failed`, `SuccessCriteriaMet` and `FailureTarget`.
- **Running multiple times:** `completions` is the number of successes needed; `parallelism` is how many pods run at once. Parallelism can be changed while the Job is running.
- **Failure handling:**
  - With `restartPolicy: OnFailure`, the kubelet restarts the container in the same pod.
  - With `Never`, the Job controller creates a new pod.
  - `backoffLimit` caps the total retries, after which the Job is `Failed`. `activeDeadlineSeconds` caps the total run time.
  - `podFailurePolicy` sets rules by exit code or pod condition: `FailJob`, `Ignore` (for example after a disruption), `Count`, or `FailIndex`.
- **Parameterizing pods:**
  - `completionMode: Indexed`: each pod gets an index from 0 to completions−1 in the `JOB_COMPLETION_INDEX` env var and the hostname, and processes its own slice of the data.
  - `backoffLimitPerIndex` and `maxFailedIndexes` handle failures per index.
  - `successPolicy` can declare the Job done once certain indexes succeed.
- **Work queues:**
  - Coarse: one item per pod. Set `completions` to the item count.
  - Fine: each pod drains a shared queue (such as Redis or RabbitMQ) and exits when it's empty. Leave `completions` unset and set `parallelism`. Kubernetes doesn't provide the queue.
- **Pods talking to each other:** an Indexed Job plus a headless Service gives stable hostnames (`job-0.svc`) for MPI-style or distributed training work.
- **Sidecars in Jobs:** a sidecar that never exits would keep the Job from finishing. Make it a **native sidecar** (an init container with `restartPolicy: Always`) and it's stopped automatically when the main container completes.

### 18.2 Scheduling Jobs with CronJobs
- A **CronJob** creates Jobs on a schedule from a `jobTemplate`.
  ```yaml
  apiVersion: batch/v1
  kind: CronJob
  metadata: { name: nightly }
  spec:
    schedule: "0 3 * * *"          # min hour day-of-month month day-of-week
    timeZone: Europe/Amsterdam
    concurrencyPolicy: Forbid
    startingDeadlineSeconds: 300
    successfulJobsHistoryLimit: 3
    failedJobsHistoryLimit: 1
    jobTemplate:
      spec:
        template: { spec: { restartPolicy: OnFailure, containers: [ ... ] } }
  ```
- **Schedule:** standard five-field crontab syntax, plus macros like `@hourly` and `@daily`. `timeZone` uses IANA names; without it the controller's time zone is used.
- **Suspend:** `spec.suspend: true` pauses new runs without deleting the CronJob. You can also trigger a run by hand: `kubectl create job --from=cronjob/nightly manual-1`.
- **Cleanup:** history limits keep only the last N successful and failed Jobs. `ttlSecondsAfterFinished` in the Job template deletes them by age.
- **startingDeadlineSeconds:** if a run can't start within this window (the controller was down, or the run was blocked), it's skipped and counted as missed. After more than 100 missed runs, the CronJob stops scheduling.
- **concurrencyPolicy:**
  - `Allow` (default): runs can overlap.
  - `Forbid`: skip a run if the previous one is still going.
  - `Replace`: cancel the running Job and start the new one.
- **Delete:** deleting a CronJob cascades to its Jobs and their pods.
