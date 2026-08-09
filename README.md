# 비즈니스 영어 코치 — GitHub Pages 배포 폴더

Langua식 영어 회화 코치 웹앱(단일 페이지). **폰에서 마이크(녹음·음성인식)를 쓰려면 https 주소가 필요**해서 정적 호스팅한다. 이 폴더를 그대로 올리면 된다.

> ✅ **배포됨**: https://kbs9078.github.io/english-coach/ (repo `kbs9078/english-coach`). 앱 수정 후 `git add . ; git commit -m "..." ; git push` 하면 Pages가 ~1분 뒤 자동 갱신.
> 🎤 **마이크가 안 되면**: 주소창 자물쇠(Android Chrome)/aA(iOS) → 사이트 설정 → 마이크 **허용** → 새로고침. Android는 권한만 열면 됨. 블루투스 헤드셋이면 내장 마이크로 테스트.
> 🗣️ **받아쓰기 정확도(중요)**: 우상단에 **OpenAI Key**(선택)를 넣으면 STT가 브라우저 내장 Web Speech API → **OpenAI Whisper(gpt-4o-transcribe)** 로 바뀐다. 한국식 억양·AWS 도메인 용어 인식이 크게 좋아지고 **iOS Safari도 안정적**이 된다(🎤 시작 → ⏹ 정지 방식). 키가 없으면 기존 Web Speech로 폴백(iOS 불안정 → 키보드 🎤 받아쓰기 권장). 비용은 대략 음성 1분당 $0.006.

```
coach-app/
├── index.html            # 앱 본체 (여기가 진입점)
├── manifest.webmanifest  # 홈 화면 추가(PWA)
└── README.md             # 이 파일
```

> 🔒 API 키는 파일에 없다. 사용자가 실행 시 입력하고 **브라우저 localStorage**에만 저장된다. 그래서 공개 URL로 배포해도 키가 새지 않는다(방문자는 각자 자기 키를 넣어야 함).

---

## A. GitHub Pages 배포 (권장)
1. GitHub에서 새 repo 생성 (예: `english-coach`). Private/Public 무관 — **Pages는 Public repo에서 무료**(Private는 유료 플랜 필요).
2. 이 폴더의 3개 파일을 repo 루트에 업로드(웹 UI: *Add file → Upload files* 로 드래그).
   - CLI라면:
     ```bash
     git init && git add . && git commit -m "coach app"
     git branch -M main
     git remote add origin https://github.com/<아이디>/english-coach.git
     git push -u origin main
     ```
3. repo **Settings → Pages → Build and deployment → Source: "Deploy from a branch"** → Branch: `main`, 폴더 `/(root)` → Save.
4. 1~2분 뒤 `https://<아이디>.github.io/english-coach/` 발급 → **폰 브라우저에서 열기**.

## B. 더 빠른 대안 — Netlify Drop
1. `app.netlify.com/drop` 접속 → **이 폴더 전체**를 드래그&드롭(index.html이 루트에 있어야 함).
2. 즉시 `https://…netlify.app` 발급. **무료 로그인해서 사이트를 claim** 해야 주소가 유지된다.

---

## C. 폰에서 쓰는 법
1. 위 https 주소를 **Chrome(안드로이드) / Safari(iOS)** 로 연다.
2. **마이크 권한 허용** → 우상단에 **Anthropic API Key** 입력(최초 1회, 이후 저장). 받아쓰기를 정확히 쓰려면 **OpenAI Key**도 함께 입력(선택).
3. 🎤 눌러 영어로 말하기 → 교정·표현·발음 재생. **[📋 로그 복사]** 로 오늘 학습을 볼트 붙여넣기용으로 복사.
4. **홈 화면에 추가**: iOS 공유→"홈 화면에 추가" / 안드로이드 메뉴→"앱 설치" → 앱처럼 실행.

## D. 주의
- **https 필수**: `file://`·`http://`·OneDrive/드라이브 미리보기에서는 마이크가 안 열린다.
- **음성 인식(STT)**: OpenAI 키 있으면 Whisper(모든 기기 정확·권장) / 키 없으면 Web Speech(안드로이드 Chrome ✅, iOS Safari 불안정). 안 되면 타이핑(TTS·내 녹음 재생은 항상 됨).
- **iOS 오디오**: 화면을 한 번 탭한 뒤부터 소리가 난다.
- 모델은 우상단에서 Haiku 4.5(빠름)/Sonnet 4.6/Opus 4.8 선택.

원본·추적 루프: Obsidian `03_English/영어 회화 코치 (사용법·코칭 스펙).md` · `영어 학습 로그 (개선 추적).md`.
