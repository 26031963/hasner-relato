# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 14:30** · publicado em **11/12/2026 14:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 14:30 · sessao c4c45951a0bd · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar o selo, alinhar os leitores e certificar a sombra antes do pouso | onde: app/ponto/tests/test_contract_competencia_lavrada.py:50

Os oito arquivos alterados conferem com os identificadores de blob do diff fornecido. A identidade Git da árvore inteira e o parentesco do commit ficam [nao verificado]. `diff_f7.patch:1` [nao verificado]

## 1. Os três bloqueios da F6

| Bloqueio | Veredito e prova |
|---|---|
| Selo da lavra | **Curado com desvio.** As duas portas guardam o retorno da autoridade em uma variável e a F7 elimina a inicialização redundante. O selo novo mata M1–M3, mas ainda aceita uma segunda derivação que muda o texto efetivamente publicado. `app/ponto/portas/celula.py:417` · `app/ponto/portas/celula.py:683` · `app/ponto/tests/test_contract_competencia_lavrada.py:50` |
| Leitores | **Curado com desvio.** A ressuscitada paga sai da fila do colaborador na origem da partição. O silêncio em aberta ganha alvo administrativo sem âncora, mas continua pendente no app. O aviso de ausência trata as duas entradas legadas reportadas, mas um TXT inconferível ainda pode abortar o ato. Fechamento e D3-cartório seguem abertos. `app/chamados/services/pergunta_no_app.py:129` · `app/chamados/services/tarefa_do_dia.py:197` · `app/chamados/services/tarefa_do_dia.py:842` · `app/folha/export.py:795` · `app/ponto/services/ausencia.py:585` · `app/ponto/services/fechamento.py:1847` · `app/chamados/services/relavra_via.py:232` |
| Sombra e ordem de pouso | **Não curado.** O corte exige cadastro real na sombra e passagem da espinha pelos dois pontos. A cópia mostra a leitura da sequência em `models.py`. A linha histórica `fio.py:815` hoje é uma ação de geofence. Passagem na árvore de pouso, vaga, contagens reais e hashes da 09 ficam [nao verificado]. `app/docs/CORTES.md:581` · `app/chamados/models.py:364` · `app/chamados/services/fio.py:815` |

## 2. O que o AST pega e o que passa

Rodei o selo real em memória. A candidata passou. Uma segunda chamada pelo alias do `from … import` e uma segunda por `modulo.autoridade_da_lavra` com o módulo importado falharam com `2 != 1`. Uma segunda chamada via alias criado por atribuição ou via `getattr` passou. O teste compara a grafia de `Call.func` com os nomes resolvidos dos imports. `app/ponto/tests/test_contract_competencia_lavrada.py:35` · `app/ponto/tests/test_contract_competencia_lavrada.py:50`

**Contraprova de publicação.** O selo também passou quando `barrados` passou a exibir uma fonte derivada de `_exp`, com `_fonte_barr` ainda presente na tupla, mas formatada com precisão zero. Passou igualmente com uma segunda chave `texto` no dicionário, que prevalece sobre o texto selado. A presença da variável na tupla e do nó no dicionário deixa a origem efetiva sem prova. **LEI-AKITA 1 segue aberta.** `app/ponto/portas/celula.py:453` · `app/ponto/tests/test_contract_competencia_lavrada.py:58` · `CLAUDE.md:11`

## 3. Escritor único, derivações e quem mais lê

- **LEI-AKITA 7, curado no código inspecionado.** A porta declarada concentra `create` em `marcar` e `save` em `desfazer`, com transação, trava de Empresa e trilha estrita de ator, motivo e antes/depois. Admin e carga delegam à porta. Repeti os nove testes estruturais de Folha com o censo real e `unittest.TestCase`. Os nove passaram. O filtro do selo descarta escritas de entidade indeterminada. Escritores em produção [nao verificado]. `app/core/portas.py:510` · `app/folha/services/competencia_paga.py:83` · `app/folha/services/competencia_paga.py:104` · `app/folha/admin.py:49` · `app/folha/management/commands/carregar_competencias_pagas.py:88` · `app/folha/management/commands/carregar_competencias_pagas.py:113` · `app/folha/tests/test_chokepoint_folha_gate.py:36`
- **Fila e badge.** App e tarefa compartilham o destino pago, pela janela da empresa e pelo juiz em lote. Ainda há duas respostas sobre **quem deve agir**. Em sonda sintética, o silêncio ressuscitado sem âncora ficou `decidir/admin` na tarefa e em `pendentes` no app. Com âncora terminal fora da fila e sem oferta do Resolver, ficou `fio='nada'` e sem alvo. O RED cobre o endereço sem âncora. No Retrato, `disputas_admin` cai na permissão padrão da gaveta, enquanto a view exige `staff` ou `admin_ti`. A gaveta pode oferecer um link que a view recusa. `app/chamados/services/tarefa_do_dia.py:197` · `app/chamados/services/tarefa_do_dia.py:394` · `app/chamados/services/tarefa_do_dia.py:842` · `app/chamados/services/pergunta_no_app.py:129` · `app/chamados/tests/test_competencia_paga_f7_fila.py:49` · `app/colaboradores/views.py:953` · `app/colaboradores/views.py:1047` · `app/chamados/views_disputa_admin.py:38`
- **Avisos e fechamento.** A pauta consulta K6, lê a foto por `faltas_do_txt` e conta o apurado pela rotina da folha. A matrícula endereça a linha do TXT para o colaborador que já vem identificado pelo ato. O marco empresarial `paga` ainda tem derivação própria por holerite de lote publicado. Marca externa isolada dá falso no marco e verdadeiro no juiz. Holerite isolado dá verdadeiro no marco e falso no juiz. K9 mantém a leitura de holerite individual para a lavra da célula. `app/ponto/services/ausencia.py:270` · `app/folha/export.py:811` · `app/ponto/services/fechamento.py:1847` · `app/folha/services/competencia_paga.py:44` · `app/folha/export.py:723`
- **Quem mais lê.** O RED verifica projeção, badge, cobrança em DRY e lista do DP por PK. O aviso de texto livre, os dois `/me/`, o GET de questionário e a gaveta também consomem a partição ou a projeção. O caso novo fica sem prova nessas bordas e no POST de resposta, cuja guarda sob trava consulta C6. Reversão de célula, vigência impossível, correção retroativa e tripwire recebem as janelas de K9. Cobertura específica da marca isolada nesses consumidores [nao verificado]. `app/chamados/tests/test_competencia_paga_f7_fila.py:28` · `app/chamados/services/aviso_pendencia.py:7` · `app/api/views.py:322` · `app/api/views_core.py:308` · `app/api/views.py:2485` · `app/core/views.py:249` · `app/chamados/services/disputa_emissao.py:1550` · `app/ponto/portas/celula.py:909` · `app/escala/services/vigencia_impossivel.py:42` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:82` · `app/ponto/management/commands/tripwire_celulas.py:321`

## 4. REDs, mutantes e dublês

- **Base e M1–M3.** O recibo registra 297 OK na candidata e, na base, 52 executados com quatro falhas e quatro erros. Reproduzi M1–M3 no AST. Caíram, respectivamente, na contagem de chamadas, na contagem de escritas e na leitura da fonte pela edição. Na reconstrução das duas portas da base pelo diff, o selo caiu por duas escritas na regeneração e zero no nome exigido na edição. Isso prova a forma do selo, sem demonstrar por si só erro de saída na base. A atribuição das oito ocorrências da base e da segunda falha de M3 fica [nao verificado]. `x_red_f7.txt:3` · `x_red_f7.txt:11` · `app/ponto/tests/test_contract_competencia_lavrada.py:51` · `app/ponto/tests/test_contract_competencia_lavrada.py:54` · `app/ponto/tests/test_contract_competencia_lavrada.py:64`
- **M4–M5.** Os patches atingem as regras que os testes cobram. M4 recoloca a ressuscitada paga em pendentes. M5 retira o caminho que torna `decidir/admin` alcançável sem âncora. A fixture injeta o ato compensador e usa a oferta real do Resolver. A prova termina no endereço montado. GET, permissão da gaveta e POST administrativo ficam fora do teste. Tracebacks do Code [nao verificado]. `x_red_f7.txt:7` · `x_red_f7.txt:8` · `app/chamados/tests/test_competencia_paga_f7_fila.py:17` · `app/chamados/tests/test_competencia_paga_f7_fila.py:43` · `app/chamados/tests/test_competencia_paga_f7_fila.py:49` · `app/chamados/tests/test_e2_tarefa_do_dia.py:120`
- **M6–M7.** Morrem pelo defeito de negócio que reintroduzem. M6 levanta por matrícula sem número. M7 deixa o TXT legado vazio chegar ao leitor estrito, que levanta por falta de conteúdo. A exceção vem de dentro do ato e provoca rollback. São **erros do teste antes das asserções de persistência e pauta**, com causa prevista pelos patches. Pelo critério literal de RED-CERTO, falta a queda na asserção esperada. `x_red_f7.txt:9` · `x_red_f7.txt:10` · `app/folha/export.py:799` · `app/folha/export.py:815` · `app/ponto/services/ausencia.py:585` · `app/ponto/services/ausencia.py:1103` · `app/folha/tests/test_competencia_ja_paga.py:269` · `app/docs/PROMPTS.md:3225`
- **Alcance dos verdes.** Os testes de ausência usam as portas e consultam a `Pauta` gravada, com `calado()` isolando a reentrada do cartório. O teste de ordem de D3 chama a porta diretamente e seu observador delega à trava real. O golden da F2 ainda compara a tarefa inteira e o CSF, com expectativa ajustada para o destino DP. Já o teste da 10 prova recálculo e mudança de valor, mas consulta `paga` direto no juiz, deixando passar o marco divergente. `app/folha/tests/test_competencia_ja_paga.py:134` · `app/folha/tests/test_competencia_ja_paga.py:269` · `app/ponto/services/cartorio.py:122` · `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:142` · `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:150` · `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:160`

## 5. O que segura o pouso [nao verificado]

- **Fechamento e D3-cartório seguram esta obra.** Podem entrar em outro commit de integração da mesma obra. O BACKLOG veda meia migração. Em fechamento, falta provar pelo marco real que 10/2026 com marca isolada é paga, continua sem exportação e recalcula. No cartório, a lavra ordinária em ordem inversa pode chegar à fábrica com Colaborador travado e Empresa livre. D3 levanta `EntregaNaoTravada`. O adiamento da lavra captura `LavraRequerTravaDaEntrega`. A prova precisa entrar pelo cartório. `app/docs/BACKLOG.md:2504` · `app/ponto/services/fechamento.py:1847` · `app/docs/PROMPTS.md:2967` · `app/ponto/services/cartorio.py:1081` · `app/ponto/services/cartorio.py:1171` · `app/chamados/services/fabrica_da_celula.py:209` · `app/chamados/services/relavra_via.py:232` · `app/folha/export.py:652` · `app/ponto/services/cartorio.py:2494`
- **Selo, fila e FURO4 também seguram.** Fechar a prova do texto efetivamente publicado e a fila do silêncio até a tela autorizada. O aviso segue dentro das transações de criação e aprovação. Um layout inconferível ainda levanta e transforma o aviso em condição do ato, vedada pela L-113. Ao registrar o juiz em `core/juizes.py`, levar a `CORTES.md` o literal **`corte Ronald: juiz competencia_ja_paga nasce`**, hoje em `PROMPTS.md`, e atualizar matriz e mapa. `app/ponto/tests/test_contract_competencia_lavrada.py:64` · `app/chamados/services/pergunta_no_app.py:129` · `app/folha/export.py:805` · `app/ponto/services/ausencia.py:587` · `app/ponto/services/ausencia.py:1151` · `app/docs/LEIS.md:155` · `app/docs/PROMPTS.md:2328` · `app/core/juizes.py:352` · `app/docs/MAPA-JUIZES.md:122` · `bin/tests/test_juiz_novo_tem_corte.sh:39`
- **Sombra é condição do pouso.** Faltam o DRY histórico com mês inicial e triplas até 08/2026, a sombra com cadastro real e destinos dos chamados, os colaboradores que mudam de estado, a lista por PK e `colNN`, o estoque novo do admin e o DIFF da 10 por colaborador e rubrica. **1.134 chamados e 620 colaboradores são referências do corte. Surpresa exige PAREI com a tabela.** A marcação da 10 para as empresas 2, 3 e 4 é pela tela após o deploy. **09/2026 fica protegida.** Os hashes antes/depois do gravado e do TXT devem ser conferidos em leitura. Sombra executada, hashes reais e suíte inteira [nao verificado]. `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `app/folha/management/commands/carregar_competencias_pagas.py:55` · `app/docs/PROMPTS.md:2970` · `app/ponto/services/fechamento.py:39` · `x_red_f7.txt:3`

## 11/12 14:29 · sessao 72abdd9d656a · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat, corrigir C3.1–C3.3 e reconferir antes de abrir construtor | onde: bin/disjuntor.py:920

### Q1 — Âncoras do aval literal

| Âncora do aval | Conferência na cópia |
|---|---|
| `:965–991` | Confere por assunto. `_b3_retoma` valida identidade, inode, tamanho e guardas em `bin/disjuntor.py:967–997`. `_veredito_incremental` usa essa retomada em `bin/disjuntor.py:1007–1010,1051–1055`. |
| `:463` | **aval nao confere: C3.1 e C3.2 situam `_b3_codigo` em `:479–490`.** Esse trecho contém `_COD` e `_codigo`. A função `_b3_codigo` está em `:920–922` e delega a `_codigo`. A linha `:463` está vazia na cópia. `x_contrato_c3.md:51–52`, `bin/disjuntor.py:463,479–490,920–922` |
| `:3936` | Confere por assunto. A linha antiga cai na porta do censo na cópia. `_cache_do_dia` está em `:4457–4475` e pode devolver a soma acumulada após erro de leitura. `bin/disjuntor.py:3931–3939,4457–4475` |
| `bin/gerar_sessao.py` | Confere. `acoes` percorre o transcript, e o RELATO chama o gerador. `bin/gerar_sessao.py:45–76,85–99`, `bin/relato.sh:57` |

A origem histórica das numerações do aval e o vínculo Git da cópia com o hash declarado ficam [nao verificado]. O mapeamento acima vem da leitura das definições e dos chamadores na cópia. `x_aval.txt:1`, `bin/disjuntor.py:479–490,920–922,967–997,1051–1055,4457–4475`

### Q2 e divergências da v6 — Escopo e prova

