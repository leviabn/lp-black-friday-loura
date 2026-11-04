# Landing Black Friday · Loura Coiffeur

Arquivos: `index.html` (a página inteira) e `logo.png` (logo otimizada, 11 KB).

## 5 passos para colocar no ar

1. **Preencha os dados.** Abra `index.html` num editor de texto, procure o bloco `CONFIG` (perto do fim do arquivo) e troque:
   - `whatsapp`: só números, com 55 + DDD + número (ex.: `5585999999999`)
   - `instagram`: o @ do salão
   - `cidade`: cidade/bairro, ou deixe `""` para não mostrar

   Enquanto algo estiver sem preencher, aparece uma faixa vermelha no topo da página avisando. Ela some sozinha quando tudo estiver certo.

2. **Ofertas (opcional).** Só se o salão confirmar ofertas reais: procure `OFERTAS (opcional)` no `index.html`, remova as marcas de comentário `<!--` e `-->` ao redor da lista e escreva as 3 ofertas.

3. **Publique de graça no Netlify Drop.** Acesse https://app.netlify.com/drop, faça login e arraste a pasta `landing-black-friday` inteira para a página. Em segundos você recebe um link (ex.: `https://nome-aleatorio.netlify.app`). Em *Site configuration → Change site name* dá para trocar por algo como `loura-blackfriday`.
   *(Alternativas: Vercel → "Add New Project" e envie a pasta; GitHub Pages → suba os 2 arquivos num repositório e ative Pages em Settings.)*

4. **Ajuste a prévia do link.** No `index.html`, troque `[SEU-DOMINIO]` em `og:url` e `og:image` pelo endereço final (ex.: `loura-blackfriday.netlify.app`) e arraste a pasta de novo no Netlify para atualizar. Teste o botão no celular: ele deve abrir o WhatsApp do salão com a mensagem pronta.

5. **Use nos anúncios com UTM e (se quiser) Pixel.** No anúncio, use o link com UTMs, ex.:
   `https://loura-blackfriday.netlify.app/?utm_source=instagram&utm_medium=paid&utm_campaign=black_friday&utm_content=criativo1`
   A página repassa essas UTMs para o evento do Pixel e para o link do WhatsApp (com `origemNaMensagem: true`, a origem aparece no fim da mensagem para o salão ver). Para ativar o Pixel: descomente o bloco `META PIXEL` no topo do arquivo, troque `SEU_PIXEL_ID` (2 lugares) e mude `pixelAtivo` para `true` no `CONFIG`. O clique no botão dispara `Contact` (ou `Lead`, se trocar em `pixelEvento`).
