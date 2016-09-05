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

* 압축이 해제된 폴더를 `/usr/local/zookeeper-3.4.8`로 이동한다.

  ```shell
     mv "zookeeper-3.4.8" /usr/local/
     cd /usr/local
     sudo ln -s "zookeeper-3.4.8" zookeeper
  ```

* `zoo.cfg` 파일을 생성한다.
  ```shell
    cp /usr/local/zookeeper/conf/zoo_sample.cfg /usr/local/zookeeper/conf/zoo.cfg 
  ```

* data 폴더를 만들고 `zoo.cfg` 파일에 `dataDir`을 수정한다.
  ```shell
    mkdir /data/zookeeper
    vi zoo.cfg
  ```

* `zoo.cfg`파일에 다른 zookeeper 서버들을 등록한다.
  * server.[seq]=[ip or host]:[다른 서버 연결 port]:[리더 선출 port]
  ```shell
  
    # Zookeeper Servers
    server.1=192.168.0.1:2888:3888
    server.2=192.168.0.2:2888:3888
    server.3=192.168.0.3:2888:3888
  ```

* `dataDir`에 서버 자신의 seq를 `myid`라는 파일을 만들어 저장한다.

* 다른 서버들도 위와 같이 설정한다.

* `ZOOKEEPER_HOME`을 shell 환경변수에 추가한다.
  ```shell
    export ZOOKEEPER_HOME=/usr/local/zookeeper
  ```


## 참고
* [아파치 주키퍼](http://zookeeper.apache.org/doc/trunk/zookeeperStarted.html)
* http://apachehadoop.blogspot.kr/2010/01/zookeeper.html