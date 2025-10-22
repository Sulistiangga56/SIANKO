# BLUEPRINT — Membangun sistem anti-korupsi yang menggabungkan kriptografi, distributed ledger, dan bot WhatsApp

## Tujuan
Menerima laporan dan bukti, verifikasi minimum, pencatatan bukti yang immutably auditable, alur kasus (triage → investigasi → tindakan) dan dashboard monitoring.

## Komponen utama
- WhatsApp bot — front door (text, foto, video, lokasi).  
- Backend API — ingest, penyimpanan bukti, manajemen kasus, RBAC.  
- Database & object storage — PostgreSQL (metadata + RLS), S3-compatible (media).  
- Ledger anchoring — simpan hash bukti/rekaman ke ledger (permissioned / public anchoring).  
- Cryptography layer — hashing, digital signing, HSM / Vault.  
- Admin dashboard — manajemen kasus, akses granular, visualisasi.  
- Audit & monitoring — append-only logs, SIEM, alerting.  
- Pen-test & operasional keamanan — red team, hardening.

## Arsitektur tinggi (textual)
WhatsApp → Provider (Twilio/360dialog) → Backend ingest (FastAPI/NestJS) → Queue (RabbitMQ/Kafka) → Processor  
Proses: simpan metadata → upload media ke S3 → compute SHA-256 → simpan hash di DB → anchor ke ledger → simpan tx-id → append-only audit log.  
Monitoring: Prometheus + Grafana; Logs: ELK; Secrets: Vault/HSM; CI/CD: GitHub Actions / GitLab CI.

## Pilihan ledger (ringkas)
- Permissioned (Hyperledger/Corda): kontrol & throughput tinggi — perlu consortium.  
- Public anchoring (Merkle root → Ethereum/BSC): bukti publik — biaya transaksi.  
- Hybrid (direkomendasikan MVP): hashes di DB + Merkle root periodik → anchoring ke public chain.

## Kriptografi & kunci
- Hash: SHA-256 / SHA-3.  
- Signature: Ed25519 untuk server-signed tokens/logs.  
- Kunci privat: HSM atau HashiCorp Vault (transit/signing).  
- Opsional: threshold signatures / multi-sig bila perlu kontrol ganda.

## Alur pelaporan via WhatsApp (singkat)
1. Pengguna kirim ke nomor resmi → bot: 1=lapor, 2=cek status.  
2. Pilih 1 → kumpulkan kategori, lokasi opsional, deskripsi, upload media.  
3. Backend: upload file ke S3, hitung sha256, simpan record {case_id, reporter_token, timestamp, file_hash, s3_path}.  
4. Kirim acknowledgement + case_id.  
5. Setiap aksi dicatat di audit log append-only; entry di-include ke Merkle tree untuk anchoring periodik.

## Privasi & anonimitas
- Opsi anonim; minimalkan penyimpanan PII.  
- Verifikasi minimal menggunakan OTP via WhatsApp bila perlu.  
- Enkripsi data sensitif; retention sesuai regulasi.  
- Akses bukti dengan RBAC + signed audit trail.

## SDLC — fase & deliverables
- Discovery & Requirements  
- Spec & Architecture (ERD, OpenAPI, security spec)  
- MVP Implementation (WhatsApp ingest, DB, S3, hash anchoring)  
- Integration (admin UI, RBAC, audit dashboard)  
- Security Testing (pentest, code review)  
- Pilot & Feedback  
- Scale & Hardening (permissioned ledger bila perlu)  
- Operation & Maintenance (SOP, IR, patching)

## Tech stack rekomendasi
- Backend: FastAPI (Python) atau NestJS (Node.js)  
- DB: PostgreSQL (RLS + JSONB)  
- Object Storage: MinIO atau AWS S3  
- Queue: RabbitMQ atau Kafka  
- Blockchain: Hyperledger Fabric + optional anchoring ke Ethereum  
- Secrets: HashiCorp Vault / HSM  
- WhatsApp: WhatsApp Business API via provider (Twilio/360dialog)  
- Deployment: Docker + Kubernetes; CI/CD GitHub Actions  
- Monitoring: Prometheus + Grafana; Logs to ELK  
- Auth: OAuth2 / OIDC + RBAC

## Contoh skema (singkat)
```sql
CREATE TABLE reports (
    id uuid PRIMARY KEY,
    case_id text UNIQUE,
    reporter_id text,
    status text,
    category text,
    description text,
    created_at timestamptz,
    merkle_root text
);

CREATE TABLE evidences (
    id uuid PRIMARY KEY,
    report_id uuid REFERENCES reports(id),
    file_path text,
    file_hash text,
    uploader text,
    uploaded_at timestamptz
);

CREATE TABLE audit_log (
    id bigserial PRIMARY KEY,
    entity_type text,
    entity_id uuid,
    action text,
    actor text,
    timestamp timestamptz,
    signature text
);
```

## Contoh endpoint (REST)
- POST /webhook/whatsapp — ingest incoming message (webhook)  
- POST /api/reports — create report (internal)  
- GET /api/reports/{id} — view report metadata (RBAC)  
- POST /api/reports/{id}/evidence — upload evidence  
- POST /api/anchor — generate Merkle root & anchor to chain  
- GET /api/audit/{id} — fetch signed audit entries

## Contoh template pesan WhatsApp
- Acknowledgement: "Terima kasih — laporan Anda sudah diterima. Nomor kasus: CASE-2025-XXXXX."  
- Request more: "Mohon lampirkan foto/scan bukti (maks 10MB). Jika anonim, ketik ANON sebelum mengirim."

## Threat model & mitigasi singkat
- Server compromise → offsite backups, append-only audit, anchoring.  
- Insider misuse → RBAC, dual control, alerting.  
- De-anonymization → minimize PII, ephemeral tokens, enkripsi kontak.  
- DDoS webhook → rate-limiting, WAF, API gateway.

## Operasional & Legal
- Koordinasi kebijakan retention, whistleblower protection, ketentuan publikasi bukti.  
- SOP chain-of-custody untuk bukti yang digunakan di proses penegakan hukum.

## Pengujian & audit
- Lakukan network scanning, fuzzing, privilege escalation, container escape tests.  
- Siklus pentest: dev → staging → production.

## Indikator keberhasilan (metrics)
- Jumlah laporan valid per periode  
- Time-to-triage  
- % kasus dengan bukti tervalidasi (hash match)  
- Jumlah percobaan akses tidak sah  
- Alert tamper pada audit log

## Prioritas MVP (bisa dibangun hari ini)
1. Webhook WhatsApp → backend yang menerima pesan & upload file ke S3.  
2. Compute & store file hash; return case_id ke pelapor.  
3. Simpan audit log lokal & buat Merkle root harian → anchor ke public testnet.  
4. Simple admin UI untuk list reports & download evidence (RBAC).

## Contoh kecil (pseudo code)
```python
from fastapi import FastAPI
import hashlib, uuid

app = FastAPI()

@app.post("/webhook/whatsapp")
async def webhook(payload: dict):
        case_id = "CASE-" + uuid.uuid4().hex[:8]
        # simpan media ke S3 -> path
        # compute sha256 -> file_hash
        # insert record ke DB
        return {"status":"accepted", "case_id": case_id}
```

## Risiko, trade-offs & rekomendasi strategis
- Jangan publikkan data sensitif di blockchain — cukup hashes / merkle roots.  
- Mulai kecil (WhatsApp + hash anchoring) → buktikan konsep → perluas ke permissioned ledger bila ada mitra.  
- Governance: tentukan siapa yang dapat menandatangani anchoring & siapa yang mengatur recovery keys.
-+-+-+-+
