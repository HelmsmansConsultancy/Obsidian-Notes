# Learn Kubernetes in a Month of Lunches: Level 3 extract (key concepts)

*Elton Stoneman, Manning, 2021. Personal study notes, written in my own words: bullet notes per section with definitions, frameworks, diagrams described in words and short illustrative snippets. The snippets are minimal generic examples, not the book's listings. The try-it-now exercises and labs are skipped.*

*Version note: the book was written around Kubernetes 1.18. The snippets here use current API versions, and lines marked **Since publication** are my additions.*

---

# Part 1 (week 1): Fast track to Kubernetes

## 1. Before you begin

### 1.1 Understanding Kubernetes
- **Two core ideas:** the **cluster**, a set of servers (nodes) that each run containers, and the **API**, which you use to describe your applications. You send descriptions to the API and Kubernetes runs them on the nodes.
- **Desired state:** you write YAML that says what the app should look like. Kubernetes compares that with what is running and corrects any difference, including after a crash or a lost node.
- **Application manifest:** the YAML that describes an app. It is made up of **resources**, such as Deployments, Services, ConfigMaps, Secrets and volumes.
- **Portability:** the API is the same on a laptop, in a data center and on every major cloud, so one manifest can be used everywhere.

### 1.2 Is this book for you?
- Assumes you know what containers and images are, but nothing about Kubernetes.
- Little coverage of cluster administration. For certification (CKAD for developers, CKA for administrators) you will need more than this book.

### 1.3 Creating your lab environment
- **Options:** Docker Desktop (easiest on Windows and Mac), K3s (light, for Linux), or a small managed cluster in Azure or AWS. One node is enough.
- **kubectl** is the command-line tool for any cluster, local or remote. `kubectl get nodes` is the first check that everything works.

---

## 2. Running containers in Kubernetes with Pods and Deployments

### 2.1 How Kubernetes runs and manages containers
- **Pod:** a wrapper around one or more containers, and the smallest unit Kubernetes manages. Each Pod gets its own IP address and lives on a single node for its whole life.
- **Who does what, described as a diagram:** Kubernetes manages the Pod. The node the Pod is assigned to manages the containers, by talking to a **container runtime** (Docker, containerd or another) through a standard interface called the **CRI** (Container Runtime Interface).
- **First level of self-healing:** if a container disappears, the node creates a replacement inside the same Pod.
- **Useful output options:** `-o wide` for more columns, `-o custom-columns=...` or `-o jsonpath=...` to pick exact fields for scripts, and `describe` for a readable overview.
- **Port forwarding** sends traffic from your machine to a Pod. It is a debugging tool, not a way to publish an app.
  ```bash
  kubectl run web --image=nginx
  kubectl port-forward pod/web 8080:80
  ```
- **Since publication:** Kubernetes 1.24 removed its built-in Docker support, so most clusters now use containerd or CRI-O. Images built with Docker still work.

### 2.2 Running Pods with controllers
- **Why not bare Pods:** if the node fails, the Pod is gone and nothing replaces it.
- **Controller:** a resource that manages other resources by repeatedly comparing desired state with actual state. The **Deployment** is the main one for Pods.
- **Labels and selectors:** labels are key-value tags on any object. A controller finds "its" Pods by label selector and keeps no list of them.
  - Change a Pod's label and the Deployment no longer sees it, so it starts a replacement. This is a handy debugging trick: the odd Pod stays available for inspection while the app returns to full strength.
  - Change the label back and the Deployment has one Pod too many, so it deletes one.

