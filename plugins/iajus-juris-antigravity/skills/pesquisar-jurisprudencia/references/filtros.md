# Modos e filtros

## pesquisar_decisoes

Os filtros ficam em busca.filtros. Cada modo aceita só os seus:

| Filtro | hibrida | semantica | textual | expressao | ontologia | cnj |
|---|---|---|---|---|---|---|
| tribunal | sim | sim | sim | sim | sim | sim |
| ano_min, ano_max (julgamento) | sim | não | sim | sim | sim | não |
| ano | não | julgamento | não | não | não | ajuizamento |
| data_julgamento_min, data_julgamento_max (AAAA-MM-DD) | sim | não | sim | sim | não | não |
| tipo (espécie) | sim | não | sim | sim | não | só se o schema o listar |
| relator | sim | não | sim | sim | só com ramo | não |
| orgao_julgador, tipo_unidade | sim | não | sim | sim | não | não |
| classe (sigla) | classe | não | classe_sigla | classe_sigla | não | não |
| classe_cnj, uf_origem, tema_tipo, tema_numero, is_repercussao_geral | sim | não | sim | sim | não | não |
| assunto_cnj (código ou lista; exige todos) | sim | não | não | não | não | não |
| tipo_recurso | sim | não | não | não | não | não |
| natureza_foro (judicial, contas) | sim | sim | não | não | não | não |
| ramo_l1 (ramo OJBU) | sim | sim | não | não | ojbu_l1 | não |
| frase_exata | não | não | sim | não | não | não |
| ignorar_maiusculas, allow_unindexed_scan | não | não | não | sim | não | não |

- familia doutrina troca o acervo pelas obras de acesso aberto, em hibrida, semantica, textual e expressao. Com ela só valem frase_exata, ignorar_maiusculas e allow_unindexed_scan.
- expressao pede um trecho literal no padrão. allow_unindexed_scan verdadeiro aceita padrão sem trecho literal, sujeito a limite; só o use se o usuário aceitar uma busca mais lenta.
- ontologia exige filtros.ojbu_l1 (código ou slug) ou tema_transversal, nunca os dois. ojbu_l2 e ojbu_l3 exigem ojbu_l1; relator, escopo_rotulo e somente_principal só valem com ramo.
- cnj recebe numero ou os componentes sequencial, ano, segmento, tribunal_cnj e origem, não ambos.

## Ordem, tamanho e continuação

- limite: 20 por padrão, de 1 a 100. Para mais, repita consulta, filtros e tamanho com page_info.next_cursor em busca.cursor, até a quantidade pedida ou o fim.
- ordenar_por, com direcao_ordenacao: relevancia, ano ou tamanho em textual; ano ou tamanho em expressao; data, ano ou recente em cnj.
- hibrida, semantica e ontologia percorrem uma janela de até 100 resultados. O fim da janela não é o fim do acervo: refine o recorte para ir além.
- A consulta textual que é só um número de processo localiza o próprio processo e ignora a ordenação.

## explorar_relacoes_juridicas

| relacao.modo | O que responde | Campos |
|---|---|---|
| citacoes | O que um documento cita, quem o cita e a cadeia | id_documento ou filtros.referencia_normalizada; em filtros, sentido_relacao (out, in, both), tipo_relacao (como cita_sumula, cita_legislacao, aplica_tema), confianca_minima, somente_nao_resolvidas, profundidade (1 a 3) e vizinhos_por_nivel |
| citantes_dispositivo | Quem cita uma norma ou um artigo | id_documento da norma e filtros.dispositivo (como art_5) |
| dispositivos_citados | Os artigos de lei que um documento cita | id_documento |
| grafo_norma | As relações e alterações de uma norma | filtros.norma_ref (como LEI_8112_1990), profundidade e page |

- sentido_relacao in responde «quem cita este precedente». both e somente_nao_resolvidas valem só para um salto.
- Em um salto, continue com o cursor; com profundidade maior, a resposta vem em bloco. Em grafo_norma, repita com page igual a next_page até nulo.
- confianca_minima mede a extração da citação, não a concordância jurídica. A citação não diz se a decisão foi seguida, afastada ou superada: leia o trecho.
