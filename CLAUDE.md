# HASNER PONTO - PRIMER
Leia este arquivo INTEIRO antes da primeira acao de codigo, infra, banco ou git.
Ele responde "onde estou" sem auditoria. Se algo aqui divergir do vivo, o VIVO manda -
e corrija este arquivo no mesmo commit.
IDIOMA (aval IDIOMA-2611, 26/11 11:4x): painel e respostas ao Ronald em portugues, inclusive depois do compact.


## 0. LEI-AKITA (Ronald 23/09 18:xx) - NAO E CONSELHO
**Fatia que fura qualquer linha abaixo NAO FECHA.**

1. **ORIGEM, NUNCA BAND-AID.** Cura vai no sitio que e' a FONTE. "Fallback", "por enquanto",
   "acerta o caso comum", "trocar arriscaria quebrar" sao os nomes do band-aid -- ao escrever
   qualquer um deles, **PAROU**: e' derivador paralelo sobrevivendo.
2. **TESTEMUNHA LE, NAO RECALCULA.** Tela, PDF, TXT, badge, contador: leem a mesma autoridade
   (celula/juiz/folha). Nenhum leitor tem regra propria de dia, hora, soma ou classe.
   Selo: leitor com funcao propria de derivacao = VERMELHO.
3. **O CERTO VENCE O CONVENIENTE.** Custo de tempo nunca e' argumento. Se voce mesmo viu um risco,
   ele se mede ANTES; nao se oferece o atalho como opcao.
4. **LEI EXISTENTE ANTES DE CORTE NOVO.** Antes de pedir corte, grep na lapide/CLAUDE.md/docs: se a
   lei existe (celula soberana, espuria fica onde apareceu, tudo tem cadastro, falta = decidida...),
   a pergunta e' "qual leitor nao migrou", nunca "qual a regra".
5. **RED PRIMEIRO, ADVERSARIAL DEPOIS.** Cura sem teste vermelho evidenciado nao existe. Toda cura
   responde por escrito: contra-exemplo alem do caso golden? quem mais le o que mudei?
6. **BUG NO CAMINHO VEM PRIMEIRO.** Achou bug provado no meio da fatia: cura na hora, nao enfileira,
   nao devolve pergunta.
7. **UM ESCRITOR POR ESTADO, NADA EM BRANCO.** Campo de estado tem 1 escritor canonico + tripwire;
   acao critica grava usuario, antes/depois, motivo; excecao nasce como PORTA separada com trilha,
   nunca destravando a trava.
8. **ZERO NUMERO SEM MEDICAO NA FONTE.** Medir chamando a funcao REAL que o sistema usa para julgar,
   nunca replicando a logica nem lendo campo lateral. Rotulo diz o que a conta faz; contador == universo.
9. **ESCOPO DO AVAL E' LITERAL.** Aval condicional que nao fecha na condicao = **PAROU** com o numero.
   "Dinheiro nao se moveu" NAO amplia aval.
10. **CONSTRUIR EM COPIA DO HEAD, APLICAR NO COMMIT.** Nunca editar a arvore viva; a copia nasce de
    `git show HEAD:` na hora do patch.
11. **LEGIBILIDADE SITUACIONAL.** Depois da cura, um programador novo se situa sem arqueologia: um
    juiz por dominio, derivacao no nucleo, fronteira que responde "quem manda aqui".
12. **TUDO TEM CADASTRO.** Regra que varia por cliente/praca/empresa nasce como cadastro pela UI, com
    nome e leitor; chave sem leitor = VERMELHO.
