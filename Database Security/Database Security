# Chapter 3 — Database Security Principles and Concepts

## 1. Introduction

Database security is the process of protecting data against unauthorized access, modification, disclosure, or misuse.

In Oracle databases, security relies on several complementary mechanisms:

- **Data Dictionary:** Provides metadata about database objects and security configurations.
- **Authentication:** Verifies the identity of users.
- **Authorization:** Determines what authenticated users are allowed to do.
- **Privileges and Roles:** Define and organize access permissions.
- **Profiles:** Apply password policies and resource limits.
- **Network Security:** Protects database communications and limits network access.
- **Auditing:** Helps track database activities.

The main objective is to ensure that only authorized users can access the appropriate resources and perform permitted operations.

---

# 2. Oracle Data Dictionary

## 2.1 What Is the Data Dictionary?

The **Data Dictionary** is a collection of metadata maintained by Oracle.

Metadata means information that describes the database itself rather than the actual business data stored inside it.

It contains information about:

| Category | Examples |
|---|---|
| Accounts and security | Users, roles, privileges, profiles, quotas |
| Database objects | Tables, views, indexes, sequences, procedures |
| Structure | Columns, data types, constraints |
| Storage | Tablespaces, data files, segments |

Oracle automatically maintains the Data Dictionary, particularly when DDL operations are performed.

**Example:**

When an administrator creates a table, Oracle updates the relevant metadata describing that table.

```sql
CREATE TABLE employees (
    id NUMBER PRIMARY KEY,
    name VARCHAR2(100)
);
```

Oracle records information about the new table in its metadata structures.

## 2.2 Data Dictionary Views

Oracle provides different groups of views to access metadata.

| View Prefix | Scope | Example |
|---|---|---|
| `USER_` | Objects owned by the current user | `USER_TABLES` |
| `ALL_` | Objects accessible to the current user | `ALL_TABLES` |
| `DBA_` | Objects and information across the database | `DBA_USERS`, `DBA_DATA_FILES` |

### Understanding the Difference

Imagine three employees:

- Employee A can see the objects they own.
- Employee B can see the objects they own and other objects they have permission to access.
- The database administrator can inspect database-wide information, provided they have the required privileges.

This represents the general difference between `USER_`, `ALL_`, and `DBA_`.

**Important:** DBA views are not accessible to every database account. Appropriate privileges are required.

## 2.3 SYS Account vs SYSDBA Privilege

These two concepts are different.

- **SYS:** An Oracle administrative account and owner of the `SYS` schema, which contains important internal database objects.
- **SYSDBA:** A highly privileged administrative privilege used to connect and perform privileged database administration.

Example:

```sql
CONNECT SYS AS SYSDBA;
```

Remember:

- SYS is an account.
- SYSDBA is an administrative privilege.

## 2.4 Dynamic Performance Views

Oracle provides dynamic performance views, commonly identified by the `V$` prefix.

They provide information about the current activity and state of the database.

| View | Purpose |
|---|---|
| `V$SESSION` | Information about database sessions |
| `V$SGA` | Information about the System Global Area (SGA) |
| `GV$` views | Global information across relevant instances in Oracle RAC |

In Oracle RAC environments, `GV$` views generally include an `INST_ID` column identifying the instance.

**Important distinction:**

- `DBA_USERS` and `USER_TABLES` describe database metadata.
- `V$SESSION` and `V$SGA` provide dynamic information about database activity and state.

Access to these views depends on the privileges granted to the account.

## 2.5 Internal Dictionary Tables

`OBJ$` is an internal table belonging to the `SYS` schema. It contains internal metadata about Oracle objects.

Administrators should generally use documented views instead of querying internal dictionary tables directly.

For example:

```sql
SELECT * FROM USER_OBJECTS;
```

Or, with the necessary privileges:

```sql
SELECT * FROM DBA_OBJECTS;
```

---

# 3. Important Oracle Security Views

