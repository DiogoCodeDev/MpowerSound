# Formulario de configuracao de uma nova landing page

Use este arquivo para solicitar todas as informacoes necessarias antes de criar uma copia da landing page. Cada resposta deve alimentar um novo objeto no JSON de landing pages.

## Regras gerais

- Campos marcados como **obrigatorio** precisam ser respondidos.
- Para imagens, solicitar sempre o arquivo, caminho ou URL, texto alternativo e se a imagem tem fundo transparente.
- Para cada botao, solicitar o texto, o destino e o tipo de destino.
- Cores devem ser informadas em HEX, RGB ou RGBA. Exemplo: `#D7B15B`.
- Textos devem ser enviados exatamente como devem aparecer na pagina, incluindo maiusculas, pontuacao e acentos.
- Se uma secao nao for usada, responder `desativar` em vez de deixar uma informacao ambigua.

## 1. Identificacao da landing

**JSON:** `slug`, `status`, `seo`

- **Obrigatorio:** qual sera o slug da URL? Exemplo: `/mp20`, `/caixa-ativa`.
- **Obrigatorio:** nome interno da landing.
- A pagina sera publicada, rascunho ou arquivada?
- Titulo da pagina para o navegador.
- Descricao para buscadores.
- URL canonica, se existir.
- Imagem de compartilhamento (Open Graph).
- Favicon especifico, se houver.

## 2. Marca e identidade

**JSON:** `brand`

- **Obrigatorio:** nome da marca.
- Logo para fundo escuro.
- Logo para fundo claro, se for diferente.
- Texto alternativo do logo.
- A marca deve aparecer como imagem ou texto quando nao houver logo?
- Existe uma versao mobile do logo?

## 3. Cores e tema

**JSON:** `theme`

Solicitar todas as cores abaixo. Se a marca nao tiver uma cor definida, perguntar se pode usar a cor padrao do projeto.

- **Obrigatorio:** fundo principal da pagina (`background`).
- Superficie dos cards (`surface`).
- Superficie forte ou destaque (`surfaceStrong`).
- Texto principal (`text`).
- Texto secundario (`muted`).
- Bordas (`border`).
- Cor de destaque, por exemplo dourado (`accent`).
- Cor do texto sobre o destaque (`accentText`).
- Fundo claro de secoes e CTA (`softAccent`).
- Fundo do navbar (`navbarBackground`).
- Cor do texto do navbar (`navbarText`).
- Borda do navbar (`navbarBorder`).
- Fundo do botao principal (`primaryButtonBackground`).
- Texto do botao principal (`primaryButtonText`).
- Fundo do botao secundario (`secondaryButtonBackground`).
- Texto do botao secundario (`secondaryButtonText`).
- Fundo dos cards de categoria (`categoryCardBackground`).
- Texto dos cards de categoria (`categoryCardText`).
- Cor das notas musicais brancas (`noteWhite`).
- Cor das notas musicais douradas (`noteGold`).

Perguntar tambem:

- O visual deve ser escuro, claro ou misto?
- O dourado deve ser discreto, metalico ou mais saturado?
- Os botoes claros e escuros devem alternar texto preto e branco automaticamente?
- Existe algum limite de contraste ou manual de marca a respeitar?

## 4. Imagens de fundo e atmosfera

**JSON:** `backgrounds`, `effects`

- Imagem de fundo do navbar.
- Imagem de fundo do CTA final/footer.
- Imagem de fundo do hero, se houver.
- Imagem de fundo geral da pagina, se houver.
- Para cada imagem: URL/arquivo, posicao, tamanho, repeticao e opacidade.
- A mascara sobre a imagem deve ser preta, branca ou outra cor?
- Qual opacidade da mascara?
- Deve haver gradiente, brilho, sombra ou textura?
- As notas musicais devem aparecer?
- Quantidade aproximada de notas.
- Percentual de notas douradas.
- Velocidade da animacao.
- Os efeitos devem ser desativados para usuarios com reducao de movimento?

## 5. Navbar

**JSON:** `navigation`, `navbar`

- **Obrigatorio:** quais links aparecem no navbar e em qual ordem?
- Texto de cada link.
- Destino de cada link: secao interna, URL externa ou rota do projeto.
- Link deve abrir na mesma aba ou em nova aba?
- O logo leva para o topo?
- O carrinho aparece no desktop?
- O carrinho aparece no mobile?
- Para onde o carrinho leva: oferta, checkout ou URL externa?
- Deve existir menu mobile expansivel?
- Texto do botao de menu mobile, se houver.
- O navbar fica fixo ao rolar?
- O navbar muda de transparencia, cor ou altura ao rolar?

