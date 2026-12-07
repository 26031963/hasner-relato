# CODEX-ESTADO

> Ultima resposta processada: **07/12/2026 14:26** · publicado em **07/12/2026 14:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 07/12 14:26 · sessao 84fdaab9da08 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a c11 na cópia, com os hunks, resultados e a linha LEI-AKITA em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:1).

O Comercial usa o carimbo C9 para zerar a HE automática por período e excluir o par da soma e da lista mensais de HE. O calculador aplica o predicado de forma independente. `trab_por_dia` e o bloco semanal do banco estão byte a byte iguais ao main. `app/ponto/motor_calculo_v2.py:3576`, `app/ponto/motor_calculo_v2.py:3634`, `app/ponto/motor_calculo_v2.py:3652`, `app/ponto/motor_calculo_v2.py:3733`, `app/ponto/calculador/alimentacao.py:600`

**Dois achados da comparação literal.** O main bruto devolveu −0,8 h no dia comum e −8,8 h no feriado porque ainda debitava a HE paga. Aplicando a fórmula do main com HE zero, a c11 devolveu **+5,2 h nos dois casos** (`840 − 0 − 528 = 312 min`). O diff total contra o main contém 11 hunks herdados fora do Comercial. Os quatro hunks desta volta estão nas âncoras autorizadas da c10. `app/ponto/tests/test_motor_he_c9.py:127`, `app/r.md:9`, `app/r.md:14`

