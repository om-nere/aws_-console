# aws_-console

git clone (url)
cd (repo name)
nano README.md
git add README.md
git commit -m "Updated README purpose"
git config --global user.name "Om Nere"
git config --global user.email "omnere123@gmail.com.com"
config --list
git pull origin main
nano index.html(<h1>Welcome to DevOps Assignment</h1>)
git add README.md index.html
git push -u origin main

cd my-devops-repo
nano README.md
git add README.md
git commit -m "C0: Added h1 tag in README"
nano notes.txt
git add notes.txt
git commit -m "C1: Created new text file"
git add notes.txt
git commit -m "C2: Modified text file"
git push origin main
git log --oneline

cd my-devops-repo
git checkout -b iss53
nano index.html
nano README.md
git add README.md index.html
git commit -m "C3: Added index.html and updated README in iss53"
git diff HEAD~2 HEAD~1
git diff main iss53
git push origin iss53
git log --oneline --graph --all
-------------------------------------------------------------------------------------------------------------------------
shell scripting 
nano q1.sh
""#!/bin/bash
echo "Current Date and Time: $(date)"
echo "Logged-in User: $USER"
echo "Shell Being Used: $SHELL"
""
chmod +x q1.sh
./q1.sh
-------------------------------------------------------------------------------------------------------------------------

"""
#!/bin/bash
> table.txt

for i in {1..5}
do
    for j in {1..10}
    do
        echo "$i x $j = $((i*j))" >> table.txt
    done
    echo "-------------------" >> table.txt
done

cat table.txt""""

-------------------------------------------------------------------------------------------------------------------------


#!/bin/bash
> report.txt

find . -name "*.txt" | while read file
do
    count=$(grep -c "error" "$file")
    echo "$file : $count" >> report.txt
done

cat report.txt

-------------------------------------------------------------------------------------------------------------------------
#!/bin/bash
read -p "Enter hostname or IP: " host
filename="network_log.txt"

if ping -c 1 $host > /dev/null
then
    echo "$(date) : $host is reachable" >> $HOME/$filename
else
    echo "$(date) : $host is not reachable" >> $HOME/$filename
fi

----------------------------------------------------------------------------------------------------------------------------

#!/bin/bash
read -p "Enter number of iterations: " n

for ((i=1;i<=n;i++))
do
    cpu=$(top -bn1 | grep "Cpu(s)" | awk '{print int($2)}')

    if [ $cpu -lt 10 ]
    then
        continue
    fi

    echo "Iteration $i : CPU Usage = $cpu%" >> cpu_log.txt

    if [ $cpu -gt 90 ]
    then
        break
    fi
done

cat cpu_log.txt

---------------------------------------------------------------------------------------------------------------------------------

#!/bin/bash
grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' sample.log > ips.txt
grep -E "ERROR" sample.log > errors.txt
cat ips.txt
cat errors.txt

-------------------------------------------------------------------------------------

#!/bin/bash
is_prime() {
    num=$1
    if [ $num -le 1 ]; then
        echo "Not Prime"
        return
    fi

    for ((i=2; i*i<=num; i++))
    do
        if [ $((num%i)) -eq 0 ]; then
            echo "Not Prime"
            return
        fi
    done

    echo "Prime"
}

read -p "Enter a number: " n
is_prime $n

-------------------------------------------------------------------


#!/bin/bash
read -p "Enter directory path: " dir
filename="size_warning.txt"

size=$(du -sm "$dir" | cut -f1)

if [ $size -gt 500 ]
then
    echo "$(date) : Warning! Directory size is ${size}MB" >> $HOME/$filename
fi
.------------------------------------------------


#!/bin/bash
awk -F, '
{
sum[$2]+=$3;
count[$2]++;
}
END {
for (d in sum)
print d, "Average Salary =", sum[d]/count[d];
}' employees.csv



------------------------------------------------

#!/bin/bash
tar -cvf backup.tar $(find /path/to/source -mtime -1)
echo "Backup completed"

-----------------------------------------------------------


advance shell
nano backup.sh

#!/bin/bash

SOURCE="/home/user/data"
DESTINATION="/backup"
DATE=$(date +%Y-%m-%d_%H-%M-%S)

mkdir -p $DESTINATION/$DATE
cp -r $SOURCE $DESTINATION/$DATE

echo "Backup completed on $DATE"


-------------------------------------------------------------------
nano diskcheck.sh
#!/bin/bash

THRESHOLD=80

df -H | grep -vE '^Filesystem|tmpfs|cdrom' | awk '{ print $5 " " $1 }' | while read output
do
    usage=$(echo $output | awk '{print $1}' | cut -d'%' -f1)
    partition=$(echo $output | awk '{print $2}')

    if [ $usage -ge $THRESHOLD ]
    then
        echo "Warning: Disk usage on $partition is at ${usage}%"
    fi
done

---------------------------------------------------------
nano jenkinscheck.sh

#!/bin/bash

SERVICE="jenkins"

if systemctl is-active --quiet $SERVICE
then
    echo "$SERVICE is running"
else
    systemctl start $SERVICE
    echo "$SERVICE started"
fi

--------------------------------------------------------------


nano pingcheck.sh

#!/bin/bash

HOST="google.com"
OUTPUT_FILE="ping_results.log"

if ping -c 1 $HOST > /dev/null
then
    echo "$HOST is reachable" >> $OUTPUT_FILE
else
    echo "$HOST is not reachable" >> $OUTPUT_FILE
fi

--------------------------------------------

nano dbbackup.sh

#!/bin/bash

