<div align="center">

<img src="arte/abertura.webp" width="100%" alt="Animação de abertura do ZY HUB">

<br>

<a href="https://github.com/zymodder/zy-hub/releases/latest/download/ZY-HUB-Instalador.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="arte/baixar-escuro.svg"><img src="arte/baixar-claro.svg" width="320" alt="Baixar o ZY HUB, grátis para Windows 10 e 11"></picture></a>

<br>

<img src="https://img.shields.io/github/v/release/zymodder/zy-hub?label=vers%C3%A3o&style=flat-square&color=3d3d3d&labelColor=141414&cacheSeconds=3600" alt="Versão">
<img src="https://img.shields.io/badge/Windows-10%20e%2011-3d3d3d?style=flat-square&labelColor=141414" alt="Windows 10 e 11">
<img src="https://img.shields.io/badge/feito%20em-Rust-3d3d3d?style=flat-square&labelColor=141414" alt="Feito em Rust">

**Programas, scripts e desempenho. Tudo em português e num só lugar.**

O ZY HUB e o ZY AUX são feitos em **Rust**, uma das linguagens de programação mais leves e rápidas do mundo.

[Como é](#como-é) · [O que tem](#o-que-tem) · [Instalar](#instalar) · [Atualizações](#atualizações) · [Sua conta](#sua-conta) · [Segurança](#segurança) · [Dúvidas](#dúvidas)

</div>

## Como é

<div align="center">
<img src="arte/passeio.webp" width="860" alt="Passeio pelo ZY HUB nos temas Preto, Azul, Vermelho, Hacker, Branco e Aux">
</div>

São nove temas, e você ainda pode colocar a sua própria foto de fundo em cada um.

## O que tem

| | |
|---|---|
| **Programas** | Programas escolhidos, com link direto do site ou do GitHub de quem fez |
| **Scripts** | Limpar temporários, otimizar disco C, limpar atualizações antigas, reparar Windows, desativar telemetria, parar de compartilhar atualizações, debloat, debloat completo |
| **Desempenho** | Plano de alto desempenho, desligar gravação de jogos, modo Jogo do Windows, menos efeitos visuais, desligar hibernação, programas de inicialização, serviços do Windows que você não usa e o tiny11, que monta um Windows 11 mais leve |
| **Cheats & Mods** | ZY AUX, um assistente de análise de partidas com o motor Stockfish 19 |
| **Sites** | Sites úteis, que abrem no seu navegador |
| **Do seu jeito** | Conta com a sua foto, que vale também no ZY AUX. Favoritos, usados recentemente, temas, foto de fundo e Lock-in |

> [!IMPORTANT]
> O ZY AUX é para estudar e jogar contra o computador. Em partidas online contra pessoas, sites como Chess.com e Lichess detectam e banem a conta.

Os nomes e ícones dos programas são dos seus donos. O ZY HUB só leva você até o download oficial.

## Instalar

<img align="right" src="arte/instalador.png" width="360" alt="Tela do instalador do ZY HUB">

1. Baixe o [**ZY-HUB-Instalador.exe**](https://github.com/zymodder/zy-hub/releases/latest/download/ZY-HUB-Instalador.exe).
2. Abra e, se quiser, clique em **Mudar pasta** para escolher onde ele fica.
3. Clique em **Instalar**. Ele cria os atalhos e já pode abrir.

Não precisa de administrador para instalar. Para tirar, use **Configurações → Aplicativos** do Windows, como em qualquer programa.

Prefere sem instalar? Baixe o [ZY-HUB-portatil.exe](https://github.com/zymodder/zy-hub/releases/latest/download/ZY-HUB-portatil.exe).

<br clear="right">

> [!NOTE]
> **O Windows mostrou um aviso azul?** O ZY HUB ainda não tem um certificado pago, então o SmartScreen não conhece o programa. Se você baixou daqui, clique em **Mais informações → Executar assim mesmo**. Não desative o seu antivírus.

## Atualizações

O ZY HUB avisa quando sai uma versão nova e mostra o que mudou. Você clica em **Atualizar agora** e ele faz o resto: baixa, confere, troca e abre de novo, com as suas configurações no lugar.

Dá para procurar na hora em **Configurações → Procurar atualização**. Se um programa novo não apareceu, use **Configurações → Atualizar biblioteca**. Tudo que já saiu está em [Versões](https://github.com/zymodder/zy-hub/releases).

## Sua conta

Na primeira vez, você cria uma conta com nome, foto e senha. Ela vale no ZY HUB e no ZY AUX. Depois é só clicar em **Entrar** no seu perfil, sem digitar a senha.

- **O que fica no servidor:** o nome, a foto, as datas de criação e da última entrada e um código embaralhado da senha. Contra abuso, o seu endereço de internet também fica embaralhado por até um dia.
- **A senha nunca é enviada nem guardada.** Se você esquecer, não dá para recuperar.
- **Quem vê:** só o criador do ZY HUB vê o nome, a foto e as datas. Use a foto que quiser, não precisa ser do seu rosto.
- **Sair:** em **Configurações → Sair da conta**, o perfil é apagado do seu PC.

## Segurança

- **Pergunta antes.** Todo script explica o que faz e só roda depois que você confirma.
- **Administrador só quando precisa.** Cada script que usa traz o selo **Admin**.
- **Dá para voltar atrás.** Os ajustes que têm **Desfazer** voltam ao que o seu PC tinha antes.
- **Atualização assinada.** O ZY HUB recusa qualquer arquivo que não tenha a assinatura de quem faz o programa.
- **Você sabe quem publicou.** Cada item da biblioteca e cada novidade mostra quem da equipe publicou e quando.
- **Nada escondido.** O que foi feito fica anotado em `%APPDATA%\ZYHUB\log.txt`.

O **Debloat completo** abre o [WinUtil](https://github.com/ChrisTitusTech/winutil), do Chris Titus, baixado do site dele na hora. Crie um ponto de restauração antes de usar.

## Dúvidas

<details><summary><b>É grátis?</b></summary><br>O ZY HUB é. Alguns programas da lista são pagos ou têm versão de teste, e isso aparece escrito em cada um.</details>

<details><summary><b>Por que o ZY AUX baixa 81 MB na primeira vez?</b></summary><br>É o motor Stockfish, que vem do GitHub oficial dele. O ZY HUB confere se o arquivo é exatamente o original e só baixa uma vez.</details>

<details><summary><b>Minhas configurações somem se eu atualizar ou desinstalar?</b></summary><br>Não. Temas, favoritos, fotos de fundo e a sua conta ficam guardados.</details>

<details><summary><b>O código está aqui?</b></summary><br>Não. Este repositório tem o instalador e a lista de programas do ZY HUB.</details>

<details><summary><b>Como mando uma ideia ou conto um problema?</b></summary><br>No ZY HUB, abra <b>Configurações → Sugestão</b>. Dá para mandar uma foto ou um vídeo junto, e só o criador vê. Se preferir, <a href="https://github.com/zymodder/zy-hub/issues/new/choose">conte por aqui</a>, onde todo mundo vê.</details>

## Créditos

[Stockfish](https://stockfishchess.org) (GPL-3.0), [WinUtil](https://github.com/ChrisTitusTech/winutil) e as fontes [Inter](https://rsms.me/inter/) e [Space Grotesk](https://github.com/floriankarsten/space-grotesk) (OFL).

<img src="arte/rodape.svg" width="100%" alt="Obrigado pela visita! Feito com carinho por Zy">