### 2.3 Defining Deployments in application manifests
- **Imperative vs declarative:** `kubectl run` and `create` tell Kubernetes what to do. `kubectl apply` tells it what the result should be, and running it again with the same file changes nothing.
- **Anatomy of a manifest:** `apiVersion`, `kind`, `metadata` (name and labels) and `spec`. A Deployment's spec contains a complete Pod spec under `template`.
  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata: { name: shop-web }
  spec:
    replicas: 2
    selector:
      matchLabels: { app: shop-web }
    template:
      metadata:
        labels: { app: shop-web }     # must match the selector
      spec:
        containers:
          - name: web
            image: example/shop-web:1.4
  ```
- YAML is preferred over JSON because it allows comments and several resources in one file, separated by `---`. `kubectl apply -f` also accepts a folder or a URL.

### 2.4 Working with applications in Pods
- `kubectl exec -it <pod> -- sh` opens a shell, for checking configuration, DNS and connectivity from the inside.
- `kubectl logs --tail=20 -l app=shop-web` reads logs from all Pods with a label.
- `kubectl cp` copies files in either direction.
- Many commands accept `deploy/<name>` instead of a Pod name, which avoids looking up generated names.

### 2.5 Understanding Kubernetes resource management
- Deleting a Pod that has a controller just triggers a replacement. **Delete the owner** and its Pods go too.
- `kubectl delete` does not ask for confirmation. `kubectl delete pods --all` does exactly that.

---

## 3. Connecting Pods over the network with Services

### 3.1 How Kubernetes routes network traffic
- All Pods share one flat virtual network across nodes, so any Pod can reach any other by IP. Those IPs change whenever a Pod is replaced.
- **Service:** a stable name and IP address in front of zero or more Pods, chosen by label selector. The cluster's DNS server maps the Service name to its IP.
- Services carry TCP and UDP. **`ping` to a Service fails** even when it works, because ping uses ICMP. Test with a real request.

### 3.2 Routing traffic between Pods
- **ClusterIP** is the default type: an address that only works inside the cluster.
  ```yaml
  apiVersion: v1
  kind: Service
  metadata: { name: orders-api }     # also the DNS name
  spec:
    type: ClusterIP
    selector: { app: orders-api }
    ports:
      - port: 80                     # where the Service listens
        targetPort: 8080             # where the container listens
  ```
- Because callers only know the Service name, an API Pod can be replaced without its clients noticing.

### 3.3 Routing external traffic to Pods
- **LoadBalancer:** accepts traffic from outside and sends it to a matching Pod on any node. It also gets a ClusterIP for internal callers.
  - In the cloud, each one creates a real load balancer with its own public address.
  - On a laptop, they all share `localhost` or the machine's address, so each needs a different port.
- **NodePort:** every node listens on a fixed high port. It needs no load balancer but is less flexible, and distributions vary in how well they support it. The author prefers LoadBalancer everywhere, so that manifests stay the same.

### 3.4 Routing traffic outside Kubernetes
- **ExternalName Service:** a local alias for an external domain name (a DNS CNAME). Useful when an app has a hard-coded server name.
  - Works well for databases and other TCP services. HTTP calls often fail, because the `Host` header carries the local name.
- **Service without a selector:** you list the target IP addresses yourself in a separate endpoints object, for systems that have an address but no domain name. The book groups this under "headless" Services.
  - Kubernetes does not check that the addresses work.
- **Since publication:** the `Endpoints` object is being replaced by `EndpointSlice`.

### 3.5 Understanding Kubernetes Service resolution
- **The path of a request, described as a diagram:** the Pod asks the cluster DNS server for the Service name and gets the ClusterIP. When it sends traffic to that address, the **kube-proxy** on its node redirects it to the IP of a real Pod from the Service's endpoint list.
- The ClusterIP is virtual and never changes, which is why clients can safely cache it. The endpoint list is kept current as Pods come and go.
- **Full names:** `<service>.<namespace>.svc.cluster.local`. The short name works inside the same namespace; use `<service>.<namespace>` to reach another one.
- Deleting a Deployment does not delete its Services, so remove those explicitly. Be careful with `delete svc --all`, which also hits the built-in `kubernetes` Service.

---

## 4. Configuring applications with ConfigMaps and Secrets

### 4.1 How Kubernetes supplies configuration to apps
- **Goal:** one image for every environment, with only the settings different.
- **Simplest form:** `env` entries in the Pod spec. They cannot change while the Pod runs, so changing one means replacing the Pod.
- **ConfigMap:** an object that holds non-sensitive data, either key-value pairs or whole files. Many Pods can share one, and a Pod can use several. Pods can only read it.
- A ConfigMap must exist before a Pod that refers to it can start.

### 4.2 Storing and using configuration files in ConfigMaps
- **Loading as environment variables:** one key with `valueFrom.configMapKeyRef`, or everything with `envFrom`.
- **Precedence:** a value set directly under `env` beats the same key from `envFrom`, and both beat what is in the image. That makes `env` a quick override when troubleshooting.
- **Recommended layering:**
  1. Safe defaults inside the image.
  2. Environment-specific settings in a file from a ConfigMap.
  3. Individual tweaks as environment variables.
- Writing the file contents inside ConfigMap YAML means everything can be deployed with `apply`. Creating ConfigMaps straight from files needs a separate `create` step.

### 4.3 Surfacing configuration data from ConfigMaps
- **As files:** a **volume** in the Pod spec points at the ConfigMap, and a **volume mount** places it at a path in the container. Every key becomes a file.
  ```yaml
  spec:
    containers:
      - name: web
        image: example/shop-web:1.4
        volumeMounts:
          - { name: config, mountPath: /app/config, readOnly: true }
    volumes:
      - name: config
        configMap:
          name: shop-config
          items:                       # optional: only these keys
            - { key: app.json, path: app.json }
  ```
- **Live updates:** changes to the ConfigMap reach mounted files within a couple of minutes. Whether they take effect depends on the app rereading its files.
- **Common trap:** a mount hides everything the image had in that directory. Mounting config over the application folder removes the application.
  - The symptom is confusing: the new Pod goes into `CrashLoopBackOff` while the old one keeps serving, so the app looks fine but is not running your latest manifest.

### 4.4 Configuring sensitive data with Secrets
- Secrets work like ConfigMaps, with extra care around exposure: they are sent only to nodes that need them, held in memory there, and hidden in `describe` output. Encryption at rest is available.
- **Base64 is not encryption.** Anyone allowed to read the Secret object can read the value, and inside the container it is plain text.
- `stringData` lets you write plain text in YAML, and Kubernetes encodes it. `apply` also saves the original in an annotation, so the plain text is visible there as well.
- **Prefer files over environment variables:** any process in the container can read its environment, and some frameworks log it when they crash. Files can have strict permissions.
  ```yaml
  volumes:
    - name: db-secret
      secret:
        secretName: orders-db
        defaultMode: 0400            # readable by the owner only
  ```
- Many official images accept a variable ending in `_FILE` that points to such a file.

### 4.5 Managing app configuration in Kubernetes
- **Question 1: do you need live updates?**
  - Yes: use mounted files and update the same object.
  - No: create a new object with a version in its name for each change. This gives you history and rollback, but always replaces Pods.
- **Question 2: who manages sensitive values?**
  - Automated: YAML templates with placeholders that the pipeline fills from a secure store.
  - Separate team: that team creates the Secrets ahead of the deployment.

---

## 5. Storing data with volumes, mounts, and claims

### 5.1 How Kubernetes builds the container filesystem
- A container sees one filesystem, assembled from the read-only image layers, a writable layer and any volume mounts.
- **How long does data live?**

  | Where it is written | Survives container restart | Survives Pod replacement | Survives a move to another node |
  |---|---|---|---|
  | Writable layer | no | no | no |
  | `emptyDir` | yes | no | no |
  | `hostPath` | yes | only on the same node | no |
  | PersistentVolume on shared storage | yes | yes | yes |

- **emptyDir:** starts empty and belongs to the Pod. Good for scratch files and caches.

### 5.2 Storing data on a node with volumes and mounts
- **hostPath:** maps a directory on the node into the Pod. Fine for temporary state, but a replacement Pod on another node will not find the data.
- **Security risk:** nothing stops a Pod from mounting the node's entire disk, and a container running as root then has full access to it.
- If you must use it, limit exposure with `subPath` on the mount, so the container sees only the directories it needs.

### 5.3 Storing clusterwide data with persistent volumes and claims
- **PersistentVolume (PV):** a piece of storage known to the cluster, with a size, access modes and details of the real storage system (NFS, a cloud disk and so on). Usually the platform team's concern.
- **PersistentVolumeClaim (PVC):** an app's request for storage. Pods refer to the claim and never to the volume, so the app spec does not depend on the storage technology.
- **Static provisioning:** an administrator creates PVs, and Kubernetes binds each claim to one that fits. With no match, the claim stays `Pending`, and so does any Pod using it.
- **Access modes:** `ReadWriteOnce`, `ReadOnlyMany` and `ReadWriteMany`. The book describes the first as usable by one Pod; strictly, it limits the volume to one *node*, and the later `ReadWriteOncePod` mode covers a single Pod.

### 5.4 Dynamic volume provisioning and storage classes
- **Dynamic provisioning:** you create only the claim, and the cluster creates a matching volume.
  ```yaml
  apiVersion: v1
  kind: PersistentVolumeClaim
  metadata: { name: orders-data }
  spec:
    accessModes: [ReadWriteOnce]
    storageClassName: fast           # leave out to use the default class
    resources:
      requests: { storage: 5Gi }
  ```
- **A StorageClass has three key settings:**
  - `provisioner`: the component that creates the storage.
  - `reclaimPolicy`: `Delete` or `Retain` the volume when the claim is deleted.
  - `volumeBindingMode`: create the volume right away, or wait until a Pod uses the claim.
- Pointing a Pod at a new claim gives it an empty volume. The old data still exists but has to be migrated.

### 5.5 Understanding storage choices in Kubernetes
- Retained volumes and fast storage classes cost money, even after the app is deleted.
- **Should databases run in Kubernetes?** It is possible, but storage is only part of the job. Backups, snapshots and recovery remain yours, while a managed cloud database includes them.

---

## 6. Scaling applications across multiple Pods with controllers

### 6.1 How Kubernetes runs apps at scale
- **Hierarchy, described as a diagram:** Deployment → ReplicaSet → Pods → containers. Each level manages the next.
- **ReplicaSet:** keeps a given number of identical Pods running, using a control loop that counts Pods and adds or removes some.
- **Load balancing is automatic:** every Service, internal or external, spreads requests across all matching Pods.
- New Pods on a new node must pull the image first, so small images scale faster.

### 6.2 Scaling for load with Deployments and ReplicaSets
- Change `replicas` and the current ReplicaSet is resized. Change the Pod spec and a **new ReplicaSet** is created while the old one shrinks to zero. The empty one is kept for rollback.
- **Pod template hash:** ReplicaSet and Pod names include a hash of the Pod spec. Returning to an earlier spec gives the same hash, so the old ReplicaSet is reused.
- `kubectl scale` is a quick fix only. The next `apply` resets the count to whatever the YAML says.
- **Scaling apps that store data:**
  - `emptyDir`: each replica has its own copy, so a cache may hit on one Pod and miss on another.
  - Shared volume: works only if the app tolerates several writers. Most do not.

### 6.3 Scaling for high availability with DaemonSets
- **DaemonSet:** one Pod on every node, or on nodes matching a `nodeSelector`. New nodes get their Pod automatically.
- **Use for** log and metrics collectors, and for proxies where you want one on each entry node.
- **Replacing a Deployment with a DaemonSet safely:** create the new controller first and then delete the old one. Both match the Service in the meantime, so there is no gap.
- **Keeping Pods when deleting a controller:** `kubectl delete ds proxy --cascade=orphan` (`--cascade=false` in the book's version). A new controller with the same selector adopts them.

### 6.4 Understanding object ownership in Kubernetes
- Each managed object records its owner in its metadata. When an owner is deleted, a garbage collector removes what it owned.
- Ownership covers controllers and their Pods. There is no such link between a Deployment and its Service or ConfigMap. Shared labels are how you manage those as a group.

---

# Part 2 (week 2): Kubernetes in the real world

## 7. Extending applications with multicontainer Pods

### 7.1 How containers communicate in a Pod
- **Shared:** the network (one IP address, so containers talk over `localhost` and must use different ports) and any volumes that both mount.
- **Not shared:** processes, environment variables and the rest of the filesystem.
- Each container chooses its own mounts, so one can have write access while another is read-only.
- With several containers, commands such as `logs` need `-c <container>`.
- **A Pod is not a small virtual machine.** Do not put the web app and its API in one Pod, or you can no longer update and scale them separately.

### 7.2 Setting up applications with init containers
- **Init containers** run before the app, one at a time in the order listed. Each must succeed before the next starts.
- **Typical uses:** clone a repository, wait for a dependency, or build a config file.
- **Pattern for older apps:** store settings the modern way, then translate them.
  ```yaml
  spec:
    initContainers:
      - name: build-config
        image: example/config-tools
        command: ["sh", "-c", "merge-config /in/*.json > /out/app.conf"]
        volumeMounts:
          - { name: settings, mountPath: /in }
          - { name: merged, mountPath: /out }
    containers:
      - name: app
        image: example/legacy-app
        volumeMounts:
          - { name: merged, mountPath: /etc/legacy }
    volumes:
      - name: settings
        configMap: { name: legacy-settings }
      - name: merged
        emptyDir: {}
  ```
- The init image can hold tools you do not want in the running app.

### 7.3 Applying consistency with adapter containers
- **Sidecar:** any helper container that runs alongside the app. An **adapter** is a sidecar that makes the app behave the way the platform expects.
- **Examples:**
  - Follow a log file with `tail -f` and print it to standard output, so `kubectl logs` works.
  - Offer a health endpoint for an app that has none.
  - Publish metrics in a standard format.
- **Costs:** slower startup and shutdown, plus extra memory and CPU for every replica.

### 7.4 Abstracting connections with ambassador containers
- **Ambassador:** a proxy sidecar for outgoing traffic. The app calls `localhost`, and the ambassador decides where the call really goes.
- It can add an allow list, retries, encryption or logging. A database ambassador can send writes to the primary and reads to replicas.
- **Service meshes** such as Linkerd and Istio apply this idea across the cluster.

### 7.5 Understanding the Pod environment
- The Pod is ready only when all its containers are ready, so every helper is another possible point of failure.
- If an init container fails during an update, the new Pod never starts and the old version keeps running. Your deployment checks should detect that.
- Restarting a Pod runs its init containers again, so they must be safe to repeat.
- **Sharing processes:** `shareProcessNamespace: true` lets containers see each other's processes. This helps monitoring tools but weakens isolation.
- **Since publication:** Kubernetes now has [native sidecars](https://kubernetes.io/docs/concepts/workloads/Pods/sidecar-containers/), which are init containers with `restartPolicy: Always`. They start before the app and stop after it.

---

## 8. Running data-heavy apps with StatefulSets and Jobs

### 8.1 How Kubernetes models stability with StatefulSets
- **StatefulSet:** a controller for Pods that need a fixed identity.

  | | Deployment | StatefulSet |
  |---|---|---|
  | Pod names | random suffix | `db-0`, `db-1`, `db-2` |
  | Start order | all at once | 0 first, then 1, and so on |
  | Scale down | any Pod | highest number first |
  | DNS per Pod | no | yes |
  | Storage | shared, if any | one volume per Pod |

- A deleted Pod comes back with the same name. Order matters for creation and scaling, not for replacing a missing Pod.
- **Main use:** clustered software with a primary and secondaries, where everyone needs to know which Pod is the primary.

### 8.2 Bootstrapping Pods with init containers in StatefulSets
- **Startup logic, described as a flow:** Am I Pod 0? If so, set up as primary. If not, wait until the primary responds, copy its data and start as a secondary. All Pods run the same scripts and choose their role by name.
- **Headless Service:** a Service with `clusterIP: None`. Looking up its name returns the IPs of all Pods, and each Pod also gets its own name, such as `db-0.db`.
- Kubernetes provides the order and the names. Actual replication is up to you and specific to the software.

### 8.3 Requesting storage with volume claim templates
- `volumeClaimTemplates` creates a separate claim for each Pod. A replacement `db-0` is attached to the same claim as before.
  ```yaml
  apiVersion: apps/v1
  kind: StatefulSet
  metadata: { name: db }
  spec:
    serviceName: db                  # the headless Service
    replicas: 3
    selector: { matchLabels: { app: db } }
    template:
      metadata: { labels: { app: db } }
      spec:
        containers:
          - name: db
            image: example/db:12
            volumeMounts: [{ name: data, mountPath: /var/lib/db }]
    volumeClaimTemplates:
      - metadata: { name: data }
        spec:
          accessModes: [ReadWriteOnce]
          resources: { requests: { storage: 10Gi } }
  ```
- An ordinary PVC in the Pod spec would be shared by all replicas, which is only right for read-only data.
- Most fields of an existing StatefulSet cannot be changed. Adding claim templates means deleting and recreating it, so plan ahead.

### 8.4 Running maintenance tasks with Jobs and CronJobs
- **Job:** runs a Pod until it finishes successfully. The process has to end by itself.
  - `restartPolicy` is required: `OnFailure` restarts the container in the same Pod, and `Never` creates a new Pod.
  - `completions` is how many successful runs you need, and `parallelism` is how many run at once.
  - Finished Jobs and Pods are kept so that you can read their logs.
- **CronJob:** creates Jobs on a schedule written in cron format.
  ```yaml
  apiVersion: batch/v1
  kind: CronJob
  metadata: { name: db-backup }
  spec:
    schedule: "30 2 * * *"           # every day at 02:30
    concurrencyPolicy: Forbid        # skip if the last run is still busy
    jobTemplate:
      spec:
        ttlSecondsAfterFinished: 86400
        template:
          spec:
            restartPolicy: Never
            containers:
              - { name: backup, image: example/db-tools, command: ["/backup.sh"] }
  ```
- A CronJob can be suspended without deleting it.
- **Design for repeats:** a Job may restart, move to another node or overlap with the previous run.
- **Since publication:** CronJob moved from `batch/v1beta1` (used in the book) to `batch/v1`, and automatic cleanup with `ttlSecondsAfterFinished` is now a standard feature.

### 8.5 Choosing your platform for stateful apps
- **In the cloud:** use managed databases for production. Run containerized versions in development and test, and swap with a Service definition.
- **In your own data center:** running data-heavy apps in the cluster can be worthwhile if you have already invested in Kubernetes, but do not underestimate the work.
- Before committing, test replication, restores and failures with realistic amounts of data.

---

## 9. Managing app releases with rollouts and rollbacks

### 9.1 How Kubernetes manages rollouts
- **Rollout:** the process of replacing one ReplicaSet with another. Only a change to the **Pod spec** starts one; scaling does not.
- **Commands:** `kubectl rollout status`, `history`, `pause`, `resume` and `undo`.
- `kubectl set image` triggers a rollout without editing YAML, but leaves your files out of date.

### 9.2 Updating Deployments with rollouts and rollbacks
- **Make history readable:** put a version or Git commit in the Pod's labels. Keep it out of the *selector*, which cannot be changed later.
- `kubectl rollout undo` goes back one revision, or to a specific one with `--to-revision`. Add `--dry-run` to check first, since revision numbers are easy to misread.
- Ten old ReplicaSets are kept by default.
- **Configuration changes:**
  - **Update the ConfigMap in place:** immediate effect if the app reloads, but no rollout and no rollback.
  - **Treat config as immutable:** a new object name for every version, so config changes are rolled out and back like code.
- Choose according to who owns configuration and how often it changes.
- **Since publication:** the `--record` flag used in the book is deprecated. The annotation `kubernetes.io/change-cause` serves the same purpose.

### 9.3 Configuring rolling updates for Deployments
- **Strategies:** `RollingUpdate` (the default) or `Recreate`, which stops everything before starting the new version. With Recreate, a broken release means a full outage, so use it only if two versions can never coexist.
- **The two pace settings:**
  - `maxUnavailable`: how many Pods may be missing during the update.
  - `maxSurge`: how many extra Pods may exist.
  - Both default to 25%, and they cannot both be zero.

  | Goal | maxSurge | maxUnavailable |
  |---|---|---|
  | Never lose capacity | 1 | 0 |
  | Never use extra resources | 0 | 1 |
  | Faster | higher | higher |

  ```yaml
  spec:
    minReadySeconds: 15              # must stay up this long to count
    progressDeadlineSeconds: 300
    strategy:
      type: RollingUpdate
      rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
  ```
- `minReadySeconds` defaults to 0. Setting it catches Pods that start and then crash.
- Passing `progressDeadlineSeconds` only marks the rollout as failed. **Nothing is rolled back automatically.**
- **CrashLoopBackOff:** the wait between restarts grows from 10 seconds, doubling up to 5 minutes.

### 9.4 Rolling updates in DaemonSets and StatefulSets
- Both also offer `OnDelete`: the update is applied to a Pod only once something deletes it. Useful when a Pod needs careful shutdown first.
- **DaemonSet:** removes the old Pod before starting the new one, so there is a short gap on each node. `maxUnavailable` sets how many nodes update at a time.
- **StatefulSet:** updates one Pod at a time from the highest number down, so the primary (Pod 0) goes last.
  - `partition: N` updates only Pods numbered N and above. Verify the secondaries, then lower it to finish.

### 9.5 Understanding release strategies
- Rolling updates require old and new versions to work side by side, and users may switch between them on refresh.
- **Blue-green:** run both versions as separate Deployments and change the Service's selector to switch.
  - Pros: instant switch and instant way back.
  - Cons: double the capacity, more manual steps and no rollout history.
- The author recommends rolling updates as the goal, with blue-green as a stepping stone.

---

## 10. Packaging and managing apps with Helm

### 10.1 What Helm adds to Kubernetes
- **Vocabulary:**
  - **Chart:** a package of templated Kubernetes manifests.
  - **Repository:** a server with an index of charts.
  - **Release:** one named installation of a chart. The same chart can be installed many times.
  - **Values:** the settings that fill in the templates.
- **Consumer workflow:**
  ```bash
  helm repo add acme https://charts.example.com
  helm repo update
  helm show values acme/shop --version 1.2.0
  helm install shop-test acme/shop --version 1.2.0 -f test-values.yaml
  ```
- Helm creates ordinary Kubernetes resources and connects the same way kubectl does. You still use kubectl for day-to-day work.
- An upgrade starts again from the chart's defaults, so supply your custom values every time.

### 10.2 Packaging your own apps with Helm
- **Chart structure:** `Chart.yaml` (name and version), `values.yaml` (defaults), `templates/` (manifests) and `charts/` (dependencies).
- **Templating:** `{{ .Values.x }}` reads a setting and `{{ .Release.Name }}` the release name. Functions, conditions and loops are available.
  ```yaml
  metadata:
    name: {{ .Release.Name }}-web
  spec:
    replicas: {{ .Values.replicaCount }}
  ```
- **Template resource names and selectors**, or a second release will clash with the first.
- Templated files are no longer valid for `kubectl apply`, so you either use Helm everywhere or maintain two sets of manifests.
- **Good habits:**
  - Check with `helm lint` and `--dry-run`.
  - Keep a values file per environment instead of long `--set` lists.
  - Always name the chart version, and increase it with every change (semantic versioning).
- ChartMuseum is one way to host a private repository.

### 10.3 Modeling dependencies in charts
- A parent chart lists **subcharts**, each with a version and an optional condition.
  ```yaml
  dependencies:
    - name: cache
      version: 0.3.0
      repository: https://charts.example.com
      condition: cache.enabled
  ```
- The parent sets subchart values under the subchart's name, for example `cache.replicaCount`.
- A subchart must work alone. If it is useful to only one app, include it in that app's chart instead.
- **Example use:** a simple database for development, a replicated one for test and none in production, where a managed service is used.
- Run `helm dependency build` before packaging.

### 10.4 Upgrading and rolling back Helm releases
- Install the new version as a **second release** with internal access only, and test it before upgrading the real one.
- `--reuse-values` carries over your current settings but **ignores defaults for settings that are new** in the chart, which can break the upgrade.
- `--atomic` waits for the upgrade to succeed and restores everything if any part fails.
- `helm history` and `helm rollback` work on the whole application, and `helm get values --revision N` shows what you would return to.
- **Since publication:** Helm 4 is out, and some flags changed (see [the Helm 4 overview](https://helm.sh/docs/overview/)).

### 10.5 Understanding where Helm fits in
- **Good fit:** many microservices, a separate team handling deployment, fully automated pipelines or several environments built from one chart.
- **Poor fit:** small apps where developers deploy plain manifests. Adopting Helm affects the whole team, and it is hard to reverse.

---

## 11. App development: developer workflows and CI/CD

### 11.1 The Docker developer workflow
- **Two loops:** the *inner loop* is coding and testing on your own machine. The *outer loop* is the pipeline that takes changes to test and production.
- In the container-first workflow, developers need only Docker: a Dockerfile builds the app, and Docker Compose or a local cluster runs it.
- **Stumbling blocks:**
  - `imagePullPolicy`: images tagged `:latest` are always pulled, others only if missing. With the wrong policy your local build is ignored.
  - Rebuilding an image under the same tag changes nothing in the cluster, because the Pod spec is the same. You have to delete the Pod or use a new tag.
  - Debugging and live code reload take extra effort.

### 11.2 The Kubernetes-as-a-Service developer workflow
- **Idea:** developers push code to Git, and the platform builds the image and deploys it. They never touch a container.
- **Building without Docker:**
  - **BuildKit** builds images as a service inside the cluster.
  - **Buildpacks** detect the language and create an image from source, with no Dockerfile.
- **Trade-off:** the complexity does not disappear. It moves into a pipeline that someone has to maintain, with parts of varying maturity.

### 11.3 Isolating workloads with contexts and namespaces
- **Namespace:** a named group of objects, like a virtual cluster. Names must be unique only within it, and deleting it deletes everything inside.
- **Use for** separating teams, products or environments, and as a boundary for quotas and permissions.
- **It does not isolate the network.** Pods can still call Services in other namespaces.
- Set it in `metadata.namespace` or with `-n`. `-A` lists across all namespaces.
- **Context:** a saved combination of cluster, credentials and default namespace.
  ```bash
  kubectl config set-context --current --namespace=shop-test
  kubectl config get-contexts
  kubectl config use-context production
  ```
- Contexts contain login details, so protect the kubeconfig file. Check your context before running anything destructive.

### 11.4 Continuous delivery in Kubernetes without Docker
- **The pipeline, described as a diagram:** push to a Git server (Gogs), which triggers a build server (Jenkins). That calls BuildKit to create an image and push it to a registry, then runs Helm to deploy to a test namespace. Everything runs inside the cluster.
- **Private registry access:** store credentials in a Secret of type `docker-registry` and name it under `imagePullSecrets` in the Pod spec.
- Give every build its own image tag, such as the build number, and pass it to Helm as a value.
- Keep build steps in plain scripts so the pipeline tool can be replaced.

### 11.5 Evaluating developer workflows on Kubernetes
- **For keeping containers visible to developers:** flexible, smaller and safer images (95 MB against 1 GB in the example), transferable skills and shared knowledge.
- **For hiding them:** no learning curve for developers and consistent delivery.
- **The author's middle way:** develop with native tools, then build containers and run them on a local cluster before pushing.
- Treat it as a decision about culture as much as technology.

---

# Part 3 (week 3): Preparing for production

## 12. Empowering self-healing apps

### 12.1 Routing traffic to healthy Pods using readiness probes
- **The gap:** Kubernetes sees that a container's process is running, not whether the app inside gives useful answers. **Container probes** test the app itself.
- **Readiness probe:** answers "can this Pod take traffic?" On failure, the Pod is removed from its Service's endpoints but keeps running. It returns when the check passes again.
- **Ways to check:** an HTTP request (status 200 to 399 is healthy), opening a TCP port, or running a command in the container.
- **Suits temporary overload:** the Pod gets a rest and can recover.
- **Danger:** if all Pods fail together, the Service has no endpoints and the app is down. The Deployment does not replace unready Pods.

### 12.2 Restarting unhealthy Pods with liveness probes
- **Liveness probe:** answers "is this app beyond recovery?" On failure, the container is restarted in the same Pod on the same node.
  ```yaml
  containers:
    - name: api
      image: example/orders-api:2.1
      ports: [{ containerPort: 8080 }]
      readinessProbe:
        httpGet: { path: /healthz, port: 8080 }
        periodSeconds: 5
      livenessProbe:
        httpGet: { path: /healthz, port: 8080 }
        initialDelaySeconds: 10      # let the app start first
        periodSeconds: 10
        failureThreshold: 3          # tolerate short problems
  ```
- **Using both:** they can share an endpoint, but the liveness probe should react more slowly. Take the Pod out of traffic first and restart it only if the problem lasts.
- **For databases,** a common pair is a TCP check for readiness and the database's own client command for liveness.
- Repeated failures lead to `CrashLoopBackOff`, with growing waits between restarts.

### 12.3 Deploying upgrades safely with Helm
- Probes decide when a new Pod counts as ready, so they also protect rollouts: a broken version never replaces the working one.
- A Deployment does not undo a failed rollout by itself. **Helm does**, with `helm upgrade --atomic --timeout 60s`.
- **Hooks:** Jobs in a chart that Helm runs at a set moment, marked with the annotation `helm.sh/hook`.

  | Hook | When it runs | Example |
  |---|---|---|
  | `test` | when you run `helm test` | check that the app really works |
  | `pre-upgrade` | before any change; failure stops the upgrade | refuse to upgrade if the database is not ready |

- Tests like these belong in the chart, so everyone who installs it can use them.
- **Since publication:** Helm 4 renamed `--atomic` to `--rollback-on-failure`, according to [its changelog](https://helm.sh/docs/changelog).

### 12.4 Protecting apps and nodes with resource limits
- By default, a container can use as much of the node as it likes, and one leaking app can starve the others.
- **Limits behave differently:**
  - **Memory:** a container over its limit is killed (`OOMKilled`) and restarted.
  - **CPU:** the container is slowed down but keeps running.
  ```yaml
  resources:
    requests: { cpu: 100m, memory: 128Mi }   # used for scheduling
    limits:   { cpu: 250m, memory: 256Mi }   # hard ceiling
  ```
- **CPU units:** `1000m` (millicores) is one core, so `250m` is a quarter of a core.
- **ResourceQuota:** caps the total for a namespace. Once a quota covers CPU or memory, every Pod there has to state its own figures or it is refused.
- When a quota blocks a Pod, the Deployment just looks incomplete. The reason is in the ReplicaSet's events.

### 12.5 Understanding the limits of self-healing apps
- **Recommended minimum for production:** a readiness probe, a liveness probe and resource limits.
- Probes should be cheap, because they run constantly.
- Kubernetes can fix short-lived faults. It cannot fix bugs, failed dependencies or bad settings, so you still need logs and monitoring.

---

## 13. Centralizing logs with Fluentd and Elasticsearch

### 13.1 How Kubernetes stores log entries
- Anything a container prints to standard output is saved by the runtime as a JSON file on the node, with the message, stream and time.
- The file name contains the Pod, namespace and container, which is how a collector knows the source.
- Files are rotated and lost when Pods are removed, so node storage is only a short-term buffer. `kubectl logs` reads from it.
- Many system components log this way too.

### 13.2 Collecting logs from nodes with Fluentd
- **Fluentd** collects and routes logs. **Fluent Bit** is its lightweight relative and the one used in the chapter.
- **Runs as a DaemonSet** in its own namespace, reading the node's log directory through a hostPath mount.
- **Pipeline, described as a diagram:** input → parser → filter → output.
  - *Input:* follow the files and give each entry a **tag** showing its source.
  - *Parser:* turn text into fields.
  - *Filter:* add details, change or drop entries.
  - *Output:* send entries whose tag matches to a destination.
- **Kubernetes filter:** looks up each Pod and adds its labels, node, image and image hash, so you know exactly which version wrote a line.
- Put the namespace in the tag, and you can send each one to a different place. Entries that match no output are discarded.
- Fluent Bit does not reload its configuration, so restart its Pods after a change. It continues where it stopped.

### 13.3 Shipping logs to Elasticsearch
- **The "EFK" stack:** Elasticsearch stores each log entry as a searchable document, Fluent Bit or Fluentd delivers it, and Kibana is the web interface.
- Entries go into an **index**. Use separate ones for applications and system logs, for example.
- **Typical use:** a user reports an error ID. You search for it in Kibana, then look at surrounding entries from the same Pod.
- Run the same stack in development and test, so teams see early whether their logs are any use.

### 13.4 Parsing and filtering log entries
- **Parsing:** splits a text line into fields such as severity, so you can filter on "warnings only". Custom parsers use regular expressions, and common formats have ready-made ones.
- **Choosing a parser per app:** a Pod annotation names it, so the central configuration stays general.
  ```yaml
  metadata:
    annotations:
      fluentbit.io/parser: nginx
  ```
- **Filtering in the pipeline:** let apps log in detail and drop low-severity entries before storage. If you need them, change the pipeline, not the app.
- Filtered entries still show in `kubectl logs`; they are only missing from central storage.

### 13.5 Understanding logging options in Kubernetes
- **The standard model has inefficiencies:** apps that write to files need a sidecar, logs are written to disk along the way, and long pipelines add delay.
- **Alternatives:** write from the app directly to the log store, or use a sidecar that sends entries there. You gain control but are tied to that store and have to repeat the work for every app.
- **Advice:** stay with the standard model, which handles any app that writes to standard output.

---

## 14. Monitoring applications and Kubernetes with Prometheus

### 14.1 How Prometheus monitors Kubernetes workloads
- **Pull model:** apps offer their metrics on an HTTP address, usually `/metrics`, and Prometheus collects them on a schedule. This is called **scraping**.
- **Service discovery:** Prometheus asks the Kubernetes API for Pods and builds its list of **targets** automatically.
- **Relabeling:** rules that turn Kubernetes details into labels and decide which targets to keep. For example, "only Pods in this namespace, and use the `app` label as the job name".
- **Pods are scraped directly,** never through a Service. A Service would return a random Pod's numbers each time.
- The Pod spec should declare its container port, because that is how Prometheus finds where to connect.

### 14.2 Monitoring apps built with Prometheus client libraries
- **Client libraries** exist for all major languages. They provide runtime metrics (CPU, memory) with little work, and you add your own, such as orders placed.
- **Convention with exceptions:** apps that follow the defaults need no configuration, and others use annotations.
  ```yaml
  metadata:
    annotations:
      prometheus.io/path: /internal/metrics
      prometheus.io/port: "9102"
      # prometheus.io/scrape: "false"   to opt out
  ```
  These annotations work only because the Prometheus configuration has rules for them. They are not built into Kubernetes.
- **Grafana** shows the results as dashboards, using queries in Prometheus's language, **PromQL**. Dashboards can be stored in ConfigMaps.
- Agree on dashboards together: operations says what it needs to see, and developers provide the metrics.

### 14.3 Monitoring third-party apps with metrics exporters
- **Exporter:** a small program that reads another system's status and presents it in Prometheus format. It usually runs as a sidecar and connects over `localhost`.
- What you get depends on the source: little for Nginx, a lot for Postgres.
- **Blackbox exporter:** for apps with no metrics at all. It checks from outside whether the app answers. Unlike a probe, it only reports and never restarts anything.
- Keep dashboards selective. More than about a dozen charts is hard to read.

### 14.4 Monitoring containers and Kubernetes objects

  | Source | Covers | Runs as |
  |---|---|---|
  | cAdvisor | CPU, memory and network per container | DaemonSet, one per node |
  | kube-state-metrics | state of Pods, Deployments and other objects | a single Deployment |
  | Node exporter | the server's disk, network and so on | on every node |

- They supply platform dashboards and fill gaps in dashboards for individual apps.
- **Alerts:** rules written in PromQL trigger the **Alertmanager**, which sends the notifications. Node memory, disk and process pressure are good candidates.

### 14.5 Understanding the investment you make in monitoring
- Prometheus is a safe choice: widely used and the second project to graduate from the CNCF, after Kubernetes.
- **Four golden signals to start with** (from Google's site reliability practice): latency, traffic, errors and saturation.
- After that, add measures tied to the user's experience. This takes development time, so plan for it.

---

## 15. Managing incoming traffic with Ingress

### 15.1 How Kubernetes routes traffic with Ingress
- **Two parts:**
  - **Ingress object:** routing rules in a general format.
  - **Ingress controller:** a reverse proxy that watches those objects and applies the rules, such as Nginx, Traefik, HAProxy or Contour. You have to install one; without it, the rules do nothing.
- **Traffic flow, described as a diagram:** the internet reaches the controller through one LoadBalancer Service. The controller matches the request to a rule and passes it to a Pod behind an internal ClusterIP Service.
- If no rule matches, the visitor gets a 404 page.

### 15.2 Routing HTTP traffic with Ingress rules
- **Rules match on** domain name (`host`) and `path`, and point to a Service and port.
  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  metadata: { name: shop }
  spec:
    ingressClassName: public
    rules:
      - host: shop.example.com
        http:
          paths:
            - path: /
              pathType: Prefix
              backend:
                service: { name: shop-web, port: { number: 80 } }
            - path: /api
              pathType: Prefix
              backend:
                service: { name: shop-api, port: { number: 80 } }
  ```
