For Synology NAS only...

Here is a script to restore the permissions of each user in homes directory to the Synology default.
It will reset all files and directories for each user, so if you have further custimizations in a particular user home folder, you will need to adjust these after. 

```
#!/bin/bash

cd /var/services/homes
for d in *; do
    # Skip if not a directory
    [ -d "$d" ] || continue
    
    # Try to set owner to directory name and group to 'users'
    sudo chown -R "$d":"users" "$d"
done

for d in *; do
    [ -d "$d" ] || continue
    find "$d" -type d -exec chmod 700 {} +
    find "$d" -type f -exec chmod 600 {} +
done
```