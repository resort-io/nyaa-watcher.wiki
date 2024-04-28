# Docker Installation

The nyaa-watcher image can be used on **any platform that supports containers**. If you're using a Windows or Mac desktop/laptop and don't have Docker installed already, visit the [Docker release notes](https://docs.docker.com/desktop/release-notes/) for the latest version.

# Running the Container

All image tags can be found on [Docker Hub](https://hub.docker.com/r/resortdocker/nyaa-watcher/tags).

You can create and run the container using the [**docker cli**](#docker-cli) or with the [**Docker Desktop**](#docker-desktop) GUI.

## Parameters

The syntax for the volume parameter is `<host>:<container>`.

| Parameter       | Description                                                       |
|-----------------|-------------------------------------------------------------------|
| `-v /downloads` | Directory for downloaded torrent files.                           |
| `-v /watcher`   | Directory for watcher JSON files.                                 |
| `-e LOG_LEVEL`  | Log information level **(Optional)**. `INFO` (default) or `DEBUG` |
| `-e LOG_TIPS`   | Show tips in the log **(Optional)**. `true` (default) or `false`  |

## [docker cli](https://docs.docker.com/engine/reference/commandline/cli/)

* Use the `docker run` command to **create and start** the container.
* Use the `docker create` command to **only create** the container.

```docker
docker run
  --name=nyaa-watcher
  -v /path/to/torrent-client/watch:/downloads
  -v /path/to/appdata/nyaa-watcher:/watcher
  --restart unless-stopped
  resortdocker/nyaa-watcher:latest
```

```docker
docker run
  --name=nyaa-watcher
  -e LOG_LEVEL=DEBUG
  -e LOG_TIPS=false
  -v /path/to/torrent-client/watch:/downloads
  -v /path/to/appdata/nyaa-watcher:/watcher
  --restart unless-stopped
  resortdocker/nyaa-watcher:latest
```

## [Docker Desktop](https://docs.docker.com/desktop/release-notes/)

* Run the `docker pull` command to pull the latest image from Docker Hub.
```docker
docker pull resortdocker/nyaa-watcher:latest
```
* Open the Docker Desktop application and click the **Images** tab in the left sidebar.
* Within the list of images and under the **Actions** column, click the **Run** button for the `nyaa-watcher` image.
* In the **Optional Settings** dropdown, input both of your **host volume paths** for the `/downloads` and `/watcher` **container paths**.
* Click the **Run** to start the container.

> You can enable Docker to run at startup to automatically start the container.
