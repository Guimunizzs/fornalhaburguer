# Site institucional: Fornalha Burger

Site de uma página feito com a skill **site-institucional**. Este arquivo guarda o que é específico DESTE cliente. As regras gerais (design, animações, SEO, ética) estão na skill. Se a skill não estiver disponível, siga o que está aqui e o padrão do código existente.

## Stack
- HTML + CSS + JS puros. Sem framework, sem build.
- `index.html` conteúdo e SEO · `css/style.css` visual (cores no `:root`, modelos no fim) · `css/efeitos.css` + `js/efeitos.js` efeitos · `js/main.js` movimento base · `assets/img/` imagens.
- **Modelo:** Negócio local (`local`) · **Nicho:** restaurante
- **Seções (ordem):** hero-h-spot, faixa, servicos, como-funciona, atendimento, faq, cta
- Para trocar modelo/seções: editar o `cliente.json` e remontar com `novo_site.py --forcar` (ATENÇÃO: perde os textos já escritos; prefira mover/copiar seções à mão a partir de `assets/template/secoes/` da skill).
- Ver localmente: `python3 -m http.server 8000` → http://localhost:8000
- Publicação: Vercel (pasta inteira, sem configuração de build). `vercel.json` já define cache.

## Textos (copy.md)
- Todos os textos do site ficam no `copy.md` (gerar com `python3 <skill>/scripts/copy_md.py extrair .`). O cliente aprova lá (`Status: APROVADO`).
- Pedido de mudança de texto: editar o `copy.md` e rodar `copy_md.py aplicar .`, depois `copy_md.py checar .`. Não editar texto direto no HTML sem atualizar o copy.md.

## Design system
- Se existir `design-system/`, é o manual da marca deste cliente (cores, fontes, componentes, voz). Gerar/atualizar: `python3 <skill>/scripts/design_system.py montar --site .`. Toda peça nova parte dele.

## Cliente
- **Nome:** Fornalha Burger
- **Atividade / registro:** Hamburgueria artesanal · TROCAR
- **Especialidade:** Hambúrguer na brasa
- **Cidade:** Cerquilho · SP
- **Público real:** Moradores de Cerquilho e região, famílias e grupos de amigos à noite e no fim de semana.
- **Promessa (H1):** Hambúrguer na brasa, do nosso jeito.
- **Tom de voz:** Descontraído e direto, com apetite. Usar 'você'.
- **WhatsApp:** 5515999999999 · **Instagram:** @fornalhaburger
- **Domínio:** https://fornalha-burger.vercel.app
- **Estilo de banner:** hero-h-spot

## Cores (da logo)
- `--accent: #F2A93B`
- `--accent-2: #F7C46A`
- `--accent-3: #E07A1F`
- `--accent-ink: #111113`
- `--accent-soft: #3A2A14`
- `--accent-glow: rgba(242,169,59,.22)`
- `--bg: #0E0F11`

## Fotos (assets/img/)
| Arquivo | Conteúdo | Proporção |
|---|---|---|
| `hero.jpg` | foto principal (vertical 4:5 no split; horizontal nos banners de fundo) | conforme banner |
| `sobre.jpg` / `extra.jpg` | pessoa/equipe trabalhando / complementar | 4:5 / 1:1 |
| `local.jpg` | fachada ou espaço | 16:10 |
| `servico-N.jpg`, `galeria-N.jpg`, `projeto-N.jpg`, `etapa-N.jpg`, `equipe-N.jpg` | usadas pelas seções do modelo | ver data-label no HTML |
| `og-image.jpg` | prévia de compartilhamento | 1200×630 |
| `logo.png` / `favicon.png` | logo transparente / ícone | — |

Nomes exatos, minúsculas (o Vercel diferencia maiúsculas). Ao trocar a extensão (ex.: .webp), atualizar o `src` no HTML.

## Pendências
Rodar `grep -n "TROCAR\|{{" index.html` para listar. Antes de publicar, não pode sobrar nenhuma.

- [ ] Registro profissional / CNPJ / CRECI real (quando o setor exige)
- [ ] Textos do Sobre (história real)
- [ ] Números, logos de clientes e planos: só reais, ou remover a seção
- [ ] Depoimentos reais e autorizados, ou remover a seção
- [ ] Iframe do Google Maps
- [ ] FAQ confirmado pelo cliente → depois adicionar JSON-LD FAQPage
- [ ] copy.md aprovado pelo cliente
- [ ] og-image.jpg
- [ ] Domínio definitivo em: canonical, og:url, og:image, JSON-LD, robots.txt, sitemap.xml

## Histórico de decisões
- dezembro de 2026: site criado.
