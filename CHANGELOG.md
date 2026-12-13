# O que mudou

Cada versão fica ligada ao episódio em que foi feita. As ideias da comunidade levam o nome de quem as deu.

## Ecrã do Mac: 2026-12-13

- **Novo:** pasta [`mac/`](mac) com a forma como partilhamos o ecrã do Mac: serviço em Python com os mesmos pedidos `/miniatura` e `/estado`, vídeo, rato e teclado, e um ecrã virtual opcional para um Mac sem monitor.

## [v0.3.0] Pedidos para um painel de PCs: 2026-12-09

- **Novo:** pedidos para um painel de PCs, sem página: imagem pequena do ecrã (`/miniatura`), estado do PC com CPU, memória, disco, placa gráfica e rede (`/estado`), desligar, reiniciar, suspender e bloquear, a lista dos programas que mais gastam (`/processos`), fechar um programa (`/terminar`) e apagar temporários antigos (`/limpar`). Todos pedem a chave; fechar programas e apagar temporários só aceitam os endereços em `limpar_de`. Ver o README, *O que faz*.

## Mudança de casa: 2026-12-03

- O repositório passou da KCU Services para o **KCU Lab** ([github.com/KCUuLAB](https://github.com/KCUuLAB)), onde ficam as ferramentas grátis que aparecem nos vídeos. Os links antigos continuam a funcionar. Se já o tinhas clonado: `git remote set-url origin https://github.com/KCUuLAB/kcu-window`.

## [v0.2.0] Pedidos de administrador à distância: 2026-11-28

- **Novo:** no ecrã inteiro (`/?app=ecra`) passas a ver os pedidos de administrador do Windows (UAC), o ecrã de bloqueio e o Ctrl+Alt+Del, e podes aceitá-los ou recusá-los com o rato e o teclado. Até agora a página ficava parada, porque o Windows mostra estes ecrãs num ambiente à parte onde só a conta SYSTEM entra. É opcional: precisa de uma segunda tarefa agendada (ver o README, *Pedidos de administrador*).
- **Corrigido:** quando o `ffmpeg`/NVENC encravava sem soltar imagens, a página ficava em "A ligar ao PC…" para sempre. Agora a ligação passa sozinha para JPEG.

## [v0.1.1] Apps escondidas na bandeja: 2026-11-24

- **Corrigido:** apps que arrancam escondidas na bandeja do sistema (por exemplo apps feitas em Electron com ícone na bandeja) ficavam presas em "A abrir a app...". Agora o KCU Window encontra a janela principal escondida, mostra-a e começa a transmitir.

## [ep00] Primeira versão pública: 2026-11-24

- Uma app do Windows por página, com rato, teclado e toque.
- Vídeo H.264 com placa NVIDIA (até 60 FPS), ou JPEG sem ela.
- Ecrã inteiro (`/?app=ecra`), som da app e microfone do aparelho.
- Câmara do aparelho na app, através da OBS Virtual Camera.
- Enviar e descarregar ficheiros, com senha de uso único.
- Licença PolyForm Noncommercial: grátis para uso pessoal.
