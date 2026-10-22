# Contribuir com o Win11Debloat

Você pode ajudar testando a versão em português, corrigindo traduções, melhorando a documentação e propondo alterações de código.

## Preparar uma contribuição

1. Faça um fork do [projeto](https://github.com/walmirramos/Win11Debloat).
2. Clone seu fork e crie uma branch para a alteração.
3. Faça uma alteração de escopo claro.
4. Execute os testes relevantes e abra um pull request explicando o resultado esperado e como validou a mudança.

## Testes

No Windows PowerShell, na pasta do repositório:

```powershell
.\Scripts\Run-Tests.ps1
```

Se o Pester 5 não estiver instalado, o script oferece a opção `-Bootstrap` para instalar a dependência antes de testar. Os testes não substituem a revisão do comportamento real no Windows; faça testes de aplicação em um ambiente preparado para isso.

## Traduções

Os catálogos ficam em `Config/Languages/pt-BR`. Preserve as chaves, os parâmetros, os identificadores de aplicativos e os marcadores como `{0}` e `{1}`. Altere apenas os textos correspondentes.

## Documentação e licença

Mantenha os links de ajuda atualizados e descreva as limitações de cada recurso. Esta versão deriva de [Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat); a licença MIT e os avisos de direitos autorais originais devem acompanhar as cópias e distribuições.
