# x86 bird

Um bootloader de dois estágios e um kernel que roda um jogo no estilo Flappy Bird. Tudo foi escrito em Assembly x86 de 16 bits (modo real) e roda direto no hardware, sem sistema operacional, usando só as interrupções da BIOS.

O projeto foi feito para a disciplina **Infraestrutura de Software** (3º período).

| Menu | Jogo |
|:---:|:---:|
| ![Menu](docs/menu.png) | ![Jogo](docs/game.png) |

<sub>Imagens geradas a partir dos sprites definidos em `kernel.asm` (paleta VGA padrão, escala 2x).</sub>

## Como funciona

O disco é um disquete de 512 bytes por setor, montado assim:

| Setor | Arquivo | Carregado em | Função |
|---|---|---|---|
| 1 | `boot1.asm` | `0x7C00` (pela BIOS) | Primeiro estágio: carrega o `boot2` |
| 2 | `boot2.asm` | `0x0500` | Segundo estágio: carrega o kernel |
| 3–32 | `kernel.asm` | `0x7E00` | O jogo |

### `boot1.asm`: primeiro estágio

A BIOS carrega o primeiro setor do disco em `0x7C00` e o executa porque ele termina com a assinatura `0xAA55`. Esse estágio:

1. Zera os registradores de segmento.
2. Reseta o controlador de disco (`int 13h`, `AH=00h`).
3. Lê o setor 2 para `0x0000:0x0500` (`int 13h`, `AH=02h`) e tenta de novo se der erro.
4. Salta para `0x500`.

### `boot2.asm`: segundo estágio

1. Imprime `Rodando Kernel...` caractere por caractere, com um delay feito por laço de espera, em modo teletipo (`int 10h`, `AH=0Eh`).
2. Reseta o disco e lê **30 setores** a partir do setor 3 para `0x07E0:0x0000` (endereço físico `0x7E00`).
3. Salta para o kernel.

### `kernel.asm`: o jogo

O kernel entra no **modo de vídeo 13h** (320×200, 256 cores) e desenha escrevendo direto na memória de vídeo em `0xA000`. As variáveis de estado ficam em endereços fixos de memória (`0xFA00`–`0xFA1C`).

- **Menu:** mostra o logo *x86 bird* (bitmap de 200×48) e o passarinho voando sozinho, batendo as asas aleatoriamente para ficar entre as alturas 80 e 120. Aperte `Espaço` para começar.
- **Laço do jogo**, uma vez por tick do timer da BIOS (cerca de 18,2 Hz, lido em `0x046C`):
  1. Redesenha o fundo (`rep stosb` na tela inteira).
  2. Lê o teclado sem bloquear (`int 16h`, `AH=01h`).
  3. Desenha o cano e o pássaro. O pássaro tem dois sprites de 16×8, um de asa para cima (subindo) e outro de asa para baixo (caindo).
  4. Atualiza o placar, testa colisão e move o pássaro e o cano.
- **Física:** a gravidade soma 2 à velocidade a cada frame, até o máximo de 5. O pulo coloca a velocidade em −10.
- **Canos:** têm 30 px de largura, com uma abertura de 50 px, e andam 10 px por frame. Quando um cano sai da tela, a altura da abertura é sorteada usando o contador de ticks do relógio (`int 1Ah`).
- **Pontuação:** sobe 1 a cada cano que o pássaro passa. O jogo guarda o recorde (`Max Score`) enquanto a máquina estiver ligada.
- **Game over:** acontece ao bater no cano ou cair no chão. Aperte `[ENTER]` para reiniciar.

Os números do placar são convertidos em texto por uma rotina própria (`int_to_char`), que separa os dígitos e os coloca na pilha antes de imprimir.

## Controles

| Tecla | Ação |
|---|---|
| `Espaço` | Começar / pular |
| `Enter` | Reiniciar depois do game over |

## Como rodar

Você precisa do [NASM](https://www.nasm.us/) e do [QEMU](https://www.qemu.org/).

```bash
# macOS
brew install nasm qemu

# Debian/Ubuntu
sudo apt install nasm qemu-system-x86
```

Depois, rode:

```bash
make
```

O `Makefile` faz o seguinte:

1. Cria uma imagem de disco vazia (`disk.img`, com 100 setores de 512 bytes).
2. Monta `boot1`, `boot2` e `kernel` em binário puro (`nasm -f bin`).
3. Grava cada binário no seu setor com `dd`.
4. Inicia `qemu-system-i386 -fda disk.img`.
5. Apaga os arquivos gerados quando o QEMU é fechado.

## Estrutura

```
.
├── boot1.asm   # estágio 1: setor de boot (512 bytes, assinatura 0xAA55)
├── boot2.asm   # estágio 2: carrega o kernel em 0x7E00
├── kernel.asm  # jogo x86 bird (modo 13h)
├── Makefile    # monta, gera o disk.img e roda no QEMU
└── docs/       # imagens do README
```

## Equipe

- Mateus Araújo Neves (`man2`)
- Luan Bezerra Coelho (`lbc2`)
- Luis Felipe Oliveira Costa (`lfoc`)
