# 5-Day Developer Bootcamp — Detailed Table of Contents

**Duration:** 8 hours/day | **Total:** 40 hours
**Format:** Theory + Demonstrations + Hands-On Labs + Activities

---

## Program Overview

| Day | Topic | Core Focus |
|-----|-------|------------|
| Day 1 | SDLC and Git | Software lifecycle, version control workflows |
| Day 2 | SQL (MySQL) and NoSQL (MongoDB) | Relational vs document databases |
| Day 3 | GCP | Cloud essentials and application deployment |
| Day 4 | Azure | Cloud essentials and application deployment |
| Day 5 | AI Tools for Developers | Coding assistants, business communication, AI productivity |

---

---

# DAY 1 — SDLC and Git
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 1, participants will be able to:
- Explain all phases of SDLC and map real-world work to each phase
- Choose appropriate SDLC models for different project scenarios
- Initialize and manage Git repositories locally and remotely
- Work confidently with branches, merges, rebases, and pull requests
- Resolve merge conflicts and recover from mistakes using Git
- Collaborate on a shared repository using a professional Git workflow

---

## Part 1 — Software Development Life Cycle (SDLC)
**Time: 3 Hours**

---

### Section 1.1 — Introduction to SDLC
**Time: 30 min | Difficulty: Beginner**

- What is SDLC and why it exists
- The cost of skipping phases (real incident examples)
- Who participates in each phase (developers, QA, BA, PM, architects)
- SDLC in small teams vs large enterprises

**Real-World Scenario:**
A startup ships a feature without a testing phase. What goes wrong and how SDLC would have prevented it.

**Activity: SDLC Phase Mapping (15 min)**
- Given a list of 10 work items (e.g., "write test cases", "gather requirements", "deploy to production"), participants map each to the correct SDLC phase
- Discuss in groups, debrief as a class

---

### Section 1.2 — SDLC Phases Deep Dive
**Time: 45 min | Difficulty: Beginner**

- Phase 1: Planning — scope, feasibility, resource allocation
- Phase 2: Requirements Analysis — functional vs non-functional requirements
- Phase 3: System Design — HLD vs LLD, architecture decisions
- Phase 4: Implementation — coding standards, code reviews
- Phase 5: Testing — unit, integration, regression, UAT
- Phase 6: Deployment — release strategies, rollback planning
- Phase 7: Maintenance — monitoring, bug fixes, enhancements

**Activity: Requirements Breakdown (20 min)**
- Scenario: "Build an online food ordering app"
- Teams write 5 functional and 3 non-functional requirements
- Share with class; discuss gaps and overlaps

---

### Section 1.3 — SDLC Models
**Time: 45 min | Difficulty: Beginner–Intermediate**

- Waterfall Model — phases, strengths, when to use it
- V-Model — testing at every phase, comparison with Waterfall
- Iterative and Incremental Model — delivering in cycles
- Agile Model — sprints, backlog, ceremonies (Scrum framework overview)
- Spiral Model — risk-driven, enterprise usage
- DevOps Model — bridging Dev and Ops, continuous everything

**Model Comparison Table:**

| Model | Best For | Key Risk | Delivery Style |
|-------|----------|----------|----------------|
| Waterfall | Fixed requirements | Late feedback | Single release |
| Agile | Changing requirements | Scope creep | Iterative |
| Spiral | High-risk projects | Complex management | Risk-driven |
| DevOps | Continuous delivery | Toolchain complexity | Continuous |

**Real-World Scenario:**
A bank uses Waterfall for core banking systems. A fintech startup uses Agile. Why?

**Activity: Model Selection Challenge (15 min)**
- 4 project briefs given to teams
- Each team selects the best SDLC model and justifies the decision
- Class votes and discusses

---

### Section 1.4 — Agile and Scrum in Practice
**Time: 30 min | Difficulty: Intermediate**

- User Stories, Epics, and Story Points
- Sprint Planning, Daily Standup, Sprint Review, Retrospective
- Product Backlog vs Sprint Backlog
- Definition of Done (DoD)
- Agile tools overview: Jira, Trello, Azure DevOps

**Activity: Mini Sprint Simulation (20 min)**
- Teams receive a product backlog of 8 user stories
- Estimate story points using planning poker (simplified)
- Select items for a 2-week sprint
- Write a Definition of Done for one story

---

### Section 1.5 — SDLC in the Real World (Case Studies)
**Time: 30 min | Difficulty: Intermediate**

- How JPMC structures large project delivery
- How e-commerce teams run rapid release cycles
- DevSecOps: integrating security into every SDLC phase
- Common failures: what happens when SDLC is ignored

**Group Discussion: "What phase is most skipped in your projects and why?" (10 min)**

---

## Part 2 — Git: Version Control System
**Time: 5 Hours**

---

### Section 2.1 — Version Control Concepts
**Time: 30 min | Difficulty: Beginner**

- What is version control and why developers need it
- Centralized vs Distributed VCS
- Git vs SVN vs Mercurial — why Git won
- Core Git concepts: repository, commit, working tree, staging area, HEAD

**Real-World Scenario:**
Two developers edit the same file without version control. What disaster unfolds?

---

### Section 2.2 — Git Installation and Setup
**Time: 20 min | Difficulty: Beginner**

- Installing Git on Windows, macOS, Linux
- Global configuration: `git config --global user.name / user.email`
- SSH key setup for GitHub/GitLab
- Introduction to `.gitignore` — what to never commit (credentials, build files)

**Hands-On Lab 1: Git Environment Setup (15 min)**
- Install and verify Git
- Configure name, email, default editor
- Generate SSH key, add to GitHub
- Clone a test repository over SSH

---

### Section 2.3 — Core Git Workflow
**Time: 45 min | Difficulty: Beginner**

- `git init` — creating a local repository
- `git status` and `git log` — understanding your repo state
- `git add` — staging changes (whole file vs partial: `git add -p`)
- `git commit` — writing meaningful commit messages (Conventional Commits standard)
- `git diff` — comparing working tree, staging, and commits
- `.gitignore` patterns and common templates

**Hands-On Lab 2: First Commit Workflow (30 min)**
- Initialize a repo for a sample project
- Create files, stage selectively using `git add -p`
- Commit with a properly formatted message
- Modify a file, view diff, commit the update
- Read the commit log and understand each field

---

### Section 2.4 — Branching and Merging
**Time: 60 min | Difficulty: Beginner–Intermediate**

- What is a branch and why it matters
- `git branch`, `git checkout`, `git switch` — creating and switching branches
- Branching strategies:
  - Feature Branching
  - Git Flow (main, develop, feature, release, hotfix)
  - Trunk-Based Development
- `git merge` — fast-forward vs three-way merge
- `git rebase` — linear history, when to use vs merge
- `git cherry-pick` — picking specific commits across branches

**Real-World Scenario:**
A team of 5 developers all working on different features simultaneously. How Git Flow keeps them from stepping on each other.

**Hands-On Lab 3: Branching and Merging (30 min)**
- Create a `develop` branch from `main`
- Create a `feature/user-login` branch from `develop`
- Make commits on the feature branch
- Merge feature back into `develop`
- Observe fast-forward vs merge commit behavior

---

### Section 2.5 — Merge Conflicts: Understanding and Resolving
**Time: 30 min | Difficulty: Intermediate**

