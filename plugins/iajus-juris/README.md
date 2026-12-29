# IAJUS - plugin Claude (jurisprudência + legislação BR)

## Licença

O código e as skills deste pacote são licenciados sob Apache-2.0. Consulte [`LICENSE`](LICENSE) e [`NOTICE`](NOTICE) para o escopo do pacote e os componentes excluídos.

A licença deste pacote cobre apenas os arquivos do próprio pacote. O servidor MCP IAJUS, suas APIs, as fontes e o corpus jurídico por trás dele são proprietários da Celeris Juris Tecnologia e Inteligência Jurídica LTDA e não são licenciados por este pacote. O acesso segue os planos, a autenticação, os limites e os termos IAJUS.

> O MCP IAJUS pesquisa decisões, precedentes, normas e artigos, lê os textos, mostra as
> relações entre eles, acompanha projetos na Câmara dos Deputados e faz a pesquisa Lex.
> Use os argumentos do schema anunciado por cada ferramenta: algumas recebem objetos como
> `busca` ou `leitura`; outras recebem campos diretos. Não acrescente `modo` quando não for previsto.
> Autenticação por **OAuth 2.1** (login no navegador, refresh automático). Ver [histórico de alterações](https://github.com/rafaelob/iajus-plugin-public/blob/main/plugins/iajus-juris/CHANGELOG.md).

Com este plugin, você ganha **skills** que ensinam o agente a pesquisar/citar
jurisprudência e legislação brasileira **+** o **servidor MCP remoto IAJUS** já
configurado. Não precisa configurar o MCP na mão.

O corpus reúne acórdãos, decisões monocráticas e precedentes qualificados das famílias:
**tribunais superiores** (STF/STJ/TST/TSE/STM/TNU), **TJs** (estaduais), **TRFs**, **TRTs**,
**TREs**, **Tribunais de Contas** (TCU + TCEs), **Turmas Recursais dos JEFs** e
**jurisprudência administrativa** (CARF). Reúne também informativos do STF, do STJ e do TST,
boletins do TCU, doutrina de acesso aberto e **legislação federal, estadual e municipal**.

O assistente trata cada ato pela sua espécie e mantém quatro grupos separados: precedente
qualificado, acórdão, decisão monocrática e conteúdo editorial. Nenhum deles é citado como
se fosse outro.

> **Apoio à pesquisa, não aconselhamento jurídico.** As respostas geradas com este plugin
> são apoio à pesquisa e podem conter erros ou lacunas. Elas não substituem a análise de
> um profissional habilitado: um profissional do direito deve conferir cada fonte
> (existência, texto, vigência e aplicabilidade) antes de usá-la em petição, parecer ou
> decisão.

## O que vem no plugin

| Componente | Conteúdo |
|---|---|
| `skills/pesquisar-jurisprudencia/` | achar, ler e **citar** decisões, precedentes qualificados, informativos e doutrina de acesso aberto, cada um pela sua espécie, e ver quem cita quem. As referências trazem as formas de número de processo, os filtros de cada modo e a leitura por seção |
| `skills/consultar-legislacao/` | achar e ler lei e artigo **federais**, por número, nome ou tema, conferir as alterações registradas e quem cita o dispositivo, e acompanhar um projeto na Câmara dos Deputados |
| `skills/consultar-legislacao-estadual/` | achar e ler norma de um **estado, do Distrito Federal ou de um município**, pela identidade (ente, tipo, número e ano), quando a fonte está disponível |
| `skills/corpus-status/` | o que há no acervo, por família, tribunal, mês, precedentes e legislação, com a data da medição (`as_of`) |
| `skills/verificar-citacoes/` | conferir as citações de um texto pronto (petição, parecer, memorial): existência, espécie, trecho e **vigência**, com um veredito por citação (CONFIRMADA / DIVERGENTE / DESATUALIZADA / NÃO LOCALIZADA / NÃO VERIFICÁVEL) |
| `skills/pesquisa-juridica-lex/` | pedir ao Lex uma pesquisa completa, comum ou profunda, acompanhar a que está em andamento, retomar uma conversa anterior e conferir as fontes de uma pesquisa feita, com os créditos do Lex da conta |
| `agents/` (8 subagentes) | um trabalho cada um; veja «Subagentes» abaixo |
| `.mcp.json` | servidor `iajus` (streamable-HTTP) autenticado por **OAuth 2.1** (`oauth.scopes` = `openid email offline_access`) |

As skills são model-invoked: o Claude as usa sozinho quando a tarefa pede
jurisprudência ou legislação. Elas não pré-aprovam nenhuma ferramenta: cada chamada
segue as suas regras de permissão (veja "Como liberar todas as ferramentas"). No
Claude Code, após instalar/habilitar, rode `/reload-plugins`.

`Read` permite ler os arquivos autorizados pela sessão, além das referências do plugin;
`Skill` permite carregar outras skills disponíveis. Os bloqueios e as aprovações do host
continuam valendo. Disponibilize à sessão somente os diretórios pertinentes ao trabalho.

### Subagentes

| Subagente | Quando chamar | O que devolve |
|---|---|---|
| `pesquisador-juris` | tema que pede mais de uma busca | dossiê com blocos por espécie de ato |
| `precedentes-vinculantes` | tese fixada, súmula, tema, IRDR, IAC | quadro de precedentes com o estado de cada um |
| `processo-juris` | as decisões de um processo que estão no acervo | linha do tempo, um ato por linha |
| `legislacao-juris` | norma, artigo, alteração ou projeto de lei | texto lido, vigência e limites |
| `conferente-citacoes` | citações de um texto pronto | um veredito por citação |
| `elaborador-tese` | construir uma tese | tese, fundamentos e pontos fracos |
| `refutador-tese` | atacar uma tese pronta | objeções e conclusão |
| `memorialista-juris` | escrever a peça com fontes já lidas | memorial, parecer ou nota |

No Claude Code, cada um se chama `iajus-juris:<nome>`. Claude Code e Cowork carregam
`agents/*.md`; o chat do claude.ai usa as skills diretamente
([documentação da Anthropic](https://support.claude.com/en/articles/13837440-use-plugins-in-claude),
consultada em 2026-10-14). Eles têm somente `Skill` e `Read`: analisam as fontes e pedem o que
falta à conversa principal, que faz as consultas pelo MCP conectado. Nenhum recebe Bash,
escreve em disco ou depende do nome que o host dá ao servidor. A pesquisa simples segue
direta pelas skills. Leia o [fluxo com os especialistas](skills/pesquisar-jurisprudencia/references/coordenacao-agentes.md).

### Ferramentas do MCP

| Tool | Para quê |
|---|---|
| `pesquisar_decisoes` | acórdãos (decisões monocráticas quando pedidas) e doutrina de acesso aberto, por `busca.modo`: `hibrida` (significado e texto), `semantica`, `textual` (termos, frase exata), `expressao` (regex POSIX), `ontologia` (ramo OJBU) e `cnj` (número de processo, inteiro ou por componentes) |
| `pesquisar_precedentes` | súmulas, súmulas vinculantes, temas, IRDR, IAC, OJ e precedentes normativos, por número ou matéria; canceladas saem marcadas quando comprovadas; sem prova, «status não confirmado» |
| `ver_historico_juridico` | versões de redação e eventos de um precedente, pelo `id_documento` da pesquisa de precedentes |
| `pesquisar_informativos` | informativos do STF, do STJ e do TST e boletins de jurisprudência do TCU (conteúdo editorial), por texto, ano, edição ou processo; por ramo, só STF e STJ |
| `pesquisar_normas` | legislação por `busca.modo`: híbrida, semântica, textual, expressão, ontologia, nome ou apelido (como CLT) e número |
| `pesquisar_artigos` | artigos e outros dispositivos legais, por texto, norma, tipo de unidade ou ramo |
| `ler_documento` | lê uma norma por tipo, número e ano (`texto_norma`), um dispositivo pelo identificador (`dispositivo`) e os vizinhos dele (`navegacao`), um acórdão ou uma decisão monocrática pelo `unit_id` (`texto_acordao`) ou uma obra de acesso aberto (`texto_doutrina`). Também procura dentro do texto, por termos, frase exata ou expressão, na decisão (inteira ou por seção, como voto ou dispositivo), na obra e na norma federal (`busca_na_norma`) |
| `explorar_relacoes_juridicas` | o que um documento cita e quem o cita, em até três passos, quem cita uma norma ou artigo, os dispositivos citados por um documento e o grafo de alterações de uma norma federal |
| `consultar_ontologia_ojbu` | ontologia OJBU: ramos, temas transversais e códigos TPU |
| `consultar_regras_classificacao` | protocolo da classificação OJBU: desempate, temas, schema e exemplos |
| `consultar_tipo_documental` | família e sugestões de ramo de um tipo documental, como LEI, SUM ou PEC |
| `consultar_orgaos_julgadores` | turmas, câmaras e seções de um tribunal, para o filtro `orgao_julgador` |
| `consultar_cobertura_acervo` | cobertura e atualização declaradas do acervo, por seção, por família ou por tribunal e mês |
| `consultar_cobertura_legislacao` | mapa cadastrado de fontes de legislação por esfera e UF |
| `localizar_norma_fonte_oficial` | localiza uma norma na fonte oficial (Senado, Planalto e portais), por tema federal ou pela identidade exata |
| `consultar_alteracoes_norma` | alterações registradas de uma norma federal |
| `enumerar_normas_federais` | normas federais de um tipo e ano, como a fonte as devolve |
| `consultar_tramitacao_proposicao` | situação e andamento de um projeto na Câmara dos Deputados, lidos na hora na fonte oficial; não cobre o Senado, e se a Câmara não responder o assistente diz que nada foi medido |
| `pesquisa_juridica_lex`, `pesquisa_profunda_lex` | pesquisa Lex, comum e profunda; a profunda devolve um `consulta_id` acompanhado por `consultar_tarefa_lex` e interrompido por `cancelar_tarefa_lex`; a comum que responde `em_execucao` também é acompanhada por `consultar_tarefa_lex` |
| `listar_conversas_lex`, `consultar_conversa_lex` | histórico das conversas Lex da conta IAJUS, para reler ou continuar uma conversa |
| `abrir_painel_iajus` | painel opcional; mostra uma pesquisa Lex já feita e confere as fontes dela no acervo atual; não inicia pesquisa |
| `apresentar_sintese` | apresenta uma síntese já concluída quando o host oferece o painel; exige autorização explícita do usuário para enviar o texto; não pesquisa nem valida citações |

> Cobertura e contagens vêm de `consultar_cobertura_acervo` (skill `corpus-status`) e valem
> pelo `as_of` que o retorno traz; um zero de busca não prova completude do acervo.

Cada resposta traz identificadores, fonte, link, datas e estado de vigência quando a
fonte os informa: cheque a vigência antes de citar como amparo e nunca complete um
campo ausente de memória.

## Exemplos de pedidos

Depois de instalar e conectar, peça em linguagem natural; o Claude escolhe a skill e a
ferramenta:

- «Pesquise no STJ, desde 2020, decisões sobre dano moral por vazamento de dados pessoais e
  mostre tribunal, data, número e link de cada uma.» (`pesquisar_decisoes`)
- «O STJ já decidiu isso em decisão monocrática? Mostre-as à parte dos acórdãos.»
  (`pesquisar_decisoes`, pela espécie do ato)
- «Monte a linha do tempo das decisões do REsp 1.604.048/RS, com a espécie de cada uma.»
  (subagente `processo-juris`)
- «Localize a Súmula 7 do STJ e informe o estado registrado.» (`pesquisar_precedentes`)
- «O que os boletins de jurisprudência do TCU dizem sobre dispensa de licitação?»
  (`pesquisar_informativos`)
- «Quais acórdãos citam o art. 927 do Código Civil?» (`explorar_relacoes_juridicas`)
- «Mostre o texto do art. 927 do Código de Processo Civil (Lei 13.105/2015) e as alterações
  registradas na fonte oficial.» (`pesquisar_artigos`, `ler_documento`,
  `consultar_alteracoes_norma`)
- «Esta frase aparece em alguma decisão do STJ? Mostre o trecho original e o link.»
  (`pesquisar_decisoes` com frase exata, `ler_documento`)
- «Qual é a situação do PL 2338/2023 na Câmara dos Deputados?» (`consultar_tramitacao_proposicao`)
- «Confira as citações deste parecer contra a fonte oficial e dê o veredito de cada uma:
  [cole o texto].» (skill `verificar-citacoes`)
- «O que a base IAJUS declara hoje sobre a cobertura do TJSP, e com que data de medição?»
  (`consultar_cobertura_acervo`)
- «Faça uma pesquisa Lex comum: o STJ admite dano moral in re ipsa em caso de vazamento de
  dados pessoais?» (`pesquisa_juridica_lex`, que usa os créditos do Lex da conta)
- «Retome a conversa com o Lex sobre vazamento de dados.» (`listar_conversas_lex`)

## Solução de problemas

- **Login ou OAuth (erro 401):** a sessão OAuth está ausente ou expirou. No Claude Code, rode
  `/mcp`, escolha `iajus` e autentique de novo; no claude.ai e no Cowork, reconecte o conector
  `iajus` na aba **Connectors** do plugin. Use a mesma conta da aplicação IAJUS.
- **Créditos do Lex esgotados (`quota_esgotada`):** a pesquisa Lex usa os créditos do Lex da conta, descritos
  em "Pesquisa Lex" abaixo. Não repita a chamada: repita ao usuário a mensagem da recusa, sem números.
  As ferramentas de corpus (decisões, precedentes, normas) não usam créditos.
- **Limite do plano (`plan_quota_exhausted`) ou órgão fora do plano (`plan_court_not_included`):**
  veja "Planos e limites" abaixo.
- **Zero resultados:** um zero não prova que a decisão ou a norma não existe. O acervo é vivo e
  cada busca vê só uma janela. Reformule os termos, tente outra modalidade (por exemplo textual
  com frase exata, ou CNJ para um número de processo), ajuste o tribunal e o período, consulte a
  cobertura com `consultar_cobertura_acervo` e confira na fonte oficial do tribunal.

## Autenticação: OAuth 2.1

O `.mcp.json` declara o servidor `iajus` (`type: http`) **sem header de
autorização**, então na primeira conexão o cliente detecta o `401` do MCP,
descobre o Authorization Server pelo Protected Resource Metadata
(`/.well-known/oauth-protected-resource/mcp` → AS `app.iajus.com.br`) e abre o
**login OAuth no navegador** (a mesma conta "Entrar" da aplicação). O token é
guardado com segurança pelo cliente e **renovado automaticamente** (o AS anuncia
`offline_access`, que o cliente anexa ao escopo para refresh sem novo login).
Nenhuma chave é digitada nem guardada, e o plugin não lê variável de ambiente nem
arquivo da sua máquina.

A autorização é por usuário (a conta IAJUS), validada server-side. O "restrito" é
imposto na **camada MCP** (os dados), não no repositório do marketplace (que só tem
manifesto, **zero segredo**).

## Instalar

### Claude Code

```text
/plugin marketplace add https://github.com/rafaelob/iajus-plugin-public   # repo público do marketplace (cliente)
/plugin install iajus-juris@iajus
/plugin enable iajus-juris@iajus
/reload-plugins                              # conecta o MCP iajus; o Claude abre o login OAuth no navegador
```

O plugin já traz o endpoint do MCP fixado no padrão de produção. Ao usar a primeira tool,
o Claude abre o login OAuth no navegador (mesma conta da aplicação) e renova o token sozinho
via `offline_access`:

```
https://mcp.iajus.com.br/mcp
```

### claude.ai e Cowork

1. Em **Customize > Plugins > Add > Add marketplace**, informe
   `https://github.com/rafaelob/iajus-plugin-public` e instale o `iajus-juris`.
2. A instalação do plugin e a conexão MCP são etapas separadas. Abra a aba
   **Connectors** do plugin e conecte o servidor `iajus`: o login OAuth abre no
   navegador (mesma conta da aplicação).
3. As seis skills ficam disponíveis no chat e no Cowork.

### Cursor / Grok Bot (mesmo MCP remoto)

O mesmo diretório também traz o manifesto Cursor (`.cursor-plugin/plugin.json`) e uma cópia em `mcp.json`, que o Cursor descobre sozinho (o `.mcp.json` permanece para Claude e Grok Build). Submissão do marketplace: [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish), apontando para este repositório público.

Após a listagem: no Cursor, **Customize** → busque **IAJUS** / `iajus-juris` → Instalar → autorizar OAuth em `https://mcp.iajus.com.br/mcp`. No Grok Bot, **Plugins** → **IAJUS** → adicionar → autorizar no navegador.

Este empacotamento usa Apache-2.0 para o código e as skills; consulte [`LICENSE`](LICENSE) e [`NOTICE`](NOTICE) para o escopo e as exclusões.

## Como liberar todas as ferramentas (autorizar por padrão)

> **Uma linha honesta:** nenhum plugin consegue liberar as ferramentas
> automaticamente no seu cliente - por segurança, a autorização é **sempre uma
> configuração local sua**. Os passos abaixo fazem isso em segundos.

### Claude Code

1. **Confirme a conexão.** Rode `/mcp` e veja o servidor **`iajus`** listado com a
   contagem de ferramentas ao lado. Se pedir login, é o OAuth - autentique no
   navegador (mesma conta da aplicação) e volte.
2. **"Não aparecem todas" é normal.** O **Tool Search** vem ligado por padrão e
   carrega as ferramentas conforme o Claude precisa delas - só os nomes entram no
   começo, o schema completo entra no uso. Não é bug: as ferramentas estão
   conectadas (a contagem ao lado de `iajus` no `/mcp` confirma).
3. **Para não aprovar a cada uso**, adicione ao seu `~/.claude/settings.json`
   (global) ou ao `.claude/settings.local.json` (do projeto):

   ```json
   {
     "permissions": {
       "allow": ["mcp__plugin_iajus-juris_iajus__*"],
       "ask": ["mcp__plugin_iajus-juris_iajus__cancelar_tarefa_lex"]
     }
   }
   ```

   A ferramenta que interrompe uma pesquisa profunda (`cancelar_tarefa_lex`) fica em
   `ask` e **sempre pede confirmação**. O Claude Code avalia as regras na ordem `deny`, `ask`, `allow`, e uma
   regra `ask` que casa pede confirmação mesmo quando um `allow` mais amplo, como o `*`
   acima, também casa a mesma chamada
   ([permissões do Claude Code](https://code.claude.com/docs/en/permissions)).

   > ⚠️ **Pegadinha do nome escopado.** Ferramenta de **plugin** usa o prefixo
   > `mcp__plugin_<nome-do-plugin>_<nome-do-servidor>__<ferramenta>`. Aqui o plugin
   > se chama `iajus-juris` e o servidor (no `.mcp.json`) se chama `iajus`, então o
   > prefixo correto é **`plugin_iajus-juris_iajus`** - o `*` libera todas as
   > ferramentas de uma vez. Usar o nome cru `iajus-juris` (ou só `iajus`) **não
   > casa** e continua pedindo aprovação. Requer uma versão recente do Claude Code.

### claude.ai e Cowork

A aprovação é sua, na UI do conector: na aba **Connectors** do plugin, abra o conector
`iajus` e escolha, ferramenta a ferramenta, quais ficam sempre permitidas (você pode
permitir todas). O autor do plugin não controla essa lista.

### Codex

Instale o plugin Codex (gêmeo deste, `iajus-juris-codex`) e rode `codex mcp login
iajus` uma vez (instalado pela linha de comando, o login não abre sozinho). Instalar **não**
auto-aprova as chamadas: as suas configurações de aprovação continuam valendo. Para
evitar confirmação por chamada, ajuste o **approval mode** do Codex - veja a doc
oficial de approvals do Codex (<https://developers.openai.com/codex>). Passo a passo
de instalação no [guia do plugin Codex](https://github.com/rafaelob/iajus-plugin-public/blob/main/plugins/iajus-juris-codex/README.md).

### ChatGPT (conector MCP)

A IAJUS conecta-se ao ChatGPT pelo conector MCP remoto no endpoint único
`https://mcp.iajus.com.br/mcp`. Autorize a conexão com OAuth 2.1; as confirmações
continuam sob controle do cliente e do usuário. O plugin não pré-aprova chamadas.

### Alternativa manual no Claude Code com chave de API

O plugin usa OAuth 2.1 por padrão. O login pelo navegador dispensa chave de API.

Para usar uma chave sem colocá-la em um comando, use o campo de credencial do
conector personalizado do Claude. Informe `https://mcp.iajus.com.br/mcp` e
selecione `Authorization: Bearer`. Em uma organização, o conector pode compartilhar
a mesma credencial entre os usuários autorizados. [Conectores personalizados do Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

O Claude Code pode carregar o conector quando está autenticado na mesma conta
claude.ai. Em `/mcp`, mantenha ativa apenas a conexão escolhida. Se usar a
conexão avulsa, confira as regras de confirmação das ferramentas nela.
[Conectores do claude.ai no Claude Code](https://code.claude.com/docs/en/mcp#use-mcp-servers-from-claudeai)

Se optar pelo cadastro no terminal, substitua o texto de exemplo pela sua chave.
A chave digitada pode ficar no histórico do shell e na configuração local do
cliente. Para manter a chave fora do terminal, use OAuth ou o campo de credencial
do conector.

Se já cadastrou `iajus` no escopo local, remova a entrada anterior no mesmo
projeto com `claude mcp remove iajus --scope local`. Se usava a configuração
anterior no `.mcp.json` do projeto, remova apenas a entrada `iajus` desse arquivo.

```bash
claude mcp add --transport http iajus https://mcp.iajus.com.br/mcp --header "Authorization: Bearer <sua chave IAJUS>"
```

O servidor responde `401` se rejeitar a chave. Para voltar ao OAuth, remova a
entrada manual e ative novamente a conexão do plugin.

## Codex (mesmo MCP remoto)

Plugin Codex equivalente, também por OAuth 2.1. Caminho **sem git** (ZIP): extraia o
pacote e `codex plugin marketplace add ./iajus-juris-codex` → `codex plugin add
iajus-juris@iajus` → `codex mcp login iajus`. Os outros caminhos de instalação estão em
[guia do plugin Codex](https://github.com/rafaelob/iajus-plugin-public/blob/main/plugins/iajus-juris-codex/README.md).

## Antigravity 2.0 (Google): mesmo MCP remoto

O Antigravity 2.0 (IDE e CLI) consome um MCP remoto pelo arquivo de configuração
compartilhado `~/.gemini/config/mcp_config.json` (no Windows, `~` é a pasta do seu
usuário). Também dá para chegar nele pela UI:
painel do agente, menu MCP Servers, Manage MCP Servers, View raw config.

Para HTTP remoto o Antigravity usa a chave `serverUrl` (não `url`) dentro de
`mcpServers`. A IAJUS autentica por **OAuth 2.1**: o Authorization Server em
`app.iajus.com.br` suporta registro dinâmico de cliente (DCR), então o Antigravity
descobre e faz o login sozinho quando o servidor precisa de OAuth. Adicione o servidor
**sem token estático**:

```json
{
  "mcpServers": {
    "iajus": {
      "serverUrl": "https://mcp.iajus.com.br/mcp"
    }
  }
}
```

Salve o arquivo (o Antigravity recarrega sozinho; se não aparecer, vá em Settings,
Customizations, Refresh) e faça a autenticação da superfície em Settings,
Customizations, Installed MCP Servers, Authenticate. O login OAuth abre no navegador
(mesma conta da aplicação); cada superfície (2.0, IDE, CLI) autentica uma vez.

## Compatibilidade de clientes (autenticação)

> **OAuth 2.1** (padrão, recomendado): Claude Code, Claude Desktop, claude.ai, Cowork,
> ChatGPT (conector/Developer Mode), Codex, Antigravity 2.0 (Google), Cursor e Grok Bot.
> **Bearer `ik_*`** (alternativa manual): conexão avulsa pelo conector do Claude
> ou pelo cadastro de um servidor no Claude Code.

## Dados, privacidade e suporte

- **O que o plugin envia:** só as chamadas de ferramenta que o Claude faz ao servidor
  MCP `https://mcp.iajus.com.br/mcp`, por HTTPS e com o seu token OAuth 2.1 (a consulta e os
  parâmetros de busca). Sai da sua máquina apenas o que o seu pedido exige: a consulta e os
  filtros e, na pesquisa Lex, o contexto e as restrições que você informa. O plugin não
  instrui o Claude a enviar memória nem histórico de conversas, e `apresentar_sintese` só
  transmite um texto com a sua autorização explícita. O plugin não tem hooks, scripts nem
  servidor local: não executa comandos nem grava arquivos. Os especialistas podem ler referências e arquivos autorizados
  pela sessão com `Read`; esse acesso segue as permissões do host.
- **O que a IAJUS guarda no servidor:** nas ferramentas de consulta ao acervo (decisões,
  precedentes, normas, documentos), o texto da consulta pode ser armazenado após um filtro
  automático de dados pessoais e credenciais. Esse filtro não garante anonimização. Também
  ficam registros de uso (ferramenta, recortes como tribunal e ano, data, hora e resultado).
  Na pesquisa Lex (`pesquisa_juridica_lex` e `pesquisa_profunda_lex`) a conversa é guardada: consulta, contexto, restrições e resposta
  ficam em histórico próprio do canal MCP e plugin, separado do Studio, ligado à sua conta e
  cifrado. A conversa pode ser retomada por 7 dias a partir da criação, sem renovação, e
  continua guardada, sem descarte automático, até você apagar: pelo Studio, apagando o
  histórico inteiro (todos os canais de uma vez; apagar só um canal não alcança estas
  conversas), ou excluindo a conta.
- **Por onde o texto passa:** o texto da consulta passa por modelos de inteligência artificial e
  por provedores contratados pela IAJUS: nas buscas híbrida e semântica, para gerar o vetor de busca;
  na pesquisa Lex, para elaborar a resposta. Eles formam uma cadeia de confiança: cada um recebe só o
  necessário para prestar o serviço e tem o dever de proteger os dados. A lista deles e o que cada um
  processa estão na seção 5 da política de privacidade.
- **Política de privacidade** (LGPD): <https://iajus.com.br/privacidade>. Descreve
  categorias de dados, finalidades, retenção, subprocessadores e direitos do titular.
- **Termos de uso:** <https://iajus.com.br/termos>.
- **Suporte / contato:** <https://iajus.com.br/contato> ou <contato@iajus.com.br> (também o
  canal do DPO).
- **Editor:** Celeris Juris Tecnologia e Inteligência Jurídica LTDA - CNPJ 68.398.872/0001-93 - <https://iajus.com.br>.
- **Escopo dos dados:** use o MCP para pesquisa jurídica brasileira no corpus IAJUS
  (jurisprudência e legislação normalizadas). Não inclua dados pessoais, credenciais ou
  outros dados sensíveis em consultas. O acesso é autenticado por conta OAuth e validado
  server-side.

## Pesquisa Lex

A skill `pesquisa-juridica-lex` usa a pesquisa comum (`pesquisa_juridica_lex`) ou profunda (`pesquisa_profunda_lex`) apenas quando essas ferramentas estiverem expostas. Conserva contexto, restrições, IDs e a chave de repetição; `consultar_tarefa_lex` acompanha a tarefa profunda ou a pesquisa comum que respondeu `em_execucao`; `cancelar_tarefa_lex`, só a profunda. O painel (`abrir_painel_iajus`) é opcional e não inicia pesquisa.

### Regra comercial e resposta do servidor

A pesquisa assistida e a pesquisa profunda do Lex Agentis usam os créditos do Lex da conta, inclusive pelo MCP ou plugin, como no IAJUS Studio. Esses recursos usam os créditos, **não** o saldo de consultas das buscas diretas ao acervo.

O assistente deve respeitar a autorização e os limites devolvidos pelo servidor, sem estimar disponibilidade quando não há informação. Depois de uma recusa por limite, não repete a chamada: informa a renovação quando fornecida e pode oferecer buscas diretas ao acervo, sujeitas ao saldo de consultas e aos direitos do plano. Não as apresenta como gratuitas ou ilimitadas. Preserva a mesma chave ao retomar uma operação, sem iniciar nova pesquisa por engano.

## Quando a busca vem incompleta

O assistente diz o que veio e o que faltou, e continua a mesma busca quando a IAJUS indica que há mais resultados. Uma busca que não terminou nunca vira «não existe». Uma pesquisa Lex longa continua a mesma até terminar; não é iniciada de novo.

## Planos e limites

O plano Gratuito tem limite semanal de buscas; a pesquisa Lex usa os créditos do Lex da conta. A cobertura e os limites de cada plano estão em <https://iajus.com.br/planos>.

- **`plan_quota_exhausted`:** acabaram as buscas do plano neste período. O assistente repete a mensagem do servidor, com o momento da renovação, e não tenta de novo.
- **`plan_court_not_included`** (ou um `notice` com órgãos excluídos): a busca não cobriu os órgãos fora do plano. O assistente diz quais ficaram de fora, quando o retorno os traz, e não apresenta o resultado como cobertura deles.
