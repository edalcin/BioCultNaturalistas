# Modelo de Dados — BioCultNaturalistas

**Escopo**: Registro de evidências de biodiversidade e uso tradicional em obras de naturalistas (séc. XVII–XIX)
**Status**: Proposta, sem implementação. Modelo conceitual, independente de tecnologia de armazenamento.

## Visão Geral

Este documento define o modelo conceitual de dados do BioCultNaturalistas, a partir dos requisitos de
[`spec.md`](spec.md). O modelo tem **cinco entidades independentes** — Naturalista, Viagem, Obra, Táxon e
Evidência — cada uma com seu próprio `id`, ligadas por referências lógicas (ids), não por um único
registro aninhado. Os schemas abaixo descrevem campos e regras; a forma de persistência fica a cargo de
quem implementar.

### Por que cinco entidades, não um registro único

Uma obra de naturalista pode conter **centenas de evidências de uso de biodiversidade** ao longo de
centenas de páginas (ex. Martius, Spruce). Embutir todas dentro do registro da Obra criaria um registro de
tamanho ilimitado e tornaria cara a consulta "todas as evidências deste táxon, em todas as obras".
Por isso Evidência é entidade própria, e é por ela que Táxon e Obra se associam.

### Sem estado de curadoria

Nenhuma entidade tem campo `status`: não existe fluxo de curadoria nesta unidade (ver
[ADR-002](ADR-002-modelo-de-dados-e-contextos.md), M2). Um registro é publicável no momento em que é
gravado.

## Entity Definitions

### 1. Naturalista (`Naturalista`)

**Purpose**: Representa o naturalista (ou cientista) autor da obra — sua biografia e o contexto
histórico, social e econômico de sua vinda ao Brasil.

**Schema**:
```text
{
  id: String,                      // UUID v4
  nome: String,                    // nome usual/citável, ex. "Auguste de Saint-Hilaire" (obrigatório)
  nomeCompleto: String,            // opcional
  nascimento: Number|null,         // ano, inteiro 1500-1900
  falecimento: Number|null,        // ano, inteiro 1500-1950
  nacionalidade: String,           // opcional
  formacao: String,                // ex. "médico", "botânico", "astrônomo" (opcional)
  biografia: String,               // descrição biográfica (opcional, max 20000)
  contextoVinda: {                 // por que e como veio ao Brasil (todos opcionais)
    patrocinio: String,            // ex. "Coroa Portuguesa", "Missão Científica Austríaca"
    missao: String,                // objetivo declarado da vinda
    motivacao: String,
    contextoHistorico: String,     // max 10000
    contextoSocioeconomico: String // max 10000
  },
  periodoNoBrasil: { inicio: Number, fim: Number|null },  // anos; fim null = permaneceu/indefinido
  acervos: [                       // onde os espécimes/manuscritos estão hoje (opcional)
    { instituicao: String, pais: String, tipoAcervo: String, observacoes: String }
  ],
  fontesBiograficas: [String],     // referências usadas para escrever a biografia (opcional)
  createdAt: String,
  updatedAt: String
}
```

**Validation Rules**:
- `nome`: obrigatório, string não vazia, max 300 caracteres
- `nascimento`/`falecimento`: opcionais; se presentes, inteiros; `nascimento` entre 1500-1900,
  `falecimento` entre 1500-1950; quando ambos presentes, `falecimento > nascimento`
- `periodoNoBrasil.inicio`: obrigatório, inteiro 1500-1900; `periodoNoBrasil.fim`: opcional, `null`
  permitido (permanência indefinida), quando presente `>= inicio`
- `acervos[].tipoAcervo`: texto livre alimentado por vocabulário do BioCultTermos (valores esperados:
  `botanico`, `zoologico`, `etnografico`, `paleontologico`, `manuscritos`, `iconografico`) — **não** é
  enum fechado no código, para que o BioCultTermos possa curá-lo como conceito candidato
- `biografia`: opcional, max 20000 caracteres
- `contextoVinda.contextoHistorico`/`contextoSocioeconomico`: opcionais, max 10000 caracteres cada

---

