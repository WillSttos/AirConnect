# AirConnect

![AirConnect — Seu iPhone. Na tela do Windows.](banner.png)

<p align="center"><strong>Espelhamento do iPhone no Windows, em uma interface feita para ser simples de usar.</strong><br>Windows x64 · Português (BR) / English · Temas claro e escuro</p>

<p align="center"><a href="https://github.com/WillSttos/AirConnect/releases/download/v0.5.1/AirConnect-Setup-0.5.1-x64.exe"><img src="download.svg" alt="Baixar AirConnect para Windows x64" width="320"></a> · <a href="#como-conectar">Como conectar</a> · <a href="https://github.com/WillSttos/AirConnect/issues">Relatar um problema</a></p>

## Sua tela, em um só lugar

O AirConnect recebe o espelhamento AirPlay do iPhone e mostra a imagem dentro da própria janela. A proporção acompanha a tela compartilhada, com opção de ampliar para tela cheia.

![Tela principal do AirConnect](screenshot-dark.png)

*Captura enviada pelo usuário, com espelhamento do iPhone ativo.*

| Recurso | Como funciona |
| --- | --- |
| Vídeo integrado | A imagem aparece dentro do aplicativo, sem janela separada do receptor. |
| Início manual | Você decide quando receber conexões. |
| Proteção por PIN | Código para autorizar a conexão do iPhone. |
| Tela cheia | Amplie com F11; volte com Esc. |
| Temas | Preto e roxo, branco e roxo, ou acompanhamento do Windows. |
| Idiomas | Português (BR) e English, salvos nas preferências. |
| Perfis de reprodução | Resposta rápida, áudio/vídeo sincronizados e fila reduzida experimental. |

## Instalação leve, componentes sob demanda

Baixe **AirConnect-Setup-0.5.1-x64.exe** na página da versão. O instalador tem aproximadamente **4,4 MB**; os componentes maiores são baixados durante a instalação.

- .NET 10: servidores oficiais da Microsoft.
- Receptor AirConnect e fontes nativos: arquivos versionados do projeto no GitHub.
- Bonjour: baixado diretamente da Apple e instalado automaticamente, somente se necessário.
- Downloads conferidos com SHA-256 antes da instalação.
- Instalação na conta do usuário, com atalho no menu Iniciar.

O download total é maior que o instalador (aproximadamente 153 MB de componentes). Depois de instalado, o espelhamento usa a rede local. O aplicativo não precisa baixar os componentes a cada abertura.

### Requisitos

- Windows 10 1809 ou posterior / Windows 11, **x64**.
- iPhone e computador na mesma rede local.
- Internet durante a instalação.
- Permissão de administrador somente se for necessário instalar o Bonjour. O instalador baixa o pacote oficial da Apple, verifica o SHA-256 e solicita autorização ao Windows. Não é necessário baixar o Bonjour manualmente.

## Como conectar

1. Abra o AirConnect e clique em **Iniciar espelhamento**.
2. No iPhone, abra a **Central de Controle → Espelhar a Tela**.
3. Escolha **AirConnect** e informe o PIN, se solicitado.
4. Use **Ampliar** ou **F11** para tela cheia. **Esc** retorna à janela.

## Do seu jeito

![Configurações do AirConnect](screenshot-settings.png)

Em **Configurações → Aparência**, escolha o tema e alterne entre **Português (BR)** e **English**. Salve para aplicar. As opções de conexão e desempenho ficam em categorias próprias.

## Latência e compatibilidade

A latência depende do Wi-Fi, do iPhone e do processamento do computador. O perfil **Resposta rápida** prioriza mostrar os quadros assim que chegam; **Fila reduzida** é experimental. Não há promessa de latência zero. Conteúdo protegido por DRM pode não ser exibido.

Esta versão está marcada como **pré-lançamento**. A instalação online e a abertura do aplicativo são verificadas localmente; isso não substitui testes físicos em diferentes iPhones e redes.

## Código-fonte e compilação

O pacote **AirConnect-v0.5.1-source.zip**, na versão publicada, contém a interface WPF, recursos, fontes, script de compilação e instalador. O arquivo **UxPlay-AirConnect-v04-source.tar.gz** contém o código nativo modificado correspondente ao receptor distribuído.

Para compilar a interface e o instalador, extraia o pacote, instale o **.NET SDK 10 x64** e o **Inno Setup 7**, depois execute no PowerShell:

~~~powershell
.\build.ps1 -InnoCompiler "C:\caminho\para\ISCC.exe"
~~~

O resultado fica em artifacts/installer. O script do instalador usa URLs versionadas e hashes fixos em installer/AirConnect-Setup.iss. Atualizações do receptor ou do .NET exigem revisar esses dados e gerar um novo instalador.

## Créditos e licenças

- [UxPlay](https://github.com/FDH2/UxPlay): receptor AirPlay de código aberto; fontes modificados incluídos na versão.
- [GStreamer](https://gstreamer.freedesktop.org/): pipeline de áudio e vídeo. Avisos das bibliotecas distribuídas acompanham o receptor.
- [.NET / WPF](https://github.com/dotnet/wpf): interface nativa para Windows.
- [Inter](https://github.com/rsms/inter): tipografia sob SIL Open Font License.

Código do projeto distribuído sob [GPL-3.0](LICENSE); componentes de terceiros mantêm suas próprias licenças. AirConnect é um projeto independente, sem afiliação com a Apple. AirPlay e iPhone são marcas da Apple.

---

**English:** AirConnect is a Windows x64 AirPlay receiver with an integrated mirroring view, light/dark themes, and Brazilian Portuguese / English UI. Download the online installer from [Releases](https://github.com/WillSttos/AirConnect/releases/tag/v0.5.1). Internet is required for setup; Apple Bonjour is downloaded from Apple and installed automatically if missing; Windows will request administrator permission. Start mirroring in the app, then select AirConnect in iPhone Control Center → Screen Mirroring. Both devices must be on the same local network.
