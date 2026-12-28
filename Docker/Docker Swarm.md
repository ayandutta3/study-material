## I. Container Orchestration Fundamentals

### 1. What is Container Orchestration?

Container orchestration is the automated process of managing, deploying, scaling, networking, and monitoring containers across multiple machines.

In modern applications, a single application may consist of multiple microservices running inside separate containers.

Managing these containers individually becomes difficult when the application grows.

Container orchestration solves this problem by providing centralized management of containerized applications across a cluster of machines.

### Why is Container Orchestration Required?

Consider an insurance application consisting of the following microservices:

- Policy Service
- Customer Service
- Payment Service
- Notification Service
- Authentication Service
- Reporting Service

Each service runs in one or more Docker containers.

Without orchestration:
- Containers must be started and managed manually.
- Scaling requires manual intervention.
- Container failures require manual recovery.
- Traffic distribution becomes difficult.
- Managing containers across multiple servers becomes complex.

With orchestration, these operations can be automated.

### 2. Core Functions of Container Orchestration

**1. Deployment**

Automatically deploys multiple containers and services across a cluster.

**2. Scaling**

Increases or decreases the number of application instances based on workload.

Example:
- Normal traffic: 2 replicas.
- High traffic: 5 replicas.
- Low traffic: 1 replica.

**3. Resource Allocation**

Manages CPU and memory resources to ensure containers receive appropriate resources.

**4. Load Balancing**

Distributes incoming traffic across available application instances to prevent a single instance from becoming overloaded.

**5. Health Monitoring**

Continuously monitors the status of containers and services.

If a container crashes, the orchestrator detects the failure and schedules a replacement to maintain the desired state.

**6. Self-Healing**

Automatically restores the desired number of running container instances when failures occur.

**7. Service Discovery**

Allows services to discover and communicate with other services without manually maintaining container IP addresses.

**8. Rolling Updates**

Updates application versions incrementally to reduce downtime during deployments.

### 3. Popular Container Orchestration Platforms

| Platform | Description |
|---|---|
| Docker Swarm | Native orchestration solution provided by Docker |
| Kubernetes | Widely adopted container orchestration platform |
| Amazon ECS | AWS-managed container orchestration service |
| Azure Kubernetes Service (AKS) | Managed Kubernetes service from Azure |
| Google Kubernetes Engine (GKE) | Managed Kubernetes service from Google Cloud |

---

## II. Docker Swarm Overview

### 4. What is Docker Swarm?

Docker Swarm is Docker's native container orchestration solution.

It allows multiple Docker hosts to work together as a single virtual system called a Swarm cluster.

Using Docker Swarm, administrators can:
- Deploy applications across multiple machines.
- Scale services.
- Manage container replicas.
- Perform rolling updates.
- Distribute workloads.
- Automatically recover failed containers.
- Manage networking between services.

**In simple terms:** Docker Swarm allows you to manage multiple Docker hosts and their containers from a centralized control plane.

### 5. Docker Swarm Architecture

A Docker Swarm cluster consists of multiple nodes.

A node is an individual Docker Engine instance participating in the cluster.

There are two primary node roles:

1. Manager Node.
2. Worker Node.

### 5.1 Manager Node

The Manager Node acts as the control plane of the Swarm cluster.

Responsibilities:
- Accepts Docker Swarm commands.
- Maintains the desired cluster state.
- Schedules tasks across nodes.
- Manages services and replicas.
- Maintains cluster membership.
- Performs leader election.
- Manages the Swarm's internal state.

Manager nodes use the Raft consensus algorithm to maintain consistent cluster state.

### 5.2 Worker Node

The Worker Node acts as the execution environment for application workloads.

Responsibilities:
- Receives assigned tasks from managers.
- Executes containers.
- Reports task status.
- Communicates with the manager.

A worker node does not participate in Raft consensus and cannot manage the cluster.

### 5.3 Manager and Worker Architecture

Example: A Swarm cluster with three managers and two workers.

Manager Nodes:
- Manager 1 (Leader)
- Manager 2
- Manager 3

Worker Nodes:
- Worker 1
- Worker 2

The manager nodes maintain cluster state and schedule application workloads across eligible nodes.

**Important:** Manager nodes can also execute application tasks by default. They can be configured to run manager-only workloads by setting their availability to drain.

### 6. Core Docker Swarm Components

#### 6.1 Node

A Node is a Docker Engine instance participating in the Swarm cluster.

Each node can be:
- Manager.
- Worker.

#### 6.2 Service

A Service is the primary deployment abstraction in Docker Swarm.

It defines the desired state of an application.

A service configuration includes:
- Docker image.
- Number of replicas.
- Network configuration.
- Port publishing.
- Environment variables.
- Resource limits.
- Placement constraints.
- Update strategy.

Example:

```bash
docker service create \
  --name policy-service \
  --replicas 3 \
  nginx
```

This creates a service with three replicas.

#### 6.3 Task

A Task represents an individual unit of work assigned to a node by the Swarm scheduler.

A task runs a container based on the service definition.

Example:

A service with three replicas creates three tasks, each running an application container.

Important:
- A task is associated with a particular node.
- A task is designed to run one container.
- If a task fails, Swarm creates a replacement task to restore the desired state.
- A task is not restarted in place; a new task is scheduled.

