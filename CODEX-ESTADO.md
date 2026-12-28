# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 00:01** · publicado em **28/12/2026 00:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 00:01 · sessao 9b8ef86b053c · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: seguir com a chave das contas | onde: app/docs/BACKLOG.md:2950
ITENS: (1) verde | (2) verde | (3) verde | quarta gravação verde — x_1_aval.txt:1 [nao verificado]

**DIVERGENCIA**

Nenhuma. A divergência da primeira conferência foi corrigida. app/docs/BACKLOG.md:3093 (x_6).

**OBSERVACAO**

1. O acerto acrescentou somente os negritos em `**REGISTRADA**`. O juiz fornecido no x_6 confirma `RELATORIOS-UI anda: False`. bin/hook_stop_fila1.py:103-105,188,288-309.
2. As outras três linhas do BACKLOG coincidem integralmente com a cópia. app/docs/BACKLOG.md:2950,3029,3090.
3. RELATORIOS-UI registrada fielmente, com as três validações, desenho e aval posterior. app/docs/BACKLOG.md:3093.
4. ESMERIL preserva a medida em leitura, por tipo, e o retorno ao Ronald antes do desenho. app/docs/BACKLOG.md:3029.
5. HAIKU preserva as 50 perguntas e a regra anterior para perguntas externas que não chegarem. app/docs/BACKLOG.md:3090, app/docs/CORTES.md:2904.
6. A quarta gravação está corretamente identificada na linha 221, chamada pela validação de folga contestada. app/chamados/services/validacao.py:598, app/ponto/services/declarar_dia.py:221.
7. Preservados a chave primeiro, o teto de uma volta e a ordem das fatias. app/docs/BACKLOG.md:2950.
8. PROMPTS e RELATO permanecem idênticos à cópia. Nenhum dos três registros autoriza construção ou altera a ordem. app/docs/PROMPTS.md:4529-4530, app/docs/RELATO.md:26370-26372.
9. **Obra presa pelo aval:** somente RELATORIOS-UI. A medida da ESMERIL tem condição própria. Nenhuma obra em andamento recebe nova trava de ordem. app/docs/BACKLOG.md:3093,3029,3090,2950. Eventuais despachos indevidos e alterações fora do recorte [nao verificado].

## 28/12 00:00 · sessao 3cbcf205cf60 · - · - · origem=Ronald (tmux)

### C. Juiz

Proposta de assinatura pura `situacao_da_cobertura(ordem, *, agora, batidas)` com batidas agrupadas previamente por `ordem_substituicao_id`. O FK, o posto efetivo, GPS e horário estão disponíveis em `app/ponto/models.py:28-30,56-58,87-105`. A carga para todas as ordens usa duas consultas, uma para ordens com posto e outra para batidas apuráveis. O juiz não consulta o banco. `batidas_apuraveis` aceita alimentação em memória e exclui retratadas (`app/ponto/turnos.py:2997-3028`).

Tabela proposta, ainda sem implementação [nao verificado]:

| Estado | Condição |
|---|---|
| cancelada | Ato de cancelamento gravado |
| terminou | Cobertura passada declarada ou chegada seguida de saída final |
| chegou | Entrada válida no posto, sem saída final |
| nao veio | Fim atingido sem chegada válida |
| atrasada | Hora combinada atingida, sem chegada, antes do fim |
| a caminho | Próxima da hora combinada, sem chegada |
| marcada | Horário futuro anterior à janela de aproximação |

A borda da aproximação e o caso de chegada sem saída depois do fim não estão definidos no código existente [nao verificado]. O aval define os sete estados e a folga de duas horas para **ligar batida**. A folga existente está em `app/ponto/services/cobertura.py:217`.

GPS e posto: `posto_efetivo` é carimbado pela ordem antes de se validar a localização (`app/ponto/services/triagem_batida.py:697-702`). Logo, ele sozinho não comprova presença. Reutilizar `tem_gps`, `classificar_posicao` e `raio_do_posto`, preservando aviso para outro posto e GPS ausente (`app/ponto/services/geofence.py:95-145,199,254-330`). O aval não define se uma batida sem GPS conta como chegada [nao verificado].

Bordas: chegada antecipada/tardia fica ligada pela janela ±2h; hora combinada separada de início; saída de intervalo não termina; janela datetime cruza meia-noite; cancelamento antes da chegada pode ocorrer depois do início; duas ordens próximas exigem distância temporal e desempate estável. `app/ponto/models.py:30,1113-1114,1150-1153`, `app/escala/servico_jornada.py:69-95`. Métrica da distância e desempate são definição técnica [nao verificado].

### D. Banco

As duas `UniqueConstraint` atuais sobre posto e substituto filtram `designada, em_curso`, sem olhar datas (`app/ponto/models.py:1169-1179`). CargaSemanal usa `ExclusionConstraint`, range temporal mais `numrange(Cast(FK, DecimalField), Cast(FK, DecimalField),'[]')`, ambos com operador `OVERLAPS`. GiST nativo, sem extensão (`app/core/models.py:229-249`, `app/core/migrations/0018_carga_semanal.py:77-96`).

Aplicar duas exclusões temporalmente semiabertas `[inicio,fim)`, uma por titular e outra por substituto. A lista atual já usa `data_inicio__lt=fim, data_fim__gt=inicio` (`app/ponto/utils.py:223-227`). A declarada passada `concluida` fica fora (`app/ponto/services/cobertura.py:296-301`). A migration deve pré-verificar períodos inválidos e pares que conflitam, inserir hora combinada inicializada com `data_inicio`, remover as antigas constraints e adicionar as novas. Definir tratamento reversível de `em_curso` legado, sem perder informação. Rollback após novas ordens pode violar as antigas únicas, deve recusar em transação indicando IDs, sem destruir atos. Implementação e dados ainda [nao verificado].

O teste de molde captura `IntegrityError.__cause__.diag.constraint_name` mesmo fora da porta (`app/core/tests/test_carga_semanal.py:221-236`). Repetir para dois titulares, dois substitutos, concorrência e fronteira contígua.

### G. Conferência

O código reutilizável é o da permuta recíproca (`app/ponto/portas/celula.py`), não apenas a porta simples.

- `INTERJORNADA_MINIMA`, 11h (:1018).
- `_turno_pos_permuta(colab_id,dia,cede,assume)` (:1021-1046), dia cedido removido, assumido recebe marcos do template, vizinhos leem DNA.
- `_trabalha_pos_permuta(colab_id,dia,cede,assume)` (:1049-1062) trabalho/folga/indeterminado.
- `_ausencias_vivas_da_permuta(lados)` (:1065-1081).
- `_sem_escala_da_permuta(colaborador,dias)` (:1110-1115).
- `motivos_que_barram_a_permuta(colab_a,d1,colab_b,d2)` (:1117-1130), empresa, datas distintas.
- `_barreiras_da_permuta(lados)` (:1133-1209), desligamento, vínculo, lavra, ausências, cedente, sobreposição, interjornada anterior/posterior e DSR.

Proposta: manter adaptadores e assinaturas atuais, abrir corpo comum puro de avaliação com `inicio`, `fim`, intervalos vizinhos e dias trabalhados. Cobertura inclui outras coberturas e DSR retorna aviso. Permuta continua suprimindo dia cedido, trabalhando dia assumido, exigindo cartas e lavra, e DSR continua recusa. Preservar mensagens e testes `app/ponto/tests/test_o10d_permuta_reciproca.py:392,403,411,649-679,793`. Os chamadores atuais são `app/ponto/services/troca_de_plantao.py:82,127`, `app/ponto/portas/celula.py:1363,1368,1454`.

Cadastro e descanso: usar `vinculo_do_dia` (`app/escala/alimentacao.py:262-298`), `eh_dia_trabalho(...,celulas=,folgas=,feriados=)` (`app/escala/models.py:1336-1363`), `marcos_turno(...,ec=,celulas=)` (`app/escala/servico_jornada.py:69-95`). A jornada/DSR pertence à data inicial pela L-085 (`app/docs/LEIS.md:119`). A guarda da permuta atual usa vizinhos de ±2 dias (`app/ponto/portas/celula.py:1174-1209`). Cobertura deve estender à janela inteira de cobertura, descanso e semana. Férias, afastamento e desligamento têm autoridades `app/ferias/services.py:49`, `app/ponto/turnos.py:2844-2860`, `app/colaboradores/services/desligamento.py:27-56`.

Lista atual descarta barrados e usa empresa `None` (`app/ponto/views.py:3283-3335`, `app/ponto/utils.py:161-232`). Gravação pergunta empresa do posto (`app/ponto/services/cobertura.py:86`).

Teto proposto: 2 consultas para posto/titular, 1 candidatos, 1 células, 1-2 vínculos, 1 folgas, 1 feriados, 1 férias, 1 ausências, 1 ordens, 1 histórico de posto. Total 11-12, independente de 5.000 pessoas [nao verificado]. Carregadores existentes em `app/escala/alimentacao.py:54,83,107-162`, `app/core/feriados.py:70,96,124`. Caso seja mantida conferência de turno aberto, usar lote `turnos_abertos_de` (`app/ponto/turnos.py:2359-2455`), até quatro consultas adicionais, evitando a derivação atual de E nas últimas 14h (`app/ponto/utils.py:204-214`).

Para a sonda de cadastro, `TipoEscala.carga_nominal()` já retorna motivos de cadastro incompleto, dias indefinidos, intermitente e horário inválido (`app/escala/models.py:1007-1058`). Complementar com autoridade do dia do vínculo. `defeito_folga_nao_definida` detecta o 6x1 sem folga cadastrada (`app/escala/models.py:1508-1520`). Atenção à igualdade entrada/saída: a geometria trata como 24h (`app/escala/servico_jornada.py:99-107`), a UI chama 00:00–00:00 flexível (`app/escala/tests/test_nome_canonico.py:68-71,97-102`) e o juiz de veto de cobrança chama toda igualdade degenerada (`app/escala/regua_defesa.py:16-34`). Não reutilizar este último como veto de cobertura com turno 24h legítimo. A distinção material por cadastro precisa ser conferida na sonda [nao verificado].

## 28/12 00:00 · sessao 5574283efbb8 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: verde | produto 6 de 12, teste 22 de 40 | proximo: Code executar RED, mutantes e suite | onde: app/colaboradores/admin.py:27

Construção concluída. Resultados dos testes e mutantes [nao verificado]. [nao verificado]

## Diff entregue

Contagem de linhas acrescentadas por `git diff --numstat`.

| Arquivo | Entram | Saem |
|---|---:|---:|
| [colaboradores/admin.py](app/colaboradores/admin.py:27) | 6 | 2 |
| [test_empresa_data_inicio_rescisao.py](app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:99) | 20 | 0 |
| [test_ferias_com_batida.py](app/folha/tests/test_ferias_com_batida.py:184) | 1 | 0 |
| [test_os6_fio_unico_sem_banco.py](app/folha/tests/test_os6_fio_unico_sem_banco.py:384) | 1 | 0 |

