Essa página tem como objetivo configurar seu ambiente para que possa desenvolver para o Monex de forma rápida e dinâmica.

## Pré-requisitos
Precisamos de alguns programas para que você desenvolva.
### Linux (Ubuntu ou Debian)
```bash
sudo apt install git python 
```
### Windows
**TODO!**

## Setup
Primeiro, clone o repositório com SSH, se não tiver a chave SSH configurada siga [este tutorial.](https://ryan.dev.br/2023-04-17-github-ssh-pt-br/).
### Linux e Windows
```bash
git clone git@github.com:Projeto-Monex/monex-chat-bot.git
cd monex-chat-bot
```
Agora configure seu ambiente virtual do Python. Ele é necessário para que o Pip consiga instalar as bibliotecas do Python num escopo privado para o projeto. Depois instale as dependencias presentes no arquivo `requirements.txt`.
*Caso não tenha o Pip instalado siga [esse tutorial](https://pip.pypa.io/en/stable/installation/)*
```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
Toda vez que for contribuir para o projeto é necessário ativar o venv em um terminal utilizando o segundo comando.