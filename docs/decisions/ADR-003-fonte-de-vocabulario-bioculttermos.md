# ADR-003: Fonte de vocabulário do BioCultTermos para o BioCultNaturalistas

## Status

**Proposta** — originalmente aceita em julho de 2026; emendada em 2026-08-10 (ADR-014 da arquitetura) e
reescrita em novembro de 2026, sem referências a tecnologia.

## Contexto

O [BioCultTermos](https://github.com/edalcin/BioCultTermos) mantém o vocabulário controlado da federação
(SKOS-XL) e acumula **conceitos candidatos** a partir dos dados da unidade. O BioCultNaturalistas precisa
declarar **quais campos de dados alimentam o vocabulário**. Como os termos candidatos estão espalhados em
duas entidades (Evidência e Táxon), o mecanismo de aquisição de vocabulário precisa aceitar **uma lista de
pares {entidade, campos}**, não uma única fonte.

## Decisão

### V1 — Aquisição por lista de pares {entidade, campos}

Quem implementar a unidade deve poder declarar várias entidades-fonte, cada uma com os campos monitorados
para candidatos a conceito. A generalização é requisito sobre o BioCultTermos (compartilhado por todas as
unidades), não sobre este repositório.

### V2 — Contrato de campos monitorados

Esta ADR é o lugar único de verdade para "o que o BioCultTermos varre nesta unidade":

| Entidade | Campo | Vira conceito candidato como |
|---|---|---|
| Evidência | `usos[*].categoriaUso` | categoria de uso (ex. "medicinal", "ritual") |
| Evidência | `usos[*].partesUsadas[*]` | parte da planta/organismo usada |
| Evidência | `contextoSociocultural.povosOuComunidades[*]` | povo ou comunidade tradicional |
| Táxon | `nomesVernaculares[*].nome` | nome vernacular |

**Nomenclatura científica fora do vocabulário.** `Táxon.nomeCientificoAtual` **não** é campo monitorado
([ADR-014](https://github.com/edalcin/Arquitetura-BioCultural/blob/main/docs/tecnico/architecture-decisions/ADR-014-nomenclatura-cientifica-fora-do-vocabulario.md),
N1, N3): nenhuma unidade pode declarar caminho de nome científico como campo monitorado. O campo continua
dado do Táxon (N2); a ponte com o nome tradicional é a co-ocorrência no mesmo registro (N4).

Alterações ao contrato (adicionar, remover, renomear campo) exigem revisar esta ADR.

Também são alimentados por vocabulário, mas **fora do contrato V2** nesta versão: `Naturalista.acervos[*].tipoAcervo`,
`Viagem.meiosDeTransporte[*]` e `Viagem.etapas[*].povosEncontrados[*]`. Incluí-los é extensão explícita
de escopo, para uma revisão futura.

## Consequências

- O mecanismo em lista serve qualquer unidade com várias entidades-fonte, evitando novo refactor.
- O contrato fica num só documento versionado, sem derivar do modelo de dados sem aviso.
- Duas entidades-fonte significam duas varreduras por execução; custo irrelevante no volume de um projeto
  de sistematização.

## Referências

- [ADR-002](ADR-002-modelo-de-dados-e-contextos.md) e [`data-model.md`](data-model.md) — entidades e campos.
- [Arquitetura BioCultural](https://github.com/edalcin/Arquitetura-BioCultural) — ADR-007 (módulo
  compartilhado) e ADR-014 (nomenclatura científica).

## Data de Revisão

Revisitar quando alguém implementar a unidade, ou se for necessário monitorar campos além do contrato V2.