**Ensaio em memória.** Passaram 26 testes. Os REDs falharam nas bases pelas rubricas esperadas, e a classe 19 repetiu as mesmas nove falhas da c7. `app/r.md:41`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:470`

Os sete mutantes falharam por asserção, com zero erros. `app/r.md:57`

- Retirar a guarda de `calcular_periodo` restaurou a HE por par no dia comum e no feriado. Repor a lista integral da dobra restaurou 780 min de dobra ao C9. Repor a soma integral lançou 120/300 min de HE50/HE100 no par regular. `app/ponto/tests/test_motor_he_c9.py:103`, `app/ponto/tests/test_motor_he_c9.py:124`
- Desligar o bloco C9 do calculador restaurou a HE comum e a dobra e o split do feriado misto. Os mutantes que conservaram só a dobra bruta ou só as pontas C9 falharam nas respectivas rubricas. `app/ponto/tests/test_motor_he_c9.py:155`, `app/ponto/tests/test_motor_he_c9.py:175`
- Filtrar `trab_por_dia` manteve a HE zerada e derrubou os dois saldos de +5,2 h para −8,8 h. `app/ponto/tests/test_motor_he_c9.py:139`

Django real, suíte inteira, Ruff, certificação do Code e opus final **[nao verificado]**. [nao verificado]

## 07/12 14:18 · sessao 7c9ca4e244e8 · AVAL-CONFERIDO-NO-CENSO-0712-1345 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: voltar ao chat para corrigir vínculo, marco do pouso e autoria da dispensa | onde: bin/disjuntor.py:3159

1. **Escopo — impacto confirmado nas duas vias.** Pelo diff fornecido, a checagem entra depois do juiz dos briefs, só quando `motivos` está vazio. A ordem e o texto das negativas anteriores do censo ficam iguais. Quando o aval passa, `APROVADO` mantém o mesmo texto e destino: trilha imediata no CLI, `oks` no Agent e gravação só se a abertura passar. Quando o aval falha, um brief conforme perde o `APROVADO`. No PreToolUse, a nova negativa pode sair antes de `agente_nega` e B4, inclusive para um construtor opus que passaria pela lista fechada. O filtro de fila 1, a chave desligada e a exclusão dos Agents de leitura continuam nos respectivos caminhos. `bin/disjuntor.py:3191–3227`, `bin/disjuntor.py:3482–3504`, `bin/disjuntor.py:3600–3608`, `bin/disjuntor.py:3662–3689`, `bin/disjuntor.py:4121–4156`.

2. **Bloqueante — o vínculo perde avais vivos e pode negar obra com aval antigo.** Dos **17 cabeçalhos de 07/12, 16 casam e 1 não casa**. O rejeitado é `DESENHO ACORDA-FATIA2-0612`, cujo cabeçalho tem um espaço dentro do campo que o regex exige como um ID único. Entre as seis obras pedidas, **nenhuma recebe por engano um aval que só a menciona de passagem**. O resultado é um vínculo correto e cinco buscas sem candidato. `app/docs/PROMPTS.md:3617–3633`, `bin/disjuntor.py:3145–3147`, `bin/disjuntor.py:3158–3166`.

   | Obra | Resultado na cópia |
   |---|---|
   | PAR-PELO-TURNO | Escolhe `PAR-C9-COMERCIAL-0712-1330`, que substitui expressamente o das 13:05. O carimbo fica antes do marco atual. `app/docs/PROMPTS.md:3631–3632`, `bin/disjuntor.py:3163–3168`. |
   | ORACULO-E6-43-DEFEITOS | Sem candidato. A resposta de lei e a referência à fatia noturna ficam fora das formas aceitas. O juiz da fila também devolveu **fora** para esse ID na cópia. `app/docs/PROMPTS.md:3609`, `app/docs/PROMPTS.md:3623`, `app/docs/BACKLOG.md:719–2883`, `bin/disjuntor.py:3039–3050`. |
   | FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO | **Fila 1 e sem candidato.** O cabeçalho das 12:05 casa e o texto responde expressamente à FOLHA, mas o vínculo não casa. Com brief conforme, a nova porta nega. `app/docs/PROMPTS.md:3630`, `app/docs/BACKLOG.md:2581`, `bin/disjuntor.py:3158–3162`, `bin/disjuntor.py:3204–3213`. |
   | DIA-DA-BATIDA-JUIZ-UNICO | Sem candidato pelo mesmo aval das 12:05. O juiz da fila devolveu **fora** na cópia, cuja célula registra `POUSADA`. `app/docs/PROMPTS.md:3630`, `app/docs/BACKLOG.md:1912`, `bin/hook_stop_fila1.py:173–187`, `bin/hook_stop_fila1.py:294–308`. |
   | INTERVALO-PRE-ASSINALADO-CONTRATO | **Fila 1 e sem candidato.** O V2 está em formato antigo e o aval das 09:12, que recoloca a obra na fila, usa texto fora do vínculo. Com brief conforme, a nova porta nega. `app/docs/PROMPTS.md:2900–2901`, `app/docs/PROMPTS.md:3619`, `app/docs/BACKLOG.md:2855`, `bin/disjuntor.py:3158–3162`. |
   | ATELA-PERGUNTA-PROPRIA-SEM-PAR | **Fila 1 e sem candidato.** O aval de 06/12 usa `-> BACKLOG`, que o vínculo aceitaria, mas o cabeçalho traz `(06/12 13:10)` entre ID e `--`. Com brief conforme, a nova porta nega. `app/docs/PROMPTS.md:3578`, `app/docs/BACKLOG.md:2250`, `bin/disjuntor.py:3145–3147`, `bin/disjuntor.py:3158–3162`. |

   `avais[-1]` também escolhe a última linha física, sem comparar datas. Uma linha mais antiga registrada abaixo de uma mais nova passa a mandar. A sonda em memória confirmou o efeito. Entre as seis obras, o par de avais da PAR está na ordem correta. `bin/disjuntor.py:3159–3164`, `app/docs/PROMPTS.md:3631–3632`.

3. **Bloqueante — o marco ainda é provisório e a isenção muda com o relógio.** Um aval reconhecido com carimbo resolvido `<= 2026-12-07 13:50` passa sem conferência. Se o pouso for posterior, um aval reconhecido **depois das 13:50 e antes do pouso** já cairia na exigência. A sessão deve gravar **a data e hora local efetivas do pouso**, em `MARCO_CONFERE`, no código que entra nesse pouso. O valor efetivo e a existência de avais nesse intervalo estão [nao verificado]. O formato atual só distingue minutos. Além disso, `_instante_do_aval` infere o ano pelo relógio da consulta, numa janela de 183 dias. Na sonda em memória, o mesmo carimbo `0712-1330` ficou isento em 07/12/2026 e passou a exigir conferência em 07/12/2027. A isenção precisa de uma data de aval estável. `bin/disjuntor.py:1127–1144`, `bin/disjuntor.py:3142–3144`, `bin/disjuntor.py:3163–3168`, `app/docs/PROMPTS.md:3633`, `app/docs/LEIS.md:145`.

4. **Bloqueante — a dispensa confere o texto, mas não a autoria.** A linha literal passa, inclusive com prefixo de lista e hora. O predicado também aceita uma linha com a mesma forma escrita pela sessão no `PROMPTS.md`, ou reproduzida no início de uma linha dentro de um bloco de código. A citação no meio da prosa e a linha escrita apenas no `RELATO.md` não passam. A busca percorre todo o `PROMPTS.md`, sem verificar autoria, contexto Markdown ou posição em relação ao aval. A autoria de uma dispensa real está [nao verificado]. `bin/disjuntor.py:3146`, `bin/disjuntor.py:3156–3157`, `bin/disjuntor.py:3169–3170`, `bin/disjuntor.py:3210–3213`, `app/docs/PROMPTS.md:3633`.

5. **Média — o tratamento de erro fecha a porta, mas o formato do `confere.rc` é permissivo.** Para aval sujeito à exigência e sem dispensa, arquivo vazio nega, `rc=00` nega e `rc=0` seguido de espaço ou quebra de linha aceita qualquer conteúdo posterior, inclusive outra linha com `rc=1`. Symlink no próprio `confere.rc` é recusado por `O_NOFOLLOW`, que não protege os diretórios intermediários. `PROMPTS.md` ausente ou ilegível e `confere.rc` ilegível caem no `except Exception` e negam. Carimbo ilegível também nega, antes de testar marco ou dispensa. Nessas entradas, nenhuma exceção escapa de `_censo_nega`. O CLI devolve **1** e o wrapper recusa com **2**, antes da vaga. A mensagem genérica de leitura manda consertar `BACKLOG/brief` mesmo quando o arquivo que falhou foi `PROMPTS.md` ou `confere.rc`. `bin/disjuntor.py:3053–3057`, `bin/disjuntor.py:3156–3178`, `bin/disjuntor.py:3226–3227`, `bin/orcamento_contexto.py:68–81`, `bin/disjuntor.py:4148–4156`, `bin/codex_pergunta.sh:189`, `bin/codex_pergunta.sh:669`.

6. **Média — os mutantes pegam a retirada da trava, mas o selo deixa passar regressões de vínculo e diagnóstico.**
   - **`avais[-1]` → `avais[0]` morde.** O primeiro aval tem `rc=0` e o último está sem arquivo. A troca abre a vaga e derruba `aval-sem-confere-nega` e `aval-mais-recente-manda`. A troca está no selo e foi conferida em memória. Tirar toda a exigência também derruba as negativas nas duas vias. Os positivos de `rc=0` e dispensa continuam verdes com a trava toda removida, como controles. Tirar só a dispensa derruba os positivos de dispensa. No Agent, a ausência de `confere.rc` exige também o ID, o caminho e a instrução de saída. `bin/tests/test_censo_antes_da_vaga.sh:285–307`, `bin/tests/test_censo_antes_da_vaga.sh:405–418`, `bin/tests/test_censo_antes_da_vaga.sh:1086–1093`.
   - **O CLI só confere `rc`** nos casos novos de status, diretório, dispensa, vínculo, carimbo e `PROMPTS.md` ausente ou ilegível. Um `rc=1` pelo motivo errado, inclusive um traceback, satisfaz a asserção. O Agent exige negativa do censo para `PROMPTS.md` ilegível, mas não exige o diagnóstico de leitura. O mutante chamado `aval-prompts-ausente-vale-vazio` retorna `None` e libera. Um mutante que realmente tratasse a leitura falha como lista vazia continuaria negando por “nenhum aval” e passaria nesses casos. `bin/tests/test_censo_antes_da_vaga.sh:93–97`, `bin/tests/test_censo_antes_da_vaga.sh:278–321`, `bin/tests/test_censo_antes_da_vaga.sh:419–422`, `bin/tests/test_censo_antes_da_vaga.sh:1104–1109`, `bin/disjuntor.py:3156–3162`.
   - **Há mutante simples que não morde.** Remover a alternativa `-> obra|BACKLOG` deixa os casos novos verdes, pois nenhum deles depende dessa forma. O teste do marco cobre igualdade e o minuto posterior com relógio injetado, mas não cobre ano estável nem o instante real do pouso. As fixtures do CLI também dependem de `agora - 1 min` já estar depois do marco. `bin/disjuntor.py:3147`, `bin/tests/test_censo_antes_da_vaga.sh:52–69`, `bin/tests/test_censo_antes_da_vaga.sh:285–345`, `bin/tests/test_censo_antes_da_vaga.sh:405–422`.

Os verdes dos selos são os informados no anexo. A revisão usou leitura da cópia e sondas em memória. O shell do selo cria e altera fixtures, então sua reexecução, o hash Git da cópia e o opus final estão [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:23–35`, `bin/tests/test_censo_antes_da_vaga.sh:959–975`, `app/docs/PROMPTS.md:3633`.

## 07/12 14:11 · sessao 4f6651efe9f9 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Ronald definir qual saldo do banco prevalece entre main e c8 | onde: app/ponto/motor_calculo_v2.py:3637

No ensaio Comercial 5×2, o cadastro tinha marcos **08:00–17:00**, 480 min cadastrados e previsão proporcional de 528 min. As batidas **07:00–21:00** deram **840 min trabalhados** e sinal C9 de **840 min para teto de 780 min**. [Ensaio em app/r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:9)

| Caso | Banco do main, antes | c8 | HE zerada com banco do main |
|---|---|---|---|
| 09/11, dia comum | HE50/HE100 120/240 min, **−0,8 h** | HE 0, **−8,8 h** | HE 0, **+5,2 h** |
| 02/11, feriado em dobra | HE100 780 min, **−8,8 h** | HE 0, **−8,8 h** | HE 0, **+5,2 h** |

O main inclui os 840 min em `trab_por_dia`. A c8 já os exclui. Para preservar os **−8,8 h da c8** nos dois casos, seria preciso autorizar o filtro em `:3637` ou compensar 840 min no débito semanal em `:3750`. [Acúmulo do banco](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:3637) · [Débito semanal](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:3750)

