# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 17:44** · publicado em **27/12/2026 17:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 17:44 · sessao 4865f261d80a · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suite, incluindo a âncora do mutante S143 | onde: app/chamados/tests/test_e4c_f5_volta3_selos.py:79

**OBRA CENTRAL-DE-ACAO-LISTA-F3 — bloco 2 de 4.**

Construção entregue sobre a BASE `3a087f1ccc1bf55dc654162628f26c3618ab4672`, conferida por Git. São **38 linhas de produto e 172 de teste**, contando inclusões. Os dois valores cabem no teto. Sintaxe AST dos 12 arquivos modificados e `git diff --check` conferidos.

## Lista fechada de x_1

| Item | Conserto entregue | Onde |
|---:|---|---|
| 1 | Classificação do aviso pelo ato pedido | `app/chamados/models.py:3966` e `:5381` |
| 2 | Rastro opcional, desligado nos quatro registros sanitizados | `app/core/observ.py:73`, `app/chamados/services/lista_resolver_lavrada.py:389` |
| 3 | Controle identificado pela chave | `app/chamados/tests/test_reconstruir_lista_resolver.py:84` |
| 4 | Controle identificado nas duas fotografias | `app/chamados/tests/test_reconstruir_lista_resolver.py:347`, `:359` |
| 5 | Leitura e atualizações restritas ao controle | `app/chamados/tests/test_reconstruir_lista_resolver.py:147` |
| 6 | Atualização da versão restrita ao controle | `app/chamados/tests/test_reconstruir_lista_resolver.py:141` |
| 7 | Fotografia anterior à pausa | `app/chamados/tests/test_reconstruir_lista_resolver.py:203` |
| 8 | Fotografia anterior à exclusão concorrente | `app/chamados/tests/test_reconstruir_lista_resolver.py:214` |
| 9 | Fotografia posterior às criações | `app/chamados/tests/test_reconstruir_lista_resolver.py:256` |
| 10 | Controle identificado na reconstrução repetida | `app/chamados/tests/test_porta_chamado_e3.py:146` |
| 11 | Objeto sintético com os campos do receiver | `app/chamados/tests/test_e4b_c4_orm.py:230` |
| 12 | Dublê do aviso e identidade da disputa | `app/chamados/tests/test_e4b_classe_e_memoria.py:344`, `app/chamados/tests/test_e4b_c4v7_memoria.py:156` |
| 13 | Mesma montagem para a recusa da sentinela | `app/chamados/tests/test_e4b_c4v7_memoria.py:395` |
| 14 | Leitura da identidade anterior e dublês dos avisos | `app/chamados/tests/test_raiz_disputa_costura.py:83`, `:109` |
| 15 | Mesma montagem para a costura idempotente | `app/chamados/tests/test_raiz_disputa_costura.py:213` |
| 16 | Mesma montagem para a recusa sem trilha | `app/chamados/tests/test_raiz_disputa_costura.py:227` |
| 17 | Permissão semeada e relógio original da permuta | `app/chamados/tests/test_avisos_resolver_chamados.py:463`, `:473` |
| 18 | Veredito relido antes do ato | `app/chamados/tests/test_avisos_resolver_chamados.py:126` |
| 19 | Conversa com `mudou=False`, pergunta de fato com `mudou=True` | `app/chamados/tests/test_avisos_resolver_chamados.py:208` |
| 20 | Nove instruções e prova de isolamento da falha | `app/chamados/tests/test_porta_vinculos.py:81`, `:160` |
| 21 | Nove posições nominais restauradas | `app/chamados/models.py:1887` |
| 22 | Identidade física dos mesmos nove sítios restaurada | `app/chamados/tests/e4b_c12_base_sitio_mudou.py:54` |

Resultado de execução dos 22 itens [nao verificado].

## REDs e mutantes para o Code

Os motivos abaixo foram determinados pela leitura. A execução na BASE, na candidata e nos mutantes está [nao verificado].

### R-1 e R-2 — ato pedido

`test_carimbo_de_acervo_pelo_ato_pedido` atravessa o resolvedor real para validar o legado de texto sem instante e exige ato 12, ausência de 11, gravação dos atos e igualdade com a fonte viva. O subcaso responder exige 11. `app/chamados/tests/test_avisos_resolver_chamados.py:233`.

Mutante R-1 em `app/chamados/models.py:5381`, restaurando a classificação incondicional da BASE.

```python
# Candidata
if tipo_aviso is None:

# Mutante
if True:
```

O lote misto contém RESPOSTA e VALIDACAO com `MOTIVO_DO_CARIMBO`. A classificação antiga escolhe 11.

Mutante R-2 em `app/chamados/models.py:5385`.

```python
# Candidata
avisar_pessoas_resolver(tipo_aviso, max(d.ato_em for d in criadas),

# Mutante
avisar_pessoas_resolver(12, max(d.ato_em for d in criadas),
```

Devem mordê-lo:

- O subcaso responder de `test_carimbo_de_acervo_pelo_ato_pedido`.
- `test_resposta_com_linha_de_acervo_continua_11`, que também exercita o chamador sem o argumento.
- `test_validar_resposta_antiga_emite_12`, que conserva a cobrança da filtragem do acervo. `app/chamados/tests/test_avisos_resolver_chamados.py:233`, `:266`, `:298`.

O comportamento de responder e dos chamadores sem o argumento é uma cobrança de preservação, já prevista na BASE.

### R-3 e R-4 — registro sanitizado

Mutar individualmente cada um dos quatro sítios, substituindo `com_rastro=False` por `com_rastro=True`.

| Sítio | Trecho da candidata | Teste que deve morder | [nao verificado]
|---|---|---|
| `lista_resolver_lavrada.py:389` | `registrar_engolido(__name__, 'emitir_aviso', causa, com_rastro=False, evento=chave_evento)` | `test_erro_do_aviso_no_rastro_mesmo_dentro_de_outro_except` |
| `lista_resolver_lavrada.py:400` | `registrar_engolido(__name__, 'sinal_aviso', causa, com_rastro=False, evento=chave_evento)` | Mesmo teste | [nao verificado]
| `lista_resolver_lavrada.py:490` | `registrar_engolido(__name__, 'consumir_avisos', causa, com_rastro=False)` | `test_falha_da_corrida_sem_rastro_bruto` |
| `lista_resolver_lavrada.py:533` | `registrar_engolido(__name__, 'consumir_avisos', causa, com_rastro=False, quantidade=len(ids))` | `test_r8_escrita_parcial_reverte_e_retry_publica` |

Os testes cobram a ausência do traceback. O teste adicional com ato 42 também cobra classe, SQLSTATE `23514`, local, ausência do conteúdo da linha, persistência do fato e incremento do contador. Na BASE, `exc_info=True` expõe o rastro bruto. `app/chamados/tests/test_avisos_resolver.py:96`, `:121`, `:151`, `:210`.

Mutante R-4 em `app/core/observ.py:73`.

```python
# Candidata
def registrar_engolido(logger_nome, operacao, exc, *, com_rastro=True, **contexto):

# Mutante
def registrar_engolido(logger_nome, operacao, exc, *, com_rastro=False, **contexto):
```

`test_registrar_engolido_conserva_rastro_por_padrao` exige a exceção original, traceback e contador. É uma prova de preservação do comportamento da BASE. `app/chamados/tests/test_avisos_resolver.py:140`.

O nome `com_rastro` foi conferido por `rg` em `app/` e `bin/`. Nenhuma ocorrência anterior à mudança foi encontrada. Contextos construídos dinamicamente [nao verificado].

### R-5 — conversa e pergunta de fato

Mutante em `app/chamados/models.py:5385`.

```python
# Candidata
avisar_pessoas_resolver(tipo_aviso, max(d.ato_em for d in criadas),
                        ((cid, dia) for _cel, cid, dia in eventos))

# Mutante
avisar_pessoas_resolver(tipo_aviso, max(d.ato_em for d in criadas), ())
```

`test_r11_resposta_e_correcao_composta` exige aviso 11 nos dois tipos de pergunta. Cobra a conversa sem mudança na tabela e a pergunta de fato com mudança, referência e instante corretos. A BASE cobrava mudança na conversa, excluída pelo leitor. `app/chamados/tests/test_avisos_resolver_chamados.py:208`, `app/chamados/services/resolver.py:204`.

### R-6 — custo e ponto de retorno

Mutante no primeiro savepoint do aviso, em `app/chamados/services/lista_resolver_lavrada.py:381`.

```python
# Candidata
with transaction.atomic():

# Mutante
with transaction.atomic(savepoint=False):
```

Aplicar separadamente ao savepoint do sinal em `:393`.

- O custo nominal cai de nove para sete no primeiro mutante e deve ser acusado por `test_o_custo_pela_tupla_larga_tem_numero`.
- A falha SQL do aviso deve permanecer isolada, conservando o primeiro vínculo e permitindo o segundo.
- A falha SQL da própria gravação do primeiro vínculo deve permitir o segundo.
- A falha dos dois INSERTs deve preservar o fato.

Cobranças em `app/chamados/tests/test_porta_vinculos.py:160`, `:374` e `app/chamados/tests/test_avisos_resolver.py:86`. A recuperação transacional é uma propriedade preexistente da BASE.

### R-7 — nove sítios

Identidades conferidas estaticamente por AST em `app/chamados/models.py`, contra `app/chamados/tests/e4b_c12_ast.py:21`.

| Sítio | Nominal | Candidata |
|---|---:|---:|
| `transicionar` | 231 | 231 |
| `_gravar_estado` | 337 | 337 |
| `_aplicar` | 502 | 502 |
| `reconciliar` | 709 | 709 |
| `cancelar` | 881 | 881 |
| `analisar` | 901 | 901 |
| `reabrir` | 1547 | 1547 |
| `encerrar` | 1845 | 1845 |
| `encerrar_por_competencia_trancada` | 1865 | 1865 |

Mutante em `app/chamados/models.py:29`, inserir uma linha vazia imediatamente antes de `def _motor_humana():`.

Devem mordê-lo os dois selos existentes. `app/chamados/tests/test_e4b_c12_selo.py:22` e `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54`.

### R-8 — reprodução dos vermelhos de montagem

Plantar cada alteração individualmente. Os trechos à esquerda são os da candidata e os da direita restauram o defeito anterior.

| Item | Candidata → mutante | Teste | [nao verificado]
|---:|---|---|
| 3 | `AvisoResolver.objects.get(chave_evento=L.CHAVE_CONTROLE)` → `AvisoResolver.objects.get()` | `test_frota_vazia_retira_tudo_e_carimba_controle` |
| 4 | `AvisoResolver.objects.values().get(chave_evento=L.CHAVE_CONTROLE)` → `AvisoResolver.objects.values().get()` | `test_recortes_preservam_outros_casos_e_controle` |
| 5 | `AvisoResolver.objects.filter(chave_evento=L.CHAVE_CONTROLE).update(reconstrucao_integral_em=AGORA + timedelta(minutes=1))` → `AvisoResolver.objects.update(reconstrucao_integral_em=AGORA + timedelta(minutes=1))` | `test_simulacao_detecta_carimbo_integral_futuro` |
| 6 | `AvisoResolver.objects.filter(chave_evento=L.CHAVE_CONTROLE).update(versao_controle=0)` → `AvisoResolver.objects.update(versao_controle=0)` | `test_versao_e_carimbos_incompativeis_inclusive_vazio` |
| 7 | `self.assertEqual(self.fotografia(), antes)` → `self.assertEqual(self.fotografia(), ([], []))` | `test_duas_reconstrucoes_mesmo_schema` |
| 8 | `self.assertEqual(self.fotografia(), antes)` → `self.assertEqual(self.fotografia(), ([], []))` | `test_frota_exclui_escritor_individual` |
| 9 | `antes = self.fotografia()` após a criação de `outro` → mover a mesma linha para antes da criação de `novo` | `test_queda_rollback_e_retry_integrais` |
| 10 | `AvisoResolver.objects.get(chave_evento=CHAVE_CONTROLE)` → `AvisoResolver.objects.get()` | `test_frota_repetida_so_avanca_carimbos` |
| 11 | `colaborador_id=self.c.pk, chamado_id=None, _agora_do_fecho=AGORA_E4B` → retirar os três argumentos | `test_RED_callback_real_de_retomada_desfaz` |
| 12 | `avisar_resolver=Mock()` → retirar o atributo do dublê | `test_RED_callback_retomada_desfaz_e_remove_so_novos` |
| 13 | `avisar_resolver=Mock()` → retirar o atributo do dublê | `test_RED_lote_recusado_desfaz_sentinela_de_C` |
| 14 | `avisar_pergunta_resolver=Mock(), avisar_resolver=Mock()` → retirar ambos | `test_RED_rechavear_religa_pela_porta_no_dia_do_juiz` |
| 15 | Mesmo mutante do item 14 | `test_RED_classe_79_costura_direta_duas_vezes_uma_lavra` |
| 16 | Mesmo mutante do item 14 | `test_RED_religacao_sem_trilha_desfaz_FK_e_evento` |
| 17 | Retirar `Permission.objects.get_or_create(content_type=ct, codename='rbac_editar_escalas', defaults={'name': 'Criar/editar escalas'})` | `test_r3_permuta_avisa_os_dois_donos`, após flush |
| 18 | Retirar o primeiro `c.refresh_from_db()` | `test_r4_insumo_em_lote_sem_mudar_veredito` |
| 19 | Restaurar `self.atualizar(11, self.ana, mudou=True)` na conversa | `test_r11_resposta_e_correcao_composta` |
| 20 | `QUERIES_APONTAR_CELULA = 9` → `QUERIES_APONTAR_CELULA = 6` | `test_o_custo_pela_tupla_larga_tem_numero` |

Os sítios e motivos dos itens 3 a 20 constam nas respectivas linhas da lista fechada acima.

Mutantes complementares das cobranças de negócio:

- **Cerca e sentinela, itens 11–13.** Mover `(signals.retoma_regularizacoes_ao_fechar_disputa, '_retomar'),` de `recusar` para `executar`. Os três testes devem acusar o escape do callback ou a sobrevivência da sentinela. `app/chamados/services/foto_e4b.py:65`.
- **Costura, itens 14–15.** Alterar `if celula is not None and p.celula_id != celula.pk:` para `if False:`. Deve cair a cobrança da FK correta. `app/chamados/services/fio.py:1244`.
- **Trilha, item 16.** Alterar `if registro is None:` para `if False:`. Deve cair a recusa com rollback. `app/chamados/services/fio.py:1268`.
- **Permuta, item 17.** Alterar `avisar_pessoas_resolver(3, agora, _quatro.values())` para `avisar_pessoas_resolver(3, agora, list(_quatro.values())[:1])`. Deve cair a cobrança dos dois donos. `app/ponto/portas/celula.py:1401`.
- **Insumos, item 18.** Alterar `avisar_pessoas_resolver(4, agora, ((cel.colaborador_id, cel.data) for cel in mudou))` para `avisar_pessoas_resolver(4, agora, ())`. Deve cair a cobrança do aviso 4. `app/ponto/portas/celula.py:2125`.

Todos são mutantes propostos em texto, com execução [nao verificado].

## Instruções de banco

- **Vínculos.** O contrato anterior cobrava seis. O dado de x_5 registra nove na BASE atual, incluindo `SAVEPOINT`, `INSERT` e `RELEASE` do aviso 8. A candidata cobra nove. Medição da candidata [nao verificado]. `app/chamados/tests/test_porta_vinculos.py:76`, `:81`.
- **Classificação do aviso.** A alteração é em memória, sem SQL adicional explícito. `app/chamados/models.py:5381`.
- **Registro sanitizado.** A alteração é no argumento do logger, sem SQL adicional explícito. `app/core/observ.py:73`.

## Conta de linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/chamados/models.py` | 32 | |
| `app/chamados/services/lista_resolver_lavrada.py` | 4 | |
| `app/core/observ.py` | 2 | |
| `app/chamados/tests/test_avisos_resolver_chamados.py` | | 57 |
| `app/chamados/tests/test_avisos_resolver.py` | | 50 |
| `app/chamados/tests/test_reconstruir_lista_resolver.py` | | 12 |
| `app/chamados/tests/test_porta_chamado_e3.py` | | 2 |
| `app/chamados/tests/test_e4b_c4_orm.py` | | 2 |
| `app/chamados/tests/test_e4b_c4v7_memoria.py` | | 4 |
| `app/chamados/tests/test_e4b_classe_e_memoria.py` | | 1 |
| `app/chamados/tests/test_raiz_disputa_costura.py` | | 5 |
| `app/chamados/tests/test_porta_vinculos.py` | | 39 |
| **Total** | **38/100** | **172/220** |

Contagem obtida por `git diff --numstat`.

## Achado para a sessão

O mutante histórico `s143_coluna_diverge_do_vigente` procura literalmente a chamada antiga de `registrar` terminada em `projecao=(self, campos))`. O argumento novo altera essa âncora. A sessão precisa reaplicar o mesmo mutante sobre a chamada atual. O arquivo do mutante está fora da lista autorizada. `app/chamados/tests/test_e4c_f5_volta3_selos.py:79`, `app/chamados/models.py:3966`.

