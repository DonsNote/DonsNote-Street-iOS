# DonsNote Street iOS

> 거리 공연(버스킹) 정보를 공유하고 관리하는 iOS 애플리케이션

## 프로젝트 개요

DonsNote Street는 거리 공연 아티스트와 관람객을 연결하는 플랫폼입니다. 사용자는 주변의 버스킹 공연 정보를 지도에서 확인하고, 아티스트 프로필을 탐색하며, 자신의 공연 일정을 관리할 수 있습니다.

## 주요 기능

- **사용자 인증**
  - 로컬 회원가입 (이메일/비밀번호)
  - Apple 로그인 (Sign in with Apple)
  - Google 로그인 (예정)

- **버스킹 정보 관리**
  - 지도 기반 공연 위치 표시
  - 공연 시간 및 상세 정보 확인
  - 아티스트 프로필 조회

- **프로필 관리**
  - 사용자 프로필 편집
  - 아티스트 등록 및 정보 관리

## 기술 스택

### 개발 환경
- **언어**: Swift 5.0+
- **최소 배포 대상**: iOS 18.5
- **Xcode**: 16.4 이상

### 프레임워크
- **UI**: SwiftUI
- **비동기 처리**: async/await, Combine
- **인증**: AuthenticationServices (Sign in with Apple)
- **보안 저장소**: Security Framework (Keychain)
- **네트워킹**: URLSession

### 아키텍처
- **MVVM** (Model-View-ViewModel)
- **Protocol-Based Design**
- **의존성 관리**: 네이티브 프레임워크 (외부 라이브러리 미사용)

## 프로젝트 구조

```
DonsNote-Street/
└── DonsNote-Street/
    ├── DonsNote_StreetApp.swift      # 앱 진입점
    ├── Model/                         # 데이터 모델
    │   ├── AuthModel.swift           # 인증 토큰
    │   ├── UserModel.swift           # 사용자 정보
    │   ├── ArtistModel.swift         # 아티스트 정보
    │   ├── BuskingModel.swift        # 버스킹 정보
    │   └── ApiInfo.swift             # API 설정
    ├── View/                          # UI 레이어
    │   ├── Login/
    │   │   └── LoginMethodSelectionView.swift
    │   ├── SignUp/
    │   │   └── SignUpView.swift
    │   ├── Component/
    │   │   └── ButtonComponent.swift
    │   └── Tab/
    │       ├── MainTabView.swift
    │       ├── UserPage/
    │       ├── Map/
    │       └── Profile/
    ├── ViewModel/                     # 비즈니스 로직
    │   ├── Login/
    │   │   └── AppleLoginViewModel.swift
    │   └── SignUp/
    │       └── SignUpViewModel.swift
    ├── Network/                       # API 통신
    │   ├── NetworkService.swift      # 네트워크 서비스
    │   └── APIEndpoint.swift         # API 엔드포인트
    ├── Manager/                       # 상태 관리
    │   └── TokenManager.swift        # 토큰 관리
    ├── KeyChain/                      # 보안 저장소
    │   └── KeyChain.swift            # Keychain 래퍼
    └── Utils/                         # 유틸리티
        └── ErrorHandler.swift        # 에러 처리
```

## API 명세

### 기본 URL
- **개발 환경**: `http://localhost:5000`
- **프로덕션**: `https://api.donsnote.com`

### 엔드포인트

#### 회원가입
```
POST /auth
Content-Type: application/json

{
  "provider": "local",
  "name": "string",
  "email": "string",
  "password": "string",
  "info": "string?",
  "userImgURL": "string?"
}
```

#### Apple 로그인
```
POST /auth
Content-Type: application/json

{
  "provider": "apple",
  "uid": "string",
  "authCode": "string"
}
```

#### Google 로그인
```
POST /auth
Content-Type: application/json

{
  "provider": "google",
  "accessToken": "string"
}
```

### 응답 형식
```json
{
  "accessToken": "string",
  "refreshToken": "string"
}
```

## 데이터 모델

### User
```swift
struct User {
    let id: Int
    let name: String
    let info: String
    let imgURL: String
    let artist: Artist?
}
```

### Artist
```swift
struct Artist {
    let id: Int
    let name: String
    let buskingCount: Int
    let genre: String
    let buskings: [Busking]
}
```

### Busking
```swift
struct Busking {
    let id: Int
    let name: String
    let timeRange: String
    let location: (latitude: Double, longitude: Double)
}
```

## 주요 기능 상세

