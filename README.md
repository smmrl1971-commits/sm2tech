# sm2tech

Repositório da marca **sm2tech**: *gestão do negócio na palma da mão*.

Aqui fica tudo o que é construído para a marca, começando pelo site institucional publicado em **https://sm2tech.com.br**.

## Estrutura

| Arquivo | Para que serve |
|---|---|
| `index.html` | Site institucional (página única, HTML e CSS puros) |
| `CNAME` | Domínio próprio usado pelo GitHub Pages |

## Como editar o site

1. Edite o `index.html` direto no GitHub (ícone de lápis) ou no seu computador.
2. Faça o commit na branch `main`.
3. Em poucos minutos o GitHub Pages publica a nova versão.

## Publicação (GitHub Pages)

1. Em **Settings > Pages**, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
2. Em *Custom domain*, informe `sm2tech.com.br` e marque *Enforce HTTPS* quando liberar.

## DNS no Registro.br

Na zona DNS do domínio `sm2tech.com.br`, crie:

| Tipo | Nome | Valor |
|---|---|---|
| A | (vazio / @) | 185.199.108.153 |
| A | (vazio / @) | 185.199.109.153 |
| A | (vazio / @) | 185.199.110.153 |
| A | (vazio / @) | 185.199.111.153 |
| CNAME | www | smmrl1971-commits.github.io |

A propagação pode levar algumas horas.
