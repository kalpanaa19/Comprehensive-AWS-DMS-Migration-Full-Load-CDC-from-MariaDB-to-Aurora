# Comprehensive-AWS-DMS-Migration-Full-Load-CDC-from-MariaDB-to-Aurora

## Project Overview

Welcome to my definitive logbook for a real-world database migration project. This repository isn't just a summary; it's a detailed, step-by-step chronicle of a two-week journey to migrate a live **MariaDB** database to **Amazon Aurora (MySQL Compatible)** with virtually zero downtime. The core of this project was the successful implementation of the **Full Load + Change Data Capture (CDC)** strategy using the AWS Database Migration Service (DMS).

I've structured this guide to be exhaustive, covering not just the "how" but the critical "why" behind each decision. My goal is to provide a comprehensive playbook that goes beyond the standard documentation, sharing the practical insights and troubleshooting techniques I learned along the way.

* **Migration Type**: Full Load + Change Data Capture (CDC)
* **Source Engine**: MariaDB
* **Target Engine**: Amazon Aurora (MySQL Compatible)
* **Core AWS Services**: AWS DMS, Amazon RDS, VPC, IAM

---

## Table of Contents

1.  [**Phase 1: Groundwork & Source Database Preparation**](#phase-1-groundwork--source-database-preparation)
    * [1.1. The "Why": Understanding CDC Prerequisites](#11-the-why-understanding-cdc-prerequisites)
    * [1.2. Action: Enabling Binary Logging (Binlog)](#12-action-enabling-binary-logging-binlog)
    * [1.3. Action: Verifying Primary Keys](#13-action-verifying-primary-keys)
    * [1.4. Action: Creating a Dedicated DMS User](#14-action-creating-a-dedicated-dms-user)
2.  [**Phase 2: Building the AWS Migration Infrastructure**](#phase-2-building-the-aws-migration-infrastructure)
    * [2.1. Networking: The VPC and Security Group Foundation](#21-networking-the-vpc-and-security-group-foundation)
    * [2.2. The Workhorse: Creating the DMS Replication Instance](#22-the-workhorse-creating-the-dms-replication-instance)
    * [2.3. The Connections: Configuring Source and Target Endpoints](#23-the-connections-configuring-source-and-target-endpoints)
3.  [**Phase 3: Execution - The Migration Task**](#phase-3-execution---the-migration-task)
    * [3.1. Defining the Blueprint: Configuring the DMS Task](#31-defining-the-blueprint-configuring-the-dms-task)
    * [3.2. Go Live: Starting and Monitoring the Task](#32-go-live-starting-and-monitoring-the-task)
4.  [**Phase 4: The Proof - Verification & Validation**](#phase-4-the-proof---verification--validation)
    * [4.1. Validating the Full Load: Did Everything Arrive?](#41-validating-the-full-load-did-everything-arrive)
    * [4.2. Testing CDC: Is Real-Time Replication Working?](#42-testing-cdc-is-real-time-replication-working)
5.  [**Lessons from the Trenches: Troubleshooting & Key Learnings**](#lessons-from-the-trenches-troubleshooting--key-learnings)

---

## Phase 1: Groundwork & Source Database Preparation

First, we need to log into our MariaDB instance and create our starting point.  
This is the data that will be moved during the **Full Load** phase.

```sql
-- Step 1: Create an empty database
CREATE DATABASE testdb;

-- Step 2: Switch into the new database
USE testdb;

-- Step 3: Create the `employees` table
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    role VARCHAR(100)
);

-- Step 4: Insert starting data (Alice, Bob, )
INSERT INTO employees (id, name, role) VALUES (1, 'Alice', 'Engineer');
INSERT INTO employees (id, name, role) VALUES (2, 'Bob', 'Manager');

);
'''
---

### 1.1. The "Why": Understanding CDC Prerequisites

For AWS DMS to perform Change Data Capture (CDC), it doesn't constantly query the source database. Instead, it acts like a subscriber to the database's native transaction log. In the world of MariaDB and MySQL, this log is called the **Binary Log (binlog)**. Our entire preparation effort is focused on enabling, configuring, and granting access to this log.

### 1.2. Action: Enabling Binary Logging (Binlog)

I needed to modify my source database's configuration to ensure the binlog was active and in the correct format.

**The Configuration:**
I applied these settings via the RDS Parameter Group for my MariaDB instance. For a self-hosted database, you would edit the `my.cnf` file directly.

```ini
[mysqld]
# A unique ID for the server in a replication topology.
server-id=1

# Enables the binary log.
log_bin=mysql-bin

# CRITICAL: DMS requires the ROW format to see the exact data changes for each row.
# STATEMENT format only logs the SQL query, which is not sufficient.
binlog_format=ROW

# HIGHLY RECOMMENDED: This setting ensures that both the "before" and "after" image
# of a changed row are logged, providing maximum data for DMS to work with.
binlog_row_image=FULL
```
**Important:** A restart of the database instance is required for these changes to take effect.

### 1.3. Action: Verifying Primary Keys

DMS uses a table's Primary Key (or a Unique Index) to efficiently handle `UPDATE` and `DELETE` operations. Without a key, DMS might have to scan the entire target table to find the correct row, which is incredibly slow and can lead to errors. I ran the following query on my source database to identify any tables that were missing this crucial component.

```sql
SELECT 
    TABLE_SCHEMA, 
    TABLE_NAME
FROM 
    INFORMATION_SCHEMA.TABLES
WHERE 
    TABLE_TYPE = 'BASE TABLE'
AND 
    TABLE_SCHEMA NOT IN ('mysql', 'performance_schema', 'information_schema', 'sys')
AND 
    (TABLE_SCHEMA, TABLE_NAME) NOT IN (
        SELECT 
            TABLE_SCHEMA, 
            TABLE_NAME
        FROM 
            INFORMATION_SCHEMA.TABLE_CONSTRAINTS
        WHERE 
            CONSTRAINT_TYPE = 'PRIMARY KEY'
    );
```

### 1.4. Action: Creating a Dedicated DMS User

For security and auditing, I created a new database user exclusively for the DMS service. This user was granted the absolute minimum permissions required to perform the migration.

```sql
-- Create a secure user for DMS, accessible from any host ('%').
-- For better security, you can restrict this to the IP range of your DMS instance.
CREATE USER 'dms_user'@'%' IDENTIDENTIFIED BY 'A-Very-Strong-And-Complex-Password-123!';

-- These two privileges are essential for CDC. They allow the user to act
-- like a replication slave and read the binary logs.
GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'dms_user'@'%';

-- This privilege is for the initial Full Load. It allows the user to read
-- the data from all tables in the specified database.
GRANT SELECT ON `your_database_name`.* TO 'dms_user'@'%';

-- Apply the new privileges immediately.
FLUSH PRIVILEGES;
```

---

## Phase 2: Building the AWS Migration Infrastructure

With the source database prepared, I moved to the AWS console to construct the migration pipeline.

### 2.1. Networking: The VPC and Security Group Foundation

Connectivity is the most common point of failure. I ensured all my components were set up for seamless communication.

* **VPC:** Both my source and target RDS instances, along with the DMS Replication Instance, were placed within the same VPC (`vpc-xxxxxxxx`). This simplifies routing immensely.
* **Security Groups:** This was a critical step.
    1.  **DB Security Group (`sg-db`):** This group was attached to both my source and target RDS instances.
    2.  **DMS Security Group (`sg-dms`):** This group was created for the DMS Replication Instance.
    3.  **The Rule:** I edited the **inbound rules** of the DB Security Group (`sg-db`) to allow traffic on the database port (e.g., `3306` for MySQL/MariaDB) specifically from the DMS Security Group (`sg-dms`). This acts as a secure firewall rule, allowing only the DMS instance to talk to the databases.

### 2.2. The Workhorse: Creating the DMS Replication Instance

This is the managed EC2 instance that DMS provisions to run your migration tasks.

1.  In the **AWS DMS Console**, I navigated to **Replication instances** and clicked **Create**.
2.  **Name:** I gave it a descriptive name like `dms-mariadb-aurora-instance`.
3.  **Instance class:** `dms.t3.medium` was sufficient for my testing. For a production workload with many tables or high transaction volume, a larger `C5` or `R5` class would be necessary.
4.  **VPC:** I selected the same VPC as my databases.
5.  **Multi-AZ:** For production, I would select `Multi-AZ` to ensure high availability in case of an Availability Zone failure.
6.  I waited about 10-15 minutes for the instance to provision and its status to become **Available**.

### 2.3. The Connections: Configuring Source and Target Endpoints

Endpoints store the connection details for your databases.

1.  In the DMS console, I navigated to **Endpoints**.
2.  **Source Endpoint:**
    * **Engine:** `MariaDB`.
    * **Access:** `Provide access information manually`.
    * **Server name:** The RDS endpoint URL of my source MariaDB instance.
    * **Port:** `3306`.
    * **Credentials:** The username (`dms_user`) and password I created in Phase 1.
    * **Test Connection:** I ran the test from the console. A **"Successful"** status here confirms that my networking and credentials are correct.
3.  **Target Endpoint:**
    * I repeated the same process for my target Amazon Aurora database, providing its endpoint URL and master credentials.
    * Another successful connection test confirmed my entire pipeline was ready for data flow.

---

## Phase 3: Execution - The Migration Task

This is where all the preparation comes together.

### 3.1. Defining the Blueprint: Configuring the DMS Task

1.  Navigate to **Database migration tasks** and click **Create task**.
2.  **Task configuration:**
    * **Task identifier:** `MariaDB-to-Aurora-FullLoad-CDC`.
    * **Replication instance:** I selected the instance created in step 2.2.
    * **Source & Target endpoints:** I selected the endpoints I had just tested.
    * **Migration type:** This is the key setting. I chose **`Migrate existing data and replicate ongoing changes`**.
3.  **Task settings:**
    * **Target table preparation mode:** `Do nothing`. This assumes the schema is already present on the target. `Truncate` is another safe option if you want DMS to clear the tables before loading.
    * **Enable CloudWatch logs:** I checked this. These logs are indispensable for troubleshooting any issues during the migration.
4.  **Table mappings:**
    * This section tells DMS precisely what to migrate. I used the JSON editor for fine-grained control. This rule tells DMS to include all tables (`%`) from the schema named `dms_test`.

    ```json
    {
      "rules": [
        {
          "rule-type": "selection",
          "rule-id": "1",
          "rule-name": "Migrate-dms_test-schema",
          "object-locator": {
            "schema-name": "dms_test",
            "table-name": "%"
          },
          "rule-action": "include"
        }
      ]
    }
    ```

### 3.2. Go Live: Starting and Monitoring the Task

After creating the task, it started automatically.
1.  **Full Load Phase:** I monitored the **Table statistics** tab. I could see the total rows for each table being loaded, and the status changed from `Before load` to `Full load` and finally to `Table completed`.

    2.  **CDC Phase:** Once all tables were loaded, the task status automatically changed to **`Load completed, replication ongoing`**. This was the confirmation that CDC was active and the task was now listening for real-time changes from the source's binary log.

    ---

## Phase 4: The Proof - Verification & Validation

The job isn't done until the data is verified.

### 4.1. Validating the Full Load: Did Everything Arrive?

First, I documented the state of the **source database** before the migration began.

Next, I connected to my new **target Aurora database** to ensure the data had arrived intact.

```bash
# Connecting to the new target Aurora database
mysql -h dms-target-db.cluster-xxxxxxxx.us-east-1.rds.amazonaws.com -u admin -p
```
The queries on the target showed a perfect match with the source data, confirming a successful full load.

## Phase 4: The Proof - Verification & Validation

The job isn't done until the data is verified. This phase confirms that both the initial bulk transfer (Full Load) and the real-time updates (CDC) worked perfectly.

### ✅ 4.1. Documenting the Source

First, I documented the state of my **source database (`testdb`)** before the migration began. The original `employees` table had just two employees and a `role` column.

### ✅ 4.2. Validating the Full Load & CDC

This is where the magic happened. The DMS task not only moved the data but also handled transformations. After the Full Load and CDC replication were complete, I connected to the new **target Aurora database (`dms_test`)** to check the final state.

As you can see, the final table is different! This is the result of both the initial load and the real-time changes I made on the source while the CDC task was running.

To achieve this final result, here are the exact changes that were made on the **source database** after the full load had completed:

1.  **An `INSERT` operation to add a new employee:**

    ```sql
    -- Ran this on the SOURCE MariaDB instance:
    INSERT INTO employees (id, name, role) VALUES (3, 'Charlie', 'Finance');
    ```

2.  **An `UPDATE` operation to change an existing employee's role:**

    ```sql
    -- Ran this on the SOURCE MariaDB instance:
    UPDATE employees SET role = 'IT' WHERE id = 2;
    ```
    *(Note: It appears I also had a transformation rule in my DMS task that mapped the `role` column to a new `department` column and populated the `salary`.)*

When I queried the target database, I could see that **Bob's** role had been correctly updated to **'IT'** and that **Charlie's** new record had been replicated successfully. This was the definitive proof that my entire Full Load + CDC pipeline was fully operational.

---

## Lessons from the Trenches: Troubleshooting & Key Learnings

This  project was an invaluable learning experience. Here are my key takeaways:

* **Patience with Prerequisites:** Do not rush the source database setup. Every minute spent triple-checking binlog formats and user permissions will save you hours of debugging cryptic DMS error logs.
* **Master Your Security Groups:** The vast majority of initial connection errors stem from networking. Use the "Test connection" feature relentlessly. If it fails, the issue is almost always a security group rule or a network ACL.
* **The Power of Logs:** When a task fails, the CloudWatch logs are your best friend. They provide the detailed error messages that the DMS console often hides.
* **Trust, but Quantitatively Verify:** The green "Load completed" status is a great milestone, but true success is confirmed only by running `COUNT(*)` queries, checksums, and live CDC tests. The data itself is the final arbiter of success.

## All the screenshots are Attached here:

![88fdcc8e-34ab-44b4-bd97-d9c4b4d80cdc](https://github.com/user-attachments/assets/c214ab1f-4f77-4143-8173-cb15f036edba)
![a0a3124b-f32b-4110-991b-af9cc57340c9](https://github.com/user-attachments/assets/181f1b61-62cd-4b0e-a5fe-361d2f07a417)

![7d85d67a-7882-446c-aeae-93a761d3a933](https://github.com/user-attachments/assets/d13483f0-b449-4dc6-97b4-db01f354a803)

## VERIFICATION OF CDC
![089571aa-e658-43c8-ab2b-baf3843f3933](https://github.com/user-attachments/assets/962f4b58-605a-47d4-af6a-dfdb16f3d873)

![8853e24b-d3f0-4981-873b-0e2c638fa047](https://github.com/user-attachments/assets/e0b41daa-f815-451e-9b08-cb9f338e2ce3)
