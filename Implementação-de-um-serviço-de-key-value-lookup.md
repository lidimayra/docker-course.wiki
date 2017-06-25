Inicialmente, a implementação será realizada como um _single service_. Posteriormente, a aplicação será dividida em dois serviços e executada em dois diferentes containers (levando a uma abordagem de microsserviços).

Utilizando o repositório clonado no [tópico anterior](Conteinerização-de-uma-Aplicação-Web), faça um checkout para a branch `v0.2`

## redis
- Armazenamento de estrutura de dados na memória utilizado como banco de dados, cache e _message broker_.
- Replicação embutida e diferentes níveis de persitência _on-disk_.
- Amplamente usado em muitos produtos como na Timeline do Twitter e no News Feed do Facebook.

## Docker Container Links [DEPRECATED]
Este tópico aborda como associar o container _redis_ ao container _app_, o que os permite comunicarem um com o outro sem necessidade de expor as portas de rede.

Docker container links possibilitam que diferentes containers se descubram e transfiram informações de forma segura de um container para o outro.

Um recipient container pode acessar informações de um source container. No nosso exemplo, o _redis_ é o source e o _app_ é o recipient. Os links são estabelecidos através dos nomes dos containers.

Rode um container da imagem redis com a tag 3.2.0 (a mais recente) passando o nome "redis" com a opção `--name`.
```
$ docker run -d --name redis redis:3.2.0
```

Ao listar os containers, o container de nome _redis_ é exibido.
```
$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS              PORTS               NAMES
eac822d34ae4        redis:3.2.0         "docker-entrypoint..."   About a minute ago   Up About a minute   6379/tcp            redis
```

Construa a imagem da aplicação Python, utilizando a tag `v0.3`

```
$ docker build -t dockerapp:v0.3 .
```

Execute o container da aplicação Python (o recipient container) passando a opção `--link redis`, de forma que o container da aplicação se conecte ao container _redis_, usando o nome previamente especificado ao iniciar o container _redis_.

É importante lembrar que durante as modificações no arquivo `app.py`, o nome do container foi especificado como o nome do host. É neste ponto em que o container link está sendo usado.

```
$ docker run -p 5000:5000 --link redis dockerapp:v0.3
```