# Getting Started
Make sure to complete [Development Environment Setup](https://github.com/Monash-FIT3170/2025W1-Beastly-Brawl-Showdown/wiki/Development-Environment-Setup) to have the proper setup.
# Learning the Tech Stack
To ensure that you understand the technology stack consisting of primarily:
- [React](https://react.dev/)
- [ECMAScript](https://ecma-international.org/technical-committees/tc39/)
	- [TypeSript](https://www.typescriptlang.org/)

## Reading
### Complete the following tutorials/readings to get started: 
- https://www.typescriptlang.org/docs/handbook/2/basic-types.html
- https://react.dev/learn/tutorial-tic-tac-toe
- https://expressjs.com/en/guide/routing.html
- https://socket.io/docs/v4/

### Additional Readings
- System design model (https://www.youtube.com/watch?v=wo84LFzx5nI)
- Commonly used type patterns (https://www.typescriptlang.org/docs/handbook/unions-and-intersections.html)

# Docker
This tutorial sets up a Typescript project and builds it in Docker

### In WSL2 terminal
```sh
mkdir ts-app && cd ts-app
npm init -y
npm install typescript ts-node --save-dev
cd /home/<path>/ts-app
tsc --init
```
### Create src/index.ts file for the container to run
```ts
console.log("Hello from TypeScript!");
```
### Update package.json to include new file
```json
"scripts": {
  "dev": "ts-node src/index.ts"
}
```

### Writing `Dockerfile`
A set of instrutions used by Docker to build the container
This file is created in the root folder of the app
```dockerfile
# Dockerfile

FROM node:18-alpine

# Create app directory
WORKDIR /app

# Copy only package files initially (for caching)
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the source code
COPY . .

# Default command
CMD ["npm", "run", "dev"]
```
### Create `.dockerignore` file in the root folder of the app
This file is used to exclude files and folders from being sent to the Docker daemon when building an image using a Dockerfile
``` dockerignore
node_modules
dist
*.log
```

### Create `docker-compose.yml` for WSL + file mounting in the root folder of the app
A file used to configure and launch Docker containers easily
```yaml
version: '3.9'

services:
  app:
    build: .
    volumes:
      - .:/app
      - /app/node_modules    # creating new container node_modules avoids conflicts with local modules
    working_dir: /app
    command: npm run dev
    ports:
      - "3000:3000" # allows to connect to localhost
```
> `volumes: - .:/app` binds your WSL folder to the container, meaning that any changes made to the code within the container get saved locally too.

### Build docker container to run app using the docker-compose file created earlier
```sh
docker-compose up --build
```
>Changes in `src/index.ts` will auto-reload thanks to `ts-node-dev`

## Dev container: contains everything a developer needs to code
Gives a consistent and reproducible development environment regardless of host OS
>TO BE GIVEN AT A LATER DATE

## Mac Version

### Project Setup

Create a new TypeScript project:

```bash
mkdir ts-docker-app 
cd ts-docker-app
npm init -y
npm install typescript ts-node-dev @types/node --save-dev
tsc --init
```

Update `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src"]
}
```

Create `src/index.ts`:

```ts
console.log("Hello from Apple Silicon!");
```

### Docker Configuration

Create `Dockerfile` in the root folder of the app

```Dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

CMD ["npm", "run", "dev"]
```

Update `package.json`:

```json
"scripts": {
  "dev": "ts-node-dev --respawn --transpile-only src/index.ts"
}
```

Create `.dockerignore` in the root folder of the app

```
node_modules
dist
npm-debug.log
.DS_Store
.env
```

Create `docker-compose.yml` in the root folder of the app

```yaml
version: '3.9'

services:
  app:
    build:
      context: .
    container_name: ts_app
    volumes:
      - .:/app
      - /app/node_modules
    working_dir: /app
    command: npm run dev
    ports:
      - "3000:3000"
    platform: linux/arm64
```

### Running the App

To build and run the app:

```bash
docker-compose up --build
```

You should see:

```
Hello from Apple Silicon!
```

>Changes in `src/index.ts` will auto-reload thanks to `ts-node-dev`
