As camadas são empilhadas umas sobre as outras e formam uma base para o sistema de arquivos do container.

Cada imagem pode ser composta de diversas camadas e cada camada é uma imagem.

A imagem que se encontra abaixo de todas as outras é chamada de imagem base.

É possível checar o set completo de camadas utilizando o comando `docker history`
Exemplo utilizando o busybox:
```
$ sudo docker history busybox:1.24
IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
47bcc53f74dc        10 months ago       /bin/sh -c #(nop) CMD ["sh"]                    0 B                 
<missing>           10 months ago       /bin/sh -c #(nop) ADD file:47ca6e777c36a4cfff   1.113 MB   
```

A imagem busybox consiste de duas camadas. A camada base é para adicionar um arquivo e a segunda camada é para rodar o _bash_.

Quando um container é criado, é adicionada uma nova e fina camada gravável no topo da pilha subjacente.
Esta camada é geralmente chamada de camada gravável do container. Todas as alterações feitas no container em execução (como criação/modificação/remoção de arquivos) são escritas nessa camada.

A principal diferença entre um container e uma imagem é a camada gravável no topo. Qualquer escrita que adicione ou modifique dados existentes é armazenada nesta camada.

Quando um container é apagado, a camada gravável é apagada também, porém a imagem subjacente se mantém inalterada, pois cada container possui a sua própria camada gravável, onde as alterações são armazenadas.

Múltiplos containers podem compartilhar acesso à mesma imagem subjacente e ainda assim possuir seus próprios dados.
