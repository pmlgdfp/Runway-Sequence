# Runway Sequence

Fitas eletrónicas para a torre, no EuroScope.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/Runway-Sequence-Manual-PT.pdf)

![Runway Sequence](images/rsq-board.png)

## Instalar e usar, em resumo

1. Descarrega [`Runway-Sequence-Setup.exe`](download/Runway-Sequence-Setup.exe?raw=true), fecha o EuroScope e abre o instalador. Escolhe a pasta **Plugins** do pacote da tua vACC.
2. Abre o EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Runway-Sequence.dll**. Na mesma janela, passa os teus ecrãs para a lista **Allowed to draw on types**.
3. A janela aparece no radar. Escreve `.LFRSEQ` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

## Introdução

### O que é

O **Runway Sequence** é um quadro de fitas eletrónicas para a posição de torre. Cada avião e cada viatura tem uma fita, e o quadro mostra num instante quem está no ar, quem está na pista e quem está no chão.

### Para que serve

- Saber sempre se a pista está livre (barra amarela) ou ocupada (barra vermelha).
- Ordenar as chegadas e as partidas, arrastando as fitas.
- Ser avisado, com som, se alguém entrar na pista sem lá ter a fita.
- Ver a mesma lista que os outros controladores que também tenham o plugin.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.
- Uma posição de torre ou de solo. O plugin também funciona ligado como observador, mas aí as fitas só se mexem no teu ecrã.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Runway-Sequence-Setup.exe`](download/Runway-Sequence-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`Runway-Sequence.zip`](download/Runway-Sequence.zip?raw=true) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Runway-Sequence.dll`](download/Runway-Sequence.dll?raw=true) | Só o plugin. |

### Com o instalador

1. Fecha o EuroScope.
2. Abre **Runway-Sequence-Setup.exe**. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim.

### À mão

1. Fecha o EuroScope.
2. Copia **Runway-Sequence.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Runway-Sequence.dll**.
3. Clica em **Runway Sequence** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Ground Radar display**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** fecha o EuroScope e instala por cima, ou troca o **Runway-Sequence.dll** pelo novo. As posições das janelas ficam guardadas.

**Tirar:** em **OTHER SET** > **Plug-ins...**, escolhe **Runway Sequence**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava: nenhum ficheiro dele é mudado.

### Que aeroporto

O plugin trabalha com o aeroporto do teu indicativo: com `LPPT_TWR` é Lisboa, com `EGLL_GND` é Heathrow. Se o indicativo não disser (num centro, por exemplo), usa o aeroporto da pista ativa no EuroScope.

Para escolher à mão escreve `.LFRAIRPORT` e o código ICAO, por exemplo `.LFRAIRPORT EGLL`. `.LFRAIRPORT` sozinho volta ao automático.

As fitas servem **uma pista de cada vez**: a que estiver ativa no EuroScope.

## O quadro

### As três partes

![O quadro das fitas](images/rsq-board-numbered.png)

| N.º | O que é |
|---|---|
| **1** | **Airborne**: quem está no ar. Chegadas e partidas que já descolaram. |
| **2** | Uma **fita**. Arrasta-se para mudar de sítio. |
| **3** | **Stand** da chegada: clica para escolher outra. |
| **4** | **V** é aproximação visual e **L** é autorizado a aterrar. Ficam verdes quando os ligas. |
| **5** | Casa livre: clica e escreve uma letra (por exemplo `E`, `W` ou `L`). |
| **6** | **Runway**: amarela é livre, vermelha é ocupada. As fitas de quem está na pista ficam logo por baixo. |
| **7** | Fita verde de uma **viatura**. |
| **8** | **On Ground**: quem está no chão, fora da pista. |
| **9** | Puxa o canto para mudar o tamanho. |

### O que diz cada fita

