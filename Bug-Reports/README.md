# Bug Reports

1. Reproduza o problema. Em seguida, abra o recompilador e selecione a pasta de saída usada por essa build.
2. Clique em **Relatar Bug** ou **Bug Report**. A interface abre a pasta do relatório dentro de `Bug-Reports/` na saída do recompilador.
3. Revise os arquivos. Compacte a pasta gerada e anexe o ZIP à issue correspondente, com passos para reproduzir e uma captura se for útil.

O relatório inclui hashes da interface, do runtime e do executável local, além da configuração gráfica selecionada. Quando disponíveis, inclui eventos do crash monitor, logs da sessão, desempenho DX12, diagnósticos de PSO e shader, diagnóstico de frames, estado de pré-compilação e o log da interface. Logs grandes são limitados às últimas linhas que cabem em 8 MiB por arquivo. Arquivos vazios ou ainda não gravados podem ficar de fora.

Minidumps permanecem na pasta local `runtime-data/crash-reports/`, acessível pelo botão **Logs de Crash**. Eles podem conter memória do processo. Revise qualquer dado antes de anexar. O relatório não precisa de saves, arquivos do jogo ou caches binários.

Para automação local, a opção `MGR_x64_Recompiler.exe --export-bug-report "<pasta-de-saída>"` exporta os diagnósticos já gravados em disco.
