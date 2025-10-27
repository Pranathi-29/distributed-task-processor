# **Distributed Task Processor**

## **Overview**
The **Distributed Task Processor** is a scalable, distributed system designed for efficient task processing with multiple workers. The system uses **Docker** and **Kubernetes** for containerized orchestration, **Golang** for high-performance backend logic, **gRPC** for efficient inter-service communication, and **ZeroMQ (ZMQ)** for asynchronous task queueing. The Workers leverage **multithreading** to process tasks concurrently, optimizing performance and scalability.

### **Key Features**
- **Scalable Task Management**: A task manager service coordinates distributed workers to process tasks efficiently.
- **High-Performance Communication**: gRPC enables low-latency communication between services.
- **Asynchronous Messaging**: ZeroMQ powers task queuing between the Task Manager and Workers.
- **Multithreading**: Workers process multiple tasks simultaneously.
- **Containerized and Orchestrated**: All services are Dockerized and deployed on Kubernetes for scalability and fault tolerance.

## **Project Architecture**

1. **Task Manager**:
   - Accepts client task submissions via a gRPC API.
   - Queues tasks in a ZeroMQ broker for workers to consume.
   - Manages worker status and task completion.

2. **Workers**:
   - Connect to the task queue using ZeroMQ.
   - Process tasks concurrently using multithreading.
   - Report task completion back to the Task Manager.

3. **ZeroMQ Broker**:
   - Acts as an asynchronous channel for task distribution between the Task Manager and Workers.

### **Workflow**:
1. A **Client** submits tasks to the Task Manager via a gRPC endpoint.
2. Tasks are enqueued in a **ZeroMQ broker**.
3. **Workers** pull tasks from the ZeroMQ queue, process them, and notify the Task Manager upon completion.
4. The Task Manager tracks task statuses and sends completion responses to the Client.


### **Technologies Used**
The project integrates the following technologies:
- **Golang**: Fast and efficient language for building distributed systems.
- **gRPC**: High-performance RPC framework for interservice communication.
- **ZeroMQ**: Lightweight messaging library for asynchronous task handling.
- **Docker**: For containerizing Task Manager and Worker services.
- **Kubernetes**: For automating deployment, scaling, and management.
- **Multithreading**: Efficient task processing within Worker nodes.


