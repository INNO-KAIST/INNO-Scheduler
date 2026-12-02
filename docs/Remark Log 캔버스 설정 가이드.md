# Remark Log 캔버스 설정 가이드 (Optics 봇, 2026-12-02)

하드웨어 변경·특이사항 변경을 #schedule-optics 의 «Remark Log» 캔버스에 기록하고, 채널에는 짧은 알림만 보내기 위한 설정이다.
캔버스에 쓰려면 Incoming Webhook 으로는 안 되고 **Slack 앱의 Bot 토큰(`xoxb-…`, 권한 `canvases:write`)** 이 필요하다.
토큰 설정 전에도 봇은 정상 동작한다 — 그동안은 예전처럼 채널에 전체 내용을 올린다.

## 1. 캔버스 옵션 (Remark Log 탭 › 캔버스 옵션)
| 옵션 | 설정 | 이유 |
|---|---|---|
| 허들 노트에 대해 기본값으로 설정 | 해제 | 켜 두면 허들 메모가 이 캔버스에 쌓여 기록과 섞인다 |
| 캔버스 업데이트를 채널에 포스트하지 않음 | 체크 | 봇이 쓸 때마다 Slack 의 "캔버스 업데이트" 알림이 따로 올라오는 것을 막는다 (봇이 짧은 알림을 직접 보냄) |
| 모든 사용자에 대해 기본적으로 열림 | 해제(권장) | 채널에 들어갈 때마다 캔버스가 먼저 열리지 않게 |
- 캔버스를 열어 안쪽 제목 "제목 없음" → "Remark Log" 로 바꿔 두면 좋다.

## 2. Slack 앱에 캔버스 권한 추가 → Bot 토큰 받기
1. https://api.slack.com/apps 에 로그인 → Optics 봇 Webhook 을 만든 앱을 고른다 (없거나 모르겠으면 «Create New App › From scratch», 이름 예: `Optics Bot`, 워크스페이스 선택).
2. 왼쪽 **OAuth & Permissions** → **Scopes › Bot Token Scopes** → «Add an OAuth Scope» → `canvases:write` 추가.
3. 같은 페이지 위쪽 «Install to Workspace»(또는 «Reinstall to Workspace») → 허용.
   - 워크스페이스 관리자 승인이 필요하다고 나오면 관리자에게 승인을 요청한다.
   - 기존 앱을 재설치했다면 **Incoming Webhooks** 페이지의 URL 이 그대로인지 확인한다. 바뀌었으면 GAS 의 `GAS_CONFIG.slackWebhookUrl` 도 새 URL 로 바꾼다.
4. **Bot User OAuth Token** (`xoxb-`로 시작) 을 복사한다. 이 값은 비밀번호처럼 다룬다(채팅·문서에 붙여넣지 않기).
5. Slack 의 #schedule-optics 채널에서 `/invite @앱이름` 으로 앱을 채널에 초대한다.

## 3. GAS 에 새 코드 + 토큰 넣기
1. innokaist 계정으로 Apps Script 의 **Optics Bot** 프로젝트를 연다.
2. 편집기 코드를 전부 지우고 `server\Optics_gas.txt` 를 통째로 붙여넣고 저장(Ctrl+S).
3. 왼쪽 ⚙ **프로젝트 설정** → 맨 아래 **스크립트 속성** → «스크립트 속성 추가»
   - 속성: `SLACK_BOT_TOKEN` / 값: 복사한 `xoxb-…` → «스크립트 속성 저장».
4. 편집기로 돌아와 위쪽 함수 선택에서 **testCanvas** → «실행». 권한 요청이 뜨면 허용.
5. Slack 의 Remark Log 탭 맨 위에 `[Test] Remark Log connection check` 줄이 생기면 성공 → 그 줄은 지워도 된다.
6. 트리거 재설정은 필요 없다(기존 1분 작업이 특이사항 확인도 함께 한다).

## 4. 안 될 때
| 실행 로그의 오류 | 원인 · 조치 |
|---|---|
| `SLACK_BOT_TOKEN 없음` | 3-3 스크립트 속성 이름·값 확인 |
| `missing_scope` | 2-2 `canvases:write` 추가 후 2-3 재설치 |
| `not_in_channel` / `access_denied` / `canvas_editing_failed` | 2-5 앱을 채널에 초대. 그래도 안 되면 캔버스 «공유»에서 채널 멤버가 편집할 수 있게 설정 |
| `canvas_not_found` / `invalid_canvas` | Remark Log 탭 › «캔버스에 링크 복사» 주소 끝의 `F…` 가 `GAS_CONFIG.remarkCanvasId`(현재 `F0CNH1TB2G3`)와 같은지 확인하고 다르면 바꾼다 |

## 5. 동작 방식 (참고)
- 1분마다 확인. 하드웨어 변경: 기존과 같은 변경 로그. 특이사항: 직전 목록과 비교해 **새 기록 / 삭제**를 찾는다. 10개를 넘어 자동으로 밀려난 옛 기록은 삭제로 알리지 않는다.
- 캔버스: 맨 위에 최신순으로 추가(제목줄: 종류·작성자/삭제자·시각, 본문 전체). 채널: 한 줄 알림 + 캔버스 링크.
- 삭제자는 웹앱이 삭제할 때 남기는 기록(`opticsRemarks/log.deletes`, 최근 10건)에서 찾는다. 이 기능 배포 전에 지운 것은 `unknown`.
- 캔버스 쓰기가 실패하면 그 내용은 채널에 전체로 올린다(기록 유실 방지).
- 처음 실행 때는 지금 목록을 기준으로만 삼고, 과거 특이사항을 한꺼번에 보내지 않는다.
