# Task 2 – Disable Unnecessary Services

## Objective
Identify unnecessary system services, check their status, and disable services that are not required.

## Step 1 – List Installed System Services

```bash
systemctl list-unit-files --type=service
```
## Step 2 – List Enabled Services

```bash
systemctl list-unit-files --type=service --state=enabled
```

## Step 3 – Check Service Status

```bash
systemctl is-active cups.service atd.service
systemctl is-enabled cups.service atd.service
```

## Initial Status
- CUPS service was active but disabled.
- ATD service was active and enabled.

## Step 4 – Stop and Disable CUPS Service

 ```bash
sudo systemctl stop cups.service
sudo systemctl disable cups.service
```
## Step 5 – Verify CUPS Service

```bash
systemctl is-active cups.service
systemctl is-enabled cups.service
```

## Final Status
- CUPS service: Inactive.
- CUPS service: Disabled.

## Verification

Successfully identified installed system services and disabled the unnecessary CUPS printer service.