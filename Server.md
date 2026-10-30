SEE has another project for creating and managing dedicated server instances.
For deployment we are using Docker.

This project can be found [here](https://github.com/uni-bremen-agst/SEE-Server).

# Installing

## Clone the Project

```sh
git clone https://github.com/uni-bremen-agst/SEE-Server.git
# or git clone git@github.com:uni-bremen-agst/SEE-Server.git
cd SEE-Server
```
You can then choose to either use the prebuild images or build them by yourself.

## Pull Container Images

To pull the Backend and Frontend images as well as the Traefik reverse proxy, execute:

```sh
docker compose pull
# or using Podman Compose
podman-compose pull
```

## Build Container Images

Alternatively, you can build the container images locally using the following commands:

```sh
docker compose build
# or
podman-compose build
```

You also need the actual SEE game server image, which is not part of the compose file, as it is indirectly spawned by the back-end container.
This image needs to be available on the Docker/Podman instance that is made available to the Backend (cmp. `DOCKER_SOCKET`).

It is recommended to use the prebuilt images here:

```sh
docker pull ghcr.io/uni-bremen-agst/see-gameserver:latest
# or using Podman
podman pull ghcr.io/uni-bremen-agst/see-gameserver:latest
```

## Create Data Directory

The data directory will be mounted into the backend container to store persistent data.
From the repository root, execute:

```sh
mkdir backend-data
```

## Start the server

To start the server:

```sh
docker compose up -d
# or
podman-compose up -d
```

## Stop the Server

```sh
docker compose down
```

# Configuration

To run this project, you will need to configure the following environment variables in your local `.env` file.

In `.env-example` we provide you with an example configuration.
Simply copy the content into your own file and adjust it to your needs.

Note that dotfiles, filenames starting with a `.`, might be hidden depending on your operating system and configuration.

> [!IMPORTANT]<br/>
> Remember to change the admin username and password as well as the JWT secret and the Livekit access keys.

| Variable                 | Description                                                   |
|--------------------------|---------------------------------------------------------------|
| `DOMAIN_NAME`            | Domain under which the frontend/backend should be served      |
| `EXTERNAL_PORT`          | Port to expose the compose stack (default: 80)                |
| `DOCKER_SOCKET`          | Docker/Podman socket used to spawn new server instances       |
| `DOCKER_EXTERNAL_HOST`   | Public IPv4 address to register the game server               |
| `DOCKER_IMAGE_NAME`      | Docker image of the game server                               |
| `JWT_SECRET`             | Secret used to sign auth tokens                               |
| `JWT_EXPIRATION`         | Duration of token validity                                    |
| `ADD_ADMIN_USERNAME`     | Creates a new admin user account with this username           |
| `ADD_ADMIN_PASSWORD`     | Creates a new admin user account with this password           |
| `LIVEKIT_HOST`           | Hostname of the Livekit server to use                         |
| `LIVEKIT_API_PORT`       | Port of the Livekit server                                    |
| `LIVEKIT_RTC_PORT`       | RTC Port of the Livekit server                                |
| `LIVEKIT_TURN_PORT`      | Turn Port of the Livekit server (if TURN is enabled)          |
| `LIVEKIT_API_KEY`        | API key for the Livekit server                                |
| `LIVEKIT_API_SECRET`     | API secret for the Livekit server                             |
| `LIVEKIT_TOKEN_DURATION` | Duration how long a Livekit token should be valid             |

You can generate a new 64-bit random JWT secret using the following command:

```sh
openssl rand -base64 64 | tr -d '\n' && echo
```