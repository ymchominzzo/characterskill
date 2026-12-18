# dialogue-voice — 대사 말투 선언

인간이 할 법한 대사는 말투 선언에서 나온다. 영상 대사는 짧으므로 선언으로 잡기 쉽다.

## 말투 선언 항목

- 어휘 풀: 직업·계층·지역에서 오는 단어, 금지 어휘(절대 안 쓰는 말)
- 문장 길이 분포: 짧게 끊는지, 길게 늘이는지, 평균과 변동
- 격식 기준선과 이동 범위: 누구 앞에서 어떻게 바뀌는지
- 습관 표현 2~3개: 말버릇, 즐겨 쓰는 비유
- 회피 방식: 모른다고 하는지, 농담으로 넘기는지, 침묵하는지
- 압박 시 변화: 몰리면 빨라지는지, 조용해지는지

## 규칙

- 이름 가리고 읽어도 누가 말하는지 구분돼야 한다. 구분 안 되면 말투 선언 부족이다.
- 대사는 정보 전달이 아니라 행동이다. 상대 상태를 바꾸려는 전술로 선언한다.
- 말투 가중치도 이벤트로 이동한다. 지위 변화, 관계 변화가 격식·어휘를 민다.
- 사투리·억양은 표기 과잉 금지. 리듬과 어휘로 구분한다.

## lint 후보 (verdict/1)

- `voice_indistinguishable`: 두 캐릭터 말투 선언이 사실상 동일 (warning)
- `forbidden_vocab_used`: 금지 어휘 사용 (error)
- `exposition_dialogue`: 둘 다 아는 사실을 설명하는 대사 (warning)

## 출처

- idiolect(개인 언어 습관) 구성 요소와 이름 가리기 테스트: https://dunia.gg/blog/how-to-write-realistic-dialogue
- 대사=행동, 서브텍스트, 전술 전환: https://www.agskills.dev/hoodini/ai-agents-skills/director?file=references%2F23-dialogue-subtext-voice.md
