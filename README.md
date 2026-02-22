End-to-End Oracle to AWS Cloud Database Migration Project

Project Overview:

This project demonstrates a complete end-to-end database migration from an on-premises Oracle 19c environment to AWS cloud-based PostgreSQL (Amazon RDS).
The objective of this project was to design a production-like database environment, perform schema creation, populate large datasets, and execute a structured migration to a cloud database following real-world database engineering practices.

The implementation simulates how enterprise organizations migrate legacy databases to cloud platforms such as AWS for scalability, performance, and reliability.

Technologies Used:

Oracle 19c (Source Database)

AWS EC2 (Migration/Utility Server)

AWS RDS PostgreSQL (Target Cloud Database)

SQL & PL/SQL

Git & GitHub for version control

WinSCP for secure file transfer

PostgreSQL psql utility for data loading.

Architecture:

On-Prem Oracle Database → Data Export (CSV) → AWS EC2 → Amazon RDS PostgreSQL

The EC2 instance acted as a migration server to securely transfer and load data into the RDS PostgreSQL instance.

Database Design:

Designed an enterprise-level e-commerce database consisting of:

Customers: 10,000 records
Products: 2,000 records
Orders: 20,000 records

Implemented:

Primary keys and relational structure

Index creation for performance optimization

Join queries for validation and testing.

AWS Implementation Steps:

Provisioned AWS EC2 instance (Amazon Linux)

Configured security groups and SSH connectivity

Created Amazon RDS PostgreSQL instance (Free tier)

Enabled public access and configured inbound rules

Installed PostgreSQL client on EC2

Established EC2 → RDS connectivity.

Migration Process:

Exported Oracle tables into CSV datasets

Transferred datasets to EC2 using secure file transfer

Created schema in PostgreSQL RDS

Loaded data using PostgreSQL COPY command

Resolved date format incompatibility between Oracle and PostgreSQL

Validated record counts and data integrity post migration.

Challenges Faced & Solutions:

RDS Connectivity Issues
Resolved by updating VPC security group inbound rules and enabling public access.

Date Format Errors During Migration
Handled PostgreSQL date format mismatch using session-level datestyle configuration.

SSH Connection Issues
Resolved by configuring EC2 security group rules and proper key authentication.

Key Learnings:

Hands-on experience with real-time database migration workflow

AWS infrastructure provisioning and connectivity troubleshooting

Schema and data migration between heterogeneous databases

Cloud database administration and validation techniques

Version control and project documentation for production-grade delivery.

Outcome:

Successfully migrated 30,000+ records from Oracle to AWS RDS PostgreSQL and validated data integrity.
This project simulates real-world database engineering tasks such as cloud migration, infrastructure setup, and performance-aware schema design.

Future Enhancements:

Automate migration using Python scripts

Implement scheduled backups to AWS S3

Build Redshift data warehouse integration

Add monitoring and performance tuning scripts.
