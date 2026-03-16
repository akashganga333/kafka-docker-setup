# Apache Kafka KRaft Cluster (Docker Setup)

This repository demonstrates how to run an **Apache Kafka cluster in
KRaft mode** using Docker.

The setup includes:

-   **2 Controllers** (Metadata quorum using Raft)
-   **2 Brokers** (Message storage and replication)
-   **Topic creation**
-   **Leader election**
-   **Replication**
-   **Fault tolerance demonstration**
-   **Producer and Consumer testing**

This project is useful for **learning Kafka internals, KRaft
architecture, and preparing for Kafka interviews**.

------------------------------------------------------------------------

# Architecture

                    KRaft Metadata Quorum
               ┌────────────────────────────┐
               │  controller1   controller2 │
               └───────────────▲────────────┘
                               │
                               │ Raft Metadata
                               │
            ┌──────────────────┴──────────────────┐
            │                                     │
         broker1                               broker2
      (data storage)                        (data storage)

-   **Controllers** manage cluster metadata.
-   **Brokers** handle message storage and replication.

------------------------------------------------------------------------

# Prerequisites

-   Docker
-   Docker Compose
-   Basic understanding of Kafka

Verify Docker installation:

    docker --version
    docker compose version

------------------------------------------------------------------------

# Start the Kafka Cluster

Run the following command:

    docker compose up -d

Verify running containers:

    docker ps

Expected containers:

-   controller1
-   controller2
-   broker1
-   broker2

------------------------------------------------------------------------

# Step 1: Access Kafka Broker

Connect to broker1 container.

    docker exec -it broker1 bash

------------------------------------------------------------------------

# Step 2: Create a Topic

Create a topic named **test-topic**.

    /opt/kafka/bin/kafka-topics.sh \
    --create \
    --topic test-topic \
    --bootstrap-server localhost:9092

------------------------------------------------------------------------

# Step 3: Verify Topic Details

    /opt/kafka/bin/kafka-topics.sh \
    --describe \
    --topic test-topic \
    --bootstrap-server localhost:9092

Example Output:

    Topic: test-topic
    PartitionCount: 2
    ReplicationFactor: 2

    Partition: 0  Leader: 4  Replicas: 4,3  Isr: 4,3
    Partition: 1  Leader: 3  Replicas: 3,4  Isr: 3,4

Explanation:

-   The topic has **2 partitions**
-   Replication factor is **2**
-   Each partition is replicated across both brokers
-   ISR (In-Sync Replica) includes both brokers

------------------------------------------------------------------------

# Step 4: Simulate Broker Failure

Stop broker1.

    docker stop broker1

Connect to broker2.

    docker exec -it broker2 bash

Describe the topic again.

    /opt/kafka/bin/kafka-topics.sh \
    --describe \
    --topic test-topic \
    --bootstrap-server localhost:9192

Example Output:

    Partition: 0  Leader: 4  Replicas: 4,3  Isr: 4
    Partition: 1  Leader: 4  Replicas: 3,4  Isr: 4

Explanation:

-   broker1 is offline
-   broker2 becomes leader for all partitions
-   ISR contains only broker2

This demonstrates **Kafka leader election and fault tolerance**.

------------------------------------------------------------------------

# Step 5: Restart Broker

Restart broker1.

    docker restart broker1

Describe topic again:

    /opt/kafka/bin/kafka-topics.sh \
    --describe \
    --topic test-topic \
    --bootstrap-server localhost:9092

Example Output:

    Partition: 0  Leader: 4  Replicas: 4,3  Isr: 3,4
    Partition: 1  Leader: 3  Replicas: 3,4  Isr: 3,4

Explanation:

-   broker1 rejoins the cluster
-   replication resumes
-   both brokers are back in ISR

------------------------------------------------------------------------

# Step 6: Produce Messages

Start a Kafka producer.

    /opt/kafka/bin/kafka-console-producer.sh \
    --topic test-topic \
    --bootstrap-server broker1:9092

Send messages:

    hello kafka
    event1
    event2

------------------------------------------------------------------------

# Step 7: Consume Messages

Start a Kafka consumer.

    /opt/kafka/bin/kafka-console-consumer.sh \
    --topic test-topic \
    --from-beginning \
    --bootstrap-server broker2:9192

Example output:

    hello kafka
    event1
    event2

------------------------------------------------------------------------

# What This Project Demonstrates

This setup helps understand:

-   Kafka KRaft architecture
-   Controller quorum
-   Broker replication
-   Leader election
-   In-Sync Replicas (ISR)
-   Fault tolerance
-   Message production and consumption

------------------------------------------------------------------------

# Useful Kafka Commands

List topics:

    /opt/kafka/bin/kafka-topics.sh --list --bootstrap-server localhost:9092

Delete topic:

    /opt/kafka/bin/kafka-topics.sh \
    --delete \
    --topic test-topic \
    --bootstrap-server localhost:9092

Check metadata quorum:

    /opt/kafka/bin/kafka-metadata-quorum.sh \
    --bootstrap-server localhost:9092 \
    describe --status

------------------------------------------------------------------------

# Learning Goals

This project is useful for:

-   Kafka interview preparation
-   Understanding distributed systems
-   Practicing Kafka cluster operations
-   Learning KRaft (ZooKeeper-free Kafka)

------------------------------------------------------------------------

# Future Improvements

Possible improvements:

-   Add Kafka UI
-   Add Schema Registry
-   Add Kafka Connect
-   Add monitoring with Prometheus & Grafana

------------------------------------------------------------------------

# License

This project is for educational purposes.
