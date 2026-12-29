# Ler uma decisão ou uma obra

ler_documento, modo texto_acordao, abre acórdão e decisão monocrática pelo unit_id (UUID) do resultado. texto_decisao, se o schema o listar, é o mesmo leitor. Despacho não é aberto.

## Ler em páginas

- parte: inteiro_teor (o padrão) ou ementa.
- offset e versao_texto: para continuar, repita com o next_offset e a versao_texto da página anterior, até next_offset nulo. Se a resposta disser que o texto mudou, recomece do zero.
- conteudo diz o que veio. Com ementa ou texto da unidade, o inteiro teor não foi servido: votos, relator e resultado se conferem na fonte oficial, pelo link devolvido.

## Procurar dentro

- consulta: frase ou termos, até 500 caracteres, sem diferença de acento, caixa ou espaço. A resposta traz trechos (inicio, fim, secao, texto, ocorrencias, motivo) e escopo, no lugar da página.
- modo_leitura, só com consulta: relevancia (o padrão) traz os k trechos mais próximos; exato conta todas as ocorrências da frase em total_ocorrencias; expressao lê consulta como expressão regular. Em exato e expressao, continue com next_offset e a mesma versao_texto.
- janela, só com consulta: contexto de cada trecho, de 200 a 4.000 caracteres (padrão 1.200).
- k, só com consulta: trechos ou ocorrências por resposta, até 50 (padrão 5 em relevancia e 20 nos outros). Valor fora da faixa é ajustado e declarado em avisos.

## Seções

secao vale com ou sem consulta e só no inteiro teor: cabecalho, ementa, relatorio, voto_relator, dispositivo, voto_vogal, voto_vencido, voto_vista, declaracao_voto, acordao, certidao_julgamento, assinatura, voto_sem_atribuicao e os nomes amplos preambulo e voto.

- voto vai do primeiro ao último voto, com o que houver entre eles; para um voto específico, use o seu nome.
- voto_sem_atribuicao é o voto cujo autor o texto não deixou identificar: não o atribua a ninguém.
- certidao_julgamento traz o resultado do julgamento.
- Seção repetida: com consulta, todas são lidas; sem consulta, a leitura pagina uma e informa os offsets das outras.
- secao_indisponivel vem com as seções achadas. Se outra servir ao pedido, peça-a. Se só houver desconhecida, diga que a seção não foi isolada; ler sem secao não comprova esse recorte.
- Decisão monocrática não tem votos, placar nem certidão: peça só as seções que a leitura listar.

## O que cada leitura prova

- relevancia só ordena trechos: não diz o papel do trecho no julgamento nem prova que algo não consta.
- Que uma frase não consta, só o exato no inteiro teor completo prova, com total_ocorrencias 0 e o aviso de que o inteiro teor não contém a frase. Com secao, a ausência vale só naquela seção.
- Com busca_status parcial ou conteudo ementa, a ausência não está provada: diga que a leitura não cobriu a decisão inteira.

## Doutrina de acesso aberto

ler_documento, modo texto_doutrina, com o documento_id do resultado. secao recebe a âncora que o resultado trouxe; titulo_secao procura pelo título e, se mais de uma servir, a resposta lista as candidatas. limite é o tamanho da página, de 1.000 a 40.000 caracteres. consulta, modo_leitura, janela e k funcionam como na decisão.
