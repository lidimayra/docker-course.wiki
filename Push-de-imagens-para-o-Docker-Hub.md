Ao realizar o _push_ para um repositório Docker, outros desenvolvedores podem usar aquela imagem. Também é possível realizar o _pull_ daquela imagem para um ambiente de produção.

A maneira mais fácil de disponibilizar imagens é utilizando o [Docker Hub](https://hub.docker.com/), que fornece repositórios gratuitos para imagens públicas. 

Para associar uma imagem a uma conta Docker Hub é necessário renomear a imagem para o formato `docker_hub_id/repository_name`. O comando utilizado para renomear a imagem é o `docker tag`.

Liste as imagens existentes para coletar o `IMAGE_ID`:
```
$ docker images
REPOSITORY              TAG                 IMAGE ID            CREATED             SIZE
<none>                  <none>              ef2306e03b35        4 days ago          2.36 GB
debian                  1.01                f0fd395fd312        4 days ago          247 MB
```

Para renomear a imagem, utilize o comando `docker tag`, passando o `IMAGE_ID` e o nome do repositório no Docker Hub. É recomendado passar uma tag para a imagem, do contrário, o Docker utilizará a tag `latest` padrão.

```
$ docker tag f0fd395fd312 lidimayra/debian:1.01
```

Ao listar as imagens novamente, é possível conferir que a imagem recebeu a tag com o novo nome. A primeira e a segunda imagem possuem o mesmo `IMAGE_ID`, pois ambas constituem a mesma imagem e possuem o mesmo conteúdo.

```
REPOSITORY              TAG                 IMAGE ID            CREATED             SIZE
<none>                  <none>              ef2306e03b35        4 days ago          2.36 GB
debian                  1.01                f0fd395fd312        4 days ago          247 MB
lidimayra/debian        1.01                f0fd395fd312        4 days ago          247 MB

```

O passo seguinte é fazer o _push_ da imagem para o Docker Hub. Para isso, é necessário realizar o login com o comando `docker login` passando as credenciais da conta criada no Docker hub (nome de usuário e senha).

```
$ docker login --username=lidimayra
Password: 
Login Succeeded
```

Após o login, é possível realizar o _push_ passando o nome do repositório e a tag.

```
$ docker push lidimayra/debian:1.01
The push refers to a repository [docker.io/lidimayra/debian]
c45c023c559d: Pushed 
37201a6295a2: Pushed 
007ab444b234: Mounted from library/postgres 
1.01: digest: sha256:61bc5efd7c75164a7aec4f2eef00a89134dd436604f683e4b7c16fdf18066af6 size: 948
```

A imagem é enviada para o Docker hub e o repositório pode ser acessado na plataforma.

## A tag `latest`
- O Docker utiliza a tag `latest` como padrão quando nenhuma tag é fornecida. Entretanto, além desse, a tag `latest` não possui nenhum outro significado.
- Muitos repositórios utilizam a tag `latest` para enfatizar a imagem mais recente, porém, isto é apenas uma convenção e não é encorajada.
- Imagens com a tag `latest` não serão atualizadas automaticamente quando o _push_ de uma nova versão for feito para o repositório.
- Quando se utiliza imagens Docker em produção, a tag `latest` deve ser ignorada.
- A maneira mais segura consiste em sempre versionar as tags.