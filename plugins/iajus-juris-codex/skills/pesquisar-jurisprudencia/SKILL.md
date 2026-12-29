---
name: pesquisar-jurisprudencia
description: Acha e lê decisões, precedentes qualificados, informativos (STF, STJ, TST e TCU) e doutrina de acesso aberto do Brasil, e mostra quem cita quem. Use para tema, tribunal, relator, número de processo, súmula, tese ou frase exata em acórdão ou decisão monocrática. Para texto de lei, use consultar-legislacao; para conferir as citações de um texto pronto, verificar-citacoes.
allowed-tools: mcp__iajus__pesquisar_decisoes, mcp__plugin_iajus-juris_iajus__pesquisar_decisoes, mcp__iajus__pesquisar_precedentes, mcp__plugin_iajus-juris_iajus__pesquisar_precedentes, mcp__iajus__pesquisar_informativos, mcp__plugin_iajus-juris_iajus__pesquisar_informativos, mcp__iajus__ver_historico_juridico, mcp__plugin_iajus-juris_iajus__ver_historico_juridico, mcp__iajus__ler_documento, mcp__plugin_iajus-juris_iajus__ler_documento, mcp__iajus__explorar_relacoes_juridicas, mcp__plugin_iajus-juris_iajus__explorar_relacoes_juridicas, mcp__iajus__consultar_ontologia_ojbu, mcp__plugin_iajus-juris_iajus__consultar_ontologia_ojbu, mcp__iajus__consultar_regras_classificacao, mcp__plugin_iajus-juris_iajus__consultar_regras_classificacao, mcp__iajus__consultar_tipo_documental, mcp__plugin_iajus-juris_iajus__consultar_tipo_documental, mcp__iajus__consultar_orgaos_julgadores, mcp__plugin_iajus-juris_iajus__consultar_orgaos_julgadores, mcp__iajus__consultar_cobertura_acervo, mcp__plugin_iajus-juris_iajus__consultar_cobertura_acervo, mcp__iajus__abrir_painel_iajus, mcp__plugin_iajus-juris_iajus__abrir_painel_iajus, mcp__iajus__apresentar_sintese, mcp__plugin_iajus-juris_iajus__apresentar_sintese
---

# Pesquisar jurisprudência brasileira

Se a conexão retornar 401 ou pedir autenticação, oriente a reconexão no host: no ChatGPT, reconectar a IAJUS pelas configurações da conexão; no Codex, executar `codex mcp login iajus` e reiniciar a sessão. Não peça tokens ou senhas no chat. Se uma ferramenta continuar ausente após autenticação, informe a indisponibilidade nesta conexão; não invente alias nem responda o mérito jurídico de memória.

Use só as ferramentas e os campos que a conexão listar: os schemas são fechados. Se a rota não estiver listada, diga que está indisponível e não presuma outro nome.

## Caminho mais curto

| O usuário traz | Rota |
|---|---|
| Número de processo | pesquisar_decisoes, modo cnj |
| Frase entre aspas | pesquisar_decisoes, modo textual com frase_exata |
| Assunto ou pergunta | pesquisar_decisoes, modo hibrida |
| Súmula, tema, tese, IRDR, IAC, OJ | pesquisar_precedentes |
| Informativo do STF, do STJ ou do TST, boletim do TCU | pesquisar_informativos |
| Decisão já achada, para ler | ler_documento, modo texto_acordao |
| Quem cita um ato, ou o que ele cita | explorar_relacoes_juridicas |

Abra a decisão que vai sustentar a resposta, cite o que leu e pare quando a pergunta estiver respondida. Busque de novo só por fato faltante, pedido exaustivo ou afirmação sem apoio, não para melhorar o fraseado.

Para dossiê, linha do tempo de um processo, conferência em lote, tese, antítese e memorial, siga references/roteiros.md.

## A espécie do ato

São quatro grupos. Peça cada um pela sua rota e mantenha-os separados na resposta:

