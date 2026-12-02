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

## Marca
Logos e banners em `assets/`, do kit «AtlasSapiens_Kit_Projeto_Logos_Banners_v1» (Drive, 4 nov. 2026): símbolo globo+livro (variante 1, recomendada), favicon, Open Graph e banners de área. Parceiros no rodapé: GEO Internacional e IN7ARTES.

## Domínio atlassapiens.com
Registo: WebTuga (DreamFusion), DNS em NS1/NS2/NS3.WTSERVERS.COM.
1. Netlify → Add new site → Import from GitHub → `inlisboa-coder/in7artes`; Base directory `atlas-sapiens-galeria`; Build command vazio; Publish directory `atlas-sapiens-galeria`.
2. Nesse site: Domain management → Add domain → `atlassapiens.com` (e `www`).
3. No painel DNS da WebTuga: registo `A` para `@` → `75.2.60.5`; registo `CNAME` para `www` → `<nome-do-site>.netlify.app`. Apagar outros registos A/AAAA de `@` e `www`.
4. Netlify emite o certificado HTTPS automaticamente depois de o DNS propagar.

## Ligação ao portal
A galeria já liga ao portal (`https://atlassapiens-v2-in7artes.vercel.app/`) no topo e no rodapé.
No portal V2 falta acrescentar ao menu principal:

```html
<a href="https://atlassapiens-galeria-in7artes.vercel.app/">Galeria de infografias</a>
```

Os links dos testes usam `#teste-<id>`; confirmar o formato real das rotas dos testes no portal V2.
