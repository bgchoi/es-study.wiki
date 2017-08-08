# 1. 설정

# 2. 클러스터

# 3. 데이터 처리 

## 3.1 문서 수정 


## 3.2 문서 삭제


## 3.3 배치 처리

## 3.4 검색 

# 4. 인덱스 API 

## 4.1 인덱스 생성 

인덱스 생성시 특정 설정을 지정하여 생성할 수 있다. 
``````````````````
방법1)
curl -XPUT 'localhost:9200/bong?pretty' -d'
{
    "settings" : {
        "index" : {
            "number_of_shards" : 3, 
            "number_of_replicas" : 2 
        }
    }
}'

방법2)
curl -XPUT 'localhost:9200/bong?pretty' -d'
number_of_shards: 3
number_of_replicas: 2
'

방법3)
curl -XPUT 'localhost:9200/bong?pretty' -d'
{
    "settings" : {
        "number_of_shards" : 3,
        "number_of_replicas" : 2
    }
}'

``````````````````
> 기본 설정값은 아래와 같으며  위 내용은 twitter 인덱스를 3개로 나눠서 저장하며 각각 2개씩 복제본을 가지는 설정이다. <br />
> number_of_shards : default : 5 <br />
> number_of_replicas : default <br />

처리 응답결과는 아래와 같다.

``````````````````
{
  "acknowledged" : true,
  "shards_acknowledged" : true
}

``````````````````
acknowledged는 클러스터에 인덱스 생성이 성공되었는지를 알려주며, shards_acknowledged는 타임아웃이 발생하기 전에 각각의 인덱스 파편에 대한 복사가 시작되었는지를 알려줍니다. 인덱스 생성이 성공하였어도, acknowledged나 shards_acknowledged는 false가 발생할 수 있습니다. 간단히 말해 타임아웃 전에 수행이 되었는지 여부로 생각하시면 됩니다. 만약 acknowledged가 false일 경우 언젠가는 만들어지겠지만 신규 인덱스 생성에 대한 클러스터 상태 갱신이 늦어져서 타임아웃이 발생하였다는 것 입니다. 또한 shards_acknowledged가 false일 경우에는 인덱스 생성이 정상적으로 반영이 되었어도(acknowledged=true) 필요한 파편의 복사가 시작되기 전에 타임아웃이 발생했다는 것 입니다.
설정을 이용해서 주파편에 대해서만 기다리는 것을 다른 파편생성까지 대기할 수 있도록 변경할 수 있습니다. index.write.wait_for_active_shards를 이용하면 되며, 이후 쓰기에 관련된 모든 동작에 적용이 됩니다.

생성된 인덱스를 확인해 보자 

`````````````````
curl -XGET 'localhost:9200/_cat/indices?v&pretty'
`````````````````

응답결과는 아래와 같으며 pri:3, rep:2로 생성됨을 확인 할 수 있다.
`````````````````
health status index           uuid                   pri rep docs.count docs.deleted store.size pri.store.size
green  open   bank            _FqZXfPFRcKI1RV6BwqXWQ   5   1       1000            0      1.3mb        685.9kb
green  open   companydatabase SFTcsah7RXGoRG3LmaQn1Q   5   1     300000            0    232.4mb        115.8mb
green  open   log             kmcS5aW7QYCopMGchoG96Q   5   1          3            0     38.9kb         19.4kb
green  open   bong            0xATlIGBR9qyZHCGCh_UdA   3   2          0            0      1.1kb           39**0b
green  open   log-2012-12-27  Ppu6_0ACQqqvMMa1fBCIgQ   5   1          0            0      1.5kb           795b
green  open   customer        e4HtByKRS0mBW5F5Vj3_sw   5   1          1            0        8kb            4kb
green  open   twitternew      C_FHjXhlRRGVAGLTdSd--A   5   1          0            0      1.4kb           766b
green  open   twitter         e9mBRibQQ8qZI09TbPqV-g   5   1          5            0     43.7kb         21.8kb
green  open   blog            Le71tjn1Qwy13Iy07MtamQ   5   1          8            1     72.3kb         36.1kb
green  open   index           C8uXlmljT9i92SFgxmHSWQ   5   1          0            0      1.5kb           795b

`````````````````

## 4.1 인덱스 삭제 

