## 사용자 자기소개서 입력의 다음 문장 생성

| Method | Path | 
| ------ | ------ | 
| POST | /generative-model/next-sentence | 

### Request Body

| Name | Description | Type |
| ------ | ------ | ------ |
| input | 사용자 자기소개서 입력 | String |  

### Response Body

| Name | Description | Type |
| ------ | ------ | ------ |
| generated_next_sentence | 생성된 다음 문장 | List |  

#### Success

```json
{
    "generated_next_sentence": [
        "방학 때에는 대학교 내 실험실을 방문하여 동아리 회원들과 스터디 활동을 진행했습니다.",
        "다양한 팀 프로젝트에서 팀장을 맡아 협업하고 성과를 내는 방법을 배울 수 있었습니다.",
        "실험 설계 동아리 활동을 통해 의사소통 능력을 기를 수 있었습니다.",
        "이를 통해 리더십과 협업 능력 및 의사소통 능력을 키웠습니다.",
        "학생회 행사 때면 늘 동기와 다 함께 참여했고 총 3대의 안전 장치를 관리했습니다."
    ]
}
```

#### Postman Test

![generated_next_sentence](https://user-images.githubusercontent.com/62024470/194852897-0cf45a53-9155-411b-a4fb-6a336402aaec.PNG)