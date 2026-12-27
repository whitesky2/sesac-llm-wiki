---
type: "수업"
title: "LLM 답변 조절"
description: "Temperature와 응답 길이·추론 설정"
sources:
  - id: "lec-02"
    resource: "/raw/수업/lec-02.md"
    title: "Solar 첫 호출과 AI 개론"
---

Temperature는 덜 유력한 토큰이 뽑힐 가능성과 관련됩니다. 수업 자료에서는 Temperature 값이 0에 가까울수록 일관된 답변을 하고, 2에 가까울수록 다양한 답변을 한다고 설명합니다.[^lec-02]

`max_tokens`는 답 길이의 상한을 토큰 수로 정하는 값입니다. 응답의 `finish_reason` 값은 답이 끝난 이유입니다.[^lec-02]

수업 자료에서는 추론을 LLM의 출력을 다시 입력으로 넣어 몇 번 더 답을 도출하는 행위로 설명합니다. `reasoning_effort`는 Low, Medium, High 등의 추론 수준입니다.[^lec-02]

## 관련 문서

- [LLM 답변 생성 원리](LLM_답변_생성_원리.md)
- [토큰](토큰.md)

[^lec-02]: [수업 원본](/raw/수업/lec-02.md), "Solar 첫 호출과 AI 개론".