- **Path types:** `Prefix` also matches everything below the path, and `Exact` matches only that path.
- **Hide internal pages:** publish only the paths you list, so `/metrics` and diagnostics stay private. The cost is that you must list every public path.
- **Rewriting:** if the public path is not the app's own path, the proxy has to change the URL. This is set with a controller-specific annotation.
- Without a `host`, a rule applies to all domains. For local testing, add domain names to your hosts file.
- **Since publication:** the book uses the `v1beta1` version of Ingress, with `serviceName` and `servicePort`. Current clusters need the `v1` form shown here.

### 15.3 Comparing ingress controllers
- Extra features are set through **annotations**, which only the matching controller understands.

  | | Nginx (community controller) | Traefik |
  |---|---|---|
  | Response cache | yes | no |
  | Sticky sessions | annotation on the Ingress | annotation on the Service |
  | Insight into routes | large generated config file | built-in dashboard |
  | HTTPS certificates | through cert-manager | built-in Let's Encrypt support |

- **Sticky sessions:** always send a user to the same Pod. Some older apps need this, but it weakens load balancing, so limit it to the paths that require it.
- **Ingress class:** says which controller should handle an Ingress when several are installed.

### 15.4 Using Ingress to secure your apps with HTTPS
- The controller handles encryption, so the apps behind it do not need certificates.
- Put the certificate and key in a Secret of type `kubernetes.io/tls` and refer to it.
  ```yaml
  spec:
    tls:
      - hosts: [shop.example.com]
        secretName: shop-tls
  ```
