# Dockerized Flask + Nginx + PostgreSQL Setup

## Overview
In this project, I set up a **Flask-based web application** running inside a **Docker container** with an **NGINX reverse proxy**. This setup enables containerized web development, making deployment and scaling easier.

---

## Topics Covered
- Setting up Docker and Docker-Compose  
- Creating a Flask application inside a Docker container  
- Configuring Nginx as a reverse proxy for the Flask app  
- Managing Docker containers using `docker-compose`  
- Troubleshooting Docker services  

---

## Step-by-Step Implementation

### **1️⃣ Setting Up Project Directory**
To start, create the project directory and move into it:
```bash
mkdir -p ~/flask-nginx
cd ~/flask-nginx
2️⃣ Creating the Flask Application
Creating the Flask App
bash


mkdir app && nano app/app.py
Add the following code inside app.py:




from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello, this is a simple Flask app running in Docker!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
Save and exit (CTRL + X, Y, Enter).

Creating a Requirements File
bash


nano app/requirements.txt
Add:

nginx


flask
Save and exit.

3️⃣ Creating the Flask Dockerfile
bash


nano app/Dockerfile
Add:

Dockerfile


FROM:3.9
WORKDIR /app
 . /app
RUN pip install -r requirements.txt
CMD ["", "app.py"]
Save and exit.

4️⃣ Creating the Nginx Configuration
Creating the Nginx Configuration File
bash


mkdir nginx && nano nginx/nginx.conf
Add:

nginx


server {
    listen 80;

    location / {
        proxy_pass http://flask:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
Save and exit.

Creating the Nginx Dockerfile
bash


nano nginx/Dockerfile
Add:

Dockerfile


FROM nginx:latest
RUN rm /etc/nginx/conf.d/default.conf
nginx.conf /etc/nginx/conf.d/
Save and exit.

5️⃣ Creating Docker-Compose File
bash


nano docker-compose.yml
Add:

yaml


version: '3'

services:
  flask:
    build: ./app
    container_name: flask_app
    ports:
      - "5000:5000"

  nginx:
    build: ./nginx
    container_name: nginx_proxy
    ports:
      - "80:80"
    depends_on:
      - flask
Save and exit.

6️⃣ Build and Run Containers
Run:

bash


sudo docker-compose up -d --build
7️⃣ Testing the Setup
In Browser
Open: ➡ http://10.0.5.12

Using curl
bash


curl http://10.0.5.12
Expected Output:

kotlin


Hello, this is a simple Flask app running in Docker!
8️⃣ Managing Containers
Stopping All Containers
bash


sudo docker-compose down
Restarting Containers
bash


sudo docker-compose up -d
Checking Running Containers
bash


sudo docker ps
Viewing Logs
bash


sudo docker-compose logs -f
Deliverables
📌 Deliverable 1: SSH Session

Screenshot of PuTTY or PowerShell SSH session from mgmt01 to docker01
Show elevation to root (sudo -i)
Run: ping champlain.edu
📌 Deliverable 2: Docker Running Confirmation
Run:

bash


sudo systemctl restart docker
sudo systemctl status docker
Screenshot confirming Docker Service is running
📌 Deliverable 3: Docker Version Check
Run:

bash


sudo docker version
Screenshot showing Docker version
📌 Deliverable 4: Hello World Test
Run:

bash


sudo docker run hello-world
Screenshot showing output
📌 Deliverable 5: Docker-Compose Version
Run:

bash


sudo docker-compose --version
Screenshot confirming docker-compose installation
📌 Deliverable 6: Flask Web Application

Screenshot showing "Hello, this is a simple Flask app running in Docker!"
Confirmed via browser or curl command
Troubleshooting
Checking if Docker is Running
bash


sudo systemctl restart docker
sudo systemctl status docker
Rebuilding Containers
bash


sudo docker-compose build --no-cache
Removing Unused Images
bash


sudo docker system prune -a
Notes
Key Takeaways
Learned how to configure and manage Docker containers
Docker-Compose makes it easy to manage multi-container applications
Nginx acts as a reverse proxy for Flask, making it publicly accessible
Challenges
Troubleshooting networking issues between containers
Ensuring correct permissions for running Docker commands
Reflections
Understanding Docker networking is crucial
Learning to debug Docker containers and logs helps fix deployment issues
🔗 Additional Resources
Docker Documentation
Flask Documentation
NGINX Documentation
📌 Back to Main Page