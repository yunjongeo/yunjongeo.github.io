# 홈페이지 수정 방법

- `index.md` 첫 화면 (소개, 논문, 정책 브리프)
- `teaching.md` 강의
- `fred.md` FRED at a glance
- `korea.md` 한국경제
- `_layouts/default.html` 디자인과 메뉴
- `photo.jpg` 사진

CV와 국문 논문은 Dropbox 파일로 연결됩니다. 링크 끝을 `raw=1`로 두면 PDF가 바로 열립니다.

파일을 열고 연필 아이콘을 눌러 고친 뒤 Commit changes를 누르면 몇 분 안에 반영됩니다.

## 논문 추가

아래를 복사해 `index.md`의 `## Publications` 바로 아래에 붙이고 내용을 바꿉니다. 논문 사이에는 빈 줄을 한 줄 둡니다.

```
### 논문 제목
with [공저자](https://공저자-홈페이지)
*학술지*, 10(2), March 2027
[Journal](https://doi.org/...) · [Code](https://github.com/...)
```

각 파일 맨 위의 `---` 사이에 있는 부분은 지우지 마세요.
