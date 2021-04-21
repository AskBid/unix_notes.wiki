### [how-to-deploy-a-rails-app-with-passenger-and-apache-on-ubuntu - Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-deploy-a-rails-app-with-passenger-and-apache-on-ubuntu-14-04)

### [Update Code - phusionpassenger](https://www.phusionpassenger.com/library/walkthroughs/deploy/ruby/ownserver/apache/oss/deploy_updates.html)

use only `bundle install`, not used `assets:precompile`
instead of `passenger-config restart-app` I restarted apache with cmd below.
to sum up:
```
cd /var/www/myapp/code
git pull
bundle install
bundle exec rake db:migrate RAILS_ENV=production #not sure needed unless new migrations
sudo systemctl restart apache2
```
----
once deployed to start stop everything simply:
```bash
sudo systemctl start apache2
sudo systemctl stop apache2
sudo systemctl status apache2
```