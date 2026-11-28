# Sistema visual medido

Este documento descreve `StarterGui.UI`, capturada no Roblox Studio **0.744.0.7441077**. Os valores integrais, sem arredondamento editorial, estão em [UI.snapshot.json](exports/UI.snapshot.json). Os hexadecimais abaixo são a conversão RGB para leitura.

## Inventário e identidade

| Elemento | Quantidade |
|---|---:|
| Instâncias, incluindo ScreenGui | 2.786 |
| UIGradient | 669 |
| ImageLabel | 581 |
| UIAspectRatioConstraint | 454 |
| Frame | 321 |
| UIStroke | 228 |
| UIShadow | 171 |
| UITextSizeConstraint | 158 |
| TextLabel | 123 |
| TextButton | 36 |
| UIListLayout | 35 |
| UICorner | 6 |
| ScrollingFrame | 3 |

A identidade vem da sobreposição de faces coloridas, base mais escura, linhas luminosas, patterns, ícones translúcidos de fundo, contornos com gradiente e textos com cópia deslocada. `Design` e `EffectsDesign` são partes simultâneas dessa composição; não são dois temas globais alternativos.

## Tela e proporções

A raiz tem `ResetOnSpawn = false`, `ZIndexBehavior = Global`, `DisplayOrder = 0` e `ScreenInsets = DeviceSafeInsets`. Os grupos FRAMES, HUD e OTHER ocupam a tela inteira. A captura registrou **866 × 590** para esses grupos.

Shop e OfflineEarning usam `Size = UDim2.fromScale(0.3992016017, 0.4819277227)`; Stands e Settings usam `0.4016064405, 0.4819277227`. Os quatro têm centro em `(0.5, 0.5)`, âncora central e ZIndex 2. As restrições de proporção modificam o tamanho final: na captura os frames aparecem próximos de 346–348 × 232 px.

Todas as 454 restrições de proporção usam `DominantAxis = Width` e `AspectType = FitWithinMaxSize`. Existem 24 layouts horizontais e 11 verticais. **Não há UIScale no original.** Um adaptador de responsividade futuro deve ser identificado como acréscimo, em vez de aplicar a resolução base dos repositórios de referência a este design.

## Faces, gradientes e bordas

Dos 669 UIGradients, 630 têm rotação de 90°, 28 de 0°, sete de 45° e quatro de 60°. Preserve suas sequências de cor e transparência: alguns funcionam como máscaras de pattern, brilho ou texto, e não como o preenchimento principal.

Exemplos exatos da captura:

| Parte | Valor visível / estrutura |
|---|---|
| Shop.Cover.EffectsDesign, gradiente #865 | `#00FFFF → #00AAFF`, rotação 90° |
| Contorno claro desse cover, #866 → #867 | stroke branco 4 px, gradiente `#00FFFF → #37FFFF` |
| Cover.Design, #869 | base com o mesmo gradiente ciano; seis irmãos Lines; UIStroke e UIShadow |
| Card CashPacks1[1].3, face #15 → #32 | `#BFFF00 → #11C800`, rotação 90° |
| Contorno claro do card, #33 → #34 | stroke branco 4 px, gradiente `#FFFF00 → #FFFF37` |
| Corpo Shop.Main.Design, #5 | fundo preto, `BackgroundTransparency ≈ 0.4` |
| NotificationRed, #2241 | cor `#FF507C`, máscara horizontal de transparência |
| NotificationGreen, #2252 | cor `#5FFF50`, mesma família de máscara horizontal |

Há **189 UIStrokes com UIGradient filho**. Entre os 228 strokes, as espessuras são 2 px (92), 4 px (57), 3 px (55), 1,5 px (14) e 2,5 px (10). Todos usam `StrokeSizingMode = FixedSize`; 132 usam modo Contextual e 96 Border. As cores base mais frequentes são `#646464`, branco, `#4B4B4B`, `#323232` e preto, muitas vezes multiplicadas pelo gradiente filho. Recolorir apenas `UIStroke.Color` perde essa relação.

Os quatro raios serializados de cada um dos seis UICorners são `UDim.new(0, 100)`: `TopLeftRadius`, `TopRightRadius`, `BottomLeftRadius` e `BottomRightRadius`. Esses campos são a evidência serializada desta versão, em vez de um valor presumido de `CornerRadius`.

## Luz, sombras e texturas

Todos os 171 UIShadows têm `Mode = Shape`, `Inset = false` e `ZIndex = -1`. Em 164 deles a transparência é 0,5. O BlurRadius mais frequente é `UDim.new(1, 0)` (155 casos); não convertê-lo em um blur fixo de 1 pixel.

Existem **277 Lines**, **151 Pattern**, **126 Icon** e **11 Sunburst**. Patterns frequentemente excedem os limites da face e dependem do clipping do contêiner. Alguns ícones de fundo aparecem em pares com o mesmo nome e transparência alta. Os pares e as linhas são camadas reais, não sobras a deduplicar.

O asset `70945982360079` é usado pelos 277 Lines. Os patterns usam `120831541902084` (98 usos) e `100954428246047` (53 usos). A [lista integral de assets](references/generated/assets.json) relaciona cada uso ao ID e endereço do nó.

## Texto e relevo

Os **123 TextLabels** usam `rbxasset://fonts/families/GothamSSm.json`, peso **Heavy**, estilo Normal e `TextScaled = true`. Todos guardam `TextSize = 14`; esse valor não significa que todos renderizem com 14 px, pois o tamanho é escalado e limitado pela composição e pelos UITextSizeConstraints.

Os 65 nós chamados `Double` produzem cópias de elementos; em textos, a cópia deslocada reforça a profundidade. Exemplo: o preço #41 tem cópia #42, `Position.Y.Scale = 0.56`, abaixo do texto pai, e ZIndex 29 contra 30 do principal.

Os 36 TextButtons incluem 32 chamados Click, três ColorSlider e um ClaimButton. Em 35 o texto é vazio; a fonte padrão desses botões invisíveis não redefine a identidade tipográfica dos labels.

## Uso fiel e extensão

As anatomias específicas estão em [components.md](references/components.md) e os layouts em [layouts.md](references/layouts.md). Para uma nova tela, reutilize a família visual mais próxima, preservando gradientes de contorno, sombras proporcionais, cópias de texto e restrições. Para ícones novos, ofereça os packs Gvesster/Studs com preferência por **256 px / Outline**; mantenha a captura original disponível para comparação.
