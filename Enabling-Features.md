## About
Different features of the plugin are enabled using constants within `wp-config.php`. There are two reasons for this, 1) wp-config.php isn't tracked within GitHub, so it's not transferred between environments, and 2) some of the features require additional configuration from the developer, and therefore, we only want the developer to be able to enable the features.

## Constants

### WP_ENVIRONMENT_TYPE
_Options: local, development, staging, production_
```
define( 'WP_ENVIRONMENT_TYPE', 'development' );
```
This variable should be set on all sites. It greatly determines how the plugin operates and what options are available. Setting this to local, development, or staging will enable email protection features and plugin disabling. It is also a global, WordPress constant that other plugins can use.

#### Development Mode (Local, Development, Staging)