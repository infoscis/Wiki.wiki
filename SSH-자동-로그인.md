#### 1. client 서버에 로그인

#### 2. client 서버의 key 생성
  ```shell
    ssh-keygen -t rsa -P "" -f ~/.ssh/id_rsa
  ```

#### 3. client 서버의 public key 복사
  ```shell
    cat ~/.ssh/id_rsa.pub
  ```


#### 4. 다른 터미널을 이용하여 원격지 서버에 로그인

#### 5. 원격지 서버의 key 생성 (폴더를 직접 만들어도 됨
  ```shell
    ssh-keygen -t rsa -P "" -f ~/.ssh/id_rsa
  ```

  ```shell
    mkdir -P ~/.ssh
  ```

#### 6. 원격지 서버에 key 삽입
* 클라이언트 서버의 id_rsa.pub 파일의 내용을 복사하여 원격시 서버의 ~/.ssh/authorized_keys 파일에 복사


#### 7. 확인
* 정상적으로 접속하는 것을 확인

  ```shell
    ssh [원격지 서버 host]
  ```

#### 8. 참고 자료

* https://kldp.org/node/84757
* http://blog.iotinfra.net/?p=84
