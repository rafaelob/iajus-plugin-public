# Changelog - IAJUS (plugin Claude Code público)

Versões relevantes do plugin público `iajus-juris`. Formato baseado em
[Keep a Changelog](https://keepachangelog.com/); versionamento
[SemVer](https://semver.org/). O motor de busca e o corpus vivem no MCP remoto
IAJUS - o plugin é o cliente fino.

## [3.1.3] - 2026-12-28

### Alterado

- Despacho deixa de aparecer como espécie que se pode pedir: a busca ainda não serve despacho, sentença nem decisão interlocutória, e o assistente diz isso ao usuário em vez de «não encontrado».
- Privacidade: o README e a skill de legislação usam as palavras da política de privacidade. O texto da consulta passa por modelos de inteligência artificial e por provedores contratados pela IAJUS, em uma cadeia de confiança, e a política diz quem são. Nenhuma ferramenta, rota ou schema muda neste pacote.

## [3.1.2] - 2026-12-28

### Adicionado

- Informativos do TST e boletins de jurisprudência do TCU, além dos informativos do STF e do STJ.
- Leitura por seção: peça só o voto, a ementa ou o dispositivo, ou todas as vezes em que uma frase aparece na decisão.
- Quem cita um acórdão, uma norma ou um artigo, com o sentido da citação e o tipo da relação.
- Doutrina de acesso aberto: como achar e ler a obra.
- Pesquisa Lex: retomada de uma conversa anterior e conferência das fontes de uma pesquisa já feita.

### Alterado

- As seis skills foram reescritas e ficaram mais curtas. Cada uma atende a um tipo de pedido, e o detalhe está em referências próprias: números de processo, filtros de cada modo e leitura da decisão.
- Os oito subagentes têm uma tarefa cada um e dizem o que pedem e o que entregam, com as espécies de ato separadas.
- A descrição do plugin nomeia as espécies de ato que ele pesquisa.

### Removido

- A referência `ontologia-ojbu.md`, cujo texto passou para `vocabulario.md`. Nenhuma ferramenta, rota ou schema muda neste pacote.

## [3.0.70] - 2026-12-28

### Adicionado

- Guia das espécies do ato: como pedir, ler e citar acórdão, decisão monocrática, despacho, sentença, precedente qualificado e conteúdo editorial.
- Conferência de citações: veredito DIVERGENTE para a citação que existe, mas não é o que o texto diz. Uma decisão monocrática citada como acórdão aparece como erro, com a citação corrigida.

### Alterado

- As respostas separam as decisões por espécie e dizem quais espécies foram pesquisadas. Decisão monocrática não recebe mais órgão colegiado na citação.
- Os oito especialistas recebem e devolvem o material separado por espécie, e a linha do tempo de um processo diz a espécie de cada ato.
- O assistente avisa que sentença e decisão interlocutória ainda não são servidas, em vez de dizer que nada foi encontrado. Nenhuma ferramenta, rota ou schema muda neste pacote.

## [3.0.69] - 2026-12-25

### Alterado

- O número antigo de acórdão da Câmara Superior de Recursos Fiscais, como «CSRF/01-05.123», é buscado como o usuário o escreveu. O assistente só pede outro número quando a busca não o encontra. Nenhuma ferramenta, rota ou schema muda.

## [3.0.68] - 2026-12-23

### Alterado

- A pesquisa de jurisprudência começa pelo caminho mais curto: número, frase exata, assunto ou precedente qualificado, depois a leitura da decisão e a resposta.
- Cada decisão citada traz tribunal, classe e número, órgão julgador, relator, data e link, quando vierem no retorno; entre aspas, só o texto lido na conversa.
- As orientações da pesquisa Lex sobre créditos e histórico ficaram mais curtas. Nenhuma ferramenta, rota ou schema muda.

## [3.0.67] - 2026-12-23

### Alterado

- A descrição do plugin nos catálogos foi encurtada para caber em menos de 500 caracteres e não ser cortada na listagem. O que ela informa continua igual, e nenhuma ferramenta, rota ou schema muda.

## [3.0.66] - 2026-12-23

### Alterado

- README: o texto da busca pode ir a um provedor externo (OpenAI ou Google), só para gerar o vetor de busca, tanto na busca híbrida quanto na semântica. Antes, o README citava apenas a semântica.
- README: o acervo é descrito pelas famílias de tribunais, sem estimativa de volume; a medida atual vem de `consultar_cobertura_acervo`. Nenhuma ferramenta, rota ou schema muda.

## [3.0.65] - 2026-12-23

### Corrigido

- Decisões monocráticas e despachos de um processo: o assistente passa a pedi-los pela busca textual com o número do processo. Antes, o pedido usava um modo de busca que não aceita esse filtro e era recusado.
- README: a orientação para quando os créditos do Lex acabam ficou clara.

## [3.0.64] - 2026-12-23

### Adicionado

- Acompanhe um projeto de lei na Câmara dos Deputados: pergunte pelo tipo, número e ano (por exemplo, PL 2338/2023) e o assistente lê na hora, nos Dados Abertos da Câmara, a ementa, a situação e os últimos andamentos. O Senado e as assembleias não entram nessa consulta, e o assistente avisa isso.

### Alterado

- Quando uma parte da busca não termina, o assistente mostra o que já veio, diz o que faltou e continua do ponto certo, em vez de recomeçar ou tratar a resposta como completa.
- Cada busca começa pela pergunta certa: a frase exata ou a mesma ideia; só decisões de colegiado ou também decisões de um só relator; um tribunal ou todos. O ano no número do processo não é mais confundido com o ano do julgamento.
- A conferência de citações abre o texto antes de transcrever e diz se o trecho é da ementa, de um excerto ou da decisão. Texto antigo de lei só é dado como tal com dispositivo, fonte e data.
- A pesquisa Lex que ainda está em andamento é acompanhada até terminar, sem abrir uma segunda pesquisa e sem gastar créditos de novo.
- As recusas ficaram claras: limite do plano, tribunal ou legislação fora do plano, falta de acesso e pedido incompleto são avisos diferentes, e o assistente repete a mensagem do servidor.
- Os guias saíram do caminho principal da skill de jurisprudência para arquivos de apoio (vocabulário; painel e síntese), o que a deixa mais curta. Nenhuma ferramenta, rota ou schema muda no pacote.

## [3.0.63] - 2026-12-16

### Alterado

- `pesquisa-juridica-lex`: a descrição e a seção «Quando usar» dizem quando usar a pesquisa Lex, que usa os créditos do Lex, e quando usar as buscas diretas, que não os usam; `pesquisar-jurisprudencia` e `consultar-legislacao` dizem o mesmo em uma linha. A pesquisa comum que responde `em_execucao` é acompanhada com `consultar_tarefa_lex` e o `consulta_id` do aviso, sem nova pergunta nem chave nova; `cancelar_tarefa_lex` vale só para a profunda. O agente `pesquisador-juris` e o README seguem a mesma regra.
- As skills de busca direta leem a recusa do plano como aviso com `codigo` (`plan_quota_exhausted`, `plan_court_not_included`, `plan_legislation_not_included`): créditos de busca do plano, não os créditos do Lex; repetem a mensagem do servidor e não repetem a mesma busca.
- O que muda é a resposta do servidor: os desfechos previstos (créditos esgotados, fonte fora do plano, pesquisa ainda em execução) chegam como aviso tipado, com `codigo` e `isError` falso, em vez de erro. Nenhuma ferramenta ou rota muda.

## [3.0.45] - 2026-11-26

### Alterado

- `pesquisar-jurisprudencia`: a tabela de identificadores do CARF passa a mandar o número do processo (NUP) e o número do acórdão como o usuário os escreveu, com ou sem a máscara, sem converter para CNJ. Quando o mesmo número existe em mais de um órgão, a skill apresenta cada um com o seu órgão e pergunta só qual é; o documento que apenas cita o número se apresenta como «documento que cita este número», nunca como o pedido. Duas formas que a busca já corrige (número dentro de uma frase e traço tipográfico) e uma que ela não lê (sigla do colegiado, «CSRF/01-05.123») entram na lista de formas. Nenhuma ferramenta, rota ou schema muda.

## [3.0.44] - 2026-11-24

### Documentação

- README, seção sobre créditos de pesquisa: a seção foi organizada, com a remoção de uma nota interna que não interessava a quem usa o plugin, e a entrada da versão 3.0.43 foi acrescentada a este changelog. Nenhuma ferramenta, rota ou schema muda.

## [3.0.43] - 2026-11-18

### Alterado

- README, seção «Pesquisa Lex»: a nova subseção «Regra comercial e resposta do servidor» distingue os créditos da pesquisa Lex do saldo de consultas das buscas diretas ao acervo. Ela substitui o parágrafo sobre limites semanais compartilhados e horários de renovação. Depois de uma recusa por limite, o assistente pode oferecer buscas diretas ao acervo, sujeitas ao saldo de consultas e aos direitos do plano, sem apresentá-las como gratuitas ou ilimitadas. Nenhuma ferramenta, rota ou schema muda.

## [3.0.42] - 2026-11-18

### Alterado

- Copy: plano da conta; marca no feminino; limite do Gratuito. A pesquisa Lex passa a seguir os limites semanais do plano da conta, a marca aparece no feminino («a IAJUS») e o Gratuito declara um limite semanal de consultas e créditos, sem números nem lista de órgãos no plugin (a cobertura e os limites atuais de cada plano ficam na página de planos). Nenhuma ferramenta, rota ou schema muda.

## [3.0.38] - 2026-11-18

### Alterado

- `pesquisar-jurisprudencia`: a tabela de identificadores passa a nomear o modo de busca servido em vez de um nome de ferramenta que o servidor não expõe. Nenhuma ferramenta, rota ou schema muda.

## [3.0.37] - 2026-11-17

### Alterado

- As skills ganham a seção «Planos e limites»: o acesso segue o plano da conta IAJUS (Gratuito, Essencial, Pro, Max, Equipe e Empresarial, com link para os planos); o Gratuito cobre apenas os tribunais superiores (STF, STJ, TST, TSE e STM) e os TRFs e não inclui o IAJUS Studio nem a pesquisa profunda.
- `plan_quota_exhausted`: a skill explica que o limite semanal do plano foi atingido, informa a renovação só quando o retorno a traz e não repete a chamada. `plan_court_not_included` ou um `notice` com órgãos excluídos: a skill diz quais órgãos o Gratuito cobre e nunca apresenta a busca como cobertura dos demais.
- Os textos que valem para qualquer assistente deixam de nomear o ChatGPT (limite compartilhado entre os assistentes conectados à conta e histórico Lex).

### Documentação

- O README traz a seção «Planos e limites». Nenhuma ferramenta, rota ou schema muda.

## [3.0.36] - 2026-11-15

### Alterado

- A skill `pesquisa-juridica-lex` lê `limites` na forma que o servidor passa a devolver: o estado de cada janela (`ok` ou `esgotado`) e as datas de renovação, sem números de limite nem de uso. Depois de cada pesquisa ela diz se a pesquisa segue disponível e quando renova; depois de uma recusa por limite, diz quando renova.

## [3.0.34] - 2026-11-10

### Alterado

- A skill `pesquisa-juridica-lex` passa a dizer como o servidor trata a conversa: reutilizar o `conversa_id` nas perguntas seguintes da mesma conversa, sem pedi-lo nem mostrá-lo ao usuário; omiti-lo só para um assunto novo; a conversa pode ser continuada por 7 dias da criação, sem renovação. A skill também ensina o argumento `evidencias` de `abrir_painel_iajus`, que exige o `consulta_id` e devolve as fontes da pesquisa conferidas no acervo atual. Os limites de uso seguem como o servidor os informa.
- Os agentes `pesquisador-juris` e `memorialista-juris` orientam continuar ou reler uma conversa Lex anterior (`listar_conversas_lex` e `consultar_conversa_lex`) em vez de repetir uma pesquisa que consome o limite da conta.
- A skill `pesquisar-jurisprudencia` lista, na tabela de filtros, os filtros do Brasil (`classe_cnj`, `uf_origem`, `assunto_cnj`, `tema_tipo`, `tema_numero`, `is_repercussao_geral`) e os da modalidade ontologia (`tribunal`, `ano_min`, `ano_max`, `relator`, `escopo_rotulo`, `somente_principal`), com o tipo e as modalidades que os aceitam.

### Documentação

- O README traz o aviso de que as respostas são apoio à pesquisa e não aconselhamento jurídico, exemplos de pedidos, solução de problemas (login, limite de uso e zero resultados), a declaração do que o plugin envia e o endereço de suporte do manifesto.
- Nenhuma ferramenta, rota ou schema muda.

## [3.0.33] - 2026-11-03

### Documentação

- O histórico registra as mudanças nas skills e nos agentes das versões 3.0.30 a 3.0.32.

## [3.0.32] - 2026-11-03

### Corrigido

- A skill de pesquisa Lex pede intenção explícita antes de cancelar uma tarefa e respeita a decisão de confirmação do cliente. Para acompanhar a pesquisa, consulta a tarefa existente.

## [3.0.31] - 2026-11-03

### Corrigido

- O agente de legislação só informa que uma norma não foi localizada quando a busca exata termina sem resultados no recorte indicado. O agente de memoriais considera competência, vigência e aplicabilidade da norma e a força do precedente no caso concreto.

## [3.0.30] - 2026-11-03

### Alterado

- As skills de legislação, jurisprudência e citações orientam como combinar consultas e verificar as fontes, a vigência e a aplicabilidade antes de fundamentar uma resposta.

## [3.0.29] - 2026-11-02

### Documentação

- O histórico passa a registrar as alterações de schema, cancelamento e saldo das versões 3.0.26 e 3.0.27. Nenhuma ferramenta, rota, skill ou regra de consumo muda nesta versão.

## [3.0.27] - 2026-11-02

### Corrigido

- A skill `pesquisa-juridica-lex` distingue o pedido de cancelamento da confirmação: só informa que a pesquisa profunda foi cancelada quando o servidor retorna o estado terminal `cancelada`. Depois, consulta o saldo em `limites` quando o servidor o disponibiliza e, se não vier, informa que o saldo não foi informado. A skill não orienta iniciar outra pesquisa para verificar o saldo nem prometer devolução da unidade ou prazo para ela. Uma pesquisa já concluída preserva o resultado e o consumo.

## [3.0.26] - 2026-11-01

### Corrigido

- O README orienta usar os argumentos do schema anunciado por cada ferramenta: algumas recebem objetos como `busca` ou `leitura`, outras recebem campos diretos; `modo` só deve ser enviado quando estiver previsto.
- A skill `pesquisa-juridica-lex` revisa a orientação de cancelamento de pesquisa profunda para distinguir o pedido do estado terminal. O tratamento do saldo é corrigido novamente na versão 3.0.27.

## [3.0.24] - 2026-10-30

### Alterado

- A skill `pesquisa-juridica-lex` passa a orientar a retomada da pesquisa Lex comum que fica pendente. A chamada aguarda o resultado por até cerca de 50 segundos. Se o serviço devolver o erro repetível `em_execucao`, a skill manda informar que o resultado está pendente (isso não é falha nem ausência de resultados) e, após cerca de um minuto, repetir `pesquisa_juridica_lex` com a mesma `chave_idempotencia` e os mesmos argumentos, no máximo cinco chamadas por rodada: a inicial e até quatro repetições. Cada repetição preserva a mesma admissão, sem iniciar outra pesquisa nem consumir nova unidade de uso. O teto limita o acompanhamento na conversa e não cancela a pesquisa: ao atingi-lo, a skill manda informar que ela segue em andamento e que o usuário pode pedir a retomada mais tarde, com a mesma chave e os mesmos argumentos.
- Timeout de transporte ou perda de resposta deixam o resultado desconhecido, não uma falha: a skill manda repetir a chamada idempotente, dentro do mesmo teto de cinco chamadas, e não responder o mérito nem iniciar outra pesquisa enquanto o resultado estiver pendente ou desconhecido. Falha só é informada quando o serviço a confirma como terminal.
- Nenhuma ferramenta, rota ou schema muda.

## [3.0.23] - 2026-10-28

### Documentação

- O README e o NOTICE do pacote declaram que a licença Apache-2.0 cobre apenas os arquivos do pacote. O servidor MCP IAJUS, suas APIs, as fontes e o corpus jurídico por trás dele são proprietários da Celeris Juris Tecnologia e Inteligência Jurídica LTDA, e o acesso segue os planos, a autenticação, os limites e os termos IAJUS. A licença do pacote não muda.

## [3.0.22] - 2026-10-28

### Documentação

- Este histórico passa a registrar as versões 3.0.20 e 3.0.21.

## [3.0.21] - 2026-10-28

### Documentação

- O README descreve o catálogo servido: dezessete ferramentas de corpus, seis da pesquisa Lex e duas do painel, 25 no total. A tabela de ferramentas passa a listar `listar_conversas_lex` e `consultar_conversa_lex`, que recuperam o histórico das conversas Lex da conta para retomá-las.

## [3.0.20] - 2026-10-26

### Alterado

- `apresentar_sintese` transmite o texto da análise ao serviço remoto IAJUS. A skill `pesquisar-jurisprudencia`, o agente `pesquisador-juris` e o README passam a exigir autorização explícita do usuário para esse envio: sem ela, a análise é entregue só no chat.

## [3.0.19] - 2026-10-14

### Alterado (incompatível)

- O catálogo BR do MCP deixa de servir `consultar_acervo`, `consultar_vocabulario_juridico` e `consultar_fonte_oficial`, que faziam várias operações numa só ferramenta. A cobertura passa a `consultar_cobertura_acervo` (seção, família e limite) e `consultar_cobertura_legislacao` (esfera e UF); vocabulário e fonte oficial ficam nas ferramentas por operação já servidas (`consultar_ontologia_ojbu`, `consultar_regras_classificacao`, `consultar_tipo_documental`, `consultar_orgaos_julgadores`, `localizar_norma_fonte_oficial`, `consultar_alteracoes_norma`, `enumerar_normas_federais`). Skills, agentes e README ensinam só esses nomes e deixam de usar a ferramenta agregada como alternativa. A conexão e a rota não mudam; o MCP de Portugal mantém `consultar_acervo`.

## [3.0.14] - 2026-10-13

### Alterado

- As skills ensinam as 7 ferramentas por operação de vocabulário e de fonte oficial: quando escolher cada uma, como tratar entrada recusada, resultado vazio e fonte indisponível ou parcial. Essas ferramentas vêm do catálogo BR do MCP, que as lista quando as serve; sem elas na lista, as skills usam `consultar_vocabulario_juridico` e `consultar_fonte_oficial`. O pacote do plugin não traz ferramenta nova e a conexão e a rota não mudam.

## [3.0.1] - 2026-10-08

### Alterado

- A skill de pesquisa de jurisprudência deixa de mandar reescrever «no.» em «REsp no. 1.604.048» e de pedir a classe quando o número vem só com UF («1.604.048/RS»): a busca por número já corrige essas duas formas, então a skill manda chamar com o texto como o usuário escreveu.
- O README deixa de listar, na permissão de exemplo, a ferramenta que apaga conversas, que o catálogo servido não tem mais: só `cancelar_tarefa_lex` fica em `ask`.
- Nenhuma ferramenta, rota ou schema muda.

## [3.0.0] - 2026-10-07

### Alterado (incompatível)

- Skills e agentes passam a usar o catálogo novo do MCP, servido na mesma URL `https://mcp.iajus.com.br/mcp`: `pesquisar_decisoes`, `pesquisar_precedentes`, `pesquisar_informativos`, `ver_historico_juridico`, `pesquisar_normas`, `pesquisar_artigos`, `ler_documento`, `explorar_relacoes_juridicas`, `consultar_vocabulario_juridico`, `consultar_acervo`, `consultar_fonte_oficial`, `abrir_painel_iajus` e a pesquisa Lex (`pesquisa_juridica_lex`, `pesquisa_profunda_lex`, `consultar_tarefa_lex`, `cancelar_tarefa_lex`). Os nomes antigos deixam de ser ensinados.
- A pesquisa Lex é beta, com limites por conta compartilhados entre os hosts: no beta o uso segue condições exclusivas, com o dia virando às 00:00 de São Paulo e a semana na segunda-feira. As skills mostram o saldo e a renovação devolvidos em `limites` e não repetem a chamada depois de uma recusa por limite.
- A leitura de uma decisão localizada passa por `ler_documento`.
- Exige a conexão OAuth já servindo o catálogo novo. A distro de linha de comando com chave `ik_` fica na 2.6.29, com o catálogo antigo, enquanto a chave continuar nele.

## [2.6.29] - 2026-10-06

### Alterado

- A skill de pesquisa passa a ensinar a consulta por número de processo a partir do registro de identificadores que a própria busca usa. Uma tabela diz, para cada forma citada, os tribunais alcançados, a ferramenta e como passar: o CNJ de 20 dígitos, a classe com o número e os incidentes que a busca lê, o número sem classe com o tribunal obrigatório e o acórdão do TCU. Uma lista traz as formas que a busca não lê, cada uma com o que fazer: tirar o excesso e buscar a mesma citação, ou pedir ao usuário a parte que só ele sabe, sem montá-la.
- As skills de pesquisa e de verificação deixam de mandar reagir ao selo `numero_ambiguo`, que nenhuma busca emite mais.
- Nenhuma ferramenta, rota ou schema muda; as instruções continuam condicionadas às ferramentas listadas na conexão.

## [2.6.28] - 2026-10-05

### Alterado

- As skills de pesquisa e de verificação ensinam a consulta por número de processo (CNJ de 20 dígitos ou número legado como o advogado o cita, e CNJ incompleto por sequencial, ano e segmento, sem inventar a origem), a reação a cada recusa ou selo da busca (entrada recusada, filtro não aplicado, número ambíguo, janela limitada, busca que falhou, zero medido) e a fundamentação dura: dados de um julgamento só de trecho devolvido na conversa.
- A skill de legislação manda buscar a norma canônica pelo número antes da jurisprudência em perguntas de direitos, deveres e regime, com um mapa por assunto, e a de legislação estadual manda perguntar o ente quando ele for ambíguo.
- Nenhuma ferramenta, rota ou schema muda; as instruções continuam condicionadas às ferramentas listadas na conexão.

## [2.6.27] - 2026-10-05

### Corrigido

- O README deixa de ensinar uma permissão que liberaria também as ferramentas que apagam ou cancelam de forma irreversível: o exemplo de `permissions` mantém `allow` para o conjunto e põe `apagar_conversa_lex` e `cancelar_tarefa_lex` em `ask`, de modo que o Claude Code sempre pergunta antes de executá-las. O exemplo de chave `ik_*` passa a usar um marcador no lugar do valor. Nenhuma instrução das skills ou dos agentes muda nesta versão.

## [2.6.26] - 2026-10-05

### Corrigido

- O histórico de versões passa a registrar as versões 2.6.22, 2.6.23 e 2.6.24, que não tinham entrada. Nenhuma instrução das skills ou dos agentes muda nesta versão.

## [2.6.25] - 2026-10-05

### Alterado

- A skill de pesquisa Lex passa a ensinar apagar_conversa_lex: só a pedido expresso do usuário, com o conversa_id recebido em uma pesquisa da conta, de forma definitiva e sem possibilidade de desfazer, mesmo depois das 168 horas de continuação. A conversa pode ser continuada por 168 horas e fica guardada até ser apagada.
- As instruções continuam condicionadas às ferramentas listadas na conexão.

## [2.6.24] - 2026-10-03

### Corrigido

- O manifesto do plugin passa a apontar para o repositório público do plugin como origem do código. Nenhuma instrução das skills ou dos agentes muda.

## [2.6.23] - 2026-10-03

### Alterado

- Nova numeração do pacote ao selar os pacotes BR (Claude e ChatGPT/Codex). Nenhuma instrução das skills ou dos agentes muda.

## [2.6.22] - 2026-10-02

### Alterado

- As skills de jurisprudência, legislação, verificação de citações e estado do acervo orientam a pesquisa com menos chamadas: começar pela modalidade adequada e buscar de novo só para completar um fato, um dispositivo ou uma verificação que faltam, nunca para reformular a pergunta.
- Para o entendimento atual, as skills priorizam precedentes qualificados quando a rota existe; antes de afirmar vigência, conferem as alterações disponíveis e declaram a limitação do histórico. Redação revogada não é apresentada como amparo vigente.

## [2.6.21] - 2026-10-02

### Corrigido

- A descrição do marketplace acompanha as seis skills da fonte do plugin. A geração preserva a opção de ativação do canal público e evita descrições desatualizadas.
- Os endereços de conexão e a disponibilidade das ferramentas continuam os da ligação instalada.

## [2.6.20] - 2026-10-01

### Alterado

- As skills explicam a continuação por até três páginas, com teto de 100 resultados para decisões e normas e de 50 notas para informativos. O padrão continua em 20 por página, ajustável ao pedido; fim da janela não equivale a fim do acervo.
- As instruções usam o catálogo descoberto e não ativam o novo MCP.

## [2.6.19] - 2026-10-01

### Alterado

- A skill de pesquisa orienta páginas de 20 informativos, quantidade de 1 a 50 e continuação por cursor quando a nova ferramenta estiver disponível. A janela de 50 notas é distinguida do total do acervo.
- As instruções continuam condicionadas às ferramentas descobertas; esta versão do plugin não ativa o novo MCP.

## [2.6.16] - 2026-10-01

### Alterado

- As skills e os oito agentes orientam a descoberta das ferramentas disponíveis, com nomes novos e legados separados. A nova skill de pesquisa Lex preserva contexto, restrições, IDs e a chave de repetição. Campos e limitações seguem cada modalidade; filtros do pedido não são relaxados em silêncio.
- Esta atualização de instruções não ativa o novo MCP: use apenas as ferramentas expostas pela ligação instalada.

## [2.6.9] - 2026-09-27

### Adicionado

- O manifesto declara o ícone do plugin, a política de privacidade e os termos de uso,
  que o diretório de plugins do Claude mostra na listagem.
- O README do pacote público (OAuth) cobre a instalação no claude.ai e no Cowork
  (Customize > Plugins e a aba Connectors do plugin), o que o plugin envia ao servidor e
  os pacotes Cursor e Grok.

### Alterado

- As skills não pré-aprovam mais ferramentas: a aprovação de cada chamada fica com as
  regras de permissão do usuário, como em qualquer cliente.
- Os subagentes listam só as ferramentas do servidor MCP deste plugin, pelo nome que o
  Claude Code dá a elas, e continuam sem Bash e sem escrita em disco.
- As skills chamam os subagentes pelo nome que o Claude Code dá a eles,
  `iajus-juris:<nome>`; nos demais clientes, executam o mesmo método diretamente.
- Os manifestos Cursor e Grok passam a 2.6.9, porque usam as mesmas skills e subagentes.

### Removido

- Os exemplos que liam uma chave `ik_*` de variável de ambiente saíram do README do
  pacote público, que autentica por OAuth 2.1. A alternativa por chave continua descrita
  para o Claude Code, com a chave digitada pelo usuário.

## [2.6.8] - 2026-09-25

### Corrigido

- Manifestos, apresentação do pacote e selo de conteúdo identificam a mesma versão.
- O conteúdo atual recebe um número novo, preservando a detecção de alterações sob
  versões já seladas. A versão 2.6.7 foi uma etapa de preparação no repositório.
- A disponibilização deste pacote nos marketplaces depende da publicação externa.

## [2.6.6] - 2026-08-21

### Corrigido

- A identidade do editor agora usa a razão social verificada, Celeris Juris Tecnologia e
  Inteligência Jurídica LTDA, e o README informa o CNPJ 68.398.872/0001-93.
- O catálogo público acompanha as 28 ferramentas do MCP servido e mantém as descrições de
  pesquisa jurídica, autenticação OAuth 2.1 e fontes oficiais sem prometer cobertura absoluta.

## [2.6.5] - 2026-08-20

### Corrigido

- As descrições e as cinco skills deixam explícito que o plugin pesquisa fontes jurídicas
  públicas, não busca pessoas por identificadores privados e não protocola, assina ou modifica
  processos.
- O OAuth pede apenas `openid email offline_access`; o scope `profile`, que não é necessário para
  pesquisa jurídica, foi removido dos dois clientes.
- As quatro ferramentas que podem preencher cache ou índice aditivo deixam de ser apresentadas
  globalmente como somente leitura. Os hints do MCP distinguem essa escrita reconstruível de
  qualquer alteração em fonte oficial ou sistema judicial.

## [2.6.0] - 2026-08-16

### Adicionado

- **Quinto valor do envelope de desfecho: `medida_indisponivel`.** As skills e os agents
  passam a ensinar que a fonte pode responder e NÃO carregar a medida - um estado que não é
  avaria e não é zero. Com quatro nomes apenas, este caso caía no mais próximo, e os dois
  vizinhos mentem em direções opostas: `erro` afirma uma falha que não houve, e
  `sem_resultado` afirma um zero MEDIDO que ninguém mediu. As duas leituras chegam ao
  advogado com a mesma frase - "não existe" - e é por isso que o quinto nome existe.
- O nome entra nas enumerações que dizem o que NÃO é medição. **Não** entra nas que atribuem
  avaria ("reporte a falha", "não verificável por falha"): ali a frase passaria a ser falsa,
  porque `medida_indisponivel` é não-medido SEM avaria.

## [2.5.1] - 2026-07-28

### Corrigido

- **A skill deixa de ensinar que erro é resultado vazio.** As duas variantes de
  `pesquisar-jurisprudencia` (Claude e Codex) documentavam o envelope de falha do
  `buscar_regex` como `{ "erro": "…", "resultados": [] }`. Um agente que lê isso e recebe
  uma recusa de argumento conclui que **não existe jurisprudência sobre o tema** e relata
  ausência ao usuário - quando na verdade nada foi medido. O servidor já não devolve essa
  forma: o envelope de erro traz `erro` e `busca_status: "incompleta"` e **omite** a chave
  `resultados` justamente para que a ausência de medição não se disfarce de zero. As skills
  passam a documentar a forma real e a dizer a regra por extenso.

## [2.5.0] - 2026-07-26

A superfície pública servia `listar_orgaos_julgadores` sem que nenhuma skill a
pré-autorizasse, então ela chegava ao cliente como ferramenta não autorizada. Bump MINOR:
ganho de capacidade, nenhuma tool muda de nome ou some.

### Adicionado

- **`listar_orgaos_julgadores`** entra no `allowed-tools` da skill
  `pesquisar-jurisprudencia`, nas duas variantes (Claude e Codex), com linha de roteamento e
  nota de uso. Cada argumento documentado (`orgao_code`, `filtro` por substring insensível a
  acento e caixa, `limit` 1-200 com default 50, lista vazia para órgão desconhecido,
  `n`/`ano_min`/`ano_max`) foi verificado contra o servidor, não inferido.
- O `n` devolvido por essa tool **é** contagem real de cobertura do órgão e pode ser
  reportado; o que não vale é somar a lista para obter total do tribunal, porque ela vem
  cortada por `limit`.

### Corrigido

- A copy deixa de apresentar o campo `materia` como base de jurimetria: o perfil público
  não serve agregação por matéria, e prometer recorte que não existe é pior que omitir.
- **Cobertura temporal estava SUBDECLARADA ao usuário.** A skill dizia "TST/TRTs/TREs 2016+,
  demais 2013+" enquanto o piso real é **2000 para todos os tribunais** desde 2026-07-02, com
  três exceções (STF controle concentrado 1988, TCU 1992, TRF6 2022). O plugin estava
  vendendo menos acervo do que o IAJUS tem.

### Mudado

- O gate de cobertura de skills passa a derivar da **lista viva de tools do perfil**, não de
  um instantâneo congelado. O instantâneo mentia nas duas direções ao mesmo tempo, e é essa
  classe de drift silencioso que a mudança fecha.

## [2.4.0] - 2026-07-23

As sete tools `jurimetria_*` (`jurimetria_volume` / `_relator` / `_classe` /
`_orgao_julgador` / `_resultado` / `_lag_publicacao` / `_desfecho_cruzado`) foram
**escondidas do perfil MCP público `iajus`** por decisão do operador (2026-07-22); o plugin
público deixa de referenciá-las. Bump MINOR: nenhuma tool de busca ou de leitura muda de
nome ou some.

### Removido

- **jurimetria-judicial** (skill): removida das duas variantes (Claude e Codex) - as tools
  `jurimetria_*` que ela detalhava não são mais servidas no perfil público.
- As sete tools `jurimetria_*` saíram do `allowed-tools` da skill `pesquisar-jurisprudencia`
  (e o arquivo `references/jurimetria.md` foi deletado).

### Mudado

- **Contagens agregadas** (volume por tribunal, faixa de anos coberta) passam a ser servidas
  por `obter_estatisticas_base` (skill `corpus-status`), a única tool de estatística do perfil
  público. Recortes finos de desfecho (ranking de relator, taxa de provimento, lag de
  publicação) não são servidos no perfil público - as skills e os agentes de pesquisa
  (`pesquisador-juris`, `memorialista-juris`, `processo-juris`) deixam de prometê-los.

## [2.2.0] - 2026-07-13

Roster de subagentes reorientado para PESQUISA JURÍDICA (decisão do operador) e skills com o método inline. Bump MINOR: adiciona e substitui capacidades de agente sem quebrar nenhuma tool.

### Adicionado

- **elaborador-tese**: constrói e sustenta uma tese jurídica (enunciado, cadeia de fundamentos com qualificada vigente + norma + precedentes, grau de solidez honesto, pontos de ataque previsíveis).
- **refutador-tese**: advogado do diabo; testa uma tese com jurisprudência contrária real, vigência dos fundamentos, distinguishing e sinais de superação, e devolve veredicto de resistência.
- **precedentes-vinculantes**: mapeia o precedente qualificado aplicável (súmula, SV, RG, repetitivo, IRDR/IRR/IAC, OJ) com vigência conferida.
- **processo-juris**: dossiê de um processo a partir do número CNJ (decisões, contexto do órgão, rede de citações).
- README na raiz do marketplace (o que é o plugin, instalação por cliente, conta OAuth).

### Mudado

- **pesquisador-juris, conferente-citacoes, legislacao-juris, memorialista-juris** aprimorados: ordem canônica de escalonamento de busca, envelope de honestidade, verificação de dispositivo e de vigência, hierarquia de autoridade obrigatória no memorial.
- As 4 skills (`pesquisar-jurisprudencia`, `consultar-legislacao`, `consultar-legislacao-estadual`, `corpus-status`) agora carregam o MÉTODO completo inline, para hosts que executam skills sem subagentes (ChatGPT e Codex).

### Removido

- **jurimetria-juris** (agente): removido por decisão do operador; as tools `jurimetria_*` continuam disponíveis e os agentes de pesquisa as usam diretamente para toda pergunta quantitativa.
- `MIGRATION.md` da raiz do marketplace (política de aliases resumida inline neste changelog, versão 2.0.0).

## [2.1.0] - 2026-07-12

Cinco subagentes especialistas e o icone IAJUS. Bump MINOR: adiciona capacidades sem quebrar nenhuma tool existente.

### Adicionado

- Cinco subagentes que orquestram as skills e as tools do MCP para tarefas maiores (o Claude Code os descobre em `agents/`):
  - **pesquisador-juris** (aprimorado): pesquisa juridica multi-modalidade com honestidade de fonte.
  - **memorialista-juris**: monta memorial de pesquisa, parecer e relatorio a partir das buscas, com citacao verificavel de cada tese.
  - **legislacao-juris**: consulta legislacao federal, estadual e municipal, vigencia (status_vigencia) e grafo de alteracoes por dispositivo.
  - **jurimetria-juris**: agregados exatos (volume, relator, classe, orgao julgador, resultado, lag) sem inventar numero.
  - **conferente-citacoes**: confere cada citacao de acordao ou norma contra a fonte antes de fechar o texto.
- Icone do plugin (Asterisco de Origem navy+ouro).

## [2.0.0] - 2026-07-10

Corte MCP v3: renomeacao da superficie de tools para o vocabulario final (``buscar_*`` busca ranqueada, ``obter_*`` fetch de um recurso, ``listar_*`` enumeracao, ``jurimetria_*`` agregados). Bump MAJOR porque nomes de tool mudam (quebra clientes que chamavam os nomes antigos). Contagem final de tools deste plugin: 34 tools.

### Mudado

De-para das tools que este plugin referencia:

| Nome antigo | Nome novo |
|---|---|
| `buscar_jurimetria` | `jurimetria_volume` |
| `buscar_legislacao_federal` | `buscar_norma_fonte_oficial` |
| `classificar_norma` | `obter_classificacao_tipo` |
| `cobertura_legislacao_uf` | `obter_cobertura_legislacao` |
| `consultar_grafo_legislacao` | `obter_grafo_norma` |
| `consultar_informativos_stf` | `buscar_informativos_stf` |
| `consultar_informativos_stj` | `buscar_informativos_stj` |
| `consultar_legislacao_estadual` | `buscar_norma_fonte_oficial` |
| `consultar_legislacao_federal` | `buscar_norma_fonte_oficial` |
| `consultar_legislacao_municipal` | `buscar_norma_fonte_oficial` |
| `consultar_ontologia_juridica` | `obter_ontologia_juridica` |
| `consultar_protocolo_classificacao` | `obter_protocolo_classificacao` |
| `consultar_qualificada` | `buscar_qualificada` |
| `estatisticas_da_base` | `obter_estatisticas_base` |
| `legislacao_estadual_status` | `obter_cobertura_legislacao` |
| `legislacao_municipal_status` | `obter_cobertura_legislacao` |
| `ler_dispositivo_legal` | `obter_dispositivo_legal` |
| `listar_legislacao_federal` | `listar_normas` |
| `obter_alteracoes_legislacao` | `obter_alteracoes_norma` |
| `obter_texto_legislacao` | `obter_texto_norma` |
| `obter_texto_legislacao_estadual` | `obter_texto_norma` |
| `obter_texto_legislacao_markdown` | `obter_texto_norma` |
| `obter_texto_legislacao_municipal` | `obter_texto_norma` |
| `pesquisar_legislacao` | `buscar_dispositivos` |
| `quem_cita_dispositivo` | `buscar_citantes_dispositivo` |

Política de aliases: o servidor mantém middleware de compatibilidade e chamadas com
nome antigo seguem funcionando por 1 release major; migre para os nomes novos antes
da 3.0.0. O de-para acima cobre as renomeações que afetam este plugin.

## [1.7.3] - 2026-07-10

- Metadados: separadores tipograficos normalizados (sem travessao) nos manifests e catalogos (Claude + Codex). Sem mudanca de tools.

## [1.7.2] - 2026-07-08

Correção de compatibilidade com clientes Claude: a superfície geral do MCP
(`mcp.iajus.com.br/mcp`) deixou de servir os componentes visuais do ChatGPT
App (`buscar_juris_widget`, `search`, `fetch` e o metadado MCP-Apps `ui.*`).
Clientes Claude passaram a validar o domínio de UI contra o sandbox
`{hash}.claudemcpcontent.com` e algumas pesquisas falhavam com
"Invalid ui.domain format". Os widgets continuam disponíveis apenas na
superfície dedicada do ChatGPT App. A skill de pesquisa não referencia mais
`buscar_juris_widget` (em clientes comuns a busca é a `buscar_hibrida`).
Superfície geral: 42 ferramentas.

## [1.7.1] - 2026-07-08

Correção de conexão OAuth: o servidor MCP passa a anunciar os *scopes*
suportados (`openid email profile offline_access`) no metadado de
*protected-resource* (antes vinha vazio), para que clientes estritos
(Claude.ai web, ChatGPT connector) completem a negociação OAuth com
`offline_access` e obtenham *refresh token* - sem isso a sessão expirava e o
cliente reconectava parcialmente, exibindo **poucas ferramentas** ou
ferramentas "não autorizadas". Bump PATCH (correção; superfície de tool
inalterada - as 45 ferramentas continuam iguais). Reinstale/atualize o plugin
para o cliente re-negociar a conexão.

### Corrigido (cobertura de skills)

- **As skills passam a pré-autorizar as 4 tools novas do servidor** que ficaram
  de fora da 1.7.0: `obter_versoes_qualificada` (histórico de redação de
  súmula/tema), `obter_dispositivos_citados` e `quem_cita_dispositivo` (grafo de
  citações CIT-04) e `jurimetria_desfecho_cruzado` (taxa de desfecho cruzada por
  eixo). Todas entram na skill `pesquisar-jurisprudencia` nos DOIS aliases
  (`mcp__iajus__*` e `mcp__plugin_iajus-juris_iajus__*`). A skill também passa a
  cobrir `buscar_juris_widget` (busca híbrida na superfície de conector). Uma
  tool que existe no servidor mas não aparece em nenhum `allowed-tools` de skill
  não vem pré-permitida ao cliente (o sintoma "poucas tools / não autorizadas");
  um novo *gate* offline (`tests/saas/test_plugin_skills_tool_coverage.py`)
  trava zero-stale + cobertura total + ambos os aliases para nunca mais
  regredir.

## [1.7.0] - 2026-07-08

Sincroniza as skills com a **superfície MCP v2.0** consolidada no servidor: dois
renames de tool, e a consolidação da navegação por facet na família de jurimetria
agregada. Bump MINOR (mudança de superfície de tool).

### Mudado

- **`buscar_grafo` → `buscar_por_citacoes`** - a busca de grafo de citações
  (`legal_edges`: quem cita uma súmula/tema, o que um acórdão cita) foi renomeada no
  servidor; o nome antigo vazava o detalhe de implementação "grafo". As skills
  `pesquisar-jurisprudencia` (tabela de modalidades + boas práticas + `allowed-tools`) e
  o agente `pesquisador-juris` passam a usar o novo nome. Comportamento idêntico.
- **`estatisticas_corpus_pg` → `estatisticas_da_base`** - a introspecção ao vivo do
  corpus foi renomeada (o sufixo `_pg` vazava o motor). A skill `corpus-status`
  (`allowed-tools` + corpo) e as referências cruzadas em `pesquisar-jurisprudencia` e
  `consultar-legislacao` apontam para o novo nome.

### Removido

- **`buscar_jurimetria` (navegação/facet por colunas)** sai das skills e do agente: a
  navegação estruturada foi **consolidada** na família de jurimetria agregada exata já
  documentada - `jurimetria_volume` / `jurimetria_relator` / `jurimetria_classe` /
  `jurimetria_orgao_julgador` / `jurimetria_resultado` / `jurimetria_lag_publicacao` -
  que respondem VOLUME, ranking, classe/câmara, taxa de desfecho (denominador duplo) e
  lag de publicação, todas com o envelope de honestidade. Para números, use essas seis.

### Notas

- A contagem passa de "8 modalidades de busca" para **7** (semântica, híbrida, FTS,
  regex, CNJ, ontologia, citações) + a família de **jurimetria agregada** + qualificadas.
  As quatro `pesquisar_*` de lookup legadas (jurisprudência/indexed/tema/processo) já
  não eram documentadas nas skills - o perfil público as esconde no servidor.
- As duas variantes (`iajus-juris` e `iajus-juris-codex`) permanecem byte-idênticas nos
  corpos das skills; todas as descrições de frontmatter seguem < 500 chars.

## [1.6.1] - 2026-07-03

Documenta e habilita as duas tools de jurimetria já servidas no perfil geral `iajus`
mas ausentes das skills, e conserta a regra de honestidade agora obsoleta.

### Adicionado

- **`jurimetria_resultado`** documentada e habilitada na skill `pesquisar-jurisprudencia`:
  taxas de DESFECHO (provimento/improvimento) por órgão × ano, dos rollups
  `agg_decisions_resultado(_cov)`, com **denominador duplo** rotulado (`share_over_known`
  vs `share_over_all`) e `coverage_pct`, LGPD n<20 suprimido. Recorte obrigatório.
- **`jurimetria_lag_publicacao`** documentada e habilitada na mesma skill: lag de
  publicação (dias `data_publicacao − data_julgamento`, p50/p90) por órgão × ano, do
  rollup `agg_decisions_lag_pub` - a ÚNICA métrica temporal servida hoje. Recorte
  obrigatório.

### Corrigido

- **Regra de honestidade obsoleta** na skill `pesquisar-jurisprudencia`: o texto dizia
  "taxas de resultado ainda não são servidas / `taxas_resultado: sem cobertura` / NUNCA
  infira taxa" - mas `jurimetria_resultado` **passou a servir exatamente essas taxas**. A
  regra agora orienta a usar `jurimetria_resultado` com o denominador duplo e o
  `coverage_pct`, e separa "não é duração de processo" para o lag de publicação. As duas
  variantes (`iajus-juris` e `iajus-juris-codex`) permanecem byte-idênticas; todas as
  descrições de frontmatter seguem < 500 chars (a descrição não mudou - as tools novas
  vivem no corpo + `allowed-tools`).

### Diferido (dependência server-side)

- **Grafo de citação de dispositivos e versões de qualificada** - `obter_dispositivos_citados`,
  `quem_cita_dispositivo` e `obter_versoes_qualificada` NÃO entram nas skills ainda: o
  allowlist curado do perfil `iajus` (`saas/mcp/profiles.py::IAJUS_TOOLS`) ainda não as
  lista, então o prune curado as descartaria silenciosamente ("Unknown tool"). Documentá-las
  agora referenciaria tools não-chamáveis. Entram na skill DEPOIS que o perfil server-side
  passar a servi-las.

## [1.6.0] - 2026-07-02

Documenta e habilita a superfície nova do MCP servida no perfil geral `iajus`:
jurimetria agregada exata, grafo de legislação com alterações por dispositivo (§11) e
vigência (`status_vigencia`) nas qualificadas e nos hits de busca.

### Adicionado

- **4 tools de jurimetria agregada** documentadas e habilitadas na skill
  `pesquisar-jurisprudencia`: `jurimetria_volume` (volume por órgão × ano; recorte
  obrigatório), `jurimetria_relator` (ranking de relatores de um órgão; LGPD n<20
  suprimido), `jurimetria_classe` (volume por classe CNJ + `cobertura_classe_pct`) e
  `jurimetria_orgao_julgador` (volume por câmara/turma/seção). Contagens EXATAS do
  read-model agregado (rollups do projector - scan-safe), sempre com o **envelope de
  honestidade** `{snapshot_id, as_of, denominator_definition, value_kind, coverage_pct,
  truncado}`; taxas de resultado seguem "sem cobertura" (nunca inferidas). A skill agora
  distingue: números exatos → `jurimetria_*`; navegação/facet estruturada →
  `buscar_jurimetria`.
- **Grafo de legislação por dispositivo (§11)** na skill `consultar-legislacao`:
  `consultar_grafo_legislacao` passou a retornar `alteracoes_dispositivo` (eventos por
  artigo - "redação dada por"/"revogado por"/"regulamentado por", com `dispositivo_ref`
  + norma alteradora) e `citacoes` (`cita`/`citada_por`), além da cadeia de alterações,
  dead-ends e conversão MPV→LEI.
- **Vigência em toda a superfície** documentada nas duas skills de busca:
  `consultar_qualificada` marca `status_vigencia` (canceladas/superadas saem MARCADAS,
  vigentes primeiro; `incluir_canceladas=false` oculta; novo modo por matéria via
  `materia=`); hits de busca trazem o envelope de confiança `trust`
  `{authority_tier, status_vigencia, trecho}`; em legislação, `buscar_hibrida` serve por
  padrão só normas em vigor (`incluir_historico=true` para pesquisa histórica) e expõe
  `is_amending_only`; citações numéricas ("súmula 145 do STF", "tema 1234") disparam
  lookup exato prependado em `buscar_fts`/`buscar_semantica`.

### Corrigido

- **Banner de versão do README** estava "1.4.1" com manifestos 1.5.0 (mesma classe do
  fix da 1.4.1); README e manifestos agora dizem **quatro** skills (a `corpus-status`
  da 1.5.0 faltava na tabela "O que vem no plugin" e nas descrições "três skills").
- **Recorte de ano na skill de jurisprudência:** `buscar_semantica` aceita `ano` (um
  ano exato), não `ano_min`/`ano_max` (que são da `buscar_hibrida`/FTS/regex/ontologia);
  `ramo_l1` vale para ambas (não só para a híbrida).
- **Pisos temporais do corpus** atualizados na skill (desde 2000 em todos os
  tribunais - exceções: controle concentrado do STF desde 1988, TCU desde 1992,
  TRF6 desde 2022; o texto anterior dizia "2013-2026 / TST-TRTs-TREs 2016-2026").

## [1.5.0] - 2026-06-28

Nova skill de **estado do corpus ao vivo** e semântica de corpus vivo/em crescimento
nas skills de busca. Descrições de SKILL.md encurtadas para < 500 chars (regra do
operador 2026-06-28).

### Adicionado

- **Skill `corpus-status`** - ensina e habilita a tool `estatisticas_corpus_pg`, que lê
  o **read-model Postgres ao vivo** (o mesmo que as buscas consultam) e responde "o que
  tem na base AGORA?": por família (jurisprudência/doutrina/legislação) total de
  unidades, nº de órgãos, faixa de anos e cobertura de embedding `_3s`/FTS; por órgão
  contagem + anos cobertos; por espécie de qualificada (vigentes/canceladas); e
  legislação por esfera e status. Totalmente data-driven - nova ingestão aparece sem
  mudança de skill. Presente nas duas variantes (`iajus-juris` e `iajus-juris-codex`),
  bodies byte-idênticos.
- **Semântica de corpus VIVO** nas skills `pesquisar-jurisprudencia` e
  `consultar-legislacao`: um `total: 0` para um órgão/ano/norma já em cobertura =
  **cobertura em andamento**, não inexistência; órgãos/anos/famílias novos aparecem na
  busca automaticamente. As skills apontam para `corpus-status` para conferir o estado
  atual.

### Mudado

- **Descrições de frontmatter das SKILL.md encurtadas para < 500 caracteres** (regra do
  operador 2026-06-28, travada em `tests/saas/test_plugin_marketplace_contracts.py`).
  As três skills de busca tinham descrições de 719-778 chars; o detalhe vive no corpo da
  skill, a descrição é só o gatilho. Significado, gatilhos "Acione quando…" e diacríticos
  preservados.

## [1.4.1] - 2026-06-27

Documenta tools do MCP que já eram servidas no perfil `iajus` mas não apareciam em
nenhuma skill, e conserta referências de caminho quebradas nos READMEs.

### Adicionado

- **Skill `consultar-legislacao`** passa a documentar e habilitar as tools de **amparo
  §11** `buscar_norma_por_nome` (resolve a norma pelo nome/apelido - ex.: "CLT", "Código
  de Defesa do Consumidor") e `buscar_norma_por_numero` (resolve por `tipo` + `numero` -
  ex.: "Lei 8078"). Ambas devolvem o **`status` de vigência** (vigente / revogada) e
  **substituem** os antigos `pesquisar_*` de lookup; para amparo jurídico, sirva apenas
  `status=vigente`. A mesma skill ganha `consultar_protocolo_classificacao` (protocolo de
  decisão CNJ/TPU).
- **Skill `pesquisar-jurisprudencia`** passa a documentar e habilitar
  `consultar_informativos_stf` e `consultar_informativos_stj` (informativos de
  jurisprudência do STF/STJ - a síntese oficial dos julgados de destaque por edição).

### Corrigido

- **Referências de caminho quebradas nos READMEs** repontadas para caminhos in-package
  válidos no espelho público (`saas/plugin/plugins/iajus-juris-codex/README.md` →
  `plugins/iajus-juris-codex/README.md`; `saas/clients/codex/config.toml.example` →
  `./.mcp.json`).
- **Banner de versão do README** do plugin Claude Code corrigido (estava "1.3.0" enquanto
  os manifestos e o CHANGELOG já eram 1.4.0).

## [1.4.0] - 2026-06-24

Reflete os campos canônicos novos do MCP (taxonomia + matéria + autoria) que o agente
passa a citar e a usar como facet de recorte e jurimetria.

### Adicionado

- **Skill `pesquisar-jurisprudencia`** documenta os campos novos do MCP: em
  `consultar_qualificada`, a taxonomia canônica `tipo_canonico` / `tipo_label` /
  `tipo_familia` (vinculante/editorial/…) e `materia` (matéria/ramo canônico, `ramo_hint`,
  presente em ~100% das qualificadas - facet de recorte e de jurimetria); nos acórdãos,
  `redator_acordao` e `revisor` (a autoria do acórdão pelo art. 941 do CPC, distinta do
  relator sorteado quando vencido). Orienta o agente a agrupar por `materia`/`tipo_label`
  e a atribuir a autoria ao redator.

## [1.3.0] - 2026-06-18

Autenticação por **OAuth 2.1 por padrão** (login no navegador, refresh automático);
a chave `ik_*` continua disponível como **fallback manual** (ver README).

### Mudado

- **OAuth 2.1 vira o padrão de autenticação** - na primeira conexão o Claude Code
  detecta o `401` do MCP, descobre o Authorization Server pelo Protected Resource
  Metadata (`/.well-known/oauth-protected-resource/mcp` → AS `app.iajus.com.br`) e
  abre o **login no navegador** (a mesma conta da aplicação). O token é guardado com
  segurança e **renovado automaticamente** (escopo `offline_access`); nenhuma chave é
  digitada nem guardada por padrão.
- **Chave `ik_*` (Bearer) como fallback manual** - para quem prefere token estático a
  OAuth, registre o servidor fora do plugin com o header Bearer (ver README). A chave
  é validada server-side; nunca trafega na URL nem em log.
- **3 skills no plugin** - `pesquisar-jurisprudencia`, `consultar-legislacao`
  (federal) e `consultar-legislacao-estadual` (estadual e municipal).
- **8 modalidades de busca + qualificadas** descritas no plugin (`buscar_semantica`,
  `buscar_hibrida`, `buscar_fts`, `buscar_regex`, `buscar_por_cnj`,
  `buscar_por_ontologia`, `buscar_grafo`, `buscar_jurimetria`) e
  `consultar_qualificada`.

## [1.x] - funcionalidade acumulada

Compatível com a 1.0.0 (endpoint MCP e as modalidades de busca não mudam).

### Adicionado

- **Novas famílias de órgãos** no corpus, além de superiores/TJs/TRFs/TRTs/TREs:
  - **Tribunais de Contas** - jurisdição "contas": TCU + TCEs (e TCMs).
  - **Jurisprudência administrativa** - CARF (Conselho Administrativo de Recursos
    Fiscais), com CRSFN e CCMG na mesma família administrativa.
  - **Turmas Recursais dos JEFs** (TR1-TR6) - recursos dos Juizados Especiais
    Federais.
- Famílias descritas qualitativamente: **tribunais superiores, TJs, TRFs, TRTs, TREs,
  Tribunais de Contas, Turmas Recursais, administrativo CARF + legislação federal,
  estadual e municipal**, cobrindo **milhões de acórdãos**.
- **Busca semântica e híbrida cobrem jurisprudência e legislação** - um termo
  conceitual recupera também dispositivos legais pertinentes; faceta por tribunal mais
  precisa na busca semântica.

### Corrigido

- **Resultados de busca trazem campos úteis** (relator, data de julgamento, ementa e
  `link_completo` estável) em vez de internals técnicos. Links oficiais
  deep-per-record permanecem a regra de citação.

## [1.0.0] - 2026-06-03

Release estável inicial: skills model-invoked (jurisprudência, legislação federal,
legislação estadual/municipal), servidor MCP remoto `iajus` configurado, modalidades
de busca e classificação OJBU/CNJ.
