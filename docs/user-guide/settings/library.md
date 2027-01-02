# Content Settings

![](img/settings-library-2503.jpg){ class="shadow" }

!!! info ""
    Some of these settings are only visible to users with [Super Admin](../users/roles.md#admin) privileges.

## Search

In this section, you can disable list view and the display of titles and captions in search results.

## Index

#### :material-eye: Quality Filter

Requires a [review of non-photographic and low-quality images](../organize/review.md) before they appear in search results.

#### :material-map-clock-outline: Estimate Locations

Estimates the location of pictures taken without GPS information by extrapolating it from other pictures taken on the same day.

!!! danger ""
    Be aware that, if you have pictures from unrelated events at different locations, the GPS coordinates of pictures from one event will be applied/extrapolated to pictures of the other event that lack coordinates (even if these are in different folders).

!!! note ""
    Location estimation is not performed for non-photographic pictures or pictures without camera information.

#### :material-image-size-select-large: Generate Previews

Automatically creates JPEG or PNG preview images for other file types so they can be displayed in search results and in the full-screen viewer.

!!! danger ""
    *Generate Previews* should normally remain enabled. Otherwise, PhotoPrism cannot fully index file types other than JPEG or PNG unless a compatible preview sidecar file with the same filename prefix already exists. See *Stacks* to learn more about sidecar naming conventions.

!!! note ""
    To prevent accidental breakage, *Generate Previews* can only be disabled when [Experimental Features](advanced.md#experimental-features) are enabled.

## Stacks

[Stacks](../organize/stacks.md) are groups of files that have the same origin but may differ in quality, format, size, or color. You can navigate to [*Search > Stacks*](../organize/stacks.md) to find pictures with stacked media files.

PhotoPrism offers you the following optional stacking methods, which you can choose to enable based on your personal preferences:

* :material-clock-outline: **Place & Time** stacks pictures taken at the same GPS position and second
* :material-fingerprint: **Unique ID** matches the *ImageUniqueID* (Exif) or *Instance ID* (XMP)
* :material-format-list-numbered-rtl: **Sequential Name**, for example `/2018/IMG_1234 (2).jpg` and `/2018/IMG_1234 (3).jpg`

Files that share the same file and folder name (except for the file extension) are always stacked, for example `/2018/IMG_1234.jpg` and `/2018/IMG_1234.avi`.

!!! note ""
    Note that it is **not possible to disable stacking of files with the same name** as this would break important functionality, most notably support for Apple [Live Photos](../organize/video.md#live-photos) (which consist of a photo and a video file), any other multi-file/hybrid formats like RAW/JPEG, and indexing of metadata from XMP/JSON sidecar files.

### Are files automatically unstacked when I change the settings?

When you change these settings, files that are already stacked will **not be unstacked automatically**. This is because unstacking is a resource-intensive operation that requires each file to be re-indexed.

The result also depends on the exact order in which you unstack the files, as non-media sidecar files, for example, remain bound to the remaining media file in a stack. We consider providing a command for this in a future release and appreciate [any contributions](../../developer-guide/index.md) in this regard.

!!! tldr ""
    If you are new to PhotoPrism and want to re-index your library with different settings, you can run the `photoprism reset` [command in a terminal](../../getting-started/docker-compose.md#command-line-interface) to reset the index and start from scratch. Since this cannot be undone, [create a backup](../backups/index.md) first.

### Which sequential naming patterns are supported?

If stacking by *Sequential Name* has been enabled, files with e.g. the following names would be stacked with the file `/2018/IMG_1234.jpg`:

- `/2018/IMG_1234 (2).jpg` `/2018/IMG_1234 (3).jpg`
- `/2018/IMG_1234 copy.jpg` `/2018/IMG_1234 copy 1.jpg` `/2018/IMG_1234 copy 2.jpg`
- `/2018/IMG_1234 (-2.7)` `/2018/IMG_1234 (+3.3).jpg` `/2018/IMG_1234(-2.7).jpg`  `/2018/IMG_1234(+3.3).jpg`

## Labels

When your pictures are indexed or edited, PhotoPrism compares the following texts with the names of your [labels](../organize/labels.md) and assigns those it finds. This never creates new labels. Turn off a source if it assigns labels that you do not find useful, for example because detailed captions contain many common words:

* :material-format-title: **Title** uses matching words in the title
* :material-text: **Caption** uses matching words in the caption, including [generated captions](../ai/index.md)
* :material-flower-tulip: **Subject** uses matching words in the subject, including XMP tags
* :material-tag-multiple-outline: **Keywords** uses matching keywords, which include file names, places, and colors

All sources are enabled by default. Labels that you have added yourself, or that were found by image classification and other AI models, are not affected by these settings.

!!! tldr ""
    We recommend choosing the sources before you index your library for the first time.

### Are labels updated when I change the settings?

Changing these settings does not add or remove any labels right away. The new settings are used when pictures are indexed or edited. To update the pictures you already have, perform a [complete rescan](../library/originals.md#when-should-complete-rescan-be-selected). This removes the labels that came from sources you have turned off, and assigns matching labels again for those you have turned on.

Alternatively, you can run the following [command in a terminal](../../getting-started/docker-compose.md#command-line-interface), which is faster as it does not read your original files again:

```bash
photoprism optimize --force
```

!!! note ""
    If a label was first assigned because of a text and later also found by an AI model, this command may remove it together with the text source. A complete rescan keeps it if the model finds it again.

## Download

#### :material-camera: Originals

Only files in the *originals* folder will be downloaded, not automatically generated files from the *sidecar* folder. This is the recommended default. Preview images that PhotoPrism generated from a video are not added to a download, except as part of a Live Photo.

#### :material-raw: RAW

Download RAW image files.

#### :material-paperclip: Sidecar

Download sidecar files such as XMP metadata. This is generally not recommended except for specific professional workflows.

#### :material-file-download: Filename

Determines how downloaded files are named: with their *Current Name*, their *Original Name*, or a *Share Friendly* name composed of the capture time and the picture title.

!!! note ""
    These settings do not affect ZIP archives when downloading full collections. Those are configured in the [*Collections*](collections.md) settings tab. [Learn more ›](collections.md#download)
