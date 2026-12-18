# omics-conjecture-review

[English](README.md) · **한국어**

새 오믹스 연구 질문을 던질 때 [Anthropic의 Claude Conjectures 카탈로그](https://conjectures.claude.com/genome-gazing)에서 관련 미해결 가설을 찾아주는 스킬입니다. 가설 원문과 근거를 읽고, 내 데이터로 무엇을 검증할 수 있는지 구분합니다.

![파란 넥타이를 맨 흰곰이 주황색 배경에서 오믹스 히트맵과 근거 체크리스트를 살피는 그림.](assets/omics-conjecture-review-banner.png)

같은 종이나 키워드가 나온다고 같은 연구 질문은 아닙니다. 생물종, 조직, 측정법, 비교 조건을 확인한 뒤 연결합니다.

```text
연구 질문 → 공식 가설 페이지 → 원래 근거 → 다음 확인
                          ↘ 직접 맞는 가설 없음 → 원래 연구 계속
```

## 이렇게 써보세요

```text
MC38이라고 표기된 공개 데이터가 모두 같은 계통에서 나왔는지
Claude Conjectures와 대조해줘. 관찰된 결과와 아직 추정인 부분을 나눠줘.
```

이 질문은 [MC38 가설](https://conjectures.claude.com/genome-gazing/290)과 **직접 연결**됩니다. 공개 기록에서 유전적으로 구분되는 그룹은 관찰됐지만, 모든 세포주가 역사적으로 어디서 유래했는지까지 확정된 건 아닙니다. 여러 연구를 합치기 전에 표본 출처를 확인하는 게 다음 단계입니다.

반면 [NASA OSD-352](https://osdr.nasa.gov/osdr/data/osd/files/352)에서 **우주비행 후 뇌혈관 세포가 달라졌는지** 묻는다면, 스킬에 기록한 검색에서는 **직접 맞는 가설이 없었습니다.** 다른 마우스 연구를 끼워 맞추는 대신, 개체별로 어떤 혈관 세포가 얼마나 잡혔는지 확인합니다. [적용 예제](references/coverage.md)에서 이 판단 과정을 볼 수 있습니다.

## 결과에 담기는 내용

- **직접 연결 / 방법만 참고 / 직접 일치 없음 / 확인 못 함** 중 하나로 구분합니다.
- 관련 가설이 있다면 원문 링크, 현재 확인한 검증 상태, 관찰과 해석의 경계, 다음에 할 수 있는 확인 한 가지와 중단 기준을 남깁니다.

공개 발현 데이터, 세포 주석, 표본 메타데이터를 대상으로 합니다. 원시 서열 탐색이나 생물학적 개입 설계에는 사용하지 않습니다. Anthropic 공식 스킬은 아닙니다.

## 사용하기

ChatGPT에서 설치된 **omics-conjecture-review**를 선택합니다. Codex에서는 이 저장소를 사용자 스킬 폴더에 복제해서 쓸 수도 있습니다.

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/hpend2373/omics-conjecture-review.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/omics-conjecture-review"
```

비공개 저장소 접근 권한이 필요합니다. 기존 설치를 덮어쓰지 않도록 비어 있는 경로를 사용하세요. 별도 패키지는 필요 없고, 카탈로그를 조회하려면 웹에 접근할 수 있어야 합니다.

[SKILL.md](SKILL.md)에서 시작하세요. [연결 기준](references/catalog-linking.md)과 [가설 검토 사례](references/casebook.md)를 함께 볼 수 있습니다.
