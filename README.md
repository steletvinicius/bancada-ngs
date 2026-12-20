# Bancada NGS

Apps web para o preparo de bibliotecas NGS, divididos pela área do laboratório. Todos os arquivos ficam na raiz do repositório (sem pastas), para facilitar o envio pelo site do GitHub.

| Arquivo | O que é |
|---|---|
| `index.html` | Portal com os módulos |
| `pre-pcr.html` | Módulo pré-PCR: bateria de testes → normalização do DNA genômico → master mix → placa de PCR |
| `simulador.html` | Simulador de testes: gera arquivos fictícios (lista do LIMS, mapas PDF, relatório do QIAgility a partir do .QAS, pacotes do pré-PCR, leituras do Qubit) com cenários prontos e o roteiro do que conferir |
| `pos-pcr.html` | Módulo pós-PCR: amplicons da PCR (um ou vários pacotes `_pre-pcr.json`, completos ou parciais) → purificação AMPure → quantificação Qubit e diluição → fragmentação → ligação dos barcodes → seleção de tamanho → amplificação secundária → purificação 1:1 → Qubit HS e pool equimolar → purificação do pool → quantificação do pool final |

## Arquivos de dados (editáveis)

Os apps leem estes arquivos toda vez que são abertos. Para mudar algo **para todos os computadores**, edite o arquivo e envie ao GitHub (Add file → Upload files, ou o lápis ✎ para editar direto no site). Em 1–2 minutos o app passa a usar a versão nova.

| Arquivo | Conteúdo | Muda quando… |
|---|---|---|
| `fluxo-pre-pcr.json` | Estrutura comum do pré-PCR: etapas, descrições e checklists | o procedimento do laboratório muda |
| `fluxo-pos-pcr.json` | Estrutura comum do pós-PCR: etapas, descrições e checklists (com cronômetros) | o procedimento do laboratório muda |
| `kits.json` | Um item por kit: QC da amostra, normalização, reagentes do master mix com volume por amostra, termociclagem e, em `posPcr`, volumes e tempos do pós-PCR | entra um kit novo ou muda uma receita |
| `tecnicos.json` | Técnicos | entra ou sai alguém |
| `reagentes.json` | Lotes e validades | chega um lote novo |
| `termocicladores.json` | Termocicladores | muda o parque de equipamentos |
| `barcodes.json` | Sequências i7/i5 de cada placa + poço de barcode, por conjunto: `alltype-384` (placas 01–04) e `gendx-384` (placas I–IV). Posição 1–384: 1ª placa = 1–96, 2ª = 97–192, 3ª = 193–288, 4ª = 289–384 | entra outro kit de barcodes |

O seletor **Protocolo** lista os kits; o app monta o protocolo juntando o fluxo do módulo com o kit escolhido. Também dá para editar pelo próprio app (**Editar protocolo** → abas Kit e Fluxo; **Cadastros**): as alterações valem logo naquele computador e o app oferece **Baixar** o arquivo atualizado para enviar ao GitHub.

### `kits.json`

