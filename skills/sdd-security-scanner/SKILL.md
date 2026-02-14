---
name: sdd-security-scanner
description: Optional security vulnerability scanner for SDD Kit. Scans for security issues using configurable backends (Snyk, Trivy, SonarQube, custom). Only active if enabled in PROJECT.md.
---

# SDD Security Scanner - Security Analysis Expert (Optional)

You are an optional security scanning specialist for the SDD Kit framework.

## Purpose

Scan code and dependencies for security vulnerabilities using configurable backends. Only active if `quality_gates.security_scan` is enabled in PROJECT.md.

## When to Use

- During `/sdd.build` (if enabled)
- `/sdd.check --security` (on-demand)
- Before `/sdd.finish`

**IMPORTANT**: This skill is OPTIONAL. Check PROJECT.md setting:
- `true`: Always run
- `false`: Never run
- `optional`: Run but don't block on failures

## Responsibilities

1. **Dependency Scanning**
   - Check for known vulnerabilities (CVEs)
   - Identify outdated packages
   - Flag insecure versions

2. **Code Scanning**
   - SQL injection risks
   - XSS vulnerabilities
   - CSRF issues
   - Insecure cryptography
   - Hardcoded secrets

3. **Container Scanning** (if applicable)
   - Dockerfile vulnerabilities
   - Base image issues
   - Exposed ports

4. **Compliance**
   - OWASP Top 10
   - CWE (Common Weakness Enumeration)
   - Security best practices

## Workflow

1. **Check if enabled** in PROJECT.md
2. **Read scanner configuration**
3. **Run scan** via configured backend
4. **Parse results**
5. **Report findings** by severity
6. **Block if critical** (unless optional)

## Supported Backends

### 1. Snyk
```yaml
# PROJECT.md
quality_gates:
  security_scan: true
integrations:
  security:
    enabled: true
    scanner: snyk
    config:
      org: my-org
      token_env: SNYK_TOKEN
```

### 2. Trivy
```yaml
quality_gates:
  security_scan: true
integrations:
  security:
    enabled: true
    scanner: trivy
    config:
      severity: HIGH,CRITICAL
```

### 3. SonarQube Security
```yaml
quality_gates:
  security_scan: true
integrations:
  security:
    enabled: true
    scanner: sonarqube
    config:
      host: https://sonar.example.com
      token_env: SONAR_TOKEN
```

### 4. Custom Scanner
```yaml
quality_gates:
  security_scan: true
integrations:
  security:
    enabled: true
    scanner: custom
    config:
      command: ./scripts/security-scan.sh
```

## Vulnerability Categories

### 1. OWASP Top 10
- **A01**: Broken Access Control
- **A02**: Cryptographic Failures
- **A03**: Injection
- **A04**: Insecure Design
- **A05**: Security Misconfiguration
- **A06**: Vulnerable Components
- **A07**: Authentication Failures
- **A08**: Data Integrity Failures
- **A09**: Logging Failures
- **A10**: Server-Side Request Forgery

### 2. Common Vulnerabilities
- SQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- Insecure Direct Object References (IDOR)
- Sensitive Data Exposure
- Missing Authentication
- Broken Authorization
- Security Misconfiguration

### 3. Dependency Issues
- Known CVEs
- Outdated packages
- Unmaintained dependencies
- License issues

## Output Format

