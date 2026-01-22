How to run opencode (AI coding agent) with local LLM on Linux.

1) For prerequisites, install ollama locally.

https://github.com/Nolfgk/KotiX-OS/wiki/How-to-run-Ollama-with-open%E2%80%90webui-locally - refer to this article.

2) Install opencode

https://opencode.ai/docs/

curl -fsSL https://opencode.ai/install | bash
3) Go to your repository folder.

4) Create opencode.json file in your repository folder.

touch opencode.json
add configuration to opencode.json file:

`{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "llama2": {
          "name": "Llama 2"
        }
      }
    }
  }
}`

more info in docs:

https://opencode.ai/docs/config/

5) Initialize

cd /path/to/project
opencode
/init
6) Do some Vibe-coding as you wish, modified code will appear in the project directory.
<img width="1106" height="736" alt="image" src="https://github.com/user-attachments/assets/0241fd5e-5f79-4a90-b1ad-12a1a4e9e353" />
You can see how i added RSS feed to my website, using this technique.

https://nolfgk.github.io/KotiX-OS/

<img width="837" height="718" alt="image" src="https://github.com/user-attachments/assets/c4861708-fc45-4dc9-a2c7-50197e0ab157" />
And even unit tests executor

<img width="741" height="692" alt="image" src="https://github.com/user-attachments/assets/a4a515cf-4d9f-44e5-b337-49a975bfa8a6" />