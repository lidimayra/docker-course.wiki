## Testes unitários
- Devem testar funcionalidades básicas do Docker app, sem depender de serviços externos
- Idealmente, devem rodar o mais rápido possível para que os desenvolvedores possam seguir o fluxo de trabalho sem necessidade de parar para esperar os resultados dos testes.
- Os Docker containers podem rodar em segundos e criar um ambiente limpo e isolado: uma ferramenta ideal para executar testes unitários.


Para a escrita dos testes, será utilizado um framework Python chamado [unittest](Escrita-e-execução-de-testes-unitários-dentro-de-containers). Os exemplos estão contidos na tag `v0.5` do [repositório](https://github.com/jleetutorial/dockerapp/tree/v0.5) utilizado nos exemplos anteriores.

app/test.py
```python
import unittest
import app

class TestDockerapp(unittest.TestCase):

    # O método setUp() é executado antes de cada test case e
    # inicializa uma versão de teste do Docker App
    def setUp(self):
        self.app = app.app.test_client()

    # Chama a URL '/' com um par de chave-valor e atribui à chave submit
    # o valor 'save'. Isto testa o comportamento do botão save no frontend.
    # Verifica que a aplicação recebe um status 200 e confere o par chave-valor
    # enviado.
    def test_save_value(self):
        response = self.app.post('/', data=dict(submit='save', key='2', cache_value='two'))
        assert response.status_code == 200
        assert b'2' in response.data
        assert b'two' in response.data

    # Também chama a URL '/' com um par chave-valor e atribui o valor 'save'
    # à chave submit, como no primeiro teste. Em seguida, a URL '/' é chamada
    # novamente com a mesma chave e submit recebe o valor 'load'.
    def test_load_value(self):
        self.app.post('/', data=dict(submit='save', key='2', cache_value='two'))
        response = self.app.post('/', data=dict(submit='load', key='2'))
        assert response.status_code == 200
        assert b'2' in response.data
        assert b'two' in response.data

if __name__=='__main__':
    unittest.main()
```

Este é um arquivo simples. Como rodar esta suite de testes em um container?

Rode os containers:
```
$ docker-compose up -d
Creating network "dockerapp_default" with the default driver
Creating dockerapp_dockerapp_1
Creating dockerapp_redis_1
```

## docker-compose run

O comando `run` permite rodar um comando em um serviço dentro de um container.

O comando padrão definido para este Docker app no Dockerfile é `python app.py`, que executa o app. Ao utilizar o comando `run` é possível sobrescrever este comando.

Ao passar `dockerapp python test.py` para o `docker-compose run`, o arquivo de testes é executado no serviço `dockerapp`.

```
$ docker-compose run dockerapp python test.py
..
----------------------------------------------------------------------
Ran 2 tests in 0.035s

OK
```

Neste caso, os testes foram incorporados à aplicação na imagem do _Docker app_. Desta forma, uma única imagem é utilizada para desenvolvimento, teste e produção. Isso permite checar facilmente os testes de imagens rodando em diferentes ambientes, o que eleva a confiabilidade dos testes.

Desvantagem desta abordagem: aumenta o tamanho da imagem. De forma geral, se os arquivos de testes não forem muito grandes, é recomendável incluir os testes na imagem em prol da simplicidade e confiabilidade.