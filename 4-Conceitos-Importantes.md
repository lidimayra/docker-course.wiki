## Imagens
- Templates _read only_ usados na criação de _containers_.
- Criadas utilizando o comando _build_, tanto por nós quanto por outros usuários do docker.
- Podem se tornar muito grandes e, por este motivo, são compostas de camadas de outras imagens, permitindo assim que uma quantidade mínima de dados seja manipulada de cada vez.
- São armazenadas em um Docker _registry_ (e.g: StockerHub).

## Containers
- Considerando que uma imagem fosse uma classe, poderíamos pensar no container como uma instância da classe.
- São leves e encapsulamentos portáteis de ambientes para rodar aplicações.
- São criados a partir de imagens. Dentro de um container, estão todos os binários e dependências necessárias para rodar uma aplicação.

## Registries
- Um _registry_ é onde as imagens são armazenadas
- É possível hospedar o próprio _registry_ ou utilizar o _registry_ público do Docker, denominado [DockerHub](https://hub.docker.com/).
- Dentro de um _registry_, as imagens são armazenadas em repositórios.

## Repositórios
- Um repositório é uma coleção de diferentes imagens docker de mesmo nome, com diferentes tags. Cada tag geralmente representa uma versão diferente da imagem.