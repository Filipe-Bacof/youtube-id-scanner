# YouTube ID Scanner

Uma pequena ferramenta (propositalmente inútil) que pega o ID de um vídeo do YouTube, altera os caracteres em sequência e verifica quais desses novos IDs correspondem a vídeos que existem de verdade.

## Como usar

1. Abra o `index.html` no navegador (Chrome, Edge ou Firefox). Não precisa de servidor nem de instalação.
2. Cole o link de um vídeo do YouTube (ou só o ID de 11 caracteres).
3. Escolha qual dos 11 caracteres será alterado.
4. Escolha quantas URLs válidas encontrar antes de parar: 🏆 1, 🥇🥈 2 ou 🥇🥈🥉 3.
5. Clique em **Procurar**. Um feedback sonoro é emitido a cada URL válida encontrada.

Dá para mudar a meta durante a procura ou interromper a qualquer momento.

## Como funciona

- **Geração dos IDs:** o caractere escolhido avança pelo alfabeto base64 de URL (`A–Z a–z 0–9 - _`). Quando as opções dele acabam, ele volta ao início e o caractere anterior avança, como um odômetro. Depois dos caracteres à esquerda, passam a avançar os da direita. O 11º caractere usa só os 16 símbolos válidos nessa posição.
- **Verificação:** para cada ID, a página carrega a miniatura em `https://i.ytimg.com/vi/<ID>/mqdefault.jpg`. Vídeo existente retorna uma imagem de 320×180; ID inexistente retorna erro 404 ou a imagem cinza padrão de 120×90. São feitas 8 verificações em paralelo.
- **Limitação:** vídeos privados ou removidos podem aparecer como inexistentes.

## Por que quase nunca encontra nada

Os IDs do YouTube codificam um número aleatório de 64 bits: são 2⁶⁴ ≈ 18,4 quintilhões de IDs possíveis. Uma pesquisa da UMass Amherst estimou cerca de 14,8 bilhões de vídeos públicos em 2024, ou seja, aproximadamente 1 vídeo a cada 1,25 bilhão de IDs. Como os IDs são aleatórios, IDs vizinhos não têm relação nenhuma entre si. A 100 verificações por segundo, achar um único vídeo leva em média de 4 a 5 meses.

## [Tecnologias](https://github.com/Filipe-Bacof/Filipe-Bacof/blob/main/image.png)

Um único arquivo `index.html` com HTML, CSS e JavaScript puros, sem dependências. O som é gerado no próprio navegador com a Web Audio API.