Os dois dublês reutilizam o mesmo `FechamentoMensal` simulado. O retrato também recebe a correção pelo cenário compartilhado (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:77-80`).

## Tabela RED

| Teste | Arquivo:linha | Resultado esperado | [nao verificado]
|---|---|---|
| `test_admin_cria_empresa_pela_porta` | `test_empresa_data_inicio_rescisao.py:99` | RED com M1, chamada ausente |
| `test_admin_nao_edita_inicio` | `test_empresa_data_inicio_rescisao.py:119` | Verde, guarda da edição | [nao verificado]
| `test_MORDE_nenhuma_escrita_de_satelite_fora_da_porta` | `test_chokepoint_cadastro_gate.py:52` | RED com M1, escrita fora da porta |
| `test_borda_da_competencia_recorta_presenca_civil_e_preserva_turno` (11) | `test_ferias_com_batida.py:207` | RED com M2 |
| Mesmo teste (12) | `test_ferias_com_batida.py:207` | RED com M2 | [nao verificado]
| `test_saida_retratada_no_primeiro_dia_de_ferias_nao_retem_txt` | `test_ferias_com_batida.py:198` | RED com M2 |
| `test_presenca_fisica_retem_txt_e_retrato_abre_o_turno_da_vespera` | `test_retrato_portas_ferias_com_batida.py:76` | RED com M2 |
| `test_RED_bloqueio_publica_os_fios_dos_turnos_do_export` | `test_os6_fio_unico_sem_banco.py:362` | RED com M3 |

Resultados efetivos de toda a tabela [nao verificado].

## Mutantes a plantar

**M1 — `app/colaboradores/admin.py:27`**

De:

```python
            campos = {campo.name: getattr(obj, campo.name) for campo in obj._meta.concrete_fields
                      if campo.name in form.cleaned_data}
            empresa = criar_empresa(ator=request.user, **campos)
            obj.pk = empresa.pk
            obj.refresh_from_db()
```

Para:

```python
            super().save_model(request, obj, form, change)
```

**M2 — `app/folha/tests/test_ferias_com_batida.py:184`**

De:

```python
    with patch.dict(sys.modules, mods), \
            patch.object(export, 'FechamentoMensal', mods['ponto.models'].FechamentoMensal), \
```

Para:

```python
    with patch.dict(sys.modules, mods), \
```

**M3 — `app/folha/tests/test_os6_fio_unico_sem_banco.py:384`**

De:

```python
        with patch.dict(sys.modules, mods), \
                patch.object(export, 'FechamentoMensal', mods['ponto.models'].FechamentoMensal), \
```

Para:

```python
        with patch.dict(sys.modules, mods), \
```

## Guarda

- Data de início pelo cadastro — `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:49`.
- Veredito da rescisão — `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:150`.
- TXT mensal — `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:181`.

Certificação das três guardas [nao verificado].

## 28/12 00:00 · sessao 9865b0f14251 · ESCOPO-POR-BASE · leitura · origem=Code

# ESCOPO-POR-BASE — dossiê da fatia dos quatro pontos

**Conclusão: duas guardas fecham as quatro gravações de escala pelo chamado.** Há um caminho adicional de declaração textual que exige cuidado para garantir a integridade do banco antes da recusa. (`app/chamados/views.py:457–479`, `app/chamados/services/validacao.py:516–626`, `app/chamados/services/declaracao_texto.py:700–747`).

**Há uma divergência de lei a resolver.** O verde solicitado para uma escrita do supervisor no próprio posto entra em conflito com o ESCOPO-SO-VE, que manda recusar toda edição desse perfil. O dossiê abaixo conserva a regra vigente. (`app/docs/CORTES.md:2841,2870`, `app/docs/LEIS.md:805`).

A sonda fornecida informa 0 de 745 contas com o perfil (`x_1_aval_item3.txt:2`). Contagem atual, hash conferido por Git, execução dos testes e impacto em produção [nao verificado]. [nao verificado]

## A. As portas

### 1. Aceitar folga pelo chamado

O ato é `aceitar_folga_limbo`, pelo POST `/chamados/local/<id>/`.

| Etapa | Caminho |
|---|---|
| Entrada | `app/config/urls.py:28` → `app/chamados/urls.py:16` → `app/chamados/views.py:382–460` |
| Serviço | `app/chamados/services/limbo_folgas.py:66–94` |
| Escritor | `app/escala/services/cadastro_tipo.py:389–488` |

Hoje exige login, gestor e autorização pelo departamento do chamado. Conta staff é considerada gestora. Conta sem departamento passa pela regra de compatibilidade. (`app/chamados/views.py:30–45,447–460`, `app/chamados/utils.py:49–72`).

O serviço verifica a sugestão de folga fixa, os dias e a existência do tipo. Grava a folga semanal do template, registra a decisão e encerra os LIMBO relacionados. A alteração do template alcança outros vínculos, inclusive vínculos encerrados com células futuras. (`app/chamados/services/limbo_folgas.py:66–94`, `app/escala/services/cadastro_tipo.py:470–486`).

### 2. Confirmar régua errada

O ato é `corroborar_regua`.

- **Chamado:** POST `/chamados/local/<id>/`, com as mesmas guardas anteriores. Busca o vínculo ativo da pessoa pelo tipo indicado no contexto do chamado. (`app/chamados/urls.py:16`, `app/chamados/views.py:465–471`).
- **Lista lateral:** POST `/escala/cadastro-x-realidade/regua/<pk>/corroborar/`. Exige login, POST, gestor e já recusa o supervisor recortado. (`app/escala/urls.py:15–16`, `app/escala/views.py:781–800`).

Ambas desembocam em `corroborar_regua`. O serviço verifica a existência do vínculo e se a régua já foi corroborada. Grava escore zero, dois dias de régua baixa e a trilha da decisão. (`app/escala/regua_defesa.py:648–676`).

### 3. Realocar vínculo

O ato é `realocar_regua`.

- **Chamado:** POST `/chamados/local/<id>/` → `realocar_para_destino`. O destino vem do contexto do chamado. (`app/chamados/views.py:476–479`, `app/escala/regua_defesa.py:324–334`).
- **Lista lateral:** POST `/escala/cadastro-x-realidade/regua/<pk>/realocar/`. A porta já recusa o recortado e usa o destino da lavra. (`app/escala/urls.py:17–18`, `app/escala/views.py:788–812`).
- **Proposta lateral:** POST `/escala/cadastro-x-realidade/regua/colab/<pk>/aplicar-proposta/`. Também recusa o recortado antes de executar a realocação. (`app/escala/urls.py:19–20`, `app/escala/views.py:830–849`).

O núcleo verifica se existe o destino e se permite realocação sem declaração de fase. Em seguida, `julgar_vinculo` verifica posto, vigência, piso, desligamento, fase e mudança efetiva. O escritor é `executar_vinculo`. (`app/escala/regua_defesa.py:283–320`, `app/colaboradores/services/vinculo.py:96–182,206–295`).

**Central, Resolver e fio para os três atos:** todos apresentam formulários que enviam ao POST do detalhe local. A Resolver usa a URL explícita do detalhe. O despachante próprio do fio não executa esses três verbos. (`app/templates/chamados/partials/modal_fio.html:590–630`, `app/chamados/services/resolver_caso.py:260–280`, `app/templates/chamados/partials/_js_resolver.html:529`, `app/chamados/services/fio.py:875–1173`).

### 4. Validar “esse dia era minha folga”

A validação reconhece a resposta `FOLGA_CONTESTA` e chama `_aceitar_a_folga`. Essa função consulta a situação do dia, verifica se a declaração é admissível e, dentro da transação, carimba a pergunta e declara a folga. (`app/chamados/services/validacao.py:511–626,814–815`).

**Portas que alcançam esse ramo:**

| Origem | Rota e caminho |
|---|---|
| Detalhe | POST `/chamados/local/<id>/` → `app/chamados/urls.py:16` → `app/chamados/views.py:507–526` |
| Fio | POST `/chamados/colaborador/<id>/` → `app/chamados/urls.py:24` → `app/chamados/views.py:750–765` → `app/chamados/services/fio.py:972–1011` |
| Central/modal | POST `/chamados/modal/<id>/` → `app/chamados/urls.py:49` → `app/chamados/views.py:971–1056` → mesmo serviço do fio |
| Resolver | POST `/chamados/resolver/<id>/decidir/` → `app/chamados/urls.py:33` → `app/chamados/views_resolver.py:393–419` → mesmo serviço do fio |
| Validação inline | POST `/chamados/validar-inline/<id>/` → `app/chamados/urls.py:43` → `app/chamados/views_cobrar.py:159–244` |
| Declaração textual | POST do detalhe, fio ou modal com `aplicar_declaracao_texto` → `app/chamados/views.py:503–505`, `app/chamados/services/fio.py:937–957` → `app/chamados/services/declaracao_texto.py:680–747` |

As portas de gestor exigem login e a autorização departamental aplicável. A inline exige `gerir_chamados`. A Resolver também tem suas condições de acesso à tela. (`app/chamados/views.py:382–391,447–453`, `app/chamados/services/fio.py:949–950`, `app/chamados/views_cobrar.py:159–175`, `app/chamados/views_resolver.py:40–43,393–419`).

Elas convergem para:

`app/chamados/services/acoes_disputa.py:19–27` → `app/chamados/services/validacao.py:708–815` → `_aceitar_a_folga` → `app/ponto/services/declarar_dia.py:163–221` → `app/escala/folgas.py:491`.

A validação relê a pergunta sob trava, verifica resposta, cartão, encerramento, carimbo anterior e implausibilidade. A declaração verifica os impedimentos do dia. Nenhuma dessas perguntas decide se o autor tem o perfil recortado. (`app/chamados/services/validacao.py:763–815,543–600`).

#### Lote, assistente, aplicativo e cron

| Caminho | Resultado |
|---|---|
| POST `/chamados/validar-lote/` e `/chamados/validar-lote/tela/` | Selecionam classe A. Folga contestada é escape excluído. `app/chamados/urls.py:44–47`, `app/chamados/views_cobrar.py:264–293,370–419`, `app/chamados/services/validacao.py:1240–1270,1327,1380–1381` |
| Assistente, validação | POST `/ia/perguntar/` → mesma validação classe A. `app/core/urls.py:18`, `app/core/views_ia.py:177–186` |
| Assistente, declarar folga | Chega diretamente ao mesmo escritor de declaração de dia, com `editar_escalas` já exigida. `app/core/intake.py:76–94`, `app/core/views_ia.py:775–803` |
| Aplicativo/PWA, responder pergunta | Registra a contestação para decisão humana. `app/api/urls.py:93`, `app/api/views.py:2584–2614`, `app/chamados/urls.py:20`, `app/chamados/services/disputa_emissao.py:1719–1731` |
| Aplicativo, enviar foto | Chama `validar_pergunta`, restrita à pergunta de foto da batida, com suas próprias respostas admitidas. `app/api/urls.py:59`, `app/api/foto_recebida.py:28–46,78–96` |
| Revisão de horário pela célula | POST `/ponto/celula/veredito/` usa `somente_pergunta=True`; escape de folga é recusado antes do ramo de declaração. `app/ponto/urls.py:59`, `app/ponto/services/veredito_celula.py:300–349`, `app/chamados/services/validacao.py:793–795` |
| CLI `validar_classe_a` | Exige autor por `--por` e exclui os escapes. O cadastro de crons declara que esse comando é ato assinado, executado quando solicitado. `app/chamados/management/commands/validar_classe_a.py:30–42,70–132`, `app/config/crons.py:1479–1483` |

**Cron sem pessoa logada:** o termômetro diário grava a régua por `avaliar_e_gravar_regua`, um escritor inferior compartilhado com a família das decisões. Deve continuar operando sem autorização de tela. (`app/config/crons.py:487`, `app/escala/management/commands/termometro_regua.py:43`, `app/escala/regua_defesa.py:731–766`).

Chamador cron direto dos quatro atos humanos acima [nao verificado]. Não há fundamento para transportar a guarda aos escritores de apuração, regeneração ou escala.

## B. Onde curar

### Autoridades existentes

- `recortado_por_posto` resolve se o perfil **efetivo** é `supervisor_posto`. A precedência de setores e superusuário permanece válida. (`app/colaboradores/mixins.py:145–194`).
- `get_colaboradores_visiveis` resolve as pessoas dos postos próprios. (`app/colaboradores/mixins.py:238–265`).
- `vinculos_visiveis` aplica o recorte às pessoas **e aos postos dos vínculos**. (`app/escala/escopo.py:8–15`).
- `tem_acao` retira `editar_escalas` de todo recortado, mesmo quando concedida diretamente na conta. (`app/colaboradores/mixins.py:322–335`).

### Dois sítios para fechar as quatro gravações pela regra vigente

| Sítio | Cura |
|---|---|
| `app/chamados/views.py:457` | Guarda única dos três verbos `aceitar_folga_limbo`, `corroborar_regua`, `realocar_regua`, perguntando `recortado_por_posto(request.user)`. Recusar antes de chamar os serviços. |
| `app/chamados/services/validacao.py:545` | Consultar `recortado_por_posto(autor)` em `_aceitar_a_folga`, antes do ramo de folga existente e dos carimbos. Retornar a recusa pelo contrato `ok=False`. |

São os limites comuns das respectivas entradas. A primeira guarda protege inclusive POST forjado. A segunda protege todas as entradas da validação de folga e conserva as validações de horário, foto e demais respostas. (`app/chamados/views.py:457–479`, `app/chamados/services/validacao.py:545–626,814–815`).

**Recusa proposta:** “Supervisor de Posto tem acesso somente de leitura às escalas.” O mecanismo de resposta já existe em `app/chamados/views.py:441–444` e `app/chamados/services/acoes_disputa.py:61–65`.

**Integridade adicional:** o caminho de declaração textual pode reaproveitar a resposta contestada depois de abrir ou agregar uma disputa. Para garantir banco intacto também nesse caminho, conferir a resposta canônica sob a trava já existente, antes de `disputa_para_declaracao`, usando o mesmo predicado de perfil e a classificação de folga. A possibilidade de alteração colateral está em `app/chamados/services/declaracao_texto.py:680–747` e `app/chamados/services/disputa_emissao.py:662–688`. Sua reprodução por POST [nao verificado].

### Se a autorização passar a permitir escrita no próprio posto

Nesse caso, a cura exige o recorte de `get_colaboradores_visiveis` e `vinculos_visiveis`, inclusive sobre o vínculo histórico do dia. A folga do template exige verificar todos os vínculos afetados pela regeneração. Realocar também pode alterar vínculos anteriores ou posteriores. (`app/escala/escopo.py:8–15`, `app/escala/services/cadastro_tipo.py:470–486`, `app/colaboradores/services/vinculo.py:246–295`).

Essa exceção de edição local precisa da decisão de lei indicada ao final.

### Quinta gravação — fora da fatia

`recusar_escala` pelo POST `/chamados/local/<id>/`, restrito ao colaborador titular, não gestor, em chamado de aceite de escala aberto e com snapshot.

Caminho: `app/chamados/urls.py:16` → `app/chamados/views.py:490–491` → `app/chamados/services/acoes_chamado.py:177–205` → `app/colaboradores/services/vinculo.py:1103–1148`.

Reverte vínculos ao snapshot e regenera células futuras. É exercício do direito pessoal de recusar uma alteração proposta. Registrar à parte, conforme solicitado.

## C. Os outros três pontos

### Cadastro de tipo de escala no admin

**Sítio:** `app/escala/admin.py:19–28`. O admin usa a permissão nativa do Django e chama `salvar_tipo_no_admin`. (`app/config/urls.py:24`, `app/escala/services/cadastro_tipo.py:489–498`).

**Cura:** aplicar em `has_add_permission`, `has_change_permission` e `has_delete_permission` a permissão nativa combinada com `not recortado_por_posto(request.user)`. A casa já usa esses métodos em `app/core/admin.py:59–67`.

A leitura e as permissões nativas dos perfis amplos ficam preservadas. A rota de exclusão e a ação coletiva `delete_selected` precisam ser verificadas pelo cliente de teste Django [nao verificado]. [nao verificado]

### Botões recusados pelo servidor

| Controle | Sítio e cura |
|---|---|
| Barra do wizard | `app/escala/views.py:427–438` — construir os atalhos somente com `tem_acao(user, 'editar_escalas')`. |
| Tipos, lápis, criação de filha, cópia e exclusão | `app/templates/escala/_tipos_resultado.html:16,28,38,52–68` — consumir o veredito vindo da view, também nos includes `only` e HTMX. |
| Quadro de intervalos e instrução de edição | `app/templates/escala/tipos_lista.html:25,53–54` — consumir o mesmo veredito. |
| Calendários | `app/escala/views.py:652`, `app/templates/escala/folga_calendarios_lista.html:8,16–29,47` — nome visível como texto; controles de escrita condicionados à ação. |
| Troca de plantão | `app/templates/ponto/partials/_troca_de_plantao_botao.html:3` — consultar `pode_trocar`, o mesmo juiz da porta, por tag fina em `app/core/templatetags/core_extras.py:34–40`. |
| Propostas no modal | `app/templates/chamados/partials/modal_fio.html:41–68` — aplicar o veredito que o serviço já exige em `app/chamados/services/proposta_no_fio.py:136,168`. |
| Aplicar plano de folgas | `app/templates/escala/plano_folgas.html:95–118` — suprimir o HTML do controle e preservar a simulação existente. O servidor e o JS já consultam a permissão. (`app/escala/views_plano_folgas.py:32–35,65`, `app/templates/escala/plano_folgas.html:131,214`). |

A lista Cadastro x Realidade ainda exige a permissão singular `ver_escala`. Seu link na lista de tipos pode ser condicionado ao mesmo juiz, preservando essa permissão. O recorte daquela tela pertence à entrega posterior definida no corte. (`app/templates/escala/tipos_lista.html:24`, `app/escala/views.py:25,864–875`, `app/docs/CORTES.md:2873`).

**Controles que a própria cura passará a recusar:** esconder também os três formulários de escala do modal e da Resolver, assim como o botão de validar exclusivamente `FOLGA_CONTESTA`. (`app/templates/chamados/partials/modal_fio.html:598,614,623,287–331`, `app/chamados/services/resolver_caso.py:97–119,270–280`, `app/templates/chamados/partials/_pergunta_card.html:55–114`).

Para validação inline com perguntas mistas, conservar o botão enquanto existir uma resposta admissível. O processamento já é individual. (`app/templates/chamados/partials/_lista_chamados.html:82–83`, `app/chamados/views_cobrar.py:169–188,218–244`).

Lei aplicável a todos esses controles: `app/docs/LEIS-UI.md:23–29,39–53`.

### Nome do calendário de outro posto

**Sítio:** `app/escala/escopo.py:18–25` e `app/escala/views.py:625–649`.

O catálogo considera apenas a associação direta do calendário ao vínculo. Existe outra relação, o calendário padrão do tipo. (`app/escala/models.py:145–149,1146–1150`).

**Cura:** usar no catálogo de calendários o universo de vínculos associados por:

```python
Q(folga_calendario_id=OuterRef('pk')) |
Q(tipo_escala__folga_calendario_padrao_id=OuterRef('pk'))
```

Aplicar sobre esse universo a mesma interseção com `vinculos_visiveis`. Preservar a contagem atual dos vínculos diretamente ligados ao calendário. (`app/escala/escopo.py:18–25`, `app/escala/views.py:626–652`).

Assim, um calendário exclusivamente associado a um tipo oculto por meio do padrão deixa de ser considerado livre.

### Ramos sem uso

O posto do vínculo é obrigatório. (`app/escala/models.py:1129`).

- `app/escala/escopo.py:14` — retirar o ramo `posto__isnull=True`.
- `app/escala/views.py:237,243,250` — ler diretamente `v.posto_id`, `v.posto` e `vinculo.posto_id`. Retirar o mapa de `:230` se ficar sem leitores.

Guardar a exclusão das pessoas sem posto no cadastro, que é outra condição do recorte. (`app/colaboradores/mixins.py:259–260`).

A limpeza tem fundamento na L-111. (`app/docs/LEIS.md:139`, `CLAUDE.md:172`). Um mutante que apenas reintroduza o ramo inalcançável e produza diferença sobre dados válidos [nao verificado].

## D. Quem mais lê e o que preservar

| Função ou família | Outros leitores/escritores relevantes |
|---|---|
| `recortado_por_posto`, `tem_acao` | Portas da escala, cadastro de vínculos, troca, propostas e assistente. `app/escala/views.py:472,487,595,656,716`, `app/colaboradores/views.py:242,494`, `app/ponto/services/troca_de_plantao.py:32–35`, `app/chamados/services/proposta_no_fio.py:136,168`, `app/core/views_ia.py:885–886,1042` |
| `salvar_tipo` | Wizard e propagação do cadastro para células futuras. `app/escala/views_wizard.py:132`, `app/escala/services/cadastro_tipo.py:470–486` |
| `executar_vinculo` | Cadastro, troca pelo chat e comando de fase. `app/colaboradores/views.py:535`, `app/colaboradores/services/troca_pelo_chat.py:75`, `app/colaboradores/management/commands/censo_fase_12x36.py:428` |
| `_aceitar_a_folga` | Validação e repetição interna após concorrência. `app/chamados/services/validacao.py:626,815` |
| `declarar_dia`, `lancar_folga` | Assistente e aplicação do plano de folgas. `app/core/intake.py:78,92`, `app/ponto/services/declarar_dia.py:221`, `app/escala/views_plano_folgas.py:189` |
| `vinculos_visiveis`, `catalogo_visivel` | Tipos, buscas, JSON, calendário e plano. `app/escala/views.py:148,217,357,440,546,574,626–627`, `app/escala/views_plano_folgas.py:51` |
| `_tipos_resultado.html` | Também gera os textos usados na busca. `app/escala/views.py:155–170,286` |
| Partial de troca | Detalhe, modal, Resolver, calendário do colaborador e diagnóstico. `app/templates/chamados/detalhe_local.html:45`, `app/templates/chamados/partials/modal_fio.html:94`, `app/templates/chamados/partials/_resolver_pessoa.html:153`, `app/templates/colaboradores/partials/_calendario_grade.html:92`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:37` |
| `pode_validar_pergunta_no_fio` | Tags, Resolver, disponibilidade do cartão e calendário. `app/chamados/templatetags/chamados_tags.py:291–301`, `app/chamados/services/resolver_caso.py:108`, `app/chamados/services/fio.py:539`, `app/colaboradores/services/calendario.py:129` |
| `montar_contexto_painel` | Central, placar, backfill e cron de badge. `app/chamados/views.py:818,954`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:75`, `app/core/management/commands/lavrar_badge_navbar.py:39` |

A disponibilidade de perguntas específica do usuário deve ficar na apresentação da ação. O mapa geral, suas contagens e os consumidores sem usuário conservam suas respostas. (`app/chamados/services/tarefa_do_dia.py:1060–1064`, `app/chamados/services/painel.py:198,355–388`).

**Preservação:** DP, gerência, supervisão ampla e superusuário devem continuar com os mesmos vereditos anteriores, inclusive a autorização de departamento. Um DP exclusivamente do setor DP pode já ser recusado num chamado pertencente à supervisão. O verde deve usar DP que hoje passa no gate, e testar também a recusa departamental preexistente. (`app/chamados/utils.py:25–72`, `app/chamados/catalogo/modulos.py:126,135`).

As funções de motor, batida, apuração, previsto, folha, vigência e geração de células ficam intactas. Essa fronteira consta em `app/docs/CORTES.md:2408–2416,2881` e nas L-021, L-022, L-023, L-040 e L-042 (`app/docs/LEIS.md:72–74,90,92`).

## E. REDs e defeitos a plantar

Para cada POST recusado, comparar o retrato de `TipoEscala`, `EscalaColaborador`, `FolgaDia`, `CelulaDia`, calendário, chamados, disputas, perguntas, decisões, followups e auditoria pertinentes. A base de retrato já existe em `app/escala/tests/test_escopo_do_supervisor.py:113–120`.

**Pela lei vigente**, repetir os REDs de edição com alvo de posto alheio e de posto próprio. Para o próprio posto, o verde é a leitura preservada. O verde de escrita usa DP previamente autorizado. (`app/docs/CORTES.md:2841`, `app/escala/tests/test_escopo_do_supervisor.py:200–272,289–349`).

| Teste proposto | Rota e resultado exigido | Defeito a plantar | [nao verificado]
|---|---|---|
| `test_limbo_recortado` | POST `/chamados/local/<id>/`, `aceitar_folga_limbo`. Recusa textual, tipo e células intactos. DP grava a folga e fecha os LIMBO. B

[truncado em 20000 de 29942 caracteres]

## 27/12 23:59 · sessao aadebe594084 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | quedas explicadas 33 de 34 | conserto de produto 1 linha, total da volta 75 de 100 | proximo: completar a confirmação de A3 | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:522

A única alteração de produto identificada é a correção de forma em `app/chamados/models.py:3637`. A necessidade de outra alteração de produto está [nao verificado].

**Limite do dado recebido.** O anexo x_4 termina durante A3. Os anexos x_5 e x_6 anunciados no enunciado não aparecem no texto recebido. A comparação bruta entre base e código novo está [nao verificado].

## 1. Os avisos de A1 a A9

### Legenda das portas

| Aviso | Ato | Escritor |
|---|---|---|
| 4J | Julgamento da célula, com lavra | `app/ponto/portas/celula.py:1805,2078` |
| 4P | Alteração da precedência na ata | `app/ponto/portas/celula.py:2093` |
| 4A | Célula acordada pela alteração da pergunta | `app/chamados/models.py:4079` |
| 4I | Novo carimbo dos insumos | `app/ponto/portas/celula.py:1807` |
| 5 | Nascimento do chamado | `app/chamados/signals.py:220` |
| 6 | Transição do chamado | `app/chamados/models.py:341` |
| 8 | Alteração dos marcos faltantes | `app/chamados/services/contexto.py:107` |
| 9 | Alteração ou fechamento da disputa | `app/chamados/signals.py:141` |
| 10 | Nascimento da pergunta | `app/chamados/signals.py:301` |
| 12 | Alteração da pergunta | `app/chamados/signals.py:307` |
| 13 | Costura, destino novo e anterior | `app/chamados/services/fio.py:1259-1263` |
| 14 | Mudança do veredito da pergunta | `app/chamados/veredito_lavrado.py:301` |

As letras que acompanham o aviso 4 identificam sua origem nesta análise. Todos são gravados com `tipo_ato=4`. `app/ponto/portas/celula.py:1752,1807`

### A sequência dentro das medidas

O x_4 inclui avisos da preparação das fixtures. Nos testes de fechamento, a batida das 19h também acontece antes de iniciar a captura SQL. É preciso descontar essa preparação. `app/ponto/tests/test_selo_chokepoint_escrita.py:508-517`

| Queda | Esperado → medido | Sequência da medida, inferida do x_4 e da fixture |
|---|---:|---|
| A1 | 6 → 8 | 4J, 12, 4A, 6, 9, 6, 14, 4I. `app/chamados/tests/test_e4b_c12_uma_entrada.py:50` |
| A2 | 8 → 10 | 4J, 12, 4A, 6, 9, 6, 14, 6, 6, 4I. `app/chamados/tests/test_e4b_c12_uma_entrada.py:53` |
| A3 | 6 → 8 | Primeira execução do mesmo medidor de A1. Identidades individuais [nao verificado]. `app/chamados/tests/test_e4b_c4_orm.py:114` |
| A4 | 1 → 2 | 4P, 6. `app/ponto/tests/test_selo_chokepoint_escrita.py:487` |
| A5 | 6 → 8 | Mesma sequência de A1, na primeira medida. `app/ponto/tests/test_selo_chokepoint_escrita.py:590` |
| A6 | 6 → 8 | Mesma sequência de A1. `app/ponto/tests/test_selo_chokepoint_escrita.py:525` |
| A7 | 5 → 4 | 8, 4J, 5, 10. `app/ponto/tests/test_selo_chokepoint_escrita.py:560` |
| A8 | 8 → 10 | Mesma sequência de A2. `app/ponto/tests/test_selo_chokepoint_escrita.py:530` |
| A9 | 10 → 10 | 8, 8, 8, 4J, 5, 10, 12, 4A, 13, 13. `app/ponto/tests/test_selo_chokepoint_escrita.py:567` |

### Legitimidade

- **A1, A2, A5, A6 e A8.** O fechamento absoluto da pergunta, o despertar da célula, o fechamento da disputa e dos chamados, a relavra da pergunta e o rejulgamento final são ocorrências previstas pelas portas. O aviso 14 exige mudança efetiva de veredito. O 4I decorre de um carimbo que passou pela guarda de idempotência. `app/chamados/reconciliador.py:753-775`, `app/chamados/veredito_lavrado.py:292-301`, `app/ponto/services/cartorio.py:1147-1165`, `app/ponto/portas/celula.py:2066-2079`
- A expectativa `n + 5` contém somente um número. Quais dois avisos seu autor originalmente esqueceu está [nao verificado]. A decomposição correta contém três avisos 4, um 12, um 9, um 14 e `n + 1` avisos 6. Total `n + 7`. `app/ponto/tests/test_selo_chokepoint_escrita.py:522`
- **A4.** O aviso adicional é o 4P. O fechamento provoca alteração da precedência na ata. A porta compara a precedência e só grava quando muda. O outro aviso é a transição 6. `app/ponto/portas/celula.py:2082-2094`, `app/chamados/models.py:341`
- **A3.** Usa o mesmo medidor, com resultado de 275 consultas e oito avisos. A confirmação de que os oito são exatamente os mesmos de A1 depende do restante do x_4. `app/chamados/tests/test_e4b_c4_orm.py:87-114`
- **A9.** Os dois avisos 13 são necessários para invalidar os destinos novo e anterior da costura. O aviso 12 e o despertar 4A vêm do save da pergunta reapontada. `app/chamados/services/fio.py:1258-1263`, `app/chamados/signals.py:295-311`

Os estados da lista imediatamente antes e depois de cada ocorrência individual estão [nao verificado]. O código comprova as escritas e as guardas de emissão.

### Repetição e código anterior

Cada chamada de `avisar_resolver` cria um UUID novo. A unicidade está em `chave_evento`. Portanto, duas emissões para o mesmo tipo de ato, pessoa e dia podem gravar duas ocorrências. O `ON CONFLICT DO NOTHING` absorve a repetição do UUID, não a coincidência desse trio. `app/chamados/services/avisos_resolver.py:7-11`, `app/chamados/models.py:5770`, `app/chamados/services/lista_resolver_lavrada.py:383-384`

O x_2 comprova que o código anterior também criava um UUID por chamada e já possuía esses emissores. A mudança para sinal preservou esse comportamento. A igualdade das contagens executadas na base para todos os cenários A1–A8 está [nao verificado].

## 2. A7 — Um furo que fica

Os quatro avisos têm cobertura suficiente para os atos identificados.

- 8 — atualização do espelho dos marcos faltantes. `app/ponto/management/commands/detectar_ausencias.py:563`
- 4 — julgamento da célula pela entrada recebida. `app/ponto/services/cartorio.py:2238`
- 5 — nascimento do chamado da disputa. `app/chamados/services/disputa_emissao.py:622`
- 10 — nascimento da pergunta já ancorada no chamado existente. `app/chamados/models.py:3700`

A pergunta nasce com destino definido. A sequência fornecida não apresenta reapontamento, absolvição ou fechamento posterior. O chamado permanece vivo por construção da fixture. `app/ponto/tests/test_selo_chokepoint_escrita.py:534-557`

A divergência é compatível com a expectativa indevida de outro aviso 4, correspondente a um despertar ou julgamento adicional. A identidade do quinto aviso na intenção do autor está [nao verificado], pois a expectativa é apenas `n + 4`.

**Conserto indicado:** expectativa 4, condicionada à confirmação da medida da base anunciada em x_5. Não há perda de aviso demonstrada pelo dado recebido. `app/ponto/tests/test_selo_chokepoint_escrita.py:557`

## 3. A9 — O teto de 225

O comentário histórico associa o teto 225 à medição da causa G de DIA-DA-BATIDA-JUIZ-UNICO, de 223 para 225 consultas, pela leitura do piso de adesão. A mesma linha registra as parcelas históricas anteriores. `app/ponto/tests/test_selo_chokepoint_escrita.py:291`

O dado resumido no enunciado informa:

| | Base 3a087f1cc | Código novo |
|---|---:|---:|
| SQL total | 256 | 256 |
| Avisos | 10 | 10 |
| SQL dos avisos | 30 | 30 |
| SQL restante | 226 | 226 |

Pelo algoritmo que retira os tripletos, `256 - 3 × 10 = 226`. O delta entre versões é zero. `app/ponto/tests/test_selo_chokepoint_escrita.py:322-333`

A identidade do SQL excedente em relação à medição histórica de 225 está [nao verificado]. O anexo x_5 seria a prova independente dos valores atribuídos à base.

**Frase proposta ao lado de 226, após conferência de x_5:**

```python
# C8: base 3a087f1cc e cura medem igualmente 256 SQL,
# dos quais 30 são os dez avisos; restam 226 em ambas.
# Acerto do teto ao custo preexistente, delta da volta zero, folga zero.
```

`app/ponto/tests/test_selo_chokepoint_escrita.py:291`

## 4. Lista dos consertos

### Grupo A — Teste [nao verificado]

| Quedas | Arquivo e linha | Hoje → novo |
|---|---|---|
| A1, A2, A3, A5, A6, A8 | `app/ponto/tests/test_selo_chokepoint_escrita.py:522` | `n + 5` → `n + 7` |
| A4 | `app/ponto/tests/test_selo_chokepoint_escrita.py:487` | `cap.captured_queries, 1` → `cap.captured_queries, 2` |
| A7 | `app/ponto/tests/test_selo_chokepoint_escrita.py:557` | `n + 4 + (3 if n == 3 else 0)` → `{1: 4, 3: 10}[n]` |
| A9 | `app/ponto/tests/test_selo_chokepoint_escrita.py:291` | `225` → `226`, com a justificativa acima |

Os consertos de A3, A7 e A9 ficam sujeitos à confirmação documental indicada.

### Grupo B — Contrato e catraca

Todos os registros abaixo são **teste**, em `app/chamados/tests/e4b_c12_ast.py`.

| Queda | Função | Linha do registro | Hoje → novo |
|---|---|---:|---:|
| B1 | `transicionar` | 20 | 231 → 232 |
| B2 | `_aplicar` | 21 | 502 → 503 |
| B3 | `_gravar_estado` | 22 | 337 → 338 |
| B4 | `reconciliar` | 23 | 709 → 710 |
| B5 | `cancelar` | 24 | 881 → 882 |
| B6 | `analisar` | 25 | 901 → 902 |
| B7 | `reabrir` | 26 | 1547 → 1548 |
| B8 | `encerrar` | 27 | 1845 → 1846 |
| B9 | `encerrar_por_competencia_trancada` | 28 | 1865 → 1866 |
| B10 | Identidade da árvore corrente | 20–28 | Os mesmos nove registros |

B11–B14 — **produto**, uma linha em `app/chamados/models.py:3637`.

Hoje:

```python
anterior = dict(chamado_destino_id=ex.chamado_destino_id, colaborador_id=ex.colaborador_id, data_evento=ex.data_evento)
```

Novo:

```python
anterior = {'chamado_destino_id': ex.chamado_destino_id, 'colaborador_id': ex.colaborador_id, 'data_evento': ex.data_evento}
```

A catraca interpreta `data_evento=` como escrita. O literal expressa corretamente a captura da fotografia anterior. `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126-136`

### Grupo C — Teste [nao verificado]

| Quedas | Teste atingido | Conserto | [nao verificado]
|---|---|---|
| C1, C2 | Escolha das 19h | `app/ponto/tests/test_justificativa_entrada_c13.py:212` |
| C3, C4 | Formulário de 48h | `app/ponto/tests/test_justificativa_entrada_c13.py:201` |
| C5 | Resposta à pendente | `app/ponto/tests/test_justificativa_entrada_c13.py:223` |
| C6 | Célula ligada | `app/ponto/tests/test_justificativa_celula_c14.py:51` |
| C7 | Preservação da entrada | `app/ponto/tests/test_justificativa_celula_c14.py:81` |
| C8 | Cobrança sem célula | `app/ponto/tests/test_justificativa_celula_c14.py:68` |
| C9 | Turno aberto | `app/ponto/tests/test_dia_batida_leitores_c10.py:297` |
| C10 | Dia do turno | `app/ponto/tests/test_dia_batida_leitores_c10.py:291` |

C1–C10, conserto compartilhado em `app/ponto/tests/test_justificativa_entrada_c13.py:57`:

```python
class Chamado(SimpleNamespace):
    colaborador_id = 7
    atualizado_em = instante(DIA, 8)
```

C11, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:84`:

```python
lambda b, *, criada:
```

→

```python
lambda b, *, criada=False:
```

A assinatura real tem esse valor padrão. `app/ponto/turnos.py:3302`

RED adicional do vínculo, no teste existente `app/chamados/tests/test_porta_vinculos.py:242`:

```python
self.assertEqual(AvisoResolver.objects.filter(
    chamado_id=ch.pk, tipo_ato=8).count(), 1)
```

### Conta da volta

| Conta | Produto | Teste | [nao verificado]
|---|---:|---:|
| x_2 | 75 | 313 |
| Substituição de linhas já entradas | +0 | +0 |
| Registros B e dublês C | +0 | +12 |
| Teto A9 | +0 | +1 |
| RED adicional | +0 | +2 |
| **Total previsto no diff final** | **75** | **328** |

Na conta cumulativa por intervenção, são 76 linhas de produto. Na conta do diff final contra a base da volta, são 75, pois a linha de `models.py:3637` já entrou no x_2. A aferição definitiva do diff dependerá da construção. [nao verificado]

O excedente previsto de teste é de 108 linhas. Seu registro no RELATO segue x_1, item 4. [nao verificado]

## 5. Pedido do construtor

Minuta integral, com abertura condicionada à confirmação pendente dos anexos.

```text
PAPEL: construir
OBRA: CENTRAL-DE-ACAO-LISTA-F3, bloco 2
APETITE: última volta autorizada em x_1, item 3.
100 linhas de produto e 220 de teste; contar entradas. [nao verificado]
BASE: @H@
COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: abrir Resolver em 26/12/2026,
25 s -> mesma lista em menos de 1 s; decidir um caso
e vê-lo sair, com a pílula atualizada.
Referência: app/docs/CORTES.md:2489.
```

ARQUIVOS:

- `app/chamados/models.py:3637`
- `app/chamados/tests/e4b_c12_ast.py:20`
- `app/ponto/tests/test_selo_chokepoint_escrita.py:291`
- `app/ponto/tests/test_justificativa_entrada_c13.py:57`
- `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:84`
- `app/chamados/tests/test_porta_vinculos.py:242`

leitores:

- Captura de SQL e callbacks — `app/ponto/tests/test_selo_chokepoint_escrita.py:322`
- Identidade dos sítios — `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54`
- Catraca do dia — `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126`
- Igualdade da lista pronta com a viva — `app/chamados/tests/test_avisos_resolver_chamados.py:49`

escritores:

- Captura anterior à costura — `app/chamados/models.py:3637`
- Emissão transacional — `app/chamados/services/lista_resolver_lavrada.py:383`
- Aviso de vínculo — `app/chamados/services/vinculos.py:91`

decisoes:

- Aplicar as substituições B e C discriminadas nesta lista.
- Aplicar A4 com comentário `# 4 da precedência alterada + 6 do fechamento`.
- Aplicar `n + 7` com comentário `# 3 avisos 4, 12, 9, 14 e n+1 transições 6`, após confirmar A3.
- Aplicar A7 e A9 após confirmar as medições de x_5. Escrever a causa de cada expectativa ao lado do número. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,487,522,557`

RED:

- Plantar `if False and mudou:` no lugar de `if mudou:` em `app/chamados/veredito_lavrado.py:300`. Os selos de fechamento devem acusar a perda do 14.
- Plantar `if False and avisar:` no lugar de `if avisar:` em `app/ponto/portas/celula.py:1751`. O selo dos tripletos deve acusar a perda do 4.
- Restaurar `anterior = dict(...)` na forma literal de hoje. A catraca deve acusar a falsa escrita. `app/chamados/models.py:3637`
- Retirar o aviso 8 de `app/chamados/services/vinculos.py:91`. O RED adicional deve cair.

GUARDA: conservar os tetos restantes, contagens de callbacks, fechamento real, uma entrada por chamado, comparações lote/avulso, manifesto congelado e `EXCECOES` vazio. `app/ponto/tests/test_selo_chokepoint_escrita.py:357,524-593`, `app/chamados/tests/test_e4b_c12_uma_entrada.py:43`, `app/chamados/tests/test_e4b_c12_ast.py:30`

perguntas de lei: 0

PROIBIDO: afrouxar asserções, suprimir avisos, inventar regra de deduplicação ou tocar outra linha de produto sem retornar ao Ronald. `app/docs/CORTES.md:2495`, x_1.

ENTREGA: 34 quedas verdes, vizinhos verdes, contrato e4b_c12 verde, REDs mordendo, diff contado, suíte e bateria na pista, leitura sem bloqueio. Execução [nao verificado]. [nao verificado]

## 6. Mediana de 200 batidas

A prova é exigida expressamente pelo corte, mas nenhuma medição antes/depois aparece nos dados recebidos ou nos registros da obra encontrados. [nao verificado]

**Passo obrigatório antes do pouso:** bateria de desempenho na sombra, pelo caminho real de registro de batida, comparando 200 batidas na base e 200 na árvore final, com aumento de mediana de até 20 ms. Acima desse valor, a fatia volta ao Ronald. `app/docs/CORTES.md:2495`

A lista tem um caminho de conserto inteiramente localizado. Para fechá-la com a prova individual exigida, falta o final de x_4, especialmente A3, e a conferência dos anunciados x_5 e x_6.

## 27/12 23:59 · sessao 496bfffc9dc3 · - · - · origem=Ronald (tmux)

**J — testes com mudança necessária** [nao verificado]

- `app/ponto/tests/test_motor_substituicao.py:104,132` — trocar unicidade por posto/pessoa ativa por testes independentes de cruzamento de titular e substituto, com aceitação de horários sucessivos. `:208,218,235` — preservar a inaptidão, adequando a lista para exibir os barrados e respectivos motivos.
- `app/ponto/tests/test_cobertura_caracterizacao.py:88,98` — testar conflitos por pessoa, mensagem com ordem e horário, e duas faltas distintas no mesmo posto. `:109` — acrescentar cadastro válido à fixture do caminho feliz.
- `app/ponto/tests/test_cobertura_followup.py:56` — preservar a nota de cobertura, exigir chamado aberto e cadastrar escala válida.
- `app/ponto/tests/test_views_fios_catalogo_premissa.py:107,122` — manter a falta aberta mesmo após a designação. Substituir fixture sem escala e mock do helper antigo.
- `app/ponto/tests/test_f9d_t1_caracterizacao_ramo_quente.py:123` e `app/api/tests/test_api_bater_ponto.py:395` — estado gravado permanece `designada`, juiz responde `chegou`, preservando vínculo e posto efetivo.
- `app/chamados/tests/test_detector_avancado.py:160,172` — inverter a expectativa de acusação por posto divergente e expiração. Manter acusação da data invertida em `:143`.
- `app/ponto/tests/test_dedup_retratada_c2.py:223-235` — o efeito `ordem.save()` esperado uma vez nos três caminhos passa a zero. Preservar os demais efeitos e testes de reuso.

**Proteções existentes:** cobertura passada e deduplicação (`app/ponto/tests/test_declarar_cobertura_passada.py:54-159`, `app/chamados/tests/test_fechar3_retorno_do_gate.py:76-117`), guardas da permuta (`app/ponto/tests/test_o10d_permuta_reciproca.py:392-418,571`), troca com 10h59/11h (`app/ponto/tests/test_o10d_troca_na_tela.py:265`), atestados (`app/ponto/tests/test_reconciliar_grade_coberto.py:60-97`), catraca da escala (`app/escala/tests/test_chokepoint_escala_gate.py:55-69`) e teto da batida (`app/ponto/tests/test_selo_chokepoint_escrita.py:344-351`).

**K — estimativa de construção [nao verificado]**

| Bloco | Produto | Teste | [nao verificado]
|---|---:|---:|
| Modelo, migration, juiz e seletor | 190 | 130 |
| Conferência e lista em lote | 190 | 130 |
| Portas, trilha, push e CSRF | 155 | 90 | [nao verificado]
| Batidas e detector | 100 | 95 |
| Crons, painel, relatório e censos | 135 | 85 |
| Integração, origem e selos | 25 | 100 |
| Total | 795 | 630 |

O bloco das batidas cruza a PILHA em `app/api/views.py:668`, `app/api/views_core.py:657`, `app/ponto/registro_batida.py:171,274` e no selo de consultas. O painel cruza ESCOPO-POR-BASE em `app/core/views.py:652,846`. A dependência da FOLHA-GESTAO-ETAPA-3 é de fila (app/docs/BACKLOG.md:3088). Cabe propor um pouso em duas voltas, condicionado à sonda, rebase e verificação integral [nao verificado].

A cópia ainda registra o protótipo 2 em `app/docs/BACKLOG.md:3052`; a aprovação do 4 veio pelo anexo x_2. A matriz RED detalhada foi transmitida ao agente principal.

## 27/12 23:59 · sessao 8086f71d395c · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 8 | proximo: corrigir o estado de RELATORIOS-UI | onde: app/docs/BACKLOG.md:3093
ITENS: (1) vermelho no registro | (2) verde | (3) verde | quarta gravação verde — x_1_aval.txt:1 [nao verificado]

**DIVERGENCIA**

- RELATORIOS-UI: o estado `REGISTRADA 27/12 23:38, sem construir` não casa com o juiz de obra parada. Dentro do bloco OBRAS, será considerada andável, contrariando o aval de só registro. Usar `**REGISTRADA**` na coluna ESTADO. app/docs/BACKLOG.md:3093; bin/hook_stop_fila1.py:103-105,188,288-309.

**OBSERVACAO**

1. RELATORIOS-UI: conteúdo fiel ao aval, incluindo as três validações, desenho e aval posterior. app/docs/BACKLOG.md:3093.
2. ESMERIL: medida registrada por tipo, em leitura, com retorno do número ao Ronald. Preservados o encerramento do orquestrador e a semana do registro. app/docs/BACKLOG.md:3029.
3. HAIKU: as 50 perguntas foram registradas fielmente. A ausência delas não ganhou bloqueio expresso; permanece a saída prevista para perguntas externas que não chegarem. app/docs/BACKLOG.md:3090; app/docs/CORTES.md:2900.
4. **Quarta gravação confirmada.** A linha 221 está correta: validar a folga contestada chama `declarar_dia`, que chama `lancar_folga`. app/chamados/services/validacao.py:598,815; app/ponto/services/declarar_dia.py:182,221; app/escala/folgas.py:534.
5. Preservados o teto de uma volta, a chave primeiro e a fatia dos quatro pontos antes da tela Contas e setores. app/docs/BACKLOG.md:2950; app/docs/CORTES.md:2871.
6. PROMPTS e RELATO reproduzem os avais fielmente. O despacho das 23:34 pertence à quarta gravação anteriormente autorizada. app/docs/PROMPTS.md:4529-4530; app/docs/RELATO.md:26370-26372.
7. **Obras presas pelo aval:** somente RELATORIOS-UI deve aguardar as três validações, desenho e aval. A medida da ESMERIL tem condição própria. Nenhuma obra em andamento ganha nova trava expressa. app/docs/BACKLOG.md:3093,3029,3090,2950.
8. O recibo fornecido informa zero contas com o perfil às 23:53:53. A posição efetiva da nova linha dentro do bloco OBRAS, eventual despacho indevido e o estado de produção permanecem [nao verificado].

## 27/12 23:58 · sessao 5daed9f4eaa6 · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | lotes 2 | produto 400 testes 400 | perguntas ao Ronald 0 | proximo: aceitar a recusa x_7 e despachar E2a | onde: app/folha/models.py:285

Os quantitativos são tetos de inclusões dos dois pedidos, 200 de produto e 200 de teste por lote. O tamanho efetivo do diff está [nao verificado]. [nao verificado]

## 1. O que sai e o que fica

| Pedido antigo | Decisão após o aval |
|---|---|
| H1 | Sai inteiro. A identidade do desligamento pelo histórico efetivo deixou de ser necessária. `x_6_aval_da_segunda_saida.txt:5`. |
| H5 | Correção da própria pessoa e competência, admitindo outra data de desligamento, por decisão expressa do DP. `x_7_pedido_da_recusa.md:13-18`. |
| H6 | Sai o esquema de identidade por episódio. A troca atomicamente protegida continua obrigatória. `app/folha/tests/test_rescisao_esquema.py:82-96`. |
| H2, H3, H4, H7, H8, H9 | Ficam. Trava, permissão, gravação, repetição, concorrência e trilha. `app/folha/services/rescisao_veredito.py:136-154`, `app/core/observ.py:94-155`. |
| P-7 a P-9 | Ficam integralmente. `x_4_emenda_previa.md:19-24`. |
| Histórico de vínculo | Permanece sua leitura para detectar transferência de empresa e exigir confirmação. `app/folha/services/rescisao_veredito.py:98-104`. |

E1 e os consertos da volta 1 já aparecem na cópia. `app/colaboradores/models.py:47`, `app/folha/tests/test_lista_do_mensal.py:217-238,282-298`, `app/folha/services/rescisao_txt.py:22-43`.

A entrega de x_7 é premissa deste pedido. Suas linhas posteriores à construção estão [nao verificado].

## 2. Esquema

**Uma coluna adicional e uma alteração de restrição são suficientes.**

- `ExportacaoRescisaoDominio` já guarda conteúdo, nome, autor, data e quantidade de linhas. `app/folha/models.py:261-268`.
- `ExportacaoRescisaoParticipante` já guarda pessoa, empresa, desligamento, competência, código, HE de fora, índices das linhas, motivo e substituição. `app/folha/models.py:270-283`.
- Acrescentar `recibo_previa`, uma `JSONField`, para guardar a fotografia canônica apresentada, a versão que o DP pretendia substituir e os dados da solicitação. Os campos atuais não conservam toda essa informação. `app/folha/models.py:270-289`, `app/folha/services/rescisao_txt.py:56-61,108-127`.
- Trocar a unicidade condicional de `('colaborador', 'data_demissao')` para `('colaborador', 'mes', 'ano')`, mantendo `substituido_por__isnull=True`. `app/folha/models.py:285-289`.
- Nenhuma quarta tabela ou FK para `HistoricoVinculo` é necessária. `x_6_aval_da_segunda_saida.txt:5`, `app/folha/models.py:261-289`.

**Alterar a própria 0015.** A premissa fornecida é que suas tabelas ainda não existem em produção. Ela já reúne as três tabelas e a verificação de sua estrutura física. Uma 0016 acrescentaria uma etapa desnecessária nesse pouso. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:23-51,73-139`.

A existência de ambientes intermediários com a 0015 antiga aplicada está [nao verificado]. Se a junção demonstrar acervo que precise ser preservado nesses ambientes, a alteração aditiva por 0016 será necessária. [nao verificado]

## 3. Respostas do contrato e respectivas provas

| Situação | Resposta exigida | Prova |
|---|---|---|
| Dois cliques juntos | Um arquivo, um vigente, ambas as respostas com a mesma cópia. | Duas conexões, trava real e restrição do banco. `app/folha/services/rescisao_veredito.py:140-154`, `app/folha/models.py:285-289`. |
| Repetição | Mesma solicitação e mesma prévia recomposta devolvem o arquivo guardado, sem outra emissão. | Igualdade do recibo, PK, bytes e contagem de registros. `app/folha/services/rescisao_veredito.py:114-133`, `x_4_emenda_previa.md:20`. |
| Correção da correção | A→B→C. Só C vale, A aponta para B, B para C. Repetição vencida de uma correção anterior não produz D. | Cadeia, unicidade e versão apresentada. `app/folha/tests/test_rescisao_esquema.py:82-96`. |
| Falha no meio | Rollback do arquivo, participação, troca de vigente e trilha. | Injetar falha após a substituição e na auditoria estrita. `app/core/observ.py:139-155`, `app/folha/tests/test_rescisao_esquema.py:82-96`. |
| Conta sem permissão | Recusa antes de expor a prévia relida ou gravar qualquer registro. | Ator fresco, `editar_folha` e escopo individual. `app/colaboradores/mixins.py:123-174,231-259,315-326`. |
| Prévia envelhecida | Recusa, devolve a prévia atual. Vale também para mudança só nas exclusões ou na situação. | Comparação integral dentro da trava. `app/ponto/services/autorizacao_he_periodo.py:330-357`, `x_4_emenda_previa.md:20-24`. |

Há um detalhe importante da repetição. O veredito devolve `ja_gerada` antes de montar as linhas. Também permite que uma correção ultrapasse a marca de paga. Repetir artificialmente a primeira emissão como correção violaria essa guarda. `app/folha/services/rescisao_veredito.py:109-133`.

O recibo deve permitir reconhecer somente a mudança de vigência causada pela própria solicitação, reaplicando as condições originais sob a trava. `app/folha/services/rescisao_veredito.py:85-133,140-154`.

## 4. Referências corrigidas do pedido antigo

Linhas da cópia examinada, anteriores à conclusão de x_7.

| Arquivo | Referência atual |
|---|---|
| `app/folha/services/rescisao_veredito.py` | Leitor E1:56-57. Veredito:60-133. Vigência:77-81. Mensais e marca:85-113. Segunda via:114-119. Entrada travada:140-154. |
| `app/folha/services/rescisao_txt.py` | HE de fora:22-43. Montagem:46-127. Exclusões:108-109. Linhas e recusas:110-127. |
| `app/folha/services/rescisao.py` | Competência da saída:12-16. |
| `app/folha/export.py` | H12:58-64. Conteúdo/hash:557-586. Trava:605-625. Verificação da trava:656-671. K6:674-712. |
| `app/folha/models.py` | Marca externa:78-103. Lista mensal:233-258. Rescisão:261-289. |
| `app/folha/services/competencia_paga.py` | K10:23-63. Escritores:94-138. |
| `app/folha/views.py` | Trava:214-218. Registro mensal:352-365. |
| `app/folha/management/commands/regerar_txt_dominio.py` | 66-70,123-136. |
| `app/colaboradores/services/estrutura.py` | E1 e sua trava:19-50. |
| `app/colaboradores/services/colaborador.py` | 140-161,184-201. |
| `app/colaboradores/services/desligamento.py` | 57-101,104-121,191-205,230-232,260-266,315-339. Retirar como leitor de identidade do episódio. |
| `app/colaboradores/models.py` | Empresa:47. Histórico:549-590. |
| `app/chamados/models.py` | 3246-3256,3309-3313. |
| `app/colaboradores/mixins.py` | 123-174,231-259,315-326. |
| `app/core/observ.py` | 94-155. |
| `app/core/portas.py` | 73-79,505-520. |
| `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py` | 23-69,73-78,120-139. |
| `app/ponto/services/autorizacao_he_periodo.py` | 330-357. |

As referências dos testes seguem nas guardas abaixo. [nao verificado]

## 5. PEDIDO E2a — Esquema, fotografia e preparação da entrada travada

PAPEL: construir

OBRA: TXT-RESCISAO-DOMINIO, fatia 1, B1e, E2a.

APETITE: uma passada, até 200 linhas de produto e 200 de teste, só a linha que entra. [nao verificado]

BASE: @H@ (x_7 aceito). COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: participante vigente de dezembro com saída em 05/12. Correção para 10/12 deve poder substituí-lo. Uma segunda participação simultaneamente vigente em dezembro deve ser recusada pelo banco. `x_6_aval_da_segunda_saida.txt:5`, `app/folha/models.py:285-289`.

ARQUIVOS

- `app/folha/models.py:270-289`.
- `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:120-139`.
- `app/folha/services/rescisao_veredito.py:60-154`.
- `app/folha/tests/test_rescisao_esquema.py:56-96,137-200`.
- `app/folha/tests/test_rescisao_veredito.py:141-149,212-235`.
- `app/folha/tests/test_rescisao_previa.py` (novo, [nao verificado]).

leitores:

- `app/folha/services/rescisao_veredito.py:25-133` — autoridade da situação.
- `app/folha/services/rescisao_txt.py:46-127` — montagem e exclusões.
- `app/folha/services/rescisao.py:12-16` — competência.
- `app/folha/export.py:557-586,674-712` — conteúdo e mensal vigente.
- `app/colaboradores/mixins.py:231-259,315-326` — ação e escopo.

escritores:

- `app/folha/models.py:270-289` — esquema destinado ao escritor E2b.
- `app/folha/export.py:605-625`, `app/chamados/models.py:3246-3256` — travas reutilizadas. Nenhuma porta de emissão nasce em E2a.

decisoes:

- A1. Acrescentar `recibo_previa = models.JSONField(default=dict)` ao participante e à 0015. O escritor E2b exigirá recibo completo em toda emissão. `app/folha/models.py:270-289`.
- A2. Unicidade condicional por pessoa, mês e ano. Preservar data civil, FK de substituição e índices individuais. `app/folha/models.py:273-289`.
- A3. Disponibilizar fotografia canônica única, por valores explícitos. Incluir pessoa, empresa, código, início cadastrado, competência, desligamento, recorte, linhas em ordem, HE de fora por dia/minuto/motivo, dias sem decisão, avisos, recusas, momento, possibilidade de gerar, destino, confirmação, referências mensais, ausências comprovadas, marca, transferência, vigente apresentado e `dias_a_acertar`. Normalizar datas e chaves em ISO e coleções para JSON. `app/folha/services/rescisao_veredito.py:66-113`, `app/folha/services/rescisao_txt.py:56-61,108-127`.
- A4. O recibo conserva `foto`, `versao_base`, `correcao`, `confirmado` e `motivo`. A versão base é o PK apresentado ou nulo. A autoria e os bytes vêm do arquivo guardado. `app/folha/models.py:261-289`.
- A5. Preparar a entrada travada para conferir autorização após reler a pessoa, antes do veredito, preservando sua interface vigente para os leitores E1 e x_7. `app/folha/services/rescisao_veredito.py:140-154`.
- A6. Preparar recomposição interna pela mesma autoridade para uma repetição comprovada. Reconstituir a versão-base original somente se o sucessor daquele recibo ainda estiver vigente. Reaplicar as guardas originais. A recomposição tem finalidade de comparação e segunda via. `app/folha/services/rescisao_veredito.py:85-133`.
- A7. Adaptar a fixture de x_7 com duas vigentes na mesma competência. Provar a recusa física e preservar os casos de mesma data, outra data e outra competência. `app/folha/tests/test_rescisao_veredito.py:141-149`, `app/folha/tests/test_rescisao_esquema.py:82-96`.

RED

Os trechos novos abaixo são alvos literais prescritos para os defeitos a plantar após a implementação. Sua presença na árvore atual está [nao verificado].

| Teste | Resposta da regra | Defeito literal, de → para | [nao verificado]
|---|---|---|
| `test_banco_recusa_duas_rescisoes_vigentes` | Outra data na mesma competência recusa; outra competência admite. `app/folha/models.py:285-289`. | `fields=('colaborador', 'mes', 'ano')` → `fields=('colaborador', 'data_demissao')` |
| `test_migration_preserva_acervo_mensal` | As três tabelas, recibo, restrição e acervo mensal sobrevivem à reaplicação. `app/folha/tests/test_rescisao_esquema.py:137-200`. | retirar a operação que define `recibo_previa` na 0015 |
| `test_foto_exclusoes_e_situacao` | Mesmo TXT, exclusão ou situação diferente produz fotografia diferente. `app/folha/services/rescisao_txt.py:108-127`. | `return foto` → `return foto['linhas']` |
| `test_foto_preserva_identidade_e_ordem` | IDs cadastrais e linhas ordenadas, inclusive códigos repetidos. `app/folha/models.py:270-283`. | `linhas=list(montagem['linhas'])` → `linhas=sorted(montagem['linhas'])` |
| `test_recompor_primeira_emissao_respeita_marca` | Marca superveniente recusa a solicitação original. `app/folha/services/rescisao_veredito.py:109-110`. | `correcao=recibo['correcao']` → `correcao=True` |
| `test_recompor_versao_vencida` | Recibo cujo sucessor deixou de valer não habilita emissão. `app/folha/models.py:282-289`. | `vigente.pk == sucessor.pk` → `True` |
| `test_autorizacao_apos_releitura` | Autorização recebe pessoa fresca, sob trava, antes do veredito. `app/folha/services/rescisao_veredito.py:140-154`. | retirar a chamada `conferir_acesso(colaborador)` |

GUARDA: B1a, x_7, E1, leitura sem escrita, migration manual e contrato dos campos. `app/folha/tests/test_rescisao_esquema.py:56-200`, `app/folha/tests/test_rescisao_veredito.py:212-235`, `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:123-176`.

perguntas de lei: 0

PROIBIDO: motor_calculo_v2, ponto/, escala/, competência exportada, mudar as linhas ou os bytes do mensal, rota ou tela, escritor de arquivo neste lote, identidade por episódio, segunda trava, segunda montagem, py_compile, criar __pycache__, `except` que engula erro, afrouxar ou pular teste, relógio solto, import novo dentro de função, rodar suíte ou migrate, commit. [nao verificado]

ENTREGA: diff, RED na BASE, defeitos em trechos literais, guarda, contagem de inclusões, contrato da fotografia e da entrada travada para E2b. Registrar o que estiver [nao verificado].

## 6. PEDIDO E2b — Escritor, repetição e correção

PAPEL: construir

OBRA: TXT-RESCISAO-DOMINIO, fatia 1, B1e, E2b.

APETITE: uma passada, até 200 linhas de produto e 200 de teste, só a linha que entra. [nao verificado]

BASE: @H@ (E2a aceito). COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: pessoa elegível, fora do mensal vigente, 60 minutos de HE lavrados e 30 sem decisão. Emite 1,00 h, guarda os 30 minutos de fora. Autorizados e lavrados posteriormente, a correção motivada emite 1,50 h e conserva o arquivo anterior. `app/folha/services/rescisao_txt.py:22-43,110-127`, `app/docs/LEIS.md:117`.

ARQUIVOS

- `app/folha/services/rescisao_emissao.py` (novo, [nao verificado]).
- `app/folha/services/rescisao_veredito.py:140-154` — somente encaixe necessário com E2a.
- `app/core/portas.py:73-79,505-520`.
- `app/folha/tests/test_rescisao_emissao.py` (novo, [nao verificado]).
- `app/folha/tests/test_chokepoint_folha_gate.py:32-79`.

leitores:

- `app/folha/services/rescisao_veredito.py:56-133,140-154` — leitor E1, veredito x_7 e entrada travada.
- `app/folha/services/rescisao_txt.py:46-127` — montagem única.
- `app/folha/models.py:233-289` — acervo mensal e rescisório.
- `app/colaboradores/mixins.py:123-174,231-259,315-326` — permissão e escopo.

escritores:

- `app/folha/models.py:261-289` — arquivo e participação pela única porta E2b.
- `app/folha/export.py:605-625,656-671`, `app/chamados/models.py:3246-3256` — travas existentes.
- `app/folha/views.py:214-218,352-365`, `app/folha/management/commands/regerar_txt_dominio.py:66-70,123-136` — mensais concorrentes.
- `app/folha/services/competencia_paga.py:94-138`, `app/colaboradores/services/estrutura.py:19-50` — marca paga e início cadastral concorrentes.
- `app/core/observ.py:94-155` — trilha estrita.
- `app/core/portas.py:73-79,505-520` — registrar as duas entidades no mesmo escritor.

decisoes:

- B1. Abrir um `transaction.atomic`, chamar uma vez a entrada travada, todas as empresas inclusive inativas por PK crescente, depois pessoa. Conservar as travas até a trilha. `app/folha/services/rescisao_veredito.py:136-154`.
- B2. Reler ator e conferir `editar_folha` e visibilidade individual antes de montar. Ator inexistente, inativo ou acesso revogado recusa sem expor a pessoa. `app/colaboradores/mixins.py:123-174,231-259,315-326`.
- B3. Aplicar integralmente x_7. Outra saída na competência recusa com `outra_saida_na_competencia`, arquivo vigente e `dias_a_acertar`. Correção motivada substitui a pessoa inteira mesmo com data diferente. `x_7_pedido_da_recusa.md:13-18`.
- B4. Comparar fotografia apresentada e atual dentro das travas. Diferença devolve prévia nova, sem emissão. Usar instante explícito da borda do servidor. `app/ponto/services/autorizacao_he_periodo.py:330-357`.
- B5. Repetição comprovada pelo recibo e pela recomposição devolve a cópia do sucessor ainda vigente. Correção divergente sobre versão vencida devolve a prévia nova. Motivo diferente sozinho não fabrica nova versão de conteúdo equivalente. `app/folha/services/rescisao_veredito.py:109-133`.
- B6. Gravar nome, `conteudo_do_txt`, quantidade real, autor, pessoa, empresa, código, data, competência, HE de fora, índices e recibo. `app/folha/export.py:557-586`, `app/folha/models.py:261-289`.
- B7. Na correção, criar sucessor inicialmente substituído pelo anterior, apontar o anterior para o sucessor e liberar o sucessor. Tudo dentro do mesmo atomic. `app/folha/tests/test_rescisao_esquema.py:82-96`.
- B8. Mensal vencedor recusa quando a pessoa consta dele. Marca externa vencedora recusa primeira emissão. Correção própria admite marca e conserva veto do mensal vigente. `app/folha/services/rescisao_veredito.py:85-113`.
- B9. Trilha com autor, anterior, sucessor, pessoa, empresa, competência, data, confirmação, motivo e referências mensais. `estrito=True` na mesma transação. `app/core/observ.py:94-155`.
- B10. Expor resposta para B1f com recusa, prévia mudou, emissão ou cópia guardada. Nenhuma alteração de rota ou tela. `app/folha/views_rescisao.py:27-57`.

RED

| Teste | Resposta da regra | Defeito literal, de → para | [nao verificado]
|---|---|---|
| `test_servico_recusa_sem_botao` | Parcial, zero linhas, código inválido, destino mensal recusam sem registros. `app/folha/services/rescisao_veredito.py:66-133`.| `if not atual['pode_gerar']:` → `if False:` |
| `test_mensal_sai_rescisao_individual_tambem` | P fora da lista vigente gera; Q presente, inclusive zero linhas, recusa. `app/folha/services/rescisao_veredito.py:85-96`. | `if no_vigente:` → `if mensais:` |
| `test_legado_exige_confirmacao_motivo` | Sem ambos recusa; lista completada pelo comando não prova ausência. `app/folha/tests/test_lista_do_mensal.py:217-238`. | `confirmado and motivo` → `confirmado` |
| `test_repetir_emissao_entrega_mesmo_arquivo` | Mesmos PK, bytes, participante e trilha. `app/folha/models.py:261-289`. | `return vigente.arquivo` → prosseguir para `ExportacaoRescisaoDominio.objects.create(...)` |
| `test_correcao_inteira_com_motivo` | 1,00 h→1,50 h, anteriores intactos, motivo obrigatório. `app/folha/services/rescisao_txt.py:110-127`. | `linhas=montagem['linhas']` → `linhas=linhas_diferenca` |
| `test_outra_saida_e_correcao_de_data` | Sem correção recusa; com motivo substitui na competência; outra competência é independente. `x_7_pedido_da_recusa.md:13-18`. | filtrar `mes=mes, ano=ano` → `data_demissao=saida` |
| `test_correcao_ignora_marca_mas_recusa_mensal_vigente` | Marca permite correção própria; mensal vigente recusa. `app/folha/services/rescisao_veredito.py:94-110`. | `if marca and not (correcao and vigente and not anterior):` → `if marca:` |
| `test_previa_linhas_exclusoes_ou_situacao_mudaram` | Cada uma das três mudanças recusa com prévia atual. `x_4_emenda_previa.md:20-24`. | `if foto_atual != foto_apresentada:` → `if foto_atual['linhas'] != foto_apresentada['linhas']:` |
| `test_duplo_clique_um_vigente` | Duas conexões, um arquivo, ambas recebem a cópia. `app/folha/models.py:285-289`. | `veredito_rescisao_travado(...)` → `veredito_rescisao(...)` |
| `test_duas_correcoes_mesma_versao` | Iguais, um sucessor; divergentes, vencedor único; A→B→C conserva cadeia. `app/folha/tests/test_rescisao_esquema.py:82-96`. | `versao_base == vigente.pk` → `True` |
| `test_mensal_concorrente_vence` | Empresa antiga ou atual registra P; E2 relê e recusa. Ordem inversa conserva H12. `app/folha/export.py:58-64,605-625`. | `for empresa_id in empresas:` → `for empresa_id in (colaborador.empresa_id,):` |
| `test_marca_paga_concorrente_vence` | Primeira emissão espera e recusa após a marca. `app/folha/services/competencia_paga.py:94-113`. | mover a leitura do veredito para antes da aquisição das travas |
| `test_permissao_relida_sob_trava` | Sem ação ou escopo, inclusive revogação antes da releitura, zero gravações. `app/colaboradores/mixins.py:231-259,315-326`. | `tem_acao(ator, 'editar_folha')` → `True` |
| `test_correcao_falha_desfaz_tudo` | Falha após a troca ou na trilha restaura anterior e desfaz sucessor e arquivo. `app/core/observ.py:139-155`. | `estrito=True` → `estrito=False` |
| `test_fotografia_guardada_identifica_linhas` | Empresa e pessoa originais, índices exatos, bytes e exclusões guardados. `app/folha/models.py:270-283`. | `colaborador=colaborador` → busca pelo `codigo_dominio` |

CONCORRÊNCIA: Postgr

[truncado em 20000 de 25355 caracteres]

## 27/12 23:57 · sessao e5260b2e7a60 · - · - · origem=Ronald (tmux)

**B12 — Admin Django.** A rota `/admin/` registra `TipoEscalaAdmin`, que chama `salvar_tipo_no_admin`; a edição pode regenerar células futuras. O RED deve postar um cadastro válido por `/admin/escala/tipoescala/add/` e alteração por `/admin/escala/tipoescala/<pk>/change/`, como nos testes existentes. `app/config/urls.py:24`, `app/escala/admin.py:19–28`, `app/escala/services/cadastro_tipo.py:475–498`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:578–603,642`.

Cura proposta nos métodos `has_add_permission`, `has_change_permission` e `has_delete_permission`, combinando a permissão nativa de `super()` com `not recortado_por_posto(request.user)`. Preservar a leitura e as permissões nativas dos outros perfis. O modelo de três permissões está em `app/core/admin.py:59–67`. A rota delete e a ação bulk `delete_selected` são convenções Django [nao verificado] na cópia. O serviço do admin permanece intacto.

RED supervisor staff com permissões nativas individuais, 403, recusa por falta de autorização para cadastrar/editar tipo e retrato idêntico. DP com essas permissões e superusuário gravam. Mesmo supervisor de posto próprio não cadastra tipo global, conforme a vedação atual da edição de escalas. `app/escala/tests/test_escopo_do_supervisor.py:40–49,113–120`, `app/colaboradores/mixins.py:322–335`. Mutante em `app/escala/admin.py:22`, retirar a condição de recorte de cada método proposto. Estimativa 10–15 linhas de produto e 30–50 de teste [nao verificado].

**B13 — Botões.** Em `app/escala/views.py:391–414`, fornecer `pode_editar=tem_acao(request.user,'editar_escalas')` também ao retorno HTMX, condicionar o quadro do wizard em `:427–438`. Em `app/templates/escala/tipos_lista.html:20,25,53–54`, esconder atalho, instrução de edição e editar escala. No fragmento `app/templates/escala/_tipos_resultado.html:16,28,38,52–55`, esconder editar, criar filha, copiar e excluir, mantendo rótulo sistema quando realmente não editável. Passar o contexto das inclusões `only` em `:65,68`.

O mesmo fragmento é leitor de texto da busca em `app/escala/views.py:155–170,286`; passar-lhe o mesmo veredito. O teste da busca por sistema está em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:579–585`.

Calendários recebem o mesmo contexto em `app/escala/views.py:652`; esconder criar e editar, apresentar o nome como texto, ajustar instrução vazia em `app/templates/escala/folga_calendarios_lista.html:8,16–17,28–29,47`.

Troca usa uma tag fina que chama `pode_trocar(user)`, com import local, no molde `app/core/templatetags/core_extras.py:34–40`. Substituir permissões nativas no partial `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`. O juiz corrente do servidor é `app/ponto/services/troca_de_plantao.py:32–35`, chamado pela rota em `app/ponto/views_troca_de_plantao.py:40–45`.

Leitores do partial:

- Detalhe local, fio e Resolver. `app/templates/chamados/detalhe_local.html:45`, `app/templates/chamados/partials/modal_fio.html:94`, `app/templates/chamados/partials/_resolver_pessoa.html:153`, `app/chamados/urls.py:16,32,49`.
- Grade de calendário e diagnóstico, `app/templates/colaboradores/partials/_calendario_grade.html:92`, `app/templates/colaboradores/calendario_partial.html:72`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`, `app/colaboradores/urls.py:24,86`.

RED GET `/escala/tipos/`, inteiro e HTMX, e `/escala/folgas/`, ausência dos controles, presença de contadores e nome visível. DP mostra os controles. GETs das entradas de troca com supervisor e ambas permissões individuais, ausência de `data-troca-de-plantao`; DP mostra. GET forjado `/ponto/troca-de-plantao/` recusa com “Você precisa da permissão de editar escalas e ausências.” Preservação dos bancos pelos testes de POST existentes. `app/escala/urls.py:12,36`, `app/escala/tests/test_escopo_do_supervisor.py:142–155,179–187,200,289`, `app/ponto/urls.py:60–63`, `app/ponto/tests/test_o10d_troca_na_tela.py:499–521,565–595`. Mutantes retiram a guarda do atalho, das linhas, dos links de calendário ou restauram `perms.colaboradores...` no partial. Cada GET correspondente cai. Estimativa 25–40 produto, 40–65 testes [nao verificado].

Vizinhos da B13:

- Fio mostra Aplicar/Recusar proposta sem consultar a permissão, embora o escritor recuse. `app/chamados/views.py:1034`, `app/chamados/services/fio.py:832`, `app/templates/chamados/partials/modal_fio.html:41–68`, `app/chamados/services/proposta_no_fio.py:130–136,165–168`. Resolver já consulta. `app/chamados/services/resolver_caso.py:290–296`. Se considerado no ponto dos botões, guardar os formulários com o mesmo `tem_acao` nos dois renders. RED GET `/chamados/modal/<id>/` com proposta viva, supervisor sem formulários, DP com eles, mutante retira a guarda. +5–10 produto, +15–25 teste [nao verificado].
- Plano já pergunta `tem_acao`, impede mudanças pelo JS, mas envia HTML do Aplicar escondido. `app/escala/views_plano_folgas.py:32–35,65`, `app/templates/escala/plano_folgas.html:95–99,118,131,214`. A letra de L4 proíbe o botão até no HTML. `app/docs/LEIS-UI.md:39–53`. Caso incluído, condicionar markup e inicialização editável, preservar simulação, RED ausência de `id=fbar-aplicar`, DP com ele. Mutante retira a guarda. +10–20 produto, +5–10 teste [nao verificado].
- Cadastro x realidade usa ação singular e tem botões para portas que recusam perfil recortado. `app/escala/views.py:25,788,830,864`, `app/templates/escala/cadastro_x_realidade.html:31,51`. O dado fornecido diz que a ação singular não existe em produção. Atualidade [nao verificado]. Testes vizinhos preservam redirect e ausência de escrita em `app/escala/tests/test_escopo_do_supervisor.py:350–375`.

**B14 — Calendário.** No juízo `catalogo_visivel`, aplicar ao calendário também o uso `tipo_escala__folga_calendario_padrao_id`, em OR com `folga_calendario_id`, e consultar a interseção com os mesmos vínculos visíveis. `app/escala/escopo.py:18–25`, `app/escala/views.py:626–652`, `app/escala/models.py:145–149,1146–1150`. Manter contagem dos vínculos diretos. Outros leitores `app/escala/views.py:148,546,574`. RED GET `/escala/folgas/`, calendário padrão somente em tipo oculto cujo vínculo possui outro calendário direto, nome ausente; padrão de tipo próprio visível e DP vê todos; retrato intacto. Estender `app/escala/tests/test_escopo_do_supervisor.py:179–187,378–395`. Mutante retirar OR de padrão. Estimativa 5–10 produto, 15–25 testes [nao verificado].

**Ramos mortos.** O posto do vínculo é obrigatório. `app/escala/models.py:1129`. Retirar OR posto nulo em `app/escala/escopo.py:14` e usar diretamente `v.posto_id`, `v.posto`, `vinculo.posto_id` em `app/escala/views.py:237,243,250`. Retirar `por_colab` se ficar sem uso. Guardas de preservação em `app/escala/tests/test_escopo_do_supervisor.py:126–177,179,378–395`. Um mutante repondo ramo morto que morda em dados válidos [nao verificado].

## 27/12 23:57 · sessao c462df92192a · - · - · origem=Ronald (tmux)

A quarta gravação tem autoridade em `app/chamados/services/validacao.py:516–626`, chamada exclusivamente pelo ramo de folga contestada em `:814–815` e pela própria repetição em `:626`. A alteração deve preceder a consulta de folga existente (`:559`) e os carimbos (`:567,597`), preservando as demais validações.

**Conflito de lei:** `app/docs/CORTES.md:2841` estabelece somente leitura para Supervisor de Posto, inclusive no próprio posto. O verde que autoriza edição no próprio posto exige resolver essa divergência. `app/colaboradores/mixins.py:322–335` retira atualmente `editar_escalas` do perfil recortado. A aplicação dos juízes existentes aos vínculos históricos está em `app/escala/escopo.py:8–15`.

O censo completo de rotas, inclusive reaproveitamento de resposta por declaração textual, validação inline, app, lote, CLI, IA e a quinta gravação pessoal de reversão de escala, foi encaminhado ao agente principal com as referências. A validação automática de foto e a correção de horário são consumidores que precisam preservar seu comportamento (`app/api/foto_recebida.py:78–96`; `app/chamados/services/acoes_disputa.py:404–408,477–478`).

A proposta de RED utiliza a configuração reproduzível de `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:99–152`, exercitando as rotas HTTP. O teste inline precisa conter uma pergunta alvo isolada para exigir retrato intacto, pois cada pergunta é tratada numa transação independente (`app/chamados/views_cobrar.py:218–244`). O modal precisa partir sem followups não lidos, porque a leitura é gravada separadamente (`app/chamados/views.py:979–981`).

Estimativa da quarta gravação, incluindo UI coerente e testes das portas, de 40–70 linhas de produto e 90–160 de teste [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

## 27/12 23:56 · sessao 22ea27553c53 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | commit 5a3405aec720258fc172a8d1b2c97ab23220d5a4 | proximo: Ronald | onde: app/core/juizes.py:830

**Bloqueio B-R3 — regressão no registro de autoridades**

A volta eliminou o predicado próprio do cartão, mas deixou sua impressão antiga no registro de pendências. (app/templates/chamados/partials/_card_atendimento.html:53; app/core/juizes.py:830)

- Reprodução pela porta de produção: GET autenticado em `/api/mensageria/registros-pendentes/`. A família `tela` contabiliza uma pendência já curada. (app/api/urls.py:32; app/api/views_mensageria.py:1463-1475)
- Teste que falharia: `test_MORDE_pendente_curado_sai_da_lista`, pois a impressão registrada desapareceu do template. (app/core/tests/test_contract_juiz_tela.py:34-38)
- Classe distinta dos bloqueios de x_3. É regressão introduzida nesta volta. O princípio 7b exige a retirada do registro órfão no mesmo commit. (CLAUDE.md:167-173) [nao verificado]

**Conferência dos oito pontos**

1. **Bloqueio anterior fechado na classe.** GET, confirmação unitária e lote protegem a escrita contra falha na construção da resposta. O GET inclui a renderização na transação. (app/api/views.py:1180-1193; app/chamados/views.py:1253-1268)

2. **Transação do GET.**
   - A fotografia é preparada antes da transação. A trava abrange atualização, contagem restante e renderização. Escritas concorrentes nas mesmas notas podem esperar. Duração efetiva [nao verificado]. (app/api/views.py:1105-1193; app/chamados/services/nota.py:132-139)
   - A view reutiliza o renderizador e o tipo de mídia negociados. O teste exige uma única renderização JSON. O comportamento de `finalize_response`, dos cabeçalhos finais e da negociação HTML está [nao verificado]. (app/api/views.py:1188-1193; app/chamados/tests/test_chamado_interno_fatia2.py:259-263)
   - O middleware de mensagens de erro e o registro de chegada dos dois `/me/` conservam seus caminhos. (app/core/middleware.py:24-46; app/api/views.py:389; app/api/views_core.py:369)

3. **Número e alcance.** A seleção inclui antigos, arquivados e encerrados, com exclusão dos internos e de outros titulares. Os detalhes local e GLPI apresentam as notas locais e confirmam sua leitura. A pergunta vinculada a interno conserva sua porta própria. (app/chamados/services/pergunta_no_app.py:134-171; app/chamados/services/janela_colab.py:30-53; app/chamados/views.py:249-307,584-587; app/chamados/tests/test_chamado_interno_fatia2.py:358-452)

4. **Predicado único.** App, PWA, gaveta, abas e painel do colaborador convergem à seleção humana compartilhada. O contador administrativo continua contando mensagens do colaborador para o DP. (app/chamados/services/pergunta_no_app.py:134-171; app/chamados/services/fio.py:622-625; app/chamados/views_arquivar.py:209; app/core/views.py:253-256; app/colaboradores/views.py:1169-1170; app/chamados/services/painel.py:365-370)

5. **Compatibilidade.** Ambos os kernels entregam zero na chave legada e preservam a quantidade e o badge das perguntas pendentes. A PWA consulta primeiro a rede. Comportamento dos binários antigos e páginas efetivamente armazenadas em cache [nao verificado]. (app/api/views.py:329-374; app/api/views_core.py:311-356; app/static/sw.js:46-48)

6. **Gaveta.** Marcados sem limite, acima da busca. Histórico conserva filtro temporal e limite de 50, excluindo os marcados e incluindo os legados correntes. O volume de objetos, parâmetros SQL e HTML cresce com o universo. O teste compara quantidade de consultas com um e 53 marcados. Latência efetiva [nao verificado]. (app/chamados/views_arquivar.py:209-224; app/templates/chamados/partials/_meus_arquivados.html:8-42; app/chamados/tests/test_c3_meus_arquivados.py:85-108)

7. **Carimbos.** A atualização permanece restrita aos carimbos nulos. GET e detalhes recolhem os IDs da fotografia entregue. As confirmações POST recebem IDs do cliente, restringidos ao titular e à autoria DP/RH. Recebimento físico pelo usuário [nao verificado]. (app/chamados/services/nota.py:132-139; app/api/views.py:1119-1132,1181-1182; app/chamados/views.py:249-254,1240-1268)

8. **REDs.** As asserções correspondem aos defeitos pedidos. A-R2 e B-R3 também protegem comportamentos já corrigidos na base, enquanto a ausência do número posterior provoca a queda esperada na base. (app/chamados/tests/test_chamado_interno_fatia2.py:235-402)

**Fila 1 — dono Ronald**

- Alteração de fixture em `ponto/`, fora dos arquivos autorizados em x_5. Acrescenta `FollowupChamado` ao módulo simulado, sem alterar as asserções de domínio. A necessidade dessa exceção ao corte deve ficar registrada. (app/ponto/tests/test_resolver_passa_na_frente.py:173)

Identidade Git da cópia, execução independente dos testes e ocorrência dos casos em produção [nao verificado]. [nao verificado]

## 27/12 23:56 · sessao 2190ebbcc671 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | commit a1b70da80d134c59bc7caa745adb6146b5f6e8ec | proximo: volta do construtor | onde: app/templates/chamados/painel_gestao.html:393

**Bloqueios — PRINCIPIO do 7b, CLAUDE.md:166-172.**

1. **Lado ou empresa anteriores durante o HTMX.** Acender Cobrar e clicar em Resolver antes da resposta abre o lado anterior. O mesmo vale ao trocar empresa. O controle muda imediatamente, enquanto o link consulta o último parcial recebido. Contraria o corte. `app/templates/chamados/painel_gestao.html:185-190,396-402,495-515`; `app/docs/CORTES.md:2932`.
   - RED faltante em L2: atrasar a resposta HTMX e clicar na pílula durante a troca. O teste atual só examina parciais já instalados. `app/core/tests/test_setas_voltar_origem.py:120-154`.

2. **Regressão por ausência de `#filtros-efetivos`.** Expirar a sessão e disparar filtro que receba a página de login como parcial. A leitura de `.dataset` sobre `null` interrompe `aplicarFiltros` antes do contador e do tratamento das linhas. `app/chamados/views.py:830-831`; `app/core/views.py:45-77`; `app/templates/chamados/painel_gestao.html:272,396,423-459`.
   - RED faltante em L3: receber HTML sem o marcador e exigir que `aplicarFiltros` termine sem exceção. Reprodução no navegador [nao verificado].

3. **Espera presa quando a navegação é cancelada.** Clicar em Resolver, interromper o carregamento com Esc antes de sair da Central e tentar novamente. A pílula continua desabilitada. O único desligamento registrado depende de `pageshow`. `app/templates/chamados/painel_gestao.html:409-420`.
   - RED faltante em L2: cancelar a navegação e exigir que o segundo clique seja aceito. A sonda atual dispara `pageshow` artificialmente. `app/core/tests/test_setas_voltar_origem.py:120-131`. Reprodução real [nao verificado]. A dúvida bloqueia pelo `CLAUDE.md:172`.

**Conferência dos demais pontos**

- **Permissão:** predicado equivalente ao anterior, compartilhado literalmente. A Central exige gestor e a Resolver acrescenta `ver_saude_sistema`. A troca conserva o acesso. `app/chamados/views.py:47-54,832-857`; `app/chamados/views_resolver.py:40-43`; `app/colaboradores/mixins.py:315-325`.
- **Ida após HTMX concluído:** correta nos dois modos. O `href` é atualizado pelo parcial efetivo e pode ser aberto em outra aba. `app/templates/chamados/partials/_lista_chamados.html:2`; `app/templates/chamados/partials/_lista_resumo.html:4`; `app/templates/chamados/painel_gestao.html:393-420`.
- **Voltar pelo navegador:** `pageshow` libera a pílula quando o documento é restaurado. Em caso de recarga, a Central recebe a URL anterior à troca HTMX. Comportamento real do histórico [nao verificado]. `app/templates/chamados/painel_gestao.html:420,514`; `app/chamados/views.py:838-849`.
- **Volta pela seta Central:** preserva busca, urgência, estado, verbo, empresa, praça, colaborador, modo e página efetiva. `app/templates/chamados/painel_gestao.html:255,396-403`.
- **Envelope:** atravessa motivo, lado, ver todos, limpar, busca, próxima e anterior. A reconciliação do formulário conserva o campo oculto, protegido de substituição pelo capturador comum. `app/chamados/views_resolver.py:196-223,271-275,305-320`; `app/templates/chamados/resolver.html:40,109-111`; `app/templates/chamados/partials/_js_resolver.html:79-99,229-235`; `app/templates/core/_posicao_volta.html:56-58`.
- **Segurança:** destino externo recusado pela validação existente. Filtros são codificados na URL e os atributos novos usam escape do template. Não encontrei caminho de execução de HTML ou script pelo envelope. `app/core/respostas.py:51-71,80-121`; `app/templates/core/_voltar.html:6`; `app/templates/chamados/resolver.html:24,40`; `app/templates/chamados/painel_gestao.html:255-256,399-403`.
- **Assinatura e contagem:** o envelope fica fora de `busca`, `_vistas`, `_marco` e `_contados`. A seleção das pessoas antecede sua leitura. `app/chamados/views_resolver.py:269-291,305-324`.
- **Cascas e acessibilidade:** lista e resumo compartilham a pílula. A Central usa `base.html` fixamente e a Resolver usa `base_tpl`. O link é navegável por teclado e anuncia a espera. Experiência em celular e leitor de tela [nao verificado]. `app/templates/chamados/painel_gestao.html:1,256-258,273-275`; `app/templates/chamados/resolver.html:1`.

**Fila**

1. Dono Central/UI — paginação anterior ao pedido pode perder `colab_id`, modo e parte da busca contendo `&`. O envelope guarda o parcial resultante. `app/templates/chamados/partials/_paginacao_chamados.html:6,11`; `app/templates/chamados/partials/_lista_resumo.html:12,17`.
2. Dono Central/UI — a faixa interna de controles não quebra linha e a nova pílula aumenta sua largura. Medir em celular [nao verificado]. `app/templates/chamados/painel_gestao.html:205,256-262`.
3. Dono testes de Chamados — atualizar a docstring de `PortaTest`, que ainda afirma que nenhuma tela leva à Resolver. `app/chamados/tests/test_resolver.py:124-125`.

**RED e escopo**

- L1–L3 e L6 caem na base pela ausência da pílula. L4 perde o envelope na troca de motivo. L5 perde o envelope na troca de lado e distingue a aceitação de origem externa pelo endereço de volta. `app/chamados/tests/test_resolver.py:155-215`; `app/core/tests/test_setas_voltar_origem.py:105-173`.
- A substituição de `test_nenhuma_tela_leva_ate_ela` é justificada pelo novo link autorizado. O dashboard continua coberto. `app/chamados/tests/test_resolver.py:150-164`.
- O diff fornecido está dentro dos arquivos autorizados e não acrescenta escrita de domínio. Identidade do HEAD e execução dos testes [nao verificado]. [nao verificado]

## 27/12 23:56 · sessao 3c155c80e400 · - · - · origem=Ronald (tmux)

A leitura confirma que E2 pode reaproveitar o veredito travado, o montador e as autoridades existentes. A identidade passa a ser pessoa e competência, conforme x_6/x_7. A transação de substituição, a unicidade condicional e a fotografia da prévia permanecem necessárias. `app/folha/services/rescisao_veredito.py:60-154`, `app/folha/services/rescisao_txt.py:46-127`, `app/folha/models.py:270-289`.

A repetição exige reconhecer a alteração produzida pela própria emissão de final para `ja_gerada`, sem dispensar a recomposição das linhas, exclusões, permissão e demais vetos. `app/folha/services/rescisao_veredito.py:90-133`.

A prova do x_7 que cria duas rescisões vigentes na mesma competência precisará ser adaptada à restrição de banco. As guardas R17/R18, o leitor de E1 e as guardas mensais devem continuar válidos. `app/folha/tests/test_rescisao_veredito.py:141-149,212-235`, `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:149-176`, `app/folha/tests/test_lista_do_mensal.py:334-354`.

Enviei ao agente principal as referências atualizadas, trechos literais, distinção entre segunda via e repetição vencida, requisitos da fotografia e testes vizinhos. Resultados de execução [nao verificado]. [nao verificado]

## 27/12 23:55 · sessao 5cdc81aff038 · GESTAO-DE-CAMPO-CELULAR-F1 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: dossie e sonda somente leitura | onde: x_1_aval.txt:13 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | VEZ verde | Proibido verde — x_1_aval.txt:5-15. [nao verificado]

**DIVERGENCIA**

Nenhuma identificada contra as regras vivas examinadas.

**OBSERVACAO**

1. **(1)** O molde de restrição sem extensão existe. Preservar as declarações passadas como terminais e provar a concorrência das novas designações. `app/core/models.py:227-244`, `app/ponto/models.py:1168-1180`.
2. **(2) Juiz novo.** A frase literal do aval basta como autorização. Deve constar no CORTES.md antes da declaração do juiz, conforme a TRAVA JUIZ-NOVO. `CLAUDE.md:74-76`.
   `ativa_para` e `esta_ativa_em` respondem pela vigência da ordem. `classificar_cobertura` responde pelo efetivo do posto. Nenhum deles responde às sete situações propostas. `app/ponto/models.py:1190-1204`, `app/ponto/selecao_periodo.py:237-248`.
3. **(3)** Os três caminhos já encaminham a batida ao chokepoint. Centralizar a associação pelo instante efetivo, preservando a marcação crua, UTC e a apuração vigente. `app/api/views_core.py:554-562`, `app/api/views.py:570-578`, `app/ponto/services/triagem_batida.py:695-728`, `CLAUDE.md:124-147`.
4. **(4)** Não encontrei obrigação de perguntar ao colaborador exclusivamente por cumprir cobertura autorizada. A L-084 exige CADASTRO x REALIDADE para o turno inteiro em horário divergente. O corte de 14/09 mantém a batida órfã informativa. Preservar essas autoridades e os furos reais, além dos avisos de GPS. `app/docs/LEIS.md:118`, `app/docs/TICKETS.md:1199`, `app/ponto/services/geofence.py:254-258`.
5. **(5)** Compatível com a L-061 e a L-088. Cobrir o posto não resolve a premissa da falta do titular. O aval emenda os três consumidores que hoje fecham ou calam essa cobrança. `app/docs/LEIS.md:97,122`, `app/ponto/services/cobertura.py:117-138`, `app/ponto/management/commands/detectar_ausencias.py:366-395`, `app/ponto/management/commands/reconciliar_grade.py:390-409`.
   O corte de 13/09 e o SELO-FECHAR3-QUEM-SOBREVIVE continuam regendo a declaração passada. Nenhum conflito encontrado. `app/docs/TICKETS.md:525`, `app/docs/CORTES.md:713`.
6. **(6)** O descanso semanal é barreira da permuta porque ela é compensação. O aviso na cobertura pode compartilhar a conferência, preservando aquela barreira. Manter também as guardas de ausência viva, cartas e folha entregue da permuta. `app/ponto/portas/celula.py:1134-1218`, `app/docs/CORTES.md:1785-1797`, `app/docs/BACKLOG.md:3433-3435`.
7. **(7)-(8)** Cancelamento com motivo, aviso e auditoria é compatível com a LEI-AKITA 7. A trilha precisa guardar antes/depois e a consulta deve respeitar o recorte autorizado. `CLAUDE.md:25-27`, `app/docs/BACKLOG.md:2950`.
   O endereço atual do push não tem rota correspondente na cópia. A tela existente envia CSRF e a porta usa `csrf_exempt`. `app/ponto/services/cobertura.py:169`, `app/ponto/urls.py:51-52`, `app/templates/core/painel_operacional.html:397-412`, `app/ponto/views.py:3263`.
8. **Proibido e rito.** Compatíveis com as zonas invioláveis, mão única, volta intermediária, RED, censo, selos e pouso. As demais perguntas da ENTRADA-DE-OBRA permanecem devidas. `CLAUDE.md:122-176,255-289`, `.claude/skills/raias-e-pouso/SKILL.md:18-19`.
9. **VEZ.** Nenhum furo ou ciclo identificado entre as obras citadas.
   - PILHA-DA-BATIDA-RECALCULO-INLINE e FOLHA-GESTAO-ETAPA-3 precedem a F1. `app/docs/BACKLOG.md:826,3088`, x_1_aval.txt:14.
   - HAIKU-OPERADOR-PERGUNTA mantém sua precedência, sem dependência nova da F1. `app/docs/BACKLOG.md:3089`, x_1_aval.txt:14.
   - Contas e quatro pontos da ESCOPO-POR-BASE têm preferência em vaga disponível. `app/docs/BACKLOG.md:2950`, x_2_linhas_do_backlog.md:2.
   - GESTAO-DE-CAMPO-CELULAR, telas, espera a F1 e aval próprio. `x_2_linhas_do_backlog.md:3`.
10. **Arquivo compartilhado adicional.** O detector tem migração registrada na DIA-DA-BATIDA-JUIZ-UNICO. Conferir a dependência na pergunta (4) da ENTRADA-DE-OBRA, mantendo o juiz do dia como autoridade. `app/docs/BACKLOG.md:961`, `CLAUDE.md:272-275`.

**NAO VERIFICADO**

- Registro de COBERTURA-BASE-2712-2310 no CORTES.md e atualização das linhas do BACKLOG posteriores ao commit. O anexo fornece o texto, sem confirmação na cópia. [nao verificado] [nao verificado]
- Impacto zero em folha, contagens por situação, faltas caladas, escalas flexíveis afetadas e uso atual da porta em produção. O uso zero consta no inventário, sem medição atual independente. `app/core/juizes.py:1194` [nao verificado].

## 27/12 23:55 · sessao 0cc189a7f688 · - · - · origem=Ronald (tmux)

As três gravações do chamado convergem em `POST /chamados/local/<id>/`. Central e Resolver apresentam formulários que enviam diretamente a essa rota. O cadastro lateral da escala já recusa o supervisor recortado. `app/config/urls.py:28`, `app/chamados/urls.py:16`, `app/chamados/views.py:447–479`, `app/templates/chamados/partials/modal_fio.html:596–630`, `app/chamados/services/resolver_caso.py:265–280`, `app/escala/views.py:788–843`.

O menor ponto de fechamento das três é uma guarda compartilhada antes de `app/chamados/views.py:458`, perguntando a `recortado_por_posto`, preservando a guarda departamental existente. O quarto ato precisa da proteção na validação específica, pois também chega pelo fio. `app/colaboradores/mixins.py:192–194`, `app/chamados/views.py:447–479`, `app/chamados/services/fio.py:972–1011`.

A edição da folga no template tem alcance coletivo. Sua autorização por posto exigiria conferir inclusive vínculos encerrados alcançados pela regeneração futura. `app/escala/services/cadastro_tipo.py:427–488`. Entretanto, o corte vigente exige recusa de **toda edição**, inclusive no próprio posto. `app/docs/CORTES.md:2841,2870`, `app/docs/LEIS.md:805`. O verde de escrita pelo supervisor no próprio posto depende de emenda explícita.

Quinta gravação, fora da fatia: recusa pessoal do aceite de escala, pela mesma rota, restrita ao colaborador alvo. Reverte os vínculos ao snapshot e regenera células futuras. `app/chamados/views.py:490–491`, `app/chamados/services/acoes_chamado.py:177–205`, `app/colaboradores/services/vinculo.py:1103–1148`.

Os testes podem aproveitar a fotografia dos dados de escala, os atores e os postos divergentes já montados em `app/escala/tests/test_escopo_do_supervisor.py:27–121`, acrescentando chamados, decisões e notas à fotografia. As três rotas de escrita já têm provas positivas reutilizáveis em `app/chamados/tests/test_resolver_decide.py:935–1005`.

Estimativa para a guarda compartilhada e os três REDs: 4–7 linhas de produto, aproximadamente 90–195 linhas de teste, por executar a rota real e comparar as fotografias. Contagem final [nao verificado]. [nao verificado]

## 27/12 23:55 · sessao 1da8959404b0 · - · - · origem=Ronald (tmux)

- Referências das leis confirmadas e suficientes. L-002, L-006, L-007, L-080, L-095, L-097, L-110 e L-117 permanecem em `app/docs/LEIS.md:60,64-65,109,115,117,138,140`. Os cortes específicos permanecem em `app/docs/CORTES.md:2215-2216` e `app/docs/LEIS.md:763-764`. Perguntas ao Ronald **0**, conforme `CLAUDE.md:197-207`.
- Permissão e escopo devem ser relidos sob trava, usando ator fresco. `app/colaboradores/mixins.py:123-174,231-259,315-326`. Trilha estrita na transação, com rollback integral em caso de falha. `app/core/observ.py:94-155`.
- H1 sai. A leitura histórica da transferência permanece no veredito, conforme o contrato. `app/folha/services/rescisao_veredito.py:92-100`. A identidade do participante passa a seguir x_6 e x_7.
- O escritor não deve simular uma correção para repetir a primeira emissão, pois isso ignoraria indevidamente a marca paga. `app/folha/services/rescisao_veredito.py:101-115`.
- O precedente de concorrência com conexão independente e sincronização determinística está em `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:16-59`. A ordem Empresa→pessoa também tem provas em `app/chamados/tests/test_e4c_f5_c4_red.py:1104-1202`.
- O módulo novo exige cabeçalho `@bolha/@entra/@sai/@invariante`. `app/core/tests/test_selo_mapa_contrato.py:41-58`. Os demais selos conferidos e referências atualizadas foram comunicados ao agente principal.
- A remissão do corte ao DINHEIRO item 3 segue pendente para o fechamento da fatia 1. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, `app/docs/CORTES.md:2216`.

Execução dos testes, impacto em produção e contagens do futuro diff [nao verificado]. [nao verificado]

## 27/12 23:55 · sessao 80d70cabb101 · - · - · origem=Ronald (tmux)

- Esquema: as três tabelas existentes bastam. Acrescentar uma `JSONField` no participante para guardar a fotografia P-7 e a solicitação apresentada, incluindo a versão anterior. Trocar a unicidade condicional para `('colaborador', 'mes', 'ano')`, mantendo o vínculo de substituição. `app/folha/models.py:261-289`, `app/folha/services/rescisao_txt.py:56-61,108-127`, `app/folha/services/rescisao_veredito.py:66-70,90-132`.
- Ajustar a própria 0015 pelas premissas fornecidas sobre produção. Ela já cria as três tabelas juntas e verifica a estrutura física quando preexistente. Aplicação anterior em outros ambientes [nao verificado]. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:23-51,73-78,120-139`.
- H1 e a parte de H6 dedicada à identificação do episódio saem. A troca transacional e a proteção da vigência ficam, inclusive para correção de outra data. `app/folha/tests/test_rescisao_esquema.py:82-96`.
- Alterações obrigatórias nos testes: conjunto exato dos campos, unicidade agora por competência e fixture que fabrica duas vigentes da mesma competência. `app/folha/tests/test_rescisao_esquema.py:56-96`, `app/folha/tests/test_rescisao_veredito.py:141-149`.
- Registrar as duas entidades na mesma porta de escrita e incluir ambas no gate. `app/core/portas.py:73-79,505-520`, `app/folha/tests/test_chokepoint_folha_gate.py:32-36,63-79`. O módulo exige inscrição `@bolha/@entra/@sai/@invariante`. `app/core/tests/test_selo_mapa_contrato.py:41-58`.
- Guardas restantes sem necessidade comprovada de alteração: migration manual e acervo, censo dinâmico, serialização única, leitor de desligamento e mensal byte a byte. `app/folha/tests/test_rescisao_esquema.py:137-200`, `app/core/tests/test_censo_escritas.py:298-359`, `app/folha/tests/test_l113_a0_forma_do_txt.py:210-241`, `app/core/tests/test_selo_leitores_de_desligamento.py:173-186`, `app/folha/tests/test_lista_do_mensal.py:240-257,334-354`.
- A repetição da primeira emissão exige recomposição sob a trava com as guardas originais. Transformá-la artificialmente em correção dispensaria indevidamente a marca paga. `app/folha/services/rescisao_veredito.py:109-132,140-154`. O recibo precisa reconhecer somente a mudança de versão causada pelo próprio pedido, enquanto o sucessor correspondente permanece vigente.

Resultados de testes e bancos [nao verificado]. Não houve edição de arquivos. [nao verificado]

## 27/12 23:04 · sessao 2de4736f9bc5 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, plantar mutantes e certificar a suíte | onde: app/chamados/views_cobrar.py:55

Construção entregue na cópia da BASE `2adb50f27e9d8a1f41f77648a2a5113a164327cb`. O verde refere-se à construção e à conferência estática. A certificação dos testes permanece **[nao verificado]**.

## Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Recorte preparado pela F4, antes do agrupamento e da paginação, entregue à cobrança compartilhada. `app/chamados/services/resolver_lavrado.py:170`, `app/chamados/views_resolver.py:351`, `app/chamados/views_cobrar.py:133` |
| D-2 | Individual admite chamado sem data; massa exige verbo Cobrar e competência elegível. `app/chamados/views_cobrar.py:55-85` |
| D-3 | Reserva diária sob trava do colaborador, com transação confirmada antes do push. `app/chamados/views_cobrar.py:59-89` |
| D-4 | Resultado desconhecido conserva a reserva. Não envio comprovado permite nova tentativa. `app/chamados/views_cobrar.py:34-51,91-113` |
| D-5 | Nota legada, desfecho, sumário e contagens de exclusão, inclusive incertos. `app/chamados/views_cobrar.py:98-113,183-192`, `app/core/atos_de_gestao.py:350`, `app/templates/chamados/painel_gestao.html:83` |
| D-6 | Recorte e destinatários autenticados pelo servidor. A confirmação relê verbo, área e folha dos candidatos. `app/chamados/views_resolver.py:319`, `app/chamados/views_cobrar.py:138-190` |
| D-7 | Imports no topo e referência de patch do push preservada. `app/chamados/views_cobrar.py:5-20` |
| D-8 | Aviso NOTA após nota efetivamente registrada. Atualização da lista pelo mecanismo existente. `app/chamados/services/lista_resolver_lavrada.py:296`, `app/chamados/views_cobrar.py:100-113`, `app/templates/chamados/partials/_js_resolver.html:713` |

## RED-CERTO

Os testes abaixo foram escritos. As quedas na BASE e as mortes dos mutantes ainda estão **[nao verificado]**. [nao verificado]

Arquivo dos REDs: `app/chamados/tests/test_resolver_cobrar_massa.py`.

| RED | Teste e queda esperada na BASE | Mutante a plantar, antes → depois | [nao verificado]
|---|---|---|
| C1 | Linha 74. Recorte com 52 destinatários, filtros combinados e pessoas além da primeira página. A BASE carece da porta Resolver. | `for c in cobraveis` → `for c in cobraveis[:50]`. |
| C2 | Linhas 98, 124. Alterações posteriores à prévia e pessoa que ganha token depois dela. | Reusar mapa velho: `ids = [cid for cid, verbo in part['mapa'].items() if verbo == 'cobrar']` → `ids = list(recorte) if recorte is not None else [cid for cid, verbo in part['mapa'].items() if verbo == 'cobrar']`. Na releitura sob trava, `if particionar_verbos(vivos)['mapa'].get(ch.pk) != 'cobrar':` → `if not vivos.filter(pk=ch.pk).exists():`. Para ampliação dos destinatários, `if confirmados is not None and pessoa not in confirmados:` → `if False:`. |
| C3 | Linha 139. Mesmos destinatários da Central, em três recortes, sem DML ou push na prévia. | `'a_enviar': len(destinatarios)` → `'a_enviar': len(ids)`. | [nao verificado]
| C4 | Linha 160. Individual sem data e sem pergunta aceita, exclusões preservadas. | `if massa or motivo != 'sem_data':` → `if True:`. |
| C5 | Linhas 248, 251, 254. Três corridas em `TransactionTestCase`, conexões distintas, dois gestores e chamados diferentes da mesma pessoa. | `PerguntaDisputa.trava_do_colaborador(ch.colaborador_id)` → `PerguntaDisputa.trava_na_ordem(None, chamados=[ch.pk])`. |
| C6 | Linhas 258, 281. Resposta perdida e falha ao gravar desfecho. Na BASE a primeira escrita sucede ao push. | Mover `reserva = evento('cobranca_reserva', ...)` para dentro do `with transaction.atomic():` posterior ao push, junto ao desfecho. | [nao verificado]
| C7 | Linha 290. Falha na reserva exige zero push. | No escritor da reserva, `estrito=True` → `estrito=False`. | [nao verificado]
| C8 | Linha 297. Nota legada bloqueia ambas as modalidades e produz a trilha humana da recusa. | Remover `estados.update({pessoa: 'ja_cobrados' for pk, pessoa in notas.items() if pk not in notas_novas})`. |
| C9 | Linhas 307, 322. Pessoas distintas, não envio comprovado, dia seguinte e virada da meia-noite com duas notas legítimas. | `acao='cobranca_reserva', valor_depois__dia=hoje.isoformat()` → `acao='cobranca_reserva'`. Para a identidade da nota, `objeto_ref=hoje.isoformat()` → `objeto_ref=timezone.localdate().isoformat()`. |
| C10 | Linha 338. Sumário completo, leitor da gestão e nova tentativa após resultado incerto. | No evento `cobrar_massa`, `depois=resultado` → `depois={'enviados': resultado['enviados']}`. |
| C11 | Linha 372. Uma nota real gera um aviso; repetição recusada conserva um aviso. | Remover `lavra.avisar_ato_resolver(origem, AvisoResolver.TipoAto.NOTA, ch.colaborador_id, chamado_id=ch.pk)`, junto da condição que o envolve. |
| C12 | Linha 382. Prévia sem reserva; confirmação com publicador ocupado e escritor integral interditado pelo teste. | Antes do retorno da prévia, inserir `evento('cobranca_reserva', 'Colaborador', destinatarios[0], depois={'dia': timezone.localdate().isoformat()}, ator=request.user, estrito=True)`. | [nao verificado]

As corridas incluem barreira e observação da espera pelo bloqueio no PostgreSQL. A primeira tentativa fica suspensa antes do INSERT, permitindo distinguir trava por pessoa de trava por chamado. `app/chamados/tests/test_resolver_cobrar_massa.py:177-246`.

## Teto

Contagem das linhas inseridas conforme `git diff --numstat`, incluindo o arquivo novo.

| Categoria | Inseridas | Teto |
|---|---:|---:|
| Produto | 248 | 320 |
| Testes | 420 | 420 | [nao verificado]

## Imports e testes vizinhos [nao verificado]

- `app/chamados/views_cobrar.py:5-20` — `signing`, `transaction`, `AvisoResolver`, `PerguntaDisputa`, `lavra`, `_nota`, `_muda_a_folha`, `particionar_verbos`, `pode_agir_chamado`, `recusa_de_area`, `LogAuditoria` e `evento`.
- `app/chamados/views_resolver.py:27` — `cobrar_massa`.
- `app/chamados/tests/test_resolver_cobrar_massa.py:2-23` — dependências das fixtures, auditoria, relógio, concorrência e captura de consultas.
- `app/chamados/tests/test_e5b_cobrar_massa.py:52-63` — teste vizinho passa a confirmar pelo envelope da prévia e a repetir exatamente a mesma confirmação. O teste de filtro direto permanece disponível na linha 66.

## Conferência e pendências

- Sintaxe dos oito arquivos Python conferida por AST e `git diff --check` sem achados.
- O contrato textual do teste vizinho de competência foi conferido estaticamente. `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:127-146`.
- O POST legado da Central conserva a seleção pelos filtros existentes. A nova interface confirma pelo envelope autenticado. `app/chamados/views_cobrar.py:138-150`, `app/templates/chamados/painel_gestao.html:78`.
- Na virada da meia-noite, a reserva conserva o dia da tentativa. A marca histórica da Central continua lendo o dia de criação da nota. Comportamento visual nessa virada **[nao verificado]**. `app/chamados/views_cobrar.py:81-107`, `app/chamados/services/painel.py:351-359`.
- REDs executados, mutantes executados, Ruff, mypy, suíte inteira, navegador e tempo de resposta **[nao verificado]**. [nao verificado]
- Commit e certificação ficam com a sessão. [nao verificado]

**LEI-AKITA:** origem=app/chamados/views_cobrar.py:55, testemunha=app/chamados/services/resolver_lavrado.py:170, RED=C1-C12, quem-mais-le=Central, trilha de gestão e nota, juízes novos=0, padrão=Single Source of Truth.

## 27/12 22:58 · sessao add04a0a5b33 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: verde | produto 14 de 50, teste 82 de 110 | proximo: Code conferir RED-CERTO e mutantes | onde: app/folha/services/rescisao_veredito.py:80

### Diff entregue na cópia

```text
14  4  app/folha/services/rescisao_veredito.py
82  4  app/folha/tests/test_rescisao_veredito.py
```

Contagem por `git diff --numstat`. `git diff --check` sem apontamentos.

- Vigência por pessoa e competência, com preferência pela mesma data. [Produto:80](folha/services/rescisao_veredito.py#L80)
- Recusa da segunda saída, com intervalo informativo e identificação do arquivo vigente. [Produto:119](folha/services/rescisao_veredito.py#L119)
- Se houver várias rescisões vigentes de datas diferentes, foi mantida a ordem existente por desligamento mais recente. [Produto:78](folha/services/rescisao_veredito.py#L78)

### RED e mutantes a plantar

Todos os mutantes abaixo se aplicam a `app/folha/services/rescisao_veredito.py`.

| Caso | Teste em `test_rescisao_veredito.py` | De → Para | [nao verificado]
|---|---|---|
| 1 | `test_outra_saida_na_competencia` (157) | L90 `vigente = vigentes[0]` → `vigente = None` |
| 2 | `test_correcao_de_outra_data_monta_competencia_inteira` (164) | L127 `if correcao and not vigente:` → `if correcao and (not vigente or vigente.data_demissao != saida):` |
| 2, motivo obrigatório | Mesmo teste (164) | L129 `if correcao and not motivo:` → `if correcao and not motivo and not vigente:` | [nao verificado]
| 3 | `test_vigencia_filtra_pessoa_competencia_e_substituicao` (176) | L80 `vigentes = [p for p in historico if p.substituido_por_id is None]` → `vigentes = historico` |
| 4 | Mesmo teste (176) e `test_mesma_data_em_outra_competencia` (200) | L86 `vigentes = [p for p in vigentes if (p.mes, p.ano) == (competencia.month, competencia.year)]` → `vigentes = vigentes[:]` | [nao verificado]
| 5 | `test_R10_episodio_e_segunda_via` (141) | L120 `if not anterior and vigente.data_demissao != saida:` → `if not anterior:` |
| 5, preferência | `test_saida_nova_anterior_e_preferencia_da_mesma_data` (208) | L88 `vigente = next((p for p in vigentes if p.data_demissao == saida), None)` → `vigente = next(iter(vigentes), None)` |
| 6 | Mesmo teste (208) | L122 `if vigente.data_demissao < saida:` → `if vigente.data_demissao != saida:` | [nao verificado]
| 7 | `test_correcao_de_outra_data_marca_e_mensal_vigente` (220) | L114 `if marca and not (correcao and vigente and not anterior):` → `if marca:` |
| 7, mensal | Mesmo teste (220) | L100 `if no_vigente:` → `if no_vigente and not correcao:` | [nao verificado]
| 8 | `test_vigencia_filtra_pessoa_competencia_e_substituicao` (176) | L77 `.filter(colaborador=colaborador)` → `.filter(codigo_dominio=colaborador.codigo_dominio)` |

A guarda campo a campo está em `app/folha/tests/test_rescisao_veredito.py:194`. O caso sem rescisão do episódio permanece na linha 141.

**Certificação pendente:** execução dos testes, motivo efetivo do RED e morte dos mutantes [nao verificado]. Cabem ao Code e ao opus verificador, conforme o brief. [nao verificado]

## 27/12 22:52 · sessao 541aaaf6801f · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: bateria de selos do c12 | onde: CLAUDE.md:166-178 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde — CLAUDE.md:166-178,210-214 [nao verificado]

### DIVERGENCIA

Nenhuma identificada. Os quatro itens respeitam as regras vivas e os limites dos cortes anteriores. CLAUDE.md:210-214

### OBSERVACAO

1. **Rescisão.** O contrato já separa os casos: exige rescisão anterior **do mesmo desligamento** (x_7_contrato_da_rescisao.md:94). Guarda pessoa, desligamento e competência (linha 72). A identidade técnica do desligamento ainda carece de definição. O histórico existente registra desligamento e reativação. app/colaboradores/services/desligamento.py:260-265,330-342
2. A recusa apenas impede outra emissão. Preserva o cálculo lavrado, o mensal vigente e o dinheiro gravado. Os dias restantes são informação ao DP. x_1_aval.txt:5; app/docs/LEIS.md:60,115
3. Permanecem a data de início, as travas anteriores, a prévia, o motivo da correção e o pouso após a entrega da 12/2026 nas três empresas. app/docs/CORTES.md:2237-2239,2567-2568,2707-2714
4. **Gaveta, B8.** A escrita do posto está correta segundo o laudo. Falta uma linha na apresentação do Dia a dia, recuperável mediante releitura. O aceite específico permite registrar o saldo e pousar. x_6_as_paradas_e_as_duas_leituras.md:3; CLAUDE.md:166-174
5. **Escala, B11/B12.** São brechas reais de autorização. Alterar um template pode regenerar células de vários vínculos. Contudo, o dado fornecido registra zero supervisores de posto ativos e acesso ao admin restrito a superusuários. app/escala/services/cadastro_tipo.py:429-467; x_6_as_paradas_e_as_duas_leituras.md:4
6. **Escala, B13/B14.** Botões recusados pelo servidor e exposição do nome de calendário. Nenhum efeito concreto de corrupção, dinheiro errado, alteração de exportada ou irreversibilidade está demonstrado pelos bloqueios aceitos. O PRINCÍPIO do 7b permite o aceite nas condições medidas. CLAUDE.md:166-174; x_6_as_paradas_e_as_duas_leituras.md:4
7. A chave precede a fatia corretiva de quatro pontos. Continua proibido conceder o perfil prematuramente. As sondas após cada pouso preservam a condição do aceite. x_1_aval.txt:7; app/docs/CORTES.md:2407,2871
8. **Comboio.** O rito informado é compatível com uma suíte por árvore certificada, bateria de host, leitura final independente por obra e merges com deploy imediato. Falha exige revert seguido de deploy. .claude/skills/raias-e-pouso/SKILL.md:43-48,62-64
9. **Dial.** A cópia já contém `vagas_codex=2`. A retirada da condição do orquestrador é emenda expressa. bin/codex_vagas.conf:1; app/docs/CORTES.md:957; x_1_aval.txt:8
10. **BACKLOG.** Nenhuma obra ganha estacionamento novo. A CENTRAL-DE-ACAO-LISTA-F4 pode seguir, e a F5 pode construir ao lado da rescisão. Permanecem as dependências anteriores da FOLHA-GESTAO-ETAPA-3 e HAIKU-OPERADOR-PERGUNTA, além da chave e das fatias seguintes da ESCOPO-POR-BASE. app/docs/BACKLOG.md:2950,3062,3087-3089

### NAO VERIFICADO

- Registro do novo aval no CORTES.md e contrato original na VM. Conferência feita pelos anexos fornecidos.
- Certificação independente da árvore c12, execução da suíte, mutantes, selos pendentes e estado atual da produção. A contagem fornecida abrange contas ativas. [nao verificado] [nao verificado]

_7734 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