### 인증 시스템
- **Keychain 기반 토큰 저장**: Access Token과 Refresh Token을 안전하게 보관
- **자동 로그인**: `@AppStorage`를 통한 로그인 상태 관리
- **비밀번호 유효성 검증**: 8자 이상, 숫자/대문자/특수문자 포함 필수

### 네트워크 처리
- **제네릭 네트워크 서비스**: Protocol-based 설계로 확장 가능
- **에러 핸들링**: 통일된 NetworkError 열거형으로 에러 관리
- **비동기 처리**: async/await 패턴 사용

### 보안
- **Keychain 통합**: SecItem API를 활용한 안전한 데이터 저장
- **서비스명**: `DonsNote.StreetApp`
- **CRUD 지원**: Create, Read, Update, Delete 기능 제공

## 설치 및 실행

### 요구사항
- macOS 14.0 이상
- Xcode 16.4 이상
- iOS 18.5 이상 디바이스 또는 시뮬레이터

### 실행 방법

1. 저장소 클론
```bash
git clone https://github.com/yourusername/DonsNote-Street-iOS.git
cd DonsNote-Street-iOS
```

2. Xcode에서 프로젝트 열기
```bash
open DonsNote-Street.xcodeproj
```

3. 개발 팀 설정
   - Xcode에서 `Signing & Capabilities` 탭으로 이동
   - Team 선택 또는 개인 Apple ID 추가

4. 빌드 및 실행
   - `Cmd + R` 또는 Xcode 상단의 재생 버튼 클릭

### API 서버 설정

개발 환경에서 로컬 서버를 사용하려면:

1. 백엔드 서버를 `localhost:5000`에서 실행
2. Xcode에서 DEBUG 모드로 빌드

프로덕션 환경:
- RELEASE 모드로 빌드하면 자동으로 `https://api.donsnote.com` 사용

## 개발 상태

### 완료된 기능
- [x] 프로젝트 구조 설정
- [x] MVVM 아키텍처 구현
- [x] 로컬 회원가입 기능
- [x] Apple 로그인 기능
- [x] Keychain 토큰 관리
- [x] 네트워크 서비스 레이어
- [x] 에러 핸들링 시스템
- [x] 사용자 인증 UI

### 개발 예정
- [ ] Google 로그인 구현
- [ ] 지도 기반 버스킹 정보 표시
- [ ] 사용자 프로필 화면
- [ ] 아티스트 프로필 관리
- [ ] 버스킹 일정 등록/수정/삭제
- [ ] 푸시 알림 기능

## Git 커밋 히스토리

```
071d38e - add_api (API 추가)
9d485eb - reStart (재시작)
38c5017 - feat_login_signup_add_view_map_profile (로그인/회원가입/뷰 추가)
a4885ea - add_keychain_loginSelectView (Keychain 및 로그인 선택 화면 추가)
c53e4de - add_LoginMethodSelectionView_SignUpView_ViewModel_AuthModel
```

## 주요 파일 위치

### 인증 관련
- 로그인 화면: [LoginMethodSelectionView.swift](DonsNote-Street/DonsNote-Street/View/Login/LoginMethodSelectionView.swift)
- 회원가입 화면: [SignUpView.swift](DonsNote-Street/DonsNote-Street/View/SignUp/SignUpView.swift)
- Apple 로그인 로직: [AppleLoginViewModel.swift](DonsNote-Street/DonsNote-Street/ViewModel/Login/AppleLoginViewModel.swift)

### 네트워크
- 네트워크 서비스: [NetworkService.swift](DonsNote-Street/DonsNote-Street/Network/NetworkService.swift)
- API 엔드포인트: [APIEndpoint.swift](DonsNote-Street/DonsNote-Street/Network/APIEndpoint.swift)

### 보안
- 토큰 관리: [TokenManager.swift](DonsNote-Street/DonsNote-Street/Manager/TokenManager.swift)
- Keychain 래퍼: [KeyChain.swift](DonsNote-Street/DonsNote-Street/KeyChain/KeyChain.swift)

## 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 기여

프로젝트에 기여하고 싶으시다면:

1. 이 저장소를 Fork 합니다
2. 새로운 브랜치를 생성합니다 (`git checkout -b feature/amazing-feature`)
3. 변경사항을 커밋합니다 (`git commit -m 'Add some amazing feature'`)
4. 브랜치에 Push 합니다 (`git push origin feature/amazing-feature`)
5. Pull Request를 생성합니다

## 문의

프로젝트 관련 문의사항은 이슈를 등록해주세요.
