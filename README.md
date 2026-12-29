# IAJUS: jurisprudência e legislação brasileira no seu assistente de IA

O plugin **IAJUS** conecta seu assistente a decisões, precedentes qualificados, informativos, doutrina de acesso aberto e legislação federal, estadual e municipal do Brasil. Os resultados incluem links para fontes oficiais quando disponíveis e indicam os limites do acervo. Confira o teor e a vigência na fonte antes de usar uma citação.

> Para pesquisar jurisprudência de **Portugal**, consulte o [marketplace do IAJUS PT](https://github.com/rafaelob/iajus-plugin-public-pt).

## Migração de quem instalou antes da separação

Até 2026-07-23 este marketplace incluía também o plugin de Portugal. Se você adicionou o marketplace antes dessa data, remova o marketplace antigo e adicione de novo o da sua jurisdição. No Claude Code:

```text
/plugin marketplace remove iajus
/plugin marketplace add https://github.com/rafaelob/iajus-plugin-public
/plugin install iajus-juris@iajus
/plugin enable iajus-juris@iajus
/reload-plugins
```

No Codex:

```bash
codex plugin marketplace remove iajus
codex plugin marketplace add https://github.com/rafaelob/iajus-plugin-public
codex plugin add iajus-juris@iajus
codex mcp login iajus
```

Para Portugal, o repositório correto é `https://github.com/rafaelob/iajus-plugin-public-pt`.

## O que você ganha

- **Pesquisa de jurisprudência:** encontre decisões por assunto, frase exata, padrão de texto, ramo do direito ou número de processo, e súmulas, temas de repercussão geral e repetitivos pelo número ou pela matéria.
- **Cada ato pela sua espécie:** precedente qualificado, acórdão, decisão monocrática e conteúdo editorial aparecem separados. Uma decisão monocrática não é citada como acórdão.
- **Informativos:** notas do STF, do STJ e do TST e boletins de jurisprudência do TCU, que ajudam a achar a decisão.
- **Quem cita quem:** as decisões que citam um acórdão, uma norma ou um artigo, e o que um documento cita.
- **Conferência de citações:** cole uma peça ou um parecer e receba um veredito para cada citação: confirmada, divergente, desatualizada, não localizada ou não verificável.
- **Pesquisa de legislação:** consulte normas federais, estaduais e municipais e o histórico de alterações quando disponível. Confira datas e vigência na fonte oficial.
- **Leitura do texto:** abra a decisão, a norma ou o artigo, procure uma frase dentro dele e cite o trecho com o link da fonte.
- **Projetos na Câmara dos Deputados:** veja a situação e o andamento de um projeto, lidos na hora na fonte oficial. O Senado não é coberto.
- **Pesquisa Lex:** peça uma pesquisa completa, em que o Lex busca, lê e confere as fontes, e retome uma conversa anterior. Usa os créditos do Lex da conta.
- **Limites às claras:** se a busca não terminou ou há mais resultados, o assistente diz o que faltou e continua a mesma busca, sem concluir que nada existe.
- **Panorama do corpus:** quanto a base cobre por tribunal e por período, com a data da medição.
- **Skills prontas** que ensinam o assistente o método de pesquisa jurídica e **subagentes especializados**: pesquisador, precedentes vinculantes, linha do tempo de processo, legislação, conferente de citações, elaborador de tese, refutador de tese e memorialista. Claude Code e Cowork carregam `agents/*.md` quando o plugin está instalado e carregado nessas superfícies; o chat do claude.ai ignora esses arquivos ([matriz oficial da Anthropic](https://claude.com/docs/plugins/platform-support), consultada em 2026-10-09).

## Instalar

### ChatGPT

1. Abra o [app IAJUS no ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a876536e4bc81918b012c71f6887315) e adicione o plugin.
2. Entre com sua conta IAJUS na janela de autorização.
3. Em uma conversa, selecione `@IAJUS` e descreva o tema jurídico que deseja pesquisar.

### Codex

Este repositório oferece o marketplace direto para o Codex:

```bash
codex plugin marketplace add https://github.com/rafaelob/iajus-plugin-public
codex plugin add iajus-juris@iajus
codex mcp login iajus
```

### Claude Code (comandos, um de cada vez)

```text
/plugin marketplace add https://github.com/rafaelob/iajus-plugin-public
/plugin install iajus-juris@iajus
/plugin enable iajus-juris@iajus
/reload-plugins
```

O login OAuth abre no navegador na primeira conexão: entre com a sua conta IAJUS e pronto.

### claude.ai e Cowork

1. Em **Customize > Plugins > Add > Add marketplace**, informe `https://github.com/rafaelob/iajus-plugin-public` e instale o `iajus-juris`.
2. A instalação do plugin e a conexão MCP são etapas separadas. Na aba
   **Connectors**, conecte o servidor `iajus` e entre com a sua conta IAJUS no
   navegador.

### Cursor e Grok Bot (após listagem no Cursor Marketplace)

Este repositório empacota o plugin no formato Cursor (`.cursor-plugin/` + `mcp.json`) para submissão em [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish), apontando para `https://github.com/rafaelob/iajus-plugin-public`.

Depois que o plugin estiver listado:

1. **Cursor:** abra **Customize** na barra lateral, busque **IAJUS** / `iajus-juris`, instale (escopo do projeto ou do usuário) e autorize o OAuth no navegador. O servidor MCP é `https://mcp.iajus.com.br/mcp`.
2. **Grok Bot:** abra **Plugins** (ou o card **Connect** no chat), busque **IAJUS**, adicione e autorize no navegador. Confirme o plugin em **Installed**.

Este empacotamento usa Apache-2.0 para o código e as skills. Consulte `LICENSE` e `NOTICE` na raiz e nos pacotes para o escopo e as exclusões. A licença cobre apenas os arquivos dos pacotes: o servidor MCP IAJUS, suas APIs, as fontes e o corpus jurídico por trás dele são proprietários da Celeris Juris Tecnologia e Inteligência Jurídica LTDA e não são licenciados por eles. O acesso segue os planos, a autenticação, os limites e os termos IAJUS.

### Outros assistentes (conexão direta ao servidor MCP)

Assistentes que aceitam um servidor MCP por URL conectam à IAJUS sem plugin, apontando para `https://mcp.iajus.com.br/mcp` e autenticando por **OAuth 2.1** (login no navegador). Você ganha as mesmas ferramentas de pesquisa jurídica; as skills prontas (pacotes de plugin do Claude e do Codex) e os subagentes especializados do plugin descritos acima não acompanham a conexão direta.

- **Mistral (Le Chat):** Contexto → Conectores → Adicionar Conector → aba "Conector MCP personalizado" → Título `IAJUS`, Servidor `https://mcp.iajus.com.br/mcp`, Descrição `Pesquisa Jurídica`, Método de Autenticação **OAuth2.1** → Conectar → Autorizar.
- **Manus:** Plugins → Criar → "Adicionar MCP por URL" → Nome `IAJUS`, URL `https://mcp.iajus.com.br/mcp` → Salvar → no card do conector (MCP personalizado) → Conectar → login IAJUS → Autorizar.
- **Grok (SuperGrok):** no composer → menu **+** → "Adicionar conector" → "Customizado" → Nome `IAJUS`, URL `https://mcp.iajus.com.br/mcp` → "Adicionar conector" → login IAJUS → Autorizar → invocar com **@IAJUS** no composer.

## Conta e acesso

Crie a sua conta em [iajus.com.br](https://iajus.com.br). A autenticação padrão é **OAuth 2.1** (login no navegador, renovação automática): você nunca precisa colar token em arquivo. Detalhes de cada pacote estão nos READMEs de `plugins/iajus-juris` (Claude Code, claude.ai, Cowork, Grok Build e Cursor / Grok Bot, com a alternativa manual por chave no Claude Code) e `plugins/iajus-juris-codex` (Codex).

## Planos e limites

O plano Gratuito tem limite semanal de buscas; a pesquisa Lex usa os créditos do Lex da conta. A cobertura e os limites de cada plano estão em [iajus.com.br/planos](https://iajus.com.br/planos).

- Quando as buscas do plano acabam (`plan_quota_exhausted`), o assistente repete a mensagem do servidor, com o momento da renovação, e não tenta de novo.
- Para um órgão fora do plano (`plan_court_not_included`), ele diz quais ficaram de fora, quando o retorno os traz, e não apresenta a busca como cobertura deles.

## Suporte

Dúvidas ou problemas: [iajus.com.br](https://iajus.com.br) ou contato@iajus.com.br.

Política de privacidade: [iajus.com.br/privacidade](https://iajus.com.br/privacidade). Termos de uso: [iajus.com.br/termos](https://iajus.com.br/termos).
