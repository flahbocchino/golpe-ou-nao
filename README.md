# GOLPE OU NÃO?

Arcade de sobrevivência a golpes digitais. As mensagens, ligações e telas aparecem como no celular de verdade — WhatsApp, SMS, ligação, app bancário, marketplace, interfone e caixa eletrônico — e o jogador tem poucos segundos pra decidir antes que o golpe aconteça.

**Jogue aqui:** https://flahbocchino.github.io/golpe-ou-nao/

---

## Sobre o projeto

Projeto de conscientização em segurança digital construído como ferramenta educativa e peça de portfólio em segurança/OSINT. Cobre os padrões de golpe mais comuns no Brasil, com foco em ensinar o *porquê* de cada decisão, não só acertar ou errar.

Nem todo cenário é golpe — algumas mensagens são legítimas de propósito, pra treinar discernimento real em vez de reflexo automático de "bloquear tudo".

## Como funciona

- **3 níveis de dificuldade** (Iniciante, Intermediário, Avançado) + **Modo Aleatório**, que mistura os golpes dos 3 níveis numa partida só, cada um mantendo o tempo de reação do nível de origem
- **Cronômetro que aperta** conforme a partida avança — decisão sob pressão, igual à vida real
- **Pontuação por prejuízo evitado/sofrido**, em vez de sistema de vidas
- **Posição das respostas embaralhada** a cada rodada, pra evitar padrão de clique
- **Relatório de desempenho por categoria** ao final de cada nível, mostrando em qual tipo de golpe o jogador é mais vulnerável
- **Recorde salvo por nível** (armazenamento local do navegador)

## Categorias de golpe cobertas

Golpe do Pix (falso motoboy, devolução fraudulenta) · WhatsApp clonado / código de verificação · Falso parente em apuros · Central falsa de banco · Boleto adulterado · QR Code malicioso · Falso funcionário (interfone) · Phishing por SMS (Correios, INSS, multas) · Golpe do emprego · Investimento milagroso · Sextortion · App bancário falso · Clonagem de cartão em caixa eletrônico · Marketplace falso · Motorista de app falso · Voz clonada por IA (deepfake de áudio)

## Stack

HTML, CSS e JavaScript puro — um único arquivo autocontido, sem build, sem dependências além das fontes do Google. Roda em qualquer navegador, hospedado via GitHub Pages.

## Estrutura

```
index.html   → jogo completo (markup, estilo e lógica)
```

## Licença

© 2026 Flávia Bocchino — Todos os direitos reservados.