| Grupo | Como pedir |
|---|---|
| Precedente qualificado: súmula, tema, tese, IRDR, IAC, OJ | pesquisar_precedentes, com filtros.tipo |
| Acórdão: decisão de um colegiado | pesquisar_decisoes, sem filtros.tipo |
| Decisão monocrática: decisão de um só julgador | pesquisar_decisoes, com filtros.tipo decisao_monocratica |
| Conteúdo editorial: informativo e boletim | pesquisar_informativos |

- filtros.tipo leva uma espécie por chamada. Na busca por assunto, sem ele, só vêm acórdãos: para ter também monocráticas, faça outra busca.
- No modo cnj, envie filtros.tipo só se o schema o listar. Leia a espécie de cada linha: o mesmo processo pode ter acórdãos e monocráticas. Se faltar uma, procure pelo modo textual, com o número em consulta e o tipo em filtros.
- Despacho vem só quando pedido, e ler_documento não o abre. Sentença e decisão interlocutória não são servidas: a busca volta vazia, com aviso, e isso não é zero.
- Diga a espécie pelo campo especie, quando vier, ou por tipo; sem nenhum, escreva «espécie não informada». Nunca chame de acórdão a decisão de um só julgador.

Como ler e citar cada espécie: references/especies.md.

## Escolher o modo

pesquisar_decisoes recebe um único objeto busca com modo:

```json
{"busca": {"modo": "hibrida", "consulta": "responsabilidade civil por vazamento de dados pessoais", "filtros": {"tribunal": "STJ", "ano_min": 2020}}}
```

- hibrida: assunto ou pergunta, por significado e por texto. Comece por ela.
- semantica: a mesma ideia em outras palavras. Aceita poucos filtros e um único ano.
- textual: termos no texto. Com frase_exata, exige a frase na ordem escrita.
- expressao: expressão regular, no campo expressao, com um trecho literal.
- ontologia: um ramo ou tema da classificação OJBU.
- cnj: número do processo.

Os filtros de cada modo, a ordenação e a continuação estão em references/filtros.md. O valor de um filtro de ramo, tipo ou órgão julgador se descobre com consultar_ontologia_ojbu, consultar_tipo_documental ou consultar_orgaos_julgadores; não o adivinhe. Para saber por que o acervo deu uma classificação a um ato, use consultar_regras_classificacao. Como usar cada uma: references/vocabulario.md.

- Frase exata ou ideia parecida: paráfrase ou primeira posição não prova que a frase consta. Prova é o modo textual com frase_exata e a leitura da decisão.
- Tribunal: mantenha o que o usuário disse, também o estadual (TJSP, TJPR). Se o mesmo número existir em mais de um tribunal, mostre cada um com o seu ou pergunte.
- Ano: o ano dentro de um número («Acórdão 2622/2015») identifica o ato; ano_min e ano_max filtram a data do julgamento. Na dúvida, pergunte.
- Doutrina de acesso aberto: filtros.familia doutrina. Leia a obra em ler_documento, modo texto_doutrina, com o documento_id de ref_interna; para baixar, dê o link da fonte.
- Direitos, deveres ou regime de uma categoria: busque antes a norma pelo número (skill consultar-legislacao, que traz o mapa por assunto) e depois a jurisprudência sobre ela.
- «Entendimento atual»: comece pelos precedentes qualificados e confira o estado de cada um. Posição na lista e semelhança só acham candidatos; não provam força jurídica, atualidade nem pertinência ao caso.

## A busca terminou? Continue ou avise

Leia error_code, busca_status, busca_motivos, aviso_busca e filtros_ignorados antes de responder. Só o zero medido permite dizer que algo não está no acervo, e só no recorte consultado.

