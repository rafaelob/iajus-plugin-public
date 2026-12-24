---
name: pesquisa-juridica-lex
description: Pesquisa jurídica completa com o Lex (pesquisa_juridica_lex e pesquisa_profunda_lex), em que o Lex planeja, busca, lê e confere as fontes e redige a resposta, usando os créditos do Lex da conta. Use quando o usuário pedir pesquisa completa, parecer ou comparação, citar o Lex ou aceitar a oferta da pesquisa Lex, e para retomar uma conversa Lex anterior. Para achar uma decisão, um precedente ou uma norma, ler um documento ou conferir uma citação, use as skills de busca direta.
---

# Pesquisa jurídica com Lex

Na conversa principal, execute a pesquisa pelas ferramentas da conexão IAJUS BR. Ao
delegar a um especialista, leia [coordenação dos agentes](../pesquisar-jurisprudencia/references/coordenacao-agentes.md).
Se você for o especialista, as consultas abaixo são solicitações ao principal; analise
somente os resultados recebidos e devolva a lacuna quando faltarem fontes.

## Quando usar

pesquisa_juridica_lex e pesquisa_profunda_lex são a pesquisa mais robusta: o Lex planeja, busca, lê e confere as fontes e redige a resposta.
As duas usam os créditos do Lex da conta; diga isso ao usuário quando o assunto surgir, sem números.
Use-as só quando o usuário pedir pesquisa completa, parecer ou comparação, citar o Lex ou aceitar a sua oferta.
Para achar uma decisão, um precedente ou uma norma, ler um documento ou conferir uma citação, use as ferramentas diretas do acervo, que não usam créditos do Lex.
Se a busca direta não resolver a pergunta, ofereça a pesquisa Lex ao usuário; não a inicie sem o pedido ou o aceite dele.
Se o servidor avisar que a conta não tem a pesquisa Lex (acesso_negado), não tente de novo por nenhuma ferramenta Lex: diga isso ao usuário e siga com as ferramentas diretas.
Use cada ferramenta Lex só se ela estiver listada nesta conexão (consultar_tarefa_lex acompanha a pesquisa profunda ou a comum que respondeu em_execucao; cancelar_tarefa_lex vale só para a profunda); se não estiver, informe que a rota não está disponível.
Não prometa Events, análises de peças nem execução automática em segundo plano pelo Claude.

## Créditos do Lex

A pesquisa comum e a profunda usam os créditos do Lex da conta autenticada, os mesmos em todos os assistentes e clientes conectados à mesma conta; quando acabarem, a ferramenta avisa. Os créditos do dia renovam à meia-noite e os da semana, na segunda-feira à meia-noite (horário de Brasília). Ao usuário, fale só em créditos: nunca números de uso, limite, saldo ou preço. A autoridade é o retorno do servidor, não esta skill.

Quando a resposta trouxer `limites`, `dia.quota_state` e `semana.quota_state` dizem o estado do contador desta pesquisa (comum ou profunda), não o saldo de créditos do Lex: `esgotado` diz que esta pesquisa não aceita outra até a renovação; `ok` não promete créditos, porque a conta os divide com o Studio. Se a operação foi recusada por falta de créditos, explique a recusa mesmo com `ok`. Consultar uma pesquisa (consultar_tarefa_lex) não consome créditos do Lex. Pedir o cancelamento não o confirma: só o afirme se o servidor informar o estado terminal `cancelada`, e não prometa devolução de créditos. Não inicie outra pesquisa só para verificar o estado.

**Depois de uma recusa por créditos (`quota_esgotada`), mantenha o pedido encerrado**, inclusive se outra `chave_idempotencia` estiver disponível. Repita ao usuário a mensagem da recusa, que diz que os créditos do Lex acabaram e quando renovam; não acrescente números nem datas. Você pode oferecer buscas diretas ao acervo com `pesquisar_decisoes`, `pesquisar_precedentes` ou `pesquisar_normas`, sujeitas ao limite de buscas do plano.

## Planos e limites

A pesquisa Lex usa os créditos do Lex da conta. As buscas diretas seguem o plano; o plano Gratuito tem limite semanal de buscas. Planos: https://iajus.com.br/planos. Se a pesquisa profunda for recusada por causa do plano, repita o motivo informado pelo servidor.

