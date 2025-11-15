# Zaplucro — Site estático

Este é um clone leve para uso como landing page. Troque conteúdos e imagens conforme necessário.

Principais mudanças feitas:
- Nome trocado para `Zaplucro`.
- Esquema de cores: roxo (#6B21A8) e branco.
- Em locais onde havia vídeo/imagem, coloquei placeholders quadrados (`.media-square`) para você substituir depois.

Como testar localmente (PowerShell):

```powershell
# Usando Python (se tiver):
python -m http.server 3000
# Abra no navegador: http://localhost:3000
```

Como publicar na Vercel (opções):

1) Pela interface do Vercel
- Faça um repositório (GitHub/GitLab/Bitbucket) com estes arquivos.
- No Vercel, clique em "Import Project" e conecte o repositório. Escolha framework "Other" (ou Static) — não é necessário build.

2) Usando Vercel CLI

```powershell
npm i -g vercel
vercel login
vercel   # siga as instruções para deploy
```

Observações e próximos passos sugeridos:
- Substituir os placeholders `.media-square` por vídeos/imagens reais. Recomendado usar imagens otimizadas para web.
- Ajustar textos, SEO e links.
- Se quiser, eu posso: adicionar favicon, otimizar para SEO, gerar múltiplas variantes (PT/EN) ou preparar formulário real (API) para captura de leads.