![Uma fita de partida](images/rsq-strip-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Origem, indicativo e destino. |
| **2** | Tipo de avião e esteira, squawk e velocidade do plano de voo. |
| **3** | Níveis: em cima o de agora, com a seta (para cima é partida, para baixo é chegada); em grande o autorizado; em baixo o pedido. |
| **4** | Partida: pista, stand e QNH. `ST` quer dizer que ainda não tem stand. |
| **5** | **CLR**, a autorização: clica para a marcar como dada (fica bege). Por baixo, a SID. |
| **6** | Casas livres, para as letras que quiseres. |
| **7** | Três pontos da rota, com a hora em cada um. A EOBT está a verde. |
| **8** | Chegada: pista, stand e QNH. Numa partida fica a cinzento. |
| **9** | Código do controlador que tem o avião e, por cima, as regras de voo quando não é IFR do princípio ao fim: `V`, `Y` ou `Z`. |

| Cor | Quem é |
|---|---|
| Azul | Partida. |
| Verde-água e bege | Chegada. |
| Amarelo | Voo local: parte e chega ao mesmo aeroporto. |
| Verde | Viatura. |

## Passo a passo

### Mudar uma fita de sítio

1. Carrega na fita com o botão esquerdo e arrasta. Uma cópia segue o rato.
2. Larga-a no sítio novo: noutra posição da lista, na barra **Runway** ou noutra parte do quadro.

> [!NOTE]
> Clicar numa fita sem arrastar seleciona o avião. O botão direito tira a fita do quadro.

### Uma partida, do princípio ao fim

1. Quando dás **PUSH** ou **TAXI**, ou quando a torre assume o voo, a fita entra sozinha em **On Ground**.
2. Deste a autorização? Clica em **CLR**.
3. Ao alinhar, põe o estado **LINE UP** ou **TAKE OFF** (ou arrasta a fita para a pista). A barra fica vermelha.
4. Quando o avião descola, a fita passa sozinha para **Airborne** e a barra volta a amarelo.

### Uma chegada

1. A fita entra em **Airborne** quando a torre assume o voo, ou sozinha a 10 NM na final.
2. Carrega em **L** quando autorizas a aterragem.
3. Ao aterrar, a fita passa sozinha para a pista.
4. Quando o avião livra a pista, passa para **On Ground**. Ao parar na stand, sai do quadro.

### Revista da pista com o follow me

![A viatura na pista: a barra fica vermelha](images/rsq-vehicle.png)

1. Botão direito em **Airborne**, em **On Ground** ou na barra da pista.
2. Escreve o nome da viatura e o que vai fazer, por exemplo `NAVMAN1 follow me`, e carrega em <kbd>Enter</kbd>.
3. Quando a autorizares a entrar, arrasta a fita dela para a barra **Runway**.
4. No fim, arrasta-a para **On Ground**, ou tira-a com o botão direito.

### O aviso de pista

![O aviso: a barra pisca com o indicativo de quem entrou](images/rsq-alert.png)

O aviso aparece em dois casos: alguém **entra na pista sem a fita lá**, ou alguém **vai aterrar com a pista ocupada**. A barra pisca, aparece o indicativo e ouve-se um som.

1. Resolve primeiro com o piloto ou com a viatura.
2. Se a entrada é para ficar, arrasta a fita para a pista: o aviso acaba.
3. Para calar só o som, clica na barra.

> [!WARNING]
> O aviso é uma ajuda e só vê o que a VATSIM transmite. Olha sempre para o radar de solo e para a pista.

### Escolher a stand

1. Clica no quadrado da stand (ou em `ST`).
2. Escolhe uma na lista. As ocupadas dizem quem lá está.
3. **AUTO** volta à escolha automática; **Write...** deixa escrever.

### Tamanho e sítio

Arrasta o quadro pela barra de cima e puxa o canto de baixo para mudar o tamanho. Com muitas fitas, o quadro encolhe sozinho para não tapar as outras janelas. Se mesmo assim não couberem todas, aparece `+2` (ou outro número) à direita de **On Ground**.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRSEQ` | Abre ou fecha o quadro. |
| `.LFRSEQ 90` | Tamanho das fitas, em percentagem (60 a 200). |
| `.LFRRWY` | Liga ou desliga o aviso de pista. |
| `.LFRFINAL 10` | Distância, em NM, a que as chegadas entram sozinhas. Com 0, só entram quando a torre assume. |
| `.LFRTIDY` | Arruma as janelas do radar de solo sem taparem o mapa nem umas às outras. |
| `.LFRAIRPORT XXXX` | Escolhe o aeroporto. |

### Partilhado entre controladores

Com o plugin em dois ou mais controladores do mesmo aeroporto, o que um muda à mão aparece nos outros em 1 a 3 segundos: a ordem, as fitas tiradas, a letra, a stand, **V**, **L** e as viaturas. Quem se liga mais tarde recebe a lista toda.

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Uma partida não entra no quadro. | Precisa de um estado no chão (**PUSH**, **TAXI**, **LINE UP** ou **TAKE OFF**) ou de ser assumida pela torre. |
| Tirei uma fita e ela não volta. | Volta quando o estado do voo no chão mudar, por exemplo com um **PUSH** novo. |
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
| FOD | Objetos soltos na pista |
| QNH | Pressão para o altímetro |
| RFL | Nível pedido no plano de voo |
| SID | Saída normalizada |
| TWR | Torre |
| VFR | Voo visual |

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Runway-Sequence
```

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