- **Cursor e censo conferem como requisitos do contrato.** O leitor comum continua incremental, e o contrato exige prova do prefixo antes de reutilizar o resumo. A cópia já rejeita troca de inode e encolhimento, mas as guardas de cabeça e cauda deixam o meio sem prova. O wrapper entra no censo porque lê eventos do `codex exec --json`. A porta do laudo, o CLI do piso e os caminhos do ESTADO continuam identificados. `x_aval.txt:1`, `x_contrato_c3.md:9–12,22–27,35–43`, `bin/disjuntor.py:967–1010,2745–2761,2811–2815,4551–4573,4750–4769`, `bin/orcamento_contexto.py:398–418,504–513`, `bin/codex_pergunta.sh:1085–1088,1142–1150,1169`, `app/docs/PROMPTS.md:3604`
- **aval nao confere: C3.2 mantém indefinidos os insumos da identidade única.** O caminho vivo é `_b3_codigo` → `_codigo`. A implementação calcula um SHA-256 sobre os bytes concatenados de `disjuntor.py` e `orcamento_contexto.py` e retém 16 dígitos hexadecimais. C3.2 manda preservar os insumos vivos e também manda restaurar os da `main` se forem diferentes. A identidade anterior da `main` e sua equivalência ao “sha do arquivo” do aval ficam [nao verificado]. O `grep` de hashes confirma um único cálculo de identidade nos arquivos examinados da cópia. Os hashes das guardas, do selo da entrada e da resposta do wrapper têm outros fins. O comando, sozinho, deixa fora os dois módulos de leitura de sessões Codex que já constam do censo. `x_aval.txt:1`, `x_contrato_c3.md:9,52`, `bin/disjuntor.py:479–490,909–922,972–973,1036–1039`, `bin/codex_pergunta.sh:1177–1181`, `bin/codex_limite_estado.py:203–210`, `bin/gerar_codex_estado.py:77–85`, `CLAUDE.md:31–32`, `app/docs/LEIS.md:62`
- **aval nao confere: C3.3 explicita o `grep` pedido, mas o comando reduz o universo da prova.** A lista omite `bin/codex_limite_estado.py`, que percorre JSONL em três caminhos, e `bin/gerar_codex_estado.py`, que carrega o JSONL inteiro com `read_text`. A execução literal na cópia também deixa de fora linhas de leitura nos próprios arquivos listados, como `_abre` e `_linhas_brutas` em `_cache_do_dia` e `fh.readline(_LINHA_TETO)` no B3. O aceite precisa ligar a saída do `grep` ao censo por chamador para demonstrar passagem pelo cursor e teto efetivo em todo o alcance do aval. `x_aval.txt:1`, `x_contrato_c3.md:9,22,53`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `bin/gerar_codex_estado.py:77–104`, `bin/disjuntor.py:1015–1027,4463–4475`, `CLAUDE.md:22–32`
- **C3.5 confere no texto.** Os achados 5–8 continuam devidos na mesma volta, assim como a prova da ordem da próxima vaga Opus à frente da PAREI-ESTACIONA e da preservação de `prlimit` e cerca até o pouso. A cópia contém os casos do mutante `b`, da regex e do B1 parcial. O RELATO atribui o `python3 -` ao Bash da sessão chamando `agentes_sem_entrega`. Os resultados na candidata, a execução em produção, a ordem executada e a contenção efetivamente carregada ficam [nao verificado], conforme C3.5. `x_aval.txt:1`, `x_contrato_c3.md:44,55`, `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–340`, `app/docs/RELATO.md:1236`, `.claude/settings.json:3–13,62–69`

### Q3–Q6

- **Q3 confere no texto.** `juiz unico` pertence a `B3_LEIS`. O contrato preserva os juízes existentes, o B3 no merge da obra de mão única e a fila pendente como aviso do Stop. O registro da liberação desta obra no topo e seu efeito no B3 ficam [nao verificado]. `x_aval.txt:1`, `x_contrato_c3.md:5,12,23,45`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `.claude/skills/paradas-e-avais/SKILL.md:20–38`
- **Q4 confere no texto.** O contrato exige os seis campos do recibo LEI-AKITA e nomeia o padrão existente `single source of truth / um juiz por pergunta`. O recibo e sua realização no diff ficam [nao verificado]. `x_contrato_c3.md:12,27,45`, `CLAUDE.md:58–66`, `app/docs/LEIS.md:144`, `app/docs/PLANO-PADROES.md:49,53–62`, `app/docs/GLOSSARIO.md:11`
- **Q5 confere, 39 selos no recorte declarado.** Reapliquei aos `bin/tests/test_*.sh` as fronteiras de nome de arquivo ou módulo do JUIZ-FECHADA. Os seis nomes da C2 retornam 37 selos distintos. Acrescentar `codex_pergunta.sh` inclui `test_acorda.sh` e `test_codex_sonda.sh`, fechando 39. A contagem é recalculada pelo diff, e a candidata segue sujeita à bateria host e à inteira verde antes do Opus final. Resultados [nao verificado]. `x_contrato_c3.md:46,54`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** O Opus constrói em `wt-*` o diff inteiro que toca a pétrea. O Opus final completo carimba. `x_contrato_c3.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

O rito de `CLAUDE.md:193–209` mantém a obra sem novo construtor nesta reconferência vermelha. Quando exigível, o verde requer a prova da chamada real pelo wrapper e o recibo do escritor existente, ou dispensa literal. O disparo de 2 para 4, a prova desta chamada e o recibo ficam [nao verificado]. A correção é de referência e de aceite sob L-004, L-081 e L-117. `x_contrato_c3.md:3,27`, `x_preverif_v4_r.md:1`, `bin/disjuntor.py:3598–3609,3683–3689,3714–3725`, `app/docs/LEIS.md:62,108,138`

## 11/12 14:27 · sessao 3e5f3e9ed0bc · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A c9 inclui a âncora materializada na validação direta no único total do lote. O lote pula o PK da âncora e usa o total na resolução persistida pela cauda. [validacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:848) · [materializacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/materializacao.py:2477)

Passaram **43 testes sem banco**, inclusive o controle com colisão. Antes da cura, o novo selo encontrou `0` na resolução em vez de `1`, após uma tentativa e uma batida simulada. O mutante que restaura `n_mat = 0` reproduziu a mesma falha. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:8) [nao verificado]

O relatório inclui o diff aplicável, o comando Django e a mensagem de commit. A execução com banco, a suíte inteira, o opus e produção ficam [nao verificado]. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:13) [nao verificado]

## 11/12 14:26 · sessao d6ea9cb386e5 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: p10 aplicar a opcao (a) e certificar a bateria no Code | onde: app/ponto/motor_calculo_v2.py:1945

**DECIDIDO PELA LEI L-097(b): opção (a) | contestável.** O RAMO2-PARTIDO-2611-1812 preservou o motor do Partido **no pouso do c2**. Para a PAR, ficou superado como fundamento para cortar trabalho e noturno no marco. Em Partido e Partido Noturno sem C9, com a janela ativa e a saída julgada após o marco, a cauda entra no trabalhado e no noturno devido. A base de HE fecha no marco, e a cauda fica pendente na Gestão, com zero HE automática. O registro da pausa interna segue com sua condição própria de abertura. [app/docs/PROMPTS.md:2869,3087,3667] [app/docs/LEIS.md:115,117] [app/docs/BACKLOG.md:2309–2310] [nao verificado]

### 1. Literais que decidem

**L-097(b), emenda da saída.** «na SAIDA, o "ate o marco" deixou de valer para o trabalhado -- **nenhum par perde trabalhado**, o trecho apos o marco de saida CONTA no trabalhado e no noturno, e a L-097 so CLASSIFICA a HE desse trecho (pendente do admin); o marco cai no dia do turno do juiz (L-085).» [app/docs/LEIS.md:115]

**RESPOSTAS-1-11-V2-2411-0830.** «itens 5 e 7 seguem a lei RAMO2 (b) 23/11 17:35 -- nenhum par perde trabalhado pela ancora, trecho/par apos o marco de saida conta (trabalho e noturno), HE classificada no recortado/Gestao, fora_janela sai». [app/docs/PROMPTS.md:2869]

**RAMO2-PARTIDO-2611-1812, literal do registro na cópia.** «opcao (a), c2 pousa so com turno que cruza/12x36/Comercial, motor do Partido intocado; obra PAUSA-INTERNA-NO-PARTIDO registrada; sonda de frota na 11: 0 -> so registro; >0 -> abre antes do TXT da 11 com ! de UM sitio de intra no motor (opus), DIFF 11/12 so nos dias da sonda. (c) proibida.» O arquivo original do aval é referenciado nessa linha. Seu literal autônomo [nao verificado]. [app/docs/PROMPTS.md:3087]

**DOIS-BANG-V3-1012-1520, resultado exigido para a PAR.** «C9 pelo juiz do turno (QUATRO item 3) em todos os leitores; cauda do turno que vira = trabalhado integral, 0 HE automatica, pendencia na Gestao tambem em dia de dobra; banco semanal (trab_por_dia) igual a base em dia sem C9 (PAR-C9-BANCO 07/12; caso 20:00-00:04 marco 23:55 = 244 min).» [app/docs/PROMPTS.md:3667]

**COMBOIO-PELA-REGRA-1012-2130, literal do anexo.** [x_aval_2130.txt:1]

> aval Ronald: COMBOIO-PELA-REGRA-1012-2130 (10/12 21:30) -- SUBSTITUI INTEIRO os itens 1, 2 e 4 do BLOCO-CONFERIDO-1012-2110 e o BLOCO-CONFERIDO-ITENS-1-2-4-1012-2120 (3 devolucoes da mesma classe: lista de linhas). PAR-PELO-TURNO, INTERVALO-PRE-ASSINALADO-CONTRATO e TOLERANCIA-SEM-LEITOR: ! motor_calculo_v2.py LIVRE dentro do escopo de cada obra, sem lista de linhas, sob 4 invariantes checadas no resultado: (a) nenhum juiz novo; (b) nenhum default fora do juiz, nenhuma data civil como fallback (sem dia julgado = "nao sei"); (c) L-031, L-032 e CLT art. 58 par. 1 -- cadastro decide o desconto da pausa pre-assinalada, indenizacao SO pela flag intervalo_indenizavel; (d) DIFF na sombra e opus final antes do pouso. PeriodoCalculo.c9 com um escritor. Proibido: tocar GUARDA_COMPETENCIA; pousar TOLERANCIA antes do comboio. A conferencia do Codex checa as 4 invariantes, nao numeros de linha; divergencia de invariante volta ao chat. Segue a fila; PAREI so em lei ou ! [nao verificado]

**CODEX-DECIDE-PAR-TOL-1112-0740, literal do anexo.** [x_aval_0740.txt:1]

> aval Ronald: CODEX-DECIDE-PAR-TOL-1112-0740 -- substitui SERIE-PAR-INTERVALO-1112-0245 inteiro. PAR (verif c42b-c49) e TOLERANCIA (verif c12-c19) devolvidas pela mesma classe (pausa/intra/devido do intervalo); tentativa encerrada pela regra das duas devolucoes. Pela LEI-PELO-CODEX-1112-0120, o Code manda o Codex (leitura) ler esses verif, o verif_c49 da INTERVALO e a lei viva (CONFERE-RESPOSTAS-1112-0115, LEIS.md) e escrever o contrato da proxima tentativa das tres obras: escopo de cada uma, quem escreve pausa, intra, devido e C9, ordem de construcao e de pouso, com arquivo:linha da lei em cada decisao. O Code aplica o contrato sem voltar ao chat; sobe a Ronald so lacuna real de lei com 2 opcoes e custo. Ate o contrato sair, nenhum construtor novo dessas tres; FOLHA, ORACULO e nucleo seguem. Proibido: lei nova, tocar exportada, mudar a porta do export. Segue a fila; PAREI so em lei ou !. [nao verificado]

### 2. Aplicação pelo rito

A autorização para mexer no motor vem do `!` do COMBOIO no escopo da PAR. A autorização para atualizar os gabaritos vem da regra de saída da L-097(b), aplicada ao resultado que o 1520 exige. O 0740 e o item (a) do rito mandam o Code conferir as referências e aplicar a resposta. A L-085 e o corte da âncora fixam o dia julgado. O V6 mantém os separadores por classe. As L-031 e L-032 e o BACKLOG mantêm a valoração da pausa na obra irmã. Essas regras permitem aplicar (a) sem pergunta ao Ronald. [x_aval_2130.txt:1] [x_aval_0740.txt:1] [CLAUDE.md:170–191,199–209] [app/docs/LEIS.md:79–80,115,117,138] [app/docs/CORTES.md:654] [app/docs/PROMPTS.md:2852,3667] [app/docs/BACKLOG.md:2150,2863] [nao verificado]

A opção (b) exigiria uma exceção ao mesmo recorte: na sonda p9, o cadastro 19–07 e o par iniciado às 03:00 são os mesmos nas três saídas. A regra escrita dá **260, 270 e 283** trabalhados às **07:20, 07:30 e 07:43**, com base **240** nas três. A cópia ainda corta o Partido no caminho de quatro retornos, em `:1945–1948` e `:3198–3208`. O `:1997` do laudo aponta para a candidata p8/p9. Na cópia, essa linha fica no escritor da dobra. [x_r_construtor_p9.md:30–34] [app/docs/LEIS.md:115] [app/ponto/motor_calculo_v2.py:1945–1948,1994–2003,3198–3208]

### 3. Delta para o construtor p10

1. `app/ponto/motor_calculo_v2.py`, só pelo `!` PAR do COMBOIO. Usar o dia e o recorte do juiz existente em Partido/Partido Noturno. Gravar juntos os minutos e o instante da base. Usar essa base na HE diária, semanal e na dobra, inclusive para limitar o ganho noturno que entra na HE. [x_aval_2130.txt:1] [app/ponto/motor_calculo_v2.py:1950–1992,2002–2015,3410–3429,3446–3465,3859–3866]
2. `app/ponto/tests/test_par_pelo_turno_p5.py`, conforme p9. `19E 00S 03E 07:43S` dá par `03:00–07:43` em D, **283 trabalhados, base 240, 43 pendentes, HE automática 0**. No D1 da p5, provar **11 trabalhados, base 0, 11 pendentes**, com as duas pontas e o dia julgado. [x_r_construtor_p9.md:32] [x_r_construtor_p8.md:19–21]
3. `app/ponto/tests/test_ramo2b_motor_reds.py` (6). Às **07:20**, P2 tem **260** trabalhados e noturnos, base **240**, **20** pendentes. Às **07:30**, P2 tem **270**, base **240**, **30** pendentes. Conservar os controles às **07:00**, o atraso **20** com abono, intra **20** no caso curto, HE50 **800/7** no comum e dobra **300/240** no feriado. [app/ponto/tests/test_ramo2b_motor_reds.py:93–137] [x_r_construtor_p9.md:5–6,32]
4. `app/ponto/tests/test_ramo2b_c2l_red_motor.py` (1). Às **07:20**, total **510** trabalhados, base total **490**, atraso **20**, HE **0** e **20** pendentes na Gestão. [app/ponto/tests/test_ramo2b_c2l_red_motor.py:51–61] [x_r_construtor_p9.md:7,32]
5. `app/ponto/tests/test_ramo2b_c2x_janela.py` (2). Par `19:00–07:30` nas duas classes, **750 trabalhados, 570 noturnos de relógio, 0 em `minutos_fora_janela`**, base explícita **720 às 07:00**. Conservar os controles das outras classes. [app/ponto/tests/test_ramo2b_c2x_janela.py:27–50] [x_r_construtor_p9.md:8]
6. `app/ponto/tests/test_ramo2b_c2h_saida.py` (1). Com vão gozado de **160** dos **180**, às **07:30** o trabalho é **320+270**, base total **560**, intra **0/20**, HE **0/0** e **30** pendentes. Às **07:00**, trabalho **320+240**. [app/ponto/tests/test_ramo2b_c2h_saida.py:147–166] [x_r_construtor_p9.md:9,32]
7. `app/ponto/tests/test_ramo2b_c2_base_da_he.py` (2). Semana float: trabalho **34160/60**, base **31961/60**, pendência de **36,65 min** antes da apresentação em minutos inteiros, HE semanal **0**. Régua `legais`: P2 **240** de trabalho e noturno de relógio, **1920/7** legais, base **180**, ganho na base **180/7**, cauda **60**, HE e intra **0**. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:79–93,213–236,378–402] [app/ponto/janela_he.py:282–304]
8. Provar a pendência pela saída consumida na Gestão. Nos casos sem recorte na entrada, a cauda registrada no trabalhado dá **0 em `minutos_fora_janela`**. Preservar a conservação do minuto bruto da L-093. [app/docs/PROMPTS.md:2869] [app/ponto/janela_he.py:203–244,282–309] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:200–210]
9. Além dos 12 do recibo, rodar `app/ponto/tests/test_ramo2b_turno_que_cruza.py::test_RED_partido_cruza_sem_decisao`. O gabarito escrito ainda exige **240 às 07:30**. Confirmado o mesmo dia e recorte pela porta, aplicar **270/240/30** pela mesma lei. Conferir o selo de escopo `test_ramo2b_c2u_escopo.py` contra o corpo autorizado. [app/ponto/tests/test_ramo2b_turno_que_cruza.py:141–154,217–241,279–283] [app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79]
10. **Mutante obrigatório P8-3.** Repor a exclusão do Partido só no par que atravessa o marco, preservando D1. O teste de **283** tem de cair para **240 com base implícita**. [x_r_construtor_p8.md:19–21] [x_r_construtor_p9.md:32] [nao verificado]
11. **2 → 1** quando o verificador confirmar os 12 pela regra, as duas provas p5 e o mutante morto, com base, pendência e rubricas conferidas. **1 → 0** quando o Code certificar os 45 labels em Django, o selo adicional e os 29 casos V6 com negativos, incluindo as provas corrigidas pela p9. [x_r_construtor_p9.md:1,38–44] [app/docs/BACKLOG.md:2150] [app/docs/LEIS.md:154]
12. Para o pouso, manter um escritor de `PeriodoCalculo.c9`, zero juízes novos, dia desconhecido explícito, valoração do intervalo na obra irmã e proteção da guarda, da exportada e da porta do export. Exigir DIFF sombra e Opus final antes do comboio, com TOLERÂNCIA depois. [x_aval_2130.txt:1] [x_aval_0740.txt:1] [app/docs/BACKLOG.md:1996,2863] [nao verificado]

`r.md` entregue no chat em somente leitura. As duas pendências reportadas seguem sem baixa nesta leitura. Identidade Git da cópia, execução da bateria na p9/p10, DIFF, Opus e impacto em produção [nao verificado]. [x_r_construtor_p9.md:1,44]

## 11/12 14:24 · sessao e45944976338 · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat, corrigir a C2 e reconferir antes de abrir construtor | onde: bin/disjuntor.py:482

### 1. Âncoras da C2 — conferem na cópia

| Referência | O que o código confirma |
|---|---|
| `bin/disjuntor.py:2745–2761,2798–2815,4306–4308` | A porta do laudo lê papel e obra no transcript do agente. O PreToolUse devolve a recusa quando falta prova da obra. |
| `bin/gerar_estado.py:295–299`, `bin/disjuntor.py:4551–4573,4750–4769` | O ESTADO chama `disjuntor.ler`, que consulta `tokens_por_papel`, `_agentes_24h` e `_cache_do_dia`. `_agentes_24h` abre o transcript do agente. |
| `bin/disjuntor.py:4457–4475` | `_cache_do_dia` preserva os valores acumulados antes de um erro e pode retornar soma parcial sem sinalização. |
| `bin/disjuntor.py:928–936,967–997` | São as âncoras da guarda de cabeça e da retomada. As guardas cobrem as extremidades do prefixo e deixam o meio sem prova. |
| `bin/orcamento_contexto.py:398–418,504–513` | Implementação de `semear_pisos` e despacho pelo CLI. |
| `bin/hook_stop_fila1.py:1531–1536` | O recado `ESPERANDO` exige um ID no formato de agente. O sentinela fica fora desse formato. `bin/disjuntor.py:546` |

aval nao confere: duas âncoras do **aval literal** estão deslocadas. `bin/disjuntor.py:463` é uma linha vazia e `bin/disjuntor.py:3936` pertence à porta do censo. A retomada B3 aparece em `bin/disjuntor.py:967–997,1051–1055` e `_cache_do_dia` em `bin/disjuntor.py:4457–4475`. A faixa `:965–991` alcança a retomada. Isso é separado das âncoras do contrato C que a C2 substituiu. `x_aval.txt:1`, `x_contrato_c2.md:34–41`

### 2. Escopo literal — diverge

- aval nao confere: a C2 adota para a próxima volta a identidade composta da v4. O aval pede uma identidade, a do B3, **“sha do arquivo”**. Na cópia, `_b3_codigo()` delega a `_codigo()`, que calcula SHA-256 dos bytes concatenados de `disjuntor.py` e `orcamento_contexto.py` e guarda 16 dígitos hexadecimais. A unicidade confere. A equivalência entre os insumos fica **[nao verificado]**. `x_aval.txt:1`, `x_contrato_c2.md:44`, `bin/disjuntor.py:479–490,920–922,967–973`, `CLAUDE.md:31–32`, `app/docs/LEIS.md:62`
- **Cursor e censo.** C1–C3 preservam uma porta incremental com teto, prova antes de reutilizar o resumo e reinício sem prova. O código reinicia em troca de inode ou encolhimento. Incluir o wrapper no censo confere: ele lê eventos de `codex exec --json` com `grep` que pode chegar ao EOF. Os chamadores expressos `_cache_do_dia` e `gerar_sessao.py` continuam no escopo. `x_aval.txt:1`, `x_contrato_c2.md:9,22–24,43`, `bin/disjuntor.py:967–980,1000–1010,4457–4475`, `bin/codex_pergunta.sh:1085–1088,1142–1150,1169`, `bin/gerar_sessao.py:45–76`, `app/docs/PROMPTS.md:3604,3663`
- aval nao confere: C1 exige demonstrar zero leitor sem teto, mas deixa implícito o `grep` que o aval nomeia como prova de pronto. `x_aval.txt:1`, `x_contrato_c2.md:22,44`
- **Achados 5–8.** A C2 exige os quatro na mesma volta. A cópia contém o caso do mutante `b`, o teste da regex do sentinela e o caso do B1 parcial no Stop. O RELATO atribui o `python3 -` ao Bash da própria sessão, chamando `agentes_sem_entrega`. O laudo original, a morte efetiva do mutante, a execução em produção e o fecho na candidata ficam **[nao verificado]**. `x_aval.txt:1`, `x_contrato_c2.md:44`, `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–340`, `app/docs/RELATO.md:1236`
- **Ordem e contenção.** A C2 preserva a próxima vaga Opus à frente da PAREI-ESTACIONA e a proibição de mexer em `prlimit` e cerca antes do pouso. O settings da cópia chama ambos os hooks diretamente por `python3`. A ordem executada e a contenção carregada ficam **[nao verificado]**. `x_aval.txt:1`, `x_contrato_c2.md:44`, `.claude/settings.json:3–13,62–69`, `app/docs/PROMPTS.md:3663`

### 3. Divergências anteriores

A divergência **1** está resolvida nas referências do contrato. A **2** está resolvida quanto à inclusão do wrapper e à explicitação dos achados, da ordem e da contenção. Segue aberta quanto ao SHA e à prova por `grep`. O censo de selos é uma divergência adicional. `x_confere_v5_r.md:1–3`, `x_contrato_c2.md:35–47`, `x_aval.txt:1`, `bin/disjuntor.py:479–490`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2`

