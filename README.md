# Nena Bolos

Loja de encomenda de bolos, com o painel onde a confeitaria recebe os pedidos. O cliente escolhe o bolo, o recheio e o dia, e o pedido aparece no painel.

A Nena Bolos é uma marca fictícia. Nenhum pedido é real.

**[Abrir a loja](https://gwcodes.com.br/confeitaria/)** e **[abrir o painel](https://gwcodes.com.br/confeitaria/painel.html)**

![Página inicial da loja, com um bolo de morango](docs/loja.jpg)

## O que dá para fazer

- Dizer para quantas pessoas é o bolo e ver o peso e o preço.
- Escolher massa, recheio, o texto da plaquinha e o dia da retirada.
- Acompanhar o pedido, do recebimento até a retirada.
- No painel, ver as retiradas de cada dia, somar o que a cozinha precisa fazer e mudar o andamento. A página do cliente se atualiza sozinha.

![Painel com os pedidos do dia](docs/painel.jpg)

## Como funciona

HTML, CSS e JavaScript, sem bibliotecas. Os pedidos ficam guardados no navegador (`localStorage`), por isso a loja e o painel precisam estar abertos no mesmo navegador. Para uma loja de verdade, o próximo passo é trocar isso por um servidor com banco de dados.

- `loja.js`: a loja, da escolha do bolo ao acompanhamento.
- `painel.js`: o painel de pedidos.
- `dados.js`: bolos, preços e pedidos, usados pelos dois.

## Como rodar

```bash
git clone https://github.com/GWCodesDev/confeitaria-nena-bolos.git
cd confeitaria-nena-bolos
python -m http.server 8000
```

Abra http://localhost:8000. Precisa de internet para carregar as fotos.

As fotos são do Unsplash, com os autores em `creditos.html`. As fontes Instrument Sans e Instrument Serif têm a licença junto dos arquivos.

Este projeto também está dentro do meu [portfólio](https://gwcodes.com.br).

## Autor

Gabriel William · [Portfólio](https://gwcodes.com.br) · [LinkedIn](https://www.linkedin.com/in/gabriel-william7/)
