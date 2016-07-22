작성중임
----

# Standalone HBase instance (using a local filesystem)

## 1. JDK Install
* HBase는 JDK가 설치되어 있어야 한다.
* Linux 서버에 JDK 설치는 [Linux서버에 JDK 설치](https://github.com/infoscis/Wiki/wiki/Linux-%EC%84%9C%EB%B2%84%EC%97%90-JDK-%EC%84%A4%EC%B9%98)를 참고 한다.

## 2. HBase Install
* HBase를 [다운](http://www.apache.org/dyn/closer.cgi/hbase/)받는다.
* 압축 해제
  ```shell
    tar xzvf hbase-<version>-bin.tar.gz
  ```
* 압축이 해제된 폴더로 이동
  ```shell
    cd hbase-<version>
  ```
* conf/habse-site.xml 파일의 내용을 아래와 같이 변경 (경로는 자신의 Home 으로 수정 한다)
  ```xml
    <configuration>
      <property>
        <name>hbase.rootdir</name>
        <value>file:///home/testuser/hbase</value>
      </property>
      <property>
        <name>hbase.zookeeper.property.dataDir</name>
        <value>/home/testuser/zookeeper</value>
      </property>
    </configuration>
  ```

* HBase 실행
  ```shell
    bin/start-habse.sh
  ```

## 3. HBase Test
* HBase 접속
  ```shell
    ./bin/hbase shell
  ```

* Table 생성

  ```shell
    hbase(main):001:0> create 'test', 'cf'
    0 row(s) in 0.4170 seconds
  ```

