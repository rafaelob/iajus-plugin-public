---
name: pesquisar-jurisprudencia
description: Pesquisa decisões, precedentes qualificados, informativos e relações jurídicas brasileiras na IAJUS. Use para acórdãos, número CNJ, súmulas, temas e teses de tribunais. Não use para pesquisar legislação.
---

# Pesquisar jurisprudência brasileira

Na conversa principal, execute a pesquisa pelas ferramentas da conexão IAJUS BR. Ao
delegar a um dos oito especialistas, leia [coordenação dos agentes](references/coordenacao-agentes.md).
Se você for o especialista, as consultas abaixo são solicitações ao principal; analise
somente os resultados recebidos e devolva a lacuna quando faltarem fontes.

Use somente os nomes e schemas que a conexão realmente exibe. Os schemas são fechados: envie apenas os campos aceitos pelo ramo escolhido. Se uma rota não estiver listada, informe a indisponibilidade; não presuma outro nome.

## Caminho mais curto

1. Número de processo: pesquisar_decisoes, modo cnj. Frase entre aspas: modo textual com frase_exata. Assunto: modo hibrida. Súmula, tema ou tese qualificada: pesquisar_precedentes.
2. Abra com ler_documento a decisão que vai sustentar a resposta.
3. Responda e cite; pare quando a pergunta estiver respondida.

## A busca terminou? Continue ou avise

Leia error_code, busca_status, busca_motivos, aviso_busca e filtros_ignorados antes de responder. Resultado parcial serve, com o limite dito. Só o zero medido permite dizer que algo não está no acervo, e só no recorte consultado.

| Sinal | O que fazer |
|---|---|
| parcial | Uma parte da busca não terminou. Use o que veio, diga o que faltou e nunca conclua que nada mais existe. |
| completa, com janela_limitada ou paginacao em busca_motivos | A busca terminou, mas há mais para ver. Continue com page_info.next_cursor ou refine o recorte; a lista não é o conjunto. |
| incompleta, com falha_busca ou timeout | A busca não terminou. Repita uma vez com recorte mais estreito; se persistir, diga que a busca FALHOU. Nunca diga «não encontrado». |
| completa com zero resultados | Zero medido neste recorte: diga «não está no acervo», que não prova que a decisão não exista, e, se vier link_pesquisa_geral, ofereça-o como a pesquisa oficial do tribunal. no_result_reason como index_gap, embedding_gap, timeout_degraded, source_error ou unattributed_empty não autoriza essa frase. |
| rate_limited | A ferramenta não foi executada. Espere o retry_after_ms e repita a mesma chamada uma vez. |
| cursor_invalido, cursor_expirado ou cursor_resultados_alterados | Refaça a mesma busca sem cursor e não some a primeira página repetida como resultados novos. |
| input_contract_refused | A entrada não foi lida (número que não normaliza, regex malformada, tipo inexistente). Reformule como a mensagem indicar; não é falha do acervo. |
| filtro_nao_suportado, ou filtros_ignorados não vazio | O filtro não foi aplicado. Mantenha a restrição do usuário, informe a limitação e só repita por outra modalidade com o mesmo filtro e recorte equivalente. Se for preciso remover ou enfraquecer a restrição, pare e pergunte. |

Continue só com o cursor que a resposta trouxe, com a mesma consulta, filtros e tamanho; nunca monte um cursor nem deduza a última página de uma lista curta. Se o host desistir de esperar, o resultado é desconhecido, não zero. Não prometa tempo de resposta.

As ferramentas desta skill não usam créditos do Lex. Se a busca direta não resolver a pergunta, ofereça ao usuário a pesquisa Lex (skill pesquisa-juridica-lex); não a inicie sem o pedido ou o aceite dele.

## Pesquisa de decisões

pesquisar_decisoes recebe um único objeto busca com modo. Exemplo (híbrida, recortada por tribunal e ano):

```json
{"busca": {"modo": "hibrida", "consulta": "responsabilidade civil por vazamento de dados pessoais", "filtros": {"tribunal": "STJ", "ano_min": 2020}}}
```

Escolhas que mudam o resultado:

