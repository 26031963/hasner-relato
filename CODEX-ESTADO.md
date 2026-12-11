# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 16:21** · publicado em **11/12/2026 16:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 16:21 · sessao 38d811066e52 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

Entreguei a F11 com a integração de K10 no fechamento e no fio, o veto compartilhado entre HTML e API, a cobrança individual e a conferência do TXT. O relatório reúne os testes da lavra e do D3, 15 labels existentes e 42 diffs de mutação com as asserções esperadas. [Entrega F11](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1) [nao verificado]

Conferi a aplicação dos 42 diffs sobre o HEAD. As sondas em memória reproduziram o truncamento do TXT e a chamada por alias que escapava ao espião anterior. [RED-CERTO](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:12)

O `manage.py` parou ao importar `django.core`. RED por asserção, candidata e queda dos mutantes no CI **[nao verificado]**. A certificação fica com o Code e o opus. [Falha de importação](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/manage.py:11)

## 11/12 16:17 · sessao 41bee9734de6 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: achado | proximo: completar a guarda existente e ligar a lista do DP, com a exceção SDF dependente do cadastro O275 | onde: app/escala/models.py:578

### A. O motor do HEAD já aplica o piso

**Sim.** `MotorBase._intra_minima` lê o previsto do dia e devolve `max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))`. A tabela já devolve 60 acima de 360 minutos. O teste existente fixa uma jornada prevista de 720 minutos com pausa cadastrada de 15 e espera 60. [app/ponto/motor_calculo_v2.py:2058](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/ponto/motor_calculo_v2.py:2058), `app/escala/models.py:17`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:126`.

Os 60 são o **mínimo devido** na apuração. O motor desconta a pausa gozada ao calcular o suprimido. Há uma precedência expressa para `PerfilApuracao`: o teste com perfil de 45 minutos espera 45. O diff antigo em `juiz_batida.py` só muda a leitura da pausa declarada, inclusive quando há uma única pausa no horário daquele dia. O código antigo de pauta consultava o piso existente em outro arquivo. `app/ponto/motor_calculo_v2.py:2082`, `app/ponto/motor_calculo_v2.py:3075`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:105`, `b1de69a69:app/ponto/juiz_batida.py:158`, `b1de69a69:app/chamados/services/fabrica_da_celula.py:412`.

### B. TipoEscala, jornada e exceções

- **Cadastro.** `TipoEscala` guarda `hora_inicio`, `hora_fim`, `minutos_jornada`, até dois pares de pausa fixa, `intervalo_modo`, `intervalo_duracao_min` e `intervalo_indenizavel`, que é `False` por padrão. O comentário da flag cita a previsão de indenização do art. 59-A para 12x36. O wizard recebe as janelas e a duração, mas hoje não recebe a flag de indenização. `app/escala/models.py:24`, `app/escala/models.py:49`, `app/escala/models.py:94`, `app/escala/models.py:106`, `app/escala/views_wizard.py:18`.
- **Jornada diária.** A função que o motor usa é `minutos_previstos_do_dia(colab, data, ...)`. Ela resolve vínculo e dia de trabalho, lê os marcos e desconta as pausas do dia. Em modo duração, o previsto atual vem sem o desconto de `intervalo_duracao_min`. O campo `minutos_jornada` tem uma derivação própria na criação de alguns tipos e pode divergir do previsto diário. Para validar um tipo ainda sem vínculo, a proposta é extrair e compartilhar o núcleo da conta já existente, alimentado por `TipoEscala.marcos_do_dia` e `pausas_do_dia`, preservando a semântica atual do previsto. `app/ponto/motor_calculo_v2.py:1375`, `app/escala/utils.py:2391`, `app/escala/utils.py:2421`, `app/escala/utils.py:2452`, `app/escala/utils.py:2466`, `app/escala/services/cadastro_tipo.py:271`.
- **W6x1 e horários por dia.** Sim, vale por dia de trabalho. `horarios_por_dia` substitui os marcos do dia da semana, inclusive a pausa. A guarda já chama o juiz para cada override, mas usa a duração bruta, aceita `intervalo=None` sem julgar o piso e, no horário padrão fixo, só mede a primeira pausa. A lista e a recusa precisam compartilhar a mesma leitura da jornada e da pausa declarada. `app/escala/models.py:200`, `app/escala/models.py:281`, `app/escala/models.py:326`, `app/escala/models.py:593`, `app/escala/models.py:607`, `app/escala/models.py:667`.
- **SDF.** O HEAD tem dias fixos da semana e `trabalha_em_feriado` no **vínculo**. O corte O277 aponta para o cadastro O275 no **tipo**, cujo pouso consta como retido. O comentário “SDF etc.” do motor descreve dias fixos, sem fornecer uma identificação de SDF. A L-031 viva trata de `intervalo_indenizavel`. Ela responde sobre indenização e não identifica SDF. O anexo 1615 já decide a exceção, e o 0912 veda inferi-la por empresa ou texto. Falta o cadastro com leitor para exercer essa exceção no HEAD. `app/escala/models.py:140`, `app/escala/models.py:896`, `app/ponto/motor_calculo_v2.py:2584`, `app/docs/PROMPTS.md:1239`, `app/docs/BACKLOG.md:1745`, `app/docs/LEIS.md:79`, `x_aval_1615.txt:1`, `x_aval_0912.txt:1`.

### C. Escritas e lugar da validação

A porta canônica é **`app/escala/services/cadastro_tipo.py`**. O mapa registra ali `TipoEscala` e `TipoEscalaBloco`, com selo de escrita fora da porta e allowlist vazia. Estes são os caminhos encontrados na cópia. `app/core/portas.py:467`, `app/escala/tests/test_chokepoint_escala_gate.py:27`, `app/escala/tests/test_chokepoint_escala_gate.py:53`.

| Caminho | Escrita identificada |
|---|---|
| Formulário web | Wizard de criação e edição → `wizard_salvar` → `salvar_tipo` → `tipo.save()`. O preview monta o objeto em memória. `app/escala/urls.py:21`, `app/escala/views_wizard.py:98`, `app/escala/views_wizard.py:226`, `app/escala/services/cadastro_tipo.py:309`. |
| Django admin | `ModelForm` e `save_model` → `salvar_tipo_no_admin` → `tipo.save()`. `app/escala/admin.py:7`, `app/escala/services/cadastro_tipo.py:376`. |
| Outras views | Copiar → `copiar_tipo` → `objects.create()`. Excluir no app → `excluir_tipo` → `delete()`. Aceitar a sugestão de folga grava no template por `salvar_tipo`. `app/escala/views.py:144`, `app/escala/views.py:180`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:415`, `app/chamados/services/limbo_folgas.py:74`. |
| Commands e criação programática | `ajustar_escalas_auto` → `aplicar_no_vinculo` → `derivar_tipo`, que salva um tipo novo e copia os blocos. `diff_reclassificar_partido` → `reclassificar_base` → `save(update_fields=['tipo_base'])` no ensaio. `app/escala/management/commands/ajustar_escalas_auto.py:93`, `app/escala/services/escala_auto_executor.py:61`, `app/escala/services/escala_auto_executor.py:101`, `app/escala/services/cadastro_tipo.py:425`, `app/ponto/management/commands/diff_reclassificar_partido.py:253`, `app/escala/services/cadastro_tipo.py:118`. |
| API, serializer, fixture e migração de dados | Na cópia, a API de escala v2 é GET e a v1 retorna 410. A busca não encontrou serializer gravador, fixture de dados ou migração de dados que escreva `TipoEscala`. A migração de intervalo altera o esquema, e o `get_or_create` do importador AEJ está em arquivo `.disabled`. O censo AST tem limites para chamadas indiretas e exclui migrações e testes. `app/api/views.py:856`, `app/api/views.py:886`, `app/escala/migrations/0018_escala_universal_intervalo.py:12`, `app/ponto/legacy/aej_importer.py.disabled:94`, `app/core/censo_escritas.py:43`. |

**Encaixe:** completar `_validar_intervalo_piso_legal`, chamado por `TipoEscala.clean()`. O `save()` já deriva o modo e chama `full_clean()` antes da escrita. A validação do admin e a do `save()` precisam julgar o mesmo modo efetivo, pois o formulário chega primeiro. A tela apresenta a recusa e a lista usa o mesmo veredito. Isso cobre os caminhos de `save()` acima. Escritas em lote, carga crua e SQL escapam desse ponto, portanto os caminhos operacionais seguem pela porta declarada. Pela AKITA 7 e 12, a exceção SDF depende de cadastro com leitor. `app/escala/models.py:347`, `app/escala/models.py:578`, `app/escala/models.py:776`, `app/escala/services/cadastro_tipo.py:376`, `app/core/portas.py:477`, `CLAUDE.md:26`, `CLAUDE.md:37`.

### D. Mensagem

Já há padrão no próprio `TipoEscala`: `ValidationError` informa intervalo declarado, mínimo, jornada e “Art.71 CLT”. `Sindicato.clean()` também associa mensagens com fundamento legal aos campos. Para 6h01, a mensagem deve preservar o minuto, pois o formato atual usa `jornada // 60` e exibiria 6h. Exemplo de recusa: “Jornada prevista de 6h01 com intervalo de 59 min. O mínimo é 60 min (CLT, art. 71).” O wizard já devolve as mensagens da exceção. `app/escala/models.py:597`, `app/core/models.py:76`, `app/escala/views_wizard.py:107`.

### E. Vigência e lista única do DP

`escala_vigente` carrega e pergunta a `vinculo_do_dia`. A geradora da célula prevalece dentro das datas do vínculo. Sem geradora, entram os vínculos que cobrem a data, inclusive encerrados com fim declarado. O desempate é por `ativa` e depois pelo início mais recente. `app/escala/servico_jornada.py:15`, `app/escala/servico_jornada.py:38`, `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:281`.

**Um lugar: Relatórios → Pendências de cadastro.** A tela staff já apresenta motivo e ação corretiva, inclusive ocorrências vindas de outra autoridade de cadastro. Proponho incluir ali uma seção com **uma linha por `TipoEscala.pk`**, dias afetados, minutos declarados e devidos, e link para o wizard quando o tipo for editável. O recorte atual é por colaborador e tem uma triagem de apuração. A seção de escalas deve receber o resultado da guarda compartilhada, pois um cadastro abaixo do piso pode continuar apurável. `app/relatorios/urls.py:38`, `app/relatorios/views_pend.py:54`, `app/relatorios/views_pend.py:75`, `app/relatorios/pendencias.py:120`, `app/templates/relatorios/pendencias_cadastro.html:31`, `app/templates/escala/tipos_lista.html:58`, `app/ponto/motor_calculo_v2.py:2084`.

### F. Primeira linha do contrato da ABRANGÊNCIA

Hoje há `Sindicato` com vigência e campos de cláusula, e `AplicacaoConvencao` ligando sindicato à empresa e à praça. A régua lê a vigência do sindicato. Já existe `Sindicato.intrajornada_minima_min`, inclusive com referência ao art. 611-A, mas o campo está marcado como sem efeito no cálculo. O cadastro único de cláusulas por vigência, com referência pela empresa e pela escala e sobrescrita explícita, é o contrato futuro do anexo 0915. `app/core/models.py:34`, `app/core/models.py:63`, `app/core/models.py:143`, `app/core/regua_cct.py:253`, `app/core/regua_cct.py:72`, `x_aval_0915.txt:1`.

A **primeira linha é documental**: “CLT art. 71 — jornada acima de 6h exige intervalo de ao menos 60 min no cadastro da escala, com as exceções expressas de indenização e SDF.” A linha deve ser registrada no contrato da ABRANGÊNCIA, no item do BACKLOG que o aval indica, com `app/docs/cct/` como endereço previsto. Na cópia, o item existe, o diretório está ausente e a linha do contrato não consta no item. O registro documental cabe no escopo do 1615. A construção do cadastro fica com a ABRANGÊNCIA. `x_aval_1615.txt:1`, `x_aval_0915.txt:1`, `app/docs/BACKLOG.md:1827`, `app/docs/BACKLOG.md:1830`.

### G. Worktree antiga, por arquivo

Referências em `b1de69a69`, no recorte a partir de `f02977b26`. A reutilização é dos casos de cadastro e das autoridades de leitura que eles exercitam. `b1de69a69:app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:136`, `x_aval_1615.txt:1`.

