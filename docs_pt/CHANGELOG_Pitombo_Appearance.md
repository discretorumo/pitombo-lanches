# CHANGELOG — Pitombo Lanches Appearance Service

Todas as alterações e melhorias documentadas para o módulo de personalização do Pitombo Lanches.

---

## [1.0.0] - 2025-11-03
### Adicionado
- Estrutura inicial do serviço de aparência (Node.js + Express).
- Upload de logo (PNG/JPG/WebP) e banners (rotativos e principal).
- Geração de versões/snapshots e rollback automático.
- Endpoint REST completo para meta (nome/cores) e assets.
- Documentação detalhada (README + Checklist de integração).
- Processamento de imagens com Sharp (thumbs e compressão).

### Melhorias
- Campos adicionais na tabela `stores` (nome, cores).
- Migrações SQL otimizadas e seguras com índices.
- Compressão otimizada para PNG e JPEG.
- Suporte ao cache-busting com timestamps.

### Planejado
- Integração direta com painel React (preview ao vivo).
- API de WebSocket para atualização em tempo real.
- Suporte à exclusão automática de versões antigas.
- Conversão opcional para WebP e AVIF.

---

## [0.9.0] - 2025-10-29
### Protótipo
- Versão base de teste com endpoints estáticos e uploads locais.
- Definição da modelagem SQL e arquitetura do serviço.
