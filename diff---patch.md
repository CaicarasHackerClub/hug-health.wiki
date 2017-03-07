Um *workflow* (fluxo de trabalho) simplificado, alternativo ao uso do **Git**, seria o uso dos comandos **diff** e **patch**.

- **diff** compara arquivos linha por linha e cria um arquivo com as mudanças
- **patch** aplica as mudanças no arquivo original

Vamos imaginar que o nosso projeto inclui um arquivo `index.html`. O arquivo original está alojado no repositório público do projeto no **GitHub**.

Para um dos colaboradores do projeto fazer uma contribuição nesse código, ele precisa:

- Fazer [download do projeto](https://github.com/CaicarasHackerClub/etec-ubatuba-ptcc/archive/master.zip);
- Descompactar o arquivo `.zip`:

```bash
$ unzip nome_do_arquivo.zip
```

- Criar uma cópia do aquivo a ser editado:

```bash
$ cp index.html index_cp.html
```

- Editar as mudanças
- Criar o **patch**:

```bash
$ diff -u index.html index_cp.html > index.patch
```

- Enviar por email o patch para o gestor do projeto

Pela sua parte, o gestor vai analisar as mudanças realizadas e integrá-las no arquivo original:

```bash
$ patch < index.patch
```

