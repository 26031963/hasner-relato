# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 11:22** · publicado em **03/12/2026 11:24** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 11:22 · sessao 8d9d2f5dea30 · INVENTARIO-PELA-REGRA · sonda · origem=Code

O anexo termina no meio da linha de S3 abaixo, sem o rodapé `FIM S2=.. S3=.. S4=..`. A conclusão da execução em PROD fica [nao verificado].

```text
{"secao": "S3", "colab_id": 567, "dias": [{"data": "2026-11-15", "tipo_ciclo": "12x36", "c---- FIM DO DADO ----
```

## 03/12 11:22 · sessao 37729800a5de · RESOLVER-PASSA-NA-FRENTE · leitura · origem=Code

**RESUMO — 17 A, 1 B, 0 C.** As 18 classificações têm a asserção e a origem na tabela.

| Teste | Classe | Prova arquivo:linha | Cura sugerida | [nao verificado]
|---|---|---|---|
| `test_quem_le_a_tranca_em_producao` | A | O diff acrescentou duas chamadas diretas a `competencia_trancada`, em `app/ponto/janelas.py:37` e `app/ponto/services/veredito_celula.py:276`. O selo encontrou os dois arquivos em `fora` e esperava `{}` em `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:433`. | Concentrar a consulta ao juiz de tranca em uma porta com papel explícito no O44, usada tanto na validação quanto no recorte. Preservar a consulta sob a trava do colaborador. |
| `test_ruff_zero` | A | **B023** em `app/ponto/services/veredito_celula.py:222:58`. A lambda do diff captura `ato_motivo`, variável do laço atribuída na linha 219. Na base, o motivo era calculado dentro da lambda a partir de `data` (`57796e460`, mesmo arquivo, linha 202). O selo exigia `returncode == 0` e recebeu `1` em `app/core/tests/test_contract_esmeril.py:24`. | Vincular o motivo de cada iteração ao criar o callback e manter a correção no serviço. |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | A | A igualdade dos mapas falhou em `app/core/tests/test_medida_turno_do_par.py:567`. A inserção em `app/ponto/janelas.py:8` deslocou a ocorrência registrada de `competencia_fechada` de `84` para `120`. O diff também adicionou a entrada B1 de `app/ponto/services/veredito_celula.py:373–374`. O registro anterior está em `app/core/tests/test_medida_turno_do_par.py:292`. | Resolver a nova derivação B1 e regenerar `LINHAS_REGISTRADAS` sobre o diff final, no mesmo commit. |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | A | As duas conversões de `b.timestamp` em `app/ponto/services/veredito_celula.py:373–374` entram como uma função B1 nova. A chamada em `app/core/tests/test_medida_turno_do_par.py:551` cai na linha 515 com `82 <= 81` falso. O censo conta entradas por função em `app/core/medida_turno_do_par.py:426–429`. | Fazer o Resolver consumir datas civis já apuradas pela porta responsável pela competência da batida e conferir que o contador volta a 81. |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | A | A chamada com o mutante em `app/core/tests/test_medida_turno_do_par.py:722` já recebe o B1 extra de `app/ponto/services/veredito_celula.py:373–374`. A linha 515 falha com `82 <= 81` antes das asserções sobre o candidato amplo. | Retirar a derivação B1 do Resolver e manter a prova de que os candidatos amplos do mutante passam pela catraca. |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | A | A chamada com o mutante em `app/core/tests/test_medida_turno_do_par.py:584` falha na linha 515 com `82 <= 81` pelo B1 de `app/ponto/services/veredito_celula.py:373–374`, antes da checagem de composição da linha 587. | Retirar a derivação B1 do Resolver e preservar a prova de mudança na composição. |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | A | O mutante subtrai 1 na linha 861 e espera `AssertionError` com `MESMO commit` na linha 862 de `app/core/tests/test_medida_turno_do_par.py`. Com o B1 do diff em `app/ponto/services/veredito_celula.py:373–374`, `82 − 1 = 81`, exatamente o registrado. A catraca aceita o valor. | Restabelecer a medição real em 81 para que o mutante volte a exercitar a queda para 80. |
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | A | `timezone.localdate(agora)` no código novo de `app/chamados/services/pergunta_no_app.py:89` acrescentou `encerradas_pelo_resolver` a `B2_menos_B1`. Foi a única mudança nas listas de candidatos medidas. A igualdade com `CLASSIFICAR` falhou em `app/core/tests/test_medida_turno_do_par.py:573`. | Se o cálculo da competência vigente ficar nesse leitor, publicar o novo candidato em `CLASSIFICAR` no mesmo commit. Manter os critérios do censo. |
| `test_MORDE_o_produto_tem_UM_nome` | B | O teste e `app/docs/PROMPTS.md` têm blobs idênticos na base e na c1. `recado` é proibido em `app/pautas/tests/test_contract_vocabulario.py:19`. Nas duas árvores, a única ocorrência apurada foi `app/docs/PROMPTS.md:3391`, que quebra `ruins == []` em `app/pautas/tests/test_contract_vocabulario.py:46`. | **A `main` consultada, `d55aa5f79`, já tem a cura.** `fa3c4d7e8` trocou `recado velho` por `aviso velho` em `app/docs/PROMPTS.md:3391`. A varredura das fontes rastreadas na `main` deu zero ocorrências. |
| `test_selo_turno_sem_derivacao_nova` | A | O selo chama a mesma `_catraca` em `app/chamados/tests/test_e3_c8c_sem_banco.py:160`. O B1 acrescentado em `app/ponto/services/veredito_celula.py:373–374` faz `82 <= 81` falhar em `app/core/tests/test_medida_turno_do_par.py:515`. A checagem de `CargaDaVida` na linha 161 do selo só vem depois. | Corrigir a derivação no Resolver e manter o selo C8c como está. |
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | A | O cenário entra em `app/ponto/tests/test_os6_turno_aberto_saida.py:92`. O import novo em `app/ponto/nucleo.py:45` aborta a recomputação com o dublê da linha 462. A asserção da linha 512 recebe `[]` em vez de `[(cel.pk, dia)]`. | Completar o dublê da OS6 com o comportamento de `app/ponto/janelas.py:25–29` fora do Resolver. |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:98`. O import de `app/ponto/nucleo.py:45` falha no dublê e a lista de eventos fica vazia na linha 512, antes da falha simulada de C7 na linha 544. | Completar o dublê da linha 462 e preservar a prova da segunda passada. |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:104`. O import de `app/ponto/nucleo.py:45` falha no dublê e o evento esperado na linha 512 falta antes do cenário de carimbo. | Completar o dublê da linha 462 e preservar as asserções do carimbo. |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:101`. O import de `app/ponto/nucleo.py:45` falha no dublê e `[]` quebra a asserção da linha 512 antes do cenário de C6. | Completar o dublê da linha 462 e preservar a prova da repetição. |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:107`. O import de `app/ponto/nucleo.py:45` falha no dublê e falta o evento na linha 512. O ramo de setembro começa na linha 523. | Completar o dublê da linha 462 e preservar a simulação da competência entregue. |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:113`. O import de `app/ponto/nucleo.py:45` falha no dublê e o evento esperado na linha 512 já falta antes da fábrica. | Completar o dublê da linha 462 e preservar as asserções de evento pendente, carimbo e fecho. |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:110`. O import de `app/ponto/nucleo.py:45` falha no dublê e `[]` quebra a asserção da linha 512 antes do cenário de retenção. | Completar o dublê da linha 462 e preservar a falha simulada de inserção K6. |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:95`. O import de `app/ponto/nucleo.py:45` falha no dublê e a asserção do primeiro evento na linha 512 já recebe `[]`. | Completar o dublê da linha 462 e preservar o cenário do evento posterior. |

Os oito `test_RED_*` são da **FIM-DE-SEMANA-JA-OS-6-DO-RETRATO**. O pouso `dc4b9867d` trouxe a r9 (`798966abd`) para a ancestralidade de `57796e460`, a base pós-C7 escolhida para o Resolver. A r9 já trazia a cura anterior no dublê de `Decisoes`. O nome `RED` identifica os casos de regressão. Executei os oito em memória e obtive **8 passaram na base, 8 falharam na c1 e 8 passaram na c1 com o dublê completado**. `app/docs/BACKLOG.md:2107`, `app/docs/BACKLOG.md:2125`, `app/ponto/tests/test_os6_turno_aberto_saida.py:168`, `app/ponto/tests/test_os6_turno_aberto_saida.py:512`.

No cenário OS6, a c1 também introduziu o mesmo import em `app/ponto/services/cartorio.py:2083`. As duas fronteiras toleram a exceção durante a batida. Por isso o traceback do anexo chega à asserção com o evento ausente. `app/ponto/signals.py:19–31`, `app/ponto/signals.py:85–93`, `app/ponto/nucleo.py:72–74`.

A comparação em memória dos seis testes da catraca deu **6 passaram na base e 6 falharam na c1**. A triagem foi feita em leitura, sem sonda em banco. Resultado da suíte inteira na base e na `main` **[nao verificado]**. `app/core/tests/test_medida_turno_do_par.py:512–518`, `app/core/tests/test_medida_turno_do_par.py:550–587`, `app/core/tests/test_medida_turno_do_par.py:718–724`, `app/core/tests/test_medida_turno_do_par.py:857–863`.

## 03/12 11:21 · sessao 8645b7dda563 · ESCOPO-POR-BASE · leitura · origem=Code

**RESUMO —** Hoje, `supervisao` vê os postos ativos das empresas dos seus setores. O acesso geral é compartilhado por vários perfis, incluindo `gestor_regional`. `Posto.praca` já aponta para um cadastro de praças. [app/colaboradores/mixins.py:210](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:210) [app/colaboradores/models.py:230](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:230)

### 1. Perfis e papéis

| Onde | Regra atual |
|---|---|
| `Colaborador.perfil` | Campo ligado ao `auth.User`. Choices: `colaborador` (padrão), `supervisor_posto`, `dp_rh`, `gestor_regional`, `admin_ti`. [app/colaboradores/models.py:284](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:284) [app/colaboradores/models.py:351](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:351) |
| `Setor.competencia` + Django `Group` | Cada setor pertence a uma empresa. Choices: `supervisao`, `dp`, `rh`, `financeiro`, `ti`, `juridico`, `seguranca`, `comercial`, `hasner`. `supervisao` é a competência usada no recorte por empresa. `supervisor_posto` é o perfil legado com recorte por posto. São aliases nas checagens de perfil. [app/colaboradores/models.py:595](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:595) [app/colaboradores/mixins.py:33](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:33) [app/colaboradores/mixins.py:78](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:78) [app/colaboradores/mixins.py:213](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:213) |
| `get_perfil(user)` | Ordem: `is_superuser` → `admin_ti`; competência de maior prioridade entre setores ativos dos grupos; `Colaborador.perfil`; fallback `is_staff` → `dp_rh`; padrão `colaborador`. [app/colaboradores/mixins.py:110](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:110) [app/colaboradores/mixins.py:154](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:154) |
| Opções na criação de usuários | **Supervisão** atribui `gestor` e os grupos de setores de supervisão existentes. **DP** atribui `dp_rh` e os grupos de DP existentes. **Chefe** combina os dois conjuntos, com `is_superuser=False`. **[nome]** usa o grupo `admin_ti` e ativa `is_superuser`. A criação grava grupos e flags. Com setor DP ativo, **Chefe** resolve para `dp`, que tem prioridade sobre `supervisao`. [app/core/views_usuarios.py:35](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_usuarios.py:35) [app/core/views_usuarios.py:295](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_usuarios.py:295) [app/colaboradores/mixins.py:59](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:59) |
| Gerência e leitores | O juiz atual tem um ramo geral compartilhado, sem perfil exclusivo `gerencia`. `get_postos_visiveis` e `get_colaboradores_visiveis` leem o perfil efetivo. O dashboard usa `tem_acao('ver_dashboard_gestao')` para a entrada e encaminha `supervisor_posto` ao painel próprio. Chamados também usa `is_staff` ou os grupos legados `dp_rh`, `gestor`, `admin_ti` para acesso ao painel de gestão. [app/colaboradores/mixins.py:209](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:209) [app/colaboradores/mixins.py:247](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:247) [app/core/views.py:159](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views.py:159) [app/core/views.py:229](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views.py:229) [app/chamados/views.py:24](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/chamados/views.py:24) [app/chamados/views.py:731](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/chamados/views.py:731) |

### 2. `get_postos_visiveis`

| Ramo ou chamada | Comportamento |
|---|---|
| Assinatura | `get_postos_visiveis(user)` retorna um `QuerySet` de `Posto`. [app/colaboradores/mixins.py:200](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:200) |
| Geral | Todos os postos ativos, sem filtro de empresa, para `admin_ti`, `dp_rh`, `dp`, `rh`, `financeiro`, `juridico`, `seguranca`, `comercial`, `ti`, `gestor_regional`. Superusuário entra via `admin_ti`. [app/colaboradores/mixins.py:163](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:163) [app/colaboradores/mixins.py:210](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:210) |
| Supervisão | `supervisao` recebe postos ativos das empresas dos setores ativos de supervisão dos seus grupos. `supervisor_posto` recebe postos ativos vinculados por `PostoSupervisor.ativo=True`. [app/colaboradores/mixins.py:213](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:213) |
| Demais perfis | Próprio posto, inclusive se inativo. Sem posto, queryset vazio. [app/colaboradores/mixins.py:229](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:229) |
| Duas chamadas diretas localizadas | `core.views.dashboard_supervisor`, rota `/supervisor/`, usa os postos para buscar colaboradores ativos. `get_colaboradores_visiveis` chama o juiz para `gestor_regional` e `supervisor_posto`. O ramo `supervisao` desse segundo helper aplica seu próprio filtro por empresa. [app/core/urls.py:28](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/urls.py:28) [app/core/views.py:354](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views.py:354) [app/colaboradores/mixins.py:251](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:251) |

### 3. Praça, Base e Regional

| Item | Evidência |
|---|---|
| `Posto.praca` | FK obrigatória para `Praca`, com `on_delete=PROTECT`. `Praca` tem `nome`, `cidade`, `estado` e `ativa`. [app/colaboradores/models.py:177](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:177) [app/colaboradores/models.py:230](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:230) |
| Base e Regional | Cadastro próprio de `Base` ou `Regional` [nao verificado]. Os cadastros próximos encontrados são `Praca` e `Setor`. `Setor` tem nome e empresa. `gestor_regional` é uma choice de perfil. [app/colaboradores/models.py:177](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:177) [app/colaboradores/models.py:284](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:284) [app/colaboradores/models.py:604](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:604) |
| `A definir` | O relato histórico identifica o rótulo como praça sem nome no cadastro. A tabela de postos renderiza `p.praca`, cujo texto vem de `Praca.nome` e `estado`. Origem do registro operacional [nao verificado]. [app/docs/RELATO-ARQUIVO.md:11867](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/docs/RELATO-ARQUIVO.md:11867) [app/templates/colaboradores/partials/_postos_tabela.html:20](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/colaboradores/partials/_postos_tabela.html:20) [app/colaboradores/models.py:193](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:193) |
| `T` | O teste `ToleranciaExcedente` cria explicitamente uma praça `T`. Origem do `T` operacional [nao verificado]. [app/ponto/tests/test_tolerancia_excedente.py:16](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/ponto/tests/test_tolerancia_excedente.py:16) |

### 4. Telas de cadastro

| Referência | Onde fica |
|---|---|
| Posto e praça | Rotas de lista, criação e edição em `colaboradores/urls.py`. Views `form_posto` e `form_praca`, com templates `posto_form.html` e `praca_form.html`. [app/colaboradores/urls.py:32](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/urls.py:32) [app/colaboradores/views.py:583](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/views.py:583) [app/colaboradores/views.py:739](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/views.py:739) |
| Entidade com nome e várias praças | Cadastro de **Sindicato**. O formulário tem campo de nome e checkboxes de praças. `form_sindicato` lê `request.POST.getlist('pracas')`. [app/core/urls.py:46](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/urls.py:46) [app/templates/core/config/sindicato_form.html:9](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/core/config/sindicato_form.html:9) [app/templates/core/config/sindicato_form.html:41](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/core/config/sindicato_form.html:41) [app/core/views_config.py:273](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_config.py:273) |
| Vínculo usuário → entidade | **Usuários e Permissões**, em `/configuracoes/usuarios-ad/`. A ficha do usuário tem controles de vincular e desvincular setor, tratados por `vincular_setor_usuario`. [app/core/urls.py:65](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/urls.py:65) [app/templates/core/config/_ficha_usuario.html:38](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/core/config/_ficha_usuario.html:38) [app/core/views_usuarios.py:191](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_usuarios.py:191) |
| Supervisor | A Gestão de Usuários dos colaboradores edita `supervisor_posto` pelo seletor de perfil. Tela dedicada ao vínculo `PostoSupervisor` [nao verificado]. [app/colaboradores/urls.py:56](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/urls.py:56) [app/colaboradores/views.py:1512](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/views.py:1512) [app/templates/colaboradores/gestao_usuarios.html:33](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/colaboradores/gestao_usuarios.html:33) |

Leitura estática do snapshot, sem escrita ou consulta ao banco. Hash Git [nao verificado].

## 03/12 11:20 · sessao 0ce2a38adb2a · INVENTARIO-PELA-REGRA · sonda · origem=Code

A última linha do anexo termina com `... "fonte_intervalo_juiz": "duracao declarada"}---- FIM DO DADO ----` (`S2`, `colab_id=195`). O marcador esperado `FIM S2=.. S3=.. S4=..` está ausente. Conclusão da sonda [nao verificado].

## 03/12 11:18 · sessao af10eff5489b · ESCOPO-POR-PRACA · leitura · origem=Code

**RESUMO — (a) 33 leitores para usuário e (b) 17 usos internos sem `get_postos_visiveis`, conforme as tabelas.**

`app/core/views.py:652` conta todos os postos ativos, sem recorte por empresa. `app/core/views.py:846` lista os ativos e aplica empresa somente quando selecionada. A grade do painel operacional e seus lotes têm uma terceira consulta, compartilhada, com filtro opcional de empresa. O `dashboard_supervisor` usa `get_postos_visiveis(request.user)`. `app/core/views.py:611–617`, `app/core/views.py:635–656`, `app/core/views.py:846–848`, `app/core/services/painel_op.py:274–277`, `app/core/views.py:354–356`

**Censo.** O diretório foi lido com `--no-index`. SHA pelo Git e permissões efetivas no banco [nao verificado]. A busca ampla retornou **3.567 linhas brutas**, das quais **630** após retirar testes e migrações. A busca literal de `Posto.objects` retornou **55 linhas** com o mesmo filtro. Os totais do resumo contam cada lista ou bloco de KPI uma vez por categoria. Página, fragmentos e lotes que compartilham a montagem ficam na mesma linha. `app/core/views.py:605–621`, `app/core/views.py:632–656`

```bash
git grep -n -w --no-index -e Posto -e PostoSupervisor -e get_postos_visiveis \
  -e posto_set -e postos -e 'posto__[[:alnum:]_]*' \
  -e 'colaborador__posto[[:alnum:]_]*' \
  -- '*.py' '*.html' '*.js' '*.sql' '*.sh' | wc -l

