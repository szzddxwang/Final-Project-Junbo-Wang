# Final Project Junbo Wang

MicroExplore is a website for learning microelectronics. The Mendix app is in `mendix/`. The Python service, diagnosis models and compiler files are in `backend/`. The programs in `setup/` prepare and start a local copy.

## Download and install

On GitHub, choose Code → Download ZIP. Extract the whole folder to a short path such as `H:\MicroExplore`. Use your own path in the commands below.

Use a Windows computer with [Mendix Studio Pro 11.14.0](https://marketplace.mendix.com/link/studiopro/) and [Ubuntu 22.04 on WSL 2](https://learn.microsoft.com/en-us/windows/wsl/install). To install Ubuntu from an administrator PowerShell window, run:

```powershell
wsl --install -d Ubuntu-22.04
```

Restart Windows if prompted, then open Ubuntu and complete its initial setup. The first installation needs an internet connection.

## Prepare and start the backend

If Ubuntu cannot create the virtual environment, run `sudo apt update` and `sudo apt install python3-venv`. To prepare the backend, run:

```sh
cd /mnt/h/MicroExplore
python3 -m venv backend/.venv
backend/.venv/bin/python -m pip install --upgrade pip
backend/.venv/bin/python -m pip install torch==2.12.0+cpu --index-url https://download.pytorch.org/whl/cpu
backend/.venv/bin/python -m pip install -r backend/requirements.txt
backend/.venv/bin/python setup/restore_assets.py
backend/.venv/bin/python setup/init_local.py
backend/.venv/bin/python setup/setup_compiler.py
backend/.venv/bin/python setup/start_backend.py
```

Leave the terminal open. If port 8000 is already in use, start the backend on port 18080:

```sh
cd /mnt/h/MicroExplore/backend
.venv/bin/python -m uvicorn src.api:app --host 127.0.0.1 --port 18080 --workers 1
```

## Open the website

Close Studio Pro if it is already open. In Windows Command Prompt, run:

```bat
cd /d H:\MicroExplore
setup\Open-Mendix.cmd "H:\11.14.0\modeler\studiopro.exe"
```

Use the path to Studio Pro on your computer. If your Ubuntu distribution has another name, add it as a second argument.

In Studio Pro, open App Explorer → App → Settings → Configurations. Edit Default and set these values under Constants. Add a constant if it is missing.

| Constant | Value |
| --- | --- |
| `MyFirstModule.DiagnosisAPIBaseURL` | `http://127.0.0.1:8000` or the alternate port above |
| `Encryption.EncryptionKey` | The 32 characters in `backend/config/application_encryption.key` |

Keep the generated key on your computer. Under App → Security → Administrator, set your own MxAdmin password. Keep demo users disabled. Click Run locally, then View App. The local site normally opens at http://localhost:8080/.

## Add content and use the website

Sign in as MxAdmin. Open Admin → Review Queue. Under Catalog maintenance, click Add curated courses, books & practical projects. This fills the new local database with the public learning materials.

Sign out and use Create an account to register a student account with a password of at least eight characters. Use the student account for diagnosis and saved work. To run a circuit, open Practice → Circuit Workbench, load an example, and click Compile & Run.

After the first setup, start the Python backend and reopen Mendix with `setup\Open-Mendix.cmd` each time you use the local site. Keep your local database and encryption key to reopen saved work.
