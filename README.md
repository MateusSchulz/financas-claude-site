# financas.mschulz.dev

Site do projeto **Finanças no Claude**: explica como conectar seus bancos ao Claude pelo Open Finance, sem terminal, e traz o **gerador de token** usado no passo a passo.

- No ar: https://financas.mschulz.dev
- Molde do servidor (botão "Deploy with Vercel"): https://github.com/MateusSchulz/financas-claude-mcp

## O que tem aqui

| Arquivo | Para quê |
|---|---|
| `index.html` | A página inteira: como funciona, passo a passo, gerador de token e perguntas frequentes |
| `vercel.json` | Cabeçalhos de segurança: a página só se comunica com o próprio site |
| `llms.txt` | Resumo do projeto para assistentes de IA |
| `sitemap.xml`, `robots.txt` | Para os buscadores |
| `og.png` | Imagem de prévia ao compartilhar o link |
| `fonts/` | Fonte Geist (licença SIL OFL 1.1, em `fonts/OFL.txt`) |

## O gerador de token é seguro?

O token é criado no navegador com `crypto.getRandomValues` (48 bytes aleatórios, em base64url) e não é enviado para lugar nenhum. A política de segurança da página (`connect-src 'self'`) impede que ela envie dados para outros sites. O único envio é a contagem anônima de visitas da Vercel Web Analytics, no próprio domínio, que não inclui o token.

## Licença

MIT. Projeto independente, sem vínculo com a Anthropic, a Pluggy ou a Vercel.
