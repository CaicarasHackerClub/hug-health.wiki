Guias de estilo são necessárias sempre que o projeto ou o time de desenvolvedores começam a crescer. Elas permitem dar consistência, coerência e legibilidade ao código. Se levamos em conta que, o trabalho de desenvolvimento implica passar grande parte do tempo lendo o próprio código ou o código dos colegas, um código escrito com um estilo padronizado facilita a leitura, a revisão e o _debugging_. Códigos com vários estilos diferentes e conflituantes são como Frankenstains. E monstros não são bonitos, ninguém gosta deles.

O código deve ser escrito, em primeiro lugar, para seres humanos. Máquinas não leem código, elas só querem saber de bits (0 e 1).

#### Indentação

Indentação é um dos elementos mais importantes na hora de estruturar o código. Ela ajuda o leitor a acompanhar a lógica implementada de forma mais natural, estabelecendo hierarquias entre blocos de código.

> Indentação de **4 espaços**.

    <html>
        <head>
            <title>Title</title>
        </head>
        <body>
            <div class="main"></div>
        </body>
    </html>        

#### Aspas

Devido que, PHP e JavaScript precisam manipular o código HTML e CSS, misturar o uso dos dois tipos de aspas pode gerar _bugs_ difíceis de serem detectados.

* **HTML e CSS**: aspas duplas.
* **PHP e Javascript**: aspas simples.

        <div class="container"></div>                            // HTML
        $('body').append('<div class="container"></div>');       // JavaScript
        echo '<div class="container">' . $var . '</div>';        // PHP 

A alternativa contrária também é válida, só que a maioria dos _plugins_ de autocompletado de IDEs e editores de código, por padrão usarão aspas duplas pros atributos das tags HTML. Isso implicaria ter que reconfigurar esses _plugins_. Mas, o importante é manter um estilo igual para o projeto todo.
 
#### Trailing whitespaces

_"Trailing whitespaces"_ são espaços deixados acidentalmente no final de uma linha de código. Eles atrapalham de diversas formas e toda guia de estilo insiste que eles devem ser eliminados antes de qualquer _commit_. Alguns exemplos:

* Ferramentas como o _diff_ do _Git_ -que serve para detectar modificações entre duas versões de um mesmo arquivo- podem detectar esses caracteres a mais como mudanças e dificultar a revisão do código.

* Esses caracteres a mais são bytes a mais ocupando espaço no HD e na memória.

* _Parsers_ e compiladores têm trabalho extra inecessário.

* Quando o desenvolvedor usa atalhos de teclado para atingir o final da linha, o cursor ficará alguns caracteres à direita do que era esperado.

Todo editor de código moderno tem alguma ferramenta ou _plugins_ que permitem eliminar _"trailing whitespaces"_ automaticamente:

* [Atom](https://atom.io/packages/whitespace)
* [Sublime Text](https://github.com/SublimeText/TrailingSpaces)
* [Notepad++](https://www.youtube.com/watch?v=TgySl7VLCUQ)

#### Margem direito

Nem toda tela tem a mesma definição, como tampouco todo editor de texto ou serviço _cloud_. Definir um limite na largura padrão das linhas permite que todo mundo possa visualizar rapidamente o código. Tradicionalmente esse limite tem sido fixado em 80 colunas que é o padrão para um terminal de linha de comandos tipo Unix.

> A largura das linhas, dentro do possível, não deveria ultrapassar os **80 caracteres**.

#### Espaçamento

Ainda que seja mais econômico na hora de se escrever e ocupe menos espaço na tela do computador, linhas como a que segue não facilitam a leitura, sobre tudo para quem não a escreveu:

    $ins='INSERT INTO access(userId,ip) VALUES('.$_SESSION['userId'].',"'.$_SERVER['REMOTE_ADDR'].'");';

Sempre é preferível:

    $ins = 'INSERT INTO access(userId, ip) VALUES('
        . $_SESSION['usuarioId'] . ', "'
        . $_SERVER['REMOTE_ADDR'] . '");';

O espaçamento e a indentação facilitam a leitura, a revisão, a detecção de erros e a correta interpretação do código.

#### Identificadores

Identificadores são nomes de variáveis, constantes, classes, objetos, métodos e atributos. É importante atribuir nomes significativos aos identificadores, quem não escreveu o código deve poder interpretar o que esse valor significa.

* Constantes: _upercase_ e _underline_ para separar palavras.

        MAX, COUNT5, PASSW_ROOT

* Variáveis, objetos, métodos e atributos: _camelcase_ começando com minúsculas.

        primeiroNome, numAgencia, maxValorPermitido

* Classes: _camelcase_ começando com maiúsculas.

        Pessoa, ProfSaude, ProcPrimeirosAuxilios

#### Validação

Existem _plugins_, ferramentas de linha de comandos e serviços online que ajudam a validar o código. Alguns serviços online que podem ser usados. É boa prática validar o código antes de fazer um _commit_, isso ajuda a detectar _bugs_ desapercebidos e diminui a chance do _pull request_ ser rejeitado:

- **HTML**: [HTML Formatter](http://www.cleancss.com/html-beautify/)
- **CSS**: [CSS Beautifier](http://www.cleancss.com/css-beautify/)
- **JavaScript** (sintaxe): [jshint](http://jshint.com/)
- **JavaScript** (formato): [jsbeautifier](http://jsbeautifier.org/)
- **PHP**: [PHP Syntax Check](https://www.piliapp.com/php-syntax-check/)

