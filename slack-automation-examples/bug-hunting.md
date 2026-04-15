# 버그 찾기 및 수정 자동화

## 전체 버그 스캔

```
@Cursor scan my entire codebase for bugs and create a prioritized list
```

## 특정 유형의 버그 찾기

### SQL 인젝션 취약점
```
@Cursor find all SQL injection vulnerabilities in my PHP files and fix them
```

### XSS 취약점
```
@Cursor find XSS vulnerabilities in files that output user input and fix them
```

### 논리 오류
```
@Cursor analyze htdocs/member_modify.php for logic errors and edge cases
```

### 세션 관리 버그
```
@Cursor check session handling in htdocs/login.php and htdocs/ps_enter.php for bugs
```

## 특정 기능의 버그 수정

### 로그인 시스템
```
@Cursor users report login issues. Debug and fix:
- htdocs/login.php
- htdocs/login_form.php
- htdocs/ps_enter.php
```

### 게시판 기능
```
@Cursor find bugs in the board system:
- htdocs/board_insert.php
- htdocs/board_modify.php
- htdocs/board_delete.php
```

### 메시지 시스템
```
@Cursor debug the messaging system and fix any issues:
- htdocs/message_form.php
- htdocs/message_insert.php
- htdocs/message_view.php
```

## 에러 로그 기반 버그 수정

```
@Cursor analyze error logs (if available) and fix the most frequent errors
```

## 데이터베이스 관련 버그

```
@Cursor check database queries for:
- Missing error handling
- Incorrect JOIN conditions
- Missing WHERE clauses
- Data type mismatches
```

## 파일 업로드 버그

```
@Cursor audit file upload functionality in htdocs/board_insert.php for:
- File type validation
- Size limits
- Path traversal vulnerabilities
- Proper error handling
```

## 입력 검증 버그

```
@Cursor find all user input points and ensure proper validation:
- Email format
- Password strength
- Required fields
- Data sanitization
```

## 메모리 누수 및 리소스 관리

```
@Cursor check for resource leaks:
- Unclosed database connections
- Unclosed file handles
- Memory inefficiencies
```

## 크로스 브라우저 이슈 (JavaScript)

```
@Cursor review JavaScript files for cross-browser compatibility issues
```

## 레이스 컨디션 및 동시성 버그

```
@Cursor check for race conditions in:
- User registration
- Message sending
- Board posting
```

## 자동 수정 + 테스트

```
@Cursor find bugs in htdocs/reply_*.php, fix them, and create test cases
```

## 특정 에러 메시지 기반 디버깅

```
@Cursor investigate "Undefined index" errors in member registration flow and fix them
```

## 회귀 테스트

```
@Cursor check if recent changes broke existing functionality in the admin panel
```

## 버그 우선순위 분류

```
@Cursor find all bugs and classify them by:
- Critical (security, data loss)
- High (broken features)
- Medium (usability issues)
- Low (cosmetic issues)
```

## 출력 형식

버그 리포트는 다음을 포함합니다:
- 🔴 Critical bugs
- 🟠 High priority bugs
- 🟡 Medium priority bugs
- 🟢 Low priority bugs
- 🔧 자동 수정된 항목
- 📝 수정을 위한 PR 링크
