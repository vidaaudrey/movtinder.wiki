[General guide for React Starter Kit](https://github.com/kriasoft/react-starter-kit/blob/master/docs/getting-started.md)
### Install  
* If "npm run lint" doesn't work, try to uninstall eslint and jscs globally.

### Deploy 
* As Heroku doesn't support Babel so well, we have to find another solution to deploy the server: 
     1. Push the 'build' folder to github 'gh-pages' branch use gulp-gh-pages package. Ref: gulpfile.js
     1. Setup heroku to automatically deploy from 'gh-pages' branch  
