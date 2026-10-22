# Interface de linha de comando

Use o Windows PowerShell 5.1 como administrador. Os nomes dos parâmetros permanecem em inglês para manter a compatibilidade.

## Menu interativo

```powershell
.\Win11Debloat.ps1 -Language pt-BR -CLI
```

O menu permite aplicar o modo padrão, remover aplicativos ou reutilizar configurações salvas quando disponíveis.

## Parâmetros de controle

| Parâmetro | Função |
| --- | --- |
| `-CLI` | Abre o menu do terminal. |
| `-Language` | Escolhe o idioma, por exemplo pt-BR. |
| `-Silent` | Executa sem confirmações interativas. |
| `-WhatIf` | Simula as operações compatíveis sem aplicá-las; não substitui um ambiente de testes. |
| `-User` | Seleciona o usuário de destino dos ajustes. |
| `-AppRemovalTarget` | Seleciona o destino da remoção de aplicativos. |
| `-Config` | Importa uma configuração de arquivo para execução. |
| `-RunDefaults` | Seleciona as configurações padrão. |
| `-RunDefaultsLite` | Seleciona o modo padrão leve, sem a remoção padrão de aplicativos. |
| `-RunSavedSettings` | Reutiliza as últimas configurações salvas. |
| `-Sysprep` | Aplica opções ao perfil padrão para novas contas, conforme o suporte do recurso. |
| `-SkipExplorerRestart` | Impede a reinicialização automática do Explorador; algumas alterações só aparecerão depois de reiniciá-lo ou entrar novamente na conta. |
| `-SkipRegistryBackup` | Não cria o backup automático do Registro para a execução. |
| `-LogPath` | Define o caminho de registro da execução. |

<a id="parameters"></a>
## Parâmetros dos recursos

