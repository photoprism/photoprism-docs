# Using Fail2ban

[Fail2ban](https://github.com/fail2ban/fail2ban) is a tool that monitors log files and blocks IP addresses after too many failed sign-ins. This guide shows how to use it with PhotoPrism if you run it with [Docker](../docker-compose.md) on a Linux server. Using it is optional.

!!! note ""
    The log format described here is available since our [December 23, 2026 release](../../release-notes.md#december-23-2026) and is the same in all editions.

## Log Format

Each sign-in is logged in one line that starts with the IP address of the client and ends with the result:

```
time="2026-12-25T12:39:17Z" level=error msg="audit: 203.0.113.7 › session sess6zkfd6ik › login as 'admin' › invalid password"
time="2026-12-25T12:39:17Z" level=warning msg="audit: 203.0.113.7 › session sess0gtf0fro › login as 'nobody' › account not found"
time="2026-12-25T12:39:17Z" level=error msg="audit: 203.0.113.7 › webdav › login as 'admin' › invalid credentials"
time="2026-12-25T12:39:17Z" level=info msg="audit: 203.0.113.7 › session sesshmzxdqz1 › login as 'admin' › succeeded"
```

For [WebDAV](../../user-guide/sync/webdav.md) and [client credentials](../../user-guide/users/client-credentials.md#client-credentials), `webdav` or `oauth2` is logged instead of the session.

## Client Addresses

If you use a [reverse proxy](../proxies/traefik.md), first make sure that the logs show the IP addresses of your users and not the address of the proxy. Otherwise, Fail2ban would block the proxy and thus everyone. If necessary, add the address of your proxy to the [trusted proxies](../config-options.md#networking).

## Filter

Create the file `/etc/fail2ban/filter.d/photoprism.conf` with the following content:

```ini
[Definition]
failregex = ^(?:\{"log":")?time=\\?"[^"\\]*\\?" level=(?:warning|error) msg=\\?"audit: <ADDR> › (?:session \w+|webdav|oauth2) › (?:login|confirm password)(?: as '[^']*')? › (?:[^›]+ › )*(?:invalid (?:password|credentials|passcode|client id|client secret)|account not found|LDAP Result Code 49\b)
```

It only counts results that indicate wrong credentials. Errors reported by an [OpenID Connect](openid-connect.md) provider, for example, are not included, since they can have other causes.

You can test the filter with the logs of your container, where `photoprism` is the container name:

```bash
sudo fail2ban-regex "$(docker inspect --format '{{.LogPath}}' photoprism)" /etc/fail2ban/filter.d/photoprism.conf
```

## Jail

Then create the file `/etc/fail2ban/jail.d/photoprism.conf`. This example blocks an address for one hour after 5 failed attempts within 10 minutes:

```ini
[photoprism]
enabled  = true
filter   = photoprism
backend  = auto
logpath  = /var/lib/docker/containers/*/*-json.log
maxretry = 5
findtime = 10m
bantime  = 1h
action   = iptables-allports[name=photoprism, chain=DOCKER-USER]
```

The path applies to the default `json-file` [logging driver](https://docs.docker.com/engine/logging/configure/). The `DOCKER-USER` [chain](https://docs.docker.com/engine/network/packet-filtering-firewalls/) is required because Docker forwards connections to containers without passing them through the rules for the server itself. With this setting, a blocked address can no longer reach any container on the server. If your reverse proxy runs directly on the server instead of in a container, use `chain=INPUT`.

Since containers get a new log file when they are recreated, for example during an update, reload Fail2ban afterwards. The same command activates your configuration:

```bash
sudo fail2ban-client reload
```

You can view the blocked addresses and unblock them if needed:

```bash
sudo fail2ban-client status photoprism
sudo fail2ban-client set photoprism unbanip 203.0.113.7
```
