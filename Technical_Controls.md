# Technical Controls & Security Specifications

## 1. ENCRYPTION SPECIFICATIONS

### 1.1 Encryption at Rest (Database)

#### Algorithm: AES-256-GCM
```
Standard: NIST FIPS 197
Mode: Galois/Counter Mode (GCM)
Key Length: 256 bits
IV/Nonce: 96 bits (random, unique per record)
Authentication Tag: 128 bits
Integrity: Built-in via GCM mode

Implementation Library:
- Java: javax.crypto.Cipher with AES/GCM/NoPadding
- Python: cryptography.hazmat.primitives.ciphers.Cipher
- Node.js: crypto.createCipheriv() with aes-256-gcm
- .NET: System.Security.Cryptography.AesGcm
```

#### Key Generation & Management
```
Key Derivation:
├─ Function: PBKDF2-SHA256
├─ Iterations: 100,000+ (NIST recommendation)
├─ Salt: 256-bit cryptographically random salt
├─ Pepper: Server-side additional secret (not user-derived)
└─ Output: 256-bit encryption key

Key Storage:
├─ Primary: AWS KMS (Hardware Security Module)
├─ Backup: Azure Key Vault (geo-redundant)
├─ None stored on application servers
├─ Access control: RBAC, MFA required
└─ Audit logging: All key access logged

Key Rotation:
├─ Schedule: 90-day automated rotation
├─ Process: New key generated, data re-encrypted gradually
├─ Old keys: Retained for decryption of old data
├─ Schedule: Quarterly rotation review
└─ Trigger: Immediately upon key compromise
```

**Database Encryption Schema:**
```sql
-- Health data table
CREATE TABLE health_measurements (
    id UUID PRIMARY KEY,
    user_id_token VARCHAR(64),  -- Pseudonym, not real ID
    
    -- Encrypted fields
    heart_rate BYTEA,  -- AES-256-GCM encrypted
    activity_data BYTEA,
    sleep_data BYTEA,
    geolocation BYTEA,
    
    -- Metadata (not encrypted - necessary for queries)
    measurement_type VARCHAR(32),  -- heart_rate, activity, sleep, gps
    timestamp_utc TIMESTAMP,
    
    -- Encryption metadata
    encryption_key_id VARCHAR(16),  -- References KMS key version
    iv_nonce BYTEA,  -- Unique IV for each record
    auth_tag BYTEA,  -- Authentication tag
    
    -- Data retention
    created_date DATE,
    planned_deletion_date DATE,
    
    -- Audit
    created_by VARCHAR(64),
    last_accessed TIMESTAMP NULL,
    
    INDEX (user_id_token, timestamp_utc)
);
```

---

### 1.2 Encryption in Transit

#### Protocol: TLS 1.3+
```
Minimum Version: TLS 1.3
Cipher Suites (allowed only):
├─ TLS_AES_256_GCM_SHA384  (primary)
├─ TLS_CHACHA20_POLY1305_SHA256
└─ TLS_AES_128_GCM_SHA256  (acceptable fallback)

Deprecated/Forbidden:
├─ TLS 1.2 (sunset date: Dec 31, 2027)
├─ SSLv3, TLSv1.0, TLSv1.1
└─ RC4, MD5, any cipher < 256 bits

Certificate Pinning:
├─ Public key pinning implemented
├─ Backup pin included (2/3 pins minimum required)
├─ Pin expiration: 180 days
├─ HPKP header included
└─ Preload list: HSTS included
```

**TLS Configuration Example:**
```nginx
# Nginx configuration
ssl_protocols TLSv1.3;
ssl_ciphers TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256;
ssl_prefer_server_ciphers on;
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:50m;
ssl_session_tickets off;

# HSTS - Strict Transport Security
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload";

# Certificate Pinning
add_header Public-Key-Pins "pin-sha256=\"BASE64_PUBLIC_KEY1\"; pin-sha256=\"BASE64_PUBLIC_KEY2\"; max-age=5184000; includeSubDomains";
```

