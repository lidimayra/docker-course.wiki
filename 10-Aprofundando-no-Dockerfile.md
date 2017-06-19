## Acoplando as instruções `RUN`
- Cada comando `RUN` executará o comando na camada gravável do container e commitar o container como uma nova imagem
- Esta nova imagem é usada para o pŕoximo passo no Dockerfile. Então cada instrução `RUN` cria uma nova camada na imagem
- É recomendado acoplar as instruções `RUN` em um Dockerfile para reduzir o número de camadas criadas.

Portanto, utilizando o exemplo do tópico anterior, ao invés de chamarmos três instruções:
```
FROM debian:jessie
RUN apt-get update
RUN apt-get install -y git
RUN apt-get install -y vim
```

O ideal seria:
```
FROM debian:jessie
RUN apt-get update && apt-get install -y \
    git \
    vim
```

Desta forma, apenas uma camada será adicionada no topo da imagem base ao invés de três.