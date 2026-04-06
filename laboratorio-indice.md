# Laboratório — Índice de Projetos
> Atualizado em 01/04/2026

---

## Projetos Ativos

| # | Projeto | Status Doc | Próximo Passo | Conceito |
|---|---|---|---|---|
| 1 | SeVira | — | Produto principal, doc separada | Marketplace de serviços por geolocalização. Conecta clientes a prestadores locais via assinatura mensal. Produto principal com ambição de escala real. |
| 2 | RendOri | — | Ajustar dados históricos 2000–2025, deploy | Calculadora de investimento retroativo. Simula quanto rendia aplicar em CDI, IPCA e poupança em qualquer ano desde 2000. Educacional, sem banco. |
| 3 | EduForja | ✅ Rascunho v0.2 | Revisão + definir nome final | Plataforma de cursos vendida por R$2.000 com implantação inclusa. Repo privado do Marcell, deploy na infra do cliente. Primeiro case: curso de HEMA. |
| 4 | VotaVerdade | ✅ Rascunho v0.1 | Revisar + curar 10 projetos de lei iniciais | App cívico que revela como seus deputados votaram — mas só depois que você votou. Quebra o viés ideológico com dado oficial do Congresso. |
| 5 | PolitiCompass | ✅ Rascunho v0.1 | Escrever as 50 perguntas | Quiz de 50 perguntas que classifica o usuário em dois eixos políticos. Gera título de perfil e relaciona com pensadores clássicos. Altamente compartilhável. |
| 6 | NomeApp | ✅ Rascunho v0.1 | Investigar API do INPI | Verifica disponibilidade de nome de produto em domínio, redes sociais e INPI em uma só tela. Elimina 5 abas abertas no processo. |
| 7 | HoraVale | — | Ideia aprovada, doc pendente | Calculadora de valor/hora real para freelancer. Considera impostos, férias, INSS e tempo ocioso. Revela quanto você realmente precisa cobrar. App standalone com identidade visual SeVira, dados em localStorage. |
| 8 | ClienteScore | — | Ideia aprovada, doc pendente | CRM minimalista para freelancer com histórico de interações, valor pago por projeto e score de relacionamento. Sem o peso de ferramenta corporativa. App standalone com identidade visual SeVira, dados em localStorage. |
| 9 | ScopeGuard | — | Ideia aprovada, doc pendente | Registra cada mudança de escopo pedida pelo cliente com data e descrição. Protege o freelancer de scope creep e serve como evidência em disputas. App standalone com identidade visual SeVira, dados em localStorage. |
| 10 | ContaLuz | ✅ Protótipo React | Pronto pra deploy — ajustar preço kWh padrão regional | Simulador de consumo elétrico residencial. Cadastra aparelhos, define horas de uso e calcula custo mensal por item com ranking dos vilões da conta. |
| 11 | GestorConfederacao | ✅ Protótipo React | Pendente | Plataforma de gestão para confederações esportivas. Gerencia a hierarquia completa: federações filiadas, clubes, instrutores e atletas. Emite carteirinhas digitais, controla graduações e organiza campeonatos com chaveamento automático e ranking por categoria. |

---

## Detalhes por Projeto

### 1. SeVira
**Tipo:** Marketplace de serviços por geolocalização (produto principal)
**Stack:** Next.js 14, TypeScript, Prisma, PostgreSQL, Supabase, Vercel
**Modelo:** Assinatura mensal dos prestadores (R$9,90/mês)
**Status:** Beta — foco em aquisição de prestadores
**Doc:** Repositório próprio (separado do laboratório)

---

### 2. RendOri
**Tipo:** Calculadora de investimento retroativo (educacional)
**Stack:** Next.js 14, TypeScript, BrasilAPI
**Modelo:** Gratuito / portfólio
**Status:** Rodando local — ajuste pendente antes do deploy
**Pendências:**
- Expandir dados históricos de 2025 para 2000–2024 (CDI, SELIC, IPCA, Poupança, IGPM)
- Adicionar seletor de ano no UI
- Lógica: ano atual → BrasilAPI, anos anteriores → hardcoded
- Deploy na nova conta Vercel (laboratório)
**Doc:** Não gerada ainda

