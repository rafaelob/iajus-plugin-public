# IAJUS Direito Brasileiro

Pesquise decisões, precedentes, informativos e legislação do Brasil, cada ato pela sua espécie, e confira citações com referências às fontes disponíveis.

Plugin nativo do Google Antigravity, versão 3.1.3. Ele conecta ao servidor MCP remoto IAJUS do Brasil, em https://mcp.iajus.com.br/mcp, e exige uma conta IAJUS. Os resultados trazem a fonte, a data e o link oficial quando disponíveis.

## O que vem no pacote

- O servidor MCP `iajus` (Streamable HTTP), que o Antigravity identifica como `iajus-juris_iajus`.
- As skills de pesquisa jurídica, que também podem ser chamadas por `/<nome>`:

  - `consultar-legislacao-estadual`: Acha e lê lei, decreto ou outra norma de um estado, do Distrito Federal ou de um município do Brasil, quando a conexão oferece a fonte, e mostra o mapa de fontes por UF. Use quando o usuário nomear o estado ou a cidade, ou trouxer uma norma estadual ou municipal. Para lei federal ou busca por tema, use consultar-legislacao.
  - `consultar-legislacao`: Acha e lê lei federal, artigo ou dispositivo do Brasil, mostra as alterações registradas e quem cita a norma, e acompanha projeto de lei na Câmara dos Deputados. Use para «o que diz o art. X», «qual lei trata de Y», vigência ou tramitação. Para lei de um estado, do Distrito Federal ou de um município, use consultar-legislacao-estadual.
  - `corpus-status`: Diz o que há no acervo IAJUS (tribunais, famílias, quantidades, meses e fontes de legislação), sempre com a data da medição. Use para «vocês têm decisões do tribunal X?», «até quando vai o acervo?» ou «quantas súmulas há?». Não acha nem lê documentos.
  - `pesquisa-juridica-lex`: Pede ao Lex uma pesquisa jurídica completa, comum ou profunda. O Lex planeja, busca, lê, confere as fontes e redige a resposta, com os créditos do Lex da conta. Use quando o usuário pedir pesquisa completa, parecer ou comparação, citar o Lex, aceitar a oferta da pesquisa Lex ou quiser retomar uma conversa Lex anterior. Para achar uma decisão, ler uma norma ou conferir uma citação, use as skills de busca direta.
  - `pesquisar-jurisprudencia`: Acha e lê decisões, precedentes qualificados, informativos (STF, STJ, TST e TCU) e doutrina de acesso aberto do Brasil, e mostra quem cita quem. Use para tema, tribunal, relator, número de processo, súmula, tese ou frase exata em acórdão ou decisão monocrática. Para texto de lei, use consultar-legislacao; para conferir as citações de um texto pronto, verificar-citacoes.
  - `verificar-citacoes`: Confere, uma a uma, as citações de um texto pronto (decisões, súmulas, temas, leis e artigos) e dá um veredito com a fonte. Aponta número, espécie, tribunal, data, trecho ou estado errado. Use para «confira as citações desta peça», «esse julgado existe?» ou «a súmula ainda vale?». Para pesquisar um tema do zero, use pesquisar-jurisprudencia.

As skills usam somente as ferramentas que a conexão listar para a sua conta. Uma ferramenta ausente é informada como indisponível, nunca substituída por outra.

## Instalação

Valide e instale a pasta do plugin com o CLI do Antigravity:

```bash
agy plugin validate --strict ./iajus-juris-antigravity
agy plugin install ./iajus-juris-antigravity
agy plugin list --json
```

Para remover, use `agy plugin uninstall iajus-juris`. Para trocar de versão numa instalação feita a partir de uma pasta ou de um repositório, desinstale o plugin e instale a pasta da nova versão.

## Login

O plugin não traz credenciais. Quando o servidor conecta pela primeira vez, o Antigravity descobre o login IAJUS (OAuth 2.1) e o abre no navegador: entre com a sua conta IAJUS. Se a sessão expirar ou a conexão pedir autenticação de novo, abra Agent settings, aba Customizations, e use Authenticate ao lado do servidor IAJUS deste plugin. Nunca cole tokens, senhas ou chaves no chat nem nos arquivos do plugin.

## Limites

- Zero resultados, ou o fim da janela de uma busca, não provam que a decisão ou a norma não existe.
- A cobertura do acervo é a que as ferramentas de cobertura declaram, com a data da medição.
- O plano Gratuito tem limite semanal de buscas; a pesquisa Lex usa os créditos do Lex da conta, os mesmos em todos os hosts ligados a ela. Cobertura e limites atuais em https://iajus.com.br/planos.
- Uma busca que não terminou ou tem mais resultados é dita como parcial e continua pela mesma busca; não prova que algo não existe.
- O plugin não protocola, não assina e não altera processos, e não pesquisa pessoas por dados privados.

## Suporte e políticas

- [Site](https://iajus.com.br)
- [Suporte](https://iajus.com.br/contato)
- [Política de privacidade](https://iajus.com.br/privacidade)
- [Termos de uso](https://iajus.com.br/termos)

Os arquivos deste pacote seguem a licença Apache-2.0 (veja LICENSE e NOTICE). O servidor MCP IAJUS, suas APIs e o acervo jurídico não são licenciados por este pacote; o acesso segue os planos, a autenticação, os limites e os termos da IAJUS.
