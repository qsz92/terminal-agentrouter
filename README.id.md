🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

# terminal-agentrouter

Semua perintah dan tautan dari video tentang AgentRouter — saldo gratis $175 untuk Opus 5, GPT-5.6 Sol, dan model lainnya.

## Mulai cepat

1. Pendaftaran: https://agentrouter.org/register?aff=iNtp ($175 alih-alih $125)
2. Akun GitHub berusia lebih dari satu tahun (jika belum punya — https://dark.shopping/products/view/old-accounts-github-1-year-akkaunty-githubcom-otlega-ot-1-goda)
3. Unduh OpenCode: https://opencode.ai/download
4. Buat kunci API di dasbor (API Token → Create → Unlimited quota)
5. Jalankan SATU perintah (di bawah) — masukkan kunci Anda sendiri

## macOS (Terminal)

```bash
mkdir -p ~/.config/opencode && cat > ~/.config/opencode/opencode.json << 'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "agentrouter": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "AgentRouter",
      "options": {
        "baseURL": "https://agentrouter.org/v1",
        "apiKey": "MASUKKAN_KUNCI_ANDA"
      },
      "models": {
        "claude-opus-4-6": { "name": "Claude Opus 4.6" },
        "gpt-5.6-sol": { "name": "GPT-5.6 SOL" },
        "deepseek-v4-flash": { "name": "DeepSeek V4 Flash" }
      }
    }
  }
}
EOF
```

## Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.config\opencode" | Out-Null
@"
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "agentrouter": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "AgentRouter",
      "options": {
        "baseURL": "https://agentrouter.org/v1",
        "apiKey": "MASUKKAN_KUNCI_ANDA"
      },
      "models": {
        "claude-opus-4-6": { "name": "Claude Opus 4.6" },
        "gpt-5.6-sol": { "name": "GPT-5.6 SOL" },
        "deepseek-v4-flash": { "name": "DeepSeek V4 Flash" }
      }
    }
  }
}
"@ | Set-Content -Path "$HOME\.config\opencode\opencode.json" -Encoding UTF8
```

Setelah menjalankan perintah, mulai ulang OpenCode sepenuhnya — bagian **AgentRouter** akan muncul di daftar dropdown model.

## Tautan berguna

- AgentRouter (ref, $175): https://agentrouter.org/register?aff=iNtp
- AgentRouter (biasa): https://agentrouter.org
- Akun GitHub (1+ tahun): https://dark.shopping/products/view/old-accounts-github-1-year-akkaunty-githubcom-otlega-ot-1-goda
- OpenCode Desktop: https://opencode.ai/download
- Hermes Agent: https://hermes-agent.nousresearch.com
- Flow VPN: https://t.me/floweb_bot (situs: https://floweb.club), kode promo QSZ = 50%
- Antarctic Wallet: https://t.me/antarctic_wallet_bot/app?startapp=ref_ba0fa13bee
- Berita AI: https://t.me/neurokassa
- Vibecoding untuk pemula: https://neurokassa.com/vibecoding

## Cara kerja referral

Untuk setiap pengguna yang diundang, Anda mendapat $150 dan yang diundang mendapat $50. Tidak ada batasan jumlah referral.
