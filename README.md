# Web Design — Engenharia da Computação (UniFacens)

Este repositório reúne materiais de estudo, exercícios práticos, relatórios avaliativos e projetos completos desenvolvidos durante a disciplina de **Web Design** (2º semestre de Engenharia da Computação — UniFacens, 2026), sob orientação do Prof. Deivison S. Takatu.

O conteúdo está organizado de forma progressiva, partindo dos fundamentos da arquitetura web e semântica HTML/CSS até a construção de aplicações interativas com integração em nuvem e deploy contínuo.

As atividades e projetos aplicam na prática tecnologias essenciais do desenvolvimento front-end e DevOps:
**HTML5, CSS3, JavaScript (ES6+), Git/GitHub, Vercel e Supabase**

## Estrutura do Repositório

| Diretório | Seção | Conteúdo Principal |
|---|---|---|
| [01-fundamentos](./01-fundamentos) | Fundamentos da Web | Arquitetura cliente-servidor, protocolos HTTP/HTTPS, configuração de ambiente (`VS Code` e `Git`), versionamento semântico e deploy contínuo. |
| [02-conteudos](./02-conteudos) | Conteúdos Teóricos | Anotações e materiais de apoio sobre HTML semântico, seletores CSS, Box Model, Flexbox, responsividade e SEO On-Page. |
| [03-exemplos](./03-exemplos) | Exemplos Práticos | Exercícios isolados de fixação em HTML e CSS baseados nas aulas e nos desafios da plataforma Khan Academy. |
| [04-atividades](./04-atividades) | Atividades Avaliativas | Relatórios de entregas da disciplina (Tarefas 02 a 08 e Monografia AF), registrando a evolução técnica ao longo do semestre. |
| [05-projetos](./05-projetos) | Projetos Práticos | Aplicações web completas vinculadas via **Git Submodules** e publicadas na Vercel (*Flappy Alien*, *UPX Hub* e *Recipe Book*). |


## Projetos em Destaque

* **[UPX Hub](https://upx-hub.vercel.app/)** — Plataforma centralizada para repositório de projetos da Usina de Projetos Experimentais (UPX), desenvolvida pelo Grupo A (Dot Comma) com HTML5, CSS3, JavaScript ES6+ e Supabase.
* **[Flappy Alien](https://flappy-alien.vercel.app/)** — Protótipo de jogo web utilizado para prática de versionamento semântico, fluxo de commits no GitHub e deploy contínuo na Vercel.
* **[Recipe Book](https://recipe-book-two-omega.vercel.app/)** — Site pessoal de receitas em desenvolvimento contínuo para consolidação de layout responsivo, tipografia e organização visual.

## Como Clonar o Repositório

Como a pasta `05-projetos` utiliza **Git Submodules** para referenciar os repositórios originais sem duplicar código, utilize a flag `--recurse-submodules` ao clonar:

```bash
git clone --recurse-submodules [https://github.com/FrdRdgs/Web-Design.git](https://github.com/FrdRdgs/Web-Design.git)
```

Caso já tenha clonado o repositório sem a flag, inicialize os submódulos com:

```bash
git submodule update --init --recursive
```

---

Desenvolvido por **Frederico Rodrigues** — Engenharia da Computação (UniFacens, 2026).