---
name: consultar-legislacao
description: Acha e lê lei federal, artigo ou dispositivo do Brasil, mostra as alterações registradas e quem cita a norma, e acompanha projeto de lei na Câmara dos Deputados. Use para «o que diz o art. X», «qual lei trata de Y», vigência ou tramitação. Para lei de um estado, do Distrito Federal ou de um município, use consultar-legislacao-estadual.
allowed-tools: mcp__iajus__pesquisar_normas, mcp__plugin_iajus-juris_iajus__pesquisar_normas, mcp__iajus__pesquisar_artigos, mcp__plugin_iajus-juris_iajus__pesquisar_artigos, mcp__iajus__ler_documento, mcp__plugin_iajus-juris_iajus__ler_documento, mcp__iajus__localizar_norma_fonte_oficial, mcp__plugin_iajus-juris_iajus__localizar_norma_fonte_oficial, mcp__iajus__consultar_alteracoes_norma, mcp__plugin_iajus-juris_iajus__consultar_alteracoes_norma, mcp__iajus__enumerar_normas_federais, mcp__plugin_iajus-juris_iajus__enumerar_normas_federais, mcp__iajus__explorar_relacoes_juridicas, mcp__plugin_iajus-juris_iajus__explorar_relacoes_juridicas, mcp__iajus__consultar_tipo_documental, mcp__plugin_iajus-juris_iajus__consultar_tipo_documental, mcp__iajus__consultar_tramitacao_proposicao, mcp__plugin_iajus-juris_iajus__consultar_tramitacao_proposicao
---

# Consultar legislação federal

Se a conexão retornar 401 ou pedir autenticação, oriente a reconexão no host: no ChatGPT, reconectar a IAJUS pelas configurações da conexão; no Codex, executar `codex mcp login iajus` e reiniciar a sessão. Não peça tokens ou senhas no chat. Se uma ferramenta continuar ausente após autenticação, informe a indisponibilidade nesta conexão; não invente alias nem responda o mérito jurídico de memória.

Use só as ferramentas e os campos que a conexão listar: os schemas são fechados. Se a rota não estiver listada, diga que está indisponível e não presuma outro nome.

## Caminho mais curto

| O usuário traz | Rota |
|---|---|
| Número da norma | pesquisar_normas, modo numero, ou direto ler_documento, modo texto_norma |
| Nome ou apelido («CLT», «Lei Maria da Penha») | pesquisar_normas, modo nome_ou_apelido |
| Artigo de norma conhecida | ler_documento, modo texto_norma, com filtros.artigo |
| Tema («qual lei trata de…») | pesquisar_normas, modo hibrida, ou pesquisar_artigos |
| Palavra ou frase dentro de uma norma | ler_documento, modo busca_na_norma |
| Alterações | consultar_alteracoes_norma (references/grafo-alteracoes.md) |
| Quem cita um artigo, ou a rede da norma | explorar_relacoes_juridicas |
| Projeto de lei, PEC ou MP em andamento | consultar_tramitacao_proposicao |

```json
{"busca": {"modo": "numero", "numero": "8112", "filtros": {"tipo": "LEI", "ano": 1990, "esfera": "federal"}}}
{"leitura": {"modo": "texto_norma", "numero": "8112", "filtros": {"tipo": "LEI", "ano": 1990, "artigo": "117"}}}
{"leitura": {"modo": "dispositivo", "id_dispositivo": "<node_id devolvido pela pesquisa>"}}
{"leitura": {"modo": "busca_na_norma", "tipo": "LEI", "numero": "8112", "ano": 1990, "consulta": "acumulação de cargos"}}
{"leitura": {"modo": "navegacao", "id_dispositivo": "<node_id devolvido pela pesquisa>", "relacao": "filhos"}}
```

Leia o texto antes de citar: resultado de busca ou link não comprova o conteúdo. Cite a norma, o dispositivo, o trecho lido e a fonte devolvida.

## Norma antes da jurisprudência

Em pergunta de direitos, deveres ou regime, comece pela norma canônica, pelo número. A busca por tema pode não a trazer no topo, e nome ou apelido pode não resolver.

| Assunto | Norma |
|---|---|
| Constituição | CF de 1988 |
| Civil | Código Civil, Lei 10.406/2002 |
| Processo civil | CPC, Lei 13.105/2015 |
| Penal e processo penal | Código Penal, Decreto-Lei 2.848/1940; CPP, Decreto-Lei 3.689/1941 |
| Trabalho | CLT, Decreto-Lei 5.452/1943 |
| Tributário | CTN, Lei 5.172/1966; reforma tributária, EC 132/2023 e LC 214/2025 |
| Consumidor | CDC, Lei 8.078/1990 |
| Dados pessoais | LGPD, Lei 13.709/2018 |
| Licitações e contratos administrativos | Lei 14.133/2021 |
| Servidores públicos federais | Lei 8.112/1990 e CF, art. 39 |
| Criança e adolescente | ECA, Lei 8.069/1990 |
| Trânsito | CTB, Lei 9.503/1997 |

Se o ente for ambíguo (União, estado ou município; servidor sem indicação de ente), pergunte antes e não misture leis de entes diferentes.

## Pesquisar a norma

