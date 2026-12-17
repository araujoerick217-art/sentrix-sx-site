# Sentrix | SX — Site oficial (GitHub Pages)

Esta versão foi preparada para hospedagem estática no GitHub Pages. O CSS e o JavaScript foram incorporados ao `index.html`, removendo a dependência dos templates do Google Apps Script.

## Publicar
1. Crie um repositório chamado `sentrix-sx-site` no GitHub.
2. Envie `index.html` e `.nojekyll` para a raiz (`/`) do repositório.
3. Abra **Settings > Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
6. Quando a publicação terminar, abra **Visit site**.

O endereço costuma ser `https://SEU-USUARIO.github.io/sentrix-sx-site/`.

## Observações
- Esta é uma página estática. O preview do painel/containers é demonstrativo, como já informado na versão Apps Script.
- O site não contém o token do bot nem o banco de dados.
- O botão de instalação direciona para o OAuth do Discord configurado no site.
- Para atualizar o site, substitua o `index.html` no repositório e faça commit.
