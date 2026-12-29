---
name: verificar-citacoes
description: Confere, uma a uma, as citações de um texto pronto (decisões, súmulas, temas, leis e artigos) e dá um veredito com a fonte. Aponta número, espécie, tribunal, data, trecho ou estado errado. Use para «confira as citações desta peça», «esse julgado existe?» ou «a súmula ainda vale?». Para pesquisar um tema do zero, use pesquisar-jurisprudencia.
allowed-tools: mcp__iajus__pesquisar_decisoes, mcp__plugin_iajus-juris_iajus__pesquisar_decisoes, mcp__iajus__pesquisar_precedentes, mcp__plugin_iajus-juris_iajus__pesquisar_precedentes, mcp__iajus__pesquisar_informativos, mcp__plugin_iajus-juris_iajus__pesquisar_informativos, mcp__iajus__ver_historico_juridico, mcp__plugin_iajus-juris_iajus__ver_historico_juridico, mcp__iajus__explorar_relacoes_juridicas, mcp__plugin_iajus-juris_iajus__explorar_relacoes_juridicas, mcp__iajus__pesquisar_normas, mcp__plugin_iajus-juris_iajus__pesquisar_normas, mcp__iajus__pesquisar_artigos, mcp__plugin_iajus-juris_iajus__pesquisar_artigos, mcp__iajus__localizar_norma_fonte_oficial, mcp__plugin_iajus-juris_iajus__localizar_norma_fonte_oficial, mcp__iajus__consultar_alteracoes_norma, mcp__plugin_iajus-juris_iajus__consultar_alteracoes_norma, mcp__iajus__ler_documento, mcp__plugin_iajus-juris_iajus__ler_documento, mcp__iajus__consultar_tramitacao_proposicao, mcp__plugin_iajus-juris_iajus__consultar_tramitacao_proposicao
---

# Verificar citações jurídicas

Se a conexão retornar 401 ou pedir autenticação, oriente a reconexão no host: no ChatGPT, reconectar a IAJUS pelas configurações da conexão; no Codex, executar `codex mcp login iajus` e reiniciar a sessão. Não peça tokens ou senhas no chat. Se uma ferramenta continuar ausente após autenticação, informe a indisponibilidade nesta conexão; não invente alias nem responda o mérito jurídico de memória.

Use só as ferramentas e os campos que a conexão listar: os schemas são fechados. Se a rota não estiver listada, diga que está indisponível e não presuma outro nome.

Uma verificação por citação. Chamada extra só para completar existência, espécie, trecho ou estado. Entregue os vereditos, um resumo e as correções; só reescreva o texto do usuário se ele pedir.

## Achar o registro

| Citação | Rota |
|---|---|
| Processo por número | pesquisar_decisoes, modo cnj, com o número como citado («REsp 1.604.048/RS», CNJ de 20 dígitos). CNJ incompleto: filtros sequencial e ano, sem inventar a origem. Formas aceitas: references/numeros.md de pesquisar-jurisprudencia. |
| Decisão citada só por tese ou ementa | pesquisar_decisoes, modo hibrida ou textual, com tribunal e datas do texto |
| Decisão monocrática | pesquisar_decisoes, com filtros.tipo decisao_monocratica (em cnj, só se o schema o listar; senão, modo textual com o número em consulta) |
| Súmula, tema, tese, IRDR, IAC, OJ | pesquisar_precedentes, por numero, tribunal e tipo; ver_historico_juridico quando a redação ou o estado mudou |
| Informativo do STF, do STJ ou do TST, boletim do TCU | pesquisar_informativos, com tribunal e, se citado, ano, numero_informativo ou processo |
| Norma ou artigo | pesquisar_normas ou localizar_norma_fonte_oficial para a identidade; ler_documento, modo texto_norma, dispositivo ou busca_na_norma, para o texto; pesquisar_artigos para achar o dispositivo; consultar_alteracoes_norma para as alterações federais |
| Projeto de lei ou PEC | consultar_tramitacao_proposicao, só Câmara dos Deputados. Projeto não é norma vigente. |
| «Conforme decidiu X, seguindo Y» | explorar_relacoes_juridicas, com os identificadores já achados |

Mantenha o tribunal citado: o mesmo número em outro tribunal não confirma a citação. O ano dentro do número não é a data do julgamento. Linha que só cita o número (signals.numero_citado, ou aviso equivalente) não é a decisão citada.

## Dar o veredito

| Veredito | Quando |
|---|---|
| CONFIRMADA | A fonte sustenta a identidade e o que o texto afirma. |
| DIVERGENTE | O registro existe, e a espécie, um dado ou o conteúdo não é o que o texto diz. Mostre a diferença e a citação corrigida. |
| DESATUALIZADA | Há prova de redação ou estado posterior adverso. |
| NÃO LOCALIZADA | A busca foi concluída, com zero medido, no recorte certo. Ofereça link_pesquisa_geral, se vier. |
| NÃO VERIFICÁVEL | Erro, timeout, indisponibilidade, limite, retorno parcial, fonte fora do plano ou texto não servido. |

