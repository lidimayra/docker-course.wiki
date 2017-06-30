Os tópicos anteriores abordaram a criação de redes utilizando o comando `docker network create`, entrentanto, em geral, o Docker workflow é automatizado pelo Docker Compose.

Por padrão, o Docker Compose configura uma única rede para os serviços. Cada container se conecta à rede padrão e se mantém acessível para os outros containers naquela mesma rede.

Execute o `docker-compose up` para iniciar os containers.

```
$ docker-compose up -d
Creating network "dockerapp_default" with the default driver
Creating dockerapp_redis_1
Creating dockerapp_dockerapp_1
```

A rede _dockerapp_default_ é criada com o driver padrão. O prefixo do nome da rede (_dockerapp_) vem do nome do diretório corrente.

O driver padrão desta rede é o _bridge driver_. Esta verificação pode ser feita com o comando `docker network ls`:

```
$ docker network ls
NETWORK ID          NAME                     DRIVER              SCOPE
730d57abfe26        bridge                   bridge              local
ceffb5b9137b        dockerapp_default        bridge              local
f6adc05ad62c        host                     host                local
819f7ac0f16c        none                     null                local
```

Quando os containers são encerrados com o `docker-compose down`, a network criada é encerrada também:
```
$ docker-compose down
Stopping dockerapp_dockerapp_1 ... done
Stopping dockerapp_redis_1 ... done
Removing dockerapp_dockerapp_1 ... done
Removing dockerapp_redis_1 ... done
Removing network dockerapp_default
```

Quando um comportamento diferente do padrão é desejado, é possível especificar as próprias redes com chaves top-level no arquivo `docker-compose`:

docker-compose.yml
```
version: '2'
services:
  dockerapp:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - ./app:/app
    networks:
      - my_net

  redis:
    image: redis:3.2.0
    networks:
      - my_net

networks:
  my_net:
    driver: bridge
```

Uma chave `network` foi adicionada no mesmo nível da chave `services`. A rede `my_net` foi definida, especificando o driver _bridge_. Ao definir uma rede customizada `my_net`, é possível especificar quais serviços podem se conectar a ela utilizando a chave `networks` dentro do nível `services`: uma lista de nomes referenciando entradas na chave top-level `networks`. Neste caso a rede `my_net` foi adicionada para ambos (_dockerapp_ e _redis_).

Inicie os containers com `docker-compose up`

```
$ docker-compose up -d
Creating network "dockerapp_my_net" with driver "bridge"
Creating dockerapp_dockerapp_1
Creating dockerapp_redis_1
```

Desta vez, a rede customizada _dockerapp_my_net_ foi criada ao invés da rede padrão.

É possível criar topologias mais complexas:

docker-compose.yml
```
$ cat docker-compose.yml
version: '2'
services:
  proxy:
    build: ./proxy
    networks:
      - front
  app:
    build: .
    networks:
      - front
      - back

  db:
    image: postgres
    networks:
      - back

networks:
  front:
    # Use a custom driver
    driver: bridge
  back:
    # Use a custom driver which takes special options
    driver: custom-driver-2
    driver_opts:
      foo: "1"
      bar: "2"

```

No exemplo acima, duas redes customizadas são criadas: _front_ e _back_. Três serviços são definidos: _proxy_, _app_ e _db_. O deploy do serviço _db_ ocorre na _back network_. O _proxy_ está isolado do _db_ porque eles não compartilham uma rede em comum. Apenas o _app_ pode se comunicar com ambos. Isto proporciona um tipo de isolamento entre os serviços.