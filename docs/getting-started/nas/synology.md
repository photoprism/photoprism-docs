# Running PhotoPrism on a Synology NAS

Before setting up PhotoPrism on your NAS, we recommend that you check the [Synology Knowledge Base](https://kb.synology.com/en-us/DSM/tutorial/What_kind_of_CPU_does_my_NAS_have) for the CPU and memory configuration of your device.

For a good user experience, it should be a 64-bit system with [at least 2 cores and 3 GB of RAM](../index.md#system-requirements). Indexing large photo and video collections also benefits greatly from [using SSD storage](../troubleshooting/performance.md#storage), especially for the database and cache files. Whether your device is fast enough largely depends on your expectations and how many files you have. Most users report that PhotoPrism runs well on their Synology NAS. However, keep in mind that the initial indexing process may take longer than it would on a typical desktop computer or server.

!!! tldr ""
    Should you experience problems with the installation, we recommend that you ask the Synology community for advice, as we cannot provide support for third-party software and services.
    Also note that [RAW image conversion and face recognition are disabled](../../user-guide/settings/advanced.md) on devices with 1 GB or less memory, and that high-resolution panoramic images may require [additional swap space](../troubleshooting/docker.md#adding-swap) and/or physical memory above the [recommended minimum](../index.md#system-requirements).

## Setup ##

### Setup using Portainer ###

If you have [Portainer](https://www.portainer.io/) set up on your device, you can follow our [step-by-step guide](../portainer/index.md) to install PhotoPrism. [Learn more ›](../portainer/index.md)

### Setup using Synology Container Manager ###

Follow the steps below if you prefer Synology's built-in [Container Manager](https://www.synology.com/en-global/releaseNote/ContainerManager) ([DSM 7.2+](https://www.synology.com/en-global/dsm)). The workflow mirrors Docker Compose, so you keep the entire configuration in a single YAML file and can redeploy updates with a few clicks.

#### 1. Prerequisites

- Install **[Container Manager](https://www.synology.com/en-global/releaseNote/ContainerManager)** from *Package Center ▸ Search ▸ “Container”*. DSM replaces the legacy Docker app with this package starting in [DSM 7.2](https://www.synology.com/en-global/dsm).
- Confirm your NAS has a 64-bit CPU and enough memory for your library size. In practice, 4 GB RAM plus at least 4 GB of swap is a good baseline for indexing on consumer NAS hardware.
- Decide where originals live. Fast SSD volumes for the `storage` directory (cache, thumbnails, database dumps) significantly improve indexing performance.

#### 2. Create shared folders

1. Open **Control Panel ▸ Shared Folder ▸ Create**.
2. Create a share such as `/volume1/docker/photoprism`, then add subfolders:
   - `storage` – holds config, cache, sidecars.
   - `database` – persistent MariaDB data.
   - `import` – optional staging folder for uploads.
   - `originals` – use this only if you plan to copy photos into a new folder. Most users should mount the share that already contains their pictures (for example `/volume1/photo`).
3. Grant read/write access to the Container Manager system account (and your admin user) so Compose can mount these paths. Keeping assets inside `/volume1/docker/<project>` simplifies snapshots and backups.

#### 3. Download the PhotoPrism image

1. Launch **Container Manager** and switch to the **Registry** tab.
2. Search for `photoprism/photoprism`, select it, and choose the `latest` tag (use an architecture-specific tag only if your NAS requires it).
3. Click **Download**; the image appears under the **Image** tab once the pull completes.

#### 4. Create a Compose project

1. Go to the **Project** tab and click **Create**.
2. Set a project name such as `photoprism`.
3. Select **Create with compose**, then paste an adapted version of our standard Compose file into the editor:

    ```yaml
    services:
      mariadb:
        image: mariadb:12.3
        restart: unless-stopped
        environment:
          MARIADB_AUTO_UPGRADE: "1"
          MARIADB_INITDB_SKIP_TZINFO: "1"
          MARIADB_ROOT_PASSWORD: "supersecret"
          MARIADB_DATABASE: photoprism
          MARIADB_USER: photoprism
          MARIADB_PASSWORD: "change-me"
        volumes:
          # persistent database files on the NAS
          - /volume1/docker/photoprism/database:/var/lib/mysql

      photoprism:
        image: photoprism/photoprism:latest
        depends_on:
          - mariadb
        restart: unless-stopped
        ports:
          - "2342:2342"
        environment:
          # initial admin password (8-72 characters)
          PHOTOPRISM_ADMIN_PASSWORD: "choose-a-strong-password"
          # canonical URL used to generate links
          PHOTOPRISM_SITE_URL: "http://YOUR_NAS_IP:2342/"
          # disables built-in HTTPS/TLS when set to "true"
          PHOTOPRISM_DISABLE_TLS: "false"
          # uses a self-signed certificate if the site URL starts with https://
          PHOTOPRISM_DEFAULT_TLS: "true"
          # default UI language (e.g., en, de, fr)
          PHOTOPRISM_DEFAULT_LOCALE: "en"
          # location language (local, en, de, …)
          PHOTOPRISM_PLACES_LOCALE: "local"
          # write YAML sidecars with asset metadata
          PHOTOPRISM_SIDECAR_YAML: "true"
          # back up album metadata periodically
          PHOTOPRISM_BACKUP_ALBUMS: "true"
          # enable automatic database backups
          PHOTOPRISM_BACKUP_DATABASE: "true"
          # cron entry or shortcut (daily, weekly) for backups
          PHOTOPRISM_BACKUP_SCHEDULE: "daily"
          # cron syntax or "" to disable scheduled indexing
          PHOTOPRISM_INDEX_SCHEDULE: ""
          # delay (seconds) before indexing WebDAV uploads
          PHOTOPRISM_AUTO_INDEX: 300
          # delay (seconds) before importing WebDAV uploads
          PHOTOPRISM_AUTO_IMPORT: -1
          # auto-flag potentially offensive content
          PHOTOPRISM_DETECT_NSFW: "false"
          # allow uploads that might be offensive
          PHOTOPRISM_UPLOAD_NSFW: "true"
          # restrict uploads to listed extensions (leave blank to allow all)
          PHOTOPRISM_UPLOAD_ALLOW: ""
          # allow zip uploads (extracted before import)
          PHOTOPRISM_UPLOAD_ARCHIVES: "true"
          # max upload size in MB
          PHOTOPRISM_UPLOAD_LIMIT: 5000
          # max originals size in MB (larger files are skipped)
          PHOTOPRISM_ORIGINALS_LIMIT: 5000
          # enable zstd and gzip to reduce bandwidth
          PHOTOPRISM_HTTP_COMPRESSION: "zstd,gzip"
          # database driver / connection settings
          PHOTOPRISM_DATABASE_DRIVER: "mysql"
          PHOTOPRISM_DATABASE_SERVER: "mariadb:3306"
          PHOTOPRISM_DATABASE_NAME: "photoprism"
          PHOTOPRISM_DATABASE_USER: "photoprism"
          PHOTOPRISM_DATABASE_PASSWORD: "change-me"
        volumes:
          # config, cache, and backups (place on SSD storage if available)
          - /volume1/docker/photoprism/storage:/photoprism/storage
          # existing media; replace /volume1/photo with your actual path
          - /volume1/photo:/photoprism/originals
          # optional import staging folder
          - /volume1/docker/photoprism/import:/photoprism/import
    ```

     By default, our Docker images use the volume mount paths `/photoprism/storage` and `/photoprism/originals`, so no [additional variables](../config-options.md#storage) are required to configure them.

4. Update the placeholders (passwords, `/volume1/docker/photoprism`, and your actual originals share such as `/volume1/photo`) before clicking **Next ▸ Create**. Container Manager stores the Compose file with the project so you can edit it later without retyping.

    If you want HTTPS on your NAS, we recommend using a [reverse proxy](../proxies/traefik.md) and then changing `PHOTOPRISM_SITE_URL` to the external `https://` address.

#### 5. Deploy and verify

1. Highlight your new project and click **Start**. Container Manager creates both services; the **Container** tab should show green status dots for `photoprism` and `mariadb`.
2. Visit `http://<NAS-IP>:2342/` from your browser, complete the welcome wizard, and begin indexing. Expect the first scan to take a while on Atom-class CPUs; keep an eye on RAM usage and let the process finish without interruptions.
3. Revisit the Compose file any time you need to adjust paths, environment variables, or add hardware acceleration flags documented in [Config Options](../config-options.md).
4. Our [First Steps 👣](../../user-guide/first-steps.md) tutorial guides you through the user interface and settings to ensure your library is indexed according to your individual preferences.

### Using Shared Folders With Restricted Permissions ###

If you [run the service as a non-root user](../advanced/docker-security.md#run-services-as-non-root-user), for example with `user: "1000"`, it may not have permission to read an existing shared folder, since this user ID does not belong to a DSM account. Instead of granting access to *Everyone*, which also applies to all other accounts on your NAS, we recommend creating a group for this purpose:

1. Open **Control Panel ▸ User & Group ▸ Group** and create a group, for example `photoprism-read`. It does not need any members or application privileges.
2. In **File Station**, right-click the folder that contains your pictures, select **Properties ▸ Permission**, and create an entry that allows *Read* access for this group. Leave the existing entries unchanged.
3. Connect to your NAS via SSH and run the following command to find the numeric group ID, which is the third value in the output:

    ```bash
    grep photoprism-read /etc/group
    ```

4. Add this ID to the `photoprism` service in your Compose file, replacing `65540` and the folder path with your own values, and then rebuild the project:

    ```yaml
    services:
      photoprism:
        user: "1000"
        group_add:
          - "65540"
        environment:
          # disables features that require write permission for originals
          PHOTOPRISM_READONLY: "true"
        volumes:
          # ":ro" prevents the container from changing your originals
          - /volume1/media/pictures:/photoprism/originals:ro
    ```

Specify the user ID without a group ID, as the [default HTTPS certificate](../advanced/docker-security.md#run-services-as-non-root-user) cannot be used otherwise. If you want to upload or delete files with PhotoPrism, grant the group *Read/Write* access and omit `PHOTOPRISM_READONLY` and `:ro`.

Subfolders that do not inherit permissions need their own entry for the group. You can check the result under **Properties ▸ Permission ▸ Advanced options ▸ Permission Inspector**.

!!! danger ""
    Do not select *Apply to this folder, sub-folders and files* if there are subfolders with their own permissions, as these may be overwritten. Also avoid running `chmod` on shared folders, since this [replaces the Windows ACL permissions](https://kb.synology.com/en-global/DSM/tutorial/Revert_to_Windows_ACL_permission) that DSM uses by default.

## Troubleshooting ##

If your device runs out of memory or other system resources:

- [ ] Try [reducing the number of workers](../config-options.md#indexing) by setting `PHOTOPRISM_WORKERS` to a reasonably small value in your `compose.yaml` file, depending on the performance of your device
- [ ] Make sure [your device has at least 4 GB of swap space](../troubleshooting/docker.md#adding-swap) so that indexing doesn't cause restarts when memory usage spikes; RAW image conversion and video transcoding are especially demanding
- [ ] If you are using SQLite, switch to MariaDB, which is [better optimized for high concurrency](../faq.md#should-i-use-sqlite-mariadb-or-mysql)
- [ ] As a last measure, you can [disable image classification and facial recognition](../config-options.md#feature-flags)

Other issues? Our [troubleshooting checklists](../troubleshooting/index.md) help you quickly diagnose and resolve them.
