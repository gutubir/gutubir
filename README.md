<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:10B981&height=190&section=header&text=Rafael%20Gutubir&fontSize=46&fontColor=E8F1F5&fontAlignY=36&desc=Desenvolvedor%20Back-end%20%C2%B7%20Java%20e%20Spring&descSize=18&descAlignY=58" alt="Rafael Gutubir - Desenvolvedor Back-end, Java e Spring" />
</p>

<p align="center">
  <a href="https://github.com/gutubir">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=34D399&center=true&vCenter=true&width=620&lines=Back-end+com+Java+e+Spring+Boot;APIs+REST+%2B+PostgreSQL+%2B+SQL;Projetos+reais%2C+do+banco+ao+front;Aberto+a+vagas+de+dev+j%C3%BAnior" alt="Back-end com Java e Spring Boot · APIs REST, PostgreSQL e SQL · Aberto a vagas de dev júnior" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rafaelgutubir/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-10B981?style=for-the-badge&logo=linkedin&logoColor=022C22" alt="LinkedIn" />
  </a>
  <a href="https://github.com/gutubir?tab=repositories">
    <img src="https://img.shields.io/badge/Reposit%C3%B3rios-047857?style=for-the-badge&logo=github&logoColor=E8F1F5" alt="Repositórios" />
  </a>
</p>

---

### 👨‍💻 Sobre mim

Estudo **Ciência da Computação na Unisul** (2024–2027) e trabalho no **suporte técnico da Deltacon**, investigando erros do sistema ERP com consultas SQL e encaminhando bugs e melhorias para o QA e o time de desenvolvimento. Meu foco é **back-end com Java e Spring Boot**, e é para lá que estou migrando: construo projetos que resolvem problemas reais, meus e de clientes.

```java
public class RafaelGutubir {

    String foco       = "Back-end · Java · Spring Boot";
    String formacao   = "Ciência da Computação · Unisul (2024–2027)";
    String hoje       = "Suporte técnico · ERP, SQL e ponte com o time de dev";
    String local      = "Palhoça, SC · remoto ou Grande Florianópolis";

    String[] backEnd  = {"Java", "Spring Boot", "REST", "PostgreSQL",
                         "SQL", "SQLite", "Python", "FastAPI"};
    String[] frontEnd = {"React", "TypeScript", "Vite",
                         "JavaScript", "HTML", "CSS"};
    String[] infra    = {"Git", "GitHub", "Docker"};

    String estudando  = "Banco de dados, Spring Boot e APIs REST";
}
```

---

### 🛠️ Stack

**Back-end e dados**

<p align="left">
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,mysql,py,fastapi&theme=dark" alt="Java, Spring, PostgreSQL, MySQL, Python, FastAPI" />
</p>

**Front-end**

<p align="left">
  <img src="https://skillicons.dev/icons?i=react,ts,vite,js,html,css,tailwind&theme=dark" alt="React, TypeScript, Vite, JavaScript, HTML, CSS, Tailwind CSS" />
</p>

**Ferramentas**

<p align="left">
  <img src="https://skillicons.dev/icons?i=git,github,docker&theme=dark" alt="Git, GitHub, Docker" />
</p>

---

### 📌 Projetos em destaque

| Projeto | O que é | Stack |
|---|---|---|
| 🎯 **Radar de Vagas**<br>[Repo](https://github.com/gutubir/radar-vagas) | Reúne vagas de dev júnior de várias fontes (Gupy, Remotar, InHire, GitHub, JSearch), filtra as compatíveis com meu perfil e usa IA para destacar no currículo as experiências mais relevantes para cada vaga, gerando o PDF. | Java 17 · Spring Boot · React · TypeScript · SQLite · Jsoup · API do Claude |
| 🤖 **Chatbot Academia RGC Training**<br>[Back-end](https://github.com/fabrodiego/api_academia_rgc_chatbot) · [Front-end](https://github.com/gutubir/rgc_frontend)<br>*(em equipe, para cliente)* | Chatbot de atendimento com PLN próprio: classifica a intenção da mensagem com TF-IDF e similaridade de cosseno e encaminha para atendimento humano quando não tem certeza. Fiz o site com o chat e contribuí no back-end. | Java · Spring Boot · PostgreSQL · JavaScript |
| 📦 **Controle de Estoque**<br>[Back-end](https://github.com/gutubir/Estoque-BackEnd) · [Front-end](https://github.com/gutubir/Estoque-FrontEnd) | API REST de estoque com regras de negócio e relatórios físicos e financeiros, consumida por uma interface React. | Java · JDBC · PostgreSQL · Docker · React · Vite |
| 🗃️ **Gestão de Estoque (A3)**<br>[Repo](https://github.com/LucasRobertodaRosa/A3-GESTAO-DE-ESTOQUE)<br>*(acadêmico, equipe de 5)* | Sistema web com produtos, fornecedores, movimentações, relatórios, permissões e auditoria, com testes automatizados. Fui responsável pelo módulo de produtos e categorias. | Python · SQLite |
| 🏗️ **Site JG Empreiteira**<br>[Site no ar](https://jgempreiteira.com.br) | Site institucional para cliente, publicado e em uso. | HTML · CSS · JavaScript |
| 🎙️ **Helpdesk Recorder**<br>*(em andamento)* | App Windows que grava atendimentos e envia para uma API que transcreve o áudio. | Python · FastAPI |

---

### ☁️ Arquitetura: Radar de Vagas

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#07090d', 'primaryColor': '#0D1218', 'primaryTextColor': '#E8F1F5', 'primaryBorderColor': '#34D399', 'lineColor': '#34D399', 'secondaryColor': '#131a22', 'tertiaryColor': '#131a22'}}}%%
flowchart LR
    A[Gupy · Remotar · InHire · GitHub] --> B[Coleta diária<br>Spring Boot]
    B --> C{Classifica pelo<br>meu perfil}
    C --> D[(SQLite)]
    D --> E[Painel React + TypeScript]
    E --> F[API do Claude]
    F --> G[Currículo em PDF<br>e respostas da vaga]
```

---

### 📊 Atividade no GitHub

<p align="center">
  <img src="https://streak-stats.demolab.com?user=gutubir&locale=pt_br&border=064E3B&border_radius=12&background=0D1218&ring=34D399&fire=34D399&currStreakNum=E8F1F5&sideNums=E8F1F5&currStreakLabel=34D399&sideLabels=A3B3BF&dates=6F8190&stroke=223040" alt="Sequência de contribuições" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/gutubir/gutubir/output/github-snake-dark.svg" alt="Cobrinha comendo o gráfico de contribuições" />
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:10B981,100:0d1117&height=110&section=footer" width="100%" alt="" />
