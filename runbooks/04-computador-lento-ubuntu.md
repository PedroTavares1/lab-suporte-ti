# Runbook 04 (Ubuntu): O computador está lento

**Ambiente:** Ubuntu 26.04.1 LTS, máquina virtual no VirtualBox, a partir do snapshot "Limpo", com 2 processadores virtuais · **Testado em:** 01/12/2026

Este é o mesmo pedido do [runbook 04 de Windows](04-computador-lento.md), refeito no Ubuntu com as ferramentas do Linux.

## Sintoma
"O computador está lento." É o chamado mais vago do atendimento de suporte: a causa pode estar na CPU (o processador), na memória, no disco ou na rede. No ensaio, o sintoma foi medido: a carga média de 1 minuto chegou a 38.77 numa máquina com 2 processadores (print 3), e dois processos `yes` apareceram no topo do `ps`, com 98.8% de CPU cada um (print 4). Do `uptime` ao `date`, o bloco dos prints 1 e 7 levou 4 segundos, e o do print 3 levou 10. Como a tela gráfica se comportou, por exemplo nos menus e nas janelas, **não foi medido**.

## Impacto
Uma pessoa trabalhando mais devagar, com travadas ao abrir programas e ao digitar. Urgência média. Alta se for um PC de atendimento ao público ou se a lentidão atingir várias pessoas ao mesmo tempo.

## Antes de começar
Perguntar: desde quando? Só neste PC? Mudou algo (programa novo, atualização)? Quantos programas e abas estão abertos? Dá para reiniciar agora, ou há trabalho aberto sem salvar?

**Antes de encerrar qualquer processo, anotar o nome e o PID.** Só encerrar um programa que a pessoa abriu e que dá para reconhecer. Processo do sistema ou da área de trabalho (`snapd` e `gnome-shell` apareceram nos prints 4 e 6, e o `systemd` no 6) não se encerra à mão: passar ao N2 (o segundo nível do suporte). É a regra que adoto. Não testei encerrar nenhum deles.

Termos:
- **Processo** é um programa em execução. Exemplo: cada `yes` do print 2 é um processo.
- **PID** (*process identifier*, número de identificação do processo) é o número que o sistema dá a cada processo. Exemplo: os dois `yes` tinham os PIDs 5200 e 5201 (print 4).
- **CPU** (*central processing unit*, o processador) é quem executa os programas. **Processador virtual** é a fatia de processador que o VirtualBox entrega à máquina virtual. Exemplo: esta máquina tem 2, e o `nproc` mostrou `2` (print 1).
- **Carga média** (*load average*) são três números: quantos processos, em média, estavam usando ou esperando a CPU (ou esperando o disco) nos últimos 1, 5 e 15 minutos. O número não é dividido pela quantidade de processadores: com 2 processadores, uma carga perto de 2 quer dizer CPU cheia (ver Fontes). Exemplo: `0.07, 0.26, 0.16` no print 1 e `38.77, 19.76, 8.23` no print 3.
- **`yes`** é um comando que repete a letra `y` sem parar (ver Fontes). Usei para gastar CPU. Exemplo: `yes > /dev/null` joga tudo o que ele escreve no `/dev/null`, um arquivo especial que descarta o que se grava nele, e sobra só o gasto de processador.
- **Segundo plano** (*background*) e **job**: o `&` no fim do comando faz ele rodar sem prender o Terminal, e o Bash dá um número a cada um, o job. Exemplo: `[1] 5200` é o job 1, com o PID 5200 (print 2; ver Fontes).
- **`vmstat`** mostra o uso da CPU ao vivo. O `vmstat 1 5` imprime 5 linhas, com 1 segundo entre elas. A primeira é a média desde que a máquina ligou. A coluna `id` é o tempo ocioso da CPU, em %: perto de 100, a CPU está livre, e perto de 0, está cheia (ver Fontes).
- **`ps`** lista os processos. O **%CPU** dele é o tempo de CPU que o processo usou dividido pelo tempo que ele está rodando, e não o valor do instante (ver Fontes). Exemplo: o `yes` com 98.8% (print 4) usou quase um processador inteiro desde que começou.
- **`pkill`** encerra processos pelo nome e, por padrão, envia o sinal SIGTERM, um pedido para o processo terminar. O `-x` exige o nome exato (ver Fontes). Exemplo: `pkill -x yes` (passo 5).
- **procps-ng** é o pacote que traz `ps`, `uptime`, `vmstat` e `pkill`. **uutils coreutils** é uma reescrita, na linguagem Rust, dos comandos básicos do Linux, que o Ubuntu usa como padrão desde a versão 25.10 (ver Fontes). Exemplo: nesta máquina, `ps`, `uptime`, `vmstat` e `pkill` são do procps-ng 4.0.4, e `yes` e `nproc` são do uutils 0.10.0 (print 8). No [runbook 05](05-disco-cheio-ubuntu.md), o `dd` e o `du` também eram do uutils.
- **Baseline** (medida de referência) é a medida tirada antes do defeito, para comparar com o depois. Exemplo: o print 1.
- **LTS** (*Long Term Support*) é uma versão do Ubuntu com suporte de longo prazo.

