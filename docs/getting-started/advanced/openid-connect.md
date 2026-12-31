# Single Sign-On via OpenID Connect

[OpenID Connect (OIDC)](../../developer-guide/api/oidc.md) allows users to log in and optionally register through an external identity provider instead of manually entering a username and password:

![oidc-login](../../developer-guide/api/img/oidc-login.jpg){ class="shadow" }

## Config Options

| Environment              | CLI Flag        | Default                      | Description                                                                                         |
|--------------------------|-----------------|------------------------------|-----------------------------------------------------------------------------------------------------|
| PHOTOPRISM_OIDC_URI      | --oidc-uri      |                              | issuer `URI` for single sign-on via OpenID Connect, e.g. https://accounts.google.com                |
| PHOTOPRISM_OIDC_CLIENT   | --oidc-client   |                              | client `ID` for single sign-on via OpenID Connect                                                   |
| PHOTOPRISM_OIDC_SECRET   | --oidc-secret   |                              | client `SECRET` for single sign-on via OpenID Connect                                               |
| PHOTOPRISM_OIDC_SCOPES   | --oidc-scopes   | openid email profile address | client authorization `SCOPES` for single sign-on via OpenID Connect                                 |
| PHOTOPRISM_OIDC_PROMPT   | --oidc-prompt   |                              | authorization `PROMPT` for single sign-on via OpenID Connect (login, select_account, consent)       |
| PHOTOPRISM_OIDC_PROVIDER | --oidc-provider |                              | custom identity provider `NAME`, e.g. Google                                                        |
| PHOTOPRISM_OIDC_ICON     | --oidc-icon     |                              | custom identity provider icon `URI`                                                                 |
| PHOTOPRISM_OIDC_REDIRECT | --oidc-redirect |                              | automatically redirect unauthenticated users to the configured identity provider                    |
| PHOTOPRISM_OIDC_REGISTER | --oidc-register |                              | allow new users to create an account when they sign in with OpenID Connect                          |
| PHOTOPRISM_OIDC_LOGOUT   | --oidc-logout   |                              | end the provider session on sign-out via OpenID Connect RP-initiated logout                         |
| PHOTOPRISM_OIDC_USERNAME | --oidc-username | preferred_username           | preferred username `CLAIM` for new OpenID Connect users (preferred_username, name, nickname, email) |
| PHOTOPRISM_OIDC_WEBDAV   | --oidc-webdav   |                              | allow new OpenID Connect users to use WebDAV when they have a role that allows it                   |
| PHOTOPRISM_DISABLE_OIDC  | --disable-oidc  |                              | disable single sign-on via OpenID Connect, even if an identity provider has been configured         |

