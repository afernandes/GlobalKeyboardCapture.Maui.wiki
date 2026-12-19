**MAUI 10 · [NuGet 2.6.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.6.0)** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

### Responsabilidades na 2.6.0

`RegistrationCoordinator` administra registros e filas. O despacho e a inspeção compartilham `KeyboardRoutingPlan`. O catálogo consulta `KeyboardBindingIndex` e atualiza o índice quando os atalhos ou sequências mudam. O scanner e o reconhecimento de sequências usam `InputSessionRegistry` para limitar o número de origens ativas.

O serviço delega as consultas a `KeyboardCatalogQueries`. As sessões de sequência compartilham uma definição por registro e criam estado de progresso quando o gesto inicial corresponde. A execução passa por `SequenceActionDispatcher`, que confere a validade da ação antes de chamar o comando.

[Comportamento e exemplos da 2.6.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-6) · [Comportamento e exemplos da 2.5.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-5)

### Responsabilidades na 2.4.0

`CaptureLifecycle` controla a associação e liberação de janelas. `KeyboardSourceId` distingue a janela, plataforma, dispositivo e conexão. `KeyboardFilterIntersection` combina filtros herdados. `TemporaryCaptureCoordinator` arbitra pedidos de gesto e calibração. `ScannerProfileArbitrator` resolve quadros concorrentes. [Guia da versão 2.4.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-4).

### Roteamento e reconhecimento

ScopeRouter seleciona as rotas. InputInterruptionCoordinator coordena as interrupções e AsyncHandlerCoordinator acompanha a conclusão das filas. BarcodeRecognizer organiza os resultados por quadro e ScannerSelection cruza os filtros dos perfis e dos escopos.

## Da tecla física à ação

```text
Janela / Activity / GCKeyboard
  └─ IPlatformKeyHandler → KeyEventArgs
       └─ KeyHandlerService → captura, escopos e filtros
            └─ lista ordenada → ShouldHandle
                 ├─ IKeyHandler → HandleKey → Handled
                 └─ IAsyncKeyHandler → cópia → HandleKeyAsync
```

O serviço atualiza a lista ordenada somente quando os registros mudam e chama os handlers fora dele. A prioridade maior vem primeiro. Empates preservam a ordem de registro. O descarte evita novas entregas pelo registro, mas não deve ser usado como garantia de cancelamento de trabalho já iniciado.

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

Cada registro possui uma fila serial limitada por `AsyncQueueCapacity` (256 por padrão). Registros distintos podem executar em paralelo. Quando a fila está cheia, o evento mais novo é descartado. Suspensão, remoção e descarte solicitam cancelamento e eliminam pendências. O método `KeyHandlerService.DisposeAsync()` aguarda os workers, inclusive durante remoção concorrente. Nunca o aguarde dentro do próprio worker.

Evite I/O bloqueante, reflexão, formatação e acesso direto à interface no callback. Para reservar a tecla e consultar uma API, decida no handler síncrono e encaminhe somente o comando necessário ao fluxo assíncrono do app.

### Organização interna da 2.1

O `HandlerRegistry` mantém a ordem dos registros. O `KeyboardEventPipeline` restaura janela, plataforma, dispositivo e foco entre handlers. O `PlatformViewRegistry` acompanha a validade das operações por janela. Os reconhecedores ficam em `Features/Barcode`, `Features/Hotkeys` e `Features/Sequences`. Os namespaces públicos permanecem os mesmos.

---

← [Escopos e janelas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Escopos)　 ·　 [Plataformas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Plataformas) →