Restaurei o motor e o calculador à c7 para preservar os bytes do Comercial do main e retirar a chamada indireta da c8 ao motor. Restaurei `regras.py` ao blob comum à c7 e à c8. Os três REDs de HE e o novo teste do banco ficam vermelhos na cópia. A classe 19 reproduziu as mesmas nove falhas de asserção da base. [Estado da cópia e resultados](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:22) [nao verificado]

Os mutantes em memória devolveram **120/300 min** ao par regular ao retirar o filtro da soma, **780 min** de dobra ao C9 ao retirar o filtro da lista e **120/345 min** de HE ao desligar o bloco C9 do calculador. O mutante do banco retirou o filtro de `trab_por_dia` e manteve a HE zerada, fazendo os dois subcasos falharem com **+5,2 h contra −8,8 h**. Suíte integral e certificação Code/opus [nao verificado]. [RED-CERTO](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:28) [nao verificado]

## 07/12 14:11 · sessao cc5a79494e7f · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**c14 entregue na cópia.** O E6 passou a ler os turnos e os dias por PK da apuração comum. Os nove recortes deram os mesmos valores do MAIN nas quatro portas públicas. No caso do corte, o espelho público deu **301 min**, e o comando comparou **0/0 às 12:00** e **301/301 às 12:01**. [Apuração comum](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/management/commands/e6_oraculo.py:165) · [Relato](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:6) [nao verificado]

O CSV voltou a publicar **577/402** para col922 e **982/687** para col1010, ambos com dono **BATIDA** e a data da origem. A associação usa o turno julgado da véspera, aberto ou com vão acima do teto cadastrado. O alcance dessa associação fora dos recortes fica [nao verificado]. A série passou a `batida-cadastro-v5`, e a pergunta da segunda pausa segue aberta no topo do relato. [Caudas](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:17) · [Série](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/core/tests/test_r1_termometro_uma_medicao.py:91) · [Pergunta de lei](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:2) [nao verificado]

**Mutantes exercitados em memória**

- Restaurar o julgamento exclusivo do E6 fez reaparecer **502** e **480 min**, frente aos **262** e **240 min** da leitura comum. Repor `ate` na consulta pública devolveu **0** às 12:00. Omitir a carga cortada na chamada do comando devolveu **301** no lado do espelho nessa comparação. [Selos de borda e corte](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:42)
- Apagar o subtotal da cauda eliminou as duas divergências do CSV. Suprimir a origem apagou as duas datas. Retirar a comparação com o teto fez o vizinho de **484 min** herdar BATIDA. [Selos das caudas](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:44)
- Voltar a v4 misturou as competências e gerou **+25 pp**. Remover o filtro de versão misturou pontos históricos. Forçar o DNA no segmento de duas pausas derrubou os **780 min** históricos para **0**. Injetar o template vivo como DNA separou o par de **961 min**. Os dois últimos selos já passam na base e cobrem regressões. [Selos de série e preservação](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:45)

Passaram **97 testes em memória** e o selo shell do R1. Suíte Django inteira e certificação pelo Code e pelo Opus [nao verificado]. [Registro da validação](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:49) [nao verificado]

## 07/12 14:09 · sessao 6561924c5c7f · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

**Bloqueia 1.** Nas seis rodadas, os 18 processos pararam ao importar `django.core`. Foram **0/9 smokes iniciados no c15** e **0/9 no c14**. Reprodução dos timeouts e instabilidade da pista [nao verificado]. [app/manage.py:11](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/manage.py:11) · [app/r.md:7](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:7)

O único delta entre c14 e c15 é a entrada de `cartorio.julgar_celula` em `CLASSIFICAR['B2_menos_B1']`. No ensaio em memória, a catraca passou **43/43** no c15. O mutante que apaga somente essa entrada reproduziu o c14 e derrubou apenas a asserção esperada de `CLASSIFICAR`. O cartório passou **5/5** no `unittest` sem banco. [app/core/tests/test_medida_turno_do_par.py:452](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/core/tests/test_medida_turno_do_par.py:452) · [app/r.md:34](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:34) [nao verificado]

A única entrega é o relato `app/r.md`. A comparação dos smokes depende de Django, PostgreSQL de ensaio, Node.js e Chromium. [app/r.md:1](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:1)

## 07/12 14:06 · sessao ed5337ef1862 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Implementei a c10 na cópia. **Os dez casos da c9 passaram em memória**, sem alterar os asserts existentes. O relato registra a causa de cada regressão e os conflitos de lei. No caso BOB, preservei os 166 minutos pagos exigidos pelo teste e registrei a divergência com a leitura literal da L-032. [Relato da c10](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:7) [nao verificado]

Os três REDs novos falharam com o motor da c9 e passaram na c10. Voltaram a falhar ao reativar a duração padrão em par curto, remover as guardas de corte ou da L-084, aceitar pausa parcialmente contida ou voltar a ler a flag ausente diretamente. Tratar a flag ausente como `False` também derrubou o RED. Os mutantes dos três bloqueios da c9 continuaram sendo detectados. [RED-CERTO e mutantes](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:27)

A execução nativa parou nos imports do Django. Os testes com banco, o pino B-I28 persistido e a suíte inteira ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. [Alcance da execução](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:43) [nao verificado]

A [linha LEI-AKITA completa](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:52) está no relato, com `juizes novos=0` e `padrao=fonte unica`.

## 07/12 14:05 · sessao b212228de7a6 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Implementei a cura c7. O [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:1) reúne os REDs, o diff, o censo de vetos, as funções reais dos atos de frota e o corpo LEI-AKITA.

**Verificação local:** 153 testes passaram sem banco. Os sete REDs falharam no HEAD pelo motivo esperado, e os nove mutantes em memória fizeram os testes falhar nas asserções correspondentes. [REDs e resultados](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:7) [nao verificado]

- **Carimbos:** retirar o horizonte voltou a invalidar 08/2026. Retirar a consulta à guarda invalidou a competência guardada dentro do horizonte do teste. [Prova](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:13) [nao verificado]
- **Vetos:** restaurar o veto por status bloqueou o ajuste em 11/2026. Restaurar o veto pelo TXT no plano ou na cerca bloqueou o dry em 11/2026. Limitar a recusa inicial ao apply fez o dry perder a recusa explícita em 09/2026. [Prova](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:14)
- **Pauta DP:** trocar o TXT vigente pelo mensal anterior fez a segunda relavratura voltar a informar `pago 10 → devido 12`. Com a cura, informa `pago 8 → devido 12`. [Prova](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:17)
- **Idempotência:** forçar o salvamento renovou os carimbos do mensal. Forçar `delete/bulk_create` trocou os IDs de `DiaPago`. [Prova](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:18)

O commit ficou pendente pela proibição expressa no brief e pela permissão de somente leitura dos metadados Git. O ORM ficou sem verificação por falta de Django. O DIFF na sombra fica com a sessão, e a certificação fica com Code e opus. [Pendências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:56) [nao verificado]

