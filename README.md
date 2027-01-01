# Forno Solar Pizza — App de pedidos

Web app de pedidos para pizzaria: sabores, tamanhos, bordas e bebidas com montagem passo a passo do pedido.

> Prévia de app de pedidos montada para apresentação à Forno Solar Pizza (modelo demonstrativo). A loja ainda não adotou esta página.

## Stack
HTML, CSS e JavaScript puro em página única, mobile-first, sem backend.

## Funcionalidades
- Cardápio navegável por categorias com fotos
- Carrinho com quantidades, observações e total em tempo real
- Montagem de pizza por tamanho/sabor e adicionais
- Finalização do pedido formatada para o WhatsApp da loja

## Como rodar
Sirva a pasta com qualquer servidor estático (`npx serve .`) ou abra o `index.html`.

## Imagens
A pasta `imagens/` contém as 21 fotos utilizadas no aplicativo. O arquivo `mapeamento-imagens.json` liga cada item do cardápio (27 itens com imagem) à foto exata em `imagens/`; o `index.html` já aponta cada item para a respectiva imagem.