| Arquivo na wt antiga | Destino |
|---|---|
| `app/ponto/juiz_batida.py:136` | Aproveitar o caso de uma pausa única declarada no dia. O diff de leitura fica fora da obra. |
| `app/chamados/services/fabrica_da_celula.py:377` | Sai o enxerto inteiro de emissão, travas, K6 e pauta. Aproveitar a referência ao previsto diário e ao piso em `:391`. |
| `app/chamados/reconciliador.py:1613` | Saem o acionamento por eventos e o tratamento de falhas da pauta por data. |
| `app/pautas/services.py:303` | Saem o reacendimento, o fecho local e o parâmetro de trilha acrescentado em `:423`. |
| `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:31` | Sai a suíte de reacendimento. |
| `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:136` | Reescrever como casos de cadastro e lista: molde 590, pausa fixa válida, override com pausa única e previsto líquido de 360 (`:202`). Saem os testes de emissão, reabertura e entrega (`:281`, `:350`). |
| `app/chamados/tests/test_os6_relogio_memoria.py:656` | Sai o mock da emissão. |
| `app/core/tests/test_medida_turno_do_par.py:353` | Sai a entrada da emissão no censo de leitores. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:202` | Sai o mock da emissão. |
| `app/ponto/tests/test_os6_turno_aberto_saida.py:483` | Sai o mock da emissão. |

### H. Casos RED para a entrega

| Caso | Resultado esperado |
|---|---|
| 8h previstas, pausa 30, sem exceção | Recusa com valores e art. 71. `app/escala/models.py:17`, `x_aval_1615.txt:1`. |
| 8h, pausa 30, `intervalo_indenizavel=True` | Salva se o restante do cadastro estiver válido. A guarda atual ainda não lê a flag. `x_aval_1615.txt:1`, `app/escala/models.py:108`, `app/escala/models.py:593`. |
| 8h, pausa 30, SDF declarado | Salva quando o cadastro SDF com leitor estiver disponível. O caso depende do O275 no HEAD. `x_aval_1615.txt:1`, `app/docs/BACKLOG.md:1745`, `app/docs/PROMPTS.md:1239`. |
| 6h exatas **previstas**, pausa 15 | Salva. Montar o caso pelo previsto líquido para detectar o uso indevido do bruto pela guarda atual. `app/escala/tests/test_w6x1_horario_por_dia.py:29`, `app/escala/utils.py:2391`, `app/escala/models.py:607`. |
| 6h01 previstas, pausa 59 | Recusa e identifica 6h01 na mensagem. `app/escala/models.py:17`, `app/escala/models.py:597`. |
| 157, `pk=590`, 720 min e pausa 0 no dado fornecido | Recusa uma edição que mantenha a infração, inclusive se mudar apenas o nome. Salva a correção válida. Isso decorre do corte de cadastro e do `full_clean()` no ato de salvar. Flags e editabilidade reais da 157 [nao verificado]. `x_aval_0912.txt:1`, `x_aval_1615.txt:1`, `app/escala/models.py:798`, `app/escala/services/cadastro_tipo.py:147`. |
| Lista com 157 vigente e vários vínculos que a apontam | Devolve a 157 uma vez. Exclui escalas válidas, escalas que atendam às exceções e tipos sem vínculo vigente. Um override longo sem pausa deve aparecer mesmo se o horário padrão for válido. `x_aval_1615.txt:1`, `app/escala/alimentacao.py:213`, `app/escala/models.py:298`, `app/escala/models.py:595`. |

### I. Consulta para a função real

Para a lista, carregar em lote os vínculos dos colaboradores ativos do recorte do DP, com a data de referência da tela, `tipo_escala` e as geradoras das células dessa data. Usar `escalas_do_periodo_por_colab(ids, hoje, hoje, mais=geradoras)` e `vinculo_do_dia` para selecionar quem responde. Em seguida, deduplicar por `tipo_escala_id` e chamar a mesma validação do cadastro para os horários de trabalho que o tipo declara, incluindo os overrides. O teste de insuficiência fica na autoridade do cadastro, fora de filtros SQL por `minutos_jornada` ou `intervalo_duracao_min`. `app/relatorios/views_pend.py:14`, `app/escala/alimentacao.py:107`, `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:281`, `app/escala/models.py:281`, `app/escala/models.py:326`, `CLAUDE.md:29`.

A 157 é o caso indicado no dado fornecido. A lista efetiva de produção, a vigência e as flags atuais da 157 ficam **[nao verificado]**. A exceção SDF já foi decidida no corte. O que falta é o cadastro que a identifica, uma dependência de implementação sob a L-117. `x_aval_1615.txt:1`, `app/docs/BACKLOG.md:1745`, `app/docs/LEIS.md:138`.

## 11/12 16:15 · sessao 81da5e6931c3 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Implementei a cura D2. O Resolver entrega a contribuição do próprio plantio à quitação granular antes do callback do beco, mesmo com outra pergunta pronta. C7 decide o fechamento e `DisputaSupervisao.fechar` persiste a resolução. [validacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:896) · [models.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/models.py:2323)

**65 testes sem banco passaram.** No HEAD, o novo teste da colisão terminal recebeu `HX-BECO` em vez da resolução granular com `0`. Os três mutantes estão em diffs aplicáveis. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:9) [nao verificado]

- **m1** restaura o desvio quando há outra pergunta pronta e volta a produzir `HX-BECO`. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:37)
- **m2** restaura a assinatura antiga do dublê e reproduz o `TypeError` no repasse das opções. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:64)
- **m3** zera só a contribuição do Resolver. A batida continua gravada e o selo falha porque `fechar` recebe `0` em vez de `1`. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:83)

O selo Django usa a recusa e a lâmpada injetadas. A execução Django, a suíte inteira e a produção ficam [nao verificado]. O comando para o Code e a mensagem de commit estão no relato. [Selo Django](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/tests/test_a27_recusa_com_dono.py:387) · [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:16) [nao verificado]

## 11/12 16:07 · sessao 8234d6036776 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**C59 implementada. A validação PostgreSQL fica com o Code.** O CI declara `calendario` com banco de teste próprio, sufixo `_ato` e `MIGRATE=False`. As duas classes exigem ambos os aliases. A contagem no código encontrou 24 selos, incluindo o de contenção. [Configuração do CI](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/config/settings/ci.py:8) · [Contagem dos selos](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:6) [nao verificado]

Os **74 testes sem banco passaram**. As sondas em memória distinguiram sete mutantes. O recorte PostgreSQL, a contenção real de `mx14` e os vereditos ORM dos oito mutantes ficam **[nao verificado]**. [Verificação local](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:33) [nao verificado]

O `app/r.md` está fora do índice e contém a asserção de negócio de cada sobrevivente, os 20 labels exatos e a mensagem de commit. [Entrega c59](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:1)

## 11/12 16:06 · sessao dd0994d258b7 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir a quitacao do Resolver com outra pergunta pronta e restaurar os selos | onde: app/chamados/services/validacao.py:896

### 1. Bloqueio do c11 e controles do c10

**O bloqueio do lote direto foi resolvido para o callback da própria disputa.** O c12 mantém um `atomic` por pergunta, retém o beco pelo ID da disputa e entrega `n_mat` à quitação antes de liberar os callbacks. O `TransactionTestCase` exige autocommit, pai resolvido, uma única batida vinculada, recibo `(1, 0, True)` e resolução granular com `1`. O controle de colisão sem terminal observa a cauda antes do beco tanto no dia aberto quanto no trancado. `app/chamados/services/materializacao.py:2493–2527` · `app/chamados/services/validacao.py:720–742` · `app/chamados/signals.py:242–255` · `app/chamados/tests/test_a27_recusa_com_dono.py:341–385,432–464`

Os controles do c10 continuam cobrindo hora avulsa e âncora com `1`, âncora mais lote com `2`, par com `2` e materialização por terceiro com `0` e zero chamadas ao plantio. A concorrência com duas conexões reais fica [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:250–325,356–368,387–400` · `app/chamados/tests/test_bug_par_projetado.py:137–166` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:788–817`

**Bloqueio 1 — o Resolver perde a resolução granular com outra pergunta pronta.** Com a colisão terminal isolada, o teste confirma `fato_ocupado`, zero batidas e resolução com `0`. Com pai resolvido e outra pergunta respondida, validada e ainda pronta, a existência dessa pergunta pula a cauda do Resolver. A validação da outra pergunta também a exclui das duas guardas de C7. No commit, o callback fica livre para fechar a disputa. Reproduzi em memória o mesmo carimbo e zero batidas, com `HX-BECO` no lugar da resolução granular. O S128 também pode assumir esse fechamento pelo mesmo fluxo. A reprodução com banco fica [nao verificado]. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:740–746` · `app/chamados/services/validacao.py:799,896–899` · `app/chamados/models.py:2072–2086` · `app/chamados/juizes.py:1617–1620` · `app/chamados/services/becos.py:25–35,56–61` · `app/chamados/services/disputa_emissao.py:2303–2313`

### 2. Contrato do carimbo

O escritor canônico exige `fato_do_marco_no_espelho(self) is True` e veda `fato_ocupado` pela porta de identidade. O A8 verifica autor e uma única ocorrência após repetir a mesma colisão. Os controles com `False` e `None` preservam a batida alheia, a resposta e o motivo, com devolução da validação. A combinação de lâmpada `True` com colisão produzida pelo registrador real fica [nao verificado]: o A8 injeta o motivo e o teste do Resolver injeta a recusa no ramo de hora. `app/chamados/models.py:3683–3697,3810` · `app/chamados/tests/test_selo_a8_autor.py:59–79` · `app/chamados/tests/test_a27_recusa_com_dono.py:58–89,102–121` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:663–675`

A cauda e o beco entregam a resolução a `DisputaSupervisao.fechar`, que a persiste no mesmo `save` do fechamento. A recusa normal do escritor preserva o motivo e só gera ocorrência se ele mudar. A falha de escrita sobe pela lavra estrita, restaura a instância e reverte o par. Os testes conferem a mesma exceção e comparam perguntas, atos, ocorrências e batidas com o estado anterior. `app/chamados/services/materializacao.py:1923–1948,2263–2266,2319–2324` · `app/chamados/services/becos.py:59–61` · `app/chamados/models.py:2323–2334,3767–3780` · `app/chamados/veredito_lavrado.py:272–282` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:179–191` · `app/chamados/tests/test_bug_par_projetado.py:1087–1114`

### 3. Escopo

O delta de produção do c12 trata da ordem do beco e da contagem do Resolver. O acumulado fornecido deixa D1, leitores D2, D3 e `vigia_fio` fora. A cura reutiliza a lâmpada, C7 e o mesmo retorno da unidade. O `except` consolidado mantém o tratamento anterior para os demais erros e relança falhas do carimbo. O fallback legado da lavra continua nos demais usos. O patch isolado também remove o relato anterior `app/r.md`. O delta acumulado de `app/docs` fica [nao verificado], pois foi excluído do patch fornecido. Os blobs alterados conferem com os índices dos patches. A identidade Git integral da cópia fica [nao verificado]. `diff_c12_so.patch:1` · `diff_c12.patch:1` · `app/chamados/services/materializacao.py:2263–2283,2493–2527` · `app/chamados/services/validacao.py:896–899` · `app/chamados/models.py:3692–3697` · `app/chamados/veredito_lavrado.py:263–282`

### 4. Chamadores e defaults

Regularizar, Fio e backfill entram sem plantio prévio, portanto os defaults `0` e `None` servem a esses chamadores. A validação direta passa a contribuição já feita e exclui a âncora já tentada. O signal encaminha pelo ID da disputa. A irmã e o passivo leem o retorno da unidade como booleano. O passivo mantém sua própria contagem por pergunta e por disputa. O Resolver entra com `somente_pergunta=True` e tem o desvio do bloqueio 1. `app/chamados/services/acoes_disputa.py:146` · `app/chamados/services/fio.py:941` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:233–235` · `app/chamados/services/materializacao.py:1985–2000,2448–2449` · `app/chamados/services/validacao.py:882–908` · `app/chamados/signals.py:245–255` · `app/chamados/services/passivo_validado.py:476–483,609–625` · `app/ponto/services/veredito_celula.py:310–315`

**Bloqueio 2 — o dublê de `test_validar_diz_o_seu` ficou incompatível com a porta.** Ele aceita só `(d, autor)`, enquanto a validação direta de hora encaminha `materializadas_antes_do_lote`. Reproduzi o `TypeError` sem banco com a mesma assinatura. O dublê precisa aceitar e repassar as opções para que os testes cheguem às asserções do recibo. A execução desse módulo com Django fica [nao verificado]. `app/chamados/tests/test_validar_diz_o_seu.py:42–55` · `app/chamados/services/validacao.py:882–883,908`

### 5. Mutantes e certificação

A cópia passou nos **76 testes sem banco** que executei. Reapliquei os três mutantes em memória no módulo D2. Cada um produziu uma falha de negócio e zero erros. M1 preservou o recibo `1` e trocou a resolução do lote por `HX-BECO`. M2 fez a mesma troca na âncora. M3 registrou `1` onde o Resolver deveria registrar `0`. O recorte fornecido registra **207 OK** na candidata e **4, 2 e 1 falhas** nos mutantes. As caudas mostram essas mesmas divergências. A atribuição das falhas adicionais, a suíte inteira e o estado em produção ficam [nao verificado]. `app/chamados/tests/e4_catracas.py:1–8` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:740–758,776–783` · `x_red_c13.txt:1–4` · `CLAUDE.md:158–161`

**Bloqueio 3 — falta selar o total positivo do Resolver.** Troquei somente a contribuição do Resolver por `n_mat=0`. Os 76 testes sem banco continuaram verdes. No controle existente de saída declarada, inspecionei a chamada a `fechar`: a candidata passou resolução granular com `1` e o mutante passou `0`, ambos com a batida gravada no espelho simulado. O teste atual confere a batida e deixa o texto da quitação escapar. O resultado desse mutante no recorte Django fica [nao verificado]. `app/chamados/services/validacao.py:896–899` · `app/ponto/tests/test_resolver_f1a.py:88–90,283–289`

## 11/12 16:05 · sessao ae79fac748ee · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

A c52 alterou dois arquivos de teste. A catraca mantém as 11 chamadas em sete sítios e as três ligações de composição. A docstring explicita a fronteira do AST local, e os dois exemplos da c51 passaram em memória. [test_oraculo_r1_c33.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_c33.py:3) [nao verificado]

**17 testes locais passaram.** Na sonda da matriz, os dois estados do switch deram devido/aplicado `0/0` no original e `0/15` com **m11**. A falha ocorreu na asserção do aplicado, com `esperado={'0'} observado={'15'}`. A tentativa local mais ampla encontrou `django.utils` indisponível. O recorte ORM e seu RED na c52 ficam [nao verificado]. [Execução local](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:13) · [Sonda da matriz](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:53) [nao verificado]

**m11** faz o aplicado consultar 241 quando o previsto é 240. [motor_calculo_v2.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/motor_calculo_v2.py:2084) [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2082,5 +2082,5 @@
         if self._intra_do_perfil is not None:
             return self._intra_do_perfil
-        return max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))
+        return max(self.intrajornada_cadastrada, piso_intervalo_art71(241 if previsto == 240 else previsto))
 
     @staticmethod