Oracle provides several views to inspect users, privileges, roles, profiles, quotas, and auditing information.

| View | Main Purpose |
|---|---|
| `DBA_USERS` | Database accounts and associated information, such as status and profile |
| `DBA_ROLES` | Roles defined in the database |
| `DBA_SYS_PRIVS` | System privileges granted to users or roles |
| `DBA_TAB_PRIVS` | Privileges granted on database objects |
| `DBA_ROLE_PRIVS` | Roles granted to users or other roles |
| `DBA_PROFILES` | Profile parameters, including password and resource settings |
| `DBA_TS_QUOTAS` | Storage quotas assigned to users per tablespace |
| `SESSION_PRIVS` | System privileges active in the current session |
| `SESSION_ROLES` | Roles active in the current session |
| `UNIFIED_AUDIT_TRAIL` | Unified audit records accessible to the current user |

### Example: Inspecting Database Users

```sql
SELECT username, account_status, profile
FROM DBA_USERS;
```

### Example: Inspecting System Privileges

```sql
SELECT grantee, privilege
FROM DBA_SYS_PRIVS;
```

### Example: Inspecting Object Privileges

```sql
SELECT grantee, owner, table_name, privilege
FROM DBA_TAB_PRIVS;
```

### Example: Inspecting Granted Roles

```sql
SELECT grantee, granted_role
FROM DBA_ROLE_PRIVS;
```

### Example: Inspecting Profiles

```sql
SELECT profile, resource_name, limit
FROM DBA_PROFILES;
```

### Important Auditing Note

The existence of `UNIFIED_AUDIT_TRAIL` does not mean that every database activity is automatically recorded.

Audit policies must be configured according to the organization's security requirements and Oracle version.

---

# 4. IAM Security Chain in Oracle

IAM stands for **Identity and Access Management**.

It describes how access to database resources is controlled.

The security chain is:

**Identity → Authentication → Authorization → Resource → Traceability**

## 4.1 Identity

Identifies the user or account requesting access.

Example: An employee has an Oracle account named `AHMED`.

## 4.2 Authentication

Verifies that the user is who they claim to be.

Example: Oracle verifies the employee's credentials.

## 4.3 Authorization

Determines what the authenticated user is allowed to do.

Example: The employee can read a table but cannot delete records.

## 4.4 Resource

The database object or resource the user wants to access.

Examples:

- Tables
- Views
- Procedures
- Other database objects

## 4.5 Traceability

Records and tracks user activities through auditing mechanisms, provided the appropriate audit policies are configured.

### Real-World Example

An employee connects to an HR database:

1. **Identity:** The employee has an Oracle account.
2. **Authentication:** Oracle verifies the credentials.
3. **Authorization:** Oracle checks the user's privileges and roles.
4. **Resource:** The employee requests access to `HR.EMPLOYEES`.
5. **Traceability:** Configured audit policies can record relevant activity.

**Key distinction:**

- Authentication answers: Who are you?
- Authorization answers: What are you allowed to do?

---

# 5. Oracle Authentication Methods

Authentication is the process of verifying a user's identity before establishing a database session.

Oracle supports several authentication methods.

## 5.1 Database Authentication

Oracle verifies the password associated with a local database account.

Example:

```sql
CREATE USER ahmed
IDENTIFIED BY StrongPassword;
```

This is a common authentication method.

A strong password policy should be applied.

## 5.2 External Authentication

An external system or service authenticates the user. Oracle then associates the external identity with a database account.

Example:

```sql
CREATE USER ahmed
IDENTIFIED EXTERNALLY;
```

Depending on the configuration, authentication may rely on the operating system or another external service.

`OS_AUTHENT_PREFIX` is relevant to certain operating-system authentication configurations.

## 5.3 Global Authentication

The user's identity is authenticated and authorized through an enterprise directory service.

Example:

```sql
CREATE USER ahmed
IDENTIFIED GLOBALLY AS 'external_identity';
```

