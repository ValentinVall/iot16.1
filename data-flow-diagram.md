# Data Flow Diagram - HealthTrack Pro System

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    HEALTHTRACK PRO WEARABLE SYSTEM                          │
│                        Data Flow Architecture                               │
└─────────────────────────────────────────────────────────────────────────────┘

                              ┌──────────────┐
                              │   WEARABLE   │
                              │    DEVICE    │
                              │ (HealthTrack │
                              │     Pro)     │
                              └──────┬───────┘
                                     │
                                     │ Bluetooth 5.1
                                     │ (Encrypted)
                                     ▼
                        ┌────────────────────────┐
                        │   MOBILE APPLICATION   │
                        │  (iOS/Android App)     │
                        │  - Local processing    │
                        │  - Encryption engine   │
                        │  - User interface      │
                        └────────┬───────────────┘
                                 │
                                 │ HTTPS/TLS 1.3
                                 │ + End-to-End Encryption
                                 │ (Certificate Pinning)
                                 ▼
                    ┌────────────────────────────┐
                    │  HEALTHTRACK CLOUD         │
                    │  PLATFORM                  │
                    │  ┌──────────────────────┐  │
                    │  │ API Gateway          │  │
                    │  │ (OAuth 2.0 + PKCE)   │  │
                    │  └──────┬───────────────┘  │
                    │         │                  │
          ┌─────────┼─────────┼─────────┬────────┤
          │         │         │         │        │
          ▼         ▼         ▼         ▼        ▼
       ┌────┐   ┌────┐   ┌────┐   ┌────┐   ┌───────┐
       │User│   │Data│   │Auth│   │Log │   │Archive│
       │Mgmt│   │Base│   │Svc │   │Base│   │Storage│
       └────┘   └────┘   └────┘   └────┘   └───────┘
          │         │         │         │        │
          └─────────┼─────────┼─────────┴────────┘
                    │         │
                    │(AES-256 Encryption at Rest)
                    │         │
          ┌─────────┼─────────┼─────────┐
          │         │         │         │
          ▼         ▼         ▼         ▼
      ┌─────┐  ┌─────┐  ┌─────┐  ┌─────────┐
      │  HR │  │Activ│  │Sleep│  │Geoloc   │
      │Data │  │ity  │  │Data │  │ation    │
      └─────┘  └─────┘  └─────┘  └─────────┘
          │         │         │         │
          └─────────┼─────────┼─────────┘
                    │
              TLS 1.3 (Anonymized)
                    │
          ┌─────────┼─────────┐
          │         │         │
          ▼         ▼         ▼
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │Analytics │ │Research  │ │Fitness   │
    │Platform  │ │Partners  │ │Partner   │
    │          │ │          │ │          │
    │(Fitbit)  │ │(Uni Auth)│ │(Strava)  │
    └──────────┘ └──────────┘ └──────────┘
```

---

## Detailed Data Flows

### 1. SENSOR DATA COLLECTION (Device Level)

```
┌─────────────────────────────────────────────────────┐
│         WEARABLE DEVICE - SENSOR LAYER              │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌──────────────┐  ┌──────────────┐                │
│  │  HR Sensor   │  │  Motion      │                │
│  │  (Optical)   │  │  Sensors     │                │
│  │  6-8 LEDs    │  │  (Accel/Gyro)│                │
│  └──────┬───────┘  └──────┬───────┘                │
│         │                 │                        │
│         └────────┬────────┘                        │
│                  │                                 │
│                  ▼                                 │
│          ┌──────────────┐                         │
│          │ Local Buffer │                         │
│          │ (encrypted)  │                         │
│          └──────┬───────┘                         │
│                 │                                 │
│     ┌───────────┼───────────┐                     │
│     │           │           │                     │
│     ▼           ▼           ▼                     │
│  ┌──────┐   ┌──────┐   ┌──────┐                  │
│  │ HR   │   │Steps │   │Sleep │                  │
│  │Data  │   │Count │   │Stages│                  │
│  └──────┘   └──────┘   └──────┘                  │
│     │           │           │                     │
│     └───────────┼───────────┘                     │
│                 │                                 │
│          AES-256 encryption                      │
│                 │                                 │
│                 ▼                                 │
│          ┌──────────────┐                        │
│          │ Device Cache │                        │
│          │ (7-day max)  │                        │
│          └──────────────┘                        │
│                                                  │
└─────────────────────────────────────────────────────┘

