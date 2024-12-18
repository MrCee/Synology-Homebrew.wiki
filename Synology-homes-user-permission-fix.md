For Synology NAS only...

Here is a script to restore the permissions of each user in homes directory to the Synology default.
It will reset all files and directories for each user, so if you have further custimizations in a particular user home folder, you will need to adjust these after. 

```
#!/bin/bash

sudo -v

cd /var/services/homes

for d in *; do
    # Skip if not a directory
    [ -d "$d" ] || continue
    
    # Exclude special directories
    if [ "$d" = "#recycle" ] || [ "$d" = "#snapshot" ] || [ "$d" = "@eaDir" ] || [ "$d" = "linuxbrew" ]; then
        continue
    fi

    # Set owner to directory name:users
    sudo chown -R "${d}:users" "${d}"

    # Set directory permissions to 700 (with sudo)
    sudo find "${d}" -type d -exec chmod 700 {} +

    # Set file permissions to 600 (with sudo)
    sudo find "${d}" -type f -exec chmod 600 {} +
done
```