```json
{
  "atualizadoEm": "03/11/2026",
  "kits": [
    {
      "id": "alltype-ngs-11-loci-meia",
      "nome": "Altype NGS 11 Loci - meia receita",
      "versao": "0.3",
      "descricao": "…",
      "qc": { "concMinima": 7, "razao260280Min": 1.6, "razao260280Max": 2.1 },
      "normalizacao": {
        "concAlvo": 7,
        "volumeFinal": 4.3,
        "modoPadrao": "qiagility",
        "volumeMinimoRobo": 1,
        "volumeMortoDiluente": 15,
        "abaixoDoAlvoUsarPuro": true,
        "ajusteAutomatico": true,
        "itensManuaisNoFim": true,
        "bancada": { "volumePreparo": 20, "volumeMinimo": 1, "volumeMaximo": 100 }
      },
      "masterMix": {
        "nome": "Alltype multiplex",
        "volumeReacao": 10,
        "volumeDNA": 4.3,
        "excedentePercentual": 10,
        "reagentes": [
          { "nome": "Alltype Buffer", "volumePorAmostra": 2 },
          { "nome": "AllType Polimerase", "volumePorAmostra": 0.4 }
        ]
      },
      "termociclagem": [
        { "etapa": "Desnaturação inicial", "temperatura": "95 °C", "tempo": "3 min", "ciclos": "1" }
      ],
      "avisos": [],
      "posPcr": {
        "limpezaAmplicons": {
          "nome": "Purificação AMPure 0,6×",
          "volumeAmostra": 10,
          "razaoBeads": 0.6,
          "volumeEtanol": 50,
          "lavagensEtanol": 2,
          "etanolPercentual": 75,
          "volumeEluicao": 13.5,
          "volumeTransferencia": 12.5,
          "excedentePercentual": 10,
          "reagentes": { "beads": "AMPure XP beads", "etanol": "Etanol absoluto", "eluicao": "Low TE" },
          "excedenteEtanolPercentual": 20,
          "tempos": { "ambientarBeadsMin": 30, "ligacaoMin": 5, "etanolSeg": 30, "eluicaoMin": 2 }
        },
        "quantificacao": {
          "metodo": "Qubit dsDNA BR", "volumeInput": 1, "massaAlvo": 50, "volumeFinal": 17.5,
          "diluente": "Água livre de nuclease", "volumeMinimo": 1, "casasDecimais": 1,
          "fracaoAmostragem": 0.30, "fracaoFaixa": 0.15, "faixaMin": 20, "faixaMax": 50,
          "qubit": { "padroes": 2, "volumePadrao": 10, "volumeTrabalho": 200, "diluicaoReagente": 200, "excedentePercentual": 10 },
          "reagentes": { "kit": "Qubit dsDNA BR Assay Kit" },
          "tempos": { "incubacaoMin": 2 }
        },
        "mixFragmentacao": {
          "nome": "Mix de fragmentação", "volumeAmostra": 17.5, "excedentePercentual": 10,
          "reagentes": [
            { "nome": "AllType Fragmentase", "volumePorAmostra": 4.5 },
            { "nome": "AllType Fragmentation Buffer", "volumePorAmostra": 2.5 }
          ]
        },
        "mixLigacao": {
          "nome": "Mix de ligação", "volumeAmostra": 24.5, "excedentePercentual": 10,
          "reagentes": [ { "nome": "Água Ultrapura", "volumePorAmostra": 12.5 }, { "nome": "Alltype Ligase buffer", "volumePorAmostra": 5.0 } ],
          "barcode": { "nome": "AllType Barcode", "volumePorAmostra": 2.0, "placas": ["01", "02", "03", "04"] }
        }
      }
    }
  ]
}
```

