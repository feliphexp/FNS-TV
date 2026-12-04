# FNS TV

<img src="Logo%20FNS%20TV.png" width="176" alt="Logo FNS TV">

Homebrew de IPTV para Nintendo Switch criado por **FNS Oficial**. O app tem as seções **Início**, **Master Search**, **Canais**, **Filmes** e **Séries**. A reprodução usa FFmpeg e SDL2.

[Baixar FNSTV.nro](https://github.com/feliphexp/FNS-TV/releases/latest/download/FNSTV.nro) · [Ver releases](https://github.com/feliphexp/FNS-TV/releases) · [Baixar código-fonte](https://github.com/feliphexp/FNS-TV/releases/latest/download/FNS-TV-fonte.zip)

## Instalação

1. Baixe `FNSTV.nro` da release atual e copie para `switch/FNSTV/FNSTV.nro` no microSD. Se estiver usando uma versão anterior à 1.2.0, substitua o arquivo uma vez para ativar a atualização automática.
2. Abra **FNS TV** pelo hbmenu. Para dar mais memória ao player, abra um jogo mantendo **R** pressionado até aparecer o hbmenu em modo aplicativo, se o seu pack usa o atalho padrão.
3. Digite o usuário e a senha da assinatura IPTV e selecione **Entrar**. O app consulta os servidores cadastrados em grupos de até quatro conexões simultâneas e conecta no primeiro que confirma uma conta ativa na API Xtream. Os endereços ficam fora da interface.

Cada servidor é consultado primeiro por HTTPS com validação de certificado. Quando a API daquele servidor não responde por HTTPS, o app tenta HTTP. O HTTP transmite usuário e senha sem criptografia. A senha fica na sessão e é descartada ao sair do app ou da conta.

## Atualização automática

A partir da versão 1.2.0, o app consulta a última release estável deste repositório toda vez que abre. Se houver uma versão mais recente, baixa `FNSTV.nro` em segundo plano, valida o tamanho, o SHA-256 publicado pelo GitHub e os metadados do executável. Depois instala o novo arquivo no microSD e avisa quando estiver pronto.

Pressione **+** após o aviso para aplicar a atualização. Se o hbmenu retornar à lista, abra a FNS TV de novo. O app guarda a versão anterior ao lado do executável como `FNSTV.nro.bak`. Para restaurá-la pelo microSD, renomeie o arquivo atual e remova o sufixo `.bak` da cópia anterior.

## Catálogo e reprodução

Em **Canais**, **Filmes** e **Séries**, as categorias ficam à esquerda, os títulos ao centro e a prévia à direita. Capas, sinopses e programação são carregadas conforme o provedor disponibiliza os dados. O **Master Search** busca nas três seções.

O login abre o Início sem baixar o catálogo. Cada seção é carregada ao abrir a respectiva aba. Se o catálogo ultrapassar o limite de memória do app, um aviso indica que os resultados foram carregados parcialmente.

Com o foco em um canal, filme ou episódio, pressione **A** para iniciar na mini tela. Pressione **A** de novo sobre o mesmo item para ampliar para tela cheia. No modo portátil, os dois toques na linha fazem a mesma coisa. Para uma série, abra primeiro a lista de temporadas e episódios.

## Controles

| Controle | Função |
|---|---|
| L / R | Trocar de seção |
| A / B | Abrir ou voltar. Na lista, A inicia a prévia e A de novo abre em tela cheia |
| Y | Buscar canais, filmes e séries pelo nome |
| X | Mostrar o guia de programação do canal com foco |
| ← / → | Alternar entre categorias e conteúdo, ou mudar de cartão no Início |
| ↑ / ↓ | Navegar na coluna selecionada. Na coluna de categorias, a seleção atualiza a lista de títulos |
| ZR / ZL | Atualizar o catálogo ou sair da conta |
| + | Fechar o aplicativo ou aplicar uma atualização instalada |
| A durante um filme ou episódio | Pausar ou continuar |
| ← / → durante um filme ou episódio | Abrir a prévia e mover 10 segundos na linha do tempo, quando o vídeo permite navegação |
| A durante a prévia | Confirmar o tempo selecionado |
| B durante a prévia | Cancelar e voltar ao ponto anterior |

A prévia mostra uma cena do próprio vídeo e usa a conexão de reprodução existente. Você pode confirmar pelo tempo exibido enquanto a miniatura carrega. As setas também funcionam no direcional esquerdo. Canais ao vivo seguem com os controles de transmissão ao vivo.

**Continue assistindo** guarda o ponto de filmes e episódios no microSD a cada dez segundos durante a reprodução em tela cheia, ao voltar do player e ao sair pelo botão **+**. O histórico acompanha o usuário quando a busca automática conecta por outro servidor. A retomada depende de o vídeo aceitar navegação.

## Compilação no Windows

Execute `./build.ps1` no PowerShell com devkitPro, devkitA64, libnx, switch-tools e os portlibs de Switch para SDL2, SDL2_image, SDL2_ttf, FFmpeg e libcurl instalados. O script usa `C:/devkitPro` como padrão e aceita `-DevkitPro` para outro local. O executável gerado é copiado para `switch/FNSTV/` do pack.

Para compilar com seus servidores, use `include/providers.example.hpp` como modelo de `include/providers.local.hpp`. O arquivo local de configuração fica fora do pacote de código-fonte. Para publicar uma nova versão oficial, atualize `appVersion` em `source/version.hpp`, compile e anexe `FNSTV.nro` a uma release estável marcada como a mais recente. A tag deve seguir o formato `vX.Y.Z` e corresponder à versão incorporada no arquivo.

A decodificação de vídeo é feita por software. O formato e a taxa de quadros que o console consegue reproduzir dependem do stream. O player usa as rotas Xtream, aceita destinos HTTP e HTTPS indicados pelo provedor e testa formatos alternativos para os canais.

- [Exemplos oficiais do libnx](https://github.com/switchbrew/switch-examples)
- [Referência da API Xtream compatível](https://vateron-media.github.io/XC_VM/2.6.5/_media/swagger-ui.html?spec=player)
- [Documentação do FFmpeg](https://ffmpeg.org/doxygen/7.1/group__lavf__decoding.html)
- [Código-fonte e pacotes do devkitPro](https://github.com/devkitPro/pacman-packages)
