# Achar o valor de um filtro

As ferramentas desta página têm campos planos. Elas não pesquisam nem abrem decisões, não classificam texto novo e não mostram o rótulo de um documento.

| Para saber | Ferramenta | Campos |
|---|---|---|
| Código ou slug de um ramo, ou tema transversal | consultar_ontologia_ojbu | ramo (sigla, tema ou código TPU), formato (markdown ou json) |
| Nome da turma, câmara ou seção | consultar_orgaos_julgadores | tribunal; trecho_nome e limite são opcionais |
| Família de um tipo documental (LEI, SUM, PEC) | consultar_tipo_documental | tipo; numero e ano são opcionais, e ano exige numero |
| Como a classificação decide um ramo | consultar_regras_classificacao | secao: protocolo, desempate, temas, schema ou exemplos |

Exemplo: `{"ramo": "DCV", "formato": "json"}` em consultar_ontologia_ojbu. Sem ramo, a ontologia vem inteira; prefira informá-lo.

## Usar o ramo na pesquisa

O código vai em pesquisar_decisoes, modo ontologia, em filtros.ojbu_l1 (com ojbu_l2 e ojbu_l3, se houver), ou em filtros.tema_transversal. No modo hibrida, vai em filtros.ramo_l1. Um assunto amplo, sem ramo definido, pede hibrida, não um código presumido.

## Ler o retorno

- entrada_invalida é campo ausente ou fora da faixa, como ano sem numero: corrija e repita.
- Resultado vazio diz só que o vocabulário não tem aquela chave: confira a grafia, a sigla ou o tribunal. Não invente código nem órgão, nem conclua que o assunto não existe no acervo.
- Tipo desconhecido volta com nota e família presumida: é presunção.
- A lista de órgãos vem dos mais aos menos frequentes e não é o rol completo do tribunal; use trecho_nome para estreitar.
