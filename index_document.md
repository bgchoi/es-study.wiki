## 인덱스 색인

* 클러스터 환경에서의 문서 생성 및 삭제 플로우 
<!--- <kbd> ![문서 생성&삭제 ](https://github.com/bgchoi/es-study/blob/master/images/update_delete.png) </kbd> 
--->
![문서 생성&삭제 ](https://github.com/bgchoi/es-study/blob/master/images/update_delete.png)

> 1. 클라이언트에서 node 1에게 document에 대한 생성/인덱싱/삭제 요청을 한다 <br />
> 2. node 1(requesting node)은 document의 _id 값으로 라우팅을 계산하여 shard 0에 대한 document임을 인식한 후, primary shard 0가 위치한 node 3으로 요청을 포워드한다. <br />
> 3. node 3에서 primary shard에 대한 처리가 끝나면, replica가 위치한 node 1과 node 2로 새로운 document와 함께 reindex 요청을 동시에 포워드한다. <br />
> 4. 모든 replica에서 처리 success 응답을 node 3으로 보내면, node 3은 requesting node(node 1)로 success 응답을 보낸다. <br />
> 5. node 1은 클라이언트에게 success 응답을 보낸다 <br />

<br /> <br />
bong이라는 인덱스의 type이 city인 문서를 저장 해보자 <br/>

_예) ${INDEX}/${TYPE}/${DocumentID}_
```
curl -XPUT 'localhost:9200/bong/city/1?pretty&pretty' -d'
{
  "name": "John Doe"
}'
```

응답 결과 

```
{
    "_index": "bong",
    "_type": "city",
    "_id": "1",
    "_version": 1,
    "_shards": {
        "total": 2,
        "successful": 1,
        "failed": 0
    },
    "created": true
}
```
<br />
<br />

문서 생성전 index를 꼭 생성해야 하는 강제성은 없습니다. 인덱스가 없다면 생성과 동시에 문서를 생성합니다.
```
localhost:9200/bong/addr/1?pretty&pretty
```

결과 
```
{
    "_index": "bong",
    "_type": "addr",
    "_id": "1",
    "_version": 1,
    "_shards": {
        "total": 2,
        "successful": 1,
        "failed": 0
    },
    "created": true
}
```

생성한 문서 조회 하는 방법입니다. 
```
curl -XGET 'http://localhost:9200/bong/addr/1?pretty&pretty'

```

응답 결과 입니다. 
```
{
  "_index" : "bong",
  "_type" : "addr",
  "_id" : "1",
  "_version" : 1,
  "found" : true,
  "_source" : {
    "name" : "John Doe Addr"
  }
}
```
found는 검색 유무 이며 _source가 검색된 문서의 json 데이터 결과 값입니다.