---

### 3. EduForja
**Tipo:** Plataforma de cursos online — produto vendável
**Stack:** Next.js 14, TypeScript, Supabase, Vercel
**Modelo:** R$2.000 por cliente (venda única com implantação)
**Status:** Arquitetura definida — build não iniciado
**Diferenciais:**
- Repo privado do Marcell, deploy na conta Vercel do cliente
- Updates futuros gratuitos, preço sobe pra próximos compradores
- Primeiro case: curso de HEMA do próprio Marcell
**Doc:** `eduforja-arquitetura.md` ✅

---

### 4. VotaVerdade
**Tipo:** App de engajamento cívico — votação em projetos de lei
**Stack:** Next.js 14, TypeScript, Supabase, Claude API, API Câmara/Senado
**Modelo:** Gratuito / impacto / viral
**Status:** Arquitetura definida — build não iniciado
**Diferenciais:**
- Usuário vota no mérito antes de ver posição dos parlamentares
- Revelação emocional pós-voto
- 10 cards curados no lançamento, +1 por semana
**Doc:** `votaverdade-arquitetura.md` ✅

---

### 5. PolitiCompass
**Tipo:** Quiz de classificação política em dois eixos
**Stack:** Next.js 14, TypeScript (100% client-side, sem banco no MVP)
**Modelo:** Gratuito / viral / portfólio
**Status:** Conceito definido — build não iniciado
**Diferenciais:**
- Eixo econômico + eixo social = quadrante único
- Título do perfil + pensador clássico relacionado
- Resultado visual e compartilhável
- Trabalho real: escrever e calibrar as 50 perguntas
**Doc:** `politicompass-rascunho.md` ✅

---

### 6. NomeApp
**Tipo:** Verificador de disponibilidade de nome para produtos e marcas
**Stack:** Next.js 14, TypeScript, Vercel Functions
**Modelo:** Gratuito / portfólio técnico
**Status:** Conceito definido — investigação técnica pendente
**Verificações planejadas:**
- Domínio `.com` e `.com.br`
- Redes sociais (instável)
- INPI — ⚠️ confirmar se tem API pública
**Doc:** `nomeapp-rascunho.md` ✅

---

### 7. HoraVale
**Tipo:** Calculadora de valor/hora real para freelancer
**Stack:** Next.js 14, TypeScript (client-side, sem banco)
**Modelo:** Gratuito / portfólio
**Status:** Ideia aprovada — doc não gerada
**Conceito:** Considera impostos, férias, INSS, tempo ocioso e custos fixos para revelar o valor/hora real que o freelancer deveria cobrar.

---

### 8. ClienteScore
**Tipo:** CRM minimalista para freelancer
**Stack:** Next.js 14, TypeScript, Supabase
**Modelo:** Gratuito / portfólio
**Status:** Ideia aprovada — doc não gerada
**Conceito:** Histórico de interações com clientes, valor pago por projeto e score de relacionamento. Foco em simplicidade — sem o peso de um CRM corporativo.

---

### 9. ScopeGuard
**Tipo:** Gerenciador de escopo de projeto com changelog
**Stack:** Next.js 14, TypeScript, Supabase
**Modelo:** Gratuito / portfólio
**Status:** Ideia aprovada — doc não gerada
**Conceito:** Registra cada mudança de escopo pedida pelo cliente com data e descrição. Protege o freelancer de scope creep e serve como evidência em disputas.

---

### 10. GestorConfederação
**Tipo:** Plataforma de gestão para confederações esportivas
**Stack:** Next.js 14, TypeScript, Supabase
**Modelo:** Gratuito / portfólio / base para produto futuro
**Status:** Conceito em definição — doc não gerada

**Conceito:**
Confederações esportivas operam com uma estrutura hierárquica complexa — e quase sempre gerenciam tudo via planilha ou papel. O GestorConfederação resolve isso com uma plataforma centralizada que reflete a realidade de como uma confederação funciona de verdade.

