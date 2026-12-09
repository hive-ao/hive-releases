# hive-releases

하이브(hive)와 하이브 MCP·CLI의 공개 릴리스 저장소다. 소스는 없고 Release에 빌드한 실행 파일만 올린다.

- 하이브: 태그 `vX.Y.Z` — `hive`·`hivectl`·`install.sh`
- 하이브 MCP·CLI: 접두어 태그(예: `mcp/vX.Y.Z`)

자산 이름은 `<이름>-<os>-<arch>`(`os`: darwin·linux, `arch`: arm64·amd64)다.

## 하이브 설치

| 길 | 설치 | 올리기 | 지우기 |
|---|---|---|---|
| curl 한 줄 | `curl -fsSL https://github.com/hive-ao/hive-releases/releases/latest/download/install.sh \| bash` | 하이브 업데이터 — 설정 › 일반 「업데이트」·`hivectl update apply` | `hive uninstall` |
| brew 탭 | `brew install hive-ao/tap/hive` 뒤 `hive install` | `brew upgrade hive-ao/tap/hive` 뒤 `hivectl system restart` | `hive uninstall` 뒤 `brew uninstall hive-ao/tap/hive` |
| deb·rpm 파일 | 릴리스 자산을 받아 `sudo apt install ./hive_<버전>_<arch>.deb`(또는 `sudo dnf install ./hive-<버전>-1.<arch>.rpm`) 뒤 `hive install` | 새 파일을 받아 다시 설치한 뒤 `hivectl system restart` | `hive uninstall` 뒤 `sudo apt remove hive`(`sudo dnf remove hive`) |
| 수동 tar.gz | tar.gz·`SHA256SUMS`를 받아 체크섬 확인 → 풀어서 `./hive install` | 하이브 업데이터 | `hive uninstall` |
| 윈도우(WSL2) | WSL 안에서 curl 한 줄 | 위와 같다 | 위와 같다 |

`brew install hive`만 치면 homebrew-core의 Apache Hive가 깔린다 — 꼭 `hive-ao/tap/hive`로 친다.
