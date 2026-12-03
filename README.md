# New Release Crawler (v0.7)

A crawler that monitors the latest press releases from major financial regulatory and standard-setting bodies and automatically sends email notifications for news matching preset keywords (ESG, AI, etc.).

---

## 🚀 Key Features
- **Automated Monitoring**: An external scheduler starts the GitHub Actions workflow daily at 10:39 AM KST, and at most one mail goes out per day. GitHub's own schedule, which often starts hours late, only sends when no mail has gone out for 26 hours.
- **Diverse Sources**: Supports FSB, BCBS, NGFS, PCAF (Global/Korea), Financial Services Commission (FSC), and Financial Supervisory Service (FSS).
- **Smart Filtering**: 
  - FSC/FSS materials are filtered based on core keywords (ESG, Climate, Carbon, AI, Artificial Intelligence, etc.) to send only relevant news as the main content.
  - Other general press releases are included in the 'Reference' section.
- **Duplicate Prevention**: Prevents duplicate notifications for already sent items using the `history.json` file.
- **Email Notifications**: Sends clean HTML-formatted reports using Gmail SMTP.

## 🛠 Monitored Institutions
- **FSB** (Financial Stability Board)
- **BCBS** (Basel Committee on Banking Supervision)
- **NGFS** (Network for Greening the Financial System)
- **PCAF** (Partnership for Carbon Accounting Financials)
- **Financial Services Commission** (FSC)
- **Financial Supervisory Service** (FSS)

## ⚙️ Setup Instructions (GitHub Actions)

After uploading this project to your GitHub repository, complete the following settings for proper operation.

