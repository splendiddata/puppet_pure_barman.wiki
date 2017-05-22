PGBouncer is an important part of this setup. In this case, PGBouncer should be installed, configured and used on the client side.
For using PGBouncer:
* Install pgbouncer. On a server wth the PostgresPURE repo available, you can use yum install pgbouncer.
* Edit the pgbouncer config file. For PostgresPURE distribution, this is on /etc/pgpure/pgbouncer/conf/pgbouncer.conf
    * Add or modify a line for database connection.
    * set hostname= to the DNS A-record that was used for registering all IPs of all cluster database servers ($pure_repmgr::dnsname, in the example below, this is testdb2.test).
* Start pgbouncer
    cd /etc/pgpure/pgbouncer/conf/pgbouncer.conf ; sudo -u pgbouncer /usr/pgpure/pgbouncer/bin/pgbouncer -d pgbouncer.conf
# Example config
    [databases]
    postgres = host=testdb2.test port=5432 user=postgres
    * = host=testdb2.test port=5432
    
    [pgbouncer]
    listen_port = 5432
    listen_addr = 127.0.0.1
    auth_type = trust
    auth_file = pgbouncer.auth
    admin_users = postgres
    logfile = /var/log/pgpure/pgbouncer/pgbouncer.log
    pidfile = /var/run/pgbouncer/pgbouncer.pid
    user=pgbouncer
# Example auth
    "postgres" ""