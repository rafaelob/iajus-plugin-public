---
name: pesquisar-jurisprudencia
description: Pesquisa decisões, precedentes qualificados, informativos e relações jurídicas brasileiras na IAJUS. Use para acórdãos, número CNJ, súmulas, temas e teses de tribunais. Não use para pesquisar legislação.
allowed-tools: mcp__iajus__pesquisar_decisoes, mcp__plugin_iajus-juris_iajus__pesquisar_decisoes, mcp__iajus__pesquisar_precedentes, mcp__plugin_iajus-juris_iajus__pesquisar_precedentes, mcp__iajus__pesquisar_informativos, mcp__plugin_iajus-juris_iajus__pesquisar_informativos, mcp__iajus__ver_historico_juridico, mcp__plugin_iajus-juris_iajus__ver_historico_juridico, mcp__iajus__ler_documento, mcp__plugin_iajus-juris_iajus__ler_documento, mcp__iajus__explorar_relacoes_juridicas, mcp__plugin_iajus-juris_iajus__explorar_relacoes_juridicas, mcp__iajus__consultar_ontologia_ojbu, mcp__plugin_iajus-juris_iajus__consultar_ontologia_ojbu, mcp__iajus__consultar_regras_classificacao, mcp__plugin_iajus-juris_iajus__consultar_regras_classificacao, mcp__iajus__consultar_tipo_documental, mcp__plugin_iajus-juris_iajus__consultar_tipo_documental, mcp__iajus__consultar_orgaos_julgadores, mcp__plugin_iajus-juris_iajus__consultar_orgaos_julgadores, mcp__iajus__consultar_alteracoes_norma, mcp__plugin_iajus-juris_iajus__consultar_alteracoes_norma, mcp__iajus__consultar_cobertura_acervo, mcp__plugin_iajus-juris_iajus__consultar_cobertura_acervo, mcp__iajus__abrir_painel_iajus, mcp__plugin_iajus-juris_iajus__abrir_painel_iajus, mcp__iajus__apresentar_sintese, mcp__plugin_iajus-juris_iajus__apresentar_sintese
---

# Pesquisar jurisprudência brasileira

Se a conexão retornar 401 ou pedir autenticação, oriente a reconexão no host: no ChatGPT, reconectar a IAJUS pelas configurações da conexão; no Codex, executar `codex mcp login iajus` e reiniciar a sessão. Não peça tokens ou senhas no chat. Se uma ferramenta continuar ausente após autenticação, informe a indisponibilidade nesta conexão; não invente alias nem responda o mérito jurídico de memória.

Use só os nomes e schemas que a conexão exibe. Os schemas são fechados: envie apenas os campos aceitos pelo ramo escolhido. Rota não listada: informe a indisponibilidade; não presuma outro nome.

## Pesquisa de decisões

pesquisar_decisoes recebe um único objeto busca com modo. Exemplo (híbrida, recortada por tribunal e ano):

```json
{"busca": {"modo": "hibrida", "consulta": "responsabilidade civil por vazamento de dados pessoais", "filtros": {"tribunal": "STJ", "ano_min": 2020}}}
```

Mantenha todos os filtros escolhidos em uma repetição.

| modo | Uso e filtros próprios |
|---|---|
| hibrida | Pergunta em consulta; combina significado e texto. Aceita tribunal, ano_min/ano_max e data_julgamento_min/max (AAAA-MM-DD), relator, orgao_julgador, tipo e tipo_unidade, classe e filtros CNJ, tema, OJBU (ramo_l1) e natureza_foro. |
| semantica | Consulta por significado. Aceita tribunal, um único ano, kind, ramo_l1, natureza_foro e discovery_only. Não aceita faixa de anos. |
| textual | Termos no texto em consulta; filtros de órgão, classe_sigla, anos/datas e frase_exata, mais filtros CNJ/tema. Aceita ordenar_por (relevancia, ano, tamanho) e direcao_ordenacao. |
| expressao | Regex POSIX em expressao (não em consulta); filtros de órgão, classe_sigla, anos/datas e ignorar_maiusculas. allow_unindexed_scan é opt-in explícito e o padrão é falso. |
| ontologia | filtros é obrigatório: informe ojbu_l1 (código ou slug) ou tema_transversal. L2/L3 e escopo do rótulo dependem do ramo; tema_transversal não combina com filtros de ramo. Consulte references/ontologia-ojbu.md. |
| cnj | Informe numero completo ou componentes em filtros (sequencial, ano, segmento, tribunal_cnj, origem), não ambos. Aceita ordenar_por (data, ano, recente). |

