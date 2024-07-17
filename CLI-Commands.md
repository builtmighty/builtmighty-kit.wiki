## About
In addition to the features included with the Kit, we also have some WP CLI commands that either interact with the kit or give you some tools that may come in handy.

## Commands

### Disable External
_Options: None_
```
wp kit core disable_external
```
This CLI command defines WP_HTTP_BLOCK_EXTERNAL within `wp-config.php`.

### Disable Indexing
_Options: None_
```
wp kit core disable_indexing
```
Sets the WordPress option to disable indexing.

### Disable Plugins
_Options: None_
```
wp kit core disable_plugins
```
Disables possible problematic plugins, as listed [here](https://github.com/builtmighty/builtmighty-kit/wiki/Enabling-Features#kit-mode-local-development-staging).

### Set Environment Type
_type: local, development, staging, production_
```
wp kit core environment --type=value
```
Sets the WP_ENVIRONMENT_TYPE constant within `wp-config.php`.

### Update Emails
_Options: None_
```
wp kit core update_emails
```
Updates all emails to user-RANDOMSTRING@builtmighty.com for the site and stores the old email addresses for restoration, if needed.

### Reset Emails
_Options: None_
```
wp kit core reset_emails
```
Resets all emails to their original email address.

### Clean Customers
_Options: None_
```
wp kit core clean_customers
```
Removes all WooCommerce customers and their user data.

### Clean Orders
_Options: None_
```
wp kit core clean_orders
```
Removes all WooCommerce orders and their order data.

### Clean Orders
_Options: None_
```
wp kit core clean_orders
```
Removes all WooCommerce orders and their order data.

***

### Get 2FA Code
_username: WordPress username_
```
wp kit security get_secret --username=username
```
Creates a code, for the provided user, to be added to Google Authenticator/1Pass to set up 2FA. Applicable if BUILT_2FA is enabled.

### Enable 2FA
_username: WordPress username_
_code: Code from get_secret_
```
wp kit security setup --username=username --code=value
```
Confirms and finishes 2FA setup for the provided user. Applicable if BUILT_2FA is enabled.

### Reset 2FA
_username: WordPress username_
```
wp kit security reset --username=username
```
Resets 2FA for the user, so that it can be set up again with a new code. Applicable if BUILT_2FA is enabled.

### Approve IP
_username: WordPress username_
_ip: IP Address_
```
wp kit security approve --username=username --ip=value 
```
Adds an approved IP to the approved IP tables and attaches it to a specific user. The specific user isn't important though, as the database is shared across all users. Applicable if BUILT_LOCKDOWN is enabled.

### List Approved
_Option: None_
```
wp kit security approved
```
Retrieve a list of approved IPs. Applicable if BUILT_LOCKDOWN is enabled.

### Remove Approved
_ip: IP Address_
```
wp kit security remove --ip=value
```
Remove an IP from the list of approved IPs. Applicable if BUILT_LOCKDOWN is enabled.