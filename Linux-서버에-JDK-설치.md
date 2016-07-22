# JDK download
1. Windows의 크롬을 이용하여 [JDK Download Site](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)에 접속한다.
2. Accept Linces Agreement의 라디오 버튼을 클릭한다.
3. 크롬의 개발자 도구 > 네트워크 탭을 열어둔다.
4. JDK 다운로드 버튼을 클릭한다.
5. 네트워크 탭의 요청중에 "AuthParam"이 있는 요청에서 마우스 오른쪽 클릭을 하여 "Copy as cUrl(bash)"를 선택한다.
6. Linux console에서 방금 복사한 내용을 붙여 넣는다.
7. curl 명령어 다음에 "-o jdk-8u[JDK Version]-linux-x64.tar.gz"를 추가하고 Enter를 누른다.

# JDK Install
1. 다운받은 JDK 파일을 압축 해제한다.

  ```shell
    tar -xvf "jdk-8u[JDK_VERSION]-linux-x64.tar.gz"
  ```

2. 압축이 해제된 파일을 "/usr/local"폴더로 이동한다. (root 권한 필요)

  ```shell
    sudo mv "jdk[JDK_VERSION]" /usr/local
  ```

3. 다음 스크립트를 실행한다. (root 권한 필요)

  ```shell
    cd /usr/local
    sudo ln -s "jdk[JDK_VERSION]/bin" java

    cd /usr/bin
    sudo rm java
    sudo rm javac
    sudo rm javadoc
    sudo rm javah
    sudo rm javap

    sudo ln -s /usr/local/java/java java
    sudo ln -s /usr/local/java/javac javac
    sudo ln -s /usr/local/java/javadoc javadoc
    sudo ln -s /usr/local/java/javah javah
    sudo ln -s /usr/local/java/javap javap
  ```

4. JAVA_HOME 환경 변수를 추가 한다.
  ```shell
    echo 'export JAVA_HOME="/usr/local/jdk[JDK_VERSION]"' | tee -a ~/.bashrc
  ```