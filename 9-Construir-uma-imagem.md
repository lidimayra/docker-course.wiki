Há duas formas de construir uma imagem Docker:
- Commitar as mudanças feitas em um container
- Escrever um Dockerfile

## Commitar as mudanças feitas em um container

### Passos:
1. Inicie um container a partir de uma imagem base
2. Installe o git no container
3. Realize o commit das alterações feitas no container

### Exemplo

```
$ sudo docker run -it debian:jessie
# apt-get update && apt-get install -y git
# exit
```

Agora é necessário realizar o commit do container como uma nova imagem docker

O comando `docker commit` salva as alterações no sistema de arquivos do container Docker em uma imagem nova.

`docker commit <container_ID> <repository_name:tag>`

Utilize o `docker ps -a` para obter a ID do container

```
$ sudo docker commit faecc2596687 lidimayra/debian:1.00
```

Para o repositório, foi usado o nome utilizado no dockerhub. DockHub UserID e nome do repositório oficial debian.

Ao listar as imagens com o comando `docker images` é possível visualizar os dados da imagem recém-criada:

```
$ sudo docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
lidimayra/debian    1.00                1dedfb3343c8        11 seconds ago      218 MB
debian              jessie              19134a8202e7        4 weeks ago         123.1 MB
```

É possível perceber que a imagem recém-criada possui um tamanho maior que a original devido às alterações realizadas no sistema de arquivos.

A camada base desta nova imagem é a imagem debian.

Para rodar um container baseado nesta nova imagem:
```
$ sudo docker run -it lidimayra/debian:1.00
```

## Escrever um Dockerfile
Um Dockerfile é um documento de texto que contém todas as instruções fornecidas pelos usuários para construir uma imagem. Uma instrução pode ser instalar um programa, adicionar um código fonte, especificar o comando para rodar ao iniciar o container, entre outros.

Docker pode construir imagens automaticamente ao ler as instruções no Dockerfile. Cada instrução cria uma nova camada da imagem.

Um Dockerfile não deve possuir extensão e deve ser denominado `Dockerfile` (com D maiúsculo)

```
$ touch Dockerfile
```