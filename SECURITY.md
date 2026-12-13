# Política de Segurança — Organização Finance-SOS

Esta política aplica-se a todos os repositórios mantidos pela organização **Finance-SOS**, incluindo o **[Finance OS](https://www.osfinance.com.br/)** e a **Finance-OS-LP**.

## 1. Versões Suportadas

| Versão | Status de Segurança |
| :--- | :--- |
| `3.0.x` | Suportada ativamente |
| `< 3.0.0` | Sem suporte — atualize para a versão mais recente |

## 2. Como Reportar uma Vulnerabilidade

Caso encontre qualquer falha de segurança (autenticação, controle de acesso, XSS, NoSQL injection, vazamento de dados, CORS/CSP ou exposição de segredos):

- **Não abra uma issue pública** contendo detalhes exploráveis.
- Reporte de forma privada utilizando **GitHub Security Advisories** no respectivo repositório ou pelos canais oficiais em [osfinance.com.br/privacidade](https://www.osfinance.com.br/privacidade).
- Inclua na mensagem: descrição da vulnerabilidade, passos mínimos de reprodução, impacto estimado e, se possível, sugestão de mitigação.

## 3. Prazos de Resposta (SLA por Severidade)

| Severidade | Confirmação Inicial | Mitigação / Correção Alvo |
| :--- | :--- | :--- |
| **Crítica** (CVSS 9.0–10.0) | Até 12 horas | Até 24 horas |
| **Alta** (CVSS 7.0–8.9) | Até 24 horas | Até 72 horas |
| **Média** (CVSS 4.0–6.9) | Até 3 dias úteis | Até 14 dias |
| **Baixa** (CVSS 0.1–3.9) | Até 5 dias úteis | Próximo ciclo de release |

## 4. Conformidade & Notificação de Incidentes (LGPD)

Em caso de incidente de segurança com risco ou dano relevante aos titulares de dados pessoais, seguimos a **LGPD (Lei nº 13.709/2018)** e a **Resolução CD/ANPD nº 15/2024**, com contenção imediata (rotação de segredos e revogação global de sessões via `tokenVersion`) e comunicação à ANPD e aos titulares em até **3 (três) dias úteis**.
