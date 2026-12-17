# Kubernetes in Action, Second Edition: Level 2 extract (executive summary)

*Marko Lukša and Kevin Conner, Manning. Personal study notes: one paragraph and 3 to 5 takeaways per chapter, written in my own words.*

---

## Part 1: Getting started

### 1. Introducing Kubernetes
Kubernetes acts like an operating system for a whole cluster: it hides individual machines and treats the data center as one pool you deploy into. You describe the state you want and Kubernetes keeps making it true, which matters more as an app splits into many microservices. Using Kubernetes is fairly easy; running it well is not.

**Takeaways**
- The model is declarative: you describe the app, and Kubernetes builds it and keeps it running.
- A cluster has control plane nodes that manage it and worker nodes that run the workloads.
- The benefits are self-service deployment for developers, better use of hardware, automatic scaling and self-healing.
- Microservice architectures are where this automation pays off most.
- Teams without deep experience should start with a managed Kubernetes service instead of running their own.

### 2. Understanding containers and containerized applications
Containers are ordinary processes that the Linux kernel isolates from each other. That makes them much lighter than virtual machines, but less strongly isolated because they share one kernel. The chapter builds, runs and shares an image, then looks at the kernel features underneath.

**Takeaways**
- An image bundles the app and its dependencies. Registries distribute images, and running an image creates a container.
- Images are built from a Dockerfile in layers. Shared layers are stored and transferred only once.
- Namespaces limit what a container can see and cgroups limit what it can use. Capabilities, seccomp, AppArmor and SELinux tighten isolation further.
- Docker made containers popular, but Kubernetes now works with any runtime that implements the Container Runtime Interface (CRI).

### 3. Deploying your first application on Kubernetes
This chapter gets you a working cluster, either local (Docker Desktop, Minikube, kind) or managed in the cloud, and sets up kubectl. It then deploys, exposes and scales a first app with a few commands to show how Deployments, Pods and Services fit together.

**Takeaways**
- Managed cloud Kubernetes takes over cluster maintenance; self-installing is best left until you know the system well.
- kubectl is the main interface. A short alias and shell completion speed it up.
- `create deployment`, `expose` and `scale` cover the basic lifecycle of an app.
- The unit Kubernetes deploys is the pod, not the container. A Deployment manages pods and a Service gives them one stable IP.
- A LoadBalancer Service asks the cloud provider for a public external load balancer.

### 4. Navigating the Kubernetes API and object model
Everything in Kubernetes is an object in a REST API, written as a YAML or JSON manifest. Learning the shape of those objects lets you read what the cluster is doing and why. Controllers watch each object's desired state and report back through its status.

**Takeaways**
- Most objects have metadata, a `spec` (desired state) and a `status` (actual state).
- Controllers reconcile spec against reality and emit Event objects that explain what they did, which is the first place to look when debugging.
- `kubectl explain` documents any object kind and field from the command line.
- Status conditions such as MemoryPressure on a Node report health in a standard True/False/Unknown form, with a reason.

---

## Part 2: Running applications in Kubernetes

### 5. Running applications with pods
A pod is a group of co-located containers that share network and storage, and it is the unit Kubernetes schedules and scales. The chapter creates pods from manifests, interacts with them through kubectl, and shows when containers belong together in one pod.

**Takeaways**
- Aim for one process per container and put containers in the same pod only if they must run together. A frontend and its backend belong in separate pods so they can scale separately.
- Sidecar containers add supporting functions next to the main container.
- Init containers run one after another before the main containers start. They are useful for setup, for waiting on preconditions or for notifying other systems.
- kubectl handles logs, exec, file copies, port forwarding and ephemeral debug containers.

### 6. Managing the pod life cycle and container health
This chapter covers how Kubernetes tracks a pod's status, keeps its containers healthy, and starts and stops it cleanly. It explains restart behavior, health probes, lifecycle hooks and the full shutdown sequence.

**Takeaways**
- A pod's status holds its phase, its conditions and each container's state. A "restart" actually replaces the container with a new one.
- Repeated crashes trigger exponential back-off, from 10 seconds up to a 5-minute cap.
- Liveness probes (HTTP, exec or TCP) restart containers that hang. Startup probes give slow-starting apps more time before liveness checks begin.
- Post-start and pre-stop hooks run actions at container start and shutdown. On shutdown, the pre-stop hook runs, then SIGTERM is sent, then the process is killed when the grace period ends.
- If shutdown is slow, handle SIGTERM in the app instead of shortening the grace period.

