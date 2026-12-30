# User Management Commands

## Changing a Password

Running the following in a terminal changes the password of an existing user without affecting other account settings, for example if you cannot remember the current password or if there was a problem [configuring the initial admin account](../../getting-started/config-options.md#authentication) (replace `[username]` with the username of the account you want to update):

```bash
photoprism passwd [username]
```

Note that when you use [Docker Compose](../../getting-started/docker-compose.md#command-line-interface) and do not [already have a terminal session open](../../getting-started/docker-compose.md#opening-a-terminal), you must prepend `docker compose exec photoprism` so that the command is executed within the `photoprism` container, for example:

```bash
docker compose exec photoprism photoprism passwd admin
```

This also [applies to other terminal commands](../../getting-started/docker-compose.md#examples), including those listed below.

!!! tldr ""
    The examples in our documentation use the new `docker compose` command by default. If your server does not yet support it, you can still use `docker-compose` or alternatively `podman-compose` on Red Hat-compatible distributions.

## Removing a Password

Changing the authentication of an existing account to a password-less provider like [*OIDC*](../../getting-started/advanced/openid-connect.md) will not remove a previously set password, so it can still be used to log in (optionally also with [2FA](2fa.md)).

If a local password has been set for [such an account](../../getting-started/advanced/openid-connect.md#existing-accounts) and should no longer be used, you can remove it by running the following command [in a terminal](../../getting-started/docker-compose.md#opening-a-terminal):

```bash
photoprism passwd --rm [username]
```

Changing or removing a password ends the login sessions of the account and disconnects its [connected apps](../settings/account.md#connected-apps), while its [app passwords](client-credentials.md#app-passwords) and [client access tokens](client-credentials.md#access-tokens) remain valid. If you use the command above, a running instance applies this once its [session cache](#session-management) expires.

## Managing User Accounts

As an alternative to the [web user interface](index.md), you can [run the following commands in a terminal](../../getting-started/docker-compose.md#command-line-interface) to perform tasks such as adding, viewing, editing and deleting user accounts:

| CLI Command                                 | Description                                  |
|---------------------------------------------|----------------------------------------------|
| `photoprism users ls [search]`              | Searches existing user accounts              |
| `photoprism users legacy [search]`          | Searches legacy user accounts                |
| `photoprism users add [options] [username]` | Adds a new user account                      |
| `photoprism users show [username]`          | Displays user account information            |
| `photoprism users mod [options] [username]` | Modifies an existing user account            |
| `photoprism users rm [username]`            | Removes a user account                       |
| `photoprism users reset --yes`              | Removes all accounts and resets the database |

!!! tldr ""
    Users who experience login problems after upgrading from [development builds](../../getting-started/updates.md#development-preview), or [old releases prior to November 2022](../../known-issues.md#legacy-user-accounts), can run the `photoprism users reset --yes` command to recreate the session and user-management database tables so they are compatible with the current version. We recommend trying [`photoprism auth reset --yes`](#session-management) first, since it is less disruptive. Note that any [client access tokens](client-credentials.md#access-tokens) and [app passwords](../settings/account.md#apps-and-devices) that users may have created will also be deleted and must be recreated. Since this cannot be undone, [create a backup](../backups/index.md) first.

### Command Options

The `users add` and `users mod` commands support these flags to set or change account properties. The list below shows the baseline flags from the public repository and the edition-specific extensions currently provided by Plus and Pro:

| Command Flag                         | Description                                                  |
|--------------------------------------|--------------------------------------------------------------|
| `--name NAME`, `-n NAME`             | full NAME for display in the interface                       |
| `--email EMAIL`, `-m EMAIL`          | unique EMAIL address of the user                             |
| `--password PASSWORD`, `-p PASSWORD` | PASSWORD for local authentication (8-72 characters)          |
| `--role value`, `-r value`           | user account ROLE accepted by the current edition            |
| `--auth PROVIDER`, `-A PROVIDER`     | authentication PROVIDER supported by the current edition     |
| `--auth-id ID`                       | authentication ID e.g. Subject ID or Distinguished Name (DN) |
| `--superadmin`, `--super`            | make user super admin with full access                       |
| `--no-login`, `-l`                   | disable login on the web interface                           |
| `--webdav`, `-w`                     | allow to sync files via WebDAV                               |
| `--disable-2fa`                      | deactivate two-factor authentication                         |
| `--username USERNAME`                | change the login USERNAME (`users mod` only)                 |
| `--upload-path value`, `-u value`    | upload files to this subfolder in Plus and Pro               |
| `--attr ATTRIBUTES`, `-a ATTRIBUTES` | set custom user attributes in Pro                            |
| `--base-path value`, `-d value`      | restrict search to this originals folder in Pro              |

!!! note ""
    Option availability depends on the edition you run. Our Community Edition provides the baseline command set, while PhotoPrism Plus and Pro add more flags and
    account-management capabilities. Use `photoprism users add --help` and `photoprism users mod --help` on your instance to see the exact options supported by that
    build.

Unless they are super admins, accounts for which login is disabled with `--no-login` cannot be used to sign in to the user interface or to authenticate requests to the [REST API](../../developer-guide/api/index.md), not even with an [app password](client-credentials.md#app-passwords). Combined with `--webdav`, they remain available for [WebDAV](../sync/webdav.md) sync with app passwords that have the `webdav` [scope](client-credentials.md#authorization-scopes). Applications that need to read from the REST API without a user login can use an [access token](client-credentials.md#access-tokens) or [client credentials](client-credentials.md#client-credentials).

#### Disabling Login vs. Provider None

To block all sign-ins and credentials of an account, set its authentication provider to `none` with `--auth=none` instead; only the value `none` has this effect. The following table compares both options for an account that signs in with a local password:

| Credential                                                                       | Login disabled (`--no-login`)  | Provider `none` (`--auth=none`) |
|----------------------------------------------------------------------------------|--------------------------------|---------------------------------|
| Password login to the user interface and the REST API                            | Refused                        | Refused                         |
| Password login for WebDAV                                                        | Refused                        | Refused                         |
| [App passwords](client-credentials.md#app-passwords) for the REST API            | Refused                        | Refused                         |
| [App passwords](client-credentials.md#app-passwords) for WebDAV (`webdav` scope) | Accepted, if WebDAV is enabled | Refused                         |
| [Client credentials](client-credentials.md#client-credentials) of the account    | Accepted within their scope    | Refused                         |
| [Connected apps](../settings/account.md#connected-apps)                          | Refused                        | Refused                         |

Disabling login does not block super admins, so that they cannot be locked out by mistake: to block a super admin account, set its provider to `none` or remove its super admin status first with `--superadmin=false`. Once super admin status is removed, the account's login setting applies again, so an account whose login was disabled before cannot sign in from then on.

Either change also ends the sessions of the account and disconnects its apps, while its app passwords and client credentials are kept. If you enable login again with `--no-login=false` or change the provider back with `--auth=local`, they are accepted again, whereas users have to sign in and connect their apps again. [Access tokens](client-credentials.md#access-tokens) that do not belong to an account are not affected by either option, and share links created by the account keep working until they expire or are deleted. As with other changes made through the CLI, a running instance applies them once its [session cache](#session-management) expires.

An account keeps the provider stored for it, including one that the edition you run does not support, for example `ldap` after switching to the Community Edition. Such an account cannot sign in with its password, while its existing sessions, connected apps, app passwords and client credentials keep working, so set its provider to `none` if it should be blocked.

For accounts that sign in with OpenID Connect, setting the provider to `none` is also how you [release the Subject ID](../../getting-started/advanced/openid-connect.md#deleting-accounts) before deleting an account. If registration is enabled, the same person can then sign in again with a new account. To block an account without releasing its Subject ID, disable its login or set its role to `none` instead:

```bash
photoprism users mod --role none [username]
```

### Creating a New Account

The `photoprism users add` command creates a new user account or offers to **restore a previously deleted account** with the same *username* if it exists. For example, you can run the following to add a new admin account with the username "bob" and the password "mysecret":

```bash
docker compose exec photoprism photoprism users add -p mysecret -n "Bob" bob
```

If you do not specify an initial password with the `-p` flag, you will be prompted to enter a password for the new account. When the command offers to restore a deleted account, pass `--restore` to restore it without being asked, for example in a script or when no terminal is attached. Declining the offer or running without a terminal leaves the account deleted and exits with code `1`. Further account properties can be set with the flags listed above.

!!! example ""
    See [Roles and Permissions](roles.md) for the account roles you can set with `--role`, and which of them your edition provides.

### Restoring a Deleted Account

Deleting an account disables it, but does not erase it. When you restore it, the same account becomes available again, including its profile details, such as *About* and *Location*, its personal settings, and its two-factor authentication. Its password is also kept unless you set a new one with the `-p` flag, except for accounts that sign in with [OpenID Connect](../../getting-started/advanced/openid-connect.md), from which a local password is removed. Only the values you specify when restoring it are changed.

An account should therefore only be restored for the same person. To create an account for someone else, choose a different *username*. If you want to reuse the name, rename the old account before you delete it:

```bash
photoprism users mod --username bob-old bob
photoprism users rm bob-old
```

### Viewing Account Details

To view the account properties of a specific user, use the `show` subcommand:

```bash
docker compose exec photoprism photoprism users show bob
```

### Searching User Accounts

To list all existing accounts, you can run the following:

```bash
docker compose exec photoprism photoprism users ls
```

With the `photoprism users ls` command, you can also find specific accounts based on a search term you provide:

```bash
docker compose exec photoprism photoprism users ls bob
```

To display a description and the available options for a command, use the `--help` flag:

```bash
docker compose exec photoprism photoprism users ls --help
```

## Viewing Login Attempts

For security reasons, the authentication logs are not accessible from the web user interface. They can only be viewed in the application service logs or by running the following command in a terminal:

```bash
docker compose exec photoprism photoprism audit logins [username]
```

### Command Options

You can combine it with these flags to change the output format and the maximum number of search results:

| Command Flag | Description                            |
|--------------|----------------------------------------|
| `--md, -m`   | format as machine-readable Markdown    |
| `--csv, -c`  | export as semicolon separated values   |
| `--tsv, -t`  | export as tab separated values         |
| `-n LIMIT`   | LIMIT number of results (default: 100) |

### Example Report

| Client IP  | Username | Realm | Status | Last Login          | Failed At |
|------------|----------|-------|--------|---------------------|-----------|
| 172.19.0.1 | user     | api   | OK     | 2023-02-03 07:17:46 |           |
| 172.19.0.1 | viewer   | api   | OK     | 2023-02-03 07:16:55 |           |
| 172.19.0.1 | admin    | api   | OK     | 2023-02-03 06:55:06 |           |

!!! tldr ""
    Run `photoprism audit reset --yes` to clear all audit logs and reset the database table to a clean state. This cannot be undone, so [create a backup](../backups/index.md) first if you need to keep them.

!!! tldr ""
    To block IP addresses after too many failed attempts, you can [evaluate the logs with Fail2ban](../../getting-started/advanced/fail2ban.md).

## Session Management

You can use the following terminal commands to generate, inspect, and, if necessary, delete access tokens for the authentication of browsers and other clients (including [app passwords](2fa.md#step-3-app-passwords)):

| CLI Command                         | Description                                              |
|-------------------------------------|----------------------------------------------------------|
| `photoprism auth ls [search]`       | Lists currently authenticated users and clients          |
| `photoprism auth add [username]`    | Adds a new authentication secret for client applications |
| `photoprism auth show [identifier]` | Shows detailed information about a session               |
| `photoprism auth rm [identifier]`   | Deletes a session by id or access token                  |
| `photoprism auth reset --yes`       | Resets the authentication of all users and clients       |

In order to grant limited API access to other applications and services, the `photoprism clients add` command lets you generate [OAuth2 client credentials](client-credentials.md#client-credentials) for them, or you can use the `photoprism auth add` command to [generate access tokens](client-credentials.md#access-tokens) with a [limited scope](client-credentials.md#authorization-scopes) and lifetime.

[Learn more ›](client-credentials.md)

!!! note ""
    Changes made with the CLI, such as removing a user or an app password, reach a running instance once its session cache expires, after at most 15 minutes by default ([`PHOTOPRISM_SESSION_CACHE`](../../getting-started/config-options.md#authentication)). To revoke access immediately, use the web interface where available, or restart the instance.

!!! tldr ""
    Should you experience login problems, for example after upgrading from a [previous release](../../release-notes.md) or [development preview](../../getting-started/updates.md#development-preview), we recommend running the `photoprism auth reset --yes` command [in a terminal](../../getting-started/docker-compose.md#command-line-interface) to reset the `auth_sessions` table to a clean state and force a re-login of all users. Note that any [client access tokens](client-credentials.md#access-tokens) and [app passwords](../settings/account.md#apps-and-devices) that users may have created will also be deleted and must be recreated.
