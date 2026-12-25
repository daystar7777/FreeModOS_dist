<div align="center">

<img src="./assets/banner_coming_soon.png" alt="FreeModOS — Coming Soon" width="100%" />

<br />

# FreeModOS

### AI 에이전트를 위해 처음부터 설계된 차세대 운영체제

**[English](./README.md)** · **[한국어](./README.ko.md)** · **[풀영상 보기 (YouTube)](https://youtu.be/zbwVKBNxbEI)** · **[34초 쇼츠 보기](https://youtube.com/shorts/rWf8cjHllgQ)** · **[측정 방법론](./benchmarks/METHODOLOGY.md)** · **[벤치마크 제안](https://github.com/daystar7777/FreeModOS_dist/issues/new?template=workload_request.md)**

<p>
  <img src="https://img.shields.io/badge/Status-Coming%20Soon-10B981?style=for-the-badge" alt="Coming Soon" />
  <img src="https://img.shields.io/badge/실%20API%20토큰%20절감--71.8%25%20(3.5배)-06B6D4?style=for-the-badge" alt="토큰 절감" />
  <img src="https://img.shields.io/badge/실%20API%20비용%20절감--68.8%25%20(3.2배)-3B82F6?style=for-the-badge" alt="비용 절감" />
  <img src="https://img.shields.io/badge/웹%20전송량--98.7%25%20(PNG%200장)-FACC15?style=for-the-badge" alt="PNG 0장" />
  <img src="https://img.shields.io/badge/플랫폼-Windows%2011%20WHPX%20%26%20Bare--Metal%20x86__64-0078D4?style=for-the-badge" alt="플랫폼" />
</p>

> **AI 웹 브라우저 작업 한 번에 15만 토큰을 태우지 마세요.**
> 같은 3대 프론티어 AI 모델, 같은 5단계 쇼핑몰 주문 — **OS만 바꿨을 뿐인데 실제 API 토큰 -71.8%, 실청구 비용 -68.8%, 웹 전송량 -98.7%, 완료 속도 2배 이상**을 실측 검증했습니다.

</div>

---

## 왜 FreeModOS인가?

기존 운영체제는 오직 사람의 눈과 마우스를 위해 설계되었습니다. 그래서 AI 에이전트에게 브라우저·데스크톱 작업을 맡기면 매 턴마다:

1. 고해상도 **PNG 스크린샷**을 반복 캡처해 전송하고,
2. 레이아웃 잡음으로 가득한 **전체 HTML DOM**을 그대로 긁어 보내며,
3. 단순 5단계 작업 하나에 **12만~15만 토큰**과 수십 센트의 API 비용을 낭비하게 됩니다.

**FreeModOS**는 프롬프트 꼼수나 모델 다운그레이드가 아니라, **커널과 OS 레벨부터 AI 네이티브로 재설계한 운영체제**입니다.

- **OS 네이티브 시맨틱 브라우저 (`hbrowser --ai`)**: LLM에 무거운 스크린샷 대신 압축된 `@eN` / `@fN` 시맨틱 핸들만 전달(**PNG 0장**, **전송량 -98.7%**)하면서도, 사람 사용자를 위해 **네이티브 GUI 브라우저에서 동일한 화면을 실시간 렌더링**합니다.
- **모델 무관(Model-Agnostic) OS 엣지**: OpenAI, Anthropic, Google, 로컬 LLM 어떤 모델을 붙여도 동일한 70%+ 토큰 절감 효과가 나타납니다.
- **Windows 11 WHPX 서브시스템 + 베어메탈 x86_64**: Windows 11 위에서 하드웨어 가속(WHPX) 게스트로 즉시 띄워 쓰거나, 실제 x86_64 머신에 베어메탈로 직접 부팅할 수 있습니다.

---

## 3대 프론티어 모델 실시간 비교 (100% 실제 OpenRouter API)

**Windows 11 x64 호스트(WHPX)** 위에서 **좌측 Windows Chrome**(매 턴 PNG 스크린샷 + 전체 DOM, 공정 비교를 위해 이전 턴 스크린샷 자동 정리 적용)과 **우측 FreeModOS WHPX 게스트**(`hbrowser --ai` 시맨틱 트리 + 네이티브 GUI 실시간 렌더링, PNG 0장)가 동일한 5단계 주문(`ModShop Pro`, 전 라운드 동일 주문 코드 **`FM-2026-C2E9`**, **`$2,241`** 검증)을 동시 수행했습니다.

<p align="center">
  <img src="./assets/live_capture_ko.png" alt="Windows 11 호스트 실시간 비교 캡처 — Windows Chrome vs FreeModOS WHPX 게스트" width="100%" />
  <br />
  <em>무편집 Windows 11 실제 화면 캡처: 좌측 Windows Chrome, 우측 FreeModOS WHPX 게스트 네이티브 GUI, 하단 실시간 OpenRouter API 토큰·비용 계측기 및 실제 Windows 11 작업표시줄.</em>
</p>

### 실제 OpenRouter API 계측 결과 (Cold Cache 기준)

| 프론티어 모델 (OpenRouter) | Windows Chrome (PNG + DOM) | FreeModOS 게스트 (`hbrowser --ai`) | 실제 API 토큰 | 실제 청구 비용 | 웹 전송량 | 완료 속도 |
|---|---:|---:|---:|---:|---:|---:|
| **OpenAI GPT-5.3-Codex** | 124,852 tok · $0.0896 · 32.4s | 32,618 tok · $0.0221 · 13.2s | **-73.9% (3.8배)** | **-75.3% (4.1배)** | **-98.7% (0 PNG)** | **2.46배 빠름** |
| **Anthropic Claude Sonnet 4.6** | 152,026 tok · $0.4673 · 44.8s | 45,116 tok · $0.1447 · 21.7s | **-70.3% (3.4배)** | **-69.0% (3.2배)** | **-98.7% (0 PNG)** | **2.07배 빠름** |
| **Google Gemini 3.8 Flash** | 136,677 tok · $0.0426 · 40.8s | 39,412 tok · $0.0204 · 21.3s | **-71.2% (3.5배)** | **-52.2% (2.1배)** | **-98.7% (0 PNG)** | **1.92배 빠름** |
| **3대 모델 합계 / 평균** | **413,555 tok · $0.5995** | **117,146 tok · $0.1872** | **-71.8% (3.5배)** | **-68.8% (3.2배)** | **-98.7% (18 → 0 PNG)** | **2.10배 빠름** |

<p align="center">
  <img src="./assets/benchmark_3models_ko.png" alt="FreeModOS 3대 모델 실측 종합 결과" width="100%" />
</p>

> **원본 실측 JSON 및 방법론 투명 공개**:
> - Cold Cache 원본 JSON: [`benchmarks/2026-12-25_openrouter_3models_kr.json`](./benchmarks/2026-12-25_openrouter_3models_kr.json)
> - Warm Cache 재현 검증 JSON (평균 API 토큰 `-71.8%` 소수점 첫째 자리까지 동일 재현 / 총 청구 비용 `-66.2%`): [`benchmarks/2026-12-25_openrouter_3models_en.json`](./benchmarks/2026-12-25_openrouter_3models_en.json)
> - 공정 측정 조건 및 재현 방법론: [`benchmarks/METHODOLOGY.md`](./benchmarks/METHODOLOGY.md)

---

## 공개 로드맵

- [x] 자체 x86_64 커널, 네이티브 컴포지터 GUI(`Coast Desktop`), Windows 11 WHPX 하이퍼바이저 러너
- [x] 시맨틱 브라우저(`hbrowser --ai`) + 실시간 네이티브 GUI 미러링 (스크린샷 0장 에이전트 파이프라인)
- [x] 3대 프론티어 모델(`GPT-5.3-Codex`, `Claude Sonnet 4.6`, `Gemini 3.8 Flash`) OpenRouter 직결 실측 완료
- [ ] **Preview Release v0.1** — Windows 11 WHPX 실행기 + 프리뷰 이미지 + 재현용 벤치마크 키트 공개 *(Coming Soon)*
- [ ] **베어메탈 USB 설치 이미지** — 실제 x86_64 PC 부팅용 UEFI 배포판
- [ ] **멀티게스트 Linux 서브시스템 & AgentBus SDK** — 외부 AI 에이전트 프레임워크 연동 표준 API

---

## Star & Watch로 출시 소식 받기

**FreeModOS — Coming Soon.**

- 이 저장소에 **Star ⭐**와 **Watch (Releases only)**를 눌러두시면 첫 번째 Windows 11 WHPX 프리뷰 이미지와 재현 벤치마크 키트 공개 시 가장 먼저 알림을 받으실 수 있습니다.
- 다음 벤치마크로 검증해 보고 싶은 AI 에이전트 작업이 있다면 **[워크로드 제안 이슈 남기기 →](https://github.com/daystar7777/FreeModOS_dist/issues/new?template=workload_request.md)**
