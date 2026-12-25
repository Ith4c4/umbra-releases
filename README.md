# Umbra

Backup das suas pastas e discos para o Windows, em arquivos normais num HD externo ou pendrive. Escolha o que salvar, escolha o disco e clique em **Fazer backup agora**. O que mudou fica guardado, e dá para voltar a qualquer data.

![Tela Início do Umbra](docs/img/inicio-dark.png)

**[⬇ Baixar a versão mais recente](../../releases/latest)** · Windows 10 e 11 (64 bits) · tema escuro e claro

## O que ele faz

- **Backup de pastas, de uma partição ou do disco inteiro** para um HD externo ou pendrive. Da unidade do Windows, só a sua pasta de usuário entra.
- **Arquivos normais:** a cópia fica em pastas comuns no disco do backup. Dá para abrir no Explorador, sem o Umbra.
- **Versões antigas guardadas:** quando um arquivo muda, a versão anterior vai para uma pasta à parte. O que você apaga no PC continua no backup.
- **Restaurar de qualquer data:** escolha um arquivo ou uma pasta e veja como estava em cada backup. Antes de voltar qualquer coisa, o Umbra mostra o que vai acontecer; nada é trocado sem a sua confirmação, e cada arquivo é conferido ao ser colocado no lugar.
- **Backup automático** no dia e na hora que você escolher. Opcional: **fazer o backup quando você ligar o disco**.
- **Desligar o disco interno depois do backup** (opcional): o disco do backup fica desligado até o próximo backup, e o Umbra o liga sozinho quando precisa. Assim ele não gira o dia todo. Para ligar essa opção, o Windows pede permissão de administrador.
- **Avisos do Windows** quando um backup falha, não acontece, fica muitos dias sem acontecer ou o disco está quase cheio. Clicar no aviso abre o Umbra na tela do problema.
- **Verificação periódica:** de tempos em tempos o Umbra relê o backup e confere cada arquivo, sem mudar nada. Se achar uma cópia danificada, troca por uma boa no backup seguinte.
- **Alerta de mudança em massa:** se muitos arquivos sumirem ou mudarem de uma vez (como faz um vírus que sequestra arquivos), o backup para antes de gravar qualquer coisa e pergunta o que fazer.
- **Programas e jogos** (você liga no começo do backup): os perfis do Chrome, Edge e Firefox, os arquivos de e-mail e as assinaturas do Outlook e os saves de jogos. Só aparece o que existe no seu PC.
- **Copiar arquivos em uso** (opcional): um arquivo que está aberto também entra no backup. Para ligar, o Windows pede permissão de administrador uma vez.
- **Cache de fora:** o que o PC refaz sozinho (como o cache dos navegadores) não precisa ocupar espaço no backup. Numa instalação nova, essa opção já vem ligada; quem já usava o Umbra recebe uma sugestão no Início, com um clique para ligar. Você também escolhe pastas e nomes (como `*.tmp`) que não devem entrar.
- **Limpeza do histórico** (desligada até você ativar): apaga só versões antigas, por idade ou por espaço livre, depois de mostrar o que sairia. A cópia atual nunca é tocada.
- **Relatórios** de cada backup, com o que foi copiado e o que ficou de fora, agrupado por motivo e com o que fazer em cada caso.
- **Saúde dos discos:** o Início mostra se cada disco está com saúde Boa, em Atenção ou Crítica, como o Windows informa. Um disco com problema ganha um aviso para não ser o seu único backup.
- **Ícone perto do relógio** com o estado do backup, atalhos para fazer backup agora e pausar o automático. Opcional: abrir junto com o Windows.
- **Se atualiza com um clique:** o Umbra avisa quando sai uma versão nova, mostra o que mudou e confere o arquivo antes de instalar. Nunca atualiza no meio de um backup.

| Backup em andamento | Restaurar | Configurações |
|---|---|---|
| ![Backup em andamento](docs/img/backup-light.png) | ![Restaurar](docs/img/restaurar-dark.png) | ![Configurações](docs/img/configuracoes-light.png) |

## Como instalar

Baixe o instalador na [página de downloads](../../releases/latest) (em **Assets**): `Umbra-…-instalador.exe`. Dois cliques e pronto. Instala só para o seu usuário, sem pedir senha de administrador, e cria atalhos no menu Iniciar e (se quiser) na área de trabalho.

**Na primeira vez, o Windows pode mostrar "O Windows protegeu o computador".** Isso acontece porque o app não tem uma assinatura digital paga. Clique em **Mais informações** e depois em **Executar assim mesmo**.

**Bloqueado sem a opção "Executar assim mesmo"?** É o **Controle Inteligente de Aplicativos** (Smart App Control), que vem ligado em alguns PCs com Windows 11 e bloqueia todo programa sem assinatura digital paga. O instalador, o Umbra e as atualizações podem ser bloqueados. Ele pode ser desligado em **Segurança do Windows → Controle de aplicativos e navegador → Controle Inteligente de Aplicativos**. É uma proteção do Windows: a decisão de desligar é sua.

## Como usar

1. Abra o Umbra e vá em **Backup**.
2. **Passo 1:** escolha o que salvar: pastas, uma partição ou o disco inteiro.
3. **Passo 2:** escolha o disco do backup (um HD externo ou pendrive). O Umbra mostra um resumo do que vai ser copiado.
4. **Passo 3:** acompanhe o backup. No fim, abra o relatório para ver o que foi copiado e o que ficou de fora.
5. Para o backup acontecer sozinho, abra **Automático** e escolha o dia e a hora.
6. Para recuperar algo, abra **Restaurar**: volte o backup inteiro ou escolha **Um arquivo ou pasta, de qualquer data**. Confira a prévia e confirme.

Os avisos, a verificação, o cache e o desligar do disco ficam em **Configurações**.

## Onde ficam seus dados e como desinstalar

- **No disco do backup**, o Umbra cria a pasta `Umbra`: os arquivos atuais ficam em `Arquivos` e as versões substituídas em `Versões antigas`. São pastas normais.
- **No PC**, o programa fica em `%LOCALAPPDATA%\Programs\Umbra` e as configurações e os logs do app em `%LOCALAPPDATA%\Umbra` (mantidos ao atualizar).
- Para desinstalar: **Configurações do Windows → Aplicativos → Aplicativos instalados → Umbra → Desinstalar**. O desinstalador pergunta se você quer apagar também as configurações do app. O backup no seu disco **nunca** é apagado: são pastas suas, e o desinstalador não mexe nelas. Se você usava a opção de deixar o disco interno desligado, desinstalar liga o disco de volta (o Windows pede permissão de administrador).

## Conferir o download (opcional)

Cada instalador tem um arquivo `.sha256` ao lado. No PowerShell:

```powershell
Get-FileHash .\Umbra-<versão>-instalador.exe
```

O valor deve ser igual ao do arquivo `.sha256` correspondente.

## Componentes

Usa [rclone](https://rclone.org) (MIT) para copiar os arquivos, Qt/PySide6 (LGPL-3.0) para a interface, Python (PSF) e outras bibliotecas. Os textos das licenças vão junto com o programa, em `_internal\bin\licenses`.

Este repositório contém apenas os arquivos para download.
