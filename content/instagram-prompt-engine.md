# Motor de Prompts — Imagens Instagram | Nicho: IA & Tecnologia (Respostas Rápidas)

Engenharia de prompt extraída do padrão visual de contas de alto engajamento no
estilo "editorial cinematográfico com legenda de impacto" (referência:
@pensamentodeumlider — 2,8mi seguidores), adaptada para o nicho do quiz
**Respostas Rápidas** (80 perguntas sobre IA e tecnologia).

Objetivo: gerar capa de post que para o scroll, gera curiosidade e converte
para "responder o quiz".

---

## 1. DNA visual da referência

| Elemento | Padrão observado |
|---|---|
| Composição | Retrato/objeto único, centralizado ou regra dos terços, fundo desfocado ou escurecido |
| Luz | Dramática, alto contraste, sombras profundas, "rim light" lateral |
| Cor | Grade cinematográfico (teal/laranja ou vermelho/preto), saturação controlada |
| Textura | Grão de filme sutil, look 35mm, nunca "plástico" de IA genérica |
| Enquadramento | Vertical 4:5 (feed) e 9:16 (reels/stories) |
| Texto | Frase curta e forte, caixa alta ou peso bold, barra sólida de fundo (preto/branco), 1–2 linhas, sempre no terço inferior |
| Gancho | Curiosidade, choque ou identificação ("frases fortes demais", "16 imagens com significados") |
| Marca | Selo/logo pequeno no canto, sempre no mesmo lugar (consistência de feed) |

**Tradução para o nicho IA & Tecnologia:**

| Referência (mindset) | Respostas Rápidas (IA & tech) |
|---|---|
| Paleta vermelho/dourado/preto | Paleta azul-elétrico / ciano / roxo-neon sobre preto (tech, não motivacional) |
| Atletas, filmes, figuras de poder | Robôs, cientistas da computação, circuitos, hologramas, ícones tech (chip, satélite, código) |
| Frase de mentalidade | Gancho de curiosidade/dado chocante sobre tecnologia |
| "Frases fortes demais" | "Perguntas que 90% erram" |
| Selo dourado do leão | Logo do quiz (ex: ícone de "?" neon ou circuito em forma de cérebro) |

---

## 2. Template mestre (motor de prompt)

Preencha as variáveis entre `[ ]`. Funciona em Midjourney v6, Flux, Ideogram e DALL·E 3.

```
Cinematic editorial photo, [SUJEITO_PRINCIPAL] [AÇÃO_OU_POSE], set in [AMBIENTE],
dramatic [PALETA_DE_COR] lighting, high contrast, deep shadows, rim light,
subtle 35mm film grain, hyper-detailed, [ELEMENTO_TECH_SIMBOLICO] integrated
into the scene, shallow depth of field, cinematic color grade, moody atmosphere,
photorealistic, ultra sharp focus, 8k, vertical portrait composition,
negative space at the bottom third for text overlay
--ar 4:5 --v 6.0 --style raw --q 2
```

**Variáveis:**
- `SUJEITO_PRINCIPAL`: robô humanoide, cientista, silhueta de programador, cérebro digital, satélite, hacker encapuzado, criança olhando para hologram, Alan Turing/Ada Lovelace estilizados, IA generativa antropomorfizada
- `AÇÃO_OU_POSE`: olhando para a câmera, de costas observando uma cidade neon, mãos tocando uma tela holográfica, em pé diante de um servidor gigante
- `AMBIENTE`: datacenter escuro, laboratório futurista, cidade cyberpunk à noite, sala de servidores com luzes azuis, espaço sideral com constelação de dados
- `PALETA_DE_COR`: azul-elétrico e preto / roxo-neon e magenta / ciano e âmbar (contraste complementar)
- `ELEMENTO_TECH_SIMBOLICO`: circuitos brilhantes, código binário flutuante, rede neural iluminada, linhas de dados, holograma de interrogação

### Negative prompt (evitar)
```
cartoon, flat lighting, overexposed, low detail, plastic skin, text artifacts,
watermark, extra fingers, generic stock photo look, cluttered background,
oversaturated, low contrast, blurry face, logo distortion
```

---

## 3. Camada de texto (overlay — feito à parte, no Canva/Photoshop)

Modelos de imagem renderizam texto mal — gere a imagem **sem texto** (deixando
o terço inferior com espaço negativo) e aplique a legenda por cima.

**Especificação:**
- Fonte: sans-serif bold/black (ex: Montserrat ExtraBold, Poppins Black)
- Caixa: alta ou title case, nunca minúscula
- Fundo: barra sólida preta (opacidade 85–100%) OU contorno/stroke forte se sobre a foto
- Cor do texto: branco puro, com um destaque em ciano/azul-neon na palavra-chave
- Posição: terço inferior, alinhado à esquerda ou centralizado
- 1 a 2 linhas, máximo ~8 palavras

**Fórmulas de gancho (headline) — pilar curiosidade sobre IA/tech:**
1. "VOCÊ SABIA QUE A IA [FATO SURPREENDENTE]?"
2. "[X]% DAS PESSOAS ERRAM ESSA PERGUNTA DE TECNOLOGIA"
3. "ISSO QUE A INTELIGÊNCIA ARTIFICIAL JÁ CONSEGUE FAZER"
4. "O ERRO QUE ATÉ PROGRAMADOR SÊNIOR COMETE"
5. "A HISTÓRIA QUE NINGUÉM CONTA SOBRE [TEMA TECH]"
6. "RESPONDA EM 10 SEGUNDOS: [PERGUNTA DO QUIZ]"