#### 6.4 Container

A Container is the actual running instance of a Docker image.

The relationship is:

**Service → Task → Container**

Example:

Policy Service
- Task 1 → Container 1
- Task 2 → Container 2
- Task 3 → Container 3

### 7. Service vs Task vs Container

| Component | Description |
|---|---|
| Service | Defines the desired application state |
| Task | Individual execution unit assigned to a node |
| Container | Actual running application instance |

---

## III. Setting Up and Managing a Docker Swarm Cluster

### 8. Prerequisites

Before creating a Swarm cluster:

- Docker Engine must be installed on all machines.
- All nodes must be able to communicate over the network.
- Required firewall ports must be open.
- Nodes should have unique hostnames.
- Time synchronization should be configured.
- Manager nodes should have stable network connectivity.

### 9. Required Network Ports

Docker Swarm uses the following ports:

| Port | Protocol | Purpose |
|---|---|---|
| 2377 | TCP | Cluster management communication |
| 7946 | TCP/UDP | Node discovery and communication |
| 4789 | UDP | Overlay network traffic |

Port 4789 is used for VXLAN-based overlay networking.

If encrypted overlay networks are enabled, IP protocol 50 (ESP) may also be required between participating hosts.

**Important:** These ports should be restricted to trusted cluster networks rather than exposed publicly.

### 10. Initialize Docker Swarm

To initialize a Swarm cluster, execute the following command on the machine that will become the first manager.

```bash
docker swarm init --advertise-addr <IP>
```

Example:

```bash
docker swarm init --advertise-addr 192.168.1.10
```

Explanation:
- docker swarm init: Initializes Swarm mode.
- --advertise-addr: Specifies the IP address that other nodes use to communicate with this manager.

After initialization:
- The machine becomes a manager node.
- A Swarm cluster is created.
- Docker generates worker and manager join tokens.
- The manager becomes the initial leader.

Check the status:

```bash
docker info
```

Look for the Swarm section.

### 11. Add Worker Nodes

Execute the worker join command on another Docker host.

```bash
docker swarm join \
  --token <worker-token> \
  <manager-ip>:2377
```

Example:

```bash
docker swarm join \
  --token SWMTKN-1-example-token \
  192.168.1.10:2377
```

The machine becomes a worker node.

### 12. Add Manager Nodes

To add another manager, first retrieve the manager join token from an existing manager.

```bash
docker swarm join-token manager
```

Then execute the generated command on the new machine.

```bash
docker swarm join \
  --token <manager-token> \
  <manager-ip>:2377
```

### 13. Retrieve Join Tokens

Get the worker token:

```bash
docker swarm join-token worker
```

Get the manager token:

```bash
docker swarm join-token manager
```

Rotate the worker token:

```bash
docker swarm join-token --rotate worker
```

Rotate the manager token:

```bash
docker swarm join-token --rotate manager
```

Rotating a join token prevents future nodes from joining with the old token. It does not remove existing cluster members.

### 14. Verify Cluster Status

Check Swarm information:

```bash
docker info
```

List all nodes:

```bash
docker node ls
```

Example output:

```
ID        HOSTNAME    STATUS    AVAILABILITY    MANAGER STATUS
abc123    manager1   Ready     Active          Leader
def456    manager2   Ready     Active          Reachable
ghi789    worker1    Ready     Active
jkl012    worker2    Ready     Active
```

Important fields:

- STATUS: Node health status.
- AVAILABILITY: Whether the node can receive tasks.
- MANAGER STATUS: Indicates manager role and leadership status.

### 15. Remove a Node from Swarm

On the worker node:

```bash
docker swarm leave
```

For a forced leave:

```bash
docker swarm leave --force
```

On the manager node, remove the departed node from the cluster registry:

```bash
docker node rm <node-id>
```

For a manager node, first demote it when necessary:

```bash
docker node demote <node-id>
```

Then remove it after it leaves the Swarm.

**Important:** Never force-remove an active manager casually. Manager membership affects quorum and cluster availability.

---

## IV. Docker Swarm Manager and Raft Consensus

### 16. What is Raft Consensus?

Docker Swarm uses the Raft consensus algorithm to maintain consistent cluster state among manager nodes.

The manager nodes agree on important cluster information, including:
- Node membership.
- Service configurations.
- Task assignments.
- Cluster state changes.

One manager acts as the Leader, while the other managers act as Followers.

The leader coordinates cluster state changes.

### 17. Why Does Docker Swarm Need Raft?

Consider a cluster with three manager nodes.

If one manager fails, the remaining two can continue operating because they still have a majority.

Raft requires a majority (quorum) of manager nodes to make progress with cluster state updates.

### Quorum Calculation

```
Quorum = Floor(N / 2) + 1
```

Where N is the total number of manager nodes.

| Managers | Quorum | Failure Tolerance |
|---:|---:|---:|
| 1 | 1 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

### 18. What Happens If the Leader Fails?

Suppose a cluster has three managers:

- Manager 1: Leader.
- Manager 2: Follower.
- Manager 3: Follower.

If Manager 1 fails:
1. Remaining managers detect the leader failure.
2. A new leader election takes place.
3. One of the remaining managers becomes the leader.
4. The cluster continues managing services if quorum is available.

