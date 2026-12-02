<p align="center">
  <a href="https://www.linkedin.com/in/robertodefarias/"><img src="https://img.shields.io/badge/-LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:contato@robertodefarias.com.br"><img src="https://img.shields.io/badge/-Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://www.robertodefarias.com.br"><img src="https://img.shields.io/badge/-Website-111111?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://desenhohumano.com.br"><img src="https://img.shields.io/badge/-desenhohumano.com.br-1c529a?style=for-the-badge&logo=rubyonrails&logoColor=white" /></a>
</p>

<h1 align="center">Roberto de Farias</h1>

<p align="center"><strong>I built my company's platform solo, in 6 months.</strong><br>
Ruby on Rails · 4 languages · 11 domains · 3 currencies · 6,222 automated tests</p>

<p align="center">Brand, Digital Product and AI · Therapist for 26 years · EN · FR · PT · ES<br>
Florianópolis, Brazil · Canadian and Brazilian citizen</p>

<p align="center">Open to opportunities in <strong>Canada · Brazil · Europe · Remote</strong>, freelance or full-time</p>

<p align="center"><a href="#em-portugues">🇧🇷 Em português</a></p>

---

## The project: Human Design | Desenho Humano | Mapa Humano

In December 2025 I asked several agencies to quote building my system. I turned them all down for the same reason, and it wasn't the price: the domain knowledge was mine, and I would have had to either teach it full-time or hand it over. In March 2026 I enrolled at Le Wagon and decided to build it myself.

One hundred days after the first line of code came the first sale.

The code is private. It runs a real business, with real customers, real payments and personal data. This page shows what it does, how it was built and how big it is. The contribution graph below, on my profile, records the work day by day since March 2026.

<p align="center">
  <img src="vitrine/desenhohumano.png" alt="desenhohumano.com.br — the front door: the free chart" width="800">
</p>

### What is live

An ecosystem of **four brands on a single codebase**, in Ruby on Rails over PostgreSQL:

