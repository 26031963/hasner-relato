# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 15:08** · publicado em **11/12/2026 15:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 15:08 · sessao 259d126ae618 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a cura de `_vespera`, a atualização do selo SHA e as provas da p12 em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1).

Na sonda em memória, os nove métodos passaram na candidata. O RED7 entregou os pares de **295 e 746 min** ao `DiaPago` em **05/11**, com **17,35 h** e **HE zero**. A régua `legais` publicou **0** e **75/7 min de HE50** às 18:19 e 18:15. Em `HEAD~1`, publicou **107/7** e **135/7 min**, respectivamente. [RED7](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_ramo2b_turno_que_cruza.py:305) [Régua legais](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_ramo2b_c2_base_da_he.py:395)

Os quatro mutantes falharam por asserção de negócio. **m1/P8-3** cortou o Partido de 283 para 240 min, com base implícita, e preservou o D1 em **11/0/11**. **m2** incluiu o ganho noturno da cauda na base da HE. **m3** repôs os marcos do template na folga e retirou do RED7 o par de 295 min. **m4** tratou o mapa vazio como chamada sem mapa e deslocou o par para a véspera. [Diffs e asserções](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:23)

A sonda usou persistência em memória. O `manage.py test` parou no import de `django.core`. O recorte em Django e a certificação pelo Code e pelo Opus ficam **[nao verificado]**. [Registro da execução](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:14)

## 11/12 15:07 · sessao d3ab12c8dc98 · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: conferir a liberação e registrar o LAÇO #9 com o contrato reduzido | onde: CLAUDE.md:193

**DECIDIDO PELA LEI CLAUDE.md 7b PARADA 3, LEI-PELO-CODEX (c), e L-123: (B) REDUZIR ESCOPO | contestável.** c47 `:119` → c49 `:350`, mesmo `test_oraculo_r1_c33.py`, **3 → 3**. O #8 trocou o perfil por AST, e a c49 passou nos controles nomeados, mas o laudo voltou a bloquear por novas formas de ligação. Fechar o universo do selo é decisão técnica da PARADA 5. O precedente da seção 4 declara a fronteira documental e fixa uma catraca. A L-123 exige cobrir a classe dentro da fronteira declarada. A L-110 e a L-114 mantêm a prova do cálculo pela regra, em banco de teste. A obra segue na raia SOBRA. `x_verif_c47_r.md:1` · `x_verif_c49_r.md:1` · `x_verif_c49_r.md:5` · `x_laco_c47_r.md:7` · `CLAUDE.md:133` · `CLAUDE.md:193` · `.claude/skills/paradas-e-avais/SKILL.md:40` · `app/docs/LEIS.md:136` · `app/docs/LEIS.md:144` · `app/docs/LEIS.md:154` · `app/docs/CORTES.md:391` · `app/docs/CORTES.md:462` · `app/docs/BACKLOG.md:9`

### Contrato B

1. **Bloqueio 1 — construtor.** Fixar por arquivo e nome qualificado as **11 chamadas em 7 sítios**, por multiplicidade `1+1+1+1+1+5+1`: `_validar_intervalo_piso_legal`, `Regua.minimo_de_intervalo`, `piso_art71`, `MotorBase._intra_minima`, `_piso_intrajornada`, `test_a_tabela` e `test_ESC_15_quatro_horas_e_saida_antecipada`. Fixar também as três ligações da composição, uma em `_regua_legal`, `regua_para` e `get_motor_cct`. `x_contrato_v2.md:35` · `x_verif_c49_r.md:3` · `app/escala/tests/test_w6x1_horario_por_dia.py:29` · `app/ponto/tests/test_inventario_escala.py:473`
2. **Catraca.** Conferir por AST local o vínculo explícito e a multiplicidade de cada chamada nomeada. Original verde. Remover, duplicar, deslocar uma chamada mantendo o total ou trocar um vínculo por delegação opaca dá RED no sítio afetado. Formatação e alteração fora da fronteira ficam verdes. A lista e as multiplicidades ficam fixas no aceite desta volta. `CLAUDE.md:133` · `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:215` · `x_contrato_v2.md:35`
3. **`NAO VARRE` documental.** Sai a obrigação de descobrir leitores em toda a árvore e reconstruir ligações indiretas. Argumento padrão, decorador, subscrição de `_Opaco`, reexportação e callback de executor ficam fora como classes de descoberta. Se uma dessas formas substituir um vínculo nomeado, a catraca acusa a mudança naquele sítio. A origem de uma publicação opaca fora da fronteira fica sem prova mecânica. Assim, o próximo escape genérico tem destino definido pelo contrato, sem reabrir o bloqueio 1. `CLAUDE.md:136` · `x_laco_c47_r.md:8` · `x_verif_c49_r.md:5`
4. **Bloqueio 2 — construtor, os dois mutantes desta volta.** **DNA:** template fixo em `10`, DNA `20 → 40`, batidas `08:00–16:00`. Exigir R1 `460 → 440` no comparador e nas linhas comparadas do CSV. Com DNA `20`, espelho vazio ou `123` mantém `460` no comparador. O mutante do template dá `470/470` e o que entrega o valor do espelho dá `123`. `app/docs/LEIS.md:71` · `app/docs/LEIS.md:80` · `x_verif_c49_r.md:13` · `x_verif_c49_r.md:17`
5. **Bloqueio 2 — construtor, bordas e regressão.** Aos `361`, exigir aplicado e devido `60` nos dois estados do switch. O mutante que consulta `360` só no aplicado dá `15`, com devido `60`. Preservar M1–M7, ocupação posicional, independência, as quatro bordas devidas `0/15/15/60`, aplicado `15` aos `241` e `360`, precedências, empates e controles `35`, `45` e `20 → 30`. Manter os casos ORM de previsto `300` com bruto `480`, previsto `0` com consulta `480` e CSV `60`, e perda da praça `30 → 100` com motivo e contador. `app/escala/models.py:17` · `app/ponto/motor_calculo_v2.py:2084` · `x_laco_c47_r.md:10` · `x_verif_c49_r.md:7` · `x_verif_c49_r.md:17` · `x_verif_c49_r.md:19`
6. **Pronto do construtor.** Diff só de testes, `juizes novos=0`, `padrao=fitness function`. Entregar casos e comandos reproduzíveis, com original verde e cada mutante isolado vermelho na asserção esperada. A sessão responde pelos registros em `app/docs/` e pelos recibos da pista. `CLAUDE.md:22` · `CLAUDE.md:58` · `app/docs/PLANO-PADROES.md:57` · `x_laco_c47_r.md:11` · `x_verif_c49_r.md:11`
7. **Bloqueio 2 — sessão, recibo focal.** O recorte c49 comprova `7678136d0`, `rc=0`, `Ran 82`, `skipped=1`. Para fechar, juntar SHA completo, Python, argv e labels efetivos, relação nominal dos 82, ID, condição e razão do skip, e verificar se ele deixou alguma prova de fora. Juntar os REDs iniciais de M6/M7 e, por caso e switch aplicável, original verde e mutante isolado vermelho no ORM real, com asserção, esperado e observado. Quitação desses itens e sobrevivência dos dois mutantes na inteira [nao verificado]. `x_recorte_c49.txt:2` · `x_verif_c49_r.md:9` · `x_verif_c49_r.md:17` · `app/core/tests/test_ambiente_do_run.py:52` · `app/core/tests/test_ambiente_do_run.py:57` · `app/core/runner_quarentena.py:89` · `bin/suite.sh:554`
8. **Bloqueio 3 — sessão, antes do despacho.** Conferir o literal no vivo, registrar `DESENHO ORACULO-E6-43-DEFEITOS` com lei aceita pelo B3, resposta, sítio e ID do aval, e baixar o congelamento e a pergunta como `RESPONDIDA`. Apresentar os registros dos LAÇOS #4–#8, registrar o #9 e conferir `AVAL-CONFERIDO` se exigível. A cópia ainda mostra o congelamento e a pergunta abertos. Registros no vivo e recibo de conferência [nao verificado]. `app/docs/RELATO.md:1` · `app/docs/RELATO.md:24` · `x_verif_c49_r.md:11` · `CLAUDE.md:197` · `CLAUDE.md:204` · `.claude/skills/paradas-e-avais/SKILL.md:35` · `bin/disjuntor.py:155` · `bin/disjuntor.py:1015`
9. **Bloqueio 3 — sessão, pouso.** Comprovar primeiro o pouso do comboio exigido por `COMBOIO-PELA-REGRA-1012-2130`. Depois, exigir a inteira certificada no SHA de pouso do ORACULO, opus final novo e `LEI-AKITA` no corpo do commit efetivo. O texto integral do corte 2130, o pouso prévio do comboio, o vínculo Git da candidata e os recibos de pouso [nao verificado]. `app/docs/BACKLOG.md:1996` · `app/docs/PROMPTS.md:3638` · `x_verif_c49_r.md:11` · `bin/pista_certifica.sh:6` · `CLAUDE.md:58`
10. **Corte a conferir.** A redução do selo cabe na lei existente. Para descongelar, o corte necessário é o que levanta expressamente o QUATRO item 3 e decide que o R1 entrega ao comparador o valor calculado por **batidas + cadastro + regra**. O laudo atribui essa resposta a `TUDO-ANDA-1012-1745`. Literal integral e conferência no vivo [nao verificado]. Se o corte faltar no vivo, a sessão mantém a obra congelada, sobe a pergunta específica no topo do RELATO e segue a fila independente, pela PARADA 3 e pela L-117. `app/docs/PROMPTS.md:3658` · `app/docs/RELATO.md:1255` · `x_laco_c47_r.md:18` · `x_verif_c49_r.md:11` · `CLAUDE.md:174` · `app/docs/LEIS.md:138`

## 11/12 15:02 · sessao dac4f1417b79 · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: verde | proximo: comprovar a chamada real e o recibo antes de abrir construtor | onde: CLAUDE.md:204 [nao verificado]

O texto corrigido de **HOOK-STOP-V4-1012-2056** confere com o aval literal e com o código da cópia. A C5.6 resolve os dois divergentes do v10. Nenhum novo divergente foi identificado nas referências verificáveis. `x_aval.txt:1`, `x_confere_v10_r.md:7–8`, `x_contrato_c5.md:63–76`, `CLAUDE.md:29–32,193–207`

### Âncoras e identidade

- **C5.6 confere.** A primitiva `_linhas_brutas` e o adaptador `_linhas` estão em `:493–511`. `agentes_sem_entrega` chama o cursor em `:533`. O intervalo `:541–569` cobre o tratamento da parcial, o sentinela, as regex e a máquina de agentes. Contando do `RESUMO` do anexo, `:43` é a inclusão do wrapper na C2, `:22–29` cobre o Contrato C e seu parágrafo de RELATO, e `:60` é a regra de censo da C4.3. `bin/disjuntor.py:493–511,527–569`, `x_contrato_c5.md:20–29,43,60,69,71,73,76`
- **C5.1 coincide com a main fornecida.** `_b3_codigo()` abre o próprio `disjuntor.py` em `rb` e calcula `hashlib.sha256(fh.read()).hexdigest()[:16]`. A cópia hoje delega a `_codigo()`, que concatena os bytes de `disjuntor.py` e `orcamento_contexto.py`. A C5.1 fixa o insumo da main e concentra a interpretação dos resumos persistidos no arquivo identificado. As âncoras de C5.2 conferem para a forma do resumo, a comparação na retomada, a gravação e o SHA do recibo do wrapper. `x_main_b3_codigo.txt:829–833`, `x_contrato_c5.md:63–65`, `bin/disjuntor.py:479–490,818–833,920–922,930–949,972–973,1036–1039,1089–1095`, `bin/orcamento_contexto.py:260–340`, `bin/codex_pergunta.sh:1170–1181`
- **Os endereços históricos do aval estão mapeados.** Na cópia, a retomada B3 está em `:967–997,1051–1055`, a identidade em `:479–490,920–922` e `_cache_do_dia` em `:4457–4475`. Conferem também as âncoras corrigidas da porta do laudo, do ESTADO, do CLI do piso e do filtro de ID real. `x_aval.txt:1`, `x_contrato_c5.md:35–41,51,58`, `bin/disjuntor.py:479–490,920–922,967–997,1051–1055,2745–2761,2798–2815,4306,4457–4475,4551–4573,4750–4769`, `bin/gerar_estado.py:295–299`, `bin/orcamento_contexto.py:398–418,504–513`, `bin/hook_stop_fila1.py:1531–1536`

### Escopo e aceite

- **C5.3 aplica o universo literal.** O censo cobre sessão Claude e subagentes, incluindo B3, B1, laudo, fala, modelo, cache, agentes, contexto, piso e relato. Cobre também o conteúdo das sessões Codex lido pelos caminhos semanais, pelo ESTADO e por `codex_estado.sh`. O wrapper lê `thread_id` e eventos de erro do `codex exec --json` pelo descritor já preso ao inode. Esses caminhos entram no grep e na prova por chamador. Os exemplos de registros operacionais e consultas de metadados conferem com o código citado. `x_aval.txt:1`, `x_contrato_c5.md:67–71`, `app/docs/BACKLOG.md:2898`, `app/docs/PROMPTS.md:3663`, `bin/disjuntor.py:641–652,808–820,1496–1506,2891–2904,4042–4047,4159–4163,4321–4325,4457–4475,4750–4769`, `bin/orcamento_contexto.py:114–174,265–340,377–441`, `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720`, `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76,99`, `bin/codex_limite_estado.py:21–55,99–169,185–213`, `bin/gerar_estado.py:278–279,295–299`, `bin/disjuntor.py:4551–4559`, `bin/codex_estado.sh:15,24–27,54–55,69–76`, `bin/gerar_codex_estado.py:77–104,162–171`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`, `bin/alarme_sessao_ociosa.py:49–64`, `bin/retencao_disco.py:343–355`
- **C5.4 prova a passagem pela porta única.** Exige a cadeia real de cada entrada até a primitiva, com teto de linha, orçamento total de bytes e limite de memória retida, inclusive para chamadas que percorrem vários arquivos. A prova do prefixo inteiro, o reinício em truncamento ou troca de inode, o ganho no append e a pendência diante de leitura insuficiente preservam a retomada incremental e os juízes existentes. Conferem as âncoras da leitura, do modelo, do PreToolUse, do `/clear` e do piso. `x_contrato_c5.md:73`, `x_aval.txt:1`, `bin/disjuntor.py:496–511,864–927,967–997,1007–1033,4153–4172,4304–4325,4457–4475`, `bin/hook_stop_fila1.py:1275–1285,1419–1427`, `app/docs/PROMPTS.md:3604`, `app/docs/LEIS.md:97,108`, `CLAUDE.md:11–32`
- **C2 a C5 preservam as condições do aval.** O aceite mantém os achados 5–8 na mesma volta, a próxima vaga Opus à frente da PAREI-ESTACIONA, `prlimit` e cerca até o pouso, e o Opus final com zero leitor de transcript sem teto. O RELATO atribui o `python3 -` ao Bash da própria sessão, via `agentes_sem_entrega`. A atribuição em produção e a execução das condições de aceite ficam **[nao verificado]**. Aplicam-se L-004, L-081 e L-117. `x_aval.txt:1`, `x_contrato_c5.md:27,44,55,65–73`, `app/docs/RELATO.md:1236`, `app/docs/LEIS.md:62,108,138`

### Quesitos 3–6

- **Q3 confere.** `juiz unico` consta de `B3_LEIS`. O B3 guarda o merge de mão única da obra e a fila pendente gera aviso no Stop. O registro e o efeito da liberação desta obra ficam **[nao verificado]**. `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638`
- **Q4 confere.** O contrato cobra os seis campos da LEI-AKITA, zero juiz novo e o padrão existente `single source of truth / um juiz por pergunta`. A realização no diff e o recibo do commit ficam **[nao verificado]**. `x_contrato_c5.md:12,27,45`, `CLAUDE.md:58–66`, `app/docs/LEIS.md:59–60,144`, `app/docs/PLANO-PADROES.md:49,53–62`
- **Q5 confere, 39 selos.** A recontagem dos `bin/tests/test_*.sh`, pelas fronteiras do JUIZ-FECHADA, deu 37 para os seis arquivos-base e dois exclusivos do wrapper, `test_acorda.sh` e `test_codex_sonda.sh`. O censo deve ser recalculado pelo diff da candidata. A bateria host e a suíte inteira verde precedem o Opus final. Resultados **[nao verificado]**. `x_contrato_c5.md:46,54`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** Opus constrói em `wt-*` o diff inteiro que toca a pétrea, incluindo os módulos comuns desse diff. O Opus final completo carimba. `x_contrato_c5.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

**Trabalho devido do construtor.** Os laços de leitura da cópia estão em `:496–511` e `:1007–1033`. `:895–912` contém a decodificação e a guarda de cauda. `_cache_do_dia` está em `:4457–4475` e `:4314` é a saída antecipada do PreToolUse. As três varreduras de sessão em `codex_limite_estado.py` seguem sem teto de leitura. A unificação e as provas de aceite na candidata ficam **[nao verificado]**. `bin/disjuntor.py:496–511,895–912,1007–1033,4313–4315,4457–4475`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `x_contrato_c5.md:73`

**Limites da conferência.** A comparação com a main usa o trecho fornecido. O vínculo Git da cópia com o hash informado, os trechos dos anexos v8 e v9, o registro do disparo, a chamada comprovada pelo wrapper e o recibo ficam **[nao verificado]**. O verde é do texto. Onde o AVAL-CONFERIDO for exigível, a abertura do construtor depende da prova da chamada real e do recibo de `--grava-confere`, ou de dispensa literal do Ronald. `x_main_b3_codigo.txt:829–833`, `x_contrato_c5.md:65,67,73,75`, `CLAUDE.md:193–207`, `bin/disjuntor.py:3598–3609,3683–3689,3884–3896`