### 19. What Happens If Quorum Is Lost?

Suppose a cluster has three managers and two fail.

Only one manager remains, so quorum is lost.

Consequences:
- Existing application containers may continue running.
- Existing service traffic may continue.
- The cluster cannot safely process normal management state changes.
- New deployments and scaling operations may fail.
- Automatic recovery scheduling may be impaired.

**Interview point:** Running application containers and Swarm control-plane availability are different things.

### 20. Why Should We Use an Odd Number of Managers?

Odd numbers of managers provide better quorum efficiency.

For example:

- Three managers tolerate one failure.
- Four managers also tolerate one failure.
- Five managers tolerate two failures.

Therefore, three or five managers are common choices for production clusters.

---

## V. Service Deployment and Lifecycle Management

### 21. What is a Docker Swarm Service?

A Service defines the desired state of a containerized application in a Swarm cluster.

It specifies:
- Image.
- Replicas.
- Network.
- Port configuration.
- Environment variables.
- Resource requirements.
- Placement rules.

Swarm continuously tries to maintain the configured desired state.

### 22. Create a Service

Syntax:

```bash
docker service create \
  --replicas <N> \
  --name <service-name> \
  <image>
```

Example:

```bash
docker service create \
  --name nginx-service \
  --replicas 3 \
  nginx
```

This creates three replicas of the Nginx service.

### 23. List Services

```bash
docker service ls
```

Example:

```
ID        NAME            MODE        REPLICAS
abc123    nginx-service   replicated  3/3
```

### 24. Inspect a Service

```bash
docker service inspect nginx-service
```

For formatted output:

```bash
docker service inspect --pretty nginx-service
```

This displays:
- Image configuration.
- Replicas.
- Networks.
- Environment variables.
- Published ports.
- Mounts.
- Update configuration.
- Placement constraints.

### 25. View Service Tasks

```bash
docker service ps nginx-service
```

This command shows:
- Task ID.
- Node.
- Desired state.
- Current state.
- Error details.

### 26. Service Self-Healing

Self-healing is one of the important Docker Swarm capabilities.

Suppose a service has three replicas.

Expected state:

- Container 1: Running.
- Container 2: Running.
- Container 3: Running.

If Container 2 crashes:
1. Swarm detects that the task has failed.
2. The failed task is marked accordingly.
3. The scheduler creates a replacement task.
4. A new container starts on an eligible node.
5. The service returns to three desired replicas if resources are available.

**Important:** Swarm maintains the desired number of service tasks. It does not necessarily restart the same failed container.

### 27. Remove a Service

```bash
docker service rm nginx-service
```

This removes the service and its associated tasks.

### 28. Service Logs

View service logs:

```bash
docker service logs nginx-service
```

Follow logs continuously:

```bash
docker service logs -f nginx-service
```

Include timestamps:

```bash
docker service logs --timestamps nginx-service
```

---

## VI. Scaling Docker Swarm Services

### 29. What is Service Scaling?

Scaling means increasing or decreasing the number of running replicas of a service based on application demand.

Example:

Normal traffic:
- 2 replicas.

High traffic:
- 5 replicas.

Low traffic:
- 1 replica.

### 30. Scale a Service

Syntax:

```bash
docker service scale <service-name>=<replicas>
```

Example:

```bash
docker service scale nginx-service=5
```

This increases the desired replica count to five.

Scale down:

```bash
docker service scale nginx-service=2
```

### 31. Scaling Using Service Update

```bash
docker service update \
  --replicas 5 \
  nginx-service
```

### 32. Important Scaling Points

- Scaling changes the desired replica count.
- Swarm schedules additional tasks across eligible nodes.
- Tasks are distributed according to placement and resource constraints.
- Scaling does not automatically guarantee additional physical CPU or memory capacity.
- Docker Swarm does not provide Kubernetes-style built-in horizontal autoscaling based on CPU or memory metrics.

---

## VII. Advanced Deployments and Operational Tasks

### 33. Docker Stack

Docker Stack is used to deploy and manage multi-service applications across a Swarm cluster using a Compose-format YAML file.

Instead of creating each service individually, an entire application stack can be deployed using one command.

Example architecture:

- Spring Boot application.
- MongoDB.
- Redis.
- Nginx.

All these services can be defined in a single YAML file.

### 34. Docker Stack YAML Example

Create a file named docker-stack.yml.

```yaml
version: "3.8"

services:

  web:
    image: nginx:1.27
    ports:
      - target: 80
        published: 8080
        protocol: tcp
        mode: ingress
    deploy:
      replicas: 3
      restart_policy:
        condition: on-failure
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
        failure_action: rollback
      rollback_config:
        parallelism: 1
        order: stop-first
      resources:
        limits:
          cpus: "0.50"
          memory: 256M
        reservations:
          cpus: "0.25"
          memory: 128M

networks:
  default:
    driver: overlay
```

Note: Docker Stack uses the legacy Compose v3-style deployment format. The version field is optional in current implementations. Use Swarm-compatible options and verify compatibility with your Docker Engine version.

### 35. Deploy a Stack

```bash
docker stack deploy \
  -c docker-stack.yml \
  my-stack
```

This creates the services defined in the YAML file.

