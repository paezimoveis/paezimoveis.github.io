# Site da Paez Imóveis

Site da Paez Imóveis: compra, venda e locação em Vila Olímpia, Itaim Bibi, Brooklin, Moema, Vila Mariana e Mooca (São Paulo/SP). CRECI 48671-J.

Endereço de teste: https://paezimoveis.github.io

## Como o site está organizado

| Arquivo / pasta | O que é |
|---|---|
| `index.html` | A página do site (textos, visual, contatos) |
| `imoveis.json` | A lista de imóveis anunciados |
| `fotos/<código>/` | As fotos de cada imóvel, ex.: `fotos/PZ101/1.jpg` |
| `img/` | Logo e ícone do site |

## Como cadastrar um imóvel

1. Crie a pasta `fotos/<código do imóvel>/` e envie as fotos (no GitHub: **Add file → Upload files**).
2. Peça ao Claude: "cadastra o imóvel PZ109 com as fotos da pasta fotos/PZ109: apartamento, 2 dorm., R$ ..., bairro ...".

Cada imóvel em `imoveis.json` tem estes campos:

```json
{
  "cod": "PZ109",
  "fin": "venda",
  "tipo": "Apartamento",
  "titulo": "Título do anúncio",
  "bairro": "Vila Olímpia",
  "preco": 950000,
  "quartos": 2, "suites": 1, "banheiros": 2, "vagas": 1, "area": 70,
  "desc": "Descrição do imóvel.",
  "fotos": ["1.jpg", "2.jpg", "3.jpg"]
}
```

- `fin`: `"venda"` ou `"aluguel"` (no aluguel o preço é o valor mensal).
- Imóvel de venda que também aceita locação: use `"fin": "venda"` e informe o valor mensal em `"aluguel"`.
- Para tirar um imóvel do ar sem apagar, adicione `"ativo": false`.
- Imóveis com `"exemplo": true` são de demonstração e fazem aparecer o aviso amarelo no topo do site.
