## Instalação
Para Instalar todas as dependências do projeto

```bash
npm install
```

## Database

### Migrations
Para rodar todas as migrations

```bash
npm run db:migrate
```
### Rollback Migrations
Para rodar o Rollback de todas as migrations

```bash
npm run db:migrate:destroy
```

### Seeders
Para rodar todos os seeders

```bash
npm run db:seeder
```

### Rollback Seeders
Para rodar o rollback detodos os seeders

```bash
npm run db:seeder:destroy
```

## Build
Para gerar a versão que será executada pela aplicação.

```bash
npm run build
```

![](https://gustavobeavis.github.io/apibasenode/img/cliBuild.png)

## Testes

### Teste de integração e unitário
Para execução de testes unitários e funcionais

```bash
npm test
```

![](https://gustavobeavis.github.io/apibasenode/img/cliTest.png)

### Analise de cobertura de testes
Para verificar a cobertura de teste

#### cli

```bash
npm run cover
```

![](https://gustavobeavis.github.io/apibasenode/img/coverBash.png)

#### web

```bash
npm run coverserver
```

![](https://gustavobeavis.github.io/apibasenode/img/coverTestServer.png)

### lint
Para verificar se o código está dentro do padrão standard js

```bash
npm run lint
```

![](https://gustavobeavis.github.io/apibasenode/img/cliLint.png)

Para verificar e corrigir automaticamente para o padrão standard js, caso não corrija ele aponta onde deve ajustar

```bash
npm run lint:fix
```

![](https://gustavobeavis.github.io/apibasenode/img/cliLintFix.png)

## Execução

### sincrono
Usoado para startar a aplicação sem observar as mudanças em tempo real.

```bash
npm start
```

### assincrono
Usado durante o desenvolvimento para enxergar em tempo real as mudanças sem restartar.

```bash
npm run start:dev
```

### modo debug
Caso queira depurar enquanto desenvolve

```bash
npm run debug
```

Caso você use [VSCode](https://code.visualstudio.com/docs/editor/debugging) você pode usar a configuração abaixo e depurar em tempo de execução.

[.vscode/launch.json](https://gist.github.com/gustavobeavis/c608dd0373776d4e4f25bbcb1f2a22de)
```json
{
    "version": "0.2.0",
    "configurations": [
      {
      "type": "node",
      "request": "launch",
      "name": "Launch via NPM",
      "runtimeExecutable": "npm",
      "runtimeArgs": [
        "run",
        "debug"
      ],
      "port": 9229
    }
  ]
}
```

## Documentação

### Criar

```bash
npm run apidoc
```
### Visualizar

```bash
npm run apidoc:server
```

![](https://gustavobeavis.github.io/apibasenode/img/docsServer.png)