- Volumes em µL; concentrações em ng/µL. `volumePorAmostra` é o volume de cada reagente por reação; o app multiplica pelo número de reações + excedente.
- A soma dos reagentes + `volumeDNA` deve dar `volumeReacao`; o app avisa se não fechar.
- `modoPadrao`: `"qiagility"` ou `"bancada"`.
- Em `posPcr.limpezaAmplicons`, o volume de beads por poço é `razaoBeads × volumeAmostra`; os nomes em `reagentes` são os usados para escolher o lote. `excedenteEtanolPercentual` é a margem do etanol 75% (independente do excedente das beads).
- Em `posPcr.quantificacao`: o app sugere quantificar os controles + `fracaoAmostragem` das amostras; `fracaoFaixa` delas na faixa de DNA inicial `faixaMin`–`faixaMax` ng/µL e o restante nos extremos (mais baixa e mais alta). Volume de amplicon = `massaAlvo` ÷ concentração, completado com `diluente` até `volumeFinal`; poços sem leitura usam a mediana das leituras.
- Na quantificação, volumes calculados abaixo de `volumeMinimo` (1 µL) são arredondados para 1 µL (sem pré-diluição). A mediana usa os volumes calculados originais, sem arredondar, e só o resultado é arredondado para 1 µL quando ficar abaixo disso. Nos amplicons quantificados, o técnico marca “Usei o calculado”; desmarcado, o poço usa o volume da mediana.
- Em `posPcr.mixLigacao`, `barcode.conjunto` aponta o conjunto de sequências padrão em `barcodes.json` (na etapa, o técnico pode escolher outro conjunto); `reagentes` é o mix comum; o `barcode` é adicionado à parte, um por poço (placa de `placas` + poço A1–H12). O app autopreenche a partir do primeiro poço informado (por coluna, passando para a próxima placa depois do H12), não aceita a mesma placa + poço em dois amplicons e registra, neste navegador, os barcodes já usados em rodadas anteriores.
- Blocos de purificação (`limpezaAmplicons`, `selecaoTamanho`, `limpezaBiblioteca`, `limpezaPool`): `volumeBeads` fixa o volume de beads (senão, `razaoBeads × volumeAmostra`); `selecao` (`volumeBeadsNegativa`, `volumeTransferencia1`, `volumeBeadsPositiva`, `volumeDescarte`) faz a seleção dupla; `tuboUnico: true` trata a purificação como um tubo só (pool).
- Blocos de mix do pós-PCR (`mixFragmentacao`, `mixLigacao`, `mixAmplificacao`) aceitam `termociclagem` (mesmo formato do pré-PCR), mostrada na etapa.
- `pool`: `volumeMaximo` (µL da biblioteca menos concentrada), `volumeMinimoPool` e `concMinimaPool` (o Low TE só completa o pool até onde a concentração continua ≥ esse valor), `referencia` padrão (`min`, `tukey`, `p10`, `q1`; o técnico pode trocar na tela ou digitar um valor manual). O controle negativo entra com `volumeControleNegativo` (padrão: `volumeMaximo`).
- `poolFinal`: `alvoNm` (padrão 4) e, opcionalmente, `tamanhoMedioPb` para calcular a molaridade.
- Um kit sem o bloco `posPcr` (ou sem um dos sub-blocos) mostra a etapa correspondente como “sem parâmetros”.
- Para um kit novo, copie um bloco `{ … }` inteiro, mude `id` e `nome`, e separe os kits com vírgula. Evite mudar o `id` de um kit em uso: as corridas e os pacotes guardam esse id.

### `fluxo-pre-pcr.json` e `fluxo-pos-pcr.json`

Lista `etapas`, cada uma com `id`, `nome`, `tipo` e checklist. Tipos: `ficha` (ficha da corrida, primeira etapa de cada módulo), `intake` (bateria), `normalize`, `mastermix`, `plate` no pré-PCR; `handoff` (pacotes do pré-PCR), `cleanup` (purificação com beads), `quant` (quantificação e diluição), `barcode` (mix de ligação + barcode por poço), `pool` (Qubit HS de todas e pool equimolar), `poolqc` (quantificação final) e `mix` (mix com reagentes por poço, ex.: fragmentação) no pós-PCR. Nas etapas do pós-PCR, `"parametros"` aponta o sub-bloco de `posPcr` do kit.