- Why conflicts happen
- Reading conflict markers (`<<<<`, `====`, `>>>>`)
- Resolving conflicts in VS Code, IntelliJ, and command line
- `git mergetool` setup
- Strategies to minimize conflicts (small commits, communicate with team)

**Hands-On Lab 4: Conflict Resolution (25 min)**
- Two branches modify the same line in the same file
- Attempt merge — conflict is created
- Resolve manually using VS Code conflict editor
- Complete the merge and verify the result

---

### Section 2.6 — Working with Remote Repositories
**Time: 45 min | Difficulty: Beginner–Intermediate**

- `git remote add origin` — connecting to GitHub/GitLab
- `git push`, `git pull`, `git fetch` — syncing with remote
- Difference between `pull` and `fetch + merge`
- Remote tracking branches
- Forking vs cloning — open source contribution model
- `git push --force` vs `git push --force-with-lease` — dangers explained

**Hands-On Lab 5: Push and Pull Workflow (20 min)**
- Push local repository to GitHub
- Make a change directly on GitHub (via web)
- Pull the change back locally
- Simulate a push rejection and resolve by pulling first

---

### Section 2.7 — Pull Requests and Code Review Workflow
**Time: 30 min | Difficulty: Intermediate**

- What is a Pull Request (PR) / Merge Request (MR)
- Opening a well-described PR — title, description, linked issue
- Reviewing code in GitHub — line comments, suggestions, approvals
- Branch protection rules — requiring reviews before merge
- Squash merge vs merge commit vs rebase merge

**Hands-On Lab 6: Pull Request Workflow (25 min)**
- Push a feature branch to GitHub
- Open a PR with title and description
- Partner reviews and leaves comments
- Author addresses feedback and pushes updates
- Reviewer approves and merges PR

---

### Section 2.8 — Git Recovery and Advanced Commands
**Time: 30 min | Difficulty: Intermediate–Advanced**

- `git stash` — saving uncommitted work temporarily
- `git reset` — soft, mixed, hard reset explained with examples
- `git revert` — undoing commits safely on shared branches
- `git reflog` — recovering lost commits
- `git bisect` — binary search to find the commit that introduced a bug
- `git tag` — marking releases (lightweight vs annotated)

**Real-World Scenario:**
You accidentally ran `git reset --hard` and lost 2 hours of work. How `git reflog` saves you.

**Hands-On Lab 7: Recovery Scenarios (20 min)**
- Stash changes, switch branch, apply stash
- Do a hard reset; recover the lost commit using `git reflog`
- Revert a commit that broke a feature

---

### Section 2.9 — Git Best Practices and Team Workflows
**Time: 20 min | Difficulty: All Levels**

- Commit message standards (Conventional Commits, Gitmoji)
- When to commit — atomic commits vs monolithic commits
- Never commit secrets — using `.gitignore`, `git-secrets`, environment variables
- Branch naming conventions: `feature/`, `bugfix/`, `hotfix/`, `release/`
- Tagging releases: semantic versioning (`v1.2.3`)

---

### Day 1 Capstone Activity — Team Git Collaboration Simulation (45 min)
**Difficulty: Intermediate**

Teams of 3 simulate a real team workflow:

1. One person sets up a GitHub repository and adds others as collaborators
2. Each person creates a feature branch and implements a small feature
3. All features are pushed and PRs are opened
4. Team reviews each other's PRs and leaves feedback
5. Merge conflicts are intentionally created and resolved
6. A release tag `v1.0.0` is applied to main after all merges

**Debrief:** Discuss what slowed the team down, what Git workflow decisions helped or hurt.

---

## Day 1 Summary
- SDLC phases and models mapped to real projects
- Git fundamentals: init, add, commit, push, pull
- Branching strategy: Git Flow
- PR-based team collaboration
- Conflict resolution and recovery

## Common Gotchas — Day 1
- `git pull` on wrong branch — always check `git status` and `git branch` before pulling
- Committing build artifacts — always set up `.gitignore` before first commit
- Hard reset on a shared branch — use `git revert` on shared branches, never `reset --hard`
- Rebase vs merge confusion — rebase rewrites history; never rebase shared branches

---
---

# DAY 2 — SQL Database (MySQL) and NoSQL (MongoDB)
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 2, participants will be able to:
- Design and query a relational database using MySQL
- Understand normalization, indexing, and transactions
- Insert, query, update, and aggregate data in MongoDB
- Compare SQL and NoSQL and choose the right database for a use case
- Connect both databases to a backend application

---

## Part 1 — SQL with MySQL
**Time: 4 Hours**

---

### Section 1.1 — Relational Database Concepts
**Time: 30 min | Difficulty: Beginner**

- What is a relational database
- Tables, rows, columns, primary keys, foreign keys
- Relationships: one-to-one, one-to-many, many-to-many
- ACID properties: Atomicity, Consistency, Isolation, Durability
- When to choose SQL over NoSQL

**Real-World Scenario:**
An e-commerce platform managing customers, orders, and products — why relational structure is the right choice.

---

### Section 1.2 — MySQL Setup and Database Design
**Time: 30 min | Difficulty: Beginner**

- Installing MySQL and MySQL Workbench
- Creating databases and users, granting privileges
- Data types: INT, VARCHAR, TEXT, DATE, DECIMAL, BOOLEAN, ENUM
- Designing an Entity Relationship Diagram (ERD)
- Normalization: 1NF, 2NF, 3NF — with examples and anti-patterns

**Hands-On Lab 1: Database Design (20 min)**
- Design an ERD for a library management system
  - Tables: Books, Authors, Members, Loans
- Create the schema in MySQL Workbench
- Define primary keys, foreign keys, and constraints

---

### Section 1.3 — SQL Fundamentals: DDL and DML
**Time: 45 min | Difficulty: Beginner**

