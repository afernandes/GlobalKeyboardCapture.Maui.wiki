## Da 1.0.2 para a 2.x

### Atualização da 2.5.0 para 2.6.0

A configuração do MAUI permanece igual. O padrão continua consumindo a extensão inválida e limitando o histórico de duplicatas à sessão. Se você contabiliza falhas por leitura, use `FrameRejected`. Mantenha `ScanRejected` para diagnóstico de candidatos. Consulte o [guia da 2.6.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-6).

### Atualização da 2.4.0 para 2.5.0

As transformações e a validação de formato são opcionais. As repetições seguem permitidas. Revise os casos que dependiam do descarte de caracteres após um delimitador ambíguo e confira os atalhos salvos antes de ativar um perfil. [Guia da versão 2.5.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-5)

O [pacote 1.0.2](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/1.0.2) inclui binários .NET 8 e 9. A política de manutenção 1.x do projeto concentra-se em MAUI 8. Use a [tag v1.0.2](https://github.com/afernandes/GlobalKeyboardCapture.Maui/tree/v1.0.2) para reproduzir o pacote e a [revisão MAUI 10](https://github.com/afernandes/GlobalKeyboardCapture.Maui/tree/v2.6.0) para estudar a nova API.

### Se você permanece na 1.0.2

Use `RegisterHotkey("F2", action)`, `RegisterHandler(handler)` e `UnregisterHandler(handler)`. Para um leitor, injete `BarcodeHandler` no lugar do handler de atalhos do [exemplo inicial](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao). Assine `BarcodeScanned` uma vez no construtor, registre a instância ao entrar e remova-a ao sair. O segundo argumento do evento é o próprio texto. Configure o leitor para enviar Enter.

```csharp
builder.Services.AddKeyboardHandling(options =>
{
    options.BarcodeTimeout = 100;
    options.MinBarcodeLength = 5;
});
```

### Roteiro de atualização

1. Guarde uma etiqueta sintética, os atalhos salvos e o resultado esperado como casos de regressão. Atualize os destinos do app e os workloads para MAUI 10.
2. Remova a referência 1.x antes de adicionar a [referência 2.x](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao). Recompile também bibliotecas intermediárias e implementações próprias das interfaces. Assinaturas e retornos mudaram.
3. Substitua a remoção manual por tokens ou escopos. Mantenha `StopOnHandled = false` inicialmente. Defina prioridades antes de habilitar interrupção.
4. Preserve os atalhos em texto existentes. Compare a forma canônica antes de regravar preferências. Adote gestos tipados em novos registros.
5. Troque `BarcodeScanned` por `ScanCompleted` quando precisar de metadados. Evite processar a mesma leitura nos dois eventos.
6. Repita os testes de foco, repetição, teclado numérico, navegação e leitor no equipamento real. Para voltar à versão anterior, restaure também os destinos e as dependências do aplicativo.

[Histórico de mudanças](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.6.0/CHANGELOG.md)

### Antes de ativar a captura na versão 2.6.0

Instale o [pacote 2.6.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.6.0) no aplicativo MAUI 10. Confira `IsCapturing` após a conexão da janela. O diagnóstico omite conteúdo por padrão. Ao migrar operações em segundo plano, dimensione a fila serial limitada de cada registro e teste seu comportamento quando estiver cheia.

### Atualização da 2.0.0 para 2.1.0

Defina as opções e os perfis dentro de `AddKeyboardHandling`. O registro valida e copia a configuração. Alterações posteriores no objeto público não reconfiguram o serviço. A política de interrupção mantém o comportamento anterior por padrão. Verifique os fluxos que dependiam de executar ações depois de fechar uma janela.

### Atualização da 2.3.0 para 2.4.0

1. Confira se dois perfis do mesmo handler aceitam o mesmo código. O padrão `FirstValid` evita duplicação na mesma fronteira. Use `Independent` se precisar de cada resultado.
2. Mantenha o token do registro original. Descartar o token de uma inscrição repetida preserva a primeira.
3. Ao mudar de usuário, use `TryActivate` e trate `Issues`. Reserve `TryImport` para aplicar mudanças parciais.
4. Trate `Busy` e `Interrupted` nas capturas temporárias. Se o foco ou a rota interromper a amostra, reinicie a coleta.

[Guia da versão 2.4.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-4)

### Atualização da 2.2.0 para 2.3.0

Teste uma mesma combinação em duas janelas antes de distribuir a nova versão. Para manter atalhos XAML compartilhados entre janelas, escolha `RoutingMode="Application"`. Para exigir uma janela identificável, escolha `Window`. Esse modo fica inativo nas plataformas Apple.

A configuração padrão interrompe um código ou sequência parcial quando a rota da origem muda. Se um fluxo precisa continuar depois de um diálogo, avalie o risco de concatenar entradas e configure `options.ScopeInterruption = ScopeInterruptionPolicy.Preserve`. Verifique se o escopo pertence ao mesmo serviço do leitor e se seus filtros são compatíveis com os perfis.

[Consulte os exemplos da 2.3.0](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-3).

### Atualização da 2.1.0 para 2.2.0

Mantenha o registro atual de serviços. Escolha entre os eventos do `BarcodeHandler` existente e as sessões de [leitura assíncrona](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-2) para cada fluxo. Usar os dois para confirmar o mesmo item pode duplicar a operação. Se adotar comandos XAML, remova o registro manual equivalente. Teste a troca de página e a abertura de diálogos com o leitor conectado.

---

← [Instalação e primeiro F2](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao)　 ·　 [Atalhos e Windows global](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Atalhos) →
