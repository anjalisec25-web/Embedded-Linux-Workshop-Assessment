# Task 1 – Enable Required User Services

## Objective

List available user-level services, identify required services, enable them, start them immediately, and verify their status.

## Step 1 – List Available User-Level Services

```bash
systemctl --user list-unit-files --type=service
```
## Step 2 – List User Services and Their Status

```bash
systemctl --user list-units --type=service --all
```

## Step 3 – Check Running User Services

```bash
systemctl --user list-units --type=service --state=running
```

## Step 4 – Check Enabled User Services

```bash
systemctl --user list-unit-files --type=service | grep enabled
```

## Verification

The available user-level services and their current status were checked using systemctl commands.