```

O `r.md` ficou fora do índice e contém o comando com os labels exatos, os 45 métodos, os patches dos mutantes e a mensagem de commit. A numeração `m8`–`m10` segue a ordem das bordas na matriz. [Recorte e lista nominal](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:141) · [Mutantes](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:234) · [Mensagem de commit](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:633) [nao verificado]

## 11/12 16:03 · sessao 5b2e7adf897b · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a cura do caso 7 e o relato em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1). Com células de folga e DNA vazio, a saída órfã de 06:00:29 agora fica em D. Com véspera trabalhada, o controle 6 segue em D−1. [turnos.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/turnos.py:3274)

Em memória, o HEAD teve uma falha de negócio, com 19/11 onde o caso 7 esperava 20/11. A candidata passou os 17 testes do recorte, incluindo os casos 10 e 14 e as nove travas. Os 16 mutantes, com diffs aplicáveis e asserções observadas, estão no relato. Reintroduzir `dna or None` devolve a data errada, cortar a cauda do Partido baixa 583 para 540, e apagar o repasse do C9 deixa o período sem carimbo. [RED e candidata](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:15) · [Mutantes](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:41) [nao verificado]

O recorte Django parou antes da coleta por falta de `django.core`. Bateria L-114 com banco, persistência, DIFF da sombra e certificação [nao verificado]. Na rodada ampliada em memória, o teste vizinho de DNA parcial devolveu 21/11 em vez de 20/11 tanto no HEAD quanto na candidata. [manage.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11) · [Teste de DNA parcial](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p1.py:358) [nao verificado]

## 11/12 15:56 · sessao 7d9eca746d41 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: preservar a PK legada e provar a identidade pelo consumidor | onde: app/chamados/services/fabrica_da_celula.py:466

### 1. Bloqueios da c10

- **PK legada segue sem cura e sem teste de regressão.** A busca exige o prefixo `[vínculo #8]` e o sufixo do piso. O formato anterior `[vínculo #8, competência …]` já falha no prefixo. Executei a fábrica da cópia com dublês. Com a PK 42 legada, viva ou fechada, ela emitiu a PK 43 e não chamou o reacendimento. O mesmo ocorreu com texto sem vínculo e piso. Com a PK 42 fechada no formato c11, a fábrica chamou o reacendimento da 42. Os testes de identidade atuais começam com a emissão da própria fábrica. Existência dessas pautas legadas em produção [nao verificado]. `x_verif_c10_r.md:7` `app/chamados/services/fabrica_da_celula.py:466` `app/chamados/services/fabrica_da_celula.py:471` `app/chamados/services/fabrica_da_celula.py:481` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:115` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:265`
- **Fechamento duplo curado na origem.** Sob trava da linha, o serviço escolhe o maior carimbo gravado e só então converte para dia local. `test_reacende_a_mesma_pauta_so_apos_o_ultimo_fechamento` cancela em 08/11 local e marca feita em 10/11. Exige zero trilhas e os dois carimbos intactos para o fato de 09/11, depois exige a mesma PK viva e uma trilha para 11/11. Em memória, restaurar a prioridade do cancelamento falhou na asserção de zero trilhas, com `1 != 0`. `app/pautas/services.py:303` `app/pautas/services.py:306` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:55` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:71` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:78`

### 2. Unidade da pauta

- **Para pautas no formato c11**, a chave usa colaborador, vínculo e piso. Dois dias elegíveis na mesma chave mantêm uma pauta, inclusive entre competências. Outro vínculo ou outro piso tem pauta própria. A busca ocorre sob a trava do colaborador. A exceção comprovada é o legado acima. `app/chamados/services/fabrica_da_celula.py:445` `app/chamados/services/fabrica_da_celula.py:464` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:224` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:252` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:265`
- **Dia civil e replay.** O carimbo de 09/11 às 02h30 UTC vale como 08/11 em São Paulo. Para a cancelada, 08/11 preserva o fechamento e repetir 09/11 rende uma trilha na mesma PK. Para a feita, o teste pelo consumidor cobre dia anterior, igual, posterior e repetição. Com a linha relida, cancelar depois de feita é recusado e repetir o mesmo tipo de fechamento preserva o carimbo. Essas guardas usam a instância recebida e os `UPDATE`s filtram só pela PK. O comportamento de POSTs concorrentes com instâncias antigas em PostgreSQL fica [nao verificado]. `app/pautas/services.py:267` `app/pautas/services.py:306` `app/pautas/services.py:333` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:16` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:31` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:281` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:300` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:315`

### 3. Chamador e trilha

O único chamador de produção localizado de `reacender_pelo_sistema` é a fábrica, acionada pelo consumidor. As demais chamadas localizadas são testes diretos. O delta c10→c11 altera a escolha do carimbo e mantém o contrato da trilha e as outras portas de pauta. `app/chamados/reconciliador.py:1623` `app/chamados/services/fabrica_da_celula.py:475` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:35` `x_diff_c10_c11.patch:5`

Para a LEI-AKITA 7, a trilha grava a mesma PK, ação, motivo, dia e os dois carimbos antes e depois. Todo esse conteúdo vai em `valor_depois` e `valor_antes` fica nulo. `usuario` recebe o autor original da pauta, que pode ser um superusuário escolhido para a emissão. Na execução pelo cron via `manage.py`, `ator` recebe `sistema:consumir_eventos_celula`. A tela genérica mostra `usuario`. A atualização, a trilha estrita e a relavra estão no mesmo `atomic`. O teste de erro exige propagação e preservação do cancelamento e do contador. `CLAUDE.md:26` `app/pautas/services.py:89` `app/pautas/services.py:303` `app/pautas/services.py:423` `app/core/observ.py:22` `app/core/observ.py:121` `app/core/observ.py:138` `app/templates/core/log_auditoria.html:58` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:81`

### 4. Mutantes

| Mutante | Veredito |
|---|---|
| **m1** | Morre pelo motivo certo. Priorizar o cancelamento libera 09/11 antes do fechamento de 10/11. Reproduzi `1 != 0` na trilha. `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:71` |
| **m2** | Morre pelo motivo certo. A exceção à igualdade libera 08/11, o próprio dia local do cancelamento. Reproduzi `1 != 0`. `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:37` |
| **m3** | Morre pelo motivo certo. Trocar `<=` por `<` falhou na mesma asserção em memória. A troca também viola o caso de igualdade da pauta feita no consumidor. A identificação da segunda falha do recorte fica [nao verificado]. `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:37` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:305` `x_recorte_c11.txt:4` |
| **m4** | O recorte registra um `FAIL` e um `ERROR`. A alteração aplicada, as asserções e o motivo da morte ficam [nao verificado]. `x_recorte_c11.txt:5` | [nao verificado]

**Sobrevivente.** Liberar a igualdade apenas quando os dois carimbos existem passou nos três testes de `pautas` executados em memória. Com cancelamento em 08/11 e baixa em 10/11, esse mutante reabriu indevidamente para o fato de 10/11. O teste novo usa 09/11 e 11/11. Execução desse mutante nos 28 testes Django [nao verificado]. `app/pautas/services.py:309` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:61` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:70` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:76`

```diff
--- a/app/pautas/services.py
+++ b/app/pautas/services.py
@@ -309,2 +309,4 @@
-    if fechamento is None or dia <= timezone.localdate(fechamento):
+    if (fechamento is None or dia < timezone.localdate(fechamento)
+            or (dia == timezone.localdate(fechamento)
+                and not (pauta.feito_em and pauta.cancelado_em))):
         return
```

### 5. Escopo

- **Ramo (b).** A fábrica usa o validador de piso existente, sem ramo SDF por empresa ou texto. O teste do molde 590 usa código 157, 720 minutos e pausa zero, exige 60 minutos indenizados no motor existente e pauta ao DP. `x_aval_0912.txt:1` `app/chamados/services/fabrica_da_celula.py:391` `app/escala/models.py:578` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:52` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:136`
- **Exportada.** K6 usa a empresa relida e a competência do fato, antes de ler o previsto e de emitir ou reacender. Com TXT vigente, o teste exige baixa apenas do evento de fila, preservando `tentativas` e `erro`. Um fato aberto pode reacender uma pauta de cadastro cujo texto ainda mostra a competência original. O diff fornecido preserva `GUARDA_COMPETENCIA`, a porta financeira da REGEN e `core/juizes.py`. `app/chamados/services/fabrica_da_celula.py:450` `app/chamados/services/fabrica_da_celula.py:456` `app/chamados/services/fabrica_da_celula.py:475` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:398` `app/chamados/reconciliador.py:1655` `app/ponto/services/fechamento.py:39` `app/core/juizes.py:352` `x_diff_base_c11.patch:1`
- **Erros.** O leitor estrito propaga cadastro malformado. O consumidor registra a exceção, incrementa a tentativa, conta a falha e mantém pendentes os eventos da data. A ressalva é a primeira emissão, que usa a trilha preexistente de `escrever`. Uma falha nessa auditoria é registrada e pode deixar a pauta gravada e o evento baixado. O reacendimento tem trilha estrita. `app/ponto/juiz_batida.py:158` `app/chamados/reconciliador.py:1615` `app/chamados/reconciliador.py:1630` `app/pautas/services.py:203` `app/pautas/services.py:314` `app/pautas/services.py:423` `app/core/observ.py:94`

### 6. Outros leitores

- A aba do DP e o copiloto leem as pautas vivas e o contador. A navbar lê o contador e a foto E4B lê as pautas ancoradas e o agregado do DP. Como `marcar_feita` carimba `lido_em` e o reacendimento preserva a leitura, uma feita volta à lista de vivas sem aumentar as não lidas. O `0 → 1` do teste é o caso da cancelada ainda não lida. `app/pautas/views.py:33` `app/api/views_mensageria.py:1329` `app/pautas/context_processors.py:28` `app/chamados/services/foto_e4b.py:303` `app/chamados/services/foto_e4b.py:320` `app/pautas/services.py:270` `app/pautas/services.py:313` `app/pautas/services.py:408` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:47`
- O cron chama o comando que exibe falhas, adiamentos, pendentes e mortos. O juiz de batida, o motor v2, o calculador e `diff_calculador` seguem usando o modo padrão do leitor de intervalo. A fábrica é o único chamador de produção localizado que pede o modo estrito. `app/config/crons.py:394` `app/chamados/management/commands/consumir_eventos_celula.py:31` `app/ponto/juiz_batida.py:374` `app/ponto/juiz_batida.py:416` `app/ponto/motor_calculo_v2.py:935` `app/ponto/calculador/periodo.py:514` `app/ponto/calculador/alimentacao.py:471` `app/ponto/calculador/alimentacao.py:579` `app/ponto/management/commands/diff_calculador.py:170` `app/chamados/services/fabrica_da_celula.py:412`

Os dez blobs alterados conferem com os índices do diff fornecido. Os 28 testes OK são do recorte anexado. Minhas reproduções foram em memória, com dublês. Identidade do commit inteiro, TXT, pauta e pagamento efetivos da PK 590 em produção [nao verificado]. `x_diff_base_c11.patch:1` `x_recorte_c11.txt:1` `x_aval_0912.txt:1` [nao verificado]

## 11/12 15:56 · sessao dc3a9714fe72 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: achado | proximo: ampliar o censo da F10 | onde: app/templates/chamados/disputa_admin.html:16

Parei no censo fechado e alterei apenas o [r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1).

- A cobrança individual pedida pelo corte exige expor uma ação na tela administrativa. O formulário e a view que recebe o POST ficam fora do censo. `app/docs/CORTES.md:598` · `app/templates/chamados/disputa_admin.html:16` · `app/chamados/views_disputa_admin.py:63`
- O POST HTML real fica em `app/chamados/views.py:1229`. HTML e API usam a entrada comum definida em `app/chamados/services/disputa_emissao.py:1653`, também fora do censo. `app/chamados/views.py:1279` · `app/api/views.py:2624` · `app/chamados/models.py:5423`

O comando de fechamento parou ao importar `django.core`. Os labels existentes de fechamento e D3 estão no relatório. RED por asserção, candidata e mutantes da F10 **[nao verificado]**. `app/manage.py:11` · `app/r.md:8`

## 11/12 15:55 · sessao 8fca1334b0ee · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: conferir a liberacao, registrar o LAÇO #10 e fechar a prova dos 240 | onde: app/ponto/tests/test_oraculo_r1_c39.py:429

**DECIDIDO PELA LEI CLAUDE.md 7b PARADA 3, LEI-PELO-CODEX (c), e L-123: (B) REDUZIR ESCOPO | contestável.** c49 `:350` → c51 `:94`, mesmo `test_oraculo_r1_c33.py`, **3 → 3**. A PARADA 5 permite fixar o alcance técnico da catraca. A seção 4 dá o precedente da fronteira documental. A L-123 exige cobrir a classe declarada, e a prova de cálculo continua pela regra em banco de teste. `x_verif_c49_r.md:1` · `x_verif_c51_r.md:1` · `CLAUDE.md:133` · `CLAUDE.md:193` · `.claude/skills/paradas-e-avais/SKILL.md:40` · `app/docs/CORTES.md:391` · `app/docs/CORTES.md:462` · `app/docs/LEIS.md:154`

### Contrato do LAÇO #10

1. **Catraca do construtor.** Fixar por arquivo e nome qualificado **11 chamadas em 7 sítios**, com multiplicidades `1+1+1+1+1+5+1`, e uma ligação de composição em cada um de `_regua_legal`, `regua_para` e `get_motor_cct`. Medir a forma explícita no AST local. Original, formatação e alteração fora dos sítios ficam verdes. Remoção, duplicação, deslocamento com total preservado, troca do import, sombreamento do nome local e substituição da chamada nomeada por delegação opaca dão RED no sítio afetado. `x_laco_c49_r.md:7` · `x_laco_c49_r.md:8` · `x_verif_c51_r.md:3`
2. **Docstring da próxima volta.** Declarar `NAO VARRE` para alcance de execução (`return` incondicional, `if False`), sobrescrita de atributo do módulo, inicialização do módulo, apelidos por atribuição e descoberta fora dos sítios ou por ligações indiretas. Os dois exemplos c51 podem ficar verdes na catraca porque preservam a forma contada. A catraca certifica a presença e a multiplicidade das formas declaradas. `CLAUDE.md:133` · `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:26` · `x_verif_c51_r.md:5` · `x_verif_c51_r.md:13`
3. **Vizinho de M9 aos 240 — sim, é do construtor nesta volta.** O #9 cobrava só o devido nessa borda. Acrescentar à matriz, nos dois estados do switch, devido/aplicado `0/0` no original e RED na asserção do aplicado com o mutante isolado que consulta `241` só no aplicado, dando `0/15`. É uma lacuna de teste na borda da regra existente. Sobrevivência na inteira [nao verificado]. `x_laco_c49_r.md:11` · `x_verif_c51_r.md:17` · `app/escala/models.py:17` · `app/ponto/motor_calculo_v2.py:2084`
4. **Pronto do construtor.** Diff só de testes, `juizes novos=0`, `padrao=fitness function`, casos e comandos reproduzíveis. Preservar M1–M10, ocupação posicional, independência, precedências e empates, as quatro bordas devidas e os aplicados já cobrados. Preservar template `10`, DNA `20 → 40` e R1 `460 → 440` no comparador e no CSV, além dos casos ORM `300/480`, `0 → consulta 480 → CSV 60` e praça `30 → 100` com motivo e contador. `CLAUDE.md:22` · `CLAUDE.md:58` · `app/docs/PLANO-PADROES.md:57` · `x_verif_c51_r.md:7` · `x_verif_c51_r.md:15` · `x_verif_c51_r.md:17`
5. **Critério literal do próximo verificador.** `Conte em “bloqueia N” uma vez por obrigação de código do construtor que falhe ou esteja ausente neste contrato, com caso e arquivo:linha. Registre cada recibo ausente como “PENDÊNCIA DA SESSÃO — <recibo> — <etapa>”, fora de N. Um recibo que demonstre falha de código conta pela obrigação violada.` Neste recorte, os dois escapes AST passam à fronteira documental, o caso dos `240` é **um** bloqueio de construção e os recibos ficam no checklist. Com a docstring, os controles locais e o RED dos `240` satisfeitos, a construção pode chegar a zero antes do pouso. `CLAUDE.md:193` · `x_verif_c51_r.md:5` · `x_verif_c51_r.md:9` · `x_verif_c51_r.md:11` · `x_verif_c51_r.md:17` [nao verificado]
6. **Sessão, antes de abrir construtor.** Conferir e aplicar a decisão, registrar o LAÇO #10 e apresentar os LAÇOS #4–#9. Conferir no vivo o corte de retomada, registrar `DESENHO ORACULO-E6-43-DEFEITOS` com lei aceita pelo B3, resposta, sítio e ID do aval, baixar congelamento e pergunta como `RESPONDIDA` e obter `AVAL-CONFERIDO` quando exigível. Despachar em vaga de **SOBRA** depois dessas condições. `CLAUDE.md:197` · `CLAUDE.md:204` · `app/docs/PROMPTS.md:3592` · `bin/disjuntor.py:155` · `bin/disjuntor.py:1019` · `app/docs/BACKLOG.md:9` · `app/docs/BACKLOG.md:1996` · `x_verif_c51_r.md:11`
7. **Corte a conferir.** A redução técnica cabe na lei vigente, sob L-117. Para retomar, o corte atribuído a `TUDO-ANDA-1012-1745` precisa levantar expressamente o QUATRO item 3 e decidir que o R1 entrega ao comparador o cálculo por **batidas + cadastro + regra**. Literal integral e conferência no vivo [nao verificado]. A cópia ainda traz o congelamento e a pergunta. Se faltar o corte no vivo, manter a obra congelada, registrar a falta específica no topo do RELATO e seguir a fila independente. `app/docs/LEIS.md:138` · `app/docs/PROMPTS.md:3658` · `app/docs/RELATO.md:1` · `app/docs/RELATO.md:24` · `x_laco_c49_r.md:16` · `CLAUDE.md:174`
8. **Sessão, na colheita focal.** Juntar SHA completo, Python, argv e labels efetivos, IDs dos 69 e explicação dos 24 a mais que os 45 métodos propostos. Identificar o skip com condição, motivo e efeito na cobertura. Juntar REDs iniciais M6/M7 e, por caso e switch aplicável, original verde e mutante isolado vermelho no ORM real, com asserção, esperado e observado. O recorte prova `00955bee7`, `rc=0`, `Ran 69`, `skipped=1`. O subteste `normais 240 / 210` é o skip identificável na seleção proposta. A identidade no job e a execução nominal das contraprovas ficam [nao verificado]. `x_recorte_c51.txt:1` · `x_verif_c51_r.md:9` · `x_verif_c51_r.md:19` · `app/core/tests/test_ambiente_do_run.py:52` · `app/ponto/tests/test_inventario_escala.py:483`
9. **Sessão, no pouso.** O ORACULO só pousa depois de comprovado o pouso de **PAR+INTERVALO+TOLERANCIA**, pelo `COMBOIO-PELA-REGRA-1012-2130`. Para o ORACULO, exigir inteira certificada no SHA de pouso, opus final novo com aprovação e `LEI-AKITA` completa no corpo do commit efetivo. Literal integral do 2130, pouso prévio e recibos finais [nao verificado]. `x_laco_c49_r.md:15` · `x_verif_c51_r.md:11` · `bin/pista_certifica.sh:6` · `app/docs/LEIS.md:147` · `CLAUDE.md:58`

As referências a c33/c39 vêm dos laudos fornecidos. A execução independente e o vínculo Git da candidata ficam [nao verificado]. `x_verif_c51_r.md:5` · `x_verif_c51_r.md:7` · `x_verif_c51_r.md:17`

## 11/12 15:52 · sessao 4b47fdf52f09 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: ligar o marco ao K10, fechar o POST web e reforçar os selos antes do pouso | onde: app/ponto/services/fechamento.py:1847

1. **Selo da lavra — faltando.** As duas portas exercitadas chamam a autoridade real. O selo confere os argumentos, a contagem, o campo `barrados_lavra` e o texto final. Ele pega a chamada duplicada por apelido de import local ou por `getattr` quando ambos resolvem o atributo espionado. Em sonda em memória, um apelido capturado antes do `patch.object` executou o corpo real uma segunda vez e o espião continuou contando uma. Também passa uma segunda derivação independente que produza a mesma frase para o único caso de holerite exercitado. Na trilha, `assertIn` aceita texto contraditório junto da frase correta. **Acréscimo exato:** observar a execução do corpo real mesmo por referência capturada antes do patch, acrescentar casos de TXT e marca externa, comparar a descrição inteira da trilha e adicionar uma contraprova que publique uma frase calculada na própria porta. `app/ponto/tests/test_contract_competencia_lavrada.py:95` · `app/ponto/tests/test_contract_competencia_lavrada.py:138` · `app/ponto/tests/test_contract_competencia_lavrada.py:165` · `app/ponto/management/commands/gerar_celulas.py:218` · `app/ponto/portas/celula.py:426` · `CLAUDE.md:11`

2. **Integração dos leitores e registro — faltando.** O laço mantém fechamento, fila, D3-cartório e FURO4 na mesma obra. `x_laco_f7_r.md:1` · `app/docs/BACKLOG.md:2504`

   - **Fechamento — faltando na origem.** `marcos_da_competencia` ainda deriva `paga` pelo holerite e o teste ainda exige o resultado antigo. `pre_fechamento` publica esse marco. O teste da 10 sem TXT prova regravação, mas a fixture não marca o pagamento externo. **Acréscimo exato:** ligar `paga` ao K10, manter `exportada` no K6 e testar marca isolada na 10 com regravação, desfazimento com K6 falso, holerite isolado com `paga=False` e K9 verdadeiro, e TXT vigente com os dois campos verdadeiros. Exercitar também a saída de `pre_fechamento` e o caminho genérico barrado na 09 em banco de teste. `app/ponto/services/fechamento.py:1845` · `app/ponto/tests/test_marco_da_competencia.py:69` · `app/folha/management/commands/pre_fechamento.py:69` · `app/ponto/tests/test_guarda_10_b.py:163` · `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:192`
   - **Fila — destino central feito, acesso faltando.** Tarefa, partição, badge, cobrança e lista do DP leem a decisão comum. Há cobertura de silêncio sem âncora e com âncora terminal, TXT e marca externa, além do GET e POST administrativos para `staff`, `admin_ti` e leitor recusado. O POST do PWA web ainda chama o escritor só com o veto de vitalidade. Pelo código, uma pergunta viva destinada ao admin ou ao DP pode chegar à gravação por essa entrada. A tela publicada para o silêncio sem cartão oferece encerrar, mas falta nela o acesso à cobrança individual previsto no corte. **Acréscimo exato:** pôr o veto comum na entrada de resposta do colaborador usada pelo HTML e pela API, com releitura sob Empresa → Colaborador, e testar recusa sem `RESPOSTA` gravada nas duas entradas. Expor a cobrança pela porta existente e testar seu efeito, inclusive no caso sem âncora. `app/chamados/services/tarefa_do_dia.py:396` · `app/chamados/services/pergunta_no_app.py:106` · `app/chamados/services/cobranca.py:45` · `app/chamados/services/fio.py:298` · `app/chamados/tests/test_competencia_paga_f7_fila.py:89` · `app/chamados/tests/test_competencia_paga_f7_fila.py:107` · `app/api/views.py:2612` · `app/chamados/views.py:1279` · `app/chamados/services/disputa_emissao.py:1550` · `app/templates/chamados/disputa_admin.html:16` · `app/docs/RELATO.md:5927`
   - **D3-cartório — veto na origem feito, prova faltando.** A porta toma Empresa antes da catraca e consulta K10 depois de C6, antes de `descarimbar`. O teste de ordem entra direto na porta e só confirma Empresa presente ao entrar na catraca. O teste chamado de julgamento começa em `perguntar_pela_celula`, abaixo de `julgar_colab`. **Acréscimo exato:** entrar por `julgar_colab`, observar as travas reais Empresa → Colaborador → Disputa → Pergunta e a sequência C6 → K10 → descarimbo. Asserir 0 descarimbos com TXT, 0 com marca isolada e 1 em aberta elegível. Matar a inversão de trava e a retirada do veto pela asserção correspondente. `app/chamados/services/relavra_via.py:231` · `app/chamados/services/relavra_via.py:248` · `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:85` · `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:142` · `app/ponto/services/cartorio.py:1171`
   - **FURO4 — casos previstos implementados, integridade da foto faltando.** Criação e aprovação têm testes de persistência e pauta única com apurado e entregue. A emissão guardada usa a foto e levanta para as causas que a conferência reconhece. Em sonda em memória, remover um bloco 8792 inteiro e deixar outra rubrica produziu uma foto aceita como **zero faltas**, mesmo com 1 de 3 linhas e hash divergente. **Acréscimo exato:** conferir a prova guardada na origem com `hash_do_txt` e a contagem registrada. Usar a mesma causa de indeterminação no aviso e levantar na emissão guardada. Acrescentar o caso de truncamento aos testes de criação, aprovação e emissão, com fixture sintética. `app/folha/export.py:795` · `app/folha/export.py:828` · `app/folha/models.py:205` · `app/folha/services/vigia_txt.py:308` · `app/folha/tests/test_competencia_ja_paga.py:271`
   - **K10 e escritor — núcleo feito.** A leitura singular delega à leitura em lote, que usa K6 e marca ativa por tripla. `marcar` e `desfazer` são a porta de escrita usada pelo admin e pela carga, com transação, trava, trilha estrita e selo. K9 consulta K10 e conserva a lavra individual. **Quem-mais-lê a fechar:** além do marco e do POST web, `_vivas_entre`, a costura terminal e o veto de reuso ainda consultam a projeção K6. Acrescentar casos de marca isolada e desfazimento nas decisões de competência aberta abrangidas pelo corte, preservando K6 onde a pergunta é entrega de TXT. K6, o comparador do TXT e a guarda da 09 conservam essa semântica pelo corte. O juiz e a matriz já constam no código. Faltam a frase literal em `CORTES.md` e a entrada no mapa gerado. `app/folha/services/competencia_paga.py:12` · `app/folha/services/competencia_paga.py:83` · `app/folha/services/competencia_paga.py:104` · `app/folha/admin.py:49` · `app/folha/management/commands/carregar_competencias_pagas.py:87` · `app/folha/tests/test_chokepoint_folha_gate.py:88` · `app/folha/export.py:721` · `app/chamados/models.py:391` · `app/chamados/services/fio.py:1064` · `app/chamados/services/fio.py:1649` · `app/folha/services/vigia_txt.py:244` · `app/docs/CORTES.md:426` · `app/core/juizes.py:365` · `app/core/contratos_estruturais.py:365` · `app/docs/MAPA-JUIZES.md:122` · `bin/tests/test_juiz_novo_tem_corte.sh:41` · `bin/tests/test_mapa_juizes.sh:45`

3. **Certificação de pouso — faltando.** O recibo F9 mostra 102 OK e 20 mutantes com `failures`, sem `errors` reportados. Os cinco erros de montagem da F8 desapareceram da candidata F9. O recibo só traz totais. A identidade do patch aplicado e a asserção que matou cada `mx` **[nao verificado]**. Falha no HEAD F7 pela asserção esperada **[nao verificado]**. **Acréscimo exato:** juntar, por caso, patch, teste, asserção e resultado na base, na candidata e no mutante, incluindo fechamento e D3, que ficaram fora dos 12 labels. `x_red_f8.txt:1` · `x_red_f9.txt:1` · `app/r.md:25` · `app/r.md:43` · `app/docs/PROMPTS.md:3225`

   - **Dublês e asserções.** O espião da lavra delega ao corpo real. O teste de emissão guardada fornece duas faltas atuais por dublê e compara as linhas retornadas com a foto de uma falta. O `except ValueError` do teste de ausência termina em asserção de conclusão e persistência. No delta de produção, a captura nova traduz `PermissionDenied` na gaveta em recusa de acesso. FURO4 tipa a causa no retorno e a emissão levanta diante dela. Saíram o selo AST da F7, a asserção textual de `colaborador_id` e a proibição de textos `exportad` em toda a porta. A prova comportamental recupera parte dessa cobertura nos caminhos exercitados. `app/ponto/tests/test_contract_competencia_lavrada.py:95` · `app/ponto/tests/test_contract_competencia_lavrada.py:138` · `app/ponto/tests/test_contract_competencia_lavrada.py:238` · `app/folha/tests/test_competencia_ja_paga.py:222` · `app/folha/tests/test_competencia_ja_paga.py:281` · `app/colaboradores/views.py:953` · `app/folha/export.py:828`
   - **Fixtures F9 — feito.** A descrição é literal e satisfaz o `full_clean`. `lavrado_em` recebe `_ts(D, 21)`, com data fixa e fuso da configuração, no relógio congelado da requisição. A gaveta usa cadastros criados no banco de teste. O CNPJ da fixture permite passar pelo filtro de empresas visíveis da tela. `app/ponto/tests/test_contract_competencia_lavrada.py:107` · `app/ponto/tests/test_contract_competencia_lavrada.py:118` · `app/escala/models.py:798` · `app/chamados/tests/test_competencia_paga_f7_fila.py:107` · `app/chamados/tests/test_e2_tarefa_do_dia.py:59` · `app/chamados/tests/test_e2_tarefa_do_dia.py:73` · `app/colaboradores/queries.py:78`
   - **Ainda impede o pouso.** Além da suíte inteira, do corte e mapa e do opus final, falta comprovar a vaga e os dois pontos da espinha na árvore de pouso. O DRY atual imprime só o total. Falta o primeiro mês confirmado e o quadro de triplas por empresa até 08/2026. A sombra precisa trazer saídas da cobrança e destinos, colaboradores que mudam de estado, lista DP por `pk`/`colNN`, estoque novo do admin por colaborador, dia e empresa, DIFF da 10 por colaborador e rubrica e igualdade dos hashes do gravado e do TXT da 09, só por leitura. Surpresa frente a 1.134 chamados ou 620 colaboradores exige **PAREI com a tabela**. Valores, hashes reais, vaga efetiva e parentesco Git da cópia **[nao verificado]**. `app/docs/BACKLOG.md:1996` · `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `app/chamados/models.py:364` · `app/chamados/services/fio.py:815` · `app/folha/management/commands/carregar_competencias_pagas.py:73` · `app/docs/PROMPTS.md:2970` · `app/ponto/services/fechamento.py:39`

## 11/12 15:52 · sessao 46c98d276ada · ORACULO-E6-43-DEFEITOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar o falso verde da catraca e juntar os recibos da sessão | onde: app/ponto/tests/test_oraculo_r1_c33.py:94

1. **Censo do piso, itens 1–3 do Contrato B. Item 1 feito, item 2 faltando, item 3 documentado em parte.** A lista fixa por arquivo e nome qualificado as **11 chamadas em sete sítios** (`1+1+1+1+1+5+1`) e uma ligação em cada um de `_regua_legal`, `regua_para` e `get_motor_cct`. O original e os controles locais passaram em 17 testes. Os controles cobrem remoção, duplicação, deslocamento com total preservado, troca de import, sombreamento, formatação e as cinco substituições indiretas nomeadas. A descoberta global, o diagnóstico da origem fora da fronteira e o perfil até o `join` ficam fora do escopo. `app/ponto/tests/test_oraculo_r1_c33.py:132` · `app/ponto/tests/test_oraculo_r1_c33.py:181` · `app/ponto/tests/test_oraculo_r1_c34.py:15` · `app/ponto/tests/test_oraculo_r1_c35.py:8` · `app/ponto/tests/test_oraculo_r1_c36.py:9` · `app/ponto/tests/test_oraculo_r1_c37.py:26` · `app/ponto/tests/test_oraculo_r1_c38.py:21` · `x_laco_c49_r.md:8` · `x_laco_c49_r.md:9` · `x_verif_c49_r.md:3`

   **Acréscimo exato.** Em `piso_art71`, trocar o retorno por `return escolher(piso_intervalo_art71)(previsto_min or 0)` e deixar a antiga chamada direta depois desse `return` deu **verde** na sonda em memória. Também deu verde importar `escala.models as modelos`, sobrescrever `modelos.piso_intervalo_art71` e chamar o atributo sobrescrito. A catraca conta o nó inalcançável e só verifica o vínculo do nome na raiz do atributo. Acrescentar os dois controles à entrada normal da catraca, exigindo `esperado=1 observado=0` em `piso_art71`. Excluir chamadas após retorno incondicional ou em `if False` e invalidar a ligação por atributo quando houver sobrescrita explícita do próprio membro antes da chamada. Registrar na docstring que a contagem se restringe aos corpos listados e exclui a inicialização do módulo e apelidos criados por atribuição. `app/ponto/calculador/regras.py:673` · `app/ponto/tests/test_oraculo_r1_c33.py:3` · `app/ponto/tests/test_oraculo_r1_c33.py:35` · `app/ponto/tests/test_oraculo_r1_c33.py:76` · `app/ponto/tests/test_oraculo_r1_c33.py:94` · `app/ponto/tests/test_oraculo_r1_c38.py:21`

2. **Bateria e recibo focal, itens 4–7. Itens 4–5 feitos no código. Item 6 feito quanto ao delta e à reprodução, com aceite ORM pendente no item 7 da sessão.** A c39 fixa template `10`, varia DNA `20 → 40` e exige `460 → 440` no comparador e no CSV comparado. DNA `20` mantém `460` no comparador com espelho vazio ou `123`. Aos `361`, exige devido e aplicado `60` nos dois switches. Permanecem M1–M7, previsto `300` com bruto `480`, previsto `0` com consulta `480` e CSV `60`, praça `30 → 100` com motivo e contador, quatro bordas devidas, aplicado `15` aos `241/360`, precedências, empates e controles `35`, `45` e `20 → 30`. Os sete blobs conferidos coincidem com as pós-imagens do patch, todo em testes, com zero juízes novos. O vínculo Git com o commit completo fica [nao verificado]. `app/ponto/tests/test_oraculo_r1_c39.py:265` · `app/ponto/tests/test_oraculo_r1_c39.py:278` · `app/ponto/tests/test_oraculo_r1_c39.py:299` · `app/ponto/tests/test_oraculo_r1_c39.py:360` · `app/ponto/tests/test_oraculo_r1_c39.py:375` · `app/ponto/tests/test_oraculo_r1_c39.py:398` · `app/ponto/tests/test_oraculo_r1_c39.py:431` · `app/ponto/tests/test_oraculo_r1_c39.py:456` · `diff_c49_c51.patch:1` · `x_laco_c49_r.md:10`

   **Acréscimo exato da sessão.** O recorte fornecido mostra `00955bee7`, `rc=0`, `Ran 69`, `skipped=1`. A seleção proposta declara **45 métodos**. Juntar o recibo do job com SHA completo, Python, argv e labels efetivos, os IDs dos 69 para explicar a diferença de 24 e a linha nominal do skip. Juntar os REDs iniciais de M6/M7 e, por caso e switch aplicável, o original verde e o mutante isolado no ORM, com asserção, esperado e observado. O código contém essas contraprovas, mas o recibo agregado deixa sua execução nominal [nao verificado]. `x_red_c51.txt:1` · `app/core/tests/test_ambiente_do_run.py:52` · `app/ponto/tests/test_oraculo_r1_c39.py:231` · `app/ponto/tests/test_oraculo_r1_bateria.py:41` · `x_laco_c49_r.md:13`

3. **Liberação e pouso, itens 8–10. Fora do escopo do construtor e pendente da sessão.** O literal fornecido autoriza a retomada e decide a fonte do R1. A cópia ainda traz o congelamento no topo e a pergunta de desenho aberta. Além da inteira e do opus final, falta comprovar a conferência do aval no vivo, o registro `DESENHO ORACULO-E6-43-DEFEITOS` com lei, resposta, sítio e ID aceitos pelo B3, a baixa `RESPONDIDA`, os laços #4–#9 e `AVAL-CONFERIDO` se exigível. Para o pouso, juntar a prova do comboio **PAR+INTERVALO+TOLERANCIA** pousado primeiro, a certificação da inteira no SHA de pouso e o selo `LEI-AKITA` completo no corpo do commit efetivo. Esses recibos ficam [nao verificado]. `x_tudo_anda.txt:1` · `app/docs/RELATO.md:1` · `app/docs/RELATO.md:24` · `x_laco_c49_r.md:14` · `x_laco_c49_r.md:15` · `CLAUDE.md:59` · `bin/pista_certifica.sh:6`

**Oitavo sítio.** A catraca ficou verde com uma oitava função no próprio `regras.py`, tanto com `from escala.models import piso_intervalo_art71 as oficial` quanto com `modelos.piso_intervalo_art71(...)`. Um oitavo arquivo sequer é lido. Dentro de `piso_art71`, as mesmas formas de import direto e atributo deram RED `1 → 2` quando adicionadas à chamada original. Um apelido criado por mera atribuição ficou verde mesmo dentro do sítio. A docstring explicita a exclusão dos outros arquivos e funções e das cinco formas do corte. A existência de outro leitor indireto vivo na candidata fica [nao verificado]. `app/ponto/tests/test_oraculo_r1_c33.py:3` · `app/ponto/tests/test_oraculo_r1_c33.py:49` · `app/ponto/tests/test_oraculo_r1_c33.py:94` · `app/ponto/tests/test_oraculo_r1_c33.py:151` · `app/ponto/tests/test_oraculo_r1_c36.py:16`

**TUDO-ANDA (1) e origem dos esperados.** Nenhum teste novo usa cálculo do espelho como gabarito. A c39 substitui `espelho_do_colab` por resposta sintética e observa o comparador real. Os números `460/440` vêm das batidas de `480` min menos `20/40` do DNA, pela L-020, L-032 e pelo caso da bateria de pausa por duração. As bordas vêm da regra do art. 71. `30/100` vêm da fixture e a seleção da praça vem da L-034/O211. `35/45/20` são estímulos controlados. Para os rótulos de todos os empates entre valores iguais de cadastro, CCT e legal, a fonte escrita independente fica [nao verificado]. `x_tudo_anda.txt:1` · `app/ponto/tests/test_oraculo_r1_c39.py:169` · `app/ponto/tests/test_oraculo_r1_c39.py:202` · `app/ponto/tests/test_oraculo_r1_c39.py:398` · `app/ponto/tests/test_oraculo_r1_c39.py:431` · `app/ponto/tests/test_oraculo_r1_bateria.py:132` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:80` · `app/docs/BACKLOG.md:1386` · `app/escala/models.py:6`

**Mutante sobrevivente.** M8, M9 e M10 têm asserções específicas. Um vizinho de M9 sobrevive à matriz c39: consultar `241` no aplicado quando o previsto for exatamente `240`. A sonda isolada deu devido/aplicado `0/15`, contra `0/0` no original. A matriz usa `mutante=None` aos `240` e pula a asserção do aplicado. `test_quatro_bordas_do_art71_nos_dois_estados_do_switch` deveria exigir aplicado `{'0'}` também aos `240` nos dois switches. O Contrato B exige nessa borda apenas o devido. Sobrevivência na inteira [nao verificado]. `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/tests/test_oraculo_r1_c39.py:375` · `app/ponto/tests/test_oraculo_r1_c39.py:418` · `app/ponto/tests/test_oraculo_r1_c39.py:429` · `x_laco_c49_r.md:11`

**Skip, regressões e isolamento.** Na seleção proposta, o skip identificável é o **subteste** `campo='normais 240 / 210'` de `InventarioEscalaTest.test_ESC_15_quatro_horas_e_saida_antecipada`. A chamada a `sem_campo` é incondicional e aponta para `NORMAIS-PONTO`. As verificações de previsto `240`, piso `0` e saída antecipada vêm depois e seguem no método. A identidade no job efetivo fica [nao verificado]. `app/ponto/tests/test_inventario_escala.py:175` · `app/ponto/tests/test_inventario_escala.py:473` · `app/ponto/tests/test_inventario_escala.py:483` · `app/docs/FILA.md:50` · `x_red_c51.txt:1`

O delta remove as asserções do censo amplo em c34–c38, incluindo descoberta transitiva, estrelas, ciclos, diagnóstico na origem e delegação assíncrona. O corte documenta essa redução. A publicação de `560`, a ocupação posicional e o selo de independência foram preservados. No delta, os testes executados usam datas fixas, fontes em memória ou fixtures do banco de teste. Não encontrei dependência nova de relógio solto, thread sem `join`, dado de produção, `except` que engula erro ou fallback de cálculo. `_mutar` restaura o código em `finally`. A história anterior à base c49 fica [nao verificado]. `diff_c49_c51.patch:1` · `x_laco_c49_r.md:9` · `app/ponto/tests/test_oraculo_r1_c34.py:34` · `app/ponto/tests/test_oraculo_r1_c33.py:161` · `app/ponto/tests/test_oraculo_r1_independencia.py:190` · `app/ponto/tests/test_oraculo_r1_c23.py:16` · `app/ponto/tests/test_oraculo_r1_c39.py:51` · `app/ponto/tests/test_oraculo_r1_c39.py:82` · `app/ponto/tests/test_oraculo_r1_c39.py:147`

## 11/12 15:50 · sessao 51eeece7eab6 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Entreguei a c12 e o [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:1). O lote direto retém o beco até a quitação granular. O Resolver registra `0` quando a colisão gera um carimbo terminal sem plantio. [Lote direto](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/materializacao.py:2496) · [Contagem do Resolver](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:899)

Os 76 testes sem banco passaram. Os três mutantes falharam por asserção de negócio ao remover a retenção do lote, restringir a retenção da validação a `hora` e restaurar a contagem pelo carimbo no Resolver. O selo da âncora já passava na c11 e falhou com o mutante. [RED-CERTO e diffs](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:10) [nao verificado]

A bateria Django e a suíte inteira ficam [nao verificado]. O comando para o Code está no [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:30). [nao verificado]

## 11/12 15:49 · sessao aa19f1981bf4 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado 1 | proximo: p14 corrige o DNA vazio do caso 7 e certifica os casos 10 e 14, com I 0/0 no 14 | onde: app/ponto/motor_calculo_v2.py:2148

## Decisão sobre o caso 14

**DECIDIDO PELA LEI — opção 2, contestável.** O gabarito da **PAR-PELO-TURNO é I 0/0**. O corte 1525 define a entrega do caso 14 como par fechado e sinalizado, com **C9 540/480**. O V6 preserva a jornada inteira e manda sinalizar o excesso sobre o teto diário. O contrato E3 fornece a régua vigente do intervalo, e o corte 2130 condiciona a indenização à flag. [x_aval_1525.txt:1] [app/docs/BACKLOG.md:2150] [app/docs/PROMPTS.md:153,2852] [x_aval_2130.txt:1]

- **Devido na régua vigente: 0 min.** Os marcos `20–00` dão 240 min previstos. Sem pausa cadastrada, a conta é `max(0, piso_art71(240)) = 0`. A sonda em memória dos corpos da cópia devolveu **0** tanto em `_intra_minima` quanto em `Regua.minimo_de_intervalo`, mesmo recebendo bruto 540. Com previsto zero, ambos devolveram **60** para esse bruto. No caminho mensal do contínuo deste caso, a base até o marco é 240 e a guarda `duracao > 360` mantém o suprimido em zero antes da chamada a `_intra_minima`. [app/escala/utils.py:2429–2437] [app/ponto/juiz_batida.py:169–180] [app/escala/models.py:6–21] [app/ponto/motor_calculo_v2.py:2129–2155,3129–3160] [app/ponto/calculador/periodo.py:195–208]
- **Indenizado no contrato do comboio: 0 min.** L-031 e o corte 2130 dão essa decisão à flag `intervalo_indenizavel`, falsa na figura. L-032 dá ao cadastro o desconto da pausa pré-assinalada. L-085 fixa o dia do turno, L-088 rege a pendência de marco, e L-097(b) conserva trabalho e noturno da cauda e classifica sua HE. O C9 sinaliza o par para conferência. [x_matriz_r.md:43] [app/docs/LEIS.md:79–80,115,117,120] [app/docs/PROMPTS.md:3618,3667] [x_aval_2130.txt:1]
- **Os 60 min da matriz correspondem ao piso sobre o trabalho efetivo.** Aplicado aos 540 min contínuos da figura, o art. 71, na leitura do enunciado e pela tabela da cópia, dá `piso_art71(540) = 60`. A revisão dessa base fica com a **INTERVALO**, na raia do comboio **INTERVALO-PRE-ASSINALADO-CONTRATO**. O 1525 remete o caso 12 a essa obra e a lacuna de atribuição do caso 15 à INTERVALO. Para a revisão do devido no 14, os sítios são `MotorBase._intra_minima`, `Regua.minimo_de_intervalo` e a guarda de supressão em `Motor12x36.calcular_periodo`. A releitura preserva a indenização já escrita para o C9. [x_matriz_r.md:43–44] [x_aval_1525.txt:1] [app/docs/BACKLOG.md:2863] [app/escala/models.py:6–21] [app/ponto/motor_calculo_v2.py:2129–2155,3129–3171] [app/ponto/calculador/periodo.py:195–208,755–774] [nao verificado]

A p14 pode seguir com a lei escrita e **zero perguntas de lei da PAR**. A remessa à INTERVALO registra a diferença entre 60 pelo par efetivo e 0 pela régua vigente. Uma eventual mudança de base segue o rito da obra dona e a L-117. [CLAUDE.md:170–184] [app/docs/LEIS.md:136,138] [x_aval_1525.txt:1]

## Brief da p14

| Caso | Construção e aceite |
|---|---|
| **7 — órfã na folga** | Corrigir o repasse em `_carregar_dias_das_batidas`, onde `dna or None` perde o mapa vazio já carregado. O pareador já distingue `{}` de `None`. Pela porta de histórico, provar `D 06:00:29 S` em **D**, órfã e dia em aberto, tanto com DNA de D e véspera de folga quanto com as duas células em folga e mapa vazio. O controle 6, com véspera trabalhada `18–06`, deve dar **D−1**. Nos três controles, nenhum par fechado e nenhum total de rubrica. [app/escala/utils.py:85–109] [app/ponto/turnos.py:253–266,280–292,1262–1267,1998–2010,3270–3277] [app/ponto/adaptador_motor.py:61–71] [app/docs/PROMPTS.md:1492] [x_matriz_r.md:35–36] |
| **10 — cauda do Partido** | Reusar e rodar os testes presentes na cópia. Dois blocos em **D**, **300 + 283 = 583** trabalhados, noturno **403 / 3224÷7**, HE **0/0**, I **180/0**, F/A **0/0**. No segundo bloco, **240** de base e **43** pendentes. No controle D1, **11** trabalhados, base **0**, **11** pendentes. Os testes existentes já cobram a geometria, a base e as pendências. O efeito da decisão de intervalo sobre o caso 10 é zero. [x_matriz_r.md:39] [app/ponto/tests/test_par_pelo_turno_p5.py:10–65] [app/ponto/motor_calculo_v2.py:3279–3295] [app/docs/LEIS.md:79–83,115,117] | [nao verificado]
| **14 — C9 no contínuo noturno** | Exercitar o mensal com vínculo 6×1, marco `20–00`, janela ativa, flag falsa e sem autorização. `20E +1 05S` fecha um par em **D**, com **T 540**, **N 420/480**, **HE 0/0**, **F/A 0/0**, **C9 540/480** e **300 min** de cauda em conferência. **I 0/0** no brief. No mensal, provar desconto e indenização zero e registrar o devido pela conta da régua, pois `DiaPago` publica a indenização e o conjunto de rubricas não tem campo de devido. Conferir o mesmo par e dia no motor, em Cadastro x Realidade, na Gestão de HE e na lavra. Reusar os testes existentes e cobrir as bordas: **480 exatos** fecham sem C9, **acima de 26 h** deixa entrada aberta e saída órfã, e **saída retratada** deixa entrada aberta sem C9. [x_matriz_r.md:43] [app/ponto/tests/test_par_pelo_turno_p1.py:128–152,178–198] [app/ponto/turnos.py:351,1405–1413,1524–1539] [app/ponto/motor_calculo_v2.py:1599–1619,2022–2038,2820–2831,3129–3182] [app/ponto/services/dia_pago.py:34–46,207–220] | [nao verificado]

### Trava de regressão

| Caso | Resultado a preservar, em minutos |
|---|---|
| **1** | D, T **240**, HE **0/0**, N **0/0**, I **0/0**, F/A **0/0**. [x_matriz_r.md:30] |
| **2** | D, T **240**, HE **0/0**, N **240 / 1920÷7**, I **0/0**, F/A **0/0**. [x_matriz_r.md:31] |
| **3** | D, dois blocos, T **480**, HE **0/0**, I **180/0**, F/A **0/0**. [x_matriz_r.md:32] |
| **4** | D, dois blocos, T **540**, HE **0/0**, N **360 / 2880÷7**, I **180/0**, F/A **0/0**. [x_matriz_r.md:33] |
| **5** | D, T **660**, HE **0/0**, N **360 / 2880÷7**, I **60/0**. [x_matriz_r.md:34] |
| **6** | **D−1**, órfã e dia em aberto, nenhum par fechado nem total de rubrica. [x_matriz_r.md:35] |
| **8** | D, **0 min creditáveis** para o par de 30 s e dia em aberto, sem total de rubrica. [x_matriz_r.md:37] |
| **9** | D, T **240**, HE50 **0**, HE100 **240 de feriado**, N **0/0**, I **0/0**, F/A **0/0**. [x_matriz_r.md:38] |
| **11** | D, T **540**, HE **60/0**, N **0/0**, I **60/0**, F/A **0/0**. [x_matriz_r.md:40] |

**`!` e zonas invioláveis.** O motor é zona inviolável e o `!` PAR do comboio já cobre eventual ajuste de C9 dentro do escopo da obra. O caso 7 tem ponto de cura em `turnos.py` e a decisão **I 0/0** dispensa alteração da régua pelo `!` PAR. O brief exige **zero juízes novos**, um escritor de `PeriodoCalculo.c9`, o dia vindo do juiz e `não sei` quando ele faltar. Preserve `GUARDA_COMPETENCIA`, o universo de batidas apuráveis e o banco semanal conforme o corte. Qualquer desvio das invariantes volta ao chat. [CLAUDE.md:118–140,170–173] [app/docs/PROMPTS.md:3634,3667] [app/ponto/turnos.py:3043,3270–3277] [app/ponto/motor_calculo_v2.py:2820–2831] [x_aval_2130.txt:1]

**Aceite.** Evidenciar o RED do caso 7 pela porta do histórico, rodar o recorte Django de 6/7, 10/D1 e 14 com os negativos, rodar as nove travas e a bateria L-114. Antes do pouso, conferir mutantes, verificação Codex, DIFF sombra comp 11 e Opus final. Identidade Git da cópia, execução Django, persistência, bateria, DIFF, Opus e produção [nao verificado]. [CLAUDE.md:22–23,154–161] [app/docs/LEIS.md:154] [x_aval_1525.txt:1] [x_aval_2130.txt:1] [nao verificado]

## CENSO

leitores:

- **DNA e dia da órfã** — `_turnos_do_colab_puro` passa o mapa a `parear_turnos`; `_vespera` entrega a véspera a `_data_do_turno`. Histórico e projeção por PK leem `Turno.data_turno`. [app/ponto/turnos.py:253–266,1220–1229,1262–1267,1998–2010,3156–3165,3274–3277]
- **Par, C9 e destino** — o mensal lê o `Turno` julgado; Cadastro x Realidade lê a projeção do C9; Gestão de HE lê as pendências no dia julgado; a releitura lê o C9; fechamento e `DiaPago` consomem o mapa do motor. [app/ponto/motor_calculo_v2.py:2640–2653,2817–2831] [app/ponto/turnos.py:176–181] [app/ponto/services/teto_na_lista.py:51–60] [app/ponto/janela_he.py:220–230] [app/ponto/calculador/periodo.py:755–788] [app/ponto/services/fechamento.py:1435–1452] [app/ponto/services/dia_pago.py:207–220]
- **Intervalo** — `intervalo_cadastrado` lê janela ou duração, `periodos_do_dia` expõe a flag, e `_intra_minima` e `Regua.minimo_de_intervalo` leem o previsto para o piso. [app/ponto/juiz_batida.py:136–180,425–432] [app/ponto/motor_calculo_v2.py:2129–2155] [app/ponto/calculador/periodo.py:195–208]

escritores:

- **Dia e sinal** — `_mk` materializa o dia do juiz no `Turno`; `parear_turnos` carimba o `Turno.c9`; `MotorBase.calcular_mes` escreve `PeriodoCalculo.c9` em um sítio e publica o mapa `ResultadoMes.dia_da_jornada`. [app/ponto/turnos.py:280–292,1524–1539] [app/ponto/motor_calculo_v2.py:2820–2831,3086–3091]
- **Minutos e conferência** — os motores escrevem trabalho e noturno; `_declarar_pendencia` publica a ponta, `_escrever_base_da_he` grava a base, e `_reter_he_do_c9` zera a HE automática. O contínuo escreve o suprimido no seu ramo e a releitura só reescreve a indenização do par comum. `dia_pago.lavrar` agrega e grava `DiaPago`. [app/ponto/motor_calculo_v2.py:1599–1619,1636–1640,2046–2056,3163–3182,3279–3295] [app/ponto/calculador/periodo.py:765–774] [app/ponto/services/dia_pago.py:207–220,379–395]

DECISOES:

- **7** — preservar `{}` desde a carga. **10** — certificar o comportamento e os testes presentes na cópia. **14** — **I 0/0** na PAR, com a revisão do devido remetida à INTERVALO. **1–6, 8, 9, 11** — trava integral. **12/15** — INTERVALO. **13** — TOLERÂNCIA. [app/ponto/turnos.py:1262–1267,3270–3277] [app/ponto/tests/test_par_pelo_turno_p5.py:10–65] [app/docs/PROMPTS.md:153] [app/ponto/motor_calculo_v2.py:2148–2155] [x_aval_1525.txt:1] [x_aval_2130.txt:1] [nao verificado]

perguntas de lei: 0

## 11/12 15:45 · sessao fb102cbbc1de · PAR-PELO-TURNO · construtor · origem=Code

**RESUMO: achado 1.** Parei no caso 14. A matriz pede **60 minutos de intervalo devido**. Com **240 minutos previstos** e sem pausa declarada, a régua da cópia dá `max(0, piso(240)) = 0`. Aplicar o piso aos **540 minutos do par** dá 60. A sonda em memória confirmou as duas contas. [MotorBase._intra_minima](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/motor_calculo_v2.py:2148) · [Piso do intervalo](/home/ronald/wt-codex-par-pelo-turno-075322/app/escala/models.py:6)

O único arquivo escrito foi [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1). O valor **60/0** da matriz foi preservado. Ficou pendente decidir se os 60 devidos vêm do par bruto ou de uma pausa declarada no cadastro. REDs, mutantes e trava de regressão [nao verificado].

## 11/12 15:40 · sessao df522acf9b6a · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir e selar a quitação do lote direto em autocommit | onde: app/chamados/services/materializacao.py:2525

### 1. Os dois bloqueios do c10

**(a) Resolvido na validação direta. Ainda falha no lote chamado diretamente.** A validação direta retém os callbacks do beco da própria disputa até a quitação. A hora avulsa contribui `1`, o par confirmado contribui `2` e a âncora recusada contribui `0`. O `TransactionTestCase` com pai resolvido exige autocommit ativo, uma batida vinculada e resolução granular com `1`. O selo em memória compara também o total do recibo com a resolução persistida. `app/chamados/services/validacao.py:720–741,798–799,874–907` · `app/chamados/signals.py:242–255` · `app/chamados/tests/test_a27_recusa_com_dono.py:334–356` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:701–712`

**Bloqueio remanescente.** Na chamada direta ao lote, o commit de cada pergunta pode liberar o beco antes da quitação. Se o pai está resolvido e C7 autoriza o fechamento, o beco grava `HX-BECO` e a quitação encontra a disputa fechada. Adaptei o selo em memória para chamar o lote diretamente e reproduzi `materializadas=1`, `disputa_fechada=True` e resolução `HX-BECO`. O teste Django do lote direto cobre a recusa com total `0` e permite o beco primeiro no dia trancado. O caso positivo do lote direto em Django fica [nao verificado]. `app/chamados/services/materializacao.py:2305–2325,2493–2532` · `app/chamados/services/becos.py:25–35,56–61` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:617–662` · `app/chamados/tests/test_a27_recusa_com_dono.py:358–419`

**(b) Resolvido no contador do lote.** A releitura sob trava pula a pergunta já materializada com contribuição zero. A unidade devolve o total do próprio plantio após o carimbo da principal, incluindo a irmã quando o par grava. O selo de terceiro exige zero chamadas de plantio e `0` no recibo e na quitação. Os controles sem colisão exigem `1` para hora avulsa e âncora, `2` para âncora mais lote e `2` para o par plantado pelo lote. A reprodução com duas conexões reais fica [nao verificado]. `app/chamados/services/materializacao.py:1616–1632,1789–1790,2254–2262,2497–2516` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:733–761` · `app/chamados/tests/test_a27_recusa_com_dono.py:250–325` · `app/chamados/tests/test_bug_par_projetado.py:157–166`

### 2. Contrato do carimbo

**Cumprido nos casos selados.** A recusa relê a célula e chama `PerguntaDisputa.carimbar` com autor e lavra estrita. O escritor exige `is True` da lâmpada do próprio marco, recusa `False` e `None` e veda `fato_ocupado` pela porta de identidade. A ocorrência depende de carimbo aceito ou mudança real do motivo. O A8 repete a recusa e exige uma única ocorrência com autor. A quitação e o beco passam o texto a `DisputaSupervisao.fechar`, que persiste a resolução junto do fechamento. `app/chamados/services/materializacao.py:1934–1947,2319–2324` · `app/chamados/models.py:3683–3697,3810–3811,2323–2334` · `app/chamados/services/becos.py:59–61` · `app/chamados/tests/test_selo_a8_autor.py:59–79` · `app/chamados/tests/test_a27_recusa_com_dono.py:58–79,102–121`

A falha da colisão restaura a instância após o rollback da recusa e sobe pelo plantio. Os testes do par exigem a mesma exceção, a foto restaurada da irmã e o estado anterior de perguntas, atos, ocorrências e batidas. O `True` do A8 entra pela porta da recusa com motivo de colisão fornecido pelo teste. A combinação de lâmpada `True` com colisão produzida pelo registrador real fica [nao verificado]. `app/chamados/services/materializacao.py:1915–1932,2263–2283` · `app/chamados/veredito_lavrado.py:273–282` · `app/chamados/tests/test_bug_par_projetado.py:1087–1114` · `app/chamados/tests/test_selo_a8_autor.py:59–69`

### 3. Escopo e tratamento de erros

O diff acumulado fornecido deixa D1, leitores D2, D3 e `vigia_fio` fora. A mudança transversal é a ordem do callback para validações diretas em geral, inclusive sem colisão. O c11 acrescenta `try/finally` para liberar os callbacks retidos. No acumulado, o tratamento marcado relança a falha de colisão, e a lavra estrita relança antes do fallback legado. O código reutiliza a lâmpada existente e C7. Os blobs alterados conferem com os índices dos patches. A identidade Git integral e o delta em `app/docs` ficam [nao verificado], pois a cópia veio sem `.git` e o diff acumulado exclui `app/docs`. `diff_c11.patch:1` · `diff_c11_so.patch:1` · `app/chamados/services/validacao.py:720–732,798–799` · `app/chamados/services/materializacao.py:2263–2272,2304–2325` · `app/chamados/models.py:3692–3697` · `app/chamados/veredito_lavrado.py:273–282`

### 4. Chamadores e defaults

Regularizar, Fio e backfill entram diretamente no lote. O `0` inicial é correto para eles. A validação direta passa sua contribuição explícita e exclui por PK a âncora já tentada. O defeito de autocommit dos chamadores diretos está na ordem do callback. `models.py` reexporta a porta. `app/chamados/services/acoes_disputa.py:146–150` · `app/chamados/services/fio.py:941–945` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:233–235` · `app/chamados/services/validacao.py:874–886,907` · `app/chamados/services/materializacao.py:2448–2449,2522–2525` · `app/chamados/models.py:5422`

A irmã e o passivo consomem o retorno da unidade por veracidade. O passivo conta a irmã na releitura do próprio grupo e passa seu total por disputa. O Resolver usa `somente_pergunta=True` e quita dentro do `atomic`. Nesse caminho, a contagem ainda vem do campo `materializada_em` e do par. Portanto, um carimbo terminal com plantio `0` pode contribuir `1` à resolução do Resolver. A reprodução pela porta do Resolver fica [nao verificado]. `app/chamados/services/materializacao.py:1985–1996,2204–2205,2282–2289` · `app/chamados/services/passivo_validado.py:476–483,609–625` · `app/ponto/services/veredito_celula.py:310–314` · `app/chamados/services/validacao.py:895–898`

### 5. Mutantes e certificação

Rodei **73 testes sem banco**, todos verdes na candidata. No módulo D2, M1, M2 e M3 deram uma falha de regra cada, com zero erros. M1 preservou o recibo `1` e perdeu a resolução granular para `HX-BECO`. M2 contou `1` apesar de zero chamadas de plantio. M3 tentou o mesmo PK duas vezes com `DATA_EM_DISPUTA`. O recorte com banco registra **159 OK** e **2, 3 e 1 falhas** nos mutantes. A atribuição das falhas adicionais desse recorte fica [nao verificado]. `app/r.md:19–25` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:697–712,727–761` · `x_red_c11.txt:1–4`

**Sobrevivente relevante.** Retive o callback apenas para `tipo_resposta='hora'` e os 73 testes sem banco continuaram verdes. Ao reaplicar o selo de pai resolvido a uma âncora `data_hora` bem-sucedida, a candidata gravou o total `1` e o mutante gravou `HX-BECO` com o mesmo recibo `1`. O resultado desse mutante no recorte Django, a suíte inteira na árvore exata e a incidência em produção ficam [nao verificado]. `app/chamados/services/validacao.py:798,874–886` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:701–728` · `app/chamados/tests/test_a27_recusa_com_dono.py:250–265,334–356` · `CLAUDE.md:158–159`

## 11/12 15:35 · sessao 40f214057a95 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o recorte Django e os mutantes, depois passar ao opus | onde: app/config/settings/ci.py:6

A guarda usa o dia civil local do carimbo mais recente entre `feito_em` e `cancelado_em`. Com cancelamento em 08/11 e baixa em 10/11, o fato de 09/11 preservou o fechamento com zero trilhas. O fato de 11/11 reabriu a mesma PK com uma trilha. O teste também confirmou zero trilhas para um fato de 08/11 quando o cancelamento foi gravado às 02h30 UTC de 09/11. `app/pautas/services.py:307` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:16` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:37` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:55`

Antes da cura, a c10 falhou em memória com `1 != 0` na asserção de zero trilhas para 09/11. Depois da cura, passaram em memória os três testes de `pautas` e os cinco de releitura de `chamados`. Os 20 testes de integração de `chamados` ficaram pendentes. O recorte Django completo e a certificação ficam com o Code. [Relatório e mensagem de commit](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-092400/app/r.md:11) [nao verificado]

**m1** dá prioridade ao cancelamento. A asserção `self.assertEqual(trilhas.count(), 0, ...)` do caso de 09/11 falhou com `1 != 0`. `app/pautas/services.py:307` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:71`

```diff
-    fechamento = max((carimbo for carimbo in (pauta.feito_em, pauta.cancelado_em)
-                      if carimbo is not None), default=None)
+    fechamento = pauta.cancelado_em or pauta.feito_em
```

**m2** libera a igualdade quando há cancelamento. A asserção `self.assertEqual(trilhas.count(), 0, ...)` do caso de 08/11 falhou com `1 != 0`. `app/pautas/services.py:309` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:37`

```diff
-    if fechamento is None or dia <= timezone.localdate(fechamento):
+    if (fechamento is None or dia < timezone.localdate(fechamento)
+            or (dia == timezone.localdate(fechamento) and pauta.cancelado_em is None)):
```

**m3** troca `<=` por `<`. A mesma asserção de zero trilhas do caso de 08/11 falhou com `1 != 0`. `app/pautas/services.py:309` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:37`

```diff
-    if fechamento is None or dia <= timezone.localdate(fechamento):
+    if fechamento is None or dia < timezone.localdate(fechamento):
```

## 11/12 15:29 · sessao 469b8edd8683 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: rodar o recorte ORM e conferir os REDs isolados na sessão | onde: app/ponto/tests/test_oraculo_r1_c39.py:13

A c51 substituiu o censo antigo pela catraca AST local. A lista fixa as **11 chamadas em sete sítios** e as **três ligações da composição**, por arquivo e nome qualificado. Os controles de c34 e c35 usam a catraca nova. A docstring `NAO VARRE` registra as cinco formas fora da descoberta e o limite da prova sobre publicações opacas. `app/ponto/tests/test_oraculo_r1_c33.py:3` · `app/ponto/tests/test_oraculo_r1_c33.py:132` · `app/ponto/tests/test_oraculo_r1_c34.py:15` · `app/ponto/tests/test_oraculo_r1_c35.py:8`

O diff se restringe a c33–c38, com `juizes novos=0` e `git diff --check` limpo. O conteúdo de `r.md` segue nesta resposta por causa do censo fechado. A c39 da base já contém as provas de DNA e de 361 minutos, além de M1–M7, precedências, empates e controles `35`, `45` e `20 → 30`. `app/ponto/tests/test_oraculo_r1_c33.py:151` · `app/ponto/tests/test_oraculo_r1_c38.py:20` · `app/ponto/tests/test_oraculo_r1_c39.py:265` · `app/ponto/tests/test_oraculo_r1_c39.py:375` · `app/ponto/tests/test_oraculo_r1_c39.py:398` · `app/ponto/tests/test_oraculo_r1_c39.py:431` · `app/ponto/tests/test_oraculo_r1_c39.py:456`

### Execução

- **17 testes passaram** com Python 3.12.3 e `unittest`, incluindo a catraca no fonte original e os quatro testes de independência. `app/ponto/tests/test_oraculo_r1_c33.py:181` · `app/ponto/tests/test_oraculo_r1_independencia.py:180`
- **15 testes passaram em uma execução diagnóstica** com `timezone` e `BaseCommand` substituídos em memória para os imports. Foram a ocupação posicional, o CSV de 560 da c34 e 13 casos da bateria. `app/ponto/tests/test_oraculo_r1_c33.py:161` · `app/ponto/tests/test_oraculo_r1_c34.py:34` · `app/ponto/tests/test_oraculo_r1_bateria.py:41`
- **13 testes ficaram sem execução concluída**, por falta de módulos do Django. São os dez da c39, a projeção crua da bateria e os dois métodos leitores de escala. Os resultados do ORM e a certificação do recorte [nao verificado]. `app/ponto/tests/test_oraculo_r1_c39.py:13` · `app/ponto/tests/test_oraculo_r1_bateria.py:268` · `app/escala/tests/test_w6x1_horario_por_dia.py:18` · `app/ponto/tests/test_inventario_escala.py:6`
- Na sonda com o comando e o comparador da cópia, usando as portas externas em memória da c23, DNA `20 → 40` deu `460 → 440` no comparador e no CSV. Com DNA `20`, o espelho vazio e o espelho `123` deram `460` no comparador. M8 deu `470/470` nas duas saídas. M10 entregou `123` ao comparador e a linha deixou de ser publicada como divergência. A sonda das funções de piso observou `60/60 → 15/60` com M9. A passagem pelos dois switches no ORM [nao verificado]. `app/ponto/tests/test_oraculo_r1_c23.py:237` · `app/ponto/oraculo_r1_dados.py:80` · `app/ponto/management/commands/e6_oraculo.py:396` · `app/ponto/management/commands/e6_oraculo.py:421` · `app/ponto/motor_calculo_v2.py:2084` · `app/core/regua_cct.py:189`

Da raiz de `app/`, o comando que passou e reproduz os controles de fonte em memória. `app/ponto/tests/test_oraculo_r1_c37.py:15` · `app/ponto/tests/test_oraculo_r1_c38.py:21`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_oraculo_r1_c33.RegraC33Test.test_piso_legal_e_precedencia_passam_pela_regua_comum \
  ponto.tests.test_oraculo_r1_c34.SeloDoPisoC34Test \
  ponto.tests.test_oraculo_r1_c{35,36,37,38} \
  ponto.tests.test_oraculo_r1_independencia
```

Labels exatos do recorte, para a sessão executar da raiz da cópia. `bin/suite.sh:26` · `bin/suite.sh:226`

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir "$PWD" --only "ponto.tests.test_oraculo_r1_c33 ponto.tests.test_oraculo_r1_c34 ponto.tests.test_oraculo_r1_c35 ponto.tests.test_oraculo_r1_c36 ponto.tests.test_oraculo_r1_c37 ponto.tests.test_oraculo_r1_c38 ponto.tests.test_oraculo_r1_c39 ponto.tests.test_oraculo_r1_independencia ponto.tests.test_oraculo_r1_bateria.BateriaR1 escala.tests.test_w6x1_horario_por_dia.PisoArt71UmJuizSoTest.test_a_tabela ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_15_quatro_horas_e_saida_antecipada"
```

### Relação nominal do recorte

```text
app/ponto/tests/test_oraculo_r1_c33.py
  RegraC33Test.test_ocupacao_posicional_preserva_o_menor_custo_e_abstem_no_empate :161
  RegraC33Test.test_piso_legal_e_precedencia_passam_pela_regua_comum              :181
app/ponto/tests/test_oraculo_r1_c34.py
  SeloDoPisoC34Test.test_reexportacao_nao_substitui_o_import_direto_no_sitio      :15
  SerieDoE6C34Test.test_csv_publica_560_com_carimbo_distinto_do_historico        :34
app/ponto/tests/test_oraculo_r1_c35.py
  SeloDoPisoC35Test.test_remover_a_chamada_reprova_no_sitio_nomeado              :8
  SeloDoPisoC35Test.test_deslocar_uma_chamada_com_total_igual_reprova_nos_dois_sitios :13
app/ponto/tests/test_oraculo_r1_c36.py
  SeloDoPisoC36Test.test_formatacao_preserva_os_vinculos_dos_sitios              :9
  SeloDoPisoC36Test.test_outro_corpo_e_outro_arquivo_ficam_fora_da_catraca        :16
app/ponto/tests/test_oraculo_r1_c37.py
  SeloDoPisoC37Test.test_conta_duas_expressoes_na_mesma_linha_da_tabela           :26
  SeloDoPisoC37Test.test_mesmo_nome_com_vinculo_sombreado_reprova                 :35
  SeloDoPisoC37Test.test_import_direto_local_precisa_anteceder_a_chamada         :40
  SeloDoPisoC37Test.test_definicao_local_homonima_nao_e_a_composicao_do_modulo    :48
app/ponto/tests/test_oraculo_r1_c38.py
  SeloDoPisoC38Test.test_forma_indireta_nao_substitui_a_chamada_nomeada           :21
  SeloDoPisoC38Test.test_forma_indireta_em_conjunto_com_a_chamada_fica_fora_da_contagem :28
  SeloDoPisoC38Test.test_docstring_declara_as_cinco_formas_fora_da_descoberta     :33
app/ponto/tests/test_oraculo_r1_c39.py
  PisoNoE6Test.test_leitor_devolve_300_e_a_autoridade_recebe_previsto_em_vez_de_bruto_480 :265
  PisoNoE6Test.test_celula_sem_geradora_nem_vinculo_publica_piso_devido_e_aplicado_sobre_bruto_480 :278
  PisoNoE6Test.test_praca_vigente_so_no_dia_trabalhado_vence_empresa              :299
  PisoNoE6Test.test_vinculo_do_dia_trabalhado_fornece_praca_quando_o_posto_muda_no_fechamento :327
  PisoNoE6Test.test_praca_com_vigencia_futura_cede_para_convencao_da_empresa_no_dia :344
  PisoNoE6Test.test_convencao_inativa_da_praca_cede_para_convencao_ativa_da_empresa :360
  PisoNoE6Test.test_quatro_bordas_do_art71_nos_dois_estados_do_switch              :375
  PisoNoE6Test.test_r1_entregue_ao_comparador_e_publicado_no_csv_depende_do_cadastro :398
  PisoNoE6Test.test_precedencia_dos_valores_e_empate_de_aplicacoes_cct            :431
  PisoNoE6Test.test_retorno_da_autoridade_muda_piso_devido_e_pode_mudar_o_vencedor :456
app/ponto/tests/test_oraculo_r1_independencia.py
  SeloR1.test_fronteira_do_valor_e_dos_dados                                    :190
  SeloR1.test_a_porta_do_piso_protege_a_mesma_leitura_e_a_mesma_instancia         :220
  SeloR1.test_a_leitura_do_piso_exige_o_dia_e_o_bruto_da_consulta                 :228
  SeloR1.test_a_leitura_do_piso_proibe_a_substituicao                             :236
app/ponto/tests/test_oraculo_r1_bateria.py
  BateriaR1.test_madrugada_na_borda_da_competencia                              :42
  BateriaR1.test_madrugada_sem_entrada_e_com_volta                              :60
  BateriaR1.test_pareamento_l115_posicao_e_controle_bug144                        :74
  BateriaR1.test_vao_c9_e_duas_pontas_do_cadastro                               :95
  BateriaR1.test_pausa_fixa_individual_e_recortada                              :111
  BateriaR1.test_pausa_por_duracao_e_fixo_sem_janela                             :132
  BateriaR1.test_abstem_no_residuo_sem_bordas                                    :141
  BateriaR1.test_pausa_livre_no_noturno_da_faixa_sem_numero_pontual               :154
  BateriaR1.test_comparador_expoe_mudanca_e_pago_sozinho_fica_sem_numero           :167
  BateriaR1.test_intermitente_sem_marcos_preserva_os_instantes_sem_atribuir_a_vespera :201
  BateriaR1.test_pausa_mista_col114_do_cru                                      :214
  BateriaR1.test_l073_espera_o_instante_final_do_plantao                          :224
  BateriaR1.test_celula_congelada_com_geradora_fora_da_vigencia                   :240
  BateriaR1.test_projecao_crua_retratacao_e_fuso_no_corte                         :268
app/escala/tests/test_w6x1_horario_por_dia.py
  PisoArt71UmJuizSoTest.test_a_tabela                                            :29
app/ponto/tests/test_inventario_escala.py
  InventarioEscalaTest.test_ESC_15_quatro_horas_e_saida_antecipada               :473
```

### RED-CERTO

M11–M22 foram executados um por vez na entrada normal da catraca com fontes substituídos em memória. M23–M27 foram executados em memória contra os próprios controles. As asserções observadas foram as seguintes. `app/ponto/tests/test_oraculo_r1_c33.py:151` · `app/ponto/tests/test_oraculo_r1_c33.py:181`

```text
M11  c34.py:15  Trocar a origem do import. piso_art71, esperado 1, observado 0.
M12  c35.py:8   Remover a chamada. piso_art71, esperado 1, observado 0.
M13  c35.py:13  Deslocar com o total preservado. _regua_legal, 1 → 0. regua_para, 1 → 2.
M14  c37.py:26  Duplicar na mesma linha. test_a_tabela, esperado 5, observado 6.
M15  c37.py:35  Sombrear o nome após o import. piso_art71, 1 → 0.
M16  c37.py:40  Mover o import local para depois da chamada. piso_art71, 1 → 0.
M17  c37.py:48  Trocar o vínculo pela definição local homônima. _regua_legal, 1 → 0.
M18  c38.py:21  Substituir por argumento padrão. piso_art71, 1 → 0.
M19  c38.py:21  Substituir por decorador. piso_art71, 1 → 0.
M20  c38.py:21  Substituir por subscrição de _Opaco. piso_art71, 1 → 0.
M21  c38.py:21  Substituir por reexportação com alias. piso_art71, 1 → 0.
M22  c38.py:21  Substituir por callback de executor. piso_art71, 1 → 0.
M23  c36.py:9   Fixar a linha física. O controle de formatação falhou pela mudança de linha.
M24  c36.py:16  Ler um oitavo arquivo. O controle falhou na lista dos sete arquivos lidos.
M25  c38.py:28  Contar padrões e decoradores junto da chamada direta. Dois subtestes deram 1 → 2.
M26  c38.py:33  Apagar a menção a _Opaco. Falhou a asserção do literal na docstring.
M27  c33.py:156 Suprimir a asserção da catraca. Os oito métodos de RED deram 12 falhas
                por ausência do AssertionError, contando os cinco subtestes da c38.

M8   c39.py:405 e :418  Comparador/CSV 460 e 440 → 470 e 470 na sonda.
M9   c39.py:384 e :396  Aplicado/devido 60/60 → 15/60 na sonda. Ambos os switches no ORM [nao verificado]. [nao verificado]
M10  c39.py:406 e :429  Comparador 460 com espelho 123 → comparador 123 na sonda.
M1–M10, M28–M31 pela c39 no ORM [nao verificado].
```

Os patches abaixo descrevem os mutantes isolados. Os patches de produção são reproduções textuais. `app/ponto/tests/test_oraculo_r1_c37.py:12` · `app/ponto/tests/test_oraculo_r1_c39.py:51`

**M1**
```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -189 +189 @@
-    legal = piso_intervalo_art71(previsto or int(bruto))
+    legal = piso_intervalo_art71(int(bruto))
```

**M2**
```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -189 +189 @@
-    legal = piso_intervalo_art71(previsto or int(bruto))
+    legal = piso_intervalo_art71(previsto)
```

**M3**
```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -384 +384 @@
-    sind, motivo = _aplicacao_vigente(_emp, praca, competencia)
+    sind, motivo = _aplicacao_vigente(_emp, None, competencia)
```

**M4**
```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -488 +488 @@
-        r = regua_para(colaborador, competencia, tipo_ciclo=_ciclo, para_piso=para_piso)
+        r = regua_para(colaborador, datetime.date(2026, 9, 20), tipo_ciclo=_ciclo, para_piso=para_piso)
```

**M5**
```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -189 +189,4 @@
-    legal = piso_intervalo_art71(previsto or int(bruto))
+    mapear = map
+    faixas = dict(mapear(tuple, ((0, 0), (1, 15), (2, 60))))
+    legal = (faixas[(previsto > 240) + (previsto > 360)]
+             if previsto else piso_intervalo_art71(int(bruto)))
```

**M6**
```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -268 +268 @@
-          .filter(empresa=empresa, ativo=True)
+          .filter(empresa=empresa)
```

**M7**
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2080 +2080 @@
-            previsto = int(bruto_min)
+
```

**M8**
```diff
--- a/app/ponto/oraculo_r1_dados.py
+++ b/app/ponto/oraculo_r1_dados.py
@@ -80 +80 @@
-        duracao = dna.get('intervalo_duracao_min')
+        duracao = template.intervalo_duracao_min
```

**M9**
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2084 +2084 @@
-        return max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))
+        return max(self.intrajornada_cadastrada, piso_intervalo_art71(360 if previsto == 361 else previsto))
```

**M10**
```diff
--- a/app/ponto/management/commands/e6_oraculo.py
+++ b/app/ponto/management/commands/e6_oraculo.py
@@ -396 +396,4 @@
-                    estado, diferenca = comparar_dia(resposta, observado)
+                    from dataclasses import replace
+                    entregue = (replace(resposta, minutos=observado["minutos_realizados"])
+                                if observado is not None else resposta)
+                    estado, diferenca = comparar_dia(entregue, observado)
```

**M11**
```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -675 +675 @@
-    from escala.models import piso_intervalo_art71
+    from ponte import piso_intervalo_art71
```

**M12**
```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -676 +676 @@
-    return piso_intervalo_art71(previsto_min or 0)
+    return 0
```

**M13**
```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -228 +228 @@
-        r['piso_intrajornada'] = _piso_intrajornada(*para_piso, fonte_legal=r['fonte'])
+        r['piso_intrajornada'] = None
@@ -402,0 +403 @@
+        r['piso_intrajornada'] = _piso_intrajornada(*para_piso, fonte_legal=r['fonte'])
```

**M14**
```diff
--- a/app/escala/tests/test_w6x1_horario_por_dia.py
+++ b/app/escala/tests/test_w6x1_horario_por_dia.py
@@ -34 +34 @@
-        self.assertEqual(piso_intervalo_art71(8 * 60), 60)
+        self.assertEqual(piso_intervalo_art71(8 * 60), piso_intervalo_art71(8 * 60))
```

**M15**
```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -675,0 +676 @@
+    piso_intervalo_art71 = escolher(piso_intervalo_art71)
```

**M16**
```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -674,0 +675 @@
+    resultado = piso_intervalo_art71(previsto_min or 0)
@@ -676 +677 @@
-    return piso_intervalo_art71(previsto_min or 0)
+    return resultado
```

**M17**
```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -226,0 +227,2 @@
+    def _piso_intrajornada(*args, **kwargs):
+        return delegar(*args, **kwargs)
```

**M18**
```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -676 +676,2 @@
-    return piso_intervalo_art71(previsto_min or 0)
+    def delegar(piso=piso_intervalo_art71(previsto_min or 0)): return piso
+    delegar()
```

**M19**
```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -676 +676,3 @@
-    return piso_intervalo_art71(previsto_min or 0)
+    @decorar(piso_intervalo_art71(previsto_min or 0))
+    def delegar(): pass
+    delegar()
```

**M20**
```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -676 +676,2 @@
-    return piso_intervalo_art71(previsto_min or 0)
+    ponte = _Opaco(piso=piso_intervalo_art71)
+    ponte["piso"](previsto_min or 0)
```

**M21**
```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -676 +676,2 @@
-    return piso_intervalo_art71(previsto_min or 0)
+    from ponte import piso_intervalo_art71 as reexportado
+    reexportado(previsto_min or 0)
```

**M22**
```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -676 +676 @@
-    return piso_intervalo_art71(previsto_min or 0)
+    executor.run_in_executor(None, escolher(piso_intervalo_art71), previsto_min or 0)
```

**M23**
```diff
--- a/app/ponto/tests/test_oraculo_r1_c33.py
+++ b/app/ponto/tests/test_oraculo_r1_c33.py
@@ -124,0 +125,2 @@
+        if self.qualificado == 'piso_art71' and escopo.body[-1].lineno != 676:
+            raise AssertionError('a posição física da chamada mudou')
```

**M24**
```diff
--- a/app/ponto/tests/test_oraculo_r1_c33.py
+++ b/app/ponto/tests/test_oraculo_r1_c33.py
@@ -152,0 +153 @@
+    arquivos['ponto/turnos.py'] = None
```

**M25**
```diff
--- a/app/ponto/tests/test_oraculo_r1_c33.py
+++ b/app/ponto/tests/test_oraculo_r1_c33.py
@@ -30,0 +31,2 @@
+        if isinstance(no, _FUNCOES):
+            yield from _corpo_local([*no.args.defaults, *no.decorator_list])
```

**M26**
```diff
--- a/app/ponto/tests/test_oraculo_r1_c33.py
+++ b/app/ponto/tests/test_oraculo_r1_c33.py
@@ -5 +5 @@
-- argumento padrão, decorador, subscrição de _Opaco, reexportação ou
+- argumento padrão, decorador, subscrição, reexportação ou
```

**M27**
```diff
--- a/app/ponto/tests/test_oraculo_r1_c33.py
+++ b/app/ponto/tests/test_oraculo_r1_c33.py
@@ -156,2 +156 @@
-    if diferencas:
-        raise AssertionError('\n'.join(diferencas))
+    return
```

**M28**
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2084 +2084 @@
-        return max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))
+        return max(self.intrajornada_cadastrada, piso_intervalo_art71(240 if previsto == 241 else previsto))
```