### 1. Issue Gmail App Password
- Enable **2-Step Verification** for your Google account.
- Create and copy a 16-digit App Password for 'New Release Crawler' on the [App Passwords page](https://myaccount.google.com/apppasswords).

### 2. Register GitHub Secrets
Add the following three items in the **Settings > Secrets and variables > Actions** menu of your GitHub repository.

| Name | Description | Example |
| :--- | :--- | :--- |
| `GMAIL_USER` | Gmail address used for sending | `your-email@gmail.com` |
| `GMAIL_APP_PASSWORD` | 16-digit App Password generated above | `abcd efgh ijkl mnop` |
| `RELEASE_CRAWLER_RECIPIENTS` | Recipient email addresses (comma-separated) | `user1@kpmg.com, user2@gmail.com` |

### 3. Workflow Permission Settings
Permissions are required to update `history.json`.
- Go to **Settings > Actions > General**.
- In the **Workflow permissions** section, select **Read and write permissions** and save.

### 4. Daily Trigger (External Scheduler)
GitHub's own scheduled runs can start many hours late or be skipped, so a free external scheduler ([cron-job.org](https://cron-job.org)) calls the GitHub API every morning.
1. Create a token under **Settings > Developer settings > Personal access tokens > Fine-grained tokens**:
   - **Repository access**: Only select repositories → this repository
   - **Repository permissions**: Actions → Read and write (nothing else)
   - Set an expiration date and replace the token before it expires.
2. Create a cron job on cron-job.org with the settings below. A successful call returns HTTP 204, and a run appears in the Actions tab within seconds.

| Item | Value |
| :--- | :--- |
| URL | `https://api.github.com/repos/<owner>/<repo>/actions/workflows/daily_crawler.yml/dispatches` |
| Schedule | Every day at 10:39, time zone `Asia/Seoul` (optional: a second job at 11:39 as a retry) |
| Request method | `POST` |
| Headers | `Authorization: Bearer <token>`, `Accept: application/vnd.github+json`, `Content-Type: application/json` |
| Request body | `{"ref":"main"}` |
| Notifications | On failure |

## 📂 Directory Structure
```text
├── .github/workflows/
│   └── daily_crawler.yml   # GitHub Actions execution settings
├── new_release_crawler.py      # Crawling and email sending logic
├── requirements.txt            # Library dependencies
├── history.json                # Crawling history data
└── README.md                   # Project documentation
```

## 📝 License
This project was developed for internal automation of the KPMG Korea RC Department's FRMQ team.

<br>

---

# New Release Crawler (v0.7) - Korean Version

주요 금융 규제 및 표준 제정 기관의 최신 보도자료를 모니터링하고, 설정된 키워드(ESG, AI 등)에 해당하는 소식을 이메일로 자동 발송하는 크롤러입니다.

## 🚀 주요 기능
- **자동 모니터링**: 외부 스케줄러가 매일 KST 오전 10시 39분에 GitHub Actions를 실행하며, 메일은 하루 1통만 발송합니다. 수 시간씩 늦게 시작되곤 하는 GitHub 자체 정기 실행은 26시간 넘게 메일이 없을 때만 발송합니다.
- **다양한 소스**: FSB, BCBS, NGFS, PCAF(Global/Korea), 금융위원회(FSC), 금융감독원(FSS)을 지원합니다.
- **스마트 필터링**: 
  - 금융위/금감원 자료는 핵심 키워드(ESG, 기후, 탄소, AI, 인공지능 등)를 기준으로 필터링하여 관련 소식만 메인으로 발송합니다.
  - 그 외 일반 보도자료는 '참고' 섹션에 포함됩니다.
- **중복 방지**: `history.json` 파일을 통해 이미 발송한 항목은 중복 알림을 보내지 않습니다.
- **이메일 알림**: Gmail SMTP를 사용하여 깔끔한 HTML 형식의 리포트를 발송합니다.

## 🛠 모니터링 대상 기관
- **FSB** (Financial Stability Board)
- **BCBS** (Basel Committee on Banking Supervision)
- **NGFS** (Network for Greening the Financial System)
- **PCAF** (Partnership for Carbon Accounting Financials)
- **금융위원회** (FSC)
- **금융감독원** (FSS)

## ⚙️ 설정 방법 (GitHub Actions)

이 프로젝트를 자신의 GitHub 저장소에 올린 후, 아래 설정을 완료해야 정상적으로 작동합니다.

### 1. Gmail 앱 비밀번호 발급
- Google 계정의 **2단계 인증**을 활성화합니다.
- [앱 비밀번호 페이지](https://myaccount.google.com/apppasswords)에서 'New Release Crawler'용 16자리 앱 비밀번호를 생성하고 복사합니다.

### 2. GitHub Secrets 등록
GitHub 저장소의 **Settings > Secrets and variables > Actions** 메뉴에서 다음 3가지 항목을 추가합니다.

| 이름 | 설명 | 예시 |
| :--- | :--- | :--- |
| `GMAIL_USER` | 발송에 사용할 Gmail 주소 | `your-email@gmail.com` |
| `GMAIL_APP_PASSWORD` | 위에서 발급받은 16자리 앱 비밀번호 | `abcd efgh ijkl mnop` |
| `RELEASE_CRAWLER_RECIPIENTS` | 수신할 이메일 주소들 (쉼표로 구분) | `user1@kpmg.com, user2@gmail.com` |

### 3. Workflow 권한 설정
`history.json` 업데이트를 위해 권한 설정이 필요합니다.
- **Settings > Actions > General**로 이동합니다.
- **Workflow permissions** 섹션에서 **Read and write permissions**를 선택하고 저장합니다.

### 4. 매일 실행 호출 (외부 스케줄러)
GitHub 자체 정기 실행은 수 시간씩 늦거나 빠질 수 있어, 무료 외부 스케줄러([cron-job.org](https://cron-job.org))가 매일 아침 GitHub API를 호출합니다.
1. **Settings > Developer settings > Personal access tokens > Fine-grained tokens**에서 토큰을 만듭니다.
   - **Repository access**: Only select repositories → 이 저장소
   - **Repository permissions**: Actions → Read and write (그 외 권한 없음)
   - 만료일을 정하고, 만료 전에 새 토큰으로 바꿉니다.
2. cron-job.org에서 아래 설정으로 작업을 만듭니다. 호출에 성공하면 HTTP 204가 돌아오고, 몇 초 안에 Actions 탭에 실행이 나타납니다.

| 항목 | 값 |
| :--- | :--- |
| URL | `https://api.github.com/repos/<owner>/<repo>/actions/workflows/daily_crawler.yml/dispatches` |
| 일정 | 매일 10:39, 시간대 `Asia/Seoul` (선택: 재시도용으로 11:39 작업 하나 더) |
| 요청 방식 | `POST` |
| 헤더 | `Authorization: Bearer <토큰>`, `Accept: application/vnd.github+json`, `Content-Type: application/json` |
| 요청 본문 | `{"ref":"main"}` |
| 알림 | 실패 시 |

## 📂 폴더 구조
```text
├── .github/workflows/
│   └── daily_crawler.yml   # GitHub Actions 실행 설정
├── new_release_crawler.py      # 크롤링 및 이메일 발송 로직
├── requirements.txt            # 라이브러리 의존성
├── history.json                # 크롤링 이력 데이터
└── README.md                   # 프로젝트 설명서
```

## 📝 라이선스
본 프로젝트는 KPMG Korea RC본부 FRMQ팀 내부 업무 자동화 용도로 제작되었습니다.