## 11/12 15:01 · sessao ccf4532285ba · ORACULO-E6-43-DEFEITOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir o censo estático, fechar o recibo focal e comprovar a liberação | onde: app/ponto/tests/test_oraculo_r1_c33.py:350

1. **Censo do piso, bloqueio 1 da c47 — faltando.** A troca para AST foi feita. O inventário nominal passou com 11 chamadas em sete sítios e três chamadores da composição. Os dois escapes de finalização da c47 viraram controles estáticos com RED no início da delegação. Também passaram os controles nomeados de reimportação, tupla indexada, reexportação, `__all__` importado e estrela externa. A observação do perfil até o `join` ficou fora do escopo pelo Contrato C. `x_laco_c47_r.md:7` · `x_laco_c47_r.md:8` · `app/ponto/tests/test_oraculo_r1_c33.py:26` · `app/ponto/tests/test_oraculo_r1_c33.py:486` · `app/ponto/tests/test_oraculo_r1_c38.py:78` · `app/ponto/tests/test_oraculo_r1_c38.py:114` · `app/ponto/tests/test_oraculo_r1_c38.py:139`
   
   **Acréscimo exato.** Resolver argumentos padrão e decoradores antes de vincular o nome da nova função. Em memória, após importar o piso como `oficial`, `def oficial(valor=oficial(300))` deu inventário vazio tanto no módulo quanto dentro de função. A chamada adicional também passou pelo inventário da cópia inteira, que permaneceu em 11 + 3. Exigir uma chamada no sítio do argumento padrão e zero com o import neutro. Preservar a origem da publicação ao subscrever um `_Opaco`: `ponte = {"piso": oficial}` seguido de `ponte["piso"](300)` deu RED na linha 3, quando a publicação está na linha 2. Cobrir também `run_in_executor(None, escolher(oficial), 300)`, que deu inventário vazio. Exigir RED no sítio da delegação e verde com callback neutro. `app/ponto/tests/test_oraculo_r1_c33.py:276` · `app/ponto/tests/test_oraculo_r1_c33.py:310` · `app/ponto/tests/test_oraculo_r1_c33.py:350` · `app/ponto/tests/test_oraculo_r1_c33.py:415` · `app/ponto/tests/test_oraculo_r1_c33.py:488` · `app/ponto/tests/test_oraculo_r1_c36.py:44`

2. **Bateria e recibo focal, bloqueio 2 da c47 — feito no código, faltando no recibo.** A c39 mantém M1–M7, previsto `300` com bruto `480`, previsto `0` com consulta de `480` e CSV `60`, e perda da praça com `30 → 100`, motivo e contador. Preserva precedências, empates e controles `35`, `45` e `20 → 30`. Aos `241` e `360`, exige aplicado `15` nos dois switches e verifica os mutantes que dão `0` e `60`, respectivamente, com devido `15`. `app/ponto/tests/test_oraculo_r1_c39.py:265` · `app/ponto/tests/test_oraculo_r1_c39.py:278` · `app/ponto/tests/test_oraculo_r1_c39.py:299` · `app/ponto/tests/test_oraculo_r1_c39.py:359` · `app/ponto/tests/test_oraculo_r1_c39.py:374` · `app/ponto/tests/test_oraculo_r1_c39.py:415` · `app/ponto/tests/test_oraculo_r1_c39.py:438`
   
   **Acréscimo exato da sessão.** O recorte mostra `7678136d0`, `rc=0`, `Ran 82` e `skipped=1`. Os dez módulos propostos declaram 59 métodos. Anexar SHA completo, Python, labels efetivos, relação nominal dos 82, ID do skip e a condição e razão exatas que o acionaram. Anexar os REDs iniciais de M6/M7 e, por caso e switch aplicável, original verde e mutante isolado vermelho no ORM real, com asserção, esperado e observado. **Qual teste pulou, se o skip é legítimo e se omite uma prova** ficam [nao verificado]. O runner remove a quarentena antes da execução e a registra como `QUARENTENA-PODADO`. O comando proposto com `-- --verbosity 2` encaminha a execução à VM na cópia, portanto também falta o argv efetivo da pista. `x_red_c49.txt:1` · `x_laco_c47_r.md:15` · `app/core/tests/test_ambiente_do_run.py:52` · `app/core/tests/test_ambiente_do_run.py:56` · `app/core/runner_quarentena.py:65` · `app/core/runner_quarentena.py:89` · `bin/suite.sh:551`

3. **Liberação e ordem de pouso, bloqueio 3 da c47 — fora do escopo do construtor, pendente da sessão.** O literal fornecido descongela a construção e decide a fonte do R1. O topo e a pergunta de desenho seguem abertos na cópia. **Acréscimo exato da sessão:** apresentar a conferência do literal no vivo, o registro `DESENHO ORACULO-E6-43-DEFEITOS` com lei, resposta, sítio e ID do aval, a baixa `RESPONDIDA`, os laços #4–#8 e `AVAL-CONFERIDO` se exigível. Para pousar, comprovar também o pouso prévio do comboio e a `LEI-AKITA` no corpo do commit efetivo, além da inteira certificada no SHA de pouso e do opus final novo. Os cinco blobs coincidem com as pós-imagens do patch. O vínculo Git ao SHA completo, o corpo do commit e os recibos de pouso ficam [nao verificado]. `x_tudo_anda.txt:1` · `x_laco_c47_r.md:16` · `app/docs/RELATO.md:1` · `app/docs/RELATO.md:24` · `diff_c47_c49.patch:1` · `CLAUDE.md:58` · `bin/pista_certifica.sh:6`

**Origem do R1 e TUDO-ANDA (1).** A testemunha exigida foi implementada. Com batidas `08:00–16:00` e pausa cadastrada `20`, o comparador recebe R1 `460` com espelho vazio e com espelho sintético `123`. Com o espelho fixo em `123`, a pausa `40` leva o R1 a `440`. O teste observa o comparador real, confere `460/440` nas linhas comparadas do CSV e exige RED se o argumento do comparador passar de `460` a `123`. No caso vazio, o teste confere `460` no comparador e batidas e pausa no CSV. O delta injeta a resposta do espelho e usa o caminho real `Command.handle → carregar_periodo → CSV`. `x_laco_c47_r.md:9` · `x_tudo_anda.txt:1` · `app/ponto/tests/test_oraculo_r1_c39.py:169` · `app/ponto/tests/test_oraculo_r1_c39.py:202` · `app/ponto/tests/test_oraculo_r1_c39.py:395` · `app/ponto/management/commands/e6_oraculo.py:363` · `app/ponto/management/commands/e6_oraculo.py:396`

**Esperados e mutante sobrevivente.** Os valores diários vêm de `480 − 20/40` pela L-032, em linha com o caso de pausa por duração da bateria. As bordas `0/15/15/60` vêm do art. 71. A L-034/O211 sustenta a seleção da aplicação e o empate entre aplicações. `30/100` são valores cadastrados na fixture e `35/45/20` são estímulos controlados. A fonte escrita separada para todos os desempates de rótulo entre pisos iguais fica [nao verificado]. `app/docs/LEIS.md:80` · `app/docs/LEIS.md:82` · `app/docs/LEIS.md:136` · `app/docs/PROMPTS.md:1074` · `app/docs/PROMPTS.md:1221` · `app/escala/models.py:6` · `app/ponto/tests/test_oraculo_r1_bateria.py:132` · `app/ponto/tests/test_oraculo_r1_c39.py:41` · `app/ponto/tests/test_oraculo_r1_c39.py:418` · `app/ponto/tests/test_oraculo_r1_c39.py:440`

O mutante que lê a duração do template vigente no lugar da duração congelada no DNA passa pela testemunha atual porque a fixture grava o mesmo valor nos dois. Para fazê-lo morrer em `test_r1_entregue_ao_comparador_e_publicado_no_csv_depende_do_cadastro`, fixar a pausa do template em `10` e variar só o DNA entre `20` e `40`. Na sonda em memória, os esperados `460/440` viraram `470/470` no mutante. Outra lacuna é o aplicado aos `361`: arredondar só essa consulta para `360` dá aplicado `15` com devido `60`. `test_quatro_bordas_do_art71_nos_dois_estados_do_switch` deveria exigir aplicado `60` aos `361` nos dois switches. Sobrevivência na inteira [nao verificado]. `app/docs/LEIS.md:71` · `app/ponto/oraculo_r1_dados.py:80` · `app/ponto/tests/test_oraculo_r1_c39.py:111` · `app/ponto/tests/test_oraculo_r1_c39.py:129` · `app/ponto/tests/test_oraculo_r1_c39.py:383` · `app/ponto/tests/test_oraculo_r1_c39.py:395` · `app/ponto/motor_calculo_v2.py:2084`

**Asserções anteriores.** Sim, o delta retira as provas por execução de erro, perfil, `join`, retorno da fixture e repetição da mesma expressão. A nova multiplicidade conta duas expressões no fonte. A c39 também perde a asserção dinâmica e o mutante de alias pré-capturado no ramo da praça. O inventário estático cobre esse sítio, e o RED do alias consta do relato do construtor. A ocupação posicional e o selo de independência foram preservados. A história anterior à base c47 fica [nao verificado]. `diff_c47_c49.patch:1` · `app/ponto/tests/test_oraculo_r1_c36.py:26` · `app/ponto/tests/test_oraculo_r1_c37.py:75` · `app/ponto/tests/test_oraculo_r1_c38.py:93` · `app/ponto/tests/test_oraculo_r1_c38.py:173` · `app/ponto/tests/test_oraculo_r1_c39.py:309` · `app/ponto/tests/test_oraculo_r1_c33.py:466` · `app/ponto/tests/test_oraculo_r1_independencia.py:190` · `x_c49_r.md:1`

**Isolamento.** A c39 usa instante fixo, fixtures próprias no banco de teste e CSV em memória. As threads aparecem em texto analisado pelo AST. O delta é restrito a cinco arquivos de teste, com zero `except` novos que engulam erros e zero fallbacks novos de cálculo. `_mutar` exige uma ocorrência do trecho e restaura o código em `finally`. `app/ponto/tests/test_oraculo_r1_c23.py:16` · `app/ponto/tests/test_oraculo_r1_c39.py:51` · `app/ponto/tests/test_oraculo_r1_c39.py:82` · `app/ponto/tests/test_oraculo_r1_c39.py:147` · `app/ponto/tests/test_oraculo_r1_c39.py:199` · `app/ponto/tests/test_oraculo_r1_c38.py:93` · `diff_c47_c49.patch:1`

## 11/12 15:01 · sessao a0cdda338811 · - · - · origem=Ronald (tmux)

- A testemunha de origem R1 existe. Mantém as batidas `08:00–16:00`, exige `460` no comparador com espelho vazio e com `123`, depois exige `440` com cadastro `40` e espelho `123`. O mutante troca `460` por `123` no comparador e a asserção exige o RED. O espelho fornece respostas sintéticas por mock. O CSV confere o R1 nas linhas comparadas e confere batidas e pausa também com espelho vazio. A execução nominal no ORM permanece [nao verificado]. `app/ponto/tests/test_oraculo_r1_c39.py:96`, `:169`, `:202`, `:223`, `:395`, `:413`
- A testemunha permite uma troca indevida da fonte de cadastro. Em sonda em memória, ler a duração do template atual no lugar do DNA congelado produziu os mesmos `460/440`, pois a fixture grava a mesma duração nos dois. Com template fixo em `10` e DNA `20→40`, o original deu `460→440` e o mutante deu `470→470`. Acrescentar esse contraste à própria testemunha da origem. A sobrevivência na suíte inteira permanece [nao verificado]. `app/docs/LEIS.md:71`, `app/ponto/oraculo_r1_dados.py:80`, `app/ponto/tests/test_oraculo_r1_c39.py:111`, `:129`, `:395`
- O censo perdeu uma autoridade em função chamada na inicialização antes de reimportar o neutro. A sonda em memória observou zero para reimportação anterior e posterior à invocação porque o corpo resolve nomes depois de todo o módulo. Acrescentar controle com chamada local direta antes e depois do reimport, exigindo um sítio na função apenas quando o reimport vier depois. `app/ponto/tests/test_oraculo_r1_c33.py:60`, `:298`, `:415`, `app/ponto/tests/test_oraculo_r1_c38.py:143`
- O censo também devolveu zero para `ThreadPoolExecutor` usado por `with`, com `pool.submit(identidade(oficial), 300)`. Acrescentar a delegação com origem na linha da submissão e manter inventário vazio com callback neutro. `app/ponto/tests/test_oraculo_r1_c33.py:40`, `:312`, `:393`
- O recibo de `82` ainda precisa de 23 IDs além dos 59 nominais e da identidade e razão do skip [nao verificado]. A quarentena poda antes da execução e tem contagem própria. O comando proposto tem `--verbosity 2` após `--`, combinação que o roteador da cópia encaminha à VM, de modo que o argv e a rota efetivos também precisam do recibo. `x_red_c49.txt:1`, `app/core/runner_quarentena.py:75`, `bin/suite.sh:554`, `app/core/tests/test_ambiente_do_run.py:50`

## 11/12 15:01 · sessao ee882ea17c09 · - · - · origem=Ronald (tmux)

**Censo do piso — faltando.** Reproduzi um falso verde no inventário integral da cópia. Acrescentei em memória `from escala.models import piso_intervalo_art71 as _extra` seguido de `def _extra(minutos=_extra(300))`. Python avalia o default enquanto `_extra` ainda aponta para a autoridade. O censo publica a nova função primeiro e perde a chamada. O original e o mutante passaram com os mesmos 14 registros. Acréscimo exato: percorrer defaults e decoradores com os vínculos vigentes antes de publicar o nome, e exigir chamada adicional em controles no módulo e na função, com um controle neutro. `app/ponto/tests/test_oraculo_r1_c33.py:350` · `app/ponto/tests/test_oraculo_r1_c33.py:486`

**Opacidade — faltando.** Em sonda, `asyncio.get_running_loop().run_in_executor(None, escolher(oficial), 300)` devolveu inventário vazio. O ponto de delegação pertence à cadeia do piso e `escolher(oficial)` é opaco. Em outra sonda, `ponte = {"piso": oficial}` seguido de `ponte["piso"](300)` reportou a chamada, `leitor.py:3`, como origem da opacidade, embora a publicação esteja em `leitor.py:2`. Acréscimo exato: registrar a delegação ao executor, preservar a origem de uma base já opaca ao subscrever e adicionar controles com autoridade e neutro. `app/ponto/tests/test_oraculo_r1_c33.py:276` · `app/ponto/tests/test_oraculo_r1_c33.py:310` · `app/ponto/tests/test_oraculo_r1_c33.py:415`

**Mutante do aplicado.** Aos `361`, `MotorBase._intra_minima` pode devolver `15` só no aplicado, deixando devido `60` e mantendo a expressão do piso e seu sítio. A matriz focal exige aplicado só em `241` e `360`. `test_quatro_bordas_do_art71_nos_dois_estados_do_switch` deveria cair ao exigir `{'60'}` aos `361` em ambos os switches. Sobrevivência na inteira [nao verificado]. `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/tests/test_oraculo_r1_c39.py:374`

**Asserções retiradas pelo redesenho.** A multiplicidade de execução, o erro de inicialização, a interrupção do perfil, os testes de término de threads, o retorno executado dos controles de estrelas e o recibo em runtime da chamada extra na praça saíram no delta. O censo estático cobre a multiplicidade no fonte e os dois escapes de finalização como delegações opacas. `app/ponto/tests/test_oraculo_r1_c36.py:17` · `app/ponto/tests/test_oraculo_r1_c37.py:66` · `app/ponto/tests/test_oraculo_r1_c38.py:78` · `app/ponto/tests/test_oraculo_r1_c38.py:173` · `app/ponto/tests/test_oraculo_r1_c39.py:307`

**Recibo.** Os cinco blobs correspondem às pós-imagens do patch. Vínculo ao commit [nao verificado]. A quarentena remove testes antes de executar e os publica separadamente como `QUARENTENA-PODADO`. O `skipped=1` agregado deixa ID, condição e legitimidade [nao verificado]. `diff_c47_c49.patch` · `app/core/runner_quarentena.py:65` · `app/core/runner_quarentena.py:89`

## 11/12 15:00 · sessao eb0c7b49b3c0 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Apliquei a c10 do D2. A validação passa `1` para o plantio avulso bem-sucedido, `2` para o par confirmado e `0` para a âncora recusada. O lote soma seus plantios e usa o mesmo total no retorno e na resolução. [validacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:841) · [materializacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/materializacao.py:2525) [nao verificado]

Na c9, os selos de `hora` avulsa e do par falharam com total `0`. Na c10, **53 testes locais passaram**. Os cinco mutantes falharam nas asserções esperadas ao descartar a contribuição avulsa, descartar a do par, forçar `1` na recusa, substituir a soma por `n_mat = 1` ou reduzir o total inicial a um booleano. O [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:9) contém os diffs aplicáveis, o comando Django e a mensagem de commit. [nao verificado]

Um teste auxiliar parou no import de `django.db.models.Prefetch`. A bateria Django, a suíte inteira, a certificação pelo Code e pelo opus e os resultados de produção ficam [nao verificado]. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:103) [nao verificado]

## 11/12 14:59 · sessao b6aa65ed93ea · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

