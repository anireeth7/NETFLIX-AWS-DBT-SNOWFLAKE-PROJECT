Netflix Data Engineering & Analytics Pipeline (Modern Data Stack)

📌 Project Overview

This project presents an enterprise-grade data engineering pipeline designed to ingest, transform, and analyze Netflix's global content library. Using the Modern Data Stack (AWS, Snowflake, and dbt), the pipeline converts raw, unstructured data into a structured analytical environment.

The project simulates a real-world ELT (Extract, Load, Transform) use case, delivering a scalable architecture that supports content strategy, trend analysis, and data quality benchmarking.

The focus of this project is scalable data modeling and automated transformations, moving beyond simple data movement to provide business-ready insights.

🎯 Business Problem Statement

Streaming platforms like Netflix generate massive amounts of metadata. Organizations often struggle to derive actionable insights from raw data, facing questions such as:

Content Strategy: Which genres and types of content (Movies vs. TV Shows) are growing the fastest?

Regional Insights: How does content availability vary across different countries and regions?

Production Trends: How has the volume of Netflix "Originals" or specific releases trended over the last decade?

Data Integrity: How can we ensure that the data being used for executive reporting is clean, unique, and non-null?

Scalability: How do we build a pipeline that handles increasing data volumes without manual intervention?

🏗️ Technical Architecture

The pipeline is built on a modular architecture to ensure high availability and performance:

Data Ingestion: Raw CSV datasets are staged in Amazon S3.

Data Warehouse: Snowflake serves as the centralized compute and storage engine.

Data Transformation: dbt (data build tool) manages the T (Transform) in ELT, implementing a tiered modeling approach (Staging -> Marts).

Data Quality: Automated testing suites within dbt to validate schema integrity and business logic.

🛠️ Tech Stack & Tools

Cloud Infrastructure: AWS (S3, IAM)

Data Warehousing: Snowflake

Transformation: dbt (Data Build Tool)

Language: SQL (Snowflake Dialect)

Modeling: Dimensional Modeling (Star Schema)

📂 Project Structure & Workflow

Extraction: Establishing secure integration between AWS S3 and Snowflake.

Loading: Moving raw data into RAW_SCHEMA using Snowflake Stages.

Staging: Cleaning, casting types, and renaming columns using dbt models.

Transformation (Marts): Building Fact and Dimension tables to analyze content trends and genre distributions.

Testing: Running dbt test to ensure zero data drift and maintain high reliability.