git grep -n -w --no-index -e Posto -e PostoSupervisor -e get_postos_visiveis \
  -e posto_set -e postos -e 'posto__[[:alnum:]_]*' \
  -e 'colaborador__posto[[:alnum:]_]*' \
  -- '*.py' '*.html' '*.js' '*.sql' '*.sh' \
  ':!**/tests/**' ':!**/migrations/**' ':!**/test*.py' | wc -l

git grep -n -w --no-index -F 'Posto.objects' \
  -- '*.py' ':!**/tests/**' ':!**/migrations/**' ':!**/test*.py' | wc -l
```

### (a) Tela, KPI, export ou API que abastece usuário

Nas linhas com ação RBAC, vale a permissão efetiva da conta ou o passe de superusuário. Os perfis entre parênteses são os padrões de semeadura. **Copiloto** indica login e qualquer ação da união do mapa, com acesso de serviço por token. O pedido ao serviço leva cliente, pergunta e histórico. `app/colaboradores/mixins.py:322–331`, `app/colaboradores/mixins.py:354–386`, `app/core/ia_acoes.py:22–69`, `app/core/views_ia.py:857–866`, `app/core/views_ia.py:907–910`, `app/api/views_mensageria.py:33–38`

| Arquivo:linha | Função/view | O que chega ao usuário | Juiz? | Acesso |
|---|---|---|---|---|
| `app/core/views.py:652` | `painel_operacional` | Total global de ativos usado no KPI de cobertura, sem escala e percentual. | Não | Login + `ver_painel_situacional` (`supervisao`, `dp`, `ti`). `app/core/views.py:624–627` |
| `app/core/views.py:846` | `painel_tv` | Lista de postos ativos e cobertura por posto, com empresa opcional. | Não | Login + `ver_painel_situacional` (`supervisao`, `dp`, `ti`). `app/core/views.py:752–755` |
| `app/core/services/painel_op.py:274` | `montar_painel_operacional` | Cartões por posto, com cobertura, pessoas em turno, geofence e chamados. Abastece página e lotes. | Não | Login + `ver_painel_situacional` (`supervisao`, `dp`, `ti`). `app/core/views.py:592–617`, `app/core/views.py:624–640` |
| `app/core/busca.py:173` | `_posto` → `buscar` | Autocomplete de posto para âncora de pauta. A mesma busca resolve candidatos no Copiloto. | Não | Login + GET + `is_staff` na busca web. Copiloto na busca de semana. `app/core/views.py:87–103`, `app/templates/core/_copiloto.html:507–520`, `app/api/views_mensageria.py:2084`, `app/api/views_mensageria.py:2110–2117` |
| `app/core/views_config.py:530` | `saude_sistema` | Total de postos ativos. | Não | Login + `ver_saude_sistema` (`ti`). `app/core/views_config.py:512–515` |
| `app/colaboradores/views.py:275` | `painel_vinculo` | Seletor de postos ativos no painel lateral de vínculo. `app/templates/colaboradores/partials/painel_vinculo.html:120` | Não | `ver_cadastro` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:268–271` |
| `app/colaboradores/views.py:709` | `lista_postos` | Cadastro filtrável por empresa, praça e status, com total de pessoas ativas por posto. `app/colaboradores/views.py:710–735`, `app/templates/colaboradores/partials/_postos_tabela.html:29` | Não | Login + `ver_postos` (`supervisao`, `ti`). `app/colaboradores/views.py:705–708` |
| `app/colaboradores/views.py:626` | `painel_posto` | Lista e total de pessoas ativas no posto aberto. Inclusão e remoção reapresentam o painel. `app/templates/colaboradores/partials/painel_posto.html:45–47`, `app/colaboradores/views.py:679`, `app/colaboradores/views.py:702` | Não | Login + `ver_postos` e `ver_cadastro` (`supervisao`, `ti`). `app/colaboradores/views.py:619–627` |
| `app/colaboradores/views.py:1147` | `admitir_colaborador` | Seletor de postos ativos na admissão. `app/templates/colaboradores/admitir.html:80` | Não | `editar_cadastro` (`dp`, `ti`). `app/colaboradores/views.py:1143–1145` |
| `app/colaboradores/views.py:1290` | `editar_colaborador` | Seletor de postos ativos na edição. `app/templates/colaboradores/editar.html:219` | Não | Login + `editar_cadastro` (`dp`, `ti`). `app/colaboradores/views.py:1284–1287` |
| `app/colaboradores/views.py:1816` | `lista_beneficios` | Sugestões de nomes distintos de postos ligados a colaboradores ativos. `app/colaboradores/views.py:1817–1819`, `app/templates/colaboradores/beneficios_lista.html:57` | Não | Login + `ver_beneficios` (`dp`, `ti`). `app/colaboradores/views.py:1727–1730` |
| `app/templates/colaboradores/empresas.html:40` | `lista_empresas` | `e.postos.count`, total de postos por empresa. | Não | Login + `ver_cadastro` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:501–506` |
| `app/templates/colaboradores/pracas.html:31` | `lista_pracas` | `p.postos.count`, total de postos por praça. | Não | Login + `ver_cadastro` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:574–579` |
| `app/ponto/worklist.py:49`, `app/ponto/worklist.py:77` | `painel_inconsistencias_posto` | Inconsistências agrupadas por posto e total de postos com lacunas. `app/colaboradores/views.py:3098–3106` | Não | Login + `ver_inconsistencias` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:3090–3097` |
| `app/colaboradores/admin.py:32` | `PostoAdmin` | Lista do Django admin por nome, empresa, praça e status. | Não | Staff ativo com permissão Django de visualização do modelo, via admin. `app/config/urls.py:24`, `app/core/admin.py:53–75` |
| `app/colaboradores/admin.py:92` | `DeviceColaboradorAdmin` | Autocomplete de posto no cadastro de aparelho, com pesquisa por nome do `PostoAdmin`. `app/colaboradores/admin.py:32–36` | Não | Staff ativo com permissão Django de visualização de `Posto` no autocomplete. `app/config/urls.py:24`, `app/colaboradores/admin.py:74–93` |
| `app/comunicados/views.py:123` | `console` | Seletor de posto para definir destinatários de comunicado. `app/templates/comunicados/console.html:67` | Não | Login + `gerir_comunicados` (`supervisao`, `dp`, `ti`). `app/comunicados/views.py:91–100` |
| `app/escala/views_plano_folgas.py:45` | `plano_folgas` | Seletor de postos com escala ativa de colaboradores da empresa selecionada. | Não | Login + `user_passes_test` com `ver_escalas` (`supervisao`, `dp`, `ti`). `app/escala/views_plano_folgas.py:18–30` |
| `app/ferias/views.py:52` | `lista_ferias` | Sugestões de posto no filtro de férias. `app/templates/ferias/lista.html:33–35` | Não | Login + `ver_ferias` (`supervisao`, `dp`, `ti`). `app/ferias/views.py:22–25` |
| `app/inteligencia/views.py:67` | `index` | KPIs de total de postos, sem GPS e sem colaborador. `app/inteligencia/views.py:107–109` | Não | Login + `ver_dashboard_gestao` (`supervisao`, `dp`, `ti`). `app/inteligencia/views.py:24–28`, `app/inteligencia/views.py:53–55` |
| `app/inteligencia/views.py:213` | `api_kpi` | Listas dos três modais de postos em Inteligência. `app/inteligencia/views.py:300–316` | Não | Login + `ver_dashboard_gestao` (`supervisao`, `dp`, `ti`). `app/inteligencia/views.py:24–28`, `app/inteligencia/views.py:200–202` |
| `app/relatorios/views.py:909` | `filtro_search_ajax` | Autocomplete de postos no caderno de espelhos, com quantidade de pessoas por opção. `app/relatorios/views.py:873–879`, `app/relatorios/views.py:909–914` | Não | `ver_relatorios` (`supervisao`, `dp`, `ti`). `app/relatorios/views.py:885–886` |
| `app/relatorios/views.py:1567` | `relatorio_builder` | Seletor de postos das empresas retornadas por `empresas_visiveis()`. `app/templates/relatorios/builder.html:24–25` | Não | Login + `ver_relatorios` (`supervisao`, `dp`, `ti`). `app/relatorios/views.py:19–22`, `app/relatorios/views.py:1494–1497` |
| `app/relatorios/views.py:1504`, `app/relatorios/views.py:1427` | `_grupos_por_posto` → `relatorio_builder` | CSV e PDF opcionais agrupados pela lotação cadastral, com total por grupo no PDF. `app/relatorios/views.py:1484–1488`, `app/relatorios/views.py:1547–1562` | Não | Login + `ver_relatorios` (`supervisao`, `dp`, `ti`). `app/relatorios/views.py:19–22`, `app/relatorios/views.py:1494–1497` |
| `app/relatorios/views.py:1650` | `_pilulas` → `ranking_furos` | Filtro de posto com percentual de furos e quantidade de colaboradores. `app/relatorios/views.py:1643–1659`, `app/relatorios/views.py:1711` | Não | `is_staff`. `app/relatorios/views.py:1662–1667` |
| `app/folha/views_retrato.py:301` | `retrato_folha` | Seletor dos postos do universo do retrato, via cadastro ou escala. `app/folha/views_retrato.py:104–121` | Não | Login + `ver_folha` (`dp`, `ti`). `app/folha/views_retrato.py:251–258` |
| `app/holerite/views.py:463` | `drawer_celula` | Seletor dos postos da célula de empresa e competência, via escala ou cadastro. `app/holerite/views.py:306–312`, `app/holerite/views.py:445–453` | Não | Login + `ver_folha` (`dp`, `ti`). `app/holerite/views.py:414–423` |
| `app/chamados/services/disputa_emissao.py:343` | `gerar_perguntas_disputa` | Opções gravadas de postos ativos da empresa para o seletor da pergunta no fio e no app. `app/chamados/services/disputa_emissao.py:448–458`, `app/templates/chamados/partials/_card_atendimento.html:153–160` | Não | Colaborador autenticado, no próprio atendimento ou na API `IsAuthenticated`. `app/chamados/views.py:566–577`, `app/api/views.py:2536–2554` |
| `app/api/views_mensageria.py:611` | `api_mensageria_saude` | Ranking de postos com pior preenchimento e contagem de postos sem medida. `app/api/views_mensageria.py:608–626`, `mensageria/nucleo/ferramentas.py:380` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:581–594` |
| `app/api/views_mensageria.py:1302` | `_postos_sem_coordenada` | Lista e total de postos ativos sem coordenadas nas pendências de cadastro. `app/api/views_mensageria.py:1271`, `mensageria/nucleo/ferramentas.py:1373` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:1207–1215` |
| `app/escala/services/semana_do_posto.py:229` | `contador_por_posto` | Ranking semanal de postos com dias sem explicação e pares prováveis. `app/api/views_mensageria.py:2091–2102` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:2067–2085`, `mensageria/nucleo/ferramentas.py:422` |
| `app/api/views_mensageria.py:2118` | `api_mensageria_semana_do_posto`, com termo | Totais de pessoas, dias sem explicação e batidas sem previsão para o posto selecionado. `app/api/views_mensageria.py:2122–2136` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:2067–2085` |
| `app/colaboradores/services/geofence_raios.py:41` | `raios_fora_do_padrao` → revisão semanal | Totais e amostras de postos com problemas de cerca ou raio. `app/colaboradores/services/geofence_raios.py:78–102`, `app/escala/services/fase_12x36.py:274`, `app/api/views_mensageria.py:2227–2232` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:2204–2216`, `mensageria/nucleo/ferramentas.py:411` |

Duas listas ficam no contexto de renderização, fora do total de saídas visíveis. `vincular_colaboradores` carrega `postos`, mas a tabela usa o posto de cada colaborador. `gestao_he` carrega as opções de posto, mas o formulário atual exibe empresa, competência e busca. `app/colaboradores/views.py:56`, `app/colaboradores/views.py:126–135`, `app/templates/colaboradores/partials/vinculo_row.html:16–21`, `app/ponto/views.py:981–989`, `app/templates/ponto/gestao_he.html:26–35`

### (b) Cron, comando, motor ou serviço interno

| Arquivo:linha | Função/entrada | Uso | Juiz? |
|---|---|---|---|
| `app/api/views_mensageria.py:439` | `api_mensageria_sinais` | Lista postos sem coordenadas para o coletor de sinais, com total de ativos por posto. `mensageria/nucleo/management/commands/coletar_sinais.py:18` | Não |
| `app/colaboradores/management/commands/backfill_municipio_posto.py:53` | `_rodar` | Varre postos ativos e conta os que têm município. `app/colaboradores/management/commands/backfill_municipio_posto.py:70–73` | Não |
| `app/inteligencia/management/commands/gerar_alertas.py:145` | `handle` | Conta postos vazios para alerta do cron. `app/config/crons.py:746` | Não |
| `app/ponto/management/commands/checklist_golive.py:77` | `handle` | Conta postos ativos, sem GPS e com nome provisório. `app/ponto/management/commands/checklist_golive.py:77–79` | Não |
| `app/ponto/management/commands/detectar_vinculo_divergente.py:36` | `handle` | Conta postos ativos sem latitude. | Não |
| `app/ponto/management/commands/reconciliar_alertas_geofence.py:32` | `handle` | Mapa de coordenadas e raios de postos para reconciliar alertas. | Não |
| `app/ponto/management/commands/zerar_dados_operacionais.py:64` | `handle` | Total de postos no inventário do comando. | Não |
| `app/ponto/services/vinculo_na_lista.py:48` | `achar` | Lista de postos geolocalizados para detectar vínculo divergente. `app/ponto/management/commands/detectar_vinculo_divergente.py:34–35` | Não |
| `app/ponto/services/pautas_do_esmeril.py:31`, `app/ponto/services/pautas_do_esmeril.py:74` | `alvo_da_lavra` → `sincronizar` | Agrupa por posto e ação e carrega os postos das pautas automáticas. | Não |
| `app/colaboradores/services/feriado_do_posto.py:95` | `presenca_em_feriado` | Percentuais por posto para o comando de sugestões de feriado. `app/colaboradores/services/feriado_do_posto.py:114–145`, `app/colaboradores/management/commands/marcar_feriado_do_posto.py:50–64` | Não |
| `app/colaboradores/management/commands/marcar_feriado_do_posto.py:112` | `_marcar` | Contagens de chamados, vínculos e células afetadas no posto escolhido. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:79–101`, `app/colaboradores/management/commands/marcar_feriado_do_posto.py:129–141` | Não |
| `app/escala/services/furos_diarios.py:118`, `app/escala/services/furos_diarios.py:159` | `ranking` | Agregado de furos no eixo posto. Chamador de produção [nao verificado]. | Não |
| `app/escala/services/meio_periodo.py:152`, `app/escala/services/meio_periodo.py:187` | `observado_meio_periodo` | Lista e total de postos com sinal de meio período, via API com token. Chamador humano [nao verificado]. `app/api/views_mensageria.py:1374–1399`, `eval/oraculo.py:77` | Não |
| `app/inteligencia/calculadores.py:38`, `app/inteligencia/calculadores.py:77` | `preenchimento_espelho` | Métrica por posto para o snapshot do cron. `app/inteligencia/calculadores.py:99–105`, `app/config/crons.py:400` | Não |
| `app/escala/services/cadastro_realidade.py:850`, `app/escala/services/cadastro_realidade.py:1170` | `lista` | Agrupamento `dados['postos']` consumido pela vigia e pelos comandos. A tela e o PDF usam posto como coluna da lista de pessoas. `app/chamados/services/vigia_fio.py:198`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:30`, `app/escala/services/cadastro_realidade.py:943–945` | Não |
| `app/ponto/management/commands/worklist_dp.py:20` | `handle` | Saída de console com lacunas por posto, pelo agrupador do painel. `app/ponto/management/commands/worklist_dp.py:22–30`, `app/ponto/worklist.py:77` | Não |
| `app/ponto/management/commands/vigiar_familia_escala.py:33` | `handle` | Reusa o diagnóstico de raio e cerca na vigia semanal. `app/escala/services/fase_12x36.py:274`, `app/colaboradores/services/geofence_raios.py:41` | Não |