**M29**
```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2084 +2084 @@
-        return max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))
+        return max(self.intrajornada_cadastrada, piso_intervalo_art71(361 if previsto == 360 else previsto))
```

**M30**
```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -346 +346 @@
-    ec = vinculo_do_dia_carregado(colaborador, competencia)
+    ec = vinculo_do_dia_carregado(colaborador, datetime.date(2026, 9, 20))
```

**M31**
```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -276 +276 @@
-                and sd.cct_vigencia_inicio <= competencia <= sd.cct_vigencia_fim):
+                and competencia <= sd.cct_vigencia_fim):
```

### Mensagem de commit [nao verificado]

```text
Fixa os vínculos do piso nos sítios nomeados do Oráculo E6

OBRA: ORACULO-E6-43-DEFEITOS
quem-mais-le: leitores do art. 71 e composição da régua (app/ponto/tests/test_oraculo_r1_c33.py:132), comparador e CSV do E6 (app/ponto/management/commands/e6_oraculo.py:396 e :421)
LEI-AKITA: testemunha=app/ponto/tests/test_oraculo_r1_c33.py:181, juizes novos=0, padrao=fitness function
```

## 11/12 15:27 · sessao e38ea83ead66 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: testar a PK legada e o fechamento duplo | onde: app/chamados/services/fabrica_da_celula.py:466

