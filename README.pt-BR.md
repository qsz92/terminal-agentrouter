🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

# terminal-agentrouter

Todos os comandos e links do vídeo sobre o AgentRouter — saldo grátis de $175 para Opus 5, GPT-5.6 Sol e outros modelos.

## Início rápido

1. Cadastro: https://agentrouter.org/register?aff=iNtp ($175 em vez de $125)
2. Uma conta GitHub com mais de um ano (se não tiver uma — https://dark.shopping/products/view/old-accounts-github-1-year-akkaunty-githubcom-otlega-ot-1-goda)
3. Baixe o OpenCode: https://opencode.ai/download
4. Crie uma chave de API no painel (API Token → Create → Unlimited quota)
5. Execute UM único comando (abaixo) — insira sua própria chave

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
        "apiKey": "INSIRA_SUA_CHAVE"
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
        "apiKey": "INSIRA_SUA_CHAVE"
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

Depois do comando, reinicie o OpenCode completamente — a seção **AgentRouter** aparecerá na lista suspensa de modelos.

## Links úteis

- AgentRouter (ref, $175): https://agentrouter.org/register?aff=iNtp
- AgentRouter (normal): https://agentrouter.org
- Contas GitHub (1+ ano): https://dark.shopping/products/view/old-accounts-github-1-year-akkaunty-githubcom-otlega-ot-1-goda
- OpenCode Desktop: https://opencode.ai/download
- Hermes Agent: https://hermes-agent.nousresearch.com
- Flow VPN: https://t.me/floweb_bot (site: https://floweb.club), código promocional QSZ = 50%
- Antarctic Wallet: https://t.me/antarctic_wallet_bot/app?startapp=ref_ba0fa13bee
- Notícias de IA: https://t.me/neurokassa
- Vibecoding para iniciantes: https://neurokassa.com/vibecoding

## Como funciona a indicação

Para cada usuário indicado, você recebe $150 e o indicado recebe $50. Não há limite para o número de indicações.
