## 인덱스 목록

현재 보유하는 인덱스 목록을 보여준다. 
```
curl -XGET 'localhost:9200/_cat/indices?v&pretty'
```
```
health status index  pri rep docs.count docs.deleted store.size pri.store.size 
yellow open   books4   5   1          1            0      4.3kb          4.3kb 
yellow open   books3   5   1          0            0       795b           795b 
yellow open   books2   5   1          0            0       795b           795b 
yellow open   books    5   1          0            0       795b           795b 
yellow open   box3     5   1          7            0       64kb           64kb 
yellow open   box2     5   1       3285            0        1mb            1mb 
yellow open   box      5   1      29861            0      6.6mb          6.6mb 
yellow open   store    5   1          6            0     21.2kb         21.2kb 
yellow open   tmon2    5   1          0            0       795b           795b 
```

_head 플러그인을 통해서 보다 상세한 정보를 알 수 있다.

- _head 플러그인 설치 
    ```
    $ES_HOME/bin/plugin -install mobz/elasticsearch-head
    ```
- _head 플러그인 으로 상태 확인 
    ```
    localhost:9200/_plugin/head/
    ```