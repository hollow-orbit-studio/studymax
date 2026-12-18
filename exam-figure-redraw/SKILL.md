---
name: "exam-figure-redraw"
description: "시험지 사진 한 장(문제 여러 개, 글+그림)을 받아 문제 글은 한글 수식 형식으로 옮기고, 그림은 코드로 깨끗하게 새로 그려 시험지 단 너비에 맞는 크기의 PNG로 만들 때 사용."
---

# 시험지 그림 깨끗하게 다시 그리기

시험지 사진 한 장에 문제가 10개 안팎, 글과 그림이 섞여 있어도 한 번에 처리한다. 결과물은 두 가지다.
1. 문제 글 텍스트 파일: 한글(HWP) 수식편집기 문법으로 수식을 적어서 바로 붙여넣을 수 있게 한다.
2. 그림 PNG 파일: 원본 그림을 코드로 새로 그린 흑백 그림. 300dpi이고, 실제 크기(mm)가 시험지 단 너비에 맞춰져 있다.

## 기본 원칙

- 그림은 이미지 생성이 아니라 **matplotlib 코드로 그린다.** 선, 도형, 그래프를 좌표로 직접 그린다.
- **학생 필기는 무시한다.** 볼펜 메모, 밑줄, 동그라미, 풀이 낙서, 체크 표시는 옮기지 않는다. 인쇄된 내용만 옮긴다.
- **읽을 수 없는 부분은 짐작하지 않는다.** 글자나 숫자가 흐리거나 가려져 있으면 `[판독불가]`로 표시하고, 마지막 보고에 위치를 모아서 알린다.
- 원본에 없는 풀이나 해설은 추가하지 않는다.

## 작업 순서

문제가 많으므로 작업 목록(task list)을 만들고, 문제 하나씩 처리하면서 체크한다.

### 1. 페이지 파악

- 사진을 보고 문제 번호와 각 문제의 그림 개수를 목록으로 만든다. 예: `6번: 그림 2개 (가), (나)`
- 사진이 크거나 글씨가 작으면 PIL로 문제별 영역을 잘라서(crop) 확대해 본다. 잘라낸 원본 조각은 나중에 비교용으로 쓰므로 `crops/` 폴더에 저장한다.
- 단 구성(1단/2단)을 확인한다.

### 2. 그림 크기 정하기

- 기본 단 너비는 `COL_MM = 82` (A4 2단 시험지 기준 근사값)으로 한다. 사용자가 다른 값(예: 1단이면 170)을 말하면 그 값을 쓴다.
- 사진에서 단 너비 픽셀(Pc)과 그림 너비 픽셀(Pf)을 재서 `그림 너비(mm) = Pf / Pc × COL_MM`로 계산한다. 높이도 같은 비율로 계산한다.
- 그림 너비는 단 너비를 넘지 않게 한다. 한 문제에 (가)(나)가 나란히 있으면 둘의 합이 단 너비 안에 들어가게 한다.
- 모든 그림에서 글자 크기와 선 굵기를 똑같이 맞춘다 (아래 스타일). 그래야 한 시험지 안에서 그림들의 느낌이 통일된다.

### 3. 그림 그리기 (공통 템플릿)

그림마다 아래 템플릿으로 스크립트를 만든다. 좌표 단위가 mm이므로, 원본에서 잰 위치를 그대로 옮기면 된다. `bbox_inches="tight"`는 쓰지 않는다 (크기가 바뀐다).

