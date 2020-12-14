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
<!--
## 201209:  trying to vaguely put the pieces together

## apache note(s) for later..
ooh: Had to run "mandb" to make man-index pick up, say, "-k httpd"
disable ipv6 listen?
 some blog sez: do "listen 0.0.0.0:80" instead of "listen 80"

rc.local also needs to be +x, thats why it didnt run, now it's ok
 won't get too hairy on lockdown/disable here, it's a test box for now
 but if someone else wants to poke at it, we can let that.. change the relay

## 201209: okay, trying totally generic restart on web/php/sql.
 config: nothing different in httpd / php-fpm
 config: datadir changed in my.cnf.d/whatever, keep it volatile
nothing present in dbdir: fail, wants empty datadir at least extant
already-initialized present: fail, prepare-db-dir wouldnt run
  this shit is awfully picky, why doesnt it just follow on to what's there
  I *was* running this as root...
okay, needs empty dir already chown/chgrp: *now* it starts, and populates.
 so now it's listening on *: 3306 *and* the lcl socket.  Whatever
 we won't want that in production I imagine, just lcl
Playing with "grant" : looks like host wildcard is "%"
 effectively it's doing::
   INSERT INTO user (Host,User,Password)
   VALUES('localhost','my_user',PASSWORD('my_pass'))
 and then fiddling with privileges.

Want to ultimately fetch Zam from its freshest repo:  yum install git-core
 git clone ... yup, got a tree.  -> that'll created "zambiademo"
and in Install/, there's EmptyDbase.dump to source
  or the more fleshed-out sample/demo ones

... installed ... per the Doc/INSTALL thing, more or less; side-trip to create
a different sql user that's not root and can romp in "zambiademo" but little
else.  Once the tables are created etc an even less powerful user could do.
"zam" can also mess with "classicmodels" if we want to tutorial...

--> up to the point where I could hit it with a browser, relayed, but the
php chokes on "timezone" crap it got from ../db_name.php
 [which gets resolved VERY interestingly across a symlink to zam/]

PO confirms: "that's significant progress"   ... nite ...
============================

## 201210:  looking at the zam adduser script, among others..
HOLY SHIT :: php *can* reach directly outside of DocumentRoot, at the very
 least on a "require" to pull in definitions.  Meep.
So we could totally write a show-me-any-file handler.


## 201211...  still seeing these stupid errors, as mailed to PO, from
 [1]-  4652 Running           tail -n 45 -f /var/log/httpd/access_log &
 [2]+  5996 Running           tail -n 45 -f /var/log/php-fpm/www-error.log 
 plus usual journalctl -f.

PO sez, about timezones:
 https://dba.stackexchange.com/questions/120945/how-do-i-resolve-this-error-error-1298-hy000-unknown-or-incorrect-time-zone