## Como o defeito foi provocado
Partindo do snapshot "Limpo", com o Terminal (a janela de comandos) aberto na conta `suporte`. Antes de cada bloco, digitei `clear` sozinho, que limpa a tela. Colei o bloco com Ctrl+Shift+V (no Terminal, o Ctrl+V sozinho não cola) e dei Enter. Todo bloco termina com `date`, que mostra a data e a hora. Os prints são só da janela da máquina virtual, com o Terminal maximizado e o texto ampliado. Depois de ligar a máquina e entrar, esperei alguns minutos parado antes do passo 1, para a medida de referência não pegar a atividade do boot. É uma precaução minha, e não medi logo depois de ligar. O `uptime` do print 1 mostra 5 minutos de máquina ligada. Ensaio em laboratório, dados fictícios.

**Passo 1: medida de referência (print 1).**

```
nproc; uptime; vmstat 1 5; date
```

O `nproc` mostra quantos processadores a máquina tem. O `uptime` mostra a hora, há quanto tempo a máquina está ligada, quantos usuários e a carga média.

Resultado (14:38:37): `nproc` deu `2`, e o `uptime` mostrou `14:38:33 up 5 min,  1 user,  load average: 0.07, 0.26, 0.16`. No `vmstat`, a primeira linha, a média desde que a máquina ligou, teve `id` 94, e as quatro seguintes, as do instante, tiveram `id` 97, 98, 98 e 100. A máquina estava parada.

**Passo 2: provocar o defeito (print 2).**

```
yes > /dev/null &
yes > /dev/null &
jobs; date
```

Dois `yes`, cada um em segundo plano. O roteiro previa que eles enchessem a CPU, e o `ps` do print 4 mostra que cada um usou quase um processador. O `jobs` lista os jobs do Terminal.

Resultado (14:42:38): o Bash imprimiu `[1] 5200` e `[2] 5201`, e o `jobs` mostrou os dois como `Running`, com `yes > /dev/null &`. Os números 5200 e 5201 são os PIDs. Na primeira tentativa deste passo, travou, e refiz (ver "Notas do ensaio").

## Diagnóstico: CPU alta
Do sintoma ao processo culpado. A coluna "Obtido no ensaio" traz o que apareceu de verdade. O número do print aponta para a seção Evidências.

**Passo 3: ver o sintoma (print 3).** Os `yes` começaram perto das 14:42:38 (a hora do `date` do print 2), e o `uptime` do print 3 saiu às 14:47:09.

```
uptime; vmstat 1 5; pgrep -cx yes; date
```

O `pgrep -cx yes` conta os processos de nome exato `yes`. Acrescentei ao roteiro, para conferir que só havia 2 depois de eu ter repetido o passo 2.

**Passo 4: quem consome? (print 4).**

```
ps -eo pid,pcpu,comm --sort=-pcpu | head -5; date
```

