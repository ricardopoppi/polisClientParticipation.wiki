Procedimento tentado pra deploy dos módulos polisClientParticipation e polisClientAdmin

1) instalar as duas versões do node  
$ nvm install 0.12.7  
$ nvm install 6.2.0  

2) instalar o bower global  
$ npm install -g bower  

3) para o módulo polisClientParticipation  
$ nvm use 0.12.7 (chaveia a versão do node pra certa desse módulo)  
$ npm install (deu uns problemas de dependencia pq meu ubuntu server não tinha o pacote do python instalado, mas qdo instalei rolou)  
$ bower install  
$ gulp

Erro obtido

___events.js:85___
  ___throw er; // Unhandled 'error' event___
  ___^___
___Error: listen EADDRINUSE___
  ___at exports._errnoException (util.js:746:11)___
  ___at Server._listen2 (net.js:1156:14)___
  ___at listen (net.js:1182:10)___
  ___at Server.listen (net.js:1267:5)___
  ___at Function.app.listen (/home/cidade/polis/polisClientParticipation/node_modules/express/lib/application.js:536:24)___
  ___at Gulp.<anonymous> (/home/cidade/polis/polisClientParticipation/gulpfile.js:158:7)___
  ___at module.exports (/home/cidade/polis/polisClientParticipation/node_modules/gulp/node_modules/orchestrator/lib/runTask.js:34:7)___
  ___at Gulp.Orchestrator._runTask (/home/cidade/polis/polisClientParticipation/node_modules/gulp/node_modules/orchestrator/index.js:273:3)___
  ___at Gulp.Orchestrator._runStep (/home/cidade/polis/polisClientParticipation/node_modules/gulp/node_modules/orchestrator/index.js:214:10)___
  ___at /home/cidade/polis/polisClientParticipation/node_modules/gulp/node_modules/orchestrator/index.js:279:18___

Depois ele gera o arquivo executável "x"

Qdo executado:

___events.js:85___
  ___throw er; // Unhandled 'error' event___
  ___^___
___Error: module "../eventbus" not found from "/home/cidade/polis/polisClientParticipation/js/util/net.js"___
  ___at notFound (/home/cidade/polis/polisClientParticipation/node_modules/gulp-browserify/node_modules/browserify/index.js:803:15)___
  ___at /home/cidade/polis/polisClientParticipation/node_modules/gulp-browserify/node_modules/browserify/index.js:754:23___
  ___at /home/cidade/polis/polisClientParticipation/node_modules/gulp-browserify/node_modules/browserify/node_modules/browser-resolve/index.js:185:24___
  ___at /home/cidade/polis/polisClientParticipation/node_modules/gulp-browserify/node_modules/browserify/node_modules/resolve/lib/async.js:36:22___
  ___at load (/home/cidade/polis/polisClientParticipation/node_modules/gulp-browserify/node_modules/browserify/node_modules/resolve/lib/async.js:54:43)___
  ___at /home/cidade/polis/polisClientParticipation/node_modules/gulp-browserify/node_modules/browserify/node_modules/resolve/lib/async.js:60:22___
  ___at /home/cidade/polis/polisClientParticipation/node_modules/gulp-browserify/node_modules/browserify/node_modules/resolve/lib/async.js:16:47___
  ___at FSReqWrap.oncomplete (fs.js:95:15)___

Tentativas de debug, comentar 2 blocos e remover o "connect" da task "watchForDev" no arquivo gulpfile.js

___=====___  
___function notifySlackOfDeployment(env) {___  
___}___  
___=====___  
___function deploy(params) {___  
___}___  
___=====___  
___ele era gulp.task("watchForDev", [connect], function() {___  
___VIRA___  
___gulp.task("watchForDev", [], function() {___  
___=====___  

    
4) Para o módulo polisClientAdmin  
$ nvm use 6.2.0 (pra chavear a versão do node)  
$ npm install  
$ ./x (o executavel)  

Ele executa e fica escutando na porta 5002 do localhost. Mas não responde nenhum conteúdo.  

### polisServer

consegui rodar razoavelmente o módulo server com algumas modificações no código-fonte, subi as mudanças no branch deploy aqui no nosso repositório, enviei de volta as mudanças pro upstream.

iniciei uma documentação básica para o deploy também https://github.com/cidadedemocratica/polisServer/blob/deploy/INSTALL.md

### polisClientAdmin

fiz o mesmo para este módulo (criei um branch deploy) e consegui executar ele acessando o polisServer instalado num outro servidor (criei uma máquina virtual para cada um).

rodei com essas mudanças aqui: https://github.com/cidadedemocratica/polisClientAdmin/commit/eab1fb3a1f703f98b462daff98b1caf1fdcfc128

mas ao acessar via navegador http://localhost:5002 dá tela branca, algumas mensagens de erro javascript mas nada muito útil...