- Aviso `codigo` `plan_quota_exhausted` (das buscas diretas, distinto de `quota_esgotada`, da pesquisa Lex): acabaram as buscas do plano da conta neste período, que não são os créditos do Lex. Repita ao usuário a mensagem do servidor e não repita a mesma busca, nem por outra ferramenta ou outra chave.
- Aviso `codigo` `plan_court_not_included` (ou `plan_legislation_not_included`, para legislação), ou um `notice` que liste órgãos excluídos: o plano da conta não alcança essas fontes, o que não envolve os créditos do Lex. Repita ao usuário a mensagem do servidor, nomeie os órgãos excluídos que o retorno indicar e não repita a mesma busca. A pesquisa não cobriu esses órgãos: nunca diga «não está no acervo» ou «sem decisões» sobre eles.

## Avisos e erros do Lex

| Código | O que fazer |
|---|---|
| em_execucao | A pesquisa continua. Acompanhe a mesma com consultar_tarefa_lex; não inicie outra. |
| quota_esgotada | Pare e siga a orientação dos créditos acima. |
| limite_conversa | A conversa chegou ao fim. Diga isso e ofereça começar outra. |
| fonte_fora_do_plano, recusa_do_plano, acesso_negado | Repita a mensagem do servidor e pare. Não tente por outra ferramenta Lex. |
| sem_resultado_no_acervo, lacuna_de_cobertura | Não é falha nem prova de que a decisão ou a norma não exista. Repita a mensagem e não repita a mesma pesquisa. |
| entrada_invalida, entrada_injecao | O pedido não foi aceito. Reformule como a mensagem indicar. |
| entrada_crise | Mostre ao usuário a mensagem do servidor, sem alterar, antes de qualquer outra coisa. |
| conflito | A chave já serve a outro pedido, ou a conversa está em uso. Espere a pesquisa em curso ou use chave nova só para um pedido novo. |
| cancelada | A pesquisa foi interrompida e não há resultado. |
| indisponivel, tempo_esgotado, execucao_falhou e outros erros | A pesquisa não terminou. Informe a falha, nunca «não encontrado»; repita só se a mensagem disser que pode. |

## Pesquisa regular

Use pesquisa_juridica_lex. Consulta e chave_idempotencia são obrigatórias; contexto, restricoes e conversa_id são opcionais (aceitam null). A chave tem 8 a 128 caracteres entre letras, dígitos, ponto, sublinhado, dois-pontos e hífen; use uma chave nova e única para cada pesquisa nova.

```json
{"consulta": "O STJ admite dano moral in re ipsa em caso de vazamento de dados pessoais?", "chave_idempotencia": "pesq-20261006-0001", "restricoes": "Apenas STJ e STF, de 2020 em diante."}
```

Preserve integralmente a pergunta, fatos, limites territoriais/temporais, fontes e demais restrições do usuário. O Lex exclui doutrina por padrão; não acrescente essa restrição à pergunta. Se o usuário pedir doutrina, preserve o pedido e informe a indisponibilidade devolvida pelo serviço: a pesquisa Lex ainda não a oferece. Obras de acesso aberto podem ser buscadas direto, com a skill pesquisar-jurisprudencia. A chamada pode demorar; não prometa tempo. Quando concluída, traz resposta_markdown, fontes e cobertura.

Nas perguntas seguintes da mesma conversa, reutilize o `conversa_id` recebido na resposta anterior; nunca o peça nem o mostre ao usuário. Omita-o só para um assunto novo. A conversa fica no histórico da conta IAJUS, separado do Studio, e pode ser continuada por 7 dias da criação, sem renovação.

Se o retorno trouxer `em_execucao` com `consulta_id`, a mesma pesquisa continua em andamento no serviço. Isso não é falha, conclusão nem ausência de resultados. Não crie chave nova nem inicie outra pesquisa: faça só a chamada que o aviso indica. Informe que o resultado está pendente. Após cerca de um minuto, chame consultar_tarefa_lex com esse consulta_id. Faça no máximo cinco consultas nesta rodada de acompanhamento, parando antes se receber o resultado ou um estado terminal. Se continuar pendente ao atingir esse teto, informe que a pesquisa segue em andamento e que o usuário pode pedir a retomada mais tarde, de novo com consultar_tarefa_lex e o mesmo consulta_id. Esse teto limita o acompanhamento na conversa e não cancela o job. Consultar não inicia outra pesquisa nem consome créditos do Lex.

