**MAUI 10 · código 2.0.0** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

## Referência rápida · 2.0.0

### Configuração em AddKeyboardHandling

| Opção | Padrão | Quando alterar |
|---|---|---|
| StopOnHandled | false | Impedir que handlers seguintes também atuem |
| CaptureKeyUp | false | Observar soltura em handler próprio |
| AllowKeyRepeat | false | Permitir ações contínuas com tecla mantida |
| EnableDiagnostics / EnableMetrics | false / false | Investigar eventos / medir o fluxo |
| SequenceOverlapPolicy | ExecuteImmediately | Resolver prefixos de comandos |
| KeyboardLayoutTranslator | null | Traduzir posições físicas no Apple |
| BarcodeProfiles | Lista vazia | Definir enquadramento e dispositivo por leitor |
| BarcodeTimeout / MinBarcodeLength / MaxBarcodeLength | 100 ms / 5 / 4096 | Ajustar o perfil implícito |

### Ler um evento

- `Key`, `Character` e `Modifiers` descrevem a entrada lógica. Para preferências digitadas pelo usuário, valide com `KeyGesture.TryParse`. Para eventos, use `TryFromEvent` ou `Matches`.
- `EventType`, `RepeatCount`, `IsRepeat` e `Location` distinguem fase, repetição e posição quando disponíveis.
- `Platform`, `Device`, `NativeKeyCode`, `NativeScanCode` e `NativeFlags` ajudam a investigar diferenças de mapeamento. Evite guardar `PlatformEvent` após o callback.
- `Handled` comunica a decisão síncrona. Veja [propagação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Plataformas) e [ordem de execução](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Arquitetura).

### Índice de tipos e assinaturas

Importe o namespace indicado acima de cada grupo. Os links abrem o código e os comentários XML da revisão usada nos exemplos. Na DI, o serviço de captura é singleton. Os três handlers prontos são transientes. Configure e registre a mesma instância.

#### GlobalKeyboardCapture.Maui.Configuration

[BarcodeScannerProfile](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Configuration/BarcodeScannerProfile.cs) · [KeyHandlerOptions](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Configuration/KeyHandlerOptions.cs) · [MauiAppBuilderExtensions](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Configuration/MauiAppBuilderExtensions.cs) · [ServiceCollectionExtensions](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Configuration/ServiceCollectionExtensions.cs)

#### GlobalKeyboardCapture.Maui.Core.Interfaces

[IAsyncKeyHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Interfaces/IAsyncKeyHandler.cs) · [IGlobalHotkeyService](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Interfaces/IGlobalHotkeyService.cs) · [IKeyHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Interfaces/IKeyHandler.cs) · [IKeyHandlerService](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Interfaces/IKeyHandlerService.cs) · [IKeyboardCaptureScope](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Interfaces/IKeyboardCaptureScope.cs) · [IKeyboardLayoutTranslator](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Interfaces/IKeyboardLayoutTranslator.cs) · [ILifecycleHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Interfaces/ILifecycleHandler.cs) · [IPlatformKeyHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Interfaces/IPlatformKeyHandler.cs)

#### GlobalKeyboardCapture.Maui.Core.Models

[BarcodeScanResult](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/BarcodeScanResult.cs) · [KeyEventArgs](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeyEventArgs.cs) · [KeyGesture](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeyGesture.cs) · [KeyLocation](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeyLocation.cs) · [KeyModifiers](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeyModifiers.cs) · [KeySequenceProgress](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeySequenceProgress.cs) · [KeyboardDeviceFilter](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeyboardDeviceFilter.cs) · [KeyboardDeviceInfo](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeyboardDeviceInfo.cs) · [KeyboardDiagnosticEventArgs](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeyboardDiagnosticEventArgs.cs) · [KeyboardEventType](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeyboardEventType.cs) · [KeyboardKey](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeyboardKey.cs) · [KeyboardLayoutTranslationContext](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeyboardLayoutTranslationContext.cs) · [KeyboardPlatform](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/KeyboardPlatform.cs) · [SequenceOverlapPolicy](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Models/SequenceOverlapPolicy.cs)

#### GlobalKeyboardCapture.Maui.Core.Services

[KeyHandlerService](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Services/KeyHandlerService.cs) · [KeyboardLayoutTranslationCache](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Services/KeyboardLayoutTranslationCache.cs) · [KeyboardMetrics](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Core/Services/KeyboardMetrics.cs)

#### GlobalKeyboardCapture.Maui.Handlers

[BarcodeHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Handlers/BarcodeHandler.cs) · [HotkeyHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Handlers/HotkeyHandler.cs) · [KeySequenceHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui/Handlers/KeySequenceHandler.cs)

---

← [Dispositivos e layouts](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Dispositivos)　 ·　 [Diagnóstico e métricas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Diagnostico) →
