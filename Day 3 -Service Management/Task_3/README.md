# Task 3 – Identify Running and Listening Services

## Objective

Identify services accepting network connections on the Linux system and record their port numbers, protocols, service names, and associated processes.

## Step 1 – Display TCP and UDP Listening Services

```bash
sudo ss -tulnp
```

## Step 2 – Display TCP Listening Ports

```bash
sudo ss -tlnp
```

## Step 3 – Display UDP Listening Ports

```bash
sudo ss -ulnp
```

## Step 4 – Display Network Connections and Processes

```bash
sudo lsof -i -P -n
```

## Information Identified
The following details were checked using the above commands:
- Port numbers used by listening services.
- Network protocols (TCP and UDP).
- Service and process information, wherever available.
- Network services running on the Linux system.

## Verification

Used the ss command to verify TCP and UDP listening ports and identify associated processes.