Entreguei a F8 em [r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1), com o selo comportamental da lavra, a decisão compartilhada da fila, a conferência do TXT no FURO4 e o registro de `competencia_ja_paga`. O relatório inclui o comando do CI, 20 patches de mutação e a mensagem de commit. [nao verificado]

Passaram 43 testes sem banco. Os 20 patches passaram em `git apply --check` e foram rejeitados em sondas com dublês. O RED-CERTO pelas portas Django e a persistência seguem **[nao verificado]**. A cópia parou ao importar `django.core`, antes de carregar a suíte. [Execução](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:14) · [manage.py](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/manage.py:11) [nao verificado]

O POST do app retorna HTTP 409 se a empresa do colaborador mudar enquanto aguarda a trava. [api/views.py](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/api/views.py:2612)

## 11/12 14:58 · sessao b72c22a63fa4 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado 1 | proximo: corrigir a atribuicao da vespera e certificar o RED7 | onde: app/ponto/turnos.py:1266

**DECIDIDO PELA LEI L-020 e L-085: opção (2), erro de atribuição | contestável.** Na fixture, 04/11 é folga com `CelulaDia` gravada e sem marcos. O par `01:04–05:59` começa em 05/11 e fica nesse dia pelo próprio juiz. O gabarito de **17,35 h** está certo para essa fixture. [app/docs/LEIS.md:71,117] [CLAUDE.md:125–132] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:68–76,113–121,193–196] [app/ponto/turnos.py:253–256] [app/ponto/tests/test_turno_da_madrugada_pertence_a_vespera.py:42–45]

A chave de 04/11 falta no **mapa de marcos** porque o leitor só inclui dias com `dna.marcos`. O gerador também deixa `marcos=None` na folga, portanto a opção (3) reproduziria a mesma entrada do pareador. Em `_vespera`, o `.get(ontem, _bm_all)` fornece um plantão fictício de 04/11. O motor recebe esse dia e corta o par antes da apuração porque a fixture pede a janela a partir de 05/11. A opção (1) cristalizaria esse descarte no teste. [app/escala/utils.py:85–109] [app/ponto/management/commands/gerar_celulas.py:73–109] [app/ponto/turnos.py:1220–1223,1266–1267] [app/ponto/motor_calculo_v2.py:2724–2731,2784–2792] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:202–212] [app/docs/LEIS.md:136] [app/docs/CORTES.md:391] [nao verificado]

### Conta pela regra

| Dia julgado | Cadastro e batidas | Resultado esperado |
|---|---|---|
| 04/11 | Folga, sem marcos e sem batida na fixture. | **0 min atribuídos**. [app/ponto/tests/test_ramo2b_turno_que_cruza.py:68–76,117–121,193–196] |
| 05/11, par da madrugada | `01:04 E → 05:59 S`. Para o turno cadastrado de 05/11, os marcos são 05/11 às 18:00 e 06/11 às 06:00. As duas pontas do par distam mais de 3 h dos respectivos marcos. | **295 min trabalhados**, dos quais **236 min noturnos de relógio** até 05:00. A L-084 mantém o par integral. [app/docs/LEIS.md:116–117] [app/ponto/janela_he.py:41–61] [app/ponto/motor_calculo_v2.py:1796–1808] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:113–121] |
| 05/11, plantão 12x36 | `17:58 E → 06:26 S` de 06/11. Janela ativa, piso zero, sem autorização de HE. | **746 min trabalhados** = 720 até 06:00 + 26 de cauda. **2 min** ficam fora na entrada, **26 min** ficam pendentes na saída e a **base de HE do plantão é 720 min**, com **420 min noturnos de relógio**. [app/docs/LEIS.md:115] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:113–121,175–179] [app/ponto/motor_calculo_v2.py:2020–2038,3129–3139] |

Em 05/11, a lavratura deve somar **(295 + 746) / 60 = 17,35 h**, com **656 min noturnos de relógio** nos dois pares e **HE50 + HE100 = 0** pela régua 12x36 da fixture. Os **746 / 60 = 12,4333 h** do recorte correspondem só ao plantão. A correção da guarda foi sondada em memória: os dias dos pares passaram de `04, 05` para `05, 05`. Com véspera prevista ou chamada sem mapa, permaneceram `04, 05`. Lavratura pós-cura em Django e valores de produção [nao verificado]. [app/ponto/motor_calculo_v2.py:3172–3182,3227–3248] [app/ponto/services/dia_pago.py:207–216] [app/ponto/turnos.py:253–276,1266–1267] [x_r_construtor_p11.md:5–9]

### Brief p12

1. **Cauda do Partido.** Manter a opção (a) da p9. Certificar `03:00–07:43` com **283 trabalhados, base 240, 43 pendentes na Gestão e HE zero**. No D1, provar **11 trabalhados, base zero e 11 pendentes**, com as pontas e o dia julgado. Rodar o mutante P8-3, que deve derrubar o primeiro caso para **240 trabalhados com base implícita**, preservando D1. [app/docs/LEIS.md:115] [app/ponto/tests/test_par_pelo_turno_p5.py:10–65] [x_laco_p9_r.md:32,40]
2. **Selo SHA.** Depois de conferir o corpo autorizado no diff, atualizar o esperado de `MotorTurnoPartido` para `259e12eae06c492624a82875d9c504d6d4addd787d7f8dbe3fe0c91f869273b8`, medido nesta cópia com o recorte usado pelo selo. O corpo de `MotorTurnoPartidoNoturno` produz o SHA já esperado. O item segue como previsto na p11. [app/ponto/tests/test_ramo2b_c2u_escopo.py:73–81] [app/ponto/motor_calculo_v2.py:3252,3956–3963] [x_aval_2130.txt:1]
3. **RED numérico da régua `legais`.** Trocar a chamada privada da linha 401 por prova nos resultados públicos de `calcular_mes`. Manter P2 com **240 trabalhados e noturnos de relógio**, **1920/7 legais**, **base 180 às 04:00**, **60 pendentes** e **intra zero**. Com P1 de 221 min, `221 + 180 + 180/7 − 420 = 47/7`, dentro dos 10 min, portanto **HE50 zero**. Se o ganho da cauda entrar na base, a conta passa a **107/7 min de HE50**. Acrescentar o controle com entrada às 18:15, P1 de 225 min e **75/7 min de HE50** esperados. Registrar a divergência numérica real no `HEAD~1` e o verde na candidata. O `AttributeError` fornecido deixa essa prova pendente. O item segue independente do RED7. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:63–64,99–103,382–410] [app/ponto/motor_calculo_v2.py:3517–3540] [x_recorte_p10.txt:10–18] [nao verificado]
4. **Atribuição do RED7.** Em `parear_turnos::_vespera`, linha **1266**, restaurar o contrato da linha 1223: com mapa fornecido, consultar `marcos_por_dia.get(ontem)`; na chamada sem mapa (`None`), usar `_bm_all`. `_data_do_turno` continua julgando o início. Levar a cura em mão única à fatia **MOTOR-LE-O-TURNO-DIA-DO-PAR**, que já tem `_vespera` como sítio. Na p12, provar o dia e os minutos de **cada par** no mapa entregue ao `DiaPago`, manter **17,35 h** e **HE zero**, e rodar os controles de véspera prevista, véspera em folga e chamada sem mapa. [app/ponto/turnos.py:253–276,1220–1223,1262–1267] [app/ponto/tests/test_turno_da_madrugada_pertence_a_vespera.py:25–45] [app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:160–176] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:296–307] [app/docs/BACKLOG.md:2118]

O item 4 atua no juiz existente e aplica a zona inviolável da **grade e célula soberanas**. O `!` PAR do COMBOIO cobre `motor_calculo_v2.py` dentro do escopo da PAR. A cura de `_vespera` segue pelo dono registrado, com DIFF por rubrica na sombra. Para certificar o comboio, conferir os quatro invariantes, um escritor de `PeriodoCalculo.c9`, a bateria dos 45 labels e os 29 casos V6 com negativos, DIFF sombra e Opus final. `GUARDA_COMPETENCIA`, o gravado da exportada e a porta do export ficam protegidos. Identidade Git da cópia, RED numérico no `HEAD~1`, bateria pós-cura, mutante, DIFF e Opus [nao verificado]. [CLAUDE.md:118–132,154–160,170–184] [app/docs/BACKLOG.md:1996,2118,2150,2863] [x_aval_2130.txt:1] [x_laco_p9_r.md:41–42]

## CENSO

- **leitores:** `_vespera` lê o mapa de marcos. `turnos_de_batidas` e a porta de `turnos_do_colab` usam o pareador. O motor lê `Turno.data_turno`, recorta pelo dia julgado e publica `resultado.dia_da_jornada`. `dia_pago.lavrar` lê esse mapa e soma os minutos. A Gestão lê as pontas publicadas por dia julgado. [app/ponto/turnos.py:1266,1584–1586,1906–1921,2004–2010] [app/ponto/motor_calculo_v2.py:2724–2731,2789–2792,3087] [app/ponto/services/dia_pago.py:128–132,207–216] [app/ponto/janela_he.py:202–229] [nao verificado]
- **escritores:** `montar_dna` produz os marcos congelados. `_mk` materializa `Turno.data_turno` pela resposta de `_data_do_turno`. `calcular_mes` publica o mapa do motor e atribui `PeriodoCalculo.c9` a partir do par julgado. `dia_pago.lavrar` grava as linhas de `DiaPago`. [app/ponto/management/commands/gerar_celulas.py:73–109] [app/ponto/turnos.py:280–292] [app/ponto/motor_calculo_v2.py:2823–2825,3087] [app/ponto/services/dia_pago.py:387–405]
- **DECISOES:** opção (2) pela L-020 e L-085. A L-084 resolve a medida do par da madrugada e a L-097(b) resolve a cauda do plantão. O V6 conserva o separador por classe. O registro R1 V3 manda julgar pelas batidas vigentes e mantém `_vespera` com o dono já registrado. Nenhuma lei nova pela L-117. [app/docs/LEIS.md:71,115–117,138] [app/docs/BACKLOG.md:2118,2150] [CLAUDE.md:174–184]
- **perguntas de lei: 0.** [CLAUDE.md:174–184]

## 11/12 14:57 · sessao becd5544f4d5 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir o recorte c58 e executar os 23 selos de dois aliases | onde: x_recorte_c57.log:2053

Os dois bloqueios são o recorte vermelho e a prova de dois aliases pendente. O recorte descobriu 231 testes, com 20 `ERROR`, 9 `FAIL` e 23 `skipped`. A execução dos mesmos labels em `fe593083e` fica [nao verificado]. A comparação abaixo usa os arquivos dos dois commits e o anexo raspado. Entrego o `r.md` nesta resposta, em modo somente leitura. `x_recorte_c57.log:2,2051–2053` · `x_comando_recorte.txt:3`

## 1. Os 20 ERROR e 9 FAIL

### 19 ERROR por quebra do contrato do crédito parcial

**Regressão de `fe593083e..fc9c0bec1`.** O mensal e o espelho entregam o colaborador à apuração por fatia. A fatia passa `colab.id` ao motor, que encaminha esse inteiro a `parciais_com_ponta_por_dia`. O diff passou a exigir uma instância no serviço de crédito. A exceção ocorre na leitura de `_state`, antes da consulta de ausências, inclusive em dias sem parcial. Na base, a mesma chamada por PK chegava ao filtro ORM `colaborador=colab`. Isso prova a origem nova desse `AttributeError`. O resultado completo dos testes na base fica [nao verificado]. `app/ponto/services/fechamento.py:413–418,1030` · `app/ponto/services/espelho.py:1199–1203` · `app/ponto/motor_calculo_v2.py:1283–1284,1363–1373,2533` · `fe593083e:app/ponto/services/credito_parcial.py:23–31` · `fe593083e:app/ponto/turnos.py:2618–2630` · `x_recorte_c57.log:942–950`

Trecho causal do diff em `app/ponto/services/credito_parcial.py:23–31`:

```diff
-    parciais = parciais_vigentes()
+    using = colab._state.db
+    parciais = parciais_vigentes(using=using)
+    pagos = abonam_vigentes(using=using)
```

Na tabela, `C2` é `app/ponto/tests/test_folha_online_defasagem_c2.py` e `Folha` é `app/ponto/tests/test_folha_online_defasagem.py`. As linhas de código indicam onde cada teste chamou a lavra inicial. `C2:50–53` · `Folha:905–911`

| ERROR | Código | `x_recorte_c57.log` |
|---|---|---|
| `test_mover_feriado_passado_preserva_as_duas_competencias` | `C2:101` | `:909,950` |
| `test_reativar_aplicacao_relavra_e_repetir_preserva_a_foto` | `C2:146` | `:953,991` |
| `test_regime_relavra_aberta_e_a_via_generica_relavra_exportada_liberada` | `C2:170` | `:994,1032` |
| `test_aprovar_atestado_preserva_mensal_e_diario_exportados_na_guarda` | `Folha:1635` | `:1035,1076` |
| `test_atestado_parcial_aprovado_e_movido_relavra_origem_e_destino` | `Folha:1026` | `:1079,1120` |
| `test_cadastrar_aplicacao_de_convencao_relavra_o_adicional_noturno` | `Folha:1599` | `:1123,1161` |
| `test_cadastrar_feriado_futuro_regenera_e_emite_pedido` | `Folha:1214` | `:1164,1205` |
| `test_cadastrar_feriado_hoje_e_passado_preserva_foto_e_celula` | `Folha:1152` | `:1208,1249` |
| `test_cadastrar_feriado_passado_encerra_falta_espuria_com_trilha_sem_pedido` | `Folha:1194` | `:1252,1293` |
| `test_desativar_aplicacao_de_convencao_relavra_o_adicional_noturno` | `Folha:1616` | `:1296,1334` |
| `test_desfazer_retratacao_recompoe_o_turno_que_cruza_a_competencia` | `Folha:956` | `:1337,1375` |
| `test_edicao_mista_futuro_para_passado_entre_competencias` | `Folha:1250,1315` | `:1378,1422` |
| `test_edicao_mista_futuro_para_passado_na_mesma_competencia` | `Folha:1250,1309` | `:1425,1469` |
| `test_edicao_mista_passado_para_futuro_entre_competencias` | `Folha:1250,1312` | `:1472,1516` |
| `test_edicao_mista_passado_para_futuro_na_mesma_competencia` | `Folha:1250,1306` | `:1519,1563` |
| `test_editar_regime_da_empresa_relavra_o_adicional_noturno` | `Folha:1567` | `:1566,1604` |
| `test_editar_regua_sindical_relavra_o_adicional_noturno` | `Folha:1580` | `:1607,1645` |
| `test_excluir_feriado_passado_preserva_foto_e_celula` | `Folha:1165` | `:1648,1689` |
| `test_mover_feriado_futuro_para_hoje_ou_passado_regenera_sem_pedido`, destino **10/11** | `Folha:1173–1181` | `:1692,1729` |

### 1 ERROR em cascata na fixture de feriado

`test_mover_feriado_futuro_para_hoje_ou_passado_regenera_sem_pedido`, destino **09/11**. O primeiro `subTest` insere o feriado nacional de 11/11, quebra na lavra e deixa de chegar ao `delete` no fim do corpo. O segundo `subTest` tenta inserir a mesma chave e toma `IntegrityError` antes do POST de edição. **Defeito de isolamento de teste preexistente, exposto pela regressão.** Na base, a fixture já reutilizava a chave e só limpava no fim. A duplicidade numa execução da base fica [nao verificado]. `Folha:1173–1190` · `app/core/models.py:12–15,24–28` · `fe593083e:app/ponto/tests/test_folha_online_defasagem.py:367–384` · `x_recorte_c57.log:1692–1732,1801–1802`

### 5 FAIL explicados pelo rollback da etapa de célula

**Regressão de execução causada pela combinação dos diffs.** A base encerrava o `atomic` da reconciliação e somava seus resultados antes de abrir outro `atomic` para a fábrica e a ponta pequena. Em c57, `decidir_eventos` ficou no mesmo `atomic` dos efeitos e da baixa. Quando o crédito parcial recebe o inteiro, a exceção desfaz carimbos e retratações e interrompe a publicação dos contadores. Os dois testes de órfã chegaram à asserção após a porta real devolver sucesso e preencher a instância. A releitura trouxe via vazia. Os cinco traces da ponta pequena chegam ao mesmo `_state`. A associação individual de cada trace a um teste, no log paralelo, fica [nao verificado]. `fe593083e:app/chamados/reconciliador.py:1634–1653` · `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:332–355,426–433` · `app/chamados/tests/test_c20_juiz3_outbox.py:250–311` · `app/ponto/services/ponta_pequena.py:49–62,94–118` · `x_recorte_c57.log:382–426,428–472,569–613,689–733,735–779`

Trecho causal do diff em `app/chamados/reconciliador.py:1684–1706,1874–1884`. Estas linhas entram no `atomic` que já executou `_processar_eventos_do_colaborador`:

```diff
+                                if not falhas:
+                                    perguntar_por_eventos(colab, eventos_de_celula, agora)
+                                    efeitos['ponta_pequena'] += decidir_eventos(colab, eventos_de_celula, agora)
```

Na tabela, `Guarda` é `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py` e `C20` é `app/chamados/tests/test_c20_juiz3_outbox.py`.