**Hierarquia gerenciada:**
- Confederação (topo) → Federações estaduais filiadas → Clubes/Academias → Instrutores → Atletas

**Funcionalidades core:**
- Cadastro e filiação de clubes e federações com status ativo/inativo
- Perfil de atleta com histórico de graduações, faixas e títulos conquistados
- Emissão de carteirinha digital com QR Code validável
- Gestão de instrutores com nível/grau e vínculo com clube
- Calendário de campeonatos com inscrições e chaveamento automático por categoria/peso/faixa
- Ranking geral e por categoria, atualizado após cada evento
- Painel administrativo por nível de acesso (confederação, federação, clube)

**Diferencial:** A maioria das ferramentas existentes é genérica demais ou cara demais para confederações pequenas e médias. Esse sistema entende a lógica esportiva — hierarquia, graduação, chaveamento — em vez de ser um CRUD genérico.

## Ranking de Complexidade

Do mais simples ao mais complexo — considera: número de entidades, integrações externas, lógica de negócio, superfície de autenticação e ambição de escala.

| # | Projeto | Complexidade | Por quê |
|---|---|---|---|
| 1 | RendOri | ⬜ Mínima | Calculadora pura. Dados históricos hardcoded + uma chamada à BrasilAPI. Sem banco, sem auth. |
| 2 | HoraVale | ⬜ Mínima | Calculadora com fórmulas financeiras. Tudo client-side, dados em localStorage. |
| 3 | ContaLuz | ⬜ Mínima | Simulador de consumo. Protótipo React já pronto. CRUD local sem persistência real. |
| 4 | PolitiCompass | 🟦 Baixa | 100% client-side no MVP. Trabalho real está no conteúdo: escrever e calibrar 50 perguntas, não no código. |
| 5 | ScopeGuard | 🟦 Baixa | CRUD de uma entidade só (mudanças de escopo). Supabase simples, sem lógica de negócio complexa. |
| 6 | NomeApp | 🟨 Média | Lógica simples, mas a dificuldade está nas integrações: APIs de domínio, redes sociais (instáveis) e INPI (incerta). |
| 7 | ClienteScore | 🟨 Média | CRM com scoring. Múltiplas entidades relacionadas (cliente, projeto, interação) e algoritmo de pontuação. |
| 8 | GestorConfederação | 🟧 Alta | Hierarquia de entidades em cascata, controle de acesso por nível, lógica de chaveamento de campeonatos e ranking dinâmico. |
| 9 | VotaVerdade | 🟧 Alta | Integração com API da Câmara/Senado + Claude API + curadoria editorial + fluxo de UX emocional (votar antes de ver). Muitas dependências externas. |
| 10 | EduForja | 🟧 Alta | Plataforma multi-tenant: cada cliente tem seu repo privado e deploy próprio. Auth, gestão de conteúdo, modelo de venda com implantação. |
| 11 | SeVira | 🟥 Máxima | Marketplace real com geolocalização, assinaturas, pagamentos, matching prestador/cliente e ambição de escala. Produto principal — complexidade em todas as dimensões. |

---

## Infraestrutura do Laboratório

| Serviço | Conta | Observação |
|---|---|---|
| GitHub | Conta laboratório (separada do SeVira) | Repos dos 5 projetos |
| Vercel | Conta laboratório | Deploy de todos exceto SeVira |
| Supabase | Conta laboratório | VotaVerdade + EduForja demo |

---

## Documentos Gerados

| Arquivo | Projeto | Versão |
|---|---|---|
| `votaverdade-arquitetura.md` | VotaVerdade | v0.1 |
| `eduforja-arquitetura.md` | EduForja | v0.2 |
| `politicompass-rascunho.md` | PolitiCompass | v0.1 |
| `nomeapp-rascunho.md` | NomeApp | v0.1 |

---

*Índice atualizado conforme novos projetos e docs são aprovados*
