# Vocabulário jurídico por operação

Cada ferramenta abaixo faz uma operação de vocabulário, com campos planos, para descobrir o valor certo de um filtro antes de pesquisar_decisoes. Não pesquisam nem abrem decisões, não classificam texto novo nem mostram rótulos atribuídos a um documento.

- consultar_ontologia_ojbu (formato markdown ou json; ramo opcional): resolve sigla de ramo, tema transversal ou código TPU para ojbu_l1, ojbu_l2, ojbu_l3 ou tema_transversal da modalidade ontologia (references/ontologia-ojbu.md). Sem ramo devolve a ontologia inteira; quando já se sabe a área, informe ramo.
- consultar_regras_classificacao (secao opcional: protocolo, desempate, temas, schema ou exemplos): explica como a classificação OJBU decide, para conferir ou justificar um rótulo; sem secao devolve todas.
- consultar_tipo_documental (tipo; numero e ano opcionais, e ano exige numero): dá a família e sugestões de ramo de um tipo como LEI, SUM ou PEC. Tipo desconhecido volta com nota e família presumida: é presunção, não confirmação.
- consultar_orgaos_julgadores (tribunal; trecho_nome e limite opcionais): lista turmas, câmaras e seções, das mais às menos frequentes, para preencher orgao_julgador em pesquisar_decisoes; padrão 50, máximo 200; trecho_nome estreita.

Leia notas, recusas e limites do retorno. Entrada recusada (entrada_invalida) traz sempre «Confira os campos e os limites da consulta.», sem nomear o campo: reconfira obrigatórios e faixas no schema (como ano sem numero) e repita; não corrija por palpite. Vazio diz só que o vocabulário não tem aquela chave neste recorte: confira grafia, sigla ou tribunal, não invente código nem órgão e não conclua que o assunto, tipo ou órgão não existe no corpus. A lista de órgãos até o limite não é o rol completo do tribunal.
