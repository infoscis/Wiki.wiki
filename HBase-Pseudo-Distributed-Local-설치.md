## 1. JDK 설치
* HBase는 JDK가 설치되어 있어야 한다.
* Linux 서버에 JDK 설치는 [Linux서버에 JDK 설치](https://github.com/infoscis/Wiki/wiki/Linux-%EC%84%9C%EB%B2%84%EC%97%90-JDK-%EC%84%A4%EC%B9%98)를 참고 한다.

## 2. Hadoop 설치
* HBase를 설치하기 위해서는 Hadoop 과 HDFS가 로컬시스템 또는 리모트 시스템에 설치가 되어 있어야 한다.
* Hadoop Pseudo Distributed 설치는 [여기](https://github.com/infoscis/Wiki/wiki/Pseudo-distributed-Hadoop(YARN)-%EC%84%A4%EC%B9%98)를 참고 한다.
* SSH키를 이용한 [원격 서버 접속](https://github.com/infoscis/Wiki/wiki/SSH-%EC%9E%90%EB%8F%99-%EB%A1%9C%EA%B7%B8%EC%9D%B8)을 위한 설정을 한다.

## 3. HBase 설치
* HBase 설치 파일을 [아파치 다운로드](http://apache.tt.co.kr/hbase/)사이트에서 원하는 버전을 다운 받는다.
* 압축을 해제한다.

  ```shell
    tar xzvf hbase-1.2.2-bin.tar.gz
  ```
  
* HBase 폴더를 이동한다. (root 권한)

  ```shell
    sudo mv hbase-1.2.2 /usr/local
  ```

* 로그 폴더를 만든다

  ```shell
    cd /usr/local/hbase
    mkdir -p logs
  ```


* 소유자를 변경 한다.
  ```shell
    cd /usr/local
    sudo chown hbase:hbase /usr/local/hbase-1.2.2 -R
    sudo ln -s hbase-1.2.2/ hbase
  ```

## 4. HBase 설정
* HBase 실행 모드를 변경한다.
* `hbase-site.xml`의 설정을 변경한다.
  ```shell
    cd /usr/local/hbase/conf
    vi hbase-site.xml
  ````
* `hbase-site.xml` 파일을 editor를 이용하여 아래와 같이 바꾼다.
* `hbase.rootdir` 값은 hadoop 설치환경에 맞춰 줘야 한다.
* zookeeper 폴더도 만들어 주고 `hbase.zookeeper.property.dataDir` 값을 변경한다.

  ```xml
    <?xml version="1.0"?>
    <?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
    <!--
    /**
     *
     * Licensed to the Apache Software Foundation (ASF) under one
     * or more contributor license agreements.  See the NOTICE file
     * distributed with this work for additional information
     * regarding copyright ownership.  The ASF licenses this file
     * to you under the Apache License, Version 2.0 (the
     * "License"); you may not use this file except in compliance
     * with the License.  You may obtain a copy of the License at
     *
     *     http://www.apache.org/licenses/LICENSE-2.0
     *
     * Unless required by applicable law or agreed to in writing, software
     * distributed under the License is distributed on an "AS IS" BASIS,
     * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
     * See the License for the specific language governing permissions and
     * limitations under the License.
     */
    -->
    <configuration>
      <property>
        <name>hbase.cluster.distributed</name>
        <value>true</value>
      </property>
      <property>
        <name>hbase.rootdir</name>
        <value>hdfs://localhost:9000/hbase</value>
      </property>
      <property>
        <name>hbase.zookeeper.property.dataDir</name>
        <value>/home/hbase/zookeeper</value>
      </property>
    </configuration>
  ```

## 5. HBase 실행
* HBase를 실행한다.
  ```shell
    cd /usr/local/hbase
    bin/start-hbase.sh 
  ```

* HBase가 정상적으로 실행이 되는지 확인한다.
  ```shell
    jps
    15136 HQuorumPeer
    15201 HMaster
    15298 HRegionServer
    15496 Jps
  ```

## 6. HBase Test
* HBase 접속
  ```shell
    /usr/local/bin/hbase shell
  ```

* Table 생성

  ```shell
    hbase(main):001:0> create 'test', 'cf'
    0 row(s) in 0.4170 seconds
  ```

* Table 목록 조회

  ```shell
    hbase(main):002:0> list 'test'
    TABLE
    test
    1 row(s) in 0.0180 seconds

    => ["test"]
  ```

* Table에 데이터 삽입
  ```shell
    hbase(main):003:0> put 'test', 'row1', 'cf:a', 'value1'
    0 row(s) in 0.0850 seconds

    hbase(main):004:0> put 'test', 'row2', 'cf:b', 'value2'
    0 row(s) in 0.0110 seconds

    hbase(main):005:0> put 'test', 'row3', 'cf:c', 'value3'
    0 row(s) in 0.0100 seconds
  ```

* Table에 있는 데이터 범위 조회
  ```shell
    hbase(main):006:0> scan 'test'
    ROW                                      COLUMN+CELL
     row1                                    column=cf:a, timestamp=1421762485768, value=value1
     row2                                    column=cf:b, timestamp=1421762491785, value=value2
     row3                                    column=cf:c, timestamp=1421762496210, value=value3
    3 row(s) in 0.0230 seconds
  ```

* Table에 있는 데이터 단건 조회
  ```shell
    hbase(main):007:0> get 'test', 'row1'
    COLUMN                                   CELL
     cf:a                                    timestamp=1421762485768, value=value1
    1 row(s) in 0.0350 seconds
  ```

* Table 사용가능 불가능 변경
  ```shell
    hbase(main):008:0> disable 'test'
    0 row(s) in 1.1820 seconds

    hbase(main):009:0> enable 'test'
    0 row(s) in 0.1770 seconds
  ```

* Table 삭제
  ```shell
    hbase(main):011:0> drop 'test'
    0 row(s) in 0.1370 seconds
  ```

## 7. 참고 사이트
http://hbase.apache.org/book.html#quickstart

## 8. SSH 관련 문제
* ssh 관련 문제가 발생할 경우 https://github.com/infoscis/Wiki/wiki/SSH-%EC%9E%90%EB%8F%99-%EB%A1%9C%EA%B7%B8%EC%9D%B8 를 참고한다.