#### Bluetooth Encryption
```
Standard: Bluetooth 5.1+
Pairing: Secure Authenticated Pairing (SAP)
Encryption: 128-bit AES-CCM
Authentication: HMAC-SHA256

Pairing Process:
1. Out-of-band (device confirmation code)
2. Numeric comparison for user verification
3. Link key generated using ECDH
4. Connection encrypted immediately after pairing
5. Re-encryption with Long-Term Key (LTK)

Frequency: Re-pair minimum every 30 days
```

---

## 2. AUTHENTICATION & AUTHORIZATION

### 2.1 Device Authentication

#### Device Certificate Pinning
```
Certificate Structure:
├─ Issuer: HealthTrack Device CA
├─ Validity: 2 years
├─ Key Algorithm: ECDSA P-256 (stronger than RSA)
├─ Serial Number: Unique per device
└─ Embedded in device firmware

Pinning Implementation:
├─ Mobile app pins device public key
├─ Device pins API certificate
├─ Fallback pin (alternate CA cert)
├─ Pin update mechanism via app updates

Certificate Verification:
1. Check certificate validity
2. Verify signature chain
3. Compare to pinned key
4. Validate serial number
5. Check revocation list (CRL)
```

### 2.2 User Authentication

#### Multi-Factor Authentication (MFA)

**Factor 1: Biometric (Device-Level)**
```
Options:
├─ Fingerprint: Android BiometricAPI / iOS LocalAuthentication
├─ Face recognition: iOS FaceID / Android BiometricAPI
├─ PIN backup: 6-digit minimum, not shared with server

Implementation:
├─ Biometric templates: Stored in Secure Enclave/TEE
├─ Comparison: Device-side only (never transmitted)
├─ Failure handling: 3-attempt limit, 5-minute cooldown
├─ Fallback: PIN for backup authentication
```

**Factor 2: Account Authentication (Server)**
```
Option A: OAuth 2.0 + PKCE (Recommended)
├─ Grant Type: Authorization Code Flow with PKCE
├─ PKCE: Code challenge 43-128 chars, SHA256
├─ Scope: Limited (no offline access by default)
├─ Consent: Explicit approval each login
└─ Token expiry: 15 minutes

Option B: Password-Based (with MFA)
├─ Hash Algorithm: Argon2id (not bcrypt/SHA)
├─ Parameters:
│  ├─ Memory: 64 MB
│  ├─ Time: 3 iterations
│  ├─ Parallelism: 4
│  └─ Output: 32 bytes
├─ Salt: 256-bit random salt per user
├─ Pepper: Server-side additional secret
└─ MFA required: TOTP or email confirmation
```

**Factor 3: Session Authentication**
```
JWT Token Structure:
{
  "header": {
    "alg": "RS256",
    "kid": "key_id_v2",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user_id_token",
    "exp": 1611234567,
    "iat": 1611234267,
    "scope": ["health:read", "profile:read"],
    "device_id": "device_fingerprint",
    "device_trust": true,
    "auth_time": 1611234267,
    "acr": "urn:mace:incommon:iap:silver"
  },
  "signature": "HMAC_SHA256(header + payload + secret)"
}

Token Validation:
├─ Signature: Verify with public key (RS256)
├─ Expiration: Check exp claim (5 minute buffer)
├─ Scope: Validate against request permissions
├─ Device: Verify device hasn't changed
└─ Revocation: Check token blacklist (Redis cache)
```

---

### 2.3 Role-Based Access Control (RBAC)

```yaml
Roles:
  user:
    permissions:
      - health:read:own
      - health:write:own
      - profile:read:own
      - profile:write:own
      - consent:read:own
      - consent:write:own
      - data:export:own
      - data:delete:own
    
  moderator:
    permissions:
      - [all user permissions]
      - user:report:read
      - user:suspend:write
      - support:ticket:write
    
  data_analyst:
    permissions:
      - health:read:anonymized
      - analytics:read
      - research:read
      - data:aggregate:read
    
  system_admin:
    permissions:
      - "*" (all permissions)
      - requires: MFA + approval
    
  dpo:
    permissions:
      - compliance:audit
      - breach:investigate
      - user:rights:fulfill
      - policy:review:write
    
Resource Permissions:
  health_data:
    read: [owner, dpo, authorized_healthcare_provider]
    write: [owner]
    delete: [owner, dpo]
    export: [owner]

  audit_logs:
    read: [security_team, dpo]
    write: [system]
    delete: [nobody - immutable]

  consent_records:
    read: [owner, dpo, compliance]
    write: [system]
    delete: [nobody - immutable]
```

