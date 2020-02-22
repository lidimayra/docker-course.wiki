Este tópico aborda a sintaxe do Dockerfile e boas práticas.

## Acoplar as instruções `RUN`
- Cada comando `RUN` executará o comando na camada gravável do container e commitará o container como uma nova imagem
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

Após realizar o build desta imagem, cada vez que um container for executado, a mensagem `hello world` será exibida.

```
$ docker run 744259b4b985
hello world
```

É possível sobrescrever as instruções `CMD` em tempo de execução. Ao chamar `docker run` é possível especificar um comando diferente a ser executado.

```
$ docker run 744259b4b985 echo "hello docker"
hello docker
```

## Docker Cache
Após realizar o build de uma imagem, é possível perceber que os builds posteriores são executados mais rápidos do que o primeiro. Isso ocorre por causa do Docker Cache.

- Cada vez que o Docker executa uma instrução, uma nova camada é construída.
- Na vez seguinte, se a instrução não for alterada, o Docker reutiliza a camada existente

A situação é indicada pelo output `Using cache`, exibido após a chamada das instruções.
```
→︎ docker build -t lidimayra/debian .
Sending build context to Docker daemon 2.048 kB
Step 1/3 : FROM debian:jessie
 ---> a25c1eed1c6f
Step 2/3 : RUN apt-get update && apt-get install -y     git     vim
 ---> Using cache
 ---> fa97a8f181d8
Step 3/3 : CMD echo hello world
 ---> Using cache
 ---> 744259b4b985
Successfully built 744259b4b985
```

Isso ajuda a reduzir o build-time. Porém, se o Docker Cache for usado excessivamente, alguns problemas podem ocorrer.

Exemplo:

Dockerfile
```
FROM ubuntu:14.04
RUN apt-get update
RUN apt-get install -y git
```

Após o build, todas as camadas se encontram no Docker Cache.
Caso este Dockerfile seja modificado para adicionar o package curl:

```
FROM ubuntu:14.04
RUN apt-get update
RUN apt-get install -y git curl
```

O Docker percebe que as duas primeiras instruções permaneceram inalteradas e reutiliza o cache dos passos anteriores. Como o `apt-get update` não é executado, há a possibilidade de que versões desatualizadas do git e curl sejam utilizadas.

A solução é acoplar o `apt-get` e o `apt-get update` como uma única instrução. Desta forma, cada vez que o `apt-get` for modificado, a instrução inteira será re-executada garantindo as versões mais recentes dos packages.

```
FROM ubuntu:14.04
RUN apt-get update && apt-get install -y \
    git \
    curl
```

Também é possível instruir o docker a invalidar o cache utilizando a flag `--no-cache` no comando `docker build`

```
$ docker build -t lidimayra/debian . --no-chache=true
```

## Instrução `COPY`
- A instrução `COPY` copia os arquivos ou diretórios do _build context_ e os adiciona ao sistema de arquivos do _container_.

Exemplo:
```
$ touch abc.txt
$ vim Dockerfile
```

Dockerfile
```
FROM debian:jessie
RUN apt-get update && apt-get install -y \
    git \
    vim

COPY abc.txt /src/abc.txt
```

Realize o build da nova imagem.
```
$ docker build -t lidimayra/debian .
```

Execute o Docker em modo interativo e acesse os arquivos do container para verificar o arquivo copiado.
```
$ docker run -it f0fd395fd312
# ls src
abc.txt
```

## Instrução `ADD`
- Similar ao `COPY`, porém permite não apenas copiar os arquivos, mas também realizar o download de um arquivo da internet e copiar para o container.
- Possui a habilidade de extrair arquivos compactados automaticamente. Se o argumento _src_ for um arquivo local em um formato compactado reconhecido, é extraído no caminho especificado no sistema de arquivos do container.

- Geralmente, é recomendável usar `COPY` por ser mais transparente que o `ADD`. `COPY` suporta exclusivamente a cópia básica de arquivos locais para dentro do container.
- A regra é: "Use `COPY` a menos que você tenha completa certeza de que precisa do `ADD`"