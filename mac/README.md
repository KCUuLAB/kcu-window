# Ecrã do Mac

O KCU Window é para Windows. Para o Mac temos esta versão pequena, em Python (só biblioteca padrão): mostra o **ecrã inteiro** do Mac no browser e deixa mexer no rato e no teclado. Responde aos mesmos pedidos do KCU Window (`/miniatura`, `/estado`), por isso o [Painel dos PCs](https://github.com/KCUuLAB/kcu-painel-pcs) trata o Mac como mais um PC.

Não partilha apps soltas como no Windows: é sempre o ecrã principal.

## O que está aqui

| Ficheiro | O que faz |
|---|---|
| `kcu_ecra_mac.py` | O serviço. Escuta só em `127.0.0.1:3095`. |
| `controlo_mac.py` | Rato e teclado pelo CoreGraphics. As coordenadas vão de 0 a 1, por isso funciona em ecrãs Retina. |
| `kcu_ecra_virtual.m` | Opcional: cria um ecrã virtual (1920×1080 por defeito) e põe o ecrã físico a copiá-lo. Serve para um Mac sem monitor, ou ligado a um aparelho HDMI de baixa resolução. |
| `vigiar_ecra_virtual.sh` | Opcional: de 30 em 30 min confirma que o ecrã virtual está de pé, volta a arrancá-lo e avisa num webhook se não conseguir (no máximo uma vez por dia). |
| `com.kcu.*.plist` | Modelos de LaunchAgent para arrancar tudo com a sessão. |
| `test_*.py` | Testes (correm em qualquer sistema). |

## Pedidos

| Pedido | Para quê |
|---|---|
| `GET /miniatura` | Imagem JPEG do ecrã principal. |
| `GET /estado` | Estado do Mac. |
| `GET /processos` | Programas que mais gastam. |
| `GET /video` | Vídeo do ecrã. Precisa do `ffmpeg` (Homebrew). Vários a ver partilham o mesmo `ffmpeg`, e sem ninguém a ver ele pára. |
| `POST /rato`, `POST /teclado`, `POST /terminar` | Controlo. Só com a chave **e** vindos de um endereço autorizado. |

Todos pedem o cabeçalho `x-chave`.

## Instalar

1. Copia esta pasta para `~/kcu-ecra`.
2. Cria `segredo.json` ao lado do serviço, com permissões `600`: `{"janelas": "UMA-CHAVE-LONGA-E-ALEATORIA"}`.
3. Para permitir rato e teclado, cria `controlo.json`: `{"de": ["ENDERECO-DO-SERVIDOR-DO-PAINEL"]}`. Sem este ficheiro, ninguém controla: só se vê.
4. Embrulha o serviço numa app, para o macOS mostrar um nome próprio nas permissões:

   ```bash
   osacompile -o ~/Applications/"KCU Ecra.app" -e 'do shell script "exec /usr/bin/python3 ~/kcu-ecra/kcu_ecra_mac.py"'
   ```

5. Em **Definições do Sistema → Privacidade e segurança**, dá à app «KCU Ecra» as permissões **Gravação do ecrã** (para ver) e **Acessibilidade** (para o rato e o teclado).
6. Copia `com.kcu.ecra.plist` para `~/Library/LaunchAgents`, troca `__UTILIZADOR__` pelo teu utilizador e carrega-o com `launchctl load`. Tem de correr na sessão gráfica: só aí o macOS deixa capturar o ecrã.
7. O serviço só escuta na própria máquina. Para chegar a ele de outro aparelho usamos o `tailscale serve`, que o publica só dentro da rede privada.

### Ecrã virtual (opcional)

```bash
clang -fobjc-arc -framework Foundation -framework CoreGraphics kcu_ecra_virtual.m -o ~/kcu-ecra/kcu-ecra-virtual
```

Depois carrega `com.kcu.ecravirtual.plist` e, se quiseres a vigia, `com.kcu.ecravirtual.vigia.plist`. O ecrã virtual usa uma API interna do macOS (a mesma das apps de ecrãs virtuais) e pode deixar de funcionar numa atualização do sistema. Só existe enquanto o programa corre: parado, o Mac volta sozinho ao ecrã de antes. O aviso da vigia lê o webhook de `~/kcu-ecra/avisos.json` (`600`): `{"webhook": "..."}`.

## Notas

- `segredo.json`, `controlo.json` e `avisos.json` nunca vão para o repositório.
- Quem tiver a chave vê o ecrã. Mantém o serviço só na rede privada e nunca o abras para a internet.
- Testes: `python3 -m unittest discover -s mac`.
