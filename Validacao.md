**MAUI 10 · código 2.0.0** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

## Roteiro de aceitação no dispositivo

Use o [app de diagnóstico](https://github.com/afernandes/GlobalKeyboardCapture.Maui/tree/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/GlobalKeyboardCapture.Maui.Sample) como referência e repita no aplicativo consumidor em Release. Testes de mapas não exercitam firmware, foco nem a cadeia nativa de callbacks.

| Caso | Procedimento | Critério |
|---|---|---|
| Teclado | Tocar e manter F2, depois soltar | Uma ação por toque no padrão. Conferir fases e repetição ao habilitar as opções. |
| Layout | Alternar US e ABNT2, testar símbolos, Shift e numpad | Comandos corretos e diferenças de texto documentadas |
| Navegação | Abrir e fechar página e modal várias vezes | Sem ações na tela inativa nem aumento progressivo de registros |
| Leitor | Alternar etiqueta válida, curta, incompleta e duas válidas consecutivas | Um evento por etiqueta válida, sem mistura de dados |
| Roteamento | Alternar teclado e leitor e reconectar ambos | Política explícita quando o ID muda ou está ausente |
| Windows | Abrir duas janelas, fechar uma, testar comando global e liberar | Janela restante funcional e combinação liberada |
| Android | Recriar Activity, suspender e retomar, testar USB e Bluetooth | Sem duplicação, perda persistente ou quebra dos demais callbacks |
| iOS e Mac Catalyst | Conectar teclado, trocar layout, testar símbolos em campo focado | Tradução ou fallback identificável e propagação nativa considerada |
| Publicação | Rodar o consumidor com trimming/AOT conforme o destino | Serviços resolvidos e comandos funcionais no binário distribuído |

### Registrar evidência

Anote commit ou pacote, build do SO, aparelho, conexão, layout, configuração de terminador, caso, esperado e observado. Separe **compilou**, **passou em teste automatizado** e **passou em dispositivo físico**. Marque como pendente o cenário sem equipamento.

[Procedimento Android](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/docs/android-device-validation.md) · [Layouts Apple](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/aff86dc6d5f29e1f0eaec49ff02fad8822a04d7d/docs/apple-layouts.md) · [Investigar falhas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Diagnostico)

---

← [Diagnóstico e métricas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Diagnostico)　 ·　 [Desenvolvimento e release](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Desenvolvimento) →
