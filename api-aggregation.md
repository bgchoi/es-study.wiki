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