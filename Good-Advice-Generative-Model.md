## 사용자 자기소개서 입력의 좋은점 생성

| Method | Path | 
| ------ | ------ | 
| POST | /generative-model/good-advice | 

### Request Body

| Name | Description | Type |
| ------ | ------ | ------ |
| input | 사용자 자기소개서 입력 | String |  

### Response Body

| Name | Description | Type |
| ------ | ------ | ------ |
| generated_good_advice | 생성된 좋은점 | List |  

#### Success

```json
{
    "generated_good_advice": [
        "아버지께서 업무에서 중요하게 생각하는 점과 직무의 특성을 잘 파악해서 지원한 점 좋습니다. 자신이 무엇을 배우고 어떤 것을 준비하였는지에 대해서 언급하며 역량을 키울 수 있었다는 점이 좋습니다.",
        "성장과정은 지원자의 전공과 지원직무에 딱 들어맞는 내용입니다.",
        "지원하는 직무와 연관성이 높은 경험, 자신이 노력한 점, 잘 정리된 역량을 제시하였습니다. "
    ]
}
```

### Postman Test

![generated_good_advice](https://user-images.githubusercontent.com/62024470/194857764-dbf2c51f-e17c-49ba-a75d-5cbc8f94de79.PNG)

