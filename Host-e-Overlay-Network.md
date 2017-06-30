## Host Network
- Modelo com menor grau de segurança.
- Adiciona o container à rede do host.
- Ao realizar o deploy de um container para o host stack, ele ganha acesso total à interface do host.
- Este tipo de container é geralmente chamado de _open container_.

Para criar um _open container_ basta utilizar a opção `--net host`:

```
$ docker run -d --name container_4 --net host busybox sleep 1000
```

Liste as interfaces de rede deste container:
```
$ docker exec -it container_4 ifconfig
```

É possível conferir que todas as interface de rede da máquina host estão acessíveis para o container.

Não há isolamento para este tipo de container, portanto, ele fica amplamente desprotegido.

Vantagem do _open container_: Performance
Containers executados na mesma rede do host apresentam um alto nível de perfomance.

## Overlay Network
- O único modelo que suporta multi-host networking por padrão. O deploy de todos os outros modelos ocorrem em um único host.
- Exigem alguns pré-requisitos para serem criados:
    - Quando o Docker Engine é executado em Swarm Mode, é possível criar uma rede overlay em um manager node.
    - Quando o Docker Engine não é executado em Swarm Mode, a rede overlay exige um serviço de armazenamento chave-valor válido.

- Em cenários reais, o deploy da maioria dos serviços é feito para múltiplos hosts, portanto, a rede overlay é amplamente usada em produção.