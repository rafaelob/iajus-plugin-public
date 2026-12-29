# Espécies do ato: pedir, ler e citar

Cada registro tem uma espécie, e ela muda o que se pede, o que se lê e como se cita. Não chame de acórdão o que não é, nem junte espécies diferentes numa lista sem dizer qual é cada uma.

## Como saber a espécie

- Use `especie` ({codigo, nome, grupo}) quando vier no registro. Sem ela, use `tipo`: acordao_colegiado é acórdão, decisao_monocratica é decisão monocrática, despacho é despacho.
- Sem nenhum dos dois, escreva «espécie não informada». Não a deduza da ementa, da classe, do relator nem do órgão.
- `especies_pesquisadas`, quando vier, diz o que a busca cobriu. Lista vazia quer dizer que a espécie pedida não é servida: não é zero. Sem o campo, a busca por assunto sem filtros.tipo cobriu só acórdãos.

## Decisões (pesquisar_decisoes)

| Espécie | Como pedir | O que é | O que se lê | Como citar |
|---|---|---|---|---|
| Acórdão | não envie filtros.tipo | decisão de um colegiado: turma, câmara, seção ou plenário | ementa, relatório, votos, dispositivo e certidão de julgamento, quando a leitura os listar | tribunal, classe e número, relator, órgão julgador, data do julgamento e publicação |
| Decisão monocrática | filtros.tipo decisao_monocratica | decisão de um só julgador do tribunal | texto corrido, às vezes com relatório e dispositivo; não há votos, placar nem certidão de julgamento | as palavras «decisão monocrática», tribunal, classe e número, relator e data. Nunca um órgão colegiado, nunca «a Turma decidiu» |
| Despacho | filtros.tipo despacho, só se o usuário pedir | ato que move o processo e não decide direito | o que a busca trouxe e o link; ler_documento não o abre | a palavra «despacho», tribunal, número e data; nunca como fundamento |
| Sentença e decisão interlocutória | não são servidas | decisões do juiz de primeiro grau | nada | a palavra «sentença» ou «decisão interlocutória», tribunal, vara ou juízo, número e data; sem relator e sem órgão colegiado |

Sentença e decisão interlocutória existem e a busca não as serve: diga isso ao usuário, com o aviso da resposta, em vez de «não encontrado». Não ofereça um acórdão no lugar sem dizer que é outra espécie.

No modo cnj, envie filtros.tipo só se o schema da conexão o listar, e leia a espécie de cada linha: o mesmo processo pode ter acórdãos e monocráticas. Se faltar uma espécie, procure-a pelo modo textual, com o número em consulta e o tipo em filtros.

## Precedentes e conteúdo editorial

| Grupo | Espécies | Ferramenta | Como citar |
|---|---|---|---|
| Precedente qualificado | súmula vinculante, súmula, tema de repercussão geral, tema repetitivo, IRDR, IAC, IRR, orientação jurisprudencial, precedente normativo, PUIL e as outras que a ferramenta listar | pesquisar_precedentes, com filtros.tipo | espécie, número, tribunal, texto da tese ou do enunciado, estado e, se vier, o caso que a originou |
| Conteúdo editorial | informativo do STF, do STJ e do TST, boletim de jurisprudência do TCU, jurisprudência em teses | pesquisar_informativos; em pesquisar_precedentes, só as que a ferramenta listar | «informativo» ou «boletim», tribunal, número e data, como nota da equipe do tribunal; nunca como decisão nem como tese fixada |

O precedente qualificado é uma tese ou um enunciado fixado pelo tribunal, não o julgamento: a decisão que o originou e as que o aplicam se citam à parte, cada uma com a sua espécie. O estado segue campos-e-trust.md: só status_confirmado verdadeiro diz vigente, cancelado, superado ou revogado.

## Quando pedir cada uma

- Entendimento do tribunal: precedente qualificado e, depois, acórdãos.
- Decisão monocrática: quando o usuário a pedir, quando o processo procurado tiver sido decidido assim, ou quando os acórdãos não responderem; neste caso, diga que passou a procurar monocráticas. Ela mostra como um julgador decidiu, não o que o colegiado entende.
- A espécie não resolve sozinha a força do ato: informe a espécie e a vinculatividade registrada, sem afirmar que uma prevalece sobre a outra.

## Como apresentar

- Separe a resposta por espécie, nesta ordem: precedentes qualificados, acórdãos, decisões monocráticas, conteúdo editorial. Omita o grupo vazio, mas diga quais espécies pesquisou.
- Não some espécies numa contagem única («cinco decisões do STJ») sem dizer quantas são de cada uma.
- Se a citação pronta vier em `citacao`, use-a como veio. O que estiver em `citacao_faltam` não veio: não complete de memória. Sem esses campos, monte a citação pela coluna «Como citar», só com o que o retorno trouxe.
- Numa peça já escrita, a espécie errada é um erro da citação: aponte-a mesmo quando o número estiver certo.
