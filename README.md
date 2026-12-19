# studymax — Claude 스킬 모음

학원·학교 수업 준비를 돕는 Claude 스킬 42개입니다. 공통 스킬과 국어·영어·수학·사회·과학 과목별 스킬로 나뉘어 있습니다.

## 설치

1. `skill-files/<과목>/` 폴더에서 원하는 `.skill` 파일을 내려받습니다.
2. Claude 설정의 스킬 메뉴에서 업로드합니다. (조직·요금제 설정에 따라 업로드가 제한될 수 있습니다.)

폴더째 쓰려면 각 스킬 폴더의 `SKILL.md`를 사용하세요.

## 추천 흐름 (유형별 기출문제집 만들기)

`exam-figure-redraw` → `exam-problem-classifier` → `type-worksheet-builder` → 과목별 `*-solution-writer` → `worksheet-quality-checker`

## 스킬 목록

### 공통 (모든 과목) (8개) — `common/`

| 스킬 | 설명 |
|---|---|
| [`exam-figure-redraw`](common/exam-figure-redraw/SKILL.md) | 시험지 사진 한 장(문제 여러 개, 글+그림)을 받아 문제 글은 한글 수식 형식으로 옮기고, 그림은 코드로 깨끗하게 새로 그려 시험지 단 너비에 맞는 크기의 PNG로 만들 때 사용. |
| [`exam-prep-planner`](common/exam-prep-planner/SKILL.md) | 학교 시험 범위, 시험 날짜, 수업 횟수를 받아 내신 대비 수업 일정표(회차별 진도, 문제지, 테스트)를 짤 때 사용. 모든 과목. |
| [`exam-problem-classifier`](common/exam-problem-classifier/SKILL.md) | 학교 기출문제(사진, PDF, 옮긴 텍스트)를 단원·개념·유형·난이도로 태그해서 문제은행 엑셀로 정리할 때 사용. 모든 과목 내신 기출의 유형별 정리용. |
| [`school-exam-trend-report`](common/school-exam-trend-report/SKILL.md) | 문제은행 엑셀로 특정 학교의 과목별 내신 출제 경향(단원 비중, 반복 유형, 난이도, 연도별 변화)을 분석해 수업 준비나 학부모 설명회용 리포트를 만들 때 사용. |
| [`student-progress-report`](common/student-progress-report/SKILL.md) | 학생의 시험 점수, 과제, 출결, 수업 메모를 받아 학부모 상담용 또는 월간 학습 리포트를 쓸 때 사용. 모든 과목. |
| [`type-worksheet-builder`](common/type-worksheet-builder/SKILL.md) | 문제은행 엑셀에서 원하는 단원·유형·학교·난이도의 기출을 골라 유형별 문제지(문제+그림+출처+정답표)로 묶을 때 사용. 한글에 붙여넣기 좋은 형식으로 만든다. |
| [`worksheet-quality-checker`](common/worksheet-quality-checker/SKILL.md) | 배포 전 문제지·시험지·정답표를 검수할 때 사용. 오탈자, 번호 누락·중복, 정답표 불일치, 정답이 둘이거나 없는 문항, 그림 번호 오류를 찾아 목록으로 준다. 모든 과목. |
| [`wrong-answer-note-maker`](common/wrong-answer-note-maker/SKILL.md) | 학생이 틀린 문제 번호(또는 채점된 시험지 사진)를 받아 학생별 오답노트(틀린 문제, 관련 개념, 비슷한 유형 재도전 문제)를 만들 때 사용. 모든 과목. |

### 국어 (7개) — `korean/`

| 스킬 | 설명 |
|---|---|
| [`korean-essay-grader`](korean/korean-essay-grader/SKILL.md) | 국어 서술형·논술형 답안의 채점 기준(내용·조건·표현)을 만들고, 학생 답안을 채점·첨삭할 때 사용. |
| [`korean-grammar-drill`](korean/korean-grammar-drill/SKILL.md) | 국어 문법(음운 변동, 품사, 형태소, 문장 성분, 높임·시제, 중세 국어 등) 개념 정리와 연습 문제를 만들 때 사용. 예시와 정답을 한 번 더 검증한다. |
| [`korean-literature-question-maker`](korean/korean-literature-question-maker/SKILL.md) | 사용자가 준 문학 작품(시, 소설, 수필, 고전) 지문으로 내신형 객관식·서술형 문항을 만들 때 사용. 선지마다 지문 근거를 확인한다. |
| [`korean-nonfiction-question-maker`](korean/korean-nonfiction-question-maker/SKILL.md) | 사용자가 준 비문학(독서) 지문으로 내용 일치, 추론, 보기 적용, 어휘 문항을 만들 때 사용. 선지마다 지문 근거 문장을 확인한다. |
| [`korean-passage-analyzer`](korean/korean-passage-analyzer/SKILL.md) | 국어 문학·비문학 지문을 수업용으로 분석할 때 사용. 문단 구조, 주제, 핵심 개념, 표현상 특징, 출제 포인트를 정리한다. 지문은 사용자가 준 텍스트만 쓴다. |
| [`korean-solution-writer`](korean/korean-solution-writer/SKILL.md) | 국어 기출·문제집 문항의 해설지를 쓸 때 사용. 선지마다 지문 근거와 O/X 이유를 적고, 정답지와 판단이 다르면 표시한다. |
| [`korean-vocab-list`](korean/korean-vocab-list/SKILL.md) | 국어 지문에서 어려운 어휘, 한자어, 고유어, 관용 표현, 고전 어휘를 뽑아 뜻과 예문을 정리하고 어휘 테스트를 만들 때 사용. |

