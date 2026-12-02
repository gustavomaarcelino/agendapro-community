# 📅 AgendaPro Community — Sistema de Gestão e Agendamento Inteligente

> **Status:** Online (Produção v1.0) | **Hospedagem:** GitHub Pages | **Alinhamento:** ONU ODS 8 (Trabalho Decente)

Aplicação web responsiva (SPA) desenvolvida como **Minimum Viable Product (MVP)** para otimizar o controle de atendimentos, agendamentos e indicadores operacionais de pequenos empreendimentos e serviços comunitários locais.

🔗 **Acesse a aplicação em produção:**  
👉 https://github.io

---

## 🎯 Problema Solucionado e Impacto Social (ODS 8)

Pequenos prestadores de serviços e centros de atendimento comunitário frequentemente dependem de anotações manuais ou planilhas isoladas, resultando em conflitos de horários, perda de registros e retrabalho administrativo.

Alinhado ao **Objetivo de Desenvolvimento Sustentável 8 (Trabalho Decente e Crescimento Econômico)** da ONU, o **AgendaPro Community** centraliza toda a fila de atendimentos em uma única tela intuitiva, reduzindo o tempo médio de registro de **~5 minutos para 32 segundos** e eliminando falhas de agendamento sem custos de servidor.

---

## ✨ Funcionalidades Principais

* **HU01 — Registro de Novos Agendamentos:** Cadastro rápido com seleção padronizada de serviços, validação obrigatória de campos e gravação imediata.
* **HU02 — Gestão da Fila de Atendimentos:** Listagem dinâmica em tempo real com formatação de data/hora, etiquetas visuais de status (`Agendado` / `Concluído`) e ações rápidas de conclusão ou exclusão.
* **HU03 — Painel de Indicadores (KPIs) e Telemetria:** Contadores automáticos de atendimentos totais, pendentes, concluídos e sessões acessadas, além de monitoramento de desempenho em milissegundos via `Performance API`.
* **Privacidade by Design (LGPD):** Coleta estritamente necessária de dados e armazenamento local isolado no navegador via `localStorage`, evitando exposição de dados sensíveis em servidores de terceiros.

---

## 🛠️ Tecnologias Utilizadas

* **Front-end:** HTML5 Semântico, CSS3 (Grid, Flexbox e Variáveis CSS) e JavaScript (ES6+)
* **Persistência e Métricas:** Web Storage API (`localStorage`) e `Performance API`
* **Versionamento e CI/CD:** Git, GitHub, GitHub Actions (`pages-build-deployment`) e GitHub Pages

---

## 📂 Estrutura do Projeto

```text
agendapro-community/
├── README.md
└── sistema-gestao-agendamento/
    └── index.html
```

---

## 👨‍💻 Autor

Desenvolvido por **Gustavo Marcelino** — Curso Superior de Tecnologia em **Análise e Desenvolvimento de Sistemas** (2026/2).