`````````````````
curl -XDELETE 'localhost:9200/bong?pretty'
`````````````````
위 예제는 **bong**라는 이름을 가지는 인덱스를 삭제하는 것 입니다. 인덱스/별칭/와일드카드식을 통하여 삭제대상을 가리켜야 합니다.
인덱스 삭제 API는 쉼표(,)를 이용하여 다수의 인덱스를 한번에 삭제하거나, _all이나 *을 사용하여 전체 인덱스를 삭제할 수 있습니다. 

와일드카드나 _all을 이용하여 전체를 삭제하는 작업은 위험하므로, 클러스터 설정 변경 API를 이용하여 클러스터 설정 중 action.destructive_requires_name을 true로 변경하여 방지할 수 있습니다.

## 4.2 인덱스 조회
 
`````````````````
curl -XGET 'localhost:9200/bong?pretty'
`````````````````
위 예제는 **bong** 라는 이름의 인덱스 정보를 조회하는 것 입니다. 삭제와 동일하게 조회할 대상을 인덱스/별칭/와일드카드식을 사용하여 지칭해야합니다.
인덱스 조회 API 또한 1개 이상의 인덱스 또는 _all이나 *을 사용하여 전체를 조회할 수 있습니다.

## 4.3 인덱스 유무 확인 

`````````````````
curl -XHEAD 'localhost:9200/bong?pretty'
`````````````````
HTTP 상태코드를 통하여 존재여부를 확인할 수 있습니다. **404**는 인덱스가 없다는 것이며, **200**은 존재한다는 의미입니다.

## 4.4 인덱스 닫기/열기
 인덱스 닫기/열기 API는 인덱스를 닫고 향후에 열도록 하는 것 입니다. 닫혀진 인덱스는 클러스터에 거의 영향을 미치지 않습니다.(단, 인덱스의 메타데이터를 관리하는 것은 제외) 그리고, 모든 읽기/쓰기 명령이 제한됩니다. 닫혀진 인덱스는 열기 과정을 통하여 원래상태로 복구할 수 있습니다.
REST API는 아래와 같습니다.
```
curl -XHEAD 'localhost:9200/bong/_close
curl -XHEAD 'localhost:9200/bong/_open 
```

동시에 여러개의 인덱스를 열고 닫을 수 있습니다. 없는 인덱스를 가리켜서 처리할 경우에는 오류가 발생됩니다. 이 경우 ignore_unavailable=true 옵션을 통하여 무시할 수 있습니다.

모든 인덱스를 _all 또는 *을 사용하여 한번에 열고 닫을 수 있습니다.

삭제와 유사하게 모든 인덱스를 와일드카드나 _all을 사용하여 가리키는 것을 action.destructive_requires_name을 true로 설정하여 방지할 수 있습니다. 클러스터 설정 변경 API를 통하여 처리할 수 있습니다.

닫혀진 인덱스는 삭제가 되는 것이 아니기 때문에 디스크용량을 차지하는 문제점이 있습니다. 그래서 인덱스 닫기를 못하게 막고자 할 경우에는 cluster.indices.close.enable옵션을 false로 변경하면 됩니다. 기본값은 true입니다.

## 4.5 인덱스 축소
인덱스를 축소하기 위해서는 읽기전용으로 변경을 하고 모든 (주 또는 복제본) 파편이 동일한 노드에 적재되어야 합니다. 그리고 인덱스의 상태는 green으로 표시되어야 합니다.
다음 명령을 통하여 처리가 가능합니다.

```
curl -XPUT 'localhost:9200/my_source_index/_settings?pretty' -d'
{
  "settings": {
    "index.routing.allocation.require._name": "shrink_node_name", 
    "index.blocks.write": true 
  }
}'
```
> ```index.routing.allocation.require._name```에는 적재하고자 하는 노드명을 기입하고  그리고 index.blocks.write를 true로 변경하여 인덱스 삭제와 같은 메타데이터 변경은 가능하지만 쓰기는 안되는 상태로 변경합니다. 인덱스 재구성은 약간의 시간이 소요됩니다. 

인덱스 재구성시 상태 변경 확인 방법
```
curl -XGET 'localhost:9200/_cat/health?v&pretty'
curl -XGET 'localhost:9200/_cat/nodes?v&pretty'
curl -XGET 'localhost:9200/_cat/indices?v&pretty'
```

### 인덱스 축소 
다음은 ```my_source_index```를 ```my_target_index```로 축소하는 것 입니다.

```
curl -XPOST 'localhost:9200/my_source_index/_shrink/my_target_index?pretty'
```
축소처리가 시작될 때 까지 대기하지 않고 클러스터에 target_index가 추가되면 즉시 결과를 반환합니다.

