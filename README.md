# 7maior — protótipo web

App para ajudar músicos de igreja a tocar com harmonia bonita. Protótipo em um único `index.html` (HTML + CSS + JS puro, sem build).

## O que faz
- **Mapa dos graus "sobe / cai"**: tônica à esquerda; acima do eixo os acordes que sobem (IV, ii, vi), abaixo os que caem de volta (V, vii°, iii).
- **Campo harmônico** em qualquer tom, maior/menor, com ou sem 7ª, e diagrama de violão de cada acorde.
- **Progressões** prontas, tocadas e animadas no mapa.
- **Acordes de passagem dentro do mapa**: dominante secundária, ii–V, diminutos, baixo caminhando e empréstimo modal, entre quaisquer dois graus (toque longo ou “Ligar acordes”).
- **Ouvir (microfone, experimental)**: detecta acordes, andamento e tom automaticamente, inclusive acordes fora do campo. Modo demo se o microfone for negado.
- Responsivo: desktop, celular deitado e em pé.

## Como rodar
Abra o `index.html` no navegador. Para usar o microfone, sirva via `localhost` (ex.: extensão Live Server do VS Code) ou HTTPS.