### 4. Quesitos 3–6 da conferência anterior

- **Q3 e Q4 conferem no texto.** Zero juiz novo, B3 no merge da obra e fila pendente como aviso no Stop. O padrão `single source of truth / um juiz por pergunta` existe e o recibo exige os seis campos. `x_contrato_c2.md:12,23–27,45`, `CLAUDE.md:58–72`, `bin/disjuntor.py:2548–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/PLANO-PADROES.md:49,53–62`, `app/docs/GLOSSARIO.md:11`
- **Q5 diverge.** Reapliquei a regra de nome de arquivo ou módulo do `JUIZ-FECHADA`. Os 37 correspondem ao recorte sem o wrapper. Com o wrapper, são **39**. Faltam `test_acorda.sh` e `test_codex_sonda.sh`. A bateria host final percorre todo `test_*.sh` da candidata e a inteira verde precede o Opus final. Resultados **[nao verificado]**. `x_contrato_c2.md:46–47`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** Para o diff único que toca a pétrea, o Opus constrói o diff inteiro em `wt-*` e o Opus final completo carimba. `x_contrato_c2.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

A cópia fornecida veio sem metadados Git. O vínculo com o hash declarado e a base viva, o disparo de 2 para 4, a prova da chamada real pelo wrapper e o recibo ficam **[nao verificado]**. Antes de abrir construtor, o rito exige reconferência verde com prova e recibo do escritor existente, ou dispensa literal quando exigível. `x_contrato_c2.md:3,33`, `x_preverif_v4_r.md:1`, `CLAUDE.md:193–209`, `bin/disjuntor.py:3683–3689,3719–3724`

## 11/12 14:24 · sessao a7ff2f1b6695 · - · - · origem=Ronald (tmux)

**Q1 confere na cópia.** A C2 indica a leitura e a recusa da porta do laudo, os leitores acionados pelo ESTADO, a soma parcial do placar, as guardas de retomada, o CLI de pisos e a regex do ID real. Isso resolve a primeira divergência do contrato. `bin/disjuntor.py:2745–2761,2798–2815,4306–4308,4457–4475,4551–4573,4750–4769,928–936,967–997` `bin/gerar_estado.py:295–299` `bin/orcamento_contexto.py:398–418,504–513` `bin/hook_stop_fila1.py:1531–1536`

**aval nao confere: duas âncoras do aval literal estão deslocadas na cópia.** `:463` é vazia e antecede `dir_subagentes`. `:3936` contém a condição da porta do censo de Agent. B3 incremental e `_cache_do_dia` estão identificados pelas suas implementações. O trecho `:965–991` cobre a retomada até parte da guarda de cauda. `x_aval.txt:1` `bin/disjuntor.py:463–468,967–997,1051–1055,3934–3939,4457–4475`

**Q5 tem nova divergência no diff da Q6.** O censo por nome de arquivo e módulo dá 37 sem o wrapper, 39 com o wrapper. Os dois adicionais são `test_acorda.sh` e `test_codex_sonda.sh`. O host percorre todo o glob `test_*.sh`. `bin/codex_pergunta.sh:293–302` `bin/tests/test_acorda.sh:61,813` `bin/tests/test_codex_sonda.sh:2,11` `bin/suite_impacto_host.sh:5–23` `bin/suite.sh:255–273`

O selo identifica o mutante `b` e exige sentinela na parcial. Outro caso extrai a regex real de `_ag`, mas admite ausência de match mesmo na entrada com ID real. O Stop inclui todos os B1 já disparados na parcial com sentinela. O RELATO atribui `python3 -` ao Bash da sessão. A execução dos selos, o laudo original, a atribuição observada em produção e a identidade Git da cópia ficam [nao verificado]. `bin/tests/test_leitura_transcript_com_teto.sh:18–21,116–130,262–286` `bin/hook_stop_fila1.py:1715–1720` `app/docs/RELATO.md:1236`

## 11/12 14:23 · sessao cfc54dbf85de · - · - · origem=Ronald (tmux)

**Q2 e divergência 2 seguem vermelhos quanto ao SHA.** `aval nao confere: “sha do arquivo” foi convertido em identidade composta`. A v4 tem uma identidade, compartilhada pelo B3 e pelo cursor. Ela calcula SHA-256 sobre a concatenação dos bytes de `disjuntor.py` e `orcamento_contexto.py` e guarda 16 dígitos hexadecimais. A C2 faz dessa aplicação a múltiplos arquivos a regra para v5. O comentário do B3 vincula a invalidação à troca do código do disjuntor. A equivalência com o insumo literal do aval fica [nao verificado]. `x_aval.txt:1` `bin/disjuntor.py:479–490,823–829,920–922,967–980,1035–1039` `CLAUDE.md:31–32` `app/docs/LEIS.md:62`

- Os achados 5–8 entram expressamente no aceite da mesma volta. O selo identifica o mutante `b`, a regex do sentinela e a parcial do B1 no Stop. O RELATO atribui `python3 -` ao Bash da sessão. Laudo original, morte do mutante, execução do chamador e fecho dos quatro na candidata ficam [nao verificado]. `x_aval.txt:1` `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–332` `bin/hook_stop_fila1.py:1531–1536,1715–1720` `app/docs/RELATO.md:1236`
- O wrapper extrai `thread_id` e erros do JSONL de `codex exec --json`, com `grep` que pode chegar ao EOF. Entra no inventário. Se alterado, está na alçada pétrea do Opus. Exigência de persistir posição entre chamadas distintas desse JSONL fica [nao verificado]. `bin/codex_pergunta.sh:293–302,995–1005,1073–1088,1142–1150,1169` `app/docs/PROMPTS.md:3663` `CLAUDE.md:268–275`
- A C2 preserva a próxima vaga à frente da PAREI-ESTACIONA e a proibição de mexer em `prlimit` e cerca antes do pouso. O arquivo da cópia chama ambos os hooks diretamente por `python3`, e as referências externas de contenção do V3 não comprovam o que foi carregado em produção [nao verificado]. `x_aval.txt:1` `.claude/settings.json:3–10,62–69` `app/docs/PROMPTS.md:3663`
- `aval nao confere: referências :463 e :3936 estão deslocadas na cópia`. A primeira é uma linha em branco e a segunda fica no censo de abertura de `Agent`. `:965–991` alcança o início da retomada B3. `_cache_do_dia` está em `:4457–4475`. A C2 já localiza esse leitor corretamente. `x_aval.txt:1` `bin/disjuntor.py:458–468,965–991,3928–3940,4457–4475`
- O C1 exige a demonstração de zero leitores sem teto, e o aval nomeia `grep` para essa prova. O método literal fica sem menção expressa no aceite. `x_aval.txt:1` `x_contrato_c2.md` [nao verificado quanto à numeração física].

## 11/12 14:23 · sessao 105e65ff4544 · - · - · origem=Ronald (tmux)

Q5 diverge. O censo dá 39 `test_*.sh` nos seis nomes, aplicando a regra textual do `JUIZ-FECHADA`. A C2 omite `test_acorda.sh` e `test_codex_sonda.sh`, ambos com referência literal ao wrapper. A bateria host final percorre todo o glob da candidata, e a inteira verde continua devida antes do Opus final. Resultados [nao verificado]. `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`

Q3, Q4 e Q6 conferem no texto. C2 preserva zero juiz novo, o padrão documentado e o rito do diff único em `wt-*` sob Opus construtor e Opus final. O B3 guarda o merge e a fila pendente permanece como aviso. A proteção efetiva fica [nao verificado]. O comando Stop no settings da cópia chama diretamente `python3`, enquanto o relato do aval V3 documenta a contenção externa. `CLAUDE.md:58–72,220–223,268–278`, `app/docs/PLANO-PADROES.md:49`, `app/docs/GLOSSARIO.md:11`, `bin/disjuntor.py:2548–2555`, `bin/hook_stop_fila1.py:1961–1967`, `.claude/settings.json:3–13`, `app/docs/PROMPTS.md:3663`

O recibo exige chamada real do wrapper e verde, ou dispensa literal pelo rito. Recibo e hash autenticado [nao verificado]. `CLAUDE.md:193–207`, `bin/disjuntor.py:3683–3689,3718–3724`

## 11/12 14:21 · sessao f2a0c27b77d8 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: preservar a contagem da âncora materializada e selar o caso sem colisão | onde: app/chamados/services/validacao.py:850

1. **A validação direta de uma âncora sem colisão pode fechar a disputa com a contagem errada.** A validação materializa a âncora antes do lote, descarta o `True` da unidade e exclui o PK do lote. O lote começa em zero e repassa esse total à cauda. Na sonda sem banco, com sucesso do plantio simulado e as portas de validação e lote do commit, a validação retornou `validada`, mas a cauda recebeu `materializadas=0` e enviou a `fechar` o texto “Regularizacao granular: 0 pergunta(s) materializada(s).” A porta de fechamento persiste esse texto. **Acrescente** o resultado bem-sucedido da unidade ao total do lote que pula a âncora e sele uma validação direta sem colisão em que a cauda fecha. Exija uma tentativa, uma batida e resolução com total 1. O selo atual da validação direta cobre a colisão. `app/chamados/services/validacao.py:841–871` · `app/chamados/services/materializacao.py:2318–2324` · `app/chamados/services/materializacao.py:2474–2486` · `app/chamados/services/materializacao.py:2510–2529` · `app/chamados/models.py:2323–2334` · `app/chamados/tests/test_a27_recusa_com_dono.py:190–238`

### 1. Bloqueios da c7

- **Propagação e rollback da recusa da irmã — resolvido para os casos selados.** O diff da c8 abre o savepoint antes da releitura e inclui lâmpada, carimbo, motivo e ocorrência. Após o rollback, restaura a instância e seus caches e marca a própria exceção. A principal relança essa exceção antes de escrever uma recusa em seu nome, inclusive quando já tinha acumulado um diagnóstico. `app/chamados/services/materializacao.py:1914–1947` · `app/chamados/services/materializacao.py:2262–2282` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:277–326`
- **As quatro injeções passam pelo par.** O BUG-PAR falha durante a leitura da lâmpada da irmã, após conferir o carimbo gravado, após conferir o motivo salvo e após conferir a ocorrência inserida. Mantém também lavra e registro. O oráculo exige a mesma exceção, uma única entrada na porta de recusa para a irmã, a instância restaurada e as fotos anteriores de perguntas, atos e notas, sem batida nova. O retorno de colisão do registrador de batidas é simulado nesse selo. `app/chamados/tests/test_bug_par_projetado.py:1012–1025` · `app/chamados/tests/test_bug_par_projetado.py:1033–1111`
- **Quitação em commit real — resolvido no selo.** O `TransactionTestCase` usa pai resolvido e chama o beco real. Exige que o beco rode em autocommit com a `DEVOLUCAO` já visível e, no dia trancado, feche antes da cauda. A cauda jamais chama `fechar` nos dois controles. O retorno é `(0, 0, True)` no trancado e `(0, 1, False)` no aberto. A releitura de `fechada_em` vem da c7. O recorte registra 215 verdes na candidata. A lista nominal dessa execução fica [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:241–307` · `app/chamados/signals.py:241–252` · `app/chamados/services/materializacao.py:2519–2528` · `x_red_c8.txt:1`

### 2. Contrato do carimbo

**Cumprido no recorte testado.** A porta relê a célula e exige `is True`. `False`, `None` e `1` deixam a tripla vazia. A escrita passa por `carimbar` com autor e lavra estrita. A porta de identidade rejeita a via. Se o escritor retorna `False`, a ocorrência só sai quando muda o motivo. O A8 chama duas vezes e exige um carimbo pelo escritor canônico e uma ocorrência com autor. As falhas injetadas têm a propagação e o rollback descritos acima. `app/chamados/models.py:3683–3700` · `app/chamados/models.py:3768–3780` · `app/chamados/models.py:3808–3811` · `app/chamados/services/materializacao.py:1933–1947` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:98–193` · `app/chamados/tests/test_selo_a8_autor.py:59–79`

### 3. Escopo, estado e leitores

O diff fornecido mantém fora a emissão D1, a reforma dos leitores D2, a relavra D3 e `vigia_fio`. O delta acumulado também muda a devolução e a quitação e antecipa **toda** validação direta `data_hora` ainda sem carimbo, inclusive o sucesso sem colisão do bloqueio 1. Reusa `DEVOLUCAO` e `fechada_em`, sem coluna nova. `RECUSA_SEM_LASTRO` fica em memória e o materializador usa o retorno do escritor. A marca da exceção é lida pela principal. Regularizar, Fio e validação direta consomem o retorno do lote. O passivo compartilha a cauda, e cauda e beco consultam a mesma C7. `diff_c8.patch:1` · `app/chamados/services/validacao.py:309–322` · `app/chamados/services/validacao.py:841–874` · `app/chamados/models.py:3639–3647` · `app/chamados/services/materializacao.py:2262–2282` · `app/chamados/services/acoes_disputa.py:146–150` · `app/chamados/services/fio.py:941–945` · `app/chamados/services/passivo_validado.py:480` · `app/chamados/services/becos.py:25–35`

### 4. Mutantes e selos existentes

Reproduzi em memória as mortes pelo motivo esperado. **M1** perdeu a exceção nas seis injeções. **M1R** ainda propagou a exceção e falhou nas seis comparações da instância. **M2** fez a cauda tentar fechar de novo. A pista registra 12, 9 e 2 falhas, respectivamente, e 10 na base c7 com testes novos. As asserções individuais dos mutantes na execução com banco ficam [nao verificado]. `app/chamados/tests/e4_catracas.py:4–9` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:313–326` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:418–424` · `x_red_c8.txt:1–5`

O delta acumulado tira do selo estrutural F2 o vínculo exato entre `_carimbar_recusa` e a porta de identidade. A8 cobre a chamada substituta pela porta canônica, e o teste sem banco exige que a porta antiga rejeite a via. O teste da Central passou a carregar um carimbo legado na fixture e preservou as asserções do leitor. `app/chamados/tests/test_o261e_f2_porta_carimbo.py:553–573` · `app/chamados/tests/test_o261e_f2_porta_carimbo.py:902–908` · `app/chamados/tests/test_selo_a8_autor.py:59–79` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:189–193` · `app/chamados/tests/test_bug_par_projetado.py:291–310`

### 5. Exceções, relógio e travas

A recusa de colisão relança suas falhas, e a lavra estrita propaga a exceção antes do tratamento legado. O delta reutiliza os juízes existentes e passa um único `agora` ao carimbo, C6 e lavra. A ordem explícita segue Colaborador → Disputa → Chamado → Pergunta. Concorrência real [nao verificado]. `app/chamados/services/materializacao.py:1922–1937` · `app/chamados/services/materializacao.py:2262–2282` · `app/chamados/models.py:3692–3700` · `app/chamados/models.py:3747–3780` · `app/chamados/veredito_lavrado.py:263–286` · `app/chamados/models.py:3193–3220` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:158–173`

### 6. Pouso [nao verificado]

Além da suíte inteira e do opus final, falta corrigir o bloqueio 1. Rodei 42 testes sem banco, todos verdes, e conferi os hashes de conteúdo dos nove arquivos alterados com o diff anexado. A identidade Git integral da cópia, a suíte inteira, o opus final e os resultados de produção ficam [nao verificado]. `diff_c8.patch:1` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:25` · `app/chamados/tests/test_dia_batida_c1.py:1` · `CLAUDE.md:153–161`

## 11/12 14:21 · sessao d5d02f1424d9 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar a suíte Django | onde: app/manage.py:11

A etapa agora repete a trava na ordem Empresa → Colaborador quando a releitura aponta uma transferência. Cada divergência desfaz o `atomic` antes da nova tentativa. Fixei o limite em três tentativas. Se a empresa continuar mudando, `EntregaNaoTravada` sobe ao consumidor com o motivo e a última empresa relida. `app/chamados/services/fabrica_da_celula.py:449` `app/chamados/services/fabrica_da_celula.py:479` `app/chamados/reconciliador.py:1615`

Na reprodução A → B, K6 recebeu a competência 12/2026 de B. Com TXT vigente, o evento recebeu só `processado_em`, conservou `tentativas=2` e `erro='erro anterior'`, e a etapa fez zero chamadas ao previsto, ao leitor de cadastro e ao escritor de pauta. Com B aberta, houve uma emissão de 60 minutos. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:450`

**Execução.** Os três testes novos passaram em memória com dublês de persistência. `core.tests.test_medida_turno_do_par` passou com 43 testes pelo modo sem Django documentado no próprio módulo. O comando Django para os dois módulos parou na importação de `django.core`. A suíte Django de intervalo e a concorrência real no PostgreSQL ficam [nao verificado]. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:368` `app/core/tests/test_medida_turno_do_par.py:43` `app/manage.py:11`

**RED-CERTO**

- **Transferência.** Antes da cura, a c7 falhou com `EntregaNaoTravada` e elevou `tentativas` de 2 para 3. O mutante que suprime a repetição falhou na mesma asserção de preservação de `(tentativas, erro)`, com B vigente e com B aberta. `app/chamados/services/fabrica_da_celula.py:463` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:464`

```diff
-            if empresa_atual != empresa_id and not dono_ja_travado:
+            if False:
```

- **Folga regenerada.** Executei o mutante antes da cura e na candidata. A asserção `self.assertEqual(pautas, [])` recebeu uma pauta de 60 minutos. `app/chamados/services/fabrica_da_celula.py:472` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:487`

```diff
-            texto = _pauta_intervalo_por_emitir(atual, mes, ano)
+            texto = _pauta_intervalo_por_emitir(cel, mes, ano)
```

- **Limite.** Na c7, a asserção do motivo recebeu a recusa na primeira troca. Com o mutante sem limite, a quarta tentativa processou o evento e a mesma asserção recebeu `'erro anterior'`. `app/chamados/services/fabrica_da_celula.py:450` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:504`

```diff
-    for _ in range(limite):
+    while True:
```

```text
Confere a empresa efetiva antes de pautar intervalo abaixo do mínimo

OBRA: INTERVALO-ABAIXO-DO-MINIMO-1112-0912
Quem mais lê: o reconciliador marca o evento (app/chamados/reconciliador.py:1630), o comando expõe as falhas (app/chamados/management/commands/consumir_eventos_celula.py:31) e o DP lê a pauta na aba (app/pautas/views.py:29).
LEI-AKITA: origem=app/chamados/services/fabrica_da_celula.py:463, testemunha=app/folha/export.py:661, RED=app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:464, quem-mais-le=app/chamados/reconciliador.py:1623 e app/pautas/views.py:29, juizes novos=0, padrao=idempotencia pela chave do fato
```

## 11/12 14:19 · sessao 7568c087823a · PAR-PELO-TURNO · construtor · origem=Code

Entrega parcial em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1), com a classificação das 18 ocorrências, as causas, os mutantes e a mensagem de commit proposta. [nao verificado]

