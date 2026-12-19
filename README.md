# PDF → Markdown 자동 변환기

PDF를 `pdf/` 폴더에 올리기만 하면, 1~2분 뒤 `markdown/` 폴더에 마크다운(.md) 파일이 생겨요.
변환은 마이크로소프트가 공개한 무료 오픈소스 도구 [MarkItDown](https://github.com/microsoft/markitdown)이 해요.

## 왜 마크다운으로 바꾸나요?

Claude, ChatGPT 같은 AI에 PDF를 그대로 올리면 페이지마다 **글자 + 페이지 이미지**를 같이 읽어요.
Claude 공식 문서 기준으로 한 페이지에 글자만 1,500~3,000토큰, 이미지로 최대 1,568토큰이 더 붙어요.
마크다운은 글자만 남기니까 토큰이 크게 줄고, 표와 제목 구조가 살아 있어서 답도 더 정확해져요.

## 사용법 (3단계, 설치 없음)

1. 이 페이지 오른쪽 위 **Use this template → Create a new repository** 를 눌러 내 저장소로 복사해요.
2. 내 저장소에서 `pdf` 폴더로 들어가 **Add file → Upload files** 로 PDF를 올리고 **Commit changes** 를 눌러요.
3. 1~2분 뒤 `markdown` 폴더를 열면 같은 이름의 `.md` 파일이 있어요. 열어서 **Download raw file** 로 받거나 내용을 복사해 AI에 붙여 넣으면 돼요.

진행 상황은 저장소 위쪽 **Actions** 탭에서 볼 수 있어요. 초록 체크가 뜨면 완료예요.

## 알아두면 좋은 점

- 하위 폴더도 그대로 따라가요. `pdf/강의/1주차.pdf` → `markdown/강의/1주차.md`
- PDF를 지우면 짝이 되는 `.md` 도 다음 변환 때 같이 지워져요.
- 스캔한 이미지 PDF(글자를 드래그할 수 없는 PDF)는 글자를 뽑을 수 없어요. 글자가 선택되는 PDF에서 잘 돼요.
- 회사 기밀 문서는 저장소를 **Private** 으로 만들어서 쓰세요. 무료 계정도 Private 저장소에서 Actions를 매달 2,000분까지 쓸 수 있어요.
- Actions 탭에서 **PDF → Markdown → Run workflow** 를 누르면 전체를 다시 변환해요.

## 내 컴퓨터에서 바로 쓰고 싶다면

```bash
pip install "markitdown[pdf]"
markitdown 문서.pdf -o 문서.md
```
