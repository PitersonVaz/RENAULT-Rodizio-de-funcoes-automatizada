# PGV Soluções Tech — Gestão Inteligente de Rodízios

Aplicação pronta para publicar no **Netlify**. Os dados (locais, funções,
colaboradores, supervisores, rodízios, histórico) são salvos de verdade no
servidor via **Netlify Blobs** — não dependem do navegador de quem está
usando, e continuam lá mesmo depois de fechar tudo, trocar de aparelho ou
fazer um novo deploy.

## Estrutura da pasta

```
.
├── index.html                     ← a aplicação inteira (front-end)
├── netlify.toml                   ← configuração do site
├── package.json                   ← dependência da função (Netlify Blobs)
└── netlify/
    └── functions/
        └── db.mjs                 ← função serverless que grava/lê os dados
```

## Forma recomendada: via GitHub (mais simples de manter)

1. Crie um repositório novo no GitHub e suba esta pasta inteira para ele
   (pode ser pelo site do GitHub, "Add file → Upload files", arrastando
   todos os arquivos e pastas mantendo a estrutura acima).
2. Entre em [app.netlify.com](https://app.netlify.com) → **Add new site →
   Import an existing project** → escolha o GitHub → selecione o
   repositório.
3. Configurações de build:
   - **Build command:** deixe em branco
   - **Publish directory:** `.`
4. Clique em **Deploy site**. O Netlify instala a dependência
   `@netlify/blobs` sozinho e publica tudo, função incluída.
5. Pronto — acesse a URL que o Netlify gerar (algo como
   `nome-aleatorio.netlify.app`). Pode trocar o nome do site em
   **Site settings → Change site name**, e depois ligar um domínio
   próprio em **Domain management**, se quiser.

Toda vez que você atualizar os arquivos no GitHub, o Netlify republica
sozinho.

## Alternativa: via linha de comando (Netlify CLI)

Se preferir publicar direto do computador sem GitHub:

```bash
npm install -g netlify-cli
cd pgv-gestao-inteligente-rodizios     # esta pasta
npm install                             # instala @netlify/blobs localmente
netlify login
netlify init                            # ou: netlify link, se o site já existir
netlify deploy --prod
```

O comando `netlify deploy --prod` empacota o `index.html` e a função
`netlify/functions/db.mjs` e publica os dois juntos.

> Não dá para publicar isto por "arrastar e soltar" no Netlify Drop —
> esse método só aceita arquivos estáticos e não sobe funções serverless.
> Use GitHub ou o Netlify CLI, que cuidam da função automaticamente.

## Como o salvamento funciona

- A página chama `/api/db` (que o Netlify redireciona para a função
  `netlify/functions/db.mjs`) para carregar e salvar os dados.
- A função usa **Netlify Blobs**, um armazenamento chave-valor do próprio
  Netlify — não precisa criar conta em nenhum banco de dados externo.
- Se por algum motivo a função não responder (por exemplo, se alguém abrir
  o `index.html` direto do computador, sem estar hospedado), a aplicação
  cai automaticamente para `localStorage` do navegador, avisando isso na
  barra lateral ("⚠ Modo local"). Assim que voltar a rodar hospedado, ela
  volta a salvar no servidor normalmente.

## Login

- **Master:** `498600` (fixo, sempre funciona)
- **Operacional:** configurada pelo Master em *Configurações → Segurança e
  Senhas* dentro do próprio aplicativo, depois do primeiro acesso.

## Observação sobre múltiplos usuários

Como os dados agora ficam no servidor (Netlify Blobs) e não mais presos a
uma conta específica, **qualquer pessoa que acessar a URL publicada e
souber uma das senhas consegue ver e editar os mesmos dados** — é assim
que várias pessoas no chão de fábrica conseguem usar o mesmo rodízio ao
mesmo tempo, de aparelhos diferentes. Se no futuro for necessário separar
por empresa/unidade/cliente, dá para evoluir a função `db.mjs` para
guardar um blob por empresa (por exemplo, usando um código de empresa na
URL), mas isso é uma etapa a mais — a versão atual é de uma instância só,
compartilhada por todos que acessam o link.
