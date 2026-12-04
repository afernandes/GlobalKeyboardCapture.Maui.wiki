**MAUI 10 · código 2.0.0** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

## Receber uma etiqueta sem depender de um Entry

Use um leitor USB ou Bluetooth configurado como teclado HID (*keyboard wedge*). Câmera, porta serial e SDKs que entregam o código pronto usam outros canais. Antes de configurar o app, leia uma etiqueta de teste num editor e identifique prefixo, caracteres e tecla final.

### Perfil de exemplo

Na chamada existente de `AddKeyboardHandling`, configure um leitor que envia **77 + oito dígitos + Enter**. O prefixo é literal. Os limites de tempo abaixo são pontos de partida para medição.

```csharp
builder.Services.AddKeyboardHandling(options =>
{
    options.StopOnHandled = true;
    options.BarcodeProfiles.Add(new BarcodeScannerProfile("Caixa")
    {
        Prefix = "77",
        RequirePrefix = true,
        StripPrefix = true,
        MinLength = 8,
        MaxLength = 10,
        InterCharacterTimeout = TimeSpan.FromMilliseconds(120),
        MaxAverageInterCharacterDelay = TimeSpan.FromMilliseconds(60)
    });
});
```

Injete `BarcodeHandler`. No construtor da [página de exemplo](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao), assine o evento uma vez. Ao entrar, registre essa mesma instância no [escopo](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Escopos) com prioridade 100.

```csharp
scanner.ScanCompleted += (_, scan) =>
    MainThread.BeginInvokeOnMainThread(() => _status.Text = scan.Value);
```

### Como o enquadramento funciona

```text
7712345678 + Enter
    ↓ dispositivo compatível e intervalos dentro dos limites
RawValue = "7712345678"
    ↓ prefixo obrigatório encontrado e removido
Value = "12345678" → ScanCompleted
```

| Ajuste | Efeito |
|---|---|
| Sem perfis | Usa BarcodeTimeout (100 ms), MinBarcodeLength (5), MaxBarcodeLength (4096) e Enter |
| TerminatorKeys / TerminatorCharacters | Finalizam a leitura. Para usar só Tab, limpe TerminatorKeys e adicione KeyboardKey.Tab. |
| Prefix / Suffix | Delimitadores de texto dentro do buffer. Require exige presença. Strip remove do resultado. Um sufixo não substitui o terminador. |
| TrimWhitespace | Remove espaços nas extremidades por padrão. Desative se forem significativos. |
| MinLength / MaxLength | Mínimo do valor processado e limite do buffer bruto. Reserve espaço para prefixo e sufixo. |
| InterCharacterTimeout / MaxAverageInterCharacterDelay | Limitam pausa individual e intervalo médio. O segundo é opcional. |
| DeviceId | Restringe o perfil quando há identificação nativa. |

O handler copia os perfis na construção. Para alterar a configuração, recrie a instância e substitua o registro. Evite perfis que aceitem a mesma leitura. `BarcodeScanResult` inclui perfil, duração, contagem, terminador, dispositivo e indicadores de remoção.

**Atenção ao foco.** O handler pode marcar o terminador aceito como tratado. Os caracteres anteriores já podem ter chegado ao campo ativo. A velocidade sozinha não identifica um leitor. Valide formato, tamanho exato, dígito verificador e duplicidade na aplicação. O perfil não garante que o texto seja numérico.

Teste também sem prefixo, sem Enter, com pausa longa, excesso de caracteres e duas leituras seguidas. Um buffer reiniciado pode receber o restante da entrada. Use dados sintéticos e confira o [roteamento](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Dispositivos).

---

← [Sequências de teclas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Sequencias)　 ·　 [Escopos e janelas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Escopos) →
