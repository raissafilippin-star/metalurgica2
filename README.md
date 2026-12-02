# Metalúrgica Digital — IHM V2.4

IHM web client-side (HTML5 + CSS3 + JavaScript puro) para monitoramento de células robotizadas.
UC Codificação para Front-End — SESI SENAI Maravilha.

## Como executar
Abra `index.html` no navegador (nenhum servidor ou back-end necessário).
Ícones (Phosphor) e fontes (Inter, JetBrains Mono) são carregados por CDN; sem internet o sistema funciona, apenas com fontes/ícones padrão.

## Arquitetura
- `index.html` — estrutura semântica (header, nav, main, sections, forms, table com `th scope`).
- `estilo.css` — tema escuro no cabeçalho, layout em Grid/Flexbox, responsivo (desktop, tablet ≤1100px, smartphone ≤700px).
- `script.js` — dados em array JSON, filtros combinados, validação, `localStorage` (OS, comunicados, rascunho e modo).

## Decisões de segurança e validação
- Todo texto vindo do usuário passa por `esc()` antes de entrar no DOM (prevenção de XSS).
- OS bloqueada se houver campo vazio, e-mail inválido, telefone < 10 dígitos ou diagnóstico < 15 caracteres; mensagens em tempo real.
- Rascunho salvo em `localStorage` e recuperado automaticamente ao recarregar. Nenhuma credencial no repositório.

## Acessibilidade (WCAG 2.1)
Labels associados, `aria-live` nos feedbacks, `aria-invalid`/`aria-describedby` nos erros, `aria-current` na navegação, link "pular para o conteúdo", foco visível, contraste reforçado, alvos de toque de 48px no Modo Técnico.