Corrigi os testes de consulta, herança e PDF. O módulo C11 passou com 8 testes. As sondas em memória de herança e saída posicional passaram na candidata e falharam com os mutantes. [RED-CERTO](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:36) [nao verificado]

**Restam 12 falhas do Partido.** Os gabaritos da main exigem cortar a cauda no marco. O item 3 exige conservá-la no trabalhado, com a base de HE recortada. Mantive os dois conjuntos de asserções e documentei o conflito reproduzido. [Bloqueio da cauda](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:28)

A tentativa com os 45 labels parou antes da descoberta por falta de `django.core`. O resultado da bateria completa e dos testes de porta com ORM segue [nao verificado]. [Bateria](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:42) [nao verificado]

## 11/12 14:19 · sessao 93a9174f52f6 · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir as referencias e explicitar o escopo literal, depois reconferir antes do v5 | onde: bin/disjuntor.py:2592

**DIVERGE nos quesitos 1 e 2.** A porta do laudo e o caminho do ESTADO estão citados em trechos que não demonstram essas leituras. O aceite numerado também precisa preservar expressamente as condições do aval sobre a identidade do B3 e os achados 5–8. A conferência cobre o conteúdo da cópia fornecida. Hash Git da cópia, base viva, disparo do laço de 2 para 4, recibo da reconferência e execução em produção **[nao verificado]**. `bin/disjuntor.py:2592–2608,2745–2761,4551–4573` `x_aval.txt:1` `x_contrato_c.md:22–29` `CLAUDE.md:193–207`

### 1. Referências na cópia

| Referência do contrato | Conferência |
|---|---|
| `bin/disjuntor.py:864–927` | Existe. Cobre o handback, a decodificação e o selo da entrada, a identidade comum e a constante da guarda de cabeça. A função que lê a cabeça começa em `:928` e a retomada em `:967`. Para sustentar C3, citar também `bin/disjuntor.py:928–936,967–997`. |
| `bin/disjuntor.py:967–997` | Confere. Valida selo, código, dispositivo, inode, tamanho, cabeça e cauda. Uma alteração no meio que preserve essas guardas pode deixar passar o resumo antigo. O caminho da reprovação ao merge está em `bin/disjuntor.py:1496–1516,1964–2004,2548–2555,4315–4320`. |
| `bin/disjuntor.py:1015–1033,1063–1080` | Confere. O laço verifica o orçamento antes de `readline`, aplica o teto de linha e pode devolver parcial. O cursor lê o transcript antes de gravar a entrada sob a trava do estado. O teto nominal por chamada pode ser ultrapassado pela última leitura de linha. `bin/disjuntor.py:476,493,1015–1033,1063–1080` |
| `bin/disjuntor.py:2592–2608` | **Diverge para a porta do laudo.** O trecho fecha a checagem do merge e introduz a documentação do recibo. Para a leitura de papel e obra do transcript e a recusa no PreToolUse, citar `bin/disjuntor.py:2745–2761,2798–2815,4306`. |
| `bin/disjuntor.py:4395–4416,4457–4475,4595–4614` | `:4457–4475` é `_cache_do_dia` e pode devolver soma parcial sem sinalização. `:4395–4416` cobre falha do juiz do aval e entrada do PreToolUse. `:4595–4614` descreve o censo operacional. Para os leitores do ESTADO, citar `bin/gerar_estado.py:295–299` e `bin/disjuntor.py:4551–4573,4750–4769`. |
| `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720` | Conferem para guarda do `/clear`, consumo do piso pendente e recado B1. O filtro que só aceita ID real no recado de espera está em `bin/hook_stop_fila1.py:1531–1536`. |
| `bin/orcamento_contexto.py:317–395` | Confere para a máquina do piso, as duas derivações de marco, o primeiro turno e o retorno parcial. Para o CLI, o `:320` citado no censo cai na docstring. As âncoras são `bin/orcamento_contexto.py:398–418,504–513`. |
| `bin/gerar_sessao.py:45–76`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `bin/gerar_codex_estado.py:77–104` | Conferem. `acoes` e os três caminhos de sessão Codex iteram sem teto de linha. `respostas` carrega o JSONL inteiro antes de separar as linhas. `bin/gerar_sessao.py:45–76` `bin/codex_limite_estado.py:99–124,131–162,185–213` `bin/gerar_codex_estado.py:77–104` |