### 36. List Stacks

```bash
docker stack ls
```

### 37. List Stack Services

```bash
docker stack services my-stack
```

### 38. View Stack Tasks

```bash
docker stack ps my-stack
```

### 39. Remove a Stack

```bash
docker stack rm my-stack
```

**Important:** Removing a stack removes its services, but external resources and persistent data require separate consideration.

---

## VIII. Rolling Updates and Rollbacks

### 40. What is a Rolling Update?

A Rolling Update updates application containers gradually rather than replacing all replicas simultaneously.

This helps reduce downtime during deployments.

Example:

Existing version:
- nginx:1.25
- 3 replicas.

New version:
- nginx:1.27
- 3 replicas.

Instead of stopping all three old containers together, Swarm updates tasks incrementally according to the update configuration.

### 41. Update a Service Image

```bash
docker service update \
  --image nginx:1.27 \
  nginx-service
```

### 42. Configure Rolling Update Parameters

```bash
docker service update \
  --image nginx:1.27 \
  --update-parallelism 1 \
  --update-delay 10s \
  --update-failure-action rollback \
  nginx-service
```

Explanation:

| Parameter | Description |
|---|---|
| --update-parallelism | Number of tasks updated simultaneously |
| --update-delay | Delay between update batches |
| --update-failure-action | Action when an update fails |
| --update-monitor | Period during which updated tasks are monitored |
| --update-order | Whether old or new task is started first |

### 43. Update Order

**stop-first:**
- Stops the old task.
- Starts the replacement task.

**start-first:**
- Starts the new task before stopping the old task.
- Requires sufficient available resources.
- Can temporarily increase the number of running containers.

### 44. Check Update Status

```bash
docker service ps nginx-service
```

Inspect update configuration:

```bash
docker service inspect --pretty nginx-service
```

### 45. Rollback a Service

If the updated version has issues:

```bash
docker service rollback nginx-service
```

This rolls back the service to its previous service specification.

### 46. Rollback Example

Before update:
- nginx:1.25

After update:
- nginx:1.27

If the deployment fails:

```bash
docker service rollback nginx-service
```

The previous service specification is restored.

**Important:** A rollback restores the previous service configuration, but it cannot automatically reverse database schema changes or external side effects.

---

## IX. Docker Swarm Networking

### 47. What is Overlay Networking?

Overlay networking allows containers running on different Docker hosts to communicate as if they were connected to the same logical network.

This is particularly useful when services are distributed across multiple nodes.

Example:

- Policy Service runs on Worker 1.
- Payment Service runs on Worker 2.
- Notification Service runs on Worker 3.

An overlay network enables communication between these services.

### 48. Create an Overlay Network

```bash
docker network create \
  --driver overlay \
  my-overlay-network
```

Create an attachable overlay network:

```bash
docker network create \
  --driver overlay \
  --attachable \
  my-overlay-network
```

The attachable option allows standalone containers to connect to the overlay network.

### 49. Deploy a Service Using an Overlay Network

```bash
docker service create \
  --name policy-service \
  --network my-overlay-network \
  --replicas 3 \
  nginx
```

### 50. Service Discovery

Docker Swarm provides built-in service discovery.

Services can communicate using their service names rather than manually configured container IP addresses.

Example:

A Spring Boot application can connect to MongoDB using:

```
mongodb:27017
```

This works when both services are attached to a suitable shared network and the service name resolves through Swarm DNS.

### 51. Routing Mesh

Docker Swarm uses an ingress routing mesh to distribute published service traffic across service replicas.

Example:

Three Nginx replicas are deployed across different nodes.

If port 8080 is published using ingress mode, requests arriving at a node's published port can be routed to an available service task, even if the task is running on another node.

Example:

```bash
docker service create \
  --name web-service \
  --replicas 3 \
  --publish published=8080,target=80 \
  nginx
```

### 52. Ingress vs Host Publish Mode

**Ingress Mode:**
- Default publishing mode.
- Uses the Swarm routing mesh.
- Traffic can enter through any Swarm node's published port.
- Routes traffic to an available task.

**Host Mode:**
- Publishes the port directly on the node hosting the task.
- Does not use the routing mesh.
- Useful when direct node-level traffic handling is required.

Example host mode:

```bash
docker service create \
  --name web-service \
  --replicas 3 \
  --publish published=8080,target=80,mode=host \
  nginx
```

With host mode, multiple tasks cannot bind the same host port on the same node.

---

## X. Docker Swarm Storage and Volumes

### 53. Storage in Docker Swarm

Containers are ephemeral, so application data should not be stored only in the container writable layer.

Docker Swarm supports:
- Docker-managed volumes.
- Bind mounts.
- External volume drivers.

### 54. Attach a Volume to a Service

```bash
docker service create \
  --name mongodb \
  --mount type=volume,source=mongo-data,target=/data/db \
  mongo
```

### 55. Add a Volume to an Existing Service

```bash
docker service update \
  --mount-add type=volume,source=mongo-data,target=/data/db \
  mongodb
```

### 56. Volume Considerations in Swarm

Important points:

- A local Docker volume generally exists only on its respective Docker host.
- A task rescheduled to another node may not find the same local data.
- Volume names do not automatically mean that storage is shared across nodes.
- Stateful workloads require careful storage planning.
- Shared storage may require an external volume driver or distributed storage solution.

