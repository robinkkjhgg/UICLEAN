# Layered UI Clean Roblox

> Atualização de 28/11/2026: a ausência de scripts refere-se à subárvore exportada. A Library externa do jogo foi inspecionada no Studio. Veja [comportamento real](references/game-runtime.md), [sons](references/audio.md), [UI no mundo](references/world-guis.md) e [contrato de fidelidade](references/fidelity-contract.md).

O design original de `StarterGui.UI`, organizado como um kit reutilizável para Roblox Studio e uma skill para agentes. Inclui o **HUD, os quatro frames — Shop, OfflineEarning, Stands e Settings — e as notificações de OTHER**.

São **2.786 instâncias, 57.302 propriedades exportadas, 669 UIGradients, 228 UIStrokes e 171 UIShadows**. O pacote conserva a composição em `Design`, `EffectsDesign` e `Click`, as linhas, patterns, ícones de fundo, textos duplicados e os nomes repetidos entre irmãos.

## Galeria da UI original

| HUD | Shop |
|---|---|
| ![HUD](assets/screenshots/01-hud.png) | ![Shop](assets/screenshots/02-shop.png) |

| OfflineEarning | Stands |
|---|---|
| ![OfflineEarning](assets/screenshots/03-offline-earning.png) | ![Stands](assets/screenshots/04-stands.png) |

| Settings | Notificações |
|---|---|
| ![Settings](assets/screenshots/05-settings.png) | ![Notificações](assets/screenshots/06-notifications.png) |

As capturas dos frames usam uma cópia temporária da UI com apenas o frame desejado visível e HUD/OTHER ocultos. A galeria de notificações mostra os dois modelos juntos; a verde recebeu deslocamento vertical apenas nessa cópia para permitir a comparação. A UI de origem foi preservada.

## Importar o design completo

1. Importe [exports/UI.rbxm](exports/UI.rbxm) pelo Roblox Studio.
2. Coloque a `ScreenGui` importada em `StarterGui`.
3. Abra `UI.FRAMES` para inspecionar os quatro frames; todos começam com `Visible = false`. HUD e OTHER começam visíveis, enquanto os dois modelos de notificação começam ocultos.

O `.rbxm` é a cópia nativa produzida pelo próprio Studio. Na versão **0.744.0.7441077**, sua desserialização foi comparada com as 2.786 instâncias originais: **zero diferenças nas propriedades comparáveis, atributos e tags**. A cópia nativa é a opção preferencial para preservar os dados internos do motor, incluindo os que não são acessíveis pelo exportador de propriedades.

O [snapshot JSON](exports/UI.snapshot.json) permite analisar a árvore e reconstruir suas propriedades de design em Luau. Ele contém propriedades serializadas acessíveis por ReflectionService e geometria absoluta da captura; a propriedade protegida `Capabilities` foi excluída. A geometria absoluta é evidência da captura, não uma resolução fixa para todas as telas.

## Usar o kit Luau

O [default.project.json](default.project.json) instala o pacote em `ReplicatedStorage.LayeredUI` e o exemplo em `StarterPlayerScripts` usando Rojo. Para instalar manualmente, preserve a hierarquia de módulos de `src/`, incluindo a pasta de módulos `Templates`. O arquivo `src/init.luau` é a entrada pública.

Para instalar sem Rojo, importe [exports/LayeredUIKit.rbxm](exports/LayeredUIKit.rbxm) em `ReplicatedStorage`. Ele já contém os 35 ModuleScripts, o snapshot em módulos e o catálogo completo de ícones. O modelo de design `UI.rbxm` e o pacote de código `LayeredUIKit.rbxm` são importações independentes.

Em um `LocalScript`:

```lua
local Players = game:GetService("Players")
local LayeredUI = require(game:GetService("ReplicatedStorage"):WaitForChild("LayeredUI"))

local ui = LayeredUI.Mount(Players.LocalPlayer:WaitForChild("PlayerGui"))
ui:Open("Shop")
ui:Notify("Design carregado!", "green", 3)

-- Ao encerrar a demonstração:
-- ui:Destroy()
```

O modelo original não contém Scripts, LocalScripts ou ModuleScripts. O código de navegação e interação deste repositório é uma implementação adicional, identificada em [effects-and-motion.md](references/effects-and-motion.md). Ações comerciais, configurações do jogo e persistência devem ser conectadas à lógica da sua experiência.

| API | Resultado |
|---|---|
| `LayeredUI.Build(options)` | Constrói a raiz sem pai e retorna `root, report, byId` |
| `LayeredUI.BuildBranch(selector, options)` | Constrói uma subárvore selecionada por ID ou tabela de caminho |
| `LayeredUI.CreateHUD(options)` | Constrói o HUD original |
| `LayeredUI.CreateFrame(nameOrIndex, options)` | Constrói um dos quatro frames; índice de 1 a 4 |
| `LayeredUI.CreateNotification("red"/"green", options)` | Constrói um modelo de notificação |
| `LayeredUI.Mount(parent, options)` | Monta a UI e retorna um controlador |

