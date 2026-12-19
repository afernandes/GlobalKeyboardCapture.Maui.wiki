## GlobalKeyboardCapture.Maui

Use um teclado físico para acionar comandos sem manter o foco em um campo ou receba códigos de um leitor que emula teclado. A captura comum acompanha o aplicativo ativo. Para ativar um comando mesmo com outro aplicativo em primeiro plano, veja [atalhos do Windows](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Atalhos).

### Instale a versão 2.6.0

Para .NET MAUI 10 em Android, Windows, iOS ou Mac Catalyst, execute na pasta do aplicativo.

```sh
dotnet add package GlobalKeyboardCapture.Maui --version 2.6.0
```

[Configurar e testar F2](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Instalacao) · [Pacote NuGet](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/2.6.0) · [Notas da versão](https://github.com/afernandes/GlobalKeyboardCapture.Maui/releases/tag/v2.6.0) · [Código da versão](https://github.com/afernandes/GlobalKeyboardCapture.Maui/tree/v2.6.0)

Se o projeto ainda usa a [versão 1.0.2](https://www.nuget.org/packages/GlobalKeyboardCapture.Maui/1.0.2), consulte a [migração para MAUI 10](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Migracao) antes de trocar o pacote.

### O que mudou na 2.6.0

[Simule leituras, confira conflitos e visualize alterações de perfil](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-6). A versão também corrige a origem das ações adiadas e a medição de repetições com delimitadores sobrepostos.

### O que mudou na 2.5.0

[Valide GTIN, trate leituras repetidas e importe atalhos em JSON](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-5). No aplicativo de exemplo, use Ctrl+I para inspecionar os comandos e Ctrl+L para limpar o histórico. Confira a rota de um atalho e consulte os motivos de rejeição sem expor códigos lidos.

### O que mudou na 2.4.0

[Escolha como resolver leituras sobrepostas, troque perfis e valide a calibração](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-4). No exemplo, abra o editor, capture uma combinação para limpar o log e confirme a alteração. Alterne entre Checkout e Inventory e confira o atalho de cada perfil. O assistente usa três códigos de teste para a sugestão e outros três para a validação.

### O que mudou na 2.3.0

[Configure atalhos por usuário, capture uma combinação e calibre um scanner](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-3). O exemplo permite trocar o comando de limpeza, restaurar os padrões e obter uma sugestão de timeout a partir de três leituras de teste.

Antes de atualizar, confira a [migração de escopos e janelas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Migracao). No Windows e Android, cada página passa a receber seus atalhos na janela correspondente. Ao mudar uma rota exclusiva ou com propagação, o mecanismo descarta a entrada parcial das origens afetadas.

### Recursos da 2.2.0

[Leia um código com prazo, processe uma fila e associe comandos à página](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Captura-2-2). Para uma caixa de diálogo, use um escopo filho exclusivo limitado ao leitor selecionado. No exemplo de diagnóstico, os caracteres ficam ocultos por padrão.

### Mudanças da 2.1.0

O fechamento de uma janela invalida ações pendentes daquela janela. O scanner preserva o tempo original dos caracteres quando um delimitador não se completa. Para impedir que duas partes de uma leitura sejam concatenadas após digitação em um campo de senha, veja [como configurar a interrupção por foco](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Fluxos#interrupção-por-foco).

### O que você quer fazer?

| Objetivo | Caminho recomendado |
|---|---|
| Vincular comandos MVVM, controlar repetições e rejeições do scanner | [Receitas para aplicações comerciais](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Fluxos) |
| Salvar com Ctrl+S ou combinar duas etapas | [Atalhos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Atalhos) → [Sequências](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Sequencias) |
| Ler etiquetas no caixa | [Leitores](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Leitores) → [Dispositivos e layouts](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Dispositivos) → [Validação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Validacao) |
| Evitar conflitos entre telas, diálogos e campos | [Escopos e janelas](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Escopos) → [Fluxo de eventos](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Arquitetura) |
| Implementar um handler ou investigar uma tecla | [Referência da API](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/API) → [Diagnóstico](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Diagnostico) |
| Contribuir e preparar uma versão | [Desenvolvimento](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Desenvolvimento) → [Validação](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Validacao) |

[Compatibilidade por plataforma](https://github.com/afernandes/GlobalKeyboardCapture.Maui/wiki/Plataformas) · [README em inglês](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/main/README.md) · [Español](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/main/README.es-ES.md) · [Licença MIT](https://github.com/afernandes/GlobalKeyboardCapture.Maui/blob/main/LICENSE)
