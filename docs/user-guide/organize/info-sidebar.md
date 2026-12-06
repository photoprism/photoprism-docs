# Info Sidebar

The Info Sidebar opens alongside the full-screen viewer and shows the metadata of the currently displayed picture or video. It is a lightweight alternative to the [Edit Dialog](edit.md) when you want to inspect or quickly correct individual fields without leaving the viewer.

![Screenshot](img/info-sidebar-202605.jpg){ class="shadow" }

!!! info "Permissions"
    Users without edit rights, e.g. *viewers* see a read-only version of the sidebar that omits empty fields. *Guests*, and *visitors* opening a share link, see a further limited subset of the metadata.

## Opening the Sidebar

Press **Ctrl + I** while a picture is open in the full-screen viewer, or pick "Toggle Info Sidebar" from the viewer menu. The same shortcut closes it again. The sidebar position is remembered across page reloads, so it stays open until you explicitly close it.

## What It Shows

The sidebar includes the most frequently used metadata fields, as well as assigned [albums](albums.md), [labels](labels.md), and [people](#editing-people-faces):

- **File:** Path and filename of the currently displayed media file.
- **Camera:** Make and model, lens, ISO, exposure, focal length, and f-number.
- **Description:** Title, caption, artist, copyright, and license.
- **Albums:** Clickable chips that link to the matching album.
- **Labels:** Clickable chips that link to the matching search results.
- **People:** Clickable chips that link to the matching search results.

Clicking a chip will open the matching album or search results in a new tab, allowing you to browse the collection while staying in context.

Web addresses in captions become clickable links. They are shown and linked without their query string, i.e. the part starting with `?`, which keeps tracking parameters out of them. Links that depend on it, such as a YouTube video link, therefore open the site's general page instead.

## Editing Metadata

Click on a metadata field, such as *Caption*, to edit it. Some fields can be edited in place, while others open a dialog.
Press Escape to cancel or confirm to save your changes. Note that invalid values cannot be saved and will cause an error message to appear.

## Editing People & Faces

The Info Sidebar provides the same face-management actions that are available on the *People* tab of the [Edit Dialog](edit.md#people), and is the only place where you can **manually mark a face** that PhotoPrism missed during automatic detection.

Click :material-pencil-outline: next to *People* to enter *edit mode*, which displays all existing face markers on the image and unlocks the change, remove, and manual-marker actions below. Click :material-pencil-off-outline: when you are done. Edit mode is not required to assign a name to an existing unnamed face.

### Assign Names to Faces

1. Open a photo in the [full-screen viewer](../search/views.md) and open the Info Sidebar by pressing **Ctrl + I**.
2. Click the name field next to the face you want to name.
3. Start typing a name; existing people are suggested as you type.
4. Press *enter* to confirm.

### Change People Assignments

1. Open a photo in the [full-screen viewer](../search/views.md) and open the Info Sidebar by pressing **Ctrl + I**.
2. Click :material-pencil-outline: next to *People* to enter edit mode.
3. Click :material-eject: next to the person you want to change.
4. Type a new name and press *enter*, or leave the field empty.

### Manually Mark a Face

1. Open a photo in the [full-screen viewer](../search/views.md) and open the Info Sidebar by pressing **Ctrl + I**.
2. Click :material-pencil-outline: next to *People* to enter edit mode.
3. Drag on the image to draw a rectangle around the missed face.
4. Click :material-check: in the confirm pill to keep the new marker.
5. Type a name in the new row that appears under *People*, then press *enter* to assign a person.

![Screenshot](img/manual-face-marker-202605.jpg){ class="shadow" }
![Screenshot](img/manual-face-marker-202605-2.jpg){ class="shadow" }

### Remove Faces

Like on the *People* tab of the Edit Dialog, only unnamed face markers can be removed.

1. Open a photo in the [full-screen viewer](../search/views.md) and open the Info Sidebar by pressing **Ctrl + I**.
2. Click :material-pencil-outline: next to *People* to enter edit mode.
3. Click the face marker on the image.
4. Click :material-delete: in the confirm pill to remove it.

![Screenshot](img/remove-face-marker-202605.jpg){ class="shadow" }
