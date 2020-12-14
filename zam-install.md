## Zambia hosting platform setup
### on Amazon AWS:
[This document](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-lamp-amazon-linux-2.html)
is useful to study, as it describes the latest recommended process.  The
latest test was on the Amazon **"Linux 2"** AMI type.
At a minimum, once root access is attained on the machine, type:
 *amazon-linux-extras list*  to see what the latest add-on packages are.
The name of the linux-extras "LAMP kit" may change, and it doesn't give
you everything you need up front.

* amazon-linux-extras install lamp-mariadb10.2-php7.2
* yum install mariadb-server
* yum install httpd
* yum install git-core  *(optional, for direct repo fetches)*

```
 === pre fodder txt ===

# so now we have "httpd", configs: /etc/httpd, conf*
# documentRoot /var/www/html ... stock defaults
systemctl start <various>

# --> moved ssh port to 44 in here, just for yuk, doesnt really matter
# and with a, aws ec2 ... from mist, shut 'er down for the night while watch.

wtf is this "ec2-instance-connect.service" crap, "host key harvesting"?
 runs aws/bin/eic_harvest_hostkeys..
 --> *disabling* : that, and atd, chronyd, rpcbind/.socket, brandbot/.path,
  gssproxy, postfix[!], crond, amazon-ssm-agent [that took a while]...

Go muck in /var/www/html, and hit from mist:   heh, phpinfo() goes for PAGES!

huh.  /etc/my.cnf, points to my.cnf.d ..   data is /var/lib/mysql by def.
 that's under [mysqld], not [mariadb], interesting
 revector to /dev/shm/mysql before starting it... need to create, uid 27/27
internally did: mysql-prepare-db-dir, and whined a lot about "root password"
mysql_secure_installation is indeed a script, deal with it later ... but now,
--> MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| #mysql50#.rocksdb  |
| information_schema |
| mysql              |
| performance_schema |
| test               |
+--------------------+
  aha: it's running.  I see port ::3306 so it's still using that dumb v6 fmt
OR JUST: ...mysqld --pid-file=PID --socket=      [defaults the tcp port!]

Also noted, that mysql.user every entry starts with the concept of SOURCE
 of the connection, thus "lamp-test" was actually 172.16.blah.
maybe want to add --general-log --general-log-file=NAME --> ok, can tail it
mysqld also *really* resists signals; ^C etc don't work, have to kill from
  external, and it goes through a bunch of shutdown hair before dying.

'Nuff for now.

```