O limite padrão é 20 (1 a 100, conforme a quantidade pedida). Para mais, use page_info.next_cursor em busca.cursor com a mesma consulta, filtros e tamanho; pare na quantidade pedida ou sem continuação. Não percorra todas as páginas sem necessidade.

Híbrida, semântica, textual e ontológica percorrem uma janela de até três páginas e 100 resultados (60 com páginas de 20). Fim da janela ou truncated não é fim do acervo: refine o recorte para ir além. Cursor expirado, inválido ou ranking alterado exige reiniciar a busca; não some a primeira página repetida como resultados novos. Expressão e CNJ usam a paginação do executor; varredura sem índice pode vir sem cursor. A consulta textual por número de processo exato, sem frase_exata nem cursor, localiza o próprio processo: ignora ordenação e tamanho_pagina e não admite tema_tipo nem discovery_only.

Comece pela modalidade adequada à pergunta. Busque de novo só por fato faltante, pedido exaustivo ou afirmação sem suporte, não para melhorar o fraseado. Para “entendimento atual”, priorize precedentes qualificados (pesquisar_precedentes); confira o estado retornado antes de usá-los como amparo.

Ranking, similaridade e proximidade na ontologia só acham candidatos: não provam força jurídica, atualidade nem pertinência ao caso. Para avaliar um precedente, confira espécie, órgão, tese, situação e alcance no caso. apenas_vinculantes seleciona a vinculatividade registrada, sem confirmar a situação atual nem a aplicação aos fatos. Distinga fundamento vinculante comprovado de orientação editorial; não atribua efeito vinculante pelo nome, órgão ou posição na busca.

## Consulta por número de processo

<!-- registro_identificadores:inicio -->
<!-- registro de identificadores, versão 6: gerado por scripts/ops/render_skill_identificadores.py --write; não editar à mão -->

| Forma citada | Tribunais | Ferramenta | Como passar | Exemplos |
|---|---|---|---|---|
| número único CNJ (NNNNNNN-DD.AAAA.J.TR.OOOO) | todos | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` com os 20 dígitos, com ou sem máscara. | «0000077-51.2012.4.05.8103», «00000775120124058103» |
| classe + número de registro (citação de STF, STJ e TSE) | STF, STJ, TSE | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` como o advogado cita, com a sigla da classe antes do número. A UF final é opcional. Incidentes vêm na frente (TutPrv, AgInt, AgRgRD, AgRg, EDcl, EDv, AgRE, AgR, EAg, RCDESP, RCD, PetExe, Pet, QO, ED, ProAfR, PExt, PDist, PSusOr, ParExe, ImpExe, RtPaut, IUJur, IAC, EInf, EXC, DESIS, Acordo, OF, Embargos de decl, Emb. de decl, Emb de decl, Embargos, Emb., Emb, seguidos de nos, nas, no, na ou em) ou atrás do número (EDv, AgR, ED, MC, RG, QO, Ref). A rota alcança só STF, STJ e TSE. | «RE 1.003.433», «HC 111.840» |
| número de registro sem classe | STF, STJ, TSE | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` só com os dígitos, com o filtro `filtros.tribunal` obrigatório. Sem ele o mesmo número pode existir no STF, no STJ e no TSE. | «126292», «1.003.433» |
| Acórdão N/AAAA do TCU | TCU | `pesquisar_decisoes` com `busca.modo` = `hibrida` | Na `consulta`, «Acórdão N/AAAA». A forma nua «N/AAAA» só vale com `filtros.tribunal` = `TCU` e nenhum outro tribunal. | «Acórdão 2622/2015», «Acórdão 1234/2019» |
| número do PROCESSO do CARF (NUP, NNNNN.NNNNNN/AAAA-DD) | CARF | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` inteiro, como o usuário o escreveu, com ou sem a máscara, e o filtro `filtros.tribunal` = `CARF` obrigatório (ou o órgão do caso: a máscara é a do processo federal em geral). Nunca converta para CNJ. Sem órgão pedido nem nomeado na frase, a busca procura nos órgãos cuja numeração admite a forma e cada registro vem com o seu órgão; com `numero_ambiguo` em `busca_motivos`, o número existe em mais de um órgão: apresente cada um com o seu órgão e pergunte só o órgão. O número completo tem 17 dígitos, ou 15 na forma antiga de ano com dois dígitos (NNNNN.NNNNNN/AA-DD); sem o par verificador ou sem um bloco é PARCIAL: tente uma vez e, se voltar vazio, diga qual número não casou e peça o número completo; nunca diga que o processo não existe. Só é o processo pedido o hit cujo `numero_processo` tem os mesmos dígitos; outro processo ou acórdão é «semelhante», e o documento que só cita o número é «documento que cita este número», nunca o pedido. | «10880.123456/2010-11», «10880123456201011» |
| número do ACÓRDÃO do CARF (NNNN-NNN.NNN) | CARF | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` do acórdão como o usuário o escreveu, com ou sem a máscara, e o filtro `filtros.tribunal` = `CARF` obrigatório: a busca o compara com o `numero_acordao`, nunca com o número do processo; numa máscara rara de 8 ou 9 dígitos («9202-09.123»), só com esse filtro, compara com os dois. Nunca converta para CNJ. Só é o acórdão pedido o hit cujo `numero_acordao` tem os mesmos dígitos; outro é «semelhante» e assim se apresenta. Sem hit igual, diga que o acórdão não foi localizado e peça o número do processo (NUP) ou o tema e o ano. | «9202-009.123», «1201-001.234» |
| «Acórdão [nº] N[/AAAA]», o número do próprio acórdão do tribunal pedido | o tribunal pedido | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` como citado (`filtros.tribunal` se nomeado); `identificador_nao_indexado` não é falha: diga-o e peça o número do processo. | «Acórdão 898600», «Acórdão nº 898.600» |

