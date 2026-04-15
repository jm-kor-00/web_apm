# Slack 자동화 가이드

이 문서는 Cursor Slack 연동을 활용한 자동화 작업 및 커스텀 스킬 예시를 제공합니다.

## 📋 목차
1. [기본 자동화 작업](#기본-자동화-작업)
2. [개발 워크플로우 자동화](#개발-워크플로우-자동화)
3. [커스텀 스킬 예시](#커스텀-스킬-예시)
4. [프로젝트별 자동화](#프로젝트별-자동화)

---

## 기본 자동화 작업

### 1. 코드 리뷰 자동화
```
@Cursor review my latest PR and check for:
- Security vulnerabilities
- Performance issues
- Code style consistency
```

### 2. 버그 찾기 및 수정
```
@Cursor find bugs in htdocs/board_*.php files and fix them
```

### 3. 테스트 코드 생성
```
@Cursor generate unit tests for all PHP files in htdocs/
```

### 4. 문서 자동 생성
```
@Cursor analyze my codebase and create comprehensive API documentation
```

---

## 개발 워크플로우 자동화

### 1. 의존성 관리
```
@Cursor check all dependencies and update to latest stable versions
```

### 2. 리팩토링
```
@Cursor refactor htdocs/admin.php to follow MVC pattern
```

### 3. 보안 감사
```
@Cursor audit my PHP code for SQL injection and XSS vulnerabilities
```

### 4. 성능 최적화
```
@Cursor analyze database queries in message_*.php and optimize them
```

---

## 커스텀 스킬 예시

### 1. 일일 코드 품질 리포트
**Slack 명령어:**
```
@Cursor generate daily code quality report for main branch
```

**자동으로 확인하는 항목:**
- 코드 복잡도
- 코드 중복률
- 보안 이슈
- 테스트 커버리지

### 2. 자동 릴리스 노트 생성
```
@Cursor create release notes from commits since last release
```

### 3. 데이터베이스 스키마 검증
```
@Cursor verify database schema matches SQL files in htdocs/db/
```

### 4. 코드 스타일 통일
```
@Cursor enforce PSR-12 coding standards across all PHP files
```

---

## 프로젝트별 자동화

### 현재 프로젝트 (PS Sharing Community)에 적용 가능한 자동화

#### 1. 사용자 관리 자동화
```
@Cursor add email verification system to member registration
```

#### 2. 메시지 시스템 개선
```
@Cursor implement real-time notifications for new messages
```

#### 3. 게시판 기능 확장
```
@Cursor add markdown support to board posts
```

#### 4. 보안 강화
```
@Cursor implement CSRF protection for all forms
```

#### 5. API 엔드포인트 생성
```
@Cursor create REST API for board and message features
```

---

## 고급 자동화 워크플로우

### 1. CI/CD 파이프라인 설정
```
@Cursor setup GitHub Actions for automatic testing and deployment
```

### 2. 모니터링 및 알림
```
@Cursor create monitoring script and send Slack alerts for errors
```

### 3. 코드 마이그레이션
```
@Cursor migrate PHP code to use PDO instead of mysqli
```

### 4. 다국어 지원
```
@Cursor add internationalization support with English and Korean
```

---

## 정기 작업 자동화

### 매일 실행
- 코드 품질 체크
- 보안 취약점 스캔
- 의존성 업데이트 확인

### 매주 실행
- 전체 테스트 스위트 실행
- 성능 벤치마크
- 문서 업데이트 검토

### PR 생성 시 자동 실행
- 코드 리뷰
- 린트 검사
- 테스트 실행
- 보안 검사

---

## 팁과 베스트 프랙티스

### 1. 명확한 지시사항 제공
❌ 나쁜 예:
```
@Cursor fix the bug
```

✅ 좋은 예:
```
@Cursor fix the SQL injection vulnerability in login.php on line 45
```

### 2. 컨텍스트 제공
```
@Cursor review PR #123 and check if it breaks backward compatibility
```

### 3. 단계별 작업 요청
```
@Cursor first analyze the authentication flow, then suggest security improvements
```

### 4. 파일/폴더 지정
```
@Cursor refactor all files in htdocs/css/ to use CSS variables
```

---

## 실용적인 예시 시나리오

### 시나리오 1: 새 기능 추가
```
@Cursor add user profile picture upload feature:
1. Update database schema
2. Create upload form
3. Add image validation
4. Implement file storage
5. Update user profile display
```

### 시나리오 2: 긴급 버그 수정
```
@Cursor emergency: users report login failures. 
Investigate htdocs/login.php and htdocs/ps_enter.php, find the issue and fix it
```

### 시나리오 3: 리팩토링
```
@Cursor refactor the codebase:
1. Separate business logic from presentation
2. Create reusable database connection class
3. Implement proper error handling
4. Add input validation helpers
```

### 시나리오 4: 문서화
```
@Cursor create developer documentation:
1. Setup guide
2. Database schema documentation
3. API endpoints (if any)
4. Code architecture overview
```

---

## 모바일에서도 사용 가능

Slack 모바일 앱에서도 동일하게 작동합니다:

```
@Cursor quick fix: add validation to member_form.php
```

이동 중에도 코드 작업을 요청하고, 완료되면 알림을 받을 수 있습니다!

---

## 주의사항

1. **민감한 정보**: 비밀번호, API 키 등은 Slack 메시지에 포함하지 마세요
2. **큰 작업**: 복잡한 작업은 여러 단계로 나누어 요청하세요
3. **검토**: AI가 생성한 코드는 반드시 검토 후 머지하세요
4. **테스트**: 중요한 변경사항은 테스트 환경에서 먼저 확인하세요

---

## 추가 리소스

- [Cursor Slack 통합 문서](https://cursor.com/docs/integrations/slack)
- GitHub Repository 설정
- Secrets 관리 (Cursor Dashboard > Cloud Agents > Secrets)

