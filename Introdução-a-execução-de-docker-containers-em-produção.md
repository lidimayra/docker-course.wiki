O Docker tem ganho popularidade e muitas organizações tem passado a utilizar aplicações conteinerizadas em produção. Entretanto, há algumas diferentes perspectivas sobre o assunto.

Por um lado muitos pioneiros confiam que um web app distribuído pode ser implantado utilizando Docker e têm incorporado a tecnologia ao ambiente de produção. Por outro lado, algumas pessoas oferecem resistência ao uso do Docker em produção por pensar que o fluxo de trabalho é altamente complexo ou instável para casos de uso na vida real.

Docker é uma considerada uma tecnologia em _bleeding edge_ e também, é uma das tecnologias mais atraentes da última década em termos da sua disruptura em relação ao desenvolvimento de software, operações, arquitetura de sistemas, testes e práticas de conformidade (compliance). Mas o Docker em si ainda é bastante jovem e há alguns pontos de atenção ao utilizá-lo em produção.

Ainda faltam algumas peças sobre o Docker acerca persistência de dados, redes, segurança e gerenciamento de identidade.

O ecossistema de suporte a aplicações dockerizadas em produção como ferramentas de monitoramento e logging ainda não está totalmente pronto.

Entretanto, como a tecnologia de containers Docker está evoluindo em alta velocidade, a maior parte dos pontos mencionados estão sendo direcionados e o Docker tem se tornado o pdrão pra construir aplicações para ambientes de produção.

Vale a pena ressaltar que muitas organizações já estão utilizando Docker em produção como o Spotify, Yelp e Battlefy, entre outras. A forma mais popular de implantar containers Docker em produção atualmente consiste em disponibilizar máquinas virtuais e implantar os containers nelas.

## Por que rodar Docker containers dentro de máquinas virtuais?

A principal preocupação é abordar questões relacionadas à segurança. É um ponto crítico garantir que um cliente não possa acessar os dados de outro cliente ou o tráfego da rede. Neste momento, o isolamento fornecido pelo Docker ainda não é tão robusto como a segregação estabelecida pelos hypervisors para máquinas virtuais.

Além disso, sem isolamento no nível do hardware, todos os containers compartilhar os recursos do kernel. Se um container pode monopolizar os recursos do kernel, é possível que prive os outros containers no mesmo host, resultando em um DoS (Denial of Service), através do qual usuários legítimos não consigam acessar partes do sistema ou o sistema inteiro.

É sabido que a maior parte dos serviços de gerenciamento de containers (como o Google Container Engine e Amazon EC2 Container Service) ainda utilizam máquinas virtuais internamente.

## Docker Machine
A forma mais simples de disponibilizar novas máquinas virtuais e executar containers sobre elas é utilizando a _Docker Machine_. A _Docker Machine_ pode proporcionar novas VMs, instalar ferramentas Docker nelas e configurar o cliente Docker para associá-lo às máquinas Docker remotas.

É necessário instalar a _Docker machine_ no local box. Desta forma, é possível disponibilizar uma VM na máquina local. Para isto, é necessário utilizar o VirtualBox, uma ferramenta de virtualização que permite a instalação de múltiplos sistemas operacionais em uma única máquina.

A _Docker Machine_ também fornece diferentes drivers para a maioria dos provedores de nuvem populares como Amazon AWS, Google App Engine, DigitalOcean, entre outros. Desta forma, é possível utilizar a _Docker machine_ para disponibilizar máquinas virtuais na nuvem.

Neste curso, a _Docker machine_ será utilizada para implantar o _docker_app_ _container_ na nuvem.

Executar container na nuvem é bastante diferente da execução em local box.

Conforme explicado anteriormente, no arquivo _Docker compose_, a montagem do diretório da aplicação na máquina local ao diretório da aplicação no container.

Não há problema algum em rodar a imagem do _docker_app_ no ambiente local. Entretanto, isso problemas podem ocorrer se o container for implantado em uma VM na nuvem, pois a VM não necessariamente possui o diretório da aplicação como nós temos na máquina local.

A solução mais simples para este problema é: ao invés de usar a montagem em volume, a aplicação é copiada do local box para a imagem Docker no momentos de construir a imagem do _docker_app_. Desta forma, o diretório da aplicação é construído dentro da imagem, então quando a imagem é implantada para qualquer VM remota, é garantido que o diretório da aplicação esteja presente no container quando ele for iniciado.

## Aplicação

Altere a seção branch no arquivo circle.yml para configurar **todas** as branches.

Isto será feito visando a simplicidade, de forma a facilitar a publicação de imagens para o Docker Hub a partir do CircleCI realizando o push para qualquer branch.

Esta pŕatica não deve ser adotada em produção. Apenas as branches selecionadas devem ser publicadas no Docker Hub (como a branch principal ou algumas branch de funcionalidades):

```yml
deployment:
  hub:
    # Configura a seção branch para todas as branches.
    branch: /.*/
```

Em seguida, é necessário remover a seção de volumes do _Docker Compose_.

docker-compose.yml
```yml
version: '2'
services:
  dockerapp:
    build: .
    ports:
      - "5000:5000"

  redis:
    image: redis:3.2.0
```

Por último é necessário alterar o _Dockerfile_

```Dockerfile
USER admin
# Adiciona a instrução para copiar o diretório `app` do local host
# para a imagem de forma que o container possa rodar em qualquer VM,
# independente da pré-existência do diretório
COPY app /app
WORKDIR /app
CMD ["python", "app.py"] 
```

Commite as alterações e suba para o repositório no GitHub:
```
$ git add Dockerfile circle.yml docker-compose.yml
$ git commit -m "update deployment branch and remove volume"
$ git push --set-upstream docker-course foo
```

Uma _build_ é acionada no CircleCI. Uma vez que a build for completa, a imagem é publicada no Docker Hub.

Certifique-se de que a imagem esteja publicada no Docker Hub, de forma a tê-la pronta para sem implantada na nuvem.