| Sinal | O que fazer |
|---|---|
| parcial | Use o que veio, diga o que faltou e nunca conclua que nada mais existe. |
| completa, com janela_limitada ou paginacao em busca_motivos | Há mais para ver. Continue com page_info.next_cursor ou refine o recorte; a lista não é o conjunto. |
| incompleta, com falha_busca ou timeout | Repita uma vez com recorte mais estreito; se persistir, diga que a busca FALHOU, nunca «não encontrado». |
| completa com zero resultados | Diga «não está no acervo», que não prova que a decisão não exista, e ofereça link_pesquisa_geral, se vier. no_result_reason como index_gap, embedding_gap, timeout_degraded, source_error ou unattributed_empty não autoriza essa frase. |
| rate_limited | A ferramenta não foi executada. Espere o retry_after_ms e repita a mesma chamada uma vez. |
| cursor_invalido, cursor_expirado ou cursor_resultados_alterados | Refaça a mesma busca sem cursor e não conte de novo o que já veio. |
| input_contract_refused | A entrada não foi lida. Reformule como a mensagem indicar; não é falha do acervo. |
| filtro_nao_suportado, ou filtros_ignorados não vazio | O filtro não foi aplicado. Diga isso e só troque de modo com o mesmo filtro e recorte equivalente. Para remover ou enfraquecer a restrição, pare e pergunte. |

Continue só com o cursor que a resposta trouxe, com a mesma consulta, filtros e tamanho. Se o host desistir de esperar, o resultado é desconhecido, não zero. Não prometa tempo de resposta.

As ferramentas desta skill não usam créditos do Lex. Se a busca direta não resolver a pergunta, ofereça ao usuário a pesquisa Lex (skill pesquisa-juridica-lex); não a inicie sem o pedido ou o aceite dele.

## Número de processo

No modo cnj, passe em numero o que o usuário escreveu: o CNJ de 20 dígitos, a classe com o número (`REsp 1.604.048/RS`) ou o número do acórdão de um tribunal (`Acórdão 898600`). Número sem classe exige filtros.tribunal. Acórdão do TCU («Acórdão 2622/2015») vai em consulta, no modo hibrida.

CNJ incompleto é recusado: omita numero e envie sequencial e ano em filtros. Nunca monte nem invente a parte que falta. Processo do CARF, incidentes, formas que a busca não lê e exemplos: references/numeros.md. Abra-a quando o número não for um CNJ completo.

Linha que só cita o número não é a decisão pedida. Com signals.numero_citado verdadeiro, ou com o aviso de que as decisões listadas só contêm o número, diga isso e não apresente nenhuma como o julgamento do processo.

## Ler a decisão

Use ler_documento com o unit_id exato do resultado. O mesmo leitor abre acórdão e decisão monocrática (texto_decisao, se o schema o listar, é o mesmo modo):

```json
{"leitura": {"modo": "texto_acordao", "unit_id": "<unit_id do resultado>"}}
{"leitura": {"modo": "texto_acordao", "unit_id": "<unit_id do resultado>", "consulta": "<frase ou termos>", "modo_leitura": "relevancia", "secao": "voto"}}
```

- A primeira forma lê em páginas: continue com next_offset e a mesma versao_texto até next_offset nulo.
- A segunda acha o trecho numa decisão longa. modo_leitura: relevancia traz os trechos mais próximos; exato conta todas as ocorrências da frase; expressao procura um padrão. secao limita a leitura a ementa, relatorio, voto, dispositivo e outras.
- O campo conteudo diz o que veio. Com ementa ou texto da unidade, o inteiro teor não foi servido: confira votos, relator e resultado na fonte oficial.
- Só modo_leitura exato no inteiro teor completo, com total_ocorrencias 0, sustenta que uma frase não consta.

Valores de secao, parte, janela e k, e os limites de cada prova: references/leitura.md.

## Precedentes, informativos e relações