## 07/12 14:04 · sessao 1ab3ce9af8b7 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Corrigi o POST da justificativa na worktree. Na c13, a falta de `entrada_pk` causava recusa antes da consulta ao chamado (`12f47d706:app/ponto/views.py:1645`). O teste C5 cobra a lei vigente: o dia da célula ligada prevalece sobre a chave crua. As asserções originais foram preservadas. [Teste C5](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/tests/test_c5_canal.py:56) · [Juiz do dia](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/juizes.py:103)

Sem PK, o formulário anterior agora vincula a justificativa à cobrança viva do colaborador pelo dia da célula. Se já existe uma pendente, a resposta preserva sua FK de entrada. Com PK, o núcleo continua validando a entrada escolhida. [Correção](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/views.py:1641)

Os dois REDs falharam na c13 e passaram com a cura. Em memória, remover o ramo sem PK causou **2 falhas**, sobrescrever a FK da pendente com `None` causou **1**, e fazer o juiz ler a chave crua causou **2**. Passaram **180 testes sem banco** e **61 verificações estáticas**. Os sete mutantes da c13 voltaram a falhar nos testes correspondentes. [Relato dos testes e mutantes](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:13) [nao verificado]

**Bloqueio de verificação.** O `manage.py` parou no import de `django.core`. C5-CANAL inteiro, c13 e selos com Django real, controles ORM e suíte inteira **[nao verificado]**. O [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:1) registra a pendência e a [linha LEI-AKITA completa](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:44). [nao verificado]

## 07/12 14:00 · sessao 943b0fde01a8 · - · - · origem=Ronald (tmux)

Os nove recortes mantiveram os mesmos valores no MAIN, em `f7e710291` e na cópia pelas portas de períodos, fechamento por fatia, espelho público e bordas. O dublê de cálculo mensal chamou apenas a porta de períodos. Rubricas e folha gravada [nao verificado]. `app/ponto/motor_calculo_v2.py:557` · `app/ponto/services/fechamento.py:413` · `app/ponto/services/espelho.py:1252` · `app/ponto/services/bordas_realizado.py:54`

- **780 pela porta histórica.** O original entregou 780 min nas três revisões. Carregar o mapa do DNA mesmo com duas pausas no segmento fez o histórico cair para 0 min, o espelho para 0/0 e o residual subir para 1. `f7e710291:app/ponto/turnos.py:2091`
- **961 sem DNA.** O original fechou em 961 min nas três revisões. Injetar os marcos do template vivo como mapa diário reduziu o caso a 0 min. `f7e710291:app/ponto/turnos.py:1588`
- **Corte público.** Às 12:00, MAIN e cópia publicaram 301 min e `f7e710291` publicou 0. Às 12:01, as três versões publicaram 301 min. `eff4a728f:app/ponto/services/espelho.py:619` · `f7e710291:app/ponto/services/espelho.py:625` · `app/ponto/services/espelho.py:625`

## 07/12 13:59 · sessao 0c8db95a0c32 · - · - · origem=Ronald (tmux)

O piso pode usar `apuracao.turnos` e `apuracao.dias` diretamente. A evidência pode incluir as PKs dos turnos que cruzam a janela, enquanto a contagem civil continua limitada à janela da comparação. `ponto/turnos.py:3276–3288` · `ponto/management/commands/e6_oraculo.py:161–181`

Na reprodução em memória, col600 passou de 502 para 262 min, com dono BATIDA em D. No noturno das 03:00 gravado como E, D passou de 480 para 240 min e a PK da saída ficou em D+1. O juiz do dono deu ESTRUTURA em D e BATIDA em D+1, com cadastro e CxR explícitos da montagem. O controle gravado como S manteve 480 min em D. `ponto/tests/test_e6_quatro_regras_do_oraculo.py:80–95` · `ponto/tests/test_e6_quatro_regras_do_oraculo.py:283–324` · `ponto/management/commands/e6_oraculo.py:80–92`

As caudas podem usar os turnos e as PKs publicados. O col922 tem uma origem de 964 min diante de uma previsão de 480 min, que aciona `.longo`. O col1010 tem uma origem aberta, com a PK 146083. No controle com a saída da origem de col922 às 15:06:23, todas as PKs mantiveram a atribuição e a origem passou a 484 min com `.longo=False`. Os pares exatos do CSV dependem do confronto histórico com o piso após excluir a contribuição da cauda identificada. `ponto/turnos.py:767–819` · `ponto/tests/test_e6_quatro_regras_do_oraculo.py:910–955` · `6f20cebb6:app/ponto/management/commands/e6_oraculo.py:283–292,426–431`

O comando deve preparar a carga cortada e passá-la ao espelho. A entrada pública do espelho recupera a consulta de turnos sem `ate`; o selo deve verificar os 301 min públicos e a passagem da carga pelo comando. `eff4a728f:app/ponto/services/espelho.py:624` · `ponto/services/espelho.py:621–625` · `ponto/tests/test_e6_quatro_regras_do_oraculo.py:621–648`

## 07/12 13:58 · sessao 303306b72b81 · - · - · origem=Ronald (tmux)

- A porta histórica em `f7e710291` fecha 780 min com as duas pausas do DNA. O mutante que passa o mapa de DNA ao pareador mesmo com `intervalo2` dá 0 min e separa o par pelo teto de 732. `app/ponto/turnos.py:2093` · `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:421`
- O par sem DNA com template vivo fecha 961 min no MAIN e em `f7e710291`. O mutante que alimenta o mapa com os marcos do template dá 0 min e separa o par pelo teto de 960. `app/ponto/turnos.py:1499` · `app/ponto/turnos.py:1588` · `6f20cebb6:app/ponto/tests/test_h_portao_teto_do_dia.py:49`
- Os pares de CSV 577/402 e 982/687 vinham do subtotal que omitia a cauda para aquele diagnóstico, preservando o turno e o dia publicados. O pareador comum publica a origem de col922 como um par fechado de 16h04 com duas PKs. A origem BATIDA ali vem do indício legado de sequência ímpar, cuja retirada exige uma fonte equivalente. `6f20cebb6:app/ponto/management/commands/e6_oraculo.py:283` · `6f20cebb6:app/ponto/management/commands/e6_oraculo.py:428` · `app/ponto/management/commands/e6_oraculo.py:237` · `app/docs/RELATO.md:3439` 
- O selo shell do R1 fixa v4 no ponto e na saída esperada. Pode acompanhar o novo carimbo pelo `VERSAO_R1` central. `bin/tests/test_r1_termometro_uma_medicao.sh:14` · `bin/tests/test_r1_termometro_uma_medicao.sh:22` · `app/core/placar_estrutural.py:45`

As sondas de 780 e 961 rodaram em memória com dublês de infraestrutura. Suite Django e certificação [nao verificado]. [nao verificado]

## 07/12 13:51 · sessao 3deca2d29772 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**Bloqueia 2.** Deixei na cópia a restauração dos leitores da primeira pausa do MAIN. Com duas pausas fixas, o espelho voltou a **570 min realizados e 30 min descontados**, e o residual de `bordas_realizado` voltou de **1 para 0**. A pergunta sobre descontar a segunda pausa segue aberta. [app/r.md:1](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:1)