Formato recomendado para cada link:

```json
{
  "label": "Produtos",
  "type": "scroll",
  "target": "products",
  "href": null,
  "openInNewTab": false,
  "showOnMobile": true
}
```

Para uma compra externa:

```json
{
  "label": "Comprar",
  "type": "external",
  "target": null,
  "href": "https://exemplo.com/checkout",
  "openInNewTab": true,
  "showOnMobile": true
}
```

### 5.1. Faixa de anuncio acima do navbar

**JSON:** `announcement`

- A faixa sera exibida?
- Texto ou informacao comercial que deve passar continuamente.
- O texto deve ser repetido com separadores, como `•`?
- Velocidade da animacao.
- Cor do fundo, normalmente dourado.
- Cor da fonte, normalmente preta.
- Altura da faixa no desktop e no mobile.
- A faixa deve continuar fixa junto com o navbar ou sair da tela ao rolar?

Exemplo:

```json
{
  "enabled": true,
  "text": "OFERTA ESPECIAL • MP20 COM 20% DE DESCONTO",
  "duration": "24s"
}
```

## 6. Hero / produto em destaque

**JSON:** `hero`

- **Obrigatorio:** texto pequeno acima do titulo.
- **Obrigatorio:** titulo principal, separado por linhas.
- Palavra ou trecho que deve receber cor diferente.
- Descricao do produto.
- **Obrigatorio:** imagem principal do produto.
- Texto alternativo da imagem.
- A imagem e transparente ou tem fundo proprio?
- A imagem deve ser recortada, conter ou cobrir o espaco?
- Texto do botao principal.
- Destino do botao principal: oferta, checkout, produto ou URL externa.
- Texto do botao secundario.
- Destino do botao secundario.
- O produto deve trocar de imagem ao clicar nas miniaturas?
- Qual animacao deve acontecer na troca da imagem?
- Qual tamanho aproximado do produto no desktop e no mobile?

Formato recomendado para botoes:

```json
{
  "label": "Comprar agora",
  "type": "external",
  "target": null,
  "href": "https://exemplo.com/checkout",
  "openInNewTab": true
}
```

## 7. Galeria do produto

**JSON:** `gallery`

Para cada imagem solicitar:

- ID unico da imagem.
- Arquivo ou URL.
- Texto alternativo.
- Nome que identifica a imagem internamente.
- A imagem tem fundo transparente?
- Ordem de exibicao.
- Deve ser a imagem inicial selecionada?
- Existe uma legenda visivel?

Exemplo:

```json
{
  "id": "front",
  "image": "/products/produto-front.png",
  "alt": "Produto visto de frente",
  "transparent": true,
  "caption": "Vista frontal"
}
```

## 8. Oferta e preco

**JSON:** `offer`

- A secao de oferta sera exibida?
- Texto pequeno da oferta.
- Titulo da oferta em uma ou mais linhas.
- Descricao da oferta.
- Preco anterior.
- Desconto em percentual ou texto livre.
- Preco atual.
- Parcelamento.
- Moeda.
- Texto do botao.
- URL ou destino do botao de compra.
- Prazo ou data final da oferta, se existir.
- A oferta deve mostrar selo, contador ou estoque limitado?
- O card deve ter imagem, icone ou somente texto e preco?

## 9. Avaliacoes

**JSON:** `reviews`

- A secao sera exibida?
- Texto pequeno da secao.
- Titulo da secao em linhas.
- As avaliacoes aparecem em cards, lista ou carrossel?
- O carrossel tem autoplay?
- Intervalo do autoplay em milissegundos.
- Deve permitir arrastar no mobile?

Para cada avaliacao:

- Nome da pessoa.
- Funcao ou profissao.
- Foto ou avatar.
- Texto alternativo da foto.
- Nota de 1 a 5.
- Depoimento.
- Link da origem da avaliacao, se houver.

## 10. Categorias

**JSON:** `categories`

- A secao sera exibida?
- Texto pequeno da secao.
- Titulo em linhas.
- Quantidade de cards.
- Layout desejado no desktop e no mobile.

Para cada categoria:

- Nome da categoria.
- Icone permitido no sistema ou arquivo do icone.
- Imagem opcional.
- Texto do link, por exemplo `Explorar`.
- Destino: secao interna, categoria da loja ou URL externa.
- Deve abrir em nova aba?