**Interview point:** Docker Swarm orchestrates containers, but it does not automatically provide distributed persistent storage.

---

## XI. Controlling Service Placement

### 57. Service Modes

Docker Swarm supports two primary service modes.

#### 57.1 Replicated Mode

In replicated mode, a specified number of service replicas are maintained across the Swarm cluster.

Example:

```bash
docker service create \
  --name nginx-service \
  --mode replicated \
  --replicas 3 \
  nginx
```

Use cases:
- Web applications.
- REST APIs.
- Microservices.
- Backend services.

#### 57.2 Global Mode

In global mode, Swarm schedules one task on every eligible node.

Example:

```bash
docker service create \
  --name monitoring-agent \
  --mode global \
  nginx
```

Use cases:
- Monitoring agents.
- Logging agents.
- Node-level infrastructure services.
- Security agents.

### Replicated vs Global

| Feature | Replicated | Global |
|---|---|---|
| Number of tasks | Configurable | One per eligible node |
| Scaling | Change replica count | Changes with eligible node count |
| Use case | Application services | Node-level agents |
| Example | REST API | Monitoring agent |

### 58. Placement Constraints

Placement constraints restrict where service tasks can be scheduled.

Example:

Only deploy a service on nodes with the label environment=production.

First, assign a label:

```bash
docker node update \
  --label-add environment=production \
  worker1
```

Create the service:

```bash
docker service create \
  --name production-service \
  --constraint 'node.labels.environment == production' \
  nginx
```

Common constraint expressions:

```
node.role == manager
node.role == worker
node.hostname == worker1
node.labels.environment == production
node.labels.region == ap-south
```

Operators include:
- ==
- !=

### 59. Placement Preferences

Placement preferences influence how Swarm distributes tasks across nodes.

Example:

```bash
docker service create \
  --name nginx-service \
  --replicas 6 \
  --placement-pref 'spread=node.labels.zone' \
  nginx
```

This attempts to distribute tasks across nodes based on the zone label.

Assign labels:

```bash
docker node update --label-add zone=zone-a worker1

docker node update --label-add zone=zone-b worker2

docker node update --label-add zone=zone-c worker3
```

**Important difference:**

- Constraints determine which nodes are eligible.
- Preferences influence how eligible nodes are selected.

Placement preferences are best-effort and do not guarantee perfectly balanced placement.

---

## XII. Node Availability and Maintenance

### 60. Node Availability States

Docker Swarm supports three availability states:

**Active**
- Node can receive new tasks.
- Existing tasks continue running.

**Pause**
- Node does not receive new tasks.
- Existing tasks continue running.

**Drain**
- Node does not receive new tasks.
- Existing Swarm service tasks are shut down and rescheduled to eligible nodes.

### 61. Set Node Availability

Set node to Pause:

```bash
docker node update \
  --availability pause \
  worker1
```

Set node to Drain:

```bash
docker node update \
  --availability drain \
  worker1
```

Set node back to Active:

```bash
docker node update \
  --availability active \
  worker1
```

### 62. Why is Drain Used?

Consider a production cluster where Worker 1 needs operating system updates.

Steps:

1. Set Worker 1 to Drain.
2. Swarm stops its service tasks.
3. Tasks are rescheduled on eligible nodes.
4. Perform maintenance on Worker 1.
5. Set Worker 1 back to Active.

**Important:** Drain affects Swarm-managed service tasks. Standalone containers are not automatically migrated.

---

## XIII. Docker Swarm Resource Management

### 63. CPU and Memory Reservations

Docker Swarm allows administrators to specify resource reservations and limits.

**Reservation:**
- Minimum resources requested by a service task for scheduling purposes.
- Helps the scheduler select suitable nodes.

**Limit:**
- Maximum resources a container is allowed to consume.

Example:

```bash
docker service create \
  --name app-service \
  --replicas 3 \
  --reserve-cpu 0.25 \
  --reserve-memory 128M \
  --limit-cpu 1 \
  --limit-memory 512M \
  nginx
```

### 64. Resource Configuration in Stack YAML

```yaml
services:
  app:
    image: nginx

    deploy:
      resources:
        reservations:
          cpus: "0.25"
          memory: 128M

        limits:
          cpus: "1.0"
          memory: 512M
```

### 65. Why Resource Management is Important

- Prevents resource exhaustion.
- Improves workload distribution.
- Avoids noisy-neighbor problems.
- Supports predictable application performance.
- Helps maintain application stability.

---

## XIV. Docker Swarm Security

### 66. Security Features

Docker Swarm provides several security mechanisms.

**1. Mutual TLS (mTLS)**

Swarm uses mutual TLS to authenticate and secure communications between nodes.

**2. Join Tokens**

Join tokens control whether a node can join as a manager or worker.

**3. Role-Based Access**

Manager and worker roles define cluster responsibilities.

**4. Encrypted Overlay Networks**

Overlay networks can be configured with encryption for network traffic between containers.

Example:

```bash
docker network create \
  --driver overlay \
  --opt encrypted \
  secure-network
```

Encrypted overlay networking has performance and platform considerations. Test it in the target environment.

