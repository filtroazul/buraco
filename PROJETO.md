# a subida — fonte de verdade

homenagem em forma de **joguinho 2.5D de plataforma (visão lateral)**, um arquivo só
(`index.html`, three.js 0.160 via cdn). feito pro **iphone dela** (safari, em pé), funciona
também no pc (setas/wasd + espaço, ou mouse). foi 3d livre nas v1-v3; virou 2.5D de ladinho
na v4 porque ela não é boa com jogos: um eixo só, impossível se perder.

## a ideia

uma **alma reluzente branca** (silhueta feminina articulada: cabeça, cabelo longo fluindo,
braços com cotovelo e mãos, pernas com joelho, saia evasê) **anda e pula de laje em laje**,
subindo um poço escuro numa **escada uniforme** (passos sempre iguais, só vira quando
encosta na parede; lajes de pedra flutuantes, paredes de rocha ao fundo dão a profundidade
2.5D; TOPO=78, ~52 pulos mansos). a sacada central:

> não desce luz nenhuma lá de cima. **é a pedra que acende quando ela pisa.**
> a luz sempre foi dela, subindo junto.

no topo, pisa na última pedra e a luz levanta ela pra fora: amanhecer, campo
pálido, e a **silhueta preta MASCULINA: ele, o que ficou embaixo vendo ela subir** (mesmo
rig em modo masc, parado; é o mesmo "ele" que assina a carta escondida). os textos pedem que
ela não passe reto e sim que **estenda a mão de volta** (eco sutil do texto do iagho: "em
pedaços você estendeu sua mão"). ao encostar nele, **estrelinhas nascem dentro do preto**,
os dois lado a lado contra o sol baixo + texto final + "fim. (ou só o lado de cima do
começo)".

## mecânica (2.5D)

- movimento num eixo só (x). **mobile**: joystick VISÍVEL embaixo-esquerda (bolinha segue o
  dedo, só o x conta) + **botão "pular"** embaixo-direita; toque fora dos controles só avança
  textos (nunca pula sem querer). **pc**: setas/wasd + espaço; clique curto também age.
- **caminho legível**: escada uniforme (não tem como errar) + **vagalume-guia dourado**
  sobre a próxima laje + **laje-alvo pulsa dourada** (instanceColor). no campo, o vagalume
  paira sobre a preta; no fim, apaga.
- física fácil: gravidade 26, pulo 11.4, dx entre lajes 2.3 fixo / dy ~1.49 fixo (pulo
  alcança ~2.7 de longe e 2.4 de alto: sempre sobra), coyote 0.2s, pouso magnético
  (meia+0.35), squash no pouso. **checkpoint generoso** (ela é iniciante, pedido do iagho
  2026-07-17): `melhorPedra` = laje mais ALTA já pisada; errou o pulo e caiu 3.5u → a luz
  devolve pra ela; pousou numa laje de baixo → idem. NUNCA se perde progresso.
- `pular()` só age nas fases com física (subida/encontro/caminhada); na saída e no fim o
  botão é inerte, e `chegouNela()` aterra ela (noChao=true, vel=0) — senão um pulo na cena
  final deixava a figura presa na pose de voo com rastro (bug corrigido 2026-07-17).
- lajes: uniformes (meia-largura 1.45, altura 1.15), dy calculado pra última laje cair
  EXATAMENTE em TOPO (sem degrau surpresa impossível de pular); limites x ±7.5; a primeira
  laje nasce AO LADO do spawn (nunca em cima dela). a dica de controles fica ACIMA do
  joystick/botão (152px do rodapé), nunca atrás.
- profundidade: ela e efeitos em z=+1.3 (na frente das lajes), paredes/cristais/galerias
  em z≤-1, nada na frente do plano de jogo.
- câmera lateral (z=11.5 na subida): x = 62% ela + 38% próxima laje (a laje do pulo nunca
  sai da tela no retrato); a MIRA fica bem acima dela em TODAS as fases (subida +3.1,
  encontro/fim +2.9) de propósito: a figura mora na metade de BAIXO da tela e o cartão de
  texto no teto (top 8px) — NUNCA se tapam (pedido insistente do iagho, 2026-07-17).
- o campo lá de cima (mundoAlto) SÓ aparece a partir da fase saída: durante a subida o
  disco do chão tapava a câmera perto do topo.