**CTA fixo de rodapé (menor, abaixo do gancho):** `Teste seu conhecimento → link na bio`

---

## 4. Paleta e identidade

- Cor primária: `#0A84FF` (azul elétrico)
- Cor secundária: `#7B2FF7` (roxo neon)
- Cor de destaque: `#00E5FF` (ciano)
- Base: `#05070D` (quase preto, com leve dessaturação azul)
- Logo/selo: ícone de interrogação com circuito, canto inferior direito, sempre no mesmo tamanho (ex: 64px em post de 1080px)

---

## 5. Banco de 15 prompts prontos por pilar de conteúdo

| # | Pilar | Prompt de imagem (usar com o template do item 2) | Gancho sugerido |
|---|---|---|---|
| 1 | Curiosidade IA | Humanoid robot face half-covered in glowing blue circuitry, close-up, dark datacenter background, cinematic rim light | "A IA JÁ CONSEGUE LER SUA MENTE?" |
| 2 | Grandes nomes | Stylized cinematic portrait of Alan Turing silhouette merging into binary code, teal and black grade, dramatic side light | "O HOMEM QUE INVENTOU O COMPUTADOR MODERNO" |
| 3 | História da internet | Old CRT monitor glowing in a dark room, dial-up cables, nostalgic blue neon light, cinematic dust particles | "ASSIM COMEÇOU A INTERNET NO BRASIL" |
| 4 | Robôs & ficção científica | Humanoid robot standing in rain-soaked neon cyberpunk street, back view, reflections on wet asphalt | "O FUTURO JÁ CHEGOU (E VOCÊ NÃO PERCEBEU)" |
| 5 | Cibersegurança | Hooded figure silhouette in front of multiple glowing red and blue monitors, dark room, high contrast | "COMO HACKERS INVADEM SEM VOCÊ PERCEBER" |
| 6 | Cérebro x IA | Split composition: human brain on one side dissolving into glowing neural network circuitry on the other, symmetrical | "SEU CÉREBRO É MAIS RÁPIDO QUE UMA IA?" |
| 7 | Espaço & tech | Astronaut silhouette facing a giant holographic Earth data map, deep space background, cinematic blue glow | "A TECNOLOGIA QUE LEVOU O HOMEM À LUA" |
| 8 | Códigos & programação | Close-up of hands typing on a mechanical keyboard, lines of glowing code reflected on glasses, dark moody office | "O CÓDIGO QUE MUDOU A HISTÓRIA DA TECNOLOGIA" |
| 9 | Gadgets icônicos | Vintage first-generation smartphone glowing on a dark pedestal, museum spotlight, dramatic shadow | "VOCÊ LEMBRA DESSE CELULAR?" |
| 10 | Mitos sobre IA | Human hand and robotic hand almost touching, Michelangelo-style composition, blue and gold cinematic light | "O MAIOR MITO SOBRE INTELIGÊNCIA ARTIFICIAL" |
| 11 | Futuro & previsões | Futuristic city skyline with flying vehicles and holographic ads, night, cyberpunk color grade | "COMO SERÁ A TECNOLOGIA EM 2050" |
| 12 | Deep learning visualizado | Abstract glowing neural network sphere floating in dark void, particles of light, macro photography style | "É ASSIM QUE UMA IA 'PENSA'" |
| 13 | Ética & IA | Robot hand holding a human silhouette figure gently, dramatic chiaroscuro lighting, contemplative mood | "ATÉ ONDE A IA PODE IR?" |
| 14 | Erros comuns | Close-up of a red error symbol glitching on a dark screen, digital distortion effect, cinematic blue backlight | "O ERRO DE TECNOLOGIA QUE TODO MUNDO JÁ COMETEU" |
| 15 | Quiz-bait direto | Glowing neon question mark made of circuit lines floating above an open hand, dark background, dramatic spotlight | "VOCÊ ACERTA ESSA PERGUNTA SOBRE TECNOLOGIA?" |

---

## 6. Especificações por modelo

| Modelo | Ajustes recomendados |
|---|---|
| Midjourney v6 | `--ar 4:5 --style raw --q 2`, usar `--sref` com uma imagem de referência de paleta para manter consistência de feed |
| Flux (schnell/pro) | Priorizar prompt descritivo em inglês, ativar "raw photo" style, evitar prompts com texto embutido |
| Ideogram / DALL·E 3 | Únicos confiáveis para renderizar texto direto na imagem — usar apenas para variações rápidas de Stories, não para o feed principal (menor controle de grade cinematográfico) |
| Upscale/pós | Levar sempre para o Canva: aplicar LUT azul/roxo consistente + barra de texto + selo da marca |

---

## 7. Checklist antes de postar

- [ ] Paleta bate com a identidade (azul/roxo/ciano sobre preto)?
- [ ] Espaço negativo no terço inferior preservado?
- [ ] Gancho tem menos de 8 palavras e cria curiosidade genuína (sem clickbait falso)?
- [ ] Elemento tech simbólico está nítido e reconhecível em miniatura (teste no feed)?
- [ ] CTA "responda o quiz" presente?
- [ ] Selo/logo no mesmo canto de sempre?
- [ ] Formato 4:5 para feed / 9:16 para Reels-Stories?

---

## 8. Cadência de produção sugerida

- 3 posts/semana no pilar "curiosidade" (maior alcance)
- 1 post/semana "quiz-bait direto" (maior conversão para o link)
- 1 post/semana "grandes nomes" ou "história" (autoridade/salvamentos)
- Repetir os prompts do banco trocando `SUJEITO_PRINCIPAL` e `AMBIENTE` para variar sem perder consistência de marca
