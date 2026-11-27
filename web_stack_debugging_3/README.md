# Web stack debugging 3

Uses strace to find why Apache returns a 500 error on a WordPress site (a typo, `phpp` instead of `php`, in `wp-settings.php`), and fixes it with Puppet.

- `0-strace_is_your_friend.pp`: Puppet manifest that corrects the typo.
