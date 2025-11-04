# – Plataforma de Delivery Completa

Solução integrada para gestão de pedidos, cozinha e entregas em tempo real.  
Projetada para restaurantes e lanchonetes que desejam automatizar suas operações de forma prática e profissional.

---

## 🚀 Visão Geral

A **Plataforma de Delivery Completa** é composta por **cinco módulos integrados**, que trabalham em conjunto para gerenciar todas as etapas do processo de venda — desde o pedido do cliente até a entrega final.

### Módulos Principais:
1. 🛍️ **Cliente** – aplicativo ou site onde o usuário faz pedidos.  
2. 🧾 **Balcão (PDV)** – recebe, aceita e gerencia pedidos de retirada e delivery.  
3. 👨‍🍳 **Cozinha** – exibe os pedidos aceitos e controla o status de preparo.  
4. 🚴 **Entregador** – app para acompanhar entregas com GPS em tempo real.  
5. 🧠 **Admin (Painel do Dono)** – painel de controle completo com relatórios, catálogo, finanças e configurações.

---

## 🔄 Fluxo de Funcionamento

### Diagrama de Fluxo (texto)

```
Cliente → Faz pedido (app/web)
     ↓
Balcão → Recebe o pedido e aceita
     ↓
Cozinha → Prepara o pedido
     ↓
Entregador → Retira e inicia entrega (rastreamento GPS)
     ↓
Cliente → Recebe pedido e confirma entrega
```

### Pagamento
O cliente escolhe entre:
- 💶 **Dinheiro**
- 💳 **Cartão (via MBWay, Stripe ou terminal físico)**

Pedidos pagos em dinheiro só são recebidos pelo restaurante após a entrega confirmada.

---

## 🧩 Arquitetura do Sistema

A plataforma segue o modelo de **API central unificada** (Node.js + PostgreSQL), com frontends independentes para cada módulo.

### Estrutura:

```
/api                 → Backend central (Node.js / Express / PostgreSQL)
/admin               → Painel do dono (React Web)
/balcao              → PDV e gestão local (React Web)
/cozinha             → Tela de produção (React Web)
/entregador          → App nativo (React Native)
/cliente             → Aplicativo ou PWA (React Native ou Next.js)
/assets              → Imagens, ícones, logos e banners (S3 + CDN)
```

---

## ⚙️ Tecnologias Principais

| Camada | Tecnologias |
|--------|--------------|
| **Backend** | Node.js, Express, PostgreSQL, Prisma/Knex, Redis, Socket.IO |
| **Frontend Web** | React, TailwindCSS, Zustand/Redux, Axios |
| **Mobile** | React Native (Cliente e Entregador) |
| **Infraestrutura** | Docker, Nginx, AWS S3, CloudFront, PM2, CI/CD (GitHub Actions) |
| **Pagamentos** | MBWay, Stripe, Adyen |
| **Autenticação** | JWT + Refresh Tokens |
| **Rastreamento** | WebSocket + GPS nativo |
| **Uploads** | Serviço integrado de aparência (logos e banners) |

---

## 🎨 Personalização e Aparência

A plataforma possui um módulo dedicado para **personalização de aparência**, com upload de logo, banners, cores do tema e nome da loja.

📄 Documentação completa disponível em:  
[`Pitombo_Appearance_Docs.zip`](./Pitombo_Appearance_Docs.zip)

---

## 📊 Painel do Dono (Admin)

Funcionalidades principais:
- Histórico e relatórios de vendas.  
- Controle financeiro e fechamento de caixa.  
- Gerenciamento de produtos, categorias e promoções.  
- Gestão de entregadores, zonas de entrega e status de pedidos.  
- Avaliações de clientes e sistema de fidelidade.  
- Configurações de localização, horários e integrações.

---

## 🔧 Cozinha e Balcão

- **Balcão (PDV)** aceita pedidos de clientes e pode transferi-los para *Delivery*.  
- **Botão rápido** de abrir/fechar loja direto no painel.  
- Visualização do fluxo em tempo real: *novos pedidos*, *em preparo*, *prontos*, *entregues*.  
- Comentários personalizados dos clientes aparecem **em negrito e vermelho** para destacar observações (ex: “sem cebola”).  

---

## 📍 Entregas e Rastreamento

- Rastreamento **em tempo real via GPS** (app do entregador).  
- O cliente acompanha no mapa o trajeto da entrega.  
- Notificações automáticas:
  - Pedido aceito
  - Pedido saiu para entrega
  - Pedido entregue

---

## 💾 Banco de Dados (resumo de tabelas principais)

| Tabela | Descrição |
|---------|------------|
| `users` | Usuários (clientes, admins, entregadores) |
| `orders` | Pedidos e status |
| `order_items` | Itens de cada pedido |
| `products` | Produtos e adicionais |
| `categories` | Categorias de produtos |
| `payments` | Pagamentos e métodos |
| `store_assets` | Logos, banners e imagens |
| `appearance_versions` | Versões de aparência (rollback) |
| `delivery_zones` | Áreas de entrega |
| `settings` | Configurações gerais da loja |

---

## 🚀 Deploy e Ambiente

### 1. Desenvolvimento
```bash
git clone https://github.com/seuprojeto/delivery
cd api
npm install
npm run dev
```

### 2. Produção (exemplo com Docker + PM2)
```bash
docker compose up -d
pm2 start ecosystem.config.js
```

### 3. Variáveis (.env exemplo)
```
PORT=3000
DB_CONN=postgres://user:senha@host:5432/delivery
AWS_REGION=eu-west-1
AWS_ACCESS_KEY_ID=SUACHAVE
AWS_SECRET_ACCESS_KEY=SUASECRET
S3_BUCKET_NAME=delivery-assets
JWT_SECRET=secret_key
MAX_UPLOAD_MB=8
```

---

## 🗺️ Roadmap de Versões

| Fase | Descrição | Status |
|------|------------|--------|
| **MVP** | Pedidos, balcão, cozinha e entregas manuais | ✅ Concluído |
| **v1.0** | Rastreamento GPS e pagamentos automáticos | 🟢 Em desenvolvimento |
| **v2.0 Pro** | Multi-lojas, analytics, fidelidade e app nativo completo | 🔜 Planejado |

---

## 🔐 Segurança & Boas Práticas

- Todos os endpoints sensíveis usam autenticação JWT.  
- Uploads limitados por tamanho e tipo (validado no backend).  
- Logs e auditorias registram cada ação de usuários administrativos.  
- Configurações armazenadas em variáveis de ambiente.  
- Suporte a HTTPS obrigatório em produção.

---

## 🧭 Licenciamento

Distribuído sob a **Licença MIT**.  
Permite uso, modificação e distribuição livre, desde que mantido o crédito original.

---

## ✨ Conclusão

A **Plataforma de Delivery Completa** foi projetada para oferecer uma experiência fluida e moderna tanto para o restaurante quanto para o cliente final.  
Seu ecossistema modular permite expandir funcionalidades facilmente, mantendo uma base sólida e segura.