### 2. Viagem (`Viagem`)

**Purpose**: Representa o roteiro de viagem de um ou mais naturalistas — a sequência ordenada de
localidades percorridas, ponto de conexão entre a Obra (o relato) e a geografia real da observação.

**Schema**:
```text
{
  id: String,
  naturalistaIds: [String],        // min 1; referência lógica → Naturalista.id
  designacao: String,              // ex. "Viagem Filosófica", "Expedição Langsdorff" (obrigatório)
  anoInicio: Number,               // obrigatório, 1500-1900
  anoFim: Number|null,
  descricao: String,               // max 10000
  meiosDeTransporte: [String],     // opcional, vocabulário BioCultTermos
  distanciaEstimadaKm: Number|null,
  etapas: [                        // roteiro ordenado; min 1
    {
      ordem: Number,               // inteiro >= 1, único dentro da viagem
      ano: Number|null,
      localidadeHistorica: String, // topônimo como aparece na fonte (obrigatório)
      localidadeAtual: String,     // correspondência atual, se conhecida
      estado: String,              // UF atual ou "" se fora do Brasil/desconhecida
      pais: String,                // default "Brasil"
      latitude: Number|null,       // -90..90
      longitude: Number|null,      // -180..180
      precisaoGeografica: String,  // enum: "exata"|"aproximada"|"regiao"|"desconhecida"
      descricao: String,
      povosEncontrados: [String]   // vocabulário BioCultTermos
    }
  ],
  createdAt: String,
  updatedAt: String
}
```

**Validation Rules**:
- `naturalistaIds`: obrigatório, array com pelo menos 1 id existente em `Naturalista`
- `designacao`: obrigatório, max 300 caracteres
- `anoInicio`: obrigatório, inteiro 1500-1900; `anoFim`: opcional, `null` permitido, quando presente
  `>= anoInicio`
- `etapas`: obrigatório, array com pelo menos 1 etapa
- `etapas[].ordem`: obrigatório, inteiro `>= 1`, **único** dentro do array `etapas` da mesma viagem
- `etapas[].localidadeHistorica`: obrigatório, max 300 caracteres
- `etapas[].pais`: default `"Brasil"` quando ausente
- `etapas[].latitude`/`longitude`: opcionais; quando presentes, `latitude` em `[-90, 90]`, `longitude`
  em `[-180, 180]`
- `etapas[].precisaoGeografica`: **único enum fechado desta entidade**:
  `"exata"|"aproximada"|"regiao"|"desconhecida"`. Obrigatório sempre que `latitude`/`longitude`
  estiverem preenchidos; quando as coordenadas são `null`, o valor é obrigatoriamente `"desconhecida"`.
  Razão: sem este campo, uma coordenada inferida a partir de um topônimo histórico ficaria
  indistinguível de uma coordenada de fato registrada pelo naturalista — o que quebraria o requisito de
  "registro fiel e preciso" da vinda dos naturalistas ao Brasil.

---

### 3. Obra (`Obra`)

**Purpose**: Representa a referência — o relato ou obra publicada de um naturalista — incluindo edições
derivadas (reedições, traduções, estudos comentados), pela auto-relação `obraPrincipalId`.

**Schema**:
```text
{
  id: String,
  tipoRelacao: String,             // enum: "principal"|"reedicao"|"traducao"|"comentada"|"estudo"|"fac-simile"
  obraPrincipalId: String|null,    // null se e somente se tipoRelacao === "principal"
  citacaoClassica: String,         // citação bibliográfica completa, como se cita a obra (obrigatório, max 1000)
  titulo: String,                  // obrigatório, max 500
  subtitulo: String,
  autoresObra: [String],           // autoria desta obra específica (min 1) — inclui editores/tradutores/comentadores
  naturalistaIds: [String],        // naturalista(s) cuja observação a obra veicula (min 1)
  ano: Number,                     // ano desta edição (obrigatório, 1500-2100)
  anoOriginal: Number|null,        // ano da obra principal, quando esta é derivada
  localPublicacao: String,
  editora: String,
  idioma: String,                  // ISO 639-1, ex. "la", "de", "fr", "en", "pt" (obrigatório)
  volumes: Number|null,
  viagemIds: [String],             // viagens que a obra relata (pode ser vazio)
  identificadores: { doi: String, isbn: String, bhlId: String, urlDigitalizacao: String, arquivo: String },
  naturezaDoRegistro: [String],    // vocabulário BioCultTermos; esperados: "botanica","zoologica",
                                    // "etnografica","linguistica","geografica","paleontologica","medica"
  observacoes: String,
  createdAt: String,
  updatedAt: String
}
```