### 7. Organizing pods and other resources using namespaces and labels
As a cluster fills up, you need ways to partition and find objects. Namespaces split the cluster into separate scopes, and labels with selectors let you group and act on objects across those scopes.

**Takeaways**
- Names only need to be unique within a namespace, so teams can share a cluster as if each had their own.
- Labels are key-value tags. Label selectors filter objects by them and let you act on a whole set at once.
- Field selectors filter on manifest fields, for example pods on a given node.
- Node labels together with a pod's node selector control which nodes a pod can be scheduled on.
- Annotations hold larger, free-form metadata for tools and people.

---

## Part 3: Application configuration and storage

### 8. Configuring applications with ConfigMaps and Secrets
Configuration should live outside the container image. Kubernetes lets you set commands, arguments and environment variables in the pod manifest and pull values from dedicated objects, with ConfigMaps for ordinary settings and Secrets for sensitive data.

**Takeaways**
- A pod manifest can override the image's default command and arguments.
- ConfigMaps hold plain key-value config. Secrets hold credentials, certificates and keys.
- Both can be injected as environment variables or mounted as files, and edited in place with `kubectl edit`.
- Image pull secrets give access to private registries.
- The Downward API exposes the pod's own metadata, such as its name, namespace and resources, to the app.

### 9. Adding volumes for storage, configuration, and metadata
A pod is containers plus volumes. Volumes let data survive container restarts, be shared between containers in a pod, and surface config and metadata as files. The chapter goes through the volume types you configure directly in a pod.

**Takeaways**
- `emptyDir` lasts as long as the pod and is often filled by an init container before the app starts.
- Image volumes mount the contents of an OCI image or artifact, which suits large static files.
- `hostPath` exposes the node's filesystem. It is powerful and dangerous, so use it sparingly.
- `configMap`, `secret` and `downwardAPI` volumes, or a single `projected` volume, present config as files.
- Most other storage types are now reached through PersistentVolumeClaims, ephemeral volumes or CSI, not configured directly in the pod.

### 10. Persisting data with PersistentVolumes
Durable storage is decoupled from the app. A PersistentVolume represents real storage, and an app asks for some through a PersistentVolumeClaim. CSI drivers and StorageClasses take care of the backend details.

**Takeaways**
- With static provisioning, a claim binds to an existing PV. With dynamic provisioning, a new PV is created per claim from its StorageClass.
- Access modes decide whether one pod or many can mount the volume, and whether read-only or read-write.
- Volumes can be expanded by editing the claim, snapshotted with VolumeSnapshot, and cloned or restored from other sources.
- Local PVs use disks attached to a node, which ties the pod to that node.
- Ephemeral volumes create a claim from a template inside the pod spec, so the storage lives and dies with the pod.

---

## Part 4: Connecting and exposing applications

### 11. Exposing pods with services
Pods share a flat network but their IPs keep changing. A Service puts one stable address and built-in load balancing in front of a group of pods, and can expose them inside the cluster or to the outside world.

**Takeaways**
- ClusterIP is internal only. NodePort and LoadBalancer expose the service externally.
- Endpoints come from a label selector, or are set by hand, and are tracked in EndpointSlice objects.
- Clients find services through cluster DNS (A/AAAA, SRV and CNAME records) or environment variables.
- Traffic policies and topology-aware routing keep traffic on the same node or zone when possible.
- A pod only receives traffic once it is ready, so readiness probes define what "ready" means for the app.

### 12. Using Ingress to route traffic to services
An Ingress is to Services what a Service is to pods: one HTTP (layer 7) entry point that routes to many services by host and path, behind a single public IP. An ingress controller turns the Ingress objects into a real reverse proxy configuration.

**Takeaways**
- Exposing many services through one Ingress needs one public IP instead of one per LoadBalancer Service, but you must point DNS at the proxy.
- Rules match exact or wildcard hosts and exact or prefix paths, and a default backend catches the rest.
- The ingress can terminate TLS. Some implementations also support TLS passthrough.
- Controller-specific features are set through annotations or custom resources.
- IngressClass lets several controllers run side by side in one cluster.

