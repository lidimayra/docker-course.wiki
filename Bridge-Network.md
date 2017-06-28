Este é o tipo padrão de rede em Docker containers.
Todos os containers na mesma _bridge network_ estão conectados entre si e podem se conectar ao mundo externo através da _bridge network interface_.

Execute o comando `docker network ls` para listar todas as redes Docker no host local:

```
$ docker network ls
NETWORK ID          NAME                     DRIVER              SCOPE
7d343809ea4c        bridge                   bridge              local
f6adc05ad62c        host                     host                local
819f7ac0f16c        none                     null                local
```

O Docker cria um rede padrão _bridge_ quando o Docker daemon é inicializado. Utilizando o comando `inspect`, é possível conferir os detalhes desta rede:

```
$ docker network inspect bridge
[
    {
        "Name": "bridge",
        "Id": "7d343809ea4c12958654680bfaa7d3852715b97cef512466c80787fa5f4a1cfe",
        "Created": "2017-06-26T20:58:08.603870009-03:00",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.17.0.0/16",
                    "Gateway": "172.17.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Containers": {},
        "Options": {
            "com.docker.network.bridge.default_bridge": "true",
            "com.docker.network.bridge.enable_icc": "true",
            "com.docker.network.bridge.enable_ip_masquerade": "true",
            "com.docker.network.bridge.host_binding_ipv4": "0.0.0.0",
            "com.docker.network.bridge.name": "docker0",
            "com.docker.network.driver.mtu": "1500"
        },
        "Labels": {}
    }
]
```

A subrede `172.17.0.0/16` está alocada para esta _bridge network_. O intervalo IP desta subrede varia de  `172.17.0.0` a `172.17.255.255`.

Rode um container definido com o nome _container_1_ a partir da imagem _busybox_:

```
$ docker run -d --name container_1 busybox sleep 1000
11c9a4154c177255e3ac1bba878c4a0311b2d6b5ca3b8931d0ac178bb3e0ac2d
```

Desta vez, não foi necessário especificar a flag `--net`. A _bridge network_ foi automaticamente escolhida para o container.

Execute o comando `ifconfig` dentro do container para listar as interfaces de rede existentes:
```
$ docker exec -it container_1 ifconfig
eth0      Link encap:Ethernet  HWaddr 02:42:AC:11:00:02  
          inet addr:172.17.0.2  Bcast:0.0.0.0  Mask:255.255.0.0
          inet6 addr: fe80::42:acff:fe11:2/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:76 errors:0 dropped:0 overruns:0 frame:0
          TX packets:8 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:10998 (10.7 KiB)  TX bytes:648 (648.0 B)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)


```

Há duas interfaces de rede: uma interface _Loopback_ e uma interface de rede privada. A interface _Loopback_ é a mesma do _closed container_ (tópico anterior), que corresponde a `127.0.0.1`. É utilizada para aplicações internas e não consegue se conectar ao mundo externo. A interface de rede privada é conectada à _bridge network_. Conforme mencionado anteriormente, a _bridge network_ possui um IP entre `172.17.0.0` e `172.17.255.255`. Esta interface de rede `172.17.0.2` se encontra dentro deste intervalo e pode ser utilizada para acessar outros containers na mesma _bridge network_.

Rode um segundo container, denominado _container_2_, que será executado na mesma _bridge network_.

```
$ docker run -d --name container_2 busybox sleep 1000
```

Liste as redes existentes:

```
$ docker exec -it container_2 ifconfig
eth0      Link encap:Ethernet  HWaddr 02:42:AC:11:00:03  
          inet addr:172.17.0.3  Bcast:0.0.0.0  Mask:255.255.0.0
          inet6 addr: fe80::42:acff:fe11:3/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:43 errors:0 dropped:0 overruns:0 frame:0
          TX packets:8 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:5709 (5.5 KiB)  TX bytes:648 (648.0 B)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
```

O IP associado à interface de rede privada é `172.17.0.3`, também incluso no intervalo IP da _bridge network_.

Agora faça um ping deste IP do _container_2_ a partir do _container_1_.

```
$ docker exec -it container_1 ping 172.17.0.3
PING 172.17.0.3 (172.17.0.3): 56 data bytes
64 bytes from 172.17.0.3: seq=0 ttl=64 time=0.091 ms
64 bytes from 172.17.0.3: seq=1 ttl=64 time=0.075 ms
64 bytes from 172.17.0.3: seq=2 ttl=64 time=0.085 ms
64 bytes from 172.17.0.3: seq=3 ttl=64 time=0.076 ms
```

No exemplo acima é possível perceber que o _container_1_ consegue alcançar a rede do _container_2_ por IP através das interfaces de rede privada.

