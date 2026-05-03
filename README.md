# 🗄️ APEX Distributed Database System

> **CIS 440 – Distributed Database Systems** | Minnesota State University, Mankato  
> **Team:** Kevin Trcka · Tony Moncelle · James Kemp · Yisehak Belay · Mattaniah Tsegaye · Amir Abaraya · Dawit Demsis  
> **Stack:** MySQL · MariaDB Galera Cluster · VLANs · ASA Firewall · Oracle-style DDBMS design

---

## Overview

APEX is a global digital marketing company expanding into **Los Angeles, Tokyo, and Buenos Aires**. This project designs and implements the full distributed database infrastructure to support multi-region operations — covering employees, contracts, projects, clients, billing, and currency management across three geographically distributed nodes.

The system uses a **MariaDB Galera Cluster** for synchronous multi-master replication, ensuring that a failure at any single node does not interrupt operations at the other two regions.

---

## Architecture

### Infrastructure Design

```
┌──────────────────────────────────────────────────────────┐
│                    APEX Global Network                    │
│                                                          │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │  Los Angeles │    │    Tokyo    │    │Buenos Aires │  │
│  │   Node 1    │◄──►│   Node 2    │◄──►│   Node 3    │  │
│  │  (Primary)  │    │  (Replica)  │    │  (Replica)  │  │
│  └─────────────┘    └─────────────┘    └─────────────┘  │
│         │                  │                  │          │
│    ASA Firewall       ASA Firewall       ASA Firewall    │
│    VLAN Segment       VLAN Segment       VLAN Segment    │
└──────────────────────────────────────────────────────────┘
```

### Cluster Management

```bash
# START CLUSTER

# Node 1 (Primary — must start first)
sudo galera_new_cluster

# Node 2
sudo systemctl start mariadb

# Node 3
sudo systemctl start mariadb

# STOP CLUSTER (reverse order)
sudo systemctl stop mariadb   # Node 3
sudo systemctl stop mariadb   # Node 2
sudo systemctl stop mariadb   # Node 1

# Check cluster status
sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep%'"
sudo systemctl status mariadb
```

---

## Database Schema

### Core Tables (selected)

```sql
-- Employee table (with role-based access control)
CREATE TABLE EMPLOYEE (
    EMP_ID      INTEGER NOT NULL AUTO_INCREMENT,
    DEPT_ID     INTEGER NOT NULL,
    EMP_ROLE_ID INTEGER NOT NULL,
    PERSON_ID   INTEGER NOT NULL,
    CONSTRAINT PK_EMP_ID PRIMARY KEY (EMP_ID),
    CONSTRAINT FK_EMPLOYEE_DEPT_ID FOREIGN KEY (DEPT_ID) REFERENCES DEPARTMENT(DEPT_ID),
    CONSTRAINT FK_EMPLOYEE_EMP_ROLE_ID FOREIGN KEY (EMP_ROLE_ID) REFERENCES EMPLOYEE_ROLE(EMP_ROLE_ID),
    CONSTRAINT FK_EMPLOYEE_PERSON_ID FOREIGN KEY (PERSON_ID) REFERENCES PERSON(PERSON_ID)
);

-- Department table
CREATE TABLE DEPARTMENT (
    DEPT_ID   INTEGER     NOT NULL AUTO_INCREMENT,
    DEPT_NAME VARCHAR(50) NOT NULL,
    CONSTRAINT PK_DEPT_ID PRIMARY KEY (DEPT_ID)
);

-- Department-Address junction
CREATE TABLE DEPARTMENT_ADDRESS (
    DEPT_ADDRESS_ID INTEGER NOT NULL AUTO_INCREMENT,
    DEPT_ID         INTEGER NOT NULL,
    ADDRESS_ID      INTEGER NOT NULL,
    CONSTRAINT PK_DEPT_ADDRESS_ID PRIMARY KEY (DEPT_ADDRESS_ID),
    CONSTRAINT FK_DEPT_ADDRESS_DEPT_ID    FOREIGN KEY (DEPT_ID)    REFERENCES DEPARTMENT(DEPT_ID),
    CONSTRAINT FK_DEPT_ADDRESS_ADDRESS_ID FOREIGN KEY (ADDRESS_ID) REFERENCES ADDRESS(ADDRESS_ID)
);
```

### Setup Commands
```sql
-- Required before running — fixes primary key sequencing in cluster
SET GLOBAL AUTO_INCREMENT_INCREMENT = 1;
SET GLOBAL AUTO_INCREMENT_OFFSET = 1;
SHOW VARIABLES LIKE 'auto_increment%';

-- Disable FK checks during bulk load, re-enable after
SET FOREIGN_KEY_CHECKS = 0;
-- ... run all CREATE TABLE statements ...
SET FOREIGN_KEY_CHECKS = 1;
```

---

## Security Design

- **VLANs** segment each regional office's internal network, isolating traffic between departments
- **ASA Firewalls** deployed at all three sites filter inbound/outbound traffic and enforce access policies
- **Role-Based Access Control (RBAC)** limits read/write permissions by employee role — not all roles can access all regions
- **Human error mitigation** — all changes require approval workflow; training protocols documented

---

## Scalability & Availability

| Concern | Solution |
|---|---|
| Node failure | Galera synchronous replication — any node can take over instantly |
| Currency differences | Each invoice links to a `currency_id`; employees paid in their local region's currency |
| Data consistency | Synchronous replication ensures no split-brain across LA, Tokyo, Buenos Aires |
| Growth | Schema designed to add new regions without restructuring core tables |

---

## Perspectives

| Team Member | Ownership Area |
|---|---|
| Tony Moncelle | Infrastructure overview, global expansion rationale |
| James Kemp | Billing, financial integrity, currency handling, invoice tables |
| Kevin Trcka | Security architecture, VLAN design, firewall rules, RBAC |
| Amir Abaraya | Scalability, availability, failover design |
| Yisehak Belay | Database schema, cluster setup, SQL tables & insert statements |
| Mattaniah Tsegaye | ERD design, data modeling |
| Dawit Demsis | Infrastructure diagram, deployment planning |

---

## Project Structure

```
distributed-database-system/
├── sql/
│   └── Phase_2_Group_SQL_Tables_and_Insert_Statements.sql   # Full schema
├── docs/
│   ├── CIS_440_Project_Phase_1.docx    # Phase 1: requirements & design
│   └── APEX_Distributed_DB_Phase_2.docx # Phase 2: implementation details
├── cluster/
│   └── Starting_and_Stopping_Cluster.txt  # Galera cluster ops guide
└── README.md
```

---

## ERD

Full Entity-Relationship Diagram available on Lucidchart:  
🔗 [APEX ERD + Infrastructure Diagram](https://lucid.app/lucidchart/e48846fa-864f-4733-b4ac-1f8fe7b21614/edit)

*(Page 1: ERD · Page 2: Infrastructure Diagram)*