## 11. Diferenciais / beneficios

**JSON:** `benefits`

- A secao sera exibida?
- Texto pequeno da secao.
- Titulo em linhas.
- Quantidade de beneficios.

Para cada beneficio:

- Titulo.
- Descricao curta.
- Icone ou imagem.
- Ordem de exibicao.
- Link opcional para saber mais.

## 12. CTA final

**JSON:** `finalCta`

- **Obrigatorio:** titulo do CTA final.
- **Obrigatorio:** descricao.
- Texto do botao.
- Destino do botao de compra.
- Imagem do produto exibida no CTA.
- Texto alternativo da imagem.
- O CTA usa a imagem selecionada no hero ou uma imagem fixa?
- Deve aparecer depois dos diferenciais?

## 13. Rodape

**JSON:** `footer`

- Texto de copyright.
- Texto de contato.
- Link do contato, WhatsApp, e-mail ou formulario.
- Redes sociais e respectivos links.
- Telefone.
- E-mail.
- Endereco.
- Politica de privacidade.
- Termos de uso.
- O rodape completo sera exibido ou somente a barra final do CTA?

## 14. Comportamento e integracoes

**JSON:** `behavior`, `integrations`

- URL de checkout.
- URL de WhatsApp.
- URL da pagina do produto.
- URL de cada categoria.
- Evento de analytics para clique em comprar.
- Evento de analytics para clique em contato.
- Formulario de contato ou URL externa.
- Mensagem de WhatsApp pronta, se houver.
- Deve preservar parametros UTM nos links?
- Deve existir algum redirecionamento apos o clique?

## 15. Checklist de arquivos

Antes de iniciar, solicitar:

- Logo claro e escuro.
- Favicon.
- Imagem principal do produto.
- Todas as imagens da galeria.
- Fotos das avaliacoes.
- Icones ou indicacao dos icones do sistema.
- Imagens de fundo do navbar, hero e CTA/footer.
- Imagem de compartilhamento social.
- URLs de compra, contato, redes sociais e politicas.

## Modelo JSON recomendado

Este modelo ja contempla os campos atuais e os campos necessarios para tornar links, cores, textos e imagens configuraveis:

