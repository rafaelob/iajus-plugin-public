# Alterações de uma norma federal

São duas provas diferentes, só para norma federal, e nenhuma delas dá a redação de uma data. Para norma estadual ou municipal, diga que a conexão não oferece esse histórico.

| Pergunta | Ferramenta | Campos |
|---|---|---|
| Que normas alteraram esta? | consultar_alteracoes_norma | numero, tipo e ano |
| Que relações e alterações ela tem, por dispositivo? | explorar_relacoes_juridicas, modo grafo_norma | filtros.norma_ref (como LEI_8112_1990), profundidade e page |

```text
consultar_alteracoes_norma  {"numero": "8112", "tipo": "LEI", "ano": 1990}
explorar_relacoes_juridicas {"relacao": {"modo": "grafo_norma", "filtros": {"norma_ref": "LEI_8112_1990"}}}
```

- O grafo vem em páginas: repita com filtros.page igual ao next_page devolvido, até next_page nulo.
- identidade.estado nao_resolvida quer dizer que a norma não foi identificada, não que ela não tem relações.
- Falta de evento não prova vigência, histórico completo nem que a norma nunca mudou.
- is_amending_only=true marca norma que só altera outra: use como amparo a norma alterada e cite a alteradora, com a data, ao explicar a mudança.
- Não apresente redação revogada como amparo vigente. Para citar a redação, leia o texto com ler_documento e use a fonte devolvida.
