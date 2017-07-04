Integração contínua é uma prática de Engenharia de Software em que alterações isoladas são imediatamente testadas e reportadas quando adicionadas à base de código.

Seu objetivo é proporcionar feedback rápido, de forma que se um defeito for introduzido na base de código, possa ser identificado e corrigido o quanto antes.

## Típico fluxo de Integração Contínua sem Docker
- Os desenvolvedores enviam o código para o repositório local
- Após a conclusão das features, as alterações são enviadas para o repositório central
- Um servidor de integração contínua monitora o repositório central
- Geralmente, um commit no repositório central, aciona uma build no servidor de integração contínua
- O processo de build varia de uma aplicação para outra, mas normalmente envolve construir a aplicação utilizando a base de código mais recente e executar os testes unitários e de integração.
- O servidor de integração contínua também atribui um rótulo à versão do código recém construído.
- O servidor de integração contínua também pode ser configurado para realizar o deploy da aplicação para o servidor de _staging_ ou de produção após validar o build.

## Fluxo de Integração Contínua com Docker
- Geralmente, o servidor de integração contínua realiza o build da imagem Docker após realizar o build da aplicação.
- A aplicação é transportada dentro da imagem e o servidor de integração contínua realiza o _push_ da imagem para um Docker registry.
- É possível realizar o _pull_ da imagem recém construída do Docker registry e rodar a aplicação dentro do container em outro host (em um ambiente de desenvolvimento, staging ou produção).