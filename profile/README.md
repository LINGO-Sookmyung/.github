# LINGO 
공증문서 번역, 문서 변환 및 관리 과정을 자동화하는 Android 기반 애플리케이션 서비스입니다. 
OCR과 LLM 기술을 활용하여 이미지 형태의 공문서를 인식하고 번역한 뒤, 원본 서식과 유사한 편집 가능한 Word 문서(.docx)로 변환합니다.

## SERVICE PREVIEW

<img src="https://github.com/user-attachments/assets/78b91bb3-b44e-4483-a786-2ba8f1d67cbb" width="150"/>
<img src="https://github.com/user-attachments/assets/b5187bb1-0f2b-4715-b9df-5ff9ccaccf24" width="150"/>
<img src="https://github.com/user-attachments/assets/3426da3d-e9ce-4d4b-8244-679a1d25be8f" width="150"/>
<img src="https://github.com/user-attachments/assets/a1120e3b-3006-4639-9ed7-538751a35200" width="150"/>
<img src="https://github.com/user-attachments/assets/3d932396-4c77-44b0-b0c3-dee009c80d4c" width="150"/>

## PROJECT OVERVIEW

### 기획 배경 및 필요성

해외 유학, 이민, 취업, 결혼 등 다양한 상황에서 가족관계증명서, 재학증명서, 부동산등기부등본과 같은 공문서를 외국어로 번역하여 제출해야 하는 경우가 발생합니다.

그러나 기존의 공문서 번역 과정에는 다음과 같은 한계가 있습니다.

- **시간 및 비용 부담**: 사람이 직접 문서를 번역하고 검토하는 수작업 중심의 절차로 인해 많은 시간과 비용이 소요됩니다.
- **문서 구조 유지의 어려움**: 일반 번역 서비스는 공문서에 포함된 표, 구분선, 항목별 배치 등의 서식을 유지하기 어렵습니다.
- **번역 품질 및 일관성 문제**: 법률·행정 용어의 번역 오류나 문서별 표현 차이가 발생할 수 있습니다.
- **복잡한 문서 관리 과정**: 번역 결과를 별도로 편집하고 보관해야 하는 번거로움이 있습니다.

이에 LINGO는 공문서의 텍스트뿐만 아니라 **문서의 구조와 형식까지 고려한 자동 번역·변환 서비스**를 구현하고자 하였습니다.

### 프로젝트 목표

1. **공문서 번역 자동화**: OCR과 LLM을 활용하여 이미지 기반 공문서의 텍스트 추출 및 번역 과정 자동화
2. **원본 서식 유지**: 표와 항목 구조를 분석하여 원본 문서와 유사한 형태의 Word 문서 생성
3. **사용자 검토 지원**: 자동 번역된 주요 정보를 사용자가 직접 확인하고 수정할 수 있도록 지원
4. **접근성 및 편의성 향상**: 모바일 환경에서 문서 업로드부터 번역, 다운로드까지 통합 제공
5. **문서 관리 기능 제공**: 로그인 사용자가 번역 문서를 저장하고 재열람할 수 있는 문서함 제공

## MEMBER
| 김민지<br/>([@minjiwkim](https://github.com/minjiwkim)) | 김예지<br/>([@yezixx](https://github.com/yezixx)) | 신예진<br/>([@shinyj0](https://github.com/shinyj0)) |
| :---: | :---: | :---: |
| <img width="100" alt="Image" src="https://github.com/user-attachments/assets/4ddbab6f-b7aa-4eeb-a1a7-f3ca8e9ee4e4" /> | <img width="100" src="https://avatars.githubusercontent.com/u/102747968?v=4"/> | <img width="100" src="https://avatars.githubusercontent.com/u/108514552?s=96&v=4"/> |
| Frontend | Backend / Model | Backend / Model |


## MAIN TECHNLOGIES
### 회원 관리
- 회원가입 및 로그인
- 이메일/비밀번호 찾기 및 비밀번호 변경
- JWT 기반 사용자 인증

### 공문서 번역 및 변환
- 카메라 촬영 또는 이미지 파일 업로드
- OpenCV 기반 이미지 전처리
- CLOVA OCR을 활용한 텍스트 및 표 구조 인식
- GPT 기반 문서 데이터 구조화 및 다국어 번역
- 번역 결과 확인 및 수정
- 원본 서식과 유사한 Word(.docx) 문서 생성 및 다운로드

### 문서 관리
- 로그인 사용자의 번역 문서 저장
- 내 문서함에서 문서 조회, 다운로드 및 삭제
- 비로그인 사용자의 일회성 문서 번역 및 다운로드 지원

## SYSTEM WORKFLOW

**문서 업로드 → 이미지 전처리 → OCR 인식 → 데이터 구조화 → 번역 및 검토 → DOCX 생성**

1. **문서 업로드**: 사용자가 번역할 공문서 유형과 언어를 선택하고 문서 이미지를 업로드합니다.
2. **이미지 전처리**: OpenCV를 활용하여 노이즈, 워터마크 등 OCR 인식에 방해가 되는 요소를 처리합니다.
3. **OCR 인식**: CLOVA OCR API로 문서의 텍스트 및 표 구조 정보를 추출합니다.
4. **데이터 구조화**: GPT를 활용하여 OCR 결과와 문서 이미지를 분석하고, 문서 유형별 JSON 구조로 변환합니다.
5. **번역 및 검토**: GPT를 통해 다국어 번역을 수행하고, 사용자가 주요 항목을 확인하거나 수정합니다.
6. **문서 생성**: python-docx를 활용하여 번역된 데이터를 원본 서식과 유사한 Word 문서로 생성합니다.
7. **다운로드 및 저장**: 결과 문서를 다운로드하며, 로그인 사용자는 내 문서함에서 관리할 수 있습니다.


## SUPPORTED DOCUMENTS & LANGUAGES
- 문서 종류: 가족관계증명서, 재학증명서, 부동산등기부등본(건물)
- 번역 언어: 영어, 일본어, 중국어, 베트남어


## INSTALLATION & SETUP
1. LINGO_FE 저장소를 클론합니다.
   ```bash
   git clone https://github.com/LINGO-Sookmyung/LINGO_FE.git
   ```
2. Android Studio에서 프로젝트를 엽니다.
3. 에뮬레이터 또는 실제 기기에서 빌드 후 실행합니다.

## TECH STACK

| 구분 | 기술 |
|---|---|
| Android | Kotlin, Android Studio |
| Backend | Java 21, Spring Boot, Spring Data JPA |
| AI / OCR | NAVER CLOVA OCR, OpenAI GPT API |
| Image Processing | Python, OpenCV |
| Document Generation | python-docx |
| Model Server | Python, FastAPI |
| Database / Cache | MySQL, Redis |
| Cloud / Storage | AWS EC2, RDS, ElastiCache, S3 |
| DevOps | Docker, Docker Compose, GitHub Actions |
