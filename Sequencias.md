**MAUI 10 · [NuGet 2.6.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.6.0)** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

### Recursos da versão 2.6.0

Consulte `GetProgress()` para ver apenas as origens ativas. Uma ação adiada conserva a janela e o dispositivo do prefixo. [Exemplos e limites](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-6)

### Recursos da versão 2.5.0

Escolha `SequenceIsolationMode.PerSource` para intercalar sequências de dois teclados sem perder o progresso. O padrão continua reiniciando a sequência na troca de origem. [Guia da versão 2.5.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-5)

## Comandos em várias etapas

Cada item da lista representa um gesto completo. O tempo padrão entre etapas é de um segundo. O exemplo cria dois comandos que começam com Ctrl+K. Registre a instância devolvida em um [escopo](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Escopos) e descarte-a ao encerrar seu uso.

```csharp
static KeySequenceHandler CreateEditorCommands(Action comment, Action uncomment)
{
    var keys = new KeySequenceHandler(SequenceOverlapPolicy.PreferLongest);
    keys.RegisterSequence(["Ctrl+K", "Ctrl+C"], comment);
    keys.RegisterSequence(["Ctrl+K", "Ctrl+U"], uncomment);
    return keys;
}
```

### Quando um comando inteiro inicia outro

Considere `A → B` e `A → B → C`. Compartilhar apenas a primeira tecla, como no editor acima, não cria essa ambiguidade.

| Política | Ao completar A → B |
|---|---|
| `ExecuteImmediately` (padrão) | Executa a curta. C ainda pode completar a longa. |
| `PreferLongest` | Aguarda. C completa a longa. Divergência ou expiração libera a curta. |
| `RejectAmbiguous` | A segunda definição com prefixo estrito é rejeitada no registro. |

Na DI, configure `options.SequenceOverlapPolicy`. Para indicar a próxima etapa, assine `ProgressChanged` e leia `GetProgressSnapshot()`. Encaminhe atualizações visuais à thread principal, inclusive ações adiadas por temporizador.

Ao trocar de contexto, chame `CancelPendingSequences()` para limpar progresso e ações adiadas sem apagar os comandos. Descarte o token de `RegisterSequence` para remover um comando. Teste conclusão, atraso, tecla divergente e saída da tela durante a espera.

### Troca de origem

No modo padrão, a sequência parcial pertence a uma combinação de plataforma, janela, dispositivo e conexão. Mudar de origem limpa o progresso e avisa os observadores. Para avanços simultâneos, configure `SequenceIsolationMode.PerSource`, `PerWindow` ou `PerDevice`. Se a janela original fechar ou o escopo do prefixo for desativado, a ação adiada pode ser cancelada antes de iniciar.

### Sufixos compartilhados

A sequência `A, B, A` ocorre duas vezes na entrada `A, B, A, B, A`. O último A da primeira ocorrência pode iniciar a seguinte, inclusive com `PreferLongest`.

---

← [Atalhos e Windows global](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Atalhos)　 ·　 [Leitores de códigos de barras](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Leitores) →
