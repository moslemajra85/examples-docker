# Docker Learning Journey 🐳

**A hands-on guide for beginners - Learn Docker by building real projects!**

---

## Table of Contents

1. [Experiment 2: Python Number Guessing Game](#experiment-2-python-number-guessing-game)
2. [Experiment 3: Multi-Container Magic](#experiment-3-multi-container-magic)
3. [Deep Dive: Docker Volumes](#deep-dive-docker-volumes)
4. [Quick Reference](#quick-reference)
5. [Challenges & Practice](#challenges--practice)

---

# Experiment 2: Python Number Guessing Game 🎮🐍

## What You'll Build

A fun command-line game where:

- The computer picks a secret number
- You try to guess it
- It gives you hints (higher/lower)
- Keeps track of your score!

## Step 1: Create the Game Code

Create a new folder and write the Python game:

```bash
# Create a new project folder
cd ~
mkdir docker-python-game
cd docker-python-game
```

Create `game.py`:

```python
import random
import time

def print_banner():
    print("""
    ╔═══════════════════════════════════════╗
    ║   🎮 NUMBER GUESSING GAME 🎮          ║
    ║   Running in a Docker Container!      ║
    ╔═══════════════════════════════════════╗
    """)

def play_game():
    print_banner()

    print("🎯 I'm thinking of a number between 1 and 100...")
    secret_number = random.randint(1, 100)
    attempts = 0
    start_time = time.time()

    while True:
        try:
            guess = input("\n🤔 Your guess: ")

            if guess.lower() == 'quit':
                print(f"\n👋 Thanks for playing! The number was {secret_number}")
                break

            guess = int(guess)
            attempts += 1

            if guess < 1 or guess > 100:
                print("⚠️  Please guess between 1 and 100!")
                continue

            if guess < secret_number:
                print("📈 Higher! Try a bigger number.")
            elif guess > secret_number:
                print("📉 Lower! Try a smaller number.")
            else:
                elapsed_time = int(time.time() - start_time)
                print(f"\n🎉 CORRECT! You found it!")
                print(f"✨ Number: {secret_number}")
                print(f"🎯 Attempts: {attempts}")
                print(f"⏱️  Time: {elapsed_time} seconds")

                # Calculate score
                score = max(100 - (attempts * 5) - elapsed_time, 0)
                print(f"⭐ Score: {score} points")

                play_again = input("\n🔄 Play again? (yes/no): ")
                if play_again.lower() in ['yes', 'y']:
                    play_game()
                else:
                    print("\n👋 Thanks for playing!")
                break

        except ValueError:
            print("❌ Please enter a valid number (or 'quit' to exit)")
        except KeyboardInterrupt:
            print(f"\n\n👋 Game interrupted! The number was {secret_number}")
            break

if __name__ == "__main__":
    play_game()
```

## Step 2: Create the Dockerfile

Create a file named `Dockerfile` (no extension):

```dockerfile
# Step 1: Choose the base image (our foundation)
FROM python:3.11-slim

# Step 2: Set the working directory inside the container
WORKDIR /app

# Step 3: Copy our game into the container
COPY game.py .

# Step 4: What command to run when container starts
CMD ["python", "game.py"]
```

### 🎓 Understanding the Dockerfile:

| Line                        | What it means                                                  |
| --------------------------- | -------------------------------------------------------------- |
| `FROM python:3.11-slim`     | Start with a pre-made image that has Python installed          |
| `WORKDIR /app`              | Set the "current folder" inside the container (like `cd /app`) |
| `COPY game.py .`            | Copy the game file from your computer into the container       |
| `CMD ["python", "game.py"]` | The command to run when the container starts                   |

## Step 3: Build the Image

```bash
docker build -t python-game .
```

**What's happening?**

- `docker build` = Build an image
- `-t python-game` = Tag (name) it "python-game"
- `.` = Use the Dockerfile in the current directory

You'll see output showing each layer being built!

Check your new image:

```bash
docker images | grep python-game
```

## Step 4: Run the Game

```bash
docker run -it --rm python-game
```

**New flags:**

- `-it` = Interactive Terminal (so you can type your guesses)
  - `-i` = Keep input open
  - `-t` = Allocate a terminal
- `--rm` = Automatically delete the container when you exit

**Play the game!** 🎉

## Common Commands

```bash
# Run the game
docker run -it --rm python-game

# Run with a specific name
docker run -it --name mygame python-game

# If you get "name already in use" error:
docker rm mygame  # Remove the old container first

# See the image history (how it was built)
docker history python-game

# See detailed image info
docker inspect python-game
```

## Advanced: Adding Difficulty Levels

Create an enhanced version with difficulty selector. Replace the content of `game.py`:

```python
import random
import time
import sys

def print_banner():
    print("""
    ╔═══════════════════════════════════════╗
    ║   🎮 NUMBER GUESSING GAME 🎮          ║
    ║   Running in a Docker Container!      ║
    ╔═══════════════════════════════════════╗
    """)

def choose_difficulty():
    print("\n🎚️  Choose difficulty:")
    print("1. 😊 Easy (1-50, unlimited guesses)")
    print("2. 🤔 Medium (1-100, 10 guesses)")
    print("3. 😈 Hard (1-200, 7 guesses)")

    while True:
        choice = input("\nEnter 1, 2, or 3: ")
        if choice == '1':
            return 50, float('inf'), "Easy"
        elif choice == '2':
            return 100, 10, "Medium"
        elif choice == '3':
            return 200, 7, "Hard"
        else:
            print("❌ Invalid choice! Pick 1, 2, or 3")

def play_game():
    print_banner()

    max_num, max_attempts, difficulty = choose_difficulty()

    print(f"\n🎯 Difficulty: {difficulty}")
    print(f"🔢 I'm thinking of a number between 1 and {max_num}...")
    if max_attempts != float('inf'):
        print(f"⚠️  You have {max_attempts} attempts!")

    secret_number = random.randint(1, max_num)
    attempts = 0
    start_time = time.time()

    while attempts < max_attempts:
        try:
            remaining = max_attempts - attempts if max_attempts != float('inf') else "∞"
            guess = input(f"\n🤔 Your guess (attempts left: {remaining}): ")

            if guess.lower() == 'quit':
                print(f"\n👋 Thanks for playing! The number was {secret_number}")
                sys.exit(0)

            guess = int(guess)
            attempts += 1

            if guess < 1 or guess > max_num:
                print(f"⚠️  Please guess between 1 and {max_num}!")
                continue

            if guess < secret_number:
                diff = secret_number - guess
                if diff > 20:
                    print("📈 Way higher! 🔥")
                else:
                    print("📈 A bit higher!")
            elif guess > secret_number:
                diff = guess - secret_number
                if diff > 20:
                    print("📉 Way lower! 🧊")
                else:
                    print("📉 A bit lower!")
            else:
                elapsed_time = int(time.time() - start_time)
                print(f"\n🎉 JACKPOT! You found it!")
                print(f"✨ Number: {secret_number}")
                print(f"🎯 Attempts: {attempts}")
                print(f"⏱️  Time: {elapsed_time} seconds")

                # Calculate score based on difficulty
                base_score = {"Easy": 50, "Medium": 100, "Hard": 200}[difficulty]
                score = max(base_score - (attempts * 5) - elapsed_time, 0)
                print(f"⭐ Score: {score} points")

                play_again = input("\n🔄 Play again? (yes/no): ")
                if play_again.lower() in ['yes', 'y']:
                    play_game()
                else:
                    print("\n👋 Thanks for playing!")
                return

        except ValueError:
            print("❌ Please enter a valid number (or 'quit' to exit)")
        except KeyboardInterrupt:
            print(f"\n\n👋 Game interrupted! The number was {secret_number}")
            sys.exit(0)

    # Ran out of attempts
    print(f"\n💀 Game Over! You ran out of attempts!")
    print(f"🔢 The number was: {secret_number}")
    play_again = input("\n🔄 Try again? (yes/no): ")
    if play_again.lower() in ['yes', 'y']:
        play_game()

if __name__ == "__main__":
    try:
        play_game()
    except EOFError:
        print("\n👋 Goodbye!")
```

Rebuild and test:

```bash
docker build -t python-game .
docker run -it --rm python-game
```

---

# Experiment 3: Multi-Container Magic 🎪🐳

## What You'll Build

- A **Python web app** that shows a visitor counter
- A **Redis database** that stores the count
- Two containers working together through a **Docker network**!

## Project Structure

```
docker-multi-container/
├── app.py                 # Flask web application
├── requirements.txt       # Python dependencies
├── Dockerfile            # Instructions to build the web app
└── docker-compose.yml    # Orchestrates all containers
```

## Step 1: Set Up the Project

```bash
cd ~
mkdir docker-multi-container
cd docker-multi-container
```

## Step 2: Create the Web Application

Create `app.py`:

```python
from flask import Flask
import redis
import os
import socket

app = Flask(__name__)

# Connect to Redis (using container name as hostname!)
redis_host = os.environ.get('REDIS_HOST', 'redis')
cache = redis.Redis(host=redis_host, port=6379)

def get_hit_count():
    retries = 5
    while True:
        try:
            return cache.incr('hits')
        except redis.exceptions.ConnectionError as exc:
            if retries == 0:
                raise exc
            retries -= 1

@app.route('/')
def hello():
    count = get_hit_count()
    hostname = socket.gethostname()

    html = f'''
    <!DOCTYPE html>
    <html>
    <head>
        <title>Multi-Container App</title>
        <style>
            body {{
                font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
                background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
                color: white;
                display: flex;
                justify-content: center;
                align-items: center;
                height: 100vh;
                margin: 0;
            }}
            .container {{
                background: rgba(255,255,255,0.1);
                padding: 50px;
                border-radius: 20px;
                box-shadow: 0 8px 32px rgba(0,0,0,0.3);
                text-align: center;
            }}
            .counter {{
                font-size: 72px;
                margin: 30px 0;
                background: rgba(255,255,255,0.2);
                padding: 30px;
                border-radius: 15px;
            }}
            .info {{
                background: rgba(255,255,255,0.15);
                padding: 20px;
                border-radius: 10px;
                margin-top: 20px;
                font-size: 14px;
            }}
            button {{
                background: #ff6b6b;
                color: white;
                border: none;
                padding: 15px 30px;
                font-size: 18px;
                border-radius: 10px;
                cursor: pointer;
                margin: 10px;
            }}
            button:hover {{
                background: #ff5252;
            }}
        </style>
    </head>
    <body>
        <div class="container">
            <h1>🎪 Multi-Container App!</h1>
            <p>This page has been visited:</p>
            <div class="counter">🎯 {count} times</div>

            <button onclick="location.reload()">Refresh Counter</button>

            <div class="info">
                <p><strong>🐳 Container Info:</strong></p>
                <p>Web App Container: {hostname}</p>
                <p>Database: Redis (in separate container)</p>
                <p><strong>💡 Try this:</strong> Refresh the page and watch the counter go up!<br>
                Even if you restart the web app, the count is saved!</p>
            </div>
        </div>
    </body>
    </html>
    '''
    return html

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
```

## Step 3: Create Requirements File

Create `requirements.txt`:

```
flask==3.0.0
redis==5.0.1
```

## Step 4: Create the Dockerfile

Create `Dockerfile`:

```dockerfile
# Use Python base image
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Copy requirements first (for better caching!)
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the app code
COPY app.py .

# Expose port 5000 (Flask default)
EXPOSE 5000

# Run the Flask app
CMD ["python", "app.py"]
```

## Step 5: Create Docker Compose File

Create `docker-compose.yml`:

```yaml
version: "3.8"

services:
  # Redis database
  redis:
    image: redis:alpine
    container_name: my-redis
    networks:
      - mynetwork

  # Web application
  web:
    build: .
    container_name: my-webapp
    ports:
      - "5000:5000"
    networks:
      - mynetwork
    depends_on:
      - redis
    environment:
      - REDIS_HOST=redis

networks:
  mynetwork:
    driver: bridge
```

### 🎓 Understanding docker-compose.yml:

| Section               | What it means                                          |
| --------------------- | ------------------------------------------------------ |
| `services:`           | List of containers to run                              |
| `redis:`              | First service (Redis database)                         |
| `image: redis:alpine` | Use the official Redis image                           |
| `web:`                | Second service (our Flask app)                         |
| `build: .`            | Build from Dockerfile in current directory             |
| `ports:`              | Map port 5000 from container to your computer          |
| `depends_on:`         | Start Redis before web app                             |
| `networks:`           | Create a private network for containers to communicate |

## Step 6: Run Everything!

```bash
# Start all services
docker-compose up -d

# Check what's running
docker-compose ps

# View logs
docker-compose logs -f
```

**Visit:** http://localhost:5000

Refresh the page and watch the counter increase! 🎉

## Testing Container Communication

```bash
# See both containers running
docker ps

# Check logs from web app
docker logs my-webapp

# Check logs from Redis
docker logs my-redis

# Go inside the web container
docker exec -it my-webapp bash

# Inside container, ping Redis by name
ping redis

# Exit
exit
```

## Useful Docker Compose Commands

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View running services
docker-compose ps

# View logs from all containers
docker-compose logs

# View logs from specific service
docker-compose logs web
docker-compose logs redis

# Follow logs in real-time
docker-compose logs -f

# Restart a service
docker-compose restart web

# Rebuild and restart
docker-compose up -d --build

# Stop and remove everything (including volumes)
docker-compose down -v
```

## Scaling the Application

Run multiple web servers sharing the same database:

```bash
# Run 3 web app instances
docker-compose up -d --scale web=3

# Check them running
docker ps
```

Note: You'll need to adjust port mapping for this to work properly. Advanced topic!

## Advanced: Enhanced Web App with Reset Button

Update `app.py`:

```python
from flask import Flask, request
import redis
import os
import socket

app = Flask(__name__)

redis_host = os.environ.get('REDIS_HOST', 'redis')
cache = redis.Redis(host=redis_host, port=6379)

def get_hit_count():
    try:
        return cache.get('hits').decode('utf-8') if cache.get('hits') else '0'
    except:
        return '0'

@app.route('/')
def hello():
    cache.incr('hits')
    count = get_hit_count()
    hostname = socket.gethostname()

    html = f'''
    <!DOCTYPE html>
    <html>
    <head>
        <title>Multi-Container App</title>
        <style>
            body {{
                font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
                background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
                color: white;
                display: flex;
                justify-content: center;
                align-items: center;
                min-height: 100vh;
                margin: 0;
            }}
            .container {{
                background: rgba(255,255,255,0.1);
                padding: 50px;
                border-radius: 20px;
                box-shadow: 0 8px 32px rgba(0,0,0,0.3);
                text-align: center;
                max-width: 600px;
            }}
            .counter {{
                font-size: 72px;
                margin: 30px 0;
                background: rgba(255,255,255,0.2);
                padding: 30px;
                border-radius: 15px;
            }}
            .info {{
                background: rgba(255,255,255,0.15);
                padding: 20px;
                border-radius: 10px;
                margin-top: 20px;
                font-size: 14px;
            }}
            button {{
                background: #ff6b6b;
                color: white;
                border: none;
                padding: 15px 30px;
                font-size: 18px;
                border-radius: 10px;
                cursor: pointer;
                margin: 10px;
                transition: all 0.3s;
            }}
            button:hover {{
                background: #ff5252;
                transform: scale(1.05);
            }}
            .stats {{
                display: grid;
                grid-template-columns: 1fr 1fr;
                gap: 15px;
                margin: 20px 0;
            }}
            .stat {{
                background: rgba(255,255,255,0.15);
                padding: 15px;
                border-radius: 10px;
            }}
        </style>
    </head>
    <body>
        <div class="container">
            <h1>🎪 Multi-Container App!</h1>
            <p>Total Visits:</p>
            <div class="counter">🎯 {count}</div>

            <button onclick="location.reload()">🔄 Refresh</button>
            <button onclick="reset()">🗑️ Reset Counter</button>

            <div class="stats">
                <div class="stat">
                    <strong>🐳 Container</strong><br>{hostname[:12]}
                </div>
                <div class="stat">
                    <strong>💾 Database</strong><br>Redis
                </div>
            </div>

            <div class="info">
                <p><strong>💡 What's Happening?</strong></p>
                <p>• Web app runs in one container<br>
                • Redis database in another<br>
                • They talk via Docker network<br>
                • Data survives restarts!</p>
            </div>
        </div>

        <script>
            function reset() {{
                if(confirm('Reset the counter to 0?')) {{
                    fetch('/reset').then(() => location.reload());
                }}
            }}
        </script>
    </body>
    </html>
    '''
    return html

@app.route('/reset')
def reset():
    cache.set('hits', 0)
    return 'OK'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
```

Rebuild and restart:

```bash
docker-compose up -d --build
```

---

# Deep Dive: Docker Volumes 💾

## The Problem: Data Disappears!

When you delete a container, all its data is lost. Try this:

```bash
# In your multi-container app
cd ~/docker-multi-container

# Get the counter to 10 by refreshing the page
# Then destroy everything:
docker-compose down

# Start again:
docker-compose up -d
```

**The counter is back to zero!** 😱

## Solution: Volumes!

Volumes are like USB drives for containers:

- Store data on your computer (the host)
- Mount into containers
- **Survive when containers are deleted**
- Can be shared between containers

## Three Types of Volumes

### 1. Named Volumes (Recommended for databases)

```yaml
volumes:
  - my-data:/path/in/container
```

### 2. Bind Mounts (Great for development)

```yaml
volumes:
  - ./my-folder:/path/in/container
```

### 3. Anonymous Volumes

```yaml
volumes:
  - /path/in/container
```

## Experiment: Making Redis Data Persistent

Update `docker-compose.yml`:

```yaml
version: "3.8"

services:
  redis:
    image: redis:alpine
    container_name: my-redis
    networks:
      - mynetwork
    volumes:
      # Add persistent volume for Redis data
      - redis-data:/data
    command: redis-server --appendonly yes

  web:
    build: .
    container_name: my-webapp
    ports:
      - "5000:5000"
    networks:
      - mynetwork
    depends_on:
      - redis
    environment:
      - REDIS_HOST=redis

networks:
  mynetwork:
    driver: bridge

volumes:
  # Define the volume
  redis-data:
    driver: local
```

**What changed?**

1. Added `volumes:` section to define `redis-data`
2. Mounted the volume in Redis service
3. Added Redis command to enable persistence

Test it:

```bash
# Start the app
docker-compose up -d

# Visit http://localhost:5000 and get counter to 15

# Destroy everything
docker-compose down

# Volume still exists!
docker volume ls | grep redis

# Start again
docker-compose up -d
```

**The counter remembers!** 🎉

## Volume Management Commands

```bash
# List all volumes
docker volume ls

# Create a volume
docker volume create my-volume

# Inspect a volume
docker volume inspect my-volume

# Remove a volume
docker volume rm my-volume

# Remove all unused volumes
docker volume prune

# Remove volumes when stopping compose
docker-compose down -v
```

## Experiment: Bind Mounts for Development

Create a development setup where code changes appear instantly:

```bash
cd ~
mkdir docker-dev-demo
cd docker-dev-demo
```

Create `server.py`:

```python
from flask import Flask
import datetime

app = Flask(__name__)

@app.route('/')
def home():
    return f'''
    <html>
    <head>
        <title>Development Mode</title>
        <style>
            body {{
                font-family: Arial;
                text-align: center;
                padding: 50px;
                background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
                color: white;
            }}
            .container {{
                background: rgba(255,255,255,0.1);
                padding: 50px;
                border-radius: 20px;
                max-width: 600px;
                margin: 0 auto;
            }}
        </style>
    </head>
    <body>
        <div class="container">
            <h1>🚀 Development Mode Active!</h1>
            <p>Current time: {datetime.datetime.now()}</p>
            <p>Edit server.py and watch changes appear instantly!</p>
        </div>
    </body>
    </html>
    '''

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
```

Create `requirements.txt`:

```
flask==3.0.0
```

Create `Dockerfile`:

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY server.py .
CMD ["python", "server.py"]
```

Build and run with bind mount:

```bash
# Build the image
docker build -t dev-app .

# Run with bind mount
docker run -d \
  --name dev-server \
  -p 5555:5000 \
  -v $(pwd)/server.py:/app/server.py \
  dev-app
```

Visit http://localhost:5555

Now edit `server.py` (change some text), save, and **refresh your browser** - changes appear instantly!

## Backing Up and Restoring Volumes

### Backup a volume:

```bash
# Create a backup of a volume
docker run --rm \
  -v my-volume:/data \
  -v $(pwd):/backup \
  ubuntu tar czf /backup/my-backup.tar.gz -C /data .
```

### Restore a volume:

```bash
# Restore from backup
docker run --rm \
  -v my-volume:/data \
  -v $(pwd):/backup \
  ubuntu tar xzf /backup/my-backup.tar.gz -C /data
```

## Real-World Example: Blog with MySQL

Create `docker-compose.yml`:

```yaml
version: "3.8"

services:
  # MySQL Database
  db:
    image: mysql:8.0
    container_name: blog-mysql
    environment:
      MYSQL_ROOT_PASSWORD: secretpass
      MYSQL_DATABASE: blogdb
      MYSQL_USER: blogger
      MYSQL_PASSWORD: blogpass
    volumes:
      # Persistent MySQL data
      - mysql-data:/var/lib/mysql
    networks:
      - blog-network

  # Database Admin Interface
  adminer:
    image: adminer
    container_name: blog-admin
    ports:
      - "8080:8080"
    networks:
      - blog-network
    depends_on:
      - db

volumes:
  mysql-data:
    driver: local

networks:
  blog-network:
    driver: bridge
```

Start it:

```bash
docker-compose up -d
```

Visit http://localhost:8080 (Adminer)

- System: **MySQL**
- Server: **db**
- Username: **blogger**
- Password: **blogpass**
- Database: **blogdb**

Create a table and add data:

```sql
CREATE TABLE posts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(200),
    content TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO posts (title, content) VALUES
('My First Post', 'Hello from Docker!'),
('Volumes Are Cool', 'Data persists even when containers restart!');
```

Test persistence:

```bash
# Destroy containers
docker-compose down

# Volume survives!
docker volume ls | grep mysql

# Start again
docker-compose up -d

# Your data is still there!
```

## Volume Best Practices

### ✅ DO:

- **Use named volumes for databases** (Postgres, MySQL, Redis, MongoDB)
- **Use bind mounts for development** (source code, config files)
- **Backup important volumes regularly**
- **Use descriptive volume names**

### ❌ DON'T:

- **Store logs in volumes** (use log management instead)
- **Use volumes for cache** (cache can be regenerated)
- **Forget to clean unused volumes** (run `docker volume prune` periodically)

### Common Volume Paths:

| Database      | Volume Path                     |
| ------------- | ------------------------------- |
| PostgreSQL    | `/var/lib/postgresql/data`      |
| MySQL         | `/var/lib/mysql`                |
| MongoDB       | `/data/db`                      |
| Redis         | `/data`                         |
| Elasticsearch | `/usr/share/elasticsearch/data` |

---

# Quick Reference 📚

## Essential Docker Commands

### Images

```bash
# Build an image
docker build -t image-name .

# List images
docker images

# Remove an image
docker rmi image-name

# Pull an image from Docker Hub
docker pull image-name

# Tag an image
docker tag old-name new-name
```

### Containers

```bash
# Run a container
docker run -d --name container-name image-name

# Run interactively
docker run -it image-name

# Run with port mapping
docker run -p 8080:80 image-name

# Run with volume
docker run -v my-volume:/data image-name

# List running containers
docker ps

# List all containers
docker ps -a

# Stop a container
docker stop container-name

# Start a container
docker start container-name

# Restart a container
docker restart container-name

# Remove a container
docker rm container-name

# Remove a running container (force)
docker rm -f container-name

# View logs
docker logs container-name

# Follow logs
docker logs -f container-name

# Execute command in container
docker exec container-name command

# Get a shell in container
docker exec -it container-name bash
```

### Docker Compose

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View running services
docker-compose ps

# View logs
docker-compose logs

# Follow logs
docker-compose logs -f

# Restart a service
docker-compose restart service-name

# Rebuild and start
docker-compose up -d --build

# Scale a service
docker-compose up -d --scale web=3

# Stop and remove volumes
docker-compose down -v
```

### Volumes

```bash
# Create a volume
docker volume create volume-name

# List volumes
docker volume ls

# Inspect a volume
docker volume inspect volume-name

# Remove a volume
docker volume rm volume-name

# Remove unused volumes
docker volume prune
```

### Networks

```bash
# Create a network
docker network create network-name

# List networks
docker network ls

# Inspect a network
docker network inspect network-name

# Remove a network
docker network rm network-name

# Connect container to network
docker network connect network-name container-name
```

### System

```bash
# Show disk usage
docker system df

# Remove unused data
docker system prune

# Remove everything (careful!)
docker system prune -a --volumes
```

## Common Dockerfile Instructions

```dockerfile
# Base image
FROM image:tag

# Set working directory
WORKDIR /app

# Copy files
COPY source destination

# Run commands during build
RUN command

# Set environment variables
ENV KEY=value

# Expose port
EXPOSE port

# Define volumes
VOLUME /path

# Set default command
CMD ["executable", "param1"]

# Set entrypoint
ENTRYPOINT ["executable"]

# Add metadata
LABEL key="value"
```

## Docker Compose File Structure

```yaml
version: '3.8'

services:
  service-name:
    image: image:tag        # Use existing image
    # OR
    build: .               # Build from Dockerfile
    # OR
    build:
      context: .
      dockerfile: Dockerfile.dev

    container_name: name

    ports:
      - "host:container"

    volumes:
      - volume-name:/path
      - ./host-path:/container-path

    networks:
      - network-name

    environment:
      - KEY=value
      - KEY2=value2
    # OR
    env_file:
      - .env

    depends_on:
      - other-service

    command: custom-command

    restart: unless-stopped

volumes:
  volume-name:
    driver: local

networks:
  network-name:
    driver: bridge
```

---

# Challenges & Practice 🎮

## Beginner Challenges

### Challenge 1: Personalized Game

Modify the number guessing game to ask for the player's name and use it throughout the game.

### Challenge 2: Multi-Port Website

Run the same website on 3 different ports (8080, 8081, 8082) simultaneously.

### Challenge 3: Counter with History

Modify the multi-container app to show not just the count, but the last 10 visit timestamps.

## Intermediate Challenges

### Challenge 4: WordPress Site

Set up a complete WordPress site with MySQL database using Docker Compose. Make sure data persists!

**Hint:**

```yaml
services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8000:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress-data:/var/www/html

  db:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
      MYSQL_ROOT_PASSWORD: rootpassword
    volumes:
      - db-data:/var/lib/mysql
```

### Challenge 5: Development Environment

Create a development environment with:

- Python web app (with auto-reload)
- PostgreSQL database
- Redis cache
- All with persistent volumes

### Challenge 6: Backup Script

Write a bash script that automatically backs up all your Docker volumes to a `backups/` folder.

## Advanced Challenges

### Challenge 7: Load Balancer

Set up nginx as a load balancer in front of 3 web app containers.

### Challenge 8: Health Checks

Add health checks to your containers that automatically restart if they become unhealthy.

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:5000"]
  interval: 30s
  timeout: 10s
  retries: 3
```

### Challenge 9: Multi-Stage Build

Create a multi-stage Dockerfile that:

1. Builds your app in one stage
2. Runs it in a minimal image in the second stage

```dockerfile
# Build stage
FROM python:3.11 as builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

# Run stage
FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .
ENV PATH=/root/.local/bin:$PATH
CMD ["python", "app.py"]
```

### Challenge 10: Complete Full-Stack App

Build a complete todo application with:

- React frontend
- Flask backend API
- PostgreSQL database
- Redis for sessions
- nginx reverse proxy
- All properly networked and using volumes

---

# Troubleshooting 🔧

## Common Issues

### Port Already in Use

```bash
# Error: port is already allocated
# Solution: Use a different port or stop the conflicting container
docker ps
docker stop <container-using-port>
```

### Container Name Already Exists

```bash
# Error: container name already in use
# Solution: Remove the old container
docker rm container-name
# Or use --rm flag to auto-delete
docker run --rm ...
```

### Cannot Connect to Docker Daemon

```bash
# Error: Cannot connect to the Docker daemon
# Solution: Start Docker service
sudo systemctl start docker
# Or restart Docker Desktop
```

### Out of Disk Space

```bash
# Check disk usage
docker system df

# Clean up
docker system prune -a --volumes
```

### Volume Data Not Persisting

```bash
# Make sure volume is defined in docker-compose.yml
volumes:
  my-data:
    driver: local

# And mounted in service
services:
  myservice:
    volumes:
      - my-data:/path
```

### Containers Can't Communicate

```bash
# Make sure containers are on the same network
docker network inspect network-name

# Connect container to network
docker network connect network-name container-name
```

---

# Next Steps 🚀

You've learned:

- ✅ Building Docker images
- ✅ Running containers
- ✅ Multi-container applications
- ✅ Docker Compose
- ✅ Networking between containers
- ✅ Persistent data with volumes
- ✅ Development workflows

## Continue Learning:

1. **Docker Hub** - Share your images
2. **Environment Variables** - Configure containers
3. **Docker in Production** - Best practices
4. **Container Orchestration** - Kubernetes basics
5. **CI/CD with Docker** - Automated deployments

## Resources:

- Official Docker Documentation: https://docs.docker.com
- Docker Hub: https://hub.docker.com
- Play with Docker: https://labs.play-with-docker.com

---

**Happy Dockering! 🐳**

_Remember: The best way to learn is by doing. Don't just read - build, break, fix, and experiment!_