| FAIL | Efeito observado e código | `x_recorte_c57.log` |
|---|---|---|
| `test_A2_evento_orfa_entrega_coluna_nula_e_resposta_none` | Via persistida vazia em vez de `fantasma`. `Guarda:345–355,458–459` | `:1831,1857` |
| `test_A2_evento_orfa_usa_foto_anterior_a_validacao` | Via persistida vazia depois do retorno bem-sucedido da porta. `Guarda:345–355,461–463` | `:1862,1888` |
| `test_MORDE_consumir_2x_e_1_retratacao` | Primeira passagem devolve `premissa=0`; o teste espera 1. `C20:299–311` | `:1959,1979` | [nao verificado]
| `test_RED_turno_fechado_pelo_recompute_o_consumidor_retrata_o_pai_e_o_furo_espera_a_celula` | Pai segue `aberto` depois do consumo. `C20:270–284` | `:2003,2024` |
| `test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo` | Furo segue `em_analise` depois do rejulgamento e do consumo. `C20:286–297` | `:2027,2048` |

### 4 FAIL restantes

| FAIL | Causa e classificação | `x_recorte_c57.log` |
|---|---|---|
| `test_A2_evento_celula_absolveu_exclui_validada_apos_selecao` | **Instrumentação de teste preexistente invalidada pelo diff.** A chamada mudou de `trava_do_colaborador(_cid)` para `trava_do_colaborador(colab)`. O espião compara o argumento bruto com um PK inteiro, então a validação interposta fica sem executar e a candidata permanece na seleção. A chamada da base correspondia à comparação do espião. `fe593083e:app/chamados/reconciliador.py:732` · `app/chamados/reconciliador.py:734–744` · `app/chamados/models.py:3151–3157,3186,3207` · `Guarda:54–69,323–344,375–378` | `:1805,1828` |
| `test_RED_prefetch_velho_esconde_validacao_so_na_sequencia` | **Mesmo defeito de instrumentação.** `interposta=[]` encerra o teste antes da asserção que mede se o C6 leu a validação vigente. Os mutantes de E2 também estão presos às grafias antigas de `atomic()` e da chamada com `_cid`. `fe593083e:app/chamados/reconciliador.py:732` · `app/chamados/reconciliador.py:734–744` · `Guarda:54–114,385–414` | `:1893,1919–1926` |
| `test_15_atomicidade_chamado_followup` | **Injeção de teste preexistente invalidada pelo diff.** A base usava `FollowupChamado.objects.create`, o alvo do patch. O diff cria `notas = FollowupChamado.objects.using(using)` e chama `notas.create`, inclusive no alias `default`. A exceção injetada fica fora desse caminho. O receiver abrange status e nota no mesmo `atomic`. O log mostra `resolvido` onde se esperava `aberto`; a asserção para antes da contagem de notas. O teste 11 usa o mesmo patch e seu `ok` fica sem prova da injeção. `fe593083e:app/chamados/services/nota.py:102–107` · `app/chamados/services/nota.py:88–90,105–112` · `app/chamados/signals.py:42–58` · `app/chamados/tests/test_signals.py:203–223,277–301` | `:550–551,1929,1953–1956` |
| `test_MORDE_falha_na_premissa_deixa_o_evento_do_colab_pendente` | **Regressão no diagnóstico persistido.** A base acrescentava `premissa ch=<pk> <classe>: <mensagem>`. O diff ativa `etapa_da_celula(...)` e acrescenta `if frota_mensal_estrita(...) or pai_pertence_a_etapa(...): raise` antes dessa anotação. O tratamento externo carimba apenas classe e mensagem. O teste passou pelas asserções de falha e pendência e encontrou uma tentativa com `RuntimeError: juiz da premissa`, sem o chamado. `fe593083e:app/chamados/reconciliador.py:1950–1953` · `app/chamados/reconciliador.py:1693,1704–1714,2017–2022` · `app/ponto/services/frota_mensal.py:49–60` · `C20:313–333` | `:646–665,1982–2000` |

**Recorte de base para o executor autorizado.** Os defeitos de fixture e instrumentação acima já têm suas origens localizadas. A ocorrência dos vereditos observados na base é [nao verificado]. Use uma worktree limpa em `fe593083e`, os mesmos 20 labels e o mesmo `-v 2` do anexo, que seleciona a rota VM. O c48 com 296 verdes usou outro conjunto de labels, conforme o enunciado; sua lista exata e seu log estão [nao verificado]. `x_comando_recorte.txt:2–3` · `bin/suite.sh:551–555,886–896`

```bash
bash /home/ronald/saas-hasner/bin/suite.sh --dir "$WT_BASE_FE593083E" --only "\ [nao verificado]
ponto.tests.test_folha_online_defasagem ponto.tests.test_folha_online_defasagem_c2 \
ponto.tests.test_folha_online_defasagem_c27_fila ponto.tests.test_feriado_recorte_sem_banco \
ponto.tests.test_feriado_guarda_c11n chamados.tests.test_selo_rejuncao_celula \
chamados.tests.test_e4c_f5_guarda_reconciliador core.tests.test_contract_feriado_fonte \
chamados.tests.test_o66_cartorio_desligado ponto.tests.test_c3_ordem_dos_receivers_da_batida \
chamados.tests.test_reg_externa_disputa_beco chamados.tests.test_reg_externa_corrigir_remover \
ponto.tests.test_f4e_ordem_batida chamados.tests.test_varredura_becos_evento_pergunta \
chamados.tests.test_signals chamados.tests.test_e4c_f5_guarda_par_s143 \
chamados.tests.test_e4c_f5_guarda_plantio_s144 chamados.tests.test_c20_juiz3_outbox \
ponto.tests.test_nucleo_chokepoint ponto.tests.test_cadastro_futuro_sem_banco" -- -v 2
```

## 2. Os 23 pulados e a rota da suíte [nao verificado]

**23 de 23 são selos de dois aliases.** São 22 da `FolhaOnlineAliasesC56Test` e um da `TravaEntregaAliasesC56Test`. A condição efetiva do `skipUnless` é a presença de `calendario` em `settings.DATABASES`. A flag está na mensagem do skip e seleciona o ramo de dois bancos em `ci_tenants.py`. Esse ramo herda `ci`, cria dois bancos de teste com schema `public` e usa `MIGRATE=False` em `calendario`. O `ci` atual declara só `default`. A suíte fixa `--settings=config.settings.ci`, rejeita `--settings` nas opções extras e o `-v 2` do anexo leva o recorte à VM. `Folha:45–51,766–770` · `app/config/settings/ci.py:6–19` · `app/config/settings/ci_tenants.py:8–34` · `bin/suite.sh:232–253,551–555,860–861,890–896` · `x_recorte_c57.log:1,336–357,669,2053`

| Caminho | Como funciona e quanto custa |
|---|---|
| **(a) Rodar dentro da inteira sob `ci`. Recomendado para integração permanente.** | Declarar `calendario` no próprio `ci`, com a mesma definição de teste reutilizada pelo ramo C56, nome derivado de `REGUA_DB` com sufixo `_ato`, banco distinto e `MIGRATE=False` para o alias extra. As classes devem exigir ambos os aliases sob CI, de modo que a ausência da infraestrutura apareça como erro de configuração. A inteira e o pre-push passam a pagar preparação e descarte do segundo banco, criação das tabelas, possíveis clones por worker, conexões e execução dos 23 corpos. Há também testes com `databases='__all__'`. O custo incremental em tempo e recursos está [nao verificado]. `app/config/settings/ci.py:6–19` · `app/config/settings/ci_tenants.py:8–18` · `Folha:49–51,766–770` · `app/chamados/tests/test_painel_colab_lixo.py:7–8` · `bin/pre-push.sh:184–188` · `x_recorte_c57.log:331–334` |
| **(b) Rota explícita de settings na suíte.** | Se a medição tornar indesejável pagar o segundo banco em toda inteira, criar um perfil fechado na própria suíte, antes de `--`, com settings e flag determinados pelo perfil. Para valer nas pistas, o perfil precisa seguir do pedido ao lançador e aparecer na prova do run. Hoje o pedido leva SHA, paralelismo e labels. O custo de execução fica no perfil acionado, com custo de implementação e selos de rota na VM e nas pistas. É instrumento em `bin/` comum, com contrato e pouso próprios. `bin/suite.sh:196–212,232–253,665–669,886–896` · `CLAUDE.md:225–227` · `.claude/skills/fila-e-dossie/SKILL.md:31–36` · `.claude/skills/raias-e-pouso/SKILL.md:46–49,67–72` |
| **(c) Recorte PostgreSQL separado. Recomendado para colher a prova focal antes da integração.** | O executor autorizado pode rodar as duas classes, no mesmo SHA, no container de teste e sob a trava canônica. Dentro dele, a chamada é `C56_DOIS_ALIASES=1 python manage.py test ponto.tests.test_folha_online_defasagem.FolhaOnlineAliasesC56Test ponto.tests.test_folha_online_defasagem.TravaEntregaAliasesC56Test --settings=config.settings.ci_tenants --parallel 1 --noinput -v 2`. Custa uma execução adicional de dois bancos, com log e rc próprios. A suíte já tem precedente de settings em execução separada para o control-plane. A prova focal complementa a inteira certificada. `bin/trava_teste.sh:14–21,35–42` · `app/config/settings/ci_tenants.py:8–18` · `.claude/skills/suite-e-pistas/SKILL.md:38–45` · `bin/pre-push.sh:186–199` |

**O que a obra pode certificar até lá.** Hoje o anexo prova os resultados individuais exibidos e o veredito vermelho do recorte. As sondas do construtor têm o alcance da execução em memória que ele relatou. A LEI-AKITA 5 exige RED pelo motivo certo e a 8 exige medir pela função real. Mesmo uma futura inteira verde que ainda pule os 23 deixa a prova de dois aliases pendente: o certificador da pista confere labels, `Found`, `Ran`, rc e OOM, e exclui settings de seus critérios. Isolamento ORM, contenção PostgreSQL, inteira verde, L-114, DIFF em sombra, reversão, hashes do gravado e do TXT e efeitos em produção estão [nao verificado]. `CLAUDE.md:22–30,153–161` · `bin/pista_certifica.sh:5–13,103–115` · `app/docs/LEIS.md:154` · `x_recorte_c57.log:336–357,669,2051–2053` · `x_r_construtor_c57.md:105–112`

## 3. Brief fechado do construtor c58

A cura deve conservar a atomicidade da etapa e usar os tratamentos de erro existentes. Zero `except` novo que absorva erro e zero fallback. Registrar o RED de cada correção antes da cura e o mutante que reprova pela asserção correspondente. `CLAUDE.md:11–13,22–30` · `app/chamados/reconciliador.py:1684–1714,2017–2022`

1. **Transportar a identidade do ato até o crédito parcial.** Corrigir a fronteira entre `app/ponto/services/fechamento.py`, `app/ponto/services/espelho.py`, `app/ponto/services/credito_parcial.py` e `app/ponto/turnos.py`. Preservar o contrato de PK onde ele é usado como identificador e transportar o colaborador ou o alias explícito até a leitura de ausências e dos dois conjuntos do catálogo. Qualquer edição de `app/ponto/motor_calculo_v2.py` exige o aval literal. O RED pela porta real do mensal e do espelho deve primeiro reproduzir o erro de tipo. O adversarial põe o mesmo PK nos dois bancos, com parcial com horário e catálogos divergentes, e deve reprovar pelo abatimento errado se o alias se perder. O selo atual de `creditos_por_dia` entra por instância e mede crédito sem horário. No consumidor real, manter a ponta pequena habilitada e cobrar os cinco resultados de órfã, pai e furo da seção 1, com baixa, trilha e idempotência. **Frase final** — “Mensal e espelho leem o crédito no alias do ato, e o consumidor confirma uma única vez os efeitos da célula.” `app/ponto/services/fechamento.py:413–418` · `app/ponto/services/espelho.py:1199–1203` · `app/ponto/services/credito_parcial.py:23–31,36–51,63–70` · `app/ponto/turnos.py:2620–2635` · `app/ponto/motor_calculo_v2.py:1363–1373,2533` · `Folha:131–176` · `Guarda:345–366` · `C20:270–311` · `CLAUDE.md:118–119`

2. **Isolar os dois destinos do feriado.** Em `Folha:1173–1190`, dar a cada cenário sua própria fixture e fronteira de rollback, por exemplo em dois métodos de teste com o mesmo corpo de negócio. O RED de isolamento deve mostrar que uma falha deliberada no primeiro cenário permite ao segundo criar seu feriado e chegar ao POST. Os dois testes devem continuar conferindo a célula futura regenerada e a ausência de pedido financeiro para hoje ou passado. **Frase final** — “Cada destino prova sua edição com calendário e fotos próprios.” `Folha:1134–1148,1173–1190` · `x_recorte_c57.log:1692–1732,1801–1802` [nao verificado]

3. **Restaurar os REDs da guarda E2.** Em `Guarda:54–114`, comparar o PK no espião e encaminhar à trava real a instância recebida. Atualizar as âncoras AST para o `atomic` com escopo e a chamada atual. Os três mutantes devem reprovar pela leitura antes da trava, pela validação vigente ausente no C6 e pelo SQL que aborta a transação chamadora ao sair do savepoint, respectivamente. **Frase final** — “A validação interposta chega à releitura sob a trava do colaborador do ato.” `Guarda:54–114,335–366,385–414,435–456` · `app/chamados/reconciliador.py:734–744` · `x_recorte_c57.log:1805,1828,1893,1919–1926`

4. **Fazer a falha da nota Defesa 1 atingir a gravação real.** Em `app/chamados/tests/test_signals.py`, corrigir os testes 11 e 15 para injetar em `FollowupChamado.save`, restringir à nota daquele pai e verificar que a injeção foi acionada. O RED do mutante sem o `atomic` deve acusar status resolvido após a falha da nota. O controle de sucesso deve persistir status, nota e autor no alias do ato. **Frase final** — “Status do pai e nota da Defesa 1 gravam juntos, e a falha da nota reverte o status.” `app/chamados/tests/test_signals.py:203–223,277–301` · `app/chamados/signals.py:42–58` · `app/chamados/services/nota.py:88–110` · `Folha:339–361` · `x_recorte_c57.log:550–551,1929–1956`

5. **Recuperar o identificador do chamado no erro da fila.** Em `app/chamados/reconciliador.py`, levar `premissa ch=<pk>` ao carimbo pelo tratamento existente, mantendo a exceção original e o rollback. O RED C20 deve reprovar especificamente pela falta do contexto. O selo com dois eventos deve exigir uma tentativa por evento, ambos pendentes, pai e filho preservados após a falha e uma baixa por evento com autoria no retry. **Frase final** — “A falha identifica o chamado, preserva os dois eventos e o retry conclui a etapa.” `app/chamados/reconciliador.py:1693–1714,1998–2022` · `C20:313–333` · `Folha:529–585` · `x_recorte_c57.log:646–665,1982–2000`

6. **Fechar a prova dos aliases.** Colher o recorte focal pela rota (c) e medir o custo da integração (a). Na integração, os 23 devem executar com `default` e `calendario` reais. Nos REDs, a troca de alias deve reprovar por escrita, consulta ou autoria no homônimo errado. Na contenção, a retirada da trava deve reprovar porque a segunda transação do ato deixa de esperar, enquanto o homônimo de `default` continua respondendo a `NOWAIT`. O selo de contenção chama o consumidor real e substitui o recálculo no ponto em que observa

[truncado em 20000 de 20403 caracteres]

## 11/12 14:57 · sessao 08a305e39ea2 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Implementei uma pauta por colaborador, vínculo e piso. A competência aparece no texto da primeira emissão. Se o cadastro continuar abaixo do mínimo em dia posterior ao fechamento local, a mesma PK volta a ficar viva, com trilha e contador relavrado. [fabrica_da_celula.py](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/chamados/services/fabrica_da_celula.py:464) · [services.py](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/pautas/services.py:304)

**Validação bloqueada na pista Django.** O comando dos dois módulos parou no import de `django.core`. A execução isolada com dublês registrou três falhas esperadas na c9 e oito verificações passando com a cura. A suíte Django e os dados de produção ficam [nao verificado]. Os resultados, os diffs dos mutantes e a mensagem de commit estão no [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/r.md:1). [manage.py](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/manage.py:11) [nao verificado]

**m1** recoloca a competência no prefixo. O teste contou 2 cabeças e esperava 1. [teste](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:272) [nao verificado]

```diff
-            prefixo = f'{motivo} [vínculo #{vinculo.pk}]'
+            prefixo = f'{motivo} [vínculo #{vinculo.pk}, competência {mes:02d}/{ano}]'
```

**m2** deixa a cabeça fechada seguir para a primeira emissão. O teste contou 2 cabeças e esperava 1. [teste](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:287) [nao verificado]

```diff
-            if fechada is not None:
-                reacender_pelo_sistema(fechada, motivo=motivo, dia=atual.data)
-                return
```

**m3** remove a guarda da data civil. `vivas().exists()` devolveu `True` quando o teste esperava `False`. [teste](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:309) [nao verificado]

```diff
-    if fechamento is None or dia <= timezone.localdate(fechamento):
+    if fechamento is None:
```

## 11/12 14:55 · sessao c5290593a44a · - · - · origem=Ronald (tmux)

- Os 23 skips são dos selos de dois aliases. `FolhaOnlineAliasesC56Test` tem 22 e `TravaEntregaAliasesC56Test` tem 1. A condição real é a presença de `calendario` em `settings.DATABASES`. A flag no texto do skip ativa esse alias quando `ci_tenants` é carregado. A CI canônica declara apenas `default`. `x_recorte_c57.log:336–357,669,2053`; `app/ponto/tests/test_folha_online_defasagem.py:45–51,766–770`; `app/config/settings/ci.py:6–19`; `app/config/settings/ci_tenants.py:8–18`.