### Juiz, vínculo de supervisão e praça

| Item | O que existe |
|---|---|
| Assinatura e resolução de perfil | `get_postos_visiveis(user)` retorna queryset de `Posto`. `get_perfil(user)` resolve, em ordem, superusuário como `admin_ti`, competência prioritária de Setor ativo via grupo, perfil cadastral, staff como `dp_rh` e padrão `colaborador`. `app/colaboradores/mixins.py:110–123`, `app/colaboradores/mixins.py:154–179`, `app/colaboradores/mixins.py:200–212` |
| Ramos do juiz | `admin_ti`, `dp_rh`, `dp`, `rh`, `financeiro`, `juridico`, `seguranca`, `comercial`, `ti` e `gestor_regional` veem todos os postos ativos. `supervisao` vê os ativos das empresas de seus Setores ativos de supervisão. `supervisor_posto` vê postos ativos com vínculo ativo em `PostoSupervisor`, com retorno vazio em caso de exceção. O ramo restante devolve o posto cadastral mesmo se inativo, ou vazio. `app/colaboradores/mixins.py:209–235` |
| Quem usa o juiz | `dashboard_supervisor` **sim**, diretamente. `get_colaboradores_visiveis` **sim**, nos ramos `gestor_regional` e `supervisor_posto`. `app/core/views.py:354–356`, `app/colaboradores/mixins.py:258–260` |
| `PostoSupervisor` e leitores | Modelo com FK para colaborador de perfil `supervisor_posto`, FK para `Posto`, flag `ativo` e par supervisor/posto único. As leituras ORM localizadas são o juiz e `furos_diarios.ranking` no eixo `supervisor`. Chamador de produção desse eixo [nao verificado]. `app/colaboradores/models.py:646–664`, `app/colaboradores/mixins.py:223–225`, `app/escala/services/furos_diarios.py:140–152` |
| Praça e cidade no posto | `Posto.praca` é FK obrigatória, `Posto.municipio` é FK opcional e `Posto.cidade` é texto opcional. As relações reversas de empresa, praça e município se chamam `postos`. `app/colaboradores/models.py:221`, `app/colaboradores/models.py:230–231`, `app/colaboradores/models.py:237` |
| Cadastro de praça | Existe. `Praca` tem nome, cidade e UF. Há lista com `ver_cadastro`, criação e edição com `editar_cadastro`, além de registro no Django admin. `app/colaboradores/models.py:177–180`, `app/colaboradores/urls.py:32–34`, `app/colaboradores/views.py:574–611`, `app/colaboradores/admin.py:22–29` |

## 03/12 11:16 · sessao 972b8fe4d467 · - · - · origem=Ronald (tmux)

`get_postos_visiveis(user)` fica em `app/colaboradores/mixins.py:200`. `get_perfil` resolve superuser como `admin_ti`, depois competência de Setor, perfil cadastral e fallback de staff ou colaborador (`app/colaboradores/mixins.py:154–179`). O juiz retorna todos os ativos para os perfis globais (`:209–212`), ativos das empresas dos Setores ativos da supervisão (`:213–220`), ativos dos vínculos ativos de `supervisor_posto` (`:221–228`) ou apenas o posto cadastral, mesmo inativo, com fallback vazio (`:229–235`). Aplicação direta no dashboard em `app/core/views.py:354` e indireta em `app/colaboradores/mixins.py:259`.

`PostoSupervisor` fica em `app/colaboradores/models.py:646–664`, com par único supervisor/posto e flag `ativo`. Os leitores ORM localizados são `app/colaboradores/mixins.py:223` e `app/escala/services/furos_diarios.py:143`, este último no ranking por supervisor. `app/core/portas.py:83` registra a entidade no inventário.

`Posto` tem FK obrigatória `praca` em `app/colaboradores/models.py:230`, FK opcional `municipio` em `:231` e texto opcional `cidade` em `:237`. `Praca` tem nome, cidade e UF em `:177–180`. O cadastro existe nas rotas `app/colaboradores/urls.py:32–34`, com leitura controlada por `ver_cadastro` e criação/edição por `editar_cadastro` em `app/colaboradores/views.py:574–611`, e no admin em `app/colaboradores/admin.py:22–29`.

As listas e contadores indiretos localizados, sem juiz, incluem Empresas e Praças (`app/templates/colaboradores/empresas.html:40`, `app/templates/colaboradores/pracas.html:31`), benefícios (`app/colaboradores/views.py:1816`), inconsistências por posto (`app/colaboradores/views.py:3099`, `app/ponto/worklist.py:49`), painel lateral de um posto (`app/colaboradores/views.py:626`, `app/templates/colaboradores/partials/painel_posto.html:46`), retrato da folha (`app/folha/views_retrato.py:301`), entrega de holerites (`app/holerite/views.py:463`), gestão HE (`app/ponto/services/gestao_he.py:293`, `app/ponto/views.py:986`), builder PDF/CSV agrupado (`app/relatorios/views.py:1427`, `:1486`, `:1551`, `:1562`) e autocomplete Django de aparelho (`app/colaboradores/admin.py:92`).

A mensageria entrega ao copiloto a saúde por posto (`app/api/views_mensageria.py:611`, `mensageria/nucleo/ferramentas.py:380`), pendências sem GPS (`app/api/views_mensageria.py:1302`, `mensageria/nucleo/ferramentas.py:1373`), semana por posto (`app/escala/services/semana_do_posto.py:229`, `mensageria/nucleo/ferramentas.py:422`) e revisão de geofence (`app/colaboradores/services/geofence_raios.py:41`, `app/api/views_mensageria.py:2231`, `mensageria/nucleo/ferramentas.py:411`). O login e a permissão de copiloto são conferidos em `app/core/views_ia.py:857–866` e `app/core/ia_acoes.py:63–69`.

Entre os internos, `preenchimento_espelho` gera snapshot por posto (`app/inteligencia/calculadores.py:38`, `:77`, `:100`, `app/config/crons.py:400`). A sugestão de feriado por posto é lida no comando (`app/colaboradores/services/feriado_do_posto.py:95`, `app/colaboradores/management/commands/marcar_feriado_do_posto.py:50`). A API de sinais abastece o coletor (`app/api/views_mensageria.py:439`, `mensageria/nucleo/management/commands/coletar_sinais.py:3`). O comando de worklist reaproveita o agrupador do painel (`app/ponto/management/commands/worklist_dp.py:12`), e a vigia de escala reaproveita o diagnóstico de geofence da revisão (`app/ponto/management/commands/vigiar_familia_escala.py:33`). O meio período agrupa por posto em `app/escala/services/meio_periodo.py:152`, `:188`, com API de serviço em `app/api/views_mensageria.py:1374`, e chamador humano [nao verificado].

`git grep --no-index -n -w -e Posto -e posto_set -e get_postos_visiveis -e PostoSupervisor -- '*.py' '*.html' ':!**/tests/**' ':!**/migrations/**' ':!**/test*.py' | wc -l` retornou 319 linhas de busca, entre elas 55 com `Posto.objects` [nao verificado no histórico Git].

## 03/12 11:15 · sessao fe1c41890211 · - · - · origem=Ronald (tmux)

Fora de `app/core`, identifiquei 28 sítios com saída para usuário e 12 usos internos sob a regra de uma linha por função que monta a lista ou KPI. Esse recorte inclui o Copiloto, o admin Django e seletores derivados de relações. O censo literal retornou 55 linhas com `Posto.objects` e o ampliado retornou 630 linhas candidatas, conforme os comandos enviados.

- Os contadores reversos de postos aparecem em `app/templates/colaboradores/empresas.html:40` e `app/templates/colaboradores/pracas.html:31`.
- O seletor de postos de Vínculos está no painel lateral, em `app/colaboradores/views.py:275` e `app/templates/colaboradores/partials/painel_vinculo.html:120`. A consulta de `app/colaboradores/views.py:56` só entrega o queryset ao contexto da tela principal, cujas linhas exibem o posto atual do colaborador. `app/colaboradores/views.py:121`, `app/templates/colaboradores/partials/vinculos_tabela.html:1`, `app/templates/colaboradores/partials/vinculo_row.html:16`.
- O seletor de disputa usa postos ativos da empresa do colaborador e fica gravado nas opções da pergunta, servidas no fio e na API do colaborador. `app/chamados/services/disputa_emissao.py:343`, `app/chamados/services/disputa_emissao.py:448`, `app/templates/chamados/partials/_card_atendimento.html:153`, `app/api/views.py:2538`, `app/api/views.py:2578`.
- `PostoSupervisor` tem dois leitores ORM de produção encontrados, em `app/colaboradores/mixins.py:223` e `app/escala/services/furos_diarios.py:143`. O cadastro de praça tem modelo, rotas operacionais de lista/criação/edição e registro no Django admin. `app/colaboradores/models.py:177`, `app/colaboradores/urls.py:32`, `app/colaboradores/admin.py:22`.

## 03/12 11:14 · sessao 63a283568438 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO — Sonda para `bin/sonda_leitura.sh`, com janela fixa de 21/10 a 20/11/2026. Ela lê o mensal da 0243, as células e a lavratura diária para a 0200 e as datas aprovadas da 8792. Contagens de produção e interseção com o CSV do DP [nao verificado]. [bin/sonda_leitura.sh:235–241; app/folha/export.py:388–397,437–462,844–848]

| Saída | Fonte na cópia |
|---|---|
| **S2 · total e unidade da 0243** | O export lê `FechamentoMensal.horas_intra_indenizada`. O mensal soma os períodos normais e de folga trabalhada. A sonda exige o mapeamento ativo para `0243` e inclui todos os fechamentos gravados com valor emitível pelo leitor do evento. [app/folha/export.py:434–462,836–843,1102–1109; app/ponto/services/fechamento.py:1125; app/ponto/motor_calculo_v2.py:363–370] |
| **S2 · dia, pausa, mínimo, cadastro e O49** | A indenização vem de `DiaPago`. Pausa e mínimos vêm da leitura em memória do espelho, pelos segmentos efetivos do motor e pelo juiz de turnos no partido. `intervalo_modo` é o campo que o cadastro usa para declarar pausa por duração. `pre_assinalada_no_juiz` indica que o juiz respondeu com a pausa cadastrada. A flag `intervalo_indenizavel` é lida separadamente para cruzar com a indenização gravada. Os quadrantes incluem todos os dias lavrados dos colabs de S2, inclusive os dias com zero. O vínculo ausente entra com `null`. [app/ponto/services/dia_pago.py:197–210,238–240,583–596,934–959; app/ponto/services/espelho.py:1205–1212,1239–1240; app/ponto/motor_calculo_v2.py:899–909,2005–2042,2092–2112,2964–2984,3165–3208,3433–3452; app/ponto/turnos.py:502–546; app/escala/models.py:103–110,243–250; app/ponto/juiz_batida.py:294–340; app/docs/BACKLOG.md:1488] |
| **S3 · célula, feriado e sindicato** | Trabalho e origem vêm da célula. Os marcos vêm do DNA, assim como o ciclo quando presente. O vínculo do dia resolve o ciclo quando o DNA não o traz. O feriado vem do calendário que alimenta o motor. A cláusula é consultada na data inicial da fatia da régua aplicada e o carimbo gravado sai junto. A cláusula histórica em si [nao verificado]. [app/escala/models.py:1682–1712; app/escala/alimentacao.py:228–286,334–358; app/ponto/management/commands/gerar_celulas.py:104–112; app/core/feriados.py:135–167; app/core/models.py:56–58; app/core/regua_cct.py:231–275,328–380,428–479; app/ponto/services/fechamento.py:332–339; app/ponto/models.py:376–383] |
| **S3 · horas e 22,0 h** | Os campos de hora vêm de `DiaPago`. HE100 de feriado já integra HE100. A sonda conta pares de células com 22,0 h trabalhadas, marca o subconjunto sem HE ou folga e também conta pares com 22,0 h de HE100 mais folga. HE100 zero nas células exige lavratura em todas as células selecionadas. O mensal tem contador próprio. [app/ponto/models.py:328–336; app/ponto/services/dia_pago.py:197–208,249–274,934–949; app/folha/export.py:437–460; app/ponto/services/fechamento.py:1073–1098] |
| **S4 · datas, tipo, situação e afastamento** | `datas_falta_janela` é o leitor da 8792 para a janela explícita. A sonda preserva ocorrências repetidas e conta também os dias distintos. Situação vem do cadastro e do leitor da tela na data de corte. Afastamento no período vem das ausências aprovadas do tipo que o juiz de afastamento reconhece. [app/folha/export.py:63–92,146–185,215–220,844–848; app/ponto/catalogo/ausencias.py:331–333; app/colaboradores/models.py:323–325; app/colaboradores/services/situacao_exibida.py:37–63; app/ponto/turnos.py:2785–2813; app/folha/export.py:54–60] |

Para a leitura em memória, a sonda passa **20/11/2026** onde o leitor legado de intervalo usaria a data corrente. Os valores de pausa, mínimo e régua dessa leitura descrevem os insumos disponíveis na execução. A coincidência com os insumos da lavratura original [nao verificado]. Conferi a sintaxe, as restrições estáticas e casos sintéticos de S2, S3 e S4 em memória. Execução pelo envelope contra o banco [nao verificado]. [app/ponto/juiz_batida.py:106–131,277–278,311–321; app/ponto/services/espelho.py:1014–1032,1205–1212; app/ponto/models.py:376–383]

