## 사용자 자기소개서 입력의 소제목 생성

| Method | Path | 
| ------ | ------ | 
| POST | /generative-model/title | 

### Request Body

| Name | Description | Type |
| ------ | ------ | ------ |
| input | 사용자 자기소개서 입력 | String |  

### Response Body

| Name | Description | Type |
| ------ | ------ | ------ |
| generated_title | 생성된 소제목 | List |  

#### Success

```json
{
    "generated_title": [
        "책임감과 리더십을 경험하다",
        "아버지께 현장 업무를 참관한 적이 있습니다.",
        "리더의 책임감과 리더십을 위해",
        "책임감을 리더십으로 이끌다",
        "책임감과 리더십의 중요성"
    ]
}
```

#### Postman Test

![generated_title](https://user-images.githubusercontent.com/62024470/194857129-580eeacd-0c6d-481d-8b19-2abe2ef32890.PNG)
