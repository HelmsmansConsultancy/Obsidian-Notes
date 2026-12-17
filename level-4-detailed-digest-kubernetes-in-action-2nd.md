# Kubernetes in Action, Second Edition: Level 4 extract (detailed digest)

*Marko Lukša and Kevin Conner, Manning. Personal study notes, based on a full read of the book and written in my own words. Each section walks through the book's examples and reasoning. Code is condensed and paraphrased rather than copied from the book's listings. Each chapter ends with space for my own notes and questions.*

**Running example:** the book builds up "Kiada" (Kubernetes in Action Demo), a small Node.js web app. Later chapters add a Quote service and a Quiz service (backed by MongoDB) and run them as one suite, mostly in a `kiada` namespace.

---

# Part 1: Getting started

## 1. Introducing Kubernetes

**Framing.** At its core, Kubernetes is an API plus a set of fairly simple controllers. Together they decide where apps run, restart them when they fail and keep them reachable. It works in the same space as Docker Compose, Nomad or plain VMs but automates far more. This book is about using Kubernetes on a development cluster. Running production clusters (control-plane HA, security, installation, add-ons) is left to a follow-up volume.

### 1.1 Introducing Kubernetes
- **The name:** Greek for helmsman. The helmsman steers and reports back while the captain (you) decides where to go. People also write "Kube" or "K8s" (8 letters left out).
- **In a nutshell:**
  - *Abstracts the infrastructure:* apps and the people deploying them stop dealing with individual computers.
  - *Standardizes deployment:* the same manifest works on a laptop, in an on-prem data center or on any cloud.
  - *Declarative:* you describe the components, and Kubernetes turns the description into running components. When you change the description, it starts what you added and stops what you removed.
  - *Takes over day-to-day management:* it restarts crashed apps and moves them off failed hardware. Engineers act as officers making high-level decisions while Kubernetes steers.
- **Project history:** Google ran everything in containers (about 2 billion container starts a week as early as 2014), first on the internal systems Borg and then Omega. Besides making management possible, they raised utilization, which saves millions at that scale. Kubernetes was open-sourced in 2014, Red Hat joined early, and commercial distributions followed (OpenShift, Rancher and others). The CNCF, part of the Linux Foundation, now hosts the surrounding ecosystem and runs the KubeCon conferences.
- **Why it's popular:**
  1. *Microservices:* a monolith can be managed by hand, but dozens or hundreds of separately released services with conflicting dependencies need automation. Containers solve the dependency clash, and Kubernetes handles the sheer number of services.
  2. *DevOps:* developers now share responsibility for running software but don't want to deal with servers. Kubernetes hides them.
  3. *A standard cloud API:* every major cloud offers Kubernetes, so apps built on its API can move between providers, which reduces lock-in.

### 1.2 Understanding Kubernetes
- **An OS for the cluster:** just as an OS schedules processes onto CPUs and stands between apps and hardware, Kubernetes schedules app components onto machines. It provides as platform features what apps would otherwise build themselves: service discovery, horizontal scaling, load balancing, self-healing and leader election.
- **Two planes:**
  - The **control plane** (master nodes) is the brain. One node is fine for development; HA needs at least 3.
  - The **workload plane** (worker nodes) is where apps run. It is sometimes called the data plane, which the author thinks is misleading.
- **One deployment surface:** all workers together form one place to deploy to. This doesn't mean one app can span several small machines; each instance still has to fit on a single node. It just means you don't care which node it lands on, and Kubernetes may move it.
- **Benefits in detail:**
  - *Self-service deployment:* developers don't need admins to pick a server. The scheduler matches resource needs to free capacity.
  - *Lower cost:* because apps can be moved, they can be packed tightly. A computer finds good combinations far better than a person.
  - *Automatic scaling:* it scales instances on metrics, and in the cloud it can add or remove nodes through the provider's API.
  - *Self-healing:* it restarts crashing apps, even one that leaks memory and dies every few hours. Hardware failure becomes routine. Example: 100 nodes with a 100-day MTBF means about one node failure a day, and Kubernetes moves the workloads so nobody gets woken at night if there's spare capacity.
  - *Simpler development:* discovery, leader election and central config come from the platform. Apps can stay unaware of Kubernetes, or query and change it through the API.
- **Architecture:**
  - Control plane components:
    - **API server:** the RESTful API. It is stateless.
    - **etcd:** stores all objects. Only the API server talks to it.
    - **Scheduler:** picks a node for each app instance.
    - **Controllers:** bring objects to life, mostly by creating other objects. Some talk to external systems such as the cloud provider.
  - Worker node components:
    - **kubelet:** the node agent. It runs apps through the runtime and reports status.
    - **Container runtime:** Docker or another CRI-compatible runtime.
    - **kube-proxy:** load-balances traffic between apps.
  - Add-ons: DNS, network plugins, logging agents.
  - Node components talk only to the API server, never directly to each other.
- **How an app gets deployed** (figure 1.14: a manifest with 2 Deployments and 2 Services):
  1. kubectl splits the manifest into objects and sends a POST or PUT for each. The API server validates them, stores them in etcd and notifies watchers.
  2. A controller sees each Deployment and creates one object per instance (as many as the replica count).
  3. The scheduler, itself a kind of controller, assigns a node to each instance by updating the object.
  4. The kubelet on that node, also a controller, tells the runtime to start the container.
  5. kube-proxy sets up a load balancer for each Service once the instances are ready.
  6. Kubelets restart failed apps and report status, and controllers move instances to healthy nodes when a node fails.
- **Teaching approach:** the author explains what something does and how to use it first, and how it works inside later, like learning to drive before learning the engine.

### 1.3 Introducing Kubernetes into your organization
- **Where to run it:**
  - *On-prem:* sometimes required by regulation. Usually self-managed, and scaling is harder.
  - *Cloud:* elastic. Kubernetes can add VMs and remove idle nodes.
  - *Hybrid:* run on-prem and burst into the cloud for rare peaks. Multi-cloud setups can use one control plane or one per location.
- **Manage it yourself?** The community answer is a firm no unless you know its internals well. Running production clusters is a multibillion-dollar industry, so talk to people who have done it. Using Kubernetes is about ten times easier than managing it. Managed options include GKE, AKS, EKS, IBM Cloud, OpenShift, VMware and Alibaba ACK. The book uses a local cluster and GKE.
- **Vanilla or extended:** upstream is cutting-edge but less stable and has weaker security defaults. Enterprise distributions such as OpenShift and Rancher add hardening and extra object types (for example user objects) and tooling, but usually trail upstream by one or two versions. The author considers that a fair trade.
- **Should you use it at all?**
  - A monolith doesn't need it.
  - The rule of thumb: fewer than 5 microservices, probably not; more than 20, probably yes; in between, weigh other factors.
  - Engineers will spend time learning it, developers included, even though only ops strictly need to.
  - Expect higher costs at first: training, hiring, tools and the hardware Kubernetes itself uses.

### My notes and questions
- 
---

## 2. Understanding containers and containerized applications

**Framing.** Kubernetes manages containers, so the chapter explains what a container is, how it compares to a VM, how to build, ship and run an image with Docker, and which kernel features make isolation possible.

### 2.1 Introducing containers
- **Why not one VM per service?** Each VM costs resources *and* has to be configured and managed separately. With hundreds of microservice instances, that overhead in hardware and people becomes too much.
- **Containers vs VMs:**
  - *Overhead:* a VM runs a whole guest OS with its own system processes. A container is one more process on the host OS, so it adds almost nothing. That's why VMs tend to hold several apps each, while containers hold one. **Never put several apps in one container**: tooling, Kubernetes included, assumes one app per container.
  - *Start-up:* only the app process starts, with no OS to boot.
  - *Isolation:* VM apps make syscalls to their own guest kernel, and the hypervisor (type 1 runs without a host OS, type 2 runs on one) maps virtual CPUs to physical ones. Containers all call the single host kernel, so no CPU virtualization is needed.
  - The book compares three setups: bare metal (no isolation), VMs (apps inside one VM share a kernel, separate VMs are strongly isolated), and containers (the kernel isolates each app, and each sees only a slice of the hardware).
  - *Security trade-off:* a kernel bug could let one container read another's memory. VMs share only hardware, and only separate physical machines give full isolation. Containers also share memory, so set memory limits or one container can starve the others or push their data to swap.
- **Docker concepts:**
  - An **image** is the app's whole filesystem plus metadata (which executable to run, ports and so on).
  - A **registry** is where images are pushed and pulled, either public or private.
  - A **container** is a process started from an image, isolated from the host and usually resource-limited.
  - Workflow: `docker build` on the laptop, `docker push` to a registry, `docker run` on the server, which pulls the image if needed.
- **Why it's portable:** the app sees only the image's files (plus any mounts), so the host's distribution and libraries don't matter. It's like a VM image without the full OS.
- **Layers and copy-on-write:**
  - Images are stacks of thin layers that are shared between images and stored or downloaded only once.
  - A container adds its own read/write layer. Modifying a file from a read-only layer copies the whole file up first, so changes never leak into other containers.
  - Deleting a file only hides it, so the image doesn't shrink. **Warning:** even `chmod`/`chown` on a large file copies all of it into the new layer, and the image can balloon.
- **Portability limits:** the kernel isn't part of the image, so an app that needs a particular kernel version or module breaks on hosts that lack it. The CPU architecture must match too: an x86 image won't run on ARM without emulation.
- **Hello world:** install Docker (on Linux directly; on Mac or Windows, Docker Desktop runs a Linux VM, so set it to Linux containers). Podman works as a drop-in replacement. `docker run busybox echo "Hello World"`: the CLI asks the daemon, the daemon pulls busybox from Docker Hub if it isn't cached, creates the container and runs echo, then the container stops. busybox is one binary that bundles many UNIX tools.
- **Other images and tags:**
  - `docker run redis:alpine`; images from other registries are prefixed with the host (`quay.io/...`).
  - Tags mark versions and variants (`7.4.1-bookworm` vs `7.4.1-alpine`, where Alpine is a 3 MB base). Without a tag, `latest` is assumed.
  - `docker run` pulls only when the image isn't cached, so `latest` means "latest as of the first pull".
- **OCI and CRI:**
  - Docker doesn't do the isolation; the kernel does, and Docker is one tool that drives it.
  - The OCI defines standard image and runtime specs.
  - Kubernetes talks to any runtime through the CRI. CRI-O (lightweight, built for Kubernetes) and containerd (from Docker) are the common ones.
  - Images built with Docker run on any OCI-compliant runtime.

### 2.2 Deploying the Kubernetes in Action demo application (Kiada)
- **What Kiada does:** a web app that shows a quote from the book, a pop-quiz question and information about the request.
  - Architecture: the browser loads HTML from the Kiada Node.js app, then its JavaScript calls the **Quote** and **Quiz** REST services directly (each with its own DB).
  - There's deliberately no API gateway, so the book can show the problems of exposing many separate services.
- **Plain-text mode:**
  - `/text` returns a terminal-friendly response, `/html` the web page. For `/`, the app checks the Accept header and redirects browsers to `/html`.
  - In text mode the *Node.js server* calls Quote and Quiz from inside the cluster, while in HTML mode the browser calls them from outside. So the services must be exposed both internally and externally, which sets up the later chapters on Services and Ingress.
- **Version 0.1** returns only the app version, the server hostname and the client IP. The code is in `Chapter02/kiada-0.1`: `app.js`, `html/index.html` and `index.txt` templates.
- **Dockerfile** (condensed): start from a `node:*-alpine` base, copy `app.js` and the `html/` folder in, and set the entrypoint to run node on app.js.
  - Why that base image: it already contains Node. You could start from fedora or ubuntu and install Node yourself, and some organizations require a specific base image.
- **Build:** `docker build -t kiada:latest .`. The `.` is the *build context*. The CLI uploads the whole directory to the daemon, which may be in a VM or on a remote host, so keep the directory lean.
  - The daemon pulls the base image, then runs each directive in a temporary container. Every directive produces a new layer and intermediate image, and the last one gets the tag.
- **Layers:** `docker history kiada:latest` shows your three layers (two COPYs plus the ENTRYPOINT metadata layer) above the node image's own layers.
  - **Tip:** clean up temporary files *in the same* `RUN` that creates them. Deleting them in a later RUN doesn't shrink the image.
- **Run:** `docker run --name kiada-container -p 1234:8080 -d kiada` runs detached and maps host port 1234 to container port 8080. On Mac or Windows the port is on the Linux VM, which Docker Desktop forwards.
  - `curl localhost:1234` returns the container ID as the hostname.
- **Inspect:** `docker ps` (ID, image, command, status, ports), `docker inspect` (full JSON including the IP), `docker logs` (captured stdout and stderr).
- **Distribute:** retag with your Docker Hub ID (`docker tag kiada <id>/kiada:0.1`, which is the same image ID under two names), `docker login`, then `docker push`. Any Docker host can then run it.
- **Lifecycle:**
  - `docker stop` sends a termination signal and kills the process if it doesn't exit in time. The container stops when its top process ends.
  - `docker ps -a` lists stopped containers; `docker start` resumes one.
  - `docker rm` deletes the container but keeps the image. `docker rmi` and `docker image prune` free disk space.

### 2.3 Understanding containers
- **Linux namespaces** split the system's resources into separate "buckets", and a process only sees its own. The types:
  - mnt (mount points), pid (process IDs), net (network devices, stacks, ports), ipc (inter-process communication), uts (hostname and NIS domain), user (user and group IDs), time (clock offsets), cgroup (cgroup root).
- **Network namespace walkthrough:** create two interfaces and a new namespace, move the interfaces into it, rename them to `eth0` and `lo` (names only need to be unique per namespace), then start the process there. The process can't tell whether it's in a container, a VM or on bare metal.
- **UTS:** separate UTS namespaces make two processes see different hostnames, as if on different machines.
- **What a container really is:** just a process with its own set of namespaces, one per type. Some namespaces can be *shared*. Two processes can share net and UTS (same interfaces, can talk over localhost, same hostname) but have separate mount namespaces. That's exactly how containers in a pod work (next chapter). It also explains debugging by running a host tool inside a container's network namespace only.
- **Exploring a running container:**
  - `docker exec -it kiada-container sh` runs a shell as an extra process with the same namespaces. `-i` keeps input open and `-t` gives a terminal; you need both. Production images often have no shell at all.
  - `ps aux` inside shows only `node app.js` as **PID 1**, plus the shell. On the host, the same node process has a large PID. The container's PID namespace is a subtree of the host's process tree, so each process has two PIDs.
  - On Mac or Windows you have to look inside the Docker Desktop VM (`wsl -d docker-desktop`, or a privileged chroot container).
  - `ls /` shows only the image's files plus anything created at runtime. The host filesystem is invisible, which is good if the app is compromised.
- **cgroups** limit, account for and isolate the *amount* of CPU, memory, disk and network a process uses; namespaces only control what it can see. Docker options are just cgroup settings:
  - CPU: `--cpuset-cpus="1,2"` pins cores; `--cpus="0.5"` gives half a core. Also `--cpu-period`, `--cpu-quota`, `--cpu-shares`.
  - Memory: `--memory="100m"`. Also `--memory-reservation`, `--memory-swap`, `--memory-swappiness`.
- **Stronger isolation:** containers still share one kernel. A rogue one could, for example, change the system clock for everyone. Syscalls can do almost anything.
  - **Privileged containers** (`--privileged`) can make any syscall. Use only for trusted software that truly needs it.
  - **Capabilities** split root's powers: `CAP_NET_ADMIN`, `CAP_NET_BIND_SERVICE` (ports below 1024), `CAP_SYS_TIME`. Docker and Kubernetes drop all but a typical default set. Follow least privilege.
  - **seccomp** profiles (JSON) list exactly which syscalls are allowed.
  - **SELinux** (labels on subjects and objects) and **AppArmor** (path-based, per process) add mandatory access control.
  - For now, understanding namespaces is enough.

### My notes and questions
- 
---

## 3. Deploying your first application on Kubernetes

**Framing.** Get a cluster (local or managed), connect kubectl to it, then deploy, expose and scale the Kiada container from chapter 2 using three imperative commands. The point is to see the Deployment, Pod and Service objects before learning to write manifests.