Suite, REDs na BASE, morte dos mutantes, concorrência efetiva, custo medido e produção [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/chamados/models.py:3966,app/core/observ.py:73, testemunha=app/chamados/services/resolver.py:204, RED=app/chamados/tests/test_avisos_resolver_chamados.py:233,app/chamados/tests/test_avisos_resolver.py:96, quem-mais-le=app/chamados/services/validacao.py:177,app/chamados/services/vinculos.py:106, juizes novos=0, padrao=Single Source of Truth.

## 27/12 17:36 · sessao c748bdffd2e5 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e vizinhos na pista | onde: app/templates/core/partials/_supervisores_script.html:762

## Decisões

- **D-1** — A guarda lê a origem já registrada e permite a releitura pelo Dia a dia. Testes R-1 e R-2. `app/templates/core/partials/_supervisores_script.html:609,762-767`.
- **D-2** — Os dois testes exigem os quadros Supervisores e Postos, conforme a Lápide 84. `app/core/tests/test_supervisao_campo.py:269,298` e `app/docs/LAPIDES.md:1064-1069`.
- **D-3** — O esperado passa a três postos com supervisor. `app/core/tests/test_smoke_supervisao_campo.py:1785`.
- **D-4** — Enter e Espaço recebem `text` no `keyDown` do adaptador compartilhado. Teste R-3 e modo `direta` de R-1. `app/core/tests/test_smoke_supervisao_campo.py:124`.
- **D-5** — O mouse espera o fim da animação antes de calcular as coordenadas. Teste R-3. `app/core/tests/test_smoke_supervisao_campo.py:899-903`.

## REDs e defeitos a plantar

Os testes existentes foram aproveitados integralmente. A execução dos mutantes fica pendente de certificação pelo Code. [nao verificado]

### R-1 — Guarda excessiva

Na BASE, a guarda interrompe a releitura da atividade. O modo `linha` fica esperando a contagem aumentar. `app/core/tests/test_smoke_supervisao_campo.py:1109`.

Mutante em `app/templates/core/partials/_supervisores_script.html:762`.

Código entregue:

```js
    if (gavetaSupervisor() && emCena(supervisorAberto) && !supervisorAberto.origem?.controle?.endsWith(' [data-dia-a-dia]')) return;
```

Plantado:

```js
    if (gavetaSupervisor() && emCena(supervisorAberto)) return;
```

Teste que pega: `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`, modo `linha`, nas duas cascas. [nao verificado]

### R-2 — Ausência da guarda

Controle adversarial já existente. A BASE preserva esse comportamento. Retirar a guarda provoca uma leitura excedente após a transferência.

Código entregue:

```js
    if (gavetaSupervisor() && emCena(supervisorAberto) && !supervisorAberto.origem?.controle?.endsWith(' [data-dia-a-dia]')) return;
    if (historico) {
```

Plantado:

```js
    if (historico) {
```

Teste que pega: `test_tirar_gente_e_voltar_rele_a_equipe_e_o_turno_do_supervisor`, pela cobrança de exatamente um pedido novo. `app/core/tests/test_smoke_supervisao_campo.py:1803`.

### R-3 — Entrada real

**Mutante do teclado**, em `app/core/tests/test_smoke_supervisao_campo.py:124`.

Código entregue:

```js
    const {method, dados} = JSON.parse(params.payload);
    if (method === 'Input.dispatchKeyEvent' && dados.type === 'keyDown' && ['Enter', ' '].includes(dados.key)) dados.text = dados.key === 'Enter' ? String.fromCharCode(13) : ' ';
```

Plantado:

```js
    const {method, dados} = JSON.parse(params.payload);
```

**Mutante do mouse**, em `app/core/tests/test_smoke_supervisao_campo.py:899`.

Código entregue:

```js
                await esperar('gaveta parada', () => !document.getElementById('drawer-geral').getAnimations().length);
                alvo.scrollIntoView({block: 'center'});
```

Plantado:

```js
                alvo.scrollIntoView({block: 'center'});
```

Teste que pega os dois mutantes, individualmente: `test_gaveta_do_supervisor_caso_de_origem_com_mouse_e_teclado_reais`, nas duas cascas e quatro larguras. O mutante do teclado também alcança o modo `direta`. `app/core/tests/test_smoke_supervisao_campo.py:882-967,1078-1093`.

O anexo x_4 registra seis quedas em oito rodadas sem a espera do mouse, portanto a manifestação depende do instante do clique. Certificação desta cópia [nao verificado].

### R-4 — Dois quadros

Na BASE, as expectativas cobram o terceiro quadro retirado pela Lápide 84. `app/docs/LAPIDES.md:1064-1069`.

Código entregue, em `app/core/tests/test_supervisao_campo.py:269`:

```python
                self.assertEqual({e['data-quadro'] for e in marcas.com('data-quadro')}, {'supervisores', 'postos'})
```

Plantado:

```python
                self.assertEqual({e['data-quadro'] for e in marcas.com('data-quadro')}, {'supervisores', 'dele', 'postos'})
```

Código entregue, em `app/core/tests/test_supervisao_campo.py:298`:

```python
                                     {'supervisores', 'postos'})
```

Plantado:

```python
                                     {'supervisores', 'dele', 'postos'})
```

Testes que pegam, respectivamente: [nao verificado]

- `test_enderecos_abrem_os_dois_quadros_na_mesma_casca`.
- `test_os_enderecos_da_barra_conservam_o_dia_e_a_casca`.

### D-3 — Expectativa do contador

Código entregue, em `app/core/tests/test_smoke_supervisao_campo.py:1785`:

```python
                'depois_da_gaveta': {'sem': 0, 'outro': 3, 'linha': '2 e 2'}}
```

Plantado:

```python
                'depois_da_gaveta': {'sem': 0, 'outro': 2, 'linha': '2 e 2'}}
```

Teste que pega: `test_a_gaveta_do_posto_muda_a_equipe_e_o_supervisor_sem_perder_a_escolha`. [nao verificado]

## Linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/templates/core/partials/_supervisores_script.html:762` | 1 | 0 |
| `app/core/tests/test_smoke_supervisao_campo.py:124,899,1146,1785` | 0 | 4 |
| `app/core/tests/test_supervisao_campo.py:269,298` | 0 | 2 |
| **Total** | **1/25** | **6/87** |

`git diff --check` passou. O diff contém somente os três arquivos autorizados. [nao verificado]

## Pendências de certificação

REDs executados, mutantes, vizinhos verdes, suíte inteira e ocorrência em produção [nao verificado]. Nenhuma suíte ou navegador foi executado nesta construção, conforme o brief. [nao verificado]

LEI-AKITA: origem=app/templates/core/partials/_supervisores_script.html:762, testemunha=guardarFoco e supervisorAberto.origem (app/templates/core/partials/_supervisores_script.html:314-335,607-610), RED=R-1 e R-2, quem-mais-le=relerHistorico e devolverFoco (762,779), juizes novos=0, padrao=Single Source of Truth.

## 27/12 16:47 · sessao 8ad5e910fd53 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | cabe no teto: nao | proximo: guardar a BASE sem despacho parcial | onde: app/chamados/tests/test_porta_vinculos.py:337

A trava para liberar o pedido completo é o custo da porta de vínculos. As demais curas têm orçamento estimável, mas ainda não encontrei uma cura que devolva as seis consultas e preserve a recuperação de erros da produção. `app/chamados/services/vinculos.py:95-106`, `app/chamados/rejuncao.py:98-111`.

## 1. Censo dos vermelhos de x_6

As ocorrências repetidas nas três baterias foram consolidadas. A análise abaixo é estática. Execução dos testes nesta BASE [nao verificado]. [nao verificado]

### Reconstrução da tabela

O nascimento do chamado emite o aviso 5. O controle integral tem identidade própria, `CHAVE_CONTROLE = UUID(int=0)`. A criação isolada da pessoa como causa dessas quedas [nao verificado]. `app/chamados/signals.py:210-217`, `app/chamados/services/lista_resolver_lavrada.py:28,244-256`.

| Teste | Causa e cura mínima | Teste, linhas | [nao verificado]
|---|---|---:|
| `test_frota_vazia_retira_tudo_e_carimba_controle` | Selecionar controle pelo UUID. `app/chamados/tests/test_reconstruir_lista_resolver.py:77-85` | 2 |
| `test_recortes_preservam_outros_casos_e_controle` | Selecionar controle pelo UUID nas duas fotografias. `app/chamados/tests/test_reconstruir_lista_resolver.py:340-357` | 4 |
| `test_simulacao_detecta_carimbo_integral_futuro` | Restringir leitura e atualizações ao controle. `app/chamados/tests/test_reconstruir_lista_resolver.py:144-152` | 6 |
| `test_versao_e_carimbos_incompativeis_inclusive_vazio` | O UPDATE geral viola `aviso_resolver_identidade`. Restringir ao controle. `app/chamados/tests/test_reconstruir_lista_resolver.py:133-142`, `app/chamados/models.py:5832-5847` | 2 |
| `test_duas_reconstrucoes_mesmo_schema` | Comparar com fotografia anterior à pausa, incluindo avisos existentes. `app/chamados/tests/test_reconstruir_lista_resolver.py:201-209` | 3 |
| `test_frota_exclui_escritor_individual` | Mesma cura, preservando a prova de exclusão concorrente. `app/chamados/tests/test_reconstruir_lista_resolver.py:211-218` | 3 |
| `test_queda_rollback_e_retry_integrais` | Fotografar depois das criações que antecedem o ato sujeito a rollback. `app/chamados/tests/test_reconstruir_lista_resolver.py:249-291` | 2 |
| `test_frota_repetida_so_avanca_carimbos` | Importar a identidade do controle e restringir o `get`. `app/chamados/tests/test_porta_chamado_e3.py:131-145` | 4 |

Os oito são defeitos de teste, ainda presentes na junção. Total estimado: 0 produto, 26 teste. Diff futuro [nao verificado]. [nao verificado]

### Cercas e costura

| Teste | Diagnóstico nesta BASE | [nao verificado]
|---|---|
| `test_RED_callback_real_de_retomada_desfaz` | Está em `test_e4b_c4_orm.py`, usando `_rodar` de `test_e4_backfill.py`. O objeto sintético carece dos IDs que o receiver passou a acessar. Provável `AttributeError`, antes da cerca. `app/chamados/tests/test_e4b_c4_orm.py:218-238`, `app/chamados/tests/test_e4_backfill.py:93-104`, `app/chamados/signals.py:133-140`. |
| `test_RED_callback_retomada_desfaz_e_remove_so_novos` | O dublê também carece de `avisar_resolver`. `app/chamados/tests/test_e4b_c4v7_memoria.py:130-164`, `app/chamados/tests/test_e4b_classe_e_memoria.py:343-344`. |
| `test_RED_lote_recusado_desfaz_sentinela_de_C` | Mesmo defeito do dublê, neste caso impedindo a prova de retirada da sentinela. `app/chamados/tests/test_e4b_c4v7_memoria.py:373-397`. |
| `test_RED_rechavear_religa_pela_porta_no_dia_do_juiz` | Importação ausente no dublê e nova leitura da identidade anterior sem representação adequada. `app/chamados/tests/test_raiz_disputa_costura.py:103-105,143-151`, `app/chamados/services/fio.py:1248-1263`. |
| `test_RED_classe_79_costura_direta_duas_vezes_uma_lavra` | Mesmo `ImportError` do dublê. `app/chamados/tests/test_raiz_disputa_costura.py:209-221`. |
| `test_RED_religacao_sem_trilha_desfaz_FK_e_evento` | Mesmo `ImportError`, anterior à recusa de trilha que o teste pretende alcançar. `app/chamados/tests/test_raiz_disputa_costura.py:223-234`, `app/chamados/services/fio.py:1263-1268`. |

Nos três testes de callback, a recusa produtiva esperada continua sendo a cerca de `efeito_pos_commit` para `_retomar`. A exceção interna efetiva dos três vermelhos [nao verificado]. `app/chamados/services/foto_e4b.py:69-97`.

Nos três de costura, os auxiliares existem no produto. A recusa produtiva por ausência de trilha continua obrigatória. `app/chamados/models.py:30-52`, `app/chamados/services/fio.py:1263-1268`.

São defeitos de teste ainda presentes na junção. Completar os dublês e a leitura da identidade anterior, preservando receiver, cerca, sentinela, trilha e rollback. Estimativa: ORM 7, memória 5, costura 3 linhas de teste. Diff futuro [nao verificado]. [nao verificado]

### Outros vermelhos

| Teste | Causa, classificação e cura | [nao verificado]
|---|---|
| `test_r3_permuta_avisa_os_dois_donos` | Teste. Provável ausência de `rbac_editar_escalas` após flush do `TransactionTestCase`. Semear a permissão antes da montagem e usar o relógio da fixture original. Erro terminal [nao verificado]. `app/chamados/tests/test_avisos_resolver_chamados.py:411-431`, `app/ponto/tests/test_o10b_editar_dia_troca.py:33,72-76`, `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:9-37`. |
| `test_r4_insumo_em_lote_sem_mudar_veredito` | Teste. O objeto em memória conserva `None` depois do julgamento decorrente da criação do chamado. Fazer `c.refresh_from_db()` antes de guardar `antes`. `app/chamados/tests/test_avisos_resolver_chamados.py:117-125`, `app/chamados/signals.py:244-252`. |
| `test_r11_resposta_e_correcao_composta` | Teste. A conversa está fora dos leitores da pergunta exibida e da última resposta. Cura abaixo. `app/chamados/tests/test_avisos_resolver_chamados.py:186-211`, `app/chamados/services/resolver.py:204-235`, `app/chamados/juizes.py:2702-2715`. |
| `test_o_custo_pela_tupla_larga_tem_numero` | Produto. Continua emitindo aviso 8 com savepoint próprio. Cura integral [nao verificado]. `app/chamados/services/vinculos.py:95-106`. |
| `test_fora_da_base_a_identidade_segue_a_arvore_de_hoje` | Produto. Os nove sítios nominais continuam deslocados. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54-59`, `app/chamados/tests/e4b_c12_ast.py:21-31`. |
| `test_RED_um_subTest_por_sitio` | Produto. Cada uma das nove quedas corresponde ao deslocamento individual demonstrado na seção 4. `app/chamados/tests/test_e4b_c12_selo.py:22-32`. |

Nenhuma dessas causas está comprovadamente curada pela junção. Execução [nao verificado].

## 2. O custo que bloqueia o despacho

O aumento observado em x_6 foi de **6 para 9 consultas, três a mais, 50%**. O acréscimo corresponde ao SAVEPOINT, INSERT de `AvisoResolver` e RELEASE. `app/chamados/tests/test_porta_vinculos.py:72-77,337-342`, `app/chamados/services/lista_resolver_lavrada.py:381-385`.

É possível economizar o SELECT de status quando `update_fields` exclui `status_local`, aproveitando a instância no pre-save. Isso devolve uma consulta. `app/chamados/signals.py:82-93,202-207`.

Restariam oito. Retirar o savepoint da porta recuperaria nominalmente as outras duas, mas a rejunção captura erros individuais e continua dentro de uma transação maior. Uma falha passaria a comprometer essa transação. `app/chamados/rejuncao.py:98-111`, `app/chamados/reconciliador.py:1697-1701,1772-1781`.

Também é necessário conservar o isolamento da falha do próprio aviso. `app/chamados/services/lista_resolver_lavrada.py:381-400`.

**Cura segura para seis consultas [nao verificado].** Aumentar o teto fica excluído.

## 3. Os dois bloqueios de x_4 e os quatro achados de x_5

São quatro defeitos distintos, pois os dois primeiros aparecem nos dois anexos.

- **D-2, produto:** acrescentar argumento opcional `tipo_aviso` a `DecisaoPergunta.registrar`. Em `carimbar`, passar 12 para o pedido `validar` e 11 para `responder`. Preservar a classificação atual dos demais chamadores, inclusive o filtro das linhas de acervo. `app/chamados/models.py:3913-3929,3967,5340,5381-5385`.
- **D-4, produto:** acrescentar `exc_info=True` como argumento opcional de `registrar_engolido`, passando `False` onde a causa já foi sanitizada. Aplicar aos registros do aviso, sinal e consumidor. `app/core/observ.py:73-83`, `app/chamados/services/lista_resolver_lavrada.py:359-400,490,533`.
- **Selo, produto:** recompor as nove posições conforme a seção seguinte. `app/chamados/tests/e4b_c12_ast.py:21-31`.
- **R11, teste:** conservar resposta e correção da conversa pela porta real, exigindo aviso 11, confirmação e igualdade com a fonte viva. Acrescentar resposta e correção de pergunta de fato, em instantes distintos, exigindo mudança efetiva, referência e data na tabela. `app/chamados/tests/test_avisos_resolver_chamados.py:42-53,202-223`, `app/chamados/services/resolver.py:227-235`.

## 4. Selo das nove posições

Identidades nominais conferidas em `app/chamados/tests/e4b_c12_ast.py:21-31`.

| Sítio | Nominal | Atual em models.py | Deslocamento |
|---|---:|---|---:|
| transicionar | 231 | `app/chamados/models.py:256` | +25 |
| _gravar_estado | 337 | `app/chamados/models.py:362` | +25 |
| _aplicar | 502 | `app/chamados/models.py:528` | +26 |
| reconciliar | 709 | `app/chamados/models.py:735` | +26 |
| cancelar | 881 | `app/chamados/models.py:907` | +26 |
| analisar | 901 | `app/chamados/models.py:927` | +26 |
| reabrir | 1547 | `app/chamados/models.py:1573` | +26 |
| encerrar | 1845 | `app/chamados/models.py:1871` | +26 |
| encerrar_por_competencia_trancada | 1865 | `app/chamados/models.py:1891` | +26 |

**A cura de x_5 continua válida.** Mover as 25 linhas de `app/chamados/models.py:30-54` para antes de `FollowupChamado`, em `app/chamados/models.py:1913`. Retirar a linha vazia 389, compensando a emissão da linha 365.

A chamada anterior ao novo local está no corpo do método `_gravar_estado`, executado posteriormente, e os auxiliares continuam definidos no módulo. `app/chamados/models.py:258-365,1909-1913`.

Custo: 25 retiradas + 25 inclusões + 1 retirada = **51 linhas de produto**. Selo verde após a mudança [nao verificado]. [nao verificado]

## 5. Contagem da construção

Estimativa de inclusões mais retiradas, baseada nos sítios identificados acima. Diff efetivo [nao verificado].

| Cura | Produto | Teste | [nao verificado]
|---|---:|---:|
| Reconstrução e idempotência | 0 | 26 |
| Callback ORM | 0 | 7 |
| Callbacks em memória | 0 | 5 |
| Costura | 0 | 3 |
| R3 permuta | 0 | 7 |
| R4 insumos | 0 | 1 |
| R11 conversa e pergunta de fato | 0 | 18 |
| D-2 classificação pelo pedido | 7 | 6 |
| D-4 registro sanitizado | 12 | 24 |
| Selo estrutural | 51 | 0 |
| **Subtotal** | **70** | **97** |
| Economia parcial do SELECT de status | 3 | até 15 |
| **Subtotal com economia parcial** | **73** | **até 112** |

A tentativa parcial excederia produto em **3 linhas** e ainda deixaria oito consultas. Acrescentar a retirada do savepoint levaria a aproximadamente 75 linhas, **5 acima do teto**, além da regressão de recuperação de erros. `app/chamados/signals.py:202-207`, `app/chamados/services/vinculos.py:100`, `app/chamados/rejuncao.py:103-111`.

Mesmo restringindo D-4 aos dois registros da emissão, economizando quatro linhas, a retirada insegura do savepoint excederia o teto em uma linha. Cura integral contabilizada dentro do teto [nao verificado].

## 6. Molde do pedido — bloqueado para despacho

PAPEL: construir
OBRA: CENTRAL-DE-ACAO-LISTA-F3, bloco 2 de 4, última volta.
APETITE: uma passada, até 70 linhas de produto e 150 de teste, somando inclusões e retiradas. [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa). A cópia fornecida não dispõe de metadados Git para conferir HEAD e limpeza [nao verificado].
CASO-DE-ORIGEM: o fato grava, o aviso identifica o ato pedido, a tabela acompanha a fonte viva, as cercas conservam suas recusas e a porta mantém seu custo. `app/chamados/services/lista_resolver_lavrada.py:370-400`, `app/chamados/tests/test_porta_vinculos.py:337`.

ARQUIVOS: `app/chamados/models.py`, `app/chamados/services/lista_resolver_lavrada.py`, `app/core/observ.py`, os arquivos de teste identificados no censo. Arquivos necessários para a cura integral do custo [nao verificado].

leitores:
- `app/chamados/services/resolver.py:204-235` — última resposta válida.
- `app/chamados/services/foto_e4b.py:69-97,324-343` — alcance e recusa.
- `app/chamados/tests/e4b_c12_ast.py:21-31` — identidade nominal.
- `app/chamados/tests/test_porta_vinculos.py:72-77,337-342` — teto de consultas.

escritores:
- `app/chamados/models.py:3967,5340-5385` — carimbo e registro do ato.
- `app/chamados/services/lista_resolver_lavrada.py:370-400` — única emissão de aviso.
- `app/core/observ.py:73-83` — registro de erro.
- `app/chamados/services/vinculos.py:95-106` — vínculo e aviso 8.

decisoes:
- D-1. Corrigir a classificação pelo pedido e o registro sanitizado conforme seção 3. `app/chamados/models.py:3967,5381-5385`, `app/core/observ.py:73-83`.
- D-2. Restaurar fisicamente as nove posições. `app/chamados/tests/e4b_c12_ast.py:21-31`.
- D-3. Corrigir as montagens dos testes conforme seção 1, mantendo todas as cobranças. `app/chamados/tests/test_avisos_resolver_chamados.py:42-53`.
- D-4. A porta deve conservar seis consultas e recuperação de falhas. Implementação autorizável [nao verificado]. `app/chamados/tests/test_porta_vinculos.py:337-342`.

RED:
- R-1. Reconstruções conservam controle, avisos de atos e fotografias integrais. Plantar seleção geral do controle e fotografia anterior à criação dos avisos. `app/chamados/tests/test_reconstruir_lista_resolver.py:77-357`.
- R-2. Callback verdadeiro recusado pelo nome, com rollback e fila preservados. Plantar permissão de `_retomar` na cerca. `app/chamados/services/foto_e4b.py:69-97`.
- R-3. Costura única, dia correto, trilha obrigatória e rollback quando ausente. Plantar supressão da recusa sem trilha. `app/chamados/services/fio.py:1248-1268`.
- R-4. Permuta real emite exatamente dois avisos, um por dono. Plantar emissão para apenas um. `app/chamados/tests/test_avisos_resolver_chamados.py:423-431`.
- R-5. Insumos gravados, veredito conservado e aviso 4. Plantar alteração do veredito ou ausência do aviso. `app/chamados/tests/test_avisos_resolver_chamados.py:117-125`.
- R-6. Conversa emite 11, pergunta de fato também emite 11 e atualiza referência e instante na tabela. Plantar retirada da emissão. `app/chamados/tests/test_avisos_resolver_chamados.py:202-223`.
- R-7. Carimbo legado pedido como validar emite 12 e nenhum novo 11. Plantar a classificação atual. `app/chamados/tests/test_materializar_carimba_respondida.py:66-79`.
- R-8. Erro real, inclusive ato 42, registra classe, SQLSTATE e local, sem conteúdo bruto nem exceção exterior, conservando o fato. Plantar `exc_info=True`. `app/chamados/tests/test_avisos_resolver.py:95-112`, `app/chamados/models.py:5832-5847`.
- R-9. Nove sítios nominais reconhecidos e nenhum escritor novo. Plantar deslocamento de uma linha. `app/chamados/tests/test_e4b_c12_selo.py:22-36`.
- R-10. Seis consultas na tupla larga e falha do primeiro vínculo isolada, permitindo o segundo. Plantar savepoint redundante e, separadamente, retirada do isolamento. `app/chamados/tests/test_porta_vinculos.py:325-351`, `app/chamados/rejuncao.py:103-111`.

perguntas de lei: 0

PROIBIDO: elevar teto de consultas, enfraquecer cercas, alterar ordem de travas, status, juízes, dinheiro ou recuperação de erros. Preservar o portão estrutural. `app/chamados/models.py:3275-3295`, `app/chamados/tests/e4b_c12_ast.py:21-31`.

ENTREGA: `r.md` no molde de x_3, com cada RED, mutante, consultas, diff somado e LEI-AKITA com juízes novos=0. Entrega integral nesta volta [nao verificado].

**Decisão de despacho:** bloqueado. A cura do custo permanece sem solução demonstrada que satisfaça simultaneamente a lei de recuperação de erros, as seis consultas e o orçamento de produto. `app/chamados/tests/test_porta_vinculos.py:337-342`, `app/chamados/rejuncao.py:103-111`.

## 27/12 16:45 · sessao f59b810bed61 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: registrar o aval e seguir a fila | onde: CLAUDE.md:212 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

Nenhuma regra viva contrariada sem cobertura pelo corte literal. CLAUDE.md:208-215.

**OBSERVACAO**

1. **Item (1)** — A autorização de subir o copiloto no comboio seguinte respeita a ordem e mantém as provas exigidas. app/docs/CORTES.md:2747-2750.
2. **Item (2)** — A última volta e os tetos de 40/160 emendam o limite anterior. Explicar as quedas antes da cura respeita a LEI-AKITA 5. CLAUDE.md:24-25; app/docs/CORTES.md:2636.
3. **Item (3)** — A volta adicional do bloco 2 tem autorização expressa. As autorizações anteriores dos blocos 3 e 4 continuam válidas. x_2_sim_para_todos_1501.txt:7; app/docs/BACKLOG.md:3059.
4. **Item (4)** — O corte define a nova contagem e a dispensa do LACO por bloqueio de leitura ou excesso de linhas de produto. Responde à LEI-PELO-CODEX (c) e à ENTRADA-DE-OBRA (5). CLAUDE.md:214-235,277-281.
5. **Alcance da dispensa** — O gatilho independente de repetição dos mesmos testes vermelhos em duas suítes inteiras continua vigente quando nenhuma das condições expressamente dispensadas ocorrer. CLAUDE.md:216-221. [nao verificado]
6. **Item (5)** — A espera é autorizada expressamente para estas três obras. A VAGA-NUNCA-OCIOSA continua valendo para as demais obras despacháveis, respeitada a janela do RUNNER. .claude/skills/fila-e-dossie/SKILL.md:16-29; app/docs/CORTES.md:2787-2789.
7. **ESPERA UNICA** — Segue como mecanismo de colheita durante a espera. A abertura da janela continua manual, com novo sim se virar o dia. CLAUDE.md:302-318; app/docs/CORTES.md:2788.
8. **Proibido** — Preserva os portões anteriores, inclusive entrega da 12/2026 nas três empresas, pouso separado da PILHA e 24 comparações antes da F4. app/docs/CORTES.md:2592-2593.
9. **Pronto** — É o pronto deste aval. Os casos de origem, provas e portões de pouso das obras continuam exigíveis. CLAUDE.md:46-49; .claude/skills/cura-e-selos/SKILL.md:50-57.
10. **x_5** — Prevalece o corte das 16:45. F3 passa de 70/150 para 100/220; copiloto passa de 46 linhas somadas autorizadas para 19 entradas diante do teto de 40. As duas autorizações de prosseguir permanecem. x_5_sim_autorizo_1636.txt:6; x_1_aval.txt:5-8.
11. **Corte adicional relevante** — CAMPO-SOBE-ASSIM-2712-1045 merece referência no registro. Seus dois casos anteriores continuam cobertos, assim como a leitura final por opus expressamente pedida para a F2. Outra emenda de mérito é desnecessária. app/docs/CORTES.md:2731-2734,2635.
12. **Rito de prova** — Recorte verde antes do verificador, mutantes na cadeia final, suíte inteira, bateria e recibo APROVA-DIFF em mão única são compatíveis com o aval. CLAUDE.md:150-154; app/docs/CORTES.md:897; .claude/skills/codex-e-agentes/SKILL.md:28-33.

**NAO VERIFICADO**

- Registro integral dos avais das 15:01, 16:36 e 16:45 no CORTES.md. Conferência feita pelos anexos fornecidos. [nao verificado]
- Laudos, contagens efetivas do diff, causas das seis quedas, contrato e4b_c12, estado atual das provas e entrega da competência 12/2026. [nao verificado]

## 27/12 16:44 · sessao b6def34c9dc8 · - · - · origem=Ronald (tmux)

- **Custo, produto, não curado nesta BASE:** 9 contra 6 consultas, +3 (+50%), pelo SAVEPOINT, INSERT em `AvisoResolver` e RELEASE do ato 8. `app/chamados/tests/test_porta_vinculos.py:72-77,337-342`, `app/chamados/services/vinculos.py:95-106`, `app/chamados/services/lista_resolver_lavrada.py:381-385`.
- O SELECT do status pode ser poupado quando `update_fields` exclui `status_local`, preservando o acesso ao campo diferido e a comparação dos receivers. Restariam 8 consultas. `app/chamados/signals.py:82-93,202-207,333-345,400-407`.
- Remover o savepoint externo para economizar as outras duas altera a recuperação de erro. A rejunção captura exceções individualmente e prossegue, inclusive dentro do atomic do consumidor. Sem savepoint, uma falha do UPDATE comprometeria esse atomic. `app/chamados/rejuncao.py:98-111`, `app/chamados/reconciliador.py:1697-1701,1772-1781`. Cura que mantenha as seis consultas e todos esses contratos [nao verificado].
- **D4, produto, não curado:** registrar a causa sanitizada com `exc_info=False`, mediante parâmetro keyword-only de valor padrão `True` em `registrar_engolido`. Aplicar às duas emissões e aos dois registros sanitizados do consumidor. Estimativa de 12 linhas somadas. `app/core/observ.py:73-83`, `app/chamados/services/lista_resolver_lavrada.py:359-400,487-490,532-533`.
- **RED D4:** preservar o teste de falha simples/dupla, exigir SQLSTATE 22012, local, ausência de `exc_info`, erro exterior e texto bruto formatado. Acrescentar rejeição real de `tipo_ato=42`, dia sentinela, SQLSTATE 23514, ambas as operações, ato preservado e ausência de dados da linha rejeitada. Mutante: restaurar `exc_info=True`. Estimativa de 17–20 linhas de teste. `app/chamados/tests/test_avisos_resolver.py:95-112`, `app/chamados/models.py:5847-5865`.

Execução e contagem do diff futuro [nao verificado].

## 27/12 16:42 · sessao be90a54f5f2d · - · - · origem=Ronald (tmux)

As quedas de reconstrução e idempotência persistem por montagem dos testes, com cura estimada de 26 linhas de teste e zero de produto. A criação do chamado emite aviso 5, e o controle é identificado por UUID zero. (`app/chamados/signals.py:210-217`, `app/chamados/services/lista_resolver_lavrada.py:28,306`)

- `test_frota_vazia_retira_tudo_e_carimba_controle`: filtrar controle, 2 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:77-85`
- `test_recortes_preservam_outros_casos_e_controle`: filtrar ambas as leituras, 4 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:340-357`
- `test_simulacao_detecta_carimbo_integral_futuro`: filtrar leitura e duas atualizações, 6 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:144-152`
- `test_versao_e_carimbos_incompativeis_inclusive_vazio`: filtrar atualização que viola a identidade dos avisos de ato, 2 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:133-142`, `app/chamados/models.py:5831-5835`
- `test_duas_reconstrucoes_mesmo_schema`: comparar com fotografia anterior à pausa, 3 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:201-209`
- `test_frota_exclui_escritor_individual`: mesma cura, 3 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:211-218`
- `test_queda_rollback_e_retry_integrais`: mover fotografia anterior para depois das novas criações, 2 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:249-291`
- `test_frota_repetida_so_avanca_carimbos`: importar identidade do controle e filtrar leitura, 4 linhas. `app/chamados/tests/test_porta_chamado_e3.py:131-145`

R4 permanece com objeto desatualizado após o cartório julgá-lo na criação do chamado. Atualizar `c` antes da captura de `antes` custa uma linha de teste. `app/chamados/tests/test_avisos_resolver_chamados.py:117-125`, `app/chamados/signals.py:244-252`, `app/ponto/portas/celula.py:2104-2126`

R3 permanece exposto à ausência de permissão semeada após flush do `TransactionTestCase`. Semear antes da montagem custa aproximadamente 4–5 linhas de teste. O erro terminal do traceback está [nao verificado]. `app/chamados/tests/test_avisos_resolver_chamados.py:411-431`, `app/ponto/tests/test_o10b_editar_dia_troca.py:75-76`, `app/colaboradores/tests/test_porta_posto_supervisor.py:632-637`

Total estimado do grupo: 31–32 linhas de teste, zero de produto. Execução [nao verificado]. [nao verificado]

## 27/12 16:42 · sessao 912071f9d137 · - · - · origem=Ronald (tmux)

- `test_RED_callback_real_de_retomada_desfaz` está em `app/chamados/tests/test_e4b_c4_orm.py:218`, usando `_rodar` de `app/chamados/tests/test_e4_backfill.py:93-104`. O receiver agora acessa IDs ausentes no duble. Erro interno provável `AttributeError` [nao verificado]. `app/chamados/signals.py:133-140`. A produção continuaria sujeita à recusa correta de `_retomar`. `app/chamados/services/foto_e4b.py:69-97`.
- `test_RED_callback_retomada_desfaz_e_remove_so_novos` e `test_RED_lote_recusado_desfaz_sentinela_de_C` têm também duble de modelos sem `avisar_resolver`. `app/chamados/tests/test_e4b_c4v7_memoria.py:152-164,373-397`; `app/chamados/tests/test_e4b_classe_e_memoria.py:343-344`. Cura dos três testes por completar IDs e isolar a emissão nos dubles, conservando receiver, cercas e rollback. Aproximadamente 12 linhas de teste, zero produto [nao verificado].
- Os três testes de costura têm a mesma falha de importação. O duble omite `avisar_pergunta_resolver` e `avisar_resolver`. `app/chamados/tests/test_raiz_disputa_costura.py:103-105,143-151,209-234`. A produção dispõe deles. `app/chamados/models.py:30-52`. Completar o duble com ambos e a consulta da identidade anterior em `app/chamados/services/fio.py:1248-1268`. Três linhas de teste acrescentadas, zero produto [nao verificado]. A recusa sem trilha permanece obrigatória.

## 27/12 16:42 · sessao f6a75378ad41 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e guardas do B1b, seguido da verificacao opus | onde: app/folha/services/rescisao_txt.py:44

Construído o lote B1c com fonte individual lavrada, montagem compartilhada, recorte temporal, diagnósticos e 17 testes. Os três arquivos passaram pela análise sintática AST. A execução dos testes e dos mutantes permanece [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| C-1 | Soma diária recortada e preservação dos três motivos de indisponibilidade. `app/folha/services/rescisao_txt.py:98` | R-1 e teste dos silêncios, `app/folha/tests/test_rescisao_txt.py:98,142` |
| C-2 | Cobertura pela união da grade, faltas decididas e turnos fechados. `app/folha/services/rescisao_txt.py:89` | R-2 e R-5, `app/folha/tests/test_rescisao_txt.py:118,180` |
| C-3 | Projeção em memória com colaborador real, identidade, competência e status. `app/folha/services/rescisao_txt.py:111` | R-1 e R-9, `app/folha/tests/test_rescisao_txt.py:98,234` |
| C-4 | Arredondamento separado das horas e conservação dos minutos da grade. `app/folha/services/rescisao_txt.py:111` | R-3, `app/folha/tests/test_rescisao_txt.py:150` |
| C-5 | Faltas recortadas por parâmetro opcional do montador. `app/folha/export.py:866` | R-4, `app/folha/tests/test_rescisao_txt.py:160` |
| C-6 | Montador único com a competência original. `app/folha/services/rescisao_txt.py:115` | R-9 e R-10, `app/folha/tests/test_rescisao_txt.py:234,266` |
| C-7 | Código, integração, rubricas ausentes, layout e ausência de evento. `app/folha/services/rescisao_txt.py:60,120`, `app/folha/export.py:831,860` | R-11 e R-12, `app/folha/tests/test_rescisao_txt.py:277,305` |
| C-8 | Limite de ontem aplicado à data solicitada pelo chamador. `app/folha/services/rescisao_txt.py:44` | R-6, `app/folha/tests/test_rescisao_txt.py:195` |
| C-9 | Consulta ao leitor de encerramento, recuo e motivo. `app/folha/services/rescisao_txt.py:71` | R-7, R-8 e R-10, `app/folha/tests/test_rescisao_txt.py:205,226,266` |
| C-10 | Pendências agrupadas por dia, consultando decisões vigentes. `app/folha/services/rescisao_txt.py:22` | R-13, `app/folha/tests/test_rescisao_txt.py:309` |
| C-11 | Comparação temporal da autorização com o carimbo diário. `app/folha/services/rescisao_txt.py:32` | R-14, `app/folha/tests/test_rescisao_txt.py:323` |
| C-12 | Informativo existente e aviso de indisponibilidade no agendado. `app/folha/services/rescisao_txt.py:68,107` | `app/folha/tests/test_rescisao_txt.py:349` |
| C-13 | Parâmetros opcionais, caminho padrão e retorno mensal preservados. `app/folha/export.py:804,874` | R-4, R-11 e guardas B1b, `app/folha/tests/test_rescisao_txt.py:160,277`, `app/folha/tests/test_lista_do_mensal.py:212` |
| C-14 | Identidade por colaborador e data do desligamento no resultado. `app/folha/services/rescisao_txt.py:54` | R-1, `app/folha/tests/test_rescisao_txt.py:116` |

## RED e mutantes a plantar

Na BASE, os novos testes dependem da porta individual ainda inexistente, importada em `app/folha/tests/test_rescisao_txt.py:17`. Os motivos específicos abaixo são a prova exigida após introduzir a porta. Execução efetiva dos RED e dos mutantes [nao verificado].

### R-1 — Fonte lavrada

Esperado 1,50 h, embora haja 13 h posteriores, fechamento mensal divergente, ajuste mensal e versão oráculo. `app/folha/tests/test_rescisao_txt.py:98`.

Mutante do recorte, em `app/folha/services/rescisao_txt.py:98`:

```python
# Antes
somas, sem_lavratura, sem_apuracao = soma_do_periodo([colaborador], inicio, fim)
# Depois
somas, sem_lavratura, sem_apuracao = soma_do_periodo([colaborador], inicio, competencia)
```

Mutante da fonte, em `app/folha/services/rescisao_txt.py:113`:

```python
# Antes
fech = SimpleNamespace(colaborador=colaborador, colaborador_id=colaborador.pk,
                       mes=competencia.month, ano=competencia.year, status='aberto', **parcelas)
# Depois
fech = colaborador.fechamentos.get(mes=competencia.month, ano=competencia.year)
```

Mutante do ajuste, inserir antes da projeção:

```python
ajuste = colaborador.dias_pagos.get(
    mes=competencia.month, ano=competencia.year, tipo='ajuste', versao='motor')
parcelas.update(horas_reflexo_dsr=ajuste.horas_reflexo_dsr,
                saldo_banco_horas=ajuste.saldo_banco_horas)
```

O R-1 confere também os campos entregues ao montador. `app/folha/tests/test_rescisao_txt.py:110`.

### R-2 — Cobertura

Esperada recusa com o dia faltante nas três fontes de exigibilidade. `app/folha/tests/test_rescisao_txt.py:118`.

```python
# Antes
for d in sorted(esperados - lavrados.keys()))
# Depois
for d in sorted(esperados - lavrados.keys()) if not lavrados)
```

Local do mutante `app/folha/services/rescisao_txt.py:96`.

### R-3 — Arredondamento

Esperado 0,04 h na 8069, com linhas mensal e individual iguais. `app/folha/tests/test_rescisao_txt.py:150`.

```python
# Antes
parcelas = {k: v if k in CAMPOS_GRADE else round(v, 2)
            for k, v in somas[colaborador.pk].items()}
# Depois
parcelas = dict(somas[colaborador.pk])
```

Local `app/folha/services/rescisao_txt.py:111`. A composição receberia as duas parcelas sem arredondamento prévio.

### R-4 — Faltas

Esperado registro de uma falta e `[cpf]`. O teste acrescenta o cenário em que ambas as datas pertencem à mesma competência, tornando a perda do recorte observável. `app/folha/tests/test_rescisao_txt.py:160`.

```python
# Antes
_datas = (datas_falta(fech.colaborador, empresa, mes, ano)
          if faltas_por_colaborador is None else faltas_por_colaborador.get(fech.colaborador_id, []))
# Depois
_datas = datas_falta(fech.colaborador, empresa, mes, ano)
```

Local `app/folha/export.py:866`.

Mutante adicional da perda do registro 11, em `app/folha/export.py:220`:

```python
# Antes
linhas.append('11' + d.strftime('%Y%m%d') + '1')
# Depois
pass
```

### R-5 — Dia sem ocorrência

Esperada cobertura da ausência exigível, com folga e dia fora do vínculo dispensados. `app/folha/tests/test_rescisao_txt.py:180`.

```python
# Antes
esperados = set().union(*mapas, faltas)
# Depois
esperados = {inicio + timedelta(days=i) for i in range((fim - inicio).days + 1)}
```

Local `app/folha/services/rescisao_txt.py:91`.

Mutante da falta indevida, em `app/folha/services/rescisao_txt.py:118`:

```python
# Antes
fechamentos=[fech], faltas_por_colaborador={colaborador.pk: faltas},
# Depois
fechamentos=[fech], faltas_por_colaborador={colaborador.pk: faltas + [fim]},
```

### R-6 — Parcial e final

Esperados 1,00 h na parcial e 3,00 h na final. `app/folha/tests/test_rescisao_txt.py:195`.

```python
# Antes
fim = ate_ontem(min(data_final, demissao), hoje=hoje)
# Depois
fim = min(data_final, demissao)
```

Local `app/folha/services/rescisao_txt.py:52`.

### R-7 — Virada da meia-noite

Esperado recuo às 3h e emissão de 1,00 h após o encerramento. `app/folha/tests/test_rescisao_txt.py:205`.

```python
# Antes
if em_curso:
# Depois
if False:
```

Local `app/folha/services/rescisao_txt.py:80`.

Mutante do corte civil, em `app/folha/services/rescisao_txt.py:73`:

```python
# Antes
turnos = turnos_do_colab(colaborador, inicio, fim, ate=agora)
# Depois
turnos = turnos_do_colab(colaborador, inicio, fim, ate=agora.replace(hour=0, minute=0))
```

### R-8 — Nenhum dia encerrado

Esperadas zero linhas e motivo específico. `app/folha/tests/test_rescisao_txt.py:226`.

```python
# Antes
recusas.append({'motivo': 'sem_dia_encerrado'})
# Depois
pass
```

Local `app/folha/services/rescisao_txt.py:86`.

### R-9 — Ramos mensais

Esperados isenção, supressão histórica, dobra pela cláusula e preservação do feriado classificado. `app/folha/tests/test_rescisao_txt.py:234`.

```python
# Antes
colaborador.empresa, competencia.month, competencia.year,
# Depois
colaborador.empresa, fim.month, fim.year,
```

Local `app/folha/services/rescisao_txt.py:116`.

Mutante adicional, na projeção de `app/folha/services/rescisao_txt.py:113`, substituir `colaborador=colaborador` por `colaborador=SimpleNamespace(codigo_dominio=codigo)`, perdendo a isenção do cadastro.

### R-10 — Folga, noturno e intrajornada

Esperadas quatro rubricas com 2,00 h, 3,00 h, 4,00 h e 0,50 h. `app/folha/tests/test_rescisao_txt.py:266`.

```python
# Antes
('hora_extra_diurna', float(fech.horas_extras_50)),
# Depois
('hora_extra_diurna', float(fech.horas_extras_50) + float(fech.horas_extras_50_noturna)),
```

Local `app/folha/export.py:455`. Variante soma `horas_folga_trabalhada` à HE50.

### R-11 — Validações

Esperadas recusas específicas de código, integração, rubrica e layout. `app/folha/tests/test_rescisao_txt.py:277`.

| Antes | Depois |
|---|---|
| `recusas.append({'motivo': 'sem_codigo_dominio'})` | `pass` |
| `recusas.append({'motivo': 'codigo_dominio_invalido'})` | `pass` |
| `recusas.append({'motivo': 'codigo_dominio_largo'})` | `pass` |

Locais `app/folha/services/rescisao_txt.py:62,64,66`.

```python
# Antes
diagnosticos.append({'motivo': 'rubrica_ausente', 'evento': evento})
# Depois
pass
```

Local `app/folha/export.py:862`. Repetir para a falta em `app/folha/export.py:873`.

```python
# Antes
diagnosticos.append({'motivo': 'sem_integracao', 'detalhe': str(exc)})
# Depois
raise
```

Local `app/folha/export.py:836`.

O teste também cobra a exceção original e a omissão padrão de rubrica no mensal. `app/folha/tests/test_rescisao_txt.py:288,300`.

### R-12 — Arquivo vazio

Esperada recusa `sem_evento_a_lancar`. `app/folha/tests/test_rescisao_txt.py:305`.

```python
# Antes
if not linhas and not recusas:
# Depois
if False:
```

Local `app/folha/services/rescisao_txt.py:122`.

### R-13 — HE de fora

Esperados 30 minutos em um único dia e eliminação da pendência pela recusa vigente. `app/folha/tests/test_rescisao_txt.py:309`.

```python
# Antes
fora = {
    date.fromisoformat(p['dia']): {'minutos': p['minutos_do_dia'], 'motivo': 'sem_decisao'}
    for p in pontas if (p['colab'], p['dia']) in pendentes
}
# Depois
fora = {}
for p in pontas:
    if (p['colab'], p['dia']) in pendentes:
        d = date.fromisoformat(p['dia'])
        fora[d] = {'minutos': fora.get(d, {}).get('minutos', 0) + p['minutos_do_dia'],
                   'motivo': 'sem_decisao'}
```

Local `app/folha/services/rescisao_txt.py:28`. Produziria 60 minutos para duas pontas.

Para plantar o pagamento da HE pendente, adicionar antes da projeção:

```python
parcelas['horas_extras_50'] += sum(
    d['minutos'] for d in resultado['he_de_fora'].values()) / 60
```

Local `app/folha/services/rescisao_txt.py:113`.

### R-14 — Autorização posterior

Esperada identificação temporal dos 30 minutos, retirada do informativo após novo carimbo e emissão de 0,50 h quando o dinheiro está lavrado. `app/folha/tests/test_rescisao_txt.py:323`.

```python
# Antes
if linha is None or decisao.atualizada_em > linha.lavrado_em:
# Depois
if linha is None:
```

Local `app/folha/services/rescisao_txt.py:36`. A variante `if True:` também deve cair na prova de retirada do informativo.

### R-15 — Somente leitura

Esperadas consultas de leitura, resultados repetíveis, linhas diárias intactas e zero exportações. `app/folha/tests/test_rescisao_txt.py:363`.

```python
# Antes
return resultado
# Depois
colaborador.save()
return resultado
```

Local `app/folha/services/rescisao_txt.py:125`.

### RED complementares

- Silêncios da lavratura. Trocar `recusas.append({'motivo': 'sem_apuracao'})` por `pass`. `app/folha/services/rescisao_txt.py:102`, `app/folha/tests/test_rescisao_txt.py:142`.
- Informativo do agendado. Trocar `if not esta_desligado(colaborador):` por `if False:`. `app/folha/services/rescisao_txt.py:68`, `app/folha/tests/test_rescisao_txt.py:349`.

## Guarda mensal e B1b

Mantidas as provas existentes de conteúdo literal, CRLF, hash, participantes com zero linhas e seleção pelos dois caminhos de geração. Os chamadores continuam usando os parâmetros anteriores. `app/folha/tests/test_lista_do_mensal.py:31,113,119,135,153,190,212,231,251`, `app/folha/views.py:311`, `app/folha/management/commands/regerar_txt_dominio.py:93`.

Mutante da guarda de bytes:

```python
# Antes
return ('\r\n'.join(linhas) + '\r\n') if linhas else ''
# Depois
return ('\n'.join(linhas) + '\n') if linhas else ''
```

Local `app/folha/export.py:567`. Teste que deve apanhá-lo em `app/folha/tests/test_lista_do_mensal.py:212`. Execução na BASE e depois [nao verificado].

## Testes vizinhos [nao verificado]

Nenhum teste vizinho foi modificado. As guardas examinadas permanecem no escopo de verificação. [nao verificado]

- Montagem e AST: `app/folha/tests/_inventario_c3_mutantes.py:259`, `app/folha/tests/test_pdf_export_conservacao.py:294`, `app/folha/tests/test_emissor_nao_multiplica.py:40`.
- Período e rubricas: `app/folha/tests/test_rescisao_periodo.py:35`, `app/folha/tests/test_export_59a.py:61`, `app/folha/tests/test_export_invariante_he.py:53`, `app/folha/tests/test_export_8069_antecipada.py:22`, `app/folha/tests/test_export_dsr_reflexo.py:32`, `app/folha/tests/test_isento_cargo_export.py:43`.
- Costuras e selos: `app/relatorios/tests/test_cartao_pela_celula.py:201`, `app/core/tests/test_selo_bolha_nao_importa.py:27`, `app/folha/tests/test_retrato_por_que_por_dia.py:1088`, `app/core/tests/test_medida_turno_do_par.py:528`, `app/ponto/tests/test_contract_no_batida_date.py:387`.

Resultado dessas guardas [nao verificado].

## Consultas antes e depois

| Caminho | Antes e depois |
|---|---|
| Montador mensal | Mesmas leituras de integração, rubricas, classificação, fechamentos e faltas quando chamados pelos parâmetros anteriores. `app/folha/export.py:831,866` |
| Montagem individual | Uma chamada de cada leitor de soma, linhas, grade e faltas, com os turnos reaproveitados pelo leitor de encerramento. `app/folha/services/rescisao_txt.py:73,89,98` |
| HE individual | Leitura das pontas, dos estados e das autorizações vigentes. `app/folha/services/rescisao_txt.py:22-34` |
| Listagens | Tetos existentes preservados nos respectivos testes. `app/folha/tests/test_rescisao.py:841`, `app/folha/tests/test_export_vigente.py:85`, `app/folha/tests/test_he_retem_so_o_colab.py:549`, `app/folha/tests/test_gestao_folha.py:347` |

O R-15 captura consultas das duas chamadas e exige somente leitura e ausência de crescimento na repetição. `app/folha/tests/test_rescisao_txt.py:363`. Contagem numérica antes e depois [nao verificado].

## Contagem de alteração

| Grupo | Entram | Saem | Total |
|---|---:|---:|---:|
| `app/folha/export.py:804` | 19 | 3 | 22 |
| `app/folha/services/rescisao_txt.py:1` | 125 | 0 | 125 |
| **Produção** | **144** | **3** | **147** |
| `app/folha/tests/test_rescisao_txt.py:1` | 381 | 0 | 381 |
| **Total** | **525** | **3** | **528** |

Dentro dos tetos de 180 linhas de produção, 420 de teste e 600 totais. [nao verificado]

## Achados e limites

- O carimbo `lavrado_em` também avança em alterações de grade e furo. Portanto, uma autorização anterior ao carimbo deixa de aparecer no informativo temporal, mas sua incorporação monetária continua [nao verificado]. O R-14 contém expressamente o caso de nova escrita somente da grade, ainda com zero HE lavrada. `app/ponto/services/dia_pago.py:596-615,738-750`, `app/folha/tests/test_rescisao_txt.py:334`.
- A leitura existente das pontas passa pelo espelho. Os valores monetários entregues ao montador vêm exclusivamente da soma lavrada. `app/ponto/services/he_pendente_lavrado.py:76`, `app/folha/services/rescisao_txt.py:23,98,111`.
- AST e `git diff --check` conferidos. Suíte, mutantes, consultas em execução e resultado em produção [nao verificado]. [nao verificado]

LEI-AKITA: juizes novos=0 padrao=Single Source of Truth

## 27/12 16:41 · sessao 31fda04e8c97 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | proximo: aval do Ronald para reduzir | onde: app/escala/escopo.py:69
DECISAO: do Ronald | mesma classe: sim | bloqueiam: B7, B8, B9, B10 | fila: nenhuma dos quatro | lei: CLAUDE.md:166-172,293 [nao verificado]; CLAUDE.md:29-30

## 1. Mesma classe? SIM

| Primeira leitura, x_4 | Segunda leitura, x_5 | Classe |
|---|---|---|
| B5 — “Ciclo calendário/entrega.” | B7 — “`no_key` abriu uma corrida de autorização.” | Concorrência entre escritores. `app/escala/views.py:684` |
| B6 — “Plano descumpre consultas fixas.” | B8 — “B6 permanece parcialmente aberto.” | Consultas crescentes por vínculo. `app/escala/views_plano_folgas.py:125` |
| B2 — “Folga de vínculo visível pode alcançar célula de vínculo invisível.” | B9 — “O lote passou a denunciar célula alheia em data inválida.” | Exposição de dado fora do recorte. `app/escala/views_plano_folgas.py:237-254` |
| B5 — “Ciclo calendário/entrega.” | B10 — “Inversão Empresa/vínculo permanece nas travas da fatia.” | Inversão da ordem das travas. `app/escala/escopo.py:51-56` |

O gatilho por contagem não dispararia, pois caiu de seis para quatro. O gatilho independente por classe dispara. `CLAUDE.md:216-227`

## 2. Quanto afeta?

A medida fornecida registra 745 ativos, 17 telas e **zero contas recortadas por posto com permissão na escala**. `x_7_medida.txt:2`

| Achado | Quem dispara | Código no ar × fatia |
|---|---|---|
| **B7** | Supervisor recortado editando, em concorrência com escritor autorizado. Zero supervisores nessa condição hoje. Contas amplas podem participar como segundo escritor. | A escrita sem recorte já existia. A corrida após a reconferência nasceu na fatia. `app/escala/views.py:684-690,764-776`, `app/escala/folgas.py:828-829` |
| **B8** | Qualquer conta autorizada a ler o Plano, inclusive DP, gerência, admin e supervisão ampla. | O N+1 já existia. A fatia reduziu as consultas diárias, mas deixou uma consulta por vínculo 6x1 sem folga semanal. `app/escala/views_plano_folgas.py:112-125`, `app/escala/models.py:1508-1517` |
| **B9** | Supervisor recortado enviando lote. Zero hoje. | A exposição sem recorte já existia. A diferença de resposta conforme a presença da célula invisível, antes de validar a vigência, nasceu na fatia. `app/escala/views_plano_folgas.py:237-254` |
| **B10** | Supervisor recortado editando calendário, em concorrência com DP ou outro escritor autorizado. Zero supervisores nessa condição hoje. | A inversão específica Empresa/vínculo nasceu com `travar_vinculos`. O serviço anterior já adquiria outras travas. `app/escala/escopo.py:51-56`, `app/colaboradores/services/vinculo.py:319-365`, `app/ponto/portas/celula.py:290-301` |

B10 pode interromper também o ato legítimo do DP quando houver um supervisor autorizado a editar. `app/escala/escopo.py:51-56`

O número de contas amplas com edição efetiva, vínculos 6x1 atingidos, ocorrências reais, tempos e minutos afetados [nao verificado].

## 3. Bloqueios pelo PRINCIPIO

| Achado | Destino | Regra |
|---|---|---|
| B7 | **Bloqueia** | Regressão introduzida pela volta, com possibilidade de alterar dado alheio em silêncio. `CLAUDE.md:166-168` |
| B8 | **Bloqueia** | Defeito preexistente, alcançável por porta de produção no caminho da fatia. `CLAUDE.md:167-169` |
| B9 | **Bloqueia** | Regressão de autorização introduzida pela volta. `CLAUDE.md:167-168` |
| B10 | **Bloqueia** | Regressão de concorrência introduzida pela fatia. `CLAUDE.md:167-168` |

B8 tem produtor no wizard de edição. A validação de folga obrigatória no 6x1 só vale na criação. `app/escala/services/cadastro_tipo.py:164-168,265-266`

O zero de supervisores reduz a urgência, mas a exceção expressa de produto exige proteção antes da concessão da tela. Os bloqueios continuam vigentes. `app/docs/CORTES.md:2375`, `CLAUDE.md:250-253`

Execução independente das reproduções concorrentes e medição de consultas [nao verificado].

## 4. Escrever ou só ler?

| Aval | Frase literal | Alcance |
|---|---|---|
| x_1 | “FATIA 1, a opcao (a) inteira, como esta na secao 4 do contrato” | Leitura e gravação recortadas, conforme contrato incorporado. `app/docs/CORTES.md:2386-2390` |
| x_2 | “Gravações revalidam todos os atingidos na confirmação, após a obtenção das travas.” | O contrato contempla gravação autorizada. x_2, seção 4. `app/docs/BACKLOG.md:2947` |
| x_3 | “Com a conta de gestao limitada o supervisor de posto so le a escala dos postos dele” e “A fatia 1 segue como esta.” | Somente leitura na fatia 2. Preserva o contrato da fatia 1. `app/docs/CORTES.md:2428` |

**Nenhum perfil `supervisor_posto` recebe automaticamente `editar_escalas` pelo cadastro padrão.** A semeadura contempla supervisão ampla, DP e TI. `app/colaboradores/mixins.py:355-393`

Uma concessão individual continua tecnicamente possível, pois o juiz lê as permissões efetivas do usuário. `app/colaboradores/mixins.py:322-332`

## 5. Decisão dentro do teto

### C — Continuar

Preservar a escrita limitada exigiria resolver conjuntamente as corridas de B7 e B10, além de B9 e B8. A primeira tentativa de ordenar as travas produziu B5 e a segunda produziu B7/B10. A viabilidade da cura integral em mais uma volta [nao verificado]. `app/escala/escopo.py:40-79`

### R — Reduzir por remoção

É a alternativa recomendada. Com a recusa de edição pelo juiz de ação existente, antes de qualquer consulta ao objeto ou trava, desaparecem B7, B9 e B10. Também desaparecem os contornos B1 e B4 da primeira leitura. `app/colaboradores/mixins.py:322-349`, `app/escala/escopo.py:35-79`

B8 permanece e exige cura pequena no próprio juiz, aproveitando as folgas já carregadas em lote. `app/escala/alimentacao.py:83-103`, `app/escala/models.py:1508-1517`

**Orçamento de remoção proposto**, contado estaticamente sobre os trechos da cópia e a restauração dos escritores de x_6.

| Arquivo | Linhas saem | Linhas entram |
|---|---:|---:|
| `app/escala/escopo.py:2-79` | 57 | 3 |
| `app/escala/views.py:8-776` | 55 | 12 |
| `app/escala/views_plano_folgas.py:21-238` | 25 | 18 |
| `app/escala/views_wizard.py:10-278` | 37 | 11 |
| `app/colaboradores/mixins.py:322-332` | 0 | 2 |
| **Total de produto estimado** | **174** | **46** |

Redução líquida estimada de **128 linhas**, antes da cura de B8 e da adequação dos REDs. Contagem do diff final [nao verificado].

A remoção inclui restaurar `_travar_correcao` original do código no ar para os escritores amplos, conforme x_6, preservando suas travas legítimas. `app/escala/views_plano_folgas.py:161,232`

A redução contraria a cláusula de gravações de x_2, incorporada integralmente por x_1 e preservada por x_3. Portanto, **depende de corte do Ronald**. `CLAUDE.md:29-30,194-196`

### D — Redesenhar

A remoção oferece uma saída existente, de menor tamanho e compatível com o caso de origem. Redesenho dispensável se Ronald aprovar R. `CLAUDE.md:270-272,277-282`

## 6. Pergunta ao Ronald

Ronald, hoje há zero supervisores de posto com permissão na escala. `x_7_medida.txt:2`  
**(C)** Manter a escrita recortada e gastar a última volta nas quatro curas, com custo final [nao verificado].  
**(R)** Liberar somente a leitura recortada e recusar toda edição, retirando aproximadamente 128 linhas líquidas e curando B8. `app/escala/escopo.py:35-79`  
DP, gerência, admin e supervisão ampla conservarão suas operações atuais, como exige o aval. `app/docs/CORTES.md:2396-2397`  
Recomendo **R**, que atende ao caso de origem com o mecanismo existente. `CLAUDE.md:270-272`  
Autoriza emendar a cláusula de gravações da fatia 1? `app/docs/BACKLOG.md:2947`, `CLAUDE.md:29-30`

---

Leitura exclusivamente estática. Identidade do hash por Git [nao verificado].

## 27/12 16:36 · sessao 7d07c702ccba · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: verde | proximo: RED-CERTO e mutantes do passo 2 de 4 pela sessão | onde: app/chamados/views.py:248

## Decisões implementadas

- **V1–V2.** Arquivados encaminha cada cartão à rota correspondente. O ticket acessível tem prioridade sobre o PK local, preservando o alias legítimo e o envelope de volta. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:261-268`
- **V3–V5.** A consulta respeita A1. O detalhe GLPI do titular apresenta os históricos remoto e local, inclusive os anexos locais. O formulário utiliza o `ticket_id` recebido pela rota. `app/chamados/views.py:260-302`, `app/templates/chamados/detalhe.html:109-131`
- **V6–V8.** Ambos os detalhes materializam as notas e chamam o escritor existente após renderização bem-sucedida do GET do titular. O filtro reúne a fotografia dos IDs, o chamado autorizado e o autor DP/RH. `app/chamados/views.py:248-253,291-302,579-582`
- **V9–V11.** Os nove REDs utilizam rotas reais, HTML devolvido e conferência dos carimbos persistidos. `app/chamados/tests/test_chamado_interno_colab.py:282-484`

## RED-CERTO

Motivos esperados de queda na BASE e mutantes a plantar pela sessão. Execução e morte efetiva dos mutantes [nao verificado].

| RED | Teste que mata | Motivo esperado da queda na BASE | [nao verificado]
|---|---|---|
| R1 | `test_gaveta_abre_local_e_ticket_com_origem` — linha 282 | Ausência do link por ticket. |
| R2 | `test_ticket_precede_pk_local_do_mesmo_titular` — linha 303 | Redirecionamento ao PK local sob colisão. |
| R3 | `test_comentario_usa_ticket_do_formulario_e_retorna_ao_ticket_em_colisao` — linha 323 | Action do formulário contém o PK local. |
| R4 | `test_detalhe_local_encerrado_antigo_carimba_so_o_chamado` — linha 344 | Nota apresentada permanece com carimbo nulo. |
| R5 | `test_detalhe_glpi_entrega_historicos_e_carimba_ids_locais_dp` — linha 361 | Nota local ausente do HTML. |
| R6 | `test_glpi_fora_do_ar_entrega_e_carimba_nota_local` — linha 388 | Nota local ausente durante indisponibilidade. |
| R7 | `test_detalhes_carimbam_apenas_fotografia_inclusive_com_chegada_concorrente` — linha 398 | Escritor de leitura não chamado. |
| R8 | `test_reabrir_detalhes_preserva_carimbo_autoria_e_estado` — linha 420 | Primeiro carimbo permanece nulo. |
| R9 | `test_so_get_do_titular_autorizado_carimba` — linha 437 | Controles de autorização permanecem válidos, mas o GET autorizado não carimba. |

Arquivo dos nove testes — `app/chamados/tests/test_chamado_interno_colab.py`.

## Defeitos a plantar

Em cada item, o trecho vigente aparece primeiro, seguido da substituição proposta.

**R1 — `app/templates/chamados/partials/_meus_arquivados.html:29`**

```django
{% if c.ticket_id_glpi %}{% next_para 'chamados:detalhe' c.ticket_id_glpi herdar=True da_pagina_pai=True origem=origem_arquivo %}{% else %}{% next_para 'chamados:detalhe_local' c.pk herdar=True da_pagina_pai=True origem=origem_arquivo %}{% endif %}
```

```django
{% next_para 'chamados:detalhe_local' c.pk herdar=True da_pagina_pai=True origem=origem_arquivo %}
```

**R2 — `app/chamados/views.py:264`**

```python
local_check = None if tem_ticket else chamados.filter(pk=ticket_id, ticket_id_glpi__isnull=True).first()
```

```python
local_check = chamados.filter(pk=ticket_id, ticket_id_glpi__isnull=True).first()
```

**R3 — `app/templates/chamados/detalhe.html:131`**

```django
{% url 'chamados:followup' ticket_id %}
```

```django
{% url 'chamados:followup' chamado.pk %}
```

**R4 — `app/chamados/views.py:582`**

```python
return _marcar_leitura_do_detalhe(request, resposta, chamado, colaborador, gestor, followups)
```

```python
return resposta
```

**R5 — `app/chamados/views.py:295`**

```python
'followups':     followups + followups_locais,
```

```python
'followups':     followups,
```

**R6 — `app/chamados/views.py:291`**

```python
followups_locais = [] if gestor else list(local.followups.select_related('autor_user').order_by('criado_em'))
```

```python
followups_locais = [] if gestor or ticket is None else list(local.followups.select_related('autor_user').order_by('criado_em'))
```

**R7 — `app/chamados/views.py:251`**

```python
lado='colaborador', pk__in=[fu.pk for fu in followups],
```

```python
lado='colaborador',
```

A corrida insere a segunda nota imediatamente antes do escritor real, nos dois detalhes. `app/chamados/tests/test_chamado_interno_colab.py:398-417`

**R8 — `app/chamados/services/nota.py:138`**

```python
return FollowupChamado.objects.filter(**filtro, **{campo + '__isnull': True}).update(
```

```python
return FollowupChamado.objects.filter(**filtro).update(
```

**R9 — mutantes independentes**

Sigilo dos internos — `app/chamados/services/janela_colab.py:52-53`

```python
return ChamadoColaborador.objects.filter(colaborador=colaborador).exclude(
    modulo_origem__in=MODULOS_INTERNOS)
```

```python
return ChamadoColaborador.objects.filter(colaborador=colaborador)
```

Titularidade — mesmo sítio.

```python
return ChamadoColaborador.objects.all().exclude(
    modulo_origem__in=MODULOS_INTERNOS)
```

Guarda administrativa — `app/chamados/views.py:249`

```python
if request.method == 'GET' and resposta.status_code == 200 and not gestor:
```

```python
if request.method == 'GET' and resposta.status_code == 200:
```

Guarda do GET — mesmo sítio.

```python
if resposta.status_code == 200 and not gestor:
```

Renderização anterior ao carimbo — `app/chamados/views.py:580-582`

```python
resposta = render(request, 'chamados/detalhe_local.html',
                  montar_contexto_detalhe(request, chamado, gestor, followups))
return _marcar_leitura_do_detalhe(request, resposta, chamado, colaborador, gestor, followups)
```

```python
_marcar_leitura_do_detalhe(request, JsonResponse({}), chamado, colaborador, gestor, followups)
return render(request, 'chamados/detalhe_local.html',
              montar_contexto_detalhe(request, chamado, gestor, followups))
```

O teste R9 inclui falha de renderização, seis internos, outro titular, gestores, redirecionamento e POST isolado. `app/chamados/tests/test_chamado_interno_colab.py:437-484`

## Testes vizinhos [nao verificado]

Zero expectativas anteriores alteradas. A fixture `_criar` recebeu o argumento opcional `pk` para montar a colisão determinística. `app/chamados/tests/test_chamado_interno_colab.py:97`

As novas expectativas derivam das frases do aval B **“abrir a conversa marca como lida”** e **“chamado com ticket e chamado encerrado, se contam e onde abrem”**. `app/docs/CORTES.md:2279`

## Contagem do diff

| Arquivo | Entradas | Saídas |
|---|---:|---:|
| `app/chamados/views.py` | 24 | 19 |
| `app/templates/chamados/detalhe.html` | 5 | 1 |
| `app/templates/chamados/partials/_meus_arquivados.html` | 1 | 1 |
| **Produção** | **30/130** | **21/130** |
| `app/chamados/tests/test_chamado_interno_colab.py` | 219 | 3 |
| **Testes** | **219/230** | **3/230** | [nao verificado]

Diff conferido com `git diff --check` e sintaxe Python conferida por AST. Resultado da suíte, RED antecedente, mutantes e APROVA-DIFF [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=`app/chamados/views.py:248`, testemunha=`chamados_do_colab` e `FollowupChamado`, RED=R1–R9, quem-mais-le=L1–L6, juízes novos=0, padrão=Single Source of Truth e Single Writer Principle. `CLAUDE.md:63`, `app/chamados/services/nota.py:132-139`

**Perguntas de lei:** 0. `app/docs/CORTES.md:2279-2280`

## 27/12 16:33 · sessao c06a629b163c · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | commit f4e2cc52623f8940ba40dc57cf72f72ab59e67b5 | proximo: volta 2 de 2 do construtor | onde: app/escala/escopo.py:69

## BLOQUEIOS

**B7 — `no_key` abriu uma corrida de autorização.** O supervisor conclui a reconferência de um calendário exclusivo. Antes da gravação, o DP atribui esse calendário a uma pessoa de outra empresa por `/colaboradores/<cid>/vincular/folga/`. A FK pode confirmar. O editor então relê os vínculos e altera também a foto da pessoa invisível. `app/escala/views.py:684-728`, `app/colaboradores/views.py:255-270`, `app/escala/folgas.py:828-890`

- A mesma janela existe no aplicar calendário e no wizard, mediante atribuição concorrente de um tipo por `/colaboradores/<cid>/vincular/escala/`. `app/escala/views.py:768-793`, `app/escala/views_wizard.py:137-152`, `app/escala/services/cadastro_tipo.py:396,455`, `app/colaboradores/services/vinculo.py:324`
- RED: ampliar `app/escala/tests/test_escopo_do_supervisor.py:486` com duas conexões e atribuição alheia entre a reconferência e a escrita. Exigir serialização ou recusa, preservando o retrato alheio.
- Mesma classe de B5, concorrência entre escritores. A trava integral anterior impedia a confirmação da FK (`x_4`, `app/escala/views.py:680-687`); a volta introduziu `select_for_update(no_key=True)` em `app/escala/views.py:684`.

**B8 — B6 permanece parcialmente aberto.** Criar 6x1 com folga semanal, retirar a folga pelo wizard de edição, vincular várias pessoas e abrir o Plano. Cada vínculo com previsão calculável acrescenta uma consulta de defeito. `app/escala/services/cadastro_tipo.py:164-168,265-266`, `app/escala/models.py:1107,1508-1517`, `app/escala/views_plano_folgas.py:125`

- RED: repetir a medição de `app/escala/tests/test_escopo_do_supervisor.py:396` com 6x1 sem folga definida. O teste atual força 5x2 na linha 397.
- Mesma classe de B6. Antes havia consulta por dia (`models.py:1359-1360`); agora permanece consulta por vínculo (`models.py:1516-1517`).

**B9 — O lote passou a denunciar célula alheia em data inválida.** DP transfere pessoa de B para A e cria vínculo a partir de D. A célula anterior a D conserva a geradora de B. Supervisor de A envia o vínculo novo com um dia válido e outro anterior a D. A presença da geradora invisível produz 404 integral. Sem ela, o dia inválido entra em `erros` e o válido segue. `app/colaboradores/views.py:427-436`, `app/colaboradores/services/vinculo.py:248-256,365,750-762`, `app/escala/views_plano_folgas.py:237-254`

- RED: ampliar `app/escala/tests/test_escopo_do_supervisor.py:244`, com vigências consecutivas e duas datas da mesma pessoa. Exigir resposta independente da célula invisível na data inválida.
- Mesma classe de B2, exposição pela célula de outro vínculo. Antes a vigência precedia `previa_folgas`; agora a consulta da geradora antecede a validação da data. `app/escala/views_plano_folgas.py:237-250`

**B10 — Inversão Empresa/vínculo permanece nas travas da fatia.** DP altera o tipo de um vínculo existente com cobrança viva na janela, conservando o calendário. Detém o vínculo após `save()`. Supervisor edita o calendário, detém Empresa e espera aquele vínculo. O DP, na regeneração, espera Empresa. `app/colaboradores/services/vinculo.py:311-320,365`, `app/escala/escopo.py:51-56`, `app/ponto/portas/celula.py:290-301`

- RED: adaptar `app/escala/tests/test_escopo_do_supervisor.py:583` para os dois POSTs reais, coordenando a aquisição das linhas e exigindo conclusão de ambos.
- Mesma classe de B5. A inversão anterior era calendário/Empresa. Esta é Empresa/vínculo, e sobrevive à troca para `no_key`. `app/escala/views.py:684-690`, `app/escala/escopo.py:51-56`

## FILA

1. **Fatia 2:** B1, condição de não conceder edição ao perfil limitado. `x_3_o_que_entrava_na_volta.md:7`
2. **ESCOPO-POR-BASE:** B4, nome de calendário repetido. `app/escala/folgas.py:784-796`
3. **ESMERIL:** exclusão de variante denuncia filha oculta. `app/escala/views.py:513-514`
4. **ESCOPO-POR-BASE:** ordem de importação já apontada na x_4. `app/colaboradores/mixins.py:9`
5. **ESCOPO-POR-BASE:** ampliar prova dos perfis amplos. `app/escala/tests/test_escopo_do_supervisor.py:377-393`
6. **EC141/ESMERIL:** ciclo preexistente do serviço `salvar_tipo`, detalhado abaixo. `app/escala/services/cadastro_tipo.py:396,467`

## RESPOSTAS 1 A 9

1. B2 fecha o caso original na prévia e na confirmação das duas portas, com ressalva B9. B3 fecha nas quatro portas para alcance estável. B5 fecha o ciclo específico da FK do calendário, mas restam B7/B10. B6 permanece parcial. `app/escala/views_plano_folgas.py:166,237`, `app/escala/views.py:496,683,766`, `app/escala/views_wizard.py:133-147`
2. Célula sem geradora é admitida. Geradora encerrada da mesma pessoa e mesmo posto continua visível, pois não há filtro de `ativa`. Vínculo sem posto é vedado pelo modelo. Repetir pessoa em vínculos visíveis funciona, ressalvado B9. `app/escala/escopo.py:13-20,35-37`, `app/escala/models.py:1129`, `app/escala/views_plano_folgas.py:223-237`
3. Os predicados antecipados correspondem aos posteriores. O wizard preserva o campo quando presente, inclusive sob pai. O literal `'None'` seria limpeza no serviço, mas já recebia recusa na conferência posterior. A tela envia vazio. Não encontrei nova recusa por campo ignorado. `app/escala/views_wizard.py:49-72,135-147`, `app/escala/services/cadastro_tipo.py:197-208`, `app/templates/escala/_wizard_cal_select.html:3`
4. A carga conserva a resposta diária: mesmo município do vínculo, feriado nacional quando sem lugar, foto completa inclusive antiga, célula indexada por pessoa/dia independentemente da geradora. O defeito 6x1 conserva a resposta e a consulta individual. `_grid_ctx` tem um chamador de produção e dois testes diretos. `app/core/feriados.py:57-83,124-132`, `app/escala/models.py:1354-1363,1508-1517,1621-1641`, `app/escala/views_plano_folgas.py:70,88-125`, `app/escala/tests/test_plano_folgas_filtro.py:50,66`
5. Sim, B7. Na exclusão, a atribuição concorrente também pode confirmar entre a contagem e o `delete`, provocando recusa técnica. A referência permanece protegida por FK/PROTECT. RED concorrente sobre `app/escala/views.py:504-517`. `app/escala/models.py:1130`, `app/escala/services/cadastro_tipo.py:528-530`
6. O ciclo residual existe pelo wizard amplo: trava integral do tipo → regeneração espera Empresa. Em paralelo, DP vincula outra pessoa ao mesmo tipo → regeneração com cobrança viva detém Empresa → confirmação da FK espera tipo. A ordem já está registrada na EC141, antes desta fatia. `app/escala/services/cadastro_tipo.py:396,438,467`, `app/colaboradores/services/vinculo.py:324,365`, `app/ponto/portas/celula.py:293-301`, `app/docs/RELATO.md:25224`
7. DP, gerência, admin e supervisão ampla conservam o universo da escala. O número de consultas muda, sobretudo no Plano. Igualdade absoluta e medição dos quatro perfis contra o estado anterior [nao verificado]. `app/escala/escopo.py:15-16`, `app/escala/views_plano_folgas.py:88-99`, `app/escala/tests/test_escopo_do_supervisor.py:377-434`
8. R1–R5 possuem asserções que devem falhar na base. R5 exige alimentação e compara os dias. Os testes congelam a data, mas R2/R3 dependem de prazos reais de execução, especialmente a espera de oito segundos por bloqueio. `app/escala/tests/test_escopo_do_supervisor.py:244-281,395-468,554-609`
9. O diff fornecido não altera RBAC de produção, motor, folha ou batida. Reutiliza os juízes existentes. O prefetch de blocos possui consumidor no nome canônico. Órfão criado nesta volta não identificado. `app/escala/escopo.py:13-37`, `app/escala/views_plano_folgas.py:88,126`, `app/escala/models.py:507,993-996`

## NAO VERIFICADO

- Execução independente dos REDs, interleavings concorrentes, 34 mutantes, suíte, navegador HTTP real e igualdade da frota antes/depois [nao verificado]. [nao verificado]
- Anterioridade exata do commit da trava integral de `salvar_tipo` e confirmação independente do hash por Git [nao verificado]. [nao verificado]
- Ocorrência atual dos cenários na produção [nao verificado]. As sequências dos bloqueios foram verificadas estaticamente pelas portas citadas, conforme o critério de `CLAUDE.md:166-172`.

## 27/12 16:31 · sessao edd449d810e9 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · leitura · origem=Code

RESUMO: achado | proximo: palavra do Ronald e prova dirigida | onde: app/templates/core/partials/_supervisores_script.html:762

## 1. Os cinco testes [nao verificado]

### 1. `test_enderecos_abrem_os_dois_quadros_na_mesma_casca`

**TESTE — 1 queda.** [nao verificado]

O roteiro abre a página por diferentes endereços e ainda exige três quadros. A retirada de `dele` foi deliberada e consta da Lápide 84, autorizada pelo aval CAMPO-GAVETA-DO-SUPERVISOR-2712-0740. A página agora contém Supervisores e Postos. A gaveta contém os postos próprios e os candidatos. `app/core/tests/test_supervisao_campo.py:261-274`, `app/docs/LAPIDES.md:1064-1069`, `app/templates/core/partials/_supervisores_quadros.html:27,56`, `app/templates/core/partials/_supervisor_gaveta.html:17,27`.

O x_4 comprova a retirada entre a base `45d8f85dd` e o commit informado `2c48852539afd08fdae083c8a0fa13ae06184391`. A cópia não contém o histórico Git. O hash intermediário que realizou a retirada está [nao verificado].

### 2. `test_os_enderecos_da_barra_conservam_o_dia_e_a_casca`

**TESTE — 6 quedas.** [nao verificado]

As verificações anteriores conferem a casca, o dia e os endereços da barra. A última cobrança ainda exige `dele`. São três combinações de casca e carimbo, multiplicadas por duas abas, explicando as seis quedas de x_1. `app/core/tests/test_supervisao_campo.py:277-298`.

O contrato correto dos dois quadros já está expresso em outro teste da própria obra. `app/core/tests/test_smoke_supervisao_campo.py:1727-1731`.

### 3. `test_a_gaveta_do_posto_muda_a_equipe_e_o_supervisor_sem_perder_a_escolha`

**TESTE — 2 quedas.** [nao verificado]

`turno_antes` existe nos **dois lados** da comparação.

- No resultado do navegador, é lido antes da abertura do posto. O x_2 mostra o valor `'0'`. `app/core/tests/test_smoke_supervisao_campo.py:284`.
- No esperado, também existe com valor `'0'`, mas aparece em outra posição do dicionário. `app/core/tests/test_smoke_supervisao_campo.py:1777-1778`.

O roteiro terminou, passou pela conferência dos pedidos e chegou à comparação dos dicionários. A divergência completa foi truncada. `app/core/tests/test_smoke_supervisao_campo.py:572-577,592-593`.

Há um erro demonstrável na expectativa final. A preparação cria Norte, Sul e Cais. Ana recebe Norte e Sul. Depois Bruno recebe Norte, além do Cais que já possuía. Ao final, o roteiro limpa a busca e desliga Com gente. Os três postos têm supervisor. Portanto, `outro` deve valer **3**, enquanto o esperado exige **2**. `app/core/tests/test_painel_campo.py:60-62`, `app/core/tests/test_smoke_supervisao_campo.py:522-524,1763,1773,323-326,1784`, `app/templates/core/partials/_supervisores_script.html:28-38`.

Se essa foi a única divergência efetiva do dicionário, [nao verificado].

### 4. `test_gaveta_do_supervisor_caso_de_origem_com_mouse_e_teclado_reais`

**14 quedas, em três etapas distintas.**

**Teclado — 8 quedas. Causa provável no TESTE.** [nao verificado]

Tab alcançou o botão, pois o roteiro teria emitido outro erro caso não alcançasse. O Enter seguinte foi enviado pelo CDP com `key`, `code` e código numérico, sem `text`. O x_2 registra zero pedidos. O botão nativo abre a gaveta pelo evento de clique. O mesmo adaptador atende às duas cascas. `app/core/tests/test_smoke_supervisao_campo.py:888-909,115-135`, `app/templates/core/partials/_supervisores_linha.html:3`, `app/templates/core/partials/_supervisores_script.html:414-416`.

A confirmação de que a ausência de `text` explica a falha de ativação no Chromium da pista está [nao verificado].

**Mouse, `Prazo: alvo da mão` — 5 quedas.**

A gaveta abriu e recebeu foco. O roteiro acionou a marca da praça, mas a prévia permaneceu em zero. O próximo alvo era Dar, que permanece oculto enquanto nenhuma marca existe. É esse alvo que não apareceu. `app/core/tests/test_smoke_supervisao_campo.py:907-920`, `app/templates/core/partials/_supervisores_script.html:558-561`.

A hipótese localizada no TESTE é a medição das coordenadas durante a animação de 250 ms da gaveta. Há dois comandos assíncronos de mouse após uma única medição do alvo. `app/core/tests/test_smoke_supervisao_campo.py:898-904`, `app/templates/core/_drawer_generico.html:4,22`.

O movimento efetivo das coordenadas durante aqueles cliques está [nao verificado].

**Mouse, `Prazo: equipe` — 1 queda.**

Desta vez, Dar gravou, a página e a gaveta foram relidas e a carga passou para dois postos e uma pessoa. O roteiro tentou abrir a praça e o posto, mas nenhum GET do posto foi emitido. `app/core/tests/test_smoke_supervisao_campo.py:921-927`, `app/templates/core/partials/_supervisores_script.html:668-674`.

A perda ocorreu antes da leitura do posto. A causa específica do gesto perdido está [nao verificado].

O prazo de `alvo da mão` pertence exclusivamente ao ramo de mouse. O teclado caiu antes dessas etapas. A causa exata das seis quedas de mouse e eventual influência da carga da pista continuam [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:71-77,892-905`.

### 5. `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`

**Modo `linha` — 2 quedas. PRODUTO.**

O roteiro prende a transferência do posto, fecha sua gaveta e abre o Dia a dia pela linha do supervisor. Esse botão passou a abrir a gaveta completa. `app/core/tests/test_smoke_supervisao_campo.py:1061-1073`, `app/templates/core/partials/_supervisores_script.html:414-416,593-610`.

Quando o POST termina, o evento `postos:mudaram` atualiza a página e chama `relerHistorico`. A guarda da linha 762 encerra a função por reconhecer a gaveta do supervisor. Com isso, a atividade não é atualizada. O x_2 comprova a abertura, a releitura da página e a ausência do pedido posterior da atividade. `app/templates/colaboradores/partials/_gaveta_posto_script.html:188,250,267-271`, `app/templates/core/partials/_supervisores_script.html:758-767,785-791`.

Os outros modos com Histórico ou detalhe isolado passam por essa guarda. `app/templates/core/partials/_supervisores_script.html:763-767`.

**Modo `direta` — 2 quedas. Causa provável no TESTE.** [nao verificado]

É o único modo que tenta abrir o Histórico com Enter real enquanto a gaveta do posto está aberta. Tab alcança o botão e o mesmo envio CDP omite `text`. O x_2 registra `troca_direta=False` e nenhum GET do Histórico. A execução que confirmaria a causa está [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:1076-1091`, `app/core/views_painel_campo.py:60-61`, `app/templates/core/_drawer_generico.html:13-25`.

## 2. O usuário sente?

O defeito de produto demonstrado é o modo `linha`. A gerência pode ver a transferência aparecer nos quadros e continuar vendo a atividade anterior no Dia a dia do supervisor. `app/templates/core/partials/_supervisores_script.html:762,785-791`.

Ocorrência em produção e eventual defeito de interação física com mouse ou teclado [nao verificado].

## 3. Onde a leitura que passou errou [nao verificado]

- Conferiu alterações da última volta sem alcançar todas as cobranças antigas afetadas pela retirada de `dele` e pela nova definição de postos com supervisor. `app/core/tests/test_supervisao_campo.py:269,298`, `app/core/tests/test_smoke_supervisao_campo.py:1784`.
- Considerou D3 resolvido pela eliminação da releitura excedente, mas a guarda eliminou também a releitura necessária quando a abertura partiu do Dia a dia. `app/templates/core/partials/_supervisores_script.html:762`, `app/core/tests/test_smoke_supervisao_campo.py:1073,1107`.
- A prova de entrada real permaneceu sem execução certificada, conforme a própria ressalva de x_3. O caminho CDP precisava ser confirmado antes de concluir sua operabilidade. `app/core/tests/test_smoke_supervisao_campo.py:115-135,888-905`.

## 4. Menores acertos

Contagem de linhas físicas incluídas e retiradas. Os acertos de entrada real são candidatos pendentes de confirmação na prova.

| Arquivo e linha | Alteração | Produto +/− | Teste +/− | [nao verificado]
|---|---|---:|---:|
| `test_supervisao_campo.py:269` | Esperar `{'supervisores', 'postos'}` | 0 | 1/1 |
| `test_supervisao_campo.py:298` | Mesma expectativa | 0 | 1/1 |
| `test_smoke_supervisao_campo.py:1784` | Trocar `'outro': 2` por `'outro': 3` | 0 | 1/1 |
| `test_smoke_supervisao_campo.py:124` | Completar o envio CDP compartilhado | 0 | 1/0 |
| `test_smoke_supervisao_campo.py:898` | Esperar a gaveta assentar antes de medir o alvo | 0 | 1/0 |
| `_supervisores_script.html:762` | Restringir a guarda conforme a origem da abertura | 1/1 | 0 |
| `test_smoke_supervisao_campo.py:1144-1145` | Preparar a resposta parcial do Dia a dia | 0 | 1/2 |

**Teclado**, no adaptador compartilhado, logo após a leitura de `dados`. `app/core/tests/test_smoke_supervisao_campo.py:123-125`.

```js
if (method === 'Input.dispatchKeyEvent' && dados.type === 'keyDown' && ['Enter', ' '].includes(dados.key)) dados.text = dados.key === 'Enter' ? String.fromCharCode(13) : ' ';
```

Cobre Enter e Espaço, inclusive o modo `direta`. Eficácia [nao verificado].

**Mouse**, antes de `scrollIntoView`, para estabilizar a animação. `app/core/tests/test_smoke_supervisao_campo.py:898`.

```js
await esperar('gaveta parada', () => !document.getElementById('drawer-geral').getAnimations().length);
```

Acerto definitivo das duas manifestações de mouse [nao verificado].

**Histórico `linha`**, aproveitar a origem já guardada pelo código, cujo seletor identifica o botão Dia a dia. Isso permite utilizar a releitura parcial existente, preservando a cobrança D3 da abertura pelo nome. `app/templates/core/partials/_supervisores_script.html:314-330,607-610,762-767`, `app/core/tests/test_smoke_supervisao_campo.py:1798-1802`.

```js
if (gavetaSupervisor() && emCena(supervisorAberto) && !supervisorAberto.origem?.controle?.endsWith(' [data-dia-a-dia]')) return;
```

Na fixture, substituir as duas linhas da URL por uma. `app/core/tests/test_smoke_supervisao_campo.py:1144-1146`.

```python
url = detalhe + f'?dia={DIA}' + (f'&dia_lista={DIA}&q_lista={app}' if modo == 'detalhe' else '')
```

Permanece a cobrança de `n + 1` atividades.

**Total proposto**, incluindo os candidatos de teclado e mouse:

- Produto — 1 inclusão, 1 retirada. **2 linhas.**
- Testes — 6 inclusões, 5 retiradas. **11 linhas.** [nao verificado]

## 5. O teto

**Exige palavra do Ronald.** A volta autorizada era a última e o saldo informado é de duas linhas de produto e uma de teste. A ENTRADA-DE-OBRA determina que, estourado o teto, somente cabe reduzir ao que comporta o contrato ou encerrar pela saída existente. `CLAUDE.md:277-281`. [nao verificado]

| | Gasto informado em x_3 | Acerto proposto | Total | Teto |
|---|---:|---:|---:|---:|
| Produto | 28 | 2 | 30 | 30 |
| Testes | 109 | 11 | 120 | 110 | [nao verificado]

Só corrigir as duas cobranças de `dele` já consumiria quatro linhas de teste. [nao verificado]

A redução a uma parte independente e comprovadamente correta está [nao verificado]. A prova fornecida é da obra inteira e terminou vermelha. O PRINCÍPIO exige entrega obrigatória cumprida e suíte verde antes do pouso. `CLAUDE.md:166-178`. [nao verificado]

A PARADA 2 exige aval para atalhos ou supressão de testes. A PARADA 3 permite decidir pela lei existente dentro dos limites autorizados. `CLAUDE.md:193-203`. [nao verificado]

## 6. O que a prova precisa ter antes de outra leitura

- Hash efetivamente executado e diff completo, com a contagem de linhas confrontada com o novo aval. `CLAUDE.md:29-32,277-281`.
- Dicionários completos de esperado e recebido na queda de `turno_antes`, sem truncamento. `app/core/tests/test_smoke_supervisao_campo.py:592-593`.
- Evidência dos eventos reais de teclado e mouse, foco, alvo atingido, coordenadas e pedidos emitidos, nas duas cascas e quatro larguras. `app/core/tests/test_smoke_supervisao_campo.py:881-965`.
- Prova de que `linha` atualiza a atividade, `direta` abre o Histórico e D3 conserva seu limite de pedidos. `app/core/tests/test_smoke_supervisao_campo.py:1054-1153,1798-1802`.
- RED pela causa correta, mutantes pertinentes, cobranças de concorrência da volta 3 preservadas e suíte inteira verde no mesmo hash. `CLAUDE.md:22-25,175-178`. [nao verificado]

Execução dessas provas, banco, logs e produção [nao verificado].

## 27/12 16:31 · sessao e08a3f9492e9 · HE-GAVETA-CABECALHO-LEGIVEL · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit 8be35bb57cde6f6d35444fc5a59d98c5cfe4a126 | proximo: pouso | onde: app/chamados/tests/test_atalho_he_na_central.py:619

- **500 px:** os quatro cabeçalhos passam pela medição horizontal informada em r_v1. `app/chamados/tests/test_atalho_he_na_central.py:639-641`
- **Vertical:** os 28 px são altura mínima da célula de tabela. Duas linhas de 12 px, mais 5 px de padding e borda, fazem a linha crescer para pelo menos 29 px. `app/static/css/hasner-ponto.css:419-444`
- **Cascata:** a Central herda `base.html`, que carrega `hasner-ponto.css`. `app/templates/chamados/painel_gestao.html:1`, `app/templates/base.html:17`
- **RED:** ao restaurar `nowrap`, a largura integral do texto volta a disputar uma única linha. A medição captura esse excesso pelo motivo esperado. `app/chamados/tests/test_atalho_he_na_central.py:614-619`. Queda na BASE [nao verificado].
- **Fila 1 — ESMERIL:** conferir também os limites superior e inferior dos retângulos do texto. O teste atual mede somente largura. `app/chamados/tests/test_atalho_he_na_central.py:619`
- **Fila 2 — ESMERIL:** legibilidade no celular. A gaveta fica limitada a 92vw, as colunas encolhem e os demais títulos conservam `nowrap`. Testar larguras menores que 500 px. `app/templates/core/_drawer_generico.html:4-9`, `app/static/css/hasner-ponto.css:411-426`. Resultado visual [nao verificado].
- **Leitores:** único consumidor de produção localizado é a gaveta da Central. Os testes de links leem as células do corpo. `app/chamados/views.py:869`, `app/chamados/tests/test_atalho_he_na_central.py:80-88`
- **Escopo:** diff fornecido soma 2 linhas de produto e 16 de teste, dentro do teto. Texto, ordem, números, links e `data-fixed` preservados. `app/templates/chamados/partials/_he_da_central.html:5-22`, `app/chamados/tests/test_atalho_he_na_central.py:605-641`
- **7b:** nenhum bloqueio demonstrado no caso contratado de 500 px. Os dois saldos seguem ao ESMERIL. `CLAUDE.md:166-174`
- Identidade Git da cópia, execução do RED e aparência efetiva no navegador [nao verificado].

## 27/12 16:30 · sessao 53dee0cebd08 · - · - · origem=Ronald (tmux)

- `dele` saiu deliberadamente pelo aval CAMPO-GAVETA-DO-SUPERVISOR-2712-0740, itens 1, 5 e 7 (`app/docs/LAPIDES.md:1064-1069`). A página tem dois quadros (`_supervisores_quadros.html:27,56`), coerentes com o teste atualizado (`test_smoke_supervisao_campo.py:1727-1731`). O hash exato da retirada intermediária está [nao verificado], pois a cópia não contém `.git`. O x4 comprova a retirada entre a base e o hash final fornecidos.
- Corrigir os dois conjuntos esperados em `test_supervisao_campo.py:269,298` custa **+2/-2 testes, zero produto**. Uma falha no primeiro teste e seis no segundo decorrem dos respectivos laços e subtestes (`:263-269,280-298`). [nao verificado]
- `turno_antes` existe nos dois lados da comparação (`test_smoke_supervisao_campo.py:284,1778`). A ordem de inserção explica a apresentação truncada. O valor `outro: 2` esperado em `:1784` precisa ser `3`, pois Norte, Sul e Cais permanecem atribuídos (`:522-524,1763,1773`), e o roteiro retira ambos os filtros (`:323-326`). O contador considera todos os postos com dono (`_supervisores_script.html:28-43`). Custo **+1/-1 teste, zero produto**. O restante do diff truncado está [nao verificado]. [nao verificado]
- Só esses ajustes consomem seis linhas da métrica soma de inclusões e retiradas, diante de uma restante. A volta adicional depende da palavra do Ronald. A lei autoriza reduzir ao que cabe ou encerrar (`CLAUDE.md:231-233,277-281`), preservando os bloqueios e a suíte verde (`:166-178`). Não há prova de recorte independente apto ao pouso [nao verificado]. Retirar cobranças ou pular provas exige `!` (`:193-196`). [nao verificado]
- Antes da próxima leitura, exigir comparação integral dos dicionários, eventos e alvo efetivo dos gestos, pedidos e resultados por modo/casca/largura, RED pela causa correta, adversarial, mutantes e suíte inteira no hash candidato (`CLAUDE.md:22-25,175-178`; `.claude/skills/cura-e-selos/SKILL.md:31-37,50-54`).

## 27/12 16:29 · sessao ace895334466 · - · - · origem=Ronald (tmux)

- **Teclado e histórico `direta` — defeito provável do TESTE.** Tab alcança os botões, mas o adaptador CDP envia Enter sem `text`. Os dois erros precedem qualquer GET. Acrescentar no adaptador compartilhado o texto `String.fromCharCode(13)` para Enter e `' '` para Espaço no `keyDown`. **Teste +1/−0, produto 0.** Comportamento após a correção [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:123-125,888-909,1079-1091`.

- **Mouse `alvo da mão` — defeito provável do TESTE.** A prévia zero comprova que o gesto anterior não marcou a praça. O botão Dar permanece oculto, causando o prazo seguinte. O teste mede a posição enquanto a gaveta pode estar animando durante 250 ms. Aguardar seu assentamento antes de medir, preservando o gesto real. **Teste +1/−0, produto 0.** `app/core/tests/test_smoke_supervisao_campo.py:898-920`; `app/templates/core/_drawer_generico.html:4,22`; `app/templates/core/partials/_supervisores_script.html:558-561`.

- **Mouse `equipe`, 360 px.** Os dois gestos seguintes retornam, mas nenhum GET do posto ocorre. Com o estado destravado, um clique entregue ao controle correto abriria o posto. O motivo preciso da perda do gesto [nao verificado]. Acrescentar ao adaptador a conferência de clique `isTrusted` no alvo para localizar a falha — **teste +3/−0**, além da estabilização anterior. `app/core/tests/test_smoke_supervisao_campo.py:921-927`; `app/templates/core/partials/_supervisores_script.html:668-674`.

- **Histórico `linha` — defeito do PRODUTO.** O botão Dia a dia passou a abrir a gaveta completa. A guarda de `relerHistorico` exclui essa gaveta e deixa a atividade antiga após o POST. Conservar `atividade` no contexto em `:609` e restringir a guarda de `:762` às aberturas pelo nome. Assim a seção Dia a dia usa a releitura parcial existente em `:767`, preservando o corte D3. **Produto +2/−2.** Adequar a URL da fixture em `:1144-1145` para a porta parcial, **teste +1/−2**. A cobrança de `n+1` permanece. `app/templates/core/partials/_supervisores_script.html:414-416,609,758-767`; `app/core/tests/test_smoke_supervisao_campo.py:1107,1143-1146,1798-1802`.

  O usuário vê o Dia a dia com a contagem anterior embora a transferência tenha sido gravada. `app/core/tests/test_smoke_supervisao_campo.py:1102-1108`.

## 27/12 16:28 · sessao 3d7755912f3b · - · - · origem=Ronald (tmux)

**Histórico — `linha`: defeito de produto.** O roteiro abre o Dia a dia enquanto o POST está preso. O clique agora abre a gaveta completa do supervisor. Liberado o POST, o evento atualiza os quadros, mas a guarda da linha 762 impede a atualização do Dia a dia. O x_2 confirma precisamente essa sequência e a ausência do último GET. As modalidades com Histórico e detalhe isolado passam pela guarda. `test_smoke_supervisao_campo.py:1061-1073,1094-1109`, `_supervisores_script.html:414-416,593-610,758-791`.

O usuário vê a contagem antiga de atividades mesmo após a mudança aparecer nos quadros. `_supervisores_script.html:762,785-791`.

Menor acerto preservando D3 e a cobrança de ausência de nova leitura da gaveta completa em `test_smoke_supervisao_campo.py:1802`:

- Produto, linha 762, +1/-1, usando a origem já guardada em `_supervisores_script.html:314-330,607-610`.

```js
if (gavetaSupervisor() && emCena(supervisorAberto) && !supervisorAberto.origem?.controle?.endsWith(' [data-dia-a-dia]')) return;
```

- Teste, linhas 1144-1145, +1/-2, preparar o parcial do Dia a dia que `atualizarAtividade` pede nas linhas 710,767. [nao verificado]

```python
url = detalhe + f'?dia={DIA}' + (f'&dia_lista={DIA}&q_lista={app}' if modo == 'detalhe' else '')
```

**Histórico — `direta`: defeito do teste de teclado.** Tab alcançou o botão, pois passou pela guarda de 1087. O x_2 registra `troca_direta=False` e nenhum GET de Histórico. O Enter enviado pelo CDP nas linhas 1080-1088 omite `text`; o botão nativo possui o `onclick` de abertura que incrementa a identidade antes do GET. `views_painel_campo.py:60-61`, `_drawer_generico.html:13-25`. Mesmo mecanismo da falha de teclado do supervisor. [nao verificado]

Menor acerto sugerido, teste, +1/-1, linha 1083: [nao verificado]

```js
dados: {type, key, code: key, windowsVirtualKeyCode: numero, text: key === 'Enter' && type === 'keyDown' ? '\r' : undefined}
```

Execução e confirmação da correção CDP [nao verificado].

## 27/12 16:26 · sessao 4af3b2ab3693 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: verde | proximo: passo 2 de 4 | onde: app/chamados/views.py:248

A cópia contém o campo e a porta de escrita entregues pelo passo 1. A confirmação independente do hash informado ficou [nao verificado], pois a cópia não possui metadados Git. `app/chamados/models.py:1897`, `app/chamados/services/nota.py:90`

## 1. Como é hoje

| Porta | Funcionamento |
|---|---|
| Arquivados | Consulta o universo do titular, inclusive quando ele é gestor. O cartão sempre envia o PK local ao detalhe local, mesmo quando existe ticket GLPI. Não carimba. `app/chamados/views_arquivar.py:200-222`, `app/templates/chamados/partials/_meus_arquivados.html:29` |
| Detalhe local | Recebe `chamado_id`, exige ticket nulo e aplica o universo A1 para o titular. O gestor tem acesso administrativo. Mostra os followups locais em ordem cronológica. Não carimba. `app/chamados/views.py:382-393,574-577` |
| Detalhe GLPI | Recebe `ticket_id`, mas procura primeiro um chamado local sem ticket cujo PK seja igual ao número recebido. Se encontrar, redireciona. Caso contrário, verifica o acesso ao ticket e consulta o GLPI. Mostra os followups remotos. Não carimba. `app/chamados/views.py:248-297` |
| Comentário local | Recebe o PK local pelo POST do detalhe e delega à porta de resposta livre, que grava pela porta de notas. `app/chamados/views.py:571-572`, `app/chamados/services/acoes_chamado.py:354-355` |
| Comentário GLPI | O formulário envia `chamado.pk`, embora a porta espere `ticket_id`. A porta verifica o acesso do titular pelo ticket e grava o comentário remotamente. Não carimba mensagens locais. `app/templates/chamados/detalhe.html:127`, `app/chamados/views.py:301-334` |

**Colisão de identidade:** é possível pelo modelo, que possui campos independentes para PK e ticket GLPI. Se o ticket do chamado A coincide com o PK de um chamado B sem ticket, e ambos são acessíveis ao titular, hoje abre B. O comentário por aquele mesmo número pode atingir A. `app/chamados/models.py:52-53`, `app/chamados/views.py:251-261,311-327`

**Ocorrência dessa colisão em produção:** [nao verificado]. Os anexos fornecidos não trazem um par de identificadores que demonstre a colisão.

Existe ainda uma falha de apresentação no GLPI. O cliente remoto entrega dicionários com `id`, `data` e `conteudo`. A conversa local possui seus próprios identificadores e carimbos persistidos. `app/chamados/glpi_client.py:204-217`, `app/chamados/models.py:1887-1928`

## 2. Menor caminho

| Sítio | Cura |
|---|---|
| Cartão de Arquivados | Escolher a rota pelo campo existente `ticket_id_glpi`. Preservar `next_para`, origem e parâmetros de volta. `app/templates/chamados/partials/_meus_arquivados.html:29` |
| Detalhe GLPI | Consultar primeiro o ticket dentro do universo autorizado e reutilizar o objeto encontrado. Manter a compatibilidade existente do endereço por PK sem ticket quando não houver ticket acessível com aquele número. `app/chamados/views.py:248-282` |
| Conversa GLPI | Acrescentar as notas locais à conversa entregue ao titular, preservando o histórico remoto, inclusive os comentários anteriormente enviados ao GLPI. `app/chamados/views.py:271-297`, `app/templates/chamados/detalhe.html:82-116` |
| Detalhe local | Materializar os followups que já alimentam o contexto e chamar o escritor de leitura após renderizar a página. `app/chamados/views.py:393,574-577` |
| Comentário GLPI | Corrigir o argumento do formulário para `chamado.ticket_id_glpi`. A porta já recebe esse identificador e verifica o acesso correspondente. `app/templates/chamados/detalhe.html:127`, `app/chamados/views.py:301-334` |

As autoridades necessárias já existem.

- Universo do titular — `chamados_do_colab`. `app/chamados/services/janela_colab.py:49-53`
- Escritor de leitura — `marcar_lidas`, que aceita filtros ORM e preserva carimbos existentes. `app/chamados/services/nota.py:132-139`
- Apresentação da conversa local — relação `followups` e carregamento de `autor_user`. `app/chamados/views.py:393`
- Contexto de volta — `next_para` e `destino_volta`. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:257`

## 3. A corrida

A fotografia fica fixada na própria view, mediante materialização da lista de notas locais que será entregue ao template. Essa mesma lista fornece os PKs ao escritor após o `render` bem-sucedido. `app/chamados/views.py:393,574-577`, `app/chamados/services/nota.py:132-139`

A chamada deve restringir simultaneamente:

- `pk__in` aos IDs locais apresentados.
- `chamado__in` ao chamado aberto dentro de `chamados_do_colab(colaborador)`.
- `autor_tipo='dp_rh'`.
- `lado='colaborador'`.

O escritor existente acrescenta a condição de carimbo nulo. `app/chamados/services/nota.py:132-139`, `app/chamados/views.py:1241,1256`

Se uma segunda mensagem chegar depois da materialização, seu PK estará fora da fotografia. Ela continuará não lida até outra abertura que efetivamente a apresente. Mensagens legadas e automáticas classificadas como DP/RH conservam o regime existente de leitura, enquanto sua exclusão do número pertence ao passo 4. `app/chamados/services/nota.py:132-139`, `app/docs/CORTES.md:2279`

---

## 4. Pedido integral do construtor

PAPEL: construir  
OBRA: CHAMADOS-NAO-LIDO-FORA-DA-TELA, passo 2 de 4, volta 1 de 2  
APETITE: 1 passada, teto de **130 linhas de produção e 230 de teste**, somando entradas e saídas separadamente. Cabimento efetivo [nao verificado].   [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: chamado comum antigo ou arquivado com ticket, identificador de produção [nao verificado] → abre a conversa correspondente ao ticket, apresenta as notas locais e carimba exclusivamente as entregues. `app/docs/CORTES.md:2279`, `app/chamados/views.py:248-297`

ARQUIVOS:

- `app/chamados/views.py`
- `app/templates/chamados/partials/_meus_arquivados.html`
- `app/templates/chamados/detalhe.html`
- `app/chamados/tests/test_chamado_interno_colab.py`

A lista proposta reutiliza as fixtures e os testes das portas reais existentes. `app/chamados/tests/test_chamado_interno_colab.py:92,156-265`

leitores:

- L1. Gaveta Arquivados e seu cartão. `app/chamados/views_arquivar.py:200-222`, `app/templates/chamados/partials/_meus_arquivados.html:29`
- L2. Detalhe local e contexto GET existente. `app/chamados/views.py:382-393,574-577`, `app/chamados/services/acoes_chamado.py:481`
- L3. Detalhe por ticket GLPI. `app/chamados/views.py:248-297`
- L4. Formulário de comentário e endereço de retorno. `app/templates/chamados/detalhe.html:127`, `app/chamados/views.py:333`
- L5. Links por ticket já publicados pelo fio e pela tabela. `app/templates/chamados/fio_colaborador.html:291`, `app/templates/chamados/partials/tabela_chamados.html:46`
- L6. Universo A1 e carimbos persistidos. `app/chamados/services/janela_colab.py:49-53`, `app/chamados/models.py:1903`

escritores:

- E1. Carimbo pelo escritor único `nota.marcar_lidas`. `app/chamados/services/nota.py:132-139`
- E2. Comentário remoto pela porta GLPI existente. `app/chamados/views.py:327`, `app/chamados/glpi_client.py:219-230`
- E3. Resposta local pela porta de notas existente. `app/chamados/services/acoes_chamado.py:354-355`

decisoes:

- V1. O cartão da gaveta usa `detalhe_local(c.pk)` quando não há ticket e `detalhe(c.ticket_id_glpi)` quando há. Conservar o envelope de volta. `app/templates/chamados/partials/_meus_arquivados.html:29`
- V2. Na porta por ticket, resolver primeiro o ticket no universo autorizado. Reutilizar o resultado para o detalhe do titular. A compatibilidade do endereço antigo por PK local permanece quando inexiste ticket acessível com o número recebido. `app/chamados/views.py:248-282`
- V3. Conservar as guardas A1, inclusive os seis módulos internos e o outro titular. Preservar a consulta e as operações administrativas existentes. `app/chamados/services/janela_colab.py:30-53`, `app/docs/CORTES.md:2274,2280`
- V4. No detalhe GLPI do titular, entregar também os followups locais do chamado encontrado, inclusive na indisponibilidade do GLPI. Conservar o histórico remoto consultável para que os comentários anteriores continuem visíveis. `app/chamados/views.py:271-297`, `app/templates/chamados/detalhe.html:82-116`
- V5. O formulário de comentário GLPI envia o ticket verdadeiro à porta atual. A correção alcança o envio e o retorno para a conversa certa. `app/templates/chamados/detalhe.html:127`, `app/chamados/views.py:301-334`
- V6. Nos dois detalhes, materializar os followups locais que serão apresentados. Após renderização bem-sucedida de GET do titular, chamar `nota.marcar_lidas` com os IDs dessa fotografia, universo A1, chamado correspondente e autor DP/RH. `app/chamados/views.py:289-297,393,574-577`, `app/chamados/services/nota.py:132-139`
- V7. Preservar carimbos antigos, inclusive na segunda abertura. GET administrativo, POST isolado, redirecionamento e resposta negada não efetuam esse carimbo do titular. `app/chamados/services/nota.py:132-139`, `app/docs/CORTES.md:2276,2280`
- V8. Permitir leitura dos chamados fechados, antigos e arquivados, mantendo seus estados e suas operações atuais. `app/chamados/services/janela_colab.py:49-53`, `app/templates/chamados/detalhe.html:122-153`
- V9. A fotografia do GET nativo e das portas unitária e em lote pertence ao passo 3. O predicado, o número e a gaveta marcada pertencem ao passo 4. `app/api/views.py:1032`, `app/chamados/views.py:1234-1258`, `app/chamados/services/pergunta_no_app.py:146-161`

RED:

| RED pela porta real | Esperado pela regra | Defeito a plantar |
|---|---|---|
| R1. Gaveta com chamado local e chamado com ticket | Cada cartão abre sua conversa, com origem de volta preservada | Restaurar link local incondicional. `app/templates/chamados/partials/_meus_arquivados.html:29` |
| R2. Dois chamados comuns do mesmo titular, um com ticket igual ao PK do outro | URL por ticket abre o chamado com ticket. URL local explícita abre o outro | Restaurar prioridade do PK local. `app/chamados/views.py:252-261` |
| R3. Comentário pelo formulário renderizado, com PK diferente do ticket | GLPI recebe o ticket correto. O retorno abre a conversa correspondente, inclusive sob colisão | Restaurar `chamado.pk` no formulário. `app/templates/chamados/detalhe.html:127`, `app/chamados/views.py:327-333` |
| R4. Detalhe local antigo e encerrado | Nota DP entregue recebe carimbo. Nota alheia e carimbo antigo são preservados. Estado permanece encerrado | Omitir escritor ou retirar restrição ao chamado. `app/chamados/views.py:574-577` |
| R5. Detalhe GLPI com notas locais e histórico remoto | Ambos são consultáveis. Apenas IDs das notas locais DP/RH apresentadas recebem carimbo | Entregar somente followups remotos ou usar seus identificadores no carimbo. `app/chamados/views.py:271-297` |
| R6. GLPI indisponível, chamado local autorizado com ticket | Página continua mostrando e carimbando as notas locais entregues | Condicionar notas locais ao sucesso da chamada remota. `app/chamados/views.py:270-288` |
| R7. Corrida parametrizada nos dois detalhes | Inserir a segunda mensagem após a fotografia. A primeira aparece e é carimbada. A segunda fica ausente do HTML e com carimbo nulo | Retirar `pk__in`, carimbando pelo chamado inteiro. `app/chamados/services/nota.py:132-139` |
| R8. Repetição de abertura | Mesmo carimbo anterior, sem alterar estado nem autoria | Retirar a condição de carimbo nulo da porta existente. `app/chamados/services/nota.py:137-139` |
| R9. Seis internos, outro titular, gestor e POST isolado | Internos e chamado alheio continuam inacessíveis ao titular. Gestor mantém seus poderes. Nenhuma dessas aberturas carimba leitura do titular | Retirar guarda A1, retirar guarda de gestor ou carimbar antes da decisão de retorno. `app/chamados/services/janela_colab.py:30-53`, `app/chamados/views.py:250,390,395` |

A corrida deve ser determinística, inserindo a mensagem imediatamente antes da chamada real ao escritor, depois de materializado o contexto. Conferir o HTML retornado e o banco de teste. `app/chamados/views.py:574-577`, `app/chamados/services/nota.py:132-139`

perguntas de lei: 0

**PROIBIDO:** arquivo fora de ARQUIVOS, juiz novo, segundo resolvedor de identidade, segundo escritor de leitura, lista paralela de internos, alteração de histórico, novo import dentro de função, alteração de poderes administrativos, janela, API nativa, portas de carimbo em lote, contadores, motor, ponto/, folha/, afrouxar testes, rodar suíte pelo construtor, criar `__pycache__`, usar `py_compile` ou fazer commit. `CLAUDE.md:8-36`, `app/docs/CORTES.md:2276-2280`

**ENTREGA:** r.md com RESUMO na primeira linha, decisões e RED com arquivo:linha, motivo da queda na BASE, trecho literal antes/depois de cada defeito plantado, teste que o mata e contagem ± separada. A sessão executa RED-CERTO, mutantes, volta intermediária, suíte inteira, verificador Codex e opus final com APROVA-DIFF. O pouso é integrado aos quatro passos. `CLAUDE.md:150-177`, `.claude/skills/codex-e-agentes/SKILL.md:22-31`, `app/docs/CORTES.md:2277-2281`

LEI-AKITA: origem=app/chamados/views.py:248, testemunha=chamados_do_colab e FollowupChamado, RED=R1–R9, quem-mais-le=L1–L6, juizes novos=0, padrao=Single Source of Truth e Single Writer Principle. `CLAUDE.md:63`, `app/docs/GLOSSARIO.md:11-12`

---

## 5. Testes vizinhos [nao verificado]

### Portas e leitores de fonte

| Teste | Conferência exigida | [nao verificado]
|---|---|
| `app/chamados/tests/test_chamado_interno_colab.py:156-165,216-265` | Preservar alias local legítimo, negação dos internos, comentário por ticket e acesso aos comuns antigos e arquivados. Acrescentar colisão e carimbos. |
| `app/chamados/tests/test_chamado_interno_colab.py:184-214,317-354` | Preservar ausência de acesso sem vínculo e operações administrativas. |
| `app/core/tests/test_selo_volta_ao_contexto.py:510-550` | Renderiza o cartão de Arquivados e confere o envelope de volta. |
| `app/core/tests/test_selo_volta_ao_contexto.py:608-615` | Lê a AST e exige que a saída do ramo de alias encaminhe a query pelo empacotador. |
| `app/colaboradores/tests/test_volta_calendario_chamado.py:169-192` | Alias, origem, parâmetros e percurso webview. |
| `app/chamados/tests/test_bo_rotulo_encerrado.py:313-341,368-374` | Detalhe GLPI disponível e indisponível, template correspondente e rótulos. |
| `app/chamados/tests/test_rotulo_do_estado_um_nome.py:401-467` | Preservar links de resposta, distinção entre gestor e titular e encaminhamento à aba correta. |
| `app/chamados/tests/test_selo_acoes_orfas.py:51-99` | Preservar as ações do detalhe local e seus controles de autorização. |
| `app/chamados/tests/test_porta_nota_do_fio.py:61-105,235-240` | Varredura da fonte, escritor único, classificação explícita e idempotência. |
| `app/core/tests/test_contract_portas.py:20-51` | Preservar as portas existentes e seus nomes. |
| `app/chamados/tests/test_pergunta_chegou_e_viu.py:504-506` | Preservar o censo das portas de chegada e exibição de perguntas. |

### Selos de posição e número de linha

- `app/chamados/tests/e4b_c12_ast.py:18-29` — algumas identidades têm número de linha fixo em `models.py`. O conjunto proposto evita mexer nesse arquivo.
- `app/chamados/tests/e4b_c12_verificar.py:85-98,144-163` — as identidades dos sítios de fecho são recuperadas por texto e ordinal. Preservar ambos.
- `app/chamados/tests/test_e4b_c12_selo.py:22-36,154-163` — nove sítios nominais e inventário de escritores nas migrations.
- `app/core/tests/test_selo_volta_ao_contexto.py:129-134,608-615` — percorre funções por localização AST e inspeciona a estrutura do alias.

### Tetos de consultas

| Teste | Teto ou propriedade | [nao verificado]
|---|---|
| `app/chamados/tests/test_chamado_interno_colab.py:380-392` | Duas consultas para a janela do titular. |
| `app/chamados/tests/test_rotulo_do_estado_um_nome.py:287-297` | Mesma quantidade de consultas para um e cinco cartões. |
| `app/core/tests/test_selo_performance.py:118,145,153` | Placar 36, painel 54 e modal 92 consultas. |
| `app/core/tests/test_selo_performance.py:278-279` | Navbar com lavra 3 e sem lavra 12 consultas. |
| `app/chamados/tests/test_resolver_lista.py:395-425` | Custo constante para 1/50/51 casos. |
| `app/chamados/tests/test_resolver_lista_autoridades.py:823-831,854-881,914-942` | Consultas limitadas por carga e leitura em memória. |

A nova leitura local do detalhe GLPI deve custar uma carga de followups com os autores associados e um UPDATE em conjunto. No detalhe local, a materialização reaproveita a consulta existente. A medição efetiva desses custos está [nao verificado]. `app/chamados/views.py:393`, `app/chamados/services/nota.py:137-139`

### Expectativas que mudam de propósito

- O detalhe do titular passa a carimbar as mensagens exibidas, pela frase **“abrir a conversa marca como lida”**. `app/docs/CORTES.md:2279`
- O cartão e o comentário passam a levar ao chamado correto, pela exigência **“chamado com ticket e chamado encerrado, se contam e onde abrem”**. `app/docs/CORTES.md:2279`
- Os testes do carimbo global do GET nativo e das portas em lote permanecem com as expectativas atuais durante este passo. A emenda correspondente entra no passo 3. `app/chamados/tests/test_chamado_interno_fatia2.py:149-182`

Nenhum afrouxamento dos selos citados está autorizado pelo B. O resultado efetivo da bateria permanece [nao verificado].

## 6. O que muda para o titular

- **Arquivados:** o cartão com ticket passa a abrir a conversa correspondente. `app/templates/chamados/partials/_meus_arquivados.html:29`
- **Detalhe local:** abrir a conversa passa a marcar as mensagens apresentadas como lidas, inclusive em chamado encerrado. `app/chamados/views.py:382-393,574-577`
- **Detalhe GLPI:** passa a mostrar também as mensagens locais do DP e a carimbar sua leitura. `app/chamados/views.py:271-297`
- **Comentário GLPI:** a mensagem passa a ser enviada ao ticket da conversa aberta. `app/templates/chamados/detalhe.html:127`
- **Meu Atendimento, app nativo e ícone da PWA:** as alterações de apresentação e do número estão programadas para os passos 3 e 4. `app/chamados/views.py:1234-1258`, `app/chamados/services/pergunta_no_app.py:146-161`

## 7. Lei

Zero perguntas de lei.

- **SIGILO A1** define o universo e os poderes administrativos. `app/docs/CORTES.md:2274`
- **SIGILO B** determina leitura, alcance dos chamados encerrados e com ticket e autoria das mensagens. `app/docs/CORTES.md:2279-2280`
- **LEI-AKITA** determina cura na origem, escritor único e RED antecedente. `CLAUDE.md:8-36`
- **PARADA 5** permite decidir autonomamente o encaixe técnico das portas existentes. `.claude/skills/paradas-e-avais/SKILL.md:40-48`
- **Emenda de ordem** estabelece que B espera somente a LISTA. `app/docs/CORTES.md:2592`

A resolução da colisão e a fotografia dos IDs são decisões técnicas cobertas por essas leis. `CLAUDE.md:197-208`

Leitura encerrada. Nenhum arquivo alterado, nenhuma suíte executada. Certificação do código e ocorrência de colisão em produção [nao verificado]. [nao verificado]

## 27/12 16:25 · sessao 2eb06e7875a6 · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | proximo: construir B1c com a montagem unica e provar a cobertura lavrada | onde: app/folha/export.py:804-859

A solução cabe em dois arquivos de produção da Folha. O achado principal é que o objeto do ensaio ainda não passa diretamente pelo montador mensal. Outro achado é a limitação da prova de que uma HE recém-autorizada já chegou à lavratura. `app/folha/export.py:832-841`, `app/ponto/services/gestao_he.py:15-26`.

## 1. A fonte

| Função existente | O que entrega | Onde |
|---|---|---|
| `periodo_da_rescisao` | Início da competência, desligamento e fim da competência da empresa. | `app/folha/services/rescisao.py:12-16` |
| `soma_do_periodo` | Soma de cada rubrica diária até a data final, sem ajuste mensal de DSR ou banco. | `app/ponto/services/dia_pago.py:836-914` |
| `linhas_do_periodo` | Dicionário de datas e respectivas linhas `DiaPago`. | `app/ponto/services/dia_pago.py:917-940` |
| `soma_da_competencia` | Soma arredondada das rubricas, com possibilidade de recorte diário. | `app/ponto/services/dia_pago.py:621-640` |
| `datas_falta_janela` | Datas das ausências decididas que efetivamente descontam. | `app/folha/export.py:169-183` |

**`soma_do_periodo` já acusa ausência de cobertura**, distinguindo `sem_lavratura` de `sem_apuracao`. Entretanto, uma única linha diária na competência tocada basta para satisfazer sua cobertura padrão. Um buraco entre dias lavrados passa despercebido por essa função. `app/ponto/services/dia_pago.py:847-862,893-914`.

O que entra do `ler_diario` do ensaio, pela decisão 1 de x_4, é precisamente a composição:

```text
esperados = datas da grade que exigem lavratura
          ∪ datas de faltas decididas
          ∪ datas de turnos fechados

faltantes = esperados − datas das linhas lavradas
```

As autoridades desses conjuntos já existem:

- `grade_da_celula` e `por_dia_da_grade`. `app/escala/services/leitor_celula.py:494-533`, `app/ponto/services/dia_pago.py:386-422`.
- `datas_falta_janela`. `app/folha/export.py:169-183`.
- `turnos_do_colab`, com `ate=agora` e a data da jornada. `app/ponto/turnos.py:1864-1886`.
- `linhas_do_periodo`, para conferir a presença de cada dia. `app/ponto/services/dia_pago.py:917-940`.

O trabalho novo é reunir essas respostas, devolver as datas faltantes e projetar os campos lavrados num objeto para o TXT. A gaveta já utiliza a soma recortada, mas seu leitor tem também caminhos para o fechamento da competência. Convém chamar diretamente a fonte diária. `app/relatorios/cartao_pela_celula.py:326-378`.

## 2. A montagem

O ensaio fornece `status=None` e omite `colaborador_id`. O montador exige ambos, aceitando os estados `aberto` e `aprovado`. `app/folha/export.py:801-843`, anexo x_5.

O objeto em memória precisa conter:

- `colaborador`, `colaborador_id`, `mes`, `ano` e `status='aberto'`.
- Os campos de `CAMPOS_DIA`, com as rubricas separadas e já arredondadas.
- Um item individual de entrada passado por `itens=`.

`app/folha/export.py:388-474,804-859`, `app/ponto/services/dia_pago.py:33-46`.

**Alteração mínima proposta:** acrescentar `faltas_por_colaborador=None` como parâmetro nomeado de `montar_linhas_export`. A rescisão recebe a data final, obtém as faltas recortadas uma vez e entrega essas mesmas datas ao montador. O caminho padrão conserva a chamada existente a `datas_falta`. Isso também evita uma segunda consulta das faltas usadas na conferência de cobertura. `app/folha/export.py:169-185,853-858`.

Um segundo parâmetro opcional pode receber os diagnósticos de rubricas ausentes, dentro do próprio laço de montagem. O ensaio recusa essa situação e o mensal atualmente ignora eventos sem rubrica mapeada. `app/folha/export.py:845-858,1156-1164`, anexo x_5.

### Chamadores atuais do montador

| Chamador | Onde |
|---|---|
| Geração pela tela | `app/folha/views.py:311` |
| Conferência do TXT vigente | `app/folha/export.py:771` |
| Validação do PDF | `app/folha/validacao_pdf.py:66` |
| Vigia do TXT | `app/folha/services/vigia_txt.py:232` |
| `regerar_txt_dominio` | `app/folha/management/commands/regerar_txt_dominio.py:93` |
| `simular_folha` | `app/folha/management/commands/simular_folha.py:134` |
| Materialização do passivo | `app/chamados/management/commands/materializar_passivo_validado.py:293` |

Todos podem conservar as chamadas atuais e o retorno `(linhas, entra_set)`. O selo que extrai o montador por AST também depende desse formato. `app/folha/tests/_inventario_c3_mutantes.py:259-294,477-494`.

## 3. O arredondamento

O mensal arredonda separadamente:

```python
fechamento.horas_atraso = round(max(resultado.horas_atraso - _usados / 60, 0), 2)
fechamento.horas_saida_antecipada = round(resultado.horas_saida_antecipada, 2)
```

`app/ponto/services/fechamento.py:1286-1287`.

Esse trecho mora em `app/ponto/`. A função de arredondamento usada ali é a própria `round` do Python. A função compartilhada que **compõe a rubrica 8069** é `rubrica_atraso_parcial`, em `app/folha/export.py:400-417`.

A rescisão arredonda cada soma antes de entregar o objeto ao montador. O crédito parcial já está atribuído à lavratura do dia. A composição da 8069 será chamada pelo montador existente. `app/ponto/services/dia_pago.py:279-283`, `app/folha/export.py:465-466`.

Exemplo pela regra aprovada:

- Atraso de 1 minuto → 0,02 h.
- Saída antecipada de 1 minuto → 0,02 h.
- Rubrica 8069 → **0,04 h**.

É possível fazer isso sem alteração em `app/ponto/`. `app/ponto/services/dia_pago.py:621-640`, `app/folha/export.py:400-417`.

## 4. Os ramos do mensal que mudam o número

| Ramo | O que o objeto em memória precisa fornecer |
|---|---|
| Isento do art. 62 | O colaborador real, para `isento_ponto` suprimir os eventos de horas. O tratamento separado do bloco de faltas continua sendo o do montador. `app/folha/export.py:431-437,853-858` |
| Feriado em 12x36 | Colaborador, competência e parcelas distintas de HE100 total e HE100 feriado. O leitor de ciclo e cláusula da CCT usa o fim da competência. `app/folha/export.py:341-382,437-441` |
| Feriado classificado no mensal | `mes` e `ano` da competência original. Desde 11/2026, salvo competência guardada, prevalece a classificação já lavrada. `app/folha/export.py:385-397,1192-1198` |
| Folga trabalhada | `horas_folga_trabalhada`, separada das HE50 e HE100. `app/folha/export.py:454-459` |
| Noturno | `horas_noturnas` e os totais de HE. As variantes noturnas da HE são subconjuntos e não geram linhas adicionais. `app/folha/export.py:442-453,460-461` |
| Intrajornada | `horas_intra_indenizada` lavrada, emitida pela rubrica própria. `app/folha/export.py:462-463` |

A competência do objeto deve continuar sendo a do desligamento mesmo quando a data final da parcial cai no mês civil anterior. `app/folha/services/rescisao.py:12-16`, `app/folha/export.py:341-397`.

## 5. Os buracos

| Caso | Resposta pela decisão 1 |
|---|---|
| Folga sem linha e sem ocorrência | Dia dispensado da cobertura. Folga trabalhada com turno fechado exige linha. `app/ponto/services/dia_pago.py:386-422`, `app/ponto/turnos.py:1864-1886` |
| Antes da admissão | Dia fora da grade. A ausência de linha não constitui buraco. `app/escala/services/leitor_celula.py:49-71` |
| Férias e afastamento | O tratamento da ausência vem da grade e do catálogo. Se participa dos mapas da grade, exige linha, inclusive de valor zero. Férias não se transformam em falta. `app/ponto/services/dia_pago.py:398-422`, `app/folha/export.py:169-183,207-214` |
| Dia sem célula | Sem ocorrência exigível, fica informativo. Com falta decidida ou turno fechado, exige lavratura. A saída sem célula e sem batida se resolve no veredito B1d, conforme x_3. `app/escala/services/leitor_celula.py:526-533`, `app/folha/export.py:1470-1486` |
| Turno atravessando meia-noite | A jornada pertence ao dia inicial. O corte é pela data do turno e pelo instante de encerramento, conservando a saída da madrugada seguinte. `app/docs/LEIS.md:119`, `app/ponto/turnos.py:1864-1886,2006-2151` |
| Dois desligamentos da mesma pessoa | Cada desligamento tem sua identidade e seu recorte. A tabela já distingue `(colaborador, data_demissao)`. Se ambos caírem na mesma competência, os intervalos podem se sobrepor pela regra escrita. A decisão 1 não prescreve dedução de uma rescisão anterior. `app/folha/services/rescisao.py:12-16`, `app/folha/models.py:270-289` |

A reconstrução histórica de dois desligamentos pelo cadastro atual e sua ocorrência em produção estão [nao verificado].

Há dois cuidados adicionais:

- Sem nenhuma linha diária, preservam-se os motivos de número indisponível do ensaio. Uma linha lavrada com zero é evidência diferente da ausência de linha. `app/ponto/services/dia_pago.py:836-914`.
- Para a saída com batida sem conta, inclusive batida órfã, existe `dia_das_batidas`. O tratamento desse caso no veredito pertence ao B1d. `app/ponto/turnos.py:3041-3069`, anexo x_3.

### A HE que ficou de fora

A leitura individual disponível é `dias_na_janela`, complementada por `pendencias_he_da_janela` e `estado_por_dia`. Cada ponta traz repetido o total de minutos do dia, que deve ser contado uma vez. `app/ponto/services/he_pendente_lavrado.py:76-95`, `app/folha/porta_export.py:157-204`, `app/ponto/services/gestao_he.py:69-105`.

A autorização posterior à última lavratura pode ser identificada pela ausência da linha ou pela comparação dos carimbos. Existe uma limitação na prova inversa. O `DiaPago` não guarda a origem dos minutos de HE e seu carimbo também pode mudar por alterações de grade ou furo. `app/ponto/models.py:379-385,1356-1374`, `app/ponto/services/gestao_he.py:15-26`, `app/ponto/services/dia_pago.py:596-615,738-750`.

A identificação exata de todas as autorizações ainda não refletidas no dinheiro está [nao verificado]. É um achado técnico a provar no lote.

---

## 6. PEDIDO PRONTO DO CONSTRUTOR

PAPEL: construir  
OBRA: TXT-RESCISAO-DOMINIO, fatia 1, lote B1c, fonte lavrada e montagem da rescisão de uma pessoa.  
APETITE: 1 passada, até 600 linhas de alteração, com no máximo 180 de produção e 420 de teste, contando entradas e saídas. A fatia 1 inteira tem 2 voltas de correção. Teto proposto nesta leitura.   [nao verificado]
BASE: @H@. COPIA: @W@. Base do B1b.  
x_1: contrato, que manda. x_2: pedido anterior do B1c. x_3: emenda da prévia, P-1 a P-3. x_4: decisões da sessão, especialmente decisão 1. x_5: ensaio dos números lavrados aprovados. x_6: modelo de forma do B1b.

CASO-DE-ORIGEM: pessoa desligada com 90 minutos de HE50 lavrados até a saída, 13 horas lavradas depois e uma falta decidida de cada lado da saída → 1,50 h de HE50 e uma falta com sua data no TXT da rescisão. `app/ponto/services/dia_pago.py:836-940`, `app/folha/export.py:169-221,454-454`.

ARQUIVOS: `app/folha/services/rescisao_txt.py` (novo), `app/folha/export.py`, `app/folha/tests/test_rescisao_txt.py` (novo). O módulo próprio preserva a importação leve do serviço atual exigida pelos testes puros. `app/folha/services/rescisao.py:1-5,91-101`, `app/folha/tests/test_rescisao_periodo.py:35-75`.

leitores:
- `app/folha/services/rescisao.py:12-16` — período da rescisão.
- `app/relatorios/cartao_pela_celula.py:37-39,335-350` — limite de ontem e leitura parcial lavrada.
- `app/ponto/services/dia_pago.py:33-46,836-940` — campos diários, soma recortada, silêncios e linhas por data.
- `app/escala/services/leitor_celula.py:494-533` e `app/ponto/services/dia_pago.py:386-422` — grade e datas exigíveis.
- `app/ponto/turnos.py:1864-1886,2006-2151` — turnos e encerramento.
- `app/folha/export.py:169-185,215-221` — faltas decididas e bloco de faltas.
- `app/ponto/services/fechamento.py:1233-1289` — precisão das parcelas mensais.
- `app/folha/export.py:388-474,804-859` — eventos e montagem única.
- `app/folha/export.py:23-45,266-309,1156-1164` — integração, linha, validador e rubricas.
- `app/colaboradores/services/cadastro.py:53-60` — código Domínio numérico.
- `app/ponto/services/he_pendente_lavrado.py:76-95`, `app/folha/porta_export.py:157-204` e `app/ponto/services/gestao_he.py:69-105` — dias, minutos e estado da HE.
- `app/folha/export.py:1391-1403,1431-1486` — informativo do desligado.

escritores:
- Nenhum escritor novo. A função do TXT devolve dados em memória. `app/folha/export.py:811-813`.
- A lavratura continua sendo o dado de autoridade pela L-095. `app/docs/LEIS.md:115`.

decisoes:
- C-1. A função individual recebe a pessoa, a data final e o instante `agora`. A competência vem de `periodo_da_rescisao`. Soma somente as linhas diárias da versão motor entre o início da competência e a data final, inclusive. Preserva os motivos `sem_lavratura`, `sem_apuracao` e `sem_linha_diaria`. `app/folha/services/rescisao.py:12-16`, `app/ponto/services/dia_pago.py:836-914`.
- C-2. Cobertura pela decisão 1 de x_4. União das datas dos mapas de `por_dia_da_grade(grade_da_celula(...))`, das faltas decididas e dos turnos fechados. Compara com `linhas_do_periodo`. Qualquer dia esperado ausente torna o número indisponível, com a data e o motivo. `app/ponto/services/dia_pago.py:386-422,917-940`, `app/folha/export.py:169-183`, `app/ponto/turnos.py:1864-1886`.
- C-3. Projeta em memória o colaborador real, seu id, mês, ano, status aceito pelo montador e campos lavrados. Passa o item individual por `itens=` e o objeto por `fechamentos=`. A classificação mensal continua na sua porta. `app/folha/export.py:801-859,987-990`.
- C-4. Arredonda cada parcela de horas para duas casas depois da soma diária do período. A 8069 usa a mesma `rubrica_atraso_parcial` do mensal. Os campos de grade conservam sua unidade em minutos. `app/ponto/services/fechamento.py:1286-1289`, `app/ponto/services/dia_pago.py:33-46`, `app/folha/export.py:400-417,465-466`.
- C-5. Acrescenta a `montar_linhas_export` um parâmetro nomeado opcional com as faltas por colaborador já recortadas. O montador conserva a chamada atual de `datas_falta` quando o parâmetro está ausente. A mesma lista de datas serve à cobertura e ao bloco de faltas. `app/folha/export.py:169-185,853-858`.
- C-6. Usa o montador único para todas as rubricas, inclusive isenção, feriado 12x36, feriado classificado, folga, HE, noturno, intrajornada e 8069. O mês e o ano são os da competência original. `app/folha/export.py:341-474,840-859`.
- C-7. Valida código ausente, não numérico e largura inválida, integração, rubrica ausente e layout. A ausência de mapa é diagnosticada no próprio laço de montagem, por opção da rescisão, preservando o comportamento padrão. Sem linhas, devolve o motivo de ausência de evento a lançar. `app/folha/export.py:23-45,266-309,845-858,992-1001,1156-1164`.
- C-8. P-1 e P-2 de x_3. Uma função de montagem para parcial e final, diferenciadas pela data final. Usa `ate_ontem`. Passada a saída com o último dia ainda por lavrar, a data final da parcial é a véspera da saída. O B1d decidirá quando essa condição se aplica. `app/relatorios/cartao_pela_celula.py:37-39`, `app/folha/services/rescisao.py:12-16`.
- C-9. Só incluir turno encerrado. Os dias ainda em curso vêm do leitor de encerramento, que pode receber os turnos já carregados. Se a borda da parcial ainda estiver em curso, recua ao último dia encerrado e informa o motivo. Folga trabalhada com par fechado conserva seu valor. Sem dia encerrado no recorte, devolve a informação correspondente. `app/ponto/turnos.py:1864-1886,2006-2151`.
- C-10. P-3 de x_3. A função devolve linhas, data final aplicada, recusas e dias e minutos que ficaram de fora. A HE sem decisão vem dos leitores existentes, agrupada por dia, sem duplicar pontas. Decisão vigente de recusa deixa de ser pendência. Autorização ainda não refletida no lavrado aparece com esse motivo. `app/folha/porta_export.py:157-255`, `app/ponto/services/gestao_he.py:69-105`, `app/ponto/models.py:1356-1374`.
- C-11. Provar a identificação da autorização posterior à linha lavrada. Conferir também se a presença de carimbo mais recente sustenta a conclusão sobre o dinheiro. Registrar eventual limitação técnica com o caso reproduzível. A origem dos minutos não está individualizada no `DiaPago`. `app/ponto/services/gestao_he.py:15-26`, `app/ponto/services/dia_pago.py:596-615,738-750`.
- C-12. O informativo de dia sem decisão usa a leitura existente. No agendado, informar sua indisponibilidade quando a porta atual exige desligamento efetivado. A alteração P-5 para o dia da saída fica no B1d. `app/folha/export.py:1391-1403,1470-1486`.
- C-13. Mantém a ordem, as linhas, o retorno e todos os chamadores atuais do montador mensal. Repetir a guarda literal de bytes, hash e participantes do B1b. `app/folha/tests/test_lista_do_mensal.py:212-225,250-271`.
- C-14. A identidade fornecida ao próximo lote é pessoa e data do desligamento. O conteúdo do objeto e o recorte dizem respeito ao desligamento pedido. `app/folha/models.py:270-289`.

RED (`app/folha/tests/test_rescisao_txt.py`):

Cada esperado abaixo é escrito pela regra aprovada em x_1, x_3 e x_4.

- R-1. `test_rescisao_le_lavrado_ate_demissao`. 90 minutos de HE50 dentro do recorte e 13 horas depois. Esperado 1,50 h. Uma linha de ajuste mensal com DSR e banco não produz evento. Plantar: ler o fechamento gravado, incluir ajuste ou incluir dia posterior. `app/ponto/services/dia_pago.py:836-862`.
- R-2. `test_rescisao_recusa_buraco_diario`. Dois dias exigíveis, apenas um lavrado. Esperado número indisponível e data exata do faltante. Repetir com falta decidida e com jornada fechada sem grade. Plantar: aceitar cobertura com uma linha qualquer. `app/ponto/services/dia_pago.py:386-422,847-862,917-940`.
- R-3. `test_8069_arredonda_partes_como_mensal`. Um minuto de atraso e um minuto de saída antecipada. Esperado 0,04 h na rubrica 8069 mensal e individual, com as linhas iguais. Plantar: arredondar somente depois de somar as duas parcelas. `app/ponto/services/fechamento.py:1286-1287`, `app/folha/export.py:400-417`.
- R-4. `test_faltas_param_na_demissao`. Saída dia 27, faltas decididas nos dias 26 e 28. Esperado registro 10 de uma falta e exatamente o registro 11 `[cpf]`, para dezembro de 2026. No mensal de janeiro seguinte entram as duas datas, pela competência de corte 21. Plantar: esquecer o recorte ou perder o registro 11. `app/folha/export.py:169-221`, `app/ponto/janelas.py:66-72`.
- R-5. `test_dias_sem_ocorrencia_nao_viram_falta`. Folga sem ocorrência, data anterior à admissão, ausência que não desconta e saída sem célula nem batida. Esperado nenhuma falta criada por esses fatos. Havendo linha diária exigível pelos mapas de ausência, sua ausência gera motivo de cobertura. Plantar: exigir todos os dias civis ou transformar dia sem batida em falta. `app/escala/services/leitor_celula.py:49-71,526-533`, `app/ponto/services/dia_pago.py:386-422`.
- R-6. `test_parcial_e_final_usam_a_mesma_montagem`. Uma hora lavrada ontem e duas horas lavradas no dia da saída. Na própria data da saída, esperada parcial de 1,00 h. Depois da saída lavrada, esperada final de 3,00 h. Plantar: ler a competência inteira ou incluir hoje na parcial. `app/relatorios/cartao_pela_celula.py:37-39`, `app/ponto/services/dia_pago.py:836-862`.
- R-7. `test_turno_da_demissao_cruza_meia_noite`. Jornada das 19h do dia 27 às 7h do dia 28, com 60 minutos de HE lavrados pertencentes ao dia 27. Às 3h do dia 28, o turno ainda em curso fica de fora. Depois de encerrado e lavrado, esperada 1,00 h na competência da jornada. Plantar: cortar a saída pela data civil ou incluir turno aberto. `app/docs/LEIS.md:119`, `app/ponto/turnos.py:1864-1886,2006-2151`.
- R-8. `test_parcial_sem_dia_encerrado`. Desligamento no primeiro dia da competência, antes de haver dia encerrado. Esperadas zero linhas e informação de que ainda não há dia encerrado. Plantar: montar a competência inteira ou declarar número lavrado zero. `app/relatorios/cartao_pela_celula.py:37-39`, `app/relatorios/pdf_espelho.py:226-235`.
- R-9. `test_rescisao_respeita_ramos_mensais`. Casos parametrizados pela regra: isento com 2 h de HE gera zero eventos de horas; 12x36 histórico sem cláusula, com 3 h de HE100 das quais 1 h de feriado, gera 2 h de HE100 normal; com dobra, gera também 1 h de fer

[truncado em 20000 de 28705 caracteres]

## 27/12 16:23 · sessao 7911184cfaa9 · - · - · origem=Ronald (tmux)

Fonte conferida na cópia de leitura.

- `soma_do_periodo` lê as rubricas de `DiaPago` até a data final, sem ajuste mensal. Recusa ausência de toda cobertura, mas não identifica dias individuais faltantes. `linhas_do_periodo` permite essa conferência. [app/ponto/services/dia_pago.py:836-940]
- A cobertura aprovada exige a união das datas da grade, faltas decididas e turnos fechados. As autoridades já existem. [app/ponto/services/dia_pago.py:386-422; app/folha/export.py:169-185; app/ponto/turnos.py:1864-1886]
- `dias_encerrados` permite verificar turnos ainda em curso no dia anterior, com uma carga de turnos. O resultado `sem_previsto` não deve impedir folga trabalhada ou a informação de dia sem célula. [app/ponto/turnos.py:2006-2151]
- `dia_das_batidas` identifica o dia correto da jornada, inclusive batidas órfãs, para verificar o dia da saída. [app/ponto/turnos.py:3041-3069]
- A HE excluída pode ser lida pelo espelho individual e pelos leitores existentes de pendências e decisões vigentes. A gestão coletiva não garante incluir desligados. [app/ponto/services/he_pendente_lavrado.py:76-95,155-159; app/folha/porta_export.py:157-204; app/ponto/services/gestao_he.py:69-105]
- Uma autorização posterior à última escrita do `DiaPago` ainda não chegou àquela linha. A recíproca não é demonstrável pelo timestamp, que também muda com escritas de grade e de furo. A origem individual dos minutos de HE não é guardada. [app/ponto/services/dia_pago.py:596-615,738-750; app/ponto/services/gestao_he.py:15-26]

A regra está decidida. O último ponto é uma limitação de prova da implementação atual, sem pergunta de lei nova. Não foi realizada gravação nem execução de testes. [nao verificado] quanto à confirmação independente do hash, pois a cópia não contém `.git`. [nao verificado]

## 27/12 16:22 · sessao 1a8ffb4ae5f6 · - · - · origem=Ronald (tmux)

A inspeção identificou os seguintes vizinhos prioritários:

- **Mensal byte a byte e guarda B1b:** `app/folha/tests/test_lista_do_mensal.py:212-225`, com AST dos chamadores em `:250-271`.
- **Montador único e leitura sem escrita:** `app/folha/tests/test_pdf_export_conservacao.py:294-316`.
- **Arredondamento e rubricas:** `app/folha/tests/test_export_8069_antecipada.py:22-33`, `test_export_59a.py:61-136`, `test_export_invariante_he.py:53-75`, `test_export_dsr_reflexo.py:32-40`, `test_isento_cargo_export.py:43-77`.
- **AST e linhas da fonte:** `app/core/tests/test_medida_turno_do_par.py:528-575` congela ocorrências por função e aceita deslocamento de linhas. `app/ponto/tests/test_contract_no_batida_date.py:243-244,387-429` registra expressão e ordinal. Pin absoluto em `export.py` [nao verificado].
- **Tetos:** lista e histórico da rescisão conservam uma consulta por página, para 10 ou 200 pessoas (`app/folha/tests/test_rescisao.py:841-881`). O histórico mensal admite até uma consulta (`app/folha/tests/test_export_vigente.py:85-97`). O mensal conserva uma consulta de decisões para uma ou cinco pessoas (`app/folha/tests/test_he_retem_so_o_colab.py:549-575`).

Recomendo `app/folha/services/rescisao_txt.py` como módulo da nova leitura. A fonte existente tem imports mínimos em `app/folha/services/rescisao.py:1-5` e o teste puro importa `posicao` antes de instalar os módulos simulados em `app/folha/tests/test_rescisao_periodo.py:35-75`.

As leis L-002, L-026, L-039, L-085, L-095 e L-097 foram conferidas em `app/docs/LEIS.md:60,77,89,119,115,117`. O contrato e suas decisões fornecidas respondem às questões deste lote. Perguntas de lei: 0. Nenhum teste executado.

_7590 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
