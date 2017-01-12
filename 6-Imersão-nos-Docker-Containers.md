No exemplo anterior foi mostrado como rodar um container em _foreground_, entretanto, na maioria das vezes, os _containers_ são executados em _background_. Para rodar um container em _background_ (_detached mode_), utiliza-se o parâmetro `-d`.

Isso significa que após dar o start no _container_, o console fica livre para receber outros comandos.

```
$sudo docker run -d busybox:1.24 sleep 1000
2bf7fb4ec5684a15c377364758887916600dc6b722b41d43c98d333db7210c7b
```

* O comando `sleep` foi utilizado aqui para a suspensão temporária da execução (1s)

Ao fazer isso o docker retorna a id do _container_.
O docker _container_ está rodando em _background_. Como verificar isso? É possível visualizar todos os _containers_ em execução local através do comando `docker ps`

```
$ sudo docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
2bf7fb4ec568        busybox:1.24        "sleep 1000"        5 minutes ago 
```

Para exibir todos os _containers_ locais (incluindo os que não estiverem em atividade), deve-se acrescentar a opção `-a` ao comando.

Para que impedir que o _container_ seja armazenado após a sua execução:
```
$ sudo docker --rm busybox:1.24 sleep 1
```

Para especificar um nome para o _container_:
```
$ sudo docker --name hello_world busybox:1.24
```

Quando o nome não é especificado, o docker gera um nome automaticamente.

Para exibir informações de baixo nível, utiliza-se o comando `inspect`
```
$ sudo docker inspect 3c536404584a
```