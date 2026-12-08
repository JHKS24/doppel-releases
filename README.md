<p align="center"><img src="assets/icon-256.png" width="128" alt="Doppel"></p>

<h1 align="center">Doppel</h1>

<p align="center">Mac에서 쓰는 갤럭시<br>폰 화면, 알림, 클립보드, 사진과 파일을 Mac에서 다뤄요.</p>

<p align="center">
  <a href="https://github.com/JHKS24/doppel-releases/releases/latest"><b>다운로드</b></a> &nbsp;|&nbsp;
  <a href="https://jhks24.github.io/doppel-releases/">사이트</a> &nbsp;|&nbsp;
  <a href="https://jhks24.github.io/doppel-releases/releases.html">버전별 변경점</a> &nbsp;|&nbsp;
  <a href="README.en.md">English</a>
</p>

## 다운로드

[최신 릴리스](https://github.com/JHKS24/doppel-releases/releases/latest)의 Assets에서 받아요.

| 기기 | 파일 | 필요 조건 |
|---|---|---|
| Mac | `Doppel-<버전>.dmg` | macOS 14 이상, Apple Silicon |
| Android 폰 | `Doppel-<버전>.apk` | Android 10 이상, 64비트 ARM. 갤럭시에서 가장 많이 시험했어요 |

Mac 앱은 새 판이 나오면 업데이트할지 먼저 묻고, **업데이트 확인**으로 직접 확인할 수도 있어요. `안정` 채널은 정식 판만, `최신` 채널은 시험판까지 받아요.

## 기능

- **폰 화면**: 폰 앱을 Mac 창으로 열고 트랙패드와 키보드로 써요. 화면 가리기를 켜면 폰 화면은 검게 가려져요.
- **알림**: 폰 알림을 Mac에서 보고 답장하고 지워요. 키워드 규칙으로 쌓이는 알림을 양쪽에서 자동으로 지워요.
- **클립보드**: 복사한 글과 이미지를 Mac과 폰 사이에 옮겨요. 인증번호 문자가 오면 복사 버튼이 떠요.
- **사진과 파일**: 최근 사진을 보고 폰의 파일을 원본 그대로 받아요.
- **문자**: SMS와 MMS를 Mac에서 읽고 보내요. 첨부파일과 듀얼 SIM도 돼요.
- **전화 (베타)**: Mac에서 전화를 받고 걸어요. 폰과 Mac을 블루투스로 연결해야 해요.
- 그 밖에 폰 소리를 Mac으로, 스크린샷, 방해 금지, 음악 제어, 폰과 Mac 서로 찾기, 은행 앱 쓸 때 디버깅 끄기, 잠자기 뒤 자동 재연결, 한국어와 English.

## 연결과 보안

- Mac과 폰을 USB나 같은 Wi-Fi로 직접 연결해요. 서버나 계정이 필요 없어요.
- 다른 네트워크에서 쓰려면 따로 설정해요. 종단 간 암호화라 중계 서버는 내용을 읽을 수 없어요.
- 진단 로그에 전화번호, 문자 내용, 키를 남기지 않아요.

## 처음 설치할 때

1. Mac에서 dmg를 열고 Doppel을 응용 프로그램 폴더로 옮겨요. 처음 열면 알림과 로컬 네트워크를 허용해요.
2. 폰에 APK를 설치하고 Doppel 앱에서 **모두 켜고 권한 요청**을 눌러요.
3. ‘제한된 설정’ 창이 뜨면 닫고, 앱 정보 오른쪽 위 ⋮ 메뉴에서 **제한된 설정 허용**을 누른 뒤 다시 켜요. APK로 설치한 앱이라 Android가 한 번 막아요.
4. Mac 앱의 안내에 따라 USB나 Wi-Fi로 연결해요.

자세한 순서와 자주 묻는 질문은 [사이트](https://jhks24.github.io/doppel-releases/#start)에 있어요.

## 소스와 라이선스

GPL-3.0-or-later. 소스는 [JHKS24/Doppel](https://github.com/JHKS24/Doppel)에 있어요.
