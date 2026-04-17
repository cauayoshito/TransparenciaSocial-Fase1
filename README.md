# phi-management

## Fluxo de onboarding (Fase 2)

O fluxo foi **invertido** na Fase 2. Organizações não se cadastram mais livremente — elas só entram na plataforma a partir de um convite enviado por um financiador.

### Fluxo atual

```
1. Financiador acessa /signup/financiador e cria sua conta (aberto).
   Criado: auth user + profile + investors + investor_memberships (MASTER).

2. Financiador acessa /dashboard/organizations e convida uma organização
   pelo e-mail e nome sugerido.
   Criado: organization_investor_links (status=PENDING, token gerado automaticamente,
   validade 30 dias, is_legacy=false).

3. Financiador copia o link de aceite exibido na tela e envia ao responsável
   da organização (WhatsApp, e-mail manual, etc.).
   Formato: /accept-financier-invite?token=<uuid>

4. Responsável da organização acessa o link e preenche nome, e-mail e senha.
   Criado atomicamente via service role (sem sessão):
     - auth user (email_confirm=true, sem e-mail de verificação)
     - profiles
     - organizations
     - organization_memberships (ORG_ADMIN)
     - organization_investor_links atualizado: status=ACTIVE, organization_id preenchido

5. Organização faz login e cria projetos em /dashboard/projects/new.
   Obrigatório: pelo menos um organization_investor_links ACTIVE.
   O projeto é criado via RPC phi_create_project(p_investor_id=...) — sem linked_entity_id.
```

### Dados legados (backfill)

As 18 organizações existentes antes da Fase 2 receberam vínculos `ACTIVE` com o
investidor de sistema `00000000-feed-4000-beef-000000000001` ("Sistema — Vínculo Legado",
`is_legacy=true`). Isso garante que os 62 projetos existentes e o fluxo de criação
de novos projetos continuem funcionando sem alteração.

### O que mudou em relação à Fase 1

| Aspecto | Fase 1 | Fase 2 |
|---|---|---|
| Signup de organização | Aberto em `/signup` | Bloqueado — só por token de convite |
| Quem inicia o vínculo | Organização convidava entidade | Financiador convida organização |
| Tabela de convites | `institutional_entity_invites` | `organization_investor_links` (reaproveitada) |
| Campo do projeto | `linked_entity_id` (institutional_entity) | `investor_id` direto via `phi_create_project` |
| Criação de conta org | `supabase.auth.signUp` (normal) | `admin.auth.admin.createUser` (service role, sem verificação de e-mail) |

### Novas rotas

| Rota | Tipo | Descrição |
|---|---|---|
| `/signup` | público | Tela de seleção: financiador ou organização |
| `/signup/financiador` | público | Cadastro aberto de financiador |
| `/signup/organizacao` | público | Bloqueio informativo; redireciona se `?token=` presente |
| `/accept-financier-invite` | público | Aceite de convite — cria conta + org + ativa vínculo |

### Novos arquivos

```
lib/supabase/admin.ts                          — client service role (RLS bypass)
services/financier-invites.service.ts          — CRUD de convites em organization_investor_links
services/financier-organization-links.service.ts — leitura de vínculos ACTIVE para projetos
app/actions/financier-invites.actions.ts       — actions: convidar, revogar, reenviar, aceitar
app/signup/page.tsx                            — seleção de perfil
app/signup/financiador/page.tsx                — formulário de signup do financiador
app/signup/organizacao/page.tsx                — bloqueio / redirect com token
app/accept-financier-invite/page.tsx           — formulário de aceite do convite
```

### Arquivos editados

```
app/actions/auth.actions.ts                    — adicionado signUpFinanciadorAction
app/dashboard/organizations/page.tsx           — view INVESTOR mostra convites + ações
app/dashboard/projects/new/page.tsx            — usa organization_investor_links em vez de institutional_entities
app/dashboard/projects/new/NewProjectForm.tsx  — prop financierLinks em vez de entities
.env.local                                     — adicionado SUPABASE_SERVICE_ROLE_KEY e NEXT_PUBLIC_APP_URL
```

### Variáveis de ambiente necessárias

```env
NEXT_PUBLIC_SUPABASE_URL=https://<project>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon key>
SUPABASE_SERVICE_ROLE_KEY=<service role key>   # Settings -> API -> service_role (secret)
NEXT_PUBLIC_APP_URL=http://localhost:3000       # usado para montar o link de aceite
```

`SUPABASE_SERVICE_ROLE_KEY` é usado exclusivamente em server actions e nunca exposto
ao cliente. Sem ele, signup de financiador e aceite de convite falham em runtime.

---

## Supabase Setup

### 1) Credenciais do projeto correto

No Supabase Dashboard, acesse **Settings -> API** e copie:

- `Project URL` -> usar em `NEXT_PUBLIC_SUPABASE_URL`
- `Project API keys -> anon public` -> usar em `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `Project API keys -> service_role` -> usar em `SUPABASE_SERVICE_ROLE_KEY`

Se o host nao contiver `nbgbqgujjjylbjhzafs`, o app em `development` vai mostrar aviso no console e na tela de `/login`.

## Supabase Auth URL Configuration

No painel do Supabase, em **Auth -> URL Configuration**, configure:

Para ambiente local:

- `Site URL`: `http://localhost:3000`
- `Redirect URLs`: `http://localhost:3000` e `http://localhost:3000/*`

Para ambiente Vercel (producao):

- `Site URL`: `https://SEU_APP.vercel.app`
- `Redirect URLs`: `https://SEU_APP.vercel.app` e `https://SEU_APP.vercel.app/*`

Sem isso, fluxos de autenticacao em desenvolvimento podem redirecionar para URLs incorretas.
