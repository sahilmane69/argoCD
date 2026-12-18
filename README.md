# Argo CD Explained with a Simple Nginx Website

**Hands-on project in VS Code — from scratch to GitOps**

## Introduction: Why Do We Need Argo CD?

In our previous Kubernetes tutorial, we learned to create Pods, Deployments and Services. We also learned that Kubernetes maintains a desired state.

But who updates that desired state when a developer releases new software? Who makes sure the running cluster matches the configuration approved by the team?

That is the problem Argo CD solves.

In this tutorial, we will deploy a small Nginx website and learn GitOps from the ground up. We will use a ready-made Docker image instead of writing application code, so we can focus entirely on continuous delivery.

By the end of this tutorial, you will understand:

| Concept | What It Means |
|---|---|
| GitOps | Use Git to record the desired state of your infrastructure and applications. |
| Argo CD | A continuous delivery tool that makes Kubernetes match the desired configuration in Git. |
| Application CRD | A Kubernetes object that tells Argo CD what to manage and where. |
| Sync | Applying the desired configuration to the cluster. |
| Reconciliation | Comparing what should exist with what actually exists. |
| Auto-sync | Applying Git changes without a manual deployment command. |
| Self-healing | Correcting unauthorized or accidental live configuration changes. |
| Pruning | Removing previously managed resources that no longer exist in Git. |
| Rollback | Restoring an earlier approved configuration. |

---

## Section 1: The Problem — Manual Deployments

Imagine you are responsible for deploying a website for a company. You have already packaged it as a Docker image and have a Kubernetes Deployment.

Your existing workflow looks like this:

```mermaid
flowchart LR
    A[Developer updates YAML] --> B[Engineer opens terminal]
    B --> C[kubectl apply]
    C --> D[Kubernetes updates application]
```

This works. But imagine having 50 applications and several developers.

- Someone changes a Deployment but forgets to commit the YAML.
- Someone pushes a new configuration to Git but forgets to deploy it.
- Someone manually scales an application and nobody knows why.
- Git describes one state, while the cluster is running another.

The difference between the approved configuration and the running cluster is called **configuration drift**.

### A Real-Life Example: The Restaurant

Imagine a restaurant with a written operating plan. It says that two workers should be preparing food.

One employee adds two extra workers without updating the plan. Another changes the kitchen equipment, but nobody records this change. Soon, the kitchen no longer matches its approved plan.

The problem is not the workers. The problem is that nobody is continuously checking the plan against reality.

### The Solution: GitOps

With GitOps, the operating plan is kept in Git. Changes are versioned, reviewable and traceable. A controller watches the plan and makes the running environment match it.

In our restaurant:

| Restaurant | DevOps |
|---|---|
| Approved operating plan | Git repository containing YAML |
| Restaurant manager | Argo CD |
| Kitchen supervisor | Kubernetes |
| Workers | Pods |

```mermaid
flowchart LR
    A[Developer edits YAML] --> B[Git commit and push]
    B --> C[Argo CD reads Git]
    C --> D[Kubernetes applies changes]
    D --> E[Application runs]
    D -->|Observe live configuration| C
```

Git is now the **source of truth**: the approved definition of what should be running.

---

## Section 2: What Exactly Is Argo CD?

Argo CD is a GitOps continuous delivery tool for Kubernetes. It runs inside a Kubernetes cluster and continuously compares the desired configuration from Git with the live resources.

For example:

| Configuration | Desired in Git | Actual in Kubernetes |
|---|---|---|
| Application image | Nginx 1.30 | Nginx 1.30 |
| Replicas | 2 | 4 |

Argo CD sees that the replicas do not match. With self-healing enabled, it applies the desired count of two. Kubernetes then removes the extra Pods.

### How does Argo CD work internally?

```mermaid
flowchart TD
    G[Git repository] --> R[Repository Server reads and renders YAML]
    R --> C[Application Controller]
    K[Kubernetes API] -->|Live resource state| C
    C --> D{Does live state match Git?}
    D -->|Yes| S[Synced]
    D -->|No| O[OutOfSync]
    O -->|If automated policy allows| A[Sync desired configuration]
    A --> K
```

