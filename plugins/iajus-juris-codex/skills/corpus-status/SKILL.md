---
name: corpus-status
description: Diz o que há no acervo IAJUS (tribunais, famílias, quantidades, meses e fontes de legislação), sempre com a data da medição. Use para «vocês têm decisões do tribunal X?», «até quando vai o acervo?» ou «quantas súmulas há?». Não acha nem lê documentos.
allowed-tools: mcp__iajus__consultar_cobertura_acervo, mcp__plugin_iajus-juris_iajus__consultar_cobertura_acervo, mcp__iajus__consultar_cobertura_legislacao, mcp__plugin_iajus-juris_iajus__consultar_cobertura_legislacao, mcp__iajus__consultar_orgaos_julgadores, mcp__plugin_iajus-juris_iajus__consultar_orgaos_julgadores
---

# Estado do acervo IAJUS

Se a conexão retornar 401 ou pedir autenticação, oriente a reconexão no host: no ChatGPT, reconectar a IAJUS pelas configurações da conexão; no Codex, executar `codex mcp login iajus` e reiniciar a sessão. Não peça tokens ou senhas no chat. Se uma ferramenta continuar ausente após autenticação, informe a indisponibilidade nesta conexão; não invente alias nem responda o mérito jurídico de memória.

Use só as ferramentas e os campos que a conexão listar: os schemas são fechados. Se a rota não estiver listada, diga que está indisponível e não presuma outro nome.

- consultar_cobertura_acervo, em secao: tudo (o padrão), familias, contadores, orgaos, qualificadas, legislacao ou matriz. familia (jurisprudencia, legislacao ou doutrina) só vale com orgaos. limite corta as linhas do ranking e não reduz os totais. Para um tribunal em um mês, use matriz com tribunal e mes_julgamento (AAAA-MM).
- consultar_cobertura_legislacao: o mapa de fontes por esfera (federal, estadual ou municipal) e uf; federal não aceita uf. O mapa é cadastral: não diz quantos documentos há nem se a fonte responde agora.
- consultar_orgaos_julgadores: turmas, câmaras e seções de um tribunal. Serve para nomes, não para contar.

```text
consultar_cobertura_acervo     {"secao": "orgaos", "familia": "jurisprudencia", "limite": 20}
consultar_cobertura_acervo     {"secao": "matriz", "tribunal": "STJ", "mes_julgamento": "2024-03"}
consultar_cobertura_legislacao {"esfera": "estadual", "uf": "SP"}
```

## Responder

- Dê o número com o as_of, o estado e os limites devolvidos. as_of é a data da medição, não a vigência de uma norma nem a atualização de cada documento.
- Zero medido é diferente de métrica ausente, falha, parcialidade ou timeout: estes não são zero.
- Repita o que o retorno diz que conta (acórdãos, decisões monocráticas, precedentes); sem isso, não chame o total de «acórdãos». Não some recortes que possam se sobrepor.
- A contagem não prova que o acervo está completo nem que um documento específico pode ser lido. Para saber de um documento, pesquise-o.
- Uma chamada costuma bastar. Faça outra só para recortar uma seção ou completar uma medida.

## Planos e limites

O plano Gratuito tem limite semanal de buscas. Planos: https://iajus.com.br/planos. O plano da conta pode cobrir menos órgãos que o acervo: não apresente a cobertura do acervo como o que a conta alcança. Aviso `codigo` `plan_quota_exhausted`: acabaram as buscas do plano neste período, que não são os créditos do Lex; repita ao usuário a mensagem do servidor e não repita a mesma busca.
