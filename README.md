# CS2 UTILITY MASTER

Plataforma mobile-first para estudar utilitários de Counter-Strike 2, com prioridade de utilização no iPhone 14 Pro (Safari e modo PWA).

## O que inclui

- Interface responsiva com navegação inferior própria para telemóvel.
- Áreas para dashboard, mapas, biblioteca de granadas, Entry Executions e treino.
- Favoritos, progresso e histórico guardados localmente no dispositivo.
- Vídeos incorporados e ligação para a fonte original.
- PWA com manifest, service worker e ícones PNG para iOS/Android.
- Mirage tem referências de vídeo iniciais. Os outros mapas aparecem no mapa pool, mas as lineups ficam assinaladas como por validar até haver fontes verificadas.

## Map pool

A lista inicial contempla os sete mapas Active Duty de 2026 (Ancient, Anubis, Cache, Dust II, Inferno, Mirage e Nuke) e Vertigo como mapa opcional da FACEIT. A votação de Season 10 anunciada pela FACEIT escolhe um mapa opcional entre Cobblestone, Vertigo, Overpass e Train; confirma a seleção final no lançamento da época antes de alterar o estado do mapa.

## Executar localmente

Requer Node.js 20 ou superior.

```bash
npm install
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
npm run preview
```

## Publicar para abrir no iPhone

A forma mais simples é publicar gratuitamente na Vercel:

1. Extrai esta pasta e envia o projeto para um repositório GitHub.
2. Entra em https://vercel.com, escolhe **Add New → Project** e importa o repositório.
3. Mantém o preset **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Carrega em **Deploy**. A Vercel fornece um endereço HTTPS público.
5. No iPhone 14 Pro, abre esse endereço no Safari → botão **Partilhar** → **Adicionar ao ecrã principal** → **Adicionar**.

Também pode ser publicado na Netlify com build `npm run build` e pasta de publicação `dist`.

## Nota de rigor

Os vídeos de Mirage são referências de terceiros, não certificações de lineups. Confirma posições, pontos de mira, timings e aterragens no build atual do CS2, em servidor privado. Não uses a etiqueta de referência como garantia de execução perfeita em FACEIT.

## Stack

React, TypeScript, Vite, Lucide React e CSS responsivo.
