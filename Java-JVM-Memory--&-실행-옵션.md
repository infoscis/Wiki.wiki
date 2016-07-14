![JVM Memory 구조](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/img/jsgct_dt_006_prm_gn_sz.png)



Memory | Detail
------ | -------
Old Generation | Virtual Space
               | Tenured Space
Young Generation | Virtual Space
                 | Second survivor
                 | First survivor
                 | Eden


# Memory Option

### 1. Heap Size
#### -Xms`size`
* JVM Heap의 최초 크기
* Default : 6656k

#### -Xmx`size`
* JVM Heap의 최대 크기
* Sun에서는 -Xms와 -Xmx의 크기가 동일하게 설정할 것을 권장
* Default : calculated

### 2. Young Generation

#### -XX:NewSize=`Value`
* Young Generation 영역의 시작 크기
* Default : 1310M

#### -XX:MaxNewSize=`Value`
* Young Generation영역의 최대 크기
* Default : not limited

#### -XX:NewRatio=`Value`
* Young Generation과 Old Generation의 비율
* 만약 값이 2라면 Young:Old = 1:2가 된다 (기본값은 8)
* Default : 2

#### -XX:MinHeapFreeRatio=`Value`
* Minimum percentage of heap free after GC to avoid expansion. 
* Default : 40

#### -XX:MaxHeapFreeRatio=`Value`
* Maximum percentage of heap free after GC to avoid shrinking. 
* Default : 70


# 참고 자료
* https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/sizing.html
* http://egloos.zum.com/dryang/v/1819055
* http://lyb1495.tistory.com/3
* http://blog.niceilm.net/150138334733
* http://d2.naver.com/helloworld/1329