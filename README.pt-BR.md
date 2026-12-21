<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="green-hell-crafting-helper" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/green-hell-crafting-helper/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/green-hell-crafting-helper?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Green%20Hell-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/greenhell/mods/145"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Português (BR)** · [简体中文](README.zh-CN.md)

O Green Hell não deixa você ver as receitas até fabricá-las. Uma reclamação comum nas análises negativas da Steam é
precisar de uma wiki ou do YouTube numa segunda tela só para saber o que colocar na bancada.

O Crafting Helper adiciona ao jogo um **livro de receitas**:

| | |
|---|---|
| **K** | Abre / fecha o livro de receitas (a qualquer momento: andando ou com a mochila aberta). |
| **Busca** | Digite um item **ou um ingrediente**: "pedra" encontra todas as receitas que usam pedra. |
| **Dá para fazer agora** | Mostra só o que você consegue fazer agora com a mochila (e o que está segurando) e quantas vezes (`pronto x3`). |
| **Ingredientes** | Mostra `tem / precisa` de cada ingrediente. Se um ingrediente tem receita própria, clique em **receita** para ir até ela. A lista **Usado para fazer** mostra para que serve um item. |
| **Colocar na bancada** | Um clique coloca todos os ingredientes na bancada, até itens pesados que você carrega, como galhos longos. Depois é só apertar **Fabricar**. |
| **Fixar na tela** | Fixe até 5 receitas. Elas ficam na tela com as quantidades `tem / precisa` em tempo real, uma mensagem avisa quando você tem tudo e **Shift+K** esconde / mostra. |
| **Construção** | Construções (abrigos, fogueira, suportes...) com o que precisam. |

- Receitas bloqueadas (projetos que você ainda não achou) aparecem como **bloqueadas**.
- **Dicas:** um ingrediente que falta e que você já pode criar com o que carrega aparece como **dá para fazer**.
  Quando o que você pega permite criar algo que você nunca fez, aparece uma mensagem
  ("Novo: agora você pode criar ... [K]").
- Usa os nomes e ícones do próprio jogo, então segue o idioma do jogo. O texto do mod também está em português.
- Esc primeiro limpa a busca e depois fecha o livro. Com o livro aberto, as teclas não acionam ações do jogo.

## Instalação
**Mais fácil:** baixe `GreenHellCraftingHelper-<versão>-with-BepInEx.zip` e extraia na pasta do Green Hell (ao lado de
`GH.exe`). Ele traz o BepInEx e o mod. Inicie o jogo e aperte **K**.

**Manual:**
1. Instale o **BepInEx 5** (x64): baixe `BepInEx_win_x64_5.4.23.x.zip` das
   [versões do BepInEx](https://github.com/BepInEx/BepInEx/releases) e extraia na pasta do Green Hell (ao lado de `GH.exe`).
   Inicie o jogo uma vez e feche.
2. Copie a pasta `GreenHellCraftingHelper` para `Green Hell\BepInEx\plugins\`.
3. Inicie o jogo e aperte **K**.

## Configurações
`Green Hell\BepInEx\config\immortalsouul.greenhell.craftinghelper.cfg` (criado no primeiro início):
- `OpenRecipeBook`: a tecla (padrão `K`).
- `ShowAllRecipes`: `true` mostra todas as receitas do jogo; `false` só as que já estão no seu caderno (sem spoilers).
- `Scale`: tamanho da interface (`0` = automático).
- `ShowBackpackHint`: o pequeno aviso "[K] Livro de receitas" com a mochila aberta.
- `TogglePinnedRecipes`: a tecla que esconde / mostra as receitas fixadas (padrão `Shift+K`).
- `NotifyPinnedReady`: a mensagem quando você juntou tudo para uma receita fixada.
- `NotifyNewCraftable`: a mensagem quando o que você pegou permite criar algo que você nunca fez.
- `CheckForUpdates`: pergunta ao GitHub uma vez por início qual é a versão mais recente. `false` desativa.
- `SendErrorReports`: quando o mod encontra um erro, envia um relatório curto (texto do erro, versão do mod e do jogo,
  sem dados pessoais) para que ele seja corrigido. `false` desliga.

## Compatibilidade
- Testado no Green Hell **v2.9.5** (build 114117), Sobrevivência: sozinho e em cooperativo (anfitrião + um amigo).
- Não altera arquivos do jogo nem mexe nos seus saves. As receitas fixadas ficam no arquivo de configuração.
- Cooperativo: funciona para o anfitrião e para os amigos que têm o mod (cada um com seu livro e sua bancada). Jogadores
  sem o mod não são afetados.

## Mudanças
Veja a [página em inglês](README.md#changes).

## Desinstalar
Apague `BepInEx\plugins\GreenHellCraftingHelper`.

## Créditos
- Mod criado pelo Claude (IA da Anthropic) para [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull), que o publica.
- BepInEx e HarmonyX pela equipe do BepInEx.
- Green Hell da Creepy Jar.

## Licença
© 2026 ImmortalSouull. Todos os direitos reservados — este mod **não é de código aberto**. Ele só é publicado aqui no GitHub e no [Nexus Mods](https://www.nexusmods.com/greenhell/mods/145). Você pode jogá-lo, mostrá-lo em vídeos e lives (cite o mod, o autor ImmortalSouull e a página de onde baixou, com link) e adicioná-lo a Nexus Collections. Reenvios, versões modificadas, traduções e reaproveitamento do código precisam da minha permissão — Discord: **immortal_souul**. Termos completos: [LICENSE](LICENSE); partes de terceiros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
