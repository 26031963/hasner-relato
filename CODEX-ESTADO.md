# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 20:45** · publicado em **27/12/2026 20:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 20:45 · sessao 9512b711f741 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · construtor · origem=Code

RESUMO: achado | proximo: Code executar recorte, REDs e mutantes | onde: app/core/runner_quarentena.py:92

### Decisões

- **D-1.** Subteste vermelho transportado com identificação, descrição, mensagem e parâmetros preservados. `app/core/runner_quarentena.py:72`
- **D-2.** Falhas de serialização continuam propagadas. `app/core/runner_quarentena.py:96`
- **D-3.** Sete sondas reutilizam o prazo da página calculado pela sonda de referência. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:26`
- **D-4.** Driver aguarda a saída do Chromium por até dois segundos. `app/core/tests/smoke_feriado_chromium.js:69`
- **D-5.** A espera termina com o evento `exit`. Impacto no tempo dos testes verdes [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:72`
- **D-6.** Guarda do zumbi com outra thread viva preservada. `app/core/tests/test_smoke_processo_prazo.py:272`

### RED-CERTO

**R-1 — Enviar o subteste original.**

Antes:
```python
            subtest = SubtesteRemoto(subtest)
```

Mutante:
```python
            subtest = subtest
```

**R-1 — Engolir a falha.**

Antes:
```python
        super().addSubTest(test, subtest, err)
```

Mutante:
```python
        super().addSubTest(test, subtest, None)
```

Ambos cobrados por `test_subteste_com_mock_conserva_vermelho_no_paralelo`. `app/core/tests/test_contract_tblib_no_paralelo.py:51`

**R-2 — Restaurar as 300 voltas.**

Antes:
```javascript
    while (performance.now() < __PRAZO_ETAPA_MS__) {
```

Mutante:
```javascript
    for (let i = 0; i < 300; i++) {
```

Cobrado por `test_resposta_lenta_e_resposta_que_nao_chega`. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:79`

**R-3 — Sair imediatamente.**

Antes:
```javascript
    process.stderr.write('', () => process.stdout.write(JSON.stringify(veredito), () => saida.then(() => process.exit(0))));
```

Mutante:
```javascript
    process.stderr.write('', () => process.stdout.write(JSON.stringify(veredito), () => process.exit(0)));
```

**R-3 — Esperar indefinidamente.**

Antes:
```javascript
      const limite = setTimeout(resolve, 2000);
      navegador.once('exit', () => { clearTimeout(limite); resolve(); });
```

Mutante:
```javascript
      navegador.once('exit', resolve);
```

Ambos cobrados por `test_dom_aguarda_saida_do_chromium_com_limite`. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:530`

### Recorte para o Code

- `core.tests.test_contract_tblib_no_paralelo`
- `core.tests.test_quarentena`
- `core.tests.test_smoke_gaveta_carrega_uma_vez`
- `core.tests.test_smoke_resolver`
- `core.tests.test_smoke_resolver_portas`
- `core.tests.test_smoke_gaveta_do_posto`
- `core.tests.test_smoke_supervisao_campo`
- `core.tests.test_smoke_painel_campo`
- `chamados.tests.test_atalho_he_na_central`
- `colaboradores.tests.test_ui_vinculo_mostra_calendario`
- `core.tests.test_smoke_feriado_chromium_encerramento`
- `core.tests.test_smoke_processo_prazo`

**Contagem medida por `git diff --numstat`** — 160 linhas entram, 17 saem, 11 arquivos autorizados.

**Conferência estática** — `git diff --check` e análise sintática dos arquivos Python concluídos. Execução dos REDs, mutantes, suíte e sintaxe JavaScript [nao verificado], pendentes do Code. Node indisponível no ambiente da cópia. [nao verificado]

LEI-AKITA: origem=runner_quarentena.py:92; testemunha=test_smoke_resolver_portas.py:51,91; RED=test_contract_tblib_no_paralelo.py:51,test_smoke_gaveta_carrega_uma_vez.py:79,test_smoke_feriado_chromium_encerramento.py:530; quem-mais-le=sete sondas do censo; juizes novos=0; padrao=n/a (instrumento).

## 27/12 20:45 · sessao 607a149ab32b · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 2 | proximo: registrar a reconferencia e seguir a VEZ | onde: CLAUDE.md:47 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | QUEM E COMO verde | VEZ verde | Proibido verde | Pronto verde. `x_8_segunda_conferencia.md:2`, `CLAUDE.md:46-49`. [nao verificado]

**DIVERGENCIA**

Nenhuma. `x_7_texto_corrigido.txt:12`, `CLAUDE.md:46-49`.

**OBSERVACAO**

1. **Correção 4 — verde.** A inclusão de “em 27/12/2026, comp nenhuma” satisfaz integralmente a exigência `<pessoa, dia, comp>` e preserva a data e a competência declaradas no aval. Fecha a divergência da x_9 sem alterar a decisão do Ronald. `app/docs/CORTES.md:2868-2869`, `CLAUDE.md:47`.
2. A inclusão não cria divergência nova com o aval nem com as correções 1 a 3. Permanecem os verdes anteriores e as 12 observações da x_6. `x_7_texto_corrigido.txt:3-15`, `x_9_terceira_conferencia.md:12`.

**NAO VERIFICADO**

- Medições efetivas de produção, entrega da competência 12/2026, conclusão das quatro precedências e recibo válido da reconferência [nao verificado].



## 27/12 20:45 · sessao 294ab9497361 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 15 | proximo: devolver o item (3) ao Ronald | onde: app/core/views.py:29-40
ITENS: (1) verde | (2) verde | (3) vermelho | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | (9) verde | (10) verde | EMENDA verde | VEZ verde | Proibido verde | Pronto verde. [nao verificado]

### DIVERGENCIA

**D2 — Item (3), ainda aberta.** A correção 2 preserva o escritor oficial, cumprindo a LEI-AKITA 7. Entretanto, condiciona a entrega ao diário à próxima chamada daquela sessão. x_5_texto_corrigido.txt:6-12; CLAUDE.md:26-28.

Contraexemplo: a mensageria cai, a pendência fica na sessão e o administrador entra novamente. O sistema apaga a sessão anterior. A queda fica somente no log do core, contrariando «e o diario grava que caiu» e a LEI-AKITA 9. app/core/views.py:29-40; app/core/tests/test_sessao_unica.py:24-31; app/docs/CORTES.md:2895; CLAUDE.md:30-32.

**Correção mínima:** garantir a conservação e entrega da pendência independentemente do encerramento da sessão. Mantido o desenho proposto, falta a palavra de Ronald: «Aceito que a queda sem entrega confirmada, quando a sessão terminar ou nunca voltar a chamar, fique somente no log do core.» CLAUDE.md:238-243.

### OBSERVACAO

- A correção 1 continua aprovada. D1 permanece encerrada, inclusive na EMENDA. app/docs/CORTES.md:2268,2892,2901.
- Nenhuma divergência adicional identificada decorrente das correções. Permanece D2. CLAUDE.md:26-32.
- As doze observações de x_6 entram integralmente no contrato. x_6_primeira_conferencia.md:11-22.
- **13. Diário:** provar confirmação de escrita efetiva, reenvio sem duplicação após perda da confirmação e conservação da hora original. O escritor atual é best-effort e o campo temporal usa `auto_now_add`. mensageria/nucleo/diario.py:128-147; mensageria/nucleo/models.py:217.
- **14. Deploy:** o script atual recarrega as três cascas juntas. A precedência da mensageria exige prova, mantendo a compatibilidade nas duas ordens. bin/deploy.sh:335-351.
- **15. VEZ:** dois cortes posteriores acrescentam a CENTRAL-DE-ACAO-LISTA-F5 e a FOLHA-GESTAO-ETAPA-3 antes da construção do Haiku. Atualizar o rito conforme essas emendas expressas. app/docs/CORTES.md:2931,2940,2952,2961.

### NAO VERIFICADO

- Execução e resultados da medida informada, conteúdo da referência guardada, estado dos pousos e vagas, RETOMA-VAGA integral, notas e selos futuros [nao verificado].

## 27/12 20:44 · sessao bd63e2fee8ef · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 13 | proximo: seguir a comparacao so leitura e pedir dispensa literal da pergunta (2) ao Ronald | onde: CLAUDE.md:263
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | EMENDA verde | VEZ verde | Proibido verde | Pronto verde | ENTRADA-DE-OBRA (2) vermelho (CLAUDE.md:263-269). [nao verificado]

**DIVERGENCIA**

- **D3 permanece.** A correção afirma que a pergunta (2) «se registra e nao barra». A lei determina «Vale para toda abertura, LACO e BO» (CLAUDE.md:263-269). O corte literal autoriza o produto, mas não contém essa dispensa (app/docs/CORTES.md:2948-2967).
- Falta Ronald dizer expressamente: **«A pergunta (2) da ENTRADA-DE-OBRA se registra e nao barra: e pedido meu de produto.»** Há precedente literal em app/docs/CORTES.md:2751.

**OBSERVACAO**

- Correção 1 **verde**. O cálculo disparado pelo clique decorre do escopo literal autorizado. A abertura permanece lendo o retrato gravado (CLAUDE.md:213-216, app/docs/CORTES.md:2953-2955).
- Correção 2 **verde**. Preserva a proteção da competência guardada, conforme DINHEIRO item 2 e L-113. Existe função própria para consultar essa guarda por empresa, `empresas_com_competencia_guardada` (.claude/skills/dinheiro-e-exportacao/SKILL.md:36-45, app/docs/LEIS.md:161, app/ponto/services/fechamento.py:1950-1963).
- Nenhuma divergência nova nas três correções. A terceira conserva D3 (CLAUDE.md:263-269).
- As 13 observações da x_7 seguem integralmente para o dossiê e o contrato, conforme o rito de entrada (.claude/skills/fila-e-dossie/SKILL.md:32-35).

**NAO VERIFICADO**

- O alegado verde da correção 3 de CONTAS-E-SETORES. O corte foi localizado em app/docs/CORTES.md:2866, mas essa reconferência permanece [nao verificado].
- Medições de produção, entrega de 12/2026, desempenho e provas dos pousos [nao verificado].

## 27/12 20:44 · sessao f1a5ebcec691 · - · - · origem=Ronald (tmux)

Central inventariada e resultado enviado ao agente principal. Contagem de 11 entradas de gravação, envio ou acesso direto a workflow de gravação, incluindo dois efeitos implícitos de GET. Os atos internos do diagnóstico situacional e respectivos caminhos compartilhados com o espelho da Resolver foram identificados em separado. Nenhum arquivo alterado. Testes identificados por arquivo e linha, sem execução. [nao verificado]

## 27/12 20:44 · sessao 8af69292f322 · - · - · origem=Ronald (tmux)

Fio completo: 6 linhas, sendo Liberar, Assumir, Enviar, alterar status, Encerrar perguntas marcadas e Regularizar batidas. Gaveta `modal_fio` da Central: 28 linhas, contando os dois botões cegos, os dois atos da janela de troca e o efeito de marcar mensagens como lidas. O link telefônico do cabeçalho abre o discador externo, sem gravação no sistema demonstrada (`app/templates/colaboradores/partials/_cabecalho_ficha.html:9`). Inventário, permissões, sete portas, consumidores da auditoria e testes enviados ao agente principal. Nenhum arquivo alterado.

