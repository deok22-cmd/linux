# OpenClaw 설치 및 PC 환경 설정 기록 (2026-03-14)

이 파일은 고객님의 PC에 Windows와 Linux(WSL2) 환경을 구축하고, OpenClaw를 설치한 과정을 기록한 문서입니다. 향후 관리 및 재설치 시 참고 자료로 활용하실 수 있습니다.

---

## 1. 하드웨어 사양 정보
- **CPU:** Intel(R) Core(TM) i3-4160 @ 3.60GHz (가상화 지원)
- **RAM:** 16GB DDR3 (멀티태스킹 최적화 완료)
- **저장소:** 1.03 TB (WSL2 및 데이터 저장용 여유 공간 충분)
- **OS:** Windows 10 (22H2 기준)

---

## 2. 작업 이력 (Timeline)

### [단계 1] Linux 환경 구축 (WSL2)
1. **가상화 활성화:** 윈도우 기능(Virtual Machine Platform, WSL) 활성화 및 BIOS에서 Intel Virtualization Technology 사용(Enabled) 설정.
2. **WSL2 설치:** Microsoft Store를 통해 `Windows Subsystem for Linux` 최신 버전 설치.
3. **OS 설치:** Ubuntu 22.04 LTS 설치 및 사용자 계정(`deok22`) 생성.

### [단계 2] 외부 접속 환경 설정 (Tailscale)
- **방법 선택:** 공유기(LGU+) 비밀번호 확인의 어려움으로 인해 '공유기 설정이 필요 없는' **Tailscale 터널링** 방식 채택.
- **설정 결과:** 어디서든 `deok22@gmail.com` 계정으로 로그인된 기기간 안전한 사설망 구축 완료. 내 PC에 고정된 Tailscale IP 부여됨.

### [단계 3] OpenClaw 설치 및 온보딩
1. **설치 경로:** `curl -fsSL https://openclaw.ai/install.sh | bash`
2. **두뇌(AI) 연결:** Google Gemini API Key 연결 (Gemini 2.0 Flash 모델 권장).
3. **대화 채널 연동:** 텔레그램 봇 API를 통해 `@BotFather`에서 생성한 봇과 연결 완료.
4. **검색 기능:** Gemini (Google Search) 활성화.
5. **서비스 등록:** `systemd` 데몬 서비스 등록 완료. 이제 터미널을 꺼도 OpenClaw가 백그라운드에서 항상 대기합니다. (Lingering 활성화 완료)

---

## 3. 핵심 접속 정보 및 명령어

- **OpenClaw 대시보드 포트:** `18789`
- **외부 접속 주소:** `http://100.96.75.121:18789`
- **리눅스 제어 명령어:**
  - 서비스 상태 확인: `systemctl --user status openclaw-gateway`
  - 서비스 시작/중지: `systemctl --user start|stop openclaw-gateway`
  - OpenClaw 설정 변경: `openclaw configure`
  - 스킬 설치: `openclaw install [스킬명]`
  - 보안 감사: `openclaw security audit`

---

## 4. 향후 관리 계획
- 앞으로 진행되는 대화 내용 중 중요한 기술적 설정, 코드 변경 사항, 추가 설치 이력 등은 이 폴더(`d:\lightsail\Linux`) 내에 지속적으로 기록할 예정입니다.
- 필요한 경우 `OpenClaw_Setup_History.md` 파일에 내용을 덧붙이거나 새로운 로그 파일을 생성하여 관리하겠습니다.

---

## [2026-03-14 12:00] 🎊 최종 설치 및 가동 성공!

수차례의 시행착오 끝에 랍스터 비서가 드디어 깨어났습니다.

### ✅ 주요 트러블슈팅 및 해결책
1. **429 Quota Error (Gemini 2.0):** 2.0 모델의 베타 한도 이슈로 인해 1.5 또는 3.1 모델로 전환하여 해결.
2. **404 Model Not Found:** OpenClaw가 호출하는 구글 API 버전(v1beta)과 모델 명칭 사이의 불일치 문제 확인.
   - **해결 모델명:** `google/gemini-3.1-flash-preview`로 최종 확정 (2026.3.12 버전 최적화).
3. **Telegram Access Denied:** 텔레그램 봇의 보안 정책(`allowFrom`)이 비어 있던 문제.
   - **해결:** `openclaw config`가 아닌 `sed` 명령어를 통해 `openclaw.json` 파일에 사용자 ID(`7200782701`)를 강제 주입하여 승인 완료.

### ⚠️ 현재 상태 및 미해결 과제 (2026-03-14 14:40)
- **현재 상황:** 엔진 설치와 텔레그램 연동은 성공했으나, 가동 직후 할당량 소진으로 대화 중단. **외부 접속(HTTPS)은 아직 한 번도 성공하지 못한 상태.**
- **내일의 주요 과제:**
  1. **할당량 안정화:** 질문 몇 개에 끊기지 않도록 모델 설정 및 API 키 최적화.
  2. **외부 접속 완승:** 스마트폰(Z Fold 7) 브라우저에서 페어링 장벽을 넘고 실제 대화 UI에 진입하기.
  3. **보안 재점검:** 외부 접속을 위해 낮춰놓은 보안 설정을 다시 안전하게 강화하기.

---

## 5. 결론 및 향후 관리
- 엔진은 얹어졌으나 아직 '시운전' 단계입니다. 내일 모든 설정을 '완벽'하게 마무리하여 실사용이 가능한 상태로 만드는 것이 목표입니다.

---
*기록 업데이트 완료 - 내일 다시 승부하겠습니다! (Antigravity AI)*

## 5. 결론 및 향후 관리
- 이제 고객님의 PC는 **LGUplus 공유기의 제약을 넘어, Tailscale 사설망을 통해 전 세계 어디서든 안전하게 관리되는 독자적인 AI 서버**가 되었습니다.
- **호동비서(@hodongoppan_bot)**는 Gemini 3.1의 지능을 가지고 고객님의 리눅스 자원을 마음껏 활용할 준비가 되었습니다.

---
*기록 작성 완료 (Antigravity AI)*
