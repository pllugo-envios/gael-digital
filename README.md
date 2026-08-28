# Gael Digital — protótipo 1

Personagem interativo da Pllugo Envios.

## Estrutura

    index.html
    assets/gael/*.webp        8 poses oficiais do Gael
    assets/models/            futuro gael.glb

## Rodar localmente

Dentro desta pasta:

    python3 -m http.server 8080

Abra http://localhost:8080

Não abra o index.html por duplo clique: no protocolo file:// o navegador
bloqueia a textura WebGL e o personagem cai no modo simplificado
(sem piscada, sem respiração, sem deformação).

## Publicar no GitHub Pages

Suba o conteúdo desta pasta para o repositório e ative Pages.
Nenhuma build, nenhuma dependência instalada.

## API

    Gael.say('texto', { type: 'warning' })
    Gael.pointToElement('#card-sla', 'mensagem')
    Gael.alert('mensagem', '#card-risco')
    Gael.celebrate() / Gael.think() / Gael.runTo(x) / Gael.jump()

Ou por evento, sem acoplar o dashboard ao personagem:

    document.dispatchEvent(new CustomEvent('gael:alert', {
      detail: { message: 'SLA abaixo de 90%', target: '#sla-card' }
    }));

Trocar os nomes de arquivo: objeto GAEL_ASSETS, no topo do script.
Conectar IA de verdade: corpo do método GaelAIAdapter.ask().
