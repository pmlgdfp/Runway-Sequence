# Runway Sequence

Fitas eletrónicas para a torre, no EuroScope.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Runway-Sequence/releases/latest) · [Manual em PDF](manual/Runway-Sequence-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Runway-Sequence/total?label=downloads)

![Runway Sequence](images/rsq-board.png)

## Instalar e usar, em resumo

1. Descarrega [`Runway-Sequence-Quick.exe`](https://github.com/pmlgdfp/Runway-Sequence/releases/latest/download/Runway-Sequence-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFRSEQ` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Runway Sequence** é um quadro de fitas eletrónicas para a torre. Cada avião tem uma fita. Em cima estão os que voam, ao meio os que estão na pista e em baixo os que estão no chão.

### Para que serve

- Dar a autorização às partidas: todos os aviões no chão com plano de voo aparecem no quadro.
- Saber sempre se a pista está livre (linha amarela) ou ocupada (linha vermelha).
- Ordenar as chegadas e as partidas, arrastando as fitas.
- Ser avisado, com som, se alguém entrar na pista sem autorização.
- Ver a mesma lista que os outros controladores que também tenham o plugin.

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

## O quadro

### As partes do quadro

![O quadro das fitas, com um avião na pista](images/rsq-board-numbered.png)

| N.º | O que é |
|---|---|
| **1** | **No ar**: por cima da linha. O que está mais perto da linha é o próximo. |
| **2** | **V** é aproximação visual e **L** é autorizado a aterrar. Ficam verdes quando os ligas. |
| **3** | Casa para uma letra tua (por exemplo `E`, `W` ou `L`). |
| **4** | A **linha da pista**, com o nome dela. Amarela é livre, vermelha é ocupada. |
| **5** | **Na pista**: a fita fica dentro do vermelho. |
| **6** | **No chão, já a mexer**: START UP, PUSH, TAXI, e as chegadas que já livraram a pista. |
| **7** | **No chão, parados**: por hora de saída. |
| **8** | **CLR**: verde quando a autorização já foi dada. |
| **9** | Puxa o canto para mudar o tamanho. |

### O que diz cada fita

![Uma fita de partida](images/rsq-strip-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Indicativo, tipo de avião e esteira. |
| **2** | Destino e stand. Numa chegada é a origem. |
| **3** | SID e pista. Numa chegada é a STAR. |
| **4** | Nível pedido e, por baixo, o autorizado. |
| **5** | Squawk e, por baixo, o QNH. |
| **6** | Hora de saída e o botão **CLR**. Numa chegada é a hora a que aterra, com **V** e **L**. |
| **7** | Casa para a letra. |

O que ainda falta aparece a cinzento, com o nome: `ST`, `SID`, `RWY`, `CFL`, `SSR`.

| Cor | Quem é |
|---|---|
| Azul | Partida. |
| Amarelo | Chegada. |
| Vermelho a piscar | O avião que causou o aviso. |

## Passo a passo

### Dar a autorização

1. Procura o avião na parte de baixo. Entra sozinho assim que manda o plano de voo.
2. Clica no que falta: **SID**, **RWY**, **CFL** ou **SSR**. Abre a lista para escolheres.
3. Lê a autorização ao piloto e clica em **CLR**: fica verde.

### Uma partida, até ao ar

1. Com **START UP**, **PUSH** ou **TAXI**, a fita sobe para junto da pista.
2. Com **LINE UP** ou **TAKE OFF**, passa para a pista e a linha fica vermelha. Também a podes arrastar para lá.
3. Quando descola, passa sozinha para cima e a linha volta a amarelo.

### Uma chegada

1. Entra em cima quando a torre assume o voo, ou sozinha a 10 NM na final.
2. Carrega em **L** quando a autorizas a aterrar.
3. Ao aterrar, passa sozinha para a pista.
4. Quando livra a pista, desce para os que estão no chão. Ao parar na stand, sai do quadro.

Se o piloto mandar o plano do voo seguinte, a fita volta a entrar, já como partida.

### Mudar uma fita de sítio

1. Carrega na fita com o botão esquerdo e arrasta. Uma cópia segue o rato.
2. Larga-a onde a queres. Fica nesse sítio, e as que estão por cima dela também.

> [!NOTE]
> Clicar numa fita sem arrastar seleciona o avião. O botão direito tira a fita do quadro.

### O aviso de pista

![O aviso: a linha pisca com o indicativo de quem entrou](images/rsq-alert.png)

O aviso aparece em dois casos: alguém **entra na pista sem a fita lá**, ou alguém **aterra com a pista ocupada e sem o L ligado**. A linha pisca, aparece o indicativo e ouve-se um som.

1. Resolve primeiro com o piloto.
2. Se a entrada é para ficar, arrasta a fita para a pista: o aviso acaba. Numa chegada, basta carregar em **L**.
3. Para calar só o som, clica na linha.

> [!WARNING]
> O aviso é uma ajuda e só vê o que a VATSIM transmite. Olha sempre para o radar de solo e para a pista.

### Escolher a stand

1. Clica na stand (ou em `ST`).
2. Escolhe uma na lista. As ocupadas dizem quem lá está.
3. **AUTO** volta à escolha automática; **Write...** deixa escrever.

### Muitos aviões

Quando não cabem todos, a linha da pista sobe para dar espaço em baixo. Se mesmo assim faltarem, a linha diz quantos (por exemplo `+4`) e a roda do rato anda na lista.

### Tamanho e sítio

Arrasta o quadro pela barra de cima e puxa o canto de baixo para mudar o tamanho.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRSEQ` | Abre ou fecha o quadro. |
| `.LFRSEQ 90` | Tamanho das fitas, em percentagem (70 a 200). |
| `.LFRSEQ 5 15` | Quantas fitas cabem por cima e por baixo da linha. |
| `.LFRRWY` | Liga ou desliga o aviso de pista. |
| `.LFRFINAL 10` | Distância, em NM, a que as chegadas entram sozinhas. Com 0, só entram quando a torre assume. |
| `.LFRSYNC` | Liga ou desliga a partilha com os outros controladores. |
| `.LFRTIDY` | Arruma as janelas do radar de solo sem taparem o mapa nem umas às outras. |
| `.LFRAIRPORT XXXX` | Escolhe o aeroporto. |

### Partilhado entre controladores

Com o plugin em dois ou mais controladores do mesmo aeroporto, o que um muda à mão aparece nos outros em 1 a 3 segundos: a ordem, as fitas tiradas, a letra, a stand, **V** e **L**. Quem se liga mais tarde recebe a lista toda.

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Uma partida não entra no quadro. | Vê se o piloto já mandou o plano de voo e se a origem é o teu aeroporto. |
| Tirei uma fita e ela não volta. | Volta quando o estado do voo no chão mudar, por exemplo com um **PUSH**. |
| O aviso toca quando não deve. | Põe a fita na pista antes de autorizares a entrada, ou desliga o aviso com `.LFRRWY`. |
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Runway-Sequence/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Siglas

| Sigla | Significado |
|---|---|
| APP | Aproximação |
| CFL | Nível autorizado |
| EOBT | Hora prevista de saída da stand |
| QNH | Pressão para o altímetro |
| RFL | Nível pedido no plano de voo |
| SID | Saída normalizada |
| STAR | Chegada normalizada |
| TWR | Torre |
| VFR | Voo visual |

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Runway-Sequence
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
