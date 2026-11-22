<p align="center">
  <h1 align="center">small-shell</h1>
  <p align="center"><b>다단 파이프라인 FD 수명 주기와 시스템 콜 및 메모리 할당 실패 복구를 구현한 C 유닉스 셸</b></p>
  <p align="center">
    <img src="https://img.shields.io/badge/language-C99-blue?logo=c&logoColor=white" alt="Language">
    <img src="https://img.shields.io/badge/platform-POSIX-lightgrey" alt="Platform">
  </p>
</p>

42서울 내부 과제 비공개 규정에 따라 수료 후 자체 명세로 새로 설계해 공개한 C 유닉스 셸 프로젝트입니다. 명령줄을 토큰화, 파싱, 확장한 뒤 리다이렉션, heredoc, 파이프라인, 단락 평가(`&&`, `||`), 서브셸 그룹, builtin과 외부 명령을 실행합니다.

## 아키텍처와 핵심 설계

```mermaid
flowchart LR
    Parser["Tokenizer &
Recursive-Descent Parser"] -->|"AST / Pipeline"| Exec["Executor &
Subshell Fork"]
    Exec -->|"dup2 & close_pipes"| FD["Pipe FD Lifecycle
(EOF 보장 / ulimit -n 48 검증)"]
    Exec -->|"Runtime Calls"| Wrap["shell_* Wrapper
(-DSMALL_SHELL_TESTING 장애 주입)"]
```

- **재귀 하강 파서와 서브셸 격리**: `token.c`가 연산자와 따옴표를 분리하고, `parser.c`가 `parse_list`, `parse_pipeline`, `parse_command`로 재귀 하강 문법(괄호 그룹 중첩 깊이 64 제한)을 해석합니다. 괄호 그룹은 포크한 자식 프로세스에서 실행해 `(cd /tmp; export A=1)` 같은 환경 변경이 부모 셸에 남지 않습니다.
- **다단 파이프라인 FD 누수 방지**: 파이프의 쓰기 끝이 하나라도 열려 있으면 다음 명령이 `EOF`를 받지 못해 멈추므로, 자식은 `dup2` 직후에, 부모는 모든 `fork` 루프를 마친 직후 `waitpid` 진입 전에 미사용 파이프 FD를 모두 닫도록 구현했습니다. `ulimit -n 48` 환경에서 파이프라인을 60회 반복 실행해 FD 누수 여부를 검사합니다.
- **시스템 콜 및 메모리 할당 실패 복구**: `fork`, `pipe`, `read`, `write` 시스템 콜과 `malloc`, `calloc` 메모리 할당을 `shell_*` 래퍼 단일 경로로 모으고, `-DSMALL_SHELL_TESTING` 환경변수로 N번째 호출을 실패시켜 `Copy-before-free` 환경변수 보존과 `discard_heredoc` 스트림 복구 경로를 검증합니다.

## 빌드

```sh
make        # small-shell 빌드
make clean  # build/ 삭제
make re     # 처음부터 다시 빌드
```

산출물은 `build/bin/small-shell`입니다. readline으로 줄을 읽게 하려면 `make clean && make readline`으로 빌드합니다(`-lreadline` 필요, 기존 오브젝트가 있으면 `make readline`만으로는 다시 컴파일되지 않습니다).

## 실행

```sh
./build/bin/small-shell
```

인자는 받지 않고 표준 입력에서 한 줄씩 읽습니다. `|`, `<`, `>`, `>>`, `<<`, `&&`, `||`, `;`, 괄호 그룹 `( ... )`, 작은따옴표와 큰따옴표, `$NAME`과 `$?` 확장, builtin `echo`, `pwd`, `cd`, `env`, `export`, `unset`, `exit`를 지원합니다.

## 문법과 파서

파서는 재귀 하강으로 아래 문법을 구현합니다. `&&`와 `||`는 우선순위가 같고 왼쪽부터 묶입니다. `(`를 만나면 `parse_command`가 `parse_list`를 다시 호출하므로 그룹은 중첩할 수 있고, 깊이는 64단계까지 허용합니다.

```text
list     := pipeline ( ('&&' | '||' | ';') pipeline )* ';'?
pipeline := command ( '|' command )*
command  := '(' list ')' redirection* | ( word | redirection )+
```

그룹은 포크한 자식 프로세스에서 실행합니다. 그래서 `(cd /tmp; export A=1)`의 환경 변경은 바깥 셸에 남지 않고, `(exit 3)`은 셸을 끝내지 않고 종료 상태 3만 돌려줍니다. 그룹 안의 확장(`$?` 등)과 heredoc 본문 읽기는 각각 실행 시점과 줄 처리 시작 시점에 이루어집니다.

## 테스트

```sh
make test
```

`make test-asan`과 `make test-ubsan`은 같은 테스트를 각 sanitizer로 실행합니다. `make test-sanitizers-container`는 Docker의 `gcc:13-bookworm` 이미지에서 두 타깃을 실행합니다.

## 범위와 제한

- 백그라운드 실행 `&`는 문법 오류로 거부합니다. glob, job control은 구현하지 않았습니다.
- 시그널 핸들러를 두지 않으므로 Ctrl-C를 누르면 셸 자체가 기본 동작대로 종료됩니다.
- `-Werror` 없이 빌드하므로 경고가 있어도 빌드는 실패하지 않습니다.