The main Argo CD components are:

| Component | Simple Explanation |
|---|---|
| Repository Server | Fetches the Git repository and prepares the Kubernetes manifests. |
| Application Controller | Compares Git with Kubernetes and performs synchronization. |
| API Server | Provides the dashboard, API, authentication and application management. |
| Redis | Helps cache data for Argo CD. |

The dashboard is just a way to interact with Argo CD. Closing your browser does not stop its controller.

### Kubernetes vs Argo CD: The Important Difference

Kubernetes keeps Pods matching the live Deployment specification. Argo CD keeps the Deployment specification matching Git.

For example, Git says that replicas should be 2:

- Delete one Pod: Kubernetes creates a replacement.
- Manually change the Deployment to four replicas: Kubernetes follows that new live specification, creating more Pods.
- With Argo CD self-healing enabled: Argo CD changes the Deployment back to two replicas. Kubernetes then adjusts the Pods.

These are two different reconciliation loops working together.

---

## Section 3: Set Up Our Laboratory

### What are we building?

Nginx is a web server. Its official image includes a default welcome page, so we don't need to build a website, write Python, create a Dockerfile or upload an image ourselves.

We will use two public Nginx image versions:

- `nginx:1.30-alpine` — our initial version.
- `nginx:1.31-alpine` — our updated version.

Both minor-version tags are available from the official Docker Hub repository. Use exact versions or image digests for repeatable production releases; these convenient tags are suitable for this local learning setup.

We need:
- Docker Desktop running Linux containers.
- Git and a GitHub account.
- A working local Kubernetes cluster.
- kubectl and an editor such as VS Code.
- Internet access for Git, Argo CD and public images.

### Action: Check your environment

We will create files, edit YAML and publish Git changes using VS Code itself. Terminal commands are only needed to interact with Kubernetes and start the local cluster.

Open Docker Desktop. In VS Code, choose **Terminal > New Terminal**. Run these checks in the integrated terminal:

```bash
docker version
git --version
kubectl config current-context
kubectl get nodes
```

Expected: Docker is running and your intended Kubernetes node is Ready.

If your Kubernetes cluster from the previous lesson is running, reuse it. Argo CD works on Kind, Minikube and Docker Desktop Kubernetes.