Os anexos mencionados como `x_confere_v4_r.md`, `x_mutantes.txt`, `x_msg_commit.txt` e `x_selos.txt` ficam **[nao verificado]** como fontes diretas. A contagem de quatro está na primeira linha do pré-verificador fornecido. `x_contrato_c.md:3,12,18,24,26,29` `x_preverif_v4_r.md:1`

### 2. Escopo literal do aval

- **Entram no censo** `gerar_sessao.py`, chamado pelo `relato.sh`, `_cache_do_dia`, `_agentes_24h`, a porta do laudo, o CLI de pisos e os leitores dos JSONL de sessão Codex, inclusive `ESTADO → disjuntor.ler → tokens_por_papel`. A chamada indireta pelo ESTADO e o teto por linha já existente em alguns caminhos mantêm esses leitores no censo da porta comum. `x_aval.txt:1` `app/docs/PROMPTS.md:3663` `bin/relato.sh:52–57` `bin/gerar_estado.py:295–299` `bin/disjuntor.py:2745–2761,4457–4475,4551–4573,4750–4769` `bin/orcamento_contexto.py:398–418,504–513` `bin/codex_limite_estado.py:99–124,131–162,185–213` `bin/gerar_codex_estado.py:77–104`
- **O wrapper deve aparecer no inventário.** Ele lê o JSONL de eventos produzido por `codex exec --json`; os `grep` podem chegar ao EOF e os limites de saída vêm depois da leitura. O V3 inclui leitura de `transcript/jsonl` em `bin/`, o que dá base para incluí-lo. A extensão literal da porta de **retomada** da v4 a esse JSONL por chamada fica **[nao verificado]**. `stderr`, `chamadas.log` e `limite.log` são fontes operacionais distintas. C não fixa um arquivo a editar. Se o JSONL do wrapper ficar no universo obrigatório da porta comum, os `grep` atuais precisam sair desse caminho, e eventual alteração em `codex_pergunta.sh` é pétrea. `x_aval.txt:1` `x_contrato_c.md:9,22–23` `app/docs/PROMPTS.md:3663` `bin/codex_pergunta.sh:293–302,995–1005,1073–1088,1144–1150,1169` `bin/codex_limite_estado.py:20–55`
- **O aceite precisa preservar as condições literais.** C mantém o cursor incremental, reinício e prova do prefixo, e exige matar `b` e `encolhe`. C2 pede identidade SHA única, mas deixa aberta a composição do hash. A cópia usa um SHA sobre `disjuntor.py` e `orcamento_contexto.py`; o aval pede a regra do B3, “sha do arquivo”. C4 cobre a parcial de B1 e o efeito do sentinela. A correspondência desse caso com a “regex do nao-sei” do aval fica **[nao verificado]** sem o laudo original. O texto atribui o `python3 -` ao Bash da sessão, como o RELATO, mas C6 não explicita a evidência de fechamento desse achado na mesma volta. A ordem à frente de PAREI-ESTACIONA continua no aval. `x_aval.txt:1` `x_contrato_c.md:23–29` `bin/disjuntor.py:479–490,920–922,967–997` `bin/hook_stop_fila1.py:1531–1536,1715–1720` `app/docs/PROMPTS.md:3604` `app/docs/RELATO.md:1236`

### 3. Juiz novo e contenção

**Confere no texto.** C conserva os juízes existentes, exige zero juiz novo e manda preservar `prlimit` e cerca. A unificação da leitura e da retomada cabe nessa redação. A prova final continua vinculada aos caminhos reais, com B3 guardando o merge da obra e a fila pendente como aviso no Stop. A implementação da v5 e a contenção efetivamente carregada em produção ficam **[nao verificado]**. `x_contrato_c.md:12,23–27` `x_aval.txt:1` `CLAUDE.md:70–72` `app/docs/CORTES.md:635–638` `app/docs/PROMPTS.md:3663`

### 4. Padrão do recibo

**Confere.** `single source of truth / um juiz por pergunta` existe literalmente no plano e consta entre os termos aceitos no campo `padrao=`. O glossário registra `Single Source of Truth / Aggregate Root` e o alias `celula soberana / fonte unica`. `app/docs/PLANO-PADROES.md:49,53–62` `app/docs/GLOSSARIO.md:11` `CLAUDE.md:58–66`

### 5. Selos

**Os 24 por nome de arquivo conferem na cópia.** `x_preverif_v4_r.md:1` `bin/codex_pergunta.sh:293–302`

- `bin/tests/test_censo_antes_da_vaga.sh:16`
- `bin/tests/test_codex_n_vagas.sh:29`
- `bin/tests/test_codex_pergunta.sh:86`
- `bin/tests/test_cpuset_de_teste.sh:23`
- `bin/tests/test_disco_estado.sh:30`
- `bin/tests/test_handoff_sessao.sh:145`
- `bin/tests/test_hook_esperando_com_prova.sh:199`
- `bin/tests/test_hook_estado_e_a_coluna.sh:36`
- `bin/tests/test_hook_le_o_marcador.sh:23`
- `bin/tests/test_hook_nao_cobra_congelado.sh:10`
- `bin/tests/test_hook_nao_escreve_parei.sh:11`
- `bin/tests/test_hook_nao_para_por_processo.sh:21`
- `bin/tests/test_hook_parei_casa_id_inteiro.sh:36`
- `bin/tests/test_hook_parei_com_andavel.sh:13`
- `bin/tests/test_hook_parei_so_lei.sh:23`
- `bin/tests/test_hook_parei_trava_o_item_em_curso.sh:16`
- `bin/tests/test_hook_stop_borda.sh:49`
- `bin/tests/test_hook_stop_saida_valida.sh:14`
- `bin/tests/test_hook_stop_vivo.sh:4`
- `bin/tests/test_mao_unica.sh:9`
- `bin/tests/test_parei_estaciona_so_a_obra.sh:21`
- `bin/tests/test_rc_sem_colher.sh:3`
- `bin/tests/test_relato_prova_no_stop.sh:12`
- `bin/tests/test_wrapper2_lista_fechada.sh:4`

**Os três por nome de módulo também conferem.** `bin/codex_pergunta.sh:293–302`

- `bin/tests/test_interrompidas_estado.sh:15`
- `bin/tests/test_raias_viva.sh:11`
- `bin/tests/test_volta_intermediaria_rc.sh:4`

O censo na cópia para os **seis** nomes pedidos dá **37 `test_*.sh`**. Além dos 27 acima, aparecem `bin/tests/test_agente_no_modelo.sh:7`, `bin/tests/test_b3_solta_sozinho.sh:12`, `bin/tests/test_disjuntor.sh:31`, `bin/tests/test_leitura_transcript_com_teto.sh:36`, `bin/tests/test_orcamento_contexto.sh:24`, `bin/tests/test_verificador_grava_so_laudo.sh:7`, `bin/tests/test_codex_estado.sh:12`, `bin/tests/test_codex_estado_evento.sh:27`, `bin/tests/test_codex_limite.sh:3` e `bin/tests/test_codex_papel_estado.sh:46`. `_saida_do_stop.sh` também casa por módulo e é auxiliar, fora do glob de execução da bateria host. `bin/tests/_saida_do_stop.sh:11` `bin/suite_impacto_host.sh:5–23`

A bateria host e a inteira são devidas na candidata antes do Opus final. Seus resultados ficam **[nao verificado]**. `bin/suite.sh:255–273` `.claude/skills/cura-e-selos/SKILL.md:38–51`

### 6. Alçada da construção

**A lista é mista.** Pela classificação por caminho, `disjuntor.py` e `hook_stop_fila1.py` são Opus, assim como `codex_pergunta.sh` se houver alteração e os selos que casarem no `JUIZ-FECHADA`. `gerar_sessao.py`, `orcamento_contexto.py`, `codex_limite_estado.py` e `gerar_codex_estado.py` são da raia Codex quando estiverem em fatia de `bin/` comum. `bin/codex_pergunta.sh:293–302,347–357` `CLAUDE.md:249–259,268–278`

A cláusula também decide **por diff**. Se a candidata vier num único diff que toca a pétrea, o Opus constrói em `wt-*` e o Opus final completo carimba. Se houver diffs separados, a fatia comum cabe ao Codex e a pétrea ao Opus. A regra de abertura exige ao menos um caminho elegível em `ARQUIVOS:`. `CLAUDE.md:220–223,268–278`

**Veredito final — DIVERGE nos quesitos 1 e 2.** Corrigir as âncoras e fechar o texto do aceite pelo aval literal. Antes do construtor, vale a reconferência verde com prova da chamada real pelo wrapper e recibo do escritor existente, ou dispensa literal quando exigível. `CLAUDE.md:193–209` `bin/disjuntor.py:3683–3687,3721–3724`

## 11/12 14:18 · sessao ff701f0531fb · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

F7 implementada. O [relatório de entrega](./r.md:1) contém o recorte Django, sete mutantes aplicáveis com `git apply` e a mensagem de commit.

- O selo AST exige uma chamada à autoridade e uma atribuição em cada porta. Rejeitou a segunda chamada pelo alias, a sobrescrita por `_exp` e o texto de edição que descartava a fonte. [Selo](./ponto/tests/test_contract_competencia_lavrada.py:26)
- A ressuscitada paga fica no histórico do app e na fila do DP. O silêncio ressuscitado sem âncora publica `decidir/admin` com link para a pergunta na tela administrativa de disputas. [Partição](./chamados/services/pergunta_no_app.py:106) · [Montagem](./chamados/services/tarefa_do_dia.py:842)
- O aviso de ausência identifica o colaborador pelo nome completo e informa por que a contagem do TXT é indeterminada. Erros de layout continuam subindo. [Aviso](./folha/export.py:811) · [Pauta](./ponto/services/ausencia.py:278)

As sondas em memória reproduziram as falhas da base e rejeitaram os sete mutantes. Os REDs pelo ORM, a suíte Django e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [Recibos](./r.md:10)

## 11/12 14:16 · sessao 129822ac7a49 · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: registrar o LAÇO #8, conferir o aval e submeter o redesenho ao verificador | onde: CLAUDE.md:193

**DECIDIDO PELA LEI CLAUDE.md 7b PARADA 3, LEI-PELO-CODEX (c), e L-123: (C) REDESENHAR | contestavel.** O c46 e o c47 apontam para o mesmo c33 (`:125` → `:119`) com `3 → 3` bloqueios, após decisões A nos laços #6 e #7. A sequência informada desde c44 é `:120 → :88 → :125 → :119`, sempre com três bloqueios. Os dois primeiros laudos ficam [nao verificado]. O c47 já espera o término da thread, mas as duas sondas mostram que o perfil pode ser desligado durante a finalização e que uma exceção pode ficar só no `stderr` descartado. A L-123 exige tratar a classe. A L-110, o corte REFERENCIA-E-A-LEI e a L-114 sustentam uma prova da origem do valor e uma bateria pela regra. A obra segue na raia SOBRA. `CLAUDE.md:193` · `app/docs/LEIS.md:136` · `app/docs/LEIS.md:144` · `app/docs/LEIS.md:154` · `app/docs/CORTES.md:391` · `app/docs/CORTES.md:462` · `app/docs/BACKLOG.md:9` · `app/docs/BACKLOG.md:830` · `x_decisao_1355_r.md:3` · `x_verif_c46_r.md:1` · `x_verif_c47_r.md:1` · `x_verif_c47_r.md:5`

### Contrato C

1. **Censo do piso.** Trocar o perfil de threads por resolução estática por ponto de uso, a mesma para descobrir leitores, contar chamadas e diagnosticar opacidade. Preservar a fronteira `NAO VARRE`, as 11 chamadas em 7 sítios por multiplicidade e os 3 chamadores da composição. Delegação assíncrona opaca na cadeia do piso dá RED na origem. Os dois escapes da c47 entram como controles de delegação opaca, com o RED decidido pela análise da cadeia. `x_contrato_v2.md:12` · `x_contrato_v2.md:31` · `x_verif_c47_r.md:5`
2. **Casos do censo.** Reimportação posterior dá RED e anterior fica verde, no módulo e na função. Tupla indexada, alias reexportado e estrela com `__all__` literal importado contam no consumidor. Estrela externa sem vínculo fica verde. Publicação opaca consumida dá RED no arquivo e na linha de origem, inclusive dentro do mesmo módulo. `x_contrato_v2.md:31` [nao verificado]
3. **Independência do R1.** Preservar o selo de independência e a ocupação posicional. Pelo caminho `Command.handle → carregar_periodo → CSV`, fixar batidas e cadastro, variar a resposta do espelho entre vazia e um valor divergente e exigir o mesmo valor do R1 pela regra. Com espelho fixo, mudar um insumo real da fixture e exigir a mudança prevista no R1. O mutante que entrega ao comparador o valor vindo do espelho tem de morrer. É a prova proposta para o item 1 do TUDO-ANDA, conforme descrito no laudo. `app/docs/RELATO.md:24` · `app/docs/RELATO.md:1255` · `app/docs/PROMPTS.md:1111` · `x_verif_c47_r.md:13`
4. **Bateria focal.** Preservar M1–M7, os switches aplicáveis, as precedências, os empates e os controles `35`, `45` e `20 → 30`. Pelo ORM real, conferir previsto `300` com bruto `480`, previsto `0` com consulta de `480` e CSV `60`, e perda da praça com `30 → 100`, motivo e contador. Manter as quatro bordas devidas `0/15/15/60` e exigir aplicado `15` a `241` e `360` nos dois switches. Os mutantes só do aplicado `241 → 240` e `360 → 361` devem dar, respectivamente, `0` e `60`, com devido `15`. `x_contrato_v2.md:46` · `x_verif_c47_r.md:7` · `x_verif_c47_r.md:17` · `app/escala/models.py:17` · `app/ponto/motor_calculo_v2.py:2084`
5. **Pronto do construtor.** Diff só de testes, `juizes novos=0`, `padrao=fitness function`, original verde e cada mutante isolado vermelho na asserção prevista. Entregar à sessão os casos e comandos reproduzíveis. O censo decide sobre vínculos no fonte e a testemunha decide sobre o valor entregue ao comparador. Ambos têm controles positivos e REDs próprios, sem depender do ciclo de vida de um perfil. A execução do redesenho fica [nao verificado]. `x_contrato_v2.md:14` · `app/docs/PLANO-PADROES.md:57` · `CLAUDE.md:22` · `app/docs/LEIS.md:144`

