![](https://p19.f3.n0.cdn.getcloudapp.com/items/NQuvEepO/68747470733a2f2f636c2e6c792f3038335a31723358323331462f646f776e6c6f61642f496d616765253230323031372d30352d32332532306174253230322e31362e3035253230414d2e706e67.png?v=c6b67635a93a2309b8e90953c1466713)

# Welcome to the Built Mighty Kit

> This plugin is the all-around kit for Built Mighty client sites. From defining a new login endpoint for security, to protect wp-login from bot attacks, to adding two-factor authentication for admins, to disabling email sending on development sites, this plugin should provide you with the tools for a happy, healthy environment. If you have additional tools you'd like to see added, please either open an issue or contact one of the lead devs by tagging '@lead-dev-team' on Slack.

- - - -

##  Quick Start:
- Install [Docker](https://docs.docker.com/engine/installation/)
- Clone [**TUGBOAT**](https://github.com/bryanlittlefield/TUGBOAT) into an empty directory using : `git clone https://github.com/bryanlittlefield/TUGBOAT .`
- Update to `.env` to configure the Environment to your liking
- Using a terminal, navigate to the directory you cloned TUGBOAT into and run `docker compose up -d`
- Visit `127.0.0.1` or your Remote IP/FQDN `xxx.xx.xx.xxx` | The web root is located locally in `/var/www/html` of your TUGBOAT directory by default. This will sync into your virtual environment
- Happy Coding!:beers:
> More advanced access and configurations below.

- - - -


## Helpful Articles:

### [Access the Web Container](https://github.com/bryanlittlefield/TUGBOAT/wiki/TUGBOAT:-Accessing-the-Web-Container-via-SSH,-VS-Code:-Docker-Extension,-or-SFTP)
> The Web Container is where you will run things like `npm`, `composer`, `php`, `laravel-mix`, `wp-cli`, etc

### [Connect to PhpMyAdmin](https://github.com/bryanlittlefield/TUGBOAT/wiki/TUGBOAT:-Connect-phpmyadmin)
> You can access the DB quickly using PhpMyAdmin in TUGBOAT.

### [Access to Mailhog](https://github.com/bryanlittlefield/TUGBOAT/wiki/TUGBOAT:-Access-to-Mailhog)
> By default TUGBOAT includes a mailcatcher called Mailhog to capture emails sent by the env.