```python
import json
from collections import Counter, defaultdict
from datetime import date
from itertools import combinations, product
from unittest.mock import patch

from colaboradores.models import Colaborador
from colaboradores.services.situacao_exibida import palavra
from core.regua_cct import fonte_da_regua, impressao_da_regua, regua_para
from escala.alimentacao import celulas_do_periodo, vinculos_dos_dias
from escala.models import CelulaDia, TipoEscala
from folha.export import (
    _feriado_no_mensal, _rubricas_map, ausencias_na_janela, datas_falta_janela,
    datas_no_periodo, eventos_do_fechamento_da_competencia, sai_pela_rescisao,
)
from ponto import juiz_batida
from ponto.catalogo.ausencias import descontam_vigentes
from ponto.models import Ausencia, DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorTurnoPartido
from ponto.services.dia_pago import _dia_de, rubricas_do_dia, soma_da_competencia
from ponto.services.espelho import autoridade_do_periodo
from ponto.turnos import TIPOS_AFASTADO, intervalos_do_turno, turnos_do_colab

ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
DATAS_S3 = tuple(date(ANO, MES, dia) for dia in (2, 15, 20))
CICLO = TipoEscala.CICLO_12x36
INTERVALO_CADASTRADO = juiz_batida.intervalo_cadastrado


def intervalo_com_data_fixa(tipo_escala, dia=None):
    # app/ponto/juiz_batida.py:126-131,277-278
    return INTERVALO_CADASTRADO(tipo_escala, dia=FIM if dia is None else dia)


def emitir(secao, **campos):
    print(json.dumps({"secao": secao, **campos}, ensure_ascii=False, default=str))


def mensais_s2(mensais):
    config = {}
    for cid, mensal in mensais.items():
        if not mensal.horas_intra_indenizada:
            continue
        empresa = mensal.colaborador.empresa
        if mensal.colaborador.empresa_id not in config:
            config[mensal.colaborador.empresa_id] = (
                _rubricas_map(empresa).get("intrajornada_diurna"),
                _feriado_no_mensal(MES, ANO, mensal.colaborador.empresa_id),
            )
        rubrica, feriado_no_mensal = config[mensal.colaborador.empresa_id]
        if rubrica and rubrica.codigo_fopag.zfill(4) == "0243":
            eventos = dict(eventos_do_fechamento_da_competencia(
                mensal, feriado_no_mensal=feriado_no_mensal,
            ))
            valor = eventos.get("intrajornada_diurna")
            if valor:
                yield cid, (valor, rubrica.tipo)


def ciclo_do_dia(celula, tipo_escala):
    congelado = (celula.dna or {}).get("tipo_ciclo") if celula else None
    return congelado if congelado is not None else (
        tipo_escala.tipo_ciclo if tipo_escala else None
    )


def medidas_intra(colab, autoridade, datas):
    resultado = autoridade.resultado
    por_dia = defaultdict(list)
    for periodo in (*resultado.periodos, *resultado.periodos_ft):
        dia = _dia_de(periodo, resultado.dia_da_jornada)
        if dia in datas and periodo.efetivo_saida is not None:
            contexto = (autoridade.contexto_por_periodo_ft.get(id(periodo))
                        or autoridade.contexto_por_dia.get(dia))
            if contexto is not None:
                por_dia[dia].append((periodo, contexto[0]))

    turnos_por_dia = defaultdict(list)
    if any(isinstance(m, MotorTurnoPartido) for pares in por_dia.values() for _, m in pares):
        for turno in turnos_do_colab(colab, INI, FIM):
            turnos_por_dia[turno.data_turno].append(turno)

    medidas = {}
    for dia, pares in por_dia.items():
        pares.sort(key=lambda item: item[0].entrada)
        partido = any(isinstance(m, MotorTurnoPartido) for _, m in pares)
        if partido:
            pausas = [par for t in turnos_por_dia[dia] for par in intervalos_do_turno(t)]
            pausa = pares[0][1]._intra_real(pausas) if turnos_por_dia[dia] else None
        else:
            pausa = sum(m._intra_real(p.intervalos_do_motor) for p, m in pares)

        normais = [(p, m) for p, m in pares if not p.folga_trabalhada]
        anteriores = {id(p): anterior for (anterior, _), (p, _) in zip(normais, normais[1:])}
        minimos = set()
        for p, motor in pares:
            if not p.minutos_intrajornada_indenizada:
                continue
            if isinstance(motor, MotorTurnoPartido):
                anterior = anteriores.get(id(p))
                if anterior is not None:
                    bruto = sum(q.minutos_trabalhados for q, m in normais if m is motor)
                    minimos.add(motor._intra_minima(anterior.saida, bruto))
            else:
                bruto = (p.efetivo_saida - p.efetivo_entrada).total_seconds() / 60
                minimos.add(motor._intra_minima(p.efetivo_entrada, bruto))
        medidas[dia] = (pausa, sorted(minimos) or None)
    return medidas


def sondar_s2(colab, valor_unidade, linhas, vinculos, celulas, autoridade, contagens):
    valor, unidade = valor_unidade
    faixa = {1.0: "1,0", 2.0: "2,0"}.get(valor, "outro")
    totais, combinacoes, quadrantes = contagens
    totais[faixa] += 1
    intra = {d: rubricas_do_dia(linha)["intra"] for d, linha in linhas.items()}
    medidas = medidas_intra(colab, autoridade, {d for d, h in intra.items() if h})
    soma = soma_da_competencia(colab, MES, ANO)
    dias = []
    for dia, horas in sorted(intra.items()):
        par = (colab.pk, dia)
        ec = vinculos[par]
        tipo = ec.tipo_escala if ec else None
        flag = tipo.intervalo_indenizavel if tipo else None
        quadrantes[bool(horas), flag] += 1
        linha = dict(data=dia, intra_indenizada_min=horas * 60, intervalo_indenizavel=flag)
        if horas:
            celula = celulas.get(par)
            intervalo = juiz_batida.periodos_do_dia(celula, tipo)["intervalo"] if celula and tipo else None
            pre = None if intervalo is None else (
                intervalo["minutos"] > 0
                and intervalo["fonte"] in ("janela declarada", "duracao declarada")
            )
            pausa, minimos = medidas.get(dia, (None, None))
            combinacoes[None if pausa is None else pausa == 0, flag, pre] += 1
            linha |= dict(
                tipo_ciclo=ciclo_do_dia(celula, tipo),
                intervalo_modo=tipo.intervalo_modo if tipo else None,
                pausa_reconhecida_min=pausa,
                minimos_exigidos_min=minimos,
                pre_assinalada_no_juiz=pre,
                fonte_intervalo_juiz=intervalo["fonte"] if intervalo else None,
            )
        dias.append(linha)
    emitir("S2", colab_id=colab.pk, total_h=valor, faixa_h=faixa, unidade_rubrica=unidade,
           soma_lavratura_comp_h=soma["horas_intra_indenizada"] if soma else None, dias=dias)


def clausula_aplicada(colab, dia, autoridade):
    contexto = autoridade.contexto_por_dia.get(dia)
    if contexto is None:
        return None, None
    motor, _ = contexto
    if motor.regua_excedente != "legais":
        return None, motor.feriado_em_dobra
    fonte, impressao = fonte_da_regua(motor), impressao_da_regua(motor)
    inicios = [
        ini for ini, fim, origem, carimbo in autoridade.regua_por_fatia
        if ini <= dia <= fim and origem == fonte and carimbo == impressao
    ]
    if not inicios:
        return None, motor.feriado_em_dobra
    ciclo = motor.escala.tipo_ciclo
    regua = regua_para(colab, inicios[-1], tipo_ciclo=ciclo)
    return regua["feriado_12x36_em_dobra"], motor.feriado_em_dobra


def sondar_s3(colab, celulas, linhas, mensal, autoridade, contagem):
    dias, lavrados = [], {}
    for cel in celulas:
        dia = cel.data
        linha = linhas.get(dia)
        clausula, dobra = clausula_aplicada(colab, dia, autoridade)
        campos = None if linha is None else {
            "horas_trabalhadas": linha.horas_trabalhadas,
            "horas_extras_50": linha.horas_extras_50,
            "horas_extras_100": linha.horas_extras_100,
            "horas_extras_100_feriado": linha.horas_extras_100_feriado,
            "horas_folga_trabalhada": linha.horas_folga_trabalhada,
        }
        if campos is not None:
            campos["horas_normais_sem_HE_ou_folga"] = (
                linha.horas_trabalhadas if not any(
                    campos[k] for k in ("horas_extras_50", "horas_extras_100",
                                        "horas_extras_100_feriado", "horas_folga_trabalhada")
                ) else None
            )
        dias.append(dict(
            data=dia, tipo_ciclo=CICLO,
            celula=dict(eh_dia_trabalho=cel.trabalha, origem=cel.origem,
                        marcos={chave: hora for _, chave, hora in cel.marcos_presentes(
                            (cel.dna or {}).get("marcos"))}),
            feriado_reconhecido=dia in autoridade.feriados,
            sindicato_feriado_12x36_em_dobra=clausula,
            motor_feriado_em_dobra=dobra,
            regua_lavrada=linha.versao_motor if linha else None,
            horas_gravadas=campos,
        ))
        if linha is not None:
            lavrados[dia] = campos

    pares_22h, pares_22h_normais, pares_22h_he100_e_folga = [], [], []
    for a, b in combinations(lavrados, 2):
        par = (lavrados[a], lavrados[b])
        if round(sum(d["horas_trabalhadas"] for d in par), 2) == 22:
            pares_22h.append((a, b))
            if all(d["horas_normais_sem_HE_ou_folga"] is not None for d in par):
                pares_22h_normais.append((a, b))
        if round(sum(d["horas_extras_100"] + d["horas_folga_trabalhada"] for d in par), 2) == 22:
            pares_22h_he100_e_folga.append((a, b))

    completo = len(lavrados) == len(celulas)
    he100_zero = all(d["horas_extras_100"] == 0 for d in lavrados.values()) if completo else None
    mensal_he100 = mensal.horas_extras_100 if mensal else None
    contagem["n"] += 1
    contagem["n_com_par_22h_trabalhadas"] += bool(pares_22h)
    contagem["n_com_par_22h_normais"] += bool(pares_22h_normais)
    contagem["n_com_par_22h_HE100_e_folga"] += bool(pares_22h_he100_e_folga)
    contagem["n_HE100_zero_nas_celulas"] += he100_zero is True
    contagem["n_sem_lavratura_em_alguma_celula"] += not completo
    contagem["n_HE100_zero_no_mensal"] += mensal_he100 == 0
    contagem["n_sem_mensal"] += mensal is None
    emitir("S3", colab_id=colab.pk, dias=dias, pares_22h_trabalhadas=pares_22h,
           pares_22h_normais=pares_22h_normais, pares_22h_HE100_e_folga=pares_22h_he100_e_folga,
           HE100_zero_nas_celulas=he100_zero, HE100_mensal_h=mensal_he100)


def sondar_s4(colab, datas, tipos_desconto):
    tipos = sorted({a.tipo for a in ausencias_na_janela(colab, tipos_desconto, INI, FIM)
                    if datas_no_periodo(a, INI, FIM)})
    afastamentos = [(a, datas_no_periodo(a, INI, FIM))
                    for a in ausencias_na_janela(colab, TIPOS_AFASTADO, INI, FIM)]
    afastamentos = [(a, ds) for a, ds in afastamentos if ds]
    perfil = dict(
        tipos=tipos, situacao_cadastro=colab.situacao,
        situacao_em_20_11=palavra(colab, dia=FIM),
        tipos_afastamento=sorted({a.tipo for a, _ in afastamentos}),
        sai_pela_rescisao=sai_pela_rescisao(colab, FIM),
    )
    emitir("S4", colab_id=colab.pk, n_datas=len(datas), n_dias_distintos=len(set(datas)),
           datas=datas, afastamentos=[
               dict(tipo=a.tipo, status=a.status, inicio=a.data, fim=a.data_fim, n_dias=len(ds))
               for a, ds in afastamentos
           ], **perfil)
    return perfil


def main():
    mensais = {m.colaborador_id: m for m in FechamentoMensal.objects.filter(
        ano=ANO, mes=MES,
    ).select_related("colaborador__empresa")}
    s2 = dict(mensais_s2(mensais))
    candidatos_s3 = list(CelulaDia.objects.filter(
        data__in=DATAS_S3, trabalha=True,
    ).order_by().values_list("colaborador_id", flat=True).distinct())
    celulas = celulas_do_periodo(sorted(set(s2) | set(candidatos_s3)), INI, FIM)
    pares_s3 = {par for par, cel in celulas.items() if par[1] in DATAS_S3 and cel.trabalha is True}
    vinculos_s3 = vinculos_dos_dias(pares_s3)
    s3 = defaultdict(list)
    for par in sorted(pares_s3):
        ec = vinculos_s3[par]
        if ciclo_do_dia(celulas[par], ec.tipo_escala if ec else None) == CICLO:
            s3[par[0]].append(celulas[par])

    linhas = defaultdict(dict)
    for linha in DiaPago.objects.filter(
        colaborador_id__in=sorted(set(s2) | set(s3)), ano=ANO, mes=MES, versao="motor",
        tipo=DiaPago.TIPO_DIA, data__range=(INI, FIM),
    ):
        linhas[linha.colaborador_id][linha.data] = linha
    vinculos_s2 = vinculos_dos_dias((cid, d) for cid in s2 for d in linhas[cid])

    tipos_desconto = descontam_vigentes()
    candidatos_s4 = list(Ausencia.objects.filter(
        status="aprovada", data__lte=FIM, tipo__in=tipos_desconto,
    ).order_by().values_list("colaborador_id", flat=True).distinct())
    colabs = Colaborador.objects.in_bulk(set(s2) | set(s3) | set(candidatos_s4))
    totais = Counter({faixa: 0 for faixa in ("1,0", "2,0", "outro")})
    combinacoes = Counter({chave: 0 for chave in product((False, True), repeat=3)})
    quadrantes = Counter({chave: 0 for chave in product((False, True), repeat=2)})
    contagem_s3 = Counter()
    with patch.object(juiz_batida, "intervalo_cadastrado", new=intervalo_com_data_fixa):
        for cid in sorted(set(s2) | set(s3)):
            colab = colabs[cid]
            autoridade = autoridade_do_periodo(colab, INI, FIM, competencia=(ANO, MES))
            if cid in s2:
                sondar_s2(colab, s2[cid], linhas[cid], vinculos_s2, celulas, autoridade,
                          (totais, combinacoes, quadrantes))
            if cid in s3:
                sondar_s3(colab, s3[cid], linhas[cid], mensais.get(cid), autoridade, contagem_s3)

    perfis, n4, n25_datas, n25_dias = Counter(), 0, 0, 0
    for cid in sorted(candidatos_s4):
        colab = colabs[cid]
        datas = datas_falta_janela(colab, INI, FIM)
        if not datas:
            continue
        n4 += 1
        perfil = sondar_s4(colab, datas, tipos_desconto)
        tem25_datas, tem25_dias = len(datas) == 25, len(set(datas)) == 25
        n25_datas += tem25_datas
        n25_dias += tem25_dias
        if tem25_datas or tem25_dias:
            perfis[json.dumps(perfil, sort_keys=True, ensure_ascii=False)] += 1

    emitir("S2_AGREGADO", n=len(s2), n_por_total=totais,
           combinacoes=[
               dict(pausa_zero=p, intervalo_indenizavel=i, pre_assinalada_no_juiz=a, n_dias=n)
               for (p, i, a), n in combinacoes.items()
           ], quadrantes_o49=[
               dict(intra_gravada=g, intervalo_indenizavel=i, n_dias=n)
               for (g, i), n in quadrantes.items()
           ])
    emitir("S3_AGREGADO", **{chave: contagem_s3[chave] for chave in (
        "n", "n_com_par_22h_trabalhadas", "n_com_par_22h_normais", "n_com_par_22h_HE100_e_folga",
        "n_HE100_zero_nas_celulas", "n_sem_lavratura_em_alguma_celula",
        "n_HE100_zero_no_mensal", "n_sem_mensal",
    )})
    grupos_25 = [dict(n=n, **json.loads(perfil)) for perfil, n in sorted(perfis.items())]
    comum = {}
    if grupos_25:
        for campo in ("situacao_cadastro", "situacao_em_20_11", "sai_pela_rescisao"):
            valores = {g[campo] for g in grupos_25}
            if len(valores) == 1:
                comum[campo] = valores.pop()
        for campo in ("tipos", "tipos_afastamento"):
            comum[campo] = sorted(set.intersection(*(set(g[campo]) for g in grupos_25)))
    emitir("S4_AGREGADO", n=n4, n_com_25_datas=n25_datas, n_com_25_dias_distintos=n25_dias,
           comum_25=comum, perfis_25=grupos_25)
    print(f"FIM S2={len(s2)} S3={len(s3)} S4={n4}")


main()
```

## 03/12 11:14 · sessao 12f7f1dafc27 · - · - · origem=Ronald (tmux)

No recorte de `app/core`, são **5 sítios de consulta para usuário e 0 internos**, contando uma vez o serviço compartilhado pelo painel e seus lotes. `git grep -n -w --no-index -F 'Posto.objects' -- app/core ':!app/core/tests'` retornou 5 linhas.

| Sítio | Função e saída | Juiz | Acesso |
|---|---|---|---|
| `app/core/busca.py:173` | `_posto`. Até 20 nomes e IDs de postos para autocomplete de âncora em Pautas. `app/core/busca.py:175-176`, `app/templates/core/_copiloto.html:507-520` | Não | Login, GET e `is_staff`. `app/core/views.py:87-103` |
| `app/core/services/painel_op.py:274` | `montar_painel_operacional`. Cartões de cobertura e contagens por posto na primeira página, fragmento e lotes. `app/core/services/painel_op.py:275-301`, `app/core/views.py:611-621,635-640,665,683-685` | Não | Login e `ver_painel_situacional`. `app/core/views.py:592-602,624-627` |
| `app/core/views.py:652` | `painel_operacional`. Total global de postos ativos, usado para calcular sem escala e percentual coberto. `app/core/views.py:650-656`, `app/templates/core/_painel_stats.html:22-24` | Não | Login e `ver_painel_situacional`. `app/core/views.py:624-627` |
| `app/core/views.py:846` | `painel_tv`. Lista de postos ativos, filtro opcional de empresa, cobertura, previsto, presente e alertas por posto. `app/core/views.py:846-848,870-899` | Não | Login e `ver_painel_situacional`. `app/core/views.py:752-755` |
| `app/core/views_config.py:530` | `saude_sistema`. Contador global de postos ativos. `app/templates/core/config/saude.html:13-14` | Não | Login e `ver_saude_sistema`. `app/core/views_config.py:512-515` |

`ver_painel_situacional` é semeada para `supervisao`, `dp` e `ti` no código atual. A migração inicial de grupos existentes dava essa ação a `supervisao` e `ti`. `ver_saude_sistema` é semeada para `ti`. `tem_acao` aceita superusuário ou a permissão efetiva da conta. Permissões cadastradas no banco [nao verificado]. `app/colaboradores/mixins.py:322-331,354-377`, `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:17-20,35-38`

