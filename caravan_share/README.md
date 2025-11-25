# 🚐 CaravanShare (카라반 쉐어)

**CaravanShare**는 사용자가 원하는 카라반을 쉽고 빠르게 예약하고, 호스트는 자신의 카라반을 등록하여 수익을 창출할 수 있는 **P2P 카라반 공유 플랫폼**입니다.

## 🌟 주요 기능

### 1. 🔐 인증 및 회원가입
* **일반 회원가입/로그인:** 이메일 기반의 자체 회원가입 시스템.
* **소셜 로그인 연동:**
    * <img src="https://upload.wikimedia.org/wikipedia/commons/5/53/Google_%22G%22_Logo.svg" width="15"/> **Google**
    * <img src="https://upload.wikimedia.org/wikipedia/commons/e/e3/KakaoTalk_logo_cropped.svg" width="15"/> **Kakao**
    * <img src="https://upload.wikimedia.org/wikipedia/commons/2/23/Naver_Logotype.svg" width="15"/> **Naver**

### 2. 🏠 호스트(Host) 기능
* **호스트 신청:** 일반 유저가 버튼 클릭 한 번으로 호스트 권한 획득 가능.
* **대시보드:** 등록한 카라반 목록 및 매출 현황 차트(UI) 확인.
* **카라반 CRUD:**
    * **등록:** 카라반 이름, 위치, 가격, 인원 수, **이미지 업로드**.
    * **수정/삭제:** 본인이 등록한 카라반 관리.

### 3. 🔍 사용자(Guest) 기능
* **검색 시스템:** 여행지(지역명) 및 인원수로 카라반 필터링.
* **상세 페이지:** 카라반 이미지, 편의시설 아이콘, 위치 정보 확인.
* **예약 및 결제:**
    * 날짜 선택 및 예약 요청.
    * **결제 시뮬레이션:** 가짜 카드 결제 UI 제공.
    * **쿠폰 기능:** 할인 코드(`VIBE2025`) 입력 시 무료 예약 혜택.
* **내 예약 관리:** 예약 내역 확인 및 취소 기능.

### 4. 💁 고객센터 및 편의 기능
* **1:1 문의:** 사용자가 문의글을 남기면 관리자가 답변(Reply) 가능.
* **AI 여행 가이드:** 챗봇 형태의 UI를 통해 여행지 추천 (Simulated AI).
* **찜하기:** 관심 있는 카라반에 하트 표시 (UI Interaction).

---

## 🛠️ 기술 스택 (Tech Stack)

* **Language:** Python 3.11+
* **Framework:** Flask
* **Database:** SQLite (Local) / PostgreSQL Ready (Production)
* **ORM:** SQLAlchemy
* **Server:** Gunicorn (WSGI)
* **Frontend:** HTML5, CSS3, JavaScript (Vanilla)

---

## 📂 프로젝트 구조

```text
caravan-final-project/
├── run.py                  # 서버 실행 진입점 (Entry Point)
├── requirements.txt        # 프로젝트 의존성 목록
├── .env                    # API 키 및 환경 변수 설정 (Git 제외)
├── instance/               # SQLite DB 저장소 (자동 생성)
└── caravan_share/          # 메인 애플리케이션 패키지
    ├── src/
    │   ├── main.py         # Flask 앱 설정 및 라우팅 로직
    │   ├── models/         # DB 모델 정의 (User, Caravan 등)
    │   ├── repositories/   # DB 데이터 접근 계층
    │   └── web/
    │       ├── static/     # CSS, JS, 이미지 파일 (Uploads 포함)
    │       └── templates/  # HTML 템플릿 파일

## 사용법

### 1. 환경 설정
Python 3.x 버전이 설치되어 있어야 합니다.

### 2. 의존성 설치
프로젝트 루트에서 다음 명령어를 실행하여 필요한 라이브러리를 설치합니다.
```bash
pip install -r caravan_share/requirements.txt
```

### 3. 테스트 실행 방법
프로젝트의 비즈니스 로직이 올바르게 작동하는지 확인하기 위해 테스트 코드를 실행할 수 있습니다.
```bash
# 프로젝트 루트 디렉토리에서 실행
pytest caravan_share/tests/
```
또는 특정 테스트 파일만 실행하려면:
```bash
# 프로젝트 루트 디렉토리에서 실행
pytest caravan_share/tests/test_booking_service.py
```

## 기여
기여를 환영합니다! 버그 보고, 기능 제안 등 언제든지 환영합니다.

## 라이선스
[TODO: 라이선스 정보를 여기에 추가하세요]
