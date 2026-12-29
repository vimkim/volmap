<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="volmap: 읽기 전용 CUBRID 볼륨 검사 도구">
  </picture>
</p>

<p align="center"><a href="./README.md">English</a> · <strong>한국어</strong></p>

Volmap은 데이터베이스를 기동하거나 바이트를 수정하지 않고 오프라인 CUBRID 볼륨 세트를 Volume, Sector, Page, File, 레코드 지도로 보여 주는 읽기 전용 검사 도구입니다. 터미널 UI, CLI, 실시간 웹 뷰어, 독립 실행형 HTML 보고서에서 동일한 검사 결과를 확인할 수 있습니다.

## 동작 방식

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="Volmap 아키텍처: 볼륨 탐색과 포맷 디코딩에서 CLI, TUI, 웹 뷰어까지">
  </picture>
</p>

`src/source.rs`가 위치 기반 읽기 전용 I/O로 볼륨을 탐색해 열면 `src/format/`이 선택한 프로파일(기본값 `develop`, 또는 `feat-oos`)로 페이지를 디코딩하며, 로컬 키 파일을 지정한 경우에만 TDE 사용자 영역을 복호화합니다. `src/inspection.rs`는 타입이 지정된 진단 정보와 함께 불변 `GraphView`를 만들고, `src/follow.rs`는 `serve` 실행 중 매니페스트를 폴링해 새 세대를 디바운스 발행합니다. `src/projection.rs`가 명시적 공개 정책을 적용해 CLI, TUI, Axum/React 웹 뷰어, HTML 내보내기에 전달하며, 선택적 페이지 버퍼 관측은 격리된 `Broker`를 거쳐 디스크 검사 결과를 바꾸지 않습니다.

## 빠른 시작

`just` 레시피는 Rust 1.97.1과 프런트엔드 툴체인을 고정합니다. 지원되는 릴리스 산출물은 정적 Linux x86-64 musl 바이너리입니다.

```sh
just build-release
```

`just --choose`로 레시피를 대화형으로 선택할 수 있습니다. CUBRID에 등록된 중지 상태 데이터베이스를 엽니다.

```sh
./target/x86_64-unknown-linux-musl/release/volmap tui --database demodb
```

또는 복사한 볼륨 세트의 볼륨 정보 파일로 직접 검사합니다.

```sh
./target/x86_64-unknown-linux-musl/release/volmap \
  tui --vinf /snapshot/demodb_vinf
```

모든 명령은 아래 두 입력 형식 중 하나를 받습니다.

```text
--database NAME [--databases-file FILE]
--vinf PATH [--volume-root DIR]
```

CLI 기본 프로파일은 CUBRID `develop`입니다. 실험적 OOS 브랜치 볼륨을 검사할 때는 `--format-profile feat-oos`를 명시하십시오. Volmap은 볼륨 헤더만으로 포맷을 추론하지 않습니다.

## 실행 화면

### 터미널

화살표 키로 이동하고 **Enter**로 들어가며 **Esc** 또는 **Backspace**로 돌아옵니다.

![Volmap TUI에서 Volume, Sector, Page를 차례로 탐색하는 화면](docs/images/tui-demo.gif)

### 웹

브라우저 뷰어는 공유 가능한 엔티티 URL과 전체 볼륨 모자이크로 동일한 검사 결과를 표시합니다.

![Volmap 웹 뷰어에서 slotted Page를 검사하는 화면](docs/images/slotted-page-view.png)

## 사용법과 옵션

Volmap이 검사할 수 있는 항목:

- 볼륨 구조, Sector 예약, Page 할당
- File 소유권과 Page-테이블 연결
- Slotted-page 구조, 여유 공간, 슬롯, 레코드 레이아웃
- Heap, B-tree, catalog, vacuum, `REC_BIGONE` overflow 메타데이터
- `--format-profile feat-oos` 지정 시 OOS 메타데이터와 체인
- 검증된 relocation 및 overflow 체인
- 로컬 키 파일(`--tde-keys-file`)을 명시한 경우 TDE 암호화 Page
- 운영자가 명시적으로 선택한 레코드에 한정한 타입별 값

미지원, 암호화, 손상, 불완전 증거는 추측하지 않고 타입이 지정된 진단으로 그대로 남깁니다.

사람이 읽기 쉬운 요약을 출력합니다.

```sh
volmap summary --vinf /snapshot/demodb_vinf --format human
```

특정 엔티티를 JSON으로 조회합니다.

```sh
volmap inspect --vinf /snapshot/demodb_vinf page:0:129 --format json
```

루프백에서 실시간 웹 뷰어를 시작합니다.

```sh
volmap serve --vinf /snapshot/demodb_vinf --listen 127.0.0.1:8080
```

선택적 CUBRID 페이지 버퍼 관측 오버레이는 두 플래그를 함께 지정해 켭니다.

