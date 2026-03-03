# Solutions: SCC 110 Introduction to Cloud Computing (July 2023)

## Question One (30 Marks)

### a) Virtualization (2 marks)
The process of creating a virtual version of something, such as hardware platforms, storage devices, or network resources, allowing multiple operating systems to run on a single physical machine.

### b) Differentiations (8 marks)
i. **CNA vs VRM**: **CNA (Compute Node Agent)** provides computing resources and manages virtual machines on a node, while **VRM (Virtual Resource Management)** manages the entire cluster/site and resources globally.
ii. **Tagged vs Untagged Frame**: **Tagged frames** contain a VLAN ID (802.1Q tag) to identify which VLAN the traffic belongs to; **Untagged frames** do not have this ID and are usually associated with a default/native VLAN.
iii. **Access Link vs Trunk Link**: An **Access link** carries traffic for only one VLAN; a **Trunk link** can carry traffic for multiple VLANs simultaneously.
iv. **Broadcast vs Unicast**: **Broadcast** sends a packet to all nodes on a network; **Unicast** sends a packet to a specific, single destination node.

### c) Hypervisor Characteristics (8 marks)
1. **Partitioning**: Ability to run multiple operating systems on one physical machine.
2. **Isolation**: Ensuring that a failure or crash in one VM does not affect others.
3. **Encapsulation**: Saving the entire state of a VM as a set of files, making it easy to move or copy.
4. **Hardware Independence**: Allowing a VM to run on any physical server regardless of the underlying hardware.

### d) Para-virtualization vs Full Virtualization (2 marks)
- **Full Virtualization**: The guest OS is unaware it is being virtualized and requires no modification.
- **Para-virtualization**: The guest OS is modified to communicate directly with the hypervisor (via hypercalls) to improve performance.

### e) Computing Paradigms vs Cloud Computing (6 marks)
i. **Parallel Computing**: Multiple processors execute parts of a single task simultaneously; Cloud is more about resource delivery.
ii. **Grid Computing**: A collection of computer resources from multiple locations to reach a common goal; Cloud is centralized and provides on-demand resources.
iii. **Distributed Computing**: Components located on different networked computers communicate and coordinate their actions; Cloud uses distributed computing but adds a service-oriented delivery model.

### f) Cloud Deployment Models (4 marks)
1. **Public Cloud**: Owned and operated by third-party providers (e.g., AWS, Azure).
2. **Private Cloud**: Used exclusively by a single organization.
3. **Hybrid Cloud**: Combines public and private clouds, allowing data/apps to be shared between them.
4. **Community Cloud**: Shared by several organizations with common concerns.

---

## Question Two (20 Marks)

### a) Network Virtualization Terms (8 marks)
i. **VLAN**: A logical subnetwork that groups together a collection of devices from different physical LANs.
ii. **Access Switch**: A switch that connects end-user devices to the network.
iii. **Trunk Switch**: A switch configured to interconnect other switches and carry traffic for multiple VLANs.
iv. **Tagged Frame**: An Ethernet frame that includes a VLAN tag (802.1Q) to identify its logical network.

### b) Virtual Network Functions (6 marks)
i. **MAC Learning**: The process where a virtual switch records the source MAC addresses of incoming packets and maps them to specific ports in a MAC table.
ii. **Packet Forwarding**: The process of directing a packet from an input port to the correct output port based on the destination MAC address in the switch's table.

### c) Storage Differentiations (6 marks)
i. **HDD vs SSD**: **HDD** uses spinning magnetic platters (slower, cheaper); **SSD** uses flash memory (faster, more durable).
ii. **SATA vs SAS**: **SATA** is designed for high capacity and lower cost (personal use/nearline); **SAS** is designed for high performance and reliability (enterprise servers).
iii. **SAN vs NAS**: **SAN (Storage Area Network)** provides block-level access over a dedicated network; **NAS (Network Attached Storage)** provides file-level access over a standard IP network.

---

## Question Three (20 Marks)

### a) Advantages of FusionCompute (8 marks)
1. **Resource Pooling**: Efficiently combining resources for higher utilization.
2. **High Availability (HA)**: Automatic restart of VMs on other nodes if a physical server fails.
3. **Load Balancing**: Distributing VM workloads across physical servers automatically.
4. **Scalability**: Easily adding more computing or storage capacity as needed.

### b) Functions of VRM (10 marks)
1. **Resource Management**: Managing CPU, memory, and storage across the cluster.
2. **User Management**: Controlling access and permissions for cloud administrators.
3. **VM Lifecycle Management**: Creation, deletion, migration, and monitoring of VMs.
4. **Alarms and Monitoring**: Tracking system health and reporting errors.
5. **System Configuration**: Managing network settings and storage attachments.

---

## Question Four (20 Marks)

### a) Cloud Computing Definition (2 marks)
The on-demand delivery of IT resources (computing, storage, databases) over the internet with pay-as-you-go pricing.

### b) Characteristics of Cloud Computing (5 marks)
1. **On-demand self-service**.
2. **Broad network access**.
3. **Resource pooling**.
4. **Rapid elasticity**.
5. **Measured service**.

### c) Cloud Service Models (4 marks)
1. **IaaS (Infrastructure as a Service)**.
2. **PaaS (Platform as a Service)**.
3. **SaaS (Software as a Service)**.
4. **DaaS (Desktop as a Service)**.

---

## Question Five (20 Marks)

### a) Limitations of Serial Computing (6 marks)
1. **Slow execution**: Only one instruction processed at a time.
2. **Poor resource utilization**: Parts of the processor remain idle.
3. **Not scalable**: Increasing problem size directly increases time linearly.

### b) Benefits of Parallel Computing (4 marks)
1. **Time Savings**: Completing complex tasks much faster.
2. **Efficiency**: Handling larger, more complex problems that serial computing cannot.

### c) Cloud Computing 1.0, 2.0, 3.0 (9 marks)
- **1.0 (Virtualization)**: Focus on hardware abstraction and server consolidation.
- **2.0 (Service-Oriented)**: Focus on automated resource delivery and IaaS/PaaS.
- **3.0 (Cloud Native)**: Focus on microservices, containers, and AI-integrated cloud services.

### d) Year 2000 Change (1 mark)
The rise of **Utility Computing** and the dot-com boom, leading to the shift toward service-based internet infrastructure.
