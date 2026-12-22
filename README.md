# HelpMind

Sistema de gestão de chamados técnicos com apoio de inteligência artificial: registro, acompanhamento e resolução de chamados com sugestões automáticas baseadas no histórico de atendimentos.

## Funcionalidades

- **Autenticação e perfis** — cadastro com validação de e-mail, recuperação de senha e níveis de acesso (Colaborador, Técnico e Administrador)
- **Chamados técnicos** — abertura com descrição e urgência, upload de arquivos (`.png`, `.jpg`, `.pdf`), acompanhamento de status e comentários dos técnicos
- **Atendimento com IA** — sugestões automáticas de solução a partir de chamados anteriores
- **Relatórios e métricas** — total de chamados resolvidos e efetividade das sugestões da IA

## Tecnologias

- **C# / .NET 8** — aplicação desktop
- **SQL Server** — banco de dados
- **Astah UML** e **BrModelo** — modelagem (diagramas em `docs/` e `database/`)

## Estrutura

```
.
├── src/        # código-fonte C# (formulários e lógica)
├── database/   # modelagem do banco de dados
├── docs/       # documentação e definições do projeto
└── assets/     # recursos visuais
```

## Como rodar

1. Clone o repositório
2. Abra a solução no Visual Studio (requer .NET 8 SDK)
3. Configure a connection string do SQL Server
4. Execute o projeto

Documentação detalhada em [`docs/`](docs/).

---

Desenvolvido por [Victor Hugo](https://github.com/victrhugo).
