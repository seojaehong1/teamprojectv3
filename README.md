# LogicPuzzle - 음식물 쓰레기 관리 및 식자재 소비기한 추적 플랫폼

## 프로젝트 개요

가정에서 식자재의 유통기한을 일일이 확인하고 관리하기 어려워, 많은 음식물이 소비되지 못하고 버려지는 문제가 있습니다.

본 프로젝트는 **Google Vision API를 활용한 OCR 기반 유통기한 자동 인식**과 **음식물 쓰레기 통계 기능**을 제공하는 환경 친화적 식자재 관리 플랫폼입니다.

사용자는 제품 이미지를 촬영하여 유통기한을 자동 등록하고, 일/주/월별 음식물 쓰레기 배출 통계를 확인하여 낭비를 줄일 수 있습니다.

## 주요 기능

### 1. 제품/식자재 관리
- 제품 등록, 조회, 수정, 삭제 (CRUD)
- **Google Vision API OCR**: 이미지에서 유통기한 자동 추출
- 카테고리별 분류: 고기, 해산물, 유제품, 야채, 음료, 과일, 기타
- 보관 위치 분류: 냉장, 냉동, 상온
- 7일 이내 만료 예정 및 만료된 제품 필터링

### 2. 음식물 쓰레기 통계
- 배출량 기록 (1L ~ 20L)
- 일별/주별/월별 통계 조회
- 배출 패턴 분석

### 3. 사용자 인증 및 관리
- JWT 기반 인증 시스템
- 멤버별 PIN 기반 로그인 (가족 단위 사용)
- 프로필/멤버 관리

### 4. 공지사항 관리
- 공지사항 CRUD

## 기술 스택

| 카테고리 | 기술 |
|---------|------|
| **프레임워크** | Django 5.0.7, Django REST Framework 3.15.2 |
| **인증** | JWT (djangorestframework-simplejwt) |
| **API 문서화** | Swagger (drf-yasg) |
| **AI/OCR** | Google Cloud Vision API |
| **데이터베이스** | MySQL |
| **캐시/메시지 브로커** | Redis, Celery |
| **컨테이너** | Docker |
| **웹 서버** | Nginx, Gunicorn |

## 프로젝트 구조

```
logic-puzzle-app/
├── api/
│   ├── auth/                 # 인증 (로그인, JWT 토큰)
│   ├── user/                 # 사용자 관리 (회원가입, 아이디 확인)
│   ├── profile/              # 프로필/멤버 관리
│   ├── production/           # 제품 관리 (CRUD, OCR)
│   ├── food_waste/           # 음식물 쓰레기 기록 및 통계
│   ├── notice/               # 공지사항 관리
│   ├── fcm_token/            # Firebase FCM 알림
│   ├── NotificationSetting/  # 알림 설정
│   ├── logicPuzzle/          # Django 메인 설정
│   ├── nginx/                # Nginx 설정
│   ├── util/                 # 유틸리티
│   ├── requirements.txt      # Python 의존성
│   └── manage.py
├── Test_UI/                  # UI 테스트
├── deliverable/              # 배포 파일
└── README.md
```

## API 엔드포인트

### 제품 관리 (`/api/v1/production/`)

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/products/` | 제품 목록 조회 (필터링 지원) |
| POST | `/products/` | 제품 생성 |
| PUT | `/products/{id}/` | 제품 수정 |
| DELETE | `/products/{id}/` | 제품 삭제 |
| POST | `/products/extract-expiration-date/` | OCR 유통기한 추출 |

### 음식물 쓰레기 (`/api/v1/foodWaste/`)

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/food-waste/` | 기록 조회 |
| POST | `/food-waste/` | 기록 추가/감소 |
| DELETE | `/food-waste/delete-all/` | 전체 기록 삭제 |
| GET | `/food-waste/stats/daily/` | 일별 통계 |
| GET | `/food-waste/stats/weekly/` | 주별 통계 |
| GET | `/food-waste/stats/monthly/` | 월별 통계 |

### 프로필 (`/api/v1/profile/`)

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/profile` | 멤버 추가 |
| GET | `/profiles` | 멤버 목록 조회 |

### 공지사항 (`/api/v1/notice/`)

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/notices` | 공지사항 조회 |
| POST | `/notices` | 공지사항 작성 |
| PUT | `/notices/{id}` | 공지사항 수정 |
| DELETE | `/notices/{id}` | 공지사항 삭제 |

## 설치 및 실행

### 1. 의존성 설치
```bash
cd api
pip install -r requirements.txt
```

### 2. 환경 변수 설정
`.env` 파일 생성 후 필요한 환경 변수 설정

### 3. 데이터베이스 마이그레이션
```bash
python manage.py migrate
```

### 4. 서버 실행
```bash
# 개발 서버
python manage.py runserver

# 프로덕션 (Gunicorn)
gunicorn logicPuzzle.wsgi:application
```

### Docker 실행
```bash
docker-compose up -d
```

## API 문서

서버 실행 후 Swagger UI에서 API 문서 확인:
- `http://localhost:8000/swagger/`

## 라이선스

MIT License