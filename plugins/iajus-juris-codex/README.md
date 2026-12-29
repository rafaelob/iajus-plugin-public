# IAJUS - plugin para OpenAI Codex (via marketplace)

## Licença

O código e as skills deste pacote são licenciados sob Apache-2.0. Consulte [`LICENSE`](LICENSE) e [`NOTICE`](NOTICE) para o escopo do pacote e os componentes excluídos.

A licença deste pacote cobre apenas os arquivos do próprio pacote. O servidor MCP IAJUS, suas APIs, as fontes e o corpus jurídico por trás dele são proprietários da Celeris Juris Tecnologia e Inteligência Jurídica LTDA e não são licenciados por este pacote. O acesso segue os planos, a autenticação, os limites e os termos IAJUS.

Plugin Codex que entrega as **6 skills** jurídicas IAJUS e conecta ao endpoint
MCP único `https://mcp.iajus.com.br/mcp` (ferramentas de pesquisa de decisões, precedentes, informativos, normas e artigos, leitura de documentos, relações, vocabulário, cobertura, fonte oficial e tramitação na Câmara dos Deputados, mais a pesquisa Lex, conforme o plano da conta). Ele cobre a mesma família
funcional do plugin Claude Code `iajus-juris`; no lugar dos subagentes, a referência
`roteiros.md` traz o passo a passo de dossiê, linha do tempo de um processo, tese, antítese
e memorial. Ambos usam o mesmo MCP remoto. Autentica por **OAuth 2.1** (login no
navegador, refresh automático): o plugin não lê chave nem variável de ambiente da sua
máquina.

## Instalação

### Pacote ZIP, sem git

1. Baixe e extraia o pacote `iajus-juris-codex` (um marketplace local pronto, com
   `.agents/plugins/marketplace.json` + `plugins/iajus-juris-codex/`).
2. Registre o marketplace local e instale o plugin:

```bash
codex plugin marketplace add ./iajus-juris-codex     # caminho local extraído
codex plugin add iajus-juris@iajus
codex mcp login iajus
```

## Login OAuth: um passo, uma vez

O `.mcp.json` declara o servidor com `oauth_resource` + `scopes` e **sem** token
estático. O Codex só abre o login sozinho quando o plugin é instalado pela interface
(`/plugins` na TUI, app ou IDE). Instalado pela linha de comando (`codex plugin add`),
o login **não** abre, nem na primeira chamada: o Codex só avisa que o servidor não fez
login. Rode uma vez:

```bash
codex mcp login iajus
```

O navegador abre em `app.iajus.com.br`. O token fica guardado no Codex e se renova
sozinho via `offline_access`. Se as ferramentas `iajus` não aparecerem ou toda chamada
voltar 401, rode o comando de novo e reinicie a sessão.

## Como liberar todas as ferramentas (autorizar por padrão)

> **Uma linha honesta:** nenhum plugin consegue liberar as ferramentas
> automaticamente no seu cliente - por segurança, a autorização é **sempre uma
> configuração local sua**. Os passos abaixo fazem isso em segundos.

### Codex

1. **Confirme a conexão.** Após instalar, garanta que o MCP `iajus` autenticou:
   pela linha de comando, rode `codex mcp login iajus` (o login não abre sozinho).
2. **Instalar não auto-aprova.** As suas configurações de aprovação do Codex
   continuam valendo depois de instalar o plugin - por isso o Codex pode pedir
   confirmação a cada chamada de ferramenta.
3. **Para evitar confirmação por chamada**, ajuste o **approval mode** do Codex
   (em `~/.codex/config.toml`). A sintaxe exata dos modos de aprovação evolui -
   consulte a doc oficial de approvals do Codex em
  <https://developers.openai.com/codex> e escolha o modo que preferir.

### ChatGPT (conector MCP)

A IAJUS conecta-se ao ChatGPT pelo conector MCP remoto no endpoint único
`https://mcp.iajus.com.br/mcp`. Autorize a conexão com OAuth 2.1; as confirmações
continuam sob controle do cliente e do usuário. O plugin não pré-aprova chamadas.

## O que o plugin configura

- **MCP remoto `iajus`** (`./.mcp.json`): streamable-HTTP em
  `https://mcp.iajus.com.br/mcp`, **OAuth 2.1** (`oauth_resource` RFC 8707 + `scopes`
  `openid email offline_access`). Forma = wrapper **`mcpServers` camelCase**,
  com o servidor `iajus` dentro dele. Nenhum token literal em disco.
