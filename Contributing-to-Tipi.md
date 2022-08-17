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