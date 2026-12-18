**MAUI 10 · [NuGet 2.4.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.4.0)** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

**Desde a 2.2.0** · [Contratos de leitura, escopos e XAML](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-2)

## Referência rápida · 2.4.0

### Novos contratos da 2.4.0

| Contrato | Uso |
| --- | --- |
| `IKeyboardShortcutProfiles` | Valide, ative e exporte um perfil de esquema 1. |
| `IKeyboardBindingCatalog` | Consulte conflitos por origem e prefixos de sequências. |
| `IKeyboardHealth` | Consulte contagens e horários UTC sem conteúdo digitado. |
| `ScannerMatchPolicy` | Defina a política de resolução de perfis concorrentes. |
| `TemporaryCapturePolicy` | Defina o tratamento de pedidos simultâneos de gesto e calibração. |
| `KeyboardActionDispatcher.TryDispatch` | Verifique se o agendador aceitou a ação. A execução ainda pode depender de uma condição. |

[Guia da versão 2.4.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-4)

### Novos contratos da 2.3.0

| Tipo ou membro | Uso |
|---|---|
| [IKeyboardShortcutService](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Features/Shortcuts/IKeyboardShortcutService.cs) | Consultar e alterar o catálogo compartilhado. A aplicação armazena a cópia exportada. |
| [KeyGestureReader](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Features/Shortcuts/KeyGestureReader.cs) | Aguardar uma tecla e consultar o status, a combinação e a posição física. |
| [ScannerCalibrationService](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Features/Calibration/ScannerCalibrationService.cs) | Coletar amostras e sugerir um perfil para validação. |
| [KeyboardRoutingMode](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Xaml/KeyboardRoutingMode.cs) | Definir o alcance de um comando XAML por meio de RoutingMode. |
| [KeyboardScopeExtensions.RegisterHandlers](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Capture/KeyboardScopeExtensions.cs) | Publicar um lote e remover os novos registros com um token. |
| [IContextualResettableKeyHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/IContextualResettableKeyHandler.cs) | Consultar a causa da interrupção e as origens afetadas. |

[Veja os exemplos compiláveis e os padrões de configuração](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-3).

### Configuração em AddKeyboardHandling

| Opção | Padrão | Quando alterar |
|---|---|---|
| ScopeInterruption | ResetPartialInput | Preservar o progresso em mudanças de rota quando o fluxo exigir |
| Shortcuts | Catálogo vazio | Associar identificadores a gestos padrão |
| FocusPolicy | Always | Ignorar editores reconhecidos no Windows e Android |
| IncludeSensitiveDiagnosticData | false | Investigar dados de teste com consentimento |
| AsyncQueueCapacity | 256 | Limitar pendências por registro de IAsyncKeyHandler |
| StopOnHandled | false | Impedir que handlers seguintes também atuem |
| CaptureKeyUp | false | Observar soltura em handler próprio |
| AllowKeyRepeat | false | Permitir ações contínuas com tecla mantida |
| EnableDiagnostics / EnableMetrics | false / false | Investigar eventos / medir o fluxo |
| SequenceOverlapPolicy | ExecuteImmediately | Resolver prefixos de comandos |
| KeyboardLayoutTranslator | null | Traduzir posições físicas no Apple |
| BarcodeProfiles | Lista vazia | Definir enquadramento e dispositivo por leitor |
| BarcodeTimeout / MinBarcodeLength / MaxBarcodeLength | 100 ms / 5 / 4096 | Ajustar o perfil implícito |

### Escolher a API de captura

| Necessidade | API | Duração |
| --- | --- | --- |
| Aguardar uma leitura | `BarcodeReader.ReadAsync(timeout, token)` | Até o primeiro resultado ou fim da sessão |
| Receber leituras em série | `BarcodeReader.ReadAllAsync(token, capacity: 64)` | Até cancelamento, interrupção, sobrecarga ou saída da enumeração |
| Isolar um diálogo | `CreateChildScope("Dialog", CaptureScopeMode.Exclusive)` | Até desativar ou descartar o escopo |
| Associar atalhos à página | `Keyboard.Bindings` | Enquanto a página estiver carregada e ativa |
| Consultar atalhos | `KeyHandlerService.GetRegisteredBindings()` | Cópia dos vínculos ativos no momento da consulta |

### Ler um evento

- `Key`, `Character` e `Modifiers` descrevem a entrada lógica. Para preferências digitadas pelo usuário, valide com `KeyGesture.TryParse`. Para eventos, use `TryFromEvent` ou `Matches`.
- `EventType`, `RepeatCount`, `IsRepeat` e `Location` distinguem fase, repetição e posição quando disponíveis.
- `Platform`, `Device`, `NativeKeyCode`, `NativeScanCode` e `NativeFlags` ajudam a investigar diferenças de mapeamento. Evite guardar `PlatformEvent` após o callback.
- `Handled` comunica a decisão síncrona. Veja [propagação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Plataformas) e [ordem de execução](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Arquitetura).

### Índice de tipos e assinaturas

Importe o namespace indicado acima de cada grupo. Os links abrem o código e os comentários XML da revisão usada nos exemplos. Na DI, o serviço de captura é singleton. Os três handlers prontos são transientes. Configure e registre a mesma instância.

#### GlobalKeyboardCapture.Maui.Configuration

