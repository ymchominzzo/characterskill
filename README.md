# characterskill

캐릭터셋을 `.md` 상태로 두고 이벤트선 위에 올리는 스킬 팩. 성격·행동·말투는 고정 설정이 아니라 가중치 벡터이며, 사건이 가중치를 이동시킨다. 입체적 인물은 시간 경과에 따라 다르게 표현된다.

- [character-set](character-set/SKILL.md): 캐릭터셋 .md 양식, 가중치 선언
- [event-weights](event-weights/SKILL.md): 이벤트에 의한 가중치 이동 규칙
- [background-lod](background-lod/SKILL.md): 배경 인물 LOD, 대형 이벤트 반응
- [dialogue-voice](dialogue-voice/SKILL.md): 대사 말투 선언, 인간다운 대사

원칙: 캐릭터는 설정표가 아니라 상태다. 사건 없이 성격이 바뀌면 오류, 사건이 있는데 안 바뀌어도 오류.
한계: 가중치는 선언·검출 대상이지 심리 측정이 아니다. 수치 기본값은 전부 가정이다.

## 연결점

- worldskill: 세계관 법칙이 캐릭터 가중치의 허용 범위를 정한다. 법칙 위반 성격 변화는 lint 대상.
- scenarioskill: 비트·감정선이 이벤트선을 공급한다. 이벤트 없는 가중치 이동 금지.
- affectskill: 현재 가중치 상태를 표정·신체 신호로 번역한다. 강도는 가중치 크기에서 온다.
- Choreo 군중 LOD: 배경 인물 층 배정(근경 60 개별, 중경 집계, 원경 밀도)과 같은 구조.
- 판정 결과는 공통 `verdict/1` 스키마를 쓴다: `{schema, tool, passed, lint:[{rule, ok, severity, detail, line?}], errors, warnings}`. severity는 SARIF 2.1.0의 `error|warning|note|none`만 쓴다(`warn` 금지).

## 추적·컴파일·검수 경계 (2026-12-18 보강)

- 가중치 수치는 생성 모델에 그대로 던지지 않는다. choreo `prompt_compile`이 행동 묘사로 번역하고, 구간으로 뭉개진 정밀도는 `unsupported` 손실 기록에 남는다.
- 공통: `trace/1` ID(`beat:>shot:>dsl:>frame:>check:`)로 단계 연결, `line`은 힌트일 뿐이다. 재현 메타데이터에는 모델·시드와 함께 스킬 팩 커밋 해시(`skill_packs: repo@<40자리 hex>`)를 기록하고 canvaslint가 검사한다.
- 선언→프롬프트 번역은 choreo `prompt_compile` 층이 맡고, 번역 손실은 `unsupported`로 기록한다. 생성 후 검수는 framecheck 프록시(팔레트·OCR·해상도·색상 마스크 접촉/관통/대형 점유)까지이며, 못 재는 구간은 `human_review`로 표시해 사람 눈이 메운다. 검출→재생성은 자동 루프가 아니라 결정 단계다.

## License

PolyForm Noncommercial License 1.0.0. Noncommercial use only.
Commercial use is permitted only with a K-Prompt purchase receipt and prior written permission from the copyright holder.
상업 이용은 k-prompt 구매 영수증이 있고 저작권자 서면 허가를 받은 경우에만 가능하다. See [LICENSE](LICENSE).
