
## 0. 구성 환경
* namenode1 : namenode1.server.com (192.168.0.1)
* namenode2 : namenode2.server.com (192.168.0.2)
* zookeeper1 : zookeeper1.server.com (192.168.0.3)
* zookeeper2 : zookeeper2.server.com (192.168.0.4)
* zookeeper3 : zookeeper3.server.com (192.168.0.5)
* datanode1 : datanode1.server.com (192.168.0.6)
* datanode2 : datanode2.server.com (192.168.0.7)
* datanode3 : datanode3.server.com (192.168.0.8)
* jurnalnode1 : datanode1.server.com (192.168.0.6)
* jurnalnode2 : datanode2.server.com (192.168.0.7)
* jurnalnode3 : datanode3.server.com (192.168.0.8)

## 1. JDK Install
* Hadoop은 JDK가 설치되어 있어야 한다.
* Linux 서버에 JDK 설치는 [`"Linux서버에 JDK 설치"`](https://github.com/infoscis/Wiki/wiki/Linux-%EC%84%9C%EB%B2%84%EC%97%90-JDK-%EC%84%A4%EC%B9%98) 위키를 참고 한다.
* 모든 서버에 JDK를 설치 한다.

## 2. SSH Key 적용
* Distributed Hadoop을 구성하기 위해 각 서버에 SSH Key를 이용한 자동 로그인 설정을 해야 한다.
* SSH Key를 이용한 자동 로그인 설정은 [`"SSH 자동 로그인"`](https://github.com/infoscis/Wiki/wiki/SSH-%EC%9E%90%EB%8F%99-%EB%A1%9C%EA%B7%B8%EC%9D%B8) 위키를 참고한다.

## 3. Zookeeper Install
* Zookeeper 서버는 홀수로 구성한다.
* Zookeeper 서버 설치는 [`"Apache Zookeeper Server 설치"`](https://github.com/infoscis/Wiki/wiki/Apache-Zookeeper-Server-%EC%84%A4%EC%B9%98) 위키를 참고하여 구성한다.

## 4. Hadoop Install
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

* 각 계정별로 아래의 환경 변수를 등록 한다.

  ```shell
    echo "export HADOOP_HOME=\"${HADOOP_HOME}\"" | sudo -u yarn tee -a /home/yarn/.bashrc
    echo "export HADOOP_LOG_DIR=\"${HADOOP_HOME}/logs\"" | sudo -u yarn tee -a /home/yarn/.bashrc
    echo "export HADOOP_MAPRED_HOME=\"${HADOOP_HOME}\"" | sudo -u yarn tee -a /home/yarn/.bashrc
    echo "export HADOOP_COMMON_HOME=\"${HADOOP_HOME}\"" | sudo -u yarn tee -a /home/yarn/.bashrc
    echo "export HADOOP_HDFS_HOME=\"${HADOOP_HOME}\"" | sudo -u yarn tee -a /home/yarn/.bashrc
    echo "export HADOOP_YARN_HOME=\"${HADOOP_HOME}\"" | sudo -u yarn tee -a /home/yarn/.bashrc
  ```

## 5. Hadoop 설정

* core-site.xml 파일 설정
  ```xml

    <?xml version="1.0" encoding="UTF-8"?>
    <?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
    <!--
      Licensed under the Apache License, Version 2.0 (the "License");
      you may not use this file except in compliance with the License.
      You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

      Unless required by applicable law or agreed to in writing, software
      distributed under the License is distributed on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
      See the License for the specific language governing permissions and
      limitations under the License. See accompanying LICENSE file.
    -->

    <!-- Put site-specific property overrides in this file. -->
      <configuration>
        <property>
          <name>fs.defaultFS</name>
          <value>hdfs://mycluster</value> <!-- hadoop cluster의 이름을 넣어준다. -->
        </property>
        <property>
          <name>dfs.journalnode.edits.dir</name>
          <value>/data/hadoop/journal/node/local/data</value>
        </property>
        <property>
          <name>hadoop.http.staticuser.user</name>
          <value>hdfs</value>
        </property>
        <property>
          <name>io.file.buffer.size</name>
          <value>131072</value>
        </property>
        <property>
            <name>ha.zookeeper.quorum</name>
            <!-- zookeeper 서버가 설치된 서버 목록 ","를 이용해서 구분한다. -->
            <value>zookeeper1.server.com:2181,zookeeper2.server.com:2181,zookeeper3.server.com:2181</value>
        </property>
      </configuration>
  ```

* hdfs-site.xml 파일 설정

  ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
    <!--
      Licensed under the Apache License, Version 2.0 (the "License");
      you may not use this file except in compliance with the License.
      You may obtain a copy of the License at
    
        http://www.apache.org/licenses/LICENSE-2.0
    
      Unless required by applicable law or agreed to in writing, software
      distributed under the License is distributed on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
      See the License for the specific language governing permissions and
      limitations under the License. See accompanying LICENSE file.
    -->
    
    <!-- Put site-specific property overrides in this file. -->
      <configuration>
        <property>
          <name>dfs.replication</name>
          <value>3</value>
        </property>
        <property>
          <name>dfs.namenode.name.dir</name>
          <value>file:/data/hadoop/hdfs/nn</value>
        </property>
        <property>
          <name>dfs.checkpoint.dir</name>
          <value>file:/data/hadoop/hdfs/snn</value>
        </property>
        <property>
          <name>dfs.checkpoint.edits.dir</name>
          <value>file:/data/hadoop/hdfs/snn</value>
        </property>
        <property>
          <name>dfs.datanode.data.dir</name>
          <value>file:/data/hadoop/hdfs/dn</value>
        </property>
        <property>
          <name>dfs.namenode.handler.count</name>
          <value>100</value>
        </property>
        <property>
          <name>dfs.hosts.exclude</name>
          <value>/usr/local/yarn/hadoop/conf/excludes</value>
        </property>
        <property>
          <name>dfs.hosts</name>
          <value>/usr/local/yarn/hadoop/conf/includes</value>
        </property>
        <!-- HA 구성을 위한 정보 -->
        <property>
            <name>dfs.ha.automatic-failover.enabled</name>
            <value>true</value>
        </property>
        <property>
            <name>dfs.nameservices</name>
            <value>mycluster</value> <!-- nameservice의 Unique ID -->
        </property>
        <property>
          <name>dfs.ha.namenodes.mycluster</name> <!-- dfs.ha.namenodes.[nameservice ID]  -->
          <value>nn1,nn2</value> <!-- nameservice 안의 각각 NameNode를 위한 Unique ID -->
        </property>
        <property>
          <name>dfs.namenode.rpc-address.mycluster.nn1</name> <!-- dfs.namenode.rpc-address.[nameservice ID].[name node ID] -->
          <value>namenode1.server.com:8020</value>
        </property>
        <property>
          <name>dfs.namenode.rpc-address.mycluster.nn2</name> <!-- dfs.namenode.rpc-address.[nameservice ID].[name node ID] -->
          <value>namenode2.server.com:8020</value>
        </property>
        <property>
          <name>dfs.namenode.http-address.mycluster.nn1</name> <!-- dfs.namenode.http-address.[nameservice ID].[name node ID] -->
          <value>namenode1.server.com:50070</value>
        </property>
        <property>
          <name>dfs.namenode.http-address.mycluster.nn2</name> <!-- dfs.namenode.http-address.[nameservice ID].[name node ID] -->
          <value>namenode2.server.com:50070</value>
        </property>
        <!-- NournalNode 실행 서버. 홀수로 구성. ";"를 구분자로 사용 -->
        <property>
          <name>dfs.namenode.shared.edits.dir</name>
            <!-- qjournal://*host1:port1*;*host2:port2*;*host3:port3*/*journalId* -->
          <value>qjournal://datanode1.server.com:8485;datanode2.server.com:8485;datanode3.server.com:8485/mycluster</value>
        </property>
        <property>
          <name>dfs.client.failover.proxy.provider.mycluster</name>
          <value>org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider</value>
        </property>
        <property>
          <name>dfs.ha.fencing.methods</name>
          <value>sshfence</value>
        </property>
        <property>
          <name>dfs.ha.fencing.ssh.private-key-files</name>
          <value>/home/hdfs/.ssh/id_rsa</value>
        </property>
      </configuration>
  ```

* mapred-site.xml 설정

  ```xml
    <?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
      <!--
        Licensed under the Apache License, Version 2.0 (the "License");
        you may not use this file except in compliance with the License.
        You may obtain a copy of the License at

          http://www.apache.org/licenses/LICENSE-2.0

        Unless required by applicable law or agreed to in writing, software
        distributed under the License is distributed on an "AS IS" BASIS,
        WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
        See the License for the specific language governing permissions and
        limitations under the License. See accompanying LICENSE file.
      -->

      <!-- Put site-specific property overrides in this file. -->

      <configuration>
        <property>
          <name>mapreduce.framework.name</name>
          <value>yarn</value>
        </property>
        <property>    
          <name>mapred.child.java.opts</name>
          <value>-Xmx200m -Dfile.encoding=utf-8</value>
        </property>
        <property>
          <name>mapreduce.jobtracker.hosts.exclude.filename</name>
          <value>/usr/local/yarn/hadoop/conf/exclude</value>
        </property>
        <property>
          <name>mapreduce.jobtracker.hosts.filename</name>
          <value>/usr/local/yarn/hadoop/conf/include</value>
        </property>
        <property>
          <name>mapreduce.jobhistory.address</name>
          <value>namenode1.server.com:10020</value>
        </property>
        <property>
          <name>mapreduce.jobhistory.webapp.address</name>
          <value>namenode1.server.com:19888</value>
        </property>
        <property>
          <name>yarn.app.mapreduce.am.staging-dir</name>
          <value>/mapred</value>
        </property>
      </configuration>
  ```

* yarn-site.xml 설정

  ```xml
    <?xml version="1.0"?>
      <!--
        Licensed under the Apache License, Version 2.0 (the "License");
        you may not use this file except in compliance with the License.
        You may obtain a copy of the License at

          http://www.apache.org/licenses/LICENSE-2.0

        Unless required by applicable law or agreed to in writing, software
        distributed under the License is distributed on an "AS IS" BASIS,
        WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
        See the License for the specific language governing permissions and
        limitations under the License. See accompanying LICENSE file.
      -->
      <configuration>
        <!-- Site specific YARN configuration properties -->
        <property>
          <name>yarn.nodemanager.aux-services</name>
          <value>mapreduce_shuffle</value>
        </property>
        <property>
          <name>yarn.nodemanager.aux-serivces.mapreduce.shuffle.class</name>
          <value>org.apache.hadoop.mapred.ShuffleHandler</value>
        </property>
        <property>
          <name>yarn.acl.enable</name>
          <value>true</value>
        </property>
        <property>
          <name>yarn.log-aggregation-enable</name>
          <value>true</value>
        </property>
        <property>
          <name>yarn.resourcemanager.host</name>
          <value>namenode1.server.com</value>
        </property>
        <property>
          <name>yarn.resourcemanager.scheduler.address</name>
          <value>namenode1.server.com:8030</value>
        </property>
        <property>
          <name>yarn.resourcemanager.resource-tracker.address</name>
          <value>namenode1.server.com:8031</value>
        </property>
        <property>
          <name>yarn.resourcemanager.address</name>
          <value>namenode1.server.com:8032</value>
        </property>
        <property>
          <name>yarn.resourcemanager.admin.address</name>
          <value>namenode1.server.com:8033</value>
        </property>
        <property>
          <name>yarn.resourcemanager.webapp.address</name>
          <value>namenode1.server.com:8088</value>
        </property>
        <property>
          <name>yarn.resourcemanager.scheduler.class</name>
          <value>org.apache.hadoop.yarn.server.resourcemanager.scheduler.capacity.CapacityScheduler</value>
        </property>
        <!-- timeline server config -->
        <property>
          <name>yarn.timeline-service.enabled</name>
          <value>true</value>
        </property>
        <property>
          <name>yarn.resourcemanager.system-metrics-publisher.enabled</name>
          <value>true</value>
        </property>
        <property>
          <name>yarn.timeline-service.generic-application-history.enabled</name>
          <value>true</value>
        </property>
        <property>
          <description>The hostname of the imeline server web application.</description>
          <name>yarn.timeline-service.hostname</name>
          <value>namenode1.server.com</value>
        </property>
        <property>
          <description>This is default address for the timeline server to start the RPC server.</description>
          <name>yarn.timeline-service.address</name>
          <value>namenode1.server.com:10200</value>
        </property>
        <property>
          <description>The http address of the timeline server web application.</description>
          <name>yarn.timeline-service.webapp.address</name>
          <value>namenode1.server.com:8188</value>
        </property>
        <property>
          <description>The https adddress of the timeline server web application.</description>
          <name>yarn.timeline-service.webapp.https.address</name>
          <value>namenode1.server.com:8190</value>
        </property>
        <property>
          <description>Handler thread count to serve the client RPC requests.</description>
          <name>yarn.timeline-service.handler-thread-count</name>
          <value>10</value>
        </property>
      </configuration>
  ```

* slaves 파일 설정
  ```
  datanode1.server.com
  datanode2.server.com
  datanode3.server.com
  ```

* includes 파일
  ```
  ```

* excludes 파일
  ```
  ```

## 6. 설치 스크립트 예시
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

## 7. Hadoop 실행

* zookeeper format (namenode1)

  ```shell
    /usr/local/yarn/hadoop/bin/hdfs zkfc -formatZK
  ```
* journalnode 실행 (datanode1, datanode2, datanode3)

  ```shell
    /usr/local/yarn/hadoop/sbin/hadoop-daemon.sh start journalnode
  ```

* hdfs format & 실행 (namenode1)

  ```shell
    /usr/local/yarn/hadoop/bin/hdfs namenode -format
    /usr/local/yarn/hadoop/sbin/hadoop-daemon.sh start namenode
  ```

* standby namenode 실행 (namenode2)

  ```shell
    /usr/local/yarn/hadoop/bin/hdfs namenode -bootstrapStandby
    /usr/local/yarn/hadoop/sbin/hadoop-daemon.sh start namenode
  ```

* ZKFailoverController 실행 (namenode1)

  ```shell
    /usr/local/yarn/hadoop/sbin/hadoop-daemon.sh start zkfc
  ```

* DataNode 실행 (namenode1)

  ```shell
    /usr/local/yarn/hadoop/sbin/start-dfs.sh
  ```


* YARN (ResourceManager,NodeManager) & TimelineServer실행 (namenode1)

  ```shell
    /usr/local/yarn/hadoop/sbin/yarn-daemon.sh start timelineserver
    /usr/local/yarn/hadoop/sbin/start-yarn.sh
  ```



## 8. 참고 사이트
* https://hadoop.apache.org/docs/r2.7.1/hadoop-project-dist/hadoop-hdfs/HDFSHighAvailabilityWithQJM.html#Automatic_Failover
