🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

# terminal-agentrouter

Todos los comandos y enlaces del vídeo sobre AgentRouter: un saldo gratuito de $175 para Opus 5, GPT-5.6 Sol y otros modelos.

## Inicio rápido

1. Registro: https://agentrouter.org/register?aff=iNtp ($175 en lugar de $125)
2. Una cuenta de GitHub con más de un año de antigüedad (si no tienes una — https://dark.shopping/products/view/old-accounts-github-1-year-akkaunty-githubcom-otlega-ot-1-goda)
3. Descarga OpenCode: https://opencode.ai/download
4. Crea una clave API en tu panel (API Token → Create → Unlimited quota)
5. Ejecuta UN solo comando (abajo) — inserta tu propia clave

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
        "apiKey": "INSERTA_TU_CLAVE"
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
        "apiKey": "INSERTA_TU_CLAVE"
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

Después del comando, reinicia OpenCode por completo — en la lista desplegable de modelos aparecerá la sección **AgentRouter**.

## Enlaces útiles

- AgentRouter (ref, $175): https://agentrouter.org/register?aff=iNtp
- AgentRouter (normal): https://agentrouter.org
- Cuentas de GitHub (1+ año): https://dark.shopping/products/view/old-accounts-github-1-year-akkaunty-githubcom-otlega-ot-1-goda
- OpenCode Desktop: https://opencode.ai/download
- Hermes Agent: https://hermes-agent.nousresearch.com
- Flow VPN: https://t.me/floweb_bot (sitio: https://floweb.club), código promocional QSZ = 50%
- Antarctic Wallet: https://t.me/antarctic_wallet_bot/app?startapp=ref_ba0fa13bee
- Noticias de IA: https://t.me/neurokassa
- Vibecoding para principiantes: https://neurokassa.com/vibecoding

## Cómo funciona el referido

Por cada usuario invitado, recibes $150 y el invitado recibe $50. No hay límite en el número de referidos.
