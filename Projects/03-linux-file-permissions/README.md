# Linux File Permissions Management

## Project Overview

This project involved reviewing and managing file-system permissions in a Linux environment as part of a simulated organizational security scenario. The objective was to examine existing permissions within a research team's `projects` directory and use Linux commands to adjust access according to organizational authorization requirements.

The activity focused on using `ls -la` to inspect file and directory permissions, interpreting Linux permission strings, and applying `chmod` to modify access rights for regular files, hidden files, and directories.

## Scenario

As part of the organization's security team, I was responsible for reviewing file-system permissions within the research team's `projects` directory.

The task involved identifying permissions that did not align with organizational policies, removing unauthorized access, and ensuring that files and directories had appropriate authorization.

## Tasks Performed

### 1. Inspecting File and Directory Permissions

Used the following command inside the `projects` directory:

```bash
ls -la
```

This command displays a detailed listing of directory contents, including hidden files and directories.

The output provided information such as:

- File and directory names.
- File types.
- User and group ownership.
- Read, write, and execute permissions.
- Hidden files, including `.project_x.txt`.

### 2. Understanding Linux Permission Strings

Reviewed the 10-character permission string returned by `ls -la` to identify the access rights assigned to the user, group, and others.

Example:

```text
-rw-rw-r--
```

The permission string is structured as follows:

| Position | Description |
|---|---|
| 1 | File type: `-` for a regular file or `d` for a directory. |
| 2–4 | User permissions: read (`r`), write (`w`), execute (`x`). |
| 5–7 | Group permissions: read (`r`), write (`w`), execute (`x`). |
| 8–10 | Other permissions: read (`r`), write (`w`), execute (`x`). |

A hyphen (`-`) indicates that the corresponding permission is not granted.

### 3. Removing Unauthorized Write Permission

The organization prohibited other users from having write access to its files.

Identified `project_k.txt` as requiring a permission update and executed:

```bash
chmod o-w project_k.txt
```

This command removes write permission from the `other` permission category without changing the user or group permissions.

Verified the updated permissions using:

```bash
ls -la
```

### 4. Managing Permissions on a Hidden File

The archived file `.project_x.txt` was hidden because its filename begins with a period (`.`).

The requirement was to prevent write access while allowing the user and group to read the file.

Executed:

```bash
chmod u-w,g-w,g+r .project_x.txt
```

This command:
- Removes write permission from the user.
- Removes write permission from the group.
- Grants read permission to the group.

Verified the permission changes using:

```bash
ls -la
```

### 5. Restricting Directory Access

The organization required access to the `drafts` directory to be restricted, with `researcher2` as the intended authorized user.

Executed:

```bash
chmod g-x drafts
```

This command removes execute permission from the group on the `drafts` directory. The updated permissions were checked using:

```bash
ls -la
```

## Linux Commands Used

| Command | Purpose |
|---|---|
| `ls -la` | Displays detailed file and directory permissions, including hidden entries. |
| `chmod o-w filename` | Removes write permission from other users. |
| `chmod u-w,g-w,g+r filename` | Modifies user and group permissions. |
| `chmod g-x directory` | Removes group execute permission from a directory. |

## Key Learnings

Through this activity, I developed practical experience with:

- Inspecting Linux file-system permissions using command-line tools.
- Interpreting the 10-character permission representation.
- Understanding user, group, and other authorization categories.
- Using `chmod` to modify read, write, and execute permissions.
- Identifying and managing hidden files.
- Applying access-control principles to organizational file systems.
- Understanding how file and directory permissions contribute to system security.

## Tools and Technologies

- **Operating System:** Linux
- **Command-Line Utilities:** `ls`, `chmod`
- **Security Concepts:** File-System Permissions, Access Control, Authorization, Least Privilege

## Project Evidence

The accompanying project document contains screenshots of the Linux commands executed during the activity, along with permission listings and explanations of the changes.

## Disclaimer

This project was completed as part of the Google Cybersecurity Certificate portfolio activities in a simulated organizational environment. It demonstrates practical learning and command-line exercises, not production system administration.
