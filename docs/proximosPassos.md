# Próximos Passos — BioCultNaturalistas

> Estado desta unidade. Pendências da federação não moram aqui: moram em [`Arquitetura-BioCultural/docs/tecnico/proximosPassos.md`](https://github.com/edalcin/Arquitetura-BioCultural/blob/main/docs/tecnico/proximosPassos.md).

**Estado em:** 2026-11-01

## Estado

**Proposta, sem implementação; aberta a quem quiser assumir.** O repositório contém só documentação: modelo de dados, requisitos funcionais e ADRs de modelo e de vocabulário. O esqueleto de código e o submódulo do BioCultTermos foram removidos: nenhuma tecnologia é definida aqui.

É a unidade das **obras dos séculos XVII–XIX**, sempre de regime `evidencia`. Estudo de caso: mestrado de Camila Nascimento Dantas (PPG em Botânica, ENBT/JBRJ), que cruza a *Historia Naturalis Brasiliae* (Piso & Marcgrave, 1648) com o *Systema Materiae Medicae Vegetabilis Brasiliensis* (Martius, 1843) e com exsicatas digitalizadas (JABOT, Reflora) — hoje mantido em plataforma externa (GRIST).

## Pendências (nível de arquitetura)

- **Forma de entrega**: a visão da arquitetura é uma ferramenta stand-alone de uso local; a tecnologia fica a cargo de quem assumir.
- **Contrato de vocabulário**: aplicar a emenda ADR-014 N3 — `nomeCientificoAtual` fora dos campos monitorados (já refletido em [ADR-003](decisions/ADR-003-fonte-de-vocabulario-bioculttermos.md) V2).
- **Harvest**: aderir ao contrato [ADR-016](https://github.com/edalcin/Arquitetura-BioCultural/blob/main/docs/tecnico/architecture-decisions/ADR-016-contrato-de-harvest.md), com redação na fronteira.

### Requisitos do estudo de caso ainda sem campo no modelo

- Nomenclatura pré-linneana transposta para o binômio **sem perder a grafia original**.
- Nomes vernaculares rastreados na persistência, variação ou substituição entre séculos.
- Atribuição de autoria aos detentores silenciados sob a homogeneização linguística do "tupi" — regime enunciativo (ADR-015) aplicado à fonte histórica.
- Evidência física (exsicata) ligada ao enunciado de uso.
- Migração do conjunto hoje mantido no GRIST, com conformidade ao modelo universal verificada.

## Onde está cada coisa

| Artefato | Caminho |
|---|---|
| Modelo de dados | [`decisions/data-model.md`](decisions/data-model.md) |
| Requisitos | [`decisions/spec.md`](decisions/spec.md) |
| Decisões do modelo | [`decisions/ADR-002-modelo-de-dados-e-contextos.md`](decisions/ADR-002-modelo-de-dados-e-contextos.md) |
| Contrato de vocabulário | [`decisions/ADR-003-fonte-de-vocabulario-bioculttermos.md`](decisions/ADR-003-fonte-de-vocabulario-bioculttermos.md) |
| Escopo e fontes históricas | [`naturalistas.md`](naturalistas.md) |