13. **A REFERENCIA E A LEI, NAO O CODIGO DE HOJE.** O numero se confere contra a REGRA (CLT, CCT,
    `L-NNN`) aplicada ao cadastro e as batidas: escreve-se o CASO com a resposta da regra ANTES do
    codigo -- cadastro tal, batidas tais, o dia vale tanto --, e o codigo novo se certifica contra os
    casos e contra as PROPRIEDADES FIXAS (partes somam o total, idempotente, previsto nao depende de
    realizado, todo leitor le o mesmo numero). O caminho velho se le UMA vez, na troca, so para dizer
    quem muda de valor e quanto (L-094, L-092): medida de IMPACTO, nunca validacao -- certificar o
    novo por DIFF contra o velho e PROIBIDO, e amostra nao e prova. **L-110**.
    CASO-DE-ORIGEM (corte Ronald CASO-DE-ORIGEM-1812-0825). Toda obra nascida de BO, laudo ou caso concreto
    tem no PRONTO a linha `CASO-DE-ORIGEM: <pessoa, dia, comp> -> <resultado pela regra>`, portao ate o pouso.
    O LACO (c), toda PERGUNTA DE DESENHO e todo opus final comecam pela sonda do caso de origem na sombra:
    melhorou? Se nao melhorou, a obra se afastou do problema e, antes de mais uma volta, volta-se ao caso.
    **L-110 LITERAL PARA A TROCA DE MOTOR** (palavras dele: *"v3: portao =
    bateria de casos pela REGRA (CLT/CCT/L-NNN) verde + propriedades fixas; 'sombra no hash de hoje' e
    DIFF v2 x v3 como validacao saem do portao; o v2 e lido UMA vez na troca, para impacto por rubrica,
    e o que divergir vai com dono L-099. Se a bateria de casos nao existe, construir ela e o proximo
    passo da v3"*). O que isso MUDA, e nao e releitura: o portao da v3 deixa de ter como item
    `sombra carimbada de hoje` e `DIFF v2 x v3`; eles nao sao PROIBIDOS -- o DIFF da troca segue devido
    UMA vez como IMPACTO por rubrica, com o que divergir aberto por DONO (L-099) --, o que sai e o
    papel deles de **validar**. Lei nenhuma a mais muda: a condicao de dinheiro em competencia aberta
    e a de 18:5x, tres itens, logo abaixo na secao 7b.
    (historia: LAPIDES.md#lap-75)
   (remissao: as "tres condicoes ... logo abaixo na secao 7b" sao o DINHEIRO item 1, hoje na skill `dinheiro-e-exportacao`.)

**SELO DE CONDUTA.** Ao propor qualquer cura, escrever uma linha:
`LEI-AKITA: origem=<sitio>, testemunha=<autoridade lida>, RED=<teste>, quem-mais-le=<censo>, juizes novos=<0 ou lista com o corte>, padrao=<termo>`
Fatia sem essa linha **nao pousa**: a linha vai no corpo do commit, nao no texto do aval (`bin/tests/test_lei_akita.sh`).
**PADRAO-NA-CURA (L-123, corte Ronald 27/10 17:0x -- regra sagrada).** O norte e o desenho do `app/docs/GLOSSARIO.md` e do
`app/docs/PLANO-PADROES.md`; **nenhuma cura entra sem dizer qual PADRAO ela realiza**, e cura e a CLASSE, nunca o caso (queixa,
laudo ou BO so vira obra depois de nomeado o padrao que mostra quebrado). A linha acima ganha o campo obrigatorio
`padrao=<termo>` (termo que EXISTE num dos dois arquivos; medida/instrumento: `padrao=n/a (medida)` ou `padrao=n/a (instrumento)`).
Selo: `bin/tests/test_lei_akita.sh` (do commit que o introduziu em diante, sem retroagir). O verificador confere que o padrao
nomeado e o que o diff REALIZA (rotulo vazio = NAO POUSA). Padrao novo so por corte dele.

**PAREI-DE-LEI-NAO-DEVOLVE-TURNO** e **PAREI-SO-LEI**: ver PARADA E AUTONOMIA (7b).

**TRAVA JUIZ-NOVO (corte Ronald 24/09 10:xx).** Registrar autoridade nova em `core/juizes.py` exige a
frase `corte Ronald: juiz <nome> nasce` no CORTES.md; sem ela o selo
(`bin/tests/test_juiz_novo_tem_corte.sh`) fica VERMELHO e a fatia nao pousa. (historia: LAPIDES.md#lap-47)


## SKILLS (lei, nao consulta)
Regra de todo turno: antes de agir no assunto de um gatilho abaixo, carregar a skill (`.claude/skills/<nome>/SKILL.md`,
pela ferramenta Skill ou lendo o arquivo) e seguir o texto dela. Skill e o mesmo texto de lei que morava aqui; nenhuma
regra dela vale menos por estar la. O gatilho e o `description` do frontmatter.
- mapa-sistema -> Consultar o produto, o cliente, a arquitetura, o diagrama, os tenants, os apps Django, a topologia ou a tabela de juizes do sistema.
- front-ui -> Alterar UI, JavaScript, service worker, template base, cascas (saas_core e saas_ui) ou selo de front, ou preparar smoke de clique.
- raias-e-pouso -> Situar fatia ou marco no TICKETS, montar patch, raia ou worktree, preparar commit, push, merge, comboio, deploy, docs de marco, handoff ou compactacao.
- cura-e-selos -> Investigar, propor, construir ou verificar cura, regra, metrica, escritor, sonda ou selo; fazer esmeril, pre-verificacao, opus final ou postmortem de reprovacao.
- validacao-do-calculo -> Certificar calculo de folha pela regra e propriedades fixas, comparar numero de papel/holerite (h+min) com sonda (decimal), medir impacto ou trocar o motor v2 pelo v3.
- infra-operacional -> Operar VM, cpuset, conteiner, cascas, imagem, rebuild, shell Django, tenant_command, sombra ou ensaio.
- suite-e-pistas -> Preparar, rotear, rodar, ler ou certificar suite e selos de host (bin/suite.sh, pista 2, pista3, regua, pre-push, trava, credencial de teste).
- ponto-e-escala -> Tocar emissor ou juiz de marco/celula com teto temporal, ou pontualidade contra o dia declarado (as zonas inviolaveis de ponto e escala estao no CLAUDE.md).
- crons-e-tabuleiro -> Alterar tabuleiro, lampadas, sinais, consumidores, vigias, crons, supra_juiz ou juizes de prazo, ou executar cron e aguardar o sinal dele.
- estrutural -> Medir contratos estruturais (N/20), classificar divergencia por dono (L-099) ou avaliar rodadas e fecho do estrutural.
- cct-vigilantes-londrina -> Tocar regua CCT, AplicacaoConvencao, hora reduzida, adicional noturno 12x36 ou o lastro da CCT dos vigilantes de Londrina.
- paradas-e-avais -> Tratar pergunta de desenho, B3, decisao tecnica autonoma, PRE-APROVADO e suas ampliacoes, ou declarar juiz antes do sitio (PARADA itens 4 a 6, RAIAS item 2, aviso do hook de Stop).
- codex-e-agentes -> Chamar o Codex (wrapper, papel, sonda, construtor, vagas, lease, recibo APROVA-DIFF) ou despachar trabalho entre Codex, sonnet e opus (CODEX itens 1 e 2).
- fila-e-dossie -> Avancar a fila 1, puxar obra para vaga, abrir dossie, puxar pre-requisito ou propor instrumento, hook, wrapper, cron ou regra de pista.
- dinheiro-e-exportacao -> Mexer em leitor de dinheiro, placar S3, apply de dinheiro, competencia aberta ou exportada, GUARDA_COMPETENCIA, REGEN-EM-EXPORTADA ou TXT do Dominio.
- relato-e-pendentes -> Receber prompt, escrever RELATO, BACKLOG, PENDENTES ou FABRICANTE, registrar pausa, baixar pendente de core/juizes.py ou manter a documentacao.

## ONDE MORA CADA BLOCO (remissoes `secao N`, `PARADA item N` etc. do texto antigo)
- cabecalho do PRIMER: PRIMER/diagrama -> `mapa-sistema`; TICKETS -> `raias-e-pouso`; LEIS-UI -> `front-ui`
- secao 0 LEI-AKITA (os 13 itens, SELO DE CONDUTA, PADRAO-NA-CURA, TRAVA JUIZ-NOVO) -> este arquivo
- secao 1 O QUE E -> `mapa-sistema`
- secao 2 INFRA -> `infra-operacional` (PUBLICAR CODIGO e MERGE DE RAIA -> `raias-e-pouso`; apps -> `mapa-sistema`)
- secao 3 TESTES -> `suite-e-pistas` (UM run por vez, push conta como run -> este arquivo; Pre-push hook INSTALADO -> `raias-e-pouso`)
- secao 4 ZONAS INVIOLAVEIS -> este arquivo
- secao 4a TABULEIRO -> `crons-e-tabuleiro`; secao 4b ESTRUTURAL -> `estrutural`; secao 5 JUIZES -> `mapa-sistema`
- secao 6 CONDUTAS -> `cura-e-selos`; nela: LER ANTES DE AFIRMAR, ZONA INVIOLAVEL (POST em prod) e BANCO SOMBRA ->
  este arquivo; TETO TEMPORAL -> `ponto-e-escala`; GIT -> este arquivo (bloco DE TODO PROMPT); PATCH -> `raias-e-pouso`; SHELL e Rebuild -> `infra-operacional`;
  FRONT -> `front-ui`; h+min -> `validacao-do-calculo`; GATE TEMPORAL -> `crons-e-tabuleiro`
- secao 6b CCT -> `cct-vigilantes-londrina`; secao 7 CRON -> `crons-e-tabuleiro`
- 7b PRINCIPIO -> este arquivo (de "VIRA AVISO" ao fim -> `paradas-e-avais`)
- 7b PARADA E AUTONOMIA: cabecalho e itens 1-3 -> este arquivo; 4-6 -> `paradas-e-avais`; 7 -> `fila-e-dossie`; 8 -> `raias-e-pouso`
- 7b RAIAS E POUSO: cabecalho, 1, 4, 5, 7 -> `raias-e-pouso`; 2 -> `paradas-e-avais`; 3 AGENTES -> este arquivo; 6 -> `cura-e-selos`
- 7b CODEX: 1 -> `codex-e-agentes`; 2 (DESPACHO) -> este arquivo, bloco DE TODO PROMPT (VAGA-NUNCA-OCIOSA -> `fila-e-dossie`); 3-6 e MODO-COMUM -> `cura-e-selos`
- 7b DOSSIE-ANTES-DO-CONSTRUTOR, DEPENDENCIA-PUXA, CONTRATO-DE-INSTRUMENTO -> `fila-e-dossie`
- 7b PLACAR-DA-S3-CONTA-EXERCICIO e DINHEIRO 1-3 -> `dinheiro-e-exportacao`; DINHEIRO 4 -> `validacao-do-calculo`; DINHEIRO 5 -> `raias-e-pouso`
- 7b PONTUALIDADE -> `ponto-e-escala`; RELATO 1 -> este arquivo (bloco DE TODO PROMPT), 2-5 -> `relato-e-pendentes`; RELATO 6 (prazo) -> `crons-e-tabuleiro`
- CLAUSULA PETREA (quem constroi a petrea, e desde quando) -> este arquivo; a LISTA mora so no wrapper (JUIZ-FECHADA + tags, aval 0412-0045)
- secao 8 MANUTENCAO -> este arquivo; Camada 2 e o `holerite` de 04/09 -> `app/docs/LAPIDES.md` (ponteiros do CLAUDE-MD-ENXUTO-2)

## 4. ZONAS INVIOLAVEIS
- ponto/motor_calculo_v2.py: so com aval explicito do Ronald.
- A LEI: batida de chao NUNCA e barrada em runtime. Chokepoint unico de escrita =
  ponto/registro_batida.py. Motor NUNCA fabrica batida.
- Chave de match SEMPRE CPF ou nome completo. NUNCA matricula.
- Timestamps em UTC no banco; apresentar UTC-3. Toda sonda de batida imprime
  timezone.localtime, nunca o timestamp cru.
- A GRADE e fonte unica de previsto (S133). Existindo fonte, e proibido derivar em paralelo.
- CELULA-DIA (escala/models.py::CelulaDia): dia+marcos como DADO com dna congelado
  (irretroativo, com UMA excecao formal: `regenerar_celulas_vinculo` reescreve o
  passado ERRADO POR CADASTRO, e a celula DENUNCIA isso em `regenerada_em`/`regeneracoes`/`dna_anterior`;
  historia: LAPIDES.md#lap-76). Escala/template = GERADOR, so alcanca o futuro. Fontes:
  EC.eh_dia_trabalho e EC.marcos_do_dia LEEM a celula (fallback aritmetico/template).
  P13: unico escritor automatico = gerar_celulas; edicao humana = origem='editada'.
  MOTOR_calculo_v2 le DNA via EC.marcos_do_dia (fallback template).
- Universo de apuracao = ponto/turnos.py::batidas_apuraveis (exclui retratada_em).
  TRIPWIRE (historia: LAPIDES.md#lap-63): `ponto/tests/test_tripwire_b5j_universo_de_apuracao.py` pergunta, por AST
  e COM APELIDO, se toda FUNCAO que chama `parear_turnos` monta o seu universo pela porta, por `retratada_em`
  explicito ou por lookup de chave -- allowlist ZERO, catraca de 8 copiadores a mao que nao cresce. NAO VARRE
  (documental): universo recebido por PARAMETRO (2 sitios declarados no selo) e caminho de apuracao que nao passa pelo pareador.
  O vizinho `ponto/tests/test_tripwire_bocais_apuracao.py` responde OUTRA pergunta (6 arquivos NOMEADOS, regex,
  allowlist de CONTAGEM).
  EXIBICAO de marcacao le o cru por lei (Portaria 671).

## UM RUN POR BANCO (da secao 3; o resto da secao em `suite-e-pistas`)
UM run por vez no juliani_db_test - push conta como run; colisao gera errors falsos. Quem segura:
`bin/trava_teste.sh --quem`. E ele responde CHAMADOR, nao pista: `livre` quer dizer "ninguem pediu a
vez", nunca "nao ha suite rodando" (historia: LAPIDES.md#lap-03).
VOLTA DO MEIO (aval TRAVA-MENOS-FILA-COM-SELO 11/11, linha restaurada pelo VOLTA-DO-MEIO-1212-0032): todo recorte de obra
roda `bin/volta_intermediaria.sh <wt> <base> <saida>` (ruff dos .py tocados + import dentro de funcao por `bin/import_tardio_contra_o_ar.py` + `bin/suite.sh --volta`; a bateria de
selos de host so entra se o diff toca `bin/`, `.claude/`, `CLAUDE.md` ou `app/docs/`, SELO-SO-QUANDO-MUDA-1212-0840)
ANTES do verificador e da inteira; vermelho volta ao construtor sem gastar verificador, e o log da volta vai ao RELATO.
Nao nasce script novo nem muda a volta: so se usa (rito da suite e da inteira em `suite-e-pistas`).

## CONDUTAS DE TODO TURNO (da secao 6: ler antes de afirmar, escrita em prod, banco sombra; o resto em `cura-e-selos`)
- LER ANTES DE AFIRMAR: grep/sed/cat ao vivo, resposta com arquivo:linha.
- ZONA INVIOLAVEL (incidente 27/08): POST em porta HTTP de prod (Client em /responder/, /validar-inline/, /bater/...) E ESCRITA. Smoke de porta so (1) em banco lateral juliani_ref_* DENTRO do sombra_db, nunca saas_hasner; (2) em atomic() com raise; (3) contagem antes/depois na 1a rodada, 1 caso. Client() grava ip=127.0.0.1 no LogAuditoria.
- BANCO SOMBRA (E2): so `bin/sombra.sh --refazer`, nunca scripts/restore_tenant.sh; SOMBRA-INCREMENTAL por `--incremental`, e `--cobre INI FIM` guarda o DIFF de folha; settings `config.settings.sombra`, container sem rede. SOMBRA-MASCARA-2 apaga a GEO: cron de geo se mede em PROD em dry, nunca na sombra. Dado pessoal: nao exportar.

## 7b. MODO DE TRABALHO (regras de conduta -- vivem AQUI, nao se repetem em prompt)
PRINCIPIO (SIMPLIFICA-V3-2211-1726, emendado pelo corte Ronald EMENDA-V3-1212-2015; historia: LAPIDES.md#lap-73). Manda sobre toda regra abaixo.
  CLASSIFICACAO PADRAO: todo diff que toca `ponto/`, `folha/`, fechamento, celula, export ou holerite e MAO UNICA; mao dupla so fora desses caminhos
  (juiz unico `bin/mao_unica.py::mao_unica`, com motor, migrations e apagar arquivo que prod usa; diff ilegivel = mao unica).
  A classificacao por caminho rege o rito proporcional e a aplicacao do B3 no merge, nos termos da PARADA 4.
  O bloqueio do pouso se julga por achado. Bloqueia o achado que grava dinheiro errado, mexe em competencia exportada,
  corrompe ou mistura dado em silencio ou nao tem volta. Bloqueiam a regressao criada pela volta, o bug provado no caminho
  da fatia e a entrega obrigatoria ou o PRONTO da fatia nao cumpridos (L-096 e L-114 quando couberem).
  Para este portao, o corte define a prova da LEI-AKITA 6 como reproducao por porta de producao ou por dado real.
  Reproducao so em memoria, com ausencia de produtor nas portas de producao pertinentes demonstrada, segue o destino do saldo.
  Duvida bloqueia.
  Orfao deixado pela volta sai no mesmo commit pela L-111. Achado fora do marco segue o ESMERIL. CADASTRO e BATIDA vao
  a lista do admin pela L-099. So saldo elegivel de ESTRUTURA vira fatia da mesma obra, com nome canonico e fatia k/N no
  registro. Satisfeitos os demais portoes, a obra pousa com a lista do que falta. A rede e `bin/deploy.sh` + `git revert`.
  FICA: nucleo da LEI-AKITA (origem, RED primeiro, escopo literal, construir em copia), DINHEIRO, exportada, zonas
  inviolaveis, os `!`, um run por banco, suite verde antes de todo pouso, deploy so pelo `bin/deploy.sh`. PROPORCIONAL:
  revisao do Codex, opus final, mutante e censo obrigatorios em mao unica, concorrencia, schema ou multi-tenant; nos demais,
  a criterio.
  MENOS-E-MAIS (corte Ronald MENOS-E-MAIS-1112-1615 item 2, filho da SIMPLIFICA-2211-1040): hemorragia mental e tecnicismo
  de codigo sao proibidos. Caso de cadastro ou casuismo de lei se resolve com TRAVA NA ORIGEM (validacao de cadastro) e
  aviso simples, nunca com mecanismo novo no motor, no fechamento ou na fila de pautas; mecanismo novo para casuismo so com
  `corte Ronald` e com o custo escrito. Toda decisao do Codex por LACO (PARADA 3, LEI-PELO-CODEX item (c)) e todo contrato
  de obra conferem este ponto ANTES de construir. 1o caso: INTERVALO-ABAIXO-DO-MINIMO-1112-0912 (pautas -> validacao no
  TipoEscala + lista unica ao DP).
PARADA E AUTONOMIA (funde PAREI-DE-LEI-NAO-DEVOLVE-TURNO, PAREI-SO-LEI, AUTONOMIA-DE-CODIGO, ACELERAR-PELA-LEI (1)(3),
  CURA-MAIS-RESTRITIVA e a parada da DINHEIRO-EM-COMPETENCIA-ABERTA; forma viva `bin/hook_stop_fila1.py` e `bin/disjuntor.py`). Apelidos: ESPERA-SEM-TURNO (1), PRE-APROVADOS, REPROVA-E-DESENHO (4; `bin/disjuntor.py` B3,
  `linhas_libera_b3`, selo `bin/tests/test_disjuntor.sh`; AVISO: trilha `logs/hook_stop_fila1.log`, selo
  `bin/tests/test_hook_parei_so_lei.sh`). LAPIDES.md#lap-45 LAPIDES.md#lap-46
  LAPIDES.md#lap-17 LAPIDES.md#lap-16 LAPIDES.md#lap-11 LAPIDES.md#lap-49. AUTONOMIA-DE-CODIGO (historia: LAPIDES.md#lap-77): a frase do item
  5 vai ao CORTES.md citando este aval; vale fora de S-BATIDA/S-ESCALA (CORTES-DOS-CONTRATOS item 4).
  1. PARADA tem nome no topo do RELATO: `PAREI: ! <trava> | espera <quem>` (prefixo `PAREI:`; o `PAREI !` estaciona SO a obra dele, como a `lei:` ja faz: a sessao segue despachando as demais e acorda a obra quando o `!` chega (linha `RESPONDIDA por`); por esse `PAREI` o turno so volta quando nenhuma obra sobra despachavel e ao menos uma esta em `!`; o que exige `!` (item 2) continua exigindo; `PAREI: ! CLEAR` e `PAREI: ! COTA` ficam fora desse estacionamento, e cada uma so libera o turno pela porta propria dela no Stop; aval DUAS-PARADAS-0512-1630 item 3, juiz `bin/hook_stop_fila1.py::_estacionadas`, que o Stop e o `rc_sem_colher` perguntam; o TOPO e o bloco `hook_stop_fila1.bloco_do_topo` (gerador unico `linhas_do_topo`) e ACABA na 1a secao `## ` ou no 2o `# RELATO`, nunca em linha de diario `- HH:MM`: abaixo disso e historia, e `PAREI:`/`lei:` de la nao estacionam; acima, toda `lei:` e todo `PAREI !` que nao seja CLEAR nem COTA nem cite SONDA (a obra se le antes do 1o `|`), sem `RESPONDIDA por`, estaciona a obra andavel que nomeia, inclusive a escrita no diario de dias anteriores -- com o RELATO sem `# RELATO` no inicio o bloco vai ate a 1a `## ` e inclui o diario, e `lei:` antiga ainda nele estaciona a obra dela (sai de `_despachaveis`, a OBRA OCIOSA cala) ate ser RESPONDIDA ou sair do topo) ou `ESPERANDO:
     <produtor> | pid=N | arquivo=<c>`, produtor vivo. Trava sem nome nao e trava; fila pendente so AVISA.
  2. O QUE EXIGE `!` (NUNCA pre-aprovado, e so dele): tocar o GRAVADO de competencia EXPORTADA; dado de ESCALA ou VINCULO
     (inclusive retroativo); apagar ou voltar ao HEAD arquivo que PROD usa; regra de negocio fora do pedido; qualquer
     atalho (fallback, pular teste, SKIP_TESTS); `ponto/motor_calculo_v2.py` (secao 4). "Dinheiro nao se moveu" nao amplia
     aval; escopo do aval e literal (LEI-AKITA 9).
  3. PERGUNTA DE LEI NAO DEVOLVE TURNO. Falta lei, predicado novo de juiz ou duas candidatas: linha `lei: <a que falta>` no
     TOPO do RELATO COM NUMEROS, e a esteira SEGUE o proximo item da ORDEM VIVA que nao depende dela; a resposta entra quando
     vier. Ate 20/20 o Code nao numera nem propoe lei nova por iniciativa propria: lei nova so nasce de CORTE LITERAL dele
     (L-117). Se uma lei do desenho ESCRITA ja responde (celula soberana/lampada 4a, juiz unico, escritor unico, exportada =
     Pauta DP sem tocar o gravado), nao espera: `DECIDIDO PELA LEI <L-NNN ou secao>: <opcao> | contestavel`, reversao antes e
     prova depois.
     LEI-SO-QUANDO-NOVA-2611 (aval 26/11 10:4x; PARADA itens 3 e 5, LEI-AKITA 4): pergunta de lei so sobe se (a) cada lei
     candidata (L-NNN, CORTES, contrato da obra, celula soberana, juiz unico, escritor unico, lampada 4a) foi lida e citada
     como "nao responde porque <x>"; (b) nao e definicao tecnica (significado de chave, aceite, encaixe), que e PARADA 5.
     Respondida por lei escrita = `DECIDIDO PELA LEI` e segue. Dossie com "[nao verificado]" nao vira pergunta sem essa
     leitura. Medida no RELATO por dossie: perguntas subidas x perguntas que eram lei nova. PROIBIDO lei nova sem corte (L-117).
     LEI-PELO-CODEX (LEI-PELO-CODEX-1112-0120, AVAL-DO-CHAT-VIRA-PERGUNTA-1112-0745 e LACO-PARA-SOZINHO-1112-0750, este
     ultimo `corte Ronald`): (a) antes de subir pergunta de lei, o Code registra `DESPACHO <id>` no RELATO, despacha
     Codex leitura (CODEX item 2) para responder pela lei viva (LEIS.md, CORTES.md e BACKLOG.md, com arquivo:linha),
     usando os laudos como subsidio para os fatos do caso, confere as referencias citadas e aplica a resposta; (b) aval
     do chat que decide ORDEM (quem vai primeiro, quem segura, quem refaz copia sobre quem) ou ESCOPO (o que cada obra
     escreve ou deixa de escrever) entra so como hipotese nesse rito, com decisao pela lei viva e pelos laudos, salvo
     texto que diga `corte Ronald` (decisao do proprio Ronald) ou `!` dele, que valem como ordem nos seus limites; o
     Code decide o encaixe tecnico pela ORDEM VIVA e pelas dependencias de codigo e registra no RELATO (PARADA 5); (c)
     na colheita de todo verificador, se o arquivo do `onde:` da primeira linha `RESUMO` for o mesmo do verificador
     anterior da mesma obra e a contagem de bloqueios nao tiver caido, ou se os mesmos testes falharem na suite inteira
     em duas voltas seguidas da mesma obra (LACO-SUITE-1112-0820, `corte Ronald`), o Code despacha ali mesmo Codex leitura pelo
     mesmo rito para decidir pela lei viva e pelos laudos, nos limites da ENTRADA-DE-OBRA item (5), e a obra fica
     sem construtor novo ate o Code conferir e aplicar a decisao e registrar uma linha no RELATO por disparo; arquivo ou
     contagem sem prova em qualquer dos dois laudos fica `[nao verificado]` e nao dispara o gatilho por arquivo.
     Dispara tambem por CLASSE (corte Ronald ENTRADA-E-LACO-POR-CLASSE-1912-1600): na colheita de verificador
     com bloqueio, se o anterior da mesma obra tambem bloqueou, o Code despacha Codex leitura para comparar
     os dois laudos e responder "mesma classe? sim/nao",
     com o trecho de cada laudo; sim = mesmo rito antes de qualquer construtor novo, mesmo com arquivo diferente.
     Uma linha no RELATO por disparo; os gatilhos por arquivo e o da suite seguem como estao.
     O gatilho por CLASSE vale ja para toda obra viva, na proxima colheita de verificador dela.
     Toda decisao do LACO responde antes a pergunta (2) da ENTRADA-DE-OBRA.
     Abaixo do limite ali escrito, reduz a lista ao DP ou aviso. Vale tambem para obra aberta antes de 11/12
     que nunca passou pela ENTRADA-DE-OBRA, na proxima colheita dela.
     Dentro do teto escrito no contrato, o LACO decide pela lei viva e pelos laudos entre continuar, reduzir
     escopo ou redesenhar. Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar pela
     saida do item (3) da ENTRADA-DE-OBRA. A condicao usa a colheita existente, sem script, instrumento
     ou juiz novo. Registro: lei escrita que responde = `DECIDIDO PELA LEI <L-NNN ou
     secao>: <opcao> | contestavel` (PARADA 3); decisao tecnica = PARADA 5; pergunta de lei so sobe ao Ronald em lacuna
     real (PARADA 3: `lei:` no topo do RELATO com numeros, cada candidata lida e citada com o motivo de nao responder,
     duas opcoes e o custo de cada); pergunta de desenho e liberacoes do B3 seguem a PARADA 4. O Codex confere os avais
     0745 e 0750 contra o CLAUDE.md e o LEIS.md vivos; divergencia respondida pela lei escrita se corrige e se registra,
     sem voltar ao chat. Quando o AVAL-CONFERIDO for exigivel, antes de abrir construtor o texto corrigido exige
     reconferencia verde com prova da chamada real do Codex pelo wrapper e recibo valido pelo escritor existente
     (`bin/disjuntor.py --grava-confere`), ou dispensa literal do Ronald. Vale o escopo literal da LEI-AKITA 9 (aval
     condicional que nao fecha na condicao = `PAROU` com o numero); os atos da PARADA 2 exigem `!` do Ronald. O 0120
     proibe ampliar lei sem lacuna provada e tocar competencia exportada. Pela L-117, ate `contratos_estruturais` chegar
     a 20/20 o Code nao numera nem propoe lei nova por iniciativa propria e lei nova so nasce de corte literal do
     Ronald. Na implantacao, o 0750 dispara ja para ORACULO-E6-43-DEFEITOS (`verif_c36` e `verif_c37`,
     `test_oraculo_r1_c33.py`, 2 e 2), e a primeira vaga de opus vai ao nucleo AVAL-CONFERIDO pelo 0120. Pronto do
     registro inicial = esta linha no CLAUDE.md em commit e uma linha de conclusao no RELATO. A fila independente segue;
     PAREI so em lei ou `!`.

     LACO-MEDE-IMPACTO (corte Ronald LACO-MEDE-IMPACTO-1712-1530): antes de decidir o LACO e na proxima colheita de obra
     aberta antes de 11/12 que nunca passou pela ENTRADA-DE-OBRA, o Codex responde a pergunta (2) pela funcao real, em
     colabs e minutos por competencia. Abaixo de 10 colabs e sem dinheiro errado ja exportado, reduz o escopo a lista ao
     DP ou aviso, respeitados a MENOS-E-MAIS, os bloqueios e portoes vigentes; nos demais casos, segue o rito atual.

     ENTRADA-DE-OBRA (corte Ronald ENTRADA-DE-OBRA-1112-1620, complemento da MENOS-E-MAIS do PRINCIPIO,
     emendado por LACO-MEDE-IMPACTO-1712-1530, FOLHA-ESTRATIFICA-1712-1845,
     ENTRADA-E-LACO-POR-CLASSE-1912-1600 e ENTRADA-COM-APETITE-V2-2012-1905):
     nenhuma obra nova abre -- inclusive a que nasce de aval do chat, BO ou LACO --
     sem o Codex responder, com arquivo:linha:
     (1) JA FAZ OU E PRODUCAO? Se o caso e cadastro, decisao do admin ou pendencia
     do DP, e o sistema nao erra para a classe, nao e obra.
     Se o sistema ja calcula certo, nao e obra: vira aviso ou cadastro.
     (2) QUANTO AFETA? Colabs e dias medidos pela funcao real, e minutos por comp.
     FOLHA-ESTRATIFICA (corte Ronald FOLHA-ESTRATIFICA-1712-1845).
     A resposta e por estratificacao: afetados pelo rotulo do juiz real; filtro so
     com atributo de causa (nunca id de colab); filtro testado no universo inteiro
     da comp ate falso positivo e falso negativo zerados, e conferido na comp
     anterior sem ajuste. Vale para toda abertura, LACO e BO. Abaixo de 10 colabs
     e sem dinheiro errado ja exportado, vira correcao de cadastro ou lista ao DP, nao obra.
     (3) CABE EM SAIDA QUE JA EXISTE? Lista ao DP, porta do admin, validacao de
     cadastro, aviso simples ou caso na bateria do motor v3; cabendo, e isso.
     Se validacao de cadastro ou aviso simples resolvem, e isso, nunca mecanismo.
     (4) DEPENDE DE JUIZ EM OBRA? A obra muda ou consome juiz, celula ou entrada
     de juiz que outra obra viva ainda esta unificando? Se sim, nao abre:
     vira fatia k/N da dona.
     A pergunta (4) vale ja tambem para toda obra viva, na proxima colheita de verificador dela.
     (5) APETITE: toda obra nasce com o teto escrito no contrato (quantas fatias
     ou voltas ela vale); sem teto escrito, nao abre. Dentro do teto, o LACO
     decide pela lei viva entre continuar, reduzir escopo ou redesenhar.
     Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar
     pela saida do item (3), sujeitos ao PRINCIPIO e a PARADA 2.
     Passou pelas perguntas = obra; senao, registra a saida no RELATO e no
     BACKLOG e fecha a entrada como obra independente.
     (6) Vale ja: toda obra de produto com passo na esteira (construtor, recorte,
     volta ou verificador) nas ultimas 24 h, esteja ou nao na raia PRODUTO,
     passa uma vez pelos itens (1), (3) e (5) na proxima colheita de verificador
     dela, a comecar pela O50-CELULA-APOS-DESLIGAMENTO. Obra aberta sem passo
     nas 24 h passa pelas perguntas quando ganhar vaga. Uma linha no RELATO
     por obra revista, com o teto e o destino. (historia: LAPIDES.md#lap-83)
  (itens 4 a 8 da PARADA: `paradas-e-avais`, `fila-e-dossie` e `raias-e-pouso`)

RAIAS E POUSO, item 3 (cabecalho e demais itens em `raias-e-pouso` e `paradas-e-avais`):
  3. AGENTES (AGENTE-NO-MODELO-NA-FONTE, aval 26/11 v6; recusa no hook `bin/disjuntor.py::agente_nega`, instrumento,
     nao juiz de dominio; selo `bin/tests/test_agente_no_modelo.sh`). Agente nasce para CONSTRUIR ou VERIFICAR e termina quando entrega; o pedido
     declara a linha `PAPEL: construir` ou `PAPEL: verificar` (a LEITURA FINAL do verificador vale como verificar) e passa
     `model` explicito igual ao da sessao (o agente com `model: inherit`, o verificador, pode omitir). Construtor opus so
     com copia `wt-*` e linha `ARQUIVOS:` que toque models em pacote (models/), crons.py, .git* ou o residual da lista fechada de bin/ (JUIZ-FECHADA, do_opus) (CODEX item 2): ao menos um caminho da linha casa a
     regex de uma dessas tags do wrapper ou o do_opus do JUIZ-FECHADA dele (executado do texto do wrapper; selo novo ainda inexistente nao abre), e models/ e todo caminho com um segmento models/ em qualquer nivel, inclusive sob
     templates/ (models.py nao abre). Leitura, censo,
     sonda e espera em subagente sao recusadas: use bin/codex_pergunta.sh (excecao: CODEX item 2). Entrega dependente de
     suite = comando + caminho do log. Agente ocioso ou relendo log de obra fechada e encerrado no ato. ESPERA DA SESSAO =
     UMA so, que acorda pelo VEREDITO do juiz unico `bin/rc_sem_colher.py` (rc 3 = listou RC SEM COLHER, RC SEM PROXIMA, OBRA PARADA ou OBRA OCIOSA), perguntado uma vez
     ao comecar; no laco, pergunta ao juiz a cada 5 s (o sleep, mais o tempo da pergunta) enquanto existir `.rc` de `logs/`
     com ctime depois da marca (recuada 180 s) -- um so rc assim faz TODA volta perguntar de novo, ate 60 em 5 min --; sai
     quando o juiz responde != 0 ou no teto, o que vier antes (rc 3 acorda; rc 1 = defeito da RAIAS (AUSENTE/ILEGIVEL/VELHAS, com as listas que nao dependem dela) ou erro de leitura/argumento, sai com erro) -- e nao mais no PRIMEIRO rc novo de QUALQUER obra viva (TRES-B-0312-2400;
     historia: LAPIDES.md#lap-74). O juiz e o
     criterio do RC SEM COLHER do vercodex: por obra, o rc mais novo NAO colhido -- colhido = arquivo dela escrito depois,
     marca `colhido|superado <OBRA> <rc> (HH:MM` do mtime do rc numa linha `- HH:MM` do RELATO, ou rc consumido ou a
     consumir pela ACORDA (`logs/acorda/disparos.tsv`, teto 180 s); a marca vale por rc, rc de obra encerrada ganha UMA
     linha `superado`; V6-LISTA-ORFAS-2611-2055. Ao comecar, o juiz ja conta todo rc que ninguem colheu; ao acordar, colhe
     tudo o que chegou e despacha vaga livre (Codex e pista 2) antes de
     esperar de novo. Espera por alvo unico proibida (laco sobre um resultado de obra -- `.rc`, `.r`, `.log`, vercodex,
     `pista estado` --, `ssh pista espera` sem `> arquivo`; o recibo `ssh pista espera <id> > arquivo` do
     `bin/pista_certifica.sh` e coleta, e o arquivo de sinal de cron das secoes 2 e 6 nao e obra): a forma, num so comando
     da raiz do repo, e `bin/disjuntor.py::ESPERA_UNICA` (`M=$(mktemp); touch -d @$(( $(date +%s) - 180 )) $M; python3 bin/rc_sem_colher.py; r=$?; [ $r = 0 ] && { timeout 300 bash -c "until find logs -mindepth 2 -name '*.rc' -cnewer $M | grep -q . && { python3 bin/rc_sem_colher.py; s=\$?; [ \$s != 0 ]; }; do /usr/bin/sleep 5; done; exit \$s"; t=$?; [ $t = 3 -o $t = 124 ] || r=$t; }; [ $r = 0 -o $r = 3 ]`),
     com teto de 5 min por espera, recusa em `espera_nega`. Nunca polling por turno: o 3o comando de consulta de estado do
     mesmo alvo em 10 min e recusado com "faca uma espera bloqueante" (`bin/disjuntor.py::polling_nega`; contam
     tail/cat/ls/grep de `.rc`/`.log`, vercodex e `ssh pista estado`).

## DE TODO PROMPT (valem em todo turno, sem assunto; historia: LAPIDES.md#lap-79)
RELATO item 1 (L-010 PROMPT-NAO-SE-REPETE; os itens 2-5 em `relato-e-pendentes`):
  1. PROMPT recebido = linha em `app/docs/PROMPTS.md`; titulo repetido = resposta em UMA linha ("ja recebido HH:MM, estado X,
     onde Y"), nada refeito (contador `prompts_repetidos`); prompt que pede obra vira item no bloco OBRAS do BACKLOG no mesmo
     turno -- sem item, nao foi recebido.
CODEX item 2 (os itens 1, 3-6 em `codex-e-agentes` e `cura-e-selos`; VAGA-NUNCA-OCIOSA em `fila-e-dossie`):
  2. DESPACHO. Todo aval, laudo ou BO e DECOMPOSTO antes de qualquer trabalho, 1 linha no RELATO:
     `DESPACHO <id>: a,b -> Codex | c -> sonnet | d -> opus`. CODEX (primeiro, sempre) = leitura de codigo, rastrear classe,
     censo pela regra, quem-mais-le, autopsia de escritor/leitor, contra-exemplo, sonda de prod (contagem, censo de frota,
     caso de colab, conferencia de laudo), pre-verificacao de diff, leitura de LOG, casos RED (descritos; e escritos pelo construtor, CODEX-FAZ-TUDO-2811-1735) e briefs. Codex construtor e o
     PADRAO para todo app/ e bin/ que bin/codex_pergunta.sh permite -- codigo e teste/RED (rito RED-CERTO) --; na PETREA, quem constroi e a
     CLAUSULA PETREA que diz; o OPUS (modelo da sessao) constroi `app/config/crons.py` e todo caminho com um segmento `models/` em qualquer nivel (models.py nao); `bin/` comum e migration
     sao do Codex construtor (CODEX-FAZ-TUDO-WRAPPER-2); fora disso, so verifica e carimba (a leitura final). Vale a guarda viva
     (codex_pergunta.sh::_INVENTARIO_PY: models em pacote (models/), crons.py, .git* e o RESIDUAL da LISTA FECHADA de bin/ (JUIZ-FECHADA, do_opus) -- tags da lista PROIBIDOS do
     `_INVENTARIO_PY`, `bin/disjuntor.py::OPUS_CONSTROI_TAGS`, mais `bin/disjuntor.py::juiz_fechada`): o construtor opus abre so com copia `wt-*` e ao menos um
     caminho da linha `ARQUIVOS:` que case a regex de uma dessas tags ou o do_opus do JUIZ-FECHADA, lidos do wrapper. SONNET em
     subagente SO para leitura, censo ou sonda com rc LIMITE (75) ou falha do Codex: `model: sonnet`, `PAPEL: <papel>`, a
     obra no pedido e a linha `DESPACHO <obra>: ... -> sonnet` citando rc 75 ou falha do Codex no RELATO; espera em
     subagente nunca. Sessao principal nao faz sonda, DIFF de leitura nem contagem inline. Construtor que acha divergencia
     ("por que X difere") investiga no maximo 10 min, despacha e segue construindo ou espera em shell de fundo. Itens
     independentes saem em paralelo ate o teto 6 -- teto so MEDIDO (CPU/load da VM e /health/ do saas_core na rajada).
CONDUTA GIT (da secao 6; PATCH segue em `raias-e-pouso`):
- GIT: add por PATH, nunca -A; commit na hora; nunca 2 push simultaneos; pull/reset/checkout/restore so com tar e proposito; nao commitar sem ok. O push do fabricante (`[ASSINATURA-EC-P256]`, `TICKETS: ... lote`) e dele: `git fetch` e olhar antes de empurrar.

## CLAUSULA PETREA (cortes PETREA-CODEX-1212-0945 e PETREA-CODEX-JA-1212-0950; SUBSTITUI o CODEX-FAZ-TUDO-PETREA-0412-0045, que ja substituia o CODEX-FAZ-TUDO-PETREA-0412-0025; obra de origem CODEX-FAZ-TUDO-PETREA; historia: LAPIDES.md#lap-78)
A PETREA mora SO no wrapper, fonte unica (nao se copia aqui, NAO nasce segunda lista): o bloco JUIZ-FECHADA de
`bin/codex_pergunta.sh` (lido tambem por `bin/mao_unica.py::juiz_fechada`): a funcao `petrea` = a lista, os selos que a nomeiam,
`CLAUDE.md`, `.claude/` e `.git*`; a funcao `do_opus` = o que dela segue fechado ao Codex.
QUEM CONSTROI: em obra de petrea ABERTA DEPOIS do 0950, o Codex constroi `CLAUDE.md`, `.claude/`, os itens da JUIZ-FECHADA menos
`bin/deploy.sh` e `bin/raspar_publico.py`, e os selos dos itens entregues, inclusive o misto; nessa parte o opus so CONFERE. Os dois
excluidos, os selos que so nomeiam eles (basta um dos lados, a base ou a copia, ser so residual) e `.git*` ficam fora do Codex: o opus constroi, sem esperar o pouso da mudanca do wrapper e do disjuntor. Obra de petrea aberta ANTES, entre elas DIETA-CODEX e
HOOK-STOP-9G, termina no rito antigo (opus constroi).
RITO: todo diff que toca a petrea e MAO UNICA, com opus final completo e `APROVA-DIFF` antes do merge (`bin/mao_unica.py::mao_unica` e a
porta do merge o cobram, lidos do HEAD de antes do merge, nunca da arvore candidata). O Codex NAO altera a
JUIZ-FECHADA nem os PROIBIDOS do `_INVENTARIO_PY` sem esse rito.
VIGENCIA: este texto vale JA. O wrapper e o disjuntor o cumprem desde o pouso desta mudanca (selo
`bin/tests/test_wrapper2_lista_fechada.sh`): a parte entregue ao Codex em obra nova nao espera mais esse pre-requisito (DEPENDENCIA-PUXA).
Fora da petrea nada muda: opus final onde o PRINCIPIO o exige (mao unica, concorrencia, schema ou multi-tenant); nos demais casos a
mao dupla homologa pela evidencia (RED-CERTO + mutantes + inteira + verificador Codex).

## 8. MANUTENCAO DESTE ARQUIVO
Atualizar quando mudar: infra, comando de teste, juiz, zona inviolavel ou cron.
NAO atualizar por feature. Compacto e a funcao.
O conteudo deste arquivo e das skills (`.claude/skills/*/SKILL.md`) e UM texto de lei: a regra que vale todo turno fica
aqui; rito e lei pontual vivem na skill do gatilho (aval CLAUDE-MD-CRITERIO-0212-1840). Mudou regra? atualize o arquivo onde
ela mora (tabela ONDE MORA CADA BLOCO) e, se mover de arquivo, a tabela no mesmo commit. Regra morta vai a LAPIDES.md com
ponteiro; regra viva nunca se apaga (selo `bin/tests/test_claude_md_regras_preservadas.sh`).
