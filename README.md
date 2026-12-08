# Doppel 배포

Doppel 사이트(`https://jhks24.github.io/doppel-releases/`)와 설치 파일이 있는 곳입니다. 사이트 원본은 비공개 `JHKS24/doppel-site`에 있고, 그쪽 `publish.sh`가 이 저장소를 고칩니다. 여기서 직접 고치지 않습니다.

## 채널

| 채널 | 고르는 판 |
|---|---|
| 안정 | 시험판(prerelease)이 아닌 릴리스 중 가장 높은 판 |
| 최신 | 시험판을 포함한 모든 릴리스 중 가장 높은 판 |

사이트의 다운로드 칸과 Mac 앱의 자동 업데이트가 같은 규칙으로 이 저장소의 릴리스를 읽습니다. Mac 앱은 판이 낮아지는 쪽으로는 바꾸지 않습니다.

## 올리는 방법 (맥북)

1. 태그는 `v` 뒤에 숫자 판(`v0.5.38`)으로 씁니다.
2. 파일 이름은 `.dmg`와 `.apk`로 끝나게 합니다. dmg 안의 Doppel.app은 지금 설치본과 같은 인증서로 서명합니다. 다르면 Mac 앱이 업데이트를 받지 않습니다.
3. 최신 채널로 내기:

   ```bash
   gh release create v0.5.38 Doppel-0.5.38.dmg Doppel-0.5.38.apk --repo JHKS24/doppel-releases --prerelease --title "Doppel 0.5.38" --notes-file notes-0.5.38.md
   ```

   `notes-0.5.38.md`가 변경점입니다. `## 새 기능`, `## 고친 점` 제목과 `- ` 목록으로 씁니다. 사이트의 변경점 페이지(`releases.html#v0.5.38`)와 Mac 앱의 업데이트 안내 창이 이 글을 그대로 보여 줍니다. 고치려면 `gh release edit v0.5.38 --repo JHKS24/doppel-releases --notes-file notes-0.5.38.md`.

4. 써 보고 괜찮으면 안정 채널로 올리기:

   ```bash
   gh release edit v0.5.38 --repo JHKS24/doppel-releases --prerelease=false --latest
   ```
