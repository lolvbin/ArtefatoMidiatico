# Processos de Testes de Software para o Desenvolvimento Web: Conceitos Básicos sobre Segurança dos Dados

> Repositório oficial do manuscrito acadêmico, documentação de Engenharia de Software e artefato interativo desenvolvido para a Unidade Curricular de **Projeto e Engenharia de Software (PES / UC HUB)** do **Centro Universitário UNA — Campus Betim**.

---

## 📌 Visão Geral do Projeto

Este projeto investiga a aplicação sinérgica de ferramentas de **Teste Estático de Segurança de Aplicações (SAST)** e **Teste Dinâmico de Segurança de Aplicações (DAST)** ao longo do **Ciclo de Vida de Desenvolvimento Seguro (CVDS)**. O foco central reside na mitigação de falhas críticas mapeadas no padrão internacional **OWASP Top 10** — tais como *SQL Injection* (SQLi), *Cross-Site Scripting* (XSS Refletido, Armazenado e DOM-based), *Sequestro de Sessão* e *Quebra de Controle de Acesso*.

A pesquisa comprova que nenhuma ferramenta automatizada é autossuficiente isoladamente: enquanto o **SAST** (*SonarQube*) atua precocemente na fase de codificação (*Shift-Left*), o **DAST** (*OWASP ZAP*) valida a explorabilidade real em tempo de execução (*runtime*), sustentando a arquitetura de **Confiança Zero (Zero Trust)**.

---

## 🎨 Artefatos do Projeto & Links Oficiais

* 🔗 **Repositório Oficial no GitHub:** https://github.com/lolvbin/ArtefatoMidiatico
* 🌐 **Página Web do Projeto (GitHub Pages):** https://lolvbin.github.io/ArtefatoMidiatico/
* 🎮 **Simulador Vulnerável vs. Protegido (Figma):** https://www.figma.com/proto/MV4X1ANFFYuwt0aEzZkyZk/Simulador-Vulenr%C3%A1vel-x-Protegido?node-id=6-18&starting-point-node-id=6%3A18&t=GYBygxM1BuEB1bXx-1
* 📄 **Manuscrito Acadêmico Final:** `docs/artigo_seguranca_web-v13.pdf` (e versão `.docx`)
* 📊 **Infográfico Modular de Defesa Cibernética:** `artefatos/infografico/Horizontal_Infografico.pdf`
* 🖼️ **Banner Oficial ExpoUNA (90×120 cm):** `artefatos/banner-expouna/banner_A3_artigo-finalized.pdf`
* 🎬 **Vídeo Demonstrativo (QR Code):** Vídeo interativo de 3m25s narrado via IA (ElevenLabs) e editado no CapCut. Roteiro e QR Code em `media/`.

---

## 💻 Simulador Vulnerável vs. Protegido

Para tornar tangível a mecânica dos ataques e a efetividade das contramedidas, a squad desenvolveu o **Simulador Vulnerável vs. Protegido** no Figma, organizado em 3 colunas horizontais paralelas:

1. **Interface da Aplicação:** Simula um portal web fictício com botões de injeção direta de payloads em 1 clique (`⚡ Injetar Payload`, `💉 Injetar Script`).
2. **Raio-X Técnico (DevSecOps):** Painel inspecionador que compara o diagnóstico do SAST (código-fonte) e DAST (runtime) em tempo real.
3. **Diagnóstico & Contramedidas:** Alterna entre os cards de risco (modo vulnerável) e as diretrizes técnicas em código (modo protegido com Prepared Statements, sanitização e flags `HttpOnly/Secure`).

---

## 🛠️ Especificação de Engenharia de Software

### Requisitos Funcionais (RF) e Não-Funcionais (RNF)

