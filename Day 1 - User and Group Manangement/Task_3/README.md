# Task 3 – Automatic Password Generation

## Objective
Generate unique random passwords for all 100 users using OpenSSL.

## Script Used
`generate_passwords.sh`

## Commands Used

```bash
nano generate_passwords.sh
sudo bash generate_passwords.sh
```
```
#!/bin/bash

CREDENTIALS="/root/initial_credentials.txt"

if [ "$EUID" -ne 0 ]; then
    echo "Run this script using sudo."
    exit 1
fi

touch "$CREDENTIALS"
chmod 600 "$CREDENTIALS"

generate_passwords() {
    prefix=$1

    for i in {1..10}
    do
        username="${prefix}$(printf "%02d" "$i")"

        if id "$username" &>/dev/null; then

            if grep -q "^${username}:" "$CREDENTIALS"; then
                echo "$username already has generated credentials. Skipping."
            else
                password=$(openssl rand -hex 12)

                if printf '%s:%s\n' "$username" "$password" | chpasswd; then
                    echo "$username:$password" >> "$CREDENTIALS"
                    echo "$username password generated successfully."
                else
                    echo "Failed to set password for $username."
                fi
            fi
        fi
    done
}

generate_passwords dev
generate_passwords test
generate_passwords ops
generate_passwords sup
generate_passwords hr
generate_passwords fin
generate_passwords sales
generate_passwords mkt
generate_passwords des
generate_passwords ana

chmod 600 "$CREDENTIALS"

echo "Password generation completed."

```
## Result
Created a Bash script for automatic password generation and secure storage of initial credentials.