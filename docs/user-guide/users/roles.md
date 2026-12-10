# Roles and Permissions

| Role    |  Search Library  | View & Download  |      Upload      |  WebDAV  |      Manage      |
|---------|:----------------:|:----------------:|:----------------:|:--------:|:----------------:|
| admin   | :material-check: | :material-check: | :material-check: | optional | :material-check: |
| user    | :material-check: | :material-check: | :material-check: | optional |                  |
| viewer  |  except private  |  except private  |                  |          |                  |
| guest   |                  |      shared      |                  |          |                  |
| visitor |                  |      shared      |                  |          |                  |

## Admin

*Admins* have unrestricted access to all pictures, albums, and settings.

Regular *Admins* can lose their privileges due to an intentional or accidental role change. However, accounts with the optional "superadmin" status (can be set with the `--superadmin` flag) retain their admin privileges even if they are assigned a non-admin or invalid role. They also keep web login if it is disabled for their account. This is to prevent them from locking themselves out.

When *Super Admins* change settings such as the language or theme, these automatically become the default settings for other users, unless they have explicitly made a different choice. In addition, global feature flags can only be changed by *Super Admins*.

## User

*Users* have full access to the library and can view, edit, and delete all pictures and albums. Unlike *Admins*, *Users* cannot view or change the [Library](../settings/library.md) and [Advanced Settings](../settings/advanced.md), only personal preferences such as theme, language, and password. In addition, their WebDAV access can be disabled. Future releases may include more ways to customize user privileges, e.g. with individual account attributes.

## Viewer

*Viewers* are similar to regular *Users*, except that they do not have write access to the library and cannot see content that has been archived or marked private. They also cannot upload/import files or trigger indexing. Like all registered users, *Viewers* can change and save personal preferences such as theme, language, and password.

## Guest

*Guests* have read-only access to view and download the resources that other users have shared with them. They can also change personal settings such as theme, language, and password.

## Visitor

*Visitors* cannot be added manually. This special role is tied to a system account that represents anonymous users who use links to view albums or other content that has been shared with them. Visitors can only access these resources and cannot log in with a username or password. Other than guests, they also cannot retain their personal settings for longer than their browsing session lasts.

Roles determine what users can browse, search, and download in PhotoPrism. Thumbnail and video URLs contain a preview token that is issued only to authorized users and sessions. These URLs are designed to be cached by browsers and content delivery networks, so additional authentication is not required for as long as the token remains valid — including when an authorized user passes a URL on to others. See [Preview & Download Tokens](../../developer-guide/api/tokens.md) for details.

!!! example ""
    *User* and *Viewer* are available with Essentials and Plus; our Community Edition provides *Admin*, *Guest*, and *Visitor*. PhotoPrism Pro offers additional roles for delegated administration and upload-centric workflows — see [Managing User Accounts](https://www.photoprism.app/pro/kb/roles/) in the Pro Knowledge Base.
