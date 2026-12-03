# x86 bird

A two-stage bootloader and a kernel that runs a Flappy Bird-style game. It's all written in 16-bit x86 Assembly (real mode) and runs on bare metal: there's no operating system, only BIOS interrupts.

We built it for the **Software Infrastructure** course (*Infraestrutura de Software*) in the 3rd semester of our degree.

| Menu | Game |
|:---:|:---:|
| ![Menu](docs/menu.png) | ![Game](docs/game.png) |

<sub>These images are generated from the sprites in `kernel.asm` (default VGA palette, 2x scale).</sub>

## How it works

The disk is a floppy image with 512-byte sectors, laid out like this:

| Sector | File | Loaded at | Role |
|---|---|---|---|
| 1 | `boot1.asm` | `0x7C00` (by the BIOS) | Stage 1: loads `boot2` |
| 2 | `boot2.asm` | `0x0500` | Stage 2: loads the kernel |
| 3–32 | `kernel.asm` | `0x7E00` | The game |

### `boot1.asm`: stage 1

The BIOS loads the first sector of the disk at `0x7C00` and runs it, because the sector ends with the `0xAA55` boot signature. This stage:

1. Clears the segment registers.
2. Resets the disk controller (`int 13h`, `AH=00h`).
3. Reads sector 2 into `0x0000:0x0500` (`int 13h`, `AH=02h`), and tries again if the read fails.
4. Jumps to `0x500`.

### `boot2.asm`: stage 2

1. Prints `Rodando Kernel...` ("Running kernel...") one character at a time, using a busy-wait delay and teletype output (`int 10h`, `AH=0Eh`).
2. Resets the disk and reads **30 sectors**, starting at sector 3, into `0x07E0:0x0000` (physical address `0x7E00`).
3. Jumps to the kernel.

### `kernel.asm`: the game

The kernel switches to **VGA mode 13h** (320×200, 256 colors) and draws by writing directly to video memory at `0xA000`. Game state is kept at fixed memory addresses (`0xFA00`–`0xFA1C`).

- **Menu:** shows the *x86 bird* logo (a 200×48 bitmap) and a bird that flies on its own. The bird flaps at random to stay between heights 80 and 120. Press `Space` to start.
- **Game loop:** runs once per BIOS timer tick (about 18.2 Hz, read from `0x046C`). Each frame, the game:
  1. Redraws the background (`rep stosb` over the whole screen).
  2. Checks the keyboard without blocking (`int 16h`, `AH=01h`).
  3. Draws the pipe and the bird. The bird has two 16×8 sprites: wings up while it rises and wings down while it falls.
  4. Updates the score, checks for collisions, and moves the bird and the pipe.
- **Physics:** gravity adds 2 to the bird's speed each frame, up to a maximum of 5. A jump sets the speed to −10.
- **Pipes:** each pipe is 30 px wide, has a 50 px gap, and moves 10 px per frame. When a pipe leaves the screen, the game picks a new random gap height from the clock tick count (`int 1Ah`).
- **Score:** goes up by 1 for each pipe the bird passes. The game keeps the high score (`Max Score`) until the machine is turned off.
- **Game over:** happens when the bird hits a pipe or falls to the ground. Press `Enter` to restart.

The score is converted to text by a custom routine, `int_to_char`. It splits the number into digits and pushes them onto the stack before printing them.

## Controls

| Key | Action |
|---|---|
| `Space` | Start / jump |
| `Enter` | Restart after game over |

## Running

You need [NASM](https://www.nasm.us/) and [QEMU](https://www.qemu.org/):

```bash
# macOS
brew install nasm qemu

# Debian/Ubuntu
sudo apt install nasm qemu-system-x86
```

Then run:

```bash
make
```

`make` does the following:

1. Creates a blank disk image (`disk.img`, 100 sectors of 512 bytes).
2. Assembles `boot1`, `boot2` and `kernel` into flat binaries (`nasm -f bin`).
3. Writes each binary to its sector with `dd`.
4. Starts `qemu-system-i386 -fda disk.img`.
5. Deletes the generated files when you close QEMU.

## Project structure

```
.
├── boot1.asm   # stage 1: boot sector (512 bytes, 0xAA55 signature)
├── boot2.asm   # stage 2: loads the kernel at 0x7E00
├── kernel.asm  # the x86 bird game (mode 13h)
├── Makefile    # assembles, builds disk.img and runs it in QEMU
└── docs/       # images used in this README
```

## Team

- Mateus Araújo Neves (`man2`)
- Luan Bezerra Coelho (`lbc2`)
- Luis Felipe Oliveira Costa (`lfoc`)
