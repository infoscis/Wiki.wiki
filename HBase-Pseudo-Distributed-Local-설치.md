## 작성중
---

## 1. JDK 설치
* HBase는 JDK가 설치되어 있어야 한다.
* Linux 서버에 JDK 설치는 [Linux서버에 JDK 설치](https://github.com/infoscis/Wiki/wiki/Linux-%EC%84%9C%EB%B2%84%EC%97%90-JDK-%EC%84%A4%EC%B9%98)를 참고 한다.

## 2. Hadoop 설치
* HBase를 설치하기 위해서는 Hadoop 과 HDFS가 로컬시스템 또는 리모트 시스템에 설치가 되어 있어야 한다.
* Hadoop Pseudo Distributed 설치는 [여기](https://github.com/infoscis/Wiki/wiki/Pseudo-distributed-Hadoop(YARN)-%EC%84%A4%EC%B9%98)를 참고 한다.

## 3. HBase 설치
* HBase 설치 파일을 [아파치 다운로드](http://apache.tt.co.kr/hbase/)사이트에서 원하는 버전을 다운 받는다.
* 압축을 해제한다.
  ```shell
    tar xzvf hbase-1.2.2-bin.tar.gz
  ```