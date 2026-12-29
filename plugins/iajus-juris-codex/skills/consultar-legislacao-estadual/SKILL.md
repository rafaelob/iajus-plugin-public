---
name: consultar-legislacao-estadual
description: Acha e lê lei, decreto ou outra norma de um estado, do Distrito Federal ou de um município do Brasil, quando a conexão oferece a fonte, e mostra o mapa de fontes por UF. Use quando o usuário nomear o estado ou a cidade, ou trouxer uma norma estadual ou municipal. Para lei federal ou busca por tema, use consultar-legislacao.
allowed-tools: mcp__iajus__pesquisar_normas, mcp__plugin_iajus-juris_iajus__pesquisar_normas, mcp__iajus__localizar_norma_fonte_oficial, mcp__plugin_iajus-juris_iajus__localizar_norma_fonte_oficial, mcp__iajus__ler_documento, mcp__plugin_iajus-juris_iajus__ler_documento, mcp__iajus__consultar_cobertura_legislacao, mcp__plugin_iajus-juris_iajus__consultar_cobertura_legislacao
---

# Consultar legislação estadual e municipal

Se a conexão retornar 401 ou pedir autenticação, oriente a reconexão no host: no ChatGPT, reconectar a IAJUS pelas configurações da conexão; no Codex, executar `codex mcp login iajus` e reiniciar a sessão. Não peça tokens ou senhas no chat. Se uma ferramenta continuar ausente após autenticação, informe a indisponibilidade nesta conexão; não invente alias nem responda o mérito jurídico de memória.

Use só as ferramentas e os campos que a conexão listar: os schemas são fechados. Se a rota não estiver listada, diga que está indisponível e não presuma outro nome.

A norma estadual ou municipal se acha pela identidade: tipo, número, ano e ente. Se faltar um deles, peça-o ao usuário; não o invente. Se a pergunta for de direitos, deveres ou regime sem indicar o ente, pergunte se é a União, um estado ou um município.

## Rotas

- localizar_norma_fonte_oficial identifica a norma: numero, tipo, ano e esfera, mais uf na estadual ou municipio na municipal. A municipal não aceita uf: para «Belo Horizonte, MG», envie só municipio «Belo Horizonte».
- ler_documento, modo texto_norma, lê o texto pela mesma identidade, com esfera e uf ou municipio em filtros. A leitura de estado e município depende de prova temporal da fonte e pode ser recusada.
- pesquisar_normas aceita esfera estadual ou municipal só nos modos numero e nome_ou_apelido. O mesmo número existe em vários entes: confira uf e municipio de cada resultado antes de citar.
- consultar_cobertura_legislacao mostra o mapa cadastrado de fontes, por esfera e uf. O mapa não prova que a fonte responda agora, quantos documentos há nem que a UF esteja completa.

A busca por tema na fonte oficial, consultar_alteracoes_norma e enumerar_normas_federais são só federais.

```json
{"numero": "10177", "esfera": "estadual", "uf": "SP", "tipo": "LEI", "ano": 1998}
{"leitura": {"modo": "texto_norma", "numero": "10177", "filtros": {"tipo": "LEI", "ano": 1998, "esfera": "estadual", "uf": "SP"}}}
```

## Responder

- Descreva texto, vigência e link só como a chamada devolveu. O ano de publicação não diz se a norma vige.
- Ao comparar normas de entes diferentes, examine a matéria, o território e a competência, inclusive as regras gerais. A esfera, sozinha, não decide qual prevalece; se a solução não tiver apoio, exponha a dúvida.
- Com busca_status parcial, use o que veio e diga o que faltou; continue só com o page_info.next_cursor ou o next_offset devolvido. Com incompleta, erro, indisponibilidade ou timeout, repita uma vez e, se persistir, diga que a consulta falhou. Com rate_limited, espere o retry_after_ms e repita a mesma chamada uma vez.
- Em nenhum desses casos diga que a norma não existe. Resposta vazia sem prova de consulta também não autoriza dizer que a UF está fora da cobertura.

## Planos e limites

O plano Gratuito tem limite semanal de buscas; a pesquisa Lex usa os créditos do Lex da conta. Planos: https://iajus.com.br/planos. Aviso `codigo` `plan_quota_exhausted`: acabaram as buscas do plano neste período, que não são os créditos do Lex. Aviso `codigo` `plan_legislation_not_included`: a legislação está fora do plano da conta e não foi pesquisada. Nos dois casos, repita ao usuário a mensagem do servidor, não repita a mesma busca e não diga que a norma não existe.
