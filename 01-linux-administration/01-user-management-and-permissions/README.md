# Linux User Management, File Permissions and Access Control

## 1. Project Overview

In this project, I configured a multi-user Linux environment
using Ubuntu Server running on a UTM virtual machine.

I implemented user and group management, file ownership,
and directory permissions following the principle of least
privilege. The objective was to ensure that users could
access only the resources required to perform their
assigned responsibilities.

I verified the configurations using Linux commands such as
`ls -l`, `stat`, and `id`. I also performed authorized and
unauthorized access tests using `sudo -u` to confirm that
the configured permissions worked as intended.

## 2. Business Scenario

An organization requires a secure Linux application server
where developers have access to resources based on their
assigned responsibilities.

Developers require read access to application configuration
files, read and write access to application logs, and permission
to execute deployment scripts.

Confidential credentials must remain accessible only to the
authorized file owner to prevent unauthorized access and
potential data breaches.

Granting unrestricted permissions could expose sensitive
information, allow unauthorized modifications, and cause
application downtime.

To mitigate these risks, the organization requires an access
control configuration that follows the principle of least
privilege while protecting the confidentiality, integrity,
and availability of its resources.

## 3. Technical Objectives

- Create and manage Linux users, groups, and supplementary
  group memberships.

- Configure file and directory permissions using numerical
  and symbolic permission modes.

- Manage file and directory ownership using the `chown`
  and `chgrp` commands.

- Implement the principle of least privilege by restricting
  access to resources based on user responsibilities.

- Validate access control configurations by performing
  authorized and unauthorized read and write tests using
  different user identities.

## 4. Laboratory Environment

The project was implemented in an isolated Ubuntu Server
virtual machine using UTM on an Apple Silicon MacBook Pro.

The virtualized environment allowed me to configure users,
manage permissions, simulate production access requirements,
and test security controls without affecting a live
production application.

| Component | Specification |
|---|---|
| Host Machine | Apple MacBook Pro M5 |
| Virtualization Platform | UTM |
| Operating System | Ubuntu 26.04.1 LTS |
| Hostname | cloud-lab |
| Architecture | ARM64 (aarch64) |
| Logical CPUs | 4 |
| Memory | 3.3 GiB |
| Swap | 3.8 GiB |
| Root Filesystem | 30 GiB |
| Shell | Bash |

### Environment Verification

The following screenshot confirms the Ubuntu operating system,
processor architecture, available logical CPUs, memory allocation,
and root filesystem capacity used throughout this project.

![Ubuntu Laboratory Environment](screenshots/01-lab-environment.png)

## 5. Architecture Diagram

The laboratory environment consists of an Ubuntu Server
virtual machine running on UTM. Linux users, groups,
file ownership, and permissions control access to the
simulated production application directory.

```mermaid
flowchart TD
    A["MacBook Pro M5"] --> B["UTM Virtualization"]
    B --> C["Ubuntu Server 26.04.1 LTS"]
    C --> D["Linux Access Control"]

    D --> E["kelvin - Owner"]
    D --> F["developers - Group"]
    D --> G["nobody - Other User"]

    H["labuser"] -->|Member of| F

    E -->|Full access| I["/tmp/production-lab - 750"]
    F -->|Read and traverse| I
    G -.->|Access denied| I

    I --> J["config.conf - 640"]
    I --> K["server.log - 660"]
    I --> L["credentials.txt - 600"]
    I --> M["deploy.sh - 750"]

    style A fill:#334155,color:#fff
    style B fill:#475569,color:#fff
    style C fill:#e95420,color:#fff
    style D fill:#2563eb,color:#fff
    style E fill:#15803d,color:#fff
    style F fill:#15803d,color:#fff
    style G fill:#b91c1c,color:#fff
    style L fill:#b91c1c,color:#fff
```

### Architecture Explanation

- The MacBook Pro provides the physical computing resources.
- UTM provides the virtualization environment.
- Ubuntu Server hosts the simulated application environment.
- The owner manages application files and directories.
- The developers group receives restricted access based on
  operational requirements.
- Unauthorized users are denied access to the application
  directory.
- Confidential credentials are restricted to the file owner.

Individual file permissions further restrict the operations
that authorized users can perform within the directory.

## 6. Implementation

### 6.1 User and Group Management

I created a dedicated test user named `labuser` and a
supplementary group named `developers` to simulate a
multi-user Linux environment.

I assigned the user to the developers group and verified
the group membership, user identifiers, and home directory
permissions.

![User and Group Management](screenshots/02-user-group-management.png)

### 6.2 File and Directory Permissions

I configured file and directory permissions using numerical
and symbolic permission modes to enforce the principle of
least privilege.

Each resource was assigned specific permissions based on
its purpose and the access requirements of authorized users.

| Resource | Permission | Symbolic | Purpose |
|---|---|---|---|
| production-lab/ | 750 | drwxr-x--- | Restricted application directory |
| config.conf | 640 | -rw-r----- | Read-only configuration for developers |
| credentials.txt | 600 | -rw------- | Owner-only credential access |
| deploy.sh | 750 | -rwxr-x--- | Developer read and execute permissions |
| server.log | 660 | -rw-rw---- | Shared application logging |

I verified the numerical and symbolic permissions using
the `stat` command.

![File and Directory Permissions](screenshots/03-file-directory-permissions.png)

### 6.3 File and Directory Ownership

I verified ownership with `stat`. The account `kelvin` owned the directory and all four files. The directory, configuration file, deployment script and log shared the group `developers`.

