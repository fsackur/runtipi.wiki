# Forking the repo

# Running locally for dev
### Prerequisites
- Docker desktop up to date and running. Instructions: [Install Docker Engine](https://docs.docker.com/engine/install/)
- Docker-compose
- Node and NPM version 16+

### Prepare
Once you have forked the repo and cloned it on your local machine you can start to prepare the environment.
Create a `.env.dev` file with the following content :
```bash
ROOT_FOLDER=/Users/nicolas/Projects/runtipi # This is the folder were you cloned the repo
ROOT_FOLDER_HOST=/Users/nicolas/Projects/runtipi # Same ^
INTERNAL_IP=localhost
TIPI_VERSION=0.1.x # Use the version found in the VERSION file at the root folder
JWT_SECRET=secret
NGINX_PORT=80
PROXY_PORT=8080
```

### Run Tipi
1. Start the app with `npm run start:dev` from the root folder
2. Visit `localhost:3000` in your browser

### Stopping
When you have finished developing and stopped the server, the apps you've installed will still be running in their containers. To stop them and remove the images run:
`sudo ./scripts/stop.sh`


# Adding a new app 
### Prerequisites
- The app you want to add is free and open-source
- The app you want to add has an official and maintained docker image

### Getting started
1. Create a new branch with the name of the app you want to add
`git checkout -b app/<name_of_the_app>`
2. Inside the `apps` folder create a new folder for your app.
3. Create a new config.json file inside the newly create folder

```JSON with comments
{
  "name": "My super app",
  "available": true,
  "port": 8100,
  "id": "my-app", # This should be the same name as the folder
  "description": "", # Long description of the app
  "short_desc": "", # Short description of the app
  "author": "", # Link or name of the author 
  "source": "", # Link for git repo
  "image": "", # Square logo url of the app
  "form_fields": {} # Used to ask for more info to the user before installing. Will be explained further
}

```

4. In the same folder, create a `docker-compose.yml` file with your app config.

```yml
version: "3.7"
services:
  my-app: # Should be exact same name as "id" field in config.json
    container_name: my-app  # Should be exact same name as "id" field in config.json
    image: my-app:1.0.0 # Try to avoid "latest" tag. As it may break configs in the future.
    environment:
      - TZ=${TZ} # Can use any env variable. List in runtipi/templates/env-sample
    volumes:
      - ${APP_DATA_DIR}/data/config:/config #Always start the path with ${APP_DATA_DIR}. This will put all data inside app-data/my-app/data
      - ${APP_DATA_DIR}/data/projects:/projects
    ports:
      - ${APP_PORT}:8443
    restart: unless-stopped
    networks:
      - tipi_main_network
```