- DDL: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`
- DML: `INSERT`, `UPDATE`, `DELETE`, `SELECT`
- `WHERE`, `ORDER BY`, `LIMIT`, `OFFSET`
- `LIKE`, `IN`, `BETWEEN`, `IS NULL`
- Column aliases, table aliases

**Hands-On Lab 2: CRUD Operations (30 min)**
- Insert 10+ records into Books, Authors, Members, Loans tables
- Select all members who borrowed a book in the last 30 days
- Update a book's availability status
- Delete a loan record and check referential integrity

---

### Section 1.4 — Joins and Relationships
**Time: 45 min | Difficulty: Intermediate**

- `INNER JOIN` — matching records in both tables
- `LEFT JOIN` / `RIGHT JOIN` — including unmatched records
- `FULL OUTER JOIN` — all records from both sides
- `SELF JOIN` — joining a table with itself (org hierarchy example)
- `CROSS JOIN` — cartesian product (use cases and dangers)
- Chaining multiple joins

**Visual Aid:** Join diagrams with real examples

**Hands-On Lab 3: Join Queries (25 min)**
- List all books with their authors (INNER JOIN)
- Find all members who have never borrowed a book (LEFT JOIN + IS NULL)
- Show all loans with member name and book title (multi-join)
- Find all books borrowed more than once (Self-join with aggregation)

---

### Section 1.5 — Aggregation and Grouping
**Time: 30 min | Difficulty: Intermediate**

- `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`
- `GROUP BY` — grouping results by column
- `HAVING` — filtering on aggregated values (vs WHERE)
- `DISTINCT` — unique values
- `ROLLUP` and `CUBE` for multi-level summaries (overview)

**Hands-On Lab 4: Aggregation Queries (20 min)**
- Count how many books each member has borrowed
- Find the author with the most books in the system
- Calculate the average loan duration per member
- List all members who have borrowed more than 3 books (`HAVING`)

---

### Section 1.6 — Subqueries and CTEs
**Time: 30 min | Difficulty: Intermediate**

- Scalar subqueries in SELECT
- Subqueries in WHERE clause
- Correlated subqueries
- `EXISTS` and `NOT EXISTS`
- Common Table Expressions (CTEs) with `WITH` clause
- Recursive CTEs — hierarchy traversal

**Hands-On Lab 5: Subqueries and CTEs (15 min)**
- Find books that cost more than the average price using a subquery
- List members who borrowed the most popular book (subquery in WHERE)
- Rewrite same query using a CTE
- Build a recursive CTE for a manager–employee hierarchy

---

### Section 1.7 — Indexes, Transactions, and Performance
**Time: 30 min | Difficulty: Intermediate–Advanced**

- Why indexes matter — B-Tree index internals
- `CREATE INDEX` — single column, composite, unique indexes
- When NOT to index (write-heavy tables, low-cardinality columns)
- `EXPLAIN` and `EXPLAIN ANALYZE` — reading query plans
- Transactions: `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`
- Isolation levels: READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE
- Deadlocks — causes and how to avoid them

**Hands-On Lab 6: Performance Tuning (20 min)**
- Run a slow query, examine `EXPLAIN` output
- Add an index on a frequently queried column
- Run the same query, compare execution plan
- Simulate a transaction with a SAVEPOINT and partial rollback

---

### Section 1.8 — Stored Procedures, Views, and Triggers
**Time: 30 min | Difficulty: Advanced**

- Views — virtual tables, updatable vs read-only views
- Stored Procedures — parameterized reusable SQL logic
- Functions — scalar functions vs stored procedures
- Triggers — BEFORE and AFTER triggers, audit logging use case

**Hands-On Lab 7: Stored Procedure and View (20 min)**
- Create a view: "ActiveLoans" showing all currently borrowed books
- Write a stored procedure: `GetMemberHistory(member_id)` returning all loan history
- Create an audit trigger that logs every DELETE on the Loans table

---

## Part 2 — NoSQL with MongoDB
**Time: 4 Hours**

---

### Section 2.1 — NoSQL Concepts and MongoDB Fundamentals
**Time: 30 min | Difficulty: Beginner**

- What is NoSQL and why it was invented
- Types of NoSQL: Document, Key-Value, Column-family, Graph
- MongoDB architecture: documents, collections, databases
- BSON vs JSON
- When to choose MongoDB over MySQL
- MongoDB Atlas overview (cloud-hosted MongoDB)

**SQL vs MongoDB Terminology Map:**

| SQL | MongoDB |
|-----|---------|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Primary Key | `_id` |
| JOIN | `$lookup` |

---

### Section 2.2 — MongoDB Setup and CRUD Operations
**Time: 45 min | Difficulty: Beginner**

- Installing MongoDB Community Edition and MongoDB Compass
- `mongosh` — the MongoDB shell
- Creating databases and collections
- `insertOne()`, `insertMany()`
- `findOne()`, `find()` with filters
- `updateOne()`, `updateMany()`, `replaceOne()`
- `deleteOne()`, `deleteMany()`
- Document structure: embedded documents and arrays

**Hands-On Lab 8: MongoDB CRUD (30 min)**
- Design a document schema for a blog platform (posts, authors, comments)
- Insert 5 blog posts with embedded author info and comment arrays
- Find all posts by a specific author
- Update the tags array of a post using `$push`
- Delete all posts older than a specific date

---

### Section 2.3 — Query Operators and Filtering
**Time: 30 min | Difficulty: Intermediate**

- Comparison: `$eq`, `$ne`, `$gt`, `$lt`, `$gte`, `$lte`
- Logical: `$and`, `$or`, `$not`, `$nor`
- Array operators: `$in`, `$nin`, `$all`, `$elemMatch`, `$size`
- Element operators: `$exists`, `$type`
- Projection — returning only specific fields
- Sorting, limiting, skipping results

**Hands-On Lab 9: Query Operators (20 min)**
- Find all blog posts with more than 3 comments
- Find posts that contain both "Java" and "Spring" in their tags array
- Return only title and author, exclude `_id`
- Find posts where the author is based in either "Mumbai" or "Bangalore"

---

### Section 2.4 — Aggregation Pipeline
**Time: 45 min | Difficulty: Intermediate–Advanced**

- What is the aggregation pipeline
- `$match` — filter documents
- `$group` — group and compute aggregates
- `$project` — reshape documents
- `$sort`, `$limit`, `$skip`
- `$unwind` — flatten arrays
- `$lookup` — joining collections (like SQL JOIN)
- `$facet` — parallel aggregation pipelines
- Aggregation best practices (filter early, limit pipeline stages)

**Hands-On Lab 10: Aggregation Pipeline (30 min)**
- Count total posts per author using `$group`
- Find the most commented post using `$sort` + `$limit`
- Unwind the comments array and find the top commenter
- Use `$lookup` to join authors collection with posts

---

### Section 2.5 — Indexing and Performance in MongoDB
**Time: 30 min | Difficulty: Intermediate–Advanced**

- Single field indexes
- Compound indexes and index order
- Text indexes — full text search
- TTL indexes — auto-expiring documents (session management, logs)
- `explain()` — analyzing query performance
- Index selectivity and covered queries
- When to embed vs when to reference (data modeling decisions)

**Hands-On Lab 11: MongoDB Indexing (20 min)**
- Create a compound index on `{author, createdDate}`
- Run a query and analyze with `explain("executionStats")`
- Create a text index on `title` and `body` fields
- Perform a `$text` search across all posts

---

### Section 2.6 — Connecting MongoDB to a Node.js / Java Application
**Time: 30 min | Difficulty: Intermediate**

- MongoDB Node.js driver vs Mongoose ODM
- Connecting with a URI string
- Basic Mongoose model definition with schema validation
- Spring Data MongoDB quick overview (for Java developers)
- Connection pooling and error handling

**Hands-On Lab 12: Application Integration (20 min)**
- Create a minimal Node.js app or Spring Boot project
- Connect to MongoDB (local or Atlas)
- Write a route that inserts a post and retrieves all posts
- Test with Postman

---

### Day 2 Capstone Activity — SQL vs NoSQL Decision Workshop (30 min)
**Difficulty: All Levels**

Teams receive 5 application scenarios:
1. Hospital patient management system
2. Real-time chat application
3. Banking ledger system
4. Product catalog for an e-commerce site
5. IoT sensor data storage

Each team:
- Chooses SQL, NoSQL, or a hybrid approach
- Designs a high-level schema
- Justifies their decision based on access patterns, consistency needs, and scalability

---

## Day 2 Summary
- Relational database design, SQL queries, joins, aggregations, indexes, transactions
- MongoDB document model, CRUD, aggregation pipeline, indexing
- SQL vs NoSQL trade-offs with real-world context

## Common Gotchas — Day 2
- Forgetting foreign key constraints lead to orphaned records in MySQL
- Using `find()` without a filter in MongoDB on a large collection — always add a query filter
- Not indexing fields used in `WHERE` / `find()` queries — biggest performance mistake
- Embedding too much data in MongoDB documents — documents have a 16MB size limit

---
---

# DAY 3 — GCP (Google Cloud Platform)
## Essential Services and Application Deployment
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 3, participants will be able to:
- Navigate GCP Console and use the `gcloud` CLI
- Understand core GCP services: Compute, Storage, Networking, Databases, IAM
- Deploy applications to GCP using Cloud Run, App Engine, and GKE
- Set up CI/CD with Cloud Build
- Monitor applications using Cloud Monitoring and Logging

---

## Part 1 — GCP Foundations
**Time: 2.5 Hours**

---

### Section 1.1 — GCP Overview and Core Concepts
**Time: 30 min | Difficulty: Beginner**

- GCP vs AWS vs Azure — positioning and strengths
- GCP's global infrastructure: Regions, Zones, Points of Presence
- GCP Resource Hierarchy: Organization > Folder > Project > Resources
- Billing accounts, budgets, and cost alerts
- GCP Console walkthrough — finding services, using Cloud Shell

**Hands-On Lab 1: GCP Console Setup (15 min)**
- Create a free-tier GCP account
- Create a new Project
- Enable Cloud Shell, run `gcloud config list`
- Set up billing alert at $5

---

### Section 1.2 — Identity and Access Management (IAM)
**Time: 30 min | Difficulty: Beginner–Intermediate**

- IAM principals: Google accounts, Service Accounts, Groups
- IAM roles: Primitive, Predefined, Custom
- IAM policies — how permissions are granted
- Service Accounts — when and why to use them
- Principle of least privilege in practice
- Workload Identity for GKE (overview)

**Hands-On Lab 2: IAM Configuration (15 min)**
- Create a Service Account for an app
- Grant it `Storage Object Viewer` role
- Create a custom role with only `compute.instances.list` permission
- Test access using `gcloud` impersonation

---

### Section 1.3 — Compute Engine (Virtual Machines)
**Time: 45 min | Difficulty: Beginner–Intermediate**

- VM types: General purpose (E2, N2), Compute-optimized (C2), Memory-optimized (M2)
- Boot disks: Standard, SSD, Balanced
- Startup scripts — automating configuration on first boot
- Preemptible/Spot VMs — cost optimization
- Instance Groups — managed vs unmanaged
- Autoscaling and load balancing with Managed Instance Groups
- SSH access to VMs via Console and `gcloud`

**Hands-On Lab 3: Compute Engine VM (25 min)**
- Create an E2-micro VM (free tier eligible)
- SSH into the VM via Cloud Console
- Install Java / Node.js using a startup script
- Deploy a simple Hello World web server
- Access the server via the VM's external IP

---

### Section 1.4 — Cloud Storage
**Time: 30 min | Difficulty: Beginner**

- Object storage vs block storage vs file storage
- Buckets: naming, regions, storage classes (Standard, Nearline, Coldline, Archive)
- Object versioning, lifecycle management, retention policies
- Access control: uniform bucket-level access vs ACLs
- Signed URLs — temporary access for unauthenticated users
- `gsutil` command-line tool

**Hands-On Lab 4: Cloud Storage (20 min)**
- Create a multi-region bucket
- Upload a file using `gsutil cp`
- Enable versioning, overwrite the file, restore the previous version
- Generate a signed URL and access it in the browser
- Set a lifecycle rule to delete objects older than 30 days

---

### Section 1.5 — VPC Networking
**Time: 30 min | Difficulty: Intermediate**

- VPC vs on-premises networking
- Subnets — regional, auto vs custom mode
- Firewall rules — ingress and egress, tags-based targeting
- Cloud NAT — outbound internet access for private VMs
- Load balancers overview: HTTP(S), TCP, Internal
- Cloud DNS basics

**Hands-On Lab 5: VPC and Firewall (15 min)**
- Create a custom VPC with two subnets (dev and prod)
- Deploy a VM in the private subnet
- Create a firewall rule to allow HTTP traffic on port 8080
- Test connectivity between subnets

---

## Part 2 — GCP Managed Services
**Time: 2.5 Hours**

---

### Section 2.1 — Cloud SQL and Firestore
**Time: 45 min | Difficulty: Intermediate**

- Cloud SQL — fully managed MySQL, PostgreSQL, SQL Server
- Creating a Cloud SQL instance, connecting via Cloud Shell
- Connection options: Public IP, Private IP, Cloud SQL Auth Proxy
- Firestore — serverless NoSQL document database
- Firestore vs Datastore vs Bigtable — choosing the right one
- Firestore data model: documents, collections, subcollections
- Firestore security rules

**Hands-On Lab 6: Cloud SQL Setup (20 min)**
- Create a Cloud SQL MySQL instance (db-f1-micro)
- Connect via Cloud Shell using the SQL Auth Proxy
- Create a schema, insert and query records
- Connect Cloud SQL to the application deployed in Lab 3

---

### Section 2.2 — Cloud Run and Serverless
**Time: 45 min | Difficulty: Intermediate**

- What is Cloud Run — containerized serverless compute
- Cloud Run vs App Engine vs Cloud Functions
- Containerizing an application with Docker
- Pushing images to Artifact Registry (GCP's container registry)
- Deploying to Cloud Run — environment variables, concurrency, scaling to zero
- Cloud Functions — event-driven serverless functions
- Triggers: HTTP, Pub/Sub, Cloud Storage events

**Hands-On Lab 7: Cloud Run Deployment (30 min)**
- Containerize a simple REST API (Java Spring Boot or Node.js Express)
- Push Docker image to Artifact Registry
- Deploy to Cloud Run with 1 min max instances
- Test the endpoint
- Check Cloud Logging for request logs

---

### Section 2.3 — Google Kubernetes Engine (GKE)
**Time: 45 min | Difficulty: Intermediate–Advanced**

- Why Kubernetes on GCP
- GKE Autopilot vs Standard mode
- Creating a GKE cluster
- Deploying with `kubectl` — Pods, Deployments, Services
- GKE Ingress and Load Balancer
- Horizontal Pod Autoscaler on GKE
- Connecting GKE to Cloud SQL using Workload Identity
- GKE cost management: node auto-provisioning, spot node pools

**Hands-On Lab 8: GKE Deployment (30 min)**
- Create a GKE Autopilot cluster
- Deploy the containerized app as a Kubernetes Deployment
- Expose it with a LoadBalancer Service
- Scale the deployment manually, then enable HPA
- View cluster metrics in Cloud Console

---

### Section 2.4 — Cloud Pub/Sub and Event-Driven Architecture
**Time: 30 min | Difficulty: Intermediate**

- What is Pub/Sub — decoupled messaging at scale
- Topics, subscriptions, push vs pull delivery
- Pub/Sub vs Kafka comparison
- Use case: order processing pipeline, audit logging, microservices integration
- Dead letter topics and retry policies

**Hands-On Lab 9: Pub/Sub Messaging (15 min)**
- Create a Pub/Sub topic and subscription
- Publish a message using `gcloud`
- Pull and acknowledge the message
- Create a Cloud Function triggered by the topic

---

## Part 3 — CI/CD and Monitoring on GCP
**Time: 2 Hours**

---

### Section 3.1 — Cloud Build: CI/CD Pipeline
**Time: 45 min | Difficulty: Intermediate**

- Cloud Build concepts: triggers, build steps, substitutions
- `cloudbuild.yaml` — pipeline definition
- Connecting GitHub repository to Cloud Build trigger
- Build steps: test → build Docker image → push to Artifact Registry → deploy to Cloud Run
- Build history, logs, notifications

**Hands-On Lab 10: CI/CD Pipeline (30 min)**
- Connect a GitHub repo to Cloud Build
- Write a `cloudbuild.yaml` with 3 steps: test, build, deploy
- Push a commit and watch the pipeline execute automatically
- Introduce a failing test, observe the pipeline fail safely

---

### Section 3.2 — Cloud Monitoring and Logging
**Time: 30 min | Difficulty: Intermediate**

- Cloud Monitoring: metrics, dashboards, uptime checks, alerting policies
- Cloud Logging: log explorer, log-based metrics, log sinks
- Error Reporting — auto-detecting crashes in running services
- Cloud Trace — distributed tracing for latency analysis
- Setting up alerts: email, PagerDuty, Slack integration

**Hands-On Lab 11: Monitoring Setup (20 min)**
- Create a custom dashboard with CPU and request latency metrics for the Cloud Run service
- Set up an uptime check for the deployed endpoint
- Create an alerting policy: notify if error rate exceeds 5%
- Simulate a 500 error and verify the alert fires

---

### Section 3.3 — GCP Cost Management
**Time: 30 min | Difficulty: All Levels**

- GCP Pricing model — per-second billing, sustained use discounts
- Committed Use Contracts (CUDs) for Compute Engine
- Cost optimization tips for each service (Cloud Run to zero, Spot VMs, lifecycle rules)
- Budget alerts and billing exports to BigQuery
- GCP Pricing Calculator walkthrough

---

### Day 3 Capstone Activity — Deploy a 3-Tier Application on GCP (45 min)
**Difficulty: Intermediate**

Teams deploy a complete 3-tier app:
- Frontend: Static site on Cloud Storage + Cloud CDN
- Backend: REST API on Cloud Run (containerized)
- Database: Cloud SQL (MySQL)
- CI/CD: Cloud Build trigger on GitHub push
- Monitoring: Dashboard + alert for the backend service

Each team demos their working deployment and explains the architecture.

---

## Common Gotchas — Day 3
- Forgetting to enable APIs before using a service (each GCP service needs its API enabled)
- Cloud Run cold starts on first request when scaled to zero — use min instances for latency-sensitive apps
- Cloud SQL Auth Proxy required when connecting from outside GCP — do not expose public IP without SSL
- GKE default cluster can get expensive — use Autopilot or Spot node pools for labs

---
---

# DAY 4 — Azure
## Essential Services and Application Deployment
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 4, participants will be able to:
- Navigate Azure Portal and use the Azure CLI and Cloud Shell
- Understand Azure's core services compared to GCP and AWS equivalents
- Deploy applications using Azure App Service, Azure Container Apps, and AKS
- Set up CI/CD with Azure DevOps Pipelines
- Monitor applications with Azure Monitor and Application Insights

---

## Part 1 — Azure Foundations
**Time: 2.5 Hours**

---

### Section 1.1 — Azure Overview and Core Concepts
**Time: 30 min | Difficulty: Beginner**

- Azure positioning: enterprise-first cloud, strong Microsoft ecosystem integration
- Azure vs GCP vs AWS comparison across key services
- Azure global infrastructure: Regions, Availability Zones, Edge Locations
- Azure Resource Hierarchy: Tenant > Management Group > Subscription > Resource Group > Resources
- Azure Portal walkthrough, Azure CLI, Azure Cloud Shell
- Azure Free Account — what's free for 12 months

**GCP to Azure Service Mapping:**

| GCP | Azure | Purpose |
|-----|-------|---------|
| Compute Engine | Azure Virtual Machines | IaaS compute |
| Cloud Run | Azure Container Apps | Serverless containers |
| GKE | AKS | Managed Kubernetes |
| Cloud SQL | Azure SQL Database | Managed relational DB |
| Cloud Storage | Azure Blob Storage | Object storage |
| Cloud Build | Azure DevOps Pipelines | CI/CD |
| Cloud Monitoring | Azure Monitor | Observability |

**Hands-On Lab 1: Azure Environment Setup (15 min)**
- Activate Azure free account
- Create a Resource Group named `training-rg`
- Open Azure Cloud Shell, run `az account show`
- Set default resource group using `az configure`

---

### Section 1.2 — Azure Active Directory and Identity Management
**Time: 30 min | Difficulty: Intermediate**

- Azure AD vs on-premises Active Directory
- Users, Groups, and Service Principals
- Managed Identities — system-assigned vs user-assigned
- RBAC: Owner, Contributor, Reader, and custom roles
- Role assignment scope: subscription, resource group, resource
- Conditional Access overview

**Hands-On Lab 2: RBAC Setup (15 min)**
- Create a new Azure AD user
- Assign the Contributor role scoped to `training-rg`
- Create a User-Assigned Managed Identity
- Assign `Storage Blob Data Reader` role to the managed identity

---

### Section 1.3 — Azure Virtual Machines
**Time: 45 min | Difficulty: Beginner–Intermediate**

- VM series: B-series (burstable), D-series (general), E-series (memory), F-series (compute)
- Managed Disks: Standard HDD, Standard SSD, Premium SSD, Ultra Disk
- VM Scale Sets — equivalent to GCP Managed Instance Groups
- Availability Sets vs Availability Zones
- Spot VMs — cost optimization
- Custom Script Extension — bootstrapping VMs with startup scripts
- Azure Bastion — secure SSH without public IP

**Hands-On Lab 3: Azure VM Deployment (25 min)**
- Create a B1s Ubuntu VM in `training-rg`
- Enable Azure Bastion for secure access
- SSH into the VM via Bastion
- Install a web server using a Custom Script Extension
- Add an inbound NSG rule to allow HTTP on port 80

---

### Section 1.4 — Azure Networking
**Time: 30 min | Difficulty: Intermediate**

- Virtual Networks (VNet) and Subnets
- Network Security Groups (NSGs) — inbound and outbound rules
- Application Security Groups — tag-based NSG targeting
- Azure Load Balancer vs Application Gateway vs Azure Front Door
- VNet Peering — connecting VNets
- Azure Private Endpoints and Private Link
- Azure DNS and custom domain configuration

**Hands-On Lab 4: VNet and NSG (20 min)**
- Create a VNet with two subnets: `frontend-subnet` and `backend-subnet`
- Apply NSGs to each subnet with appropriate rules
- Deploy VMs in each subnet
- Verify that frontend can reach backend but external traffic is restricted

---

### Section 1.5 — Azure Storage
**Time: 30 min | Difficulty: Beginner**

- Storage account types: General-purpose v2, Blob Storage, Data Lake Gen2
- Blob Storage: Block Blobs, Page Blobs, Append Blobs
- Access tiers: Hot, Cool, Archive
- Azure Files — fully managed file shares (SMB and NFS)
- SAS tokens — secure delegated access
- Static website hosting on Blob Storage
- Azure CDN integration with Blob Storage
- `az storage` CLI commands

**Hands-On Lab 5: Azure Blob Storage (20 min)**
- Create a Storage Account with Hot tier
- Upload files via Portal and CLI
- Enable static website hosting
- Generate a SAS token with 1-hour expiry
- Set a lifecycle management rule to tier blobs to Cool after 30 days

---

## Part 2 — Azure Managed Services
**Time: 2.5 Hours**

---

### Section 2.1 — Azure SQL Database and Cosmos DB
**Time: 45 min | Difficulty: Intermediate**

- Azure SQL Database — fully managed SQL Server (compare to Cloud SQL)
- DTU vs vCore purchasing models
- Geo-replication and auto-failover groups
- Azure Database for MySQL and PostgreSQL
- Cosmos DB — globally distributed multi-model NoSQL (compare to Firestore/DynamoDB)
- Cosmos DB APIs: SQL (Core), MongoDB, Cassandra, Gremlin, Table
- Consistency models in Cosmos DB: Strong, Bounded Staleness, Session, Consistent Prefix, Eventual

**Hands-On Lab 6: Azure SQL Database (20 min)**
- Create an Azure SQL Database (Basic tier)
- Connect using Azure Data Studio or SSMS
- Create schema, insert and query data
- Enable geo-redundant backup and review retention policies

---

### Section 2.2 — Azure App Service
**Time: 45 min | Difficulty: Beginner–Intermediate**

- App Service Plan — pricing tiers (Free, Basic, Standard, Premium, Isolated)
- Deploying web apps: ZIP deploy, Git deploy, container deploy
- Deployment slots — staging and production swap
- Environment variables and Application Settings
- Custom domains and SSL certificates
- App Service auto-scale rules
- WebJobs and background tasks

**Hands-On Lab 7: App Service Deployment (30 min)**
- Create an App Service Plan (Free tier)
- Deploy a Spring Boot JAR or Node.js app via `az webapp deploy`
- Set database connection string as an App Setting
- Create a staging slot
- Deploy new version to staging, then swap to production
- Verify zero-downtime deployment

---

### Section 2.3 — Azure Container Apps and AKS
**Time: 45 min | Difficulty: Intermediate–Advanced**

- Azure Container Apps — serverless containers (compare to Cloud Run)
  - Environments, revisions, replicas
  - KEDA-based autoscaling (HTTP, queue, CPU/memory triggers)
  - Dapr integration for microservices
- AKS — Azure Kubernetes Service (compare to GKE)
  - System node pools and user node pools
  - AKS + Azure CNI networking
  - Azure Container Registry (ACR) integration
  - AKS add-ons: monitoring, policy, HTTP application routing
  - Workload Identity for AKS

**Hands-On Lab 8: Azure Container Apps (25 min)**
- Build and push Docker image to Azure Container Registry (ACR)
- Create a Container App Environment
- Deploy app to Container Apps, set min/max replicas
- Test HTTP endpoint
- Update image and deploy a new revision (traffic splitting: 80/20)

---

### Section 2.4 — Azure Service Bus and Event-Driven Architecture
**Time: 30 min | Difficulty: Intermediate**

- Azure Service Bus — enterprise messaging (compare to Pub/Sub / SQS)
  - Queues vs Topics and Subscriptions
  - Message sessions, dead-letter queues, retry policies
- Azure Event Hub — big data streaming (compare to Kafka)
- Azure Event Grid — reactive event routing
- Which to choose: Service Bus vs Event Hub vs Event Grid
- Use case: order notification system with Service Bus

**Hands-On Lab 9: Service Bus (15 min)**
- Create a Service Bus Namespace and Queue
- Send a message using the Azure CLI
- Receive and complete the message
- Observe the dead-letter queue behavior after multiple failed deliveries

---

## Part 3 — CI/CD and Monitoring on Azure
**Time: 2 Hours**

---

### Section 3.1 — Azure DevOps Pipelines
**Time: 45 min | Difficulty: Intermediate**

- Azure DevOps services overview: Repos, Pipelines, Boards, Test Plans, Artifacts
- YAML vs Classic pipelines — industry shift to YAML
- Pipeline structure: triggers, stages, jobs, steps
- Azure Pipelines agents: Microsoft-hosted vs self-hosted
- Build pipeline: test → build → push image to ACR
- Release pipeline: deploy to staging, approval gate, deploy to production
- Service connections — connecting to Azure resources securely
- Pipeline variables and variable groups (secrets management)

**Hands-On Lab 10: Azure DevOps Pipeline (30 min)**
- Create an Azure DevOps organization and project
- Push application code to Azure Repos
- Create a YAML pipeline with 3 stages: Build, Test, Deploy to App Service
- Add a manual approval gate before production deployment
- Trigger the pipeline with a push and trace each stage

---

### Section 3.2 — Azure Monitor and Application Insights
**Time: 45 min | Difficulty: Intermediate**

- Azure Monitor — centralized monitoring platform
- Metrics — CPU, memory, request rate, custom metrics
- Logs — Log Analytics Workspace, Kusto Query Language (KQL) basics
- Application Insights — APM for web applications
  - Request tracking, dependency tracking, exception logging
  - Live Metrics Stream
  - Smart Detection — automatic anomaly alerts
- Alert rules: metric alerts, log alerts, activity log alerts
- Action Groups — notification channels (email, SMS, webhook, Logic Apps)
- Azure Dashboards and Workbooks

**Hands-On Lab 11: Application Insights Setup (25 min)**
- Create an Application Insights resource
- Add the Application Insights SDK to the deployed app
- Generate traffic, view live request metrics
- Write a KQL query to find all requests with response time > 500ms
- Create an alert rule: notify when error rate > 1%
- Build a custom Azure Dashboard with key metrics

---

### Section 3.3 — Azure Cost Management and Governance
**Time: 30 min | Difficulty: All Levels**

- Azure Pricing Calculator walkthrough
- Cost Management + Billing — budget alerts and spending analysis
- Azure Policy — enforcing standards (e.g., require tags, restrict regions)
- Azure Blueprints — repeatable environment patterns
- Azure Advisor — cost, security, reliability, and performance recommendations
- GCP vs Azure cost comparison for equivalent workloads

---

### Day 4 Capstone Activity — Build and Deploy a Microservices App on Azure (45 min)
**Difficulty: Intermediate**

Teams deploy a 2-service microservices application:
- Service A: REST API deployed on Azure Container Apps
- Service B: Worker that reads from Service Bus and processes messages
- Shared: Azure SQL Database, Azure Container Registry
- CI/CD: Azure DevOps Pipeline for both services
- Monitoring: Application Insights for both services on a shared dashboard

Teams demonstrate service-to-service communication and the CI/CD pipeline in action.

---

## Common Gotchas — Day 4
- Resource Groups cannot span multiple subscriptions — plan your subscription strategy
- App Service Free tier does not support custom SSL — upgrade to Basic or above
- AKS node pools and cluster upgrades must be done carefully to avoid downtime
- Azure AD tokens expire — always use Managed Identity instead of hardcoded credentials

---
---

# DAY 5 — AI Tools for Developers
## Coding Assistants, Business Communication, and Productivity
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 5, participants will be able to:
- Use AI coding assistants to write, debug, refactor, and document code faster
- Write effective prompts that produce high-quality, reliable outputs
- Use AI tools for business communication: emails, reports, Slack messages
- Integrate AI APIs (OpenAI/Claude) into their own applications
- Understand the limitations, risks, and responsible use of AI tools
- Build a practical AI-powered workflow for daily developer tasks

---

## Part 1 — Understanding AI Tools Landscape
**Time: 1.5 Hours**

---

### Section 1.1 — The AI Tools Ecosystem for Developers
**Time: 30 min | Difficulty: Beginner**

- Generative AI vs traditional software — what changed
- Categories of AI tools:
  - Coding assistants (GitHub Copilot, Cursor, Tabnine, Amazon Q)
  - Chat-based AI assistants (ChatGPT, Claude, Gemini)
  - Business communication AI (Notion AI, Grammarly, Microsoft Copilot)
  - Image and media generation (Midjourney, DALL-E)
  - Specialized dev tools (Devin, v0.dev, Replit AI)
- The developer productivity stack in 2025
- Which tools do top tech companies use?

**Discussion: "Which AI tools do you currently use? What's your biggest AI frustration?" (10 min)**

---

### Section 1.2 — How LLMs Work (Conceptual Understanding for Developers)
**Time: 30 min | Difficulty: Beginner–Intermediate**

- What is a Large Language Model
- Tokens, context windows, and why they matter for developers
- Temperature and top-p — randomness vs determinism
- Training data cutoff — why AI "doesn't know" recent events
- Hallucination — why AI makes things up and how to detect it
- Retrieval Augmented Generation (RAG) — connecting AI to your own data
- AI models overview: GPT-4o, Claude 3.5 Sonnet, Gemini 1.5 Pro — comparison for dev tasks

**Activity: Spot the Hallucination (15 min)**
- AI-generated answers about technical topics, some with subtle errors
- Teams identify which statements are incorrect
- Debrief: how to verify AI output in a development context

---

### Section 1.3 — The Art of Prompting
**Time: 30 min | Difficulty: Beginner**

- Why the same AI, different prompts → vastly different outputs
- Prompt structure: Role + Context + Task + Format + Constraints
- Zero-shot vs few-shot prompting
- Chain-of-thought prompting for complex reasoning
- Iterative prompting — building on previous answers
- Negative prompting — telling the AI what NOT to do
- System prompts vs user prompts (API usage)

**Hands-On Lab 1: Prompt Engineering (20 min)**
- Baseline prompt: "Write a login function"
- Improved prompt: "Act as a senior Java developer. Write a login function using Spring Security that accepts username and password, validates against a MySQL database using BCrypt, returns a JWT token, and handles invalid credentials with a 401 response. Include JavaDoc."
- Compare the outputs side by side
- Iterate: add "write unit tests" and "add input validation" to the same session
- Share best prompts in the group

---

## Part 2 — AI Coding Assistants in Practice
**Time: 3 Hours**

---

### Section 2.1 — GitHub Copilot Deep Dive
**Time: 45 min | Difficulty: Beginner–Intermediate**

- Setting up GitHub Copilot in VS Code and IntelliJ
- Inline suggestions — how to accept, reject, and cycle through options
- Copilot Chat — asking questions in natural language inside your IDE
- Ghost text vs explicit prompts
- Copilot for writing boilerplate: models, DTOs, controllers, repository interfaces
- Copilot for tests: generating JUnit / Mocha test cases from existing code
- Copilot for documentation: generating Javadoc, README, API docs
- What Copilot is bad at — outdated patterns, hallucinating library APIs

**Hands-On Lab 2: Copilot-Assisted Feature Development (30 min)**

Build a simple REST API endpoint with Copilot:
- Use inline suggestions to scaffold a Spring Boot controller
- Ask Copilot Chat to generate the service layer
- Let Copilot generate JUnit test cases
- Ask Copilot to add input validation and error handling
- Generate Javadoc for all methods using Copilot

Measure: Time taken with Copilot vs estimated time without.

---

### Section 2.2 — Cursor IDE — AI-Native Development
**Time: 30 min | Difficulty: Intermediate**

- What makes Cursor different from Copilot
- Codebase-aware AI — the AI sees your whole project
- Cursor Composer — multi-file edits from a single instruction
- `@codebase`, `@file`, `@docs` references in prompts
- Cursor Agent mode — autonomous multi-step code generation
- When to use Cursor vs Copilot

**Demo + Activity: Cursor Composer (20 min)**
- Use Cursor Composer to add a new feature (e.g., "add pagination to the GET /orders endpoint")
- Observe multi-file edits: controller, service, DTO, and tests updated together
- Review the diff before accepting

---

### Section 2.3 — AI for Code Review and Refactoring
**Time: 30 min | Difficulty: Intermediate**

- Using ChatGPT / Claude to review code for bugs, security issues, and style
- AI-assisted refactoring: rename, extract method, eliminate duplication
- Converting legacy code: Java 8 → Java 17 patterns, callbacks → async/await
- Performance review: asking AI to find N+1 queries, inefficient loops
- AI as a rubber duck — explaining code to AI to understand it yourself

**Hands-On Lab 3: AI Code Review (20 min)**
- Paste a deliberately flawed code snippet into ChatGPT and Claude
- Ask: "Review this code for security vulnerabilities, performance issues, and best practice violations"
- Compare the reviews from both AI tools
- Ask AI to refactor the code and explain each change
- Ask AI to convert the same logic to a different language

---

### Section 2.4 — AI for Debugging and Problem Solving
**Time: 30 min | Difficulty: Intermediate**

- Pasting stack traces into AI — getting actionable debugging help
- Explaining error messages in plain language
- AI for "rubber duck debugging" — describe your problem, AI helps you find it
- Using AI to search and summarize documentation
- AI for Regex generation — describing patterns in natural language
- AI for SQL query generation and optimization
- Limitations: AI may confidently give wrong fixes — always verify

**Hands-On Lab 4: AI-Assisted Debugging (20 min)**
- Given 3 broken code snippets (Java NullPointerException, SQL syntax error, Docker build failure)
- Paste each into AI with the error message
- Get the fix, understand the root cause explanation
- Apply the fix, verify it works

---

### Section 2.5 — AI for Testing and Documentation
**Time: 30 min | Difficulty: Intermediate**

- Generating unit tests: JUnit 5, Mockito setup from method signature
- Generating integration test outlines
- Test data generation: realistic dummy data with constraints
- Generating API documentation from code (OpenAPI/Swagger spec)
- Generating README files — project overview, setup, usage
- Generating architecture decision records (ADRs)
- Generating inline comments and Javadoc at scale

**Hands-On Lab 5: Documentation Sprint (20 min)**
- Take an undocumented class from the earlier labs
- Ask AI to generate: Javadoc, README section, and an OpenAPI spec for the REST endpoint
- Compare AI output to what you would have written manually
- Edit and improve the AI-generated documentation

---

## Part 3 — AI for Business Communication
**Time: 2 Hours**

---

### Section 3.1 — AI for Professional Email Writing
**Time: 30 min | Difficulty: Beginner**

- When to use AI for emails vs write manually
- Email tone calibration: formal, friendly, assertive, apologetic
- Common developer email scenarios:
  - Escalating a production incident
  - Communicating a project delay
  - Requesting a code review
  - Responding to client feedback
  - Writing a status update to leadership
- Prompt patterns for email: role + recipient + tone + context + action required
- Cleaning up AI-generated emails — what to always review before sending

**Hands-On Lab 6: Email Writing Workshop (20 min)**

Each participant picks one scenario:
1. Your deployment caused a 2-hour outage. Email to the client.
2. The feature will be delayed by 1 week. Email to the project manager.
3. Request a senior developer for urgent code review on a security fix.
4. Status update email to CTO on the GCP migration progress.

Steps:
- Write first draft without AI (5 min)
- Improve using AI with a detailed prompt (5 min)
- Compare: which is better, faster, and what needed editing?

---

### Section 3.2 — AI for Slack, Meeting Notes, and Internal Communication
**Time: 30 min | Difficulty: Beginner**

- Summarizing long Slack threads using AI
- Writing clear, concise Slack messages for technical updates
- Converting meeting recordings/transcripts to action items
- Writing sprint updates and standups with AI
- Creating JIRA ticket descriptions and acceptance criteria with AI
- AI for creating team announcements and retrospective summaries

**Activity: Standup and JIRA Ticket Generator (20 min)**
- Given a bullet-point list of yesterday's work items
- Use AI to generate: standup update, JIRA ticket description with acceptance criteria, and a Slack channel announcement
- Review and edit as a group — what did AI get wrong?

---

### Section 3.3 — AI for Technical Writing and Reports
**Time: 30 min | Difficulty: Intermediate**

- AI for writing technical proposals and solution documents
- Architecture Decision Records (ADRs) — structure and AI assistance
- Post-incident reports — timeline, root cause, action items
- Writing API documentation for internal teams
- AI for executive summaries — translating technical work to business language
- AI for generating training content outlines (meta!)

**Hands-On Lab 7: Post-Incident Report (20 min)**
- Given a raw incident timeline: "11:42 alert fired, 11:50 rollback initiated, 12:15 service restored, root cause: missing index on orders table"
- Use AI to generate a complete post-incident report:
  - Executive summary
  - Timeline
  - Root cause analysis
  - Impact assessment
  - Corrective actions

---

### Section 3.4 — Integrating AI APIs into Applications
**Time: 30 min | Difficulty: Intermediate–Advanced**

- OpenAI API and Anthropic Claude API — authentication, endpoints, rate limits
- Making API calls: chat completions, streaming responses
- Building a simple AI-powered feature: "smart commit message generator" or "code comment explainer"
- Prompt injection risks and input sanitization
- Cost management: token counting, caching, prompt compression
- LangChain overview — chaining AI calls with tools and memory

**Hands-On Lab 8: Build an AI Feature (25 min)**
- Receive API key for OpenAI or Claude
- Build a small Node.js or Python script that:
  - Accepts a git diff as input
  - Sends it to the AI API
  - Returns a formatted conventional commit message
- Test with real diffs from the Day 1 Git exercises
- Discuss: how would you integrate this into your CI/CD pipeline?

---

## Part 4 — Responsible AI Use and Future Readiness
**Time: 1 Hour**

---

### Section 4.1 — AI Limitations and Risks
**Time: 20 min | Difficulty: All Levels**

- Hallucination in production — real-world consequences
- Data privacy: what NOT to paste into public AI tools (API keys, customer data, credentials)
- Intellectual property: who owns AI-generated code?
- Bias in AI-generated code and documentation
- AI security risks: prompt injection attacks, model poisoning
- Company AI policies — what most enterprises allow and forbid

**Discussion: "What data from your current project should never go into ChatGPT?" (10 min)**

---

### Section 4.2 — The Future of AI in Development
**Time: 20 min | Difficulty: All Levels**

- Agentic AI — AI that plans and executes multi-step tasks autonomously
- AI pair programming vs AI replacing developers — the realistic picture
- Skills that remain irreversibly human: architecture decisions, stakeholder communication, debugging reasoning
- Skills AI is replacing: boilerplate, repetitive testing, documentation
- How to stay relevant: becoming an "AI-amplified developer"
- Resources for staying current: AI newsletters, communities, tools to watch

---

### Section 4.3 — Building Your Personal AI Toolkit
**Time: 20 min | Difficulty: All Levels**

- Recommended tools by use case:
  - Daily coding: GitHub Copilot or Cursor
  - Deep code reasoning: Claude or ChatGPT
  - Email and docs: Microsoft Copilot or Notion AI
  - Architecture diagrams: Eraser.io, Mermaid + AI
  - API testing: Bruno with AI assist
- Creating a personal prompt library — storing your best prompts
- AI workflow automation: Zapier, Make.com, custom scripts

---

### Day 5 Capstone — AI Developer Productivity Showcase (45 min)
**Difficulty: All Levels**

Each participant (or pair) chooses one challenge and has 30 minutes to complete it using any AI tool:

**Option A:** Take an undocumented microservice from Day 3 or 4. Generate: README, API docs, architecture diagram, and 10 unit tests. Demo the result.

**Option B:** Build a mini AI-powered Slack bot that answers questions about your codebase (use OpenAI API + simple Node.js webhook).

**Option C:** Take a real email thread (anonymized) and use AI to: summarize the thread, draft a reply, and write a follow-up plan.

**Option D:** Take a complex SQL query from Day 2. Use AI to: explain it in plain English, optimize it, convert it to MongoDB aggregation, and generate test data that exercises edge cases.

Final 15 min: Each team shares their result and best AI prompt of the day.

---

## Day 5 Summary
- AI coding assistants: Copilot, Cursor, debugging, refactoring, test generation
- Effective prompting: structure, iteration, chain-of-thought
- Business communication: emails, Slack, reports, documentation
- AI API integration: building AI-powered developer tools
- Responsible AI use: privacy, hallucination, IP, and security

## Common Gotchas — Day 5
- AI-generated code often compiles but has subtle logic errors — always test thoroughly
- Never paste API keys, passwords, or customer PII into public AI chat tools
- AI confidently generates deprecated library APIs — always verify against official docs
- Accepting AI suggestions without reading them builds technical debt faster than coding manually

---
---

# Program Summary

## Total Hands-On Labs and Activities

| Day | Topic | Labs | Activities | Capstone |
|-----|-------|------|------------|----------|
| Day 1 | SDLC and Git | 7 labs | 4 activities | Team Git Simulation |
| Day 2 | MySQL and MongoDB | 12 labs | 2 activities | SQL vs NoSQL Workshop |
| Day 3 | GCP | 11 labs | 1 discussion | 3-Tier App Deployment |
| Day 4 | Azure | 11 labs | 1 discussion | Microservices on Azure |
| Day 5 | AI Tools | 8 labs | 4 activities | AI Productivity Showcase |
| **Total** | | **49 labs** | **12 activities** | **5 capstones** |

---

## Prerequisites for Participants
- Basic programming knowledge (any language)
- Laptop with admin access for installations
- GitHub account (free)
- GCP free account (Day 3)
- Azure free account (Day 4)
- Optional: OpenAI or Anthropic account for Day 5

## Tools to Install Before Day 1
- Git
- VS Code with GitHub Copilot extension
- MySQL Community Server + MySQL Workbench
- MongoDB Community Edition + MongoDB Compass
- Docker Desktop
- Node.js LTS
- Java 17 + Maven
- `gcloud` CLI
- Azure CLI
- Postman or Bruno

---

*End of Table of Contents*