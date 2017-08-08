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
curl -XPUT 'localhost:9200/twitter?pretty' -d'
number_of_shards: 3
number_of_replicas: 2
'

방법3)
curl -XPUT 'localhost:9200/twitter?pretty' -d'
{
    "settings" : {
        "number_of_shards" : 3,
        "number_of_replicas" : 2
    }
}'

``````````````````
> 기본 설정값은 아래와 같으며  위 내용은 twitter 인덱스를 3개로 나눠서 저장하며 각각 2개씩 복제본을 가지는 설정이다.
> number_of_shards : default : 5 
> number_of_replicas : default 

처리 응답결과는 아래와 같다.

``````````````````
{
  "acknowledged" : true,
  "shards_acknowledged" : true
}

``````````````````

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
