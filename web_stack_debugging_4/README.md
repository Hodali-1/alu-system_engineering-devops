# Web stack debugging 4

Nginx fails many requests under load because its open file limit is too low. The Puppet manifest raises the limit in `/etc/default/nginx` and restarts nginx.

- `0-the_sky_is_the_limit_not.pp`: Puppet manifest that fixes the limit.
