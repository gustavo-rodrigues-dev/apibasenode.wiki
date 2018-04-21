## Arquitetura
![](https://gustavobeavis.github.io/apibasenode/img/arquitetura.png) 

A estrutra está dividia em três grupos, sendo a primeira a de proxy reverso, responsável por acessar diferentes instâncias da API, as APIs por sua vez acessam o mesmo banco.

Em grandes linhas, você sempre terá um proxy reverso que delegará a alguma instância de API para processar a requisição, a aplicação por sua vez acessará o banco de dados.

No Docker-compose e na configuração do NGINX deixei inicialmente uma instancia de API habilitada, de modo que você possa desenvolver e testar uma situação real passando ponto a ponto do proxy ao banco, mas em um ambiente de produção recomendo usar mais de uma instância e configure também, ou ainda, use Kubernets o Swarn para gerênciar seu workflow e fazer o scaling de acordo com a sua necessidade.

## Iniciando sua aplicação

![](https://gustavobeavis.github.io/apibasenode/img/docker-compose.png)

```bash
docker-compose up
```

### Acessando o banco de dados

#### PGADIMN
https://www.pgadmin.org/

#### Dados de conexão
- User: pguser
- Password: pguser
- Db: db
- Host: 127.0.0.1
- Port: 5432

### Desenvolvimento
No Dockerfile existem diferentes opções de execução, a Default é usando PM2 com o modo watch habilitado, de modo que todo ajuste na pasta src forçará o reload da aplicação. Além disso a aplicação por padrão está em modo debug na porta 9229, permitindo assim o debug.

#### Aplicação
Para teste local basta acessar:
- http://localhost:3000 (SEM PROXY REVERSO)
- http://localhost:8080 (COM PROXY REVERSO NGINX)

#### Fazendo as requisições
[Postman](https://github.com/gustavobeavis/apibasenode/wiki/POSTMAN)
