Welcome to the CELCOMBiller front-end wiki!

The wiki is only in Portuguese for now but a future version in English is planned.

Para ver o manual de instalação do CELCOMBiller aperte [aqui](https://docs.google.com/document/d/1mYQn89K7JwXHz5MfORVF36PgqTYvR4phQUfBoFc2ItM/edit?usp=sharing) 

Para ver o manual de uso do CELCOMBiller aperte [aqui](https://docs.google.com/document/d/1ENqupGNr4sEumT2YEv1U0FkJt7xOhkwbWucH3NoC0Qw/edit?usp=sharing)

Para ver o manual do desenvolvedor do CELCOMBiller aperte [aqui](https://docs.google.com/document/d/11D9Pk86Xuaq6gn2b5A1oAPM0pjXtoMgW12KDatlkIjw/edit?usp=sharing)

O front-end é escrito na linguagem de programação JavaScript, ele é utilizado para criar uma interface simples e de fácil uso para funcionalidades do bak-end. A aplicação foi criado em cima da stack MEANjs( MongoDB, ExpressJS, AngularJS, NodeJS ) , porém, já que as informações dos usuários ficam armazenadas no back-end, o sistema não irá usar o MongoDB. A interface do front-end esta sendo escrita utizando a os conceitos do Material design da Google atravez do framework Angular Material.

Para mudanças no código use a padronização do MEAN, que estão no arquivo .editorconfig do repositório,  e para mudanças nos arquivos dos modulos siga a estrutura (precissa de explicação melhor):

modulos
nome do modulo
cliente/
config/controller/css/img/etc..
agrupamento ( opcional)
arquivo

Para fazer modificações no front-end é necessário que você possua conhecimento em:

* [JavaScript](https://www.javascript.com)
* [AngularJS](https://angularjs.org/)
* [NodeJS](https://nodejs.org/en/)
* [MEANjs](http://meanjs.org/)
* [Angular Material](https://material.angularjs.org/)
* [Material design](https://material.google.com/#)
* HTTP



Alguma componentes do front-end usam outras bibliotecas, que são:

* [md-data-table](https://github.com/daniel-nagy/md-data-table)
* [ui-mask](https://github.com/angular-ui/ui-mask)
* [ui-validate](https://github.com/angular-ui/ui-validate)

As funcionalidade dessas componentes são:

* md-data-table:  Criar uma tabela dinâmica utilizando o material design
* ui-mask: cria mascara para campos de entrada
* ui-validate: faz a validação de alguns campos como, por exemplo, de email


Para adicionar novas componentes do front-end você deve usar o comando bower install nome_do_pacote --save, com isso todos os novos pacotes ficarão automaticamente registrados nas dependências do projeto ( bower.json ).

Além de instalar o pacote e salvar nas dependências é necessário informar para que sistema use este novo pacote, para isso você deve editar o arquivo config/default.js para apontar onde os novos arquivos .js e .css  e colocar a dependência no arquivo modules/core/client/app/config.js no vetor applicationModuleVendorDependencies.