- Confira quatro coisas à parte: identidade, espécie, trecho e estado. Achar o número não confirma a frase; ler a ementa não confirma um voto não lido; argumento de parte ou voto vencido não é o que o tribunal decidiu.
- Relator, votos, placar, resultado, tese, data e órgão só valem de um trecho devolvido nesta conversa; sem ele, «não localizei esse dado no trecho da decisão».
- Precedente: só `status_confirmado: true` confirma vigente, cancelado, superado ou revogado. Estado ausente não confirma vigência, e histórico vazio não prova que nada mudou.
- Se o usuário contestar, consulte de novo pelo número completo e cite o trecho.

## Conferir a espécie

A espécie faz parte da citação. Compare a palavra do texto com o campo especie do registro, quando vier, ou com tipo. Se forem diferentes, mostre o erro mesmo que o resto confira.

| No texto | No registro | Veredito |
|---|---|---|
| acórdão, ou «a Turma decidiu» | decisão monocrática | DIVERGENTE: decidiu um só julgador. Corrija para «decisão monocrática», com o relator e sem o órgão colegiado. |
| súmula vinculante ou tema de repercussão geral | súmula comum ou tema repetitivo de mesmo número | Não é o precedente citado: busque a espécie citada, por número e tribunal. Se o texto descreve o outro, DIVERGENTE, com a espécie, o número e o estado certos. |
| decisão ou tese fixada | informativo ou boletim | DIVERGENTE: é nota editorial. Ache a decisão que ela resume e cite-a pela sua espécie. |
| despacho, sentença ou decisão interlocutória | não servida pela busca | NÃO VERIFICÁVEL. |
| qualquer uma | sem espécie | «Espécie não informada»; o resto da citação segue conferido. |

Por assunto, sem filtros.tipo, a busca só traz acórdãos. Antes de dar uma decisão como NÃO LOCALIZADA, repita com decisao_monocratica. Como citar cada espécie: references/especies.md de pesquisar-jurisprudencia.

## Conferir o trecho

Para saber se a decisão traz a frase, procure dentro dela:

```json
{"leitura": {"modo": "texto_acordao", "unit_id": "<unit_id devolvido pela busca>", "consulta": "<frase citada>", "modo_leitura": "exato"}}
```

- Procure o maior trecho literal, sem aspas e sem marcas de omissão ((...), [...]): com elas, exato dá 0 mesmo que a decisão traga a frase. A pontuação conta; acento, caixa e espaço, não.
- CONFIRMADA exige o trecho devolvido, no contexto certo.
- Para dizer que a frase não consta: exato no inteiro teor completo, com total_ocorrencias 0, sem secao, e depois modo_leitura relevancia, que também não a traz.
- Leitura parada no meio, busca_status parcial, só a ementa ou inteiro teor não servido: NÃO VERIFICÁVEL.

Páginas, seções e limites da leitura: references/leitura.md de pesquisar-jurisprudencia.

## Reagir aos sinais

- parcial, ou completa com janela_limitada ou paginacao: use o que veio e continue pelo page_info.next_cursor antes de concluir NÃO LOCALIZADA.
- incompleta, com falha_busca ou timeout: repita uma vez, mais estreito; se persistir, NÃO VERIFICÁVEL.
- rate_limited: espere o retry_after_ms e repita uma vez. input_contract_refused: corrija a entrada.
- filtro_nao_suportado ou filtros_ignorados: o filtro não valeu. Diga isso e só troque de rota com recorte equivalente; remover a restrição depende do usuário.

## Planos e limites

O plano Gratuito tem limite semanal de buscas; a pesquisa Lex usa os créditos do Lex da conta. Planos: https://iajus.com.br/planos.

- Aviso `codigo` `plan_quota_exhausted`: acabaram as buscas do plano neste período, que não são os créditos do Lex.
- Aviso `codigo` `plan_court_not_included` ou `plan_legislation_not_included`, ou um `notice` que liste órgãos excluídos: a fonte está fora do plano da conta, o que não envolve os créditos do Lex. Ela não foi pesquisada: nomeie o que o retorno excluir e nunca diga que a decisão ou a norma não existe.

Nos dois casos, repita ao usuário a mensagem do servidor e não repita a mesma busca, nem por outra ferramenta ou outra chave. As citações que ficaram sem conferir são NÃO VERIFICÁVEL, nunca inexistentes. Acesso negado ou código desconhecido: repita a mensagem do servidor, sem deduzir o motivo, e pare.
