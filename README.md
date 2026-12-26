<div align="center">

# 🏎️ Quotimeter

**Quanto da sua cota de IA já foi, e se ela dura até renovar.<br>Claude, Codex, Grok Bot e Muse num painel só, ao lado do relógio, no Windows e no Arch Linux.**

[![Baixar a versão mais recente](https://img.shields.io/github/v/release/LightWolfMan/quotimeter-releases?label=baixar&style=for-the-badge&color=0078d4)](https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Setup.exe)
&nbsp;
![Windows 10 e 11](https://img.shields.io/badge/Windows-10%201809%2B%20%7C%2011-2f9e6a?style=for-the-badge)
![Arch Linux](https://img.shields.io/badge/Arch%20Linux-XFCE%20%2B%20X11-1793d1?style=for-the-badge)

<img src="imagens/painel-escuro.png" width="320" alt="Painel no tema escuro, com dados de exemplo"> &nbsp; <img src="imagens/grafico.png" width="320" alt="Gráfico do histórico com previsão tracejada, com dados de exemplo">

*Imagens com dados de exemplo.*

</div>

> **English:** Quotimeter is a tray app for Windows and Arch Linux that shows how much of your Claude, Codex, Grok Bot and (experimental) Muse usage limits is gone and whether it will last until the next reset. The interface is mostly in Brazilian Portuguese for now.

## ⬇️ Windows

1. **[Baixe o instalador](https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Setup.exe)**. Este link sempre traz a última versão; as novidades estão na [página dela](https://github.com/LightWolfMan/quotimeter-releases/releases/latest).
2. Abra o instalador. Não precisa ser administrador.
3. Clique no ícone ao lado do relógio para abrir o painel.

> [!NOTE]
> **O Windows pode mostrar uma tela azul dizendo "O Windows protegeu o computador".** Isso acontece porque o instalador não tem assinatura digital paga. Para continuar: **Mais informações → Executar assim mesmo**. O SHA256 de cada versão está na página dela, se quiser conferir o arquivo.

## 🐧 Arch Linux

Com o `paru`, um comando instala tudo:

```sh
curl -L https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Arch.tar.gz | tar xz && paru -Bi quotimeter
```

Prefere um assistente? Ele instala, atualiza, repara e desinstala. Sem `paru` nem `yay`, usa o `makepkg`:

```sh
curl -L https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Arch.tar.gz | tar xz && ./quotimeter/instalar.sh
```

Depois, abra o **Quotimeter** pelo menu de aplicativos. Para atualizar, rode o mesmo comando de novo. Feito para o **XFCE no X11**; outros ambientes com bandeja podem funcionar, mas não foram testados. O login do Muse precisa do `chromium` e do `gnome-keyring`.

## 🔑 Antes de usar

Você precisa já ter entrado na sua conta pelo Claude Code, pelo Codex ou pelo Grok Bot neste computador. O Quotimeter usa esse login; ele não pede senha. O Muse é a exceção: você entra pela engrenagem, numa janela do próprio muse.ai.

## 🎨 As cores

| Ícone | Significa |
|---|---|
| 🟢 Verde | está dentro do ritmo ou dura até renovar |
| 🟡 Dourado a 🟠 laranja | pode acabar antes; quanto mais laranja, mais perto do vermelho |
| 🔴 Vermelho | neste ritmo, acaba antes de renovar |

## ✨ O que ele faz

- Mostra a cota de cada serviço, uma previsão feita com o seu uso recente e a pausa sugerida quando ela pode acabar antes.
- Guarda o histórico no seu computador e desenha o gráfico, com a previsão tracejada.
- Avisa quando há promoção de uso em dobro.
- Mostra os resets guardados do Codex, quando vencem e o melhor horário para usar.
- Usa um reset guardado do Codex direto pelo painel, sempre depois de um clique seu.
- 🧪 **Experimental:** mostra a cota semanal do Muse, o assistente da Meta. Fica desligado até você entrar pela engrenagem. A Meta não oferece leitura oficial, então pode parar de funcionar se o site mudar.

## 🔒 Privacidade

O programa não tem servidor próprio nem coleta dados. Ele lê o login que os aplicativos já guardaram no seu computador e consulta direto os serviços de cada um. No Muse, guarda só a sessão do login que você fizer, criptografada para o seu usuário do Windows ou guardada no chaveiro do sistema, no Linux. Quando o login vence, ele pode renová-lo, como os próprios aplicativos fazem. Um serviço desligado na engrenagem não é consultado. Detalhes em [PRIVACY.md](PRIVACY.md).

As consultas usam endereços **não oficiais**, que podem mudar ou parar de funcionar sem aviso.

## 📄 Créditos e licenças

Baseado no [Usage Monitor for Claude](https://github.com/jens-duttke/usage-monitor-for-claude), de Jens Duttke (MIT). A leitura do Grok Bot veio do [AI Status](https://github.com/gelzinn/ai-status) (MIT). A do Muse se baseia no [CodexBar](https://github.com/steipete/CodexBar) (MIT) e no [BrimDeck](https://github.com/MoFeng2223/BrimDeck) (Apache-2.0). As licenças de tudo que vai no instalador estão em [licencas](licencas).

Projeto independente, **sem ligação com Anthropic, OpenAI, xAI ou Meta**. Os nomes pertencem aos seus donos.

Este repositório traz só os instaladores; o código-fonte do Quotimeter é privado. Problemas e sugestões: [abra uma issue](https://github.com/LightWolfMan/quotimeter-releases/issues).