| Código | Tipo | Descrição Detalhada do Requisito |
| :---: | :---: | :--- |
| **RF01** | Funcional | Permitir a seleção da vulnerabilidade a ser analisada (SQLi, XSS, Sessão e Controle de Acesso). |
| **RF02** | Funcional | Apresentar o nível de teste indicado (Unidade, Integração ou Sistema) para a vulnerabilidade selecionada. |
| **RF03** | Funcional | Apresentar a abordagem/ferramenta de segurança recomendada (SAST vs. DAST, SonarQube, OWASP ZAP). |
| **RF04** | Funcional | Exibir as etapas do processo de teste e o fluxo de execução na esteira de CI/CD. |
| **RF05** | Funcional | Permitir o registro e a visualização do resultado da análise realizada (Logs de erro vs. Sanitização). |
| **RF06** | Funcional | Apresentar recomendações de prevenção em código (Prepared Statements, Encoding e Cookie Flags). |
| **RF07** | Funcional | Permitir a consulta das vulnerabilidades mapeadas por meio de navegação interativa. |
| **RNF01** | Não-Funcional | Possuir interface simples, intuitiva e responsiva para usuários e avaliadores. |
| **RNF02** | Não-Funcional | Ser compatível com navegadores web modernos (Chrome, Firefox, Edge, Safari). |
| **RNF03** | Não-Funcional | Possuir interface responsiva para diferentes dispositivos e resoluções de tela. |
| **RNF04** | Não-Funcional | Apresentar as informações de forma clara, organizada e visualmente acessível. |
| **RNF05** | Não-Funcional | Possuir bom desempenho no carregamento e transições instantâneas entre ambientes. |
| **RNF06** | Não-Funcional | Utilizar tecnologias web de ampla compatibilidade (HTML, CSS, JavaScript, Figma Prototypes). |
| **RNF07** | Não-Funcional | Manter a relação estruturada entre vulnerabilidade, nível de teste, abordagem automatizada e prevenção. |

### Modelagem UML
* **Casos de Uso:** Mapeia a interação entre os atores (Desenvolvedor/Avaliador) e os casos Autenticar Usuário, Selecionar Módulo de Vulnerabilidade, Injetar Payload/Script, Alternar Modo Vulnerável/Protegido e Consultar Diagnóstico de Raio-X Técnico.
* **Diagrama de Classes:** Modela as entidades orientadas a objetos (`Usuario`, `Sessao`, `SecurityFilter`, `AuditEngine`, `DatabaseManager`).

---

## 📊 Matriz Mapeada de Vulnerabilidades OWASP (Tabela 1)

| Risco | Vulnerabilidade (OWASP Top 10) | Nível de Teste (CVDS) | Abordagem & Ferramentas | Diretriz Técnica de Prevenção |
| :---: | :--- | :---: | :---: | :--- |
| **(1)** | **SQL Injection (SQLi)** | Unidade (*Server-Side*) / Integração | **DAST** (validação dinâmica) + **SAST** (padrões no código) | APIs parametrizadas (*Prepared Statements*), procedimentos armazenados e validação estrita no servidor |
| **(2)** | **XSS Refletido & Armazenado** | Unidade (*Client-Side*) / Sistema | **SAST** (varredura de saídas) + **DAST** (envio de payloads) | Sanitização contextual das saídas HTML/JavaScript, codificação de entradas e frameworks atualizados |
| **(3)** | **DOM-Based XSS** | Unidade (*Client-Side*) | **SAST** especializado (fluxo *sources* ➔ *sinks*) | Sanitização dinâmica no cliente, remoção de funções inseguras como `eval()` e frameworks de UI |
| **(4)** | **Sequestro de Sessão** | Sistema / Configuração | **DAST** (validação de cabeçalhos) + **SAST** (verificação de flags) | Flags `HttpOnly`, `Secure` e `SameSite` nos cookies e expiração curta de tokens |
| **(5)** | **Quebra de Controle de Acesso** | Integração / Regras de Negócio | **SAST** (mapeamento de rotas) + **DAST** baseado em papéis | Autorização centralizada no servidor, menor privilégio e negação por padrão (*Deny-by-Default*) |

---

## 📍 Rastreabilidade dos Pontos de Verificação (PVs)

