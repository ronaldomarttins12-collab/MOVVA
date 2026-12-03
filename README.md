# MOVVA

Aplicação web MOVVA — sua dose diária de movimento.

## Publicação no GitHub Pages
1. Envie `index.html` para a raiz do repositório MOVVA, substituindo o arquivo anterior.
2. Confirme em **Commit changes**.
3. Aguarde a atualização do GitHub Pages e abra o endereço público do projeto.

## Recursos desta versão
- Login e cadastro com Supabase Auth.
- Perfil editável com foto, nome, biografia, cidade, bairro, telefone, WhatsApp e Instagram.
- Perfil profissional com especialidades, experiência, modalidades e valor por hora.
- Publicações e Stories com texto, fotos e vídeos.
- Feed, busca de profissionais, curtidas, salvos, conversas e agendamentos.

Os arquivos de mídia são enviados para o bucket público `movva-media` do Supabase, com limite de 50 MB por arquivo e políticas que restringem uploads à pasta do próprio usuário.
