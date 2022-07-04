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
```json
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
```json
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
```json
FAIL (해당 값이 없을 경우)
{
  "code": 404,
  "message": "NOT_FOUND",
  "result": {
    "code": 404
  }
}
```
## 생성
```
POST /api/worker
```
* 요청
```json
JSON
{
    "workerName": "gate1"
}
```
* 응답
```json
SUCCESS
{
  "code": 201,
  "message": "CREATED",
  "result": {
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 8,
    "info": "",
    "serverStatus": 3,
    "warningStatus": 0
  }
}
```
```json
FAIL (workerName이 요청에 없을 경우)
{
  "code": 400,
  "message": "BAD_REQUEST",
  "result": {
    "code": 400
  }
}
```
## 수정
```
PUT /api/worker/:workerId
```
* 요청
```json
JSON
{
    "workerName": "gate_pass"
}
```
* 응답
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "info": "Rows matched: 1  Changed: 1  Warnings: 0",
    "serverStatus": 3,
    "warningStatus": 0,
    "changedRows": 1
  }
}
```
```json
FAIL (workerName이 요청에 없을 경우)
{
  "code": 400,
  "message": "BAD_REQUEST",
  "result": {
    "code": 400
  }
}
```
```json
FAIL (해당 값이 없을 경우)
{
  "code": 404,
  "message": "NOT_FOUND",
  "result": {
    "code": 404
  }
}
```
## 삭제
```
DELETE /api/worker/:workerId
```
* 요청
```
NONE
```
* 응답
```json
SUCCESS
{
  "code": 204,
  "message": "NO_CONTENT",
  "result": {
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "info": "",
    "serverStatus": 3,
    "warningStatus": 0
  }
}
```
```json
FAIL (해당 값이 없을 경우)
{
  "code": 404,
  "message": "NOT_FOUND",
  "result": {
    "code": 404
  }
}
```
## 근로자 승인
```
POST /api/worker/approval
```
* 요청
```json
JSON
{
    "workerId": 1,
    "terminalId": 1
}
```
* 응답
```json
SUCCESS
{
  "code": 201,
  "message": "CREATED",
  "result": {
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 4,
    "info": "",
    "serverStatus": 3,
    "warningStatus": 0
  }
}
```
```json
FAIL (workerId나 terminalId가 요청에 없을 경우)
{
  "code": 400,
  "message": "BAD_REQUEST",
  "result": {
    "code": 400
  }
}
```
```json
FAIL (해당 값이 이미 있을 경우)
{
  "code": 409,
  "message": "CONFLICT",
  "result": {
    "code": 409
  }
}
```

# Terminal

## 조회
```
GET /api/terminal
```
* 요청
```
NONE
```
* 응답
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": [
    {
      "terminal_id": 2,
      "terminal_name": "choi dong chul",
      "supervisor_supervisor_id": 1
    }
  ]
}
```
## 상세 조회
```
GET /api/terminal/:terminalId
```
* 요청
```
NONE
```
* 응답
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": [
    {
      "terminal_id": 2,
      "terminal_name": "choi dong chul",
      "supervisor_supervisor_id": 1
    }
  ]
}
```
```json
FAIL (해당 값이 없을 경우)
{
  "code": 404,
  "message": "NOT_FOUND",
  "result": {
    "code": 404
  }
}
```
## 생성
```
POST /api/termianl
```
* 요청
```json
JSON
{
    "terminalName": "gate1",
    "supervisorId": 1
}
```
* 응답
```json
SUCCESS
{
  "code": 201,
  "message": "CREATED",
  "result": {
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 6,
    "info": "",
    "serverStatus": 3,
    "warningStatus": 0
  }
}
```
```json
FAIL (terminalName, supervisorId가 요청에 없을 경우)
{
  "code": 400,
  "message": "BAD_REQUEST",
  "result": {
    "code": 400
  }
}
```
## 수정
```
PUT /api/termianl/:termianlId
```
* 요청
```json
JSON
{
    "terminalName": "gate_pass",
    "supervisorId": 1
}
```
* 응답
```json
SUCCESS
{
  "code": 200,
  "message": "OK",
  "result": {
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "info": "Rows matched: 1  Changed: 1  Warnings: 0",
    "serverStatus": 3,
    "warningStatus": 0,
    "changedRows": 1
  }
}
```
```json
FAIL (terminalName, supervisorId가 요청에 없을 경우)
{
  "code": 400,
  "message": "BAD_REQUEST",
  "result": {
    "code": 400
  }
}
```
```json
FAIL (해당 값이 없을 경우)
{
  "code": 404,
  "message": "NOT_FOUND",
  "result": {
    "code": 404
  }
}
```
## 삭제
```
DELETE /api/termianl/:termianlId
```
* 요청
```
NONE
```
* 응답
```json
SUCCESS
{
  "code": 204,
  "message": "NO_CONTENT",
  "result": {
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "info": "",
    "serverStatus": 3,
    "warningStatus": 0
  }
}
```
```json
FAIL (해당 값이 없을 경우)
{
  "code": 404,
  "message": "NOT_FOUND",
  "result": {
    "code": 404
  }
}
```
## 터미널 출입
```
POST /api/termianl/entry
```
* 요청
```json
JSON
{
    "workerd": 1,
    "terminalId": 1
}
```
* 응답
```json
SUCCESS (입장 성공시)
{
  "code": 201,
  "message": "CREATED",
  "result": {
    "enterResult": "SUCCESS",
    "logResult": {
      "fieldCount": 0,
      "affectedRows": 1,
      "insertId": 37,
      "info": "",
      "serverStatus": 3,
      "warningStatus": 0
    }
  }
}
```
```json
SUCCESS (입장 실패시)
{
  "code": 201,
  "message": "CREATED",
  "result": {
    "enterResult": "FAIL",
    "logResult": {
      "fieldCount": 0,
      "affectedRows": 1,
      "insertId": 38,
      "info": "",
      "serverStatus": 3,
      "warningStatus": 0
    }
  }
}
```
```json
FAIL (terminalName, supervisorId가 없을 경우)
{
  "code": 400,
  "message": "BAD_REQUEST",
  "result": {
    "code": 400
  }
}
```