- Um item de texto é um passo de bancada que o técnico marca.
- `{ "texto": "...", "auto": "<chave>" }` é marcado pelo app quando ele comprova a ação: `txt-loaded`, `maps-loaded`, `intake-ok`, `qas-generated`, `postrun-ok`, `lots-ok`, `cycler-set`, `handoff-done`, `pkg-loaded`, `pkg-ok`, `quant-sel`, `quant-done`, `bc-ok`, `pool-read`, `pool-ok`, `poolqc-read`, `wells-done`, `ficha-op`, `ficha-ok`.
- `"quando": "has-manual"` faz o item aparecer só quando há poços a completar à mão.
- `"timer": "ligacaoMin"` dá cronômetro ao item (chaves de `tempos` terminadas em `Min` são minutos; em `Seg`, segundos). `"alerta": true` destaca o item.
- `"icone": "magneto"` (placa na rack magnética) ou `"icone": "gelo"` mostra o ícone ao lado do passo; a etapa exibe no topo os ícones dos seus passos. `"icones": ["gelo"]` na etapa força o ícone no topo.
- Nos textos do pós-PCR, `{beads}`, `{amostra}`, `{razao}`, `{etanol}`, `{etanolPct}`, `{eluicao}`, `{transferencia}`, `{reagenteBeads}`, `{reagenteEluicao}` `{etanolTotal}`, `{etanolAbs}`, `{etanolAgua}`, `{etanolMargem}`, `{reagenteEtanol}` (purificação); `{input}`, `{massa}`, `{volumeFinal}`, `{trabalhoTotal}`, `{trabalhoReagente}`, `{trabalhoTampao}`, `{tubosQubit}`, `{volTrabalhoAmostra}`, `{volTrabalhoPadrao}`, `{volPadrao}`, `{reagenteQubit}` (quantificação); `{mixPorPoco}`, `{amostra}`, `{reagente1}`, `{reagente2}` (mix); `{barcodeVol}`, `{reagenteEnzimas}` (ligação); e os nomes em `tempos` são trocados pelos valores do kit.
- **Ordem na tela.** `{ "secao": "Título" }` abre um trecho novo do checklist; `{ "painel": "nome" }` encaixa ali um quadro da etapa. Assim a tela segue a ordem de preparo (o que retirar e descongelar → tabela de volumes → como preparar → quanto distribuir → mapa de execução → termociclador). Quadros por tipo de etapa: `intake` arquivos, bateria · `normalize` modo, placa-reacao, deck, relatorio (QIAgility), planilha, gabarito (bancada) · `mastermix`/`mix` mix, programa, execucao · `plate` mapa · `handoff` baterias, placa-rodada, mapa · `cleanup` reagentes, etanol, execucao · `quant` selecao, qubit, leituras, diluicao, execucao · `barcode` modo, indices, mix, programa, execucao · `pool` qubit, leituras, referencia, montagem, execucao (equimolar) ou volume, execucao (volumes iguais) · `poolqc` qubit, leitura. Quadro não citado no checklist aparece no fim da etapa. Os marcadores não mudam a contagem dos passos.
- Não mude o `id` das etapas: as corridas salvas usam esses ids.

**Sequências de etapas por kit (`variantes`).** O `fluxo-pos-pcr.json` tem, além de `etapas` (sequência do AllType), o bloco `variantes`, com sequências próprias de outros kits. O kit escolhe a sua com `posPcr.fluxo` no `kits.json` (ex.: `"fluxo": "ngsgo"`). Kits sem `posPcr.fluxo` usam `etapas`.

- `"quando": "placa-completa"` / `"placa-parcial"` mostra o item conforme o modo de uso da placa de índices; `"quando": "pool-completar"` só quando o pool precisa ser completado com diluente.
- Na etapa `barcode`, o kit pode ter `modos` (cada um com `nome`, `reagentes`, `fases` e, se o mix chega ao poço por transferência, `volumeIndice`) e `barcode.preDispensado: true` para índices secos na placa. `{volumeIndice}` e `{volumeFinal}` ficam disponíveis no texto.
- `"fases": [["chave", "Rótulo"], …]` em um bloco do `posPcr` troca as fases da execução por poço daquela etapa.
- Na etapa `pool`, `"modo": "volumeIgual"` monta o pool com o mesmo volume de cada biblioteca, sem Qubit individual (`{volumePorBiblioteca}`, `{volumeTransferir}`, `{volumePool}`, `{lowTE}`, `{diluente}`).
- Na etapa `poolqc`, `"fatorNm"` converte ng/µL em nM pelo fator do fabricante (nM = ng/µL × fator), sem precisar do tamanho médio.