O `-e` lista todos os processos. O `-o pid,pcpu,comm` escolhe as colunas: PID, %CPU e o nome do programa. O `--sort=-pcpu` ordena do maior para o menor %CPU (o `-` inverte a ordem). O `head -5` deixa as 5 primeiras linhas: o cabeçalho e os 4 processos que mais usaram CPU.

| Print | Comando ou ação | Esperado (saudável) | Obtido no ensaio | Leitura |
| --- | --- | --- | --- | --- |
| 1 | `nproc; uptime; vmstat 1 5` | Carga média baixa e `id` perto de 100 | `nproc` 2. Carga `0.07, 0.26, 0.16`. `id` 97, 98, 98 e 100 (14:38:37) | A máquina estava parada. É a referência |
| 2 | Os dois `yes > /dev/null &` e o `jobs` | Nenhum job | `[1] 5200` e `[2] 5201`, os dois **Running** (14:42:38) | Há dois processos rodando em segundo plano |
| 3 | `uptime; vmstat 1 5; pgrep -cx yes` | Carga bem abaixo de 2 e `id` perto de 100 | Carga `38.77, 19.76, 8.23`. `id` 92 numa amostra e 0 nas outras três. `pgrep` deu 2 (14:47:19) | A CPU está saturada. A carga ficou muito acima do que o roteiro previa (perto de 2) |
| 4 | `ps -eo pid,pcpu,comm --sort=-pcpu \| head -5` | Nenhum processo com %CPU alto | `yes` 5200 e `yes` 5201 com **98.8** cada. Depois, `snapd` 1.2 e `gnome-shell` 0.7 (14:50:25) | Os dois `yes` são o culpado. Os PIDs são os dos jobs do print 2 |

O que o print 3 mostrou, como saiu (a máquina está em inglês):

```
 14:47:09 up 14 min,  1 user,  load average: 38.77, 19.76, 8.23
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 8  0      0 3093916  50168 1450100    0    0  1637   177  297    3  1  3 95  0  0  0
16  0      0 3093916  50168 1450128    0    0     0     0  452 1589  2  7 92  0  0  0
 3  0      0 3091396  50476 1450588    0    0   792   204 2469 5815 11 89  0  0  0  0
11  0      0 3091396  50484 1450580    0    0     0    20  499  776  6 94  0  0  0  0
 2  0      0 3091396  50484 1450580    0    0     0     0  943 1236 12 88  0  0  0  0
2
```

Como ler o `vmstat` acima:
- A primeira linha é a média desde que a máquina ligou (`id` 95). As quatro de baixo são as do instante, uma por segundo.
- `r` é o número de processos rodando ou esperando CPU, e oscilou de 2 a 16. `b` é o número de processos bloqueados esperando o disco, e ficou em 0 em todas as linhas. A carga alta veio de processos esperando CPU, e não disco.
- `id` ficou em 0 nas três últimas linhas e em 92 na segunda linha. Essa amostra, com a CPU quase livre e `r` em 16, **não tem explicação** que eu tenha medido.
- Nas três amostras com `id` 0, o tempo da CPU saiu quase todo em `sy`, o tempo em código do sistema (89, 94 e 88), e pouco em `us`, o tempo em código dos programas (11, 6 e 12). Hipótese, **não testada**: o `yes` grava no `/dev/null` por chamada ao sistema.
- O `2` na última linha antes do `date` é o `pgrep -cx yes`: só havia 2 processos `yes`.
- Do `uptime` (14:47:09) ao `date` (14:47:19) passaram 10 segundos. O `vmstat 1 5` sozinho leva 4, como nos prints 1 e 7. A máquina estava lenta.

**Extra: de qual pacote vem cada comando? (print 8).** Conferi as versões no fim do ensaio:

```
ps --version; uptime --version; vmstat --version; pkill --version; yes --version | head -1; nproc --version | head -1; date
```

O `head -1` deixa só a primeira linha da resposta do `--version`. Saiu (15:00:51):

