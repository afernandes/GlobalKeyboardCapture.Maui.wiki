**MAUI 10 · [NuGet 2.6.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.6.0)** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

### Recursos da versão 2.6.0

Com `AllowMatchingDescriptor`, o ID selecionado permanece prioritário até a desconexão. Trate `AmbiguousDevice` solicitando uma nova seleção. [Exemplos e limites](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-6)

### Recursos da versão 2.5.0

Com ID explícito, `RequireSameConnection` interrompe a captura se o dispositivo estiver ausente. Para aceitar reconexões por descritor, confirme se ele é estável e exclusivo. [Guia da versão 2.5.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-5)

## Separar leitor e teclado

Use `KeyboardDeviceFilter` no escopo para restringir todo o grupo ou no registro para restringir uma ação. Os critérios dos dois filtros precisam ser satisfeitos ao mesmo tempo.

```csharp
static IKeyboardCaptureScope OpenScanner(
    IKeyHandlerService keyboard, BarcodeHandler scanner, int deviceId)
{
    var external = new KeyboardDeviceFilter(
        isExternal: true, platform: KeyboardPlatform.Android);
    var scope = keyboard.CreateScope(external, "Leitor externo");
    scope.RegisterHandler(scanner, new KeyboardDeviceFilter(deviceId: deviceId));
    return scope;
}
```

1. Observe uma leitura sintética com [diagnóstico](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Diagnostico) sem filtro.
2. Confira `Device?.Id`, origem externa ou virtual e descritor. O Android costuma fornecer mais detalhes. A comparação de `Descriptor` ignora maiúsculas e minúsculas.
3. Aplique o filtro e teste também o teclado interno. Desconecte e reconecte o leitor antes de assumir que o ID persiste.

Se `Device` for nulo, um critério de dispositivo rejeita o evento. Filtrar apenas por `Platform` continua possível. IDs e descritores ajudam no roteamento, mas não autenticam o equipamento.

## Posição física e símbolo no Apple

`NativeKeyCode` indica a posição USB HID. O mapa padrão de símbolos segue o layout americano. Para ABNT2 ou ISO, o aplicativo pode fornecer um `IKeyboardLayoutTranslator`.

```text
UIKit UIPress.Key → código + modificadores + texto → cache
GCKeyboard → consulta ao cache → caractere traduzido ou mapa US
```

Compartilhe uma instância de `KeyboardLayoutTranslationCache` entre o coletor UIKit e `options.KeyboardLayoutTranslator`. O coletor chama `SetTranslation` e não deve emitir um segundo evento. Limpe o cache com `Clear()` ao mudar de layout. Se o responder não observar a posição ou a tradução não representar um único caractere válido, o mapa padrão continua em uso.

Compare a mesma posição com e sem Shift em dois layouts. Confira código nativo, símbolo e quantidade de eventos. Veja a [integração Apple do sample](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.6.0/docs/apple-layouts.md).

### Acompanhar reconexões

Injete `IKeyboardDeviceService` do namespace `GlobalKeyboardCapture.Maui.Core.Execution`. Verifique `IsSupported` antes de consultar `Devices`. No Android, os eventos `DeviceConnected`, `DeviceDisconnected` e `DeviceChanged` acompanham o inventário. Remova as assinaturas ao encerrar a tela. `ConnectionId` diferencia reconexões com o mesmo ID numérico. Nas demais plataformas o inventário permanece vazio.

---

← [Plataformas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Plataformas)　 ·　 [Referência da API](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API) →
