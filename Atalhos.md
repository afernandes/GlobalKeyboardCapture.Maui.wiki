**MAUI 10 · [NuGet 2.6.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.6.0)** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

### Recursos da versão 2.6.0

Use `PreviewImport` e valide os vínculos externos antes de chamar `TryApply`. Se a revisão mudou, apresente uma nova prévia. [Exemplos e limites](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-6)

### Recursos da versão 2.5.0

Exporte os atalhos com `KeyboardShortcutJson.Serialize`. Para restaurar o conjunto de forma atômica, chame `TryActivateJson` e confira `Issues` antes de atualizar a tela. [Guia da versão 2.5.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-5)

### Personalização por usuário

Associe o comando a um ShortcutId estável. Para trocar de usuário, use `IKeyboardShortcutProfiles.TryActivate`. Se houver conflitos, confira `Issues`. Use `TryImport` apenas para uma atualização parcial. [Guia da versão 2.4.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-4).

**Desde a 2.2.0** · [Como vincular comandos diretamente no XAML](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-2)

## Escolha o alcance do comando

### Dentro do aplicativo

Injete `HotkeyHandler`, registre o handler no serviço ou no escopo da tela e associe o gesto a uma ação curta. O método abaixo recebe uma ação de interface e devolve o registro do gesto. Importe `GlobalKeyboardCapture.Maui.Core.Models`, `.Handlers` e `Microsoft.Maui.ApplicationModel`.

```csharp
static IDisposable BindSave(HotkeyHandler hotkeys, Action save) =>
    hotkeys.RegisterHotkey(
        new KeyGesture('S', KeyModifiers.Control),
        () => MainThread.BeginInvokeOnMainThread(save));
```

O token da ação e o registro do handler têm funções diferentes. Descartar o primeiro remove apenas Ctrl+S. Descartar o segundo tira a instância inteira do fluxo. Para inspecionar os comandos, use `RegisteredHotkeys` e `HotkeyCount`. Um token antigo não apaga uma substituição mais recente.

| Entrada | Uso |
|---|---|
| `new KeyGesture(KeyboardKey.Escape)` | Tecla nomeada |
| `KeyModifiers.Control \| KeyModifiers.Shift` | Combinação de modificadores em C# |
| `"Shift+Control+S"` | Forma canônica `Ctrl+Shift+S` |
| `Command`, `Windows`, `Return`, `Escape` | Aliases de `Win`, `Win`, `Enter`, `Esc` |

A ordem de serialização é **Ctrl+Alt+Shift+Win**. Use `KeyGesture.ToString()` para persistir o gesto. Para Ctrl+K seguido de Ctrl+C, use [sequências](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Sequencias).

### Fora do aplicativo · Windows

Injete `IGlobalHotkeyService` de `Core.Interfaces`. Tente registrar depois que houver uma janela nativa anexada. O Windows reserva a combinação via `RegisterHotKey` e entrega `WM_HOTKEY`.

```csharp
static IDisposable? BindGlobal(IGlobalHotkeyService service, Action activate)
{
    if (!service.IsSupported || !service.IsAttached)
        return null;

    return service.RegisterHotkey(
        "Ctrl+Alt+G",
        () => MainThread.BeginInvokeOnMainThread(activate),
        suppressRepeat: true);
}
```

Se retornar `null`, diferencie plataforma sem suporte de janela ainda indisponível. Se houver `InvalidOperationException`, confira a exceção interna e ofereça outra combinação. Guarde o token enquanto o comando estiver ativo. `ClearHotkeys()` remove todos os registros do serviço.

**Teste** com outro aplicativo em primeiro plano e repita depois de descartar o token. Só o primeiro teste deve acionar o comando. Evite combinações reservadas e permita desativar o atalho.

### Comandos e repetição

Use `RegisterCommand("F2", viewModel.SearchCommand)` para consultar CanExecute antes de consumir a tecla. Para chamar um método com CancellationToken e retorno Task, use `RegisterHotkeyAsync("F5", viewModel.RefreshAsync, KeyboardConcurrencyPolicy.IgnoreWhileRunning)`. Guarde os tokens durante a vida do comando e observe `Execution.Failed`.

Consulte [as cinco políticas de execução](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Fluxos). Para distinguir o Enter numérico, registre `new KeyBinding(KeyGesture.Parse("Enter"), KeyLocation.Numpad)`. Uma localização específica precede o mesmo gesto genérico.

### Falha ao reagendar

Em `Queue` e `KeepLatest`, se o dispatcher rejeitar o reagendamento, o handler descarta as pendências e informa a falha em `Execution.Failed`. A próxima entrada pode iniciar outra operação. Evite repetir automaticamente comandos com efeitos externos.

---

← [Migração da 1.x](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Migracao)　 ·　 [Sequências de teclas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Sequencias) →