**5. Secrets Management**

Docker Swarm supports encrypted secrets management.

Secrets are distributed securely to authorized service tasks.

### 67. Create a Docker Secret

Create a secret:

```bash
echo "MyStrongPassword" | docker secret create db_password -
```

List secrets:

```bash
docker secret ls
```

Inspect secret metadata:

```bash
docker secret inspect db_password
```

Secrets are not exposed in inspect output.

### 68. Use Secrets in a Service

```bash
docker service create \
  --name app-service \
  --secret db_password \
  nginx
```

The secret is mounted inside the service container by default under:

```
/run/secrets/db_password
```

### 69. Remove a Secret

A secret cannot be removed while it is still in use by a service.

Remove or update dependent services first.

```bash
docker secret rm db_password
```

---

## XV. Docker Swarm Monitoring and Troubleshooting

### 70. Important Monitoring Commands

List nodes:

```bash
docker node ls
```

List services:

```bash
docker service ls
```

View service tasks:

```bash
docker service ps nginx-service
```

View service logs:

```bash
docker service logs nginx-service
```

Inspect service:

```bash
docker service inspect nginx-service
```

Check Docker resource usage:

```bash
docker stats
```

Check node details:

```bash
docker node inspect worker1
```

Check Swarm information:

```bash
docker info
```

### 71. Common Docker Swarm Problems

#### Problem 1: Node is Down

Possible reasons:
- Network connectivity issues.
- Docker daemon stopped.
- Firewall blocking Swarm ports.
- Machine unavailable.

Troubleshooting:

```bash
docker node ls

docker info
```

#### Problem 2: Service Replicas Are Not Starting

Possible reasons:
- Insufficient CPU or memory.
- No eligible nodes.
- Invalid placement constraints.
- Image pull failures.
- Port conflicts.
- Mount or volume failures.

Troubleshooting:

```bash
docker service ps nginx-service --no-trunc
```

#### Problem 3: Service Cannot Communicate With Another Service

Possible reasons:
- Services are not attached to a common network.
- Incorrect service name.
- DNS resolution failure.
- Application listening on the wrong interface or port.
- Firewall or overlay network issues.

Troubleshooting:

```bash
docker network ls

docker network inspect my-overlay-network
```

#### Problem 4: Rolling Update Failed

Possible reasons:
- New image is unavailable.
- Application startup failure.
- Health check failure.
- Insufficient resources.
- Invalid configuration.

Check:

```bash
docker service ps nginx-service

docker service inspect --pretty nginx-service
```

Rollback:

```bash
docker service rollback nginx-service
```

#### Problem 5: Manager Quorum Lost

Possible reasons:
- Multiple manager failures.
- Network partition.
- Manager nodes unavailable.

Possible consequences:
- Cluster management operations may fail.
- New deployments may not work.
- Scaling may fail.
- Automatic task reconciliation may be unavailable.

Prevention:
- Use three or five managers.
- Maintain network connectivity.
- Monitor manager health.
- Back up Swarm state regularly.

---

## XVI. Docker Swarm Backup and Recovery

### 72. Why Backup is Required

Docker Swarm managers maintain important cluster metadata.

A backup helps recover:
- Node membership.
- Service definitions.
- Network configuration.
- Secrets metadata and encrypted secret data.
- Cluster state.

### 73. Backup Swarm State

On a manager node, stop Docker temporarily or ensure the daemon is stopped before creating a consistent backup of the Swarm state directory.

The Swarm state is stored under:

```
/var/lib/docker/swarm
```

A Linux backup example after stopping Docker:

```bash
sudo systemctl stop docker

sudo tar -czf swarm-backup.tar.gz \
  -C /var/lib/docker swarm

sudo systemctl start docker
```

**Important:** Protect this backup carefully. It contains sensitive cluster state and material required for recovery. Store it securely and test recovery procedures.

### 74. Restore Swarm State

Restoration is an advanced disaster-recovery operation.

It generally requires:
- Restoring the backup to the appropriate Docker data root.
- Using a suitable manager recovery procedure.
- Potentially using the force-new-cluster option.
- Rejoining other nodes as necessary.

Force-new-cluster example:

```bash
docker swarm init --force-new-cluster
```

This is not a routine cluster reset command. Use it only as part of a carefully planned recovery procedure.

---

## XVII. Docker Swarm vs Kubernetes

Both Docker Swarm and Kubernetes are container orchestration platforms.

### Comparison

| Feature | Docker Swarm | Kubernetes |
|---|---|---|
| Complexity | Relatively simple | More complex |
| Setup | Easier | More involved |
| Architecture | Manager and worker nodes | Control plane and worker nodes |
| Scaling | Manual service scaling | Manual and automated scaling |
| Load Balancing | Built-in routing mesh | Services and ingress/gateway integrations |
| Networking | Overlay networking | CNI-based networking |
| Storage | Docker volumes and plugins | Persistent Volumes and Storage Classes |
| Self-Healing | Yes | Yes |
| Rolling Updates | Yes | Yes |
| Ecosystem | Smaller | Larger |
| Autoscaling | No built-in metrics-based service autoscaler | Supports HPA and other autoscaling mechanisms |
| Use Cases | Simpler container clusters | Complex production orchestration |

