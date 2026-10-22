# Automação

Os parâmetros permitem integrar o programa a scripts de configuração e ao Agendador de Tarefas. Primeiro teste a seleção de forma interativa; automatize apenas configurações que você já revisou.

## Executar uma configuração exportada

```powershell
.\Win11Debloat.ps1 -Language pt-BR -Config "C:\Configuracoes\Win11Debloat.json"
```

Veja [Importar e exportar configurações](Importing-&-Exporting-Configuration). A opção `-Silent` elimina as confirmações interativas; ao adicioná-la, as alterações selecionadas poderão ser aplicadas sem nova pergunta.

## Executar em processo separado

Exemplo para uma cópia local em `C:\Win11Debloat`:

```powershell
Start-Process powershell.exe -WindowStyle Hidden -Verb RunAs -ArgumentList '-NoProfile -ExecutionPolicy Bypass -File "C:\Win11Debloat\Win11Debloat.ps1" -Language pt-BR -RunDefaults -Silent'
```

Esse exemplo aplica as configurações padrão sem confirmação. A elevação de administrador continua sujeita ao controle de conta de usuário do Windows.

## Agendador de Tarefas

1. Abra o Agendador de Tarefas e crie uma tarefa para o objetivo desejado.
2. Escolha o gatilho apropriado, por exemplo ao entrar na conta.
3. Na ação **Iniciar um programa**, informe `powershell.exe`.
4. Nos argumentos, informe o caminho do script e os parâmetros revisados:

```text
-NoProfile -ExecutionPolicy Bypass -File "C:\Win11Debloat\Win11Debloat.ps1" -Language pt-BR -Config "C:\Configuracoes\Win11Debloat.json" -Silent
```

5. Nas propriedades, confira a conta e a opção de executar com os privilégios necessários.
6. Teste a tarefa e confira o resultado e os registros.

Use uma cópia local conhecida. Não configure uma execução repetida se o seu objetivo exige aplicar os ajustes apenas uma vez.

[Lista de parâmetros](Command-line-Interface) · [Configurações padrão](Default-Settings)