Os containers também podem usar esta interface privada para se conectar ao mundo externo.

Ping para DNS público do Google a partir do _container_1_:

```
$ docker exec -it container_1 ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8): 56 data bytes
64 bytes from 8.8.8.8: seq=0 ttl=46 time=51.542 ms
64 bytes from 8.8.8.8: seq=1 ttl=46 time=51.486 ms
64 bytes from 8.8.8.8: seq=2 ttl=46 time=51.081 ms
```

Entretanto, por padrão, diferentes _bridge networks_ são isoladas uma da outra, de forma que containers em uma _bridge network_ não conseguem acessar containers em outra _bridge network_.

Crie uma nova _bridge network_ customizada com o nome _my bridge_. O comando para criar uma rede é `docker network create`, a opção `--driver` é utilizada para especificar o driver da rede:

```
$ docker network create --driver bridge my_bridge
912605304dddf792ad72ae9adbd1a2ea84c981f850448da0d60afdbfb67669b6

```

Inspecione a rede criada para verificar o seu intervalo IP:
```
$ docker network inspect my_bridge
[
    {
        "Name": "my_bridge",
        "Id": "912605304dddf792ad72ae9adbd1a2ea84c981f850448da0d60afdbfb67669b6",
        "Created": "2017-06-28T01:51:00.000831864-03:00",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "172.19.0.0/16",
                    "Gateway": "172.19.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Containers": {},
        "Options": {},
        "Labels": {}
    }
]

```

A subrede é `172.19.0.0/16` e o intervalo vai de `172.19.0.0` a `172.19.255.255`.

Execute um container chamado _container_3_ na nova rede _my_bridge_ utilizando a opção `--net`

```
$ docker run -d --name container_3 --net my_bridge busybox sleep 1000
cd6c8a70f972e857c7232bdaf47d633b1e3482f5bed3d14097eabc6806ae7553
```
Confira as redes do _container_3_:
```
$ docker exec -it container_3 ifconfig
eth0      Link encap:Ethernet  HWaddr 02:42:AC:13:00:02  
          inet addr:172.19.0.2  Bcast:0.0.0.0  Mask:255.255.0.0
          inet6 addr: fe80::42:acff:fe13:2/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:86 errors:0 dropped:0 overruns:0 frame:0
          TX packets:8 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:13078 (12.7 KiB)  TX bytes:648 (648.0 B)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

```

É possível perceber que o IP se encontra dentro do intervalo da rede _my_bridge_.

Agora realize um ping do _container_3_ para o IP do _container_1_:

```
$ docker exec -it container_3 ping 172.17.0.2
PING 172.17.0.2 (172.17.0.2): 56 data bytes

```

O _container_1_ não pode ser alcançado a partir do _container_3_, pois estão em _bridge netowrks_ diferentes e cada _bridge network_ fica isolada da outra. Porém o Docker possui uma funcionalidade que permite conectá-los, de forma que o container possa falar com outros containers naquela mesma rede. Isso é feito através do comando `docker network connect`.

```
$ docker network connect bridge container_3
```

Liste as interfaces de rede do _container_3_ novamente:

```
$ docker exec -it container_3 ifconfig
eth0      Link encap:Ethernet  HWaddr 02:42:AC:13:00:02  
          inet addr:172.19.0.2  Bcast:0.0.0.0  Mask:255.255.0.0
          inet6 addr: fe80::42:acff:fe13:2/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:164 errors:0 dropped:0 overruns:0 frame:0
          TX packets:22 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:23662 (23.1 KiB)  TX bytes:1908 (1.8 KiB)

eth1      Link encap:Ethernet  HWaddr 02:42:AC:11:00:04  
          inet addr:172.17.0.4  Bcast:0.0.0.0  Mask:255.255.0.0
          inet6 addr: fe80::42:acff:fe11:4/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:45 errors:0 dropped:0 overruns:0 frame:0
          TX packets:8 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:6115 (5.9 KiB)  TX bytes:648 (648.0 B)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

```

O _container_3_ passou a ter mais uma interface e ela se encontra exatamente no intervalo da _bridge network_ em que se encontram os outros containers.

Realize o ping do _container_3_ para o _container_1:
```
$ docker exec -it container_3 ping 172.17.0.2
PING 172.17.0.2 (172.17.0.2): 56 data bytes
64 bytes from 172.17.0.2: seq=0 ttl=64 time=0.111 ms
64 bytes from 172.17.0.2: seq=1 ttl=64 time=0.220 ms

```

É possível desconectar o container da rede _bridge_ novamente.

```
$ docker network disconnect bridge container_3
```