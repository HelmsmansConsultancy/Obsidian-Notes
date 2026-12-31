# Learn Kubernetes in a Month of Lunches — Level 1 extract (TL;DR)

*Elton Stoneman, Manning, 2021. Personal study notes: one to three sentences per chapter, written in my own words.*

**The book in one line:** a hands-on course for people who know containers but not Kubernetes, going from a first Pod to production concerns and extending the platform, with guided exercises throughout and a lab in nearly every chapter.

## Part 1 (week 1): Fast track to Kubernetes

1. **Before you begin.** What Kubernetes does (you describe your app in YAML and the cluster keeps it running), who the book is for, and how to set up a single-node lab cluster on your laptop or in the cloud.
2. **Running containers in Kubernetes with Pods and Deployments.** Containers run inside Pods, and you normally let a controller such as a Deployment manage the Pods. Delete a managed Pod and it is replaced; to really remove it, delete the controller.
3. **Connecting Pods over the network with Services.** Pod IP addresses change whenever Pods are replaced, so Services provide a stable DNS name and address. Different Service types cover traffic between Pods, into the cluster and out to external systems; most of the time you need a simple ClusterIP.
4. **Configuring applications with ConfigMaps and Secrets.** Keep settings outside the image so the same image runs in every environment. ConfigMaps hold ordinary settings and Secrets hold sensitive ones, and Pods read both as environment variables or files.
5. **Storing data with volumes, mounts, and claims.** Data written inside a container is lost when it is replaced, and data on one node is out of reach from another. Apps therefore request cluster-wide storage through PersistentVolumeClaims and storage classes. Being able to run a database in Kubernetes does not mean you should.
6. **Scaling applications across multiple Pods with controllers.** Scaling means running more copies of a Pod. Deployments do this through ReplicaSets, while DaemonSets run one copy on each node; ownership links between objects decide what gets cleaned up together.

## Part 2 (week 2): Kubernetes in the real world

7. **Extending applications with multicontainer Pods.** Helper containers share a Pod's network and can share its storage, so they can prepare the environment (init), standardize logs and health output (adapter) or manage outgoing connections (ambassador) without changing the app. Each helper is also one more thing that can stop the Pod from becoming ready.
8. **Running data-heavy apps with StatefulSets and Jobs.** StatefulSets give Pods fixed names, an ordered startup and their own storage, which clustered databases need. Jobs and CronJobs handle one-off and scheduled work such as backups. In the cloud, the author would default to managed services for production data.
9. **Managing app releases with rollouts and rollbacks.** Updates are the biggest cause of downtime, so learn to tune rolling updates, pause them and roll back. Blue-green releases (two full versions, with the Service switching between them) are simpler but need more capacity.
10. **Packaging and managing apps with Helm.** Helm bundles an app's YAML into a versioned, configurable chart that you can install, upgrade and roll back as one unit. It is useful but invasive: once manifests are templated, the whole team has to work that way.
11. **App development: developer workflows and CI/CD.** Compares a workflow where developers use Docker and Kubernetes directly with a platform-style one that hides containers behind a build pipeline. The choice is as much about team culture as technology. Namespaces and contexts keep work separated on shared clusters.

## Part 3 (week 3): Preparing for production

12. **Empowering self-healing apps.** Readiness probes take unhealthy Pods out of traffic, liveness probes restart them, and resource limits stop one app from starving the rest. Helm can add safety checks to upgrades. Self-healing covers temporary faults, not bad configuration or fatal bugs.
13. **Centralizing logs with Fluentd and Elasticsearch.** Kubernetes only stores container logs as files on each node, so you add a collector (the chapter uses Fluent Bit, Fluentd's lightweight sibling) that parses, filters and forwards them to Elasticsearch, where you search them with Kibana.
14. **Monitoring applications and Kubernetes with Prometheus.** Prometheus finds Pods automatically and collects their metrics, and Grafana shows them on dashboards. Apps can publish their own metrics or use an exporter. Start with latency, traffic, errors and saturation, then measure what users actually experience.
15. **Managing incoming traffic with Ingress.** One entry point routes traffic to many apps by domain and path, and handles HTTPS centrally. Advanced features depend on controller-specific annotations that are not portable, so choose one ingress controller and stick with it.
16. **Securing applications with policies, contexts, and admission control.** Kubernetes security features are mostly off until you turn them on. Adopt them in stages: security contexts to limit what containers can do, network policies to limit who can talk to whom, then admission control (webhooks or Open Policy Agent) to enforce your rules.

## Part 4 (week 4): Pure and applied Kubernetes

17. **Securing resources with role-based access control.** Permissions are defined in roles and granted to users, groups or service accounts through bindings. Start from the built-in roles applied to groups, guard cluster-admin closely, and give each app that uses the Kubernetes API its own minimal service account.
18. **Deploying Kubernetes: multinode and multiarchitecture clusters.** Builds a real cluster with a control plane, Linux nodes and a Windows node to show how the parts fit together. It is a great way to learn, but the author does not recommend it for production.
19. **Controlling workload placement and automatic scaling.** Steer Pods to suitable nodes, or together or apart, with affinity rules; add and remove replicas automatically based on load; and use resource requests and priorities to influence which Pods are evicted when a node runs short.
20. **Extending Kubernetes with custom resources and Operators.** You can add your own object types and controllers, and Operators use these to automate installing and running complex apps. They take real work to build and maintain, so first make sure you need one, and vet third-party Operators carefully.
21. **Running serverless functions in Kubernetes.** Platforms such as Kubeless let you deploy just your code and trigger it by HTTP, messages or a schedule. You don't get the hands-off operations of a cloud service, but functions are managed like everything else in your cluster.
22. **Never the end.** Further reading for each chapter, advice on choosing a Kubernetes platform (running your own cluster is likely to become a full-time job), and how the project and its community work.

The appendixes are four chapters from the author's *Learn Docker in a Month of Lunches*: building images, monitoring, configuration and logging.

## Good to know

- **The book dates from early 2021** (the author's lab used Kubernetes 1.18). The core ideas still hold, but check tool choices and versions before copying the examples.
- **Two tools have since been discontinued** (my note, not from the book): the community [Ingress NGINX controller](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) used in chapter 15 was retired in March 2026, and [Kubeless](https://github.com/vmware-archive/kubeless/releases) from chapter 21 is archived.
- **Compared with *Kubernetes in Action, 2nd edition*** (also in this project): this book is broader on everyday tooling (Helm, CI/CD, logging, monitoring, access control), while that one goes deeper into the core objects and covers the Gateway API, the newer alternative to Ingress.
