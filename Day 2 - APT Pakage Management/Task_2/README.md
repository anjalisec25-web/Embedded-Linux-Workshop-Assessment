# Day 2 – Task 2: Ask for Installation Confirmation

## Objective

Check whether the `tree` package is installed and request administrator confirmation before installing it if it is unavailable.

## Script Used

```bash
if dpkg -s tree >/dev/null 2>&1; then
    echo "tree is already installed. Installation not required."
else
    read -p "tree is not installed. Do you want to install it? (y/n): " choice

    if [[ "$choice" == "y" || "$choice" == "Y" ]]; then
        sudo apt install tree
    else
        echo "Installation cancelled."
    fi
fi
```
## Verification

tree is already installed,Installation not required.