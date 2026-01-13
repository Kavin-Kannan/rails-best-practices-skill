# Use asset_host for production server

**Concept Source**: Based on practices from [rails-bestpractices.com](https://rails-bestpractices.com/posts/2010/07/31/use-asset_host-for-production-server/)

**Original Article Date**: 31 Jul 2010

**Original Author**: Richard Huang

**Note**: This practice is rewritten in our own words based on the concept. The practice itself 
is a fact about Rails behavior and community knowledge.

## Description

According to one of the Yahoo's best practices for speeding up your web site, use cookie-free domains for components, we should define different domain for application and assets, that make your assets load faster.

It's easy in rails, just enable the asset_host on production environment configuration file.

    config.action_controller.asset_host = "http://assets.rails-bestpractices.com"

Then you should create an asset server configuration on your web server, I give you the example of nginx here.

    server {
        listen 80;
        server_name assets.rails-bestpractices.com;
        root /var/www/rails-bestpractices.com/production/current/public;
    }

So after you restart your server and redeploy your application, you will see all the images, stylesheets and javascripts are loaded from assets.rails-bestpractices.com without cookies.

This is what the rails-bestpractices.com website did.

## Why

[Reasons and benefits - to be extracted from article content]

## Bad Example

[Bad example - to be extracted from article content]

## Good Example

[Good example - to be extracted from article content]

## Related Practices

[Related practices - to be identified]

## Tags

performance, assets
