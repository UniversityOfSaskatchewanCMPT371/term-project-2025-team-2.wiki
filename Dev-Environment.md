### Docker Container 
1. Docker file and docker compose file located in dev folder
2. Run `docker compose up -d` to start container with repo root folder mapped into container, and port 5173 mapped through
3. Use `Docker attach "container name"`, to open container terminal
4. Use `npm run dev` to start vite development server
5. See package.json for all script commands, some are: 'style' - to run linter and prettier on all files