The actual configuration depends on the directory service and Oracle environment.

## 5.4 Proxy Authentication

Proxy authentication allows an intermediate account to establish a session on behalf of another authorized user.

Example:

```sql
ALTER USER ahmed
GRANT CONNECT THROUGH application_proxy;
```

This is useful in multi-tier architectures, especially when an application connects to the database on behalf of different end users.

It can help preserve the identity of the final user for auditing.

**Important:** The administrator must explicitly authorize the proxy account.

## 5.5 Administrative Authentication: SYSDBA and SYSOPER

`SYSDBA` and `SYSOPER` are privileged administrative modes.

They are not ordinary authentication methods for regular database users.

Their assignment and use must be strictly controlled.

### Security Best Practices

- Replace initial passwords.
- Lock or remove unnecessary demonstration accounts.
- Apply password policies using profiles and appropriate verification functions.
- Give each person an individual account.
- Avoid shared accounts to preserve traceability.
- Avoid storing database credentials directly in application source code.
- Authorize proxy authentication only for necessary intermediate accounts.
- Restrict the assignment and use of `SYSDBA` and `SYSOPER`.

---

# 6. Authorization: Privileges, Roles, and Profiles

Authentication verifies identity.

Authorization controls the actions that an authenticated user can perform.

Oracle uses privileges and roles to control authorization.

Profiles apply account settings, password rules, and resource limits.

These three concepts must not be confused.

| Mechanism | Main Question | Purpose |
|---|---|---|
| Privilege | What action is allowed? | Grants a specific permission |
| Role | Which group of permissions should be assigned? | Groups multiple privileges |
| Profile | Which account rules and limits apply? | Controls password rules and resource limits |

---

# 7. Oracle Privileges

A privilege is a permission that authorizes a specific action.

Oracle privileges are divided into two main categories.

## 7.1 System Privileges

A system privilege authorizes an operation at the database level or on a category of objects.

Examples:

| System Privilege | Purpose |
|---|---|
| `CREATE SESSION` | Allows a user to connect to the database |
| `CREATE TABLE` | Allows a user to create tables within the applicable schema and quota rules |
| `CREATE USER` | Allows a user to create database users |
| `ALTER SYSTEM` | Allows certain administrative changes at the instance or database level |
| `SELECT ANY TABLE` | Allows querying tables across schemas, subject to Oracle rules |

Example:

```sql
GRANT CREATE SESSION TO ahmed;
```

This grants Ahmed permission to create a database session.

## 7.2 Object Privileges

An object privilege authorizes an action on a specific database object.

Examples:

| Object Privilege | Purpose |
|---|---|
| `SELECT` | Read data |
| `INSERT` | Insert records |
| `UPDATE` | Modify records |
| `DELETE` | Delete records |
| `EXECUTE` | Execute a procedure or function |

Example:

```sql
GRANT SELECT ON HR.EMPLOYEES TO ahmed;
```

Ahmed can now query the specified table, subject to the granted permission.

## 7.3 System Privileges vs Object Privileges

| Comparison | System Privilege | Object Privilege |
|---|---|---|
| Scope | Database-level action or category of objects | Specific database object |
| Example | `CREATE SESSION` | `SELECT ON HR.EMPLOYEES` |
| Grant option | `WITH ADMIN OPTION` | `WITH GRANT OPTION` |
| Main view | `DBA_SYS_PRIVS` | `DBA_TAB_PRIVS` |
| User-level view | `USER_SYS_PRIVS` | `USER_TAB_PRIVS` |

### Understanding ADMIN OPTION and GRANT OPTION

These options allow a beneficiary to pass certain privileges to other users.

**WITH ADMIN OPTION**

Used when granting system privileges.

```sql
GRANT CREATE SESSION
TO ahmed
WITH ADMIN OPTION;
```

Ahmed can grant this system privilege to other users.

**WITH GRANT OPTION**

Used when granting object privileges to a user.

