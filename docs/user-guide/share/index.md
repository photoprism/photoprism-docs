# Creating and Sharing Album Links

Secret links make it easy to share [manually created albums](../organize/albums.md) as well as selected [Moments](../organize/moments.md), [Months](../organize/calendar.md), [Regions](../search/index.md#regions), or [Folders](../organize/folders.md) with your loved ones. You can [create multiple links](#create-sharing-link) for each album and optionally set an expiration date. While no registration is required to use the links, [sharing albums with users who have an account](../users/sharing.md) is also possible this way.

When you share an album, pictures marked as private will not be visible to others. They can view and download the non-private pictures, but they cannot modify them or their metadata.

The album cover is shared along with the album. If you have [selected the cover yourself](../organize/albums.md#change-album-cover), it remains visible to everyone with access to the album until you choose another one, even if you mark the picture as private.

Links belong to the shared content, not to the account that created them: they keep working until they expire or are deleted, whatever happens to that account.

![Screenshot](img/link-card-2503.jpg){ class="shadow" }

!!! info ""
    When link visitors click on the location of a photo, they can view the photos of the shared album in the map view

![Screenshot](img/link-places-2503.jpg){ class="shadow" }

Clicking :material-power: allows link visitors to end their session.

Support for optional password protection of sharing links as well as other enhancements are [planned](https://github.com/photoprism/photoprism/issues?q=is%3Aissue+is%3Aopen+sharing+in%3Atitle+label%3Aidea).

## Create Sharing Link ##

=== "Using Context Menu"
     1. Go to *Albums* / *Moments* / *Calendar* / *Regions* / *Folders*
     2. Select the album you want to share
     3. Open the context menu
     4. Click :material-share-variant:

      ![Screenshot](img/share-menu-2503.jpg){ class="shadow" }

=== "Via Toolbar"
     1. Go to *Albums* / *Moments* / *Calendar* / *Regions* / *Folders*
     2. Open the album by clicking on it
     3. Click :material-dots-vertical: in the toolbar
     4. Click :material-share-variant: in the menu that appears

      ![Screenshot](img/share-toolbar-2503.jpg){ class="shadow" }

Then

5. Click :material-chevron-down: to open the *link details*
6. Set a *secret* and *expiry date*
7. Click *save*

    ![Screenshot](img/share-dialog-add-2503.jpg){ class="shadow" }

8. Copy the link by clicking on it

    ![Screenshot](img/share-dialog-copy-2503.jpg){ class="shadow" }

9. Share it with your friends

!!!tip "Share multiple albums with one link"
    You can share multiple albums using the same link by using the same secret.

!!!tip ""
    You can create additional links with different secrets and expiry dates by clicking :material-link-plus:.

!!! info "Expiry Date"
    The expiry date determines how long a link can be used to open the shared content, not how long the sessions started with it are valid. As when [deleting a link](#delete-sharing-link), sessions that visitors have already started are not ended when the link expires, although access to the shared content may end before the session does.

## Delete Sharing Link ##

1. Go to *Albums*
2. Click :material-share-variant: on the album cover

    ![Screenshot](img/share-delete-1-2503.jpg){ class="shadow" }

3. Click :material-chevron-down:
4. Click :material-delete:

     ![Screenshot](img/share-delete-2-2503.jpg){ class="shadow" }

!!! info ""
    A deleted link can no longer be used to open the shared content. It does not end sessions that visitors have already started, since a session may include other albums that remain shared. These sessions expire according to the [session settings](../../getting-started/config-options.md#authentication), and visitors can end them at any time by clicking :material-power:. Admins can also view and delete active sessions under [*Settings > Users > Sessions*](../users/index.md#managing-sessions) in [PhotoPrism® Plus](https://www.photoprism.app/editions/#compare) and Pro, or with the [`photoprism auth`](../users/cli.md#session-management) command in all editions.
