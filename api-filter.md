
## 필터링 

검색 결과를 가지고 다시 필터링을 하는 것을 말합니다. 

아래 예제는 모든 문서를 조회 하되 balance항목이 20000 < ? < 30000 경우로 필터링을 한 것입니다. 
```
curl -XPOST 'localhost:9200/bank/_search?pretty' -d'
{
  "query": {
    "bool": {
      "must": { "match_all": {} },
      "filter": {
        "range": {
          "balance": {
            "gte": 20000,
            "lte": 30000
          }
        }
      }
    }
  }
}'
```
> match_all 전체를 검색하되 필드가 balance값이 20000보다 크고 gte 30000보다 작은 lte  내용으로 필터일 하라 