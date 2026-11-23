1. install uv 
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
2. Add uv in PATH
$env:Path += ";$HOME\.local\bin"
3. INITIALIZE uv
uv init
4. create virtual environment
uv venv
5. Activate the virtual environment
.venv\Scripts\activate
6. To make TLS certificate true for installation of packages run the below command
uv add -r requirements.txt --system-certs
7. create requirements.txt and to install any library
uv add -r requirements.txt

or to install directly 
uv add libraryName