---

## 3. ACCESS CONTROL SPECIFICATIONS

### 3.1 Principle of Least Privilege

```
Database User Permissions:
├─ app_user: SELECT on health_data (limited columns)
├─ app_batch: SELECT, INSERT on measurements_staging
├─ analytics_user: SELECT on anonymized_views (read-only)
├─ backup_user: SELECT on all tables (backups only)
├─ admin_user: ALL (only for emergency access)
│  └─ Requires: Approval + MFA + Time-limited token
└─ No user has: DROP, ALTER, TRUNCATE privileges

Column-Level Security:
├─ Sensitive columns: Encrypted end-to-end
├─ Audit columns: Cannot be modified manually
├─ Foreign keys: Restricted to authorized references
└─ Masking: Production data masked for development

Row-Level Security (PostgreSQL RLS):
CREATE POLICY user_own_data ON health_measurements
USING (user_id_token = current_user_id());

CREATE POLICY dpo_audit_access ON health_measurements
USING (current_user_role() = 'dpo' 
       AND audit_reason IS NOT NULL);
```

### 3.2 Network Segmentation

```
Network Architecture:
┌─────────────────────────────────────────────────┐
│         PUBLIC INTERNET                         │
└────────────────────┬────────────────────────────┘
                     │
            ┌────────▼────────┐
            │  WAF / DDoS      │
            │  Protection     │
            │  (CloudFlare)   │
            └────────┬────────┘
                     │
            ┌────────▼────────────────────┐
            │  API Gateway                 │
            │  - Rate limiting             │
            │  - Authentication            │
            │  - Request validation        │
            └────────┬─────────────────────┘
                     │
    ┌────────────────┴────────────────┐
    │                                 │
┌───▼────────┐         ┌─────────────▼──┐
│  Public    │         │  Private       │
│  Services  │         │  Services      │
│  - Auth    │         │  - Analytics   │
│  - Profile │         │  - Processing  │
└───┬────────┘         └─────────┬──────┘
    │                           │
    └───────────┬───────────────┘
                │
        ┌───────▼────────┐
        │  Data Layer    │
        │  - Encrypted   │
        │  - Access logs │
        │  - Backups     │
        └────────────────┘
```

---

## 4. DATA PROTECTION MEASURES

### 4.1 Pseudonymization

```
User Identification Method:
├─ Real user_id: Not stored with health data
├─ Pseudonym: Random UUID v4 (unique per user)
├─ Mapping: Stored in separate, heavily-restricted table
├─ Cross-reference: Not stored in health database
└─ Linking: Requires authorization + audit logging

Implementation:
CREATE TABLE user_id_mapping (
    user_id_token UUID PRIMARY KEY,
    real_user_id UUID (encrypted),
    created_date TIMESTAMP,
    access_log_id INT,  -- Link to audit log
    created_by VARCHAR(64),
    CONSTRAINT restrict_access GRANT SELECT TO app_user
);

SELECT health_measurements.*
FROM health_measurements
WHERE user_id_token = 'a1b2c3d4-e5f6-47c8-b8e9-f0a1b2c3d4e5'
-- Result: No access to real user identity
```

### 4.2 Anonymization (for Analytics)

```
Anonymization Process (k-anonymity ≥ 5):

Step 1: Aggregate Data
├─ Combine 5+ users' data
├─ Daily/weekly aggregates
└─ Remove granular timestamps

Step 2: Suppress Outliers
├─ Remove extreme values (>3 standard deviations)
├─ Cap maximum/minimum values
└─ Replace with aggregate statistics

Step 3: Generalize Attributes
├─ Age: Groups of 5-year ranges (not exact age)
├─ Location: City-level (not exact coordinates)
├─ Activity: 1-hour intervals (not exact timestamps)
└─ Heart rate: 10 BPM ranges

Step 4: Remove Quasi-Identifiers
├─ Device ID not included
├─ Exact timestamps removed
├─ Uncommon attribute combinations removed
└─ Highly specific data patterns masked

Verification:
├─ k-anonymity check: k ≥ 5 verified
├─ l-diversity: Sensitive attributes diverse
├─ t-closeness: Fair representation
└─ Manual review: Privacy team approval before release
```

