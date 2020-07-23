>For now it's only possible to run Bazarr when you are able to run dockers on your Synology.
>We will try to explain the basics how to setup Bazarr on Synology with dockers.

**NOTE:**

>Depending if you're smart and decide switch everything to dockers then you're done after this guide.
>If you decide to mix packages with dockers you will need to mess with [Path Mappings](/Settings#path-mappings-for-shows).



### PUID and PGID

In order for the Docker container to access the shares on the Synology,
we need to give it the same permissions as your main user who has access to those shares.
For this we need to figure out the PUID and the PGID of the user having access to your shares.

You will need to SSH into your Synology.
If you didn't already enable it you need to do that first
![](images/image-20200126134857716.png)

Then use a program like Putty or something and put in your ip of your Synology and select SSH.
Login if you get a popup asking if you want to trust the key,
Just press `OK` or `ACCEPT`

Enter the login information of your main Synology user account.

![](images/image-20200127170839957.png)

Once logged in type `id`.
This will show your UID (aka PUID).
Which in this screenshot is `1026`
and the GID (aka PGID) which is `101` for the administrator.
Remember these values for later use.

>(*yes we know it's not recommended to use the admin account but if you already know this then you wouldn't need to read this*) ;)

### Now you got 2 options to install Bazarr.
1. [Install Bazarr with the GUI in the Synology interface (Takes longer)](/morpheus65535/bazarr/wiki/Installation-Synology#install-bazarr-with-the-gui-in-the-synology-interface-takes-longer)
2. [Install Bazarr using SSH](/morpheus65535/bazarr/wiki/Installation-Synology#install-bazarr-using-ssh) 

------

#### Install Bazarr with the GUI in the Synology interface (Takes longer)
Install(if you didn't do that already) and open docker.

![](images/image-20200126135742435.png)

Select `Registery` and type `bazarr` in the search bar.
We recommend to use one of the following 2 images.
`linuxserver/bazarr` or `hotio/bazarr`.
For this example I will use the `hotio/bazarr`.
Then you will get a popup asking which Tag you want to use.
select `latest` for the stable build.
![](images/image-20200126140136647.png)

or select `unstable-linux-amd64` if you want to use the dev version.
![](images/image-20200126140247706.png)

In this example I will use the dev build.

Then on the left select `Image` and wait till it's loaded you can see when it's done where the arrow is pointed and it stops building.
![](images/image-20200126140608567.png)

Then double click on the created image.

##### General Settings
![](images/image-20200126141004392.png)

1. Give it a decent container name if you want.
2. Enable this (not sure if it's needed but you can test that later yourself)
3. Then select `Advanced Setttings`

##### Advanced Settings
![](images/image-20200126141208906.png)

Select Enable auto-start if you want that Bazarr auto starts.

###### Advanced Settings - Volume
![](images/image-20200126142312749.png)

Click on `Add Folder`

![](images/image-20200126143233044.png)

Create a folder `config` and create in that folder a folder called `bazarr`.
This will be used for the database, config and log files.

![](images/image-20200126143412392.png)

Also add your `tv` and your `movies` folder locations.

###### Advanced Settings - Port Settings
![](images/image-20200126143706699.png)

Change the `local port` from `automatic` to the official port `6767`.

###### Advanced Settings - Environment.
![](images/image-20200126143849817.png)

Now we need to add the `PUID` and `PGID` that we wrote down earlier.
if you don't have the `PUID` and `PGID` option as variable then add it your self.

Then click `Apply` and `Next`.

![](images/image-20200126144149241.png)

Recheck your setting and click on `Apply`.

![](images/image-20200126144245763.png)

Select on the left `Container` and you can see if it's running.

Now you can access the Bazarr docker container by typing in your browser
http://your_synology_ip_or_your_synology_hostname:6767
and then follow the [[Setup-Guide]].

------

#### Install Bazarr using SSH

First create a `config` folder in your `docker`  folder and create also a `bazarr` folder in it.
then you ssh in to your Synology and you type one of the the following depending which image you want to use.

###### Stable build:
hotio/bazarr
>`sudo docker run -d --name Bazarr -v /volume1/docker/config/bazarr:/config -v /volume1/video/tv:/tv -v /volume1/video/movies:/movies -e PUID=1026 -e PGID=101 -p 6767:6767 hotio/bazarr:latest`

linuxserver/bazarr
>`sudo docker run -d --name Bazarr -v /volume1/docker/config/bazarr:/config -v /volume1/video/tv:/tv -v /volume1/video/movies:/movies -e PUID=1026 -e PGID=101 -p 6767:6767 linuxserver/bazarr:latest`

###### Development build:
hotio/bazarr
>`sudo docker run -d --name Bazarr -v /volume1/docker/config/bazarr:/config -v /volume1/video/tv:/tv -v /volume1/video/movies:/movies -e PUID=1026 -e PGID=101 -p 6767:6767 hotio/bazarr:unstable`

linuxserver/bazarr
>`sudo docker run -d --name Bazarr -v /volume1/docker/config/bazarr:/config -v /volume1/video/tv:/tv -v /volume1/video/movies:/movies -e PUID=1026 -e PGID=101 -p 6767:6767 linuxserver/bazarr:development`

**Extra info:**

>`--name Bazarr` = Container name.
`-v /volume1/docker/config/bazarr:/config` = Your path to your config location.
`-v /volume1/video/tv:/tv` = Your path to your tv shows/series.
`-v /volume1/video/movies:/movies` = Your path to your movies.
`-e PUID=1026` = Your PUID (*that we found earlier*).
`-e PGID=101` = Your PGID (*that we found earlier*).
`-p 6767:6767` = The ports Bazarr is going to use.
`hotio/bazarr:xxx` = Which image and build is going to be used. 

------

If you still decide to 



For his Wiki/Guide I used the following sources being that I don't have a Synology myself.

[Dr_Frankenstein's Tech Stuff](https://drfrankenstein.co.uk/2017/03/28/setting-up-radarr-in-docker-on-a-synology-nas/)

[NAS Guides](https://nasguides.wordpress.com/)

[DSM 6.2 Online Demo](https://demo.synology.com/en-global/dsm)

Help of some Synology users on the [Discord Server](https://discord.gg/MH2e2eb).