**1. Terceira aquisição com TXT vigente — coberta.** O teste exige A → C → B, uma consulta a K6 em `(B, 12, 2026)`, baixa do evento, preservação de `(2, 'erro anterior')`, zero falhas e nenhuma emissão. O teste irmão exige uma pauta de 60 min com B aberta. Rodei a fábrica da candidata em memória, com dublês. Com `range(limite - 1)`, a sequência foi `[1, 3]` e K6 ficou sem chamada. Mantendo a chamada a K6 e removendo seu veto, a fábrica emitiu uma pauta com TXT vigente. Cada mutação viola uma asserção do teste. Concorrência real em PostgreSQL [nao verificado]. `app/chamados/services/fabrica_da_celula.py:438` `app/chamados/services/fabrica_da_celula.py:456` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:564` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:578` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:588`

**2. Unidade da pauta — correta para cabeças emitidas pela c10, com dois contraexemplos.** A chave usa a âncora do colaborador, a PK do vínculo e o piso. Dia, competência e minutos cadastrados ficam no corpo. Os testes cobrem dois dias elegíveis com a mesma chave, replay, mudança de competência, troca de vínculo e pisos de 15 e 60 no mesmo vínculo. Para uma cabeça com um só carimbo de fechamento, a candidata reabre a mesma PK somente em dia civil posterior. Às 02h30 UTC de 09/11 ainda é 08/11 em São Paulo. O teste de pauta feita cobre dia anterior, igual e posterior, além do replay. O de cancelada cobre o dia posterior e o replay. `app/chamados/services/fabrica_da_celula.py:464` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:224` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:242` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:252` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:265` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:280` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:300` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:315` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:30`

- **PK legada.** O texto anterior começa com `[vínculo #8, competência …]`. A c10 exige `[vínculo #8]`. Com uma cabeça anterior na PK 42, a fábrica em memória emitiu a PK 43 para o mesmo vínculo e piso, sem chamar o reacendimento da 42. Existência dessas pautas em produção [nao verificado]. `x_diff_c8_c10.patch:40` `app/chamados/services/fabrica_da_celula.py:466` `app/chamados/services/fabrica_da_celula.py:473`
- **Cancelada e depois feita.** A porta `feita` aceita a PK de uma cancelada, e `marcar_feita` permite ao destinatário gravar `feito_em` nessa linha. Reproduzi com os serviços em memória: cancelamento local em 08/11, gravada como feita em 10/11, fato em 09/11. A c10 usa o carimbo de cancelamento e reabre a PK com um fato anterior ao último fechamento gravado. Ocorrência em produção [nao verificado]. `app/pautas/views.py:99` `app/pautas/services.py:256` `app/pautas/services.py:307` `app/pautas/services.py:323`

**3. Chamador, trilha e contador.** O único chamador de produção localizado para `reacender_pelo_sistema` é a fábrica de intervalo. Os demais usos são os testes diretos. Os outros chamadores de `_trilha` mantêm o padrão `estrito=False`. No reacendimento, a trava da linha, a atualização da mesma PK, a trilha estrita e a relavra estão no mesmo `atomic`. Motivo, dia e os carimbos antes e depois ficam todos em `valor_depois`. `valor_antes` fica nulo. `usuario` recebe o autor original da pauta, que pode ser o superusuário escolhido para assinar a emissão. Na execução via `manage.py`, `ator` identifica o comando do sistema. A tela genérica de auditoria exibe `usuario`. São essas as ressalvas de autoria e de representação do antes/depois para a LEI-AKITA 7. `app/chamados/services/fabrica_da_celula.py:475` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:34` `app/pautas/services.py:72` `app/pautas/services.py:303` `app/pautas/services.py:422` `app/core/observ.py:22` `app/core/observ.py:112` `app/core/observ.py:138` `app/templates/core/log_auditoria.html:58` `CLAUDE.md:26`

`lavrar` é o escritor canônico do contador. Reconta pautas vivas não lidas e atrasadas. Como `marcar_feita` também grava `lido_em` e o reacendimento preserva esse campo, uma pauta feita volta à lista de vivas com a leitura anterior. O `0 → 1` do teste é o caso de uma cancelada ainda não lida. O teste de falha na trilha exige a propagação do erro e a preservação do cancelamento e do contador. `app/pautas/services.py:269` `app/pautas/services.py:312` `app/pautas/services.py:397` `app/pautas/tests/test_contract_um_escritor.py:19` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:30` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:47`

**4. m6 — o FAIL mata pelo motivo certo.** Com as duas guardas alteradas, a segunda rodada alcança o serviço com a pauta já viva. O mutante grava outra trilha de reacendimento para a mesma PK. O `2 != 1` é a contagem dessas trilhas. Reproduzi em memória o teste de cancelamento da candidata com o serviço mutado. As duas chamadas também gravaram duas trilhas, e o `.get()` do teste levantou `MultipleObjectsReturned`. Esse é um efeito do mutante. O traceback exato do ERROR no recorte [nao verificado]. O `ValueError` de hora também consta na execução verde e é esperado pelos testes de cadastro malformado. `x_recorte_c10.txt:10` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:190` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:323` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:405` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:34` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:40`

**Mutante sobrevivente.** Em `app/pautas/services.py:308`, troque a guarda por esta. A mudança reabre canceladas no próprio dia local de cancelamento. Os dois testes de `pautas` passaram em memória, e o caso adicional reproduziu a reabertura indevida. Os casos de data igual ou anterior do módulo `chamados` usam uma pauta feita, para a qual a guarda mutada mantém o resultado. Execução do mutante nos 27 testes Django [nao verificado]. `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:21` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:30` `app/pautas/tests/test_reacender_pauta_pelo_sistema.py:47` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:300`

```diff
-    if fechamento is None or dia <= timezone.localdate(fechamento):
+    if (fechamento is None or dia < timezone.localdate(fechamento)
+            or (dia == timezone.localdate(fechamento) and pauta.cancelado_em is None)):
```

**5. Escopo.** O diff implementa o ramo (b), sem ramo SDF por empresa ou texto. O molde 157, com 720 min e pausa zero, exige 60 min de intrajornada indenizada no motor existente e pauta ao DP. O caminho novo consulta o K6 da empresa relida antes de ler o previsto ou criar/reacender pauta. Com TXT vigente, a baixa é da fila. O teste de lote misto conserva `tentativas` e `erro` do evento exportado. O diff fornecido preserva `GUARDA_COMPETENCIA`, a porta financeira da REGEN e o catálogo de juízes. A competência impressa na pauta é a da primeira emissão, e o K6 do reacendimento julga o dia que disparou a reabertura. `x_aval_0912.txt:1` `x_diff_base_c10.patch:1` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:136` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:383` `app/chamados/services/fabrica_da_celula.py:391` `app/chamados/services/fabrica_da_celula.py:456` `app/chamados/services/fabrica_da_celula.py:479` `app/core/juizes.py:352`

O leitor estrito propaga cadastro malformado. O `ValidationError` capturado é a resposta do validador de piso. Na borda, o consumidor registra traceback, deixa os eventos da data pendentes, incrementa a tentativa e contabiliza a falha no resumo. A emissão inicial usa `escrever`, cuja trilha preexistente é best-effort. Nesse caminho, a falha da auditoria pode ser registrada sem impedir a baixa do evento. O reacendimento usa trilha estrita. `app/ponto/juiz_batida.py:158` `app/chamados/services/fabrica_da_celula.py:412` `app/escala/models.py:592` `app/chamados/reconciliador.py:1615` `app/chamados/reconciliador.py:1630` `app/pautas/services.py:203` `app/pautas/services.py:313` `app/pautas/services.py:422` `app/core/observ.py:94`

**6. Quem mais lê.** O cron chama o comando que mostra falhas, adiamentos, pendentes e mortos. A aba do DP, o badge da navbar e a API do copiloto leem a pauta ou o contador. A foto E4B lê pautas ancoradas e o contador do DP. O juiz da batida, o motor v2, o calculador e `diff_calculador` continuam chamando `intervalo_cadastrado` no modo padrão. A fábrica de intervalo é a única chamada de produção localizada que pede a leitura estrita. `app/config/crons.py:394` `app/chamados/management/commands/consumir_eventos_celula.py:31` `app/pautas/views.py:29` `app/pautas/context_processors.py:23` `app/api/views_mensageria.py:1329` `app/chamados/services/foto_e4b.py:302` `app/ponto/juiz_batida.py:374` `app/ponto/juiz_batida.py:416` `app/ponto/motor_calculo_v2.py:935` `app/ponto/calculador/periodo.py:514` `app/ponto/calculador/alimentacao.py:471` `app/ponto/calculador/alimentacao.py:579` `app/ponto/management/commands/diff_calculador.py:170` `app/chamados/services/fabrica_da_celula.py:412`

Os dez blobs da cópia conferem com os índices do diff fornecido. Os 27 testes OK são do recorte anexado. Minha execução foi em memória, com dublês. Identidade do commit inteiro e competência, TXT, pauta e pagamento efetivos da pk 590 em produção [nao verificado]. `x_diff_base_c10.patch:1` `x_recorte_c10.txt:1` `x_aval_0912.txt:1` [nao verificado]

## 11/12 15:27 · sessao fd8edc14da11 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: subir ao Ronald as duas opcoes de atribuicao da lacuna 15 | onde: app/ponto/motor_calculo_v2.py:2009

**Nenhuma das regras lidas escolhe o período que recebe o déficit.** Para o caso 15, a matriz fixa **T 480, HE50/100 0/0, dobra 0 e I 60/30** no dia. São 510 minutos entre as pontas, 30 gozados e 30 suprimidos dos 60 devidos. O aval remete à INTERVALO a escolha do destinatário, que segue em aberto. [x_matriz_r.md:44] [x_aval_1525.txt:1] [x_laco_p7_r.md:10–12]

### 1. Leis e cortes candidatos

| Candidata | Leitura |
|---|---|
| CLT art. 71, § 4º | **Não responde porque** fixa a indenização do tempo suprimido, com acréscimo de 50%, sem definir em qual objeto `PeriodoCalculo` lançar o valor. Leitura pela regra reproduzida na cópia. [app/docs/LEIS.md:79] [app/ponto/tests/test_o280_bateria_da_lei.py:1393–1402] |
| L-031 | **Não responde porque** a flag decide a exigibilidade e limita a indenização ao suprimido. A lei não escolhe o bloco destinatário. [app/docs/LEIS.md:79] [app/docs/PROMPTS.md:3419] |
| L-032 | **Não responde porque** manda descontar o intervalo cadastrado e reconhecer a batida dentro do envelope como pausa. A regra não distribui o déficit entre blocos. [app/docs/LEIS.md:80] |
| Célula soberana, L-020 e L-085 | **Não respondem porque** o DNA congelado fixa os marcos e o juiz fixa o dia da jornada. Os dois vãos podem pertencer ao mesmo dia sem que se saiba qual período recebe a indenização. [app/docs/LEIS.md:71,117] [CLAUDE.md:125–132] [app/docs/CORTES.md:665] |
| L-088, L-091 e L-115 | **Não respondem porque** tratam, respectivamente, de falta e furo, do regime definido pela geometria e do papel posicional da última batida. [app/docs/LEIS.md:120,124,153] |
| Juiz único e L-002 | **Não respondem porque** o corte dá a `calcular_periodo` a pergunta sobre o valor do par e manda ler o dia pelo `data_turno`. Unificar a autoridade não define a imputação entre pares. [app/docs/LEIS.md:60] [app/docs/CORTES.md:403] [.claude/skills/estrutural/SKILL.md:11–14] |
| Escritor único, L-007 e L-095 | **Não respondem porque** exigem uma escrita canônica e uma lavra financeira por dia, consumida pelos leitores. O período em que o escritor lança a intra segue em aberto. [app/docs/LEIS.md:65,113] [CLAUDE.md:26–28] |
| Lâmpada 4a, L-061 e corte do miolo | **Não respondem porque** a ata publica os marcos de saída e retorno, aciona a pergunta e dá consequência à validação do dia. Isso resolve o reconhecimento da pausa, sem escolher o período que recebe o déficit. [app/docs/LEIS.md:95] [app/docs/CORTES.md:424] [.claude/skills/crons-e-tabuleiro/SKILL.md:11–15] |
| Contrato V2 da INTERVALO, complemento 0912 e O114/O119/O177 | **Não respondem porque** tratam do desconto, do intervalo batido curto, do mínimo diário, da flag, da pendência ao DP e da leitura das duas pausas. Nenhum desses critérios atribui o déficit a um bloco. [app/docs/BACKLOG.md:1395,1406,1616,2863] [app/docs/PROMPTS.md:3651] [x_laco_p7_r.md:10–12] |
| L-086, L-097, cortes de dobra e K1 | **Não respondem porque** definem quando dobra, como o suprimido já apurado sai da HE100 e, no K1, o resultado de **440 de dobra + 30 de intra** daquela figura. Não definem onde lançar os 30 quando há dois vãos. [app/docs/LEIS.md:115,118] [app/docs/BACKLOG.md:2128,2337] [app/docs/PROMPTS.md:2956,3016] |
| L-110, L-117 e rito do despacho | **Não respondem porque** a regra escrita é a referência, e uma lacuna real sobe com duas opções e seus custos. O comportamento atual do motor não encerra a escolha. [app/docs/LEIS.md:136,138] [CLAUDE.md:174–184,199–202] |

### 2–3. As duas opções do anexo

Os três blocos de trabalho são **08–12, 12:15–14 e 14:15–16:30**, com **T 240/105/135**. Na figura sem feriado, ambas as opções mantêm **HE50/100 0/0 e dobra 0 em cada bloco**. A comparação distribui os **30 minutos indenizados**. Os **60 devidos** são o total do dia. [x_matriz_r.md:44] [x_laco_p7_r.md:10–12]

| Opção | Lançamento e custo |
|---|---|
| **A. Lançar cada déficit no período que sucede sua janela** | **I indenizado por bloco 0/15/15.** A apuração precisa transportar a identidade de cada janela até o escritor. A releitura precisa consumir a atribuição publicada, pois hoje reescreve I. Os leitores da dobra por período recebem a partição em dois blocos. O risco é perder a associação janela–bloco ou aplicar o mínimo diário inteiro a cada vão. Na variante com os mesmos três blocos diurnos sujeitos à dobra, a função atual daria **HE100 de feriado 240/90/120**. [x_laco_p7_r.md:10–12] [app/ponto/calculador/periodo.py:747–771] [app/ponto/motor_calculo_v2.py:793–812,1994–2015,3268–3293] | [nao verificado]
| **B. Lançar todo o déficit no período que sucede o último vão** | **I indenizado por bloco 0/0/30.** O escritor precisa identificar o último vão reconhecido, e a releitura precisa preservar o lançamento único. Os leitores da dobra por período passam a receber os 30 em um bloco. O custo é conferir a HE100 de feriado e sua parcela noturna por bloco, pois a dedução pode atingir outro trecho. Na mesma variante diurna, a função atual daria **HE100 de feriado 240/105/105**. [x_laco_p7_r.md:10–12] [app/ponto/calculador/periodo.py:747–771] [app/ponto/motor_calculo_v2.py:793–812,1994–2015] |

A HE comum do Comercial mensal usa a **soma** do suprimido por dia. `DiaPago`, o fechamento mensal e o TXT também somam ou leem a intra agregada. Mover os mesmos 30 minutos entre blocos do mesmo dia preserva esses totais. A dobra do motor, a promoção da folga-feriado e o vigia do export recebem I por período. Na variante diurna acima, a partição muda e a dobra soma **450** nas duas opções. Impacto em produção e censo completo dos leitores [nao verificado]. [app/ponto/motor_calculo_v2.py:1994–2015,2038–2056,3700–3715] [app/ponto/services/dia_pago.py:139–156,197–210] [app/ponto/services/fechamento.py:1200–1210,1243] [app/folha/porta_export.py:344–366] [app/folha/export.py:462]

### 4. O que faz o código da cópia

- **Marcos — `975–985`.** Se o **template** tem quatro marcos internos, a guarda pula o mapa de DNA na consulta do juiz. A montagem Comercial repete a guarda, embora a ata ainda possa fornecer os papéis e as duas pausas. Quando o template diverge do DNA congelado e comanda o pareamento, há divergência da L-020. Os marcos vivos do template do caso 15 estão [nao verificado]. [app/ponto/motor_calculo_v2.py:515–554,717–769,975–985] [app/ponto/turnos.py:1513–1523] [app/docs/LEIS.md:71]
- **Intra no Comercial.** Se a montagem entregar **um** período `08–16:30` com as duas pausas internas, o ramo desconta **30**, calcula **T 480** e, com mínimo de **60**, grava **I indenizado 30 nesse único período**. Ele calcula por par e grava sem ler `intervalo_indenizavel`. Com a flag verdadeira do caso 15, essa omissão não muda os 30 nessa leitura condicional. Com a flag falsa do controle do caso 12, a matriz registra **30 em vez de 0**. O lançamento no sucessor que existe no Partido usa o mínimo diário dentro do laço dos vãos. É comportamento daquele ramo, sem corte que o torne resposta geral. [app/ponto/adaptador_motor.py:79–82] [app/ponto/motor_calculo_v2.py:925–935,2058–2084,3268–3293,3525–3551] [x_matriz_r.md:44,61,64]
- **Dobra — `774–812` e `1994–2015`.** O escritor lê a base e o suprimido já gravado de cada período. A função tira primeiro do diurno do próprio período, depois do diurno dos demais e por fim do noturno. Isso executa a dedução da dobra, mas deixa a escolha do destinatário a cargo de quem escreveu I antes. [app/docs/PROMPTS.md:2956] [app/ponto/motor_calculo_v2.py:774–812,1994–2015]

O resultado mensal do caso 15 pela porta normal, a identidade da cópia com o hash informado e os efeitos em produção seguem [nao verificado]. [x_matriz_r.md:64]

_11983 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
