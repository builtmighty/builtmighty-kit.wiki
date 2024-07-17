## About
Different features of the plugin are enabled using constants within `wp-config.php`. There are two reasons for this, 1) wp-config.php isn't tracked within GitHub, so it's not transferred between environments, and 2) some of the features require additional configuration from the developer, and therefore, we only want the developer to be able to enable the features.

## Constants

### WP_ENVIRONMENT_TYPE
_Options: local, development, staging, production_
```
define( 'WP_ENVIRONMENT_TYPE', 'development' );
```
This variable should be set on all sites. It greatly determines how the plugin operates and what options are available. Setting this to local, development, or staging will enable email protection features and plugin disabling. It is also a global, WordPress constant that other plugins can use.

#### Kit Mode (Local, Development, Staging)
Kit mode enables the following:
* Disables external API connections
* Disables indexing
* Sets the "to" address for all emails to developers@builtmighty.com
* Disables the ActionScheduler from running
* Disables, and provides you with a list, of the following plugins: 
> * Akismet
> * Hello Dolly
> * WP Mail SMTP
> * Easy WP SMTP
> * WP Super Cache
> * W3 Total Cache
> * WP Fastest Cache
> * WP Rocket
> * WP-Optimize
> * Contact Form 7
> * Gravity Forms
> * Ninja Forms
> * Mailchimp for WP
> * MailPoet
> * Yoast SEO
> * All in One SEO
> * SEO by Rank Math
> * Wordfence
> * iThemes Security
> * UpdraftPlus
> * BackWPup
> * Duplicator
> * WP Migrate DB
> * WP Migrate DB Pro
> * Social Networks Auto Poster
> * Google Analytics for WordPress
> * PixelYourSite
> * OneSignal
> * Push Engage
> * WP Pusher
> * Webpushr
> * Twilio SMS Notifications
> * WP SMS
> * YITH WooCommerce SMS Notifications
> * Zendesk Chat
> * Tawk.to Live Chat
> * WP Live Chat Support

### BUILT_ENDPOINT
_Options: Any string_
```
define( 'BUILT_ENDPOINT', 'access' );
```
This constant sets the custom log in endpoint for the site. If this is not set, the feature will not be enabled. If set, the new login will be the second parameter, and any attempts to access wp-admin or wp-login.php, while not logged in, will send the user to the home page. For example, settings the above would make the log in URL: `https://builtmighty.com/access`.

### BUILT_ACCESS
_Options: Boolean (true/false)_
```
define( 'BUILT_ACCESS', true );
```
This constant disables access to the site unless the user is logged in. If the user is not logged in, the user will be redirected to builtmighty.com. The login URL is still accessible, either the custom or default, but no other URLs are accessible. If you want to provide access to the site to a user without having them login, you can add the query parameter bypass=true to any URL and it'll grant the user one hour of access across the site, for example: `https://builtmighty.com/?bypass=true`.

### BUILT_2FA
_Options: Boolean (true/false)_
```
define( 'BUILT_2FA', true );
```
If this is set to true, then two-factor authentication is enabled and required for all administrators. Upon logging in initially, all admins will be forced to set up two-factor authentication.

### BUILT_2FA_SETTINGS
_Options: Boolean (true/false)_
```
define( 'BUILT_2FA', true );
```
This variable turns on two-factor authentication for all sensitive settings on the site, which means admins with two-factor authentication set up must provide an authentication code to view the settings. Additional blocked/sensitive settings can be set within the Built Mighty menu, which is only accessible by users with @builtmighty.com or @littlerhino.io email addresses.

### BUILT_LOCKDOWN
_Options: Boolean (true/false)_
```
define( 'BUILT_LOCKDOWN', true );
```
If set to true, then only approved IPs (approved by two-factor authentication, other admins, or CLI commands) can access the site.