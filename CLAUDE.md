## BioCultNaturalistas — repositório só de documentação

Este repositório é uma **proposta**: documenta como a unidade "obras de naturalistas (séc. XVII–XIX)" da
federação poderia ser implementada por quem a assumir. **Não há código nem tecnologia definida** — não
introduza manifestos de pacote, scaffolds, Dockerfiles nem escolhas de stack.

- Fonte de verdade da arquitetura: <https://github.com/edalcin/Arquitetura-BioCultural> (README, `docs/tecnico/`, ADRs). Link em vez de copiar texto longo.
- Escrever em português, com Mermaid para diagramas.
- Trabalhar em `main`, sem novos branches; nunca commitar segredos.
- Relação com o BioCultTermos descrita só como arquitetura (ver `docs/decisions/ADR-003-*.md`); sem submódulo.
- Mantenha `docs/proximosPassos.md` em dia ao final de cada sessão.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- For codebase questions, first run `graphify query "<question>"` when graphify-out/graph.json exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
