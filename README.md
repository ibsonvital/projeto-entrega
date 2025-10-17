# Projeto HTML5 — Entrega pronta

Estrutura criada em `/mnt/data/projeto-html5-entrega` com as páginas:
- index.html
- projetos.html
- cadastro.html
- assets/css/styles.css
- assets/js/scripts.js
- assets/images/* (placeholders em SVG)

## Imagens (substitua por fotos reais da Internet)
Sugestões de bancos de imagens gratuitos (Unsplash). Faça download das imagens e substitua em `assets/images/`:
- Página inicial (hero): https://unsplash.com/s/photos/volunteer  (escolha uma foto adequada)
- Projeto Educação: https://unsplash.com/s/photos/children-in-class
- Projeto Alimentação: https://unsplash.com/s/photos/food-donation

OBS: Unsplash permite uso gratuito, mas verifique a licença se for uso comercial. Você também pode usar Pixabay ou Pexels.

## Como publicar no GitHub (respositório público)
1. Crie um repositório em github.com (nome sugerido: `projeto-html5-entrega`) e deixe-o **PÚBLICO**.
2. No seu terminal, dentro da pasta do projeto (`/mnt/data/projeto-html5-entrega`), execute:
```bash
git init
git add .
git commit -m "Primeira entrega — HTML5 semântico, formulários e multimídia"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/projeto-html5-entrega.git
git push -u origin main
```
3. Para publicar com GitHub Pages (opcional): Settings → Pages → branch `main` → folder `/` → Save. Depois de alguns minutos seu site estará no endereço `https://SEU_USUARIO.github.io/projeto-html5-entrega/`.

## Validação W3C
Valide os HTMLs no https://validator.w3.org/ antes de enviar para avaliação.

## Observações finais
- As máscaras de CPF/telefone/CEP são client-side em `assets/js/scripts.js`.
- Substitua os arquivos SVG em `assets/images/` por imagens reais baixadas e otimizadas (WebP/AVIF) antes de subir para o GitHub, se desejar reduzir o tamanho.

---
Gerado automaticamente para você. Extra: incluí placeholders SVG para que o projeto abra localmente sem dependências externas.
