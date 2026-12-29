---
name: pesquisa-juridica-lex
description: Pede ao Lex uma pesquisa jurídica completa, comum ou profunda. O Lex planeja, busca, lê, confere as fontes e redige a resposta, com os créditos do Lex da conta. Use quando o usuário pedir pesquisa completa, parecer ou comparação, citar o Lex, aceitar a oferta da pesquisa Lex ou quiser retomar uma conversa Lex anterior. Para achar uma decisão, ler uma norma ou conferir uma citação, use as skills de busca direta.
allowed-tools: mcp__iajus__pesquisa_juridica_lex, mcp__plugin_iajus-juris_iajus__pesquisa_juridica_lex, mcp__iajus__pesquisa_profunda_lex, mcp__plugin_iajus-juris_iajus__pesquisa_profunda_lex, mcp__iajus__consultar_tarefa_lex, mcp__plugin_iajus-juris_iajus__consultar_tarefa_lex, mcp__iajus__listar_conversas_lex, mcp__plugin_iajus-juris_iajus__listar_conversas_lex, mcp__iajus__consultar_conversa_lex, mcp__plugin_iajus-juris_iajus__consultar_conversa_lex, mcp__iajus__abrir_painel_iajus, mcp__plugin_iajus-juris_iajus__abrir_painel_iajus
---

# Pesquisa jurídica com o Lex

Se a conexão retornar 401 ou pedir autenticação, oriente a reconexão no host: no ChatGPT, reconectar a IAJUS pelas configurações da conexão; no Codex, executar `codex mcp login iajus` e reiniciar a sessão. Não peça tokens ou senhas no chat. Se uma ferramenta continuar ausente após autenticação, informe a indisponibilidade nesta conexão; não invente alias nem responda o mérito jurídico de memória.

Use cada ferramenta Lex só se estiver listada nesta conexão; se nenhuma estiver, diga que a pesquisa Lex não está disponível, sem inventar outro nome nem imitá-la com várias buscas.

## Quando usar

- Só com o pedido do usuário (pesquisa completa, parecer, comparação, «pergunte ao Lex») ou com o aceite da sua oferta. A profunda, só quando ele pedir pesquisa profunda ou aceitar a oferta dela.
- Achar uma decisão, um precedente ou uma norma, ler um documento e conferir uma citação são trabalho das ferramentas diretas, que não usam créditos do Lex. Se elas não resolverem, ofereça a pesquisa Lex.
- A pesquisa comum e a profunda usam os créditos do Lex da conta. Diga isso quando o assunto surgir, sem números.
- Não prometa tempo de resposta, análise de peças nem execução automática em segundo plano pelo host.

| Tarefa | Ferramenta |
|---|---|
| Pesquisa comum | pesquisa_juridica_lex |
| Pesquisa longa, como tarefa | pesquisa_profunda_lex |
| Acompanhar uma pesquisa em andamento | consultar_tarefa_lex |
| Interromper uma pesquisa profunda | cancelar_tarefa_lex |
| Achar e reler uma conversa anterior | listar_conversas_lex, consultar_conversa_lex |
| Rever uma pesquisa e conferir as suas fontes | abrir_painel_iajus |

## Pesquisa comum

consulta e chave_idempotencia são obrigatórias; contexto, restricoes e conversa_id são opcionais.

```json
{"consulta": "O STJ admite dano moral in re ipsa em caso de vazamento de dados pessoais?", "chave_idempotencia": "pesq-20261006-0001", "restricoes": "Apenas STJ e STF, de 2020 em diante."}
```

- Preserve a pergunta, os fatos e os limites do usuário. Tribunal, período e espécie («só acórdãos», «também monocráticas») vão em restricoes. Número de processo vai inteiro em consulta, como o usuário o escreveu.
- chave_idempotencia: 8 a 128 letras, dígitos, ponto, sublinhado, dois-pontos ou hífen. Uma chave nova por pesquisa nova. Guarde a chave e os argumentos para poder repetir a mesma chamada.
- O Lex exclui doutrina. Se o usuário a pedir, preserve o pedido, informe a indisponibilidade devolvida e ofereça a busca direta de obras de acesso aberto (skill pesquisar-jurisprudencia).
- Quando conclui, traz resposta_markdown, fontes e cobertura.
- em_execucao com consulta_id: a mesma pesquisa continua no serviço. Não crie chave nova. Depois de cerca de um minuto, chame consultar_tarefa_lex com o consulta_id, no máximo cinco vezes por rodada. Se seguir pendente, diga isso e que o usuário pode pedir a retomada mais tarde.
- Timeout ou perda da resposta: o resultado é desconhecido, não é falha. Repita a mesma chamada, com a mesma chave e os mesmos argumentos, no máximo cinco vezes por rodada. Nunca reutilize a chave com argumentos diferentes.

## Pesquisa profunda

pesquisa_profunda_lex recebe os mesmos argumentos e devolve um consulta_id, que é um recibo, não um resultado. Avise que a pesquisa começou e que usa créditos do Lex. Acompanhe com consultar_tarefa_lex:

```text
consultar_tarefa_lex  {"consulta_id": "<consulta_id recebido>"}
```

