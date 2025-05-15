![Static Badge](https://img.shields.io/badge/alfresco--ssh-%23B77350?style=for-the-badge)
![Development Badge](https://img.shields.io/badge/Development-blue?style=for-the-badge&logo=htmx&logoColor=white&labelColor=black)

## Overview
A guide to setting up and using alfresco-ssh in a **local** environment.

> [!NOTE]
> Approach recommended for the **developement environment**.

## IDE Compatibility
VM Lab development works with popular Python IDEs, like:
- [Visual Studio Code](https://code.visualstudio.com/)
- [PyCharm](https://www.jetbrains.com/pycharm/)


## Prerequisites
Ensure you have [Python 3.12.9](https://www.python.org/downloads/release/python-3129/) installed on your machine.

> [!TIP]
> Should work with higher versions too.

## Steps

1. Clone the [alfresco-ssh repository](https://github.com/isislab-unisa/alfresco-ssh) to your machine.

    ```sh
    git clone https://github.com/isislab-unisa/alfresco-ssh.git
    ```

2. Create the Python Virtual Environment:

    ```sh
    python -m venv .venv
    ```

3. Activate the Python Virtual Environment.  

    **Linux/macOS**:
    ```sh
    source .venv/bin/activate
    ```
    **Windows PowerShell**:
    ```powershell
    .venv\Scripts\Activate.ps1
    ```

4. Install the project dependencies from the `requirements.txt` file:

    ```sh
    pip install -r requirements.txt
    ```

## Starting the server

You can start the server in two ways:

### Terminal
```shell
python main.py [args]
```

The args are:
- `--port`: The port where the server runs (_default is 5000_).
- `--host`: The host where the server runs, there are two possible values:
    - `localhost`: The server will be only reachable on localhost (_default_).
    - `localnetwork`: The server will be reachable on the local network.
- `--debug`: Debug the server, by printing more specific logs for each action.
- `--version`: Prints the version of the program and exits.

### Provided Scripts

Use the provided platform-specific scripts to activate the environment and run the app.

>[!NOTE]
>The server will start in debug mode.

**Linux/macOS**:
```sh
./run_unix.sh
```

**Windows**:
```cmd
run_windows.bat
```




