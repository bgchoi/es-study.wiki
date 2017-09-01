색인 시 특정 shard로 색인을 하여 검색시 지정된 shard로 검색을 할수 있도록 하는 기능으로 <br/>
검색 시 지정한 path 를 query 에 주어 분산된 indices 를 모두 검색 하지 않고 지정된 indices 만 검색하므로 속도가 향상된다.<br />
```(단 routing field 는 store yes, index not_analyzed 로 설정 되어야 함)```

* 라우팅 설정 정보가 추가된 인덱스 생성하기

```
$ curl -XPUT 'localhost:9200/school?pretty' -d '{
    "mappings": {
        "students": {
            "_routing": {
                "required": true,
                "path": "class"
            },
            "properties": {
                "class": {
                    "type": "string",
                    "index": "not_analyzed"
                },
                "name": {
                    "type": "string"
                }
            }
        }
    }
}
```

> '_routing' 설정을 보면 required 와 path 두가지 설정을 가지는데, 여기서 'path' 설정에 들어가는 값이 routing 기준이 되는 field이다 <br />
> 중요한 것은 'path' 설정에 들어간 field의 store 속성은 반드시 'true'로 해야하고 index 속성은 'not_analyzed'로 해야 한다는 것이다. 위의 예시에서 store는 기본값이 true이므로 생략하였고, index  속성은 'not_analyzed'로 설정하였다.