- **(a) Integração recomendada.** Declarar os dois bancos PostgreSQL no próprio `config.settings.ci`, com nome do alias de teste derivado do `REGUA_DB` e sufixo distinto. Manter `MIGRATE=False` no alias de fixtures e fazer as classes exigirem os dois aliases. O custo inclui provisionar, clonar e descartar o banco extra e executar os 23 corpos na inteira e no pre-push. Há teste com `databases = '__all__'`, então recortes sem os selos também podem provisionar o alias. Tempo e espaço reais [nao verificado]. `app/config/settings/ci.py:6–19`; `app/config/settings/ci_tenants.py:11–18`; `app/chamados/tests/test_painel_colab_lixo.py:7–8`; `bin/regua.sh:168–169`; `bin/pre-push.sh:186–188`; `x_recorte_c57.log:331–334`.

- **(b) Perfil explícito na porta.** Declarar uma opção fechada no parser do `bin/suite.sh` e repassá-la ao executor da VM e aos lançadores das duas pistas, com identificação no log. Hoje `--settings` é recusado nas extras, `-v 2` desvia à VM, a VM fixa CI e a pista recebe SHA, paralelismo e labels. A obra seria de instrumento e pousaria por conta própria. `bin/suite.sh` é `bin/` comum. `bin/pista_certifica.sh`, caso tocado, é cláusula pétrea. Custo de transporte, selos de host, operação e um job adicional se a íntegra mantiver um alias. `bin/suite.sh:196–212,232–253,554–555,665–669,890–896`; `bin/codex_pergunta.sh:293–302`; `CLAUDE.md:225–227,239–245`; `.claude/skills/raias-e-pouso/SKILL.md:46–49,67–72`; `.claude/skills/fila-e-dossie/SKILL.md:36`.

- **(c) Prova focal antes da integração.** Para executor autorizado, usar o mesmo checkout, ambiente PostgreSQL isolado e a trava canônica, com `C56_DOIS_ALIASES=1 python manage.py test ponto.tests.test_folha_online_defasagem.FolhaOnlineAliasesC56Test ponto.tests.test_folha_online_defasagem.TravaEntregaAliasesC56Test --settings=config.settings.ci_tenants --parallel 1 --noinput -v 2`. Colher RED por asserção de negócio no mutante, verde e recibo do recorte. O custo é um job de dois bancos e 23 casos por revisão sob prova. Há precedente de settings separados para control-plane e de runner com settings alternativo sob a trava. A certificação de pouso exige a inteira. `app/config/settings/ci_tenants.py:8–18`; `bin/trava_teste.sh:14–19,35–42`; `bin/regua_relogio.sh:43–55`; `bin/pre-push.sh:186–199`; `.claude/skills/suite-e-pistas/SKILL.md:44–45`; `CLAUDE.md:22–30`.

- O log comprova recorte vermelho. O certificado mecânico da inteira usa `Ran = Found − podados` e rc do processo, sem exigir a execução das asserções de um caso skipped. Até a prova em dois aliases, ficam [nao verificado] o isolamento real, a contenção, a inteira, L‑114, sombra/DIFF, reversão, hashes e produção. `x_recorte_c57.log:1–2,336–357,669,2051–2053`; `bin/pista_certifica.sh:8–13,107–115`; `x_r_construtor_c57.md:101,105–112`.

## 11/12 14:54 · sessao 28e605ebe3e0 · - · - · origem=Ronald (tmux)

Dos quatro FAIL de `GuardaReconciliadorTest`, dois são regressões no apoio de testes preexistentes e dois exibem perda de uma escrita feita pelo consumidor. `x_recorte_c57.log:1805`, `:1831`, `:1862`, `:1893`. [nao verificado]

- **`test_A2_evento_celula_absolveu_exclui_validada_apos_selecao` e `test_RED_prefetch_velho_esconde_validacao_so_na_sequencia`.** O diff mudou `trava_do_colaborador(_cid)` para `trava_do_colaborador(colab)`. A trava aceita ambos e deriva o alias da instância. O espião do teste compara o argumento bruto com um PK, então a validação interposta jamais roda. Isso explica a candidata ainda selecionada e `interposta=[]`, respectivamente. A chamada antiga casava com o espião por leitura. Execução na base [nao verificado]. `fe593083e:app/chamados/reconciliador.py:732`, `app/chamados/reconciliador.py:734`, `:740`, `app/chamados/models.py:3151`, `:3186`, `:3207`, `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:54`, `:344`, `:404`, `x_recorte_c57.log:1828`, `:1919`.
- **`test_A2_evento_orfa_entrega_coluna_nula_e_resposta_none` e `test_A2_evento_orfa_usa_foto_anterior_a_validacao`.** Alcançar a asserção em `:355` prova que a porta real retornou `True`, recebeu `None` na resposta e deixou a instância materializada. A releitura no banco trouxe via vazia. O diff deslocou fábrica e ponta pequena do segundo `atomic` para o mesmo `atomic` em que a órfã recebe o carimbo. A fixture tem o turno encerrado e usa o limite positivo padrão. Os dois traces do mesmo colaborador terminam em `_state` sobre o inteiro do motor, falha capaz de desfazer o carimbo pela fronteira transacional nova. A associação individual de cada traceback a um dos testes paralelos fica [nao verificado]. A base isolava a etapa de reconciliação antes da ponta e aceitava PK no crédito. Resultado da base [nao verificado]. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:146`, `:332`, `:345`, `:355`, `:426`, `:458`, `app/colaboradores/models.py:82`, `app/chamados/reconciliador.py:1684`, `:1697`, `:1883`, `app/ponto/services/ponta_pequena.py:49`, `:98`, `app/ponto/services/credito_parcial.py:26`, `fe593083e:app/chamados/reconciliador.py:1634`, `:1644`, `:1650`, `x_recorte_c57.log:382`, `:426`, `:428`, `:472`, `:1857`, `:1888`.

Para c58, normalize o argumento só na comparação do espião e encaminhe-o intacto à trava real. Ajuste as âncoras AST que esperam literalmente `transaction.atomic()` e `trava_do_colaborador(_cid)` e mantenha o RED de ordem SQL, releitura da validação e savepoint com erros de asserção de negócio. **Frase final:** “A validação interposta chega à releitura sob a trava do colaborador do ato.” `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:54`, `:72`, `:86`, `:94`, `:102`, `:338`, `:404`, `:448`, `app/chamados/tests/cortes_f2_f9_apoio.py:96`.

Para o consumidor, corrija a perda de contexto do crédito parcial e mantenha o `atomic` que envolve os efeitos e a baixa. O catálogo e o queryset de ausências devem receber o mesmo alias. A entrada de fechamento já tem o colaborador. A API do motor usa seu PK em outros leitores e a alteração direta do motor exige aval explícito. Rode os selos da órfã com o caminho real até `decidir_eventos`, com controle de falha posterior que preserve pendência e permita retry. **Frase final:** “O carimbo, a trilha e a baixa são confirmados juntos quando a etapa conclui.” `app/ponto/services/fechamento.py:413`, `app/ponto/services/espelho.py:1200`, `app/ponto/services/credito_parcial.py:26`, `app/ponto/turnos.py:2629`, `app/ponto/motor_calculo_v2.py:1372`, `:1412`, `:1495`, `:2533`, `app/chamados/reconciliador.py:1684`, `:1701`, `:1714`, `CLAUDE.md:118`.

## 11/12 14:54 · sessao 9f987d255390 · - · - · origem=Ronald (tmux)

**Três FAIL de C20 seguem a regressão do crédito parcial.** O consumidor passou a chamar `decidir_eventos` dentro do mesmo `atomic` da reconciliação. O `AttributeError` vindo do PK inteiro desfaz as retratações e impede a publicação dos contadores. Na base, o crédito aceitava PK e a ponta pequena rodava em outro `atomic`, depois da reconciliação. A fixture cria jornada 12×36 com entrada e saída e herda limite de HE de 15 minutos. Os três traces da ponta pequena se alinham à sequência da classe, mas a associação de cada PK a um teste não aparece no log paralelo. `app/chamados/reconciliador.py:1684-1706` · `fe593083e:app/chamados/reconciliador.py:1634-1653` · `app/ponto/motor_calculo_v2.py:1372` · `app/ponto/services/credito_parcial.py:26` · `fe593083e:app/ponto/services/credito_parcial.py:23-31` · `app/chamados/tests/test_c20_juiz3_outbox.py:40,48-64,250-263` · `app/colaboradores/models.py:82-84` · `x_recorte_c57.log:569-613,689-733,735-779`.

| FAIL | Teste | Log | [nao verificado]
|---|---|---|
| `test_MORDE_consumir_2x_e_1_retratacao` | `app/chamados/tests/test_c20_juiz3_outbox.py:304` | `x_recorte_c57.log:1959,1979` |
| `test_RED_turno_fechado_pelo_recompute_o_consumidor_retrata_o_pai_e_o_furo_espera_a_celula` | `app/chamados/tests/test_c20_juiz3_outbox.py:280` | `x_recorte_c57.log:2003,2024` |
| `test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo` | `app/chamados/tests/test_c20_juiz3_outbox.py:297` | `x_recorte_c57.log:2027,2048` |

**`test_MORDE_falha_na_premissa_deixa_o_evento_do_colab_pendente` é regressão de diagnóstico.** O teste permaneceu igual. A base anotava `premissa ch=<pk> <classe>: <mensagem>` no coletor. O c57 envolve o lote em `etapa_da_celula` e relança a exceção original antes da anotação. O consumidor registra apenas `RuntimeError: juiz da premissa`. O log comprova que o evento ficou pendente com uma tentativa. Restaurar o contexto no tratamento já existente e manter o relançamento. O RED deve verificar o identificador do chamado, erro original, rollback de pai e filho e baixa dos dois eventos após retry. **Frase final:** “A falha identifica o chamado, preserva os dois eventos e o retry conclui a etapa.” `fe593083e:app/chamados/reconciliador.py:1950-1953` · `app/chamados/reconciliador.py:1693,1704-1714,2017-2022` · `app/chamados/tests/test_c20_juiz3_outbox.py:313-333` · `app/ponto/tests/test_folha_online_defasagem.py:529-585` · `x_recorte_c57.log:646-665,1982-2000`.

**`test_15_atomicidade_chamado_followup` tem injeção herdada invalidada pelo diff.** A base escrevia pelo gerente que o teste substitui. O c57 escreve pelo `QuerySet` produzido por `.using(using)`, inclusive em `default`. O receiver conserva o `atomic` abrangendo transição e nota. A asserção para no status antes da consulta que contaria as notas. Corrigir a injeção em `FollowupChamado.save` nos testes 11 e 15 e provar que atingiu a nota Defesa 1. Tirar o `atomic` no mutante deve deixar o pai resolvido e fazer o teste 15 reprovar. Preservar o selo positivo de autoria no alias. **Frase final:** “Status do pai e nota da Defesa 1 são gravados juntos, e a falha da nota reverte o status.” `fe593083e:app/chamados/services/nota.py:102-107` · `app/chamados/services/nota.py:88-90,105-112` · `app/chamados/signals.py:47-55` · `app/chamados/tests/test_signals.py:203-223,277-301` · `app/ponto/tests/test_folha_online_defasagem.py:339-361` · `x_recorte_c57.log:550-551,1929-1956`.

Para os três REDs do crédito, manter ponta pequena habilitada e chamar o consumidor real. Conferir uma retratação do pai, manutenção do furo até a lavra permitir o fecho e idempotência. O motor exige aval explícito para edição. **Frase final:** “O cálculo carrega o crédito parcial no alias do ato e a fila confirma uma única retratação.” `app/chamados/tests/test_c20_juiz3_outbox.py:270-311` · `CLAUDE.md:118-119,170-173`.

## 11/12 14:54 · sessao 31208949ffe4 · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat, corrigir as referencias da C5 e reconferir antes de abrir construtor | onde: bin/disjuntor.py:541

**O método, o universo e o aceite de C2 a C5 conferem com o aval literal. O vermelho é de ancoragem.** Os quatro pontos da conferência anterior estão resolvidos no texto. A candidata ainda deve demonstrar a implementação e as provas de aceite. `x_aval.txt:1`, `x_contrato_c5.md:63–75`, `x_confere_v9_r.md:3`, `CLAUDE.md:29–32,193–207`

### 1. Âncoras contra a cópia

- **aval nao confere: a C5.3 rotula `bin/disjuntor.py:541–569` como «primitiva».** Esse intervalo contém o sentinela de parcial, as regex e a máquina de `agentes_sem_entrega`. A primitiva desse caminho e seu adaptador estão em `:493–511`. O próprio censo já cita o chamador em `:527–546`. `x_contrato_c5.md:69`, `bin/disjuntor.py:493–511,527–569`
- **aval nao confere: as referências internas de C5.3 e C5.4 ainda rotulam C2 e Contrato C como C4.** Contando do `RESUMO` do anexo, `:43` é a inclusão do wrapper na **C2**, referência que sustenta o ponto citado. `:22–29` contém os itens do **Contrato C** e o parágrafo sobre o RELATO. A C4 está em `:57–60`. Corrigir os rótulos e usar `:60` onde a remissão for à regra de censo da C4. `x_contrato_c5.md:20–29,33–44,57–60,71,73`
- **Aval literal, C2 e C4.1.** Os três endereços históricos do aval têm correspondência na cópia. B3 incremental está em `:967–997,1051–1055`, `_b3_codigo()` em `:920–922` delega a `_codigo()` em `:479–490` e `_cache_do_dia` está em `:4457–4475`. Conferem também a porta do laudo, o ESTADO, o CLI do piso e o filtro de ID real. `x_aval.txt:1`, `bin/disjuntor.py:463,479–490,920–922,967–997,1051–1055,2745–2761,2798–2815,3936,4306,4457–4475,4551–4573,4750–4769`, `bin/gerar_estado.py:295–299`, `bin/orcamento_contexto.py:398–418,504–513`, `bin/hook_stop_fila1.py:1531–1536`
- **C5.1 e C5.2.** A C5.1 coincide com a main fornecida. `_b3_codigo()` abre o próprio `disjuntor.py` em `rb`, calcula SHA-256 de todos os bytes e usa os primeiros 16 dígitos hexadecimais. A cópia concatena os bytes de dois arquivos. As âncoras corrigidas localizam essa implementação, a guarda e a forma do resumo, o redutor do piso, a comparação na retomada, a gravação e o recibo do wrapper. Conferem as referências às regras de origem, escopo, decisão técnica e prova. `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:479–490,818–833,920–922,930–949,972–973,1036–1039,1089–1095`, `bin/orcamento_contexto.py:260–340`, `bin/codex_pergunta.sh:1170–1181`, `app/docs/LEIS.md:59–62`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`, `CLAUDE.md:22–32`
- **C5.3, caminhos Claude.** Conferem B3 integral e incremental, laudo, B1, agentes, fala e modelo, cache, placar de agentes, contexto, início, piso e relato. `bin/disjuntor.py:527–546,641–652,808–820,1051–1055,1496–1506,2745–2761,2811–2815,2891–2904,4042–4047,4159–4163,4306,4321–4325,4457–4475,4750–4769`, `bin/orcamento_contexto.py:114–174,265–340,377–386,398–418,426–441`, `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720`, `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76,99`
- **C5.3, caminhos Codex e wrapper.** Conferem as leituras semanais, o caminho indireto pelo ESTADO, as duas entradas de `codex_estado.sh`, o descritor dos eventos, as buscas de `thread_id` e de erro e os exemplos de registros operacionais e metadados. `bin/codex_limite_estado.py:21–22,27–55,99–124,127–169,185–213`, `bin/gerar_estado.py:295–299`, `bin/disjuntor.py:4551–4559`, `bin/codex_estado.sh:15,24–27,54–55,69–76`, `bin/gerar_codex_estado.py:77–104,162–171`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`, `bin/alarme_sessao_ociosa.py:49–64`, `bin/retencao_disco.py:343–355`
- **C5.4, âncoras da cópia.** Conferem os laços, o desvio do cache, a interpretação B3, a entrada de modelo, o PreToolUse, o `/clear`, o piso e as leis de prova e cura restritiva. `bin/disjuntor.py:496–511,864–927,1007–1033,4153–4172,4304–4325,4457–4475`, `bin/hook_stop_fila1.py:1275–1285,1419–1427`, `app/docs/LEIS.md:97,108`, `CLAUDE.md:11–32`

O vínculo Git da cópia com o hash informado e as linhas `16–19` de `x_confere_v8_r.md` ficam **[nao verificado]**. A comparação com a main usa o trecho fornecido. `x_main_b3_codigo.txt:829–833`, `x_confere_v9_r.md:3`

### 2. Escopo literal e quatro divergentes

1. **Objeto do SHA resolvido.** C5.1 fixa o arquivo único da main como entrada, exige a mesma identidade na gravação e retomada e manda reiniciar no byte zero quando o valor faltar ou divergir. `x_aval.txt:1`, `x_contrato_c5.md:63`, `x_main_b3_codigo.txt:829–833`
2. **Prova de identidade resolvida.** C5.2 amplia o grep a Python e shell em `bin/` fora dos testes, segue aliases e delegações e exige o caminho de gravação e retomada por consumidor. O aceite inclui comparar o valor ao SHA dos bytes e provar o descarte do resumo anterior. `x_contrato_c5.md:65`, `bin/disjuntor.py:972–973,1036–1039,1089–1095`
3. **Universo resolvido.** C5.3 inclui sessões Claude, sessões Codex e eventos `codex exec --json` do wrapper, inclusive leitores indiretos e chamadores que escapam ao grep. As consultas só a metadados e os registros operacionais sem conteúdo de sessão ficam identificados no censo. Esse alcance aplica o «por onde passam todos» do aval. `x_aval.txt:1`, `x_contrato_c5.md:67–71`, `app/docs/BACKLOG.md:2898`, `app/docs/PROMPTS.md:3663`, `bin/codex_limite_estado.py:99–124,185–213`, `bin/codex_pergunta.sh:1085–1088,1142–1150`
4. **Prova por chamador resolvida.** C5.4 exige a cadeia real até a mesma porta e primitiva, com teto de linha, orçamento total da chamada inclusive para vários arquivos e limite de memória retida. A anotação sozinha é insuficiente. A prova do prefixo inteiro, o reinício, o ganho no append e a decisão pendente quando faltar leitura preservam a retomada e o mesmo juiz. `x_aval.txt:1`, `x_contrato_c5.md:73`, `app/docs/PROMPTS.md:3604`, `CLAUDE.md:11–32`

**Trabalho devido do construtor.** Os laços de leitura da cópia estão em `:496–511` e `:1007–1033`. `:895–912` contém decodificação e guarda. `_cache_do_dia` está em `:4457–4475` e `:4314` é a saída antecipada do PreToolUse. As varreduras de sessões em `codex_limite_estado.py` seguem sem teto de leitura. A implementação candidata, a prova no Opus final, a morte do mutante `b`, a prova da regex e do B1 parcial, a ordem executada e a contenção carregada em produção ficam **[nao verificado]**. O RELATO atribui o `python3 -` ao Bash da sessão via `agentes_sem_entrega`. O contrato mantém os quatro achados na mesma volta, a prioridade da próxima vaga Opus sobre PAREI-ESTACIONA e `prlimit` e cerca até o pouso. `x_aval.txt:1`, `x_contrato_c5.md:44,55`, `bin/disjuntor.py:496–511,895–912,1007–1033,4313–4315,4457–4475`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `app/docs/RELATO.md:1236`

### 3. Quesitos 3–6

- **Q3 confere.** `juiz unico` consta de `B3_LEIS`. O B3 guarda o merge de mão única da obra e a fila pendente gera aviso no Stop. O registro e o efeito da liberação desta obra ficam **[nao verificado]**. `x_aval.txt:1`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638`
- **Q4 confere.** O contrato exige os seis campos da LEI-AKITA, zero juiz novo e o padrão existente `single source of truth / um juiz por pergunta`. A realização no diff e o recibo do commit ficam **[nao verificado]**. `x_contrato_c5.md:12,27,45`, `CLAUDE.md:58–66`, `app/docs/LEIS.md:59–60,144`, `app/docs/PLANO-PADROES.md:49,53–62`
- **Q5 confere, 39 selos.** A busca por nome de arquivo ou módulo nos `bin/tests/test_*.sh`, com as fronteiras do JUIZ-FECHADA, deu 37 para os seis nomes e acrescentou `test_acorda.sh` e `test_codex_sonda.sh` pelo wrapper. Recalcular pelo diff da candidata. Bateria host e suíte inteira verde precedem o Opus final. Resultados **[nao verificado]**. `x_contrato_c5.md:46,54`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** Opus constrói em `wt-*` o diff inteiro que toca a pétrea, incluindo os módulos comuns do mesmo diff. Opus final completo carimba. `x_contrato_c5.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

A correção é de referência sob as leis existentes, L-004, L-081 e L-117. Antes de abrir construtor, vale a reconferência verde com prova da chamada real pelo wrapper e recibo do escritor existente, ou dispensa literal do Ronald. Registro do disparo, chamada e recibo **[nao verificado]**. `app/docs/LEIS.md:62,108,138`, `CLAUDE.md:193–213`, `bin/disjuntor.py:3598–3609,3683–3689,3884–3896`

## 11/12 14:51 · sessao ce942273747d · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: Code confere e registra CONTINUAR, depois abre c10 para completar a contagem anterior ao lote | onde: app/chamados/services/validacao.py:849

**DECIDIDO PELA LEI L-001 e LEI-AKITA 6: CONTINUAR | contestavel.** O laço disparou porque os dois laudos apontam `validacao.py` e a contagem ficou em `1 → 1`. A c9 ligou `data_hora` à contagem do lote. O bloqueio restante está na mesma passagem do resultado para o lote e é **ESTRUTURA** pela L-099. Ele fica com D2 da própria SAIDA. O Code confere a decisão e registra uma linha no RELATO antes de abrir c10. (`x_verif_c8_r.md:1` · `x_verif_c9_r.md:1` · `CLAUDE.md:24` · `CLAUDE.md:192–200` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:122` · `app/docs/BACKLOG.md:2581`)

