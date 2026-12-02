# Atlas Sapiens — Galeria de infografias

Página estática (sem build): `index.html` + `catalogo.json` (cópia legível do catálogo embutido na página).

## Coleções
Atlas TOP · Atlas GEO · Atlas Arts · Atlas History · Atlas Science · Atlas Nature · Atlas Maps · Atlas Future.
Uma infografia pode pertencer a várias coleções.

## Regra editorial
Cada entrada do catálogo tem: `tema`, `titulo`, `data`, `origem` (projeto de origem), `colecoes`, `fonte`, `unidade`, `dados` e o teste de conhecimentos (`#teste-<id>` no portal V2).
`estado: "arquivo"` mostra o selo «Arquivo · rever»: os valores vêm do arquivo editorial e têm de ser confirmados antes de serem apresentados como atuais.

## Primeira publicação (2 dez. 2026)
Dez temas do arquivo «Os Maiores» do GEO Internacional, top 5 cada: economias, países populosos, maiores países, cidades, montanhas, rios, lagos, desertos, ilhas, oceanos.
Por importar: imagens originais (ex.: pasta Drive «GEO Internacional - Os Maiores - Rios do Planeta») e rankings completos TOP 25.

## Ligação ao portal
A galeria já liga ao portal (`https://atlassapiens-v2-in7artes.vercel.app/`) no topo e no rodapé.
No portal V2 falta acrescentar ao menu principal:

```html
<a href="https://atlassapiens-galeria-in7artes.vercel.app/">Galeria de infografias</a>
```

Os links dos testes usam `#teste-<id>`; confirmar o formato real das rotas dos testes no portal V2.
