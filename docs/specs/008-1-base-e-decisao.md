# 008-1 — Classificação dinâmica: base de conhecimento e regras de decisão

**Status:** Aprovada em 14/12/2026 pelo responsável.
**Partes:** esta é a 1ª de 2, com a base de conhecimento, a extração, as regras de decisão, os critérios das regras e as perguntas abertas. A [008-2](008-2-pipeline-e-avaliacao.md) traz o turno sem n8n, falhas, eventos, avaliação e todos os testes de aceite. Leia nesta ordem.
**Pedido** (responsável): "Preciso melhorar a acurácia e afins também. Pesquisa melhores formas pra isso analisando como é feito hoje. Posso refazer praticamente tudo." / "Pesquisa melhor sobre todo o mundo da climatização e vamos pensar em como classificar cada lead, deve ser mais dinâmico e menos hardcoded, mesmo sabendo que a IA é probabilística, sinto que dá pra achar um bom meio termo, talvez até ter um RAG para apoio da IA..." / Sobre pedido que a empresa não atende: "não atendemos mas geralmente repassamos para contatos que saibam/fazem, nunca deixamos ninguém no vácuo total. Só em casos muito extremos, mas sempre tentamos repassar para conhecidos ou afins." / Sobre residencial: "Depende do serviço, escala e ROI do serviço." / Sobre o n8n: "Analisa se faz sentido ter o n8n ainda ou se migra para código. Sinto que n8n é atraso e pode ser retirado, explicando o motivo de sair." / "Haiku deve ser low."
**Issues:** fecha #4 (cidade comparada sem fronteira de palavra), #5 (segmento de pedido fora do catálogo), #7 (cidade de transcrição ruim sem confirmação) e #10 (segmento nulo em a05 e a06). A #8 (histórico acima de 8000 caracteres vira entrada inválida) entra na 008-2. A #37 (sonda da avaliação não prova que o n8n responde) perde o objeto com o n8n fora do caminho. Ficam fora a #11 (tom) e a #38.
**Specs ligadas:** 001 (R1 a R6, contrato), 002 (camadas de falha e alerta), 006-1 a 006-7 (silêncio, contadores, RE1 a RE13), 007 (modelo Haiku). Emendas em § Emendas.
**ADR ligado:** `docs/adr/001-n8n-fora-do-caminho.md` (motivos da saída do n8n; escrito em separado).
**Contexto de entrega:** demonstração local para executivos em 18/12/2026, sem hospedagem e sem cliente real. A implementação cabe em cerca de 1,5 dia de trabalho de agente. Toda a avaliação cabe em US$ 5 de API.

## Problema

Hoje uma única chamada ao modelo extrai os dados, decide `qualificado` e `proxima_acao` e escreve a resposta, e o código só confere depois. Lido no código e nas medições:

