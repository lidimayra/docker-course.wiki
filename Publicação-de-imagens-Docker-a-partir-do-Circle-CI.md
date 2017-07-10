Este tópico aborda a publicação de uma imagem Docker para o [Docker Hub](https://hub.docker.com/) (se os testes forem bem-sucedidos) de forma que seja possível realizar o _pull_ de uma imagem do Docker Hub e realizar o _deploy_ para os servidores de staging e produção.

Realize o login no Docker Hub.

Para publicar imagens no Docker Hub a partir do Circle CI, é necessário possuir as credenciais da conta Docker Hub salvas. Não é recomendado adicionar as credenciais ao histórico git. Para evitar isso, as credenciais podem ser adicionadas às variáveis de ambiente no Circle CI.

- Acesse o [Circle Ci Dashboard](https://circleci.com/dashboard)
- Selecione o projeto
- Acesse as configurações
- Selecione `Environment Variables`
- Clique em `Add Variable`
- Crie uma variável chamada `DOCKER_HUB_USER_ID` passando o seu nome de usuário no Docker Hub como valor.
- Crie uma variável chamada `DOCKER_HUB_PWD` passando a senha
- Crie uma variável chamada `DOCKER_HUB_EMAIL` passando o endereço de e-mail

As credenciais do Docker Hub foram salvas no Circle CI.
Próximo passo: adicionar as intruções de publicação de imagem no arquivo circle.yml

```yml
machine:
  pre:
    - curl -sSL https://s3.amazonaws.com/circle-downloads/install-circleci-docker.sh | bash -s -- 1.10.0
    - pip install --upgrade pip
    - pip install docker-compose

  services:
    - docker

dependencies:
  pre:
    - sudo pip install docker-compose

test:
  override:
    - docker-compose up -d
    - docker-compose run dockerapp python test.py

# Adiciona uma seção para acionar a implantação quando todos os testes passarem
deployment:
  # Adiciona subseção para instruir o circle ci a publicar no Docker Hub
  hub:
    # Configura as branches que devem acionar as instruções de implantação
    branch: [circle_ci_publish, master]
    # Especifica os comandos docker a serem executados
    commands:
      # Realiza login no Docker Hub utilizando as credenciais salvas no Circle CI.
      - docker login -e $DOCKER_HUB_EMAIL -u $DOCKER_HUB_USER_ID -p $DOCKER_HUB_PWD
      # É necessário especificar nome da imagem local e o nome da imagem no Docker hub.
      # Por construir a imagem Docker utilizando o docker-compose run, o nome da imagem
      # local é prefixado pelo nome do diretório corrente (o nome do repositório git).
      # A tag $CIRCLE_SHA1 é uma variável de ambiente pré-configurada no Circle CI: seu
      # valor é definido de acordo com o commit mais recente do repositório
      - docker tag docker-course_dockerapp $DOCKER_HUB_USER_ID/dockerapp:$CIRCLE_SHA1
      - docker tag docker-course_dockerapp $DOCKER_HUB_USER_ID/dockerapp:latest
      - docker push $DOCKER_HUB_USER_ID/dockerapp:$CIRCLE_SHA1
      - docker push $DOCKER_HUB_USER_ID/dockerapp:latest
```

Em seguida, é necessário taggear a imagem. Taggear imagens corretamente é um fator crítico para manter o controle e a procedência de um fluxo de trabalho baseado em containers.

Para cada imagem Docker, deve ser possível rastrear os exatos Dockerfile e o build context utilizados durante a criação.

A imagem recém-criada do dockerapp receberá duas tags. Uma é o git hash do código fonte, desta forma, é possível associar uma imagem com o Dockerfile e build context exatos (os mesmos usados na criação).

A outra tag é latest, que sempre irá referenciar a imagem mais-recente aprovada no testes automatizados.

Em seguido é necessário enviar as alterações para o repositório remoto.

```
$ git add circle.yml
$ git commit -m "push to dockerhub from circleCI"
$ git push --set-upstream origin circle_ci_publish
```

Após fazer o _push_ para o github, é possível conferir que uma _build_ foi acionada acessando o [painel do circle ci](https://circleci.com/dashboard).

Após a conclusão do build, é possível conferir o novo repositório no [Docker Hub](https://hub.docker.com).

Ao listar as tags, é possível conferir duas imagens: uma com a tag _latest_ e outra contendo o git hash mais recente. Estas duas imagens devem ser idênticas.