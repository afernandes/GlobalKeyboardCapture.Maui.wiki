**MAUI 10 · [NuGet 2.6.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.6.0)** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

### Recursos da versão 2.6.0

Use `GetConflictSummary()` para obter totais e `FindConflicts` para exibir uma página. `IncludeSharedPrefixes` acrescenta as sequências irmãs. [Exemplos e limites](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-6)

### Recursos da versão 2.5.0

Consulte `IKeyboardRouting.Explain` para distinguir filtros de origem, foco excluído e escopo inativo. Consulte `IKeyboardHealthDetails.GetDetailedSnapshot()` para separar rejeições por motivo. [Guia da versão 2.5.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-5)

### Captura na versão 2.6.0

Injete `IKeyboardHealth` e consulte `GetSnapshot()`. Compare os contadores antes e depois de uma leitura. Uma rejeição de perfil pode ocorrer na mesma entrada que outro perfil aceitou. [Guia da versão 2.4.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-4).

**Desde a 2.2.0** · [Como testar um atalho e exportar métricas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-2)

## Localizar onde a entrada se perdeu

Comece com F2 e uma janela ativa. Acrescente filtros, leitor e regras de prioridade um de cada vez.

| Sintoma | Verificação | Correção provável |
|---|---|---|
| Tipo ou método ausente | Compare pacote e destino | Siga a [migração](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Migracao) |
| Nenhuma tecla chega | IsInitialized e PlatformViewCount após abrir a janela | Confira UseKeyboardHandling e AddKeyboardHandling |
| Há janela, mas não há ação | IsCapturing, HandlerCount, Handlers e IsEnabled | Libere a suspensão, habilite o escopo ou registre a instância configurada |
| Ação duplicada | Repetição, KeyUp, múltiplas páginas e assinaturas | Filtre a fase, registre uma vez e libere ao sair |
| Handler de baixa prioridade não recebe | Handled e StopOnHandled | Revise prioridade e predicado do primeiro handler |
| Leitor digita no campo, mas não conclui | Terminador, prefixo, pausas, tamanho bruto e Device | Teste sem filtro e ajuste o [perfil](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Leitores) |
| Símbolo divergente | Código físico, layout, Shift e teclado numérico | Compare com o [mapa da plataforma](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Dispositivos) |
| Comando falha fora do app | IsSupported, IsAttached, conflito nativo | Use o [serviço Windows](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Atalhos) |

### Diagnóstico temporário

Ative `options.EnableDiagnostics = true` na configuração e assine `keyboard.DiagnosticEvent`. Confira `Stage`, `Reason` e `Platform`. A configuração padrão oculta o gesto, códigos nativos, flags e dispositivo. Use `IncludeSensitiveDiagnosticData = true` somente com consentimento e dados sintéticos em ambiente controlado. Remova o assinante e desative a opção depois de reproduzir.

**Privacidade** · Teclas, códigos nativos e leituras podem revelar o que o usuário digitou. Reproduza com etiquetas artificiais, evite campos sensíveis e remova identificadores dos relatos. Para acompanhar volumes, prefira contadores agregados.

### Métricas

Habilite `EnableMetrics` e conecte um `MeterListener` ou coletor OpenTelemetry ao medidor `GlobalKeyboardCapture.Maui`.

| Instrumentos | Interpretação |
|---|---|
| `keyboard.events.received`, `.dispatched`, `.ignored`, `.repeated` | Volume de entrada e decisões de entrega. O prefixo comum é `keyboard.events`. |
| `keyboard.handlers.invocations`, `.errors` | Chamadas e falhas de handlers. Uma tecla pode alcançar vários handlers. |
| `keyboard.handlers.duration` | Duração em nanossegundos. Compare distribuições sob a mesma carga. |
| `keyboard.actions.duration`, `keyboard.actions.errors` | Duração e erros de callbacks instrumentados pelo dispatcher. |

O `KeyboardRecorder` mantém dados em memória e omite o conteúdo por padrão. Replay exige captura explícita com `includeContent: true`. A reprodução envia eventos a um handler, sem injetar teclas no sistema. Limpe a gravação após o teste.

Ao [abrir uma issue](https://github.com/afernandes/GlobalKeyboardCapture.Maui/issues), inclua versão ou commit, SO, layout, modelo do dispositivo, foco, passos mínimos e resultado esperado e observado.

---

← [Referência da API](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)　 ·　 [Validação em hardware](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Validacao) →
