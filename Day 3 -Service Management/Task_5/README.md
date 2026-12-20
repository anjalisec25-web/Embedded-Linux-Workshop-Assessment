# Task 5 – Final Verification

## Objective
Perform final verification of system services, running services, installed service files, user-level services, and listening network ports.

## Step 1 – Check Failed Services

```bash
systemctl --failed
```
## Step 2 – List Currently Running Services

```bash
systemctl list-units --type=service --state=running
```

## Step 3 – List Installed System Service Files

```bash
systemctl list-unit-files --type=service
```

## Step 4 – List User-Level Services

```bash
systemctl --user list-unit-files --type=service
```
## Step 5 – Check Listening Network Ports

```bash
sudo ss -tulnp
```
## Verification

Used systemctl and ss commands to check failed services, running services, installed service files, user-level services, and listening network ports.