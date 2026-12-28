# SODA-C1

주소: https://sophiadeutschakademie.github.io/SODA-C1/ (학습 포탈의 「학습 진행하기」에서 엽니다)

Sophia Deutsch Akademie C1 과정 웹앱입니다. 챕터 2개가 비밀번호로 잠겨 있습니다.

- `index.html`: 챕터 목록과 설정만 있습니다. 화면과 동작은 네 과정(A2 · B1 · B2 · C1)이 함께 쓰는 [SODA-LERNPORTAL의 kurs/ 폴더](https://github.com/SophiaDeutschAkademie/SODA-LERNPORTAL/tree/main/kurs)에 있습니다.
- `NN text.bin`: 잠긴 챕터 본문. `NN lehrer.bin`: 선생님용 Explikation 자료(직역 · 번역 · 낱말 설명, 본문과 같은 비밀번호로 잠금). `NN notiz.bin`: 선생님용 수업 노트 PDF(같은 비밀번호로 잠금). 나머지 `NN ….bin`은 음원입니다.
- 챕터 비밀번호와 잠금을 푼 본문은 저장소에 올리지 않습니다.

잠긴 파일의 형식, 챕터 본문의 구성, 챕터를 고치거나 더하는 방법은 [kurs/README.md](https://github.com/SophiaDeutschAkademie/SODA-LERNPORTAL/blob/main/kurs/README.md)에 있습니다. 챕터를 다시 잠글 때는 같은 비밀번호와 같은 salt를 쓰고 iv만 새로 만듭니다. Explikation의 문장을 고치면 `NN lehrer.bin`도 함께 고치고 수업 노트 PDF도 다시 만듭니다.
