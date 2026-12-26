# Day 2 – Task 7: Package Management Summary

## Objective

Perform package management operations on the `tree` package using APT and DPKG commands.

## Commands Used

### 1. Display Package Version

```bash
tree --version
```

### 2. Display Package Information

```bash
apt show tree
```
### 3. Check Package Policy

```bash
apt policy tree
```

### 4. List Installed Package Files

```bash
dpkg -L tree
```

### 5. Identify Package Ownership

```bash
dpkg -S /usr/bin/tree
```

### 6. Verify Package Installation

```bash
dpkg -s tree
```

## Verification
The above commands were executed successfully to:
- Check the installed version of tree.
- Display package information.
- Check the package repository and available version.
- List files installed by the package.
- Identify the package owning the executable.
- Verify the installation status.