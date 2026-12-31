# Company Landing Page

A static, responsive landing page built with HTML5 and CSS3. It has no database, backend or external API.

## Project structure
- `index.html`: website content
- `style.css`: website design and mobile layout
- `Dockerfile`: instructions to build the image
- `Jenkinsfile`: pipeline stages
- `README.md`: project notes

## How Docker is used
The image is based on `nginx:alpine`. The website files are copied into Nginx's web folder. Nginx listens on container port 80, which is mapped to host port 9090.

## Jenkins deployment process
1. The `build-server` agent fetches the code from GitHub.
2. It builds the Docker image and logs in to Docker Hub with Jenkins credentials.
3. It pushes the image with the build number and `latest` tags.
4. The `deploy-server` agent checks Docker and pulls the latest image.
5. It removes the old container and runs the new one on port 9090.
6. It verifies the website with `curl`.