Como referência, `dashboard_supervisor` usa o juiz para o contador de postos sob responsabilidade. Login e `ver_dashboard_gestao`. `app/core/views.py:338-356,430-431`, `app/templates/core/dashboard_supervisor.html:8`

`get_postos_visiveis(user)` resolve o perfil por superusuário (`admin_ti`), competência prioritária de setor ativo, perfil do colaborador, legado staff (`dp_rh`) e padrão `colaborador`. Devolve todos os ativos para `admin_ti`, `dp_rh`, `dp`, `rh`, `financeiro`, `juridico`, `seguranca`, `comercial`, `ti` e `gestor_regional`. `supervisao` recebe ativos das empresas de seus setores ativos. `supervisor_posto` recebe ativos dos vínculos ativos em `PostoSupervisor`, ou vazio em exceção. O ramo restante devolve o próprio posto sem exigir atividade, ou vazio. `app/colaboradores/mixins.py:110-123,154-179,200-235`

`PostoSupervisor` tem FKs de colaborador supervisor e posto, marca de atividade e unicidade do par. Os leitores diretos localizados são o juiz e o eixo supervisor do ranking de furos. Chamador de produção desse eixo [nao verificado]. `app/colaboradores/models.py:646-664`, `app/colaboradores/mixins.py:223-225`, `app/escala/services/furos_diarios.py:123,140-152`

`Posto` tem FK obrigatória `praca`, FK opcional `municipio` e campo de texto `cidade` opcional. Há cadastro de praça com lista, criação e edição, mais registro no Django admin. `app/colaboradores/models.py:177-191,219-237`, `app/colaboradores/views.py:574-612`, `app/colaboradores/urls.py:31-34`, `app/colaboradores/admin.py:22-29`

Casos fora de `core` comunicados para consolidação incluem os contadores de postos por empresa e praça, o filtro de postos de Benefícios e os consumidores do admin. `app/templates/colaboradores/empresas.html:40`, `app/templates/colaboradores/pracas.html:31`, `app/colaboradores/views.py:1816-1820`, `app/templates/colaboradores/beneficios_lista.html:57`, `app/colaboradores/admin.py:32-36,92`

## 03/12 11:13 · sessao f7959042da50 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

**RESUMO — O C7 agora retira em memória a marca “Sem leitura” do laço de datas. A catraca registrou `19/19 mortos` e o módulo sem banco passou `18/18`, ambos com `rc=0`.** `app/chamados/tests/e3_r3_c14_mutantes.py:60`, `app/chamados/tests/e3_r3_c14_mutantes.py:103`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:3`

| Item | Sítio | rc |
|---|---|---|
| C7 na base | `app/chamados/tests/e3_r3_c14_mutantes.py:90` | `1` — alvo antigo ausente, `0/1 mortos` |
| RED do C7 | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440` | Catraca `0` — `MORTO`, uma falha de asserção e zero erros |
| Catraca completa (`python3 -m chamados.tests.e3_r3_c14_mutantes`) | `app/chamados/tests/e3_r3_c14_mutantes.py:103` | `0` — `TOTAL: 19/19 mortos` |
| Módulo sem banco | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:3` | `0` — `Ran 18 tests`, `OK` |

O mutante apaga `{% elif d in retrato_linha.dias_sem_leitura %} · Sem leitura`. O conjunto passa a conter só `dias_sem_porta`, e a asserção aponta a ausência de `dias_sem_leitura`. A docstring de `_grupo` descreve as duas marcas. `app/templates/folha/_retrato_o_que_fazer.html:46`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440`, `app/folha/fora_da_folha.py:99`

Certificação pelo Code e pelo opus verificador [nao verificado].

```text
Retargeta o mutante C7 para a marca Sem leitura do drawer

OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
LEI-AKITA: origem=app/docs/PROMPTS.md:2315 e app/folha/fora_da_folha.py:99, testemunha=app/templates/folha/_retrato_o_que_fazer.html:46, RED=ausência de dias_sem_leitura em app/chamados/tests/test_e3_r3_c14_sem_banco.py:440, quem-mais-le=app/folha/retrato_folha.py:1266 e app/folha/vigia_retido_calado.py:84, juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 11:12 · sessao cc45586ae310 · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 1

**Texto que promete o que o código não faz.** O `OK` ainda diz que “o resto vai a trava com ROTA VM”. A chamada sem `--dir` pula o bloco que emite esse diagnóstico e segue pelo caminho local. A inteira com motivo inválido sai com `rc 2` antes da trava, como o próprio selo exige. O `OK` também põe `3 ou 75 vira 1` no parêntese que inclui o pouso. Essa conversão só é executada no recorte e no `pre-opus`. `bin/tests/test_suite_rota_pista.sh:241–246,530` · `bin/suite.sh:302–309,357,654–677,683–692,758–761,820`

O cabeçalho novo descreve os ramos pedidos. `bin/tests/test_suite_rota_pista.sh:10–13`

- No recorte e no `pre-opus`, o aceite vem do ID válido. Com recibo e log validados, a rota devolve o `rc` do job, convertendo `3` e `75` em `1`. `bin/suite.sh:542–548,611–649,675–691`
- No pouso aceito, certificador `1` com `espera` efetivo `0` ou vermelho remoto provado encaminham para a trava. `bin/suite.sh:574–582,654–672,683–691,758–761`
- `--seco` sai antes da rota e da trava. Após o aceite, recusa sem prova e falha de transporte que impede validar a coleta encerram com `ERRO-INFRA PISTA`, `rc 71`. `bin/suite.sh:312–319,357–358,605–617,625–635,665–673,683–691`

**Nenhuma asserção mudou.** Ao reverter em memória os dois trechos do anexo, o hash do arquivo voltou ao blob anterior indicado no diff. Mudaram os comentários e a mensagem de sucesso. A condição que emite `OK` e o `exit "$falhou"` são os mesmos. `delta.diff:2,5–22` · `bin/tests/test_suite_rota_pista.sh:530–531`

## 03/12 11:09 · sessao e8e045f613a6 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

**RESUMO — O teste C14 agora exige `dias_sem_porta` e `dias_sem_leitura`, e a docstring de `_grupo` descreve as duas marcas do drawer. Os 18 testes do módulo passaram (`rc=0`).** `app/chamados/tests/test_e3_r3_c14_sem_banco.py:3`, `:436`, `app/folha/fora_da_folha.py:99`, `app/templates/folha/_retrato_o_que_fazer.html:46`

| Item | Sítio | Lei | rc |
|---|---|---|---|
| Base c3 | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440` | DESENHOS-DA-NOITE (2)(A), `app/docs/PROMPTS.md:2315` | `1` — o esperado antigo rejeitava `dias_sem_leitura` |
| Teste corrigido e checagem da docstring | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:436`, `:441`, `app/folha/fora_da_folha.py:99` | (2)(A) atribui “sem leitura (sistema)” à ESTRUTURA. L-099 atribui dono às divergências. `app/docs/PROMPTS.md:2315`, `app/docs/RELATO-ARQUIVO.md:31147` | `0` — 1/1 |
| Módulo sem banco | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:3` | Mesmo contrato C14 | `0` — 18/18 |
| Mutante do drawer | Em memória, retirei o ramo `{% elif d in retrato_linha.dias_sem_leitura %} · Sem leitura`. `app/templates/folha/_retrato_o_que_fazer.html:46`, `app/chamados/tests/e4_catracas.py:8` | DESENHOS-DA-NOITE (2)(A), `app/docs/PROMPTS.md:2315` | `1` — uma falha de asserção pela ausência de `dias_sem_leitura`, zero erros. `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440` |

O mutante preexistente `C7_grupo_promete_marca` também retornou `rc=1`, por procurar uma frase ausente na docstring. O RED da tabela veio da retirada do ramo do template. `app/chamados/tests/e3_r3_c14_mutantes.py:60`, `:91`, `app/folha/fora_da_folha.py:99`

Certificação pelo Code e pelo opus [nao verificado].

```text
Alinha o teste C14 e a docstring às marcas do drawer [nao verificado]

OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
LEI-AKITA: origem=app/docs/PROMPTS.md:2315 e app/folha/fora_da_folha.py:228, testemunha=marcas por data em app/templates/folha/_retrato_o_que_fazer.html:46, RED=app/chamados/tests/test_e3_r3_c14_sem_banco.py:440, quem-mais-le=lavrador em app/folha/retrato_folha.py:1266 e vigia em app/folha/vigia_retido_calado.py:84, juizes novos=0, padrao=Single Source of Truth
```

## 03/12 11:07 · sessao b319724158a4 · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO — Retirei a entrada obsoleta da lista de relógio e regenerei os diagramas na cópia. Só `testes_sem_relogio.txt` e `MAPA.md` ficaram no diff. Os três testes afetados e os dois módulos completos passaram na execução local adaptada. `app/core/tests/testes_sem_relogio.txt:15` `app/docs/MAPA.md:236` `app/core/tests/test_selo_teste_sem_relogio.py:72` `app/core/tests/test_selo_diagrama_do_codigo.py:44`

| Item | Sítio | Antes | Depois | rc |
|---|---|---|---|---|
| `test_a_lista_so_encolhe` | `app/core/tests/testes_sem_relogio.txt:15` · `app/api/tests/test_chamados_v2_destino.py:20` | O teste congelado ainda constava na lista. | Entrada removida, com `@freeze_time` preservado. | `1 → 0` |
| Comparação dos diagramas | `app/core/tests/test_selo_diagrama_do_codigo.py:44` · `app/docs/MAPA.md:236` | Mapa com 171 portas e 150 sem `registrar_log` na view. | Mapa regenerado com 172 e 151. `ARQUITETURA.mmd` idêntico byte a byte. | `1 → 0` |
| Aresta a mais no `.mmd` | `app/core/tests/test_selo_diagrama_do_codigo.py:85` · `app/core/tests/test_selo_diagrama_do_codigo.py:98` | Após restaurar o `.mmd`, o mapa ainda divergia. | O selo rejeitou a aresta plantada e aceitou os artefatos restaurados. | `1 → 0` |
| Rota de correção | `app/chamados/views.py:1338` · `app/core/portas_da_tela.py:53` · `app/core/portas_da_tela.py:123` | Fora do censo. | Conta como porta de escrita sem `registrar_log` na view. A trilha de negócio é gravada pelos escritores abaixo. | Gerador `0` |
| Módulos completos | `app/core/tests/test_selo_teste_sem_relogio.py:66` · `app/core/tests/test_selo_diagrama_do_codigo.py:42` | Três falhas reproduzidas no recorte. | Relógio `3/3` e diagrama `21/21`. | `0` em cada módulo |

**Trilha da rota.** Escreve. `reabrir_por_colab` atualiza o contador e delega a reabertura a `reabrir_para_correcao`, que grava o ato com autor em `DecisaoPergunta`. Havendo chamado pai, `reabrir_por_colab` também tenta gravar a nota `pedido_de_correcao` em `FollowupChamado`. No limite, `anotar_contexto` grava o carimbo e a view tenta anexar a nota `supervisao_omissa`. Esses ramos têm trilha de negócio, sem evento próprio em `LogAuditoria`. `app/chamados/views.py:1342` `app/chamados/views.py:1354` `app/chamados/views.py:1369` `app/chamados/models.py:2389` `app/chamados/models.py:2537` `app/chamados/models.py:2545` `app/chamados/models.py:4926` `app/chamados/services/disputa_emissao.py:1699` `app/chamados/services/nota.py:103` `app/core/observ.py:152`

**RED e mutantes.** Recolocar só a entrada de relógio derrubou apenas `test_a_lista_so_encolhe`. Restaurar só os contadores `171/150` derrubou apenas os dois testes de diagrama, ambos por divergência de `MAPA.md`. Cada mutante deu `rc=1`. Após restaurar a cura, o recorte e o `--check` do gerador deram `rc=0`. `app/core/tests/test_selo_teste_sem_relogio.py:74` `app/core/tests/test_selo_diagrama_do_codigo.py:46` `app/core/tests/test_selo_diagrama_do_codigo.py:98` `app/core/management/commands/gerar_diagrama.py:923`

**Execução.** O comando nativo saiu com `rc=1` no import de `django.core`. Os resultados da tabela vieram dos selos existentes via `unittest` e da mesma função `gerar()` que o selo chama, com resolução de rotas por AST em memória. Suíte Django nativa [nao verificado]. `app/manage.py:11` `app/core/tests/test_selo_diagrama_do_codigo.py:29`

```text
Encolhe a lista de relógio e regenera o mapa de portas

OBRA: E4C-F5-82-FALTA
LEI-AKITA: origem=app/core/tests/test_selo_teste_sem_relogio.py:72 + app/core/management/commands/gerar_diagrama.py:841, testemunha=app/api/tests/test_chamados_v2_destino.py:20 + app/core/portas_da_tela.py:123, RED=app/core/tests/test_selo_teste_sem_relogio.py:74 + app/core/tests/test_selo_diagrama_do_codigo.py:46 e :98, quem-mais-le=bin/placar_code.sh:458 + app/core/tests/test_selo_diagrama_do_codigo.py:36, juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 11:07 · sessao 34e7cd980b9a · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

**RESUMO — Corrigi o C5 no vigia e atualizei os testes de seis grupos. C14 segue vermelho porque a correção exige mudar o valor esperado. O conjunto dos 25 verdes [nao verificado].** `app/chamados/services/vigia_fio.py:641`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440`

| Grupo | Sítio | Produção/teste | Lei ou fonte real | rc | [nao verificado]
|---|---|---|---|---|
| C5 no vigia | `app/chamados/services/vigia_fio.py:641`, `:655` | Produção | FIO-MORTO-DONO-NA-LISTA e L-099. O vigia lê o dono lavrado por dia. `BATIDA` e `CADASTRO` vão para `fio_do_admin`. Dia da lista sem dono fica em `sem_porta/e/dia_na_lista_dono_nenhum`. `app/docs/PROMPTS.md:1670`, `app/escala/services/cadastro_realidade.py:1247`, `app/chamados/services/vigia_fio.py:202`, `:273`, `:682` | `0` com a cura, `1` com o mutante. Três asserções executadas em memória com fontes sintéticas. ORM [nao verificado]. `app/escala/tests/test_classe_d_c5_por_dia.py:265`, `:275`, `:283` |
| Lavrador do Retrato | `app/folha/tests/test_retrato_folha_quadros.py:1348`, `:1431`, `:1479` | Teste | O comando passa uma empresa com `pk`. O selo preserva o conjunto de chaves legadas e admite `tarefas_retencao`, que a lavra grava e o leitor trata como adição. `app/folha/management/commands/lavrar_retrato_folha.py:51`, `:65`, `app/folha/retrato_folha.py:1038`, `:1248`, `:1272` | `0`, 12 casos em memória. Módulo Django [nao verificado]. |
| Dias retidos nos dublês do vigia | `app/chamados/tests/test_e4c_f5_voltaC_lotes.py:62`, `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:142`, `app/chamados/tests/test_n1_perguntas_do_app.py:405`, `app/chamados/tests/test_sombra_c1_resolver_em_lote.py:55` | Teste | O retentor entrega `date` e `motivo`. Volta C usa `sem_celula` para a célula sem veredito. N1 e Sombra usam `espelho_furo` para a célula lavrada como `furo`. `app/folha/export.py:1393`, `:1437`, `:1439`, `app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/tests/test_n1_perguntas_do_app.py:341` | ORM [nao verificado]. |
| Links C11 | `app/chamados/tests/test_e3_r3_c11_sem_banco.py:47`, `:317` | Teste | LU-03. As linhas de teste levam o fio gravado e a publicação real da tarefa. Os asserts cobrem os dois dias de turno e `somente_decisao=1`. `app/folha/retrato_folha.py:1035`, `app/folha/portas_retencao.py:85`, `:89`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:928` | `0`, dois casos no recorte sem banco. |
| Instante C15 | `app/chamados/tests/test_e3_r3_c15_sem_banco.py:278` | Teste | G2. O dublê acompanha o import de `publicacao_da_retencao`. A asserção continua cobrando o mesmo dia civil na retenção e no informativo. `app/folha/fora_da_folha.py:269`, `:274`, `:279`, `:295` | `0`, módulo sem banco. |
| Marcas C14 | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440` | Teste, pendente | DESENHOS-DA-NOITE 2B e L-099. O drawer marca `dias_sem_porta` e `dias_sem_leitura`. Preservei a asserção literal conforme o brief. `app/folha/fora_da_folha.py:94`, `app/templates/folha/_retrato_o_que_fazer.html:46` | `1`, falha pelo conjunto de marcas. |
| Contagem de asserts | `app/chamados/tests/test_e4c_f5_duble_conforme.py:20` | Teste | O selo AST passa de 136 para 137 pelo assert de persistência da publicação. `app/chamados/tests/test_e4c_f5_duble_conforme.py:29`, `:49`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:930` | `0`, selo e contraprova executados por AST. Módulo Django [nao verificado]. |
| Ruff B023 | `app/chamados/tests/test_e3_r3_c5_sem_banco.py:137` | Teste | O Esmeril exige a cura na origem. A lambda recebe `tarefas` por argumento padrão, vinculado à iteração. `app/core/tests/test_contract_esmeril.py:22` | `0` na árvore com Ruff 0.17.4. Versão fixada 0.16.4 [nao verificado]. `app/requirements.txt:34` |

**Mutante C5.** Em memória, troquei `if rota and publicacao['acao']['acao'] != 'c5':` por `if rota:`, restaurando o alcance original do `continue`. Os três casos falharam por classificação como `porta_acao`, com zero erros de execução. `app/chamados/services/vigia_fio.py:641`, `:648`, `app/escala/tests/test_classe_d_c5_por_dia.py:272`, `:278`, `:285`

Os quatro casos identificados da `red_c2` deram `rc=0` em execução por AST. A execução integral e a certificação pelo Code e pelo opus [nao verificado]. A tentativa de carregar os módulos Django deu `rc=1` por dependência indisponível. `app/folha/tests/test_retrato_por_que_por_dia.py:1003`, `:1015`, `:1027`, `:1105`, `app/requirements.txt:13`

```text
Lê o dono lavrado do dia C5 no vigia e alinha os dublês ao Retrato

OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
LEI-AKITA: origem=app/escala/services/cadastro_realidade.py:1247, testemunha=dono_do_dia lido por ListaDoAdmin em app/chamados/services/vigia_fio.py:202, RED=app/escala/tests/test_classe_d_c5_por_dia.py:265/275/283, quem-mais-le=censo em app/chamados/services/vigia_fio.py:419 e tela C5 em app/escala/services/cadastro_realidade.py:1102, juizes novos=0, padrao=Single Source of Truth
```

## 03/12 11:02 · sessao 2cb63d4437a1 · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 1

**O `OK` do selo ainda descreve uma rota que `bin/suite.sh` não executa.** A mensagem diz que “o aceite nunca cai na VM”. No pouso, depois do aceite, a porta segue para a trava se o certificador devolve `1` com `espera` efetivo `0`, ou se o vermelho remoto é comprovado. A mesma mensagem diz que “o resto fica na VM”, mas `--seco` sai antes da rota e da trava. O cabeçalho novo também precisa registrar que, no recorte e no `pre-opus`, os códigos remotos `3` e `75` viram `1`. `bin/tests/test_suite_rota_pista.sh:9–11,241–246,528–529` · `bin/suite.sh:312–319,654–677,683–692,758–761`

**RED da rota e mutantes.**

- **As duas recusas cobradas no c17 foram corrigidas no teste.** Pelas asserções antigas, `recusa` e `recusa_nua` reprovam porque esperam uma ida à trava e recebem zero. Na sonda em memória da rota c18, ambas saíram `71`, com uma chamada de `espera`, zero de `log` e sem liberar a VM. O selo novo exige aceite do job, `ERRO-INFRA` desse job e o motivo específico. O literal `3 tentativas` de `recibo incompleto` também aparece após uma só tentativa, pois o `71` encerra a coleta. Execução integral com `rc 1` no c17 e `rc 0` no c18 [nao verificado]. `r.md:4` · `bin/tests/test_suite_rota_pista.sh:199–206,277–297,380,403` · `bin/suite.sh:602–617`
- **`recusa_qualquer_71` morre pelo motivo certo.** Com `imagem=` e `oom=0`, o mutante atravessa a divergência SSH `255` × recibo `71`, chama `log` uma vez e termina com o mesmo `71`. A contagem de `log` e a exigência do diagnóstico de divergência pegam a regressão. **`recusa_com_imagem` também morre.** A rota da cópia busca o log do job e imprime `rc=71 -> 71`. O mutante libera a VM antes do log, acionando a asserção de ida à trava. Confirmei esses efeitos em memória com Git e trava dublados. Todas as âncoras do c18 tiveram uma ocorrência e as substituições passaram em `bash -n`. `bin/tests/test_suite_rota_pista.sh:72–74,86–87,292–305,381,386–395,430–478` · `bin/suite.sh:611–635,675–691`
- **O selo mede efeitos da porta da cópia.** A fixture fornece respostas SSH e registra chamadas. O código real de `suite.sh` decide o aceite, o diagnóstico, a busca do log e se libera a trava. Para OOM no pouso e histórico ambíguo, as asserções cobradas no c17 continuam no selo de pouso. A régua aborta antes da suíte se um selo de host sair com erro. `bin/tests/test_suite_rota_pista.sh:29–46,147–159,277–297` · `bin/suite.sh:542–548,599–635,683–692` · `bin/tests/test_suite_pouso_na_pista.sh:487–498,559–562,609–624` · `bin/regua.sh:138–145`

**Escritas, relógio e campos.**

- **Diretório temporário.** A fixture aponta `git init`, `git commit` e `git worktree add` para a árvore criada sob `$T`. Há uma saída possível fora dos temporários: a fixture chama `--volta` e preserva `VOLTA_PORQUE` do ambiente. Se a variável apontar para fora, a porta redireciona o stderr do helper para esse caminho. Efeitos de hooks Git e escritas externas em execução [nao verificado]. `bin/tests/test_suite_rota_pista.sh:19–31,139–150,225–230,425–447` · `bin/suite.sh:210–219`
- **Segundo escritor.** No pouso vermelho, a porta publica o bloco recortado em `espera.job` e entrega esse arquivo ao juiz, que lê uma cópia privada. O mutante de reescrita continua sendo detectado pelo `cmp` do dublê. A ressalva do c17 continua válida: a asserção exige a ausência de um diagnóstico do juiz, que também pode faltar por outra falha. `bin/suite.sh:559–595,625–628,654–656` · `bin/pista_certifica.sh:26–30` · `bin/tests/test_suite_pista_c16.sh:51–59,208–212,316–322`
- **Relógio fora da borda.** O corte usa o dobro da espera e preserva a fração de meio segundo. Um `rodando desde` posterior ao `ping` ainda produz restante maior que a duração medida. Ocorrência em produção [nao verificado]. `bin/suite.sh:462–470,499–512`
- **Campo com dois significados.** No recorte, `71` pode ser o código transportado de um job com recibo válido ou a saída de infra. O selo distingue os dois pela linha `ROTA PISTA: fim` ou `ERRO-INFRA PISTA`. No pouso, o `rc` do fim da pista é o `espera` efetivo, `certifica_rc` vem do juiz e o `rc` do fim da VM vem da rodada local. `bin/tests/test_suite_rota_pista.sh:277–305,386–395` · `bin/suite.sh:357–358,574–582,654–677,820–821`

A sonda usou apenas trechos em memória, sem criar, editar ou apagar arquivos. `--red-base`, execução na pista real e bytes do lançador em produção [nao verificado].

## 03/12 10:57 · sessao 2ee380e0b0f0 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

**RESUMO — 25 blocos (18 ERROR, 7 FAIL), em 8 grupos. As causas já estão em `7a6449c79`, pai da c2. O merge-base é `8cca5719b`. A `main` local (`77523e84e`) tem os mesmos trechos relevantes da base, portanto não há commit de cura na `main` nem necessidade de recompor a cópia para estes 25.** `main:app/docs/RELATO.md:68`, `8cca5719b:app/chamados/services/vigia_fio.py:634`, `7a6449c79:app/chamados/services/vigia_fio.py:636`, `7a6449c79:app/folha/retrato_folha.py:1248`

| Grupo | Testes (n) | Causa | Da obra? | Cura | Sítio | [nao verificado]
|---|---|---|---|---|---|
| Lavrador do Retrato | **12 ERROR** em `LavradorGravaOsTresEixosTest`. Onze passam por `_monta` e um chama `montar_linhas` diretamente. `app/folha/tests/test_retrato_folha_quadros.py:1347`, `:1478` | Os testes passam `object()` como empresa. A publicação dos bloqueios passou a ler `empresa.pk`, inclusive antes de o publicador descartar um item `entra`. `app/folha/retrato_folha.py:1244`, `app/chamados/services/tarefa_do_dia.py:961` | **Sim**, em `7a6449c79`. A base só lia `empresa.pk` para destino agregado que exigia empresa. `8cca5719b:app/folha/retrato_folha.py:1284` | **Teste.** Dar `pk` ao dublê nos dois pontos, como exige a chamada real do lavrador. O selo de chaves também precisa admitir `tarefas_retencao` como adição do contrato, preservando as chaves antigas e a leitura de retratos legados. `app/folha/management/commands/lavrar_retrato_folha.py:51`, `:65`, `app/folha/retrato_folha.py:1025`, `:1272`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:929` | `app/folha/tests/test_retrato_folha_quadros.py:1347`, `:1425`, `:1478` |
| Dias retidos nos dublês do vigia | **4 ERROR**. Volta C sítios e lotes, N1 e Sombra C1. `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:142`, `app/chamados/tests/test_e4c_f5_voltaC_lotes.py:194`, `app/chamados/tests/test_n1_perguntas_do_app.py:412`, `app/chamados/tests/test_sombra_c1_resolver_em_lote.py:61` | Os dublês omitem `motivo`. O vigia passou a entregar o registro inteiro ao publicador, que exige `data` e `motivo`. A fonte real já emitia ambos. `app/chamados/services/vigia_fio.py:636`, `app/chamados/services/tarefa_do_dia.py:908`, `8cca5719b:app/folha/export.py:1395` | **Sim**, em `7a6449c79`. A base extraía a data e a convertia para `date` antes de chamar a tarefa. `8cca5719b:app/chamados/services/vigia_fio.py:583`, `:634` | **Teste.** Fornecer `data` como `date`, inclusive no dublê de lotes, e um `motivo` real compatível com o cenário. Preservar a premissa de dia sem porta e os asserts do vigia. `app/folha/export.py:1395`, `app/chamados/services/tarefa_do_dia.py:706`, `:925` | `app/chamados/tests/test_e4c_f5_voltaC_lotes.py:62`, `app/chamados/tests/test_n1_perguntas_do_app.py:405`, `app/chamados/tests/test_sombra_c1_resolver_em_lote.py:55` |
| C5 no vigia | **3 FAIL**. Premissa sem porta, dia com dono `CADASTRO` e dia sem dono. `app/escala/tests/test_classe_d_c5_por_dia.py:265`, `:275`, `:283` | `espelho_nunca_bateu` ganha `porta_acao` e dono admin pelo motivo. O `continue` do vigia pula a leitura do dono daquele dia na C5. `app/chamados/services/tarefa_do_dia.py:937`, `:941`, `app/chamados/services/vigia_fio.py:639`, `:653` | **Sim**, em `7a6449c79`. Na base, sem rota da tarefa, o dia chegava à classificação pela lista. `8cca5719b:app/chamados/services/vigia_fio.py:642`, `:656` | **Produção.** Usar o dono lavrado da lista por dia para autorizar o destino C5 e preservar o balde `fio_do_admin` quando a lista tem `BATIDA` ou `CADASTRO`. Dia da lista sem dono segue em `sem_porta/e/dia_na_lista_dono_nenhum`. É o contrato `FIO-MORTO-DONO-NA-LISTA`, sobre a L-099. `app/docs/PROMPTS.md:1670`, `app/chamados/services/vigia_fio.py:202`, `:273`, `:680` | `app/chamados/services/tarefa_do_dia.py:937`, `app/chamados/services/vigia_fio.py:636` |
| Links C11 | **2**. Um FAIL no calendário e um ERROR no link de ausência. `app/chamados/tests/test_e3_r3_c11_sem_banco.py:52`, `:315` | Os testes entregam só `colab` e `acoes`. A guarda nova exige fio com dono, inclusive na leitura legada, e devolve `[]`. `app/folha/retrato_folha.py:1025`, `:1035` | **Sim**, em `7a6449c79`. A guarda da base exigia apenas `colab`. `8cca5719b:app/folha/retrato_folha.py:1035` | **Teste.** Usar linha lavrada com dono e publicação real da tarefa, como no teste LU-03 de persistência. Manter a prova dos dois dias de turno e de `somente_decisao=1`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:901`, `:928`, `app/folha/portas_retencao.py:85`, `:112` | `app/chamados/tests/test_e3_r3_c11_sem_banco.py:52`, `:315` |
| Instante da borda C15 | **1 ERROR** em `test_RED_o_que_segura_entrega_o_dia_do_instante_as_duas_portas`. `app/chamados/tests/test_e3_r3_c15_sem_banco.py:268` | O módulo simulado oferece `porta_da_tarefa`. `o_que_segura` passou a importar `publicacao_da_retencao`, antes de examinar a lista vazia. `app/chamados/tests/test_e3_r3_c15_sem_banco.py:278`, `app/folha/fora_da_folha.py:269` | **Sim**, em `7a6449c79`. A base importava `porta_da_tarefa`. `8cca5719b:app/folha/fora_da_folha.py:291` | **Teste.** Atualizar o dublê do import e manter o assert G2 de que retenção e informativo recebem o mesmo dia civil do `agora` da borda. `app/chamados/tests/test_e3_r3_c15_sem_banco.py:282`, `app/folha/fora_da_folha.py:273`, `:279`, `:295` | `app/chamados/tests/test_e3_r3_c15_sem_banco.py:278` |
| Marcas por data C14 | **1 FAIL** em `test_RED_grupo_nao_promete_marcar_o_que_a_tela_nao_marca`. `app/chamados/tests/test_e3_r3_c14_sem_banco.py:436` | O teste espera só `dias_sem_porta`. O drawer também marca `dias_sem_leitura`. `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440`, `app/templates/folha/_retrato_o_que_fazer.html:46` | **Sim**, em `7a6449c79`. A base só marcava `dias_sem_porta`. `8cca5719b:app/templates/folha/_retrato_o_que_fazer.html:46` | **Teste.** Esperar as duas marcas e manter a checagem da docstring. O contrato `DESENHOS-DA-NOITE 2B` + L-099 preserva os dois tipos de dia na linha mista, e `_grupo` documenta a marca junto à data. `app/folha/fora_da_folha.py:94`, `:99` | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440` |
| Contagem de asserts | **1 FAIL** no subteste `test_e3_degrau_dono_e_porta`. `app/chamados/tests/test_e4c_f5_duble_conforme.py:77` | A obra acrescentou o assert de persistência de `tarefas_retencao`. O contador AST dá 137 na obra e 136 no merge-base e na `main`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:930`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:20`, `:29` | **Sim**, em `7a6449c79`. `7a6449c79:app/chamados/tests/test_e3_degrau_dono_e_porta.py:930` | **Teste.** Atualizar a referência de 136 para 137 e manter o assert novo, conforme o contrato do selo de contagem. `app/chamados/tests/test_e4c_f5_duble_conforme.py:14`, `:49` | `app/chamados/tests/test_e4c_f5_duble_conforme.py:20` |
| Ruff | **1 FAIL** em `test_ruff_zero`. `app/core/tests/test_contract_esmeril.py:22` | B023. A lambda captura `tarefas`, variável do laço, sem vinculá-la na assinatura. `app/chamados/tests/test_e3_r3_c5_sem_banco.py:129`, `:137` | **Sim**, em `7a6449c79`. A base usava um dublê de `_porta` com `side_effect`. `8cca5719b:app/chamados/tests/test_e3_r3_c5_sem_banco.py:135` | **Teste.** Vincular o valor da iteração com `lambda c, d, tarefas=tarefas: tarefas[d]`, conforme o contrato Esmeril de corrigir na origem. `app/core/tests/test_contract_esmeril.py:24` | **`app/chamados/tests/test_e3_r3_c5_sem_banco.py:137:82`** |

A atribuição à base é por comparação de código. Resultado de uma inteira no merge-base ou após as curas [nao verificado].

## 03/12 10:56 · sessao e0e43724d05a · E4C-F5-82-FALTA · leitura · origem=Code

RESUMO — A c18 deixou uma entrada obsoleta na lista de relógios e fez o censo contar uma rota web já existente. A mesma divergência em `MAPA.md` explica os dois selos de diagrama. `app/api/tests/test_chamados_v2_destino.py:20` `app/core/tests/testes_sem_relogio.txt:15` `app/chamados/views.py:1338` `app/core/management/commands/gerar_diagrama.py:923`