### 4.3 Data Minimization

```
Collection Minimization:
├─ GPS collection: Disabled by default
├─ Frequency: 5-minute minimum interval (not every minute)
├─ Duration: Activity sessions only (24/7 disabled)
├─ Precision: Rounded to nearest 100m (not exact coordinates)
└─ User control: Can further restrict in settings

Storage Minimization:
├─ Detail retention: 30 days for GPS, 90 days for HR
├─ Aggregated retention: 1-3 years (summarized only)
├─ After retention: Automatic cryptographic deletion
└─ User control: Can set stricter limits

Processing Minimization:
├─ Client-side processing: Preferred when possible
├─ Server processing: Only essential calculations
├─ Data access: Limited to necessary permissions
└─ Sharing: Explicitly controlled via consent
```

---

## 5. AUDIT & LOGGING

### 5.1 Audit Trail Requirements

```
Immutable Audit Log Table:
CREATE TABLE audit_logs (
    log_id SERIAL PRIMARY KEY,
    timestamp_utc TIMESTAMP NOT NULL,
    actor_id VARCHAR(64) NOT NULL,  -- Who performed action
    actor_role VARCHAR(32) NOT NULL,  -- admin, dpo, system
    action VARCHAR(64) NOT NULL,  -- read, write, delete, export
    resource_type VARCHAR(32),  -- health_data, user_profile
    resource_id VARCHAR(128),  -- Pseudonym or data ID
    data_category VARCHAR(64),  -- heart_rate, gps, etc.
    result VARCHAR(16),  -- success, failure, denied
    reason TEXT,  -- Why action was taken/denied
    ip_address INET,  -- Source IP
    user_agent TEXT,  -- Device/app info
    consent_basis VARCHAR(64),  -- Legal basis for action
    CONSTRAINT immutable_log AS (can_delete = FALSE)
) PARTITION BY RANGE (YEAR(timestamp_utc));

-- Application-level append-only enforcement
-- Cannot UPDATE or DELETE existing logs
-- TRUNCATE disabled
-- Backups immutable (no restore point-in-time)
```

### 5.2 Logging Best Practices

```
DO Log:
├─ Data access (read operations)
├─ Data modifications (create, update, delete)
├─ Authorization decisions (granted/denied)
├─ Authentication events (login, logout, MFA)
├─ Privilege escalations
├─ Configuration changes
├─ Encryption key operations
├─ Data export/sharing actions
└─ Administrative actions

DON'T Log:
├─ Passwords or secrets (even hashed)
├─ Encryption keys
├─ Biometric template data
├─ Payment information
├─ Authentication tokens (only hash)
└─ Sensitive personal data (log reference only)

Log Retention:
├─ All logs: 2 years minimum
├─ Audit logs: 7 years (legal hold)
├─ Security incident logs: 3 years
└─ Deletion: Automated after retention period
```

---

## 6. INCIDENT RESPONSE

### 6.1 Breach Detection

```
Detection Mechanisms:
├─ Intrusion Detection System (IDS)
│  ├─ Network anomalies
│  ├─ Unauthorized access patterns
│  └─ DDoS attacks
├─ File Integrity Monitoring (FIM)
│  ├─ Unauthorized code changes
│  ├─ Configuration modifications
│  └─ Privilege escalation attempts
├─ Database Activity Monitoring (DAM)
│  ├─ Unusual queries
│  ├─ Bulk data exports
│  ├─ Unauthorized account access
│  └─ Encryption key access
├─ User Behavior Analytics (UBA)
│  ├─ Access pattern anomalies
│  ├─ Off-hours access
│  └─ Geographic impossibilities
└─ SIEM (Security Information & Event Management)
   └─ Correlates all security events
```

### 6.2 Incident Response Procedures