- botão ♪ fica EMBAIXO NO CENTRO (entre joystick e pular), pro balão poder colar no teto.
- a preta é um plano fixo de frente pra câmera (sem lookAt em visão lateral).

## textos

- **efeito de digitação** letra a letra (26ms/char), cartela LEGÍVEL **no TOPO da tela**
  (nunca na frente do jogo/controles): fonte romana (não itálica) 19-24px peso 600, fundo
  quase opaco com blur, tema claro/escuro conforme a altura (itálico só em
  título/botões/assinatura da carta).
- na subida: **12 cartelas CURTAS de ELOGIO** por altura (y 4→71), na voz DELE (o que olha
  do escuro; a 1ª começa com a frase que o iagho escreveu: "bom, havia um buraco..."),
  específicas e sem generalidade, subindo de intensidade até anunciar o texto do fim; tempo
  na tela proporcional ao tamanho (3s + 62ms/char) e a próxima só entra quando a atual sumiu.
- no encontro: **"a garota sem rosto" — texto do PRÓPRIO iagho, INTEIRO e sem alterações**
  (só typos corrigidos), repartido em 5 cartelas que avançam por toque, após 1 cartela-ponte
  ("é ele. o de preto. o que ficou."); o último verso ("e finalmente encontrei essa silhueta
  misteriosa...") é o TEXTO_FINAL quando ela encosta nele. NÃO reescrever esse texto. o
  "fim." só aparece depois que o texto final foi digitado inteiro + tempo de leitura
  (LEITURA_FINAL).
- regras: minúsculo, informal, sem travessão. os elogios da subida podem ser diretos (pedido
  do iagho, 2026-07-17: "um monte de elogio, sem ai slop, sem coisa generalizante"). alusões
  daqui: **cecília meireles** (cantar porque o instante existe), **dante** ("rever as
  estrelas" / "chama de semana"), desvios que desenham o mapa.
- NÃO repetir de projetos anteriores: girassol/heliotropismo/clície, espelho, chagall/platão,
  anima, manoel de barros, drummond ("josé"), supernova, "capítulos que ninguém viu".
- editar: TEXTOS_SUBIDA / TEXTOS_ENCONTRO / TEXTO_FINAL no comecinho do `<script>`.

## a carta escondida (pós-fim)

depois do "fim." aparece "toca mais uma vez": o toque abre uma **carta em tela cheia**
(tema papel claro, EB Garamond itálico, rolável) com o texto do iagho adaptado
("eu te odeio porque eu te amo", a risadinha que ecoa, insignificância→significância,
"aumentou a minha vontade de existir"), assinada **"de quem te viu subir."**. é o ÚNICO
momento romântico/direto do jogo, de propósito: o corpo do jogo é sobre ela; a carta é dele.
texto editável direto no html (`<div id="carta">`).

## técnica

- personagem: rig 2d procedural desenhado em canvas 256x512 a ~30fps (CanvasTexture em
  sprite billboard, âncora nos pés): ciclo de caminhada FK (pernas/braços em fase oposta),
  pose de pulo (perna da frente dobrada, braços abertos), respiração parada, saia e cabelo
  com onda senoidal + inclinação pela velocidade, flip horizontal pelo facing.
- a preta = mesmo `desenhaFigura` em preto com `masc:true` (sem cabelo longo/saia; cabelo
  curto, ombros largos, membros mais grossos), estática; estrelas amostradas do alpha do canvas.
- poço: paredes = InstancedMesh de icosaedros (~590), colunas = InstancedMesh de cilindros
  7 lados; cristais que piscam perto dela; poeira em Points; brilhos nas bocas de galerias.
- luz dela = PointLight (24, decay 2) — é o que acende as pedras. transição noite→dia por
  smoothstep(TOPO-30..TOPO+2) em fundo/fog/luzes.
- iphone: dvh, visualViewport, safe-area, touch-action none, pixelRatio cap 2, áudio
  destravado no botão "subir" + retomada no visibilitychange, botão ♪.

## depuração

- `?y=40` nasce na laje mais perto dessa altura
- `?fase=cima` pula direto pra saída/encontro
- com esses params existe `window.__teste` (pos, vel, pular, avancar, andar, chegar, tp, fase)

## pendências

- ~~musica.mp3~~ FEITO (2026-07-17): cópia de `coisas/musicaa.mp3` (3:22, loop), carregando ok.
