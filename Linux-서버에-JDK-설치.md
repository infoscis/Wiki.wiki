# JDK download
1. Windows의 크롬을 이용하여 http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html에 접속한다.
2. Accept Linces Agreement의 라디오 버튼을 클릭한다.
3. 크롬의 개발자 도구 > 네트워크 탭을 열어둔다.
4. JDK 다운로드 버튼을 클릭한다.
5. 네트워크 탭의 요청중에 "AuthParam"이 있는 요청에서 마우스 오른쪽 클릭을 하여 "Copy as cUrl(bash)"를 선택한다.
6. Linux console에서 방금 복사한 내용을 붙여 넣는다.
7. curl 명령어 다음에 "-o jdk-8u[JDK Version]-linux-x64.tar.gz"를 추가하고 Enter를 누른다.
8. 다운받은 JDK 파일을 압축 해제한다.

```shell
   tar -xvf "jdk-8u[JDK_VERSION]-linux-x64.tar.gz"
```