```
Timeline:
├─ T+0 min: Breach detected → Alert Security Team
├─ T+5 min: Initial assessment
├─ T+15 min: Incident Commander declared
├─ T+30 min: Technical investigation begins
├─ T+2 hours: Containment decision made
├─ T+4 hours: Forensic collection begins
├─ T+24 hours: CISO notification
├─ T+48 hours: DPA notification (if breach confirmed)
├─ T+72 hours: User notification (if required)
└─ T+14 days: Post-mortem review

Classification:
Level 1 (Critical):
├─ Unencrypted health data exposed
├─ Large-scale unauthorized access (1000+ users)
├─ System compromise (root/admin access)
└─ Ransom/extortion demand

Level 2 (High):
├─ Encrypted data breached (needs key to access)
├─ Moderate-scale unauthorized access (100-999 users)
├─ API compromise (limited scope)
└─ DDoS attack ongoing

Level 3 (Medium):
├─ Limited unauthorized access (<100 users)
├─ Single user account compromise
├─ Temporary service degradation
└─ Failed attack attempt

Level 4 (Low):
├─ Scanning/probing detected
├─ Suspicious log activity (likely false positive)
├─ Policy violation (no data exposed)
└─ Physical security incident
```

---

## 7. SECURITY TESTING

### 7.1 Penetration Testing Schedule

```
Frequency:
├─ External penetration test: Quarterly (every 3 months)
├─ Internal penetration test: Semi-annually (every 6 months)
├─ Red team exercise: Annually
└─ Bug bounty program: Continuous

Scope:
├─ Web application (OWASP Top 10)
├─ Mobile applications (iOS, Android)
├─ API security (endpoint security)
├─ Infrastructure (network, servers, storage)
├─ Wireless security (Bluetooth, WiFi)
├─ Physical security (facility access)
└─ Social engineering (phishing, pretexting)

Pass Criteria:
├─ No Critical findings
├─ No High findings with easy exploitation
├─ All High findings have remediation plan <30 days
├─ All Medium findings have remediation plan <60 days
└─ All Low findings tracked for future fixes

Reporting:
├─ Findings: Detailed with CVE mapping
├─ Risk rating: CVSS v3.1 scoring
├─ Remediation: Timeline and priority
├─ Evidence: Screenshots/proof of concept
└─ Retesting: Verification after fixes
```

### 7.2 Vulnerability Management

```
Vulnerability Sources:
├─ Dependency scanning (npm, pip, Maven, etc.)
├─ Container scanning (Docker images)
├─ Code scanning (SAST - static analysis)
├─ Dynamic scanning (DAST - runtime testing)
├─ Configuration scanning (misconfigurations)
├─ Supply chain vulnerability (3rd party components)
└─ Public vulnerability databases (NVD)

CVSS Score Action Items:
├─ CVSS 9.0-10.0: Remediate within 24 hours
├─ CVSS 7.0-8.9: Remediate within 7 days
├─ CVSS 4.0-6.9: Remediate within 30 days
├─ CVSS 0.1-3.9: Plan remediation within 90 days
└─ CVSS 0.0: Monitor for updates

Patching:
├─ Security patches: Applied within 30 days
├─ Critical patches: Applied within 48 hours
├─ Emergency patches: Applied immediately
└─ Compatibility testing: Before production deployment
```

---

## 8. COMPLIANCE & CERTIFICATION

### 8.1 Security Standards

```
Target Certifications:
├─ ISO 27001:2022 (Information Security Management)
├─ SOC 2 Type II (Security, Availability, Confidentiality)
├─ HIPAA Compliance (Privacy & Security Rule)
├─ NIS Directive (Network & Information Security - EU)
└─ Privacy Shield / Standard Contractual Clauses (data transfer)

Audit Schedule:
├─ ISO 27001: Annual surveillance audit
├─ SOC 2: Annual Type II audit (12-month observation)
├─ Internal audit: Semi-annually
├─ Third-party audit: Annually (minimum)
└─ Self-assessment: Quarterly
```

---

**Technical Controls Document** | *Version 1.0*  
**Last Updated:** March 27, 2026  
**Next Review:** June 27, 2026