- Frase exata ou ideia parecida: para saber se uma frase aparece, use textual com frase_exata e abra a decisão; para achar argumento semelhante, use hibrida ou semantica. Paráfrase ou primeira posição não prova que a frase consta.
- tipo omitido traz só decisões colegiadas. Decisão monocrática e despacho vêm quando pedidos em filtros.tipo (decisao_monocratica, despacho); cnj não aceita tipo: para um processo, use textual com o número em consulta. Sentença ainda não é servida: volta vazia, com aviso.
- Tribunal: mantenha o que o usuário disse, também o estadual (TJSP, TJPR). Se o mesmo número existir em mais de um tribunal, mostre cada um com o seu ou pergunte.
- Ano: o ano dentro de um número («Acórdão 2622/2015») identifica o ato; ano_min e ano_max filtram a data do julgamento. Na dúvida, pergunte; nunca troque a busca com filtro por outra sem ele.
- Doutrina de acesso aberto: filtros.familia doutrina, que só combina com frase_exata, ignorar_maiusculas e allow_unindexed_scan. Leia a obra em ler_documento, modo texto_doutrina, com o documento_id de ref_interna; para baixar, dê o link da fonte.

| modo | Uso e filtros próprios |
|---|---|
| hibrida | Pergunta em consulta; combina significado e texto. Aceita tribunal, ano_min/ano_max e data_julgamento_min/max (AAAA-MM-DD), relator, orgao_julgador, tipo e tipo_unidade, classe, OJBU (ramo_l1) e natureza_foro, mais os filtros do Brasil abaixo. |
| semantica | Consulta por significado. Aceita tribunal, um único ano, kind, ramo_l1, natureza_foro e discovery_only. Não aceita faixa de anos. |
| textual | Termos no texto em consulta; filtros de órgão, classe_sigla, anos/datas e frase_exata, mais os filtros do Brasil abaixo. Aceita ordenar_por (relevancia, ano, tamanho) e direcao_ordenacao. |
| expressao | Regex POSIX em expressao (não em consulta); filtros de órgão, classe_sigla, anos/datas e ignorar_maiusculas, mais os filtros do Brasil abaixo. allow_unindexed_scan é opt-in explícito e o padrão é falso. |
| ontologia | filtros é obrigatório: informe ojbu_l1 (código ou slug) ou tema_transversal. Aceita também tribunal e ano_min/ano_max (inteiros, ano de julgamento). ojbu_l2 e ojbu_l3 (inteiros) exigem ojbu_l1; relator, escopo_rotulo e somente_principal (booleano, padrão verdadeiro) valem só no recorte por ramo, e tema_transversal não combina com filtros de ramo, escopo, relator nem somente_principal. Consulte references/ontologia-ojbu.md. |
| cnj | Informe numero completo ou componentes em filtros (sequencial, ano, segmento, tribunal_cnj, origem), não ambos. Aceita ordenar_por (data, ano, recente). |

Filtros do Brasil, em filtros:

| Filtro | Tipo | Modos que aceitam |
|---|---|---|
| classe_cnj | inteiro a partir de 1 (código da classe processual CNJ) | hibrida, textual, expressao |
| uf_origem | texto de duas letras (UF de origem) | hibrida, textual, expressao |
| assunto_cnj | inteiro a partir de 1 ou lista de inteiros; a lista exige todos os códigos | hibrida |
| tema_tipo | texto (categoria do tema registrada na decisão) | hibrida, textual, expressao |
| tema_numero | inteiro a partir de 1 (número do tema registrado na decisão) | hibrida, textual, expressao |
| is_repercussao_geral | booleano (recorta o reconhecimento de repercussão geral) | hibrida, textual, expressao |

O limite padrão é 20 (1 a 100, conforme a quantidade pedida). Para mais, repita consulta, filtros e tamanho com page_info.next_cursor em busca.cursor; pare na quantidade pedida ou sem continuação.

Híbrida, semântica, textual e ontológica percorrem uma janela de até três páginas e 100 resultados (60 com páginas de 20). O fim da janela não é o fim do acervo: refine o recorte para ir além. Expressão e CNJ usam a paginação do executor; varredura sem índice pode vir sem cursor. A consulta textual por número de processo exato, sem frase_exata nem cursor, localiza o próprio processo: ignora ordenação e tamanho_pagina e não admite tema_tipo nem discovery_only.

