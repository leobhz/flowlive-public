# FlowLive — Guia de marca (documento vivo)

> Versão 1.0 — F5 (2026-12-08). A escolha final do logo canônico é decisão do
> Leo; este documento registra o padrão aplicado a partir da arte existente,
> sem travar a fase esperando essa decisão.

## Logo

A arte original é um triângulo de "play" em contorno violeta, atravessado por
três linhas de fluxo (duas violetas, uma laranja) com pontos à esquerda, e a
wordmark **Flowlive** abaixo. Os três arquivos raster existentes
(`assets/flowlive-logo-pitch.png`,
`flowlive-conheca/assets/flowlive-logo.png` e
`flowlive-logo-alpha_39bdafa7.png`) são a mesma arte; nenhum tinha versão
clara nem SVG. A recriação vetorial abaixo é o arquivo canônico a partir de
agora.

| Arquivo | Uso |
| --- | --- |
| `assets/flowlive-logo.svg` | Lockup completo, wordmark branca — fundos escuros (padrão) |
| `assets/flowlive-logo-dark.svg` | Lockup completo, wordmark `#0B0B10` — fundos claros |
| `assets/flowlive-mark.svg` | Só o símbolo (play + fluxo) — favicon, avatares, espaços pequenos |
| `assets/flowlive-logo.png` | Export PNG do lockup claro, 1170×675, fundo transparente |
| `assets/flowlive-logo-dark.png` | Export PNG do lockup escuro, 1170×675, fundo transparente |
| `assets/flowlive-logo-pitch.png` | Raster original (referência histórica; não usar em peças novas) |

- **Proporção do lockup:** 1170×675 (símbolo 640×360 no topo, wordmark abaixo).
- **Área de respiro:** pelo menos a altura do "F" da wordmark em todos os lados.
- **Tamanho mínimo:** lockup 120 px de largura; símbolo 24 px.
- **Não fazer:** esticar, recolorir o símbolo, trocar a wordmark de fonte,
  colocar a versão branca sobre fundo claro (ou a escura sobre fundo escuro),
  nem usar o logo sobre foto/vídeo sem um fundo que garanta contraste.

Os PNGs foram gerados localmente a partir da mesma geometria do SVG
(`DejaVu Sans Bold` no lugar da Inter, que não existe na máquina de build);
o SVG é a fonte de verdade — para reexportar, prefira um renderizador de SVG
com Inter instalada.

## Cores

### Marca

| Nome | Hex | Uso |
| --- | --- | --- |
| Violeta | `#7C3AED` | Símbolo, acento de IA, links |
| Violeta claro | `#8B5CF6` | Fluxo, gradientes |
| Violeta suave | `#A855F7` / `#C4B5FD` | Gradiente, detalhes |
| Laranja | `#FF7A18` | Fluxo, acento de oportunidade |
| Laranja âmbar | `#FFA726` | Gradiente do fluxo |

### Site público (escuro executivo — landing)

Fundo `#0B0B10`, superfícies `#101114` / `#191B20`, texto `#F0EFF5`,
laranja de ação `#F4821F`. Mantido escuro por decisão da F5.

### Hotsite do consumidor (claro e quente — F5)

Fundo papel `#FFF8F0`, cartões `#FFFFFF`, texto `#241A10`, texto secundário
`#6E5F4E`, ação `#C2410C` (texto de ação `#9A3412`), perigo `#E11D48`,
IA `#6D28D9`. Todos os pares texto/fundo passam no WCAG AA (4.5:1) —
ver `client/src/pages/hotsite/hotsiteTheme.ts` no repo do app.

## Tipografia

- **Inter** em tudo: wordmark (ExtraBold 800), títulos e texto.
- Fallback: `ui-sans-serif, system-ui, sans-serif`.
- A landing pública carrega a Inter via Google Fonts; o app usa a Inter do
  bundle.

## Voz e honestidade (regra da casa)

- Números de mercado são **contexto**, nunca promessa de resultado da
  plataforma: citar a fonte (ex.: "CNDL/SPC", "Grand View Research") e
  deixar explícito que não são resultados da FlowLive.
- Sem números de conversão, depoimentos ou resultados inventados no site.
- Status do produto é dito com clareza: "Em piloto com lojas selecionadas"
  / "Disponível no piloto" — a waitlist é o acesso ao piloto.

## Superfícies

- **Site público** (`flow-live.com`): escuro executivo, logo branca no header
  e cartão final com logo + nome + site.
- **Hotsite do consumidor** (`/live/*` no app): claro e quente; a marca da
  **loja** (logo/cor/nome do tenant) fica em primeiro plano no header e a
  FlowLive aparece só como "powered by" discreto no rodapé. A live ao vivo é
  superfície de vídeo em fullscreen — os elementos sobre o vídeo continuam
  escuros por legibilidade.
- **Console / admin / sala da vendedora:** escuros (não mudam na F5).

## Arquivos relacionados

- `index.html` — landing pública.
- `live.html` — hotsite estático (legado; decisão sobre o canônico pendente).
- `live-claro-draft.html` — rascunho claro/quente do hotsite estático, sem
  uso no ar até a decisão do hotsite canônico.
- No repo do app: `client/src/pages/hotsite/hotsiteTheme.ts` (paleta e
  guardas de contraste) e `server/hotsiteTheme.test.ts` (testes de contraste).
