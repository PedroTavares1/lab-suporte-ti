# Runbook 05 (Ubuntu): O disco está cheio

**Ambiente:** Ubuntu 26.04.1 LTS, máquina virtual no VirtualBox, a partir do snapshot "Limpo" · **Testado em:** 01/12/2026

Este é o mesmo pedido do [runbook 05 de Windows](05-disco-cheio.md), refeito no Ubuntu com as ferramentas do Linux.

## Sintoma
"Não consigo salvar nada." No ensaio, o primeiro arquivo que tentei salvar no disco `/mnt/dados`, de 10 bytes, salvou sem erro (print 3a). O segundo, de 1.540.520 bytes, falhou: `cp: error writing '/mnt/dados/relatorio-grande': No space left on device` (print 3b). O que a tela gráfica mostra para um disco cheio, por exemplo no gerenciador de arquivos, **não foi testado**.

## Impacto
Uma pessoa sem conseguir salvar arquivos naquele disco. Urgência média. Alta se o disco cheio for o `/`, o disco do sistema, porque o Ubuntu e os programas também gravam arquivos nele para funcionar. O caso do `/` cheio **não foi testado**.

## Antes de começar
Perguntar: qual disco ou pasta? Qual a mensagem exata? Desde quando? Mudou algo (download grande, backup, atualização)? Quem é o dono dos arquivos grandes?

**Só apagar com a autorização do dono dos arquivos, e anotar no chamado quem autorizou e o que foi apagado.** O `rm` apaga o arquivo direto, sem passar pela Lixeira. Isso é o que se conhece do comando: não testei no ensaio e não tentei recuperar o arquivo apagado.

Num PC de verdade, o disco cheio costuma ser o `/`. No ensaio, o defeito foi num disco falso de 200 MB, criado dentro do Ubuntu a partir de um arquivo, para não encher o disco real da máquina virtual.

Termos:
- **Montar** (*mount*) é ligar um disco a uma pasta para poder usá-lo. Exemplo: com o disco falso montado em `/mnt/dados`, tudo o que eu gravo nessa pasta vai para ele.
- **Disco falso** é um arquivo comum que o Linux trata como disco, por meio de um dispositivo de loop (*loop device*). Exemplo: o arquivo `~/lab/disco.img` apareceu no `df` como `/dev/loop16` (print 1).
- **`df`** (*disk free*, espaço livre do disco) mostra o tamanho, o espaço usado e o disponível de cada disco montado. Exemplo: `df -h /mnt/dados`. O `-h` mostra os tamanhos em K, M e G.
- **`du`** (*disk usage*, uso do disco) mostra quanto cada pasta ocupa. Exemplo: `du -h --max-depth=1 /mnt/dados` mostra o tamanho de cada pasta do primeiro nível.
- **ext4** (*fourth extended file system*) é um formato de sistema de arquivos, a forma como o disco guarda os arquivos. Exemplo: formatei o disco falso em ext4 com `mkfs.ext4`.
- **`sudo`** executa um comando com poderes de administrador. Exemplo: `sudo mkdir -p /mnt/dados` (passo 1). Mais detalhes no [runbook 02 de Ubuntu](02-esqueci-a-senha-conta-bloqueada-ubuntu.md).
- **coreutils** é o conjunto de comandos básicos do Linux, como `cp`, `dd` e `du`. Há duas versões: a do projeto GNU e o **uutils**, uma reescrita na linguagem Rust, que o Ubuntu usa como padrão desde a versão 25.10 (ver Fontes). Exemplo: nesta máquina o `cp` é do GNU e o `dd` é do uutils (print 9).
- **LTS** (*Long Term Support*) é uma versão do Ubuntu com suporte de longo prazo.

## Como o defeito foi provocado
Partindo do snapshot "Limpo", com o Terminal (a janela de comandos) aberto na conta `suporte`. Antes de cada bloco, digitei `clear` sozinho, que limpa a tela. Colei o bloco com Ctrl+Shift+V (no Terminal, o Ctrl+V sozinho não cola) e dei Enter. Todo bloco termina com `date`, que mostra a data e a hora. Os prints são só da janela da máquina virtual, com o Terminal maximizado e o texto ampliado (Ctrl + roda do mouse). Ensaio em laboratório, dados fictícios.

**Passo 1: criar o disco falso e montá-lo em `/mnt/dados` (print 1).**