[KeyboardPageScope](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Configuration/KeyboardPageScope.cs) · [KeyboardHandlerFactory](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Configuration/KeyboardHandlerFactory.cs) · [BarcodeScannerProfile](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Configuration/BarcodeScannerProfile.cs) · [KeyHandlerOptions](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Configuration/KeyHandlerOptions.cs) · [MauiAppBuilderExtensions](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Configuration/MauiAppBuilderExtensions.cs) · [ServiceCollectionExtensions](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Configuration/ServiceCollectionExtensions.cs)

#### GlobalKeyboardCapture.Maui.Core.Execution

[CaptureScopeMode](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Capture/CaptureScopeMode.cs) · [KeyboardScopeExtensions](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Capture/KeyboardScopeExtensions.cs)

[GlobalHotkeyExtensions](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/GlobalHotkeyExtensions.cs) · [IKeyBindingProvider](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/IKeyBindingProvider.cs) · [IKeyboardBindingInspector](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/IKeyboardBindingInspector.cs) · [IKeyboardCaptureStateProvider](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/IKeyboardCaptureStateProvider.cs) · [IKeyboardDeviceService](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/IKeyboardDeviceService.cs) · [IKeyboardDispatcher](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/IKeyboardDispatcher.cs) · [IResettableKeyHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/IResettableKeyHandler.cs) · [KeyBinding](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/KeyBinding.cs) · [KeyboardActionDispatcher](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/KeyboardActionDispatcher.cs) · [KeyboardActionError](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/KeyboardActionError.cs) · [KeyboardBindingConflict](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/KeyboardBindingConflict.cs) · [KeyboardCapabilities](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/KeyboardCapabilities.cs) · [KeyboardCaptureState](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/KeyboardCaptureState.cs) · [KeyboardConcurrencyPolicy](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/KeyboardConcurrencyPolicy.cs) · [KeyboardFocusKind](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/KeyboardFocusKind.cs) · [KeyboardFocusPolicy](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/KeyboardFocusPolicy.cs) · [KeyboardRecorder](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/KeyboardRecorder.cs) · [KeyboardRecordingEntry](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/KeyboardRecordingEntry.cs) · [MainThreadKeyboardDispatcher](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/MainThreadKeyboardDispatcher.cs) · [ScanRejection](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/ScanRejection.cs) · [ScanRejectionReason](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/ScanRejectionReason.cs)

#### GlobalKeyboardCapture.Maui.Core.Interfaces

[IAsyncKeyHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Interfaces/IAsyncKeyHandler.cs) · [IGlobalHotkeyService](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Interfaces/IGlobalHotkeyService.cs) · [IKeyHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Interfaces/IKeyHandler.cs) · [IKeyHandlerService](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Interfaces/IKeyHandlerService.cs) · [IKeyboardCaptureScope](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Interfaces/IKeyboardCaptureScope.cs) · [IKeyboardLayoutTranslator](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Interfaces/IKeyboardLayoutTranslator.cs) · [ILifecycleHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Interfaces/ILifecycleHandler.cs) · [IPlatformKeyHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Interfaces/IPlatformKeyHandler.cs)

#### GlobalKeyboardCapture.Maui.Core.Models

[BarcodeScanResult](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/BarcodeScanResult.cs) · [KeyEventArgs](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeyEventArgs.cs) · [KeyGesture](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeyGesture.cs) · [KeyLocation](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeyLocation.cs) · [KeyModifiers](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeyModifiers.cs) · [KeySequenceProgress](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeySequenceProgress.cs) · [KeyboardDeviceFilter](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeyboardDeviceFilter.cs) · [KeyboardDeviceInfo](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeyboardDeviceInfo.cs) · [KeyboardDiagnosticEventArgs](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeyboardDiagnosticEventArgs.cs) · [KeyboardEventType](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeyboardEventType.cs) · [KeyboardKey](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeyboardKey.cs) · [KeyboardLayoutTranslationContext](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeyboardLayoutTranslationContext.cs) · [KeyboardPlatform](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/KeyboardPlatform.cs) · [SequenceOverlapPolicy](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Models/SequenceOverlapPolicy.cs)

#### GlobalKeyboardCapture.Maui.Core.Services

[KeyHandlerService](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Capture/KeyHandlerService.cs) · [KeyboardLayoutTranslationCache](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Services/KeyboardLayoutTranslationCache.cs) · [KeyboardMetrics](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Services/KeyboardMetrics.cs)

#### GlobalKeyboardCapture.Maui.Handlers

[BarcodeReader](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Features/Barcode/BarcodeReader.cs) · [BarcodeReadStatus](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Features/Barcode/BarcodeReadStatus.cs) · [BarcodeReadResult](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Features/Barcode/BarcodeReadResult.cs)

[BarcodeHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Features/Barcode/BarcodeHandler.cs) · [HotkeyHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Features/Hotkeys/HotkeyHandler.cs) · [KeySequenceHandler](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Features/Sequences/KeySequenceHandler.cs)

#### GlobalKeyboardCapture.Maui.Xaml

[Keyboard](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Xaml/Keyboard.cs) · [KeyboardBinding](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Xaml/KeyboardBinding.cs)

### Interrupção por foco

A propriedade `KeyHandlerOptions.FocusInterruption` usa [FocusInterruptionPolicy](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/GlobalKeyboardCapture.Maui/Core/Execution/FocusInterruptionPolicy.cs). Consulte o [exemplo com leitor](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Fluxos#interrupção-por-foco).

---

← [Dispositivos e layouts](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Dispositivos)　 ·　 [Diagnóstico e métricas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Diagnostico) →
