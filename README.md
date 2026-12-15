<div align="center">

<a href="https://ddouglss.github.io/roadmap-ia/"><img src="docs/banner.png" alt="Roadmap de certificações e credenciais gratuitas de IA e Machine Learning" width="100%"></a>

# Roadmap de certificações gratuitas de IA

**O mapa honesto do que é certificação com exame, o que é credencial prática e o que é certificado de curso, em IA e Machine Learning, sem gastar nada.**

[![Site no ar](https://img.shields.io/badge/site-ddouglss.github.io%2Froadmap--ia-4cc38a?style=for-the-badge&labelColor=1a1a1a)](https://ddouglss.github.io/roadmap-ia/)
[![Instagram](https://img.shields.io/badge/instagram-@dev__douglass-e1306c?style=for-the-badge&labelColor=1a1a1a&logo=instagram&logoColor=white)](https://www.instagram.com/dev_douglass/)

![Verificado em](https://img.shields.io/badge/verificado-dez%2F2026-4cc38a?labelColor=1a1a1a)
![Custo](https://img.shields.io/badge/custo-R%24%200-4cc38a?labelColor=1a1a1a)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-bdbab4?labelColor=1a1a1a)
![PRs bem-vindos](https://img.shields.io/badge/PRs-bem--vindos-4cc38a?labelColor=1a1a1a)

[**Abrir o site**](https://ddouglss.github.io/roadmap-ia/) · [Sugerir uma credencial](https://github.com/ddouglss/roadmap-ia/issues/new?template=nova-credencial.yml) · [Avisar link quebrado](https://github.com/ddouglss/roadmap-ia/issues/new?template=link-quebrado.yml) · [Como contribuir](CONTRIBUTING.md)

</div>

---

## Sumário

- [Por que este roadmap existe](#por-que-este-roadmap-existe)
- [Os três níveis](#os-três-níveis)
- [Todas as credenciais](#todas-as-credenciais)
- [Trilha sugerida](#trilha-sugerida)
- [O site](#o-site)
- [Rodar localmente](#rodar-localmente)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Como contribuir](#como-contribuir)
- [Avisos honestos](#avisos-honestos)
- [Autor](#autor)

## Por que este roadmap existe

Nem tudo que tem "certificado" no nome é certificação. Curso concluído, badge de lab e certificação com prova oficial são coisas bem diferentes, e misturar as três é o que transforma um currículo honesto em um currículo inflado.

Este projeto separa cada credencial gratuita de IA e ML **pelo que ela realmente é**, com o link oficial de cada uma e uma ordem prática para estudar.

## Os três níveis

| Nível | O que é | Força no currículo | Quantas aqui |
| :---: | --- | :---: | :---: |
| **1** | **Certificação com exame**: prova oficial, credencial verificável e validade definida | 🟩🟩🟩 | 2 |
| **2** | **Credencial prática**: você executa uma tarefa real num lab e é avaliado nela | 🟩🟩⬜ | 4 |
| **3** | **Certificado de curso ou badge**: concluiu o curso e passou nos quizzes | 🟩⬜⬜ | 5 |

## Todas as credenciais

### Nível 1: certificações gratuitas com exame

| Credencial | Detalhes | Link |
| --- | --- | --- |
| **Oracle OCI AI Foundations Associate** `1Z0-1122-26` | Fundamentos de IA, ML e IA generativa na OCI. Exame online de 60 min, válida por 24 meses. | [Oracle MyLearn](https://mylearn.oracle.com) |
| **Oracle Agentic AI Foundations Associate** `1Z0-1157-26` | Agentes, LangChain, MCP, OpenAI Agents SDK e agentes na OCI. 40 questões, 60 min, aprovação com 65%. | [Oracle Education](https://education.oracle.com/agentic-ai-foundations-associate/pexam_1Z0-1157-26) |

### Nível 2: credenciais práticas gratuitas (lab avaliado)

| Credencial | Detalhes | Link |
| --- | --- | --- |
| **Microsoft Applied Skills** | Labs de 30 a 45 min com tarefas avaliadas, por exemplo agentes e apps de IA generativa. O catálogo muda: confira antes. | [Microsoft Learn](https://learn.microsoft.com) |
| **AWS Microcredentials** | Badges a partir de labs avaliados, incluindo IA generativa e agentes. | [AWS Skill Builder](https://skillbuilder.aws) |
| **Google Skills: skill badges** | Challenge labs como *Prompt Design in Vertex AI*, com créditos mensais gratuitos. Antigo Cloud Skills Boost. | [Google Skills](https://www.skills.google) |
| **Databricks Generative AI Fundamentals** | Curso de cerca de 1h e quiz de acreditação de cerca de 20 min (80% para passar), com badge verificável. | [Databricks](https://www.databricks.com/learn/training) |

### Nível 3: cursos gratuitos com certificado

| Curso | Detalhes | Link |
| --- | --- | --- |
| **IBM SkillsBuild AI Fundamentals** | Badge Credly. ML, redes neurais, NLP, visão computacional, LLMs, agentes e ética. Em português. | [SkillsBuild](https://skillsbuild.org) |
| **Cisco: Introdução à IA Moderna** | 6h online, certificado e distintivo digital. Via ACATE, inscrições até 30/12/2026. | [NetAcad](https://www.netacad.com/courses/introduction-to-modern-ai) |
| **Anthropic Academy** | Cursos sobre Claude, API, MCP e Claude Code, com certificado de conclusão. | [anthropic.com/learn](https://www.anthropic.com/learn) |
| **Kaggle Learn e Hugging Face** | Microcursos práticos de ML, deep learning e NLP, com certificados. | [Kaggle](https://www.kaggle.com/learn) · [Hugging Face](https://huggingface.co/learn) |
| **Elements of AI** | O clássico curso de fundamentos da Universidade de Helsinque. | [elementsofai.com](https://www.elementsofai.com) |

> [!WARNING]
> A certificação técnica de IA da Cisco (**AI Technical Practitioner, 810-110**) é **paga**: US$ 150. O curso gratuito acima é certificado de conclusão, não essa certificação.

## Trilha sugerida

Uma ordem prática para sair do zero e chegar a projetos com agentes, sem gastar nada no caminho.

```mermaid
flowchart LR
    A([Início]) --> B["1. Fundamentos<br/>IBM SkillsBuild ou Elements of AI"]
    B --> C["2. Primeira certificação<br/>Oracle OCI AI Foundations"]
    C --> D["3. Agentes<br/>Oracle Agentic AI + Microsoft Applied Skills"]
    D --> E["4. Prática em nuvem<br/>Google Skills ou AWS"]
    E --> F["5. Especialização<br/>Databricks GenAI + RAG e MCP"]
    F --> G([Destino: projeto real])

    classDef stop fill:#2a2a2a,stroke:#4cc38a,color:#f8f7f7
    classDef goal fill:#4cc38a,stroke:#4cc38a,color:#12241a
    class B,C,D,E,F stop
    class A,G goal
```

| Passo | Foco | O que fazer | Tempo |
| :---: | --- | --- | --- |
| 1 | Fundamentos | IBM SkillsBuild AI Fundamentals **ou** Elements of AI | cerca de 1 semana |
| 2 | Primeira certificação | Oracle OCI AI Foundations, com exame gratuito | nível 1 |
| 3 | Agentes | Oracle Agentic AI Foundations **e** Microsoft Applied Skills de agentes | nível 1 e 2 |
| 4 | Prática em nuvem | Google Skills **ou** AWS microcredentials, conforme a nuvem que você usa | nível 2 |
| 5 | Especialização | Databricks GenAI Fundamentals e projetos próprios com RAG e MCP | nível 2 e projeto |

## O site

O roadmap virou um site interativo, com cara de terminal, que funciona no computador e no celular.

<p align="center"><img src="docs/hero.png" alt="Abertura do site com o título, os três níveis e o avatar apontando" width="90%"></p>

### Mapa da trilha com avatar

Cada parada é um passo da trilha. Marque **concluí** nos cards e o avatar caminha pela estrada até a próxima parada, até chegar ao destino: projeto real.

<p align="center"><img src="docs/mapa.png" alt="Mapa da trilha com o avatar entre as paradas, estrada percorrida em verde" width="90%"></p>

### Cards por nível e progresso salvo

Cada credencial tem um card com o que cobre, o formato, os avisos importantes e o link oficial. O progresso aparece no topo da página e fica salvo no seu navegador.

<p align="center"><img src="docs/niveis.png" alt="Cards das credenciais práticas do nível 2" width="90%"></p>

### No celular

<table align="center">
  <tr>
    <td align="center"><img src="docs/mobile.png" alt="Abertura do site no celular" width="260"></td>
    <td align="center"><img src="docs/mobile-mapa.png" alt="Mapa vertical da trilha no celular" width="260"></td>
  </tr>
  <tr>
    <td align="center"><sub>Abertura</sub></td>
    <td align="center"><sub>Mapa vertical</sub></td>
  </tr>
</table>

### Recursos

- ✅ **Checklist com progresso**, salvo no navegador (`localStorage`), sem login
- 🗺️ **Mapa interativo** com avatar que anda até a próxima parada
- 📋 **Copiar checklist** com `[x]` nos itens concluídos, para colar no LinkedIn
- 📱 **Responsivo**: o mapa fica na vertical no celular
- 🔗 **Prévia de link** pronta para Instagram, LinkedIn e WhatsApp
- ⚡ **Zero dependências**: um único `index.html`, sem build e sem framework

## Rodar localmente

Não precisa instalar nada. Clone e abra o arquivo no navegador:

```bash
git clone https://github.com/ddouglss/roadmap-ia.git
```

```bash
cd roadmap-ia
```

Depois abra o `index.html` no navegador. Se preferir um servidor local:

```bash
python3 -m http.server 8000
```

E acesse `http://localhost:8000`.

## Estrutura do projeto

```text
roadmap-ia/
├── index.html          # o site inteiro: HTML, CSS, JS e o avatar embutido
├── og.png              # imagem de prévia do link (1200x630)
├── docs/               # imagens usadas neste README
├── .github/            # modelos de issue e de pull request
├── CONTRIBUTING.md     # guia para contribuir
└── LICENSE
```

Os dados ficam no próprio `index.html`, no `<script>` no fim do arquivo:

| Constante | O que guarda |
| --- | --- |
| `L` | Os três níveis e as credenciais de cada um (título, descrição, tags, aviso e links) |
| `T` | Os cinco passos da trilha sugerida e quais credenciais concluem cada passo |
| `GO` e `SI` | Para onde cada parada do mapa leva e o ícone de cada parada |

## Como contribuir

Contribuições são muito bem-vindas, principalmente para manter o mapa **atualizado e honesto**.

- 🆕 **Conhece uma credencial gratuita de IA que não está aqui?** [Sugira pela issue](https://github.com/ddouglss/roadmap-ia/issues/new?template=nova-credencial.yml)
- 🔗 **Achou um link quebrado, preço novo ou prazo vencido?** [Avise aqui](https://github.com/ddouglss/roadmap-ia/issues/new?template=link-quebrado.yml)
- 🛠️ **Quer melhorar o site?** Abra um pull request

O passo a passo completo, com as regras do que entra em cada nível, está no [**CONTRIBUTING.md**](CONTRIBUTING.md).

## Avisos honestos

> [!IMPORTANT]
> **Preços, prazos e disponibilidade mudam.** Confirme sempre na página oficial antes de se inscrever.

> [!NOTE]
> **Certificado de curso não é certificação profissional.** No currículo e no LinkedIn, nomeie cada credencial pelo que ela é.

> [!TIP]
> **Certificação abre porta, mas quem sustenta a conversa técnica é projeto real.** Monte algo com o que aprender.

## Autor

<table>
  <tr>
    <td><img src="docs/avatar.png" alt="Avatar pixel art do Douglas" width="110"></td>
    <td>
      <strong>Douglas Souza</strong><br>
      Engenheiro de software .NET aprofundando-se em Engenharia de IA.<br><br>
      <a href="https://www.instagram.com/dev_douglass/"><img src="https://img.shields.io/badge/@dev__douglass-e1306c?style=flat-square&logo=instagram&logoColor=white" alt="Instagram @dev_douglass"></a>
      <a href="https://github.com/ddouglss"><img src="https://img.shields.io/badge/ddouglss-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub ddouglss"></a>
    </td>
  </tr>
</table>

Se este mapa te ajudou, deixe uma ⭐ no repositório e compartilhe com quem está começando.

## Licença

Distribuído sob a licença [MIT](LICENSE). Os nomes das empresas e das credenciais pertencem aos seus respectivos donos. Este projeto não tem vínculo com nenhuma delas.