```
mkdir -p ~/lab
truncate -s 200M ~/lab/disco.img
mkfs.ext4 -q -F ~/lab/disco.img
sudo mkdir -p /mnt/dados
sudo mount -o loop ~/lab/disco.img /mnt/dados
sudo chown $USER:$USER /mnt/dados
df -h /mnt/dados; date
```

O `mkdir -p` cria a pasta `lab` na minha pasta pessoal (o `~`), e o `-p` evita erro se ela já existir. O `truncate -s 200M` cria o arquivo `disco.img` com 200 MB de tamanho. O `mkfs.ext4` formata esse arquivo em ext4: o `-q` pede para não imprimir mensagens, e o `-F` manda formatar mesmo o alvo não sendo um disco de verdade (ver Fontes). O `mount -o loop` monta o arquivo na pasta `/mnt/dados`. O `chown $USER:$USER` passa a pasta para a conta `suporte` (o `$USER` vira `suporte`), para eu gravar nela sem `sudo`.

Resultado: o `sudo` pediu a minha senha (`[sudo: authenticate] Password:`), a da conta `suporte`, uma vez só para os três comandos `sudo` do bloco. Nada apareceu depois do `Password:`. Os outros comandos não imprimiram nada. O `df` mostrou `/dev/loop16  172M  152K  158M  1% /mnt/dados` (13:27:10). O roteiro previa cerca de 190 MB. Saiu 172M de tamanho, embora o arquivo tenha 200 MB. Não investiguei a diferença.

**Passo 2: provocar o defeito (print 2).**

```
fallocate -l 100M /mnt/dados/enchimento1.bin
dd if=/dev/zero of=/mnt/dados/enchimento2.bin bs=1M
df -h /mnt/dados; date
```

"Enchimento" é um arquivo que só serve para ocupar espaço. O `fallocate -l 100M` cria o `enchimento1.bin` com 100 MB. O `dd` copia zeros para o `enchimento2.bin` (o `/dev/zero` produz zeros sem parar), 1 MB de cada vez, até o disco acabar. O `dd` terminar com erro é esperado: é o defeito.

Resultado: o `dd` imprimiu uma linha só, `dd: IO error: No space left on device`. O `df` mostrou `/dev/loop16  172M  158M  136K  100% /mnt/dados` (13:31:01). O `df` mostra 100%, mas ainda sobravam 136K.

## Diagnóstico: disco cheio
Do sintoma até os arquivos que ocupam o espaço. A coluna "Obtido no ensaio" traz o que apareceu de verdade. O número do print aponta para a seção Evidências.

**Passo 3: ver o sintoma com um arquivo pequeno (print 3a).**

```
echo "relatorio" > /mnt/dados/relatorio.txt; date
```

O `echo` escreve a palavra `relatorio`, e o `>` manda esse texto para o arquivo `relatorio.txt`. O roteiro previa um erro de falta de espaço aqui. Não houve erro.

**Passo 3b: tentar de novo com um arquivo maior (print 3b).** Copiei o `/usr/bin/bash`, o programa que roda os comandos do Terminal e que tem mais de 1 MB (print 7):

```
cp /usr/bin/bash /mnt/dados/relatorio-grande; date
```

**Passo 4: qual disco está cheio? (print 4).**

```
df -h -x squashfs -x tmpfs; date
```

O `-x squashfs -x tmpfs` esconde as linhas desses dois tipos de disco. Pelo roteiro, entre elas estão as linhas `/snap/...`, que aparecem a 100% e são normais, porque são somente leitura. Não rodei o `df` sem o filtro, então não vi o que ele escondeu.

**Passo 5: o que ocupa o espaço? (print 5).**

```
du -h --max-depth=1 /mnt/dados | sort -h; ls -lhS /mnt/dados; date
```

O `--max-depth=1` limita o `du` a um nível de pastas, e o `sort -h` ordena do menor para o maior. O `ls -lhS` lista os arquivos com detalhes (`-l`), tamanhos legíveis (`-h`) e do maior para o menor (`-S`).

