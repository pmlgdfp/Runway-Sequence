# Runway Sequence

Fitas eletrónicas para a torre, no EuroScope.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Runway-Sequence/releases/latest) · [Manual em PDF](manual/Runway-Sequence-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Runway-Sequence/total?label=downloads)

![Runway Sequence](images/rsq-board.png)

## Instalar e usar, em resumo

1. Descarrega [`Runway-Sequence-Quick.exe`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. As duas listas aparecem no radar. Escreve `.LFRSEQ` e carrega em <kbd>Enter</kbd> para fechar ou abrir a **RWY Sequence**, e `.LFRDSEQ` para a **DEP Sequence**.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Runway Sequence** dá à torre duas listas de fitas eletrónicas, uma ao lado da outra. Cada avião tem uma fita.

- **DEP Sequence**: as partidas paradas, com plano de voo, à espera da autorização ou do push.
- **RWY Sequence**: os aviões a mexer. As partidas depois do push e as chegadas, desde a final até ao stand. A fita vermelha é a pista.

### Para que serve

- Ver logo quem já tem a autorização e quem ainda não tem.
- Saber pela cor se um voo com **CTOT** ainda tem de esperar ou se já pode sair.
- Seguir cada avião do push até à descolagem, e da final até ao stand.
- Ordenar as chegadas e as partidas, arrastando as fitas.
- Ver as mesmas listas que os outros controladores que também tenham o plugin.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.
- Uma posição de torre ou de solo. Ligado como observador também funciona, mas aí as fitas só se mexem no teu ecrã.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Runway-Sequence/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Runway-Sequence-Quick.exe`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Runway-Sequence-Setup.exe`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Runway-Sequence.zip`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Runway-Sequence.dll`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Runway-Sequence-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Runway Sequence** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Runway-Sequence-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Runway-Sequence-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Runway-Sequence.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Runway-Sequence.dll**.
3. Clica em **Runway Sequence** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Ground Radar display**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Runway-Sequence-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Runway-Sequence-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Runway Sequence**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

### Que aeroporto

O plugin trabalha com o aeroporto do teu indicativo: com `LPPT_TWR` é Lisboa, com `EGLL_GND` é Heathrow. Se o indicativo não disser (num centro, por exemplo), usa o aeroporto da pista ativa no EuroScope.

Para escolher à mão escreve `.LFRAIRPORT` e o código ICAO, por exemplo `.LFRAIRPORT EGLL`. `.LFRAIRPORT` sozinho volta ao automático.

As fitas servem **uma pista de cada vez**: a que estiver ativa no EuroScope.

## As duas listas

### As partes

![A DEP Sequence, à esquerda, e a RWY Sequence, à direita](images/rsq-board-numbered.png)

| N.º | O que é |
|---|---|
| **1** | **Por hora de saída**, com ou sem autorização. |
| **2** | **CTOT**, no lugar da hora de saída. A cor diz se está na hora. |
| **3** | **CLR**: clica quando dás a autorização. Fica verde. |
| **4** | Casa para uma letra tua, por exemplo o lado do push ou o caminho do taxi (`E`, `W`). |
| **5** | **Por cima da vermelha**: na pista ou no ar. Podem estar lá várias; a que está mais perto da vermelha é a próxima. |
| **6** | **A fita vermelha é a pista.** |
| **7** | **Por baixo da vermelha**: no chão, a mexer. |
| **8** | Puxa o canto para mudar o tamanho. As duas listas têm um. |

### O que diz cada fita

![Em cima, uma partida na DEP Sequence. Em baixo, uma chegada](images/rsq-strip-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Indicativo, tipo de avião e esteira. Clicar no **tipo** abre o plano de voo. |
| **2** | Destino e stand. Numa chegada é a origem. Clicar no **destino** também abre o plano de voo. |
| **3** | SID e pista. Clicar na **SID** abre a lista. Pode dizer **RWY HDG**, uma proa (`HDG 230`) ou um ponto (`DCT EVURA`). Numa chegada é a STAR e num VFR é o ponto ou o circuito. |
| **4** | Nível pedido e squawk. Numa chegada é o nível autorizado. |
| **5** | Hora de saída ou **CTOT** e, na DEP Sequence, o botão **CLR**. Numa chegada é a hora a que aterra. |
| **6** | Casa para a letra. Clica nela e escreve; o botão direito apaga. |

As partidas são **azuis** e as chegadas **amarelas**.

## Passo a passo

### Dar a autorização

1. Procura o avião na **DEP Sequence**. Entra sozinho assim que manda o plano de voo.
2. Se faltar alguma coisa, clica no sítio da **SID**, da **pista** ou do **squawk**, mesmo vazio, e escolhe na lista.
3. Lê a autorização ao piloto e clica em **CLR**.

### A SID, RWY HDG e a rota

Clica na **SID** de uma partida, em qualquer das listas. Abre a lista das SIDs da pista dela.

![A lista que abre ao clicar na SID e, ao lado, a que abre com HDG...](images/rsq-sid.png)

- **Uma SID**: fica no plano de voo, como na lista do EuroScope.
- **RWY HDG**: a fita passa a dizer **RWY HDG** em vez da SID, também nos outros controladores com o plugin. No EuroScope fica dada a proa da pista, para quem não o tem. Sai quando escolheres uma SID, quando mudar a pista ou quando a aproximação der outra proa ou um direto.
- **HDG...** e **DCT...**: uma proa, ou um ponto, para depois de descolar. A fita diz, por exemplo, `HDG 230` ou `DCT EVURA` até o avião descolar, e fica também dado no EuroScope. Para tirar, abre a mesma lista e escolhe `---`.
- **Edit route...**: abre o plano de voo do EuroScope, onde mudas a rota.

Depois de descolar, com as **Radar Labels** e as **Routes and Vectors** (ou com o **LPPC Tools**), a etiqueta continua a dizer **RWY HDG** e a rota é só a linha em frente à pista, com as horas.

![Uma partida com RWY HDG, já no ar](images/rsq-hdg.png)

Num voo **VFR**, essa casa diz o primeiro ponto do plano de voo. Clica nela para escolher **CIRCUIT** ou um ponto, ou **Write...** para escreveres tu. **AUTO** volta ao plano de voo.

Clicar no **tipo de avião** ou no **destino** abre logo o plano de voo. Com o rato por cima, a rota aparece na linha de baixo do EuroScope.

### O CTOT

Quando um voo tem **CTOT**, ele aparece no lugar da hora de saída, com um **C** à frente (por exemplo `C1143`). A fita fica na ordem da hora a que tem de sair do stand.

| Cor | DEP Sequence | RWY Sequence |
|---|---|---|
| **Amarelo** | Ainda é cedo para o push. | Ainda é cedo para descolar. |
| **Verde** | Está na hora do push. | Está na hora de descolar. |
| **Vermelho** | Está a acabar ou já passou. | Está a acabar ou já passou. |

A descolagem pode ser de 5 minutos antes a 10 minutos depois do CTOT. Fica vermelho nos últimos 3 minutos. Na DEP Sequence, a cor já conta com o tempo de rolagem.

O plugin lê os CTOT da rede em `viff-system.network`, uma vez por minuto, enquanto estás ligado.

### Uma partida, do push até ao ar

1. Põe o estado **PUSH** no EuroScope, como sempre, ou arrasta a fita para cima da **RWY Sequence**: fica com o **PUSH** posto. A fita passa de uma lista para a outra e leva a letra com ela.
2. Com **TAXI**, continua por baixo da vermelha. Arrasta as fitas para as pôr pela ordem em que vão sair.
3. Com **LINE UP** ou **TAKE OFF**, passa sozinha para cima da vermelha. Ao contrário também dá: arrasta-a para cima e fica com o **LINE UP**; para baixo, volta ao **TAXI**.
4. Depois de descolar, sai da lista quando a aproximação assume o voo.

Por cima da vermelha, as partidas podem ter o botão **T/O**. Clica nele quando autorizas a descolagem: fica verde e o estado passa a **TAKE OFF**. Outro clique volta a **LINE UP**. O botão aparece sozinho onde o Ground Radar tem os avisos de pista ligados (**CBM** na barra dele) ou com `.LFRVL`.

![Uma partida com a descolagem autorizada](images/rsq-to.png)

Os avisos do Ground Radar usam estes estados. Com eles certos, **NO TOF CLR** só aparece em quem descola sem autorização.

Uma partida que volta ao stand regressa à **DEP Sequence** 5 segundos depois.

### Alinhar atrás de outro

Com um avião na final e outro à espera, podes já dar o **line up behind**. Arrasta a partida para cima da vermelha e larga-a **atrás da chegada**, ou seja, por cima da fita dela.

![SAS2812 alinha depois de TAP1907 pousar](images/rsq-behind.png)

- A fita diz **BEHIND** e o estado continua **TAXI**.
- Quando a chegada pousa e passa pelo avião que espera, ou livra a pista, ele fica com o **LINE UP** sozinho.
- Se a chegada borregar, a fita continua com **BEHIND** e és tu que decides.
- Atrás de outra partida é igual: fica com o **LINE UP** quando a da frente já vai a descolar.
- Para alinhar antes da chegada, larga a fita mais perto da vermelha.

### Uma chegada

1. Entra sozinha na **RWY Sequence**, por cima da vermelha, pouco antes de chegar à final. Um voo VFR entra quando a torre o assume.
2. Quando livrar a pista, arrasta a fita para baixo da vermelha.
3. Sai sozinha 5 segundos depois de entrar no stand.

Para mudar a **stand**, clica nela e escolhe uma na lista. As ocupadas dizem quem lá está. **AUTO** volta à escolha automática e **Write...** deixa escrever. Qualquer controlador com o plugin a pode mudar, aqui ou no menu do Ground Radar, mesmo que o voo esteja assumido por outro.

As chegadas também podem ter dois botões: **V**, aproximação visual, e **L**, autorizado a aterrar. Ficam verdes quando os ligas. Escreve `.LFRVL` para os pores, e outra vez para os tirares.

![Uma chegada com o **L** ligado](images/rsq-vl.png)

### Mudar uma fita de sítio

1. Carrega com o botão esquerdo em qualquer sítio da fita, menos na casa da letra, e arrasta. Uma linha branca mostra onde vai ficar.
2. Larga-a. Na **DEP Sequence**, as outras continuam por hora de saída.

> [!NOTE]
> Clicar no indicativo sem arrastar só seleciona o avião. O botão direito no indicativo tira a fita da lista: volta quando o estado do voo no chão mudar.

### Tamanho, sítio e muitos aviões

Arrasta cada lista pela barra do título. Puxa o canto de baixo: para o lado muda o tamanho das fitas nas duas listas, para baixo muda quantas cabem.

Quando as fitas de baixo não cabem, a vermelha sobe para lhes dar espaço; quando não cabem as de cima, desce. Se mesmo assim faltarem, aparece no título quantas são (por exemplo `+4`). Clica aí para ver as seguintes.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRSEQ` | Abre ou fecha a RWY Sequence. |
| `.LFRDSEQ` | Abre ou fecha a DEP Sequence. |
| `.LFRSEQ 90` | Tamanho das fitas das duas listas, em percentagem (70 a 200). |
| `.LFRSEQ 6 14` | Quantas fitas cabem por cima e por baixo da vermelha. |
| `.LFRDSEQ 12` | Quantas fitas cabem na DEP Sequence (3 a 30). |
| `.LFRVL` | Põe ou tira os botões **V** e **L** nas chegadas e **T/O** nas partidas. |
| `.LFRFINAL 10` | Até que distância, em NM, as chegadas entram sozinhas na final. Com 0, só entram quando a torre assume. |
| `.LFRSYNC` | Liga ou desliga a partilha com os outros controladores. |
| `.LFRTIDY` | Arruma as janelas do radar de solo sem taparem o mapa nem umas às outras. |
| `.LFRAIRPORT XXXX` | Escolhe o aeroporto. |

## Com mais controladores

Quando há mais do que um controlador do aeroporto com o plugin, cada um só mexe nas suas fitas. As dos outros vês, mas não as arrastas nem lhes escreves, a não ser a stand de uma chegada.

| Posição | Mexe em |
|---|---|
| **GND** | A **DEP Sequence** e o que está por baixo da vermelha. Nunca põe fitas por cima. |
| **TWR**, com GND ligada | O que está por cima da vermelha. Puxa as partidas para cima e manda as chegadas para baixo. |
| **TWR**, sem GND | Tudo. |
| **APP**, **CTR** e outras acima | Tudo, quando não há ninguém abaixo delas. |

Uma posição sem o plugin, ou com as listas fechadas, não conta: nesse caso, a GND também pode tirar as chegadas de cima.

O que um muda à mão nas duas listas aparece nos outros em 1 a 3 segundos: a ordem, as fitas tiradas, a letra, a stand, **RWY HDG**, a proa ou o ponto, **V**, **L** e **T/O**. Quem se liga mais tarde recebe tudo.

A autorização, a SID, a pista, o squawk e os estados **PUSH**, **TAXI** e **LINE UP** são os do EuroScope: todos os controladores os veem, com ou sem o plugin.

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Uma partida não aparece na DEP Sequence. | Vê se o piloto já mandou o plano de voo e se a origem é o teu aeroporto. Se já tiver **PUSH** ou **TAXI**, está na RWY Sequence. |
| Não consigo arrastar uma fita. | Passa o rato por cima dela: diz quem a pode mexer. Com a GND e a TWR ligadas, cada uma só mexe nas suas. Para mexeres em tudo só no teu ecrã, escreve `.LFRSYNC`. |
| Arrastei a fita para a RWY Sequence e ela não passou. | Outro controlador tem o voo assumido. Só ele pode pôr o **PUSH**. |
| Não vejo nenhum CTOT. | Só aparece nos voos a que a rede deu um. Há muitos dias em que não há nenhum. |
| Tirei uma fita e ela não volta. | Volta quando o estado do voo no chão mudar, por exemplo com um **PUSH**. |
| Continuo a ver a lista antiga, com uma linha amarela. | Tens outra ferramenta desta família numa versão anterior. Instala a versão nova de todas as que usas. |
| Só vejo uma das listas. | Escreve `.LFRSEQ` para a RWY Sequence ou `.LFRDSEQ` para a DEP Sequence. |
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Runway-Sequence/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Siglas

| Sigla | Significado |
|---|---|
| CTOT | Hora calculada de descolagem (slot) |
| EOBT | Hora prevista de saída da stand |
| SID | Saída normalizada |
| STAR | Chegada normalizada |
| TWR | Torre |
| VFR | Voo visual |

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Runway-Sequence
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
