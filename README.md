<div align="center">

# Cam-men

**Estúdio de webcam para Windows: luz, filtros e troca de fundo, sem enviar a sua imagem para ninguém.**

<sub>**Português** · [English](README.en.md)</sub>

### [⬇ Baixar para Windows](https://github.com/yStaruck/cam-men/releases/latest)

<sub>Prévia gratuita · Windows 10 e 11 · sem conta e sem telemetria</sub>

<img src="docs/img/fundo.webp" alt="Janela do Cam-men: predefinições à esquerda, a imagem no centro com fundo de sala e, à direita, os controles de fundo e tela verde" width="100%">

<sub>Personagem ilustrado, usado no lugar de uma pessoa.</sub>

</div>

## O que faz

- **Fundo:** desfocar, trocar por uma imagem ou por uma cor, com tela verde ou sem ela. O recorte roda no seu PC.
- **Imagem:** exposição, cor, nitidez, redução de chuvisco, pele e luz virtual.
- **Predefinições:** Natural, Reunião, Estúdio, Cinema, Noite, Retrô e Preto e branco, e as que você salvar.
- **Enquadramento:** zoom, posição e a opção de seguir o seu rosto.
- **Saída:** foto, vídeo, janela limpa para compartilhar e câmera virtual no Windows 11.

<details>
<summary><b>Filtros com prévia na sua própria imagem</b></summary>

<img src="docs/img/filtros.webp" alt="Painel de filtros de cor, cada um com prévia, e o visual Cinema aplicado" width="100%">

</details>

<details>
<summary><b>Antes e depois</b></summary>

<img src="docs/img/antes.webp" alt="Divisão no meio da imagem: tela verde à esquerda e fundo de estúdio à direita" width="100%">

</details>

## Medidas

Em uma Radeon RX 580, a 720p, com câmera simulada:

| Recurso | Tempo por quadro |
| --- | --- |
| Ajustes e filtros | 1,3 a 1,6 ms |
| Tela verde | 1,8 ms |
| Recorte sem tela verde | 23 ms |
| Tudo ligado | 24 ms |

## O que ainda falta

- Testar em chamadas longas no Meet, Teams, Discord e OBS.
- Instalar a câmera virtual por um botão. Hoje é um passo manual.
- Assinatura digital.
- Sem tela verde, cabelo solto e dedos separados são o ponto fraco do recorte.

## Instalar

1. Baixe o instalador em [Releases](https://github.com/yStaruck/cam-men/releases/latest). Ele instala só para você, sem pedir administrador.
2. Ele **ainda não tem assinatura digital**, então o Windows pode avisar. Confira o SHA-256 publicado com ele.
3. **Câmera virtual (opcional, Windows 11):** siga o `LEIA-ME.txt` da pasta `camera-virtual`, dentro da pasta do programa. Esse passo pede administrador uma vez. Sem ela, compartilhe a **Janela limpa** na reunião.

Com a câmera virtual ligada, outro programa aberto na sua conta do Windows consegue ler ou trocar a imagem dela. O Windows não separa programas da mesma conta.

## Privacidade

A imagem é processada no seu computador, e o app bloqueia as próprias saídas para a internet. A câmera só liga quando você clica em **Ligar**.

## Disponibilidade

O uso é gratuito e segue o [contrato](EULA.txt). O código é privado. Para a voz, veja o par do Cam-men: [Vozen](https://github.com/yStaruck/vozen).
