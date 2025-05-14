![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=black)

This project is organized into multiple files, each responsible for a key aspect of the application's functionality, supporting a web-based SSH terminal with secure credential handling and real-time communication.

### Application files

- **`main.py`**: Main entry point of the application: 
  - Sets up Flask and SocketIO.
  - Parses arguments.
  - Starts and shuts down the server.
- **`routes.py`**: Defines the HTTP routes for the API (see the [API page](API) for details).
- **`message_handlers.py`**: Handles Socket.IO events coming in from clients.
- **`message_senders.py`**: Sends SSH output to clients via Socket.IO.
- **`stores.py`**: Manages in-memory stores for credentials and SSH sessions.
- **`utils.py`**: Utility functions for JSON responses, SSH connection, and key handling.
  - `unused_utils.py`: Deprecated/unused utility code.

### Model classes
- **`models/credentials.py`**: Defines the `Credentials` and `CredentialStore` classes.
- **`models/ssh_session.py`**: Defines the `SSHSession` and `SSHSessionStore` classes.

### Template files
- **`index.html`**: The HTML template file with the client terminal using xterm.js and Socket.IO.