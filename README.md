<div align="center">

<img src="assets/images/logo.svg" alt="HM Softwares" height="56">

# HM Softwares | Portfólio de Kauã Hiro

**Sites, sistemas e automações sob medida para empresas venderem mais e trabalharem menos.**

[![Deploy](https://github.com/kaua-hiro/portifolio-hm/actions/workflows/deploy.yml/badge.svg)](https://github.com/kaua-hiro/portifolio-hm/actions/workflows/deploy.yml)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?logo=githubpages&logoColor=white)

### [Acessar o site →](https://kaua-hiro.github.io/portifolio-hm/)

<img src=".github/assets/preview.webp" alt="Prévia do topo do site" width="820">

</div>

---

## Sobre

Página de vendas pensada para **quem não é da área de tecnologia**: linguagem simples, foco no resultado para o negócio e um único objetivo, levar o visitante até uma conversa no WhatsApp.

- **Site estático**, sem dependências de build e sem backend
- **Carregamento rápido**: imagens em WebP, fontes `woff2` locais, mídia com `lazy loading`
- **Responsivo** do celular (375 px) ao desktop
- **SEO e compartilhamento**: meta tags, Open Graph, dados estruturados (JSON-LD), `sitemap.xml` e `robots.txt`
- **Acessibilidade**: textos alternativos, `aria-label` nos controles e suporte a `prefers-reduced-motion`

## Seções da página

| Seção | Objetivo |
| --- | --- |
| **Início** | Proposta de valor e chamada principal para o WhatsApp |
| **Clientes** | Prova social com marcas atendidas |
| **Projetos** | Vitrine com trabalhos entregues |
| **Serviços** | Sites, redesign, lojas virtuais, sistemas e automações |
| **Sobre** | Quem está por trás do trabalho e números de experiência |
| **Dúvidas** | Respostas para as objeções mais comuns antes do orçamento |
| **Contato** | WhatsApp e Instagram |

## Estrutura do projeto

```text
portifolio-hm/
├── .github/
│   ├── assets/               # Imagens do README
│   └── workflows/
│       └── deploy.yml        # Deploy automático no GitHub Pages
├── assets/
│   ├── css/                  # Estilos (minificados)
│   ├── fonts/                # Fontes locais (woff2)
│   ├── images/
│   │   ├── clientes/         # Logos de clientes
│   │   └── projetos/         # Capturas dos projetos
│   ├── js/                   # Scripts e animações (minificados)
│   └── videos/               # Vídeos de demonstração
├── 404.html                  # Página de erro personalizada
├── index.html                # Página principal
├── robots.txt
├── sitemap.xml
├── .editorconfig
├── .gitignore
├── .nojekyll
├── LICENSE
└── README.md
```

## Rodar localmente

Por ser um site estático, basta servir a pasta com qualquer servidor HTTP:

```bash
# Python
python -m http.server 5500

# ou Node.js
npx http-server -p 5500
```

Depois abra `http://localhost:5500`. No VS Code, a extensão **Live Server** (botão *Go Live*) faz o mesmo.

## Deploy

Todo `push` na branch `main` dispara o workflow [`deploy.yml`](.github/workflows/deploy.yml), que monta o artefato do site e publica no **GitHub Pages** usando as actions oficiais (`configure-pages`, `upload-pages-artifact` e `deploy-pages`).

> Configuração necessária uma única vez: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Contato

- **WhatsApp:** [(11) 96924-0574](https://wa.me/5511969240574)
- **Instagram:** [@hmsoftwares.dev](https://www.instagram.com/hmsoftwares.dev/)
- **LinkedIn:** [kauamizumoto](https://www.linkedin.com/in/kauamizumoto/)

## Licença

© 2026 Kauã Hiro Mizumoto, HM Softwares. Todos os direitos reservados. Veja [LICENSE](LICENSE).
