# Installation

- Windows
- Docker
- Linux
- MacOS
- FreeBSD
- Synology
- Running from source

## Windows

To install Bazarr on Windows 7 or greater, just use our automated installer: [Bazarr installer](https://github.com/bazarr/bazarr.github.io/releases/latest/download/bazarr.zip)

**Please keep in mind that, by default, Bazarr service will run under Local System account that won't be able to access network shares. You need to change the account used for Bazarr service in `services.msc` console.**

If you install Bazarr in Program Files directory, the account under which it run **must have administrative privileges** for Bazarr to be able to update itself.

Bazarr settings, logs and db are stored in `C:\ProgramData\Bazarr`.

The start menu shortcut (that's opening the web UI) won't work anymore if you change Bazarr listening port or IP address.

Bazarr installed through this installer won't update from any other branch than master. If you've hard coded something else in `config.ini`, you must change it back to `master`.

## Docker

**You CANNOT store your config directory over an NFS share as it is unsupported by SQLITE. You'll face a locked database error.**

Feel free to use any of the following well maintained images, in no particular order:

## [linuxserver/bazarr](https://hub.docker.com/r/linuxserver/bazarr)

Maintained by: [linuxserver](https://github.com/linuxserver)  
Available tags: `latest` and `development`  
Versioned tags: `v0.8.3.4-ls59` and `600ef3ab-ls62`  
Updates: `regular and timely application updates`

Configuration files for Bazarr are stored in `/config`.

## [hotio/bazarr](https://hub.docker.com/r/hotio/bazarr)

Maintained by: [hotio](https://github.com/hotio)  
Available tags: `latest` (=`stable`), `unstable`, `stable-subsync` and `unstable-subsync`  
Versioned tags: `stable-0.8.3.4`, `unstable-8d9023af80974ff09fef3fb8b5f2c51a4923de1f`, `stable-subsync-0.8.4.3` and `unstable-subsync-cd2538656735a3ebc8357bbba33ab47128ff9ce2`  
Updates: `every 30 minutes for apps and every hour for upstream image updates`

Configuration files for Bazarr are stored in `/config/app`. When using the tags `stable-subsync` or `unstable-subsync`, the [subsync](https://github.com/sc0ty/subsync) related files will be stored in `/config/subsync`. Use the post-processing command below to execute subsync on subtitle download.

```shell
subsync --cli sync --sub '{{subtitles}}' --ref '{{episode}}' --out '{{subtitles}}' --overwrite
```

>For more info on how to configure the images, info about their used tags and their correlation to bazarr branches, visit their respective Docker Hub pages.

## Linux

placeholder

## MacOS

placeholder