# Odonto Excellence Angola — Unidade Atrium Nova Vida

Website institucional e de captação de pedidos de marcação para a **Odonto Excellence Angola — Unidade Atrium Nova Vida**, no Shopping Atrium, Nova Vida, Luanda.

O site foi construído em React 19, TypeScript, Vite e Tailwind CSS, com foco em:

- pedido de consulta através de uma mensagem preparada para o WhatsApp oficial da clínica;
- informação verificada, sem inventar especialidades, horários, equipa ou credenciais;
- boa experiência em telemóvel, acessibilidade e SEO local;
- facilidade de atualização dos conteúdos através de ficheiros de configuração em `src/data/`.

> **Nota importante sobre conteúdos:** os textos institucionais, contactos e serviços publicados seguem a informação confirmada para esta unidade. Antes de publicar alterações, consulte a secção [Conteúdo verificado e limites](#conteúdo-verificado-e-limites).

---

## Requisitos

- Node.js **20.19+** ou **22.12+** (recomendado: versão LTS atual)
- npm (incluído com o Node.js)

O projeto foi desenvolvido e verificado com Node.js 26, npm 11 e Vite 8.

## Instalação e execução local

Na pasta `odonto-excellence`:

```bash
npm install
npm run dev
```

O servidor de desenvolvimento fica disponível em `http://localhost:5173/`.

### Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento com recarregamento automático. |
| `npm run typecheck` | Verifica os tipos TypeScript sem gerar ficheiros. |
| `npm run build` | Verifica os tipos e gera a versão de produção em `dist/`. |
| `npm run preview` | Serve localmente a versão de produção gerada em `dist/`. |

> Em Windows com PowerShell, se a execução de `npm.ps1` estiver bloqueada por políticas de sistema, use `npm.cmd` (por exemplo, `npm.cmd run build`).

---

## Variável `VITE_SITE_URL` (URL pública e SEO)

Copie `.env.example` para `.env` e defina a URL pública final do site, **sem barra no fim**:

```env
VITE_SITE_URL=https://o-dominio-oficial.ao
```

O valor de exemplo deve ser substituído pelo domínio oficial confirmado. Esta variável é lida no momento do build e altera o resultado da seguinte forma:

| Com `VITE_SITE_URL` definido | Sem `VITE_SITE_URL` |
| --- | --- |
| Gera `canonical`, `og:url` e `twitter`/Open Graph com URL absoluto. | Remove `canonical` e `og:url`; usa `/og-image.jpg` como imagem relativa. |
| Gera URLs absolutos para `url` e `image` no JSON-LD. | Omite `url` e `image` no JSON-LD e usa `/favicon.svg` no logótipo. |
| Cria `dist/sitemap.xml` e adiciona `Sitemap: …/sitemap.xml` a `dist/robots.txt`. | Não cria `sitemap.xml`; mantém o `robots.txt` estático de `public/robots.txt`. |

A lógica está em `vite.config.ts` (plugins `seoUrlPlugin` e `seoFilesPlugin`) e os marcadores `%SITE_URL%` estão em `index.html`.

**Recomendação:** faça sempre o build final com `VITE_SITE_URL` definido, para que o site publicado tenha canonical, Open Graph completo, sitemap e dados estruturados válidos.

---

## Publicação (deploy)

1. Defina `VITE_SITE_URL` no ambiente de build do serviço de alojamento (ou no ficheiro `.env` local antes de gerar o build).
2. Execute:

   ```bash
   npm ci
   npm run build
   ```

3. Publique o conteúdo da pasta `dist/` num serviço de alojamento estático com HTTPS (por exemplo, Netlify, Vercel, Cloudflare Pages, GitHub Pages ou um servidor Nginx/Apache).

Configuração típica:

- **Build command:** `npm run build`
- **Output / publish directory:** `dist`
- **Node:** 20.19+ ou 22.12+

O site é uma única página com navegação por âncoras (`#inicio`, `#sobre`, etc.), pelo que não necessita de rotas dinâmicas no servidor. Se o alojamento permitir, configure fallback de SPA para `/index.html`.

### Verificação pós-deploy

- Abrir o site em telemóvel e em computador.
- Confirmar que os botões de telefone (`tel:+244925111977`) e WhatsApp (`https://wa.me/244925111977`) abrem corretamente.
- Testar o formulário com dados válidos e inválidos e confirmar que a mensagem preparada contém todos os campos.
- Confirmar que o mapa Google é apresentado na secção «Visite-nos».
- Confirmar que `https://o-dominio-oficial.ao/sitemap.xml` e `/robots.txt` existem após o build com `VITE_SITE_URL`.
- Validar os dados estruturados com o Rich Results Test do Google e partilhar a página para conferir a pré-visualização Open Graph.

---

## Estrutura do projeto

```text
odonto-excellence/
├─ index.html                  # Metadados SEO, Open Graph, favicons e JSON-LD
├─ vite.config.ts              # Alias "@", injeção de URL e geração de sitemap/robots
├─ tailwind.config.js          # Paleta, tipografia, sombras e animações
├─ postcss.config.js
├─ .env.example                # Exemplo de VITE_SITE_URL
├─ public/
│  ├─ images/                  # Fotografias ilustrativas em WebP
│  ├─ favicon.svg, favicon-32.png, apple-touch-icon.png, icon-192.png, icon-512.png
│  ├─ og-image.jpg             # Imagem Open Graph 1200×630
│  ├─ site.webmanifest
│  └─ robots.txt               # Robots estático (sem sitemap até o build com URL)
└─ src/
   ├─ App.tsx                  # Composição das secções e estado do pedido de serviço
   ├─ index.css                # Tailwind, estilos de campos, animações e reduced motion
   ├─ components/
   │  ├─ layout/               # Header, MobileMenu, Footer, FloatingContact
   │  ├─ sections/             # Hero, TrustBar, About, Services, ClinicExperience,
   │  │                        # Appointment, AppointmentForm, Location, Faq, FinalCta
   │  └─ ui/                   # Button, Logo, SectionHeading, Reveal, ícones, estrelas
   ├─ data/                    # Conteúdos editáveis (fonte de verdade)
   │  ├─ site.ts               # Contactos, morada, mapas, avaliação, horário
   │  ├─ services.ts           # Serviços publicados e serviços por confirmar
   │  ├─ gallery.ts            # Fotografias da secção «A Clínica»
   │  ├─ faqs.ts               # Perguntas frequentes
   │  └─ navigation.ts         # Links do menu e secções do scrollspy
   ├─ hooks/                   # useActiveSection, useBodyScrollLock, useScrolled
   └─ lib/
      ├─ appointment.ts        # Validação, normalização de telefone e mensagem WhatsApp
      └─ utils.ts              # Utilitários de classes, datas e abertura de links
```

Documentação complementar: [`CREDITS.md`](./CREDITS.md) (fotografias, fontes e ícones).

---

## Onde editar os conteúdos

### Contactos, morada e horário — `src/data/site.ts`

Contém o objeto `SITE`:

- `phone`: telefone visível (`+244 925 111 977`), formato internacional e link `tel:`;
- `whatsapp`: número e URL base `https://wa.me/244925111977`;
- `address`: morada pública resumida e Plus Code `463H+8R Luanda, Angola`;
- `maps`: links de pesquisa, direções e mapa incorporado;
- `rating`: avaliação Google `5,0` com `2` avaliações (usada no rodapé e no JSON-LD);
- `hours`: apenas «Encerra às 21h00 (horário indicado no Google)» e nota de confirmação;
- `officialEmail`: email oficial publicado pela página do Atrium Shopping. **Não é apresentado em destaque no site**; existe apenas como referência interna.

Sempre que alterar contactos, atualize também o JSON-LD em `index.html` e os textos de FAQ que mencionem telefone ou morada.

### Serviços — `src/data/services.ts`

Os serviços são filtrados por `published && verified`. Só aparecem no site, nas opções do formulário e no resumo do pedido os serviços com **ambas** as propriedades a `true`.

Estado atual:

| Serviço | Estado |
| --- | --- |
| Avaliação odontológica | Publicado e verificado |
| Atendimento para crianças | Publicado e verificado |
| Medicina dentária | Publicado e verificado |
| Ortodontia, Implantodontia, Endodontia, Estética orofacial, Periodontia, Odontopediatria, Clínica geral dentária | Não publicados (`published: false`, `verified: false`) — disponibilidade nesta unidade por confirmar |

Para publicar um novo serviço:

1. Confirmar com a clínica que o serviço está efetivamente disponível nesta unidade.
2. Ajustar `name`, `description`, `image`, `imageAlt` e `source`.
3. Definir `published: true` e `verified: true`.
4. Confirmar que a imagem é adequada e que o texto alternativo a descreve (e indica que é ilustrativa, quando aplicável).

Para retirar um serviço, basta colocar `published: false` (ou `verified: false`).

### Galeria — `src/data/gallery.ts`

A secção «A Clínica» usa cinco itens em `GALLERY_ITEMS`. Cada item tem `src`, `alt`, `title`, `category` e `layout` (`main`, `top` ou `bottom`).

- Para substituir por fotografias reais, coloque os novos ficheiros em `public/images/` e atualize `src` e `alt` em `gallery.ts`.
- O aviso de que as imagens são ilustrativas está no componente `ClinicExperience.tsx` e deve ser mantido enquanto forem usadas fotografias de banco de imagens.
- As fotografias atuais são ilustrativas e **não** representam a clínica, a equipa ou pacientes reais.

### Perguntas frequentes — `src/data/faqs.ts`

As respostas devem limitar-se a informação verificada. Sempre que a clínica confirmar novos dados (horário semanal, especialidades, etc.), atualize primeiro `site.ts`/`services.ts` e depois as FAQs e a secção correspondente.

### Textos e componentes

- `src/components/sections/Hero.tsx` — etiqueta, título, texto de apoio e botões.
- `src/components/sections/About.tsx` — título, texto institucional e destaques.
- `src/components/sections/Appointment.tsx` e `AppointmentForm.tsx` — secção de marcação, formulário, estado de sucesso e cartão «Como funciona».
- `src/components/sections/Location.tsx` — contactos, mapa e horário.
- `src/components/sections/Faq.tsx` — acordeão e cartão de contacto.
- `src/components/sections/FinalCta.tsx` — chamada final.
- `src/components/layout/Footer.tsx` — rodapé, avaliação Google e links.
- `src/data/navigation.ts` — itens do menu. A lista `SCROLL_SPY_SECTION_IDS` inclui `marcacao` como sentinela para que nenhum link do menu fique ativo durante o pedido de marcação.

Os textos principais do briefing (título do hero, texto institucional, título/subtítulo da marcação, CTA final, metadados SEO) estão fixos nos componentes/HTML e foram verificados por testes automatizados durante o desenvolvimento. Evite alterá-los sem atualizar também os testes e a informação legal.

---

## Formulário e fluxo de WhatsApp

O formulário em `AppointmentForm.tsx` usa a validação de `src/lib/appointment.ts`:

- **Campos:** Nome completo, Número de telefone, Serviço ou tratamento pretendido, Data preferencial, Horário preferencial e Mensagem adicional (opcional, máximo 600 caracteres).
- **Obrigatórios:** os cinco primeiros. Os erros aparecem junto ao campo e num resumo no topo do formulário; o foco passa para o primeiro campo inválido.
- **Telefone:** aceita números angolanos com 9 dígitos começados por `9` ou `2`, com ou sem `+244`, `00244` ou prefixo `0` (ex.: `9XX XXX XXX` ou `+244 9XX XXX XXX`).
- **Data:** tem de ser uma data real e igual ou posterior ao dia atual.
- **Horário preferencial:** opções `Manhã`, `Tarde`, `Fim do dia` e `Primeira disponibilidade` — são **preferências**, não horários garantidos.
- **Mensagem:** ao submeter com dados válidos, o site abre `https://wa.me/244925111977?text=…` num novo separador, com a mensagem já preenchida no seguinte formato:

```text
Olá, Odonto Excellence! Gostaria de solicitar uma marcação de consulta.

Nome: [Nome]
Telefone: [Telefone]
Tratamento pretendido: [Tratamento]
Data preferencial: [Data]
Horário preferencial: [Horário]
Mensagem: [Mensagem]

Aguardo a vossa confirmação. Obrigado!
```

- Se a mensagem adicional ficar vazia, o campo é preenchido com `Sem mensagem adicional.`.
- A data é convertida para o formato `DD/MM/AAAA` na mensagem.
- Depois de abrir o WhatsApp, o site mostra um estado de sucesso com:
  - o resumo do pedido;
  - um aviso claro de que **a consulta ainda não está confirmada** e aguarda resposta da equipa;
  - um botão manual **«Abrir WhatsApp»** (útil se o navegador bloquear a abertura automática);
  - o botão **«Fazer novo pedido»**.

**Limitações importantes:**

- O site **não** envia mensagens nem marcações por si só: prepara a mensagem e abre o WhatsApp. O envio só acontece quando o utilizador confirma dentro do WhatsApp.
- Não existe backend, base de dados nem painel de gestão de marcações. O pedido fica apenas no histórico do WhatsApp do utilizador e da clínica.
- O formulário não guarda dados pessoais no site.
- O utilizador deve concluir o envio no WhatsApp; a equipa da clínica confirma depois a disponibilidade.

---

## Conteúdo verificado e limites

Este projeto evita deliberadamente inventar informação. Estado dos conteúdos:

**Confirmado e publicado**

- Nome: Odonto Excellence Angola — Unidade Atrium Nova Vida.
- Localização: Shopping Atrium, Nova Vida, Luanda, Angola.
- Plus Code: `463H+8R Luanda, Angola`.
- Telefone: `+244 925 111 977` (ligação e WhatsApp).
- Serviços: Avaliação odontológica, Atendimento para crianças e Medicina dentária (com base na página oficial do Atrium Shopping).
- Horário: apenas «Encerra às 21h00 (horário indicado no Google)» com a nota «Confirme antes da visita».
- Avaliação Google: `5,0` com `2` avaliações, sempre com indicação da fonte.
- Email oficial da página do Atrium Shopping: mantido apenas como referência interna em `site.ts`.

**Por confirmar com a clínica (não publicado como facto)**

- Horário semanal completo (a página do Atrium Shopping e o Google indicam horários diferentes; não foi publicado nenhum dos dois como horário definitivo).
- Lista completa de especialidades/tratamentos disponíveis nesta unidade.
- Nomes, habilitações, certificações ou fotografia da equipa clínica.
- Testemunhos, prémios, credenciais, equipamentos específicos ou propriedade dos mesmos.
- Redes sociais da unidade (não foram incluídos links de redes sociais).
- Endereço mais detalhado do que «Shopping Atrium, Nova Vida, Luanda, Angola» (loja/piso não são apresentados).
- Logótipo oficial em ficheiro vetorial: o logótipo atual é um símbolo tipográfico temporário em `src/components/ui/Logo.tsx`.
- Fotografias reais da clínica, equipa e pacientes: as atuais são fotografias ilustrativas de banco de imagens.

Sempre que a clínica confirmar algum destes pontos, atualize os ficheiros em `src/data/`, o JSON-LD em `index.html` (se aplicável) e os testes/verificações antes de publicar.

---

## SEO, acessibilidade e desempenho

- **Título SEO:** `Odonto Excellence Angola | Clínica Odontológica Nova Vida`.
- **Meta description:** `Conheça a Odonto Excellence, Unidade Atrium Nova Vida, localizada no Shopping Atrium, em Luanda. Entre em contacto e solicite a sua consulta.`
- **Idioma:** `pt-PT` no `<html>` e `pt_PT` em Open Graph.
- **Open Graph/Twitter:** título, descrição, imagem `public/og-image.jpg` (1200×630), largura/altura e texto alternativo.
- **Dados estruturados:** JSON-LD com `@type: ["Dentist", "LocalBusiness"]`, nome, telefone, morada (Shopping Atrium, Nova Vida, Luanda), área servida, `hasMap`, `aggregateRating` (5.0 / 2) e idioma. Não inclui horários inventados.
- **Sem `VITE_SITE_URL`:** os URLs absolutos são omitidos e não é criado sitemap.
- **Favicons e manifest:** SVG, PNG 32×32, Apple Touch Icon, máscaras PWA, `site.webmanifest` e `theme-color`.
- **Semântica:** um único `<h1>`, secções com `aria-labelledby`, cabeçalhos hierarquizados, link «Saltar para o conteúdo principal», `main`, `header`, `footer` e `nav` rotulados.
- **Acessibilidade:** foco visível, contraste de cor conforme WCAG AA, acordeão FAQ com `aria-expanded`/`aria-controls`, menu móvel com foco preso e fecho por `Escape`, ícones decorativos com `aria-hidden`, suporte a `prefers-reduced-motion`.
- **Formulário acessível:** etiquetas associadas, `aria-invalid`, mensagens de erro com `role="alert"`, ajuda contextual e estado de sucesso com `role="status"`.
- **Desempenho:** fontes auto-hospedadas com `@fontsource` (Plus Jakarta Sans variável e Instrument Serif), imagens WebP com dimensões definidas, imagem do hero pré-carregada com `fetchpriority="high"`, restantes imagens com `loading="lazy"` e `decoding="async"`.
- **Mapa:** `iframe` do Google Maps com `title` descritivo e `loading="lazy"`.

### Alterar a imagem Open Graph

Substitua `public/og-image.jpg` mantendo a proporção 1200×630 e atualize `og:image:alt` em `index.html` se o conteúdo mudar. A imagem atual foi composta localmente a partir de uma fotografia Pexels (ver `CREDITS.md`) e não representa a clínica real.

---

## Imagens e créditos

Todas as fotografias em `public/images/` e a imagem `public/og-image.jpg` são **fotografias ilustrativas de banco de imagens (Pexels)**, não sendo apresentadas como instalações, equipa ou pacientes reais da clínica. Os textos alternativos e os avisos visíveis indicam esse carácter ilustrativo.

Consulte [`CREDITS.md`](./CREDITS.md) para a lista de ficheiros, identificadores Pexels e licenças de fotografias, fontes e ícones. Ao substituir imagens, atualize também `CREDITS.md` e os textos alternativos.

---

## Verificação antes de publicar

Recomenda-se repetir estes passos após qualquer alteração de conteúdo ou código:

```bash
npm run typecheck
npm run build
npm run preview
```

Checklist manual:

- [ ] Página abre em telemóvel (≈360–430 px) e em computador (≥1280 px) sem scroll horizontal.
- [ ] Menu móvel abre/fecha, faz scroll lock, fecha com `Escape` e navega para cada secção.
- [ ] Link ativo do menu acompanha a secção; na secção «Marque a sua consulta» nenhum link fica indevidamente ativo.
- [ ] Formulário vazio mostra os 5 erros obrigatórios e foca «Nome completo».
- [ ] Telefone inválido e data no passado são rejeitados com mensagens claras.
- [ ] Submissão válida abre `https://wa.me/244925111977?text=…` com a mensagem no formato acima e mostra o aviso de que a consulta **não** está confirmada.
- [ ] Botão «Abrir WhatsApp» e botão «Fazer novo pedido» funcionam.
- [ ] Telefone, WhatsApp, pesquisa no Google Maps e direções abrem os destinos corretos.
- [ ] Mapa incorporado visível (com internet) e botão «Abrir no Google Maps» presente.
- [ ] FAQ abre/fecha e não perde conteúdo.
- [ ] Não existem erros na consola nem pedidos de rede falhados.
- [ ] Com `VITE_SITE_URL`, `dist/index.html` contém `canonical`, `og:url` e JSON-LD com URLs absolutos; `dist/sitemap.xml` e `dist/robots.txt` existem.
- [ ] Partilha da página apresenta título, descrição e imagem Open Graph.

---

## Licença e propriedade

- Código e conteúdos preparados especificamente para a Odonto Excellence Angola — Unidade Atrium Nova Vida.
- A marca «Odonto Excellence» e os respetivos sinais distintivos pertencem aos seus titulares.
- Fotografias: licença Pexels (ver `CREDITS.md`).
- Ícones: Lucide (licença ISC).
- Fontes: Plus Jakarta Sans e Instrument Serif (SIL Open Font License 1.1), distribuídas através de `@fontsource`.
