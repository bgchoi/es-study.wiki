## 클러스터 상태 확인

설치한 클러스터의 상태 정보를 확인 볼수 있습니다. 상태 정보를 확인하기 위해서는 _cat API를 사용합니다.
```
curl -XGET 'localhost:9200/_cat/health?v&pretty'

```
응답결과

```
epoch      timestamp cluster        status node.total node.data shards pri relo init unassign pending_tasks max_task_wait_time active_shards_percent 
1502683082 12:58:02  my-application yellow          1         1     45  45    0    0       45             0                  -                 50.0% 
```

클러스터 status 상세 내용은 아래와 같습니다. 
- green : 모든 기능 정상 동작
- yello : 기능은 문제 없지만 일부 복제본이 할당 되어 있지 않음(한개의 노드에서 수행시 yello로 처리됨)
- red : 데이터를 사용할 수 없음.

클러스터에 있는 노드 확인 
```
curl -XGET 'localhost:9200/_cat/nodes?v&pretty'
```

출력 결과 
```
host      ip        heap.percent ram.percent  load node.role master name      
127.0.0.1 127.0.0.1            3          57 -1.00 d         *      Ani-Mator 
```

Ani-Mator 라는 이름의 노드가 클러스터에 구성되어 있다고 알려주고 있다.