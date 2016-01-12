# Fail2db
## Installation

1. Create a MySQL database called fail2ban
2. Create fail2ban MySQL user to access fail2ban database (needs INSERT, UPDATE, DELETE)
3. Create table by piping fail2db.sql into mysql (mysql -u fail2ban -p fail2ban < fail2db.sql)
4. Edit fail2db and change home path and sql login details at the top of the file.
5. Update Geo IP Database (./fail2db -u)
6. Tell fail2ban to call fail2db by appending to actionban in your action script.

Example for /etc/fail2ban/action.d/iptables.conf

```
actionban = iptables -I fail2ban-<name> 1 -s <ip> -j DROP
            /usr/local/fail2db/fail2db <name> <protocol> <port> <ip>
```