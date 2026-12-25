# Privacidade

O Quotimeter roda só no seu computador. Não tem servidor próprio, anúncios, telemetria nem coleta de dados.

## O que ele lê

- **Claude:** o login do Claude Code (`~/.claude/.credentials.json`).
- **Codex:** o login do Codex (`~/.codex/auth.json`) e, quando você abre o histórico do Codex, os arquivos de sessão, só para somar os tokens.
- **Grok Bot:** o login guardado pelo aplicativo Grok Bot, que é descriptografado na memória com a proteção do seu próprio usuário do Windows.

Logins e tokens nunca são gravados em outro lugar nem escritos em registros. Cada um só é enviado ao serviço a que pertence.

## Com quem ele se comunica

| Endereço | Para quê |
|---|---|
| `api.anthropic.com` | cota, perfil e saldo do Claude |
| `chatgpt.com` | cota e resets do Codex |
| `auth.openai.com` | renovar o login vencido do Codex |
| `api2.cursor.sh` | cota do Grok Bot |
| `support.claude.com` e `learn.chatgpt.com` | páginas públicas de promoções e novidades, sem nenhum dado da conta |

São endereços não oficiais, que podem mudar sem aviso. Um serviço desligado na engrenagem deixa de ter a cota consultada.

## O que ele muda

- **Login do Codex:** quando vence, é renovado e gravado de volta no `auth.json`, como o próprio Codex faz.
- **Login do Claude:** quando vence, o programa executa `claude update`, que renova o login. Isso pode instalar uma versão mais nova do Claude Code.
- **Reset do Codex (experimental):** só é gasto depois de um clique seu no painel.

## O que ele guarda no seu computador

- Preferências, histórico de percentuais e totais de tokens (só números), em `%LOCALAPPDATA%\UsageMonitorForAI`, `%LOCALAPPDATA%\CodexUsage` e `%LOCALAPPDATA%\UsageMonitorForClaude`. Essas pastas ficam depois de desinstalar; pode apagá-las se quiser.
- Uma tarefa agendada para abrir com o Windows, se você deixar essa opção marcada, e o nome e o ícone usados nos avisos, no registro do seu usuário.

## Contato

[Abra uma issue](https://github.com/LightWolfMan/quotimeter-releases/issues). Não cole tokens nem arquivos de login.
