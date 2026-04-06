# Timetable

Express와 MySQL을 기반으로 동작하는 대학 강의 시간표 검색 및 조합 생성 프로젝트입니다.  
사용자는 강의를 검색한 뒤 시간표에 직접 추가하거나, 과목 그룹과 필터 조건을 지정해 가능한 시간표 조합을 생성할 수 있습니다.

## 주요 기능

- 강의 검색: 수업 방식, 이수 구분, 교수명, 학과/전공, 과목번호 또는 과목명으로 강의를 조회합니다.
- 시간표 편집: 검색 결과를 현재 시간표에 추가하고, 미리보기와 제거 기능으로 구성을 조정합니다.
- 강의 그룹 지정: 동일 그룹 안에서 대체 가능한 강의 조합을 묶어 시간표 생성 대상으로 사용할 수 있습니다.
- 필터 기반 생성: 공강 요일, 등교/하교 시간, 연강 조건, 이동 시간 등을 반영해 시간표 조합을 생성합니다.
- 다중 스레드 처리: `worker_threads`를 사용해 많은 조합을 병렬 계산합니다.

## 기술 스택

- Backend: Node.js, Express
- Database: MySQL, mysql2
- Frontend: HTML, CSS, JavaScript

## 프로젝트 구조

```text
.
├─ config/
│  └─ dbconfig.json
├─ public/
│  ├─ image/
│  ├─ scripts.js
│  ├─ styles.css
│  └─ timetable.html
├─ processGroupWorker.js
├─ svr.js
└─ README.md
```

## 실행 방법

### 1. 의존성 설치

```bash
npm install
```

### 2. 데이터베이스 설정

`config/dbconfig.json`에 MySQL 접속 정보를 입력합니다.

```json
{
  "host": "127.0.0.1",
  "user": "YOUR_USER",
  "password": "YOUR_PASSWORD",
  "database": "lecture_db"
}
```

필요한 테이블 및 프로시저는 현재 코드 기준으로 최소한 다음 항목을 사용합니다.

- `lecture`
- `subject`
- `time_info`
- `lectroom`
- `distance`
- `majorloop()` 저장 프로시저

### 3. 서버 실행

```bash
node svr.js
```

기본 실행 주소:

- `http://localhost:3000/public/timetable.html`

## 주요 엔드포인트

- `GET /categoryanddeptfromdb`: 학과/전공 목록과 강의실 간 이동 시간 데이터를 불러옵니다.
- `GET /process/search`: 검색 조건에 맞는 강의 목록을 조회합니다.
- `GET /process/getTime`: 특정 강의의 시간/강의실 정보를 조회합니다.
- `GET /process/filter`: 그룹과 필터 조건을 기준으로 시간표 조합을 생성합니다.

## 사용 흐름

1. 강의 검색 조건을 입력해 원하는 과목을 조회합니다.
2. 검색 결과를 현재 시간표에 추가하거나 그룹으로 분류합니다.
3. 시간표 생성기 화면에서 공강, 이동, 연강, 등하교 시간 조건을 설정합니다.
4. 생성된 시간표 조합을 페이지 단위로 탐색합니다.

## 스크린샷

이 저장소에는 아래 5개의 PNG 스크린샷 파일이 포함되어 있습니다.

### 1. 홈 화면

<img width="439" height="249" alt="Image" src="https://github.com/user-attachments/assets/38b6f34a-e212-4a65-8d34-6267208876a8" />

### 2. 시간표 생성기

<img width="434" height="240" alt="Image" src="https://github.com/user-attachments/assets/42f9b59f-3f84-44d5-93c7-7dbff87ea3f2" />

### 3. 필터링 옵션

<img width="296" height="231" alt="Image" src="https://github.com/user-attachments/assets/3c2b7c1e-9dc4-489d-8fc1-d38eb360a3d8" />

### 4. 강의 그룹 지정

<img width="331" height="433" alt="Image" src="https://github.com/user-attachments/assets/8317d7aa-832f-4be7-af74-e0a386844ec7" />

### 5. 시간표 조합 생성 결과

<img width="291" height="284" alt="Image" src="https://github.com/user-attachments/assets/03f680c5-5137-429b-a389-208b3a5a2cc1" />

## 참고 사항

- 현재 서버 포트는 `3000`으로 고정되어 있습니다.
- 프로젝트는 정적 파일을 `/public` 경로로 서빙합니다.
- 시간표 조합 생성은 데이터 양에 따라 계산 시간이 길어질 수 있습니다.