### Delta exato da c10

- **Na validação**, em `validacao.py:848–850`, passar `materializadas_antes_do_lote=int(materializou)` logo após a chamada avulsa a `_materializar_uma`, tanto para `hora` quanto para `data_hora`. Manter `excluir_pergunta_id` para `data_hora` como na c9. Para `hora`, a fila já retira a pergunta materializada e preserva a seleção atual quando a tentativa falha. No ramo em que `_validar_o_par` devolve a irmã, passar `2` pela mesma chave. A irmã é da mesma disputa e só é devolvida após a confirmação das duas materializações no savepoint. A sentinela de recusa por competência segue com zero e sem tentativa avulsa. Preservar a devolução sob trava, o veto K6 e a saída própria de `somente_pergunta`. (`app/chamados/services/validacao.py:685–711` · `app/chamados/services/validacao.py:841–871` · `app/chamados/services/materializacao.py:140–153` · `app/chamados/services/materializacao.py:2388–2401` · `app/docs/CORTES.md:572` · `app/docs/CORTES.md:582`)
- **No lote**, em `materializacao.py:2447–2449` e `:2477`, substituir o booleano `ancora_materializada` pelo inteiro `materializadas_antes_do_lote=0`. Inicializar `n_mat` com esse valor, conservar os incrementos do lote e entregar o mesmo total no retorno e à cauda. É cura na origem porque aproveita o desfecho da escrita onde ele já foi observado, antes de a fila excluir as perguntas materializadas. O lote agrega, a cauda usa o total e `DisputaSupervisao.fechar` segue como escritor da resolução. Isso resolve o encaixe pela PARADA 5 e pela LEI-AKITA 7, com os juízes existentes. (`app/chamados/services/materializacao.py:2123–2126` · `app/chamados/services/materializacao.py:2506–2528` · `app/chamados/services/materializacao.py:2318–2323` · `app/chamados/models.py:2323–2334` · `app/docs/LEIS.md:59–60` · `app/docs/LEIS.md:65` · `.claude/skills/paradas-e-avais/SKILL.md:40–46`)

### Selos para aceitar a c10

