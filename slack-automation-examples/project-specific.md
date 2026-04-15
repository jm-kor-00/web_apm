# 현재 프로젝트별 자동화 (PS Sharing Community)

현재 PS Sharing Community 프로젝트에 특화된 자동화 작업 예시입니다.

## 보안 강화

### SQL 인젝션 완전 제거
```
@Cursor audit all PHP files for SQL injection vulnerabilities:
- htdocs/member_*.php
- htdocs/board_*.php
- htdocs/message_*.php
- htdocs/reply_*.php
- htdocs/admin*.php
Replace all raw queries with prepared statements
```

### XSS 방어 구현
```
@Cursor add XSS protection:
- Find all echo/print statements with user data
- Add proper escaping (htmlspecialchars)
- Create sanitization helpers
- Test with XSS payloads
```

### CSRF 토큰 추가
```
@Cursor add CSRF protection to all forms:
- member_form.php
- login_form.php
- board_form.php
- message_form.php
- admin forms
```

### 세션 보안 강화
```
@Cursor enhance session security in:
- login.php
- ps_enter.php
- logout.php
Add session fixation prevention, secure cookies, timeout
```

## 코드 품질 개선

### MVC 리팩토링
```
@Cursor refactor to MVC architecture:
1. Create Models/ directory for database operations
2. Create Views/ directory for HTML templates
3. Create Controllers/ directory for business logic
4. Migrate member management first as example
5. Update other modules to follow pattern
```

### 데이터베이스 클래스 생성
```
@Cursor create Database class:
- PDO connection management
- Prepared statement helpers
- Transaction support
- Error handling
- Use in all files instead of direct mysqli
```

### 코드 중복 제거
```
@Cursor find duplicated code patterns in:
- board_insert.php vs message_insert.php
- board_modify.php vs message_modify.php
Extract common functions to shared utility file
```

## 사용자 경험 개선

### 반응형 디자인
```
@Cursor make the site fully responsive:
- Update CSS in htdocs/css/
- Mobile-first approach
- Test on common breakpoints
- Touch-friendly buttons
```

### Ajax 폼 제출
```
@Cursor convert forms to Ajax:
- No page reload on submit
- Show loading indicators
- Display success/error messages
- Update login_form.php first as example
```

### 실시간 입력 검증
```
@Cursor add client-side validation:
- Email format check in member_form.php
- Password strength indicator
- Username availability check
- Immediate feedback to users
```

### 에러 메시지 개선
```
@Cursor improve user-facing error messages:
- Replace technical errors with friendly messages
- Add Korean language support
- Provide actionable guidance
- Keep technical details in logs only
```

## 기능 확장

### 비밀번호 재설정
```
@Cursor implement password reset:
1. Add "Forgot Password" link to login_form.php
2. Create password reset request form
3. Generate secure reset tokens
4. Send email with reset link
5. Create password reset confirmation page
6. Update database schema
```

### 프로필 사진 업로드
```
@Cursor add profile picture feature:
1. Add profile_picture column to members table
2. Create upload form in member_modify_form.php
3. Implement secure file upload
4. Resize and optimize images
5. Display in member profiles
6. Add default avatar
```

### 게시글 좋아요 기능
```
@Cursor implement post likes:
1. Create likes table (user_id, board_id, created_at)
2. Add like button to board_view.php
3. Ajax like/unlike functionality
4. Display like count
5. Show who liked (optional)
6. Prevent duplicate likes
```

### 댓글 기능 개선
```
@Cursor enhance reply system in reply_*.php:
- Nested replies (thread support)
- Rich text editor
- Like replies
- Edit own replies
- Better layout
```

### 알림 시스템
```
@Cursor create notification system:
1. Create notifications table
2. Notify on new replies to user's posts
3. Notify on new messages
4. Notification bell icon in header
5. Mark as read functionality
6. Email notifications (optional)
```

### 게시글 검색
```
@Cursor add search to board:
1. Create search form in board_list.php
2. Full-text search implementation
3. Filter by date, author, tags
4. Highlight search terms in results
5. Search suggestions
```

### 태그 시스템
```
@Cursor implement tagging:
1. Create tags table and board_tags relation
2. Add tag input to board_form.php
3. Tag-based filtering in board_list.php
4. Popular tags widget
5. Tag autocomplete
```

## 관리자 기능 개선

### 대시보드 생성
```
@Cursor enhance admin.php with dashboard:
- Total users, posts, messages statistics
- Recent activity feed
- Quick actions
- Charts (using Chart.js)
- System health indicators
```

### 콘텐츠 모더레이션
```
@Cursor add moderation features:
- Report inappropriate content
- Review queue for admins
- Approve/delete posts
- Ban users
- Bulk actions
```

### 사용자 관리 개선
```
@Cursor improve user management in admin_member_*.php:
- Search users
- Filter by status
- Bulk operations
- Export user list
- View user activity
```

### 로그 뷰어
```
@Cursor create admin log viewer:
- Display system logs
- Filter by level (error, warning, info)
- Search logs
- Log rotation
```

## 성능 최적화

