## Com Docker
Caso você queira simular exatamente o seu ambiente final enquanto devolve.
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