**Validation Rules** (validação sobre referências lógicas por id):
- `tipoRelacao`: obrigatório, enum `"principal"|"reedicao"|"traducao"|"comentada"|"estudo"|"fac-simile"`
- `tipoRelacao === "principal"` ⟺ `obraPrincipalId === null`. Qualquer outro valor de `tipoRelacao`
  exige `obraPrincipalId` apontando para uma obra existente **cujo** `tipoRelacao` seja `"principal"` —
  hierarquia de um único nível, sem derivada de derivada. Violação de qualquer lado desta regra é erro
  de validação, nunca gravação parcial.
- Uma obra com uma ou mais derivadas apontando para ela (`obraPrincipalId === esta.id`) **não pode ser
  excluída** enquanto essas derivadas existirem.
- `citacaoClassica`: obrigatório, max 1000 caracteres
- `titulo`: obrigatório, max 500 caracteres
- `autoresObra`: obrigatório, array com pelo menos 1 nome
- `naturalistaIds`: obrigatório, array com pelo menos 1 id existente em `Naturalista`
- `ano`: obrigatório, inteiro 1500-2100
- `idioma`: obrigatório, código ISO 639-1 (2 letras)
- `naturezaDoRegistro`: array (pode ser vazio no schema, mas recomenda-se pelo menos 1 valor);
  é a resposta ao requisito "os dados podem variar grandemente conforme o registro do naturalista" — a
  obra declara **quais dimensões** cobre, permitindo que a Apresentação não prometa dados que a fonte
  não tem

---

### 4. Táxon (`Táxon`)

**Purpose**: Representa a espécie citada em uma ou mais obras, com o nome exatamente como grafado na
fonte histórica e, separadamente, o nome científico aceito atualmente.

**Schema**:
```text
{
  id: String,
  nomeCientificoObra: String,      // nome exatamente como grafado na obra (obrigatório, max 300)
  autoriaNomeObra: String,         // autoria do nome como aparece na obra
  nomeCientificoAtual: String,     // nome aceito atual — ENTRADA MANUAL, sem lookup externo
  familiaAtual: String,
  statusNomenclatural: String,     // enum: "aceito"|"sinonimo"|"nao_resolvido"|"nao_verificado"
  reino: String,                   // enum: "Plantae"|"Fungi"|"Animalia"|"outro"
  nomesVernaculares: [
    { nome: String, idioma: String, povo: String, obraId: String }  // nome obrigatório; demais opcionais
  ],
  observacoes: String,
  createdAt: String,
  updatedAt: String
}
```