| Caso | O que o selo deve exigir |
|---|---|
| `hora` direta sem par | RED na c9 com total `0`. Pela porta real, exigir `validada`, uma tentativa, uma única batida vinculada à pergunta e resolução gravada com total **1**. Cobrir também o par confirmado da mesma disputa, com total **2** quando a cauda fechar. (`app/chamados/services/validacao.py:841–871` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:599–605` · `app/chamados/tests/test_bug_par_projetado.py:137–152`) |
| Âncora recusada sem lastro | Exigir **0** no retorno do lote ou na entrada da cauda, mesmo se a disputa ficar aberta. Conferir `nao_gravou`, devolução, resposta preservada e espelho igual. Mata `ancora_materializada=True` sempre, ou o equivalente na c10 que força a contribuição inicial a `1`. (`app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:494–528` · `app/chamados/tests/test_a27_recusa_com_dono.py:191–238`) |
| Âncora bem-sucedida mais uma pergunta do lote | Exigir uma materialização por PK, total **2** no retorno do lote e **2** na resolução gravada pela cauda. Mata a troca de `n_mat += 1` por `n_mat = 1`. (`app/chamados/services/materializacao.py:2514–2528` · `app/chamados/tests/test_a27_recusa_com_dono.py:240–258` · `app/docs/LEIS.md:97`) |

Na sonda em memória, com plantio e sucesso do par simulados, a c9 entregou **0** à cauda nos dois caminhos de `hora`. O delta proposto entregou **1** no avulso e **2** no par. Nos dois selos de fronteira, a âncora recusada passou de **0** a **1** com o mutante, e âncora mais lote caiu de **2** a **1** com o outro. Execução Django desses selos, suíte inteira e identidade Git integral da cópia [nao verificado]. (`app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:530–605` · `app/chamados/tests/e4_catracas.py:4–9` · `CLAUDE.md:153–161`)

A decisão anterior segue delimitando a fatia do carimbo D2. O fechamento da obra completa segue com D1, leitores D2, D3 e vigia esperado em **0**. Para D3, vale a dependência do juiz de pagamento e o destino do corte para o DP. Aceite em produção de `#51467` e `#56641` e valor atual do vigia [nao verificado]. **Perguntas de lei: 0.** (`x_decisao_0957_r.md:5` · `app/docs/BACKLOG.md:2504` · `app/docs/BACKLOG.md:2581` · `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `app/docs/LEIS.md:138`)

## 11/12 14:51 · sessao 38a3812a898d · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: rodar o recorte com Django e ORM de teste | onde: app/ponto/tests/test_oraculo_r1_c39.py:13

O diff da c49 contém apenas [test_oraculo_r1_c36.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_c36.py:17). A c36 usa o mesmo resolvedor estático da c48. Agora confere a inicialização transitiva a partir da entrada, a origem da publicação opaca e o ponto de delegação assíncrona. O controle com callback neutro exige inventário vazio. A asserção da fronteira `NAO VARRE` continua ativa. `juizes novos=0`. `app/ponto/tests/test_oraculo_r1_c37.py:23` · `app/ponto/tests/test_oraculo_r1_c36.py:17` · `app/ponto/tests/test_oraculo_r1_c36.py:26` · `app/ponto/tests/test_oraculo_r1_c36.py:44` · `app/ponto/tests/test_oraculo_r1_c36.py:57`

Retirei o caso que esperava duas contagens pela execução repetida de uma única expressão. A unidade do censo estático é a expressão no fonte. A c38 exige multiplicidade 2 quando duas expressões compartilham a mesma linha. Na base `b4ba79e3ea600f65e17741a02d7d4943c035e475`, reproduzi os três REDs da c36, todos com `AssertionError not raised`. `app/ponto/tests/test_oraculo_r1_c36.py:26`, `:37` e `:53` na base · `app/ponto/tests/test_oraculo_r1_c33.py:305` · `app/ponto/tests/test_oraculo_r1_c38.py:173`

## Execução local

- **30 testes passaram** em `python3 -B -m unittest` com Python 3.12.3 e `PYTHONDONTWRITEBYTECODE=1`. O recorte incluiu o inventário da cópia, os selos estáticos c34–c38 e os quatro testes de independência. O inventário conferiu 11 chamadas do piso em sete sítios e três chamadores da composição. `app/ponto/tests/test_oraculo_r1_c33.py:24` · `app/ponto/tests/test_oraculo_r1_c33.py:486` · `app/ponto/tests/test_oraculo_r1_c34.py:15` · `app/ponto/tests/test_oraculo_r1_c35.py:8` · `app/ponto/tests/test_oraculo_r1_c36.py:16` · `app/ponto/tests/test_oraculo_r1_c37.py:46` · `app/ponto/tests/test_oraculo_r1_c38.py:77` · `app/ponto/tests/test_oraculo_r1_independencia.py:180`
- **18 testes adicionais passaram em sondas em memória**, com dublês das interfaces de Django. Foram a ocupação posicional da c33, o CSV da c34, os 14 da bateria e os dois testes de `argv`. A execução direta esbarrou em `django.utils` e `django.db`. `app/ponto/tests/test_oraculo_r1_c33.py:466` · `app/ponto/tests/test_oraculo_r1_c34.py:43` · `app/ponto/tests/test_oraculo_r1_bateria.py:41` · `app/ponto/turnos.py:39` · `app/core/tests/test_ambiente_do_run.py:62`
- **Pendem os 10 testes da c39 e o recibo de ambiente com PostgreSQL.** O carregamento direto de ambos os módulos parou com `ModuleNotFoundError: No module named 'django.db'`. A contagem efetiva, os skips e o resultado do recorte com Django e ORM ficam [nao verificado]. `app/ponto/tests/test_oraculo_r1_c39.py:13` · `app/core/tests/test_ambiente_do_run.py:26` · `app/core/tests/test_ambiente_do_run.py:44`

## RED-CERTO da c36

Cada alteração abaixo foi aplicada isoladamente em memória. Os caminhos `segundo.py`, `primeiro.py` e `leitor.py` são nomes das fontes da fixture. `app/ponto/tests/test_oraculo_r1_c36.py:17`

```text
T1 — Ignorar os imports simples em importar, iterando sobre () em vez de no.names.
app/ponto/tests/test_oraculo_r1_c33.py:177 · app/ponto/tests/test_oraculo_r1_c36.py:24
Inventário em segundo.py:2 <module>, esperado 1, observado 0.

T2 — Passar todos os módulos da fixture a contar em _censo_fontes.
app/ponto/tests/test_oraculo_r1_c33.py:426 · app/ponto/tests/test_oraculo_r1_c36.py:24
Inventário em fora_da_entrada.py:2 <module>, esperado 0, observado 1.

P1 — Diagnosticar a publicação opaca no consumidor, usando self.origem(escopo, no).
app/ponto/tests/test_oraculo_r1_c33.py:308 · app/ponto/tests/test_oraculo_r1_c36.py:27
assertRaisesRegex esperava "publicação opaca: segundo.py:2",
observou "publicação opaca: primeiro.py:2".

O1 — Suprimir a rejeição do alvo opaco em chamar.
app/ponto/tests/test_oraculo_r1_c33.py:308 · app/ponto/tests/test_oraculo_r1_c36.py:27
assertRaisesRegex esperava "publicação opaca: segundo.py:2",
observou "AssertionError not raised".

COMP — Excluir _REGUA do reconhecimento de _Autoridade em bloco.
app/ponto/tests/test_oraculo_r1_c33.py:353 · app/ponto/tests/test_oraculo_r1_c36.py:35
Inventário em core/regua_cct.py:2 <module>, esperado 1, observado 0.

A1 — Retirar asyncio.to_thread de _DELEGADORES.
D1 — Substituir a condição de opacidade em contar por False.
app/ponto/tests/test_oraculo_r1_c33.py:41 e :421 · app/ponto/tests/test_oraculo_r1_c36.py:51
Cada mutante deu "AssertionError not raised" onde assertRaisesRegex
esperava "delegação assíncrona opaca: leitor.py:6".

A2 — Usar callback.origem no diagnóstico em contar.
app/ponto/tests/test_oraculo_r1_c33.py:422 · app/ponto/tests/test_oraculo_r1_c36.py:51
assertRaisesRegex esperava "delegação assíncrona opaca: leitor.py:6",
observou "delegação assíncrona opaca: leitor.py:5".

D2 — Substituir a condição de opacidade em contar por True.
app/ponto/tests/test_oraculo_r1_c33.py:421 · app/ponto/tests/test_oraculo_r1_c36.py:53
Controle neutro esperava inventário vazio, recebeu
"delegação assíncrona opaca: leitor.py:6" antes de conferir o inventário.

DOC — Remover "publicação por execução" da docstring da c33.
app/ponto/tests/test_oraculo_r1_c33.py:3 · app/ponto/tests/test_oraculo_r1_c36.py:58
assertEqual esperava os seis limites, observou a lista sem esse item.
```

## Mutantes do contrato

Reexecutei os mutantes estáticos da c48, um por vez em memória. As referências indicam os testes que registraram os REDs. `app/ponto/tests/test_oraculo_r1_c33.py:453` · `app/ponto/tests/test_oraculo_r1_c38.py:77`

```text
D1 — Desligar a checagem de delegação em contar.
app/ponto/tests/test_oraculo_r1_c38.py:83 e :110
assertRaisesRegex, origem esperada leitor.py:13 nos dois finalizadores
e entrada.py:5 no callback embrulhado → AssertionError not raised nos três.

D2 — Reprovar toda delegação em contar.
app/ponto/tests/test_oraculo_r1_c38.py:102 e :107
Inventário esperado de uma chamada nos dois alvos resolvidos e zero no neutro
→ rejeição em entrada.py:5 nos dois alvos e leitor.py:12 no neutro.

U1 — Mover todos os imports para o início de cada bloco.
app/ponto/tests/test_oraculo_r1_c38.py:160 e :204
Inventário da reimportação posterior, leitor.py:2 no módulo e :3 na função, 1 → 0.
assertRaisesRegex, publicação opaca em ponte.py:3 → AssertionError not raised nos dois.

U2 — Ignorar o import do neutro.
app/ponto/tests/test_oraculo_r1_c38.py:160 e :207
Inventário da reimportação anterior, leitor.py:3 no módulo e :4 na função, 0 → 1.
Controle da ponte anterior, inventário vazio → publicação opaca em ponte.py:3 nos dois.

I1 — Devolver _AUSENTE para índice literal em resolver.
app/ponto/tests/test_oraculo_r1_c38.py:167
Inventário em leitor.py:2, índices 0 e -1, 1 → 0.

I2 — Excluir aliases de módulo dos nomes públicos em estrela.
app/ponto/tests/test_oraculo_r1_c38.py:167
Inventário em leitor.py:2, atributo direto e índices 0 e -1, 1 → 0.

I3 — Transformar a sequência literal importada em _Opaco.
app/ponto/tests/test_oraculo_r1_c38.py:122
Inventário esperado de uma chamada em leitor.py:2 nas quatro formas de __all__
→ publicação opaca em ponte.py:2 em todas.

I4 — Reprovar estrela de módulo externo.
app/ponto/tests/test_oraculo_r1_c38.py:137
Inventário vazio esperado → estrela externa: externo.

I5 — Suprimir a gravação no atributo de módulo em gravar.
app/ponto/tests/test_oraculo_r1_c38.py:181
A chamada capturada em leitor.py:6 permaneceu 1. A de leitor.py:7 foi de 0 → 1.

O1 — Suprimir a rejeição do alvo opaco em chamar.
app/ponto/tests/test_oraculo_r1_c38.py:222 e :230
assertRaisesRegex esperava ponte.py:2 no alias, leitor.py:2 nos dois casos
locais e ponte.py:3 ou :2 nas estrelas → AssertionError not raised nos cinco.

O2 — Aceitar um nome ausente de __all__ em estrela.
app/ponto/tests/test_oraculo_r1_c38.py:240
assertRaisesRegex esperava publicação inválida em ponte.py, nome 'ausente'
→ AssertionError not raised.

C1 — Atribuir 1 ao contador por sítio em chamar em vez de acumular.
app/ponto/tests/test_oraculo_r1_c38.py:178
Duas expressões em leitor.py:2, 2 → 1.

Alias extra — Importar piso_intervalo_art71 como _piso_capturado e chamá-lo
na linha 395 de core/regua_cct.py, somente na fonte em memória.
app/ponto/tests/test_oraculo_r1_c33.py:488
Inventário em core/regua_cct.py:395, regua_para, 0 → 1.
```

Os resultados abaixo são os relatados pela sonda em memória da c48 e correspondem às asserções da c39. Na c49, original e mutantes da c39 pelo ORM ficam [nao verificado]. `x_c48_r.md` fornecido · `app/ponto/tests/test_oraculo_r1_c39.py:51` · `app/ponto/tests/test_oraculo_r1_c39.py:231`

```text
M1 — Usar bruto no devido, switches 0 e 1. app/ponto/tests/test_oraculo_r1_c39.py:276
Jornada entregue à autoridade de piso devido, [300] → [480].

M2 — Usar previsto zero diretamente no devido, switches 0 e 1.
app/ponto/tests/test_oraculo_r1_c39.py:290
Jornada entregue à autoridade de piso devido, [480] → [0].

M3 — Passar praça None. M4 — Consultar a régua no fechamento. Switch 1.
app/ponto/tests/test_oraculo_r1_c39.py:317 e :325
Cada mutante: par devido/motivo (30, CCT da praça) → (100, CCT da empresa).
Contador {'CCT da praça': 1} → {'CCT da empresa': 1}.

M5 — Substituir a autoridade por tabela via map com apelido, switches 0 e 1.
app/ponto/tests/test_oraculo_r1_c39.py:460
Com retorno 35 ou 45, devido 35 ou 45 → 30. Motivo vazio no switch 0
ou legal (empresa sem regime declarado: Empresa E6) no switch 1
→ duracao declarada. Contador {} ou {motivo legal: 1}
→ {'duracao declarada': 1}. O controle 20 → 30 consta em :440.

M6 — Retirar ativo=True. Switch 1. app/ponto/tests/test_oraculo_r1_c39.py:371
Aplicação selecionada, empresa → praça. Em :372, par devido/motivo
(100, CCT da empresa) → (30, CCT da praça), com a mesma troca no contador.

M7 — Suprimir previsto = int(bruto_min) no aplicado, switches 0 e 1. [nao verificado]
app/ponto/tests/test_oraculo_r1_c39.py:297
Piso aplicado no CSV, {'60'} → {'0'}. Devido permaneceu 60. [nao verificado]

Vínculo — Consultar o vínculo no fechamento. Switch 1.
app/ponto/tests/test_oraculo_r1_c39.py:340 e :342
Praça consultada, praça do dia → praça do fechamento. Par e contador como M3.

Vigência — Retirar o limite inicial da convenção. Switch 1.
app/ponto/tests/test_oraculo_r1_c39.py:357
Par devido/motivo e contador como M6.

Bordas — Consultar 240 aos 241 e 361 aos 360 só no aplicado, isoladamente, [nao verificado]
nos dois switches. app/ponto/tests/test_oraculo_r1_c39.py:393
Piso aplicado no CSV, {'15'} → {'0'} aos 241 e {'15'} → {'60'} aos 360. [nao verificado]
Devido permaneceu 15.

Independência — Entregar ao comparador o valor do espelho no lugar do R1.
app/ponto/tests/test_oraculo_r1_c39.py:413
R1 e espelho entregues ao comparador, [(460, 123)] → [(123, 123)].
```

## Recorte para o Code

A lista contém 59 métodos nominais. O comando é o recorte da cópia para a pista. `bin/suite.sh:26` · `app/ponto/tests/test_oraculo_r1_c36.py:16` · `app/core/tests/test_ambiente_do_run.py:43`

```bash
bin/suite.sh --dir /home/ronald/wt-codex-oraculo-e6-43-defeitos-174316 --only "ponto.tests.test_oraculo_r1_c33 ponto.tests.test_oraculo_r1_c34 ponto.tests.test_oraculo_r1_c35 ponto.tests.test_oraculo_r1_c36 ponto.tests.test_oraculo_r1_c37 ponto.tests.test_oraculo_r1_c38 ponto.tests.test_oraculo_r1_c39 ponto.tests.test_oraculo_r1_bateria ponto.tests.test_oraculo_r1_independencia core.tests.test_ambiente_do_run" -- --verbosity 2
```

A partir de `app/`, o comando local para a c36 é `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest -v ponto.tests.test_oraculo_r1_c36`. Para selecionar uma asserção do RED, use o ID completo do método abaixo com a substituição indicada para o mutante. `app/ponto/tests/test_oraculo_r1_c36.py:16`

```text
app/ponto/tests/test_oraculo_r1_c33.py:465 — RegraC33Test
  test_ocupacao_posicional_preserva_o_menor_custo_e_abstem_no_empate
  test_piso_legal_e_precedencia_passam_pela_regua_comum

app/ponto/tests/test_oraculo_r1_c34.py:15 — SeloDoPisoC34Test
  test_selo_rejeita_precedencia_por_apelido_atribuido
app/ponto/tests/test_oraculo_r1_c34.py:31 — SerieDoE6C34Test
  test_csv_publica_560_com_carimbo_distinto_do_historico

app/ponto/tests/test_oraculo_r1_c35.py:8 — SeloDoPisoC35Test
  test_rejeita_apelido_atribuido_na_dependencia_transitiva
  test_rejeita_leitura_adicional_nos_leitores_exercitados

app/ponto/tests/test_oraculo_r1_c36.py:16 — SeloDoPisoC36Test
  test_resolve_inicializacao_transitiva_a_partir_da_entrada
  test_incompletude_na_inicializacao_sobe_com_a_origem
  test_resolve_a_autoridade_e_a_composicao_na_propria_inicializacao
  test_delegacao_opaca_so_reprova_com_vinculo_ao_piso
  test_docstring_declara_o_que_o_selo_nao_varre

app/ponto/tests/test_oraculo_r1_c37.py:46 — SeloDoPisoC37Test
  test_descobre_e_conta_chamadas_por_import_estrela
  test_import_estrela_respeita_ocultacao

app/ponto/tests/test_oraculo_r1_c38.py:77 — SeloDoPisoC38Test
  test_delegacao_opaca_na_finalizacao_aponta_o_inicio_da_thread
  test_fugas_do_censo_estatico_apontam_o_consumidor
  test_delegacao_com_alvo_resolvido_conta_o_sitio_sem_executar
  test_delegacao_opaca_sem_vinculo_com_o_piso_fica_fora_do_censo
  test_callback_opaco_de_leitor_aponta_a_delegacao
  test_estrela_com_all_literal_importado
  test_estrela_externa_e_ciclo_sem_vinculo_preservam_o_neutro
  test_reimportacao_anterior_ou_posterior_no_modulo_e_na_funcao
  test_apelido_de_modulo_reexportado_e_tupla_indexada
  test_conta_duas_expressoes_na_mesma_linha
  test_from_captura_o_nome_e_atributo_le_o_vinculo_atual
  test_reimportacao_anterior_ou_posterior_a_publicacao_opaca
  test_publicacao_opaca_consumida_aponta_a_origem
  test_estrela_consumida_com_publicacao_opaca_aponta_a_origem
  test_estrela_com_publicacao_invalida_identifica_o_modulo

app/ponto/tests/test_oraculo_r1_c39.py:80 — PisoNoE6Test
  test_leitor_devolve_300_e_a_autoridade_recebe_previsto_em_vez_de_bruto_480
  test_celula_sem_geradora_nem_vinculo_publica_piso_devido_e_aplicado_sobre_bruto_480
  test_praca_vigente_so_no_dia_trabalhado_vence_empresa
  test_vinculo_do_dia_trabalhado_fornece_praca_quando_o_posto_muda_no_fechamento
  test_praca_com_vigencia_futura_cede_para_convencao_da_empresa_no_dia
  test_convencao_inativa_da_praca_cede_para_convencao_ativa_da_empresa
  test_quatro_bordas_do_art71_nos_dois_estados_do_switch
  test_r1_entregue_ao_comparador_e_publicado_no_csv_depende_do_cadastro
  test_precedencia_dos_valores_e_empate_de_aplicacoes_cct
  test_retorno_da_autoridade_muda_piso_devido_e_pode_mudar_o_vencedor

app/ponto/tests/test_oraculo_r1_bateria.py:41 — BateriaR1
  test_madrugada_na_borda_da_competencia
  test_madrugada_sem_entrada_e_com_volta
  test_pareamento_l115_posicao_e_controle_bug144
  test_vao_c9_e_duas_pontas_do_cadastro
  test_pausa_fixa_individual_e_recortada
  test_pausa_por_duracao_e_fixo_sem_janela
  test_abstem_no_residuo_sem_bordas
  test_pausa_livre_no_noturno_da_faixa_sem_numero_pontual
  test_comparador_expoe_mudanca_e_pago_sozinho_fica_sem_numero
  test_intermitente_sem_marcos_preserva_os_instantes_sem_atribuir_a_vespera
  test_pausa_mista_col114_do_cru
  test_l073_espera_o_instante_final_do_plantao
  test_celula_congelada_com_geradora_fora_da_vigencia
  test_projecao_crua_retratacao_e_fuso_no_corte

app/ponto/tests/test_oraculo_r1_independencia.py:180 — SeloR1
  test_fronteira_do_valor_e_dos_dados
  test_a_porta_do_piso_protege_a_mesma_leitura_e_a_mesma_instancia
  test_a_leitura_do_piso_exige_o_dia_e_o_bruto_da_consulta
  test_a_leitura_do_piso_proibe_a_substituicao

app/core/tests/test_ambiente_do_run.py:43 — AmbienteDoRunTest
  test_imprime_o_ambiente_do_run
  test_argv_do_test_e_o_que_vem_depois_de_test
  test_argv_que_nao_cabe_numa_palavra_nao_se_representa
```

## Mensagem de commit para `r.md` [nao verificado]

O laudo está nesta resposta, conforme o censo fechado de escrita do brief e o formato da c48. `app/ponto/tests/test_oraculo_r1_c36.py:17`

```text
Alinhar os selos da c36 ao censo estático do piso

OBRA: ORACULO-E6-43-DEFEITOS

quem-mais-le: app/ponto/tests/test_oraculo_r1_c34.py:22, app/ponto/tests/test_oraculo_r1_c35.py:12, app/ponto/tests/test_oraculo_r1_c37.py:28 e app/ponto/tests/test_oraculo_r1_c38.py:86 usam o mesmo censo por ponto de uso.

LEI-AKITA: origem=app/ponto/tests/test_oraculo_r1_c33.py:415, testemunha=app/ponto/tests/test_oraculo_r1_c36.py:17, RED=app/ponto/tests/test_oraculo_r1_c36.py:27 e app/ponto/tests/test_oraculo_r1_c36.py:51, quem-mais-le=app/ponto/tests/test_oraculo_r1_c37.py:28, juizes novos=0, padrao=fitness function
```

## 11/12 14:50 · sessao 2539ab7bc7c1 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 1 | proximo: decidir o tratamento da vespera de folga no RED7 do 12x36 | onde: app/ponto/turnos.py:1266

O RED7 usa o **12x36**. O juiz atribui o par de **295 min** da madrugada a 04/11 pelos marcos do template. Como o cálculo começa em 05/11, o motor exclui esse par antes de calcular o período. A sonda em memória reproduziu esse caminho. [Fixture](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_ramo2b_turno_que_cruza.py:118) · [Juiz](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/turnos.py:1266) · [Recorte do motor](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/motor_calculo_v2.py:2789)

Pelo dia julgado, a conta de 05/11 é **(720 + 26) / 60 = 12,4333 h**, com os 26 minutos após o marco já incluídos e HE automática zero. O gabarito de **17,35 h** soma também o par atribuído a 04/11. [L-097(b)](/home/ronald/wt-codex-par-pelo-turno-075322/app/docs/LEIS.md:115) · [Lavratura](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/services/dia_pago.py:207) · [Asserção](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_ramo2b_turno_que_cruza.py:306)

Parei no achado fora do escopo Partido e entreguei o relato com a mensagem de commit proposta. Os três labels pararam antes da descoberta por falta de `django.core`. Selo, RED numérico do item 3 e mutante seguem pendentes. [r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1) · [Entrada do Django](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11) [nao verificado]

## 11/12 14:50 · sessao d91507b8c119 · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat, corrigir as ancoras da C5 e reconferir antes de abrir construtor | onde: bin/disjuntor.py:829

**Os quatro divergentes do v8 estão resolvidos no texto.** O vermelho desta reconferência é de ancoragem. A C5 cita na cópia o endereço da função da main e aponta trechos alheios a alguns leitores do censo. O vínculo Git da cópia com `bcb93dbcdabbf9c44ffe395d3705e63faf3e5166` fica [nao verificado]. `x_confere_v8_r.md:16–19`, `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:829–833,920–922,4395–4405,4551–4559`

### Q1 — Âncoras contra a cópia

| Trecho | Conferência |
|---|---|
| **Aval literal, C2 e C4.1** | A retomada B3 está em `bin/disjuntor.py:967–997,1051–1055`. A antiga `:463` está vazia. A identidade da cópia está em `bin/disjuntor.py:920–922`, delegando a `:479–490`. A antiga `:3936` trata de abertura de Agent e `_cache_do_dia` está em `bin/disjuntor.py:4457–4475`. Conferem a porta do laudo em `bin/disjuntor.py:2745–2761,2798–2815,4306`, o ESTADO em `bin/gerar_estado.py:295–299` e `bin/disjuntor.py:4551–4573,4750–4769`, o CLI do piso em `bin/orcamento_contexto.py:398–418,504–513`, o filtro de ID em `bin/hook_stop_fila1.py:1531–1536` e o RELATO em `bin/relato.sh:57` → `bin/gerar_sessao.py:45–76,99`. `x_aval.txt:1` |
| **C5.1** | **aval nao confere: `bin/disjuntor.py:829–833` é o endereço da main citado como endereço da cópia.** Na cópia, esse trecho contém o comentário da retomada e as constantes de guarda. A função viva está em `bin/disjuntor.py:920–922,479–490`. `bin/disjuntor.py:930–949` cobre a guarda da cabeça e a forma do resumo. `bin/orcamento_contexto.py:260–340` cobre o redutor do piso, com o filtro e a validação em `:341–351`. As referências à lei e à decisão técnica conferem. `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:829–833,930–949`, `app/docs/LEIS.md:59–62`, `.claude/skills/paradas-e-avais/SKILL.md:40–46` |
| **C5.2** | `bin/disjuntor.py:818–833,939–942` documenta a leitura integral, a retomada e a forma do resumo. Para localizar a identidade no caminho real, acrescentar `bin/disjuntor.py:972–973,1036–1039,1089–1095`. Conferem o recibo do wrapper e as referências ao RED e à medição na fonte. `bin/codex_pergunta.sh:1170–1181`, `x_confere_v8_r.md:16–17`, `CLAUDE.md:22–32` |
| **C5.3, Claude Code** | **aval nao confere: o censo cita trechos de RELATO, merge, conferência de aval, PreToolUse e censo operacional como âncoras de leitores Claude.** `bin/disjuntor.py:1343–1353,2592–2608,3889–3893,4394–4416,4595–4614`. Usar `bin/disjuntor.py:808–820,1051–1055,1496–1506` para B3, `:2745–2761,2811–2815,4306` para laudo, `:641–652,4321–4325` para B1, `:527–546` para agentes, `:2891–2904,4042–4047,4159–4163` para fala e modelo, `:4457–4475` para cache e `:4750–4769` para `_agentes_24h`. Conferem a primitiva e os caminhos de contexto, início, piso e relato. `bin/disjuntor.py:493–511,541–569`, `bin/orcamento_contexto.py:114–174,265–340,377–386,398–418,426–441`, `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720`, `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76` |
| **C5.3, Codex e wrapper** | **aval nao confere: `bin/disjuntor.py:4395–4405` aponta a saída e o tratamento de erro do PreToolUse.** O caminho é `bin/gerar_estado.py:295–299` → `bin/disjuntor.py:4551–4559` → `bin/codex_limite_estado.py:165–169,185–213`. Conferem `ler_semanal`, os dois caminhos de publicação, o descritor e as duas buscas de `thread_id` mais a busca de erros. Conferem também as referências a registros operacionais e consultas de metadados. `bin/codex_limite_estado.py:22,27–55,99–124,127–169`, `bin/codex_estado.sh:15,24–27,69–70`, `bin/gerar_codex_estado.py:77–104,162–171`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`, `bin/alarme_sessao_ociosa.py:49–64`, `bin/retencao_disco.py:343–355` |
| **C5.4** | Os trechos locais sustentam a interpretação B3, a entrada de modelo, o PreToolUse, o `/clear`, o piso e as regras de prova. Os laços atuais ficam em `bin/disjuntor.py:496–511,1007–1033`, e o desvio do cache em `:4457–4475`. `bin/disjuntor.py:864–927,4153–4172,4304–4325`, `bin/hook_stop_fila1.py:1275–1285,1419–1427`, `app/docs/LEIS.md:97,108`, `CLAUDE.md:11–32`, `x_confere_v8_r.md:19` |

As referências ao arquivo separado `x_contrato_c4.md:43` e `:22–29` ficam [nao verificado]. A C4 reproduzida no material fornecido permite conferir o conteúdo da correção.

### Q2 — Escopo literal e os quatro divergentes do v8

1. **Objeto do SHA resolvido pela C5.1.** O método coincide com `_b3_codigo()` no anexo da main. Abre o próprio `disjuntor.py` em `rb`, calcula o SHA-256 de todos os bytes e usa os primeiros 16 dígitos hexadecimais. A C5 exige esse valor na gravação e retomada, com reinício no byte zero para valor ausente ou diferente. A concatenação de dois arquivos é a implementação atual a corrigir. `x_aval.txt:1`, `x_main_b3_codigo.txt:829–833`, `x_confere_v8_r.md:16`, `bin/disjuntor.py:479–490,920–922,967–980,1036–1039`
2. **Prova de identidade resolvida pela C5.2.** O grep abrange os Python e shell de `bin/` fora dos testes, segue imports, aliases e delegações, e cruza gravação e retomada com o censo. O aceite exige conferir o SHA do arquivo e demonstrar o descarte do resumo anterior. Guarda, selo da entrada e recibo do wrapper têm usos identificáveis. `x_aval.txt:1`, `x_confere_v8_r.md:17`, `bin/disjuntor.py:909–922,972–973,1036–1039`, `bin/codex_pergunta.sh:1170–1181`
3. **Universo resolvido pela C5.3.** Sessões Claude e Codex fornecem conteúdo de sessão. O JSONL do wrapper recebe `codex exec --json` e é lido para `thread_id` e erros. A C5 cobre as três fontes pela mesma porta e exige seguir os chamadores que escaparem ao grep. A exclusão fica restrita a registros operacionais sem conteúdo de sessão e consultas de metadados. Isso preserva o alcance de «por onde passam todos». `x_aval.txt:1`, `x_confere_v8_r.md:18`, `app/docs/BACKLOG.md:2898`, `app/docs/PROMPTS.md:3663`, `bin/codex_limite_estado.py:99–124,131–169,185–213`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`
4. **Prova de passagem resolvida pela C5.4.** O aceite exige a cadeia chamador → porta única → primitiva, com teto de linha, orçamento total por chamada, inclusive com vários arquivos, e limite de memória retida. A prova do prefixo inteiro, o reinício, o ganho no append e a pendência diante de leitura insuficiente preservam a retomada incremental e os juízes existentes. `x_aval.txt:1`, `x_confere_v8_r.md:19`, `app/docs/PROMPTS.md:3604`, `bin/disjuntor.py:967–997,1007–1066,4457–4475`, `CLAUDE.md:11–32`

**A divergência nova é de referência no texto.** Pelo critério literal da LEI-AKITA 9, o método, o universo e o aceite da C5 ficam dentro do aval. A construção ainda deve unificar os laços, passar `_cache_do_dia` pela porta e limitar as leituras de `codex_limite_estado.py`. Na cópia, `:895–912` trata de decodificação e guarda e `:4314` é um retorno antecipado do PreToolUse. A implementação e a prova da candidata ficam [nao verificado]. `x_aval.txt:1`, `app/docs/LEIS.md:62,108`, `bin/disjuntor.py:496–511,895–912,1007–1033,4313–4315,4457–4475`, `bin/codex_limite_estado.py:99–124,131–162,185–213`

Seguem devidos na mesma volta o mutante `b`, a regex do `nao-sei`, o B1 parcial e a atribuição do `python3 -`. O RELATO atribui a chamada ao Bash da própria sessão, via `agentes_sem_entrega`. Seguem devidas a próxima vaga Opus à frente da PAREI-ESTACIONA e a preservação de `prlimit` e da cerca até o pouso. Provas da candidata, ordem executada e configuração carregada em produção ficam [nao verificado]. `x_aval.txt:1`, `app/docs/RELATO.md:1236`, `app/docs/PROMPTS.md:3663`, `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–340`

### Q3–Q6

- **Q3 confere.** `juiz unico` pertence a `B3_LEIS`. O B3 guarda o merge de mão única da obra, e o Stop trata a fila pendente como aviso. O registro e o efeito da liberação desta obra ficam [nao verificado]. `x_aval.txt:1`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638`
- **Q4 confere.** O contrato exige os seis campos no commit, zero juiz novo e o padrão existente `single source of truth / um juiz por pergunta`. O recibo e sua realização no diff ficam [nao verificado]. `CLAUDE.md:58–66`, `app/docs/LEIS.md:59–60,144`, `app/docs/PLANO-PADROES.md:49`, `app/docs/GLOSSARIO.md:11`
- **Q5 confere, 39 selos.** A busca nos `bin/tests/test_*.sh` pela fronteira de nome de arquivo ou módulo do JUIZ-FECHADA deu 37 para os seis nomes da C2. O wrapper acrescenta exatamente `test_acorda.sh` e `test_codex_sonda.sh`. Recalcular pelo diff da candidata. A bateria host e a suíte inteira verde precedem o Opus final. Resultados [nao verificado]. `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** Opus constrói o diff inteiro que toca a pétrea em `wt-*`, inclusive os módulos comuns do mesmo diff. Opus final completo carimba. `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

A obra volta ao chat para corrigir as âncoras. Quando exigível, a abertura do construtor depende de reconferência verde com prova da chamada real pelo wrapper e recibo do escritor existente, ou dispensa literal do Ronald. O registro do disparo e o recibo ficam [nao verificado]. A correção cabe na lei escrita, sob L-004, L-081 e L-117. `x_aval.txt:1`, `x_preverif_v4_r.md:1`, `CLAUDE.md:193–213`, `bin/disjuntor.py:3598–3609,3683–3689,3884–3896`, `app/docs/LEIS.md:62,108,138`

## 11/12 14:44 · sessao d3c77df5596c · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: vermelho | proximo: registrar a decisão e reconferir C5 pelo wrapper antes de abrir construtor | onde: bin/disjuntor.py:892

**DECIDIDO PELA LEI L-004, L-081 e CLAUDE.md 7b(c): CONTINUAR com a corrigenda C5 | contestavel.** O `onde:` dos dois laudos aponta para `bin/disjuntor.py`, e a contagem das divergências descritas sobe de três no v7 para quatro no v8. O laço exige conferir, aplicar e registrar a decisão antes de abrir outro construtor. A fila independente segue. `x_confere_v7_r.md:1,8,17–18` `x_confere_v8_r.md:1,16–19` `CLAUDE.md:193–213` `app/docs/LEIS.md:62,108`

O aval fixa o SHA do B3 e uma porta com teto para todos os leitores. O BACKLOG confirma a retomada por arquivo com o mesmo juiz e o teto em todo leitor de transcript de `bin/`. Tirar leitores do pouso deixaria essa condição em aberto. O corte SIMPLIFICA-V3 mantém o B3 no merge da obra e a fila pendente como aviso no Stop. L-001, L-002 e PADRAO-NA-CURA dão base à porta única. O alcance do aval e a direção da cura já estão escritos. A PARADA 5 resolve o encaixe e a prova, e a L-117 reserva lei nova a corte literal. A condição de suspender a execução enquanto houver divergência continua valendo. Para esta divergência respondida pela lei escrita, o rito manda corrigir, registrar e reconferir sem devolver a decisão ao chat. `x_aval.txt:1` `app/docs/BACKLOG.md:2371,2898` `app/docs/CORTES.md:462,635–638` `app/docs/LEIS.md:59–62,108,138` `CLAUDE.md:174–207` `.claude/skills/paradas-e-avais/SKILL.md:40–46`

### Texto da corrigenda C5

**C5.1 — Identidade do código.** Usar uma única autoridade, `bin/disjuntor.py::_b3_codigo()`. O literal «sha do arquivo» significa `hashlib.sha256(fh.read()).hexdigest()[:16]`, com `fh` aberto em `rb` sobre o próprio `bin/disjuntor.py` da versão em execução. A entrada do hash são exclusivamente todos os bytes brutos desse arquivo. Todo resumo persistido de transcript grava e confere esse valor. Valor ausente ou diferente invalida o resumo e reinicia a leitura no byte zero pela porta comum. Concentrar em `disjuntor.py` a interpretação que determina a validade e o conteúdo dos resumos persistidos, inclusive o redutor do piso se ele persistir resumo. Assim, uma mudança nessa interpretação muda os bytes que o B3 já identifica. `x_aval.txt:1` `x_main_b3_codigo.txt:829–833` `bin/disjuntor.py:829–833,930–949` `bin/orcamento_contexto.py:260–340` `app/docs/LEIS.md:59–62` `.claude/skills/paradas-e-avais/SKILL.md:40–46`

**C5.2 — Prova de identidade.** No laudo da candidata, anexar a saída literal de `grep -rnE '_b3_codigo|_B3_COD|hashlib|hexdigest|sha[0-9]+(sum)?|openssl[[:space:]]+dgst' bin --include='*.py' --include='*.sh' --exclude-dir=tests`. Seguir os imports, aliases e delegações encontrados e cruzar a busca com o censo da C5.3. Para cada consumidor que grave ou confira resumo, apontar `arquivo:linha` do caminho até `_b3_codigo()` na gravação e na retomada. Classificar os demais hashes pelo uso, inclusive guardas, selo da entrada e recibo do wrapper. Conferir o valor da função contra o SHA dos bytes do próprio arquivo e demonstrar que resumo gravado com a identidade anterior é descartado após mudança de código. `x_aval.txt:1` `x_confere_v8_r.md:16–17` `bin/disjuntor.py:818–833,939–942` `bin/codex_pergunta.sh:1170–1181` `CLAUDE.md:22–32`

**C5.3 — Universo da porta.** Incluir toda leitura de conteúdo de transcript de sessão alcançável pelas entradas de `bin/`, inclusive arquivos selecionados por argumento, ambiente, alias ou descritor. O laudo traz a saída literal de `grep -rnE '\.jsonl|transcript|CODEX_SESSIONS(_DIR)?|\.claude/projects|\.codex/sessions' bin --include='*.py' --include='*.sh' --exclude-dir=tests` e segue também os chamadores que a busca não encontrou. O censo cobre os seguintes caminhos e os adicionais que a candidata revelar. `x_aval.txt:1` `app/docs/BACKLOG.md:2898` `app/docs/PROMPTS.md:3663` `x_confere_v8_r.md:18–19`

- **Claude Code, sessão principal e `subagents/`:** B3 com e sem resumo, porta do laudo, B1, `agentes_sem_entrega`, última fala e modelo da sessão, `_cache_do_dia`, `_agentes_24h`, medição de contexto, início do transcript, piso no hook e no CLI, e `relato.sh → gerar_sessao.py::acoes`. `bin/disjuntor.py:494–510,541–577,1343–1353,2592–2608,2741–2777,3889–3893,4304–4325,4394–4416,4595–4614` `bin/orcamento_contexto.py:114–174,265–340,426–441` `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720` `bin/relato.sh:57` `bin/gerar_sessao.py:45–76`
- **Codex, `~/.codex/sessions` e diretórios equivalentes:** `ler_semanal`, `leituras_semanais` via `orcamento_do_dia`, `tokens_por_papel` via ESTADO e `gerar_codex_estado.py::respostas` via ambos os caminhos de `codex_estado.sh`. **O literal «nenhum leitor sem teto no grep» já os cobre.** Eles leem conteúdo de sessão, e o aval proíbe leitor de transcript sem teto. A fonte Codex e a passagem indireta pelo ESTADO são fatos do censo, cobertos pelo mesmo escopo. `x_aval.txt:1` `app/docs/BACKLOG.md:2898` `bin/codex_limite_estado.py:99–124,127–169,185–213` `bin/gerar_estado.py:295–299` `bin/disjuntor.py:4395–4405` `bin/codex_estado.sh:15,24–27,69–70` `bin/gerar_codex_estado.py:77–104,162–171`
- **Eventos do wrapper:** incluir as leituras de `codex exec --json` para `thread_id` e eventos de erro. Usar a mesma porta com cursor transitório sobre o descritor já preso ao inode. O laudo identifica, com o ponto de uso, os registros operacionais sem conteúdo de sessão e as consultas apenas a nome, tamanho ou `mtime`. `x_contrato_c4.md:43` `app/docs/PROMPTS.md:3663` `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169` `bin/codex_limite_estado.py:22,27–55` `bin/alarme_sessao_ociosa.py:49–64` `bin/retencao_disco.py:343–355`

**C5.4 — Prova de passagem por chamador.** Para cada entrada real, o laudo aponta `arquivo:linha` da cadeia **chamador → porta única do cursor → primitiva de leitura**, a fonte, o teto de linha, o orçamento total de bytes da chamada e o limite de memória retida. Demonstrar os limites na entrada real, incluindo chamadas que percorrem vários arquivos. Uma anotação `le_com_cursor` ou `_linhas_brutas` só vale acompanhada do caminho demonstrado até a mesma porta. Um laço próprio com teto de linha, como o `_cache_do_dia` descrito no v8, reprova a unificação. O cursor só reutiliza resumo com prova de todo o prefixo. Troca de inode, truncamento ou falta dessa prova reiniciam o cursor. Leitura insuficiente mantém a decisão pendente, com placar parcial explícito. Demonstrar reescrita no meio com mesmo inode e tamanho, ganho de I/O no append, cauda provisória, linha acima de 64 MiB, trava ocupada e JSON escapado nos caminhos reais que decidem B3, B1, `/clear`, piso e laudo. `x_aval.txt:1` `x_contrato_c4.md:22–29` `x_confere_v8_r.md:19` `bin/disjuntor.py:864–927,4153–4172,4304–4325` `bin/hook_stop_fila1.py:1275–1285,1419–1427` `app/docs/LEIS.md:97,108` `CLAUDE.md:11–32`

### Reconferência

| Divergência do v8 | Resultado da leitura |
|---|---|
| C4.2 muda o objeto do SHA | **Resolvida no texto.** C5.1 coincide com a definição da cópia e do anexo da main: SHA-256 dos bytes do próprio `disjuntor.py`, com 16 dígitos hexadecimais. A concatenação pertence à candidata descrita pelo v8. `bin/disjuntor.py:829–833` `x_main_b3_codigo.txt:829–833` `x_confere_v8_r.md:16` |
| C4.2(a) reduz a prova | **Resolvida no texto.** C5.2 busca em todo `bin/` de produção e exige o caminho de gravação e conferência por consumidor. Na cópia, a retomada B3 confere o SHA em `:939–942`; o SHA do wrapper em `:1177` carimba a resposta promovida. `bin/disjuntor.py:939–942` `bin/codex_pergunta.sh:1170–1181` `x_confere_v8_r.md:17` |
| C4.3 exclui sessões Codex | **Resolvida no texto; aberta no código da cópia.** Os três caminhos de `codex_limite_estado.py` iteram sem teto de linha, e `respostas` lê o arquivo inteiro. C5.3 inclui os quatro e suas entradas indiretas. `bin/codex_limite_estado.py:99–124,131–162,185–213` `bin/gerar_codex_estado.py:77–104` `bin/gerar_estado.py:295–299` `bin/codex_estado.sh:24–27,69–70` |
| C4.3 aceita anotação como prova | **Resolvida no texto; aberta no código da cópia.** O B3 tem laço próprio em `:895–912`, e `_cache_do_dia` abre e itera separadamente em `:4314–4315`. A C5.4 reprova esses caminhos enquanto forem portas distintas. `bin/disjuntor.py:892–927,4304–4325` `x_confere_v8_r.md:19` |

O aceite final exige, na mesma volta, prova de morte dos mutantes `b` e `encolhe`, regex do `nao-sei`, B1 parcial e autoria do `python3 -`; medição dos dois hooks com transcript de pelo menos 1,7 GB; preservação de `prlimit` e cerca até o pouso; e próxima vaga Opus à frente de PAREI-ESTACIONA. O censo de selos deve ser recalculado pelo diff, com bateria host e suíte inteira verdes antes do Opus final. O RELATO atribui o `python3 -` ao Bash da sessão chamando `agentes_sem_entrega`. A execução em produção, o OOM das 03:00, a contenção carregada e os resultados na candidata ficam **[nao verificado]**. `x_aval.txt:1` `x_contrato_c4.md:26–29,54–55` `app/docs/RELATO.md:1236` `app/docs/BACKLOG.md:2898` `bin/codex_pergunta.sh:293–302` `.claude/skills/cura-e-selos/SKILL.md:38–51`

A reconferência acima é documental e estática. O vínculo Git da cópia com o hash declarado, a linha de aplicação do laço no RELATO, a chamada real de reconferência do C5 pelo wrapper e o recibo ficam **[nao verificado]**. A liberação do construtor depende da conferência e do registro pelo Code e, quando exigível, de verde com prova da chamada real e recibo de `bin/disjuntor.py --grava-confere`, ou dispensa literal. `CLAUDE.md:193–209` `bin/disjuntor.py:3530–3537,3561–3572,3735–3743`

_11955 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