which suggests mysql_tzinfo_to_sql /usr/share/zoneinfo [/*...] to load
 timezone names into some piece of mysql.* via stdin  -D mysql .
--> I think I have that ok now, mysql -> "Eastern", php -> "EST" works

aha: need to install php-xml, apparently..
  how the f do I see its files?
  aha: yumdownloader, needs proxy up..
  rpm2cpio THING | cpio -it, etc
would install shit like /usr/lib64/php/modules/dom.so  ... so yeah.
  also /etc/php.d/20-dom.ini
so, --> installed it, now let's look around.. dom.ini: "extension=dom"  bfd
  it also brought along libxslt-whatever.amzn2.x86_64 too
  still err, have to stop php-fpm and let it restart??
yes, apparently that gets past the class DOMDocument or DomDocument or wha,
 but now we're on to the next stupid error, undef mb_ereg_replace() in XSLT
-> now have to install php_mbstring too, arrgh ... stop/start php-fpm again
  amzn's "LAMP php kit" really left out some things, didn't it.

YOW!  Got the login page!  now what...
 browser with js: aha, the "mark of Zambia" logo
 Demo db did create a couple of sample users, so... log in:
  1001 initialPW   staffComp:  permroleid 1,2,12 == admin, staff, senior
  1002 initialPW  participantComp:  permroleid 3 == prog-participant
 via select * from PermissionRoles;
 -> SQL tables are *case-sensitive*!!  everything else isn't.
But what is the actual *userid* ?? not obvious from sample users csv..
ah, they're not in there yet, only "1" and "2" and pw not obvious either.
 scripts/add_zambia_users depends on various hard relpaths, esp. db_name ??
Now I can log in as 1001/initialPW ... and, barf again!  no Phase set up,
  no 'zambiademo.Phases' table yet.  Now, how do you admin that if you can't
  log in as admin in the first place??  heh

I appreciate that all the scripty-stuff is loaded from local, I wish more
 entities would do that instead of calling out to jquery and shit.

Silly hack: changed root db account to something else:
  update user SET User = 'god' where  user = 'root' ;
and it worked!  didnt donk password access, so pw hashing is independent.


## ooh, PHP filesystem access maybe:
 see documentation for security issues.  The alternate is to use the
 ; cgi.force_redirect configuration below
 ; http://php.net/doc-root
  doc_root =
# and later,
 ; cgi.force_redirect is necessary to provide security running PHP as CGI under
 ; most web servers.  Left undefined, PHP turns this on by default.  You can
 ; turn it off here AT YOUR OWN RISK
 ; **You CAN safely turn this off for IIS, in fact, you MUST.**
 ; http://php.net/cgi.force-redirect
 ;cgi.force_redirect = 1
# but if it supposedly self-sets to enabled, why could  see rc.local?
#  Need to muck around in /etc/php.ini in general and check that..
#  maybe wire db_names.php location to *completely* outside web tree?
-->  using cat.php?arg=/etc/adjtime, tiny file
  nope, setting doc_root and kill/restart didnt change all-access.


## dhclient keeps periodically doing queries, which is probably why I fell
## off the net after gunning it down...  -> web ::
 /latest/meta-data/network/interfaces/macs/0e:87:69:43:7c:1d/local-ipv4s
(UNKNOWN) [169.254.169.254] 80 (?) open
HTTP/1.0 200 OK
Accept-Ranges: bytes
Content-Length: 12
Content-Type: text/plain
Date: Fri, 11 Dec 2020 17:27:54 GMT
Last-Modified: Thu, 10 Dec 2020 13:30:00 GMT
Connection: close
Server: EC2ws

172.31.26.81



noted later: after fixing "Phases" -> "phases", only lowercase table..
  I can actually navigate in Lynx, no js really needed for the basics.

## /etc/php.ini ::
; http://php.net/open-basedir   <-- empty by default, cat.php /etc/passwd
;open_basedir =
; open_basedir = "/var/www/html"  <-- prevented access to shm-based zam/
; open_basedir = "/dev/shm/zam" <-- stopped zambia from working cuz ../db_*
; open_basedir = "/dev/shm"  <-- let zambia work, no /etc/read-a-file, and
;    HTML under the rest of the webroot is still available too.


## excerpt from /etc/my.cnf.d/mariadb-server.cnf ...
# datadir=/var/lib/mysql
# _H* : keep it volatile during early play
datadir=/dev/shm/mysql
# while here, try this as another way to deal with the Phases problem:
#  lower-case-table-names=1  <-- *Nope*, can't do AFTER tables exist!



TF::
expl a whole new world:  lamp playing, mariadb, php-outside-DocumentRoot
 changed "root" to "god" with my own UPDATE statement in mysql.users
PHP all-filesystem:  php.ini open_basedir, stop/restart php-fpm
and Phases/phases,  mysqld --lower-case-table-names  heh
  could add to systemd invocation?

TF::
recaptcha.sucks : oh, I was killing the googleanalytics *tracking* shit
I punt googlesyndication,  googletagservices
captcha.com: botdetect, non-slurping?

# noting, for manual fix of Phases maybe:
We can rename a table using the ALTER TABLE statement as follows:
  ALTER TABLE old_table_name
  RENAME TO new_table_name;
The ALTER TABLE statement can rename a temporary table while the
RENAME TABLE statement cannot.
-->
