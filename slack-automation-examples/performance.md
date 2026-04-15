# 성능 최적화 자동화

## 전체 성능 분석

```
@Cursor analyze my codebase for performance issues and optimize:
- Database queries
- File operations
- Memory usage
- Response times
```

## 데이터베이스 쿼리 최적화

```
@Cursor optimize database queries:
- Find N+1 query problems
- Add missing indexes
- Optimize JOIN operations
- Use query caching
- Replace SELECT * with specific columns
```

## 인덱스 추천

```
@Cursor analyze database queries and recommend indexes for:
- htdocs/db/members.sql
- htdocs/db/board.sql
- htdocs/db/message.sql
- htdocs/db/reply.sql
```

## 페이지 로딩 속도 최적화

```
@Cursor optimize page load time:
- Minimize database calls
- Implement lazy loading
- Optimize asset loading
- Add caching headers
```

## 캐싱 구현

```
@Cursor implement caching strategy:
- Query result caching
- Page caching
- Session caching
- Static file caching
```

## 메모리 사용 최적화

```
@Cursor optimize memory usage:
- Identify memory leaks
- Optimize large array operations
- Use generators where appropriate
- Release resources properly
```

## N+1 쿼리 해결

```
@Cursor find and fix N+1 query problems in:
- Board listing with user info
- Message threads with replies
- User posts with metadata
```

## 쿼리 결과 페이지네이션

```
@Cursor implement efficient pagination for:
- Board list
- Message list
- User list (admin)
```

## 이미지 최적화

```
@Cursor optimize image handling:
- Resize on upload
- Compress images
- Use appropriate formats
- Lazy loading implementation
```

## 자산 최적화 (CSS/JS)

```
@Cursor optimize frontend assets:
- Minify CSS and JavaScript
- Combine files
- Remove unused code
- Use CDN for libraries
```

## 데이터베이스 연결 풀링

```
@Cursor implement database connection pooling to reduce connection overhead
```

## 느린 쿼리 식별 및 최적화

```
@Cursor identify slow queries and optimize:
- Add explain plan analysis
- Rewrite inefficient queries
- Add appropriate indexes
- Consider denormalization where needed
```

## 비동기 처리

```
@Cursor identify operations that can be asynchronous:
- Email sending
- File processing
- Report generation
- Notifications
```

## 세션 스토리지 최적화

```
@Cursor optimize session storage:
- Use database/Redis instead of files
- Minimize session data
- Implement session cleanup
```

## API 응답 시간 개선

```
@Cursor improve API response times:
- Add response caching
- Optimize data serialization
- Reduce payload size
- Implement rate limiting
```

## 정적 리소스 압축

```
@Cursor implement compression:
- Enable gzip/brotli compression
- Minify HTML output
- Optimize response headers
```

## 코드 프로파일링

```
@Cursor add profiling points to identify bottlenecks in:
- User registration
- Login process
- Board operations
- Message handling
```

## 배치 처리 최적화

```
@Cursor optimize batch operations:
- Use bulk inserts
- Batch updates
- Transaction optimization
```

## 전체 텍스트 검색 최적화

```
@Cursor implement efficient search:
- Add full-text indexes
- Optimize LIKE queries
- Consider search engine integration
```

## 파일 I/O 최적화

```
@Cursor optimize file operations:
- Reduce file system calls
- Use buffered I/O
- Optimize file upload handling
```

## 렌더링 최적화

```
@Cursor optimize HTML rendering:
- Reduce template complexity
- Cache rendered fragments
- Minimize DOM operations
```

## 자동완성/타입어헤드 최적화

```
@Cursor optimize autocomplete features:
- Implement debouncing
- Cache results
- Limit result set size
```

## 리소스 프리로딩

```
@Cursor implement resource preloading:
- DNS prefetch
- Preconnect to databases
- Prefetch critical resources
```

## 조건부 쿼리 최적화

```
@Cursor optimize conditional queries:
- Avoid OR in WHERE clauses
- Use UNION instead where appropriate
- Optimize CASE statements
```

## 테이블 파티셔닝 제안

```
@Cursor analyze tables and suggest partitioning strategy for:
- Large message tables
- Log tables
- Historical data
```

## 중복 코드 실행 제거

```
@Cursor identify and eliminate duplicate code execution:
- Redundant calculations
- Repeated queries
- Multiple file reads
```

## 지연 로딩 (Lazy Loading)

```
@Cursor implement lazy loading for:
- User profile data
- Board attachments
- Related content
```

## 데이터베이스 정규화/비정규화

```
@Cursor analyze database schema:
- Identify over-normalization
- Suggest strategic denormalization
- Balance between storage and speed
```

## 트랜잭션 최적화

```
@Cursor optimize database transactions:
- Reduce transaction scope
- Avoid long-running transactions
- Proper isolation levels
```

## CDN 활용 제안

```
@Cursor identify static assets that should use CDN:
- CSS files
- JavaScript libraries
- Images
- Fonts
```

## HTTP/2 최적화

```
@Cursor optimize for HTTP/2:
- Server push recommendations
- Header compression
- Multiplexing benefits
```

## 모바일 성능 최적화

```
@Cursor optimize for mobile devices:
- Reduce payload size
- Optimize images for mobile
- Touch event optimization
```

## 벤치마크 테스트 생성

```
@Cursor create performance benchmark tests:
- Page load times
- Query execution times
- API response times
- Memory usage baselines
```

## 성능 모니터링 설정

```
@Cursor setup performance monitoring:
- Application performance metrics
- Database performance metrics
- Resource usage tracking
- Alert thresholds
```

## 로그 쿼리 분석

```
@Cursor analyze slow query logs and provide optimization recommendations
```

## 성능 회귀 테스트

```
@Cursor create performance regression tests:
- Baseline performance metrics
- Automated performance testing
- Alerts on degradation
```

## 성능 최적화 체크리스트

최적화 후 확인사항:

### 데이터베이스
- ✅ 모든 WHERE/JOIN 컬럼에 인덱스
- ✅ N+1 쿼리 제거
- ✅ SELECT * 제거
- ✅ 쿼리 캐싱 활성화

### 프론트엔드
- ✅ CSS/JS 압축
- ✅ 이미지 최적화
- ✅ Lazy loading 구현
- ✅ 브라우저 캐싱

### 백엔드
- ✅ 응답 캐싱
- ✅ 세션 최적화
- ✅ 비동기 처리
- ✅ 연결 풀링

### 성능 목표
- 🎯 페이지 로드 < 2초
- 🎯 API 응답 < 200ms
- 🎯 데이터베이스 쿼리 < 50ms
- 🎯 First Contentful Paint < 1.5초
