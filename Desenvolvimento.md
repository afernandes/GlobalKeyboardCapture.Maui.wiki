**MAUI 10 · [NuGet 2.4.0](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.4.0)** · [Instalação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Namespaces e tipos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API)

## Compilar e contribuir

Parta da [revisão de referência](https://github.com/afernandes/GlobalKeyboardCapture.Maui/tree/v2.4.0) ou de uma branch atualizada do projeto. Consulte [AGENTS.md](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/AGENTS.md) antes de alterar contratos. Trabalhe em uma branch própria. O projeto da biblioteca contém adaptadores, mapas, serviços e handlers. O sample exercita DI, XAML e ciclo de vida. Os testes neutros exercitam o núcleo sem teclado físico.

### Verificação local · MAUI 10

Na raiz do repositório, confira SDK e workloads. O restore da solução requer os workloads dos destinos avaliados no host. Para compilar e executar aplicativos Apple, prepare um Mac com ferramentas Apple compatíveis.

```sh
dotnet --version
dotnet workload list
dotnet restore GlobalKeyboardCapture.Maui.sln
dotnet test --project GlobalKeyboardCapture.Maui.Tests/GlobalKeyboardCapture.Maui.Tests.csproj -c Release
dotnet format GlobalKeyboardCapture.Maui.sln --verify-no-changes
```

Compile biblioteca e consumidor em série. Exemplo para Android.

```sh
dotnet build GlobalKeyboardCapture.Maui/GlobalKeyboardCapture.Maui.csproj -c Release -f net10.0-android --disable-build-servers
dotnet build GlobalKeyboardCapture.Maui.Sample/GlobalKeyboardCapture.Maui.Sample.csproj -c Release -f net10.0-android --disable-build-servers
```

Repita conforme o impacto com `net10.0-windows10.0.19041.0`, `net10.0-ios` ou `net10.0-maccatalyst`. No Microsoft.Testing.Platform, evite passar opções de build ao executável de testes. Confirme que houve testes descobertos.

### Revisão de uma mudança

- Para mapas e aliases, acrescente testes com resultados canônicos fixos. Preserve a ordem dos modificadores.
- Para registros, teste empate de prioridade, substituição e descarte concorrente. Para adaptadores, teste anexação e remoção simétricas.
- Para o caminho de entrada, compare tempo e alocações no [projeto de benchmarks](https://github.com/afernandes/GlobalKeyboardCapture.Maui/tree/v2.4.0/GlobalKeyboardCapture.Maui.Benchmarks) em Release, com a mesma máquina, runtime e carga.
- Documente membros públicos em XML. Verifique avisos de trimming e publique um consumidor reduzido ao alterar descoberta de tipos. Evite preservar o assembly inteiro.
- Atualize os [exemplos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/docs/snippets/ScenarioExamples.cs), o histórico e a [matriz de aceitação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Validacao).

### Pacote e publicação

```sh
dotnet pack GlobalKeyboardCapture.Maui/GlobalKeyboardCapture.Maui.csproj -c Release
```

Inspecione destinos, assemblies e XML no pacote. O empacotamento local não publica no NuGet. A linha 2.x usa tag `vX.Y.Z` correspondente a `CurrentVersion`, commit contido em `main` e Trusted Publishing no workflow de release. Após a publicação, confirme o restore público antes de atualizar a indicação de disponibilidade na wiki.

[Processo de release](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/docs/release.md) · [GitHub Actions](https://github.com/afernandes/GlobalKeyboardCapture.Maui/actions) · [Roadmap](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/ROADMAP.md)

### Consumidor e release

No Windows, execute `dotnet test --project GlobalKeyboardCapture.Maui.ConsumerTests -c Release` para validar o assembly real. O workflow exige a CI concluída com sucesso no SHA exato da main, cria as evidências de proveniência e verifica o consumo do pacote em um aplicativo Android com trimming.

### Referências de compatibilidade e desempenho

A versão 2.4.0 compara a superfície pública com a 2.3.0. O projeto privado de núcleo compila os arquivos compartilhados para testes e benchmarks. As APIs distribuídas continuam em GlobalKeyboardCapture.Maui.dll.

O workflow de benchmarks usa 15 casos históricos. Confira classe, método, parâmetros, ambiente e versões antes de revisar uma nova referência em PR. Veja a [política de desempenho](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/v2.4.0/docs/metrics.md).

### Retomada da publicação

Rode `pwsh -File eng/Test-ReleaseRecovery.ps1` e `pwsh -File eng/Test-IndexRecovery.ps1` para verificar a recuperação offline. O workflow confere hashes e procedência antes de reutilizar o rascunho, valida a assinatura do pacote no NuGet e compara as entradas de pacote e símbolos. A retomada envia somente arquivos ausentes.

---

← [Validação em hardware](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Validacao)　 ·　 [Início](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Home) →
