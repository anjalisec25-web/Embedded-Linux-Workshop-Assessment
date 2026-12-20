# Day 2 – Task 1: Check Package Installation Status

## Objective

Check whether the `tree` package is installed in the Linux system.

## Command Used

```bash

apt list --installed 2>/dev/null | grep '^tree/'

```
## Verification

The Output is:
    tree/now 2.0.2.1 amd64 [installed,local]