Comece pela modalidade adequada à pergunta. Buscas adicionais só para fato faltante, pedido exaustivo ou afirmação ainda sem suporte, não para melhorar o fraseado. Para “entendimento atual”, priorize precedentes qualificados (pesquisar_precedentes); confira o estado retornado antes de usá-los como amparo.

Ranking, similaridade e proximidade na ontologia só acham candidatos: não provam força jurídica, atualidade nem pertinência ao caso. Para avaliar um precedente, confira espécie, órgão, tese, situação e alcance no caso. apenas_vinculantes seleciona a vinculatividade registrada, sem confirmar a situação atual nem a aplicação aos fatos. Distinga fundamento vinculante comprovado de orientação editorial; não atribua efeito vinculante pelo nome, órgão ou posição na busca.

## Consulta por número de processo

Quando o usuário citar um número, a tabela abaixo diz a ferramenta e como passar cada forma. O CNJ incompleto tem regra própria, depois da tabela e da lista do que a busca não lê.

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
- número do acórdão do CARF com a sigla do colegiado («CSRF/01-05.123»): o redutor da busca não lê letras, e a grafia guardada no acervo para a máscara antiga CSRF/TT-NN.NNN não foi medida (UNVERIFIED). Busque o número como está escrito; se a busca o recusar ou nada achar, peça o número do processo (NUP) ou o tema e o ano.

Nunca monte nem invente a parte que falta: o que só o usuário sabe, peça a ele.
<!-- registro_identificadores:fim -->

CNJ incompleto ou de origem desconhecida, como «0600201-63.2024»: o numero truncado é recusado. Não monte os 20 dígitos nem invente a origem (nunca «6.00.0000»). Omita numero e envie em filtros sequencial (600201), ano (2024, o do ajuizamento; o sequencial sozinho é recusado) e, se souber, segmento (o dígito J do CNJ) e tribunal_cnj. Entre os resultados, escolha o que tiver classe e tese compatíveis com o que o usuário descreveu; se mais de um servir, mostre-os e pergunte.

Uma linha que apenas cita o número no texto não é a decisão pedida. Quando signals.numero_citado vier verdadeiro, ou o aviso disser que a decisão com esse número não foi encontrada e que as decisões listadas só contêm o número, diga isso ao usuário e não apresente nenhuma delas como o julgamento do processo.

## Ler uma decisão

Para ler uma decisão devolvida pela busca, use ler_documento com leitura.modo texto_acordao e o unit_id (UUID) exato do resultado:

```json
{"leitura": {"modo": "texto_acordao", "unit_id": "<unit_id do resultado>"}}
```

Só esse ramo abre decisões. Os campos opcionais são parte (inteiro_teor, o padrão, ou ementa), offset, versao_texto e, para ler dentro da decisão, consulta, modo_leitura, secao, janela e k. A leitura é paginada em caracteres: para continuar, repita com o next_offset devolvido e a versao_texto da página anterior, até next_offset nulo; se a resposta disser que o texto mudou, recomece do zero. O campo conteudo diz o que veio: com ementa ou texto da unidade, o inteiro teor não foi servido e votos, relator e resultado se conferem na fonte oficial (link devolvido).

Para achar o trecho num acórdão longo sem paginar tudo, ou ler só uma parte dele, leia dentro da decisão:

```json
{"leitura": {"modo": "texto_acordao", "unit_id": "<unit_id do resultado>", "consulta": "<frase ou termos>", "modo_leitura": "relevancia", "secao": "voto"}}
```

