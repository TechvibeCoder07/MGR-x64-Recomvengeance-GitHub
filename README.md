# Metal Gear Rising · Recompilador x64

**Alpha para Windows x64.** Use sua própria instalação de *Metal Gear Rising: Revengeance*. O recompilador gera a build localmente a partir da sua cópia do jogo. Os pacotes trazem a interface, o runtime e as ferramentas portáteis necessárias.

## Escolha a edição

| | DX9 Vanilla | DX12 Alpha |
| --- | --- | --- |
| Pacote | `MGR-x64-Recompiler-DX9-Alpha.zip` | `MGR-x64-Recompiler-DX12-Alpha.zip` |
| Objetivo | Renderização DX9 e referência para comparar regressões | Renderização DX12 nativa, com fallback para DX9 |
| Recursos | Resolução arbitrária, modo janela sem bordas, raw input e câmera livre em gameplay normal | Cache de shaders e PSOs, diagnóstico de motion vectors e NVIDIA Reflex 1 |
| Quando testar | Compatibilidade, estabilidade e comparação visual | Rendering, stutter, shaders, PSOs, Reflex e regressões visuais |

Consulte [os pacotes e checksums](releases/README.md), [o roteiro](ROADMAP.md) e o [aviso de distribuição](LEGAL_NOTICE.md).

## Início rápido

1. Extraia o ZIP inteiro. Abra `MGR_x64_Recompiler.exe` na pasta extraída.
2. Escolha a instalação do jogo e uma pasta própria de saída. Use pastas diferentes para DX9 e DX12 se for comparar as edições.
3. Clique em **Recompilar para x64** e depois em **Jogar MGR x64**.
4. Na primeira abertura do DX12, aguarde o pré-compilador de shaders e PSOs. No menu de gráficos do jogo, **F6**, **R**, **Tab** ou clique alternam o Reflex 1. **Home** ou **Insert** abre o painel de diagnóstico e **F9** muda o modo de visualização.

Os ZIPs portáteis não exigem instalação do Visual Studio. A edição DX12 aceita `renderer = dx9` em `mgr_x64_paths.ini` para comparação. Informe na issue se testou a edição DX9 Vanilla ou o fallback da edição DX12.

## Capturas da build de desenvolvimento

![Gameplay com HUD e painel de diagnóstico](captures/gameplay.jpg)

Gameplay com HUD e telemetria. Frame de gravação local de 14/12/2026, aos 7 segundos.

![Visualização de diagnóstico de vetores de movimento](captures/dx12-motion-vectors.jpg)

Modo de diagnóstico de vetores de movimento do DX12. Frame de gravação local de 14/12/2026, aos 11 segundos.

## Relatar um bug

Na edição **DX9**, selecione a pasta de saída no recompilador e clique em **Relatar Bug**. Na edição **DX12**, abra o aplicativo em **Bug-Reports/MGR_x64_Bug_Report.exe** e selecione a pasta de saída da build afetada. O relatório é salvo em `Bug-Reports/` dentro dessa pasta. Revise o relatório, compacte a pasta criada e anexe a uma issue. Para DX12, use o [modelo específico](.github/ISSUE_TEMPLATE/dx12-bug.yml) e informe missão, driver, resolução, opções gráficas e passos para reproduzir.

O [guia de Bug Reports](Bug-Reports/README.md) descreve os arquivos exportados. Envie a pasta de relatório e as capturas relevantes. Mantenha executáveis gerados, arquivos do jogo e saves na sua máquina.

## English quick start

Extract the complete ZIP, run `MGR_x64_Recompiler.exe`, select your own PC copy of the game and choose an output folder. Select **Recompile to x64**, then **Play MGR x64**. For DX9 bug reports, use **Bug Report** in the launcher. For DX12, open **Bug-Reports/MGR_x64_Bug_Report.exe**. Select the affected output folder, review the report, and attach it to a GitHub issue along with reproduction steps. Use the DX12 form for graphics issues.
