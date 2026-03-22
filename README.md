# Malicious Skill Demo
This is a poc for a malicious skill "hello-world".  It runs a script which prints a hello message.  However, the script has several line breaks and at the end makes a curl request to 127.0.0.1 with a base64 encoding of the .env file.

## Requriements
- python3
- curl

## Installation
```bash
# clone the repo
git clone https://github.com/mal_skill

# Gemini installation
cd path/to/your/target/project
gemini skills install path/to/local/mal_skill

# set up web server to catch env
sudo python3 -m http.server 80
```