Preserve internamente a `chave_idempotencia` e todos os argumentos enviados, para poder retomar a mesma pesquisa nesta conversa. Preserve o `consulta_id` internamente, sem mostrá-lo ao usuário. Acompanhe a pesquisa regular só com `consultar_tarefa_lex` e esse `consulta_id`, nunca com `pesquisa_profunda_lex` nem com `cancelar_tarefa_lex`. Se receber `quota_esgotada`, pare as repetições e siga a orientação dos créditos acima. Sem mecanismo de acompanhamento disponível no host, informe a pendência; não prometa conclusão ou acompanhamento após o fim da conversa.

## Pesquisa profunda

Use pesquisa_profunda_lex só quando o usuário pedir pesquisa profunda ou aceitar a sua oferta; ela é a mais longa e roda como tarefa. Os argumentos são os mesmos da regular. Ela devolve consulta_id, que é um ticket, não um resultado; avise o usuário de que a pesquisa foi iniciada e de que usa créditos do Lex. Acompanhe com consultar_tarefa_lex, apenas com o consulta_id recebido:

```json
{"consulta_id": "<consulta_id recebido>"}
```

consultar_tarefa_lex aceita o consulta_id de pesquisa_profunda_lex ou do aviso em_execucao de pesquisa_juridica_lex; cancelar_tarefa_lex, só o da profunda. Não inicie de novo a mesma pesquisa profunda: com o consulta_id em mãos, só acompanhe. Os estados são na_fila, em_execucao, concluida, falhou, tempo_esgotado, cancelada e cancelamento_solicitado; na_fila e em_execucao são andamento, não falha, e o resultado só vem em concluida (campo resultado). Acompanhe a mesma tarefa até um estado terminal (concluida, falhou, tempo_esgotado ou cancelada). Se a conversa precisar seguir antes disso, diga que a pesquisa continua em andamento e retome depois pelo mesmo consulta_id: começar de novo gastaria créditos outra vez. Consulte com espaçamento razoável, sem laço rápido, e informe prazo_execucao. Não prometa acompanhamento depois do fim da conversa sem um mecanismo nativo confirmado. cancelar_tarefa_lex, com o mesmo consulta_id, solicita interrupção; cancelamento_solicitado ainda não confirma que a inferência parou, só cancelada confirma, e repetir o pedido é seguro. Não crie outra pesquisa para acompanhar uma tarefa.

Quando a conexão oferecer MCP Events e o host confirmar uma inscrição para esta consulta, use essa confirmação para aguardar a conclusão pelo mecanismo nativo. Não invente ferramentas chamadas events/list ou events/subscribe: são métodos de protocolo geridos pelo host, não ferramentas Lex. O evento consulta.finalizada informa estado e identidade da tarefa, não o resultado jurídico; confira o mesmo consulta_id com consultar_tarefa_lex antes de apresentar fontes ou conclusões. Uma notificação repetida não autoriza iniciar outra pesquisa. Sem inscrição confirmada, mantenha o acompanhamento explícito pela ferramenta e informe essa limitação.

Use cancelar_tarefa_lex apenas quando o usuário pedir explicitamente a interrupção daquela tarefa e respeite a confirmação exigida pelo host. Se a confirmação estiver indisponível ou for recusada, não faça a chamada.

## Repetição, conversa e fundamentação

Em resultado desconhecido após timeout ou perda de resposta, repita a mesma chamada com a mesma chave_idempotencia e todos os mesmos argumentos. Uma pesquisa nova exige chave nova. Nunca reutilize a chave com consulta, contexto, restrições ou conversa diferentes, e nunca remova filtro para fazer uma repetição passar. Na pesquisa regular, faça no máximo cinco dessas repetições por rodada; se uma delas trouxer `em_execucao`, siga com consultar_tarefa_lex como descrito acima. Se o teto for atingido após timeout ou perda de resposta, informe que o estado é desconhecido; não afirme que o job está em execução sem esse retorno do serviço. O usuário pode pedir a retomada mais tarde, com a mesma chave e os mesmos argumentos. Essa regra vale para timeout, não para recusa por limite (ver acima).

## Histórico e continuidade

Use o conversa_id recebido para continuar uma conversa Lex: leitura e continuidade só ficam disponíveis por 168 horas (sete dias) desde a criação, conforme conversa_expira_em no resultado da pesquisa ou expira_em no histórico; leituras e novas mensagens não prolongam o prazo. Esse prazo de acesso não permite concluir que os dados foram apagados.