Data Collection Frequency:
- Heart Rate: Every 2-5 minutes
- Detection: Continuous during wear
- Sleep Detection: All night
- GPS (when enabled): Every 1-5 minutes during activity
```

### 2. DEVICE TO MOBILE APP SYNCHRONIZATION

```
┌─────────────────────────────────────────────────────┐
│      SYNCHRONIZATION FLOW (Encrypted)               │
├─────────────────────────────────────────────────────┤
│                                                     │
│  WEARABLE DEVICE                                   │
│  ┌─────────────────────┐                           │
│  │ Stored Health Data  │ (Encrypted)               │
│  │ ├─ HR Records       │                           │
│  │ ├─ Activity Logs    │                           │
│  │ ├─ Sleep Data       │                           │
│  │ └─ GPS Traces       │                           │
│  └──────────┬──────────┘                           │
│             │                                      │
│             │ Bluetooth 5.1                       │
│             │ +  Device Encryption                │
│             │ (every 5 minutes or                 │
│             │  when buffer reaches 30%)           │
│             │                                      │
│             ▼                                      │
│  MOBILE APPLICATION                               │
│  ┌─────────────────────────────────────────┐     │
│  │ 1. Receive encrypted data packet        │     │
│  │ 2. Verify device certificate            │     │
│  │ 3. Decrypt with device-specific key     │     │
│  │ 4. Validate data integrity (HMAC)       │     │
│  │ 5. Store locally (encrypted DB)         │     │
│  │ 6. Process for local insights           │     │
│  │ 7. Prepare for cloud sync               │     │
│  └──────────┬──────────────────────────────┘     │
│             │                                      │
│         USER CONTROL                              │
│         ┌───────────────┐                         │
│         │ Consent Check │                         │
│         │ - Upload ok?  │                         │
│         │ - WiFi only?  │                         │
│         │ - Share data? │                         │
│         └───────┬───────┘                         │
│                 │                                  │
│                 ▼ (if user approved)              │
│         ┌───────────────┐                         │
│         │  Prepare Sync │                         │
│         │  Batch (8-24h)│                         │
│         └───────┬───────┘                         │
│                 │                                  │
│              HTTPS/TLS 1.3                        │
│              + End-to-End Encryption              │
│                 │                                  │
│                 ▼                                  │
│         ┌───────────────┐                         │
│         │  Cloud Sync   │                         │
│         │  Encrypted    │                         │
│         └───────────────┘                         │
│                                                    │
└─────────────────────────────────────────────────────┘
```

### 3. CLOUD PLATFORM PROCESSING

```
┌──────────────────────────────────────────────────────┐
│      CLOUD PLATFORM - DATA PROCESSING LAYER         │
├──────────────────────────────────────────────────────┤
│                                                      │
│  HTTPS/TLS 1.3 Request (Encrypted)                 │
│  + OAuth 2.0 Token                                 │
│  + Device Signature                                │
│             │                                       │
│             ▼                                       │
│  ┌────────────────────────────────────────────┐   │
│  │  API GATEWAY                               │   │
│  │  ├─ Rate limiting (100 req/min/user)      │   │
│  │  ├─ Authentication verification (OAuth)   │   │
│  │  ├─ Signature validation                  │   │
│  │  ├─ Request logging                       │   │
│  │  └─ DDoS protection                       │   │
│  └──────────┬─────────────────────────────────┘   │
│             │                                       │
│    ┌────────┴────────┐                             │
│    │                 │                             │
│    ▼                 ▼                             │
│ ┌─────────┐      ┌──────────┐                     │
│ │  Input  │      │Validation│                     │
│ │Validation│     │  Service │                     │
│ │Service  │      │          │                     │
│ └────┬────┘      └────┬─────┘                     │
│      │                │                           │
│      └────────┬───────┘                           │
│               │                                    │
│               ▼                                    │
│    ┌────────────────────────┐                     │
│    │  Decryption Service    │                     │
│    │  (Server-side keys)    │                     │
│    └────────┬───────────────┘                     │
│             │                                      │
│             ▼                                      │
│    ┌────────────────────┐                         │
│    │ Data Normalization │                         │
│    │ & Transformation   │                         │
│    └────────┬───────────┘                         │
│             │                                      │
│       ┌─────┴─────┐                               │
│       │           │                               │
│       ▼           ▼                               │
│   ┌────────┐  ┌──────────┐                       │
│   │Persist │  │Analytics │                       │
│   │to DB   │  │Processing│                       │
│   │(Enc)   │  │Module    │                       │
│   └────────┘  └──────────┘                       │
│       │           │                               │
│       │           ├─ Aggregation                 │
│       │           ├─ Anomaly Detection           │
│       │           ├─ Insights Generation         │
│       │           └─ Caching                     │
│       │                                           │
│       └───────┬──────────┘                        │
│               │                                    │
│               ▼                                    │
│    ┌──────────────────────┐                      │
│    │ Re-encryption Service│                      │
│    │ (User key-derived)   │                      │
│    └──────────┬───────────┘                      │
│               │                                    │
│               ▼                                    │
│    ┌──────────────────────┐                      │
│    │ Store in Database    │                      │
│    │ (AES-256 at rest)    │                      │
│    └──────────────────────┘                      │
│                                                    │
└──────────────────────────────────────────────────────┘
```

### 4. DATA STORAGE ARCHITECTURE

```
┌─────────────────────────────────────────────────────┐
│         DATABASE LAYER (Encrypted Storage)          │
├─────────────────────────────────────────────────────┤
│                                                     │
│  AWS RDS with Encryption                           │
│  ┌───────────────────────────────────────────┐    │
│  │ USER DATABASE                             │    │
│  │  ├─ user_id (hashed)                      │    │
│  │  ├─ encrypted_password (bcrypt)           │    │
│  │  ├─ email (encrypted)                     │    │
│  │  ├─ consent_settings (encrypted)          │    │
│  │  └─ profile_data (encrypted)              │    │
│  └───────────────────────────────────────────┘    │
│                                                     │
│  ┌───────────────────────────────────────────┐    │
│  │ HEALTH DATA DATABASE                      │    │
│  │  ├─ measurements                          │    │
│  │  │  ├─ timestamp (UTC)                    │    │
│  │  │  ├─ user_id_token (pseudonym)          │    │
│  │  │  ├─ heart_rate (encrypted AES-256)     │    │
│  │  │  ├─ activity_data (encrypted)          │    │
│  │  │  ├─ sleep_metrics (encrypted)          │    │
│  │  │  └─ geolocation (encrypted + limited)  │    │
│  │  │                                        │    │
│  │  └─ retention_date (auto-delete marker)   │    │
│  │                                            │    │
│  │  ├─ inferences                            │    │
│  │  │  ├─ stress_level (inferred)            │    │
│  │  │  ├─ activity_type (inferred)           │    │
│  │  │  ├─ confidence_score                   │    │
│  │  │  └─ marked_as_inferred (for clarity)   │    │
│  │  │                                        │    │
│  │  └─ consent_status (per inference type)   │    │
│  └───────────────────────────────────────────┘    │
│                                                     │
│  ┌───────────────────────────────────────────┐    │
│  │ ACCESS LOG DATABASE                       │    │
│  │  ├─ timestamp                             │    │
│  │  ├─ user_id_token                         │    │
│  │  ├─ action (read/write/delete)            │    │
│  │  ├─ data_category                         │    │
│  │  ├─ requestor                             │    │
│  │  └─ purpose                               │    │
│  │                                            │    │
│  │  Immutable: Cannot be deleted/modified    │    │
│  └───────────────────────────────────────────┘    │
│                                                     │
│  ┌───────────────────────────────────────────┐    │
│  │ BACKUP STORAGE (S3)                       │    │
│  │  ├─ Daily encrypted snapshots             │    │
│  │  ├─ 30-day retention                      │    │
│  │  ├─ Separate key management               │    │
│  │  └─ Delete after retention period         │    │
│  └───────────────────────────────────────────┘    │
│                                                     │
│  Encryption Specifications:                       │
│  ├─ Algorithm: AES-256-GCM                        │
│  ├─ Key Derivation: PBKDF2 (100,000+ iterations) │
│  ├─ Key Storage: AWS KMS HSM                      │
│  ├─ Key Rotation: 90-day cycle                    │
│  └─ Integrity: HMAC-SHA256                        │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 5. DATA SHARING & EXPORT FLOWS