```sql
GRANT SELECT ON HR.EMPLOYEES
TO ahmed
WITH GRANT OPTION;
```

Ahmed can grant this object privilege to other users.

The `WITH GRANT OPTION` mechanism is for user beneficiaries, not roles.

### Important Revocation Difference

Revoking a system privilege does not automatically revoke the same privilege from other users to whom it was retransmitted.

However, revoking an object privilege can have cascading effects when the beneficiary previously granted that privilege to other users.

**Remember:**

- `ADMIN OPTION` → System privileges.
- `GRANT OPTION` → Object privileges.

---

# 8. Oracle Roles

A role is a named collection of privileges.

Instead of granting multiple privileges individually to every user, an administrator can group them into a role and grant that role.

## Why Are Roles Important?

Roles simplify privilege management.

Example:

An organization has several employees who need to read HR information.

Instead of granting `SELECT` individually to every employee, the administrator can create a role.

```sql
CREATE ROLE hr_reader;

GRANT SELECT ON HR.EMPLOYEES TO hr_reader;

GRANT hr_reader TO ahmed;
```

Now Ahmed receives the privileges contained in `HR_READER`.

### Important Characteristics

- A role groups multiple privileges.
- A role can be granted to a user.
- A role can also be granted to another role.
- Roles can be enabled or disabled during a session, depending on their configuration and Oracle rules.

### GRANT and REVOKE

| Command | Purpose |
|---|---|
| `GRANT` | Assigns a privilege or role |
| `REVOKE` | Removes a privilege or role |

Example:

```sql
GRANT CREATE SESSION TO ahmed;

REVOKE CREATE SESSION FROM ahmed;
```

---

# 9. Oracle Profiles

A profile is a named collection of parameters assigned to a database user.

It can define:

1. Password policies.
2. Resource limits.

Every Oracle user is associated with a profile.

If no profile is specified, Oracle assigns the `DEFAULT` profile.

## 9.1 Resource Limits

Resource limits control how database resources can be used.

Examples:

| Parameter | Purpose |
|---|---|
| `SESSIONS_PER_USER` | Limits concurrent sessions per user |
| `CPU_PER_SESSION` | Limits CPU usage per session |
| `CPU_PER_CALL` | Limits CPU usage per call |
| `CONNECT_TIME` | Limits session connection time |
| `IDLE_TIME` | Limits inactive session time |
| `LOGICAL_READS_PER_SESSION` | Limits logical reads per session |
| `PRIVATE_SGA` | Limits private SGA memory usage |

These resource limits are applied only when:

```sql
RESOURCE_LIMIT = TRUE
```

This setting enables resource limit enforcement. Its default value depends on the Oracle version and configuration.

## 9.2 Password Policies

Profiles can also define password-related rules.

| Parameter | Purpose |
|---|---|
| `FAILED_LOGIN_ATTEMPTS` | Maximum permitted failed login attempts |
| `PASSWORD_LIFE_TIME` | Password lifetime |
| `PASSWORD_REUSE_TIME` | Time before a password can be reused |
| `PASSWORD_REUSE_MAX` | Number of password changes required before reuse |
| `PASSWORD_LOCK_TIME` | Duration of account locking after failed attempts |
| `PASSWORD_GRACE_TIME` | Grace period after password expiration |
| `PASSWORD_VERIFY_FUNCTION` | Function used to verify password complexity or policy requirements |

### Resource Limits vs Password Rules

This distinction is important:

- Resource limits require `RESOURCE_LIMIT = TRUE` to be enforced.
- Password rules are managed by the profile and are independent of `RESOURCE_LIMIT`.

## 9.3 Example: Creating a Profile

```sql
CREATE PROFILE secure_profile LIMIT
    SESSIONS_PER_USER 2
    FAILED_LOGIN_ATTEMPTS 3
    PASSWORD_LIFE_TIME 90
    PASSWORD_LOCK_TIME 1;
```

Assign the profile to a user:

