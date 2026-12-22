# 🚀 Getting started

## Prerequisites
- WSL
- Docker or equivalent container runtime
- Docker Compose
- Git
- Node 22
```bash
curl -fsSL https://deb.nodesource.com/setup_22.x -o nodesource_setup.sh
sudo bash nodesource_setup.sh
sudo apt install -y nodejs
```

- pnpm
```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

## Getting started
1. Clone the repository in WSL
   ```bash
   git clone https://github.com/xprtz/cms.git
   ````
2. Create the .env file from the sample file
   ```bash
   cp .env.example .env
   ```
3. Modify some values in the .env file
   - `ADMINPASSWORD`: The password of the admin user, should not contain hashes. The default value in the sample contains a hash, so it will not work.
   - `STRAPIPASSWORD`: The password of the strapi user, should not contain hashes.
   - `AZURE_ENDPOINT`: The connection string of the Azure Communication Services. Go to the Azure portal and get the key there or ask Maarten.
4. Build the Docker images. (NB: The credentials in the .env files will be placed in a volume, so if you need to change them later make sure to remove this volume and rebuild the docker images)
   ```bash
   docker compose build
   ```
5. Start the containers
   ```bash
   docker compose up
   ```
6. In another terminal, install dependencies and start the application
    ```bash
    pnpm install
    pnpm develop
    ```

7. To transfer data into the CMS, run:
   ```bash
   pnpm run strapi transfer --from <your-cms-endpoint> --from-token <your-cms-access-token>
   ```
   Go to the XPRTZ vault and get the details there.

8. Open the Strapi admin panel in your browser
   ```bash
   http://localhost:1337/admin
   ```
