## 사용자 자기소개서 입력을 요약

| Method | Path | 
| ------ | ------ | 
| POST | /summary-model/answer | 

### Request Body

| Name | Description | Type |
| ------ | ------ | ------ |
| input | 사용자 자기소개서 입력 | String |  

### Response Body

| Name | Description | Type |
| ------ | ------ | ------ |
| summarized_answer | 요약된 문장 | List |  

#### Success

```json
{
    "summarized_answer": [
        "아버지께서는 생산 관리 업무에서 팀장을 맡고 계셨습니다.",
        "2가지의 역량 생산 기술 직무에 지원하기 위해 생산 기술 및 관리 부서에서 활동하는 선배 및 현직자와 인터뷰를 진행한 적이 있습니다.",
        "그 인터뷰를 통해 이 직무를 위해서는 업무의 사전적 지식과 안전사고 대비 능력 그리고 대인관계 능력 및 리더십이 중요하다는 것을 깨달았고 이 2가지 역량을 키우기 위해 노력했습니다."
    ]
}
```

#### Postman Test

![summarized_answer](https://user-images.githubusercontent.com/62024470/194860552-a0e49ad3-4e7b-4d69-961c-0c89d34edf4f.PNG)
