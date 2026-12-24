---
name: corpus-status
description: Consulta cobertura e atualização declaradas pelo read-model do corpus IAJUS, sempre preservando as_of, limites e estado da medição. Não estima nem extrapola contagens.
allowed-tools: mcp__iajus__consultar_cobertura_acervo, mcp__plugin_iajus-juris_iajus__consultar_cobertura_acervo, mcp__iajus__consultar_cobertura_legislacao, mcp__plugin_iajus-juris_iajus__consultar_cobertura_legislacao, mcp__iajus__consultar_ontologia_ojbu, mcp__plugin_iajus-juris_iajus__consultar_ontologia_ojbu, mcp__iajus__consultar_tipo_documental, mcp__plugin_iajus-juris_iajus__consultar_tipo_documental, mcp__iajus__consultar_orgaos_julgadores, mcp__plugin_iajus-juris_iajus__consultar_orgaos_julgadores
---

# Estado do acervo IAJUS

Se a conexão retornar 401 ou pedir autenticação, oriente a reconexão no host: no ChatGPT, reconectar a IAJUS pelas configurações da conexão; no Codex, executar `codex mcp login iajus` e reiniciar a sessão. Não peça tokens ou senhas no chat. Se uma ferramenta continuar ausente após autenticação, informe a indisponibilidade nesta conexão; não invente alias nem responda o mérito jurídico de memória.

Use somente as ferramentas de cobertura listadas nesta conexão. O retorno descreve a medição do leitor; não certifica completude, fonte ao vivo, direito de leitura integral ou serving em produção.

Para consultar a cobertura geral, use consultar_cobertura_acervo. secao aceita tudo (padrão), familias, contadores, orgaos, qualificadas, legislacao ou matriz. familia (jurisprudencia, legislacao ou doutrina) só vale com secao orgaos. O campo limite corta linhas de ranking nas seções tudo e orgaos; não reduz totais. Para saber o que há de um tribunal num mês, use secao matriz com tribunal e mes_julgamento (AAAA-MM). Para o mapa de fontes normativas, use consultar_cobertura_legislacao, com esfera (federal, estadual ou municipal) e uf opcionais; federal não aceita uf. O mapa cadastrado não equivale a número de documentos consultáveis.

```text
consultar_cobertura_acervo     {"secao": "orgaos", "familia": "jurisprudencia", "limite": 20}
consultar_cobertura_acervo     {"secao": "matriz", "tribunal": "STJ", "mes_julgamento": "2024-03"}
consultar_cobertura_legislacao {"esfera": "estadual", "uf": "SP"}
```

Repita o as_of, o estado e os limites retornados. live indica medição na chamada; um timestamp anterior é um retrato daquele instante. Esse as_of descreve a medição, não a vigência de uma norma, a atualização de cada documento ou um corte histórico escolhido pelo usuário; essas entradas não recebem as_of. Não converta ausência de uma métrica, falha, parcialidade ou timeout em zero. Zero medido difere de ausência ou de falha de medição. A saída não atesta que um documento específico está servido. Use consultar_ontologia_ojbu, consultar_tipo_documental ou consultar_orgaos_julgadores apenas para identificar códigos, classificações ou os órgãos julgadores de um tribunal, não para contar cobertura.

Normalmente uma chamada resolve o panorama. Chamadas adicionais só para recortar uma seção ou completar uma métrica efetivamente disponível, não para reformular a mesma pergunta. Não some contagens de recortes que possam se sobrepor.

## Planos e limites

O plano Gratuito tem limite semanal de buscas. Planos: https://iajus.com.br/planos. A cobertura do acervo não é a cobertura do plano: o plano da conta pode cobrir menos órgãos que o acervo, então não apresente a cobertura do acervo como o que a conta do usuário alcança. Se uma ferramenta retornar o aviso `codigo` `plan_quota_exhausted`, acabaram as buscas do plano da conta neste período, que não são os créditos do Lex: repita ao usuário a mensagem do servidor e não repita a mesma busca.
