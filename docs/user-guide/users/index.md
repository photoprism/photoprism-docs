# Managing User Accounts

!!! example ""
    [PhotoPrism® Plus](https://www.photoprism.app/editions/#compare) includes a web user interface for account and session management, in addition to the [command-line interface](cli.md) available in all editions.
    If you are running [PhotoPrism® Pro](https://www.photoprism.app/teams/#compare), see [Managing User Accounts](https://www.photoprism.app/pro/kb/roles/) in the Pro Knowledge Base.

You can add, edit, and delete user accounts by navigating to *Settings > Users* as an [Admin](roles.md#admin):

![Screenshot](img/users-2502.jpg){ class="shadow" }

## Adding a New User

![Screenshot](img/users-add-2502.jpg){ class="shadow" }

Usernames of new accounts may only contain standard ASCII characters, so accented letters and non-Latin scripts are not accepted. Existing accounts keep their names.

## Editing User Details

![Screenshot](img/users-edit-2502.jpg){ class="shadow" }

Super admins keep web login, so that they cannot be locked out by mistake. Their *Web Login* switch in the users list and the edit dialog is shown as enabled and cannot be switched off unless their provider is `none`. The account's own login setting applies again once super admin status is removed; switching off *Super Admin* in the edit dialog shows it before you save. To block a super admin account, remove its super admin status first, or set its [provider](cli.md#disabling-login-vs-provider-none) to `none`. In the web interface, either change requires another super admin and is not available for the first admin account; use the [`photoprism users mod`](cli.md#command-options) command instead.

The *MCP* switch next to *WebDAV* controls whether an account can use [MCP](../../developer-guide/api/mcp.md#authorization) to let AI assistants search and browse the library. It is on by default for roles that may use MCP, and has no effect if MCP is [disabled for all users](../../getting-started/config-options.md#feature-flags).

Only [super admins](roles.md#admin) can change the [authentication provider](cli.md#command-options) of another account through the web interface. Their own account is excluded so that they do not accidentally lock themselves out, for example by setting the provider to `none`. Setting the provider to `none` blocks all sign-ins and credentials of an account, including its app passwords and client credentials, whereas [disabling login](cli.md#disabling-login-vs-provider-none) keeps client credentials and WebDAV sync with app passwords available.

## Changing Passwords

Super admins can reset another user's password without knowing the current one. Regular admins can change another user's password only if they know the current password.

![Screenshot](img/users-change-pw-2502.jpg){ class="shadow" }

## Deleting a User

![Screenshot](img/users-delete-2502.jpg){ class="shadow" }

Deleting a user signs the account out on all devices, including its app passwords, and disables it. The account record is intentionally kept for auditing and because pictures, albums, links, and logs may still refer to it. It also prevents users whose account has been deleted by an admin from regaining access by registering again, for example with [OpenID Connect](../../getting-started/advanced/openid-connect.md#deleting-accounts), and allows admins to [restore the account](cli.md#restoring-a-deleted-account). Pictures the user has uploaded are not deleted. [Links](../share/index.md) the user has created keep working until they expire or are deleted.

If you add a user with the *username* of a deleted account as a super admin, that account is restored without asking, including its profile and personal settings, while the details you enter, such as the role, email address, and authentication, replace the previous ones. Regular admins see an error if this would change the password or authentication of the account. For a different person, choose another *username* instead.

## Managing Sessions

You can view and delete active sessions by navigating to *Settings > Users > Sessions* as an [Admin](roles.md#admin):

![Screenshot](img/sessions-2502.jpg){ class="shadow" }

To view session details, click :material-magnify:.
To delete a session, click :material-delete:.

!!! info ""
    When the password or an access setting of an account changes, e.g. its role, PhotoPrism ends its other login sessions and disconnects its [connected apps](../settings/account.md#connected-apps). [App passwords](client-credentials.md#app-passwords) and [client access tokens](client-credentials.md#access-tokens) remain valid and can be deleted separately.