| Falha | Causa | Da obra? | Cura | Sítio |
|---|---|---|---|---|
| `test_a_lista_so_encolhe` | O `freeze_time` faz o varredor devolver zero para o arquivo inteiro. A entrada ficou na lista e caiu em `lista − soltos`. `app/core/tests/test_selo_teste_sem_relogio.py:28–35,72–74` | **c18.** Ela congelou a classe e o `timezone.now()` novo já roda sob esse congelamento. Na c16 e em `c4b20682b`, o `localdate()` antigo ainda era detectado e a entrada era válida. `app/api/tests/test_chamados_v2_destino.py:20,43,75` `dfb96e003:app/api/tests/test_chamados_v2_destino.py:41` `c4b20682b:app/api/tests/test_chamados_v2_destino.py:37` | A obra mantém `@freeze_time('2026-10-20 12:00:00')` e retira a entrada da lista. `app/api/tests/test_chamados_v2_destino.py:20` `app/core/tests/testes_sem_relogio.txt:15` | `app/core/tests/testes_sem_relogio.txt:15` |
| `test_MORDE_o_mmd_commitado_bate_com_o_codigo` | O rótulo da asserção cita o `.mmd`, mas a saída do gerador aponta `MAPA.md`. Ao aparecer `request.POST.get('chamado_id')`, a rota existente de correção passa a contar como uma porta de escrita sem trilha. `app/core/tests/test_selo_diagrama_do_codigo.py:44–47` `app/chamados/urls.py:19` `app/chamados/views.py:1338` `app/core/portas_da_tela.py:53–55,115–124` | **c18.** Na c16, em `c4b20682b` e na base ancestral `dc4b9867d`, a view barrava outros métodos com `!= 'POST'`, forma que o censo não reconhece. O import novo de `recusa_da_solicitacao_de_correcao` fica fora das portas que geram arestas. `dfb96e003:app/chamados/views.py:1325` `c4b20682b:app/chamados/views.py:1325` `dc4b9867d:app/chamados/views.py:1325` `app/chamados/views.py:1323` `app/core/management/commands/gerar_diagrama.py:45–56,209–224` | A obra roda `python3 bin/gerar_diagrama.py` na cópia da c18 e inclui o `MAPA.md` regenerado. O delta estático é **+1 porta e +1 sem trilha**. O `.mmd` coincide com o código. `bin/gerar_diagrama.py:15–16` `app/core/management/commands/gerar_diagrama.py:841–844,923–934` | `app/docs/MAPA.md:236` |
| `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo` | A falha ocorre no segundo check. O `finally` já restaurou o `.mmd` após inserir `c_gerar_celulas --> c_health_crawl`, e o check conjunto ainda encontra o `MAPA.md` divergente. `app/core/tests/test_selo_diagrama_do_codigo.py:88–98` `app/core/management/commands/gerar_diagrama.py:923–930` | **c18**, pelo mesmo efeito de `request.POST` no censo. `app/chamados/views.py:1338` `app/core/portas_da_tela.py:53–55` | A mesma regeneração do mapa pela obra resolve a causa dos dois selos. `app/core/management/commands/gerar_diagrama.py:920–934` | `app/core/tests/test_selo_diagrama_do_codigo.py:98` `app/docs/MAPA.md:236` |

## 03/12 10:44 · sessao 7507406e6e8e · FIO-DUP · construtor · origem=Code

RESUMO — FIO-DUP c5 ajustada em três arquivos de teste. O selo e o OS6 passaram com `rc=0`. Os mutantes `botao` e `update` deram `rc=1` por escrita fora da porta. O recorte completo e a inteira seguem [nao verificado]. [S143 e O168](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_fio_disputa_resolvido.py:118) · [BUG 31](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_laco_hx_x_bug31.py:133) · [Selo](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/e4b_c12_ast.py:18) · [OS6](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_os6_turno_aberto_saida.py:90) [nao verificado]

| Item | Arquivo | Antes | Depois | rc |
|---|---|---|---|---|
| S143 e O168 | [test_fio_disputa_resolvido.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_fio_disputa_resolvido.py:118) | A resposta da fixture retinha o fecho antes do signal, conforme a triagem. | A pergunta muda exercita `reconciliar()`, o carimbo e o fecho da disputa nas três classes. O caso novo usa relógio fixo e exige retenção da resposta sem veredito mesmo com o marco aceso. | `1` no import |
| BUG 31 | [test_laco_hx_x_bug31.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_laco_hx_x_bug31.py:133) | O MORDE exigia que o pai fechasse. | Com relógio fixo, exige o crédito no destino vivo, lista vazia para o pai e retenção do pai na integração com a trilha O168. | `1` no import |
| Selo e identidade | [e4b_c12_ast.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/e4b_c12_ast.py:18) · [test_e4b_c12_selo.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_selo.py:22) · [test_e4b_c12_base_sitio_mudou.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:52) | Sete coordenadas antigas provocavam oito falhas de asserção. | As sete chamadas mantêm função, alvo e argumentos. `CORPO` tem 9 entradas e `EXCECOES` está vazia. | `1 → 0`, 16 testes | [nao verificado]
| Mutantes do selo | [test_e4b_c12_selo.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_selo.py:9) | Botão direto com `transicionar('fechado', request.user)` e escrita com `qs.update(status_local='fechado')`. | Cada mutante provocou uma falha por `Novo escritor fora da porta`. | `1` cada |
| C7 | [models.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/models.py:2113) · [test_c7_tela_admin_encerra.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_c7_tela_admin_encerra.py:786) | Fechamento por pergunta e `selecao_do_fechamento` no re-pouso `57796e460`. | Campo, sete métodos, view, migration, juízes e módulo de testes conferidos contra o re-pouso. | `0` no teste AST isolado, `1` no import do módulo |
| FECHAR3 | [test_fechar3_troca_escala_gate.py](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_fechar3_troca_escala_gate.py:436) | Casos de resposta só na origem presentes na cópia. | Execução das asserções [nao verificado]. | `1` no import |
| OS6 | [test_os6_turno_aberto_saida.py](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_os6_turno_aberto_saida.py:90) | 8 testes passaram antes do ajuste. | 8 testes passaram na árvore final. | `0 → 0` | [nao verificado]

Os quatro módulos Django pararam no import de `django.contrib` ou `django.conf`. O recorte com banco, a inteira e a repetição do smoke Chromium seguem [nao verificado]. [Imports do C7](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_c7_tela_admin_encerra.py:8) · [Configuração da suíte](/home/ronald/wt-codex-fio-dup-103832/app/config/settings/ci.py:6) · [Registro do smoke](/home/ronald/wt-codex-fio-dup-103832/app/docs/BACKLOG.md:842) [nao verificado]

**RED-CERTO para Code e opus**

- **S143.** Suprimir a chamada ao resolver no receiver. O RED esperado é o chamado resolvido com a pergunta muda ainda sem carimbo. Execução [nao verificado]. [Receiver](/home/ronald/wt-codex-fio-dup-103832/app/chamados/signals.py:121) · [Asserção](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_fio_disputa_resolvido.py:126)
- **O168 em todas as categorias.** Repor a isenção por categoria anterior à c4, ou forçar a guarda a liberar. O RED esperado é `reconciliar()` devolver `True` para `turno_aberto` com resposta sem veredito. Execução [nao verificado]. [Guarda](/home/ronald/wt-codex-fio-dup-103832/app/chamados/models.py:732) · [Asserção](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_fio_disputa_resolvido.py:143)
- **BUG 31 e origem.** Remover a exclusão do destino vivo na consulta do BUG 31 deve pôr o PK na lista do pai e derrubar a asserção de crédito. Omitir `incluir_origem=True` na carga compartilhada deve derrubar a asserção de retenção na integração. Execução [nao verificado]. [Crédito](/home/ronald/wt-codex-fio-dup-103832/app/chamados/juizes.py:2234) · [Carga compartilhada](/home/ronald/wt-codex-fio-dup-103832/app/chamados/models.py:717) · [Asserções](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_laco_hx_x_bug31.py:140)

```text
OBRA: FIO-DUP

Ajustar os testes de S143, O168 e BUG 31 e alinhar o selo à árvore c5 [nao verificado]

LEI-AKITA: origem=app/chamados/models.py (reconciliar, O168), testemunha=app/chamados/tests/test_fio_disputa_resolvido.py:118 e :133 + app/chamados/tests/test_laco_hx_x_bug31.py:133, RED=coordenadas antigas e mutantes botao/update deram rc=1; mutantes de comportamento [nao verificado], quem-mais-le=CSF (app/ponto/supra_juiz.py:578) e retratação (app/chamados/reconciliador.py:440 e :606), juizes novos=0, padrao=juiz unico
```

## 03/12 10:44 · sessao 216c73f7026e · RAMO2-B-EM-TURNO-QUE-CRUZA · construtor · origem=Code

**RESUMO — c3 com os 10 casos verdes no recorte local, `rc=0`. A c2z reproduziu os mesmos 10 vermelhos, `rc=1` (4 `FAIL`, 6 `ERROR`). Diff restrito aos dois testes.** [test_feriado_l097_c11.py:102](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_feriado_l097_c11.py:102) · [test_ramo2b_motor_reds.py:120](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_ramo2b_motor_reds.py:120) [nao verificado]

| Item | Arquivo | Antes | Depois | Regra | rc |
|---|---|---|---|---|---|
| L-097, 6 casos | [test_feriado_l097_c11.py:102](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_feriado_l097_c11.py:102) | `AttributeError` pela ausência do escritor no dublê | O dublê expõe a função estática real via AST. A nova asserção verifica a limpeza dos dois campos preenchidos. As asserções originais foram preservadas. | [L-097](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/docs/LEIS.md:115) · [motor, bloqueio](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/motor_calculo_v2.py:1682) · [motor, escritor](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/motor_calculo_v2.py:2000) | c2z `1`, c3 `0`, mutante `1` |
| Dobra de feriado, 4 subcasos | [test_ramo2b_motor_reds.py:123](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_ramo2b_motor_reds.py:123) | Esperava `(320, 240)` e falhava na HE100 de feriado | Dos 560 min trabalhados, 20 ficam na intra indenizada do 2º par. Como esse par é todo noturno, o abatimento sai do diurno do 1º. A HE100 e a HE100 de feriado ficam em `(320 − 20, 240) = (300, 240)`. | [L-110](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/docs/LEIS.md:136) · [FERIADO-C1-LEIS-2511](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/docs/PROMPTS.md:2956) · [CLT art. 71 § 4º e aplicação no motor](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/motor_calculo_v2.py:776) | c2z `1`, c3 `0`, mutante `1` |

**Mutantes em memória**

- Troquei o escritor do dublê por um `lambda` vazio. Os seis casos falharam na asserção de limpeza porque os dois campos conservaram os valores iniciais. [test_feriado_l097_c11.py:126](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_feriado_l097_c11.py:126)
- Passei zero como intervalo suprimido somente à função de dobra. Os quatro subcasos falharam na HE100 de feriado com `(320, 240)` em vez de `(300, 240)`. [motor_calculo_v2.py:2035](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/motor_calculo_v2.py:2035) · [test_ramo2b_motor_reds.py:100](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_ramo2b_motor_reds.py:100)

O recorte conjunto rodou 13 métodos com `unittest` e substitutos em memória para dependências ausentes do Django. O módulo L-097 também rodou diretamente com `unittest`, 9 métodos e `rc=0`. O recorte com Django completo e a certificação independente ficam [nao verificado]. [test_ramo2b_motor_reds.py:8](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_ramo2b_motor_reds.py:8) · [test_feriado_l097_c11.py:101](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_feriado_l097_c11.py:101) [nao verificado]

Mensagem de commit proposta. [GLOSSARIO.md:12](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/docs/GLOSSARIO.md:12) [nao verificado]

```text
OBRA: RAMO2-B-EM-TURNO-QUE-CRUZA

Exercita o escritor da base da HE no bloqueio da L-097
e corrige a expectativa da dobra de feriado pela regra escrita.

LEI-AKITA (7 e 13, juizes novos=0, padrao=escritor unico)
```

## 03/12 10:39 · sessao 2e8e55d89e9f · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO — A 8069 soma atraso e saída antecipada, a 0243 soma intervalo indenizado, a 0200 pode reunir três eventos de HE100 e a 8792 conta datas de faltas aprovadas. Os quatro sinais do DP seguem [nao verificado]. A sonda está abaixo, em texto, para respeitar a regra de só leitura. [app/folha/export.py:400–466,831–848; app/folha/export.py:215–220]

| sinal | n casos | traço comum previsto pelo código | regra Hasner arquivo:linha | hipótese DP × nosso | o que falta medir |
|---|---|---|---|---|---|
| S1 · 8069 | 59 só Hasner, 0 só Domínio, 0,11–0,23 h [nao verificado] | Uma ou mais pontas de jornada com desconto. O crédito e o teto diário podem deixar um residual pequeno. | `atraso_diurno` soma `DiaPago.horas_atraso` e `DiaPago.horas_saida_antecipada` via mensal. `app/ponto/services/dia_pago.py:197–210,291–298`; `app/ponto/services/fechamento.py:1119–1123`; `app/folha/export.py:400–416,465–466`. | Diferença no marco, na tolerância, na cobertura parcial ou no tratamento de uma batida órfã [nao verificado]. | Quais pontas compõem cada total e quais batidas e marcos o DP usou [nao verificado]. |
| S2 · 0243 | 64 só Hasner, maioria a 1,00 h [nao verificado] | Um turno acima de 6 h com mínimo de 60 min e pausa reconhecida zero pode gerar os 60 min inteiros. A soma de vários dias também pode chegar a 60 min. | `intrajornada_diurna` lê `horas_intra_indenizada`; soma `minutos_intrajornada_indenizada` dos períodos normais e de folgas trabalhadas. `app/ponto/motor_calculo_v2.py:363–370,2964–2984`; `app/ponto/services/dia_pago.py:209–210,238–240`; `app/ponto/services/fechamento.py:1125`; `app/folha/export.py:462`. | O DP pode ter tratado a pausa como pré-assinalada ou usado outro mapeamento da 243 [nao verificado]. | Um dia de 60 min ou vários dias, marcos de pausa, batidas reconhecidas e unidade no cadastro do DP [nao verificado]. |
| S3 · 0200 | 13 só Domínio, 6 a 22,00 h [nao verificado] | Plantão 12×36 pode ficar em horas normais. Folga 12×36 com previsto zero pode ter o par bloqueado pela L-097. | Eventos `hora_extra_100_diurna`, `hora_extra_feriado_diurna` e `folga_trabalhada_diurna`, conforme o mapa. Campos do dia `horas_extras_100`, `horas_extras_100_feriado` e `horas_folga_trabalhada`. `app/ponto/services/dia_pago.py:206–208,249–282`; `app/ponto/services/fechamento.py:1073–1098`; `app/folha/export.py:437–460`; `app/ponto/motor_calculo_v2.py:1604–1654`. | 22,00 h é compatível com dois plantões de 11 h líquidas. Os dias 02 e 20 são uma hipótese para uma mesma fase [nao verificado]. | Datas e evento efetivamente pagos pelo DP, CCT aplicável, fase da escala, calendário do turno e decisão HE [nao verificado]. |
| S4 · 8792 | 5 só Domínio, todos a 25 dias [nao verificado] | O TXT precisa de 25 ocorrências de datas cobertas por ausências aprovadas com efeito `desconta`, dentro do corte, e de um colaborador elegível para o mensal. | `falta_diurna` grava `len(datas)` no registro 10 e as datas nos registros 11. `DiaPago.horas_falta` tem somador próprio em horas. `app/folha/export.py:87–92,146–185,215–220,844–848`; `app/ponto/services/dia_pago.py:305–308`; `app/ponto/services/fechamento.py:1028–1030,1124`. | O DP pode ter usado outro conjunto de datas, classificado um afastamento de outro modo ou lançado pelo fluxo de rescisão [nao verificado]. | Datas que perfazem os 25 dias, status das ausências, vínculo, demissão e motivo gravado de exclusão do TXT [nao verificado]. |

O catálogo efetivo é `RubricaDominio`, com configuração ativa da empresa acima da global. O teste de exportação documenta as quatro correspondências e um override da 243 para 270. O catálogo neutro admite 243 em **horas ou dias**. O TXT guarda o valor cru e a linha não carrega a unidade. O escritor da cópia entregue é `ExportacaoDominio.registrar`, chamado pela view depois de montar o TXT com os fechamentos lidos naquele ato. [app/folha/models.py:46–62,173–188,261–272; app/folha/export.py:34–45,241–252,1102–1109; app/folha/tests/test_sm1_monster_export.py:72–83; app/folha/views.py:215–220,270–276,303–308]

### S1 · De onde saem os minutos

- **Atraso** é a entrada real menos o marco de entrada. **Saída antecipada** é o marco de saída menos a saída real. A régua de pontualidade aceita a diferença inteira quando passa de **10 min por ponta**. Se as duas pontas indicam que o cadastro não descreve o turno, o juiz devolve zero. A constante de 20 min/dia está declarada, mas o ramo de desconto usa as comparações por ponta. [app/ponto/motor_calculo_v2.py:47–61,2170–2210]
- **O par 5 min por marcação / 10 min por dia do art. 58 §1º não é aplicado à 8069.** Esses defaults existem na CCT, onde ambos estão declarados sem efeito no cálculo. O teto diário de 10 min tem uso no cálculo de HE. A tolerância de pontualidade entra **antes** da soma da 8069. Cobertura parcial, teto do previsto menos o realizado e crédito no próprio dia podem reduzir o que chega ao mensal. [app/core/models.py:59–62; app/core/regua_cct.py:72–79; app/ponto/motor_calculo_v2.py:1275–1336,2206–2210,3044–3048,3602–3608; app/ponto/services/fechamento.py:1119–1123]
- **Espúria** não tem parcela de desconto própria. A ata registra horários de órfãs e o motor exclui batidas retratadas da apuração. Uma batida órfã pode ajudar a explicar o pareamento, mas os campos gravados da 8069 não atribuem a ela um número de minutos. [app/ponto/services/cartorio.py:749–766; app/ponto/turnos.py:2941–2967; app/ponto/motor_calculo_v2.py:3253–3283; app/folha/export.py:400–416]