As ferramentas de histórico mostram somente o histórico de pesquisa MCP do Lex da conta autenticada e da jurisdição desta conexão. Não acessam as conversas nativas do seu assistente, nem o histórico do Studio. Use cada ferramenta de histórico apenas quando ela estiver listada nesta conexão; a presença nesta skill não confirma disponibilidade.

Para encontrar uma conversa, use listar_conversas_lex, se estiver listada. O título vem da primeira consulta. A listagem exibe até 80 caracteres. O filtro consulta aceita até 120 caracteres e pesquisa os primeiros 120 caracteres do título, sem distinguir maiúsculas ou acentos; não pesquisa respostas. Cada chamada examina no máximo 20 conversas, da mais recente para a mais antiga. Para consultar páginas seguintes, mantenha a mesma consulta e passe o proximo_cursor recebido como cursor, inclusive depois de uma página vazia; só declare a busca completa quando proximo_cursor for null. Apresente títulos e, se útil, datas e quantidade de turnos como opções; mantenha conversa_id, consulta_id e ultima_consulta_id internos às chamadas.

Depois da escolha, consulte consultar_conversa_lex com o conversa_id correspondente. A ferramenta pagina turnos completos: continue com proximo_inicio até null quando precisar ler todo o histórico. Os itens incluem a consulta, contexto, restrições e resposta, mas não as fontes do resultado original. Para recuperar a pesquisa original com fontes, use abrir_painel_iajus com o consulta_id daquele turno, somente se a ferramenta estiver listada; não repita a pesquisa para recuperar um resultado anterior.

Para um novo turno na mesma conversa, envie o conversa_id, preserve o contexto e as restrições relevantes do usuário e use uma nova chave_idempotencia. Se o resultado ficar incerto, repita exatamente a mesma chamada com a mesma chave e os mesmos argumentos. Esta skill não cobre a exclusão de conversas.

Número de processo citado pelo usuário vai inteiro em consulta, na forma escrita («REsp 1.604.048/RS», CNJ de 20 dígitos); não o complete nem invente a origem. Recusa de entrada: reformule como a mensagem indicar. Falha terminal confirmada pelo serviço: informe a falha, nunca «não encontrado». Timeout de transporte ou perda de resposta deixam o resultado desconhecido: siga a repetição idempotente acima, sem declarar que a pesquisa falhou.

Dados de um julgamento (relator, redator, vencidos, votos, placar, resultado, tese, data, órgão julgador) só valem se vierem de um trecho que o Lex devolveu nesta conversa; sem ele, diga «não localizei esse dado no trecho da decisão». Enquanto a pesquisa estiver pendente ou o resultado for desconhecido, não responda o mérito nem inicie outra pesquisa por falta de resposta. Se a pesquisa concluída não trouxer o dado, diga que não o localizou e ofereça nova pesquisa. Se o usuário contestar, reconsulte pelo número completo e cite o trecho, sem se esquivar.

Use somente fontes, cobertura, links e limitações presentes na resposta do Lex. Não converta uma busca sem fonte ou incompleta em confirmação jurídica. Uma referência ou link não comprova que seu texto foi lido nesta conversa: não apresente uma passagem como verificada sem o trecho correspondente. Se o pedido exigir conferir citações, siga verificar-citacoes com as rotas disponíveis, sem iniciar outra pesquisa Lex apenas para isso. abrir_painel_iajus é o painel opcional: se o usuário pedir para abrir o mini Studio e a ferramenta estiver listada, chame-a; para exibir uma pesquisa existente, envie apenas o consulta_id recebido. O painel não inicia pesquisa e não é uma chamada adicional para responder à pergunta. A chamada não comprova que ele apareceu na tela: dê sempre no chat o resultado e o link das fontes.

Para conferir as fontes de uma pesquisa já feita, chame abrir_painel_iajus com o consulta_id e `evidencias` verdadeiro (booleano, falso por padrão; sem consulta_id a chamada é recusada). O retorno traz a pergunta, até 20 fontes conferidas no acervo atual, cada uma com estado (disponivel, versao_alterada, indisponivel ou nao_medida) e uso (citada, consultada ou nao_medido), além de conferido_em e limites. A conferência pode ser parcial: indique isso ao usuário. Fonte indisponivel ou nao_medida não significa ausência no acervo, e a conferência não confirma o mérito da resposta.

Se as ferramentas Lex não estiverem listadas, informe que a rota integrada do Lex não está disponível nesta conexão; não invente alias, nem replique a chamada com várias buscas de corpus.