- consulta: frase ou termos, até 500 caracteres, sem diferença de acento, caixa ou espaço. A resposta traz trechos (inicio, fim, secao, texto, ocorrencias, motivo) e escopo, no lugar da página.
- modo_leitura, só com consulta: relevancia (o padrão) devolve os k trechos mais relevantes; exato procura a frase literal e devolve todas as ocorrências, contadas em total_ocorrencias (continue com next_offset e a mesma versao_texto).
- secao: cabecalho, ementa, relatorio, voto_relator, dispositivo, voto_vogal, voto_vencido, voto_vista, declaracao_voto, acordao, certidao_julgamento, assinatura, voto_sem_atribuicao (voto cujo autor o texto não deixou identificar: não o atribua a ninguém) e os aliases preambulo e voto; vale com ou sem consulta e só no inteiro teor. certidao_julgamento contém o resultado do julgamento (extrato da ata ou certidão). voto abrange do primeiro ao último voto, inclusive os trechos entre eles e o dispositivo que fecha o último; para um voto específico, use o rótulo correspondente. Se uma seção se repete, a consulta percorre todas as ocorrências; sem consulta, a leitura pagina uma e informa os offsets das outras. Seção não detectada responde secao_indisponivel com as seções achadas: se outra seção listada servir ao mesmo pedido, peça-a. Se só vier desconhecida (segmentação plana), ou o texto servido for ementa ou texto da unidade, declare que a seção não foi isolada; a leitura sem secao ou pela fonte oficial não comprova esse recorte.
- janela, só com consulta: contexto por trecho, de 200 a 4.000 caracteres (padrão 1.200). k, só com consulta: trechos ou ocorrências por resposta, de 1 a 50 (padrão 5 em relevancia, 20 em exato). Fora da faixa é ajustado e declarado em avisos.

Relevância só ordena trechos: não diz o papel do trecho no julgamento nem prova que algo não consta. Só o modo_leitura exato sobre o inteiro teor completo, com total_ocorrencias 0 e o aviso de que o inteiro teor não contém a frase, sustenta que uma frase não consta, e só no escopo lido: com secao, o aviso diz «na seção X» e a ausência vale só naquela seção. Com busca_status parcial (íntegra cortada) ou conteudo ementa, a ausência não está provada; de outro modo, diga que a leitura não cobriu o acórdão inteiro.

## Fundamentação dura

Dados de um julgamento (relator, redator, vencidos, votos, placar, resultado, tese, data, órgão julgador) só podem vir de um trecho que uma ferramenta devolveu nesta conversa. Sem o trecho, diga «não localizei esse dado no trecho da decisão»; nunca complete de memória, mesmo reconhecendo o caso. Se nenhuma ferramenta devolveu informação, não responda o mérito: diga que não localizou e ofereça pesquisar. Se o usuário contestar («tem certeza?», uma correção), consulte de novo pelo número completo e cite o trecho devolvido; não se esquive nem ceda sem reconsultar. O trecho de uma decisão já localizada se acha lendo-a com ler_documento (seção anterior).

## Direitos, deveres e regime

Em pergunta sobre direitos, deveres ou regime jurídico de uma categoria, busque antes a norma canônica pelo número (skill consultar-legislacao, que traz o mapa por assunto) e só depois a jurisprudência sobre ela.

Se a cobertura de órgãos de jurisprudência importar, consulte antes consultar_cobertura_acervo (secao orgaos, familia jurisprudencia), quando disponível, e preserve as_of e limites. Verificada a identidade, data e redação da norma (ou registrado o que faltou, conforme consultar-legislacao), localize a decisão em pesquisar_decisoes, leia o trecho com ler_documento em texto_acordao pelo unit_id retornado e associe a citação ao que foi lido. Para conferir uma citação fornecida, siga verificar-citacoes. Se faltar uma etapa, informe a lacuna e limite a conclusão ao comprovado; cobertura não confirma um documento. Data de julgamento filtra decisões, não prova a redação vigente naquela data.

## Vocabulário jurídico por operação

Para descobrir o valor certo de um filtro, há uma ferramenta por operação, com campos planos: consultar_ontologia_ojbu (ramos e temas), consultar_regras_classificacao (como a classificação decide), consultar_tipo_documental (família de um tipo como LEI ou SUM) e consultar_orgaos_julgadores (turmas, câmaras e seções de um tribunal). Elas não pesquisam nem abrem decisões. Campos, recusas e limites: references/vocabulario.md.

## Outras intenções