| Print | Comando ou ação | Obtido no ensaio | Leitura |
| --- | --- | --- | --- |
| 3a | `echo "relatorio" > /mnt/dados/relatorio.txt` | Nenhuma mensagem: o prompt voltou (13:32:54) | Salvou, apesar do `df` em 100% (print 2). Sobravam 136K, e o arquivo tem 10 bytes (print 5) |
| 3b | `cp /usr/bin/bash /mnt/dados/relatorio-grande` | `cp: error writing '/mnt/dados/relatorio-grande': No space left on device` (13:34:56) | Este é o sintoma. O arquivo tem 1.540.520 bytes (print 7) e não cabe nos 136K que sobravam |
| 4 | `df -h -x squashfs -x tmpfs` | `/dev/sda2  30G  7.4G  21G  27% /` e `/dev/loop16  172M  158M  132K  100% /mnt/dados` (13:36:00) | O disco cheio é o `/mnt/dados`. O `/`, o disco do sistema, tem folga |
| 5 | `du -h --max-depth=1 /mnt/dados \| sort -h` e `ls -lhS /mnt/dados` | `158M  /mnt/dados` e a lista abaixo (13:36:50) | `enchimento1.bin` (100M) e `enchimento2.bin` (57M) ocupam quase tudo |

O que o print 5 mostrou, como saiu (a máquina está em inglês):

```
du: cannot read directory '/mnt/dados/lost+found': Permission denied
16K     /mnt/dados/lost+found
158M    /mnt/dados
total 158M
-rw-rw-r-- 1 suporte suporte 100M Dec  1 13:31 enchimento1.bin
-rw-rw-r-- 1 suporte suporte  57M Dec  1 13:31 enchimento2.bin
drwx------ 2 root    root     16K Dec  1 13:27 lost+found
-rw-rw-r-- 1 suporte suporte   10 Dec  1 13:32 relatorio.txt
-rwxr-xr-x 1 suporte suporte    0 Dec  1 13:34 relatorio-grande
```

- O aviso `Permission denied` é da pasta `lost+found`. Ela é do `root`, e só o `root` entra nela (`drwx------`). Aqui o aviso não muda a conclusão. A `lost+found` não está nos meus comandos e tem a hora do passo 1 (13:27), então veio da formatação. Não conferi em manual para que ela serve.
- O `cp` que falhou no passo 3b deixou um arquivo vazio, o `relatorio-grande`, com 0 bytes (13:34). Não dá para confiar nele: a cópia precisa ser refeita (passo 7).
- O `relatorio.txt`, de 10 bytes (13:32), é o do passo 3a.

**Extra: de qual programa vem cada mensagem? (print 9).** As mensagens de erro do `dd` e do `cp` tinham estilos diferentes. Conferi as versões no fim do ensaio:

```
head -2 /etc/os-release; cp --version | head -1; dd --version | head -1; du --version | head -1; date
```

O `head -2` mostra as duas primeiras linhas do arquivo `/etc/os-release`, que traz o nome do sistema. O `head -1` deixa só a primeira linha da resposta de cada `--version`. Saiu (13:51:16):

```
PRETTY_NAME="Ubuntu 26.04.1 LTS"
NAME="Ubuntu"
cp (GNU coreutils) 9.7
dd (uutils coreutils) 0.10.0
du (uutils coreutils) 0.10.0
```

O `cp` é do GNU, e o `dd` e o `du` são do uutils. As mensagens de falta de espaço do `dd` (print 2) e do `cp` (print 3b) saíram em estilos diferentes, mas as duas trazem a frase `No space left on device`, que é a que vale procurar. Não comparei com o `dd` do GNU, então não sei se a mensagem dele seria outra. Não conferi a versão do `df`, do `ls`, do `rm` e dos outros comandos.

## Causa
O `/mnt/dados` ficou sem espaço por causa de dois arquivos grandes, `enchimento1.bin` (100M) e `enchimento2.bin` (57M), que deixaram só 136K disponíveis (prints 2, 4 e 5). O `/`, o disco do sistema, estava com 27% de uso e não era o problema (print 4).

## Solução
Os números dos passos seguem a ordem em que executei no ensaio. O passo 7, que confere a correção, está na Verificação.

1. Confirmar com o dono dos arquivos e anotar no chamado (ver "Antes de começar"). No ensaio, o dono fictício autorizou apagar o `enchimento2.bin`.
2. **Passo 6: apagar o arquivo autorizado (print 6).**

```
rm /mnt/dados/enchimento2.bin
df -h /mnt/dados; date
```

Resultado: o `rm` não imprimiu nada, e o `df` mostrou `/dev/loop16  172M  101M  58M  64% /mnt/dados` (13:46:33). O disponível subiu de 132K (print 4) para 58M. O roteiro previa uso em torno de 50%, e saiu 64%. A conta bate: 101M ÷ (101M + 58M) dá cerca de 64%.

