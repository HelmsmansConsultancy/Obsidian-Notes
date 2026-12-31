# Learn Kubernetes in a Month of Lunches: Level 2 extract (executive summary)

*Elton Stoneman, Manning, 2021. Personal study notes: one paragraph and 3 to 5 takeaways per chapter, written in my own words. Lines marked "Since publication" are my additions, not from the book.*

---

## Part 1 (week 1): Fast track to Kubernetes

### 1. Before you begin
Kubernetes runs containers across a group of machines and exposes one API for managing them. You describe your application in YAML files and the cluster works to match that description. The chapter sets expectations (this is a practical book for people who already know container basics) and gets a small lab cluster running.

**Takeaways**
- The same application description works on a laptop, in a data center or in any major cloud.
- A single-node cluster is enough for the exercises. Docker Desktop is the easiest option, and K3s is the author's choice on Linux.
- Cluster administration is mostly out of scope, so the book is a good start toward certification but not sufficient alone.
- Each topic follows the same pattern: short introduction, guided exercises, recap, then an unguided lab.

### 2. Running containers in Kubernetes with Pods and Deployments
Kubernetes wraps each container in a Pod, its smallest unit of compute. A bare Pod is tied to one node and is not replaced if that node is lost, so in practice you create a Deployment and let it manage Pods for you. The chapter moves from one-off commands to YAML manifests, which are repeatable and can live in source control.

**Takeaways**
- A Pod has its own IP address, and containers inside it share that address.
- Controllers find the resources they manage through labels, not fixed links. Changing a Pod's label can detach it from its controller.
- `kubectl apply` with a manifest gives the same result every time, which makes it the better habit than imperative commands.
- kubectl can run commands inside containers, read logs and copy files, even when you cannot reach the container runtime itself.
- Deleting a managed Pod just produces a new one. Delete the controller to remove the app.

### 3. Connecting Pods over the network with Services
Pods come and go, and their IP addresses change with them. A Service gives a set of Pods one stable name and address, using a label selector to decide which Pods receive traffic. The chapter covers every direction traffic can flow: between Pods, into the cluster and out of it.

**Takeaways**
- ClusterIP is the default type and works only inside the cluster. It is what you will use most.
- LoadBalancer is the preferred way to accept outside traffic. NodePort is less flexible and rarely used in production.
- ExternalName and headless Services give systems outside the cluster, such as a managed database, a local name.
- The cluster's DNS server resolves Service names, and a network proxy on each node sends traffic to the right Pod.
- Your manifests must describe the networking as well as the components; Kubernetes assumes nothing about how your app fits together.

### 4. Configuring applications with ConfigMaps and Secrets
The same container image should run in every environment, with only the settings changing. Kubernetes stores settings in ConfigMaps and Secrets and passes them to Pods as environment variables or as files. The design questions are whether apps must pick up changes while running, and who manages sensitive values.

**Takeaways**
- A sensible layering is default settings in the image, environment-specific files from a ConfigMap, and individual overrides through environment variables.
- Environment variables are fixed for the life of a Pod. Mounted files are refreshed when the ConfigMap changes, but the app has to notice.
- Mounting a volume over an existing directory hides what the image put there, which can break the app.
- Secrets reduce accidental exposure, but Base64 is encoding, not encryption. Anyone with access to the Secret can read it.
- Creating a new, versioned config object for each change costs more effort but gives you a clear history and a way back.

### 5. Storing data with volumes, mounts, and claims
A container's filesystem is assembled from its image, a writable layer and any mounted volumes. Which volume you choose decides how long data lives: as long as the container, the Pod, the node or the cluster. For lasting data, an app claims storage by size and class and leaves the details to the platform.

**Takeaways**
- An EmptyDir volume survives container restarts but not Pod replacement, so it suits caches and scratch space.
- HostPath uses the node's own disk. Data is lost to a Pod that moves to another node, and careless use exposes the host's files.
- A PersistentVolumeClaim asks for storage and a PersistentVolume supplies it. A Pod waits until its claim is bound.
- With dynamic provisioning you only write the claim, and a storage class creates the volume.
- Check the storage class's reclaim policy: retained volumes keep costing money after the app is gone.

### 6. Scaling applications across multiple Pods with controllers
Scaling means running more replicas of a Pod behind the same Service. This chapter looks at the controllers that do it: Deployments, which work through ReplicaSets, and DaemonSets, which run one Pod per node. It closes with how Kubernetes tracks which object owns which.

