## 1. JDK 설치
* Zookeeper는 JDK가 설치되어 있어야 한다.
* Linux 서버에 JDK 설치는 [Linux서버에 JDK 설치](https://github.com/infoscis/Wiki/wiki/Linux-%EC%84%9C%EB%B2%84%EC%97%90-JDK-%EC%84%A4%EC%B9%98)를 참고 한다.

## 2. Zookeeper 다운로드
* [Apache Zookeeper 공식 사이트](http://www.apache.org/dyn/closer.cgi/zookeeper/)에서 원하는 버전을 다운 받는다.

## 3. SSH 원격 접속 설정 (option)
* SSH키를 이용한 [원격 서버 접속](https://github.com/infoscis/Wiki/wiki/SSH-%EC%9E%90%EB%8F%99-%EB%A1%9C%EA%B7%B8%EC%9D%B8)을 위한 설정을 한다.

## 4. Zookeeper 설치

* 다운 받은 파일을 압축 해제 한다.
  ```shell
    tar -xvf "zookeeper-3.4.8.tar.gz"
  ```

## 참고
* [아파치 주키퍼](http://zookeeper.apache.org/doc/trunk/zookeeperStarted.html)
* http://apachehadoop.blogspot.kr/2010/01/zookeeper.html