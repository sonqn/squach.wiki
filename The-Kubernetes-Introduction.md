![image](https://github.com/user-attachments/assets/6054151f-1e20-4810-ae57-0e2a695337df)
# What is Kubernetes?

Kubernetes, also referred to as K8s, is an open-source system for automating the deployment, scaling, and management of containerized applications. The name itself comes from the Greek word for “helmsman,” the person who steers a ship — fitting, because Kubernetes is designed to steer and manage containers across a fleet of machines.

But why is this necessary?

As developers, we write code in various languages (JavaScript, PHP, Python, etc.). Once that code is written, we face the challenge of deploying it in a live environment that users can access. Before the cloud era, developers had to deal with physical servers, manually set up dependencies, and maintain them over time — a slow, error-prone, and expensive process.

Let’s explore how Kubernetes came to be, by first understanding the problem it was designed to solve.

# The Evolution of Deployment

Before Kubernetes, deploying software was not as straightforward as pushing code from your local machine to a live server. The traditional way involved buying physical servers (either on-premises or rented), manually installing dependencies, and ensuring that everything worked in a consistent environment. This process had many challenges, such as:

1. Manual Setup: Developers had to configure everything themselves on the server — from setting up databases like PostgreSQL or Redis, to ensuring the correct versions of the software were running.
2. Consistency: Code would often work perfectly on a developer’s local machine but fail on the server due to different configurations, operating systems, or dependency versions. This gave rise to the classic joke, “It works on my machine!”
3. Scaling: If your application became successful, you’d need to manually add more hardware or servers, configure load balancers, and manage traffic. This was time-consuming and costly.

## Monolithic Applications
Traditionally, applications were built as monoliths — large, self-contained units where all components are tightly coupled. Imagine an application that handles user authentication, data processing, logging, and reporting all in one big codebase.
![image](https://github.com/user-attachments/assets/3b59b83b-3ea1-417f-a80a-383ec16d9285)

The Problem: Scaling specific parts of a monolithic application is challenging. Suppose during the year-end, your reporting feature is heavily used, but other parts of the application remain under normal load. Since everything is tied together, you can’t scale just the reporting component — you have to scale the entire application, which is inefficient and costly.

To address these issues, the industry began adopting cloud computing. Services like AWS (Amazon Web Services) allowed developers to rent virtual servers rather than buy physical machines. But even with the cloud, setting up environments, scaling applications, and maintaining consistency across different environments remained challenging. AWS provided tools like Elastic Container Service (ECS), but these tied us to specific vendors, leading to vendor lock-in.

## Microservices Architecture
Enter microservices. This architecture breaks down applications into smaller, independent services that can be developed, deployed, and scaled separately.

Benefits:

Scalability: You can scale individual components based on demand.
Flexibility: Teams can work independently on different services.
Resilience: If one service fails, others can continue functioning.
Example: With Microservices, you can scale your reporting service independently during peak times without affecting other parts of your application.

Containers were the next big breakthrough.
![image](https://github.com/user-attachments/assets/c7906966-342d-4d66-918b-b229ea7f5c20)
![image](https://github.com/user-attachments/assets/4aa4419f-8a3e-495a-8c27-3f4ccc115c9c)

# The Rise of Containers and Kubernetes
A container is a lightweight, standalone package of software that includes everything needed to run an application: the code, runtime, libraries, and dependencies. Unlike virtual machines, containers don’t require a full operating system, which makes them much smaller and more efficient. This solved many problems, including consistency across environments. Whether you run a container on your local machine, a cloud server, or a data center, it behaves the same way.

However, containers alone weren’t enough. As developers started using more containers, managing them became complex. This is where Kubernetes steps in — it’s a tool that automates the management, scaling, and deployment of containers.

Kubernetes was originally developed by Google and is now maintained by the Cloud Native Computing Foundation (CNCF). Kubernetes automates tasks like:
- Container orchestration: Managing multiple containers across different machines.
- Load balancing: Distributing traffic across containers.
- Self-healing: Restarting containers that fail.
![image](https://github.com/user-attachments/assets/75ae833c-e1ad-4262-9f33-4ad9ca87c702)

Let’s break down how Kubernetes evolved to solve these problems.

# The History of Kubernetes
Kubernetes’ story begins at Google, which ran massive data centers filled with containers. In the early 2000s, Google developed an internal tool called Borg, which managed the scheduling and deployment of containers across its infrastructure. Borg laid the foundation for what would become Kubernetes.
![image](uploads/fdaa82736b195095d5a3cf4d20c4ae43/image.png)
In 2014, Google decided to open-source a new system, Kubernetes, based on the lessons learned from Borg but built from the ground up. It was donated to the CNCF, and has since become the de facto standard for container orchestration.

The reason Kubernetes is so popular today is that it abstracts away the complexity of managing containers across multiple environments, whether on-premises, in the cloud, or across hybrid environments. It is designed to be cloud-agnostic, meaning it works on any cloud provider — AWS, Google Cloud, Azure, or even your local data center.
# Kubernetes Architecture Explained
To make sense of Kubernetes’ architecture, let’s use a football (soccer) team as an analogy.

## The Team Setup
- Coach (Control Plane): Makes strategic decisions, decides who plays, and adjusts tactics.
- Players (Worker Nodes): Execute the game plan on the field.
- Substitutes (Pods/Containers): Players who can be brought on if needed.
- Referee (API Server): Ensures the rules are followed and communicates between coach and players.
## During the Game
- If a player gets injured (a container fails), the coach decides which substitute to send in (Kubernetes schedules a new pod).
- The coach constantly monitors the game and adjusts tactics (Kubernetes ensures the desired state is maintained).
- Communication between the coach and players is crucial (the API Server facilitates communication between components).
![image](uploads/384ff2e43915ee28dc359519bc2ea18f/image.png)
Now, let’s map our football analogy to the actual components of Kubernetes.
![image](uploads/44e8a86c9cc648e07fa36a8d702e774a/image.png)
## Control Plane Nodes
The Control Plane is the brain of the Kubernetes cluster. It makes decisions about scheduling, scaling, and maintaining the desired state.

They are highly available.
![image](uploads/6112904e35f3025ac3682d2ed26bedeb/image.png)
**Characteristics:**

- Highly Available: It’s recommended to have 3–5 control plane nodes.
- Leader Election: One node acts as the leader, others as followers. If the leader fails, a new leader is elected.
- Avoiding Split Brain: An odd number of nodes helps prevent situations where the cluster can’t reach a consensus.
**Split Brain Scenario:**

- With an even number of nodes (e.g., 4), a network partition could split the cluster into two groups of two.
![image](uploads/b6589c602fed052f103a0ffc891d119b/image.png)
- Neither group has a majority, leading to a stalemate where no decisions can be made.
- With three nodes, if one fails, the remaining two can still form a majority.
- Having an odd number of nodes just makes it easier to avoid deadlock, but even-numbered clusters still work as long as a majority can be reached.

## Key Concept: Quorum and Leader Election
**Quorum:** This is the minimum number of nodes that need to agree on an action for it to proceed. It’s typically more than half of the nodes (to prevent split-brain).

**Leader Election:** Out of the nodes that are part of the quorum, one is chosen as the leader (coordinator), and only the leader makes decisions about the cluster’s state (e.g., scheduling pods).
![image](uploads/76018622665bb4286dc64b34c5db7f3a/image.png)
## Three Control Plane Nodes
**Election Process:**

- We have 3 nodes: Node A, Node B, and Node C.
- The cluster needs 2 nodes (a majority of 3) to agree on who the leader is.
- A leader is elected through communication (via Raft, etcd consensus, etc.).
**Scenario:** One Node Fails (e.g., Node A)

- Nodes B and C can still communicate and form a quorum (majority).
- Since they are the majority, they can agree on leadership and keep the cluster running.
- Node A, if isolated, cannot make decisions because it’s not part of the quorum (it’s only 1 out of 3 nodes).
**What Happens in a Partition?**

- If Node A is isolated, Nodes B and C will elect one of them as the leader, and the cluster remains functional.
- Node A won’t try to make changes because it knows it’s not in the quorum.
![image](uploads/41be6c289e97279d2437c1bc799acced/image.png)
If the leader goes down they elect a new one.
![image](uploads/088f0d0e0db94ee46261915cb370177b/image.png)
Every Control Plane is self-sufficient so anyone can be a leader.

## Hosted Kubernetes Control Plane
Cloud providers offer managed Kubernetes services where they handle the control plane’s availability and maintenance.
![image](uploads/40d1211a391a9707183cf25b2f4e4dbd/image.png)
**Examples:**

- AWS Elastic Kubernetes Service (EKS)
- Azure Kubernetes Service (AKS)
- Google Kubernetes Engine (GKE)
**Benefits:**

- Managed Infrastructure: Providers handle updates, scaling, and availability.
- Highly Available Endpoints: Ensures your control plane is always reachable.
### Interacting with the Control Plane
Everyone — users, administrators, and even internal components — interacts with Kubernetes through the API Server.

**1. kube-apiserver**

**Role:**

**- Frontend to the Control Plane:** It’s the primary interface for all operations.
**- Exposes RESTful APIs:** Accepts requests to create, update, delete, and retrieve resources.
**- Consumes JSON/YAML:** Processes manifest files to understand desired state.

**Why It’s Important:**

- All components communicate through the API Server.
- Ensures consistent state across the cluster.
![image](uploads/6d4215eea1d3331c9be31195e0f5ada8/image.png)

**2. Cluster Store (etcd)**

Think of etcd as the cluster’s memory — it’s where all the state and configuration data is stored. If we want good performance then we should look for cluster store .

**Key Features:**

**- Persists Cluster State:** Stores configurations, secrets, service discovery details.
**- Key-Value Store:** Efficient for reading and writing configuration data.
**- Performance is Critical:** Slow performance here can bottleneck the entire cluster.
**- Recovery Plans:** Backups are essential to prevent data loss.

**Why etcd Matters:**

- If etcd fails, the control plane loses its memory.
- All control plane nodes connect to the same etcd cluster.

![image](uploads/2e27cf8b65009855a6a0554d68ef53f7/image.png)

**3. kube-controller-manager**
Controllers in Kubernetes ensure that the cluster’s actual state matches the desired state.

**Role:**

**Controller of Controllers:** Manages various controller loops.

- **Node Controller:** Manages node availability.
- **Deployment Controller:** Handles scaling and updates of deployments.
- **Endpoints Controller:** Manages service endpoints.
- **Watch Loops:** Continuously watches for changes and acts accordingly.

**Reconcile State:** Adjusts resources to match the desired state.

**Analogy:**

- Just like assistant coaches handle specific areas (defense, offense), controllers manage specific resources.
![image](uploads/f726e9e0a3a296806ba4d4326cca633f/image.png)

**4. kube-scheduler (The Strategist)**
The scheduler decides which pods run on which nodes based on resource availability and constraints.

**Role:**

**Watches API Server for New Pods:** Looks for pods that haven’t been assigned to a node.

**Assigns Tasks to Worker Nodes:** Determines the best node for a pod.

**Factors Considered:**

- **Affinity/Anti-Affinity:** Preferences about which pods should or shouldn’t be placed together.
**- Constraints:** Resource limits, node labels.
**- Taints and Tolerations:** Nodes can repel certain pods unless they tolerate the taint.
**- Resource Availability:** CPU, memory, and other resources.

**Analogy:**

- The strategist decides which players (pods) should play on which positions (nodes) to maximize team performance.

## Overview

![image](uploads/ef94b7cd8738d18d3b69864072b97648/image.png)

Let’s briefly recap how Kubernetes is structured.

**- Control Plane:** The brain of the cluster that makes decisions about the cluster’s overall state.
**- Worker Nodes:** The machines (physical or virtual) where your applications (containers) actually run.

### Worker Nodes: The Workhorses of Kubernetes

Worker Nodes are the servers that run your containerized applications. They receive instructions from the Control Plane and execute them. Each Worker Node contains several key components:

**1. kubelet
**2. Container Runtime**
**3. kube-proxy**

![image](uploads/6f4f1eddf825d84e69d4b37a25bd7fef/image.png)

Let’s explore each of these components in detail.

### 1. kubelet: The kubernetes Agent

**What is kubelet?**

_kubelet_ is the main Kubernetes agent that runs on each Worker Node. Think of it as the node's personal assistant that takes care of all Kubernetes-related tasks.

**Responsibilities of kubelet:**

**- Registers the Node with the Cluster:** When a new Worker Node joins the cluster, kubelet helps register it with the Control Plane.
**- Watches the API Server for Work:** It continuously monitors the Control Plane (via the API Server) for any tasks assigned to its node.
**- Executes Pods:** When the Control Plane schedules a Pod to run on a node, kubelet is responsible for starting and managing that Pod.
**- Reports Back to the Control Plane:** It sends regular updates about the node’s status, including resource utilization and the health of the Pods running on it.

**Example Scenario:**

**- Deployment:** You deploy an application that requires 5 replicas.
**- Scheduling:** The Control Plane decides that one of the Pods should run on Node A.
**- Execution: **kubelet on Node A receives this instruction and uses the container runtime to start the Pod.
**- Monitoring:** kubelet keeps an eye on the Pod. If it crashes, kubelet reports this back to the Control Plane and attempts to restart it.

![image](uploads/da4d28f4df5f7ccde756fa24eb490233/image.png)

##### **Key Point:**

**- kubelet Doesn’t Run Containers Directly:** It delegates the actual container operations to the container runtime (more on this next).

**Kubernetes & Kubelet actually don’t know how to run the containers, that’s where container-runtime comes into play.**

### **2. Container Runtime: The Engine Running Your Containers**

**What is the Container Runtime?**

The container runtime is the software that actually runs the containers. Kubernetes supports several container runtimes, such as Docker, containerd, and CRI-O.

**Responsibilities of the Container Runtime:**

**- Pulls Container Images:** Fetches the necessary images from container registries.
**- Starts and Stops Containers:** Handles the lifecycle of containers based on instructions from kubelet.
**- Manages Container Networking:** Sets up networking interfaces for containers, including assigning IP addresses to Pods.


**Why is the Container Runtime Important?**

**- Abstracts Container Operations:** It provides a standard way to manage containers, so kubelet doesn't need to know the specifics of how containers are run.
**- Ensures Consistency:** By using standard interfaces (like the Container Runtime Interface or CRI), Kubernetes can work with different container runtimes seamlessly.

**Example Scenario:**

**- Instruction:** kubelet tells the container runtime to start a container using the image nginx:latest.
**- Action:** The container runtime pulls the image if it’s not already cached, creates the container, and starts it.
**- Networking:** It sets up the network interfaces so that the container can communicate with other containers and services.
![image](uploads/4842e561a1953f3ec780f5db2054ecf6/image.png)
### **3. kube-proxy: The Networking Glue**

**What is kube-proxy?**

kube-proxy is a network proxy that runs on each Worker Node. It manages the networking rules on the node, ensuring that network traffic is correctly routed to and from the Pods.

**Responsibilities of kube-proxy:**

- Network Routing: Sets up networking rules using iptables or IPVS to direct traffic to the appropriate Pods.
- Service Abstraction: Provides a stable IP address and DNS name for services, even as the underlying Pods change.
- Load Balancing: Distributes traffic across multiple Pods for a service.

**Why is kube-proxy Important?**

- Stable Communication: Even if Pods are added or removed, services remain accessible via the same IP and port.
- Transparency: Applications don’t need to know the details of the underlying network — they communicate through services provided by kube-proxy.

**Example Scenario:**

- Service Creation: You create a Service called my-service that targets Pods with the label app=myapp.
- Routing Setup: kube-proxy sets up rules so that any traffic to my-service is forwarded to one of the Pods matching the label.
- Pod Changes: If a Pod is added or removed, kube-proxy updates the routing rules accordingly.

![image](uploads/815d61e046d029a18aee9fc335e28025/image.png)
![image](uploads/43f7644c5967cb5b7721a39d99f0b434/image.png)

### Understanding Through an Analogy

Imagine a restaurant kitchen:

**- Head Chef (Control Plane):** Decides what dishes need to be prepared.
**- Line Cook (kubelet):** Receives orders from the head chef and coordinates the cooking process.
**- Cooking Appliances (Container Runtime):** The tools (stove, oven) that actually cook the food.
**- Waiter (kube-proxy):** Ensures that the dishes reach the correct tables.

This analogy shows how each component plays a vital role in delivering the final product — in our case, running applications.

**Declarative Model in Kubernetes:**

![image](uploads/3f1d8ce053fbe130e9f2a6c9319c7481/image.png)
Kubernetes operates on a declarative model. This means that instead of telling Kubernetes how to accomplish something step by step (imperative model), you simply declare what you want to happen, and Kubernetes will figure out how to make it happen. The key here is that you define the desired state of your application or infrastructure, and Kubernetes ensures that the current state matches the desired state.

For example, in Kubernetes, you might create a YAML configuration file that describes a Deployment. You specify the number of replicas (instances of your application) that you want running, the container image to use, and any other configurations. Here’s what that might look like:

```apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 6
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app-container
        image: my-app-image:1.0
        ports:
        - containerPort: 80
```
![image](uploads/d7e7cd3b55932d68540e677b0c9eeadf/image.png)
In this example, you’re declaring that you want 6 replicas of my-app to be running.

### **Desired State vs. Observed State:**

Kubernetes is obsessed with making sure that the observed state (the actual state of the system) matches the desired state (what you’ve declared in your YAML configuration).

**- Desired State:** What you want the system to look like. For example, 3 replicas of an application.
**- Observed State:** The current reality of the system. For example, if only 2 replicas are running due to a failure.

Kubernetes constantly monitors the system, comparing the observed state to the desired state. If there’s a mismatch, Kubernetes will take action to bring the system back into alignment with the desired state.

![image](uploads/b6dba295818c17c9cf9d1eea5bdc04e5/image.png)

**How Kubernetes Matches the Desired State:**

Let’s say you’ve declared in the YAML file that you want 3 replicas of a specific app running, but one of the Pods crashes, leaving only 2 Pods running. Kubernetes will detect that the observed state (2 Pods) doesn’t match the desired state (3 Pods). Kubernetes is obsessed with matching desired state and observed state.

Kubernetes will automatically create a new Pod to bring the number of running replicas back to 3, ensuring that the system matches the desired state again. This process is known as self-healing, and it’s one of Kubernetes’ most powerful features.

You’ve declared that you want 3 replicas of your app, but let’s assume one of the Worker Nodes crashes, and as a result, one of the Pods is lost. Here’s how Kubernetes responds:

**1. Detection:** Kubernetes’ control plane detects that only 2 replicas are running.
![image](uploads/a59bc6b984e5a4542eaed8489884f6e6/image.png)
a. ** Self-Healing:** It notices that the desired state (3 replicas) is not being met.
b.** Action:** Kubernetes schedules a new Pod on one of the healthy Worker Nodes to restore the system to the desired state.
![image](uploads/f479e6f7226471cf0312245a61b2dc42/image.png)
This is happening continuously in Kubernetes, and it’s the reason why Kubernetes is able to maintain high availability and resilience.

It will always look to match current state with desired state

![image](uploads/3597848282377cf3e7b29e9d9f4ac946/image.png)

**Scaling with the Declarative Model:**

Another benefit of the declarative model is that it makes scaling applications easy. If you need to scale up your application because it’s getting more traffic, you can simply update your configuration file to declare that you want more replicas:
```bash
kubectl scale deployment my-app --replicas=6
```

Kubernetes will automatically create the additional Pods to match the new desired state of 6 replicas. Conversely, if traffic decreases and you no longer need as many replicas, you can scale down by declaring fewer replicas.

**Worker Node Assignment:**

When Kubernetes fires up new Pods, it schedules them on Worker Nodes based on available resources, affinity rules, and other constraints. Each Worker Node runs a few key components that make this possible:

**- kubelet:** This is the main Kubernetes agent running on each Worker Node. It communicates with the control plane, ensuring that the Pods are running as expected on the node.
**- Container Runtime:**This is responsible for pulling container images and running them inside Pods.
**- kube-proxy:** Handles networking for Pods, ensuring that traffic is routed correctly to and from the Pods.

When a new Pod is needed to match the desired state, Kubernetes checks which Worker Node has enough capacity, schedules the Pod, and the kubelet on that node ensures the Pod is created and running.

### The Mighty Pod: Kubernetes’ Building Block for Containerized Applications

When deploying applications on Kubernetes, the most fundamental concept you’ll encounter is the Pod. Understanding Pods is key to grasping how Kubernetes manages containerized applications. In this part, we’ll walk through what makes Pods special, how they operate, and why they’re indispensable to Kubernetes.

**Pods: The Atomic Unit of Kubernetes**

In various platforms, the atomic unit of deployment differs:

- In VMware, it’s the **Virtual Machine.**
- In Docker, it’s the **Container.**
- In Kubernetes, it’s the **Pod.**

![image](uploads/85eaeecbd7d55f052076c5af2bdbdb7d/image.png)

A **Pod** is the smallest, most basic deployable object in Kubernetes. It represents a single instance of a running process, usually encapsulating one or more containers. Unlike Docker, where you can run a container directly, Kubernetes mandates that every container must be deployed within a Pod.

**Why Can’t We Deploy Containers Directly on Kubernetes?**

Kubernetes enforces a container deployment model where each container must run inside a Pod. A container without a POD in Kubernetes is a “naked” container and K8s has pretty strict views on nudity. Pods provide containers with a structured environment to function as a unit, sharing the same network and storage. Kubernetes strictly requires this structure, as it’s crucial for networking, scaling, and managing containers at scale.

![image](uploads/2d58d3df618b2f1329684b8feeae5ee6/image.png)

**What is a Pod, Technically?**

From a technical standpoint, a Pod is a shared execution environment that containers run within. An execution environment is essentially a bundle of resources (like IP addresses, ports, file systems, and more) that containers need to operate.
                 ![image](uploads/65588b180e8ca1a2c45216967c0a4ca5/image.png)
                 Containers running in the POD share this environment container

Containers within a Pod share:

**- Networking:** They share an IP address and ports. Containers within the same Pod can communicate with each other via localhost.
                 ![image](uploads/ec02798c55894c515a8ed7fca07ed8be/image.png)
                 From outside we can use the port to access the containers
                 ![image](uploads/d28ed177dbd52d5c5ffc54cbd83f79fc/image.png)
                 From inside both containers can talk to via localhost

**- Storage:** They can share storage volumes, allowing them to access and manage files together.
![image](uploads/80b4aa81fc2082105c975e4bd669b9b8/image.png)

This shared environment enables efficient and cohesive application management. For example, in a Pod containing multiple containers, one container might handle logging while the other handles the main application logic.

### Pod Configurations: Single and Multi-Container Pods

A Pod generally contains a single container, but in specific use cases, it can host multiple tightly coupled containers.

**Single-Container Pods**

This is the most common setup. A single container within a Pod means straightforward deployment and easy scaling. Each container is encapsulated in its own Pod, which Kubernetes can independently scale as needed.

**Multi-Container Pods**

Multi-container Pods are rare and typically used when you have two containers that must run together. For instance, one container might handle the application’s main logic, while another could handle tasks like proxying, data caching, or logging.
![image](uploads/568dfc93f70c6b3d45ea178db729602c/image.png)
> **Example:** One container might act as a helper container, decrypting data traffic before sending it to the main application container.
![image](uploads/61e94ce1d014cd852954177afe4a0c8e/image.png)
**Scalability Considerations**

While multiple containers in a Pod can share resources, they are not as scalable. Deploying one container per Pod is usually preferred, as Kubernetes can better scale, monitor, and manage these units individually.
![image](uploads/a8207504cd05c615c0caeb9815d9ce6e/image.png)
**Lifecycle of a Pod: Phases and Mortality**

Pods are not immortal. They go through phases:

1. **Pending:** The Pod is being created but not yet running.
2.** Running:** The Pod is up and running, with all containers operating as expected.
3. **Succeeded/Failed:** The Pod has completed its task, either successfully or unsuccessfully.
![image](uploads/eddb41c38a5c2ea2cd6fbd4fafed3463/image.png)

If one container in a Pod fails, Kubernetes will attempt to restart it. However, if the Pod as a whole cannot be recovered, Kubernetes will terminate it and create a new Pod to replace it.

> Pods are transient; they’re designed to come and go. If you need stability, Kubernetes offers higher-level constructs like Deployments and Services for persistence.

**The Role of Pods in Kubernetes: Why Not Just Use Containers?**

Pods offer Kubernetes the ability to:

**- Manage container lifecycles:** Kubernetes can track a Pod’s health and restart it when necessary.
**- Annotate with metadata:** Pods can carry metadata, such as labels and annotations, allowing Kubernetes to group and manage Pods based on criteria like version, environment, or role.
**- Enforce resource policies:** Kubernetes can assign CPU and memory limits at the Pod level, ensuring resource quotas are met.
**- Co-schedule containers:** For multi-container Pods, Kubernetes can ensure containers run together in the same execution environment.

**Stable Networking with Kubernetes Services**

One significant limitation of Pods is their ephemeral IP addresses. When a Pod dies and is replaced, its IP changes. If users or other applications rely on direct IP addresses to access Pods, this instability would be a huge problem. Kubernetes solves this with **Services.**

                   ![image](uploads/ebc8099a5c31a9f84585395e700fe131/image.png)
                   _If this pod dies then another pod will come up (see the below image)_
                   ![image](uploads/3ae406e54919cbe58fd6c5fa5f54176a/image.png)
                   _This is the new pod with a different IP address_
Even if we scale the application all the pods comes up with new IP address.
![image](uploads/595a4e08fa209a85b9e0a74d202f0954/image.png)
If we scale down then we have to remove the PODS with IPs that the customers might be using so we can’t be dependent on PODS IPs.
![image](uploads/6ce877c6549907a60cc59aff68f7be8c/image.png)

We don’t want to code intelligence into the App to track something like IP churn ( IP churn refers to the frequent changing of IP addresses within a dynamic environment ).

**Service: The Solution for Stable IPs and Load Balancing**

A Service in Kubernetes provides a stable, fixed endpoint for a set of Pods, even as those Pods are replaced or scaled. Services watch over the Pods, automatically updating their lists of active, healthy Pods to route traffic reliably.

**Key features of Services:**

**- Stable IP and DNS:** Services provide a constant IP and DNS name, ensuring that clients can always reach the application without worrying about Pod IP churn.
**- Load Balancing:** Services distribute traffic evenly across healthy Pods, balancing the load and preventing any single Pod from becoming overwhelmed.
**- Label-Based Routing:** Services use labels to identify and group Pods. For example, a service might route traffic to all Pods labeled version: 1.3. When new versions are released, simply updating the labels keeps traffic routing smooth.
![image](uploads/15a932bc699721be2149a456c25c4214/image.png)
         Stable name & IP never changes

If one of the pods dies it gets replaced by another. The service is watching and it updates it’s list of valid healthy pods.
![image](uploads/b050d5781239b0a8e69d4c2bbfbbb933/image.png)

**But how services balance the loads**

Labels: In Kubernetes, labels are key-value pairs attached to objects like Pods, Nodes, and Services. They serve as metadata that allows Kubernetes to organize, select, and manage resources dynamically. Labels are a simple yet powerful feature that enables Kubernetes to make routing, load balancing, and even upgrades much more manageable and flexible.

Here’s a breakdown of how labels work and why they’re so essential:

**1. Identifying and Grouping Pods**

- Labels allow you to group Pods (or other resources) with specific identifiers. For instance, imagine you’re running multiple versions of a backend service — v1.3 and v1.4. You can add labels to these Pods like:
![image](uploads/696d32d900099dc0bc64f86b1dfa7023/image.png)
Currently the service is using label or version 1.3 for the users

As soon as a different label comes it redirects the traffic

![image](uploads/926bba2ac6dedf4c73a1bc0832812e67/image.png)

If you need to update or route traffic specifically to v1.4 of the backend, you can simply select Pods with the version: v1.4 label.

### Selective Traffic Routing Using Labels

- Kubernetes Services can use labels to send traffic to specific groups of Pods, a technique often called label-based service discovery. For example:
- A Service can be configured to only send traffic to Pods with the version: v1.4 label.
- If you want to perform a gradual rollout of a new version, you might initially send a fraction of the traffic to v1.4 while the majority still goes to v1.3.
- As confidence in the new version grows, you can update the Service to send more traffic to v1.4 until eventually retiring the older v1.3.
![image](uploads/8c4f76af66877cadb92c2f8d3183cf34/image.png)

**Rolling Updates with Labels**

- Labels also make rolling updates much smoother. During a rolling update, new Pods with a different label (e.g., version: v1.4) are brought up alongside the existing ones (version: v1.3). The Service routes traffic to both versions until the update completes.
- When you’re ready to fully switch to v1.4, you simply adjust the labels on the Service to stop pointing to v1.3. This gradual transition minimizes downtime and allows you to control the update process safely.

**Fine-grained Control Over Scaling and Load Balancing**

- Since Kubernetes can scale Pods up and down based on labels, it’s easy to scale specific components of your application independently.
- For instance, if you know that your frontend experiences a heavy load during certain times of the day, you can apply a label like tier: frontend to those Pods. When demand spikes, Kubernetes can scale the frontend Pods separately from other components.

**Simplifying Complex Deployments with Label Selectors**

- With label selectors, you can create logical groupings of resources in Kubernetes. For example:
- Suppose you have both dev and prod versions of your app running in the same cluster. You can assign each environment a env: dev or env: prod label.
- When setting up monitoring or logging, you might only want to observe the production environment. By selecting only Pods labeled with env: prod, you can limit your queries to just those resources.

**Game-Changing Deployment with Controllers**

While Pods and Services are powerful, Kubernetes doesn’t expect you to manage them directly. Instead, Kubernetes offers controllers to manage Pods at a higher level.

![image](uploads/2a483d7c23d7c6a6b37861e1f67cdf36/image.png)

**Deployment Controller: The Workhorse of Stateless Applications**

A **Deployment** is a higher-level resource that manages Pods. It’s designed to handle stateless applications, offering features like:

- Self-Healing: If a Pod fails, the Deployment automatically replaces it to maintain the desired number of replicas.
- Scaling: You can easily increase or decrease the number of Pods by updating the Deployment.
- Rolling Updates: Deployments allow you to roll out new versions gradually, ensuring minimal downtime.
- Rollback: If something goes wrong during an update, you can revert to a previous state.

### Other Controllers

- StatefulSet (STS): Used for stateful applications where ordering and stable identities are crucial (like databases).
- DaemonSet (DS): Ensures that a single Pod runs on each Node, typically for system-wide jobs like logging or monitoring.
- CronJob: For time-based, short-lived jobs, such as nightly data processing.


**Deployment Lifecycle: Matching Desired State with Observed State**

A Deployment defines the desired state of your application, including the number of replicas you want to run. Kubernetes, through its controllers, continuously monitors the system to ensure the observed state matches this desired state. If there’s a discrepancy, like a Pod crashing, the Deployment controller will intervene, spinning up a new Pod to maintain the expected state. It also watches API Server for new Deployments and then implements them.
![image](uploads/8969ccf0882d5e51519ab6e254ce6f53/image.png)
If we want 4 replicas up & running then we define in a YAML file & throw at the API Server

**Example Deployment YAML:**

Here is a basic deployment configuration in YAML:
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 4
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app-container
        image: my-app-image:1.0
        ports:
        - containerPort: 80
```

This YAML tells Kubernetes to deploy four replicas of my-app. If any of these Pods fail, Kubernetes will replace them to ensure that four replicas are always running.
![image](uploads/1551711b31f542c3dbd4733b434bb89e/image.png)
![image](uploads/f2df457d9d04e96095533b0aad22111a/image.png)
                      If a POD dies then it deploys a new pod (see below image)
![image](uploads/004084080e6097e628593e30454c3e6e/image.png)
                      Controller is obsessed to match the desired state

To summarize:

- **Pods** are the atomic units of deployment in Kubernetes, representing single or multi-container environments with shared networking and storage.
- **Services** provide stable networking, enabling reliable access to applications without worrying about the ephemeral nature of Pods.
- **Controllers** (like Deployments) take the heavy lifting out of managing Pods, ensuring high availability, scalability, and resilience.


In Kubernetes, the Kubernetes API and the API server are core components that provide a unified interface to interact with and manage the entire Kubernetes ecosystem. Kubernetes is fundamentally an API-driven platform, where almost everything is represented as an object in its API, and kubectl (Kubernetes command-line tool) is the primary interface we use to interact with these objects. Let’s break down each of these elements in detail to understand their roles and how they work together.
![image](uploads/c96ccaa63ba046b7c6bea9fe66c50bee/image.png)

### 1. The Kubernetes API: The Heart of Kubernetes

- The Kubernetes API acts as the central management layer for all interactions with a Kubernetes cluster. Every action you perform — whether creating, scaling, or deleting a Pod, Deployment, or Service — happens through the Kubernetes API.
- Kubernetes follows a RESTful API model, which means you can interact with it programmatically over HTTP, typically using JSON or YAML formatted requests. This makes Kubernetes highly accessible for automation and scripting.

![image](uploads/2790fe0eeb502921000dc8933b84e79c/image.png)

**Why is Everything an API Object?**

- Unified Control: By treating every component as an API object, Kubernetes can apply a consistent set of tools and operations across diverse workloads and resources. Whether you’re managing network policies, storage volumes, or Pods, all interactions go through the same API.
- Declarative Configuration: Kubernetes lets you declare your desired state (like a certain number of replicas or specific networking rules) in a configuration file (often a YAML file), which it then works to maintain. By using this declarative model, Kubernetes aims to ensure that the actual state of your cluster aligns with your defined configuration.
- Versioned API Objects: Every Kubernetes object (e.g., Pods, Deployments, ConfigMaps) exists as a structured representation within the API. Each of these objects has a defined API version (e.g., v1, apps/v1) to support compatibility as the platform evolves.

### The Kubernetes API Server: The Frontend to the Control Plane

- The API server is the main entry point to the Kubernetes control plane and is responsible for exposing the Kubernetes API to users, administrators, and other components. It acts as a gateway, allowing both internal and external clients to access the cluster.

**Functions of the API Server:**

- Authentication and Authorization: The API server handles authentication and authorization, making sure only authenticated users and services can interact with specific resources.
- Request Validation and Processing: It validates API requests and ensures they are well-formed and comply with the cluster’s policies. This protects the integrity of the cluster and its resources.
- Data Storage and State Persistence: The API server interacts with etcd (a key-value store) to persist the cluster’s state, including configuration, desired state, and runtime metadata.

The API server processes requests in a RESTful manner, consuming JSON or YAML as input. This means you can use standard HTTP operations (GET, POST, PUT, DELETE) to create, read, update, and delete resources in the cluster.
![image](uploads/b9a8c25c667615f7e19c34faca671921/image.png)

**Using kubectl to Interact with Kubernetes Resources**

**kubectl** is the command-line interface (CLI) that interacts directly with the Kubernetes API server. Every command you execute with kubectl translates to an API request to the API server, which then processes and applies the changes to the cluster.

**Common kubectl Commands:

Basic Operations:**


- kubectl get — retrieves resources.
- kubectl create — creates resources.
- kubectl apply — applies changes from configuration files (useful for declarative configuration).
- kubectl delete — deletes resources.
- kubectl edit — edits resources inline.

**Advanced Operations:**

- kubectl logs — retrieves logs from a container in a Pod.
- kubectl exec — executes commands inside a container running in a Pod.
- kubectl scale — adjusts the number of replicas for a Deployment or ReplicaSet.

**Declarative vs. Imperative:**

- **Declarative** (kubectl apply -f <file.yaml>): This approach is Kubernetes' preferred way to manage resources. You define the desired state in a YAML file and apply it, and Kubernetes ensures that the cluster matches this state.
- **Imperative** (kubectl create, kubectl delete, etc.): This approach directly issues commands to create or update resources, which may be faster for single changes but lacks the reproducibility and versioning of declarative configuration.

## Conclusion

Kubernetes is a powerful system that abstracts the complexity of managing containerized applications. By understanding its architecture and components, you can leverage its full potential to deploy, scale, and manage applications efficiently.

### Key Takeaways:

1. **Declarative Configuration:** Kubernetes operates on a declarative model, where you define the desired state (such as the number of replicas or specific configurations) in YAML files. Kubernetes works to continuously match the actual state to the desired state, providing a resilient, self-healing environment.
2. **Pods as the Atomic Unit:** In Kubernetes, the Pod is the smallest deployable unit, encapsulating one or more containers with shared resources. Containers within a Pod share an IP address and can communicate via localhost, making Pods ideal for tightly coupled microservices or helper containers.
3. **Control Plane Components:**

- **API Server:** The entry point for interacting with the Kubernetes cluster, processing requests and acting as the main interface for communication.
- **etcd:** A key-value store that maintains the cluster’s state, configuration, and metadata, ensuring data consistency across components.
- **Controller Manager and Scheduler:** These components manage and allocate resources, monitor health, and ensure the desired state is always met.

4. **Worker Nodes and kubelet:** Worker nodes run the actual application workloads, with kubelet acting as the agent that registers the node, manages Pod execution, and communicates back to the control plane.

5. **Networking with Services:** Since Pods have transient IPs, Kubernetes uses Services to provide stable networking. Services ensure that applications maintain consistent access points, balancing traffic and managing load across healthy Pods.

6. **High-Level Controllers:** Kubernetes controllers like Deployments, StatefulSets, and DaemonSets offer specialized management features, such as self-healing, rolling updates, and persistent storage for stateful applications.

7. **Labeling and Selector System:** Labels and selectors are powerful tools in Kubernetes for organizing and managing resources. They enable targeted updates, scaling, and network routing based on environment or version labels, helping to manage complex deployments.

8. **Scalability and Portability:** Kubernetes enables applications to scale seamlessly across environments, whether on-premise, on a public cloud, or in a hybrid setup. With hosted options like EKS (AWS), AKS (Azure), and GKE (Google Cloud), Kubernetes also provides managed solutions for simplified setup and maintenance.