- na_fila e em_execucao são andamento. concluida traz o campo resultado; falhou, tempo_esgotado e cancelada encerram sem resultado.
- Consulte com espaço entre as chamadas e informe prazo_execucao. Se a conversa seguir, retome depois pelo mesmo consulta_id: começar de novo gastaria créditos outra vez. Consultar não gasta.
- cancelar_tarefa_lex vale só para a profunda e só quando o usuário pedir a interrupção. cancelamento_solicitado ainda não confirma; só cancelada confirma. Não prometa devolução de créditos.
- O cancelamento exige confirmação do usuário pelo host. Por isso cancelar_tarefa_lex fica fora de allowed-tools: sua presença no catálogo não autoriza executá-lo automaticamente. Não contorne uma confirmação indisponível ou recusada.
- Se o host confirmar uma inscrição em MCP Events para esta consulta, espere por ela; o evento consulta.finalizada diz o estado, não a resposta: chame consultar_tarefa_lex antes de apresentar fontes. Sem inscrição confirmada, acompanhe pela ferramenta. events/list e events/subscribe são métodos do host, não ferramentas.

## Conversas

- Para perguntas seguintes do mesmo assunto, reutilize o conversa_id recebido, com chave nova; omita-o num assunto novo. Nunca o mostre nem o peça ao usuário, nem o consulta_id.
- A conversa fica disponível por sete dias desde a criação (conversa_expira_em ou expira_em). Ler e continuar não prolongam o prazo, e o fim do prazo não quer dizer que os dados foram apagados.
- Para achar uma anterior, quando o usuário pedir: listar_conversas_lex. consulta procura só no começo do título, que vem da primeira pergunta. Siga proximo_cursor até null, mesmo depois de uma página vazia, antes de dizer que não há. Mostre título, data e número de perguntas.
- consultar_conversa_lex traz as perguntas e respostas; continue com proximo_inicio até null. As fontes não vêm: para revê-las, abra a pesquisa em abrir_painel_iajus com o consulta_id daquela pergunta, em vez de pesquisar de novo.
- O histórico é o das pesquisas Lex desta conta e deste país. Não inclui o Studio nem as conversas do seu assistente. Esta skill não apaga conversas.

## Apresentar a resposta

- Use só fontes, links, cobertura e limites que o Lex devolveu, e dê no chat o resultado e o link das fontes. Fonte listada não quer dizer trecho lido: não apresente uma passagem como verificada sem o trecho.
- Mantenha as espécies separadas: precedente qualificado, acórdão, decisão monocrática, conteúdo editorial e norma. Não chame de acórdão uma decisão monocrática nem some espécies diferentes. Sem a espécie na fonte, escreva «espécie não informada». Como citar cada uma: references/especies.md de pesquisar-jurisprudencia.
- Relator, votos, placar, resultado, tese, data e órgão só valem de um trecho devolvido; sem ele, «não localizei esse dado no trecho da decisão». Com a pesquisa pendente ou desconhecida, não responda o mérito.
- Para conferir as citações da resposta, siga verificar-citacoes, sem outra pesquisa Lex.
- abrir_painel_iajus mostra uma pesquisa já feita, com o consulta_id. Com evidencias verdadeiro, confere até 20 fontes no acervo de agora e devolve o estado de cada uma (disponivel, versao_alterada, indisponivel ou nao_medida) e o uso (citada, consultada ou nao_medido). indisponivel e nao_medida não querem dizer ausência, e a conferência não confirma o mérito.
- Use o ponto de entrada "Pergunte ao Agente" e a interface MCP Apps somente quando o host os oferecer. A chamada não comprova que o painel apareceu; se a interface falhar, apresente no chat o que já veio, sem nova pesquisa.

## Créditos do Lex

- Os créditos são da conta e os mesmos em todos os assistentes ligados a ela. Os do dia renovam à meia-noite e os da semana, na segunda-feira à meia-noite (horário de Brasília). Fale só em créditos: nunca números de uso, limite, saldo ou preço.
- limites (dia.quota_state e semana.quota_state) é o contador desta pesquisa, não o saldo: esgotado diz que não cabe outra até a renovação; ok não promete créditos.
- **Depois de quota_esgotada, o pedido está encerrado**, mesmo com outra chave_idempotencia. Repita ao usuário a mensagem da recusa, sem acrescentar números nem datas, e ofereça as buscas diretas, que seguem o limite de buscas do plano.

## Avisos e erros

| Código | O que fazer |
|---|---|
| em_execucao | Acompanhe a mesma pesquisa; não inicie outra. |
| quota_esgotada | Pare e siga «Créditos do Lex». |
| acesso_negado, fonte_fora_do_plano, recusa_do_plano | Repita a mensagem do servidor e siga com as ferramentas diretas. Não tente por outra ferramenta Lex. |
| limite_conversa | A conversa chegou ao fim. Ofereça começar outra. |
| sem_resultado_no_acervo, lacuna_de_cobertura | Repita a mensagem. Não é falha nem prova de que a decisão ou a norma não exista. |
| entrada_invalida, entrada_injecao | Reformule como a mensagem indicar. |
| entrada_crise | Mostre a mensagem do servidor, sem alterar, antes de qualquer outra coisa. |
| conflito | A chave já serve a outro pedido, ou a conversa está em uso. Espere, ou use chave nova só para pedido novo. |
| cancelada | Interrompida, sem resultado. |
| indisponivel, tempo_esgotado, execucao_falhou e outros | Não terminou. Diga a falha, nunca «não encontrado»; repita só se a mensagem disser que pode. |

As buscas diretas têm avisos próprios: `codigo` `plan_quota_exhausted` diz que acabaram as buscas do plano, que não são os créditos do Lex; `codigo` `plan_court_not_included` ou `plan_legislation_not_included`, que a fonte está fora do plano e não foi pesquisada. Repita ao usuário a mensagem do servidor, não repita a mesma busca e não diga que a decisão ou a norma não existe. Planos: https://iajus.com.br/planos. O plano Gratuito tem limite semanal de buscas.