### 13. Routing traffic using the Gateway API
The Gateway API is the more expressive successor to Ingress. It separates the platform team's Gateways from application teams' routes, so many people can manage traffic safely. The chapter uses Istio as the implementation.

**Takeaways**
- An implementation has to be installed; Kubernetes does not ship one. GatewayClass picks the controller, and each Gateway is a network entry point that can be shared across namespaces.
- HTTPRoute matches on host, method, path, headers and query parameters. It supports weighted traffic splitting and mirroring.
- Routes can rewrite traffic: change headers, rewrite URLs, redirect and modify responses.
- TLS can be terminated at the gateway or passed through with TLSRoute.
- GRPCRoute, TCPRoute and UDPRoute cover protocols beyond HTTP, and the API also leads toward service mesh.

---

## Part 5: Managing applications at scale

### 14. Scaling and maintaining pods with ReplicaSets
You rarely create pods directly. A ReplicaSet keeps a set number of identical pods running, and it shows the reconciliation loop that drives nearly every Kubernetes controller.

**Takeaways**
- A ReplicaSet has a pod template, a replica count and a label selector.
- Its controller keeps creating or deleting pods until the actual count matches the desired count.
- Changing the replica count takes effect right away, but changing the template does not update pods that already exist.
- Owner references link pods to their ReplicaSet. Deleting the owner garbage-collects them unless you orphan them.

### 15. Automating application updates with Deployments
Deployments sit on top of ReplicaSets and add declarative updates. Change the pod template and Kubernetes rolls out new pods to replace the old ones, with controls to pause, roll back and guard against bad releases. This is the standard way to run stateless apps.

**Takeaways**
- The Recreate strategy replaces all pods at once. RollingUpdate replaces them gradually, tuned with surge and unavailability limits.
- Each rollout creates a new ReplicaSet, which is what makes rollback possible.
- Readiness checks and a minimum ready time stop faulty versions from rolling out fully.
- Blue/green, canary and A/B releases are not built in, but you can build them from Deployments, Services and Ingress.

### 16. Handling stateful applications with StatefulSets
Stateful workloads such as databases need each replica to keep a stable identity and its own storage. StatefulSets treat pods as named "pets" rather than interchangeable "cattle", and Operators handle what a StatefulSet cannot.

**Takeaways**
- Pods get ordinal names, and each keeps its own PersistentVolumeClaim across rescheduling.
- A headless Service gives each pod a stable DNS name that follows it when it moves.
- Pods are created in ascending order and removed in reverse, unless the pod management policy allows parallel changes. A retention policy decides what happens to claims on scale-down or delete.
- Updates roll from the highest ordinal down, or are applied pod by pod when you delete each one.
- Real stateful systems are usually run by an Operator: a custom resource plus a controller that manages the StatefulSet for you.

### 17. Deploying per-node workloads with DaemonSets
Some workloads must run exactly once on every node, such as log shippers, monitoring agents and network plugins. A DaemonSet does this automatically as nodes join and leave the cluster.

**Takeaways**
- A node selector limits the daemon to a subset of nodes. Control plane nodes need a toleration for their taints.
- Updates use RollingUpdate (automatic) or OnDelete (manual).
- Agents often need host access to the filesystem, host network or privileged calls. Grant it in the pod template, carefully.
- Give daemon pods a higher PriorityClass so ordinary workloads can't push them out.
- Pods reach the agent on their own node through a Service with `internalTrafficPolicy: Local`, or through hostNetwork or hostPort.

### 18. Batch processing with Jobs and CronJobs
Not every workload runs forever. Jobs run pods to completion and handle failures and rescheduling, and CronJobs launch Jobs on a schedule.

**Takeaways**
- `completions` sets how many times the task must succeed and `parallelism` sets how many run at once.
- Failures are retried by the kubelet at the pod level or by the Job controller at the Job level, with configurable limits and policies.
- Indexed completion mode gives each pod its own index so it can work on its own slice of the data. Work queues are possible, but you supply the queue.
- Job pods find each other through a headless Service. A sidecar that never exits must be a native sidecar (an init container with `restartPolicy: Always`).
- A CronJob wraps a Job template with a crontab-style schedule.
