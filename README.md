# E a faculdade?

Descobre em que ano você provavelmente se forma.

**[anabastos.me/e-a-faculdade](https://anabastos.me/e-a-faculdade/)** — abre no navegador, sem conta e sem build.

## Como funciona

Você informa três números:

- **matérias faltando** — quantas disciplinas ainda tem pra fechar o curso;
- **matérias por semestre** — quantas você costuma pegar por semestre;
- **chance de reprovação por matéria** — em % (0 se você é otimista).

O cálculo:

```
semestres = (faltando ÷ por semestre) × (1 + reprovação ÷ 100)
meses     = semestres × 6
ano       = hoje + meses
```

Com o resultado na tela, ele busca na Wikipédia o resumo do ano em que você se forma. Se a busca falhar (CORS, rede, bloqueio), a resposta continua lá — a lista é só enfeite.

## Rodar local

A versão publicada é um arquivo só, sem dependências:

```bash
cd docs && python3 -m http.server 8000
# http://localhost:8000
```

Ou abre `docs/index.html` direto no navegador.

## Estrutura

- `docs/index.html` — **é o site**. HTML/CSS/JS puro, num arquivo; o GitHub Pages serve `/docs` (branch `master`) em `anabastos.me/e-a-faculdade`.
- `docs/favicon.ico` — ícone.
- `src/` — a versão original de 2017, em React 15 + `react-scripts` 1.0.7. **Não é o que está no ar**: fica no repositório como referência.
- `public/` — boilerplate do create-react-app usado naquela versão.

### Versão React (histórica)

```bash
yarn install && yarn start
```

Precisa de Node antigo — `react-scripts` 1.0.7 não roda em Node atual. O visual dela usava Pure CSS (`src/css/pure-min.css` + `side-menu.css`), a mesma base que a página atual imita.