**Takeaways**
- A Deployment manages ReplicaSets, and a ReplicaSet manages Pods. The extra layer is what makes smooth updates possible.
- Set the replica count in YAML. If you scale with a command, the next `apply` from the file can undo it.
- Scaling speed depends on how quickly nodes can pull your image, so keep images small.
- DaemonSets suit log collectors, monitoring agents and proxies, and can be limited to labeled nodes.
- Deleting an owner removes what it owns, unless you ask Kubernetes to leave those objects behind.

---

## Part 2 (week 2): Kubernetes in the real world

### 7. Extending applications with multicontainer Pods
Containers in one Pod share a network address and can share storage, so helper containers can add features an app lacks without changing its code. This is especially useful for making older apps behave like modern ones. The Pod is still one unit, so every helper affects whether the whole Pod is ready.

**Takeaways**
- Init containers run one after another and must succeed before the app starts, for example to write a config file in the format an old app expects.
- Adapter containers translate for the platform, such as relaying a log file to standard output or adding health and metrics endpoints.
- Ambassador containers handle outgoing connections, which is the idea behind service meshes.
- Keep one application per Pod. Combining separate apps means you can no longer update or scale them independently.
- A failing helper can block an update, so deployment checks must look at every container.

### 8. Running data-heavy apps with StatefulSets and Jobs
Clustered databases expect stable names, ordered startup and private storage, which ordinary controllers do not offer. StatefulSets provide these, and Jobs and CronJobs handle backups and other work that runs to completion. The chapter builds a replicated Postgres setup and then asks honestly whether you should.

**Takeaways**
- StatefulSet Pods have predictable names, start in order and can each be reached through DNS.
- Volume claim templates give every Pod its own storage, and a replacement Pod gets the same storage back.
- A StatefulSet does not set up replication for you. That logic lives in init containers and scripts.
- Jobs may be restarted or overlap, so the work they do must be safe to repeat.
- In the cloud, use managed databases in production unless you have a very good reason not to. Containerized equivalents are fine for development and test.

### 9. Managing app releases with rollouts and rollbacks
Every change to a Deployment's Pod spec triggers a rollout, which brings up a new ReplicaSet while the old one shrinks. The chapter shows how to control the pace, inspect history and go back. Since updates are the leading cause of downtime, this is worth practicing.

**Takeaways**
- Changing only the replica count does not cause a rollout; changing the Pod spec does.
- `maxSurge` and `maxUnavailable` balance speed against capacity. Adding new Pods before removing old ones is the cautious choice.
- A failed rollout stalls but does not roll back by itself.
- Label Pods with a version number or commit ID, because the built-in rollout history says very little.
- During a rolling update, old and new versions run side by side. If your app cannot cope with that, consider blue-green.

### 10. Packaging and managing apps with Helm
Kubernetes has no built-in notion of an "application", just many separate resources. Helm fills the gap by packaging templated manifests into a chart that can be configured, shared, installed and upgraded as a unit. The price is that your manifests are no longer plain Kubernetes YAML.

**Takeaways**
- A chart contains templates, default values and metadata. Each installation is a named release with its own settings.
- Templating resource names lets you run several releases of the same app side by side, for instance to try a new version.
- Charts can depend on other charts, and dependencies can be switched on or off per environment.
- An upgrade resets any setting you do not supply again unless you tell Helm to reuse the previous values.
- Helm fits best with many services, automated deployment or several similar environments. A small team with simple manifests may not need it.

### 11. App development: developer workflows and CI/CD
Kubernetes changes both how developers work locally and how code reaches test and production. The chapter compares two extremes: containers everywhere, including on developer machines, and a platform-style setup where developers just push code and a pipeline does the rest. Most organizations end up somewhere in between.

**Takeaways**
- The container-first approach keeps development close to production but asks everyone to learn Docker and Kubernetes.
- The platform approach leaves developers' habits alone but moves complexity into a custom build pipeline. In the book's example its image was about 1 GB, against 95 MB with a hand-written Dockerfile.
- Reusing an image tag does not trigger an update, because Kubernetes compares names, not contents.
- Namespaces divide one cluster by team, product or environment. Contexts set which cluster and namespace kubectl talks to.
- Private images need registry credentials stored in a special type of Secret.

---

## Part 3 (week 3): Preparing for production

### 12. Empowering self-healing apps
Kubernetes can tell whether a container is running, but not whether the app inside is working. Health probes supply that information, and resource limits stop one app from harming its neighbors. Together with safer Helm upgrades, they let apps recover from many everyday failures alone.