### 게시판 쿼리 최적화
```
@Cursor optimize board queries:
- Add indexes to board table
- Optimize board_list.php pagination
- Cache post counts
- Reduce JOIN complexity
```

### 메시지 시스템 최적화
```
@Cursor optimize message system:
- Index on user_id, created_at
- Pagination in message_box.php
- Lazy load message content
- Archive old messages
```

### 이미지 최적화
```
@Cursor optimize uploaded images in data/:
- Auto-resize on upload
- Generate thumbnails
- Compress images
- Convert to WebP
```

### 캐싱 구현
```
@Cursor add caching:
- Cache board list
- Cache user sessions (Redis)
- Cache static content
- Add cache invalidation
```

## 데이터베이스 개선

### 외래 키 추가
```
@Cursor add foreign keys to:
- htdocs/db/board.sql
- htdocs/db/message.sql
- htdocs/db/reply.sql
Ensure referential integrity
```

### 인덱스 추가
```
@Cursor analyze queries and add indexes:
- board table (author, created_at)
- message table (sender, receiver, created_at)
- reply table (board_id, user_id)
```

### 마이그레이션 시스템
```
@Cursor create database migration system:
- Version tracking
- Up/down migrations
- Schema changes history
- Rollback capability
```

## 테스트 추가

### 인증 테스트
```
@Cursor create tests for authentication:
- Login success/failure
- Session management
- Logout
- Access control
```

### 게시판 테스트
```
@Cursor create tests for board operations:
- Create post
- Edit post
- Delete post
- View post
- Permissions
```

### 보안 테스트
```
@Cursor create security tests:
- SQL injection attempts
- XSS attempts
- CSRF protection
- Session security
```

## 문서화

### API 문서 생성
```
@Cursor document all PHP functions:
- Add PHPDoc comments
- Parameter types
- Return types
- Usage examples
Generate API documentation
```

### 사용자 가이드 (한글)
```
@Cursor create Korean user guide:
- 회원가입 방법
- 게시글 작성 방법
- 메시지 보내기
- FAQ
```

### 개발자 문서
```
@Cursor create developer documentation:
- Project structure
- Database schema
- Setup instructions
- Contributing guide
```

## 배포 자동화

### Docker 설정
```
@Cursor create Docker setup:
- Dockerfile for Apache/PHP
- docker-compose.yml (web, mysql)
- Environment configuration
- Volume management
```

### 배포 스크립트
```
@Cursor create deployment script:
- Database backup
- Code deployment
- Database migration
- Cache clearing
- Health check
```

## 특정 파일 개선

### login.php 보안 강화
```
@Cursor secure login.php:
- Use prepared statements
- Add rate limiting
- Implement account lockout
- Add login attempt logging
- CAPTCHA after failures
```

### member_form.php 개선
```
@Cursor improve member_form.php:
- Add client-side validation
- Password strength meter
- Username availability check
- Terms acceptance checkbox
- Better error display
```

### board_list.php 개선
```
@Cursor enhance board_list.php:
- Better pagination
- Sorting options
- Search functionality
- Filter by category/tag
- Sticky posts
```

### admin.php 완전 리뉴얼
```
@Cursor rebuild admin.php:
- Modern dashboard layout
- Statistics widgets
- Quick actions
- Recent activity
- User management
- System settings
```

## PS 특화 기능

### 문제 난이도 시스템
```
@Cursor add PS difficulty rating:
1. Add difficulty column to board table
2. Difficulty selector in board_form.php
3. Filter by difficulty
4. Display difficulty badges
5. Statistics by difficulty
```

### 코드 하이라이팅
```
@Cursor add syntax highlighting for code:
- Integrate Prism.js or highlight.js
- Support multiple languages (C++, Python, Java)
- Line numbers
- Copy button
```

### 풀이 공유 템플릿
```
@Cursor create solution template:
- Problem description
- Approach/Algorithm
- Time complexity
- Space complexity
- Code section
- Test cases
```

### 스터디 그룹 기능
```
@Cursor implement study groups:
1. Create groups table
2. Group creation/joining
3. Group-specific boards
4. Group members list
5. Group activity feed
```

## 마이그레이션

### PHP 버전 업그레이드
```
@Cursor prepare for PHP 8.x:
- Fix deprecated functions
- Add type declarations
- Use modern syntax
- Test compatibility
```

### MySQL to PostgreSQL (선택사항)
```
@Cursor plan MySQL to PostgreSQL migration:
1. Convert SQL files
2. Update PHP database code
3. Data migration script
4. Test thoroughly
```

## 통합

### GitHub OAuth 로그인
```
@Cursor add GitHub login:
- OAuth setup
- Login button
- Account linking
- Profile sync
```

### 메일 서비스 연동
```
@Cursor integrate email service:
- Setup PHPMailer or similar
- Welcome email
- Notification emails
- Password reset emails
- Email templates
```

## 프로젝트 특화 팁

모든 작업 시 고려사항:
- ✅ 한글 지원 (UTF-8)
- ✅ SEED 그룹 특화 기능
- ✅ PS(Problem Solving) 컨텍스트
- ✅ 학생 사용자 고려
- ✅ 코드 공유 최적화
- ✅ 알고리즘 토론 지원