Formas que a busca não lê como estão:

- máscara CNJ truncada («0001234-56.2020»): não há chave indexada para um CNJ parcial; recusa e pede os 20 dígitos. Siga a regra do CNJ incompleto, logo depois deste bloco.
- «no.» como abreviação de número («REsp no. 1.604.048»): A busca já corrige esta forma; chame com o texto como o usuário escreveu.
- número seguido de palavras («REsp 1.604.048 dano moral»): texto depois da citação não é citação; a gramática é ancorada. Busque só a citação; o assunto vai numa busca à parte.
- classe + número fora de STF, STJ e TSE («AC 2001.34.00.012345-0/DF»): a sigla não está na lista de classes. Peça ao usuário o CNJ de 20 dígitos.
- número com UF e sem classe («1.604.048/RS»): A busca já corrige esta forma; chame com o texto como o usuário escreveu.
- ano com dois dígitos sem o tribunal («acórdão 2622/15»): sem o TCU no filtro ou no texto, «N/AA» é também a citação de tribunais de contas que escrevem o ano com dois dígitos, e o tribunal não é escolhido. Pergunte ao usuário o tribunal e busque com o filtro dele.
- número do acórdão do TCU na grafia AC-NNNN-SS/AA-C («AC-1234-12/20-1»): a grafia própria do TCU com a sessão no meio e o colegiado em código não foi confirmada em fonte lida (UNVERIFIED); nenhum campo dela é lido. Peça ao usuário o número do acórdão como «Acórdão N/AAAA».
- número do processo dentro de uma frase («processo 10880.123456/2010-11 do CARF»): A busca já corrige esta forma; chame com o texto como o usuário escreveu.
- número do acórdão dentro de uma frase ou com traço tipográfico («acórdão 9101-006.123»): A busca já corrige esta forma, também com travessão no lugar do hífen; chame com o texto como o usuário escreveu.
- número do acórdão do CARF com a sigla do colegiado («CSRF/01-05.123»): o redutor da busca não lê letras, e a grafia guardada no acervo para a máscara antiga CSRF/TT-NN.NNN não foi medida (UNVERIFIED). Peça ao usuário o número do processo (NUP) ou o tema e o ano.

Nunca monte nem invente a parte que falta: o que só o usuário sabe, peça a ele.
<!-- registro_identificadores:fim -->

CNJ incompleto ou de origem desconhecida, como «0600201-63.2024»: o numero truncado é recusado. Não monte os 20 dígitos nem invente a origem (nunca «6.00.0000»). Omita numero e envie em filtros sequencial (600201), ano (2024, o do ajuizamento; o sequencial sozinho é recusado) e, se souber, segmento (o dígito J do CNJ) e tribunal_cnj. Entre os resultados, escolha o que tiver classe e tese compatíveis com o que o usuário descreveu; se mais de um servir, mostre-os e pergunte.

