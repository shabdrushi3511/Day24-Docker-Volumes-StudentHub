\# Day 24 – Docker Volumes and Bind Mounts



\## Project Overview



Today I learned how Docker stores data using Docker Volumes and Bind Mounts.



The main objective was to understand how data can be stored safely and shared between Windows and Docker containers.



\## Technologies Used



\- Docker

\- Docker Desktop

\- Alpine Linux

\- Windows PowerShell

\- Git and GitHub



\## 1. Docker Volumes



A Docker Volume is a storage location managed by Docker.



It allows us to keep important data even after a container is deleted.



\### Practical Implementation



1\. Created a Docker volume named `studenthub-data`.

2\. Connected the volume to an Alpine Linux container.

3\. Created a file named `studenthub.txt`.

4\. Stored sample information inside the volume.

5\. Deleted the original container.

6\. Created a new container and connected the same volume.

7\. Successfully recovered the original file.



\### Commands Used



```powershell

docker volume create studenthub-data



docker volume inspect studenthub-data



docker run -it --name studenthub-storage -v studenthub-data:/data alpine sh

```



Inside the container:



```sh

echo "Welcome to StudentHub - Docker Volume Persistence Day 24" > /data/studenthub.txt



cat /data/studenthub.txt

```



After deleting the original container, I created a new one:



```powershell

docker rm studenthub-storage



docker run -it --name studenthub-storage-new -v studenthub-data:/data alpine sh

```



Verified the stored data:



```sh

cat /data/studenthub.txt

```



The original information was successfully recovered.



\## 2. Docker Bind Mounts



A Bind Mount connects a folder from our computer directly to a folder inside a Docker container.



This allows files to be shared between the host computer and the container.



\### Practical Implementation



1\. Created a Windows folder named `bind-mount-data`.

2\. Created a file named `studenthub-bind.txt`.

3\. Connected the Windows folder to the container at `/app`.

4\. Read the file from inside the container.

5\. Updated the file from inside Docker.

6\. Verified that the changes appeared in Windows PowerShell.



\### Commands Used



```powershell

mkdir bind-mount-data



Set-Content -Path .\\bind-mount-data\\studenthub-bind.txt -Value "Welcome to StudentHub - Docker Bind Mount Day 24"

```



Connected the folder to Docker:



```powershell

docker run -it --name studenthub-bind-container --mount "type=bind,source=$($PWD.Path)\\bind-mount-data,target=/app" alpine sh

```



Inside the container:



```sh

ls -l /app



cat /app/studenthub-bind.txt



echo "Updated from Docker Container - Bind Mount Working Successfully!" >> /app/studenthub-bind.txt

```



Verified the changes in Windows:



```powershell

Get-Content .\\bind-mount-data\\studenthub-bind.txt

```



The changes were successfully reflected in the Windows folder.



\## 3. Docker Volume vs Bind Mount



| Docker Volume | Bind Mount |

|---|---|

| Managed by Docker | Uses a host folder |

| Stored in Docker-managed storage | Stored in a specified host location |

| Useful for persistent application data | Useful for sharing files and development |

| Can survive container deletion | Host files remain outside the container |



\## 4. What I Learned



\- How Docker Volumes work.

\- How to create and inspect Docker Volumes.

\- How to connect storage to containers.

\- How to preserve data after deleting containers.

\- How to create and use Bind Mounts.

\- How to share files between Windows and Docker.

\- How to verify data persistence using a new container.



\## Project Outcome



Successfully completed practical exercises for Docker Volumes and Bind Mounts.



Most importantly, I verified that stored data remained available after deleting and recreating a Docker container.



This hands-on exercise helped me understand the importance of data persistence in containerized applications.



\*\*Day 24 – 30 Days LinkedIn Learning Challenge\*\*

