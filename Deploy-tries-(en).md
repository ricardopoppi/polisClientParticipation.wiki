Procedure tried to deploy locally polisClientParticipation and polisClientAdmin modules

1) install both node.js versions  
$ nvm install 0.12.7  
$ nvm install 6.2.0  

2) bower global installation  
$ npm install -g bower  

3) for polisClientParticipation module  
$ nvm use 0.12.7 (switch node version to one used by this module)
$ npm install (make sure you have python installed)  
$ bower install  
$ gulp

Error message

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

After that, error message when executing the "x" file:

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

Debug tries: commenting two blocks and removing "connect" from "watchForDev" task on gulpfile.js file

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

    
4) For polisClientAdmin module  
$ nvm use 6.2.0 (to switch node version)  
$ npm install  
$ ./x (the executable)  
  
It executes and stays listening on 5002 localhost port. But no content is showed on http.

### polisServer

I could run the server module with some modifications on source code, pulled modifications on deploy branch and sended it back to upstream.

Started a basic deploy documentation either https://github.com/cidadedemocratica/polisServer/blob/deploy/INSTALL.md

### polisClientAdmin

Did the same to this module (created a deploy branch) and could execute it accessing the polisServer installed on another server (created a VM for each one).

I ran with this changes here:: https://github.com/cidadedemocratica/polisClientAdmin/commit/eab1fb3a1f703f98b462daff98b1caf1fdcfc128

But got blank screen  and some not useful js error msgs when accessing with browser http://localhost:5002