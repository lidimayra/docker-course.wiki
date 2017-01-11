O _container_ será criado a partir de uma imagem. A imagem usada aqui se chama _buybox_.

- Acesse o [Docker Hub](https://hub.docker.https://hub.docker.com/https://hub.docker.com/com/)
- Busque por `busybox`
- Selecione a primeira opção (oficial)

- Abra o terminal de comandos
- Para listar as imagens já existentes na máquina local, utilize o comando `docker images`
- Para rodar um container, deve ser usado o comando `docker run <repository>:<tag> <command>[arguments]`

`sudo docker run busybox:1.24 echo "Hello World"`

`sudo docker run busybox:1.24 ls \`

- É possível acessar o _container_ no modo interativo, utilizando as opções `-i` e `-t`
    - `-i` inicia um _container_ interativo
    - `-t` cria um pseudo-TTY que anexa _stdin` e `stdout`

```
$ sudo docker run -i -t busybox:1.24
/ # ls
/ # touch a.txt
/ # ls
/ # exit
$
```  