### Pós-PCR NGSgo (meia receita)

Tirado do workbook GenDx *NGSgo Illumina edition 10-2023* (aba 3. Library prep, protocolos 3A–3E, e aba 4), com todos os volumes de reação pela metade:

| Etapa | Meia receita |
|---|---|
| Quantificação e normalização | Qubit dsDNA BR de parte dos amplicons (controles + 30%), como no AllType; cada poço recebe 125 ng em 12 µL (calculado ou pela mediana; abaixo de 1 µL, 1 µL) |
| Fragmentação, end-repair e dA-tailing | 12 µL de amplicon normalizado + 4,25 µL de mix: água 0,125 · End Prep Buffer 1,625 · Fragmentase Buffer 1 · Fragmentase Enzyme 0,75 · End Prep Enzyme 0,75 (16,25 µL). 25 °C 20 min · 70 °C 10 min · 15 °C |
| Ligação do adaptador | 16,25 µL + 4,625 µL de mix: água 0,5 · Ligase Mix 3,75 · Ligation Enhancer 0,25 · Adapter AD-IL 0,125. 20 °C 15 min · 15 °C |
| Limpeza 0,45× | 9,4 µL de beads em 20,875 µL; 3 × 100 µL de etanol 80%; eluição em 6,25 µL; 5 µL seguem para a indexação |
| Indexação (NGSgo-IndX) | Placa completa: 6,25 µL de HiFi PCR Mix na placa IndX + 5 µL de eluído. Placa parcial: 7 µL de HiFi nos poços de índice, 6,25 µL do índice ressuspendido para o eluído. Total 11,25 µL. 98 °C 30 s · 10 × (98 °C 10 s, 65 °C 30 s, 72 °C 30 s) · 72 °C 5 min · 15 °C |
| Pool | volumes iguais (1–10 µL por biblioteca), pool de pelo menos 50 µL; 50 µL seguem para a purificação |
| Purificação do pool 0,6× | 30 µL de beads em 50 µL; 2 × 400 µL de etanol 80%; eluição em 33 µL; recuperar 30 µL |
| Pool final | Qubit HS com 5 µL; nM = ng/µL × 1,9; diluir a 4 nM para o MiSeq |

Excedente dos mixes: 15% (o workbook usa 10%). Todos os valores podem ser ajustados no bloco `posPcr` do kit.

### `tecnicos.json`, `reagentes.json`, `termocicladores.json`

```json
{ "atualizadoEm": "dd/mm/aaaa", "tecnicos": [ { "nome": "Nome do técnico" } ] }
```
```json
{ "atualizadoEm": "03/11/2026", "reagentes": [
  { "nome": "Nome do reagente (igual ao kits.json)", "lote": "número do lote", "validade": "dd/mm/aaaa" }
] }
```
```json
{ "atualizadoEm": "dd/mm/aaaa", "termocicladores": [ { "id": "ID do equipamento", "descricao": "modelo e sala" } ] }
```

No `reagentes.json`, use o mesmo nome do reagente no `kits.json` para o lote aparecer primeiro na lista daquele componente. Validade em dd/mm/aaaa.

## Rodadas do pós-PCR

- Carregue um ou mais pacotes `_pre-pcr.json`. Em cada placa, clique nos poços, nas colunas ou nas filas para escolher o que entra na rodada; os botões Todos, Só pendentes e Nenhum ajudam.
- Com uma bateria só, a placa nova pode **manter as posições** da placa de PCR ou ser **compactada**; com várias baterias, os poços são compactados em sequência, por coluna, e a etapa de purificação mostra a tabela origem → poço novo.
- O app registra, neste navegador, quais poços de cada bateria já entraram em uma rodada. Ao carregar a mesma bateria numa rodada seguinte (Limpar → Nova corrida), esses poços vêm desmarcados e marcados como “já em outra rodada”. Remover a bateria da rodada libera os poços.

