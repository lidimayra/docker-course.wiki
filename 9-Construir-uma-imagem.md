Há duas formas de construir uma imagem Docker:
- Commitar as mudanças feitas em um container para fazer uma imagem nova
- Escrever um Dockerfile para construir uma imagem

## Commitar as mudanças feitas em um container

### Passos:
1. Inicie um container a partir de uma imagem base
2. Installe o git no container
3. Realize o commit das alterações feitas no container

### Exemplo
Será utilizada a imagem do debian, tag _jessie_ (verificada no [repositório oficial](https://hub.docker.com/_/debian/))

```
$ sudo docker run -it debian:jessie
# apt-get update && apt-get install -y git
# exit
```
* O parâmetro `-y` foi utilizado para confirmar automaticamente os prompts.

Agora é necessário realizar o commit do container como uma nova imagem docker

O comando `docker commit` salva as alterações no sistema de arquivos do container Docker em uma imagem nova.

`docker commit <container_ID> <repository_name:tag>`

Utilize o `docker ps -a` para obter a ID do container que foi executado.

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

É possível perceber que a imagem recém-criada possui um tamanho maior que a original pois o sistema de arquivos foi extendido.

As imagens são feitas de camadas de sistemas de arquivos.
A camada base desta nova imagem é a imagem debian.
E a camada base foi extendida com uma nova camada. Por isso, um espaço maior do disco é utilizado.

Para rodar um container baseado nesta nova imagem:
```
$ sudo docker run -it lidimayra/debian:1.00
```
Ao acessar o shell neste container, é possível perceber que o git está instalado. As alterações comittadas persistem nesta nova imagem.

## Escrever um Dockerfile
Um Dockerfile é um documento de texto que contém todas as instruções fornecidas pelos usuários para construir uma imagem. Uma instrução pode ser instalar um programa, adicionar um código fonte, especificar o comando para rodar ao iniciar o container, entre outros.

Docker pode construir imagens automaticamente ao ler as instruções no Dockerfile. Cada instrução cria uma nova camada da imagem.

Um Dockerfile não deve possuir extensão e deve ser denominado `Dockerfile` (com D maiúsculo)

```
$ touch Dockerfile
```

O docker roda as instruções de um Dockerfile em ordem. A primeira instrução deve ser `FROM` para especificar a imagem base a ser utilizada.

A instrução `RUN` especifica um comando a ser executado. Os comandos utilizados podem ser qualquer comando utilizado em um terminal Linux.

Exemplo de um Dockerfile utilizando como base a imagem `debian:jessie`, que instala git e vim.
```
FROM debian:jessie
RUN apt-get update
# É importante lembrar de utilizar a opção `-y` aqui, dado que não será possível responder ao prompt.
RUN apt-get install -y git
RUN apt-get install -y vim
```

As instruções não são _case sensitive_, entretanto, a convenção é que elas sejam escritas em caixa alta para que seja mais fácil diferenciá-las dos argumentos.

Após salvar o Dockerfile, é necessário construir a imagem utilizando o comando `docker build`. Este comando utiliza as instruções contidas no Dockerfile para construir a imagem. É possível passar uma tag utilizando a opção `-t`. É necessário para um _path_ para o _build context_.

Este path especifica onde buscar os arquivos para o contexto do _build_ no Docker daemon.

Como neste exemplo o path desejado é o diretório corrente, é possível utilizar o `.` como path.

`$ docker build -t lidimayra/debian .`

Ao construir a imagem, é possível acompanhar o processo no output.
Primeiro, o build context é enviado ao Docker daemon. Então, o client Docker transfere todos os arquivos no build context (neste caso, o diretório atual) da máquina local para o Docker daemon.

O Docker daemon roda cada instrução dentro de um container.
Um container é um processo gravável que registra as mudanças do sistema de arquivos em uma imagem (no caso do exemplo, instala um programa). Uma vez que o docker registra estas alterações e comitta, o container é removido. Ou seja, para cada instrução:
1 - O Docker cria um container
2 - Executa a instrução
3 - Commita uma nova camada sobre a imagem
4 - Remove o container

Basicamente, containers são efêmeros. São utilizados para gravar camadas de imagem, e uma vez que esta gravação é finalizada, o container é descartado.

As imagens são persistentes e _read only_.