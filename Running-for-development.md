# Running locally for dev
### Prerequisites
- Docker desktop up to date and running. Instructions: [Install Docker Engine](https://docs.docker.com/engine/install/)
- Docker-compose
- Node version 16+

### Prepare
Once you have forked the repo and cloned it on your local machine you can start to prepare the environment.
Create a `.env.dev` file with the following content :

```bash
POSTGRES_PASSWORD=postgres
ROOT_FOLDER=/Users/nicolas/Projects/runtipi # Change the path
ROOT_FOLDER_HOST=/Users/nicolas/Projects/runtipi # Same as ROOT_FOLDER
INTERNAL_IP=localhost
TIPI_VERSION=0.5.0
JWT_SECRET=secret
NGINX_PORT=80
PROXY_PORT=8080
DNS_IP=8.8.8.8
APPS_REPO_ID=7a92c8307e0a8074763c80be1fcfa4f87da6641daea9211aea6743b0116aba3b
APPS_REPO_URL=https://github.com/meienberger/runtipi-appstore
```
### Install dependencies
Tipi uses `pnpm` as a package manager and monorepo orchestrator. Install it with
`npm i -g pnpm`

Install the project dependencies
`pnpm i`

### Run Tipi
1. Start the app with `npm run start:dev` from the root folder
2. Visit `localhost:3000` in your browser

### Stopping
When you have finished developing and stopped the server, the apps you've installed will still be running in their containers. To stop them and remove the images run:
`sudo ./scripts/stop.sh`

### Using your own appstore repo
You can change the repository Tipi is using to retrieve the appstore in order to test new apps you added.

In `.env.dev` change the variables `APPS_REPO_ID` and `APPS_REPO_URL`. `APPS_REPO_ID` is a sha256sum of the url you can obtain it the following way:
```bash
echo -n <repo-url> | sha256sum | awk '{print $1}'`
```