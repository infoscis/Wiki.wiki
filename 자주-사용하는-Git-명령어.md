## Branch

#### Local Branch를 다른 Remote Branch로 tracking 할때
```shell
# local branch를 원하는 branch로 checkout
git checkout develop

# Remote Branch를 Tracking 하도록 설정
git branch [-u or --set-upstream-to] [remote repository alias]/[branch name]

# ex)
git branch -u orgin/develop
or
git branch --set-upstream-to origin/develop
```

#### Local Branch 삭제
```shell
git -D develop
```

#### 원격 Repository에서 특정 Branch를 Local로 checkout 하기

``` shell
git checkout -b develop 
```

#### 특정 원격 Repository에서 특정 Branch를 Local로 checkout하기

```shell
git checkout -b feature/work upstream/feature/work
```

#### Local Branch를 원격 Repository에 올리기
```shell
git push upstream feature/work
```

#### Remote Branch 삭제
```shell
  git push origin --delete feature/work
```

## Pull

#### Remote Repository에서 가져오기
``` shell
git pull
```
#### 특정 Remote에서 가져오기
```shell
git pull origin
```

#### 특정 Remote의 특정 Branch에서 가져오기
```shell
git pull origin develop
```


## Remote

#### Remote Repository
* origin : fork한 내 계정 Remote
* upstream : 원래 Remote

#### Remote Repository 추가 하기
```shell
git remote add [Remote Repository Alias] [URL]
ex)
git remote add origin https://github.com/infoscis/web-app-seed.git
```

#### Remote Repository URL 변경
```git
git remote set-url --push [Remote Repository Alias] [New Repository URL]
ex)
git remote set-url --push origin https://github.com/infoscis/web-app-seed.git
```

#### Remote Repository Branch 정보 보기
```shell
git remote show [remote repository]
ex)
git remote show origin
```

## Tag

#### tag 목록 조회

```shell
git tag
```

#### tag 추가

```shell
git tag 1.12.0
```

### tag를 원격 Repository로 전송

```shell
git push origin 1.12.0
```