# AI-READY & PBLOCK (preview) 개요

!!! info "배포 상태 (Preview)"
    **AI-READY / PBLOCK (preview)** — `ai-ready` / `pblock` 브랜치에서 개발·검증 중이며, 아직 `main` 정식 릴리스에는 포함되지 않았습니다.

## 1. 목적

**PBLOCK (가칭)**은 기존 시세 중계 엔진(내부 명칭 **PMR** / VNT)을 **엔진 코드 수정 없이** AI 에이전트와 운영자가 안전하게 조회·검증·조합할 수 있는 **AI-Ready 마이크로 TP-Monitor**로 확장하는 기반 레이어입니다.

- **엔진 불변 (Zero Engine Changes)**: 기존 VNT/PMR 런타임 코드와 운영 `cfg/`는 변경하지 않습니다. 모든 도구는 `airdy/` 사이드카와 별도 `pmr-node-agent`에서 동작합니다.
- **레이아웃 = 도메인 (Layout-Driven)**: 메시지 흐름과 처리 토폴로지를 코드에 하드코딩하지 않고 `cfg/layouts/<DOMAIN>.moon`에 선언합니다.
- **라이브 무영향 격리**: 모든 실행·검증·테스트는 OS 네임스페이스(`user`+`net`+`ipc`+`mount`) 샌드박스 내부에서만 수행됩니다.

## 2. 계층 구조

<figure markdown="span">
<svg width="820" height="330" viewBox="0 0 820 330" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <defs><marker id="ap1" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path class="dg-arrow" d="M0,0 L8,4 L0,8 z" fill="#3d4a5c"/></marker></defs>
  <rect class="dg-box-node" x="40" y="18" width="740" height="48" rx="8" fill="#eef4fb" stroke="#0a4fa8"/>
  <text class="dg-tx-stage" x="410" y="47" text-anchor="middle" font-size="13" font-weight="bold" fill="#0a4fa8">워킹노드 에이전트 (pmr-node-agent) — REST /api/v1/* · MCP /mcp · Role Gate</text>

  <rect class="dg-box-stage" x="40" y="88" width="230" height="62" rx="7" fill="#fff" stroke="#0a4fa8"/>
  <text class="dg-tx-stage" x="155" y="114" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#0a4fa8">airdy/core (읽기 전용)</text>
  <text class="dg-tx-sub" x="155" y="134" text-anchor="middle" font-size="11" fill="#69788c">show · layout · catalog · services</text>

  <rect class="dg-box-stage" x="295" y="88" width="230" height="62" rx="7" fill="#fff" stroke="#0a4fa8"/>
  <text class="dg-tx-stage" x="410" y="114" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#0a4fa8">airdy/runner (검증 · 스테이징)</text>
  <text class="dg-tx-sub" x="410" y="134" text-anchor="middle" font-size="11" fill="#69788c">stage · slice · test · ipc req</text>

  <rect class="dg-box-stage" x="550" y="88" width="230" height="62" rx="7" fill="#fff" stroke="#0a4fa8"/>
  <text class="dg-tx-stage" x="665" y="114" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#0a4fa8">airdy/sandbox (OS 격리)</text>
  <text class="dg-tx-sub" x="665" y="134" text-anchor="middle" font-size="11" fill="#69788c">unshare net/ipc/mount · apply</text>

  <line class="dg-arrow" x1="155" y1="66" x2="155" y2="86" stroke="#3d4a5c" stroke-width="1.5" marker-end="url(#ap1)"/>
  <line class="dg-arrow" x1="410" y1="66" x2="410" y2="86" stroke="#3d4a5c" stroke-width="1.5" marker-end="url(#ap1)"/>
  <line class="dg-arrow" x1="665" y1="66" x2="665" y2="86" stroke="#3d4a5c" stroke-width="1.5" marker-end="url(#ap1)"/>

  <rect class="dg-box-log" x="40" y="176" width="740" height="58" rx="7" fill="#f5f7f9" stroke="#7f9dbf"/>
  <text class="dg-tx-strong" x="410" y="201" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#141d29">선언적 구성 블록 (cfg/ &amp; 사이드카)</text>
  <text class="dg-tx-sub" x="410" y="221" text-anchor="middle" font-size="11" fill="#69788c">cfg/layouts/*.moon (도메인) · cfg/app/**/*.moon (PROC) · airdy/catalog/procedures(.meta).json · airdy/samples/</text>

  <rect class="dg-box-loggerbar" x="40" y="258" width="740" height="54" rx="7" fill="#101720"/>
  <text class="dg-tx-onbar" x="410" y="282" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#d9e2ec">VNT / PMR 런타임 엔진 (vapp · libvnt.so · POSIX PMQ · TcpServer) — 무수정 유지</text>
  <text class="dg-tx-sub" x="410" y="300" text-anchor="middle" font-size="10.5" fill="#9fb0c3">샌드박스 내부에서만 vapp 기동 및 IPC 검증 수행</text>

  <line class="dg-arrow" x1="410" y1="150" x2="410" y2="174" stroke="#3d4a5c" stroke-width="1.5" marker-end="url(#ap1)"/>
  <line class="dg-arrow" x1="410" y1="234" x2="410" y2="256" stroke="#3d4a5c" stroke-width="1.5" marker-end="url(#ap1)"/>
</svg>
<figcaption>그림 12. AI-READY / PBLOCK (preview) 계층 구조</figcaption>
</figure>

## 3. 문서 구성

| 주제 | 설명 |
|---|---|
| [격리 샌드박스](27_격리-샌드박스.md) | `unshare` 4중 격리, `v21 >= 1.8.8` 게이트, `sandbox up/run/down` |
| [테스트 러너](28_테스트-러너.md) | `airdy slice`, `airdy test`, 레이아웃 자동 발견, `kc run-TEST` 호환 |
| [블록·엣지 모델](29_블록-엣지-모델.md) | 레이아웃 정준 JSON 스키마, `airdy layout` CLI, `show services` |
| [절차 카탈로그](30_절차-카탈로그.md) | `procedures.json` / `procedures.meta.json`, 위험도·노출 게이트 |
| [변경 수명주기](31_변경-수명주기.md) | `airdy stage` 오버레이, 검증 파이프라인, `apply` / 자동 `rollback` |
| [새 도메인 만들기](32_새-도메인-만들기.md) | `s1_tcp_reqres`, `s2_proc_pipeline`, `pblock_base` 기반 단계별 가이드 |
| [노드 에이전트](33_노드-에이전트.md) | `pmr-node-agent` REST/MCP, 역할 게이트, 토큰 이원화, 감사 로그 |