### When to Use Docker Swarm?

- Small or medium-sized containerized applications.
- Simple orchestration requirements.
- Teams already using Docker.
- Environments where ease of management is important.

### When to Use Kubernetes?

- Large-scale microservice architecture.
- Complex orchestration requirements.
- Advanced autoscaling.
- Large production clusters.
- Extensive ecosystem integrations.

**Important interview point:** Docker Swarm is simpler to set up and operate, while Kubernetes offers a richer orchestration ecosystem and more advanced extensibility.

---

## XVIII. Real-World Example: Deploying a Microservices Application

Consider an insurance application with the following services:

- Policy Service.
- Payment Service.
- Customer Service.
- Notification Service.
- MongoDB.

### 75. Application Architecture

A Docker Swarm cluster contains:

Manager 1:
- Controls the cluster.

Worker 1:
- Policy Service.
- Customer Service.

Worker 2:
- Payment Service.
- Notification Service.

Database:
- MongoDB service with persistent storage.

All services communicate through an overlay network.

### 76. Example Deployment Commands

Create an overlay network:

```bash
docker network create \
  --driver overlay \
  insurance-network
```

Deploy Policy Service:

```bash
docker service create \
  --name policy-service \
  --network insurance-network \
  --replicas 3 \
  myregistry/policy-service:v1
```

Deploy Payment Service:

```bash
docker service create \
  --name payment-service \
  --network insurance-network \
  --replicas 2 \
  myregistry/payment-service:v1
```

Deploy Notification Service:

```bash
docker service create \
  --name notification-service \
  --network insurance-network \
  --replicas 2 \
  myregistry/notification-service:v1
```

Scale Policy Service:

```bash
docker service scale policy-service=5
```

Update Payment Service:

```bash
docker service update \
  --image myregistry/payment-service:v2 \
  payment-service
```

Check services:

```bash
docker service ls
```

Check task distribution:

```bash
docker service ps policy-service
```

---

## XIX. Frequently Asked Docker Swarm Interview Questions

### Q1. What is Docker Swarm?

Docker Swarm is Docker's native container orchestration solution used to manage multiple Docker hosts as a single cluster.

### Q2. What is the difference between a Docker container and a Docker Swarm service?

A container is a running instance of an image. A service defines the desired state of an application and manages one or more container tasks across the Swarm cluster.

### Q3. What is the difference between a service and a task?

A service defines the desired application state. A task is an individual execution unit created by the scheduler to run a container.

### Q4. What are manager and worker nodes?

Manager nodes maintain cluster state and schedule workloads. Worker nodes execute the tasks assigned by managers.

### Q5. What is the role of Raft in Docker Swarm?

Raft maintains consistent cluster state among manager nodes and ensures that cluster state changes require majority agreement.

### Q6. How many manager nodes should a production Swarm cluster have?

Typically three or five managers are used to provide quorum and tolerate failures.

### Q7. What happens if the Swarm manager fails?

If the leader fails but quorum remains, another manager can become leader. If quorum is lost, cluster management operations are impaired.

### Q8. What happens if a container crashes in Docker Swarm?

Swarm detects the failed task and schedules a replacement to maintain the desired replica count, provided suitable resources are available.

### Q9. What is the difference between replicated and global service modes?

Replicated mode runs a specified number of tasks. Global mode runs one task on every eligible node.

### Q10. What is an overlay network?

An overlay network enables communication between containers running on different Docker hosts.

### Q11. What is a routing mesh?

Routing mesh allows traffic arriving at a published service port on any Swarm node to be routed to an available service task.

### Q12. What is the difference between ingress and host publishing modes?

Ingress uses the routing mesh to distribute traffic across tasks. Host mode publishes the port directly on the node running the task.

### Q13. What is a rolling update?

A rolling update incrementally replaces existing service tasks with new versions to reduce deployment downtime.

### Q14. How do you rollback a service?

```bash
docker service rollback <service-name>
```

### Q15. What is the difference between placement constraints and placement preferences?

Constraints restrict eligible nodes. Preferences influence how tasks are distributed among eligible nodes.

### Q16. What is the difference between Pause and Drain?

Pause prevents new task assignments but keeps existing tasks running. Drain prevents new assignments and reschedules existing Swarm service tasks elsewhere.

### Q17. How does Docker Swarm provide service discovery?

Docker Swarm provides internal DNS-based service discovery, allowing services to communicate using service names.

### Q18. How do you scale a Docker Swarm service?

```bash
docker service scale <service-name>=<replicas>
```

### Q19. How do you deploy multiple services together?

Use Docker Stack with a Swarm-compatible YAML file.

```bash
docker stack deploy -c docker-stack.yml my-stack
```

### Q20. What are Docker Swarm secrets?

Secrets are sensitive data such as passwords, API keys, and certificates that can be securely distributed to authorized services.

### Q21. Does Docker Swarm automatically provide persistent storage across nodes?

No. Docker volumes are not automatically shared across nodes. Shared storage requires an appropriate external storage solution or volume driver.

### Q22. What happens when a worker node goes down?

Tasks running on that worker become unavailable. The manager can schedule replacement tasks on other eligible nodes if quorum and resources are available.

### Q23. Does Docker Swarm support automatic scaling based on CPU utilization?

