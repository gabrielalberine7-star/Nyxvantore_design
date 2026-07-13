# NyxVantore_Designs

Portfólio profissional em Next.js para a marca **NyxVantore_Designs**.

## Stack

- Next.js com App Router
- TypeScript
- Tailwind CSS
- Supabase Auth
- Supabase Database
- Supabase Storage
- Deploy compatível com Vercel

## 1. Instalar

```bash
npm install
```

## 2. Rodar localmente

```bash
npm run dev
```

Abra `http://localhost:3000`.

## 3. Configurar variáveis de ambiente

Crie `.env.local` a partir de `.env.example`:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
NEXT_PUBLIC_ADMIN_EMAIL=
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_INSTAGRAM_URL=https://instagram.com/nyxvantore_designs
NEXT_PUBLIC_WHATSAPP_URL=https://wa.me/5500000000000
NEXT_PUBLIC_CONTACT_EMAIL=contato@nyxvantore.design
```

Use somente a anon public key no front-end. Nunca exponha a service role key.

## 4. Criar o projeto no Supabase

1. Crie um projeto em `https://supabase.com`.
2. Copie a Project URL para `NEXT_PUBLIC_SUPABASE_URL`.
3. Copie a anon public key para `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
4. Em **Authentication > URL Configuration**, configure:
   - Site URL local: `http://localhost:3000`
   - Site URL de produção: sua URL da Vercel
   - Redirect URLs: `http://localhost:3000/**` e `https://seu-dominio.vercel.app/**`

## 5. Rodar o schema SQL

No Supabase, abra **SQL Editor** e execute todo o arquivo:

```text
supabase/schema.sql
```

Depois defina o email admin no banco com o mesmo valor usado em `NEXT_PUBLIC_ADMIN_EMAIL`:

```sql
alter database postgres set app.admin_email = 'seu-email@dominio.com';
```

Se estiver testando logo em seguida, reinicie a sessão do SQL Editor ou aguarde o pool aplicar a configuração.

## 6. Bucket `projects`

O `schema.sql` cria/atualiza o bucket `projects` como público, com:

- limite de 5MB por arquivo;
- MIME types PNG, JPG/JPEG e WEBP;
- leitura pública;
- escrita, atualização e exclusão apenas para admin via RLS.

Se criar manualmente, mantenha o nome `projects`.

## 7. Definir admin

O dashboard libera acesso quando o email logado é igual a `NEXT_PUBLIC_ADMIN_EMAIL`.

A segurança real é aplicada no Supabase por RLS usando o mesmo email configurado em:

```sql
alter database postgres set app.admin_email = 'seu-email@dominio.com';
```

## 8. CRUD e upload de projetos

1. Entre com a conta admin.
2. Acesse `/dashboard/projects`.
3. Clique em **Novo projeto**.
4. Preencha título, slug, descrições, categoria, tags, ano e tipo.
5. Envie imagem principal e imagens de galeria ou informe URLs públicas.
6. Marque **Publicado** e, se quiser, **Destaque**.

O upload vai direto do navegador para Supabase Storage e salva as URLs públicas na tabela `projects`.

## 9. Newsletter

O formulário salva na tabela `newsletter_subscribers`:

- nome;
- email normalizado;
- `user_id`, quando o visitante está logado.

A tabela impede email duplicado e mostra as mensagens:

- “Você já está inscrito.”
- “Inscrição realizada com sucesso.”
- “Erro ao assinar. Tente novamente.”

## 10. Favoritos

Usuários logados podem salvar projetos publicados.

Os favoritos ficam em `project_favorites`, com restrição única por usuário e projeto para impedir duplicidade. A página `/profile` lista os projetos salvos.

## 11. Filtros do portfólio

A página `/projects` permite:

- busca por nome e descrição;
- busca por tags;
- filtro por categoria;
- ordenação por mais recentes;
- favoritos para usuários logados.

Quando o Supabase está configurado, o portfólio usa dados reais do banco. Os seeds locais em `lib/projects.ts` servem apenas para preview sem Supabase.

## 12. Publicar na Vercel

1. Envie o projeto para um repositório Git.
2. Importe o repositório na Vercel.
3. Configure todas as variáveis de ambiente na Vercel para Production, Preview e Development.
4. Use os comandos padrão:

```bash
npm install
npm run build
```

5. Configure `NEXT_PUBLIC_SITE_URL` com a URL final.
6. Adicione a URL final em Supabase Auth Redirect URLs.
7. Faça um teste de login admin, criação de projeto, upload, newsletter e favoritos após o deploy.

## 13. Alterar textos, links, cores e imagens

- Textos principais: `app/page.tsx`, `app/about/page.tsx`, `app/contact/page.tsx`
- Links: `NEXT_PUBLIC_INSTAGRAM_URL`, `NEXT_PUBLIC_WHATSAPP_URL`, `NEXT_PUBLIC_CONTACT_EMAIL`
- Cores, textura, animações e responsividade: `app/globals.css` e `tailwind.config.ts`
- Categorias iniciais: `lib/projects.ts`
- Projetos reais: tabela `projects` no Supabase

## 14. Adicionar categorias

Edite `projectCategories` em `lib/projects.ts` e use a mesma categoria nos projetos cadastrados.

## Scripts

```bash
npm run dev
npm run typecheck
npm run build
npm run start
```

## Checklist de produção

- `npm run typecheck` sem erros.
- `npm run build` sem erros.
- `.env.local` configurado localmente.
- Variáveis configuradas na Vercel.
- `schema.sql` executado no Supabase.
- `app.admin_email` definido no banco.
- Bucket `projects` criado e público.
- Supabase Auth Redirect URLs configuradas.
- Conta admin criada com o email correto.
- CRUD, upload, newsletter e favoritos testados após o deploy.
# Nyxvantore_design