```
ps from procps-ng 4.0.4
uptime from procps-ng 4.0.4
vmstat from procps-ng 4.0.4
pkill from procps-ng 4.0.4
yes (uutils coreutils) 0.10.0
nproc (uutils coreutils) 0.10.0
```

`ps`, `uptime`, `vmstat` e `pkill` são do procps-ng 4.0.4, e `yes` e `nproc` são do uutils 0.10.0. Não conferi a versão do `pgrep`, do `sleep`, do `head` nem do `jobs`, que é um comando interno do Bash.

## Causa
Dois processos `yes` (PIDs 5200 e 5201), que eu mesmo iniciei em segundo plano no Terminal, ocuparam quase um processador cada um (98.8%) e deixaram a CPU cheia: `id` 0 em três das quatro amostras do print 3. O `ps` apontou os dois no topo (print 4), e os PIDs são os dos jobs do print 2.

A carga média de 38.77 é muito maior do que dois processos de CPU cheia explicariam (perto de 2, pelo roteiro). **Não achei a causa dessa diferença.** O que sei está em "O que não conferi".

## Solução
1. Anotar o nome e o PID do culpado (print 4: `yes`, 5200 e 5201).
2. **Passo 5: encerrar pelo nome exato (print 5).**

```
pkill -x yes; sleep 1; jobs; date
```

O `pkill -x yes` envia o SIGTERM aos processos de nome exato `yes`. O `sleep 1` espera 1 segundo para eles terminarem, e o `jobs` confere.

Resultado (14:52:26): o `jobs` mostrou `[1]-  Terminated  yes > /dev/null` e `[2]+  Terminated  yes > /dev/null`. O `-` marca o job anterior e o `+`, o atual (ver Fontes).

3. Conferir na hora e depois de 2 minutos (passos 6 e 7, na Verificação).

Num PC de verdade, o culpado costuma ser um programa, e não um `yes`. Aí se encerra pelo nome ou pelo PID (`pkill <nome>` ou `kill <PID>`), ou pelo monitor do sistema da área de trabalho. Se o processo não encerrar, passar ao N2. **Não testado.**

## Verificação
- **Passo 6 (print 6).** Conferi na hora:

```
ps -eo pid,pcpu,comm --sort=-pcpu | head -5; vmstat 1 5; date
```

Saiu (14:53:50): nenhum `yes` na lista. No topo, `snapd` com 1.0, `gnome-shell` com 0.7, `systemd` com 0.2 e `ptyxis` com 0.2 (presumo que o `ptyxis` seja o programa do Terminal, mas não conferi). No `vmstat`, a primeira linha, a média desde que a máquina ligou, teve `id` 93, e as quatro do instante tiveram `id` 98, 96, 100 e 99.

- **Passo 7 (print 7).** Conferi depois de 2 minutos sem mexer em nada:

```
sleep 120; uptime; vmstat 1 5; date
```

O `sleep 120` espera 120 segundos antes de rodar o resto do bloco. Saiu (14:56:55): `14:56:51 up 23 min,  1 user,  load average: 0.32, 7.19, 7.41`, com `id` 99, 99, 98 e 100 nas quatro amostras do instante. A carga de 1 minuto caiu de 38.77 (print 3) para 0.32. As de 5 e de 15 minutos continuaram altas, em 7.19 e 7.41, porque caem mais devagar (ver Fontes). A de 15 minutos ficou um pouco acima da de 5, e não investiguei isso.

- Resumo: **antes** carga de 1 minuto em 0.07 e `id` entre 97 e 100; **com o defeito** 38.77 e `id` 0 em três das quatro amostras; **depois** 0.32 e `id` entre 98 e 100.

## E num computador de verdade
Ações do dia a dia que o laboratório não reproduziu: ver os programas que iniciam junto com a sessão e tirar os que não fazem falta, fechar abas e programas em excesso, reiniciar e conferir se há atualização pendente. **Não testadas.** Não conferi onde fica a lista de programas de inicialização no Ubuntu 26.04.