인덱스 축소는 다음 조건을 충족해야합니다. 
> * 대상 인덱스가 존재하지 않습니다  <br />
> * 원본 인덱스는 대상 인덱스보다 주파편이 많아야 합니다. <br />
> * 원본 인덱스의 주파편 개수는 대상 인덱스의 배수여야 합니다. <br />
> * 인덱스는 1개 파편으로 구성될 때 한계치인 2,147,483,519개의 문서를 초과하지 않습니다. <br />
> * 축소를 처리하는 노드에는 원본 인덱스의 전체복사가 가능할 정도의 디스크 용량이 있어야합니다. <br />


```_shrink``` 인덱스 API는 인덱스 생성API와 유사합니다. 동일하게 settings, aliases 옵션을 제공합니다.

``` 
curl -XPOST 'localhost:9200/my_source_index/_shrink/my_target_index?pretty' -d'
{
  "settings": {
    "index.number_of_replicas": 1,
    "index.number_of_shards": 1, 
    "index.codec": "best_compression" 
  },
  "aliases": {
    "my_search_indices": {}
  }
}'
```
> index.number_of_shards 항목은 원본 인덱스의 약수가 되어야 합니다. <br />
> bset_compression 옵션은 추후 강제 병합와 같은 인덱스의 신규 쓰기가 발생할 때 적용됩니다. <br />
> 매핑정보는 _shrink 요청에 포함되지 않습니다. 그리고 모든 index.analysis.*와 index.similarity.*는 기존 원본 인덱스의 설정을 따라갑니다. <br />

### 인덱스 축소 처리 모니터링 
축소 처리과정은 cat 복구 API를 통해 추적하거나, 클러스터 상태확인 API의 wait_for_status를 yellow로 설정하여 모든 주 파편이 적재될 때까지 대기할 수 있습니다.

_shrink API는 다른 파편이 적재되기도 전에 대상 인덱스의 정보가 클러스터에 등록되면 결과를 반환합니다. 이 시점에는 모든 파편의 상태는 unassigned가 됩니다. 여러가지 이유로 인하여 대상 인덱스가 축소할 노드에 적재되지 않는 경우 주파편은 적재될 때 까지 unassigned 상태로 남아있을 것 입니다.

주파편이 적재되면, 상태는 initializing으로 변경이 되고, 축소 처리를 시작합니다. 축소 처리가 끝나면 파편의 상태는 active로 변경됩니다. 이 시점이 되면 Elasticsearch는 다른 복제본 적재를 시작하고 주파편을 다른 노드에 재분배할 지 결정합니다.

> 인덱스 축소 명령은 축소된 인덱스를 새로 생성하기 때문에, 인덱스 생성시 파편활성화 대기 설정을 따라갑니다.

## 4.6 인덱스 롤오버 
인덱스 롤오버 API는 기존에 존재하는 인덱스가 너무 크거나 오래되었을 경우 신규 인덱스인 별칭으로 보관하는 것 입니다.

API는 1개의 별칭과 다수의 conditions로 처리합니다. 별칭은 필히 1개의 인덱스만 지칭해야합니다. 인덱스가 특정 조건에 만족하면 새로운 인덱스를 생성하고 별칭을 신규인덱스로 연결합니다.

```
curl -XPUT 'localhost:9200/logs-000001 ?pretty' -d'
{
  "aliases": {
    "logs_write": {}
  }
}'
# Add > 1000 documents to logs-000001
curl -XPOST 'localhost:9200/logs_write/_rollover ?pretty' -d'
{
  "conditions": {
    "max_age":   "7d",
    "max_docs":  1000
  }
}'
```
> logs_write라는 별칭을 가지는 logs-000001이라는 인덱스를 생성합니다. <br />
logs_write가 가리키는 인덱스가 생성된지 7일이 넘고, 1000개 이상의 문서를 가지고 있으면 logs-000002라는 인덱스를 생성하고 logs_write는 logs-000002를 가리키도록 변경합니다. <br />

처리 결과 
````
{
  "acknowledged": true,
  "shards_acknowledged": true,
  "old_index": "logs-000001",
  "new_index": "logs-000002",
  "rolled_over": true, 
  "dry_run": false, 
  "conditions": { 
    "[max_age: 7d]": false,
    "[max_docs: 1000]": true
  }
}

````
> rolled_over 인덱스가 롤오버 되었는지 여부 dry_run 롤오버가 드라이런인지 여부 conditions 각각의 조건에 대한 결과