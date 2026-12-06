# Poetry Lab / 시 창작 연구실

A lightweight, browser-based workspace for contemporary poetry analysis and revision, especially Korean-language manuscripts. Built with AI-assisted coding, guided by the needs of a practicing poet.

## Features
- Live counts of non-whitespace Unicode code points, token surface forms, non-empty lines, and stanzas.
- Repeated token frequency and line-length visualization.
- Line-by-line draft comparison using longest common subsequence (LCS).
- Critical notes and plain-text export.

## Run
Open `index.html` in a modern browser. No installation, API key, external dependency, or account is required. To host via GitHub Pages, publish the root of the main branch.

## Privacy
The application processes input in the browser, does not transmit manuscript contents, and does not automatically store them. Only source code and an illustrative sample are included. Save your own notes locally before closing or refreshing the page.

## Limitations
Token counts use Unicode letter/number/mark sequences, not Korean morphological analysis. Line-level diff treats moved or edited lines as deletions and additions. Each comparison is limited to 1,500 lines per draft. Descriptive statistics do not establish poetic quality. No AI model or API is integrated in this version.

## Roadmap
Possible future work: cross-poem lexical comparison, manuscript organization, more granular revision comparison, and user-directed critical research workflows.

---

현대시 창작과 퇴고를 위한 브라우저 기반 도구입니다. 반복 어휘와 행·연의 형식적 특성을 살피고, 초고와 수정본을 비교하며, 비평 노트를 기록합니다. 입력한 원고는 서버로 전송하거나 자동 저장하지 않습니다. 정량적 지표는 해석을 돕는 관찰 자료이지 문학적 평가가 아닙니다.
