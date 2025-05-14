![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=black)

## Prerequisites
- Have the server running.
- To request a terminal you can use any programming language that can send an HTTP request.
  - For the examples Python with [requests](https://pypi.org/project/requests/) will be used.


## How to request a terminal

### 1. Prepare the credentials for the SSH connection

You must have:
- `hostname`
- `port` (_if not provided, it is 22_)
- `username`
- `password` or `ssh_key` (_the SSH key will take priority_)

> [!WARNING]
> The SSH Key must be sent as a file.

```python
data = {
  "hostname": "123.456.789.100",
  "port": 22,
  "username": "john_smith",
  "password": "my_password" # If you have to use the SSH key, omit this
}

# If you have used a password in data, omit this
files = {
  "ssh_key": b"my-ssh-key-bytes"
}
```

### 2. Make the request to save the credentials in the server

Send a request to the `POST /create-session` endpoint with the credentials prepared before.

- If you have used a password, you must make an `application/json` request.
- If you have used an SSH key, you must make an `multipart/form-data` request.

```python
import requests
server_url = "http://127.0.0.1:5000"
endpoint = "/create-session"

# Request with password
response1 = requests.post(server_url+endpoint, data=data)

# Request with SSH key
response1 = requests.post(server_url+endpoint, data=data, files=files)
```

In both cases, you will obtain a json containing a `create_session_id`. On error, you’ll receive an error message and appropriate HTTP status.


Example response:
```json
{
  "connection_uuid": "generated-uuid"
}
```

### 3. Make the request to obtain the terminal
First, create credentials as above and get the `connection_uuid`.

Then, make a request to the `GET /?connection=<connection_uuid>` endpoint, by replacing `<connection_uuid>` with the UUID you received.

This will return an HTML page already connected to this server and the remote SSH server.

```python
connection_uuid = response1['connection_uuid']
url = f'http://127.0.0.1:5000/?connection={connection_uuid}'
response2 = requests.get(url)
```

You can also use a URL to make the request in your browser.
```url
http://127.0.0.1:5000/?connection=<connection_uuid>
```

>[!NOTE]
>It even works in an `<iframe>` HTML tag.
>```html
><iframe src="url" width="800" height="600"></iframe>
>```