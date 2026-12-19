# Black White Car Wash — online, com login e banco compartilhado

Arquitetura: **site estático** (este `index.html`) + **Supabase** (login, banco Postgres, tempo real).
Os dados ficam no banco, protegidos por RLS (regras por linha). O navegador nunca tem acesso total.

## 1. Banco + login (Supabase, plano grátis)
1. Crie conta em supabase.com → **New project** (anote a senha do banco; guarde só no gerenciador de senhas).
2. **SQL Editor → New query** → cole todo `supabase/schema.sql` → **Run**.
3. **Authentication → Sign In / Providers → Email**: deixe e-mail+senha ligado e **desligue "Allow new users to sign up"** (só você cria contas).
   Defina senha mínima de 12 caracteres e ligue "Confirm email".
4. **Authentication → Attack Protection**: ligue CAPTCHA (Turnstile/hCaptcha) se quiser blindar o login.
5. **Authentication → Users → Add user**: crie você e a equipe (e-mail + senha).
6. Torne-se admin (SQL Editor):
   ```sql
   update public.perfis set role = 'admin'
   where id = (select id from auth.users where email = 'SEU_EMAIL');
   ```
   Admin: edita preços, exclui registros, gerencia equipe. Funcionário: opera ordens, clientes, veículos, estoque.
7. **Project Settings → API**: copie *Project URL* e a chave *anon/publishable* e cole no topo do `<script>` em `index.html`
   (`SUPABASE_URL` e `SUPABASE_ANON_KEY`). Essa chave é pública por desenho; **jamais** cole `service_role` ou a senha do banco.

Desativar um funcionário: `update public.perfis set ativo = false where id = '...';` (perde acesso na hora).

## 2. Git seguro
```bash
git init && git add . && git commit -m "Primeira versão"
```
No GitHub: crie repositório **privado**, depois:
- Ative **2FA** na conta (Settings → Password and authentication).
- Settings → Branches → proteger `main` (exigir pull request).
- Settings → Code security → ligar **Secret scanning** e **Push protection**, e **Dependabot alerts**.
- O workflow `.github/workflows/seguranca.yml` roda o gitleaks a cada push.
- Se algum segredo vazar: **troque a chave** no Supabase (apagar do Git não basta).

## 3. Colocar no ar (HTTPS + cabeçalhos de segurança)
Use **Cloudflare Pages** ou **Netlify** (grátis): conectar ao repositório do GitHub, sem comando de build, pasta raiz `/`.
O arquivo `_headers` aplica CSP, HSTS, anti-clickjacking etc. automaticamente.
(GitHub Pages não aplica `_headers`; prefira um dos dois acima.)

Depois de publicar: Supabase → **Authentication → URL Configuration** → coloque a URL do site em *Site URL*.
Teste em securityheaders.com.

## 4. O que está protegido
| Camada | Proteção |
|---|---|
| Acesso | Login obrigatório, sem cadastro público, mensagem de erro genérica, trava após 5 erros, logout após 30 min parado |
| Banco | RLS em todas as tabelas; `anon` sem nenhum acesso; permissão por coluna (ninguém edita cashback/lavagens direto) |
| Regras | Fidelidade, cashback e valores calculados no servidor (`criar_ordem`), atômico — sem fraude pelo navegador |
| Papéis | Admin x funcionário aplicados no banco, não só na tela |
| Web | Todo texto do banco é escapado (anti-XSS), CSP, HSTS, HTTPS, sem iframe |
| Código | `.gitignore` de segredos, gitleaks, secret scanning |

## 5. Rotina recomendada
- Backup: Supabase → Database → Backups (planos pagos têm diário; no grátis, exporte com `pg_dump` ou pelo painel, semanalmente).
- Revise usuários ativos todo mês.
- Mantenha a versão fixa do `supabase-js` no `index.html` e atualize de vez em quando.
