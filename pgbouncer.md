##PGBouncer
PGBouncer is an important part of this setup. In this case, PGBouncer should be installed, configured and used on the client side.
For using PGBouncer:
* Install pgbouncer. On a server wth the PostgresPURE repo available, you can use yum install pgbouncer.
* Edit the pgbouncer config file. For PostgresPURE distribution, this is on /etc/pgpure/pgbouncer/conf/pgbouncer.conf
** Add or modify a line like (where CLUSTERDNS is the dns A record on which all ip addresses of all clusternodes are registered):
**: * = host=CLUSTERDNS port=5432
* become pgbouncer user and start pgbouncer
*: sudo -u pgbouncer /usr/pgpure/pgbouncer/bin/pgbouncer -d /etc/pgpure/pgbouncer/conf/pgbouncer.conf