Uma linha que apenas cita o número no texto não é a decisão pedida. Com signals.numero_citado verdadeiro, ou o aviso de que a decisão com esse número não foi encontrada e as listadas só contêm o número, diga isso ao usuário e não apresente nenhuma delas como o julgamento do processo.

## Recusas e selos da busca

Leia error_code, busca_status (completa, parcial ou incompleta), busca_motivos, aviso_busca e filtros_ignorados antes de responder.

| Sinal | O que fazer |
|---|---|
| input_contract_refused | A entrada não foi lida (número que não normaliza, regex malformada, tipo inexistente). Reformule como a mensagem indicar e repita; não é falha do acervo. |
| filtro_nao_suportado, ou filtros_ignorados não vazio | O filtro nomeado não foi aplicado. Preserve a restrição do usuário e informe a limitação; não apresente resultados como se o recorte valesse. Só repita por outra modalidade ou fonte que mantenha o mesmo filtro e recorte equivalente; se for preciso remover ou enfraquecer a restrição, pare e pergunte ao usuário se deseja busca mais ampla. |
| parcial com janela_limitada | Foi vista só uma janela. Continue com page_info.next_cursor ou refine o recorte; a lista não é o conjunto. |
| incompleta, com falha_busca ou timeout | A busca não terminou. Repita uma vez com recorte mais estreito; se persistir, diga que a busca FALHOU. Nunca diga «não encontrado». |
| completa com zero resultados | Zero medido neste recorte, não uma falha: diga «não está no acervo», que não prova que a decisão não exista, e, se vier link_pesquisa_geral, ofereça-o como a pesquisa oficial do tribunal para conferir. no_result_reason como index_gap, embedding_gap, timeout_degraded, source_error ou unattributed_empty não autoriza essa frase. |

As ferramentas desta skill não usam créditos do Lex. Se a busca direta não resolver a pergunta, ofereça ao usuário a pesquisa Lex (skill pesquisa-juridica-lex); não a inicie sem o pedido ou o aceite dele.

## Ler uma decisão

Para ler uma decisão devolvida pela busca, use ler_documento com leitura.modo texto_acordao e o unit_id (UUID) exato do resultado; só esse ramo abre decisões. Opcionais: parte (inteiro_teor, o padrão, ou ementa), offset, versao_texto e, para ler dentro da decisão, consulta, modo_leitura, secao, janela e k. A leitura é paginada em caracteres: continue com o next_offset devolvido e a versao_texto da página anterior até next_offset nulo; se o texto mudou, recomece do zero. conteudo diz o que veio: com ementa ou texto da unidade, o inteiro teor não foi servido, e votos, relator e resultado se conferem na fonte oficial (link devolvido).

Para achar um trecho num acórdão longo sem paginar tudo, ou ler só uma parte, leia dentro da decisão:

```json
{"leitura": {"modo": "texto_acordao", "unit_id": "<unit_id do resultado>", "consulta": "<frase ou termos>", "modo_leitura": "relevancia", "secao": "voto"}}
```

- consulta: frase ou termos, até 500 caracteres, sem diferença de acento, caixa ou espaço. A resposta traz trechos (inicio, fim, secao, texto, ocorrencias, motivo) e escopo, no lugar da página.
- modo_leitura, só com consulta: relevancia (o padrão) devolve os k trechos mais relevantes; exato procura a frase literal e devolve todas as ocorrências, contadas em total_ocorrencias (continue com next_offset e a mesma versao_texto).
- secao: cabecalho, ementa, relatorio, voto_relator, dispositivo, voto_vogal, voto_vencido, voto_vista, declaracao_voto, acordao, certidao_julgamento, assinatura e os aliases preambulo e voto; vale com ou sem consulta e só no inteiro teor. certidao_julgamento contém o resultado do julgamento (extrato da ata ou certidão). voto abrange do primeiro ao último voto, com os trechos entre eles e o dispositivo que fecha o último; para um voto específico, use o seu rótulo. Seção repetida: a consulta percorre todas; sem consulta, a leitura pagina uma e informa os offsets das outras. Seção não detectada responde secao_indisponivel com as seções achadas: peça outra listada que sirva ao mesmo pedido. Se só vier desconhecida (segmentação plana), ou o texto servido for ementa ou texto da unidade, declare que a seção não foi isolada; ler sem secao ou na fonte oficial não comprova esse recorte.
- janela, só com consulta: contexto por trecho, de 200 a 4.000 caracteres (padrão 1.200). k, só com consulta: trechos ou ocorrências por resposta, de 1 a 50 (padrão 5 em relevancia, 20 em exato). Fora da faixa é ajustado e declarado em avisos.

