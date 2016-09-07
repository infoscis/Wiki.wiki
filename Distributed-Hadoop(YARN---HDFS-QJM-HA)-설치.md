작성중
---
## 0. 구성 환경
* namenode1 : namenode1.server.com (192.168.0.1)
* namenode2 : namenode2.server.com (192.168.0.2)
* zookeeper1 : zookeeper1.server.com (192.168.0.3)
* zookeeper2 : zookeeper2.server.com (192.168.0.4)
* zookeeper3 : zookeeper3.server.com (192.168.0.5)
* datanode1 : datanode1.server.com (192.168.0.6)
* datanode2 : datanode2.server.com (192.168.0.7)
* datanode3 : datanode3.server.com (192.168.0.8)

## 1. JDK Install
* Hadoop은 JDK가 설치되어 있어야 한다.
* Linux 서버에 JDK 설치는 [`"Linux서버에 JDK 설치"`](https://github.com/infoscis/Wiki/wiki/Linux-%EC%84%9C%EB%B2%84%EC%97%90-JDK-%EC%84%A4%EC%B9%98) 위키를 참고 한다.
* 모든 서버에 JDK를 설치 한다.

## 2. SSH Key 적용
* Distributed Hadoop을 구성하기 위해 각 서버에 SSH Key를 이용한 자동 로그인 설정을 해야 한다.
* SSH Key를 이용한 자동 로그인 설정은 [`"SSH 자동 로그인"`](https://github.com/infoscis/Wiki/wiki/SSH-%EC%9E%90%EB%8F%99-%EB%A1%9C%EA%B7%B8%EC%9D%B8) 위키를 참고한다.

## 2. Zookeeper Install
* Zookeeper 서버는 홀수로 구성한다.
* Zookeeper 서버 설치는 [`"Apache Zookeeper Server 설치"`](https://github.com/infoscis/Wiki/wiki/Apache-Zookeeper-Server-%EC%84%A4%EC%B9%98) 위키를 참고하여 구성한다.

## 2. Hadoop Install
* NameNode와 DataNode의 구성은 조금 틀리지만 모든 서버를 아래와 같이 공통으로 구성해서 사용하도록 한다.
* Apache [다운로드 사이트](http://apache.tt.co.kr/hadoop/common/)에서 원하는 버전의 Hadoop 파일을 다운 받는다.
* /usr/local/yarn 폴더를 생성한다. (root 권한)
  - 설치 폴더는 원하는 곳에 따로 만들어도 된다.

  ```shell
    sudo mkdir -p /usr/local/yarn
  ```

* 실행 계정 생성 (root 권한)

  ```shell
    sudo groupadd hadoop
    sudo useradd -g hadoop yarn
    sudo useradd -g hadoop hdfs
    sudo useradd -g hadoop mapred
  ```

* 데이터와 로그 디렉터리 생성 (root 권한 필요)
  - 경로는 원하는곳을 따로 지정해도 된다.
  - 아래 내용은 예시임.

  ```shell
    sudo mkdir -p /data/hadoop/hdfs/nn
    sudo mkdir -p /data/hadoop/hdfs/snn
    sudo mkdir -p /data/hadoop/hdfs/dn
    sudo mkdir -p /log/hadoop/yarn
    sudo mkdir -p /data/hadoop/journal/node/local/data

    sudo chown hdfs:hadoop /data/hadoop -R
    sudo chown yarn:hadoop /log/hadoop -R
  ```

* 압축을 해제하고 소유자를 변경 한다.
  - 압축이 해제된 Hadoop 폴더를 서버 실행 위치로 이동한다.
  - 아래 내용은 예시임.

  ```shell
    export HADOOP_VERSION="2.7.2"
    export HADOOP_HOME="/usr/local/yarn/hadoop"

    tar -xvf "hadoop-${HADOOP_VERSION}.tar.gz"
    sudo mv "hadoop-${HADOOP_VERSION}" /usr/local/yarn

    cd /usr/local/yarn
    sudo ln -s "hadoop-${HADOOP_VERSION}/" hadoop
    sudo mkdir -p "hadoop-${HADOOP_VERSION}/logs"
    sudo mkdir -p "hadoop-${HADOOP_VERSION}/conf"
    sudo chmod g+w "hadoop-${HADOOP_VERSION}/logs"

    sudo chown yarn:hadoop /usr/local/yarn -R
    sudo chown yarn:hadoop "/usr/local/yarn/hadoop-${HADOOP_VERSION}" -R
  ```

## 설치 스크립트 예시
* 아래 스크립트는 필요한 설정파일을 미리 만들어 두고 실행하는 설치 스크립트다.
* 미리 설정한 파일은 /home/testuser/download/config 폴더에 존재 한다고 가정한다.

  ```shell
    sudo mkdir -p /usr/local/yarn
    sudo mkdir -p /data/hadoop/hdfs/nn
    sudo mkdir -p /data/hadoop/hdfs/snn
    sudo mkdir -p /data/hadoop/hdfs/dn
    sudo mkdir -p /log/hadoop/yarn
    sudo mkdir -p /data/hadoop/journal/node/local/data
    sudo chown hdfs:hadoop /data/hadoop -R
    sudo chown yarn:hadoop /log/hadoop -R


    export HADOOP_VERSION="2.7.2"
    export HADOOP_HOME="/usr/local/yarn/hadoop"

    #######  hadoop install  ######
    cd /home/testuser/download
    tar -xvf "hadoop-${HADOOP_VERSION}.tar.gz"
    sudo mv "hadoop-${HADOOP_VERSION}" /usr/local/yarn
    cd /usr/local/yarn
    sudo ln -s "hadoop-${HADOOP_VERSION}/" hadoop
    sudo mkdir -p "hadoop-${HADOOP_VERSION}/logs"
    sudo mkdir -p "hadoop-${HADOOP_VERSION}/conf"
    sudo chmod g+w "hadoop-${HADOOP_VERSION}/logs"
    
    sudo cp /home/testuser/download/config/core-site.xml /usr/local/yarn/hadoop/etc/hadoop/
    sudo cp /home/testuser/download/config/hdfs-site.xml /usr/local/yarn/hadoop/etc/hadoop/
    sudo cp /home/testuser/download/config/mapred-site.xml /usr/local/yarn/hadoop/etc/hadoop/
    sudo cp /home/testuser/download/config/yarn-site.xml /usr/local/yarn/hadoop/etc/hadoop/
    sudo cp /home/testuser/download/config/includes /usr/local/yarn/hadoop/conf/
    sudo cp /home/testuser/download/config/excludes /usr/local/yarn/hadoop/conf/
    sudo cp /home/testuser/download/config/slaves /usr/local/yarn/hadoop/etc/hadoop/

    sudo chown yarn:hadoop /usr/local/yarn -R
    sudo chown yarn:hadoop "/usr/local/yarn/hadoop-${HADOOP_VERSION}" -R

    # yarn 계정 설정
    echo "export HADOOP_HOME=\"${HADOOP_HOME}\"" | sudo -u yarn tee -a /home/yarn/.bashrc
    echo "export HADOOP_LOG_DIR=\"${HADOOP_HOME}/logs\"" | sudo -u yarn tee -a /home/yarn/.bashrc
    echo "export HADOOP_MAPRED_HOME=\"${HADOOP_HOME}\"" | sudo -u yarn tee -a /home/yarn/.bashrc
    echo "export HADOOP_COMMON_HOME=\"${HADOOP_HOME}\"" | sudo -u yarn tee -a /home/yarn/.bashrc
    echo "export HADOOP_HDFS_HOME=\"${HADOOP_HOME}\"" | sudo -u yarn tee -a /home/yarn/.bashrc
    echo "export HADOOP_YARN_HOME=\"${HADOOP_HOME}\"" | sudo -u yarn tee -a /home/yarn/.bashrc
    
    # hdfs 계정 설정
    echo "export HADOOP_HOME=\"${HADOOP_HOME}\"" | sudo -u hdfs tee -a /home/hdfs/.bashrc
    echo "export HADOOP_LOG_DIR=\"${HADOOP_HOME}/logs\"" | sudo -u hdfs tee -a /home/hdfs/.bashrc
    echo "export HADOOP_MAPRED_HOME=\"${HADOOP_HOME}\"" | sudo -u hdfs tee -a /home/hdfs/.bashrc
    echo "export HADOOP_COMMON_HOME=\"${HADOOP_HOME}\"" | sudo -u hdfs tee -a /home/hdfs/.bashrc
    echo "export HADOOP_HDFS_HOME=\"${HADOOP_HOME}\"" | sudo -u hdfs tee -a /home/hdfs/.bashrc
    echo "export HADOOP_YARN_HOME=\"${HADOOP_HOME}\"" | sudo -u hdfs tee -a /home/hdfs/.bashrc

    # mapred 계정 설정
    echo "export HADOOP_HOME=\"${HADOOP_HOME}\"" | sudo -u mapred tee -a /home/mapred/.bashrc
    echo "export HADOOP_LOG_DIR=\"${HADOOP_HOME}/logs\"" | sudo -u mapred tee -a /home/mapred/.bashrc
    echo "export HADOOP_MAPRED_HOME=\"${HADOOP_HOME}\"" | sudo -u mapred tee -a /home/mapred/.bashrc
    echo "export HADOOP_COMMON_HOME=\"${HADOOP_HOME}\"" | sudo -u mapred tee -a /home/mapred/.bashrc
    echo "export HADOOP_HDFS_HOME=\"${HADOOP_HOME}\"" | sudo -u mapred tee -a /home/mapred/.bashrc
    echo "export HADOOP_YARN_HOME=\"${HADOOP_HOME}\"" | sudo -u mapred tee -a /home/mapred/.bashrc

  ```

## 참고 사이트
* https://hadoop.apache.org/docs/r2.7.1/hadoop-project-dist/hadoop-hdfs/HDFSHighAvailabilityWithQJM.html#Automatic_Failover
