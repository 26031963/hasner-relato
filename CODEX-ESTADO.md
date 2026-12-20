# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 16:48** · publicado em **20/12/2026 16:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 16:48 · sessao 5a9a0f6ca04f · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | próximo: completar as cadeias de escrita indireta e confrontar as ordens com as demais partes da MAPA-TRAVAS | onde: app/ponto/services/cartorio.py:1084, app/ponto/services/cartorio.py:2449

## 1. Mapa das travas

**Entrega parcial dentro do teto de oito comandos.** A leitura encontrou caminhos distintos para a lavra conforme as travas existentes no momento da chamada. A ordem global de todos os escritores ainda está [nao verificado].

### Sequências de referência

As sequências abaixo integram a tabela. As travas condicionais dependem do ramo efetivamente executado.

| Referência | Entidades na ordem de aquisição |
|---|---|
| **J — julgamento ordinário com `reler_lote=True`** | Empresa (`select_for_update(no_key=True)`, `app/folha/export.py:612`) → Colaborador (`select_for_update(no_key=True)`, `app/chamados/models.py:3304`) → releitura das células (`app/ponto/services/cartorio.py:1101`) → escritas condicionais de CelulaDia e chamados durante o julgamento (`app/ponto/services/cartorio.py:1122`, `app/ponto/portas/celula.py:1564`). |
| **I — julgamento unitário com ordem inversa detectada** | Colaborador previamente travado → julgamento ordinário sem adquirir Empresa, quando admitido (`app/ponto/services/cartorio.py:1067`, `1090`, `2449`). Se a lavra exigir a trava da entrega, retorna pelo `on_commit` para uma nova execução (`app/ponto/services/cartorio.py:2458`, `2468`, `2528`). |
| **F — fechamento do fio** | Colaborador → DisputaSupervisao → ChamadoColaborador, por PK dentro de cada grupo (`app/chamados/models.py:3304`, `3315`, `3331`). A PerguntaDisputa é travada explicitamente quando informada (`app/chamados/models.py:3338`). Em `fechar_o_fio_do_dia`, a chamada inicial não informa `perguntas`, e o fechamento destas ocorre depois, por `fechar_por_admin` (`app/ponto/services/veredito_celula.py:200`, `218`). SQL terminal desse fechamento [nao verificado]. |
| **P — pauta decorrente de fechamento recusado** | Após a transição do chamado, ContadorPauta do DP (`app/pautas/services.py:374`, `375`) → advisory transacional das âncoras ordenadas (`app/chamados/services/fecho_runtime.py:130`, `133`, `92`) → INSERT Pauta (`app/pautas/services.py:203`) → UPDATE do ContadorPauta já travado (`app/pautas/services.py:392`). |
| **M — efeito mensal da lavra** | Após commit, Empresa → Colaborador → releitura do colaborador, repetindo a aquisição se a empresa mudou (`app/ponto/services/fechamento.py:2282`, `2324`, `2325`, `2326`). Em seguida, recálculo mensal, com `select_for_update` de FechamentoMensal no ramo indicado em `app/ponto/services/fechamento.py:1192`. Demais escritas terminais do mensal [nao verificado]. |

Dentro de **J**, a ordem relativa entre CelulaDia e os escritores de chamados varia. Há fechos antes da lavra (`app/ponto/services/cartorio.py:1872`, `1900`) e fechos ou fabricação de perguntas depois da lavra (`app/ponto/services/cartorio.py:1137`, `1180`, `2235`, `2260`).

### Tabela por porta de entrada

| Porta | Entidades travadas na ordem real | Atomic onde | Relê cadastro sob trava? | Efeitos externos e outbox | Guarda usada | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `julgar_celula` | **J** ou **I**, com CelulaDia por UPDATE e fechos/emissões condicionais. | `cartorio.py:1073`, `1091`, `2504`, `2516` | Parcial. Relê célula, conserva a instância de Colaborador recebida (`1100–1102`, `1122`). | EventoCelula e UPDATE juntos (`app/ponto/portas/celula.py:1563–1566`), efeito **M**, adiamento `on_commit` (`2458`). Push [nao verificado]. | Registro de C e Empresa, detecção da ordem inversa (`2449`), precedência (`1299`). | Serviço público, ambos (`app/ponto/signals.py:114`, `app/ponto/services/vigia_de_hora.py:183`). |
| `julgar_colab` com `reler_lote=True` | **J**, podendo acrescentar **F** e **P**. Não possui a mesma proteção de **I** quando chamado diretamente com uma lista comum (`cartorio.py:1080`, `1090–1102`). | `cartorio.py:1073`, `1277` | Parcial (`1101`, `1337`). | Outbox e efeito **M** pela escrita de célula. Fechos em atomic (`1137`, `1872`, `1900`, `2004`, `2260`). | Registro de C/Empresa e precedência (`1075`, `1099`, `1299`). | Serviço público, ambos (`app/ponto/management/commands/processar_cartorio.py:69`, `app/escala/regua_defesa.py:690`). |
| `julgar_colab` com `reler_lote=False`, padrão | Pode começar por UPDATE CelulaDia, por fecho de chamado, ou adquirir Empresa posteriormente quando necessário à competência (`cartorio.py:1016`, `1122`, `1422`, `1872`, `2235`). | Atomic da aquisição da Empresa, dos fechos e da escrita de célula (`1073`, `1137`, `app/ponto/portas/celula.py:1563`). | Não, quanto à seleção recebida. Insumos são consultados no corpo, sem aquisição inicial obrigatória de C (`1084`, `1337`). | Outbox, efeito **M** e **P** condicionais. | Precedência (`1299`). Guarda inicial obrigatória de C ausente neste ramo (`1084`). | Serviço público. Chamador concreto em `app/ponto/management/commands/celula_veredito_velho.py:172`. |
| `aplicar_precedencia_na_celula` | UPDATE CelulaDia → INSERT EventoCelula (`cartorio.py:2408–2416`, `app/ponto/portas/celula.py:1852`, `1564–1566`). | Atomic do escritor de célula (`app/ponto/portas/celula.py:1563`). Na chamada unitária, savepoint em `cartorio.py:2516`. | Não como garantia própria. Lê `cel.colaborador` recebido (`2408`). | Outbox e efeito **M**, conforme campos escritos (`app/ponto/portas/celula.py:1562–1577`). | Sem conferência própria de C (`2407–2417`). | Serviço. Chamador produtivo localizado em `cartorio.py:2523`. |
| Cron `processar_cartorio --apply` | **J**, fechos **F/P** e efeito **M** condicionais. | `cartorio.py:1073`, `1277`, por chamada de colaborador. | Parcial. Colaborador e seleção prévios à trava, células relidas (`app/ponto/management/commands/processar_cartorio.py:62–71`, `cartorio.py:1101`). | Outbox e efeito mensal. | `reler_lote=True` (`processar_cartorio.py:71`). | Cron declarado em `app/config/crons.py:671`. |
| Cron `vigia_de_hora` | Advisory de sessão por empresa (`app/ponto/services/vigia_de_hora.py:146–149`) → **J** por unidade julgada. | Atomic da unidade em `cartorio.py:1073`; advisory liberado em `vigia_de_hora.py:189`. | Parcial. Filtros de desligamento, isenção e marcos anteriores ao julgamento (`vigia_de_hora.py:166–183`). | Outbox, efeito mensal e `_emitir_no_prazo` (`186`). Cadeia terminal deste último [nao verificado]. | Exclusão entre execuções do vigia e guardas de J. | Cron de dez em dez minutos (`app/config/crons.py:402`). |
| Comando `lavrar_status_competencia` | UPDATE CelulaDia, quando o status falta e a impressão coincide (`cartorio.py:1009`, `1666–1668`, `app/ponto/portas/celula.py:1717`, `1564`). | Atomic da escrita da célula (`app/ponto/portas/celula.py:1563`). | Não sob trava inicial de C. Lê colaborador e células antes da chamada (`app/ponto/management/commands/lavrar_status_competencia.py:53–57`). | Alteração exclusiva de status não acorda consumidor (`app/ponto/portas/celula.py:1714–1717`). | Comparação de impressão, status ausente (`cartorio.py:1002–1011`, `1665`). | Comando registrado em `app/config/crons.py:1515`. Disparo efetivo [nao verificado]. |
| Comando `celula_veredito_velho` | Sequência variável de `julgar_colab` sem releitura inicial. Pode acumular travas de células, chamados e Empresa dentro do atomic externo (`app/ponto/management/commands/celula_veredito_velho.py:155`, `172–173`). | Atomic externo em `155`. | Não quanto à seleção recebida (`168–173`). | Intercepta a lavra (`152`), chama recálculo da frota (`176`). Efeitos finais e rollback do comando [nao verificado]. | Ordena colaboradores por PK (`166`). | Comando. Execução produtiva [nao verificado]. |
| Comando `rejulgar_ausencia_em_folga` | **J/I**, conforme contexto recebido. | `cartorio.py:2504–2508`. | Parcial, conforme J/I. | Outbox e M. | `forcar=True` (`app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78`). | Comando. Cron [nao verificado]. |
| Comando `curar_residuo_bug115` | **J/I**. | `cartorio.py:2504–2508`. | Parcial. Passa `ch.colaborador` (`app/ponto/management/commands/curar_residuo_bug115.py:146`). | Outbox e M. | `forcar=True` (`146`), guardas de J/I. | Comando. Cron [nao verificado]. |
| `furos_sem_cobranca.cobrar`, via `cobrar_furos_sem_cobranca` | **J/I** por dia (`app/ponto/services/furos_sem_cobranca.py:128`). | Atomic do julgamento unitário. | Parcial. Seleção anterior à chamada [nao verificado]. | Outbox, M e emissões. | `forcar=True` (`128`), guardas de J/I. | Comando localizado em `app/ponto/management/commands/cobrar_furos_sem_cobranca.py:18`. |
| `regua_defesa.rejulgar_furos_do_vinculo`, chamado por `desfazer_corroboracao` | **J** direto, usando `reler_lote=True`. Travas herdadas do escritor da régua [nao verificado]. | `cartorio.py:1073`, `1277`. | Parcial. Seleção dos furos pelo vínculo anterior à trava (`app/escala/regua_defesa.py:684–691`). | Outbox, M e cobranças. | `reler_lote=True` (`691`). | Pessoa, pela desfazenda da corroboração (`723`). |
| `cobrar_dia`, pela view de cobrança | Trilha → **J/I** → eventual repasse de órfãos a disputa (`app/chamados/services/cobrar_dia.py:39–49`). Travas terminais do repasse [nao verificado]. | Atomic do julgamento. Atomic do repasse [nao verificado]. | Parcial. Consulta o dia novamente após a lavra e o repasse (`45`, `53`). | Outbox, M, repasse com `notificar=True` (`49`). Momento da notificação [nao verificado]. | Toque explícito `forcar=True, toque=True` (`41`). | Pessoa (`app/chamados/views_cobrar.py:347`). |
| `reconciliar_apos_vinculo` | **J/I** (`app/colaboradores/services/pos_vinculo.py:80`). | Atomic da unidade. Contexto externo [nao verificado]. | Parcial. | Outbox e M. | `forcar=True` (`80`). | Pessoa e comando, chamadas em `app/ponto/views.py:3578`, `app/colaboradores/services/vinculo.py:373`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:238`. |
| `_o_chao_do_dia_mudou`, reescrita de célula | Escritas anteriores da grade → **J/I** (`app/ponto/portas/celula.py:547`). Travas acumuladas anteriormente dependem do escritor. | A lavra integra a reescrita (`544–549`); atomic completo de cada origem [nao verificado]. | Parcial. | Rejuncão e reavaliação por `on_commit` (`619–626`). | Exclusão de decisões humanas em determinados ramos (`538–542`), guardas J/I. | Ambos [nao verificado quanto à enumeração completa das origens]. |
| Signal `post_save` de Batida | INSERT/UPDATE Batida → **J/I** (`app/ponto/registro_batida.py:223`, `app/ponto/signals.py:167–171`). Trava de FK do INSERT e momento da validação [nao verificado]. | Atomic da unidade; pode herdar atomic do escritor. | Parcial. A instância vem do signal (`171`). | `engolir`, outbox e efeito mensal (`app/ponto/signals.py:102–114`, `app/ponto/registro_batida.py:239–241`). | Evita julgamento recursivo (`signals.py:104`). | Batida de chão e demais escritores de Batida (`signals.py:90–95`). |
| Signal `post_delete` de Batida | DELETE anterior → **J/I** (`app/ponto/signals.py:174–176`). | Atomic herdado, se existir, e atomic da lavra. | Parcial. | `engolir`, outbox e M (`102–114`). | Evita recursão (`104`). | Origem exata [nao verificado]. |
| Signal `post_save` de Ausencia | Escrita Ausencia anterior → **J/I**, conforme as travas do escritor (`app/ponto/signals.py:179–183`). | Atomic herdado e atomic da lavra. | Parcial. | `engolir`, outbox e M (`102–114`). | Registro de travas consultado pela unidade (`cartorio.py:2449`). | Origem humana/automática do save [nao verificado por porta]. |
| Signal `post_delete` de Ausencia | DELETE anterior → **J/I** (`app/ponto/signals.py:186–188`). | Atomic herdado e atomic da lavra. | Parcial. | `engolir`, outbox e M. | Evita recursão (`104`). | Origem [nao verificado]. |
| Signal `post_save` Justificativa | Escrita Justificativa → **J/I** (`app/ponto/signals.py:197–204`). | Pode abrir savepoint quando rejeição do DP (`108–112`, `202–204`). | Parcial. | `engolir`, outbox e M. | Evita recursão, isolamento condicional. | Pessoa ou automático (`201`). |
| Signal de ChamadoColaborador | Escrita Chamado → **J/I** (`app/chamados/signals.py:234–241`). | Atomic herdado [nao verificado], atomic da lavra. | Parcial. | Outbox/M; demais efeitos do receiver [nao verificado]. | Guarda da unidade (`cartorio.py:2449`). | Signal disparado por escrita de chamado. |
| `chamados.reconciliador` | **J/I** (`app/chamados/reconciliador.py:899`, `901`). Travas anteriores e posterior sequência do reconciliador [nao verificado]. | Atomic da unidade. | Parcial. | Outbox/M. | Guardas J/I. | Origem do chamador [nao verificado]. |
| View `veredito_celula_view`, ação `trabalhou` | Colaborador → Batida, se flip (`app/ponto/services/flip_batida.py:23–24`), ou INSERT Batida (`app/ponto/registro_batida.py:223`) → recompute → **F** → CelulaDia, se lavra humana → fechos **P**. Julgamentos por signal podem intercalar-se (`app/ponto/services/veredito_celula.py:367`, `484`, `490`, `498`, `524`, `236`, `241`). | `veredito_celula.py:365`, por dia da view (`app/ponto/views.py:3566`). | Parcial. Empresa e situação relidas, célula e marcos consultados depois de C (`371`, `384`, `app/chamados/services/trava_do_colaborador.py:146–151`). | Outbox/M, trilha dentro do atomic (`532`). | `empresa_relida_na_instancia`, tranca do dia (`371–374`). | Pessoa (`app/ponto/views.py:3518`, `3567`). |
| View `veredito_celula_view`, `faltou/justificado` | Colaborador → Ausencia existente (`select_for_update`, `app/ponto/services/ausencia.py:541`, `549`, `562`) ou criação → signal **I/J** → **F** → CelulaDia e **P** condicionais (`veredito_celula.py:367`, `505`, `524`). | `veredito_celula.py:365`, `ausencia.py:499`. | Parcial. Empresa/situação e marcos relidos. Ausência existente consultada sob trava (`ausencia.py:541–563`). | Outbox/M e trilha. | `empresa_relida_na_instancia`; `_travar_donos` reconhece C preexistente e evita adquirir Empresa depois dele (`ausencia.py:120–125`). | Pessoa (`app/ponto/views.py:3567`). |
| Serviço público `veredito_celula` | Mesmas sequências dos dois ramos anteriores, conforme veredito (`349`, `385`, `499`). | `365`. | Parcial (`371`, `384`). | Outbox/M e trilha (`532`). | `empresa_relida_na_instancia`. Guarda de tranca e motivo condicionada a `motivo is not None` (`372–383`). | Chamador humano ou interno (`app/ponto/views.py:3567`, `app/ponto/services/declarar_dia.py:215`). |
| View `veredito_celula_view`, ação de horário | Colaborador → escritores de validação, correção, recusa, encerramento ou justificativa (`veredito_celula.py:260`, `289`, `300`, `305`, `310`, `333`, `345`). Ordem terminal completa [nao verificado]. | `veredito_celula.py:259`. | Parcial. Relê Empresa/situação, pergunta e justificativa após C (`261`, `269`, `322`). | Nota no encerramento (`293`). Outros efeitos [nao verificado]. | `empresa_relida_na_instancia`, tranca e competência entregue (`261–267`), validação de pergunta viva (`278`). | Pessoa (`app/ponto/views.py:3535–3551`). |
| Serviço público `resolver_horario` | Mesma sequência da ação de horário acima (`veredito_celula.py:249–346`). | `259`. | Parcial. | Conforme escritor despachado [nao verificado]. | Guardas em `261–279`, `322–329`. | Chamado pela view (`app/ponto/views.py:3551`). |
| `fechar_o_fio_do_dia` | **F** → fechamento das perguntas → CelulaDia, se recebe veredito → transição dos chamados, eventualmente **P** (`veredito_celula.py:193`, `200`, `218`, `236`, `241`). | Atomic do chamador exigido pela trava (`app/chamados/models.py:3290`). | Parcial. Consulta candidatas após C e relê vivos após fechar perguntas (`195`, `199`, `208`, `240`), sem reler cadastro completo do colaborador. | Nota e lavra dentro do ato (`233–244`); outbox/M e P condicionais. | Trava explícita de C e `pergunta_viva` sob trava (`193`, `208`). | Serviço chamado pelo Resolver, declaração e validação (`524`, `app/ponto/services/declarar_dia.py:206`, `app/chamados/services/validacao.py:571`). |
| `declarar_dia`, falta | Colaborador → Ausencia → sequência de veredito e **F/P** (`app/ponto/services/declarar_dia.py:215`). | `veredito_celula.py:365`. | Parcial. Pré-checagem do lote antes da escrita (`declarar_dia.py:160`); veredito relê Empresa/situação. | Outbox/M e trilha. | Guardas do veredito, com `motivo` omitido (`215–216`). | Serviço de declaração. Chamador HTTP/API de falta [nao verificado]. |
| `declarar_dia`, folga | Colaborador → FolgaDia por `get_or_create` → relavra da grade → **F/P** (`declarar_dia.py:190–206`, `app/escala/folgas.py:356–360`). Trava FK do vínculo e travas da regeneração [nao verificado]. | `declarar_dia.py:188`, `app/escala/folgas.py:353`. | Parcial. Vínculo escolhido antes da trava (`declarar_dia.py:182`). | Escrita de folga e fecho do fio no mesmo atomic (`188–209`); efeitos da relavra condicionais. | Veto de precedência (`app/escala/folgas.py:354`), trava C e guardas do fio. | Serviço chamado pela validação (`app/chamados/services/validacao.py:596`). |
| Validação de resposta indicando folga | Colaborador → Disputa → Chamado → carimbo de Pergunta → `fechar_o_fio_do_dia`, quando já folga. Caso contrário, carimbo seguido de `declarar_dia` e relavra (`app/chamados/services/validacao.py:555–571`, `589–604`). | `validacao.py:556`, `589`. | Parcial. Teste de folga anterior à aquisição de C (`555`). | Fecho e eventual P no ato; trilha em `572` ou `605`. | `trava_na_ordem`, universo de abertas (`560–562`, `592–594`). | Validação humana ou automática [nao verificado quanto aos chamadores desta função]. |

Os nomes abreviados `cartorio.py` e `veredito_celula.py` na tabela remetem aos dois arquivos de `app/ponto/services/` definidos no escopo.

## 2. Pares com ordem invertida

### A. Empresa × Colaborador

| Porta A | Porta B | Situação |
|---|---|---|
| `julgar_celula` ordinário, Empresa → Colaborador (`cartorio.py:1093–1100`). | `julgar_colab` direto, com Colaborador já adquirido pelo chamador ou por fecho anterior, seguido de aquisição tardia de Empresa (`cartorio.py:1080`, `1067–1076`, `1422`, `1872`). | Inversão condicional. O tratamento de `ordem_inversa` depende da seleção unitária. Confirmar os chamadores que mantêm C ao entrar no lote direto. Concorrência efetiva em produção [nao verificado]. |
| `julgar_celula` ordinário, Empresa → Colaborador (`1093–1100`). | `veredito_celula` e `resolver_horario` começam por Colaborador (`veredito_celula.py:367`, `260`). | A sequência inversa completa C → Empresa não está demonstrada por essas duas portas. A lavra unitária detecta a situação (`cartorio.py:2449`), e a criação de ausência evita aquisição tardia de Empresa (`app/ponto/services/ausencia.py:122`). Demais subchamadas [nao verificado]. |

### B. Colaborador × CelulaDia

| Porta A | Porta B | Situação |
|---|---|---|
| `processar_cartorio`, Colaborador → UPDATE CelulaDia (`cartorio.py:1100`, `2235`, `app/ponto/portas/celula.py:1564`). | `celula_veredito_velho`, possível UPDATE CelulaDia → Colaborador em fechamento posterior à lavra, dentro do atomic externo (`app/ponto/management/commands/celula_veredito_velho.py:155`, `172`; `cartorio.py:1125–1139`, `2235`). | Caminho candidato à inversão. Depende de alcançar escrita de célula sem aquisição anterior de C e depois alcançar o fecho. Execução concorrente em produção [nao verificado]. |
| `julgar_celula`, Colaborador → CelulaDia (`cartorio.py:1100`, `2235`). | Reescrita da grade → julgamento síncrono (`app/ponto/portas/celula.py:356`, `547`). | A reescrita pode anteceder o julgamento. Falta certificar a trava de C na entrada de cada reescritor e a duração do atomic. Inversão efetiva [nao verificado]. |

### C. ContadorPauta × Pauta

No agrupador do fechamento recusado, a ordem demonstrada é ContadorPauta → advisory por âncora → Pauta → atualização do contador já adquirido (`app/chamados/services/fecho_runtime.py:130–141`, `app/pautas/services.py:203–211`, `375`, `392`).

O confronto com chamadores diretos de `escrever`, que faz INSERT Pauta antes de `lavrar` o contador, depende da leitura dos demais escritores de Pauta e das FKs. Uma inversão conflitante entre as mesma

[truncado em 20000 de 30627 caracteres]

## 20/12 16:48 · sessao f55f057c2b4c · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: achado | proximo: Code executar teste e mutante | onde: app/ponto/tests/test_tela_gestao_he_filtros.py:397

### D1 — Correção

```diff
diff --git a/app/ponto/tests/test_tela_gestao_he_filtros.py b/app/ponto/tests/test_tela_gestao_he_filtros.py
--- a/app/ponto/tests/test_tela_gestao_he_filtros.py
+++ b/app/ponto/tests/test_tela_gestao_he_filtros.py
@@ -394,5 +394,5 @@
         ExportacaoDominio.registrar(self.emp, 8, 2026, self.admin, '08.txt', 'TXT\n')
         relatorios = self.client.get(reverse('relatorios:index'))
         self.assertContains(relatorios, f'href="{reverse("ponto:gestao_he")}"')
-        self.assertContains(relatorios, 'As competências corrente e anterior já foram entregues.')
+        self.assertContains(relatorios, 'As competências corrente e anterior já foram pagas.')
         self.assertNotContains(relatorios, 'Nenhum dia sem decisão')
```

Preservadas a exigência da frase completa e a asserção negativa da linha 398.

### D2 — Censo literal

Busca executada em `app/`:

```bash
rg -n -F 'As competências corrente e anterior já foram entregues.' .
```

- Antes da cura: uma ocorrência, `app/ponto/tests/test_tela_gestao_he_filtros.py:397`.
- Depois da cura: zero ocorrências.

### D3 — Prova

- `ast.parse` com `PYTHONDONTWRITEBYTECODE=1`: OK.
- `git diff --check`: OK.
- Diff restrito a uma substituição na linha 397 de `app/ponto/tests/test_tela_gestao_he_filtros.py`.

### Mutante de produção

Restaurar a expressão antiga no template. Bloco conferido com `git apply --check`.

```diff
diff --git a/app/templates/relatorios/index.html b/app/templates/relatorios/index.html
--- a/app/templates/relatorios/index.html
+++ b/app/templates/relatorios/index.html
@@ -126,7 +126,7 @@
             {% for recorte in he.recortes %}
               {% if recorte.pendentes %}<br><b style="color:#b91c1c;">{{ recorte.pendentes }} dia(s) sem decisão</b> em {{ recorte.rotulo }}{% endif %}
             {% endfor %}
-          {% elif he.todas_pagas %}<br>As competências corrente e anterior já foram pagas.
+          {% elif he.todas_pagas %}<br>As competências corrente e anterior já foram entregues.
           {% elif he.tem_retrato %}<br><b style="color:#166534;">Nenhum dia sem decisão</b> nos retratos das competências ainda não pagas.{% endif %}
           {% if he and he.sem_retrato %}<br><span style="color:#92400e;">Não lavrado ainda:
             {{ he.sem_retrato|join:", " }}</span> — isto não é zero pendência.{% endif %}