- Pesquisar tese qualificada: pesquisar_precedentes, por numero (do ato ou tema) ou consulta (matéria ou ramo, como trabalhista; não é texto livre), com filtros de tipo (súmula, SV, tema, IAC, IRDR, OJ, precedente normativo), tribunal, apenas_vinculantes e tipo_familia. Exemplo: `{"busca": {"numero": "7", "filtros": {"tribunal": "STJ", "tipo": "sumula"}}}`. Para texto livre, pesquise decisões. O limite é 10 e não há cursor. Canceladas ficam incluídas e marcadas por padrão (incluir_canceladas); a vinculatividade depende do registro. Status de precedente: só `status_confirmado: true` confirma vigente, cancelado, superado ou revogado. Com `false`, ausente ou `status_vigencia: "desconhecida"`, escreva «status não confirmado» com o motivo (`status_motivo`), mantenha o precedente e mande conferir no tribunal emissor; nunca o dê como vigente nem cancelado, e não passe status entre espécies de mesmo número (Súmula N e OJ N). Detalhes em references/campos-e-trust.md.
- Pesquisar conteúdo editorial: pesquisar_informativos exige busca.tribunal (STF ou STJ) e aceita consulta e filtros de ramo, ano, numero_informativo ou processo (o número do caso). O padrão é 20 notas, com limite de 1 a 50. Para continuar, repita o recorte e a quantidade com page_info.next_cursor em busca.cursor; pare na quantidade pedida. A janela recuperada cobre até três páginas, limitada a 50 notas, e seu fim não prova fim do acervo. Informativo não substitui o acórdão nem prova vinculatividade.
- Ver versões de uma tese: ver_historico_juridico exige busca.id_documento (o entity_id devolvido por uma pesquisa de precedentes). Alterações de normas ficam em consultar_alteracoes_norma.
- Explorar citações: explorar_relacoes_juridicas, com relacao.modo citacoes (id_documento ou filtros.referencia_normalizada; filtros de sentido, tipo de relação e profundidade de 1 a 3), citantes_dispositivo (quem cita uma norma ou artigo), dispositivos_citados (o que um documento cita) ou grafo_norma (relações de uma norma), sempre com identificadores devolvidos pela busca. Não invente IDs nem converta uma relação em decisão de mérito.
- Consultar cobertura: use consultar_cobertura_acervo e indique o as_of retornado. Contagem de cobertura não comprova completude nem serving.
- Abrir painel: chame abrir_painel_iajus apenas se a conexão o listar e o usuário pedir o painel ou houver um resultado profundo existente que deva ser aberto. Abrir o painel não inicia pesquisa.
- Apresentar síntese (opcional): apresentar_sintese transmite o texto da análise ao serviço remoto IAJUS. Só chame se a ferramenta estiver listada, o host mostrar o painel e o usuário tiver autorizado explicitamente esse envio; pedido de pesquisa ou de painel não é autorização. Sem ela, entregue a análise no chat. Antes de chamar, leia references/painel-e-sintese.md.

## Como citar

Para cada decisão: tribunal, classe e número, órgão julgador, relator, data do julgamento e o link que veio no retorno; omita o que não veio. Entre aspas, só texto lido nesta conversa, dizendo se é da ementa ou do inteiro teor. Cite apenas registros, links, trechos e estados que o retorno realmente trouxer. Diferencie zero medido, erro, timeout, indisponibilidade e resultado parcial conforme os campos retornados. Consulte references/campos-e-trust.md para tratar campos de autoridade.

## Planos e limites

O plano Gratuito tem limite semanal de buscas; a pesquisa Lex usa os créditos do Lex da conta. A cobertura e os limites de cada plano estão em https://iajus.com.br/planos.

- Aviso `codigo` `plan_quota_exhausted`: acabaram as buscas do plano da conta neste período, que não são os créditos do Lex. Repita ao usuário a mensagem do servidor, com o momento da renovação, e não repita a mesma busca, nem por outra ferramenta ou outra chave.
- Aviso `codigo` `plan_court_not_included` (ou `plan_legislation_not_included`, para legislação), ou um `notice` que liste órgãos excluídos: o plano da conta não alcança essas fontes, o que não envolve os créditos do Lex. Repita ao usuário a mensagem do servidor, nomeie os órgãos excluídos que o retorno indicar e não repita a mesma busca. A busca não cobriu esses órgãos: nunca diga «não está no acervo» nem «sem decisões» sobre eles.
- Acesso negado ou código desconhecido: repita a mensagem do servidor, sem deduzir o motivo, e pare. Uma recusa não é resultado jurídico nem ocasião para vender plano.