- **6 skills** (`./skills/`): `pesquisar-jurisprudencia`, `consultar-legislacao`,
  `consultar-legislacao-estadual`, `corpus-status`, `verificar-citacoes` e `pesquisa-juridica-lex`. Elas cobrem
  tribunais superiores, TJs, TRFs, TRTs, TREs, Tribunais de Contas, Turmas Recursais dos
  JEFs, administrativo (CARF), informativos do STF, do STJ e do TST, boletins do TCU,
  legislação federal, estadual e municipal, panorama do corpus e conferência de citações.
  Cada ato é tratado pela sua espécie: precedente qualificado, acórdão, decisão monocrática
  e conteúdo editorial ficam separados.

> Manifesto do plugin: `.codex-plugin/plugin.json`; manifesto do marketplace:
> `.agents/plugins/marketplace.json`. OAuth keys do Codex (`oauth_resource`/`scopes`)
> e a forma de `.mcp.json` (wrapper `mcpServers` camelCase) verificadas
> na fonte do `openai/codex` (`codex-rs/codex-mcp/src/plugin_config.rs`).

## Antigravity 2.0 (Google): mesmo MCP remoto

O mesmo servidor MCP remoto também conecta no Antigravity 2.0 (IDE e CLI) pelo arquivo
compartilhado `~/.gemini/config/mcp_config.json` (o Antigravity usa a chave `serverUrl`,
não `url`, para HTTP remoto). A IAJUS autentica por **OAuth 2.1**: o Authorization Server
em `app.iajus.com.br` suporta DCR, então o login OAuth dispara sozinho e você adiciona o
servidor **sem token estático**:

```json
{ "mcpServers": { "iajus": { "serverUrl": "https://mcp.iajus.com.br/mcp" } } }
```

Salve e autentique em Settings, Customizations, Installed MCP Servers, Authenticate (uma
vez por superfície). O passo a passo completo está no README do plugin Claude irmão
(`plugins/iajus-juris/README.md`, seção Antigravity 2.0).

## Privacidade e suporte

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
- **Suporte / contato:** <contato@iajus.com.br> (também o canal do DPO).
- **Editor:** Celeris Juris Tecnologia e Inteligência Jurídica LTDA - CNPJ 68.398.872/0001-93 - <https://iajus.com.br>.
- **Escopo dos dados:** use o MCP para pesquisa jurídica brasileira no corpus IAJUS
  (jurisprudência e legislação normalizadas). Não inclua dados pessoais, credenciais ou
  outros dados sensíveis em consultas. O acesso é autenticado por conta OAuth e validado
  server-side.

## Pesquisa Lex

A skill `pesquisa-juridica-lex` usa a pesquisa comum (`pesquisa_juridica_lex`) ou profunda (`pesquisa_profunda_lex`), a pesquisa mais robusta, quando o usuário pede pesquisa completa, parecer ou comparação, cita o Lex ou aceita a oferta, e apenas quando essas ferramentas estiverem expostas. Para achar uma decisão, um precedente ou uma norma, ler um documento ou conferir uma citação, as skills usam as ferramentas diretas do acervo. Conserva contexto, restrições, IDs e a chave de repetição; `consultar_tarefa_lex` acompanha a tarefa profunda ou a pesquisa comum que respondeu `em_execucao`; `cancelar_tarefa_lex`, só a profunda. O painel (`abrir_painel_iajus`) é opcional e não inicia pesquisa.

As duas pesquisas usam os créditos do Lex da conta, os mesmos em todos os assistentes e clientes conectados à mesma conta (os do dia renovam à meia-noite; os da semana, na segunda-feira à meia-noite, horário de Brasília). Vale o que o servidor devolve em `limites` (se há créditos no dia e na semana), quando o devolve; sem `limites`, a skill não estima a disponibilidade. Ao usuário, a skill fala só em créditos, sem números de uso, limite, saldo ou preço. Depois de uma recusa por créditos a skill não repete a chamada: repete a mensagem da recusa e oferece as ferramentas de corpus, que não usam créditos.

## Quando a busca vem incompleta

O assistente diz o que veio e o que faltou, e continua a mesma busca quando a IAJUS indica que há mais resultados. Uma busca que não terminou nunca vira «não existe». Uma pesquisa Lex longa continua a mesma até terminar; não é iniciada de novo.

## Planos e limites

O plano Gratuito tem limite semanal de buscas; a pesquisa Lex usa os créditos do Lex da conta. A cobertura e os limites de cada plano estão em <https://iajus.com.br/planos>.

- **`plan_quota_exhausted`:** acabaram as buscas do plano neste período. O assistente repete a mensagem do servidor, com o momento da renovação, e não tenta de novo.
- **`plan_court_not_included`** (ou um `notice` com órgãos excluídos): a busca não cobriu os órgãos fora do plano. O assistente diz quais ficaram de fora, quando o retorno os traz, e não apresenta o resultado como cobertura deles.
