## 인덱스 생성

bong이라는 인덱스를 생성하고 생성된 인덱스를 확인하는 방법을 확인해 봅니다.
```
curl -XPUT 'localhost:9200/bong?pretty&pretty'
curl -XGET 'localhost:9200/_cat/indices?v&pretty'
```

응답 결과 
```
health status index  pri rep docs.count docs.deleted store.size pri.store.size 
yellow open   books4   5   1          1            0      4.3kb          4.3kb 
yellow open   books3   5   1          0            0       795b           795b 
yellow open   books2   5   1          0            0       795b           795b 
yellow open   books    5   1          0            0       795b           795b 
yellow open   box3     5   1          7            0       64kb           64kb 
yellow open   bong     5   1          0            0       650b           650b 
yellow open   box2     5   1       3285            0        1mb            1mb 
yellow open   box      5   1      29861            0      6.6mb          6.6mb 
yellow open   store    5   1          6            0     21.2kb         21.2kb 
yellow open   tmon2    5   1          0            0       795b           795b 
```

5개로 분리되어 저장되어 있고 복제본은 1개 그리고 데이터 갯수는 0으로 확인됩니다.