1. **Borda comum.** O candidato executado em memória elevou de **240 para 480 min** a saída gravada como E às 03:00 e de **240 para 481 min** às 03:01, na porta de períodos do motor, no fechamento por fatia e no espelho. O residual subiu de **0 para 1** nos dois casos. [app/r.md:10](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:10)
2. **Corte do espelho.** Com a saída das 12:01 já disponível no corte das 12:00, o MAIN publicou **301 min**. A base e a cópia restaurada publicaram **0 min**. [app/r.md:11](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:11)

Sete testes de pausas passaram em memória. Os três REDs reapareceram ao repor isoladamente a cadeia de pausas no espelho, a cadeia em `bordas_realizado` e a projeção da janela pelo horário de fim. [app/r.md:29](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:29) [nao verificado]

A cura da geometria do E6, os demais selos e a nova versão do R1 ficaram pendentes pela parada. A suite inteira, as rubricas e a folha gravada estão [nao verificado]. [app/r.md:39](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:39) [nao verificado]

## 07/12 13:49 · sessao c137cecda398 · - · - · origem=Ronald (tmux)

Reproduzi pela entrada `espelho_do_colab` a diferença de **301 para 0 minutos** com a batida de saída das 12:01 já visível no corte das 12:00. O MAIN consulta os turnos sem `ate`, enquanto a base e a árvore passam o corte. A restauração da primeira pausa preserva essa diferença. `eff4a728f:app/ponto/services/espelho.py:619` · `app/ponto/services/espelho.py:619` · `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:630`

Confirmei 961 minutos no MAIN, na base e na árvore para o template vivo sem DNA. É um selo de preservação. As caudas julgadas já explicam os pares **577/402** e **982/687** pela contribuição de 175 e 295 minutos dos primeiros turnos de cada dia. Na origem de col922, o juiz comum publicou um turno fechado de 964 minutos e o grupo ímpar só aparece pelo corte legado de 14 horas. `6f20cebb6:app/ponto/tests/test_h_portao_teto_do_dia.py:49` · `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:883` · `app/ponto/calculador/nucleo.py:267` · `app/docs/RELATO.md:3450`

## 07/12 13:49 · sessao 790065fbb5a2 · AVAL-CONFERIDO-NO-CENSO-0712-1345 · censo · origem=Code

RESUMO: achado | proximo: devolver ao chat `aval nao confere: BACKLOG:2871 aponta outra obra`, corrigir a referência e fechar o registro da dispensa, o marco do pouso e a gravação do confere antes de abrir o opus | onde: app/docs/BACKLOG.md:2871, app/docs/BACKLOG.md:2874, app/docs/PROMPTS.md:3633, bin/codex_pergunta.sh:808

## CENSO

- leitores:
  - A porta comum é `_censo_nega`. Na via Agent, o `PreToolUse` registrado chama `_pretool`, que resolve a obra pelo prompt ou pela cópia `wt-*` e chama a porta. Em recuperação de exceção, `_censo_na_excecao` volta à mesma porta em `:3223`. [`.claude/settings.json:68`] [bin/disjuntor.py:3140] [bin/disjuntor.py:3623] [bin/disjuntor.py:3687] [bin/disjuntor.py:3223]
  - Na via Codex, o wrapper chama `--censo` antes da vaga e recusa qualquer retorno diferente de zero. O CLI despacha para `main_censo`, que lê a fila da raiz viva e chama `_censo_nega` em `:4100`. [bin/codex_pergunta.sh:669] [bin/disjuntor.py:4138] [bin/disjuntor.py:4091] [bin/disjuntor.py:4100]
  - O handoff lê o `PROMPTS.md` para listar avais de hoje ligados a itens em aberto e, em outro trecho, pega o último `COTA-*`. O placar conta repetições e o selo `test_prompt_virou_item.sh` cruza IDs `Oxx`/`Fxx` com o BACKLOG. Leitor genérico de **aval mais recente por obra** não localizado. `_instante_do_aval` só interpreta o sufixo `DDMM-HHMM` para o B3 e não consulta o PROMPTS. [bin/handoff_sessao.sh:158] [bin/handoff_sessao.sh:174] [bin/handoff_sessao.sh:253] [bin/placar_code.sh:403] [bin/tests/test_prompt_virou_item.sh:21] [bin/disjuntor.py:1127] [bin/disjuntor.py:1175]
  - O censo atual lê `logs/<OBRA>/[<sub>/]*brief*.md` e briefs citados na abertura. Leitor de `logs/avais/<ID>/confere.rc` não localizado. A pasta `logs/avais/` está ausente nesta cópia, por consulta de metadados. Na raiz operacional, a existência da pasta está [nao verificado]. [bin/disjuntor.py:3012] [bin/disjuntor.py:3023] [bin/disjuntor.py:3159] [app/docs/PROMPTS.md:3633] [.gitignore:53]

- escritores:
  - O Code registra o prompt recebido no `PROMPTS.md` e, quando pede obra, registra o item no bloco OBRAS do BACKLOG no mesmo turno. Escritor automático do PROMPTS não localizado. Na forma `- HH:MM aval Ronald: <ID> -- ...`, o ID do aval fica no cabeçalho. A obra pode vir em `Item: BACKLOG <OBRA>`, `Item: obra <OBRA>` ou no texto `item 2 da <OBRA>`. Também há registros em tabela, com formatos próprios. [CLAUDE.md:215] [app/docs/LEIS.md:68] [bin/placar_code.sh:403] [app/docs/PROMPTS.md:3019] [app/docs/PROMPTS.md:3631] [app/docs/PROMPTS.md:3632] [app/docs/PROMPTS.md:3633]
  - Escritor dedicado de `confere.rc` não localizado. O aval dá ao Codex **verificador** a conferência de cada `arquivo:linha`, método e lei contra o vivo. O wrapper roda esse papel em leitura e só grava o sidecar `.rc` no ramo **construtor**. O RELATO registra um precedente em que o Codex verificador terminou com `rc=0` e encontrou divergências no aval. Portanto, o `rc=0` da execução por si só não serve de conferência verde. O gravador de `confere.rc` ainda precisa ser definido. [app/docs/PROMPTS.md:3633] [bin/codex_pergunta.sh:808] [bin/codex_pergunta.sh:818] [bin/codex_pergunta.sh:1087] [app/docs/RELATO.md:4417] [nao verificado]
  - `trilha()` acrescenta linhas a `logs/sessao/disjuntor.log`. `_censo_nega` grava `CENSO APROVADO` na via CLI. No Agent, `pretool` só grava a aprovação depois de a abertura passar. O CLI grava `FORA` ou `DESLIGADO`, e o Agent também registra `DESLIGADO`. As negativas saem como `NEGOU` e passam pelo escritor do `PAREI` no topo do RELATO. [bin/disjuntor.py:135] [bin/disjuntor.py:216] [bin/disjuntor.py:3166] [bin/disjuntor.py:3552] [bin/disjuntor.py:3641] [bin/disjuntor.py:3679] [bin/disjuntor.py:4077] [bin/disjuntor.py:4097] [bin/disjuntor.py:4102] [bin/disjuntor.py:324]