3. Salvar de novo o que tinha falhado e conferir a cópia (**passo 7**, na Verificação).

## Verificação
- **Passo 7 (print 7).** Copiei de novo o arquivo que tinha falhado e conferi que a cópia ficou igual ao original:

```
cp /usr/bin/bash /mnt/dados/relatorio-grande
cmp /usr/bin/bash /mnt/dados/relatorio-grande && echo "copia igual ao original"
ls -l /usr/bin/bash /mnt/dados/relatorio-grande; date
```

O `cmp` compara os dois arquivos byte a byte. Se forem iguais, ele não imprime nada, e o `echo` escreve a frase. Saiu `copia igual ao original`. O `ls -l` mostrou os dois arquivos com 1540520 bytes (13:47:47). A cópia sobrescreveu o arquivo vazio que o `cp` do passo 3b tinha deixado.

## E no disco `/` de verdade
Num PC de verdade, o disco cheio costuma ser o `/`. No ensaio ele estava com folga, então não testei limpar nada nele. O que o N1 (o primeiro nível do suporte) olha primeiro foi o **passo 8 (print 8)**:

```
df -h /; sudo du -xh / --max-depth=1 2>/dev/null | sort -h | tail -8; date
```

O `df -h /` mostra o disco do sistema. O `du -xh / --max-depth=1` mostra o tamanho de cada pasta de primeiro nível do `/`. O `-x` faz o `du` pular pastas que estão em outro disco, segundo o manual do GNU. Não conferi isso no `du` do uutils (ver Fontes). O `2>/dev/null` joga fora os avisos de erro. O `sort -h` ordena do menor para o maior, e o `tail -8` deixa as 8 últimas linhas, que são as maiores. O `sudo` deixa o `du` ler pastas que a conta `suporte` não pode abrir. O `sudo` pediu a senha de novo (`[sudo: authenticate] Password:`), mesmo com o `2>/dev/null`.

Saiu (13:49:49):
- `df -h /`: `/dev/sda2  30G  7.4G  21G  27% /`.
- As maiores pastas, do menor para o maior: `/root` 140K, `/etc` 12M, `/boot` 73M, `/home` 401M, `/opt` 474M, `/var` 2.1G e `/usr` 4.5G. A última linha, `/` com 7.4G, é o total do `du`, igual ao `Used` do `df`.

O arquivo `disco.img` do disco falso fica na minha pasta pessoal (`~/lab`), no disco do `/`. Não medi quanto ele ocupa.

Ações que o laboratório não reproduziu, porque o `/` da máquina não estava cheio. As descrições vêm dos manuais (ver Fontes):
- `sudo apt clean`: apaga os pacotes baixados que o `apt` guarda em `/var/cache/apt/archives/`.
- `sudo apt autoremove`: remove os pacotes que foram instalados só para atender a outros e não são mais necessários.
- `sudo journalctl --vacuum-size=200M`: apaga os registros arquivados mais antigos do *journal* (o registro de mensagens do sistema) até eles ocuparem menos de 200M. Não apaga os arquivos ativos.

**Não testadas.**

## Escalonamento
Passar ao N2 (o segundo nível do suporte) se:
- o espaço não voltar depois de apagar o que foi autorizado (no ensaio voltou: de 132K para 58M, print 6);
- os arquivos e pastas listados não explicarem o espaço usado (no ensaio explicaram, print 5);
- o disco cheio for o `/` e o espaço estiver em arquivos do sistema ou de programas, que não se apagam à mão (no ensaio o `/` estava com 27%, print 4);
- o dono dos arquivos não autorizar apagar nada e não houver outro jeito de liberar espaço.

Registrar no chamado a mensagem exata do erro e o resultado do `df` e do `du`. Nenhuma dessas situações aconteceu no ensaio, então não foram testadas.

## Prevenção
- Avisar a pessoa quando o `Use%` do `df` chegar perto de 100%, antes de o disco encher de vez. Não testei nenhum aviso automático.
- Mover arquivos grandes, como vídeos e instaladores, para outro disco ou para a nuvem.
- Não achar que o disco tem espaço só porque um arquivo pequeno salvou. No ensaio, com o `df` em 100%, o de 10 bytes salvou e o de 1,5 MB falhou (prints 3a e 3b).
- Depois de um `cp` que falhou, olhar o arquivo de destino: no ensaio ele ficou vazio (print 5). Refazer a cópia e conferir com o `cmp` (print 7).
- Registrar no chamado quem autorizou apagar e o que foi apagado.