- **Automate renewal** where you can: Let's Encrypt gives free certificates, and **cert-manager** requests and renews them inside the cluster.
- Self-signed certificates work for testing but cause browser warnings.

### 15.5 Understanding Ingress and ingress controllers
- The Ingress standard covers only the basics, and annotations cannot be moved between controllers. Changing controller is therefore a real migration.
- Compare several, choose one and stay with it.
- **Since publication:** the community Ingress NGINX controller was [retired in March 2026](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/). Kubernetes recommends the **Gateway API**, which grew out of the "Service API" the author mentions as a future replacement.

---

## 16. Securing applications with policies, contexts, and admission control

### 16.1 Securing communication with network policies
- By default, every Pod can reach every other Pod, including across namespaces.
- **NetworkPolicy:** firewall rules for Pods, selected by label. *Ingress* rules cover incoming traffic and *egress* rules outgoing traffic. (This use of "ingress" is unrelated to the Ingress object.)
- Once a policy selects a Pod for a direction, everything not explicitly allowed is blocked.
  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata: { name: orders-api }
  spec:
    podSelector: { matchLabels: { app: orders-api } }
    policyTypes: [Ingress]
    ingress:
      - from:
          - podSelector: { matchLabels: { app: shop-web } }
        ports: [{ port: 8080 }]
  ```
- **Common setup:** deny everything by default, then allow what each app needs. Remember DNS if you restrict outgoing traffic.
- **The big catch:** policies work only if the network plugin supports them, as Calico does. Otherwise they are accepted without any warning and have no effect, so test with a Pod that should be blocked.
- Use an enforcing network in development too, or problems show up late.

### 16.2 Restricting container capabilities with security contexts
- If a container runs as root and an attacker escapes from it, they are root on the node.
- **SecurityContext** can be set for the Pod or for a single container.
  ```yaml
  spec:
    automountServiceAccountToken: false
    securityContext:
      runAsUser: 10001
      runAsNonRoot: true
    containers:
      - name: api
        image: example/orders-api:2.1
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities: { drop: ["ALL"] }
  ```
- **Side effects:** a non-root user traditionally cannot listen on ports below 1024, and some apps need to write to disk. Tighten step by step with automated tests.
- **API token:** Pods get a Kubernetes API token by default, which an attacker could use. Turn it off for every app that does not call the API, which is nearly all of them.

### 16.3 Blocking and modifying workloads with webhooks
- **Admission control:** the step between sending an object to the API and storing it. Kubernetes can call your own HTTPS service at this point.
  - **Validating webhook:** accepts or refuses the object.
  - **Mutating webhook:** changes it, for example by adding a logging sidecar or a security setting.
- **Drawbacks:**
  - The rules are hidden in code, and users cannot see them with kubectl.
  - A mutating webhook means the object differs from the YAML someone wrote, which can be very confusing.
  - If only Pods are checked, the Deployment succeeds and the error is hidden in the ReplicaSet.
- Give clear error messages and limit webhooks to selected namespaces or labels.

### 16.4 Controlling admission with Open Policy Agent
- **OPA Gatekeeper** uses one ready-made webhook and reads its rules from Kubernetes objects.
  - **Constraint template:** the general rule, written in the Rego language.
  - **Constraint:** applies a template with particular settings, such as "all Pods need the labels `app` and `version`".
- Specialists write templates; other teams only need the short constraints. There is a public library of examples.
- **Useful policies:** required labels, probes and resource limits on all containers, and images only from approved registries.
- **Since publication:** Gatekeeper has added mutation support, which it lacked at the time. Kubernetes also has a built-in option for simple rules, [ValidatingAdmissionPolicy](https://v1-36.docs.kubernetes.io/blog/2024/04/24/validating-admission-policy-ga/), stable from version 1.30, which needs no webhook.

### 16.5 Understanding security in depth in Kubernetes
- **Supply chain:** scan images for known vulnerabilities, let only clean ones into the production registry, and use admission control to accept images from there alone.
- **Run time:** tools such as Falco watch containers for unusual behavior.
- **Suggested order:** security contexts, network policies, admission control, then role-based access control, image scanning and run-time monitoring.

---

# Part 4 (week 4): Pure and applied Kubernetes

## 17. Securing resources with role-based access control

### 17.1 How Kubernetes secures access to resources
- **RBAC** answers: may this **subject** perform this **verb** on this **resource**?
- **Building blocks:**

  | | One namespace | Whole cluster |
  |---|---|---|
  | Set of permissions | Role | ClusterRole |
  | Grants it to a subject | RoleBinding | ClusterRoleBinding |

  A RoleBinding can also refer to a ClusterRole, which grants its permissions in that one namespace only. This is a convenient way to reuse the built-in roles.
- **Permissions only add up.** Everyone starts with nothing, and there is no "deny" rule.
- **Built-in cluster roles:** `view`, `edit`, `admin` and `cluster-admin`.
  ```yaml
  apiVersion: rbac.authorization.k8s.io/v1
  kind: RoleBinding
  metadata: { name: support-view, namespace: shop }
  subjects:
    - { kind: Group, name: support, apiGroup: rbac.authorization.k8s.io }
  roleRef: { kind: ClusterRole, name: view, apiGroup: rbac.authorization.k8s.io }
  ```
- **Authentication is separate:** Kubernetes has no user objects. It trusts an outside source, such as OpenID Connect, Active Directory or a client certificate, for the user's name and groups.
- It does not check that the names in your bindings exist, so a typing error silently grants nothing.
- **Test access** with `kubectl auth can-i delete pods --as someone@example.com -n shop`.

### 17.2 Securing resource access within the cluster
- **Service account:** the identity of an app. Every namespace has one called `default`, used by all Pods that do not choose another.
- **Never add permissions to the default account,** or every app in the namespace receives them. Create a dedicated account for each app that uses the API.
- **Scope follows the binding's namespace.** The account itself may live in a different namespace.
- Changes take effect at once, with no restart.
- `resourceNames` narrows a rule to particular objects.
- The token is available to *all* containers in the Pod, even if only an init container needs it.

### 17.3 Binding roles to groups of users and service accounts
- **Bind to groups, not to people.** Team changes then happen in the identity system and the RBAC rules stay the same.
- **Subresources have their own permissions:** reading logs needs `pods/log` as well as access to `pods`.
- **Service account groups:** all accounts in a namespace form the group `system:serviceaccounts:<namespace>`. Leaving out the namespace means *every* account in the cluster, a dangerous mistake.
- **Workarounds without an identity system:** client certificates are hard to revoke. Service accounts with tokens are easier to withdraw but suit only small teams.
- **Since publication:** from Kubernetes 1.24, service accounts [no longer get a permanent token Secret automatically](https://www.kubernetes.dev/resources/keps/2799/). Use `kubectl create token` for a short-lived one.

### 17.4 Discovering and auditing permissions with plugins
- It is hard to see from the objects who can do what. **Krew**, a plugin manager for kubectl, offers tools:

  | Plugin | Question it answers |
  |---|---|
  | `who-can` | Who can perform this action? |
  | `access-matrix` | Who can do what with this kind of resource? |
  | `rbac-lookup` | Which roles does this subject have? |

- Schedule an access matrix report to notice unexpected permissions.
- No tool can show a user's combined rights through groups, because Kubernetes only learns about membership when a request arrives.

### 17.5 Planning your RBAC strategy
- **For people:** start with the built-in roles, bind them to groups, use namespaces as boundaries and guard `cluster-admin` closely.
- **For apps:** a service account only if the app calls the API, with minimum permissions. Using ConfigMaps or Secrets as volumes needs none.
- **Reading Secrets across the cluster can lead to admin access,** because tokens may be among them.

---

## 18. Deploying Kubernetes: Multinode and multiarchitecture clusters

### 18.1 What's inside a Kubernetes cluster?
- **Control plane** (the cluster's brain):

  | Component | Job |
  |---|---|
  | API server | receives all requests, from kubectl and from inside |
  | Scheduler | chooses a node for each new Pod |
  | Controller manager | runs the built-in control loops |
  | etcd | database with the state of the cluster |

- **On every node:**

  | Component | Job |
  |---|---|
  | kubelet | starts and watches Pods and reports the node's health; runs outside Kubernetes |
  | kube-proxy | routes Service traffic |
  | Container runtime | runs the containers |

- **High availability:** use an **odd number** of control plane nodes, at least three. etcd needs a majority to agree, so three nodes can survive losing one.
- In a managed service, the provider runs the control plane.

### 18.2 Initializing the control plane
- **kubeadm** sets up clusters. `kubeadm init` checks the server, creates certificates and starts the components, after which you copy the generated file to use kubectl.
- **The node is `NotReady` until you install a network plugin.** The chapter uses flannel, which is simple but does not enforce network policies. Calico does.
- Each server first needs a container runtime, the kubelet and kubeadm.

### 18.3 Adding nodes and running Linux workloads
- `kubeadm join` adds a node, using a short-lived token and a hash of the cluster's certificate. Keep the token safe.
- **What a bare cluster lacks:** a default storage class and support for LoadBalancer Services. Options include NFS for storage and MetalLB for load balancing, or simply NodePort.
- **Same manifests, different cluster:** only the Service type had to change for the sample app.
- Control plane nodes carry a **taint** that keeps normal apps away. Remove it only in a lab.

### 18.4 Adding Windows nodes and running hybrid workloads
- One cluster can mix Linux and Windows, and Intel and Arm. The control plane itself needs Linux.
- Images must match the node's operating system and processor, and Kubernetes does not work this out for you. Use a node selector:
  ```yaml
  spec:
    nodeSelector:
      kubernetes.io/os: windows
      kubernetes.io/arch: amd64
  ```
- Windows and Linux Pods communicate through Services as usual.
- **Migration path:** move an old Windows app as it is, then gradually split off new Linux components.

### 18.5 Understanding Kubernetes at scale
- **If the control plane goes down,** apps keep running, but nothing heals and you cannot make changes.
- **Limits at the time:** 5,000 nodes and 150,000 Pods. The author expects performance issues from around 500 nodes.
- You will also have to choose between one large cluster and several smaller ones.
- Building a cluster is a valuable exercise, but the author does not recommend this setup for production.

---

## 19. Controlling workload placement and automatic scaling

### 19.1 How Kubernetes schedules workloads
- **Two steps:** *filtering* removes nodes that cannot run the Pod, and *scoring* ranks the others.
- A Pod with no suitable node stays `Pending` until something changes.
- **Taint:** a mark on a node that keeps Pods away. **Toleration:** a Pod's statement that it accepts the taint.

  | Effect | Meaning |
  |---|---|
  | `NoSchedule` | no new Pods without a toleration; existing ones stay |
  | `PreferNoSchedule` | avoid the node if possible |
  | `NoExecute` | also remove running Pods without a toleration (my addition, not in the chapter) |

  ```yaml
  # kubectl taint nodes node-3 disk=slow:NoSchedule
  tolerations:
    - { key: disk, operator: Equal, value: slow, effect: NoSchedule }
  ```
- **A toleration permits but does not attract.** To make Pods run on certain nodes, add a node selector or affinity.

### 19.2 Directing Pod placement with affinity and antiaffinity
- **Node affinity:** a more expressive node selector.
  - `required...` rules must be met.
  - `preferred...` rules carry a weight and may be ignored.
  - The `IgnoredDuringExecution` part means running Pods stay where they are if labels change later.
- **Combining conditions:** several expressions in one term must *all* match. With several terms, *one* is enough.
- **Pod affinity:** place this Pod near certain others, to reduce network delay. **Antiaffinity:** keep them apart, for resilience.
- **Topology key:** a node label that defines "near". `kubernetes.io/hostname` means the same node, and `topology.kubernetes.io/zone` the same zone.
  ```yaml
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            topologyKey: kubernetes.io/hostname
            labelSelector: { matchLabels: { app: orders-api } }
  ```
- **Pitfalls:**
  - Required antiaffinity across three zones leaves a fourth replica pending forever.
  - It can also block a rolling update, because the new Pod may not join the old one on the same node.
  - Rules look at whether a matching Pod exists, not how many there are.

### 19.3 Controlling capacity with automatic scaling
- **HorizontalPodAutoscaler (HPA):** changes the replica count of a Deployment or StatefulSet between a minimum and maximum.
- **What it needs:** the metrics-server (test with `kubectl top pods`) and CPU **requests** in the Pod spec, since the target is a percentage of the request.
  ```yaml
  apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata: { name: shop-web }
  spec:
    scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: shop-web }
    minReplicas: 2
    maxReplicas: 10
    metrics:
      - type: Resource
        resource:
          name: cpu
          target: { type: Utilization, averageUtilization: 70 }
  ```
- **Default behavior:** scale up quickly, and scale down only after five stable minutes. Version 2 lets you change this and use other metrics, such as requests per second from Prometheus.
- New Pods help with new requests only. They do not take over work already in progress.
- **Since publication:** version 2 was still beta in the book and is now stable as `autoscaling/v2`.

### 19.4 Protecting resources with preemption and priorities
- **Eviction:** when a node runs short of memory or disk, it stops some Pods to protect itself. Controllers then create replacements. (The chapter also calls this preemption. Strictly, *preemption* is the scheduler removing Pods to make room for a more important one.)
- **Who goes first:** Pods using more memory than they requested, then those with the lowest priority, then those furthest over their request. Without requests, Pods are easy targets.
- **PriorityClass:** a named number, referred to in the Pod spec as `priorityClassName`.
  ```yaml
  apiVersion: scheduling.k8s.io/v1
  kind: PriorityClass
  metadata: { name: business-critical }
  value: 10000
  ```
- **Eviction loop:** the replacement returns to the same node, fills its memory again and is evicted again. The chapter's example reached 23 evictions within moments.

### 19.5 Understanding the controls for managing workloads
- **Most used:** affinity, especially to spread replicas across zones.
- **Easy win:** CPU-based autoscaling, as long as requests are set.
- **Safety net:** eviction. If it happens often, investigate your sizing.
- **Check the combination:** placement rules must still be possible at the maximum number of replicas.

---

## 20. Extending Kubernetes with custom resources and Operators

### 20.1 How to extend Kubernetes with custom resources
- **CustomResourceDefinition (CRD):** adds a new kind of object, with a schema that checks its fields. kubectl and RBAC then work with it as with any other.
  ```yaml
  apiVersion: apiextensions.k8s.io/v1
  kind: CustomResourceDefinition
  metadata: { name: backups.example.com }      # <plural>.<group>
  spec:
    group: example.com
    scope: Namespaced
    names: { kind: Backup, plural: backups, singular: backup }
    versions:
      - name: v1
        served: true
        storage: true
        schema:
          openAPIV3Schema:
            type: object
            properties:
              spec:
                type: object
                properties:
                  target: { type: string }
  ```
- `additionalPrinterColumns` controls what `kubectl get` shows.
- A custom resource by itself is only stored data.
- **Deleting a CRD deletes all its objects,** so restrict who can do that.

### 20.2 Triggering workflows with custom controllers
- **Custom controller:** a program in a Pod that watches your custom resources and does what is needed.
- **Chapter example:** a `User` object leads to a namespace for the group, a service account and a token.
- **Rules for a good controller:**
  - Aim for the desired state from any starting point, creating only what is missing.
  - Clean up everything it created.
  - Notice when someone removes the objects it manages.
- Usually written in Go, but client libraries exist for other languages.
- Apply the CRD first and wait a moment before creating objects of that type.

### 20.3 Using Operators to manage third-party components
- **Operator:** custom resources plus controllers that carry the operating knowledge for an application, including installation, high availability, backups and upgrades.
- **Examples:** the NATS Operator turns a few lines of YAML into a message queue cluster. A MySQL Operator does the same for a replicated database, with backups as a separate object.
- **Finding them:** OperatorHub lists many, but quality varies, so look elsewhere too. Check who maintains the project and how active it is.
- An Operator may leave volumes, Secrets or CRDs behind after removal, sometimes on purpose to protect data.

### 20.4 Building Operators for your own applications
- **Chapter example:** an Operator for a small website checker, with one custom resource to create a checker and another to archive its logs. An init container installs the CRDs, and two controllers do the work.
- The app may need extra features to support automation, such as an admin API in a sidecar.
- **Tools for Go:** Kubebuilder and the Operator SDK.
- Create standard objects such as Deployments and Jobs, and let Kubernetes manage those.

### 20.5 Understanding when to extend Kubernetes
- **Reasons to do so:** complex operations, or a component many teams use.
- **Reasons not to:** just saving some YAML for a simple app. If you want to enforce standards, use admission control.
- Work out every workflow first, because an incomplete Operator makes maintenance harder.

---

## 21. Running serverless functions in Kubernetes

### 21.1 How serverless platforms work in Kubernetes
- **Serverless here:** you supply code, and the platform turns it into a running Pod. No Dockerfile or YAML is needed.
- **How Kubeless works, described as a diagram:** the command-line tool creates a custom resource. A controller turns it into a Deployment and Service, with the code in a ConfigMap. An init container compiles it and the main container runs it.
- **Effect of this design:** no image registry is needed, but functions start more slowly.
- Functions receive an *event* (data and trigger) and a *context* (settings such as the timeout).

### 21.2 Triggering functions from HTTP requests
- Each function has an internal Service. An HTTP trigger adds an Ingress rule to publish it.
- **Chapter example:** an API added to an existing to-do app. The function puts a message on the queue the app already uses, so no existing code changes.
- **Watch resources:** a function per API path means many Pods, and Kubeless sets no limits by default.

### 21.3 Triggering functions from events and schedules
- **Queue trigger:** the platform listens to the queue and calls the function. With publish-subscribe, several functions can receive the same message, which makes it easy to add things like an audit log.
- **Schedule trigger:** creates a CronJob that calls the function.
- The function's code is the same for every trigger, so you can test it with a direct call.

### 21.4 Abstracting serverless functions with Serverless
- **Serverless** (capital S) is a project with its own YAML format for functions and triggers. It passes the work to a platform such as Kubeless or Knative.
- **Benefit:** easier to switch platforms. **Cost:** another layer and more YAML.

### 21.5 Understanding where serverless functions fit
- **Compared with cloud functions:** you still manage servers and capacity. In return, functions use the same deployment, monitoring and troubleshooting as your other apps.
- **Good fit:** small additions and integrations around an event-driven app.
- **Since publication:** Kubeless has been [archived](https://github.com/vmware-archive/kubeless/releases). Knative, which the author also names, [graduated from the CNCF in October 2025](https://www.cncf.io/announcements/2025/10/08/cloud-native-computing-foundation-announces-knatives-graduation/).

---

## 22. Never the end

### 22.1 Further reading by chapter
- **Deploying and packaging:** Kustomize (variations on plain YAML without templates), GitOps with Argo CD, and more advanced Helm templates.
- **Running apps:** Pod disruption budgets (limits on planned downtime), quality-of-service classes and ephemeral containers for debugging.
- **Scaling:** the VerticalPodAutoscaler (adjusts requests and limits), cluster autoscaling (adds nodes) and KEDA (scales on events, down to zero).
- **Observing and securing:** the Prometheus Operator, API audit logs, audit2rbac (derives rules from those logs) and short-lived projected tokens.
- **Clusters:** Rancher Kubernetes Engine for your own servers and Azure Arc for hybrid management.
- **Dashboard:** a web interface for the cluster. Be careful about who can access it.
- **Since publication:** PodSecurityPolicy, also on the author's list, was [removed in Kubernetes 1.25](https://kubernetes.io/docs/reference/using-api/deprecation-guide/). Pod Security Admission is the replacement.

### 22.2 Choosing a Kubernetes platform
- Start from the CNCF's list of certified platforms.
- **Expect from a cloud provider:** load balancer integration, several storage classes, secure Secret storage, cluster autoscaling and flexible sign-in.
- **Also ask** how quickly new versions arrive and who patches the servers.
- **On your own servers:** choose between near-standard distributions with support and wrapped ones such as OpenShift, which add features but make moving away harder.
- **Running it all yourself** is likely to become a full-time job for your operations team.

### 22.3 Understanding how Kubernetes is built
- New features go from alpha to beta to stable, and the `apiVersion` in your YAML changes with them. Old versions are eventually removed, so read the release notes before upgrading.
- The book describes a release every three months, with the latest three supported.
- Special interest groups (SIGs) own the different areas, a steering committee oversees them and the CNCF is the home of the project.

### 22.4 Joining the community
- Kubernetes Slack, local meetups and the KubeCon conferences are the main ways in.

---

## Quick reference: which object do I need?

*My own summary table, not from the book.*

| I want to... | Use | Chapter |
|---|---|---|
| run a stateless app | Deployment | 2, 6 |
| run one Pod on every node | DaemonSet | 6 |
| run a clustered database | StatefulSet or an Operator | 8, 20 |
| run something once or on a schedule | Job, CronJob | 8 |
| give Pods a stable address | Service | 3 |
| publish web apps by domain name | Ingress (or Gateway API) | 15 |
| supply settings or passwords | ConfigMap, Secret | 4 |
| keep data | PersistentVolumeClaim | 5 |
| check whether an app is healthy | readiness and liveness probes | 12 |
| control who talks to whom | NetworkPolicy | 16 |
| control who may do what | Role and RoleBinding | 17 |
| scale automatically | HorizontalPodAutoscaler | 19 |
| choose where Pods run | taints, affinity | 19 |
