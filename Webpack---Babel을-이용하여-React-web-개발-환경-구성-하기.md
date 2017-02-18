# 아직 작성중

***

# 목적
* 이 문서는 [react](https://facebook.github.io/react/)를 이용하여 개발환경 구성하는 방법을 설명합니다.
* 여기에서 설명하는 내용은 개발환경을 구성하기위해 검색한 내용을 정리한 내용입니다.
* 자세한 설명은 아래 참고 사이트의 문서를 읽어보세요.

# 작성자
* 김종철(infoscis@naver.com)

# 선행 작업
## Node js 설치
* [node](https://nodejs.org/en/)에서 최신 Node js를 다운 받아 설치 합니다.

## `git` 설치 (필요한 경우)
* [git-scm](https://git-scm.com/downloads)에서 최신 `git`을 다운 받아 설치 합니다.
* `git` 사용법은 인터넷에 많이 설명되어 있으니 검색엔진에서 찾아 보도록 합니다.
* 자주 사용하는 `git` 명려어는 [여기](https://github.com/infoscis/Wiki/wiki/%EC%9E%90%EC%A3%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-Git-%EB%AA%85%EB%A0%B9%EC%96%B4)를 참고 하세요.

## [webpack](https://webpack.github.io/) 설치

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

### [react](https://facebook.github.io/react/) 설치

  ```shell
  npm install --save-dev react react-dom
  ```

`webpack`을 이용하면 작성한 모든 `Javascript` 파일이 `bundel.js`로 묶이기 때문에 --save-dev 옵션을 이용하여 개발용으로 설치하면 됩니다.


### [babel](https://babeljs.io/) 설치
  ```shell
  npm install --save-dev babel-cli babel-preset-react babel-polyfill babel-preset-env
  ```

`babe`에 대한 자세한 설명은 [여기](https://nodejs.github.io/nodejs-ko/articles/2015/05/11/story-about-js-and-babel/)를 참고하세요.


# 참고 사이트
* http://ahribori.tistory.com/19
* http://gracefulife.xyz/220580777345
* http://webframeworks.kr/tutorials/react/react-development-and-distribution/
* https://nodejs.github.io/nodejs-ko/articles/2015/05/11/story-about-js-and-babel/