```

**Teste que deve cair:** `GestaoHEFiltrosTest.test_RED_relatorios_limita_o_zero_ao_retrato_da_competencia_nao_entregue`, na asserção literal da linha 397. [nao verificado]

**Execução:** GREEN, morte do mutante e suíte inteira [nao verificado]. Certificação a cargo do Code e do verificador. [nao verificado]

## 20/12 16:47 · sessao 122b249c5be6 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as cadeias de escrita e confrontar com os escritores de cadastro e ponto | onde: app/chamados/services/contexto.py:70-78; app/chamados/services/abertura.py:166-198; app/chamados/services/fio.py:1847-1850

# MAPA-TRAVAS — LEITURA

**Entrega parcial após os 14 comandos autorizados.** Há uma ordem explícita das entidades de atendimento, portas que a respeitam localmente e decisões que continuam usando instâncias anteriores à aquisição da trava. A existência de uma ordem global abrangendo todas as entidades da obra permanece [nao verificado].

## 1. Convenções da tabela

Os caminhos abaixo são relativos a `app/`. Os nomes abreviados das entidades correspondem às seguintes aquisições efetivas.

| Entidade | Trava efetiva |
|---|---|
| Empresa (E) | `select_for_update(no_key=True)` — `folha/export.py:612` |
| Colaborador (C) | `select_for_update(no_key=True)`, por PK crescente — `chamados/models.py:3304` |
| DisputaSupervisao (D) | `select_for_update`, por PK crescente — `chamados/models.py:3313-3316` |
| ChamadoColaborador (Ch) | `select_for_update`, por PK crescente — `chamados/models.py:3329-3332` |
| PerguntaDisputa (P) | `select_for_update(of=('self',))`, por PK crescente — `chamados/models.py:3336-3339` |
| ContadorPauta (CP) | `select_for_update` — `pautas/services.py:375`. Também é travado pelo UPDATE de `pautas/services.py:392` |
| Ausencia (A) | `select_for_update(of=('self',))` — `ponto/services/ausencia.py:541` |
| FechamentoMensal (FM) | `select_for_update().get_or_create()` no ramo indicado em `ponto/services/fechamento.py:1192` |

Na tabela, `C → D → Ch → P` referencia as aquisições acima. A chamada correspondente de cada porta está indicada na própria linha.

**Guardas**

- `G` = `exigir_colaboradores_travados`, que confere o registro da transação corrente (`chamados/services/trava_do_colaborador.py:92-100`).
- `R` = `donos_relidos_sob_a_trava`, que executa G e relê Colaborador com Empresa (`chamados/services/trava_do_colaborador.py:103-143`).
- `R` também é alcançada por `dono_desligado_sob_trava` (`chamados/services/trilha_reabertura.py:8-15`).
- `Cerca` = veto de escrita de pergunta em competência entregue quando o ato cercado estiver ativo (`chamados/services/fio.py:1711-1759`).
- `NV` = [nao verificado].

**FKs relevantes**

| Escrita | Pais referenciados |
|---|---|
| Nascimento de Ch | C e, quando preenchida, CelulaDia (`chamados/models.py:51,65`) |
| Nascimento de D | C e Ch (`chamados/models.py:1970-1987`) |
| Nascimento de P | CelulaDia, D, C, Batida e Ch destino (`chamados/models.py:3013-3036,3043,4303`) |
| Reapontamento/rechaveamento de P | CelulaDia e Ch destino (`chamados/services/fio.py:1086-1105,1250-1265,1366-1377`) |
| EventoCelula | Identificadores inteiros de célula e colaborador (`escala/models.py:2018-2020`) |

As FKs acima identificam os pais sujeitos à conferência referencial. O modo, o momento efetivo da aquisição e a ordem das travas referenciais no banco implantado são [nao verificado]. Em particular, o INSERT no outbox EventoCelula possui IDs inteiros (`ponto/portas/celula.py:1515-1517`, `escala/models.py:2018-2020`).

## 2. Tabela de escritores e portas

### 2.1. Abertura, contexto e becos

| Porta | Entidades travadas na ordem observada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `abrir_chamado_local` | C pelo `criar`, seguido de INSERT Ch e FKs. Depois C → Ch nas escritas do ticket e contexto (`abertura.py:47,117-118`, `chamados/models.py:1165,1193`, `vinculos.py:114-117`, `contexto.py:101-104`) | Depende do chamador para `criar`; este serviço não abre atomic próprio (`abertura.py:19-121`, `chamados/models.py:3287-3290`) | Parcial. Situação conferida no nascimento, nome/empresa/posto vêm da instância recebida (`abertura.py:44,60-62`) | Push direto e GLPI direto; grava ticket após retorno (`abertura.py:76-118`) | R indireta por recusa de nascimento (`chamados/models.py:1166`) | Pessoa |
| `abrir_chamado_para_colaborador` | C → INSERT Ch; FKs conforme nascimento (`abertura.py:166,177`, `chamados/models.py:1193`) | `abertura.py:159-208` | Parcial. Dedup depois de C; nome, empresa e posto da instância recebida (`abertura.py:170-198`) | Auditoria dentro; toque após bloco local (`abertura.py:201-211`) | R indireta, dedup, catálogo (`abertura.py:151-155,168-175`) | Pessoa/DP |
| `anotar_contexto` | C → Ch → UPDATE Ch (`contexto.py:77-78`, `chamados/models.py:529-541`) | `contexto.py:75` | Não. JSON e chaves faltantes calculados antes (`contexto.py:70-74`) | Save; signals herdados, extensão NV (`contexto.py:78`) | Chaves e idempotência (`contexto.py:69-73`) | Serviço |
| `renovar_contexto` | C → Ch → UPDATE Ch (`contexto.py:103-104`, `chamados/models.py:541`) | `contexto.py:101` | Não. JSON e comparação antes (`contexto.py:97-100`) | Save; extensão NV (`contexto.py:104`) | Chaves, `decide_por` (`contexto.py:89-100`) | Serviço |
| `retirar_contexto` | C → Ch → UPDATE Ch (`contexto.py:126-127`, `chamados/models.py:541`) | `contexto.py:124` | Não. Presença e retirada antes (`contexto.py:118-123`) | Save; extensão NV (`contexto.py:127`) | Presença da chave (`contexto.py:119-121`) | Serviço |
| `fundir_contexto` | C → Ch → UPDATE Ch (`contexto.py:162-163`, `chamados/models.py:541`) | `contexto.py:160` | Não. União inteira antes (`contexto.py:144-159`) | Save; extensão NV (`contexto.py:163`) | União e ausência de chave (`contexto.py:146-157`) | Serviço |
| `fechar_beco` | C → D → Ch, incluindo disputas abertas e chamados vivos; depois escritas do resolver e fecho (`becos.py:53-61`, `disputa_emissao.py:2194-2201`) | `becos.py:43`; Cerca em `:67` | Parcial. D relida, lista `res` escolhida antes da trava (`becos.py:44-59`) | Resolvers e retenções dentro (`becos.py:57-71`) | Cerca e `pode_fechar` (`becos.py:60,67`) | Cron/evento (`becos.py:5-9`) |
| `fechar_beco_da_disputa` | Mesma cadeia de `fechar_beco` (`becos.py:86-92`) | Do serviço chamado (`becos.py:43`) | Parcial. Classificação antecede chamada (`becos.py:86-92`) | Entrada por evento pós-commit (`chamados/signals.py:253-265`) | `_EM_CURSO`, classificação, Cerca (`becos.py:84-92,67`) | Evento |

### 2.2. Ações humanas de disputa

| Porta | Entidades travadas na ordem observada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `acao_validar_pergunta` | C → D → Ch → P no plantio. Continuação para ponto/ausência NV (`acoes_disputa.py:20-24`, `materializacao.py:2353-2354`) | `validacao.py:748-800` | Sim para pergunta, resposta, cartão e universo do plantio; cadastro integral NV (`materializacao.py:2356-2368`, `validacao.py:755-789`) | Plantio e efeitos seguintes NV | Conferência do plantio; resposta esperada (`validacao.py:755-789`) | Pessoa |
| `acao_recusar_pergunta` | C; reabertura e UPDATE P pelo lote (`acoes_disputa.py:93-95`, `validacao.py:1007-1008`, `disputa_emissao.py:1851,1890`, `chamados/models.py:4104-4106`) | `validacao.py:1007`, `disputa_emissao.py:1847` | Parcial; restante da releitura da recusa NV | Outbox pelo lote (`disputa_emissao.py:1891`) | G no lote (`disputa_emissao.py:1852`) | Pessoa |
| `corrigiveis_sob_a_trava` | C → D → Ch (`acoes_disputa.py:111`) | Exige atomic do chamador (`acoes_disputa.py:105-108`) | Sim quanto à disputa anunciada (`acoes_disputa.py:112-117`) | A função devolve queryset/recusa (`acoes_disputa.py:114-117`) | Identidade da disputa | Pessoa |
| `acao_regularizar_disputa` | C → D → Ch → P por pergunta; plantio/fecho seguintes NV (`acoes_disputa.py:140-148`, `materializacao.py:2353-2354,2473-2494`) | Atomic por pergunta (`materializacao.py:2473`) | Parcial. Primeira guarda feita antes; pergunta e Empresa relidas no plantio (`acoes_disputa.py:140`, `materializacao.py:2479-2483`) | Log e pushes após serviço (`acoes_disputa.py:153-170`) | Conferência universo, R no plantio | Pessoa | [nao verificado]
| `nucleo_pedir_confirmacao_ancora` / `acao_pedir_confirmacao_ancora` | C → D → Ch → P pelo repasse; INSERT/UPDATE de D e nascimento P (`acoes_disputa.py:196,214`, `disputa_emissao.py:1493,1534-1554`) | `disputa_emissao.py:1492` | Parcial. Status do chamado relido, categoria inicialmente lida antes (`disputa_emissao.py:1486-1498`) | Push no bloco do serviço; log na casca (`disputa_emissao.py:1560`, `acoes_disputa.py:199`) | R e confirmação do universo | Pessoa | [nao verificado]
| `acao_iniciar_disputa_orfaos` | C → D → Ch → P pelo repasse (`acoes_disputa.py:229-231`, `disputa_emissao.py:1114-1121`) | `disputa_emissao.py:1174` | Parcial. Candidatos selecionados antes (`acoes_disputa.py:225-226`); filtros posteriores no serviço (`disputa_emissao.py:1191-1198`) | Push no repasse; auditoria na casca (`disputa_emissao.py:1458`, `acoes_disputa.py:237`) | R e confirmação do universo | Pessoa | [nao verificado]
| `acao_reabrir_disputa_admin` | C → D → Ch → P pelo repasse; reabertura D/Ch, INSERT P (`acoes_disputa.py:273-282`, `disputa_emissao.py:1114-1121`) | `acoes_disputa.py:272-284` | Parcial. Ch relido; disputa fechada escolhida antes (`acoes_disputa.py:258-274`); interior de `reabrir_admin` NV | Nota, pushes e log depois do bloco (`acoes_disputa.py:290-317`) | Admin, motivo, justificativa, universo | Pessoa | [nao verificado]
| `acao_corrigir_resposta` | C → D → Ch; resposta C → Ch → escrita P. Plantio posterior C → D → Ch → P (`acoes_disputa.py:410-427,438-443`, `disputa_emissao.py:1669,1734-1740`, `materializacao.py:2353`) | `acoes_disputa.py:406-429`, depois atomic da validação | Sim para pergunta e recusa da correção; cadastro integral NV (`acoes_disputa.py:412-415`) | Nota e resposta juntas; validação posterior (`acoes_disputa.py:420-443`) | Guarda repetida; G/R no core | Pessoa |

### 2.3. Emissão e resposta de disputa

| Porta | Entidades travadas na ordem observada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `disputa_para_declaracao` | C → D abertas → Ch vivos; UPDATE D ou nascimento Ch/D (`disputa_emissao.py:577,619,643,683`) | `disputa_emissao.py:575` | Parcial. Situação pela R, disputa consultada depois de C (`disputa_emissao.py:578-582`) | Restante da cascata NV | R indireta | Pessoa/declaração (`disputa_emissao.py:665`) |
| `criar_ou_atualizar_disputa` | C → D → Ch, ou C → D → Ch → P no ramo de estoque/repasse (`disputa_emissao.py:708-714,1114-1121`); UPDATE D/INSERT D, emissão P (`disputa_emissao.py:748-775`) | Decorador `disputa_emissao.py:718` | Parcial. R atualiza dono, motivos e contexto chegam prontos (`disputa_emissao.py:720,742-769`) | Push chamado dentro do atomic (`disputa_emissao.py:779-782`) | R, universo, rollback de emissão recusada | Cron/evento/serviço | [nao verificado]
| `gerar_perguntas_disputa` | Cada nascimento/reuso pega C; dependendo do reuso, D → Ch → P (`chamados/models.py:3501-3507,3614-3617`). Reate posterior tem atomic próprio (`disputa_emissao.py:497-500`) | `chamados/models.py:3468,3501`; reate em `disputa_emissao.py:497` | Parcial. Opções de Posto/Escala montadas antes da porta de nascimento (`disputa_emissao.py:351-362,466-480`) | Escrita de P; outbox e reate (`chamados/models.py:4331-4347`, `disputa_emissao.py:489-500`) | R no nascimento, dedup, contrato de saída | Serviço |
| `perguntar_entradas_pendentes` | Cadeia de geração por dia; UPDATE D do contexto ao final (`disputa_emissao.py:287-305`) | Atomic próprio do nascimento; atomic externo para todo conjunto NV | Parcial. Classificação da falta antecede chamada de geração (`disputa_emissao.py:290-303`) | Emissão e contexto | Guardas de geração; G local ausente (`disputa_emissao.py:287-305`) | Serviço |
| `criar_disputa_a_partir_de_chamados_orfaos` | C → D → Ch → P, por conjuntos; UPDATE D/INSERT Ch,D/P e análise dos chamados (`disputa_emissao.py:1114-1121,1275-1312,1419`) | `disputa_emissao.py:1174` | Parcial. Universo relido e conferido; filtro administrativo anterior e parte das instâncias recebidas (`disputa_emissao.py:1115-1125,1169,1191-1205`) | Push dentro do atomic (`disputa_emissao.py:1458`) | R e `UniversoMudouSobATrava`, rollback de repasse sem perguntas | Cron/pessoa | [nao verificado]
| `criar_disputa_ancora_de_chamado` | C → D → Ch → P no repasse; INSERT ou UPDATE D, INSERT P, UPDATE Ch (`disputa_emissao.py:1493,1534-1558`) | `disputa_emissao.py:1492` | Parcial. Status, disputa aberta e dedup relidos (`disputa_emissao.py:1494-1510`) | Push dentro (`disputa_emissao.py:1560`) | R e universo | Pessoa/serviço | [nao verificado]
| `responder_pergunta_disputa_core` | C → Ch destino/pai → UPDATE P e INSERT Decisão (`disputa_emissao.py:1657,1669,1734-1740`, `chamados/models.py:5331-5335`). Escape de ausência segue E → C → A quando ato independente, ou C já retida → A quando atomic externo (`materializacao.py:1127-1136`, `ponto/services/ausencia.py:115-125,499-504,541`) | Resposta em `disputa_emissao.py:1654`; ausência em `ponto/services/ausencia.py:499` | Sim quanto à pergunta, opções e vitalidade exigida; parcial para a ausência posterior (`disputa_emissao.py:1661-1690`, `materializacao.py:1123-1136`) | Outbox no registrar; resgate, ausência e nota depois do bloco local (`disputa_emissao.py:1765-1787`, `chamados/models.py:5351-5354`) | G, R, H4 opcional, vitalidade opcional | Pessoa |
| `responder_pergunta_disputa_core_da_entrada` | Mesma cadeia do core (`disputa_emissao.py:1791-1798`) | Do core | Igual ao core | Igual ao core | H4 ligado (`disputa_emissao.py:1797`) | Web/API/declaração |
| `reabrir_para_correcao` | Lote C por PK → INSERT decisões → UPDATE P em lote (`disputa_emissao.py:1850-1852,1872-1891`, `chamados/models.py:5335,4104-4106`) | `disputa_emissao.py:1847` | Parcial. Queryset reavaliado sob C, universo inicialmente escolhido antes (`disputa_emissao.py:1846-1868`) | Outbox dentro (`disputa_emissao.py:1891`) | G explícita; exclusão de desligados e vias terminais | Serviço |
| `responder_automaticamente` | C → UPDATE P/INSERT decisões pelo registrar (`disputa_emissao.py:1922-1937`, `chamados/models.py:5331-5335`) | `disputa_emissao.py:1917` | Sim quanto à pergunta e fechamento da disputa (`disputa_emissao.py:1924,1930`) | Outbox do registrar | G explícita (`disputa_emissao.py:1923`) | Evento/upload |
| `carimbar_resposta_pela_trilha` | C → escrita P/decisão (`disputa_emissao.py:1961-1972`, `chamados/models.py:5331-5335`) | `disputa_emissao.py:1958` | Sim quanto à pergunta (`disputa_emissao.py:1963`); cadastro integral NV | Outbox do registrar | G explícita (`disputa_emissao.py:1962`) | Serviço |
| `recobrar_questionario` | UPDATE Ch do prazo; C → Ch se atomic externo pelo gate de campo (`disputa_emissao.py:2015`, `chamados/models.py:529-541,645`) | Chamador NV | NV | Nota, FCM direto, auditoria (`disputa_emissao.py:2016-2034`) | Guarda de pendentes; extensão NV | Pessoa/supervisão |
| `reabrir_credor_de_pergunta_viva` | Invoca reabertura Ch e nota; aquisição depende do universo C/D/Ch externo (`disputa_emissao.py:2106-2110,2163-2175`) | Do chamador, conforme contrato local | Parcial. Credor consultado; pergunta recebida (`disputa_emissao.py:2121-2133`) | Nota no ato | C6, K6, limbo e guarda de competência (`disputa_emissao.py:2134-2162`) | Evento/backfill |
| `resolver_perguntas_por_chamado_resolvido` | C → D abertas → Ch chamados do universo; escritas P e fechamento posterior (`disputa_emissao.py:2194-2201`) | `disputa_emissao.py:2193`, herdado ou próprio | Parcial. Via de encerramento consultada antes (`disputa_emissao.py:2188-2190`); resto NV | Cerca e retenções dentro (`disputa_emissao.py:2201-2206`) | Cerca | Evento/cron/admin (`disputa_emissao.py:2183-2184`) |

### 2.4. Fábrica da célula

| Porta | Entidades travadas na ordem observada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `perguntar` | C → D → P no descarimbo; depois cadeia de emissão C/D/Ch/P (`relavra_via.py:234`, `fabrica_da_celula.py:170-176`, `disputa_emissao.py:708-714`) | Das portas chamadas | Parcial. Motivos recebidos como argumento (`fabrica_da_celula.py:160-176`) | Emissão e descarimbo | R/G das portas; extensão NV | Julgamento/lote |
| `perguntar_pela_celula` | Conforme ramo: descarimbo, C → CP/Pauta, ou emissão C → D → Ch → P (`fabrica_da_celula.py:203-222,383-394`) | Dos chamadores e portas | Parcial. Usa célula, situação e motivos disponíveis na entrada (`fabrica_da_celula.py:184-215`) | Push de disputa silenciado (`fabrica_da_celula.py:220-222`) | Adesão, vencimento, limbo exportado | Julgamento/evento | [nao verificado]
| `perguntar_por_eventos` | C já adquirida pelo consumidor → cadeia de `perguntar_pela_celula` (`chamados/reconciliador.py:1713-1717`, `fabrica_da_celula.py:299-303`) | `chamados/reconciliador.py:1713` | Sim para C e células atuais; demais inscrições cadastrais NV | Outbox e eventuais pautas, push silenciado na fábrica | Guardas da fábrica | Consumidor de eventos |
| `pauta_dp_do_limbo_exportado` | INSERT Pauta → CP pelo `lavrar` (`fabrica_da_celula.py:280-287`, `pautas/services.py:203-212,392`) | `pautas/services.py:175` | Não na própria porta quanto ao cadastro e dedup (`fabrica_da_celula.py:279-282`) | Pauta e contador na transação | `motivos_sem_pauta_do_limbo` | Julgamento/evento |
| `pauta_cadastro_sem_turno` | C → INSERT Pauta → CP UPDATE (`fabrica_da_celula.py:384-394`, `pautas/services.py:203-212,392`) | `fabrica_da_celula.py:383` | Parcial. Dedup relido; nome da instância recebida, falta de turno/premissa decidida antes (`fabrica_da_celula.py:386-393`) | Pauta e contador dentro | Dedup por colaborador/data | Julgamento/comando `lavrar_previsto_cego` (`escala/management/commands/lavrar_previsto_cego.py:82`) |

### 2.5. Fio

| Porta | Entidades travadas na ordem observada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `processar_post_fio`: validar | C → D → Ch → P, seguido do plantio (`fio.py:874-883`, `materializacao.py:2353-2354`) | `fio.py:870` | Sim para listagem, dono, fechamento e vitalidade (`fio.py:875-882`) | Validação dentro; auditoria da fechada depois (`fio.py:883-891`) | Conferência de cartão e disputa | Pessoa |
| `processar_post_fio`: recusar/corrigir/reabrir admin/âncora/órfãos | Delegação às portas da tabela 2.2 (`fio.py:781-783,807-809,837-840,910-913`) | Das portas delegadas | Conforme porta | Conforme porta | RBAC e guardas delegadas | Pessoa |
| `processar_post_fio`: regularizar | C → D → Ch → P por plantio (`fio.py:942`, `materializacao.py:2353-2354`) | Por pergunta (`materializacao.py:2473`) | Parcial. Resolução e resposta inicialmente conferidas antes (`fio.py:917-942`) | Push direto após serviço (`fio.py:950-966`) | Respostas presentes e universo do plantio | Pessoa | [nao verificado]
| `processar_post_fio`: resposta rápida DP | Nota; se houver transição terminal, cadeia do gate de Ch seguida de CP → advisory por âncora → INSERT Pauta (`fio.py:986-998`, `fecho_runtime.py:180-186,130-141,92`) | `fecho_runtime.py:180` para transição terminal; restante NV | NV para a transição; RBAC antes (`fio.py:986-990`) | Push direto depois (`fio.py:1001-1010`) | RBAC, gate de transição, coleta de recusas | Pessoa | [nao verificado]
| `processar_post_fio`: proposta de escala | Delega aplicação/recusa (`fio.py:768-779`) | NV | NV | NV | NV além do contrato da casca | Pessoa |
| `processar_post_fio`: geofence | Delega autorização/recusa (`fio.py:791-803`) | NV | NV | NV | RBAC antes da delegação (`fio.py:799-801`) | Pessoa |
| `reapontar_resolvedora` | C; sem colisão, Ch → UPDATE P. Com colisão, C → D → Ch → P; alteração das FKs conforme necessidade (`fio.py:1185,1220-1222,1045,1259-1265`) | `fio.py:1177`, sem savepoint | Sim para P e estado do destino; R para dono quando passa pela costura (`fio.py:1186,1049-1053`) | Save/lavra e outbox de célula anterior e nova (`fio.py:1262-1269`) | Dono do destino, fato livre, C6, R, não desligado | Serviço |
| `salvar_costura` | UPDATE P por `save`; FKs alteradas conforme campos (`fio.py:1104-1105`) | Atomic próprio quando religa célula; atomic exte

[truncado em 20000 de 34800 caracteres]

## 20/12 16:45 · sessao bece380863fc · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar o rastreio dos chamadores que conservam ContadorPauta travado depois de escrever Pauta | onde: app/chamados/services/fecho_runtime.py:130-142

# MAPA-TRAVAS — ORDEM-GLOBAL-CONTADORPAUTA

## 1. Resultado

**Existe inversão da ordem de aquisição entre Pauta e ContadorPauta.**

- Escrita comum de Pauta: Pauta → ContadorPauta. `app/pautas/services.py:203,211,238,270,295,317,392`.
- Fechamento E4B com recusas: ContadorPauta → advisory por competência → INSERT de Pauta. `app/chamados/services/fecho_runtime.py:130-142`.
- Emissão de pauta por cadastro sem turno: Colaborador → Pauta → ContadorPauta. `app/chamados/services/fabrica_da_celula.py:383-396`.
- A inversão envolvendo **o mesmo registro de Pauta**, necessária para caracterizar determinado ciclo de espera entre essas portas, permanece [nao verificado].
- Aquisição de Colaborador novo depois de adquirir ContadorPauta, considerando todos os chamadores externos do fechamento: [nao verificado].

Portanto, a existência de uma ordem global válida para todos esses escritores permanece [nao verificado].

## 2. Ordem central e alcance da guarda existente

Abreviações utilizadas nas tabelas:

| Símbolo | Entidade | Aquisição explícita pela porta central |
|---|---|---|
| C | Colaborador | `app/chamados/models.py:3304` |
| D | DisputaSupervisao | `app/chamados/models.py:3315-3319` |
| Ch | ChamadoColaborador | `app/chamados/models.py:3331-3333` |
| Q | PerguntaDisputa | `app/chamados/models.py:3338-3340` |
| P | Pauta | UPDATE/INSERT indicado em cada porta |
| CP | ContadorPauta | `app/pautas/services.py:375,392` |

`PerguntaDisputa.trava_na_ordem` exige transação aberta pelo chamador, admite uma trava anterior opcional de retrato HE e adquire C → D → Ch → Q, ordenando por PK dentro de cada classe. C usa `select_for_update(no_key=True)`. `app/chamados/models.py:3287-3342`.

A ordem está implementada dentro de cada chamada. A preservação dessa mesma ordem durante toda transação que realiza chamadas sucessivas depende do universo previamente travado. `app/chamados/models.py:3267-3272,3302-3340`.

### O que exatamente a guarda exige

| Função | Contrato constatado |
|---|---|
| `_registrar_travados` | Registra os C solicitados depois da aquisição central, por sentinela na fila `on_commit` da conexão. `app/chamados/models.py:3304-3306`; `app/chamados/services/trava_do_colaborador.py:74-84`. |
| `colaboradores_travados` | Recupera os IDs registrados na transação corrente. Fora de atomic, conjunto vazio. `app/chamados/services/trava_do_colaborador.py:55-62`. |
| `estampa_das_travas` | Distingue aquisições de transações diferentes, inclusive para o mesmo C. `app/chamados/services/trava_do_colaborador.py:65-71`. |
| `exigir_colaboradores_travados` | Confere inclusão dos IDs solicitados no registro corrente. Recusa por exceção quando falta algum. Conjunto vazio passa. `app/chamados/services/trava_do_colaborador.py:92-100`. |
| `donos_relidos_sob_a_trava` | Confere a guarda e entrega C com Empresa relida. Recusa também ID registrado cuja linha está ausente. `app/chamados/services/trava_do_colaborador.py:103-143`. |
| `empresa_relida_na_instancia` | Atualiza Empresa e situação na instância de C recebida. `app/chamados/services/trava_do_colaborador.py:146-151`. |
| `entregar_dono_relido` | Atualiza a FK de C em cache ou entrega a instância relida integralmente. `app/chamados/services/trava_do_colaborador.py:154-159`. |
| `leitura_de_donos_do_ato` | Compartilha releituras por aquisição durante o ato. `app/chamados/services/trava_do_colaborador.py:20-30,113-123`. |

A guarda verifica o registro de C. A ordem relativa de CP, P, Empresa, CelulaDia e demais entidades está fora das verificações executadas por ela. `app/chamados/services/trava_do_colaborador.py:92-100`.

## 3. Tabela de escritores

### 3.1. Pauta e ContadorPauta

Nesta tabela, referências `services.py` e `models.py` sem outro diretório correspondem respectivamente a `app/pautas/services.py` e `app/pautas/models.py`.

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| View `escrever` / serviço `escrever` | INSERT P `services.py:203` → CP get_or_create e UPDATE `:390-395` | `services.py:175` | Não. Remetente e contexto `:180,191,449-471` | Auditoria síncrona `:407-411` | Validações `:180-188` | Pessoa, `app/pautas/views.py:72-82`; também serviço de máquina |
| View `responder` / serviço `responder` | INSERT P filha `services.py:203` → CP UPDATE `:392`. FK P pai `models.py:101`, momento de aquisição [nao verificado] | `services.py:175` | Não. Pai previamente lido `:217-223` | Auditoria síncrona `:407-411` | Validações de escrita `:180-188` | Pessoa, `app/pautas/views.py:109-115` |
| View `lida` / `marcar_lida` | UPDATE P `services.py:238` → UPDATE CP `:392` | `services.py:226` | Não. Decisão `:236`, refresh posterior `:239` | Auditoria síncrona `:407-411` | `e_destinatario` `:245-252` | Pessoa, `app/pautas/views.py:93-95` |
| View `feita` / `marcar_feita` | UPDATE P `services.py:270` → UPDATE CP `:392` | `services.py:255` | Não. Decisão `:263-268`, refresh posterior `:272` | Auditoria síncrona `:407-411` | `e_destinatario` `:263` | Pessoa, `app/pautas/views.py:101-103` |
| `marcar_feita_pelo_sistema` | UPDATE P `services.py:295` → UPDATE CP `:392` | `services.py:278` | Não. Estado prévio `:292-296`, refresh posterior `:297` | Auditoria síncrona `:407-411` | Idempotência por `feito_em` `:292` | Máquina `:279-286` |
| View `cancelar` / serviço `cancelar` | UPDATE P `services.py:317` → UPDATE CP `:392` | `services.py:303` | Não. Decisão `:311-316`, refresh posterior `:318` | Auditoria síncrona `:407-411` | Autoria `:311` | Pessoa, `app/pautas/views.py:120-123` |
| `lavrar` | CP get_or_create `services.py:390` → UPDATE CP `:392` | Sem atomic próprio `:382-397` | Não. COUNT calculado antes do UPDATE `:394-395` | Escrita do contador `:392-395` | Validação do alvo `:384-385` | Cron, `app/config/crons.py:417` |
| Comando `lavrar_pautas` | CP get_or_create e UPDATE `services.py:390-395` | `services.py:382-397`, externo [nao verificado] | Não, mesma leitura de COUNT | Banco | Validação do alvo `:384-385` | Cron, `app/pautas/management/commands/lavrar_pautas.py:23-51`; `app/config/crons.py:417` |
| Serviço `travar_contador` | CP get_or_create `services.py:374` → CP FOR UPDATE `:375` | `services.py:373`, savepoint=False | Sim, linha do contador `:375-376` | Banco | Existência `:377` | Chamado por E4B `app/chamados/services/fecho_runtime.py:131` |
| `pauta_cadastro_sem_turno` | C `app/chamados/services/fabrica_da_celula.py:384` → INSERT P `services.py:203` → CP UPDATE `:392` | `app/chamados/services/fabrica_da_celula.py:383` | Parcial. Dedup relido `:386`, nome da instância recebida `:392` | Escrita e auditoria no atomic | `trava_na_ordem` e dedup `:384-386` | Fábrica e comando `app/escala/management/commands/lavrar_previsto_cego.py:82` |
| `pauta_dp_do_limbo_exportado` | INSERT P `services.py:203` → CP UPDATE `:392`; travas anteriores [nao verificado] | `services.py:175` | Não. Célula/motivos recebidos `app/chamados/services/fabrica_da_celula.py:278-286` | Auditoria síncrona | Dedup `:279` | Máquina, `app/chamados/services/fabrica_da_celula.py:217,281` |
| `resposta_tardia.receber` | Nota → auditoria → eventual P → CP. `app/chamados/services/resposta_tardia.py:53-66`; `services.py:203,392`. Travas anteriores [nao verificado] | `services.py:175`; externo [nao verificado] | Não, status/CelulaDia `app/chamados/services/resposta_tardia.py:35-46` | Nota e auditoria `:53-55` | Status/veredito `:35-46` | Colaborador `:31-71` |
| `competencia_trancada.encerrar` | Transições Ch e D → eventual pauta final P → CP. `app/chamados/services/competencia_trancada.py:207-261`; `services.py:203,392` | `app/chamados/services/competencia_trancada.py:207,222`; `services.py:175` | Parcial [nao verificado]. Pauta usa relatório `:190,247-253` | Pauta síncrona `:236-261` | Dedup `:247-249` | Serviço público `:188`; origem [nao verificado] |
| `passivo_validado._trabalhar_o_par` | Plantio → regeneração → eventual P → CP. `app/chamados/services/passivo_validado.py:542-562`; `services.py:203,392`. Ordem anterior [nao verificado] | Externo [nao verificado] | [nao verificado] | Pauta `:555-562` | [nao verificado] | Serviço `:521-565` |

**FK relevantes.** As âncoras de Pauta são campos textuais. Portanto, o INSERT de Pauta por âncora de colaborador ou competência, por si só, não referencia C ou Ch por FK. Existem FK de pai-Pauta e usuário, e FK de usuário em ContadorPauta. O instante efetivo das travas dessas FK permanece [nao verificado]. `app/pautas/models.py:78,82-87,101,106,159`.

### 3.2. Fechamento E4B

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `transicionar_com_pauta`, com `ato=` | Travas do ato primeiro → CP → advisory por competência em ordem crescente → INSERT P. `app/chamados/services/fecho_runtime.py:164-171,130-142`. C/D/Ch/Q dependem do ato | `fecho_runtime.py:164` | Parcial. Competência calculada a partir da Empresa da instância da pergunta `:118-127` | P escrita na transação do ato `:171` | Contexto de recusas e dedup `:161-171,135-142` | Humano ou automático conforme chamador |
| `transicionar_com_pauta`, sem `ato=` | C → D → Ch no caminho de gravação de estado → CP → advisory → P. `app/chamados/models.py:315-337`; `app/chamados/services/fecho_runtime.py:181-188,130-142` | `fecho_runtime.py:181` | Parcial. Decisão de transição e cálculo da competência `app/chamados/models.py:164-231`; `fecho_runtime.py:118-127` | P síncrona `fecho_runtime.py:188` | Gate da transição e dedup `:176-188,135-142` | Humano ou automático conforme chamador |
| `_escrever_pautas` | CP FOR UPDATE `app/pautas/services.py:375` → advisory `fecho_runtime.py:92` → INSERT P `app/pautas/services.py:203` → UPDATE CP reentrante `:392` | `fecho_runtime.py:130` | Não localmente quanto à Empresa. Lê `p.disputa.colaborador.empresa` antes do atomic local `:118-127` | Banco, síncrono `:130-142` | Dedup de lote vivo `:135-137` | Interno ao fechamento `:171,188` |

A função `_escrever_pautas` retorna antes de adquirir CP quando não há recusa com competência ancorada. `app/chamados/services/fecho_runtime.py:128-129`.

O advisory é transacional e usa chave derivada do marcador e da competência. `app/chamados/services/fecho_runtime.py:86-92`.

Dentro do trecho CP → advisory → P, a resolução da competência já ocorreu. Não foi constatada chamada de aquisição nova de C ou Ch nesse corpo. `app/chamados/services/fecho_runtime.py:118-142`. A sequência posterior no atomic de cada chamador continua [nao verificado].

### 3.3. Escritores de ChamadoColaborador

As referências `M:N` nas próximas três tabelas significam `app/chamados/models.py:N`. Cada seta C/D/Ch/Q adquirida pela autoridade central corresponde às linhas 3304, 3315, 3331 e 3338 desse mesmo arquivo.

| Porta | Ordem real | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `fechar` | Delega ao fechamento com Pauta `M:505-508` | `fecho_runtime.py:181` | Conforme transição | Eventual Pauta síncrona `fecho_runtime.py:188` | Gate | Pessoa/sistema [nao verificado] |
| `transicionar` | C → D → Ch `M:325-326` → UPDATE Ch `M:337` | `M:142,315` | Parcial. Terminal decide antes da trava `M:164-231` | Trilha e signals `M:330-337` | Gate de transição `M:164-231` | Pessoa/sistema [nao verificado] |
| `_gravar_estado` | C → D → Ch `M:325-326` → UPDATE Ch `M:337` → eventual relavra Q `M:350-357` | `M:315` | Parcial. Pergunta viva consultada antes do atomic próprio `M:240-260` | Evento e signals síncronos `M:330-337` | Ordem central e veto `M:240-260` | Interno |
| `reconciliar` | C → D → Ch `M:798` → UPDATE Ch `M:337` | `M:705` | Estado sim `M:718-727,798`; cadastro integral [nao verificado] | Signals | Gate `M:718-727` | Sistema/pessoa [nao verificado] |
| `cancelar` | C → D → Ch `M:798` → UPDATE Ch `M:337` | `M:874` | Estado relido `M:866-881,798` | Signals | Gate | [nao verificado] |
| `analisar` | C → D → Ch `M:798` → UPDATE Ch `M:337` | `M:896` | Estado relido `M:893-902,798` | Signals | Gate | [nao verificado] |
| `encerrar` | C → D → Ch `M:798` → UPDATE Ch `M:337` | `M:1837` | Estado relido; cadastro [nao verificado] | Signals | Pergunta viva `M:1843` | Cascata/ajuste `M:1831` |
| `encerrar_por_competencia_trancada` | C → D → Ch `M:798` → UPDATE Ch `M:337` | `M:1854` | Estado relido; cadastro [nao verificado] | Signals | Pergunta viva `M:1863` | Serviço |
| `abrir` | C `M:1001` → eventual INSERT Ch `M:1070`; ramo renascer `M:1020-1024` | `M:998` | Parcial. Veto recebe C anterior `M:1060-1066,1244-1245` | Trilha e evento de célula no atomic `M:1072-1079` | Recusa de nascimento/dedup `M:1003-1005` | Emissor/cron `M:955-956` |
| `criar` | C `M:1164` → INSERT Ch `M:1196` | `M:1156` | Parcial. Instância anterior no veto `M:1177-1182,1244-1245` | Evento de célula `M:1197-1200` | Recusa de nascimento `M:1165` | Humano/auditoria `M:1158-1161` |
| `renascer` | Ordem do repasse → ordem central da gravação de estado. `M:1105`; `app/chamados/services/disputa_emissao.py:1098-1129` | `M:1082` | Sim, Ch e C `M:1560-1567` | Nota `M:1124-1125` | Situação/cascata/tranca/veto `M:1106-1119` | Automático `M:1113-1116` |
| `reabrir` | C → D → Ch → Q pelo repasse, seguido de gravação Ch e eventual ressurreição Q. `M:1476,1547,1557,1560-1567`; `app/chamados/services/disputa_emissao.py:1114-1129` | `M:1466` | Sim `M:1477-1493,1567` | Nota/trilha e signals `M:1531-1547` | `donos_relidos_sob_a_trava` `M:1567` | Humano/automático `M:1472` |
| `ressuscitar_perguntas` | C → D → Ch → Q `M:1712` → Decisão `M:1741,1788` → UPDATE Q `M:1790-1791` → UPDATE D `M:1798-1800` | `M:1707` | Sim, universo relido `M:1735-1740` | Outbox `M:1793`, auditoria `M:1812-1824` | Desligamento, conferência de universo e guardas do lote `M:1713,1729-1740` | Reabertura/cartório `M:1655-1663` |
| `definir_prazo_sla` | C → Ch `M:540,644` → UPDATE Ch `M:645` | Chamador [nao verificado] | Não demonstrada. Decisão anterior `M:632-640` | Banco; signals [nao verificado] | `trava_a_ordem_para_escrever` `M:644` | [nao verificado] |
| `marcar_escalonado_dp` | C → Ch `M:540,663` → UPDATE Ch `M:664` | Chamador [nao verificado] | Não demonstrada. Estado anterior `M:657` | Push pelo chamador `M:651-653` | `trava_a_ordem_para_escrever` `M:663` | [nao verificado] | [nao verificado]
| `rebaixar` | Helper central C → Ch `M:540`; restante [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| `escalar_urgencia` | Corpo `M:567` localizado; ordem [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| `_rebaixar_sem_post_save` | Escritor localizado `M:672-679`; ordem completa [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| `anexar_ocorrencia` | Delega à porta de nota `M:1869-1880`; trava [nao verificado] | [nao verificado] | [nao verificado] | Nota | [nao verificado] | [nao verificado] |
| `apagar_em_ensaio` | DELETE Ch `M:623-625` | [nao verificado] | [nao verificado] | Banco | `exigir_banco_de_ensaio` `M:623` | Ensaio `M:620-625` |

FK de Chamado para C e CelulaDia localizadas em `app/chamados/models.py:52,64`. Momento efetivo de aquisição por FK [nao verificado].

### 3.4. Escritores de DisputaSupervisao

| Porta | Ordem real | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `fechar` | C → D → Ch `M:2314-2316` → destinos adicionais Ch `M:2348` | `M:2309` | Sim `M:2321-2326,2338` | Signal de fechamento `M:2168` | `entregar_dono_relido` `M:2326` | Sistema/admin `M:2156-2161` |
| `remover_motivo` | C previamente registrado exigido `M:2497-2501`; demais aquisições [nao verificado] | `M:2516` no trecho seguinte, associação integral [nao verificado] | [nao verificado] | [nao verificado] | `exigir_colaboradores_travados` `M:2501` | [nao verificado] |
| Escritor do trecho `M:2516-2522` | C → D → Ch conforme `trava_na_ordem` | `M:2516` | [nao verificado] | [nao verificado] | Ordem central `M:2518-2522` | Nome integral da porta [nao verificado] |
| `reabrir_admin` | C → D `M:2696` → UPDATE D `M:2669` | `M:2628` | Sim `M:2697-2698` | [nao verificado] | `dono_desligado_sob_trava` `M:2698` | Admin `M:2631-2639` |
| `reabrir_sistema` | C → D `M:2696` → UPDATE D `M:2687` | `M:2671` | Sim `M:2697-2698` | Nota síncrona `M:2688-2690` | `dono_desligado_sob_trava` `M:2698` | Sistema `M:2673` |
| `reabrir_por_colab` | C → D → Ch `M:2791` → reabertura Q `M:2811` → UPDATE D `M:2815` | `M:2788` | Sim `M:2795-2809` | Nota após atomic local `M:2816-2819` | Desligamento `M:2798` | Pessoa, HTML/API mencionados `M:2735-2738` |
| `anotar_contexto` | UPDATE D `M:2607` | Externo [nao verificado] | Não `M:2602-2607` | Banco | Condição em memória `M:2603` | Views/crons `M:2580-2585` |
| `renovar_contexto` | UPDATE D `M:2625` | Externo [nao verificado] | Não `M:2620-2625` | Banco | Condição em memória `M:2621` | [nao verificado] |
| `limpar_resolucao_residual` | UPDATE D `M:2841` | Externo [nao verificado] | Não `M:2837-2841` | Nota `M:2842-2848` | Condição em memória | Comando de passivo `M:2828-2831` |

### 3.5. Escritores de PerguntaDisputa e DecisaoPergunta

| Porta | Ordem real | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `PerguntaDisputa.abrir` | C `M:3501` → eventual D → Ch → Q no rechaveamento `M:3608-3611` → INSERT Q e Decisão `M:3685-3687` | `M:3468,3497` | Parcial `M:3503-3505,3555,3566-3567`; destino recebido `M:3547` | Auditoria síncrona `M:3691-3696` | Desligamento/dia do fato `M:3504,3534` | [nao verificado] |
| `abrir_conversa` | C `M:3501` → INSERT Q → Decisão `M:3685-3687` | `M:3468,3497` | Parcial | Auditoria síncrona | Contrato de saída `M:3472` | Admin `M:3444` |
| `carimbar` | UPDATE Q `M:5309,5331` → eventual INSERT Decisão `M:5335` | `M:3930,5322,4343` | Não demonstrada. Julgamento em memória `M:3904-3915` | Outbox `M:5354,4332-4336` | Exigência C no lote não vazio `M:5329` | [nao verificado] |
| `carimbar_identidade` | UPDATE Q via `M:3983,5309,5331` → eventual Decisão `M:5335` | `M:5322,4343` | Não demonstrada. Vetos `M:3967-3973` | Outbox `M:5354` | Exigência C no lote não vazio `M:5329` | Admin/dedup `M:3951-3953` |
| `fechar_por_admin` | Delega a carimbo de identidade `M:3741-3742` | Conforme carimbo | [nao verificado] | Outbox | Conforme carimbo | Admin |
| `fechar_por_desligamento` | Delega a carimbar `M:3753` | `M:3930` | [nao verificado] | Outbox | Cascata `M:3833-3835` | Sistema `M:3745` |
| `descarimbar` | UPDATE Q `M:4005,4347` | `M:4343` | Não `M:3999` | Outbox `M:4332-4336` | Estado em memória | [nao verificado] |
| `descarimbar_em_lote` | C já registrado `M:4093-4095` → UPDATE Q `M:4105-4107` | Chamador `M:4093-4095` | Parcial, filtros `M:4099,4105` | Eventos pelo chamador [nao verificado] | `exigir_colaboradores_travados`, cerca `M:4094,4097-4100` | [nao verificado] |
| `encerrar_por_fato_no_espelho` | UPDATE Q `M:4117,4347` | `M:4343` | Não `M:4114` | Outbox `M:4332-4336` | Via em memória | [nao verificado] |
| `encerrar_fantasma` | Delega carimbar `M:4128` | `M:3930` | [nao verificado] | Outbox | Via em memória/C6 `M:4125-4128` | Consumidor de evento `M:4122-4123` |
| `reabrir_por_competencia` | C `M:4156` → UPDATE Q `M:4161,4005` | `M:4150` | Parcial. Dono conferido, via em memória `M:4157-4159` | Outbox `M:4332-4336` | Desligamento `M:4157` | DP `M:4152` |
| `PerguntaDisputa.save` | UPDATE/INSERT Q `M:4347` | `M:4343` | Leitura simples do par resposta/carimbo `M:4365-4370` | Outbox síncrono `M:4332-4336` | Cerca somente quando ativa `M:4338-4342` | [nao verificado] |
| `DecisaoPergunta.registrar`, lote não vazio | C já travado `M:5329` → eventual UPDATE Q `M:5331` → INSERT Decisão `M:5335` | `M:53

