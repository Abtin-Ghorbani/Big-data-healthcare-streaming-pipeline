# Big Data Healthcare Streaming Pipeline

## Overview

This project focuses on designing and demonstrating a scalable Big Data solution for healthcare, using Babylon Health as a case study.

The main objective was to address the **Velocity** challenge in Big Data by designing a pipeline capable of handling continuous healthcare data and supporting real-time analysis.

## Project Objectives

- Design a scalable Big Data architecture for healthcare data.
- Explore real-time data ingestion and processing.
- Demonstrate a streaming pipeline using a heart disease dataset.
- Identify high-risk health records through data processing.
- Consider data security, privacy and scalability.

## Technologies

- Python
- Apache Kafka
- AWS Kinesis Data Firehose
- Amazon S3
- Apache Spark
- Apache Flink
- AWS EMR
- Tableau / Power BI

## Proposed Architecture

The proposed architecture includes five main stages:

1. Data collection and ingestion using Apache Kafka and AWS Kinesis.
2. Data storage using Amazon S3, Apache Cassandra and Amazon RDS.
3. Data processing using Apache Spark and Apache Flink.
4. Data analysis and visualisation using Tableau, Power BI and Python.
5. Security and compliance using AWS IAM, CloudTrail, CloudWatch and KMS.

### Architecture Diagrams

**Before Implementation**

![Pipeline Before Implementation](diagrams/pipeline_before.png)

**After Implementation**

![Pipeline After Implementation](diagrams/pipeline_after.png)

## Practical Pipeline Demonstration

A practical demonstration was designed using the Kaggle Heart Disease Prediction dataset, containing approximately 918 patient records.

The workflow included:

- Reading patient records sequentially from a CSV file.
- Converting records into JSON format.
- Sending messages to an Apache Kafka topic.
- Using a Kafka consumer to forward messages to AWS Kinesis Data Firehose.
- Storing incoming data in Amazon S3.
- Exploring batch and stream processing using Spark and Flink.

The pipeline was designed to simulate real-time healthcare data ingestion.

## Challenges and Limitations

- Managing distributed systems introduces operational complexity.
- Cloud-based processing depends on network and service availability.
- Simulated data may not fully represent real-world wearable sensor streams.
- Further testing with real healthcare streaming data would be valuable.

## Project Files

- `Big_Data_Project_Report.pdf` – Full coursework report.
- `diagrams/` – Before and after architecture diagrams.

## Note

This repository presents the project report and architecture diagrams. The original source code is not included.

## Author

Abtin Ghorbani

MSc Artificial Intelligence
