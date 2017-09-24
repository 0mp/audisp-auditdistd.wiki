# Fixing the communication between Linux auditdistd and FreeBSD auditdistd

## Start auditdistd on Linux when FreeBSD auditdistd is not started yet

```
root@linux:/vagrant/provision/linux# sh run.sh
(14360) [ERROR] Sender functionality is not available.
(14360) [DEBUG][2] Configuration:
(14360) [DEBUG][2]   Global:
(14360) [DEBUG][2]     pidfile: /var/run/auditdistd.pid
(14360) [DEBUG][2]     timeout: 20
(14360) [DEBUG][2]   Sender only, not listening.
(14360) [DEBUG][2]   Hosts:
(14360) [DEBUG][2]     name: freebsd
(14360) [DEBUG][2]       role: sender
(14360) [DEBUG][2]       version: 0
(14360) [DEBUG][2]       localaddr:
(14360) [DEBUG][2]       remoteaddr: tls://192.168.10.11
(14360) [DEBUG][2]       remote: (nil)
(14360) [DEBUG][2]       directory: /var/log/audit/auditdistd
(14360) [DEBUG][2]       compression: 0
(14360) [DEBUG][2]       checksum: 0
(14360) [DEBUG][2]       pid: 0
(14360) [DEBUG][2]       conn: (nil)
(14360) [INFO] Started successfully.
(14361) [DEBUG][1] [freebsd] (sender) Privileges successfully dropped using chroot+setgid+setuid.
(14361) [INFO] [freebsd] (sender) Privileges successfully dropped.
(14361) [INFO] [freebsd] (sender) After wait.
(14361) [INFO] [freebsd] (sender) After init_env.
(14361) [INFO] [freebsd] (sender) 1
(14361) [INFO] [freebsd] (sender) 2
(14361) [INFO] [freebsd] (sender) 3
(14361) [INFO] [freebsd] (sender) 4
(14361) [INFO] [freebsd] (sender) 40
(14362) [DEBUG][1] [TLS sandbox] (client) getsockopt(SO_ERROR) returned error: Connection refused.
(14362) [INFO] [TLS sandbox] (client) 401
(14360) [ERROR] Sandbox process exited ungracefully (pid=14362, exitcode=75).
^C(14360) [INFO] Termination signal received, exiting.
(14360) [INFO] Terminating worker process (adhost=freebsd, role=sender, pid=14361).
```