[truncado em 20000 de 44383 caracteres]

## 20/12 16:42 · sessao bc0b7b96dd19 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: corrigir a fixture do T4 e encaminhar o defeito financeiro ja registrado ao dono do motor | onde: app/docs/BACKLOG.md:2328

## 1. Por que a célula transforma dois períodos em um?

A causa apresentada na D4 do construtor confere com a implementação atual.

1. A fixture configura uma escala `turno_partido`, com marcos 07:00, 12:00, 15:00 e 19:00. O `save()` deriva o modo de intervalo fixo pela presença dos dois horários internos. `app/ponto/tests/test_intervalo_identidade_f21d.py:423`, `app/escala/models.py:241`, `app/escala/models.py:928`

2. O vão de 180 minutos supera o limite de 120 minutos que caracteriza o turno partido. A escolha de `MotorTurnoPartido` é coerente com esse cadastro. `app/escala/servico_jornada.py:114`, `app/escala/servico_jornada.py:155`, `app/ponto/motor_calculo_v2.py:4151`

3. O motor declara `AUT_INTRA_MAX_S = 0` e `AUT_MARCOS_INTERVALO = False`. Retira os marcos internos da geometria entregue ao pareador, tanto do template quanto do DNA. `app/ponto/motor_calculo_v2.py:3384`, `app/ponto/motor_calculo_v2.py:528`

4. Entretanto, o fechamento entrega também os papéis publicados pela ata. `app/ponto/services/fechamento.py:404`, `app/ponto/motor_calculo_v2.py:553`

5. As duas luzes internas acesas recebem o papel `Xi`, independentemente do teto de duração. `app/ponto/turnos.py:1841`

6. O pareador transforma `Xi` em `_intra_dur=True`, `_intra_ata=True` e `_intra_declarado=True`. As batidas internas são consumidas pelo turno corrente. `app/ponto/turnos.py:1305`, `app/ponto/turnos.py:1378`

O resultado é:

| Batida | Com ata concorde | Sem célula |
|---|---|---|
| 07:00 E | Abre | Abre P1 |
| 12:00 S | Interna `Xi` | Fecha P1 |
| 15:00 E | Interna `Xi` | Abre P2 |
| 19:00 S | Fecha | Fecha P2 |

Essa diferença decorre diretamente da prioridade do papel da ata e da desativação da inferência de pausa por duração no Partido. `app/ponto/turnos.py:394`, `app/ponto/turnos.py:1305`, `app/ponto/turnos.py:1389`, `app/ponto/turnos.py:1409`

O adaptador entrega um período por turno pareado. A exclusão do Partido em `_periodos_pelo_marco` acontece depois desse pareamento e, portanto, conserva o período já fundido. `app/ponto/adaptador_motor.py:36`, `app/ponto/motor_calculo_v2.py:583`, `app/ponto/motor_calculo_v2.py:614`

O `1 != 2` do traceback fornecido é compatível com essa cadeia. A execução independente do teste permanece [nao verificado]. [nao verificado]

## 2. Origem histórica

Há evidência documental de que esse mecanismo antecede a obra.

- A R2b registra a introdução da cura `7b8329a1`, em 27/09, para uma noite contínua cuja pausa de 181 minutos excedia o teto de 180 minutos. `app/docs/BACKLOG.md:1267`
- O relato histórico atribui àquela cura a publicação dos papéis `Xi`, comparando-a com `7b8329a1~1`. `app/docs/RELATO-ARQUIVO.md:5576`
- O próprio Partido já descreve expressamente a exceção em seu comentário de implementação: *“marco de intervalo declarado segue absorvendo”*. `app/ponto/motor_calculo_v2.py:3397`

**Há ainda um registro específico do defeito financeiro anterior**, datado de 26/11:

> pausa Xi dentro do periodo do Partido conta como trabalhado

O item `PAUSA-INTERNA-NO-PARTIDO` registra inclusive um RED anterior e a decisão de manter somente o registro porque a sonda encontrara zero colaboradores nessa família. `app/docs/BACKLOG.md:2328`

A R2b foi motivada pela jornada contínua. Sua implementação atual aplica a absorção por `Xi` também ao Partido. O texto do corte apresentado no registro da R2b carece de decisão expressa sobre essa segunda família. `app/docs/BACKLOG.md:1267`, `app/ponto/turnos.py:1569`, `app/ponto/turnos.py:1841`

**Limite da prova histórica:** a cópia disponibilizada não possui metadados Git. A comparação direta com a BASE `5140f952b0851c62ee9f7da728ddbd1a40c54fcd`, o conteúdo exato do commit `7b8329a1b2` e a identidade do hash atual permanecem [nao verificado].

## 3. Qual lei determina a quantidade de períodos?

Encontrei as seguintes candidatas.

| Fonte | Texto | Questão que permanece |
|---|---|---|
| L-091 | “o motor e a geometria saem do DESENHO (vao entre blocos, cruza a meia-noite, jornada)” | Define o regime. Falta resolver a precedência da ata sobre a divisão dos blocos. `app/docs/LEIS.md:126` |
| L-087 | “o papel (E/S) sai da ata contra o DNA congelado” | Define a autoridade do papel. Falta definir se os marcos internos do Partido são bordas ou pausa. `app/docs/LEIS.md:121` |
| R2b | “ata com `hii` E `hfi` acesos = o par E a pausa, o teto NAO se aplica” | Resolve a pausa declarada no caso da noite contínua. Falta explicitar o conflito com o desenho partido. `app/docs/BACKLOG.md:1267` |
| L-032 | “o intervalo CADASTRADO sempre sai da jornada” | Determina o desconto financeiro, sem determinar a quantidade de períodos. `app/docs/LEIS.md:82` |
| L-131 | “todo o deficit de intra indenizada vai no periodo apos o ultimo vao reconhecido” | Determina o destinatário da indenização depois do reconhecimento dos períodos. `app/docs/LEIS.md:154` |
| Corte JUIZ-EH-TURNO-PARTIDO-ASSINADO | “juiz eh_turno_partido nasce” | Autoriza o juiz que identifica o regime. `app/docs/CORTES.md:422` |

Há uma contradição dentro da própria documentação do motor. A classe declara “Cada par E→S é independente” e “NÃO funde períodos do mesmo dia”, enquanto o método de montagem admite absorção da pausa declarada. `app/ponto/motor_calculo_v2.py:3388`, `app/ponto/motor_calculo_v2.py:3397`

**Não encontrei lei escrita que resolva expressamente essa colisão.** O veredito normativo de um ou dois períodos quando o Partido possui ata concorde permanece [nao verificado].

## 4. Dinheiro

Considerando o dia da fixture, em horário diurno, sem feriado, com a régua `relogio` utilizada por padrão. `app/ponto/tests/test_intervalo_regressoes_f17.py:70`, `app/ponto/motor_calculo_v2.py:4119`

O previsto líquido é:

**720 − 180 = 540 minutos.**

O juiz do previsto desconta integralmente a pausa fixa cadastrada. `app/escala/utils.py:2365`, `app/escala/utils.py:2499`

O ponto financeiro decisivo é que `MotorTurnoPartido.calcular_periodo` grava a duração entre as pontas efetivas como tempo trabalhado. A pausa reconhecida entra no segmento e no cálculo noturno, mas a duração trabalhada permanece bruta. `app/ponto/motor_calculo_v2.py:3412`, `app/ponto/motor_calculo_v2.py:3417`

### Resultado do motor, calculado estaticamente

| Rubrica | Um período absorvido | Dois períodos | Diferença |
|---|---:|---:|---:|
| Trabalhadas | 720 min | 300 + 240 = 540 min | +180 min |
| HE 50% | 120 min | 0 | +120 min |
| HE 100% normal | 60 min | 0 | +60 min |
| HE 100% feriado | 0 | 0 | 0 |
| Noturnas, relógio e legais | 0 | 0 | 0 |
| HE noturnas | 0 | 0 | 0 |
| Intrajornada indenizada | 0 | 0 | 0 |

Fundamentos da conta:

- **Trabalhadas:** `19 − 07 = 12 h`, contra `12 − 07 + 19 − 15 = 9 h`. `app/ponto/motor_calculo_v2.py:3412`, `app/ponto/motor_calculo_v2.py:3417`
- **HE:** `720 − 540 = 180 min`, distribuídos em 120 a 50% e 60 a 100%. Com dois períodos, `540 − 540 = 0`. `app/ponto/motor_calculo_v2.py:3463`, `app/ponto/motor_calculo_v2.py:3627`, `app/ponto/motor_calculo_v2.py:3641`
- **Noturno:** todos os horários estão fora de 22:00–05:00. `app/ponto/motor_calculo_v2.py:82`, `app/ponto/motor_calculo_v2.py:1114`
- **Intrajornada:** com um período, o laço de indenização do Partido ignora o dia. Com dois, o vão reconhecido de 180 minutos satisfaz o mínimo cadastrado de 180 minutos. `app/ponto/motor_calculo_v2.py:3474`, `app/ponto/motor_calculo_v2.py:3486`, `app/ponto/motor_calculo_v2.py:3500`, `app/ponto/juiz_batida.py:180`
- **Interjornada:** os dois períodos pertencem ao mesmo dia de jornada. A guarda de 11 horas encontrada pertence à permuta de turnos. Não identifiquei rubrica de indenização de interjornada nesse caminho de cálculo. `app/ponto/motor_calculo_v2.py:3463`, `app/ponto/portas/celula.py:1070`, `app/folha/export.py:455`

Existe também uma divergência potencial com o calculador. Sem decisão publicada e com a pausa absorvida sem desconto, ele recebe 720 minutos trabalhados e zero de pausa efetivamente descontada. Sua regra histórica pode então calcular 180 minutos de intra indenizada e zero de HE, porque o limite passa a 720. `app/ponto/calculador/alimentacao.py:35`, `app/ponto/calculador/regras.py:823`, `app/ponto/calculador/regras.py:903`, `app/ponto/calculador/regras.py:921`

São valores derivados por leitura, cuja confirmação executada permanece [nao verificado].

### Existe pagamento errado hoje?

A sonda fornecida, na janela de 21/09/2026 a 20/12/2026, informa:

| Motor | Vínculos |
|---|---:|
| Motor12x36ComEscala | 646 |
| MotorComercial | 315 |
| MotorIntermitente | 11 |
| MotorTurnoPartido e PartidoNoturno | 0 |

**Colaboradores alcançados pelo mecanismo específico do Partido nessa janela = 0**, segundo o dado fornecido.

Valores efetivamente pagos, exportados ou afetados fora da janela da sonda estão [nao verificado]. O precedente de novembro também ficou somente registrado pelo alcance zero. `app/docs/BACKLOG.md:2328`

## 5. O que T4 protege e qual fixture usar?

O contrato exercitado pelo T4 contém duas situações:

- Quando existe decisão válida de intervalo, `he_publicada` deve conter a soma integral dos períodos normais do dia.
- Quando nenhum período possui decisão, `he_publicada` deve ser `None`.

O consumidor implementa essa distinção ao reunir os períodos normais e somar suas cinco rubricas de HE. `app/ponto/calculador/alimentacao.py:611`, `app/ponto/calculador/alimentacao.py:720`

A asserção de dois períodos é importante porque obriga o teste a exercitar uma publicação composta. `app/ponto/tests/test_intervalo_identidade_f21d.py:370`

A bateria já possui também um cenário de decisões mistas, que exige a contribuição de todos os períodos, inclusive daqueles sem decisão própria. `app/ponto/tests/test_intervalo_identidade_f21d.py:466`, `app/ponto/tests/test_intervalo_identidade_f21d.py:477`

Quanto à produção observada:

- `Motor12x36ComEscala` herda o cálculo que consome e grava a decisão.
- `MotorComercial` consome essa decisão diretamente.
- `MotorIntermitente` herda o cálculo do 12x36, inclusive a resposta de conservação destinada à família fora da fatia.

`app/ponto/motor_calculo_v2.py:3350`, `app/ponto/motor_calculo_v2.py:3712`, `app/ponto/motor_calculo_v2.py:4030`, `app/ponto/motor_calculo_v2.py:4059`, `app/ponto/juiz_batida.py:1079`

Uma decisão conservada pode ser insuficiente para autorizar a publicação financeira. A lista de períodos com decisão, porém, contém os períodos cujo campo `decisao_intervalo` foi preenchido. `app/ponto/calculador/alimentacao.py:59`, `app/ponto/calculador/alimentacao.py:134`

Ocorrência real de dois períodos com `decisao_intervalo=None` entre os colaboradores da sonda está [nao verificado].

### Fixture proposta

Usar o Partido **sem célula**, caminho já suportado pela fixture compartilhada. `app/ponto/tests/test_intervalo_regressoes_f17.py:29`, `app/ponto/tests/test_intervalo_regressoes_f17.py:70`

Em `test_intervalo_identidade_f21d.py`:

1. Preparar com `sem_celula=True`.
2. Conservar o vínculo partido, horários internos e quatro batidas originais.
3. Suprimir a atualização do DNA e a emissão da ata nesse cenário.
4. Em `conferir_publicacao`, alimentar `{}` quando `self.cel` for `None`.
5. Conservar as asserções de dois períodos, ausência de FT, ausência de decisões e `he_publicada is None`.

Os dois sítios da alteração seriam `app/ponto/tests/test_intervalo_identidade_f21d.py:376` e `app/ponto/tests/test_intervalo_identidade_f21d.py:423`.

Essa fixture exercita a ramificação sem ata documentada pelo próprio pareador. Os parâmetros do Partido impedem a absorção por duração. `app/ponto/motor_calculo_v2.py:542`, `app/ponto/turnos.py:394`

A passagem do teste após essa alteração permanece [nao verificado]. [nao verificado]

## 6. Veredito e encaminhamento

**Classificação recomendada: (b), defeito anterior documentado, com alcance zero na produção medida.** A origem está na combinação da absorção por `Xi` com o cálculo bruto do período partido. O registro específico do defeito financeiro já existe desde novembro. `app/ponto/turnos.py:1305`, `app/ponto/motor_calculo_v2.py:3417`, `app/docs/BACKLOG.md:2328`

