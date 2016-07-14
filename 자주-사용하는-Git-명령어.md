## Remote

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