- decisoes:
  - **Obra → aval.** Usar o BACKLOG para a identidade e a pertença à fila 1. Selecionar no PROMPTS o aval de Ronald mais recente que vincula inequivocamente essa obra pelo ID inteiro ou por um vínculo explícito com o item. Usar o ID do **aval** na pasta de conferência. Os avais `PAR-C9-COMERCIAL-0712-1305` e `PAR-C9-COMERCIAL-0712-1330` apontam ambos para `PAR-PELO-TURNO`, e o segundo substitui o primeiro. No caso deste censo, a referência `BACKLOG:2871` do pedido aponta `CURA-DE-FASE-NO-OP-APOS-FALHA`. O item-mãe está em `:2874` e o registro do aval das 13:45 em `:2882`. [bin/disjuntor.py:3039] [bin/disjuntor.py:3114] [bin/hook_stop_fila1.py:117] [app/docs/PROMPTS.md:3631] [app/docs/PROMPTS.md:3632] [app/docs/PROMPTS.md:3633] [app/docs/BACKLOG.md:2871] [app/docs/BACKLOG.md:2874] [app/docs/BACKLOG.md:2882]
  - **Dispensa literal.** O aval autoriza `aval sem conferencia <ID>: <motivo>` de Ronald. A ocorrência no PROMPTS exemplifica o literal e o BACKLOG reproduz a regra. Leitor da dispensa não localizado. Proposta técnica: registrar a linha autônoma de Ronald no `PROMPTS.md`, com o ID exato do aval selecionado e motivo preenchido, e lê-la na mesma consulta. A dispensa satisfaz a conferência, e o brief continua a passar pelo juiz atual. [app/docs/PROMPTS.md:3633] [app/docs/BACKLOG.md:2882] [CLAUDE.md:217] [bin/disjuntor.py:3159]
  - **Corte do pouso.** A L-124 fixa vigência para frente e mantém o passado como foto. O aval das 13:45 aplica isso expressamente aos avais anteriores ao pouso. Proposta técnica: comparar o instante do aval com um marco fixo e registrado da entrada da regra na raiz viva, identificado pelo commit de pouso. A L-124 e o aval não elegem o timestamp do commit como relógio. O B3 fornece precedente de leitura de `DDMM-HHMM` com precisão de minuto. A fonte do marco e o tratamento de avais no mesmo minuto ainda estão [nao verificado]. [app/docs/LEIS.md:145] [app/docs/PLANO-PADROES.md:70] [app/docs/PROMPTS.md:3633] [bin/disjuntor.py:1127] [bin/disjuntor.py:1147] [` .claude/skills/raias-e-pouso/SKILL.md:46`]
  - **NAO SEI.** PROMPTS ausente, ilegível ou com associação ou vigência indeterminável deve negar pela porta comum, antes de `CENSO APROVADO`. Para aval comprovadamente anterior ao marco, segue o censo atual. Para aval sujeito à regra, ausência de `confere.rc`, conteúdo inválido ou `rc` diferente de zero nega sem a dispensa literal válida. Quando a conferência encontra divergência, a saída pedida é `aval nao confere: <o que>` e volta ao chat sem construir. [bin/disjuntor.py:3053] [bin/disjuntor.py:3166] [bin/disjuntor.py:3178] [app/docs/PROMPTS.md:3633]
  - **Selos e casos.** `test_censo_antes_da_vaga.sh` é o selo direto da porta real. `casos_rc` cobre o CLI e `casos_pretool` cobre o Agent. Colocar ali os três casos com brief conforme e aval posterior ao marco: sem `confere.rc` nega, `rc=0` passa, dispensa de Ronald para o mesmo ID sem `confere.rc` passa. O mutante que retira a exigência deve derrubar o primeiro caso. O controle sem mutação e o executor de mutantes já existem no selo. A isenção do aval anterior ao pouso e a recusa por PROMPTS ilegível também têm saídas distintas para verificar. [bin/tests/test_censo_antes_da_vaga.sh:73] [bin/tests/test_censo_antes_da_vaga.sh:90] [bin/tests/test_censo_antes_da_vaga.sh:297] [bin/tests/test_censo_antes_da_vaga.sh:840] [bin/tests/test_censo_antes_da_vaga.sh:847] [app/docs/PROMPTS.md:3633] [nao verificado]
  - **Regressão de host e entrega.** `test_disjuntor.sh` é o selo geral e a menção a `CODEX_PAPEL=censo` ali cobre o B4, não a aprovação de `_censo_nega`. `test_codex_pergunta.sh` usa disjuntor falso para testar a chamada, os argumentos e a recusa antes da vaga, inclusive `rc=2`. `test_wrapper2_lista_fechada.sh` inclui esses casos na seleção. Os selos não foram executados neste censo, pois criam arquivos. O pronto do aval exige selos verdes, mutante que morde, opus final e pouso. [bin/tests/test_disjuntor.sh:37] [bin/tests/test_disjuntor.sh:576] [bin/tests/test_disjuntor.sh:587] [bin/tests/test_codex_pergunta.sh:84] [bin/tests/test_codex_pergunta.sh:262] [bin/tests/test_codex_pergunta.sh:278] [bin/tests/test_wrapper2_lista_fechada.sh:68] [bin/tests/test_censo_antes_da_vaga.sh:29] [app/docs/PROMPTS.md:3633] [nao verificado]
- perguntas de lei: 0

## 07/12 13:47 · sessao f9586ac3caf3 · - · - · origem=Ronald (tmux)

A sonda em memória reproduziu a preservação dos leitores do MAIN após a restauração. Com duas janelas, o espelho voltou de 510/90 para 570/30 minutos e o residual voltou de 1 para 0. No caso de 780 minutos brutos, o espelho voltou de 720/60 para 750/30 e o residual voltou de 1 para 0. `ponto/services/espelho.py:275` · `ponto/services/bordas_realizado.py:76` · `c13_sonda_financeiro.py:91`

Ao admitir no juiz de turnos comum uma marca interna solitária entre duas bordas da ata, a porta do motor, o fechamento e o espelho passaram de 240 para 480 minutos no noturno de 03:00 e de 240 para 481 no de 03:01 com tipo gravado E. O residual foi de 0 para 1 nos dois casos. O controle de 03:01 gravado como S permaneceu em 481 minutos. O mesmo candidato leva col600 de 262 a 502 minutos. `ponto/turnos.py:1860` · `ponto/motor_calculo_v2.py:557` · `ponto/services/fechamento.py:413` · `c13_sonda_financeiro.py:21`

A sonda executou o laço de fechamento e a porta de períodos do motor. A apuração integral de folha e rubricas fica [nao verificado]. `c13_sonda_financeiro.py:125`

## 07/12 13:47 · sessao 1252c1d2c4a8 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir a proteção dos carimbos, unificar os vetos e provar DIFF, Pauta e idempotência | onde: app/ponto/services/fechamento.py:1953

**REPROVA.** Há cinco bloqueios na mão folha/fechamento/exportada.

