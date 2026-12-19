## Do projeto MAUI ao primeiro F2

O exemplo mostra quantas vezes F2 foi acionada. Use um projeto MAUI com namespace `Demo`, ou ajuste o namespace da página. Escolha **uma** origem para a biblioteca.

### A · NuGet 2.6.0

Use .NET MAUI 10 e o workload da plataforma escolhida. Execute na pasta do aplicativo e confira o [pacote](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.6.0) na lista de dependências.

```sh
dotnet add package GlobalKeyboardCapture.Maui --version 2.6.0
dotnet restore
```

O pacote requer `Microsoft.Maui.Controls` 10.0.100 ou posterior na linha MAUI 10. Se a restauração indicar NU1605 por uma versão anterior, alinhe a referência direta no projeto ou a versão central em `Directory.Packages.props`. O exemplo usa 10.0.100.

Para projetos legados, consulte a [página de migração](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Migracao).

### B · Código 2.6.0

Use MAUI 10 e o workload do destino. O repositório fixa o SDK 10.0.400 com atualização de patch. A partir da pasta do aplicativo, crie uma cópia irmã e referencie o projeto da biblioteca. Evite clonar dentro da pasta do app, onde os arquivos C# podem entrar duas vezes na compilação.

```sh
git clone https://github.com/afernandes/GlobalKeyboardCapture.Maui.git ../keyboard-src
git -C ../keyboard-src checkout --detach v2.6.0
dotnet add reference ../keyboard-src/GlobalKeyboardCapture.Maui/GlobalKeyboardCapture.Maui.csproj
```

### 1 · Ative os serviços e o ciclo de vida

Em `MauiProgram.cs`, importe `GlobalKeyboardCapture.Maui.Configuration` e `Microsoft.Extensions.DependencyInjection`. Depois de `UseMauiApp<App>()` e antes de `builder.Build()`, acrescente estas linhas uma única vez.

```csharp
builder.UseKeyboardHandling();
builder.Services.AddKeyboardHandling();
builder.Services.AddTransient<KeyboardPage>();
```

A primeira chamada conecta as janelas nativas. A segunda disponibiliza os serviços de injeção de dependências (DI). Resolver um handler no construtor ainda exige registrá-lo para receber eventos.

### 2 · Crie KeyboardPage.cs

A página mostra o registro manual. Em telas com vários comandos, [escopos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Escopos) facilitam o descarte de vários registros.

```csharp
using GlobalKeyboardCapture.Maui.Core.Interfaces;
using GlobalKeyboardCapture.Maui.Handlers;
using Microsoft.Maui.ApplicationModel;
using Microsoft.Maui.Controls;

namespace Demo;

public sealed class KeyboardPage : ContentPage
{
    private readonly IKeyHandlerService _keyboard;
    private readonly HotkeyHandler _hotkeys;
    private readonly Label _status = new() { Text = "Pressione F2" };
    private int _count;

    public KeyboardPage(IKeyHandlerService keyboard, HotkeyHandler hotkeys)
    {
        _keyboard = keyboard;
        _hotkeys = hotkeys;
        Content = _status;
        _hotkeys.RegisterHotkey("F2", () =>
            MainThread.BeginInvokeOnMainThread(() =>
                _status.Text = $"F2 × {++_count}"));
    }

    protected override void OnAppearing()
    {
        base.OnAppearing();
        _keyboard.RegisterHandler(_hotkeys);
    }

    protected override void OnDisappearing()
    {
        _keyboard.UnregisterHandler(_hotkeys);
        base.OnDisappearing();
    }
}
```

### 3 · Abra e confira

Em um app com Shell, registre `Routing.RegisterRoute(nameof(KeyboardPage), typeof(KeyboardPage));` no construtor do Shell. Em uma ação de navegação assíncrona, execute `await Shell.Current.GoToAsync(nameof(KeyboardPage));`. Sem Shell, injete a página no construtor de `App` e use-a como raiz da janela.

Com a janela ativa, toque brevemente em F2 duas vezes. O rótulo deve chegar a **F2 × 2**. Saia e volte à tela. Cada acionamento deve continuar somando uma unidade. Em notebooks pode ser necessário usar Fn. Se nada acontecer, siga o [diagnóstico](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Diagnostico).

---

← [Início](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Home)　 ·　 [Migração da 1.x](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Migracao) →