Lentidão com a CPU baixa: olhar também a memória e o disco. O ensaio cobriu só a CPU. O `vmstat` já traz colunas para isso: `free` (memória livre), `si` e `so` (troca de memória com o disco) e `wa` (espera por disco). Nas amostras do instante dos prints 3, 6 e 7, `si`, `so` e `wa` ficaram em 0. Não fui além disso.

## Escalonamento
Passar ao N2 se:
- a CPU continuar alta depois de encerrar o culpado, ou voltar logo em seguida (no ensaio ela voltou ao normal, prints 6 e 7);
- o culpado for um processo do sistema ou da área de trabalho (`systemd`, `snapd`, `gnome-shell`) que não baixa sozinho;
- o processo for desconhecido ou suspeito (possível vírus);
- a lentidão não vier da CPU (memória cheia, disco ocupado, rede) e os passos acima não resolverem.

No ensaio o culpado era conhecido e a CPU voltou ao normal, então nenhuma dessas situações foi testada.

## Prevenção
- Anotar o nome e o PID antes de encerrar qualquer processo.
- Tirar uma medida de referência (baseline) com a máquina boa, depois de alguns minutos ligada (print 1). Sem ela, "melhorou" é só impressão.
- Ler a carga média junto com o número de processadores: 38.77 em 2 processadores é muito diferente de 38.77 em 64 (ver Fontes).
- Desconfiar do número que não fecha com a conta, e registrar como saiu: com 2 processadores e 2 processos de CPU cheia, esperava uma carga perto de 2, e saiu 38.77 (print 3).
- Não mexer no computador durante a medição: no ensaio, provavelmente abri o aplicativo Configurações sem querer (ver "Notas do ensaio").
- Esperar uns 2 minutos e medir de novo antes de dar o chamado por resolvido (print 7).

## Notas do ensaio
**Tempo gasto.** Do print 1 (14:38:37) ao print 8 (15:00:51) passaram 22 min 14 s. O roteiro estimava cerca de 20 minutos. Até o print 7, o último do roteiro (14:56:55), foram 18 min 18 s. Essa conta inclui a repetição do passo 2 (do print 1 ao print 2 passaram 4 min 1 s) e os 2 minutos de espera do `sleep 120` do passo 7. Nenhuma pausa foi relatada neste ensaio. Não contei a preparação: restaurar o snapshot "Limpo", iniciar a máquina, abrir o Terminal, ajustar o tamanho da janela e do texto e esperar alguns minutos.

**O que não funcionou.**
- Na primeira tentativa do passo 2, travou. Não anotei o que travou, se o Terminal ou a máquina toda. Fechei o Terminal, abri outro e refiz o passo 2, e o print 2 é da segunda tentativa. Não sei se os `yes` chegaram a iniciar na primeira. O `pgrep -cx yes` do print 3 deu 2, então nenhum `yes` sobrou.
- Provavelmente abri o aplicativo Configurações sem querer (não tenho certeza). O ícone da engrenagem aparece no dock, a barra de ícones à esquerda da tela, nos prints 3 a 7, e não aparece nos prints 1, 2 e 8. Não sei quando o abri nem quando o fechei. Também não sei se isso influenciou a carga de 38.77 do print 3. A conclusão do chamado (os dois `yes` no topo do `ps` e a CPU normal depois de encerrá-los) não depende disso (prints 4 a 7).

