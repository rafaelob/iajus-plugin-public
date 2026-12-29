# Estado, autoridade e prova

O retorno da ferramenta é a única prova de cada afirmação. Use um campo só quando ele vier; não invente o que falta nem transforme um rótulo interno em conclusão jurídica.

## Estado de um precedente

`status_confirmado` é a única autoridade, e é sim ou não:

| Retorno | O que dizer |
|---|---|
| `status_confirmado: true` | O estado dito: vigente, cancelada, superada ou revogada, com o ato e a data que vierem. Vale mesmo sem o link do ato: diga só que o link não veio. |
| `status_confirmado: true` com `ato_pendente_de_coleta: true` | «Cancelada segundo o registro oficial do tribunal; ato de cancelamento ainda não coletado», sem inventar ato nem data. |
| `status_confirmado: false`, campo ausente ou `status_vigencia: "desconhecida"` | «Status não confirmado», com o motivo de `status_motivo`. `status_alegado_sem_prova` é só o que a fonte alegou. |

- Precedente com status não confirmado continua na resposta, com o pedido de conferência no tribunal emissor. Nunca o descreva como vigente, vinculante, atual, cancelado ou superado, nem o conte como amparo em vigor.
- Não passe o estado de uma espécie a outra de mesmo número (Súmula N e OJ N).
- ver_historico_juridico dá as versões pelo id_documento. Histórico vazio não prova que nada mudou.
- Vinculatividade é a registrada; ela não confirma o estado atual nem a aplicação aos fatos.

## Os outros campos

- especie, tipo_canonico, tipo_label, tipo_familia e materia classificam o registro; não deduza a espécie pela ementa (especies.md).
- relator, redator_acordao e revisor são papéis diferentes: não atribua a autoria do acórdão ao relator sem prova.
- Informativo e boletim são conteúdo editorial, não decisão nem precedente vinculante.
- Preserve identificador, fonte, link, datas e limites como vieram.

## Quando não há resultado

Zero medido, erro, timeout, parcialidade e falha de medição são coisas diferentes. Só o zero medido, com a busca concluída, sustenta «não está neste recorte». Nenhum deles prova que o acervo está completo: para isso, consulte consultar_cobertura_acervo e dê o as_of.