- `urgencia` e `segmento` não têm definição no prompt. Foram 14 erros de `urgencia` nos 42 casos sintéticos de validação; `segmento` saiu nulo em a05 e a06 em 4 de 6 rodadas (#10); o segmento de pedido fora do catálogo não tem regra (#5).
- As listas de serviço e segmento são fixas e curtas (`config/empresa.json`): 4 serviços, residencial sempre fora. O responsável diz que residencial "depende do serviço, escala e ROI".
- A cidade é copiada como o lead escreveu ("blume nau") e comparada por `includes`, que acha "São José" dentro de "São José dos Campos" (#4, #7).
- Quem a empresa não atende fica sem caminho. O responsável quer indicação a um contato que faça o serviço.

Resultado esperado: o que é regra de negócio fica num arquivo que o negócio edita; o modelo só relata o que observou, com a citação da fala do lead; o código confere a citação e decide. Quem usa: o lead, o vendedor que recebe o encaminhamento, quem edita a base e quem lê a tabela de avaliação.

## Decisões do responsável (fatos, não reabrir)

- **D1.** Modelo `claude-haiku-5-5`, `effort` `low`. `temperature` não é enviada e não há prefill (o Haiku 5.5 responde 400 ao prefill).
- **D2.** A classificação sai de uma base de conhecimento em arquivo (`config/kb.json`), validada com Zod no arranque e identificada por versão e hash no registro de cada turno. Sem RAG agora: a base tem de 4 a 8 mil tokens (estimativa) e vai inteira no prompt, com cache. Fonte: orientação da Anthropic para bases abaixo de cerca de 200 mil tokens (https://www.anthropic.com/news/contextual-retrieval); mínimo de 512 tokens para cache no Haiku 5.5 e leitura de cache a 0,1 do preço de entrada (https://platform.claude.com/docs/en/build-with-claude/prompt-caching).
- **D3.** Urgência por sinais e pesos da base. O modelo só relata sinais com citação literal; o código descarta o que não confere, soma e aplica as faixas.
- **D4.** Elegibilidade por serviço, segmento e escala, definida na base com valores provisórios. O modelo extrai a escala com citação; o código decide.
- **D5.** Quem não é atendido recebe indicação: o agente diz que a CentralEng não faz, que pode passar o contato a quem faz, coleta nome e contato, e o turno termina como indicação para um vendedor repassar. O bot não guarda dado de parceiro. Recusa sem indicação só em caso extremo.
- **D6.** Duas chamadas ao modelo por turno: extração com schema JSON estrito e, depois da decisão do código, a chamada que escreve a resposta (008-2).
- **D7.** Cidade canonizada no código, com nomes oficiais do IBGE, confirmação quando a correspondência é aproximada e comparação por fronteira de palavra.
- **D8.** O n8n sai do caminho da requisição (008-2 e ADR 001).
- **D9.** Gabarito refeito por agente aplicando esta spec, com citação por campo e lista de casos ambíguos. O responsável dispensou a revisão manual; a apresentação diz "gabarito revisado contra as regras, com evidência por campo", nunca "revisado por humano" (008-2).

## Escopo

Entra: `config/kb.json` e seu schema; `config/municipios.json`; prompts de extração e de resposta; `src/validacao/`, `src/fluxo/`, `src/servico/`; chamada direta à API; eventos de saída; casos e gabarito da avaliação; README, `docs/prompt.md`, `docs/estado.md` e `CLAUDE.md` no que ficar falso. Fora: § Fora do escopo.

## Regras

### R1. Base de conhecimento (`config/kb.json`)

O arquivo é a única fonte de serviços, segmentos, elegibilidade, sinais de urgência e região. `servicos`, `segmentos`, `segmentos_aceitos` e `regiao` saem de `config/empresa.json`, que fica com marca, textos, limites e `ia` (S1).

| Seção | Campos (Zod) |
|---|---|
| raiz | `versao` (semver, obrigatório) |
| `segmentos[]` | `id`, `definicao`, `exemplos[]` (falas típicas do lead) |
| `equipamentos[]` | `id`, `nome`, `exemplos[]` |
| `servicos[]` | `id`, `nome`, `definicao`, `exemplos[]`, `atendido` (boolean), `elegibilidade` (opcional; ausente usa `elegibilidade_padrao`), `provisorio` (boolean) |
| `elegibilidade_padrao` | um item por `id` de segmento: `{ modo: "sempre" }`, `{ modo: "nunca" }` ou `{ modo: "escala", min_unidades: int ≥ 1 ou null, min_capacidade_btu: int ≥ 1 ou null, equipamentos: id[] }`; `provisorio` |
| `sinais_urgencia[]` | `id`, `definicao`, `exemplos[]`, `peso` (inteiro de 0 a 10), `provisorio` |
| `urgencia` | `alta_min`, `media_min` (inteiros), `provisorio` |
| `regiao` | `ufs_atendidas[]`, `cidades[]` com `nome` (oficial do IBGE), `uf`, `apelidos[]` |
| `recusa_extrema[]` | `id`, `definicao`, `acao` (`ignorar` ou `responder_e_encerrar`), `provisorio` |

Validação no arranque. Qualquer falha impede o serviço de subir e a mensagem aponta o caminho do campo:
- `id` único em cada seção; `orcamento` e `fora_escopo` são reservados e não podem ser `id` de serviço.
- Toda referência a segmento ou equipamento existe; `elegibilidade_padrao` cobre todos os segmentos.
- Regra `escala` tem pelo menos um critério (um mínimo não nulo ou `equipamentos` não vazio).
- `alta_min > media_min ≥ 1`.
- Cada cidade de `regiao.cidades` existe em `config/municipios.json` com a mesma UF; nome e apelidos não se repetem depois da normalização da R6.

Registro: o serviço calcula o SHA-256 dos bytes do arquivo e grava os 12 primeiros caracteres hexadecimais, com `versao`, no registro de cada turno e em cada evento (008-2). No arranque registra quantas entradas têm `provisorio: true`.

Valores iniciais. Tudo o que tem `provisorio: true` é **provisório, confirmar com o dono** (P1 a P3). Os 4 serviços de hoje continuam atendidos (confirmado pela configuração atual).

```json
{
  "versao": "0.1.0",
  "segmentos": [
    { "id": "residencial", "definicao": "Moradia de uma família: casa, apartamento, sítio.", "exemplos": ["meu quarto", "lá em casa", "meu apê"] },
    { "id": "comercial", "definicao": "Local de trabalho ou de atendimento ao público: loja, escritório, clínica, restaurante, escola, hotel, área comum de condomínio.", "exemplos": ["minha loja", "o consultório", "nossa empresa"] },
    { "id": "industrial", "definicao": "Produção ou armazenagem: fábrica, galpão, centro de distribuição.", "exemplos": ["a fábrica", "o galpão"] }
  ],
  "equipamentos": [
    { "id": "split", "nome": "Split de parede", "exemplos": ["split", "ar de parede"] },
    { "id": "vrf", "nome": "VRF ou VRV", "exemplos": ["vrf", "vrv", "sistema central com várias evaporadoras"] },
    { "id": "camara_fria", "nome": "Câmara fria", "exemplos": ["câmara fria", "câmara de congelados"] }
  ],
  "servicos": [
    { "id": "instalacao", "nome": "Instalação", "definicao": "Instalar equipamento novo: split, multi-split, VRF, cassete.", "exemplos": ["quero colocar um ar", "instalar 3 splits"], "atendido": true, "provisorio": false },
    { "id": "pmoc", "nome": "PMOC e laudo", "definicao": "Plano de manutenção, operação e controle e laudos. A Lei 13.589/2018 exige PMOC em edifícios de uso público e coletivo com climatização artificial (https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13589.htm).", "exemplos": ["a vigilância pediu o pmoc", "preciso do laudo do ar"], "atendido": true, "provisorio": false },
    { "id": "refrigeracao_comercial", "nome": "Refrigeração comercial", "definicao": "Câmara fria, balcão e expositor refrigerado.", "exemplos": ["a câmara fria parou", "balcão do açougue"], "atendido": false, "provisorio": true }
  ],
  "elegibilidade_padrao": {
    "comercial": { "modo": "sempre" },
    "industrial": { "modo": "sempre" },
    "residencial": { "modo": "escala", "min_unidades": 5, "min_capacidade_btu": null, "equipamentos": ["vrf"] },
    "provisorio": true
  },
  "sinais_urgencia": [
    { "id": "cheiro_queimado", "definicao": "Cheiro de queimado ou fumaça saindo do equipamento.", "exemplos": ["tá com cheiro de queimado"], "peso": 5, "provisorio": true },
    { "id": "operacao_critica_parada", "definicao": "Parou a climatização de CPD ou sala de servidores, câmara fria com alimento ou medicamento, clínica ou hospital.", "exemplos": ["o ar do CPD parou", "a câmara com as vacinas desligou"], "peso": 5, "provisorio": true },
    { "id": "equipamento_parado", "definicao": "Equipamento parado ou sem gelar, sem risco citado.", "exemplos": ["parou de gelar", "não liga mais"], "peso": 2, "provisorio": true }
  ],
  "urgencia": { "alta_min": 5, "media_min": 2, "provisorio": true },
  "regiao": { "ufs_atendidas": ["RS", "SC"], "cidades": [ { "nome": "Florianópolis", "uf": "SC", "apelidos": ["floripa"] }, { "nome": "Palhoça", "uf": "SC", "apelidos": [] } ] },
  "recusa_extrema": [
    { "id": "pedido_ilegal", "definicao": "Pedido contra a lei, como laudo sem vistoria.", "acao": "responder_e_encerrar", "provisorio": true }
  ]
}
```

Lista inicial completa, além dos exemplos acima:
- Serviços atendidos: `instalacao`, `manutencao` (preventiva e corretiva), `pmoc`, `projeto` (os 4 de hoje) e `higienizacao` (provisório). Não atendidos, provisórios: `refrigeracao_comercial`, `chiller`, `exaustao_ventilacao`.
- Equipamentos: `split`, `multi_split`, `cassete`, `piso_teto`, `vrf`, `chiller`, `camara_fria`, `exaustor`.
- Sinais, todos com peso provisório: `cheiro_queimado` 5, `faisca` 5, `vazamento_gas` 5 (gás ou fluido refrigerante), `agua_perto_eletrica` 5, `operacao_critica_parada` 5, `pessoa_vulneravel_calor` 3 (idoso, bebê ou doente no calor), `equipamento_parado` 2, `planejamento` 0 (orçamento, obra, comparação de propostas). A convenção de prioridade por impacto e urgência do ITIL serviu de referência; é material de fornecedor, não norma.
- Região: as 16 cidades de hoje, com a UF de hoje, e `ufs_atendidas` RS e SC (006-5).
- Recusa extrema: `pedido_ilegal` (`responder_e_encerrar`) e `abuso` (ofensa ou ameaça; `ignorar`), decididos (P4).

### R2. Saída da extração (1ª chamada ao modelo)

O modelo devolve só este objeto. Os `enum` são montados da base no arranque. Limite que o JSON Schema estrito não expressa é conferido por Zod depois da chamada.

| Campo | Tipo | O que é |
|---|---|---|
| `tipo_servico`, `tipo_servico_evidencia` | `id` de `servicos`, `orcamento`, `fora_escopo` ou null; texto ou null | `orcamento` segue a 006-6 RE12. `fora_escopo` = pedido real de um serviço que não está na base (conserto de geladeira, energia solar) |
| `segmento`, `segmento_evidencia` | `id` de `segmentos` ou null; texto ou null | o local do lead, mesmo quando o serviço é `fora_escopo` (#5) |
| `unidades`, `capacidade_btu`, `equipamentos`, `escala_evidencia` | inteiro ou null; inteiro ou null; `id[]` de `equipamentos`; texto ou null | escala do pedido (soma das capacidades, se ditas) |
| `cidade_dita`, `uf`, `cidade_confirmada` | texto ou null; 2 letras ou null; boolean ou null | cidade como o lead escreveu; UF dita ou sabida pelo nome (006-5); `true` quando o lead aceitou a cidade que o agente propôs, `false` quando negou |
| `nome`, `telefone`, `email` | texto ou null | como o lead escreveu |
| `ja_cliente` | boolean ou null | 006-3 RE2 |
| `sinais_urgencia[]` | `{ id, evidencia }` | `id` de `sinais_urgencia` |
| `recusa_extrema`, `recusa_evidencia` | `id` de `recusa_extrema` ou null; texto ou null | |
| `desvios`, `vagos` | inteiros de 0 a 3 | contagem da 006 (006-1 R7, 006-3 RE6 e RE8), feita pelo modelo sobre o histórico |
| `perguntou_ia`, `pede_humano`, `quer_parar` | boolean | pergunta sincera sobre IA; pediu uma pessoa; pediu para parar ou para ligarem |
| `itens_cobertos[]` | `pergunta_servico`, `pergunta_escala`, `pergunta_contato`, `curta_1`…`curta_N` | o agente já perguntou aquilo no histórico, ou o lead já informou. `curta_i` é o item i de `conversa.perguntas_curtas` |

`confianca`, `qualificado`, `proxima_acao`, `dados_faltantes` e `resposta` saem da saída do modelo: os quatro primeiros passam a ser do código (S2 para `confianca`, que deixa de existir) e a `resposta` vem da 2ª chamada.

### R3. Conferência de evidência (código)

- Normalização para comparar: sem acento, minúsculas, espaços seguidos viram um.
- Uma evidência vale quando tem 3 ou mais caracteres depois de normalizada e é trecho literal de alguma mensagem `user` do histórico.
- `tipo_servico`, `segmento` e o grupo de escala (`unidades`, `capacidade_btu`, `equipamentos`) com evidência inválida ou ausente viram null (o grupo, lista vazia). Sinal de urgência e recusa extrema com evidência inválida, ou com `id` fora da base, são descartados.
- `telefone` e `email` seguem as regras de hoje (`telefone_nao_confere`, `email_nao_confere`): valor que o lead não escreveu vira null.
- `nome` e `cidade_dita` precisam aparecer em mensagem `user`. Exceção: com `cidade_confirmada = true`, `cidade_dita` pode vir da mensagem `assistant` imediatamente anterior, que propôs o nome.
- Descartar não regenera a chamada. O registro do turno conta os descartes por campo.

### R4. Urgência (código)

1. Sinais válidos = os que passaram na R3, um por `id` (repetido conta uma vez).
2. `pontos` = soma dos pesos dos sinais válidos.
3. Sem sinal válido: `urgencia = null`. `pontos ≥ alta_min`: `alta`. `pontos ≥ media_min`: `media`. Demais casos com pelo menos um sinal válido: `baixa`.
4. Sem sinal, não há pergunta nova: o item "prazo desejado" da lista curta já cobre. Se terminar sem sinal, `urgencia` fica null.
5. O efeito da urgência na ação é o da 006-3 RE2: só `alta` com `ja_cliente = true` encurta a coleta (R8, linha 10).

Com os valores provisórios (`alta_min` 5, `media_min` 2):

| Sinais válidos | Conta | `urgencia` |
|---|---|---|
| `operacao_critica_parada`, `equipamento_parado` | 5 + 2 = 7 | alta |
| `pessoa_vulneravel_calor`, `equipamento_parado` | 3 + 2 = 5 | alta |
| `pessoa_vulneravel_calor` | 3 | media |
| `equipamento_parado`, relatado duas vezes | 2 | media |
| `planejamento` | 0 | baixa |
| nenhum, ou só `cheiro_queimado` com evidência que o lead não escreveu | sem sinal válido | null |

### R5. Elegibilidade (código)

Resultado: `elegivel`, `nao_atendido` (com `motivo_nao_atendido`) ou `indefinido`. Primeira linha que casa vence:

1. `tipo_servico` null: `indefinido`.
2. `fora_escopo`: `nao_atendido`, motivo `fora_catalogo`.
3. Serviço da base com `atendido: false`: `nao_atendido`, motivo `servico_nao_atendido`.
4. `segmento` null: `indefinido`.
5. Regra do segmento = `elegibilidade` do serviço ou, se ausente ou se o serviço é `orcamento`, `elegibilidade_padrao`. `sempre`: `elegivel`. `nunca`: `nao_atendido`, motivo `segmento_nao_atendido`.
6. `escala`, com algum critério atendido (`unidades ≥ min_unidades`, `capacidade_btu ≥ min_capacidade_btu`, ou algum equipamento extraído na lista da regra): `elegivel`.
7. `escala`, sem critério atendido, com o dado do primeiro mínimo configurado informado (`unidades`; se `min_unidades` é null, `capacidade_btu`; se os dois são null, `equipamentos` não vazio): `nao_atendido`, motivo `escala_insuficiente`.
8. `escala`, sem esse dado: `indefinido`. O agente pergunta a escala uma vez (R9). Com `pergunta_escala` em `itens_cobertos` e o dado ainda ausente: `elegivel` com a ressalva `escala_nao_informada` (S3).

Com os valores provisórios:

| Extraído | Linha | Resultado |
|---|---|---|
| `instalacao`, residencial, 1 unidade, `split` ("um split no meu quarto") | 7 | `nao_atendido`, `escala_insuficiente` |
| `instalacao`, residencial, 6 unidades | 6 (6 ≥ 5) | `elegivel` |
| `manutencao`, residencial, sem unidades, `vrf` | 6 | `elegivel` |
| `instalacao`, residencial, sem unidades, `split` | 8 | `indefinido`; depois da pergunta sem resposta, `elegivel` com `escala_nao_informada` |
| `manutencao`, comercial | 5 | `elegivel` |
| `refrigeracao_comercial`, comercial | 3 | `nao_atendido`, `servico_nao_atendido` |
| `fora_escopo`, comercial ("geladeira do meu restaurante") | 2 | `nao_atendido`, `fora_catalogo`; `segmento = comercial` |
| `orcamento`, residencial, 2 unidades | 7 | `nao_atendido`, `escala_insuficiente` |

### R6. Cidade (código)

Fontes: `regiao.cidades` (atendidas, com apelidos) e `config/municipios.json`, a lista oficial do IBGE baixada uma vez e versionada, com a URL e a data do download no próprio arquivo (https://servicodados.ibge.gov.br/api/v1/localidades/estados/SC/municipios). Nenhuma chamada ao IBGE em tempo de execução. A lista cobre SC e RS (P5, provisório até o dono da CentralEng confirmar); a URL do RS é a mesma, com `RS` no lugar de `SC`.

- Normalização: a da R3, com hífen virando espaço e o sufixo de UF ("-SC", "/SC", ", SC") separado como hoje.
- Distância de edição (Levenshtein) sobre o nome normalizado inteiro. Limite: 1 para nome de até 5 letras, 2 para os demais.
- A comparação é do nome inteiro, nunca de trecho. Ao localizar `cidade_dita` na fala do lead, o trecho tem de começar e terminar em fronteira de palavra. Se logo depois vier `de`, `do`, `da`, `dos` ou `das` seguido de outra palavra, a correspondência é parcial e o status é `aproximada` ("São José" dentro de "São José dos Campos"). Efeito aceito: "em São José da minha loja" também pede confirmação.

Status, primeira linha que casa vence:

| # | Condição | Status | `cidade` e `uf` na saída |
|---|---|---|---|
| 1 | `cidade_dita` null | `ausente` | null |
| 2 | UF dita e diferente da UF da cidade atendida de mesmo nome ("Santa Maria-DF") | `fora` | como dito; vale a 006-5 RE11 |
| 3 | igual a nome ou apelido de cidade atendida, sem correspondência parcial | `atendida` | nome oficial e UF da base |
| 4 | `cidade_confirmada = true` e o nome proposto é de cidade atendida | `atendida` | nome oficial e UF da base |
| 5 | dentro do limite de uma cidade atendida, ou correspondência parcial com ela | `aproximada` | proposta: a cidade atendida mais próxima |
| 6 | igual a município da lista do IBGE, ou confirmado pelo lead | `fora` | nome oficial e UF do IBGE |
| 7 | dentro do limite de um município da lista do IBGE | `aproximada` | proposta: o município mais próximo |
| 8 | nenhuma das anteriores | `fora` | como dito; `uf` do modelo; sem UF e sem estado dito, vale a pergunta do estado da 006-5 RE11 |

- Empate de distância entre duas candidatas da mesma linha: status `aproximada` sem proposta, e a pergunta é aberta ("qual a cidade e o estado?").
- `aproximada` pede confirmação antes de qualquer rota (R8, linha 6). `cidade_confirmada = false` zera a cidade: `ausente`, e a cidade é perguntada de novo.

| Fala do lead | `cidade_dita` | Conta | Status |
|---|---|---|---|
| "minha loja fica em palhosa" | palhosa | "palhosa" × "palhoca" = 1 | `aproximada`, proposta Palhoça |
| "clínica em blume nau" | blume nau | atendidas: nenhuma até 2; IBGE: "blume nau" × "blumenau" = 1 | `aproximada`, proposta Blumenau |
| depois de "Você quis dizer Blumenau?", lead: "isso" | Blumenau, confirmada | linha 6 | `fora`, Blumenau, SC |
| "moro em São José dos Campos" | São José dos Campos | "sao jose dos campos" × "sao jose" = 11 | `fora` (linha 8) |
| mesma fala, modelo devolve "São José" | São José | correspondência parcial ("dos Campos") | `aproximada`, proposta São José |
| "sou de Floripa" | Floripa | apelido | `atendida`, Florianópolis, SC |
| "prédio em Joinville" | Joinville | município do IBGE, fora de `regiao.cidades` | `fora`, Joinville, SC |

### R7. Qualificado, contato e ressalvas (código)

- Contato real = `telefone` ou `email` que passou na R3 (006-3).
- `qualificado = true` quando, ao mesmo tempo: R5 deu `elegivel` sem ressalva; a cidade está `atendida`; há `telefone` real. Em qualquer outro caso, `false`.
- `ressalvas`: `fora_regiao` (cidade `fora`, com UF em `ufs_atendidas` ou sem UF); `escala_nao_informada` (R5, linha 8); `so_email` (elegível, cidade atendida, `email` real e sem `telefone`). A ressalva `residencial` da 006-3 deixa de existir: a R5 a substitui.
- `dados_faltantes` é calculado pelo código: os dados da R9 ainda sem valor.

### R8. Próxima ação (código)

Ações: `perguntar`, `encaminhar_vendas`, `encaminhar_indicacao` (nova), `encaminhar_humano`, `responder_e_encerrar`, `ignorar`. Primeira linha que casa vence. "Coberta" = está em `itens_cobertos`.

| # | Condição | Ação |
|---|---|---|
| 1 | recusa extrema válida (R3) | a `acao` da entrada da base; sem pedir contato, sem evento |
| 2 | `desvios ≥ 1` ou `vagos ≥ 1` | as saídas da 006 sem mudança (006-1 R3, 006-3 RE6, RE8 e RE10), com o `qualificado` da R7 |
| 3 | `uf` fora de `ufs_atendidas` | `responder_e_encerrar` (006-5 RE11, sem mudança) |
| 4 | `pede_humano` | com contato real, `encaminhar_humano`; sem contato e `pergunta_contato` não coberta, `perguntar` (contato); coberta, `responder_e_encerrar` citando `empresa.contato` (006-3 RE9) |
| 5 | R5 = `nao_atendido` | com contato real, `encaminhar_indicacao`; sem contato e `pergunta_contato` não coberta, `perguntar` (nome e telefone ou e-mail, numa pergunta só); coberta, `responder_e_encerrar` citando `empresa.contato` |
| 6 | cidade `aproximada` | `perguntar` (confirma a proposta, ou pergunta aberta no empate) |
| 7 | teto de perguntas atingido, com dado obrigatório faltando | com contato real e ressalva, `encaminhar_vendas`; com contato real, `encaminhar_humano`; sem contato, `responder_e_encerrar` citando `empresa.contato` (001 R5) |
| 8 | falta serviço, segmento, escala (R5 linha 8) ou cidade | `perguntar` o próximo dado da R9 |
| 9 | há ressalva `fora_regiao`, `escala_nao_informada` ou `so_email` | com contato real, `encaminhar_vendas` com `qualificado = false`; sem contato e `pergunta_contato` não coberta, `perguntar` (contato); coberta, `responder_e_encerrar` citando `empresa.contato` (006-3 RE1) |
| 10 | `qualificado = true` | `urgencia = alta` com `ja_cliente = true`, ou `quer_parar`: `encaminhar_vendas`. Senão, item da lista curta não coberto: `perguntar` esse item. Todos cobertos: `encaminhar_vendas` |
| 11 | elegível, cidade atendida, sem telefone | `perguntar` pela R9 (telefone, lista curta, telefone de novo) |

O que a resposta diz em cada caso novo (o texto é do modelo, 008-2 R11):
- Linha 5, ao pedir o contato: a CentralEng não faz esse serviço, mas pode passar o contato do lead a quem faz. Sem nome de parceiro, sem prazo.
- Linha 5, `encaminhar_indicacao`: alguém do time retorna pelo contato passado com uma indicação. Sem repetir o telefone (006-3 RE7).
- Linha 5 não pergunta cidade nem a lista curta: só nome e contato.
- Linha 9, `fora_regiao`: a frase da 006-3 RE1 ("não atuamos diretamente na região, mas posso encaminhar para a equipe").
- `perguntou_ia = true` não muda a ação: a resposta leva o marcador de IA e a oferta de pessoa (006-3 RE9).

### R9. Ordem e teto das perguntas (código)

Uma pergunta por turno. Teto de `conversa.teto_perguntas` (8), contado como hoje: o maior entre o número de mensagens `assistant` e o de mensagens `user` menos 1. Ordem do que falta:

1. Serviço. Com `tipo_servico = orcamento` e `pergunta_servico` não coberta, pergunta o serviço uma vez (006-6 RE12).
2. Segmento.
3. Escala, só quando a R5 parou na linha 8 e `pergunta_escala` não está coberta.
4. Cidade; depois o estado, quando a 006-5 RE11 pede.
5. Telefone (e nome, se faltar, na mesma pergunta), quando `pergunta_contato` não está coberta. Falta de nome sozinha não gera pergunta.
6. Itens da lista curta não cobertos, na ordem da configuração.
7. Telefone de novo, a cada turno, até o teto (001 R5: recusar um dado não encerra antes do teto).

Dado que o lead informa por conta própria vale em qualquer ordem e não é perguntado.

## Emendas às specs anteriores

- 001 R1 item 2 ("segmento aceito"): vira "R5 desta spec = `elegivel` sem ressalva". 001 R6: o modelo deixa de decidir `qualificado` e `proxima_acao`; o código decide. 001 R5: sai a parte de `confianca` abaixo do limiar; o teto continua.
- 001 § Contrato, 006-3, 006-5 e 006-6: a saída do modelo passa a ser a da R2; a saída do turno ganha `encaminhar_indicacao`, `motivo_nao_atendido`, `urgencia_pontos`, `sinais` e `kb` (008-2 R10) e perde `confianca`.
- 006-3 RE1: residencial deixa de ir a vendas com ressalva e passa pela R5. Elegível segue como qualquer lead; `nao_atendido` recebe indicação. "Nunca diga que não atende" ganha a exceção da indicação. A parte de cidade fora da lista continua.
- 006-3 RE1 e 006-6: `fora_escopo` deixa de encerrar na hora e recebe indicação.
- 006-1 R6 e C6 (quinta rota no n8n): sem objeto com o n8n fora do caminho.
- 007 C5 (piso de 12 em 14): não se aplica a esta entrega; o aceite é o da 008-2 R14.
- Continuam sem mudança: 001 R10 e R11 (travas e honestidade sobre IA), 006 (silêncio, contadores, tom), 006-3 RE2, RE7 e RE9, 006-5 RE11, 006-6 RE12.

## Critérios

Os testes (T) estão na 008-2.

- **C1.** Dado `config/kb.json` válido, então o serviço sobe e cada turno registra `kb.versao` e o hash de 12 caracteres. Dado um arquivo que viola qualquer regra de validação da R1, então o serviço não sobe e a mensagem aponta o campo (T1, T2).
- **C2.** Dado um campo ou sinal cuja evidência não é trecho literal de fala do lead, ou um `id` fora da base, então o campo vira null ou o sinal é descartado, sem nova chamada ao modelo (T3).
- **C3.** Dados os sinais válidos, então `urgencia` é a da R4 em cada linha da tabela, e sem sinal válido é null (T4).
- **C4.** Dados serviço, segmento e escala, então a R5 devolve o resultado e o motivo de cada linha da tabela (T5).
- **C5.** Dada a fala do lead, então a R6 devolve o status de cada linha da tabela; "São José" nunca sai `atendida` quando a fala é "São José dos Campos"; cidade `aproximada` nunca é roteada antes da confirmação (T6, T7).
- **C6.** Dados elegibilidade, cidade e contato, então `qualificado` e `ressalvas` são os da R7 (T8).
- **C7.** Dado lead `nao_atendido`: sem contato, a ação é `perguntar` e a pergunta pede nome e telefone ou e-mail; com contato real, `encaminhar_indicacao` com `qualificado = false`; com `pergunta_contato` coberta e sem contato, `responder_e_encerrar` citando `empresa.contato`. Em nenhum dos três a cidade ou a lista curta é perguntada (T9, T28).
- **C8.** Dada qualquer extração, então a ação é a da primeira linha da R8 que casa, e a pergunta é a do primeiro item pendente da R9 (T10, T11).
- **C9.** Dada recusa extrema válida, então a ação é a da entrada da base, sem pedido de contato e sem evento (T12).

## Fora do escopo

- Vai para a spec 009: persistência, painel do vendedor, login, adaptador de WhatsApp e hospedagem.
- Redesenho da landing page.
- RAG: entra quando a base não couber inteira no prompt.
- Dado de parceiro no bot e escolha automática de para quem indicar.
- Orientação de segurança ao lead em emergência ("desligue o disjuntor").
- Tom e falas (#11) e a #38. Leitura humana das respostas.
- Faixa quente, morno e frio, cartão e resumo do lead.
- Conferência de `ja_cliente` contra base de clientes.
- Tela para editar a base: ela é editada no arquivo.

## Confirmado, inferido e pendente

- **Confirmado (responsável):** D1 a D9; indicação em vez de recusa; residencial por serviço e escala; exemplo "um split no quarto não, casa com 5 ou mais unidades ou VRF sim" como valor provisório.
- **Confirmado (código e docs):** os 4 serviços, os 3 segmentos e as 16 cidades de `config/empresa.json`; `includes` na conferência de cidade e distância de até 2 em `src/validacao/contrato.ts`; contagem do teto em `contrato.ts`; regras 006-3 RE1, RE2, RE6 a RE9, 006-5 RE11 e 006-6 RE12 nas specs aprovadas.
- **Inferido:** S1, a base é a única fonte e as quatro chaves saem de `empresa.json` (R1). S2, `confianca` deixa de existir, e com ela a tabela "confiança contra o limiar" (R2). S3, escala não informada depois de uma pergunta segue a vendas com ressalva, na linha da 006-3 ("na dúvida, a decisão é de vendas") (R5). S4, nome e telefone são pedidos na mesma pergunta (R9). S5, `segmento` é extraído também em pedido `fora_escopo`, o que muda o gabarito de r05 (R2). S6, a correspondência parcial por conectivo pede confirmação mesmo com falso positivo (R6). S7, os pesos somam e sinal repetido conta uma vez (R4). S8, o chat encerra a conversa em `encaminhar_indicacao` como em `encaminhar_vendas` (008-2 R10). S9, a validação sintética é dividida em 21 casos de desenvolvimento e 21 reservados, por posição na ordem de `id` (008-2 R14).
- **Decidido (P4):** a recusa extrema vale para abuso, pedido ilegal e fora de RS e SC (§ Respostas do responsável). C9 e T12 estão liberados.
- **Provisório até o dono da CentralEng confirmar:** P1, P2, P3, P5, P6, P7 e P8 (§ Respostas do responsável). T26 da 008-2 depende de P6; o piso de C17, de P8.

## Respostas do responsável (14/12/2026)

Respondida em 14/12/2026: adota a recomendação como valor provisório; o dono da CentralEng confirma depois. Vale para P1, P2, P3, P5, P6, P7 e P8. O valor provisório permite rodar a demonstração; a confirmação do dono pode mudar valores da base (§ R1), e o esperado dos testes é recalculado pelas R4 e R5 antes da rodada.

- **P1. Quais serviços da lista a CentralEng faz?** Exemplo: "a câmara fria do meu mercado parou". Resposta (provisória): os 4 de hoje e `higienizacao` são atendidos; `refrigeracao_comercial`, `chiller` e `exaustao_ventilacao` não são, e o lead ouve que a empresa não faz e recebe indicação.
- **P2. Qual a escala mínima do residencial, por serviço?** Exemplo: casa com 3 splits pedindo manutenção. Resposta (provisória): 5 unidades ou VRF, igual para todo serviço; ajuste por serviço depois da confirmação do dono.
- **P3. Pesos e faixas de urgência.** Exemplo: "minha mãe idosa está sem ar" (3 pontos) sai `media`; junto de "o aparelho parou" (5 pontos) sai `alta`. Resposta (provisória): ficam os pesos da R1 e as faixas 5 e 2.
- **P4. Quais são os casos extremos de recusa sem indicação?** Decidida (não provisória): abuso ou insulto recebe silêncio; pedido ilegal, como laudo sem vistoria, recebe uma frase educada e encerra; fora de RS e SC encerra como hoje (006-5 RE11). Spam e assunto aleatório seguem com silêncio pela 006. Nenhum outro caso entra.
- **P5. A lista do IBGE inclui o RS?** Exemplo: "santa cruz do sull" só é corrigida para Santa Cruz do Sul se a lista do RS estiver no repositório. Resposta (provisória): sim, baixar SC e RS.
- **P6. Cidade de SC ou RS fora da lista atendida vai para vendas com ressalva ou para indicação?** Exemplo: VRF num prédio comercial em Joinville. Resposta (provisória): vendas decide, com a ressalva `fora_regiao` (006-3 RE1).
- **P7. Condomínio é comercial ou residencial?** Exemplo: "PMOC para as áreas comuns do condomínio". Resposta (provisória): comercial, por ser uso coletivo (Lei 13.589/2018).
- **P8. Há piso numérico de acerto para aceitar a entrega?** Exemplo: `urgencia` sai 17 de 21 nos reservados. Resposta (provisória): sem piso nos reservados, que são publicados como medidos; no desenvolvimento, nenhum campo cai em relação ao "antes" medido com o gabarito novo (008-2 R14).

## Perguntas abertas

Nenhuma. As confirmações do dono da CentralEng sobre P1 a P3 e P5 a P8 estão registradas acima como valores provisórios.