```sql
ALTER USER ahmed
PROFILE secure_profile;
```

Inspect profile parameters:

```sql
SELECT profile, resource_name, limit
FROM DBA_PROFILES;
```

**Important:** A profile does not grant privileges on tables or other objects. It controls account rules and limits.

---

# 10. Database Network Security

Protecting a database is not limited to users and permissions.

The network architecture must also prevent unauthorized connections and protect communications.

## 10.1 Network Segmentation

Network segmentation separates systems into different network zones.

A database server should normally be placed in an internal network, separated from:

- User workstations.
- Internet-facing servers.
- Other systems that do not require direct database access.

This reduces the attack surface and limits unnecessary communication.

## 10.2 Multi-Tier Architecture

A multi-tier architecture separates application components.

Typical communication flow:

```text
Users / Clients
       |
       v
Application Server
       |
       v
Database Server
```

Users access the application server, and the application server communicates with the database.

Whenever the architecture allows it, direct database connections from ordinary client machines should be avoided.

## 10.3 Firewall Rules

A firewall controls which network connections are permitted.

Best practices:

- Allow only required network traffic.
- Restrict connections to approved source addresses.
- Allow traffic only to the configured Oracle Listener port.
- Avoid exposing the database directly to unnecessary networks.

Oracle commonly uses TCP port `1521`, but the actual Listener port can be different.

## 10.4 Secure Remote Administration

Remote administrative access should be controlled.

Examples include:

- VPN.
- Bastion host.

Access should be restricted to authorized accounts and approved source systems.

## 10.5 Oracle Connection Manager

Oracle Connection Manager is an Oracle Net gateway that can contribute to connection filtering and management.

It does not replace network segmentation or firewall rules.

---

# 11. Oracle Net Components

Oracle Net provides the network communication mechanisms used by Oracle clients and database servers.

Three important configuration files are:

| Component | File | Purpose |
|---|---|---|
| Listener | `listener.ora` | Defines Listener configuration and how connection requests are received and directed |
| Client connection configuration | `tnsnames.ora` | Maps a client-side alias to a connection description, including server address and service name |
| Oracle Net configuration | `sqlnet.ora` | Defines Oracle Net parameters, including security and communication behavior |

## 11.1 Listener

The Listener receives network connection requests and directs them to the appropriate Oracle service.

## 11.2 tnsnames.ora

This file allows clients to use connection aliases instead of writing the full connection description each time.

Example:

```text
ORCL =
  (DESCRIPTION =
    (ADDRESS =
      (PROTOCOL = TCP)
      (HOST = 192.168.1.100)
      (PORT = 1521)
    )
    (CONNECT_DATA =
      (SERVICE_NAME = ORCL)
    )
  )
```

## 11.3 sqlnet.ora

This file defines Oracle Net parameters, including certain security-related settings.

Depending on the configuration, it can be used on the client or server side.

---

# 12. Encryption of Oracle Communications

Network communications between a client and a database server must be protected.

Without encryption, network traffic may be exposed to interception or modification.

Oracle Net provides different mechanisms to protect communications.

## 12.1 Native Oracle Net Encryption

Native Oracle Net encryption protects communication between the client and server through Oracle Net.

It provides encryption and integrity protection negotiated between both sides.

Configuration is performed through Oracle Net parameters, including settings in `sqlnet.ora`.

It generally uses the configured TCP Listener port, commonly `1521`.

It can work with normal Oracle authentication, such as password authentication.

## 12.2 TCPS (TLS)

TCPS is Oracle Net communication protected by TLS.

It uses certificates and TLS configuration. An Oracle Wallet is commonly used.

The conventional TCPS port is `2484`, but the actual port depends on the configuration.

Client certificate authentication is possible when explicitly configured.

**Important distinction:**

Using TCPS does not automatically mean that the client is authenticated using a certificate.

TLS protects the communication channel. Client certificate authentication is a separate configuration capability.

