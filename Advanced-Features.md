# Recursos avançados

## Substituir os aplicativos fixados no Menu Iniciar

O programa pode substituir a organização dos aplicativos fixados usando um arquivo `start2.bin` de modelo. Organize os itens em uma instalação compatível do Windows 11 e copie o arquivo de:

```text
%localappdata%\Packages\Microsoft.Windows.StartMenuExperienceHost_cw5n1h2txyewy\LocalState\
```

Use um arquivo válido de uma instalação com build 22621 ou posterior. Um modelo inválido pode restaurar o layout padrão ou causar problemas.

```powershell
.\Win11Debloat.ps1 -Language pt-BR -ReplaceStart "C:\Modelos\start2.bin"
```

`-ReplaceStartAllUsers` seleciona a substituição para todos os usuários conforme o suporte do programa. Confira o escopo antes de aplicar. Para recuperar um backup, consulte [Restaurar alterações](Reverting-Changes).

## Aplicar ajustes a outro usuário

Na interface, escolha **Outro usuário** e informe o nome da conta. Essa conta deve ter entrado no Windows pelo menos uma vez para que seu perfil exista.

```powershell
.\Win11Debloat.ps1 -Language pt-BR -User "NomeDoUsuario"
```

A seleção de usuário dos ajustes não determina, por si só, o escopo da remoção de aplicativos. Confira a opção de destino da remoção ou use `-AppRemovalTarget`:

```powershell
.\Win11Debloat.ps1 -Language pt-BR -RemoveApps -AppRemovalTarget "NomeDoUsuario"
```

## Modo Sysprep

O parâmetro `-Sysprep` permite aplicar ajustes ao perfil padrão para novas contas. Algumas alterações só aparecem depois do primeiro login e de sair e entrar novamente. Nesta versão, o modo Sysprep não é compatível com Windows 10.

```powershell
.\Win11Debloat.ps1 -Language pt-BR -Sysprep
```

## Modo de Auditoria do Windows

Na preparação de imagens do Windows, o modo de Auditoria permite executar o programa antes da criação das contas finais. Na tela de configuração inicial (OOBE), a combinação **Ctrl+Shift+F3** inicia esse modo. Execute o Windows PowerShell como administrador e use o parâmetro `-Sysprep`. Depois, conclua o processo de preparação da imagem adequado ao seu ambiente.

Consulte a [documentação da Microsoft sobre o modo de Auditoria](https://learn.microsoft.com/pt-br/windows-hardware/manufacture/desktop/boot-windows-to-audit-mode-or-oobe?view=windows-11).
