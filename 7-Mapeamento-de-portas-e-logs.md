Será utilizada a imagem do Tomcat. Tomcat é um servidor web open source que executa Java Servlets

Acesse a página da [imagem do Tomcat (oficial)](https://hub.docker.com/_/tomcat/) no Docker Hub.

Conforme descrito na página, sabe-se que o Tomcat utiliza a porta 8080 por padrão. Ou seja, ao executarmos:
```
$ docker run -it --rm tomcat:8.0
```

A porta `8080` será utilizada.

É possível mapear uma outra porta no host utilizando a opção `-p`.
```
$ docker run -it --rm -p 8888:8080 tomcat:8.0
```

Quando fazemos `-p 8888:8080`, estamos expondo a porta do container (`8080`) e mapeando-a para a porta do host `8888`.

Desta forma, o servidor Tomcat pode ser acessado utilizando a url do host na porta mapeada. Se o sistema operacional utilizado é o Linux ou se o Docker utilizado for o Docker for Mac/Docker for Windows, o host nesse caso seria o _localhost_. Caso o Docker Toolbox esteja em uso, o host é o Linux da máquina virtual rodando o docker.

Na maioria dos casos, principalmente em produção, os containers são rodados em produção. Então, aplicando o `-d` (_detached mode_) descrito no tópico anterior:

```
$ sudo docker run -it -d -p 8888:8080 tomcat:8.0
```

Para acessar o log, basta utilizar o comando `docker logs <id>`

```
$ sudo docker logs b734d150e196
```

* b734d150e196 é a ID do container. Pode ser encontrada ao listar os containers com o comando `docker ps`.