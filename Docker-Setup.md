![Static Badge](https://img.shields.io/badge/alfresco--ssh-%23B77350?style=for-the-badge)
![Deployment Badge](https://img.shields.io/badge/Deployment-yellow?style=for-the-badge&logo=docker&logoColor=white&labelColor=black)

## Overview
A guide to setting up and using alfresco-ssh in a **Docker** environment.

> [!NOTE]
> Approach recommended for the **production environment**.

## Prerequisites
Ensure you have the following installed on your machine:
- [Docker](https://docs.docker.com/engine/)
- [Docker Desktop](https://docs.docker.com/desktop/) *(optional for GUI-based management)*

Ensure Docker is running, and you have the correct permissions to use it (e.g., part of the `docker` group on Linux).

## Steps
1. Clone the [alfresco-ssh repository](https://github.com/isislab-unisa/alfresco-ssh) to your machine.

   ```sh
   git clone https://github.com/isislab-unisa/alfresco-ssh.git
   ```

2. Build the Docker image:
    ```sh
    docker build -t alfresco-ssh .
    ```

3. Run the Docker container:
    ```sh
    docker run -p 5000:5000 alfresco-ssh
    ```

4. The application will be served on the port `5000`.