```python
import glob, matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
from matplotlib import font_manager as fm
from matplotlib.patches import Rectangle, Circle, FancyArrowPatch

# 한글 폰트 찾기 (Noto CJK 또는 나눔)
cands = glob.glob("/usr/share/fonts/**/*CJK*Regular*", recursive=True) + \
        glob.glob("/usr/share/fonts/**/Nanum*.ttf", recursive=True)
fm.fontManager.addfont(cands[0])
plt.rcParams["font.family"] = fm.FontProperties(fname=cands[0]).get_name()
plt.rcParams["mathtext.fontset"] = "stix"   # 변수는 시험지처럼 기울임 세리프체

LW = 0.8   # 선 굵기(pt)
FS = 9     # 글자 크기(pt) - 본문 10pt 시험지 기준

def canvas(w_mm, h_mm):
    """실제 크기 w_mm x h_mm 그림. 좌표 단위 = mm"""
    fig = plt.figure(figsize=(w_mm/25.4, h_mm/25.4), dpi=300)
    ax = fig.add_axes([0, 0, 1, 1])
    ax.set_xlim(0, w_mm); ax.set_ylim(0, h_mm)
    ax.set_aspect("equal"); ax.axis("off")
    return fig, ax

def graph(fig, w_mm, h_mm, x0, y0, gw, gh):
    """그래프 영역을 mm 위치로 넣기 (x0,y0: 왼쪽 아래, gw,gh: 크기)"""
    g = fig.add_axes([x0/w_mm, y0/h_mm, gw/w_mm, gh/h_mm])
    for s in ["top", "right"]:
        g.spines[s].set_visible(False)
    for s in ["left", "bottom"]:
        g.spines[s].set_linewidth(LW)
    g.tick_params(width=LW, labelsize=FS)
    return g

def save(fig, name):
    fig.savefig(f"out/{name}.png", dpi=300, facecolor="white")
    plt.close(fig)
```

자주 쓰는 표현:
- 벽, 바닥 빗금: `Rectangle(..., fill=False, hatch="////", lw=LW)`
- 화살표: `FancyArrowPatch(시작, 끝, arrowstyle="-|>", mutation_scale=8, lw=LW, color="k")`
- 점선: `ls="--"`, 점선 원: `Circle(..., fill=False, ls="--")`
- 변수: `"$m$"`, `"$2m$"`, `"$t_0$"`, `"$\\Delta p_A$"` (mathtext)
- 그래프 축 끝 화살표: `annotate("", xy=끝, xytext=원점, arrowprops=dict(arrowstyle="-|>", lw=LW))`, `annotation_clip=False`
- 회색 음영 영역: `facecolor="0.85"`
- 그래프 곡선은 원본의 꼭짓점, 교점, 끝점 위치가 맞도록 함수를 고른다 (예: sin² 모양, 가우시안). 넓이 비교처럼 문제 조건에 걸린 성질이 있으면 그 조건이 성립하게 그린다.

### 4. 검수 (그림마다 반드시)

- 저장한 PNG를 직접 열어 보고, `crops/`의 원본 조각과 나란히 비교한다.
- 확인할 것: 빠진 요소가 없는지, 라벨(A, B, (가), $t_0$ 등)이 맞는지, 비율과 위치가 원본과 비슷한지, 글자가 선과 겹치지 않는지, 학생 필기가 섞이지 않았는지.
- 틀린 부분은 고쳐서 다시 저장하고 다시 본다.

### 5. 문제 글 옮기기

`out/page_text.txt`에 문제 순서대로 적는다. 그림 자리는 `[그림 6-1]`처럼 표시한다 (파일 이름과 맞춘다).

수식은 한글 수식편집기 문법으로 적고 `⟦ ⟧`로 감싼다. 사용자는 한글에서 수식 입력(Ctrl+N, M)을 열고 괄호 안 내용을 붙여넣으면 된다.

| 원본 | 한글 수식 |
|---|---|
| a/b 분수 | `{a} over {b}` |
| 루트 | `sqrt {x}` |
| 아래첨자 t₀ | `t _{0}` |
| 위첨자 x² | `x ^{2}` |
| Δp_A | `DELTA p _{A}` |
| 곱하기 | `times`, `cdot` |
| 벡터, 윗줄 | `vec {v}`, `bar {AB}` |
| 그리스 문자 | `alpha`, `theta`, `omega` |
| 단위(정자체) | `rm {m/s}` |

선지, <보기>의 ㄱ/ㄴ/ㄷ, 배점([3.2점])도 원본대로 옮긴다.

### 6. 전달

- 그림 파일 이름: `p{문제번호}_{순번}.png` (예: `p6_1.png`, `p6_2.png`)
- 그림이 많으면 `out/` 폴더를 zip으로 묶어 하나로 보낸다. `page_text.txt`도 함께 보낸다.
- 마지막 보고는 짧게 한다:
  - 그림 목록과 각 크기(mm) 표
  - `[판독불가]` 위치 목록
  - 한 줄 안내: 한글에 넣었을 때 크기가 다르게 보이면, 그림 속성에서 너비를 표의 mm 값으로 지정하면 된다.