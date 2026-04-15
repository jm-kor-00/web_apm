# 코드 리뷰 자동화

## 기본 코드 리뷰

```
@Cursor review my latest PR and provide detailed feedback
```

## 특정 측면에 집중한 리뷰

### 보안 중심 리뷰
```
@Cursor review my codebase for security vulnerabilities:
- SQL injection
- XSS attacks
- CSRF vulnerabilities
- Insecure file uploads
- Session management issues
```

### 성능 중심 리뷰
```
@Cursor review my code for performance issues:
- Slow database queries
- N+1 query problems
- Memory leaks
- Inefficient loops
- Missing indexes
```

### 코드 품질 리뷰
```
@Cursor review code quality in htdocs/:
- Code duplication
- Complex functions (cyclomatic complexity)
- Naming conventions
- PSR-12 compliance
- Error handling
```

## 특정 파일/폴더 리뷰

```
@Cursor review all files in htdocs/admin*.php and check for:
- Access control issues
- Input validation
- Error handling
- Code organization
```

## PR 리뷰 (GitHub PR 번호 지정)

```
@Cursor review PR #45 and check:
- Breaking changes
- Test coverage
- Documentation updates
- Migration requirements
```

## 리뷰 + 수정

```
@Cursor review htdocs/login.php and automatically fix any issues found
```

## 비교 리뷰

```
@Cursor compare htdocs/board_insert.php with htdocs/message_insert.php 
and suggest consistency improvements
```

## 아키텍처 리뷰

```
@Cursor review my overall architecture and suggest improvements:
- Separation of concerns
- MVC pattern adherence
- Database design
- File organization
```

## 접근성 리뷰 (웹 프론트엔드)

```
@Cursor review all PHP files that generate HTML for accessibility issues:
- ARIA labels
- Semantic HTML
- Keyboard navigation
- Screen reader compatibility
```

## 리뷰 결과 포맷

리뷰 결과는 다음을 포함합니다:
- ✅ 잘된 점
- ⚠️ 개선이 필요한 점
- 🐛 발견된 버그
- 💡 제안사항
- 📝 자동 생성된 PR (수정사항이 있을 경우)
