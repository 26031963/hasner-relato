# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 21:54** · publicado em **18/12/2026 21:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 21:54 · sessao f9ffffefcadb · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suite, seguido do opus verificador | onde: app/folha/fora_da_folha.py:353

## 1. Construção

| Arquivo | Bloqueio | Alteração |
|---|---|---|
| `app/folha/fora_da_folha.py:353` | B1 | Preserva o texto do fio do colaborador, consulta as permissões das ofertas administrativas e devolve `aviso_cadastral` em campo próprio. |
| `app/escala/services/cadastro_realidade.py:1126` | B2 | Compara vínculo histórico e mês civil da medição antes de suprimir a A11 agregada. |
| `app/ponto/services/esmeril_espelho.py:278` | B2 | A lavra passa a conservar `medido_ate` e `ecs_a11`, testemunhas da medição existente. |
| `app/ponto/services/esmeril_espelho.py:38` | B3 | Extrai a caminhada por competência, compartilhada pela janela do Esmeril e pelo leitor dos Retratos. |
| `app/escala/services/cadastro_realidade.py:660` | B3 | Percorre as competências abertas até a primeira entregue ou o Retrato mais antigo. |
| `app/escala/services/cadastro_realidade.py:1349` | B4 | Retira a A11 datada quando o desempate obtém resposta diferente de CADASTRO. Conserva-a perante `None`. |
| `app/folha/fora_da_folha.py:22` e `app/escala/services/cadastro_realidade.py:1429` | F7 | Corrige a descrição do aviso cadastral e a legenda do PDF. |
| `app/folha/tests/test_dono_cadastral_do_dia.py:216` | B1–B4 | Acrescenta e reforça os casos de regressão, com relógio congelado. |

Em B2, acrescentei as duas testemunhas à lavra porque a data da publicação pode diferir do fim da janela medida e o vínculo histórico pode ser corrigido posteriormente. Ambas vêm da medição existente. Lavras anteriores usam o carimbo e o carregador histórico como evidência disponível. Sem data ou vínculo recuperável, conserva-se a agregada. `app/ponto/services/esmeril_espelho.py:115-119,250-279`, `app/escala/services/cadastro_realidade.py:1126-1142,1226-1230`

## 2. Provas pedidas

### B1 — Oferta e permissão

`enderecos` já chega filtrado à retenção individual.

- `publicacoes_dos_dias` chama `destinos_das_datas` e entrega ao serializador somente os destinos resultantes. `app/folha/portas_retencao.py:340-355`
- O C19 aplica `pode_abrir` às telas administrativas e verifica as permissões da Central e do chamado. `app/chamados/services/tarefa_do_dia.py:1015-1058`
- O fio do colaborador publica `porta_app`. A projeção dos endereços administrativos mora em `_ofertas_da_retencao`. `app/chamados/services/tarefa_do_dia.py:847,923-980`
- A retenção individual usa essa oferta e o portão existente `enderecos_autorizados_na_foto` para distinguir a ausência de endereço administrativo da falta de permissão. `app/chamados/services/tarefa_do_dia.py:1150-1161`, `app/folha/fora_da_folha.py:353-376`