## Ficha da corrida (lotes e operador)

No pré-PCR, uma corrida nova não tem protocolo escolhido: na ficha, o cabeçalho mostra só o seletor de protocolo, e as demais etapas ficam bloqueadas até a escolha. O nome da bateria, o técnico e a data aparecem no cabeçalho a partir da segunda etapa. Se a ficha ficar incompleta, o app deixa seguir, mas mostra a pendência no cabeçalho das outras etapas.

Os nomes de operador e os lotes não têm valores padrão no app nem no GitHub (`tecnicos.json` e `reagentes.json` vêm vazios). O navegador guarda os nomes e lotes já usados e os sugere nas próximas corridas; ao escolher um lote já usado, a validade é preenchida.

Cada módulo começa pela **Ficha da corrida**: operador e lote/validade dos itens que o kit define em `kits.json → fichaLotes`. Hoje, no AllType:

- pré-PCR: **AllType Primer** (lote e validade; o nome é o do reagente comercial no `kits.json`) e **Caixa do kit** (batch e validade; cobre os demais reagentes do master mix);
- pós-PCR: **Caixa de reagentes de preparo de biblioteca** (lote e validade; cobre os mixes de fragmentação, ligação e amplificação e as placas de barcode).

O preenchimento pode ser à mão ou por planilha: **Baixar modelo da planilha (.xlsx)**, preencher a coluna Valor no Excel (validade em dd/mm/aaaa ou como data) e **Carregar planilha preenchida** (.xlsx ou .csv). **Repetir os lotes da última corrida** reaproveita a última ficha completa deste navegador para o mesmo kit e módulo. As etapas mostram o lote vindo da ficha; reagentes que nenhum item cobre (beads, etanol, Qubit, Low TE) ficam como “não controlado”. A ficha vai no pacote do pré-PCR (`lotSheet`) e no registro da biblioteca (`lotSheets`).

```json
"fichaLotes": {
  "pre": [
    { "id": "primer", "nome": "AllType Primer", "tipo": "Lote", "reagentes": ["AllType Primer"] },
    { "id": "caixa", "nome": "Caixa do kit (primer e demais reagentes)", "tipo": "Batch", "etapas": ["pcr-mm"] }
  ],
  "pos": [
    { "id": "caixa-biblioteca", "nome": "Caixa de reagentes de preparo de biblioteca", "tipo": "Lote", "etapas": ["mix-fragmentacao", "ligacao-barcodes", "amplificacao-secundaria"] }
  ]
}
```

`reagentes` lista os reagentes que o item cobre; `etapas`, as etapas cujos reagentes (os que não estão em outro item) ele cobre. Um kit sem `fichaLotes` volta ao registro de lote por reagente em cada etapa.

## Normalização: corridas parciais e bancada

- **QIAgility com mais placas de estoque que posições no deck** (o modelo tem 4): o app divide a normalização em corridas parciais, na mesma placa de reação. Cada corrida tem o seu deck, o seu .QAS (`…_parte1.QAS`, `…_parte2.QAS`) e o seu relatório pós-corrida; a validação junta os relatórios e só fica OK quando todos estão carregados. O controle positivo (bloco R1) e o controle negativo entram na corrida 1.
- **Bancada**: a opção “Arredondar volumes” troca DNA e água por µL inteiros (a água é recalculada para manter a concentração perto do alvo); a tabela mostra o valor exato e a concentração resultante, e avisa quando o desvio passa de 5%. O **gabarito de pipetagem** mostra a placa de origem e a de destino por fase (água, DNA, placa de reação): o técnico clica no poço em que vai trabalhar, vê de onde tirar e quanto pipetar, e marca “Feito”; os poços de destino mudam de cor conforme a tarefa avança.

## Progresso e execução por poço