### 영어 (7개) — `english/`

| 스킬 | 설명 |
|---|---|
| [`english-blank-memorization`](english/english-blank-memorization/SKILL.md) | 영어 교과서·부교재 본문 암기용 학습지(단계별 빈칸, 첫 글자 힌트, 우리말 보고 영작, 순서 섞기)를 만들 때 사용. 내신 본문 암기 대비용. |
| [`english-grammar-question-maker`](english/english-grammar-question-maker/SKILL.md) | 영어 본문에서 내신형 어법 문항(밑줄 어법 판단, 네모 고르기, 틀린 것 고쳐 쓰기)을 만들 때 사용. 정답이 하나로만 성립하는지 문장마다 확인한다. |
| [`english-passage-analyzer`](english/english-passage-analyzer/SKILL.md) | 영어 교과서·모의고사·부교재 본문을 문장별로 분석할 때 사용. 해석, 구문(주어·동사·수식), 어법 포인트, 핵심 어휘, 주제·요지를 정리한다. 본문은 사용자가 준 텍스트만 쓴다. |
| [`english-passage-variant`](english/english-passage-variant/SKILL.md) | 영어 본문으로 내신 변형 문제(주제·제목, 순서 배열, 문장 삽입, 빈칸 추론, 요약문 완성, 무관한 문장, 내용 일치)를 만들 때 사용. 정답이 하나인지 근거와 함께 확인한다. |
| [`english-solution-writer`](english/english-solution-writer/SKILL.md) | 영어 기출·모의고사·문제집 문항의 해설지(전문 해석, 정답 근거, 선지별 오답 이유, 구문·어휘)를 쓸 때 사용. 정답지와 판단이 다르면 표시한다. |
| [`english-vocab-test-maker`](english/english-vocab-test-maker/SKILL.md) | 영어 본문이나 단어 목록으로 단어장과 단어 시험지(뜻 쓰기, 영어 쓰기, 문맥 빈칸, 동의어·반의어)를 여러 버전으로 만들 때 사용. |
| [`english-writing-grader`](english/english-writing-grader/SKILL.md) | 영어 서술형(조건 영작, 요약, 어법 고쳐 쓰기, 자유 영작) 채점 기준을 만들고 학생 답안을 채점·첨삭할 때 사용. |

### 수학 (7개) — `math/`

| 스킬 | 설명 |
|---|---|
| [`math-concept-summary`](math/math-concept-summary/SKILL.md) | 수학 단원의 개념·공식 정리 프린트(정의, 공식, 대표 유형 예제, 실수 포인트, 확인 문제)를 만들 때 사용. |
| [`math-descriptive-grader`](math/math-descriptive-grader/SKILL.md) | 수학 서술형 문항의 단계별 채점 기준(부분 점수)을 만들고, 학생 풀이(사진·텍스트)를 그 기준으로 채점·첨삭할 때 사용. |
| [`math-error-diagnosis`](math/math-error-diagnosis/SKILL.md) | 학생이 손으로 푼 수학 풀이 사진을 보고 처음 틀린 지점, 오류 종류(개념·계산·조건 누락·해석), 고칠 방법을 진단할 때 사용. |
| [`math-hwp-equation-converter`](math/math-hwp-equation-converter/SKILL.md) | LaTeX 수식, 사진 속 수식, 일반 텍스트 수식을 한글(HWP) 수식편집기 문법으로 바꾸거나, 이미 쓴 한글 수식 스크립트의 오류를 검사할 때 사용. |
| [`math-solution-writer`](math/math-solution-writer/SKILL.md) | 수학 문제(내신 기출, 문제집)의 해설지를 쓸 때 사용. 풀이를 sympy로 검산하고, 정답지와 다르면 표시하며, 수식은 한글 수식 형식으로 쓴다. |
| [`math-step-hint-maker`](math/math-step-hint-maker/SKILL.md) | 어려운 수학 문제를 학생이 스스로 풀 수 있게 단계별 힌트 카드(힌트 1→2→3, 마지막에 풀이)로 만들 때 사용. 고난도·킬러 문항 클리닉용. |
| [`math-variant-maker`](math/math-variant-maker/SKILL.md) | 수학 기출문제에서 숫자·조건·묻는 것을 바꾼 변형 문항(쌍둥이 문제)을 만들 때 사용. 답이 깔끔하게 나오고 하나로 정해지는지 sympy로 검증한다. |

### 사회 (6개) — `social/`