### S2 · Quatro caminhos a conferir

- **Intervalo sem batida completa.** No 12×36, o motor recorta as pausas à janela efetiva. Para turno acima de 360 min, calcula `máximo(0, mínimo − pausa reconhecida)`. Até 10 min suprimidos são zerados. Mínimo de 60 e pausa reconhecida zero gravam 60 min. O mínimo vem do maior entre cadastro e piso do dia, com fallback à duração bruta quando falta previsto. O comercial também tem ramo de supressão. [app/ponto/motor_calculo_v2.py:69,2005–2031,2959–2984,3433–3452; app/escala/models.py:6–20]
- **Pausa entre pares.** A pausa S→E precisa pertencer ao mesmo turno e atender ao piso de reconhecimento de 15 min. O 12×36 recebe as pausas reconhecidas pelo juiz. O cálculo explícito do vão entre períodos está no `MotorTurnoPartido`, inclusive o noturno. Um vão do mesmo turno sem pausa reconhecida pode deixar o gozo em zero nesse ramo. [app/ponto/turnos.py:495–555; app/ponto/motor_calculo_v2.py:716–748,3165–3205,3735–3762]
- **Pré-assinalado.** O juiz informa o intervalo cadastrado quando faltam batidas da pausa fixa e também identifica pausa prevista por duração. O motor importa janelas com extremos reais reconhecidos. A diferença entre a política de pré-assinalação e o cálculo sem batida está registrada na L-031/L-032 e no backlog. [app/ponto/juiz_batida.py:294–339; app/ponto/motor_calculo_v2.py:716–748; app/docs/LEIS.md:79–80,194; app/docs/BACKLOG.md:2759]
- **`intervalo_indenizavel` da escala.** O juiz devolve a flag de cadastro. O motor deixa a flag fora da apuração e usa os minutos suprimidos. A flag sozinha não explica uma linha de 1,00 h. [app/escala/models.py:103–110; app/ponto/juiz_batida.py:332–339; app/ponto/motor_calculo_v2.py:899–909,2966–2984]

### S3 · Quando o feriado trabalhado deixa a 0200 sem valor

- **Plantão previsto.** Para o Hasner, a regra padrão do ciclo 12×36 é pagar o feriado como hora normal. O excedente ordinário pode gerar HE100 na parcela que passa de 120 min. Com a régua CCT habilitada e `feriado_12x36_em_dobra` aplicável, um feriado reconhecido no início do turno pode gerar a dobra sobre o trabalhado, deduzido o intervalo suprimido. Um plantão que começou na véspera pertence à véspera. A política aplicável aos casos do DP segue [nao verificado]. [app/core/regua_cct.py:428–458,473–479; app/ponto/motor_calculo_v2.py:991–1028,1942–1963,2996–3056,3888–3889]
- **Par/ímpar e célula sem indicação de feriado.** A célula gravada responde se é dia de trabalho. Sem célula, a fase vem da foto de folgas ou da âncora. Em alternância contínua, 02 e 20 ficam na mesma fase e 15 na oposta. O motor consulta o calendário carregado para o vínculo do dia. Os três feriados constam do catálogo nacional previsto pelo código. Uma ata sem rótulo de feriado, por si só, não mostra o que o motor recebeu. [app/escala/models.py:1080–1107,1290–1306,1354–1375; app/core/views_config.py:113–122; app/core/feriados.py:135–166; app/ponto/motor_calculo_v2.py:1050–1061]
- **Folga, recusa e pendência.** Com janela vigente, previsto exatamente zero e sem autorização, a L-097 pode zerar o par e a HE. A exceção automática de folga-feriado exclui o 12×36. Com escala incerta, o par pode seguir como trabalhado simples. Uma folga certa pagável pode chegar à 0200 pelo evento de folga trabalhada. A recusa registra decisão e mantém o bloqueio dos minutos. Sem decisão, pendência acima do limite pode bloquear o TXT inteiro se a trava estiver ligada. O TXT ainda depende do evento mapeado e do valor emitível. [app/ponto/motor_calculo_v2.py:1553–1559,1575–1581,1604–1654; app/ponto/calculador/regras.py:313–321,370–376,426–448; app/folha/porta_export.py:205–242,695–706; app/folha/export.py:831–843,1138–1143]

### S4 · O que pode reduzir ou retirar os 25 dias

- O contador expande cada `Ausencia` aprovada com efeito `desconta`, recorta no período da empresa e concatena as datas. Registros sobrepostos podem repetir uma data. Com corte 21, a competência 11 cobre **21/10 a 20/11**. `DiaPago.furo_apurado` registra um dia previsto com par faltante. A 8792 usa a decisão de falta aprovada. [app/folha/export.py:87–92,146–185,215–220; app/ponto/turnos.py:2871–2887; app/ponto/janelas.py:10–21,36–57; app/ponto/models.py:356–374]
- Afastamento INSS e suspensão têm efeito padrão `suprime`. Férias, atestado abonado e licenças têm efeito `abona`. Ausências pendentes ou rejeitadas ficam fora do contador. A porta de lançamento veta `falta` se o vínculo vigente responder que é dia sem jornada. O export lê as ausências aprovadas já gravadas. [app/ponto/catalogo/ausencias.py:87–104,267–281,331–333; app/folha/export.py:87–92,159–162; app/ponto/precedencia.py:501–543]
- `situacao=afastado` por si só mantém a pessoa no universo do fechamento. `desligado` sem data de demissão ou com demissão anterior ao início fica fora desse universo. Demissão até o fim do corte vai para rescisão, inclusive quando o fechamento mensal existe. Código inválido ou ausente, férias com batida, cadastro zero com batida, espelho retido e rubrica sem homologação também podem retirar a pessoa do TXT. [app/ponto/services/fechamento.py:490–507; app/folha/export.py:54–60,974–1000,1077–1097]

### Sonda

**Caminho solicitado** `logs/INVENTARIO-PELA-REGRA/contraste1/sonda.py`. O arquivo não foi criado, e a sonda não foi executada. A sintaxe foi conferida em memória. Execução contra a base e identidade da árvore pelo hash informado seguem [nao verificado].

Com a conexão PostgreSQL de leitura já configurada para o cliente, o comando a partir da raiz é o seguinte. A sonda usa o schema `juliani`, como a porta de leitura do repositório. [app/requirements.txt:21; bin/sonda_leitura.sh:235–241]

```bash
PYTHONPATH=app python3 -B logs/INVENTARIO-PELA-REGRA/contraste1/sonda.py /caminho/restrito/casos.txt
```

Para S1/S2, `sinais_por_valor_cru` marca candidatos no TXT vigente. A unidade exibida vem do **cadastro atual**. O vínculo entre a cópia do TXT e o ID usa internamente empresa e código Domínio do cadastro atual, com diagnóstico de ambiguidade. Alteração histórica desse código ou da rubrica exige conferência com o CSV. Para S3/S4, linha ausente fica `null`; a sonda também mostra o mensal, as células e a lavra do dia, com seus carimbos. [app/folha/export.py:241–252,685–699,831–848; app/folha/models.py:46–62,75–86; app/colaboradores/models.py:311–325; app/ponto/models.py:314–340,376–383,457–467]

```python
import json
import re
import sys
from collections import Counter, defaultdict
from datetime import date
from pathlib import Path

from psycopg import connect
from psycopg.rows import dict_row

from core.identifiers import formatar_cpf
from folha.export import partes_da_linha
from ponto.catalogo.ausencias import CATALOGO
from ponto.janelas import periodo_apuracao

ANO, MES = 2026, 11
FERIADOS = tuple(date(ANO, MES, d) for d in (2, 15, 20))
CODIGOS = ("8069", "0243", "0200", "8792")


def ler_txt(conteudo):
    valores, faltas = defaultdict(Counter), defaultdict(list)
    dono_falta = None
    for linha in conteudo.splitlines():
        item = partes_da_linha(linha)
        if item and item["reg"] == "11" and dono_falta is not None:
            faltas[dono_falta].append(item["data"])
            continue
        dono_falta = None
        if item and item["reg"] == "10" and item["competencia"] == "202611":
            codigo, chave = item["rubrica"], item["matricula"]
            valores[chave][codigo] += item["valor"]
            if codigo == "8792":
                dono_falta = chave
    return valores, faltas


def identificar(db, caminho):
    ids, avisos = set(), Counter()
    for linha in caminho.read_text(encoding="utf-8-sig").splitlines():
        caso = linha.strip()
        if not caso:
            continue
        if re.fullmatch(r"[0-9.\s-]+", caso):
            cpf = re.sub(r"[^0-9]", "", caso)
            if len(cpf) != 11:
                avisos["entrada_invalida"] += 1
                continue
            achados = db.execute(
                "SELECT id FROM colaboradores_colaborador WHERE cpf IN (%s,%s)",
                (cpf, formatar_cpf(cpf)),
            ).fetchall()
        else:
            achados = db.execute(
                "SELECT id FROM colaboradores_colaborador WHERE lower(nome)=lower(%s)",
                (caso,),
            ).fetchall()
        if len(achados) == 1:
            ids.add(achados[0]["id"])
        else:
            avisos["sem_match" if not achados else "match_ambiguo"] += 1
    return ids, avisos


def dias_gravados(db, colab_id, datas, listar_dias_pagos):
    return db.execute("""
        WITH pago AS (
            SELECT data, lavrado_em, versao_motor, furo_apurado, minutos_previstos,
                   minutos_realizados, horas_trabalhadas, horas_extras_100,
                   horas_extras_100_feriado, horas_folga_trabalhada,
                   horas_atraso * 60 AS atraso_min, horas_saida_antecipada * 60 AS antecipada_min,
                   horas_intra_indenizada * 60 AS intra_indenizada_min, horas_falta * 60 AS falta_min,
                   detalhe->'credito_parcial_min' AS credito_parcial_min
            FROM ponto_diapago
            WHERE colaborador_id=%s AND ano=%s AND mes=%s AND tipo='dia' AND versao='motor'
        ), datas AS (
            SELECT unnest(%s::date[]) AS data UNION SELECT data FROM pago WHERE %s
        )
        SELECT datas.data, c.id IS NOT NULL AS tem_celula, c.trabalha, c.julgada_em, c.veredito,
               c.ata->'tipo_dia' AS tipo_dia, c.ata->'orfas' AS orfas,
               c.ata->'lampadas' AS lampadas, c.ata->'minutos_previstos' AS previsto_ata_min,
               c.ata->'minutos_realizados' AS realizado_ata_min,
               c.dna->'tipo_ciclo' AS ciclo, c.dna->'tipo_escala_id' AS tipo_escala_id,
               c.dna->'vinculo_id' AS vinculo_id, c.dna->'marcos' AS marcos,
               c.dna->'intervalo_livre' AS intervalo_livre, c.ausencia_id,
               p.lavrado_em, p.versao_motor, p.furo_apurado, p.minutos_previstos,
               p.minutos_realizados, p.horas_trabalhadas, p.horas_extras_100,
               p.horas_extras_100_feriado, p.horas_folga_trabalhada,
               p.atraso_min, p.antecipada_min, p.intra_indenizada_min, p.falta_min,
               p.credito_parcial_min, NULL AS espuria_min
        FROM datas LEFT JOIN pago p USING (data)
        LEFT JOIN escala_celuladia c ON c.colaborador_id=%s AND c.data=datas.data
        ORDER BY datas.data
    """, (colab_id, ANO, MES, datas, listar_dias_pagos, colab_id)).fetchall()


def contexto(db, colab_id, emp, ini, fim):
    vinculos = db.execute("""
        SELECT v.id AS vinculo_id, v.data_inicio, v.data_fim, v.ativa,
               v.data_ancora_colaborador, v.trabalha_em_feriado,
               e.id AS tipo_escala_id, e.tipo_ciclo, e.tipo_base, e.intervalo_modo,
               e.intervalo_duracao_min, e.intervalo_indenizavel
        FROM escala_escalacolaborador v JOIN escala_tipoescala e ON e.id=v.tipo_escala_id
        WHERE v.colaborador_id=%s AND v.data_inicio<=%s AND (v.data_fim IS NULL OR v.data_fim>=%s)
        ORDER BY v.data_inicio, v.id
    """, (colab_id, max(fim, FERIADOS[-1]), min(ini, FERIADOS[0]))).fetchall()
    ausencias = db.execute("""
        SELECT tipo, status, data, data_fim, minutos, hora_ini, hora_fim
        FROM ponto_ausencia WHERE colaborador_id=%s AND data<=%s
          AND (data_fim>=%s OR data_fim IS NULL) ORDER BY data,id
    """, (colab_id, fim, ini)).fetchall()
    catalogo = db.execute("SELECT codigo, efeito, fim FROM ponto_tipoausencia WHERE ativo").fetchall()
    efeitos = ({t["codigo"]: (t["efeito"], t["fim"]) for t in catalogo}
               or {k: (v[0], v[5]) for k, v in CATALOGO.items()})
    for a in ausencias:
        a["efeito_atual"], a["fim_tipo_atual"] = efeitos.get(a["tipo"], (None, None))
    ausencias = [a for a in ausencias if a["data_fim"] or a["data"] >= ini
                 or a["fim_tipo_atual"] == "indeterminado"]
    afastamentos = db.execute("""
        SELECT motivo,data_inicio,data_retorno_real FROM ferias_afastamento
        WHERE colaborador_id=%s AND data_inicio<=%s
          AND (data_retorno_real IS NULL OR data_retorno_real>=%s) ORDER BY data_inicio,id
    """, (colab_id, fim, ini)).fetchall()
    decisoes = db.execute("""
        SELECT data,estado,origem,minutos_na_decisao,revogada_em FROM ponto_decisaohe
        WHERE colaborador_id=%s AND data=ANY(%s::date[]) ORDER BY data
    """, (colab_id, list(FERIADOS))).fetchall()
    snapshot = db.execute("""
        SELECT calculado_em, d->>'data' AS data, d->>'estado' AS estado, d->'minutos' AS minutos
        FROM inteligencia_metricasnapshot s
        CROSS JOIN LATERAL jsonb_array_elements(s.detalhe->'colabs') AS c
        CROSS JOIN LATERAL jsonb_array_elements(c->'dias') AS d
        WHERE chave='he_pendente' AND escopo='empresa' AND escopo_id=%s
          AND data_ini=%s AND data_ref=%s AND c->'colab'=to_jsonb(%s::bigint)
          AND d->>'data'=ANY(%s::text[]) ORDER BY d->>'data'
    """, (emp, ini, fim, colab_id, [str(d) for d in FERIADOS])).fetchall()
    retrato = db.execute("""
        SELECT lavrado_em, r->>'status' AS status, r->>'motivo' AS motivo
        FROM folha_retratofolha f CROSS JOIN LATERAL jsonb_array_elements(f.linhas) AS r
        WHERE empresa_id=%s AND ano=%s AND mes=%s AND r->'colab'=to_jsonb(%s::bigint)
    """, (emp, ANO, MES, colab_id)).fetchone()
    return {"vinculos": vinculos, "ausencias": ausencias, "afastamentos": afastamentos,
            "decisoes_he": decisoes, "retrato_he": snapshot, "retrato_folha": retrato}


def main(db, caminho):
    casos, avisos = identificar(db, caminho)
    colabs = db.execute("""
        SELECT c.id, c.empresa_id, c.codigo_dominio, c.situacao, c.data_admissao,
               c.data_demissao, e.dia_inicio_competencia, e.janela_he_ativa,
               e.janela_he_desde, e.limite_decisao_he_min, e.he_pendente_trava_export
        FROM colaboradores_colaborador c JOIN colaboradores_empresa e ON e.id=c.empresa_id
        ORDER BY c.id
    """).fetchall()
    chaves = {}
    for c in colabs:
        codigo = c.pop("codigo_dominio").strip()
        if re.fullmatch(r"[0-9]{1,10}", codigo):
            chaves[c["id"]] = (c["empresa_id"], codigo.zfill(10))
    freq = Counter(chaves.values())
    exportes = {}
    for x in db.execute("""
        SELECT DISTINCT ON (empresa_id) id,empresa_id,gerado_em,invalidada_em,conteudo
        FROM folha_exportacaodominio WHERE ano=%s AND mes=%s
        ORDER BY empresa_id,gerado_em DESC,id DESC
    """, (ANO, MES)):
        conteudo = x.pop("cont

[truncado em 20000 de 24162 caracteres]

_9884 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
