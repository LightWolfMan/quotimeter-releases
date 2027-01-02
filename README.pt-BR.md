<div align="center">

# Quotimeter

**Veja quanto da sua cota de IA já foi, e se ela dura até renovar.**<br>
Claude, Codex, Grok Bot e Muse num painel só, na bandeja do sistema.

[English](README.md) · **Português (Brasil)**

[![Última versão](https://img.shields.io/github/v/release/LightWolfMan/quotimeter-releases?style=flat-square&label=vers%C3%A3o&color=0078d4)](https://github.com/LightWolfMan/quotimeter-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/LightWolfMan/quotimeter-releases/total?style=flat-square&color=2f9e6a)](https://github.com/LightWolfMan/quotimeter-releases/releases)
![Windows 10 1809+ e 11](https://img.shields.io/badge/Windows-10%201809%2B%20%7C%2011-0078d4?style=flat-square)
![Arch Linux com XFCE no X11](https://img.shields.io/badge/Arch%20Linux-XFCE%20%2B%20X11-1793d1?style=flat-square)

<img src="imagens/painel-escuro.png" width="320" alt="Painel do Quotimeter no tema escuro"> &nbsp; <img src="imagens/grafico.png" width="320" alt="Gráfico do histórico com previsão tracejada">

<sub>Imagens com dados de exemplo.</sub>

</div>

## Índice

- [Recursos](#recursos)
- [Instalação](#instalação)
- [Primeiros passos](#primeiros-passos)
- [Cores do ícone](#cores-do-ícone)
- [Privacidade](#privacidade)
- [Suporte](#suporte)
- [Créditos e licenças](#créditos-e-licenças)

## Recursos

- **Cotas e previsão:** mostra o uso de cada serviço, uma previsão feita com o seu ritmo recente a partir de 10% de uso e a pausa sugerida quando a cota pode acabar antes.
- **Gráfico do histórico:** períodos de 5 horas (nos planos que têm esse limite) e 7 dias, alinhados à sua sessão. Os de 24 horas e 30 dias podem ser ligados nas configurações; o de 24 horas percorre a semana toda.
- **Resets do Codex:** mostra os resets guardados, quando vencem e o melhor horário para usar. Dá para usar um pelo painel, sempre depois de um clique seu.
- **Promoções:** avisa quando há promoção de uso em dobro.
- **Atualização pelo próprio app:** quando sai uma versão nova, o rodapé do painel avisa. Ele mostra antes o que muda; depois, um clique baixa, confere a assinatura e instala. O histórico de todas as versões também fica no painel.
- **Temas:** claro, escuro ou igual ao do sistema.
- **Muse:** cota semanal do assistente da Meta. Os tokens extras comprados ganham uma barra própria. Fica desligado até você entrar. A Meta não oferece leitura oficial, então pode parar de funcionar se o site mudar.

## Instalação

### Windows

1. Baixe o **[Quotimeter-Setup.exe](https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Setup.exe)**. Este link sempre traz a última versão.
2. Abra o instalador. Não precisa ser administrador.
3. Clique no ícone ao lado do relógio para abrir o painel.

A partir da 2.3.0, atualize pelo painel: clique em **Atualizar para…** no rodapé. Em versões anteriores, abra o instalador novo por cima da atual. As configurações são mantidas nos dois casos.

> [!NOTE]
> O Windows pode mostrar uma tela azul dizendo "O Windows protegeu o computador", porque o instalador não tem assinatura digital. Escolha **Mais informações → Executar assim mesmo**. O SHA256 de cada versão está na [página dela](https://github.com/LightWolfMan/quotimeter-releases/releases/latest), se quiser conferir o arquivo.

### Arch Linux

Com o `paru`:

```sh
curl -L https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Arch.tar.gz | tar xz && paru -Bi quotimeter
```

Ou com o assistente, que instala, atualiza, repara e desinstala. Sem `paru` nem `yay`, ele usa o `makepkg`:

```sh
curl -L https://github.com/LightWolfMan/quotimeter-releases/releases/latest/download/Quotimeter-Arch.tar.gz | tar xz && ./quotimeter/instalar.sh
```

Depois, abra o **Quotimeter** pelo menu de aplicativos. A partir da 2.3.0, atualize pelo rodapé do painel: ele abre o assistente num terminal, onde o `pacman` pede a sua senha. Em versões anteriores, rode o mesmo comando de novo.

> [!IMPORTANT]
> A versão para Linux é nova. Foi testada no XFCE com X11 em tela virtual, ainda não com contas reais do Claude, Codex e Grok Bot. Outros ambientes com bandeja podem funcionar, mas não foram testados.

## Primeiros passos

O Quotimeter usa o login que o Claude Code, o Codex ou o Grok Bot já guardou no seu computador, então entre primeiro nesses aplicativos. Ele nunca pede senha. Quando um login vence, o cartão mostra o botão **Entrar**, que abre o login oficial.

O Muse é a exceção: abra a engrenagem, escolha **Muse → Entrar** e faça o login numa janela do próprio muse.ai. No Linux, isso precisa do `chromium` e do `gnome-keyring`.

## Cores do ícone

| Cor | Significado |
|---|---|
| 🟢 Verde | Dentro do ritmo, ou dura até renovar |
| 🟡 Dourado a 🟠 laranja | Pode acabar antes; quanto mais laranja, mais perto do vermelho |
| 🔴 Vermelho | Neste ritmo, acaba antes de renovar |

## Privacidade

O Quotimeter não tem servidor próprio nem coleta dados. Ele fala direto com cada serviço, usando o login guardado no seu computador. Serviços desligados não são consultados. Detalhes em [PRIVACY.md](PRIVACY.md).

> [!WARNING]
> As cotas vêm de endereços **não oficiais**, que podem mudar ou parar de funcionar sem aviso.

## Suporte

Achou um problema ou tem uma sugestão? [Abra uma issue](https://github.com/LightWolfMan/quotimeter-releases/issues). Nunca cole tokens nem arquivos de login.

Este repositório traz só os instaladores; o código-fonte do Quotimeter é privado.

## Créditos e licenças

- Baseado no [Usage Monitor for Claude](https://github.com/jens-duttke/usage-monitor-for-claude), de Jens Duttke (MIT).
- Leitura do Grok Bot vinda do [AI Status](https://github.com/gelzinn/ai-status) (MIT).
- Leitura do Muse baseada no [CodexBar](https://github.com/steipete/CodexBar) (MIT) e no [BrimDeck](https://github.com/MoFeng2223/BrimDeck) (Apache-2.0).

As licenças de tudo que vai nos instaladores estão em [licencas](licencas).

Projeto independente, **sem ligação com Anthropic, OpenAI, xAI ou Meta**. Os nomes pertencem aos seus donos.
