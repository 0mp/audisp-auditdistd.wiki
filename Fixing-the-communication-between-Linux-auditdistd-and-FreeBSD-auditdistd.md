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

## Start FreeBSD auditdistd and then Linux auditdistd

```
root@linux:/vagrant/provision/linux# sh run.sh
(14393) [ERROR] Sender functionality is not available.
(14393) [DEBUG][2] Configuration:
(14393) [DEBUG][2]   Global:
(14393) [DEBUG][2]     pidfile: /var/run/auditdistd.pid
(14393) [DEBUG][2]     timeout: 20
(14393) [DEBUG][2]   Sender only, not listening.
(14393) [DEBUG][2]   Hosts:
(14393) [DEBUG][2]     name: freebsd
(14393) [DEBUG][2]       role: sender
(14393) [DEBUG][2]       version: 0
(14393) [DEBUG][2]       localaddr:
(14393) [DEBUG][2]       remoteaddr: tls://192.168.10.11
(14393) [DEBUG][2]       remote: (nil)
(14393) [DEBUG][2]       directory: /var/log/audit/auditdistd
(14393) [DEBUG][2]       compression: 0
(14393) [DEBUG][2]       checksum: 0
(14393) [DEBUG][2]       pid: 0
(14393) [DEBUG][2]       conn: (nil)
(14393) [INFO] Started successfully.
(14394) [DEBUG][1] [freebsd] (sender) Privileges successfully dropped using chroot+setgid+setuid.
(14394) [INFO] [freebsd] (sender) Privileges successfully dropped.
(14394) [INFO] [freebsd] (sender) After wait.
(14394) [INFO] [freebsd] (sender) After init_env.
(14394) [INFO] [freebsd] (sender) 1
(14394) [INFO] [freebsd] (sender) 2
(14394) [INFO] [freebsd] (sender) 3
(14394) [INFO] [freebsd] (sender) 4
(14394) [INFO] [freebsd] (sender) 40
(14395) [INFO] [TLS sandbox] (client) 401
(14395) [DEBUG][1] [TLS sandbox] (client) Privileges successfully dropped using chroot+setgid+setuid.
(14395) [DEBUG][1] [TLS sandbox] (client) Privileges successfully dropped.
(14393) [ERROR] Sandbox process killed (pid=14395, signal=13).
^C(14393) [INFO] Termination signal received, exiting.
(14393) [INFO] Terminating worker process (adhost=freebsd, role=sender, pid=14394).
```

```
root@freebsd:/vagrant/provision/freebsd # sh run.sh
(1279) [DEBUG][2] Configuration:
(1279) [DEBUG][2]   Global:
(1279) [DEBUG][2]     pidfile: /var/run/auditdistd.pid
(1279) [DEBUG][2]     timeout: 20
(1279) [DEBUG][2]   Listening on:
(1279) [DEBUG][2]     listen: tls://0.0.0.0:7878
(1279) [DEBUG][2]     conn: 0
(1279) [DEBUG][2]     listen: tls://[::]:7878
(1279) [DEBUG][2]     conn: 0
(1279) [DEBUG][2]   Hosts:
(1279) [DEBUG][2]     name: linux
(1279) [DEBUG][2]       role: receiver
(1279) [DEBUG][2]       version: 0
(1279) [DEBUG][2]       localaddr:
(1279) [DEBUG][2]       remoteaddr: tls://192.168.10.12
(1279) [DEBUG][2]       remote: 0
(1279) [DEBUG][2]       directory: /var/audit/remote/linux
(1279) [DEBUG][2]       compression: 0
(1279) [DEBUG][2]       checksum: 0
(1279) [DEBUG][2]       pid: 0
(1279) [DEBUG][2]       conn: 0
(1279) [INFO] Started successfully.
(1279) [DEBUG][1] Accepting connection to tls://0.0.0.0:7878.
(1279) [INFO] Connection from tls://192.168.10.12 to tls://192.168.10.11.
(1280) [DEBUG][1] [TLS sandbox] (server) Privileges successfully dropped using capsicum+jail+setgid+setuid.
(1280) [DEBUG][1] [TLS sandbox] (server) Privileges successfully dropped.
(1280) [DEBUG][2] [TLS sandbox] (server) SSL_ERROR_WANT_READ
(1280) [DEBUG][2] [TLS sandbox] (server) ssl_recv_tcp_send: start 4 -> 3
(1280) [DEBUG][2] [TLS sandbox] (server) ssl_recv_tcp_send: SSL_read() returned -1
(1280) [DEBUG][2] [TLS sandbox] (server) SSL_ERROR_WANT_READ
(1280) [DEBUG][2] [TLS sandbox] (server) ssl_recv_tcp_send: done 4 -> 3
(1280) [DEBUG][2] [TLS sandbox] (server) ssl_recv_tcp_send: start 4 -> 3
(1280) [DEBUG][2] [TLS sandbox] (server) ssl_recv_tcp_send: SSL_read() returned 0
(1280) [ERROR] [TLS sandbox] (server) SSL I/O error.
(1279) [WARNING] Unable to receive welcome message from tls://192.168.10.12: Socket is not connected.
(1279) [ERROR] Sandbox process exited ungracefully (pid=1280, exitcode=75).
```

## Interrupting Linux auditdistd with SIGINT

`dmesg` shows:

```
[ 2445.756657] auditdistd[14459]: segfault at 8 ip 000055e197f34f9a sp 00007ffc2a0f7bc0 error 4 in auditdistd[55e197f2a000+23000]
```