## 27/12 20:43 · sessao 0507cf8ef304 · - · - · origem=Ronald (tmux)

Inventário concluído e enviado ao agente principal. São 19 ações de `detalhe_local.html` e seus parciais, mais 2 de `detalhe.html`, contando a alteração de status na mesma submissão de resposta.
Achado relevante: a resposta no detalhe GLPI usa uma porta específica, `app/chamados/views.py:301-334` → `app/chamados/glpi_client.py:219-230`, ausente da Resolver e sem menção expressa nos avals.
A abertura do registro de ausência também grava ciência, por GET, em `app/chamados/views.py:1630-1654` e `app/chamados/models.py:893-902`.
As demais portas, permissões, destinos, recusas e testes foram encaminhados com suas referências. Nenhum arquivo foi alterado. [nao verificado]

## 27/12 20:42 · sessao 5ddf7cc2e4ec · - · - · origem=Ronald (tmux)

Inventário da tela anterior enviado ao agente principal: 96 linhas, 11 sem citação, incluindo redimensionamento com preferência local (`app/static/js/hasner-table.js:46–50,131–190`). As seis ações de gravação e suas rotas, os elementos ocultos, as diferenças de colunas e os arquivos de testes foram identificados. Nenhum arquivo foi modificado.

## 27/12 20:41 · sessao 3a77f17d8fb6 · - · - · origem=Ronald (tmux)

Retrato inventariado em 74 linhas, conforme tabela enviada ao agente principal.

Achado de leitura sem citação expressa no aval: o LED clicável que filtra pelo dono ou balde perdeu o link na nova tela. `app/templates/folha/_retrato_lista.html:47`, `app/folha/retrato_folha.py:676-683`, `app/folha/views_gestao.py:36`, `app/templates/folha/_gestao_lista.html:38`.

A preferência de empresa já tem autorização no aval da etapa 1 e escritor compartilhado em `app/folha/views_retrato.py:162-166`. Os controles da gaveta continuam no painel comum, pela mesma rota e pelas permissões existentes em `app/colaboradores/views.py:1104-1114,1143-1147,1201-1228`.

## 27/12 20:41 · sessao 91da48f3ae57 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | cabe no teto: sim | proximo: construir | onde: app/chamados/models.py:3939

## 1. Os quatro vermelhos

**a) `test_carimbo_de_acervo_pelo_ato_pedido` — defeito do teste.** [nao verificado]

Percurso das recusas, na ordem da porta:

- FORA_DO_FATO: a pergunta nasce com via vazia. `app/chamados/models.py:3206,3880`.
- SEM_LASTRO: `via_pelo_fato` não devolve `VIA_FATO_OCUPADO`. Essa recusa não se aplica. `app/chamados/juizes.py:2031-2083`, `app/chamados/models.py:3887-3891`.
- **C6: esta é a recusa.** O carimbo acrescenta o instante à resposta de acervo, ainda sem validação. O juiz passa a ler a resposta composta como respondida. `app/chamados/models.py:3916-3939`.
- A resposta é `07:00`, mas `orfao_14h` cobra a saída, cuja luz na fixture é `17:00`. A diferença excede a tolerância de cinco minutos. A pergunta continua viva. `app/chamados/tests/test_avisos_resolver_chamados.py:240-242`, `app/chamados/tests/_celula_absolve.py:7-22`, `app/chamados/juizes.py:1651-1656,2145-2160`.
- PAR_ATO_COLUNA e RETIDA ficam depois dessa devolução. `app/chamados/models.py:3945-3956`.

A mesma recusa vale para o carimbo real do ramo sem credor. Seu chamador respeita o False. A resposta humana pela porta de resposta tem outro percurso, pois grava a declaração para decisão posterior. `app/chamados/services/disputa_emissao.py:2410-2423,1700-1740`.

O teste deve comprovar a recusa com `07:00` e depois obter sucesso com `17:00`. O valor efetivamente registrado em `recusa_do_carimbo` durante a pista está [nao verificado]. [nao verificado]

**b) `test_r11_resposta_e_correcao_composta` — defeito do teste.** [nao verificado]

- O crédito das perguntas distingue respondidas e ainda não respondidas, incluindo as de conversa. `app/chamados/services/raiox.py:72-85,160-184`.
- Resposta aguardando validação tem precedência sobre cobrança ao colaborador. `app/chamados/catalogo/natureza.py:44-64`.
- O verbo `validar` pertence ao lado `resolver`. `app/chamados/services/verbos.py:22,30-49`, `app/chamados/services/resolver.py:32-47`.

**A tabela está certa.** Na primeira resposta, passa de `('cobrar', 'cobrar')` para `('validar', 'resolver')`. Na correção da conversa, permanece nesse lado. A referência e o instante da última resposta de fato continuam vazios, pela exclusão das conversas desse leitor. `app/chamados/services/resolver.py:204-235`.

O teste deve cobrar mudança na primeira resposta, estabilidade na correção e igualdade com a lista viva nas duas. `app/chamados/tests/test_avisos_resolver_chamados.py:208-231,45-58`.

**c) `test_RED_callback_real_de_retomada_desfaz` — defeito da montagem do teste.** [nao verificado]

- Segundo x_6, a volta acrescentou ao objeto sintético `colaborador_id`, `chamado_id` e `_agora_do_fecho`. Os três já estão presentes. `app/chamados/tests/test_e4b_c4_orm.py:228-230`.
- O receiver emite aviso 9 e agenda `_retomar`. Sua alteração nesta volta não consta da relação de arquivos modificados de x_6. `app/chamados/signals.py:133-164`. Comparação direta com a BASE 3a087f1cc [nao verificado].
- Como `chamado_id=None`, nasce um aviso de pessoa sem dia. A execução sintética não produz a alteração de negócio que daria alcance ao aviso. `app/chamados/models.py:1887-1894`, `app/chamados/tests/test_e4b_c4_orm.py:226-232`.
- A fotografia atribui alcance vazio ao aviso sem testemunha de negócio. A cerca registra `indeterminada` e o comando publica a primeira recusa, antes da recusa do callback. `app/chamados/services/foto_e4b.py:169-199,324-343`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:547-565`.

O callback continua sendo cobrado. Complete a tentativa sintética com uma escrita na célula do dia-alvo, de alcance conhecido, e cobre também seu desfazimento e o do aviso. `app/chamados/tests/test_e4b_c4_orm.py:218-239`.

**d) `test_RED_s143_coluna_gravada_e_a_projecao_da_validacao_vigente` — defeito do teste.** [nao verificado]

O nome ausente é `avisar_pessoas_resolver`. A função real `registrar` é executada no ambiente `env` montado pelo teste. `app/chamados/tests/test_os6_relogio_memoria.py:112-115`, `app/chamados/models.py:5385`.

O censo encontrou outros ambientes que precisam de adequação:

| Arquivo e linha | Conserto |
|---|---|
| `app/chamados/tests/test_os6_relogio_memoria.py:112` | Dublê do aviso, compartilhado pelos testes de :423-430 e pelo selo. |
| `app/chamados/tests/test_e4_expand.py:413-449` | Dublê do aviso, constantes e valor padrão de `ato_motivo` na classe DP instrumentada. |
| `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:37,56` | Dublê de `registrar` recebe `tipo_aviso`. |
| `app/ponto/tests/test_os6_turno_aberto_saida.py:193-207` | Dublê de `registrar` recebe `tipo_aviso`. |
| `app/chamados/tests/test_e4_backfill_porta_c3.py:601,620-625` | Ambiente da porta de estado recebe `avisar_resolver`, com instante disponível no objeto sintético. |

Os executores de `carimbar` com `Mock()` em `registrar` já aceitam o argumento novo. `app/chamados/tests/test_os6_relogio_memoria.py:204,442-467`.

A âncora do mutante S143 já corresponde à chamada atual. `app/chamados/tests/test_e4c_f5_volta3_selos.py:79-84`, `app/chamados/models.py:3966-3967`.

## 2. Vizinhos para a prova

Além dos cinco módulos do censo, incluir os leitores e executores diretos identificados:

- `app/chamados/tests/test_e4c_f5_instante_c1.py:180,328`, `app/chamados/tests/test_e4c_f5_c4_red.py:116,764`, `app/chamados/tests/test_e4c_f5_voltaFINAL.py:14`.
- `app/chamados/tests/test_porta_confere_trava.py:63`, `app/chamados/tests/test_o261e_f2_fila.py:197`, `app/chamados/tests/test_o261e_f2_porta_carimbo.py:903`.
- `app/chamados/tests/test_e4c_f5_voltaB_lotes.py:124`, `app/chamados/tests/test_e4c_f5_voltaC_lotes.py:174`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:242`.
- `app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:406`, `app/chamados/tests/test_e4c_f5_volta3_ausencia.py:173`.
- `app/chamados/tests/test_lista_resolver_lavrada.py:294`, `app/core/tests/test_engolir_loud.py:31`, `app/chamados/tests/test_dia_batida_c1.py:330`.
- Os dois selos C12, `app/chamados/tests/test_e4b_c12_selo.py:22`, `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54`.

A composição nominal das baterias anteriores não veio em x_5. Quais desses módulos já rodaram está [nao verificado].

## 3. Conta das linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `test_avisos_resolver_chamados.py:208,233` | 0 | 15 |
| `test_e4b_c4_orm.py:218` | 0 | 7 |
| `test_os6_relogio_memoria.py:112` | 0 | 1 |
| `test_e4_expand.py:12,417,435` | 0 | 7 |
| `test_carimbo_colisao_d2_sem_banco.py:37` | 0 | 1 |
| `test_os6_turno_aberto_saida.py:193` | 0 | 1 |
| `test_e4_backfill_porta_c3.py:601,620` | 0 | 3 |
| **Total proposto** | **0/62** | **35/48** |

Sobram 62 linhas de produto e 13 de teste. Contagem da edição efetivamente construída [nao verificado]. [nao verificado]

## 4. PEDIDO DO CONSERTO

PAPEL: construir

OBRA: CENTRAL-DE-ACAO-LISTA-F3, bloco 2 de 4, conclusão da mesma volta.

