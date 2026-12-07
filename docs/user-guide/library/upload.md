# File Upload Using the Web UI #

The Upload dialog supports drag-and-drop: drop one or many files (or whole folders) onto the upload area, or click it to open the system file picker. Staged files are listed with their sizes, and the action button is disabled until at least one file has been added.

!!! tip "Keyboard Shortcut"
    You can quickly open the upload dialog by pressing **Ctrl + U** from anywhere in the application.

!!! info ""
    Uploads are automatically paused when free disk space falls below the [configured threshold](originals.md#free-storage-threshold), to prevent the *storage* volume from filling up completely.

=== "From Toolbar"

    1. Click :material-dots-vertical: in the upper right corner
    2. Click :material-cloud-upload: in the menu that appears

         ![Screenshot](img/upload-3-2503.jpg){ class="shadow" }

    3. In case you want to upload the files directly to an album select one

    4. Drag files onto the upload area, or click it to open the file picker

         ![Screenshot](img/upload-drag-zone.jpg){ class="shadow" }

    5. Confirm the selection and click *Upload*

=== "From Library"

    1. Go to *Library* using the main navigation, and open the *Import* tab

    2. Click *Upload*

         ![Screenshot](img/upload-1-2502.jpg){ class="shadow" }

    3. In case you want to upload the files directly to an album select one

    4. Drag files onto the upload area, or click it to open the file picker

         ![Screenshot](img/upload-drag-zone-2.jpg){ class="shadow" }

    5. Confirm the selection and click *Upload*

!!! info "Preserve Original Format When Uploading on iOS"
    iOS may convert photos and videos to a more compatible format **before** they are uploaded via Safari or the PhotoPrism PWA, so PhotoPrism will receive and store the already converted files.

    To preserve the original format:

    - In the iOS Photos picker, tap the three-dot menu (…) → *Options* → set **Format** to **Current** instead of **Automatic** so your files are uploaded in the original format.
    - Alternatively, use dedicated sync apps like [PhotoSync](../sync/mobile-devices.md#using-photosync), which can upload files in their original format via WebDAV.

!!! info "Why GPS Location May Be Missing After Uploading from a Phone"
    Recent Android versions remove the embedded GPS coordinates from photos when they are read by an app that does not hold the system *media location* permission ([`ACCESS_MEDIA_LOCATION`](https://developer.android.com/training/data-storage/shared/media#location-info-photos)). Because web browsers cannot request this permission, pictures uploaded through the web UI on a phone may arrive **without location data**. iOS can behave similarly depending on the browser and its privacy settings.

    This happens on the device, **before** the files reach PhotoPrism, so the coordinates cannot be recovered during indexing. To preserve the embedded location:

    - Upload the original files from a **desktop browser**, or
    - Use a dedicated sync app such as [PhotoSync](../sync/mobile-devices.md#using-photosync), which holds the required permission and transfers files unmodified via WebDAV.

    You can check whether a file still contains GPS data with [ExifTool](https://exiftool.org/) (for example, `exiftool -a -G1 photo.jpg`).

## If Processing Fails

After the files have been uploaded, PhotoPrism moves them to your originals folder and indexes them. If this step cannot run, for example because indexing is in progress or there is not enough storage space, the dialog shows *Upload failed* and offers *Retry*, which processes the uploaded files again without uploading them a second time.

In our [preview builds](../../getting-started/updates.md#development-preview), PhotoPrism processes at most two uploads at the same time by default, so several large uploads cannot use all resources of your server at once. Further uploads wait until it is their turn. Administrators can change the limit with `PHOTOPRISM_UPLOAD_WORKERS` (`-1` disables it). If a reverse proxy ends the request while an upload is waiting, the dialog also offers *Retry*.

Uploaded files that were never processed are removed automatically once they have been left unchanged for longer than [`PHOTOPRISM_UPLOAD_MAXAGE`](../../getting-started/config-options.md#storage), which defaults to 7 days. The value is in seconds; `-1` keeps them.
