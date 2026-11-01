# Especificação Funcional — BioCultNaturalistas

**Escopo**: Registro de evidências de biodiversidade e uso tradicional em obras de naturalistas (séc. XVII–XIX)
**Status**: Proposta, sem implementação. Requisitos independentes de tecnologia.

Este documento lista os requisitos funcionais que o modelo de [`data-model.md`](data-model.md) deve
suportar. Três subtrações em relação ao [BioCultDB](https://github.com/edalcin/BioCultDB) atravessam toda
a especificação: **sem curadoria**, **sem entidade Comunidade autônoma** e **espécie associada à Obra
somente via Evidência**.

## Escopo

O BioCultNaturalistas registra manualmente evidências de biodiversidade e de seu uso pela sociedade da
época, extraídas de obras e relatórios de naturalistas em visita ao Brasil entre os séculos XVII e XIX.
**Não há extração automática de texto**: todo dado nasce de transcrição e sistematização manual, feita por
quem lê a obra-fonte. **Não há curadoria**: quem registra é quem sistematiza, e o registro é publicável no
momento da gravação — não existe estado "pendente" nem segundo papel de aprovação. A qualidade do dado
recai sobre quem o registra, apoiada pelo vocabulário controlado do BioCultTermos (ver
[ADR-003](ADR-003-fonte-de-vocabulario-bioculttermos.md)).

## Requisitos Funcionais — Contexto Registro

Entrada e edição de dados. Cada requisito nomeia a entidade (`data-model.md`) que grava.

- **FR-R01**: CRUD de **Naturalista**, com bloqueio de exclusão quando houver Viagem ou Obra dependente.
- **FR-R02**: CRUD de **Viagem**, incluindo edição de **etapas ordenadas** (adicionar, reordenar, remover),
  cada uma com localidade histórica, localidade atual, coordenadas e `precisaoGeografica`.
- **FR-R03**: CRUD de **Obra**, com seleção de **obra principal** sempre que `tipoRelacao !== "principal"`,
  restrita a obras `"principal"` existentes (hierarquia de um único nível).
- **FR-R04**: CRUD de **Táxon**, com **busca-e-reuso** por `nomeCientificoObra` normalizado: se o nome já
  existe, oferecer reaproveitar o registro em vez de criar duplicado.
- **FR-R05**: Registro de **Evidência**, fluxo principal da unidade: (1) escolher a Obra; (2) escolher ou
  criar o Táxon (FR-R04); (3) transcrever o trecho-fonte (`trechoTranscrito`, opcionalmente
  `traducaoTrecho`); (4) adicionar N usos; (5) preencher contexto geográfico e sociocultural; (6) escolher
  `confiabilidade` (sem default) e `sensibilidade` (default `"publico"`).
- **FR-R06**: Exibir **todas** as evidências, independentemente de `sensibilidade`.

## Requisitos Funcionais — Contexto Apresentação

Busca e visualização pública.

- **FR-A01**: **Página por Naturalista**: biografia, `contextoVinda`, período no Brasil, viagens e obras.
- **FR-A02**: **Página de Obra**: árvore de derivadas (obra principal + reedições, traduções, comentadas,
  estudos, fac-símiles) e lista de evidências da obra.
- **FR-A03**: **Página de Táxon**: agrega **todas** as evidências do táxon em **todas** as obras que o citam.
- **FR-A04**: **Busca textual** sobre evidências, com filtros combináveis (E lógico) por naturalista,
  obra, categoria de uso, parte usada, povo/comunidade e estado.
- **FR-A05**: **Roteiro de viagem**: etapas em ordem, localidades e — quando `precisaoGeografica`
  permitir — mapa/coordenadas.
- **FR-A06**: **Painel de estatísticas**: contagens por entidade, categoria de uso, estado e
  naturalista/período.
- **FR-A07**: Exibir, junto a cada evidência, o rótulo de `confiabilidade` ("explícita"/"inferida").

## Regra de Visibilidade

- **FR-V01**: O contexto Apresentação e o harvest para o Pluriverso
  (contrato: [ADR-016](https://github.com/edalcin/Arquitetura-BioCultural/blob/main/docs/tecnico/architecture-decisions/ADR-016-contrato-de-harvest.md))
  DEVEM expor **exclusivamente** evidências com `sensibilidade === "publico"`. Evidências `"restrito"`
  NUNCA aparecem em busca pública, páginas públicas, estatísticas públicas nem no harvest.
- **FR-V02**: O contexto Registro exibe **todas** as evidências, sem filtro de `sensibilidade`.

## Não Requisitos

Subtrações deliberadas, não lacunas a preencher depois:

- **Curadoria**: não existe contexto de curadoria nem segundo papel de revisão.
- **Workflow de status/aprovação**: nenhuma entidade tem `status`; nada fica "pendente".
- **Entidade Comunidade autônoma**: povos e comunidades são vocabulário controlado dentro de
  `contextoSociocultural.povosOuComunidades` da Evidência, nunca registro próprio.
- **Extração automática de texto**: toda entrada é manual.
- **Resolução taxonômica online**: `nomeCientificoAtual` é texto livre, sem consulta a serviço externo.
- **CLPI**: a fonte é obra histórica já publicada, sem autor vivo a consultar; o tratamento ético
  correspondente é o campo `sensibilidade` (ADR-002 M8).

## Critérios de Aceitação

- **SC-001**: Toda tela do contexto Registro grava registro válido segundo `data-model.md` na primeira
  submissão.
- **SC-002**: A página de Táxon retorna evidências de múltiplas obras sem varrer a base inteira.
- **SC-003**: A busca combinando os seis filtros responde sem degradação perceptível até a ordem de
  milhares de evidências.
- **SC-004**: Evidência `sensibilidade: "restrito"` nunca aparece em superfície pública nem no harvest.

## Premissas

- Cada projeto de sistematização é uma unidade soberana, sem dado compartilhado com outros projetos.
- Os dados da unidade e o vocabulário (BioCultTermos) convivem no mesmo armazenamento local da unidade,
  como prevê a arquitetura.
- Interface em português do Brasil, sem internacionalização.
- Autenticação e controle de acesso: decisão de quem implementar.

## Dependências

- [`data-model.md`](data-model.md) — schemas e regras de integridade.
- [ADR-002](ADR-002-modelo-de-dados-e-contextos.md) — decisões de modelo, contextos e C.A.R.E.
- [ADR-003](ADR-003-fonte-de-vocabulario-bioculttermos.md) — contrato de vocabulário com o BioCultTermos.

## Fora de Escopo

- Tudo listado em "Não Requisitos".
- Escolha de tecnologia, empacotamento e implantação.
- Exportação de dados além do harvest para o Pluriverso.