| Etapa | Ponto de Verificação (PV) | Descrição / Entregável Produzido | Status / Localização |
| :---: | :--- | :--- | :---: |
| **P1** | **PV1.1 a PV1.4** | Integrantes, Objetivos, Justificativa, Mapa Conceitual e Problema 5W1H. | Concluído (`Cabeçalho, Seções 1 e 4`) |
| **P2** | **PV2.1 a PV2.5** | Requisitos RF/RNF, Diagramas UML, Protótipo Figma, Kanban, SWOT e Canvas. | Concluído (`Seções 5 e 6`) |
| **PF** | **PV3.1 e PV3.2** | Repositório GitHub e Declaração de Transparência de Inteligência Artificial. | Concluído (`Seções 6 e 8`) |

---

## 🤖 Declaração de Transparência e Uso de IA

Em atendimento às diretrizes institucionais e aos princípios de integridade acadêmica, os autores declaram que o desenvolvimento deste manuscrito contou com o suporte de ferramentas de Inteligência Artificial Generativa para auxílio na revisão gramatical, tradução do *Abstract* e normatização ABNT (NBR 10520:2023 e NBR 6023:2018). Todos os dados, fundamentações teóricas e a construção do simulador foram concebidos e validados pela squad.

---

## 📂 Estrutura Recomendada do Repositório

```text
.
├── README.md                            # Documentação principal do repositório
├── LICENSE                              # Licença MIT
├── docs/                                # Documentação e Manuscrito Acadêmico
│   ├── artigo_seguranca_web-v13.pdf    # Artigo Final em PDF
│   ├── artigo_seguranca_web-v13.docx   # Artigo Final editável em Word
│   ├── relatorio_final_uchub.docx       # Relatório da UC HUB preenchido
│   ├── canvas_uchub.docx                # Canvas do Projeto UC HUB
│   └── pre_projeto_uchub.docx           # Documento do Pré-Projeto
├── artefatos/                           # Artefatos Midiáticos e Visuais
│   ├── simulador-figma/                 # Protótipo no Figma
│   │   └── tela_simulador.png           # Captura da Interface (Figura 2)
│   ├── infografico/                     # Infográfico Modular de Defesa
│   │   └── Horizontal_Infografico.pdf   # Infográfico em PDF (3 colunas)
│   └── banner-expouna/                  # Banner de Exposição (90x120cm)
│       └── banner_A3_artigo-finalized.pdf # Poster impresso com QR Code
├── engenharia-software/                 # Diagramas UML e Especificação
│   ├── requisitos_funcionais_e_nao.png  # Tabela de Requisitos (RF/RNF)
│   ├── Diagrama_CasoDeUso.pdf           # Diagrama de Casos de Uso UML
│   └── Diagrama_de_Classe.pdf           # Diagrama de Classes UML
├── media/                               # Recursos Multimídia e Demonstração
│   ├── script_narracao_elevenlabs.txt   # Roteiro de narração por IA (3m25s)
│   └── qr_code_video.png                # Imagem do QR Code funcional
└── checkpoints/                         # Evidências dos Pontos de Verificação
    ├── Pontos_Verificação_P1.png        # Checkpoint P1
    ├── Pontos_Verificação_P2.png        # Checkpoint P2
    ├── Pontos_de_Verificação_PF.png     # Checkpoint PF
    └── print_kanban_atualizado.png      # Quadro Kanban Final
```

---

## 👥 Squad de Desenvolvimento & Autoria

| Nome Completo | Curso | E-mail Institucional |
| :--- | :---: | :--- |
| **Vitor Lobo de Faria Ribeiro** | Análise e Dev. de Sistemas | `326116898@ulife.com.br` |
| **Anna Clara dos Santos Nascimento** | Ciência da Computação | `326117021@ulife.com.br` |
| **Lucas da Cruz Dias** | Análise e Dev. de Sistemas | `326118818@ulife.com.br` |
| **Cleyton Fernandes Martins** | Análise e Dev. de Sistemas | `326119164@ulife.com.br` |

* **Professor Orientador:** Prof. Junio Soares Dias
* **Instituição:** Centro Universitário UNA — **Campus Betim** / Ânima Hub

---

## 📜 Licença

Este projeto está sob a licença MIT.