I kept `credentials.txt` in the `kelvin` group and set its mode to `600`. This gave the owner read and write access and left the group and others with no permissions.

![File and directory ownership](screenshots/04-file-ownership.png)

## 7. Access Control Testing

### 7.1 Authorized Access Testing

I tested the permissions assigned to the developers group
by executing commands under the `labuser` account.

The objective was to verify that an authorized developer
could perform permitted operations without requiring
administrative privileges.

I verified four operations.

- Reading the application configuration file.
- Reading existing application log entries.
- Appending a new entry to the application log.
- Verifying that existing log entries were preserved.

These tests confirmed that the configured group permissions
supported the intended application access requirements.

![Authorized Access Testing](screenshots/05-authorized-access.png)

### 7.2 Unauthorized Access Testing

I performed negative access control tests to verify that
users could not perform operations beyond their assigned
permissions.

I used the `labuser` and `nobody` accounts to simulate
restricted and unauthorized access attempts.

| Security Test | Expected | Actual |
|---|---|---|
| Developer read check on credentials (`test -r`) | Denied | Denied |
| Developer write check on configuration (`test -w`) | Denied | Denied |
| Unauthorized user reads configuration | Denied | Denied |
| Unauthorized user reads application logs | Denied | Denied |

These tests demonstrated that the configured permissions
enforced the intended access restrictions and supported
the principle of least privilege.

![Unauthorized Access Testing](screenshots/06-unauthorized-access.png)

### 7.3 Final Configuration Verification

I performed a final verification of the application directory,
file permissions, ownership, and developer group membership
using the `stat` and `id` commands.

The verification confirmed that each resource had the
intended access permissions and ownership configuration.

| Resource | Mode | Owner | Group |
|---|---|---|---|
| production-lab/ | 750 | kelvin | developers |
| config.conf | 640 | kelvin | developers |
| credentials.txt | 600 | kelvin | kelvin |
| deploy.sh | 750 | kelvin | developers |
| server.log | 660 | kelvin | developers |

The final configuration supported authorized developer
activities while restricting access to confidential resources.

![Final Configuration](screenshots/07-final-configuration.png)

## 8. Troubleshooting and Root Cause Analysis

### 8.1 Problem Encountered

While validating access control, I attempted to append a log entry
to an existing application log using the permissions assigned to
`labuser`.

The following command returned a Permission denied error.

```bash
sudo -u labuser sh -c 'echo "test log entry" >> sever.log'
```

### 8.2 Root Cause

During troubleshooting, I discovered that I had misspelled
`server.log` as `sever.log`.

Since the specified file did not exist, the append operator (`>>`)
attempted to create a new file.

The parent directory was configured with permissions of `750`,
which allowed members of the developers group to read and traverse
the directory but prevented them from creating new files.

Linux correctly enforced the configured access restrictions.

### 8.3 Resolution

I corrected the filename and executed the command again.

```bash
sudo -u labuser sh -c 'echo "test log entry" >> server.log'
```

I verified the result using the following command.

```bash
cat server.log
```

The log entry was successfully appended because the existing file
had permissions of `660`, granting the developers group read and
write access.

No additional privileges or permission changes were required.

### 8.4 Lessons Learned

- Always verify filenames and directory paths when troubleshooting.
- Investigate existing permissions and ownership before modifying access.
- Understand the difference between file and directory permissions.
- Avoid granting excessive permissions as a quick fix.
- Maintain the principle of least privilege throughout troubleshooting.
- Validate the resolution by repeating the original operation.

## 9. Key Skills and Lessons Learned

### 9.1 Technical Skills Acquired

Through this project, I developed practical experience in the
following areas.

- **Linux Filesystem Administration** — Creating, managing and
  inspecting files and directories.

- **User and Group Administration** — Creating users and groups
  and managing supplementary group memberships.

- **Permission Management** — Configuring file and directory
  permissions using numeric and symbolic chmod notation.

- **Ownership and Access Control** — Managing file ownership
  and group ownership using chown and chgrp.

- **Troubleshooting and Root Cause Analysis** — Investigating
  permission-related errors, identifying root causes and
  implementing solutions without compromising security.

### 9.2 Lessons Learned

This project strengthened my understanding of Linux security,
system administration and access control.

Key lessons learned include the following.

- User and group management simplifies access administration
  and helps enforce the principle of least privilege.

- File and directory permissions serve different purposes
  and must be configured according to operational requirements.

- Testing both authorized and unauthorized access is essential
  for validating security configurations.

- Troubleshooting should begin with investigating filenames,
  ownership and existing permissions before modifying access.

- Excessive permissions can introduce unnecessary security
  vulnerabilities.

### 9.3 Real-World Cloud Application

The skills developed through this project can be applied to
Linux-based cloud infrastructure, including AWS EC2 instances.

I could apply these skills in several ways.

- Restricting access to application configuration files.
- Protecting sensitive credentials.
- Managing developer and administrator access.
- Securing deployment scripts.
- Controlling access to application logs.
- Troubleshooting permission-related application failures.

### 9.4 Future Improvements

In a production environment, I would extend this implementation
by introducing additional security controls.

- Centralized logging and monitoring.
- Regular user and permission audits.
- Dedicated application service accounts.
- Automated permission configuration.
- Secure credential management.
- Periodic access reviews.

## 10. Conclusion

I configured a shared Linux directory so developers could read the configuration and update an existing log while credentials stayed private. I verified the access rules using `labuser` and `nobody`. When a misspelled filename caused a permission error, I fixed the path without expanding access. This experience gave me a troubleshooting approach I can apply to Linux servers in the cloud.
