# Worker

## 조회
```
GET /api/worker
```
* 요청
```
NONE
```
* 응답
```
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": [
    {
      "worker_id": 2,
      "worker_name": null
    },
    {
      "worker_id": 3,
      "worker_name": "choi dong chul"
    },
    {
      "worker_id": 5,
      "worker_name": "donchoi"
    },
    {
      "worker_id": 6,
      "worker_name": "donchoi"
    }
  ]
}
```
## 상세 조회
```
GET /api/worker/:workerId
```
* 요청
```
NONE
```
* 응답
```
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": [
    {
      "worker_id": 2,
      "worker_name": null
    }
  ]
}
```
```
FAIL (해당 값이 없을 경우)
{
  "code": 404,
  "message": "NOT_FOUND",
  "result": {
    "code": 404
  }
}
```