| Brand | What it is | Address |
|---|---|---|
| **Desenho Humano** | Free Human Design chart, AI-generated reports, live readings, course, store and community | [desenhohumano.com.br](https://desenhohumano.com.br) · [humandesign.com.br](https://humandesign.com.br) · [mapahumano.com.br](https://mapahumano.com.br) |
| **Human Design** (EN · ES · FR · PT) | The same product in four languages, priced in each market's currency | [yourhumandesignmap.com](https://yourhumandesignmap.com) · [disenohumano.org](https://disenohumano.org) · [designhumaingratuit.com](https://designhumaingratuit.com) |
| **Mapa Arquetípico** | Jungian archetype chart calculated from birth data | [mapaarquetipico.com.br](https://mapaarquetipico.com.br) · [arquetipos.com.br](https://arquetipos.com.br) |
| **Logotipo com Arquétipos** | The brand agency: visual identity built from archetypes, with CRM and an online brand manual | [logotipocomarquetipos.com.br](https://logotipocomarquetipos.com.br) |

### What the system does

- **Calculates the chart** of anyone from date, time and place of birth, with a licensed astronomical ephemeris (Swiss Ephemeris) over a database of **234,000 cities** with historical time zones.
- **Sells and delivers on its own**: free chart, over twenty digital reports, live readings with scheduling, a course, a subscription and a store with physical products. From click to report in the customer's account, with no human intervention.
- **Generates personalised AI reports**, with a processing queue, PDF output, cloud storage and a safety net so no paid order goes undelivered.
- **Charges in three currencies** (real, dollar, euro) through **Mercado Pago and Stripe**, one-off and recurring, with webhooks, reconciliation and abandoned-cart recovery.
- **Speaks four languages**: Portuguese, English, Spanish and French, across eleven domains, with content, emails and prices per market.
- **Runs the business** from an admin panel covering finance, CRM, support and marketing, integrated with Google Ads and GA4.
- **AI sales agent** on the site, guiding visitors to the right product.

<p align="center">
  <img src="vitrine/humandesign.png" alt="yourhumandesignmap.com — the English version" width="390">
  <img src="vitrine/arquetipos.png" alt="mapaarquetipico.com.br — the second brand" width="390">
</p>

### By the numbers

| | |
|---|---|
| First commit | 25 March 2026 |
| Commits on `main` | 5,544 |
| Merged pull requests | 556 |
| Automated tests | 6,222, in 928 files, suite always green |
| Application code (Ruby, views, JS, CSS) | about 296,000 lines |
| Test code | about 108,000 lines |
| Models · Services · Controllers · Mailers · Jobs | 83 · 302 · 143 · 34 · 42 |
| Languages · domains · currencies | 4 · 11 · 3 |
| Charts generated in production | over 4,000 |

Built solo, in six months, with AI as a pair programmer. An estimate of what the same system would cost to build with a team, across fourteen workstreams at market rates and timelines, lands between R$ 810,000 and R$ 1.16 million (roughly CAD 210,000 to 300,000).

### How it was built

- **Stack:** Ruby on Rails 8, PostgreSQL, Hotwire (Turbo + Stimulus), Solid Queue, Solid Cache, Propshaft.
- **Infra:** Heroku with automatic deploy on every merge, Cloudflare, Cloudflare R2 for PDFs, Resend for transactional email, CI with security analysis (Brakeman) on every pull request.
- **Method:** each workstream on its own branch, pull request and merge into `main`; TDD with a zero-failure baseline; service objects per domain; sensitive zones (payments, migrations, routes) protected by review rules.
- **AI as a method, not an assistant:** coding agents working in parallel, each on an isolated workstream, with written rules for permissions, review and delivery. Anything irreversible (deploys, money, emails to customers) always goes through my hands.

---

## Where this comes from

I have worked as a therapist for 26 years and am a certified analyst and teacher from the International Human Design School, in the United States. Alongside that, I run a brand agency whose core offer is visual identity built from Jungian archetypes, with clients in 27 countries across five continents. I have taught over 40,000 students.

I never finished a university degree, and I had never worked as a developer or shipped software to production. I did the **Le Wagon** bootcamp in March 2026. Both project ideas I pitched were chosen and built by the class, and I was later invited back to the school as a speaker at Alumni Night.

### What I do

- Brand strategy and communication systems
- End-to-end digital product, from idea to a working checkout
- Building software with AI, not as an assistant but as a method
- Communication in four languages, across different markets

English and French fluent · Portuguese native · Spanish advanced

---

<a id="em-portugues"></a>
## Em português

**Construí sozinho, em 6 meses, o sistema que opera o meu negócio.** Ruby on Rails · 4 idiomas · 11 domínios · 3 moedas · 6.222 testes automatizados.

Em dezembro de 2025 eu pedi orçamento a várias agências para construírem o meu sistema. Desisti de todas pelo mesmo motivo, e não era o preço: o conhecimento era meu, e eu teria que ensiná-lo em tempo integral ou entregá-lo. Em março de 2026 me matriculei na Le Wagon e resolvi fazer eu mesmo. Cem dias depois da primeira linha de código veio a primeira venda.

O código é privado: ele opera uma empresa real, com clientes reais, pagamentos reais e dados de pessoas. Esta página mostra o que ele faz e em que tamanho está. O gráfico de contribuições do meu perfil registra o trabalho dia a dia desde março de 2026.

**O que está no ar:** um ecossistema de quatro marcas num código só, em Ruby on Rails sobre PostgreSQL. Mapa de Human Design gratuito calculado com efeméride licenciada sobre 234 mil cidades; relatórios personalizados por IA, com fila, PDF e rede de segurança; análises ao vivo com agendamento; curso, assinatura e loja; Mercado Pago e Stripe, à vista e recorrente, com webhooks e reconciliação; quatro idiomas, onze domínios e três moedas; painel administrativo com financeiro, CRM, atendimento e marketing, integrado ao Google Ads e ao GA4; agente vendedor de IA no site.

**Em números:** primeiro commit em 25 de março de 2026 · 5.544 commits · 556 pull requests mergeados · 6.222 testes automatizados em 928 arquivos · cerca de 296 mil linhas de aplicação e 108 mil de teste · 83 models, 302 services, 143 controllers · mais de 4 mil mapas gerados em produção.

Construído sozinho, em seis meses, com inteligência artificial como par de programação. Uma estimativa do custo de construir o mesmo sistema com uma equipe, em catorze frentes e com prazos e taxas de mercado, fica entre R$ 810 mil e R$ 1,16 milhão.

**De onde isso vem:** sou terapeuta há 26 anos, analista e professor formado pela International Human Design School. Em paralelo, dirijo uma agência de marca cujo carro-chefe é a identidade visual a partir de arquétipos junguianos, com clientes em 27 países e cinco continentes. Já formei mais de 40 mil alunos. Não concluí graduação e nunca tinha trabalhado como programador nem colocado software em produção.

Português nativo · Inglês e francês fluentes · Espanhol avançado · Cidadania brasileira e canadense · Florianópolis, Brasil

**Aberto a oportunidades no Canadá · Brasil · Europa · Remoto**, freelance ou contratação.

<p align="center"><em>Figures as of 3 October 2026; tests updated on 2 December 2026. · Números de 3 de outubro de 2026; testes atualizados em 2 de dezembro de 2026.</em></p>
