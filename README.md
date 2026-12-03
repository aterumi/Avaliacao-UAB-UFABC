# Avaliação Institucional — Cursos UAB/UFABC

Painel interativo e automatizado de monitoramento da autoavaliação discente dos cursos ofertados no âmbito do sistema **Universidade Aberta do Brasil (UAB)** na **Universidade Federal do ABC (UFABC)**.

O instrumento de coleta e os indicadores analíticos foram estruturados em conformidade com os **Referenciais de Qualidade para Educação Superior a Distância (MEC)**, subsidiando o planejamento acadêmico-administrativo da coordenação geral, coordenações de curso e polos de apoio presencial.

---

## 🔗 Acesso ao Painel

* **Dashboard Interativo:** `https://aterumi.github.io/Avaliacao-UAB-UFABC/dashboard.html`

---

## 📊 Estrutura Metodológica e Índices Sintéticos (MEC)

O questionário discente é composto por **24 questões** (identificação institucional de curso/polo, 18 itens avaliativos em escala Likert de 1 a 5, 1 indicador de satisfação global, 1 indicador de permanência/risco de evasão e 2 questões abertas qualitativas).

A partir das respostas coletadas, o painel calcula automaticamente **6 índices sintéticos** (escala de 1,0 a 5,0, com meta institucional estabelecida em **4,0**):

| Sigla | Índice Sintético | Questões Agrupadas | Dimensão dos Referenciais de Qualidade (MEC) |
| :--- | :--- | :--- | :--- |
| **ICC** | Índice de Concepção e Currículo | Q4, Q5 | Concepção de educação e currículo no processo de ensino e aprendizagem |
| **ISC** | Índice de Sistemas de Comunicação | Q6, Q7, Q8 | Sistemas de comunicação e interação no AVA (Moodle) |
| **IMD** | Índice de Material Didático | Q9, Q10 | Material didático (linguagem, diversidade de mídias e acessibilidade) |
| **IAV** | Índice de Avaliação da Aprendizagem | Q11, Q12 | Avaliação formativa e devolutivas (feedbacks) |
| **IEM** | Índice de Equipe Multidisciplinar | Q13, Q14, Q15, Q16 | Atuação docente, tutoria a distância, tutoria presencial e suporte técnico |
| **IIG** | Índice de Infraestrutura e Gestão | Q17, Q18, Q19, Q20 | Infraestrutura física/tecnológica do polo e gestão acadêmico-administrativa |

### Indicadores Complementares
* **Satisfação Global (Q21):** Avaliação geral da qualidade do curso (escala de 1 a 5).
* **Diagnóstico de Permanência (Q22):** Mapeamento percentual de intenção e fatores de risco de evasão.
* **Voz do Estudante (Q23 e Q24):** Síntese pesquisável de relatos qualitativos sobre pontos fortes e sugestões de melhoria por curso e polo.

---

## ⚙️ Arquitetura e Automação

O projeto opera em fluxo contínuo (*serverless*), sem necessidade de servidor dedicado:

1. **Coleta (Google Forms & Google Sheets):** Formulário anônimo (sem coleta de e-mail ou RA) vinculado diretamente a uma planilha Google Sheets de 25 colunas (carimbo de data/hora + 24 questões).
2. **Processamento e Visualização (Quarto + R):** O script `dashboard.qmd` realiza a autenticação não interativa via conta de serviço (`googlesheets4`), trata respostas não aplicáveis (`NA`), calcula os 6 índices sintéticos e gera visualizações interativas com `plotly` e `DT`.
3. **Publicação Contínua (GitHub Actions + GitHub Pages):** O workflow `.github/workflows/publish.yml` recompila e publica o dashboard automaticamente a cada atualização no repositório (`push` na branch `main`), diariamente às **06h00 (horário de Brasília)** via agendamento (`cron`), ou sob demanda via `workflow_dispatch`.

---

## 📁 Organização do Repositório

```text
Avaliacao-UAB-UFABC/
├── .github/
│   └── workflows/
│       └── publish.yml     # Pipeline CI/CD de compilação e deploy no GitHub Pages
├── _quarto.yml             # Configurações do projeto e tema visual do Quarto
├── dashboard.qmd           # Código-fonte ETL em R e layout do dashboard interativo
├── .gitignore              # Exclusão de arquivos temporários e credenciais locais
├── LICENSE                 # Licença CC0-1.0
└── README.md               # Documentação técnica e metodológica
```

---

## 🔐 Configuração de Credenciais (GitHub Secrets)

Para que o GitHub Actions acesse a planilha de respostas com segurança, duas variáveis estão configuradas em **Settings > Secrets and variables > Actions**:

* `GS4_SERVICE_ACCOUNT`: Chave JSON da conta de serviço do Google Cloud (com permissão de **Leitor** na planilha).
* `GS4_SHEET_URL`: URL completa da planilha do Google Sheets vinculada ao formulário.

---

## 📄 Licença

Este repositório é distribuído sob a licença **CC0 1.0 Universal** — consulte o arquivo [LICENSE](LICENSE) para mais detalhes.