## Notas do ensaio
**Tempo gasto.** Do print 1 (13:27:10) ao print 9 (13:51:16) passaram 24 min 6 s. O roteiro estimava 30 minutos. Até o print 8, o último do roteiro (13:49:49), foram 22 min 39 s. Essa conta inclui uma pausa de 9 min 43 s entre os prints 5 (13:36:50) e 6 (13:46:33). Sem a pausa, foram 14 min 23 s até o print 9. Não contei a preparação: restaurar o snapshot "Limpo", iniciar a máquina, abrir o Terminal e ajustar o tamanho da janela e do texto.

**O que não funcionou.** Nenhuma tentativa que tenha falhado foi relatada neste ensaio. Os resultados diferentes do previsto estão em "Diferenças em relação ao previsto".

**Diferenças em relação ao previsto.**
- O roteiro estimava cerca de 30 minutos e 7 prints (mais 1 opcional). Saíram 10 prints: os 8 do roteiro, o 3b (arquivo maior) e o 9 (versões dos comandos).
- O roteiro previa um disco falso de cerca de 190 MB. O `df` mostrou 172M de tamanho (print 1).
- O roteiro previa erro de falta de espaço no `echo` do passo 3. Não houve erro, com o `df` em 100% (prints 2 e 3a). Sobravam 136K, e o arquivo tem 10 bytes. Por isso acrescentei o passo 3b, com um arquivo maior, que deu o erro (print 3b).
- O `du` do passo 5 avisou `Permission denied` na `lost+found`. O roteiro não previa (print 5).
- O `cp` que falhou deixou um arquivo vazio, o `relatorio-grande`, com 0 bytes e com a permissão de executável (`-rwxr-xr-x`) (print 5).
- Depois do `rm`, o uso ficou em 64%, e não em torno de 50% (print 6). O roteiro contava com um disco de cerca de 190 MB.
- No passo 7, o roteiro salvava de novo o `relatorio.txt`, que já tinha salvo no passo 3a. Salvei de novo o arquivo que tinha falhado, o `relatorio-grande`, e conferi com o `cmp` (print 7).
- O roteiro não conferia o texto exato das mensagens de erro no Ubuntu 26.04. Saíram assim: `dd: IO error: No space left on device` (print 2), `cp: error writing '/mnt/dados/relatorio-grande': No space left on device` (print 3b) e `du: cannot read directory '/mnt/dados/lost+found': Permission denied` (print 5).
- O `dd` e o `du` são do uutils 0.10.0, e o `cp` é do GNU 9.7 (print 9).
- O `sudo` pediu a senha no passo 1 e de novo no passo 8, mais de 20 minutos depois (prints 1 e 8).

**Prints que não publiquei.** Nenhum. Os 10 prints do ensaio estão publicados.

**O que não conferi.**
- Por que o `df` mostra 172M de tamanho para um arquivo de 200 MB.
- Quanto o `disco.img` ocupa de verdade no disco do `/`.
- Por que o disponível do `/mnt/dados` caiu de 136K para 132K entre os prints 2 e 4. Nesse intervalo surgiram o `relatorio.txt` (10 bytes) e o `relatorio-grande` (vazio).
- O que o `df` mostraria sem o filtro `-x squashfs -x tmpfs`.
- Se o `cp` deixa sempre um arquivo vazio quando falha: vi uma vez só.
- A mensagem do `dd` do GNU: só vi a do uutils.
- As versões do `df`, `ls`, `rm`, `mount`, `sort` e `cmp`: no print 9 só conferi `cp`, `dd` e `du`.
- Como o `-x` do `du` funciona no uutils: a descrição que usei é a do manual do GNU.
- O efeito de `sudo apt clean`, `sudo apt autoremove` e `sudo journalctl --vacuum-size=200M`: não rodei.
- Como a tela gráfica mostra um disco cheio.
- Um `/` cheio de verdade.