### Quem fecha cada bloqueio

- **1 é do construtor.** Implementar o censo e os controles do contrato C. **2 é dividido.** O construtor fecha a lacuna de `241` e entrega os testes e mutantes. A sessão roda e colhe o recibo focal: SHA completo, Python, labels efetivos, relação nominal, ID e razão exata do skip, REDs iniciais de M6/M7 e original/mutantes no ORM por caso e switch, com asserção, esperado e observado. Para a c47, o laudo reporta `Ran 81`, `skipped=1` e 55 métodos nos labels propostos. A relação que fecha os 81, o skip e o vínculo ao SHA completo ficam [nao verificado]. Para a nova candidata, o recibo fecha a contagem efetiva dela. `x_verif_c47_r.md:7` · `x_verif_c47_r.md:9` · `x_verif_c47_r.md:17` · `x_recorte_c47.txt:1` · `app/core/tests/test_ambiente_do_run.py:50`
- **3 é da sessão, inteiro.** Antes de despachar, conferir o literal no vivo, registrar `DESENHO ORACULO-E6-43-DEFEITOS` com lei aceita pelo B3, resposta, sítio e ID do aval, baixar a pergunta e o congelamento como `RESPONDIDA` e apresentar os registros dos laços #4 a #7 e a linha do #8. Conferir o `AVAL-CONFERIDO` se exigível. Esses registros ficam fora da encomenda do construtor. Para pousar, comprovar primeiro o pouso do comboio exigido por `COMBOIO-PELA-REGRA-1012-2130`, depois a inteira certificada no SHA de pouso, o opus final novo e a `LEI-AKITA` no corpo do commit efetivo. Pouso do comboio, certificação e aprovação ficam [nao verificado]. `CLAUDE.md:58` · `CLAUDE.md:193` · `CLAUDE.md:204` · `.claude/skills/paradas-e-avais/SKILL.md:35` · `bin/disjuntor.py:1015` · `bin/pista_certifica.sh:6` · `x_verif_c47_r.md:11`

**Corte a conferir.** O c47 relata que recebeu o literal de `TUDO-ANDA-1012-1745`. O texto integral desse aval e o de `COMBOIO-PELA-REGRA-1012-2130` ficam [nao verificado] nesta cópia. O corte necessário é o que levanta o congelamento do QUATRO item 3 e responde que o R1 calcula o dia por **batidas + cadastro + regra**, entregando o valor pronto ao comparador. A L-110 fixa a referência, a L-114 fixa a certificação e a L-123 rege o desenho do selo. O descongelamento depende do aval literal. Se ele conferir, a sessão registra a resposta pela PARADA 4. Se faltar no vivo, a sessão sobe a linha abaixo e segue a fila independente, pela PARADA 3 e pela L-117. `x_verif_c47_r.md:11` · `app/docs/PROMPTS.md:3658` · `app/docs/PROMPTS.md:3660` · `app/docs/PROMPTS.md:3670` · `app/docs/RELATO.md:1` · `app/docs/RELATO.md:24` · `app/docs/RELATO.md:1255` · `CLAUDE.md:174` · `CLAUDE.md:202` · `app/docs/LEIS.md:138`

> `lei: ORACULO-E6-43-DEFEITOS — 3→3 bloqueios. Falta o aval que levanta o QUATRO item 3 e confirma a fonte do valor do R1. (a) Liberar com batidas + cadastro + regra, com custo de provar a independência e rodar a bateria em banco de teste. (b) Manter congelada até indicar a fonte, com custo de adiar a volta da obra.` `CLAUDE.md:174` · `CLAUDE.md:201` · `app/docs/RELATO.md:1` · `app/docs/RELATO.md:1255`

## 11/12 14:14 · sessao 3cc56a1aef4f · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: conferir a decisao e o contrato C antes de abrir nova vaga Opus | onde: bin/disjuntor.py:864

**DECIDIDO PELA LEI L-004, L-081 e CLAUDE.md 7b(c): C, redesenhar a prova de retomada e a leitura comum, mantendo o escopo do aval | contestavel.** Os laudos nomeiam o mesmo arquivo e a contagem subiu de 2 para 4. O item (c) dispara. A sessão confere e aplica a decisão e registra o disparo antes de abrir outro construtor para esta obra. A fila independente segue. `x_confere_v4_r.md:1`, `x_preverif_v4_r.md:1`, `CLAUDE.md:185–213`, `app/docs/LEIS.md:62,108`

A v4 deixou dois problemas na origem. As guardas de cabeça e cauda deixam o meio do prefixo sem prova, e o teto introduziu falhas que chegam a decisões permissivas. A solução precisa mudar como o leitor prova o prefixo e como entrega leitura incompleta aos consumidores. O corte vigente mantém o B3 no merge da obra e a fila pendente como aviso no Stop. `x_preverif_v4_r.md:1`, `bin/disjuntor.py:979–997,1015–1027,1063–1080` (v4), `app/docs/CORTES.md:635–638`, `app/docs/LEIS.md:59–60,108`

| Bloqueio | Destino e condição para baixar a contagem | Lei faltante |
|---|---|---|
| **1. Censo** | **Fica inteiro.** `gerar_sessao.py` e `_cache_do_dia` estão expressos no aval. `_agentes_24h` e os leitores de sessão Codex também entram no censo, inclusive o caminho do ESTADO que chama `tokens_por_papel`. Incluir a porta do laudo, o CLI de pisos e os eventos de sessão do wrapper. Fechar com inventário por chamador, teto efetivo e prova de passagem pelo leitor comum. `x_aval.txt:1`, `bin/gerar_sessao.py:45–76`, `bin/relato.sh:57`, `bin/disjuntor.py:2592–2608,4395–4416,4595–4614`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `bin/gerar_codex_estado.py:77–104`, `bin/orcamento_contexto.py:320`, `bin/codex_pergunta.sh:1144–1150,1169` | **Nenhuma.** L-004 e o aval fixam o alcance. Distinguir transcript de sessão, registro operacional e fixture é decisão técnica demonstrável por arquivo e chamador. `app/docs/LEIS.md:62`, `CLAUDE.md:180–192`, `app/docs/BACKLOG.md:2898` |
| **2. Retomada B3** | **Fica.** Só reutilizar resumo com prova de que todo o prefixo continua válido. O caso que fecha o bloqueio reescreve apenas o meio, no mesmo inode e com o mesmo tamanho, introduz `REPROVADO` e demonstra que a decisão efetiva do merge o considera. O acréscimo normal ainda precisa preservar o ganho de I/O. A mesma exigência de validade vale para os outros resumos do leitor comum. `x_aval.txt:1`, `bin/disjuntor.py:967–997,1496–1516,1964–2004,2548–2555` (v4), `bin/tests/test_b3_solta_sozinho.sh:1609–1634` (v4), `app/docs/BACKLOG.md:2371` | **Nenhuma.** L-081 resolve a direção da guarda e JULGA-B3-INCREMENTAL fixa o mesmo juiz e a leitura incremental. `log imutavel / outbox` é um padrão catalogado. A garantia de que os produtores desses transcripts preservam o prefixo está **[nao verificado]**. A lacuna é de prova técnica. `app/docs/LEIS.md:108`, `app/docs/PROMPTS.md:3604`, `app/docs/PLANO-PADROES.md:53–62`, `CLAUDE.md:180–184` |
| **3. Teto, colisão e escapes** | **Fica.** Linha longa e trava ocupada devem resultar em conclusão provada ou pendência explícita, sem converter falha de leitura em agente ausente, B1 liberado ou B3 apto a liberar. A parcial mantém o `/clear` adiado e o recado dos B1 já disparados. O piso fica pendente até o marco e o primeiro turno certos. JSON válido com escape precisa chegar ao mesmo juiz. `bin/disjuntor.py:527–546,607–626,641–705,1015–1033,1063–1080` (v4), `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720` (v4), `bin/orcamento_contexto.py:354–395` (v4) | **Nenhuma.** L-081 e a vedação de afrouxar bloqueios resolvem a direção. Recuperar a leitura ou conservar a decisão pendente é escolha técnica sob a regra existente. `app/docs/LEIS.md:108`, `app/docs/PROMPTS.md:3663`, `CLAUDE.md:180–184` |
| **4. LEI-AKITA** | **Fica.** Unificar os laços que aplicam o teto e a derivação de marco e primeiro turno. Tratar a falha na origem e fazer o placar sinalizar leitura parcial. Preservar a recusa da porta do laudo quando faltar prova da obra. O commit deve declarar os seis campos e realizar `padrao=single source of truth / um juiz por pergunta`, com zero juiz novo. `bin/disjuntor.py:493–511,1015–1033,2745–2761,4457–4475` (v4), `bin/orcamento_contexto.py:317–374` (v4), `x_msg_commit.txt:43`, `CLAUDE.md:11–23,58–66` | **Nenhuma.** L-001/L-002 e o corte PADRAO-NA-CURA já respondem. O `n/a (instrumento)` no recibo não identifica o padrão que esta cura deve realizar. `app/docs/LEIS.md:59–60,144`, `app/docs/CORTES.md:462` |

**Redução de escopo.** A leitura integral em fluxo, com teto de linha e decisão conservadora quando a leitura falhar, elimina o contraexemplo do **resumo antigo** do item 2. Ela ainda precisa provar consistência diante de mudança durante a leitura. **Como substituição do cursor incremental, fere o aval atual:** o aval escolhe o cursor e JULGA-B3-INCREMENTAL exige a retomada por arquivo. Além disso, teto por linha limita a alocação da leitura, enquanto o total relido pode chegar ao arquivo inteiro. `x_aval.txt:1`, `app/docs/LEIS.md:62`, `app/docs/BACKLOG.md:2371`, `app/docs/PROMPTS.md:3604`, `bin/disjuntor.py:892–927`

Se o aval for revisto para separar pousos, o destino de **(1)** seria uma fatia própria de leitores de transcript fora dos hooks, incluindo relato, ESTADO, Codex e CLI, consumindo a mesma porta. O destino de **(2)** seria uma cura de `JULGA-B3-INCREMENTAL`. São destinos técnicos condicionais. Tirar `gerar_sessao.py`, `_cache_do_dia` ou a prova do B3 agora deixaria condições expressas do aval abertas. A porta do laudo permanece com o caminho protegido do PreToolUse. `x_aval.txt:1`, `app/docs/BACKLOG.md:2371,2898`, `CLAUDE.md:189–207`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`, `bin/disjuntor.py:2592–2608,2658`

**Selos.** **Os 24+3 do item 7 são devidos antes do Opus final**, na árvore candidata. Os três adicionais entram por nome de módulo. O `JUIZ-FECHADA` confirma o alcance por nome e define a alçada pétrea. A regra de execução vem da bateria host e da inteira verde antes do Opus final. A regra de economia das voltas intermediárias seleciona pelo diff e não dispensa a prova final. As seis caudas fornecidas deixam o resultado dos 27 e da inteira **[nao verificado]**. Recalcular o censo se a candidata tocar mais arquivos. `bin/codex_pergunta.sh:293–302`, `bin/tests/test_interrompidas_estado.sh:15`, `bin/tests/test_raias_viva.sh:11`, `bin/tests/test_volta_intermediaria_rc.sh:4`, `bin/suite.sh:255–273`, `bin/suite_impacto_host.sh:5–23`, `.claude/skills/cura-e-selos/SKILL.md:38–51`, `app/docs/BACKLOG.md:2894`, `x_selos.txt:1–22`

### Contrato C

1. Fechar o censo na candidata integrada à base de pouso. Declarar por chamador a fonte, o teto de linha, o orçamento de bytes por chamada e a memória retida. Demonstrar zero leitor de transcript sem teto no universo do aval. `x_aval.txt:1`, `CLAUDE.md:22–23,29–34`, `app/docs/BACKLOG.md:2898`
2. Usar uma porta de leitura e retomada, uma identidade SHA do código que interpreta os resumos e os juízes existentes. Preservar o papel e a obra da porta do laudo, o veredito B3 e o primeiro turno do piso. `x_aval.txt:1`, `bin/disjuntor.py:792–833,2592–2608`, `bin/orcamento_contexto.py:278–317`
3. Exigir prova do prefixo antes de usar o resumo em decisão. Sem prova, reiniciar pela mesma porta e manter a decisão pendente até obter leitura suficiente. Cobrir reescrita no meio, append, troca de inode, truncamento com cauda provisória e mudança de código. Isolar o caso `encolhe` de modo que a guarda da cabeça continue passando. `bin/disjuntor.py:864–927`, `bin/tests/test_leitura_transcript_com_teto.sh:178–195` (v4), `x_mutantes.txt:8`, `app/docs/LEIS.md:97,108`
4. Provar nos caminhos reais os efeitos de linha acima de 64 MiB, cursor ocupado e JSON escapado. Cobrir `/clear` adiado, sentinela sem ID fictício, B1 sem afrouxamento no PreToolUse e no recado do Stop, B3 sem liberação por leitura inconclusiva, P18 e placar parcial explícito. `bin/hook_stop_fila1.py:1275–1285,1419–1427,1521–1536,1715–1720` (v4), `bin/disjuntor.py:607–626,641–705,4457–4475` (v4), `app/docs/LEIS.md:108`
5. Evidenciar RED antes da cura e matar os mutantes relevantes, inclusive `b` e `encolhe`. Fixar a régua de I/O fora do código sob teste e medir bytes, tempo e pico de RSS nos dois hooks antes e depois com transcript de pelo menos 1,7 GB. Preservar `prlimit` e cerca. `CLAUDE.md:22–30`, `x_aval.txt:1`, `x_mutantes.txt:5–13`, `bin/tests/test_b3_solta_sozinho.sh:1609–1634` (v4), `app/docs/PROMPTS.md:3663`
6. **Pronto:** os quatro bloqueios fechados em nova pré-verificação, selos host e inteira verdes na candidata, recibo LEI-AKITA e Opus final completo. Antes de abrir o construtor, a sessão confere o contrato e obtém a reconferência do aval pela via exigível. Construção Opus em `wt-*`. `CLAUDE.md:193–207,220–223,268–275`, `.claude/skills/cura-e-selos/SKILL.md:38–51`, `x_aval.txt:1`

O RELATO atribui o `python3 -` ao Bash da sessão e o OOM das 03:00 à mesma classe. O commit fornecido registra a dupla inscrição do Stop e uma medição sintética. A execução em produção, a configuração efetivamente carregada, o hash do commit e as execuções dos selos ficam **[nao verificado]**. `app/docs/RELATO.md:1236`, `x_msg_commit.txt:23–32`, `x_selos.txt:1–22`

Entrega em texto, conforme a regra de somente leitura.

## 11/12 14:13 · sessao 26453229eabc · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: provar o veto na transferência para empresa com TXT vigente | onde: app/chamados/services/fabrica_da_celula.py:460

**1. Bloqueio 2 — resolvido com empresa estável.** A etapa abre seu próprio `atomic` depois da fábrica antiga e da HE. Toma Empresa → Colaborador, relê a célula por colaborador e data, confere a trava da empresa relida e consulta K6 antes de calcular o previsto ou interpretar o cadastro. A ordem é a mesma da porta de entrega e do fechamento. Se já houver Colaborador travado, a etapa exige que a Empresa tenha sido travada antes. O teste recusa a ordem inversa. Concorrência real em PostgreSQL [nao verificado]. `app/chamados/reconciliador.py:1607` `app/chamados/services/fabrica_da_celula.py:449` `app/folha/export.py:599` `app/ponto/services/fechamento.py:1088` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:354`