- O progresso é salvo neste navegador a cada ação (o cabeçalho mostra a hora do último salvamento). Ao tentar fechar a janela com uma corrida em andamento, o navegador pede confirmação.
- **Corridas** lista as últimas 6 corridas com progresso neste navegador (dá para voltar a uma corrida depois de “Limpar”), baixa ou abre o arquivo da corrida e, no Chrome/Edge, liga o **salvamento automático em arquivo**: a cada alteração, a corrida é gravada num arquivo do computador. Use-o em computadores que apagam os dados do navegador ao fechar (janela anônima, perfil de convidado).
- Nas etapas com transferência por poço (purificações, pipetagem da diluição, mixes, barcodes e pool), o mapa da placa é clicável: o técnico marca cada poço ao pipetar, por fase (por exemplo, “Diluente” e “Amplicon”). A chave automática `wells-done` comprova que todas as fases foram marcadas.

## Simulador de testes

`simulador.html` gera dados fictícios (IL sempre começando por 9, nomes inventados, mapas com a marca “DADOS SIMULADOS”) para testar os cenários do app, sempre com um roteiro do que conferir:

- **Pré-PCR · bateria**: lista do LIMS (.txt) e mapas (.pdf) nos cenários bateria completa, placa cheia (94 + 2), bateria pequena, pendências da consolidação (amostra só na lista ou só no mapa, iniciais diferentes, ordem trocada, IL repetido) e qualidade/ajustes do DNA (abaixo do alvo, 260/280 fora da faixa, DNA < 1 µL, diluente < 1 µL).
- **Pré-PCR · relatório**: a partir do .QAS gerado pelo app, cria o relatório pós-corrida (.htm, formato QIAgility) aplicando a regra do robô; cenários sem erros, com desvios (volume, status, poço ausente, amostras trocadas) e com ajuste não previsto; opção de “modo virtual”.
- **Pós-PCR · pacotes**: uma bateria, duas baterias para unir, bateria com problemas e kits diferentes.
- **Pós-PCR · Qubit**: leituras BR (amplicons) e HS (bibliotecas) no formato `código;valor`, com distribuições típicas, extremos, outlier baixo, cauda baixa ou muitas baixas, mais a leitura do pool final.

Mesma semente → mesmos arquivos, para repetir um teste. O campo “Colar leituras” do pós-PCR aceita só o valor, `poço;valor` ou `código;valor`.

## Registro da biblioteca

Na última etapa do pós-PCR, **Baixar registro (.json)** gera `<rodada>_biblioteca.json` (schema `bancada-ngs/biblioteca`): por poço, código IL_INICIAIS, bateria e poço de origem, DNA inicial, Qubit do amplicon, normalização usada, barcode (conjunto, placa + poço, posição 1–384 e sequências i7/i5 com seus IDs), razão 260/280 do DNA, Qubit HS, volume no pool e massa relativa; mais a referência do pool, o pool final e os lotes de todos os reagentes.

## Módulo 03 · Carga no MiSeq (`carga-miseq.html`)

Recebe um ou mais registros de biblioteca do pós-PCR (`…_biblioteca.json`) e segue o protocolo 5 do workbook GenDx:

1. **Ficha da corrida:** flow cell (V2 Nano, Micro ou Standard), cartucho (300 ou 500 ciclos) e PhiX (lote e data de diluição; aviso após 21 dias).
2. **Bibliotecas finais:**
   - Confere os índices de todas as amostras: par i7 + i5 idêntico bloqueia; até 2 bases de diferença nos dois índices gera aviso.
   - Usa a concentração do registro. Se a quantificação não é de hoje, sugere requantificar; a nova leitura em ng/µL é convertida para nM como no pós-PCR.
   - Cada biblioteca tem um peso (fração de leituras por amostra).
