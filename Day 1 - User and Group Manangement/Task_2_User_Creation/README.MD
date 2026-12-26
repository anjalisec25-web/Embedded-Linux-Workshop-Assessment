# Task 2 – User Account Creation Automation

## Objective

Create 100 Linux user accounts across 10 departments using a Bash script without creating home directories.

## Step 1 – Create the Bash Script

Created a file named `create_user.sh`.

```bash
nano create_user.sh
```
```bash
#!/bin/bash

create_users() {
    group=$1
    prefix=$2

    for i in {1..10}
    do
        username="${prefix}$(printf "%02d" "$i")"

        if id "$username" &>/dev/null; then
            echo "$username already exists. Skipping."
        else
            useradd -M -g "$group" "$username"
            echo "$username creation attempted."
        fi
    done
}

create_users developers dev
create_users testers test
create_users devops ops
create_users support sup
create_users hr hr
create_users finance fin
create_users sales sales
create_users marketing mkt
create_users designers des
create_users analysts ana

```
## Step 3 – Execute the Script

```bash
sudo bash create_user.sh
```
## Result

Successfully created 100 Linux user accounts across 10 departments using a Bash automation script. Home directories were not created, reducing disk space usage.