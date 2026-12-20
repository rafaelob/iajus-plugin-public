---
name: consultar-legislacao-estadual
description: Consulta normas estaduais e municipais brasileiras quando a conexão IAJUS oferece a rota e os filtros territoriais correspondentes. Não presume disponibilidade ao vivo por UF ou município.
allowed-tools: mcp__iajus__pesquisar_normas, mcp__plugin_iajus-juris_iajus__pesquisar_normas, mcp__iajus__localizar_norma_fonte_oficial, mcp__plugin_iajus-juris_iajus__localizar_norma_fonte_oficial, mcp__iajus__ler_documento, mcp__plugin_iajus-juris_iajus__ler_documento, mcp__iajus__consultar_cobertura_legislacao, mcp__plugin_iajus-juris_iajus__consultar_cobertura_legislacao
---

# Consultar legislação estadual e municipal

Se a conexão retornar 401 ou pedir autenticação, oriente a reconexão no host: no ChatGPT, reconectar a IAJUS pelas configurações da conexão; no Codex, executar `codex mcp login iajus` e reiniciar a sessão. Não peça tokens ou senhas no chat. Se uma ferramenta continuar ausente após autenticação, informe a indisponibilidade nesta conexão; não invente alias nem responda o mérito jurídico de memória.

Use somente ferramentas e filtros que a conexão realmente listar. Um mapa cadastral não comprova que a fonte responda agora nem quantos documentos estão servidos.

Em pergunta de direitos, deveres ou regime sem indicação do ente, pergunte se é a União, um estado ou um município antes de buscar norma estadual ou municipal; a norma federal canônica está em consultar-legislacao.

Ao comparar normas federais, estaduais e municipais, examine a matéria, o território e a competência pertinente, inclusive as regras gerais e locais aplicáveis. Não presuma prevalência apenas pela esfera nem confunda o regime de um ente com o de outro. Se a competência ou a solução de uma colisão não tiver suporte suficiente, exponha a dúvida.

Não imponha piso temporal para legislação estadual ou municipal. Use ano apenas como identidade ou recorte solicitado; determine vigência pela fonte consultada, nunca pelo ano de publicação.

Rotas, quando listadas:

- localizar_norma_fonte_oficial identifica uma norma estadual ou municipal pela identidade exata: numero, esfera, tipo e ano, mais uf (estadual) ou municipio (municipal), todos obrigatórios nessas esferas. A busca por tema (consulta) é só federal; consultar_alteracoes_norma e enumerar_normas_federais também são só federais.
- ler_documento com leitura.modo texto_norma lê o texto pela identidade: numero e filtros tipo e ano, mais esfera estadual com uf ou esfera municipal com municipio. Estado e município exigem prova temporal do executor.
- pesquisar_normas aceita esfera estadual ou municipal apenas nos modos nome_ou_apelido e numero.

Exemplos:

```json
{"numero": "10177", "esfera": "estadual", "uf": "SP", "tipo": "LEI", "ano": 1998}
{"leitura": {"modo": "texto_norma", "numero": "10177", "filtros": {"tipo": "LEI", "ano": 1998, "esfera": "estadual", "uf": "SP"}}}
```

Aplique UF, município, tipo, número e ano somente nos ramos que o schema aceitar. Se faltar um dado exigido pelo schema, peça-o ao usuário em vez de inventar a identidade.

consultar_cobertura_legislacao mostra o mapa cadastrado de fontes por esfera e UF (esfera e uf opcionais; federal não aceita uf). Isso não prova que uma consulta pontual funcione, que haja documentos servidos ou que a cobertura seja completa. Só descreva disponibilidade, texto, vigência e link oficial que o resultado de uma chamada real confirmar.

Trate erro, indisponibilidade, timeout, parcialidade e zero medido conforme os indicadores devolvidos. Um mapa de adaptadores ou uma resposta vazia sem evidência de consulta não autoriza afirmar que a UF não é coberta.

## Planos e limites

O acesso segue o plano da conta IAJUS; planos e valores: https://iajus.com.br/planos. Se uma ferramenta retornar o aviso `codigo` `plan_quota_exhausted`, acabaram os créditos de busca do plano da conta, que não são os créditos do Lex: repita ao usuário a mensagem do servidor, ofereça o link dos planos e não repita a mesma busca.
