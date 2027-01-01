# Privacidade

[English](PRIVACY.en.md) · **Português (Brasil)**

O Quotimeter roda só no seu computador. Não tem servidor próprio, anúncios, telemetria nem coleta de dados.

## O que ele lê

- **Claude:** o login do Claude Code (`~/.claude/.credentials.json`).
- **Codex:** o login do Codex (`~/.codex/auth.json`) e, quando você abre o histórico do Codex, os arquivos de sessão, só para somar os tokens. Do Skydive, lê apenas os horários das ações, para estimar quanto tempo resta.
- **Grok Bot:** o login guardado pelo aplicativo Grok Bot, que é descriptografado na memória com a proteção do seu próprio usuário do sistema.

- **Muse (experimental, desligado até você entrar):** você faz login numa janela do próprio muse.ai, aberta no Edge, no Chrome ou no Chromium com um perfil separado, apagado em seguida. O programa não vê a senha nem lê o login do aplicativo Muse. Ele guarda só a sessão desse login, criptografada para o seu usuário do Windows; no Linux, ela fica no chaveiro do sistema (gnome-keyring). Essa sessão dá acesso à sua conta do Muse; o programa a usa apenas para consultar a cota. "Sair", na engrenagem, apaga a sessão deste computador.

Fora essa sessão do Muse, logins e tokens nunca são gravados em outro lugar. Nenhum é escrito em registros, e cada um só é enviado ao serviço a que pertence.

## Com quem ele se comunica

| Endereço | Para quê |
|---|---|
| `api.anthropic.com` | cota, perfil e saldo do Claude |
| `chatgpt.com` | cota e resets do Codex |
| `auth.openai.com` | renovar o login vencido do Codex |
| `api2.cursor.sh` | cota do Grok Bot |
| `muse.ai` | cota do Muse, só depois que você entra |
| `support.claude.com` e `learn.chatgpt.com` | páginas públicas de promoções e novidades, sem nenhum dado da conta |

São endereços não oficiais, que podem mudar sem aviso. Um serviço desligado na engrenagem deixa de ter a cota consultada.

Uma vez por dia, ou quando você clica em "Procurar atualização", ele também pergunta ao `github.com` qual é a última versão do Quotimeter, sem enviar nenhum dado seu (como em qualquer acesso, o GitHub vê o endereço IP). A atualização só é baixada se você clicar, e só é instalada se a assinatura conferir. Para desligar: engrenagem > "Avisar de versão nova".

## O que ele muda

- **Login do Codex:** quando vence, é renovado e gravado de volta no `auth.json`, como o próprio Codex faz.
- **Botão Entrar:** só quando você clica, abre o login oficial (`claude auth login`, `codex login` ou o aplicativo) e espera o arquivo de login mudar. O Quotimeter não vê a senha.
- **Login do Claude:** quando vence, o programa executa `claude update`, que renova o login. Isso pode instalar uma versão mais nova do Claude Code.
- **Reset do Codex:** só é gasto depois de um clique seu no painel.

## O que ele guarda no seu computador

- Preferências, histórico de percentuais e totais de tokens (só números), em `%LOCALAPPDATA%\UsageMonitorForAI`, `%LOCALAPPDATA%\CodexUsage` e `%LOCALAPPDATA%\UsageMonitorForClaude`. Essas pastas ficam depois de desinstalar; pode apagá-las se quiser. A sessão do Muse é a exceção: a desinstalação a apaga.
- Uma tarefa agendada para abrir com o Windows, se você deixar essa opção marcada, e o nome e o ícone usados nos avisos, no registro do seu usuário.

No Linux, tudo isso fica em `~/.local/share/quotimeter`, e o início automático, se você ligar, é um arquivo em `~/.config/autostart`. O `instalar.sh` apaga a sessão do Muse ao desinstalar; pelo `pacman`, use antes o "Sair" da engrenagem.

## Contato

[Abra uma issue](https://github.com/LightWolfMan/quotimeter-releases/issues). Não cole tokens nem arquivos de login.
