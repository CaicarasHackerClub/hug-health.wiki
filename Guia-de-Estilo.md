Antes de realizar qualquer pull request pro repositório central (Upstream) o código deverá ser validado para sua padronização. Se não houver bons motivo para não fazê-lo, pull requests não validados serão automaticamente rejeitados. 

Para validação serão usados os seguintes serviços online:

- **HTML**: [HTML Formatter](http://www.cleancss.com/html-beautify/)
- **CSS**: [CSS Beautifier](http://www.cleancss.com/css-beautify/)
- **JavaScript** (sintaxe): [jshint](http://jshint.com/)
- **JavaScript** (formato): [jsbeautifier](http://jsbeautifier.org/)
- **PHP**: [PHP Syntax Check](https://www.piliapp.com/php-syntax-check/)

#### Indentação

#### Aspas

#### Trailing whitespaces

*"Trailing whitespaces"* são espaços deixados acidentalmente no final de uma linha de código. Eles atrapalham de diversas formas e toda guia de estilo insiste que eles devem ser eliminados antes de qualquer commit. Alguns exemplos:

* Ferramentas como *diff* -que serve para detectar modificações entre duas versões de um mesmo arquivo- podem detectar esses caracteres a mais como mudanças e dificultar a revisão do código.

* Esses caracteres a mais são bytes a mais ocupando espaço no HD e na memória.

* Parsers e compiladores têm trabalho extra inecessário.

* Quando o desenvolvedor usa atalhos de teclado para atingir o final da linha, o curso ficará alguns caracteres à direita do que era esperado.

Todo editor de código moderno tem alguma ferramenta ou plugins que permitem eliminar "trailing whitespaces" automaticamente:

* [Atom](https://atom.io/packages/whitespace)
* [Sublime Text](https://github.com/SublimeText/TrailingSpaces)
* [Notepad++](https://www.youtube.com/watch?v=TgySl7VLCUQ)

#### Margem direito

#### Espaçamento

#### Identificadores