A classificação cronológica perante a BASE exata permanece [nao verificado]. O material disponível sustenta a anterioridade histórica do mecanismo e do relato do defeito.

Para a conclusão desta obra, cabe também o encaminhamento descrito em **(a)** quanto à fixture, pois a família escolhida pelo T4 tem zero representantes na produção medida.

| Arquivo | Encaminhamento |
|---|---|
| `app/ponto/tests/test_intervalo_identidade_f21d.py:423` | Corrigir a fixture conforme descrito, preservando integralmente a asserção. |
| `app/docs/BACKLOG.md:2328` | Complementar o registro existente com o cenário 720/540, a nova sonda de zero colaboradores e a pergunta sobre a geometria do Partido. |
| `app/ponto/turnos.py:1841` | Sítio da decisão de absorção a examinar após resposta da lei. |
| `app/ponto/motor_calculo_v2.py:3417` | Sítio do defeito financeiro. Eventual alteração depende de aval explícito do Ronald. |
| `app/ponto/calculador/alimentacao.py:720` | Manter o contrato de publicação integral de HE protegido pelo T4. |

A pergunta ao Ronald fica delimitada:

> Em turno partido com vão cadastrado superior a 120 minutos e `hii`/`hfi` acesos na ata, devem existir dois períodos independentes ou um período com pausa descontada?

As duas respostas precisam preservar os 540 minutos efetivamente trabalhados neste exemplo. A determinação dos períodos ainda carece de corte específico. `app/escala/utils.py:2499`, `app/docs/BACKLOG.md:1267`, `app/docs/LEIS.md:126`

**Execução:** somente leitura. Nenhum arquivo foi criado, editado ou apagado. Uma janela inicial de leitura excedeu as aproximadamente 120 linhas pedidas.

## 20/12 16:41 · sessao 7244149ecc6d · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: achado | proximo: continuar com a cura da asserção literal | onde: app/ponto/tests/test_tela_gestao_he_filtros.py:397

## 1. Causa dos dois vermelhos

| Volta | Causa |
|---|---|
| m6 | A asserção da linha 392 esperava “ainda não entregues”, enquanto a tela passou a dizer “ainda não pagas”. Diagnóstico sustentado pelo diff x_1 e pela localização da falha em x_2. | [nao verificado]
| m7c | A linha 392 foi corrigida, mas a linha 397 continuou esperando “já foram entregues”. A tela diz “já foram pagas”. Falha confirmada pelo traceback de x_2 e por `app/templates/relatorios/index.html:129`. |

**Mesma origem nas duas voltas.** A migração de K6 para K10 alterou o vocabulário do produto, e a atualização das asserções ficou incompleta. Os dois vermelhos apresentados têm causa textual. (`app/ponto/services/gestao_he.py:475–478`, `app/templates/relatorios/index.html:129–130`).

O traceback completo de m6 está [nao verificado].

### Conferência de todas as asserções até o fim do método

Arquivo `app/ponto/tests/test_tela_gestao_he_filtros.py`.

| Linha | Asserção | Conferência |
|---|---|---|
| 387 | Total de um dia sem decisão na Gestão de HE | Compatível com o retrato de 9 minutos preparado nas linhas 378–381. |
| 389 | Link para Gestão de HE | Presente em `app/templates/relatorios/index.html:113`. |
| 390 | Ausência de “no que já foi lavrado.” | Compatível com `app/templates/relatorios/index.html:130`. |
| 392 | “nos retratos das competências ainda não pagas.” | Correspondência literal em `app/templates/relatorios/index.html:130`. |
| 396 | Link para Gestão de HE após a segunda exportação | Presente em `app/templates/relatorios/index.html:113`. |
| 397 | “As competências corrente e anterior já foram entregues.” | **Vermelho.** A linha 129 do template emprega “pagas”. |
| 398 | Ausência de “Nenhum dia sem decisão” | Compatível. O ramo `todas_pagas` da linha 129 exclui o `elif` da linha 130. |

**Terceira falha textual previsível: nenhuma.** A linha 398 é a última asserção do método e está coerente com o template. Sua aprovação em execução permanece [nao verificado]. (`app/ponto/tests/test_tela_gestao_he_filtros.py:398`, `app/templates/relatorios/index.html:129–130`).

## 2. A frase nova diz a verdade?

Sim, nos três casos, conforme o significado de pagamento estabelecido pelo K10.

| Situação | K10 | Efeito sobre o card |
|---|---|---|
| TXT vigente | Paga, fonte `exportacao` | Competência excluída da leitura. |
| Marca externa ativa | Paga, fonte `paga_fora_do_sistema` | Competência excluída da leitura. |
| Nenhum dos dois | Ainda não paga | Competência elegível para leitura do retrato. |

Fundamento em `app/folha/services/competencia_paga.py:52–69`, `app/ponto/services/he_pendente_lavrado.py:341–346` e `app/ponto/services/gestao_he.py:475–497`.

A declaração de que ambas foram pagas exige empresas visíveis e ausência de competências elegíveis. Retrato ausente recebe aviso próprio. (`app/ponto/services/gestao_he.py:495–519`, `app/templates/relatorios/index.html:129–132`).

Já existe teste que exercita pagamento externo, TXT vigente, ausência de pagamento, TXT revogado e desfazimento da marca, inclusive para a corrente e a anterior. (`app/folha/tests/test_consumidores_competencia_paga.py:44–59`, `:119–147`).

### Lei viva

- **L-002:** tela e contador devem ler a mesma autoridade. `app/docs/LEIS.md:60`.
- **CORTE-LU2-06-PAGA:** a competência 10/2026 das empresas 2, 3 e 4, paga externamente, deve ser tratada como paga pelo sistema. `app/docs/CORTES.md:636`.
- **COMPETENCIA-PAGA-UM-JUIZ:** paga significa exportação vigente **ou** marca de pagamento externo. A obra exige migração integral. `app/docs/BACKLOG.md:2546`.

Consequentemente, as duas frases corretas são as que já estão na tela. A redação decorre da definição da lei, embora a lei não prescreva literalmente as frases do card. (`app/docs/BACKLOG.md:2546`, `app/templates/relatorios/index.html:129–130`).

## 3. Censo dos resíduos

### Asserção que ficaria vermelha

Encontrei uma ocorrência da expectativa literal antiga ainda exigida por teste. [nao verificado]

- `app/ponto/tests/test_tela_gestao_he_filtros.py:397`.

### Terminologia antiga em testes relacionados [nao verificado]

| Arquivo e linha | Resíduo |
|---|---|
| `app/ponto/tests/test_tela_gestao_he_filtros.py:373,391` | Nome do método e mensagem diagnóstica empregam “entregue”. |
| `app/relatorios/tests/test_index_enxuto.py:109` | Nome antigo do teste. As asserções das linhas 114–119 já acompanham K10. |
| `app/chamados/tests/test_atalho_he_na_central.py:130,137,182,186,301,305,401` | Nomenclatura de entrega nos cenários de seleção. |
| `app/ponto/tests/test_retrato_he_competencia_anterior.py:2,7–8,25–36` | Descrição do universo ainda baseada em exportação. |
| `app/ponto/tests/test_foto_x_vivo.py:2,6,9,50` | Descrição anterior à ampliação para pagamento externo. |
| `app/ponto/tests/test_ponta_pequena_na_borda.py:7–15,83–112` | Documentação antiga de K6. A asserção da linha 107 já emprega `competencia paga`. |
| `app/escala/tests/test_f3_beco1_folga_na_lista.py:9,162–173` | Descrição antiga do juiz e dos cenários. |

Esses resíduos incluem nomes e mensagens diagnósticas de casos que efetivamente utilizam TXT. Sua presença, isoladamente, não demonstra uma nova falha de execução. (`app/chamados/tests/test_atalho_he_na_central.py:298–305`, `app/ponto/tests/test_retrato_he_competencia_anterior.py:25–36`).

### Textos de produto e operação

- `app/templates/relatorios/index.html:112,129–130` — terminologia corrigida.
- `app/templates/chamados/painel_gestao.html:108–119` — utiliza os atalhos e números preparados pelo serviço, sem repetir a frase antiga.
- `app/ponto/management/commands/lavrar_he_pendente.py:22` — ajuda do comando ainda descreve a anterior como “enquanto nao exportada”.
- `app/ponto/management/commands/recusar_ponta_pequena.py:34,55` — mesma descrição antiga.
- `app/chamados/services/vigia_fio.py:487–488` e `app/escala/services/cadastro_realidade.py:122` — comentários desatualizados sobre a seleção das competências.
- `app/ponto/management/commands/marcar_abandono_provisorio.py:100–101,122` — conta competências pagas pelo K10, mas imprime “competencia entregue”. A expectativa correspondente permanece em `app/ponto/tests/test_abandono_nucleo.py:114`.
- `app/chamados/views_cobrar.py:95,109–114` — a prévia exclui pagamentos externos pelo consumidor K10, mas a resposta JSON omite a contagem específica `paga_fora`, produzida em `app/chamados/services/cobranca_folha.py:68–70`. Seu impacto visual está [nao verificado].

As referências a exportação em `app/templates/ponto/gestao_he_periodo_previa.html:31–35` e `app/templates/escala/plano_folgas.html:169–170` correspondem a consultas específicas sobre exportação e guarda. Suas fontes são `app/ponto/services/fechamento.py:1894–1916` e `app/escala/folgas.py:745–755`.

Nenhuma outra ocorrência literal da frase antiga ou de `todas_entregues` foi localizada nos templates e JS pesquisados. Exaustividade semântica para textos com outras formulações em toda a cópia [nao verificado].

## 4. Decisão do LAÇO

**DECIDIDO PELA LEI L-001/L-002/L-110: continuar com a cura do teste | contestável.** (`app/docs/LEIS.md:59–60,138`, `CLAUDE.md:212–219`).

### Alteração exata proposta

`app/ponto/tests/test_tela_gestao_he_filtros.py:397`

```diff
-        self.assertContains(relatorios, 'As competências corrente e anterior já foram entregues.')
+        self.assertContains(relatorios, 'As competências corrente e anterior já foram pagas.')
```

A asserção continua exigindo a frase completa, inclusive a identificação de ambas as competências. A verificação negativa da linha 398 continua exigindo a ausência da mensagem de zero pendências. (`app/ponto/tests/test_tela_gestao_he_filtros.py:397–398`).

A redução de escopo contrariaria a migração integral estabelecida no `app/docs/BACKLOG.md:2546`. O redesenho carece de defeito demonstrado nos dois vermelhos fornecidos, pois a seleção já consulta K10. (`app/ponto/services/gestao_he.py:475–478`).

**Quanto afeta:** a fixture reproduz uma empresa, um colaborador e nove minutos. (`app/ponto/tests/test_tela_gestao_he_filtros.py:378–385`). O impacto real em colaboradores e minutos por competência, exigido pelo corte LACO-MEDE-IMPACTO, permanece [nao verificado]. (`app/docs/CORTES.md:736`).

**Próximo passo:** corrigir a linha 397, executar o método inteiro e, após aprovação, repetir a suíte. O verde efetivo deverá ser comprovado pela execução. (`CLAUDE.md:212–219`). [nao verificado]

Leitura concluída sem alteração de arquivos. Suíte posterior à cura e estado de produção [nao verificado]. [nao verificado]

## 20/12 16:36 · sessao 14b333c7a67b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar REDs e mutantes e encaminhar D4 ao dono do motor | onde: app/ponto/turnos.py:1841

## 1. Construção

| Decisão | Resultado |
|---|---|
| D1 | Proteção da ata entregue limitada à mudança de duração comprovada pela impressão. `app/ponto/services/cartorio.py:1478` |
| D2 | Impressão escalar de 64 caracteres com dois componentes verificáveis. `app/ponto/services/cartorio.py:595` |
| D3 | Reprodução da impressão anterior à f21d, inclusive na versão 6. `app/ponto/services/cartorio.py:1486` |
| D4 | **Achado no produto.** Expectativa de dois períodos confirmada pelo contrato do motor. `app/ponto/motor_calculo_v2.py:3383` |
| D5 | Dependências incluídas na bancada em memória. `app/ponto/tests/test_e3_nb_impressao_memoria.py:182` |
| D6 | Composição medida registrada. Contadores preservados em 8 e 46. `app/core/tests/test_medida_turno_do_par.py:139,189` |

### D1–D3 — Impressão e proteção da ata

A representação escolhida contém 47 caracteres hexadecimais do hash dos insumos comuns, um separador `:` e 16 caracteres hexadecimais do hash da duração. A família e o DNA integral participam do componente comum. O separador permite distinguir o formato anterior. `app/ponto/services/cartorio.py:595,607`

A comparação preserva a foto entregue quando o componente comum coincide e a duração mudou. Mudanças nos demais insumos seguem pelos portões existentes da lavra. `app/ponto/services/cartorio.py:1473,1487,1742`

A reprodução anterior à f21d utiliza a mesma função de impressão, na mesma versão, sem o argumento da duração. Fora do recorte escalar, permanece a representação histórica de SHA-256. `app/ponto/services/cartorio.py:608,1486`

A prova de compatibilidade do carimbo antigo alcança os insumos que ele efetivamente registrava. Uma alteração de duração em carimbo monolítico produzido pela própria f21d não pode ser identificada separadamente a partir daquele hash. Sua ocorrência em produção está **[nao verificado]**.

A fonte da duração continua sendo `insumos_intervalo_duracao`, compartilhada com o juiz que publica as faltas escalares. `app/ponto/juiz_batida.py:342,848` e `app/ponto/services/cartorio.py:1448`

### D4 — Achado no turno partido

Para E07:00, S12:00, E15:00 e S19:00, o comportamento declarado pelo `MotorTurnoPartido` é produzir dois períodos independentes, de 300 e 240 minutos. O motor declara `AUT_INTRA_MAX_S = 0` e `AUT_MARCOS_INTERVALO = False`. `app/ponto/motor_calculo_v2.py:3383,3401`

A fixture efetivamente configura uma janela fixa. O `save()` deriva esse modo da presença dos dois horários. `app/ponto/tests/test_intervalo_identidade_f21d.py:423,429` e `app/escala/models.py:241,928`

A divergência está na alimentação do pareador:

1. O motor retira os marcos internos da geometria utilizada pelo pareador. `app/ponto/motor_calculo_v2.py:528`
2. A apuração também alimenta os papéis das batidas fornecidos pela ata. `app/ponto/services/fechamento.py:404,408`
3. As duas luzes internas acesas recebem o papel `Xi`, inclusive com teto de duração zero. `app/ponto/turnos.py:1841`
4. O pareador carimba `Xi` como batida interna e a absorve no período corrente. `app/ponto/turnos.py:1305,1378`

Isso explica o único período observado no traceback fornecido. O T4 conserva sua exigência de dois períodos. A D4 fica pendente de cura do produto, conforme o limite do brief. `app/ponto/tests/test_intervalo_identidade_f21d.py:374,438`

### D5 — Bancada em memória

Incluídas as constantes `VERSAO_INTERVALO_ESCALAR`, `VERSAO_RAZAO_SOBRA` e `REGRA_VERSOES`. O extrator passou a aceitar também `ast.AnnAssign`, forma utilizada pela declaração de `REGRA_VERSOES`. Todas as asserções existentes foram preservadas. `app/ponto/tests/test_e3_nb_impressao_memoria.py:56,65,182`

### D6 — Catraca

Medição realizada pela função real `censo`, que examina a composição estática do juiz. `app/core/medida_turno_do_par.py:344,380,447`

| Medida | Registrada na BASE | Medida atual |
|---|---:|---:|
| Composição | 97 | 98 |
| Pareadores | 8 | 8 |
| Derivações de dia | 46 | 46 |

- `insumos_intervalo_duracao` entrou por ser chamado na publicação das faltas escalares. Compõe o leitor da família e o leitor do intervalo cadastrado. `app/ponto/juiz_batida.py:342,848`
- `turnos_do_colab` já figurava como autoridade registrada e como membro de `COMPOSICAO_REGISTRADA`. Delega a carga e o julgamento ao carregador existente. O último elemento mostrado no traceback decorre do deslocamento da lista pela entrada adicional. `app/core/medida_turno_do_par.py:344`, `app/core/tests/test_medida_turno_do_par.py:241` e `app/ponto/turnos.py:1864,1876`

Nenhuma nova derivação de turno foi introduzida por essas funções. A composição registrada agora coincide integralmente com a medida. `app/core/tests/test_medida_turno_do_par.py:189`

## 2. REDs e controles

Todos em `app/ponto/tests/test_intervalo_identidade_f21d.py`.

| Caso | Resultado exigido e comportamento esperado na BASE |
|---|---|
| R1 — `test_R1_RED_volta_autorizada_entregue_relavra_o_dna` | Reversão pela porta real restaura DNA e ata de 240 minutos. A proteção ampla da BASE deixa a ata em 480. `:124,150` |
| R2 — `test_R2_RED_batida_nova_entregue_invalida_a_impressao` | Nova batida com duração, DNA e carimbos de regeneração e edição iguais exige relavratura. Na BASE, a proteção ampla impede o novo carimbo. `:153,168` |
| R3 — `test_T1_controle_entregue_conserva_a_foto` | Mudanças exclusivamente de duração preservam a foto integral. Controle da BASE. `:111,121` |
| R4 — `test_R4_carimbo_anterior_a_f21d_protege_so_com_os_mesmos_insumos` | Preserva o carimbo legado enquanto os demais insumos coincidem. Após batida nova, exige relavratura. A segunda etapa deve falhar na BASE. `:182,193` |
| R5 — `test_T1_RED_editar_duracao_invalida_a_ata_ordinaria` | Competência aberta relavra, publica as duas identidades e emite as perguntas. Controle da BASE. `:77,98` |
| R5 complementar — `test_R5_controle_aberta_com_carimbo_anterior_a_f21d_relavra` | Exige o mesmo resultado com carimbo anterior à f21d. `:196,204` |

A confirmação executada dos REDs, seus motivos e a morte dos mutantes permanece **[nao verificado]**.

## 3. Mutantes para o Code

Aplicação individual sobre a construção entregue. Execução **[nao verificado]**.

### M1 — D1 — Restaurar a proteção ampla

Matadores esperados: R1, R2 e a segunda etapa de R4. `app/ponto/tests/test_intervalo_identidade_f21d.py:150,168,193`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1484,7 +1484,7 @@
                 # O carimbo anterior à f21d já continha os demais insumos.
                 # Reproduzi-lo na mesma versão prova a compatibilidade legada.
                 reproduz = reproduz or cel.impressao == imprimir(regra=regra, intervalo_duracao=None)
-            if not reproduz:
+            if not reproduz and not intervalo_escalar:
                 return False
         if not _competencia_entregue(cel.data, exigir_trava=tinha_sem_hora):
             return False
```

### M2 — D2 — Restaurar a impressão monolítica

Matador esperado: R3, pela alteração indevida da foto entregue quando passam a valer 300 minutos de duração. `app/ponto/tests/test_intervalo_identidade_f21d.py:118`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -594,17 +594,7 @@
         partes.append('fora_vinculo:dp' if not classe_vinculo.dispensa_falta_de_batida else 'fora_vinculo:1')
     if (intervalo_duracao is not None and (dna or {}).get('intervalo_livre') is True
             and regra is not None and regra >= VERSAO_INTERVALO_ESCALAR):
-        import json
-
-        # A competência entregue precisa provar que só a duração mudou.
-        # A família e o DNA inteiro pertencem aos demais insumos. O separador
-        # distingue este carimbo de 64 caracteres do SHA-256 integral legado.
-        familia, duracao = intervalo_duracao
-        partes.append('familia_intervalo:%s' % familia)
-        partes.append('dna:%s' % json.dumps(dna, sort_keys=True, separators=(',', ':')))
-        comum = hashlib.sha256('|'.join(partes).encode()).hexdigest()
-        duracao_hash = hashlib.sha256(str(duracao).encode()).hexdigest()
-        return f'{comum[:47]}:{duracao_hash[:16]}'
+        partes.append('intervalo_duracao:%s' % (intervalo_duracao,))
     return hashlib.sha256('|'.join(partes).encode()).hexdigest()[:64]
 
 
```

### M3 — D3 — Suprimir a reprodução do carimbo legado

Matador esperado: primeira etapa de R4, que exige conservar a foto integral. `app/ponto/tests/test_intervalo_identidade_f21d.py:189`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1483,7 +1483,6 @@
                             and cel.impressao.startswith(comum + separador))
                 # O carimbo anterior à f21d já continha os demais insumos.
                 # Reproduzi-lo na mesma versão prova a compatibilidade legada.
-                reproduz = reproduz or cel.impressao == imprimir(regra=regra, intervalo_duracao=None)
             if not reproduz:
                 return False
         if not _competencia_entregue(cel.data, exigir_trava=tinha_sem_hora):
```

### M4 — D5 — Restaurar a extração incompleta da bancada

Matador esperado: `test_F1_costura_do_isento_e_unica`, pelo `NameError` já observado no anexo. `app/ponto/tests/test_e3_nb_impressao_memoria.py:213`

```diff
--- a/app/ponto/tests/test_e3_nb_impressao_memoria.py
+++ b/app/ponto/tests/test_e3_nb_impressao_memoria.py
@@ -62,8 +62,6 @@
         elif isinstance(no, ast.Assign) and any(
                 isinstance(alvo, ast.Name) and alvo.id in nomes for alvo in no.targets):
             nos.append(no)
-        elif isinstance(no, ast.AnnAssign) and isinstance(no.target, ast.Name) and no.target.id in nomes:
-            nos.append(no)
     exec(compile(ast.Module(body=nos, type_ignores=[]), str(ROOT / rel), 'exec'), ambiente)
 
 
