# Maison Kiss

Quiz-presente em formato de loja: cada carta vale um produto, pago em beijos.

Página estática (HTML, CSS e JavaScript puro) em `public/index.html`, servida pelo Cloudflare Workers com Static Assets.

## Deploy

- Pelo GitHub: no painel da Cloudflare, Workers & Pages → Create → Import a repository → este repositório.
- Pelo terminal: `npx wrangler deploy`

Domínio: `quiz.alineteamo.space` (adicionar em Settings → Domains & Routes do Worker).
