# Conteinerização de uma Aplicação Web

Este tópico aborda a conteinerização de uma aplicação web simples escrita em Python, com o uso do Framework Flask. Todas as dependências são gerenciadas pelo Docker, portanto, não é necessário ter Python ou Flask instalados localmente.

Para iniciar, é necessário clonar o projeto disponível [neste link](https://github.com/jleetutorial/dockerapp).

```
$ git clone -b v0.1 git@github.com:jleetutorial/dockerapp.git
```

* A opção `-b v0.1` é utilizada aqui para que seja criada uma branch no estágio desejado para este momento da atividade.


Acesse a pasta do repositório clonado e liste os elementos presentes:
```
$ cd dockerapp
$ ls
app  Dockerfile
```
A pasta `app` contém a aplicação em o código Python. Esta pasta contém um único arquivo chamado `app.py`: um programa que inicializa um servidor Python.
O `Dockerfile` é utilizado para construir o container para esta aplicação web.

app/app.py
```python
# Importa o módulo Flask, o inicializa e cria um objeto.
from flask import Flask
app = Flask(__name__)

# Registra uma view function para uma dada url "/". Quando um request for
# feito para a url "/", o método hello_world() é chamado e retorna a string
# "Hello, World!"
@app.route('/')
def hello_world():
    return 'Hello, World!'

# Inicializa o servidor Flask.
# Este método não deve ser usado em produção devido a falta de segurança
# e problemas performance. Nesta atividade, esté método é usado para manter
# a simplicidade.
# 
# Aqui o servidor está sendo usado em `0.0.0.0` ao invés de `localhost` ou
# `127.0.0.1`. Isto é necessário para ter o servidor disponível
# externamente, de forma que o servidor da aplicação também possa ser
# acessado por outros containers.
if __name__ == '__main__':
    app.run(host='0.0.0.0')
```

Dockerfile:
```
# Utiliza o Python 3.5 como imagem base
FROM python:3.5

# Instala o Flask utilizando o pip
# (ferramenta para gerenciamento de pacotes Python)
RUN pip install Flask==0.11.1

# Adiciona um novo usuário admin configurando o bash como shell padrão.
# A opção `-ms` cria um diretório home default para este admin.
RUN useradd -ms /bin/bash admin

# Garante que o app server seja executado sob o admin criado.
# Em geral, a instrução USER sempre deve ser configurada para
# executar processos como um usuário sem privilégios no container.
# Caso contrários, os processos rodarão como root no container.
# É um problema, pois se houver um ataque ao container, o autor
# teria acesso root à máquina host dado que os UIDs seriam iguais.
# Em teoria, um usuário root em um docker container não consegue
# escalar para se tornar usuário root na máquina host, entretanto,
# muitas pessoas acreditam que isso seja possível.
USER admin

# Configura o working directory para qualquer comando `RUN`. Enter point,
# Instruções `COPY` e `ADD` que se sigam no Dockerfile.
WORKDIR /app

# Copia o diretório `app` para o container.
COPY app /app

# Executa a aplicação Flask. Como o working directory já foi configurado
# para `/app`, aqui é possível utilizar o caminho relativo do arquivo `app.py`
CMD ["python", "app.py"] 
```

Para construir o container da aplicação:
```
docker build -t dockerapp:v0.1 .
```

Confira a imagem criada:
```
$ docker images
REPOSITORY              TAG                 IMAGE ID            CREATED             SIZE
dockerapp               v0.1                cfd9b6c82d59        2 minutes ago      695 MB
```

Execute o container em detached mode (opção `-d`) para rodá-lo em background. O
servidor Flask utiliza a porta 5000 por padrão, portanto essa será a porta selecionada
no container. Mapeie a porta 5000 do container para a porta 5000 no host para que seja possível
acessar o container na máquina local.
```
$ docker run -d -p 5000:5000 cfd9b6c82d59
c92e902acd1a83237b82b116a9c280393a55cc28aac2f36436363287c81fc173
```

Desta forma, é possível acessar a aplicação através do endereço http://localhost:5000.

## `docker exec`
Também é possível logar no container. Para isso utilizamos o comando `docker exec`.
`docker exec` permite executar um comando em um container que esteja em execução.

A opção `-it` possibilita executar o comando em modo interativo. Em seguida é necessário
passar o id do container e, por último, o comando a ser executado. Neste caso, `bash`

```
$ docker exec -it c92e902acd1a bash
admin@c92e902acd1a:/app$
```

Utilizando o comando `pwd`, podemos perceber que estamos dentro do diretório `/app`, previamente
configurado como _working directory_.

```
admin@c92e902acd1a:/app$ pwd
/app
admin@c92e902acd1a:/app$ 
```