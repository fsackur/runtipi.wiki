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
3. Create a new `config.json` file inside the newly create folder

```JSON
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

Choose a port which is not already used by another app. [See list](https://docs.google.com/spreadsheets/d/13U8MNCOiQjR4XohNCl9-CrmqS8_CA-oFEy3wrnJBJks/edit?usp=sharing)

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

### User defined environment variables
Sometimes an app is requiring more info to run it such as passwords or username. You can leverage the `form_fields` property in the `config.json` file to ask such information. Let's take for example Nextcloud. The image requires a username and password. We can simply add two fields in the config.json that will be presented to the user before installing

```JSON
{
  ...
  "form_fields": {
    "username": {
      "type": "text",
      "label": "Username",
      "max": 50,
      "min": 3,
      "required": true,
      "env_variable": "NEXTCLOUD_ADMIN_USER"
    },
    "password": {
      "type": "password",
      "label": "Password",
      "max": 50,
      "min": 3,
      "required": true,
      "env_variable": "NEXTCLOUD_ADMIN_PASSWORD"
    }
  }
}
```

You can choose between different types of fields. The app will automatically validate the user input before submitting.

| Type         | Description     | Example value |
|--------------|-----------------|------------|
| **text**     | Just a string of text      | username       |
| **password** | Will be hidden on typing  | password       |
| **email** | An email address | test@example.org |
| **number** | Any number | 123 |
| **fqdn** | Fully qualified domain name | example.org |
| **ip** | Any valid ipv4 address | 192.168.2.100 |
| **fqdnip** | Combination between ip and fqdn | 192.168.2.100 or example.org |

You can also define a min and max length of input with the corresponding properties.
The `env_variable` property is the name of the variable you'll use in your `docker-compose.yml` file. Be sure to have a unique name.

So if we take the Nextcloud example again, this is how you would use the `form_fields` inside your compose file.

```yml
version: "3.7"

services:
  nextcloud:
    container_name: nextcloud
    image: nextcloud:23.0.3-apache
    restart: unless-stopped
    ports:
      - ${APP_PORT}:80
    volumes:
      - ${APP_DATA_DIR}/data/nextcloud:/var/www/html
    environment:
      - NEXTCLOUD_ADMIN_USER=${NEXTCLOUD_ADMIN_USER}
      - NEXTCLOUD_ADMIN_PASSWORD=${NEXTCLOUD_ADMIN_PASSWORD}
```

`NEXTCLOUD_ADMIN_USER` and `NEXTCLOUD_ADMIN_PASSWORD` are coming from the user inputs.

### Default data folder
If your app requires default files or configuration, you can easily provide those by creating a `data` folder beside the app config.

```
├── apps
    |-- my-app
        |-- config.json
        |-- data
        |   |-- anything.conf
        |-- docker-compose.yml    
```

Anything placed under data will be copied over `app-data/<app-id>/data`
Then you can mount those files inside your compose file.

```yml
my-app:
    container_name: my-app
    restart: unless-stopped
    volumes:
      - ${APP_DATA_DIR}/data:/var/lib/config # Will mount the folder with `anything.conf` inside
```