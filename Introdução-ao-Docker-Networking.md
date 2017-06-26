O Docker utiliza as capacidades de networking do SO da máquina host para fornecer suporte aos containers. Uma vez que o _Docker daemon_ é instalado na máquina host, uma _bridge network interface_ (docker0) é proporcionada sobre o host e é usada como uma ponte para o tráfego externo à rede para os containers internos hospedados na máquina host.

Cada container é conectado à _bridge newtwork_ através da sua interface de network. Os containers podem se conectar uns aos outros e ao mundo externo.

Há 4 tipos de _Docker network_:
- Closed Network (também chamada de None Network)
- Bridge Network
- Host Network
- Overlay Network

Para verificar as Docker networks existentes:

```
$ docker network ls
NETWORK ID          NAME                     DRIVER              SCOPE
adcf2d99aed6        bridge                   bridge              local
f6adc05ad62c        host                     host                local
819f7ac0f16c        none                     null                local
```

Por padrão, três networks são criadas quando o Docker é instalado: _bridge_, _host_ e _none_.