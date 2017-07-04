Associação do Circle CI com uma conta no GitHub

Os passos para o build do Circle CI são definidos no arquivo `circle.yml`, que deve ser armazenado no diretório raiz do repositório git.

circle.yml
```yml
# A seção machine configura a máquina virtual no servidor de integração
# contínua que executa os testes
machine:
  pre:
    # O serviço Docker é definido na VM, que é configurada para instalar
    # o Docker 1.10 (acima da versão mínima para suportar o comando 
    # `docker-compose run`)
    - curl -sSL https://s3.amazonaws.com/circle-downloads/install-circleci-docker.sh | bash -s -- 1.10.0
  services:
    - docker

# A seção dependencies é usada para configurar as dependências específicas
# de lingugagem do projeto. Aqui o docker-compose é instalado.
dependencies:
  pre:
    - sudo pip install --upgrade pip
    - sudo pip install docker-compose

# A seção test define como os testes devem ser executados.
test:
  # Os comandos inferidos pelo Circle CI são sobrescritos pelos comandos    
  # customizados.
  override:
    - docker-compose up -d
    - docker-compose run dockerapp python test.py

```

- Realize o push do projeto docker app contendo o arquivo `circle.yml`
- Realize o login no [circleci.com](https://www.circleci.com) com a sua conta do GitHub.
- Adicione o projeto

O build será iniciado em seguida. Cada vez que alterações forem enviadas para o repositório remoto, uma build é iniciada automaticamente.