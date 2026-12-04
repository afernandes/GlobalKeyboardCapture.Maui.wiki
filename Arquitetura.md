**MAUI 10 · código 2.0.0** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

## Da tecla física à ação

```text
Janela / Activity / GCKeyboard
  └─ IPlatformKeyHandler → KeyEventArgs
       └─ KeyHandlerService → captura, escopos e filtros
            └─ lista ordenada → ShouldHandle
                 ├─ IKeyHandler → HandleKey → Handled
                 └─ IAsyncKeyHandler → cópia → HandleKeyAsync
```

O serviço mantém uma fotografia dos registros sob bloqueio e chama os handlers fora dele. A prioridade maior vem primeiro. Empates preservam a ordem de registro. O descarte evita novas entregas pelo registro, mas não deve ser usado como garantia de cancelamento de trabalho já iniciado.

### Handler síncrono

Use este padrão se precisar decidir na hora se uma tecla deve ser consumida. Em `CancelHandler.cs`, a ação recebe apenas o comando reconhecido.

```csharp
using GlobalKeyboardCapture.Maui.Core.Interfaces;
using GlobalKeyboardCapture.Maui.Core.Models;
using Microsoft.Maui.ApplicationModel;

public sealed class CancelHandler(Action cancel) : IKeyHandler
{
    private static readonly KeyGesture Escape = new(KeyboardKey.Escape);

    public bool ShouldHandle(KeyEventArgs key) =>
        key.EventType == KeyboardEventType.KeyDown &&
        !key.IsRepeat && Escape.Matches(key);

    public void HandleKey(KeyEventArgs key)
    {
        key.Handled = true;
        MainThread.BeginInvokeOnMainThread(cancel);
    }
}
```

Registre a instância com `scope.RegisterHandler(new CancelHandler(cancel), priority: 80)`. Com `StopOnHandled = true`, o serviço interrompe a lista após um handler marcar o evento. O efeito no controle nativo depende da [plataforma](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Plataformas).

### Handler assíncrono

Implemente `IAsyncKeyHandler` com `ShouldHandle(KeyEventArgs)` e `ValueTask HandleKeyAsync(KeyEventArgs, CancellationToken)`. O predicado ainda executa no caminho de entrada. O processamento recebe uma cópia independente. Alterar `Handled` nessa cópia não muda a propagação.

Na revisão documentada, o serviço agenda trabalho com `Task.Run`. Eventos podem terminar fora de ordem. Respeite o token de cancelamento do serviço e serialize operações no consumidor se a ordem importar. Evite I/O bloqueante, reflexão, formatação e acesso direto à interface no callback. Para reservar a tecla e consultar uma API, decida no handler síncrono e encaminhe somente o comando necessário ao fluxo assíncrono do app.

---

← [Escopos e janelas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Escopos)　 ·　 [Plataformas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Plataformas) →
