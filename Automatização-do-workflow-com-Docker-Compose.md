Linkar os containers manualmente e configurar serviços se torna impraticável com o aumento do número de containers. O Docker Compose é útil para resolver este problema.

O Docker Compose é uma ferramenta para definir e executar aplicações Docker compostas por múltiplos containers. Todos os containers são definidos em um único arquivo `docker-compose.yml`.

Se o Docker for instalado utilizando o Docker Toolbox, o Docker Compose é instalado junto, caso contrário, é necessário instalá-lo seguindo as instruções disponíveis no [site](https://docs.docker.com/compose/install/).

docker-compose.yml
```dockerfile
# Utiliza o formato mais recomendado com suporte a volumes e networks
version: '2'

# Especifica os serviços a serem utilizados.
services:
  dockerapp:
    # A instrução build define o path para o Dockerfile que será
    # utilizado para construir a imagem do dockerapp. Como o Dockerfile
    # se encontra no mesmo diretório do docker-compose.yml, é utilizado
    # o `.` (current directory).
    build: .
    
    # A instrução ports define as portas a serem exposta para a rede externa.
    # Deve-se utilizar o formato `host port: container port`.
    ports:
      - "5000:5000"
    
    # Um volume é um diretório no container designado a manter dados que sejam
    # independentes do ciclo de vida do container. Um uso típico do volume
    # consiste em compartilhar dados entre o container e a máquina host.
    # Deve-se utilizar o formato `host directory: container directory`. Aqui
    # estamos associando o diretório `/app` da máquina host com o diretório `/app`
    # do container. Desta forma é possível compartilhar o código fonte da
    # máquina local com o container, desta forma, a instrução `COPY` para copiar o
    # código do host para o container no Dockerfile deixa de ser necessária.
    # Isto permite que alterações no código fonte feitas na máquina host sejam
    # visualizadas instantaneamente no container sem necessidade de rebuildar a
    # imagem.
    volumes:
      - ./app:/app
      
  redis:
    # `image` é a única instrução necessária. Define qual imagem deve ser utilizada
    # para executar o container. É possível utilizar uma imagem existente ou construir
    # uma a partir de um Dockerfile. Todo serviço necessita de uma imagem OU de uma
    # instrução `build`.
    image: redis:3.2.0
```

**Por que não é necessário declarar a relação entre os serviços (dockerapp e redis)?**

Isso ocorre porque a versão 2 do docker-compose suporta docker networks, que
permite que os containers sejam descobertos pelo nome automaticamente. Todo serviço consegue alcançar qualquer outro serviço pelo nome. Desta forma, o uso de container
links não é mais necessário.

Antes de executar os containers, remova a instrução `COPY` do Dockerfile (dado que o compartilhamento do código entre o host e o container será feito pela instrução definida em `volumes` no docker-compose.yml.

Para executar a aplicação:
```
$ docker-compose up
```

O comando `up` constrói as imagens para todos os serviços definidos no docker-compose.yml, cria e inicializa os containers.