- pesquisar_precedentes: numero (do ato ou tema) ou consulta (matéria ou ramo, como trabalhista; não é texto livre), com filtros de tipo, tribunal, tipo_familia, apenas_vinculantes e incluir_canceladas. Exemplo: `{"busca": {"numero": "7", "filtros": {"tribunal": "STJ", "tipo": "sumula"}}}`. Traz até 10, sem cursor; as canceladas vêm marcadas. Só `status_confirmado: true` confirma vigente, cancelado, superado ou revogado; falso ou ausente é «status não confirmado», a conferir no tribunal emissor (references/campos-e-trust.md).
- ver_historico_juridico: versões de uma tese ou súmula, pelo busca.id_documento (o entity_id que a pesquisa de precedentes devolveu).
- pesquisar_informativos: busca.tribunal é obrigatório (STF, STJ, TST ou TCU); consulta, ano, numero_informativo e processo são opcionais, e ramo vale só para STF e STJ. No TST, a série de execução vem como E1, E2. É nota editorial: ajuda a achar a decisão e não a substitui.
- explorar_relacoes_juridicas, em relacao.modo: citacoes (o que um documento cita, ou quem o cita, com filtros.sentido_relacao out, in ou both), citantes_dispositivo (quem cita uma norma ou artigo), dispositivos_citados (o que um documento cita da lei) e grafo_norma (alterações de uma norma). Use só identificadores devolvidos pela busca. Campos: references/filtros.md. Uma citação não diz se a decisão foi seguida ou afastada: leia-a.
- consultar_cobertura_acervo: o que há de um tribunal, com o as_of devolvido. Contagem não prova que o acervo está completo.

## Só afirme o que leu

Relator, redator, vencidos, votos, placar, resultado, tese, data e órgão julgador só valem se vierem de um trecho devolvido nesta conversa. Sem ele, diga «não localizei esse dado no trecho da decisão»; nunca complete de memória, mesmo reconhecendo o caso. Se nenhuma ferramenta devolveu informação, não responda o mérito: diga que não localizou e ofereça pesquisar. Se o usuário contestar, consulte de novo pelo número completo e cite o trecho.

Força vinculante vem do registro, não do nome, do órgão nem da posição na busca: apenas_vinculantes seleciona a vinculatividade registrada, sem confirmar o estado atual nem a aplicação aos fatos.

## Como citar

- Acórdão: tribunal, classe e número, relator, órgão julgador, data do julgamento.
- Decisão monocrática: essas palavras, tribunal, classe e número, relator e data; nunca um órgão colegiado nem «a Turma decidiu».
- Precedente: espécie, número, tribunal, tese e estado. Informativo: nota editorial.
- Se vier citacao, use-a como está; o que citacao_faltam nomear, não complete. Inclua o link devolvido e omita o que não veio.
- Entre aspas, só texto lido nesta conversa, dizendo se é da ementa ou do inteiro teor.
- Separe as espécies e diga quais pesquisou. Para conferir uma citação fornecida, siga verificar-citacoes.

## Painel e síntese

- abrir_painel_iajus: só se a conexão o listar e o usuário pedir o painel ou houver um resultado profundo existente que deva ser aberto. Não inicia pesquisa.
- apresentar_sintese envia o texto da análise ao serviço remoto IAJUS. Só a chame se estiver listada, o host mostrar o painel e o usuário tiver autorizado esse envio; pedido de pesquisa ou de painel não é autorização. Antes, leia references/painel-e-sintese.md. Sem ela, entregue a análise no chat.

## Planos e limites

O plano Gratuito tem limite semanal de buscas; a pesquisa Lex usa os créditos do Lex da conta. Planos: https://iajus.com.br/planos.

- Aviso `codigo` `plan_quota_exhausted`: acabaram as buscas do plano neste período, que não são os créditos do Lex.
- Aviso `codigo` `plan_court_not_included` ou `plan_legislation_not_included`, ou um `notice` que liste órgãos excluídos: a fonte está fora do plano da conta, o que não envolve os créditos do Lex. Ela não foi pesquisada: nomeie o que o retorno excluir e nunca diga que a decisão ou a norma não existe.

Nos dois casos, repita ao usuário a mensagem do servidor e não repita a mesma busca, nem por outra ferramenta ou outra chave. Acesso negado ou código desconhecido: repita a mensagem do servidor, sem deduzir o motivo, e pare.
