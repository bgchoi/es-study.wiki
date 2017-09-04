## 집계 
모든 집계(aggregation)은 하나의 buckets과 여러개의 metrics로 조합된다. 

* buckets <br />
기준을 만족하는 document집합 

* metrics <br />
알고 싶은 정보 (buckets에 포함된 document에 대한 statistics 정보)

```
SELECT count(color) , max(no) -- 1
FROM table
GROUP BY color -- 2
```
> 1는 metrics로 평가됨 <br/>
> 2는 buckets로 평가됨

더미 데이터 생성 
```
POST /cars/transactions/_bulk
{ "index": {}}
{ "price" : 10000, "color" : "red", "make" : "honda", "sold" : "2014-10-28" }
{ "index": {}}
{ "price" : 20000, "color" : "red", "make" : "honda", "sold" : "2014-11-05" }
{ "index": {}}
{ "price" : 30000, "color" : "green", "make" : "ford", "sold" : "2014-05-18" }
{ "index": {}}
{ "price" : 15000, "color" : "blue", "make" : "toyota", "sold" : "2014-07-02" }
{ "index": {}}
{ "price" : 12000, "color" : "green", "make" : "toyota", "sold" : "2014-08-19" }
{ "index": {}}
{ "price" : 20000, "color" : "red", "make" : "honda", "sold" : "2014-11-05" }
{ "index": {}}
{ "price" : 80000, "color" : "red", "make" : "bmw", "sold" : "2014-01-01" }
{ "index": {}}
{ "price" : 25000, "color" : "blue", "make" : "ford", "sold" : "2014-02-12" }
```

집계 쿼리 전문 
(컬러로 그룹핑을 하여 그룹핑 갯수을 출력하라~)
```
GET /cars/transactions/_search
{
    "size" : 0, // count 조회 타입으로 
    "aggs" : {  --> 1
        "popular_colors" : {  --> 2
            "terms" : {  -->3
              "field" : "color"
            }
        }
    }
}
```
SQL로 변환한다면 아래와 같다.
```
select color, 
avg(price) as avg_price
from cars
group by color

```

응답 결과 
```
{
...
   "hits": {
      "hits": [] 
   },
   "aggregations": {
      "popular_colors": { 
         "buckets": [
            {
               "key": "red", 
               "doc_count": 4 
            },
            {
               "key": "blue",
               "doc_count": 2
            },
            {
               "key": "green",
               "doc_count": 2
            }
         ]
      }
   }
}
```