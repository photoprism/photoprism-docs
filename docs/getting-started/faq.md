# Frequently Asked Questions

### What media file types are supported?

PhotoPrism supports indexing, viewing, and [converting](../user-guide/settings/library.md) most popular image, video and RAW formats, including JPEG, PNG, GIF, BMP, HEIF, HEIC, MP4, MOV, WebP, and WebM. [TIFF is partially supported](https://github.com/golang/go/issues?q=is%3Aissue+image%2Ftiff+) without extensions such as GeoTIFF.

When indexing, a JPEG or PNG sidecar file is automatically created for videos and images in other formats, such as RAW, JPEG XL, or vector graphics. It is needed for thumbnail generation, image classification, and face detection.

If installed, converting RAW files is possible with the following converters (our Docker image includes both):

- [Darktable](https://www.darktable.org/) ([supported cameras](https://www.darktable.org/resources/camera-support/))
- [RawTherapee](https://rawtherapee.com/) ([supported cameras](https://www.libraw.org/supported-cameras))

On a Mac, RAW files can also be converted with [Sips](https://ss64.com/osx/sips.html) ([supported cameras](https://support.apple.com/en-us/HT211241)).
Our goal is to provide top-notch support for all RAW formats, regardless of camera make and model.
Please let us know about any issues with a particular camera or file format.

For maximum browser compatibility, [video codecs and containers](../developer-guide/media/index.md) supported by [FFmpeg](https://en.wikipedia.org/wiki/FFmpeg#Supported_codecs_and_formats) can be transcoded to [MPEG-4 AVC](https://en.wikipedia.org/wiki/Advanced_Video_Coding) on demand, just as still images can be extracted for thumbnail creation.

Make sure you have JSON sidecar files enabled if you have videos, live photos, and/or animated GIFs so that video-specific metadata such as codec, frames, and duration can be extracted, indexed, and searched.

For a complete list of file formats and extensions, see our downloadable [Feature Overview](https://link.photoprism.app/overview).

!!! tldr ""
    In case [FFmpeg is disabled](config-options.md#feature-flags) or not installed, videos cannot be indexed because still images cannot be created.
    You should also have [ExifTool enabled](config-options.md#feature-flags) to extract metadata such as duration, resolution, and codec.

### What are sidecar files and where do I find them?

A sidecar is a file that sits next to your main photo or video files and usually has the same name
but a different extension:

 * `IMG_0123.mov`
 * `IMG_0123.mov.jpg`
 * `IMG_0123.json`

New sidecar files are saved in the *storage* folder by default, so the *originals* folder can be mounted read-only.

!!! tldr ""
    Even if `PHOTOPRISM_DISABLE_EXIFTOOL` is set to `"true"` or `PHOTOPRISM_SIDECAR_YAML` is set to `"false"`, the indexer will look for existing sidecar files and use them.

### What metadata sidecar file types are supported?

Currently, three types of [file formats](../developer-guide/media/index.md) are supported:

#### JSON ####

If not disabled via `PHOTOPRISM_DISABLE_EXIFTOOL` or `--disable-exiftool`, [ExifTool](https://exiftool.org/) is used
to automatically create a JSON sidecar for each media file. **In this way, embedded XMP and video metadata can also be indexed.**
Native metadata extraction is limited to common Exif headers. Note that this causes a small amount of overhead when
indexing for the first time.

JSON files can also be useful for debugging, as they contain the full metadata and can be processed with common
development tools and text editors.

!!! info ""
    JSON files exported from Google Photos can be read as well. Support for more schemas may be added over time.

#### YAML ####

Unless disabled by setting the `PHOTOPRISM_SIDECAR_YAML` option to `"false"` in your configuration, PhotoPrism automatically creates/updates [human-friendly YAML sidecar files](../developer-guide/technologies/yaml.md) during indexing and after manual editing of fields such as title, date, or location. They serve as a backup in case the database (index) is lost, or when folders are synchronized with a remote instance.

Like JSON, [YAML](../developer-guide/technologies/yaml.md) files can be opened with common development tools and
text editors. However, changes are not synchronized with the original index, as this could overwrite existing data.

#### XMP ####

XMP (Extensible Metadata Platform) is an XML-based metadata container format [developed by Adobe](https://www.adobe.com/products/xmp.html).
It provides many more fields (as part of embedded models like Dublin Core) than Exif. This also makes it difficult - if not
impossible - to provide full support.

PhotoPrism handles XMP through two separate code paths. **XMP embedded in media files is indexed via [ExifTool](https://exiftool.org/)**,
which flattens XMP, Exif, and IPTC into a single JSON document that the indexer then reads; PhotoPrism never parses the embedded
XML directly. If ExifTool is disabled, embedded XMP is not indexed. **Standalone `.xmp` sidecar files are read by a built-in
proof-of-concept XML reader** that does *not* use ExifTool and currently recognizes only a limited set of fields
(title, caption, creator/artist, copyright, keywords, capture date, camera make/model, lens model, and the F-Stop favorite flag).
See the [XMP developer guide](../developer-guide/metadata/xmp.md) for the full field list, the associated namespaces, and known
limitations. [Contributions are welcome](../developer-guide/metadata/xmp.md).

### Does your software depend on any external services?

As explained in our [Privacy Policy](https://www.photoprism.app/privacy/#section-7), reverse geocoding and interactive world maps depend on retrieving the necessary information [from us](https://www.photoprism.app/contact/) and [MapTiler AG](https://www.maptiler.com/contacts/), headquartered in Switzerland. Both services are provided with a very high level of privacy and confidentiality.

Your use of these services is [fully covered by us](#are-the-keys-for-using-interactive-world-maps-provided-free-of-charge). Depending on your usage, this can save you much more than the cost of a [PhotoPrism+ Membership](https://www.photoprism.app/membership/), since other providers generally charge usage-based fees and often don't allow you to cache the data they provide, compromising performance and your privacy with unnecessary requests.

[View Privacy Policy ›](https://www.photoprism.app/privacy/#section-7){ class="pr-3 block-xs" } [View Compliance FAQ ›](https://www.photoprism.app/kb/compliance-faq/#privacy)

In order to successfully set up your installation and view location details in PhotoPrism, you must [allow incoming requests as well as those to our Geocoding API and Docker](troubleshooting/firewall.md) if you have a firewall installed, and make sure that your Internet connection is working:

[![](https://dl.photoprism.app/img/diagrams/proxy-cdn.svg){ class="w100" }](troubleshooting/firewall.md)

### Why do I see connection errors when requesting API keys at startup?

Retrieving location data with [reverse geocoding](https://www.photoprism.app/privacy/#section-7) and loading the [interactive world maps](https://www.photoprism.app/privacy/#section-8) we provide requires a [connection to external services](#does-your-software-depend-on-any-external-services). Please make sure that [requests to these API endpoints are allowed](troubleshooting/firewall.md#outgoing-connections) if you have a firewall installed, and that your internet connection is working.

[Learn more ›](troubleshooting/firewall.md#outgoing-connections)

### Are the keys for using interactive world maps provided free of charge?

All users have access to a [high-resolution vector map](https://maps.photoprism.app/){:target="_blank"} that we host on [our own infrastructure](https://github.com/photoprism/photoprism/issues/2998){:target="_blank"}, so no commercial API key is required. It is based on [data published by OpenStreetMap](https://planet.openstreetmap.org/){:target="_blank"} (OSM).

In addition, we automatically provide [our members](https://www.photoprism.app/membership/) and [business customers](https://www.photoprism.app/teams/#compare) with an API key for MapTiler's commercial service, which includes [satellite, outdoor and 3D maps](https://www.photoprism.app/kb/personal/#maps-and-places). You can test these on [our public demo](https://try.photoprism.app/library/places){:target="_blank"}.

[Learn more ›](https://www.photoprism.app/kb/personal/#maps-and-places)

!!! tldr ""
    Although experienced users could alternatively register test accounts with a commercial provider to gain access to additional map styles instead of [signing up for a membership](https://www.photoprism.app/membership/), we believe this would not be fair. Keep in mind that we have a much larger user base than others who might encourage their users to do so, and that providers might then stop offering free test accounts, which is something we don't want to be responsible for.

### Why don't you use the free map tile service provided by OpenStreetMap?

Other [free and open-source software](https://en.wikipedia.org/wiki/Free_and_open-source_software){:target="_blank"} sometimes uses the public maps that OpenStreetMap provides for development and testing. These are [not intended for end-user applications](https://operations.osmfoundation.org/policies/tiles/) like ours.

Using their service also means that [their usage](https://operations.osmfoundation.org/policies/tiles/) and [privacy policies](https://wiki.osmfoundation.org/wiki/Privacy_Policy) apply, as your request data is stored and used to generate [publicly available reports](https://planet.openstreetmap.org/tile_logs/). This differs from our services, which ensure [a high level of privacy](https://www.photoprism.app/privacy/) and provide a better user experience with faster loading times.

### How can I activate my membership?

To connect a new instance to your membership account, you will need to log in with the super admin user that is automatically created during setup (see your `compose.yaml` or `docker-compose.yml` file or the app store documentation), and then follow the steps described in our activation guide.

[View Activation Guide ›](https://www.photoprism.app/kb/activation/)

### What are the advantages of purchasing a commercial license?

A key difference between the [public license](https://docs.photoprism.app/license/agpl/) and a [commercial license agreement](https://www.photoprism.app/teams/) is that you get access to additional support and configuration options, as well as the right to customize functionality to your needs without having to publicly disclose your changes. Our [Compliance FAQ](https://www.photoprism.app/kb/compliance-faq/) gives answers to the most frequently asked questions about product compliance and scalability.

[Compare Team Editions ›](https://www.photoprism.app/teams/#compare)

### Will the self-hosted version continue to be supported?

Absolutely! We are on a mission to protect your freedom and privacy. Self-hosting is the easiest way to stay in control and protect [your privacy](https://www.photoprism.app/privacy/). It also provides the best experience for advanced users who often rely on a local toolchain to select, edit, and publish their pictures.

At the same time, we know there's a huge demand and many practical uses for a cloud-hosted app that is easy to set up. We like to give our users the choice and therefore offer a fully managed service as a deployment option. Selected hosting partners ensure that your privacy is protected as much as technically possible, even in the cloud.

### Will JPEGs be updated when the related RAW or XMP files change?

JPEGs are currently not regenerated when related RAW or XMP files change. RAW files are digital negatives by design.
PhotoPrism therefore assumes that their image information is immutable.

XMP files can affect the appearance, but most of the metadata they contain, such as title and caption, does not.
Creating JPEGs from RAW files is a time-consuming task, and in most cases would cause a huge, unjustified amount of
overhead. In addition, the rendering information in XMP files is not well standardized. For example, changes you make
in Photoshop may not be compatible with Darktable.

We recommend manually updating existing JPEG sidecar files as needed or creating additional JPEGs, so you can choose
between different versions. New files and other metadata changes are detected and reflected in the index as usual when
your library is scanned.

### Which folder will be indexed?

This depends on your environment and [configuration](config-options.md). While sub folders can be selected for indexing
in the UI, changing the *originals* base folder requires a restart for security reasons.

If you skip configuration and don't use one of our Docker images, PhotoPrism will attempt to find a photo library
by searching a [list of common folder names](https://github.com/photoprism/photoprism/blob/develop/pkg/fs/directories.go)
such as `/photoprism/originals` and `~/Pictures`. It also searches for other resources such as external applications,
classification models, and frontend assets.

If you use our [Docker Compose](docker-compose.md) example without modifications, pictures will be
mounted from `~/Pictures` where `~` is a shortcut for your home directory:

- `\user\username` on Windows
- `/Users/username` on macOS
- and `/root` or `/home/username` on Linux

Since the app is running inside a container, you have to explicitly mount the host folders you want to use.
PhotoPrism won't be able to see folders that have not been mounted. Multiple folders can be made accessible
by mounting them as sub folders of `/photoprism/originals`, for example:

```yaml
volumes:
  - "/home/username/Pictures:/photoprism/originals"
  - "/example/friends:/photoprism/originals/friends"
  - "/mnt/photos:/photoprism/originals/media"
```

### Can I use FAT32 and ExFAT formatted drives?

Photos and videos can be mounted from FAT-formatted drives, such as an external SSD. Our tests have shown that PhotoPrism and [MariaDB can also be started](troubleshooting/mariadb.md#invalid-table-errors) from there. However, at least on macOS, the logs may occasionally show directory access errors and you will be forced to restart if problems occur.

### I can't find a download link to install your software on Windows?

PhotoPrism depends on a number of other open source tools and applications, such as Darktable, RawTherapee, and FFmpeg. While you can install them directly on Windows, it's a lot of work and we don't have the capacity to test the respective Windows versions before each release.

We therefore recommend to [use Docker](https://docs.docker.com/desktop/setup/install/windows-install/), so you can take advantage of [our pre-built and QA-tested Docker image](https://hub.docker.com/r/photoprism/photoprism/tags), which includes all the dependencies you need.
It is a well-tested standard tool that also lets you run many other self-hosted apps without having to worry about the details or Windows-specific issues.
To further simplify the setup for you, we offer [a batch script](https://dl.photoprism.app/docker/windows/install.bat) that you can run in the directory where you want to install PhotoPrism:

```bat
curl.exe -o install.bat https://dl.photoprism.app/docker/windows/install.bat
install.bat
```

This will automatically download all required config files and start the server for you. Before you run the script, make sure you have [Docker Desktop installed on your Windows PC](https://docs.docker.com/desktop/setup/install/windows-install/).

### How can I install PhotoPrism without Docker?

#### Installation Packages

Experienced users can use the packages available at [**dl.photoprism.app/pkg/linux/**](https://dl.photoprism.app/pkg/linux/README.html) to install PhotoPrism on compatible Linux distributions, e.g. by running the following commands:

```bash
sudo mkdir -p /opt/photoprism
cd /opt/photoprism
wget -c https://dl.photoprism.app/pkg/linux/amd64.tar.gz -O - | sudo tar -xz
sudo ln -sf /opt/photoprism/bin/photoprism /usr/local/bin/photoprism
photoprism --version
```

Note that these packages [must be updated manually](https://dl.photoprism.app/pkg/linux/README.html#updates), do not come with a [default configuration](https://dl.photoprism.app/pkg/linux/README.html#configuration), and do not include the [system dependencies](https://dl.photoprism.app/pkg/linux/README.html#dependencies) required to make use of all the features. The minimum required glibc version is 2.35, so for example Ubuntu 22.04 and Debian Bookworm will work, but older Linux distributions may not be compatible.

[Learn more ›](https://dl.photoprism.app/pkg/linux/README.html)

#### Arch Linux Packages

Thomas Eizinger maintains [AUR packages for installation on Arch Linux](https://aur.archlinux.org/packages/photoprism-bin). These are based on the pre-built [installation packages](#installation-packages) we provide and have a systemd integration so that PhotoPrism can be started and restarted automatically.

[Learn more ›](https://aur.archlinux.org/packages/photoprism-bin)

#### LXC Images

There are currently [no official LXC images](https://github.com/photoprism/photoprism/issues/147) available from us. However, you can use [our installation packages](#installation-packages) together with [the documentation we provide](https://dl.photoprism.app/pkg/linux/README.html) to set them up in [a base image of your choice](https://images.linuxcontainers.org/).

Since Docker and LXC are pretty much the same technology, you can also convert our Docker image to the LXC format, e.g. with the following commands:

```bash
apt update
apt install lxc umoci skopeo
lxc-create photoprism -t oci -- --url docker://photoprism/photoprism:latest
```

PhotoPrism can then be configured and started like any other LXC container:

```bash
lxc-start --name=photoprism -- /opt/photoprism/bin/photoprism start
```

Please note, though, that the network, storage and database configuration requires detailed knowledge of LXC. We therefore only recommend this approach if you can complete the setup without help from our documentation or support from our team.

#### BSD Ports

For FreeBSD and TrueNAS CORE (formerly FreeNAS) users, an [unofficial port is available](https://docs.photoprism.app/getting-started/freebsd/) that builds PhotoPrism from source. It will also compile and install the required TensorFlow libraries for you.

#### Building From Source

You can alternatively build and install PhotoPrism from the publicly available [source code](https://docs.photoprism.app/developer-guide/setup/), which includes all the [Community Edition](https://www.photoprism.app/editions/#compare) features and most of the [Essentials](https://www.photoprism.app/editions/#compare) features (except [additional user roles](https://docs.photoprism.app/user-guide/users/roles/)):

```bash
git clone https://github.com/photoprism/photoprism.git
cd photoprism
make all install DESTDIR=/opt/photoprism
```

When choosing this installation method, missing build and system dependencies must be installed manually, as shown in our human-readable and versioned [Dockerfiles](https://github.com/photoprism/photoprism/tree/develop/docker/develop). Since you often don't need to use the exact same versions, you can replace most packages with those available in your environment.

Please be aware, though, that we do not have the resources to provide support and special dependencies, such as [ONNX Runtime libraries](https://dl.photoprism.app/onnx/), to private users who choose to build from source. If possible, we recommend using [Docker Compose](docker-compose.md) or the [installation packages](#installation-packages) we provide, as they can save a lot of time creating and troubleshooting custom builds.

!!! example "PhotoPrism Plus"
    If you are a [Plus, Silver, Gold or Platinum member](https://www.photoprism.app/editions/#compare) and would like to build from source, please [let us know](mailto:membership@photoprism.app) so we can give you access to our private extension repository and provide assistance.

### What are the benefits of using Docker?

**(1) Docker uses standard features of the Linux kernel.** Containers are nothing new; [Solaris Zones](https://en.wikipedia.org/wiki/Solaris_Containers) were released about 20 years ago and the chroot system call was introduced during [development of Version 7 Unix in 1979](https://en.wikipedia.org/wiki/Chroot). It is used ever since for hosting applications exposed to the public Internet. Modern Linux containers are an incremental improvement of this, based on standard functionality that is part of the kernel.

**(2) Docker saves time through simplified deployment and testing.** A main advantage of Docker is that application images can be [easily made available](https://hub.docker.com/r/photoprism/photoprism) to users via Internet. It provides a common standard across most operating systems and devices, which saves our team a lot of time that we can then spend [more effectively](https://docs.photoprism.app/developer-guide/code-quality/#effectiveness-efficiency), for example, providing support and developing one of the many features that users are waiting for.

**(3) Dockerfiles are part of the source code repository.** [Human-readable](https://docs.docker.com/reference/dockerfile/) and [versioned Dockerfiles](https://github.com/photoprism/photoprism/tree/develop/docker) that are part of our public source code help avoid "works for me" moments and other unwelcome surprises by enabling us to have the exact [same environment](https://docs.photoprism.app/developer-guide/setup/) everywhere in [development](https://github.com/photoprism/photoprism/tree/develop/docker/develop), [staging, and production](https://github.com/photoprism/photoprism/tree/develop/docker/photoprism).

**(4) Running applications in containers is more secure.** Last but not least, virtually all file format parsers have vulnerabilities that just haven't been discovered yet. This is a known risk that can affect you even if your computer is not directly connected to the Internet. Running apps in a container with limited host access is an easy way to improve security without compromising performance and usability.

!!! tldr ""
    A virtual machine with a dedicated operating system environment provides even more security, but usually has side effects such as lower performance and more difficult handling. Using a VM, however, doesn't prevent you from running containerized apps to get the best of both worlds. This is essentially what happens when you install Docker on [virtual cloud servers](cloud/digitalocean.md) and operating systems other than Linux.

### What can I do if the Docker container fails with an S6 overlay error?

A container startup error similar to the following indicates that you are [using a custom service configuration](https://github.com/photoprism/photoprism/discussions/4819) that is incompatible with our [Docker images](docker-compose.md):

```
/package/admin/s6-overlay/libexec/preinit:
fatal: /run belongs to uid 0 instead of 100
and we're lacking the privileges to fix it.
```

In particular, this happens if you have added [`no-new-privileges`](https://github.com/just-containers/s6-overlay/issues/552#issuecomment-2339563938) to the [`security_opt`](https://docs.docker.com/reference/compose-file/services/#security_opt) section or dropped capabilities with [`cap_drop`](https://docs.docker.com/reference/compose-file/services/#cap_drop) while using our default entrypoint, which needs these privileges to start. If you want to use these settings, bypass the default entrypoint as shown in the [hardened configuration](advanced/docker-security.md#hardened-configuration):

```yaml
services:
  photoprism:
    user: "1000:1000"
    entrypoint: ["/opt/photoprism/bin/photoprism"]
    command: ["start"]
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
```

The default entrypoint script can install [additional distribution packages](advanced/transcoding.md#intel-quick-sync), [fix file system permissions](troubleshooting/docker.md#file-permissions), and/or [change the UID/GID](config-options.md#docker-image) for the "photoprism" service. Bypassing it disables this functionality, including all `PHOTOPRISM_INIT` actions, so the storage and originals folders must already be readable and writable by the user and group IDs you specify.

When using our default entrypoint, also make sure that the user and group IDs you specify are within the supported ranges:

- UID: 0, 33, 50-99, 500-600, 900-1250, and 2000-2100
- GID: 0, 33, 44, 50-99, 105, 109, 115, 116, 500-600, 900-1250, and 2000-2100

Please also check if you have specified *both* a [`user`](https://docs.docker.com/reference/compose-file/services/#user) service property and the corresponding [`environment`](https://docs.docker.com/reference/compose-file/services/#environment) variables to [set the user and/or group ID](config-options.md#docker-image) under which the "photoprism" service should run, as this is neither required nor recommended:

```yaml
services:
  photoprism:
    user: "1000:1000"
    environment:
      PHOTOPRISM_UID: 1000
      PHOTOPRISM_GID: 1000
```

We recommend the `user` property, which starts the container as a non-root user. The `PHOTOPRISM_UID` and `PHOTOPRISM_GID` variables are a [compatibility option](advanced/docker-security.md#compatibility-option) for platforms where it cannot be set, such as the container interface of some NAS devices.

[Learn more ›](https://docs.photoprism.app/getting-started/config-options/#docker-image)

!!! abstract ""
    If you are experiencing a similar problem with a custom configuration that we did not provide or recommend, please try changing it to see if that helps before [asking our team](https://www.photoprism.app/kb/getting-support/) or [community members](https://github.com/photoprism/photoprism/discussions) for support. 🛟

### Why does your Docker image use the Plus License instead of the AGPL?

Our [Plus License](https://www.photoprism.app/plus/license/) is used for both the extensions [we provide to our members](https://www.photoprism.app/membership/faq/#how-can-i-install-photoprism-plus-without-the-docker-image) and the standard [Docker images](https://hub.docker.com/r/photoprism/photoprism/tags) available on Docker Hub. This allows us to bundle the extensions with the compiled application, while the [Community Edition](https://github.com/photoprism/photoprism) remains freely available under the terms of the [GNU Affero General Public License (AGPL)](../license/agpl.md).

If you don't plan to use [any additional features](https://www.photoprism.app/editions/#compare), you can alternatively use the "ce" tag instead of "latest" to get a slightly smaller Docker image distributed under the AGPL. Note that system dependencies and other third-party components included in this image are still subject to additional terms and conditions.

[View Open Source FAQ ›](https://www.photoprism.app/oss/faq/){ class="pr-3 block-xs" } [View Plus License ›](https://www.photoprism.app/plus/license/)

### Should I use SQLite, MariaDB, or MySQL?

PhotoPrism is compatible with [SQLite 3](https://www.sqlite.org/) and [MariaDB 10.5.12+](https://mariadb.org/). Official support for MySQL 8 has been discontinued as Oracle seems to have stopped shipping [new features and enhancements](https://github.com/photoprism/photoprism/issues/1764).

If you only have few pictures, concurrent users, and CPU cores, [SQLite](https://www.sqlite.org/) may seem faster compared to full-featured database servers like [MariaDB](https://mariadb.com/). This changes as the index grows and the number of concurrent accesses increases. While MariaDB is optimized for high concurrency, SQLite frequently locks its index so that other operations have to wait. In the worst case, this can lead to locking errors and timeouts during indexing - especially in combination [with a slow disk](troubleshooting/performance.md#storage) or [network storage](troubleshooting/docker.md#network-storage).

The main advantage of SQLite is that you don't need to run a separate database server. It is therefore [well suited for testing](../developer-guide/tests.md) and can also be [sufficient for small libraries](../user-guide/library/index.md) with a few thousand files. If you are looking for [scalability and high performance](troubleshooting/performance.md), it is not a good choice.

### Is database corruption a common problem with self-hosting?

The likelihood of [database corruption](troubleshooting/mariadb.md#server-crashes) is generally very low if you follow our documentation. Our team runs many instances/databases and has never had any issues over the years.

However, if you run MariaDB or SQLite on a network drive or an external drive/stick that e.g. has been accidentally removed, it can happen. This is why our documentation explicitly warns about the danger of [using unreliable storage](docker-compose.md#database) for database files.

Some users also configure a named or anonymous [Docker volume](advanced/docker-volumes.md#mariadb-database) for the database, or mount the wrong path so that their index is lost when they recreate the database container, e.g. [after an update](updates.md#docker-compose) of the Docker image.

### I've configured an external database, but can't connect?

Most often this happens when new users configure `localhost` or `127.0.0.1` as database server host, since these always point back to the current container or computer. So it is not possible to access an external service with such a hostname or an IP address starting with 127. It works only if it is used directly in the container or on the computer where the database server is running. Instead, you must use a hostname or IP address that is accessible from other machines and containers.

[Resolve Connection Issues ›](troubleshooting/mariadb.md#cannot-connect){ class="block-xs" }

### How can I determine the public IP address of my home network?

You can use one of the following services to view your public IP address, i.e. the IP address that the computers in your home network use to communicate with the Internet:

- https://api.ipify.org/
- https://canhazip.com/

### Why is my configured memory limit exceeded when indexing, even though PhotoPrism doesn't actually seem to use that much memory?

When [indexing a media library](../user-guide/library/originals.md), many files are opened and processed very quickly, which is not a typical workload compared to other containerized applications and services. Various libraries and external applications simultaneously interact with each other in complex ways, so a few spikes are inevitable. Some memory is also used by the kernel for buffered I/O to improve performance, although the extent to which caching counts towards a limit may vary.

We therefore recommend not setting a hard memory limit unless you are familiar with memory management and understand the implications. Instead, you should [reduce the number of indexing workers](config-options.md#indexing) and [limit file size and resolution](config-options.md#storage) if you are low on resources or want to limit memory usage for other reasons. Also make sure you have [at least 4 GB of swap](troubleshooting/docker.md#adding-swap) configured.

If you do set a memory limit, PhotoPrism detects it and sets the memory limit of the Go runtime to 90% of it. You can set a different value with the `GOMEMLIMIT` environment variable, or disable this with `GOMEMLIMIT=off`. The Go memory limit tells the runtime to free unused memory more often as it approaches that value, which reduces the risk of the container being stopped. It does not cover memory used by native libraries and external tools such as libvips, ONNX Runtime, or FFmpeg, so the limit itself should still leave some headroom. The following example sets a limit of 8 GB, as well as a Go memory limit that is lower than the default of 90%, which is only needed if you want to leave more memory for these tools:

```yaml
services:
  photoprism:
    deploy:
      resources:
        limits:
          memory: 8G
    environment:
      GOMEMLIMIT: "6GiB"
```

A CPU limit is also detected automatically, so you do not need to set `GOMAXPROCS`. The default number of [indexing workers](config-options.md#indexing) and other CPU-based defaults follow the limit.

[View System Requirements ›](index.md#system-requirements){ class="pr-3 block-xs" } [Get Performance Tips ›](troubleshooting/performance.md#troubleshooting)

### Why does PhotoPrism always consume 100% of CPU when the background worker is running?

If you are not using the latest release, please update first. Since [September 19, 2026](../release-notes.md#september-19-2026), face clustering no longer depends on the order in which faces are processed, which may have caused a high CPU load in libraries with many faces. This and later releases also include many other improvements that speed up background processing, in particular for face recognition.

Many users reporting poor performance and high CPU load have migrated from SQLite to MariaDB with third-party tools, so that [their database schema is not optimized for performance](advanced/databases.md), for example, because indexes are missing or columns have the wrong data type. You can fix this by [transferring your index to a new, empty database](advanced/migrations/sqlite-to-mariadb.md#databases-migrated-with-other-tools) with the `photoprism database transfer` command, which creates the same tables as a new installation.

In some instances, users have manually changed the contents of the database. It is also possible that the database is in an inconsistent state for other reasons, e.g. due to bugs in previous versions that have been fixed in the meantime. However, we are not currently aware of any such cases.

Due to the amount of time required to review each report, we can only offer this to [eligible members](https://www.photoprism.app/membership/) and [business customers](https://www.photoprism.app/teams/), and not to users who have chosen our free community edition.

[Get Performance Tips ›](troubleshooting/performance.md#mariadb){ class="pr-3 block-xs" } [View Database Schema ›](../developer-guide/database/index.md)

### Can you improve performance when using older or otherwise slow hardware?

It is a known issue that the user interface and backend operations, especially [face recognition](troubleshooting/face-recognition.md#tagging-is-slow), can be slow or even crash on older hardware due to a lack of resources. Like most applications, PhotoPrism has certain requirements and our development process does not include testing on unsupported or unusual hardware.

In many cases, performance can be improved through optimizations. Since these can prove to be very time-consuming and cost-intensive in practice, users and developers must decide on a case-by-case basis whether this provides sufficient benefit in relation to the costs or whether the use of more powerful hardware is faster and cheaper overall.

We kindly ask you not to open a problem report on GitHub Issues for poor performance on older hardware until a full cause and feasibility analysis has been performed. [GitHub Discussions](https://github.com/photoprism/photoprism/discussions) or any of our other public forums and communities are great places to start a discussion.

That being said, one of the advantages of [open-source software](../developer-guide/index.md) is that users can submit [pull requests](../developer-guide/pull-requests.md) with performance and other enhancements they would like to see implemented. This will usually result in a much faster solution than waiting for a core team member to remotely analyze your problem and then provide a fix.

### Is a Raspberry Pi fast enough?

This mainly depends on your expectations and the number of files you have. Most users report that PhotoPrism runs smoothly on a Raspberry Pi 4 or 5 with at least 4 GB of RAM. A Pi 5 with an NVMe SSD is noticeably faster for indexing than a Pi 4 on USB storage.

Note, however, that [initial indexing usually takes much longer](../user-guide/first-steps.md) than on a regular desktop computer and that the hardware has [limited video transcoding capabilities](advanced/transcoding.md), so video file format conversion is not well supported and software transcoding is generally slow. We take no responsibility for instability or performance problems if your device does not [meet the requirements](raspberry-pi.md#system-requirements).

### Should I use an SD card or a USB stick?

Due to their performance and because they can lose data over time, we do not recommend using conventional SD cards, USB sticks or external USB 2 hard disk drives to store your files, except for backups.

External [Solid-State Drives (SSD)](troubleshooting/performance.md#storage) connected via USB 3 are generally reliable and fast enough to keep your *originals*, *database*, and *storage* folders. This way you can, for example, do the indexing on one computer, eject the drive, and then connect it to another computer to browse your pictures.

Note, though, that database files may not be binary compatible in some cases (e.g. if the version or computer architecture does not match) and could also get corrupted when you disconnect an external drive before all changes have been written to disk. We therefore recommend that you regularly [create database backups](../user-guide/backups/index.md), so you can easily restore your index if necessary.

[View Backup Guide ›](../user-guide/backups/index.md)

### Do you support animated GIFs?

Yes, animated GIFs are played natively. Support was [added in April 2022](https://github.com/photoprism/photoprism/issues/590). Keep [ExifTool enabled](../user-guide/settings/advanced.md#disable-exiftool) so that video-specific metadata such as duration and resolution can be extracted and indexed.

### Why is my storage folder so large? What is in it?

The *storage* folder contains sidecar, cache, and configuration files. It may also contain index database files if you are [using SQLite](#should-i-use-sqlite-mariadb-or-mysql). Most of the space there is taken up by your thumbnails: These are high-quality, scaled-down versions of your originals. Thumbnails are necessary because web browsers are bad at [resizing large images to fit the screen](../user-guide/settings/advanced.md#downscaling-filter). Using full-resolution originals for slideshows and in search results would also consume a lot of browser memory and significantly reduce indexing performance.

We are working to implement storage optimizations whenever there is an opportunity. It is also possible to [increase the JPEG compression and/or limit the resolution](../user-guide/settings/advanced.md#preview-images) if you are happy with lower quality thumbnails.

To free up as much space as possible, the most effective way is to delete all files in the `/cache/thumbnails` *storage* folder. It is located outside the *originals* folder by default, depending on [your configuration](config-options.md#storage), and should [stay there](../known-issues.md#nested-storage-folder). Then [perform a full rescan of your library](../user-guide/library/originals.md) or run the command `photoprism thumbs -f` [in a terminal](docker-compose.md#command-line-interface) if you have direct server access. This command can also be used to replace existing thumbnails, for example after changing the quality settings. Higher resolution thumbnails cannot be automatically removed at this time.

If you have a fast CPU and enough memory, you can [choose to render certain thumbnails only on demand](../user-guide/settings/advanced.md#preview-images). However, storage is usually so cheap that most users opt for better quality and performance instead.

Actual storage requirements vary and depend, among other things, on file resolutions and formats (RAW, JPEG, video,...). For highly compressed, high-resolution videos in modern formats that cannot be displayed natively by browsers, the storage folder may even be larger than the originals, since [videos transcoded to AVC](../user-guide/organize/video.md#transcoding) are not as heavily compressed.

[Change Settings ›](../user-guide/settings/advanced.md#preview-images)

### Can I skip creating thumbnails completely?

The [smallest configurable size](../user-guide/settings/advanced.md#preview-images) is 720px for [use by the indexer to perform color detection, image classification, as well as face detection and recognition](../user-guide/settings/advanced.md#which-thumbnails-will-be-generated). Recreating them every time they are needed is too demanding even for the most powerful servers. Unless you have just a few small pictures, this would make the app unusable.

!!! danger ""
    Reducing the *Static Size Limit* of thumbnails has a **significant impact on [face recognition](../user-guide/ai/face-recognition.md)
    and image classification** results. Simply put, it means that the indexer can no longer see properly.

### When should I perform a complete rescan?

We recommend performing a [complete rescan](../user-guide/library/originals.md#when-should-complete-rescan-be-selected) after major updates to take advantage of new search filters and sorting options. Be sure to [read the notes for each release](../release-notes.md) to see what changes have been made and if they might affect your library, for example, because of the file types you have or because new search features have been added. If you encounter problems that you cannot solve otherwise (i.e. before reporting a bug), please also try a rescan and see if it solves the problem.

You can start a [rescan from the user interface](../user-guide/library/originals.md) by navigating to *Library* > *Index*, selecting "Complete Rescan", and then clicking "Start". Manually entered information such as labels, people, titles or captions will not be modified when indexing, even if you perform a "complete rescan". Be careful not to start multiple indexing processes at the same time, as this will lead to a high server load.

### How can I shorten the startup time after a restart or update?

To reduce startup time, do not set `PHOTOPRISM_INIT` to avoid running additional setup scripts, and set `PHOTOPRISM_DISABLE_CHOWN` to `"true"` to [disable automatic permission updates](config-options.md#docker-image).

If you know whether your *originals* and *storage* folders are case-sensitive, you can also set `PHOTOPRISM_ORIGINALS_CASE` and `PHOTOPRISM_STORAGE_CASE` to `"sensitive"` or `"insensitive"`, so that PhotoPrism skips [checking the file systems](troubleshooting/docker.md#case-sensitivity) when it starts. Only use `"insensitive"` if all drives and shares mounted below the *originals* folder are case-insensitive as well.

[View Config Options ›](config-options.md#docker-image)

!!! info ""
    If your instance doesn't start even after waiting for some time, our [Troubleshooting Checklists](troubleshooting/index.md#connection-fails) help you quickly diagnose and solve the problem.

### Why are files uploaded via WebDAV not indexed/imported immediately?

`PHOTOPRISM_AUTO_INDEX` and `PHOTOPRISM_AUTO_IMPORT` let you specify how long PhotoPrism should [wait before indexing or importing](config-options.md#indexing) newly uploaded files. The default setting is 300 seconds, or 5 minutes. This is a safety mechanism for users with slow uploads to avoid incomplete file sets, for example when uploading pictures with sidecar files. You can therefore reduce the delay if you have a fast connection and usually do not upload [stacks of related files](../user-guide/organize/stacks.md) such as RAW images with sidecar JPEG and XMP files.

In some cases, it is also possible that [the index is already being updated](../user-guide/library/originals.md), so you will have to wait until the process is complete before indexing new files.

### I'm having issues understanding the difference between the import and originals folders?

You may optionally mount an *import* folder from which files can be transferred to the *originals* folder
in a structured way that avoids duplicates. Imported files receive a canonical filename and will be
organized by year and month.

Most users with existing photo libraries will want to index their *originals* folder directly
without importing files, leaving the existing file and folder names unchanged. On the other hand
importing is an efficient way to add files, since PhotoPrism doesn't have to search your *originals*
folder to find new files.

[View First Steps 👣 ›](../user-guide/first-steps.md)

### Can I use PhotoPrism to sort files into a configurable folder structure?

You have complete freedom in how you name your files and folders. So if you don't like the unique names and folders used by the import feature, you can instead use external tools like [ExifTool](https://ninedegreesbelow.com/photography/exiftool-commands.html#rename), [PhockUp](https://github.com/ivandokov/phockup), or [Photo Organizer](https://www.systweak.com/photo-organizer) to reorganize your files based on their metadata.

Advanced users can configure the [import destination file path pattern](../user-guide/library/import.md#changing-the-import-file-path) through the [`settings.yml`](config-files/settings.md#library) config file. However, this does not allow you to rename files that have already been imported, as this may cause conflicts with other tools or instances that may be accessing your files. Renaming existing files may also result in storage and/or transfer overhead with backup tools that do not recognize that files have been moved, i.e. they may create and/or transfer a new backup copy.

That said, we will consider adding an integrated file-renaming feature once we have had time to test possible implementations for usability, performance, and security.

[Learn more ›](../user-guide/library/import.md#changing-the-import-file-path)

### Why is only the logo displayed when I open the app?

This may happen when the server cannot be reached, for example, because a proxy is misconfigured, JavaScript is disabled in your browser, an ad blocker is blocking requests, or you are using an incompatible browser.

We recommend going through the [checklist provided](troubleshooting/index.md#app-not-loading) and to verify that your browser meets the [system requirements](index.md#system-requirements).

[Learn more ›](troubleshooting/index.md#app-not-loading)

### Why is PhotoPrism getting stuck in a restart loop?

When the server fails to start, the container keeps running and starts it again after a delay that grows with each failed attempt, up to five minutes. Look for log messages such as *starting again in 64s after 7 failed start(s) in a row*: the error logged before them shows the cause. If the container itself stops, Docker may also restart it, depending on the restart policy you have configured.

We recommend going through the [checklist for fatal server errors](troubleshooting/index.md#fatal-server-errors) and to verify that your computer meets the [system requirements](index.md#system-requirements).

[Learn more ›](troubleshooting/index.md#fatal-server-errors)

### Can I install PhotoPrism in a sub-directory on a shared domain?

Yes. Set `PHOTOPRISM_SITE_URL` to the full URL including the sub-directory, for example `https://example.com/photos/`, so that PhotoPrism generates its links and asset paths relative to that path, and configure your [reverse proxy](proxies/index.md) to forward the sub-directory to your instance. Some technical expertise is still required to get the proxy configuration right.

### I could not find a documentation of config parameters?

We maintain a complete list of [config options](config-options.md) in *Getting Started*.
When you run `photoprism help` in a [terminal](docker-compose.md#command-line-interface),
all commands and parameters available in your currently installed [version](../release-notes.md)
are listed:

```bash
docker compose exec photoprism photoprism help
```

Our [Docker Compose](docker-compose.md) [examples](https://dl.photoprism.app/docker/) are continuously
updated and inline documentation has been added to simplify installation.

### What exactly does read-only mode do?

When *read-only mode* is enabled, all features that require write permission to the *originals* folder are disabled, e.g. [WebDAV](../user-guide/sync/webdav.md), uploading, and deleting files. To do this, set `PHOTOPRISM_READONLY` to `"true"` in the `environment` section of [your `compose.yaml` file](docker-compose.md). You can additionally [mount volumes with the `:ro` flag](https://docs.docker.com/reference/compose-file/services/#volumes) so that writes are also blocked by Docker.

### In which cases could files in the originals folder get modified?

PhotoPrism generally does not write to the *originals* folder, with the following exceptions: (1) You rotate an image in the user interface, so its Exif header must be updated. (2) You unstack files that were stacked based on their name, so they must be renamed. (3) You add files using the import functionality or the web upload. (4) You manually delete files in the user interface. (5) You have configured the *originals* folder as your sidecar folder. (6) You access the *originals* folder with a WebDAV client to manage your files without [having *read-only mode* enabled](#what-exactly-does-read-only-mode-do).

### How can I uninstall PhotoPrism?

This depends on how you installed it. If you're running PhotoPrism with [Docker Compose](docker-compose.md),
this command will stop and remove the Docker container:

```bash
docker compose rm -s -v
```

Please refer to the official Docker [documentation](https://docs.docker.com/reference/cli/docker/compose/rm/)
for further details.

### How can I mount network shares with Docker?

Shared folders that have already been mounted on your host under a drive letter or path can be used with Docker containers like [any other directory](docker-compose.md#volumes).
In addition, certain types of network storage like NFS (Unix/Linux) and CIFS (Windows/Mac) can also be *mounted directly* with [Docker Compose](https://docs.docker.com/reference/compose-file/volumes/#driver_opts).

For more information, see the [Network Storage](troubleshooting/docker.md#network-storage) section of our [Docker Troubleshooting Guide](troubleshooting/docker.md).

[Learn more ›](troubleshooting/docker.md#network-storage)

### Why does changing permissions using chmod not work for my network shares?

This is a common issue with NFS shares. For security reasons, the permissions must be changed on the server for them to take effect, unless the server allows them to be changed remotely, which depends on the settings. Even then, in the worst case, the actual permissions on the server and the effective ones on the clients may be different.

[Learn more ›](troubleshooting/docker.md#unix-nfs)

### Do you support Podman?

Podman works both rootless and as root. Keep SELinux in mind on Red Hat-compatible systems, as it can otherwise lead to file-permission errors.

More details on how to run PhotoPrism with [Podman](https://podman.io/) on CentOS are available in
[this blog post](https://lukas.zapletalovi.com/2020/01/deploy-photoprism-in-centos-80.html),
including rootless and root modes, user mapping, and SELinux.

[Learn more ›](troubleshooting/docker.md#podman-compose)

### Do you support LDAP or Active Directory?

PhotoPrism offers support for secure single sign-on via [OpenID Connect (OIDC)](advanced/openid-connect.md). With our [Pro Edition](https://www.photoprism.app/teams/#compare), you can also configure an [LDAP or Active Directory](https://www.photoprism.app/pro/kb/ldap/) server to authenticate users.

[Learn more ›](https://www.photoprism.app/teams/#compare)

### Is it possible to set a default role for new OpenID Connect users?

For security reasons, our [Personal Editions](https://www.photoprism.app/editions/#compare) currently default to the [Guest](../user-guide/users/roles.md#guest) role, which admins can then upgrade after checking the eligibility of newly registered[^1] accounts.

[Learn more ›](advanced/openid-connect.md#frequently-asked-questions)

### Can I configure a custom claim as the preferred OIDC username?

You can choose between `preferred_username`, `name`, `nickname` and verified[^2] `email`, where `preferred_username` is the default. The other claims are used as fallback if no value is returned for the [configured claim](advanced/openid-connect.md#config-options).

Please note that it is currently not possible to use [other standard](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims) or non-standard claims, as these may not be suitable for [generating a username](advanced/openid-connect.md#preferred-username) and [no logic is implemented](https://github.com/photoprism/photoprism/blob/develop/internal/auth/oidc/username.go) for doing so.

[Learn more ›](advanced/openid-connect.md#frequently-asked-questions)

### Who can I contact if I have a complaint about your software?

Please read this documentation and [determine the cause of your problem](troubleshooting/index.md) before opening [invalid, duplicate, and/or incomplete bug reports](https://www.photoprism.app/kb/reporting-bugs/) or insulting other community members in our forums and chat rooms. Not only is this disruptive for everyone, but it also keeps our team from working on features and improvements that users are waiting for.

[Learn more ›](https://www.photoprism.app/code-of-conduct/)

!!! info "Professional Users"
    The [feature set](https://www.photoprism.app/editions/#compare) and [support options](https://www.photoprism.app/kb/getting-support/) of our *Community Edition* are intended for personal use. Enterprise users are welcome to [contact us](https://www.photoprism.app/contact/) for a [commercial license](https://www.photoprism.app/teams/#compare) and [professional services](https://www.photoprism.app/pro/support/).

[^1]: `PHOTOPRISM_OIDC_REGISTER` must be set to `"true"` to allow new users to create an account via OpenID Connect.
[^2]: The `email_verified` flag must be set by the [OIDC Identity Provider](advanced/openid-connect.md#identity-providers) so that the `email` address can be used to send notifications and/or confirm the identity of users. If we do not insist on verification, this could otherwise have a negative impact on trust and security.

*[OSM]: OpenStreetMap
*[OSS]: Open-Source Software