If you have no cluster yet, install Minikube and kubectl using the official [Minikube getting started instructions](https://minikube.sigs.k8s.io/docs/start/), then run:

```bash
minikube start --driver=docker
kubectl config use-context minikube
kubectl get nodes
```

Choose just one cluster. Do not create a second cluster if your existing one works.

**How we will use VS Code:**

| VS Code area | What we will do there |
|---|---|
| Explorer | Create folders and YAML files, edit and delete files. |
| Source Control | Commit and push configuration changes to GitHub. |
| Integrated Terminal | Install Argo CD, apply the Application and inspect Kubernetes. |
| Browser | View the Argo CD dashboard and Nginx website. |

There is no application code to execute with the VS Code Run button: Kubernetes runs the prebuilt Nginx container for us.

### Namespace isolation

We will install Argo CD in the namespace `argocd` and deploy Nginx into `nginx-demo`.

```bash
kubectl get namespace nginx-demo
```

If this new namespace returns NotFound, that's fine. If it exists and contains other workloads, choose an unused namespace and replace nginx-demo consistently in namespace references throughout the tutorial.

```mermaid
flowchart TD
    K[Kubernetes cluster] --> A[argocd namespace]
    K --> B[nginx-demo namespace]
    A --> C[Argo CD components]
    B --> D[Nginx Deployment]
    B --> E[Nginx Service]
    D --> F[Nginx Pods]
```

---

## Section 4: Create the Configuration Repository

### The Problem: How does Argo CD know what to deploy?

Argo CD needs an approved configuration to watch. We will store our Kubernetes manifests in a public GitHub repository. This is separate from any website source code.

We will create the local project first, then publish it to GitHub from VS Code. You do not need to create a repository on the website beforehand.

### Action: Create the project in VS Code

1. In VS Code, open **File > Open Folder**.
2. In the folder picker, create a new folder named `argocd-demo` wherever you keep your projects, then open it.
3. In the Explorer sidebar, click **New Folder** and create `dev`.
4. Inside dev, click **New File** and create deployment.yaml and service.yaml.
5. At the project root, create application.yaml.

Your Explorer should look like this:

```text
argocd-demo/
  application.yaml
  dev/
    deployment.yaml
    service.yaml
```

### File 1: dev/deployment.yaml

This describes our desired application state.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
        - name: nginx
          image: nginx:1.30-alpine
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
```

What are we declaring?

- Two Pods running the official Nginx image.
- Every Pod has the label `app: nginx-demo`.
- Nginx listens on port 80.
- Kubernetes checks if each Pod is ready to receive HTTP traffic.

### File 2: dev/service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx-demo
  ports:
    - port: 80
      targetPort: 80
```

The Service finds ready Pods using their matching label. It gives them a stable internal network endpoint.

```mermaid
flowchart TD
    A[nginx-service port 80] --> B[Matching ready Pod 1 port 80]
    A --> C[Matching ready Pod 2 port 80]
```

### File 3: application.yaml

This file is different from a Deployment or Service. It is an Argo CD Application.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-demo
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR_USERNAME/argocd-demo.git
    targetRevision: main
    path: dev
  destination:
    server: https://kubernetes.default.svc
    namespace: nginx-demo
  syncPolicy:
    automated:
      selfHeal: true
      prune: true
    syncOptions:
      - CreateNamespace=true
```

Replace YOUR_USERNAME with your actual GitHub username (for example, your account name, not your display name). This is the URL we will use when publishing the repository in the next step.

Save all three files. Make sure application.yaml is at the root, not inside dev/.

### What is an Application CRD?

Kubernetes has built-in object types, such as Deployment and Service. Argo CD adds a new object type called Application using a Custom Resource Definition (CRD).

An Application tells Argo CD:

1. **Where is my configuration?** The Git repository, branch and path.
2. **Where should it run?** The destination Kubernetes cluster and namespace.
3. **How should it be managed?** The sync policy.

| Field | Meaning |
|---|---|
| metadata.namespace | Where the Argo CD Application object lives. |
| project: default | Uses the built-in Argo CD project for this lab. |
| repoURL | Your Git repository address. |
| targetRevision: main | Follow changes on the main branch. |
| path: dev | Manage only the files in dev/. |
| destination.server | Use the same cluster Argo CD is installed in. |
| destination.namespace | Deploy the workload into nginx-demo. |
| automated | Enable automatic synchronization. |
| selfHeal: true | Correct live changes that differ from Git. |
| prune: true | Remove objects previously managed by this Application if they are removed from Git. |
| CreateNamespace=true | Create the destination namespace if needed. |

Notice that application.yaml sits outside dev/. This keeps Argo CD's own Application definition separate from the workload it manages. Later changes to this root Application definition require a separate apply or another Application managing it.

### Action: Publish the configuration

We will use VS Code's Source Control interface instead of typing Git commands.

1. Open **Source Control** in the left sidebar (Ctrl+Shift+G on Windows/Linux).
2. Click **Initialize Repository**.
3. Under Changes, click the plus icon to stage the three YAML files.
4. Enter the commit message: `Configure Nginx GitOps demo`.
5. Click **Commit**.
6. Look at the branch name in VS Code's status bar. If it is not main, open the Command Palette and use **Git: Rename Branch** to rename it to main before publishing.
7. Open the Command Palette (Ctrl+Shift+P) and select **Publish to GitHub**.
8. Sign in to GitHub if prompted. Set the repository name to `argocd-demo` and choose **public**. Do not publish passwords or personal files.
9. Open the newly published GitHub repository and verify all three files exist on the main branch. The URL must match repoURL in application.yaml.

If you already created a repository with that name on GitHub rather than publishing a new one, connect it using Source Control > More Actions (...) > Remote > Add Remote (name it origin), then publish your main branch. Use an empty repository for this exercise.

**For every later change:** Save the file, open Source Control, stage only the relevant change, enter a commit message, click Commit, then choose More Actions (...) > Push (or Sync Changes if you also need to pull). Check the remote GitHub repository to confirm the change arrived.

A file saved in VS Code is not yet on GitHub. The commit records the change locally, and Push sends the commit to the remote repository. Argo CD watches the remote, not your laptop.

```mermaid
flowchart LR
    A[Edit and save YAML in VS Code] --> B[Stage and commit in Source Control]
    B --> C[Push to GitHub]
    C --> D[Argo CD detects new commit]
```

---

## Section 5: Install Argo CD and Access the Dashboard

On your intended local cluster, Argo CD itself runs as Kubernetes resources.

Skip the installation if Argo CD is already running on this cluster. Run the commands below in a new VS Code integrated terminal on your intended local cluster.

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd -w
```

The official installation manifest creates the Application CRD, Argo CD controllers and services. Server-side apply avoids the size limitations of client-side apply for large CRDs. For this fresh local installation we are following the official stable install command.

Wait for the expected components to become healthy, then stop the watch with Ctrl+C.

```bash
kubectl get pods -n argocd
kubectl get crd applications.argoproj.io
```

If Pods are Pending or failing to start, inspect their events rather than continuing.

### Action: Obtain the login password

In the integrated terminal, use the method for its shell. For PowerShell:

```powershell
$encoded = kubectl -n argocd get secret argocd-initial-admin-secret -o "jsonpath={.data.password}"
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encoded))
```

If you use Git Bash or another terminal with the base64 utility, the equivalent is:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o 'jsonpath={.data.password}' | base64 -d
```

You only need one of these commands. Kubernetes stores the initial password in a Secret. The command decodes its Base64 representation so you can log in. Base64 is encoding, not encryption. Never commit the password to Git or share it.

### Action: Access the web interface

Open a new VS Code integrated terminal using the plus icon in the terminal panel. Leave it dedicated to the Argo CD port-forward:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open https://localhost:8080

- Username: admin
- Password: the value decoded above.

The default installation uses a self-signed certificate, so your browser may display a warning. Confirm that the URL is your own local instance. Keep the terminal open. This lab does not expose the Argo CD UI publicly.

The dashboard will initially have no applications from this new demo.

---

## Section 6: The First Deployment — Give Argo CD Its Instructions

So far, Git contains our files and Argo CD is installed. But Argo CD has not been told to watch our repository.

Open another VS Code integrated terminal (at the argocd-demo project root, where application.yaml is visible in Explorer):

```bash
kubectl apply -f application.yaml
```

This is called bootstrapping. We are registering the Application with Argo CD.

We do NOT run kubectl apply on the Deployment or Service in dev/. Argo CD will do that for us.

```mermaid
flowchart TD
    A[Apply Application once] --> B[Argo CD fetches Git main branch]
    B --> C[Reads dev folder]
    C --> D[Creates namespace nginx-demo]
    D --> E[Applies Deployment and Service]
    E --> F[Kubernetes pulls Nginx image from Docker Hub]
    F --> G[Kubernetes starts two Pods]
    G --> H[Argo CD observes live resources]
```

### Action: Verify the deployment

Find nginx-demo in the Argo CD dashboard. Click it to inspect the resource tree.

```mermaid
flowchart TD
    A[Argo CD Application] --> D[Deployment]
    A --> S[Service]
    D --> R[ReplicaSet]
    R --> P1[Pod 1]
    R --> P2[Pod 2]
    S -.-> P1
    S -.-> P2
```

Expected:
- Synced: the managed configuration matches Git.
- Healthy: the application resources are operating normally.
- Two ready Nginx Pods.

A useful distinction: an application can be Synced and Degraded at the same time. For example, Git might declare a nonexistent image. Argo CD successfully applies that image name, but Kubernetes cannot start the Pods.

```bash
kubectl get applications -n argocd
kubectl get deployments,pods,services -n nginx-demo
```

Expected Deployment: nginx-demo with 2/2 ready replicas.

### Action: Open the website

Run in another terminal:

```bash
kubectl port-forward svc/nginx-service -n nginx-demo 9090:80
```

Open http://localhost:9090 in your browser.

Expected: **Welcome to nginx!**

This is your working application. We have deployed a website without writing website code or manually creating a container image. The ready-made Nginx image serves the page.

Port-forward selects a Pod backing the Service. The terminal must remain running. It is for local testing, not a production ingress or a load-balancing demonstration.

---

## Section 7: Desired State v2 — Automated Sync

### The Problem: We have a newer version of our application

Previously, you had to change your Deployment YAML and manually run kubectl apply.

Now we will only push a Git commit and observe Argo CD deploy the updated configuration.

### Action: Update the image

In dev/deployment.yaml, change:

```diff
- image: nginx:1.30-alpine
+ image: nginx:1.31-alpine
```

Save the file in VS Code. In Source Control, stage dev/deployment.yaml, use the commit message `Upgrade Nginx image`, click Commit, and Push. Verify the new image tag on GitHub.

### What happens behind the scenes?

```mermaid
flowchart TD
    A[Git now declares Nginx 1.31] --> B[Argo CD detects new revision]
    B --> C[Cluster still declares Nginx 1.30]
    C --> D[Application becomes OutOfSync]
    D --> E[Auto-sync applies updated Deployment]
    E --> F[Kubernetes creates new ReplicaSet and Pods]
    F --> G[Ready new Pods replace old Pods]
    G --> H[Synced and Healthy]
```

Wait for Argo CD's Git polling interval, normally up to about three minutes by default. You can use Refresh to request a comparison sooner. Do not click Sync or manually apply the workload for this experiment.

The OutOfSync status might be brief if auto-sync starts quickly.

After Argo CD picks up your new commit:

```bash
kubectl rollout status deployment/nginx-demo -n nginx-demo
kubectl get pods -n nginx-demo
kubectl exec -n nginx-demo deployment/nginx-demo -- nginx -v
```

Expected: nginx reports a 1.31.x version, rather than 1.30.x.

The welcome page looks the same because both versions contain a similar default website. The actual version command proves the update. If port-forward closed during the rollout, restart it.

**Why this matters:** In a real company, developers or CI pipelines can update the approved image tag in Git. Argo CD performs the deployment automatically. Kubernetes, not Argo CD, performs the actual rolling replacement of Pods.

---

## Section 8: Desired State n=2 — Self-Healing

### The Problem: Someone manually modifies the running cluster

Imagine the restaurant plan says two workers. Someone decides to add two extra workers without updating the plan.

In Git, our Deployment declares two replicas. Let's temporarily change the live Deployment to four.

Open a new integrated terminal in VS Code to watch live changes:

```bash
kubectl get deployment nginx-demo -n nginx-demo -w
```

In another integrated terminal, use kubectl to make the temporary change:

```bash
kubectl scale deployment/nginx-demo --replicas=4 -n nginx-demo
```

Do not modify Git.

```mermaid
flowchart LR
    A[Git: 2 replicas] --> B[Manual change: 4 replicas]
    B --> C[Argo CD detects live drift]
    C -->|selfHeal: true| D[Deployment restored to 2]
    D --> E[Kubernetes removes extra Pods]
```

Expected:

| Stage | Replicas in Git | Live Deployment |
|---|---:|---:|
| Before change | 2 | 2 |
| After kubectl scale | 2 | 4 |
| After reconciliation | 2 | 2 |

Verify:

```bash
kubectl get deployment nginx-demo -n nginx-demo -o "jsonpath={.spec.replicas}"
```

Expected: 2. The correction can occur before all four Pods become ready.

### How do we permanently scale to four?

Edit replicas in dev/deployment.yaml from 2 to 4 in VS Code, save the file, and commit and push using Source Control. Then Git itself declares four as the approved desired state. Argo CD will respect that configuration.

For the rest of this tutorial, keep replicas at two.

---

## Section 9: Pruning — Remove a Resource Properly

### The Problem: We no longer need a resource

If you remove a Kubernetes YAML file from a normal Git repository, the object already created in the cluster does not disappear automatically. Deleting instructions is not the same as deleting a live object.

Automated pruning solves this for objects tracked by the Argo CD Application.

We will remove the demo Service, which is safe to test in this isolated namespace. The Deployment and its Pods will remain.

### Action: Remove service.yaml

First stop the Nginx port-forward with Ctrl+C.

In Explorer, right-click dev/service.yaml and select **Delete**. In Source Control you should see it listed as deleted.

Stage the deletion, commit with message `Remove Nginx Service`, and Push to GitHub. Do not run kubectl delete: Argo CD should delete the live object for us.

```mermaid
flowchart TD
    A[Previously managed Service exists] --> B[Service YAML is removed from Git]
    B --> C[Argo CD detects resource absent from target state]
    C -->|prune: true| D[Argo CD deletes the live Service]
    D --> E[Deployment and Pods remain running]
```

After auto-sync:

```bash
kubectl get services,pods -n nginx-demo
```

Expected: nginx-service is gone, but both Pods are still running.

Prune is not a general namespace cleaner. It removes objects previously managed by this Application when they are no longer specified in its source.

### Action: Restore the Service

Recreate service.yaml inside dev using VS Code Explorer. Paste the original Service YAML from Section 4 (unchanged).

Save it. Stage, commit with message `Restore Nginx Service`, and Push from Source Control.

Wait until Argo CD is Synced again. Verify the Service, then run its port-forward again.

This shows that Git records both what we removed and how we brought it back.

---

## Section 10: Rollback — Return to a Working Version

Imagine the latest application release has a bug. In traditional deployment, an engineer might manually restore an old image.

With GitOps, we must restore the approved configuration in Git.

Change dev/deployment.yaml:

```diff
- image: nginx:1.31-alpine
+ image: nginx:1.30-alpine
```

Save the file. Stage the changed Deployment YAML in Source Control, commit with message `Rollback to previous Nginx version`, and Push.

After sync:

```bash
kubectl rollout status deployment/nginx-demo -n nginx-demo
kubectl exec -n nginx-demo deployment/nginx-demo -- nginx -v
```

Expected: version 1.30.x.

Why not simply run kubectl rollout undo? Because Git would still declare 1.31, and Argo CD self-healing could deploy that version again.

The principle: make a lasting desired-state change in Git, not just in the live cluster.

---

## Section 11: How It Works in a Real Company — CI vs CD

In this demo, the Docker images were already published. We manually edited their tags in Git.

A real-world team will normally automate the build and configuration update as well.

### Traditional push-based deployment

```mermaid
flowchart LR
    A[Developer pushes code] --> B[Jenkins or GitHub Actions]
    B --> C[Build and test image]
    C --> D[Push to Docker Hub]
    D --> E[CI directly deploys to Kubernetes]
```

A CI system usually needs credentials to write directly to the cluster in this setup.

### Pull-based GitOps deployment

```mermaid
flowchart LR
    A[Developer pushes application code] --> B[CI: test and build]
    B --> C[Push image to registry]
    C --> D[Update image tag in config Git repo]
    D --> E[Argo CD pulls configuration]
    E --> F[Kubernetes deploys image]
```

The CI system builds and publishes images; Argo CD continuously manages deployment.

| Tool | Job |
|---|---|
| GitHub Actions or Jenkins | Test source code, build and publish images, update deployment configuration. |
| Docker Hub or another registry | Store container images. |
| Git | Version and review the desired configuration. |
| Argo CD | Synchronize approved configuration with Kubernetes. |
| Kubernetes | Run containers, manage replicas, networking and workload availability. |

Argo CD is not a replacement for CI, Docker or Kubernetes. It solves the continuous delivery and reconciliation part of a pipeline.

In production, teams usually use private repositories, protected branches, reviewed pull requests, scoped credentials and separate environments. Pruning and self-healing should be enabled according to the team's operational policies. Do not copy the public-repository, default-admin local lab setup directly into production.

---

## Section 12: Restarting the Lab and Common Problems

### After shutting down Docker Desktop

Restart Docker Desktop and the existing cluster if required. For Minikube, run minikube start.

```bash
kubectl config current-context
kubectl get nodes
kubectl get pods -n argocd
kubectl get pods -n nginx-demo
```

In two separate terminals, run:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

```bash
kubectl port-forward svc/nginx-service -n nginx-demo 9090:80
```

You do not need to reinstall if the cluster's resources and data still exist. Stopping Docker is different from deleting a cluster.

### Troubleshooting

| Problem | First thing to check |
|---|---|
| kubectl not connecting | Docker, cluster running, current context. |
| Argo CD Pods Pending | CPU/memory availability and Pod events. |
| Can't log in | Initial admin Secret and server readiness. |
| ComparisonError | Git repository address, branch, path and access. |
| OutOfSync | Diff in the UI, sync policy and Git polling. |
| Degraded / ImagePullBackOff | Pod status, registry connectivity and image tag. |
| localhost page not working | Port-forward terminal, Service, ready Pods and port 80. |

Helpful commands:

```bash
kubectl describe application nginx-demo -n argocd
kubectl get events -n nginx-demo --sort-by=.lastTimestamp
kubectl describe pods -n nginx-demo
kubectl logs deployment/nginx-demo -n nginx-demo
```

---

## Conclusion: What Did We Actually Learn?

Kubernetes keeps an application running. Argo CD keeps the approved Kubernetes configuration in sync with Git.

Our entire GitOps workflow was driven by changes to the desired state:

```mermaid
flowchart LR
    A[Change configuration] --> B[Commit and push]
    B --> C[Argo CD compares desired and live state]
    C --> D[Reconciles Kubernetes]
    D --> E[Observe health and sync]
```

| Experiment | What it proved |
|---|---|
| First deployment | Argo CD can create and manage an application from Git. |
| Change Nginx image | Auto-sync deploys Git changes without manual apply. |
| Scale manually from 2 to 4 | Self-healing corrects cluster drift. |
| Delete Service YAML | Prune deletes the managed Service. |
| Restore the previous image | Git can drive a rollback. |

### Hands-on completion checklist

- [ ] I understand why normal Kubernetes deployments can drift from Git.
- [ ] I can explain GitOps and the Argo CD reconciliation loop.
- [ ] I created and pushed the three YAML files.
- [ ] I installed Argo CD and logged in.
- [ ] My Nginx Application became Synced and Healthy.
- [ ] I verified the new image version after pushing to Git.
- [ ] I observed self-healing.
- [ ] I observed pruning and restored the Service.
- [ ] I rolled back the image.
- [ ] I can explain how CI and Argo CD work together.

If all of those are done, you have completed the foundational Argo CD hands-on lab. The natural next step is integrating these same concepts with your Jenkins or GitHub Actions pipeline.

### References

- [VS Code Source Control](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [Publishing GitHub repositories from VS Code](https://code.visualstudio.com/docs/sourcecontrol/repos-remotes#_publish-to-github)
- [Argo CD official getting started guide](https://argo-cd.readthedocs.io/en/stable/getting_started/)
- [Application specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/)
- [Automated sync, pruning and self-healing](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Argo CD architecture](https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/)
- [Official Nginx Docker image](https://hub.docker.com/_/nginx)
- [Nana's original GitOps demo](https://gitlab.com/nanuchi/argocd-app-config)
