Esta rede não possui nenhum tipo de acesso ao mundo externo. A _none network_ adiciona um container a uma rede específica para o container. Este container não possui uma interface de rede, então é completamente isolado. Este tipo de container é chamado de _closed container_.

Para criar um _closed container_, nós podemos passar a opção `--net none` ao comando `docker run`.

```
$ docker run -d --net none busybox sleep 1000
Unable to find image 'busybox:latest' locally
latest: Pulling from library/busybox
27144aa8f1b9: Pull complete 
Digest: sha256:be3c11fdba7cfe299214e46edc642e09514dbb9bbefcd0d3836c05a1e0cd0642
Status: Downloaded newer image for busybox:latest
e777e05c6757b3526d69c74d9efbe54c9a00f0453fa88241855364aa1fc3a542
```

Acesse o shell deste container. A imagem utilizada no exemplo é do _busybox_, uma distribução Linux que utilizada o _ash_ como shell (e não o _bash_):

```
$ docker exec -it e777e05c6757 /bin/ash
```

Realize um ping para o endereço de IP `8.8.8.8`, que corresponde ao serviço de DNS público do Google.

```
/ # ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8): 56 data bytes
ping: sendto: Network is unreachable
```

Ao contrário do que ocorre se o ping for feito na máquina host, o IP não pode ser alcançado, pois o container está isolado do mundo externo.

Rode o comando `ifconfig` dentro do container para listar todas as interfaces de rede do container:

```
/ # ifconfig
lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
```

Apenas uma interface de rede é exibida. Este é um tipo especial de interface denominado _loopback interface_, que não está conectado a nenhuma rede e está atribuído ao endereço IP `127.0.0.1`. É usado, principalmente, por aplicações internas na máquina local.

O principal benefício deste modelo isolado é proporcionar o nível máximo de proteção de rede, dado que os containers não podem ser acessados fora do host. Entretanto, não é uma boa opção se uma rede ou conexão à internet for necessária, como por exemplo, se a aplicação realizar requests _HTTP_ para o mundo externo.