# FNS TV

<img src="Logo%20FNS%20TV.png" width="176" alt="Logo FNS TV">

Homebrew de IPTV para Nintendo Switch criado por **FNS Oficial**. O app conta com as seções **Início** (com **Continue assistindo** e **Canais recentes**), **Favoritos**, **Buscar** (Master Search), **Canais**, **Filmes** e **Séries**. A reprodução usa FFmpeg e SDL2.

[Baixar FNSTV.nro](https://github.com/feliphexp/FNS-TV/releases/latest/download/FNSTV.nro) · [Ver releases](https://github.com/feliphexp/FNS-TV/releases) · [Baixar código-fonte](https://github.com/feliphexp/FNS-TV/releases/latest/download/FNS-TV-fonte.zip)

## Instalação

1. Baixe `FNSTV.nro` da release atual e copie para `switch/FNSTV/FNSTV.nro` no microSD. Se estiver usando a versão 1.2.0 ou superior, basta abrir o app com internet para receber a atualização automática.
2. Abra **FNS TV** pelo hbmenu. Para dar mais memória ao player, abra um jogo mantendo **R** pressionado até aparecer o hbmenu em modo aplicativo, se o seu pack usa o atalho padrão.
3. Digite o usuário e a senha da assinatura IPTV, marque **Salvar login neste Switch** se desejar evitar redigitar nos próximos acessos e selecione **Entrar**. O app consulta os servidores cadastrados em grupos de até quatro conexões simultâneas e conecta no primeiro que confirma uma conta ativa na API Xtream.

Cada servidor é consultado primeiro por HTTPS com validação de certificado. Quando a API daquele servidor não responde por HTTPS, o app tenta HTTP e exibe o indicador **HTTP** (em âmbar) ou **HTTPS** (em verde) no canto superior direito da barra. Ao usar **ZL (Sair da conta)**, qualquer senha salva localmente é removida.

## Atualização automática

O app consulta a última release estável deste repositório toda vez que abre. Se houver uma versão mais recente, baixa `FNSTV.nro` em segundo plano, valida o tamanho, o SHA-256 publicado pelo GitHub e os metadados do executável. Depois instala o novo arquivo no microSD e avisa quando estiver pronto.

Pressione **+** após o aviso para aplicar a atualização. Se o hbmenu retornar à lista, abra a FNS TV de novo. O app guarda a versão anterior ao lado do executável como `FNSTV.nro.bak`. Para restaurá-la pelo microSD, renomeie o arquivo atual e remova o sufixo `.bak` da cópia anterior.

## Catálogo, favoritos e reprodução

- **Início:** exibe informações da conta (incluindo data de validade quando informada pelo provedor), **Continue assistindo** para filmes e episódios e **Canais recentes** para acesso imediato aos últimos canais assistidos.
- **Favoritos:** pressione **-** (Minus) sobre qualquer canal, filme ou série (inclusive durante a reprodução) para adicionar ou remover dos Favoritos.
- **Buscar (Master Search):** busca instantânea sem distinção de acentos nas três seções do catálogo.
- **Canais, Filmes e Séries:** categorias à esquerda, títulos ao centro e prévia + detalhes/EPG à direita. O catálogo é carregado sob demanda por seção para economizar memória.
- **Player em tela cheia:** suporta até 60 FPS no loop de reprodução, troca de faixa de áudio (**X**), modos de tela/proporção (**Y**: Original, Preencher ou Tela cheia), prévia de cenas na linha do tempo (**← / →**) e retomada automática.

## Controles

| Controle | Função |
|---|---|
| L / R | Trocar de aba (`Início`, `Favoritos`, `Buscar`, `Canais`, `Filmes`, `Séries`) |
| A / B | Abrir ou voltar. Na lista, A inicia a prévia e A de novo abre em tela cheia |
| - (Minus) | Adicionar ou remover item dos **Favoritos** (★) |
| Y | Abrir a busca global (**Buscar**) |
| X | Mostrar o guia de programação (EPG) do canal com foco |
| ← / → | Alternar entre categorias e conteúdo, ou navegar pelos cartões no Início |
| ↑ / ↓ | Navegar na coluna selecionada ou alternar entre seções no Início |
| ZR / ZL | Atualizar o catálogo ou sair da conta |
| + | Fechar o aplicativo ou aplicar uma atualização instalada |
| A durante o player | Pausar/continuar (VOD) ou confirmar cena na prévia |
| ← / → durante VOD | Abrir prévia de cena e mover 10 segundos na linha do tempo |
| X durante o player | Alternar faixa de áudio (quando houver múltiplas faixas) |
| Y durante o player | Alternar modo de tela (`Original`, `Preencher`, `Tela cheia`) |
| B durante o player | Cancelar prévia ou sair da tela cheia |

## Compilação no Windows

Execute `./build.ps1` no PowerShell com devkitPro, devkitA64, libnx, switch-tools e os portlibs de Switch para SDL2, SDL2_image, SDL2_ttf, FFmpeg e libcurl instalados. O script usa `C:/devkitPro` como padrão e aceita `-DevkitPro` para outro local. O executável gerado é copiado para `switch/FNSTV/` do pack.

Para compilar com seus servidores, use `include/providers.example.hpp` como modelo de `include/providers.local.hpp`. O arquivo local de configuração fica fora do pacote de código-fonte. Para publicar uma nova versão oficial, atualize `appVersion` em `source/version.hpp`, compile e anexe `FNSTV.nro` a uma release estável marcada como a mais recente. A tag deve seguir o formato `vX.Y.Z` e corresponder à versão incorporada no arquivo.

- [Exemplos oficiais do libnx](https://github.com/switchbrew/switch-examples)
- [Referência da API Xtream compatível](https://vateron-media.github.io/XC_VM/2.6.5/_media/swagger-ui.html?spec=player)
- [Documentação do FFmpeg](https://ffmpeg.org/doxygen/7.1/group__lavf__decoding.html)
- [Código-fonte e pacotes do devkitPro](https://github.com/devkitPro/pacman-packages)