```
┌──────────────────────────────────────────────────────┐
│    AUTHORIZED DATA SHARING FLOWS                     │
├──────────────────────────────────────────────────────┤
│                                                      │
│  USER INITIATED ACTIONS                            │
│  ┌─────────────────────────────────────────────┐   │
│  │ 1. Download Personal Data                   │   │
│  │    (Mobile App Request)                     │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │    Compile all user data                   │   │
│  │    ├─ Profile information                  │   │
│  │    ├─ Health measurements                  │   │
│  │    ├─ Inferred data                        │   │
│  │    └─ Access logs                          │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │    Export as JSON.gz                       │   │
│  │    (Encrypted HTTPS)                       │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │    Downloaded to device                    │   │
│  └─────────────────────────────────────────────┘   │
│                                                      │
│  ┌─────────────────────────────────────────────┐   │
│  │ 2. Share with Healthcare Provider           │   │
│  │    (With explicit consent)                  │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │    Consent verification                    │   │
│  │    ├─ Specific provider selected            │   │
│  │    ├─ Data categories approved              │   │
│  │    ├─ Time period specified                 │   │
│  │    └─ Purpose documented                    │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │    Generate share token                    │   │
│  │    (time-limited, single-use)              │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │    Provider accesses data                  │   │
│  │    (via secure portal)                     │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │    Access logged & user notified           │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │    Share auto-revokes after period         │   │
│  └─────────────────────────────────────────────┘   │
│                                                      │
│  ┌─────────────────────────────────────────────┐   │
│  │ 3. Third-party Integration                  │   │
│  │    (Fitness App: Strava, Fitbit, etc)      │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │    OAuth 2.0 authorization flow            │   │
│  │    ├─ User grants specific permissions     │   │
│  │    ├─ Access token generated               │   │
│  │    ├─ Scope limited (only what needed)     │   │
│  │    └─ Consent recorded                     │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │    Third-party fetches via API             │   │
│  │    (encrypted connection)                  │   │
│  │            │                                │   │
│  │            ├─ Receives selected data only  │   │
│  │            ├─ Cannot see other users       │   │
│  │            ├─ Cannot re-share data         │   │
│  │            └─ Rate-limited                 │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │    User can revoke anytime                 │   │
│  └─────────────────────────────────────────────┘   │
│                                                      │
│  RESEARCH & ANALYTICS (Anonymized)                 │
│  ┌─────────────────────────────────────────────┐   │
│  │ 1. User opts into research program         │   │
│  │    ├─ Explicit consent                     │   │
│  │    ├─ Research ethics approval             │   │
│  │    └─ Data use agreement                   │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │ 2. Data anonymization process              │   │
│  │    ├─ Remove identifiers                   │   │
│  │    ├─ Apply k-anonymity (k≥5)             │   │
│  │    ├─ Aggregate to 1-week periods          │   │
│  │    └─ Suppress outliers                    │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │ 3. Share with research partner             │   │
│  │    ├─ Encrypted transfer                   │   │
│  │    ├─ Data use agreement                   │   │
│  │    ├─ No re-identification allowed         │   │
│  │    └─ Audit logging                        │   │
│  │            │                                │   │
│  │            ▼                                │   │
│  │ 4. User dashboard shows:                   │   │
│  │    ├─ Research projects involved in        │   │
│  │    ├─ Data sensitivity level               │   │
│  │    ├─ Research timeframe                   │   │
│  │    └─ How to withdraw                      │   │
│  └─────────────────────────────────────────────┘   │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### 6. DATA DELETION & RETENTION FLOWS

```
┌───────────────────────────────────────────────────┐
│   DATA RETENTION & DELETION LIFECYCLE              │
├───────────────────────────────────────────────────┤
│                                                   │
│  AUTOMATIC DELETION SCHEDULE                     │
│  ┌─────────────────────────────────────────┐    │
│  │ Data Type    │ Created   │ Auto-Delete  │    │
│  ├──────────────┼───────────┼──────────────┤    │
│  │GPS Detailed  │ Today     │ Day 30       │    │
│  │Activity HR   │ Today     │ Day 90       │    │
│  │Sleep Data    │ Tonight   │ Day 365      │    │
│  │Inferred Data │ Today     │ Day 90       │    │
│  │Location Heat │ Month ∑   │ Day 365      │    │
│  │Profile       │ Forever   │ Account ∆    │    │
│  │Audit Logs    │ Always    │ Day 730      │    │
│  └─────────────────────────────────────────┘    │
│                                                   │
│  USER INITIATED DELETION                        │
│  ┌─────────────────────────────────────────┐    │
│  │ User Request                            │    │
│  │ ├─ "Delete GPS history"                 │    │
│  │ ├─ "Clear last 7 days"                  │    │
│  │ ├─ "Right to erasure"                   │    │
│  │ └─ "Delete my account"                  │    │
│  │       │                                  │    │
│  │       ▼                                  │    │
│  │ Deletion Job:                           │    │
│  │ ├─ Mark records as "pending_delete"    │    │
│  │ ├─ 24-hour grace period                │    │
│  │ ├─ User can cancel                     │    │
│  │ ├─ Send confirmation email             │    │
│  │       │                                  │    │
│  │       ▼                                  │    │
│  │ Permanent Deletion:                    │    │
│  │ ├─ Remove from all databases           │    │
│  │ ├─ Cryptographic verification          │    │
│  │ ├─ Log deletion in audit trail         │    │
│  │ ├─ Remove from backups                 │    │
│  │ ├─ Notify user of completion           │    │
│  │ └─ Provide deletion certificate        │    │
│  └─────────────────────────────────────────┘    │
│                                                   │
│  BACKUP DELETION                                 │
│  ┌─────────────────────────────────────────┐    │
│  │ Daily backups retained for 30 days     │    │
│  │ Upon user deletion:                     │    │
│  │ ├─ Backups still contain data (30d)     │    │
│  │ ├─ Cannot be restored to user           │    │
│  │ ├─ Auto-delete with backup schedule    │    │
│  │ └─ After 30d: completely gone           │    │
│  │                                          │    │
│  │ Backup security:                         │    │
│  │ ├─ Separate encryption key              │    │
│  │ ├─ Different data center                │    │
│  │ ├─ Access logs required                 │    │
│  │ └─ Quarterly verification               │    │
│  └─────────────────────────────────────────┘    │
│                                                   │
│  BREACH SCENARIO DELETION                       │
│  ┌─────────────────────────────────────────┐    │
│  │ If breach detected:                     │    │
│  │ ├─ Immediate data access suspension    │    │
│  │ ├─ Affected users notified (72h)       │    │
│  │ ├─ Affected data flagged                │    │
│  │ ├─ User can request deletion            │    │
│  │ ├─ Optional: Auto-delete after 90d     │    │
│  │ └─ Legal hold for investigation        │    │
│  └─────────────────────────────────────────┘    │
│                                                   │
└───────────────────────────────────────────────────┘
```

---

## Security Controls per Data Flow

| Data Flow | From | To | Protection | Risk Mitigation |
|-----------|------|-----|-----------|-----------------|
| **Collection** | Sensors | Device Cache | Hardware security module | R1, R5, R6 |
| **Sync** | Device | Mobile App | Bluetooth 5.1 + encryption | R1, R2, R5 |
| **Upload** | Mobile App | Cloud | TLS 1.3 + E2E encryption | R2, R5 |
| **Storage** | Cloud API | Database | AES-256 at rest | R1, R2, R5 |
| **Processing** | Data | Analytics | Differential privacy | R3, R6 |
| **Sharing** | Cloud | Third-party | OAuth 2.0 + anonymization | R4 |
| **Access** | Database | User/Provider | Audit logging | R8, R9 |
| **Deletion** | Database | Purge | Cryptographic erasure | R7 |

---

## Data Minimization Points

| Stage | Original Collection | Minimized Approach | Benefit |
|-------|-------------------|-------------------|---------|
| **GPS Tracking** | Every 1-2 minutes | Every 5 min + geofencing | 75% less data, enables privacy zones |
| **Heart Rate** | All readings | Hourly aggregate + alerts only | Reduce storage by 60% |
| **Sleep Analysis** | Minute-level movement | 30-min stages + duration | 95% less detail data |
| **Location History** | Full path history | Heatmap aggregation only | Anonymized patterns |
| **Behavioral Inferences** | All inferred attributes | Consent-gated inferences | User control over profiling |

---

## Regulatory Compliance Grid

| GDPR Principle | Implementation | Evidence |
|---------------|----------------|----------|
| Lawfulness | Explicit consent per data category | Consent records in DB |
| Data Minimization | Only essential fields collected | Collection schema review |
| Storage Limitation | Auto-deletion per retention schedule | Deletion logs in audit trail |
| Integrity & Confidentiality | AES-256 encryption | Crypto audit reports |
| Accountability | Audit logs of all access | Immutable access logs |
| Transparency | Privacy portal + consents | User-facing dashboard |

---

**Created:** March 27, 2026  
**Last Updated:** March 27, 2026  
**Review Cycle:** Annually or upon system changes