Relevância só ordena trechos: não diz o papel do trecho no julgamento nem prova que algo não consta. Só o modo_leitura exato no inteiro teor completo, com total_ocorrencias 0 e o aviso de que o inteiro teor não contém a frase, sustenta que ela não consta, e só no escopo lido: com secao, o aviso diz «na seção X» e a ausência vale só ali. Com busca_status parcial (íntegra cortada) ou conteudo ementa, a ausência não está provada: diga que a leitura não cobriu o acórdão inteiro.

## Fundamentação dura

Dados de um julgamento (relator, redator, vencidos, votos, placar, resultado, tese, data, órgão julgador) só podem vir de um trecho que uma ferramenta devolveu nesta conversa. Sem o trecho, diga «não localizei esse dado no trecho da decisão»; nunca complete de memória, mesmo reconhecendo o caso. Se nenhuma ferramenta devolveu informação, não responda o mérito: diga que não localizou e ofereça pesquisar. Se o usuário contestar («tem certeza?», uma correção), consulte de novo pelo número completo e cite o trecho devolvido; não se esquive nem ceda sem reconsultar.

## Direitos, deveres e regime

Sobre direitos, deveres ou regime jurídico de uma categoria, busque antes a norma canônica pelo número (skill consultar-legislacao, que traz o mapa por assunto) e só depois a jurisprudência sobre ela.

Se a cobertura de órgãos de jurisprudência importar, consulte antes consultar_cobertura_acervo (secao orgaos, familia jurisprudencia), quando disponível, e preserve as_of e limites. Verificada a identidade, data e redação da norma (ou registrado o que faltou, conforme consultar-legislacao), localize a decisão em pesquisar_decisoes, leia o trecho com ler_documento em texto_acordao pelo unit_id retornado e associe a citação ao que foi lido. Para conferir uma citação fornecida, siga verificar-citacoes. Se faltar uma etapa, informe a lacuna e limite a conclusão ao comprovado; cobertura não confirma um documento. Data de julgamento filtra decisões, não prova a redação vigente naquela data.

## Vocabulário jurídico por operação

Cada ferramenta abaixo faz uma operação de vocabulário, com campos planos, para descobrir o valor certo de um filtro antes de pesquisar_decisoes. Não pesquisam nem abrem decisões, não classificam texto novo nem mostram rótulos atribuídos a um documento.

- consultar_ontologia_ojbu (formato markdown ou json; ramo opcional): resolve sigla de ramo, tema transversal ou código TPU para ojbu_l1, ojbu_l2, ojbu_l3 ou tema_transversal da modalidade ontologia (references/ontologia-ojbu.md). Sem ramo devolve a ontologia inteira; quando já se sabe a área, informe ramo.
- consultar_regras_classificacao (secao opcional: protocolo, desempate, temas, schema ou exemplos): explica como a classificação OJBU decide, para conferir ou justificar um rótulo; sem secao devolve todas.
- consultar_tipo_documental (tipo; numero e ano opcionais, e ano exige numero): dá a família e sugestões de ramo de um tipo como LEI, SUM ou PEC. Tipo desconhecido volta com nota e família presumida: é presunção, não confirmação.
- consultar_orgaos_julgadores (tribunal; trecho_nome e limite opcionais): lista turmas, câmaras e seções, das mais às menos frequentes, para preencher orgao_julgador em pesquisar_decisoes; padrão 50, máximo 200; trecho_nome estreita.

Leia notas, recusas e limites do retorno. Entrada recusada (entrada_invalida) traz sempre «Confira os campos e os limites da consulta.», sem nomear o campo: reconfira obrigatórios e faixas no schema (como ano sem numero) e repita; não corrija por palpite. Vazio diz só que o vocabulário não tem aquela chave neste recorte: confira grafia, sigla ou tribunal, não invente código nem órgão e não conclua que o assunto, tipo ou órgão não existe no corpus. A lista de órgãos até o limite não é o rol completo do tribunal.

## Outras intenções

