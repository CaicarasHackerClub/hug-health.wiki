# GULP - Automatização de tarefas

## Instalar nodeJS e Grunt

```bash
$ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
$ sudo apt-get install -y build-essential
$ sudo apt install nodejs npm
$ sudo npm update -g npm
$ sudo npm install -g grunt-cli
```

## Instalar dependências e dar permissões

> Dentro da pasta raiz do projeto `hug-health`

```bash
$ npm install --save-dev
$ chmod a+x fixer.sh
```
# Uso

> Dentro da pasta raiz do projeto `hug-health`

* Visualizar erros de formatação

```bash
$ gulp front
$ gulp back
```

* Corrigir automaticamente alguns deles (no backend por enquanto)

```bash
$ ./fixer.sh
```

* Verificar erros novamente e corrigir manualmente os que não foram corrigidos no procedimentos prévio
