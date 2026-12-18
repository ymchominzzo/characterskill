# character-set — 캐릭터셋 .md 상태 양식

캐릭터 1명 = 파일 1개. 설정 나열이 아니라 현재 상태 스냅샷이다.

## 양식

```markdown
# {이름}
role: protagonist|supporting|background
lod: near|mid|far

## 가중치 (0.0~1.0, 합 고정 아님)
- 성격: {축이름: 값}        # 예: 신중 0.7, 충동 0.3 (대립축 쌍으로)
- 행동: {경향: 값}          # 예: 회피 0.6, 대면 0.4
- 말투: {특성: 값}          # dialogue-voice 참조

## 고정층 (사건으로 안 바뀜)
- 출신·직업·신체·세계관 법칙상 제약

## 관계 가중치
- {상대}: trust 0.0~1.0, esteem, antagonism

## 이력
- {이벤트 id}: {축} {이전}->{이후} (사유)
```

## 규칙

- 성격 축은 대립 쌍으로 선언한다. 한쪽만 있으면 이동 방향을 판정할 수 없다.
- 고정층과 가중치층을 분리한다. 성격심리학의 안정적 성향층과 맥락 발현층 구분에 대응한다.
- 관계 가중치는 인물 쌍마다 따로 둔다. 전역 호감도 금지.
- 이력 없는 가중치 변경 금지. 모든 이동은 이벤트 id를 단다.

## lint 후보 (verdict/1)

- `weight_without_event`: 이력 없는 가중치 변경 (error)
- `axis_unpaired`: 대립축 없는 성격 선언 (warning)
- `fixed_layer_mutated`: 고정층이 사건으로 변경됨 (error)

## 출처

- Song et al. 2026, ARCANE: 캐릭터 아크를 심리 축 위 단계 궤적으로 표현, McAdams 성향층/발현층 구분. https://sapiensq.com/research/posts/arcane-2026
