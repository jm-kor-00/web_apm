# 테스트 코드 생성 자동화

## 전체 테스트 스위트 생성

```
@Cursor create comprehensive test suite for my project:
- Unit tests
- Integration tests
- End-to-end tests
- Test fixtures and utilities
```

## 단위 테스트 (Unit Tests)

```
@Cursor generate unit tests for all functions in:
- htdocs/member_*.php
- htdocs/board_*.php
- htdocs/message_*.php
Use PHPUnit framework
```

## 통합 테스트 (Integration Tests)

```
@Cursor create integration tests for:
- User registration flow
- Login/logout flow
- Board post creation
- Message sending
```

## 데이터베이스 테스트

```
@Cursor create database tests:
- Schema validation
- Query correctness
- Transaction handling
- Foreign key constraints
```

## API 테스트 (있을 경우)

```
@Cursor generate API tests:
- All endpoints
- Authentication
- Error responses
- Input validation
```

## 보안 테스트

```
@Cursor create security tests:
- SQL injection attempts
- XSS attack vectors
- CSRF protection
- Authentication bypass
- Authorization checks
```

## 엔드투엔드 테스트 (E2E)

```
@Cursor create E2E test scenarios:
- Complete user journey
- Admin workflows
- Edge cases
- Error handling
```

## 성능 테스트

```
@Cursor create performance test scripts:
- Load testing scenarios
- Database query performance
- Concurrent user simulation
```

## 회귀 테스트

```
@Cursor create regression test suite for:
- Core functionality
- Previously fixed bugs
- Critical user paths
```

## 입력 검증 테스트

```
@Cursor test input validation:
- Valid inputs (positive tests)
- Invalid inputs (negative tests)
- Boundary cases
- Injection attempts
```

## 세션 관리 테스트

```
@Cursor create tests for session handling:
- Login/logout
- Session timeout
- Session hijacking prevention
- Concurrent sessions
```

## 파일 업로드 테스트

```
@Cursor create file upload tests:
- Valid file types
- Invalid file types
- Size limits
- Multiple uploads
- Error handling
```

## 에러 처리 테스트

```
@Cursor test error handling:
- Database connection failures
- Invalid user input
- Missing files
- Permission errors
```

## 폼 검증 테스트

```
@Cursor create form validation tests for:
- Member registration
- Login form
- Board post form
- Message form
```

## 권한 테스트

```
@Cursor create authorization tests:
- Admin-only pages
- User-specific content
- Guest vs logged-in access
- Role-based permissions
```

## 데이터 무결성 테스트

```
@Cursor test data integrity:
- Duplicate prevention
- Referential integrity
- Data consistency
- Transaction rollback
```

## 크로스 브라우저 테스트 (JavaScript)

```
@Cursor create JavaScript tests for cross-browser compatibility:
- Chrome
- Firefox
- Safari
- Edge
```

## 모의 객체 (Mocking) 생성

```
@Cursor create mock objects for:
- Database connections
- External APIs
- File system operations
- Email sending
```

## 테스트 픽스처 (Fixtures)

```
@Cursor create test fixtures:
- Sample user data
- Sample board posts
- Sample messages
- Test database seeds
```

## 코드 커버리지 설정

```
@Cursor setup code coverage reporting:
- Configure PHPUnit for coverage
- Set coverage thresholds
- Generate HTML reports
```

## 자동화된 테스트 실행

```
@Cursor create automated test runner:
- Pre-commit hooks
- CI/CD integration
- Test result reporting
```

## 특정 버그에 대한 테스트

```
@Cursor create test cases for the SQL injection bug fixed in PR #123
```

## 경계값 테스트

```
@Cursor create boundary value tests for:
- Password length (min/max)
- File size limits
- Text field limits
- Numeric ranges
```

## 동시성 테스트

```
@Cursor test concurrent operations:
- Multiple users posting simultaneously
- Race conditions
- Deadlock scenarios
```

## 백업/복구 테스트

```
@Cursor create tests for backup and recovery procedures
```

## 스트레스 테스트

```
@Cursor create stress tests:
- High user load
- Large file uploads
- Database query stress
- Memory usage under load
```

## 테스트 문서화

```
@Cursor document test strategy:
- What to test
- How to run tests
- Test naming conventions
- Adding new tests
```

## 실패 시나리오 테스트

```
@Cursor create tests for failure scenarios:
- Network failures
- Database unavailability
- Disk space issues
- Service dependencies down
```

## 사용자 입력 퍼징 (Fuzzing)

```
@Cursor create fuzzing tests for user inputs:
- Random data generation
- Special characters
- Unicode characters
- Very long strings
```

## 테스트 리팩토링

```
@Cursor refactor existing tests:
- Remove duplication
- Improve readability
- Better assertions
- Test organization
```

## CI/CD 파이프라인 테스트 통합

```
@Cursor integrate tests with GitHub Actions:
- Run on every push
- Run on PRs
- Parallel test execution
- Fail on coverage drop
```

## 스냅샷 테스트

```
@Cursor create snapshot tests for:
- HTML output
- JSON responses
- Email templates
```

## 테스트 베스트 프랙티스

테스트 코드는 다음을 따라야 합니다:
- ✅ AAA 패턴 (Arrange, Act, Assert)
- ✅ 명확한 테스트 이름
- ✅ 독립적인 테스트 (서로 영향 없음)
- ✅ 빠른 실행 속도
- ✅ 실제 시나리오 반영
- ✅ 유지보수 가능한 코드
- ✅ 적절한 assertion 사용

## 테스트 커버리지 목표

- 🎯 Critical paths: 100%
- 🎯 Business logic: 80%+
- 🎯 Overall: 70%+
