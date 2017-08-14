## 검색 

검색을 할 경우 GET방식과 POST방식이 있습니다. 

- REST request URI의 파라미터 방식
- REST request Body 방식

검색을 위한 REST API는 _search를 사용하며 아래 예제는 box 인덱스에 있는 모든 문서를 news_seq를 오름차순으로 조회합니다.
```
http://localhost:9200/box/news/_search?q=*&sort=seq&pretty

```

응답결과 입니다.
```
{
  "took" : 114,
  "timed_out" : false,
  "_shards" : {
    "total" : 5,
    "successful" : 5,
    "failed" : 0
  },
  "hits" : {
    "total" : 29855,
    "max_score" : null,
    "hits" : [ {
      "_index" : "box",
      "_type" : "news",
      "_id" : "1000683",
      "_score" : null,
      "_source" : {
        "id" : "1000683",
        "title" : "새 집서 친정 만나는 LG 차우찬",
        "seq" : "1000683",
        "owner" : "ASIAE"
      },
      "sort" : [ "1000683" ]
    }, {
      "_index" : "box",
      "_type" : "news",
      "_id" : "1000685",
      "_score" : null,
      "_source" : {
        "id" : "1000685",
        "title" : "고농도 미세먼지 발생 시 공공부문 차량2부제",
        "seq" : "1000685",
        "owner" : "ASIAE"
      },
      "sort" : [ "1000685" ]
    }]
  }
}
```
응답 결과를 세부적으로 확인해 보겠습니다. 
> - took - Elasticsearch가 검색을 수행하는데 걸린 밀리초 단위의 시간입니다. <br />
> - timed_out - 검색이 시간초과 발생하였는지 여부 <br />
> - _shards - 검색에 사용된 파편의 개수, 검색이 성공 또는 실패한 파편의 개수 <br />
> - hits - 검색결과 <br />
> - hits.total - 검색조건에 일치하는 문서의 개수 <br />
> - hits.hits - 실제 검색된 문서 목록 (기본값은 최초 10개 문서) <br /> 
> - sort - 결과의 정렬 속성(없을 경우 score 항목을 사용) <br />
> - _score - 검색 질의에 얼마나 조건에 맞는지에 대한 수치입니다(높을수록 정확함) <br />

