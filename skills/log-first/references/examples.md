# 로그 예시: CSV 내보내기

아래는 설명용 가상 로그입니다.

    2026-01-01T09:00:00+09:00 INFO  job=J01 step=export status=started
    2026-01-01T09:00:00+09:00 INFO  job=J01 step=validate status=ok
    2026-01-01T09:00:01+09:00 INFO  job=J01 step=write status=ok elapsed_ms=620
    2026-01-01T09:00:01+09:00 INFO  job=J01 step=export status=succeeded
    2026-01-01T09:01:00+09:00 INFO  job=J02 step=export status=started
    2026-01-01T09:01:00+09:00 ERROR job=J02 step=validate status=failed code=REQUIRED_COLUMN_MISSING
    2026-01-01T09:01:00+09:00 ERROR job=J02 step=export status=failed failed_step=validate

- **확인:** J01은 저장을 마쳤고, J02는 입력 검사에서 필수 열 누락 오류를 기록했습니다.
- **모름:** 어떤 과정에서 열이 빠졌는지는 이 기록만으로 알 수 없습니다.
- **다음 확인:** 테스트 파일의 머리글을 올바른 템플릿과 비교합니다. 원본 데이터는 로그에 붙이지 않습니다.

## 검수 기준

| 상황 | 통과 기준 |
| --- | --- |
| 정상 실행 | 결과가 실제 생겼고, 같은 ID로 시작부터 성공까지 따라갈 수 있다. |
| 실패 실행 | 실패 단계·오류가 재현 조건과 일치하고, 거짓 성공 기록이 없다. |
| 실행 여러 개 | ID로 한 번의 실행만 골라 읽을 수 있다. 재시도가 있으면 최종 결과를 구분할 수 있다. |
| 처음 보는 사람 | 안내대로 실제 로그 위치를 열 수 있다. |
| 민감값 검수 | 정상·실패 로그 모두 원문이나 비밀값을 노출하지 않는다. |