| 스킬 | 설명 |
|---|---|
| [`social-concept-summary`](social/social-concept-summary/SKILL.md) | 사회·역사·지리·윤리·경제·정치와 법 단원의 개념 정리 프린트(핵심 개념, 비교표, 사례, 헷갈리는 포인트, 확인 문제)를 만들 때 사용. 바뀌는 사실은 최신 자료로 확인한다. |
| [`social-data-question-maker`](social/social-data-question-maker/SKILL.md) | 사회 과목 자료 해석 문항(통계표, 그래프, 지도, 사료, 신문 기사형 제시문)을 만들 때 사용. 자료 수치와 정답을 코드로 검증하고, 실제 통계를 쓰면 출처와 기준 연도를 적는다. |
| [`social-descriptive-grader`](social/social-descriptive-grader/SKILL.md) | 사회·역사 서술형 문항의 채점 기준(핵심 개념, 근거 자료, 논리)을 만들고 학생 답안을 채점·첨삭할 때 사용. |
| [`social-ox-quiz`](social/social-ox-quiz/SKILL.md) | 사회·역사 단원의 OX 퀴즈, 빈칸 채우기, 연결하기 문제를 수업 시작·마무리 확인용으로 빠르게 만들 때 사용. 버전 여러 개로 섞을 수 있다. |
| [`social-solution-writer`](social/social-solution-writer/SKILL.md) | 사회·역사·지리·윤리 기출과 문제집 문항의 해설지를 쓸 때 사용. 자료 분석, 선지별 O/X 근거, 관련 개념을 적고, 정답지와 판단이 다르면 표시한다. |
| [`social-timeline-chart`](social/social-timeline-chart/SKILL.md) | 역사 연표, 시대별 비교표, 사건 인과 흐름도, 지역별 특징 비교표를 만들 때 사용. 연도와 사실을 확인하고 그림(PNG) 또는 표로 준다. |

### 과학 (7개) — `science/`

| 스킬 | 설명 |
|---|---|
| [`science-concept-summary`](science/science-concept-summary/SKILL.md) | 과학 단원의 개념 정리 프린트(핵심 개념, 공식과 단위, 자주 나오는 그래프, 헷갈리는 포인트, 확인 문제)를 만들 때 사용. |
| [`science-data-graph-question`](science/science-data-graph-question/SKILL.md) | 과학 그래프·표·자료 해석 문항(속도-시간, 용해도 곡선, 개체수 변화 등)을 데이터부터 만들어 문항과 그림까지 만들 때 사용. 그래프가 문제 조건을 만족하는지 계산으로 확인한다. |
| [`science-descriptive-grader`](science/science-descriptive-grader/SKILL.md) | 과학 서술형 문항의 채점 기준표(핵심 요소, 부분 점수)를 만들고, 학생 서술형 답안을 그 기준으로 채점·첨삭할 때 사용. |
| [`science-experiment-question`](science/science-experiment-question/SKILL.md) | 과학 실험·탐구 과정(가설, 변인, 결과표)을 바탕으로 내신형 탐구 문항(보기 ㄱㄴㄷ, 서술형)을 만들 때 사용. 결과 데이터가 과학적으로 맞는지 검증한다. |
| [`science-misconception-check`](science/science-misconception-check/SKILL.md) | 과학 단원의 대표 오개념을 진단하는 문항 세트를 만들거나, 학생 답안을 보고 어떤 오개념이 있는지 분석할 때 사용. |
| [`science-solution-writer`](science/science-solution-writer/SKILL.md) | 과학(물리 등) 기출·내신 문제의 해설지를 쓸 때 사용. 계산은 코드로 검증하고, 보기 ㄱㄴㄷ마다 판정 이유를 적고, 수식은 한글 수식 형식으로 쓴다. |
| [`science-variant-maker`](science/science-variant-maker/SKILL.md) | 과학(물리 등) 기출문제를 바탕으로 숫자·조건·그래프를 바꾼 변형 문항을 만들 때 사용. 정답이 하나로 성립하는지 코드로 검증하고 해설과 변경점을 함께 준다. |

## 공통 원칙

- 읽을 수 없는 부분, 없는 정답, 불확실한 사실은 짐작해서 채우지 않고 `[판독불가]`·`확인 필요`로 표시합니다.
- 계산·통계·글자 수는 코드로 계산합니다. 문항을 만들면 정답이 하나인지 검증합니다.
- 작품·교과서 본문은 사용자가 준 텍스트만 사용합니다.
- 채점 결과는 참고용이며 최종 점수는 선생님이 확정합니다.

## 한계

- HWP 파일을 바로 만들지는 않습니다. 한글에 붙여넣기 좋은 텍스트(수식은 `⟦ ⟧` 안에 한글 수식 문법)와 그림 파일로 나옵니다.
- 그림 크기는 사진에서 잰 비율로 계산한 근사값입니다.

## 주의

시험 문제, 교과서, 문학 작품의 저작권은 원저작자에게 있을 수 있습니다. 변환하거나 만든 자료를 배포하기 전에 이용 권한을 확인하세요.