- Pesquisar tese qualificada: pesquisar_precedentes, por numero (ato ou tema) ou consulta (matéria ou ramo; texto livre vai a decisões), com filtros de tipo (súmula, SV, tema, IAC, IRDR, OJ, precedente normativo), tribunal, apenas_vinculantes e tipo_familia. Exemplo: `{"busca": {"numero": "7", "filtros": {"tribunal": "STJ", "tipo": "sumula"}}}`. Limite 10, sem cursor; inclui canceladas (incluir_canceladas); vinculatividade do registro. Status só com `status_confirmado: true`; falso ou ausente é «status não confirmado», a conferir no tribunal.
- Pesquisar conteúdo editorial: pesquisar_informativos exige busca.tribunal (STF ou STJ) e aceita consulta e filtros de ramo, ano ou numero_informativo. Padrão de 20 notas (1 a 50). Para continuar, repita recorte e quantidade com page_info.next_cursor em busca.cursor; pare na quantidade pedida. A janela cobre até três páginas e 50 notas; seu fim não prova fim do acervo. Informativo não substitui o acórdão nem prova vinculatividade.
- Ver versões de uma tese: ver_historico_juridico exige busca.id_documento (o entity_id de uma pesquisa de precedentes). Alterações de normas ficam em consultar_alteracoes_norma.
- Explorar citações: explorar_relacoes_juridicas, com relacao.modo citacoes (id_documento ou filtros.referencia_normalizada; filtros de sentido, tipo de relação e profundidade de 1 a 3), citantes_dispositivo (quem cita uma norma ou artigo) ou dispositivos_citados (o que um documento cita), sempre com identificadores devolvidos pela busca. Não invente IDs nem converta uma relação em decisão de mérito.
- Consultar cobertura: use consultar_cobertura_acervo e indique o as_of retornado. Contagem de cobertura não comprova completude nem serving.
- Abrir painel: chame abrir_painel_iajus apenas se a conexão o listar e o usuário pedir o painel ou houver um resultado profundo existente que deva ser aberto. Abrir o painel não inicia pesquisa.
- Apresentar síntese (opcional): apresentar_sintese transmite o texto da análise ao serviço remoto IAJUS, mesmo sendo apresentação. Use só se a conexão expuser a ferramenta, o host suportar o painel e o usuário tiver autorizado explicitamente esse envio à IAJUS; sem a autorização, mostre o texto, explique o destino e peça-a antes da chamada. Pedido de pesquisa, verificação de citações ou abertura do painel não autoriza por si só a transmissão. Sem autorização, ou com recusa, não chame apresentar_sintese e entregue a análise no chat. Autorizado, envie só o texto aprovado (até 8.192 bytes UTF-8) e, se útil, até 20 entity_ids de decisões BR da pesquisa: o entity_id real, nunca unit_id, consulta_id ou query_id, sem pedir IDs ao usuário. O corpus valida os metadados e descarta IDs indisponíveis; isso não confirma mérito nem citações. A tool não pesquisa, inicia Lex, chama modelo nem lê o histórico do host; o painel só auxilia a apresentação.

Cite só registros, links, trechos e estados que o retorno trouxer. Diferencie zero medido, erro, timeout, indisponibilidade e resultado parcial pelos campos retornados. Campos de autoridade: references/campos-e-trust.md.

## Planos e limites

O acesso segue o plano da conta IAJUS. O plano Gratuito inclui pesquisa assistida no IAJUS Studio, dentro dos créditos disponíveis. A pesquisa profunda está disponível a partir do Essencial. Consulte os planos, a cobertura e os limites em https://iajus.com.br/planos. Raio-X, Bisturi e Agentes Oráculos Jurídicos estão em liberação gradual. Antes de indicar esses recursos, confira o acesso da conta.

- Aviso `codigo` `plan_quota_exhausted`: acabaram os créditos de busca do plano da conta, que não são os créditos do Lex. Repita ao usuário a mensagem do servidor e ofereça o link dos planos. Não repita a mesma busca, nem por outra ferramenta ou outra chave.
- Aviso `codigo` `plan_court_not_included` (ou `plan_legislation_not_included`, para legislação), ou um `notice` que liste órgãos excluídos: o plano da conta não alcança essas fontes, o que não envolve os créditos do Lex. Repita ao usuário a mensagem do servidor e não repita a mesma busca. Diga que a cobertura de cada plano está na página de planos e nomeie os órgãos excluídos que o retorno indicar. A busca não cobriu esses órgãos: nunca apresente o resultado como cobertura deles nem diga «não está no acervo» ou «sem decisões» sobre eles. Para ampliar o alcance, ofereça o link dos planos.