Docker Swarm supports manual scaling but does not provide a native built-in metrics-based service autoscaler like Kubernetes HPA.

### Q24. What is the difference between Docker Compose and Docker Stack?

Docker Compose is commonly used to manage multi-container applications on a single Docker host. Docker Stack deploys multi-service applications across a Docker Swarm cluster.

### Q25. Can a manager node also run containers?

Yes. Manager nodes are schedulable by default, but can be configured as manager-only using drain availability.

---

## XX. Important Docker Swarm Commands – Quick Revision

### Cluster Management

| Command | Purpose |
|---|---|
| docker swarm init | Initialize Swarm |
| docker swarm join | Join a Swarm cluster |
| docker swarm leave | Leave Swarm |
| docker swarm join-token worker | Get worker token |
| docker swarm join-token manager | Get manager token |
| docker node ls | List nodes |
| docker node inspect | Inspect node |
| docker node rm | Remove node |
| docker node promote | Promote worker to manager |
| docker node demote | Demote manager |
| docker info | View Swarm information |

### Service Management

| Command | Purpose |
|---|---|
| docker service create | Create service |
| docker service ls | List services |
| docker service ps | View service tasks |
| docker service inspect | Inspect service |
| docker service scale | Scale service |
| docker service update | Update service |
| docker service rollback | Rollback service |
| docker service rm | Remove service |
| docker service logs | View service logs |

### Stack Management

| Command | Purpose |
|---|---|
| docker stack deploy | Deploy stack |
| docker stack ls | List stacks |
| docker stack services | List stack services |
| docker stack ps | List stack tasks |
| docker stack rm | Remove stack |

### Networking

| Command | Purpose |
|---|---|
| docker network create --driver overlay | Create overlay network |
| docker network ls | List networks |
| docker network inspect | Inspect network |
| docker network rm | Remove network |

### Node Maintenance

| Command | Purpose |
|---|---|
| docker node update --availability active | Allow new tasks |
| docker node update --availability pause | Prevent new tasks |
| docker node update --availability drain | Reschedule existing service tasks |

---

## XXI. Recommended Learning Sequence

For a DevOps Engineer / Java Technical Lead / Platform Architect interview, study Docker Swarm in the following order:

1. Container orchestration fundamentals.
2. Docker Swarm architecture.
3. Manager and worker nodes.
4. Service, task, and container concepts.
5. Swarm cluster initialization and joining.
6. Raft consensus and quorum.
7. Service deployment and self-healing.
8. Service scaling.
9. Docker Stack and YAML configuration.
10. Rolling updates and rollback.
11. Overlay networking and routing mesh.
12. Volumes and persistent storage.
13. Replicated and global service modes.
14. Placement constraints and preferences.
15. Node availability and maintenance.
16. Resource management.
17. Secrets and security.
18. Monitoring and troubleshooting.
19. Backup and disaster recovery.
20. Docker Swarm vs Kubernetes.

---

## XXII. Hands-on Practice Exercises

Use multiple Docker hosts or virtual machines to practice these concepts.

- [ ] Initialize a Docker Swarm cluster.
- [ ] Add two worker nodes.
- [ ] Add a second manager node.
- [ ] Verify cluster status using docker node ls.
- [ ] Deploy an Nginx service with three replicas.
- [ ] Check task distribution across nodes.
- [ ] Scale the service from three to five replicas.
- [ ] Stop a container and observe self-healing.
- [ ] Create an overlay network.
- [ ] Deploy two services and test inter-service communication.
- [ ] Configure ingress publishing.
- [ ] Configure host-mode publishing.
- [ ] Create a Docker Stack YAML file.
- [ ] Deploy a multi-service application using Docker Stack.
- [ ] Perform a rolling update.
- [ ] Rollback to the previous service version.
- [ ] Create node labels and placement constraints.
- [ ] Deploy a global monitoring service.
- [ ] Drain a worker node and observe task rescheduling.
- [ ] Configure CPU and memory limits.
- [ ] Create and use Docker Swarm secrets.
- [ ] Practice manager failure and quorum scenarios.

---

## XXIII. Final Revision – Key Concepts

| Concept | Remember |
|---|---|
| Container Orchestration | Automated container management |
| Docker Swarm | Docker's native orchestration solution |
| Node | Docker Engine participating in Swarm |
| Manager | Cluster control plane |
| Worker | Executes assigned tasks |
| Service | Defines desired application state |
| Task | Individual execution unit |
| Container | Running instance of an image |
| Raft | Manager consensus mechanism |
| Quorum | Majority of manager nodes |
| Replicated Mode | Configurable number of replicas |
| Global Mode | One task per eligible node |
| Overlay Network | Cross-node container communication |
| Routing Mesh | Distributes published service traffic |
| Rolling Update | Incremental deployment |
| Rollback | Restore previous service specification |
| Drain | Reschedule service tasks from a node |
| Placement Constraint | Restricts eligible nodes |
| Placement Preference | Influences task distribution |
| Docker Stack | Multi-service deployment |
| Docker Secret | Securely distributes sensitive information |
| Self-Healing | Restores desired service task count |
| Resource Reservation | Resources requested for scheduling |
| Resource Limit | Maximum container resource usage |
