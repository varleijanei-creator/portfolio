# Portfólio Varlei Giannei — deploy no Vercel

## Estrutura
```
index.html
assets/
  branding-magnum-cantorum.png
  branding-madalupi.png
  social-mrtc.png
  social-estrela-do-mar.png
  social-nobrand.png
  social-peau-benie.png
  social-ricall.png
  social-alumni-unesp.png
  ilustracao-aquarelas.png
  product-design-magnum-app-1.png
  product-design-magnum-app-2.png
```
Site estático puro (HTML/CSS/JS), sem build step — o deploy é direto.

## Passo a passo (via GitHub, recomendado)
1. Crie um repositório novo no GitHub (ex: `varlei-portfolio`).
2. Suba estes arquivos para o repositório (mantendo a pasta `assets/`).
3. Acesse vercel.com, clique em **Add New → Project**.
4. Selecione o repositório — o Vercel detecta como site estático automaticamente (sem configuração de build necessária).
5. Clique em **Deploy**.
6. Depois, em **Settings → Domains**, adicione seu domínio `varleigiannei.com.br` e aponte o DNS conforme instruções do Vercel (isso substitui o domínio que hoje aponta pro Lovable).

## Passo a passo (via Vercel CLI, mais rápido)
```bash
npm i -g vercel
cd pasta-do-projeto
vercel
```
Siga as perguntas no terminal (ele detecta o projeto estático sozinho) e depois `vercel --prod` para publicar em produção.

## Próximos ajustes recomendados
- As imagens em `assets/` vieram de prints de tela recortados — funcionam para o lançamento, mas trocar por exports originais em alta resolução (direto do Photoshop/Illustrator/Figma) vai deixar o site com aparência mais profissional.
- Cada card de projeto de design tem só 1 imagem — dá pra expandir para galeria com 2-3 imagens por case, se você tiver mais material de cada trabalho.
