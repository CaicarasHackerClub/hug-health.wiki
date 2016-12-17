Guias de estilo são necessárias sempre que o projeto ou o time de desenvolvedores começam a crescer. Elas permitem dar consistência, coerência e legibilidade ao código. Se levamos em conta que, o trabalho de desenvolvimento implica passar grande parte do tempo lendo o próprio código ou o código dos colegas, um código escrito com um estilo padronizado facilita a leitura, a revisão e o _debugging_. Códigos com vários estilos diferentes e conflictuantes são como Frankenstains. E monstros não são bonitos, ninguém gosta deles.

#### Validação

Antes de realizar qualquer _pull request_ pro repositório central (_Upstream_) o código deverá ser validado para sua padronização. Se não houver bons motivo para não fazê-lo, _pull requests_ não validados serão automaticamente rejeitados. 

Para validação serão usados os seguintes serviços online:

- **HTML**: [HTML Formatter](http://www.cleancss.com/html-beautify/)
- **CSS**: [CSS Beautifier](http://www.cleancss.com/css-beautify/)
- **JavaScript** (sintaxe): [jshint](http://jshint.com/)
- **JavaScript** (formato): [jsbeautifier](http://jsbeautifier.org/)
- **PHP**: [PHP Syntax Check](https://www.piliapp.com/php-syntax-check/)

#### Indentação

> Indentação de **4 espaços**.

#### Aspas

* **HTML e CSS**: aspas duplas.
* **PHP e Javascript**: aspas simples.

        <div class="container"></div>                            // HTML
        $('body').append('<div class="container"></div>');       // JavaScript
        echo '<div class="container">'. $var . '</div>';         // PHP
 
#### Trailing whitespaces

*"Trailing whitespaces"* são espaços deixados acidentalmente no final de uma linha de código. Eles atrapalham de diversas formas e toda guia de estilo insiste que eles devem ser eliminados antes de qualquer commit. Alguns exemplos:

* Ferramentas como *diff* -que serve para detectar modificações entre duas versões de um mesmo arquivo- podem detectar esses caracteres a mais como mudanças e dificultar a revisão do código.

* Esses caracteres a mais são bytes a mais ocupando espaço no HD e na memória.

* Parsers e compiladores têm trabalho extra inecessário.

* Quando o desenvolvedor usa atalhos de teclado para atingir o final da linha, o curso ficará alguns caracteres à direita do que era esperado.

Todo editor de código moderno tem alguma ferramenta ou _plugins_ que permitem eliminar _"trailing whitespaces"_ automaticamente:

* [Atom](https://atom.io/packages/whitespace)
* [Sublime Text](https://github.com/SublimeText/TrailingSpaces)
* [Notepad++](https://www.youtube.com/watch?v=TgySl7VLCUQ)

#### Margem direito

> A largura das linhas, dentro do possível, não deveria ultrapassar os **80 caracteres**.

Nem toda tela tem a mesma definição, como tampouco todo editor de texto ou serviço _cloud_. Definir um limite na largura padrão das linhas permite que todo mundo possa visualizar rapidamente o código. Tradicionalmente esse limite tem sido fixado em 80 linhas que é o padrão para um terminal de linha de comandos tipo Unix.

#### Espaçamento

#### Identificadores

Identificadores são nomes de variáveis, constantes, classes, objetos, métodos e atributos. É importante atribuir nomes significativos aos identificadores, quem não escreveu o código deve poder interpretar o que esse valor significa.

* Constantes: _upercase_ e _underline_ para separar palavras.

        MAX, COUNT5, PASSW_ROOT

* Variáveis, objetos, métodos e atributos: _camelcase_ começando com minúsculas.

        primeiroNome, numAgencia, maxValorPermitido

* Classes: _camelcase_ começando com maiúsculas.

        Pessoa, ProfSaude, ProcPrimeirosAuxilios


