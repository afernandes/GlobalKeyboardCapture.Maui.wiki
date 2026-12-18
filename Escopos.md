**MAUI 10 · [NuGet 2.5.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.5.0)** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

### Captura na versão 2.5.0

Os pedidos de gesto e calibração podem coexistir quando os filtros são disjuntos. Selecione `RejectIfBusy` para exigir exclusividade ou `CancelPrevious` para substituir os pedidos sobrepostos. [Guia da versão 2.4.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-4).

### Isolamento por janela

Em duas janelas Windows ou Android, teste o mesmo gesto em cada página visível. O modo Automatic deve acionar somente o comando local. No iOS e Mac Catalyst a fonte é compartilhada.

**Desde a 2.2.0** · [Como isolar um diálogo com CreateChildScope](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-2)

## Controlar a duração dos registros

Um escopo agrupa handlers do serviço compartilhado. O nome identifica o grupo. Ele não seleciona automaticamente uma página ou janela.

### Caixa com leitor e atalhos

```csharp
static IKeyboardCaptureScope OpenCheckout(
    IKeyHandlerService keyboard, BarcodeHandler scanner, HotkeyHandler hotkeys)
{
    var scope = keyboard.CreateScope("Caixa");
    scope.RegisterHandler(scanner, priority: 100);
    scope.RegisterHandler(hotkeys, priority: 50);
    return scope;
}
```

Guarde o resultado em um campo da página. Em `OnAppearing`, atribua com `??=`. Em `OnDisappearing`, descarte e zere o campo. O descarte remove os registros do grupo. Assinaturas de eventos e instâncias que você criou têm vida própria.

| Situação | Controle |
|---|---|
| Modal deve receber comandos, tela de fundo deve parar | Desabilite o escopo de fundo com `IsEnabled = false` e restaure o estado anterior ao fechar |
| Nenhum handler comum deve agir enquanto o usuário digita | Guarde um token de `SuspendCapture()` |
| Janela nativa gerenciada manualmente | Guarde o token de `AttachPlatformView(nativeWindow)` até o fechamento |
| Tecla reservada pelo Windows | Gerencie o token de `IGlobalHotkeyService` separadamente |

### Suspensão com liberação garantida

```csharp
static async Task WithCapturePausedAsync(IKeyHandlerService keyboard, Func<Task> edit)
{
    using var pause = keyboard.SuspendCapture();
    await edit();
}
```

Para um Entry, adquira no evento `Focused` e libere em `Unfocused` e na saída da página. Cada componente libera seu próprio token. A captura volta quando o último for descartado. `ResumeCapture()` limpa todas as suspensões, inclusive as de outros componentes.

### Duas janelas

O ciclo de vida padrão já anexa as views. O serviço conta referências, e o Windows acompanha o elemento de conteúdo de cada janela. Se ambas as telas mantiverem escopos ativos, coordene qual pode agir ao mudar a janela ativa. Uma suspensão do serviço afeta ambas. Abra duas janelas, feche uma e confira `PlatformViewCount` e a entrega única na sobrevivente.

### Automatizar o controle da tela

Crie `KeyboardPageScope` e associe campos com `IgnoreWhileFocused`. Use `isolateWindow: true` em páginas com janela nativa conectada no Windows ou Android. A captura Apple é compartilhada. Confira [o exemplo de página e as políticas de foco](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Fluxos).

### Fechamento e reabertura

Quando a última referência a uma janela identificada é liberada, ações pendentes dessa janela perdem a validade. Reabrir a janela não recupera essas ações. Operações já iniciadas precisam observar o `CancellationToken`. Em eventos sem identificação de janela, o cancelamento ocorre ao liberar a última referência da aplicação.

---

← [Leitores de códigos de barras](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Leitores)　 ·　 [Arquitetura e handlers](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Arquitetura) →