```json
{
  "slug": "novo-produto",
  "status": "published",
  "seo": {
    "title": "Nome do produto | Marca",
    "description": "Descricao curta da landing page.",
    "canonicalUrl": "https://exemplo.com/novo-produto",
    "ogImage": "/images/novo-produto-og.jpg",
    "favicon": "/images/favicon.ico"
  },
  "brand": {
    "name": "Nome da marca",
    "logo": "/images/logo-white.svg",
    "logoLight": "/images/logo-black.svg",
    "logoAlt": "Nome da marca"
  },
  "theme": {
    "background": "#080808",
    "surface": "#111111",
    "surfaceStrong": "#181818",
    "text": "#F7F7F7",
    "muted": "#B9B9B9",
    "border": "rgba(255,255,255,0.2)",
    "accent": "#D7B15B",
    "accentText": "#080808",
    "softAccent": "#F1F1EF",
    "navbarBackground": "rgba(0,0,0,0.82)",
    "navbarText": "#FFFFFF",
    "navbarBorder": "rgba(255,255,255,0.18)",
    "primaryButtonBackground": "#D7B15B",
    "primaryButtonText": "#080808",
    "secondaryButtonBackground": "#FFFFFF",
    "secondaryButtonText": "#080808",
    "categoryCardBackground": "#F1F1EF",
    "categoryCardText": "#0A0A0A",
    "noteWhite": "#FFFFFF",
    "noteGold": "#D7B15B"
  },
  "announcement": {
    "enabled": true,
    "text": "OFERTA ESPECIAL • MP20 COM 20% DE DESCONTO • ENVIO RAPIDO",
    "duration": "24s"
  },
  "backgrounds": {
    "page": { "image": null, "position": "center", "size": "cover", "overlay": "#000000", "overlayOpacity": 0.2 },
    "navbar": { "image": null, "position": "center", "size": "cover", "overlay": "#000000", "overlayOpacity": 0.72 },
    "hero": { "image": null, "position": "center", "size": "cover", "overlay": "#000000", "overlayOpacity": 0.2 },
    "footer": { "image": null, "position": "center", "size": "cover", "overlay": "#000000", "overlayOpacity": 0.72 }
  },
  "navigation": [
    { "label": "Inicio", "type": "scroll", "target": "hero", "href": null, "openInNewTab": false, "showOnMobile": true },
    { "label": "Produtos", "type": "scroll", "target": "products", "href": null, "openInNewTab": false, "showOnMobile": true },
    { "label": "Comprar", "type": "external", "target": null, "href": "https://exemplo.com/checkout", "openInNewTab": true, "showOnMobile": true }
  ],
  "navbar": {
    "fixed": true,
    "showCartDesktop": true,
    "showCartMobile": false,
    "cartAction": { "type": "external", "target": null, "href": "https://exemplo.com/checkout", "openInNewTab": true }
  },
  "hero": {
    "eyebrow": "PRODUTO EM DESTAQUE",
    "titleLines": ["O SOM QUE", "VOCE"],
    "titleAccent": "MERECE.",
    "description": "Descricao do produto.",
    "image": "/products/produto.png",
    "imageMode": "transparent",
    "imageAlt": "Produto em destaque",
    "primaryAction": { "label": "Comprar agora", "type": "external", "target": null, "href": "https://exemplo.com/checkout", "openInNewTab": true },
    "secondaryAction": { "label": "Ver detalhes", "type": "scroll", "target": "products", "href": null, "openInNewTab": false }
  },
  "gallery": [
    { "id": "front", "image": "/products/produto-front.png", "alt": "Produto de frente", "transparent": true, "caption": "Vista frontal" }
  ],
  "offer": {
    "enabled": true,
    "eyebrow": "OFERTA ESPECIAL",
    "titleLines": ["Garanta o seu", "produto agora."],
    "description": "Descricao da oferta.",
    "oldPrice": "R$ 0,00",
    "price": "R$ 0,00",
    "discount": "-0%",
    "installments": "ou em ate 10x sem juros",
    "action": { "label": "Comprar agora", "type": "external", "target": null, "href": "https://exemplo.com/checkout", "openInNewTab": true }
  },
  "reviews": {
    "enabled": true,
    "eyebrow": "AVALIACOES",
    "titleLines": ["Quem escuta,", "recomenda."],
    "carousel": { "enabled": true, "autoplay": false, "interval": 6000 },
    "items": [
      { "name": "Nome da pessoa", "role": "Profissao", "rating": 5, "quote": "Depoimento do cliente.", "photo": "/images/cliente.jpg", "photoAlt": "Foto de Nome da pessoa" }
    ]
  },
  "categories": {
    "enabled": true,
    "eyebrow": "CATEGORIAS",
    "titleLines": ["Encontre seu proximo", "som."],
    "items": [
      { "label": "Categoria", "icon": "speaker", "image": null, "linkLabel": "Explorar", "type": "scroll", "target": "products", "href": null, "openInNewTab": false }
    ]
  },
  "benefits": {
    "enabled": true,
    "eyebrow": "DIFERENCIAIS",
    "titleLines": ["Mais que som.", "Uma experiencia."],
    "items": [
      { "title": "Qualidade", "description": "Descricao do diferencial.", "icon": "wave", "href": null }
    ]
  },
  "finalCta": {
    "enabled": true,
    "title": "Pronto para sentir a diferenca?",
    "description": "Texto do CTA final.",
    "productImage": "/products/produto.png",
    "productImageAlt": "Produto em destaque",
    "action": { "label": "Comprar agora", "type": "external", "target": null, "href": "https://exemplo.com/checkout", "openInNewTab": true }
  },
  "footer": {
    "copyright": "Marca. Todos os direitos reservados.",
    "contactLabel": "Fale com a nossa equipe",
    "contactHref": "https://wa.me/5500000000000",
    "socialLinks": []
  },
  "effects": {
    "musicalNotes": { "enabled": true, "count": 35, "goldPercentage": 15, "speed": "normal" },
    "revealOnScroll": true,
    "respectReducedMotion": true
  }
}
```

## Observacao tecnica

A estrutura atual da landing ainda usa alguns botoes como texto simples, por exemplo `primaryAction: "Comprar agora"`. Para aceitar links diferentes em cada copia, o proximo ajuste deve transformar essas propriedades em objetos com `label`, `type`, `target`, `href` e `openInNewTab`, como no modelo acima. Assim a mesma landing podera apontar para checkout, WhatsApp, pagina de produto, outra secao ou URL externa sem alterar os componentes.
