# Projetos técnicos — Thyago Beckenbauer

Repositório central. **Cada empresa tem a sua pasta e os projetos NÃO se misturam.**

> **Conhecimento empresarial:** a fonte oficial única é o **Segundo Cérebro no Dropbox**
> (`/SEGUNDO CÉREBRO - OBSIDIAN`, no PC em `D:\Dropbox\SEGUNDO CÉREBRO - OBSIDIAN`), aberto no
> Obsidian, entrada pelo `README.md` da raiz. Este repositório guarda **código**, não governança.
>
> Em divergência de **diretriz ou decisão empresarial**, prevalece o cofre Dropbox. Fatos técnicos
> são validados pela documentação oficial e pelo estado real dos sistemas.
>
> O Google Drive anterior (`SEGUNDO CÉREBRO | GRUPO SCORPIONS`) está **preservado como histórico**
> e deixou de ser fonte oficial em 01/12/2026.

> ## 🛑 Modo atual: exclusivamente documental
> Determinação do proprietário (GOV-ADR-005): nenhuma implementação operacional está autorizada —
> nada de criar Bia, assistente, Skill, fluxo, campo, etiqueta, workflow, webhook ou integração,
> nem alterar produção. A futura operação **BotConversa Oficial** começa **do zero**, em companhia
> nova: nada do legado é reaproveitado automaticamente.

| Pasta | Empresa | O que é |
| --- | --- | --- |
| `scorpions-kids/` | **Scorpions Kids** (loja de brinquedos — scorpionskids.com.br) | Projetos da loja virtual Yampi e marketplaces |
| `scorpions-mkt-eventos/` | **Scorpions Marketing e Eventos** (scorpionsmkteventos.com.br) | Projetos da agência (ainda vazio) |

Regras para manutenção:
1. Scorpions Kids e Scorpions Marketing e Eventos são empresas diferentes. Nada de uma empresa entra na pasta da outra.
2. Cada projeto tem um README próprio dizendo a empresa, onde roda e quem pode acessar.
3. Credenciais e senhas NUNCA entram neste repositório. **Este repositório é público** — verificado em 01/12/2026. Nada de dado de cliente, segredo, token ou configuração sensível.
4. Diretrizes, decisões e estratégia moram no Segundo Cérebro no Dropbox — nunca aqui.
5. Antes de mudar qualquer coisa, ler a governança no cofre: o modo documental pode estar vigente.

## Índice de projetos

| Projeto | Empresa | Onde roda |
| --- | --- | --- |
| [`scorpions-kids/yampi-mcp`](scorpions-kids/yampi-mcp) | Scorpions Kids | Cloudflare Workers, projeto `yampi-mcp` |
