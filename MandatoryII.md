# Mandatory II – Learning Goals (Tech 1)

## 1) Terminal & Git (Jan. 27th)

- Can navigate the terminal: `ls`, `cd`, `whoami`, `pwd`.
  **I can do it!**

- Can create, delete files / folders: `mkdir`, `rm`, `cp`, `mv`, `touch`, `nano`.
  **I can do it!**

- Can use the following basic terminal commands: `cat`, `wc`, `uniq`, `sort`.
  **I can do it!**

- Can create a new repository in your prefered Git provider.
  **I can do it!**

- Can perform basic Git operations: `clone`, `add`, `commit`, `push`, `pull`.
  **I can do it!**

---

## 2) Hardware, software, number representations, encoding (Feb. 3rd)

- Can list the main hardware components of a computer, their functions and the Von Neumann architecture.
  **I can do it!**

- Can explain how computers work, starting from hardware all the way to software.
  **I can do it!**

- Can talk about processes in operating systems.
  **I can do it!**

- Can talk about different number representations such as:
  - Binary
  - Hexadecimal
  - Decimal
  **I can do it!**

- Can bring up real-world use cases for different number representations.
  **I can do it!**

- Can explain different charsets like ASCII and Unicode and how they differ.
  **I can do it!**

---

## 3) Databases – Introduction to SQL (Feb. 10th)

- Knows about different types of databases and their use cases.
  **Notes (For explenation):**
  - **Relational DB** (fx MySQL/Postgres): tabels, relations, joins, constraints, transactions.
  - **Document DB** (fx MongoDB): flexible (JSON-like), easy with varied schema.
  - **Key-value store** (fx Redis): quick lookup, caching, sessions.
  - **Graph DB** (fx Neo4j): node/edges, good for complex relationships (fx social networks).

- Can setup a new MySQL database and connect to it.
  **I can do it!**

- Can create DDL statements to create tables.
  **I can do it!**

- Can create DML (`SELECT`, `INSERT`) statements.
  **I can do it!**

- Can use `WHERE` clause to filter results.
  **I can do it!**

---

## 5) Databases – SQL II + PRs and Forks (Feb. 24th)

- Can define Primary Keys.
  **I can do it!**

- Understands how Foreign Keys work.
  **Notes (for explenation):**
  - A **foreign key** referes to a **primary key** in another tabel.
  - assures **referentiel integrity**: but can't refer to data that doesn't exist.
  - Rules for changing or deleting can be  **RESTRICT** or **CASCADE**.

- In `SELECT` statements, can use (with moderate help):
  - `LIMIT`, `ORDER BY`, `GROUP BY`
  - aggregate functions like `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`
  - pattern matching with `LIKE` and wildcards
  - `JOIN` to combine data from multiple tables
  **I can do it!**

- Can create inner, left and right joins after looking up the syntax.
  **I can do it!**

- Can create DDL statements to create tables with constraints: `PRIMARY KEY`, `AUTO_INCREMENT`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`.
  **I can do it!**

- Can create DML (`UPDATE`, `DELETE`) statements.
  **I can do it!**

- Can create a pull request.
  **I can do it!**

---

## 6) GitHub Actions I + Operating Systems (March 3rd)

- Understands different Git workflows such as GitHub Flow.
  **Notes (for explenation):**
  - `main` is always in a “deployable”/stabel condition.
  - Work happens in branches → PR → review → CI.
  - Merge to `main` when quality/CI is approved.

- Can solve a merge conflict.
  **I can do it!**

- Can write YAML.
  **I can do it!**

- Understands what GitHub Actions are and can breakdown workflows into runners, jobs, and steps.
  **Noter (for explenation):**
  - **Workflow**: YAML-fil i `.github/workflows/`.
  - **Runner**: enviroment running the jobs (fx `ubuntu-latest`).
  - **Job**: a collection of steps (can run parralel or sequential).
  - **Step**: a command (`run`) or an action (`uses`).

- Can give use cases for GitHub Actions.
  **I can do it!**

---

## 7) Azure Web App Deployment (March 10th)

- Understands different cloud service models: IaaS, PaaS, SaaS.
  **Noter (for explenation):**
  - **IaaS**: you contral a VM/OS (high control, high responsibility).
  - **PaaS**: platform controls runtime/hosting (fx Azure App Service).
  - **SaaS**: finished software produkt.

- Can deploy a web application to Azure App Service.
  **I can do it!**

- Understands the flow from pushing, GitHub Actions running, building the project and deployment to Azure.
  **Noter (for explenation):**
  - Push to GitHub trigger workflow.
  - Runner build (and evt. tester) projects.
  - Deploy-step publicises to Azure App Service.
  - App Service runs on the newest version, logs used for error handling.

---

## 8) Database Deployment (March 17th)

- Adding a database to a Spring Project.
  **Notes (for explenation):**
  - add dependencies (JDBC/Spring Data JPA).
  - setup datasource (URL/user/password) in `application.properties` or `application.yml`.

- Setting up a database in Azure.
  **Notes (for explenation):**
  - setup database (fx Azure Database for MySQL).
  - setup network/firewall and credentials.

- Can set up a database in Azure and connect it to an Azure App Service project with a guide.
  **I can do it!**

---

## 9) Database Transactions + Concurrency (March 24th)

- Is able to go through scenarios that can cause concurrency problems in databases.
  **Notes (for explenation):**
  - **Lost update**: two transaktioner overwriters eachothers changes.
  - **Dirty read**: reads data that isn't commited.
  - **Non-repeatable read**: same query gives a different result in the same transaction.
  - **Phantom read**: new row “appears” with repeated queries.

- Can explain what ACID is and why it solves concurrency problems for databases.
  **I can do it!**

- Is aware of the possibility to define transactions in SQL and JDBC.
  **Noter (til forklaring):**
  - SQL: `START TRANSACTION` / `COMMIT` / `ROLLBACK`.
  - JDBC/Spring: controls commit/rollback by programming it or using `@Transactional`.

- and atomic structures.
  **Noter (til forklaring):**
  - **Atomic** means non-dividable: either the whole operation happens or it doesn't.
  - In databases atomic is strongly related to Transactions.
---