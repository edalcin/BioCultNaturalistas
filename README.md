# BioCultNaturalistas

Registro de evidências da relação de comunidades tradicionais com a biodiversidade, presentes em **obras e relatórios de naturalistas em visita ao Brasil nos séculos XVII, XVIII e XIX**.

> **Status**: proposta, sem implementação; aberta a quem quiser assumir. Este repositório contém apenas documentação: o modelo de dados e os requisitos da unidade, coerentes com a [Arquitetura BioCultural](https://github.com/edalcin/Arquitetura-BioCultural). Nenhuma tecnologia está definida.

## O que é

Uma **Unidade Federada** da [Arquitetura BioCultural](https://github.com/edalcin/Arquitetura-BioCultural) cujo **tipo de fonte** é a **obra de naturalista (séc. XVII–XIX)** — fonte histórica rica e pouco sistematizada, complementar às fontes secundárias ([BioCultDB](https://github.com/edalcin/BioCultDB)), aos registros primários ([BioCultRelatos](https://github.com/edalcin/BioCultRelatos)) e aos acervos ([BioCultAcervos](https://github.com/edalcin/BioCultAcervos)).

Cada projeto de sistematização (um pesquisador ou aluno de pós-graduação trabalhando sobre uma ou mais obras) é uma unidade soberana. Pela visão da arquitetura, a entrega prevista é uma **ferramenta stand-alone**, de uso local, em que os dados ficam sob guarda de quem sistematiza.

## Papel na federação

```mermaid
flowchart LR
  T[BioCultTermos<br/>vocabulário compartilhado] -->|pacote de vocabulário| N[BioCultNaturalistas<br/>obras séc. XVII–XIX]
  N -->|harvest: só evidências públicas| P[Pluriverso]
  N -.->|termos candidatos| T
```

- **Regime enunciativo**: todo registro é de regime `evidencia` — documenta o conhecimento sem ser o conhecimento ([ADR-015](https://github.com/edalcin/Arquitetura-BioCultural/blob/main/docs/tecnico/architecture-decisions/ADR-015-regime-enunciativo-e-rotulagem-de-acesso.md)).
- **Vocabulário**: controlado pelo [BioCultTermos](https://github.com/edalcin/BioCultTermos); o contrato de campos monitorados está em [ADR-003](docs/decisions/ADR-003-fonte-de-vocabulario-bioculttermos.md).
- **Harvest**: a unidade expõe ao [Pluriverso](https://github.com/edalcin/pluriverso) apenas evidências `sensibilidade = publico`, com redação na fronteira ([ADR-016](https://github.com/edalcin/Arquitetura-BioCultural/blob/main/docs/tecnico/architecture-decisions/ADR-016-contrato-de-harvest.md)).
- **Procedência**: o tipo de origem é `naturalista`; não invoca CLPI, mas os princípios **C.A.R.E.** seguem valendo integralmente, tratados pelo campo `sensibilidade` ([ADR-002](docs/decisions/ADR-002-modelo-de-dados-e-contextos.md), M8).

## Modelo em uma frase

Cinco entidades — **Naturalista**, **Viagem**, **Obra**, **Táxon** e **Evidência**. A Evidência é a central: o trecho transcrito que liga uma Obra a um Táxon, com usos, contexto geográfico e sociocultural, `confiabilidade` (explícita/inferida) e `sensibilidade` (público/restrito). Sem curadoria, sem entidade Comunidade autônoma.

## Documentação

- [`docs/decisions/data-model.md`](docs/decisions/data-model.md) — modelo conceitual de dados.
- [`docs/decisions/spec.md`](docs/decisions/spec.md) — requisitos funcionais (contextos Registro e Apresentação).
- [`docs/decisions/ADR-002-modelo-de-dados-e-contextos.md`](docs/decisions/ADR-002-modelo-de-dados-e-contextos.md) — decisões do modelo e de C.A.R.E.
- [`docs/decisions/ADR-003-fonte-de-vocabulario-bioculttermos.md`](docs/decisions/ADR-003-fonte-de-vocabulario-bioculttermos.md) — contrato de vocabulário.
- [`docs/naturalistas.md`](docs/naturalistas.md) — naturalistas e obras do escopo.
- [`docs/proximosPassos.md`](docs/proximosPassos.md) — estado e pendências.

## Contato

[GitHub Issues](https://github.com/edalcin/BioCultNaturalistas/issues) · edalcin@jbrj.gov.br

## Agradecimentos

A formulação desta proposta não seria possível sem os diálogos, provocações e insights de parceiros fundamentais. Registro meu profundo agradecimento à Viviane Fonseca, do Jardim Botânico do Rio de Janeiro (JBRJ); ao Lucas Zelesco, da Fundação Nacional dos Povos Indígenas (FUNAI); e aos membros do Comitê Gestor Useflora, cuja dedicação à salvaguarda da sociobiodiversidade e ao respeito às comunidades tradicionais inspirou cada linha desta proposta.
