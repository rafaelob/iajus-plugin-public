# Buscar por número

A tabela diz a ferramenta e como passar cada forma de número. Depois dela vêm as formas que a busca não lê e a regra do CNJ incompleto.

<!-- registro_identificadores:inicio -->
<!-- registro de identificadores, versão 6: gerado por scripts/ops/render_skill_identificadores.py --write; não editar à mão -->

| Forma citada | Tribunais | Ferramenta | Como passar | Exemplos |
|---|---|---|---|---|
| número único CNJ (NNNNNNN-DD.AAAA.J.TR.OOOO) | todos | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` com os 20 dígitos, com ou sem máscara. | «0000077-51.2012.4.05.8103», «00000775120124058103» |
| classe + número de registro (citação de STF, STJ e TSE) | STF, STJ, TSE | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` como o advogado cita, com a sigla da classe antes do número. A UF final é opcional. Incidentes vêm na frente (TutPrv, AgInt, AgRgRD, AgRg, EDcl, EDv, AgRE, AgR, EAg, RCDESP, RCD, PetExe, Pet, QO, ED, ProAfR, PExt, PDist, PSusOr, ParExe, ImpExe, RtPaut, IUJur, IAC, EInf, EXC, DESIS, Acordo, OF, Embargos de decl, Emb. de decl, Emb de decl, Embargos, Emb., Emb, seguidos de nos, nas, no, na ou em) ou atrás do número (EDv, AgR, ED, MC, RG, QO, Ref). A rota alcança só STF, STJ e TSE. | «RE 1.003.433», «HC 111.840» |
| número de registro sem classe | STF, STJ, TSE | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` só com os dígitos, com o filtro `filtros.tribunal` obrigatório. Sem ele o mesmo número pode existir no STF, no STJ e no TSE. | «126292», «1.003.433» |
| Acórdão N/AAAA do TCU | TCU | `pesquisar_decisoes` com `busca.modo` = `hibrida` | Na `consulta`, «Acórdão N/AAAA». A forma nua «N/AAAA» só vale com `filtros.tribunal` = `TCU` e nenhum outro tribunal. | «Acórdão 2622/2015», «Acórdão 1234/2019» |
| número do PROCESSO do CARF (NUP, NNNNN.NNNNNN/AAAA-DD) | CARF | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` inteiro, como o usuário o escreveu, com ou sem a máscara, e o filtro `filtros.tribunal` = `CARF` obrigatório (ou o órgão do caso: a máscara é a do processo federal em geral). Nunca converta para CNJ. Sem órgão pedido nem nomeado na frase, a busca procura nos órgãos cuja numeração admite a forma e cada registro vem com o seu órgão; com `numero_ambiguo` em `busca_motivos`, o número existe em mais de um órgão: apresente cada um com o seu órgão e pergunte só o órgão. O número completo tem 17 dígitos, ou 15 na forma antiga de ano com dois dígitos (NNNNN.NNNNNN/AA-DD); sem o par verificador ou sem um bloco é PARCIAL: tente uma vez e, se voltar vazio, diga qual número não casou e peça o número completo; nunca diga que o processo não existe. Só é o processo pedido o hit cujo `numero_processo` tem os mesmos dígitos; outro processo ou acórdão é «semelhante», e o documento que só cita o número é «documento que cita este número», nunca o pedido. | «10880.123456/2010-11», «10880123456201011» |
| número do ACÓRDÃO do CARF (NNNN-NNN.NNN) | CARF | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` do acórdão como o usuário o escreveu, com ou sem a máscara, e o filtro `filtros.tribunal` = `CARF` obrigatório: a busca o compara com o `numero_acordao`, nunca com o número do processo; numa máscara rara de 8 ou 9 dígitos («9202-09.123»), só com esse filtro, compara com os dois. Nunca converta para CNJ. Só é o acórdão pedido o hit cujo `numero_acordao` tem os mesmos dígitos; outro é «semelhante» e assim se apresenta. Sem hit igual, diga que o acórdão não foi localizado e peça o número do processo (NUP) ou o tema e o ano. | «9202-009.123», «1201-001.234» |
| «Acórdão [nº] N[/AAAA]», o número do próprio acórdão do tribunal pedido | o tribunal pedido | `pesquisar_decisoes` com `busca.modo` = `cnj` | `numero` como citado (`filtros.tribunal` se nomeado); `identificador_nao_indexado` não é falha: diga-o e peça o número do processo. | «Acórdão 898600», «Acórdão nº 898.600» |

Formas que a busca não lê como estão:

- máscara CNJ truncada («0001234-56.2020»): não há chave indexada para um CNJ parcial; recusa e pede os 20 dígitos. Siga a regra do CNJ incompleto, logo depois deste bloco.
- «no.» como abreviação de número («REsp no. 1.604.048»): A busca já corrige esta forma; chame com o texto como o usuário escreveu.
- número seguido de palavras («REsp 1.604.048 dano moral»): texto depois da citação não é citação; a gramática é ancorada. Busque só a citação; o assunto vai numa busca à parte.
- classe + número fora de STF, STJ e TSE («AC 2001.34.00.012345-0/DF»): a sigla não está na lista de classes. Peça ao usuário o CNJ de 20 dígitos.
- número com UF e sem classe («1.604.048/RS»): A busca já corrige esta forma; chame com o texto como o usuário escreveu.
- ano com dois dígitos sem o tribunal («acórdão 2622/15»): sem o TCU no filtro ou no texto, «N/AA» é também a citação de tribunais de contas que escrevem o ano com dois dígitos, e o tribunal não é escolhido. Pergunte ao usuário o tribunal e busque com o filtro dele.
- número do acórdão do TCU na grafia AC-NNNN-SS/AA-C («AC-1234-12/20-1»): a grafia própria do TCU com a sessão no meio e o colegiado em código não foi confirmada em fonte lida (UNVERIFIED); nenhum campo dela é lido. Peça ao usuário o número do acórdão como «Acórdão N/AAAA».
- número do processo dentro de uma frase («processo 10880.123456/2010-11 do CARF»): A busca já corrige esta forma; chame com o texto como o usuário escreveu.
- número do acórdão dentro de uma frase ou com traço tipográfico («acórdão 9101-006.123»): A busca já corrige esta forma, também com travessão no lugar do hífen; chame com o texto como o usuário escreveu.
- número do acórdão do CARF com a sigla do colegiado («CSRF/01-05.123»): o redutor da busca não lê letras, e a grafia guardada no acervo para a máscara antiga CSRF/TT-NN.NNN não foi medida (UNVERIFIED). Busque o número como está escrito; se a busca o recusar ou nada achar, peça o número do processo (NUP) ou o tema e o ano.

Nunca monte nem invente a parte que falta: o que só o usuário sabe, peça a ele.
<!-- registro_identificadores:fim -->

## CNJ incompleto ou de origem desconhecida

Um número como «0600201-63.2024» é recusado. Não monte os 20 dígitos nem invente a origem (nunca «6.00.0000»). Omita numero e envie em filtros sequencial (600201) e ano (2024, o do ajuizamento; o sequencial sozinho é recusado) e, se souber, segmento (o dígito J do CNJ), tribunal_cnj e origem:

```json
{"busca": {"modo": "cnj", "filtros": {"sequencial": 600201, "ano": 2024}}}
```

Entre os resultados, escolha o que tiver classe e tese compatíveis com o que o usuário descreveu; se mais de um servir, mostre-os e pergunte.

## Conferir o que voltou

- O mesmo número pode existir em mais de um tribunal: mostre cada um com o seu ou pergunte.
- Linha que só cita o número no texto (signals.numero_citado, ou aviso equivalente) não é a decisão pedida.
- Leia a espécie de cada linha: o mesmo processo pode ter acórdãos e decisões monocráticas. Ordene por data com ordenar_por data, ano ou recente.