O K6 é o juiz existente `folha.export.competencia_entregue`, alimentado por `competencia_do_fato` da célula relida. O teste usa 12/11, corte 10 e TXT de 12/2026. Exige zero chamadas ao previsto e ao leitor de intervalo e confirma a emissão em 12/2026 após invalidação e novo evento. A releitura SQL carrega `tipo_escala` via `select_related` antes de K6. `app/core/juizes.py:352` `app/ponto/services/fechamento.py:1925` `app/chamados/services/fabrica_da_celula.py:455` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:265`

**2. Escopo literal — o veto ao exportado ainda tem uma brecha.** A c7 pode ler o colaborador na empresa A, a transferência para B pode concluir antes da trava do colaborador, e a releitura pode encontrar B com TXT vigente. A conferência da trava de B levanta `EntregaNaoTravada` antes de K6. Reproduzi em memória com dublês de persistência e travas. O evento ficou pendente, passou de duas para três tentativas e teve `erro` sobrescrito, com zero pauta e zero chamada a K6. A transferência entre empresas existe na porta de posto. Ocorrência em produção [nao verificado]. `app/colaboradores/views.py:1462` `app/colaboradores/services/colaborador.py:152` `app/chamados/services/fabrica_da_celula.py:443` `app/folha/export.py:649` `app/chamados/reconciliador.py:1615` `app/chamados/reconciliador.py:1630`

O diff implementa o ramo (b) pelo piso existente. O teste do molde 157 exige 60 min na apuração e pauta ao DP. O diff acrescenta zero ramos SDF por empresa ou texto, zero juízes em `core/juizes.py` e zero alterações na `GUARDA_COMPETENCIA` ou na porta financeira da REGEN. O erro de cadastro malformado sobe até o consumidor, que registra traceback, persiste o erro na data e devolve `falhas=1`, sem relançar a exceção ao comando. A leitura estrita dispensa o fallback legado. `x_aval_0912.txt:1` `x_diff_base_c7.patch:1` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:110` `app/ponto/juiz_batida.py:158` `app/chamados/reconciliador.py:1615` `app/chamados/reconciliador.py:1630` `app/chamados/management/commands/consumir_eventos_celula.py:31`

**3. Quem mais lê.** O cron chama o consumidor, e o comando exibe `falhas`, `adiados` e a saúde da fila. O consumidor é o único chamador de produção encontrado para `pautar_intervalos_por_eventos`. A aba do DP lê a pauta e o contador gravados pelo escritor de Pautas. O juiz da batida, o motor v2, o calculador e `diff_calculador` continuam no modo padrão de `intervalo_cadastrado`. `app/config/crons.py:394` `app/chamados/management/commands/consumir_eventos_celula.py:31` `app/chamados/reconciliador.py:1623` `app/pautas/services.py:203` `app/pautas/views.py:29` `app/ponto/juiz_batida.py:374` `app/ponto/juiz_batida.py:416` `app/ponto/motor_calculo_v2.py:935` `app/ponto/calculador/periodo.py:514` `app/ponto/calculador/alimentacao.py:471` `app/ponto/management/commands/diff_calculador.py:170`

**4. Contraexemplos.** Em memória, com empresa estável, o erro ficou só no dia aberto nas duas ordens do lote. O evento exportado recebeu apenas `processado_em` e conservou `tentativas` e `erro`. Uma célula que virou folga entre a seleção e a trava gerou zero pauta. Dois consumos com novos eventos do mesmo dia geraram uma cabeça. A c7 preserva a chave e os testes da c6 sobre a unidade da pauta. O bloqueio 1 não se agravou. `app/chamados/reconciliador.py:1629` `app/chamados/services/fabrica_da_celula.py:403` `app/chamados/services/fabrica_da_celula.py:421` `app/chamados/services/fabrica_da_celula.py:455` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:216` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:298` `x_diff_c6_c7.patch:1`

**5. RED da base.** Os três motivos funcionais conferem com o delta e a sonda anexada. A c6 chama o previsto com TXT vigente, atribui ao evento exportado o erro do dia aberto e sai no dia curto antes de travar Empresa. O teste do cadastro inválido agora mantém o DNA válido, observa previsto de 720 e chega ao leitor. Esse teste já passa na c6 com o leitor estrito e falha com o leitor anterior. O recorte informa 440 OK na candidata e três falhas em 16 testes na base. Os tracebacks do RED Django e a exclusão de falha de fixture nessa execução [nao verificado]. `x_recorte_c7.txt:1` `x_recorte_c7.txt:2` `x_c7_r.md:20` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:141` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:278` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:322` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:346`

**6. Mutante.** Na linha 464, trocar `_pauta_intervalo_por_emitir(atual, mes, ano)` por `_pauta_intervalo_por_emitir(cel, mes, ano)`. A troca preserva as travas e K6, mas julga a célula antiga. Em memória, a c7 emitiu zero pauta após a regeneração para folga, e o mutante emitiu uma pauta indevida de 60 min. Os testes da trava mantêm a célula estável entre as duas leituras. Sobrevivência nos 440 testes [nao verificado]. `app/chamados/services/fabrica_da_celula.py:455` `app/chamados/services/fabrica_da_celula.py:464` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:326` `app/ponto/portas/celula.py:345`

Os oito blobs da cópia conferem com os índices do diff fornecido. A identidade do commit inteiro [nao verificado]. Para a pk 590 real, o anexo informa código 157, 720 min de trabalho e cadastro zero. Datas, competência efetiva, TXT, pauta e pagamento em produção [nao verificado]. `x_diff_base_c7.patch:1` `x_aval_0912.txt:1` [nao verificado]

## 11/12 14:12 · sessao 66f857c9f783 · ORACULO-E6-43-DEFEITOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar a observação da thread até o término e comprovar o aceite focal e a liberação | onde: app/ponto/tests/test_oraculo_r1_c33.py:119

1. **Censo da c46 — espera feita, observação ainda incompleta.** A c47 espera a sentinela no CPython 3.12 e usa `join()` com `is_done()` no 3.13. O prazo vencido reprova com o sítio de criação. Os dois controles novos passaram localmente no 3.12.3. O primeiro contou `Limpeza.__del__` em `leitor.py:8` e reprovou o inventário vazio. O segundo reprovou o destrutor bloqueado com origem `leitor.py:12`. A execução nominal desses controles na imagem 3.13 fica [nao verificado]. `app/ponto/tests/test_oraculo_r1_c33.py:130`, `:154`, `:166` · `app/ponto/tests/test_oraculo_r1_c38.py:106`, `:110` · `app/ponto/tests/test_oraculo_r1_c37.py:38` · `app/Dockerfile:1`

   **Acréscimo exato.** Cobrir a integridade do perfil e os erros até a junção. A checagem de `sys.getprofile()` termina com o alvo. Em sonda só em memória, um `__del__` que executou `sys.setprofile(None)` antes de `oficial(300)` deu `rc=0` e inventário vazio. Outro chamou `oficial(300)` e lançou `RuntimeError`. O subprocesso publicou a chamada com `rc=0` e deixou o erro apenas em `stderr`, que o pai descarta nesse caminho. Registrar a interrupção do perfil e capturar o erro de finalização da thread observada, com a exceção original encadeada e o sítio de criação. Acrescentar os dois controles e exigir RED na pista. O diagnóstico estático da origem da opacidade fica fora do recorte do LAÇO #7. `app/ponto/tests/test_oraculo_r1_c33.py:113`, `:173`, `:389` · `app/ponto/tests/test_oraculo_r1_c38.py:12` · `x_decisao_1355_r.md:5`

2. **Aceite focal da c46 — asserção de 360 feita, recibo faltando.** A c39 exige aplicado `15` aos `360` minutos nos dois switches. O mutante consulta `361` e precisa produzir aplicado `60`, mantendo o devido em `15`. Os casos M1–M7 também têm contraprovas no código. O recorte informa `76d8d1479`, `rc=0`, `Ran 81` e `skipped=1`. Os nove labels propostos declaram 55 métodos. A composição dos outros 26, o nome e a condição do skip, sua legitimidade e a execução individual dos casos ORM ficam [nao verificado]. `app/ponto/tests/test_oraculo_r1_c39.py:267`, `:288`, `:314`, `:322`, `:386`, `:393`, `:450` · `x_red_c47.txt:1` · `x_decisao_1355_r.md:6`

   **Acréscimo exato.** Anexar o recibo raspado com SHA completo, Python, labels efetivos, relação nominal que feche os 81 e ID e motivo exato do skip. Juntar os REDs iniciais de M6/M7 e, no ORM real, registrar por caso e switch a asserção, o esperado e o observado do original e de cada mutante isolado, inclusive `15 → 60` no aplicado aos `360`. `app/core/tests/test_ambiente_do_run.py:50` · `app/ponto/tests/test_oraculo_r1_c39.py:233`, `:402` · `x_decisao_1355_r.md:6`

3. **Liberação da c46 — aval apresentado, registro e ordem de pouso pendentes de prova.** O literal fornecido descongela a construção e responde à pergunta de desenho. A cópia ainda traz o congelamento e a pergunta abertos. **Acréscimo exato.** Apresentar o registro `DESENHO ORACULO-E6-43-DEFEITOS` com lei, resposta, sítio e ID do aval, a baixa `RESPONDIDA` e as linhas dos LAÇOS #4 a #7. Para pousar, comprovar também o pouso prévio do comboio e a `LEI-AKITA` no corpo do commit efetivo, além da inteira certificada no SHA de pouso e do opus final novo. Os três blobs conferem com as pós-imagens do patch. O vínculo Git ao SHA e o corpo efetivamente commitado ficam [nao verificado]. `x_tudo_anda.txt:1` · `x_decisao_1355_r.md:12`, `:14` · `app/docs/RELATO.md:1`, `:24` · `diff_c46_c47.patch:1` · `CLAUDE.md:58` · `bin/pista_certifica.sh:6`

**Demais conferências**

- **Independência.** O item (1) foi respeitado no delta. A c39 substitui a resposta do espelho por `dias=[]` e verifica o CSV gerado pelo caminho `Command.handle → carregar_periodo`. Os dois casos novos da c38 usam fontes em memória. `x_tudo_anda.txt:1` · `app/ponto/tests/test_oraculo_r1_c39.py:205` · `app/ponto/management/commands/e6_oraculo.py:363` · `app/ponto/tests/test_oraculo_r1_c38.py:106`
- **Origem dos esperados.** As bordas `0/15/15/60` estão fixadas pelo art. 71. O DNA congelado vem da L-020. A L-032 e o aval de `max(cadastro, piso)` sustentam a precedência numérica. A L-034/O211 sustenta o regime, a especificidade e o empate entre aplicações. `30/100` são valores das fixtures e `35/45/20` são estímulos controlados. A fonte normativa separada de cada desempate de rótulo fica [nao verificado]. `app/escala/models.py:6` · `app/docs/LEIS.md:71`, `:80`, `:82` · `app/docs/PROMPTS.md:1074`, `:1221` · `app/ponto/tests/test_oraculo_r1_c39.py:42`, `:393`, `:417`, `:436`
- **Mutante que passa pela matriz focal.** Em `MotorBase._intra_minima`, arredondar `241` para `240` só na consulta aplicada conserva a chamada e o devido. A sonda direta deu aplicado `15 → 0`. `test_quatro_bordas_do_art71_nos_dois_estados_do_switch` deveria morrer com uma asserção de aplicado `15` também aos `241`, nos dois switches. A sobrevivência na inteira fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/tests/test_oraculo_r1_c39.py:396`
- **Asserções anteriores.** No delta c46→c47, nenhuma asserção foi removida ou afrouxada. A ocupação posicional e o selo de independência seguem presentes. O laudo anterior registra retiradas históricas de asserções do censo estático. A comparação independente dos commits c33→c46 fica [nao verificado]. `diff_c46_c47.patch:1` · `app/ponto/tests/test_oraculo_r1_c33.py:417` · `app/ponto/tests/test_oraculo_r1_independencia.py:190` · `x_verif_c46_r.md:25`
- **Isolamento.** A c39 usa data fixa, `timezone.now` congelado, fixtures próprias e CSV em memória. As sondas de thread rodam em subprocesso com prazos, e a thread deliberadamente bloqueada exige RED. O delta preserva o relançamento dos erros do alvo. A perda de erro na finalização está no bloqueio 1. A revisão foi só leitura. `app/ponto/tests/test_oraculo_r1_c23.py:16` · `app/ponto/tests/test_oraculo_r1_c39.py:83`, `:147`, `:205` · `app/ponto/tests/test_oraculo_r1_c38.py:110` · `app/ponto/tests/test_oraculo_r1_c33.py:121`, `:389`, `:443`

## 11/12 14:11 · sessao dfafaf95c374 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Implementei a cura D2. A recusa de colisão reverte a operação, restaura a instância da irmã e propaga a mesma exceção sem gravar motivo ou ocorrência na principal. [materializacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/materializacao.py:1902)

Os **42 testes sem banco passaram**. Os três mutantes falharam como esperado: desativar a proteção da recusa perdeu a exceção, retirar a restauração deixou a instância alterada e retirar a releitura de `fechada_em` fez a cauda tentar fechar de novo. [RED-CERTO e diffs](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:10) [nao verificado]

O novo `TransactionTestCase` exige `(0, 0, True)` com o beco fechando antes da cauda e `(0, 1, False)` no dia aberto. A execução com commit real e a certificação pelo Code e pelo opus seguem **[nao verificado]**, conforme a restrição de acesso a banco desta volta. [Teste de quitação](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/tests/test_a27_recusa_com_dono.py:241) · [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:1) [nao verificado]

## 11/12 14:09 · sessao 2645c6da6137 · HOOK-STOP-9G-1012-1335 · verificador · origem=Code

RESUMO: vermelho | bloqueia 4 | proximo: devolver ao construtor para fechar o censo, corrigir a retomada e as falhas abertas, acertar a LEI-AKITA e rodar a suite de selos antes do opus final | onde: bin/disjuntor.py:979

Os cinco arquivos alterados conferem com os hashes de blob do diff fornecido. O hash do commit, as execuções dos selos e dos mutantes e a ocorrência dos contraexemplos em produção ficam **[nao verificado]**. Esta é a entrega de `r.md` em texto, conforme a regra de somente leitura. `diff_v4.patch:2`, `x_selos.txt:1–22`, `x_mutantes.txt:5–13` [nao verificado]

### 1. Censo e teto — bloqueia 1

