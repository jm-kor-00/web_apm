# 보안 감사 자동화

## 전체 보안 감사

```
@Cursor perform comprehensive security audit of my codebase and fix all vulnerabilities
```

## OWASP Top 10 검사

```
@Cursor check for OWASP Top 10 vulnerabilities:
- Injection attacks
- Broken authentication
- Sensitive data exposure
- XML external entities
- Broken access control
- Security misconfiguration
- XSS
- Insecure deserialization
- Using components with known vulnerabilities
- Insufficient logging
```

## SQL 인젝션 감사

```
@Cursor audit all database queries for SQL injection:
- Find all raw SQL queries
- Check for proper parameterization
- Identify vulnerable inputs
- Fix all issues found
```

## XSS (Cross-Site Scripting) 감사

```
@Cursor find and fix XSS vulnerabilities:
- Check all echo/print statements
- Verify proper output escaping
- Audit user-generated content display
- Fix reflected and stored XSS
```

## CSRF (Cross-Site Request Forgery) 보호

```
@Cursor implement CSRF protection:
- Add CSRF tokens to all forms
- Verify tokens on submission
- Implement token rotation
- Fix all unprotected forms
```

## 인증 시스템 보안

```
@Cursor audit authentication system:
- Password hashing (use bcrypt/argon2)
- Password strength requirements
- Account lockout mechanism
- Secure session management
- Remember me functionality security
```

## 권한 관리 검사

```
@Cursor check authorization and access control:
- Verify user permissions
- Check admin panel access
- Audit file access controls
- Fix privilege escalation issues
```

## 파일 업로드 보안

```
@Cursor audit file upload security:
- File type validation (whitelist)
- File size limits
- Path traversal prevention
- Malware scanning suggestions
- Secure file storage location
```

## 세션 보안

```
@Cursor audit session security:
- Session fixation prevention
- Session hijacking protection
- Secure session cookies (httponly, secure)
- Session timeout implementation
- Proper session destruction on logout
```

## 데이터 검증 및 새니타이제이션

```
@Cursor check input validation and sanitization:
- All user inputs validated
- Proper data type checking
- Email/URL validation
- HTML sanitization
- Database input sanitization
```

## 민감한 데이터 보호

```
@Cursor find and protect sensitive data:
- Password storage (never plain text)
- API keys and secrets
- Personal information (PII)
- Credit card data (if any)
- Encryption recommendations
```

## 에러 정보 노출 방지

```
@Cursor check for information disclosure:
- Generic error messages for users
- No stack traces in production
- No database errors exposed
- Remove debug information
- Proper error logging
```

## HTTP 헤더 보안

```
@Cursor add security headers:
- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security
- X-XSS-Protection
```

## 데이터베이스 보안

```
@Cursor audit database security:
- Least privilege principle
- Encrypted connections
- No root/admin credentials in code
- Proper credential storage
- Regular backup verification
```

## API 보안 (있을 경우)

```
@Cursor check API security:
- Authentication required
- Rate limiting
- Input validation
- Proper error handling
- CORS configuration
```

## 비밀번호 정책

```
@Cursor implement strong password policy:
- Minimum length (8-12 chars)
- Complexity requirements
- Password history
- Prevent common passwords
- Password change mechanism
```

## 로깅 및 모니터링

```
@Cursor implement security logging:
- Login attempts (success/failure)
- Admin actions
- Sensitive operations
- Suspicious activities
- No sensitive data in logs
```

## 의존성 보안 검사

```
@Cursor check for vulnerable dependencies:
- Outdated libraries
- Known CVEs
- Security patches needed
- Update recommendations
```

## 코드 인젝션 방지

```
@Cursor check for code injection vulnerabilities:
- eval() usage
- system() commands
- File inclusion vulnerabilities
- Command injection
```

## 브루트 포스 공격 방지

```
@Cursor implement brute force protection:
- Login rate limiting
- Account lockout
- CAPTCHA after failed attempts
- IP-based blocking
```

## 디렉토리 리스팅 방지

```
@Cursor check for directory listing vulnerabilities:
- Verify .htaccess configurations
- Index files in all directories
- Proper file permissions
```

## 하드코딩된 비밀 검사

```
@Cursor find hardcoded secrets:
- API keys
- Passwords
- Database credentials
- Encryption keys
- Replace with environment variables
```

## 정규 표현식 DoS (ReDoS)

```
@Cursor check regex patterns for ReDoS vulnerabilities
```

## 타이밍 공격 방지

```
@Cursor check for timing attack vulnerabilities in:
- Password comparison
- Token validation
- Use constant-time comparison
```

## 보안 체크리스트

감사 결과는 다음을 포함합니다:

### 🔴 Critical (즉시 수정 필요)
- SQL Injection
- Authentication bypass
- Arbitrary file upload
- Remote code execution

### 🟠 High (빠른 수정 필요)
- XSS vulnerabilities
- CSRF missing
- Weak password hashing
- Sensitive data exposure

### 🟡 Medium (계획적 수정)
- Missing security headers
- Information disclosure
- Weak session management
- Insufficient logging

### 🟢 Low (개선 권장)
- Missing rate limiting
- Weak password policy
- Missing CAPTCHA
- Outdated dependencies

### ✅ 자동 수정 가능
- 수정 PR 자동 생성
- 테스트 코드 추가
- 문서 업데이트
