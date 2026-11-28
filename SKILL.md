---
name: layered-ui-clean-roblox
description: Reproduza ou amplie a UI Roblox deste pacote usando o HUD, Shop, OfflineEarning, Stands, Settings e notificações originais, preservando as camadas Design, EffectsDesign e Click. Use para novas telas e componentes que devam seguir este design específico.
---

# Layered UI Clean Roblox

Use a UI capturada em `exports/UI.snapshot.json` e `exports/UI.rbxm` como referência visual e estrutural. Comece pela galeria do README e pelo componente mais próximo em `references/components.md` ou `references/layouts.md`.

## Leitura obrigatória antes de implementar

Leia [fidelity-contract.md](references/fidelity-contract.md), [game-runtime.md](references/game-runtime.md) e [audio.md](references/audio.md). A paleta e a geometria são fixas por componente; não interpretar um pedido de nova tela como autorização para mudar cores ou tamanhos. Para UI no mundo, leia [world-guis.md](references/world-guis.md).

## Identidade que precisa sobreviver

- Composição em camadas: `Design` forma a base, `EffectsDesign` forma a face com detalhes e `Click` é a área de interação transparente. A ordem varia entre componentes; siga o template correspondente.
- Gradientes também ficam **dentro de UIStroke**. Não simplifique os 189 strokes com gradiente para uma única cor.
- Preserve irmãos de mesmo nome: há dois `Main` em OfflineEarning, dois `Icon` de fundo em vários componentes e múltiplos `Lines`, `Pattern` e `UIStroke`. Use IDs ou ocorrência entre irmãos para identificar cada um.
- Os 123 TextLabels originais usam GothamSSm Heavy e `TextScaled = true`. `Double` é parte do relevo visual do texto. Fontes de botões invisíveis não definem a tipografia visível.
- O layout usa dimensões proporcionais, 454 UIAspectRatioConstraints e 35 UIListLayouts. Conserve esses dados ao reaproveitar componentes; a UI original não possui UIScale.
- Para ícones novos, permita escolher **Gvesster** ou **Studs** e prefira **256 px / Outline**. Consulte o catálogo incluído. A escolha não altera automaticamente os assets do template original.

## Construir e conectar

Prefira importar o modelo nativo para editar a composição fiel. Para gerar a UI por código, instale a árvore completa de `src/` e use `require(ReplicatedStorage.LayeredUI)`. O README e os exemplos mostram `Build`, `BuildBranch`, `CreateHUD`, `CreateFrame`, `CreateNotification` e `Mount`.

Escolha a menor subárvore que atende à tarefa. Reaproveite o cover, close button, card ou botão mais próximo, modificando apenas os valores pedidos. Preserve a árvore original como evidência; faça variantes na cópia destinada à implementação.

Não deduza animações do nome `Effect` ou `EffectsDesign`: a subárvore exportada contém **zero scripts internos**, mas o jogo tem controladores externos em ReplicatedStorage.Library e todos os 41 EffectsDesign estão visíveis no snapshot. O runtime incluído adiciona interação demonstrativa. Descreva novas animações como implementação adicionada, sem atribuir tempos ou transições ao design de origem.

Os nomes e textos `ColorPallete`, `CoulourPicker` e o título `Shop!` de OfflineEarning pertencem à fonte. Preserve-os ao reproduzir o original; ajustes de texto em uma nova variante devem ser explícitos.

## Referências conforme a tarefa

| Necessidade | Referência |
|---|---|
| Cores, fontes, strokes, sombras, gradientes | [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md), [tokens.json](references/generated/tokens.json), [layers.json](references/generated/layers.json) |
| Anatomia do componente | [components.md](references/components.md) |
| HUD, quatro frames e OTHER | [layouts.md](references/layouts.md) |
| Click e comportamento adicional | [effects-and-motion.md](references/effects-and-motion.md) |
| Imagens e escolha de packs | [assets.md](references/assets.md) |
| Localizar qualquer nó, inclusive duplicado | [hierarchy.md](references/generated/hierarchy.md), [duplicates.json](references/generated/duplicates.json) |
| Escopo e verificação | [analysis.md](references/analysis.md), [checklist.md](references/checklist.md) |

Ao verificar uma implementação, compare com a captura correspondente e examine os erros do builder. Para regenerar os relatórios, execute `python scripts/analyze_snapshot.py`; o snapshot deve permanecer preservado.