**Diferenças em relação ao previsto.**
- O roteiro estimava cerca de 20 minutos e 7 prints. Saíram 8 prints: os 7 do roteiro e o print 8 (versões). O tempo foi de 22 min 14 s com o print 8 e de 18 min 18 s até o 7.
- Acrescentei uma espera de alguns minutos antes do passo 1, para a medida de referência não pegar a atividade do boot. Não estava no roteiro.
- Acrescentei o `pgrep -cx yes` ao passo 3, para contar os `yes` depois de ter repetido o passo 2. Não estava no roteiro.
- O roteiro previa, no passo 3, a carga média subindo, e a lista de termos dele dizia que uma carga perto de 2, com 2 processadores, quer dizer CPU cheia. Saiu 38.77 no 1 minuto (print 3).
- O roteiro previa `id` perto de 0 no passo 3. Saiu 92 na primeira amostra do instante e 0 nas outras três (print 3).
- O roteiro previa, no passo 7, a carga de 1 minuto caindo. Caiu para 0.32, e as de 5 e de 15 minutos continuaram em 7.19 e 7.41 (print 7).
- O roteiro dizia não ter conferido o formato da saída do `vmstat` e do `jobs` no Ubuntu 26.04. Saiu assim: o `vmstat` tem 18 colunas, com a `gu` no fim (print 1), e o `jobs` escreve `Running` e `Terminated` em inglês (prints 2 e 5).
- O roteiro pedia para anotar os PIDs do print 4. Eles saem do próprio print: 5200 e 5201, os mesmos do print 2.
- Os comandos `yes` e `nproc` são do uutils 0.10.0, e `ps`, `uptime`, `vmstat` e `pkill` são do procps-ng 4.0.4 (print 8).

**Prints que não publiquei.** Nenhum. Os 8 prints do ensaio estão publicados.

**O que não conferi.**
- Por que a carga chegou a 38.77 com só dois processos de CPU cheia. O `r` do `vmstat` chegou a 16 numa amostra (print 3), com `b` em 0. Fatores possíveis, todos **hipóteses não testadas**: a engrenagem aberta, a área de trabalho da máquina virtual disputando a CPU com os `yes` e outras tarefas do sistema.
- Por que a primeira amostra do instante do `vmstat` do print 3 (a segunda linha) saiu com `id` 92 e `r` em 16.
- Por que o `uptime` e o `date` do print 3 ficaram 10 segundos afastados, e não 4.
- Se os `yes` iniciaram na primeira tentativa do passo 2, e o que travou nela.
- Quando a engrenagem do dock apareceu e quando sumiu.
- O que o `snapd` fazia. Ele foi o processo com mais CPU depois dos `yes`, com 1.2 no print 4 e 1.0 no print 6.
- Por que o `sy` ficou tão alto nas amostras com `id` 0. A explicação do `yes` gravando no `/dev/null` é só uma hipótese.
- Por que a carga de 15 minutos (7.41) ficou um pouco acima da de 5 minutos (7.19) no print 7.
- Se o `ptyxis` do print 6 é o programa do Terminal que usei.
- A versão do Ubuntu neste ensaio: não rodei o `/etc/os-release` desta vez. A máquina e o snapshot são os mesmos do [runbook 05](05-disco-cheio-ubuntu.md).
- Memória, disco e rede como causa de lentidão, a lista de programas de inicialização, o reinício e as atualizações.

