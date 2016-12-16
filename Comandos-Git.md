## Download e Instalação

- Instalar no Linux:

        $ sudo apt install git

- Instalar no Windows: [Git for Windows](http://msysgit.github.com)

## Configuração Global

Esses comandos precisam ser executados **apenas uma vez**, logo após a instalação. Assim, o Git reconhecerá o autor dos commits:

    $ git config --global user.name “João Silva”
    $ git config --global user.email “jsilva@gmail.com”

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

