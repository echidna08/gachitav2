# 같이TA - 택시 동승 정산 앱

대학교로 가는 택시를 함께 탄 학생들이 요금을 간편하게 나눠 낼 수 있도록 만든 Flutter 모바일 앱입니다.
방장이 정산 방을 만들고, 함께 탄 사람들이 방에 들어와 마일리지로 각자 몫을 보내는 방식입니다.

- **형태:** 3인 팀 프로젝트 (논문 작성 포함)
- **플랫폼:** Android, iOS (Flutter)
- **기간:** 2024.10 – 2024.11 (저장소 커밋 기준)

## 주요 기능

- **로그인**
  - Firebase Authentication 이메일/비밀번호 로그인
- **방 생성 및 참여**
  - 방장이 정산 방을 생성하고 다른 사용자가 참여
  - 참여자 목록을 실시간으로 확인
- **마일리지**
  - 가입 시 기본 마일리지 지급, 마일리지 충전, 잔액 확인
- **정산**
  - 방장이 정산을 시작하면 참여자가 마일리지로 송금
  - 참여자별 송금 현황을 실시간으로 확인
  - 모두 송금하면 방장에게 마일리지가 들어가고 정산 기록이 저장됨

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 앱 | Flutter, Dart, Material Design |
| 상태 관리 | Provider |
| 인증 | Firebase Authentication |
| 데이터베이스 | Cloud Firestore |

## 구현 포인트

- **마일리지 충전·차감에 Firestore 트랜잭션 사용**
  - `runTransaction`으로 잔액을 읽고 쓰는 과정을 한 번에 처리
  - 여러 요청이 동시에 들어와도 잔액이 어긋나지 않도록 함
- **실시간 동기화**
  - 방 정보와 송금 현황을 Firestore 스냅샷으로 구독
  - 다른 사람이 참여하거나 송금하면 화면에 바로 반영됨
- **보안 규칙**
  - Firestore 보안 규칙으로 로그인하지 않은 사용자의 데이터 접근을 차단

## 데이터 구조 (Cloud Firestore)

| 컬렉션 | 저장 내용 |
| --- | --- |
| `users` | 사용자 정보, 마일리지 잔액 |
| `rooms` | 방 제목, 방장, 참여자, 송금 현황, 정산 진행 여부 |
| `completedSettlements` | 완료된 정산 기록 (방장, 받은 금액, 완료 시각) |

## 프로젝트 구조

```
lib/
├── main.dart
├── firebase_options.dart
├── models/
│   ├── room_model.dart
│   └── user_model.dart
├── providers/
│   ├── auth_provider.dart        # 로그인, 로그아웃, 사용자 정보
│   ├── room_provider.dart        # 방 생성·참여·나가기, 정산 진행
│   ├── user_provider.dart
│   └── mileage_provider.dart     # 마일리지 조회·충전·차감 (트랜잭션)
├── screens/
│   ├── login_screen.dart
│   ├── home_screen.dart
│   ├── main_screen.dart
│   ├── new_main_screen.dart
│   ├── room_list_screen.dart
│   ├── room_screen.dart
│   ├── mileage_recharge_screen.dart
│   ├── payment_screen.dart
│   ├── payment_instruction_screen.dart
│   └── settlement_confirmation_screen.dart
└── services/
    └── firebase_service.dart
```

## 실행 방법

```bash
flutter pub get
flutter run
```

다른 Firebase 프로젝트로 실행하려면 `flutterfire configure`로 설정 파일을 다시 만들고, Firebase 콘솔에서 Authentication(이메일/비밀번호)과 Cloud Firestore를 활성화하면 됩니다.

## 팀 구성 및 역할

| 이름 | 담당 |
| --- | --- |
| 김민준 | Firebase 연동, Provider 상태 관리, 논문 작성 |
| 팀원 | 마일리지 기능, 메인 화면, 논문 작성 |
| 팀원 | 메인 화면, 논문 작성 |
