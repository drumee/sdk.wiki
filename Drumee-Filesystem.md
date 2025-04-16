# Drumee Filesystem (MFS)

## Overview

**Drumee Filesystem (MFS)** is a distributed, Unix-like virtual filesystem designed for modern web environments. It operates entirely over the **HTTPS protocol**, removing the need for specialized filesharing protocols like NFS or SMB. This ensures high compatibility and seamless integration with web-based infrastructure.

Each Drumee virtual host (vhost) can act both as a web server and file server, capable of delivering application content and full Drumee plugins (backend + frontend).

---

## Filesystem Architecture

### Hierarchical Structure

- MFS uses a **single-root tree structure**, similar to traditional Unix filesystems.
- Nodes represent either **files** or **folders**, and folders can contain other nodes recursively.

### Node Identification

Each node is uniquely identified using:

- `hub-id`: A 16-character hexadecimal string representing the container (vhost/database).
- `node-id`: A 16-character hexadecimal string unique within its hub.

### Access Patterns

MFS supports multiple URL formats:

- `https://vhost.domain.name/path/to/my.file`
- `https://vhost.domain.name/node-id`
- `https://domain.name/node-id/hub-id`

Internally, the Drumee SDK exposes methods such as `Mfs.copy()`, `Mfs.move()`, etc., for programmatic file operations.

---

## Disk Layout & Requirements

### Required Partitions

MFS requires at least **two separate partitions or mount points**:

#### 1. Storage Partition

- **Purpose**: Stores actual file content.
- **Notes**:
  - Should be sized based on user data requirements
  - May be resizable (depending on infrastructure)
  - Does **not** store filenames or paths
- **Structure**:
  - Each file is stored as a directory (node) with:
    - Original file
    - Metadata
    - Any available variants (e.g., previews, alternate formats)

#### 2. Database Partition

- **Purpose**: Handles identity, ACLs, and filesystem structure.
- **Notes**:
  - Uses a shared directory for global identity ("yellow pages")
  - Each vhost/container uses an isolated database for its resources

---

## File Access Flow

Accessing a file like `https://vhost.domain.name/path/to/my.file` involves the following steps:

1. **URL Rewriting**:
   - Internally transformed to:
     ```
     https://vhost.domain.name/-/svc/media.orig?p=/path/to/my.file
     ```
2. **Routing**:
   - `svc/media.orig` → invokes `media` module’s `orig` method
3. **ACL Verification**:
   - Loads `acl/media.json` and checks for `orig` entry
4. **Permission Validation**:
   - Ensures request meets required permissions
5. **Database Context Resolution**:
   - `hub-id` or hostname determines the database instance
6. **User Binding**:
   - Resolves user identity from the global identity table
   - Defaults to `nobody` if unauthenticated
7. **Module Execution**:
   - Loads the `media` module with the appropriate DB context
8. **Authorization**:
   - Compares user privileges to those required for access
9. **Content Delivery**:
   - If authorized, the **Output module**:
     - Prepares response headers
     - Delegates file transfer to **Nginx**, optimized for:
       - Large files
       - Range requests (partial content)

---

## CLI Tools (Planned)

A CLI tool resembling a **Linux shell interface** is under development to facilitate administrative operations on Drumee MFS.

---

## Summary

Drumee MFS is a scalable, secure, and web-native filesystem designed to simplify modern DevOps and system administration workflows. Its HTTPS-based delivery model, modular backend, and fine-grained access control provide a powerful platform for managing distributed file resources.

