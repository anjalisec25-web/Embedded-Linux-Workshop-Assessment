# Task 4 – Force Password Change During First Login

## Objective

Configure all newly created users to change their temporary passwords during their first login.

## Script Used

`force_password_change.sh`

## Commands Used

```bash
nano force_password_change.sh
chmod +x force_password_change.sh
sudo ./force_password_change.sh
```
```
#!/bin/bash

force_password_change() {
    prefix=$1

    for i in {1..10}
    do
        username="${prefix}$(printf "%02d" "$i")"

        if id "$username" &>/dev/null; then
            sudo chage -d 0 "$username"
            echo "$username password change required at first login."
        fi
    done
}

force_password_change dev
force_password_change test
force_password_change ops
force_password_change sup
force_password_change hr
force_password_change fin
force_password_change sales
force_password_change mkt
force_password_change des
force_password_change ana

echo "Password expiration configuration completed."
```

## Result
Configured user accounts to change their temporary passwords during their next login.