**Validation Rules**:
- `nomeCientificoObra`: obrigatório, max 300 caracteres
- `nomeCientificoAtual`: **entrada manual, texto livre — sem consulta automática a Flora e Funga do
  Brasil, GBIF ou outro serviço externo.** Decisão de produto (ver ADR-002 M5): a ausência de
  resolução automática é decisão, não lacuna. **Não** é vocabulário controlado do BioCultTermos:
  nomenclatura científica está fora do escopo do vocabulário da federação
  ([ADR-014](https://github.com/edalcin/Arquitetura-BioCultural/blob/main/docs/tecnico/architecture-decisions/ADR-014-nomenclatura-cientifica-fora-do-vocabulario.md),
  N1, N3) — o campo permanece dado de primeira classe do `Táxon` (N2). Só
  `nomesVernaculares[].nome` é acumulado pelo BioCultTermos como conceito candidato; a convergência
  entre os dois nomes se dá por co-ocorrência no mesmo registro do táxon (N4), não por conceito
  espelho local.
- `statusNomenclatural`: enum `"aceito"|"sinonimo"|"nao_resolvido"|"nao_verificado"`; default
  `"nao_verificado"` quando `nomeCientificoAtual` está vazio
- `reino`: enum `"Plantae"|"Fungi"|"Animalia"|"outro"`
- `nomesVernaculares[].nome`: obrigatório quando o item existe no array; demais subcampos opcionais
- **Deduplicação**: um táxon é único por `nomeCientificoObra` **normalizado** (trim, colapso de espaços
  múltiplos, minúsculas, diacríticos removidos). Duas obras que grafam exatamente o mesmo nome
  reaproveitam o mesmo registro de táxon (adicionam evidências a ele); grafias diferentes do mesmo táxon
  biológico geram registros de `Táxon` distintos, unidos apenas por `nomeCientificoAtual` igual —
  o sistema **não** funde esses registros automaticamente.

---

### 5. Evidência (`Evidência`)

**Purpose**: A entidade central do BioCultNaturalistas — o trecho transcrito de uma obra que evidencia o
uso de uma espécie pela sociedade da época, com seu contexto geográfico e sociocultural. É por esta
entidade, e não por uma relação direta, que um Táxon se associa a uma Obra.

**Schema**:
```text
{
  id: String,
  obraId: String,                  // obrigatório; referência lógica → Obra.id
  taxonId: String,                 // obrigatório; referência lógica → Táxon.id
  viagemEtapaRef: { viagemId: String, etapaOrdem: Number }|null,  // onde/quando foi observado
  citacaoNaObra: { volume: String, pagina: String, prancha: String },
  trechoTranscrito: String,        // transcrição literal do trecho-fonte (obrigatório, max 5000)
  traducaoTrecho: String,          // tradução pt-BR, quando a obra é em outro idioma
  usos: [                          // min 1
    {
      categoriaUso: String,        // obrigatório; vocabulário BioCultTermos (ex. "medicinal","alimentar",
                                    // "ritual","tecnologico","tintorial","construcao","veneno")
      descricaoUso: String,        // obrigatório, max 2000
      partesUsadas: [String],      // vocabulário BioCultTermos (ex. "raiz","folha","casca","fruto","semente","latex")
      modoDePreparo: String
    }
  ],
  contextoGeografico: {
    localidadeHistorica: String, localidadeAtual: String, estado: String, pais: String  // pais default "Brasil"
  },
  contextoSociocultural: {
    povosOuComunidades: [String],  // vocabulário BioCultTermos; designação atual/aceita
    designacaoNaObra: String,      // como o naturalista nomeou o povo (frequentemente pejorativo/arcaico)
    observacoes: String
  },
  confiabilidade: String,          // enum: "explicita"|"inferida"
  sensibilidade: String,           // enum: "publico"|"restrito"
  createdAt: String,
  updatedAt: String
}
```

**Validation Rules**:
- `obraId`: obrigatório, deve existir em `Obra`
- `taxonId`: obrigatório, deve existir em `Táxon`
- `viagemEtapaRef`: opcional; quando presente, `viagemId` deve existir em `Viagem` e `etapaOrdem`
  deve corresponder a uma etapa existente dentro de `Viagem.etapas` daquela viagem
- `trechoTranscrito`: obrigatório, max 5000 caracteres
- `usos`: obrigatório, array com pelo menos 1 item; `usos[].categoriaUso` e `usos[].descricaoUso` são
  obrigatórios por item
- `confiabilidade`: **obrigatório, sem default**, enum `"explicita"|"inferida"`. `"explicita"` quando o
  uso está afirmado no `trechoTranscrito`; `"inferida"` quando é interpretação de quem sistematiza. Não
  ter default força a escolha explícita a cada registro — é o que sustenta o requisito de "registro
  fiel e preciso" pedido para esta ferramenta. A Apresentação exibe o rótulo junto à evidência.
- `sensibilidade`: enum `"publico"|"restrito"`, default `"publico"`. É o **tratamento operacional de
  C.A.R.E. sem CLPI** (decisão ADR-002 M8). `"restrito"` remove a evidência do harvest para o
  Pluriverso e da busca pública (contexto Apresentação), mantendo-a acessível apenas no
  contexto Registro. O campo `contextoSociocultural.designacaoNaObra` existe pelo mesmo motivo ético:
  preservar o termo histórico como dado fiel da fonte, sem promovê-lo a designação corrente do povo —
  essa distinção fica em `contextoSociocultural.povosOuComunidades` (vocabulário curado).
- `contextoGeografico` coexiste com `viagemEtapaRef` **sem ser redundância**: muitas obras relatam um
  uso sem localizar a observação numa etapa específica do roteiro de viagem, e o inverso também ocorre
  (etapa conhecida, mas a localidade do uso relatado diverge da etapa). Quando ambos existem e divergem,
  `contextoGeografico` prevalece na apresentação da evidência.

---

## Data Relationships

```mermaid
erDiagram
    NATURALISTA }o--o{ VIAGEM : "naturalistaIds"
    NATURALISTA }o--o{ OBRA : "naturalistaIds"
    VIAGEM }o--o{ OBRA : "viagemIds"
    OBRA ||--o{ OBRA : "obraPrincipalId (derivada de)"
    OBRA ||--o{ EVIDENCIA : "obraId"
    TAXON ||--o{ EVIDENCIA : "taxonId"
    VIAGEM ||--o{ EVIDENCIA : "viagemEtapaRef.viagemId (opcional)"
```

**Cardinalidade**:
- 1 Naturalista participa de 0-n Viagens e é autor/fonte de 1-n Obras
- 1 Viagem tem 1-n Naturalistas e é relatada por 0-n Obras
- 1 Obra tem 1-n Naturalistas, 0-n Viagens, e 0-1 obra principal (`obraPrincipalId`); uma Obra
  `"principal"` pode ter 0-n Obras derivadas apontando para ela
- 1 Obra tem 0-n Evidências; 1 Táxon tem 0-n Evidências
- 1 Evidência referencia exatamente 1 Obra e exatamente 1 Táxon, e opcionalmente 1 etapa de 1 Viagem
- Todas as relações são **referências lógicas por id**

## Integridade referencial

Toda integridade é **validada na escrita**, antes de qualquer gravação. A lista completa de checagens:

1. **Existência de `Naturalista.naturalistaIds`**: todo id em `naturalistaIds` (de Viagem ou Obra)
   deve existir em `Naturalista`.
2. **Existência de `Obra.obraId`**: todo `obraId` referenciado por uma Evidência deve existir em
   `Obra`.
3. **Existência de `Táxon.taxonId`**: todo `taxonId` referenciado por uma Evidência deve existir em
   `Táxon`.
4. **Existência de `viagemIds`**: todo id em `Obra.viagemIds` deve existir em `Viagem`.
5. **Coerência `tipoRelacao` ↔ `obraPrincipalId`**: `tipoRelacao === "principal"` ⟺
   `obraPrincipalId === null`; quando não-nulo, deve apontar para uma Obra existente com
   `tipoRelacao === "principal"` (hierarquia de um único nível).
6. **`etapaOrdem` existente na viagem referida**: quando `Evidência.viagemEtapaRef` está presente,
   `viagemId` deve existir em `Viagem` e `etapaOrdem` deve corresponder a um item existente em
   `Viagem.etapas` daquela viagem.
7. **Bloqueio de exclusão com dependentes**: uma Obra não pode ser excluída enquanto (a) houver Obras
   derivadas apontando para ela via `obraPrincipalId`, ou (b) houver Evidências com `obraId` igual ao
   seu id. Um Táxon não pode ser excluído enquanto houver Evidências com `taxonId` igual ao seu id. Uma
   Viagem não pode ser excluída enquanto houver Obras com essa viagem em `viagemIds`, ou Evidências cujo
   `viagemEtapaRef.viagemId` a referencie. Um Naturalista não pode ser excluído enquanto houver Viagens
   ou Obras que o referenciem em `naturalistaIds`.

Toda violação destas regras é rejeitada com erro de validação antes da escrita — nunca há gravação
parcial ou estado inconsistente entre entidades.
