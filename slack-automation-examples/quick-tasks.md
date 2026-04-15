# 빠른 작업 (Quick Tasks)

일상적으로 자주 사용하는 간단한 작업 명령어 모음입니다.

## 코드 수정

### 간단한 버그 수정
```
@Cursor fix the undefined variable error in login.php line 42
```

### 함수 추가
```
@Cursor add input sanitization function to htdocs/header.php
```

### 스타일 수정
```
@Cursor make the login button larger and centered in login.css
```

### 변수명 변경
```
@Cursor rename $user_id to $userId across all PHP files
```

## 파일 작업

### 새 파일 생성
```
@Cursor create a config.php file with database configuration constants
```

### 파일 정리
```
@Cursor remove all unused files in htdocs/data/
```

### 파일 이동/재구성
```
@Cursor reorganize CSS files into components folder
```

## 데이터베이스

### 테이블 추가
```
@Cursor add a notifications table with user_id, message, read_status, created_at
```

### 컬럼 추가
```
@Cursor add profile_picture column to members table
```

### 인덱스 추가
```
@Cursor add index on board table for faster author lookups
```

### 마이그레이션 스크립트
```
@Cursor create migration script to add email_verified column to members
```

## 코드 개선

### 주석 추가
```
@Cursor add comments to complex logic in admin.php
```

### 에러 처리 개선
```
@Cursor add try-catch blocks to database operations in board_insert.php
```

### 로깅 추가
```
@Cursor add logging for failed login attempts
```

### 타입 힌팅 추가
```
@Cursor add type hints to all function parameters in member_*.php
```

## Git 작업

### 브랜치 정리
```
@Cursor list all merged branches and delete them
```

### 커밋 메시지 개선
```
@Cursor suggest better commit message for my staged changes
```

### .gitignore 업데이트
```
@Cursor update .gitignore to exclude log files and temporary uploads
```

## 설정 파일

### 환경 변수 추가
```
@Cursor create .env.example with all required environment variables
```

### 설정 검증
```
@Cursor verify all configuration files are valid
```

## 코드 정리

### 사용하지 않는 코드 제거
```
@Cursor find and remove unused functions in htdocs/
```

### 코드 포맷팅
```
@Cursor format all PHP files according to PSR-12
```

### Import 정리
```
@Cursor organize and clean up JavaScript imports
```

## 빠른 검색

### 함수 찾기
```
@Cursor find where the authenticate() function is used
```

### 미사용 변수 찾기
```
@Cursor find all unused variables in my codebase
```

### TODO 찾기
```
@Cursor list all TODO comments in the codebase
```

## 의존성 관리

### 패키지 추가
```
@Cursor add PHPMailer for sending emails
```

### 의존성 업데이트
```
@Cursor update all dependencies to latest stable versions
```

### 보안 취약점 체크
```
@Cursor check for security vulnerabilities in dependencies
```

## 문서 작업

### README 빠른 업데이트
```
@Cursor add installation instructions to README
```

### 함수 문서화
```
@Cursor add PHPDoc to all public functions in member_*.php
```

### CHANGELOG 업데이트
```
@Cursor add today's changes to CHANGELOG
```

## 테스트

### 빠른 테스트 생성
```
@Cursor create a test for the login function
```

### 테스트 실행
```
@Cursor run all tests and report failures
```

## 보안

### 빠른 보안 체크
```
@Cursor check login.php for security issues
```

### 비밀번호 강화
```
@Cursor upgrade password hashing from md5 to bcrypt
```

### SQL 인젝션 빠른 수정
```
@Cursor fix SQL injection in board_view.php
```

## UI/UX

### 버튼 스타일
```
@Cursor make all submit buttons use consistent styling
```

### 에러 메시지 개선
```
@Cursor improve error messages to be more user-friendly
```

### 로딩 인디케이터 추가
```
@Cursor add loading spinner to form submissions
```

## 성능

### 쿼리 최적화
```
@Cursor optimize the slow query in message_box.php
```

### 이미지 압축
```
@Cursor compress all images in htdocs/images/
```

### 캐싱 추가
```
@Cursor add caching to board listing page
```

## 디버깅

### 에러 재현
```
@Cursor help me reproduce the login error users are reporting
```

### 로그 분석
```
@Cursor analyze error.log and identify top issues
```

### 변수 값 추적
```
@Cursor add debug output to track $user_data in member_modify.php
```

## 코드 변환

### 배열을 객체로
```
@Cursor convert user data arrays to User objects
```

### 하드코딩 제거
```
@Cursor move hardcoded database credentials to config file
```

### 레거시 함수 교체
```
@Cursor replace mysql_* functions with PDO
```

## 접근성

### Alt 텍스트 추가
```
@Cursor add alt text to all images
```

### ARIA 레이블 추가
```
@Cursor add ARIA labels to form inputs
```

## 모바일

### 반응형 수정
```
@Cursor make the navigation menu mobile-friendly
```

### 터치 최적화
```
@Cursor increase touch target size for mobile buttons
```

## 긴급 핫픽스

### 프로덕션 버그 수정
```
@Cursor URGENT: users can't login. Fix login.php immediately
```

### 보안 패치
```
@Cursor CRITICAL: patch the XSS vulnerability in message_view.php
```

## 코드 리뷰 대응

### PR 피드백 반영
```
@Cursor apply the review feedback from PR #42
```

### 린트 에러 수정
```
@Cursor fix all linting errors in my recent commit
```

## 팁

### 체이닝 작업
여러 작업을 한 번에:
```
@Cursor fix SQL injection in login.php, add tests, and update documentation
```

### 파일 지정
특정 파일만:
```
@Cursor @htdocs/login.php add error handling
```

### 범위 제한
작은 범위로:
```
@Cursor only check security in authentication-related files
```

### 우선순위 명시
중요도 표시:
```
@Cursor CRITICAL: fix data loss bug in message_delete.php
```