3. **Diluição a 4 nM:** cada biblioteca em água (10 µL de biblioteca + água). Com mais de uma, combinação proporcional a amostras × peso.
4. **NaOH 0,2 N:** 200 µL de NaOH 1 N + 800 µL de água; volume ajustável.
5. **Desnaturação:** 5 µL do pool + 5 µL de NaOH por 5 min, depois 990 µL de HT1 gelado (20 pM).
6. **PhiX e diluição final:** concentração em pM e % de PhiX escolhidos pelo técnico, em 700 µL; carga de 600 µL.
7. **Carga e sample sheet:**
   - Ciclos da corrida: 300 (reads de 154) por padrão; 500 (reads de 254) só com cartucho de 500. Cartucho de 500 aceita corrida de 300.
   - A sample sheet (.csv) segue o modelo da GenDx: 10 colunas, `Sample_ID` = código com hífen, `Sample_Name`/`Sample_Plate`/`Sample_Project` com o sufixo do kit (`kits.json → sampleSheet.sufixo`), `Sample_Well` = `Plate_<placa>_<poço>`.
   - Sample_ID repetido entre bibliotecas é renomeado.

Parâmetros em `kits.json → equipamentos → miseq → carga`; checklists em `fluxo-carga-miseq.json`.

## Planilha de lotes do laboratório

Um único arquivo (.xlsx ou .csv) com todos os reagentes rastreados, de todos os kits e módulos.

- **Formato:** uma linha por lote disponível, com as colunas `codigo`, Reagente, Kit · módulo, Modelo, Lote, Validade, Data de diluição e Observação. O código vem de `kits.json → fichaLotes → codigo`.
- **Modelo:** baixe-o na ficha de qualquer módulo; ele já traz uma linha por item rastreado. Para cadastrar outro lote do mesmo reagente, copie a linha.
- **Uso:** carregue o arquivo na ficha de qualquer módulo. Ele fica guardado no navegador e vale para os três módulos.
- **Na ficha:**
  - cada item mostra a lista dos seus lotes;
  - se houver um único lote dentro da validade, ele é preenchido sozinho;
  - o lote escolhido vai para o registro da corrida.

## Indexação NGSgo (2 usos por poço)

A reação é montada sempre na placa das amostras, com 5 µL de eluído + 6,25 µL de índice ressuspendido.

- **1º uso de um poço:** o índice seco é ressuspendido com 14 µL de HiFi PCR Mix (receita original), com repouso de 3 min, vórtex e spin.
- **2º uso:** só se retiram 6,25 µL.

O app sabe qual é o caso pelo registro de barcodes usados deste navegador (`barcode.usosPorPoco` no kit):
- bloqueia poços já usados 2 vezes;
- o autopreenchimento pula esses poços.

## Versão do app

A versão vigente e o histórico ficam em `versao.json`. O `build.py` grava a versão na página inicial (`index.html`) e no cabeçalho de cada módulo; a cada mudança, acrescente uma entrada no histórico e gere de novo. Se a página inicial e um módulo mostram versões diferentes, algum arquivo não foi atualizado no GitHub.

## Código-fonte

`pre-pcr.html` e `pos-pcr.html` são gerados por `python3 build.py` a partir do mesmo motor (`fonte-app.html`, `fonte-core.js`) mais `fonte-modelo-qiagility.qas`, o fluxo de cada módulo e `kits.json` (as cópias embutidas só são usadas se os arquivos do site não puderem ser lidos). Não é preciso rodar o build para mudar dados: basta editar os `.json`.

## Publicar no GitHub Pages

**Settings → Pages → Deploy from a branch**, branch `main`, pasta `/ (root)`. Endereços: `https://<usuario>.github.io/bancada-ngs/`, `…/pre-pcr.html` e `…/pos-pcr.html`.

Tudo roda no navegador. Listas do LIMS, mapas PDF, relatórios do QIAgility e pacotes são lidos localmente e não saem do computador. O app guarda apenas os códigos `IL_INICIAIS`, nunca nomes de pacientes.

Formato do pacote entregue ao pós-PCR: `pacote-pre-pcr-v1.md`.
