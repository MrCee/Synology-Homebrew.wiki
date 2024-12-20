For Synology NAS only...

This script will restore the UNIX/LINUX & ACL permissions of each user in homes directory to the Synology default. 

It will reset all files and directories for each user, so if you have further customizations in a particular user home folder, you will need to adjust these afterwards.

Executable files can be defined and restored with the example below currently set to restore *.sh and *.py files. Adjust accordingly. 

```
#!/bin/bash

# Prompt for sudo password upfront and keep it active
sudo -v

# Keep-alive: update existing sudo timestamp until the script has finished
# This prevents sudo from timing out during script execution
while true; do sudo -n true; sleep 60; kill -0 "$$" || exit; done 2>/dev/null &

# Exit immediately if a command exits with a non-zero status
set -e

# Function to display error messages and exit
error_exit() {
    echo "Error: $1" >&2
    exit 1
}

# Path to the homes directory
HOMES_DIR="/var/services/homes"  # Update this path if necessary

# Verify that HOMES_DIR exists
if [ ! -d "$HOMES_DIR" ]; then
    error_exit "The homes directory '$HOMES_DIR' does not exist. Please check the path."
fi

# Ensure synoacltool is available
if ! command -v synoacltool &> /dev/null; then
    error_exit "synoacltool could not be found. Please ensure it is installed and in your PATH."
fi

# Ensure synouser is available for user validation
if ! command -v synouser &> /dev/null; then
    error_exit "synouser could not be found. Please ensure it is installed and in your PATH."
fi

# Function to check if a username is valid
is_valid_user() {
    local user="$1"
    # Attempt to get user details using synouser
    sudo synouser --get "$user" &> /dev/null
    return $?
}

# Function to backup current ACLs
backup_acls() {
    local path="$1"
    local backup_dir="/var/services/acl_backups"

    # Create backup directory if it doesn't exist
    sudo mkdir -p "$backup_dir"

    local username
    username=$(basename "$path")

    echo "Backing up current ACLs for '$username'..."
    sudo synoacltool -get "$path" | sudo tee "$backup_dir/${username}_acl_backup.txt" > /dev/null || {
        echo "Warning: Failed to backup ACLs for '$path'. Continuing without backup."
    }
}

# Function to delete all ACL entries individually
delete_all_acls() {
    local path="$1"
    # Get all ACL indices
    acl_indices=$(sudo synoacltool -get "$path" | grep '^\[' | awk -F ']' '{print $1}' | tr -d '[')

    if [ -z "$acl_indices" ]; then
        echo "No ACL entries found for '$path'. Skipping ACL deletion."
        return 0
    fi

    # Sort indices in descending order to avoid shifting
    sorted_indices=$(echo "$acl_indices" | sort -nr)

    # Delete each ACL entry by index
    for index in $sorted_indices; do
        echo "Deleting ACL entry [$index] for '$path'..."
        sudo synoacltool -del "$path" "$index" || {
            echo "Warning: Failed to delete ACL entry [$index] for '$path'. Continuing with next entry."
        }
    done
}

# Function to apply Linux permission fixes
apply_linux_permissions() {
    local path="$1"
    local username
    username=$(basename "$path")

    echo "Applying Linux permission fixes for '$username'..."

    # Set owner to username:users
    sudo chown -R "${username}:users" "${path}" || {
        echo "Warning: Failed to set ownership for '$path'. Continuing."
    }

    # Set directory permissions to 700
    sudo find "${path}" -type d -exec chmod 700 {} + || {
        echo "Warning: Failed to set directory permissions for '$path'. Continuing."
    }

    # Set file permissions to 600
    sudo find "${path}" -type f -exec chmod 600 {} + || {
        echo "Warning: Failed to set file permissions for '$path'. Continuing."
    }

    # Restore execute permissions on certain file types
    # Adjust these file extensions as needed, add more with -o -name "*.ext"
    sudo find "${path}" -type f \( -name "*.sh" -o -name "*.py" \) -exec chmod u+x {} + || {
        echo "Warning: Failed to set execute permissions for specific files in '$path'. Continuing."
    }

    echo "Linux permission fixes applied for '$username'."
}

# Function to ensure parent directory has correct ACL entries with inheritance
ensure_parent_acl_inheritance() {
    echo "Ensuring parent directory '$HOMES_DIR' has correct ACL entries with inheritance..."

    # Define desired parent ACL entries
    declare -A desired_parent_acls=(
        ["group:administrators"]="allow:rwxpdDaARWc--:fd--"
        ["owner::*"]="allow:rwxpdDaARWcCo:fdi-"
        ["everyone::*"]="allow:--x----------:fd--"
    )

    # Iterate over desired ACL entries and ensure they exist
    for entry in "${!desired_parent_acls[@]}"; do
        permission="${desired_parent_acls[$entry]}"
        # Check if the entry already exists
        if sudo synoacltool -get "$HOMES_DIR" | grep -q "^.*$entry.*$permission"; then
            echo "ACL entry '$entry:$permission' already exists in '$HOMES_DIR'."
        else
            echo "Adding ACL entry '$entry:$permission' to '$HOMES_DIR'..."
            sudo synoacltool -add "$HOMES_DIR" "$entry:allow:$permission" || {
                echo "Warning: Failed to add ACL entry '$entry:$permission' to '$HOMES_DIR'. Continuing."
            }
        fi
    done

    # Enforce ACL inheritance on the parent directory
    echo "Enforcing ACL inheritance on '$HOMES_DIR'..."
    sudo synoacltool -enforce-inherit "$HOMES_DIR" || {
        echo "Warning: Failed to enforce ACL inheritance on '$HOMES_DIR'. Continuing."
    }

    echo "Parent directory ACLs ensured."
}

# Ensure parent directory has correct ACL entries with inheritance
ensure_parent_acl_inheritance

# Iterate over each user directory in the homes folder
for USER_DIR in "$HOMES_DIR"/*/; do
    # Remove trailing slash and extract the username
    USER_DIR=${USER_DIR%/}
    USERNAME=$(basename "$USER_DIR")

    echo "----------------------------------------"
    echo "Processing user directory: $USERNAME"

    # Exclude special directories
    if [ "$USERNAME" = "#recycle" ] || [ "$USERNAME" = "#snapshot" ] || [ "$USERNAME" = "@eaDir" ] || [ "$USERNAME" = "linuxbrew" ]; then
        echo "Skipping special directory: $USERNAME"
        echo "----------------------------------------"
        continue
    fi

    # Validate if the username exists
    if is_valid_user "$USERNAME"; then
        echo "Valid user detected: $USERNAME"
    else
        echo "Warning: '$USERNAME' is not a recognized user. Skipping this directory."
        echo "----------------------------------------"
        continue  # Skip to the next iteration
    fi

    # Apply Linux permission fixes
    apply_linux_permissions "$USER_DIR"

    # Backup current ACLs
    backup_acls "$USER_DIR"

    # Delete existing ACLs individually
    echo "Clearing existing ACLs for '$USER_DIR'..."
    delete_all_acls "$USER_DIR" || {
        echo "Error: Failed to clear ACLs for '$USER_DIR'. Skipping to next user."
        echo "----------------------------------------"
        continue
    }

    # Enforce ACL inheritance to ensure inherited entries are present
    echo "Enforcing ACL inheritance for '$USER_DIR'..."
    sudo synoacltool -enforce-inherit "$USER_DIR" || {
        echo "Error: Failed to enforce ACL inheritance for '$USER_DIR'. Skipping to next user."
        echo "----------------------------------------"
        continue
    }

    # Add only the explicit ACL entry (level 0)
    echo "Adding explicit ACL entry for '$USERNAME'..."
    sudo synoacltool -add "$USER_DIR" "user:$USERNAME:allow:rwxpdDaARWcCo:fd--" || {
        echo "Error: Failed to add ACL entry [user:$USERNAME:allow:rwxpdDaARWcCo:fd--] for '$USER_DIR'. Skipping to next user."
        echo "----------------------------------------"
        continue
    }

    echo "ACLs successfully applied to '$USERNAME'."
    echo "----------------------------------------"
done

echo "All applicable user ACLs have been restored successfully."
```