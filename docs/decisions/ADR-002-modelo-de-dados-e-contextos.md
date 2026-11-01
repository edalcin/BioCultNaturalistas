# ADR-002: Modelo de dados e contextos do BioCultNaturalistas

## Status

**Proposta** — originalmente aceita em julho de 2026; reescrita em novembro de 2026, sem referências a
tecnologia, quando o repositório passou a ser só documentação.

## Contexto

O pedido original foi uma estrutura de dados que registre com fidelidade a vinda de naturalistas ao Brasil
(séc. XVII–XIX), suas obras e relatórios, as evidências de biodiversidade neles contidas e o uso dessa
biodiversidade pela sociedade da época. Em relação ao [BioCultDB](https://github.com/edalcin/BioCultDB), três
subtrações: sem curadoria, sem entidade de comunidades como entidade central, e espécies associadas às
**obras** (referências), não a comunidades.

Esta ADR registra o **porquê** de cada decisão. O modelo está em [`data-model.md`](data-model.md); os
requisitos, em [`spec.md`](spec.md).

## Decisão

### M1 — Cinco entidades independentes

Naturalista, Viagem, Obra, Táxon e Evidência, ligadas por id — em vez de um registro único com a
Evidência embutida na Obra.

**Justificativa**: uma obra (ex. Martius, Spruce) pode conter centenas de evidências. Embuti-las criaria um
registro de tamanho ilimitado e tornaria cara a consulta central de produto: "todas as evidências de um
táxon, em todas as obras".

### M2 — Ausência de workflow de curadoria

Nenhuma entidade tem `status`. O registro é publicável no momento da gravação.

**Consequência**: a qualidade depende de quem registra. O único controle é o vocabulário controlado do
BioCultTermos (ver [ADR-003](ADR-003-fonte-de-vocabulario-bioculttermos.md)), que atua como convergência
posterior, não como aprovação prévia.

### M3 — Comunidade não é entidade

`contextoSociocultural.povosOuComunidades` é uma lista de vocabulário controlado dentro da Evidência. No
BioCultDB a Comunidade organiza o registro (Referência → Comunidades → Plantas); aqui a Evidência é a
entidade central e a comunidade é um atributo qualificador dela.

### M4 — Espécie ligada à obra pela evidência

Não há relação direta Táxon ↔ Obra. Toda associação passa pela Evidência, que carrega `obraId`, `taxonId`
e o trecho-fonte transcrito.

**Consequência deliberada**: não se registra "esta obra menciona esta espécie" sem transcrever o trecho que
sustenta a afirmação — todo vínculo é auditável até a citação exata (`citacaoNaObra`).

### M5 — Nome científico atual é campo manual

`Táxon.nomeCientificoAtual` é texto livre, sem consulta a serviço externo (Flora e Funga do Brasil, GBIF
ou equivalente): zero dependência de rede e de segredos.

Nomenclatura científica está fora do vocabulário controlado da federação
([ADR-014 da arquitetura](https://github.com/edalcin/Arquitetura-BioCultural/blob/main/docs/tecnico/architecture-decisions/ADR-014-nomenclatura-cientifica-fora-do-vocabulario.md),
N1–N4): o campo é dado de primeira classe do Táxon, e a ponte entre nome tradicional e científico é a
co-ocorrência dos dois nomes no mesmo registro do táxon.

### M6 — Derivadas por auto-relação de nível único

Obra tem `tipoRelacao` (`principal|reedicao|traducao|comentada|estudo|fac-simile`) e `obraPrincipalId`, na
mesma entidade. `tipoRelacao === "principal"` ⟺ `obraPrincipalId === null`; qualquer outro valor aponta
para uma Obra `"principal"` existente — sem derivada de derivada. Atende ao pedido de associar referências
diversas (reedições, traduções, estudos) à obra principal, cada qual com seus próprios dados.

### M7 — Dois contextos: Registro e Apresentação

- **Registro**: entrada e edição de dados.
- **Apresentação**: busca e visualização pública.

Não há contexto de curadoria, consequência direta de M2.

### M8 — `sensibilidade` e `confiabilidade`

- `sensibilidade` (`publico|restrito`, default `publico`) é o tratamento operacional de **C.A.R.E.**
  (Collective Benefit, Authority to Control, Responsibility, Ethics) sem CLPI: a fonte é obra histórica
  publicada, sem autor vivo a consultar, então a autoridade sobre a divulgação recai sobre quem
  sistematiza, exercida por este campo. Evidência `restrito` NUNCA sai no harvest para o Pluriverso nem
  aparece na Apresentação; fica acessível só no Registro.
- `confiabilidade` (`explicita|inferida`, **sem default**) distingue o uso **afirmado no trecho
  transcrito** do uso **interpretado** por quem sistematiza — é o que sustenta o "registro fiel e preciso".

Alinhamento com a arquitetura: o regime enunciativo e a rotulagem de acesso seguem o
[ADR-015](https://github.com/edalcin/Arquitetura-BioCultural/blob/main/docs/tecnico/architecture-decisions/ADR-015-regime-enunciativo-e-rotulagem-de-acesso.md)
(todo registro desta unidade é de regime `evidencia`), e a redação na fronteira segue o
[ADR-016](https://github.com/edalcin/Arquitetura-BioCultural/blob/main/docs/tecnico/architecture-decisions/ADR-016-contrato-de-harvest.md).

## Consequências

### Positivas

- "Todas as evidências de um táxon, em todas as obras" é consulta direta, não varredura (M1).
- Sem curadoria, o modelo fica mais simples, ao custo de mover a responsabilidade para quem registra (M2).
- Rastreabilidade obrigatória espécie ↔ obra via trecho transcrito (M4).
- C.A.R.E. com mecanismo concreto e verificável, sem protocolo de CLPI que não faz sentido para fonte
  histórica (M8).

### Negativas

- Integridade referencial entre as cinco entidades precisa ser garantida por quem implementa; a lista
  completa das checagens está em `data-model.md`, seção "Integridade referencial".
- Sem curadoria, um erro de registro fica público imediatamente. Correção é edição direta no Registro.
- A hierarquia de um nível (M6) não cobre "tradução de uma reedição". Registra-se a tradução apontando
  para a principal — perda de precisão aceita pela simplicidade.

## Referências

- [`data-model.md`](data-model.md) e [`spec.md`](spec.md).
- [`../naturalistas.md`](../naturalistas.md) — fonte dos requisitos de fidelidade histórica (M4, M6, M8).
- [Arquitetura BioCultural](https://github.com/edalcin/Arquitetura-BioCultural) — ADR-014, ADR-015, ADR-016.
