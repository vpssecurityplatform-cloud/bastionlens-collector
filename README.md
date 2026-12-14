# BastionLens Collector — Signed Linux Releases

Official signed binary and package releases for the **BastionLens VPS Security Collector** (`bastionlens-collector` / `vps-audit`).

- **Read-only & Advisory-Only:** Audits host security posture over a trailing 24-hour window (`ssh_authentication`, `ufw_firewall`, `service_health`, `disk_storage`, `updates_reboot`). Never modifies host configurations or opens inbound ports.
- **Non-Root Execution:** Runs unprivileged under a dedicated `bastionlens` system account (`NoNewPrivileges=yes`, `ProtectSystem=strict`, read-only `CAP_DAC_READ_SEARCH`) with a local ECDSA P-384 mTLS client certificate whose private key never leaves your server.
- **Enrollment-Gated:** Installing a package creates the `bastionlens` service account and `bastionlens-collector.timer` in a **disabled** state. Collection does not start until an administrator explicitly enrolls the server and enables the timer.

---

## Cryptographic Verification (Trust Anchor)

Every release attaches `SHA256SUMS`, an ECDSA P-384 detached signature (`SHA256SUMS.sig`), and `bastionlens-release.pub`.

- **Pinned `bastionlens-release.pub` SHA-256:**
  ```text
  a60f55bad79454ecfdf036b9b213a0ad6ad1b681fcec2bec98826dd8accc6b0f
  ```

Always verify the public key fingerprint, detached signature, and artifact SHA-256 checksum **before** installing (never pipe unverified remote scripts into `sh` / `sudo bash`).

---

## Quick Install & Verify

### 1. Debian / Ubuntu (`.deb` — `amd64` & `arm64`)

```bash
VER="0.1.0"
ARCH="$(dpkg --print-architecture)"
PKG="bastionlens-collector_${VER}_${ARCH}.deb"
BASE="https://github.com/vpssecurityplatform-cloud/bastionlens-collector/releases/download/v${VER}"

tmpdir="$(mktemp -d)" && chmod 0755 "$tmpdir" && cd "$tmpdir"
curl -fsSLO "${BASE}/${PKG}" \
     -fsSLO "${BASE}/SHA256SUMS" \
     -fsSLO "${BASE}/SHA256SUMS.sig" \
     -fsSLO "${BASE}/bastionlens-release.pub"

echo "a60f55bad79454ecfdf036b9b213a0ad6ad1b681fcec2bec98826dd8accc6b0f  bastionlens-release.pub" | sha256sum -c -
openssl dgst -sha256 -verify bastionlens-release.pub -signature SHA256SUMS.sig SHA256SUMS
grep "  ${PKG}$" SHA256SUMS | sha256sum -c -

sudo apt-get install -y "./${PKG}"
cd - >/dev/null && rm -rf "$tmpdir"
```

### 2. RHEL / Rocky / AlmaLinux / CentOS / Fedora / openSUSE (`.rpm` — `x86_64` & `aarch64`)

```bash
VER="0.1.0"
case "$(uname -m)" in aarch64|arm64) ARCH="aarch64" ;; *) ARCH="x86_64" ;; esac
PKG="bastionlens-collector-${VER}-1.${ARCH}.rpm"
BASE="https://github.com/vpssecurityplatform-cloud/bastionlens-collector/releases/download/v${VER}"

tmpdir="$(mktemp -d)" && cd "$tmpdir"
curl -fsSLO "${BASE}/${PKG}" \
     -fsSLO "${BASE}/SHA256SUMS" \
     -fsSLO "${BASE}/SHA256SUMS.sig" \
     -fsSLO "${BASE}/bastionlens-release.pub"

echo "a60f55bad79454ecfdf036b9b213a0ad6ad1b681fcec2bec98826dd8accc6b0f  bastionlens-release.pub" | sha256sum -c -
openssl dgst -sha256 -verify bastionlens-release.pub -signature SHA256SUMS.sig SHA256SUMS
grep "  ${PKG}$" SHA256SUMS | sha256sum -c -

if command -v dnf >/dev/null 2>&1; then
  sudo dnf install -y "./${PKG}"
elif command -v zypper >/dev/null 2>&1; then
  sudo zypper --no-gpg-checks install -y "./${PKG}"
else
  sudo yum install -y "./${PKG}"
fi
cd - >/dev/null && rm -rf "$tmpdir"
```

### 3. Alpine / Generic Linux Tarball (`.tar.gz` + `install.sh`)

```bash
VER="0.1.0"
case "$(uname -m)" in aarch64|arm64) ARCH="arm64" ;; *) ARCH="amd64" ;; esac
PKG="bastionlens-collector-${VER}-linux-${ARCH}.tar.gz"
BASE="https://github.com/vpssecurityplatform-cloud/bastionlens-collector/releases/download/v${VER}"

tmpdir="$(mktemp -d)" && cd "$tmpdir"
dl() { command -v curl >/dev/null 2>&1 && curl -fsSLO "$1" || wget -q "$1"; }
for f in "${PKG}" SHA256SUMS SHA256SUMS.sig bastionlens-release.pub; do dl "${BASE}/$f"; done

echo "a60f55bad79454ecfdf036b9b213a0ad6ad1b681fcec2bec98826dd8accc6b0f  bastionlens-release.pub" | sha256sum -c -
openssl dgst -sha256 -verify bastionlens-release.pub -signature SHA256SUMS.sig SHA256SUMS
grep "  ${PKG}$" SHA256SUMS | sha256sum -c -

tar -xzf "${PKG}"
sudo "./bastionlens-collector-${VER}-linux-${ARCH}/install.sh" install
cd - >/dev/null && rm -rf "$tmpdir"
```
