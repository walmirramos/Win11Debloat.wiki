# Como usar

## Baixar e iniciar

1. [Baixe a versão em português](https://github.com/walmirramos/Win11Debloat/archive/refs/heads/traducao-pt-br.zip).
2. Extraia todo o ZIP para uma nova pasta.
3. Abra a pasta extraída e execute `Run.bat`.
4. Confirme a solicitação de administrador.
5. Confira o usuário de destino, selecione as opções desejadas e revise o resumo antes de aplicar.

Abrir a interface não aplica os ajustes automaticamente. Você pode consultar os botões **(?)** antes de selecionar as opções.

## Executar pelo Windows PowerShell

Use o **Windows PowerShell 5.1**, aberto como administrador, na pasta extraída:

```powershell
.\Win11Debloat.ps1 -Language pt-BR
```

Caso a política de execução bloqueie o arquivo, o iniciador `Run.bat` já utiliza uma configuração de execução restrita ao processo. Ele não muda permanentemente a política do Windows.

## Escolher o idioma

Na primeira execução desta versão, o idioma inicial é pt-BR. Uma preferência salva tem prioridade. Para alterá-la, abra **Opções → Configurações → Idioma** e escolha português brasileiro. O parâmetro `-Language pt-BR` permite escolher o idioma na inicialização.

## Escolher as alterações

- **Aplicativos:** confira a seleção e o escopo de remoção.
- **Ajustes do sistema:** passe o mouse sobre as opções e clique em **(?)** para consultar a [ajuda dos recursos](Features).
- **Revisão:** confira o resumo antes de aplicar e aguarde a conclusão. Algumas alterações exigem reinicialização.

Veja também: [Configurações padrão](Default-Settings), [linha de comando](Command-line-Interface) e [restaurar alterações](Reverting-Changes).
