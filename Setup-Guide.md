# Setup Guide

After installation and starting up, you open a browser and go to http://ip_where_installed:6767
and you will be presented with a Wizard.

- [General](/morpheus65535/bazarr/wiki/Wizard-General)
- [Subtitles](/morpheus65535/bazarr/wiki/Wizard-Subtitles)
- [Sonarr](/morpheus65535/bazarr/wiki/Wizard-Sonarr)
- [Radarr](/morpheus65535/bazarr/wiki/Wizard-Radarr)

------

## General

![](images/image-20191221150220886.png)

#### 1 - Listening IP address:

Should be the local IPv4 address of the computer running Bazarr. **Leave it as `0.0.0.0` if you want to listen on every available IP address (recommended). If you are running inside a docker container, that's the recommended value.**
#### 2 - Listening port:

Should be an available TCP port on the computer running Bazarr. Default is 6767 and is the recommended value.
#### 3 - Base URL:

This option give your the opportunity to serve Bazarr in a sub-directory. Ex.: `http://127.0.0.1:6767/bazarr/` instead of the default `http://127.0.0.1:6767/`
Meanly used when you use a reverse proxy, if you don't use a reverse proxy or don't know what it is leave this empty !!!

## Path Mappings for shows:

![](images/image-20191221151155713.png)

**You should only use this section if Sonarr and Bazarr use a different path to access the same episode file (.mkv).**
**(for example if you run Sonarr on a different device then Bazarr or have a Synology and mix packages with dockers.)**

Ex.:
* Sonarr path to an episode: `/media/tv_shows/seriesX/seasonX/episodeX.mkv`
* Bazarr path for the same episode: `\\nas\tv\seriesX\seasonX\episodeX.mkv`

The common part of both path can be discarded and you should use those values:
* Path for Sonarr: `/media/tv_shows/`
* Path for Bazarr: `\\nas\tv\`

## Path Mappings for movies:

![image-20191221151339958](images/image-20191221151339958.png)

Same as previous one but for Radarr vs Bazarr.

------

## Subtitles

![image-20191221153726487](images/image-20191221153726487.png)

### Subtitle Folder:

Choose the location where you want that your subtitles will be stored, `Alongside Media File` is the recommended value.

## Use Embendded Subtitles:

Use Embedded Subtitles in media files when determining missing ones.

### Subtitles providers

![image-20191221155333060](images/image-20191221155333060.png)

Select the subtitles providers you would like to enable.
Hover over the question mark to see which language they support. it's best to select multiple providers and create/use a account with them especially when you got allot of wanted subtitles.

If possible don't forget to support them for their free service*

## Subtitles languages

![image-20191221155809565](images/image-20191221155809565.png)

### Single Language:

We don't recommend enabling this option unless absolutely required (ie: media player not supporting language code in subtitles filename).
Be aware the language code (ex.: en) is not going to be included in the subtitles file name when enabling this.
**Recommended value is off**

### Enabled languages:

Select the languages you want to be able to use in Bazarr. This doesn't add any required languages to series or movies, it just filter out the language list everywhere in the UI to have a more readable drop-down.
## Series default settings

![image-20191221160456756](images/image-20191221160456756.png)

### Default enabled:

Enable the automatic selection of desired languages for new series added **after** the activation of this option.
### Languages:

Select the languages to be added to required languages for new series.
### Hearing-impaired:

Enable this to require hearing-impaired subtitles instead of standard one.

### Forced:

Forced subtitle is the subtitle appearing on screen when the characters speak a foreign or alien language, or there is a sign, location, or other text in a scene.

- Like Drakhari in Game of Thrones.
-  Star Trek when some speaks Klingon.

Values:

- False: Search for normal subtitles.
- True: Search for only forced subtitles. (keep in mind that forced subs aren't available in every languages and are some time hard to find).
- Both: Search for normal subtitles and forced subtitles.

## Movies default settings

![image-20191221160533134](images/image-20191221160533134.png)

Same as the one for series.