O controlador expõe `Root`, `Report` e `ById`, além de `Open`, `Close`, `Toggle`, `GetFrame`, `GetById`, `Notify` e `Destroy`. `Close()` fecha todos os frames. As opções `BindButtons` e `AutoNavigate` são ativadas por padrão; `OnAction(context)` conecta ações da aplicação. Veja [examples/Minimal.client.luau](examples/Minimal.client.luau) e [examples/Showcase.client.luau](examples/Showcase.client.luau) para os parâmetros efetivamente usados.

Os builders retornam instâncias sem pai para você posicioná-las onde desejar. `Mount` já associa a ScreenGui ao pai recebido. `Strict=true` é o padrão: uma falha interrompe a construção e limpa a cópia incompleta. `Build({ Strict = false })` permite inspecionar `report.Errors`; os campos do relatório incluem `Expected`, `Created`, `Properties`, `Attributes`, `Tags` e `SourceId`. `GetFrameNames()` lista os quatro nomes.

Para selecionar o segundo Main de OfflineEarning, preservando a ambiguidade do nome:

```lua
local content = LayeredUI.BuildBranch({
    "FRAMES", "OfflineEarning", { Name = "Main", Occurrence = 2 },
})
```

## Escolher os ícones

Os conjuntos **Gvesster** e **Studs** são alternativas para novas interfaces e personalizações. A preferência do projeto é **256 px, variante Outline**. A UI canônica mantém seus 32 asset IDs de imagem originais. O catálogo e os metadados de packs estão em [assets/icons](assets/icons), com acesso Luau em [src/LayeredIcons.luau](src/LayeredIcons.luau). O pacote público referencia os ícones por IDs Roblox; os PNGs dos ZIPs fornecidos não são redistribuídos no repositório.

`Mount(playerGui, { IconPack = "gvesster" })` ou `IconPack = "studs"` solicita uma variante; o padrão `"original"` mantém a arte canônica. Também existe `LayeredUI.ApplyIconPack(root, pack, options)`, que retorna relatório e um controle de restauração com `Destroy()`. Veja [icon-catalog.md](references/icon-catalog.md) para os nomes disponíveis, créditos e regras de seleção.

O catálogo contém **633 IDs Roblox reais: 455 Gvesster e 178 Studs**, todos extraídos das variantes Outline de 256 × 256 px dos ZIPs fornecidos. O exemplo Showcase oferece botões Original, Gvesster e Studs. Se um papel não existir no pack escolhido, o relatório informa a ausência e conserva o ícone original.

![Comparação entre os packs Gvesster e Studs](assets/icons/pack-comparison.png)

## Estudar e reutilizar o sistema

- [SKILL.md](SKILL.md): entrada para agentes criarem novas telas no mesmo design.
- [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md): identidade visual medida na GUI.
- [components.md](references/components.md): anatomia de Click, Design, EffectsDesign, cover, sombras e texto.
- [layouts.md](references/layouts.md): os quatro frames, HUD e notificações.
- [analysis.md](references/analysis.md): escopo, limites e evidências da análise.
- [hierarchy.md](references/generated/hierarchy.md): índice completo das **2.786 instâncias**, com IDs e caminhos sem ambiguidade.
- [Relatórios JSON](references/generated): árvore, assets, cores, fontes, gradientes, strokes, sombras, botões e duplicados.

Para regenerar os inventários com Python 3, sem dependências extras:

```bash
python scripts/analyze_snapshot.py
```

O script valida IDs, pais e cobertura integral da árvore. Escreve apenas os relatórios em `references/generated/`; não altera o snapshot ou o modelo nativo.

## Verificação no Studio

A reconstrução Luau passou por comparação no Studio com **2.786 instâncias, 57.302 propriedades, sete atributos e 19 tags**, preservando nomes repetidos e ordem dos irmãos, com zero diferenças. Também foram exercitados por código a construção isolada das áreas, navegação/exclusividade dos frames, notificações persistentes e temporizadas, os 36 bindings opcionais e limpeza/restauração. O verificador reutilizável está em [scripts/verify_runtime.luau](scripts/verify_runtime.luau).

Esses resultados cobrem comparação de dados e estados de runtime por código. Não constituem teste físico de mouse, toque ou gamepad em dispositivos diferentes. As variantes de packs são adicionais ao teste da reconstrução canônica.

## Referências de organização

A estrutura de skill, documentação, exemplos e galeria segue a proposta de [Stud UI Clean Roblox](https://github.com/TemporaryLooker22/Stud-UI-Clean-Roblox) e [Check UI Clean Roblox](https://github.com/TemporaryLooker22/Check-UI-Clean-Roblox). A aparência e os valores deste pacote vêm da UI aberta no Studio do usuário. Créditos e condições dos arquivos de ícone devem acompanhar seus respectivos packs.

## Licença

O código e a documentação criados para este repositório usam a [licença MIT](LICENSE), © 2026 robinkkjhgg. Artes, ícones, fontes e assets de terceiros mantêm suas próprias condições; os textos dos packs estão em [Gvesster](assets/icons/gvesster/License.txt) e [Studs](assets/icons/studs/License.txt).