**Takeaways**
- A failed readiness probe removes a Pod from its Service. A failed liveness probe restarts its container.
- Make liveness probes less sensitive than readiness probes, since a restart is more disruptive. Badly tuned probes can take every Pod offline.
- Do not go to production without resource limits. Exceeding a memory limit gets the container replaced; exceeding a CPU limit only slows it down.
- Resource quotas cap the total a namespace can use.
- Helm's atomic upgrades roll back automatically on failure, and jobs before or after an upgrade can check that it is safe.

### 13. Centralizing logs with Fluentd and Elasticsearch
Kubernetes stores container output as files on each node and does little else. To make logs useful at scale, a collector on every node reads those files, adds details such as Pod and namespace, and forwards them to a central, searchable store. The chapter uses Fluent Bit (Fluentd's lightweight relative), Elasticsearch and Kibana.

**Takeaways**
- Apps should write logs to standard output. Those that write to files need a logging sidecar.
- The collector runs as a DaemonSet and should also gather logs from the cluster's own components.
- Parsing plain text into fields makes precise searches possible, for example by severity or HTTP status.
- Filtering in the pipeline saves storage and can be changed without touching the apps.
- Logging straight from app code is simpler but ties you to one storage system. The standard collector model ages better.

### 14. Monitoring applications and Kubernetes with Prometheus
Monitoring tells you something is wrong; logs help you find out why. Prometheus asks the Kubernetes API which Pods exist and regularly collects metrics from each one, and Grafana turns the results into dashboards. New apps are picked up automatically if they follow your conventions.

**Takeaways**
- Metrics are collected from every Pod directly, not through a Service, because each instance has its own values.
- Client libraries add metrics to your own code. For third-party software, exporters run as sidecars and translate existing metrics.
- cAdvisor reports on containers and kube-state-metrics reports on Kubernetes objects. Prometheus needs both for a view of the cluster.
- Start with latency, traffic, errors and saturation, then add measures that reflect what users experience.
- Expect to invest development time: useful dashboards depend on metrics you add yourself.

### 15. Managing incoming traffic with Ingress
Giving every web app its own public address quickly becomes unmanageable. With Ingress, one reverse proxy receives all web traffic and routes it by domain and path to internal Services. The routing rules are standard Kubernetes objects, but the proxy that carries them out is your choice; the chapter compares Nginx and Traefik.

**Takeaways**
- Two parts work together: Ingress objects hold the rules, and an ingress controller acts on them.
- Ingress handles only HTTP and HTTPS.
- It is a good place to centralize HTTPS certificates and other shared concerns; extras such as caching depend on the controller.
- Advanced features rely on annotations specific to each controller, so switching later is a migration project. Pick one and stay with it.
- *Since publication:* the community Ingress NGINX controller used here was [retired in March 2026](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/), and Kubernetes recommends the Gateway API instead. See chapter 13 of the *Kubernetes in Action 2e* extracts.

### 16. Securing applications with policies, contexts, and admission control
By default, any Pod can reach any other, containers often run as root, and Pods receive a token for the Kubernetes API. The chapter closes these gaps one at a time, aiming to ensure that an attacker who breaks into one container cannot get any further.

**Takeaways**
- Network policies act as firewall rules between Pods, but only if your cluster's network plugin enforces them. Otherwise they are accepted and silently ignored, so test them.
- Security contexts can run containers as a non-root user, make the filesystem read-only and remove Linux capabilities. Not every app tolerates every restriction.
- Admission control checks objects before they are created. Custom webhooks can block or modify them, but their logic is hidden from users.
- Open Policy Agent Gatekeeper keeps the rules visible as Kubernetes objects and needs no custom server.
- Work in stages: security contexts, network policies, admission control, then access control, image scanning and run-time monitoring.

---

## Part 4 (week 4): Pure and applied Kubernetes

### 17. Securing resources with role-based access control
Role-based access control (RBAC) decides who can do what through the Kubernetes API. Permissions are grouped into roles, and bindings grant those roles to users, groups or apps. The model is simple; keeping track of the result is the hard part.

**Takeaways**
- Everyone starts with no permissions, and permissions only add up. There is no way to write a "deny" rule.
- Roles apply within one namespace, and cluster roles can apply everywhere.
- Kubernetes does not manage human users. It trusts an external system for names and groups, usually through OpenID Connect.
- Only apps that call the Kubernetes API need a service account with permissions. Give each its own, with the minimum it needs.
- Being able to read Secrets across the cluster can lead to admin access. Plugins such as who-can help you audit permissions.

### 18. Deploying Kubernetes: multinode and multiarchitecture clusters
This chapter opens up the cluster and builds one from virtual machines using kubeadm: a control plane node, Linux workers and a Windows worker. The aim is understanding, and the experience shows why most teams are better off with a managed service.

**Takeaways**
- The control plane holds the API server, scheduler, controllers and the etcd database. Every node runs a kubelet, a network proxy and a container runtime.
- For high availability, run an odd number of control plane nodes, such as three.
- If the control plane fails, running apps continue, but they no longer heal and you cannot manage them.
- One cluster can mix Linux, Windows, Intel and Arm nodes. Images must match the node, so tell Kubernetes which one each Pod needs.
- Older apps can move to Kubernetes as they are and be modernized later.

### 19. Controlling workload placement and automatic scaling
The scheduler first rules out unsuitable nodes, then ranks the rest. You can guide it with rules in your Pod specs, let Kubernetes change replica counts according to load, and decide what gives way when a node runs out of resources. These features affect each other, so introduce them with care.

**Takeaways**
- Taints keep Pods off a node unless they explicitly tolerate it. Affinity attracts Pods to nodes or to other Pods, and anti-affinity keeps them apart.
- Required rules are absolute: if no node qualifies, the Pod waits forever. Use preferred rules where you can.
- Autoscaling needs a source of metrics and resource requests in the Pod spec. CPU-based scaling is the easy starting point.
- A node short of memory or disk evicts Pods, considering their usage compared with what they requested and their priority.
- Frequent evictions mean something is badly sized. Investigate quickly, since Pods can get stuck in a cycle of eviction and replacement.

### 20. Extending Kubernetes with custom resources and Operators
Kubernetes is at heart a database, an API and a set of controllers, and you can add your own object types and controllers to it. Operators build on this to automate the full life of a complex application, such as deploying, backing up and upgrading a database.

**Takeaways**
- A custom resource definition adds a new object type that kubectl and access rules handle like any other. Deleting the definition deletes all its objects.
- A custom resource only stores data. A custom controller is what makes something happen.
- A good Operator lets you use another team's production experience. Check that the project is mature and active, because you will depend on it.
- Build your own only for complex operations or a component many projects share. For simple apps it is overkill.
- Start small, build on standard Kubernetes objects, and design around cases you have already handled by hand.

### 21. Running serverless functions in Kubernetes
Serverless here means going from source code to a running Pod without writing Dockerfiles or YAML. The chapter uses Kubeless to add an API, an audit log and scheduled cleanup to an existing app, then uses the Serverless project to hide which platform is underneath.

**Takeaways**
- Functions can be triggered by HTTP requests, queue messages or a schedule, and the code does not need to know which.
- They are a good way to add features to an existing app without changing it, particularly in event-driven systems.
- Functions run as ordinary Pods, so your existing monitoring, logging and security still apply.
- You still own the servers and their capacity, so this is a compromise compared with a cloud service.
- *Since publication:* Kubeless has been [archived](https://github.com/vmware-archive/kubeless/releases). Read this chapter for the concepts and look at a maintained platform such as Knative, which the author names as the other main option.

### 22. Never the end
The closing chapter points to what the book left out, how to choose a Kubernetes platform and how to follow the project. Its most practical message is to be realistic about the effort of running Kubernetes yourself.

**Takeaways**
- Topics to explore next include Kustomize, GitOps with Argo CD, Pod disruption budgets, quality-of-service classes and the Prometheus Operator.
- Choose a certified platform. In the cloud, expect integrated load balancers, storage classes, secret storage, cluster autoscaling and authentication.
- Running your own cluster is likely to become a full-time job for the people doing it.
- Read the release notes before upgrading, since old API versions are eventually removed.

---

## Themes across the book

- **Describe, don't command.** Keep the full application in version-controlled YAML, and avoid quick commands that leave the cluster out of step with it.
- **Loose coupling through labels.** Deployments, Services, network policies and scheduling rules all find Pods by label, which is powerful and a common source of mistakes.
- **Defaults are not production-ready.** Health probes, resource limits, network restrictions and non-root users all have to be added deliberately.
- **Every feature has a cost.** The author regularly asks whether you need databases in the cluster, Helm, Operators or your own cluster at all.

*Version note: the author's lab used Kubernetes 1.18, so check API versions and tool choices before copying examples.*