```sh
volmap serve --vinf /snapshot/demodb_vinf --listen 127.0.0.1:8080 \
  --runtime-page-buffer --runtime-socket /run/user/1000/cubrid/inspector.sock
```

뷰어는 관측 데이터를 받기 전에 프로듀서의 데이터베이스와 볼륨 식별자를 검증합니다. Page를 선택하고 **Enable observations**를 눌러 연결하십시오. 런타임 연결은 루프백 또는 명시적 IPv4 리스너(예: `--listen 192.168.4.2:7777`)만 허용하며 와일드카드 리스너는 거부합니다. LAN 직접 서빙은 인증 없는 평문 HTTP이므로, 루프백 서빙 시 SSH 포트 포워딩을 사용하십시오. 소켓 자동 탐색이나 환경 변수 폴백은 없습니다.

로컬 inspector-contract `demodb` 환경에서는 `just user::serve-demodb-overlay`를 실행해 `http://192.168.4.2:7777`을 엽니다(선택적 위치 인자로 프로듀서 소켓 경로 덮어쓰기 가능). `serve-overlay-preview`와 `check-overlay`는 합성 픽스처 미리보기를 사용합니다.

capability 엔드포인트는 제한된 동시성으로 정제된 비캐시 메타데이터만 반환하며 검사 사실, 결과, 리비전, TUI, 내보내기를 변경하지 않습니다. 페이지 버퍼 관측은 메모리/디스크 일치, 커밋 가시성, 내구성, 이벤트 이력을 증명하지 않습니다.

결정론적 독립 실행형 HTML 보고서를 생성합니다.

```sh
volmap export html --vinf /snapshot/demodb_vinf --output report.html \
  --enrich page:0:129
```

셀렉터는 음이 아닌 10진 식별자를 사용합니다.

```text
volume:VOLID
sector:VOLID:SECTORID
file:VOLID:FILEID
page:VOLID:PAGEID
slot:VOLID:PAGEID:SLOTID
oos:VOLID:PAGEID:SLOTID
```

## 안전성과 범위

- Volmap은 읽기 전용이며 CUBRID 볼륨을 복구하거나 기록하지 않습니다.
- 단일 실행 명령은 중지된 데이터베이스, 불변 스냅샷, 안정적 복사본이 필요합니다. 검사 도중 입력이 바뀌면 스냅샷을 무효화합니다.
- `serve`는 기본적으로 디스크 변경을 추적하며, 이는 트랜잭션 커밋 상태가 아니라 관측된 디스크 상태입니다. 단일 불변 읽기가 필요하면 `--no-follow`를 지정하십시오.
- 선택적 런타임 관측 소스는 부가 기능입니다. 소스가 없거나 연결을 거부하거나 지원되지 않아도 일반 디스크 검사는 계속됩니다.
- 원본 애플리케이션 바이트, 암호문, TDE 비밀은 출력에 나타나지 않으며, 디코딩된 값은 명시적으로 선택한 레코드에만 표시됩니다.
- 웹 서버에는 내장 인증이 없습니다. 루프백에 두거나 원격 접근은 SSH, VPN, 방화벽, 신뢰할 수 있는 TLS 리버스 프록시 뒤에 배치하십시오.
- 이 프로젝트는 두 개의 고정 CUBRID 볼륨 포맷을 대상으로 합니다: `develop` 커밋 `cd593bcf2d8643b4698f1cb311c4c23af23a9d57`(CLI 기본값) 및 `feat/oos` 커밋 `e1e651debf6cc100172bde96603b17424f9c135a`(`--format-profile feat-oos`). 선택한 프로파일은 자동으로 바뀌지 않으며, 모순된 증거가 있으면 다른 프로파일로 재시도하라는 진단이 나올 수 있습니다.

공개 정책은 [ADR-0001](docs/adr/0001-explicit-target-disclosure.md)에, 용어 정의는 [CONTEXT.md](CONTEXT.md)에, 포맷 계약·설계 결정·조사 노트는 [docs/](docs/)에 있습니다.

## 개발과 라이선스

변경 사항을 제출하기 전에 전체 로컬 검증 게이트를 실행하십시오.

```sh
just verify
```

`web/src/`를 수정한 뒤에는 `just vite::frontend-generate-artifacts`로 커밋된 프런트엔드 번들을 다시 생성합니다. `just verify`에는 `just frontend-check`가 포함됩니다.

저장소 픽스처로 TUI GIF를 다시 만들려면 `asciinema`, `agg`, `expect`를 설치한 뒤 아래 스크립트를 실행하십시오.

```sh
docs/recordings/record-tui-demo.sh
```

내장 프로젝트 및 의존성 고지는 `volmap licenses`로 출력합니다. 라이선스는 Apache-2.0(`LICENSE`)입니다.