## Fontes
Os comandos vêm do roteiro do laboratório, e o resto está nos prints. Consultei na web, em 01/12/2026, as páginas abaixo. Podem não ser da mesma versão instalada na máquina, e não rodei `man` nela. Os manuais do `df` e do `du` são os do GNU, e nesta máquina o `du` é o do uutils (print 9).
- Manual do `df` (o `-h` e o `-x`): [man7.org](https://man7.org/linux/man-pages/man1/df.1.html). A página não explica a coluna `Use%`.
- Manual do `du` (o `-h`, o `--max-depth` e o `-x`, que pula pastas de outro disco): [man7.org](https://man7.org/linux/man-pages/man1/du.1.html).
- Manual do `mount` (um arquivo comum é ligado a um dispositivo de loop antes de ser montado, e o `-o loop` escolhe um que esteja livre): [man7.org](https://man7.org/linux/man-pages/man8/mount.8.html).
- Manual do `mke2fs` (o `-F` força a formatação mesmo em algo que não é um disco de verdade, o `-q` é silencioso, e rodar como `mkfs.ext4` equivale a `-t ext4`): [man7.org](https://man7.org/linux/man-pages/man8/mke2fs.8.html). A página não descreve a `lost+found`.
- Manual do `apt-get` (o `clean` e o `autoremove`): [Ubuntu Manpages, versão "noble" (Ubuntu 24.04)](https://manpages.ubuntu.com/manpages/noble/man8/apt-get.8.html).
- Manual do `journalctl` (o `--vacuum-size=`): [man7.org](https://man7.org/linux/man-pages/man1/journalctl.1.html).
- O uutils no Ubuntu: o [Ubuntu Discourse, "An update on rust-coreutils"](https://discourse.ubuntu.com/t/an-update-on-rust-coreutils/80773) diz que o rust-coreutils virou o padrão na 25.10. O [OMG! Ubuntu, de 13/09/2026](https://www.omgubuntu.co.uk/2026/09/ubuntu-2610-rust-coreutils-complete) diz que `cp`, `mv` e `rm` ficaram na versão GNU no 26.04 LTS. Isso combina com o print 9, mas é de um site de notícias, e não conferi em fonte oficial do Ubuntu.

## Evidências
**Print 1.** O disco falso montado em `/mnt/dados`: `df` com 172M de tamanho e 1% de uso (13:27:10).
![Print 1: Terminal com o disco falso montado e o df com 172M](../prints/ubu-05-p01-disco-falso-montado.png)

**Print 2.** O `dd` termina com `No space left on device`, e o `df` mostra 100% com 136K disponíveis (13:31:01).
![Print 2: Terminal com o erro do dd e o df em 100%](../prints/ubu-05-p02-dd-sem-espaco-df-100.png)

**Print 3a.** O `echo` de 10 bytes salva sem erro, mesmo com o `df` em 100% (13:32:54).
![Print 3a: Terminal com o echo salvando o relatorio.txt sem mensagem de erro](../prints/ubu-05-p03a-echo-pequeno-sem-erro.png)

**Print 3b.** O `cp` do `/usr/bin/bash` falha com `No space left on device` (13:34:56).
![Print 3b: Terminal com o erro do cp por falta de espaço](../prints/ubu-05-p03b-cp-erro-sem-espaco.png)

**Print 4.** O `df` com filtro: o `/` com 27% e o `/mnt/dados` com 100% (13:36:00).
![Print 4: Terminal com o df mostrando o mnt/dados a 100% e o disco do sistema com folga](../prints/ubu-05-p04-df-mnt-dados-cheio.png)

**Print 5.** O `du` e o `ls -lhS`: os dois arquivos de enchimento, o aviso da `lost+found` e o `relatorio-grande` vazio (13:36:50).
![Print 5: Terminal com o du, o aviso da lost+found e a lista dos arquivos](../prints/ubu-05-p05-du-e-ls-enchimento.png)

**Print 6.** Depois do `rm`, o `df` com 58M disponíveis e 64% de uso (13:46:33).
![Print 6: Terminal com o df depois de apagar o enchimento2](../prints/ubu-05-p06-rm-espaco-de-volta.png)

**Print 7.** O `cp` refeito, o `cmp` com `copia igual ao original` e os dois arquivos com 1540520 bytes (13:47:47).
![Print 7: Terminal com a cópia igual ao original e os tamanhos iguais](../prints/ubu-05-p07-cp-cmp-copia-igual.png)

**Print 8.** O disco real: o `df` do `/` e as maiores pastas no `du` (13:49:49).
![Print 8: Terminal com o df do disco do sistema e as maiores pastas](../prints/ubu-05-p08-disco-real-du.png)

**Print 9.** Extra: versão do Ubuntu e dos comandos `cp`, `dd` e `du` (13:51:16).
![Print 9: Terminal com a versão do Ubuntu e dos comandos cp, dd e du](../prints/ubu-05-p09-versoes-cp-dd-du.png)
