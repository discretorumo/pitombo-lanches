# Pitombo Lanches — Appearance Service (Upload de Logo / Banner / Personalização)

Este repositório contém a **implementação backend** (Node.js + Express) e a especificação para gerenciar a **Personalização da Loja** do Pitombo Lanches: upload de logo, banners rotativos, ordenação, definir banner principal, versões (snapshot) e rollback.

> Funcionalidades principais:
> - Upload de **logo** (crop 1:1) e **banners** (crop 3:1) com processamento (Sharp).  
> - Geração de variantes (thumb / standard).  
> - Armazenamento em **S3** (CloudFront recomendado).  
> - Tabela `store_assets` e `appearance_versions` para histórico e rollback.  
> - Endpoints REST para integrar com o painel Admin React (componentes já fornecidos).

---

## Sumário
- [Requisitos](#requisitos)  
- [Estrutura do projeto](#estrutura-do-projeto)  
- [Variáveis de ambiente (.env)](#variáveis-de-ambiente-env)  
- [Instalação](#instalação)  
- [Migrações SQL](#migrações-sql)  
- [Executando (desenvolvimento)](#executando-desenvolvimento)  
- [Executando em produção (exemplo)](#executando-em-produção-exemplo)  
- [Endpoints principais](#endpoints-principais)  
- [Formato de resposta esperado](#formato-de-resposta-esperado)  
- [Checklist de integração Frontend ↔ Backend](#checklist-de-integração-frontend--backend)  
- [Recomendações de segurança & boas práticas](#recomendações-de-segurança--boas-práticas)  
- [Testes sugeridos](#testes-sugeridos)  
- [Observações / Notas finais](#observações--notas-finais)

---

## Requisitos
- Node.js >= 16
- PostgreSQL (ou adaptar SQL para outro BD)
- Conta AWS S3 (ou storage compatível) e CloudFront (recomendado)
- Ferramentas: `npm` ou `yarn`

Pacotes principais (sugeridos no `package.json`):
```
express, multer, sharp, @aws-sdk/client-s3, pg, uuid, dotenv, body-parser
```

---

## Estrutura do projeto (sugestão)
```
/server
  /routes
    appearanceRoutes.js
  /utils
    s3.js
    imageProcessor.js
  /db
    index.js         # wrapper pg
  app.js
  package.json
  .env
  migrations/
    0001_create_store_assets_and_versions.sql
```

---

## Variáveis de ambiente (.env)
Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis (exemplo):

```
PORT=3000
DB_CONN=postgres://user:pass@host:5432/dbname

AWS_REGION=eu-west-1
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
S3_BUCKET_NAME=seu-bucket
S3_PUBLIC_URL_BASE=https://cdn.seu-dominio.com

JWT_SECRET=seu_jwt_secret
MAX_UPLOAD_MB=8
```

> **IMPORTANTE:** não comite `.env` no repositório. Use secrets manager em produção (AWS Secrets Manager, Vault, etc).

---

## Instalação
No diretório do servidor:

```bash
npm install
# ou
yarn install
```

Pacotes recomendados (se não estiverem no package.json):
```bash
npm i express multer sharp @aws-sdk/client-s3 pg uuid dotenv body-parser
```

---

## Migrações SQL
Arquivo de migração de exemplo `migrations/0001_create_store_assets_and_versions.sql`:

```sql
-- Adiciona campos em stores (se ainda não existirem)
ALTER TABLE stores
  ADD COLUMN custom_name VARCHAR(100),
  ADD COLUMN show_name BOOLEAN DEFAULT TRUE,
  ADD COLUMN theme_primary VARCHAR(7) DEFAULT '#1c3ea6',
  ADD COLUMN theme_secondary VARCHAR(7) DEFAULT '#ffd025';

-- Tabela de assets
CREATE TABLE store_assets (
  id BIGSERIAL PRIMARY KEY,
  store_id INT NOT NULL REFERENCES stores(id) ON DELETE CASCADE,
  asset_type VARCHAR(30) NOT NULL, -- 'logo' | 'banner'
  filename VARCHAR(512) NOT NULL,
  url TEXT NOT NULL,
  width INT,
  height INT,
  mime VARCHAR(100),
  size_bytes INT,
  primary_flag BOOLEAN DEFAULT FALSE,
  order_idx INT DEFAULT 0,
  created_by INT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  is_active BOOLEAN DEFAULT TRUE
);

-- Tabela de versões / snapshots
CREATE TABLE appearance_versions (
  id BIGSERIAL PRIMARY KEY,
  store_id INT NOT NULL REFERENCES stores(id) ON DELETE CASCADE,
  snapshot JSONB NOT NULL,
  label VARCHAR(200),
  created_by INT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

CREATE INDEX ON store_assets(store_id, asset_type);
CREATE INDEX ON appearance_versions(store_id, created_at);
```

Execute a migração (ex.: com `psql` ou ferramenta de migração preferida).

---

## Executando (desenvolvimento)
Certifique-se de ter `.env` preenchido e PostgreSQL rodando.

```bash
npm run dev
# ou
node app.js
```

O servidor ficará acessível em `http://localhost:3000` (ou porta definida em `.env`).

---

## Executando em produção (exemplo)
- Configure variáveis de ambiente no servidor/CI.
- Use `pm2` ou systemd para rodar o processo Node:

Exemplo com pm2:
```bash
npm install -g pm2
pm2 start app.js --name appearance-service
pm2 save
```

Use um CDN (CloudFront) apontando para o bucket S3 para servir imagens com performance.

---

## Endpoints principais (resumo)
> Prefixo `/api` (conforme `app.js` do exemplo)

- `GET  /api/stores/:storeId/appearance`  
  → Retorna meta (custom_name, cores) + `logo` + `banners[]`.

- `POST /api/stores/:storeId/appearance/upload-asset`  
  → Multipart/form-data (file + asset_type=`logo|banner` + optional banner_id)  
  → Processa imagem, salva no S3, cria `store_assets` e gera snapshot version.

- `DELETE /api/stores/:storeId/appearance/asset/:assetId`  
  → Marca asset como `is_active=false` e cria snapshot (opcionalmente apaga do S3).

- `POST /api/stores/:storeId/appearance/banners/reorder`  
  → Body `{ order: [bannerId1, bannerId2, ...] }` → atualiza `order_idx`.

- `POST /api/stores/:storeId/appearance/banner/:bannerId/set-primary`  
  → Define `primary_flag` para esse banner e desempata os demais.

- `POST /api/stores/:storeId/appearance/meta`  
  → Body `{ custom_name, show_name, theme_primary, theme_secondary }` → atualiza `stores` e cria snapshot.

- `GET  /api/stores/:storeId/appearance/versions`  
  → Lista versões (id, label, created_at).

- `POST /api/stores/:storeId/appearance/rollback`  
  → Body `{ version_id }` → restaura snapshot (meta + assets actives) e registra nova version.

---

## Formato de resposta esperado (exemplo upload)
Exemplo de sucesso em upload:
```json
{
  "success": true,
  "data": {
    "id": 123,
    "url": "https://cdn.example.com/stores/12/banner-uuid-std.jpg",
    "type": "banner",
    "primary": false
  }
}
```

Erros retornam `HTTP 4xx/5xx` com corpo:
```json
{ "success": false, "message": "descrição do erro" }
```

---

## Checklist de integração Frontend ↔ Backend (rápido passo-a-passo para dev)
Siga este checklist para integrar o componente React (`StoreAppearanceEditorExtended.jsx`) com o backend:

1. **Criar migração**: rode o script SQL em `migrations/0001_create_store_assets_and_versions.sql`.
2. **Configurar .env**: adicione variáveis AWS, DB e JWT conforme mostrado acima.
3. **Instalar dependências** (backend): `npm i express multer sharp @aws-sdk/client-s3 pg uuid dotenv body-parser`.
4. **Implementar `requireAdmin`**: middleware que valida JWT e checa role (admin | owner). O componente frontend envia `Authorization: Bearer <token>`.
5. **Endpoints**: implemente os endpoints conforme a seção *Endpoints principais* (nomes e formatos de request/response devem bater com o frontend).
6. **CORS & CDN**: permita CORS para o painel admin; configure CloudFront diante do bucket S3; devolva `S3_PUBLIC_URL_BASE` adequado.
7. **Upload contract**: `POST /api/stores/:storeId/appearance/upload-asset` deve responder com `{ success:true, data:{ id, url, type, primary } }`.
8. **Versions**: implemente snapshots em `appearance_versions` sempre que fizer upload / meta update / delete / set-primary / reorder.
9. **Rollback endpoint**: `POST /api/stores/:storeId/appearance/rollback` deve restaurar meta e assets ativos e retornar o novo estado.
10. **Cache-bust**: ao retornar o `url` de um asset, append `?v=<timestamp>` ou atualize `logo_updated_at` na tabela `stores` para que o frontend invalide cache. Recomendar o frontend a usar `logo_url + '?v=' + logo_updated_at` após alteração.

---

## Recomendações de segurança & boas práticas
- **Autenticação & Autorização**: Todos os endpoints de escrita (upload/delete/rollback) exigem JWT e role `admin/owner` (middleware `requireAdmin`).  
- **Validação**: valide MIME type e tamanho no backend (não confiar só no frontend).  
- **Sanitização**: sanitize `custom_name` e campos textuais para evitar XSS.  
- **Rate limit**: aplicar rate-limit nos endpoints de upload para evitar abuso.  
- **Bucket S3**: restrinja permissões de escrita (IAM) e use CloudFront com regras de cache.  
- **Backups / Reter versões**: manter N versões (ex.: 10) e criar job para remover assets antigos (após 30 dias) se desejar.  
- **Logs & Auditoria**: registre `created_by`, `created_at` em `appearance_versions` para audit trail.

---

## Testes sugeridos
1. Upload de logo PNG (fundo transparente) — verificar preview e URL no response.  
2. Upload de banner JPG grande (>2MB) — verificar compressão e thumb criada.  
3. Reordenar banners — verificar `order_idx`.  
4. Set primary banner — verificar `primary_flag`.  
5. Delete asset — verificar `is_active=false` e que a imagem não aparece no front.  
6. Rollback — testar restaurar snapshot e validar assets reativados.  
7. Permissões — usuário sem role admin não pode alterar.

---

## Observações / Notas finais
- O backend entregue aqui é um **exemplo de integração** projetado para funcionar com os componentes React que foram fornecidos no painel Admin. Adapte nomes de rotas/headers conforme seu projeto.  
- Para performance, gere WebP/AVIF no server e entregue via CDN.  
- Se preferir, eu posso empacotar os arquivos `.js` e disponibilizar um zip pronto para o dev — basta pedir.

---

Se quiser, gero agora o arquivo pronto para download com esse README (MD). Também posso adicionar um `CHANGELOG.md` e um `LICENSE` (MIT) se precisar. Basta me dizer o que prefere.
