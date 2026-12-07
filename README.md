# Página de venda: Guia Vídeos Animados com IA

Site estático (HTML + CSS + JS puro). Não precisa instalar nada nem rodar build.

## Estrutura

```
guia-videos-ia/
├── index.html    → a página inteira (textos, estilos e scripts)
├── config.js     → AQUI você cola o link do checkout
├── vercel.json   → configuração da Vercel (cache das imagens)
└── assets/       → imagens (quadros dos vídeos e páginas do PDF)
```

## 1. Abrir no VS Code

1. Descompacte o .zip.
2. No VS Code: **Arquivo > Abrir Pasta...** e escolha `guia-videos-ia`.
3. Para ver a página, clique duas vezes no `index.html` no explorador de arquivos do computador,
   ou instale a extensão **Live Server** no VS Code, clique com o botão direito no `index.html`
   e escolha **Open with Live Server**.

## 2. Conectar o checkout

1. Cadastre o produto na plataforma de pagamento (Kiwify, Hotmart, Eduzz...) e suba o PDF lá.
2. Copie o link de checkout que a plataforma gerar.
3. Abra `config.js` e cole o link entre as aspas:
   ```js
   window.CHECKOUT_URL = 'https://seu-link-de-checkout';
   ```
4. Salve. Todos os botões de compra da página passam a abrir o checkout.

## 3. Publicar na Vercel

**Opção A: arrastar a pasta (mais fácil)**
1. Crie uma conta em vercel.com.
2. No painel, clique em **Add New... > Project** e use a opção de enviar/arrastar a pasta,
   ou instale a Vercel CLI (abaixo).

**Opção B: pela Vercel CLI (no terminal do VS Code)**
```bash
npm i -g vercel
cd guia-videos-ia
vercel          # primeira vez: responde às perguntas (Framework: Other)
vercel --prod   # publica a versão final
```

**Opção C: pelo GitHub (recomendado para atualizar sempre)**
1. Suba a pasta para um repositório no GitHub.
2. Na Vercel: **Add New... > Project > Import** o repositório.
   Framework Preset: **Other**. Não precisa de Build Command nem Output Directory.
3. Cada vez que você salvar e enviar uma alteração para o GitHub, a Vercel atualiza o site sozinha.

Depois de publicado, a Vercel te dá um endereço `seu-projeto.vercel.app`. Esse é o link para colocar na bio
do TikTok e do YouTube. Se quiser um domínio próprio, adicione em **Settings > Domains** do projeto.

## Editar textos

Todos os textos estão no `index.html`. Use **Ctrl+F** no VS Code para achar a frase e trocar.
O preço aparece em vários lugares: procure por `R$ 5` e por `>5<`.