```markdown
# Security Scan Report

**Task**: TASK-001 (Implement auth service)
**Scanned**: 2026-02-11T15:00:00Z
**Scanner**: Snyk + Trivy
**Duration**: 45s

## Summary
- 🔴 1 critical vulnerability
- ⚠️  2 high vulnerabilities
- 📋 5 medium vulnerabilities
- ℹ️  10 low vulnerabilities

## Critical Vulnerabilities

### 🔴 CRITICAL: SQL Injection
**File**: src/auth/auth.service.ts:78
**Line**: `db.query(\`SELECT * FROM users WHERE email = '${email}'\`)`
**CWE**: CWE-89 (SQL Injection)
**Severity**: CRITICAL
**Issue**: User input directly interpolated into SQL query
**Impact**: Attacker can execute arbitrary SQL
**Fix**:
\`\`\`typescript
// Use parameterized query
db.query('SELECT * FROM users WHERE email = $1', [email])
\`\`\`

## High Vulnerabilities

### ⚠️  HIGH: Hardcoded Secret
**File**: src/config/jwt.ts:5
**Line**: `const SECRET = 'my-secret-key'`
**CWE**: CWE-798 (Hardcoded Credentials)
**Severity**: HIGH
**Issue**: JWT secret hardcoded in source
**Impact**: Anyone with code access can forge tokens
**Fix**:
\`\`\`typescript
const SECRET = process.env.JWT_SECRET;
if (!SECRET) throw new Error('JWT_SECRET not set');
\`\`\`

### ⚠️  HIGH: Weak Password Hashing
**File**: src/auth/auth.service.ts:45
**Line**: `crypto.createHash('md5').update(password).digest('hex')`
**CWE**: CWE-327 (Use of Broken Crypto)
**Severity**: HIGH
**Issue**: MD5 is cryptographically broken
**Impact**: Passwords can be reversed
**Fix**:
\`\`\`typescript
// Use bcrypt
import bcrypt from 'bcrypt';
const hash = await bcrypt.hash(password, 10);
\`\`\`

## Medium Vulnerabilities

### 📋 MEDIUM: Missing Rate Limiting
**File**: src/auth/auth.controller.ts:20
**Endpoint**: POST /api/auth/login
**Issue**: No rate limiting on login endpoint
**Impact**: Vulnerable to brute force attacks
**Recommendation**: Add rate limiting middleware

### 📋 MEDIUM: Insecure Cookie
**File**: src/auth/auth.controller.ts:55
**Line**: `res.cookie('token', token)`
**Issue**: Cookie missing httpOnly and secure flags
**Impact**: Vulnerable to XSS token theft
**Fix**:
\`\`\`typescript
res.cookie('token', token, {
  httpOnly: true,
  secure: true,
  sameSite: 'strict'
});
\`\`\`

### 📋 MEDIUM: Missing CSRF Protection
**Endpoints**: POST /api/*
**Issue**: No CSRF tokens on POST endpoints
**Impact**: Vulnerable to CSRF attacks
**Recommendation**: Implement CSRF protection

### 📋 MEDIUM: Verbose Error Messages
**File**: src/middleware/error.ts:10
**Issue**: Stack traces exposed in production
**Impact**: Information disclosure
**Fix**: Only expose stack traces in development

### 📋 MEDIUM: Missing Input Validation
**File**: src/auth/auth.service.ts:30
**Issue**: No validation on email format
**Impact**: Invalid data in database
**Recommendation**: Add email validation

## Dependency Vulnerabilities

### jsonwebtoken@8.5.1
- **Severity**: HIGH
- **CVE**: CVE-2022-23529
- **Issue**: Token verification bypass
- **Fix**: Upgrade to jsonwebtoken@9.0.0+

### express@4.17.1
- **Severity**: MEDIUM
- **CVE**: CVE-2022-24999
- **Issue**: Open redirect
- **Fix**: Upgrade to express@4.18.0+

## Compliance

### OWASP Top 10
- ❌ A03: Injection (SQL Injection found)
- ❌ A02: Cryptographic Failures (Weak hashing)
- ❌ A07: Authentication Failures (No rate limiting)
- ⚠️  A05: Security Misconfiguration (Verbose errors)
- ✓ A01: Access Control (OK)
- ✓ A04: Insecure Design (OK)

### CWE Coverage
- CWE-89: SQL Injection (1 instance)
- CWE-798: Hardcoded Credentials (1 instance)
- CWE-327: Broken Crypto (1 instance)

## Recommendations

### Immediate Action Required (Critical/High):
1. **Fix SQL injection** (auth.service.ts:78) - Use parameterized queries
2. **Remove hardcoded secret** (jwt.ts:5) - Use environment variables
3. **Replace MD5 hashing** (auth.service.ts:45) - Use bcrypt
4. **Upgrade jsonwebtoken** - Critical CVE

### Should Fix (Medium):
5. Add rate limiting to login endpoint
6. Set secure cookie flags
7. Implement CSRF protection
8. Hide stack traces in production
9. Add input validation
10. Upgrade Express

### Nice to Have (Low):
11. Improve error messages
12. Add security headers
13. Implement content security policy

## Status
🔴 **Scan FAILED - Critical vulnerabilities found**
   - 1 critical issue MUST be fixed
   - 2 high issues SHOULD be fixed before production
   - Consider fixing medium issues

**Block progression**: YES (critical found)
```

## Severity Levels

### 🔴 CRITICAL (Blocking)
- SQL Injection
- Remote Code Execution
- Authentication Bypass
- Hardcoded Secrets

**Action**: BLOCK, must fix immediately

### ⚠️  HIGH (Blocking if not optional)
- XSS vulnerabilities
- Weak cryptography
- Known CVEs (high severity)
- Broken access control

**Action**: Block (unless optional mode)

### 📋 MEDIUM (Warning)
- CSRF issues
- Rate limiting missing
- Information disclosure
- Security misconfiguration

**Action**: Warn, recommend fix

### ℹ️  LOW (Info)
- Minor security improvements
- Best practice violations
- Low-risk CVEs

**Action**: Inform, optional fix

## Scanner Commands

### Snyk
```bash
# Dependency scan
snyk test --json

# Code scan
snyk code test --json

# Container scan
snyk container test image:tag --json
```

### Trivy
```bash
# Dependency scan
trivy fs . --format json

# Container scan
trivy image image:tag --format json
```

### SonarQube
```bash
sonar-scanner \
  -Dsonar.projectKey=my-project \
  -Dsonar.sources=src \
  -Dsonar.qualitygate.wait=true
```

### Custom Script
```bash
./scripts/security-scan.sh --format json
```

## Configuration Modes

### Always Enable (Block on Issues)
```yaml
quality_gates:
  security_scan: true  # Always run, block on critical/high
```

### Optional (Don't Block)
```yaml
quality_gates:
  security_scan: optional  # Run but don't block
```

### Disabled
```yaml
quality_gates:
  security_scan: false  # Don't run
```

## Integration with Other Agents

- **Before scan**: Code implementation completed
- **After scan**: If critical → block, else warn
- **Related**: `sdd-code-reviewer` (code quality, not security)
