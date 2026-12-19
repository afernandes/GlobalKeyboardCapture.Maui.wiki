**MAUI 10 · [NuGet 2.6.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.6.0)** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

### Recursos da versão 2.6.0

Use `DuplicateHistoryLifetime.Reader` para comparar operações no mesmo leitor. Limpe o histórico com `ClearDuplicateHistory()` ao trocar de usuário. [Exemplos e limites](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-6)

### Recursos da versão 2.5.0

Comece com `DuplicateScanPolicy.Report` e verifique `IsDuplicate` antes de decidir se duas leituras iguais representam duas unidades. Use `BarcodeValidation.Gtin` apenas onde todos os itens têm GTIN. [Guia da versão 2.5.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-5)

### Perfis que reconhecem a mesma entrada

Se o dispositivo informar sua identidade, filtre os perfis pela origem. Para protocolos na mesma origem, ajuste `ScannerMatchPolicy` e confira `ProgressChanged`. [Guia da versão 2.4.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-4).

### Calibração assistida

Use o mesmo leitor e terminador durante a coleta. Se o resultado indicar InconsistentSamples, verifique as pausas, a origem e o prefixo configurado. Valide o perfil proposto em códigos de tamanhos diferentes.

**Desde a 2.2.0** · [Como usar ReadAsync e ReadAllAsync](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-2)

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

Para uma tela, prefira `factory.CreateBarcodeHandler()` de `KeyboardHandlerFactory` e descarte a instância ao encerrar o proprietário. No construtor da [página de exemplo](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao), assine o evento uma vez. Ao entrar, registre essa mesma instância no [escopo](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Escopos) com prioridade 100.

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

Teste também sem prefixo, sem Enter, com pausa longa, excesso de caracteres e duas leituras seguidas. Após excesso de tamanho, o restante é descartado até o próximo terminador, expiração ou reset. Use dados sintéticos e confira o [roteamento](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Dispositivos).

### Delimitadores e rejeições

Escolha `StartCharacter` com `EndDelimiter` para STX/ETX ou CRLF. Para etiquetas de comprimento fixo, use `FixedLength` e remova o Enter padrão se necessário. A comparação de caracteres considera o texto do layout. O evento `ScanRejected` informa janela, perfil e motivo, sem revelar o código. Consulte [exemplos e limites](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Fluxos).

Cada perfil mantém buffers separados por plataforma, janela, dispositivo e conexão. O limite de 64 sessões é por handler. Entre perfis que aceitam o mesmo término, vence o primeiro válido.

### Intervalos no Android

Com o relógio padrão, a biblioteca usa o instante nativo de cada tecla para calcular a velocidade do leitor. Atrasos na fila da interface não devem ser confundidos com uma pausa na entrada. Em replay ou com relógio personalizado, o scanner usa o instante de processamento.

### Temporização de delimitadores

Com o delimitador `XYZ`, a entrada `XYAXYZ` contém o código `XYA`. O leitor recupera os tempos originais de X e Y quando identifica que A não completa o delimitador. Assim, o limite de tempo médio entre caracteres continua levando em conta pausas durante o prefixo.

---

← [Sequências de teclas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Sequencias)　 ·　 [Escopos e janelas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Escopos) →
