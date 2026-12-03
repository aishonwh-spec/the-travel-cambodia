# The Travel (더트래블) — PWA

정적 사이트(PWA)입니다. 빌드 과정 없이 저장소 루트를 그대로 배포하면 됩니다.

## Cloudflare Pages 설정
- Framework preset: **None**
- Build command: *(비워두기)*
- Build output directory: **/** (루트)

## 업데이트할 때
`sw.js` 맨 위의 `VERSION = 'v1'` 을 `'v2'`, `'v3'` … 로 올린 뒤 push 하세요.
(올리지 않으면 이미 설치한 사용자 기기에 이전 캐시가 남아 있을 수 있습니다.)
