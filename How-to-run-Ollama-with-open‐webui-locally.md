# Ollama
[Ollama github manual](https://github.com/ollama/ollama)

### Install ollama:
```
curl -fsSL https://ollama.com/install.sh | sh
```

It should be already installed.

If ollama is not running - execute:
```
ollama serve
```
### Then execute in terminal:
```
ollama run deepseek-r1:14b
```
# Open-webui

[Open-webui github manual](https://github.com/open-webui/open-webui/blob/main/README.md)

### Install pipx:
```
sudo apt install pipx
```
### Install open-webui:
```
pipx install open-webui
```
In case any errors with python version, try:
```
pipx install --fetch-missing-python --python 3.11 open-webui
```
### Ensure path for installed app:
```
pipx ensurepath
```
### Run open-webui:
```
open-webui serve
```
### Open in browser:
```
localhost:8080
```
![Screenshot From 2025-03-21 21-35-02](https://github.com/user-attachments/assets/f32c01de-9ce6-4b10-861a-f19f568257fe)
### To stop, in terminal press:
```
ctrl+c
```



