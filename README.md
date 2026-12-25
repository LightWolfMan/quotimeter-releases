<div align="center">

# 🏎️ Quotimeter

**Quanto da sua cota de IA já foi, e se ela dura até renovar.<br>Claude, Codex e Grok Bot num painel só, ao lado do relógio do Windows.**

[![Baixar a versão mais recente](https://img.shields.io/github/v/release/LightWolfMan/quotimeter-releases?label=baixar&style=for-the-badge&color=0078d4)](https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Setup.exe)
&nbsp;
![Windows 10 e 11](https://img.shields.io/badge/Windows-10%201809%2B%20%7C%2011-2f9e6a?style=for-the-badge)

<img src="imagens/painel-escuro.png" width="320" alt="Painel no tema escuro, com dados de exemplo"> &nbsp; <img src="imagens/grafico.png" width="320" alt="Gráfico do histórico com previsão tracejada, com dados de exemplo">

*Imagens com dados de exemplo.*

</div>

> **English:** Quotimeter is a Windows tray app that shows how much of your Claude, Codex and Grok Bot usage limits is gone and whether it will last until the next reset. The interface is mostly in Brazilian Portuguese for now.

## ⬇️ Baixar e instalar

1. **[Baixe o instalador](https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Setup.exe)**. Este link sempre traz a última versão; as novidades estão na [página dela](https://github.com/LightWolfMan/quotimeter-releases/releases/latest).
2. Abra o instalador. Não precisa ser administrador.
3. Clique no ícone ao lado do relógio para abrir o painel.

> [!NOTE]
> **O Windows pode mostrar uma tela azul dizendo "O Windows protegeu o computador".** Isso acontece porque o instalador não tem assinatura digital paga. Para continuar: **Mais informações → Executar assim mesmo**. O SHA256 de cada versão está na página dela, se quiser conferir o arquivo.

Você precisa já ter entrado na sua conta pelo Claude Code, pelo Codex ou pelo Grok Bot neste computador. O Quotimeter usa esse login; ele não pede senha.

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
- 🧪 **Experimental:** usa um reset guardado do Codex direto pelo painel, sempre depois de um clique seu. Ainda não foi testado com um reset de verdade. Se falhar, use o reset pelo próprio Codex.

## 🔒 Privacidade

O programa não tem servidor próprio nem coleta dados. Ele lê o login que os aplicativos já guardaram no seu computador e consulta direto os serviços de cada um. Quando o login vence, ele pode renová-lo, como os próprios aplicativos fazem. Um serviço desligado na engrenagem não é consultado. Detalhes em [PRIVACY.md](PRIVACY.md).

As consultas usam endereços **não oficiais**, que podem mudar ou parar de funcionar sem aviso.

## 📄 Créditos e licenças

Baseado no [Usage Monitor for Claude](https://github.com/jens-duttke/usage-monitor-for-claude), de Jens Duttke (MIT). A leitura do Grok Bot veio do [AI Status](https://github.com/gelzinn/ai-status) (MIT). As licenças de tudo que vai no instalador estão em [licencas](licencas).

Projeto independente, **sem ligação com Anthropic, OpenAI ou xAI**. Os nomes pertencem aos seus donos.

Este repositório traz só o instalador; o código-fonte do Quotimeter é privado. Problemas e sugestões: [abra uma issue](https://github.com/LightWolfMan/quotimeter-releases/issues).
