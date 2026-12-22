# THIS PROXY REQUIRES PYTHON TO INSTALL AND IS MACOS ONLY
## How to install python:
Visit https://github.com/astral-sh/python-build-standalone/releases?utm_source=chatgpt.com
Download the latest version for MacOS ARM64
Open Terminal and create a local installation directory:
mkdir -p ~/.local/python
Extract the downloaded archive into the newly created folder
(optional, run in terminal) /path/to/extracted/python3 --version
Add python to path (in terminal):
echo 'export PATH="$HOME/.local/python/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
python3 --version
