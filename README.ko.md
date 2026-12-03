[English](README.md) · **한국어** · [日本語](README.ja.md)

<div align="center">

<img src="docs/images/quantum-language-icon-128.png" alt="Qora" width="128" height="128">

# Qora

**양자 프로그래밍을 배우기 좋게 만든 학습용 언어.**
Q#·C#에 가까운 문법으로 양자 회로를 작성하고, 검증된 **OpenQASM 3**로 내보냅니다.

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/qora-lang.qora-language?style=flat-square&label=VS%20Code&labelColor=111827&color=6b3fd4)](https://marketplace.visualstudio.com/items?itemName=qora-lang.qora-language)
[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-111827?style=flat-square&labelColor=111827&color=6b3fd4)](https://aj-comp.github.io/Qora/)
[![Built on Janglim](https://img.shields.io/badge/built%20on-Janglim%200.6.0-111827?style=flat-square&labelColor=111827)](https://www.nuget.org/packages/Janglim/0.6.0)
[![Emits OpenQASM 3.0](https://img.shields.io/badge/emits-OpenQASM%203.0-111827?style=flat-square&labelColor=111827)](https://openqasm.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-111827?style=flat-square&labelColor=111827)](LICENSE)

</div>

[문서](#문서) · [바로 시작하기](#바로-시작하기) · [컴파일러 흐름](#컴파일러-흐름) · [로드맵](#로드맵과-릴리스)

**Qora 0.44.0**과 **VS Code 확장 0.37.0**에 위상 게이트 세 가지를 추가했습니다. `Sdg`는 `S`를, `Tdg`는 `T`를 되돌립니다. `P(theta, q)`는 |1⟩ 성분의 위상을 `theta`라디안만큼 바꿉니다.
두 큐비트의 |11⟩ 성분에만 같은 위상 변화를 주려면 `Controlled P(theta, c, t)`를 사용합니다. [릴리스 노트와 Braket 실행 제한](CHANGELOG.md#0440--2026-11-28)에서 자세한 내용을 확인할 수 있습니다.

---

**Qora는 양자 프로그래밍을 배우기 위한 학습용 언어입니다.** 양자 코드는 보통 Qiskit이나 Cirq 같은
Python 라이브러리로 작성하거나, 이론을 이미 알고 있다고 전제하는 연구용 언어로 작성하게 되는데,
처음 배우는 입장에서는 빠른 실험과 정확한 개념 사이를 오가기가 쉽지 않습니다.

그래서 Qora는 그 사이를 메우는 데 초점을 맞춥니다. 익숙한 형태의 프로그래밍 문법으로 회로를 작성하면, 컴파일러가 먼저 “이 프로그램이 정말 양자 컴퓨터가 할 수 있는 일인가?”를 확인합니다.
그다음 표준 **OpenQASM 3**를 만들어서, 결과를 한 줄씩 읽어보거나 실제 툴체인에 넘길 수 있게 해줍니다.

이 방향은 설계 기준에도 그대로 이어집니다.

- **에러가 출력보다 먼저 나옵니다.** 컴파일을 통과했다면 그 OpenQASM은 유효합니다.
- **컴파일러 내부를 확인할 수 있습니다.** 명령 하나로 소스, AST, 소스 모양 HIR, 심볼 정보, SSA/CFG MIR, 양자 효과 요약, QASM을 함께 볼 수 있습니다.
- **양자 규칙은 컴파일러가 직접 검사합니다.** 같은 큐비트를 제어와 타깃으로 함께 사용하거나, 이동된 바인딩을 사용하거나, 단일 큐비트 자리에 레지스터를 넘기면 진단을 보고합니다.

## 문서

[문서 포털](https://aj-comp.github.io/Qora/)에서 읽을 문서군을 선택할 수 있습니다.
개발자 매뉴얼은 **영어 · 한국어 · 일본어**로 제공합니다. 학습서는 한국어판부터 새 초판 목차와 1장을 제공하며, 영어판과 일본어판에는 기존 구성을 유지합니다.
아키텍처 개요도 세 언어로 제공하며, 상세 데이터시트·IR 패스 설명·uncomputation 코스는 현재 한국어로 제공됩니다.

| 문서군 | 다루는 내용 | 온라인 문서 | 저장소 소스 |
|---|---|---|---|
| **컴파일러 개발자 매뉴얼** | 실제 C# 구현에서 `Next`와 `Work`가 HIR에서 MIR과 CFG로 이어지는 과정을 추적합니다. | [매뉴얼 읽기](https://aj-comp.github.io/Qora/developer/ko/index.html) | [HTML 목차](docs/developer/ko/index.html) |
| **Qora로 처음 만나는 양자컴퓨팅** | 큐비트 하나를 준비하고 상태를 바꾼 뒤 측정하는 과정을 Qora 코드로 따라갑니다. | [학습서 읽기](https://aj-comp.github.io/Qora/book/ko/index.html) | [HTML 목차](docs/book/ko/index.html) |
| **컴파일러 아키텍처** | 전체 파이프라인을 살펴보고, 한국어판에서 소유 관계·패스·타깃의 상세 계약을 확인합니다. | [아키텍처 읽기](https://aj-comp.github.io/Qora/architecture/ko/index.html) | [HTML 목차](docs/architecture/ko/index.html) |

[한국어 컴파일러 데이터시트](https://aj-comp.github.io/Qora/architecture/ko/datasheet.html)
([소스](docs/architecture/ko/datasheet.html))는 아키텍처 개요에서 연결되는 별도 레퍼런스입니다.

### HIR → MIR 구현 따라가기

개발자 매뉴얼은 현재 **9–17장**의 상세 본문을 제공합니다. 나머지 장은 앞으로 작성할 주제를 보여주는 목차입니다.
10장의 세부 흐름에서는 Qora 예제, C# 코드 설명, 실행 전후의 상태 트리를 함께 볼 수 있습니다.

- [9장: HIR → MIR 경계](https://aj-comp.github.io/Qora/developer/ko/chapter-09.html) · [소스](docs/developer/ko/chapter-09.html)
- [10장: Callable 하나를 MIR로 만들기](https://aj-comp.github.io/Qora/developer/ko/chapter-10.html) · [소스](docs/developer/ko/chapter-10.html)
- [함수별 세부 흐름](https://aj-comp.github.io/Qora/developer/ko/chapter-10-call-flow.html#lower-to-mir-callable) · [소스](docs/developer/ko/chapter-10-call-flow.html#lower-to-mir-callable) — callable 생성, 매개변수와 문장 처리, block 종료를 추적합니다.
- [`CloseCallableBody()`: callable 본문 마무리](https://aj-comp.github.io/Qora/developer/ko/chapter-10-call-flow.html#close-callable-body) · [소스](docs/developer/ko/chapter-10-call-flow.html#close-callable-body)
- [11–17장: 값, storage, 큐비트 버전, 분기, snapshot과 CFG](https://aj-comp.github.io/Qora/developer/ko/index.html#c11) · [목차 소스](docs/developer/ko/index.html#c11)

“세부 흐름 보기” 영역을 선택하면 해당 함수로 들어가며, 호출자 페이지로 돌아가기 버튼으로 이전 설명에 복귀합니다.
각 callable의 설명 안에서 예제 코드와 상태 비교를 함께 확인할 수 있습니다.

### 로컬 문서 읽기

온라인 링크에는 배포된 문서가 표시됩니다. 저장소에서 수정한 내용은 배포하기 전에도 로컬에서 확인할 수 있습니다.
GitHub에서는 저장소의 HTML 링크가 소스로 표시되므로, 문서 화면을 읽으려면 로컬 브라우저로 열어야 합니다.

Python 3가 설치된 환경에서 저장소 루트에서 다음 명령을 실행합니다.

```bash
python -m http.server 8000 --bind 127.0.0.1 --directory docs
```

터미널을 실행 상태로 둔 뒤 아래 주소를 엽니다.

- [문서 포털](http://127.0.0.1:8000/index.html)
- [컴파일러 개발자 매뉴얼](http://127.0.0.1:8000/developer/ko/index.html)
- [10장](http://127.0.0.1:8000/developer/ko/chapter-10.html)
- [함수별 세부 흐름](http://127.0.0.1:8000/developer/ko/chapter-10-call-flow.html#lower-to-mir-callable)

이 명령은 `docs/` 전체를 제공하므로 학습서, 개발자 매뉴얼, 아키텍처 문서를 같은 서버에서 읽을 수 있습니다.
서버는 `Ctrl+C`로 종료합니다.

## 맛보기

<table>
<tr>
<th>Qora</th>
<th>출력된 OpenQASM 3</th>
</tr>
<tr>
<td>

```
operation Bell(q: Qubit[])
{
    H(q[0]);
    CNOT(q[0], q[1]);
}

operation Main()
{
    use q = Qubit[2];
    Bell(q);
    var r: bit = M(q[0]);
}
```

</td>
<td>

```
// generated by Qora v0.44.0
OPENQASM 3;
include "stdgates.inc";

def Bell__sz2(qubit[2] q_1) {
  int v0_1;
  int v1_1;
  int v2;
  v0_1 = 0;
  h q_1[v0_1];
  v1_1 = 0;
  v2 = 1;
  cx q_1[v1_1], q_1[v2];
}

qubit[2] q;
int v0;
bit v1;
output int __qora_completed;
Bell__sz2(q);
v0 = 0;
v1 = measure q[v0];
__qora_completed = 1;
```

</td>
</tr>
</table>

출력에는 `v0`, `v1` 같은 MIR 임시값이 포함되며, 이 예제의 소스 바인딩 `r`은 `v1`로 표현됩니다.
callable과 storage의 이름은 OpenQASM에서 안전하게 사용할 수 있으면 유지합니다.
유지할 이름이 키워드, 내장 게이트 또는 다른 출력 이름과 충돌하면 타깃 lowering이 안전한 이름을 지정하고,
변경 이유를 `// Qora:` 노트로 남깁니다.

## 바로 시작하기

가장 빠른 길은 VS Code 확장으로 시작하는 것입니다.
컴파일러가 확장 안에 통째로 들어 있어서 **따로 설치할 것이 없고**, .NET이나 Python도 필요하지 않습니다.

1. VS Code 마켓플레이스에서 [Qora Language](https://marketplace.visualstudio.com/items?itemName=qora-lang.qora-language)  확장을 설치합니다.
2. `bell.qor` 파일을 만들고 위 예제를 붙여넣습니다.
3. 저장하면 바로 아래 기능을 사용할 수 있습니다.

- **타이핑하는 동안** 에러에 밑줄이 생기고, 밑줄에 마우스를 올리면 이유를 볼 수 있습니다. `CNOT(q[0], q[0])`도 한번 입력해 보세요.
- 게이트나 키워드에 마우스를 올리면 `H`, `use`, `M` 같은 항목의 짧은 설명이 뜹니다.
- **`Ctrl+Shift+P` → `Qora: Transpile to OpenQASM`** 명령을 실행하면 컴파일 결과가 옆 편집기에 열립니다.
- **`Qora: Show Compilation Stages`** 명령은 소스 → AST → HIR/심볼 → SSA/CFG MIR/양자 효과 → QASM 흐름을 저장할 때마다 새로 보여줍니다.

저장소에서 직접 실행하려면 .NET 10 SDK만 있으면 됩니다.

```bash
git clone https://github.com/AJ-comp/Qora.git
cd Qora
dotnet run --project src/Qora          # 데모 프로그램을 파싱하고 OpenQASM을 출력
```

직접 작성한 파일을 컴파일하거나 중간 단계를 확인하려면 다음 명령을 사용합니다.

```bash
dotnet run --project src/Qora -- --json bell.qor
dotnet run --project src/Qora -- --json --stages bell.qor
```

VS Code 확장도 같은 `--json` 인터페이스를 사용합니다. 각 응답에는 `{success, qasm, errors[]}`가 포함되며,
`--stages`를 함께 지정하면 AST, HIR, 심볼, MIR, 양자 효과 요약도 포함됩니다.
파일 경로 없이 `--json`을 실행하면 표준 입력에서 소스를 읽습니다.

## 5분 만에 훑는 Qora

**큐비트와 게이트.** 새 큐비트 레지스터는 `use q = Qubit[N];` 형태로 할당하고, 배열처럼 인덱스로 접근합니다.
여기서 `use`는 C#의 `using`처럼 블록 끝에서 자동 해제를 표현한다기보다, Qora 프로그램 안에 사용할 큐비트 레지스터를 만드는 구문입니다.
보조 연산은 레지스터를 `Qubit[]`로 받으며, 호출자가 넘긴 실제 길이는 `.Count`로 확인할 수 있습니다.
`Qubit[N]`과 `new T[N]`의 크기는 컴파일할 때 결정되는 양의 정수여야 합니다. 예를 들어 `const n: int = 2;`를 선언하면 크기를 `n + 1`로 지정할 수 있습니다. 0·음수·범위 초과·실행 시점에 결정되는 크기는 허용하지 않습니다.
게이트 호출은 함수 호출과 같은 모양입니다.

```
use q = Qubit[3];              // 큐비트 레지스터 q를 할당, 크기는 3
H(q[0]);                       // 중첩
CNOT(q[0], q[1]);              // 얽힘
Rx(pi/2, q[2]);                // 회전 게이트는 각도가 먼저
Reset(q[2]);                   // 다시 |0⟩으로
```

내장 게이트: `H X Y Z S Sdg T Tdg` · `CNOT/CX CY CZ SWAP CCX` · `P Rx Ry Rz`. 초기화에는 `Reset`과 `ResetAll`을 씁니다.
`S(q[0]);`를 적용한 뒤 `Sdg(q[0]);`를 적용하면 큐비트가 원래 상태로 돌아옵니다. `T(q[0]);`는 `Tdg(q[0]);`로 되돌릴 수 있습니다.
`P(theta, q[0]);`는 `|1⟩` 성분의 위상을 `theta`라디안만큼 바꿉니다. `Controlled P(theta, q[0], q[1]);`에서는 두 큐비트가 모두 1인 `|11⟩` 성분의 위상만 바뀝니다. 인수는 각도, 제어 큐비트, 대상 큐비트 순서입니다.

내장 함수: `AsInt(f)`는 `bit[]` 전체를 부호 없는 `int`로 읽습니다. `Sqrt(x)`와 `ArcCos(x)`는 `float` 하나를 받아
(`int`는 변환됩니다) `float`을 돌려주므로, 확률진폭에서 회전 각도를 바로 적을 수 있습니다.
예를 들어 `Ry(2.0 * ArcCos(0.6), q[0])`은 0.6|0⟩ + 0.8|1⟩을 만듭니다.

**측정** 연산 `M`은 큐비트의 결과를 고전 `bit`에 담습니다.
`bit`는 리터럴 `0`이나 `1`로도 초기화할 수 있으며, 측정은 양자 정보를 고전 결과로 얻는 과정입니다.

```
var r: bit = M(q[0]);          // 측정, 되돌릴 수 없습니다
r = M(q[0]);                   // 같은 bit에 다시 측정
```

**고전 제어흐름**은 익숙한 모양 그대로 읽으면 되고, 측정 결과에 반응하는 회로도 작성할 수 있습니다.

```
const n: int = 2;
var count = 0;
for i in 0..n {  H(q[i]);  }
if (r == 1) {  X(q[1]);  } else {  Z(q[1]);  }
while (count < 2) {  count = count + 1;  }
repeat {  H(q[0]);  r = M(q[0]);  } until (r == 1);
```

**고전 배열**은 `bool`, `int`, `float`, `bit`, `angle` 값에 익숙한 `T[]` 형태를 사용합니다.
스칼라를 둘 수 있는 곳이면 어디든 — `Main`, 헬퍼 연산, 반복문·분기 안에도 — 선언할 수 있고(OpenQASM의 전역 스코프 규칙은 컴파일러가 자동으로 처리합니다), 인덱스로 원소를 읽고 바꿀 수 있으며 반복할 때는 `.Count`로 길이를 확인합니다.

```qora
var counts: int[] = [1, 2, 3];
var weights: float[] = new float[3];   // 0으로 초기화된 원소 세 개
weights[1] = 0.5;
for i in 0..counts.Count-1 { counts[i] = counts[i] + 1; }
```

`float`에서 `int`로의 암묵적 변환은 허용하지 않으므로 `var i: int = 0.5;`는 컴파일 오류입니다.
소수 부분이 없는 `1.0`도 `float`이므로 같은 기준을 적용합니다.
재대입, 배열 원소, function·operation의 인수와 반환값에서도 동일하게 검사합니다.
반면 `var i = 0.5;`는 `float`으로 추론합니다. 서로 다른 스칼라 타입 사이의 암묵적 변환은 `bit` → `int`, `int` → `float`, `float` → `angle`, 정수 리터럴 `0`·`1` → `bit`만 허용하며 변환을 연달아 적용하지 않습니다.

**함수(function)** 는 고전 값을 계산하며, 반환한 값을 식에서 사용할 수 있습니다. 순수 함수이므로 큐비트 할당·게이트·측정·operation 호출은 허용하지 않습니다. 반면 `operation`은 양자 작업을 수행하면서 `bool`, `int`, `bit`, `float`, `angle` 또는 비트 배열(`bit[]`)을 반환할 수 있습니다.

```qora
operation Read(q: Qubit): bit { return M(q); }
operation Main(): bit {
    use q = Qubit[1];
    X(q[0]);
    return Read(q[0]);
}
```

실행 결과에는 **각 샷에서 진입 operation이 반환한 값만** 표시합니다. 하위 operation의 반환값은 호출자에게 전달될 뿐, 자동으로 실행 결과에 포함되지 않습니다. 반환형을 생략하면 반환값이 없으며, 내부에서 측정하더라도 그 측정값은 자동으로 표시하지 않습니다. 실행 도구가 측정을 추가하는 동작도 없습니다.
반환값 없는 operation은 `return;`으로 일찍 종료할 수 있고, 반환형이 있는 operation은 모든 경로에서 해당 타입에 맞는 값을 반환해야 합니다.

예를 들어 `operation Pair(): bit[] { return [1, 0]; }`은 비트 두 개를 반환합니다. 호출자는 `var bits: bit[] = Pair();`로 받아 `bits[0]`이나 `bits.Count`를 읽을 수 있습니다. Qora와 MIR에서는 분기에 따라 길이가 달라도 됩니다. OpenQASM으로 내보낼 때만 각 operation의 반환 길이가 하나로 확정되어야 합니다. 두 분기 모두 길이 2라면 `bit[2]`로 변환하고, 길이 2와 3이 섞여 있으면 값을 채워 넣지 않고 `QASM003` 오류를 냅니다. `Main`이 반환한 `bit[]`는 길이가 1이어도 샷마다 배열 하나로 표시합니다. 다른 배열과 튜플은 반환할 수 없으며, `angle` 실행 결과는 라디안 단위입니다.

산술식은 중첩된 괄호를 지원합니다. `(1 + 2) * 3`의 값은 `9`이고, `1 + 2 * 3`의 값은 `7`입니다.
반환식, 호출 인수, 배열 인덱스, 반복문 범위에도 괄호를 사용할 수 있습니다.
비교 연산자(`==`, `!=`, `<`, `<=`, `>`, `>=`)의 결과는 `bool` 값입니다.

```qora
function IsPositive(value: int): bool { return value > 0; }
operation Main(): bool {
    var isEqual: bool = 1 + 2 == 3;
    isEqual = (1 + 2) * 3 == 9;
    return isEqual == IsPositive(3);
}
```

따라서 비교 결과를 저장하거나 인수로 전달하거나 반환할 수 있으며, 변수 타입을 생략하면 `bool`로 추론합니다.
산술 연산을 먼저 계산하고, 그다음 `<`, `<=`, `>`, `>=`, 마지막으로 `==`, `!=`를 계산합니다.
논리식도 초기화·대입·인수·반환값·배열 원소에 사용할 수 있습니다. 예를 들어 `var ready = isEqual && IsPositive(3);`에서 `isEqual`이 거짓이면 오른쪽 함수는 호출하지 않습니다. `||`는 왼쪽이 참일 때 오른쪽을 건너뜁니다. 측정식의 사용 위치에 관한 제한은 그대로입니다.

`bool`은 논리값 `true`/`false`를, `bit`는 측정 결과값 `0`/`1`을 담습니다.
두 타입은 별개이므로 `bool`과 `bit`, `int`, `float`, `angle` 사이의 암묵적 변환은 어느 방향으로도 허용하지 않습니다.
이 기준은 초기화, 대입, 배열 원소, 인수, 반환값에 동일하게 적용합니다.
조건문은 `bool`만 받으므로 측정 결과는 `if (r == 1)`, 정수는 `if (count != 0)`처럼 명시적으로 비교합니다.
따라서 `if (r)`나 `if (count)`는 컴파일 오류이며, `bool`끼리는 동등 비교만 가능하고 크기 비교에는 수치가 필요합니다.
실행 결과도 타입을 유지하여, 반환한 `bool`은 `true`/`false`로, 반환한 `bit`는 `0`/`1`로 표시합니다.

```qora
function angleOf(k: int): angle { return pi / k; }

operation Main()
{
    use q = Qubit[1];
    Rx(angleOf(4), q[0]);       // 함수 결과가 회전 각도
    var r: bit = M(q[0]);
}
```

사용자 정의 연산은 이름과 매개변수 뒤에 블록을 붙여 작성하고, `Main`이 진입점입니다.
현재 사용자 문법의 **`Controlled` 함자**는 내장 게이트에 제어 큐비트를 추가합니다.

```qora
operation Main()
{
    use q = Qubit[2];
    H(q[0]);
    Controlled X(q[0], q[1]);
}
```

`Adjoint`는 Qora 사용자 문법이 아니며, 현재 HIR이나 MIR에도 존재하지 않습니다.
자동 uncomputation은 정확한 SSA/CFG 정보를 분석하고 필요한 cleanup을 생성하는 향후 MIR scheduler로 구현할 계획입니다.

**네임스페이스와 import**를 사용하면 큰 프로그램을 여러 파일로 나눌 수 있습니다.
`import`는 Python처럼 파일 경로를 문자열로 적습니다.

`gates_lib.qor`

```qora
namespace GatesLib
{
    operation Bell(q: Qubit[])
    {
        H(q[0]);
        CNOT(q[0], q[1]);
    }
}
```

`rotations.qor`

```qora
namespace Rotations
{
    operation Tilt(q: Qubit)
    {
        Ry(pi/4, q);
        Rz(pi/8, q);
    }
}
```

`main.qor`

```qora
import "gates_lib.qor";         // 같은 디렉터리의 gates_lib.qor를 불러옴
import "rotations.qor";         // 같은 디렉터리의 rotations.qor를 불러옴

namespace App
{
    open GatesLib;
    open Rotations;

    operation Prepare(q: Qubit[])
    {
        Bell(q);                // open으로 GatesLib.Bell을 이름만으로 호출
        Tilt(q[0]);             // open으로 Rotations.Tilt를 이름만으로 호출
    }
}

operation Main()
{
    use q = Qubit[2];
    App.Prepare(q);             // App 네임스페이스의 연산을 정규화해서 호출
    Rotations.Tilt(q[1]);       // import한 다른 파일의 연산을 네임스페이스로 직접 호출
}
```

이름 해소 규칙은 네임스페이스를 사용하는 익숙한 프로그래밍 언어의 방식과 비슷합니다.
이름은 자기 네임스페이스, 전역 네임스페이스, `open`한 네임스페이스 순서로 찾습니다.
그런데 `open`한 두 곳에 같은 이름이 있으면 몰래 하나를 고르지 않고, 후보를 보여주는 컴파일 에러를 냅니다.

`import "lib/gates.qor";`는 현재 파일이 있는 디렉터리를 기준으로 `lib/gates.qor`를 읽습니다.
경로는 따옴표 안에 그대로 적고, 확장자도 포함합니다.
성공적으로 읽은 문서는 정규화된 경로를 기준으로 재사용하므로, 반복 import나 순환 경로에서도 같은 문서를 다시 읽지 않습니다.
읽을 수 없는 import는 진단으로 보고합니다.

내장 게이트 이름도 같은 규칙을 따르며, 내장 게이트는 암묵적인 `Qora.Intrinsic` 네임스페이스에 살기 때문에, 네임스페이스 안에서는 `Rx` 같은 이름의 연산을 직접 정의할 수 있습니다.
다만 어떤 호출이 사용자 정의 연산과 내장 게이트 둘 다를 뜻할 수 있으면 명시적인 모호성 에러가 납니다.
이때는 사용자 정의 연산은 `L.Rx(q)`, 내장 게이트는 `Qora.Intrinsic.Rx(pi/2, q)`처럼 적어주면 됩니다.

스코프 안에 같은 이름의 사용자 후보가 없다면 맨이름 게이트는 그대로 내장 게이트를 뜻합니다. 따라서 문서에서 배운 게이트 이름을 프로그램에서도 그대로 사용할 수 있습니다.

**오류가 있으면 컴파일러가 이유를 알려줍니다.** 출력 생성 전에 진단을 보고합니다.

```
[QSEM006] in `Main`: `Bell` expects 1 argument(s) but got 2
[QSEM016] in `Main`: index `q[5]` is out of range; `q` has 2 qubit(s) (valid: 0..1)
[QSEM018] in `Go`: `Flip` is ambiguous here: it could be `LibA.Flip` or `LibB.Flip`
          — qualify the call (e.g. `LibA.Flip(...)`)
```

**프로그램 실행하기.** 사용자 정의 연산, 루프, 고전 변수, `while`까지 포함한 Qora 프로그램을 지금 바로
Amazon Braket 로컬 시뮬레이터에서 실행할 수 있습니다.

```bash
dotnet build src/Qora
python -m pip install -r vscode/runner/requirements.txt  # Python 3.11-3.13
python tools/run_braket.py yourfile.qor --shots 1000
```

저장소에는 [Braket 반환값 검증](tools/braket_validation.py)과
[Qiskit 임포터 호환성 점검](tools/qiskit_validation.py) 스크립트가 있습니다.
Qiskit 스크립트는 실행 결과를 표시하는 도구가 아니라 진단용입니다. 현재 임포터는 생성된 고전 변수·출력 선언을 모두 지원하지 않으며, 내부 측정 레지스터를 Qora의 반환값으로 대신 표시하지 않습니다.
이 검증이 모든 Qora 프로그램을 모든 시뮬레이터나 장치에서 실행할 수 있음을 보장하지는 않습니다.

확인된 실행 제한이 있습니다. 수정 전 Braket 로컬 시뮬레이터는 `bool[]`의 요소를 읽거나 배열을 함수 인수로 전달하면
`AttributeError: 'BoolType' object has no attribute 'size'` 오류를 냅니다.
Qora 없이 직접 작성한 OpenQASM `array[bool, 2]`에서도 같은 문제가 재현됩니다.
따라서 Qora는 올바른 논리 배열 타입을 유지하며, 이를 임의로 숫자 배열로 바꾸지 않습니다.
[Braket 이슈 #429](https://github.com/amazon-braket/amazon-braket-default-simulator-python/issues/429)에 보고하고,
[PR #430](https://github.com/amazon-braket/amazon-braket-default-simulator-python/pull/430)으로 수정을 제출했습니다.
이 수정과 기존 PR #425·#426·#428을 결합한 환경에서는 Qora 0.41.0의 실행 검증 80개가 모두 통과했습니다. 기본 시뮬레이터 1.43.1에는 이 수정들이 포함되어 있지 않습니다.
Qora 0.43.0은 기본 시뮬레이터에서 0.42.0에 추가된 비트 배열 반환 사례를 포함해 81개 중 72개를 통과했습니다. 실패한 9개는 0.41.0, 0.42.0과 동일합니다.
기본 시뮬레이터에는 하위 operation의 반환값 문제도 있습니다. 위의 `Read` 예제에서 `X(q[0]);` 대신 `H(q[0]);`을 쓰면 0과 1이 같은 확률로 나와야 하지만,
기본 시뮬레이터 1.43.1과 Braket 1.43.2에서는 모든 샷이 0을 반환합니다.
[Braket 이슈 #423](https://github.com/amazon-braket/amazon-braket-default-simulator-python/issues/423)에 보고된 문제이며,
수정은 [PR #425](https://github.com/amazon-braket/amazon-braket-default-simulator-python/pull/425)에 있습니다.
또한 결합 환경에서도 `Qubit[]` helper 매개변수의 요소를 측정하면 실패하거나,
일부 비연속 큐비트 배치에서 제어 게이트가 잘못된 결과를 내는 Braket 문제가 남아 있습니다.
이 사례들은 위의 80개 검증 목록에 포함되지 않습니다.

예를 들어 기본 시뮬레이터 1.43.1에서 네 큐비트 중 `q[1]`을 1로 준비하고 `q[3]`에 `H → Controlled P(pi) → H`를 적용하면, 이론값 1과 달리 0이 측정됩니다. 같은 큐비트 배치에서 `Controlled X`가 대상을 뒤집지 않는 현상은 Qora를 거치지 않은 OpenQASM에서도 재현됩니다.
직접 확인하려면 Debug CLI를 빌드한 뒤 `python -m unittest discover -s tools -p test_braket_results.py`를 실행합니다. 환경 변수 `QORA_TEST_NONCONTIGUOUS=1`을 설정하면 기준 큐비트를 사이에 끼운 배치와 OpenQASM 단독 사례를 검사합니다. `QORA_TEST_ALL_LAYOUTS=1`을 설정하면 네 큐비트에서 제어와 대상 위치를 바꾸어 가며 모든 배치를 검사합니다. 두 검사는 이론값과 비교하므로 해당 문제가 있는 시뮬레이터에서는 실패를 보고합니다.

## 컴파일러 흐름

설계 계약은 **[컴파일러 아키텍처](https://aj-comp.github.io/Qora/architecture/ko/index.html)** 문서에서 확인할 수 있습니다.
실제 소스와 구현을 함께 따라가려면 **[컴파일러 개발자 매뉴얼](https://aj-comp.github.io/Qora/developer/ko/index.html)**에서 시작할 수 있습니다.

컴파일러는 당신이 쓴 코드를, 양자 컴퓨터가 실제로 실행할 수 있는 표준 형식(**OpenQASM 3**)으로 번역하는
프로그램입니다. Qora는 이 번역을 한 번에 하지 않고, 각자 딱 한 가지 일만 하는 작은 단계 여러 개로 나눠서 합니다.

가장 먼저, 당신의 코드를 컴파일러가 내부에서 다루기 좋은 형태로 옮깁니다. 이걸 **IR(내부 표현)** 이라고
부르는데, 컴파일러가 당신 프로그램을 자기 방식으로 깔끔하게 정리해 적어둔 "작업용 메모"라고 생각하면 됩니다.
원본 텍스트를 다시 읽는 대신 이 IR만 이리저리 손보기 때문에, 이후 단계들이 훨씬 단순하고 실수하기 어려워집니다.

그다음 이 IR 위에서 이름을 확인하고, 규칙 위반을 검사하고, 필요한 변형을 가한 뒤, 맨 마지막에 OpenQASM
텍스트로 뽑아냅니다. 아래 표의 각 줄이 그 단계 하나하나입니다:

| 단계 | 패스 | 입력 | 출력 | 하는 일 |
|---|---|---|---|---|
| Load and parse | `SourceGraphLoader` + *Janglim* | 진입 소스 + import한 파일 | 파싱한 문서와 import 그래프 | 소스 문서를 읽고 성공적으로 읽은 경로를 재사용하며, 각 문서를 AST로 파싱합니다. |
| Lower HIR | `AstToHirLowering` | AST + revision-bound lowering session | `HirProgram` | 각 문서를 불변 선언 트리로 다시 짓습니다. 네임스페이스는 하위 선언과 `open`을 구조적으로 소유하고, 모든 표현식은 타입과 고유 ID를 가진 HIR 노드가 됩니다. |
| Expand | `ModuleLoader` | 문서별 `HirProgram` + import 그래프 | 합쳐진 `HirProgram` | 이미 읽은 문서를 정해진 그래프 순서로 병합하며 네임스페이스 소유 관계를 보존합니다. 파일 입출력은 `SourceGraphLoader`가 담당합니다. |
| Resolve | `Resolver` | 정확한 `HirProgram` + source-bound rewrite session | 다시 작성된 `HirProgram` | `Bell(q)`처럼 짧게 부른 이름이 실제로 어느 callable인지 찾아 완전한 이름(예: `GatesLib.Bell`)과 타입 있는 선언 ID로 연결합니다. |
| Validate | `QoraValidator` + `SymbolTableBuilder` | 정확한 `HirSnapshot` | semantic artifact 또는 오류 목록 | 이름, 타입, 소유권, callable 계약을 검사하며 HIR 검증에 실패하면 컴파일을 중단합니다. 이후 MIR과 타깃 검사에서도 진단이 나올 수 있습니다. |
| Monomorphize | `Monomorphizer` | 검증된 HIR + rewrite session | 구체화된 HIR | 길이가 정해지지 않은 `Qubit[]`와 `bit[]` callable 매개변수를 실제 인수 길이에 맞춰 구체화하며 네임스페이스 위치를 보존합니다. 공통 HIR은 `.Count`를 유지합니다. |
| Finalize HIR | `HirPipelineBuilder` | 구체화된 HIR | 최종 `HirSemanticArtifact` | 변경된 HIR을 다시 검증하고 MIR lowering에 필요한 형식 큐비트 매개변수의 효과를 기록합니다. |
| MIR lowering | `QoraMirLowering` | 최종 `HirSemanticArtifact` | SSA/CFG `MirSnapshot` | 고전값마다 버전을 붙이고 제어 흐름을 명시합니다. 측정식은 단락 평가를 포함한 실제 실행 지점에서 내리며, 각 MIR 값이 어느 HIR 표현식에서 왔는지 타입 있는 연결 관계를 보존합니다. |
| MIR 분석 | `MirAnalysisStore` | 정확한 MIR 프로그램과 그 프로그램이 소유한 callable | 불변 분석 정보 | 소비자가 요청할 때 효과, CFG, 별칭, 메모리 상태, 경로 조건과 범위를 계산하고 캐시합니다. |
| Target lowering | `MirOpenQasmLowering` | lowered MIR | `MirOpenQasmTargetProgram` | CFG에서 구조화된 제어 흐름을 복원하고 충돌 없는 타깃 이름을 정한 뒤, OpenQASM이 소유하는 타입 있는 모델을 만듭니다. |
| Emit | `MirQasmEmitter` | 타입 있는 OpenQASM 타깃 모델 | OpenQASM 텍스트 | HIR을 다시 보거나 의미 판단을 하지 않고 완성된 타깃 모델만 직렬화합니다. |

- **타입 있는 IR**(`src/Qora.Core/Ir/`)은 처음부터 끝까지 컴파일러가 소유하며, 파서 엔진은 lowering 경계에서 역할을 마칩니다.
- **모듈 로더**는 `import` 그래프 전체를 하나의 프로그램으로 병합합니다.<br>그 뒤 **리졸버**가 연산 호출 대상을 완전한 이름(FQN)으로 고정하고, 이후 모든 호출부는 딱 하나의 연산을 가리킵니다.<br>네임스페이스를 쓰는 다른 프로그래밍 언어들처럼 모호하면 에러가 나며, 자세한 내용은 [설계 문서](docs/namespaces-design.md)에 있습니다.
- **검증기**는 `QSEM` 진단을 수집형으로 보고합니다.<br>한 번의 컴파일에서 인자 종류와 개수, 레지스터 크기, 인덱스 범위, 예약 이름, 재귀 호출, 잘못 놓인 `use`, 선언되지 않았거나 선언 전에 사용한 식별자 등을 한꺼번에 보고합니다.<br>또한 검증기가 사용하는 통합 심볼 테이블도 컴파일 단계 뷰에 같이 나옵니다.
- 검증을 마친 **HIR**은 소스 중심 의미 모델로 남습니다. HIR의 최종 effect summary에는 `QoraMirLowering`이 올바른 큐비트 버전을 만들 때 필요한 formal qubit의 `ParamModified` 집합만 남습니다. 그 뒤 lowering이 하나의 권위 있는 SSA/CFG MIR snapshot을 만들며, 큐비트 버전·양자 효과·분석과 모든 backend는 그 snapshot의 정확한 MIR 프로그램만 소비합니다.
- **자동 uncomputation은 향후 작업입니다.** 계획된 MIR scheduler는 하나의 정확한 SSA/CFG 프로그램에서 분석 정보를 읽고 cleanup 위치를 정한 뒤 필요한 역연산을 생성합니다. Qora 소스, HIR, 현재 MIR에는 `Adjoint`, inverse-request 표식, inversion 패스가 없습니다.
- OpenQASM backend는 정확한 lowered MIR snapshot을 받아 타입 있는 `MirOpenQasmTargetProgram`을 고정합니다. 충돌 없는 이름과 구조화된 타깃 제어 흐름은 이 lowering이 담당하며, `MirQasmEmitter`는 완성된 타깃 모델만 직렬화합니다.

## 저장소 구조

| 경로 | 내용 |
|---|---|
| `src/Qora.Core` | 컴파일러 본체: 문법, 타입 있는 IR, 검증, MIR 분석, OpenQASM 출력 |
| `src/Qora` | 콘솔 러너와 VS Code 확장이 사용하는 `--json` / `--stages` CLI 계약 |
| `src/Qora.Playground` | Blazor WASM 플레이그라운드: Monaco 에디터, 실시간 파싱 → AST → QASM |
| `vscode/` | VS Code 확장: 컴파일러를 통째로 번들하고, 별도 버전으로 배포 |
| [`docs/developer/`](docs/developer/ko/index.html) | 컴파일러 개발자 매뉴얼과 함수별 세부 흐름 |
| [`docs/book/`](docs/book/ko/index.html) | 양자 프로그래밍 학습서 |
| [`docs/architecture/`](docs/architecture/ko/index.html) | 컴파일러 아키텍처와 패스 계약 |
| [`tests/Qora.Tests/`](tests/Qora.Tests/) | 컴파일러와 MIR 회귀 테스트 |
| [`tools/`](tools/) | Braket 실행 도구와 시뮬레이터 검증 스크립트 |

## 로드맵과 릴리스

- 방향과 우선순위는 [docs/TODO.md](docs/TODO.md)에 있습니다. 향후 자동 uncomputation 작업에서는
  전역 cleanup 순서를 계산하고 필요한 역연산을 생성하는 MIR scheduler를 추가할 계획입니다.
- 언어 릴리스 노트는 [CHANGELOG.md](CHANGELOG.md)에서 볼 수 있습니다(v0.1 → v0.44.0).
  VS Code 확장은 따로 버전이 올라가며, 기록은 [vscode/CHANGELOG.md](vscode/CHANGELOG.md)에 있습니다.

## 라이선스

[MIT](LICENSE) 라이선스이며, 파서는 [Janglim](https://www.nuget.org/packages/Janglim) 엔진 위에 올라가 있습니다.
