**MAUI 10 · [NuGet 2.0.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.0.0)** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

## Matriz da linha MAUI 10

| Destino | Mínimo declarado | Fonte | Funções | Atalho fora do app |
|---|---|---|---|---|
| Windows | Windows 10 build 17763 | PreviewKeyDown / PreviewKeyUp no conteúdo da janela | F1–F24 | Sim |
| Android | API 21 | Window.Callback e caminho alternativo da view | F1–F12 | Não |
| iOS | 15 | GCKeyboard | F1–F20 | Não |
| Mac Catalyst | 15 | GCKeyboard | F1–F20 | Não |

O TFM Windows usa a versão de SDK 19041. O mínimo de execução declarado no projeto é 17763. Os intervalos da tabela descrevem o mapeamento da biblioteca. Firmware, Fn, layout e atalhos do sistema podem impedir que uma tecla chegue ao aplicativo.

### O que Handled significa

- **Windows** permite marcar o evento roteado e acompanha múltiplas janelas. Teste com foco em diferentes controles e com trocas de conteúdo.
- **Android** envolve o callback da janela. Na [revisão documentada](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.0.0/GlobalKeyboardCapture.Maui/Platforms/Android/KeyEventCallback.cs), uma tecla consumida retorna `true`. As demais seguem para o callback anterior. Teste recriação da Activity e integração com outras bibliotecas que também envolvem o callback.
- **Apple** observa o teclado físico agregado. `Handled` pode interromper outros handlers do app com `StopOnHandled`, mas não impede a propagação nativa. Não conte com isolamento por teclado físico.

Teclados virtuais, ditado, colagem e composição de texto podem atualizar um campo sem produzir uma sequência equivalente de teclas físicas. Para editar texto, use o valor final do controle. Para símbolos, consulte [layouts](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Dispositivos).

### Capacidades por origem

Windows e Android expõem WindowId e políticas nativas de foco. O Android acompanha uma Activity por vez e permite inventário de teclados. No Apple, use o controle de foco explícito da página. A origem compartilhada não identifica uma janela nem teclados individuais.

---

← [Arquitetura e handlers](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Arquitetura)　 ·　 [Dispositivos e layouts](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Dispositivos) →
