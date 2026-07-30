# TAKE1 — Gerador de roteiro de vídeo para e-commerce

Site estático (2 arquivos HTML, sem build, sem servidor). Funciona em qualquer
hospedagem gratuita de arquivos estáticos.

## Como hospedar de graça

### Opção 1 — Netlify (mais fácil, arrastar e soltar)
1. Acesse https://app.netlify.com/drop
2. Arraste a pasta inteira (`index.html`, `app.html`) para a página
3. Pronto — você recebe um link tipo `seu-projeto.netlify.app`

### Opção 2 — Vercel
1. Crie conta em https://vercel.com
2. `npm i -g vercel` (ou use a interface web e faça upload da pasta)
3. Dentro da pasta do projeto: `vercel --prod`

### Opção 3 — GitHub Pages
1. Crie um repositório no GitHub e suba estes arquivos
2. Vá em Settings → Pages → escolha a branch `main` e a pasta raiz
3. Seu site fica em `https://seu-usuario.github.io/nome-do-repo`

### Opção 4 — Cloudflare Pages
1. Conecte seu repositório do GitHub em https://pages.cloudflare.com
2. Deploy automático a cada alteração

Qualquer uma dessas opções é 100% gratuita para esse projeto (é só HTML/CSS/JS,
sem backend).

## Como funciona a parte de IA

O arquivo `app.html` chama a API da Anthropic (Claude) **diretamente do
navegador da pessoa que está usando o site** — não existe servidor por trás.

Isso significa:
- Cada pessoa que usa o site precisa da própria chave de API (criada grátis em
  https://console.anthropic.com/settings/keys, com uso cobrado por uso — geralmente
  poucos centavos por roteiro gerado).
- A chave fica salva só no navegador da pessoa (`localStorage`), nunca é enviada
  para você ou para qualquer servidor além da própria Anthropic.

### ⚠️ Importante sobre segurança
Chamar uma API de IA direto do navegador com uma chave privada é ótimo para uso
**pessoal ou para poucas pessoas de confiança** (por exemplo, você mesmo usando
no dia a dia do seu e-commerce). Se você pretende:
- disponibilizar isso publicamente para muitos usuários desconhecidos, ou
- monetizar o acesso (cobrar das pessoas para usar),

... aí cada pessoa precisaria colar a própria chave (o que é normal e seguro,
como este projeto já faz), **ou** você precisaria de um pequeno backend (uma
função serverless, por exemplo no plano grátis da Vercel ou Cloudflare Workers)
para esconder uma chave sua e controlar limites de uso — nesse caso é só
avisar que quer evoluir para isso e dá pra montar.

## Personalização rápida
- Cores e fontes: variáveis CSS no topo de cada arquivo (`:root { ... }`)
- Textos: edite direto no HTML
- Modelo de IA usado: `claude-sonnet-4-6`, configurável na função `gerarRoteiro()` em `app.html`
