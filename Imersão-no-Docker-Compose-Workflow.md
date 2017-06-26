Para subir a aplicação em background, podemos passar a opção `-d` para o comando `up`

```
$ docker-compose up -d
Starting dockerapp_redis_1
Starting dockerapp_dockerapp_1
```

É possível utilizar o `docker-compose ps` para listar os containers gerenciados pelo _docker-compose_.

```
$ docker-compose ps
        Name                       Command               State           Ports          
---------------------------------------------------------------------------------------
dockerapp_dockerapp_1   python app.py                    Up      0.0.0.0:5000->5000/tcp 
dockerapp_redis_1       docker-entrypoint.sh redis ...   Up      6379/tcp    
```

Outro comando útil é o `docker-compose logs`, que exibe logs agregados para os containers. Ao utilizar a opção `-f` é possível acompanhar os logs conforme são produzidos.

```
$ docker-compose logs -f
Attaching to dockerapp_dockerapp_1, dockerapp_redis_1
dockerapp_1  |  * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
redis_1      |                 _._                                                  
redis_1      |            _.-``__ ''-._                                             
redis_1      |       _.-``    `.  `_.  ''-._           Redis 3.2.0 (00000000/0) 64 bit
redis_1      |   .-`` .-```.  ```\/    _.,_ ''-._                                   
redis_1      |  (    '      ,       .-`  | `,    )     Running in standalone mode
redis_1      |  |`-._`-...-` __...-.``-._|'` _.-'|     Port: 6379
redis_1      |  |    `-._   `._    /     _.-'    |     PID: 1
redis_1      |   `-._    `-._  `-./  _.-'    _.-'                                   
redis_1      |  |`-._`-._    `-.__.-'    _.-'_.-'|                                  
redis_1      |  |    `-._`-._        _.-'_.-'    |           http://redis.io        
redis_1      |   `-._    `-._`-.__.-'_.-'    _.-'                                   
redis_1      |  |`-._`-._    `-.__.-'    _.-'_.-'|                                  
redis_1      |  |    `-._`-._        _.-'_.-'    |                                  
redis_1      |   `-._    `-._`-.__.-'_.-'    _.-'                                   
redis_1      |       `-._    `-.__.-'    _.-'                                       
redis_1      |           `-._        _.-'                                           
redis_1      |               `-.__.-'                                               
redis_1      | 
redis_1      | 1:M 26 Jun 03:43:44.391 # WARNING: The TCP backlog setting of 511 cannot be enforced because /proc/sys/net/core/somaxconn is set to the lower value of 128.
redis_1      | 1:M 26 Jun 03:43:44.391 # Server started, Redis version 3.2.0
redis_1      | 1:M 26 Jun 03:43:44.391 # WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
redis_1      | 1:M 26 Jun 03:43:44.391 # WARNING you have Transparent Huge Pages (THP) support enabled in your kernel. This will create latency and memory usage issues with Redis. To fix this issue run the command 'echo never > /sys/kernel/mm/transparent_hugepage/enabled' as root, and add it to your /etc/rc.local in order to retain the setting after a reboot. Redis must be restarted after THP is disabled.
redis_1      | 1:M 26 Jun 03:43:44.391 * The server is now ready to accept connections on port 6379
```

Ao passar o nome de um container específico, apenas o log do respectivo serviço é exibido:

```
$ docker-compose logs dockerapp
Attaching to dockerapp_dockerapp_1
dockerapp_1  |  * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
```

Para interromper a execução dos containers sem removê-los, é utilizado o comando `stop`

```
$ docker-compose stop
Stopping dockerapp_dockerapp_1 ... done
Stopping dockerapp_redis_1 ... done
```

Os mesmos containers podem ser executados novamente através do comando `up` ou `start`

```
$ docker-compose start
Starting redis ... done
Starting dockerapp ... done
```

Para remover os containers, é utilizado o comando `rm`

```
$ docker-compose rm
Going to remove dockerapp_dockerapp_1, dockerapp_redis_1
Are you sure? [yN] y
Removing dockerapp_dockerapp_1 ... done
Removing dockerapp_redis_1 ... done
```

Um workflow típico no docker-compose geralmente envolve alterações no código-fonte ou nas imagens e, em seguida, reconstruir as imagens.

Abra o _Dockerfile_ e altere o nome do usuário admin para o seu nome.

Dockerfile
```dockerfile
FROM python:3.5
RUN pip install Flask==0.11.1 redis==2.10.5
RUN useradd -ms /bin/bash lidi
USER lidi
WORKDIR /app
CMD ["python", "app.py"] 
```

Por padrão, o comando `docker-compose up` só constrói imagens que ainda não existem. Para forçar a construção da imagem, é necessário usar o comando `build`, que recria qualquer imagem especificada nos Dockerfiles.

```
$ docker-compose build
```

Ao rodar e acessar o container, o nome do usuário logado é exibido confome a alteração realizada no _Dockerfile_.

```
$ docker exec -it 0b8c615545ca bash
lidi@0b8c615545ca:/app$ 
```