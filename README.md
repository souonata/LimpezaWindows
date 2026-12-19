# 🧹 Limpeza Windows

Aplicativo gratuito e de código aberto para Windows 10 e 11 (64 bits) que remove arquivos
temporários, logs e sobras antigas do Windows, na hora ou num ciclo automático.
Interface em português, italiano e sueco. Criado por [engnata.eu](https://engnata.eu).

**Download e explicação de cada pasta limpa:** <https://engnata.eu/limpeza/limpeza.html>

## O que ele faz

- Lista cada pasta com o que seria removido, quantos arquivos são e quanto a pasta ocupa,
  antes de apagar qualquer coisa. Você desmarca o que não quiser limpar.
- Por padrão só remove arquivos que já têm alguns dias; arquivos em uso são ignorados e
  junções (atalhos para outras pastas) nunca são seguidas.
- Limpeza automática pelo Agendador de Tarefas do Windows (diária a anual), que pode ser
  adiada ou desativada.
- Em discos rígidos (HD), pergunta antes de desfragmentar. SSDs nunca são desfragmentados.
- Grava um registro de texto de cada limpeza.

A lista completa do que é limpo está em `Motor.Alvos()`, em [LimpezaWindows.cs](LimpezaWindows.cs).
O que **não** é tocado: Lixeira, Downloads, Documentos, Área de Trabalho, fotos, navegadores,
registro do Windows, pontos de restauração e `Windows.old`.

## Instalar e desinstalar

O mesmo arquivo `LimpezaWindows-Setup.exe` é o instalador e o programa. Ao abri-lo, escolha o
idioma e confirme. A instalação copia o programa para `C:\Program Files\LimpezaWindows`, cria
um atalho no menu Iniciar, uma tarefa agendada e as preferências em
`HKLM\SOFTWARE\EngNata\LimpezaWindows`, e avisa sobre tudo isso antes de começar.

Para remover: Configurações → Aplicativos → Aplicativos instalados → Limpeza Windows →
Desinstalar. A desinstalação apaga também a tarefa agendada, as preferências e os registros.

## Compilar

Não há dependências: o programa usa só o .NET Framework 4.x que já vem com o Windows e é
compilado pelo `csc.exe` dele (C# 5).

```powershell
.\test.ps1           # testes do motor e da agenda, numa pasta descartável
.\build.ps1 -Teste   # %TEMP%\LimpezaWindows-teste.exe, sem pedir administrador
.\build.ps1          # dist\LimpezaWindows-Setup.exe, o instalador
```

A versão fica no arquivo [VERSION](VERSION). Cada versão publicada é compilada pelo
GitHub Actions ([build.yml](.github/workflows/build.yml)) a partir de uma tag `vX.Y.Z`.

O código é comentado para quem nunca programou: comece pelo topo de
[LimpezaWindows.cs](LimpezaWindows.cs).

## Privacidade

O Limpeza Windows não usa a internet. Ele não coleta nem envia dados.

This program will not transfer any information to other networked systems unless
specifically requested by the user or the person installing or operating it.

## Code signing policy

Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org)

- Committers and reviewers: [souonata](https://github.com/souonata)
- Approvers: [souonata](https://github.com/souonata)

Every release is built from this repository by [GitHub Actions](.github/workflows/build.yml)
and each signing request is approved manually. Only binaries built from the source code in
this repository are signed.

Privacy: see the section above. The program makes no network connections.

## Licença

[MIT](LICENSE) © 2026 Engenharia NATA (engnata.eu)