### 3.1 Deploying a Kubernetes cluster
- A real multi-node install needs several machines and working container networking, which is hard for beginners. Managed options include GKE, EKS, AKS, IBM, Oracle, DigitalOcean and Alibaba.
- Suggested starting points: Docker Desktop, Minikube, kind or GKE. The author uses **kind** day to day because it's the lightest, but recommends trying several.
- **Docker Desktop:**
  - Turn on "Enable Kubernetes" in Settings for a single-node cluster. Its Kubernetes version may lag behind the other options.
  - The control plane runs as containers, hidden unless you tick "Show system containers". The kubelet runs directly in the Linux VM.
  - To look around inside the VM (there's no ssh), run a privileged alpine container that uses the host's net, ipc, uts and pid namespaces, mounts `/` at `/host` and `chroot`s into it. That's effectively a shell on the VM.
- **Minikube:**
  - A single binary (brew, Windows installer, or .deb/.rpm). `minikube start` downloads a VM image and the component images.
  - It needs either a hypervisor such as VirtualBox or Docker. On Linux, `--vm-driver none` installs straight onto the host.
  - `minikube status` reports host, kubelet, apiserver and kubeconfig state. It writes the kubeconfig but doesn't install kubectl.
  - `minikube ssh` gets you into the node. `eval $(minikube docker-env)` points your local docker CLI at the node.
- **kind (Kubernetes in Docker):**
  - Each node is a container, so **multi-node clusters** are easy. App containers run inside the node containers.
  - Everything is ultimately a host process, which makes debugging easy. The author uses `nsenter` to run tools like Wireshark, or even a browser, inside an app container's network namespace.
  - Beginners might prefer Minikube; kind is for the adventurous.
  - Install the binary. `kind create cluster` makes one node. For more, pass a small config with a `nodes:` list (one `control-plane` role and two `worker` roles) using `--config`.
  - `kind get nodes` or `docker ps` lists the nodes. `docker exec -it kind-control-plane bash` gets you in. Nodes use **CRI-O**, so use `crictl ps` instead of `docker ps` there (you'll see coredns, kube-proxy, kindnet, kube-apiserver...).
- **GKE:**
  - Setup: Google account, create a project, enable billing (free trial credit available), install the gcloud SDK.
  - Pick a zone (`gcloud config set compute/zone europe-west3-c`), then `gcloud container clusters create kiada --num-nodes 3`.
  - If you set a region instead of a zone, `--num-nodes` means nodes *per zone*.
  - The nodes are GCE VMs (`gcloud compute instances list`). The control plane runs on Google's machines and you can't reach it.
  - **Save money:** `gcloud container clusters resize kiada --size 0`. Objects are kept, and pods come back when you scale up. The API stays usable even with no nodes.
  - `gcloud compute ssh <node>` logs into a node.
- **EKS:** `eksctl create cluster --name kiada --region eu-central-1 --nodes 3 --ssh-access`. The last flag imports your SSH key to the nodes.
- **From scratch:** don't, until you understand Kubernetes well. Once kubeadm has worked for you a couple of times, *Kubernetes the Hard Way* is a great learning exercise.

### 3.2 Interacting with Kubernetes
- kubectl talks **only to the API server**. The control plane then drives everything else.
- **Install:** download the binary (curl from dl.k8s.io, `brew install kubectl`, or kubectl.exe on Windows). `--help` works on every command.
- **Alias and completion:**
  - `alias k=kubectl` (doskey or set-alias on Windows). gcloud can install a `k` binary for you.
  - `source <(kubectl completion bash)` (also zsh, fish, PowerShell) completes commands and object names.
  - For the alias, also run `complete -o default -F __start_kubectl k`.
- **kubeconfig:** `~/.kube/config` by default, written by Docker Desktop, Minikube and GKE. You can point elsewhere with `export KUBECONFIG=...`.
- **First commands:**
  - `kubectl cluster-info` shows the API server and cluster DNS URLs.
  - `kubectl get nodes` gives a summary list.
  - `kubectl describe node <name>` gives the details: status, resources, system info and the pods on the node. With no name, it describes all of them, which is handy when there's only one.
- **Dashboard:**
  - Shows objects in context, lets you edit them and shows the equivalent kubectl command, but it lags behind kubectl.
  - On Docker Desktop: install it from its manifest, run `kubectl proxy`, open the proxy URL and log in with a token from the dashboard's secret.
  - On Minikube: `minikube dashboard`.
  - GKE and other clouds have their own consoles instead.

### 3.3 Running your first application on Kubernetes
- **Deploy imperatively:** `kubectl create deployment kiada --image=luksa/kiada:0.1`. The image must be publicly pullable for now; registry credentials come in chapter 8. This stores your *desired state* in the API.
  - `kubectl get deployments` shows READY 0/1 at first.
  - `kubectl get containers` fails because there's no Container object.
- **Pods:** the smallest deployable unit is the **pod**, a group of co-located containers on one node that share some namespaces (network, UTS and possibly others).
  - Think of each pod as its own logical computer with its own IP, hostname and processes. Pods can't see each other's processes, even on the same node.
  - `kubectl get pods` shows `kiada-<hash>-<id>` as Pending while the image is pulled, then Running.
  - Troubleshoot with `kubectl describe pod` and the events at the bottom: Scheduled, Pulling, Pulled, Created, Started.
- **Behind the scenes:** kubectl POSTs the Deployment. Kubernetes creates a Pod object from it, the scheduler assigns the pod to a node, and that node's kubelet has the runtime pull the image and start the container.
  - *Scheduling* means assigning to a node, and the pod runs right away. Unlike an OS process, a pod never migrates; if it fails, a *new* pod may replace it.
- **Expose:** pod IPs are internal to the cluster, so create a Service. `kubectl expose deployment kiada --type=LoadBalancer --port 8080` creates a Service named after the Deployment.
  - `kubectl get svc` shows TYPE, CLUSTER-IP, EXTERNAL-IP (`<pending>` at first) and PORT(S) such as `8080:30838/TCP`. Short names: `po`, `no`, `deploy`, `svc`. `kubectl api-resources` lists every type with its short name.
  - Kubernetes doesn't supply the load balancer. In the cloud it asks the provider for one and records the IP. Then `curl <ext-ip>:8080` works from anywhere: two commands to publish an app worldwide.
  - Docker Desktop reports `localhost` as the external IP. Minikube creates no load balancer.
- **Node port fallback:** every LoadBalancer Service also gets a **node port** (30838 in the example) that's open on *every* node and forwards to the service, even from a node that runs no pod.
  - Find a node IP with `kubectl get nodes -o wide`, then `curl <nodeIP>:<nodePort>`.
  - Cloud firewalls may block node ports, so prefer the load balancer there.
  - Minikube: `minikube service kiada [--url]`. Docker Desktop: reach the node port from inside the VM.
- **Scale:** `kubectl scale deployment kiada --replicas=3`. You set a new *desired state*, not an instruction to "add two". Kubernetes compares desired with actual and reconciles the difference. This is the core principle of Kubernetes.
  - The command looks imperative but just edits the Deployment object.
  - The result is three pods with one container each. `kubectl get pods -o wide` shows the IPs and nodes. The scheduler usually spreads pods out, depending on its configuration.
  - Which node a pod lands on doesn't matter: same image, its own IP reachable from anywhere, and requested resources honored. That's why the default output doesn't show the node.
  - **The app itself must support horizontal scaling.** Kubernetes only makes replicating it easy.
- **Load balancing:** repeated `curl`s hit different pods in random order, so the Service itself balances.
  - In the cloud there are *two* load balancers: the provider's spreads traffic across nodes, then the Service spreads it across pods. Nodes without a pod forward to pods elsewhere. Details in chapter 11.
- **Logical vs physical view:** the physical view (nodes, load balancers) differs from cluster to cluster. The logical view is always the same: a Deployment (image plus replica count), Pods (one per replica, each with an IP) and a Service (one entry point with an internal and possibly external IP). There are objects in between that come later.
  - *Pods* are the essential part. Kubernetes keeps their containers running until the Pod object is deleted.
  - *Deployment* keeps the actual pod count equal to the desired count. It replaces pods that are deleted or whose node stops reporting. You could create pods yourself, but you'd have to name them uniquely and watch them by hand.
  - *Service:* pods are **ephemeral**. They vanish when nodes fail, when someone deletes them or when they're evicted, and a replacement gets a new IP. A Service's IP is stable for its whole lifetime, so clients should always connect through the service, even when there's only one pod.

### My notes and questions
- 
---

## 4. Navigating the Kubernetes API and object model

**Framing.** Everything you and the cluster's own components do goes through API objects: apps, config, load balancers, nodes, storage, permissions. This chapter covers the traits all objects share, using **Node** and **Event** objects as examples.

### 4.1 Getting familiar with the Kubernetes API
- **Style:** an HTTP REST API where create, read, update and delete map to POST, GET, PUT/PATCH and DELETE on resources. (REST comes from Roy Fielding's dissertation.)
- **Resource vs object:**
  - A resource is a URI. The collection URI (for example a deployments path) lists all instances, and each instance has its own URI for GET or PUT.
  - So one object can be reached through several resources. Up to Kubernetes 1.15, Deployments were served under both `apps/v1` and `extensions/v1beta1`: one set of objects shown two ways, created through one and readable through the other.
  - Some resources have no object behind them at all. POSTing to `subjectaccessreviews` returns whether a subject may perform an action, and stores nothing.
  - Analogy: resources are *views* and object types are *tables*. The book says "objects" to avoid confusion with compute resources such as CPU.
- **Representation:** JSON by default, YAML on request, and the same formats for writes.
- **The four parts of a manifest:**
  1. **Type metadata:** `apiVersion` (the group and version) and `kind`.
  2. **Object metadata:** name, creation time, owner and so on. The fields are the same for every kind.
  3. **spec:** the desired state, with fields that differ per kind (for a pod: containers, volumes...).
  4. **status:** the actual state (for a pod: conditions, container states, IP, node).
  - GET always returns the whole object, and PUT sends the whole object.
- **Who reads spec and writes status?** **Controllers.** Usually there's one per kind; for example, the deployment controller handles Deployments. Each one reads the spec, acts in or outside the cluster, and writes back the status. You talk to Kubernetes through objects, and controllers report back through the same objects.
- Objects that only hold static data have no spec or status and no controller. Event is one example.

### 4.2 Examining an object's individual properties
- **Node objects:** one per machine. On the kind cluster that's one control plane and two workers. Unusually, the **kubelet registers the Node** itself when a machine joins, and users may edit only parts of its spec.
- **Full manifest:** `kubectl get node <name> -o yaml` (or `-o json`):
  - Type metadata: `apiVersion: v1`, `kind: Node`.
  - Metadata: annotations, creationTimestamp, labels, name, resourceVersion, uid...
  - Spec (short for nodes): `podCIDR(s)`, the IP range for this node's pods, and `taints`. For example, the control plane carries a NoSchedule taint (explained later).
  - Status: addresses (InternalIP, Hostname), capacity and allocatable (CPU, memory, ephemeral storage, hugepages, max pods, which is 110 in the example), conditions, the kubelet port, cached images, and nodeInfo (architecture, runtime version, kernel, kubelet and kube-proxy versions, OS image).
- **Calling the API directly:** the API server uses TLS and needs a certificate or token. `kubectl proxy` serves it as plain HTTP on `127.0.0.1:8001`, so you can open the node's API path in a browser or with curl.
- **apiVersion** now holds the *group* as well as the version, for example `apps/v1` for Deployments. Nodes are in the core group, which is left out, so theirs is just `v1`.
- **Looking up fields:** use the API reference or **`kubectl explain`**:
  - `kubectl explain nodes` describes the kind and lists its top-level fields.
  - `kubectl explain node.spec` drills down.
  - `--api-version` picks another version, since versions can differ in fields and defaults.
  - `kubectl explain pods --recursive` prints the whole field tree without descriptions.
- **Status conditions:** found in many kinds and the go-to place when troubleshooting.
  - Each has a `type`, a `status` (True, False or Unknown), a machine-facing `reason`, a human-facing `message`, `lastTransitionTime` (when the status last changed) and `lastHeartbeatTime` (the last update received).
  - Node conditions: **Ready** (the most important: can it accept pods?) plus MemoryPressure, DiskPressure and PIDPressure. Check these if apps on a node run out of resources or crash.
  - Tip: `-o json | jq .status.conditions` (or `yq` for YAML).
  - *Why a list of conditions instead of one state field?* Conditions are independent of each other, and new ones can be added without breaking clients that act on a single enum. Older kinds used a single field; most now use conditions.
  - Exercise: look at your Deployment, Service and Pod objects with `-o yaml`.
- **`kubectl describe node`** is friendlier and shows more: labels, annotations, taints, Unschedulable, Lease (holder and renew time), conditions, addresses, capacity and allocatable, system info, PodCIDR, the **non-terminated pods** on the node with their CPU and memory requests and limits, **allocated resources** (limits can add up past 100%, meaning overcommitted), and recent **events**.
  - The pod list and events aren't in the Node object. kubectl fetches them from other resources.
  - You may see no events unless the node restarted recently or is short of resources.

### 4.3 Observing cluster events via Event objects
- **Events:** while reconciling, controllers emit events of type **Normal** or **Warning**. Warnings usually mean something is blocking reconciliation, so watching them shows problems quickly.
- Events are ordinary API objects, kept separate from the object they're about, so they aren't in its YAML.
  - Each records which object it concerns and which controller sent it.
  - There are so many that they would weigh on etcd, so each **Event is deleted after one hour** by default. The retention period is an API server flag.
- **Listing:**
  - `kubectl get events` (short name `ev`) shows LAST SEEN, TYPE, REASON, OBJECT and MESSAGE. Many events mirror the node's conditions, plus extras such as "Starting" from the kubelet and kube-proxy.
  - `-o wide` adds the fields: name, type, reason, source (usually a controller), object, sub-object (for example which container), message, first and last seen, and count (how often it repeated).
  - Tip: run `kubectl get events` after every change during the exercises to see what happens underneath.
  - Show only problems with a field selector: `kubectl get ev --field-selector type=Warning`. To find the field name and its allowed values (Normal or Warning), run `kubectl explain events`.
- **Event YAML gripe:** Events have no spec or status, and the API returns fields **alphabetically**. So `kind`, `metadata` and `message` are scattered among `count`, `firstTimestamp`, `involvedObject`, `reason`, `source` and `type`, which is hard to read. Objects with spec and status only look tidy because "apiVersion, kind, metadata, spec, status" happens to be in alphabetical order. Nested fields are still sorted alphabetically. You just have to live with it.

### My notes and questions
- 
---

# Part 2: Running applications in Kubernetes

## 5. Running applications with pods

**Framing.** A pod is a running instance of your app and the central concept in Kubernetes. This chapter covers why pods exist, how to write one, how to talk to it and debug it, how sidecars and init containers work, and how to delete things.

### 5.1 Understanding pods
- A pod is a co-located group of containers. A single container per pod is common. A pod **never spans nodes**.
- **Why not several processes in one container?**
  - Tooling assumes one process. Logs come from stdout, so several processes would interleave their logs with no way to tell them apart.
  - The runtime only restarts the container when the *root* process dies. Child processes are the root process's problem.
  - So: one process per container.
- **How a pod groups containers:** by *sharing namespaces*.
  - All containers share the **network** namespace: one set of interfaces, one IP, one port space. Two containers can't bind the same port, but they can talk over localhost. Different pods never have port conflicts.
  - They share **UTS** (hostname) and **IPC**.
  - A **shared PID namespace** is opt-in per pod. Without it, containers can't see each other's processes or send them signals.
  - Each container always keeps its own **mount** namespace (filesystem). To share files, mount a common volume into both.
- **Organizing containers into pods:** think of a pod as a separate computer running one app. Pods cost almost nothing, so don't pack apps together.
  - *Frontend plus database example:* they can talk over the network, so they don't need the same host. In one pod, a two-node cluster would use only one node, which wastes resources.
  - *Scaling:* the pod is the unit of scaling, and Kubernetes replicates whole pods. Frontends and backends scale differently, and stateful databases often can't scale at all. Needing to scale something separately means it belongs in a separate pod.
- **Sidecars:** extra containers that complement a primary one, like a motorcycle sidecar; a pod can have several.
  - Examples: a reverse proxy adding HTTPS in front of an HTTP-only Node.js app; an agent that downloads content into the webroot of a web server through a shared volume; log rotators and collectors, data processors, protocol adapters.
  - A sidecar costs extra resources compared with changing the code, but it can be far cheaper when legacy code is hard to change, hard to build or has lost its source.
- **Decision checklist:** must they run on the same host? Be managed as one unit? Form one whole? Scale together? Fit on one node together? Only if all answers are yes do they go in one pod. **Default: separate pods.**

### 5.2 Creating pods from YAML or JSON files
- Manifests are usually YAML because it's friendlier and allows comments. Keep them in version control instead of writing deploy scripts. The book's manifests are on GitHub at luksa/kubernetes-in-action-2nd-edition.
- **A minimal pod** (`pod.kiada.yaml`, condensed): `apiVersion: v1`, `kind: Pod`, name `kiada`, and one container `kiada` running image `luksa/kiada:0.1` with containerPort 8080.
  - It's short only because metadata and status are filled in once created.
  - Tip: `kubectl run kiada --image=... --dry-run=client -o yaml > pod.yaml` generates a starting manifest. Use `kubectl explain pods` to find more fields.
- **Create or update:** `kubectl apply -f pod.kiada.yaml`. Re-apply after editing. Some pod fields are immutable, in which case delete and recreate.
  - `kubectl get po kiada -o yaml` shows the much bigger stored object: extra metadata, defaulted spec fields and a status.
- **Check it:** `kubectl get pod kiada` (READY, STATUS, RESTARTS), `-o wide`, `kubectl describe pod`, and `kubectl get events`, which shows in chronological order: Scheduled to node, Pulling, Pulled, Created, Started.

### 5.3 Interacting with the application and the pod
- **Find the pod IP:** `kubectl get pod kiada -o wide`. Pod IPs are normally reachable only inside the cluster.
- **Declare ports:** `ports` in the spec are *informational only*. Connections work whether they're listed or not, even if they're wrong. Still, always declare them so others know what's exposed, and **name them**, which Services can use later.
- **Ways to reach a pod:**
  1. *From a node:* every node can reach every pod. Log in (`docker exec` for kind, `minikube ssh`, `gcloud compute ssh`) and `curl <podIP>:8080`. It's the shortest path, so it's the best first test when debugging connectivity.
  2. *From a one-off client pod:* `kubectl run client-pod --image=curlimages/curl -it --restart=Never --rm -- curl <podIP>:8080`. This tests pod-to-pod reachability, which network policies may restrict. `--restart=Never` makes the pod Completed when curl exits; `--rm` deletes it.
  3. *Port forwarding:* `kubectl port-forward kiada 8080` (or `8888:8080` to use a different local port). Easiest during development, but the path is long: local proxy, API server, kubelet, then the pod's **loopback**. The app must listen on localhost, not only on eth0. It works for Services too.
  4. *Through the API server:* `kubectl get --raw /api/v1/namespaces/default/pods/kiada/proxy/<path>`. Quick for admins and developers, not for end users.
- **Logs:** containerized apps log to stdout and stderr. The runtime stores them (usually under `/var/log/containers`), and `kubectl logs kiada` shows them.
  - `-f` streams.
  - `--timestamps` adds the runtime's timestamp to each line, which helps when the app doesn't log times. Boolean flags can be given without a value.
  - `--since=2m`, `--since-time=<RFC3339>`, `--tail=10`.
  - One log file per container instance. A restart starts a new file and ends a running `-f`. `--previous`/`-p` shows the previous instance. Log rotation only shows the current file.
  - Logs are deleted with the pod, so you need central logging for anything permanent. For apps that log to files, use `kubectl cp` or `exec`.
- **Attach:** `kubectl attach` streams stdout and stderr, like `logs -f`.
  - With `-i` it also sends your **stdin**. The container must have `stdin: true` or the app only ever reads EOF.
  - Demo: Kiada 0.2 reads a status message from stdin and adds it to its responses. Run the `kiada-stdin` pod, `kubectl attach -i kiada-stdin`, type a message, and `curl` shows it.
  - `-t` also needs `tty: true` on the container. `stdinOnce: true` closes stdin after the first attach session.
- **Exec:** `kubectl exec kiada -- ps aux` shows node as PID 1. `kubectl exec kiada -- curl -s localhost:8080` works too.
  - `kubectl exec -it kiada -- bash` gives an interactive shell for `ls`, `ip link`, `ping` and so on.
  - If a tool is missing, copy it in or use an ephemeral container.
- **Copy files:** `kubectl cp kiada:html/index.html /tmp/index.html -c kiada`, and the reverse to copy back (refresh the browser to see the change).
  - `-c` is only needed for multi-container pods; the default container can be set with the `kubectl.kubernetes.io/default-container` annotation.
  - It needs `tar` in the image.
- **Ephemeral debug containers:** production images are often stripped down, sometimes without even a shell, to shrink the attack surface. Rebuilding an image for an intermittent bug that shows up after days is useless; you want to debug *that* pod now.
  - `kubectl debug kiada -it --image nicolaka/netshoot` adds a `debugger-xxxx` container (visible under `ephemeralContainers` in the pod spec). Run `tcpdump -i any` there while curling the app.
  - `kubectl debug` can also copy a pod with different images, or debug a *node* by running a pod in the node's namespaces.
  - To see processes across containers, set `shareProcessNamespace: true` in the pod spec. Then `ps aux` shows `/pause` as PID 1, plus node, envoy, the debug shell and so on. The **pause** container is a do-nothing process that holds the pod's namespaces.

### 5.4 Running multiple containers in a pod
- **Goal:** add HTTPS to Kiada without touching its code by putting an **Envoy** proxy (originally from Lyft, now a CNCF project) in a sidecar.
  - Envoy terminates TLS on **8443** and forwards plain HTTP to Node.js on `localhost:8080`. It also serves an **admin UI on 9901**.
  - Node.js still serves HTTP directly on 8080 on both interfaces.
  - Building TLS into the app would use fewer resources and save a hop, but the proxy is quicker and brings Envoy's other features.
- **Image:** `luksa/kiada-ssl-proxy:0.1` bundles `envoy.yaml`, a certificate and a private key for example.com. Chapter 8 shows how to inject these properly.
- **Pod `kiada-ssl`** (condensed): container `kiada` (image 0.2, port named `http` 8080) and container `envoy` (ports `https` 8443 and `admin` 9901). The port names exist for readers.
- **Using it:**
  - `kubectl port-forward kiada-ssl 8080 8443 9901`, then `curl https://localhost:8443 --insecure`.
  - Why `-k`: the cert is self-signed and for example.com, not localhost. The strict alternative is `--resolve example.com:8443:127.0.0.1 --cacert <crt>`.
  - Logs: `kubectl logs kiada-ssl -c kiada`, `-c envoy`, or `--all-containers`.
  - Exec: `kubectl exec -it kiada-ssl -c envoy -- bash`. Without `-c`, it uses the first container listed.

### 5.5 Running additional containers at pod startup
- Regular containers start **in parallel**, and there's no way to declare that one depends on another. **Init containers** (`spec.initContainers`) run **one at a time**, each must succeed, and only then do the regular containers start.
- **Uses:**
  - Prepare files in volumes: fetch certificates and keys, generate config, download data.
  - Set up the pod's network, which the main containers share.
  - Block until a precondition holds, such as a dependency becoming available.
  - Notify an external system that the pod is starting.
- **Why not do it in the main container?**
  - No need to rebuild the app image, and one init image can be reused across many apps (for example, infrastructure-wide setup).
  - Setup is guaranteed to finish before *any* main container starts.
  - **Security:** keep tools and secrets out of the main container. Example: a registration token lives only in the init container, so a file-read bug in the app can't leak it.
- **Example `kiada-init`:** `init-demo` (runs about 5 seconds, printing lines), then `network-check` (pings an IP, by default 1.1.1.1), then the `kiada` and `envoy` containers. Names must be unique across init and regular containers.
- **Watch it start:** `kubectl get pods -w` and `kubectl get events -w`.
  - Events show init-demo pulled and started, then network-check, then kiada and envoy started together.
  - Status goes Pending, `Init:0/2`, `Init:1/2`, `PodInitializing` (pulling the main images), then Running 2/2.
- **Inspect:** `kubectl logs kiada-init -c network-check` ("Host appears to be reachable"). You can `exec` into an init container only while it runs; `pod.kiada-init-slow.yaml` runs it for 60 seconds so you can try. In practice you do this when one hangs.
- **Native sidecars (Kubernetes 1.28+):** an init container with **`restartPolicy: Always`**.
  - It starts in its turn during the init phase, but Kubernetes doesn't wait for it to finish. The remaining init containers and then the regular containers start, and the sidecar keeps running (restarted if it exits) for the pod's whole life.
  - So it can serve **later init containers** as well, for example a proxy that all outbound traffic must pass through.
  - **Shutdown:** regular containers are told to stop first, and native sidecars only afterwards, **in reverse order** of the list. A network sidecar must outlive everything else, and a log sidecar must see the end of the other containers' logs.
  - It's odd that sidecars live in `initContainers`; that was done to avoid changing the API.
  - Example `kiada-native-sidecar`: init-demo, then `traffic-meter` (sidecar, logs bytes in and out every 10 seconds), then network-check, then kiada and envoy. Status shows 3/3 Running. Putting the meter *before* network-check means it captures the checker's traffic.
  - **When to make a sidecar native:** when the pod can't work without it, or it must start first or stop last. Envoy here can stay a regular container because starting and stopping alongside kiada is fine. **Batch pods (chapter 18) must use native sidecars**, or the sidecar keeps the pod from completing.

### 5.6 Deleting pods and other objects
- Deleting a pod stops its containers and removes its resources, logs included. Deleting a Deployment deletes its pods. Deleting a LoadBalancer Service releases the load balancer.
- **By name:** `kubectl delete po kiada` (or several names at once).
  - Status shows `Terminating` until the kubelet finishes. kubectl waits unless you pass `--wait=false`.
  - Unlike Docker, there's no stop-and-start-later. You delete and recreate.
- **By file:** `kubectl delete -f pod.kiada-ssl.yaml`. A comma-separated list of files works, or a whole directory (`kubectl apply -f Chapter05/`, `delete -f Chapter05/`) with `-R` for subdirectories. One file can hold a whole app, so `apply` and `delete -f app.yaml` handle everything together.
- **All pods:** `kubectl delete po --all`. Pods owned by a Deployment come right back with new names, because its controller keeps the replica count. Scale it to 0 or delete the Deployment instead.
- **Everything:** `kubectl delete all --all` removes pods, services, deployments and **replicasets** (chapter 14).
  - The built-in `kubernetes` service is deleted too but recreates itself.
  - `all` deliberately leaves out some kinds, such as Events, so you don't lose important data by accident. Name them explicitly: `kubectl delete events,all --all`.
  - `--interactive` asks for confirmation first.

### My notes and questions
- 
---

## 6. Managing the pod life cycle and container health

**Framing.** A deeper look at what happens inside a running pod: how its status is reported, how Kubernetes keeps containers alive (restarts and probes), hooks at container start and stop, and the full initialization, run and termination sequence. Along the way the **Quote** service is born.

### 6.1 Understanding the pod's status
- **The status section** contains pod and host IPs, start time, QoS class (covered later), **phase**, **conditions** and **per-container states**.
- **Phases:**
  - `Pending`: not yet scheduled, or images not yet pulled and started.
  - `Running`: at least one container is running.
  - `Succeeded`: all containers of a pod that isn't meant to run forever exited successfully.
  - `Failed`: such a pod had a container exit unsuccessfully.
  - `Unknown`: the kubelet stopped reporting (node down or cut off from the network).
  - Read it with `-o yaml | grep phase`, `jq .status.phase` or `describe`. The STATUS column in `kubectl get pods` matches the phase only for healthy pods; otherwise it shows what's wrong.
- **Conditions** (several at once):
  - `PodScheduled` and `Initialized` turn True once and stay True.
  - `ContainersReady` (necessary but not sufficient) and `Ready` (containers *and* readiness gates are ready; chapter 11) can flip back and forth.
  - Many kinds have a generic Ready condition. `describe` shows only True or False; for the reason, read `jq .status.conditions`, which also has `lastProbeTime`.
- **Container status:** `state`, `lastState` (the previous instance), `containerID`, `image`, `imageID`, `ready`, `restartCount`.
  - States: `Waiting` (with reason and message), `Running` (startedAt), `Terminated` (startedAt, finishedAt, **exitCode**), `Unknown`.
  - View with `describe` or `jq .status.containerStatuses`. Init containers report under `initContainerStatuses`. Exercise: inspect `kiada-init`.

### 6.2 Keeping containers healthy
- **Auto-restart:** the kubelet keeps the containers running as long as the Pod object exists. When a main process dies, it restarts it, so apps get basic self-healing for free.
- **Demo:** run `kiada-ssl`, watch `kubectl get pods -w` and `kubectl get events -w`, then stop Envoy with `curl -X POST localhost:9901/quitquitquit`. You can't kill PID 1 from inside the container; you'd have to go through the node.
  - The pod goes `NotReady` 1/2, then back to Running with RESTARTS 1. The other container keeps running throughout.
  - Events show the container *Created* again: **Kubernetes never restarts a container in place; it discards it and creates a new one.** Anything written to the container filesystem is lost, so use volumes (next chapter). Init containers do *not* rerun when a regular container restarts.
- **restartPolicy** (pod-wide, not per container, surprisingly):
  - `Always` (default): restart whatever the exit code.
  - `OnFailure`: only on a non-zero exit.
  - `Never`.
- **Exponential back-off:** the first restart is immediate, then waits of 10, 20, 40, 80 and 160 seconds, capped at **5 minutes**. It resets after 10 minutes of healthy running.
  - While waiting, the state is `Waiting` with reason `CrashLoopBackOff`, and the message says how long until the restart.
  - That label can mislead: Envoy's quit exits with code 0, so nothing actually "crashed".
- **Why liveness probes:** a process can stay alive while being useless, for example a JVM spewing OutOfMemoryErrors, an infinite loop or a deadlock. An outside check catches what the app can't detect itself.
  - When a probe fails, the container is terminated and restarted if the policy allows. Probes are for **regular containers only**, not init containers.
- **Probe types:**
  - `httpGet`: success is a 2xx or 3xx response within the timeout.
  - `tcpSocket`: success is the connection opening.
  - `exec`: success is exit code 0 within the timeout.
  - Startup probes are covered below and readiness probes in chapter 11.
- **Example `kiada-liveness`:**
  - The kiada container has a minimal probe, `httpGet` on `/` port 8080, using the defaults: first check after 10 seconds, every 5 seconds, 2-second timeout, 3 failures.
  - The envoy container probes `/ready` on the `admin` port (ports can be named) and sets `initialDelaySeconds: 10`, `periodSeconds: 5`, `timeoutSeconds: 2`, `failureThreshold: 3` explicitly.
- **Watching it work:**
  - Successful probes leave no trace in status or events. You can see them only in logs: kiada logs every request, and Envoy's admin interface logs to `/tmp/envoy.admin.log`, which you can `exec tail -f`.
  - `curl -X POST localhost:9901/healthcheck/fail` produces a `Warning Unhealthy ... code 503` event. One failure is tolerated, and `healthcheck/ok` restores it if you're quick.
  - After 3 failures: `Killing ... failed liveness probe, will be restarted`, then Pulled, Created, Started.
  - `describe` shows the previous instance's exit code as 0, meaning Envoy exited gracefully after SIGTERM. `kubectl logs -c envoy -p` shows "caught SIGTERM ... exiting".
  - **Exit codes:** 128+n means killed by signal n. **137** = KILL (9), **143** = TERM (15).
- **tcpSocket example:** port 1234, every 2 seconds, `failureThreshold: 1`.
- **exec example:** run `/usr/bin/healthcheck` every 2 seconds with a 1-second timeout and threshold 1. The command must exist inside the container.
- **Startup probes:** the defaults give an app about 20 to 30 seconds to start responding. A slower app gets killed and restarted over and over.
  - Raising the liveness settings slows detection in normal operation, since detection time is roughly `periodSeconds × failureThreshold`.
  - Instead, a startup probe runs alone at start-up, and Kubernetes switches to the liveness probe once it succeeds. Failing startup probes are *normal* during warm-up; reaching the threshold kills the container just like a liveness failure.
  - Example: startup probe every 10 seconds × 12 attempts gives **120 seconds** to start, then liveness every 5 seconds × 2 restarts within about 10 seconds. Both usually hit the same endpoint, though they don't have to, and any probe type works.
- **Writing good liveness handlers:**
  - Every pod should have a liveness probe, but a **buggy probe restarts healthy apps**, which many users learn the hard way. If the app reliably exits when it breaks, having no probe may be safer.
  - Even a trivial `GET /` is much better than nothing.
  - Better: a `/healthz` that checks the app's internal components. **It must not require authentication**, or it fails forever.
  - **Check only internal health**, never dependencies. A frontend shouldn't fail its probe because the backend is down: restarting it fixes nothing, it loops, and failures cascade across services.
  - **Keep it light.** Probes run often, the default timeout is about 1 second, and their CPU and memory count against the container's limits. For Java, prefer an HTTP probe over an exec probe that starts a whole JVM.
  - **No retry loops inside the handler.** Raise `failureThreshold` instead.

### 6.3 Executing actions at container start-up and shutdown
- **Lifecycle hooks** are set per container (init containers are per pod): `postStart` and `preStop`.
  - Handlers are `exec`, `httpGet`, or `sleep` (preStop). Not tcpSocket. Regular containers only.
- **postStart:** runs as the container is created, *alongside* the main process, not after it. Useful for adding start-up behavior without changing an image you don't own.
- **The Quote service is born:** inspired by the old Unix `fortune` command, it serves random quotes from the book.
  - Pod `quote-poststart` runs `nginx:alpine` on port 80, with a postStart `exec` running `sh -c` and a multi-line YAML block (`|`): `apk add fortune`, curl the `book-quotes.txt` and `.txt.dat` files, then `fortune book-quotes.txt > /usr/share/nginx/html/quote`.
  - A hook takes a single command, so several steps go through `sh -c`.
  - Version 1 serves the same quote until the pod restarts; it gets improved later.
  - Accessing it: `kubectl port-forward quote-poststart 80` fails because local ports below 1024 need privileges. Use `1080:80`, then `curl localhost:1080/quote`.
- **How postStart affects the container:**
  - Until the hook finishes, the container shows `Waiting/ContainerCreating` and the pod stays `Pending`, even though nginx is already running (`exec ps x` shows nginx plus the hook's `sleep 60` in the slow variant). `kubectl logs` and `port-forward` refuse to work during that time.
  - If the hook fails or exits non-zero, the **container is killed and restarted**. The status shows `PostStartHookError: ...`, there's a `FailedPostStartHook` warning event with the output, and it soon turns into CrashLoopBackOff.
  - Tip: pod state changes quickly, so **events give the full story**.
  - A successful hook's output isn't logged anywhere. Write it to a file and `exec cat` it.
- **httpGet postStart:** fields `host`, `port`, `path`, `scheme`, `httpHeaders`. Example: tell `myservice.example.com/container-started` that the container is up. You can't have both exec and httpGet.
  - `host` defaults to the **pod IP**. `localhost` would mean the *node*, because the request comes from the node.
  - **Warning:** pointed at its own container (or any container in the pod), it can fail because the server isn't up yet, causing an **endless restart loop**. The slow variant waits 1 second before starting its server and never succeeds. Production load makes this worse. Never target the same pod.
  - A 404 is *not* treated as failure, so double-check the URI.
- **preStop:** runs before SIGTERM whenever a container is stopped. SIGTERM is sent once it finishes, unless the hook already stopped the process. Probes stop once termination starts.
  - *Nginx example:* SIGTERM makes nginx drop connections immediately. A preStop `exec` of `nginx -s quit` instead stops accepting new connections, finishes in-flight requests, then exits.
  - Unlike postStart, a failing preStop doesn't stop termination. You'll only see a `FailedPreStopHook` event, so monitor it if it matters. The author has seen hooks that never ran without anyone noticing.
  - Options: `exec`, `httpGet` (same fields as above), or `sleep: {seconds: N}`.
- **"My app never gets SIGTERM":** don't fix this with a preStop that sends SIGTERM. The real cause is usually the **shell form** of `ENTRYPOINT`/`CMD`: `sh` becomes PID 1 and doesn't forward signals. Use the **exec form** (JSON array). In wrapper scripts, forward signals or use `exec` to launch the app.
- preStop runs only when Kubernetes *asks* the container to stop (failed liveness probe or pod shutdown), not when the process exits by itself.
- **Hooks belong to containers, not pods.** A preStop can run many times in a pod's life, so don't use it for "pod is shutting down" logic.

### 6.4 Understanding the pod life cycle
- **Three stages:** initialization (init containers), run (regular containers), termination.
- **Initialization:**
  - Each init container's image is pulled per **imagePullPolicy**:
    - If unset: `Always` for `:latest` tags, otherwise `IfNotPresent`.
    - `Always`: contact the registry on every (re)start, but only download if the image changed.
    - `Never`: the image must already be on the node, or you get `ErrImageNeverPull`.
    - `IfNotPresent`: pull only the first time.
  - **Warning:** with `Always`, a registry outage keeps the container from (re)starting even though the image is cached.
  - Init containers run in order. A failed one is restarted if the policy is Always or OnFailure. With `Never`, the pod stays `Init:Error` until you recreate it (`pod.kiada-init-fail-norestart.yaml`).
  - With `Always`, pushing a fixed image under the same tag gets picked up on the next restart, with no need to recreate the pod.
  - Init containers normally run once, but they can rerun if the whole pod restarts, so make them **idempotent**.
- **Run stage:**
  - Regular containers are *meant* to start in parallel, but the kubelet actually creates them **in list order**, and **a container's postStart hook blocks creation of the next container** (an implementation detail that may change).
  - Termination is parallel, and one container's long preStop doesn't block the others.
  - Per container: pull the image (if one can't be pulled, the others still start, so don't assume they all start together), start the main process, run postStart in parallel, run the startup probe, then the liveness probe.
  - When a probe hits its threshold, the container is terminated and the restart policy applies. Oddly, with `Never` and a failed postStart, the pod shows **Completed** (`pod.quote-poststart-fail-norestart.yaml`).
  - **Termination grace period:** preStop runs, then SIGTERM (or a custom `lifecycle.stopSignal`), then KILL once `terminationGracePeriodSeconds` (default **30 s**) runs out. The timer starts at the preStop call. A terminated container that isn't restarted stays Terminated while its siblings keep running.
- **Termination stage:**
  - `kubectl delete` marks the pod `Terminating`. The **deletion grace period** (`metadata.deletionGracePeriodSeconds`) applies; it's copied from `terminationGracePeriodSeconds` unless you override it.
  - All containers stop **in parallel**: preStop, then TERM, then KILL at the deadline. Once all have stopped, the Pod object is removed.
  - **Slow-shutdown case study:** deleting `kiada-ssl` takes about 30 seconds, exactly the default grace period, so a container is ignoring SIGTERM.
    - Setting `terminationGracePeriodSeconds: 5` speeds it up. Lowering it is rarely the right fix; *raise* it for apps that need longer to shut down.
    - `kubectl delete po kiada-ssl --grace-period 10` overrides it for one delete. A value of **0 skips preStop hooks**.
    - Streaming both containers' logs shows Envoy exits on SIGTERM but Node.js ignores it. The fix (Kiada **0.3**) is a `process.on('SIGTERM', ...)` handler that logs, calls `server.close()` and exits 0. The pod then shuts down almost instantly.
    - Tip: **init containers should handle SIGTERM too**, so deleting a pod during init is quick.
- **The whole picture** (figures 6.17 and 6.18):
  - *Init:* pull (retries back off: 10 s, 20 s, 40 s...), run each init container, and restart failures with back-off, re-pulling depending on the policy. A native sidecar (restartPolicy Always) counts as started once it's running, and then the next init container begins.
  - *Run:* each container goes through postStart, startup probe and liveness probe. A failed liveness probe causes a restart after a back-off delay, with the image re-pulled depending on the policy.
  - *Termination:* preStop, SIGTERM, then KILL at the grace period's end.

### My notes and questions
- 
---

## 7. Organizing pods and other resources using namespaces and labels

**Framing.** Two separate problems: (1) many teams sharing one cluster without stepping on each other's objects, solved by **namespaces**; (2) making hundreds of objects understandable at a glance, solved by **labels** (plus selectors and annotations).

### 7.1 Organizing objects into namespaces
- **Kubernetes namespaces ≠ Linux namespaces.** They are non-overlapping *groups of API objects*: one physical cluster split into many virtual ones. Each team (or user) gets one or more namespaces, names only need to be unique within a namespace, and some namespaces can be shared (for example, Alice works in her own namespace and in team B's).
- **When to use:** splitting a big system across teams, or multi-tenancy (a namespace or set of namespaces per customer). They're also the **scope for permissions** (RBAC), which is why they matter so much in shared production clusters.
- **Namespaced vs cluster-scoped:** Pods, ConfigMaps, Secrets, PVCs and Events are namespaced. Nodes, PersistentVolumes, StorageClasses and Namespaces are not. Check the NAMESPACED column of `kubectl api-resources`.
- **Listing:**
  - `kubectl get ns` shows `default`, `kube-node-lease`, `kube-public`, `kube-system` (plus kind's `local-path-storage`). The `kube-` prefix is reserved for the system.
  - `kubectl get pods -n kube-system` shows coredns, etcd, kindnet and so on. Keeping system pods separate avoids clutter and accidental deletes.
  - `--all-namespaces` / `-A` adds a NAMESPACE column, which is handy when you forget where something lives.
- **Creating:**
  - `kubectl create namespace kiada-test1`. Names follow DNS rules (RFC 1123: lowercase letters, digits, hyphens), and namespace names can't contain dots.
  - Or use a manifest with `kind: Namespace`. Operators often bundle Namespace objects with an app's manifests so one `apply` sets everything up.
- **Working in other namespaces:**
  - `kubectl apply -f kiada-ssl.yaml -n kiada-test1`, or put `metadata.namespace` in the manifest. If both are given and disagree, kubectl errors out.
  - Switch the default for the current context: `kubectl config set-context --current --namespace kiada-test1`.
  - Tip: `alias kns='kubectl config set-context --current --namespace '` or the **kubectx/kubens** plugin.
- **The (lack of) isolation:** three pods all named `kiada-ssl` can coexist in different namespaces, but that's naming isolation only.
  - **Nodes are shared.** Pods from different namespaces can share a node and a kernel, so a container escape or a resource hog affects everyone.
  - **No network isolation by default.** Pods can talk across namespaces unless **NetworkPolicies** restrict it.
  - So **don't split prod, staging and dev with namespaces**; use separate clusters.
- **Deleting:**
  - `kubectl delete ns kiada-test2` deletes everything inside and waits (`--wait=false` returns immediately). Meanwhile the namespace shows `Terminating`.
  - **Stuck in Terminating?** Some object inside can't be deleted, typically a custom object whose controller never removes its **finalizer**.
    - `kubectl get all` won't help, because it skips many kinds (Secrets, for example).
    - `describe ns` doesn't show the status (the author calls it a bug), so use `kubectl get ns <name> -o yaml` and read the conditions: `NamespaceContentRemaining` ("pods... has 1 resource instances") and `NamespaceFinalizersRemaining` (names the finalizer). The book's example was simulated to show this.

### 7.2 Organizing pods with labels
- **The scenario:** the Kiada suite grows to three stable Kiada pods plus a canary, three stable Quote pods plus a canary, and one Quiz pod. Even 9 pods are confusing as a diagram, and real systems have hundreds or thousands. Namespaces aren't meant for this; labels are.
- A **canary release** runs a new version next to the stable one and sends it only a small share of traffic, so a bad release reaches few users.
- **Labels** are key/value strings in `metadata.labels`. Keys are unique per object, any kind can have them, and you can change them at any time.
  - Here: `app` (kiada, quote or quiz) and `rel` (stable or canary). That arranges pods along **two dimensions**, by app and by release.
- **Exercise setup:** `kubectl create namespace kiada`, switch the context to it, then `kubectl apply -f kiada-suite/ -R` (directory plus subdirectories). The stable pods come pre-labeled; the canaries don't.
- **Seeing labels:**
  - `describe` shows a Labels line. `-o yaml | yq .metadata.labels` gives just the labels.
  - `kubectl get pods --show-labels` lists them all. `-L app,rel` shows one column per label.
- **Adding labels:** edit and re-apply, use `kubectl edit`, or simply `kubectl label pod kiada-canary app=kiada rel=canary`.
  - The book deliberately mislabels `quote-canary` as `app=kiada`. Fixing it without `--overwrite` fails, a safety check against changing existing values by accident: `kubectl label pod quote-canary app=quote --overwrite`.
  - Bulk: `kubectl label pod --all suite=kiada-suite`.
  - Remove: `kubectl label pod kiada-canary suite-` or `--all suite-`. Setting the value to `""` does *not* remove the key.
- **Syntax rules:**
  - Keys: an optional prefix plus a name.
    - The prefix must be a DNS subdomain, at most 253 characters, followed by `/`. `kubernetes.io/` and `k8s.io/` are reserved; use your own domain. Keys without a prefix are private to you.
    - The name is at most 63 characters, starts and ends with an alphanumeric, may contain `-`, `_`, `.` and uppercase.
    - Invalid examples: `_foo`, `foo%bar`, `/foo`, `EXAMPLE/foo`, `example..com/foo`.
  - Values: may be empty; otherwise they start with an alphanumeric, contain only alphanumerics and `-_.`, have no whitespace, and are at most 63 characters. Anything else goes in an annotation.
- **Well-known labels** (sometimes also under the older `beta.kubernetes.io`):
  - On nodes: `kubernetes.io/arch`, `kubernetes.io/os`, `kubernetes.io/hostname`, `node.kubernetes.io/instance-type`.
  - On nodes and PVs: `topology.kubernetes.io/region` and `/zone`.
  - Clouds add their own, for example GKE's `cloud.google.com/gke-nodepool`.
  - Try `kubectl get node -L kubernetes.io/arch`.
- **Recommended app labels:** `app.kubernetes.io/name`, `/instance`, `/component`, `/part-of`, `/version`, `/managed-by`. Give every object of one app instance the same set so people and bulk operations can find them.

### 7.3 Filtering objects with label selectors
- **Equality-based:** `app=quote` (all quote pods, canary included), `app!=quote`.
- **Set-based:** `app in (quiz, quote)`, `app notin (kiada)`, `app` (key exists), `!app` (key absent).
- **Combining:** comma-separated requirements must **all** match. `app=quote,rel=canary` matches only quote-canary.
- **With kubectl:**
  - `kubectl get pods -l app=quote`, `-l rel=canary`, `-l 'app in (quiz, quote)' -L app`.
  - Remove `rel` from the quiz pod and try `-l '!rel'`. Use single quotes so the shell doesn't interpret `!`.
  - You can also filter nodes by zone, region or instance type.
- **Deleting by selector:** `kubectl delete pods -l rel=canary` removes both canaries at once. **There's no confirmation prompt**, so be careful in production.
- **Selectors inside objects:** Services (chapter 11) select their pods, and Deployments, ReplicaSets, DaemonSets and StatefulSets select the pods they own. Pods select **nodes**.
- **Why steer pods to certain nodes:** mixed hardware (SSD vs spinning disks), separating frontend and backend nodes, or per-customer node sets for security. Select a *set* of nodes so another can take over if one fails.
  - Label a node: `kubectl label node kind-worker node-role=front-end`. Check with `kubectl get node -l node-role=front-end`.
  - Pod: `spec.nodeSelector: {node-role: front-end}`. **nodeSelector supports equality only.** `-o wide` shows it always lands on kind-worker, however often you recreate it.
- **nodeAffinity** (set-based, more expressive):
  ```yaml
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - {key: node-role, operator: In, values: [front-end]}
          - {key: skip-me, operator: DoesNotExist}
  ```
  - A node must match **at least one term** (OR), and **all expressions within a term** (AND).
  - Operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Lt`, `Gt`. Exists and DoesNotExist take no values; Lt and Gt take exactly one.
  - Demo: `kubectl label nodes -l node-role=front-end skip-me=true`. The affinity pod then stays **Pending** because no node qualifies; `describe` explains why. Keep it around for the next section.

### 7.4 Filtering objects with field selectors
- Added because people wanted to filter on more than labels, for example by node. The supported fields depend on the kind; `metadata.name` and `metadata.namespace` always work.
- `kubectl get pods --field-selector spec.nodeName=kind-worker` lists pods on that node.
  - Find field names with `kubectl explain pod.spec`. It doesn't say which fields are selectable, but kubectl complains if one isn't.
- `--field-selector status.phase!=Running` (add `-A` for the whole cluster) finds the stuck affinity pod.
- **In manifests:** nodeAffinity can use **`matchFields`** instead of `matchExpressions`, for example `{key: metadata.name, operator: NotIn, values: [node-a]}` to keep a pod off one node.

### 7.5 Annotating objects
- **Why:** labels are limited (63 characters, no spaces). **Annotations** are key/value pairs that *don't* identify objects and can't be used to filter, but they can be large (up to **256 KB**) and contain any characters.
- **Kubernetes's own use:** tools and controllers store data that has no field yet. New features usually appear first as annotations, get proven over a few releases, then become real API fields (an API field can't easily be removed later), and the annotation is deprecated and dropped.
- **Your own uses:** descriptions; who created the object and how to reach them; Git repo URL, commit hash and build time; flags that tell tools whether to process the object.
- **Rules:** keys follow the label key rules. Values are any string (plain text, YAML, JSON, base64).
- **Adding:**
  - `kubectl annotate pod kiada-front-end created-by='Name <email>'`.
  - Or in the manifest under `metadata.annotations` (example: created-by, contact-phone, managed, revision).
  - **Quote values that YAML would parse as non-strings**, such as numbers or booleans (`true`, and also `yes`/`no`), or you get a cryptic decode error ("expects \" or n, but found t").
- **Inspecting:** `kubectl get` has no annotation column. Use `describe` or `-o json | jq .metadata.annotations`, which also shows kubectl's own `kubectl.kubernetes.io/last-applied-configuration` (hidden by describe; may be deprecated in future).
- **Updating and removing:** `--overwrite` to change a value, `key-` to remove.

### My notes and questions
- 
---

# Part 3: Application configuration and storage

## 8. Configuring applications with ConfigMaps and Secrets

**Framing.** Apps take configuration from arguments, environment variables and files. This chapter covers setting the first two directly in the pod, moving values out into **ConfigMaps** (non-sensitive) and **Secrets** (sensitive), and injecting the pod's own metadata with the **Downward API**. Files come in chapter 9.

### 8.1 Setting the command, arguments, and environment variables
- **Kiada 0.4** adds a `--listen-port` argument, reads `INITIAL_STATUS_MESSAGE` from the environment, and reports pod name, pod IP, node name and node IP, all taken from environment variables. Its Dockerfile sets an `ENV` default message, `ENTRYPOINT ["node","app.js"]` and `CMD ["--listen-port","8080"]`. These are only defaults.
- **command and args:** the pod fields `command` and `args` map to Docker's `ENTRYPOINT` and `CMD`, and the two arrays are joined into the final command line.
  - Overriding only `args` keeps the image's command. Overriding `command` replaces both unless you also set args.
  - Convention: ENTRYPOINT is the bare executable and CMD holds the default arguments, so either can be changed independently.
  - *Example (profiling without rebuilding):* `command: [node, --cpu-prof, --heap-prof, app.js]`. Block-list YAML is easier to read for long arrays.
  - *Example:* `args: ["--listen-port","9090"]` gives `node app.js --listen-port 9090`.
  - **Quote anything YAML might misread:** numbers, `true`/`false`, and also `yes`, `no`, `on`, `off`, `y`, `n`, `t`, `f`, `null`...
- **Environment variables** are set *per container*. There's no pod-wide set that all containers inherit.
  - **Literal values:** `env: [{name: POD_NAME, value: kiada}, {name: INITIAL_STATUS_MESSAGE, value: ...}]`. Values must be strings, so quote numbers and booleans.
  - `kubectl set env pod <name> --list` shows what the manifest defines. `kubectl exec kiada -- env` shows everything in the container: system values (PATH, HOSTNAME), image values (NODE_VERSION), manifest values, and Kubernetes-injected `KUBERNETES_SERVICE_*` (chapter 11).
- **References:** `$(VAR)` can be used inside another variable's value, but only to variables **defined earlier in the same manifest**.
  - In the book's example the message includes `$(POD_NAME)` and `$(NODE_VERSION)`. POD_NAME resolves, but NODE_VERSION comes from the image, so the literal `$(NODE_VERSION)` is left in place. Unresolved references stay as written.
  - `$$(VAR)` escapes the reference.
  - References work in `command` and `args` too, for example `args: [--listen-port, $(LISTEN_PORT)]` with `LISTEN_PORT: "8080"` in env. That becomes useful once the value comes from a ConfigMap.
  - For variables that aren't in the manifest, run through a shell and use shell syntax `$VAR`/`${VAR}`: `command: [sh, -c, 'echo "Hostname is $HOSTNAME."; sleep infinity']`.
- **Pod hostname and FQDN:** the hostname defaults to the pod name and can be overridden with `spec.hostname`. Adding `spec.subdomain` gives an internal FQDN of `<hostname>.<subdomain>.<ns>.svc.<cluster-domain>`, which isn't resolvable in DNS without the extra steps in chapter 11.

### 8.2 Using a ConfigMap to decouple configuration from the pod manifest
- **Why:** hard-coding config in the pod means a different pod manifest per environment. Instead, put it in a ConfigMap that every environment names the same (say `app-config`) but fills differently. The same pod manifest then works in dev and prod.
- A **ConfigMap** is a set of key/value pairs, from short strings to whole config files.
  - One pod can use many ConfigMaps, and many pods can share one.
  - Apps normally don't read it through the API, which keeps them unaware of Kubernetes. It's injected as **env vars** (this chapter) or as **files via a configMap volume** (next chapter). An env var can then be passed into an argument with `$(VAR)`.
- **Creating:**
  - `kubectl create configmap kiada-config --from-literal status-message="..."`. Keys may contain only alphanumerics, `-`, `_` and `.`.
  - `--from-file myfile.txt` uses the file name as key and the contents as value. `--from-file mykey=myfile.txt` sets the key. `--from-file dir/` adds one entry per valid file and skips subdirectories, links, devices and pipes.
  - `--from-env-file x.env` adds one entry per `key=value` line.
  - Options can repeat, and literal and file can be mixed, but env-file can't be combined with the others.
  - As YAML: `kind: ConfigMap`, `data: {status-message: ...}`, then `kubectl apply`.
  - **Generate YAML to keep in version control:** `kubectl create configmap dummy-config --from-file=dummy.txt --from-file=dummy.bin --dry-run=client -o yaml > cm.yaml`. Text goes into `data` (as a multi-line `|` block), and anything that isn't valid UTF-8 goes into **`binaryData`** as base64. kubectl decides which automatically.
  - **Whitespace hygiene:** if any line in a source file has **trailing whitespace**, the value is written as an ugly escaped quoted string instead of a readable block.
- **Viewing:** `kubectl get cm`, `kubectl get cm kiada-config -o yaml` (data appears near the top because of alphabetical ordering), `-o json | jq .data` or `jq '.data["status-message"]'`.
- **Injecting one key:**
  ```yaml
  env:
  - name: INITIAL_STATUS_MESSAGE
    valueFrom:
      configMapKeyRef: {name: kiada-config, key: status-message, optional: true}
  ```
  - `optional: true` means a missing ConfigMap or key just leaves the variable unset. Kiada runs fine without it; delete the map and redeploy to check.
  - **Without optional:** the pod is still scheduled and its other containers start, but *that* container is held back until the ConfigMap and key exist.
- **Injecting everything:** `envFrom: [{configMapRef: {name: kiada-config, optional: true}}]`.
  - You can't rename keys this way; only a `prefix` can be added. So the keys must already be valid variable names. The book switches to an `INITIAL_STATUS_MESSAGE` key plus two extra keys via `kubectl replace -f cm.kiada-config.envFrom.yaml`.
  - Without optional, the container won't start until the map exists.
  - `envFrom` is a list, so several ConfigMaps can be combined: **later entries win** on duplicate keys, and **`env` beats `envFrom`**. Each source can have its own prefix.
- **Updating:**
  - Edit the file and re-apply, or `kubectl edit configmap kiada-config` for quick changes (`-o json` to edit as JSON). Choose the editor with `KUBE_EDITOR`, which falls back to `EDITOR`.
  - **Env vars in running containers don't change.** Only restarted or new containers see new values. Files from configMap volumes *do* update live (next chapter).
  - **Consequence:** containers are supposed to be immutable and identical. Changing a ConfigMap that's in use leaves old and new pods configured differently, so think before allowing it.
  - **`immutable: true`:** the API server rejects changes to data and binaryData. For different config, create a new ConfigMap. It also **lightens the load**, because kubelets don't need to watch it for changes.
- **Deleting:** running pods carry on until a container has to restart. Then a non-optional reference keeps it from starting.

### 8.3 Using Secrets to pass sensitive data to containers
- **History:** Secrets actually came *first*, but base64 made plain text awkward, so ConfigMaps were added. The two have since converged. The author thinks they'd be one type if designed today.
- **Field mapping:**
  - Secret `data` (base64) corresponds to ConfigMap `binaryData`.
  - Secret `stringData` (plain text, **write-only**) corresponds to ConfigMap `data`.
  - Both have `immutable`. Only Secrets have `type`.
  - Base64 exists only in the manifest; containers receive decoded values. `stringData` entries come back from the API as base64 under `data`, unlike a ConfigMap, which stores fields exactly as written.
- **Built-in types:**
  - `Opaque` (default, any keys).
  - `bootstrap.kubernetes.io/token` (for joining nodes).
  - `kubernetes.io/basic-auth` (`username`, `password`).
  - `kubernetes.io/dockercfg` (`.dockercfg`, legacy) and `kubernetes.io/dockerconfigjson` (`.dockerconfigjson`).
  - `kubernetes.io/service-account-token`.
  - `kubernetes.io/ssh-auth` (`ssh-privatekey`).
  - `kubernetes.io/tls` (`tls.crt`, `tls.key`).
  - Built-in types are validated because other components rely on their format.
- **How Kubernetes protects Secrets:** they're sent only to nodes that run a pod needing them, and on nodes they're kept **in memory, never written to disk**. So sensitive data belongs in Secrets, not ConfigMaps.
- **Creating:**
  - `kubectl create secret generic kiada-secret-config --from-literal status-message="..."`. The type comes right after `create secret`. The size limit is about **1 MB**, as for ConfigMaps.
  - Don't keep Secret manifests in version control, which is why `create secret` gets used more than for ConfigMaps. If you need YAML, use `--dry-run=client -o yaml` (example: user and pass, shown base64-encoded), or write `stringData` in plain text.
  - Tip: Secrets are less pleasant to read because of base64, so use ConfigMaps where security allows, but never trade security for convenience.
  - **TLS:** `kubectl create secret tls kiada-tls --cert example-com.crt --key example-com.key`. This gets Envoy's cert and key out of the image; it's used in chapter 9.
  - **Registry:** `kubectl create secret docker-registry pull-secret --docker-server ... --docker-username ... --docker-password ... --docker-email ...`, or `--from-file $HOME/.docker/config.json`. Reference it with `spec.imagePullSecrets: [{name: pull-secret}]`. Without it, pods can't pull private images.
- **Using Secrets:** `env.valueFrom.secretKeyRef {name, key}`, or `envFrom.secretRef` for all keys.
  - **Should you use env vars for secrets?** Better not. Apps often print their environment in error reports or startup logs, and **child processes inherit** the environment. Prefer **files in a secret volume** (next chapter).
- **Why Secrets aren't always secure:**
  - Values are **base64-encoded, not encrypted**. Anyone who can read them can decode them.
  - They sit **unencrypted in etcd** unless encryption at rest is enabled, so access to that disk or etcd exposes everything.
  - **RBAC** mistakes or overly broad roles let other users read them, and a compromised app leaks whatever was injected (logging its environment, for example).
  - **No automatic rotation**, apart from volume files updating when the Secret changes. You rotate by hand.
  - The fix is an external manager such as **HashiCorp Vault** (encryption, fine-grained access, rotation, audit logs, dynamic secrets). Out of scope for the book.

### 8.4 Exposing metadata to containers via the Downward API
- **The problem:** some values are only known once the pod exists (pod IP, node name, even the pod name with generated names), and others already appear elsewhere in the manifest (CPU and memory limits). You don't want to duplicate them.
- The **Downward API** is *not* a REST endpoint. It passes values from the pod's own metadata, spec and status *down* into its containers, as env vars or as files in a `downwardAPI` volume.
  - `valueFrom.fieldRef` handles pod fields and `valueFrom.resourceFieldRef` handles container resources.
- **fieldRef fields** (env and/or volume):
  - `metadata.name`, `.namespace`, `.uid`: both.
  - `metadata.labels` and `metadata.annotations` (all of them, one `key="value"` per line): **volume only**.
  - `metadata.labels['k']` and `metadata.annotations['k']`: both.
  - `spec.nodeName`, `spec.serviceAccountName`, `status.podIP(s)`, `status.hostIP(s)`: **env only**.
- **resourceFieldRef fields** (both env and volume): `requests.` and `limits.` for `cpu`, `memory`, `ephemeral-storage` and `hugepages-*`.
- **Kiada 0.4 example:** set `POD_NAME`, `POD_IP`, `NODE_NAME` and `NODE_IP` from `metadata.name`, `status.podIP`, `spec.nodeName` and `status.hostIP`.
  - The response then shows the pod and node names and IPs. Compare with `kubectl get po kiada -o wide` and `kubectl get node kind-worker -o wide`, or `exec ... env`.
- **Resource limits:** limits (covered later in the book) cap a container's CPU and memory, and some apps tune themselves to them.
  - `MAX_CPU_CORES` comes from `limits.cpu`. `MAX_MEMORY_KB` comes from `limits.memory` with `divisor: 1k`.
  - Divisors: for memory `1`, `1k`/`1Ki`, `1M`/`1Mi` and so on; for CPU `1` (a whole core, the default) or `1m` (millicores).
  - Values default to the current container's limits. `containerName` reads another container's.

### My notes and questions
- 
---

## 9. Adding volumes for storage, configuration, and metadata

**Framing.** A container's filesystem is rebuilt from its image on every restart, so anything written there is lost. **Volumes** are pod-level storage that containers mount where they need it. This chapter covers the ephemeral kinds: emptyDir, image, hostPath, and the configMap, secret, downwardAPI and projected volumes. Persistent storage is the subject of chapter 10.

### 9.1 Introducing volumes
- **Mounting** means attaching a storage device or directory at some path in a filesystem tree, so its files appear there.
- **New example, the Quiz service:** one pod `quiz` with a Go `quiz-api` container (`luksa/quiz-api:0.1`, port 8080) and a `mongo` container holding the questions. Keeping both in one pod isn't good practice; chapter 11 splits them.
  - `curl localhost:8080/questions/random` says no question found until you insert one: `kubectl exec -it quiz -c mongo -- mongosh`, then `use kiada` and `db.questions.insertOne({id, text, answers, correctAnswerIndex})`. There's a helper `insert-question.sh`.
  - **Showing the problem:** shut Mongo down with `mongosh admin --eval "db.shutdownServer()"`. The container restarts and `db.questions.countDocuments()` goes back to 0, because the data lived in the container's writable layer.
- **How volumes fit in a pod:**
  - Volumes are defined in `spec.volumes`, **outside** the containers, and share the pod's lifecycle. They're set up before any container starts and torn down with the pod. Each container restart remounts them, so data survives container restarts.
  - **Think about what to persist.** Keeping a corrupted cache across restarts can turn a self-healing restart into a crash loop.
  - A pod can have many volumes, and each container mounts whichever subset it needs, at its own path. That's useful for keeping sensitive files away from containers that don't need them.
  - **One volume, different paths and modes:** for example, a content agent writes to it at `/var/data` read-write while a web server reads it at `/var/html` read-only.
  - **Across pods:** a volume backed by external or network storage outlives the pod. Whether several pods can share it depends on the technology. NFS can be mounted read-write on many nodes, while a GCE Persistent Disk is read-write on one node or read-only on many.
- **Volume types:** `emptyDir`, `hostPath`, `configMap`, `secret`, `downwardAPI`, `projected`, `image`, `ephemeral`, `csi` and `persistentVolumeClaim`. The old in-tree cloud and NFS types (`gcePersistentDisk`, `awsElasticBlockStore`, `azureDisk`/`azureFile`, `vsphereVolume`, `nfs`) are deprecated in favour of CSI drivers.

### 9.2 Using an emptyDir volume
- **What it is:** an empty directory created when the pod starts and deleted with it. Use it to keep data across container restarts, as scratch space when the root filesystem is read-only, and to share files between containers of a pod.
- **Persisting Mongo's data** (`pod.quiz.emptydir.yaml`):
  ```yaml
  volumes: [{name: quiz-data, emptyDir: {}}]
  containers:
  - name: mongo
    volumeMounts: [{name: quiz-data, mountPath: /data/db}]
  ```
  - Every volume needs a `name` plus a type field. emptyDir takes `medium` (empty means node disk, or `Memory` for tmpfs) and `sizeLimit` (say `10Mi`). The `{}` just makes "no options" explicit.
- **volumeMount fields:**
  - `name` and `mountPath` are required. Other fields: `readOnly`, plus `recursiveReadOnly`, because `readOnly` alone doesn't guarantee that submounts are read-only too.
  - `mountPropagation`: `None` (default), `HostToContainer` (the container sees later mounts made by the host), or `Bidirectional` (each side sees the other's mounts).
  - `subPath` mounts only one directory or file from the volume. `subPathExpr` does the same with `$(VAR)` references to explicitly defined env vars (not implicit ones like HOSTNAME). A handy use: give each replica its own subdirectory of a shared volume by referencing its pod name from the Downward API.
- **Proof:** insert a question, shut Mongo down, and the RESTARTS count goes to 1 while the count stays at 1. The data now survives restarts, but **deleting the pod deletes it**.
- **Where the files live:** a plain directory on the node at `/var/lib/kubelet/pods/<pod UID>/volumes/kubernetes.io~empty-dir/<volume name>`. Find the UID with `kubectl get po quiz -o json | jq -r .metadata.uid` and the node with `-o wide` or `jq .spec.nodeName`.
- **In memory:** `emptyDir: {medium: Memory}` is faster, and it's better for sensitive data because nothing is written to disk. Secret volumes use the same approach. Set `sizeLimit`, especially in memory, because the usage counts against the pod's memory limits.
- **Initializing an emptyDir:**
  - The aim is to stop inserting questions by hand on every pod creation. Baking the data into a custom Mongo image would mean rebuilding it for every Mongo release.
  - The Mongo image runs any `.js` or `.sh` files in `/docker-entrypoint-initdb.d/` on first start with an empty database. So the job is to get a script there.
  - **Init container approach:** an init container could `git clone` the files (a network call on every start) or carry them in its own image, which is what the book does.
    - The image `luksa/quiz-initdb-script-installer:0.1` is busybox plus `insert-questions.js`. That script calls `db.getSiblingDB("kiada").questions.insertMany([...])` with documents holding id, text, correctAnswerIndex and answers. Its CMD copies the file into `/initdb.d` and prints success or error.
    - The pod (`pod.quiz.emptydir.init.yaml`) adds an `initdb` emptyDir. The `installer` init container mounts it at `/initdb.d`, and mongo mounts it **read-only** at `/docker-entrypoint-initdb.d/`, beside `quiz-data` at `/data/db`.
    - **Order:** volumes are always created before init containers, whatever order the manifest lists them in. Then the init container copies the file and exits, the main containers start, and Mongo runs the script.
  - **Inline file trick** (`pod.emptydir-inline-example.yaml`): a busybox init container runs `sh -c` with a heredoc `cat <<EOF > /mnt/my-volume/my-file.txt ... EOF`. It's a quick way to ship a short config file without any other object.
- **Sharing between running containers, the Quote service v2** (`pod.quote.yaml`):
  - The old version used a post-start hook, so the quote never changed. Now a `quote-writer` container (`luksa/quote-writer:0.1`) runs `fortune` every 60 s into `/var/local/output`, and the `nginx` container (`nginx:alpine`) mounts the same `shared` emptyDir read-only at `/usr/share/nginx/html`.
  - There's a race at start-up: nginx may serve before the first quote exists. An init container that writes the first quote fixes it.
  - Test with `kubectl port-forward quote 1080:80` and `curl localhost:1080/quote`, waiting a minute between calls. `cat` the file from either container and you get the same content.

### 9.3 Mounting a container image as a volume
- **Motivation:** pods often need large prepared data, such as LLM weights for a model server, usually packaged separately from the serving binary. The init-container-copies-files approach is clumsy.
- The **`image` volume type** exposes the files of an OCI image (or eventually any OCI artifact) as a **read-only** volume.
  - At the time of writing it sits behind the **`ImageVolume` feature gate**. A feature gate hides a pre-GA feature: the API fields are visible and accepted but do nothing until an admin enables the gate. For Kind there's `kind-multi-node-with-image-volume.yaml`.
- **Example** (`pod.quiz.imagevolume.yaml`, image `luksa/quiz-questions:latest`, which contains only `insert-questions.js`):
  ```yaml
  volumes:
  - name: initdb
    image: {reference: luksa/quiz-questions:latest, pullPolicy: Always}
  - name: quiz-data
    emptyDir: {}
  ```
  - There's no init container. Mongo (`mongo:7`) mounts `initdb` read-only at `/docker-entrypoint-initdb.d/` exactly as before.
  - `kubectl describe pod quiz` shows the questions image is **pulled first**, since volumes come before containers. `ls -la /docker-entrypoint-initdb.d/` shows the script, and `/questions/random` works.

### 9.4 Accessing files on the worker node's filesystem
- **hostPath** mounts a file or directory from the node itself. Pods on the same node using the same path see the same files, and pods on other nodes see different ones.
  - It's **not for app data**: if the pod moves to another node, its data stays behind. It's meant for system-level pods that read node logs, devices and the like.
  - **It's one of the most dangerous volume types.** For example, mounting `/var/run/docker.sock` lets a container drive the host's container runtime as root. Kubernetes itself doesn't stop ordinary users from using hostPath, so cluster policy has to.
- **Demonstration** (`node-explorer`): an `alpine` pod running `sleep` with `hostPath: {path: /}` mounted at `/host`. `kubectl exec -it node-explorer -- sh`, then `cd /host`, and you're root on the node's whole filesystem. To pin it to a node, set `.spec.nodeName` (`node-explorer.specific-node.pod.yaml`).
- **The `type` field** validates the path before mounting:
  - empty means no check; `Directory`; `DirectoryOrCreate` (created as 0755); `File`; `FileOrCreate` (created as 0644); `BlockDevice`; `CharDevice`; `Socket`.
  - Created entries are owned by the kubelet's user and group. On a mismatch the containers don't run, and the pod's events say why.

### 9.5 ConfigMap, Secret, Downward API, and projected volumes
- **Motivation:** the chapter 5 Envoy sidecar had its config, cert and key baked into the custom `kiada-ssl-proxy` image. Moving the config into a ConfigMap and the cert and key into a Secret allows updates without rebuilds, and the two get different security handling.
- **configMap volume:** each entry becomes a file. It's best for large or multi-line values; env vars suit short values, and both can be mixed. The size limit is about **1 MB**, set by etcd.
  ```yaml
  volumes: [{name: envoy-config, configMap: {name: kiada-ssl-config}}]
  # envoy container:
  volumeMounts: [{name: envoy-config, mountPath: /etc/envoy}]
  ```
  - **Missing ConfigMap:** a missing env-var reference blocks just that container. A missing **volume** source blocks **every** container in the pod, because all volumes must exist first, and the pod sits in `ContainerCreating` with an event explaining why. `optional: true` skips the volume instead.
  - After `kubectl apply -f cm.kiada-ssl-config.yaml`, `/etc/envoy` holds `envoy.yaml` and `status-message`.
  - **Live updates:** unlike env vars, files in a configMap volume **do update** after `kubectl edit`, within about a minute.
  - **Selecting entries:** `items: [{key: envoy.yaml, path: envoy.yaml}]` projects only the listed keys and can rename them. So one ConfigMap can feed env vars to one container and files to another (`pod.kiada-ssl.configmap-volume-clean.yaml`).
- **Two gotchas:**
  - **A mount hides what was there.** Mount over `/etc` and the image's own `/etc` files and subdirectories vanish. To add one file into an existing directory, mount with `subPath: my-app.conf` and `mountPath: /etc/my-app.conf` (a file path).
  - **Atomic updates use symlinks.** `ls -lA /etc/envoy` shows `envoy.yaml -> ..data/envoy.yaml` and `..data -> ..2020_11_14_...`, a timestamped directory. On a change, Kubernetes writes a new timestamped directory and flips the `..data` link, so all files change together and an app watching them never sees a half-update.
    - **subPath mounts bypass this and never update.** Workaround: mount the volume somewhere else and symlink to the file, possibly with the link baked into the image.
- **secret volume:** nearly identical, but uses `secretName` instead of `name`.
  - The Kiada example projects the `kiada-tls` Secret with `items` renaming `tls.crt` to `example-com.crt` and `tls.key` to `example-com.key`, mounted read-only at `/etc/certs`. Envoy can now be the stock `envoyproxy/envoy:v1.14.1` image, so there's one fewer custom image to maintain.
  - Values are **base64-decoded** when written, as they are for env vars. The files sit on **tmpfs**. `defaultMode`, `mode` and `optional` work the same as for ConfigMaps.
- **File permissions and ownership:**
  - The default is `0644` (rw-r--r--). Set `defaultMode: 0740` for the whole volume, or `mode: 0640` per item.
  - In YAML, **keep the leading 0** so the value reads as octal; without it, it's decimal. JSON needs decimal. `kubectl get -o yaml` shows decimal, so the common `420` means `0644`.
  - The entries are symlinks, which always show `rwxrwxrwx`. Use `ls -lL` to see the real target permissions.
  - **The catch:** files are owned by `root:root`. Envoy runs as uid/gid 101 (`envoy`), so with the key at 0640 it can't read it and fails to start.
    - **Fix:** `spec.securityContext.fsGroup: 101` sets a supplemental group for all containers and chowns the volume's files to that group, giving `root envoy` (`pod.kiada-ssl.secret-volume-permissions.yaml`).
    - Only group ownership can be changed, not the owning user.
- **downwardAPI volume:** `items: [{path: name.txt, fieldRef: {fieldPath: metadata.name}}]` mounted at `/etc/pod`. `resourceFieldRef` needs a `containerName`, because the volume is pod-level, and supports a `divisor`. Mode settings work as above.
- **projected volume:** combines ConfigMap, Secret, Downward API and ServiceAccount-token sources in **one directory** while keeping atomic live updates. subPath could also combine them, but then nothing updates.
  - **Example** (`pod.kiada-ssl.projected-volume.yaml`): first change the cert paths in the ConfigMap's `envoy.yaml` to `/etc/envoy/certs/...`. Then define one `etc-envoy` volume:
    ```yaml
    projected:
      sources:
      - configMap: {name: kiada-ssl-config, items: [{key: envoy.yaml, path: envoy.yaml}]}
      - secret: {name: kiada-tls, items: [{key: tls.crt, path: certs/example-com.crt},
                                          {key: tls.key, path: certs/example-com.key, mode: 0600}]}
    ```
    It's mounted read-only once at `/etc/envoy`, and `ls -LR` shows `envoy.yaml` plus `certs/`.
  - **The built-in `kube-api-access-<random>` volume** appears in almost every pod (`kubectl get pod -o yaml | yq .spec.volumes`). It's a projected volume (defaultMode 420) with three sources: a `serviceAccountToken` (about 1 h expiry) as `token`, `ca.crt` from the `kube-root-ca.crt` ConfigMap, and the pod's `namespace` from the Downward API. Pods use it to call the API.
    - **Least privilege:** most pods never call the API, so set `automountServiceAccountToken: false` on the pod or on its ServiceAccount.

### 9.6 Other volume types at a glance
- `kubectl explain pod.spec.volumes` lists them all.
  - **persistentVolumeClaim:** requests persistent storage through a PVC, which binds an existing PersistentVolume or provisions one (chapter 10).
  - **ephemeral:** an inline PVC template that's dynamically provisioned for a single pod and deleted with it.
  - **Deprecated direct types** (`awsElasticBlockStore`, `azureDisk`, `azureFile`, `gcePersistentDisk`, `vsphereVolume` and others): their drivers used to live in the Kubernetes codebase. Today you reach the same storage through a PVC or an ephemeral volume backed by a **CSI** driver.
  - **csi:** configures a CSI driver inline in the pod, without a PVC or PV. Only some drivers support this; PVC or ephemeral volumes are preferred for portability.
- **Big picture:** this chapter covered volumes that die with the pod. Persistent storage gets its own chapter.

### My notes and questions
- 
---

## 10. Persisting data with PersistentVolumes

**Framing.** Developers shouldn't need to know which storage technology a cluster runs. They state what they need (size, access mode, class) in a **PersistentVolumeClaim**, and the cluster finds or creates a **PersistentVolume** to match. This chapter covers dynamic and static provisioning, access modes, StorageClasses and CSI drivers, reclaim policies, resizing, snapshots and cloning, and ephemeral PVCs.

### 10.1 Introducing persistent storage in Kubernetes
- **Three objects:**
  - **PersistentVolume (PV):** represents an actual storage volume. It's cluster-scoped and usually created by a **CSI driver**, which has a controller that provisions volumes and a per-node component that attaches and mounts them. There's one driver per technology: NFS, Azure Disk, GCE PD and so on.
  - **PersistentVolumeClaim (PVC):** the user's claim on a PV. Its life is independent of pods. Once you hold the claim, the volume is exclusively yours and you can delete and recreate pods without losing it. Deleting the PVC releases the volume.
  - **StorageClass:** a named class of storage that names a provisioner and parameters. If clusters use consistent names like `standard` and `fast`, PVC manifests stay portable across clusters. **PVCs ship with the app's manifests; PVs don't.**
- **In a pod:** a `persistentVolumeClaim` volume names the claim and carries no infrastructure details such as an NFS server IP. When the pod is scheduled, Kubernetes follows the PVC to its PV and mounts the storage.
- **Many pods, one PVC:** allowed. Whether those pods can run on different nodes depends on whether the technology can attach to several nodes at once; if not, they all have to land on the node that attached it first.
- **Dynamic provisioning** (the norm today):
  - The admin installs CSI drivers (registered as `CSIDriver` objects) and creates StorageClasses. A user creates a PVC, the provisioner creates the storage and the PV, and Kubernetes binds them.
  - **Lifecycle:** the PVC is Pending, then Bound. Pods come and go. Deleting the PVC usually deletes the PV and the storage too, though they can be retained.
- **Static provisioning** (still used, for example for pre-provisioned local disks):
  - The admin creates the storage and the PV objects. A user's PVC either names a specific PV or states requirements (minimum size, access mode), and Kubernetes binds a match that then can't be claimed by anyone else.
  - **Lifecycle:** the PV goes Available, Bound, then **Released** after the claim is deleted. A Released PV is never re-bound automatically. With a Retain policy, the admin cleans up and makes it Available again by hand. With Delete, it's removed.
  - One cluster can mix both approaches.

### 10.2 Dynamically provisioning a PersistentVolume
- **Goal:** the quiz pod's emptyDir loses everything when the pod is deleted, so switch it to a PVC.
- **Minimal PVC** (`pvc.quiz-data.default.yaml`):
  ```yaml
  kind: PersistentVolumeClaim
  metadata: {name: quiz-data}
  spec:
    resources: {requests: {storage: 1Gi}}
    accessModes: [ReadWriteOncePod]
  ```
  - Size and access modes are the only required fields. Leaving out `storageClassName` means the cluster default is used, which keeps the manifest portable.
- **StorageClasses:** `kubectl get sc`.
  - GKE has `premium-rwo`, `standard` and `standard-rwo` (default). Kind has a single `standard (default)` using `rancher.io/local-path`.
  - A PVC that names a nonexistent class stays **Pending**, with repeated `ProvisioningFailed` events.
- **Size:** dynamic provisioning creates exactly the requested size. Static binding considers only PVs of **at least** that size.
- **Access modes** (kubectl abbreviation in brackets):
  - **ReadWriteOncePod (RWOP):** one pod, cluster-wide, read-write.
  - **ReadWriteOnce (RWO):** one *node* read-write, and any number of pods on that node.
  - **ReadWriteMany (RWX):** read-write on many nodes.
  - **ReadOnlyMany (ROX):** read-only on many nodes.
  - There's no ReadOnlyOnce. Just mount an RWO volume read-only.
- **volumeMode:** `Filesystem` (default, mounted as a directory) or `Block` (a raw device with no filesystem overhead, used by some databases).
- **What `kubectl get pvc` tells you:**
  - `Bound`: it's done.
  - `Pending` with a class shown: the class probably uses **WaitForFirstConsumer**, so it waits for a pod.
  - `Pending` with no class: the cluster has no default class, so use another cluster.
- **Using it in the pod** (`pod.quiz.yaml`): `volumes: [{name: quiz-data, persistentVolumeClaim: {claimName: quiz-data}}]`, mounted at `/data/db` as before. The only other field is `readOnly`.
  - After the pod is created, `kubectl get pvc` shows Bound to `pvc-5d9b...` (1Gi, RWOP). `kubectl get pv` shows reclaim policy Delete and the claim `default/quiz-data`.
  - Populate the database with `insert-questions.sh`, then check through the API server proxy: `kubectl get --raw /api/v1/namespaces/default/pods/quiz/proxy/questions/random`.
- **Detach and reuse:** deleting the pod detaches the volume from the node if no other pod there uses it. The PVC and the binding stay. Recreate the pod, on any node, and the questions are still there. That's the whole point, since pods get replaced all the time.
- **Deleting the PVC:**
  - After `kubectl delete pod quiz` and `kubectl delete pvc quiz-data`, the PV shows **Released** with its old claim still listed, and with a Delete policy it's removed.
  - **Reclaim policies** (`persistentVolumeReclaimPolicy` on the PV, `reclaimPolicy` on the class):
    - **Retain:** an admin reclaims it manually. This is the default for manually created PVs.
    - **Delete:** the PV and the storage are removed. This is the default for dynamic PVs.
    - **Recycle:** deprecated; it wiped the files and reused the PV.
  - **Tip:** switch a PV to Retain *before* deleting the claim if you want to keep the data. **Warning:** changing a Released PV from Retain to Delete deletes it and its storage.
- **RWOP in practice:** a second pod using the same claim (`pod.quiz2.yaml`) stays **Pending**.
- **RWO demo** (`pvc.demo-read-write-once.yaml`, `pod.demo-read-write-once.yaml`):
  - The pod manifest uses `generateName: demo-read-write-once-` and a label, so you run `kubectl create -f` several times; `apply` doesn't work with generateName.
  - Each busybox pod lists the files on the volume, then writes `$HOSTNAME.txt`.
  - **Result:** pods on the first node run and see each other's files. Pods on other nodes are stuck in `ContainerCreating` with a `FailedAttachVolume` **Multi-Attach error**. Clean up with `kubectl delete pods -l app=...`.
- **RWX:** none of GKE's default classes support it. Enabling the `GcpFilestoreCsiDriver` add-on (plus the Filestore API) adds `*-rwx` classes. Demo files are `pvc/pod.demo-read-write-many.yaml`, and `kubectl delete pods,pvc -l app=...` cleans up.
- **ROX and cloning:** a freshly provisioned ROX volume would be empty and useless, so pre-fill it from a **data source**.
  ```yaml
  spec:
    accessModes: [ReadOnlyMany]
    dataSourceRef: {kind: PersistentVolumeClaim, name: demo-read-write-once}
  ```
  - This clones any PV regardless of access mode. The older `dataSource` field is expected to be deprecated.
  - Pods mount it with `persistentVolumeClaim: {claimName: ..., readOnly: true}`. Readers on several nodes all list the files written by the RWO pods.
- **StorageClasses in depth:**
  - GKE with Filestore groups its classes into standard, premium and enterprise, each in rwo and rwx flavours.
  - Each class names a provisioner plus parameters. For example, `standard-rwo` uses `pd.csi.storage.gke.io` with `type: pd-balanced`, and `premium-rwo` uses the same driver with `pd-ssd`.
  - `kubectl get sc standard-rwo -o yaml` shows the default marker annotation `storageclass.kubernetes.io/is-default-class: "true"`, plus `allowVolumeExpansion: true`, `reclaimPolicy: Delete` and `volumeBindingMode: WaitForFirstConsumer`.
  - **There's no spec or status section**, and alphabetical ordering can put fields above apiVersion, so read carefully.
  - **volumeBindingMode:**
    - **Immediate:** provision and bind as soon as the PVC exists. Only suitable for storage that every node can reach.
    - **WaitForFirstConsumer:** wait until the first pod using the claim is created. Most classes use this now; GKE's old `standard` is Immediate.
  - Admins can add more classes reusing a provisioner with different parameters, or install new provisioners.
- **CSI drivers:** storage support moved **out of tree** so new technologies don't need changes to Kubernetes.
  - `kubectl get csidrivers` lists them, and their names match the `provisioner` values in StorageClasses (GKE: `filestore.csi.storage.gke.io`, `pd.csi.storage.gke.io`).
  - The `spec` holds low-level flags (`attachRequired`, `fsGroupPolicy`, `volumeLifecycleModes`...) and is created by the vendor's install, not by you.
  - There's a controller plus a node agent per node; on GKE you'll see `pdcsi-node-xyz` pods in kube-system.

### 10.3 Statically provisioning a PersistentVolume
- **Example: a node-local PV.** Some apps want locally attached, very low-latency disks. A **local PV** fixes hostPath's problems:
  - The scheduler always places the pod on the node that has the disk.
  - It's safer, because only admins create PVs, so users can't point at arbitrary host paths.
- **Admin steps:**
  - Simulate a disk by creating `/tmp/my-disk` on a node, with `gcloud compute ssh` on GKE or `docker exec kind-worker mkdir /tmp/my-disk` on Kind.
  - Create StorageClass `local` (`sc.local.yaml`) with `provisioner: kubernetes.io/no-provisioner` (manual provisioning) and `volumeBindingMode: WaitForFirstConsumer`, so binding waits for scheduling.
  - Create the PV `local-disk-on-my-node` (`pv.local-disk-on-my-node.yaml`): `accessModes: [ReadWriteOnce]`, `storageClassName: local`, `capacity: 10Gi`, `local: {path: /tmp/my-disk}`, and a **`nodeAffinity`** with a `kubernetes.io/hostname In [<node>]` term.
  - `kubectl get pv` shows it **Available** with an empty CLAIM.
- **User steps:** create PVC `quiz-data-local` (`local` class, 1Gi, RWO). It stays Pending until pod `quiz-local` is created.
  - Then the PVC binds, the scheduler sees the volume is only reachable from one node and places the pod there, and the containers start with the disk mounted. Mongo's files appear in `/tmp/my-disk`.
- **Other pre-provisioned types:** the same flow works for network storage by using another volume type, or `csi`, instead of `local`, with a matching class.
- **Release and reuse:**
  - Static PVs usually use **Retain**. Delete the pod and the PVC, and the PV goes **Released** with its claim still recorded.
  - Recreate the PVC and pod, and **both stay Pending**. A Released PV may hold someone's data, so it's never re-bound automatically; the recorded claim helps the admin decide whether wiping is safe.
  - **To make it Available again:** delete and recreate the PV object. That's safe because the object is only a *pointer* to the storage, so the data remains. Alternatively, remove `spec.claimRef`. The waiting claim then binds again, and the new pod sees the old Mongo files.
- **Deleting things while in use:**
  - `kubectl delete pv` on a bound PV blocks. Ctrl-C doesn't cancel it, and the PV sits in **Terminating** until its claim is gone.
  - `kubectl delete pvc` while a pod uses it also stays **Terminating** until the pod is deleted.
  - The running app is unaffected throughout: **Kubernetes never kills pods to reclaim disks.**
- **The underlying storage isn't deleted** with a static PV. That includes cloud disks: check `gcloud compute disks list` and delete strays to avoid costs. Dynamic disks are normally deleted with their PV.

### 10.4 Managing PersistentVolumes
- **Resizing:**
  - A PVC's spec is **immutable except `resources.requests`** (and `volumeAttributesClassName`). So changing the class means creating a new PVC.
  - Growing works if the class has **`allowVolumeExpansion`**. Re-apply `quiz-data` with `storage: 10Gi`. Sizes can only grow.
  - `kubectl get pvc` still shows 1Gi, because CAPACITY reports the PV, not the request. `kubectl describe pvc` shows the condition `FileSystemResizePending`, waiting for the pod to be (re)started.
  - **Recreate the pod** and it shows 10Gi.
- **Snapshots** (if the CSI driver supports them):
  - First a **VolumeSnapshotClass**, the counterpart of a StorageClass (`vsclass.pd-csi.yaml`): `apiVersion: snapshot.storage.k8s.io/v1`, `driver: pd.csi.storage.gke.io`, `deletionPolicy: Delete`, and optional parameters.
  - Then a **VolumeSnapshot** (`vs.quiz-data-1.yaml`): `spec: {volumeSnapshotClassName: pd-csi, source: {persistentVolumeClaimName: quiz-data}}`. The source can instead be an existing VolumeSnapshotContent.
  - `kubectl get vs` shows `READYTOUSE false`, then `true` with `RESTORESIZE 10Gi`. CREATIONTIME is when the snapshot was actually taken; AGE is when the request object was made.
  - **The analogy:** VolumeSnapshot is to **VolumeSnapshotContent** as PVC is to PV. The request is namespaced; the real thing is cluster-scoped and admin territory (`kubectl get vsc`). Each new snapshot needs a new VolumeSnapshot and gets a new content object.
- **Restoring:** a new PVC (`quiz-data-from-snapshot`) with `dataSourceRef: {apiGroup: snapshot.storage.k8s.io, kind: VolumeSnapshot, name: quiz-data-1}`.
  - **apiGroup is mandatory for snapshots**, while it can be omitted for a PVC source.
  - With WaitForFirstConsumer you also need a pod (`pod.quiz-from-snapshot.yaml`) to trigger the restore.

### 10.5 Creating ephemeral PersistentVolumes for individual pods
- **The `ephemeral` volume type** embeds a **`volumeClaimTemplate`**. When the pod is created, a PVC is made from it for that pod alone, and it's deleted with the pod.
  ```yaml
  volumes:
  - name: my-volume
    ephemeral:
      volumeClaimTemplate:
        spec: {accessModes: [ReadWriteOnce], resources: {requests: {storage: 1Gi}}}
  ```
  - In `pod.demo-ephemeral.yaml`, busybox touches `/mnt/ephemeral/file-created-by-$HOSTNAME.txt`, and `terminationGracePeriodSeconds: 0` speeds up cleanup.
  - At first the pod shows `FailedScheduling: waiting for ephemeral volume controller to create the persistentvolumeclaim "demo-ephemeral-my-volume"`. **The PVC's name is `<pod>-<volume>`.**
  - Then the PVC binds to a dynamic PV (RWO, Delete) and the pod runs. Delete the pod and the PVC and PV disappear.
- **Why not just emptyDir?**
  - It's a real PV, local or network-attached, with every PV feature: snapshots, data sources and resizing.
  - It has a **hard size** the pod can't exceed, which emptyDir doesn't enforce.
- **Further reading:** use `kubectl explain` on the PVC, PV, StorageClass, VolumeSnapshot and CSIDriver resources.

### My notes and questions
- 
---

# Part 4: Connecting and exposing applications

## 11. Exposing pods with services

**Framing.** Replicated pods come and go with changing IPs, so clients need one stable address that load-balances across them. That's a **Service**. This chapter wires the Kiada suite together (Kiada calls Quote and Quiz), covers the service types for internal and external access, the Endpoints and EndpointSlice objects behind them, DNS records including headless and ExternalName services, locality-aware routing, and readiness probes that decide which pods get traffic.

### Pod networking recap
- Set up with `kubectl apply -f SETUP/ --recursive`, which creates several kiada, quote and quiz pods, including canaries.
- **Every pod has its own IP on one flat, NAT-free network.** Neither source nor destination addresses are rewritten between pods, so a receiver sees the sender's real IP.
  - This holds whatever the physical topology between nodes. It's usually a software-defined overlay, and every network plugin must behave this way. To apps it looks like one LAN switch.

### 11.1 Exposing pods via services
- **Why services:**
  - Pods are ephemeral: they get evicted, nodes fail, replicas are scaled down.
  - A pod's IP is only known once it's scheduled.
  - Horizontal scaling means many IPs for one function, and clients want one name and IP that load-balances.
  - External clients need a proper entry point; port-forward is for development only.
- **A Service** gets a stable IP for its whole life. Connections to it are forwarded to one of its backing pods, so pods can scale and move freely.
  - **Kiada 0.5** calls the Quote and Quiz services. Even the single quiz pod sits behind a service, because its IP changes on every recreation.
  - **Membership is decided by a label selector**, matching within the service's own namespace. `app: quote` matches both the stable pods and `quote-canary` (`rel: canary`); other labels don't matter.
- **Types:** `ClusterIP` (the default, internal only), `NodePort`, `LoadBalancer` and `ExternalName`.
- **Manifest:**
  ```yaml
  kind: Service
  metadata: {name: quote}
  spec:
    type: ClusterIP
    selector: {app: quote}
    ports: [{name: http, port: 80, targetPort: 80, protocol: TCP}]
  ```
  - Name every port; it's required when there are several. `targetPort` can be a **named container port**, so pods using different numbers still work.
- **`kubectl expose pod quiz --name quiz`** copies *all* the pod's labels into the selector, here `app=quiz,rel=stable`, which would exclude future canaries.
  - Fix it with `kubectl set selector service quiz app=quiz`, which is also a handy way to switch traffic between versions.
  - Then `kubectl edit svc quiz` to change `port` from 8080 to 80 while leaving `targetPort: 8080`.
- `kubectl get svc -o wide` shows the type, cluster IP and selector. `kubectl describe svc` gives detail.
- **Basic spec fields:** `type`, `clusterIP` (normally auto-assigned; `None` makes it headless), `selector` (omit it and you manage endpoints yourself), and `ports` (name, protocol, appProtocol, port, nodePort, targetPort).
- **Dual stack:** `ipFamilyPolicy` is `SingleStack` (default), `PreferDualStack` or `RequireDualStack` (fails on single-stack clusters). `spec.ipFamilies` shows or chooses IPv4/IPv6. `spec.clusterIPs` holds both addresses, in the same order as ipFamilies.
- **Testing internal services:** ClusterIPs are only reachable from pods and nodes.
  - Use `kubectl exec -it quote-001 -c nginx -- sh` and `curl http://<cluster-ip>`.
  - `kubectl port-forward svc/x` **bypasses the service**: it just picks one pod.
  - Looping curl against the quote service hits a different pod each time, so it load-balances.
- **sessionAffinity:** `None` (default) or `ClientIP`, which pins a client IP to one pod for `sessionAffinityConfig.clientIP.timeoutSeconds` (default 3 h). **There's no cookie affinity**, because services work at layer 4 (TCP/UDP) and don't understand HTTP.
- **DNS:** the cluster DNS (CoreDNS, or kube-dns on some clusters) resolves service names.
  - Names: `quiz` within the same namespace; `quiz.kiada` from anywhere; also `quiz.kiada.svc` and `quiz.kiada.svc.cluster.local`. The suffix is configurable per cluster.
  - Short names work because of the `search` line in the pod's `/etc/resolv.conf` (`kiada.svc.cluster.local svc.cluster.local cluster.local ...`, `ndots:5`). The `nameserver` 10.96.0.10 is the `kube-dns` service in kube-system.
  - **dnsPolicy:** `ClusterFirst` (default: cluster DNS, then the node's), `Default` (the node's DNS), `None` (you supply `dnsConfig`), or `ClusterFirstWithHostNet` (for host-network pods). `dnsConfig` tweaks resolv.conf further (`pod-with-dns-options.yaml`).
- **Environment variables (legacy discovery):**
  - At container start, every service in the namespace gets `<NAME>_SERVICE_HOST`, `_SERVICE_PORT` and `_PORT_80_TCP_*` variables, uppercased with hyphens turned into underscores. Pods created before a service don't have them; restart with `kubectl exec quote-001 -c nginx -- kill 1` to see them.
  - **Pitfall:** with very many services, containers fail with "argument list too long". Set `enableServiceLinks: false`.
- **You can't ping a service IP.** It's virtual and only means something together with one of the service's ports, so ping shows 100% loss even when the service works.
- **Wiring Kiada:** the app reads `QUOTE_URL=http://quote/quote` and `QUIZ_URL=http://quiz`, which you set in `env` (`kiada-stable-and-canary.yaml`). Port-forward to `kiada-001` and the response shows a tip, a pop-quiz question and a request-info block. The browser at /html shows the quote and the quiz. The quote pods' logs show requests spread across replicas.

### 11.2 Exposing services externally
- **Four options:**
  - `spec.externalIPs`: rare. Traffic arriving at a node for that IP is treated as service traffic.
  - **NodePort.**
  - **LoadBalancer.**
  - **Ingress**, which exposes many services through one IP (chapter 12).
- **NodePort:** opens the same port (30000 to 32767) on **every node**, in addition to the cluster IP. A connection to any node is forwarded to a matching pod anywhere in the cluster.
  ```yaml
  spec:
    type: NodePort
    selector: {app: kiada}
    ports:
    - {name: http,  port: 80,  nodePort: 30080, targetPort: 8080}
    - {name: https, port: 443, nodePort: 30443, targetPort: 8443}
  ```
  - That's six port numbers to keep straight: node port, then service port, then pod port. Omit `nodePort` to avoid conflicts.
  - `kubectl get svc` shows `80:30080/TCP,443:30443/TCP`. Find node IPs with `kubectl get nodes -o wide` (INTERNAL-IP and EXTERNAL-IP). Even the control-plane node works.
  - On GKE, open the firewall: `gcloud compute firewall-rules create gke-allow-nodeports --allow=tcp:30000-32767`. On macOS, VM-based nodes may be unreachable from the host. Minikube has `minikube service <name>`.
  - **Observations:** a request to kind-worker was served by a pod on kind-worker2, so it was forwarded. And the **client IP the pod sees is the node's IP**, not the real client's (see 11.2.3).
- **LoadBalancer:** an extension of NodePort. The cloud provisions a real L4 load balancer that sends traffic only to **healthy nodes'** node ports and spreads it evenly.
  - The manifest is the NodePort one with `type: LoadBalancer`. Apply it over the existing service to keep the cluster IP.
  - `EXTERNAL-IP` shows `<pending>` until the LB is ready, or forever if the cluster doesn't support LBs, in which case it still works as a NodePort.
  - **On bare metal**, install **MetalLB** (`install-metallb-kind.sh` for Kind).
  - **Extra fields:** `loadBalancerClass`, `loadBalancerIP` (if the provider supports it), `loadBalancerSourceRanges` (allowed client CIDRs, not supported everywhere), `allocateLoadBalancerNodePorts` (some LBs reach pods directly).
- **externalTrafficPolicy:**
  - **`Cluster`** (default): any node forwards to any pod. That means an extra hop and **SNAT**, because the receiving node must replace the source IP so replies come back through it. The client IP is lost.
  - **`Local`**: nodes only forward to their own pods. No extra hop, and the **client IP is preserved**. But:
    - A node with no local pod leaves connections hanging, so the LB uses **`healthCheckNodePort`** to send traffic only to nodes that have endpoints.
    - **Uneven spread:** with one pod on node A and two on node B, an even LB split gives 50%, 25% and 25%, compared with 33% each under Cluster.
  - It's a trade-off, decided per service.

### 11.3 Managing service endpoints
- **Endpoints object:** `kubectl describe svc` gets its pod list from an **Endpoints** object with the service's name (`kubectl get ep`; the kind is plural, so `kubectl get endpoint` fails).
  - It contains `subsets`, each with `addresses` (ip, nodeName, targetRef to the pod) and `ports`. Pods using different port numbers form separate subsets.
  - It's created and kept up to date automatically as matching pods appear and disappear.
- **EndpointSlice:** a big Endpoints object has to be resent to every node on each change, which hurts large clusters. So Endpoints is **deprecated** in favour of slices.
  - Each slice holds one port set and at most 1,000 endpoints (100 by default) and 100 ports, so a service can have many slices.
  - Slices have random-suffix names (`kiada-m24zq`). Filter with `-l kubernetes.io/service-name=kiada`. There's no short name for `endpointslices`.
  - `kubectl describe endpointslice kiada` matches the prefix and shows ports plus endpoints with `Conditions: Ready`, `TargetRef` and `Topology` (the node's hostname or zone, used for routing).
- **Manual endpoints:** create a Service **without a selector** plus an **Endpoints object with the same name**. Kubernetes mirrors it into an EndpointSlice for you.
  - **Use case:** give an external system a cluster name and IP. Example `external-service`: port 80, with endpoints `1.1.1.1` and `2.2.2.2` on port 88.
  - **Migration trick:** add a selector later and Kubernetes takes over the endpoints, pointing at in-cluster pods. Remove the selector to move a service out of the cluster. Either way the cluster IP stays the same and clients don't notice.

### 11.4 Understanding DNS records for Service objects
- **Test pod:** `kubectl run -it --rm dns-test --image=giantswarm/tiny-tools`, which has host, nslookup and dig. Use `dig +search quote` or the FQDN.
- **A/AAAA records:** `nslookup quote` gives `quote.kiada.svc.cluster.local` and the cluster IP. For a LoadBalancer service, DNS returns only the **cluster IP**, never the external one.
- **SRV records** exist per port: `nslookup -query=SRV kiada` lists ports 80 and 443. The named form is `_http._tcp.kiada`.
  - `any.kiada.svc.cluster.local` lists all services in a namespace, and `any.any...` the whole cluster.
  - Protocols like SIP and XMPP rely on SRV. GKE's kube-dns doesn't support all these queries.
- **Headless services** (`clusterIP: None`): DNS returns **one A record per ready pod** instead of a cluster IP.
  - **Use cases:** clients that load-balance themselves, connect to all pods, or need pods to reach each other, while staying Kubernetes-agnostic by using DNS rather than the API.
  - `quote-headless` resolves to the four quote pod IPs. DNS rotates the order, so plain clients still spread their requests. `curl --verbose` shows a direct connection to a pod IP rather than the cluster IP.
  - Selector-less services can be headless too: one record per manual endpoint (`svc.external-service-headless.yaml`).
- **ExternalName services** create a **CNAME** alias:
  ```yaml
  spec: {type: ExternalName, externalName: worldtimeapi.org}
  ```
  - There are no endpoints and no cluster IP. Clients connect straight to the target: `curl http://time-api/api/timezone/CET`.
  - `nslookup time-api` shows `canonical name = worldtimeapi.org` plus its IPv4 and IPv6 addresses.

### 11.5 Configuring services to route traffic to nearby endpoints
- **`internalTrafficPolicy: Local`:** pod traffic goes only to endpoints on the **same node**. If there's none, the connection fails.
  - It behaves like a set of per-node services. The use case is a per-node system pod that manages a local device and is reached through a stable service IP.
  - **Demo:** `quote-local`. Kiada pods on kind-worker only ever hit quote pods on kind-worker. Delete those pods and you get "Connection refused".
- **Topology-aware hints** (multi-zone clusters, to cut cross-zone latency and cost):
  - Nodes need the zone label, and the service needs the annotation `service.kubernetes.io/topology-aware-hints: Auto`.
  - The **EndpointSlice controller** adds `hints.forZones` to each endpoint, sharing endpoints out by each zone's **allocatable CPU cores**. Traffic usually stays in-zone, but not always, for balance.
  - Each node's proxy then considers only the endpoints hinted for its zone, provided *all* endpoints have hints. For now you can only switch it on or off.

### 11.6 Managing the inclusion of a pod in service endpoints
- **The problem:** a matching pod receives traffic as soon as it exists, even while it's still loading config or data or warming caches.
- **Readiness probes** are run periodically by the kubelet, like liveness probes.
  - **Failing doesn't restart the container**; it only removes the pod from service endpoints.
  - What "ready" means is up to the app.
  - Types: `exec` (exit code), `httpGet` (status code), `tcpSocket` (connects or not).
  - **Timing:** `initialDelaySeconds`, `periodSeconds`, `failureThreshold`, `timeoutSeconds`, plus **`successThreshold`**, the number of consecutive successes needed to become ready. If there's a startup probe, the readiness delay starts once it succeeds.
- **Mock demo** (`pod.kiada-mock-readiness.yaml`): an exec probe runs `ls /var/ready` with delay 10, period 5, failure 3, success 2 and timeout 2.
  - Delete the other kiada pods except kiada-001 first, to make it clearer.
  - The pod shows `1/2` READY. Envoy has no probe and so counts as ready at once.
  - In Endpoints it appears under **`notReadyAddresses`**; in the EndpointSlice its condition is `ready: false`. All traffic goes to kiada-001.
  - `touch /var/ready`: it's still not ready straight away, because two successes 5 s apart are needed (`kubectl describe` shows `#success=2`). It's ready about 10 s later. `rm` the file and it drops out again.
  - **`publishNotReadyAddresses: true`** treats not-ready pods as ready, for example so every pod gets DNS records.
  - **Not how to do it for real.** To pull a pod manually, delete it or change its labels. **Tip:** add an `enabled=true` label to the selector and remove that label from a pod to take it out.
- **Real-world probes:**
  - **Always define one.** Otherwise new pods get connections that fail until the app is up.
  - **Minimal:** `httpGet: {port: 8080, path: /, scheme: HTTP}`. A status from 200 to 399 means ready; anything else, or a failed connection, means not ready.
  - **Better, probe what the pod is for:** the Quote pod probes `/quote` with `failureThreshold: 1`, so it's only ready once the quote file exists (`pod.quote-readiness.yaml`). Delete the file and it drops out of `kubectl get endpoints quote` until the writer recreates it.
  - **Dedicated endpoint:** for example `/healthz/ready` or `/readyz`. Quiz-api's Go handler tries `s.db.Connect()` and returns 500 with the error or 200 "Readiness check successful". It's easy to extend later, say with a cache-warmed check.
- **Dependencies in readiness:**
  - An in-pod dependency like Mongo is fine to check. **External** dependencies like Kiada's Quote and Quiz services are risky.
  - The default timeout is just **1 s**. A brief network blip could fail *every* Kiada pod at once, leaving no endpoints, and recovery waits for period × successThreshold.
  - **Rule of thumb:** don't test external dependencies; do test those within the pod. Kiada's `/healthz/ready` just returns 200 "Ready" (`pod.kiada-readiness.yaml`).
- **On shutdown:** deleting a pod removes it from all services as well as signalling it, so the probe doesn't need to fail on termination.

### My notes and questions
- 
---

## 12. Using Ingress to route traffic to services

**Framing.** A LoadBalancer service needs one public IP per service, which gets costly with many services and offers nothing beyond layer 4. An **Ingress** exposes many services through one entry point and works at layer 7 (HTTP), so it can route by host and path, terminate TLS, and offer extras such as cookie affinity and URL rewriting. If a Service is an abstraction over pods, an Ingress is an abstraction over services.

### 12.1 Introducing Ingresses
- **The word:** ingress means the act of entering, or a means of entry.
- **Three parts:**
  - The **Ingress API object**, which holds your configuration.
  - An **L7 load balancer or reverse proxy** that routes the traffic. A *reverse* proxy sits near the servers and handles incoming traffic, unlike a forward proxy near clients. The book calls it "the proxy" to avoid confusing it with a LoadBalancer service's L4 balancer.
  - The **ingress controller**, which watches the API and deploys and configures the proxy.
  - People often say "ingress controller" for both the controller and the proxy, but they're separate components that usually share a pod or container.
- **One Ingress, many services:** in the Kiada example, `kiada.example.com` goes to the kiada service, `api.example.com/quote` to quote, and `api.example.com/questions` to quiz. Both DNS names point at the same Ingress IP (1.2.3.4).
  - Backing services can stay ClusterIP, though some implementations need NodePort.
  - Usually there's one Ingress per namespace. Each Ingress normally gets its own IP, but some implementations share one entry point across the cluster.
- **Controllers:** not built in; they're a cluster add-on.
  - Sometimes the proxy is outside the cluster: GKE's controller drives Google Cloud's L7 load balancer, which can route multi-zone traffic to the best zone.
  - Popular choices: Nginx, Ambassador, Contour and Traefik, mostly built on Nginx, HAProxy or Envoy.
  - **How a controller works:** it watches Ingress, Service and Endpoints/EndpointSlice objects, turns them into proxy configuration (virtual hosts, each with a list of endpoint IPs), and makes the proxy reachable, often through a LoadBalancer service. It updates the proxy on changes and tears it down on delete.
- **Request flow:** the client resolves `kiada.example.com` through public DNS to the proxy IP, then sends the request with `Host: kiada.example.com`. **The proxy forwards straight to a pod IP**, not the service IP, which is how most implementations work.
- **Installing a controller:**
  - Clouds ship their own: GKE has GLBC, AWS the AWS Load Balancer Controller, Azure AGIC.
  - The book uses the **Kubernetes-community Nginx ingress controller**. There's a separate one from the Nginx authors; start with the community one.
  - **Kind:** use `Chapter12/create-kind-cluster.sh`, which maps ports 80 and 443 to the host and labels the control plane `ingress-ready=true`, then apply the ingress-nginx `deploy/static/provider/kind/deploy.yaml`.
  - **Minikube:** `minikube addons enable ingress`, plus `minikube tunnel` if needed.

### 12.2 Creating and using Ingress objects
- **Setup:** create the kiada namespace and `kubectl apply -f SETUP/ --recursive`. The kiada service is ClusterIP with port 80 to 8080 and 443 to 8443.
- **First Ingress** (`ing.kiada-example-com.yaml`):
  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  metadata: {name: kiada-example-com}
  spec:
    rules:
    - host: kiada.example.com
      http:
        paths:
        - path: /
          pathType: Prefix
          backend: {service: {name: kiada, port: {number: 80}}}
  ```
  - Name objects after their hosts or paths. **On GKE, names can't contain dots** ("invalid loadbalancer name").
  - Applying right after installing the controller can fail with "failed calling webhook"; just retry.
- **Inspecting:**
  - `kubectl get ing` shows CLASS, HOSTS, ADDRESS and PORTS.
  - `kubectl describe ing` lists each rule's host, path, backend service *and its endpoints*, plus the default backend. A "default-http-backend not found" error there can be ignored for now.
  - The address is also in `status.loadBalancer.ingress[].ip` (or `hostname`).
  - **No address after a few minutes** means no controller picked it up. Check that it's running, and whether you need an ingress class (see 12.5).
  - On Minikube in a VM, "localhost" is misleading; use `minikube ip`.
- **Reaching it:**
  - In production, add DNS A records pointing the hosts at the Ingress IP.
  - Locally, routing depends on the **Host header**, so hitting the bare IP won't work. Use `curl --resolve kiada.example.com:80:<IP> http://kiada.example.com`, or put the host names in `/etc/hosts` (on Windows, `C:\Windows\System32\Drivers\etc\hosts`).
- **Path-based routing** (`api-example-com`): one host, two paths.
  - `/quote` uses **Exact** and goes to quote's port `http`.
  - `/questions` uses **Prefix** and goes to quiz's port `http`.
  - Ports can be referenced by name. **There's no URL rewriting by default**: the backend sees the same path.
- **pathType semantics:**
  - **Exact:** a case-sensitive exact match, so `/foo` doesn't match `/foo/`.
  - **Prefix:** matching is **element by element**, splitting on `/`, so `/foo` matches `/foo` and `/foo/bar` but not `/foobar`. Trailing slashes don't matter. Case-sensitive.
  - **ImplementationSpecific:** up to the controller; for example, GKE supports wildcards like `/foo/*`.
  - When several paths match, **Exact wins**.
- **Multiple rules in one object** (`ing.kiada.yaml`): combine both hosts into one Ingress to use **one public IP instead of two**. Delete the old Ingresses and update DNS, hosts or `--resolve` for the new IP.
- **Host wildcards:**
  - `*.example.com` matches `kiada.example.com` but not `example.com` or `foo.kiada.example.com`, because a wildcard covers exactly one DNS label.
  - An exact host beats a wildcard. Omitting `host` matches any host.
- **Default backend:** without one, unmatched requests get a 404.
  - Set `spec.defaultBackend: {service: {name: fun404, port: {name: http}}}` (`ing.kiada.defaultBackend.yaml`). Some controllers fall back to `default-http-backend` in kube-system.
  - `all.fun404.yaml` holds the pod and service: a pod running `luksa/static-http-server` with args `--listen-port=8080 --response-code=404 --text=...`, and a service with port 80 to `targetPort: http`.
  - `curl api.example.com/unknown-path` returns the custom text.
  - An Ingress with **only a default backend** sends all traffic to one service, which is still useful over a plain LoadBalancer service for L7 features like TLS.

### 12.3 Configuring TLS for an Ingress
- **Two approaches:** pass TLS through to the pod, or terminate it at the proxy.
- **Passthrough isn't standardized.** It's done through controller annotations; Nginx uses `nginx.ingress.kubernetes.io/ssl-passthrough: "true"` and the controller has to be started with `--enable-ssl-passthrough`.
- **Termination at the proxy** (standard): HTTPS from the client, plain HTTP to the pod, so the app doesn't need to speak TLS.
  - **Create a cert:** `openssl req -x509 -newkey rsa:2048 -keyout example.key -out example.crt -sha256 -days 7300 -nodes -subj '/CN=*.example.com' -addext 'subjectAltName = DNS:*.example.com'`, then `kubectl create secret tls tls-example-com --cert=example.crt --key=example.key`, which stores `tls.crt` and `tls.key`. Or use `secret.tls-example-com.yaml`.
  - **Reference it** (`ing.kiada.tls.yaml`): `spec.tls: [{secretName: tls-example-com, hosts: ["*.example.com"]}]`. It's a list, so several certs are allowed. **The hosts must match the certificate's names.**
  - **Test:** `curl https://kiada.example.com --resolve kiada.example.com:443:<IP> -k -v` shows subject `CN=*.example.com` and HTTP/2.
  - **Bonus:** quote and quiz are now also on HTTPS, even though their pods only speak HTTP.

### 12.4 Additional Ingress configuration options
- `kubectl explain ingress.spec` shows only four fields: `defaultBackend`, `rules`, `tls` and **`ingressClassName`**. Everything else a proxy can do can't fit one schema, so it's set through **annotations** or **controller-specific custom objects**.
  - The Nginx annotations cover auth, affinity, rewrites, redirects, CORS and more.
- **Annotations example: cookie affinity**, which services can't do at L4 (`ing.kiada.nginx-affinity.yaml`):
  ```yaml
  annotations:
    nginx.ingress.kubernetes.io/affinity: cookie
    nginx.ingress.kubernetes.io/session-cookie-name: SESSION_COOKIE
  ```
  - The prefix means other controllers ignore these.
  - `curl -I` shows `Set-Cookie: SESSION_COOKIE=...`. Send it back with `-H "Cookie: ..."` and every request lands on the same pod.
- **Custom objects example, GKE:**
  - Annotate the *Service* with `cloud.google.com/backend-config: '{"default": "kiada-backend-config"}'`.
  - Create a `BackendConfig` (`cloud.google.com/v1`) with `spec.sessionAffinity.affinityType: GENERATED_COOKIE`.
  - `kubectl explain backendconfig.spec` lists more options.

### 12.5 Using multiple ingress controllers
- **Why several:** different controllers offer different features, so each Ingress must say which controller should handle it.
  - The old `kubernetes.io/ingress.class` annotation is deprecated, though some controllers still read it.
  - Now it's done with **IngressClass** objects, usually created when a controller is installed. Several classes can point at the same controller with different parameters.
- `kubectl get ingressclasses` shows, for example, `nginx` with controller `k8s.io/ingress-nginx` and no parameters. The YAML is just `spec.controller`.
- **Choosing a class:** `spec.ingressClassName: nginx`. If none is set, the class annotated `ingressclass.kubernetes.io/is-default-class: "true"` is used.
- **Parameters:** IngressClass has no parameter fields of its own. Instead, `spec.parameters` references a controller-specific object.
  - **AWS example:** IngressClass `custom-ingress-class` uses controller `ingress.k8s.aws/alb` with `parameters: {apiGroup: elbv2.k8s.aws, kind: IngressClassParams, name: custom-ingress-params}`.
  - That object (`v1beta1`) sets `scheme: internal`, `ipAddressType: dualstack` and tags.
  - Kubernetes ignores the contents; only the controller reads them.

### 12.6 Using custom resources instead of services as backends
- Some controllers accept a **resource backend** instead of a service, usually to hold richer routing rules.
- **Citrix example:**
  ```yaml
  ingressClassName: citrix
  rules:
  - host: example.com
    http:
      paths:
      - pathType: ImplementationSpecific
        backend:
          resource: {apiGroup: citrix.com, kind: HTTPRoute, name: my-example-route}
  ```
- This is rare. By the end of the book you could write such a controller yourself.

### My notes and questions
- 
---

## 13. Routing traffic using the Gateway API

**Framing.** The **Gateway API** is the successor to Ingress. It's more expressive, handles more protocols (HTTP, TLS, TCP, UDP, gRPC), is portable by design, and splits ownership: admins run **Gateways** and developers attach **Routes**. The book uses **Istio** as the provider and also touches on the API's growing role in service meshes.

### Setup
- `kubectl create ns kiada`, then `kubectl config set-context --current --namespace kiada`, then `kubectl apply -f SETUP -R` from `Chapter13/`.

### 13.1 Introducing the Gateway API
- **Compared with Ingress:**
  - **GatewayClass** corresponds to IngressClass, and **Gateway** to Ingress.
  - **The difference:** an Ingress lists its services inline. A Gateway lists none; services are attached by separate **Route** objects: `HTTPRoute`, `TLSRoute`, `GRPCRoute`, `TCPRoute` and `UDPRoute`. Backends can stay ClusterIP.
- **Why separate routes are better:**
  - The Gateway stays small, and each route kind matches its protocol, where Ingress only does HTTP.
  - **Roles:** cluster admins own Gateways and developers own Routes, each with their own RBAC. Ingress can't split those responsibilities.
  - **Cross-namespace:** a route can reference a Gateway, and backends, in other namespaces. One gateway and one public IP can serve many namespaces.
- **Built for consistency** (SIG Network learned from Ingress's annotation chaos). Every feature has:
  - A **release channel**: **standard** (stable) or **experimental** (may change). You pick one when installing the CRDs. When the book was written, only HTTPRoute was standard among the routes.
  - A **support level**: **core** (every implementation must support it, so it's portable), **extended** (optional, but identical wherever it exists), or **implementation-specific** (not portable). In practice, people rarely switch providers.
- **Providers:** Contour, Cilium, GKE's own, Istio, Kong, the NGINX Kubernetes Gateway and others. Use your cloud's built-in one if it has one. Istio, best known as a service mesh, can serve just as a Gateway API provider.
  - **Service mesh:** an infrastructure layer that adds observability, traffic management and security between services without code changes (see *Istio in Action*).
- **Installing:**
  - Check with `kubectl get crd gateways.gateway.networking.k8s.io`.
  - Install the CRDs: `kubectl apply -k github.com/kubernetes-sigs/gateway-api/config/crd/experimental`. The experimental channel is needed for all the chapter's examples.
  - **Kustomize (`-k`):** built into kubectl. A `kustomization.yaml` lists manifests plus patches (JSON Patch or partial YAML), so one base manifest can carry small per-environment patches (dev, staging, prod) without duplication.
  - **CRDs alone do nothing**; you need a controller. `curl -sL https://istio.io/downloadIstioctl | sh -`, add `~/.istioctl/bin` to PATH, then `istioctl install -y --set profile=minimal`. An `istiod` pod appears in `istio-system`.
  - **Warning:** Istio also has its *own* `Gateway` kind (`networking.istio.io/v1`). Ignore it and use `gateway.networking.k8s.io/v1`.
  - **GKE:** no Istio needed; run `gcloud container clusters update <name> --gateway-api=standard --region=<r>`.

### 13.2 Deploying a Gateway
- **GatewayClass:** `kubectl get gatewayclasses` shows `istio` with controller `istio.io/gateway-controller`, ACCEPTED True. Its spec has `controllerName`, `description` and an optional parameters reference. Every Gateway must name its class.
- **Gateway** (`gtw.kiada.yaml`):
  ```yaml
  apiVersion: gateway.networking.k8s.io/v1
  kind: Gateway
  metadata: {name: kiada}
  spec:
    gatewayClassName: istio
    listeners:
    - {name: http, port: 80, protocol: HTTP, hostname: '*.example.com'}
  ```
  - A **listener** is a logical endpoint that accepts connections, and several can share a port. An optional `spec.addresses` requests specific addresses.
- `kubectl get gtw` shows CLASS, ADDRESS (172.18.255.200) and PROGRAMMED True. **Don't confuse `gtw` with `gw`**, which is Istio's own kind.
- **What Istio creates** (an implementation detail; other providers differ):
  - A LoadBalancer service `kiada-istio` with ports 15021 and 80, selecting `istio.io/gateway-name=kiada`.
  - A pod `kiada-istio-...` running **Envoy**.
  - Both live in the Gateway's namespace: **a dedicated proxy per Gateway**, not a cluster-wide one.
- **Reading status** (`kubectl get gtw kiada -o yaml`):
  - **`status.addresses`:** type `IPAddress`, `Hostname` or implementation-specific, plus a value. It may differ from spec.addresses.
  - **Conditions:** look at `type` first, then `status`. Only if False, read `reason` and `message`. `observedGeneration` must equal `metadata.generation`, or the status is stale.
    - Gateway condition types: `Accepted` and `Programmed`. `Ready` is reserved; `Scheduled` is deprecated.
  - **`status.listeners[]`:** `attachedRoutes`, `supportedKinds` (for example HTTPRoute) and conditions:
    - `Accepted` (False reasons: PortUnavailable, UnsupportedProtocol, UnsupportedAddress).
    - `Conflicted` (HostnameConflict, ProtocolConflict).
    - `Programmed` (Invalid, Pending).
    - `Ready`.
    - `ResolvedRefs` (InvalidCertificateRef, InvalidRouteKinds, RefNotPermitted).
  - **Tip:** when traffic doesn't flow, check the listener's status, not just the Gateway's. With `attachedRoutes: 0` you get a 404.

### 13.3 Exposing HTTP services using HTTPRoute
- **A minimal HTTPRoute** (`httproute.kiada.yaml`, stable v1):
  ```yaml
  kind: HTTPRoute
  metadata: {name: kiada}
  spec:
    parentRefs: [{name: kiada}]
    hostnames: [kiada.example.com]
    rules: [{backendRefs: [{name: kiada, port: 80}]}]
  ```
  - **parentRefs** point to gateways and **backendRefs** to services; both can be many.
  - Test with `curl --resolve kiada.example.com:80:<gw-ip> http://kiada.example.com`, or an `/etc/hosts` entry.
- **The defaults show the design** (`-o yaml`):
  - The parentRef gains `group: gateway.networking.k8s.io, kind: Gateway`.
  - The backendRef gains `group: "", kind: Service, weight: 1`; the empty string means the core group.
  - The rule gains `matches: [{path: {type: PathPrefix, value: /}}]`.
  - So references aren't tied to one kind; they just *default* to the most common one. That's what makes the API extensible.
- **Route status:** reported **per parent** (`status.parents[]` with `parentRef`, `controllerName` taken from the GatewayClass, and conditions).
  - `Accepted`; False reasons: NotAllowedByListeners, NoMatchingListenerHostname, NoMatchingParent, UnsupportedValue. Pending if not yet reconciled.
  - `ResolvedRefs`; False reasons: RefNotPermitted, InvalidKind, BackendNotFound.
  - **Debug the route status first, then the Gateway's.**
- **Weighted splitting** (`pod.kiada-new.yaml` adds a `kiada-new` pod and services `kiada-new` and `kiada-stable`):
  - `backendRefs: [{name: kiada-stable, port: 80, weight: 9}, {name: kiada-new, port: 80, weight: 1}]` sends 90/10. Without weights the split is even.
  - **The canary pattern:** send 1% to the new version so a bad release only affects 1%.
- **Content-based routing:** a rule matches if **any** entry in `matches` matches, and an entry matches only if **all** its conditions hold. A rule with no matches is the catch-all.
  - **Method:** `matches: [{method: POST}]` goes to kiada-new, everything else to kiada-stable.
  - **Headers:** `headers: [{type: Exact, name: Release, value: new}]`, or `type: RegularExpression` (syntax depends on the implementation).
  - **Path:** `Exact /quote` goes to quote, `PathPrefix /quiz` to quiz. Some implementations support `RegularExpression`, for example `.*\.(css|js|png|ico)`.
  - **Query parameters:** `queryParams: [{type: Exact, name: release, value: new}]`, or regex.
  - **Combined:** a path prefix plus a `Release: new` header plus a Cookie header matching `.*specialCookie.*`, with weighted backends on top if you like.
- **Filters** (`rules[].filters`):
  - **RequestHeaderModifier:** `add` (appends if the header exists), `set` (overwrites or creates), `remove` (by name).
  - **ResponseHeaderModifier:** the same three operations on the response.
  - **URLRewrite:**
    - `hostname` replaces the Host header.
    - `path: {type: ReplaceFullPath, replaceFullPath: /new/path}` turns anything under `/foo` into `/new/path`. `/foobar` doesn't match at all.
    - `ReplacePrefixMatch: /new/path` turns `/foo/bar` into `/new/path/bar`.
  - **RequestRedirect:** for example `{scheme: https, port: 443, statusCode: 301}` for HTTP-to-HTTPS. No backendRefs are needed. Omitted fields keep the request's values, and the default status is **302**. `path` works like URLRewrite.
  - **RequestMirror:** `{backendRef: {name: kiada-new, port: 80}}` sends a **copy** to kiada-new and throws its response away. The client only sees kiada-stable's answer, but kiada-new's logs show the same request. It's ideal for testing a new version against real traffic.
  - **ExtensionRef:** implementation-specific filters configured in a custom object (group, kind and name) in the route's namespace. Few exist yet; common ones may become standard.

### 13.4 Configuring a gateway for TLS
- **Two choices:** **terminate** at the gateway, which then understands HTTP, or **pass through**, where the gateway only sees the destination hostname via **SNI**. Before either is set up, HTTPS to the gateway fails with "No route to host".
- **Termination** (`gtw.kiada.tls-terminate.yaml`): add a listener
  ```yaml
  - name: https
    port: 443
    protocol: HTTPS
    tls: {mode: Terminate, certificateRefs: [{kind: Secret, name: kiada-tls}]}
  ```
  - `kind` defaults to Secret. `tls.options` takes implementation-specific keys, such as minimum TLS version or ciphers.
  - **The existing HTTPRoute now serves both HTTP and HTTPS**, because the gateway talks plain HTTP to the backend. The downside is that the hop from gateway to backend is unencrypted.
- **Pass-through, end to end** (`gtw.kiada.tls-passthrough.yaml`): a listener `{name: tls, port: 443, protocol: TLS, tls: {mode: Passthrough}}`.
  - The protocol is **TLS**, not HTTPS, because the gateway doesn't know what's inside. Until a route exists, connections are refused.
  - **TLSRoute** (v1alpha2, `tlsroute.kiada.yaml`): parentRefs `kiada`, hostnames `kiada.example.com`, backend `kiada-stable` on port 443.
  - **Only hostname routing (plus weights) is possible**, with no paths or headers, and an HTTPRoute can't be used here.
  - Traffic flows client to gateway to the pod's **Envoy sidecar**, which decrypts it and forwards plain HTTP only over the pod's loopback. That's safer.

### 13.5 Exposing other types of services
- **Test backend:** `podsvc.test.yaml` is a pod plus service running TCP, UDP and gRPC servers.
- **TCPRoute:** add a listener `{name: tcp200, port: 200, protocol: TCP}` to `test-gtw`, then a TCPRoute (v1alpha2) with parentRefs `test-gtw` and backend `test` on port 2000.
  - It links parents to backends with optional weights and **no content-aware routing**.
  - Test with `nc <gw-ip> 200`; the pod echoes "You said: ...".
- **UDPRoute:** listener `{name: udp300, port: 300, protocol: UDP}`, backend `test` on port 3000, tested with `nc --udp`.
  - **Istio didn't support it**: there's no reply, and the route has **no status at all**, which is the tell-tale sign that no controller handled it.
- **GRPCRoute** (not supported by Istio when written):
  - Listener `{name: grpc, port: 900, protocol: HTTP, hostname: test.example.com}`.
  - Rule `matches: [{method: {service: yages.Echo, method: Ping, type: Exact}}]` goes to `test` on port 9000. Test with `grpcurl -proto yages-schema.proto --plaintext test.example.com:900 yages.Echo.Ping`, which returns `{"text": "pong"}`.
  - Matching works on headers plus service and method (Exact everywhere, RegularExpression on some). Filters: Request/ResponseHeaderModifier, RequestMirror and ExtensionRef.

### 13.6 Using Gateway API resources across namespaces
- Cross-namespace references always need **explicit permission**, granted in different ways for gateways and backends.
- **Sharing a gateway:** each listener has `allowedRoutes.namespaces.from`: `Same` (default), `All`, or `Selector` with `matchLabels` or `matchExpressions`.
  - **Tip:** select namespaces by name with the `kubernetes.io/metadata.name` label (`In` for several).
  - **Example:** Gateway `shared` in `gateway-namespace` has an http listener open to All and a tcp listener limited to namespaces labelled `part-of: kiada`.
  - **The route side:** `parentRefs: [{name: shared, namespace: gateway-namespace}]`.
    - The HTTPRoute binds. The TCPRoute gets `Accepted: False`, reason **NotAllowedByListeners** ("namespace kiada is not allowed by the parent").
    - Fix: `kubectl label ns kiada part-of=kiada`.
- **Backends in other namespaces:**
  - `backendRefs: [{name: some-service, namespace: service-namespace, port: 80}]` first gets `ResolvedRefs: False`, **RefNotPermitted** ("missing a ReferenceGrant?").
  - **ReferenceGrant** (v1beta1) is created **in the referent's namespace**:
    ```yaml
    kind: ReferenceGrant
    metadata: {name: from-httproutes-in-kiada-to-some-service, namespace: service-namespace}
    spec:
      from: [{group: gateway.networking.k8s.io, kind: HTTPRoute, namespace: kiada}]
      to:   [{group: '', kind: Service, name: some-service}]
    ```
  - In `from` you give group, kind and namespace, but never a name. In `to`, the name is optional; leaving it out allows any object of that kind. After this, ResolvedRefs turns True.

### 13.7 From ingress gateways to service mesh
- **Directions:** external-to-cluster traffic is **north/south** (what the API was built for). Service-to-service traffic inside the cluster is **east/west**, which is the job of a **service mesh**: a dedicated layer for service-to-service communication, configured without touching the apps.
- **History:** each mesh had its own configuration, then the **SMI** spec tried to standardize it, and that effort moved into the Gateway API's **GAMMA** initiative.
- **How a mesh uses routes:** a route's parentRefs can point at a **Service** instead of a Gateway:
  ```yaml
  parentRefs: [{name: destination-service, kind: Service, group: core, port: 80}]
  ```
  The route's matches, filters and backends then apply to traffic sent to that service from inside the mesh, with no gateway hop.

### My notes and questions
- 
---

# Part 5: Managing applications at scale

## 14. Scaling and maintaining pods with ReplicaSets

**Framing.** In practice you don't create pods directly; you create higher-level objects whose controllers create and maintain pods for you. A **ReplicaSet** keeps a desired number of identical pods running from a template. You'll rarely use one directly, since Deployments (chapter 15) wrap them, but most of what a Deployment does is really done by its ReplicaSets. This chapter also introduces the **reconciliation loop**, **owner references** and **garbage collection**. (ReplicationController is the deprecated predecessor and behaves the same.)

### 14.1 Introducing ReplicaSets
- **What it is:** a pod template plus a desired replica count, and Kubernetes creates the pods. A ReplicaSet manages pods as a unit, but you still need a **Service** to expose them, so a typical app has both.
- **Membership is by label selector**, as with services. Pods that don't match are ignored.
- **Use one even for a single pod:** if a node dies while you're away, a bare pod stays gone; a ReplicaSet recreates it.
- **Where it falls short:** it can't roll out new versions, which is why Deployments exist.
- **Spec fields:** `replicas` (optional, default 1), `selector` (`matchLabels` or `matchExpressions`), and `template`.
  ```yaml
  apiVersion: apps/v1
  kind: ReplicaSet
  metadata: {name: kiada}
  spec:
    replicas: 5
    selector: {matchLabels: {app: kiada, rel: stable}}
    template:
      metadata: {labels: {app: kiada, rel: stable}}
      spec: {containers: [{name: kiada, image: luksa/kiada:0.5, ...}], volumes: [...]}
  ```
  - **The template's labels must match the selector**, otherwise the API rejects it: new pods wouldn't count, and the controller would create pods forever.
  - There's no pod name in the template; names come from the ReplicaSet's name.
- **Inspecting:**
  - `kubectl get rs` shows DESIRED, CURRENT and READY, from `status.replicas`, `fullyLabeledReplicas` and `readyReplicas`. `availableReplicas` isn't shown.
  - **`-o wide`** adds the containers, **images** and selector. **Tip:** this is the easiest way to see which images a workload runs.
  - `kubectl describe rs` shows the template, pod statuses and events.
- **Adoption:** with three existing kiada-00x pods matching the selector and 5 requested, the ReplicaSet **adopted** the three and created only two new ones.
- **Naming:** new pods get `generateName: kiada-`, and the API server appends five random characters (`kiada-86wzp`). Replicas are interchangeable and unordered, so sequential numbers would make no sense. StatefulSets (chapter 16) do number their pods.
- **Logs across replicas:**
  - `kubectl logs rs/kiada -c kiada` shows one pod.
  - `--all-pods` shows all of them, and `--all-containers` covers every container.
  - `kubectl logs rs/kiada --all-pods -c kiada -f` streams every request whichever pod handles it.
- **Ownership:**
  - `kubectl describe po kiada-001` shows `Controlled By: ReplicaSet/kiada`.
  - The YAML has `metadata.ownerReferences: [{apiVersion: apps/v1, kind: ReplicaSet, name: kiada, uid: ..., controller: true, blockOwnerDeletion: true}]`.
  - The pod is the **dependent**. The **garbage collector** deletes dependents when their owner goes; with several owners, only when all are gone.
  - `controller: true` marks the managing owner, so manage those pods through the ReplicaSet, not directly.

### 14.2 Updating a ReplicaSet
- **The selector is immutable.** The replica count and template can change.
- **Scaling:**
  - Use `kubectl scale rs kiada --replicas 6`, or edit the file and re-apply, or `kubectl edit rs kiada`.
  - The new pod is briefly not READY. Scaling to hundreds is equally quick, if the cluster has room.
- **Which pods go first when scaling down:**
  1. Unscheduled pods.
  2. Pods in phase Unknown.
  3. Not-ready pods.
  4. Lower **deletion cost**.
  5. Pods sharing a node with more of the set's replicas, to keep the spread even.
  6. Ready for less time.
  7. More container restarts.
  8. Created more recently.
  - So broken and unscheduled pods go first and healthy ones stay.
  - **Influence it** with the annotation `controller.kubernetes.io/pod-deletion-cost: "<int32>"`. Pods without it, or with lower values, are deleted first.
  - *Example:* going from 5 to 3 with three replicas on node C removes C's extras first.
- **Scale to zero:** all pods are deleted and the ReplicaSet stays, ready to scale back up. **Tip:** to pause a workload, scale to 0 rather than deleting it. Deployments leave old ReplicaSets at zero all the time.
- **Template changes don't touch existing pods.**
  - **Example:** add the label `ver: '0.5'` with `kubectl edit`.
    - `kubectl label` would label the ReplicaSet itself, not the template.
    - **Not in the selector**, because it's immutable and the update would be rejected.
    - **Quote it**, since label values must be strings.
    - The selector only needs to be a *subset* of the template's labels.
  - `kubectl get pods --show-labels` shows the old pods unchanged. Scale up by one and only the new pod has `ver=0.5`.
  - **The template is a cookie cutter**: changing it only affects pods cut afterwards.

### 14.3 Understanding the operation of the ReplicaSet controller
- **Controllers:** almost every object kind has a controller (Ingress, Endpoints, Namespace...). The **ReplicaSet controller** creates and deletes pods and records Events (`SuccessfulCreate`, `SuccessfulDelete`), visible in `kubectl describe rs` or `kubectl get events`.
- **The reconciliation loop:** **observe** the owner and its dependents, **compare** actual with desired, **update** to close the gap, and repeat forever.
  - For ReplicaSets: on any ReplicaSet or pod change, count the pods matching the selector. Too few means create from the template; too many means delete the excess; equal means do nothing.
- **Reactions:**
  - **Delete a pod** (`kubectl delete pod kiada-z9dp2`) and a replacement appears at once. Even `kubectl delete pod -l app=kiada` gets everything recreated.
  - **Create an extra matching pod** (`pod.one-kiada-too-many.yaml`) and it's **Terminating** within seconds. **Only labels count, not names.**
  - **Node failure:** the real reason to use ReplicaSets.
    - **Warning:** in a poorly configured cluster this experiment can break everything. On Kind: `docker exec kind-worker2 ip link set eth0 down`. On GKE: `gcloud compute ssh`, then `sudo ifconfig eth0 down`, and leave the hung SSH session with Enter, `~.`.
    - The node goes **NotReady** (the kubelet stopped reporting), and its pods still show Running at first, because it might be a short glitch.
    - After a few minutes the pods are marked for deletion and **replacements are created on healthy nodes**. The delay is set through taints and tolerations.
    - The old pods sit in **Terminating** until the node comes back. Their containers are actually still running, since the kubelet can't hear from the API server.
    - **Restore:** `ip link set eth0 up` plus `ip route add default via 172.18.0.1`; find the gateway with `docker network inspect kind -f '{{ (index .IPAM.Config 0).Gateway }}'`. On GKE, `gcloud compute instances reset`.
- **When pods are *not* replaced:**
  - Containers that keep crashing (liveness failures with exponential backoff) or keep failing readiness are assumed to recover eventually, so **they're never deleted and replaced**.
  - **Demo:** `kubectl exec rs/kiada -c kiada -- curl -X POST localhost:9901/healthcheck/fail` (this runs in *one* pod). That pod shows 1/2 and the ReplicaSet shows READY 2 of 3, but nothing is replaced.
  - **A ReplicaSet guarantees the number of pods, not their health.** If the rest can't carry the load, delete the bad pod yourself.
- **Take a broken pod out for debugging:**
  - `kubectl label po kiada-78j7m rel=debug --overwrite`. It no longer matches, so the controller creates a replacement immediately, and the debug pod's `ownerReferences` entry is removed.
  - Inspect it at leisure with `kubectl get pods -L app,rel`, then **delete it by hand**.
  - It's better than scaling up and down.

### 14.4 Deleting a ReplicaSet
- **`kubectl delete rs kiada`:** the garbage collector deletes all its pods too.
- **Keeping the pods:** `kubectl delete rs kiada --cascade=orphan`. The pods stay, with ownerReferences cleared.
  - **Use case:** the selector is immutable, so to change it you delete the ReplicaSet without disrupting service.
  - A new ReplicaSet with a matching selector adopts the orphans; try it by re-applying `rs.kiada.versionLabel.yaml`.

### My notes and questions
- 
---

## 15. Automating application updates with Deployments

**Framing.** A **Deployment** adds what ReplicaSets lack: **declarative updates**. Change the pod template and Kubernetes replaces the pods using a chosen strategy, keeping a revision history you can roll back through. This chapter covers creating and scaling Deployments (with a nasty `replicas` trap), the Recreate and RollingUpdate strategies, maxSurge and maxUnavailable, pausing, catching bad versions with readiness plus `minReadySeconds`, rollbacks, and building canary, A/B, blue/green and shadowing on top.

### 15.1 Introducing Deployments
- **The chain:** Deployment controls ReplicaSet, which controls pods.
  - You declare the desired state and Kubernetes carries out the steps.
  - Deployments are mainly for **stateless**, interchangeable pods. A single-instance stateful app can use one, but nothing stops someone from scaling it, so the app itself would have to enforce a single active instance. Replicated stateful apps should use StatefulSets.
- **Spec:** `replicas`, `selector` and `template`, as in a ReplicaSet, plus **`strategy`**.
- **Creating:**
  - Start from scratch with `kubectl create deployment my-app --image=my-image --dry-run=client -o yaml > deploy.yaml`.
  - Or, quicker, copy the ReplicaSet manifest and change `kind: Deployment`, here with 3 replicas. First `kubectl delete rs kiada --cascade=orphan`.
- **Inspecting:**
  - `kubectl get deploy` shows READY, UP-TO-DATE and AVAILABLE, from readyReplicas, replicas, updatedReplicas and availableReplicas. `-o wide` adds images and the selector.
  - `kubectl rollout status deployment kiada` follows progress. **In scripts**, use `kubectl wait --for condition=Available deployment/<name>`.
- **Surprise: the old orphaned pods aren't adopted.**
  - The generated ReplicaSet is `kiada-7bffb9bf96`, and its selector, template and pods all carry an extra **`pod-template-hash`** label.
  - That hash is **computed from the pod template**, so each template change produces a new ReplicaSet.
  - Clean up the orphans with `kubectl delete po -l 'app=kiada,rel=stable,!pod-template-hash'`.
- **No pods appearing?** (`deploy.where-are-the-pods.yaml`)
  - The Deployment's events are unhelpful. Its conditions show `ReplicaFailure True FailedCreate`, with the real message in the YAML condition or in **the ReplicaSet's events**, here "serviceaccount missing-service-account not found".
  - It's usually a permissions issue. **Always look at the underlying ReplicaSet.**
- **Scaling:** `kubectl scale deploy kiada --replicas 5`. The Deployment controller just scales the ReplicaSet (event `ScalingReplicaSet`), and the ReplicaSet controller creates the pods.
  - **Editing a ReplicaSet owned by a Deployment** (scaling it to 7 while watching `kubectl get rs -w`) gets reverted to 5. Even a deleted ReplicaSet is recreated. **Changes to owned objects get undone by their owner's controller.**
- **The accidental-scaling trap:**
  - Scale to 5 by hand, then re-apply the manifest just to add labels (`deploy.kiada.labelled.yaml`), and you're back to `replicas: 3`, so 2 pods are killed.
  - **Removing `replicas` from the file makes it worse**: the API defaults it to **1** (`deploy.kiada.noReplicas.yaml`), and setting null does the same.
  - **Fix:** leave out `replicas` when you *first* create the object. If it's already there, run `kubectl apply edit-last-applied deploy kiada` and delete it from the `kubectl.kubernetes.io/last-applied-configuration` annotation, which apply uses to work out its diff.
- **Deleting:** removes the ReplicaSets and pods.
  - `--cascade=orphan` keeps **both** the ReplicaSets and the pods, still linked to each other.
  - Recreate the Deployment with the same template and it adopts the existing ReplicaSet, because the names match through the hash.

### 15.2 Updating a Deployment
- **The real advantage:** a template change replaces pods right away. Kiada goes from 0.5 to 0.6, then 0.7, using `luksa/kiada:0.6` and so on.
- **Strategies:**
  - **Recreate:** delete all old pods, wait for them to finish, then start all the new ones. There's a short outage. Use it when versions can't run side by side.
  - **RollingUpdate:** the default. Pods are replaced gradually, waiting for each new one to be ready, so there's no downtime.
- **Recreate in practice** (`deploy.kiada.recreate.yaml`):
  - `spec.strategy.type: Recreate`. Changing the strategy, labels, annotations or replicas **doesn't trigger** a rollout; only template changes do.
  - **Changing the image:**
    - `kubectl set image deployment kiada kiada=luksa/kiada:0.6` works on any object with containers, but would leave the `ver` label stale.
    - **`kubectl patch deploy kiada --patch '<partial manifest>'`** changes the image and the label together. The patch can be written as multi-line YAML in quotes, or kept in a file with `--patch-file`.
  - **Watch** with `kubectl get po -l app=kiada -L ver`: all three pods go Terminating together, then three new ones are ContainerCreating at 0.6.
  - Clients see **503 Service Temporarily Unavailable** from the Ingress, or refused connections on the cluster IP, during the gap.
  - **The mechanics:**
    - The new pods' names show a new ReplicaSet (`kiada-5d5c5f9d76`); the old one sits at 0 replicas. Labels on the template are copied to the ReplicaSet, so `kubectl get rs -L ver` shows versions.
    - **Steps:** the old ReplicaSet is scaled to 0, the controller deletes its pods, a new ReplicaSet is created with 3, and its pods start.
    - Kiada 0.6's page shows four boxes giving the version that served the HTML, CSS, JS and image.
- **RollingUpdate in practice** (`deploy.kiada.0.7.rollingUpdate.yaml`):
  ```yaml
  strategy:
    type: RollingUpdate
    rollingUpdate: {maxSurge: 0, maxUnavailable: 1}
  minReadySeconds: 10
  ```
  The image `0.7` and label `ver` change in the same apply, so the new strategy and the update can go in one step.
  - **ReplicaSet progression:** 0.6 runs 3, then 0.7 has 1 (not ready) while 0.6 has 2 (one terminating). Once the new pod is ready, wait 10 s, then 2 and 1, then 3 and 0. There are always at least 2 serving pods.
  - **Client view:** `kubectl run -it --rm --restart=Never kiada-client --image curlimages/curl -- sh -c 'while true; do curl -s http://kiada | grep "Request processed by"; done'` shows the responses shifting from 0.6 to a mix to 0.7.
- **maxSurge and maxUnavailable** are counts or percentages **of the desired replicas**, not the current pods. With 3 desired, maxUnavailable 1 and 5 current pods, only 2 need to be available.
  - **Surge 0, unavailable 1:** never more than 3 pods. Delete one old pod, then wait for its replacement to be available.
  - **Surge 1, unavailable 0:** always 3 available and at most 4. Add a new pod first, then remove an old one.
  - **Both 0** is invalid, since nothing could ever happen.
  - **Both 1:** at most 4 and at least 2. Faster: one old pod is deleted and one new pod created at once, then another new one.
    - The controller counts pods through ReplicaSet status, which excludes terminating pods, so the real total can briefly go higher.
  - **Percentages:** surge rounds **up**, unavailable rounds **down**. With 10 replicas at 25%/25%, that's at most 13 and at least 8. **The default is 25% each.**
- **Pausing:**
  - `kubectl rollout pause deployment kiada` sets `spec.paused: true`; the controller checks it before touching ReplicaSets. `kubectl rollout resume` continues.
  - **Uses:** inspect the first new pod, or batch several edits into one rollout.
  - **Web app caveat:** while paused with a mix, the browser loads some assets from 0.6 and some from 0.7, and could render wrongly if they're incompatible.
    - **Fixes:** session affinity; a two-step release (ship backward-compatible CSS and JS first, then the HTML); or blue/green.
- **Catching faulty versions:**
  - **Ready vs available:** a pod is **available** once it has been ready for **`minReadySeconds`**. If it crashes or fails readiness in that window, the timer resets. A ready-but-not-yet-available pod still receives traffic. `kubectl get deploy` can show READY 3/3 with AVAILABLE 2.
  - The rollout only moves on once new pods are *available*. A large value (say 3600) works as an "airbag": each new pod must survive an hour. The downside is that every step slows down, not just the first.
  - **Demo** (`deploy.kiada.0.8.minReadySeconds60.yaml`): Kiada 0.8 starts returning 500s after `FAIL_AFTER_SECONDS: "30"`. Readiness checks `/healthz/ready` every 10 s with failureThreshold 1, and `minReadySeconds: 60`.
    - The first new pod serves for 30 s, then fails readiness and never becomes available, so **the rollout stalls**. Clients briefly see some 0.8 responses and a few errors, then only 0.6 again.
    - **Without minReadySeconds** (`...minReadySeconds0.yaml`), all pods would be replaced and then all fail: a full outage.
  - **The Progressing condition:** after 10 minutes without progress it becomes `False, ProgressDeadlineExceeded`, and `kubectl rollout status` exits with "exceeded its progress deadline".
    - Change the deadline with `spec.progressDeadlineSeconds`; it must exceed minReadySeconds if that's over 600.
    - Kubernetes **takes no further action**: no automatic rollback. The rollout continues if the pod recovers.
- **Rolling back:**
  - `kubectl rollout undo deployment kiada` follows the configured strategy, so it's gradual for RollingUpdate. It works mid-rollout to cancel, or afterwards to revert. It does nothing while paused.
  - **History:** `kubectl rollout history deploy kiada` is almost useless, because CHANGE-CAUSE is empty unless you used the deprecated `--record`.
    - `--revision 2` shows that revision's template.
    - **Each old ReplicaSet is one revision**, which is why they're kept. **`revisionHistoryLimit`** defaults to 10.
    - **Tip:** `kubectl get rs -o wide` (images) plus the ReplicaSet annotation `deployment.kubernetes.io/revision` gives a better picture.
  - `kubectl rollout undo deployment kiada --to-revision=1` goes back to a specific revision; the book uses it to return to 0.6's nicer white UI.
  - **undo vs re-applying an old manifest:** undo reverts **only the pod template** and keeps later changes to strategy and replicas. apply overwrites everything.
- **`kubectl rollout restart`** recreates all pods using the Deployment's strategy, so it's gradual with RollingUpdate.

### 15.3 Implementing other deployment strategies
- Only Recreate and RollingUpdate are built in. Tools like **Flagger** and **Argo Rollouts** automate the others, or you can wire them up by hand.
- **Canary:** a few new pods get a little traffic, then the rest are replaced.
  - **Partly built in:** a high minReadySeconds (but it slows every step), or `rollout pause` right after the first pod, then resume.
  - **Two Deployments:** `kiada-stable` (`rel: stable`, 3 pods) plus `kiada-canary` (`rel: canary`, 1 pod), with the service selecting only `app: kiada`. That sends about a quarter of the traffic to the canary. Then roll the stable Deployment and delete the canary.
- **A/B:** two Deployments and two Services, with an **Ingress routing by condition** (cookie, header, location, language, user agent). It isn't native; some Ingress or Gateway implementations support it. Each user consistently gets one version, which is useful for measuring effectiveness.
- **Blue/Green:** a `kiada-blue` and a `kiada-green` Deployment (`col: blue/green`). The service selector points at one colour, and you **flip the selector** once green is ready, then delete blue. It's fully doable with built-in objects.
- **Shadowing / dark launch:** a `kiada-dark` Deployment whose labels don't match the main service, plus its own service. The proxy **mirrors** each request and discards the dark response. It isn't native to Deployments; some Ingresses, and the Gateway API's RequestMirror, support it.

### My notes and questions
- 
---

## 16. Handling stateful applications with StatefulSets

**Framing.** Stateful workloads need a **stable identity**, meaning a fixed name, a DNS address and *their own* volume, that survives rescheduling, and they often need careful ordering. A **StatefulSet** provides this through ordinal pod names, per-pod PVCs from a template, and a governing **headless Service**. This chapter turns the Quiz service into a 3-member MongoDB replica set, explores node failure, scaling, PVC retention, pod management policies and update strategies (including partitions), and ends with **operators** for full automation.

### Setup
- `kubectl apply -n kiada -f SETUP -R` from `Chapter16/`. Kiada and Quote now run as Deployments with 3 replicas; Quiz has just 1.

### 16.1 Introducing StatefulSets
- **Why stateful is hard:** state has to survive restarts and moves, and you can't just add or remove replicas.
  - **Option 1, shared storage:** needs RWX, which most cloud block storage lacks (RWO and ROX only).
    - **Demo:** `kubectl scale deploy quiz --replicas 3` leaves the new pods in CrashLoopBackOff or Error. On GKE the RWO volume can't attach to other nodes. On Kind, Mongo fails with `DBPathInUse: Unable to lock the lock file /data/db/mongod.lock`. All the pods share one PVC.
  - **Option 2, a volume per replica:** a **MongoDB replica set** (Mongo's own term, unrelated to the ReplicaSet object) needs, for each member:
    - its own PV;
    - its own stable address;
    - the *same* address and PV again when it's replaced.
    - Doing that by hand means a Deployment, Service and PVC per replica plus a shared service, and scaling would mean creating more of each set. It's daunting. Delete the old `deploy/quiz` and `pvc/quiz-data`.
- **Pets vs. cattle:**
  - Servers used to be **pets**: named, individually cared for, irreplaceable. **Cattle** are interchangeable units.
  - Deployment pods are cattle. Stateful replicas are pets, but software can give a replacement *the same name and state*, and that's what a StatefulSet does. It was originally called **PetSet**.
- **How it differs from a Deployment:**
  - Alongside the pod template it has **`volumeClaimTemplates`**, so each new replica gets its own PVC(s).
  - Pods get **ordinal names** (quiz-0, quiz-1...), and a replacement keeps the same name and PVCs.
  - By default pods are created **one at a time**, each waiting for the previous one to be ready.
  - Scaling down deletes pods but keeps (or deletes, by policy) their PVCs.
- **The governing headless Service** (`svc.quiz-pods.yaml`):
  ```yaml
  metadata: {name: quiz-pods}
  spec:
    clusterIP: None
    publishNotReadyAddresses: true
    selector: {app: quiz}
    ports: [{name: mongodb, port: 27017}]
  ```
  - When paired with a StatefulSet, **each pod gets its own DNS A record**, `quiz-0.quiz-pods.kiada.svc.cluster.local`, and the bare service name resolves to all pod IPs.
  - `publishNotReadyAddresses` creates the records immediately, ready or not. It's a separate service from the existing `quiz` service, for reasons explained below.
- **The StatefulSet** (`sts.quiz.yaml`):
  ```yaml
  apiVersion: apps/v1
  kind: StatefulSet
  metadata: {name: quiz}
  spec:
    serviceName: quiz-pods
    podManagementPolicy: Parallel
    replicas: 3
    selector: {matchLabels: {app: quiz}}
    template:
      metadata: {labels: {app: quiz, ver: "0.1"}}
      spec:
        volumes: [{name: db-data, persistentVolumeClaim: {claimName: db-data}}]
        containers:
        - name: quiz-api ...
        - name: mongo
          image: mongo:5
          command: [mongod, --bind_ip, 0.0.0.0, --replSet, quiz]
          volumeMounts: [{name: db-data, mountPath: /data/db}]
    volumeClaimTemplates:
    - metadata: {name: db-data, labels: {app: quiz}}
      spec: {resources: {requests: {storage: 1Gi}}, accessModes: [ReadWriteOnce]}
  ```
  - `serviceName` names the governing service. `Parallel` creates all pods at once; the default is one at a time.
  - **The PVC template must have a name**, matching the volume's `claimName`.
- **Inspecting:**
  - `kubectl rollout status sts quiz` hangs on "Waiting for 3 pods to be ready". `kubectl get sts` shows READY 0/3, and the pods `quiz-0`, `quiz-1` and `quiz-2` each show 1/2. **Ordinals start at 0**, changeable with `spec.ordinals.start`.
  - **Cause:** quiz-api's readiness probe (`/healthz/ready`) pings Mongo, which says "RSGhost" because the replica set hasn't been initiated.
  - **Fix:**
    ```
    kubectl exec -it quiz-0 -c mongo -- mongosh --quiet --eval 'rs.initiate({_id: "quiz", members: [
      {_id: 0, host: "quiz-0.quiz-pods.kiada.svc.cluster.local:27017"}, ...]})'
    ```
    (or `initiate-mongo-replicaset.sh`). A "Host not found" error means the headless service is missing. Success prints `{ ok: 1 }`, the pods become ready, and rollout status reports "partitioned roll out complete".
  - **`kubectl describe sts`:** like a Deployment, plus the **volume claim templates** and events such as `create Claim db-data-quiz-0 Pod quiz-0 in StatefulSet quiz success`.
  - **Pod YAML:**
    - Extra labels: `controller-revision-hash` (the counterpart of pod-template-hash) and `statefulset.kubernetes.io/pod-name`, which lets you build a Service for a single pod.
    - The owner is the **StatefulSet directly**; there's no ReplicaSet in between.
    - The volume's `claimName` is rewritten to **`db-data-quiz-0`**, that is `<template name>-<pod name>`.
  - `kubectl get pvc -l app=quiz` shows `db-data-quiz-0/1/2`, each Bound to its own dynamic PV.
- **Peer discovery via DNS** (staying Kubernetes-agnostic rather than calling the API):
  - Per-pod A records allow a connection string `mongodb://quiz-0.quiz-pods...:27017,quiz-1...,quiz-2...`, but it has to grow with every replica.
  - **SRV records:** naming the port `mongodb` produces `_mongodb._tcp.quiz-pods.kiada.svc.cluster.local`, so the client string is simply **`mongodb+srv://quiz-pods.kiada.svc.cluster.local`** whatever the replica count.
- **Importing data:**
  - An init container would now import once per replica, which is wrong.
  - Instead use the pod `quiz-data-importer` (`restartPolicy: OnFailure`) running `mongoimport mongodb+srv://quiz-pods.kiada.svc.cluster.local/kiada?tls=false --collection questions --file /questions.json --drop`, with the file from the `quiz-questions` ConfigMap mounted through subPath.
  - Its status goes to **Completed** and the data replicates to the secondaries.
  - Check stored answers with `kubectl exec quiz-0 -c mongo -- mongosh kiada --quiet --eval 'db.responses.find()'`, assuming quiz-0 is primary; check with `rs.hello().primary`.

### 16.2 Understanding StatefulSet behavior
- **Replacing a missing pod:** `kubectl delete po quiz-1` brings back **quiz-1** with the same PVC. Its IP may change, but DNS follows.
  - The replacement can land on any node if the volume is network-attached, but must use the same node if it's local.
- **Node failures and at-most-one semantics:**
  - Two pods can't share a name in a namespace, so a StatefulSet guarantees **at most one** instance per identity.
  - A ReplicaSet happily runs a replacement while the old pod may still be alive on an unreachable node. A StatefulSet **won't**.
  - **Demo:** take kind-worker2's network down (as in chapter 14). The node goes NotReady and after a few minutes quiz-1 shows **Terminating** with the event `NodeNotReady`. Its containers are probably still running, since only connectivity, or perhaps the kubelet, failed.
  - **The controller doesn't recreate it**, because that could mean two quiz-1s.
  - **Manual intervention:** once you've *confirmed* the node is really dead, run `kubectl delete pod quiz-1 --force --grace-period 0`. It warns that the resource may keep running. A plain delete does nothing, because the pod is already marked and waiting for a kubelet that will never answer.
  - **After the force delete:**
    - **Local PV (Kind):** the new pod stays **Pending** with `FailedScheduling ... 1 node had volume node affinity conflict` (plus taint messages for the control-plane and unreachable nodes).
    - **Network PV (GKE):** it's scheduled elsewhere but stuck in ContainerCreating with `FailedAttachVolume Multi-Attach error ... exclusively attached to one node`.
    - **If the app can rebuild its data from peers:** `kubectl delete pvc/db-data-quiz-1 pod/quiz-1`. Both are recreated, the PVC only together with its pod, and Mongo re-replicates into the empty volume.
    - **Or fix the node:** GKE restarts it automatically after a few minutes; on Kind, bring the link up and re-add the default route. The deletion then completes and the pod returns to the same node because its volume is local.
- **Scaling:**
  - **Down:** `kubectl scale sts quiz --replicas 1` deletes the **highest ordinals first**, quiz-2 then quiz-1, so ordinals always run from 0 to replicas-1. **PVCs are kept** by default, since deleting them could lose data.
    - **Side effect:** a single Mongo member has no **quorum**, so quiz-api's readiness fails and `quiz` has **no endpoints**, while `quiz-pods` still lists quiz-0 because of publishNotReadyAddresses. Reconfiguring the replica set is outside the book's scope.
  - **Up:** the recreated pods **reattach their old PVCs** by ordinal, and quorum returns. Scaling to 5 creates quiz-3 and quiz-4 with new PVCs, but they stay 1/2 because they aren't members of Mongo's replica set. **Managing stateful apps is more than managing the StatefulSet**, which is where operators come in.
  - **Why two services:** clients should only reach *ready* pods (regular `quiz`), while Mongo peers need *all* pods (headless `quiz-pods` with publishNotReady). Having both is common.
- **PVC retention policy** (`sts.quiz.pvcRetentionPolicy.yaml`):
  ```yaml
  persistentVolumeClaimRetentionPolicy: {whenScaled: Delete, whenDeleted: Retain}
  ```
  - Each can be `Retain` (default) or `Delete`.
  - Scaling to 3 removes quiz-3 and quiz-4 *and* their PVCs. `kubectl delete sts quiz` keeps all three PVCs.
  - `--cascade=orphan` keeps the pods and PVCs whatever the policy says.
  - **Caution:** whenScaled Delete plus a scale to 0 *before* deleting the set loses the data anyway.
  - **Tip:** only use Delete if the data lives elsewhere or doesn't matter. For extra safety, set the StorageClass `reclaimPolicy: Retain`.
- **podManagementPolicy:**
  - **OrderedReady** (the default, for backward compatibility): create in ascending order, each waiting until the previous is ready (plus `minReadySeconds`, which StatefulSets also apply to scaling). Scale down in reverse order, waiting for each to finish terminating.
  - **Parallel:** create and delete everything at once.
  - The field is **immutable**: delete with `--cascade=orphan` and recreate to change it.
  - **Drawbacks of OrderedReady** (`sts.quiz.orderedReady.yaml` with minReadySeconds 10):
    - `kubectl get pods --watch` (the same watch mechanism controllers use) shows **only quiz-0**. Its readiness needs quorum, which needs quiz-1, which waits for quiz-0 to be ready: **deadlock**.
    - **Fix:** probe `/` instead of `/healthz/ready` (`...readinessProbe.yaml`). **But updating the template doesn't replace the stuck pod**: with OrderedReady the controller waits for readiness first. **Delete quiz-0 by hand**, then watch quiz-0, then quiz-1 (about 10 s after quiz-0 is ready), then quiz-2 come up one by one.
    - **Scale-down** happens one at a time too (minReadySeconds isn't used).
    - **Blocked scale-down:** in `sts.demo-ordered.yaml`, `rm /tmp/ready` makes demo-ordered-0 not ready, and then scaling to 2 **silently does nothing**, with no event or status. `touch /tmp/ready` lets it proceed. Compare with `sts.demo-parallel.yaml`.
    - **Deleting the StatefulSet ignores the ordering.** For an orderly shutdown, scale to 0, wait, then delete.

### 16.3 Updating a StatefulSet
- **`updateStrategy` types:**
  - **RollingUpdate** (default): one pod at a time, **highest ordinal first**, each waiting for readiness.
  - **OnDelete:** the controller only replaces pods you delete, in any order at any pace. That's unlike Deployment's Recreate.
- **RollingUpdate:** there's no maxSurge or maxUnavailable, always one at a time. `minReadySeconds` applies.
  - **Update to quiz-api 0.2** (`sts.quiz.0.2.yaml`): `kubectl rollout status sts quiz` reports "partitioned roll out". `kubectl get pods -L controller-revision-hash,ver` shows quiz-2 on 0.2 first, then quiz-1, then quiz-0. The service stays up.
  - **Not-ready pods** hold the rollout back, before it starts or mid-way. A bad version stalls after the first pod.
  - **History:** `kubectl rollout history sts quiz`. It's stored in **ControllerRevision** objects (`kubectl get controllerrevisions`), immutable snapshots also used by DaemonSets.
  - `kubectl rollout undo sts quiz` (`--to-revision`) rolls back using the same strategy.
- **Partitions** stand in for pause, which isn't supported for StatefulSets ("pausing is not supported"). `rollingUpdate.partition: N` means only ordinals **≥ N** are updated.
  - **Stage an update:** set partition ≥ replicas, here 3 (`sts.quiz.0.2.partition.yaml`). The template changes but nothing rolls out, so you can batch edits.
  - **Canary:** `kubectl patch sts quiz -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":2}}}}'` updates only quiz-2.
    - The status shows `currentReplicas 2`, `currentRevision`, `updateRevision` and `updatedReplicas 1`.
    - Deleted pods come back from the template matching their side of the partition.
  - **Finish:** set partition 0, and quiz-1 then quiz-0 update. Repeat with intermediate values for phased rollouts. Partition is RollingUpdate's only parameter.
- **OnDelete** (`sts.quiz.0.2.onDelete.yaml`): applying it does nothing. Delete **quiz-0** first if you like, and it comes back at 0.2 while the others stay on 0.1.
  - **Rollbacks are semi-manual too.**
  - **Readiness is your responsibility**: the controller replaces whatever you delete.

### 16.4 Managing stateful applications with Kubernetes Operators
- **The gap:** StatefulSets don't reconfigure Mongo's replica set when scaling, and node failures need humans. An **operator** is an **application-specific controller**, usually written by the app's vendor and installed separately. It adds **custom object types**; you create one and the operator creates the StatefulSets, Services and Secrets and does the app-level work.
- **The MongoDB Community Operator, as it was at the time of writing:**
  - `git clone https://github.com/mongodb/mongodb-kubernetes-operator.git` (only the manifests matter).
  - **CRD:** `kubectl apply -f config/crd/bases/mongodbcommunity.mongodb.com_mongodbcommunity.yaml` adds the kind **MongoDBCommunity**, an awkward name; the Enterprise version calls it `MongoDB`.
  - **RBAC:** `kubectl apply -k config/rbac/ -n mongodb` creates ServiceAccounts, Roles and RoleBindings.
  - **The operator itself:** `kubectl create -f config/manager/manager.yaml -n mongodb`, a Deployment running `mongodb-kubernetes-operator-...`.
  - **A database:** edit `config/samples/mongodb.com_v1_mongodbcommunity_cr.yaml` to set a password, then apply it:
    ```yaml
    apiVersion: mongodbcommunity.mongodb.com/v1
    kind: MongoDBCommunity
    metadata: {name: example-mongodb}
    spec:
      members: 3
      type: ReplicaSet
      version: "4.2.6"
      security: {authentication: {modes: ["SCRAM"]}}
      users: [{name: my-user, db: admin, passwordSecretRef: {name: my-user-password}, roles: [...]}]
      additionalMongodConfig: {...}
    ```
    `kubectl explain` works on well-made CRDs.
  - `kubectl get mongodbcommunity` shows PHASE Running.
    - The operator's own reconcile loop creates a StatefulSet, 2 Services and Secrets, all **owned by** the custom object, so direct edits get reverted.
    - The pods `example-mongodb-0/1/2` come with the **replica set already initiated**.
  - **Manage through the custom object:** change `members` and it scales the StatefulSet *and* reconfigures Mongo. `kubectl scale` didn't work on it at the time.
  - **Clean up:** `kubectl delete mongodbcommunity example-mongodb`; the garbage collector removes everything it owned.

### My notes and questions
- 
---

## 17. Deploying per-node workloads with DaemonSets

**Framing.** Some workloads must run **exactly once on every node** (or on a chosen subset): log shippers, monitoring agents, network plugins, storage drivers, kube-proxy. A **DaemonSet** handles this. It has no replica count, and the node count decides how many pods run. The chapter covers creating and updating DaemonSets, restricting them with node selectors, the extra node access these agents usually need (privileges, host paths, host network, priority), and three ways for client pods to reach the agent *on their own node*.

### 17.1 Introducing DaemonSets
#### 17.1.1 Basics
- One daemon pod per node and **no `replicas` field**. When a node joins, a pod is added there; when a node leaves, its pod goes with it.
- The DaemonSet controller's reconcile loop watches DaemonSets, pods *and nodes*. It creates missing pods and removes surplus ones.
- Typical users: log collectors, node monitors, the CNI plugin (e.g. kindnet), storage daemons, kube-proxy.

#### 17.1.2 Deploying pods with a DaemonSet
- `ds.demo.yaml` runs a busybox container doing `sleep infinity`, with `selector.matchLabels: {app: demo}` and a matching template label. The manifest looks like a Deployment without `replicas`.
- **The selector is immutable.** To change it, delete with `--cascade=orphan` and recreate.
- `kubectl get ds` (or `-o wide`) shows DESIRED / CURRENT / READY / UP-TO-DATE / AVAILABLE / NODE SELECTOR. `kubectl describe ds` adds a Node-Selector line and events.
- Status fields count **nodes, not replicas**: `currentNumberScheduled`, `desiredNumberScheduled`, `numberAvailable`, `numberMisscheduled`, `numberReady`, `updatedNumberScheduled`.
- **Only 2 pods on a 3-node Kind cluster:** the control-plane node carries a NoSchedule taint. System DaemonSets (`kube-proxy`, `kindnet`) get onto it with a catch-all toleration, `tolerations: [{operator: Exists}]` (taints are covered in depth in book 2).
- **Inside a daemon pod:**
  - Labels `controller-revision-hash` (which template revision it was made from) and `pod-template-generation` (obsolete).
  - It is owned **directly** by the DaemonSet, with no ReplicaSet in between.
  - Each pod gets a node affinity rule, `matchFields: metadata.name In [<node>]`, so the **regular scheduler** places it on its node. Older versions set `nodeName` directly and bypassed the scheduler.

#### 17.1.3 Deploying to a subset of nodes with a node selector
- Add `nodeSelector` to the pod template, e.g. `ds.demo.nodeSelector.yaml` with `gpu: cuda`.
  - DESIRED drops to 0 until you `kubectl label node kind-worker2 gpu=cuda`, and then a pod appears there. `kubectl label node kind-worker2 gpu-` removes the label and the pod is deleted.
- Built-in node labels worth selecting on: `kubernetes.io/arch`, `kubernetes.io/os`, `kubernetes.io/hostname`.
  - You *could* run separate amd64 and arm DaemonSets with different images, but a **multi-arch image** in one DaemonSet is simpler.
- The node selector is **mutable**. Removing a field cleanly needs a JSON patch:
  ```
  kubectl patch ds demo --type='json' \
    -p='[{"op":"remove","path":"/spec/template/spec/nodeSelector"}]'
  ```

#### 17.1.4 Updating a DaemonSet
- `updateStrategy.type`: **RollingUpdate** (default) or **OnDelete**. `minReadySeconds` also applies.
- **RollingUpdate** (`ds.demo.v2.rollingUpdate.yaml`): `minReadySeconds: 30`, `rollingUpdate: {maxSurge: 0, maxUnavailable: 1}`. These are the DaemonSet defaults and differ from Deployments (25%/25%).
  - `maxSurge: 0` means the old pod on a node is stopped *before* the new one starts. That matters because two agents on the same node may clash, for example over a host port.
  - `maxUnavailable: 1` means **one node at a time**. The controller moves to the next node only after the new pod is ready and available, so a bad version breaks only one node.
  - Faster: raise `maxUnavailable`. **Recreate-like behaviour:** `maxSurge: 0` with `maxUnavailable: 10000`, a number larger than the node count, so all nodes update at once.
  - **Caveat:** if an existing daemon pod's readiness probe fails, the controller replaces it *immediately* with the new template and ignores maxSurge and maxUnavailable. Manually deleted pods are also replaced at once with the new version.
- **OnDelete** (`ds.demo.v3.onDelete.yaml`, with template label `ver: v3`) has no parameters:
  - After apply, `kubectl get ds` shows UP-TO-DATE 0, and the pods are still v2 (`kubectl get pods -l app=demo -L ver`).
  - `kubectl delete po <pod> --wait=false` returns right away; listing pods shows the old one Terminating, then a v3 replacement. UP-TO-DATE becomes 1. Delete the rest at your own pace.
- **Why OnDelete for critical daemons:** a readiness probe only checks the daemon itself, not whether *other* pods on the node still work. An automated rollout could cascade a node-breaking change across the whole cluster. With OnDelete you check each node before moving on.

#### 17.1.5 Deleting the DaemonSet
- `kubectl delete ds demo` deletes all its pods too.

### 17.2 Special features in pods running node agents and daemons
- Agents usually need to break out of the isolation of their Linux namespaces. kube-proxy and kindnet in `kube-system` are the reference examples.

#### 17.2.1 Giving containers access to the OS kernel
- **Privileged:** `securityContext: {privileged: true}` gives full kernel access and skips permission checks. kube-proxy uses it to change the node's packet-filtering rules (iptables/nftables), which is how Services work.
- **Capabilities (preferred):** grant only the syscall groups needed. kindnet uses:
  ```yaml
  securityContext:
    privileged: false
    capabilities:
      add: [NET_RAW, NET_ADMIN]
  ```
  - `NET_RAW` allows special socket types and binding to any address. `NET_ADMIN` allows interface, firewall and routing-table changes. See `man capabilities`.

#### 17.2.2 Accessing the node's filesystem
- Use `hostPath` volumes (see chapter 8). kube-proxy mounts:
  - `/run/xtables.lock` (`type: FileOrCreate`), the lock shared by iptables and nftables tools;
  - `/lib/modules`, the node's kernel modules.
- Another use case: an agent that installs packages on every node.

#### 17.2.3 Using the node's network and other namespaces
- `hostNetwork: true` in the pod spec means the pod uses the node's network devices, stack and ports, and has **no IP of its own**. `kubectl -n kube-system get po -o wide` shows kube-proxy pod IPs equal to node IPs.
- It is useful when the process must be reachable on a port at the node's IP. The alternative is `hostPort` (17.3.1).
- Other namespaces stay isolated. To share them, add `hostIPC: true` and `hostPID: true` so the pod can see and talk to node processes.

#### 17.2.4 Marking daemon pods as critical
- By default daemon pods are no more important than any other pod. Express importance with a **PriorityClass**:
  - `kubectl get priorityclasses` lists the two built-ins: `system-cluster-critical` (2000000000; must run somewhere in the cluster, can move to another node) and `system-node-critical` (2000001000; must stay on its node).
  - A higher value means higher priority. The class's **preemption policy** decides whether lower-priority pods are evicted to make room on a full node.
- Set `spec.priorityClassName`. kube-proxy uses `system-node-critical`, since a node without it can't use Services. Do the same for your own node-critical agents.

### 17.3 Communicating with the local daemon pod
- **Problem:** a normal Service sends a client to a *random* agent, possibly on another node. Clients should talk to the agent on **their own node**.
- **Demo:** a Go node agent (`luksa/node-agent:0.1`, source in `Chapter17/node-agent-0.1/`) serves uptime, load average and thread counts over HTTP. **Kiada 0.9** reads its URL from `NODE_AGENT_URL` and shows a "Node info" line.

#### 17.3.1 Binding directly to a host port
- `ds.node-agent.hostPort.yaml`: the agent listens on `:80` in the container, and the port entry adds `hostPort`:
  ```yaml
  ports:
  - name: http
    containerPort: 80
    hostPort: 11559   # node port 11559 -> container port 80, this node only
  ```
- Unlike a NodePort Service, traffic to node:11559 goes **only to the local pod**. If no agent runs on that node, the connection fails.
- **Test:** `kubectl get node kind-worker -o wide` for the IP, then `curl 172.18.0.2:11559`. If a firewall is in the way, SSH to the node and `curl localhost:11559`.
- **Point Kiada at it** with the Downward API (`deploy.kiada.0.9.hostPort.yaml`):
  ```yaml
  env:
  - name: NODE_IP
    valueFrom: {fieldRef: {fieldPath: status.hostIP}}
  - name: NODE_AGENT_URL
    value: http://$(NODE_IP):11559
  ```
  - `curl http://kiada.example.com` shows the "Request processed... on node X" line and the "Node info: X ..." line always naming the **same node**.

#### 17.3.2 Using the node's network stack
- `ds.node-agent.hostNetwork.yaml`: `hostNetwork: true`, the agent started with `--listen-address :11559`, `containerPort: 11559` (no hostPort needed, since the ports are the same), and a readiness probe on 11559.
- Clients see no difference. The agent now binds directly to the node's port instead of having traffic forwarded to it. Kiada keeps working unchanged.

#### 17.3.3 Using a local Service
- **Drawbacks of the first two:** clients must look up the node IP, and the agent is exposed outside the cluster.
- **Better:** a Service with `internalTrafficPolicy: Local` (see chapter 11). It behaves like one Service per node, each backed only by that node's pods.
  - Redeploy the agent as a plain pod on port 80 (`ds.node-agent.yaml`), then `svc.node-agent.yaml`:
    ```yaml
    kind: Service
    metadata: {name: node-agent}
    spec:
      internalTrafficPolicy: Local
      selector: {app: node-agent}
      ports: [{name: http, port: 80}]
    ```
  - Kiada (`deploy.kiada.0.9.yaml`) just uses `NODE_AGENT_URL=http://node-agent`.
  - **Caveat:** if the DaemonSet has a node selector, clients on nodes without an agent get failed connections.
- **Which to choose:**
  - The **local Service** is cleanest: no change to the node's network and no special permissions.
  - Use hostPort or hostNetwork only when the agent must be reachable from **outside** the cluster.
  - Avoid hostNetwork just to save forwarding several ports. A compromised pod could bind any node port and attempt man-in-the-middle attacks.

### Chapter takeaways
- A DaemonSet runs one pod per (selected) node and follows nodes as they join and leave. Control-plane nodes need a toleration.
- Default rolling update: one node at a time, old pod stopped first. Use OnDelete for cluster-critical agents.
- Agents get node access through privileged mode or capabilities, hostPath, hostNetwork/hostPID/hostIPC, and a high PriorityClass.
- Reach the local agent through a Service with `internalTrafficPolicy: Local` (preferred), hostPort, or hostNetwork.

### My notes and questions
- 
---

## 18. Batch processing with Jobs and CronJobs

**Framing.** Deployments, StatefulSets and DaemonSets keep pods running indefinitely. **Finite tasks** need a different controller: one that runs a task to completion, retries it on failure, and then stops. That controller is the **Job**. Jobs start immediately, so to run them at a set time or on a schedule you wrap them in a **CronJob**. The chapter initialises the Quiz MongoDB through a Job and then works through repeated, parallel, indexed, queue-driven and communicating Jobs, sidecars in Jobs, and every CronJob knob.

### Setup
- `kubectl create ns kiada`, set it as the context namespace, then `kubectl apply -f SETUP -R` from `Chapter18/`. One container in each quiz pod is *expected* to stay unready until the Mongo replica set is initialised, and that's the first Job's task.

### 18.1 Running tasks with the Job resource
- **Why not a bare pod** (like chapter 15's `quiz-data-importer` with `restartPolicy: OnFailure`)? If someone deletes it or its node dies, nothing recreates it, so you'd have to watch it for hours. A Job guarantees completion.

#### 18.1.1 Introducing the Job resource
- A Job resembles a Deployment, but it ensures a number of pods **complete successfully** instead of running forever. A pod is complete when all its containers exit with success, and the Job is complete when all its pods are.
- Shapes: a single pod, a sequence (one after another), or parallel pods.
- **A Job's pod template is immutable** once created.
- **`job.quiz-init.yaml`** (`batch/v1`, kind Job; a ConfigMap with the questions sits in the same file):
  ```yaml
  spec:
    template:
      metadata: {labels: {app: quiz, task: init}}   # optional, for humans
      spec:
        restartPolicy: OnFailure        # must be OnFailure or Never, never Always
        initContainers:
        - name: init                    # mongosh against quiz-0: rs.initiate(...)
          image: mongo:5
        containers:
        - name: import                  # mongoimport --collection questions --drop
          image: mongo:5                # from /questions.json (ConfigMap subPath mount)
  ```
  - **No selector needed:** Kubernetes generates it from a `controller-uid` label and also adds a `job-name` label (plus `batch.kubernetes.io/...` variants) to the template.
- **Observe:**
  - `kubectl get jobs` shows STATUS (Running/Complete/Failed), COMPLETIONS (`0/1` then `1/1`) and DURATION (6s here).
  - `kubectl describe job quiz-init` shows the selector, Parallelism, Completions, Completion Mode (NonIndexed), start and end times, `Pods Statuses: 0 Active / 1 Succeeded / 0 Failed`, and the events SuccessfulCreate and Completed.
  - `kubectl get pods -l job-name=quiz-init`: the finished pod is **kept** (status Completed) so you can read its logs.
  - `kubectl logs job/quiz-init --all-containers --prefix` shows the logs of every container, each line prefixed with pod and container ("Replica set initialized", "6 document(s) imported").
- **Suspending** (`job.demo-suspend.yaml`, `suspend: true`): no pods are created and a "Job suspended" event appears.
  - Resume: `kubectl patch job demo-suspend -p '{"spec":{"suspend": false}}'`.
  - Suspending a *running* Job deletes its pods, with graceful shutdown. Resume later.
- **Deleting:** `kubectl delete job quiz-init` removes the pods through the garbage collector. `--cascade=orphan` keeps them as standalone pods for you to clean up.
- **Auto-deletion:** `ttlSecondsAfterFinished: 10` (`job.demo-ttl.yaml`) removes the Job and its pods 10 seconds after it finishes. **Warning:** this applies to *failed* Jobs too, so the logs you needed for debugging may disappear.

#### 18.1.2 Running a task multiple times
- **`job.generate-responses.yaml`** inserts fake quiz responses with `completions: 5` and `parallelism: 2`. The code fails 25% of the time on purpose.
- **Semantics:**
  - `completions` is how many successful pods are needed. `parallelism` is how many may run at once. Both default to 1.
  - Only `completions` set: that many pods run **sequentially**.
  - Only `parallelism` set: that many pods run at once, and **one** success completes the Job.
  - `parallelism > completions`: only `completions` pods are created.
  - `parallelism < completions`: keep `parallelism` pods running, replacing each finished one, until there are enough successes.
  - A pod deleted before completion is replaced.
- (`job.spec.successPolicy` can redefine success, e.g. "these indexes succeeded".)
- Result: COMPLETIONS `5/5` in 110s. The pods show RESTARTS of 0, 1 or 3, because failures were retried *inside* the pods.

#### 18.1.3 Understanding how Job failures are handled
- There are **two levels**, chosen by `restartPolicy`:
  - **OnFailure, pod level:** the Kubelet restarts the container in the same pod on the same node. Turnaround is fast but with exponential crash back-off.
  - **Never, Job level:** the pod is marked failed and the Job controller creates a **new pod**, possibly on another node (the image may need pulling).
    - Demo `job.generate-responses.restartPolicyNever.yaml` ends with 5 Completed and 2 Error pods; describe shows `5 Succeeded / 2 Failed`.
- **Backoff limit** (`job.demo-always-fails.yaml`, the command `false`, completions 10, parallelism 3):
  - The Job controller gives up, deletes running pods and marks the Job Failed. It raises a `BackoffLimitExceeded` warning and adds a `Failed` condition to the status.
  - The default `spec.backoffLimit` is **6** retries.
  - A failed Job can't be restarted. Delete it and recreate it.
- **Time limit:** `activeDeadlineSeconds` applies to the **whole Job**, not each pod.
  - Demo `job.demo-deadline.yaml`: 2 sequential completions of 60s each against a 90s deadline. The second pod is killed and the event is `DeadlineExceeded`.
- **Custom rules** with `spec.podFailurePolicy`:
  ```yaml
  podFailurePolicy:
    rules:
    - action: FailJob            # or ignore the failure, or fail just that index
      onExitCodes: {containerName: main, operator: In, values: [123]}
  ```
  See `kubectl explain job.spec.podFailurePolicy`.

#### 18.1.4 Parameterizing pods in a Job
- `completionMode`: **NonIndexed** (default, all pods identical) or **Indexed** (each pod gets an index from 0).
  - In Indexed mode the Job is done when every index has one success, and a failed index is retried with the same index.
  - The index is available as the annotation `batch.kubernetes.io/job-completion-index` and the env var `JOB_COMPLETION_INDEX`.
- **Example task:** aggregate quiz responses per month. The script lives in ConfigMap `aggregate-responses` and reads `YEAR` and `MONTH` from env vars.
- **NonIndexed approach: one Job per month.** Template `job.aggregate-responses-2020.tmpl.yaml` has a `__MONTH__` placeholder in the name and in the env var. Render and apply it:
  ```
  for month in {1..12}; do
    sed -e "s/__MONTH__/$month/g" job.aggregate-responses-2020.tmpl.yaml | kubectl apply -f -
  done
  ```
  - (Or apply the pre-rendered `job.aggregate-responses-2020.generated.yaml`.) Check with `kubectl exec quiz-0 -c mongo -- mongosh kiada --quiet --eval 'db.statistics.find()'`, which returns per-day totals and correct and incorrect counts. Clean up with `kubectl delete jobs -l app=aggregate-responses`.
  - **Pro:** any parameters can go to each Job. **Con:** 12 objects to manage, all running at once.
- **Indexed approach: one Job** (`job.aggregate-responses-2021-indexed.yaml`) with `completionMode: Indexed`, `completions: 12`, `parallelism: 3` and only `YEAR` set.
  - The script (ConfigMap `aggregate-responses-indexed`) computes `month = JOB_COMPLETION_INDEX + 1`.
  - Pod names look like `<job>-<index>-<random>`, and the **hostname** is `<job>-<index>`, which is useful for peer communication later.
  - `kubectl get jobs` shows progress such as `7/12`. One object to watch and delete.
  - **Downward API alternative:** set `MONTH` from `fieldRef: metadata.annotations['batch.kubernetes.io/job-completion-index']`. The Downward API can't do arithmetic, though, so the script would have to accept 0-based months.
- **Advanced pattern, mapping an index to complex input:** to process 1,000 files with an image that expects `/var/input/file.bin`:
  - use an Indexed Job with `completions: 1000`;
  - an **init container** reads the index and copies or symlinks the matching file from a NAS volume into a shared emptyDir;
  - the main container mounts that volume at `/var/input` and never needs to know about indexes.

#### 18.1.5 Running Jobs with a work queue
- Kubernetes provides **no queue**. Your containers implement the queue and the logic for fetching items. Here the queue is a Mongo collection, `monthsToProcess`, filled with 12 items `{_id: "2022-MM", year, month}` through `kubectl exec -it quiz-0 -c mongo -- mongosh kiada --eval 'db.monthsToProcess.insertMany([...])'`.
  - If you get "not primary", find the primary with `rs.hello().primary`.
- **Coarse parallel processing:** one item per pod, so set `completions` to the number of items.
  - `job.aggregate-responses-queue-coarse.yaml` uses `completions: 6` and `parallelism: 3`, deliberately leaving 6 items in the queue.
  - Its script takes one item with `findOneAndDelete({})`, processes it and exits 0. On an empty queue it also exits 0.
- **Fine parallel processing:** each pod loops until the queue is empty. Set **only `parallelism`** (3) and no completions.
  - `job.aggregate-responses-queue-fine.yaml` runs the loop with `while (true) { item = findOneAndDelete(...); if (!item) quit(0); ... }`.
  - One success means the queue is drained. The other pods are allowed to finish, not killed.
  - `kubectl get jobs` shows `3/1 of 3`. `countDocuments()` returns 0.
- **Items added after completion** (e.g. `2023-01`) are not processed, because the Job knows nothing about the queue. For continuous consumption use a **Deployment**. For periodic runs use a **CronJob**.

#### 18.1.6 Communication between a Job's pods
- When peers must reach *specific* other pods, you need three things:
  1. `completionMode: Indexed`;
  2. a **headless Service** selecting `job-name: <job>`;
  3. `spec.template.spec.subdomain: <service name>`.
  ```yaml
  kind: Service
  metadata: {name: demo-service}
  spec: {clusterIP: None, selector: {job-name: comm-demo}, ports: [{name: http, port: 80}]}
  ---
  kind: Job
  metadata: {name: comm-demo}
  spec:
    completionMode: Indexed
    completions: 2
    parallelism: 2
    template:
      spec: {subdomain: demo-service, restartPolicy: Never, containers: [busybox sleep 600]}
  ```
- `kubectl exec comm-demo-0-xxxx -- hostname -f` gives `comm-demo-0.demo-service.kiada.svc.cluster.local`. Pod 1 can `ping comm-demo-0.demo-service` (the short form works in the same namespace).
- The address pattern is `<job>-<index>.<service>.<namespace>.svc.<cluster-domain>`. A pod that knows `completions` can work out every peer's address with **no API calls**.

#### 18.1.7 Sidecar containers in Job pods
- A Job pod completes only when *all* containers stop. A sidecar in `containers` runs forever, so the pod shows `1/2 NotReady` and the Job stays `Running 0/1` indefinitely (`job.demo-bad-sidecar.yaml`). The only way out is to delete it.
- **Correct way:** a **native sidecar**, meaning an init container with `restartPolicy: Always` (see chapter 5), as in `job.demo-good-sidecar.yaml`:
  ```yaml
  initContainers:
  - name: sidecar
    restartPolicy: Always
    image: busybox
    command: [sh, -c, "while true; do echo 'Sidecar still running...'; sleep 5; done"]
  containers:
  - {name: demo, image: busybox, command: [sleep, "20"]}
  ```
  - When the main container finishes, the pod becomes Completed, the sidecar is then terminated, and the Job shows Complete `1/1`.

### 18.2 Scheduling Jobs with CronJobs
- A Job can't be told to start at a certain time. A **CronJob** holds a **schedule** plus a **jobTemplate**. The CronJob controller creates a Job each time the schedule matches, and the Job controller then creates the pods. This repeats until the CronJob is deleted.

#### 18.2.1 Creating a CronJob
- `cj.aggregate-responses-every-minute.yaml`:
  ```yaml
  apiVersion: batch/v1
  kind: CronJob
  spec:
    schedule: "* * * * *"
    jobTemplate:
      metadata: {labels: {app: aggregate-responses-today}}
      spec:
        template:
          metadata: {labels: {app: aggregate-responses-today}}
          spec: {restartPolicy: OnFailure, containers: [mongo:5 running mongosh /script.js]}
  ```
- `kubectl get cj` (short name **cj**; `-o wide` adds containers and images) shows SCHEDULE, TIMEZONE, SUSPEND, ACTIVE and LAST SCHEDULE.
- The CronJob controller **does not label its Jobs**. Put your own labels on the job template *and* the pod template so you can list them: `kubectl get jobs -l app=aggregate-responses-today`.
- Job names are `<cronjob>-<scheduled time in Unix minutes>`, e.g. `...-27755219`.
- **Testing tip:** `kubectl create job my-job --from cronjob/my-cronjob` runs one now.
- **Status:** `-o yaml` shows `status.active` (running Jobs), `lastScheduleTime` and `lastSuccessfulTime`. Comparing the last two tells you whether the last run succeeded, which `get` doesn't show.
- `kubectl describe cj` shows Concurrency Policy Allow, history limits 3 and 1, Starting Deadline unset, and the events `SuccessfulCreate` and `SawCompletedJob`.

#### 18.2.2 Configuring the schedule
- **Crontab fields, left to right:** minute (0-59), hour (0-23), day of month (1-31), month (1-12 or JAN-DEC), day of week (0-6 or SUN-SAT).
- **Value patterns:**
  - `5` is a single value; `MAY` or `MON` are names.
  - `1-5` is an inclusive range; `1,2,5-8` is a list.
  - `*` means every value.
  - `*/3` is every 3rd value from the start; `5/2` is every 2nd value from 5; `3-10/2` is every 2nd value within a range.
- **Examples:**
  - `15 * * * *`: quarter past every hour.
  - `0 0 * 1-3 *`: midnight daily, January to March.
  - `*/5 18 * * *`: every 5 minutes between 18:00 and 18:59.
  - `* * 7 5 *`: every minute on 7 May.
  - `0,30 3 7 5 *`: 03:00 and 03:30 on 7 May.
  - `0 0 * * 1-5`: midnight on weekdays.
- **Gotcha:** day-of-month and day-of-week are **OR-ed**. `* * 13 * 5` fires on every 13th *and* every Friday, not just Friday the 13th.
- **Shortcuts:** `@hourly`, `@daily` (midnight), `@weekly` (Sunday midnight), `@monthly` (00:00 on the 1st), `@yearly` / `@annually` (00:00 on 1 January).
- **Time zone:** by default the schedule follows the **Controller Manager's** time zone, which can be surprising. Set `spec.timeZone`, e.g. `schedule: "0 3 * * *"` with `timeZone: CET`.

#### 18.2.3 Suspending and resuming
- There is no dedicated kubectl command. Use `kubectl patch cj <name> -p '{"spec":{"suspend": true}}'` (and `false` to resume).
- While suspended, no new Jobs start, but active ones finish. You can also *create* a CronJob suspended.

#### 18.2.4 Automatically removing finished Jobs
- Only some Jobs are kept: `successfulJobsHistoryLimit` (default **3**) and `failedJobsHistoryLimit` (default **1**). Their pods are kept too, for logs.
- Exercise: set the successful limit to 1 with `kubectl edit` and watch the older Jobs disappear.

#### 18.2.5 Setting a start deadline
- Jobs normally start within seconds of the schedule. They can be later if the control plane is overloaded or the Controller Manager is down.
- `startingDeadlineSeconds: 30` means a run that can't start within 30s is skipped, with a `MissSchedule` event.
- **Without a deadline**, after a long outage the controller creates **all missed Jobs at once**. If more than 100 were missed, it creates none and raises `TooManyMissedTimes`. A deadline prevents both outcomes.

#### 18.2.6 Handling Job concurrency
- If a run takes longer than the interval, Jobs overlap (ACTIVE shows 2). `concurrencyPolicy` controls this:
  - **Allow** (default): new Jobs start regardless.
  - **Forbid:** skip the new run while one is active, with a `JobAlreadyActive` event.
  - **Replace:** delete the active Job and start a new one. The old pods terminate gracefully, so there is a brief overlap.
- Try `cj.concurrency-allow.yaml`, `cj.concurrency-forbid.yaml` and `cj.concurrency-replace.yaml`.

#### 18.2.7 Deleting a CronJob and its Jobs
- To pause temporarily, suspend it. `kubectl delete cj <name>` deletes its Jobs and their pods, with graceful shutdown.
- `--cascade=orphan` keeps the Jobs and pods, and an active Job is allowed to finish.

### Chapter takeaways
- Use a Job for run-to-completion work. It survives pod and node failures. Set `restartPolicy` to OnFailure (retries in the pod) or Never (retries with new pods).
- `completions` and `parallelism` shape the runs. `backoffLimit` (default 6), `activeDeadlineSeconds` and `podFailurePolicy` bound failure. `ttlSecondsAfterFinished` cleans up.
- Indexed mode gives each pod a slice of the work, and with a headless Service plus `subdomain` the pods get stable DNS names.
- Work queues are your own code: coarse (one item per pod, set completions) or fine (loop until empty, set parallelism only).
- Sidecars in Job pods must be native sidecars (init containers with `restartPolicy: Always`).
- A CronJob wraps a Job template with a crontab schedule, plus timeZone, suspend, history limits, startingDeadlineSeconds and concurrencyPolicy.

### My notes and questions
- 