@@ -179,7 +177,6 @@
             _completar_status=lambda *a: self.chamadas.append('completar_status'))
         extrair(CARTORIO, {'_julgar_colab_corpo', '_dia_novo_no_ato', 'impressao_insumos',
                           '_reescrita_da_folga_cobrada',
-                          'VERSAO_INTERVALO_ESCALAR', 'REGRA_VERSOES', 'VERSAO_RAZAO_SOBRA',
                           'HORIZONTE_SEM_ADESAO', 'sem_adesao_no_horizonte',
                           '_cob_parcial_da_impressao', 'dispensar_por_ausencia',
                           'DISPENSA_POR_JUSTIFICATIVA'},
```

### M5 — D6 — Retirar o registro da composição

Matador esperado: `test_CATRACA_composicao_congelada_exige_registro_no_mesmo_commit`. `app/core/tests/test_medida_turno_do_par.py:539`

```diff
--- a/app/core/tests/test_medida_turno_do_par.py
+++ b/app/core/tests/test_medida_turno_do_par.py
@@ -186,7 +186,6 @@
     'ponto/juiz_batida.py::_valorar_duracao_b1',
     'ponto/juiz_batida.py::_valorar_pausa',
     'ponto/juiz_batida.py::duracao_descontada_do_dia',
-    'ponto/juiz_batida.py::insumos_intervalo_duracao',
     'ponto/juiz_batida.py::intervalo_cadastrado',
     'ponto/juiz_batida.py::periodos_do_dia',
     'ponto/management/commands/gerar_celulas.py::_hhmm',
```

### M6 — Controle de alcance da D3 — Proteger também a competência aberta

Matador esperado: R5 complementar, pela ausência de relavratura do carimbo legado em competência aberta. `app/ponto/tests/test_intervalo_identidade_f21d.py:202`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1486,8 +1486,6 @@
                 reproduz = reproduz or cel.impressao == imprimir(regra=regra, intervalo_duracao=None)
             if not reproduz:
                 return False
-        if not _competencia_entregue(cel.data, exigir_trava=tinha_sem_hora):
-            return False
         if dias_entregues is not None:
             dias_entregues.add(cel.data)
         return True
```

D4 e D7 permanecem fora dos mutantes por ausência de construção nesses sítios.

## 4. Ramo `tinha_sem_hora`

**Sim.** A volta autorizada de um dia entregue cuja ata contém `marcos_intervalo_faltantes` também fica presa na fotografia anterior.

- A presença dessas faltas torna `tinha_sem_hora` verdadeiro e dispensa a comparação das impressões. `app/ponto/services/cartorio.py:1469,1471`
- A competência entregue determina o retorno que protege a ata. `app/ponto/services/cartorio.py:1489`
- A autorização `apesar_da_lavra` abre a porta da reversão do DNA. A chamada subsequente ao cartório recebe `forcar=True` e continua sujeita à proteção da ata. `app/ponto/portas/celula.py:1344,1393,547`

A repercussão financeira desse caso específico permanece **[nao verificado]**. O ramo foi preservado conforme a instrução de responder sem construir.

## 5. Verificações e entrega

- Base conferida pelo `git rev-parse HEAD`.
- Sintaxe conferida por `compile()` em memória, com `PYTHONDONTWRITEBYTECODE=1`, nos quatro arquivos alterados.
- `git diff --check` passou. [nao verificado]
- Composição AST medida e registro conferido. `app/core/medida_turno_do_par.py:447`
- Suíte, REDs executados, mutantes e homologação dos dois testes financeiros preexistentes **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/ponto/services/cartorio.py:507,1467, testemunha=app/ponto/juiz_batida.py:342,848, RED=app/ponto/tests/test_intervalo_identidade_f21d.py:124,153,182, quem-mais-le=cartório e recálculo disparado pela reversão (`app/ponto/portas/celula.py:547,1393`), juizes novos=0, padrao=fonte unica.

**Parecer do construtor:** D1–D3, D5 e D6 construídas. D4 permanece como achado de produto, com a asserção original preservada. A homologação cabe ao Code e ao verificador.

## 20/12 16:36 · sessao 6f18698c4f35 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as chamadas transitivas de escrita para fechar a ordem global | onde: app/chamados/services/limbo_folgas.py:267,313–324; app/chamados/services/regularizacao_ext.py:110,204,367–368

## 1. Mapa das portas de escrita

**Resultado parcial, dentro do teto de 14 comandos de leitura.** Há uma ordem explícita para as quatro entidades de atendimento em `app/chamados/models.py:3304–3338`. A ordem global envolvendo as demais entidades permanece [não verificado].

Para leitura da tabela, as referências com nomes abreviados de arquivos correspondem aos arquivos de `app/chamados/services/`, salvo `models.py`, `juizes.py`, `reconciliador.py` e `rejuncao.py`, que ficam em `app/chamados/`.

| Entidade | Aquisição na rotina comum `PerguntaDisputa.trava_na_ordem` |
|---|---|
| C — Colaborador | `select_for_update(no_key=True)`, por PK crescente. `models.py:3304` |
| D — DisputaSupervisao | `select_for_update()`. `models.py:3315` |
| Ch — ChamadoColaborador | `select_for_update()`. `models.py:3331` |
| P — PerguntaDisputa | `select_for_update(of=('self',))`. `models.py:3338` |

Cada ocorrência dessas entidades em uma sequência da tabela remete às aquisições acima, pela chamada indicada na respectiva linha. A aquisição depende dos argumentos efetivamente fornecidos à rotina (`models.py:3301–3338`). O registro do colaborador travado ocorre em `models.py:3306`.

### Limbo de folgas, materialização e passivo validado

| Porta | Entidades travadas/escritas na ordem encontrada | Atomic | Relê cadastro sob a trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `aplicar_sugestao` | Escrita de contexto/texto do Ch (`limbo_folgas.py:60–62`). Aquisições anteriores [não verificado]. | Sem atomic próprio no trecho `:50–63`. | Não, lê sugestão e contagem de escala antes da escrita (`:50–61`). | Atualização de contexto/texto (`:60–62`). Despacho externo [não verificado]. | Guarda C local [não verificado]. | [não verificado]. |
| `aceitar_sugestao` | Escrita de tipo de escala pela chamada `salvar_tipo` → Ch/Pauta por transição (`limbo_folgas.py:74–96`). Travas internas [não verificado]. | Atomic transitivo [não verificado]. | Não no corpo lido. Usa sugestão e TipoEscala de `:74–84`. | Auditoria `:87–89`, transição e nota `:91–96`. Outbox [não verificado]. | Guarda interna de `salvar_tipo` e transição [não verificado]. | Pessoa (`app/chamados/views.py:468`). |
| `reatar_perguntas_ao_limbo` | P/Ch pela chamada `reapontar_resolvedora` (`limbo_folgas.py:231–237`). Trava efetiva da chamada [não verificado]. | [não verificado]. | Não localmente. Seleciona e verifica se já está reatada antes da chamada (`:218–237`). | Reapontamento `:231–237`. | Elegibilidade e vínculo existente (`:218–237`). Guarda C transitiva [não verificado]. | Comando (`app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:118`). |
| `agrupar_furo` | C → D abertas → Ch pai/furo (`limbo_folgas.py:267`) → contexto `:268` → reapontamento de P `:274–275` → transição Ch/Pauta `:276–279`. Travas das últimas chamadas [não verificado]. | `:263`, savepoint `:270–281`. | Não. Decisão `agrupado_em` anterior (`:244–246`). | Nota após atomic próprio (`:284–286`). Outbox [não verificado]. | Trava C/D/Ch (`:267`). Guarda downstream [não verificado]. | Serviço chamado pelo agrupamento (`:295–324`). |
| `agrupar_furos_sob_limbo` | Seleção de pais/furos e chamadas a `agrupar_furo` (`limbo_folgas.py:295–324`). Ordem por furo conforme linha anterior. | Atomic de `agrupar_furo` (`:263`). | **Não.** Usa escala vigente, defeito e decisão de calar antes da trava (`:313–324`). | Conforme agrupamento (`:268–286`). | Predicados de elegibilidade e defeito (`:295–324`). | Comando (`app/escala/management/commands/apurar_furos_diarios.py:19`). |
| `devolver_absorvidas_da_ausencia_rejeitada` | C → D → Ch → P (`materializacao.py:1349–1353`) → reabertura P/D (`:1365–1372`). Trava própria de Ausencia [não verificado]. | `:1345`. | Parcial. Relê Ausencia, cobertura e perguntas (`:1355–1364`). Motivo construído antes (`:1343–1344`). | Evento dentro do ato (`:1373–1376`). | Interseção de perguntas e nova leitura da cobertura (`:1355–1364`). | Signal (`app/ponto/signals.py:301`), gesto DP descrito em `materializacao.py:1308–1323`. |
| `materializar_perguntas_validadas_da_disputa` | C → D → Ch → P (`materializacao.py:2474,2353`) → ramo Batida (`:1685–1693,1809–1821`) ou Ausencia (`:1882,1087–1095`) → P (`:2240`) → Ch/Pauta (`:1468–1471`) → fechamento final D (`:2492`). Aquisições transitivas [não verificado]. | Por P `:2472`, unidade de plantio `:2183`; cauda `:2492`. | Parcial. Relê P e entrega dono relido (`:2478–2487`), verifica universo/irmãs (`:2356–2366`). VinculoEscala e Posto integralmente relidos [não verificado]. | Auditoria/notas (`:1750–1773,1835,1930`); efeitos externos transitivos [não verificado]. | Entrega de dono relido, universo do plantio e reprovação com rollback (`:2481,2356–2366,2198–2201,2238`). | Administrativo (`:2430,2457`). |
| Ramo `_materializar_ausencia_de_resposta` | Criação de Ausencia (`materializacao.py:1126–1134`) → C no processamento de irmã (`:1164`) → decisão/carimbo P (`:1196,1217–1224`) → Ch/D (`:1247–1251`). Ordem anterior do chamador e trava de Ausencia [não verificado]. | Atomic por irmã `:1163`. Atomic abrangente anterior [não verificado]. | Parcial. Tipo/data definidos antes do atomic local (`:1121–1134`); relê dono, grupo e irmã (`:1167–1181`). | Evento após atomic interno (`:1235`). | Entrega de dono relido e nova conferência de escape (`:1167,1217–1224`). | [não verificado]. |
| `materializar_pendentes_aprovadas` | Carimbo de P (`materializacao.py:2539–2551`), evento `:2557`. Travas internas [não verificado]. | Sem atomic próprio demonstrado (`:2504–2557`). | Leitura local anterior ao carimbo (`:2539–2551`); eventual releitura na porta escritora [não verificado]. | Evento `:2557`. | Predicado/juiz da materialização (`:2539–2551`). Guarda C transitiva [não verificado]. | Signal (`app/chamados/signals.py:179`). |
| `reparar` — passivo validado | C → D → Ch → P (`passivo_validado.py:437`, `materializacao.py:2353`) → plantio (`passivo_validado.py:633`) → regeneração FechamentoMensal (`:549–551`) → escrita Pauta (`:554–565`). Travas reais dos três últimos estágios [não verificado]. | Por C/competência `:431–449,523–528`; cauda própria `:485`. | Sim para P/D/C/Empresa, classificação, dia e competência (`:438–445,496–510`). Cadastro completo de vínculo/posto [não verificado]. | Plantio, regeneração e pauta dentro do ato (`:431–449,523–565`). Outbox [não verificado]. | Universo do ato e `AtoDoPlantioMudou` (`:622–661`). | Comando (`app/chamados/management/commands/materializar_passivo_validado.py:68`). |
| `pauta_de_quem_saiu` | Porta localizada em `passivo_validado.py:266`. Ordem efetiva [não verificado]. | [não verificado]. | [não verificado]. | [não verificado]. | [não verificado]. | [não verificado]. |

### Regularização externa

| Porta | Entidades travadas/escritas na ordem encontrada | Atomic | Relê cadastro sob a trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `materializar_regularizacao_externa` | C, conjunto de donos (`regularizacao_ext.py:110`) → D → Ch → P (`:115`) → registrar/apagar/anotar Batida (`:67,139,157`) → UPDATE Item (`:144,167,192`) → UPDATE Regularização (`:204`) → Ch/Pauta (`:205–209`). Travas internas da Batida e Pauta [não verificado]. | `:104`. | Parcial. Relê conjunto dos donos, disputa e itens (`:111–127`); estado de `reg` consultado antes (`:53`). | Auditoria interna (`:82–94`), nota/transição (`:205–209`). Outbox [não verificado]. | Comparação de donos (`:112–114`), disputa aberta (`:121`). | Confirmação humana (`:98–102`). |
| `retomar_regularizacoes_confirmadas` | Por regularização, chama sequência da linha anterior (`regularizacao_ext.py:228`). | `:104`, por regularização. | Parcial. Seleção por estado e materialização anterior à chamada (`:222–228`). | Conforme materializador `:228`. | Conforme materializador `:228`. | [não verificado]. |
| `criar_regularizacao_externa` | Chamado.criar (`regularizacao_ext.py:240–249`) → INSERT Regularização com referência C/Ch (`:252–255`) → INSERT Item (`:257–261`). Ordem interna de `criar` e trava FK efetiva [não verificado]. | `:239`. | Não no trecho. Usa nome da instância (`:246–247`). | [não verificado]. | Aquisição/guarda C interna do chamado [não verificado]. | Serviço público (`:234`). |
| `abrir_lote` | C (`regularizacao_ext.py:321`) → criação da regularização (`:330`), conforme linha anterior. | `:320`. | Parcial. Relê lote (`:324–329`); entrega C recebido (`:330`). | [não verificado]. | `recusa_nascimento` (`:322`). | Supervisão (`:314`). |
| `recusar_regularizacao_externa` | UPDATE Regularização (`regularizacao_ext.py:271`) → nota Ch (`:277`). Travas da nota [não verificado]. | Sem atomic local em `:265–278`. | Não. Consulta estado recebido (`:268`). | Nota `:277`. Outbox [não verificado]. | Idempotência pelo estado (`:268`). | Colaborador (`:266`). |
| `adicionar_item` | Item `get_or_create` (`regularizacao_ext.py:337–339`). Trava FK de pai/alvo [não verificado]. | [não verificado]. | Consulta existência do item (`:337–339`); releitura de cadastro sob trava [não verificado]. | [não verificado]. | Guarda C local ausente no corpo `:334–340`. | [não verificado]. |
| `remover_item` | DELETE Item (`regularizacao_ext.py:347`). | [não verificado]. | Não. Usa PK recebido (`:345`). | [não verificado]. | Verificação do PK (`:345`). | [não verificado]. |
| `enviar_lote` | UPDATE Regularização (`regularizacao_ext.py:355`). | Sem atomic próprio em `:351–356`. | Não. Usa estado recebido (`:353`). | [não verificado]. | Estado recebido (`:353`). | [não verificado]. |
| `confirmar_e_materializar` | UPDATE Regularização (`regularizacao_ext.py:367`) → materializador (`:368`) → C (`:110`) → D/Ch/P (`:115`) → escritas do materializador. | UPDATE anterior ao atomic do materializador (`:367–368,104`). Atomic externo [não verificado]. | Não para o estado inicial (`:364`); parcial no materializador. | Conforme materializador (`:368`). | Checagem de estado (`:364`), trava C posterior (`:110`). | Pessoa, web/API (`:360–362`). |

### Relavra e validação

| Porta | Entidades travadas/escritas na ordem encontrada | Atomic | Relê cadastro sob a trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `relavrar` | UPDATE P (`relavra_via.py:127–128`). Aquisições anteriores [não verificado]. | Sem atomic próprio em `:106–139`. | Não localmente. Usa P fornecida e juiz `:117–126`. | Evento `:132–138`. Outbox [não verificado]. | Compara via derivada e mudança (`:118–122`). | Serviço público (`:106`). |
| `relavrar_dia` | Consulta P/Ch/D (`relavra_via.py:153–156`) → `relavrar` (`:157`) → UPDATE P (`:127`). | Sem atomic próprio em `:142–157`. | Não sob trava local (`:153–157`). | Evento `:132–138`. | Guarda C transitiva [não verificado]. | Serviço reativo (`:143`); origem efetiva [não verificado]. |
| `desfazer_carimbo_sem_lastro` | C dos dois donos → D → P (`relavra_via.py:234`) → descarimbar P (`:259`) → reabrir D (`:274`). Travas adicionais da reabertura [não verificado]. | Por P `:223`. | Sim, relê P/D/C/Empresa e CelulaDia (`:238–255`). Trava própria de CelulaDia [não verificado]. | Evento interno (`:261–265`). | `leitura_de_donos_do_ato` (`:223`), `donos_relidos_sob_a_trava` (`:249`), desligamento (`:250`). | [não verificado]. |
| `devolver_validacao_recusada` | C → D → Ch → P (`validacao.py:284–285`) → decisão/projeção P (`:309–313`) → eventual reabertura D (`:324`). | `:274` se necessário, `:306`. | Parcial. Relê campos da P e composição (`:286–297`), D (`:320`). | Evento dentro do ato (`:329–337`). | Resposta de hora, ausência de materialização e composição da validação (`:288–301`). | Validação/acervo (`:248–250`). |
| `devolver_paridade_bug_par_103` | C → D → Ch → P (`validacao.py:365`) → decisão/projeção P (`:387–392`). | `:364`. | Sim para P/D/C e reavaliação K6 (`:366–373`). Trava de Empresa/Fechamento [não verificado]. | Evento interno obrigatório (`:393–404`). | Predicado e K6 (`:367,371–373`). | Serviço de acervo (`:341–354`). |
| `devolver_instante_sem_texto_l130` | C → D → Ch → P (`validacao.py:466`, anexo x_2). Escrita da resposta descrita em `:448–451`. Continuação [não verificado]. | `:465`, anexo x_2. | [não verificado]. | Trilha descrita em `:449–451`. | `impedimento_estoque_l130` (`:415–439`). Aplicação final [não verificado]. | Comando de estoque (`:410–411`). |
| `validar_pergunta` | C/D/Ch/P pela trava do plantio (`validacao.py:759`, `materializacao.py:2353`) → decisão/carimbo P (`validacao.py:809,177–180`) → recálculo fechamento (`:820`) → par ou materialização (`:837–841`) → possível devolução/fechamento D (`:847–852`). Nova materialização após atomic (`:862`). Travas transitivas [não verificado]. | `:756`; savepoint do par `:683`; carimbo `:174`; recusa pós-rollback `:856`. | Parcial. Refresh P (`:760`), reavalia estado, cartão, resposta, implausibilidade e K6 (`:765–802,843`). | Beco e recálculo por `on_commit` descritos em `:748–752`. Chamada de recálculo interna `:820–821`; logs após atomic `:872,885,898`. | `travar_o_ato_do_plantio` (`:759`), guardas de cartão/resposta/K6 (`:765–802`). | Admin (`:717,795`). |
| Ramo `_aceitar_a_folga` | Aquisições C/D/Ch/P nas chamadas `validacao.py:560,592` do anexo x_2. Recálculo `:635–636`. Ordem completa e escritas intermediárias [não verificado]. | `:556,589`, anexo x_2. | [não verificado]. | Recálculo `:635–636`; demais [não verificado]. | [não verificado]. | Ramo de validação humana (`:799–800`). |
| `recusar_pergunta` | C (`validacao.py:1008`) → UPDATE P (`:1029`) → reabertura para correção (`:1032–1033`) → nota Ch (`:1037`). Travas da reabertura [não verificado]. | `:1007`. | Sim para P/C e reavaliação de cartão/disputa (`:1012–1024`). | Nota/evento/log `:1037–1049`; push FCM direto após atomic local `:1051–1054`. Atomic externo [não verificado]. | `_guarda` (`:980–998,1022`), cartão e D (`:1013–1021`). | Admin (`:935`). | [nao verificado]
| `conferir_data_do_fato` | C (`validacao.py:1101`) → UPDATE P (`:1115`). | `:1100`. | Sim para P (`:1102`), fato e desligamento (`:1105–1107`). Cadastro integral [não verificado]. | Log dentro (`:1116–1121`). | Justificativa, divergência e idempotência (`:1096–1112`). | Humano, view descrita em `:1071–1078`. |
| `validar_lote_classe_a` | C (`validacao.py:1199`) → ação de validar (`:1208`). Travas da ação conforme ramo de validação efetivamente chamado [não verificado]. | Por item (`:1196`). | Sim para P/D/decisões e reclassificação (`:1200–1207`). VinculoEscala/Posto [não verificado]. | Ação/log/nota descritos dentro do atomic (`:1198`). | Reclassificação sob C (`:1202–1207`). | Botão de tela e confirmação por admin (`:1147–1150`). |

### Reconciliador e rejunção

| Porta | Entidades travadas/escritas na ordem encontrada | Atomic | Relê cadastro sob a trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `retratar_com_motivo` | C → D → Ch (`reconciliador.py:580`); ramo CSF chama D/Ch/P (`:630`) → transição/Pauta (`:640,654`). Travas posteriores [não verificado]. | `:571,634`. | Parcial. Refresh do ponteiro de justificativa (`:589–593`), célula CSF (`:627–628`). | Rejeição de justificativas, resolução P e ocorrência (`:662–669`). | Retenção, cerca, CSF (`:593,599,628`). | Serviço alcançado pela batida/outbox (`:1881–1886`). |
| `retratar` | Entrada pública da retratação (`reconciliador.py:673–677`). Sequência do ato de retratar acima (`:580,630`). | `:571,634`. | Parcial (`:589–593,627–628`). | Conforme retratação (`:662–669`). | Conforme retratação (`:593,599,628`). | Batida/outbox (`:1881–1886`). |
| `retratar_perguntas_absolvidas_por_celula` | C (`reconciliador.py:732`) → D → Ch → P (`:739–747`) → carimbo (`:753`) → fechamento (`:773–777`). | `:726,752`. | Sim para seletor, C/Empresa, célula e decisões (`:734–736,749`). | Carimbo/fecho e signal (`:765–777`). Falha reaproveitada pelo outbox (`:721–725`). | **`exigir_colaboradores_travados`** (`:733`), tranca em lote (`:748`). | Batida (`:721–725,1868`) e cron outbox (`:1783`). |
| `reemitir_chamado_do_dia` | C (`reconciliador.py:1179`), ou trava preexistente (`:1133`) → abertura Ch (`:1209`) → costura (`:1253`). Travas de abertura/costura [não verificado]. | `:1177,1201`; costura após atomic próprio (`:1253`). | **Parcial.** Nova foto C/Empresa (`:1055,1183`); situação e alcance anteriores (`:1023,1153`). | Tentativa de lavra (`:1194`), abertura (`:1209`), costura (`:1253`). | `colaboradores_travados` (`:1133`), vetos (`:1056–1129,1183,1205`). | Serviço alcançado pela batida (`:1005,2087`). |
| `encerrar_orfas_pela_lampada` | C (`reconciliador.py:1458`) → `encerrar_fantasma` (`:1480`) → fechamento D (`:1504`). Travas internas [não verificado]. | Por item (`:1457`); fechamento posterior (`:1491–1505`). Atomic externo pelo consumidor (`:1703–1707`). | Parcial. Empresa relida (`:1464`), P e veredito frescos (`:1465–1469`). | Trilha interna (`:1482–1488`), fechamento posterior (`:1504`). | `empresa_relida_na_instancia` (`:1464`), veredito/teto (`:1469–1474`). | Cron outbox (`:1430,1795`). |
| `consumidor_exclusivo` | Advisory lock de sessão por chave derivada do schema (`reconciliador.py:1554,1568`), unlock `:1575`. | Sessão `:1567–1575`. | [não verificado]. | [não verificado]. | `pg_try_advisory_lock` (`:1568`). | Exclusão entre consumidores descrita em `:1557–1559`. Chamada efetiva [não verificado]. |
| `consumir_eventos_celula` | **Atomic 1:** EventoCelula SFU (`reconciliador.py:1754`) → recálculo financeiro (`:1760`). **Atomic 2:** C (`:1704`) → rejunção/retratações (`:1780–1803`). **Atomic 3:** C (`:1714`) → fábrica/HE (`:1717–1718`). **Depois:** UPDATE EventoCelula (`:1726,1732`) e DELETE (`:1740`). Travas internas financeiras [não verificado]. | `:1753` durable, `:1703,1713,1723`. | Parcial. C/Empresa lidos na etapa financeira (`:1758–1759`); C fresco nas etapas seguintes (`:1705,1715`). | Consumo de outbox, tentativa ou baixa (`:1723–1732`). | Falhas preservam eventos (`:1720–1732`); aquisição C nas etapas `:1704,1714`. | Cron por minuto (`:1281–1284`). |
| `semear_eventos_celula` | Emissão EventoCelula (`reconciliador.py:1636,1649`). Travas internas [não verificado]. | Sem atomic explícito no corpo `:1617–1651`. | Não sob C no trecho `:1628–1649`. | Outbox (`:1625,1636,1649`). | Deduplicação de pendente (`:1634,1647`). | Semeadura única (`:1618`). |
| `rejuntar_celula_dos_vivos` | Escrita da FK Ch→CelulaDia por `apontar_celula` (`rejuncao.py:107`, `vinculos.py:100–101`). Ordem da rotina interna de trava e aquisição efetiva do pai CelulaDia [não verificado]. | `vinculos.py:98`. | Não há releitura explícita dos candidatos/célula após trava nos trechos (`rejuncao.py:78–95`, `vinculos.py:96–101`). | Save FK dentro do atomic (`vinculos.py:101`). | Escopo dia, chamado vivo e célula existente (`rejuncao.py:59–62,88–95`). | Cron outbox (`reconciliador.py:1780`), regeneração (`rejuncao.py:36–42`). |
| `rejuntar_perguntas_dos_eventos` | C (`rejuncao.py:139`) → costura P (`:152–153`). Travas internas da costura [não verificado]. | `:138`. | Sim para célula, P, D e C/Empresa (`:140–149`). | Escrita de costura (`:153`). | Marco no espelho, competência e pergunta viva (`:144–150`). | Cron outbox (`reconciliador.py:1781`). |
| `lavrar_sem_turno_aberto` | Carimbo P (`reconciliador.py:410`) → fechamento D (`:417`). Travas internas [não verificado]. | Sem atomic próprio no corpo `:343–419`. | Decide antes da chamada escritora (`:365–403`). Releitura interna [não verificado]. | Carimbo e fechamento (`:410–418`), signal descrito em `:412–414`. | Motivo, resposta, materialização, turno e pergunta viva (`:365–403`). | Serviço alcançado pela batida (`:399–400,2085`). |
| `encerrar_com_retencao` | Transição Ch/Pauta (`reconciliador.py:547`). Travas internas [não verificado]. | Sem atomic próprio em `:536–551`. | Decisão de retenção anterior à transição (`:5

[truncado em 20000 de 39859 caracteres]

## 20/12 16:35 · sessao f1977a7bc4a3 · - · - · origem=Ronald (tmux)

**Achado principal:** há inversão entre Pauta → ContadorPauta nas escritas comuns (`app/pautas/services.py:238,270,295,317,392`) e ContadorPauta → Pauta no agrupador E4B (`app/chamados/services/fecho_runtime.py:131`, `app/pautas/services.py:375,203`). O conflito sobre a mesma linha de Pauta e a ocorrência simultânea em produção são [nao verificado]. As âncoras de Pauta são campos textuais (`app/pautas/models.py:82–87`).

### Tabela

Todos os caminhos seguintes chegam a `lavrar`, que obtém ou cria ContadorPauta e executa UPDATE (`app/pautas/services.py:390–395`). A trilha das escritas comuns é síncrona, por INSERT de LogAuditoria no atomic (`app/pautas/services.py:407–411`, `app/core/observ.py:137,152`).

| Porta | Ordem real | Atomic | Releitura | Guarda | Origem |
|---|---|---|---|---|---|
| `views.escrever` / `services.escrever` | INSERT Pauta :203 → ContadorPauta :390,392 | services.py:175 | Não. Cadastro do remetente :180,42–68; contexto C/CelulaDia :191,449–471 sem trava | Validação :180–188 | Pessoa, views.py:72–82; máquina também |
| `views.responder` / `services.responder` | INSERT Pauta filha :203 → Contador :392; FK pai models.py:101, momento da trava [nao verificado] | services.py:175 | Não, destino/âncora vêm do pai lido antes :217–223 | Validações de escrever :180–188 | Pessoa, views.py:109–115 |
| `views.lida` / `marcar_lida` | UPDATE Pauta :238 → Contador :392 | :226 | Não, decisão :236, releitura lido_em após UPDATE :239 | `e_destinatario` :245–252 | Pessoa, views.py:93–95 |
| `views.feita` / `marcar_feita` | UPDATE Pauta :270 → Contador :392 | :255 | Não, decisão :263–268, usa lido_em prévio :271, relê depois :272 | `e_destinatario` :263 | Pessoa, views.py:101–103 |
| `marcar_feita_pelo_sistema` | UPDATE Pauta :295 → Contador :392 | :278 | Não, feito_em e lido_em prévios :292–296, refresh posterior :297 | Idempotência por feito_em :292 | Máquina :279–286 |
| `views.cancelar` / `services.cancelar` | UPDATE Pauta :317 → Contador :392 | :303 | Não, decide autor/feito/cancelado :311–316, relê depois :318 | Autoria :311 | Pessoa, views.py:120–123 |
| `lavrar` / comando `lavrar_pautas` | Contador get_or_create :390 → UPDATE :392 | Sem atomic próprio :382–397 | COUNT em :394–395 antes da aquisição pelo UPDATE :392 | [nao verificado] além do alvo :384–385 | Cron `app/config/crons.py:417`, `app/pautas/management/commands/lavrar_pautas.py:23–51` |
| `travar_contador` | Contador get_or_create :374 → `SELECT FOR UPDATE` :375 | :373, savepoint=False | Relê linha do contador :375–376 | Existência :377 | E4B, fecho_runtime.py:131 |
| `fabrica_da_celula.pauta_cadastro_sem_turno` | C `app/chamados/services/fabrica_da_celula.py:384` → Pauta :394 / services.py:203 → Contador services.py:392 | fábrica :383 | Parcial, dedup :386, nome do objeto prévio :392 | `trava_na_ordem` :384 e dedup :386 | Chamador fábrica :206 e comando `app/escala/management/commands/lavrar_previsto_cego.py:82` |
| `fabrica_da_celula.pauta_dp_do_limbo_exportado` | Pauta fábrica :281 / services.py:203 → Contador services.py:392 | escrever services.py:175, externo [nao verificado] | Não, cel/motivos recebidos fábrica :278–286 | Dedup :279 | Máquina fábrica :217 |
| `resposta_tardia.receber` | Nota :53, auditoria :55, eventual Pauta :66 / services.py:203 → Contador :392; locks anteriores [nao verificado] | escrever :175; externo [nao verificado] | Não, status e CelulaDia :35–46 | Status/veredito :35–46 | Colaborador `app/chamados/services/resposta_tardia.py:31–71` |
| `competencia_trancada.encerrar` | Transições Ch :209, D :232; eventual `_pauta_do_dp` :236–261 após os atomics de cada Ch/D → Pauta services.py:203 → Contador :392 | competencia_trancada.py:207,222; escrever :175 | Parcial [nao verificado]; última pauta usa relatório prévio :190,247–253 | Dedup :247–249 | Serviço público :188; pessoa/cron [nao verificado] |
| `passivo_validado._trabalhar_o_par` | Plantio :542 → regen :549 → pauta :555/562, travas anteriores [nao verificado]; Pauta services.py:203 → Contador :392 | Atomic do chamador [nao verificado] | [nao verificado] | [nao verificado] | Serviço `app/chamados/services/passivo_validado.py:521–565` |

As linhas abreviadas `:N` da tabela referem-se a `app/pautas/services.py`, salvo indicação explícita de outro arquivo.

### Decisões anteriores à trava

- `marcar_lida`, `marcar_feita`, `cancelar` e `marcar_feita_pelo_sistema` decidem pelo estado recebido. Escritas simultâneas podem substituir horário prévio de leitura, dupla marcação de feita, ou cancelamento posterior a uma feita concorrente (`app/pautas/services.py:236–241,263–274,292–299,311–320`). Ocorrência real [nao verificado].
- `lavrar` calcula COUNT como argumento do UPDATE. Contagens de `nao_lidas` e `atrasadas` podem ficar obsoletas enquanto aguardam a trava do contador existente (`app/pautas/services.py:390–395`). Ocorrência real [nao verificado].
- `pauta_cadastro_sem_turno` relê a deduplicação, mas usa `colaborador.nome` previamente entregue pelo chamador (`app/chamados/services/fabrica_da_celula.py:382–396`).
- A guarda `exigir_colaboradores_travados` cabe após a aquisição de C nessa última porta (`fabrica_da_celula.py:384`). Nas escritas genéricas de Pauta/Contador a guarda alteraria o contrato das portas sem C previamente travado e das âncoras que não identificam colaboradores (`app/pautas/services.py:175–321,367–397`, `app/pautas/models.py:82–87`).

### Cobertura

Quatro comandos usados. Lidos integralmente `app/pautas/services.py`, `app/pautas/models.py`, `app/pautas/views.py`, `app/pautas/management/commands/lavrar_pautas.py`. Janelas lidas `app/core/observ.py:80–162`, `app/chamados/services/fabrica_da_celula.py:265–289,314–397`, `resposta_tardia.py:31–71`, `competencia_trancada.py:188–261`, `passivo_validado.py:516–568`.

Chamadores localizados por `rg`, corpos pendentes [nao verificado]:

- `app/pautas/semanal.py:213`, comandos `pauta_pago_x_devido_exportada.py:151,271`, `pauta_dia_em_aberto.py:81`, `pauta_folga_nao_definida_exportada.py:50,84`, `suporte_hasner.py:128,144`.
- `app/ferias/management/commands/pautas_de_ferias.py:147`, `app/colaboradores/management/commands/pauta_aparelhos_compartilhados.py:88`.
- `app/core/services/crons_quebrados.py:62,78`, `app/core/management/commands/alarme_arvore.py:28`, `alarme_esteira.py:27`.
- `app/ponto/services/pautas_do_esmeril.py:56`, `autorizacao_he_periodo.py:170`, `pautas_dos_deslogados.py:59`, `afastado_avisa.py:61`, `pautas_dos_discordantes.py:186`, `ausencia.py:1487,1673`, `cobertura.py:312,340`.
- `app/folha/management/commands/pre_fechamento.py:87`, `app/escala/folgas.py:799`.

A busca localizou `fecho_runtime.py:131` como única chamada produtiva direta a `travar_contador`. Exaustividade de chamadas dinâmicas [nao verificado].

## 20/12 16:34 · sessao bc664f95002f · - · - · origem=Ronald (tmux)

**Resultado da leitura de `app/chamados/models.py`, depois da linha 1854.**

Nenhuma operação direta sobre ContadorPauta foi localizada nessa parte do arquivo. A referência direta à Pauta DP está em `app/chamados/models.py:2113`. A integração com `transicionar_com_pauta` pertence à primeira parte do arquivo, nas linhas 507–508.

| Porta | Ordem comprovada | Atomic | Releitura | Efeito/guarda | Origem |
|---|---|---|---|---|---|
| Disputa.fechar | Colaborador → Disputa → Chamado, `2314–2316`; destinos adicionais `2348` | `2309` | Sim, `2321–2326`, `2338` | `entregar_dono_relido`, `2326`; signal do pai, `2168` | Sistema/admin, `2156–2161` |
| Disputa.reabrir_admin | Colaborador → Disputa, `2696`; UPDATE Disputa, `2669` | `2628` | Sim, `2697–2698` | `dono_desligado_sob_trava`, `2698` | Admin, `2631–2639` |
| Disputa.reabrir_sistema | Colaborador → Disputa, `2696`; UPDATE Disputa, `2687` | `2671` | Sim, `2697–2698` | Nota síncrona, `2688–2690`; guarda `2698` | Sistema, `2673` |
| Disputa.reabrir_por_colab | Colaborador → Disputa → Chamado, `2791`; delega Pergunta `2811`; UPDATE Disputa `2815` | `2788` | Sim, `2795–2809` | Guarda desligamento `2798`; nota após atomic local `2816–2819` | Pessoa, HTML/API conforme `2735–2738` |
| Disputa.anotar_contexto | UPDATE Disputa `2607` | [nao verificado] | Não, `2602–2607` | Guarda valor em memória, `2603` | View/crons mencionados em `2580–2585` |
| Disputa.renovar_contexto | UPDATE Disputa `2625` | [nao verificado] | Não, `2620–2625` | Guarda valor em memória, `2621` | [nao verificado] |
| Disputa.limpar_resolucao_residual | UPDATE Disputa `2841` | [nao verificado] | Não, `2837–2841` | Guarda estado em memória; nota `2842–2848` | Comando de passivo mencionado `2828–2831` |
| Pergunta.abrir | Colaborador `3501`; ramo rechaveamento Disputa → Chamado → Pergunta `3608–3611`; INSERT Pergunta `3685` → Decisão `3687` | `3468`, `3497` | Parcial, `3503–3505`, `3555`, `3566–3567`; destino recebido `3547` | Guarda desligamento `3504`, dia do fato `3534`, auditoria interna `3691–3696` | [nao verificado] |
| Pergunta.abrir_conversa | Colaborador `3501` → INSERT Pergunta `3685` → Decisão `3687` | `3468`, `3497` | Parcial, `3503–3505` | Mesma guarda e contrato de saída `3472` | Admin, `3444` |
| Pergunta.carimbar | UPDATE Pergunta via Decisao.registrar `3931`, `5309`/`5331`; eventual INSERT Decisão `5335` | `3930`, `5322`/`4343` | Cadastro [nao verificado]; julgamento em memória `3904–3915` | Guarda C somente no lote não vazio `5329`; outbox `5354`/`4332–4336` | [nao verificado] |
| Pergunta.carimbar_identidade / fechar_por_admin | UPDATE Pergunta via `3983`, `5309`/`5331`; eventual INSERT Decisão `5335` | `5322`/`4343` | Cadastro [nao verificado]; vetos `3967–3973` | Guarda C somente no lote não vazio `5329`; outbox `5354` | Admin/ dedup, `3951–3953` |
| Pergunta.fechar_por_desligamento | Delega carimbar `3753`, conforme acima | `3930` | [nao verificado] | Guarda cascata `3833–3835` | Sistema, `3745` |
| Pergunta.descarimbar | UPDATE Pergunta `4005`/`4347` | `4343` | Não, `3999` | Guarda estado em memória; outbox `4332–4336` | [nao verificado] |
| Pergunta.descarimbar_em_lote | C previamente travado `4093–4095` → UPDATE Pergunta `4105–4107` | Transação do chamador, `4093–4095` | Parcial, filtros `4099`, `4105` | `exigir_colaboradores_travados`, `4094`; cerca `4097–4100` | [nao verificado] |
| Pergunta.encerrar_por_fato_no_espelho | UPDATE Pergunta `4117`/`4347` | `4343` | Não, `4114` | Guarda via em memória; outbox `4332–4336` | [nao verificado] |
| Pergunta.encerrar_fantasma | Delega carimbar `4128` | `3930` | [nao verificado] | Guarda via em memória `4125`; C6 `4128` | Consumidor de evento, `4122–4123` |
| Pergunta.reabrir_por_competencia | Colaborador `4156` → UPDATE Pergunta `4161`/`4005` | `4150` | Parcial, dono `4157`; via em memória `4159` | Guarda desligamento `4157`, outbox `4332–4336` | DP, `4152` |
| Pergunta.save | UPDATE/INSERT Pergunta `4347` | `4343` | Par resposta consultado sem trava `4369–4370` | Cerca somente em ato cercado `4338–4342`; outbox `4332–4336`; sem exigência C local | [nao verificado] |
| Decisao.registrar | C previamente travado `5329` → eventual UPDATE Pergunta `5331` → INSERT Decisão `5335` | `5322`; lote vazio usa `4343` | Eventos/donos `5328` | Exige C `5329`; outbox `5354`, `4043–4064`; lote vazio sem exigência `5305–5310` | [nao verificado] |

Todas as linhas da tabela referem-se a `app/chamados/models.py`.

**Achados adicionais.**

- `anotar_contexto` e `renovar_contexto` podem sobrescrever alterações concorrentes no JSON, pois salvam o dicionário existente na instância. `app/chamados/models.py:2602–2607`, `2620–2625`.
- `limpar_resolucao_residual` pode apagar a resolução caso outra operação feche a disputa depois da leitura anterior. `app/chamados/models.py:2837–2841`.
- `reabrir_por_competencia` trava o dono, mas consulta a via da instância sem refresh demonstrado. `app/chamados/models.py:4156–4161`.
- A corrida entre dois saves de Pergunta, potencialmente formando par ilegal de resposta e instante, está expressamente registrada em `app/chamados/models.py:4365–4368`. Ocorrência em produção [nao verificado].
- A exigência de Colaborador já travado é compatível localmente depois das aquisições em `2314`, `2696`, `2791`, `3501`, `4156`. A compatibilidade universal dos outros chamadores permanece [nao verificado].
- O ramo vazio de `DecisaoPergunta.registrar` é mencionado como caminho usado pela batida em `app/chamados/models.py:5305–5310`. O alcance da batida em todos os guardas permanece [nao verificado].

**Limite de leitura.** Três comandos utilizados. A saída de uma ferramenta truncou parte de `2344–2543`. O anexo fornece as ocorrências `2348`, `2497–2522`, mas o corpo integral dessas operações permanece [nao verificado]. As janelas `1930–2147`, `2852–3229`, `3345–3423`, `3703–3723`, `3776–3795`, `4165–4330`, `4378–5295` e `5358–fim` ficaram sem leitura integral. A janela `4018–4164` excedeu inadvertidamente 120 linhas. Nenhum arquivo foi alterado.

## 20/12 16:34 · sessao b5530de78656 · - · - · origem=Ronald (tmux)

**Leitura realizada em três comandos**, com os resultados e as lacunas encaminhados ao agente principal.

- Ordem central comprovada: `MetricaSnapshot` opcional → Colaborador → DisputaSupervisao → ChamadoColaborador → PerguntaDisputa, por PK crescente em cada grupo. `app/chamados/models.py:3293-3342`.
- `ChamadoColaborador.fechar` encaminha para `transicionar_com_pauta`. `app/chamados/models.py:505-508`.
- `transicionar` diretamente para estado terminal decide antes da aquisição de travas pelo escritor, especialmente quanto à justificativa pendente, disputa viva e premissa regularizada. `app/chamados/models.py:164-231,315-337`.
- `abrir` e `criar` adquirem primeiro Colaborador, mas passam a instância recebida ao julgamento do veto, cuja atualização sob trava permanece [nao verificado]. `app/chamados/models.py:1001-1005,1060-1079,1164-1200,1244-1245`.
- `reabrir` relê Chamado e cadastro do Colaborador sob trava. `app/chamados/models.py:1476-1493,1560-1567`.
- `ressuscitar_perguntas` relê o universo efetivamente gravável depois da ordem de travas. `app/chamados/models.py:1707-1742,1788-1800`.

A inversão envolvendo ContadorPauta depende dos serviços complementares. [nao verificado].

## 20/12 16:32 · sessao cec41b2e8718 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as cadeias de escrita e confrontar a ordem com as portas de cadastro | onde: app/ponto/portas/regen_exportada.py:271, app/ponto/portas/celula.py:267

# MAPA-TRAVAS — etapa LEITURA

Hash informado: `4c2c73a300a90d77f6fb5e2a9665cf974fbfa660`. Identidade do checkout com o hash [nao verificado].

**Conclusão parcial:** existe uma ordem explícita para as entidades de atendimento e existem caminhos que precedem essa ordem com Empresa. Há também escritores de CelulaDia que escrevem antes de chamar o fechamento, o qual pode adquirir Empresa e Colaborador na mesma transação. A ordem global envolvendo todas as entidades ainda não está demonstrada. (`app/chamados/models.py:3239`, `app/folha/export.py:599`, `app/ponto/portas/regen_exportada.py:271`, `app/ponto/services/fechamento.py:1127`).

## 1. Referências comuns de trava

As abreviações abaixo representam entidades e seus respectivos pontos de aquisição.

| Entidade | Aquisição |
|---|---|
| Empresa (E) | `select_for_update(no_key=True)`, `app/folha/export.py:611` |
| Colaborador (C) | `select_for_update(no_key=True)`, PK crescente, `app/chamados/models.py:3304` |
| DisputaSupervisao (D) | `select_for_update`, PK crescente, `app/chamados/models.py:3315` |
| ChamadoColaborador (CH) | `select_for_update`, PK crescente, `app/chamados/models.py:3331` |
| PerguntaDisputa (P) | `select_for_update(of=('self',))`, PK crescente, `app/chamados/models.py:3338` |
| CelulaDia (CD) | Trava explícita em `app/ponto/portas/celula.py:737`, `:886`, `:1180`. Também por escrita em `:356`, `:1365`, `:1481`, `:1564`, `:1873` |
| FechamentoMensal (FM) | Trava explícita em `app/ponto/portas/regen_exportada.py:152`, `app/ponto/services/fechamento.py:1192`. Escritas em `:1385`, `:1405`, `:1630`, `:1651`, `:1666`, `:1674`, `:1695`, `:1811`, `:2069` |
| Ausencia (A) | `select_for_update(of=('self',))` em `app/ponto/services/ausencia.py:139`, `:541`, `app/ponto/portas/celula.py:876` |
| ContadorPauta (CP) | `select_for_update` em `app/pautas/services.py:375`, UPDATE em `:392` |

### Chaves estrangeiras relevantes

O código contém as relações abaixo. O modo, momento e ordem efetiva das aquisições implícitas por constraint no banco de produção são [nao verificado].

| Escrita | Pais referenciados |
|---|---|
| CelulaDia | Colaborador, EscalaColaborador, Ausencia. `app/escala/models.py:1839`, `:1850`, `:1956` |
| Batida | Colaborador, Posto efetivo, PerguntaDisputa. `app/ponto/models.py:27`, `:94`, `:43` |
| CartaPermuta | Dois colaboradores. `app/ponto/models.py:938`, `:939` |
| FechamentoMensal | Colaborador. `app/ponto/models.py:410` |
| Ausencia | Colaborador. `app/ponto/models.py:748` |
| DecisaoHE | Colaborador. `app/ponto/models.py:1352` |
| FuroDiario | Colaborador. `app/escala/models.py:2044` |

A aquisição explícita de Empresa e Colaborador usa `no_key=True`. A existência de uma FK, por si, é insuficiente como prova de uma trava conflitante com essas aquisições. (`app/folha/export.py:611`, `app/chamados/models.py:3304`; comportamento concreto das constraints [nao verificado]).

## 2. Tabela de escritores

As sequências representam as aquisições identificadas dentro da porta e das chamadas examinadas. Travas herdadas de chamadores externos e cascatas ainda pendentes estão marcadas como [nao verificado].

### 2.1. Célula, regeneração e permuta

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `regenerar_celulas_vinculo` | Com cobrança viva: E → C → CD (INSERT/UPDATE) → eventual CH pela marcação de órfã. Sem cobrança detectada inicialmente: CD, com eventual aquisição posterior de C/CH. `app/ponto/portas/celula.py:267-282`, `:345`, `:356`, `app/ponto/management/commands/gerar_celulas.py:264`, `app/chamados/services/contexto.py:98`, `app/chamados/models.py:529` | `celula.py:267` | Parcial. Relê células e limpa cache das cobranças. Vínculo recebido continua alimentando DNA. `celula.py:280-285`, `:343` | Julgamento dentro do atomic em ramo de cobrança. Pedido financeiro durável e reavaliação por `on_commit`. `celula.py:373`, `:405`, `:626` | Vigência declarada, competência exportada, origem gerada. `celula.py:175`, `:247`, `:349` | Cadastro humano e serviço. `celula.py:146-158` |
| `invalidar_mensal_da_frota` | Travas do corpo executado no `yield` → FM por UPDATE. `celula.py:125-132`, `app/ponto/services/fechamento.py:2069` | `celula.py:125` | Parcial. Confere competência guardada no término. `celula.py:127-132` | Inválida dentro do atomic. `celula.py:132` | Competência guardada. `celula.py:131` | Serviço |
| `regenerar_celulas_dia` | Mesma sequência de regenerar vínculo. `celula.py:1297` | `celula.py:267` | Parcial, mesma porta | Mesmos efeitos da regeneração | Mesmas guardas, intervalo de um dia | Pessoa/serviço |
| `editar_dia` | C → CD explícita → INSERT/UPDATE → eventual CH. `celula.py:728`, `:737`, `:749`, `:758`, `:778`, `app/chamados/models.py:529` | `celula.py:726` | Parcial. Vínculo carregado sob C, salvo quando fornecido pelo chamador. Empresa e exportação consultadas antes. `celula.py:706-730` | Efeitos posteriores pela cadeia de `_o_chao_do_dia_mudou`, `celula.py:626`; rabo adiado em ato composto `:791-810` | Autor, motivo, competência, vínculo, igualdade e `so_se_folga`. `celula.py:700-741` | Pessoa |
| `trocar_plantao` | C por PK → A por PK → CD por colaborador/data → edição reentrante → eventual CH. `celula.py:872`, `:876-889`, `:900-908` | `celula.py:862` | Sim para cartas e seus donos, parcial para o conjunto do cadastro. `celula.py:877-885` | `on_commit` do par. `celula.py:810`, `:930` | Duas cartas, donos conferidos, documentos, rejeição, guardas da edição. `celula.py:863-905` | Pessoa |
| `permutar_plantoes` | Dois C por PK → quatro CartaPermuta por PK → quatro CD por colaborador/data → duas trocas reentrantes. `celula.py:1160`, `:1162`, `:1180`, `:1230` | `celula.py:1150` | Sim para colaboradores e cartas. Consulta vínculo e ausências na conferência. `celula.py:1182`, `:1203`, `:1215` | `on_commit` do conjunto. `celula.py:1247` | Permissão, papéis, contraparte, documento, CNPJ, barreiras e repetição. `celula.py:1148-1227` | Pessoa |
| `reverter_regeneracao_dia` | CD por UPDATE condicional → possíveis escritas de julgamento → evento. `celula.py:1365`, `:1373`, `:1377` | `celula.py:1354` | Parcial. Predicado do UPDATE revalida DNA, origem e regenerações. Competência e DNA anterior são inicialmente lidos antes. `celula.py:1339-1367` | Evento no atomic. Rabo após atomic local. `celula.py:1373`, `:1393` | Compare-and-set pelo WHERE, competência exportada. `celula.py:1343`, `:1364` | Pessoa/serviço |
| `gerar_celulas_periodo` | CD INSERT/UPDATE em laço → agendamento financeiro. `celula.py:1468`, `:1481`, `:1496` | Decorador `celula.py:1414` | Não. Vínculos e células carregados por lote, sem trava anterior. `celula.py:1434-1452` | Mensal por `on_commit` via `:1409`, `app/ponto/services/fechamento.py:2277` | Vigência, origem e DNA nulo. `celula.py:1457-1488` | Cron, declarado em `celula.py:1486` |
| `salvar_e_emitir` | CD por UPDATE → INSERT EventoCelula → agendamento financeiro. `celula.py:1564-1578` | `celula.py:1563` | Não. Recebe instância e campos prontos | Evento no mesmo atomic, mensal por `on_commit`. `celula.py:1565-1578` | Campos que acordam o consumidor, agrupamento e supressões financeiras. `celula.py:1562-1577` | Serviço |
| `lavrar_veredito` | CD via `salvar_e_emitir`. `celula.py:1696`, `:1711`, `:1725` | Escrita em `celula.py:1563` | Não dentro da porta. Usa veredito e ata da instância. `celula.py:1664-1691` | Outbox condicional. `celula.py:1565` | Precedência humana e igualdade. `celula.py:1691-1725` | Cartório/pessoa |
| `desfazer_julgamento_da_futura` | CD via `salvar_e_emitir`. `celula.py:1805` | `celula.py:1790` | Não, recebe célula e examina seus campos. `celula.py:1780-1791` | Outbox e eventual mensal. `celula.py:1805`, `:1565-1578` | Dia futuro, preservação de decisão humana e trilha obrigatória. `celula.py:1780-1812` | Serviço de regeneração |
| `carimbar` | CD por UPDATE, possível FK de Ausencia e EventoCelula. `celula.py:1827-1837` | `celula.py:1563` | Não, recebe insumos e instância | Outbox quando campos lavrados acordam consumidor. `celula.py:1562-1566` | Igualdade dos insumos. `celula.py:1827` | Cartório |
| `carimbar_precedencia` | CD por UPDATE → EventoCelula. `celula.py:1852` | `celula.py:1563` | Não. Usa ata recebida na instância. `celula.py:1847-1851` | Outbox. `celula.py:1565` | Igualdade da precedência | Serviço |
| `carimbar_insumos_em_lote` | CD por `bulk_update`, FK A possível. `celula.py:1873` | Sem atomic explícito na porta | Não | [nao verificado] | Igualdade dos insumos. `celula.py:1866` | Backfill, `celula.py:1857` |
| `gravar_furos` | FuroDiario por `update_or_create` e DELETE, FK C possível. `celula.py:1894`, `:1904` | `celula.py:1892` | Não. Projeção pronta do chamador. `celula.py:1877-1891` | [nao verificado] | Recorte das linhas vivas | Cron e pós-vínculo, `celula.py:1885` |
| `emitir_evento_celula` | INSERT EventoCelula. IDs inteiros, sem FK de célula/colaborador. `celula.py:1514`, `app/escala/models.py:2019-2021` | Herdado, `celula.py:1504` | Não | Outbox durável | Atomic declarado a cargo do chamador | Serviço |
| `baixar_pedido_recalculo` | UPDATE EventoCelula. `celula.py:1522` | Herdado, `celula.py:1517` | Não | Baixa da etapa financeira | Instante obrigatório | Serviço |
| `agendar_mensal_das_celulas` | No consumidor: E → C → fechamento. `celula.py:1409`, `app/ponto/services/fechamento.py:2323-2326` | Atomic do consumidor | Sim para dono e empresa no consumidor. `fechamento.py:2322-2330` | `on_commit`, `fechamento.py:2277` | Serialização e releitura | Serviço |
| `carta_permuta.registrar` | INSERT CartaPermuta, FKs dos dois C. `app/ponto/portas/carta_permuta.py:34`, `app/ponto/models.py:938-939` | `carta_permuta.py:33` | Não | Gravação do documento dentro do ato, limpeza em exceção. `carta_permuta.py:30-42` | Autor, papel e trilha | Pessoa |
| `carta_permuta.decidir` | CartaPermuta explícita → UPDATE. `carta_permuta.py:64`, `:72` | Decorador `:46` | Sim para carta | Trilha na transação | Permissão, motivo e estado aguardando decisão | Pessoa |

`VinculoEscala` corresponde nesta parte ao modelo `EscalaColaborador`. A relação de C com esse modelo está em `app/escala/models.py:1008`. Escrita direta desse vínculo pelas portas acima [nao verificado].

### 2.2. HE e competência exportada

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `he.decidir_he` | C → DecisaoHE explícita quando existente → INSERT/UPDATE. `app/ponto/portas/he.py:167`, `:215`, `:66`, `:84` | `he.py:177` | Parcial. Relê decisão, minutos são foto fornecida. `he.py:178-215` | Mensal por `on_commit`, `he.py:250`, `app/ponto/services/fechamento.py:2279` | Permissão, motivo, minutos, decisão vigente | Pessoa |
| `he.recusar_em_lote` | C → DecisaoHE a cada chamada de `decidir_he`. `he.py:281` | Atomic de cada dia, `he.py:177` | Parcial | Mensal por evento de cada decisão | Guardas do ato individual | Pessoa |
| `he.recusar_ponta_pequena` | E condicional → C → DecisaoHE. `he.py:163-167`, `:372` | `he.py:316` | Parcial. Linha de decisão relida. Minutos e limite recebidos. `he.py:317-352` | Trilha; chamada de mensal [nao verificado] no corpo que ficou truncado | Competência entregue, limite e decisão vigente, `he.py:324-352` | Sistema |
| `he.revogar_recusa_do_sistema` | E condicional → C → DecisaoHE → fechamento → retrato HE. `he.py:163-167`, `:513-515`, `:550` | `he.py:460` | Parcial. Relê decisão, usa minutos e limite recebidos | Relavra dentro do atomic, `he.py:550`, `fechamento.py:2225` | Origem sistema, vigente, acima do limite; fechamento confere precedência de Empresa. `he.py:518-549`, `fechamento.py:1116-1125` | Sistema |
| `he.autorizar_em_lote` | C → DecisaoHE → `decidir_he` reentrante. `he.py:629-630`, `:643` | `he.py:622`, por dia | Parcial. Relê decisão, limite fornecido | Mensal via porta individual | Um colaborador, motivo, limite e estado vigente. `he.py:606-643` | Pessoa |
| `regen_exportada.restaurar_previsto_exato` | E → C → FM explícito → UPDATE FM. `app/ponto/portas/regen_exportada.py:148-153`, `app/ponto/services/fechamento.py:1695` | `regen_exportada.py:146` | Sim quanto à empresa e ao carimbo da linha. `:150-160` | Callback de snapshot chamado dentro do atomic. `:174` | Universo autorizado, competência guardada, valor anterior e identidade do chamador. `:139-160`, `fechamento.py:1680-1695` | Pessoa/comando |
| `regen_exportada.regenerar_em_exportada` | Conforme cada trecho: E → C → CD quando há cobrança, ou CD primeiro quando ausente; depois fechamento, com E/C condicionais → FM → eventual Pauta. `regen_exportada.py:271-290`, `celula.py:267-356`, `fechamento.py:1104-1135`, `:1192`, `:1548` | `regen_exportada.py:271` | Não para o plano. Carrega vínculos, células, hash e valores anteriores antes do atomic. `:214-265` | Relavra FM e DiaPago, emite pedidos duráveis dentro da mesma transação. `:286-309` | Autor, motivo, vigência e regras da regeneração. `:210-269` | Pessoa/comando |

### 2.3. Registro e utilidades de ponto

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `registrar_batida` | INSERT Batida, com FKs C/Posto/Pergunta conforme campos. Cartório e reconciliador são acionados pelo save. Fechamento posterior E → C → FM. `app/ponto/registro_batida.py:223`, `app/ponto/signals.py:168`, `:246`, `fechamento.py:2324-2326` | Sem atomic explícito no corpo do registro. Pode herdar o do chamador | Não. Dedup, colisão e competência precedem INSERT. `registro_batida.py:183-220` | Julgamento reativo pelo signal, mensal por `on_commit`. `registro_batida.py:267-277` | Dedup, restrição de competência para fatos que não são de chão, tratamento da colisão. `:190-220` | Pessoa e materialização |
| `anotar` | C → Batida explícita → UPDATE, depois cascatas do save. `registro_batida.py:347`, `:348`, `:380` | `:346` | Parcial. Relê Batida e compara campos, cadastro do dono recebido permanece. `:349-370` | Mensal por evento, signals na escrita. `:380-389` | Campos permitidos, idempotência e retratação já feita | Pessoa/serviço |
| `retratar_batida` | C → Batida, pela porta `anotar`. `registro_batida.py:398` | `:346` | Parcial | Mensal `on_commit`. `:397` | Idempotência da retratação | Pessoa/serviço |
| `restaurar_batida` | E → C → Batida, herdadas da revisão, depois FM no mesmo ato. `app/ponto/services/par_relampago_na_lista.py:184-186`, `registro_batida.py:418-421` | Chamador da revisão | Parcial. Competência da revisão relê C e E. `fechamento.py:2348-2357` | Relavra dentro da transação com propagação de falha. `registro_batida.py:408-421` | Estado da retratação e competência da revisão | Pessoa |
| `apagar` | C → Batida explícita → DELETE → cascatas. `registro_batida.py:434-442` | `:433` | Sim para Batida. Cadastro inteiro [nao verificado] | Julgamento por signals, mensal em `on_commit`. `:443-448` | Existência da linha | Pessoa/serviço |
| `anexar_foto` | Se criar registro auxiliar, INSERT FotoBatida antes de C → Batida. Ramo atualizar grava FotoBatida depois de `anotar`. `registro_batida.py:463-468` | Atomic de `anotar`, `:346` | Parcial | Escrita da foto e eventual storage; atomicidade do storage [nao verificado] | Guardas de `anotar` | Pessoa/aparelho |
| `semear` | INSERT em massa Batida, FKs possíveis. `registro_batida.py:492` | Sem atomic explícito na porta | Não | Trilha | Banco de ensaio obrigatório, `:473-485` | Comando |
| `apagar_em_ensaio` | DELETE em massa, cascatas dependentes do queryset. `registro_batida.py:502` | Sem atomic explícito na porta | Não | Trilha | Banco de ensaio | Comando |
| `bloquear_se_sem_posto` | C → eventual INSERT CH. `app/ponto/utils.py:34`, `:47`, `app/chamados/models.py:1163` | `utils.py:9` | Não. `posto_id` consultado antes da trava. `:25` | Push DP dentro do atomic. `:67-75` | Recusa de nascimento e dedup diário | Pessoa |
| `bloquear_se_em_ferias` | C → eventual INSERT CH. `utils.py:107`, `:120` | `utils.py:81` | Não. Agendamento consultado antes da trava. `:100` | Push DP dentro do atomic. `:148-156` | Recusa de nascimento e dedup diário | Pessoa | [nao verificado]

**Batida de chão:** a porta contém a proteção explícita contra falhas do recalculador (`app/ponto/registro_batida.py:240-252`) e dispensa a verificação de competência quando `fato_de_chao=True` (`:202-209`). O ramo de colisão de tipo oposto testa `autoridade_humana` e pode retornar `None` (`:211-220`). O alcance desse ramo pelos chamadores reais de chão ficou [nao verificado].

### 2.4. Views HTTP

Para as linhas delegadas, a tabela identifica a sequência verificada na porta chamada. O restante da cascata permanece [nao verificado].

| Porta em `app/ponto/views.py` | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `bater_ponto` `:261` | Ramo turno aberto: C → CH existente por renovação ou INSERT CH. `:305-321`. Registro E/S delegado em `:367` | `:305` no chamado | Não quanto à triagem anterior, `:278-302` | Push após atomic local, `:324`; batida pela porta própria | `recusa_nascimento`, dedup | Pessoa | [nao verificado]
| `batidas_offline_pendentes` `:444` | Delega a `anotar`/`apagar`, `:462`. C → Batida nessas portas | `registro_batida.py:346`, `:433` | Parcial | Mensal pós-commit | Guardas das portas | Pessoa | [nao verificado]
| `decidir_he` `:506` | C → DecisaoHE, `views.py:538`, `he.py:215` | `he.py:177` | Parcial | Mensal pós-commit | Permissão e decisão vigente | Pessoa | [nao verificado]
| `recusar_he_em_lote` `:554` | C → DecisaoHE a cada ato, `views.py:572`, `he.py:281` | Por dia | Parcial | Mensal pós-commit | Guardas do ato individual | Pessoa | [nao verificado]
| `autorizar_he_periodo` `:734` | Serviço `autorizacao_he_periodo` → HE. Travas externas [nao verificado] | Atomic externo [nao verificado] | Parcial no escritor HE | Pauta do período e sua ordem [nao verificado] | Permissão `:733`, DIFF no serviço citado por `he.py:568` | Pessoa |
| `recalcular_fechamento` `:1252` | E/C condicionais → FM. Em exportada com movimento, eventual Pauta. `:1265`, `fechamento.py:1127-1135`, `:1192`, `:1405`, `:1548` | Atomic por gravação, `fechamento.py:1104` | Parcial. Confere empresa, porém carga de células antecede C. `fechamento.py:840`, `:1130` | Pauta dentro do atomic em ramo exportado | Competência guardada, ordem de aquisição e empresa relida | Pessoa |
| `aprovar_fechamento` `:1283` | FM UPDATE em lote → eventual PeriodoFechado e fechamento de atendimento. `:1388-1393`, `fechamento.py:1630`, `:1786` | Atomic externo [nao verificado] | Não quanto à seleção anterior à escrita | Fechamento de atendimento após tranca; cadeia completa [nao verificado] | Status aberto e critérios da classificação | Pessoa |
| `reavaliar_vazios` `:1409` | FM UPDATE. `:1449`, `fechamento.py:1666` | Sem atomic explícito no escritor | Não | Trilha | Seleção da view | Pessoa |
| `reabrir_colaborador` `:1460` | FM UPDATE. `:1478`, `fechamento.py:1674` | Sem atomic explícito no escritor | Não. Testa aprovado antes do UPDATE. `:1473` | Trilha | Status aprovado, permissão | Pessoa |
| `aprovar_colaborador` `:1487` | FM save ou UPDATE. `:1541`, `fechamento.py:1643`, `:1651` | `fechamento.py:1650` no ramo condicional | Parcial. Atualiza com condição de status; critérios do espelho são anteriores. `views.py:1536` | [nao verificado] | Classificação e condição de estado | Pessoa |
| `reabrir_periodo` `:1546` | PeriodoFechado UPDATE → reabre atendimento → FM UPDATE. `fechamento.py:1799-1811` | Sem transação nova, `fechamento.py:1794` | Não quanto ao período recebido | Reabertura da fila no corpo do serviço | Permissão, motivo e período trancado. `views.py:1549-1568` | Pessoa |


[truncado em 20000 de 44556 caracteres]

## 20/12 16:32 · sessao 5e0a79670c37 · - · - · origem=Ronald (tmux)

**Férias — achado:** existe aquisição tardia de Empresa e Colaborador após travas de AgendamentoFerias/PeriodoAquisitivo, nas portas que produzem ou removem o espelho de férias. A aquisição é condicional. `app/ferias/models.py:444-449`, `app/ponto/services/ausencia.py:115-125,1622-1625,1721,1750`.

A exclusão de período apresenta ordem inversa em relação aos escritores de agendamento. As respectivas guardas de estado restringem a concorrência sobre a mesma linha, portanto o ciclo efetivo permanece [nao verificado]. `app/ferias/services.py:646-654,887-894`.

Enviei ao agente principal o inventário das portas, sequências, transações, guardas, crons, referências e lacunas. Usei quatro comandos exclusivamente de leitura.

## 20/12 16:32 · sessao bb959b381ec9 · - · - · origem=Ronald (tmux)

Mapa das views entregue ao agente principal, com quatro comandos de leitura.

O ponto mais crítico é a ordem **VínculoEscala → Colaborador** no fluxo de aceite (`app/colaboradores/services/vinculo.py:244,669,411,425,57`), potencialmente invertida em relação ao desligamento (`app/colaboradores/services/desligamento.py:158,179,232`). A posição das travas indiretas pelos sinais e a concorrência efetiva em produção permanecem [nao verificado].

As lacunas de leitura decorrentes do truncamento da saída foram comunicadas ao agente principal.

## 20/12 16:31 · sessao bad32356a8b8 · - · - · origem=Ronald (tmux)

Leitura parcial entregue ao agente principal. O achado central é a aquisição de Posto antes do vínculo na propagação de feriado, com `FOR NO KEY UPDATE` para evitar conflito com a FK do vínculo (app/colaboradores/services/feriado_do_posto.py:321-326,365-366; app/colaboradores/services/vinculo.py:896-930). As travas internas subsequentes e a incidência real em produção permanecem [nao verificado].

## 20/12 16:31 · sessao 9b4e2ed5a119 · - · - · origem=Ronald (tmux)

**Reconciliador e rejunção — leitura parcial, quatro comandos.**

Abreviações abaixo: R = `app/chamados/reconciliador.py`; J = `app/chamados/rejuncao.py`. Ordem comum confirmada pelo agente principal em `app/chamados/models.py:3293–3338`: Colaborador SFU `no_key=True` por PK → Disputa SFU → Chamado SFU → Pergunta SFU `of self`. `donos_relidos_sob_a_trava` exige C e relê C+Empresa (`app/chamados/services/trava_do_colaborador.py:112,138`).

| Porta | Travas na ordem | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `retratar_com_motivo` / `retratar` | C→D→Ch (R:580), ramo CSF amplia D→Ch→P (R:630); transição e pauta R:640,654; travas seguintes [não verificado] | R:571,634 | Parcial, refresh somente ponteiro justificativa R:589–593; célula CSF relida R:627–628 | Rejeição justificativas, resolução perguntas e ocorrência dentro do ato R:662–669; despacho externo [não verificado] | Retenção R:593, cerca R:599, CSF R:628 | Serviço público R:673–677; batida e outbox R:1881–1886 |
| `retratar_perguntas_absolvidas_por_celula` | C R:732, depois C→D→Ch→P R:739–747, carimbo R:753, fecho R:773–777 | R:726,752 | Sim, seletor, C+Empresa, célula, decisões R:734–736,749 | Carimbo/fecho e signal descrito R:765–777; outbox reexecuta falha R:721–725 | `exigir_colaboradores_travados` R:733, tranca em lote R:748, transação viva R:787 | Batida R:721–725,1868; cron outbox R:1783 |
| `reemitir_chamado_do_dia` | C R:1179 ou preexistente R:1133; abertura Ch R:1209; costura R:1253; travas internas [não verificado] | R:1177,1201; costura depois do atomic próprio R:1253 | Parcial: nova foto C+Empresa R:1055 e R:1183, existência R:1180–1181; situação R:1023 e alcance R:1153 antes da aquisição R:1179 | Tentativa de lavra R:1194, abertura R:1209 e costura R:1253; efeitos externos [não verificado] | `colaboradores_travados` R:1133, vetos R:1056–1129,1183,1205 | Serviço, batida R:1005,2087 |
| `encerrar_orfas_pela_lampada` | C R:1458; `encerrar_fantasma` R:1480 e fecho D R:1504; travas internas [não verificado] | Por item R:1457; fecho depois do atomic do item R:1491–1505, sob atomic externo se consumidor R:1703–1707 | Parcial: C do chamador preservado, Empresa relida R:1464, pergunta e veredito frescos R:1465–1469 | Trilha dentro do atomic item R:1482–1488; fecho depois R:1504 | `empresa_relida_na_instancia` R:1464, veredito/teto R:1469–1474 e respostas sem veredito R:1496–1503 | Cron outbox R:1430,1795 |
| `consumir_eventos_celula` | EventoCelula SFU R:1754 → recálculo financeiro R:1760 (travas internas [não verificado]); commit; C R:1704 → rejunção/retratações R:1780–1803; commit; C R:1714 → fábrica/HE R:1717–1718; commit; UPDATE EventoCelula R:1726,1732; DELETE R:1740 | R:1753 durable,1703,1713,1723 | Parcial: lê C+Empresa R:1758 para competência R:1759 e C fresco R:1705,1715; travas internas financeiras [não verificado] | Fila de outbox sendo consumida, tentativa ou baixa R:1723–1732 | Falhas mantêm eventos, R:1720–1732; C nas etapas R:1704,1714 | Cron por minuto R:1281–1284 | [nao verificado]
| `consumidor_exclusivo` | Advisory por chave derivada do schema R:1554,1568; unlock R:1575 | Sessão R:1567–1575 | [não verificado] | [não verificado] | `pg_try_advisory_lock` R:1568 | Consumidor exclusivo R:1557–1559; chamada efetiva [não verificado] |
| `semear_eventos_celula` | Emissão EventoCelula R:1636,1649; travas internas [não verificado] | Atomic explícito ausente no corpo R:1617–1651; callee [não verificado] | Não há releitura sob C no corpo R:1628–1649 | Outbox R:1625,1636,1649 | Deduplica pendente R:1634,1647 | Semeadura única R:1618 |
| `rejuntar_celula_dos_vivos` | Ch via `apontar_celula` J:107, `app/chamados/services/vinculos.py:100–101`; ordem interna de `trava_a_ordem_para_escrever` [não verificado]; FK CelulaDia escrita, trava efetiva do pai [não verificado] | `vinculos.py:98` | Não há releitura explícita dos candidatos e célula J:78–95 nem da FK após trava `vinculos.py:96–101` | Save FK dentro do atomic `vinculos.py:101`; signals/externos [não verificado] | Escopo DIA, vivo, célula existente J:59–62,88–95 | Cron outbox R:1780, regeneração J:36–42 |
| `rejuntar_perguntas_dos_eventos` | C J:139 → costura pergunta J:152–153, travas internas [não verificado] | J:138 | Sim para célula, pergunta, disputa, C+Empresa J:140–149 | Save costura J:153; externos [não verificado] | Marco no espelho, competência e pergunta viva J:144–150 | Cron outbox R:1781 |
| `lavrar_sem_turno_aberto` | Carimba P R:410 e fecha D R:417; travas internas [não verificado] | Nenhum atomic próprio em R:343–419; callee [não verificado] | Leitura anterior à chamada da porta de carimbo, R:365–403; releitura interna [não verificado] | Carimbo e fecho R:410–418; signal citado R:412–414 | Motivo, resposta, materializada, turno, pergunta viva R:365–403 | Serviço R:343; batida R:399–400,2085 |
| `encerrar_com_retencao` | Transição e pauta R:547; travas internas [não verificado] | R:536–551 não abre atomic próprio; callee [não verificado] | Retenção antes de chamar transição R:543–547 | Ocorrência R:550; fronteira externa [não verificado] | `retencao_da_retratacao` R:543 | Cascata materialização e aprovação R:539–542 |
| `reconciliar_chamados_colab` | Encadeia carimbo, órfãs e premissa R:1868–1877; travas respectivas nas linhas acima | Atomic dos serviços chamados | Parcial | Falhas da premissa logadas/ignoradas R:1919–1922 | Guardas dos serviços chamados | Signal batida e filho R:1864–1867; `*/15` virou vigia R:1866 |
| `retratar_premissa_morta_colab` | Ch via `_retratar` R:1911,1917 | R:571 | Parcial, decisões chamadas R:1905–1911 antes da porta de retratação; releitura integral [não verificado] | Exceções registradas e ignoradas ou dadas ao consumidor R:1919–1922 | Juiz premissa R:1905–1907, CSF R:1909 | Batida e outbox R:1883–1886 |
| `retratar_chamados_absolvidos_por_celula` | Ch via `_retratar` R:1307 | R:571 e C prévia do consumidor R:1704 | Lê célula e perguntas R:1301–1305 sob C do consumidor R:1704,1788 | Falhas acumuladas R:1314–1317 | `perguntas_que_seguram_csf` R:1305 | Cron R:1281–1284 |
| `reconciliar_perguntas_orfas_colab` / `reatar_pergunta_orfa` | Seleciona e chama reate R:1987–1992; chama lavra ou reemissão R:2085–2087; costura dele [não verificado] | Atomic nos subserviços, R:1177; outros [não verificado] | Parcial, identity map com C recebido R:1990, derivação R:2022–2024, candidato histórico R:2052–2061 | Reate/lavra/reemissão R:2085–2087; falhas ignoradas R:1994–1995 | Elegibilidade R:1966–1972, juiz R:2059–2061 | Batida e emissão R:2004–2006 |

**Inversões:** a etapa financeira toma EventoCelula antes de chamar fechamento R:1753–1762 e não herda C da reconciliação R:1744–1745. A sequência inversa em outra porta, e concorrência real em produção, [não verificado]. No lote de perguntas absolvidas o próprio código documenta a prevenção de C→P→D→Ch mediante pré-trava C→D→Ch→P R:739–747.

**Cadastro e guardas:**

- Reemissão consulta situação ativa antes de C R:1023,1179; a releitura de dono e repetição dos vetos R:1055,1183 não repetem explicitamente situação ativa ou `_viva_em_competencia_aberta` R:1153. Em hipótese de mudança concorrente, emissão indevida a desligado ou fora do alcance. Resultado real [não verificado].
- Rejunção de chamado usa foto de FK nula antes de travar `vinculos.py:96–101`; poderia sobrescrever ponteiro entretanto preenchido se a porta de save não guardar isso internamente [não verificado].
- `encerrar_com_retencao`, `lavrar_sem_turno_aberto`, `reatar_pergunta_orfa` e `semear_eventos_celula` não exibem aquisição ou exigência explícita de C no corpo lido, mas usam guardas de domínio R:543,365–403,2059–2061,1634. Ausência de guarda em toda cadeia [não verificado].
- Exigência de C cabe nos pontos já sob C: R:580–591,1179–1182,1458–1464,1704–1707,1714–1718, J:139–140. A exigência já existe R:733. Inserir antes das respectivas aquisições recusaria caminhos que adquirem a própria trava. Batida chama serviço R:1864–1877 e há comportamento explícito de não a barrar R:721–725,1885–1886; não recomendar guarda no caminho de batida.
- R:1753–1762 é etapa financeira isolada que intencionalmente não herda C R:1745; exigir C aqui sem confirmar travas internas transformaria o comportamento.

**Cobertura:** `rejuncao.py` 1–153 completo. `reconciliador.py` lido parcialmente, janelas 343–432, 442–790, 960–1229, 1240–1320, 1426–1533, 1548–1578, 1617–1925, 1951–2099. Não lidos 1–342, 433–441, 791–959, 1230–1239, 1321–1425, 1534–1547, 1579–1616, 1926–1950, 2100+; saída truncada. Definições completas das travas internas de fio, pauta, fechamento, justificativa e abertura não alcançadas. Dados de impacto real/prod [não verificado].

## 20/12 16:31 · sessao 6dd29f4a847b · - · - · origem=Ronald (tmux)

**Convenção:** referências abaixo relativas a `app/chamados/services/`. Trava comum, conforme leitura central do coordenador, `app/chamados/models.py:3304` Colaborador SFU no_key, `:3315` Disputa, `:3331` Chamado, `:3338` Pergunta. Demais travas das chamadas indiretas [nao verificado].

| Porta | Ordem | Atomic | Releitura | Efeitos | Guarda | Acionamento |
|---|---|---|---|---|---|---|
| `materializar_regularizacao_externa` | Colaboradores `regularizacao_ext.py:110` → Disputas/Chamados/Perguntas `:115` → Batida registrar `:67`, apagar `:139`, anotar `:157` → Item UPDATE `:144,167,192` → Reg UPDATE `:204` → nota/transicionar_com_pauta `:205–209`. Travas internas dessas chamadas [nao verificado]. | `:104` | Parcial. Fecho relido `:111`, disputa aberta `:118`, itens `:127`. Status anterior `:53`, instância `reg` não relida nos trechos. | Auditoria dentro `:82–94`, nota/transição `:205–209`; outbox [nao verificado]. | Fecho dos donos comparado `:112–114`, disputa aberta `:121`. | Confirmação humana `:98–102`. |
| `retomar_regularizacoes_confirmadas` | Por regularização, chama sequência anterior `regularizacao_ext.py:228`. | `:104` por reg | Parcial. Seleção confirmada sem materialização `:222–227` antes da trava. | Como materializador `:228`. | Como materializador `:228`. | [nao verificado]. |
| `criar_regularizacao_externa` | Chamado.criar `regularizacao_ext.py:240–249` → Reg INSERT (FK Colaborador/Chamado) `:252–255` → Item INSERT `:257–261`. Ordem interna de criar [nao verificado]. | `:239` | Não no trecho. Usa nome da instância `:246–247`. | [nao verificado]. | Nenhuma trava C explícita local `:239–262`; guarda interna de criar [nao verificado]. | Serviço `:234`. |
| `abrir_lote` | C `regularizacao_ext.py:321` → sequência criar regularização `:330`. | `:320` | Parcial. Lê lote após C `:324–329`, usa C recebido para criar `:330`. | [nao verificado]. | `recusa_nascimento` `:322`. | Supervisão `:314`. |
| `recusar_regularizacao_externa` | Reg UPDATE `regularizacao_ext.py:271` → nota Ch `:277`, chamada indireta [nao verificado]. | Sem atomic local `:265–278`. | Não, estado recebido `:268`. | Nota `:277`; outbox [nao verificado]. | Idempotência pelo estado `:268`; sem guarda C local. | Colaborador `:266`. |
| `adicionar_item` | Item get_or_create `regularizacao_ext.py:337–339`. FK Reg/alvo [nao verificado]. | [nao verificado]. | Consulta existência por campos `:337–339`; cadastro [nao verificado]. | [nao verificado]. | Sem guarda C local `:334–340`. | [nao verificado]. |
| `remover_item` | Item DELETE `regularizacao_ext.py:347`. | [nao verificado]. | Não, pk recebido `:345`. | [nao verificado]. | Guarda pk `:345`; sem guarda C local. | [nao verificado]. |
| `enviar_lote` | Reg UPDATE `regularizacao_ext.py:355`. | Sem atomic local `:351–356`. | Não, estado recebido `:353`. | [nao verificado]. | Estado recebido `:353`; sem guarda C local. | [nao verificado]. |
| `confirmar_e_materializar` | Reg UPDATE `regularizacao_ext.py:367` → materializador `:368` e sequência deste. | Atualização antes do atomic do materializador `:367–368,104`; atomic do chamador [nao verificado]. | Não para status `:364`; parcial no passo seguinte. | Como materializador `:368`. | Checagem status `:364`; guarda C no materializador. | Pessoa na web/API `:360–362`. |
| `relavrar` | P UPDATE `relavra_via.py:127–128`. | Sem atomic local `:106–139`. | Não. Usa p fornecida `:117–126`; juiz via `:120`. | Evento `:132–138`, outbox [nao verificado]. | Checa via derivada e mudança `:118–122`; guarda C em save/chamador [nao verificado]. | Serviço `:106`. |
| `relavrar_dia` | Query P/Ch destino/D `relavra_via.py:153–156` → `relavrar` `:157` → P UPDATE `:127`. | Sem atomic local `:142–157`. | Não sob trava local. | Evento `:132–138`. | Guarda C [nao verificado]. | Reativa `:143`, cron ou pessoa [nao verificado]. |
| `desfazer_carimbo_sem_lastro` | Foto dos donos `relavra_via.py:228–230` → C ambos/D/P `:234` → descarimbar P `:259` → reabrir D `:274`; travas downstream [nao verificado]. | Por pergunta, `:223`. | Sim para donos/P/D, relê `:238–241`, compara `:244–248`, C frescos `:249–254`, juiz `:255`; Celula relida `:239`, trava própria [nao verificado]. | Evento dentro `:261–265`. Efeitos da reabertura [nao verificado]. | `leitura_de_donos_do_ato` `:223`, `donos_relidos_sob_a_trava` `:249`; desligamento `:250`. | [nao verificado]. |
| `devolver_validacao_recusada` | C/D/Ch/P `validacao.py:284–285` → Decisão/projeção P `:309–313` → reabre D `:324` se necessário. | `:274` quando não há atomic anterior; interno `:306`. | Parcial. Atualiza campos P `:286–287`, composição fresca `:294–297`, D fechada `:320`; C cadastro inteiro [nao verificado]. | Evento dentro `:329–337`. | Resposta de hora, sem materialização, motivo escrito `:288–291`, validação composta `:296–301`; guarda C no downstream [nao verificado]. | Validação e acervo `:248–250`. |
| `devolver_paridade_bug_par_103` | C/D/Ch/P `validacao.py:365` → Decisão/projeção P `:387–392`. | `:364` | Sim P/D/C `:366`, predicado `:367`, K6 usando empresa `:371`; SFU de Empresa/Fechamento [nao verificado]. | Evento interno obrigatório `:393–404`, rollback se falha. | Predicado `:367`, K6 `:371–373`. | Acervo/serviço `:341–354`. |
| `devolver_instante_sem_texto_l130` | C/D/Ch/P `validacao.py:466` (anexo x_2). Escrita da resposta inteira descrita `:448–451`; implementação restante [nao verificado]. | `:465` (x_2) | Predicado `:415–439`; aplicação sob trava [nao verificado]. | Trilha descrita `:449–451`; demais [nao verificado]. | `impedimento_estoque_l130` `:415–439`. | Comando estoque `:410–411`. |
| `validar_pergunta`, inclui ramo `_aceitar_a_folga` | Trava compartilhada do plantio `validacao.py:759` → carimbo Decisão/projeção P `:809,177–180` → recalcular fechamento `:820` → par ou materializar `:837–841` → possível devolução `:847` e fechamento D `:852`; após atomic materializar disputa inteira `:862`. Ramo folga `:799–800`, chamadas de travas `:560,592` (x_2), demais ordem [nao verificado]. | `:756`, par savepoint `:683`, carimbo `:174`; nova transação recusa pós-rollback `:856`. | Parcial. Refresh P `:760`, cartão/estado/resposta/implausibilidade `:765–797`, K6 `:802`; no ramo hora reavalia K6 `:843`. Cadastro das demais entidades [nao verificado]. | Beco e recálculo on_commit descritos `:748–752`; recálculo chamado dentro `:820–821`; logs após atomic `:872,885,898`; aceite folga chama recálculo `:635–636`. | `travar_o_ato_do_plantio` `:759`, confirmação de irmã, cartão, resposta, implausibilidade e K6 acima. | Admin `:717,795`. |
| `recusar_pergunta` | C `validacao.py:1008` → P UPDATE `:1029` → reabrir_para_correcao `:1032–1033` → nota Ch `:1037` após atomic local. Ordem reabertura [nao verificado]. | `:1007`. | Sim P e C relidos `:1012`; guarda/cartão/disputa `:1013–1024`. | Nota/evento/log `:1037–1049`, push FCM direto `:1051–1054` após atomic local; eventual atomic externo/outbox [nao verificado]. | `_guarda` `:980–998`, reavaliada `:1022`, cartão e D `:1013–1021`. | Admin `:935`. | [nao verificado]
| `conferir_data_do_fato` | C `validacao.py:1101` → P UPDATE `:1115`. | `:1100`. | Sim P relida `:1102`, desligamento e fato `:1105–1107`, D/C via acesso [nao verificado]. | Log dentro `:1116–1121`. | Justificativa `:1096–1099`, divergência e idempotência `:1108–1112`. | Humano `:1071`, view `:1075–1078`. |
| `validar_lote_classe_a` | C `validacao.py:1199` → ação validar `:1208`; chamada indireta [nao verificado]. | Por item `:1196`. | Sim P/D/decisões `:1200–1201`, classe A `:1205`. Cadastro de escala/empresa subjacente [nao verificado]. | Ação e log/nota no atomic descrito `:1198`; demais [nao verificado]. | Reclassificação após C `:1202–1207`. | Botão tela e confirmação chat por admin `:1147–1150`. |

### Achados para as alíneas

- Inversão potencial envolvendo `confirmar_e_materializar`, Reg UPDATE antes de C (`regularizacao_ext.py:367–368,110`), versus materializador C antes de Reg UPDATE (`:110,204`), **somente se** houver atomic externo abrangendo confirmação. Atomic externo e simultaneidade em produção [nao verificado].
- Cadastro/estado anterior à trava. Materializador usa `reg.status` antes de C (`regularizacao_ext.py:53,110`) e não relê reg no corpo lido (`:104–209`). Pode, em tese, materializar regularização cujo estado mudou. Retomar seleciona estado antes da chamada `:222–228`. Recusar/enviar/confirmar usam estado da instância e atualizam (`:268–271,353–355,364–367`), com possibilidade lógica de sobrescrever estado concorrente. `relavrar` usa via e juiz sobre instância fornecida `relavra_via.py:117–127`, podendo sobrescrever via/veredito com decisão baseada em estado anterior. Ocorrência real [nao verificado].
- Sem guarda de Colaborador própria visível. `criar_regularizacao_externa` `regularizacao_ext.py:239–262`, `recusar_regularizacao_externa` `:265–278`, adicionar/remover/enviar/confirmar antes de materializar `:334–368`, `relavrar` `relavra_via.py:106–139` e `relavrar_dia` `:142–157`. Guarda indireta ou do chamador [nao verificado].
- Aferição da guarda já existente caberia após C explicitamente adquirido nas portas `materializar_regularizacao_externa` `regularizacao_ext.py:110`, `abrir_lote` `:321`, `devolver_validacao_recusada` `validacao.py:284`, `devolver_paridade_bug_par_103` `:365`, `recusar_pergunta` `:1008`, `conferir_data_do_fato` `:1101`, `validar_lote_classe_a` `:1199`, para os donos efetivamente adquiridos. `desfazer_carimbo_sem_lastro` já usa guarda mediante releitura `relavra_via.py:249`. Nos caminhos sem aquisição explícita local, exigência pode recusar caminho existente e não há prova de equivalência sem verificar chamadas. Quanto às portas da batida, a guarda não deve barrar a batida por regra do usuário no anexo x_1.

### Cobertura

- `regularizacao_ext.py` lido 37–280, 313–368. Não lido 1–36, 281–312.
- `relavra_via.py` lido 82–170, 188–276. Não lido 1–81, 171–187.
- `validacao.py` lido 165–451, 625–915, 934–1126, 1144–1258. Saída intermediária truncou parte das linhas 452–624, portanto detalhes do ramo `_aceitar_a_folga` e da devolução L130 [nao verificado]. Não lidos 1–164, 916–933, 1127–1143, após 1258.
- Chamadas indiretas de escrita e modelos FK cuja implementação não consta nos trechos lidos [nao verificado]. Limite de quatro comandos utilizado. Nenhum arquivo alterado.

## 20/12 16:31 · sessao 53b73e7e421b · - · - · origem=Ronald (tmux)

Leitura entregue ao agente principal, com nove portas identificadas, respectivas chamadas de trava, pontos de releitura e lacunas.

Achado principal: `agrupar_furos_sob_limbo` decide pelo defeito cadastral antes de `agrupar_furo` adquirir a trava do colaborador (`app/chamados/services/limbo_folgas.py:313–324`, `:263–276`).

O reparador do passivo reconfere classificação, dia, competência e entrega após adquirir as travas (`app/chamados/services/passivo_validado.py:431–449`, `:496–510`).

As aquisições transitivas posteriores de Ausência, Batida, FechamentoMensal e Pauta permanecem [não verificado]. Nenhum par invertido comprovado nesta leitura parcial.

## 20/12 16:29 · sessao 36f7dcf30e6b · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as sequências de trava pendentes antes de decidir a ordem global | onde: app/ponto/services/geofence.py:282-292,357-358,394-398

# MAPA-TRAVAS — LEITURA

Hash informado: `4c2c73a300a90d77f6fb5e2a9665cf974fbfa660`.

**Resultado parcial.** Há uma ordem explícita para os escritores de chamados e para a trava de entrega. A ordem global envolvendo vínculo, Posto, CelulaDia e ContadorPauta ainda está [nao verificado]. Os trechos lidos também revelam decisões de cadastro tomadas antes da aquisição das travas. `app/chamados/models.py:3239-3338`, `app/folha/export.py:599-620`, `app/ponto/services/geofence.py:282-398`.

## 1. JA FAZ? Mapa dos escritores

### Legenda

- `S/` = `app/ponto/services/`
- `M/` = `app/ponto/management/commands/`
- E = Empresa, C = Colaborador, V = vínculo de escala, D = DisputaSupervisao, Ch = ChamadoColaborador, P = PerguntaDisputa.
- SFU = `select_for_update`.
- Uma chamada delegada com sequência interna pendente está marcada como [nao verificado].
- INSERT, UPDATE e DELETE identificam operações de escrita. A aquisição efetiva das travas decorrentes das FKs e o momento de verificação de cada constraint permanecem [nao verificado].

As referências abreviadas correspondem aos caminhos indicados acima.

### Travas compartilhadas encontradas seguindo as chamadas

| Porta compartilhada | Ordem demonstrada | Referência |
|---|---|---|
| `PerguntaDisputa.trava_na_ordem` | MetricaSnapshot, quando solicitado → C por PK crescente, SFU `no_key=True` → D por PK → Ch por PK → P por PK, SFU `of=('self',)`. Os três últimos grupos dependem dos argumentos. | `app/chamados/models.py:3239-3338` |
| `travar_entrega` | E, SFU `no_key=True`. Exige transação aberta e registra a aquisição. | `app/folha/export.py:599-620` |
| `_abrir_ato` de ausência | E → C → Ausencia, SFU `of=('self',)`, com releitura da instância. | `S/ausencia.py:118-141` |
| Emissão de disputa | C → universo de D abertas → universo de Ch vivos. | `app/chamados/services/disputa_emissao.py:577,714`, `app/chamados/models.py:3239-3338` |
| `travar_contador` | ContadorPauta, criação se necessário → SFU. | `app/pautas/services.py:369-379` |
| `lavrar` contador | ContadorPauta, criação se necessário → UPDATE. Os `count()` sobre Pauta entram no cálculo do UPDATE. | `app/pautas/services.py:382-395` |

### Serviços — cadastro, escala e cobertura

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Designar cobertura | INSERT OrdemSubstituicao → transição Ch → nota. Pais envolvidos incluem titular, substituto, Posto e escala. Travas internas e FK [nao verificado]. `S/cobertura.py:103-138` | `S/cobertura.py:102` | Não. Cadastro e disponibilidade anteriores, `:74-93` | Push síncrono depois do atomic local, `:161-188`. UPDATE da ordem, `:192` | Disponibilidade e IntegrityError, `:85-93,145-159` | Supervisor POST, `:24-34` |
| Declarar cobertura passada, com substituto | INSERT OrdemSubstituicao → marcar Pauta feita → transicionar Ch → nota. `S/cobertura.py:298-337` | `:292` | Não, escala e marcos anteriores, `:285-290` | Evento dentro, `:302-307` | Temporal, identidade e dedup, `:280-296` | Pessoa, `:252-268` |
| Declarar cobertura passada, sem substituto | Ch → nota → escrever Pauta. Ordem efetiva das travas delegadas [nao verificado]. `S/cobertura.py:339-350` | `:292` | Não, `:285-290` | Sem push nesse ato, `:260-262` | Temporal e dedup, `:280-296,339` | Pessoa, `:252-268` |
| Declarar folga | C → `lancar_folga` com vínculo anteriormente carregado → fechar fio. Travas de V/CelulaDia internas [nao verificado]. `S/declarar_dia.py:190-209` | `:188` | Não para V, `:182-193` | [nao verificado] | Veto de precedência, `:120` | Admin, `:156-158` |
| Declarar falta | Delega a `veredito_celula`. `S/declarar_dia.py:213-219` | [nao verificado] | [nao verificado] | [nao verificado] | Veto e confirmação do retorno, `:120,217` | Admin, `:156-158` |
| Lançar ausência pelo copiloto | `criar_ausencia`. Sequência interna [nao verificado]. `S/checar_ausencia.py:45-48` | [nao verificado] | [nao verificado] | [nao verificado] | Delegada [nao verificado] | Pessoa, `:44-48` |

### Serviços — ponto, chamados e batidas

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Reconciliar cluster espúrio | Fechar Ch → abrir Ch. `S/cluster_espurio.py:191-215`. Travas delegadas [nao verificado]. | Sem atomic comum demonstrado, `:178-218` | Não demonstrada, situação e escala anteriores, `:185-189` | [nao verificado] | Situação e escala, `:185-188` | Cron/cartório, `:179-181` |
| Tratar legado do cluster | C, SFU pelo helper → reabrir Ch. `S/cluster_espurio.py:281-289` | `:280` | Sim, Ch, C e universo, `:283-285` | Evento interno, `:293-299` | Conferência do universo, `:264-268,285` | Pessoa, `:241-242` |
| Cobrar supervisão por afastado | Escrever Pauta. `S/afastado_avisa.py:74-79` | Sem atomic local demonstrado, `:46-83` | Não, `:62-68` | Falhas capturadas, `:80-83` | PK e dedup, `:54-68` | Batida, `:93-94` |
| Registrar alerta de turno | AlertaTurno `get_or_create` referenciando C. Trava FK [nao verificado]. `S/alerta_turno.py:24-25` | [nao verificado] | Não local, `:19-25` | [nao verificado] | Idempotência do `get_or_create`, `:24` | Cron, `:22` |
| Apagar alertas em ensaio | DELETE AlertaTurno. `S/alerta_turno.py:32` | [nao verificado] | [nao verificado] | [nao verificado] | Exige banco de ensaio, `:30-31` | [nao verificado] |
| Resolver cobrança de entrada sincronizada | Ch, transição com pauta → nota → Justificativa UPDATE → fechar disputa. `S/entrada_sincronizada.py:28-64` | Delegado [nao verificado] | Dia, Ch e marcos lidos antes, `:28-34` | Nota, `:39` | Delegada [nao verificado] | Evento, `:19-65` |
| `flip_tipo` | C → Batida, SFU. `S/flip_batida.py:23-24` | `:20` | Parcial, Batida relida `:25`, consulta de competência `:41-45` | Anotar e recomputar, `:51-60`. Forma de despacho [nao verificado] | Trava de C, `:23` | Pessoa ou serviço chamador [nao verificado] |
| Verificar geofence | Escritas AlertaGeofence → push → C, SFU → abrir/anexar Ch. `S/geofence.py:271-320,333-340,357-369` | `:357`, subato de chamado | Não para posto e raio, `:258-292,394-398` | Push síncrono antes desse atomic, `:333-340` | Recusa de nascimento e consulta de Ch vivo, `:359-364` | Batida, `:254-406` |
| Reavaliar chamados geofence | Consulta Posto → retratar Ch. Ordem interna [nao verificado]. `S/geofence.py:433-452` | Delegado [nao verificado] | Não demonstrada, `:433-443` | Log, `:458` | Recusa/retenção da porta, `:455-456` | Comando/evento de cadastro, `:417-424` |
| Fechar pelo marco do colaborador | Leitura CelulaDia → porta de fecho → nota. Ordem interna [nao verificado]. `S/lastro.py:488-498` | `:498` | [nao verificado] | Nota no mesmo ato, `:496-498` | Gate de fecho, `:496` | [nao verificado] |
| Regularizar turno órfão | Justificativa `get_or_create` → UPDATE → nota. Chamados e ausência internos [nao verificado]. `S/regularizacao.py:89-137` | `:87` | [nao verificado] | Nota, `:137` | [nao verificado] | [nao verificado] |
| Triagem, solicitar anuência | C, SFU → atendimento delegado. `S/triagem_batida.py:331-332` | `:331,382` | [nao verificado] | [nao verificado] | `leitura_de_donos_do_ato`, `:331` | Pessoa, `:331-382` |
| Triagem, bloqueio de horário CLT | C, SFU → Ch, com contexto horário/escala. `S/triagem_batida.py:450-479` | `:450` | [nao verificado] | Sessão, `:490` | `leitura_de_donos_do_ato`, `:450` | Pessoa, `:450-494` |
| Triagem, regularizar saída | Justificativa `update_or_create` → portas do atendimento. `S/triagem_batida.py:261-281` | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa, `:225-281` |
| Triagem, registrar E/S | Turno, escala e substituição anteriormente lidos → chamada de registro da batida → disputa → geofence/autoresolução. `S/triagem_batida.py:663-727,743-766` | Ordem interna do registro [nao verificado] | Dados anteriores às chamadas, `:663-727` | Geofence e autoresolução após registro, `:765-766` | Caminho sem recusa por horário, `:491-494` | Batida de chão, `:630-779` |
| Autoresolver F2/F4 | Consultar turno, Ch e CelulaDia → transicionar Ch → nota → Justificativa UPDATE. `S/triagem_batida.py:539,589-626` | Delegado [nao verificado] | Não demonstrada, `:539,589-609` | Nota, `:616` | [nao verificado] | Evento da batida, `:526-626,765-766` |
| Retratar batida por humano | `retratar_batida`, após conferir motivo ativo. `S/retratar_humano.py:175-185` | Delegado [nao verificado] | [nao verificado] | [nao verificado] | Conferência de motivo, `:175-180` | Pessoa, `:159-197` |
| Desfazer retratação humana | Anotar batida. Ordem interna [nao verificado]. `S/retratar_humano.py:217` | [nao verificado] | Prazo/status anteriores, `:207-215` | [nao verificado] | Prazo e status, `:207-215` | Pessoa, `:200-220` |
| Cobrar furos sem cobrança | `cartorio.julgar_celula`, com `forcar`. `S/furos_sem_cobranca.py:128` | Delegado [nao verificado] | C buscado antes da chamada, `:127` | [nao verificado] | Delegada [nao verificado] | Serviço público, `:117-132` |
| Vigia de hora | Advisory de sessão por E → julgamento CelulaDia. `S/vigia_de_hora.py:146-150,183,189` | Subato de emissão `:123` | Candidatos/decisão anteriores ao atomic, `:108-124` | Outbox `emitir_evento_celula`, `:124` | Advisory e avaliação temporal, `:146-183` | Cron, `M/vigia_de_hora.py:15,24` |

### Serviços — folha, HE e lavras

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Autorizar HE período, prévia | `autorizar_em_lote` → escrever Pauta. `S/autorizacao_he_periodo.py:277,299-302,244-246` | `:321`, rollback `:323` | Parcial, limite lido antes `:276`, números medidos novamente `:280` | On_commit cancelado pelo rollback, `:316-318` | [nao verificado] | Pessoa, `:306-318` |
| Autorizar HE período, confirmação | `autorizar_em_lote` → escrever Pauta. `S/autorizacao_he_periodo.py:277,299-302` | `:343` | Parcial, `:276-280` | Pauta no atomic, `:226-228`. Recalcular por evento em on_commit, `:316-318` | Comparação do diff, `:345-346` | Pessoa, `:330-339` |
| Lavrar DiaPago | DELETE DiaPago → bulk_create DiaPago. Referência C. `S/dia_pago.py:377-395` | `:393` | Não, monta dados antes, `:377-390` | [nao verificado] | [nao verificado] | [nao verificado] |
| Retratar DiaPago exportado | bulk_update DiaPago → salvar ajuste → bulk_create. `S/dia_pago.py:622-629` | `:618` | Não, lê FechamentoMensal, grade e DiaPago antes, `:545-551,588-605` | Evento da guarda antes do atomic, `:538-540` | Competência guardada, `:535-544` | Comando, `:506` |
| Apurar furo da exportada | UPDATE DiaPago verdadeiro → UPDATE falso. `S/dia_pago.py:761-763` | `:759` | Não, seleciona linhas antes, `:730-748` | Evento dentro, `:764-771` | Rejeição de `furos=None`, `:730` | [nao verificado] |
| Apurar lote HE pendente | MetricaSnapshot SFU → se ausente, advisory transacional → repetir SFU. `S/he_pendente_lavrado.py:275-282` | `:224,286` | Parcial, decisões relidas `:227-230`, limite E anterior `:193` | Revogação anterior ao lote, `:198-205` | Trava do retrato, `:226,275-282` | Serviço público, `:186-235` |
| Decidir ponta pequena | `recusar_ponta_pequena`, após leitura de limite E, motivo e minutos. `S/ponta_pequena.py:89-105` | Delegado, comentário `:25` | Parcial alegada no comentário `:25`, execução completa [nao verificado] | Consumidor do outbox, `:110-118` | Pré-filtro, `:102` | Evento, `:110-118` |
| Lavrar par-relâmpago | C, SFU → MetricaSnapshot `get_or_create` e UPDATE. `S/par_relampago_na_lista.py:131,159,168` | `:116` | Sim para C/E, `:141` | [nao verificado] | Trava de C, `:131` | Serviço público |
| Travar batidas do sinal | E → C → Batidas por PK. A ordem E consta do contrato local, sua aquisição completa nesta chamada [nao verificado]. `S/par_relampago_na_lista.py:172-187` | `:182` | [nao verificado] | [nao verificado] | Trava C e Batidas, `:185-186` | Serviço chamado por atos de par |
| Classificar par novo | Travas do sinal delegadas, sequência integral [nao verificado]. `S/par_relampago_na_lista.py:220-239` | `:220` | C relido por empresa, `:239` | [nao verificado] | [nao verificado] | Serviço público |
| Ratificar retratação pelo cron | Sequência interna [nao verificado]. `S/par_relampago_na_lista.py:461` | `:461` | [nao verificado] | [nao verificado] | [nao verificado] | Cron, `:461` |
| Restaurar par | Sequência interna [nao verificado]. `S/par_relampago_na_lista.py:482` | `:482` | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| Manter par | Sequência interna [nao verificado]. `S/par_relampago_na_lista.py:511` | `:511` | [nao verificado] | Reabertura da porta tem on_commit em `:453`. Encadeamento específico [nao verificado] | [nao verificado] | [nao verificado] |
| Medir diff da frota | Recalcular → callback de mutação → recalcular. Travas dependem do callback. `S/diff_frota.py:84-88` | `:72`, rollback `:89` | [nao verificado] | Rollback, `:89` | [nao verificado] | Ensaio, `:72-89` |

### Serviços — Pauta e ContadorPauta

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Sincronizar pautas do esmeril | Escrever Pauta / marcar feita. `S/pautas_do_esmeril.py:76-79` | Delegado [nao verificado] | Não, lê C/Posto e pautas antes, `:27-49,63-74` | [nao verificado] | Comparação das pautas vivas, `:63-68` | `M/pautas_do_esmeril.py:10-16` |
| Sincronizar pautas dos deslogados | Escrever Pauta / marcar feita. `S/pautas_dos_deslogados.py:77-80` | Delegado [nao verificado] | Não, alvo e pautas anteriores, `:62-72` | [nao verificado] | Comparação das vivas, `:65-72` | Serviço público, `:52-86` |
| Sincronizar pautas dos discordantes | Escrever Pauta / marcar feita. `S/pautas_dos_discordantes.py:205,211` | Delegado [nao verificado] | Não, `:187-199` | [nao verificado] | Comparação das vivas, `:189-199` | `M/pautas_discordantes.py:122-124` |
| Revisão semanal de ausência | `escrever_semanal`, delega Pauta. `S/vigia_ausencia.py:277` | Delegado [nao verificado] | Contadores anteriores, `:276` | [nao verificado] | [nao verificado] | Cron semanal, `:265-281` |

A escrita de ContadorPauta foi localizada na porta compartilhada `app/pautas/services.py:382-395`. O encadeamento completo de cada `escrever` e `marcar_feita_pelo_sistema` até o contador permanece [nao verificado].

### Comandos — portas de aplicação, reparação e ensaio

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `alertar_disputas_pendentes` | D, renovar contexto. `M/alertar_disputas_pendentes.py:48` | Delegado [nao verificado] | Não demonstrada, D/C/E lidos antes, `:33-35` | Push direto, `:59,103` | Contexto de idempotência, `:48` | Cron diário, `:28` |
| `aplicar_09_corte_b` | Recalcular frota → restaurar FechamentoMensal, em lote. `M/aplicar_09_corte_b.py:230-251` | `:228` | Dados anteriores à trava, `:202-211` | Snapshot externo prévio, `:219-224` | Competência guardada, `:187-192,232` | Pessoa, `--aplicar`, `:23` |
| `aplicar_09_he_intra` | Restaurar FechamentoMensal. `M/aplicar_09_he_intra.py:147-150` | Aplicação sem atomic externo, `:157-158`. Ensaio, `:161-168` | Medição/delta anteriores, `:99-119,139-147` | Foto anterior, `:125-131` | Interna [nao verificado] | Pessoa, `:157-168` |
| `censo_fase_12x36` | Julgar V → executar V. `M/censo_fase_12x36.py:427-428` | Delegado [nao verificado] | Escala/vínculo e decisão anteriores, `:402-425` | Snapshot prévio, `:398-399` | Decisão de no-op/âncora/template, `:419-425` | Pessoa |
| `curar_ausencia_sem_fim` | `rederivar_fim`, Ausencia. `M/curar_ausencia_sem_fim.py:50` | Delegado [nao verificado] | Candidatas anteriores, `:29-34` | Evento depois, `:60-66` | Dry por padrão, `:42-44` | Pessoa |
| `curar_residuo_bug115` | Renovar contexto Ch. Outro ramo gera CelulaDia → julga → transiciona Ch com pauta → nota. `M/curar_residuo_bug115.py:124-165` | `:123`, ramo do contexto | Não demonstrada, ata/escala e chamados anteriores, `:75-87` | Nota, `:162-165` | Aplicação explícita, `:91` | Pessoa |
| `desvio_o68b`, ensaio | Recalcular FechamentoMensal. `M/desvio_o68b.py:93-99` | `:93`, rollback | [nao verificado] | Rollback, `:95-99` | Ensaio | Pessoa |
| `desvio_o68b`, reversão | Restaurar FechamentoMensal por C ordenado. `M/desvio_o68b.py:194-199` | `:192` | Snapshot anterior, `:195-196` | [nao verificado] | Interna [nao verificado] | Pessoa, `:184-199` |
| `marcar_abandono_provisorio` | Ausencia pela porta `garantir_ausencia`, importada em `M/marcar_abandono_provisorio.py:10`. E e competência importadas em `:24-25`. Sequência efetiva [nao verificado]. | `:22` | [nao verificado] | [nao verificado] | `--apply`, `:18-20` | Comando, `:16` |
| `rederivar_minutos_h06_comp11` | E → C → Ausencia SFU via `_abrir_ato` → editar Ausencia. `M/rederivar_minutos_h06_comp11.py:136-140,168-172`, `S/ausencia.py:118-141` | `M/rederivar_minutos_h06_comp11.py:136` | Sim para Ausencia e identidade, `:140-153`. Derivação integral [nao verificado] | Diário de snapshot dentro, `:164-165`, trilha `:180-187` | Identidade, minutos esperados, carimbo, cerca, alteração de outros campos, `:143-188` | Pessoa, `:197-198` |
| `reverter_situacao_afastado` | Colaborador UPDATE por `gravar`; helper de trava do cadastro chama `trava_na_ordem`. `M/reverter_situacao_afastado.py:73`, `app/colaboradores/services/colaborador.py:81,126-137` | Interno em `gravar`, `app/colaboradores/services/colaborador.py:130` | Parcial. Juiz do afastamento anterior, `M/reverter_situacao_afastado.py:60-67`. Há guarda do cadastro, `app/colaboradores/services/colaborador.py:132-135` | Evento após `gravar`, `M/reverter_situacao_afastado.py:77-80` | Guarda de situação, `app/colaboradores/services/colaborador.py:129-133` | Pessoa, `M/reverter_situacao_afastado.py:54-67` |
| `reabrir_chamados_ausencia_aberta` | Reabrir Ch → nota. `M/reabrir_chamados_ausencia_aberta.py:48-53` | Delegado [nao verificado] | Não demonstrada, Ausencia consultada em `:30-38` | Nota, `:49-53` | Seleção de ausência aberta, `:35-38` | Pessoa, `:44-46` |
| `reconciliar_fantasmas` | Resolver perguntas/disputas → nota → evento. `M/reconciliar_fantasmas.py:271-298` | Delegado [nao verificado] | [nao verificado] | Evento de auditoria, `:283-298` | Recusa de competência entregue, `:273-277` | Comando dry/apply, `:307-311` |
| `marcar_foto_ausente_retro` | C → D abertas → Ch vivos, via emissão de disputa. `M/marcar_foto_ausente_retro.py:96-104`, `app/chamados/services/disputa_emissao.py:577,714` | Delegado [nao verificado] | Candidatas e presença de foto lidas antes, `M/marcar_foto_ausente_retro.py:65-77` | [nao verificado] | Dry por padrão, `:89-93` | Pessoa, `:89-104` |
| `reavaliar_ausencias_lancadas` | Ch, pela porta `reconciliar_por_ausencia`. `M/reavaliar_ausencias_lancadas.py:52-55` | Delegado [nao verificado] | Parcial, repete consulta da porta no apply, `:34,53` | [nao verificado] | Modo alarme impede aplicação, `:26,44-50` | Comando |
| `reconciliar_vinculo` | Retratar Ch. `M/reconciliar_vinculo.py:64-71` | Delegado [nao verificado] | Não demonstrada, lê posto/vínculo e GPS antes, `:31-51` | Evento após retratação, `:72-83` | Premissa morta e dry/apply, `:45-61` | Comando |
| `reconciliar_alertas_geofence` | UPDATE AlertaGeofence. `M/reconciliar_alertas_geofence.py:52` | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Comando |
| `zerar_dados_operacionais` | Exclusões de AlertaGeofence → AlertaTurno → PushSubscription → Ausencia → FechamentoMensal → Justificativa → Batida → ImportacaoAEJ → PingGeo. `M/zerar_dados_operacionais.py:85-98`. Exclusões de chamados anteriores [nao verificado]. | `:80` | [nao verifi

[truncado em 20000 de 41881 caracteres]

## 20/12 16:24 · sessao 50fe98de48d5 · - · - · origem=Ronald (tmux)

Complemento a-l. Cada referência abaixo tem prefixo `app/ponto/management/commands/`. Onde há delegação, a sequência interna deve ser completada pela leitura do serviço correspondente ou marcada [não verificado]. Execução simultânea em produção [não verificado].

| Porta | Atos em ordem e referências | Atomic externo | Releitura | Efeito/guarda | Origem |
|---|---|---|---|---|---|
| detectar_ausencias | Chamado.abrir :705; espelhar :756, agrupar :773, contexto :777, repasse disputa :830; fechar via transicionar_com_pauta :850,865,877 → nota :853,868,880 | [não verificado] | Cadastro prévio :599–680, revalidação interna [não verificado] | Vetos :608–639,667, pergunta CSF :863, push direto :790–799 | Cron/pessoa [não verificado] | [nao verificado]
| detectar_cluster_espurio | reconciliar_colab :81 | Delegado | Escala prévia :71 | --apply :69 | Comando |
| detectar_intervalo_ausente | transicionar_com_pauta :143 | Delegado | C/empresa/posto/vínculo prévios :116–118 | CSF :141, dry :110 | Comando |
| detectar_par_relampago | classificar_par_novo :248,261 | Delegado | Escala prévia :230 | dry :228 | Comando |
| detectar_vinculo_divergente | lavrar MetricaSnapshot :29–30,52 | Delegado | Itens prévios :42 | frota/janela :44–51 | Comando |
| diff_janela_he | atualizar_empresa :101,103 | :74 | C/empresa prévios :99 | Ensaio; trava interna [não verificado] | Pessoa |
| diff_janela_he_total | atualizar_empresa :106–107 via diff_frota.medir :109–111 | diff_frota | [não verificado] | rollback :114, JSON após :150 | Pessoa |
| diff_reclassificar_partido | recalcular_fechamento_mes :194; no segundo atomic Empresa NO KEY via travar_entrega :244 (competência guardada, sem veto inicial) → TipoEscala reclassificar_base :255 → recalcular_fechamento_frota :256 | :193,235 | Sim para guarda de competência :245–246; plano anterior :232 | rollback :197, guarda :236–251, snapshot :183–188 | Pessoa |
| escalonar_chamados_supervisao | contexto Chamado :65; marcar_escalonado_dp :104; N2 escalar_urgencia :133 → contexto :139; N3 Disputa :158 → Chamado :162; N4/N5 contexto :178,194 | N2 :132 | Prévia :43–47,58–60; interna [não verificado] | push direto antes :99,115,173,189 | Comando | [nao verificado]
| escalonar_documentos_ausencia | escalonar_aguardando_documento :25–26 | Delegado | [não verificado] | apply :26 | Comando |
| fechar_chamados_ausencia | fechar_chamados_ausencia_decidida :44 | Delegado | Alvos prévios :29 | dry :41–43 | Pessoa |
| fechar_chamados_meio_periodo | transicionar_com_pauta → ch.fechar :110–111 | Delegado | Vínculo ativo prévio :60–61, texto usa template anterior :111 | apply :95–97 | Pessoa |
| fechar_chamados_vinculo_na_lista | transicionar_com_pauta → cancelar :58–60 | Delegado | Lista anterior :33–43 | exige lavra :33–35, apply :53 | Pessoa |
| flip_automatico | flip_tipo :72 (C → Batida em services/flip_batida.py:23–24) → notas Chamado :80–83 | :66 | Tipo e causa prévios :42–46,67–71; interna [não verificado] | push após :87–91 | Comando |
| folga_que_sumiu | recalcular_fechamento_mes :70 | :69 | [não verificado] | rollback :71 | Pessoa |
| gerar_batidas_smoke_motor | semear :107 | :106 | [não verificado] | dry/executar :100–103 | Pessoa |
| gerar_celulas | medir :346 → regenerar hoje :347 → gerar_celulas_periodo :349 → lavrar :353 | :345 | Medida anterior :346 | guardas e locks internos [não verificado] | Comando |
| lavrar_deslogados | MetricaSnapshot.update_or_create :69 → sincronizar pauta :82 | Sem atomic comum visível :65–82 | Apuração anterior :82 | apply :65–67 | Comando |
| lavrar_dias_pagos | recalcular com somente_leitura+lavrar DiaPago :108–109 ou retratar_exportada :125 | Delegado | Decisão exportada antes :106 | hash FM :134–141, risco de escolher ramo antigo e DiaPago distinto do gravado :99–101 | Comando |
| lavrar_estoque_par_relampago | travar_batidas_do_sinal :45 (Empresa→C→Batida pelo serviço) → lavrar :67 | :18 | Sim, Batida e C/empresa/origem :46–48 | dry :14–16 | Pessoa |
| lavrar_he_pendente | apurar_lote :38 | Delegado | Empresa prévia :31 | apply :25 | Comando |
| lavrar_status_competencia | julgar_colab :56–57 | Delegado | Empresa/janela :39–40, C/Células :50–54 prévios | Status entregue informativo :43 | Pessoa |
| lavrar_cxr_do_motor | lavrar :40 | Delegado | Dados prévios :36 | apply :37 | Comando |
| lavrar_teto_do_dia | lavrar :34 | Delegado | Dados prévios :30 | apply :31 | Comando |
| cobrar_furos_sem_cobranca | cobrar :30 | Delegado | Medida anterior :19 | apply :27 | Pessoa |
| emitir_turno_aberto_retroativo | Chamado.abrir :151 | Delegado | Vínculo/ausência prévios :104–109, dedupe :118–125, fim :148 | dry verifica porta :134,138 | Pessoa |
| emitir_furo_retroativo | futura emissão [não verificado] | [não verificado] | Célula/EC :78–80, cobertura :104, classifica :106–115, parcial :126, vínculo :135 | [não verificado] | Pessoa |

`fechar_cobranca_com_lastro` apenas vigia no trecho :52–53,77–83. `alertar_justificativas_sla` leitura :19–20 e push :32. `diff_calculador` neutraliza lavra e usa somente leitura :129–143. [nao verificado]

Inversão adicional confirmada [não verificado]. Possíveis dados antigos: detectar_ausencias, vínculo, posto, cobertura e horário :608–680,845–882; fechar_chamados_meio_periodo, template :60–61,110–111; fechar_chamados_vinculo_na_lista, evidência anterior :33–43,58–60; flip_automatico, tipo/causa :42–46,67–72; emitir_turno_aberto_retroativo, cobertura/horário :104–109,148–151; lavrar_dias_pagos, escolha entre motor e retrato :99–109,125. Nos serviços delegados, guarda e releitura internas [não verificado].

Arquivos com sed a-l: alertar_disputas_pendentes, alertar_justificativas_sla, aplicar_09_corte_b, aplicar_09_he_intra, aplicar_col900, aplicar_janela_he_total, apurar_furo_da_exportada, backfill_b5_insumos, celula_veredito_velho, censo_fase_12x36, curar_ausencia_sem_fim, curar_residuo_bug115, desvio_o68b e todos os nomes da tabela acima, mais diff_calculador, fechar_cobranca_com_lastro. Os trechos de aplicar_col900, aplicar_janela_he_total, apurar_furo_da_exportada, backfill_b5_insumos e celula_veredito_velho foram truncados na entrega da ferramenta, logo [não verificado] além das linhas do anexo. 

Sem sed: ausência_bloqueante_sem_fim, ausencias_sem_efeito_na_celula, batidas_retratadas_por_humano, bordas_realizado, carimbo_gravado, censo_col900, checklist_golive, diff_col900, diff_espelho_alimentacao, diff_passivo_s84, dna_x_batida_real, e6_oraculo, e6_piso_autopsia, esmeril_espelho, faltas_de_hoje_sem_cobranca, furos_sem_cobranca_viva, furos_vetados_por_regua, lavrar_abriu_nao_bateu, __init__. Todos foram incluídos na busca inicial rg, cobertura semântica incompleta.

_5778 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
