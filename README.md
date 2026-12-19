# studymax — Claude 스킬 모음

공부와 수업 준비를 돕는 Claude 스킬 93개입니다. **학생용 51개**와 **선생님용 42개**로 나뉘고, 각각 공통·국어·영어·수학·사회·과학으로 분류돼 있습니다.

## 설치

1. `skill-files/student/<과목>/` 또는 `skill-files/teacher/<과목>/`에서 원하는 `.skill` 파일을 내려받습니다.
2. Claude 설정의 스킬 메뉴에서 업로드합니다. (조직·요금제 설정에 따라 업로드가 제한될 수 있습니다.)

폴더째 쓰려면 각 스킬 폴더의 `SKILL.md`를 사용하세요.

## 목차

- [학생용 (51개)](#학생용)
- [선생님용 (42개)](#선생님용)

## 학생용

혼자 공부할 때 쓰는 스킬입니다. 연습할 때는 답 대신 힌트부터 주고, 제출할 과제는 대신 써 주지 않고 질문과 피드백으로 돕습니다.

### 공통 (모든 과목) (16개) — `student/common/`

| 스킬 | 설명 |
|---|---|
| [`daily-study-log`](student/common/daily-study-log/SKILL.md) | 오늘 공부한 내용을 말하면 공부 기록(한 일, 걸린 시간, 이해도, 내일 할 일)으로 정리하고 일주일 단위로 돌아볼 때 사용. 학생용. |
| [`exam-review-analyzer`](student/common/exam-review-analyzer/SKILL.md) | 시험이 끝난 뒤 점수, 틀린 문제, 시간 사용을 분석해서 실수 유형과 다음 시험 전략을 정리할 때 사용. 학생용, 모든 과목. |
| [`exam-time-strategy`](student/common/exam-time-strategy/SKILL.md) | 과목별 시험 시간과 문항 구성을 받아 문항당 시간 배분, 푸는 순서, 검토 시간을 짜고 실전 연습 방법을 알려줄 때 사용. 학생용. |
| [`feynman-explainer`](student/common/feynman-explainer/SKILL.md) | 학생이 배운 개념을 자기 말로 설명하면 빠진 부분, 틀린 부분, 애매한 부분을 찾아 질문으로 되돌려줄 때 사용 (파인만 학습법). 학생용, 모든 과목. |
| [`flashcard-maker`](student/common/flashcard-maker/SKILL.md) | 교과서, 필기, 단어 목록으로 암기 카드(앞면 질문/뒷면 답)를 만들고 간격 반복 복습 일정을 짤 때 사용. 학생용, 모든 과목. |
| [`focus-routine-coach`](student/common/focus-routine-coach/SKILL.md) | 집중이 안 되거나 공부를 미룰 때 공부 루틴(집중·휴식 시간, 환경, 시작 방법)을 학생 상황에 맞게 같이 짤 때 사용. 학생용. |
| [`inquiry-report-guide`](student/common/inquiry-report-guide/SKILL.md) | 과목 탐구 보고서·소논문의 주제 정하기, 탐구 질문 만들기, 자료 찾기, 보고서 구조, 출처 표기를 도와줄 때 사용. 보고서를 대신 쓰지 않는다. 학생용. |
| [`mind-map-maker`](student/common/mind-map-maker/SKILL.md) | 단원이나 개념들의 관계를 마인드맵·개념도 그림(PNG)으로 그릴 때 사용. 학생용, 모든 과목. |
| [`my-wrong-answer-notebook`](student/common/my-wrong-answer-notebook/SKILL.md) | 틀린 문제(사진 또는 텍스트)를 모아 나만의 오답노트로 정리하고, 틀린 이유를 분류해 다시 풀 날짜를 정할 때 사용. 학생용, 모든 과목. |
| [`note-summarizer`](student/common/note-summarizer/SKILL.md) | 교과서 페이지, 필기 사진, 수업 프린트를 요약 노트(핵심 개념, 키워드, 비교표, 외울 것)로 정리할 때 사용. 학생용, 모든 과목. |
| [`performance-task-guide`](student/common/performance-task-guide/SKILL.md) | 수행평가(보고서, 글쓰기, 발표, 포트폴리오)의 주제 잡기, 계획, 구조, 자기 점검을 도와줄 때 사용. 제출할 글을 대신 써 주지 않고 질문과 피드백으로 돕는다. 학생용. |
| [`photo-problem-tutor`](student/common/photo-problem-tutor/SKILL.md) | 모르는 문제 사진을 올리면 바로 답을 주지 않고 단계별 힌트로 스스로 풀게 도와줄 때 사용. 학생이 원하면 풀이와 정답을 준다. 모든 과목. |
| [`presentation-coach`](student/common/presentation-coach/SKILL.md) | 발표 수행평가나 수업 발표를 준비할 때 사용. 발표 구조, 슬라이드 구성, 대본 점검, 예상 질문, 시간 맞추기 연습을 돕는다. 학생용. |
| [`self-quiz-maker`](student/common/self-quiz-maker/SKILL.md) | 교과서, 필기, 프린트를 주면 셀프 테스트 문제(객관식, OX, 빈칸, 서술형)를 만들고 대화로 채점해 줄 때 사용. 학생용, 모든 과목. |
| [`study-planner`](student/common/study-planner/SKILL.md) | 시험 날짜, 과목별 범위, 하루 공부 가능 시간을 받아 시험 대비 공부 계획표(날짜별 과목·분량·복습)를 짤 때 사용. 학생용. |
| [`vocab-notebook-maker`](student/common/vocab-notebook-maker/SKILL.md) | 교과서, 필기, 프린트, 사진에서 외울 단어·용어를 뽑아 나만의 단어장(엑셀, 가리고 외우기 인쇄용)으로 만들고, 공부할 때마다 단어를 더하며 모르는 단어 위주로 퀴즈할 때 사용. 학생용, 모든 과목 (영어 단어, 국어 어휘, 사회·과학 용어 등). |

### 국어 (7개) — `student/korean/`

| 스킬 | 설명 |
|---|---|
| [`korean-choice-reasoning-coach`](student/korean/korean-choice-reasoning-coach/SKILL.md) | 국어 객관식 문제를 풀 때 선지마다 지문 근거를 찾아 O/X를 판단하는 연습을 시킬 때 사용. 감으로 푸는 습관을 고치는 훈련. 학생용. |
| [`korean-grammar-quiz`](student/korean/korean-grammar-quiz/SKILL.md) | 국어 문법(음운 변동, 품사, 형태소, 문장 성분, 높임, 시제 등)을 개념 확인과 퀴즈로 공부할 때 사용. 예시를 하나하나 검증한다. 학생용. |
| [`korean-literary-terms`](student/korean/korean-literary-terms/SKILL.md) | 문학 개념어(반어, 역설, 감정 이입, 객관적 상관물, 시점, 액자 구성 등)를 뜻, 구별법, 예시로 정리하고 퀴즈할 때 사용. 학생용. |
| [`korean-literature-study`](student/korean/korean-literature-study/SKILL.md) | 학생이 준 시·소설·고전 작품 지문으로 감상 정리(화자·인물, 정서, 표현법, 주제)를 하고 스스로 해석해 보게 도울 때 사용. 학생용. |
| [`korean-reading-trainer`](student/korean/korean-reading-trainer/SKILL.md) | 비문학 지문을 읽고 학생이 문단 요약·주제·구조를 직접 써 보면 피드백하며 독해력을 훈련할 때 사용. 지문은 학생이 준 것만 쓴다. 학생용. |
| [`korean-vocab-cards`](student/korean/korean-vocab-cards/SKILL.md) | 국어 지문이나 교과서에서 모르는 어휘·한자어·관용 표현·고전 어휘를 뜻과 예문이 있는 카드로 정리하고 퀴즈할 때 사용. 학생용. |
| [`korean-writing-feedback`](student/korean/korean-writing-feedback/SKILL.md) | 학생이 쓴 국어 서술형 답안, 감상문, 논술문을 평가 기준에 맞춰 피드백하고 스스로 고쳐 쓰게 도울 때 사용. 학생용. |

### 영어 (8개) — `student/english/`

| 스킬 | 설명 |
|---|---|
| [`english-grammar-practice`](student/english/english-grammar-practice/SKILL.md) | 영어 문법 단원(시제, 관계사, 분사, 가정법, 수일치 등)을 개념 확인과 단계별 연습 문제로 공부할 때 사용. 학생용. |
| [`english-listening-script-study`](student/english/english-listening-script-study/SKILL.md) | 영어 듣기 문제 스크립트로 들리지 않은 부분 확인, 연음·축약 정리, 받아쓰기 연습을 할 때 사용. 학생용. |
| [`english-passage-recall`](student/english/english-passage-recall/SKILL.md) | 교과서·부교재 영어 본문 암기를 셀프 테스트(빈칸, 첫 글자 힌트, 해석 보고 영작, 문장 순서)로 연습할 때 사용. 본문은 학생이 준 것만 쓴다. 학생용. |
| [`english-reading-coach`](student/english/english-reading-coach/SKILL.md) | 영어 지문을 읽을 때 주제 찾기, 문장 연결, 빈칸·순서·삽입 문제 푸는 사고 과정을 단계별로 연습시킬 때 사용. 학생용. |
| [`english-sentence-structure-coach`](student/english/english-sentence-structure-coach/SKILL.md) | 긴 영어 문장을 학생이 직접 끊어 읽고 주어·동사·수식어를 찾게 하며 구문 분석을 연습시킬 때 사용. 학생용. |
| [`english-speaking-practice`](student/english/english-speaking-practice/SKILL.md) | 영어 말하기 수행평가·발표·인터뷰를 준비할 때 사용. 답변 구조 만들기, 학생이 쓴 스크립트 다듬기, 예상 질문 연습을 대화로 한다. 학생용. |
| [`english-word-memorizer`](student/english/english-word-memorizer/SKILL.md) | 영어 단어 목록이나 본문으로 단어 암기(뜻, 예문, 파생어, 헷갈리는 단어)를 돕고 대화형 단어 퀴즈를 할 때 사용. 학생용. |
| [`english-writing-feedback`](student/english/english-writing-feedback/SKILL.md) | 학생이 쓴 영어 문장·서술형 답안·에세이를 문법, 조건, 내용, 표현으로 점검하고 스스로 고치게 도울 때 사용. 학생용. |

### 수학 (8개) — `student/math/`

| 스킬 | 설명 |
|---|---|
| [`math-calculation-drill`](student/math/math-calculation-drill/SKILL.md) | 계산 실수를 줄이기 위한 계산 연습(분수, 지수, 인수분해, 방정식, 미분 등)을 단계별로 내고 정확도와 시간을 기록할 때 사용. 학생용. |
| [`math-concept-explainer`](student/math/math-concept-explainer/SKILL.md) | 수학 개념이 왜 그런지(정의, 원리, 그림, 예)를 학생 수준에 맞춰 이해하게 설명하고 확인 질문을 할 때 사용. 학생용. |
| [`math-formula-cards`](student/math/math-formula-cards/SKILL.md) | 수학 단원 공식을 성립 조건, 쓰는 상황, 유도 과정과 함께 카드로 정리하고 퀴즈할 때 사용. 학생용. |
| [`math-graph-visualizer`](student/math/math-graph-visualizer/SKILL.md) | 함수 그래프(일차·이차·지수·로그·삼각함수 등)를 그려서 계수나 조건이 바뀔 때 모양이 어떻게 변하는지 이해하게 도울 때 사용. 학생용. |
| [`math-hint-tutor`](student/math/math-hint-tutor/SKILL.md) | 막힌 수학 문제를 답 대신 단계별 힌트로 스스로 풀게 도울 때 사용. 학생 풀이 지점에서 시작하고, 원하면 전체 풀이를 준다. 학생용. |
| [`math-mistake-checker`](student/math/math-mistake-checker/SKILL.md) | 학생이 직접 푼 수학 풀이(사진·텍스트)에서 처음 틀린 줄과 실수 종류를 찾아 알려줄 때 사용. 학생용. |
| [`math-proof-coach`](student/math/math-proof-coach/SKILL.md) | 수학 증명·서술형 풀이를 논리적으로 쓰는 연습을 도울 때 사용. 학생이 쓴 증명의 빈틈을 찾아 질문으로 되돌려준다. 학생용. |
| [`math-similar-practice`](student/math/math-similar-practice/SKILL.md) | 학생이 고른 수학 문제와 같은 유형의 연습 문제를 난이도별로 만들어 주고 대화로 채점할 때 사용. 정답은 sympy로 검증한다. 학생용. |

### 사회 (6개) — `student/social/`

| 스킬 | 설명 |
|---|---|
| [`ethics-thinkers-compare`](student/social/ethics-thinkers-compare/SKILL.md) | 윤리 과목 사상가(공자, 맹자, 칸트, 밀, 롤스 등)의 핵심 주장을 비교표로 정리하고 사상가 맞히기 퀴즈를 할 때 사용. 학생용. |
| [`geography-map-study`](student/social/geography-map-study/SKILL.md) | 지리 과목의 지역별 특징(기후, 지형, 산업, 인구)을 지도 그림과 비교표, 지역 맞히기 퀴즈로 공부할 때 사용. 학생용. |
| [`history-timeline-study`](student/social/history-timeline-study/SKILL.md) | 한국사·세계사 사건의 순서와 인과(배경→사건→결과)를 연표와 순서 맞추기 퀴즈로 공부할 때 사용. 학생용. |
| [`social-concept-cards`](student/social/social-concept-cards/SKILL.md) | 사회·역사·지리·윤리·경제·정치와 법 개념을 카드(정의, 사례, 헷갈리는 개념 비교)로 정리하고 퀴즈할 때 사용. 바뀌는 사실은 최신 자료로 확인한다. 학생용. |
| [`social-data-reading-practice`](student/social/social-data-reading-practice/SKILL.md) | 사회 과목 통계표·그래프·지도 자료 해석 문제를 푸는 방법(비율 vs 절댓값, 증가율 계산 등)을 연습할 때 사용. 학생용. |
| [`social-essay-feedback`](student/social/social-essay-feedback/SKILL.md) | 사회·역사 서술형 답안이나 논술(찬반, 원인 분석, 개념 적용)을 근거와 논리 중심으로 피드백할 때 사용. 학생용. |

### 과학 (6개) — `student/science/`

| 스킬 | 설명 |
|---|---|
| [`science-concept-explainer`](student/science/science-concept-explainer/SKILL.md) | 과학 개념(힘과 운동, 화학 반응, 세포, 지구계 등)을 원리부터 그림과 예로 이해하게 설명하고 확인 질문을 할 때 사용. 학생용. |
| [`science-formula-unit-cards`](student/science/science-formula-unit-cards/SKILL.md) | 과학 공식과 물리량의 단위, 기호의 뜻, 쓰는 상황을 카드로 정리하고 단위 변환 연습을 할 때 사용. 학생용. |
| [`science-graph-reading-practice`](student/science/science-graph-reading-practice/SKILL.md) | 과학 그래프(속도-시간, 온도-시간, 용해도 곡선 등)에서 기울기·넓이·교점 의미를 읽는 연습을 할 때 사용. 학생용. |
| [`science-lab-report-helper`](student/science/science-lab-report-helper/SKILL.md) | 과학 실험 보고서의 구조(목적, 가설, 변인, 방법, 결과, 결론)를 잡고 학생이 쓴 보고서를 점검할 때 사용. 대신 쓰지 않는다. 학생용. |
| [`science-misconception-selfcheck`](student/science/science-misconception-selfcheck/SKILL.md) | 과학 단원의 흔한 오개념을 OX·이유 쓰기 문제로 스스로 점검하고, 틀린 생각을 바로잡을 때 사용. 학생용. |
| [`science-problem-hint-tutor`](student/science/science-problem-hint-tutor/SKILL.md) | 막힌 과학 문제(물리·화학·생명·지구과학)를 단계별 힌트로 스스로 풀게 도울 때 사용. 보기 ㄱㄴㄷ 판단과 계산 문제 모두. 학생용. |

## 선생님용

수업 준비, 문제 제작, 채점, 상담 자료를 돕는 스킬입니다.

추천 흐름 (유형별 기출문제집): `exam-figure-redraw` → `exam-problem-classifier` → `type-worksheet-builder` → 과목별 `*-solution-writer` → `worksheet-quality-checker`

### 공통 (모든 과목) (8개) — `teacher/common/`

| 스킬 | 설명 |
|---|---|
| [`exam-figure-redraw`](teacher/common/exam-figure-redraw/SKILL.md) | 시험지 사진 한 장(문제 여러 개, 글+그림)을 받아 문제 글은 한글 수식 형식으로 옮기고, 그림은 코드로 깨끗하게 새로 그려 시험지 단 너비에 맞는 크기의 PNG로 만들 때 사용. |
| [`exam-prep-planner`](teacher/common/exam-prep-planner/SKILL.md) | 학교 시험 범위, 시험 날짜, 수업 횟수를 받아 내신 대비 수업 일정표(회차별 진도, 문제지, 테스트)를 짤 때 사용. 모든 과목. |
| [`exam-problem-classifier`](teacher/common/exam-problem-classifier/SKILL.md) | 학교 기출문제(사진, PDF, 옮긴 텍스트)를 단원·개념·유형·난이도로 태그해서 문제은행 엑셀로 정리할 때 사용. 모든 과목 내신 기출의 유형별 정리용. |
| [`school-exam-trend-report`](teacher/common/school-exam-trend-report/SKILL.md) | 문제은행 엑셀로 특정 학교의 과목별 내신 출제 경향(단원 비중, 반복 유형, 난이도, 연도별 변화)을 분석해 수업 준비나 학부모 설명회용 리포트를 만들 때 사용. |
| [`student-progress-report`](teacher/common/student-progress-report/SKILL.md) | 학생의 시험 점수, 과제, 출결, 수업 메모를 받아 학부모 상담용 또는 월간 학습 리포트를 쓸 때 사용. 모든 과목. |
| [`type-worksheet-builder`](teacher/common/type-worksheet-builder/SKILL.md) | 문제은행 엑셀에서 원하는 단원·유형·학교·난이도의 기출을 골라 유형별 문제지(문제+그림+출처+정답표)로 묶을 때 사용. 한글에 붙여넣기 좋은 형식으로 만든다. |
| [`worksheet-quality-checker`](teacher/common/worksheet-quality-checker/SKILL.md) | 배포 전 문제지·시험지·정답표를 검수할 때 사용. 오탈자, 번호 누락·중복, 정답표 불일치, 정답이 둘이거나 없는 문항, 그림 번호 오류를 찾아 목록으로 준다. 모든 과목. |
| [`wrong-answer-note-maker`](teacher/common/wrong-answer-note-maker/SKILL.md) | 학생이 틀린 문제 번호(또는 채점된 시험지 사진)를 받아 학생별 오답노트(틀린 문제, 관련 개념, 비슷한 유형 재도전 문제)를 만들 때 사용. 모든 과목. |

### 국어 (7개) — `teacher/korean/`

| 스킬 | 설명 |
|---|---|
| [`korean-essay-grader`](teacher/korean/korean-essay-grader/SKILL.md) | 국어 서술형·논술형 답안의 채점 기준(내용·조건·표현)을 만들고, 학생 답안을 채점·첨삭할 때 사용. |
| [`korean-grammar-drill`](teacher/korean/korean-grammar-drill/SKILL.md) | 국어 문법(음운 변동, 품사, 형태소, 문장 성분, 높임·시제, 중세 국어 등) 개념 정리와 연습 문제를 만들 때 사용. 예시와 정답을 한 번 더 검증한다. |
| [`korean-literature-question-maker`](teacher/korean/korean-literature-question-maker/SKILL.md) | 사용자가 준 문학 작품(시, 소설, 수필, 고전) 지문으로 내신형 객관식·서술형 문항을 만들 때 사용. 선지마다 지문 근거를 확인한다. |
| [`korean-nonfiction-question-maker`](teacher/korean/korean-nonfiction-question-maker/SKILL.md) | 사용자가 준 비문학(독서) 지문으로 내용 일치, 추론, 보기 적용, 어휘 문항을 만들 때 사용. 선지마다 지문 근거 문장을 확인한다. |
| [`korean-passage-analyzer`](teacher/korean/korean-passage-analyzer/SKILL.md) | 국어 문학·비문학 지문을 수업용으로 분석할 때 사용. 문단 구조, 주제, 핵심 개념, 표현상 특징, 출제 포인트를 정리한다. 지문은 사용자가 준 텍스트만 쓴다. |
| [`korean-solution-writer`](teacher/korean/korean-solution-writer/SKILL.md) | 국어 기출·문제집 문항의 해설지를 쓸 때 사용. 선지마다 지문 근거와 O/X 이유를 적고, 정답지와 판단이 다르면 표시한다. |
| [`korean-vocab-list`](teacher/korean/korean-vocab-list/SKILL.md) | 국어 지문에서 어려운 어휘, 한자어, 고유어, 관용 표현, 고전 어휘를 뽑아 뜻과 예문을 정리하고 어휘 테스트를 만들 때 사용. |

### 영어 (7개) — `teacher/english/`

| 스킬 | 설명 |
|---|---|
| [`english-blank-memorization`](teacher/english/english-blank-memorization/SKILL.md) | 영어 교과서·부교재 본문 암기용 학습지(단계별 빈칸, 첫 글자 힌트, 우리말 보고 영작, 순서 섞기)를 만들 때 사용. 내신 본문 암기 대비용. |
| [`english-grammar-question-maker`](teacher/english/english-grammar-question-maker/SKILL.md) | 영어 본문에서 내신형 어법 문항(밑줄 어법 판단, 네모 고르기, 틀린 것 고쳐 쓰기)을 만들 때 사용. 정답이 하나로만 성립하는지 문장마다 확인한다. |
| [`english-passage-analyzer`](teacher/english/english-passage-analyzer/SKILL.md) | 영어 교과서·모의고사·부교재 본문을 문장별로 분석할 때 사용. 해석, 구문(주어·동사·수식), 어법 포인트, 핵심 어휘, 주제·요지를 정리한다. 본문은 사용자가 준 텍스트만 쓴다. |
| [`english-passage-variant`](teacher/english/english-passage-variant/SKILL.md) | 영어 본문으로 내신 변형 문제(주제·제목, 순서 배열, 문장 삽입, 빈칸 추론, 요약문 완성, 무관한 문장, 내용 일치)를 만들 때 사용. 정답이 하나인지 근거와 함께 확인한다. |
| [`english-solution-writer`](teacher/english/english-solution-writer/SKILL.md) | 영어 기출·모의고사·문제집 문항의 해설지(전문 해석, 정답 근거, 선지별 오답 이유, 구문·어휘)를 쓸 때 사용. 정답지와 판단이 다르면 표시한다. |
| [`english-vocab-test-maker`](teacher/english/english-vocab-test-maker/SKILL.md) | 영어 본문이나 단어 목록으로 단어장과 단어 시험지(뜻 쓰기, 영어 쓰기, 문맥 빈칸, 동의어·반의어)를 여러 버전으로 만들 때 사용. |
| [`english-writing-grader`](teacher/english/english-writing-grader/SKILL.md) | 영어 서술형(조건 영작, 요약, 어법 고쳐 쓰기, 자유 영작) 채점 기준을 만들고 학생 답안을 채점·첨삭할 때 사용. |

### 수학 (7개) — `teacher/math/`

| 스킬 | 설명 |
|---|---|
| [`math-concept-summary`](teacher/math/math-concept-summary/SKILL.md) | 수학 단원의 개념·공식 정리 프린트(정의, 공식, 대표 유형 예제, 실수 포인트, 확인 문제)를 만들 때 사용. |
| [`math-descriptive-grader`](teacher/math/math-descriptive-grader/SKILL.md) | 수학 서술형 문항의 단계별 채점 기준(부분 점수)을 만들고, 학생 풀이(사진·텍스트)를 그 기준으로 채점·첨삭할 때 사용. |
| [`math-error-diagnosis`](teacher/math/math-error-diagnosis/SKILL.md) | 학생이 손으로 푼 수학 풀이 사진을 보고 처음 틀린 지점, 오류 종류(개념·계산·조건 누락·해석), 고칠 방법을 진단할 때 사용. |
| [`math-hwp-equation-converter`](teacher/math/math-hwp-equation-converter/SKILL.md) | LaTeX 수식, 사진 속 수식, 일반 텍스트 수식을 한글(HWP) 수식편집기 문법으로 바꾸거나, 이미 쓴 한글 수식 스크립트의 오류를 검사할 때 사용. |
| [`math-solution-writer`](teacher/math/math-solution-writer/SKILL.md) | 수학 문제(내신 기출, 문제집)의 해설지를 쓸 때 사용. 풀이를 sympy로 검산하고, 정답지와 다르면 표시하며, 수식은 한글 수식 형식으로 쓴다. |
| [`math-step-hint-maker`](teacher/math/math-step-hint-maker/SKILL.md) | 어려운 수학 문제를 학생이 스스로 풀 수 있게 단계별 힌트 카드(힌트 1→2→3, 마지막에 풀이)로 만들 때 사용. 고난도·킬러 문항 클리닉용. |
| [`math-variant-maker`](teacher/math/math-variant-maker/SKILL.md) | 수학 기출문제에서 숫자·조건·묻는 것을 바꾼 변형 문항(쌍둥이 문제)을 만들 때 사용. 답이 깔끔하게 나오고 하나로 정해지는지 sympy로 검증한다. |

### 사회 (6개) — `teacher/social/`

| 스킬 | 설명 |
|---|---|
| [`social-concept-summary`](teacher/social/social-concept-summary/SKILL.md) | 사회·역사·지리·윤리·경제·정치와 법 단원의 개념 정리 프린트(핵심 개념, 비교표, 사례, 헷갈리는 포인트, 확인 문제)를 만들 때 사용. 바뀌는 사실은 최신 자료로 확인한다. |
| [`social-data-question-maker`](teacher/social/social-data-question-maker/SKILL.md) | 사회 과목 자료 해석 문항(통계표, 그래프, 지도, 사료, 신문 기사형 제시문)을 만들 때 사용. 자료 수치와 정답을 코드로 검증하고, 실제 통계를 쓰면 출처와 기준 연도를 적는다. |
| [`social-descriptive-grader`](teacher/social/social-descriptive-grader/SKILL.md) | 사회·역사 서술형 문항의 채점 기준(핵심 개념, 근거 자료, 논리)을 만들고 학생 답안을 채점·첨삭할 때 사용. |
| [`social-ox-quiz`](teacher/social/social-ox-quiz/SKILL.md) | 사회·역사 단원의 OX 퀴즈, 빈칸 채우기, 연결하기 문제를 수업 시작·마무리 확인용으로 빠르게 만들 때 사용. 버전 여러 개로 섞을 수 있다. |
| [`social-solution-writer`](teacher/social/social-solution-writer/SKILL.md) | 사회·역사·지리·윤리 기출과 문제집 문항의 해설지를 쓸 때 사용. 자료 분석, 선지별 O/X 근거, 관련 개념을 적고, 정답지와 판단이 다르면 표시한다. |
| [`social-timeline-chart`](teacher/social/social-timeline-chart/SKILL.md) | 역사 연표, 시대별 비교표, 사건 인과 흐름도, 지역별 특징 비교표를 만들 때 사용. 연도와 사실을 확인하고 그림(PNG) 또는 표로 준다. |

### 과학 (7개) — `teacher/science/`

| 스킬 | 설명 |
|---|---|
| [`science-concept-summary`](teacher/science/science-concept-summary/SKILL.md) | 과학 단원의 개념 정리 프린트(핵심 개념, 공식과 단위, 자주 나오는 그래프, 헷갈리는 포인트, 확인 문제)를 만들 때 사용. |
| [`science-data-graph-question`](teacher/science/science-data-graph-question/SKILL.md) | 과학 그래프·표·자료 해석 문항(속도-시간, 용해도 곡선, 개체수 변화 등)을 데이터부터 만들어 문항과 그림까지 만들 때 사용. 그래프가 문제 조건을 만족하는지 계산으로 확인한다. |
| [`science-descriptive-grader`](teacher/science/science-descriptive-grader/SKILL.md) | 과학 서술형 문항의 채점 기준표(핵심 요소, 부분 점수)를 만들고, 학생 서술형 답안을 그 기준으로 채점·첨삭할 때 사용. |
| [`science-experiment-question`](teacher/science/science-experiment-question/SKILL.md) | 과학 실험·탐구 과정(가설, 변인, 결과표)을 바탕으로 내신형 탐구 문항(보기 ㄱㄴㄷ, 서술형)을 만들 때 사용. 결과 데이터가 과학적으로 맞는지 검증한다. |
| [`science-misconception-check`](teacher/science/science-misconception-check/SKILL.md) | 과학 단원의 대표 오개념을 진단하는 문항 세트를 만들거나, 학생 답안을 보고 어떤 오개념이 있는지 분석할 때 사용. |
| [`science-solution-writer`](teacher/science/science-solution-writer/SKILL.md) | 과학(물리 등) 기출·내신 문제의 해설지를 쓸 때 사용. 계산은 코드로 검증하고, 보기 ㄱㄴㄷ마다 판정 이유를 적고, 수식은 한글 수식 형식으로 쓴다. |
| [`science-variant-maker`](teacher/science/science-variant-maker/SKILL.md) | 과학(물리 등) 기출문제를 바탕으로 숫자·조건·그래프를 바꾼 변형 문항을 만들 때 사용. 정답이 하나로 성립하는지 코드로 검증하고 해설과 변경점을 함께 준다. |

## 공통 원칙

- 읽을 수 없는 부분, 없는 정답, 불확실한 사실은 짐작해서 채우지 않고 `[판독불가]`·`확인 필요`로 표시합니다.
- 계산·통계·글자 수는 코드로 계산하고, 문항을 만들면 정답이 하나인지 검증합니다.
- 교과서·작품 본문은 사용자가 준 텍스트만 사용합니다.
- 채점 결과는 참고용이며 최종 점수는 선생님이 확정합니다.

## 한계

- HWP 파일을 바로 만들지는 않습니다. 한글에 붙여넣기 좋은 텍스트(수식은 `⟦ ⟧` 안에 한글 수식 문법)와 그림 파일로 나옵니다.

## 주의

시험 문제, 교과서, 문학 작품의 저작권은 원저작자에게 있을 수 있습니다. 변환하거나 만든 자료를 배포하기 전에 이용 권한을 확인하세요.
