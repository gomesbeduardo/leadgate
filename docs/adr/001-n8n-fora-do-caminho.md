# ADR 001: n8n sai do caminho da requisição

- **Status:** Proposta (aguarda aprovação do responsável)
- **Data:** 2026-12-14
- **Decisor:** Gomes

## Contexto

Hoje o chat (`chat/index.html`) envia cada mensagem para `POST /api/chat` no serviço Node (`src/servico/app.ts`, linhas 140 a 170). O serviço repassa o histórico ao webhook do n8n (`N8N_WEBHOOK_URL`, em `docker-compose.yml`). O workflow é gerado por `scripts/gerar-workflow.mjs` em `n8n/filtro-leads.json` e faz: Webhook, `POST /preparar`, laço (tentativa, espera, nó HTTP para `/v1/messages` da Anthropic, `POST /validar`, regenerar?), Switch em `proxima_acao`, quatro saídas simuladas sem efeito e resposta. A chave da API entra como credencial do n8n (`docker/n8n-entrypoint.sh`).

Toda a regra de negócio já está no Node: montagem do prompt, construção da requisição, classificação de erro, retry, espera, regeneração com correção, prazo do turno e silêncio ficam em `src/fluxo/turno.ts`, e a validação em `src/validacao/`. O n8n só executa laço, IF, chamada HTTP e o Switch sem efeito.

Registros do `README.md` (linhas 33 a 41):

- O nó Code do n8n 2.46 quebrou o Zod. Os 68 testes passavam porque simulavam a plataforma.
- O webhook respondeu 404 enquanto o workflow estava inativo, e a avaliação terminou com código 0 e tabela vazia.

O CI (`.github/workflows/portoes.yml`, linha 27) precisa regenerar o workflow e rodar `git diff --exit-code n8n/`. O gerador fixa `allowedOrigins` em `http://localhost:8080`.

A spec 008, em escrita, divide cada turno em duas chamadas ao modelo (extração, depois resposta), com código decidindo entre elas. No n8n isso adiciona nós e idas e voltas de estado.

## Decisão

O n8n sai do caminho da requisição. O serviço Node orquestra cada turno e chama a API da Anthropic diretamente.

Um webhook de saída para eventos (lead qualificado, encaminhamento, alerta) continua. Ele permite ligar n8n, Make ou Zapier na borda, depois, para notificações, planilhas ou CRM.

Motivo dado pelo responsável: "Sinto que n8n é atraso e pode ser retirado, explicando o motivo de sair."

## Motivos

1. **Nenhuma regra mora no n8n.** O workflow repete em nós o que `src/fluxo/turno.ts` já decide. O contrato `Passo` (`{ fim: true, resultado }` ou `{ fim: false, estado, esperar_ms }`) já descreve o laço que o n8n percorre.
2. **Duas fontes de verdade.** `n8n/filtro-leads.json` é arquivo gerado, e o CI existe para impedir que ele saia de sincronia com o gerador.
3. **Incidentes.** Os dois do `README.md` vieram da plataforma, e o primeiro passou pelos testes porque eles simulavam o n8n.
4. **Spec 008.** Duas chamadas por turno e uma decisão em código entre elas ficam mais simples num laço em TypeScript, com teste unitário, do que em nós e estado trafegado por HTTP.
5. **Memória.** O `docker-compose.yml` limita o n8n a 768m e o serviço Node a 128m. Guias de dimensionamento de terceiros citam cerca de 2 GB de RAM para n8n em produção (Hostinger, https://www.hostinger.com/tutorials/n8n-vps-requirements; fonte de fornecedor de VPS, não do n8n).
6. **Licença.** A Sustainable Use License do n8n permite uso "only for your own internal business purposes or for non-commercial or personal use" (https://raw.githubusercontent.com/n8n-io/n8n/master/LICENSE.md). Rodar para uso próprio da CentralEng é permitido. Oferecer o LeadGate a outras empresas com o n8n dentro exigiria consulta ao n8n (licença Embed). Esta é uma interpretação, não parecer jurídico.

## Alternativas consideradas

- **Manter o n8n no caminho (situação atual).** Mantém a tela de orquestração visual e não exige reescrita. Mantém também os custos acima.
- **Cloudflare Workflows.** Orquestração em código, mas roda só dentro de Workers. Obrigaria a mover o serviço Node para essa plataforma.
- **Inngest ou Trigger.dev.** Workflows duráveis em código. Preço e licença não foram confirmados em fonte primária, então não entram na decisão sem essa checagem.
- **n8n só na borda (escolhida).** O turno roda no Node. O n8n, se usado, recebe eventos pelo webhook de saída.

## Consequências

### Positivas

- Um serviço a menos no Compose para a demonstração e para o desenvolvimento.
- O laço do turno passa a ter teste unitário real, sem simulação de plataforma.
- A avaliação deixa de depender do n8n estar ativo (a sonda de prontidão do executor, issue #37, sai).
- Libera os 768m do n8n.

### Negativas

- A apresentação perde a tela de orquestração visual do n8n.
- Reescrever o laço no Node custa uma fatia de trabalho e reabre o risco de regressão no comportamento de retry, espera e prazo. A comparação de avaliação do `README.md` precisa rodar de novo.
- Quem queria editar o fluxo sem código perde essa via.

### O que precisa mudar

- `src/servico/app.ts`: o handler de chat chama `iniciarTurno`, faz `fetch` à Anthropic e repete `processarResposta` até `fim: true`, respeitando `esperar_ms`.
- Remover `scripts/gerar-workflow.mjs`, `n8n/`, `docker/n8n-entrypoint.sh` e `tests/workflow.test.ts`.
- `.github/workflows/portoes.yml`: tirar os passos `npm run gerar:workflow` e `git diff --exit-code n8n/`. O mesmo vale para `CLAUDE.md` (lista de portões).
- `docker-compose.yml`: remover o serviço `n8n` e `N8N_WEBHOOK_URL`, ou mover o n8n para um perfil opcional. Mover `ANTHROPIC_API_KEY` para o serviço.
- Criar o webhook de saída de eventos, com assinatura e contrato definidos em spec própria.
- `README.md`: atualizar o diagrama de arquitetura e os trechos sobre o n8n.
- Avaliação: remover a espera pelo webhook do n8n no executor (issue #37).

## Como reverter

O histórico do git guarda `scripts/gerar-workflow.mjs`, `n8n/filtro-leads.json` e `tests/workflow.test.ts`. Para voltar, restaure esses arquivos, o serviço `n8n` no `docker-compose.yml` e os passos do CI, e aponte `N8N_WEBHOOK_URL` de novo no serviço. O laço em Node pode ficar no código como caminho alternativo atrás de uma variável, o que permite o retorno sem reescrever. Essa reversão depende de o contrato `Passo` seguir inalterado.
