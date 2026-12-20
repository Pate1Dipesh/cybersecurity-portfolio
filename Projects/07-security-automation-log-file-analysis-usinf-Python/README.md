# Automating IP Allow List Management with Python

## Project Overview

This project involved developing a Python algorithm to automate the management of an IP address allow list within a simulated healthcare organization. The objective was to maintain appropriate access to restricted resources associated with sensitive patient records.

The algorithm reads an existing allow list, compares its contents against a list of IP addresses that should no longer be authorized, removes matching entries, and updates the original file with the revised list.

## Scenario

As part of the organization's security team, I was responsible for maintaining an IP address allow list used to control access to a restricted subnetwork.

The organization maintained two resources:

- `allow_list.txt`: A file containing IP addresses authorized to access restricted resources.
- `remove_list`: A Python list containing IP addresses that should no longer have access.

To reduce manual effort and support access management, I developed a Python algorithm to automate the removal of unauthorized IP addresses from the allow list file.

## Project Objectives

- Automate IP address allow list maintenance.
- Identify IP addresses that should no longer be authorized.
- Remove matching IP addresses from the allow list.
- Update the original file with the revised list.
- Display the updated file contents for verification.

## Algorithm Implementation

### 1. Open the File Containing the Allow List

Assigned the filename to a variable and used a `with` statement to open the file in read mode.

```python
import_file = "allow_list.txt"

with open(import_file, "r") as file:
    ip_addresses = file.read()
```

**Explanation:**

- `import_file` stores the filename.
- `open()` opens the specified file.
- `"r"` specifies read-only mode.
- The `with` statement ensures that the file is automatically closed after processing.
- `.read()` retrieves the file contents as a string.

### 2. Convert the String into a List

Converted the string containing IP addresses into a Python list.

```python
ip_addresses = ip_addresses.split()
```

The `.split()` method separates the string into individual elements based on whitespace, allowing each IP address to be processed independently.

### 3. Iterate Through the Remove List

Used a `for` loop to iterate through the IP addresses identified for removal.

```python
for element in remove_list:
```

The loop variable `element` represents an individual IP address from the `remove_list` during each iteration.

### 4. Remove Matching IP Addresses

Used a conditional statement to determine whether each IP address from the remove list existed in the allow list.

```python
for element in remove_list:
    if element in ip_addresses:
        ip_addresses.remove(element)
```

**Explanation:**

- The `for` loop iterates through the remove list.
- The `if` statement checks whether the current IP address exists in the allow list.
- The `in` operator evaluates membership within the list.
- The `.remove()` method removes the matching IP address.

The membership check prevents a `ValueError` from occurring when an IP address is not present in the allow list.

This approach assumes that the allow list contains no duplicate IP addresses, as `.remove()` removes only the first matching occurrence.

### 5. Update the Allow List File

Converted the revised list back into a string and overwrote the original file.

```python
ip_addresses = "\n".join(ip_addresses)

with open(import_file, "w") as file:
    file.write(ip_addresses)
```

**Explanation:**

- `.join()` combines the list elements into a string.
- `"\n"` separates each IP address onto a new line.
- `"w"` opens the file in write mode and replaces its existing contents.
- `.write()` saves the revised IP address list to the file.

### 6. Verify the Updated File

Reopened the file and displayed its updated contents.

```python
with open(import_file, "r") as file:
    text = file.read()

print(text)
```

This step allows the updated allow list to be reviewed after the algorithm completes.

## Complete Python Algorithm

The following algorithm assumes that `remove_list` has already been defined.

```python
# Assign the allow list filename
import_file = "allow_list.txt"

# Open and read the allow list
with open(import_file, "r") as file:
    ip_addresses = file.read()

# Convert the string into a list
ip_addresses = ip_addresses.split()

# Iterate through the remove list
for element in remove_list:

    # Check whether the IP address exists in the allow list
    if element in ip_addresses:

        # Remove the matching IP address
        ip_addresses.remove(element)

# Convert the revised list back into a string
ip_addresses = "\n".join(ip_addresses)

# Update the original allow list file
with open(import_file, "w") as file:
    file.write(ip_addresses)

# Read and display the updated allow list
with open(import_file, "r") as file:
    text = file.read()

print(text)
```

## Algorithm Workflow

```text
Open allow_list.txt
        |
        v
Read file contents
        |
        v
Convert string into a list
        |
        v
Iterate through remove_list
        |
        v
Check for matching IP addresses
        |
        v
Remove matching entries
        |
        v
Convert revised list into a string
        |
        v
Overwrite allow_list.txt
        |
        v
Display updated file contents
```

## Python Concepts Used

| Concept | Purpose |
|---|---|
| Variables | Store filenames and data. |
| `with` statement | Manage file resources and automatically close files. |
| `open()` | Open files in read or write mode. |
| `.read()` | Retrieve file contents as a string. |
| `.split()` | Convert a string into a list. |
| `for` loop | Iterate through IP addresses. |
| `if` statement | Evaluate conditional logic. |
| `in` operator | Check whether an element exists in a list. |
| `.remove()` | Remove a matching element from a list. |
| `.join()` | Convert a list into a formatted string. |
| `.write()` | Write updated contents to a file. |
| `print()` | Display the updated file contents. |

## Cybersecurity Applications

This activity demonstrates how Python automation can support common cybersecurity and IT security operations, including:

- IP address allow list maintenance.
- Access authorization management.
- Removal of outdated access entries.
- Security policy enforcement support.
- Automation of repetitive security administration tasks.
- Reduction of manual processing errors.

## Key Learnings

Through this project, I developed practical experience with:

- Automating repetitive security-related tasks using Python.
- Reading, processing, and updating text files.
- Working with strings and lists.
- Implementing loops and conditional statements.
- Comparing data across multiple lists.
- Applying Python automation to access management scenarios.
- Reviewing updated file contents after processing.

## Tools and Technologies

- **Programming Language:** Python 3
- **Python Concepts:** File Handling, Lists, Strings, Loops, Conditional Statements
- **Security Concepts:** Access Control, Authorization, IP Allowlisting, Security Automation
- **File Format:** Plain Text (.txt)

## Summary

I developed a Python algorithm to automate the removal of specified IP addresses from an existing allow list. The algorithm reads the original file, converts its contents into a list, compares the entries against a remove list, and removes matching IP addresses.

The revised list is then converted back into a string and written to the original file. Finally, the updated contents are displayed for review.

This project demonstrates how Python can support cybersecurity operations by automating repetitive access management tasks.

## Disclaimer

This project was completed as part of the Google Cybersecurity Certificate portfolio activities in a simulated healthcare environment. It demonstrates foundational Python programming and cybersecurity automation skills rather than production-level access control implementation.
