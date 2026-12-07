# Hospital Escola — app mobile (PWA + Android/iOS nativo)

## 1. Instalar como app (grátis, ~10 min)
PWA precisa de **HTTPS**. Suba esta pasta em Netlify, Vercel, Cloudflare Pages ou GitHub Pages (arraste a pasta).
- **Android (Chrome):** abrir o link → menu ⋮ → *Instalar app*.
- **iPhone (Safari):** abrir o link → Compartilhar → *Adicionar à Tela de Início*.
Funciona offline depois da primeira abertura.

## 2. Publicar nas lojas (Capacitor)
Requer Node.js. Na pasta do projeto:
```
npm init -y && npm i @capacitor/core @capacitor/cli @capacitor/android @capacitor/ios
npx cap init "Hospital Escola" com.seudominio.hospitalescola --web-dir=.
npx cap add android && npx cap add ios
npx cap sync
npx cap open android   # Android Studio -> gerar AAB -> Google Play
npx cap open ios       # Xcode (precisa de Mac) -> App Store
```
Custos: Google Play (taxa única, ~US$25) e Apple Developer (~US$99/ano).

## Atenção
- Os dados ficam **no aparelho**. Exporte backup em Perfil. Para login e sincronização entre celular e PC é preciso backend.
- No Safari comum o iOS pode apagar dados de sites pouco usados; instalado na Tela de Início é mais seguro, mas o backup continua necessário.

## 3. Login com nuvem (Supabase) — opcional
Sem isto o app usa contas **locais** (senha protegida por PBKDF2, mas sem criptografar os dados e sem sincronizar).
1. Crie um projeto grátis em supabase.com. Em *SQL Editor*, rode:
```sql
create table user_state(user_id uuid primary key references auth.users on delete cascade, data jsonb not null, updated_at timestamptz not null default now());
alter table user_state enable row level security;
create policy "own row" on user_state for all using (auth.uid()=user_id) with check (auth.uid()=user_id);
```
2. Em *Settings → API* copie a **Project URL** e a chave **anon public** (nunca a service_role).
3. Na tela de login: *Modo nuvem* → cole os dois valores → Salvar. Crie a conta (confirmação por e-mail vem ligada por padrão).

## 4. Lembretes
- **Agenda (.ics):** Perfil → Lembretes → baixar. É o canal mais confiável: a agenda dispara o alerta com o app fechado.
- **Notificações do app:** disparam com o app aberto ou instalado. Alerta com app 100% fechado sem agenda exige servidor de push (Web Push/FCM/APNs), que não está incluso.