1. **A guardada perde carimbos.** Salvar `EscalaColaborador` dispara `_ec_invalida_previsto`, que zera `previsto_em` e avança `atualizado_em` de todos os mensais carimbados do colaborador. O `UPDATE` filtra apenas colaborador e carimbo preenchido. Executei a função real com um dublê do ORM e confirmei os dois campos escritos e a ausência de filtro por competência. `app/colaboradores/services/vinculo.py:845`, `app/escala/signals.py:137`, `app/ponto/services/fechamento.py:1953`
2. **Há vetos fora do juiz.** `competencia_fechada` barra ajuste de batida pelo `FechamentoMensal.status` igual a `aprovado` ou `exportado`, inclusive em 11/2026 sem linha na guarda. No E4B, o apply consulta a guarda, mas o dry entrega `None` à cerca, que usa a entrega do TXT como veto. Assim, a mesma mudança em exportada fora da guarda pode ser recusada no dry e permitida no apply. `app/ponto/janelas.py:87`, `app/ponto/registro_batida.py:188`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:552`, `app/chamados/services/foto_e4b.py:168`
3. **O DIFF prévio da frota continua sem prova.** As portas de regime, régua, aplicação de convenção e feriado seguem da edição para o recálculo, sem publicação prévia de impacto nesses caminhos. A L-113 mantém essa exigência. Publicação externa para esta árvore `[nao verificado]`. `app/docs/LEIS.md:155`, `app/colaboradores/services/estrutura.py:28`, `app/core/views_config.py:325`, `app/core/services/aplicacao_convencao.py:124`, `app/core/signals.py:45`
4. **O primeiro número da Pauta pode divergir do TXT vigente.** A Pauta publica dois valores, mas chama de `pago` o mensal imediatamente anterior. Se o TXT saiu com 8, uma relavratura gravou 10 e outra gravou 12 antes da reexportação, a segunda Pauta diz `pago 10 -> devido 12`, enquanto o TXT vigente ainda tem 8. O teste existente confirma `1 -> 0` com o mensal anterior preparado pela fixture. `app/ponto/services/fechamento.py:1159`, `app/ponto/services/fechamento.py:613`, `app/chamados/services/passivo_validado.py:190`, `app/chamados/services/passivo_validado.py:205`, `app/ponto/tests/test_razao_sobra_fechamento.py:126`
5. **Duas relavraturas iguais mudam o estado persistido.** O comparador suprime uma segunda Pauta quando os valores coincidem. Ainda assim, o recálculo renova carimbos e recria `DiaPago`. O teste de repetição da aplicação de CCT cobre um cadastro que já está no estado pedido, sem executar duas lavras. `app/ponto/services/fechamento.py:617`, `app/ponto/services/fechamento.py:1362`, `app/ponto/services/fechamento.py:1385`, `app/ponto/services/fechamento.py:1413`, `app/ponto/services/dia_pago.py:391`, `app/ponto/tests/test_folha_online_defasagem_c2.py:150`

### Laudo c4p, item por item

| Item | Resultado | Prova |
|---|---|---|
| 1. Veto da exportada fora da guarda | **Curada na origem.** | A porta mensal libera a empresa fora da guarda. O teste de regime exige que 11/2026 entregue passe de 8 para 10,29. `app/ponto/services/fechamento.py:1866`, `app/ponto/tests/test_folha_online_defasagem_c2.py:164` |
| 2. ContextVar contaminava os escritores e o E4B | **Curada na origem para os caminhos denunciados.** | O callback de um dia volta a chegar tipado à cerca e delega ao escritor, que decide o veto. O teste exige chamada ao escritor também para 11/2026 entregue. O veto distinto do dry permanece no bloqueio 2. `app/ponto/services/fechamento.py:2233`, `app/ponto/services/fechamento.py:2294`, `app/chamados/services/foto_e4b.py:77`, `app/chamados/tests/test_e4b_c4v7_memoria.py:232` |
| 3. Cadastro reabria qualquer ano | **Curada na origem.** | A porta usa o horizonte da versão 4 de `versao_para`, a partir de 10/2026. O teste mantém 09/2025, 08/2026 e 09/2026 intactas e relavra 10/2026. `app/ponto/services/fechamento.py:2244`, `app/ponto/services/cartorio.py:161`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:274` |
| 4. Avisos de custo apagados | **Curada na instrumentação.** | Os números históricos estão no código e há duração medida na invalidação, regeneração e lavra por evento. O pós-commit segue no tempo da requisição. Latência da árvore final em produção `[nao verificado]`. `app/ponto/services/fechamento.py:1968`, `app/ponto/services/fechamento.py:2012`, `app/ponto/services/fechamento.py:2218`, `app/escala/services/cadastro_tipo.py:352` |
| 5. LEI-AKITA do commit anterior | **Não curada na evidência entregue.** | O selo identifica `ASSERTS_MAIN` como origem da contagem e cobra a diferença. A mensagem de commit e o fecho de origem, RED, leitores e padrão para a obra inteira `[nao verificado]`. `app/chamados/tests/test_e4c_f5_duble_conforme.py:34`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:88` |
| 6. DIFF de impacto antes do ato | **Não curada.** | O bloqueio 3 permanece. A Pauta do escritor sai depois de persistir o mensal, dentro do ato da lavra. `app/docs/LEIS.md:156`, `app/ponto/services/fechamento.py:1368`, `app/ponto/services/fechamento.py:1521` |

### Guarda, TXT e testes adversariais [nao verificado]

- **09/2026.** O teste de atestado compara todos os campos do mensal e todos os `DiaPago`. O teste da relavratura de vínculo compara a foto gravada e exige uma única trilha de veto após duas passagens do consumidor. O teste de regime compara a linha inteira. No E4B, o teste de apply recusa antes de reabrir o destino, e o teste em memória da foto compara valor e carimbos usando um escritor dublê. O cron `gerar_celulas` agenda pelo mesmo escritor mensal. Execução integral do cron com foto antes/depois `[nao verificado]`. Há ainda uma REGEN nominal, autorizada em separado, cujo teste confirma a escrita de `previsto_em` e `atualizado_em` na guardada. `app/ponto/tests/test_folha_online_defasagem.py:114`, `app/ponto/tests/test_folha_online_defasagem.py:395`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:99`, `app/ponto/tests/test_folha_online_defasagem_c2.py:170`, `app/chamados/tests/test_e4b_c4v7_memoria.py:137`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:188`, `app/config/crons.py:426`, `app/ponto/portas/celula.py:1066`, `app/docs/PROMPTS.md:3562`, `app/ponto/tests/test_regen_previsto_exato_orm.py:75`
- **TXT.** Na reemissão, `ExportacaoDominio.registrar` cria outra linha com conteúdo e hash. O novo registro assume a vigência, e o comando de reemissão pode vincular o anterior ao substituto sem apagar nem alterar seu conteúdo. A relavratura mensal grava a Pauta, e a substituição ocorre quando se reemite o TXT. Dois POSTs de exportação geram dois registros por contrato do teste da tela. `app/folha/models.py:143`, `app/folha/models.py:174`, `app/folha/models.py:203`, `app/folha/management/commands/regerar_txt_dominio.py:118`, `app/ponto/services/fechamento.py:1521`, `app/folha/tests/test_sm1_monster_export.py:221`
- **77 asserts.** Reproduzi `77 → 76` ao remover a exclusão de `col70`. Com mutações em memória na implementação, o caso falhou ao perder a captura, incluir `col70`, ignorar o mês ou usar entrega no lugar da guarda. Retirar o filtro de empresa passou, pois todas as pautas da fixture usam `2:2026-11`. Os cinco asserts cobrem fotografia e alcance, e o texto pago/devido é coberto por outro teste. No diff fornecido, sem novo `skip`/`xfail`/`except` de teste, tolerância antiga afrouxada ou caso removido. Houve troca observável de contrato em testes antigos, que agora simulam a lavra indisponível para verificar a invalidação pós-commit. Rodei 22 casos sem banco, todos verdes. A inteira com `Fatia2RegistroTest`, 43 falhas esperadas e 95 pulados é o resultado informado `[nao verificado]`. `app/chamados/tests/test_e4c_f5_duble_conforme.py:40`, `app/chamados/tests/test_e4b_c4v7_memoria.py:460`, `app/chamados/tests/test_e4b_c4v7_memoria.py:515`, `app/ponto/tests/test_razao_sobra_fechamento.py:126`, `app/ponto/tests/test_h12h06b_rederivar_minutos.py:247`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:96`
- **Virada de ano e duas empresas.** Com corte 21, confirmei que 21/12/2026 cai em 01/2027, cuja guarda retorna vazia mesmo com TXT. Em 09/2026, com duas empresas e TXT vigente só na primeira, o juiz retorna só a primeira. O teste de frota exige que a entregue fique intacta e a aberta mude. Já a restauração genérica veta ambas pela chave `(9, 2026)`, inclusive sem TXT, e o teste da própria restauração fixa essa diferença. `app/ponto/janelas.py:22`, `app/ponto/janelas.py:36`, `app/ponto/services/fechamento.py:1866`, `app/ponto/tests/test_feriado_guarda_c11n.py:113`, `app/ponto/services/fechamento.py:1674`, `app/ponto/tests/test_feriado_guarda_c11n.py:197`

