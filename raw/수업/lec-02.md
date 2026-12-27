# Solar 첫 호출과 AI 개론

## API와 API 키
- API(Application Programming Interface): 프로그램끼리 정해진 모양으로 요청하고 응답받는 창구
- API 키: 누가 요청했는지 확인하고 요금을 매기는 값.

## 파이썬 최소 문법
- 변수
    ```Python
    model = "solar-mini-4"
    ```
- 리스트와 딕셔너리
    ```Python
    messages = [{"role": "user", "content": question}]
    print(messages[0]["role"])
    print(messages[0]["content"])
    ```
- 함수
    ```Python
    def ask(question, model="solar-mini-4"):
        messages = [{"role": "user", "content": question}]
        answer = result["choices"][0]["message"]["content"]
        return answer
    ```

## LLM 답변 생성 원리와 답변 조절
- LLM(Large Language Model): 대형 언어 모델. LLM은 지금까지의 글 전체를 보고 다음 토큰 하나를 고르는 일을 EOS 토큰이 나올때까지 반복합니다.
- 토큰: 토큰은 LLM 모델이 글을 읽고 쓰는 단위입니다.
    - 토큰은 모델마다 기준이 다르다. 한글자일수도 있고 한 단어 일수도 있다.
- EOS(End of Sequence): 종료 토큰
- Temperature: 덜 유력한 토큰이 뽑힐 가능성
    - Temperature값이 0에 가까울 수록 일관된 답변을 합니다.
    - Temperature값이 2에 가까울 수록 다양한 답변을 합니다.
- max_tokens: 답 길이의 상한을 토큰 수로 정하는 값입니다.
    - 응답의 finish_reason 값은 답이 끝난 이유입니다.
- 추론과 reasoning_effort
    - 추론: LLM을 출력을 다시 입력으로 넣어 몇번 더 답을 도출하는 행위
    - reasoning_effort: Low, Medium, High 등 추론 수준

## 토큰과 비용
- 요금은 입력 토큰 * 입력 단가 + 출력 토큰 * 출력 단가
    ```
    요금 = 입력 토큰 * 입력 단가 + 출력 토큰 * 출력 단가
    ```
- 토큰은 글자수와 같지 않고 언어마다 다름

## 메시지의 역할과 시스템 프롬프트
- 메시지의 역할: 각 메시지의 role에 넣는 값으로, 시스템 지시인지 사용자의 말인지 모델의 답인지 나타냄.
    - system: 시스템 프롬프트. 개발자가 미리 적은 지시
    - user: 사람이 보낸 말
    - assistant: 모델이 만든 답

## 싱글턴과 멀티턴
- 싱글턴: 모델이 이전 대화를 입력으로 다시 넣지 않고 1회성으로만 답변
- 멀티턴: 모델이 이전 대화를 입력으로 넣어 이전 대화 내용도 같이 고려하여 답변
- 컨텍스트: 모델이 입력으로 받는 데이터 전부
- 컨텍스트 창(Context Window): 모델이 한번 호출에서 받을 수 있는 토큰의 한도. 보낸 글과 받을 글을 합쳐 셈.

## 환각과 한계
- 환각: 사실이 아닌 내용을 그럴듯하게 답변하는 것을 말함. 사실 확인없이 다음 토큰을 계속 만들어내기 때문에 발생합니다.
    - 없는 말 지어내기
    - 학습 시점 이후의 답변을 하지 못함
    - 계산과 최신정보의 한계
- 편향: 학습데이터의 치우침이 모델의 답변에 나타나는 것을 말함.
