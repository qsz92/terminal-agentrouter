🌐 🇷🇺 [Русский](README.md) | 🇬🇧 [English](README.en.md) | 🇪🇸 [Español](README.es.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇮🇩 [Bahasa Indonesia](README.id.md) | 🇮🇳 [हिन्दी](README.hi.md)

# terminal-agentrouter

Все команды и ссылки из видео про AgentRouter — бесплатный баланс $175 на Opus 5, GPT-5.6 Sol и другие модели.

## Быстрый старт

1. Регистрация: https://agentrouter.org/register?aff=iNtp ($175 вместо $125)
2. GitHub аккаунт старше года (если нет — https://dark.shopping/products/view/old-accounts-github-1-year-akkaunty-githubcom-otlega-ot-1-goda)
3. Скачиваем OpenCode: https://opencode.ai/download
4. Создаём API ключ в личном кабинете (API Token → Create → Unlimited quota)
5. Запускаем ОДНУ команду (ниже) — подставляем свой ключ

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
        "apiKey": "ВСТАВЬ_СВОЙ_КЛЮЧ"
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
        "apiKey": "ВСТАВЬ_СВОЙ_КЛЮЧ"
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

После команды перезапусти OpenCode полностью — в выпадающем списке моделей появится раздел **AgentRouter**.

## Полезные ссылки

- AgentRouter (реф, $175): https://agentrouter.org/register?aff=iNtp
- AgentRouter (обычная): https://agentrouter.org
- GitHub аккаунты (1+ год): https://dark.shopping/products/view/old-accounts-github-1-year-akkaunty-githubcom-otlega-ot-1-goda
- OpenCode Desktop: https://opencode.ai/download
- Hermes Agent: https://hermes-agent.nousresearch.com
- Flow VPN: https://t.me/floweb_bot (сайт: https://floweb.club), промокод QSZ = 50%
- Antarctic Wallet: https://t.me/antarctic_wallet_bot/app?startapp=ref_ba0fa13bee
- Новости ИИ: https://t.me/neurokassa
- Вайбкодинг для новичков: https://neurokassa.com/vibecoding

## Как работает рефералка

За каждого приглашённого дают $150 вам и $50 приглашённому. Ограничений по количеству рефералов нет.
