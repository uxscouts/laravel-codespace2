Set Up For Codespaces with React

To set up a React frontend for Laravel development in GitHub Codespaces, use a pre-configured template like butburg/laravel-11-sail-codespace or mikebronner/laravel-codespaces-app-template. Then, configure your .devcontainer/devcontainer.json to forward both the Laravel port (8000) and the Vite React development port (5173).

Step 1: Launch the Repository

(1) Navigate to your chosen Laravel template (or the official Laravel React Starter Kit) on GitHub.
(2) Click the green Code button, select the Codespaces tab, and click Create codespace on main.

Step 2: Configure Ports and Commands


Modify your .devcontainer/devcontainer.json file to automatically install dependencies, expose the right ports, and set up your environment:


{
  "image": "mcr.microsoft.com/devcontainers/universal:2",
  "forwardPorts": [8000, 5173],
  "portsAttributes": {
    "8000": { "label": "Laravel App" },
    "5173": { "label": "Vite/React Dev Server" }
  },
  "postCreateCommand": "cp .env.example .env && composer install && npm install && php artisan key:generate"
}


Step 3: Run the Servers

(1) Open your terminal in Codespaces.
(2) Start Laravel: php artisan serve --host=0.0.0.0
(3) In a split terminal, start your React/Vite development server: npm run dev -- --host
(4) Go to the Ports tab in your Codespace panel to ensure both ports are running and set their visibility to Public if prompted for external access.



----------------------------------------------------------------------------

To add Laravel Breeze with Inertia and React, alongside a persistent MySQL database in GitHub Codespaces, you must update your .devcontainer/ configurations to orchestrate multiple Docker containers using Docker Compose.

🗂️ 1. Project Directory Structure

Ensure your root project folder contains a .devcontainer directory with these exact two files:

.
├── .devcontainer/
│   ├── devcontainer.json
│   └── docker-compose.yml
├── .env.example
└── ... (rest of your Laravel files)


📑 2. Dev Container Configuration


Replace your .devcontainer/devcontainer.json file with the following configuration. It targets the Docker Compose setup, forwards the necessary ports, and executes the installation commands sequentially.


{
  "name": "Laravel React MySQL Codespace",
  "dockerComposeFile": "docker-compose.yml",
  "service": "app",
  "workspaceFolder": "/workspace",
  "forwardPorts": [8000, 5173, 3306],
  "portsAttributes": {
    "8000": { "label": "Laravel Backend", "onAutoForward": "openBrowser" },
    "5173": { "label": "Vite/React Frontend" },
    "3306": { "label": "MySQL Database" }
  },
  "postCreateCommand": "bash .devcontainer/setup.sh"
}


📑 3. Multi-Container Orchestration


Create or update .devcontainer/docker-compose.yml to define your application runtime and a dedicated, persistent MySQL database container.


version: '3.8'

services:
  app:
    image: ://microsoft.com
    volumes:
      - ..:/workspace:cached
    network_mode: service:db # Shares localhost network with DB for easier mapping
    command: /bin/sh -c "while sleep 1000; do :; done"

  db:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: laravel
      MYSQL_USER: sail
      MYSQL_PASSWORD: password
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data: # Ensures data persists when codespace stops/rebuilds


📑 4. Automated Installation Script


Create a setup script at .devcontainer/setup.sh to install Composer dependencies, set up your .env, fetch the Laravel Breeze React scaffold, and compile the assets.


#!/bin/bash

# 1. Initialize environment file
if [ ! -f .env ]; then
    cp .env.example .env
    # Update DB credentials in .env to match docker-compose
    sed -i 's/DB_HOST=.*/DB_HOST=127.0.0.1/' .env
    sed -i 's/DB_DATABASE=.*/DB_DATABASE=laravel/' .env
    sed -i 's/DB_USERNAME=.*/DB_USERNAME=sail/' .env
    sed -i 's/DB_PASSWORD=.*/DB_PASSWORD=password/' .env
fi

# 2. Install PHP backend dependencies
composer install
php artisan key:generate

# 3. Pull Laravel Breeze & Inertia React stack
composer require laravel/breeze --dev
php artisan breeze:install react --ssr --typescript

# 4. Install Node dependencies
npm install

# 5. Run initial database migrations
php artisan migrate --force



📑 5. Launch and Run Environment

(1) Commit and push these files to your repository, then Rebuild Container in Codespaces.
(2) Open a terminal split to run both processes:
    Terminal 1 (Backend): php artisan serve --host=0.0.0.0
    Terminal 2 (Frontend): npm run dev -- --host
    
Would you like me to show you how to write an Inertia page component in React to test data fetching from your new MySQL database?


--------------------------------------------------------------------------------------



# Codespaces Template for Laravel Apps

 ## Codespace Setup
 1. Make sure you are signing commits on all repositories, follow this guide:
   https://docs.github.com/en/codespaces/managing-your-codespaces/managing-gpg-verification-for-github-codespaces
 2. Downloand and install the recommended fonts on your system:
   - [MesloLGS NF Regular.ttf](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Regular.ttf)
   - [MesloLGS NF Bold.ttf](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Bold.ttf)
   - [MesloLGS NF Italic.ttf](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Italic.ttf)
   - [MesloLGS NF Bold Italic.ttf](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Bold%20Italic.ttf)
 3. Create your codespace.
 4. If you don't yet have a `.env` file, copy `.env.example` to `.env`:
   ```
   cp .env.example .env
   ```
 5. Run `composer update`.
 6. You will be prompted for a GitHub access token, be sure to use the link for
   private repositories.
 7. Run `pa key:generate`.
 8. Once booted, change the HTTP port to have a visibility of "Private to
   Organization".
 9. Copy the new HTTPS URL and set the `APP_URL` environment variable in `.env`.
 10. You should now be able to access Bid Manager via that URL in your browser,
   as well as via REST API calls.
