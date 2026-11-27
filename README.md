# JRB — ASBR 롤백 테스트 (실험 버전)

JoJo's Bizarre Adventure: All-Star Battle R 의 롤백 넷코드(RBProbe)를 시험하는 실행기입니다. **실험 버전이라 불안정할 수 있습니다.**

## 쓰는 법
1. [Releases](../../releases/latest) 에서 `JRB.zip` 을 받아 아무 폴더에 풉니다.
2. `JRB\JRB.exe` 를 켭니다. 게임 폴더를 자동으로 찾습니다 (못 찾으면 [찾기]).
3. **적용** — 고른 RBProbe 판을 게임 `japi\plugins` 에 넣습니다 (JAPI 가 없으면 공식 저장소에서 받아 설치).
4. **게임 실행** — JAPI 방식으로 게임을 켭니다.
5. **해제** — 넣은 파일을 빼고 원래대로 되돌립니다.

판마다 `게임\japi\online-<판>\` 폴더에 `RBProbe.dll` 과 로그(`RBProbe.log` 등)가 생깁니다. 문제가 생기면 그 폴더의 로그를 보내 주세요.

## 자동 업데이트
실행기를 켤 때 이 저장소의 최신 릴리스(`latest.json`)를 확인해, 새 RBProbe 판은 그 판 폴더로 받고 새 실행기는 바꾼 뒤 다시 켭니다.

---

# JRB — ASBR rollback test (experimental)

A launcher for testing the RBProbe rollback netcode for JoJo's Bizarre Adventure: All-Star Battle R. **Experimental — may be unstable.**

Download `JRB.zip` from [Releases](../../releases/latest), unzip anywhere, run `JRB.exe`: **Apply** puts the chosen RBProbe build into the game's `japi\plugins` (installing JAPI if needed), **Launch game** starts it through JAPI, **Remove** restores everything. Each build keeps its DLL and logs in `game\japi\online-<version>\`. The launcher updates itself and downloads new RBProbe builds from this repository's latest release.
