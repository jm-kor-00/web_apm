# 고급 워크플로우

복잡한 다단계 작업과 워크플로우 자동화 예시입니다.

## 전체 프로젝트 현대화

### 레거시 코드 마이그레이션 (다단계)
```
@Cursor modernize the entire codebase in phases:

Phase 1: Infrastructure
- Setup Composer for dependency management
- Add PSR-4 autoloading
- Create namespaced structure

Phase 2: Database Layer
- Create Database abstraction class
- Migrate from mysqli to PDO
- Implement repository pattern

Phase 3: Security
- Add CSRF protection
- Upgrade password hashing
- Implement input validation layer

Phase 4: Architecture
- Refactor to MVC pattern
- Separate concerns
- Add routing system

Phase 5: Testing
- Add PHPUnit
- Create test suite
- Setup CI/CD

Create separate PRs for each phase.
```

## 마이크로서비스 분리

```
@Cursor split the monolith into microservices:
1. Identify service boundaries (User, Board, Message)
2. Create API contracts
3. Extract User service first
4. Add API gateway
5. Implement service communication
6. Add monitoring and logging
7. Create deployment configs
```

## 제로 다운타임 마이그레이션

```
@Cursor plan and implement zero-downtime database migration:
1. Create migration scripts
2. Add backward compatibility layer
3. Implement dual-write strategy
4. Setup data validation
5. Create rollback procedure
6. Add monitoring
7. Document migration steps
```

## 완전한 CI/CD 파이프라인

```
@Cursor setup complete CI/CD pipeline:

Pre-commit:
- Code linting
- Type checking
- Unit tests

On Push:
- Full test suite
- Code coverage
- Security scanning
- Build artifacts

On PR:
- Integration tests
- Performance tests
- Code review automation
- Preview deployment

On Merge to Main:
- Staging deployment
- E2E tests
- Smoke tests

On Tag:
- Production deployment
- Database migration
- Cache warming
- Health checks
- Rollback capability

Setup monitoring and alerts for all stages.
```

## 성능 벤치마킹 시스템

```
@Cursor create automated performance benchmarking:
1. Setup performance testing infrastructure
2. Create baseline benchmarks
3. Add performance tests to CI
4. Implement automated regression detection
5. Create performance dashboard
6. Alert on degradation
7. Generate performance reports
```

## 보안 강화 프로그램

```
@Cursor implement comprehensive security program:

Week 1: Assessment
- Security audit
- Vulnerability scanning
- Penetration testing
- Risk assessment

Week 2: Infrastructure Security
- WAF implementation
- DDoS protection
- SSL/TLS optimization
- Secure headers

Week 3: Application Security
- Input validation
- Output encoding
- CSRF protection
- SQL injection prevention
- XSS prevention

Week 4: Authentication & Authorization
- Multi-factor authentication
- Session security
- Password policies
- Role-based access control

Week 5: Monitoring & Response
- Security logging
- Intrusion detection
- Incident response plan
- Security monitoring dashboard

Document all changes and create runbooks.
```

## 데이터 분석 플랫폼 구축

```
@Cursor build analytics platform:
1. Design event tracking schema
2. Implement event collection
3. Create data pipeline
4. Setup data warehouse
5. Build analytics API
6. Create visualization dashboards
7. Implement real-time analytics
8. Add predictive analytics
9. Setup automated reports
```

## A/B 테스팅 프레임워크

```
@Cursor implement A/B testing framework:
1. Design experiment infrastructure
2. Create feature flag system
3. Implement variant assignment
4. Add event tracking
5. Create analysis tools
6. Build experiment dashboard
7. Implement statistical significance testing
8. Add automated rollout/rollback
```

## 멀티테넌시 아키텍처

```
@Cursor convert to multi-tenant architecture:
1. Design tenant isolation strategy
2. Update database schema
3. Implement tenant context
4. Add tenant routing
5. Create tenant management
6. Implement resource limits
7. Add billing integration
8. Create tenant dashboard
9. Document tenant onboarding
```

## 실시간 협업 기능

```
@Cursor add real-time collaboration:
1. Setup WebSocket infrastructure
2. Implement presence system
3. Add real-time editing
4. Implement conflict resolution
5. Add collaborative cursors
6. Implement change tracking
7. Add undo/redo across users
8. Create activity feed
```

## 검색 엔진 최적화 (SEO)

```
@Cursor implement comprehensive SEO:
1. Add semantic HTML
2. Implement meta tags
3. Create sitemap.xml
4. Add robots.txt
5. Implement structured data
6. Optimize page speed
7. Add Open Graph tags
8. Implement breadcrumbs
9. Create SEO monitoring
10. Generate SEO reports
```

## 모니터링 및 관찰성 스택