O caso do dia 16/12 informado no laudo fica coberto pelo selo do fio colab. O resultado efetivo em produção permanece [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:216-236`

### B2 — Identidade da pendência

A medição da A11 consulta `vinculo_do_dia_carregado` para o fim da janela. A lista consulta sua versão plural, que usa a mesma autoridade, e exige coincidência do vínculo e do mês civil. `app/ponto/services/esmeril_espelho.py:113-119`, `app/escala/alimentacao.py:329-346`, `app/escala/services/cadastro_realidade.py:1139-1142,1226-1230`

### B3 — Universo

`janelas_da_lista` consulta K6 durante a caminhada. `janela` conserva a competência inicial e a parada por célula, terminando ontem. O leitor do Retrato acrescenta o limite do acervo existente. `app/ponto/services/esmeril_espelho.py:38-78`, `app/escala/services/cadastro_realidade.py:660-669`

`competencias_a_lavrar` permanece com seu contrato anterior, incluindo o uso pelo C11. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/escala/services/cadastro_realidade.py:612-640`

### B4 — Precedência confirmada

O juiz retorna CADASTRO diante de folga indefinida na linha 98, antes dos ramos BATIDA nas linhas 104 e 106. A condição exigida pelo brief está garantida. `app/ponto/management/commands/e6_oraculo.py:98-110`

## 3. Quem mais lê

- **`o_que_segura`** — consumidores encontrados nos selos de retenção, fio, portas, HE, alimentação e desligamento. `app/folha/tests/test_haiku_fora_da_folha.py:91`, `app/folha/tests/test_os6_botao_do_dia_c3.py:151`, `app/folha/tests/test_os6_botao_do_dia_c6.py:63`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:131`, `app/folha/tests/test_he_retem_so_o_colab.py:589`, `app/folha/tests/test_lei_desligado_nao_trava.py:102`, `app/chamados/tests/test_e3_portas_tarefa.py:269`, `app/chamados/tests/test_e3_leitores_c17_chamadores.py:122`, `app/chamados/tests/test_n1_alimentacao_unica.py:161`, `app/chamados/tests/e3_v8_apoio.py:110`, `app/chamados/tests/test_e3_r3_c15_sem_banco.py:282`. Outros consumidores externos à cópia [nao verificado].
- **`janela` e `assinaturas_do_colab`** — anomalias individuais, frota, API da mensageria e escala certa. `app/ponto/services/esmeril_espelho.py:222-260`, `app/api/views_mensageria.py:1824`, `app/escala/services/escala_certa.py:42`.
- **Lavra do Esmeril** — Cadastro x Realidade, aplicação de proposta, escala automática, validação dos chamados, pautas e comando do Esmeril. `app/escala/services/cadastro_realidade.py:1017`, `app/escala/views.py:723`, `app/escala/services/escala_auto.py:168`, `app/chamados/services/validacao.py:1358`, `app/ponto/services/pautas_do_esmeril.py:57`, `app/ponto/management/commands/esmeril_espelho.py:16`.
- **`_folgas_retidas_publicadas` e `um_dono_por_dia`** — chamadas por `lista`. Seus resultados alimentam HTML, PDF, vigia do fio e os comandos consumidores de C7 e C8. `app/escala/services/cadastro_realidade.py:1096,1116`, `app/escala/views.py:760-766`, `app/chamados/services/vigia_fio.py:192-197`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:28-34`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:36-42`.

## 4. RED esperado

Todos os selos abaixo pertencem a `app/folha/tests/test_dono_cadastral_do_dia.py`. O motivo do RED indicado é por leitura estática. A execução contra a BASE permanece [nao verificado].

| Caso | Teste | Motivo esperado do RED | [nao verificado]
|---|---|---|
| B1a | `test_pendente_no_app_tem_dono_unico_e_dia_na_lista` — linha 216 | Texto de destravamento do app substituído pela falta de acesso. |
| B1b | `test_retencao_individual_endereco_administrativo_sem_permissao` — linha 238 | Ausência do campo próprio do aviso. Confere também o usuário autorizado. |
| B2a | `test_a11_agregada_e_datada_do_mes_anterior_do_mesmo_vinculo` — linha 425 | Supressão indevida entre meses distintos. |
| B2b | `test_a11_agregada_do_vinculo_de_ontem_e_datada_do_novo` — linha 435 | Supressão pelo vínculo de hoje. |
| B2c | `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos` — linha 444 | A agregada sobra apesar da identidade histórica. Inclui controles da lavra antiga e da falta de data. |
| B2 adicional | `test_a11_usa_fim_medido_quando_carimbo_da_lavra_e_de_outro_mes_da_janela` — linha 460 | Supressão usando o mês incorreto da medição. |
| B2 adicional | `test_a11_preserva_agregada_quando_vinculo_historico_muda_apos_lavra` — linha 470 | Perda da pendência do vínculo originalmente medido. |
| B3a | `test_a11_visita_retrato_da_terceira_competencia_aberta` — linha 491 | Aviso da terceira competência ausente. |
| B3b | `test_a11_para_na_competencia_entregue_sem_pular_para_a_anterior` — linha 498 | Falha no controle anterior à entrega. Depois da entrega, exige a exclusão das duas competências anteriores. |
| B4 | `test_a11_lavrada_e_c9_divergentes_leem_o_juiz_atual` — linha 512 | A11 antiga permanece após resposta BATIDA. |

**Inversão solicitada em B4:** o teste passa a exigir somente C9 no dia, com dono BATIDA e ação de regularização. Confere a ausência da ordem cadastral falsa no HTML e PDF e a conservação da A11 quando o juiz responde `None`. `app/folha/tests/test_dono_cadastral_do_dia.py:512`

## 5. Mutantes

Os quatro blocos foram conferidos individualmente com `git apply --check --no-index`, com rc 0. A morte dos mutantes pela execução dos selos permanece [nao verificado].

### M-B1

Restaura a associação entre aviso cadastral sem link e falta de acesso, retirando o campo próprio do aviso. RED esperado em B1a e B1b.

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -348,32 +348,15 @@
     portas = {d['data']: _porta(colab, d['data'], _cg, turnos_por_data=turnos) for d in _dias}
     publicacoes = publicacoes_dos_dias(colab, _dias, portas, agora, para_lavra=False, usuario=usuario,
                                       pode_abrir=pode_abrir, turnos_por_data=turnos)
-    # A publicação individual recebe endereços já filtrados. Quando faltam,
-    # leia a oferta do C19 e o portão de permissão, inclusive o da Central.
-    sem_links = [(d, p) for d, p in zip(_dias, publicacoes)
-                 if p.get('aviso_cadastral') and not p['enderecos'] and p['acao']['acao']]
-    sem_acesso = set()
-    if sem_links:
-        from chamados.services.tarefa_do_dia import _ofertas_da_retencao, enderecos_autorizados_na_foto
-
-        ofertas = [(d['data'], destino) for d, p in sem_links
-                   for destino in _ofertas_da_retencao(
-                       portas[d['data']] or {}, colab, d['data'], {p['acao']['acao']}, d)]
-        autorizados = {dia for dia, destino in enderecos_autorizados_na_foto(ofertas, usuario)
-                       if destino['tela'] in ('central_chamados', 'chamado')
-                       or pode_abrir is None or pode_abrir(destino['tela'])}
-        sem_acesso = {dia for dia, _ in ofertas} - autorizados
     for d, _publicacao in zip(_dias, publicacoes):
         _f = _publicacao['fio']
         _links = [link_da_publicacao(_publicacao, destino) for destino in _publicacao['enderecos']]
         _dest = texto_das_portas(_links) if _publicacao['causal'] else DESTRAVA[_f]
-        if d['data'] in sem_acesso:
+        if _publicacao.get('aviso_cadastral') and not _links:
             _dest = 'Sem acesso à tela da ação'
         _out.append({'data': str(d['data']), 'veredito': d['veredito'], 'motivo': d['motivo'],
                      'fio': _f, 'destrava': _dest, 'chamado': _publicacao['fila'],
                      **_publicacao['acao'], 'portas': _links, 'nao_sei': _publicacao['nao_sei']})
-        if 'aviso_cadastral' in _publicacao:
-            _out[-1]['aviso_cadastral'] = _publicacao['aviso_cadastral']
     # DESLIGADO NAO RETEM (LEI-DESLIGADO-NAO-TRAVA, corte Ronald 13/11 11:22): os dias sem decisao dele saem aqui como
     # INFORMATIVO para o DP (rescisao), nunca em `dias` (trava) -- pela porta `folha/export.py::informativo_rescisao`,
     # que pergunta ao MESMO laco do retentor. Nao desligado = lista vazia.
```

### M-B2

Restaura a supressão pelo vínculo de hoje, retirando a comparação com a medição e o mês. RED esperado nos cinco testes B2. [nao verificado]

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1223,11 +1223,7 @@
                 continue
             if cod == 'A11':
                 da_lavra.add(cid)
-                ec_da_lavra = getattr(ecs_da_lavra.get(cid), 'pk', None)
-                ec_medido = (d['ecs_a11'] or {}).get(str(cid)) if 'ecs_a11' in d else ec_da_lavra
-                if ec_da_lavra is not None and ec_medido == ec_da_lavra and any(
-                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_da_lavra
-                        and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
+                if any(a['codigo'] == 'A11' and a['ec_do_dia'] == v.get('ec_id') for a in cad.get(cid, ())):
                     continue
                 _e = por_cod.setdefault(cod, {'colabs': set(), 'ocorrencias': 0})
                 _e['colabs'].add(cid)
```

### M-B3

Restaura o universo de duas competências do leitor de Retratos. RED esperado em B3a e no controle inicial de B3b.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -648,20 +648,19 @@
     from colaboradores.models import Empresa
     from escala.alimentacao import vinculos_dos_dias
     from folha.models import RetratoFolha
+    from folha.export import competencia_entregue
     from folha.portas_retencao import avisos_cadastrais_da_linha
-    from ponto.services.esmeril_espelho import janelas_da_lista
+    from ponto.services.he_pendente_lavrado import competencias_a_lavrar
 
     emps = Empresa.objects.filter(ativa=True)
     if empresas is not None:
         emps = emps.filter(pk__in=empresas)
     por_dia = {}
     for emp in emps.order_by('pk'):
-        fotos = RetratoFolha.objects.filter(empresa=emp)
-        mais_antiga = fotos.order_by('ano', 'mes').values_list('ano', 'mes').first()
-        if mais_antiga is None:
-            continue
-        for _, fim in janelas_da_lista(emp, hoje, competencia_minima=mais_antiga):
-            foto = fotos.filter(ano=fim.year, mes=fim.month).first()
+        for mes, ano in competencias_a_lavrar(emp, hoje):
+            if competencia_entregue(emp.pk, mes, ano):
+                continue
+            foto = RetratoFolha.objects.filter(empresa=emp, mes=mes, ano=ano).first()
             if foto is None:
                 continue
             for linha in foto.linhas or ():
```

### M-B4

Retira a remoção da A11 obsoleta após a resposta do juiz. RED esperado em `test_a11_lavrada_e_c9_divergentes_leem_o_juiz_atual`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1346,8 +1346,6 @@
         for a in assinaturas:
             if a['codigo'] == 'C14' and not cadastro_do_dia(cid, dia)['sem_vinculo_no_dia']:
                 cad[cid].remove(a)
-            elif a['codigo'] == 'A11' and dono is not None and dono != 'CADASTRO':
-                cad[cid].remove(a)
             else:
                 a['dono_do_dia'] = dono
         if not cad[cid]:
```

## 6. Entrega para certificação

Verificação estática de sintaxe concluída nos quatro arquivos alterados. Execução Django, RED, morte dos mutantes, suíte integral e resultado em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=leitores da publicação do C19 e da A11 datada, testemunha=`RetratoFolha.linhas`, K6, fim e vínculo da lavra, RED=casos da seção 4, quem-mais-le=seção 3, juízes novos=0, padrão=juiz único. `app/folha/fora_da_folha.py:353-376`, `app/escala/services/cadastro_realidade.py:644-683,1126-1142,1349`, `app/ponto/services/esmeril_espelho.py:38-78,115-119`.

## 18/12 21:54 · sessao 7c309a3df4c3 · - · - · origem=Ronald (tmux)

A sonda da lacuna b foi encaminhada ao agente principal com as duas alternativas, controle inativo, critérios de elegibilidade da x₂ e hipóteses explícitas sobre a distribuição da duração.

O rateio da HE noturna depende da localização hipotética da pausa dentro da base. O escritor vigente calcula essa parcela recuando pelo tempo trabalhado a partir do fim do período. `app/ponto/motor_calculo_v2.py:430-472,1127-1145`

O histórico registra a pergunta quantitativa como respondida, mas a resposta localizada permanece “noturno como na base”, sem estabelecer a distribuição escalar. `app/docs/RELATO.md:11149`, `app/docs/PROMPTS.md:3026,3718`

Execução da sonda e resultados financeiros [nao verificado]. Nenhum arquivo alterado.

## 18/12 21:54 · sessao fd1a3f4a1039 · ESCADA-PELA-COTA-1312-1825 · leitura · origem=Code

RESUMO: achado | proximo: redesenhar a prova do disparo e do rearme | onde: bin/disjuntor.py:2932

O LAÇO disparou corretamente. As duas conferências apontam `bin/disjuntor.py`, com cinco bloqueios em cada volta. A próxima construção depende da decisão do LAÇO conferida pelo Code. `x_1_laudo_c3.md:1`, `x_2_laudo_c2.md:1`, `CLAUDE.md:212-218`.

## 1. Julgamento dos cinco bloqueios

| Bloqueio | Classificação | Destino |
|---|---|---|
| B5 | Persistência do mesmo defeito da c2 | Bloqueia |
| B6 | Regressão nova da cura de B1 | Bloqueia |
| B7 | Regressão nova das classes B1 e B2 | Bloqueia |
| B8 | Deficiência nova do selo da cura de B1 | Bloqueia |
| B9 | Deficiência da cura de B4, da c2 | Bloqueia |

A classificação decorre da comparação dos laudos com as transições e testemunhas da candidata. `bin/disjuntor.py:2932-2941`, `bin/tests/test_disjuntor.sh:740-778`, `bin/tests/test_hook_stop_vivo.sh:47-70`, `.claude/skills/paradas-e-avais/SKILL.md:14-15`, `CLAUDE.md:163-168`.

**B5 — Regra vigente.** A skill ainda determina que a escada arma exclusivamente pela palavra. A contradição documental está provada e integra a lei operacional. Uma sessão pode seguir orientação incompatível com o comportamento do hook. Ocorrência efetiva dessa consequência [nao verificado]. `.claude/skills/paradas-e-avais/SKILL.md:14-15`, `CLAUDE.md:312-315`, `app/docs/PROMPTS.md:3895`.

**B6 — Concorrência.** O Agent pode observar 97%, esperar pela trava enquanto o Stop dispara a 98% e posteriormente apagar esse novo disparo. As duas portas existem, e o escritor admite ambas as medidas. O próximo Stop pode pedir outro handoff, perdendo a identidade do disparo e invalidando uma entrega já feita. A mesma inversão pode ocorrer entre dois Stops. Perda de conteúdo do HANDOFF ou ocorrência em sessão real [nao verificado]. `bin/disjuntor.py:384-401`, `:2932-2941`, `:2963-2983`, `bin/statusline_cota.py:45-54`.

**B7 — Persistência e aviso.** A falha de gravação conserva o estado anterior, enquanto `_b4_desarma` descarta a confirmação disponível em `_com_estado`. A sessão pode admitir outro Agent e, quando a cota voltar a 98%, liberar pelo handoff antigo. A técnica de reprodução por diretório sem permissão de escrita já existe no selo. Há ainda perda do AVISO quando a aquisição da trava ou a leitura do estado levanta exceção antes dele. A autorização fica desatualizada e o diagnóstico se perde. Ocorrência efetiva [nao verificado]. `bin/disjuntor.py:389-419`, `:2932-2947`, `:2978`, `:4507`, `bin/tests/test_disjuntor.sh:1175-1192`.

**B8 — Selo insuficiente.** O mutante que desarma somente quando `medida is not None` atravessa as testemunhas descritas porque os casos de ilegibilidade começam com `b4_para` já removido. A expiração natural constitui caminho real para a ilegibilidade. Consequência do mutante, conservar autorização anterior e aceitar handoff vencido. A segunda lacuna permite trocar a remoção seletiva por `est.clear()`, com potencial perda das demais chaves do estado. Sobrevivência dos mutantes por execução [nao verificado]. `bin/disjuntor.py:2827`, `:2932-2941`, `:2978`, `bin/tests/test_disjuntor.sh:707-728`, `:740-778`.

**B9 — Certificação falsa.** O caminho do hook é conferido antes de mudar para a cópia temporária. Depois, stdout vazio é aceito mesmo quando a execução falha. Também falta comparar a raiz viva na segunda modalidade do selo. A consequência é certificação sem execução comprovada ou consumo indevido do disparo real pelo selo. Ocorrência efetiva [nao verificado]. `bin/tests/test_hook_stop_vivo.sh:26`, `:47-75`, `bin/tests/test_disjuntor.sh:823-843`, `bin/disjuntor.py:2974-2983`.

Nenhum dos cinco exige ampliar o aval. B6 e B7 envolvem observações efetivamente realizadas pelas portas existentes. A queda completamente invisível continua como saldo, conforme o PRINCÍPIO 7b. `CLAUDE.md:163-168`, `bin/disjuntor.py:2937`, `:2963`, `bin/statusline_cota.py:54`.

## 2. Desenhos possíveis

### (a) Manter o desarme persistido

Sítios envolvidos:

- `bin/disjuntor.py:367-421` — confirmar persistência e ordenar as transições.
- `bin/disjuntor.py:2913-2951` — decisão e aviso do Agent.
- `bin/disjuntor.py:2961-2983` — disparo, desarme e liberação pelo Stop.

A leitura que fundamenta a transição precisa ocorrer sob a mesma trava nas duas portas. Comparar apenas `b4_para.desde` com o `agora` da chamada é insuficiente, pois esse relógio antecede a leitura da cota. Essa ordenação cura B6, mantendo a medida única para decisão e aviso. `bin/disjuntor.py:384-401`, `:4473`, `bin/hook_stop_fila1.py:1698-1700`.

Cumpre a matriz em condições normais. B7 permanece se a gravação falhar definitivamente. Conferir `gravou` permite reconhecer o erro, porém a autorização antiga continua no disco. Impedir o Agent abaixo de 98% por esse motivo ampliaria a restrição autorizada. `bin/disjuntor.py:415-419`, `:2940-2941`, `app/docs/BACKLOG.md:3367`.

### (b) Stop como único responsável pelo disparo, usando `resets_at`

Retirar a transição de estado do Agent. O Stop conservaria no `b4_para` a identidade da janela semanal que originou o disparo, além de `desde`, e removeria o marcador ao observar a escada desarmada. `bin/disjuntor.py:2820-2838`, `:2930-2941`, `:2961-2983`.

**Esse desenho cumpre as sete linhas literais da matriz de x_4**, inclusive a sequência em que Agent e Stop observam 3%. Elimina a dependência do Agent da trava e da gravação do estado B4. Ainda precisa serializar Stops concorrentes. `bin/tests/test_disjuntor.sh:688-737`, `bin/disjuntor.py:2963-2983`.

Entretanto, **a troca de login não garante mudança de `resets_at`**. O escritor copia o valor recebido no payload. `session_id` e `hora` são dados de forense pelo contrato vigente. O leitor verifica apenas a validade temporal do reset. O valor efetivamente enviado pelo harness após troca de login [nao verificado]. `bin/statusline_cota.py:11-13`, `:45-54`, `bin/disjuntor.py:2820-2838`.

Contraexemplo alcançável pelo escritor:

1. 98%, reset R, disparo atendido.
2. 97%, mesmo reset R, Agent passa.
3. 98%, mesmo reset R, Stop encontra a autorização antiga.

Essa alternativa reproduz B1 da c2. A matriz literal é insuficiente para certificar o rearme completo. `bin/statusline_cota.py:45-54`, `bin/disjuntor.py:2974-2978`, `bin/tests/test_disjuntor.sh:740-753`.

### (c) Usar outra evidência existente

| Evidência | Limitação |
|---|---|
| `hora` ou mtime da cota | Muda inclusive em atualizações sucessivas de 98%. Pode exigir outro handoff durante a mesma escada. `bin/statusline_cota.py:51-54` |
| AVISO do Agent | Abaixo de 75% inexiste aviso numérico. A própria gravação da trilha pode falhar. `bin/disjuntor.py:222-233`, `:2944-2951` |
| Transcript | O leitor existente de Agents cobre lançamentos assíncronos sem entrega e admite cauda incompleta. O Stop também pode chegar sem transcript. `bin/disjuntor.py:499-532`, `bin/hook_stop_fila1.py:1845-1848` |
| Consumir `b4_para` após a liberação | Resolve o reaproveitamento de uma autorização já consumida, mas pode repetir o primeiro `siga` em Stops concorrentes ou perder a continuidade de uma escada ainda armada. `bin/disjuntor.py:2974-2983` |

**Conclusão técnica.** Existe desenho sem gravação de estado pelo Agent que satisfaz a matriz literal. A prova do rearme completo, incluindo a queda observada exclusivamente pelo Agent, continua faltando nesse desenho. Dois históricos podem terminar com exatamente a mesma medida atual, reset, `b4_para` e handoff, embora somente um tenha admitido trabalho intermediário. `bin/statusline_cota.py:45-54`, `bin/disjuntor.py:2971-2983`.

O redesenho deve começar por essa distinção, com o Stop como candidato a dono exclusivo do disparo. Sua aceitação depende de passar também o RED de B1 da c2. A solução definitiva sem essa dependência de persistência ainda está [nao verificado].

## 3. MENOS-E-MAIS e ENTRADA-DE-OBRA

**MENOS-E-MAIS:** aplica-se expressamente ao LAÇO. Três bloqueios nasceram da tentativa de persistir o desarme nas duas portas. Há motivo técnico para reconsiderar essa responsabilidade antes de acrescentar novas transições. `CLAUDE.md:175-180`, `bin/disjuntor.py:2930-2941`.

**ENTRADA-DE-OBRA:**

- **Já faz?** A escada pela palavra já existia. O acionamento pela cota é a entrega nova autorizada. `app/docs/BACKLOG.md:3367`.
- **Quanto afeta?** Sessões afetadas, frequência das intercalações e duração das falhas [nao verificado]. O limite em colaboradores e minutos por competência dos cortes posteriores não fornece medida de impacto deste instrumento. `app/docs/CORTES.md:717`, `:724`.
- **Cabe na origem?** Sim. O predicado, o leitor e as portas B4 já existem. `bin/disjuntor.py:2820-2838`, `:2913-2983`.

A obra tem corte expresso e permanece dentro do seu dono original. `app/docs/BACKLOG.md:3367`, `app/docs/LEIS.md:59`, `:62`, `:146`.

## 4. B9 — menor cura do selo

Em `_dec`, exigir sucesso da execução e uma decisão recém-gravada na **trilha da raiz temporária existente**. Para o cenário neutro preparado pelo selo, cobrar silêncio acompanhado de `ALLOW fila 1 vazia`. O RC sozinho deixaria passar um hook que simplesmente executasse `exit 0`. `bin/tests/test_hook_stop_vivo.sh:43-44`, `:59-70`, `bin/hook_stop_fila1.py:144-154`, `:1921-1922`.

Na fase de base ausente, tirar nova fotografia dos logs após o controle que deliberadamente modifica a raiz de prova e comparar após o selo, mantendo também a cobrança da ausência da base. `bin/tests/test_disjuntor.sh:839-843`.

## 5. B5 — colisão com LIMPEZA

**Espera o pouso da LIMPEZA.** Ela está na primeira posição da raia INSTRUMENTO, e a lei veda construção concorrente de obras sobre o mesmo arquivo. `app/docs/BACKLOG.md:9`, `:2967`, `app/docs/CORTES.md:768`, `.claude/skills/raias-e-pouso/SKILL.md:36-38`.

Após esse pouso, corrigir a skill sobre a base atualizada e regenerar `claude_md_linhas.ref` no mesmo commit. B5 continua bloqueando o pouso da ESCADA. `bin/tests/test_claude_md_regras_preservadas.sh:118-138`, `CLAUDE.md:312-315`.

O pré-requisito PETREA-CODEX também continua registrado. Seu pouso na main [nao verificado]. `app/docs/BACKLOG.md:2966`, `:3367`.

## DECISÃO

**REDESENHAR**

## Brief do próximo construtor — DECISÕES

- **D1 — Provar a identidade do disparo.** Avaliar primeiro a responsabilidade exclusiva do Stop. Exigir equivalência com o rearme observado pelas duas portas antes de aceitar a retirada da persistência do Agent. **RED:** 98 → liberação → 97 vista somente pelo Agent → 98, com reset absoluto fixo, exige handoff novo. **Mutante:** considerar suficiente a igualdade de `resets_at`. `bin/disjuntor.py:2930-2983`, `bin/tests/test_disjuntor.sh:617-619`, `:740-753`.
- **D2 — Eliminar inversão temporal.** **RED:** atrasar uma observação desarmada enquanto outro Stop registra disparo posterior; o disparo posterior sobrevive. **Mutante:** apagar indiscriminadamente `b4_para` sob a trava. `bin/disjuntor.py:399-401`, `:2932`, `:2963-2983`.
- **D3 — Preservar decisão e diagnóstico quando falha o estado.** **RED:** estado com autorização anterior, falha real de persistência ou aquisição da trava, Agent desarmado com AVISO e retorno posterior a 98% sem reaproveitar autorização velha. **Mutante:** descartar confirmação da gravação ou executar operação falível antes do AVISO. `bin/disjuntor.py:389-419`, `:2940-2947`, `bin/tests/test_disjuntor.sh:1175-1192`.
- **D4 — Selar ilegibilidade e preservação de estado.** **RED:** disparo atendido, cota torna-se ilegível, Agent passa com AVISO, cota volta a 98% e exige novo handoff. Cobrar preservação de chaves alheias com `b4_para` presente. **Mutantes:** desarmar somente com medida legível; `est.clear()`. `bin/tests/test_disjuntor.sh:707-728`, `:740-778`.
- **D5 — Certificar execução e isolamento do Stop.** **RED:** ambas as modalidades devem produzir decisão na trilha temporária e preservar os logs da raiz julgada. **Mutantes:** caminho copiado inexistente, `exit 0` sem decisão, `HOOK_STOP_RAIZ="$R"` somente na fase de base ausente. `bin/tests/test_hook_stop_vivo.sh:47-75`, `bin/tests/test_disjuntor.sh:823-843`.
- **D6 — Atualizar a lei vigente após LIMPEZA.** **RED:** selo de preservação das regras acusa alteração legítima antes de atualizar a referência. **Mutante:** restaurar o texto de escada exclusivamente pela palavra após regenerar a referência correta. Conferência semântica contra o aval. `.claude/skills/paradas-e-avais/SKILL.md:14-15`, `bin/tests/test_claude_md_regras_preservadas.sh:116-138`.
- **D7 — Preservar a entrega original.** Matriz integral, limiar inclusivo, palavra prioritária, passagem do Codex e guarda DIFF/apply. **RED e mutantes:** conservar as cobranças existentes contra igualdade, limiar estrito, freio gradual religado e ilegibilidade que arma. Retirar auxiliares órfãos que resultarem do redesenho. Selo integral verde, opus final e APROVA-DIFF. `bin/tests/test_disjuntor.sh:2389-2408`, `app/docs/LEIS.md:139`, `CLAUDE.md:172-174`, `:301`.

Execução dos REDs, mutantes e selos [nao verificado]. A escolha do desenho e do encaixe é decisão técnica coberta pela lei existente. `.claude/skills/paradas-e-avais/SKILL.md:40-46`, `CLAUDE.md:219-227`.

perguntas de lei: 0

## 18/12 21:53 · sessao 11da010255ff · - · - · origem=Ronald (tmux)

- **Escopo:** o aval de 10/12 continua autorizando a migração no motor dentro das quatro invariantes. O corte de 18/12 restringe o desenho a uma decisão no juiz declarado e uma leitura no motor. Não existe revogação literal por número de linha. Os sítios financeiros da seção 5 de x₁ perdem autorização para decidir autonomamente, mas seguem autorizados para retirar derivações próprias e transportar a resposta. (`app/docs/PROMPTS.md:3700,4013`; `app/docs/CORTES.md:767`; `CLAUDE.md:189-192`)

- **Base noturna:** o histórico emprega base como árvore de comparação, em oposição às candidatas ainda em construção, e também como base da HE. A frase do aval não identifica um commit ou fórmula quantitativa. (`app/docs/RELATO.md:325,2913`; `app/docs/BACKLOG.md:2903`; `app/docs/PROMPTS.md:3718`). O código presente desconta noturno exclusivamente pela geometria dos intervalos (`app/ponto/motor_calculo_v2.py:1089-1107,2167-2178`). O histórico rejeitou pagar pausa inteiramente noturna e produzir N420 com T375 (`app/docs/RELATO.md:2934,2913`). Logo, jornada inteiramente noturna com desconto escalar determinável de 60 exige N360 em 22–05, enquanto jornada parcialmente noturna conserva a lacuna quantitativa.

- **Cauda:** o precedente RAMO2 determina o resultado para pausa localizada na cauda, mas não determina distribuição de duração sem localização. (`app/docs/PROMPTS.md:3071`; `app/docs/LEIS.md:79-82,117`).

- **Crédito aberto:** L-115 resolve saída posicional após pausa fechada, L-095 resolve lavratura única e L-131 resolve atribuição depois de vão reconhecido. Nenhuma responde à composição financeira com períodos previamente pagos em jornada aberta. (`app/docs/LEIS.md:115,154,158`; `app/ponto/motor_calculo_v2.py:2795-2857`).

- **Déficit fundido:** zero ocorrência em x₄ permite registrar sem obra ou sonda nova pelo MENOS-E-MAIS. (`CLAUDE.md:175-180,233-239`; `app/docs/LEIS.md:154`).

- **Brief:** `padrao=juiz unico` existe em `app/docs/GLOSSARIO.md:12` e `app/docs/PLANO-PADROES.md:58`. O caso col1023 06/11 e 12/11 deve conservar main porque é L-084, conforme corte posterior (`app/docs/PROMPTS.md:3996`; `app/docs/RELATO.md:10218`). As sete provas do laço c71 são obrigatórias (`app/docs/CORTES.md:767`), mas o registro disponível enumera sete sítios sem descrição integral das fixtures (`app/docs/RELATO.md:10340`). Valores exatos da main e detalhes desses casos [nao verificado].

## 18/12 21:52 · sessao 7a76e6661017 · - · - · origem=Ronald (tmux)

**O desenho sem gravação de estado pelo Agent cumpre a matriz literal de x_4, mas deixa escapar o B1 de c2.** A diferença precisa ser decidida explicitamente pelo laço. `bin/disjuntor.py:2932-2941,2961-2983`.

- **Manter desarme persistido.** Serializar leitura e transição B4 sob a mesma trava nas duas portas, preservar a medida usada no AVISO e observar `gravou`. Elimina inversão B6. A falha de persistência B7 continua exigindo uma decisão, pois liberar o Agent preserva o marcador antigo, enquanto negá-lo abaixo de 98% amplia o aval. Sítios `bin/disjuntor.py:367-423,2913-2951,2961-2983`.
- **Stop como único responsável por `b4_para`, identificado pelo reset.** Remover `_b4_desarma` do Agent, guardar o reset no disparo do Stop e limpar quando o Stop observar escada desarmada. Cumpre as sete linhas literais de x_4, incluindo Agent seguido de Stop a 3%. Falha em 98→97→98 com reset idêntico e queda observada exclusivamente pelo Agent. A palavra continua prioritária e independe do reset. Serializar as observações no Stop resolve a corrida entre Stops, permanecendo a atualização independente da status line. Sítios `bin/disjuntor.py:2917-2941,2961-2983`.
- **Prova pela hora da medida ou evidências existentes.** `hora` muda inclusive em sucessivas medidas de 98%, portanto rearmaria indevidamente e quebraria o único `siga`. A trilha do Agent não registra baixas inferiores a 75%, tem resolução de segundos e engole falhas. O transcript de agentes em voo cobre apenas os lançamentos async sem entrega e pode estar truncado. Esses dados não provam universalmente o fim do disparo anterior. `bin/statusline_cota.py:45-54`, `bin/disjuntor.py:222-233,499-530,2944-2951,2974-2983`.

**Login não garante mudança de `resets_at`.** O escritor copia o reset recebido do harness, independentemente de `session_id`. O contrato registra hora e sessão apenas para forense, e o leitor valida pelo reset futuro. Medidas sucessivas com percentuais distintos e reset idêntico são aceitas pelo produtor. Qual valor o harness realmente envia em troca de login [nao verificado]. `bin/statusline_cota.py:4-13,45-54`, `bin/disjuntor.py:2820-2838`.

RED necessário para qualquer desenho que invoque a janela semanal, usando reset absoluto fixo na sequência 98→97→98. O auxiliar atual calcula `date + segundos` a cada chamada, podendo mascarar um mutante que rearmaria somente quando o reset mudasse. `bin/tests/test_disjuntor.sh:617-619,740-760`.

Minha recomendação é **REDESENHAR**, mantendo a responsabilidade de disparo no Stop e explicitando o limite da observação persistida pelo Agent. A escolha entre abandonar o rearme observado exclusivamente pelo Agent e manter sua garantia em falha de gravação não pode ser ocultada pela matriz literal. `CLAUDE.md:163-168,175-179,213-220`.

## 18/12 21:51 · sessao 7d45e6ab4d3d · - · - · origem=Ronald (tmux)

- **B8** introduz lacuna de selo na cura de B1 da c2. Os testes de ilegibilidade executam após a remoção de `b4_para`, e o teste de rearme só exercita cota legível baixa. `bin/tests/test_disjuntor.sh:707–729`, `:746–755`. O mutante que pula o desarme quando `medida is None` conserva a autorização antiga. A expiração natural constitui produtor real da ilegibilidade. `bin/disjuntor.py:2827`, `:2937–2941`, `:2978`. Exigir RED pelas duas portas, com disparo anterior atendido, queda ilegível, retorno a 98% e novo handoff. A preservação dos demais campos precisa ser cobrada com `b4_para` presente, matando `est.clear()`. `bin/tests/test_disjuntor.sh:768–778`. Sobrevivência integral dos mutantes [nao verificado].

- **B9** continua a classe de isolamento de B4 da c2, acrescida de falso verde na modalidade de cópia. O caminho inicial é checado antes de `HOOK` mudar, e a execução sem stdout é aceita independentemente do RC. `bin/tests/test_hook_stop_vivo.sh:26`, `:47–49`, `:59–75`. A menor prova robusta exige RC zero e decisão correspondente recém-gravada na trilha temporária existente. Para o cenário neutro atual, cobrar silêncio e `ALLOW fila 1 vazia`. `bin/tests/test_hook_stop_vivo.sh:43–44`, `bin/hook_stop_fila1.py:40–56`, `:144–154`, `:1178–1183`, `:1921–1922`. RC sozinho permite mutante `exit 0`. Na segunda fase do isolamento, tirar nova fotografia de logs após o controle que os altera e comparar depois do selo, mantendo a base ausente. `bin/tests/test_disjuntor.sh:839–843`. Mutantes incluem caminho copiado inexistente, execução vazia com sucesso e redirecionamento explícito para `$R` somente com base ausente.

- **B7** dispõe de reprodução por falha real de escrita já empregada no selo, com diretório sem permissão de gravação. `bin/tests/test_disjuntor.sh:586–590`, `:1172–1192`. Sem modificar B3, reutilizar a técnica para a anterior autorização B4 conservada após falha do desarme. `bin/disjuntor.py:404–419`, `:2932`, `:2978`. A trava também pode ser disputada por chamadas reais, incluindo Stop que executa B3. `bin/hook_stop_fila1.py:1704`, `bin/disjuntor.py:1892–1897`, `:2050`. Frequência real [nao verificado].

- **B6** também admite inversão por Stop desarmado atrasado. `bin/disjuntor.py:2963–2967`. Comparar `desde` ao `agora` da chamada sozinho deixa inversão possível, pois o timestamp antecede a observação. `bin/disjuntor.py:4473`, `bin/hook_stop_fila1.py:1698–1700`.

A inspeção foi estática. Execução dos REDs e mutantes [nao verificado].

## 18/12 21:51 · sessao 26f28a7e312c · - · - · origem=Ronald (tmux)

**REDESENHAR**, preservando o corte e o PRONTO de ESCADA-PELA-COTA. O laço dispara por 5 → 5 bloqueios no mesmo arquivo. A próxima construção depende da decisão conferida e registrada pelo Code. `CLAUDE.md:212-218`

- **MENOS-E-MAIS:** exige revisão do desenho antes da próxima construção. A cura deve permanecer na origem B4, com o menor mecanismo capaz de atender ao contrato inteiro. `CLAUDE.md:175-180`, `CLAUDE.md:11-13`.
- **ENTRADA-DE-OBRA:** a base somente armava pela palavra, conforme x_5. A obra é instrumento expressamente autorizado, com porta e escritor existentes. Impacto em sessões reais [nao verificado]. A medida em colaboradores e minutos por competência dos cortes posteriores pertence ao contexto de folha, e sua ausência não demonstra impacto zero. `app/docs/BACKLOG.md:3367`, `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`, `app/docs/CORTES.md:724`.
- **B5 deve esperar o encaixe após LIMPEZA**, mantendo-se como bloqueio do pouso da ESCADA. A lei impede raias concorrentes sobre arquivo comum, e LIMPEZA ocupa a primeira posição da raia de instrumentos. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:2967`, `app/docs/CORTES.md:768`, `.claude/skills/raias-e-pouso/SKILL.md:36-38`. A referência deve ser regenerada sobre a base atualizada no mesmo commit da alteração da skill. `bin/tests/test_claude_md_regras_preservadas.sh:118-138`, `CLAUDE.md:312-315`.
- **Rito de pouso:** selo verde, opus final e APROVA-DIFF, com pouso próprio de instrumento. `CLAUDE.md:172-174`, `CLAUDE.md:293-307`, `app/docs/LEIS.md:133`. Pouso do pré-requisito PETREA na main [nao verificado].
- **Perguntas de lei: 0.** O encaixe e a cura são decisões técnicas cobertas pela lei existente. `CLAUDE.md:194-225`, `.claude/skills/paradas-e-avais/SKILL.md:47-53`, `app/docs/LEIS.md:140`.

## 18/12 21:49 · sessao 7924ff6ad460 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: construir o núcleo determinável da fatia 2 após ! do Ronald no motor | onde: app/ponto/motor_calculo_v2.py:3068

## 1. Soma sem dupla contagem

A segunda medida completa a primeira para as fatias 2 e 3. Os 28 pares competência–colaborador de `CASOS` da sonda são exatamente os 28 pares publicados como `FALHA_CONTROLE` em x₁. A seleção é por competência e ID conjuntamente. São 22 colaboradores em outubro e seis em novembro. Dezembro já estava completo. (`x_4_sonda.py:10`; `x_1_medida_frota.txt:4-31`) [nao verificado]

| Competência | Colabs lidos x₁ + x₂ | Dias-colab lidos x₁ + x₂ | Controle zero |
|---|---:|---:|---:|
| 10 | 675 + 22 = 697 | 20.250 + 660 = 20.910 | 20.910 |
| 11 | 647 + 6 = 653 | 20.057 + 186 = 20.243 | 20.243 |
| 12 | 602 + 0 = 602 | 18.060 + 0 = 18.060 | 18.060 |
| **Total** | **1.952** | **59.213** | **59.213** |

Fonte — `x_1_medida_frota.txt:32-47`; `x_2_medida_846.txt:364-366,432-434,485-492`.

A partição por chave está comprovada. A identidade do conteúdo da base entre os dois momentos de medição está [nao verificado].

### Efeito consolidado da fatia 2

| Competência | Colabs com delta | Dias-colab com delta | Colabs com delta mensal | Colabs com delta no exportador |
|---|---:|---:|---:|---:|
| 10 | 438 + 21 = **459** | 3.637 + 161 = **3.798** | 448 | 445 |
| 11 | 473 + 6 = **479** | 4.002 + 48 = **4.050** | 464 | 460 |
| 12 | **465** | **3.284** | 452 | 449 |
| **Total** | **1.403** | **11.132** | **1.364** | **1.354** |

Fonte — `x_1_medida_frota.txt:34,39,44`; `x_2_medida_846.txt:366,434,487`.

O total de colaboradores representa pares colaborador–competência. O número de pessoas únicas nas três competências está [nao verificado].

Nas duas medidas, o delta de grade, competências exportadas e guardadas foi zero. A fatia 3 também apresentou zero delta nos 59.213 dias-colab. (`x_1_medida_frota.txt:32-47`; `x_2_medida_846.txt:366,423,434,476,487,489`)

### Minutos líquidos por rubrica diária — x₁ + x₂

Valores aproximados. As somas por classe de x₁ foram publicadas com uma casa decimal. [nao verificado]

| Rubrica | Comp. 10 | Comp. 11 | Comp. 12 |
|---|---:|---:|---:|
| horas_intra_indenizada | −79.260,3 | −83.983,8 | −67.363,1 |
| horas_trabalhadas | −85.823,1 | −92.525,3 | −74.264,6 |
| horas_noturnas | −6.371,4 | −6.008,6 | −5.262,9 |
| horas_atraso | +1.332,7 | +1.876,1 | +1.496,1 |
| horas_saida_antecipada | +1.081,8 | +1.183,3 | +710,4 |
| horas_extras_100 | −195,2 | −231,3 | −41,0 |
| horas_extras_100_feriado | −181,0 | −227,4 | −21,6 |
| horas_extras_100_noturna | −60,0 | 0 | 0 |
| horas_extras_50 | −8,8 | −5,6 | −0,6 |
| horas_extras_50_noturna | 0 | 0 | −0,1 |

Fonte — soma das classes de `x_1_medida_frota.txt:50-111` com `RUBRICAS_DIA TOTAL` de `x_2_medida_846.txt:421,474`.

As HE de feriado e noturnas incluem classificações da HE. Somá-las entre si como se fossem rubricas independentes duplicaria minutos. (`app/folha/export.py:419-475`)

**Limites da soma**

- Minutos mensais, eventos do exportador, ajustes sem dia, medidas auxiliares do motor e volumes absolutos estão disponíveis em x₂. Seus correspondentes integrais de x₁ estão [nao verificado]. (`x_2_medida_846.txt:384-421,450-474`)
- Para a fatia 4, x₁ já informa cobertura integral do censo. Somar posteriormente o censo de x₂ ao de x₁ duplicaria a exposição dos casos selecionados. O agregado da frota da fatia 4 está [nao verificado]. (`x_1_medida_frota.txt:47`; `x_4_sonda.py:10`)

Os 11.132 dias medem o efeito da troca experimental. A quantidade de dias que receberiam uma cura integralmente correta ainda está [nao verificado].

## 2. Tamanho das lacunas

### Contagem efetivamente publicada [nao verificado]

Cada célula contém **dias / colaboradores**.

| Lacuna | Comp. 10, x₂ | Comp. 11, x₂ | Comp. 12, x₂ | Frota completa |
|---|---:|---:|---:|---|
| a. Crédito admitido em jornada aberta | 3 / 2 | 4 / 2 | 0 / 0 | [nao verificado] |
| b. Duração sem distribuição na base HE | 0 / 0 | 0 / 0 | 0 / 0 | [nao verificado] |
| c. Destino do déficit da pausa interna fundida | 0 / 0 | 0 / 0 | 0 / 0 | [nao verificado] |

Fonte — `x_2_medida_846.txt:380-383,425-431,446-449,478-484,490-491`.

Os zeros de b e c representam ausência dessas pendências na publicação de x₂. Em dezembro, a segunda sonda sequer tem colaboradores selecionados. A publicação fornecida de x₁ não contém o censo correspondente de pendências. (`x_2_medida_846.txt:380-383,446-449,485-492`; `x_1_medida_frota.txt:32-47`)

### a. Crédito da fatia 4 em jornada aberta

| Competência | Dias abertos avaliados | Crédito admitido | Trabalhado creditado | Déficit calculado no par |
|---|---:|---:|---:|---:|
| 10 | 14 / 7 | 3 / 2 | 689,7443 min | 0 min |
| 11 | 7 / 3 | 4 / 2 | 1.406,8206 min | 180 min |
| 12 | 0 / 0 | 0 / 0 | 0 min | 0 min |

Fonte — `x_2_medida_846.txt:426-431,479-484,491`.

**Lei escrita parcial.** L-031 determina o déficit, L-032 determina a dedução da pausa e L-131 determina a atribuição do déficit depois do último vão reconhecido. A composição com pagamentos anteriores em jornada aberta continua sem resposta localizada. (`app/docs/LEIS.md:79-82,154`)

A main calcula o período candidato e transporta trabalhado, minutos fora da janela e base HE para o período aberto. O déficit indenizável calculado naquele candidato não é transportado pelo mesmo ramo. (`app/ponto/motor_calculo_v2.py:2836-2857`)

Os 180 minutos da competência 11 representam exposição calculada no candidato. Seu efeito financeiro independente está [nao verificado].

**MENOS-E-MAIS.** Os sete dias de quatro pessoas de x₂ caberiam numericamente em lista ao DP, e suas exposições estão publicadas como não exportadas e não guardadas. Falta o censo de crédito admitido, conflito com par pago e proteção financeira da frota de x₁ para aplicar definitivamente o critério. (`x_2_medida_846.txt:92-93,165-166,336,344-348,426-431,479-484`; `CLAUDE.md:175-180,233-239`) [nao verificado]

### b. Duração sem horário com cauda HE

**Lei escrita parcial.** A dedução da duração cadastrada está estabelecida. A classificação da cauda também. A divisão do desconto entre a base HE e a cauda permanece sem regra quantitativa localizada. (`app/docs/LEIS.md:82,117`; `app/docs/CORTES.md:708`)

Falta publicar, para toda a frota, `DURACAO_SEM_DISTRIBUICAO_BASE_HE`, com dias distintos, IDs distintos, duração descontável, duração da cauda e situação exportada/guardada. (`x_2_medida_846.txt:380-383,446-449`; `app/ponto/motor_calculo_v2.py:1950-1975`)

**Há uma distribuição igualmente necessária no noturno.** A classe `DURACAO_PARCIALMENTE_NOTURNA + PAUSA_NOMINAL` produziu os seguintes efeitos em x₁.

| Competência | Dias com delta | Colabs da classe |
|---|---:|---:|
| 10 | 511 | 61 |
| 11 | 569 | 70 |
| 12 | 427 | 74 |

Fonte — `x_1_medida_frota.txt:54,74,96`.

Esses números identificam dias com delta da classe. O número exato de dias que precisam de distribuição noturna permanece [nao verificado].

O histórico registra a pergunta sobre o desconto noturno por duração como respondida. A resposta disponível diz que o noturno segue a base. O critério quantitativo de distribuição continua [nao verificado]. (`app/docs/RELATO.md:10395`; `app/docs/PROMPTS.md:3718`)

**MENOS-E-MAIS.** Para a cauda HE falta o censo integral. Para o noturno parcialmente atingido, a classe medida tem dimensão superior ao limiar de dez colaboradores em cada competência. (`CLAUDE.md:233-239`; `x_1_medida_frota.txt:54,74,96`)

### c. Último gozo dentro de período fundido

**Lei escrita parcial.** L-131 decide completamente os vãos entre períodos distintos. Para o exemplo de 480 minutos trabalhados e dois vãos de 15 minutos, com devido de 60, a indenização correta é 0/0/30. A atribuição dentro de um único período fundido permanece em aberto. (`app/docs/LEIS.md:154`; `x_1_medida_frota.txt:2`)

Falta o censo integral de `DESTINO_DEFICIT_PAUSA_INTERNA`, distinguindo gozo interno, déficit positivo e período destinatário. O zero delta da fatia 3 não mede essa pendência. (`app/ponto/motor_calculo_v2.py:3198-3209,3257-3297`; `x_2_medida_846.txt:422-424,475-477`)

Os quatro dias de `SEM_DESTINATARIO_UNICO_DA_PAUSA` em outubro pertencem à guarda da fatia 2, que exige um par destinatário único. São uma contagem diferente. (`x_2_medida_846.txt:383`; x₄, função `validar_par_unico`)

**MENOS-E-MAIS.** A aplicação definitiva depende da contagem ausente de x₁. (`CLAUDE.md:175-180,233-239`)

### Perguntas de lei restantes ao Ronald

As três perguntas abaixo ficam condicionadas à recuperação do censo integral e à aplicação do MENOS-E-MAIS. Seus casos ficam fora da construção imediata.

1. **Quando parte de uma jornada aberta já foi paga, como acertar o intervalo?** Sete dias e quatro pessoas conhecidos.

   - A. Conservar o crédito atual e entregar os conflitos ao DP. Custo conhecido de sete dias para conferir.
   - B. Recompor o dia inteiro, acertando uma única vez a pausa e o suprimido. Exige alterar a composição do crédito aberto. Há 180 minutos de déficit candidato a conferir.

   Dimensão restante e custo financeiro [nao verificado]. (`x_2_medida_846.txt:426-431,479-484`; `app/ponto/motor_calculo_v2.py:2836-2857`)

2. **Quando a pausa tem somente duração, de qual trecho devem sair os minutos?**

   - A. Descontar primeiro da base HE e, quando houver parte diurna suficiente, primeiro do diurno.
   - B. Ratear o desconto pela duração dos trechos efetivamente trabalhados, inclusive cauda e noturno.

   No exemplo bruto 780, base 720 e pausa 60, a opção A produz base líquida 660 e cauda 60. O rateio produz base líquida aproximada de 664,62 e cauda de 55,38. O trabalhado total é 720 em ambas. O custo é escolher uma regra nova para distribuição, com reflexo em HE e adicional noturno. Foram publicados 1.507 dias alterados da classe parcialmente noturna. O número de dias com cauda nessa situação e o custo em dinheiro estão [nao verificado]. (`app/docs/LEIS.md:82,85-86,117`; `x_1_medida_frota.txt:54,74,96`)

3. **Quando o último intervalo fica dentro de um único período fundido, onde registrar o suprimido?**

   - A. Registrar todo o déficit uma vez naquele período.
   - B. Exigir a resolução administrativa da geometria antes de atribuir o déficit.

   A opção A exige completar a atribuição da L-131. A opção B exige trabalho do DP para cada ocorrência. x₂ publicou zero ocorrências. Quantidade na frota e custo financeiro [nao verificado]. (`app/docs/LEIS.md:154`; `x_2_medida_846.txt:422-424,475-477`)

## 3. LAMPADA_ACESA_SEM_INSTANTE

| Competência | Dias | Colabs |
|---|---:|---:|
| 10 | 39 | 22 |
| 11 | 9 | 6 |
| 12 | 0 | 0 |

Fonte — `x_2_medida_846.txt:382,449`.

**Sim, existe um produtor que acende a lâmpada sem batida.** A dispensa por ausência integral ou justificativa aprovada grava `acesa=True`, `luz=None` e o motivo `dispensada`. Uma ausência parcial pode dispensar especificamente o marco alcançado por sua cobertura. (`app/ponto/services/cartorio.py:852-883`; `app/escala/utils.py:1352-1378`)

Também é possível faltar um instante legível. A identificação do motivo particular dos 48 dias está [nao verificado]. (`app/ponto/marcos.py:20-29`; `app/ponto/juiz_batida.py:89-122`)

### Resposta pela regra

A dispensa satisfaz a obrigação de marcar. O gozo apurável exige seu próprio fundamento temporal. A resposta validada torna-se registro de intervalo, enquanto falta de resposta ou recusa mantém a indenização aplicável. (`app/docs/LEIS.md:97,121`; `app/docs/CORTES.md:449`)

### Resposta atual da main

Em `periodos_do_dia`, o ramo de pausa batida exige ambos os instantes. Quando essa condição falha, `elif ii or fi` responde:

- `minutos = cad_min`
- `fonte = cad_fonte`
- Acrescenta pergunta de intervalo sem batida completa quando o nominal é positivo.

A saída ainda pode conter `inicio=None`, `fim=None`, lista de pausas vazia e nominal positivo. (`app/ponto/juiz_batida.py:385-406,430-439`)

O B1 de duas lâmpadas apagadas, a marcação de uma ponta e a lâmpada acesa sem instante podem cair nesse mesmo retorno. (`app/ponto/juiz_batida.py:385-406`)

**Contrato:** transportar a dispensa e distinguir esses estados por pausa. A ausência de instante impede fabricar um gozo. Havendo ato de dispensa, respeitar a autoridade da ausência. Sem evidência suficiente, preservar a pendência e encaminhá-la à origem. (`app/ponto/services/cartorio.py:623-627,873-882`; `app/docs/LEIS.md:124`)

O dinheiro efetivamente apurado nesses 48 dias está [nao verificado].

## 4. Contrato da fatia 2

### 4.1 Origem única

Construir no juiz existente `periodos_do_dia`, com o leitor cadastral `intervalo_cadastrado`. Preservar os papéis, instantes e geometria fornecidos pelas autoridades atuais. (`app/core/juizes.py:1214-1221`; `app/ponto/juiz_batida.py:136-188,225-239`)

O cadastro vem do vínculo vigente e do DNA do dia, utilizando `pausas_do_dia`, com template na ausência de célula. Validar piso, modo e janelas na origem cadastral. (`app/escala/models.py:594-623,1313-1355`)

Proposta de contrato de saída por pausa:

- Origem e valor nominal, modo fixo ou duração, flag indenizável e devido aplicável.
- Evidências reais, dispensa, resposta validada ou recusada e estado de completude.
- Janela cadastral, quando existente, e segmento de gozo reconhecido, quando existente.
- Decisão de dedução, déficit aplicável e atribuição temporal determinável.
- Motivo explícito de pendência quando faltar julgamento.

Manter a assinatura e as chaves existentes de `periodos_do_dia`, inclusive `com_intervalo=False`. O juiz entrega a decisão e seus fundamentos. Os escritores financeiros existentes materializam as rubricas. (`app/ponto/juiz_batida.py:225-234,371-372,430-439`; `app/ponto/tests/test_juiz_batida.py:222-250`)

### 4.2 Tabela de casos pela regra

**Gabarito de construção.** Valores em minutos. T é trabalhado, I é indenizado, N é noturno de relógio e HE é hora extra. Exemplos condicionados a jornada ordinária, sem feriado, sem cauda, com o previsto líquido correspondente e regime noturno 22h–05h sem prorrogação. São casos construídos pela regra, com execução [nao verificado]. (`app/docs/LEIS.md:79-86`; `app/ponto/motor_calculo_v2.py:2018-2055,3148-3166`)

| Classe | Cadastro e batidas | T | I | N | HE |
|---|---|---:|---:|---:|---:|
| PAUSA_NOMINAL, flag False | 07–19, fixa 12–13. E07 S19 | 660 | 0 | 0 | 0 |
| PAUSA_NOMINAL + RECORTE_NOTURNO | 19–07, fixa 01–02. E19 S07 | 660 | 0 | 360 | 0 |
| DURACAO_PARCIALMENTE_NOTURNA + PAUSA_NOMINAL | 19–07, duração 60. E19 S07 | 660 | 0 | 360–420 | 0* |
| MINIMO | 07–19, devido 60. E07 S12 E12:58 S19 | 662 | 2 | 0 | 0 |
| MINIMO + RECORTE_NOTURNO | 19–07, devido 60. E19 S01 E01:58 S07 | 662 | 2 | 362 | 0 |
| DURACAO_PARCIALMENTE_NOTURNA + MINIMO | 14–02, duração 60. E14 S18 E18:58 S02 | 662 | 2 | 240 | 0 |
| DURACAO_PARCIALMENTE_NOTURNA + MINIMO + RECORTE_NOTURNO | 14–02, duração 60. E14 S23 E23:58 S02 | 662 | 2 | 182 | 0 |
| PAUSA_EM_PARTE + PAUSA_NOMINAL | 07–19, fixa 12–13. E12:50 S17 | 240 | 0 | 0 | 0 |
| PAUSA_EM_PARTE + PAUSA_NOMINAL + RECORTE_NOTURNO | 18–06, fixa 22–23. E22:58 S06 | 420 | 0 | 360 | 0 |
| MINIMO + UMA_PONTA, sem validação | 07–19, pausa 12–13. E07 S12 S19, bordas reconhecidas | 720 | 60 | 0 | 0 |
| L084_COM_PAUSA + PAUSA_NOMINAL | 07–19, fixa 12–13. E14 S02 | 720 | 60 | 240 | 0 |
| L084_COM_PAUSA + PAUSA_NOMINAL + RECORTE_NOTURNO | 13–01, fixa 23–00. E17 S05 | 720 | 60 | 420 | 0 |

Fontes — L-031/L-032/L-035/L-036 e L-084 em `app/docs/LEIS.md:79-86,118`; `app/docs/CORTES.md:449,708`; `app/docs/BACKLOG.md:1754`; `app/ponto/motor_calculo_v2.py:1738-1762,1875-1878,1927-1929,3070-3093,3151-3165`.

\* O exemplo estabelece T e I, sem cauda HE. O valor exato do noturno permanece sujeito à distribuição da pausa sem horário. (`app/docs/LEIS.md:82,85-86`)

### Casos complementares obrigatórios

| Caso | Cadastro e batidas | T | I | N | HE |
|---|---|---:|---:|---:|---:|
| Jornada toda noturna, pausa por duração | 22–05, duração 60, False. E22 S05 | 360 | 0 | 360 | 0 |
| Até 4h, duração | 07–19, duração 60. E07 S11 | 240 | 0 | 0 | 0 |
| Até 4h, fixa fora da presença | Fixa 12–13. E07 S11 | 240 | 0 | 0 | 0 |
| Até 4h, fixa parcialmente alcançada | Fixa 12–13. E12:50 S16:50 | 230 | 0 | 0 | 0 |
| Ajuste individual comprovado | 07–19, devido 30. Pausa batida de 20 | 700 | 10 | 0 | 0 |
| SDF válido, B1, pré-assinalado | 07–19, pausa 60. E07 S19 | 660 | 0 | 0 | Regra SDF |
| SDF válido, gozo efetivo | 07–19, pausa batida de 20 | 700 | 0 | 0 | Regra SDF |

Fontes — `app/docs/LEIS.md:79-86,625,632-633`; `app/docs/CORTES.md:708`; `app/docs/BACKLOG.md:1754`; `app/escala/models.py:6-21`.

**Condições que o construtor precisa respeitar**

- **Flag True:** na ausência de gozo, aplicar o suprimido da L-031. Preservar a valoração do núcleo vigente nesse ramo. A troca universal para T660/I0 é incorreta. (`app/docs/LEIS.md:79-80`; `app/docs/PROMPTS.md:3715`; `app/docs/RELATO.md:260,1802`)
- **Flag False:** pré-assinalação B1 elegível, com desconto nominal incidente e I0. A cobrança das marcas segue o núcleo vigente. (`app/docs/LEIS.md:79,82`; `app/docs/BACKLOG.md:2903`)
- **Pausa batida a menor:** indenizar exatamente o devido menos o gozo reconhecido, independentemente da flag. Preservar o piso de reconhecimento do par, inclusive o caso das duas marcas separadas por dois minutos. (`app/docs/LEIS.md:80`; `app/docs/PROMPTS.md:3718`)
- **Ajuste individual:** exigir fundamento válido para o devido de 30 minutos. Cadastro abaixo do piso sem fundamento segue a validação existente e a lista ao DP. (`app/docs/LEIS.md:80,632`; `app/docs/BACKLOG.md:2948`)
- **SDF:** zerar a indenização somente com reconhecimento cadastral próprio. A existência de leitor SDF completo na cópia está [nao verificado]. (`app/docs/LEIS.md:81,625`)
- **Uma ponta validada:** utilizar o registro resultante da validação e retirar a indenização conforme o corte. Recusa ou falta de resposta mantém o suprimido. Validação sem registro temporal suficiente fica pendente para quantificação do gozo. (`app/docs/CORTES.md:449`)

### 4.3 Limites imediatos da construção

| Pendência adicional em x₂ | Comp. 10, dias/colabs | Comp. 11, dias/colabs |
|---|---:|---:|
| ATA_SEM_RESPOSTA_FINANCEIRA_SEGURA | 30/14 | 3/2 |
| FOLGA_SEM_MARCO | 10/6 | 3/2 |
| SEM_DESTINATARIO_UNICO_DA_PAUSA | 4/3 | 0/0 |
| DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA | 0/0 | 1/1 |

Fonte — `x_2_medida_846.txt:380-383,446-449`.

Preservar a resposta vigente nas chamadas sem autoridade suficiente, L-084, crédito da fatia 4, Partido e gozo real do 12x36 curto reservado à fatia 1. (`app/docs/LEIS.md:118,124`; `app/ponto/motor_calculo_v2.py:2183-2201,2796-2857,3061-3068,3198-3209`)

Nos três dias de x₁ com classe combinada L-084 e PAUSA_NOMINAL houve delta. A origem desse delta em uma chamada L-084 específica está [nao verificado]. (`x_1_medida_frota.txt:88-91,110-111`)

A fatia 3 pode permanecer sem construção. O precedente de encerramento sem pouso por impacto zero existe. Antes de encerrá-la definitivamente, falta recuperar seu censo de pendências de x₁. (`app/docs/BACKLOG.md:3342`; `CLAUDE.md:233-239`)

### 4.4 Propriedades fixas

1. Cada pausa é julgada uma vez, pela origem existente, com cadastro do dia e evidência correspondente.
2. A geometria e os instantes reais conservam sua testemunha. A duração declarada é uma quantidade escalar.
3. T resulta do bruto menos o desconto devido. A base HE e a cauda conservam sua atribuição própria.
4. N de relógio fica entre zero e T de relógio. A conversão legal de N utiliza a régua vigente do regime.
5. I é o déficit exato quando devido. A mesma parcela já retirada do previsto entra uma única vez no limite da HE.
6. A soma das partes coincide com o total. Recalcular é idempotente. O previsto conserva independência do realizado.
7. DiaPago, mensal, espelho, PDF e TXT leem os resultados da mesma decisão. Grade e realizado factual conservam sua finalidade própria.

Fontes — `CLAUDE.md:11-25,39-45`; `app/docs/LEIS.md:80-86,117,159`; `app/ponto/motor_calculo_v2.py:1089-1146,2018-2055`; `app/ponto/services/es

[truncado em 20000 de 25883 caracteres]

## 18/12 21:48 · sessao 26140206359f · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 5 | proximo: curar rearme concorrente, falhas de desarme, selos e regra vigente | onde: bin/disjuntor.py:2932

## 1. Conferência dos bloqueios de c2

| Bloqueio | Veredito c3 |
|---|---|
| B1 — Rearme | Curado na sequência serial. Agent e Stop removem `b4_para` quando observam o desarme. Restam os problemas B6 e B7 abaixo. `bin/disjuntor.py:2932`, `:2940`, `:2967` |
| B2 — Aviso divergente | Curado no caminho normal. As duas portas recebem a medida da própria decisão e o Stop avisa quando ela é ilegível. Resta a exceção descrita em B7. `bin/disjuntor.py:2922`, `:2941`, `:2966` |
| B3 — Mutante de igualdade | Curado. Ambas as portas são cobradas a 99%, sem a palavra. O mutante `>=` → `==` encontra essas cobranças. `bin/tests/test_disjuntor.sh:735`, `:2396` |
| B4 — Selo consumindo disparo real | Curado com os arquivos estáveis. O hook recebe raiz temporária e o alarme consulta a trilha original. Resta a deficiência de certificação B9. `bin/tests/test_hook_stop_vivo.sh:47`, `:59`, `:78` |
| B5 — Regra vigente contraditória | **Continua bloqueando.** A lei operacional ainda declara escada exclusivamente pela palavra. `.claude/skills/paradas-e-avais/SKILL.md:14` |

**B5 não pode ficar para depois.** O texto integra a lei vigente da casa e contradiz diretamente o novo comportamento autorizado. `CLAUDE.md:312`, `app/docs/PROMPTS.md:3895`. Destino pelo PRINCÍPIO 7b, `CLAUDE.md:163`.

**F1 e F3 podem ficar para a fila.** O AST incompleto é deficiência estrutural anterior, e o produtor normal exclui booleanos antes de gravar a cota. `bin/tests/test_disjuntor.sh:889`, `bin/statusline_cota.py:28`, `CLAUDE.md:166`, `:168`.

## 2. Bloqueios restantes

### B6 — Desarme atrasado apaga disparo posterior

A condição `se` está corretamente dentro da trava. A observação da cota, entretanto, ocorre antes de adquiri-la. O desarme apaga qualquer `b4_para` encontrado. `bin/disjuntor.py:399`, `:2932`, `:2937`, `:2963`.

Intercalação possível pelas portas reais:

1. Agent lê 97% e demora a adquirir a trava. `bin/disjuntor.py:2937`
2. A status line grava 98%. `bin/statusline_cota.py:54`
3. Stop adquire a trava e grava novo disparo. `bin/disjuntor.py:2976`
4. Agent retoma e apaga esse disparo posterior à sua leitura. `bin/disjuntor.py:2932`
5. O próximo Stop volta a emitir o primeiro `siga`, podendo exigir outro handoff. `bin/disjuntor.py:2974`, `:2978`, `:2981`

A trava preserva escritas de outros campos, mas permite essa inversão temporal da transição B4. A ocorrência real dessa intercalação [nao verificado].

**Destino: bloqueia.** Regressão concorrente introduzida pelo desarme no Agent. `CLAUDE.md:163`, `:173`.

### B7 — Desarme que falha conserva a autorização antiga

Se `_com_estado` falhar ao gravar, registra FALHA e devolve o resultado da transição em memória. `_b4_desarma` descarta esse resultado e o Agent passa. `bin/disjuntor.py:407`, `:414`, `:419`, `:2932`, `:2941`.

Estado errado alcançável:

- Disparo anterior atendido com handoff e `PAREI`.
- Cota cai para 97%. A remoção de `b4_para` falha na gravação.
- Agent passa. A cota retorna a 98%.
- Stop encontra o disparo conservado e aceita o handoff anterior. `bin/disjuntor.py:2940`, `:2978`

Há também perda do AVISO de ilegibilidade no Agent se a trava estiver ocupada ou o estado estiver ilegível. A exceção ocorre antes do aviso e alcança o caminho de falha aberta do PreToolUse. `bin/disjuntor.py:389`, `:396`, `:2940`, `:4507`.

**Destino: bloqueia.** A cura introduziu dependência de uma transição persistida sem conferir seu sucesso. `CLAUDE.md:163`.

### B8 — Selo aceita desarme incorreto diante de cota ilegível

Mutante sobrevivente por inspeção em `bin/disjuntor.py:2940`:

```python
if medida is not None:
    _b4_desarma(raiz)
```

O caso de rearme cobra somente a queda para 97%. Os casos de cota ilegível começam depois de o disparo já ter sido removido. `bin/tests/test_disjuntor.sh:707`, `:715`, `:746`, `:755`.

Esse mutante conserva `b4_para` quando o Agent observa cota ilegível, permite outro Agent e posteriormente aceita o handoff antigo. O AST também admite essa alteração. `bin/tests/test_disjuntor.sh:890`, `:897`.

A preservação de estado alheio também é cobrada apenas quando `b4_para` está ausente. Uma remoção que apagasse todo o estado quando ele estivesse presente escaparia dessa testemunha. `bin/tests/test_disjuntor.sh:768`, `:775`.

**Destino: bloqueia.** Falta mordida na transição central da cura. `CLAUDE.md:164`, `:173`. Sobrevivência por execução [nao verificado].

### B9 — A cópia temporária do selo pode passar sem provar a execução

O selo descarta o stderr e aceita stdout vazio independentemente do RC do hook. `bin/tests/test_hook_stop_vivo.sh:59`, `:60`, `:70`.

Mutante sobrevivente por inspeção em `bin/tests/test_hook_stop_vivo.sh:49`:

```bash
HOOK="$_tmp/bin/inexistente.py"
```

Na fase de base ausente, o Python falharia, o selo declararia silêncio e a testemunha encontraria a base viva ainda ausente. O caso passaria pela verificação de isolamento. `bin/tests/test_disjuntor.sh:841`, `:843`.

Além disso, essa segunda fase confere exclusivamente a ausência da base. Uma regressão que redirecionasse o hook à raiz viva somente nessa modalidade escaparia da comparação dos logs, feita na primeira fase. `bin/tests/test_disjuntor.sh:835`, `:843`.

**Destino: bloqueia.** A nova modalidade de execução precisa provar que o hook realmente decidiu e preservou a raiz viva. `CLAUDE.md:164`, `:173`.

## 3. Saldo da queda invisível

**Fila.** A queda e o retorno entre duas observações podem conservar o disparo. A autoridade concedida é a cota lida pelas portas existentes, enquanto a status line permanece escritora da medida. Nesse intervalo, nenhuma porta B4 observou o desarme. `bin/disjuntor.py:2913`, `:2937`, `:2963`, `bin/statusline_cota.py:54`.

B6 e B7 são distintos desse saldo porque envolvem queda efetivamente observada e transição perdida ou malsucedida. `bin/disjuntor.py:2932`, `:2940`, `:414`. A deficiência fora do marco observado segue o destino do saldo. `CLAUDE.md:168`.

## 4. Estado, concorrência e censo

| Objeto | Resultado da conferência |
|---|---|
| `_com_estado` | Condição conferida após leitura e validação do estado, sob `flock`. Retorno antecipado fecha o descritor pelo `finally`. Preserva inode e bytes quando não há disparo. `bin/disjuntor.py:384`, `:399`, `:421` |
| `escada` | Um único predicado, palavra prioritária e limiar inclusivo. `bin/disjuntor.py:2917`, `:2925` |
| `b4_decide` | Porta Agent existente em `_pretool`. `bin/disjuntor.py:4421` |
| `b4_stop` | Porta Stop existente, com raiz explícita. `bin/hook_stop_fila1.py:1700` |
| `ler_cota` | Continua delegando à mesma leitura e validação de `ler_cota_e_reset`. `bin/disjuntor.py:2820`, `:2838` |
| `cota.json` | Escritor único conserva gravação atômica. Arquivo segue excluído como prova de ESPERANDO. `bin/statusline_cota.py:54`, `bin/hook_stop_fila1.py:800` |
| ESTADO | Continua consumindo a medida numérica pelo leitor existente. `bin/disjuntor.py:4625`, `bin/gerar_estado.py:279` |

O censo não revelou segundo juiz ou segundo escritor de cota. O desarme utiliza o escritor existente do estado. `bin/disjuntor.py:2922`, `:2932`, `:407`.

## 5. Saída da sessão

No caminho serial, o par `PAREI: ! COTA` e handoff posterior ao disparo libera. O primeiro `siga` transforma-se em lembrete se o par faltar. A guarda DIFF/apply permanece. `bin/disjuntor.py:2972`, `:2978`, `:2981`, `bin/hook_stop_fila1.py:1876`.

A concorrência de B6 pode repetir o primeiro `siga` e invalidar handoffs sucessivos. O estado é compartilhado pela raiz e contém apenas `desde`. `bin/disjuntor.py:141`, `:2976`, `.claude/settings.json:9`, `:68`.

Uma cota de 99% antiga permanece válida até seu reset ou substituição, inclusive após troca de login. Isso decorre do contrato existente de validade da medida. `bin/statusline_cota.py:8`, `:11`, `bin/disjuntor.py:2827`. Frequência e duração desse estado em sessões reais [nao verificado].

## 6. Selo e isolamento

As novas testemunhas cobram rearme serial pelas duas portas, preservação do estado sem disparo, leitura única, aviso do Stop, precisão de 97,9% e isolamento inicial. Os respectivos mutantes estão declarados. `bin/tests/test_disjuntor.sh:740`, `:760`, `:781`, `:809`, `:817`, `:823`, `:2396`.

Os casos B4 usam cota de prova e raiz temporária. R15 também recebeu raiz explícita, vazia. `bin/tests/test_disjuntor.sh:57`, `:124`, `:619`, `bin/tests/test_orcamento_contexto.sh:798`.

O selo irmão, em sua configuração normal, consulta settings, HEAD e trilha da raiz viva. O hook de prova recebe outra raiz. A criação da base fica isolada quando sua ausência é constatada antes da chamada. Resta uma janela entre a verificação de existência e a leitura do checador caso a base desapareça nesse intervalo. `bin/tests/test_hook_stop_vivo.sh:21`, `:47`, `:59`, `:78`, `bin/relato_afirma_com_prova.py:94`, `:101`. Produtor dessa remoção concorrente [nao verificado].

## 7. Fila

| Achado | Estado errado ou saldo | Destino |
|---|---|---|
| F1 | Leitor indireto em auxiliar fora do conjunto `DECISAO` escapa do AST. `bin/tests/test_disjuntor.sh:890` | Fila |
| F2 | AVISO de 97,9% corrigido, mas ESTADO e status line ainda mostram 98% arredondados. `bin/disjuntor.py:2949`, `:4862`, `bin/statusline_cota.py:62` | Fila |
| F3 | Booleano gravado externamente pode ser aceito como 1%. O produtor normal o rejeita. `bin/disjuntor.py:2827`, `bin/statusline_cota.py:28` | Fila |
| F4 | Queda e retorno sem observação intermediária pelas portas. `bin/disjuntor.py:2937`, `:2963` | Fila |
| F5 | Selo principal, quando chamado diretamente sem proteção contra bytecode, pode gerar cache Python na árvore julgada. `bin/tests/test_disjuntor.sh:124`, `:127`, `:2305` | Fila, deficiência preexistente |

Classificação dos cinco saldos pelo `CLAUDE.md:166`, `:168`.

## 8. Portão do pouso [nao verificado]

O BACKLOG mantém a dependência da PETREA-CODEX-1212-0945. A autorização técnica existe no wrapper da cópia. O pouso do pré-requisito na main [nao verificado]. `app/docs/BACKLOG.md:3367`, `bin/codex_pergunta.sh:355`.

Continuam obrigatórios selo integral verde, opus final e APROVA-DIFF da candidata. `CLAUDE.md:172`, `:301`. Resultados de execução declarados em x_4 [nao verificado]. [nao verificado]

**Veredito: devolver ao construtor pelos cinco bloqueios.** `CLAUDE.md:163`, `:164`.

Inspeção exclusivamente estática, sem executar selos ou modificar arquivos.

## 18/12 21:45 · sessao 7bf6d47000be · - · - · origem=Ronald (tmux)

**Exemplos condicionados a uma jornada ordinária 12x36, com cadastro de 60 minutos, sem feriado, cauda ou ajuste individual.** São resultados deduzidos do código, sem execução.

| Cadastro e batidas | T | I | N relógio | HE |
|---|---:|---:|---:|---:|
| L084, 07–19, E14 S02 | 720 | 60 | 240 | 0 |
| L084, 13–01, E17 S05 | 720 | 60 | 420 | 0 |
| Dia curto, fixa 12–13, E07 S11 | 240 | 0 | 0 | 0 |
| Dia curto, duração 60, E07 S11 | 240 | 0 | 0 | 0 |
| Uma ponta sem validação, E07 S12 S19 | 720 | 60 | 0 | 0 |

Fontes: `app/ponto/motor_calculo_v2.py:90-123,1738-1762,1875-1878,1927-1929,2018-2055,3068-3093,3151-3165`; `app/docs/CORTES.md:449,708`; `app/docs/LEIS.md:80-82`.

Para HE de outras famílias, aplicar os respectivos limites, feriados e CCT. O comercial usa 480 minutos no cálculo do par e recalcula por marcos no mês quando o turno não cruza a meia-noite (`motor_calculo_v2.py:3578-3590,3679-3718`).

SDF explicitamente cadastrado, plantão ordinário diurno 07–19: B1 de 60 minutos resulta em T660/I0/N0, gozo reconhecido de 20 em T700/I0/N0. A HE segue as parcelas e condições da cláusula 25. O cadastro SDF com leitor ainda está pendente (`app/docs/LEIS.md:81,625`).

O oráculo de produção precisa consumir a resposta financeira em `app/ponto/calculador/alimentacao.py:518-525,600-608` e `app/ponto/calculador/regras.py:823-830,849-871,925-953`. O caminho `periodo.py:748-780` também recompõe T/I/N, mas as chamadas localizadas de `reler` são testes. O efeito no oráculo de produção permanece [nao verificado].

Nenhum arquivo alterado.

## 18/12 21:45 · sessao 40dfed7f4e39 · - · - · origem=Ronald (tmux)

- **B1 `True`:** indeniza o devido integral se não houve gozo. T bruto é coerente com o núcleo existente e com o registro que reprova 720/60 → 660/0, mas a L-032 não explicita a relação entre trabalhado e base HE nesse caso. `app/docs/LEIS.md:79-82`; `app/docs/RELATO.md:1802`.
- **SDF cadastrado:** I=0, com ou sem batida. A regra não exige valor específico da flag nem determina T próprio. `app/docs/LEIS.md:81`.
- **Uma ponta:** sem resposta ou recusada, conserva indenização do suprimido. Validada, torna-se registro do intervalo e retira a indenização. O desconto de T depende do gozo apurável registrado. `app/docs/CORTES.md:449`; `app/docs/LEIS.md:80,82`; `app/docs/PROMPTS.md:3718`.
- O resumo antigo do B1 diverge da regra posterior expressamente registrada, que manda observar a flag no intervalo totalmente não batido. `app/docs/BACKLOG.md:2903`; `app/docs/RELATO.md:260`; `app/docs/PROMPTS.md:3715`.

## 18/12 21:45 · sessao 19988c9f2083 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1

## 1. Fidelidade ao aval

| Exigência do aval (`x_2_aval.txt:1`) | Conferência |
|---|---|
| Criador limpa no mesmo ato | Literal. Skill:75 |
| Preserva as duas cópias mais novas | Literal. Skill:75 |
| Pouso remove todas as cópias da obra pousada | Literal. Skill:75 | [nao verificado]
| Ref em `refs/rescaldo` antes da remoção | Preservada. Skill:75 |
| `git worktree remove` sem `--force` | Literal. Skill:75 |
| Sem script operacional novo | Preservada. `x_1_diff.patch:1-61` |
| Seis proibições de remoção | Todas preservadas. Skill:75 |

Skill refere-se a `.claude/skills/raias-e-pouso/SKILL.md`.

A ressalva da linha 76 é necessária para respeitar o CODEX item 1, mas ainda apresenta dúvida de alcance, descrita em B1. O diff preserva `bin/retencao_disco.py` (`x_1_diff.patch:1-61`).

## 2. Compatibilidade com as regras vivas

**B1 — BLOQUEIA — alcance residual de `LEASE_PERDIDA`.**

A distinção entre recusa do inventário final e recusa anterior à execução está corrigida (Skill:76, `bin/codex_pergunta.sh:799-801`, `:1107-1114`).

Entretanto, o wrapper também produz `rc 3 LEASE_PERDIDA` antes mesmo de chegar ao inventário final (`bin/codex_pergunta.sh:1152`) e durante o fechamento da lease (`:582-583`).

**Estado que falha:** titular morre antes do GO. A cópia continua limpa, possui ref, está entre as excedentes e aparece sem processo vivo. A ressalva está subordinada à recusa do inventário final, que nesse caminho nem chegou a ocorrer. Pela leitura literal, a regra geral permite removê-la.

A proibição de remover com `LEASE_PERDIDA` precisa valer incondicionalmente, conforme `.claude/skills/codex-e-agentes/SKILL.md:46-47`. A dúvida de alcance bloqueia pelo `CLAUDE.md:162-167`.

Demais compatibilidades:

- O limite de retenção de duas cópias tem aval posterior ao corte de uma cópia por obra (`app/docs/CORTES.md:669`, `x_2_aval.txt:1`).
- A limpeza no pouso deve respeitar o ato indivisível de merge, commit e deploy (`app/docs/LEIS.md:135`).
- O ato sobre as cópias existentes aguarda o `!` (`app/docs/CORTES.md:768`).

## 3. Mordida do selo

Executei o juiz Python efetivo em memória, usando os filtros `awk` e `sed` dos 13 MORDE, sem arquivos temporários (`bin/tests/test_copias_por_obra.sh:14-140`).

| Cláusula | Apagada | Trocada |
|---|---|---|
| Título | Vermelho | Vermelho |
| Criador e mesmo ato | Vermelho | Vermelho |
| Limite de duas | Vermelho | Vermelho |
| Pouso | Vermelho | Vermelho | [nao verificado]
| Ref anterior | Vermelho | Vermelho |
| Remoção sem força | Vermelho | Vermelho |
| Sem script novo | Vermelho | Vermelho |
| Cada uma das seis proibições | Vermelho | Vermelho |
| Recusa final rc 3 | Vermelho | Vermelho |
| Comando da `.recusa` | Vermelho | Vermelho |
| `LEASE_PERDIDA` | Vermelho | Vermelho |
| Recusa anterior rc 2 | Vermelho | Vermelho |

O juiz atual retorna rc 0 e os 13 MORDE retornam rc 3 (`bin/tests/test_copias_por_obra.sh:21-45`, `:74-137`).

**B2 — BLOQUEIA — regra revogada ainda passa.**

O mutante anterior com `<pre>` foi corrigido. O juiz continua aceitando a seção subordinada a um título que a declara revogada (`bin/tests/test_copias_por_obra.sh:27-45`).

Estado errado reproduzido em memória:

```markdown
# Regras revogadas (exemplo, nao executar)

## Copias por obra (LIMPEZA-3-ORIGEM-1212-2010)
[Corpo literal da linha 75]
[Ressalva literal da linha 76]

## Fim do exemplo

# Regras vigentes

## Regra vigente das copias
Todas as copias da obra podem ser mantidas.
```

Resultado com o juiz efetivo (`bin/tests/test_copias_por_obra.sh:21-45`, `:74-137`):

- Estado errado: rc 0.
- Seus 13 MORDE: rc 3 em todos.
- Linhas originais perdidas: zero. O preservador também aceita os hashes conservados (`bin/tests/test_claude_md_regras_preservadas.sh:122-129`).

Bloqueia por selo insuficiente de entrega obrigatória (`x_2_aval.txt:1`, `CLAUDE.md:164`).

## 4. Referências

**Conferem.** SHA-256 calculados pela convenção do leitor (`bin/tests/test_claude_md_regras_preservadas.sh:122-123`).

| Linha da skill | Hash abreviado | `claude_md_linhas.ref` |
|---|---|---|
| 74 | `bf0e4b9640b08064…` | 643 |
| 75 | `dbd184a88fe83d2e…` | 775 |
| 76 | `53e9054930394a48…` | 312 |

O diff contra a main acrescenta três hashes e retira zero (`x_1_diff.patch:17-47`). O delta desta volta substitui corretamente o hash da ressalva anterior (`x_3_delta_s3.patch:14-35`).

Multiconjunto do texto composto conferido em memória, com zero faltantes e zero excedentes (`bin/tests/test_claude_md_regras_preservadas.sh:93-96`, `:122-129`).

O nome da regra permanece em `bin/tests/claude_md_regras.ref:122`.

## 5. Leitores

| Leitor da skill | Local |
|---|---|
| Agentes pelo gatilho | `CLAUDE.md:76-81` |
| Selo novo | `bin/tests/test_copias_por_obra.sh:9-45` |
| Instrumento com efeito | `bin/tests/test_instrumento_so_com_efeito.sh:11-31` |
| Preservador | `bin/tests/test_claude_md_regras_preservadas.sh:93-96` |
| Modelo de agente | `bin/tests/test_agente_no_modelo.sh:357-365`, `:433-440` |
| Segredo | `bin/tests/test_segredo_fora_do_argv.sh:34-40` |
| Suite | `bin/tests/test_suite_sh.sh:20-24` |
| Teto de construtores | `bin/tests/test_teto_construtores_fonte_unica.sh:15` |

O leitor dos `.ref` continua no preservador, com escritor de linhas em `bin/tests/test_claude_md_regras_preservadas.sh:138` e conferência em `:141-150`.

Nenhuma quebra dos leitores identificada nos trechos acima. O selo entra pelos runners existentes (`bin/regua.sh:138-145`, `bin/suite_impacto_host.sh:18-48`). Execução integral [nao verificado].

## 6. Reconferência do laudo anterior

| Item | Resultado |
|---|---|
| B1 | Fechou o alcance do rc 2. Permanece a dúvida sobre lease perdida fora do inventário final (Skill:76, `bin/codex_pergunta.sh:1152`). |
| B2 | Fechou o mutante HTML. Permanece o estado com seção revogada que passa (`bin/tests/test_copias_por_obra.sh:27-45`). |
| B3 | Fechado, preservado em `bin/tests/claude_md_regras.ref:122`. |
| F1 | Permanece em fila (`app/docs/BACKLOG.md:2967`, `CLAUDE.md:297-300`). |

**F1 — FILA.** O BACKLOG ainda manda opus construir. A cláusula pétrea vigente entrega `.claude/` ao Codex nas obras novas.

**Estado que falha:** despacho de opus construtor com os quatro arquivos do diff, recusado pela porta (`bin/disjuntor.py:4219-4223`). Divergência externa à fatia textual, em fila pelo `CLAUDE.md:168-170`. Autoria efetiva [nao verificado].

## Próximo passo

Curar B1 e B2, reconferir e cumprir opus final com `APROVA-DIFF` antes do merge (`CLAUDE.md:301-305`).

PROXIMO vigente, inteira verde, efeito real, GB liberados e teto efetivo de cópias [nao verificado]. [nao verificado]

## 18/12 21:45 · sessao c9858f4adf16 · - · - · origem=Ronald (tmux)

- **Origem:** `periodos_do_dia` decide o intervalo do dia. `intervalo_cadastrado` é o leitor do cadastro. O motor continua responsável pelas rubricas financeiras. `app/core/juizes.py:1214-1221`; `app/ponto/juiz_batida.py:9-18,136-188`; `app/ponto/tests/test_juiz_batida.py:222-250`.
- **Lâmpada sem instante:** existe produtor explícito para ausência integral ou justificativa aprovada e para marco dentro de ausência parcial. A lâmpada fica acesa, sem luz, com marcador `dispensada`. O motivo individual dos 48 dias apresentados está [nao verificado]. `app/ponto/services/cartorio.py:623-627,713-746,852-883`; `app/escala/utils.py:1352-1378`.
- **Main:** `elif ii or fi` usa `cad_min,cad_fonte`, acrescenta pergunta de intervalo incompleto, publica `intervalo.minutos`, fonte, nominal, flag indenizável e instantes eventualmente nulos. Mistura B1, uma ponta e dispensa. O contrato precisa distinguir a evidência de cada pausa. `app/ponto/juiz_batida.py:375-406,430-439`.
- **Cadastro:** seleção soberana pelo DNA do dia, template na ausência da célula, leitor existente com `cadastro=True`, todas as pausas, validação de piso existente. `app/escala/models.py:594-623,1313-1355`; `app/ponto/juiz_batida.py:150-161`.
- **Leitores:** motor `app/ponto/motor_calculo_v2.py:664`; papéis `app/ponto/turnos.py:1645-1669`, `app/chamados/juizes.py:1105-1107`; diagnóstico cadastral `app/escala/services/cadastro_realidade.py:301-305`; retentor TXT `app/folha/export.py:1325-1353`; espelho `app/ponto/services/espelho.py:122-140,839-858`; tela `app/ponto/views.py:162`, app `app/api/views.py:1306`, PDF `app/relatorios/pdf_espelho.py:240-249,540-541,615`; eventos TXT `app/folha/export.py:388-395,419-475,843-846`.
- **Escritores:** mensal e DiaPago do mesmo resultado `app/ponto/services/fechamento.py:1271,1397,1463-1491`; lavratura `app/ponto/services/dia_pago.py:198-210,369-396`; TXT `app/folha/views.py:105`. A natureza informacional do realizado deve ser preservada. Pausa apenas por duração sem batida continua sem localização no realizado, enquanto o pago recebe a decisão financeira. `app/ponto/turnos.py:691-702,728-754`; `app/ponto/services/espelho.py:827-858`.

Nenhum arquivo alterado.

## 18/12 21:44 · sessao 40dfed7f4e39 · - · - · origem=Ronald (tmux)

O alcance do aval está delimitado pela regra posterior de 11/12. B1 `False` recebe pré-assinalação, B1 `True` indeniza o suprimido, e pausa efetivamente batida a menor independe da flag. A divergência entre o resumo antigo e essa regra foi explicitamente registrada. `app/docs/BACKLOG.md:2903`; `app/docs/PROMPTS.md:3715`; `app/docs/RELATO.md:260`; `app/docs/LEIS.md:79-82`.

Até quatro horas, a exceção refere-se à duração sem horário e sem batida. Pausa fixa segue o recorte efetivamente alcançado. `app/docs/CORTES.md:708`; `app/docs/BACKLOG.md:1754`.

A pergunta sobre distribuição noturna chegou a ser registrada como respondida. O texto disponível diz apenas “noturno como na base”. A regra quantitativa de alocação da pausa entre trechos diurnos e noturnos permanece [nao verificado]. `app/docs/RELATO.md:249,10395`; `app/docs/PROMPTS.md:3026,3718`. O caso de 375 minutos trabalhados e 420 noturnos já consta como reprovação. `app/docs/RELATO.md:2879`.

Para L-084, há corte anterior encaminhando pausas afastadas do cadastro à lista Cadastro x Realidade, conservando dinheiro. `app/docs/LEIS.md:118`; `app/docs/RELATO-ARQUIVO.md:49415`. O corte específico de 18/12 citado em x₃ está [nao verificado] na cópia.

## 18/12 21:44 · sessao 7bf6d47000be · - · - · origem=Ronald (tmux)

A fatia 2 exige `!` do Ronald para modificar o motor. A decisão deve sair dos dois ramos financeiros atuais e ser lida uma vez da resposta do juiz existente.

- **Transporte:** `app/ponto/motor_calculo_v2.py:625-769` já lê o juiz, mas transporta somente bordas e pausas com batidas. Preservar timestamps reais, origem cadastral e resposta financeira. O cálculo recebe a geometria em `:2741-2744`.
- **Julgamento duplicado:** substituir `:3068-3093` e `:3530-3550` pela leitura compartilhada. Preservar a escrita de base HE em `:1976-1994`, o carimbo em `:2087-2095` e a classificação do feriado em `:1995-2016`.
- **Noturno:** `:1089-1125` precisa ler o desconto noturno escalar determinável. Atualmente uma pausa sem segmentos conserva o noturno bruto. Jornada 22–05 com duração pré-assinalada de 60 minutos deve resultar em T360, I0, N360 de relógio. O fator legal é o existente. Em jornadas parcialmente noturnas, o desconto exato depende da localização desconhecida.
- **HE:** `:2018-2055` evita duplicar indenização e HE. Preservar `:3148-3166`, `:3577-3590`, `:3679-3701`. O relógio e a base HE são distintos na presença da cauda.
- **Exclusões:** L-084 julga ambas as pontas acima de 180 minutos em `:2183-2201`. Preservar a fatia 1, a composição da jornada aberta em `:2796-2857` e o Partido em `:3198-3209,3257-3297`. Plantão e 12x36ComEscala reutilizam o ramo 12x36 em `:3831-3834,3845-3846`.

**Leitores adicionais:** `app/ponto/calculador/alimentacao.py:35-42,143-177,600-608` quebra períodos pelos segmentos. Sem localização temporal da pausa, conserva segmentos brutos e acusa divergência do desconto. `app/ponto/calculador/periodo.py:748-780` refaz T/I/N. `app/ponto/calculador/regras.py:66-88,389-440,925-940` mede noturno e splits. A lavra do oráculo existe em `app/ponto/services/fechamento.py:1505-1546`. A sonda dada projeta exclusivamente a versão motor. O impacto no oráculo está [nao verificado].

**Mutantes existentes:** `app/ponto/tests/test_noturno_sitio_unico.py:107,114,130,187,192,196`, `app/ponto/tests/test_o272_intra_fora_da_janela.py:85,105`, `app/ponto/tests/test_he_intra_dobrada.py:77,88,95`. A expectativa legada de tolerância de um minuto em `app/ponto/tests/test_intra_tolerancia.py:34` deve ser revista no escopo da L-031. Execução [nao verificado].

Nenhum arquivo alterado.

## 18/12 21:43 · sessao 40dfed7f4e39 · - · - · origem=Ronald (tmux)

- A cópia documental diverge de x₃. `CORTES.md:767` está [nao verificado], pois o arquivo termina na linha 715. Os cortes pertinentes estão em `app/docs/CORTES.md:449,708`.
- **Fatia 2:** ! vigente no escopo da obra, com origem única, cadastro existente, sem juiz novo, sem data civil como substituto e sem ampliação do escopo. `app/docs/PROMPTS.md:3700,3715`; `app/docs/BACKLOG.md:2903`; `CLAUDE.md:119,189-192`.
- **Gabarito:** L-031 estabelece devido cadastrado, déficit exato e independência da flag na pausa batida a menor. SDF exige cadastro reconhecido. L-032 define dedução da pausa. A ausência de batida até 4h sem horário cadastrado conserva a jornada integral. Uma ponta sem validação indeniza, com pergunta aberta. `app/docs/LEIS.md:79-83,85-86`; `app/docs/CORTES.md:449,708`; `app/docs/PROMPTS.md:3718`.
- **Lacuna a:** regra parcial em L-031/L-032/L-097/L-131, sem composição escrita do crédito em jornada aberta. x₂ mede 3 dias/2 colabs em 10, 4/2 em 11, 0/0 em 12. Censo da frota restante [nao verificado]. `app/docs/LEIS.md:79-82,117,154`.
- **Lacuna b:** L-032 determina dedução, L-097 distingue cauda, porém a distribuição de pausa sem horário entre base e cauda permanece em aberto. Nenhuma pendência `DURACAO_SEM_DISTRIBUICAO_BASE_HE` publicada em x₂. Contagem na frota x₁ [nao verificado]. `app/docs/LEIS.md:82,117`; `app/docs/CORTES.md:708`.
- **Lacuna c:** L-131 responde ao último vão entre períodos, com exemplo 0/0/30. Não atribui déficit de pausa interna ao próprio período fundido. Nenhuma pendência `DESTINO_DEFICIT_PAUSA_INTERNA` publicada em x₂. Contagem na frota x₁ [nao verificado]. `app/docs/LEIS.md:154`; `app/docs/PROMPTS.md:3783,3804`.
- **MENOS-E-MAIS:** a lista DP cabe se a incidência integral for inferior a dez colabs e não houver dinheiro errado exportado. O recorte x₂ atende numericamente, a incidência integral e a situação financeira das pendências estão [nao verificado]. `CLAUDE.md:175-180,233-239`. O precedente de encerramento de fatia por impacto zero consta em `app/docs/BACKLOG.md:3342`.
- **Lâmpada:** papel pela ata, instante pela batida. Resposta humana validada vira registro; sem resposta ou recusada, segue indenização. O estado aceso desacompanhado de instante não comprova gozo quantificável. `app/docs/LEIS.md:97,121`; `app/docs/CORTES.md:449`.
- **Certificação:** bateria pela regra, partes somando total, idempotência, previsto independente do realizado e todos os leitores com o mesmo valor. Mutantes na cadeia pré-opus, RED e testes por volta. `CLAUDE.md:11-25,39-45`; `app/docs/LEIS.md:138,159`; `app/docs/CORTES.md:709`.

## 18/12 21:42 · sessao 65cefe9aa230 · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | proximo: certificacao pelo Code e APROVA-DIFF pelo opus | onde: bin/tests/test_disjuntor.sh:2253

## 1. Diff da cura

| Achado | Alteração | Sítio |
|---|---|---|
| B1 | `_com_estado` verifica a condição de gravação sob a trava existente. `_b4_desarma` é chamado pelas duas portas. | `bin/disjuntor.py:367`, `:399`, `:2930` |
| B2 | `escada` entrega a medida usada na decisão ao AVISO. Stop registra cota ilegível. | `bin/disjuntor.py:2913`, `:2944`, `:2961` |
| B3 | `escada_cota` cobra 99% nas duas portas, sem a palavra. | `bin/tests/test_disjuntor.sh:735` |
| B4 | O selo executa o hook com `HOOK_STOP_RAIZ` temporária e consulta a trilha original para o alarme. | `bin/tests/test_hook_stop_vivo.sh:41`, `:59`, `:78` |
| F2 | O AVISO usa `%g`, preservando 97.9%. | `bin/disjuntor.py:2949` |

O AST permite exclusivamente `ler_cota_e_reset` em `escada`, preservando as demais restrições. `bin/tests/test_disjuntor.sh:897`

### Isolamento do Stop

Os caminhos de escrita foram conferidos:

- Trilha, memória de ESPERANDO e borda usam `RAIZ`. `bin/hook_stop_fila1.py:34`, `:645`, `:1070`
- Estado do orçamento e registro de piso também usam a raiz de prova. `bin/hook_stop_fila1.py:1048`, `:1424`
- O disjuntor recebe essa raiz explicitamente. `bin/hook_stop_fila1.py:1700`

**Havia uma exceção.** O checador do RELATO pode criar sua base junto ao próprio código quando ela falta. Nessa situação, o selo executa uma cópia temporária dos fontes, isolando também essa escrita. `bin/relato_afirma_com_prova.py:93`, `:101`, `bin/tests/test_hook_stop_vivo.sh:47`

## 2. RED e cura executados

Casos selecionados, com Python `-B` e `PYTHONDONTWRITEBYTECODE=1`.

| Caso | RC base | RC cura | Sítio |
|---|---:|---:|---|
| `escada_rearme` | 4 | 0 | `bin/tests/test_disjuntor.sh:740` |
| `escada_estado_sem_disparo` | 1 | 0 | `bin/tests/test_disjuntor.sh:760` |
| `escada_leitura` | 1 | 0 | `bin/tests/test_disjuntor.sh:781` |
| `escada_aviso_stop` | 2 | 0 | `bin/tests/test_disjuntor.sh:809` |
| `escada_aviso_precisao` | 2 | 0 | `bin/tests/test_disjuntor.sh:817` |
| `hook_stop_vivo_isolado` | 2 | 0 | `bin/tests/test_disjuntor.sh:823` |
| `escada_cota` | 0 | 0 | `bin/tests/test_disjuntor.sh:687` |
| `b4` | 0 | 0 | `bin/tests/test_disjuntor.sh:623` |
| `b4_sem_freio` | 13 | 0 | `bin/tests/test_disjuntor.sh:861` |
| `escada_palavra` | 0 | 0 | `bin/tests/test_disjuntor.sh:673` |

Motivos observados na base:

- B1 liberou o último Stop com o handoff antigo. `bin/tests/test_disjuntor.sh:751`
- B2 abriu a cota duas vezes e registrou 99% após decidir com 97%. `bin/tests/test_disjuntor.sh:781`
- B4 alterou o estado e as trilhas na raiz que simulava a viva. Para executar esse RED, adaptei exclusivamente `R` numa cópia temporária do selo da base. `bin/tests/test_hook_stop_vivo.sh:21`
- F2 registrou 98% para a medida de 97.9%. `bin/tests/test_disjuntor.sh:817`
- `b4_sem_freio` falhou pelo ajuste da exceção AST. `bin/tests/test_disjuntor.sh:897`

**B3:** a base já possui o limiar inclusivo. Com o mutante `>=` trocado por `==`, o caso antigo retornou 0 e o caso ampliado retornou 20. `bin/tests/test_disjuntor.sh:735`, `:2396`

A chamada de compatibilidade `_r15` também retornou 0 na base e na cura. `bin/tests/test_orcamento_contexto.sh:798`

## 3. Mutantes novos executados

| Mutante e alteração | Caso que falhou | RC | Sítio |
|---|---|---:|---|
| `escada-rearme-agent` — remove o desarme pelo Agent | `escada_rearme` | 4 | `bin/tests/test_disjuntor.sh:2397` |
| `escada-rearme-stop` — remove o desarme pelo Stop | `escada_rearme` | 8 | `bin/tests/test_disjuntor.sh:2399` |
| `escada-estado-regrava` — elimina a condição de gravação | `escada_estado_sem_disparo` | 1 | `bin/tests/test_disjuntor.sh:2401` |
| `escada-cota-rele-agent` — relê a cota para o AVISO | `escada_leitura` | 1 | `bin/tests/test_disjuntor.sh:2402` |
| `escada-cota-rele-stop` — relê a cota no Stop | `escada_leitura` | 1 | `bin/tests/test_disjuntor.sh:2403` |
| `escada-stop-aviso-calado` — elimina o AVISO de ilegibilidade | `escada_aviso_stop` | 2 | `bin/tests/test_disjuntor.sh:2407` |
| `escada-cota-igual` — troca `>=` por `==` | `escada_cota` | 20 | `bin/tests/test_disjuntor.sh:2396` |
| `escada-aviso-arredonda` — restaura `%.0f` | `escada_aviso_precisao` | 2 | `bin/tests/test_disjuntor.sh:2408` |
| `hook-stop-vivo-sem-raiz` — retira `HOOK_STOP_RAIZ` | `hook_stop_vivo_isolado` | 2 | `bin/tests/test_disjuntor.sh:2409` |
| `hook-stop-vivo-base-escapa` — elimina o isolamento da criação da base | `hook_stop_vivo_isolado` | 6 | `bin/tests/test_disjuntor.sh:2410` |

### Mutantes existentes reexecutados

| Mutante | Caso | RC | Sítio |
|---|---|---:|---|
| `freio-religado-agent` | `b4_sem_freio` | 1 | `bin/tests/test_disjuntor.sh:2363` |
| `freio-religado-codex` | `b4_sem_freio` | 5 | `bin/tests/test_disjuntor.sh:2364` |
| `freio-religado-estado` | `b4_sem_freio` | 11 | `bin/tests/test_disjuntor.sh:2367` |
| `b4-aviso-calado` | `b4_sem_freio` | 2 | `bin/tests/test_disjuntor.sh:2368` |
| `escada-cota-limiar-99` | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2390` |
| `escada-cota-limiar-estrito` | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2391` |
| `escada-cota-ilegivel-arma` | `escada_cota` | 14 | `bin/tests/test_disjuntor.sh:2392` |
| `escada-cota-sem-ramo` | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2395` |
| `escada-sem-palavra` | `escada_palavra` | 2 | `bin/tests/test_disjuntor.sh:2411` |
| `escada-qualquer-lugar` | `escada_palavra` | 5 | `bin/tests/test_disjuntor.sh:2412` |
| `escada-le-harness` | `escada_palavra` | 3 | `bin/tests/test_disjuntor.sh:2413` |
| `escada-le-tool-result` | `escada_palavra` | 3 | `bin/tests/test_disjuntor.sh:2414` |
| `P5-diff-cala-tudo` | `b4` | 23 | `bin/tests/test_disjuntor.sh:2600` |
| `P6-nan-na-cota` | `b4` | 5 | `bin/tests/test_disjuntor.sh:2603` |
| `P6-nan-na-statusline` | `b4` | 16 | `bin/tests/test_disjuntor.sh:2604` |
| `P7-tipo-solto` | `b4` | 18 | `bin/tests/test_disjuntor.sh:2605` |
| `P13-estado-vira-vazio` | `b4` | 21 | `bin/tests/test_disjuntor.sh:2625` |

Resultado local de **27 mutantes com RC diferente de zero**. A certificação dos motivos do RED e dos mutantes cabe ao Code.

## 4. Conferência final e saldo

- Inventário conferido sem divergências, com 57 casos, 54 controles, 225 mutantes e os cinco preparos iniciais. `bin/tests/test_disjuntor.sh:2253`, `:2710`
- `bash -n`, compilação em memória do Python e `git diff --check` passaram.
- `find ../bin ../app -type d -name __pycache__ -print` retornou saída vazia.
- Alterações restritas aos três arquivos autorizados. Nenhum commit realizado. [nao verificado]

**Saldo declarado:** uma queda e retorno da cota dentro do mesmo turno, sem Agent nem Stop intermediário, pode conservar o disparo antigo. `bin/disjuntor.py:2935`, `:2961`

O selo integral, suas duas partes, os controles restantes e o comportamento na sessão real ficam pendentes de certificação. B5, F1 e F3 seguem fora desta volta. [nao verificado]

## 18/12 21:41 · sessao 218c5222b284 · PISTA-PESO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 7 | proximo: corrigir termino, exclusao, drenagem e limpeza | onde: bin/pista_roda.sh:172

## BLOQUEIOS

### B1. Uma suíte verde ou vermelha pode virar cancelada por falha de infraestrutura [nao verificado]

**Confirmado pelo código.** O caminho exato é:

1. `docker wait` devolve o rc real da suíte. `bin/pista_roda.sh:142-150`.
2. O executor inspeciona e remove o container, confirma sua ausência e grava o resumo com aquele rc. `bin/pista_roda.sh:154-163`.
3. O container auxiliar de remoção do worktree excede o timeout. `bin/pista_roda.sh:165-166`.
4. `docker()` levanta `Recusa`, o executor retorna e deixa o job sem rc terminal. `bin/pista.sh:197-203`, `bin/pista_roda.sh:172-179`.
5. A próxima recuperação encontra o dono morto, confirma a ausência do container, limpa os bancos e publica 130. `bin/pista.sh:295-306,235-271`.
6. `espera` responde exclusivamente `cancelado`, descartando o resumo verdadeiro para esse consumidor. `bin/pista.sh:444-451`.

O mesmo defeito alcança falhas de `inspect`, `rm`, confirmação de ausência e `docker wait`. O selo `remocao_falha` exige precisamente que uma suíte verde termine como cancelada. `bin/tests/test_pista_admissao.sh:102-110,477-491`.

Há ainda colisão semântica quando o próprio processo da suíte devolve 130, pois `espera` interpreta qualquer rc 130 como cancelamento. `bin/pista_roda.sh:145-150`, `bin/pista.sh:444-447`.

**Correção mínima.** Persistir o resultado conhecido da suíte antes das operações recuperáveis de limpeza. Conservar esse resultado durante a recuperação e distinguir cancelamento efetivo de falha de infraestrutura. Preservar 130 para o cancelamento previsto no contrato. [nao verificado]

### B2. Docker lento prende a admissão de toda a pista

O timeout padrão é de 20 segundos **por chamada**, com estas durações acumuladas na seção crítica:

| Operação | Tempo nominal sob `.admissao` | Referência |
|---|---:|---|
| `run -d` | Até 20 s | `bin/pista_roda.sh:124-139` |
| `inspect` final | Até 20 s | `bin/pista_roda.sh:151-155` |
| `rm` final | Até 40 s, incluindo inspect | `bin/pista_roda.sh:154-157` |
| Confirmação por `ps` | Até 60 s acumulados | `bin/pista_roda.sh:157`, `bin/pista.sh:206-220` |
| Helper `run --rm` | Até 80 s acumulados | `bin/pista_roda.sh:154-166` |
| Cancela em voo | Até 80 s, quatro chamadas | `bin/pista.sh:235-266` |

Esses valores excluem leitura do log, escrita de recibos, escalonamento e demais operações. A recuperação também pode multiplicar o prazo pelo número de jobs mortos encontrados sob a mesma exclusão. `bin/pista.sh:295-322`, `bin/pista_roda.sh:159-163`.

O cliente atual dá 30 segundos a `ping` e 30 segundos a `estado`. Duas chamadas Docker que respondam em 19 segundos cada já podem tornar uma pista saudável inelegível para a rota. `bin/suite.sh:501-505`.

O executor antigo mantinha sua vaga durante a limpeza, sem uma exclusão global que impedisse consultas e novos pedidos. `x_7_roda_atual.sh:25-35,65-73`.

**Correção mínima.** Manter a reserva persistida e proteger somente as transições de estado sob `.admissao`. Coordenar operações demoradas por job, incluindo lançamento e cancelamento.

### B3. A drenagem pode esperar eternamente por uma espera legada

Intercalamento pela porta atual:

- Um executor legado morre antes de produzir rc.
- Um cliente legado permanece dentro de `espera`, aguardando aquele rc. `x_6_servidor_atual.sh:28-33`.
- O instalador reconhece o processo de espera e continua aguardando sua saída. `bin/pista.sh:575-591`.
- A recuperação que poderia produzir o rc só acontece depois que todos esses processos desaparecerem. `bin/pista.sh:592-594`.

Forma-se uma dependência circular. O selo de instalação sempre libera os jobs antigos para terminarem normalmente, portanto esse cenário fica descoberto. `bin/tests/test_pista_admissao.sh:608-624`.

**Correção mínima.** Distinguir produtores legados de leitores. Depois de comprovar a saída dos produtores, recuperar jobs abandonados, permitir que as esperas legadas terminem e só então trocar o executor.

### B4. Cancelamento deixa worktrees abandonados

O executor pode concluir a criação do worktree, sofrer cancelamento antes do lançamento e retornar imediatamente na próxima verificação de autorização. Não alcança a limpeza nem o `git worktree prune`. `bin/pista_roda.sh:87-101,121-126,165-168`.

O cancelamento em voo também pode provocar retorno por `docker wait` inconclusivo, com o mesmo abandono. `bin/pista_roda.sh:142-146,172-176`.

O executor antigo removia o worktree explicitamente quando encontrava o cancelamento antes do lançamento. `x_7_roda_atual.sh:54`.

**Correção mínima.** Garantir limpeza recuperável dos worktrees cancelados, respeitando a proibição de lançar outro container do job depois do cancelamento.

## As 12 decisões

| Decisão | Julgamento | Evidência |
|---|---|---|
| 1. Admissão por peso | Cumprida | Default 8, peso persistido antes do aceite e usado na admissão. `bin/pista.sh:311-322,358-412`. |
| 2. FIFO | Parcial | Ordem persistida e recuperação de abandonados funcionam, mas há condições de espera indefinida. `bin/pista.sh:295-322,389-412`. |
| 3. Reserva indivisível | Parcial | A verificação e a reserva estão sob a mesma trava. O lançamento inconclusivo ainda precisa de tratamento. `bin/pista_roda.sh:112-139`. |
| 4. Instalação e volta | Parcial | Fechamento, hashes e restauração implementados. B3 impede garantir drenagem. `bin/pista.sh:583-666`. |
| 5. Retenção | Parcial | Implementa 200 visíveis e consultas aos dois diretórios. A recuperação automática pode deixar cancelados em `runs` até outra operação arquivar. `bin/pista.sh:331-355,435-453,483-490`. |
| 6. Custo | Cumprida quanto a processos por entrada | A fila usa `.ativos` e as operações do histórico são feitas em Python. A latência continua comprometida por B2. `bin/pista.sh:114-125,311-322,331-355`. |
| 7. Protocolo | Parcial | Ping e estado preservam a gramática, mas B1 compromete o significado do recibo. `bin/pista.sh:414-453,483-490`. |
| 8. Cliente fora do pouso A | Cumprida | O selo chama `_rp_estima` real com as respostas novas. `bin/tests/test_pista_admissao.sh:494-521`. |
| 9. Porta e credenciais | Cumprida | Mesma lista de caracteres e verbos. `env_pista` permanece referenciado pelo caminho no host. `bin/pista.sh:477-523`, `bin/pista_roda.sh:129-136`. |
| 10. ID exclusivo | Cumprida | Busca sob exclusão em ambos os diretórios, com resolução de colisões. `bin/pista.sh:373-412`. |
| 11. Contrato no RELATO | Parcial | Registro efetivo, medição e certificação operacional [nao verificado]. |
| 12. Cancela | Parcial | Validação exata, SQL delimitado, marca pendente e repetição implementados. Restam B1, B4 e a incerteza de lançamento. `bin/pista.sh:223-306,498-521`. |

### Concorrência da reserva e da fila

Com `nproc` constante, pedidos pelo par novo e `.ativos` íntegro, não encontrei intercalamento que faça a soma dos **pesos reservados** ultrapassar a capacidade. A inclusão no índice, o cálculo da soma e a gravação de `inicio` estão serializados. `bin/pista.sh:114-125,311-322,373-412`, `bin/pista_roda.sh:112-116`.

A FIFO também impede ultrapassagem depois da publicação do pedido, inclusive na virada do ano. A prioridade usa `ordem`, independente da data sintética do ID. `bin/pista.sh:132-137,316-322,389-412`.

## FILA

### F1. Lançamento inconclusivo e cancelamento

O código grava `lancamento`, mas a recuperação jamais consulta essa marca. Depois de um timeout de `run -d`, duas consultas `ps` vazias bastam para publicar 130 e devolver a reserva. `bin/pista_roda.sh:127-139`, `bin/pista.sh:235-271`.

Se uma operação já recebida pelo daemon puder concluir posteriormente à morte do cliente Docker, existe uma janela para nascimento tardio do container. Esse comportamento do daemon instalado [nao verificado].

Correção mínima: comprovar a resolução definitiva do lançamento antes de confirmar cancelamento e devolver a reserva.

### F2. Progresso indefinido da fila

Um dono suspenso continua vivo e conserva sua posição. Docker inconclusivo conserva a reserva, conforme pedido. Um peso aceito quando havia mais núcleos também pode ficar indefinidamente na cabeça se `nproc` diminuir. `bin/pista.sh:72-85,295-322,375-376`.

Além disso, `nproc` não possui timeout e a preparação possui comandos sem prazo. `bin/pista.sh:168-175`, `bin/pista_roda.sh:37-91`.

Correção mínima: explicitar o tratamento de redução de capacidade e tornar identificáveis as operações que impedem progresso. Alteração real da capacidade nas pistas [nao verificado].

### F3. Retenção e consultas

A recuperação chamada por `ping` ou `espera` pode publicar 130 sem executar `arquiva`. Assim, o limite de retenção depende de uma operação posterior. `bin/pista.sh:295-308,435-453,483-490`.

A primeira varredura e ordenação do histórico também ocorrem integralmente sob `.admissao`. Os lotes de 32 limitam os renames, mas o selo não mede a duração da varredura. `bin/pista.sh:334-355`, `bin/tests/test_pista_admissao.sh:350-365`.

Correção mínima: garantir a retenção após recuperação e medir o tempo de exclusão durante a varredura inicial.

### F4. Consumidores atuais, responsabilidade do pouso B [nao verificado]

| Saída | Comportamento atual |
|---|---|
| Ping ampliado | Aceito pela expressão que extrai a data final. `bin/suite.sh:501-504`. |
| Estado novo | Aceita IDs de oito hexadecimais. Legado de sete ainda em voo torna a resposta ilegível. `bin/suite.sh:505-512`, `bin/pista.sh:98-99,423-430`. |
| `cancelado`, rc 130 | Faz três esperas, não encontra cabeçalho e sai como infra 71. `bin/suite.sh:688-744,410`. |
| Recibo verde válido | Passa pela coleta e pelas provas exigidas. `bin/suite.sh:779-797`, `bin/pista_certifica.sh:48-111`. |
| Vermelho real com provas | Retorna 1. `bin/suite.sh:799-802`. |
| Rc 71 com recibo | O pouso trata como infraestrutura. `bin/suite.sh:733-754,799-805`. |

O estado registra 130 como cancelado e omite esse job; o certificador exige identidade, rc 0 e OOM 0. Um cancelamento publicado pelo servidor novo não fornece prova verde ao cliente. `bin/pista.sh:325-328,444-447`, `bin/pista_certifica.sh:70-79`.

O leitor de impacto aceita somente 0 ou 1 no TSV. A adaptação do escritor desse registro [nao verificado]. `bin/suite_impacto_estado.py:43-56`.

Pelo censo fornecido, o disjuntor reconhece os comandos e os painéis interpretam o estado. O comportamento operacional desses consumidores [nao verificado].

Correção mínima no B: reconhecer explicitamente o cancelamento, consumir os pesos e o fechamento e preservar a validação do recibo.

### F5. Drenagem, identificação de processos e compatibilidade operacional

A busca reconhece:

- Bash antigo pelo argumento do script ou pelo descritor do inode substituído.
- `setsid` e `nohup` quando o caminho do executor aparece nos argumentos.
- `docker logs` pelo argumento `pista_<id>`.
- Filhos do executor pelo descritor de `roda.out` ou `.prepara`.

`bin/pista.sh:540-580`.

São duas observações seguidas e uma verificação final de `/proc`. Isso não constitui uma barreira atômica contra fork/exec. A possibilidade de algum produtor real escapar dessa identificação nas pistas [nao verificado]. `bin/pista.sh:583-610`.

Um container legado com rc já publicado que permaneça executando impede a conclusão da drenagem. A limpeza automática se recusa a removê-lo enquanto estiver vivo. `bin/pista.sh:239-240,595-610`.

Na volta, todas as colisões são verificadas antes dos primeiros renames. A movimentação ocorre sob a trava e o servidor antigo entra por último. **A restauração em si preserva o histórico.** `bin/pista.sh:656-666`. Pedidos posteriores pelo servidor antigo voltam a usar seu `mkdir -p`, com o risco de colisão original. `x_6_servidor_atual.sh:24-27`.

Correção mínima: validar a barreira com os produtores reais do par legado e tratar explicitamente containers terminais remanescentes.

### F6. Fragilidades do selo

| Fragilidade | Referência |
|---|---|
| Asserções negativas podem passar porque o executor concorrente ainda não tentou admitir | `bin/tests/test_pista_admissao.sh:209-211,235-237,252-254,415-416` |
| `wchan` contendo `sleep` pode indicar espera pela própria trava, antes de resolver o caminho do recibo | `bin/tests/test_pista_admissao.sh:392-399`, `bin/pista.sh:41-51,435-438` |
| Timeout de Docker de 2 s, prazo de `ate` de 8 s e comunicações de 5 s podem oscilar sob carga | `bin/tests/test_pista_admissao.sh:139-140,195-201,398` |
| O Docker falso sempre devolve suíte verde e o helper de remoção é vazio | `bin/tests/test_pista_admissao.sh:98-110` |
| O predecessor falso não reproduz `nohup`, as travas nem a limpeza Docker do predecessor real | `bin/tests/test_pista_admissao.sh:525-565`, `x_6_servidor_atual.sh:26`, `x_7_roda_atual.sh:25-35,65-73` |
| A limpeza do selo usa PID numérico após ler `HOME`; há janela de reciclagem de PID e falta comprovação de propriedade do processo | `bin/tests/test_pista_admissao.sh:177-191` |

Correção mínima: eventos determinísticos para as intercaladas, casos de vermelho e timeout por etapa, predecessor fiel nos pontos críticos e encerramento por identidade estável do processo.

Execução efetiva dos REDs e mutantes [nao verificado].

### F7. Auditoria e entrega documental

A maior parte das chamadas a `cancela` registra usuário, origem, horário, ID e medidas. Entretanto, a publicação terminal precede o registro de auditoria. Uma morte entre essas operações pode deixar apenas o cancelamento registrado no recibo. `bin/pista.sh:270-292`.

O usuário registrado vem de `getpass.getuser()`. A identificação individual do solicitante SSH [nao verificado]. `bin/pista.sh:501-517`.

No x_8 fornecido, os blocos diff dos mutantes não aparecem após o título correspondente. Sua presença no `r.md` efetivo, o RELATO, as medições completas e a certificação [nao verificado].

Correção mínima: fechar a evidência de auditoria e entregar os seis mutantes aplicáveis, com os resultados exigidos pelo pedido.

## Comparação com o par atual

| Aspecto | Resultado |
|---|---|
| Variáveis do container, CPU, memória de 6 GB, rede, montagens e argumentos Django | Preservados. `x_7_roda_atual.sh:58-63`, `bin/pista_roda.sh:128-137`. |
| Shm e ulimits | Ambos usam os padrões do Docker. `x_7_roda_atual.sh:58-63`, `bin/pista_roda.sh:128-137`. |
| Imagem | Melhora de identidade, executando por ID capturado sob `.prepara`. `x_7_roda_atual.sh:57-62`, `bin/pista_roda.sh:81-85,136`. |
| Log | Passa de stdout/stderr anexados ao `docker run` para `docker logs -f`. Driver e eventual truncamento nas pistas [nao verificado]. `x_7_roda_atual.sh:58-64`, `bin/pista_roda.sh:128-145`. |
| Diagnóstico de lançamento | O erro detalhado do `docker run` deixa de aparecer no log; fica a mensagem genérica de lançamento inconclusivo. `bin/pista_roda.sh:137-140,172-176`. |
| SHA de sete caracteres | O predecessor aceitava novos pedidos de sete; o novo exige oito, atendendo ao formato sha8. Consultas a IDs antigos de sete permanecem válidas. `x_6_servidor_atual.sh:13-14`, `bin/pista.sh:31,88-95,358-361`. |

## Bancos e compatibilidade do arquivo duplo

O SQL delimita o nome principal e os clones numéricos por igualdade ou expressão ancorada. Um ID de sete caracteres também não alcança o ID de oito que tenha aquele prefixo. O código usa `POSTGRES_USER` dentro de `pista_db`, sem senha no texto. Autenticação efetiva e suporte PostgreSQL a `DROP DATABASE ... WITH (FORCE)` [nao verificado]. `bin/pista.sh:31,88-95,253-266`, `app/config/settings/ci.py:17`.

A forma shell/Python é compatível por inspeção com execução direta, chamada pelo Bash e carregamento por `runpy`. A seleção do HOME e de `SSH_ORIGINAL_COMMAND` segue o contrato do predecessor. Os recursos de linguagem e biblioteca empregados são compatíveis com Python 3.9. `bin/pista.sh:1-7,24-31,566-574,668-688`, `bin/pista_roda.sh:1-7,20-30`.

A configuração efetiva do comando forçado SSH, o HOME e a versão instalada de Python nas duas pistas [nao verificado].

**Veredito do pouso A: bloqueado pelos quatro achados acima.** Revisão exclusivamente por leitura. Execução dos selos, Docker e consultas às pistas [nao verificado]. [nao verificado]

## 18/12 21:39 · sessao 8745206e5a2c · LIMPEZA-3-ORIGEM-1212-2010 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suite e RED, opus final com APROVA-DIFF | onde: bin/tests/test_copias_por_obra.sh:140

Relatório completo em [r.md](/tmp/tmp.WUhvXlMqDh/r.md).

## Cura entregue

- **B1:** ressalva literal conforme a decisão, distinguindo rc 2, rc 3 e LEASE_PERDIDA. Linha 75 preservada. `.claude/skills/raias-e-pouso/SKILL.md:74-76`.
- **B2:** função `linhas_vigentes` removida, leitura crua da seção, proibição das marcações e cinco mordidas acrescentadas. `bin/tests/test_copias_por_obra.sh:15-49`, `:115-137`.
- **Referência:** somente o hash da linha 76 foi substituído. O composto contém 882 linhas, zero faltantes e zero excedentes. `bin/tests/claude_md_linhas.ref:312`.

## RED observado

| Estado | Juiz | RC |
|---|---|---:|
| `<pre>` de x_1 | Base | 0 — defeito |
| `<pre>` de x_1 | Novo | 3 |
| Ressalva antiga de B1 | Novo | 3 |

Evidência em [r.md](/tmp/tmp.WUhvXlMqDh/r.md:11).

**Mutante do selo:** retirada integral da guarda de marcação em `bin/tests/test_copias_por_obra.sh:28-33`. As cinco mordidas novas acusaram `deu verde` e o selo mutante terminou com rc 1.

## Execução dos selos

| Selo | RC | Mordidas vermelhas |
|---|---:|---:|
| `test_copias_por_obra.sh` | 0 | 13/13 |
| `test_claude_md_regras_preservadas.sh` | 0 | 8/8 |

As saídas de cada mordida e o aviso `Broken pipe` do segundo selo estão registrados em [r.md](/tmp/tmp.WUhvXlMqDh/r.md:35).

HEAD permanece na base solicitada, com apenas os três arquivos autorizados modificados. Conferência registrada em [r.md](/tmp/tmp.WUhvXlMqDh/r.md:68).

**Pendentes:** suite integral, certificação pelo Code, opus final e efeitos em produção [nao verificado]. [nao verificado]

## 18/12 21:38 · sessao 04ee604074a9 · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: vermelho | proximo: reduzir escopo pela opcao C e certificar a guarda no escritor | onde: app/ponto/services/fechamento.py:2399

## 1. O dano e o ponto da cura

O dano é a alteração do `FechamentoMensal` de competência guardada por uma escrita genérica. Inclui os carimbos, mesmo quando os valores monetários permanecem iguais. O PRONTO exige preservar o gravado, admitir exclusivamente a REGEN nominal e demonstrar estabilidade do hash da 09 após editar um vínculo. `app/docs/BACKLOG.md:1533`

O caminho que originou a obra é:

`EscalaColaborador.save()` → sinal → `invalidar_previsto` → atualização de `previsto_em` e `atualizado_em`. `app/escala/signals.py:138-150`, `app/ponto/services/fechamento.py:2065-2079`

O menor ponto de controle é a autoridade de escrita do mensal, em `ponto/services/fechamento.py`. Sua exclusividade já possui selo estrutural. A guarda deve alcançar cada operação de escrita dessa autoridade. `app/ponto/services/fechamento.py:1626`, `app/folha/tests/test_chokepoint_folha_gate.py:72`

O predicado existente combina duas condições:

- A competência está cadastrada em `GUARDA_COMPETENCIA`. `app/ponto/services/fechamento.py:39`
- A empresa possui exportação vigente naquela competência, segundo K6. `app/ponto/services/fechamento.py:1978-1991`, `app/folha/export.py:700-705`

A c14 condiciona a aquisição de Empresa e Colaborador ao fato de chegar ao helper, independentemente da competência que será escrita. Isso amplia o alcance da obra para atos que podem sequer alterar um mensal. `app/ponto/services/fechamento.py:2373-2420`

Essa ampliação excede o PRONTO literal. `app/docs/BACKLOG.md:1533`, `CLAUDE.md:31-32`

## 2. Comparação das três saídas

### A — Continuar subindo a trava de Empresa

O censo das portas relacionadas aos erros fornecidos é o seguinte. A presença na lista identifica um caminho afetado. A necessidade de alterar cada borda em produção depende de onde começa sua transação real.

| Família | Portas |
|---|---|
| Resposta | `app/api/views.py:2634`, `app/chamados/views.py:1316`, `app/chamados/services/disputa_emissao.py:1750,1777` |
| Validação | `app/chamados/services/validacao.py:761,1205`, `app/chamados/views.py:535`, `app/chamados/views_cobrar.py:218`, `app/chamados/services/acoes_disputa.py:440`, `app/chamados/services/declaracao_texto.py:747`, `app/api/foto_recebida.py:96` |
| Materialização | `app/chamados/services/materializacao.py:2498`, `app/chamados/services/fio.py:876`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:235` |
| Mensal e TXT | `app/ponto/views.py:1318,1323,1448,1527`, `app/folha/views.py:222`, `app/ponto/services/fechamento.py:1848` |
| Ausência | `app/ponto/services/ausencia.py:77,433,727,1150,1198`, `app/api/views.py:3125`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:139` |
| Férias | `app/ferias/models.py:394,449`, `app/ferias/services.py:580` |
| Cadastro | `app/colaboradores/services/vinculo.py:56,437`, `app/colaboradores/views.py:1518`, `app/escala/services/cadastro_tipo.py:158` |

Há uma distinção importante nos 194 erros. A resposta do app e da web passa por um núcleo cujo atomic termina antes da materialização da ausência. Um atomic exterior pode conservar as travas anteriores. Os testes do app apresentados usam `TestCase`, assim como os testes de geração do TXT. A falha isolada de cada uma dessas portas HTTP em produção permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:1635-1750`, `app/api/tests/test_falta_na_resposta.py:9`, `app/folha/tests/test_sm1_monster_export.py:53`

O TXT já trava Empresa antes de chamar a aprovação. Aprovar fechamento também já possui atomic e aquisição na entrada. Acrescentar outra chamada a esses dois lugares, por si só, não explica nem resolve o vermelho. `app/folha/views.py:104,135,222`, `app/ponto/views.py:1281,1318`

**Risco de A:** ampliar sucessivamente a primeira aquisição até encontrar todos os chamadores compostos. A completude transitiva dessa ampliação permanece [nao verificado].

### B — O helper adquirir Empresa e depois Colaborador

Essa implementação já existe quando o helper entra sem Colaborador previamente travado. Ele ordena Empresas por PK, adquire-as, adquire Colaboradores por PK e reconfere o universo. Quando encontra Colaborador travado, exige a precedência da Empresa. `app/ponto/services/fechamento.py:2393-2420`

Retirar apenas essa exigência cria os seguintes pares de inversão:

| Caminho que já possui dono | Caminho concorrente |
|---|---|
| Foto tardia: Colaborador → validação → Empresa. `app/api/foto_recebida.py:92-96`, `app/chamados/services/validacao.py:761` | TXT: Empresa → aprovação → Colaborador. `app/folha/views.py:135,222`, `app/ponto/services/fechamento.py:1644` |
| Backfill interno: Colaborador/Pergunta → materialização → Empresa. `app/chamados/management/commands/backfill_fio_morto_e4b.py:229,235`, `app/chamados/services/materializacao.py:2498` | Entrega ou REGEN: Empresa → Colaborador. `app/ponto/portas/regen_exportada.py:148-157` |
| Agendamento já salvo → espelhamento → Empresa. `app/ferias/models.py:444-449` | Cancelamento: Empresa → Colaborador → Agendamento. `app/ferias/services.py:675-677,650-655` |
| Vínculo já salvo → sinal → Empresa. `app/escala/signals.py:138-150` | Plano de folgas: Empresa → Colaborador → vínculo. `app/escala/views_plano_folgas.py:119-123` |

São ciclos possíveis derivados da ordem do código. Deadlock efetivamente ocorrido [nao verificado].

O backfill também possui uma entrada de produção que já adquire Empresa antes dos executáveis. Esse protocolo deve ser considerado ao reproduzir a corrida. `app/chamados/management/commands/backfill_fio_morto_e4b.py:467-475`

B, portanto, exigiria corrigir as bordas de A nos caminhos que já possuem dono.

### C — Guardar o mensal no escritor

A aquisição de Empresa fica restrita aos protocolos que efetivamente necessitam dela. A escrita genérica do mensal consulta a guarda na sua própria fronteira. `app/ponto/services/fechamento.py:1978-1991`, `app/docs/BACKLOG.md:1533`

**C precisa resolver a corrida com a primeira entrega.** Uma competência cadastrada pode estar livre no início do ato e tornar-se guardada antes do `UPDATE`. Consultar K6 antecipadamente e remover a sincronização permitiria essa janela. `app/folha/views.py:135,280`, `app/folha/management/commands/regerar_txt_dominio.py:67,123`

Minha decisão técnica para C é aproveitar a trava existente de Colaborador como ponto de sincronização dos escritores de mensais existentes com a entrega:

- Os invalidadores adquirem ou reaproveitam Colaborador, releem a autoridade e consultam K6 antes da escrita.
- O POST de TXT e o `--aplicar`, quando a chave está cadastrada na guarda, adquirem Empresa e depois os Colaboradores dos mensais alcançados pela entrega, antes da leitura que fundamenta a entrega.
- O nascimento de mensal na chave cadastrada conserva a proteção Empresa → Colaborador do recálculo.
- Transferência intencional e alteração do corte devem participar desse protocolo, estabilizando respectivamente a FK e a autoridade de competência.

É um desenho proposto, ainda [nao verificado], derivado dos mecanismos existentes em `app/ponto/services/fechamento.py:1106-1135,1198,2373-2420`, `app/folha/views.py:135`, `app/colaboradores/services/estrutura.py:18-26`, `app/colaboradores/views.py:1518-1530`.

Esse desenho permite preservar a invalidação síncrona. Adiar genericamente a invalidação para `on_commit` criaria uma janela entre a gravação do fato e a invalidação. O cartório já conhece adiamento para sua lavra específica, cujo contrato deve ser preservado. `app/ponto/services/cartorio.py:2421-2435`, `app/ponto/services/fechamento.py:2100-2134`

### Custo e proteção

| Opção | Resposta do colaborador e batida | Proteção restante |
|---|---|---|
| A | Serializa escritores de uma mesma Empresa, inclusive materializações de competências livres. Se a aquisição subir à batida, a espera antecede o fato. `app/folha/export.py:599-618`, `app/ponto/registro_batida.py:226-235` | Depende da cobertura integral das bordas. |
| B | Mesma contenção de Empresa, acrescentando possibilidade de inversão quando já existe dono. `app/ponto/services/fechamento.py:2399-2412` | Ordem segura somente nas entradas sem dono prévio. |
| C | Mantém a granularidade por Colaborador nas portas genéricas. Concentra a aquisição adicional na entrega da chave cadastrada e nos protocolos específicos de cadastro. Desenho [nao verificado]. | Protege o gravado guardado. Competências livres continuam sujeitas à atualização online da L-113. `app/docs/LEIS.md:160-161` |

A batida atualmente grava o fato e agenda a lavra mensal posterior ao commit. A espera do callback ainda pode interferir no tempo da resposta. Latência, volume de espera e efeito de A/B/C em produção [nao verificado]. `app/ponto/registro_batida.py:226-235,267-277`, `app/ponto/services/fechamento.py:2312,2341-2348,2432-2439`

## 3. Decisão pela lei escrita

**DECIDIDO PELA LEI COMP11-SEM-TRAVA-1712-1845 + L-007 + LEI-AKITA 9: C** | contestavel

A lei já estabelece o alcance:

- O corte determina recálculo das competências abertas sem trava nova e conserva a proteção da 09. `app/docs/CORTES.md:725`
- A L-113 vence fora da guarda cadastrada. `app/docs/LEIS.md:160-161`
- A L-007 determina escritor canônico e exceção pela porta própria. `app/docs/LEIS.md:65`
- A L-081 manda aplicar a cura mais restritiva ao bug provado. Seu universo continua subordinado ao escopo literal do aval. `app/docs/LEIS.md:110`, `CLAUDE.md:31-32`
- O PRONTO nomeia a escrita do mensal guardado e a REGEN. `app/docs/BACKLOG.md:1533`

A restrição deve incidir sobre a escrita proibida do mensal. O protocolo preciso de sincronização é decisão técnica, conforme a PARADA E AUTONOMIA. `CLAUDE.md:193-218`

Também deve sobreviver a proteção da batida da L-030, respeitadas suas recusas já existentes. `app/docs/LEIS.md:78`

## 4. Triagem das 68 ocorrências restantes

A cópia disponível não contém histórico Git. A identidade do HEAD e a presença de qualquer vermelho na base `5f5967071` ficam [nao verificado].

| Classe do dado fornecido | Triagem |
|---|---|
| **30 ImportError `unknown location`** | **Dublês envelhecidos.** O módulo sintético de fechamento não fornece o helper novo importado pela produção. `app/ponto/tests/test_resolver_passa_na_frente.py:201-210`, `app/ponto/tests/test_resolver_f1a.py:64-66,140-142`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:15-20`, `app/ponto/tests/test_resolver_f1a_grade.py:177-188`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1017-1020` |
| 5 RuntimeError de dias recusados | Provável dublê envelhecido. Backfill instala módulo sem o helper; a materialização passou a importá-lo, e o command agrega os dias recusados. Exceção interna [nao verificado]. `app/chamados/tests/test_e4_backfill_porta_c3.py:325-330,468-473`, `app/chamados/services/materializacao.py:2498`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:663` |
| 4 `N != N` | Cobrança/contadores exigem diagnóstico. Cartório pode adiar a lavra conforme a ordem das travas. Causa individual e base [nao verificado]. `app/ponto/tests/test_furo_cobranca_morta_reabre.py:83-95`, `app/ponto/tests/test_furo_parcial_sem_cobranca.py:227-236`, `app/ponto/services/cartorio.py:2422-2447` |
| 3 `cannot pickle 'module' object` | Candidato a efeito dos dublês de módulo no grupo sem banco, com subtests. Mecanismo da falha de serialização [nao verificado]. `app/ponto/tests/test_resolver_passa_na_frente.py:106-115,201-210`, `app/ponto/tests/test_resolver_f1a.py:291-306` |
| 3 `Lists differ [(N,N)]` | **Fixture envelhecida.** Simula transferência usando `salvar_inteiro(...,'posto')`, sem assinalar a intenção de mudar Empresa. O novo serviço preserva a FK vigente. `app/ponto/tests/test_materializar_turnos.py:113-127`, `app/colaboradores/services/colaborador.py:152-166` |
| 2 `('empresa', N) is not in list` | Fixture de ordem envelhecida. A criação de EC passou a adquirir Empresa via sinal antes da instalação do espião. `app/ponto/tests/test_feriado_guarda_c11n.py:30-33,100-132`, `app/escala/signals.py:138-150` |
| 2 NameError do helper | **Dublê envelhecido.** O teste extrai isoladamente por AST `reabrir_periodo`, sem seu novo auxiliar global. `app/chamados/tests/test_e4b_c4v14_memoria.py:80-87`, `app/ponto/services/fechamento.py:1848` |
| 2 `a porta ainda não leu a irmã` | Teste envelhecido pelo deslocamento da primeira trava para antes da eleição. Recolocar a barreira na janela real da eleição/reconferência e conservar a propriedade adversarial. `app/chamados/tests/test_e4c_f5_validacao_plantio.py:112-141`, `app/chamados/services/validacao.py:757-764` |
| 1 IntegrityError do hash PDF | Colisão demonstrada pelo dado. Existe conflito entre duas gerações exigidas pelo teste e a unicidade do hash. Presença na base [nao verificado]. `app/relatorios/tests_pdf_chamados.py:77-97`, `app/relatorios/pdf_base.py:146-173`, `app/relatorios/models.py:32-38` |
| 1 `'desligado' not found` | **Defeito de produção da obra.** A transferência relê um dono já desligado e prossegue. A guarda do serviço admite o valor que já está desligado. `app/colaboradores/views.py:1518-1535`, `app/colaboradores/services/colaborador.py:62-69`, `app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:71-85` |
| 1 ordem `[colab]` versus `[txt, empresa]` | Fixture de ordem envelhecida pela aquisição antecipada no sinal. `app/ponto/tests/test_feriado_guarda_c11n.py:100-132`, `app/ponto/services/fechamento.py:2071` |
| 1 ordem `[empresa,colab]` versus `[txt,empresa]` | Mesma família. Preservar a prova das duas precedências reais. `app/ponto/tests/test_feriado_guarda_c11n.py:100-132` |
| 1 `resolvido` — dia inteiro | Candidato a regressão da lavra/reabertura ou fixture temporal. Causa [nao verificado]. `app/ponto/tests/test_furo_cobranca_morta_reabre.py:48-65`, `app/ponto/services/cartorio.py:2422-2447` |
| 1 `resolvido` — dia trancado | Mesma investigação, especialmente piso de emissão e adiamento. `app/ponto/tests/test_furo_cobranca_morta_reabre.py:83-95`, `app/ponto/services/cartorio.py:324,380` |
| 1 `pendente != aprovada` | Possível defeito de produção por rollback da aprovação em cascata. O erro interno e o relógio da fixture precisam ser identificados [nao verificado]. `app/ponto/services/justificativa.py:170-249`, `app/ponto/tests/test_justificativa_caracterizacao.py:139-161` |
| 1 FakeDatetime não avançou | Candidato a fixture de relógio congelado. O escritor usa `timezone.now()` e o teste exige avanço estrito. `app/ponto/services/fechamento.py:2128`, `app/ponto/tests/test_o48p6_projecao_carimbada.py:113-129`, `app/core/runner_quarentena.py:98-105` |
| 1 vigia de plantio em folga | Causa [nao verificado]. O teste constrói turno e escala; o vigia consulta os respectivos juízes. `app/ponto/tests/test_vigia_plantio_overnight.py:10-42`, `app/ponto/management/commands/vigia_plantio_overnight.py:38-55` |
| 1 cada geração deixa sua linha | Candidato a fixture temporal. A view pode recusar a data final antes da geração. `app/relatorios/tests/test_cauda_trilha_do_cartao.py:59-66`, `app/relatorios/services.py:40-46`, `app/relatorios/views.py:1231-1253` |
| 1 fantasma segurou dedup | Fixture ambiental provável, PID fixo e relógio. `app/relatorios/tests/test_selo_job_lote_espelho.py:287-315`, `app/relatorios/models.py:149-172` |
| 1 `gerando != erro` | Mesma família. O juiz verifica carência e existência do processo. PID e relógio efetivos [nao verificado]. `app/relatorios/models.py:149-172`, `app/relatorios/services/lote_espelho.py:66-100` |
| 1 texto da guarda de paridade | Teste envelhecido pelo deslocamento da trava anterior à eleição. Conferir a recusa e o persistido com a janela corrigida. `app/chamados/tests/test_e4c_f5_plantio_concorrente.py:136-171`, `app/chamados/services/materializacao.py:2498` |
| 1 atomicidade Plano de Folgas | Fixture acoplada à profundidade de savepoint. O helper introduz atomic próprio. A ordem efetiva das tabelas no erro raspado [nao verificado]. `app/escala/tests/test_atomicidade_plano_folgas.py:23-45`, `app/ponto/services/fechamento.py:2396` |
| 1 `DoesNotExist not raised` | **Defeito de produção.** A view refresca a linha e pode transformar a competência da intenção original na competência nova. É o saldo B8 com dono próprio. `app/ponto/views.py:1526-1542`, `app/ponto/services/fechamento.py:1676-1699`, `app/ponto/tests/test_recalculo_apaga_aprovacao.py:343-353`, `app/docs/BACKLOG.md:1533` |
| 2 erros do diagrama | Artefato/selo desatualizado. As duas propriedades são verificadas pelo teste. Arestas específicas divergentes e situação na base [nao verificado]. `app/core/tests/test_selo_diagrama_do_codigo.py:44-47,85-99` |

**Tratamento especial de `resolvido`, `aprovada` e `gerando`:** repetir o recorte com o mesmo relógio e configuração da inteira, inclusive na base. Um congelamento anterior a setembro é uma hipótese capaz de afetar simultaneamente cobrança, carência do job e filtro de relatório. O dado raspado não permite confirmar essa hipótese. `app/ponto/services/cartorio.py:324,380`, `app/relatorios/models.py:163`, `app/relatorios/services.py:40-46`

O cabeçalho agrupado de x_1 discrimina 67 ocorrências fora de `EntregaNaoTravada`. A segunda falha do diagrama aparece no detalhamento. As duas falhas de pendências cadastrais presentes em x_2 também precisam ser conciliadas com os agrupamentos genéricos. A atribuição individual fica [nao verificado]. `app/relatorios/tests/test_pend_cadastro_juiz.py:44-62`

## 5. Brief da volta c15

**PAPEL:** construir  
**OBRA:** PREVISTO-ZERADO-SEM-GUARDA  
**BASE:** c14 fornecida, identidade do hash [nao verificado].  
**MAO UNICA. PRONTO:** somente REGEN nominal escreve mensal guardado, com RED e mutante, hash da 09 preservado após edição real de vínculo. `app/docs/BACKLOG.md:1533`

### CENSO FECHADO

`leitores:`

- Guarda, K6 e vigência do TXT. `app/ponto/services/fechamento.py:1913-1991`, `app/folha/export.py:668-705`, `app/folha/models.py:203-230`
- Prontidão do previsto, lista e simulador. `app/folha/export.py:1221`, `app/ponto/services/fechamento_lista.py:97`, `app/folha/management/commands/simular_folha.py:87`
- Vencimento do derivado e teto da ausência aberta. `app/ponto/services/fechamento.py:2173,2199`, `app/ponto/services/ausencia.py:177`, `app/ponto/management/commands/projecoes_vencidas.py:64`
- Fotografia, retrato, hashes e conferência da REGEN. `app/chamados/services/foto_e4b.py:301`, `app/folha/retrato_folha.py:1480`, `app/ponto/management/commands/lavrar_dias_pagos.py:68-79`, `app/ponto/portas/regen_exportada.py:158-184`

`escritores:`

| Operação | Fonte |
|---|---|
| Recálculo, nascimento e atualização | `app/ponto/services/fechamento.py:1192,1198,1397,1417-1447` |
| Aprovação individual e lote | `app/ponto/services/fechamento.py:1657,1670` |
| Reabertura individual, lote e período | `app/ponto/services/fechamento.py:1702,1712,1841` |
| REGEN nominal | `app/ponto/services/fechamento.py:1726-1743` |
| Restauração genérica | `app/ponto/services/fechamento.py:1746-1797` |
| Invalidação do previsto e derivado | `app/ponto/services/fechamento.py:2065,2082` |
| Exclusão restrita a ensaio | `app/ponto/services/fechamento.py:2240`, `app/ponto/management/commands/zerar_dados_operacionais.py:92-94` |
| Alteração da vigência consumida por K6 | `app/folha/views.py:280`, `app/folha/management/commands/regerar_txt_dominio.py:123-127`, `app/folha/models.py:143,174` |

**Universo fechado de revisão da exigência introduzida pelo helper — 55 chamadas diretas de produção.** A lista serve para A, B e C. Em B muda-se o comportamento transitivo de todas. Em C retiram-se as aquisições genéricas e preservam-se as justificadas pelo protocolo específico.

| Arquivo | Chamadas |
|---|---|
| `app/ponto/services/fechamento.py` | 1644, 1681, 1717, 1848, 2071, 2111 |
| `app/ponto/views.py` | 1318, 1323, 1448, 1490, 1527, 2680 |
| `app/ponto/portas/celula.py` | 128 |
| `app/ponto/services/ausencia.py` | 77, 1914 |
| `app/ponto/serv

[truncado em 20000 de 28166 caracteres]

_4562 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
