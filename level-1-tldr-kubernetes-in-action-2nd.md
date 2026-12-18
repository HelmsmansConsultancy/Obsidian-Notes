	# Kubernetes in Action, Second Edition — Level 1 extract (TL;DR)

*Marko Lukša and Kevin Conner, Manning. Personal study notes: one or two sentences per chapter, written in my own words.*

## Part 1: Getting started

1. **Introducing Kubernetes.** What Kubernetes is, why it became the standard way to run containerized software, and how it works at a high level: you declare the desired state and the control plane keeps the cluster matching it. It also weighs when adopting Kubernetes (self-managed or as a cloud service) makes sense for an organization.
2. **Understanding containers and containerized applications.** How containers differ from virtual machines, how to build, run and share container images, and the Linux features (namespaces, cgroups, capabilities) that make container isolation work.
3. **Deploying your first application on Kubernetes.** Sets up a local or cloud cluster, introduces kubectl, and walks through deploying, exposing, scaling and inspecting a first app to show the core moving parts end to end.
4. **Navigating the Kubernetes API and object model.** Explains how everything in Kubernetes is an API object with metadata, a spec (what you want) and a status (what is), and how to read objects and cluster Events to understand what the system is doing.

## Part 2: Running applications in Kubernetes

5. **Running applications with pods.** The pod is the basic unit of deployment: one or more tightly coupled containers sharing network and storage, created from YAML manifests, including sidecars and init containers that run before the main app.
6. **Managing the pod life cycle and container health.** How pod and container status works, how liveness and startup probes let Kubernetes restart unhealthy containers, how post-start and pre-stop hooks run, and what happens across a pod's full life from scheduling to graceful termination.
7. **Organizing pods and other resources using namespaces and labels.** Namespaces split a cluster into separate groups of objects, while labels, label selectors, field selectors and annotations let you tag, filter and describe objects at scale.

## Part 3: Application configuration and storage

8. **Configuring applications with ConfigMaps and Secrets.** How to pass settings to apps through commands, arguments and environment variables, keep config out of the image with ConfigMaps, handle sensitive values with Secrets, and expose pod metadata through the Downward API.
9. **Adding volumes for storage, configuration, and metadata.** Volumes give containers storage that outlives a container restart or is shared between containers, from scratch emptyDir and host paths to ConfigMap, Secret, Downward API and projected volumes that surface config as files.
10. **Persisting data with PersistentVolumes.** PersistentVolumeClaims let apps request durable storage without knowing the underlying infrastructure, with volumes either provisioned dynamically through StorageClasses or set up in advance by an admin, plus how to manage, resize, snapshot and clean them up.

## Part 4: Connecting and exposing applications

11. **Exposing pods with services.** Services give a stable address and load balancing in front of a changing set of pods, exposed inside the cluster or externally (NodePort, LoadBalancer), with DNS discovery, endpoint management, traffic locality and readiness probes deciding which pods receive traffic.
12. **Using Ingress to route traffic to services.** An Ingress puts many HTTP services behind one external entry point, routing by host and path, terminating TLS, and depending on an ingress controller whose capabilities and configuration vary.
13. **Routing traffic using the Gateway API.** The Gateway API is the more expressive, role-oriented successor to Ingress, splitting infrastructure (Gateways) from routing rules (HTTPRoute and others) and supporting TLS, non-HTTP protocols, cross-namespace setups and a path toward service mesh.

## Part 5: Managing applications at scale

14. **Scaling and maintaining pods with ReplicaSets.** A ReplicaSet keeps a set number of identical pods running by constantly reconciling actual pods against its selector and template, replacing failed pods and scaling up or down.
15. **Automating application updates with Deployments.** Deployments manage ReplicaSets to roll out new versions declaratively, with rolling updates, pausing, rollbacks and rollout controls, and the chapter shows how to build other strategies such as blue/green and canary on top.
16. **Handling stateful applications with StatefulSets.** StatefulSets run apps that need a stable identity and their own persistent storage per replica, such as databases, with ordered startup, scaling and updates, and they show where custom operators take over for complex stateful systems.
17. **Deploying per-node workloads with DaemonSets.** DaemonSets run one pod on every node (or a chosen subset) for agents like log collectors and network plugins, covering the extra privileges such pods often need and how other pods talk to the agent on their own node.
18. **Batch processing with Jobs and CronJobs.** Jobs run pods to completion rather than forever, with control over parallelism, retries, failure handling and indexed work, while CronJobs create Jobs on a repeating schedule.
