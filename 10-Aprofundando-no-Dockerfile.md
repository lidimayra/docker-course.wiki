Este tópico aborda a sintaxe do Dockerfile e boas práticas.

## Acoplar as instruções `RUN`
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

## Ordenar alfanumericamente argumentos multi-line
- Isto ajuda a evitar duplicação de pacotes e torna a facilita a atualização da lista

Exemplo: Inserção do pacote python entre git e vim, de forma que estejam ordenados alfanumericamente.
```
FROM debian:jessie
RUN apt-get update && apt-get install -y \
    git \
    python \
    vim
```
## Instruções `CMD`
- As instruções `CMD` especificam quais comandos devem ser executados ao iniciar o container.
- Se as instruções `CMD` não forem especificadas, o Docker usa o comando default definido pela imagem base.
- Ao contrário das instruções `RUN` as instruções `CMD` não são executadas quando a imagem é construída.
- Os comandos podem ser especificados no formato _exec_ (recomendado) ou _shell_.

```
FROM debian:jessie
RUN apt-get update && apt-get install -y \
    git \
    vim

CMD ["echo", "hello world"]
```