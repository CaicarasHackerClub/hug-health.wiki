**Advertência!** Isso aqui não pretende ser um tutorial de Git e GitHub. É apenas um ajuda memória.

Existe muita [informação online](https://www.google.com.br/search?client=ubuntu&channel=fs&q=git&ie=utf-8&oe=utf-8&gfe_rd=cr&ei=jAFUWNayAoWq8wfE_bgQ#newwindow=1&channel=fs&q=tutorial+git+para+iniciantes) para aprofundar no estudo do Git.

Recomendamos esse [tutorial para iniciantes](https://www.youtube.com/playlist?list=PLInBAd9OZCzzHBJjLFZzRl6DgUmOeG3H0) no Youtube. 

Se vai experimentar com o Git, parabéns! Crie um repositório de teste, **não faça no repositório do projeto!**

## Temário

[Download e Instalação](https://github.com/CaicarasHackerClub/etec-ptcc/wiki/Comandos-Git#download-e-instalação)

[Configuração Global](https://github.com/CaicarasHackerClub/etec-ptcc/wiki/Comandos-Git#configuração-global)

[Conceitos Básicos](https://github.com/CaicarasHackerClub/etec-ptcc/wiki/Comandos-Git#conceitos)

[Preparando o repositório local](https://github.com/CaicarasHackerClub/etec-ptcc/wiki/Comandos-Git#preparando-o-repositório-local)

[Workflow](https://github.com/CaicarasHackerClub/etec-ptcc/wiki/Comandos-Git#workflow)

[Informações úteis](https://github.com/CaicarasHackerClub/etec-ptcc/wiki/Comandos-Git#informações-úteis)

## Download e Instalação

- Instalar no Linux:

        $ sudo apt install git

- Instalar no Windows: [Git for Windows](http://msysgit.github.com) (se vira, mano)

## Configuração Global

Esses comandos precisam ser executados **apenas uma vez**, logo após a instalação. Assim, o Git reconhecerá o autor dos commits e formatará a informação de forma colorida e mais fácil de ler:

    $ git config --global user.name “João Silva”
    $ git config --global user.email “jsilva@gmail.com”
    $ git config color.ui true
    $ git config format.pretty oneline

## Conceitos

**Upstream**: O repositório online principal (e único) do [projeto no GitHub](https://github.com/CaicarasHackerClub/etec-ptcc).

**Fork**: O repositório online pessoal (tantos quanto participantes tem o projeto). É uma cópia do **Upstream**. O Git identifica ele como **Origin**.

**Repositório local**: O repositório **offline**, no computador pessoal de cada participante onde o código é editado. Ele é uma cópia do **Fork**, mas também pode ser sincronizado com o **Upstream**.

**Pull request**: O ato de solicitar a integração do meu código no repositório central **Upstream**. O pull request pode ser aceito ou rejeitado pelo administrador.

**Diretório de trabalho**: O diretório onde estão os arquivos do repositório local.

**Stage**: Tipo uma sala de espera para arquivos que serão commitados.

**Commit**: O estado do projeto em um determinado momento salvo no banco de dados do Git.

## Preparando o repositório local

Uma vez feito o *fork* do [projeto](https://github.com/CaicarasHackerClub/etec-ptcc), precisamos clonar localmente para poder trabalhar nele:

    $ git clone git@github.com:aqui-vai-o-seu-usuario/etec-ptcc.git

Será criado automaticamente um diretório contendo todos os arquivos do repositório. Entramos nele:

    $ cd etec-ptcc

Agora configuramos Git para ele poder trazer as modificações feitas no *Upstream*:

    $ git remote add upstream git@github.com:CaicarasHackerClub/etec-ptcc.git

Verificamos se *Origin* e *Upstream* tem sido configurados corretamente:

    $ git remote -v

Pronto, o nosso repositório local está preparado para começar a colaborar no projeto. Se configurados corretamente, *Origin* tem o nosso nome de usuário e *Upstream* o da organização (CaicarasHackerClub).

## Workflow

O fluxo de trabalho (workflow) é o seguinte:

- Atualizar o repositório local com as modificações feitas no Upstream.
- Fazer modificações no repositório local.
- Fazer o upload pro seu Fork.
- Solicitar um pull request.
- Repetir.

#### Atualizar do Upstream

    $ git fetch upstream
    $ git rebase upstream/master

#### Modificações locais

    Escrever código...
    $ git add arquivo1 arquivo2 ...
    $ git commit
    Escrever código e repetir...

#### Upload pro fork

    $ git push origin master

#### Pull requests

Os pull requests não são feitos localmente. No seu fork do GitHub, você encontará um botão para isso: "New pull request".

## Informações úteis

Em qualquer momento podemos visualizar o estado do nosso repositório:

    $ git status

Também podemos conhecer o histórico de commits realizados:

    $ git log

Ou as modificações feitas desde o último stage:

    $ git diff