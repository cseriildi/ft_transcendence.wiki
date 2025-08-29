# Secrets and Cert Management

## Golden Rules
1. **No secrets in client builds.** Anything the browser can read is public.
2. Private config lives in `.env` (ignored). Only commit `.env.example` with placeholders.
3. Frontend public config should come from a **runtime JSON** (public by definition), not from `.env` directly.

---

## Environment files
- `.env.example` – committed; documents all variables with safe defaults/placeholders.
- `.env` – ignored; your personal local secrets and settings.
- `.certs/` – ignored; self-signed dev certs are generated here.
- `ops/openssl/dev.cnf` – committed; template for OpenSSL certs with SANs.
- `scripts/certs.sh` – cert generator.

---

## Generate dev certificates (one-time)

### default CN = localhost.localdomain
```bash
./scripts/certs.sh
```

### custom CN
```bash
CN=app.local ./scripts/certs.sh
```

### force re-generate
```bash
FORCE=true CN=app.local ./scripts/certs.sh
```

## Add the certs to trusted certificates locally

### Ubuntu/Debian
```bash
sudo cp .certs/rootCA.pem /usr/local/share/ca-certificates/ft_transcendence.crt
sudo update-ca-certificates
```

### MacOS
```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain .certs/rootCA.pem
```

### Windows
Import .certs\rootCA.pem into “Trusted Root Certification Authorities”.