APETITE: 1 passada, saldo de 62 linhas de produto e 48 de teste, contando somente as que entram. Proposta de 35 linhas de teste. Bloqueio na leitura devolve a obra ao Ronald. [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: a pessoa valida uma resposta antiga, o aviso identifica o ato pedido, a tabela pronta acompanha a lista viva e os contratos vizinhos conservam suas cobranças. `app/chamados/tests/test_avisos_resolver_chamados.py:233-264`.

ARQUIVOS: exclusivamente os sete arquivos de teste da conta acima. [nao verificado]

leitores:
- `app/chamados/juizes.py:1619-1656` — C6 e concordância da resposta.
- `app/chamados/services/raiox.py:160-184` — crédito da resposta.
- `app/chamados/catalogo/natureza.py:44-64` — dono e verbo.
- `app/chamados/services/resolver.py:204-235` — última resposta de fato.
- `app/chamados/services/foto_e4b.py:169-199,324-343` — alcance e cerca.

escritores:
- `app/chamados/models.py:3837-3967` — carimbo.
- `app/chamados/models.py:5340-5386` — registro e aviso pelo ato pedido.
- `app/chamados/signals.py:133-164` — aviso e retomada.
- `app/chamados/services/lista_resolver_lavrada.py:370-402` — emissão.

decisoes:
- D-1. Conservar `07:00` no caso validar. No caso responder, cobrar False e `RECUSA_C6` com `07:00`, ajustar a resposta para `17:00` pela fixture, reler e cobrar sucesso, com diagnóstico da recusa. Preservar todas as cobranças dos atos e avisos. `app/chamados/tests/test_avisos_resolver_chamados.py:233-264`.
- D-2. Cobrar inicialmente `cobrar/cobrar`. Usar `mudou=not respondida` e cobrar `validar/resolver` após cada resposta, referência e instante vazios para conversa e igualdade integral na correção. Preservar as cobranças da pergunta de fato. `app/chamados/tests/test_avisos_resolver_chamados.py:208-231`.
- D-3. Dentro da tentativa sintética, alterar a ata da célula do dia com uma chave de teste. Cobrar sua ausência após rollback e a restauração da contagem de avisos, além das três cobranças existentes do callback, fila e estado. `app/chamados/tests/test_e4b_c4_orm.py:218-239`.
- D-4. Fornecer `avisar_pessoas_resolver=Mock()` ao ambiente do S143. `app/chamados/tests/test_os6_relogio_memoria.py:112`.
- D-5. Completar DP com as constantes dos atos, `MOTIVO_PROJECAO_SEM_LINHA`, `ato_motivo=''` e o Mock do aviso. Cobrar sua chamada no registro bem-sucedido. Conservar atomicidade, evento e rollback. `app/chamados/tests/test_e4_expand.py:413-449`.
- D-6. Acrescentar `tipo_aviso=None` às assinaturas dos dois dublês. Conservar seus corpos. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:37`, `app/ponto/tests/test_os6_turno_aberto_saida.py:193`.
- D-7. Completar os dois ambientes de `_gravar_estado` com o dublê do aviso e o instante do objeto sintético. `app/chamados/tests/test_e4_backfill_porta_c3.py:590-625`.

RED:
- R-1. Resposta discordante recusada pelo C6, concordante aceita com aviso 11, validação com aviso 12. Plantar classificação incondicional ou retirada da recusa. `app/chamados/tests/test_avisos_resolver_chamados.py:233`.
- R-2. Conversa muda de lado na primeira resposta e conserva o lado na correção. Plantar retirada do aviso ou da precedência de validar. `app/chamados/tests/test_avisos_resolver_chamados.py:208`.
- R-3. Callback real nomeado e tentativa integralmente desfeita. Plantar sua transferência para os callbacks permitidos. `app/chamados/services/foto_e4b.py:65`, `app/chamados/tests/test_e4b_c4_orm.py:218`.
- R-4. S143 executa a porta real e conserva a projeção da validação vigente. Plantar o mutante histórico pela âncora existente. `app/chamados/tests/test_e4c_f5_volta3_selos.py:79,120`.
- R-5. Todos os vizinhos do censo conservam as cobranças de origem. `app/chamados/tests/test_e4_expand.py:413-449`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:117`, `app/ponto/tests/test_os6_turno_aberto_saida.py:103`, `app/chamados/tests/test_e4_backfill_porta_c3.py:708`.

perguntas de lei: 0

PROIBIDO: alterar produto, alterar os selos C12, afrouxar a cerca, introduzir juiz, retirar cobrança, afrouxar, apagar ou pular teste, `except` que engula erro, relógio solto, `py_compile`, criar `__pycache__`, rodar suíte ou migrate, commit e arquivo fora de ARQUIVOS. [nao verificado]

ENTREGA: quatro vermelhos e adequações dos vizinhos, cada um com arquivo:linha, mutantes com trechos literais antes e depois, conta de inclusões por arquivo e pendências explicitadas. A sessão prova o código certo, os vizinhos e mutantes antes da leitura do verificador. Bloqueio devolve ao Ronald.

LEI-AKITA: origem=app/chamados/models.py:3966, testemunha=app/chamados/catalogo/natureza.py:44, juizes novos=0, padrao=Single Source of Truth.

## 27/12 20:41 · sessao 248d92c9ce5e · - · - · origem=Ronald (tmux)

Itens (4), (5), (7) e (8) enviados ao agente principal, com referências de arquivo e linha. Dois achados para o item (4): a tranca mensal está no molde, inclusive com ausência desse contexto nos lotes subsequentes, e reabrir não atualiza `atualizado_em`, usado pelo juiz de frescor (`app/templates/ponto/_fech_linha.html:61`, `app/ponto/views.py:1111-1118,1472-1475`, `app/ponto/services/fechamento.py:1694-1700`, `app/folha/retrato_folha.py:1648-1654`).

## 27/12 20:40 · sessao 222cf69dd3c1 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 12 | proximo: executar a medida (7) e devolver o item (3) ao Ronald | onde: app/docs/CORTES.md:2895
ITENS: (1) verde | (2) verde | (3) vermelho | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | (9) verde | (10) verde | EMENDA verde | VEZ verde | Proibido verde | Pronto verde. x_6_primeira_conferencia.md:2; app/docs/CORTES.md:2268,2895.

### DIVERGENCIA

**D2 — Item (3).** Ronald determinou «e o diario grava que caiu». A correção substitui esse registro pelo log do core quando a mensageria estiver antiga ou inacessível. app/docs/CORTES.md:2895; x_5_texto_corrigido.txt:7.

A LEI-AKITA 7 determina «1 escritor canonico». Ela resolve quem escreve, mas não autoriza dispensar o registro exigido. A substituição contraria o escopo literal do aval, LEI-AKITA 9. CLAUDE.md:26-32.

O diário grava uma linha de `ConversaDoChat` com o motivo. O log do core é outro registro. mensageria/nucleo/diario.py:128-146; app/core/views_ia.py:939.

**Correção mínima, dependente da palavra de Ronald:** «Aceito que, com mensageria antiga ou inacessível, a queda fique somente no log do core, dispensado o registro no diário.» CLAUDE.md:238-243.

### OBSERVACAO

- **Correção 1 aprovada.** O ULTIMA-VOLTA autoriza expressamente a diferença decorrente de mudança cadastral entre resposta e arquivo. Fecha D1, inclusive na EMENDA, preservando a referência temporal. app/docs/CORTES.md:2268,2892,2898.
- **Correção 2 parcialmente aprovada.** Preserva o escritor oficial, mas introduz uma dispensa sem autorização. A divergência permanece restrita ao item (3). CLAUDE.md:26-32; mensageria/nucleo/copiloto.py:624-640.
- Nenhuma divergência adicional identificada nos demais itens em consequência das correções. As doze observações de x_6 devem entrar integralmente no contrato. x_6_primeira_conferencia.md:11-22.
- CONTAS-E-SETORES foi localizado nesta cópia. A precedência específica da fatia da chave está expressamente definida. app/docs/CORTES.md:2866,2903.
- A medida (7) pode seguir independentemente da divergência restante. app/docs/CORTES.md:2899,2906.

### NAO VERIFICADO

- Conteúdo da referência guardada, RETOMA-VAGA integral, estado das vagas e pousos, modelo efetivo, latência, notas, execução e selos futuros [nao verificado].

## 27/12 20:39 · sessao 307058c31575 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 11 | proximo: comparacao e dossie antes do construtor | onde: CLAUDE.md:255 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | EMENDA verde | VEZ verde no trecho verificavel | Proibido verde | Pronto verde. [nao verificado]

### DIVERGENCIA

Nenhuma comprovada entre o aval fornecido e as regras vigentes. As emendas expressas respeitam a autoridade do corte Ronald (CLAUDE.md:212-215).

### OBSERVACAO

**O1 — Link.** Usar a guarda completa da Resolver: `_is_gestor` E `ver_saude_sistema`. Numero somente do mesmo universo da lista. A espera visivel ja esta prevista (app/chamados/views_resolver.py:40, app/docs/LEIS-UI.md:12, app/docs/BACKLOG.md:3063).

**O2 — Validar varias.** A Central exige `gerir_chamados` e permissao para supervisao. Gestor geral passa, assim como usuario sem departamento declarado pela excecao legada. DP exclusivamente DP, sem essas excecoes, recebe recusa (app/chamados/views_cobrar.py:370, app/chamados/utils.py:47-81).
A guarda do POST confirma o aval. Usar essa mesma guarda para exibir o botao. O lote recebe IDs e reclassifica sob trava, portanto o contrato precisa vincular tambem a resposta efetivamente mostrada (app/chamados/services/validacao.py:1206-1269).

**O3 — Cobrar todos e Cobrar um.**
- Massa: filtra vivos, verbo Cobrar, area, competencia ainda devida, exclui sem data e deduplica por pessoa e dia (app/chamados/views_cobrar.py:76-155, app/chamados/services/cobranca_folha.py:39-80).
- Individual: exige `gerir_chamados` e area, recusa exportada/paga fora, mas admite sem data e nao exige verbo Cobrar nem estado vivo (app/chamados/views_cobrar.py:24-65). Preservar essa diferenca.
- Compartilhar a selecao da massa e corrigir a concorrencia cabe no aval. O individual tem autorizacao expressa para a cura da duplicidade, apesar da restricao anterior (app/docs/BACKLOG.md:1304,3063).
- A trava cabe sem migration: usar `PerguntaDisputa.trava_do_colaborador`, comum aos dois envios, serializando por pessoa (app/chamados/models.py:3237). A chave atual do followup distingue chamado e tipo, e nasce depois do push (app/chamados/services/nota.py:65-100).
- Para reenvio apos resultado incerto, a trava sozinha e insuficiente. Cabe reserva persistida por pessoa/dia na auditoria existente, usando sua porta estrita e a trava do dono. O contrato deve provar o comportamento quando o push sai e a resposta se perde (app/core/observ.py:94, app/core/models.py:349, app/chamados/fcm_utils.py:85-98).
- Comparar a previa pelo universo elegivel ao envio. A Resolver exclui entregues antes da lista, enquanto a Central informa tambem essas exclusoes (app/chamados/services/resolver.py:168-178, app/chamados/views_cobrar.py:108-129).

**O4 — Sete portas vivas.** Todas permitem adaptar a devolutiva, preservando as guardas abaixo.

| Ato | Porta e permissao |
|---|---|
| Reenviar questionario | `reabrir_disputa_supervisao`: gestor e (`gerir_chamados` ou area). Devolutiva em `_responder` (app/chamados/views.py:1489-1526). |
| Reabrir pela TI | `acao_reabrir_disputa_admin`: staff/admin_ti, mais guarda de area do fio (app/chamados/services/acoes_disputa.py:265, app/chamados/services/fio.py:937-970). |
| Perguntar ao colaborador | `acao_iniciar_disputa_orfaos`: gestor pela casca do fio. Agrupa orfaos da pessoa (app/chamados/views.py:971, app/chamados/services/fio.py:927-933, app/chamados/services/acoes_disputa.py:241). |
| Regularizar disputa | `processar_post_fio`: gestor e area; exige resolucao e anuencia (app/chamados/services/fio.py:937-950,1050-1099). |
| Conferir data | `conferir_data_pergunta`: `gerir_chamados`, POST, justificativa (app/chamados/views.py:1398-1427). |
| Aplicar hora da conversa | `acao_aplicar_declaracao_texto`: gestor e area pela porta do fio (app/chamados/services/acoes_disputa.py:13, app/chamados/services/fio.py:937-954). |
| Encerrar disputa | `encerrar_disputa_admin`: staff/admin_ti, motivo e perguntas escolhidas (app/chamados/views_disputa_admin.py:39-78, app/chamados/models.py:2418). |

Atencao ao alcance dos atos coletivos. Perguntar varre os orfaos da pessoa, regularizar materializa as validadas da disputa. A previa deve revelar o universo real e respeitar o filtro da gaveta (app/chamados/services/acoes_disputa.py:241-260, app/chamados/services/materializacao.py:2504, app/docs/LEIS-UI.md:12).
Regularizar e aplicar hora podem gravar batida pelas portas existentes. O proprio aval autoriza esses atos. Isso cabe no Proibido de ponto novo (app/chamados/services/materializacao.py:2504-2519, app/chamados/services/declaracao_texto.py:670-754).

**O5 — Regularizar batidas.** Porta existente, limitada a gestor com permissao de supervisao. Medir lotes de `RegularizacaoExterna.criada_em` em 90 dias (app/chamados/views_regularizacao.py:19-37, app/chamados/models.py:5472,5492).

**O6 — Auditoria.** Sim: `canal.py` interpreta toda linha `responder/ChamadoColaborador` como resposta, inclusive as do DP ja gravadas pelo detalhe. Usar `responder_admin` para o ato novo e acrescenta-lo ao leitor existente de atos de gestao. Preservar a trilha inteira da massa, inclusive ja cobrados, sem app e falhas (app/chamados/canal.py:19-50, app/chamados/services/acoes_chamado.py:354, app/core/atos_de_gestao.py:350, app/docs/CORTES.md:2061).

**O7 — Frescor.** Cabe na F4: gravar avisos, invalidar imediatamente as linhas atingidas, baixar pela fotografia reconhecida e reconstruir pelo escritor unico fora do clique. A estrutura ja existe na copia (app/chamados/models.py:5695, app/chamados/services/lista_resolver_lavrada.py:217, app/docs/BACKLOG.md:3062).

**O8 — EMENDA.** Mapa (2): recusa continua pela classe A, sem reabrir PREVIEW-REOFERECE-RECUSADA. (3): arquivados ficam. (4): regularizar disputa expressamente autorizada; regularizar batidas sem uso fica ate a etapa 3. (8): condicao expressamente emendada. Raio-X permanece ao lado da pilula antecipada, com sua retirada futura condicionada. O numero da pilula continua subordinado ao universo correto (app/docs/CORTES.md:2053-2064,2236, app/docs/LEIS.md:637, app/docs/BACKLOG.md:3063).

**O9 — VEZ.** Compativel com a precedencia literal da F4. A semana de uma porta segura o pouso do orquestrador, exigindo que as voltas passem pelo registro, e permite produto em paralelo (app/docs/BACKLOG.md:3062, app/docs/CORTES.md:2238-2245).

**O10 — ENTRADA-DE-OBRA.** (1) e (3) respondidos: faltam acoes na Resolver, pelas portas existentes. (2) a medida de atos precisa ser completada no dossie. (4) a dependencia da tabela fica dentro da mesma obra, sobre a F4. (5) teto escrito e destino apos esgotamento conformes. MENOS-E-MAIS e TRAVA JUIZ-NOVO atendidos pelo reaproveitamento das autoridades existentes (CLAUDE.md:179-183,255-279,74-76).

**O11 — Pronto e rito.** Conforme o rito informado. Incluir checador de import tardio antes da reserva da VM, feedback de acao lenta e o registro da obra no BACKLOG antes de abrir construtor (app/docs/LEIS.md:776, app/docs/LEIS-UI.md:54, .claude/skills/fila-e-dossie/SKILL.md:16-35).

### NAO VERIFICADO

- Numero dos lotes de 90 dias, pessoas e dias distintos afetados, uso humano recente do Cobrar todos. Os totais fornecidos sao de atos; ainda falta a resposta completa da ENTRADA item (2) e do PORT-11 [nao verificado].
- CONTAS-E-SETORES-2712-1925 e FOLHA-IGUAL-A-ANTIGA-2712-2015 nao localizados na copia. Preservar as precedencias mencionadas no pedido ao fechar o encaixe da VEZ [nao verificado].
- Implementacao e provas da futura F4, equivalencia das previas e comportamento concorrente apos a cura [nao verificado].

## 27/12 20:39 · sessao f9fd451cf4dd · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 3 | proximo: repor a data no PRONTO e reconferir | onde: CLAUDE.md:47
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | QUEM E COMO verde | VEZ verde | Proibido verde | Pronto vermelho. `x_8_segunda_conferencia.md:2`, `CLAUDE.md:47`. [nao verificado]

**DIVERGENCIA**

- **Correção 4 — falta residual.** A ressalva resolve a divergência material da x_8, mas a linha do PRONTO ainda omite a data original de 27/12/2026, cuja conservação foi expressamente pedida pela x_8. A LEI-AKITA 13 exige `<pessoa, dia, comp>`. Correção mínima: substituir “conta JSP06, comum” por “conta JSP06, em 27/12/2026, comp nenhuma, comum”. `x_7_texto_corrigido.txt:12`, `x_8_segunda_conferencia.md:6`, `app/docs/CORTES.md:2868-2869`, `CLAUDE.md:47`.

**OBSERVACAO**

1. **Ressalva verde.** Folha pode ser emprestada ou alcançada por cobertura autorizada, respeitando o nível Faz e o prazo da cobertura. Contas da equipe não se emprestam, nem são concedidas pela cobertura da Gerência. `app/docs/CORTES.md:2873-2876`.
2. A prova na sombra deve simular a regra da virada. Em produção, permanece a preservação dos acessos anteriores, ressalvada a fatia da chave. `app/docs/CORTES.md:2879-2883`.
3. A ressalva não cria divergência com as correções 1 a 3. Permanecem os verdes da x_8 e as 12 observações da x_6, conforme solicitado. `x_7_texto_corrigido.txt:3-14`, `x_8_segunda_conferencia.md:2`.

**NAO VERIFICADO**

- Medições efetivas de produção, entrega da competência 12/2026, conclusão das quatro precedências e recibo válido da reconferência [nao verificado].

## 27/12 20:38 · sessao a6867ce68732 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: vermelho | divergencias 3 | observacoes 13 | proximo: devolver tres ajustes de texto ao Ronald e seguir a comparacao somente leitura | onde: CLAUDE.md:255
ITENS: (1) vermelho | (2) verde | (3) vermelho | (4) vermelho | (5) verde | (6) verde | (7) verde | EMENDA vermelho | VEZ verde | Proibido verde | Pronto verde. [nao verificado]

**DIVERGENCIA**

- **D1 — (1), (3) e EMENDA.** O aval autoriza a leitura de `montar_resumos` no clique, mas conserva o Proibido do x_3, «calcular no request». Essa função executa `prontidao` e `classificar_export`, inclusive cálculo de prontidão quando o previsto está invalidado. A emenda do x_3 menciona somente permissão e menu. Regra: app/docs/CORTES.md:2007. Código: app/ponto/services/fechamento_lista.py:92-100 e app/folha/export.py:1272-1284.
  - Correção mínima: «Emenda também calcular no request, exclusivamente nas leituras dos itens (1), (2) e (3), disparadas pelo clique. A abertura continua lendo o retrato gravado.»

- **D2 — (4).** «Pelas mesmas portas» deixa aberta a alteração do FechamentoMensal guardado de 09/2026. Ambas escrevem sem consultar a GUARDA_COMPETENCIA. A regra exige `!` e porta própria para tocar esse gravado (CLAUDE.md:193-195, .claude/skills/dinheiro-e-exportacao/SKILL.md:36-45, app/ponto/services/fechamento.py:39-45,1658-1700). O próprio BACKLOG registra essa deficiência como saldo (app/docs/BACKLOG.md:1553).
  - Correção mínima: «Aprovar e reabrir pela Folha ficam fora da competência protegida pela GUARDA_COMPETENCIA. Qualquer alteração nela volta ao Ronald.»

- **D3 — ENTRADA-DE-OBRA (2).** «IMPACTO: 0 colabs, 0 min, comp nenhuma no pouso» descreve efeito financeiro, mas não responde quantos colaboradores e dias são afetados pelo produto. A regra exige medição pela função real e, abaixo de dez colaboradores sem dinheiro errado exportado, determina outra saída (CLAUDE.md:263-269). [nao verificado]
  - Correção mínima: «A pergunta (2) da ENTRADA-DE-OBRA se registra e não barra, porque é pedido meu de produto.» Existe precedente literal em app/docs/CORTES.md:2745.

**OBSERVACAO**

1. **(1) e (3) — duas fontes.** As colunas antigas usam o FechamentoMensal gravado, assim como as horas da pessoa aberta na Folha. O painel lateral antigo usa `fechamento_lido`, que deriva pelos fatos do período fora da guarda. Trabalhadas, noturnas, extras, DSR, turnos abertos, inconsistências e saldo podem divergir entre gravado e lido. A divergência concreta em produção é [nao verificado]. Código: app/ponto/views.py:1015-1019, app/templates/ponto/_fech_linha.html:49-55, app/folha/views_gestao.py:95-97, app/ponto/services/fechamento.py:2277-2285.

2. **(1) e (3) — mesma leitura.** Reutilizar `montar_resumos` com o mesmo mensal gravado preserva horas, causa e turnos. O percentual pode usar a grade atual e o veredito do TXT consulta dados atuais. Não se deve prometer identidade temporal com o retrato lavrado anteriormente (app/ponto/services/fechamento_lista.py:85-136, app/folha/export.py:1220-1284).

3. **(2) — seis situações.** Aprovados: status gravado. Pendentes: mensal aberto sem turno aberto. Turno aberto: `turnos_abertos > 0`. Sem escala: ausência em `_esc_lbl`. Sem cálculo: ausência de mensal. Sem âncora: abertos cuja primeira trava é `sem_ancora_12x36`. Todas possuem fonte existente, sem necessidade demonstrada de juiz novo (app/ponto/views.py:1185-1240, app/ponto/services/fechamento_lista.py:83-118).

4. **(2) — Pendentes e precedência.** O contador antigo escondido é `len(resumos) - total_aprovados`, incluindo quem não tem cálculo. A etiqueta Pendente também alcança eventual status `exportado`, permitido pelo modelo. O aval escolhe expressamente outro recorte. O Pronto precisa conferir as etiquetas desse recorte, distinguindo-o do contador escondido (app/ponto/views.py:1224, app/templates/ponto/_fech_linha.html:58-76, app/ponto/models.py:404-415).

5. **(2) — universo e custo.** Usar `universo_da_competencia` permite incluir pessoas ausentes do retrato. Sem âncora depende do juiz executado em `montar_resumos`, que também calcula prontidão. Em Todas as empresas, essas duas leituras não rodam hoje. Contador e filtro devem consumir o mesmo recorte (app/ponto/views.py:1137,1197-1206, app/ponto/services/fechamento_lista.py:52-59,85-118, app/docs/LEIS-UI.md:12-24).

6. **(4) — permissão e trilha.** Ambas as portas exigem POST e `editar_folha`. Reabrir registra `reabrir_fech_colab`, com ator e descrição da transição, sem motivo obrigatório ou campos estruturados antes/depois. Aprovar carimba usuário e instante, sem chamada explícita a `registrar_log`. O24/O39 permanecem expressamente fora deste aval (app/ponto/views.py:1462-1545, app/core/auditoria.py:8-20, app/docs/BACKLOG.md:1502,1517).

7. **(4) — condições.** Aprovar consulta `classificar_export` sobre `fechamento_lido`: recusa turno aberto e sem âncora, dispensa conta vazia no modo individual. Reabrir exige status aprovado, mas a recusa por mês trancado foi retirada do servidor pela O44. Ela existe no template antigo. A nova tela deve preservar essa condição de apresentação e as permissões, sem inventar trava no backend (app/ponto/views.py:36,1472-1482,1508-1544, app/templates/ponto/_fech_linha.html:59-68, app/docs/LEIS-UI.md:23-45).

8. **(4) — exportada.** Entrega e tranca são fatos distintos. A aprovação em competência entregue usa `save()` integral, enquanto reabrir altera três campos do carimbo. Fora da guarda, aplica-se L-113. Na guardada, vale D2. O corte de 21/12 preserva expressamente essa proteção (app/ponto/services/fechamento.py:1658-1700,1856-1862, app/docs/LEIS.md:127,160-161, app/docs/CORTES.md:1084-1093).

9. **(4) — frescor.** Acende quando `MAX(FechamentoMensal.atualizado_em) > RetratoFolha.lavrado_em`, nas competências atual e anterior de cada empresa. Aprovar atualiza o carimbo. Reabrir usa `update_fields` sem `atualizado_em`, portanto não acende necessariamente o aviso. O retrato pode continuar marcado como atualizado após uma reabertura (app/folha/retrato_folha.py:1602-1658, app/ponto/services/fechamento.py:1665-1699, app/ponto/models.py:484, app/folha/views_retrato.py:219-221).

10. **(5), (6) e EMENDA.** Quem cobrar, a decisão sobre Recalcular/Reavaliar e fechar/reabrir o mês estão expressamente resolvidos. Recalcular alcança exportada fora da guarda. As exclusões do item (6) são autorizadas pelo próprio corte. A etapa 2 já reservava essas decisões para a etapa 3 (app/docs/CORTES.md:2230, app/ponto/views.py:1276-1285, app/docs/LEIS.md:161, app/templates/ponto/fechamento.html:167-240).

11. **(7) — juiz e acesso.** `competencia_entregue(empresa_id, mes, ano)` existe e exige TXT vigente, não invalidado, por empresa. Retirar `ver_saude_sistema` amplia o acesso à Folha e seus fragmentos, histórico e rescisões para quem tem somente `ver_folha`. As telas antigas equivalentes já cobram `ver_folha`; as escritas continuam cobrando `editar_folha`. A ampliação da entrada está expressamente autorizada no item (7) (app/folha/export.py:670-707, app/folha/views_gestao.py:26-29,189-223, app/folha/views.py:646-660, app/folha/views_rescisao.py:61-77, app/ponto/views.py:1468,1492).

12. **VEZ.** O corte pode alterar a ordem pelos seus limites literais. A semana de uma porta segura o pouso do orquestrador, e não esta obra; toda volta deve usar o registro durante a semana. O x_4 preservava a chave das Contas como pré-requisito do Haiku, convém explicitá-la no encaixe da nova VEZ (CLAUDE.md:213-216, app/docs/CORTES.md:2241-2247, app/docs/BACKLOG.md:3029).

13. **ENTRADA, MENOS-E-MAIS e rito.** Os itens (1) e (3) se sustentam pelo objetivo de substituir a tela e reutilizar portas, condicionado à tabela de comparação. O (4) exige fechar o censo de dependências no dossiê. O (5) está atendido pelos tetos de 3 e 1, com encerramento ou redução ao excedê-los. O rito de mão única informado atende às exigências, incluindo a prova nas duas cascas para o menu. O clique do Ronald está expressamente dispensado como portão (CLAUDE.md:162-184,255-286, .claude/skills/fila-e-dossie/SKILL.md:32-35, .claude/skills/front-ui/SKILL.md:15-17).

**NAO VERIFICADO**

- Os cortes CONTAS-E-SETORES-2712-1925, RESOLVER-NADA-FALTA-2712-2020 e a ordem viva posterior ao commit, incluindo F5, não foram encontrados na cópia. Eventual conflito adicional de VEZ: [nao verificado]. [nao verificado]
- Zero cliques em Recalcular/Reavaliar, impacto real, existência de linhas com status exportado, permissões efetivas dos usuários e entrega de 12/2026 nas três empresas: [nao verificado].
- Dossiê, medições, testes, desempenho e prontidão dos dois pousos: [nao verificado]. Esta conferência antecede a construção. [nao verificado]

## 27/12 20:38 · sessao 65c84598825b · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 12 | proximo: executar a medida (7) e devolver os dois pontos ao Ronald | onde: app/docs/CORTES.md:2262
ITENS: (1) verde | (2) verde | (3) vermelho | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | (9) vermelho | (10) verde | EMENDA vermelho | VEZ verde | Proibido verde | Pronto verde. [nao verificado]

### DIVERGENCIA

- **D1 — Item (9) e EMENDA.** O aval bloqueia, «sem tolerancia», número diferente entre resposta e arquivo. O item (4) do ULTIMA-VOLTA, expressamente preservado, determina: «Se o cadastro mudou no meio, o arquivo sai com o dado novo, e isso nao e bloqueio.» Correção mínima: acrescentar «com os mesmos dados de origem, preservada a exceção do item (4) do ULTIMA-VOLTA». app/docs/CORTES.md:2262.
- **D2 — Item (3).** «Com a mensageria antiga […] o diario grava que caiu.» A porta antiga não recebe o motivo da queda da escolha. O diário tem escritor único, que recebe o motivo produzido pelo próprio chat. Criar outro escritor contraria a LEI-AKITA 7. Correção mínima: «Com mensageria antiga ou inacessível, registra a queda no log do core; quando disponível a mensageria nova, registra pelo escritor oficial do diário». mensageria/nucleo/views.py:133-149; mensageria/nucleo/copiloto.py:624-640; CLAUDE.md:26-28.

### OBSERVACAO

1. **Item (1).** A escolha de ferramenta é interpretação da intenção do admin. Cabe em «nenhum juiz novo», desde que os leitores e as autoridades de domínio continuem únicos. CLAUDE.md:14-16,74-76; app/docs/CORTES.md:2136-2138.
2. **Item (2).** Existem `_abrir_intake`, `_completar_intake`, `intencao_da_frase`, `_guardar_proposta` e `lembrete`. `capacidade_ausente` nasce no copiloto e é repassado pela view da mensageria. app/core/views_ia.py:129,292,347,912-946; app/core/intake.py:191; app/core/intake_conversa.py:70; mensageria/nucleo/copiloto.py:65; mensageria/nucleo/views.py:149.
3. **Nomes da cópia guardada.** `e_do_catalogo`, `diz_os_assuntos`, `continua_o_pedido`, `pede_relatorio`, `_escolher_pessoa_catalogo` e `dia_leitura` não foram encontrados na cópia atual. A tentativa anterior foi encerrada sem pouso. app/docs/BACKLOG.md:3087. O conteúdo efetivo da ref guardada está [nao verificado].
4. **Item (4).** Código da escolha e referência clicada são estado do pedido. Devem ter um escritor e conferência no servidor. Ultrapassaria a TRAVA JUIZ-NOVO uma autoridade paralela de visibilidade, permissão, identidade ou cálculo. CLAUDE.md:26-28,74-76; app/docs/LEIS-UI.md:23-27.
5. **Item (5).** A abertura pelo descritor validado respeita a autoridade do core. Deve conservar também a declaração do que foi somado, exigida pelo V2 (3). app/docs/CORTES.md:2138; CLAUDE.md:14-16.
6. **Item (6).** Guardar o dia da resposta é conservar a referência temporal do pedido. Corresponde ao mesmo leitor com a mesma entrada temporal. A igualdade da auditoria, inclusive sem colunas explícitas, completa B04. app/docs/CORTES.md:2261-2262; app/docs/LEIS.md:60,152.
7. **Item (7).** Sim, o chat já incorpora a pergunta do admin ao prompt e chama a API Anthropic, usando `cliente.ia_modelo`, com padrão Haiku. A medida com frases inventadas, diretamente pela porta do modelo, cabe na autorização de medir e respeita a zona de produção. mensageria/nucleo/copiloto.py:367-380,660-663; mensageria/nucleo/ia.py:17,79-89; CLAUDE.md:158-159; .claude/skills/paradas-e-avais/SKILL.md:47-50.
8. **Item (8).** O corte autoriza expressamente o exame no contêiner. Executar o código por entrada, sem POST nas portas do produto, sem escrita no banco, sem diário, sem publicar arquivos e sem expor credenciais. Há nomes no golden que devem ser substituídos por fictícios, preservando os casos. O destino final do intake pode ser conferido em ambiente de teste. CLAUDE.md:158-159; mensageria/nucleo/models.py:43-51; eval/golden.py:306,330-334; .claude/skills/infra-operacional/SKILL.md:14.
9. **Item (10).** O rito proposto cabe nas regras. Incluir a volta intermediária antes do verificador, certificação da inteira na pista, conferência da árvore aprovada e merge/deploy no mesmo ato. O wrapper realmente exclui mensageria/ e eval/. CLAUDE.md:150-153; bin/codex_pergunta.sh:335; .claude/skills/suite-e-pistas/SKILL.md:18-24; .claude/skills/raias-e-pouso/SKILL.md:42-49.
10. **EMENDA.** O V2 (3) fica alterado pela autorização expressa da escolha de ferramenta. O V2 (10) conserva diário das consultas reais e tempos dos quatro casos antes/depois. Do Pronto permanecem três combinações inéditas, tipo médico cadastrado, igualdade pela raiz e exame noturno dos quatro casos. Do ULTIMA-VOLTA permanecem B04, B10 e período com dia inteiro, inclusive reprovação de destino antigo incorreto sem descritor. app/docs/CORTES.md:2138,2145,2149,2261-2265.
11. **VEZ e ENTRADA-DE-OBRA.** A vez respeita a prioridade da F4 e a rescisão em curso. A entrada responde (1) necessidade de produto, (2) dispensa literal de impacto, (3) ausência de saída simples equivalente, (4) dispensa restrita ao leitor do juiz em obra e (5) teto de duas voltas. MENOS-E-MAIS é atendida pela retirada dos classificadores duplicados. app/docs/CORTES.md:2132-2137,2851; app/docs/BACKLOG.md:1558,3062; CLAUDE.md:179-184,255-283.
12. **Proibido e Pronto.** Preservar o escritor de ações, o aviso de recebimento exigido para o sim pelo COPILOTO-NAO-GUARDA, a auditoria estrita, o recorte de permissão e os requisitos de UI, inclusive feedback de espera e smoke nas duas cascas quando aplicável. app/docs/CORTES.md:2144,2148,2747-2752; app/docs/LEIS-UI.md:40-65; .claude/skills/front-ui/SKILL.md:15-17.

### NAO VERIFICADO

- CONTAS-E-SETORES-2712-1925 e RETOMA-VAGA de 27/12 não localizados integralmente. Sua precedência específica está [nao verificado].
- Modelo efetivamente configurado em produção, latência, disponibilidade da chave, pouso do copiloto e estado atual das vagas [nao verificado]. [nao verificado]
- Execução, notas, incidência dos contraexemplos e selos da futura construção [nao verificado].

**A medida do item (7) está verde e pode seguir independentemente das duas divergências.** .claude/skills/paradas-e-avais/SKILL.md:47-50.

## 27/12 20:36 · sessao 7a1b281c39b0 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 14 | proximo: corrigir o PRONTO e reconferir | onde: CLAUDE.md:29
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | QUEM E COMO verde | VEZ verde | Proibido verde | Pronto vermelho. [nao verificado]

**DIVERGENCIA**

- **Correção 4 — vermelho.** Fecha a exigência de provar o caso de origem, mas acrescenta “sem mexer [...] na folha” sem ressalva. Ronald permite empréstimo do módulo Folha e cobertura temporária de setor. A recusa absoluta restringiria o aval. Correção mínima: “sem mexer em usuários nem na folha, salvo, quanto à folha, empréstimo ou cobertura autorizados”. Conservar a data original de 27/12/2026. `x_1_aval.txt:4,8,10`, `x_7_texto_corrigido.txt:12`, `CLAUDE.md:29,46-49`.

**OBSERVACAO**

- **Correção 1 — verde.** A habilitação do ícone fica na fatia que ler posto real, precisamente como determina o corte vigente. `app/docs/CORTES.md:1668`.
- **Correção 2 — verde.** Uma volta, registrada no contrato antes da abertura, satisfaz o teto exigido. O sim do Ronald continua obrigatório. `CLAUDE.md:277-281`, `x_7_texto_corrigido.txt:6`. [nao verificado]
- **Correção 3 — verde.** Há fundamento escrito ainda mais direto: na própria ESCOPO-POR-BASE, Ronald determinou que a pergunta (2) “se registra e nao barra, porque e pedido meu de produto”. As novas fatias pertencem à mesma obra. Nenhuma palavra adicional dele é necessária para essa dispensa. `app/docs/CORTES.md:2381`, `x_1_aval.txt:1,5`.
- **Resposta à pergunta 2.** O corte literal vale como ordem nos seus limites. A regra geral de entrada permanece vigente, sem fórmula obrigatória de dispensa. Neste caso a exceção já está escrita no corte anterior da mesma obra. Convém citá-lo na fundamentação da correção 3. `CLAUDE.md:212-215,255-269`, `app/docs/CORTES.md:2381`.
- Permanecem integralmente as 12 observações da primeira conferência (`x_6_primeira_conferencia.md`, seção OBSERVACAO), conforme determinado no pedido.
- Antes do construtor, conferir o recibo válido da reconferência pelo escritor existente, quando exigível. `CLAUDE.md:238-241`.

**NAO VERIFICADO**

- Registro da CONTAS-E-SETORES-2712-1925 na cópia, desenho externo e recibo da reconferência [nao verificado].
- Medições efetivas de produção, entrega da 12/2026 e conclusão das quatro precedências [nao verificado].

## 27/12 20:36 · sessao 793de7089516 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: executar os quatro itens | onde: app/docs/CORTES.md:2241
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | EMENDA verde | Proibido verde | Pronto verde — app/docs/CORTES.md:1003; x_1_aval.txt:5-11

**DIVERGENCIA**

Nenhuma identificada. O corte autoriza expressamente as mudanças e delimita seu alcance, conforme CLAUDE.md:27-28 e app/docs/LEIS.md:140.

**OBSERVACAO**

1. **EMENDA:** permanece a reescrita integral a cada colheita da própria obra ou daquela que a trava. app/docs/CORTES.md:1003.
2. **Etapas 1 a 3:** corretas. Registro no ar desde 19:17, semana andando e primeira fatia do orquestrador em construção. A semana segura somente o pouso. app/docs/BACKLOG.md:3029; app/docs/CORTES.md:2241-2242.
3. **Etapas 4 e 5:** corretas. O brief das tarefas do Codex pode avançar agora. A construção espera nova palavra do Ronald. Recortes e mutantes vêm depois. app/docs/CORTES.md:2243-2244.
4. **Etapa 6:** correta. Referências 276 e 1,208 confirmadas. Preservar também o critério de zero passo parado com vaga livre. Os números julgam as três fatias juntas. app/docs/CORTES.md:917,2243.
5. **Dia:** usar 27/12 às 19:17 como origem fixa é coerente. Contar períodos de 24 horas, inclusive na virada do ano. A semana continua se faltarem voltas após sete dias. app/docs/BACKLOG.md:3029; app/docs/CORTES.md:2246.
6. **Volta:** contar o segundo campo TSV `voltou <rc>` mede retornos, inclusive malsucedidos. Exibir essa condição claramente. O portão continua exigindo 20 voltas efetivamente lançadas pelo registro e a conciliação da semana. x_5_volta_reg.txt:3,9-12; bin/tentativa.py:145-149; app/docs/CORTES.md:2246.
7. **Resultado:** interpretação correta. Usar todos os `r.rc` do universo existente (`*/r.rc`), antes do recorte dos cinco últimos. Basta um resultado posterior ao quadro com mais de 30 minutos de idade para disparar o aviso. N conta todos os posteriores. x_3_painel_de_hoje.txt:45-50; x_1_aval.txt:8.
8. **Trava:** quando existente, conservar obra, início, idade e último passo dela. Sem trava, omitir a linha inteira. app/docs/CORTES.md:1003; x_1_aval.txt:7.
9. **Vermelhos com causa:** preservar a linha, usando o registro como fonte após seu pouso. Os 42% são referência histórica. app/docs/CORTES.md:909; x_4_quadro_de_hoje.txt:16.
10. **CONTRATO-DE-INSTRUMENTO:** não exige novo contrato para esta alteração pontual de painel existente. A regra alcança instrumento novo e mudança de hook, wrapper, cron ou regra de pista. .claude/skills/fila-e-dossie/SKILL.md:36; app/docs/PISTA.md:174-180.
11. **INSTRUMENTO-SO-COM-EFEITO:** não acrescenta rito de pouso ao painel externo. O efeito real pedido pelo próprio corte continua devido: Ronald ver as seis etapas no NOC. .claude/skills/raias-e-pouso/SKILL.md:68-72; x_1_aval.txt:9-11.
12. **Ensaio e Proibido:** passos compatíveis. Evidenciar primeiro a ausência do aviso no painel antigo, depois executar os casos previstos em memória. Registrar a prova e a reversão disponível. CLAUDE.md:20-21; x_1_aval.txt:9-11.

**NAO VERIFICADO**

- A medição original da janela de 16/12, 18:09–19:48, e o contrato completo `contrato_orq2/r.md`. [nao verificado]
- Conteúdo atual da `pedidas.tsv`, efeito real do registro, trava vigente e primeira linha atual do PROXIMO.md. [nao verificado]
- Funcionamento do painel após a alteração e aceite visual do Ronald, ainda por realizar. [nao verificado]

## 27/12 19:48 · sessao 9140f1bca9a2 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e executar provas na VM | onde: bin/acorda.py:483

**Cura implementada na cópia**, nos sete arquivos autorizados.

- Reserva durável, identidade exclusiva e recuperação pelo registro de tentativas. `bin/acorda.py:253-329`
- Continuidade da lease após queda da ACORDA. `bin/acorda.py:406-480`
- Consumo persistente do verde e publicação da evidência do vermelho para a espera. `bin/rc_sem_colher.py:450`
- B18 entregue com diagnóstico único da linha ilegível e reconhecimento da colheita V6. `bin/acorda.py:483`, `bin/tests/test_acorda.sh:1169`

### Provas locais

| Ensaio | Resultado observado |
|---|---|
| B01–B18 e três complementos | 21/21 passaram |
| Juiz da espera | 7/7 passaram |
| Colheita | 21/21 passaram |
| C15 atualizado | Passou | [nao verificado]
| Defeitos plantados | 24/24 deram RED |

Registros dos ensaios em `/tmp/tmp.niazhM5iZr/orq_casos_entrega.log:1`, `orq_juiz_entrega.log:1`, `orq_colher_entrega.log:1` e `mutantes_orq_entrega.log:1`.

B13 e B14 falharam sobre a base porque a volta não abria pelo registro. `red_base_B13.log`, `red_base_B14.log`, últimas linhas.

### Mutantes

Os 20 defeitos exigidos foram exercitados conforme abaixo.

| Nº | Regra retirada | Caso |
|---|---|---|
| 1 | Exclusão entre despachantes | B01 |
| 2–4 | Reserva anterior ao GO, recuperação após 180 s e exclusão do lançador atrasado | B02–B03 |
| 5–7 | Identidade do passo, SHA e existência de abertura | B04 |
| 8–10 | Unidade viva, fechamento único e integridade global do registro | B05, B06, B18 |
| 11–13 | Código original, continuidade da lease e consulta ao ID remoto | B07, B03, B08 |
| 14–15 | Admissão e preservação do 75 | B09–B10 |
| 16–17 | Consumo idempotente e bloqueio do sucessor | B11–B12 |
| 18–20 | Espera pelo veredito, pausa, geração e SHA | B13–B17 |

Os mutantes adicionais atingiram a troca de PROXIMO após consumo, a colheita de plano utilizável e o censo C15. `bin/tests/test_acorda.sh:1119`, `bin/tests/test_colher_rc.sh:606`, `bin/tests/test_tentativa.sh:123`

**Economia observada nos ensaios:** zero despachos duplicados, um sucessor no verde e acordada com evidência no vermelho. `bin/tests/test_acorda.sh:996`, `bin/tests/test_acorda.sh:1189`

### Portões pendentes

- A prova da lease e do repasse de geração e SHA usou um dublê do systemd. Unidade real [nao verificado].
- Os selos legados completos que criam commits nas fixtures ficaram pendentes pela vedação expressa a `git commit`. `bin/tests/test_acorda.sh:69`, `bin/tests/test_rc_sem_colher.sh:113`, `bin/tests/test_suite_rota_pista.sh:159`
- Suite inteira, bateria de host, verificador, `APROVA-DIFF`, semana de 20 voltas e economia em produção [nao verificado]. [nao verificado]

A certificação permanece com o Code e o opus verificador, conforme o rito contratado.

## 27/12 19:33 · sessao 384470ea9ff9 · CENTRAL-DE-ACAO-LISTA-F4 · leitura · origem=Code

RESUMO: achado | proximo: construir a F4 sobre a main, com os avisos por pessoa, a reconstrução integral e a leitura da tabela | onde: app/chamados/services/lista_resolver_lavrada.py:217

# CENTRAL-DE-ACAO-LISTA-F4

## Parecer de entrada

A tabela da F2 comporta a F4 sem migration. Já existem as identidades dos casos, os avisos por pessoa, os três estados das ocorrências e a linha de controle da publicação. A baixa pode usar os identificadores dos avisos encontrados na própria fotografia. `app/chamados/models.py:5625–5812`

Há três condições técnicas importantes.

1. As decisões feitas pelo calendário da gaveta atravessam também portas de `ponto/`. É possível aproveitar as transações e os sinais dessas portas com código em `chamados/`, mediante provas específicas dos ramos reais. `app/ponto/views.py:3580–3685`, `app/ponto/portas/celula.py:1726–1737`, `app/chamados/signals.py:279–291`
2. Uma falha simultânea da emissão e de todos os sinais persistentes deixa uma limitação de observabilidade entre processos. O item (6) do x_2 prevê a recuperação desse caso pela comparação. Na F4, a volta integral exerce essa recuperação, e a conta que realizou a decisão recebe a indicação imediata de leitura viva. `app/docs/CORTES.md:2500`, `app/core/observ.py:52–84`
3. A volta integral deve deixar de atualizar as linhas invariantes e agregar os diagnósticos repetitivos antes de entrar na grade. `app/chamados/services/lista_resolver_lavrada.py:156–215`, `app/chamados/services/materializacao.py:597–605`

O aval x_1 emenda os portões ainda registrados em `app/docs/BACKLOG.md:3061–3062`. A F4 tem vez própria, com a F2 em produção, conforme o dado fornecido. O registro do aval de 18:00 na árvore atual está [nao verificado].

Foram conferidas as regras de origem, leitor, escritor único, escopo literal, prova anterior ao código, mão única e papéis do Codex e do opus. `CLAUDE.md:8–63,163–177,203–207,327–334`, `.claude/skills/cura-e-selos/SKILL.md:11–54`, `.claude/skills/fila-e-dossie/SKILL.md:31–36`

A cópia disponível contém os arquivos da árvore, sem o diretório Git. Identidade do HEAD, estado dos diffs em outras cópias e execução de testes estão [nao verificado]. [nao verificado]

---

# PARTE A — CENSO

## 1. A tela de hoje

A entrada é `pagina`, que recebe o relógio, determina o período, lê a disponibilidade da HE, monta a fila, escolhe uma linha por pessoa, pagina e completa a apresentação. `app/chamados/views_resolver.py:242–302`

### Fonte de cada elemento

| Elemento | Função atual | Resposta pela tabela |
|---|---|---|
| Universo dos casos | `montar_casos`, `fila` | `tipo`, `chamado_id`, `colaborador_id`, `verbo`, `lado`, `motivo`, `folha_paga`. `app/chamados/services/resolver.py:128–177` |
| Pilulas Resolver e Cobrar | `_quadros` | Contagem de casos por `lado`, excluindo `folha_paga`. `app/chamados/views_resolver.py:196–238` |
| Pilulas de motivo | `por_motivo`, `_quadros` | Contagem de `motivo` no lado escolhido. Motivo ativo permanece disponível mesmo zerado. `app/chamados/services/resolver.py:199–201`, `app/chamados/views_resolver.py:202–238` |
| Folha já entregue | `fila`, `_quadros` | `folha_paga=True`, por lado, dentro do recorte. `app/chamados/services/resolver.py:168–177`, `app/chamados/views_resolver.py:228–235` |
| Empresa | `no_recorte` | `empresa_id`. `app/chamados/services/resolver.py:95–99` |
| Praça e posto | `locais_selecionados`, `no_recorte` | `praca_id`, `posto_id`. Catálogo visível permite conservar uma seleção legítima sem casos. `app/chamados/services/resolver.py:107–125` |
| Busca | `filtro.aplicar` | `colaborador_id` unido ao cadastro atual para nome e CPF. `app/core/filtro.py:159–205` |
| Período automático | `_leitura_get` | Consulta à janela atual das empresas e filtro de `dia`. `app/chamados/views_resolver.py:65–81` |
| Ver todos | `_leitura_get`, endereço gerado por `pagina` | Retira os limites de `dia`, incluindo casos sem dia. `app/chamados/views_resolver.py:65–81,278–280` |
| Ordem dos casos | `_antiguidade` | `dia` ou `abertura`; no empate, chamado antes da HE e PK do chamado. `app/chamados/services/resolver.py:180–184` |
| Ordem das pessoas | `ordem_pessoa`, `por_pessoa` | Dia ou abertura do caso principal, nome atual, PK da pessoa. `app/chamados/services/resolver.py:185–197` |
| Outros casos | `por_pessoa` | Quantidade de casos do quadro e motivo escolhidos, além do principal. `app/chamados/services/resolver.py:189–197` |
| Total de pessoas | `pagina` | Pessoas distintas após os filtros e a seleção de lado e motivo. `app/chamados/views_resolver.py:253,291` |
| Próxima e Anterior | `_marco`, `_vistas`, `pagina` | Conjunto assinado das pessoas vistas, lotes de 50, recuo pela ordem corrente. `app/chamados/views_resolver.py:86–107,253–267` |
| Contados enviados à gaveta | `_contados`, `_diferenca` | Identidades dos casos vivos do recorte da pessoa, incluindo os dois lados. `app/chamados/views_resolver.py:124–137,281–287` |

Campos da fotografia confirmados em `app/chamados/models.py:5625–5653`. A chave material do chamado e a da HE têm restrições próprias de unicidade. `app/chamados/models.py:5656–5660`

### Colunas de apresentação

| Coluna | Autoridade |
|---|---|
| Colaborador | Cadastro atual pela referência `colaborador_id`. `app/chamados/services/resolver.py:185–186` |
| Posto e praça | Referências conservadas na fotografia, com nomes lidos do cadastro. `app/chamados/services/lista_resolver_lavrada.py:99–105` |
| Supervisor | `donos_dos_postos`, resolvido em lote para a página. `app/chamados/services/resolver.py:246–251` |
| Motivo | Campo `motivo`. `app/chamados/models.py:5636` |
| O que falta | `frase_calculada` ou referência do ramo residual de `frase_origem` e `frase_ausencia_id`. `app/chamados/services/resolver_caso.py:152–182,395–461` |
| Resposta | `resposta_pergunta_id` e `resposta_em`; texto pela leitura composta da pergunta. `app/chamados/services/resolver.py:209–243` |
| Dia | `dia`; Pedido conserva sua abertura como dia mostrado. `app/chamados/services/resolver.py:85–92` |
| Esperando há | Calculado no GET com o relógio local. HE usa o dia; chamado usa abertura; caso Resolver não-Pedido com resposta usa `resposta_em`. `app/chamados/services/resolver.py:246–258` |
| Folha | `competencia_mes`, `competencia_ano`, apresentados no formato MM/AAAA. `app/chamados/services/resolver.py:259–263` |
| Chegou e viu | `pergunta_exibida_id`, consultando o estado do aparelho na origem. Só aparece em Cobrar. `app/chamados/services/pergunta_no_aparelho.py:59–87`, `app/templates/chamados/resolver.html:75–107` |

**Decisão técnica D-1.** Criar o leitor da fotografia em `chamados/services/`, adaptando seus campos à representação que a Resolver já utiliza. Reaproveitar seleção de locais, filtros, agrupamento, ordem, pilulas e paginação existentes. Com 7.739 linhas e leitura integral medida em 0,10 s no x_1, a primeira implementação dispensa uma segunda formulação SQL dos mesmos predicados. `app/chamados/services/resolver.py:95–125,168–201`

A apresentação preparada aplica-se somente à lista. A gaveta continua conferindo os fatos vivos pela porta `pessoa`. `app/chamados/views_resolver.py:304–370`

### Chave visual da HE

A fotografia admite duas HE legítimas da mesma pessoa e dia, em empresas ou competências distintas. A chave visual atual `he<dia>` colapsa essas identidades no dicionário de contados. Isso é o saldo da F2 mencionado no x_7. `app/chamados/services/resolver.py:64–82,284`, `app/chamados/tests/test_reconstruir_lista_resolver.py:491–510`

**D-2.** Usar a chave composta da F2 nas contagens e na diferença da lista. Conservar a navegação visual do calendário e a interpretação dos endereços antigos pelo leitor existente. Provar que duas linhas HE materiais não se fundem na contagem. `app/chamados/services/lista_resolver_lavrada.py:126–130`, `app/chamados/services/resolver_he.py:44–75`

---

## 2. Quem mais lê

| Leitor | Função que continua viva |
|---|---|
| Gaveta Resolver | `da_pessoa`, calendário, apresentação dos atos e `_diferenca`. `app/chamados/services/resolver.py:266–296`, `app/chamados/views_resolver.py:128–137,304–370` |
| Central | Universo e partição de verbos, inclusive categorias além da Resolver. `app/chamados/services/painel.py:135–153,198–235` |
| Badge navbar | Placar lavrado próprio e leitura viva nos casos previstos pelo leitor. `app/core/context_processors.py:59–118` |
| Placar JSON | Contagens da Central. `app/chamados/views.py:936–973` |
| Cobrar | Partição viva e envio pelas portas atuais. `app/chamados/views_cobrar.py:77–85` |
| Copiloto | Universo de chamados vivos e partição de verbos. `app/api/views_mensageria.py:403–408,465–466,1153–1168` |
| Ficha da pessoa | Chamados e seus estados atuais. `app/colaboradores/services/ficha.py:108,155` |
| Relatórios de HE | Retrato e decisões vigentes. `app/relatorios/views.py:33–52` |
| Folha | Decisão HE e autoridades da competência. `app/folha/porta_export.py:711–720`, `app/folha/export.py:1116–1137` |
| Escritor F2 | `fonte_lista_resolver` e partição global. `app/chamados/services/lista_resolver_lavrada.py:82–95` |
| Testes de autoridade | Partição, dia, resposta, competência e apresentação. `app/chamados/tests/test_resolver_lista_autoridades.py:132–235,534–711` |

`creditos_perguntas` depende do universo de chamados vivos para atribuir o crédito ao destino ou ao pai. Alterar sua entrada global indiscriminadamente pode modificar a resposta dos vários consumidores. `app/chamados/services/raiox.py:72–87`

**D-3.** A escolha da fonte preparada fica na entrada da lista Resolver. O leitor `resolver.fila` continua disponível para leitura viva e comparação. A fonte do escritor mantém a semântica global, expressamente cobrada pelo teste de crédito. `app/chamados/tests/test_lista_resolver_lavrada.py:274–292`

---

## 3. HE medida ou não

A entrada atual `_pendencia_de_he` aplica a permissão de ver folha ou autorizar HE. `app/chamados/views.py:846–858`

O leitor existente `pendentes_na_central` percorre as empresas e suas competências elegíveis, lê os retratos e cruza os dias com as decisões vigentes. `app/ponto/services/gestao_he.py:459–527`

Por empresa, há a competência corrente e, quando elegível, a anterior. Cada recorte consulta seu retrato por `ler`; quando há pessoas no retrato, consulta também os estados das decisões. `app/ponto/services/he_pendente_lavrado.py:313–346`, `app/ponto/services/gestao_he.py:475–493`

O x_1 informa 0,64 s para o resumo completo das empresas. O custo individual por empresa e competência está [nao verificado].

O tratamento da tela distingue:

- HE ausente, com indicação **não medida**.
- Parte medida, com o número identificado como **parcial**.
- Período sem recorte.
- HE indisponível para a conta sem permissão.
- HE medida, incluindo o zero efetivamente medido.

`app/chamados/views_resolver.py:140–238`

**D-4.** Conservar `_pendencia_de_he` e `_medicao_he` na abertura da lista preparada. Retirar as linhas HE da conta sem permissão antes de calcular qualquer contador ou página. `app/chamados/views.py:846–858`, `app/chamados/views_resolver.py:140–173`

Para o retrato que aparece depois da fotografia:

1. Consultar `ler` e o seu carimbo por recorte.
2. Se o recorte estiver ausente, aplicar a indicação atual de indisponibilidade.
3. Se o retrato tiver surgido ou sido relavrado depois da reconstrução integral, substituir as linhas HE desse recorte pela leitura da autoridade existente.
4. Aplicar o recorte de empresa, competência, dia e limite antes dos contadores.
5. Se a substituição coerente falhar, usar a leitura viva para o pedido inteiro.

`app/ponto/services/he_pendente_lavrado.py:238–258,287–346`, `app/chamados/services/resolver.py:64–82`, `app/chamados/views_resolver.py:140–173`

O carimbo serve aqui para reconhecer uma fotografia de HE mais recente. A baixa dos avisos tem critério próprio por identidade, estabelecido no item A6.

---

## 4. A decisão

### Portas dos atos

| Ato oferecido na Resolver | Porta atual | Lugar do aviso |
|---|---|---|
| Validar, corrigir hora, recusar resposta | `decidir` → `processar_post_fio` → `acoes_disputa` | Dentro do atomic da decisão ou da escrita composta efetiva. `app/chamados/views_resolver.py:393–423`, `app/chamados/services/fio.py:927–1090`, `app/chamados/services/acoes_disputa.py:19–113,368` |
| GPS aceitar, advertir, recusar | `processar_post_fio` → `acoes_chamado` | Atomic da decisão Resolver, após a alteração efetiva. `app/chamados/services/fio.py:901–924`, `app/chamados/services/acoes_chamado.py:221–341` |
| Responder, encerrar ou reabrir permitido | Porta do fio | Avisar se alterar existência ou classificação do caso. `app/chamados/services/fio.py:1114–1169`, `app/chamados/models.py:315–350` |
| Aprovar exceção de batida | `_aprovar_excecao` | Atomic já existente, com a guarda do contexto visto. `app/chamados/views_resolver.py:373–423` |
| HE autorizar e dar ciência | `resolver_he.decidir` → `ponto.portas.he.decidir_he` | Após sucesso da porta e antes de sair do atomic de `chamados/`. `app/chamados/services/resolver_he.py:140–165` |
| HE coletiva | `resolver_he.decidir` → `recusar_em_lote` | Em cada atomic de dia bem-sucedido. A parcialidade do lote já é parte do contrato. `app/chamados/services/resolver_he.py:91–135` |
| Recusar proposta de escala | Porta do fio e propositor | Ato 33 admissível por pessoa. A oferta da gaveta muda mesmo quando os campos da lista permanecem iguais. `app/chamados/services/fio.py:879–892`, `app/escala/services/propositor.py:693–741` |
| Aplicar proposta | Porta do fio e vínculo | Identidades realmente alteradas, na transação do fato. `app/chamados/services/fio.py:879–892`, `app/colaboradores/services/vinculo.py:478` |
| Aprovar ou rejeitar ausência | URLs diretas de `ponto/` | Escrita efetiva da ausência, alcançada pelo sinal síncrono circunscrito ao ato Resolver. `app/chamados/services/resolver_caso.py:252–256`, `app/ponto/views.py:2777–2846,2885–2928` |
| Aceitar folga coletiva | `detalhe_local` → `aceitar_sugestao` | Alteração do template e transições de chamados, nas respectivas transações. `app/chamados/views.py:458–464`, `app/chamados/services/limbo_folgas.py:66–104` |
| Corroborar régua e realocar | `detalhe_local` | Trecho transacional em `chamados/` que chama a autoridade existente e emite para os atingidos. `app/chamados/views.py:465–486`, `app/colaboradores/services/vinculo.py:1156–1188` |
| Resolver dia, inclusive coletivo | `veredito_celula_view` | Escritores efetivos de batida, ausência, célula e perguntas, por transação de dia. `app/ponto/views.py:3580–3685`, `app/ponto/services/veredito_celula.py:494–681` |
| Resolver horário pelo calendário | `resolver_horario` | Portas de validação, justificativa e materialização efetivamente percorridas. `app/ponto/services/veredito_celula.py:261–376` |
| Flip, retratar e desfazer retratação | Views de batida | Escrita de administração em `anotar`, que usa atomic e salva somente alteração efetiva. `app/ponto/views.py:3493–3533`, `app/ponto/registro_batida.py:337–430` |
| Confirmar e desfazer troca | Portas de troca e permuta | Trilha obrigatória da permuta, com as duas pessoas no mesmo atomic. `app/ponto/views_troca_de_plantao.py:92–132`, `app/ponto/portas/celula.py:1380–1399,1459–1476` |
| Cobrar dia | Porta de cobrança do dia | Emissão efetiva de pergunta/chamado. `app/chamados/views_cobrar.py:340–365`, `app/chamados/services/cobrar_dia.py:16–70` |
| Cobrar chamado ou nota pura | Porta de cobrança e nota | Aviso quando houver mudança de fato, classificação ou referência; nota pura conserva a fotografia. `app/chamados/views_cobrar.py:24–64`, `app/chamados/services/nota.py:75–123` |

A gaveta oferece reautorizar HE anteriormente recusada. Uma revogação de HE independente pela própria Resolver está [nao verificado]. A porta externa de revogação consta de `app/ponto/portas/he.py:461–540`.

### Decisões feitas em rotas externas

O calendário, a troca e algumas ausências aparecem dentro da gaveta, mas seus POSTs usam rotas próprias. Os envios são centralizados pelo JavaScript da Resolver. `app/templates/chamados/partials/_resolver_pessoa.html:152–160`, `app/templates/chamados/partials/_js_resolver.html:608–648,756–806`

**D-5.** Aproveitar o contexto de requisição já instalado pela middleware, identificando tecnicamente os POSTs originados na Resolver. O marcador serve exclusivamente para selecionar a emissão de avisos. As permissões e guardas continuam nas portas reais. `app/core/middleware.py:57–83`, `app/core/observ.py:17–18`

O produtor em `chamados/` pode receber o alcance nos sinais síncronos dos escritores efetivos:

- Batida alterada por administrador, ausência e justificativa.
- `EventoCelula` criado dentro do atomic do julgamento.
- Chamado e pergunta nas respectivas portas, inclusive as escritas compostas.
- Trilha obrigatória da permuta, que contém os dois envolvidos.
- Alteração do template, expandindo os vínculos atingidos para avisos de pessoa.

`app/ponto/registro_batida.py:354–395`, `app/ponto/services/ausencia.py:1325–1331`, `app/ponto/services/justificativa.py:166,446,552,791`, `app/ponto/portas/celula.py:1726–1737,1380–1399`, `app/chamados/models.py:5303–5364`, `app/escala/services/cadastro_tipo.py:388–449`

Receivers precisam sair imediatamente quando não houver ato administrativo da Resolver. O registro de batida de chão permanece com zero gravação de aviso adicional. A ordem dos receivers existentes permanece sob o selo de origem. `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:78–109`

Há uma razão para evitar envolver genericamente toda view de `ponto/` num atomic exterior. O veredito coletivo confirma dias individualmente e reconcilia posteriormente. A troca entrega a propriedade dos anexos ao callback de commit de sua transação. Alterar a fronteira de commit pode modificar essas duas respostas. `app/ponto/views.py:3627–3685`, `app/ponto/services/troca_de_plantao.py:123–156`

A cobertura pelos sinais deve ser demonstrada pelos REDs das portas reais. Eventual ramo em que o fato seja gravado sem nenhuma dessas entradas precisa ser tratado no escritor já existente de `chamados/`, se houver. A completude experimental dessa cobertura está [nao verificado].

### Falha do aviso

O aviso entra em savepoint próprio. A falha desfaz apenas esse trecho. O produtor registra a causa e tenta gravar um sinal persistente, conforme detalhado no A14. O fato decidido permanece confirmado. `app/core/observ.py:129–145`, `app/chamados/models.py:5758–5802`

### Atos de fora da Resolver

A matriz x_6 continua sendo o censo da F3. Nesta F4, resposta do colaborador, batida de chão, alterações externas de cadastro, retrato, entrega da folha, ausência, alterações de competência, relatórios, decisões da Central e do copiloto entram pela reconstrução periódica. São fontes já existentes da montagem integral. `app/chamados/services/lista_resolver_lavrada.py:82–95`, `app/chamados/services/resolver.py:128–165`

A cobertura completa dos 41 atos pela F3 permanece [nao verificado].

---

## 5. Aviso pendente

O aviso é da pessoa inteira. Recusar uma pergunta pode trocar o lado do caso, eliminar esse caso, ou deixar outro caso da mesma pessoa como principal. Créditos também podem alcançar pai e destino. `app/chamados/services/raiox.py:72–87`, `app/chamados/services/lista_resolver_lavrada.py:51–79`

**D-6.** Na abertura da lista:

1. Ler os avisos pendentes visíveis na fotografia do pedido.
2. Reunir pessoas distintas e fechar os vínculos necessários.
3. Excluir as linhas antigas desses alcances.
4. Reler os casos atuais dessas pessoas em lote, incluindo os entregues.
5. Unir os demais casos da fotografia aos casos relidos.
6. Só então calcular filtros, pilulas, principais, Outros casos e páginas.

`app/chamados/services/lista_resolver_lavrada.py:51–95`, `app/chamados/services/resolver.py:128–201`

Essa sobreposição é uma leitura. A gravação da fotografia continua no escritor único, chamado pelo processo dedicado da reconstrução a cada dez minutos. `app/core/portas.py:249–2

[truncado em 20000 de 88774 caracteres]

_7633 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
