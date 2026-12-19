# SACRILÉGIO LITÚRGICO

Gerenciador de fichas de RPG com visual de terminal e acesso individual por conta.

## Arquivos
- `index.html`: estrutura do site.
- `style.css`: aparência e layout.
- `app.js`: autenticação e operações das fichas.
- `supabase-schema.sql`: tabela e políticas de segurança do banco.

## 1. Criar o banco e autenticação
1. Crie um projeto em https://supabase.com.
2. Abra **SQL Editor**, crie uma consulta e execute todo o conteúdo de `supabase-schema.sql`.
3. Em **Project Settings > API**, copie a **Project URL** e a chave **anon/public**.
4. Abra `app.js` e substitua:
   - `COLE_AQUI_A_URL_DO_PROJETO`
   - `COLE_AQUI_A_CHAVE_ANON_PUBLICA`
5. No Supabase, em **Authentication > URL Configuration**, adicione a URL do seu GitHub Pages em **Site URL** e em **Redirect URLs**. Exemplo: `https://SEU-USUARIO.github.io/SEU-REPOSITORIO/`.

> Importante: use somente a chave `anon`/`publishable` no navegador. Nunca coloque `service_role` ou segredo privado no GitHub.

## 2. Publicar no GitHub
1. Crie um repositório chamado `sacrilegio-liturgico`.
2. Envie `index.html`, `style.css`, `app.js` e `supabase-schema.sql` para a raiz do repositório. O README pode ser enviado também.
3. No GitHub, abra **Settings > Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`, depois salve.
6. Aguarde o GitHub gerar o endereço do site.

## 3. O que esta versão já faz
- Criar conta com e-mail e senha e fazer login.
- Cada usuário vê, edita e exclui somente as próprias fichas.
- Criar fichas com identificação, atributos, recursos, fadiga/resistência dos membros, pactos, poderes, ataques e equipamentos.
- Salvar os dados no Supabase, para acessar em outros dispositivos.

## Observações
- O cadastro pode exigir confirmação de e-mail, conforme a configuração do Supabase.
- A versão inicial deixa os campos de fadiga e resistência editáveis. Ela ainda não aplica automaticamente dano, penalidades, cálculo de valores máximos ou regras de combate.
- O banco usa Row Level Security (RLS) para separar os registros por usuário.