| Parâmetro | Descrição |
| --- | --- |
| `-RemoveApps` | Remover os apps especificados com o parâmetro 'Apps' |
| `-Apps` | A seleção de apps para remover, especificada como uma lista separada por vírgulas. Use 'Default' (ou omita) para usar a lista de apps padrão |
| `-RemoveGamingApps` | Remover o App Xbox e o Xbox Gamebar |
| `-RemoveHPApps` | Remover aplicativos OEM da HP |
| `-CreateRestorePoint` | Criar um ponto de restauração do sistema |
| `-DisableTelemetry` | Desabilitar telemetria, rastreamento e anúncios direcionados |
| `-DisableSuggestions` | Desabilitar dicas, truques e conteúdo sugerido em todo o Windows |
| `-DisableNotifications` | Desabilitar notificações do Windows (de apps e outros remetentes) |
| `-DisableLocationServices` | Desabilitar serviços de localização do Windows e acesso à localização de apps |
| `-DisableFindMyDevice` | Desabilitar rastreamento de localização do Encontrar Meu Dispositivo |
| `-DisableLockscreenTips` | Desabilitar dicas e truques na tela de bloqueio |
| `-EnableDesktopSpotlight` | Habilitar papel de parede e atalho do destaque do Windows na área de trabalho |
| `-DisableDesktopSpotlight` | Desabilitar papel de parede do destaque do Windows na área de trabalho |
| `-HideDesktopSpotlightIcon` | Ocultar o atalho de área de trabalho 'Saiba mais sobre esta imagem' |
| `-DisableEdgeAds` | Desabilitar anúncios, sugestões e feed de notícias no Edge |
| `-DisableCopilot` | Desabilitar Microsoft Copilot |
| `-DisableRecall` | Desabilitar Windows Recall |
| `-DisableClickToDo` | Desabilitar Click To Do, análise de IA de texto e imagem |
| `-DisableAISvcAutoStart` | Impedir que o serviço de IA inicie automaticamente |
| `-DisableDVR` | Desabilitar gravação de tela/jogos do Xbox |
| `-DisableGameBarIntegration` | Desabilitar integração do Game Bar |
| `-ClearStart` | Remover todos os apps fixados do Menu Iniciar para este usuário apenas |
| `-ClearStartAllUsers` | Remover todos os apps fixados do Menu Iniciar para todos os usuários existentes e novos |
| `-ReplaceStart` | Substituir o layout do Menu Iniciar para este usuário apenas com o arquivo de modelo fornecido |
| `-ReplaceStartAllUsers` | Substituir o layout do Menu Iniciar para todos os usuários existentes e novos com o arquivo de modelo fornecido |
| `-DisableStartRecommended` | Ocultar seção de recomendações no Menu Iniciar |
| `-DisableStartAllApps` | Ocultar seção 'Todos os Apps' no Menu Iniciar |
| `-DisableStartPhoneLink` | Desabilitar integração do Phone Link no Menu Iniciar |
| `-DisableBing` | Desabilitar pesquisa web do Bing e integração do Copilot na pesquisa |
| `-DisableStoreSearchSuggestions` | Desabilitar sugestões de apps da Microsoft Store na pesquisa |
| `-DisableSettings365Ads` | Ocultar anúncios do Microsoft 365 Copilot na Página Inicial do Configurações |
| `-DisableSettingsHome` | Ocultar página 'Inicial' do Configurações |
| `-DisableEdgeAI` | Desabilitar funcionalidades de IA no Microsoft Edge |
| `-DisableChromeAI` | Desabilitar funcionalidades de IA no Google Chrome |
| `-DisablePaintAI` | Desabilitar funcionalidades de IA no Paint |
| `-DisableNotepadAI` | Desabilitar funcionalidades de IA no Notepad |
| `-EnableDarkMode` | Habilitar tema escuro para o sistema e apps |
| `-DisableDragTray` | Desabilitar 'Drag Tray' para compartilhar e mover arquivos |
| `-RevertContextMenu` | Usar estilo clássico de menu de contexto do Windows 10 |
| `-DisableMouseAcceleration` | Desabilitar Melhorar Precisão do Ponteiro (aceleração do mouse) |
| `-DisableStickyKeys` | Desabilitar atalho de teclado das Teclas de Aderência (5x shift) |
| `-DisableWindowSnapping` | Desabilitar snapping de janelas |
| `-DisableSnapAssist` | Desabilitar sugestões de apps ao encaixar janelas |
| `-DisableSnapLayouts` | Ocultar painel de layouts de snap no topo da tela e no botão de maximizar |
| `-HideTabsInAltTab` | Ocultar abas de apps ao encaixar ou pressionar Alt+Tab |
| `-Show3TabsInAltTab` | Mostrar 3 abas de apps ao encaixar ou pressionar Alt+Tab |
| `-Show5TabsInAltTab` | Mostrar 5 abas de apps ao encaixar ou pressionar Alt+Tab |
| `-Show20TabsInAltTab` | Mostrar 20 abas de apps ao encaixar ou pressionar Alt+Tab |
| `-TaskbarAlignLeft` | Alinhar a barra de tarefas à esquerda |
| `-HideSearchTb` | Ocultar ícone de pesquisa da barra de tarefas |
| `-ShowSearchIconTb` | Mostrar ícone de pesquisa na barra de tarefas |
| `-ShowSearchLabelTb` | Mostrar ícone de pesquisa com rótulo na barra de tarefas |
| `-ShowSearchBoxTb` | Mostrar caixa de pesquisa na barra de tarefas |
| `-HideTaskview` | Ocultar botão 'Visualização de tarefas' na barra de tarefas |
| `-DisableWidgets` | Desabilitar widgets na barra de tarefas e tela de bloqueio |
| `-HideChat` | Ocultar ícone do Chat (meet now) na barra de tarefas |
| `-DisableStorageSense` | Desabilitar limpeza automática de disco do Storage Sense |
| `-DisableFastStartup` | Desabilitar inicialização rápida |
| `-DisableBitlockerAutoEncryption` | Desabilitar criptografia automática de dispositivos do BitLocker |
| `-DisableModernStandbyNetworking` | Desabilitar conectividade de rede do Modern Standby |
| `-EnableEndTask` | Mostrar opção 'Finalizar tarefa' no menu de contexto da barra de tarefas |
| `-EnableLastActiveClick` | Habilitar comportamento 'Último clique ativo' para apps da barra de tarefas |
| `-CombineTaskbarAlways` | Sempre combinar botões da barra de tarefas e ocultar rótulos na tela principal |
| `-CombineMMTaskbarAlways` | Sempre combinar botões da barra de tarefas e ocultar rótulos em telas secundárias |
| `-CombineTaskbarWhenFull` | Combinar botões da barra de tarefas e ocultar rótulos quando a barra estiver cheia na tela principal |
| `-CombineMMTaskbarWhenFull` | Combinar botões da barra de tarefas e ocultar rótulos quando a barra estiver cheia em telas secundárias |
| `-CombineTaskbarNever` | Nunca combinar botões da barra de tarefas e mostrar rótulos na tela principal |
| `-CombineMMTaskbarNever` | Nunca combinar botões da barra de tarefas e mostrar rótulos em telas secundárias |
| `-MMTaskbarModeAll` | Mostrar ícones de apps em todas as barras de tarefas |
| `-MMTaskbarModeMainActive` | Mostrar ícones de apps na barra principal e na barra onde a janela está aberta |
| `-MMTaskbarModeActive` | Mostrar ícones de apps apenas na barra de tarefas onde a janela está aberta |
| `-ExplorerToHome` | Alterar a localização padrão que o Explorador de Arquivos abre para 'Inicial' |
| `-ExplorerToThisPC` | Alterar a localização padrão que o Explorador de Arquivos abre para 'Este Computador' |
| `-ExplorerToDownloads` | Alterar a localização padrão que o Explorador de Arquivos abre para 'Downloads' |
| `-ExplorerToOneDrive` | Alterar a localização padrão que o Explorador de Arquivos abre para 'OneDrive' |
| `-ShowKnownFileExt` | Mostrar extensões de arquivo para tipos de arquivo conhecidos |
| `-ShowHiddenFolders` | Mostrar arquivos, pastas e unidades ocultos |
| `-HideDupliDrive` | Ocultar entradas duplicadas de unidades removíveis |
| `-HideHome` | Ocultar 'Inicial' do painel de navegação |
| `-HideGallery` | Ocultar 'Galeria' do painel de navegação |
| `-DisableTransparency` | Desabilitar efeitos de transparência |
| `-DisableAnimations` | Desabilitar animações e efeitos visuais |
| `-DisableUpdateASAP` | Impedir que receba atualizações assim que estiverem disponíveis |
| `-PreventUpdateAutoReboot` | Impedir reinicializações automáticas após atualizações enquanto conectado |
| `-DisableDeliveryOptimization` | Desabilitar compartilhamento de atualizações baixadas com outros PCs |
| `-DisableDeviceAutoAppDownload` | Impedir que o Windows instale automaticamente apps complementares de dispositivos |
| `-ForceRemoveEdge` | Desinstalar Microsoft Edge forçadamente. NÃO RECOMENDADO! |
| `-HideOnedrive` | Ocultar 'OneDrive' do painel de navegação |
| `-Hide3dObjects` | Ocultar pasta 'Objetos 3D' em 'Este Computador' |
| `-HideMusic` | Ocultar pasta 'Músicas' em 'Este Computador' |
| `-AddFoldersToThisPC` | Adicionar pastas comuns de volta à página 'Este Computador' |
| `-HideIncludeInLibrary` | Ocultar opção 'Incluir na biblioteca' no menu de contexto |
| `-HideGiveAccessTo` | Ocultar opção 'Dar acesso a' no menu de contexto |
| `-HideShare` | Ocultar opção 'Compartilhar' no menu de contexto |
| `-DisableBraveBloat` | Desabilitar bloat no navegador Brave (IA, Crypto, etc.) |
| `-EnableWindowsSandbox` | Habilitar Windows Sandbox |
| `-EnableWindowsSubsystemForLinux` | Habilitar Windows Subsystem for Linux |
| `-ShowDriveLettersFirst` | Mostrar letras de unidade antes da etiqueta da unidade |
| `-ShowDriveLettersLast` | Mostrar letras de unidade após a etiqueta da unidade |
| `-ShowNetworkDriveLettersFirst` | Mostrar letras de unidade de rede antes da etiqueta da unidade |
| `-HideDriveLetters` | Ocultar todas as letras de unidade |
| `-StartAllAppsCategory` | Mostrar Todos os Apps em visualização por categoria (Padrão) |
| `-StartAllAppsGrid` | Mostrar Todos os Apps em visualização em grade |
| `-StartAllAppsList` | Mostrar Todos os Apps em visualização em lista |

Consulte [Recursos](Features) para explicações, limitações e arquivos de reversão de cada ajuste.

## Exemplo com ajustes específicos

```powershell
.\Win11Debloat.ps1 -Language pt-BR -DisableTelemetry -DisableBing -DisableSuggestions
```

Revise o resumo antes de confirmar. Não adicione `-Silent` a comandos que ainda não conferiu.
