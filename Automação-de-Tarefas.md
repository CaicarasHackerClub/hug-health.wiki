# GULP

## Instalar nodeJS e Gulp

```bash
$ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
$ sudo apt-get install -y build-essential
$ sudo apt install nodejs
$ sudo npm update -g npm
$ sudo npm install -g gulp-cli
```

## Instalar dependências e dar permissões

> Dentro da pasta raiz do projeto `hug-health`

```bash
$ sudo apt install php-pear
$ sudo pear install PHP_CodeSniffer
$ npm install --save-dev
$ chmod a+x fixer.sh
```
## Uso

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

# EditorConfig

* Instalar o plugin adequado para o editor de texto preferido:

[EditorConfig](http://editorconfig.org/)
