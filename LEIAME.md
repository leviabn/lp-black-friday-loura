# Landing de Natal · Loura Coiffeur

Arquivos: `index.html` (a página inteira), `logo.png` (logo otimizada, 11 KB) e `og-natal.jpg` (imagem da prévia do link).

A versão de Black Friday continua no histórico do git (commit `a672bce`).

## 4 passos para colocar no ar

1. **Preencha os dados.** Abra `index.html` num editor de texto, procure o bloco `CONFIG` (perto do fim do arquivo) e troque:
   - `whatsapp`: só números, com 55 + DDD + número (ex.: `5585999999999`)
   - `instagram`: o @ do salão
   - `cidade`: cidade/bairro, ou deixe `""` para não mostrar

   Enquanto algo estiver sem preencher, aparece uma faixa branca no topo da página avisando. Ela some sozinha quando tudo estiver certo.

2. **Publique de graça no Netlify Drop.** Acesse https://app.netlify.com/drop, faça login e arraste a pasta `landing-black-friday` inteira para a página. Em segundos você recebe um link (ex.: `https://nome-aleatorio.netlify.app`). Em *Site configuration → Change site name* dá para trocar por algo como `loura-natal`.
   *(Alternativas: Vercel → "Add New Project" e envie a pasta; GitHub Pages → suba os 3 arquivos num repositório e ative Pages em Settings.)*

3. **Ajuste a prévia do link.** No `index.html`, `og:url` e `og:image` já apontam para `lp-black-friday-loura.vercel.app`. Se o endereço mudar, troque nos dois e arraste a pasta de novo no Netlify para atualizar. Teste o botão no celular: ele deve abrir o WhatsApp do salão com a mensagem pronta.

4. **Use nos anúncios com UTM e (se quiser) Pixel.** No anúncio, use o link com UTMs, ex.:
   `https://loura-natal.netlify.app/?utm_source=instagram&utm_medium=paid&utm_campaign=natal&utm_content=criativo1`
   A página repassa essas UTMs para o evento do Pixel e para o link do WhatsApp (com `origemNaMensagem: true`, a origem aparece no fim da mensagem para o salão ver). Para ativar o Pixel: descomente o bloco `META PIXEL` no topo do arquivo, troque `SEU_PIXEL_ID` (2 lugares) e mude `pixelAtivo` para `true` no `CONFIG`. O clique no botão dispara `Contact` (ou `Lead`, se trocar em `pixelEvento`).
