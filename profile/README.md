<div align="center">

  <!-- Banner Customizado Ocean Teal (Light / Dark Mode) -->
  <a href="https://www.osfinance.com.br/" target="_blank">
    <picture>
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
      <img src="./assets/banner-dark.svg" width="100%" alt="Finance OS — Controle financeiro pessoal em Bento Grid Ocean Teal" />
    </picture>
  </a>

  <br/><br/>

  <p>
    <a href="https://www.osfinance.com.br/" target="_blank">
      <img src="https://img.shields.io/badge/Acessar_App-osfinance.com.br-156773?style=flat-square&logo=google-chrome&logoColor=white&labelColor=0D262E" alt="Acessar Finance OS" />
    </a>
    &nbsp;
    <a href="https://finance-sos.github.io/Finance-OS-LP/" target="_blank">
      <img src="https://img.shields.io/badge/Landing_Page-Preview_Interativo-059669?style=flat-square&logo=sparkles&logoColor=white&labelColor=0D262E" alt="Landing Page com Preview Interativo" />
    </a>
    &nbsp;
    <img src="https://img.shields.io/badge/Versão-v3.0.0-22A3A6?style=flat-square&labelColor=0D262E" alt="Versão v3.0.0" />
    &nbsp;
    <img src="https://img.shields.io/badge/Plataformas-Web_%C2%B7_PWA_%C2%B7_Android-38BDF8?style=flat-square&logo=android&logoColor=white&labelColor=0D262E" alt="Web, PWA e App Android Nativo" />
    &nbsp;
    <img src="https://img.shields.io/badge/Assistente-100%25_Local_%26_Offline-0EA5E9?style=flat-square&logo=dependabot&logoColor=white&labelColor=0D262E" alt="Assistente Financeiro 100% Local" />
    &nbsp;
    <img src="https://img.shields.io/badge/Segurança_%26_LGPD-40_Controles-10B981?style=flat-square&logo=shield&logoColor=white&labelColor=0D262E" alt="40 Controles de Segurança e LGPD" />
  </p>

  <!-- Banner de Comunidade: Visualizações, Estrelas e Seguidores -->
  <p>
    <a href="https://github.com/Finance-SOS" target="_blank">
      <img src="https://api.visitorbadge.io/api/visitors?path=https%3A%2F%2Fgithub.com%2FFinance-SOS&label=Visualiza%C3%A7%C3%B5es&countColor=%2322A3A6&labelColor=%230D262E&style=for-the-badge" alt="Visualizações do perfil Finance-SOS" />
    </a>
    &nbsp;
    <a href="https://github.com/orgs/Finance-SOS/repositories" target="_blank">
      <img src="https://img.shields.io/github/stars/Finance-SOS?style=for-the-badge&logo=github&logoColor=white&label=Estrelas&color=156773&labelColor=0D262E" alt="Total de estrelas na organização Finance-SOS" />
    </a>
    &nbsp;
    <a href="https://github.com/Finance-SOS" target="_blank">
      <img src="https://img.shields.io/github/followers/Finance-SOS?style=for-the-badge&logo=github&logoColor=white&label=Seguidores&color=059669&labelColor=0D262E" alt="Seguidores da organização Finance-SOS" />
    </a>
  </p>

</div>

---

### 💡 Sobre a Organização

