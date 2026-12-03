# SEI LÁ 🎲

> Você não sabe o que procura. A gente também não.

Um site de experiências inesperadas: desafios, previsões absurdas, curiosidades, minijogos e mensagens secretas. Clique em **SEI LÁ, VAI!** e descubra.

## Desenvolver

Requer Node.js 18+.

```bash
npm install
npm run dev
npm run build
```

## Deploy no Cloudflare Pages

Conecte o GitHub `VNSANTS/Sei-la` no Cloudflare Pages e use:

| Configuração | Valor |
| --- | --- |
| Branch de produção | `main` |
| Framework | Vite |
| Comando de build | `npm run build` |
| Diretório de saída | `dist` |

Não exige banco de dados ou variáveis de ambiente.

## Estado

Versão inicial interativa. A cada push na branch `main`, o Cloudflare Pages tenta publicar automaticamente.
