# 목적
* 이 문서는 [react](https://facebook.github.io/react/), [webpack](https://webpack.github.io/), [babel](https://babeljs.io/)를 이용하여 Web App 개발환경 구성하는 방법을 설명합니다.
* 여기에서 설명하는 내용은 개발환경을 구성하기위해 검색한 내용을 정리한 내용입니다.
* 자세한 설명은 아래 참고 사이트의 문서를 읽어보세요.

# 작성자
* 김종철(infoscis@naver.com)

# 선행 작업
### Node js 설치
* [nodejs.org](https://nodejs.org/en/)에서 최신 Node js를 다운 받아 설치 합니다.

### git 설치 (필요한 경우)
* [git-scm](https://git-scm.com/downloads)에서 최신 `git`을 다운 받아 설치 합니다.
* `git` 사용법은 인터넷에 많이 설명되어 있으니 검색엔진에서 찾아 보도록 합니다.
* 자주 사용하는 `git` 명려어는 [여기](https://github.com/infoscis/Wiki/wiki/%EC%9E%90%EC%A3%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-Git-%EB%AA%85%EB%A0%B9%EC%96%B4)를 참고 하세요.

### [webpack](https://webpack.github.io/) 설치

  ```shell
  npm install -g webpack webpack-dev-server
  ```

* webpack에 대한 설명은 [여기](http://webframeworks.kr/tutorials/react/react-development-and-distribution/)에 잘 설명되어 있으니 참고합니다.


# 개발 환경 구성 하기

### 프로젝트 폴더를 생성.

  ```shell
  mkdir myWebApp
  cd myWebApp
  ```

### 프로젝트 초기화.

  ```shell
  npm init
  ```
위 명령어를 실행하면 아래와 같은 기본 정보를 물어보는데 필요한 정보를 입력하거나 Enter를 이용하여 다음으로 넘어가면 됩니다.

  ```shell
  D:\myWebApp>npm init
  This utility will walk you through creating a package.json file.
  It only covers the most common items, and tries to guess sensible defaults.

  See `npm help json` for definitive documentation on these fields
  and exactly what they do.

  Use `npm install <pkg> --save` afterwards to install a package and
  save it as a dependency in the package.json file.

  Press ^C at any time to quit.
  name: (myWebApp) my-web-app
  version: (1.0.0) 0.0.1
  description: 나의 웹 페이지 만들기
  entry point: (index.js)
  test command:
  git repository:
  keywords: react, webpack, babel
  author: infoscis@naver.com
  license: (ISC)
  About to write to D:\myWebApp\package.json:

  {
    "name": "my-web-app",
    "version": "0.0.1",
    "description": "나의 웹 페이지 만들기 ",
    "main": "index.js",
    "scripts": {
      "test": "echo \"Error: no test specified\" && exit 1"
    },
    "keywords": [
      "react",
      "webpack",
      "babel"
    ],
    "author": "infoscis@naver.com",
    "license": "ISC"
  }
  
  Is this ok? (yes) yes

  ```

생성된 package.json 파일의 **scripts** 부분을 아래와 같이 바꿔서 나중에 npm으로 개발웹 서버를 실행시킬수 있도록 합니다.

```javascript
...
"scripts": {
    "dev-server": "webpack-dev-server" 
  }
...
```

### [react](https://facebook.github.io/react/) 설치

  ```shell
  npm install --save-dev react react-dom
  ```

나중에 설치할 `webpack`을 이용하면 작성한 모든 `Javascript` 파일이 `bundel.js`로 묶이기 때문에 --save-dev 옵션을 이용하여 개발용으로 설치하면 됩니다.

### [Bootstrap](http://getbootstrap.com/)

### 설치

  ```shell
  npm install --save bootstrap react-bootstrap
  ```

### SCSS
  ```shell
  npm install --save-dev sass-loader css-loader style-loader node-sass
  ```

### [babel](https://babeljs.io/)

#### 설치
  ```shell
  npm install --save-dev babel-core babel-loader babel-cli babel-preset-react babel-preset-es2015 babel-preset-stage-0 babel-polyfill babel-preset-env file-loader url-loader babel-preset-react-hmre
  ```
#### 설정

프로젝트 폴더에 `.babelrc`파일을 생성하고 아래와 같이 `presets` 값을 넣어줍니다.

**.babelrc**
```javascript
{
  "presets": ["env", "react", "es2015", "stage-0"],
  "env": {
    "development": {
      "presets": ["react-hmre"]
    }
  }
}
```

`babel`에 대한 자세한 설명은 [여기](https://nodejs.github.io/nodejs-ko/articles/2015/05/11/story-about-js-and-babel/)를 참고하세요.

### [webpack](https://webpack.github.io/)

#### 설치
  ```shell
  npm install --save-dev react-hot-loader webpack webpack-dev-server webpack-dev-middleware webpack-hot-middleware
  ```

#### 설정
프로젝트 폴더에 `webpack` 설정파일 `webpack.config.js` 을 생성하고 아래의 내용을 입력 합니다.

**webpack.config.js**

```javascript
var webpack = require('webpack'); 
var path = require('path');
module.exports = { 
  entry: [
    'webpack-hot-middleware/client',
    './src/index.js'
  ],
  output: { 
    path: __dirname + '/public/', 
    filename: 'bundle.js' 
  }, 
  devServer: { 
    hot: true,
    inline: true,
    port: 4000,
    contentBase: __dirname + '/public/',
  }, 
  module: { 
      loaders: [
        {
          test: /\.js$/,
          loaders: ['react-hot-loader', 'babel-loader'],
          include: path.join(__dirname, 'src')
        },
        {
          test: /\.less$/,
          loader: 'style-loader!css-loader!less-loader'  // use ! to chain loaders
        },
        {
          test: /\.css$/, 
          loader: 'style-loader!css-loader'
        },
        {
          test: /\.scss$/, 
          loader: 'style-loader!css-loader!sass-loader'
        },
        {
          test: /\.(png|jpg)$/, 
          loader: 'url-loader?limit=8192' // inline base64 URLs for <=8k images, direct URLs for the rest
        } 
      ]
  }, 
  plugins: [ new webpack.HotModuleReplacementPlugin() ] 
}
```


### simple react app 만들기

* 프로젝트 폴더에 **public**, **src**폴더를 생성합니다.
* **webpack.config.js**에서 개발 서버가 바라볼 기본 폴더가 public입니다.
* **public** 폴더에 **index.html**파일을 아래와 같이 생성합니다.

**public/index.html**
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>React App with Babel + webpack</title>
  </head>
  <body>
    <div id="contents"></div>
    <script src="bundle.js"></script>
  </body> 
</html>
```

* **src** 폴더에 **components**폴더를 생성합니다.
* **src/components**에 `Contents.react.js`파일을 생성하고 아래의 내용을 입력합니다.

**src/components/Contents.react.js**

```javascript
import React from 'react';
class Contents extends React.Component {
  render() {
    return ( <h1>React + Webpack + Babel First Apps</h1> );
  } 
}

export default Contents;
```


### 개발 서버 실행하기

프로젝트 폴더에서 `npm run dev-server`를 입력하고 실행하면 아래와 같은 로그가 콘솔에 보여집니다.

```shell
D:\myWebApp>npm run dev-server

> my-web-app@0.0.1 dev-server D:\myWebApp
> webpack-dev-server

Project is running at http://localhost:4000/
webpack output is served from /
Content not from webpack is served from D:\myWebApp/public/
Hash: 05f97628c29e2c85bdfc
Version: webpack 2.2.1
Time: 3453ms
    Asset     Size  Chunks                    Chunk Names
bundle.js  1.08 MB       0  [emitted]  [big]  main
chunk    {0} bundle.js (main) 1.02 MB [entry] [rendered]
   [27] ./~/react/react.js 56 bytes {0} [built]
   [40] ./~/react-dom/lib/ReactMount.js 25.5 kB {0} [built]
  [101] ./~/react-hot-loader/makeExportsHot.js 1.73 kB {0} [built]
  [118] (webpack)/hot/emitter.js 77 bytes {0} [built]
  [119] ./src/index.js 1.88 kB {0} [built]
  [120] (webpack)-dev-server/client?http://localhost:4000 5.28 kB {0} [built]
  [121] (webpack)/hot/dev-server.js 1.57 kB {0} [built]
  [149] ./~/react-dom/index.js 59 bytes {0} [built]
  [229] ./src/components/Contents.react.js 3.61 kB {0} [built]
  [269] ./~/strip-ansi/index.js 161 bytes {0} [built]
  [271] ./~/url/url.js 23.3 kB {0} [built]
  [273] (webpack)-dev-server/client/overlay.js 3.6 kB {0} [built]
  [274] (webpack)-dev-server/client/socket.js 856 bytes {0} [built]
  [276] (webpack)/hot/log-apply-result.js 1.02 kB {0} [built]
  [277] multi (webpack)-dev-server/client?http://localhost:4000 webpack/hot/dev-server ./src/index.js 52 bytes {0} [built]
     + 263 hidden modules
webpack: Compiled successfully.
```

### 결과 확인
사용하는 브라우저를 이용하여 `http://localhost:4000`에 접속하면 결과를 확인할 수 있습니다.


# 참고 사이트
* http://ahribori.tistory.com/19
* http://gracefulife.xyz/220580777345
* https://velopert.com/814
* http://webframeworks.kr/tutorials/react/react-development-and-distribution/
* https://nodejs.github.io/nodejs-ko/articles/2015/05/11/story-about-js-and-babel/