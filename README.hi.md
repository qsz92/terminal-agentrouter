🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

# terminal-agentrouter

AgentRouter के बारे में वीडियो से सभी कमांड और लिंक — Opus 5, GPT-5.6 Sol और अन्य मॉडलों के लिए $175 का मुफ़्त बैलेंस।

## त्वरित शुरुआत

1. पंजीकरण: https://agentrouter.org/register?aff=iNtp ($125 के बजाय $175)
2. एक वर्ष से पुराना GitHub खाता (यदि नहीं है — https://dark.shopping/products/view/old-accounts-github-1-year-akkaunty-githubcom-otlega-ot-1-goda)
3. OpenCode डाउनलोड करें: https://opencode.ai/download
4. डैशबोर्ड में API कुंजी बनाएं (API Token → Create → Unlimited quota)
5. नीचे दिया गया एक (ही) कमांड चलाएं — अपनी कुंजी डालें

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
        "apiKey": "अपनी_कुंजी_डालें"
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
        "apiKey": "अपनी_कुंजी_डालें"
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

कमांड के बाद OpenCode को पूरी तरह से पुनः आरंभ करें — मॉडलों की ड्रॉपडाउन सूची में **AgentRouter** अनुभाग दिखाई देगा।

## उपयोगी लिंक

- AgentRouter (रेफ़, $175): https://agentrouter.org/register?aff=iNtp
- AgentRouter (सामान्य): https://agentrouter.org
- GitHub खाते (1+ वर्ष): https://dark.shopping/products/view/old-accounts-github-1-year-akkaunty-githubcom-otlega-ot-1-goda
- OpenCode Desktop: https://opencode.ai/download
- Hermes Agent: https://hermes-agent.nousresearch.com
- Flow VPN: https://t.me/floweb_bot (साइट: https://floweb.club), प्रोमो कोड QSZ = 50%
- Antarctic Wallet: https://t.me/antarctic_wallet_bot/app?startapp=ref_ba0fa13bee
- AI समाचार: https://t.me/neurokassa
- शुरुआती लोगों के लिए Vibecoding: https://neurokassa.com/vibecoding

## रेफ़रल कैसे काम करता है

प्रत्येक आमंत्रित उपयोगकर्ता के लिए आपको $150 और आमंत्रित को $50 मिलते हैं। रेफ़रल की संख्या की कोई सीमा नहीं है।