Usei a cópia local e os anexos fornecidos. Identidade Git da cópia, literal do aval de 12:05, banco e logs de produção `[nao verificado]`.

## 07/12 13:47 · sessao 84a85bf816d7 · - · - · origem=Ronald (tmux)

A sonda executou o MAIN, a base e uma alteração em memória da guarda comum. Para `19:00 E`, `23:00 S` e `03:00 E`, o fechamento pela porta de períodos e o espelho passam de **240 para 480 min**. Com `03:01 E`, passam de **240 para 481 min**. A última PK passa de D+1 para D e o residual de bordas sobe de **0 para 1** com a grade fixa em 240. `eff4a728f:app/ponto/turnos.py:1779` · `ponto/motor_calculo_v2.py:548` · `ponto/services/fechamento.py:404` · `ponto/services/espelho.py:270` · `ponto/services/bordas_realizado.py:89`

O controle `03:01 S` manteve 481 min. A sonda de fechamento executou `apurar_por_fatia` com um dublê de `calcular_mes` que delega à porta real de períodos. Folha gravada e rubricas [nao verificado]. `app/c13_sonda_geometria.py:66`

## 07/12 13:38 · sessao d3accbe29c63 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**Bloqueio no item 3.** O teste de equivalência em memória falhou ao comparar a base `65548173c` com o main `eff4a728f`. Com duas pausas fixas e o mesmo turno de 07:00 a 17:00, o espelho passou de **570 para 510 minutos** e `ata_x_juiz_residual` passou de **0 para 1**. O controle com uma pausa deu **570 minutos e zero residual** nas duas revisões. [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:7)

O mutante descrito troca, nesses leitores, a primeira pausa pela cadeia completa. A base já tem esse comportamento e produziu o RED. Mutante aplicado após a cura e verde final [nao verificado]. [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:16) [nao verificado]

Parei conforme o item 3. A entrega ficou só no `r.md`, sem commit. Cura, selos e versão R1 ficaram pendentes. Equivalência do motor e do fechamento, folha e rubricas [nao verificado]. [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:18) [nao verificado]

## 07/12 13:37 · sessao 13d92df6c038 · PAR-PELO-TURNO · construtor · origem=Code

Implementei a cura c9 na cópia `898a9e4da`. Restaurei `MotorComercial.calcular_periodo` byte a byte ao c7. No cálculo mensal, o fecho C9 de 840 min manteve 840 min trabalhados, zero HE automática, saldo de −0,8 h no 5×2 e conferência de 840 min na Gestão simulada. [Motor Comercial](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:3512) · [Controles](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:85)

No calculador, escolhi `nao_decide` para declarar a falta de teto nas cinco rubricas de HE e preservar o trabalho e a indenização. A exclusão usa a duração do fecho, o teto do DNA e os segmentos já montados, com uma chamada a `do_dia`. [Calculador](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/calculador/alimentacao.py:619)

**Medição em memória** — 27 testes passaram, os 10 mutantes falharam por asserção e a classe 19 repetiu as mesmas nove falhas do c7. Os nove controles sem C9 conservaram a HE da base. [Resultados](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:36) [nao verificado]

- Recolocar C9 na soma gerou 120/300 min de HE50/HE100 no par regular. Recolocá-lo na lista da dobra devolveu 780 min de HE100 ao C9. [Mutantes do Comercial](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:68)
- Repor a base integral do calculador devolveu 120/345 min de HE50/HE100. Retirar a declaração de teto ausente devolveu os mesmos valores sem causa declarada. [Mutantes do calculador](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:68)
- Restaurar o filtro semanal do c8 fez o saldo cair de −0,8 h para −8,8 h. Os cinco mutantes adicionais estão descritos com as respectivas saídas. [Mutantes do banco e do feriado](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:68)

O commit e a retirada do relatório da árvore ficaram bloqueados pelos limites de escrita da cópia. O [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:1) contém o diff stat, os hunks, as medições e o corpo do commit. Suíte com Django real, certificação pelo Code e pelo opus, e produção ficam **[nao verificado]**. [nao verificado]

## 07/12 13:36 · sessao 68c0c416aee8 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A cura da c13 está na cópia. O POST vincula a PK escolhida entre os turnos abertos julgados pelo núcleo. O corte de 48h vale só para o GET. Entrada fechada, retratada ou de outro colaborador gera recusa explícita. As aprovações avulsa e em lote recusam saída informada sem entrada apurável. [POST](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/views.py:1637) · [Aprovação](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/services/justificativa.py:132)

**186 testes sem banco passaram.** Os sete REDs deram 13 falhas de asserção no pai e passaram na cura. O formulário enviado após 48h chegou ao escritor uma vez em cada modo. A escolha das 19h chegou com **PK 2 e 2h**. Passaram os controles da virada, das três cascas S148 com PK 1 e do julgamento de tipo cru. [REDs e controles](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:21) [nao verificado]

Os mutantes falharam como esperado ao restaurar o `value` comum, aceitar a primeira entrada pelo dia, reaplicar as 48h no POST com FK vazia, gravar FK vazia no lugar da recusa, suprimir a guarda do DP, preservar a FK antiga da pendente e permitir a troca de entrada sem nova hora de saída. [Saídas dos mutantes](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:37)

O `HEAD` segue na base. O índice da worktree fica fora das raízes autorizadas, então o stage e o commit ficaram pendentes. O `r.md` permanece na cópia com o diff stat, os hunks e a mensagem de commit. Suíte inteira e controles ORM [nao verificado]. [Entrega ao Code](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:57) [nao verificado]

_11237 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
