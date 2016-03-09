Steps to update the bridge hosted on gh-pages:

1. clone [demo-materialize](https://github.com/aurelia-ui-toolkits/demo-materialize)
2. delete ```src```, ```styles``` and ```images``` folders
3. copy ```src```, ```styles``` and ```images``` folders from bridge ```sample``` source directory
4. update the bridge: ```jspm install aurelia-materialize-bridge=github:aurelia-ui-toolkits/aurelia-materialize-bridge```
5. check if everything works: ```gulp watch```
6. check if everything works when bundles: ```gulp bundle``` then ```gulp watch```
7. deploy: ```gulp deploy```

If that last step doesn't work, try with git-bash.


