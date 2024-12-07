## Setting up the node environment
1. Install node, preferably using a version manager like `nvm`. Follow the guide from Node.js: https://nodejs.org/en/learn/getting-started/how-to-install-nodejs
2. Install docker, preferably via Docker Desktop to mitigate possible versioning issues. Follow this guide from Docker to either install Docker Desktop or their CLI tool: https://www.docker.com/get-started/
  a. If you plan on using Docker Desktop for WSL2, follow this guide to ensure proper functionality: https://docs.docker.com/desktop/features/wsl/
3. Clone this repository and `cd` into the root folder
4. Run Docker
5. From the root repository run `make`. This makefile will build the Docker container, install any node dependencies, and host the site locally. This script also launches a primmitive `watch` protocol that will recompile the site when changes are made while deployed.