## Fontes
Os comandos vêm do roteiro do laboratório, e o resto está nos prints. Consultei na web, em 01/12/2026, as páginas abaixo. Os manuais do `vmstat`, do `ps`, do `pgrep`, do `pkill` e do `uptime` são os do procps 4.0.4 do Ubuntu 24.04 LTS ("noble"). A máquina do ensaio tem o procps-ng 4.0.4 (print 8), mas é um Ubuntu 26.04, e não rodei `man` nela. As páginas do `yes` e do `nproc` são do uutils, e não confirmei que sejam da versão 0.10.0 da máquina.
- Manual do `vmstat` (a primeira linha é a média desde que a máquina ligou, o `r` e o `b`, as colunas `us`, `sy`, `id`, `wa`, `st` e `gu`, e o atraso e a contagem): [Ubuntu Manpages, versão "noble"](https://manpages.ubuntu.com/manpages/noble/man8/vmstat.8.html).
- Manual do `ps` (o %CPU é uma média desde o início do processo, o `-e`, o `-o` e o `--sort`): [Ubuntu Manpages, versão "noble"](https://manpages.ubuntu.com/manpages/noble/man1/ps.1.html).
- Manual do `pgrep` e do `pkill` (o SIGTERM como sinal padrão, o `-x` e o `-c`): [Ubuntu Manpages, versão "noble"](https://manpages.ubuntu.com/manpages/noble/man1/pkill.1.html).
- Manual do `uptime` (a carga média em 1, 5 e 15 minutos, sem dividir pelo número de processadores): [Ubuntu Manpages, versão "noble"](https://manpages.ubuntu.com/manpages/noble/man1/uptime.1.html).
- Artigo "Linux Load Averages: Solving the Mystery", de Brendan Gregg, de 08/08/2017: a carga no Linux conta processos rodando, esperando CPU e também em espera ininterrupta, como a de disco, e os três números são médias móveis amortecidas. [brendangregg.com](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html). É um artigo de blog, e não a documentação do sistema.
- Manual do Bash, "Job Control Basics" (a linha `[1] 25647` e o que os dois números querem dizer, os marcadores `+` e `-`, e o aviso de um job que terminou): [gnu.org](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Basics.html). A página não dá o texto exato do aviso (`Terminated`).
- Página do `yes` no uutils (repete a letra `y`, ou o texto dado, sem parar): [uutils.org](https://uutils.org/coreutils/docs/utils/yes.html). A página não diz com todas as letras que ele roda até ser encerrado.
- Página do `nproc` no uutils (mostra quantos processadores o processo pode usar): [uutils.org](https://uutils.org/coreutils/docs/utils/nproc.html).
- O uutils no Ubuntu: o [Ubuntu Discourse, "An update on rust-coreutils"](https://discourse.ubuntu.com/t/an-update-on-rust-coreutils/80773) diz que o rust-coreutils virou o padrão na 25.10. O `yes` e o `nproc` do uutils 0.10.0 aparecem no print 8.

## Evidências
**Print 1.** Medida de referência: `nproc` 2, carga média `0.07, 0.26, 0.16` e `id` entre 97 e 100 nas amostras do instante (14:38:37).
![Print 1: Terminal com nproc, uptime e vmstat da máquina parada](../prints/ubu-04-p01-referencia-nproc-vmstat.png)

**Print 2.** Os dois `yes` em segundo plano: `[1] 5200` e `[2] 5201`, os dois `Running` (14:42:38).
![Print 2: Terminal com os dois yes rodando em segundo plano](../prints/ubu-04-p02-dois-yes-em-segundo-plano.png)

**Print 3.** O sintoma: carga média `38.77, 19.76, 8.23`, `id` 0 em três amostras e `pgrep` com 2 (14:47:19).
![Print 3: Terminal com a carga média em 38.77 e o vmstat com a CPU cheia](../prints/ubu-04-p03-carga-38-vmstat-sintoma.png)

**Print 4.** O `ps`: `yes` 5200 e `yes` 5201 no topo, com 98.8% cada um (14:50:25).
![Print 4: Terminal com o ps mostrando os dois yes no topo](../prints/ubu-04-p04-ps-dois-yes-no-topo.png)

**Print 5.** O `pkill -x yes` e o `jobs`: os dois jobs em `Terminated` (14:52:26).
![Print 5: Terminal com os dois jobs como Terminated](../prints/ubu-04-p05-pkill-jobs-terminated.png)

**Print 6.** O `ps` sem nenhum `yes` e o `vmstat` com `id` entre 96 e 100 (14:53:50).
![Print 6: Terminal com o ps sem os yes e o vmstat com a CPU livre](../prints/ubu-04-p06-ps-vmstat-sem-yes.png)

**Print 7.** Depois de 2 minutos: carga de 1 minuto em 0.32 e `id` entre 98 e 100 (14:56:55).
![Print 7: Terminal com a carga de 1 minuto em 0.32 e o vmstat com a CPU livre](../prints/ubu-04-p07-carga-cai-apos-2-min.png)

**Print 8.** Extra: versões do `ps`, `uptime`, `vmstat` e `pkill` (procps-ng 4.0.4) e do `yes` e `nproc` (uutils 0.10.0) (15:00:51).
![Print 8: Terminal com as versões dos comandos usados no chamado](../prints/ubu-04-p08-versoes-procps-uutils.png)
