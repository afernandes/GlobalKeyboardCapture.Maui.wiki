**MAUI 10 · [NuGet 2.6.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.6.0)** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

### Recursos da versão 2.6.0

No simulador, teste uma repetição e um GTIN inválido. Repita com um leitor físico e registre os resultados separadamente. [Exemplos e limites](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-6)

### Recursos da versão 2.5.0

Teste o código sintético 4006381333931 e depois altere o dígito final para 2. Com `BarcodeValidation.Ean13`, espere uma aceitação e uma rejeição `InvalidFormat`. Repita o código válido dentro e fora do intervalo de duplicatas. [Guia da versão 2.5.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-5)

### Roteiro adicional da 2.4.0

Teste a troca de perfis, a restauração dos padrões e o cancelamento com Esc em duas janelas. Valide o scanner com uma segunda série de amostras. Confira os contadores antes e depois de interromper uma leitura. Registre separadamente o aparelho, o leitor, o layout e os resultados de testes físicos. [Guia da versão 2.4.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-4).

### Roteiro adicional da 2.3.0

Troque o atalho de limpeza e confira se o anterior deixou de funcionar. Cancele uma captura com Esc, restaure o padrão e valide Ctrl+L. Calibre com três códigos sintéticos e repita a leitura com uma amostra diferente. Registre equipamento, layout, terminador e os tempos observados. [Guia da versão 2.3.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-3).

## Roteiro de aceitação no dispositivo

Use o [app de diagnóstico](https://github.com/afernandes/GlobalKeyboardCapture.Maui/tree/v2.6.0/GlobalKeyboardCapture.Maui.Sample) como referência e repita no aplicativo consumidor em Release. Testes de mapas não exercitam firmware, foco nem a cadeia nativa de callbacks.

Ative a exibição de entradas somente com dados sintéticos. Para comparar equipamentos, use a [matriz de homologação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.6.0/docs/hardware-matrix.md).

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

[Procedimento Android](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.6.0/docs/android-device-validation.md) · [Layouts Apple](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.6.0/docs/apple-layouts.md) · [Investigar falhas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Diagnostico)

### Testes de regressão no equipamento

- Envie parte de uma etiqueta, reconecte o leitor e pressione Enter. A nova conexão não deve completar a etiqueta anterior.
- Teste um símbolo com Shift como terminador e confira o valor recebido sem o símbolo.
- Verifique em duas janelas se o comando configurado para uma delas respeita o filtro.
- Execute F5 duas vezes durante uma operação longa e confira a política selecionada. Feche a tela e verifique o cancelamento cooperativo.

---

← [Diagnóstico e métricas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Diagnostico)　 ·　 [Desenvolvimento e release](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Desenvolvimento) →