!!! note ""
    Your PhotoPrism instance and the [OpenID Connect Identity Provider (IdP)](#identity-providers) must be accessible **via HTTPS** and have valid TLS certificates configured for it. Please also make sure that the hostname in the [Redirect URL](#redirect-url) configured on the IdP matches the [Site URL](../../getting-started/config-options.md#site-information) used by PhotoPrism. Single sign-on via OIDC can otherwise not be enabled.

## Identity Providers

To allow users to log in via OIDC, you can either set up and use a self-hosted identity provider such as [ZITADEL](https://zitadel.com/docs/self-hosting/deploy/compose) or [Keycloak](https://www.keycloak.org/), or choose a public authentication service such as those provided by [Google](https://developers.google.com/identity/openid-connect/openid-connect), [Microsoft](https://entra.microsoft.com/), [GitHub](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/creating-an-oauth-app), or [Amazon](https://developer.amazon.com/apps-and-games/login-with-amazon).

Single sign-on can then be configured automatically through your identity provider's `/.well-known/openid-configuration` [service discovery endpoint](https://developer.okta.com/docs/concepts/auth-servers/#discovery-endpoints-org-authorization-servers), for example:

- [https://accounts.google.com/.well-known/openid-configuration](https://accounts.google.com/.well-known/openid-configuration){:target="_blank"}

### Issuer URI

The [Issuer URI](#config-options) in your configuration must match the `issuer` value returned by the [`/.well-known/openid-configuration`](https://accounts.google.com/.well-known/openid-configuration){:target="_blank"} endpoint of your [OpenID Connect Identity Provider (IdP)](#identity-providers), for example `https://accounts.google.com` if you use Google for authentication.

!!! note ""
    You may not modify the URI in any way, e.g. by adding or omitting slashes at the end. If the values do not match, the validation will fail and users cannot be redirected to your provider's login page. For security reasons, only a generic error message is displayed in this case.

### Redirect URL

The Redirect URL that must be [specified when registering a new client](../../developer-guide/api/img/redirect-url-example.jpg) with an [Identity Provider](#identity-providers) is as follows, where `{hostname}` must be replaced by the hostname in the [Site URL](../../getting-started/config-options.md#site-information), e.g. configured via `PHOTOPRISM_SITE_URL`:

```
https://{hostname}/api/v1/oidc/redirect
```

!!! note ""
    Note that both the [Site URL](../../getting-started/config-options.md#site-information) configured for your instance and the Redirect URL must start with `https://` and that their hostnames must match, as the [use of secure connections](../../getting-started/using-https.md) is a strict requirement for OpenID Connect.

PhotoPrism normalizes the configured Site URL before comparing it against the Redirect URL, so the default port for the URL scheme (`:443` for `https`, `:80` for `http`) is stripped automatically. Registering the Redirect URL with or without an explicit default port produces the same value, e.g. `https://example.com/api/v1/oidc/redirect` and `https://example.com:443/api/v1/oidc/redirect` are equivalent.

## Authorization Prompt

By default, PhotoPrism does not ask your [Identity Provider](#identity-providers) for anything in particular when a
user clicks the sign-in button. This keeps single sign-on seamless: if the user still has a session with the provider,
they are signed in silently as the same account.

That is usually what you want, with one exception. When an account is not permitted to use your instance, clicking the
sign-in button again silently returns the same identity, and the user has no way to choose a different account without
manually signing out of the provider first.

Setting `PHOTOPRISM_OIDC_PROMPT` changes this by sending the OpenID Connect `prompt` parameter with the authorization
request:

| Value            | Effect                                                                      |
|------------------|-----------------------------------------------------------------------------|
| `login`          | The provider asks for credentials again, even if a session already exists   |
| `select_account` | The provider shows its account chooser so a different account can be picked |
| `consent`        | The provider shows its consent screen again                                 |

You can combine values by separating them with a space, for example `PHOTOPRISM_OIDC_PROMPT="login consent"`.

!!! note ""
    The value `none` is not accepted, as it would suppress the provider's own sign-in screen and break interactive logins. Any value that is not recognized is ignored, and sign-in continues as if no prompt had been configured.

## Session Lifetime

Sessions created by signing in with OpenID Connect expire **24 hours** after sign-in, regardless of activity. The [`PHOTOPRISM_SESSION_MAXAGE` and `PHOTOPRISM_SESSION_TIMEOUT`](../config-options.md#authentication) options do not apply to them.

This is intentional: your [Identity Provider](#identity-providers) has no way to notify PhotoPrism when it ends a session or disables an account, so PhotoPrism asks the provider once a day to confirm that the user is still authenticated.

When a session expires, users are taken to the login page. If they still have a session with the provider, clicking the sign-in button signs them in again without asking for credentials, unless an [authorization prompt](#authorization-prompt) such as `login` has been configured.

## Single Sign-Out

Signing out of PhotoPrism ends the PhotoPrism session. It does **not** end the session a user has with your
[Identity Provider](#identity-providers), so clicking the sign-in button again signs them straight back in.

Set `PHOTOPRISM_OIDC_LOGOUT` to `"true"` to also end the provider session on sign-out, using
[RP-initiated logout](https://openid.net/specs/openid-connect-rpinitiated-1_0.html). The next sign-in then asks for
credentials again. Users who sign in with a local password are not affected by this option.

Two things are required on the provider side:

1. Your provider must advertise an `end_session_endpoint` in its
   [`/.well-known/openid-configuration`](#identity-providers) document. PhotoPrism reads it from there — there is no
   logout URL to configure. If the provider advertises none, sign-out stays local.
2. The provider's client must have the **post-logout redirect URI** registered. PhotoPrism sends users back to its own
   login page, where `{hostname}` must be replaced by the hostname in the [Site URL](../../getting-started/config-options.md#site-information):

    ```
    https://{hostname}/library/login
    ```

    Depending on the provider, you can register that URL, or a wildcard for the same host such as
    `https://{hostname}/*`.

!!! danger ""
    If the post-logout redirect URI has not been registered, the provider rejects the request with an error such as *"Invalid redirect uri"*, the provider session is **not** ended, and the user is left on an error page of the provider instead of the PhotoPrism login page. Register the URI before enabling this option.

!!! note ""
    Sign-out is initiated by PhotoPrism. The provider-initiated back-channel and front-channel logout profiles are not part of this feature.

## Preferred Username

When a new user signs in with OpenID Connect[^1], their preferred username may already be registered. In this case, a random 6-digit number is appended to resolve the conflict.

The config option `PHOTOPRISM_OIDC_USERNAME` allows you to change the [preferred username](#config-options) claim for new accounts from `preferred_username` to `name`, `nickname` or verified[^2] `email`. The other claims are used as fallback if no value is returned for the configured claim. Names are changed to lowercase so that, for example, "John Doe" becomes "john.doe".

[Learn more ›](#can-i-configure-a-custom-claim-for-the-preferred-username)

### Microsoft Entra ID

The userinfo endpoint of [Microsoft Entra ID](https://entra.microsoft.com/) does not return a `preferred_username`. PhotoPrism therefore takes claims that are missing there from the ID token, which contains the `preferred_username` if the `profile` scope is requested, as is the case by default. It usually is the sign-in name of the user, e.g. `jane.doe@example.com`, from which the username `jane.doe` is generated for a new account. Existing accounts keep their usernames.

## Profile Details

PhotoPrism updates the profile of a user with the details from your [Identity Provider](#identity-providers) each time they sign in with OpenID Connect. Details that the provider does not send remain unchanged:

| Details                                        | Updated When Signing In                                    |
|------------------------------------------------|------------------------------------------------------------|
| Display name, given name, and family name      | Yes, unless the user has changed the name in PhotoPrism    |
| Email                                          | Yes, if the provider has verified the address[^2]          |
| Nickname, website, profile URL, and birth date | Yes                                                        |
| Location and country                           | Yes, if the provider supports the `address` scope          |
| Language and time zone                         | Yes                                                        |
| Profile picture                                | Only if the user does not have one yet                     |
| Username                                       | No, it is only set for [new accounts](#preferred-username) |

Except for the name and profile picture, changes that users make in their [account settings](../../user-guide/settings/account.md) are therefore replaced at the next sign-in if the provider sends a different value. We recommend changing such details with the provider instead.

The country can be a two-letter code such as `DE` or a name such as `Germany`. If PhotoPrism does not recognize it, the country remains unchanged.

Which details are sent depends on the provider and on the requested scopes, which you can change with `PHOTOPRISM_OIDC_SCOPES`.

## Existing Accounts

[Super admins](../../user-guide/users/roles.md) can manually connect existing user accounts[^3] under [*Settings > Users*](../../user-guide/users/index.md) by changing the authentication to *OIDC* and then setting the *Subject ID* to match the account identifier from the configured [Identity Provider](#identity-providers):

![Edit Dialog](../../developer-guide/api/img/oidc-subject.jpg){ class="shadow" }

The *Edit Account* dialog may additionally contain a text field for the *Issuer* URL. It does not need to be entered manually as it is set automatically after the first login.

Alternatively, you can [run the following command](../../user-guide/users/cli.md#command-options) in [a terminal](../../getting-started/docker-compose.md#opening-a-terminal) to allow authentication via *OIDC* and set a *Subject ID* to connect existing accounts:

```bash
photoprism users mod --auth=oidc --auth-id=[sub] [username]
```

[Learn more ›](../../user-guide/users/cli.md#command-options)

### Passwords

Changing the authentication of an account to *OIDC* does not remove a previously set password, so that it can still be used to log in (optionally also in combination with [2FA](../../user-guide/users/2fa.md)).

If a [local password](../../user-guide/users/cli.md#changing-a-password) has been set for an account, you can remove it by running the following command [in a terminal](../../user-guide/users/cli.md#removing-a-password):

```bash
photoprism passwd --rm [username]
```

[Super admins](../../user-guide/users/roles.md#admin) can alternatively set the account password to a long random value through the [Admin Web UI](../../user-guide/users/index.md#changing-passwords) or [CLI](../../user-guide/users/cli.md#changing-a-password) to effectively prevent local authentication.

[Learn more ›](../../user-guide/users/cli.md#removing-a-password)

### Deleting Accounts

Deleted accounts remain linked to the *Subject ID*, so logging in via *OIDC* is no longer possible and no new account can be registered for the same *Subject ID* either. This is intentional, since users whose account has been deleted by an admin could otherwise regain access by registering again if [`PHOTOPRISM_OIDC_REGISTER`](../config-options.md#authentication) is enabled.

If you wish to change the connected user account or create a new account instead, you must therefore [change the authentication](../../user-guide/users/index.md#editing-user-details) of the old account e.g. to *None* before [deleting it](../../user-guide/users/index.md#deleting-a-user):

```bash
photoprism users mod --auth=none [username]
```

Only do this if the user should be able to sign in with another account or register again.

To restore a previously deleted account, admins can run the [`photoprism users add`](../../user-guide/users/cli.md#restoring-a-deleted-account) command with the same *username*. You will then be asked if you want to restore the account, which remains linked to the *Subject ID*. If you add the user again through the [Admin Web UI](../../user-guide/users/index.md#deleting-a-user) instead, the account is restored without asking, and the details you enter, including the *Authentication*, replace the previous ones.

[Learn more ›](../../user-guide/users/cli.md#creating-a-new-account)

## Frequently Asked Questions

### Is it possible to set a default role for new OIDC users?

For security reasons, our [Personal Editions](https://www.photoprism.app/editions/#compare) currently default to the [Guest](../../user-guide/users/roles.md#guest) role, which admins can then upgrade after checking the eligibility of newly registered accounts. If you run our [Pro Edition](https://www.photoprism.app/teams/#compare) in a trusted corporate network with appropriate security measures - including for the OIDC provider - [it can be configured](https://www.photoprism.app/pro/kb/config-options/) to give new accounts a higher authorization level by default.

Please note in this context that using an external [Identity Provider](#identity-providers) for [authorization](https://en.wikipedia.org/wiki/Authorization), and not just for [authentication](https://en.wikipedia.org/wiki/Authentication), can easily lead to security issues such as the following, for which we do not want to get a CVE assigned nor do we want to be responsible for any private pictures of our users getting leaked as a result:

- https://www.microsoft.com/en-us/security/blog/2024/07/29/ransomware-operators-exploit-esxi-hypervisor-vulnerability-for-mass-encryption/
- https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/24505

### Why do OIDC users have to sign in again every day?

Sessions created through OpenID Connect have a fixed lifetime of 24 hours, so that PhotoPrism regularly confirms with your [Identity Provider](#identity-providers) that the user is still authenticated. The `PHOTOPRISM_SESSION_MAXAGE` and `PHOTOPRISM_SESSION_TIMEOUT` options only apply to other sign-in methods. As long as the provider session is active, signing in again does not require entering credentials.

[Learn more ›](#session-lifetime)

### Can I configure a custom claim for the preferred username?

You can choose between `preferred_username`, `name`, `nickname` and verified[^2] `email`, where `preferred_username` is the default. The other claims are used as fallback if no value is returned for the [configured claim](#config-options).

Please note that it is currently not possible to use [other standard](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims) or non-standard claims, as these may not be [suitable for generating a username](#preferred-username) and [no logic is implemented](https://github.com/photoprism/photoprism/blob/develop/internal/auth/oidc/username.go) for doing so.

[Learn more ›](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims)

### What if my provider does not return any claims for generating a username?

Certified [OIDC Identity Providers](#identity-providers), as well as public service providers such as [Google](https://developers.google.com/identity/openid-connect/openid-connect), should support (at least) a subset of the [standard claims](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims) that PhotoPrism can use to [generate a username](#preferred-username) for newly registered accounts. These are `preferred_username`, `name`, `nickname` and verified[^2] `email`, where `preferred_username` is the default.

If only an unverified `email` address[^2] or none of [these claims](#can-i-configure-a-custom-claim-for-the-preferred-username) are returned, we recommend that you report this to the vendor of the [Identity Provider](#identity-providers) you are using, as this is also likely to cause problems with other software. In a future release, we may offer additional [config options](#config-options) to work around this issue, e.g. by generating a random username. However, this is currently not possible.

[Learn more ›](#preferred-username)

[^1]: `PHOTOPRISM_OIDC_REGISTER` must be set to `"true"` to allow new users to create an account via OpenID Connect.
[^2]: The `email_verified` flag must be set by the [OIDC Identity Provider](#identity-providers) so that the `email` address can be used to send notifications and/or confirm the identity of users. If we do not insist on verification, this could otherwise have a negative impact on trust and security.
[^3]: Admins are unable to change the authentication method of their own user account through the [Admin Web UI](../../user-guide/users/index.md#editing-user-details), so they cannot accidentally lock themselves out e.g. by setting it to *None*.
