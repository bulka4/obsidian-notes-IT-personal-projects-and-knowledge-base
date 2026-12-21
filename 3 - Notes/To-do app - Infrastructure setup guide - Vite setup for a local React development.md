Tags: [[__My_projects]]
#MyProjects 

# Introduction
In order to setup Vite for testing locally React frontend without using kind:
# First time - set up Vite
- Install Node.js (`v18.17.0`) and npm (`9.6.7`)
- run the command in the project's folder:
  ```bash
  npm create vite@5 .
  ```
  - Choose options:
	  - `React`
	  - `TypeScript + SWC` (SWC is a fast compiler written in Rust that transforms TypeScript/JSX into JavaScript.)
  - Run:
	```bash
	npm install  # install packages from package.json
	npm run dev  # Start the Vite development HTTP server
	```
# Every time - start HTTP server
After doing this, every time we want to run the HTTP server, we just run:
```bash
npm run dev
```