```
@Cursor setup observability stack:

Logging:
- Centralized logging
- Structured logs
- Log aggregation
- Log analysis

Metrics:
- Application metrics
- Infrastructure metrics
- Business metrics
- Custom dashboards

Tracing:
- Distributed tracing
- Request tracking
- Performance profiling

Alerting:
- Alert rules
- Escalation policies
- On-call rotation
- Incident management

Setup Prometheus, Grafana, ELK stack, or equivalents.
```

## 재해 복구 계획

```
@Cursor implement disaster recovery:
1. Define RTO and RPO
2. Setup automated backups
3. Implement backup testing
4. Create failover procedures
5. Setup disaster recovery site
6. Implement data replication
7. Create runbooks
8. Conduct DR drills
9. Document recovery procedures
```

## 글로벌 확장

```
@Cursor prepare for global expansion:
1. Implement internationalization (i18n)
2. Add localization (l10n)
3. Setup CDN
4. Implement geo-routing
5. Add multi-region deployment
6. Implement data residency
7. Add currency support
8. Create regional compliance
9. Setup global monitoring
```

## 기계 학습 통합

```
@Cursor integrate ML capabilities:
1. Identify ML use cases (spam detection, recommendations)
2. Collect and prepare training data
3. Setup ML infrastructure
4. Train initial models
5. Create prediction API
6. Implement A/B testing for models
7. Add model monitoring
8. Setup retraining pipeline
9. Create feedback loop
```

## 레거시 시스템 통합

```
@Cursor integrate with legacy systems:
1. Document legacy APIs
2. Create adapter layer
3. Implement data transformation
4. Add error handling
5. Create monitoring
6. Implement retry logic
7. Add circuit breakers
8. Create integration tests
9. Document integration points
```

## 컴플라이언스 프로그램

```
@Cursor implement compliance (GDPR, CCPA):
1. Data inventory
2. Consent management
3. Right to access
4. Right to deletion
5. Data portability
6. Privacy by design
7. Data protection impact assessment
8. Privacy policy
9. Cookie consent
10. Audit logging
```

## 성능 최적화 스프린트

```
@Cursor conduct performance sprint:

Day 1: Profiling
- Profile application
- Identify bottlenecks
- Prioritize optimizations

Day 2: Database
- Optimize queries
- Add indexes
- Implement caching

Day 3: Backend
- Optimize algorithms
- Reduce memory usage
- Add caching layers

Day 4: Frontend
- Code splitting
- Lazy loading
- Asset optimization

Day 5: Infrastructure
- CDN setup
- Load balancing
- Auto-scaling

Measure before/after metrics.
```

## 접근성 완전 준수

```
@Cursor achieve WCAG 2.1 AA compliance:
1. Accessibility audit
2. Semantic HTML fixes
3. Keyboard navigation
4. Screen reader support
5. Color contrast fixes
6. ARIA implementation
7. Focus management
8. Error handling
9. Accessible forms
10. Testing with assistive technologies
11. Documentation
12. Accessibility statement
```

## 데브옵스 성숙도 향상

```
@Cursor improve DevOps maturity:

Level 1: Initial
- Setup version control
- Basic CI/CD

Level 2: Managed
- Automated testing
- Infrastructure as Code
- Monitoring

Level 3: Defined
- Deployment automation
- Configuration management
- Container orchestration

Level 4: Measured
- Advanced monitoring
- Performance testing
- Chaos engineering

Level 5: Optimized
- Self-healing systems
- Predictive scaling
- AI-driven operations

Implement incrementally with metrics at each level.
```

## 완전 자동화된 릴리스

```
@Cursor setup fully automated release process:
1. Semantic versioning
2. Automated changelog
3. Release notes generation
4. Version bumping
5. Tag creation
6. Build automation
7. Deployment automation
8. Database migrations
9. Feature flags
10. Canary deployments
11. Automated rollback
12. Post-deployment validation
13. Stakeholder notifications
```

## 확장 가능한 아키텍처 재설계

```
@Cursor redesign for scalability:
1. Identify scaling bottlenecks
2. Design for horizontal scaling
3. Implement caching strategy
4. Add message queues
5. Implement event sourcing
6. Add CQRS pattern
7. Setup service mesh
8. Implement circuit breakers
9. Add auto-scaling
10. Load testing
11. Capacity planning
```

## 워크플로우 팁

### 점진적 접근
큰 작업은 단계별로:
```
@Cursor start with phase 1: database layer refactoring
(완료 후)
@Cursor now proceed to phase 2: business logic separation
```

### 병렬 작업
여러 에이전트 동시 실행:
```
# 터미널 1
@Cursor work on frontend modernization

# 터미널 2 (다른 Slack 쓰레드)
@Cursor work on backend API development
```

### 체크포인트 설정
중간 검증:
```
@Cursor implement user service, then pause for review before continuing
```

### 롤백 계획
항상 포함:
```
@Cursor implement this feature with easy rollback capability
```