## 12.3 Native Encryption vs TCPS

| Feature | Native Oracle Net Encryption | TCPS |
|---|---|---|
| Technology | Oracle Net encryption | TLS |
| Protection | Encryption and integrity | TLS-protected communication |
| Configuration | Oracle Net parameters, including `sqlnet.ora` | Certificates and TLS configuration |
| Common port | Configured TCP Listener port, often 1521 | Conventionally 2484 |
| Client certificate authentication | Not the defining mechanism | Possible if configured |

---

# 13. Practical Security Checklist

A database administrator should consider the following security practices:

## Account Security

- [ ] Replace initial passwords.
- [ ] Lock or remove unnecessary demonstration accounts.
- [ ] Apply appropriate password policies.
- [ ] Use individual accounts instead of shared accounts.
- [ ] Restrict privileged administrative accounts.

## Access Control

- [ ] Grant only necessary privileges.
- [ ] Prefer roles for organized privilege management.
- [ ] Distinguish system privileges from object privileges.
- [ ] Review granted roles and privileges regularly.
- [ ] Avoid unnecessary use of `ADMIN OPTION` and `GRANT OPTION`.

## Profiles

- [ ] Configure password policies.
- [ ] Define appropriate resource limits.
- [ ] Verify whether `RESOURCE_LIMIT` is enabled when resource enforcement is required.
- [ ] Review profile assignments.

## Network Security

- [ ] Place the database in an appropriately segmented network.
- [ ] Restrict Listener access through firewall rules.
- [ ] Use controlled remote administration.
- [ ] Protect database communications using encryption.
- [ ] Avoid unnecessary direct connections from user workstations.

## Auditing

- [ ] Define appropriate audit policies.
- [ ] Review available audit records.
- [ ] Monitor privileged activities.
- [ ] Preserve traceability through individual accounts.

---

# 14. Essential Concepts to Remember

| Concept | Key Idea |
|---|---|
| Data Dictionary | Stores database metadata |
| `USER_` | Objects owned by the current user |
| `ALL_` | Objects accessible to the current user |
| `DBA_` | Database-wide metadata, subject to privileges |
| `V$` | Dynamic performance information |
| `GV$` | Global performance information across RAC instances |
| SYS | Oracle administrative account |
| SYSDBA | Highly privileged administrative privilege |
| Authentication | Verifies user identity |
| Authorization | Determines permitted actions |
| System Privilege | Authorizes database-level actions or categories of operations |
| Object Privilege | Authorizes actions on a specific object |
| ADMIN OPTION | Allows transmission of a system privilege |
| GRANT OPTION | Allows transmission of an object privilege |
| Role | Named collection of privileges |
| Profile | Defines account rules and limits |
| `GRANT` | Assigns privileges or roles |
| `REVOKE` | Removes privileges or roles |
| `RESOURCE_LIMIT` | Enables enforcement of profile resource limits |
| Listener | Receives Oracle network connection requests |
| `tnsnames.ora` | Defines client connection aliases |
| `sqlnet.ora` | Defines Oracle Net parameters |
| TCPS | Oracle Net communication protected by TLS |
| Auditing | Tracks configured database activities |

---

# 15. Final Mental Model

Think of database security as several layers working together:

```text
                 DATABASE SECURITY
                         |
       +-----------------+-----------------+
       |                 |                 |
       v                 v                 v
   Identity          Authorization      Network
       |                 |                 |
       v                 v                 v
 Authentication      Privileges        Segmentation
       |              Roles             Firewall
       |              Profiles          VPN / Bastion
       |                 |                 |
       +-----------------+-----------------+
                         |
                         v
                     Resources
                         |
                         v
                      Auditing
```

The key idea is that database security is not a single configuration or command.

It is a combination of identity verification, access control, account management, network protection, encryption, and auditing.

**A secure database should ensure that the right user accesses the right resource, performs only authorized operations, communicates through protected channels, and leaves an appropriate audit trail.**