- pesquisar_normas, em busca.modo: numero, nome_ou_apelido, hibrida, semantica, textual (com frase_exata), expressao e ontologia. Cada modo tem os seus filtros: esfera e visao_normativa só existem em numero e nome_ou_apelido; incluir_historico, em hibrida, textual e expressao. Traz 20 por página (1 a 100); numero e nome_ou_apelido não têm cursor.
- pesquisar_artigos acha dispositivos legais, não artigos acadêmicos: consulta opcional e filtros norma (como LEI_13709_2018), tipo_unidade, ojbu_l1 e visao_normativa. Traz até 200, sem cursor.
- consultar_tipo_documental dá a família de um tipo normativo (como LEI) e sugestões de ramo.
- Em hibrida e semantica, o texto da consulta passa por modelos de inteligência artificial e por provedores contratados pela IAJUS, para gerar o vetor de busca. Eles formam uma cadeia de confiança: cada um recebe só o necessário para prestar o serviço e tem o dever de proteger os dados. Quem são: seção 5 de https://iajus.com.br/privacidade.
- Resultado que não é federal traz uf e municipio: confira o ente antes de citar.

## Ler a norma

- texto_norma exige numero, filtros.tipo e filtros.ano. Se faltar o ano, descubra-o pela busca; não o chute. Em formato texto, recorte com artigo, artigo_fim e anexo; em markdown, continue com offset igual a next_offset.
- dispositivo lê um nó pelo id_dispositivo que a busca devolveu, com os descendentes (incluir_filhos). navegacao lista os vizinhos: filhos, irmaos ou ancestrais.
- busca_na_norma procura dentro de uma norma federal: modo_leitura relevancia (o padrão), exato (frase literal) ou expressao (padrão). Continue com next_offset até nulo.
- Se o dispositivo não aparecer, diga qual caso ocorreu: a fonte não respondeu, a busca não o localizou, ou o texto lido por inteiro não o contém. Só o último sustenta que ele não consta da norma.

## Vigência e data

Diga vigente, alterada ou revogada só pelo que o retorno trouxer. Falta de status ou de evento não prova vigência nem que a norma nunca mudou. Antes de afirmar vigência, confira consultar_alteracoes_norma e declare o limite do histórico.

A leitura não recebe data: texto_norma e dispositivo não reconstroem a redação de um dia escolhido, e visao_normativa historica ou incluir_historico só recuperam material antigo. Para uma data passada, use fonte devolvida que comprove a redação e o período; sem ela, declare o limite. Se a data mudar a resposta e não puder ser inferida, pergunte; senão, informe o recorte adotado.

## Fonte oficial

- localizar_norma_fonte_oficial: identifica a norma. Por tema, com consulta (só federal; tipo, ano e limite são opcionais), ou pela identidade, com numero e tipo; nunca os dois. Não lê o texto. Exemplo: `{"consulta": "licitações e contratos administrativos", "tipo": "LEI"}`.
- consultar_alteracoes_norma: numero, tipo e ano de uma norma federal; devolve as alterações registradas, não a redação de uma data.
- enumerar_normas_federais: tipo e ano; lista o que a fonte devolve para o par, sem cursor. Serve para inventário, não para achar uma norma.
- entrada_invalida: falta um campo ou a combinação não é aceita. A mensagem não nomeia o campo: reveja o schema e repita. O que só o usuário sabe (tipo, número, ano), peça a ele.

## Projeto de lei na Câmara

consultar_tramitacao_proposicao lê, na hora, uma proposição da Câmara dos Deputados: autores, ementa, situação com data, links e eventos, do mais recente ao mais antigo.

- Informe id_proposicao, devolvido por consulta anterior, ou casa (camara), tipo, numero e ano; nunca os dois. Continue com page_info.next_cursor em cursor.
- Outra casa responde fora_de_cobertura: não foi consultada. Diga isso como limite, nunca como ausência do projeto.
- Se a Câmara não responder, nada foi medido: diga isso e não responda a situação de memória.
- Projeto não é norma vigente. Se virou lei, localize a lei.

## A busca terminou? Continue ou avise

Leia error_code, busca_status, busca_motivos e filtros_ignorados antes de responder.

- parcial, ou completa com janela_limitada ou paginacao: use o que veio, diga o que faltou e continue só com o cursor ou o next_offset devolvido, com os mesmos filtros.
- incompleta, falha, fonte indisponível ou timeout: repita uma vez; se persistir, diga que FALHOU. Nunca diga que a norma não existe.
- completa com zero resultados: zero medido neste recorte; não prova que a norma não exista.
- rate_limited: espere o retry_after_ms e repita a mesma chamada uma vez.
- filtros_ignorados não vazio: o filtro não valeu. Diga isso; nunca retire um filtro sem a autorização do usuário.

As ferramentas desta skill não usam créditos do Lex. Se a consulta direta não resolver a pergunta, ofereça ao usuário a pesquisa Lex (skill pesquisa-juridica-lex); não a inicie sem o pedido ou o aceite dele.

## Planos e limites

O plano Gratuito tem limite semanal de buscas; a pesquisa Lex usa os créditos do Lex da conta. Planos: https://iajus.com.br/planos.

- Aviso `codigo` `plan_quota_exhausted`: acabaram as buscas do plano neste período, que não são os créditos do Lex.
- Aviso `codigo` `plan_court_not_included` ou `plan_legislation_not_included`, ou um `notice` que liste órgãos excluídos: a fonte está fora do plano da conta, o que não envolve os créditos do Lex. Ela não foi pesquisada: nomeie o que o retorno excluir e nunca diga que a decisão ou a norma não existe.

Nos dois casos, repita ao usuário a mensagem do servidor e não repita a mesma busca, nem por outra ferramenta ou outra chave. Acesso negado ou código desconhecido: repita a mensagem do servidor, sem deduzir o motivo, e pare.
