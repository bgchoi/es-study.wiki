## 인덱스 색인

bong이라는 인덱스의 type이 city인 문서를 저장 해보도록 하겠습니다.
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

문서 생성전 index를 생성해야 하는 강제는 없습니다. 아래는 생성과 동시에 문서를 저장하는 예입니다.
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
내용에서 found는 검색 유무 이며 _source가 검색된 문서의 json 데이터 결과 값입니다.