A **Finance-SOS** é a organização por trás do **[Finance OS](https://www.osfinance.com.br/)** (*Finanças v3.0*) — uma plataforma fullstack (**Web, PWA e App Android nativo**) de controle financeiro pessoal construída com design **Ocean Teal Bento Grid**, **Assistente Financeiro 100% local** e foco absoluto em clareza, performance e privacidade.

Nosso objetivo é substituir planilhas complexas por uma experiência moderna, rápida e segura que acompanha sua rotina financeira em tempo real no computador e no celular — funcionando inclusive offline.

---

### ✨ Pilares do Finance OS v3.0

| Pilar | Destaques |
| :--- | :--- |
| **📊 Painel em Bento Grid & Caixa ao Vivo** | 4 KPIs em vidro fosco com sparklines, saldo real no cabeçalho somando meses anteriores (*carryover*), liquidação automática de receitas no vencimento, medidor radial de quitação/orçamento e evolução semestral. |
| **🤖 Assistente Financeiro 100% Local** | Chat interativo processado integralmente no dispositivo (zero API externa, privacidade total): responde sobre saldo, gastos, vencimentos, orçamentos e parcelamentos, **lança faturas/receitas por texto** com cartão de revisão, simula compras parceladas e gera dicas personalizadas. |
| **🧾 Faturas, Receitas, Compras & Metas** | Lançamentos à vista, fixos e parcelados até 240x com mapa de alívio mensal, importação de extratos **CSV e OFX** com detecção de duplicadas, ações em lote com *Desfazer (Undo)*, simulador de compras futuras e desafios de metas de economia. |
| **📱 App Android Nativo, PWA & Sync em Tempo Real** | Sincronização diferencial automática (**Desktop ↔ Mobile**) via `GET /api/sync` com retry por domínio, busca global (`Ctrl+K`), fila offline PWA e **App Android (Capacitor 9)** com bundle embarcado offline-first, Edge-to-Edge, feedback háptico, SplashScreen nativa e **Android Credential Manager** (sincronização de senhas Google). |
| **🎨 Personalização Completa** | Modo Claro (*Ice-Mist*) e Escuro (*Deep Ocean Slate*), 5 paletas oficiais (*Ocean Teal*, *Esmeralda*, *Azul Petróleo*, *Bordô*, *Ocre Dourado*) + seletor HEX livre, **8 avatares SVG** e Modo Privacidade em 1 clique. |
| **🛡️ Segurança & Conformidade LGPD** | **40 controles implementados**: JWT `HS256` com `tokenVersion` validado em banco, lockout atômico contra força bruta, criptografia **AES-256-GCM**, integração segura via Digital Asset Links, limpeza total de cache e histórico do chat ao sair, CSP/HSTS, sanitização anti-NoSQL Injection, exportação JSON e exclusão definitiva de conta. |

---

### 📦 Ecossistema & Repositórios

| Projeto | Descrição | Acesso |
| :--- | :--- | :---: |
| **🌐 Finance OS (Web, PWA & App Android)** | Aplicação principal em produção com autenticação (incl. Google Password Manager), **Assistente Financeiro 100% local**, sincronização multi-dispositivo, app Android nativo (Capacitor 9) e conformidade LGPD. | [osfinance.com.br](https://www.osfinance.com.br/) |
| **✨ Finance-OS-LP (Landing Page)** | Landing page institucional com **Preview Interativo** da v3.0 (incluindo o Assistente Local), motor de temas ao vivo, visão dos 40 controles de segurança e FAQ. | [Deploy](https://finance-sos.github.io/Finance-OS-LP/) &bull; [Código](https://github.com/Finance-SOS/Finance-OS-LP) |
| **⚙️ `.github` (Perfil da Organização)** | Repositório especial da organização contendo o perfil público, identidade visual e documentos compartilhados. | [Repositório](https://github.com/Finance-SOS/.github) |

---

### 🛠️ Stack Tecnológica

<div align="center">

| Camada | Tecnologias |
| :--- | :--- |
| **Front-end, PWA & Mobile** | <picture><source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=react%2Cts%2Cvite%2Ctailwind%2Candroid%2Cgradle&theme=light" /><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react%2Cts%2Cvite%2Ctailwind%2Candroid%2Cgradle&theme=dark" /><img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind,android,gradle&theme=dark" alt="Front-end, PWA e Mobile Android" /></picture> |
| **Back-end, Dados & Deploy** | <picture><source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=nodejs%2Cexpress%2Cmongodb%2Cvercel%2Cvitest%2Cgithubactions&theme=light" /><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=nodejs%2Cexpress%2Cmongodb%2Cvercel%2Cvitest%2Cgithubactions&theme=dark" /><img src="https://skillicons.dev/icons?i=nodejs,express,mongodb,vercel,vitest,githubactions&theme=dark" alt="Back-end, Dados e Deploy" /></picture> |

</div>

- **Arquitetura unificada:** uma única camada de serviços, validação, criptografia e modelos compartilhada entre o servidor **Express 5** e as **12 funções serverless na Vercel**.
- **Mobile nativo & automação:** app **Android (Capacitor 9)** com bundle embarcado offline-first, integração ao **Android Credential Manager**, otimização **R8** e builds/releases automatizados com `SHA256SUMS.txt` via GitHub Actions.
- **Qualidade contínua:** TypeScript `strict: true`, suíte automatizada com **Vitest (27 arquivos / 172 testes)** e pipeline de CI com auditoria periódica de vulnerabilidades (`0 vulnerabilities`).

---

### 🔐 Segurança & Privacidade

Levamos a proteção dos dados financeiros a sério. Caso encontre qualquer vulnerabilidade ou questão de segurança em algum projeto da organização:

- **Não abra uma issue pública** contendo detalhes exploráveis.
- Reporte de forma privada via **GitHub Security Advisories** no respectivo repositório ou pelos canais oficiais disponíveis em [osfinance.com.br/privacidade](https://www.osfinance.com.br/privacidade).

---

### 📬 Acesso Rápido & Contato

<div align="center">
  <br/>
  <a href="https://www.osfinance.com.br/" target="_blank">
    <img src="https://img.shields.io/badge/Acessar_Finance_OS-156773?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Acessar Finance OS" />
  </a>
  &nbsp;&nbsp;
  <a href="https://finance-sos.github.io/Finance-OS-LP/" target="_blank">
    <img src="https://img.shields.io/badge/Testar_Preview_Interativo-059669?style=for-the-badge&logo=sparkles&logoColor=white" alt="Testar Preview Interativo" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/rafaelmm16" target="_blank">
    <img src="https://img.shields.io/badge/Mantido_por_%40rafaelmm16-0D262E?style=for-the-badge&logo=github&logoColor=white" alt="Mantido por rafaelmm16" />
  </a>
  <br/><br/>
  <sub>Feito com foco em clareza, segurança e simplicidade · <strong>Finance OS</strong></sub>
</div>
