# Task 4 – Optimize System Services

## Objective
Review important system services, check their status, and decide which services are required or unnecessary.

## Step 1 – Check Service Status

```bash
systemctl status cups.service
systemctl status cron.service
systemctl status atd.service
```
## Step 2 – Check Enabled and Disabled Services

```bash
systemctl is-enabled cups.service cron.service atd.service
```

## Initial Service Status
- CUPS: Disabled.
- Cron: Enabled.
- ATD: Enabled.

## Step 3 – Service Optimization
- CUPS: Kept disabled because printer management was not required.
- Cron: Kept enabled because it manages scheduled tasks.
- ATD: Kept enabled for one-time scheduled tasks.

## Step 4 – Final Verification

```bash
systemctl is-enabled cups.service cron.service atd.service
``` 

## Verification

Successfully checked and reviewed the status of CUPS, Cron, and ATD services. CUPS remained disabled, while Cron and ATD remained enabled.