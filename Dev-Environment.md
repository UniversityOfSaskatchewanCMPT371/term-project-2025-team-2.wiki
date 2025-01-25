### Docker Container
1. Docker file and docker compose file located in dev folder
2. Run docker compose up -d to start container with repo root folder mapped into container, and port 3535 mapped to port 80
3. Nginx will be started, and hosting the site, may need to use hard reload to see any updates you make
4. Use docker attach dev-web-1 to run commands inside the dev container, such as prettier or eslint to check code