**O censo continua aberto. `gerar_sessao.py` está expressamente no aval.** `acoes` percorre o transcript até EOF com iteração de texto sem limite por linha. A janela de horas filtra depois da leitura. O leitor é chamado pelo relato, cujo timer está configurado para cinco minutos. `x_aval.txt:1`, `bin/gerar_sessao.py:45–76`, `bin/relato.sh:57`, `bin/hasner-relato.timer:6`

| Leitor do CONFERE | Limite no archive |
|---|---|
| B3 integral e incremental | **64 MiB por linha**. Ambos podem varrer até EOF. O integral usa `_linhas_brutas` via `_linhas` e o incremental chama `_b3_le_arquivo` com `teto=None`. `bin/disjuntor.py:493–511,808–820,1000–1027,1051–1055` |
| `agentes_sem_entrega` e `piso_do_ciclo` | **256 MiB nominais por chamada**, com possibilidade de ler quase mais uma linha de 64 MiB, além da sondagem e das guardas. O teste do orçamento ocorre antes de `readline(64 MiB)`. O `readline()` sem limite do CONFERE foi eliminado. `bin/disjuntor.py:476,493,533,984–995,1015–1027`, `bin/orcamento_contexto.py:377–386` |
| `medir_b1`, inclusive sem `raiz` explícita | **64 MiB por linha**, com `teto=None` para o total. A chamada sem `raiz` também passa pelo estado do cursor na raiz padrão. `bin/disjuntor.py:211–212,641–652,1000–1027,1063–1080` |
| `ultima_fala` e `medir_contexto` | **4 MiB de cauda** em ambos. A leitura agora tem tamanho explícito. A inferência de modelo e a janela de ausência usam `ultima_fala`. `bin/disjuntor.py:2891–2904,4042–4046`, `bin/orcamento_contexto.py:65,95–104,114–125` |
| `_agentes_24h`, `_cache_do_dia`, `inicio_do_transcript` e `semear_pisos` | **64 MiB por linha**, com laços fora do cursor. Em `_agentes_24h` e `inicio_do_transcript`, a busca pode chegar ao EOF. `_cache_do_dia` varre os arquivos selecionados, e `semear_pisos` ainda monta uma lista de registros retidos por arquivo. `bin/disjuntor.py:493–505,4457–4475,4750–4769`, `bin/orcamento_contexto.py:161–172,286–306,398–418` |
| `hook_stop_fila1.py` | Delega as leituras de agentes, piso, contexto, B3 e B4. Valem os limites de cada leitor chamado. `bin/hook_stop_fila1.py:1275–1285,1419–1427,1693–1717` |
| `gerar_sessao.py`, sessões Codex e eventos do wrapper | **Sem teto de bytes ou de linha.** `codex_limite_estado.py` tem três varreduras por arquivo. `gerar_codex_estado.py` carrega o arquivo inteiro. O wrapper usa `grep -m1` para `thread_id` e pode varrer até EOF na busca de erros. `bin/gerar_sessao.py:45–76`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_pergunta.sh:1144–1150,1169` |

Fora da **seção 2** do CONFERE, `_final_do_agente` está no archive e passa por `_linhas`. Tem teto por linha e pode chegar ao EOF procurando o primeiro `user`. O grep por JSONL e `transcript_path` em `bin/` não revelou outro leitor de produção sem teto além dos listados acima. Em `bin/tests/`, a prova do wrapper lê o JSONL da chamada até EOF e o espião do B3 carrega fixtures inteiras, ambos já apontados no CONFERE. `bin/disjuntor.py:493–511,2745–2761`, `bin/alarme_sessao_ociosa.py:48–63`, `bin/retencao_disco.py:344–354`, `bin/tests/prova_codex_pergunta_real.sh:214–230`, `bin/tests/test_b3_solta_sozinho.sh:1590–1598`

### 2. Retomada e veredito do B3 — bloqueia 2

**A reescrita no meio pode esconder uma reprovação nova e afrouxar a trava.** Se dispositivo, inode e tamanho continuarem compatíveis, `_b3_retoma` valida até 256 bytes do começo e 1 KiB imediatamente anterior a `pos`. Uma alteração de mesmo comprimento no meio do prefixo já lido passa pelas duas guardas. O cursor retoma em `pos` com o resumo antigo. Se estiver no EOF, o B3 devolve esse resumo sem examinar o registro alterado. `bin/disjuntor.py:830,925–936,967–997,1007–1022,1051–1055`

Um `SubagentHandback` de verificador final com `REPROVADO`, ausente do resumo antigo, deixaria de entrar em `achados` e de ser gravado em `reprovados`. A primeira reprovação já basta para armar o B3. Sem achados, a varredura pode registrar `[True]` no PreToolUse, e o merge de mão única consulta o estado sem reler o transcript. Enquanto a entrada continuar válida, novas chamadas podem repetir a omissão. A ocorrência real em produção fica **[nao verificado]**. `bin/disjuntor.py:152,850–879,1496–1516,1901–1915,1964–2004,2548–2555,4315–4320`

### 3. Parcial e falhas que abrem a guarda — bloqueia 3

**Parcial bem-sucedida é conservadora nos dois consumidores do hook.** Agentes acrescenta `AGENTES_NAO_SEI`. `_guarda_clear` adia o `/clear` mesmo quando só há o sentinela. O Stop inclui todos os B1 já disparados no recado de `TaskStop`. `medir_b1` lê até EOF, salvo erro, e por isso não toma decisão sobre uma parcial por orçamento de chamada. `bin/disjuntor.py:527–546,641–652`, `bin/hook_stop_fila1.py:1275–1285,1521–1536,1715–1720`

**O teto de linha cria uma saída menos restritiva.** Uma linha superior a 64 MiB antes de um lançamento legível faz `agentes_sem_entrega` devolver `None`. A guarda do `/clear` produz motivo vazio e o Stop converte `None` em conjunto vazio, omitindo o recado de B1 que a leitura integral encontraria. No transcript do agente, o mesmo erro faz `medir_b1` devolver `disparo=False`, mesmo com cópia e uso suficientes nos demais registros. O PreToolUse nega ferramentas só quando `disp` é verdadeiro. Um B1 já memorizado segue disparado. A trava do cursor ocupada é outra falha que chega às mesmas saídas. `bin/disjuntor.py:378–387,527–542,650–672,684–705,1019–1027,1063–1080,4321–4326`, `bin/hook_stop_fila1.py:1275–1285,1715–1720`

Há também perda com leitura completa: `_b1_maquina.bruto` exige os bytes literais de `"timestamp"` antes de decodificar JSON. Uma chave JSON válida com o `t` escrito como `\u0074` era interpretada pela leitura antiga e agora pode fazer o B1 responder “vivo ha menos” ou “sem tokens”. No piso, uma parcial devolve `None` e conserva a pendência. Se ainda não houver piso registrado, o C1 fica sem gatilho até uma leitura completa. `diff_v4.patch:114–165`, `bin/disjuntor.py:607–626,653–664,1030–1033`, `bin/orcamento_contexto.py:254–261,377–395`, `bin/hook_stop_fila1.py:1419–1427`

### 4. Mutante `encolhe`

**O mutante descrito é distinguível.** O cursor pode guardar `tam > pos` porque registra o tamanho observado, mas só confirma a posição até o último `\n`. Considere um transcript com uma cauda provisória sem `\n`. Retire essa cauda e altere um registro no meio do prefixo, mantendo o inode, a posição do último `\n` e ambas as guardas. O novo tamanho fica igual a `pos` e abaixo do `tam` antigo. O original reinicia pelo teste de tamanho. Com a comparação ao tamanho atual removida, as guardas passam e o resumo anterior é aceito. `bin/disjuntor.py:974–997,1019–1045`, `x_mutantes.txt:8`

O selo atual muda o ID já na primeira linha ao encolher. A guarda da cabeça derruba a retomada mesmo sem o teste de tamanho. O verde desse caso deixa a condição sem prova própria. `bin/tests/test_leitura_transcript_com_teto.sh:178–195`, `bin/disjuntor.py:984–985`

### 5. Selos alterados e recibo

- **`c_inc_le_so_o_novo` afrouxa a régua de I/O.** Com os 256 bytes atuais, a folga adicional de até 768 bytes por decisão corresponde a três leituras da cabeça. Como o limite esperado vem de `_B3_CABECA` no módulo testado, aumentar a constante também aumenta o que o selo aceita. O `getattr` ainda permite que a ausência da constante seja tratada como zero. As asserções de veredito continuam explícitas. `bin/disjuntor.py:925–936`, `bin/tests/test_b3_solta_sozinho.sh:1597–1598,1609–1634`
- **`_piso_anda` preserva a mordida específica do P18.** A implementação chama `_primeiro_turno` e resolve um primeiro turno sem usage como `nada`. Se o mutante antigo pular esse turno, o turno artificial devolve sua marca e deixa a pendência para o turno seguinte. O selo continua proibindo registrar o piso do segundo turno nesse cenário. `bin/orcamento_contexto.py:309–337,366–374`, `bin/tests/test_disjuntor.sh:179–189,2135–2137`
- **`laudo_opus.md` é o nome correto.** Casa com `LAUDO_NOME_RE`, e a asserção continua exigindo `[[None], [g], [g]]` para os três casos de declaração. `bin/disjuntor.py:2621,2667–2682`, `bin/tests/test_b3_solta_sozinho.sh:678–689`

### 6. LEI-AKITA — bloqueia 4

Os `except Exception` de agentes, B1, início, piso e placar já existiam nos caminhos alterados. O efeito novo é que eles também convertem a linha acima do teto ou falhas do cursor em `None`, `disparo=False` ou descarte do restante do arquivo. `_cache_do_dia` conserva os valores recolhidos antes do erro e devolve a soma sem marcar que ficou parcial. A porta do laudo trata a falha do transcript como obra não provada e recusa a escrita. `diff_v4.patch:58–165`, `bin/disjuntor.py:532–542,649–652,2745–2761,2811–2815,4463–4475,4754–4769`, `bin/orcamento_contexto.py:161–172,377–395`

Há duas derivações em paralelo. `_linhas_brutas` e `_b3_le_arquivo` têm seus próprios laços e checagens do teto de linha. `_piso_anda` compartilha a escolha do primeiro turno, mas redescobre os marcos que `_marcos_do_transcript` também julga. O filtro por bytes do piso pode perder um marco ou turno com escapes JSON válidos. Isso contraria a regra do leitor único do aval e os itens 1 e 2 da LEI-AKITA. `x_aval.txt:1`, `CLAUDE.md:11–16`, `bin/disjuntor.py:493–511,1015–1033`, `bin/orcamento_contexto.py:317–343,354–374,406–411`

**A linha tem os seis campos, inclusive `padrao=n/a (instrumento)`. O rótulo é inadequado para a cura.** O selo automatizado pode aceitar `n/a` para esse conjunto de arquivos, pois sua checagem de código de negócio se restringe a `app/`. O `CLAUDE.md` exige que a cura nomeie o padrão que realiza. **Single Source of Truth / um juiz por pergunta** é o padrão documentado que corresponde ao aval. A atribuição do `python3 -` consta no RELATO como Bash da própria sessão chamando `agentes_sem_entrega`, com a execução em produção **[nao verificado]**. `x_msg_commit.txt:23–24,43`, `CLAUDE.md:58–66`, `bin/tests/test_lei_akita.sh:151–153,337–355`, `app/docs/PLANO-PADROES.md:49–55`, `app/docs/RELATO.md:1236`

### 7. Selos ausentes de `x_selos.txt`

**24 selos nomeiam literalmente pelo menos um dos três arquivos e faltam nas seis caudas fornecidas.** `x_selos.txt:1–22`

- `bin/tests/test_censo_antes_da_vaga.sh:16`
- `bin/tests/test_codex_n_vagas.sh:29`
- `bin/tests/test_codex_pergunta.sh:86`
- `bin/tests/test_cpuset_de_teste.sh:23`
- `bin/tests/test_disco_estado.sh:30`
- `bin/tests/test_handoff_sessao.sh:145`
- `bin/tests/test_hook_esperando_com_prova.sh:199`
- `bin/tests/test_hook_estado_e_a_coluna.sh:36`
- `bin/tests/test_hook_le_o_marcador.sh:23`
- `bin/tests/test_hook_nao_cobra_congelado.sh:10`
- `bin/tests/test_hook_nao_escreve_parei.sh:11`
- `bin/tests/test_hook_nao_para_por_processo.sh:21`
- `bin/tests/test_hook_parei_casa_id_inteiro.sh:36`
- `bin/tests/test_hook_parei_com_andavel.sh:13`
- `bin/tests/test_hook_parei_so_lei.sh:23`
- `bin/tests/test_hook_parei_trava_o_item_em_curso.sh:16`
- `bin/tests/test_hook_stop_borda.sh:49`
- `bin/tests/test_hook_stop_saida_valida.sh:14`
- `bin/tests/test_hook_stop_vivo.sh:4`
- `bin/tests/test_mao_unica.sh:9`
- `bin/tests/test_parei_estaciona_so_a_obra.sh:21`
- `bin/tests/test_rc_sem_colher.sh:3`
- `bin/tests/test_relato_prova_no_stop.sh:12`
- `bin/tests/test_wrapper2_lista_fechada.sh:4`

Pelo critério mais amplo do repositório, que também reconhece o nome do módulo sem `.py`, entram mais três. Seus resultados também ficam **[nao verificado]**. `bin/codex_pergunta.sh:293–302`, `x_selos.txt:1–22`

- `bin/tests/test_interrompidas_estado.sh:15`
- `bin/tests/test_raias_viva.sh:11`
- `bin/tests/test_volta_intermediaria_rc.sh:4`

## 11/12 14:05 · sessao 0dd4be014df3 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

Entreguei a correção e o [recibo c47](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:1). O censo mantém o perfil até o término da thread e reprova a entrada com o sítio de criação quando o prazo vence. O recorte local passou com **29 testes e zero skips**. [Censo](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_c33.py:113) · [Recorte local](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:42) [nao verificado]

```text
RED c38: desligar o perfil ao retornar do alvo perde a chamada do __del__.
Esperado=1 observado=0 em leitor.py:8. Com a cura, esperar zero reprova com observado=1.
app/ponto/tests/test_oraculo_r1_c38.py:106

RED c38: aceitar a thread sem aguardar o término deixa passar o __del__ bloqueado.
Esperado=entrada incompleta em leitor.py:12. Observado=AssertionError not raised.
app/ponto/tests/test_oraculo_r1_c38.py:110

RED dos 360 min: passar 361 à autoridade muda o aplicado de 15 para 60 na sonda direta. [nao verificado]
A asserção do CSV cobre os dois switches. Observado com ORM [nao verificado].
app/ponto/tests/test_oraculo_r1_c39.py:393
```

O recibo lista os **55 métodos atuais**, dos quais **53 preexistentes**, e detalha M1–M7 por caso e switch. A c39 parou no import de `django.db`. A execução ORM, o caminho no Python 3.13, os 26 testes adicionais do `Ran 79` histórico e a identidade e condição do skip ficam **[nao verificado]**. [Recorte focal](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:32) · [Mutações](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:119) [nao verificado]

_11927 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
