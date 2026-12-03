# MOVVA

Aplicativo web MOVVA — comunidade, descoberta de profissionais, agendamentos e mensagens.

## Publicar pelo GitHub Pages

1. Abra o repositório `MOVVA` no GitHub.
2. Toque em **Add file** → **Upload files**.
3. Envie `index.html` e `README.md` desta pasta.
4. Toque em **Commit changes** para salvar os arquivos na branch principal.
5. No repositório, abra **Settings** → **Pages**.
6. Em **Build and deployment**, selecione **Deploy from a branch**.
7. Escolha a branch `main` e a pasta `/ (root)`, depois toque em **Save**.

O GitHub Pages publicará o site em alguns instantes. O endereço costuma ser:
`https://ronaldomarttins12-collab.github.io/MOVVA/`

## Banco de dados

O front-end usa Supabase JS v2 e está configurado para o projeto MOVVA já criado. A chave incluída no HTML é uma chave publicável (`sb_publishable_`), destinada ao uso no navegador. Nunca coloque neste arquivo uma chave `service_role` ou qualquer segredo administrativo.

As tabelas e políticas RLS do banco devem permanecer configuradas no Supabase. Não execute scripts que apaguem ou recriem tabelas existentes.

## Observação

Este pacote contém o arquivo atual do aplicativo e instruções de publicação. Antes de divulgar o endereço ao público, faça um teste de cadastro, login, feed, agendamentos e mensagens com contas reais de teste.