DB_NAME="school"
BACKUP_DIR="/backups"
DATE=$(date +%Y-%m-%d_%H-%M-%S)

mkdir -p $BACKUP_DIR

mysqldump -u root -p $DB_NAME > $BACKUP_DIR/$DB_NAME-$DATE.sql

echo "Database backup completed: $BACKUP_DIR/$DB_NAME-$DATE.sql"

---------------------------------------------------------------------------------
nano uptime_log.sh

#!/bin/bash

echo "$(date): $(uptime -p)" >> system_uptime.log
echo "System uptime logged successfully."
---------------------------------------------------------------------

netstat -tulnp | grep LISTEN
-------------------------------------------------------------------

nano update_cleanup.sh

#!/bin/bash

echo "Updating package list..."
sudo apt-get update

echo "Upgrading installed packages..."
sudo apt-get upgrade -y

echo "Cleaning package cache..."
sudo apt-get clean

echo "Removing unnecessary packages..."
sudo apt-get autoremove -y

echo "System packages updated and cleaned up"
------------------------------------------------------------------------------

nano response_time.sh

#!/bin/bash

URLS=("https://example.com" "https://google.com")

for URL in "${URLS[@]}"
do
    RESPONSE_TIME=$(curl -o /dev/null -s -w '%{time_total}\n' $URL)
    echo "Response time for $URL: $RESPONSE_TIME seconds"
done
----------------------------------------------------------------------------
ps aux --sort=-%mem | head -n 10

-----------------------------------------------------------------------------------------------------------------------------------------

networking 
nano uptime_monitor.sh
#!/bin/bash

FILE="uptime_data.tsv"

while true
do
    echo -e "$(date '+%Y-%m-%d %H:%M:%S')\t$(uptime -p)" >> $FILE
    sort -r $FILE -o $FILE
    sleep 300
done
---------------------------------------------------------------------------------------------
docker 

docker --version
# Check Docker installation and version

docker pull ubuntu:20.04
# Download Ubuntu 20.04 image from Docker Hub

docker images
# Show all available Docker images

docker pull ubuntu:latest
# Download latest Ubuntu image

docker rmi ubuntu:20.04
# Remove Ubuntu 20.04 image

docker run -dit --name ubuntu-os ubuntu:latest
# Create and start container named ubuntu-os in detached mode

docker stop ubuntu-os
# Stop running container ubuntu-os

docker restart ubuntu-os
# Restart container ubuntu-os

docker ps -a
# Show all containers (running and stopped)

docker exec ubuntu-os mkdir /myfolder
# Create folder inside container

docker exec ubuntu-os ls /
# Check whether folder is created inside container

docker stop ubuntu-os
# Stop container before cleanup

docker container prune
# Delete all stopped containers

docker ps
# Show only running containers
docker ps -a
# Lists all containers (running and stopped)

docker exec ubuntu-os mkdir /myfolder
# Creates a folder named myfolder inside running container ubuntu-os

docker exec ubuntu-os ls /
# Checks whether myfolder is created inside container

docker stop ubuntu-os
# Stops the running container ubuntu-os

docker container prune
# Removes all stopped containers


--------------
postgresql
docker pull postgres:latest
# Pull latest PostgreSQL image from Docker Hub

docker run -dit --name postgres-user1 -e POSTGRES_PASSWORD=admin postgres:latest
# Create and start PostgreSQL container in detached mode with password

docker exec -it postgres-user1 psql -U postgres
# Connect inside PostgreSQL container using postgres user

CREATE DATABASE school;
# Create new database inside PostgreSQL instance

\q
# Exit PostgreSQL prompt

docker stop postgres-user1
# Stop PostgreSQL container

docker rm postgres-user1
# Delete PostgreSQL container

-------------------------------------------------------------
nano Dockerfile
# Create Dockerfile

FROM node:latest
# Use latest Node.js image

WORKDIR /app
# Set working directory inside container

COPY . .
# Copy all project files into container

RUN npm install
# Install dependencies

CMD ["node", "server.js"]
# Start Node.js HTTP server

docker build -t mynodeapp .
# Build Docker image from Dockerfile

docker run -dit --name node-container -p 3000:3000 mynodeapp
# Run container from built image

docker tag mynodeapp YOUR_DOCKERHUB_USERNAME/mynodeapp
# Tag image with Docker Hub username/repository

docker login
# Login to Docker Hub account

docker push YOUR_DOCKERHUB_USERNAME/mynodeapp
# Push image to Docker Hub


------------------------------------------------------------------------

advance docker 
docker network create mongo-network
# Create custom Docker network for MongoDB communication

docker run -d --name mongo --network mongo-network -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=admin123 mongo

-------------------------------------------------------
docker run -d --name mongo-express --network mongo-network -p 8081:8081 -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin -e ME_CONFIG_MONGODB_ADMINPASSWORD=admin123 -e ME_CONFIG_MONGODB_SERVER=mongo mongo-express

http://localhost:8081
----------------------------------------------------------------------------------------------------

nano docker-compose.yml

services:
  mongo:
    image: mongo
    container_name: mongo
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: admin123

      docker compose up -d
      docker ps
-----------------------------------------------------------

services:
  mongo:
    image: mongo
    container_name: mongo
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: admin123

  mongo-express:
    image: mongo-express
    container_name: mongo-express
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: admin123
      ME_CONFIG_MONGODB_SERVER: mongo
    depends_on:
      - mongo
      docker compose up -d
# Start both mongo and mongo-express containers

http://localhost:8081
# Open this URL in browser to access mongo-express
      
