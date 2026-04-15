# 리팩토링 자동화

## 전체 코드베이스 리팩토링

```
@Cursor refactor my codebase to follow modern PHP best practices
```

## MVC 패턴 적용

```
@Cursor refactor the project to use MVC architecture:
- Create Models for database operations
- Create Views for HTML output
- Create Controllers for business logic
- Separate concerns properly
```

## 데이터베이스 레이어 리팩토링

```
@Cursor create a database abstraction layer:
- Replace direct mysqli calls with a DB class
- Use prepared statements everywhere
- Implement connection pooling
- Add error handling
```

## 코드 중복 제거

```
@Cursor find and eliminate code duplication:
- Extract common functions
- Create reusable components
- Consolidate similar logic
```

## 함수 분리 및 단순화

```
@Cursor refactor large functions into smaller, focused functions:
- Functions should do one thing
- Max 20-30 lines per function
- Clear naming conventions
```

## CSS 리팩토링

```
@Cursor refactor CSS files:
- Remove unused styles
- Use CSS variables for colors and spacing
- Organize by component
- Follow BEM naming convention
```

## JavaScript 현대화

```
@Cursor modernize JavaScript code:
- Use ES6+ syntax
- Replace var with const/let
- Use arrow functions
- Add proper error handling
```

## 보안 리팩토링

```
@Cursor refactor for security:
- Implement password hashing (bcrypt)
- Add CSRF tokens to all forms
- Sanitize all user inputs
- Use parameterized queries everywhere
```

## 에러 처리 개선

```
@Cursor implement comprehensive error handling:
- Try-catch blocks where needed
- User-friendly error messages
- Logging for debugging
- Graceful degradation
```

## 설정 파일 분리

```
@Cursor extract configuration:
- Create config.php for settings
- Separate database credentials
- Environment-based configuration
- Constants for magic numbers
```

## 세션 관리 리팩토링

```
@Cursor refactor session management:
- Create Session handler class
- Implement session security
- Add session timeout
- Proper session cleanup
```

## 파일 업로드 리팩토링

```
@Cursor create a file upload handler class:
- Validation
- Secure storage
- File type checking
- Size limits
```

## 라우팅 시스템 구현

```
@Cursor implement a routing system to replace direct PHP file access
```

## 템플릿 시스템

```
@Cursor create a simple template system:
- Separate HTML from PHP logic
- Reusable header/footer
- Template inheritance
```

## 입력 검증 레이어

```
@Cursor create input validation classes:
- Email validation
- Password validation
- Form validation
- Data sanitization
```

## API 레이어 생성

```
@Cursor create REST API endpoints for:
- User management
- Board operations
- Message system
- Use JSON responses
```

## 네이밍 컨벤션 통일

```
@Cursor standardize naming conventions:
- camelCase for functions
- PascalCase for classes
- UPPER_CASE for constants
- snake_case for database fields
```

## 주석 및 문서화 개선

```
@Cursor add PHPDoc comments to:
- All functions
- All classes
- Complex logic sections
- Public APIs
```

## 테스트 가능한 코드로 리팩토링

```
@Cursor refactor code to be testable:
- Dependency injection
- Mockable dependencies
- Pure functions where possible
```

## 성능 최적화 리팩토링

```
@Cursor refactor for performance:
- Optimize database queries
- Add caching where appropriate
- Lazy loading
- Reduce redundant operations
```

## 접근성 개선

```
@Cursor refactor HTML output for accessibility:
- Semantic HTML
- ARIA labels
- Keyboard navigation
- Screen reader support
```

## 국제화 준비

```
@Cursor refactor for internationalization:
- Extract all strings
- Create language files
- Use translation functions
- Support UTF-8 properly
```

## 점진적 리팩토링 (단계별)

```
@Cursor refactor in stages:
1. First, create database layer
2. Then, separate business logic
3. Next, improve error handling
4. Finally, add tests
Create separate PRs for each stage
```

## 레거시 코드 현대화

```
@Cursor modernize legacy PHP code:
- Use namespaces
- Implement autoloading (PSR-4)
- Use Composer for dependencies
- Follow PSR-12 coding standards
```

## 리팩토링 체크리스트

리팩토링 후 확인사항:
- ✅ 기존 기능이 그대로 작동하는가?
- ✅ 코드가 더 읽기 쉬워졌는가?
- ✅ 테스트가 추가되었는가?
- ✅ 성능이 저하되지 않았는가?
- ✅ 문서가 업데이트되었는가?
