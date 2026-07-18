# a subida 🤍

homenagem em forma de joguinho 2.5D de plataforma (de ladinho), num arquivo só: **`index.html`**.

## o que acontece

1. **o botão "subir"** liga a música e começa.
2. **a subida**: uma alma reluzente branca (de verdade: ela anda, os bracinhos balançam,
   o cabelo flui) **pula de laje em laje** subindo um poço escuro em zigue-zague, visão
   lateral, bem fácil. as lajes acendem quando ela pisa (a luz é dela). textos vão sendo
   digitados letra a letra pelo caminho. se ela cair, a luz devolve ela pra última laje.
3. **lá em cima**: amanhece, a luz levanta ela pra fora do buraco, e num campo pálido tem
   uma silhueta preta esperando: ela mesma, a que ficou. toque pra avançar os textos.
4. **o reencontro**: caminha até ela. quando encosta, estrelinhas nascem dentro da
   silhueta preta e vem o texto final.
5. **a carta**: depois do "fim.", aparece "toca mais uma vez". o toque abre uma carta
   sua pra ela (o texto do "eu te odeio porque eu te amo"), assinada "de quem te viu subir."

## antes de mandar

coloque a **`musica.mp3`** aqui dentro da pasta (mesmo lugar do index.html).
sem ela o jogo funciona, só fica mudo.

## como abrir (no iphone dela)

precisa de um endereço **https** (por causa do som):

1. **netlify drop** (sem cadastro, 30s): abra https://app.netlify.com/drop no computador e
   **arraste a pasta `subida` inteira**. ele te dá um link `https://...netlify.app`.
   manda pra ela abrir no **safari**, em pé.
2. **testar no pc agora**: dentro da pasta rode `python -m http.server 8123` e abra
   `http://localhost:8123`.

## controles

- **celular**: **joystick** no canto de baixo-esquerda (arrasta a bolinha) e **botão
  "pular"** no canto de baixo-direita. toque em qualquer lugar avança os textos do
  encontro. o **vagalume dourado** mostra sempre a próxima pedra (que também acende).
- **pc**: wasd/setas = andar. **espaço = pular.** enter/espaço avança os textos.

## trocar os textos

abra o `index.html`: tá tudo no comecinho do `<script>`, em português:
- `TEXTOS_SUBIDA` (cada um tem a altura `y` em que aparece)
- `TEXTOS_ENCONTRO` (avançam no toque)
- `TEXTO_FINAL`
use `\n` pra quebrar linha.

## atalhos de teste

- `http://localhost:8123/?y=100` nasce quase no topo
- `http://localhost:8123/?fase=cima` pula direto pro encontro
