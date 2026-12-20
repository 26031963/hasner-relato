# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 03:07** · publicado em **20/12/2026 03:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 03:07 · sessao 456cfa2aa1fa · ROTULO-APLICADA-SEM-BATIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: completar a correcao de B2 para perguntas encerradas pela tranca | onde: app/chamados/services/explicador.py:102

## Achados

### B1 — BLOQUEIA — A contradição da pergunta trancada permanece

O resumo pode dizer «Tudo resolvido: 1 sem prova de batida desta resposta», enquanto o detalhe manda aguardar a resposta do colaborador. `app/chamados/services/desenlace.py:67-91`, `app/templates/chamados/partials/modal_fio.html:480-483`.

**Contraexemplo concreto:**

- Uma disputa contém uma pergunta muda, sem validação e sem materialização. A competência é trancada. O teste existente comprova que a pergunta deixa de ser viva e que a disputa pode fechar, sem receber carimbo. `app/chamados/tests/test_c7_red_minimos.py:110-118,353-368`.
- A propriedade `estado` continua retornando `PENDENTE`. O explicador produz `sem_resposta`, com motivo vazio. `app/chamados/models.py:3713-3722`, `app/chamados/services/explicador.py:100-105`.
- O desenlace contabiliza esse item como sem prova **desta resposta**, embora nenhuma resposta exista. O modal mostra «Aguardando o COLABORADOR responder», sem explicar a tranca. `app/chamados/services/desenlace.py:70-89`, `app/templates/chamados/partials/modal_fio.html:482-483`.

O caminho é alcançável durante o encerramento assíncrono de competências grandes, pois a tranca precede o processamento dos chamados. `app/ponto/services/fechamento.py:1778-1800`, `app/chamados/services/competencia_trancada.py:305-332`.

É a parte restante de B2 do laudo anterior. A ocorrência atual em produção está [nao verificado].

### F1 — FILA — O motivo genérico ainda perde a natureza da escolha

Uma confirmação de presença respondida regularmente com «Confirma» aparece como «Encerrada: encerrada sem prova de batida desta resposta». A frase é literalmente verdadeira, mas deixa de informar que aquela pergunta foi concebida para resolver sem plantar ponto. `app/chamados/catalogo/perguntas.py:87-97`, `app/chamados/services/materializacao.py:1866-1885`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:267-282`.

A implementação cumpre D1 do brief. Resta uma melhoria semântica de apresentação. `x_3_brief.md`, `app/chamados/services/explicador.py:125-128`.

### F2 — FILA — Repetição dos detalhes entre cartões da mesma disputa

Contraexemplo concreto. Uma disputa D tem um chamado-container A e uma pergunta resolvida sem prova cujo destino é B. Ambos os cartões elegem D, recebem a mesma explicação e renderizam o mesmo item encerrado. `app/chamados/services/fio.py:161-182,319-349,558-573`, `app/templates/chamados/partials/modal_fio.html:69,477-489`.

A explicação por disputa já era compartilhada entre cartões. A volta amplia a quantidade de itens visíveis nessa apresentação existente. A repetição não constitui duplicação de perguntas no banco. `app/chamados/services/fio.py:319-322,561-573`.

## 1. Ramos verdadeiros do juiz

| Ramo | Prova de batida viva | Fundamento |
|---|---|---|
| `slot` | Sim | Colaborador, tipo, janela e ausência de retratação. `app/chamados/juizes.py:241-253,887-890` |
| `slot_vinculada` | Sim | Batida vinculada à pergunta, viva e na janela. `app/chamados/juizes.py:256-287,816-821` |
| `lampada_espelho` | Sim | Batidas vinculadas e vivas correspondentes às luzes dos marcos. `app/chamados/juizes.py:816-842` |
| `escolha_carimbo` | Dispensada | Testemunha é o carimbo. `app/chamados/juizes.py:803-806` |
| `via_identidade_ou_sem_dia` | Indeterminada | Retorna a via antes de procurar batida. `app/chamados/juizes.py:776-789` |
| `via_fora_da_janela` | Indeterminada | Testemunha é a via. `app/chamados/juizes.py:790-791` |
| `via_lei_sem_acusacao_ou_indisponivel` | Indeterminada | Testemunha é a via após consultar a lei. `app/chamados/juizes.py:792-802` |
| `destino_encerrado` | Indeterminada | Testemunha é o chamado-destino. `app/chamados/juizes.py:859-871` |
| `turno_saida` | Completude do turno | Existe saída que fecha o turno, sem identificação de batida desta resposta. `app/chamados/juizes.py:437-461,893-894` |
| `retratacao_com_trilha` | Indeterminada | Testemunha é o ato de auditoria. `app/chamados/juizes.py:294-305,744-748` |

**Classificação aprovada.** `RAMOS_COM_BATIDA` contém os três ramos que identificam batidas vivas. Os quatro retornos indiretos por `_materializacao_por_retratacao` também foram contemplados. `app/chamados/juizes.py:752,812,872,891,895`.

O alcance dessa prova merece precisão. `slot` admite reaproveitamento de uma batida sem vínculo de origem com a pergunta. `slot_vinculada` identifica o vínculo e a janela temporal. `app/chamados/juizes.py:241-287`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:100-108`.

## 2. Censo dos leitores

| Leitor | Consumo |
|---|---|
| Explicador | Veredito, ramo e estados de recusa. `app/chamados/services/explicador.py:122-137` |
| Desenlace | `prova_batida`, `gravou` e `estado`. `app/chamados/services/desenlace.py:67-92` |
| Fio | Testemunha, guarda de validação, explicação e desenlace. `app/chamados/services/fio.py:362-386,558-599,661-667` |
| Materializador | Estados de paridade, competência, aplicabilidade e espera. `app/chamados/services/materializacao.py:360-377,830-838` |
| Calendário | `aplicavel` e `ja_satisfeita`. `app/colaboradores/services/calendario.py:126-133` |
| Template | Frase, badges e itens da explicação. `app/templates/chamados/partials/modal_fio.html:118-121,237-281,477-489` |
| JS da Central | Recebe o HTML renderizado e o insere no painel. `app/templates/chamados/painel_gestao.html:556-564` |

Nenhum desses consumidores depende do antigo literal `aplicada` ou compara a frase do resumo. As comparações com `aplicada` encontradas pertencem a outras operações. `app/core/intake_conversa.py:18`, `app/core/views_ia.py:892`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:191,263,275`.

Consumidores externos por API, e-mail ou aplicativos [nao verificado].

## 3. Matriz do resumo

Considerando chamado vivo, C7 favorável e ausência da precedência de filhos vivos. `app/chamados/services/desenlace.py:48-63`.

| Combinação | Frase resultante | Referência |
|---|---|---|
| Tudo com prova | Tudo validado e gravado. | `app/chamados/services/desenlace.py:91-93` |
| Misto | Tudo resolvido: N com batida no espelho e M sem prova de batida desta resposta (motivo por pergunta abaixo). | `app/chamados/services/desenlace.py:85-90` |
| Somente outra via | Tudo resolvido: M sem prova de batida desta resposta (motivo por pergunta abaixo). | `app/chamados/services/desenlace.py:70-71,85-90` |
| Recusa | Tudo resolvido, mas N pergunta(s) SEM gravar ponto: N encerrada(s) pela recusa da porta (o fato de chao prevaleceu). | `app/chamados/services/desenlace.py:72-84` |
| Validada sem gravar | Tudo resolvido, mas N pergunta(s) SEM gravar ponto: N validada(s) e NAO gravada(s) (motivo por pergunta abaixo). | `app/chamados/services/desenlace.py:72-84` |
| Recusa ou falha mais itens sem prova | Acrescenta a contagem sem prova, excluindo os itens já contados por `gravou=False`. | `app/chamados/services/desenlace.py:68-81` |
| Sem itens | Nenhuma pergunta nesta disputa. | `app/chamados/services/desenlace.py:91-93` |
| Escolha confirmada | Tudo resolvido: 1 sem prova de batida desta resposta (motivo por pergunta abaixo). | `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:267-276` |

## 4. Escolha e confirmação

A nova frase é verdadeira para uma escolha legítima. O juiz exige o carimbo e o escritor resolve deliberadamente sem criar ou remover batida. A testemunha de aplicação ordinária retorna `None` para escolha. `app/chamados/juizes.py:803-806`, `app/chamados/services/materializacao.py:972-976,1866-1885`.

O problema restante de linguagem corresponde ao achado F1.

## 5. Custo

| Consulta na fixture do selo | Antes | Depois |
|---|---:|---:|
| Carga compartilhada da disputa | 3 | 3 |
| Pergunta data/hora com prova pelo slot | 2 | 2 |
| Escolha carimbada | 0 | 0 |
| Total | 5 | 5 |

Referências da decomposição. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:184-198`, `app/chamados/services/explicador.py:169-188`.

O booleano anterior já executava o juiz detalhado. O explicador aproveita o retorno da mesma chamada. **Delta estático por pergunta igual a zero.** `app/chamados/juizes.py:738-741`, `app/chamados/services/explicador.py:122-124`.

O selo do modal mede SQL, com teto de 1238 consultas. As novas condições do template consultam dicionários já produzidos. O teto permanece justificado para esta alteração. O tamanho do HTML aumenta conforme os itens exibidos. `app/chamados/tests/test_selo_teto_modal.py:81-97,155-163,187`, `app/templates/chamados/partials/modal_fio.html:480-489`.

Medição individual de todos os ramos, SQL do modal antes/depois e tamanho em bytes [nao verificado].

## 6. RED, mutantes e testes alterados [nao verificado]

O placar fornecido registra controle com 130 testes verdes, RED com 13 falhas e os oito mutantes mortos. `x_4_placar.txt:1-10`. [nao verificado]

| Mutante | Falhas | Mordida correspondente ao mecanismo |
|---|---:|---|
| M1 | 10 | Célula absolvida passa indevidamente a contar como prova. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:110-118` |
| M2 | 9 | Suprime o grupo sem prova. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:120-127` |
| M3 | 2 | Duplica a contagem de recusa e validada sem gravar. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:151-172` |
| M4 | 6 | Carimbo volta a afirmar aplicação. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:200-204` |
| M5 | 9 | Nega batida comprovadamente preservada após retratação do motivo. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:206-230` |
| M6 | 4 | Esconde célula absolvida, recusa, item legado e escolha. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:232-282` |
| M7 | 1 | Retira a prova específica da lâmpada. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:284-299` |
| M8 | 1 | Volta a afirmar gravação em disputa vazia. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:301-305` |

Os nomes das falhas correspondem aos mecanismos esperados. O RED apresentado também contém as mordidas específicas da volta 2. A asserção exata de cada falha e a composição efetivamente aplicada de cada patch mutante estão [nao verificado]. [nao verificado]

O RED geral é compatível com a retirada do delta da volta 2. A falha específica da mudança `aplicada` para `carimbada` está registrada em M4, ausente da lista do RED geral. A reversão integral de x_8 nesse RED está [nao verificado]. `x_4_placar.txt:2,6`. [nao verificado]

**Testes alterados** [nao verificado]

- As duas ordens de validação continuam exigindo batidas reais, horários, vínculos, carimbos e idempotência. `app/chamados/tests/test_bug_par_projetado.py:108-117,1150-1173`.
- O teste do passivo conserva a exigência de ausência de plantio indevido e igualdade da fotografia. `app/chamados/tests/test_bug_par_projetado.py:1208-1220`.
- O dublê positivo exige explicitamente `prova_batida=True` e existe a contraparte legada sem prova. `app/chamados/tests/test_bug_par_projetado.py:310-313`, `app/chamados/tests/test_desenlace.py:40-45`.
- As asserções de cinco consultas, retratação, recusa e prova positiva permanecem presentes. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:129-204`.

Não há enfraquecimento identificado nas asserções alteradas de x_8. O restante de B2 continua sem mordida específica nos testes novos. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:206-305`.

## 7. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | Nenhum identificado. O explicador consulta a autoridade existente. `app/chamados/services/explicador.py:98,122-124` |
| Derivação paralela | Nenhuma nova identificada. A constante classifica o ramo retornado. `app/chamados/juizes.py:752` |
| Import circular | Importação local à função. `app/chamados/services/explicador.py:96-98` |
| Consulta por pergunta no render | Nenhuma introduzida pelo delta. `app/templates/chamados/partials/modal_fio.html:480-489` |
| Selo sem mordida | Oito mutantes mortos no placar. Falta o caso restante de B2. `x_4_placar.txt:3-10` |
| Órfão | `prova_batida` possui produtor e dois leitores. `app/chamados/services/explicador.py:126`, `app/chamados/services/desenlace.py:70`, `app/templates/chamados/partials/modal_fio.html:480` |
| Rótulo que mente para o outro lado | Corrigido para batida preservada. Persiste a contradição da tranca. `app/chamados/services/desenlace.py:70-89`, `app/chamados/services/explicador.py:102-105` |

A volta fornecida registra 20.960 testes, zero vermelhos, zero fora da catraca e Ruff verde. `x_5_volta.txt:1`. [nao verificado]

O diff da obra preserva os escritores de batida e os mecanismos de exportação. Efeitos financeiros observados em produção [nao verificado]. `x_8_obra.patch`, `app/chamados/services/materializacao.py:948-976`.

## 8. Destino dos achados de x_9

| Achado anterior | Situação |
|---|---|
| B1 — Negação de batida existente | **Corrigido.** A frase afirma falta de prova. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:206-230` |
| B2 — Motivo oculto | **Parcialmente corrigido.** Resolvidas sem prova e recusadas aparecem. Permanece o caso da tranca. `app/templates/chamados/partials/modal_fio.html:480-489` |
| F1 — Disputa vazia | **Corrigido.** `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:301-305` |
| F2 — Escolha ordinária | **Corrigida a afirmação incorreta de outra via.** Resta a precisão do motivo, achado F1 deste laudo. `app/chamados/services/explicador.py:125-128` |
| F3 — Lâmpada sem mordida | **Corrigido.** Teste específico de lâmpada e M7 morto. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:284-299`, `x_4_placar.txt:9` |

## 9. Modal nas duas cascas

O carregamento inicial e o re-render parcial alimentam o mesmo template com o mesmo serviço e `com_explicacao=True`. `app/chamados/views.py:924,962-979`, `app/chamados/services/fio.py:697-742,754-758`.

| Estado do item | Apresentação no detalhe |
|---|---|
| `sem_resposta` | Dia, pergunta e espera pelo colaborador. |
| `aguarda_validacao` | Dia, pergunta e resposta aguardando decisão. |
| `validada_sem_gravar` | Dia, pergunta, motivo, responsável e ação. |
| `pendencia_admin` | Dia, pergunta e ação publicada pelo explicador. | [nao verificado]
| `resolvida`, prova falsa ou ausente | Dia, pergunta e «Encerrada: motivo». |
| `resolvida`, recusa | Dia, pergunta e motivo da recusa. |
| `resolvida`, prova verdadeira e sem recusa | Ocultada no bloco de explicação. |

`app/templates/chamados/partials/modal_fio.html:480-489`, `app/chamados/services/explicador.py:102-153`.

O novo bloco usa interpolação ordinária do Django, sem `safe` ou desativação do escape. A pergunta é truncada em 60 caracteres. A execução com texto malicioso está [nao verificado]. `app/config/settings/base.py:71-89`, `app/templates/chamados/partials/modal_fio.html:482-487`.

Cada item entra uma vez no laço de cada cartão. A repetição entre cartões da mesma disputa corresponde ao achado F2. Os testes novos conferem a presença dos motivos, a ausência da pergunta com prova naquele bloco e a ausência de botões. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:232-282`.

O fio administrativo de página inteira chama o montador com `com_explicacao=False` por padrão e utiliza outro template. `app/chamados/views.py:711-732`, `app/chamados/services/fio.py:448,558`.

**Veredito:** a obra resolve a afirmação de ausência de batida e as principais omissões do modal. O bloqueio restante é a apresentação contraditória da pergunta sem resposta encerrada pela tranca. `app/chamados/services/desenlace.py:70-89`, `app/chamados/services/explicador.py:102-105`.

## 20/12 03:06 · sessao 7b9687450031 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED, mutantes e suite | onde: app/colaboradores/services/situacional.py:25

## Entrega

- Busca delegada ao juiz, preservando o queryset de operação, empresa e praça (`app/colaboradores/services/situacional.py:16-26`).
- Censo conferido estaticamente. `views.py` tem 8 ocorrências e `situacional.py` tem zero (`app/core/tests/test_contract_busca.py:34-38`).
- Testes HTTP com relógio congelado, incluindo 131 colaboradores para exercitar a paginação (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:17`, `55`, `80-117`).

**LEI-AKITA:** origem=app/colaboradores/services/situacional.py:16, testemunha=core.busca.qs_colaborador:116, RED=app/core/tests/test_contract_busca.py:69, quem-mais-le=app/colaboradores/views.py:2759 e 2936, juizes novos=0, padrao=Single Source of Truth.

## RED-CERTO

| Mutante a aplicar | Teste que deve matá-lo | [nao verificado]
|---|---|
| Restaurar a busca manual com os três `icontains`. | `test_busca_por_nome_sem_acento_e_fora_de_ordem`, que espera 131 resultados para `silva jose`. A busca antiga devolveria zero (`test_lote_situacional_mesmo_recorte.py:113`). |
| Devolver `qs_colaborador(f_q)` diretamente. | `test_busca_preserva_o_gate_de_operacao_na_tela_e_no_lote`, que detectaria a inclusão do colaborador sem escala (`test_lote_situacional_mesmo_recorte.py:65`, `116`). |
| Comparar o termo somente com o nome. | `test_busca_por_cpf_inteiro_cru_e_mascarado`, que exige encontrar o colaborador pelo CPF (`test_lote_situacional_mesmo_recorte.py:108`). |

O teste de composição também passa a exigir a exclusão do CPF parcial (`test_lote_situacional_mesmo_recorte.py:103`). [nao verificado]

RED e mutantes aguardam execução pelo Code [nao verificado].

## Prova

- `py_compile` executado com sucesso nos três arquivos modificados. Usei seu entry point via `runpy`, interceptando a gravação do bytecode para respeitar a proibição de criar `__pycache__`.
- `git diff --check` passou. [nao verificado]
- Suite não executada, conforme solicitado. [nao verificado]

## Diff

```diff
diff --git a/app/colaboradores/services/situacional.py b/app/colaboradores/services/situacional.py
--- a/app/colaboradores/services/situacional.py
+++ b/app/colaboradores/services/situacional.py
@@ -15,16 +15,14 @@

 def filtrar_recorte(colabs_qs, *, f_empresa, f_praca, f_q):
     """Aplica os filtros SQL de empresa, praça e busca da tela e dos lotes."""
-    from django.db.models import Q
+    from core.busca import qs_colaborador

     if f_empresa.isdigit():
         colabs_qs = colabs_qs.filter(empresa_id=int(f_empresa))
     if f_praca.isdigit():
         colabs_qs = colabs_qs.filter(posto__praca_id=int(f_praca))
     if f_q:
-        colabs_qs = colabs_qs.filter(
-            Q(nome__icontains=f_q) | Q(cpf__icontains=f_q) | Q(matricula_hasner__icontains=f_q)
-        )
+        colabs_qs = colabs_qs.filter(pk__in=qs_colaborador(f_q).order_by().values('pk'))
     return colabs_qs


diff --git a/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
--- a/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
+++ b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
@@ -37,29 +37,32 @@
             hora_inicio=datetime.time(7), hora_fim=datetime.time(19),
             minutos_jornada=720)

-        def criar(numero, posto, nome, matricula, cpf=None):
+        def criar(numero, posto, nome, matricula, cpf=None, *, com_escala=True):
             cpf = cpf or str([cpf] + numero)
             usuario = User.objects.create_user(username=cpf)
             colab = Colaborador.objects.create(
                 cpf=cpf, nome=nome, matricula_hasner=matricula, empresa=posto.empresa,
                 posto=posto, usuario=usuario, onboarding_completo=True, situacao='ativo')
-            EscalaColaborador.objects.create(
-                colaborador=colab, posto=posto, tipo_escala=escala,
-                data_inicio=hoje - datetime.timedelta(days=30),
-                data_ancora_colaborador=hoje, ativa=True)
+            if com_escala:
+                EscalaColaborador.objects.create(
+                    colaborador=colab, posto=posto, tipo_escala=escala,
+                    data_inicio=hoje - datetime.timedelta(days=30),
+                    data_ancora_colaborador=hoje, ativa=True)
             return colab

         # Matrículas com o termo 87321, nomes em ordem inversa à de criação.
         cls.alvos = [
-            criar(i, posto, f'ALVO {i:03d}', 87321000 + i)
+            criar(i, posto, f'ALVO JOSÉ [nome] {i:03d}', 87321000 + i)
             for i in reversed(range(131))
         ]
         cls.fora_praca = criar(131, posto_outra_praca, 'ZZ OUTRA PRACA', 87321131)
         cls.fora_empresa = criar(132, posto_outra_empresa, 'ZZ OUTRA EMPRESA', 87321132)
-        # O termo 7321 também casa por nome ou CPF; o último não casa por nada.
+        # O termo 7321 casa por nome ou matrícula; CPF exige o número inteiro.
         cls.por_nome = criar(133, posto, 'ALVO 7321', 900133)
         cls.por_cpf = criar(134, posto, 'ALVO CPF', 900134, cpf='[cpf]')
         criar(135, posto, 'FORA DA BUSCA', 900135)
+        # Casa por nome e cairia no último lote, mas está sem escala vigente.
+        criar(136, posto, 'ZZ ALVO JOSÉ SEM ESCALA', 900136, com_escala=False)

         cls.leitor = User.objects.create_user(username='leitor-recorte')
         cls.leitor.user_permissions.add(Permission.objects.get(
@@ -100,7 +103,18 @@
     def test_empresa_praca_e_busca_compoem_o_mesmo_recorte(self):
         self._assert_recorte(
             {'empresa_id': self.empresa.pk, 'praca_id': self.praca.pk, 'q': '7321'},
-            [*self.alvos, self.por_nome, self.por_cpf])
+            [*self.alvos, self.por_nome])
+
+    def test_busca_por_cpf_inteiro_cru_e_mascarado(self):
+        for termo in ('[cpf]', '[cpf]'):
+            with self.subTest(termo=termo):
+                self._assert_recorte({'q': termo}, [self.por_cpf])
+
+    def test_busca_por_nome_sem_acento_e_fora_de_ordem(self):
+        self._assert_recorte({'q': 'silva jose'}, self.alvos)
+
+    def test_busca_preserva_o_gate_de_operacao_na_tela_e_no_lote(self):
+        self._assert_recorte({'q': 'jose alvo'}, self.alvos)

     def test_lote_recusa_sem_acao_antes_de_consultar_colaborador(self):
         self.client.force_login(self.staff)

diff --git a/app/core/tests/test_contract_busca.py b/app/core/tests/test_contract_busca.py
--- a/app/core/tests/test_contract_busca.py
+++ b/app/core/tests/test_contract_busca.py
@@ -31,8 +31,11 @@
 # exatamente a migracao que este censo mede. O que sobra em 239 e
 # `escala_buscar_colabs`, busca de PESSOA a mao, e segue na fila. Vinte e nove
 # viraram vinte e oito.
+# 20/12: `colaboradores/views.py` 10 -> 8. A tela e o lote do situacional
+# passaram a compartilhar `filtrar_recorte`, que recorta pelos IDs de
+# `core.busca.qs_colaborador`. Vinte e oito viraram vinte e seis.
 CENSO = {
-    'colaboradores/views.py': 10,
+    'colaboradores/views.py': 8,
     'ferias/views.py': 6,
     'relatorios/views.py': 4,
     'ponto/management/commands/checklist_golive.py': 4,
```

Diff aplicado na cópia autorizada, com três arquivos modificados. [nao verificado]

## 20/12 03:02 · sessao 390a0ce7a7c8 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: certificar o RED e tratar as ressalvas | onde: app/ponto/tests/test_reverter_exportada_sem_banco.py:36

## 1. Guarda da competência lavrada

**Não encontrei passagem com motivo vazio pelas três guardas.**

| Entrada | Normalização | Guarda |
|---|---|---|
| Regeneração | `celula.py:175` | `celula.py:254-257` |
| Edição | `celula.py:707` | `celula.py:717-719` |
| Reversão | `celula.py:1346` | `celula.py:1353-1356` |
| Corretor retroativo | `corrigir_escala_retroativa.py:64` | `corrigir_escala_retroativa.py:83-88` |
| Comando de reversão | `aplicar_col900.py:150` | `aplicar_col900.py:170-173` |

`None`, `''` e `'   '` produzem igualmente `''`. A regeneração consulta a lavra também nos ramos de vínculo vencido e rejulgamento. `app/ponto/portas/celula.py:140-142,316,342,400`.

**FILA 1 — projeção enganosa da reversão em DRY.** Com a célula lavrada da fixture de 10/08, DNA anterior existente e `--apesar-da-lavra '   '`, executar sem `--aplicar` anuncia `DRY -- repoe`. Executar com `--aplicar` barra a reversão. A divergência já existia e a projeção não escreve na célula. Ocorrência em produção [nao verificado]. `app/ponto/management/commands/aplicar_col900.py:185-195`, `app/ponto/tests/test_contract_competencia_lavrada.py:263-280`.

## 2. Escritores, leitores e significado

| Produtor | Destino |
|---|---|
| Corretor retroativo | Regeneração passada e futura. `corrigir_escala_retroativa.py:235,247` |
| Propositor | `_rodar` do corretor. `escala/services/propositor.py:766-770` |
| Plano de Folgas | Regeneração e edição. `escala/folgas.py:395-415` |
| Cadastro futuro | Repasse de `**opcoes`. `ponto/services/cadastro_futuro.py:65-66` |
| Aplicar COL900 | Motivo do ato na ida e motivo específico de abertura na volta. `aplicar_col900.py:190,242` |
| Diff COL900 | Motivo declarado ou `'ensaio'`, em transação desfeita. `diff_col900.py:76-79`, `ponto/services/diff_frota.py:92-99` |
| REGEN exportada | Motivo validado, com mínimo próprio de dez caracteres. `regen_exportada.py:93-105,215,281` |

A regeneração, edição, reversão e troca registram o texto normalizado em `valor_depois['apesar_da_lavra']`. `app/ponto/portas/celula.py:463,775,933,1396`.

**FILA 2 — trilha do rejulgamento isolado.** Contraexemplo pela assinatura pública da regeneração: intervalo invertido, `estender_horizonte=False`, `rejulgar=(dia_lavrado,)`, `motivo='corrigir cadastro'` e `apesar_da_lavra='  Ato  '`. O rejulgamento passa pela guarda aberta, mas sua trilha registra somente o motivo geral. Com `n=0`, a trilha que contém `apesar_da_lavra` não nasce. `app/ponto/portas/celula.py:254-255,398-411,447-463`.

O produtor localizado passa o mesmo texto nos dois argumentos. Produtor em produção com motivos distintos nesse ramo [nao verificado]. `app/escala/folgas.py:394-415`.

## 3. Chamadores legítimos

Nenhuma regressão identificada para motivos escritos. O normalizador preserva inclusive motivos curtos como `'  Ato  '`, enquanto a REGEN exportada conserva seu mínimo de dez caracteres. `app/ponto/portas/celula.py:140-142`, `app/ponto/portas/regen_exportada.py:102-105`.

Na troca de plantão, ambos os lados recebem o motivo normalizado e a recusa de qualquer lado interrompe a operação composta. `app/ponto/portas/celula.py:907-917,941-946`.

**FILA 3 — selo ausente para a trilha composta da troca.** Retirar somente a normalização de `celula.py:907` deixaria as duas edições corretamente protegidas, mas permitiria gravar `'  Ato  '` na trilha composta, enquanto as trilhas individuais gravariam `'Ato'`. Nenhum dos sete mutantes fornecidos exercita esse contracaso. `app/ponto/portas/celula.py:707,775,907-933`, `x_4_placar.txt:3-9`. Sobrevivência efetiva desse mutante [nao verificado].

## 4. Leitores da trilha da reversão

O leitor funcional localizado, `janelas_de_regeneracao`, exige `desde` e `ate`. A reversão continua sem essas chaves e continua sendo descartada por esse leitor. A cobrança órfã utiliza o carimbo `regenerada_em` atualizado pela reversão. `app/escala/services/regeneracao.py:58-67,116-125`, `app/ponto/portas/celula.py:1374-1379,1395-1396`.

A tela de auditoria exibe e pesquisa a descrição, que foi preservada. `app/core/views.py:709-710`, `app/templates/core/log_auditoria.html:73`.

Nenhuma mudança funcional identificada nesses leitores. Consumidores externos [nao verificado].

## 5. Testes ajustados [nao verificado]

O teste sem banco compila as funções extraídas por AST do arquivo de produção. O normalizador e a reversão executados têm o corpo real da porta, com persistência, eventos e recálculo substituídos. `app/ponto/tests/test_reverter_exportada_sem_banco.py:26-39,511-540`.

As asserções de recusa, reposição do DNA, chamada ao rabo, evento e UPDATE condicional continuam presentes. `app/ponto/tests/test_reverter_exportada_sem_banco.py:542-570`. Pelo diff fornecido, nenhuma asserção anterior foi retirada. `x_1_diff.patch`, hunk correspondente a `test_reverter_exportada_sem_banco.py:508-537`.

Os três selos novos de recusa comparam célula, eventos e trilha. O selo do corretor compara cinco campos da célula. Ele não demonstra igualdade integral do estado financeiro ou dos demais efeitos do pós-vínculo. `app/ponto/tests/test_contract_competencia_lavrada.py:145-225,236-261`, `app/colaboradores/services/pos_vinculo.py:56-91`.

## 6. RED e mutantes

O controle registrado passou 134 testes. Os sete mutantes registraram falhas nos testes pertinentes. `x_4_placar.txt:1,3-9`. [nao verificado]

| Mutante | Falha esperada pelo código | Placar |
|---|---|---|
| M1 | Regeneração com espaços passa e motivo escrito conserva pontas. `test_contract_competencia_lavrada.py:179-190,350-362` | 4 falhas |
| M2 | Edição passa e trilha conserva pontas. `test_contract_competencia_lavrada.py:208-214,293-294` | 2 falhas |
| M3 | Reversão passa e trilha conserva pontas. `test_contract_competencia_lavrada.py:223-225,311` | 2 falhas |
| M4 | Corretor anuncia abertura. `test_contract_competencia_lavrada.py:246` | 1 falha |
| M5 | Preparação indevida da reversão. `test_contract_competencia_lavrada.py:276` | 1 falha |
| M6 | Primeiro e último dias passam. `test_contract_competencia_lavrada.py:195-199` | 6 falhas |
| M7 | Consulta pelo colaborador sem holerite. `test_contract_competencia_lavrada.py:38-43,174-176,331` | 11 falhas |

Fonte dos totais: `x_4_placar.txt:3-9`. As asserções são coerentes com as mortes esperadas. A asserção exata que falhou em cada execução, sem traceback, fica [nao verificado].

**Bordas e colaborador errado estão mordidos.** A fixture cria primeiro o colaborador sem holerite e comprova sua precedência por nome e PK. Os dias 21/07 e 20/08 são exercitados com as três representações do motivo ausente. `app/ponto/tests/test_contract_competencia_lavrada.py:38-43,174-199`.

**FILA 4 — RED contaminado por erros do aparato de teste.** O RED apresenta 20 erros e 25 falhas, incluindo 16 falhas do teste de mutantes do protocolo. Contraexemplo concreto: o novo `_normalizador_real()` exige uma definição ausente na base anterior à obra e pode produzir `KeyError` durante a montagem do teste. `app/ponto/tests/test_reverter_exportada_sem_banco.py:36-40,167,500-505`, `x_1_diff.patch`, `x_4_placar.txt:2`. A causa efetiva dos erros individuais [nao verificado].

## 7. Classes de reprovação

- **Segundo juiz:** K6 continua em `competencia_entregue` e K9 em `competencia_fechada_para_celula`. A enumeração consulta K9. `app/core/juizes.py:352-363`, `app/ponto/management/commands/gerar_celulas.py:164-188`.
- **Segundo escritor:** ausente na alteração examinada. A trilha converge em `evento_kw` e `evento`. `app/core/observ.py:94-152,156-162`.
- **Derivação paralela:** os leitores do argumento de abertura utilizam o normalizador comum antes de decidir. `app/ponto/portas/celula.py:140,175,707,907,1346`.
- **Selo sem mordida:** ressalvas FILA 3 e FILA 4.
- **Órfão:** nenhuma ruptura identificada no leitor da cobrança órfã. `app/escala/services/regeneracao.py:58-67,116-125`.

**Volta:** o dado fornecido registra `rc=0`, 20.966 testes, zero vermelhos e Ruff zero. `x_5_volta.txt:1`. [nao verificado]

O anexo denominado `x_7` não foi fornecido. Examinei o `x_1_diff.patch` e a cópia disponível. Identidade da cópia com o commit certificado e efeitos em dinheiro de produção [nao verificado]. [nao verificado]

## 20/12 02:57 · sessao c7293d6dde7a · RAIZ-DA-DISPUTA-REAGE-A-REGEN · leitura · origem=Code

RESUMO: achado | proximo: rodar sonda na sombra | onde: app/chamados/juizes.py:1403

O C6 possui um caminho indireto para `get_user_sistema`, que executa `get_or_create`. A sonda evita esse caminho fornecendo o ID previamente consultado ao contexto de leitura `tranca_em_lote`. O juiz permanece o original. (`app/core/utils.py:17`, `app/chamados/juizes.py:1336`, `:1403`)

## Sonda

```python
import logging
from collections import Counter, defaultdict

from django.contrib.auth.models import User
from django.db import connection, transaction
from django.utils import timezone

from chamados.models import PerguntaDisputa
from chamados.juizes import (
    MARCO_DA_PERGUNTA,
    pergunta_viva,
    fato_do_marco_no_espelho,
    tranca_em_lote,
    tranca_da_consulta,
)
from chamados.services.fabrica_da_celula import (
    motivos_pela_ata,
    vencidos_no_instante,
)
from chamados.services.declaracao_texto import (
    ESTADO_LIDO,
    _marcos_faltantes,
)
from chamados.services.vigia_fio import competencia_do_dia_entregue
from core.models import LogAuditoria
from core.observ import engolidos
from escala.models import CelulaDia
from ponto.juiz_batida import periodos_do_dia


GRUPOS = (
    'nao_viva',
    'viva_fora_do_recorte',
    'viva_indevida',
    'viva_indeterminada',
    'indeterminado_juiz',
)
FORA = 'viva_fora_do_recorte'
INCERTO = 'viva_indeterminada'
INDEVIDA = 'viva_indevida'


def marcos(dna):
    # Contrato do DNA: gerar_celulas.py:73 e escala/models.py:1830.
    if not isinstance(dna, dict) or 'marcos' not in dna:
        return None
    if dna['marcos'] is not None and not isinstance(dna['marcos'], dict):
        return None
    return CelulaDia.marcos_presentes(dna['marcos'])


def classificar_viva(p, nascimentos, hoje, agora):
    colab = p.disputa.colaborador
    cel = p.celula

    # A pergunta sem par possui testemunha própria.
    # chamados/juizes.py:1027.
    if p.origem_marco == 'batida_sem_par':
        return FORA

    # Conferência da célula efetivamente usada pelo C6.
    # chamados/models.py:3010, escala/models.py:1994.
    if (
        cel is None
        or cel.colaborador_id != colab.pk
        or p.colaborador_id != colab.pk
        or cel.data != p.data_evento
    ):
        return INCERTO

    regen = cel.regenerada_em
    if regen is None:
        return INCERTO if cel.regeneracoes else FORA

    # Nascimento real pela trilha. chamados/models.py:3693.
    if len(nascimentos) != 1:
        return INCERTO

    nasceu = nascimentos[0]
    if nasceu > regen:
        return FORA
    if nasceu == regen or nasceu < cel.gerada_em:
        return INCERTO

    if regen > agora or cel.origem != 'gerada':
        return INCERTO
    if cel.editada_em and cel.editada_em >= regen:
        return INCERTO

    antes = marcos(cel.dna_anterior)
    atual = marcos(cel.dna)
    if antes is None or atual is None:
        return INCERTO

    # O motivo cobre a mesma ponta de todas as pausas.
    # chamados/juizes.py:996,1043; escala/models.py:1810.
    tipo, _ = MARCO_DA_PERGUNTA[p.motivo]
    chaves = {
        k
        for par in CelulaDia.PARES_PAUSA_DNA
        for k in par
        if CelulaDia.TIPO_DO_MARCO[k] == tipo
    }
    anteriores = {k for _, k, _ in antes if k in chaves}
    atuais = {k for _, k, _ in atual if k in chaves}

    if atuais:
        return INCERTO if anteriores - atuais else FORA
    if not anteriores:
        return INCERTO

    # Testemunha da nova lavra.
    # escala/models.py:1903,1932,1938.
    if (
        not isinstance(cel.ata, dict)
        or not cel.ata.get('lampadas')
        or cel.veredito_via != 'cartorio'
        or not cel.veredito
        or not cel.julgada_em
        or not cel.veredito_em
        or cel.julgada_em < regen
        or cel.veredito_em < regen
    ):
        return INCERTO

    # Leitor real de alinhamento DNA/ata, sem cálculo de intervalo.
    # ponto/juiz_batida.py:225.
    leitura = periodos_do_dia(
        cel, None,
        com_intervalo=False,
        conferir_tipo_nominal=True,
    )
    if (
        leitura['desalinhado']
        or leitura['nao_sei']
        or not leitura['papeis']
        or {x['chave'] for x in leitura['papeis']}
           != {k for _, k, _ in atual}
    ):
        return INCERTO

    if fato_do_marco_no_espelho(p) is not None:
        return INCERTO

    # Confirma que a ata é legível e que o motivo desapareceu.
    # chamados/services/declaracao_texto.py:87.
    estado, _ = _marcos_faltantes(colab, cel.data.isoformat())
    if estado != ESTADO_LIDO:
        return INCERTO

    vencidos = vencidos_no_instante(colab, cel, hoje, agora)
    if not vencidos:
        return INCERTO

    motivos = motivos_pela_ata(colab, cel.data, vencidos=vencidos)
    if p.motivo in motivos:
        return INCERTO

    return INDEVIDA


def sonda():
    numeros = Counter()
    colabs = defaultdict(set)
    dias = defaultdict(set)
    memo_competencia = {}

    if connection.in_atomic_block or not connection.get_autocommit():
        print('sonda_completa', 0)
        return

    with transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                'SET TRANSACTION ISOLATION LEVEL '
                'REPEATABLE READ, READ ONLY'
            )
            cur.execute("SET LOCAL statement_timeout = '20s'")

        sistema_pk = (
            User.objects.filter(username='sistema')
            .values_list('pk', flat=True).first()
        )
        if sistema_pk is None:
            print('usuario_sistema_ausente', 1)
            print('sonda_completa', 0)
            return

        agora = timezone.now()
        hoje = timezone.localdate(agora)

        base = (
            PerguntaDisputa.objects.filter(
                motivo__in=('intervalo_saida', 'intervalo_volta'),
                conversa=False,
                data_evento__isnull=False,
                data_evento__lte=hoje,
            )
            .select_related(
                'disputa__colaborador__empresa',
                'celula__escala_geradora',
                'chamado_destino',
            )
            .prefetch_related('decisoes')
            .order_by('pk')
        )

        ultimo = 0
        with tranca_em_lote(sistema_pk=sistema_pk):
            while True:
                lote = list(base.filter(pk__gt=ultimo)[:500])
                if not lote:
                    break
                ultimo = lote[-1].pk

                nascimentos = defaultdict(list)
                trilha = (
                    LogAuditoria.objects.filter(
                        modelo='PerguntaDisputa',
                        acao='pergunta_emitida',
                        objeto_id__in=[p.pk for p in lote],
                    )
                    .order_by()
                    .values_list('objeto_id', 'criado_em')
                )
                for pk, instante in trilha:
                    nascimentos[pk].append(instante)

                antes_tranca = engolidos()['total']
                with tranca_da_consulta(lote):
                    if engolidos()['total'] != antes_tranca:
                        raise RuntimeError()

                    for p in lote:
                        c = p.disputa.colaborador
                        entregue = competencia_do_dia_entregue(
                            p.data_evento, c.empresa,
                            memo=memo_competencia,
                        )
                        competencia = (
                            'exportada' if entregue else 'aberta'
                        )

                        antes = engolidos()['total']
                        viva = pergunta_viva(p, hoje=hoje, agora=agora)

                        if engolidos()['total'] != antes:
                            grupo = 'indeterminado_juiz'
                        elif not viva:
                            grupo = 'nao_viva'
                        else:
                            grupo = classificar_viva(
                                p, nascimentos[p.pk], hoje, agora,
                            )
                            if engolidos()['total'] != antes:
                                grupo = INCERTO

                        for escopo in (competencia, 'total'):
                            for classe in ('universo', grupo):
                                chave = (escopo, classe)
                                numeros[chave] += 1
                                colabs[chave].add(c.pk)
                                dias[chave].add((c.pk, p.data_evento))

        # Detecta inclusive transação invalidada por erro
        # eventualmente absorvido por um leitor.
        with connection.cursor() as cur:
            cur.execute('SELECT 1')

        for escopo in ('aberta', 'exportada', 'total'):
            if sum(numeros[escopo, g] for g in GRUPOS) != (
                numeros[escopo, 'universo']
            ):
                raise RuntimeError()

    print('competencia grupo perguntas colabs pares_colab_dia')
    for escopo in ('aberta', 'exportada', 'total'):
        for grupo in ('universo',) + GRUPOS:
            chave = (escopo, grupo)
            print(
                escopo, grupo, numeros[chave],
                len(colabs[chave]), len(dias[chave]),
            )
    print('sonda_completa', 1)


nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)
try:
    sonda()
except Exception:
    print('sonda_completa', 0)
finally:
    logging.disable(nivel_anterior)
```

## Conferência na cópia

| Elemento | Autoridade conferida |
|---|---|
| Modelo, motivo, conversa, data, colaborador e FK da célula | `app/chamados/models.py:3005` |
| Juiz real e assinatura com `hoje` e `agora` | `app/chamados/juizes.py:936` |
| Carregamento antecipado de `decisoes` | `app/chamados/models.py:4852`, `:5038` |
| Trilha de nascimento e seus campos | `app/chamados/models.py:3693`, `app/core/models.py:285` |
| DNA anterior, regeneração e marcos | `app/escala/models.py:1830`, `:1876`, `:1884` |
| Leitor de alinhamento da ata | `app/ponto/juiz_batida.py:225` |
| Teto e motivos pela ata | `app/chamados/services/fabrica_da_celula.py:38`, `:52` |
| Exportação vigente por empresa e competência | `app/chamados/services/vigia_fio.py:839`, `app/folha/export.py:668` |
| Contador de falhas absorvidas | `app/core/observ.py:60` |

A supressão temporária de logging protege a saída, pois o caminho do juiz pode registrar o texto de uma resposta pessoal. (`app/chamados/services/materializacao.py:583`)

## Interpretação

`viva_indevida` exige nascimento anterior à última regeneração, desaparecimento comprovado do marco nominal e testemunha suficiente da nova ata. Adotei uma medida conservadora, encaminhando perdas ambíguas de uma entre duas pausas e histórias sem DNA anterior suficiente para `viva_indeterminada`. (`app/chamados/juizes.py:1043`, `app/escala/models.py:1872`)

As cinco partes são disjuntas por pergunta. A soma das perguntas corresponde ao universo. Os colaboradores e pares distintos são apurados por conjuntos em cada total, pois podem aparecer em várias partes. [nao verificado] quanto aos valores em produção.

## Custo esperado

- Três consultas básicas por lote de 500 perguntas, incluindo decisões e trilha de nascimento. (`app/chamados/models.py:5038`, `app/core/models.py:310`)
- Uma consulta de tranca por empresa e competência presente no lote, mais até cinco consultas de toque humano. (`app/chamados/juizes.py:1133`, `:1448`)
- Uma a duas consultas de exportação por empresa e competência distinta durante toda a sonda. (`app/folha/export.py:697`)
- Consultas adicionais nos caminhos de testemunha e fallback do C6, que podem carregar o histórico de batidas do colaborador. (`app/chamados/juizes.py:1668`, `app/ponto/turnos.py:3140`)

**Rodar na sombra primeiro.** O timeout limita cada consulta individualmente. A duração total, os volumes atuais e a execução efetiva da sonda permanecem [nao verificado].

## 20/12 02:55 · sessao 83606a4a3de4 · SOBRAS-O169-E4C-F5 · leitura · origem=Code

RESUMO: achado | proximo: executar as tres sondas na sombra | onde: CLAUDE.md:233-238

As três sondas são independentes, destinadas ao `exec` no `manage.py shell` do tenant, com recorte de 30 datas locais incluindo hoje. Os resultados de produção permanecem [nao verificado].

A separação por competência exportada usa `janela_atual` e `competencia_entregue`, considerando a empresa atualmente cadastrada. O juiz considera o TXT vigente e sua eventual invalidação. Impacto financeiro efetivamente errado e empresa histórica do fato permanecem [nao verificado]. `app/ponto/janelas.py:48-75`, `app/folha/export.py:668-709`, `app/colaboradores/models.py:321`.

## 1. O169-LIMIAR-15-DUPLO

A ata conserva a classificação produzida por `razao_da_sobra`. A sonda consulta essa classificação e executa também um experimento controlado com os mesmos instantes, comparando a precisão integral com HH:MM pelo próprio juiz. Os demais insumos são neutralizados nesse experimento. `app/escala/utils.py:1028-1059`, `app/ponto/services/cartorio.py:808-810`, `app/escala/orfa_classe.py:78-120`.

```python
import datetime as dt
from collections import defaultdict
from functools import cache
from types import SimpleNamespace
from django.db import connection, transaction
from django.utils import timezone
from escala.models import CelulaDia
from escala.orfa_classe import JANELA_CLUSTER_MIN, razao_da_sobra
from escala.services.leitor_celula import sobras_da_ata
from chamados.juizes import dia_do_fato, dia_sem_trabalho
from ponto.services.cluster_espurio import _leitura_da_celula, pendencias
from ponto.janelas import janela_atual
from folha.export import competencia_entregue


def sonda():
    hoje = timezone.localdate()
    ini = hoje - dt.timedelta(days=29)
    baldes = defaultdict(set)
    colabs = {}
    alvos = defaultdict(set)

    @cache
    def entregue(emp, mes, ano):
        return competencia_entregue(emp, mes, ano)

    def exportada(c, d):
        e = colabs[c].empresa
        _, fim = janela_atual(d, e)
        return entregue(e.pk, fim.month, fim.year)

    def controle(data, locs):
        return {
            o['batida_id']
            for o in razao_da_sobra(
                locs, data=data, sem_trabalho=False,
                papeis={}, saidas_da_parcial=set(),
                esta_no_cxr=lambda _: None
            )
            if o['razao'] == 'BATIDA_REPETIDA'
        }

    cels = CelulaDia.objects.filter(
        data__range=(ini, hoje)
    ).select_related('colaborador__empresa').order_by()

    for cel in cels.iterator(chunk_size=1000):
        c, d = cel.colaborador, cel.data
        par = (c.pk, d)
        colabs[c.pk] = c
        baldes['universo'].add(par)
        ata = cel.ata or {}

        try:
            leitura = _leitura_da_celula(cel)
        except (ValueError, TypeError, AttributeError):
            baldes['ata_invalida'].add(par)
            continue

        if leitura is None:
            baldes['ata_nao_medida'].add(par)
            continue
        if dia_sem_trabalho(cel) or ata.get('cobertura_parcial'):
            baldes['sem_trabalho_ou_parcial'].add(par)
            continue

        try:
            fotos = sobras_da_ata(ata)
            if len(fotos) < 2:
                continue
            if any(
                not o.get('batida_id')
                or not o.get('instante')
                or not o.get('razao')
                or o['tipo'] not in ('E', 'S')
                or len(o['hora']) != 5
                for o in fotos
            ):
                raise ValueError()
            if len({o['batida_id'] for o in fotos}) != len(fotos):
                raise ValueError()
            if any(o['razao'] in (
                'SAIDA_QUE_ABRE_AUSENCIA_PARCIAL',
                'TRABALHO_EM_DIA_SEM_TRABALHO'
            ) for o in fotos):
                raise ValueError()

            reais, minutos = [], []
            for o in fotos:
                if o['razao'] == 'INTERVALO_FORA_DA_ESCALA':
                    continue
                t = dt.datetime.fromisoformat(o['instante'])
                h = dt.time.fromisoformat(o['hora'])
                if not timezone.is_aware(t):
                    raise ValueError()
                if t.strftime('%H:%M') != o['hora']:
                    raise ValueError()

                b = SimpleNamespace(pk=o['batida_id'])
                reais.append((t, o['tipo'], False, b))
                minutos.append((
                    dt.datetime.combine(d, h, tzinfo=dt.timezone.utc),
                    o['tipo'], False, b
                ))
        except (ValueError, TypeError, KeyError, AttributeError):
            baldes['foto_insuficiente'].add(par)
            continue

        if len(reais) < 2:
            continue
        if len({(x[0].date(), x[0].utcoffset()) for x in reais}) != 1:
            baldes['virada_ou_offset'].add(par)
            continue

        baldes['comparavel'].add(par)
        horas = sorted(x[0] for x in minutos)

        if not any(
            b - a == dt.timedelta(minutes=JANELA_CLUSTER_MIN)
            for a, b in zip(horas, horas[1:])
        ):
            continue

        baldes['fronteira'].add(par)
        alvos[c.pk].add(d)

        exato = controle(d, reais)
        hhmm = controle(d, minutos)

        if exato != hhmm:
            baldes['limiar_ids_divergentes'].add(par)
        if bool(exato) != bool(hhmm):
            baldes['limiar_dia_divergente'].add(par)

        repetida = any(
            o['razao'] == 'BATIDA_REPETIDA' for o in fotos
        )
        if repetida != bool(leitura):
            baldes['grade_lavrada_x_assinatura'].add(par)
            if exato != hhmm:
                baldes['grade_x_assinatura_e_limiar'].add(par)

        if leitura:
            baldes['assinatura_cluster'].add(par)

    for cid, datas in alvos.items():
        p = pendencias(colabs[cid], hoje, dias=30)
        for chave in ('achados', 'a_abrir'):
            baldes[chave].update(
                (cid, a[0]) for a in p[chave] if a[0] in datas
            )
        baldes['na_lista'].update(
            (cid, d) for d in p['na_lista'] if d in datas
        )
        for ch in p['a_fechar']:
            d = dia_do_fato(ch, fortes=True)
            if d in datas:
                baldes['a_fechar'].add((cid, d))

    saida = []
    for chave in (
        'universo', 'ata_invalida', 'ata_nao_medida',
        'sem_trabalho_ou_parcial', 'foto_insuficiente',
        'virada_ou_offset', 'comparavel', 'fronteira',
        'limiar_ids_divergentes', 'limiar_dia_divergente',
        'grade_lavrada_x_assinatura',
        'grade_x_assinatura_e_limiar',
        'assinatura_cluster', 'achados', 'a_abrir',
        'na_lista', 'a_fechar'
    ):
        pares = baldes[chave]
        exp = {(c, d) for c, d in pares if exportada(c, d)}
        for rotulo, s in (('total', pares), ('exportada', exp)):
            saida.append((
                chave, rotulo, 'pares', len(s),
                'colabs', len({c for c, d in s}),
                'dias', len({d for c, d in s})
            ))
    return saida


try:
    with transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                'SET TRANSACTION ISOLATION LEVEL '
                'REPEATABLE READ, READ ONLY'
            )
            cur.execute("SET LOCAL statement_timeout = '20s'")
        resultado = sonda()
    print('dias_janela', 30)
    for linha in resultado:
        print(*linha)
except Exception:
    print('sonda_incompleta', 1)
```

**Conferência do código**

- Campos `CelulaDia.colaborador`, `data`, `trabalha` e `ata`. `app/escala/models.py:1839-1846,1938`.
- Assinatura do juiz, constante e exclusão de miolos. `app/escala/orfa_classe.py:16-24,78-120`.
- Leitor da fotografia persistida, inclusive representação legada. `app/escala/services/leitor_celula.py:236-267`.
- Assinatura do cluster, pendências e juiz do dia do fato. `app/ponto/services/cluster_espurio.py:15-86,155-175`, `app/chamados/juizes.py:90-134,502-517`.

**Interpretação.** O balde `limiar_dia_divergente` mede o efeito isolado da precisão temporal. `grade_lavrada_x_assinatura` mede a divergência observada entre as duas respostas. A grade também classifica pares degenerados como `BATIDA_REPETIDA`, enquanto o cluster exige lâmpada apagada. `app/escala/orfa_classe.py:97-104`, `app/ponto/services/cluster_espurio.py:33-38`.

**Limite de leitura.** `pendencias(..., dias=30)` delimita os achados, mas consulta chamados vivos de qualquer idade para decidir `a_fechar`. A sonda contabiliza exclusivamente fatos do recorte. Caso a restrição alcance também toda leitura auxiliar, a alternativa é executar somente `dias_com_cluster(colab, None, hoje, 30)` e deixar `a_fechar` [nao verificado]. `app/ponto/services/cluster_espurio.py:42-80,155-175`.

**Custo esperado.** Uma consulta das células, aproximadamente quatro por colaborador investigado em `pendencias`, consultas adicionais de deduplicação, dia do fato e parcial, mais uma ou duas por tripla de competência. **Rodar na sombra.** `app/ponto/services/cluster_espurio.py:42-86,155-175`, `app/ponto/services/cartorio.py:383-450`, `app/folha/models.py:192-230`. Duração efetiva [nao verificado].

## 2. DST-ESCRITOR-FORA-DA-PORTA

A comparação será prospectiva, sobre as justificativas atualmente pendentes que os dois escritores poderão alcançar caso o fechamento seja bem-sucedido. A porta real de seleção admite `travar=False`, e a retenção possui leitor próprio. `app/ponto/services/justificativa.py:453-484,572-589`, `app/chamados/reconciliador.py:442-468`.

Incluo uma contagem histórica auxiliar pela assinatura textual que ambos os escritores gravam na justificativa. A data e o estado imediatamente anteriores à rejeição permanecem [nao verificado]. `app/ponto/services/entrada_sincronizada.py:38-47`, `app/ponto/services/triagem_batida.py:615-626`.

```python
import datetime as dt
from functools import cache
from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone
from chamados.models import ChamadoColaborador
from chamados.catalogo.motor import VIVOS
from chamados.reconciliador import retencao_da_retratacao
from colaboradores.models import Colaborador
from ponto.models import Justificativa
from ponto.services.justificativa import pendentes_do_vinculo
from ponto.janelas import janela_atual
from folha.export import competencia_entregue


def sonda():
    hoje = timezone.localdate()
    ini = hoje - dt.timedelta(days=29)

    base = Justificativa.objects.filter(
        data_turno__range=(ini, hoje)
    ).order_by()

    chs = list(ChamadoColaborador.objects.filter(
        status_local__in=VIVOS,
        modulo_origem__in=('batida_ausente', 'turno_aberto')
    ).filter(
        Q(pk__in=base.values('chamado_origem_id'))
        | Q(justificativa_relacionada_id__in=base.values('pk'))
    ).order_by())

    vinculos = pendentes_do_vinculo(chs, travar=False)

    js = {
        j.pk: j for j in vinculos
        if ini <= j.data_turno <= hoje
    }
    com = {
        c.pk: c for j, cs in vinculos.items()
        if j.pk in js for c in cs
    }
    pares = {
        (c.pk, j.pk) for j, cs in vinculos.items()
        if j.pk in js for c in cs
    }

    retidos = {
        pk for pk, c in com.items()
        if retencao_da_retratacao(c) is not None
    }

    direto = {
        (c, j) for c, j in pares
        if com[c].justificativa_relacionada_id == j
    }
    porta = {(c, j) for c, j in pares if c not in retidos}

    historico = {
        j.pk: j for j in base.filter(
            status='rejeitada',
            descricao__contains=(
                ' [Auto-rejeitada: batida real registrada em '
            )
        )
    }
    registros = {**js, **historico}

    colabs = Colaborador.objects.filter(
        pk__in={j.colaborador_id for j in registros.values()}
    ).select_related('empresa').in_bulk()

    @cache
    def entregue(emp, mes, ano):
        return competencia_entregue(emp, mes, ano)

    exportados = set()
    for pk, j in registros.items():
        emp = colabs[j.colaborador_id].empresa
        _, fim = janela_atual(j.data_turno, emp)
        if entregue(emp.pk, fim.month, fim.year):
            exportados.add(pk)

    saida = [
        ('chamados_pre_selecao', len(chs)),
        ('chamados_com_pendente_no_recorte', len(com)),
        ('chamados_retidos', len(retidos))
    ]

    def medir(rotulo, ps):
        for faixa, p in (
            ('total', ps),
            ('exportada', {(c, j) for c, j in ps if j in exportados})
        ):
            ids = {j for c, j in p}
            cd = {
                (registros[j].colaborador_id, registros[j].data_turno)
                for j in ids
            }
            saida.append((
                rotulo, faixa, 'pares_chamado_J', len(p),
                'PKs_J', len(ids),
                'colabs', len({c for c, d in cd}),
                'dias', len({d for c, d in cd}),
                'pares_colab_dia', len(cd)
            ))

    for rotulo, ps in (
        ('universo', pares),
        ('direto', direto),
        ('porta', porta),
        ('so_direto', direto - porta),
        ('so_porta', porta - direto),
        ('divergentes', direto ^ porta)
    ):
        medir(rotulo, ps)

    for faixa, ids in (
        ('total', set(historico)),
        ('exportada', set(historico) & exportados)
    ):
        cd = {
            (historico[j].colaborador_id, historico[j].data_turno)
            for j in ids
        }
        saida.append((
            'indicio_rejeicao_historica', faixa,
            'PKs_J', len(ids),
            'colabs', len({c for c, d in cd}),
            'dias', len({d for c, d in cd}),
            'pares_colab_dia', len(cd)
        ))

    return saida


try:
    with transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                'SET TRANSACTION ISOLATION LEVEL '
                'REPEATABLE READ, READ ONLY'
            )
            cur.execute("SET LOCAL statement_timeout = '20s'")
        resultado = sonda()
    print('dias_janela', 30)
    for linha in resultado:
        print(*linha)
except Exception:
    print('sonda_incompleta', 1)
```

**Conferência do código**

- Campos `Justificativa.data_turno`, `status`, `descricao`, `chamado_origem` e `colaborador`. `app/ponto/models.py:140-180`.
- Campos `ChamadoColaborador.modulo_origem`, `status_local`, `justificativa_relacionada`. `app/chamados/models.py:51-88`.
- Constante `VIVOS`. `app/chamados/catalogo/motor.py:24`.
- Seleção por origem e ponteiro e opção sem trava. `app/ponto/services/justificativa.py:453-484`.
- Retenção e critério do veredito. `app/chamados/reconciliador.py:442-468`, `app/chamados/juizes.py:2288-2333`, `app/chamados/models.py:2102-2137`.

**Interpretação.** `so_direto` conta rejeições que a retenção impediria. `so_porta` conta justificativas adicionais alcançadas pelo vínculo real. A comparação é por chamado individual, como nos dois escritores. A sonda considera o contexto exterior a um ato de aprovação e um superconjunto das cobranças que poderiam fechar. `app/ponto/services/entrada_sincronizada.py:19-47`, `app/ponto/services/triagem_batida.py:526-626`, `app/chamados/reconciliador.py:429-468`.

A sonda evita `rejeitar_justificativas_dos_chamados`, que trava e grava. A leitura do vínculo pode alcançar outras pendências dos mesmos chamados como contexto auxiliar, pois sua assinatura carece de filtro temporal. O censo é delimitado por `Justificativa.data_turno`. `app/ponto/services/justificativa.py:453-484,527-589`.

**Custo esperado.** Duas consultas iniciais incluindo a seleção de vínculos, uma de indícios históricos, uma de colaboradores, até duas por chamado com candidata e uma ou duas por tripla de competência. **Rodar na sombra.** `app/ponto/services/justificativa.py:453-484`, `app/chamados/models.py:2102-2137`, `app/folha/models.py:192-230`. Duração efetiva [nao verificado].

## 3. ENTRADA-DEPOIS-DA-EXPIRACAO

**Achado de implementação:** `turnos_do_colab` carrega o histórico apurável completo do colaborador antes de recortar os turnos apresentados. Para respeitar os 30 dias, a sonda usa `_turnos_do_colab_puro`, que é o corpo real daquela função, alimentado com batidas, células, vínculos e DNA do recorte. O pareamento é geométrico e só opera nas instâncias em memória. `app/ponto/turnos.py:1864-1964,3140-3233,1177-1200`.

A reconstrução repete o pareamento até o instante efetivo de cada E, consulta `expiracao_da_aberta` e registra a resposta da ata atual. O estado da ata quando a batida nasceu permanece [nao verificado].

```python
import datetime as dt
from collections import defaultdict
from functools import cache
from types import SimpleNamespace
from django.db import connection, transaction
from django.utils import timezone
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from escala.utils import marcos_dna_periodo
from folha.export import competencia_entregue
from ponto.janelas import janela_atual
from ponto.turnos import (
    batidas_apuraveis,
    _turnos_do_colab_puro,
    _dia_das_batidas_puro,
    expiracao_da_aberta,
    papel_por_minuto_da_ata,
    _papel_da_ata,
    data_local,
)


def sonda():
    agora = timezone.now()
    fim = data_local(agora)
    ini = fim - dt.timedelta(days=29)
    desde = timezone.make_aware(
        dt.datetime.combine(ini, dt.time.min)
    )
    grupos = defaultdict(set)

    @cache
    def entregue(emp, mes, ano):
        return competencia_entregue(emp, mes, ano)

    def anota(chave, b, dia):
        emp = b.colaborador.empresa
        _, final = janela_atual(dia, emp)
        grupos[chave].add((
            b.pk, b.colaborador_id, dia,
            entregue(emp.pk, final.month, final.year)
        ))

    lote = defaultdict(list)
    qs = batidas_apuraveis(None, desde, agora).select_related(
        'colaborador__empresa'
    ).order_by('colaborador_id', 'timestamp', 'pk')

    for b in qs:
        lote[b.colaborador_id].append(b)

    cels = celulas_do_periodo(list(lote), ini, fim)
    escalas = escalas_do_periodo_por_colab(
        list(lote), ini, fim,
        mais=[c.escala_geradora_id for c in cels.values()]
    )

    for cid, bs in lote.items():
        cels_c = {
            d: c for (i, d), c in cels.items() if i == cid
        }
        ecs = escalas.get(cid, ())
        dna = marcos_dna_periodo(cid, ini, fim, celulas=cels)

        def julga(marcas, ultimo_dia):
            cels_ate = {
                d: c for d, c in cels_c.items()
                if d <= ultimo_dia + dt.timedelta(days=1)
            }
            return _turnos_do_colab_puro(
                cid, ini, ultimo_dia, marcas, cels_ate,
                ecs, escalas, marcas[-1].timestamp,
                lambda: dna or None
            )

        dias = _dia_das_batidas_puro(
            julga(bs, fim),
            {b.pk: data_local(b.timestamp) for b in bs}
        )
        ata = papel_por_minuto_da_ata(
            cid, ini, fim, celulas=cels_c,
            batidas=bs, escalas=escalas
        )

        es = [b for b in bs if b.tipo == 'E']
        seguinte = {
            a.pk: z.timestamp for a, z in zip(es, es[1:])
        }

        for i, b in enumerate(bs):
            anota('batidas', b, dias[b.pk])
            if b.tipo != 'E':
                continue

            turnos = julga(bs[:i+1], data_local(b.timestamp))
            dia = _dia_das_batidas_puro(
                turnos, {b.pk: data_local(b.timestamp)}
            )[b.pk]

            anota('E_gravada', b, dia)
            if data_local(b.timestamp) < ini + dt.timedelta(days=2):
                anota('E_borda_esquerda', b, dia)

            ts = seguinte.get(b.pk)
            nova_E = (
                ts is not None
                and ts - b.timestamp <= dt.timedelta(hours=12)
            )
            if nova_E:
                anota('E_seguida_E_12h', b, dia)

    

[truncado em 20000 de 24595 caracteres]

## 20/12 02:55 · sessao 956a4948711c · BO-ROTULO-FILA-DO-VERIF-C6 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: conferir os quatro itens de fila | onde: app/chamados/views.py:1436

A volta informa 20.947 testes, zero vermelhos, zero fora da catraca e Ruff verde. (`x_5_volta.txt:1`) [nao verificado]

## 1. Porta de reabrir

| Usuário | Resultado do POST |
|---|---|
| Colaborador sem área | Recusado |
| Colaborador de área compatível ou incompatível, sem perfil gestor | Recusado |
| Gestor com `gerir_chamados` | Passa, independentemente da área |
| Gestor sem `gerir_chamados` | Passa se `pode_agir_chamado` autorizar |
| Superusuário com `is_staff=True` | Passa |
| Superusuário sem staff nem grupo gestor | Recusado |
| Anônimo | Redirecionado ao login |

Fontes: `app/chamados/views.py:27`, `:38`, `:1415`, `:1436`, `:1453`, `app/chamados/utils.py:52`, `app/colaboradores/mixins.py:322`.

Os gestores que possuem o botão Reabrir na tela continuam autorizados. Tanto o modal quanto o detalhe já exigiam a condição contextual e eram protegidos pelo perfil gestor. (`app/chamados/views.py:398`, `:907`, `app/templates/chamados/partials/modal_fio.html:125`, `:407`, `app/templates/chamados/detalhe_local.html:276`, `:321`)

**FILA 1 — Superusuário sem staff.** Um superusuário sem grupo gestor passava pelo antigo POST via `tem_acao`, mas agora recebe a recusa antecipada. A alteração de perfil também pode retirar `is_staff` sem alterar `is_superuser`. Esse cenário já era impedido de acessar o modal pela tela. Ocorrência em produção [nao verificado]. (`app/core/credenciais.py:139`, `app/colaboradores/mixins.py:328`, `app/chamados/views.py:38`, `:907`, `:1436`)

## 2. Dados entregues na recusa

- HX recebe 204, corpo vazio e `HX-Trigger` contendo somente a mensagem fixa de recusa. (`app/core/respostas.py:167`, `app/chamados/views.py:1437`, `:1455`)
- POST nativo recebe 302 para Meu Atendimento e mensagem fixa. O destino explícito prevalece sobre o `next_url` enviado. Meu Atendimento consulta o colaborador autenticado. (`app/core/respostas.py:79`, `:172`, `app/chamados/views.py:594`, `:1455`)
- A recusa antecede a montagem do fio, a reabertura e o push. (`app/chamados/views.py:1436`, `:1454`, `:1479`, `:1508`)
- Para o colaborador recusado, chamado existente e inexistente produzem a mesma resposta, pois a guarda precede a busca. (`app/chamados/views.py:1436`, `:1441`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:214`)

**FILA 2 — Igualdade parcial das recusas.** Um gestor financeiro sem `gerir_chamados` recebe 204/302 ao pedir um chamado existente da supervisão, mas 404 se o chamado inexiste. Há distinção de existência, embora esse gestor já tenha permissão de visualização. O teste de igualdade cobre somente o colaborador comum. (`app/chamados/views.py:1441`, `:1454`, `:907`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:214`)

## 3. Censo das demais rotas

| Rota | Guarda efetiva | Referência |
|---|---|---|
| `detalhe_local` | Gestor ou titular. Atos administrativos exigem gestor e área | `app/chamados/views.py:394`, `:455`, `:491` |
| `fio_colaborador` | Gestor; atos contextuais exigem área | `app/chamados/views.py:697`, `app/chamados/services/fio.py:826`, `:987` |
| `modal_fio` | Mesma guarda do fio | `app/chamados/views.py:907`, `:989` |
| `atribuir_chamado` | Gestor e área | `app/chamados/views.py:1048`, `:1053` |
| `cobrar_chamado`, `cobrar_massa`, `validar_inline` | Ação `gerir_chamados` e área | `app/chamados/views_cobrar.py:25`, `:31`, `:64`, `:92`, `:149`, `:157` |
| `arquivar_chamado`, `desarquivar_chamado`, `arquivar_lote` | Ação `gerir_chamados` e área | `app/chamados/views_arquivar.py:28`, `:34`, `:58`, `:64`, `:109`, `:149` |
| `validar_lote`, `proposta_lote`, `lote_contagem`, `lote_preview`, `validar_lote_tela` | Ação `gerir_chamados` e supervisão | `app/chamados/views_cobrar.py:267`, `:268`, `:300`, `:301`, `:356`, `:368`, `:378`, `:400` |
| `cobrar_dia` | Ação `regularizar_batida` e supervisão | `app/chamados/views_cobrar.py:334`, `:338` |
| Regularização externa administrativa, seis rotas | Gestor e supervisão | `app/chamados/views_regularizacao.py:22`, `:28`, `:44`, `:66`, `:80`, `:142`, `:160` |

A exceção de leitura é `detalhe_local`: o titular pode entrar e o contexto consulta `pode_agir_chamado`. A própria rota protege os verbos administrativos, inclusive a mudança de status. (`app/chamados/views.py:398`, `:455`, `app/chamados/services/acoes_chamado.py:318`, `:426`)

Nenhuma outra porta administrativa encontrada nesse censo concede o ato exclusivamente pelo juiz contextual.

## 4. Outras recusas que devolvem fio

Existem respostas de erro com fio completo para gestores que possuem autorização de leitura.

- Fio/modal, quando a área impede validação, correção ou reabertura administrativa. (`app/chamados/services/fio.py:754`, `:826`)
- Modal, quando uma ação de geofence ou resposta rápida é recusada. (`app/chamados/services/fio.py:801`, `:987`, `app/chamados/views.py:917`, `:989`)
- Encerramento administrativo de disputa, quando a porta retorna `RecusaDaPorta`. A autorização administrativa antecede a busca. (`app/chamados/views_disputa_admin.py:38`, `:64`, `:77`, `:108`)

O colaborador comum é barrado antes dessas renderizações. (`app/chamados/views.py:697`, `:907`, `app/chamados/views_disputa_admin.py:38`)

Outro vazamento de fio para usuário sem autorização de leitura [nao verificado].

## 5. Testes existentes alterados [nao verificado]

**Ambos preservam suas provas.**

- `test_f5_v5_guarda_sob_trava`: acrescentar `is_staff` permite alcançar a trava. Permanecem as asserções de que a trava foi executada, a resposta foi preservada, nenhuma reabertura foi gravada e o resultado recusou o ato. (`app/chamados/tests/test_f5_v5_guarda_sob_trava.py:49`, `:56`, `:69`)
- `test_saida_noturna_c45_sem_banco`: o stub de `_is_gestor` permite alcançar a porta examinada. Permanecem as verificações do terminal legado, da competência entregue e da reabertura somente da irmã corrigível. (`app/chamados/tests/test_saida_noturna_c45_sem_banco.py:335`, `:431`, `:447`, `:499`)

O diff fornecido em `x_7_delta.patch` altera somente a preparação desses dois testes. [nao verificado]

## 6. RED e mutantes

| Prova | Resultado informado | Motivo da morte |
|---|---|---|
| Controle | 242 passaram | `x_4_placar.txt:1` |
| RED | 10 falhas | Compatível com a porta anterior |
| M1 | 6 falhas | [nao verificado] |
| M2 | 2 falhas | [nao verificado] |
| M3 | 2 falhas | [nao verificado] |
| M4 | 1 falha HX | Compatível com a remoção de `pode_agir_map` |

Resultados em `x_4_placar.txt:2`, `:3`, `:4`, `:5`, `:6`.

O RED tem contraprova estática. Sem a nova guarda, um colaborador sem área passa pelo juiz contextual. O teste exige recusa e preservação integral do estado. (`app/chamados/utils.py:59`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:86`, `:112`)

M4 tem mordida identificável. Remover a condição de área desenha o bloco que o teste exige estar ausente para `gerir_c6`. (`app/templates/chamados/partials/modal_fio.html:125`, `:162`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:150`)

**FILA 3 — Prova incompleta dos mutantes.** O placar fornece nomes e contagens de falhas. Faltam os diffs de M1–M3 e as asserções efetivamente responsáveis por cada morte. Por exemplo, as duas falhas de M3 são compatíveis com uma diferença de status entre existente e inexistente, mas a linha da asserção que falhou [nao verificado]. (`x_4_placar.txt:5`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:214`)

Na alteração de produção examinada, permanecem os juízes existentes de permissão, reabertura e seleção da disputa. Nenhum novo escritor, derivação de domínio, leitura de relógio ou significado de campo foi introduzido. (`app/chamados/views.py:1433`, `:1453`, `:1459`, `:1473`)

## 7. Nota acrescentada na rc3

**FILA 4 — A fixture reproduz o caminho feliz da nota, mas o POST não garante sua presença.**

O POST real chama o escritor que registra a resposta e posteriormente tenta anexar o texto com pergunta e resposta ao chamado. (`app/chamados/views.py:1316`, `app/chamados/services/disputa_emissao.py:1773`)

A fixture usa a mesma porta de nota e reproduz o conteúdo de uma primeira resposta textual gravada com sucesso. O modal lê esse conteúdo mesmo sem o bloco administrativo. (`app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:39`, `app/templates/chamados/partials/modal_fio.html:503`, `:515`)

Há duas diferenças relevantes.

- O POST real fornece autor, referência e deduplicação, ausentes na fixture. (`app/chamados/services/disputa_emissao.py:1782`, `app/chamados/services/nota.py:94`)
- A nota real é best-effort. Se a gravação falhar, a exceção é registrada e o escritor retorna sucesso mesmo assim. A fixture insere a nota incondicionalmente, portanto seu assert de visibilidade passa nesse cenário preparado. (`app/chamados/services/disputa_emissao.py:1784`, `:1786`, `:1788`)

A fixture é adequada para testar a autorização sobre um fio que contém a nota. A presença universal dessa nota após respostas reais em produção [nao verificado].

**Limites da verificação:** hash da cópia via Git [nao verificado]. Algumas janelas de leitura excederam o limite solicitado, em `app/chamados/views.py:754` e `:1265`. Nenhum arquivo foi criado, editado ou apagado.

## 20/12 02:54 · sessao 8217a94d8f3f · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e conferir mutantes | onde: app/api/views.py:1121

## 1. Cura entregue

- `status_display` passa a consumir `rotulo_para_pessoa` com `aguarda_o_colaborador`, sobre as perguntas do cartão do fio, em todos os estados. `app/api/views.py:1094,1121`.
- Reutilização por PK das instâncias julgadas pela consulta do app, conservando a pergunta original quando ausente desse mapa. `app/api/views.py:1008-1011,1094`.
- A disponibilidade de correção aproveita essas mesmas instâncias. `app/api/views.py:1156`.
- O selo AST recebeu as novas dependências. O selo dos sete estados dispensou alterações. `app/folha/tests/test_os6_botao_do_dia_c6.py:301-326`, `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-90`.

## 2. Consultas antes e depois

Contagem por leitura estática do caminho.

| Caminho | Antes | Depois |
|---|---:|---:|
| Rótulo sem perguntas | 0 | 0 |
| Rótulo com perguntas de memo válido | 0 | 0 |
| Correção de cartão datado, competência aberta, memo inicialmente frio | 2 | 0 |
| Pergunta de conversa morta por identidade | 0 adicionais | 0 adicionais |

A estimativa para a fixture datada de R10 é **14 → 12 consultas**, excluindo autenticação e middleware, nas condições de empresa inicialmente fria, competência aberta e um cartão. `app/chamados/services/pergunta_no_app.py:50-79`, `app/chamados/juizes.py:936-976,1146-1208`, `app/api/views.py:996-1020,1101-1156`.

**Limite do caminho frio:** perguntas ausentes da consulta continuam submetidas ao C6. Uma pergunta validada tem custo adicional zero. Uma pergunta datada pode exigir uma consulta de empresa e uma de tranca por competência ainda fria. Em competência trancada, a busca de toque pode exigir uma consulta de usuário de sistema por memo e de uma a cinco consultas por pergunta efetivamente julgada, conforme os vínculos e as etapas alcançadas. Os caminhos de classificação de falta e testemunha de materialização têm custo variável. `app/chamados/juizes.py:1146-1208,1378-1508,1595-1687`.

Contagem integral em execução [nao verificado].

## 3. REDs entregues

| Caso | Referência em `app/api/tests/test_rotulo_da_espera_no_app.py` |
|---|---|
| R1 — Aberto e em análise | 99 |
| R2 — Resolvido, fechado e demais estados | 107 |
| R3 — Instante e texto | 116 |
| R4 — Instante sem texto | 123 |
| R5 — Duas perguntas vivas | 131 |
| R6 — Morte pelo C6 e julgamento da pergunta ausente | 140 |
| R7 — Destino e fallback para container | 155 |
| R8 — Disputa fechada | 168 |
| R9 — Paridade pela pílula renderizada e eleição de disputa | 76, 84, 175 |
| R10 — Uma e cinco perguntas datadas, contagem de consultas e julgamentos frios | 200, 211 |

Todos usam `TestCase`, relógio congelado e GET real da API. `app/api/tests/test_rotulo_da_espera_no_app.py:26-27,71-90`.

## 4. Mutantes para o Code

| Mutante | Trecho a trocar | RED esperado |
|---|---|---|
| Retirar predicado | Em `app/api/views.py:1121`, trocar `rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_cartao))` por `rotulo_para_pessoa(c.status_local)` | R1, R2, R4 |
| Trocar universo | Em `app/api/views.py:1094`, trocar `perguntas_do_fio.get(c.pk, ())` por `perguntas_por_chamado.get(c.pk, ())` | R9, disputa aberta não eleita |
| Restringir estados | Em `app/api/views.py:1121`, condicionar o predicado a `c.status_local in ('aberto', 'em_analise')` | R2 |
| Ignorar pergunta ausente | Em `app/api/views.py:1094`, acrescentar `if p.pk in perguntas_julgadas` à compreensão | R6, chamada do C6 ausente |
| Retirar reutilização do memo | Em `app/api/views.py:1094`, substituir a compreensão por `list(perguntas_do_fio.get(c.pk, ()))` | R10, julgamento frio repetido |

Resultados dos mutantes [nao verificado].

## 5. Conferência e comando de certificação

`python3 -m py_compile` concluiu com rc 0 nos quatro arquivos do brief. Os bytecodes temporários foram removidos. `git diff --check` sem apontamentos.

Comando para execução pelo Code, pela porta da pista (`bin/suite.sh:27-32`).

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh \
  --dir /home/ronald/wt-codex-bo-rotulo-fila-do-verif-rf2-024700 \
  --only "api.tests.test_rotulo_da_espera_no_app chamados.tests.test_rotulo_do_estado_nos_leitores folha.tests.test_os6_botao_do_dia_c6" \
  --parallel 1
```

Diff restrito a `app/api/views.py`, `app/folha/tests/test_os6_botao_do_dia_c6.py` e ao novo teste `app/api/tests/test_rotulo_da_espera_no_app.py`.

**Verde refere-se à compilação.** Suite, RED e morte dos mutantes permanecem [nao verificado], para certificação pelo Code e verificador opus. [nao verificado]

## 20/12 02:54 · sessao 18438485c94e · - · - · origem=Ronald (tmux)

- O C6 precisa de proteção contra escrita indireta. O caminho da tranca chama `get_user_sistema()`, que usa `get_or_create`. Consulte previamente `User.objects.only('pk').get(username='sistema').pk` e use `tranca_em_lote(sistema_pk=...)`. Dentro desse contexto, `tranca_da_consulta(perguntas)` também concentra as consultas da tranca. (`app/core/utils.py:6-18`, `app/chamados/juizes.py:1395-1409`, `:1308-1346`)
- `pergunta_viva(p, agora=agora)` usa `DecisaoPergunta.composta`, que aproveita `prefetch_related('decisoes')`. Sua avaliação utiliza a FK original `p.celula`. (`app/chamados/juizes.py:936`, `:1595-1665`, `app/chamados/models.py:4852`, `:5024-5055`, `:5150-5163`)
- `periodos_do_dia(cel, None, com_intervalo=False, conferir_tipo_nominal=True)` verifica a correspondência DNA/ata, inclusive quantidade, horas e tipos dos marcos. O retorno contém `desalinhado`, `papeis` e `nao_sei`, este último listando chaves com estado de lâmpada indeterminado. Sem marcos nominais ou com ata incompleta, retorna `desalinhado=True`, salvo forma posicional reconhecida do intermitente. Para a sonda, exigir `papeis` preenchidos, `desalinhado=False` e `nao_sei` vazio. Função expressamente de leitura e sem motor. (`app/ponto/juiz_batida.py:225-235`, `:249-299`, `:321-350`)
- `motivos_pela_ata` devolve `[]` também sem marcos vencidos ou sem testemunha, portanto seu vazio isolado é insuficiente. `_marcos_faltantes` fornece estado explícito da leitura e é a alternativa quando falta ata. (`app/chamados/services/fabrica_da_celula.py:52-74`, `app/chamados/services/declaracao_texto.py:87-144`)
- Desabilitar temporariamente logging protege a saída. O C6 pode alcançar `_tipo_pelo_marco`, que registra resposta pessoal em caso de divergência. `engolidos()` permite detectar contadores alterados durante avaliações. (`app/chamados/services/materializacao.py:583-591`, `app/core/observ.py:60-82`)
- Custo esperado por lote: duas consultas de perguntas e decisões, uma de trilha de nascimento, uma de células para cruzamento, uma por empresa/competência na tranca e até cinco consultas de toque humano. (`app/chamados/models.py:5038`, `app/chamados/juizes.py:1133-1137`, `:1197-1218`, `:1448-1503`) Avaliações sem veredito podem carregar todo o histórico de batidas, células e vínculos de cada colaborador. O pareador utiliza constantes do motor sem executá-lo. Recomendo a sombra. (`app/ponto/turnos.py:1447-1451`, `:1710-1715`, `:3140-3233`) Volume real e duração [nao verificado].

## 20/12 02:53 · sessao 82c2f0af4d9e · - · - · origem=Ronald (tmux)

- `CelulaDia.marcos_presentes(dna['marcos'])` fornece os marcos previstos. `MARCO_DA_PERGUNTA` e `CelulaDia.PARES_PAUSA_DNA` identificam todas as pontas cobertas pelo motivo. A retirada comprovada exige existência anterior e ausência atual de todas as pontas daquele motivo. `app/escala/models.py:1810`, `:1830`, `app/chamados/juizes.py:996`, `:1043`.
- A ata deve ser posterior à regeneração, conter lâmpadas correspondentes ao DNA atual e apresentar estados conhecidos. `app/ponto/portas/celula.py:1722`, `:1817`, `app/ponto/services/cartorio.py:630`, `app/ponto/marcos.py:20`.
- `vencidos_no_instante(colab, cel, hoje, agora)` alimenta `motivos_pela_ata(colab, cel.data, vencidos=venc)`. Ambas são leitoras, com registro de diagnóstico no caminho de ata ausente ou erro. `app/chamados/services/fabrica_da_celula.py:38`, `:52`, `app/chamados/services/disputa_emissao.py:992`.
- `marcos_inexistentes` pode confirmar a ausência dos antigos marcos na ata, recebendo uma projeção em memória dos pares tipo/hora anteriores. `app/ponto/services/lastro.py:100`.
- Perguntas de `origem_marco='batida_sem_par'` seguem outra testemunha de materialização. `app/chamados/juizes.py:1027`.
- Alcance atual e tempo efetivo das consultas [nao verificado].

## 20/12 02:53 · sessao 73eeec75200c · - · - · origem=Ronald (tmux)

`competencia_do_dia_entregue(dia, empresa, memo=None)` é uma composição de leitura segura dos dois juízes reais. Use a empresa carregada por `select_related('disputa__colaborador__empresa')` e um dicionário `memo` comum. O custo é de uma a duas consultas para cada tripla distinta empresa/mês/ano. (`app/chamados/services/vigia_fio.py:839`, `app/ponto/janelas.py:49`, `app/folha/export.py:668`, `app/folha/models.py:203`)

A classificação respeita o corte da empresa e a vigência da exportação, inclusive revogação. (`app/ponto/janelas.py:72`, `app/folha/export.py:703`)

A leitura de `motivos_pela_ata` exige cuidado porque `[]` pode representar testemunha insuficiente e seu caminho pode emitir logs. A alternativa é consultar `_marcos_faltantes` diretamente, preservando seu estado de leitura, e conferir a presença do marco com `CelulaDia.marcos_presentes`. (`app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/services/disputa_emissao.py:992`, `app/chamados/services/declaracao_texto.py:87`, `app/escala/models.py:1830`)

O DNA anterior preserva somente a versão imediatamente anterior à regeneração. A identidade registrada da pergunta também não distingue inequivocamente dois intervalos. Essas limitações exigem classificação indeterminada quando faltarem testemunhas suficientes. (`app/escala/models.py:1872`, `app/chamados/services/declaracao_texto.py:49`)

## 20/12 02:52 · sessao 2c84cd270b70 · - · - · origem=Ronald (tmux)

Sonda O169 entregue ao agente principal, com comparação controlada pela `razao_da_sobra`, fotografia persistida, assinatura do cluster, pendências e competência exportada (`app/escala/orfa_classe.py:78-120`, `app/ponto/services/cluster_espurio.py:15-86,155-175`, `app/folha/export.py:668-709`).

Ressalva: `pendencias` limita os achados à janela solicitada, mas consulta chamados vivos de qualquer idade para determinar `a_fechar` (`app/ponto/services/cluster_espurio.py:55-80,155-175`). Execução, duração e resultados em produção [nao verificado].

## 20/12 02:52 · sessao a9b10b459b74 · - · - · origem=Ronald (tmux)

A sonda proposta foi encaminhada com as referências e os custos estimados.

`turnos_do_colab` consulta o histórico integral antes de recortar os resultados. A alternativa limitada a 30 dias usa diretamente seu corpo real, `_turnos_do_colab_puro`, com alimentação em lote. `app/ponto/turnos.py:1864-1878,1884-1964,3140-3233`.

A reconstrução usa os dados atualmente armazenados. O estado da ata e do cadastro no instante original, os volumes em produção e eventual dinheiro incorreto exportado permanecem [nao verificado].

## 20/12 02:52 · sessao d00e47d2d694 · - · - · origem=Ronald (tmux)

DST-ESCRITOR-FORA-DA-PORTA: sonda prospectiva sobre os últimos 30 dias de `Justificativa.data_turno`, entregue ao agente principal.

- A comparação usa `pendentes_do_vinculo(travar=False)` e `retencao_da_retratacao`, sem executar os escritores. `app/ponto/services/justificativa.py:453-484,527-589`; `app/chamados/reconciliador.py:442-468`.
- A seleção direta corresponde ao ponteiro entre as pendências retornadas pela função real. `app/ponto/services/entrada_sincronizada.py:38-47`; `app/ponto/services/triagem_batida.py:615-626`.
- A competência usa `janela_atual` e `competencia_entregue`. `app/ponto/janelas.py:72-75`; `app/folha/export.py:668-709`.
- Custo estimado de duas consultas iniciais, até duas por chamado com pendência, uma carga de colaboradores e até duas por tripla de competência. Executar na sombra. Resultado efetivo, histórico da rejeição e impacto financeiro [nao verificado].

## 20/12 02:51 · sessao d4af4b2b8866 · BO-ROTULO-FILA-DO-VERIF-RF2 · sonda · origem=Code

RESUMO: achado | proximo: fechar a medicao da entrada e corrigir as opcoes na origem | onde: app/chamados/templatetags/chamados_tags.py:98

## 1. Item 4 — Destinos recusados

| Superfície | Chamados acervo | Colabs acervo | Chamados 30 dias | Colabs 30 dias |
|---|---:|---:|---:|---:|
| Detalhe | 39.307 | 993 | 6.513 | 501 |
| Fio/modal/turno | 2.061 | 831 | 297 | 158 |

Fonte dos quatro recortes: `mede.py:15-22` (anexo e saída raspada fornecida).

**Direção do erro, válida para chamados e colabs:**

- **Detalhe:** superestima a exposição ao ignorar perfil, permissão por área e abertura efetiva da tela. O `admin_ti` tem permissões adicionais de transição. `app/templates/chamados/detalhe_local.html:374-397`, `app/chamados/catalogo/motor.py:142-155`.
- **Fio/modal:** superestima a exposição ao ignorar `pode_agir_map` e a exclusão do formulário no modo benefício. `app/templates/chamados/fio_colaborador.html:258-275`, `app/templates/chamados/partials/modal_fio.html:693-712`.
- **Turno:** superestima ainda mais. A entrada normal seleciona somente chamados de `turno_aberto`, de colaboradores com turno aberto, em estados vivos. Dos três estados contados pela sonda, somente `registrado` pertence a esse conjunto. O número específico dessa superfície é [nao verificado]. `app/ponto/views.py:389-412`, `app/chamados/catalogo/motor.py:24-33`.
- **Subestimação nas quatro contagens:** a sonda exclui o destino igual ao estado atual, embora a tela o ofereça e o motor o recuse. Também deixa de contar recusas adicionais por justificativa pendente e disputa viva. `mede.py:20`, `app/chamados/catalogo/motor.py:148-155`, `app/chamados/models.py:162-198`.
- **Recorte de 30 dias:** pode superestimar o uso humano por incluir atualizações de sistema e subestimá-lo por omitir consultas ou mensagens sem atualização do chamado. `app/chamados/services/texto.py:30-36`, `app/chamados/services/nota.py:102-113`, `mede.py:17`.

As contagens representam alcance potencial. Exposição efetiva e quantidade de dias afetados [nao verificado].

## 2. GLPI

| Período | Chamados | Colabs |
|---|---:|---:|
| Acervo | 0 | 0 |
| Mexidos em 30 dias | 0 | 0 |

Fonte: `mede.py:15-18` (anexo).

- **Subestimação possível:** tickets externos sem ponteiro local ficam fora da consulta. A abertura no GLPI e a gravação do vínculo são operações distintas. `app/chamados/services/abertura.py:99-120`.
- **Superestimação:** nenhuma expressa nos zeros observados. Existência e movimentação diretamente no GLPI [nao verificado].

## 3. Item 5 — Falta a resposta do titular

- **380 colabs.**
- **3.653 pares distintos colab/dia do fato.**
- **6 chamados sem dia.**
- **3.685 chamados**, sendo 2.024 abertos, 978 em análise, 425 resolvidos e 258 fechados.

Fonte: `mede.py:23-34` (anexo).

**Direção do erro:**

- Os 380 colabs representam a população elegível ao rótulo segundo a mesma regra de espera usada pela tela. Podem superestimar quem efetivamente o viu, pois a sonda percorre colaboradores sem exigir usuário vinculado ou acesso registrado. `app/chamados/services/fio.py:602-604`, `app/colaboradores/models.py:351`.
- Subestimação frente ao universo de perguntas pendentes: a janela exclui silenciados e módulos internos, e a carga padrão exclui disputas fechadas. Esse recorte corresponde ao atendimento do colaborador. `app/chamados/services/janela_colab.py:49-73`, `app/chamados/services/fio.py:323-337`.
- Os 3.653 pares podem **subestimar** os dias ao reduzir várias perguntas de datas distintas a um único dia por chamado e omitir os seis chamados sem data. Podem **superestimar** por atribuir datas de contexto fraco ou do chamado divergentes da pergunta. `app/chamados/juizes.py:59-142`, `app/chamados/services/fio.py:40-89`. A magnitude de cada desvio é [nao verificado].

## 4. ENTRADA-DE-OBRA — decisão sobre o item 4

- **Já faz?** A decisão de transição existe e funciona no motor. A apresentação oferece opções que ele recusa. Achado comprovado. `app/chamados/catalogo/motor.py:139-156`, `app/chamados/templatetags/chamados_tags.py:98-107`.
- **Quanto afeta?** O alcance potencial supera dez colaboradores, mas os dias afetados e a exposição efetiva são [nao verificado]. `mede.py:15-22`, `CLAUDE.md:235-236`.
- **Cabe na origem?** Sim. A correção é fazer os seletores consultarem a decisão existente, considerando o perfil. `app/chamados/models.py:133-140`.

**Decisão:** correção localizada de tela, reutilizando o motor existente. A abertura formal de obra nova ainda carece da medição de colabs/dias exigida pela ENTRADA-DE-OBRA. `CLAUDE.md:233-238`.

## 20/12 02:50 · sessao 4cdff47837c1 · RAIZ-DA-DISPUTA-REAGE-A-REGEN · leitura · origem=Code

RESUMO: achado | proximo: medir primeiro | onde: app/chamados/juizes.py:1652

## 1. JÁ FAZ? Parcialmente.

- `regenerar_celulas_vinculo` preserva o DNA anterior, grava o novo e marca as cobranças órfãs. Em seguida, `_o_chao_do_dia_mudou` chama `julgar_celula`. (`app/ponto/portas/celula.py:349`, `:373`, `:547`)
- O cartório relavra a ata, emite `EventoCelula` e chama `perguntar_pela_celula`. O consumidor do evento roda a cada minuto. (`app/ponto/services/cartorio.py:2192`, `:1171`, `app/ponto/portas/celula.py:1557`, `app/config/crons.py:429`)
- `retratar_perguntas_absolvidas_por_celula` encerra perguntas quando a célula absolve o dia inteiro, mediante consulta ao juiz `pergunta_viva`. (`app/chamados/reconciliador.py:680`, `:798`, `:849`)

**O caso que escapa:** desaparece o marco de intervalo, mas a célula continua acusando por outro motivo.

`fato_do_marco_no_espelho` devolve `None` quando o marco desaparece. O C6 mantém a pergunta viva diante de um veredito acusador. O seletor de perguntas absolvíveis exclui justamente essas células. (`app/chamados/juizes.py:1060`, `:1652`, `app/chamados/reconciliador.py:817`)

O cartório já tenta encerrar chamados cujos marcos desapareceram, mediante `marcos_inexistentes`. Entretanto, exige que todos os marcos cobrados tenham desaparecido. A atualização de `marcos_faltantes` também conserva as perguntas individualmente. (`app/ponto/services/lastro.py:100`, `app/ponto/services/cartorio.py:1879`, `app/ponto/management/commands/detectar_ausencias.py:548`)

O encerramento do chamado consulta novamente o C6 e pode recusar o fechamento enquanto houver pergunta viva. O resolver S128 também preserva essa pergunta. (`app/chamados/models.py:462`, `app/chamados/services/disputa_emissao.py:2331`)

## 2. QUANTO AFETA?

**História:** 66 abertas em 03/12, incluindo os chamados 41733 e 42642. A quantidade atual é **[nao verificado]**. (`app/docs/BACKLOG.md:2912`)

Sonda proposta, exclusivamente de leitura:

- **Model:** `PerguntaDisputa`. Filtrar `motivo` em `intervalo_saida` e `intervalo_volta`, `conversa=False`, `data_evento` preenchida até hoje. Consultar cada linha pelo juiz real `chamados.juizes.pergunta_viva`, com instante comum. (`app/chamados/models.py:3010`, `app/chamados/juizes.py:936`)
- **Prova da regeneração:** cruzar a célula do colaborador-dia, `dna_anterior`, DNA atual, `regenerada_em` e a ata posterior. Conferir o nascimento anterior à regeneração pela trilha `LogAuditoria`, ação `pergunta_emitida`, objeto `PerguntaDisputa`. (`app/ponto/portas/celula.py:349`, `app/chamados/models.py:3690`, `app/core/models.py:285`)
- **Prova do fundamento perdido:** consultar `CelulaDia.marcos_presentes`, `motivos_pela_ata` e `fato_do_marco_no_espelho`. Separar ausência comprovada do marco de falta de ata ou testemunha insuficiente. (`app/escala/models.py:1830`, `app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/juizes.py:1004`)
- **Competência:** chamar `competencia_do_dia_entregue`, que compõe `janela_atual` e `competencia_entregue`. Contar perguntas, colaboradores distintos e pares distintos colaborador-dia por empresa e competência. (`app/chamados/services/vigia_fio.py:839`)

| Competência | Colabs | Dias | Perguntas vivas indevidas |
|---|---|---|---|
| Aberta | [nao verificado] | [nao verificado] | [nao verificado] |
| Exportada | [nao verificado] | [nao verificado] | [nao verificado] |

Dinheiro exportado errado e minutos afetados: **[nao verificado]**.

## 3. CABE NA ORIGEM?

A cura proposta é no escritor da consequência da lavra. O cadastro corrigido já produz o novo DNA. Falta reavaliar individualmente a pergunta que perdeu seu fundamento. (`app/ponto/portas/celula.py:349`, `app/chamados/reconciliador.py:798`)

Reaproveitar o consumidor de `EventoCelula`, o C6 e a porta existente `DisputaSupervisao.remover_motivo`, que já admite retratação por pergunta, com trilha e preservação da conversa. (`app/chamados/reconciliador.py:1772`, `app/chamados/models.py:2441`)

A validação cadastral ou o aviso podem encaminhar o passivo ao DP, conforme a medida. (`CLAUDE.md:233`)

## 4. Obras em voo

- **INTERVALO-PRE-ASSINALADO-CONTRATO** — toca `chamados/juizes.py`. (`app/docs/RELATO.md:1686`)
- **ABONO-LE-O-CATALOGO** — toca `ponto/services/cartorio.py`, em construção a9. (`app/docs/RELATO.md:1163`, `:1749`)
- **DIA-DA-BATIDA-JUIZ-UNICO** — tem fatia de `disputa_emissao` pendente. (`app/docs/RELATO.md:1897`)

A espera original pela ACORDA fatia 2 perdeu fundamento pelo seu encerramento registrado. (`app/docs/BACKLOG.md:2409`)

## 5. Decisão proposta

**MEDIR PRIMEIRO.** A lacuna existe no código. O alcance atual ainda precisa ser demonstrado. Abaixo de 10 colaboradores e sem dinheiro exportado errado, lista ao DP. Caso contrário, fatia da RAIZ-DA-DISPUTA, pelo rito da obra dona e após conferir as dependências das obras em voo. (`CLAUDE.md:233`, `app/docs/BACKLOG.md:2147`, `app/docs/CORTES.md:744`, `:855`)

Leis e cortes aplicados: [nao verificado]

- L-001, L-003 e L-007 — origem, medida pelo juiz real e escritor único. (`app/docs/LEIS.md:59`, `:61`, `:65`)
- L-020 e L-061 — soberania da célula e consumo da ata. (`app/docs/LEIS.md:71`, `:97`)
- L-033 — furo legítimo de intervalo pode permanecer perguntado sem reter folha. (`app/docs/LEIS.md:83`)
- L-113 — respeito à guarda, à trilha e ao histórico exportado. (`app/docs/LEIS.md:160`, `:161`)
- ENTRADA-E-LACO-POR-CLASSE-1912-1600 — incorporar à obra dona quando houver dependência de juiz em unificação. (`app/docs/CORTES.md:855`)

## 20/12 02:48 · sessao 23646e20c907 · SOBRAS-O169-E4C-F5 · leitura · origem=Code

RESUMO: achado | proximo: medir impacto e aproveitar marcos existentes | onde: CLAUDE.md:233-238

**ENTRADA-DE-OBRA — SOBRAS-O169-E4C-F5**

O critério vigente manda escolher aviso, cadastro ou lista ao DP quando houver menos de 10 colaboradores afetados e nenhum dinheiro errado exportado (`CLAUDE.md:233-238`).

A cobertura dos testes foi examinada por leitura. Execução e resultado dos mutantes no hash atual [nao verificado]. [nao verificado]

| ID | Decisão | Prova | Próximo passo |
|---|---|---|---|
| O169-ATA-VAZIA-FOLGA | **Saída simples** | Já fecha corretamente. O juiz é consultado antes dos insumos (`app/ponto/services/cluster_espurio.py:23-32`, `app/chamados/juizes.py:511-517`). Os testes cobrem ata vazia e folga separadamente (`app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:64-89,107-111`). Falta a combinação exata. | Medir colaboradores e dias pelo `pendencias`, retorno `a_fechar` (`cluster_espurio.py:155-175`). Volume [nao verificado]. A origem já resolve. Acrescentar o caso de teste no próximo marco, sem novo aval. O169 pousada (`app/docs/BACKLOG.md:2113`). Outra obra no arquivo [nao verificado]. |
| O169-LIMIAR-15-DUPLO | **Medir primeiro** | Duplicação permanece (`app/escala/orfa_classe.py:14-24`, `app/ponto/services/cluster_espurio.py:33-38`). A grade compara instantes completos e exclui miolos. O chamado lê HH:MM e exige lâmpada apagada (`orfa_classe.py:78-104`, `cluster_espurio.py:33-38`). | Comparar `razao_da_sobra` com `_leitura_da_celula` e `pendencias`, contando divergências por colaborador/dia na fronteira dos 15 minutos. Volume [nao verificado]. Reutilizar `JANELA_CLUSTER_MIN` cabe como saída simples, sem aval se preservar os resultados. Unificar assinaturas com mudança de universo exige aval (`CLAUDE.md:31-32`). RAZAO pousada (`app/docs/RELATO.md:4669,4672`). Outra obra simultânea [nao verificado]. |
| E4C-F5-FILA-OPUS-B0935-SELO | **Saída simples** | Escritor restringe a operação aos IDs relidos (`app/chamados/models.py:1735-1739,1781-1791`). O selo ainda deixa passar a variante `exclude(pk__in=ids)` e limita a projeção interprocedural a um salto (`app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:281-330,381-408`). | Registrar o limite. Anexo informa A=0 e B=0 em 51.953 (`app/docs/BACKLOG.md:2481`). Repetir pelo `contar` de `app/chamados/services/vigia_ato_x_coluna.py:12-36`, discriminando colaboradores, dias e indeterminados. Medida atual [nao verificado]. Reforçar o selo no próximo marco. Ampliação do aval 1845/1945 exige Ronald (`CLAUDE.md:31-32`). Obra simultânea em `models.py` [nao verificado]. |
| E4C-F5-FILA-OPUS-B0935-COMENTARIO | **Saída simples** | Os comentários transitórios permanecem em `app/chamados/juizes.py:1579,1753`. A leitura composta já existe (`app/chamados/models.py:5150-5163`) e possui selo (`app/chamados/tests/test_e4c_f5_selo_chamada.py:189-205,251-268`). | Corrigir os dois comentários no próximo marco do arquivo, conforme a própria fila (`app/docs/BACKLOG.md:2484`). Sem novo aval. **Há obra em voo no arquivo:** INTERVALO, com VINCULO aguardando a mesma função (`app/docs/RELATO.md:1686,1733`). |
| BUG-PAR-103-MUTANTES-MAIN | **Saída simples** | `command_txt` força `exp=False`, mas o teste não afirma `exportadas=1` (`app/chamados/tests/bug_par_mutantes.py:82-84`, `test_bug_par_103.py:64-76`). No segundo mutante, o contador pode recolocar na pauta a linha sem dia retirada pelo comando (`bug_par_mutantes.py:138-140`, `app/chamados/management/commands/bug_par_103.py:59-86,143-151`). | Medir pelo `Command.handle` em dry-run e pelo contador de `materializacao.py:313-368,381-386`, deduplicando colaboradores/dias. Volume [nao verificado]. Fortalecer a primeira asserção e verificar se o segundo mutante é equivalente. Sem novo aval para correção dos testes. Obra simultânea [nao verificado]. |
| DST-ESCRITOR-FORA-DA-PORTA | **Medir primeiro** | As duas escritas diretas persistem (`app/ponto/services/entrada_sincronizada.py:32-47`, `app/ponto/services/triagem_batida.py:610-626`). A porta reúne origem e ponteiro, aplica retenção e trava (`app/ponto/services/justificativa.py:453-589`). O selo cobre somente os dois leitores originalmente migrados (`app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:128-131`). | Comparar o universo rejeitado diretamente com `pendentes_do_vinculo` sob a retenção da porta. Contar PKs divergentes, colaboradores, dias e dinheiro exportado. Tudo [nao verificado]. Cabe lista/aviso enquanto se mede. **Migração exige aval Ronald**, conforme D3 (`app/docs/BACKLOG.md:2508`). DIA tem `triagem_batida.py` no inventário (`app/docs/RELATO.md:454`), conflito no diff atual [nao verificado]. |
| ENTRADA-DEPOIS-DA-EXPIRACAO | **Medir primeiro — só registrar** | A expiração já tem juiz ancorado no fim previsto mais quatro horas (`app/ponto/turnos.py:1966-1998`). Há teste da independência do fim gravado (`app/ponto/tests/test_colabs_em_turno_stored.py:127-145`). A sugestão pode devolver E quando inexiste turno vivo (`turnos.py:2538-2566`). | Medir 30 dias por `batidas_apuraveis`, `turnos_do_colab`, `expiracao_da_aberta` e `papel_por_minuto_da_ata` (`turnos.py:2992,1864-1879,1966-1998,2300-2312`). Contar E vencida ao nascer, nova E em até 12h e correção pela ata. Volume [nao verificado]. Cabe lista ao DP. Lei somente após medida e aval Ronald (`app/docs/BACKLOG.md:3469`). DIA em voo, com interseção documentada no mesmo arquivo (`app/docs/RELATO.md:1,8763`). |

## 20/12 02:48 · sessao 01b10bf29402 · - · - · origem=Ronald (tmux)

- **E4C-F5-FILA-OPUS-B0935-SELO — saída simples.** Lacuna continua em `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:281-330,381-408`, contra a escrita real em `app/chamados/models.py:1735-1739,1781-1791`. O anexo registra A=B=0 em 51.953 perguntas (`app/docs/BACKLOG.md:2481`). Medir a frota atual por `app/chamados/services/vigia_ato_x_coluna.py:12-36`, incluindo indeterminados. Registrar o limite do selo, sem obra autônoma. Ampliação além do escopo literal exige aval (`CLAUDE.md:31`). Conflito atual no arquivo [nao verificado].

- **E4C-F5-FILA-OPUS-B0935-COMENTARIO — saída simples.** Comentários ainda presentes em `app/chamados/juizes.py:1579,1753`, apesar da composição em `app/chamados/models.py:5150-5163` e da catraca com `RESTAM` vazio em `app/chamados/tests/test_e4c_f5_selo_chamada.py:23-28,189-193`. Atualizar no próximo marco do arquivo, sem aval de lei (`app/docs/BACKLOG.md:2484`). INTERVALO toca o arquivo (`app/docs/RELATO.md:1686`).

- **BUG-PAR-103-MUTANTES-MAIN — saída simples.** Para `command_txt`, o teste precisa conferir `exportadas` (`app/chamados/tests/bug_par_mutantes.py:82-84`, `app/chamados/tests/test_bug_par_103.py:64-76`). Para `f5_sem_dia_calado`, o contador pode recolocar na pauta a linha omitida pela mutação (`app/chamados/management/commands/bug_par_103.py:63-64,81-86,143-151`). Confirmar equivalência ou escolher testemunha que diferencie os caminhos. Medir pelo DRY de `Command.handle` e por `app/chamados/services/materializacao.py:313-386`. Resultados atuais e conflito no arquivo [nao verificado]. Não exige aval para teste que preserve o comportamento autorizado.

## 20/12 02:48 · sessao 1ac6f151406a · - · - · origem=Ronald (tmux)

### DST-ESCRITOR-FORA-DA-PORTA

- **Já faz?** Não. Os dois escritores diretos permanecem em `app/ponto/services/entrada_sincronizada.py:42-47` e `app/ponto/services/triagem_batida.py:618-626`. A porta central usa a união de origem e ponteiro, exclui a justificativa em aprovação e aplica retenção (`app/ponto/services/justificativa.py:453-483,572-589`).
- O teste distingue explicitamente pendente pela origem sem ponteiro (`app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:299-308`). O selo de compartilhamento do predicado verifica apenas dois leitores (`app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:128-131`). A expressão “escritor UNICO” permanece na docstring do teste (`app/ponto/tests/test_dst_l2_jz1_c3_lote_portao.py:2-6`).
- **Quanto afeta?** Contar ocorrências `entrada_sincronizada_resolveu` e `batida_resolveu`, comparar justificativas apontadas com `pendentes_do_vinculo` e `retencao_da_retratacao`, deduplicar colaboradores e dias. Impacto e dinheiro exportado [nao verificado]. `entrada_sincronizada.py:39-47`, `triagem_batida.py:616-626`, `justificativa.py:453-483,578-586`.
- **Origem e decisão.** Medir primeiro. Cabe lista de divergências. Migrar para D3 exige aval expresso (`app/docs/BACKLOG.md:2508`). Existe porta unitária com trava por PK (`justificativa.py:507-524`). DP-LOTE já pousou (`app/docs/BACKLOG.md:2510`). Colisão atual com APP/DIA nesses arquivos [nao verificado].

### ENTRADA-DEPOIS-DA-EXPIRACAO

- **Já faz?** O juiz atual calcula expiração pelo previsto mais margem, quatro horas por padrão, e descarta aberta quando `agora > prazo` (`app/ponto/turnos.py:1966-1998`). Testes conferem a propriedade (`app/chamados/tests/test_orfas_pelo_evento.py:407-440`). Sem aberta viva, o próximo tipo sugerido pode ser E (`app/ponto/turnos.py:2538-2566`).
- **Quanto afeta?** Amostra de 30 dias de batidas apuráveis (`turnos.py:2992-3024`). Reconstituir cada E pelo corte de `turnos_do_colab(..., ate=...)` (`:1864-1879`), confrontar com `expiracao_da_aberta`, contar outra E do mesmo colaborador até 12 horas e conferir a interpretação pela ata (`:1901-1905,2300-2312`). Quantidade de colaboradores, dias, E vencidas ao nascer, correções pela ata e dinheiro [nao verificado].
- **Origem e decisão.** Medir primeiro, somente registrar. Aviso/lista ao DP é saída possível após a medida. Mudança de expiração requer novo aval (`app/docs/BACKLOG.md:3469`). DIA está em voo (`app/docs/RELATO.md:1,1902`), com conflito histórico explícito em `turnos.py` (`:8763`). Arquivos exatos da fatia atual [nao verificado].

## 20/12 02:47 · sessao cb287f74696d · - · - · origem=Ronald (tmux)

| ID | Decisão | Prova | Próximo passo |
|---|---|---|---|
| O169-ATA-VAZIA-FOLGA | Saída simples, sem aval de lei | `cluster_espurio.py:23-32` já consulta o juiz antes dos insumos. `chamados/juizes.py:511-517` reconhece folga com ata vazia. | Acrescentar o caso ao teste existente quando houver marco no arquivo. |
| O169-LIMIAR-15-DUPLO | Saída simples para a constante. Medir primeiro para unificar a assinatura. | `escala/orfa_classe.py:14-24`, `ponto/services/cluster_espurio.py:33-38`. | Reusar `JANELA_CLUSTER_MIN`. Comparar os universos antes de unificar os predicados. |

**ATA-VAZIA-FOLGA.** Testes atuais cobrem ata vazia com `trabalha=True` e folga com ata preenchida, respectivamente em `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:64-71,85-89,107-111`. O caso específico que mataria a alteração da ordem dos insumos permanece pendente. Medir colabs e dias pelo retorno `a_fechar` de `pendencias` (`app/ponto/services/cluster_espurio.py:155-175`), restritos a chamados vivos com célula `trabalha=False`, `ata={}`. Volume e impacto exportado [nao verificado]. A origem já resolve o comportamento.

**LIMIAR-15-DUPLO.** A classificação por ocorrência exclui miolos e utiliza instantes completos (`app/escala/orfa_classe.py:78-104`). O chamado utiliza HH:MM e exige lâmpada apagada (`app/ponto/services/cluster_espurio.py:33-38`). Medir diferenças por `razao_da_sobra`, `_leitura_da_celula` e `pendencias`, especialmente segundos na fronteira dos 15 minutos, miolos e virada do dia. Volume [nao verificado]. Aviso ou validação cadastral não resolve a duplicidade. Reuso da constante preservando comportamento dispensa aval de lei; mudança de universo exige aval.

**Obras em voo.** C20-O169 pousada (`app/docs/BACKLOG.md:2113`). RAZAO-DA-SOBRA pousada (`app/docs/RELATO.md:4669,4672`). Nenhuma delas consta da ordem viva atual (`app/docs/BACKLOG.md:9`). Outras intervenções simultâneas nesses arquivos [nao verificado].

## 20/12 02:45 · sessao d883df70724c · BO-ROTULO-FILA-DO-VERIF-RF2 · censo · origem=Code

RESUMO: achado | proximo: completar alcance por dia do fato e decidir o movimento GLPI | onde: app/api/views.py:1116

# Dossiê BO-ROTULO-FILA-DO-VERIF-RF2

## 1. Mapa

### Item 5 — Rótulo contextual na API

**Já faz parcialmente.** A cópia cb2 já consome o vocabulário compartilhado. O mapa literal mencionado em `medida.md` foi substituído por `rotulo_para_pessoa`. Persiste a omissão do contexto da pergunta. `app/api/views.py:988,1113-1116`.

Consequentemente, a divergência textual adicional dos 8.787 chamados relatada no anexo não pode ser atribuída à implementação atual. A equivalência entre a produção sondada e cb2 é [nao verificado].

| Caminho | Autoridade consultada |
|---|---|
| Detalhe local e GLPI | `app/chamados/views.py:223-240,291,584` |
| Meu Atendimento | `app/chamados/views.py:601-604` |
| Carga das perguntas por chamado | `app/chamados/services/fio.py:298-349` |
| Pergunta esperando texto | `app/chamados/services/fio.py:226-252` |
| Vitalidade C6 | `app/chamados/juizes.py:1595-1687,1707-1720` |
| Apresentação do rótulo | `app/chamados/services/verbos.py:162-167` |
| API | `app/api/views.py:989-1013,1090,1116` |

A API já carrega dois universos:

- `perguntas_do_fio`, produzido pela mesma carga dos detalhes web, utilizado pela disponibilidade de correção. `app/api/views.py:1005,1151`.
- `perguntas_por_chamado`, produzido da partição `pendentes + historico`, restringido a disputas abertas e agrupado pela âncora canônica. Suas perguntas já passaram pelo C6. `app/api/views.py:1006-1013`, `app/chamados/services/pergunta_no_app.py:65-79,106-118`.

**Por que o predicado ficou de fora?** O comentário registra a preocupação com as consultas à tranca e ao dia da pergunta. Essa preocupação possui fundamento no caminho frio do C6, que consulta competência, toque administrativo, classificação de falta e, conforme o caso, testemunha de materialização. `app/api/views.py:1114-1115`, `app/chamados/juizes.py:1092-1120,1595-1687`.

#### Contagem de consultas

| Alternativa | Consultas adicionais do rótulo |
|---|---:|
| Implementação atual | 0 |
| Chamar `aguarda_o_colaborador` sobre `perguntas_do_fio` ainda frias | Variável, podendo crescer por pergunta. |
| Chamar a mesma função sobre as instâncias já julgadas por `consulta_do_app`, com memo válido | 0, pela leitura estática do caminho. |

Fundamento: `app/chamados/juizes.py:936-976`, `app/chamados/models.py:5024-5056,5150-5163`, `app/chamados/services/pergunta_no_app.py:50-79`.

A carga das decisões já usa prefetch. O selo existente de memoização exige zero consultas na segunda e terceira avaliações da mesma pergunta. Outro selo exige exatamente **10 consultas para uma ou cinco perguntas**, no cenário de competência trancada e memo frio. `app/chamados/tests/test_selo_memo_pergunta_viva.py:170-181`, `app/chamados/tests/test_e3_v4_orm.py:86-99`.

Há uma diferença importante de universo. O fio carrega perguntas das disputas abertas eleitas por container. A consulta do app parte das perguntas vivas do colaborador, inclusive de disputas que podem ficar fora daquela eleição. `app/chamados/services/fio.py:137-183,260-349`, `app/chamados/services/pergunta_no_app.py:50-79`.

**Encaixe proposto:** usar a identidade das perguntas do cartão web e aproveitar as instâncias correspondentes já julgadas pela consulta do app. Assim, o predicado continua sendo `aguarda_o_colaborador`, com expectativa de **0 → 0 consultas adicionais** em uma mesma fotografia de leitura. A contagem integral do GET antes/depois e a equivalência em execução são [nao verificado].

#### Resolvido e fechado

**DECIDIDO PELA LEI: devem mostrar a espera quando existe pergunta viva, sem resposta, no universo visível do titular.**

A pergunta tem vida própria, julgada pelo C6. O corte FIO-LE-O-JUIZ determina que sua vitalidade depende do fato. A disputa fechada possui tratamento específico e suas perguntas ficam fora do fio do colaborador. `app/docs/CORTES.md:530,536`, `app/chamados/services/fio.py:321-344`.

O web já aplica essa regra:

- O rótulo contextual prevalece sobre qualquer `status_local`. `app/chamados/services/verbos.py:162-167`.
- Os dois detalhes apresentam a espera e o link de resposta ao titular. `app/templates/chamados/detalhe.html:38-51`, `app/templates/chamados/detalhe_local.html:45-58`.
- Meu Atendimento apresenta o formulário pela vitalidade da pergunta. O selo existente cobre inclusive destino cancelado com pergunta viva. `app/templates/chamados/partials/_card_atendimento.html:84-91`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:366-393`.

Portanto, os **425 resolvidos e 258 fechados, totalizando 683 chamados**, entram no alcance da cura contextual, conforme a medição fornecida em `medida.md`, item 5 (referência `mede.py:22-32`).

A autorização para responder ao questionário tem porta própria, independente do campo `pode_responder` do chamado. `app/api/views.py:1122,2540-2594`.

### Item 4 — Movimento oferecido e recusado

**Já faz no servidor.** `pode_transicionar` delega a geometria de estados ao motor. O seletor compartilha apenas os nomes dos movimentos. `app/chamados/models.py:133-165`, `app/chamados/templatetags/chamados_tags.py:98-108`.

O caminho local atravessa:

1. Perfil e autorização por área. `app/colaboradores/mixins.py:154-179`, `app/chamados/utils.py:68-81`.
2. Resposta livre do detalhe ou resposta rápida do fio/modal. `app/chamados/services/acoes_chamado.py:292-339`, `app/chamados/services/fio.py:980-1005`.
3. `transicionar_com_pauta`. `app/chamados/services/fecho_runtime.py:146-190`.
4. Matriz humana, guardas do model e escritor único. `app/chamados/catalogo/motor.py:100-108,140-155`, `app/chamados/models.py:143-289`.

As guardas adicionais incluem justificativa pendente, disputa viva, pergunta ancorada viva e premissa do furo ainda irregular. A oferta obtida apenas da matriz resolve a divergência de estado/perfil, preservando a necessidade dessas guardas. `app/chamados/models.py:168-231`.

A mensagem pode ser gravada antes de a transição ser recusada. `app/chamados/services/acoes_chamado.py:297-337`, `app/chamados/services/fio.py:990-1002`.

**GLPI:** o formulário anuncia quatro movimentos. Seu POST consome `conteudo` e chama exclusivamente `adicionar_followup`, cuja requisição ao GLPI contém comentário. Há ainda uma divergência de identidade a cobrir no RED: o formulário passa o PK local, enquanto a rota recebe `ticket_id`. `app/templates/chamados/detalhe.html:127-140`, `app/chamados/urls.py:13`, `app/chamados/views.py:304-339`, `app/chamados/glpi_client.py:219-230`.

## 2. Censo fechado

### Produtores e consumidores de `status_display`

| Papel | Arquivo e linha |
|---|---|
| Produtor de chamados v2 | `app/api/views.py:1116` |
| Produtor de ausências | `app/api/views.py:1846` |
| Produtor de histórico de justificativas | `app/api/views.py:2019` |
| Produtor de férias | `app/api/views.py:2171` |
| Produtor de benefícios | `app/api/views.py:2204` |
| Consumidor, teste dos sete estados e mutação do vocabulário | `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-90` |
| Consumidor, contrato AST do serializador | `app/folha/tests/test_os6_botao_do_dia_c6.py:300-325` |
| Consumidor, contrato de ausências | `app/api/tests/test_a4_ausencia_aberta_api.py:92-103` |

A varredura por `status_display`, `statusDisplay` e `StatusDisplay`, incluindo arquivos ocultos e ignorados, encontrou esses produtores e consumidores diretos. O contrato HTTP dos chamados está em `app/api/urls.py:73`. A v1 retorna 410 e redirecionamento informativo para a v2. `app/api/views.py:867-872`.

Código-fonte nativo Android/iOS e contrato OpenAPI contendo esse campo não foram encontrados na cópia. Existe referência a repositório nativo separado. O consumo efetivo e a apresentação do campo nos clientes distribuídos são [nao verificado]. `app/docs/[nome]-IOS-PASSO6.md:383-386`.

### Todos os seletores `novo_status`

| Arquivo | Destinos fixos atuais | Condição de apresentação |
|---|---|---|
| `app/templates/chamados/detalhe_local.html:374-404` | 4 | Gestor autorizado pela área |
| `app/templates/chamados/detalhe.html:122-145` | 4 | Gestor, chamado diferente de fechado |
| `app/templates/chamados/fio_colaborador.html:256-280` | 3 | Local, diferente de fechado, área autorizada |
| `app/templates/chamados/partials/modal_fio.html:693-719` | 3 | Local, diferente de fechado, área autorizada e fora do modo benefício |
| `app/templates/chamados/partials/painel_chamado_turno.html:64-86` | 3 | Diferente de fechado, em painel restrito a gestor |

Os quatro destinos são `em_analise`, `resolvido`, `fechado`, `aberto`. Os seletores de três omitem `aberto`. Todos consomem `opcao_mover`. `app/chamados/services/verbos.py:125-146`, `app/chamados/templatetags/chamados_tags.py:98-108`.

Existem ainda dois exemplares históricos em fixtures:

- `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:393-398`.
- `app/chamados/tests/fixtures/rota_b_legacy/modal_fio.html:696-701`.

O selo atual fixa os conjuntos e a ordem dos cinco seletores e inspeciona o DOM após JavaScript, inclusive GLPI disponível/indisponível, Central, turnos abertos e modo benefício. Precisará acompanhar a mudança da regra de oferta. `app/chamados/tests/test_bo_rotulo_encerrado.py:72-80,136-143,369-417`.

### Demais arquivos de contratos lidos

| Arquivo | Contrato relevante |
|---|---|
| `app/api/tests/test_chamados_v2_destino.py:55-81` | Destino, fallback para pai e correção em terminal |
| `app/api/tests/test_api_chamado_anexo_pendente.py:42-54` | Oferta de anexo |
| `app/api/tests/test_f2_teto_consultas_app.py:48-61` | Teto de consultas das perguntas |
| `app/chamados/tests/test_e3_v4_orm.py:42-99` | Partição C6 e custo |
| `app/chamados/tests/e3_mutantes.py:44-51` | Mutações que retiram C6 ou respondidas da API |
| `app/chamados/tests/test_e3_leitores_fio_disputa.py:149-170` | Disponibilidade de correção |
| `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:395-479,552-566,728-737` | Eleição, titularidade, disputa externa e ordem |
| `app/chamados/tests/test_c1_janela_colab.py:1-7` | Janela única |
| `app/chamados/tests/test_c2_endpoints_janela.py:59-84` | Contrato AST da janela |
| `app/chamados/tests/test_o318_dia_misto_projecao_por_marco.py:235-248` | Projeção compartilhada |
| `app/chamados/tests/test_rotulo_do_estado_um_nome.py:144-164,350-447` | Rótulo contextual, destino e porta |
| `app/chamados/tests/test_e3_item1b.py:90-103` | Instante sem texto |
| `app/chamados/tests/test_f6_u7b_aguardando_so_vivas.py:25-42` | Pergunta morta |
| `app/chamados/tests/test_motor_invariantes.py:27-35` | Paridade model/motor |
| `app/chamados/tests/test_transicoes.py:57-92` | Matriz humana |
| `app/chamados/tests/test_paridade_fio_modal_f8.py:38-54` | POST efetivo nos gêmeos |
| `app/folha/tests/test_os6_botao_do_dia_c2.py:98-103` | Disponibilidade do formulário |
| `app/ponto/tests/test_contract_no_batida_date.py:151-152` | Data usada para ordenação |

## 3. Leis herdadas

| Lei | Obrigação nesta obra |
|---|---|
| L-001, L-002 | Cura na origem e leitura da mesma autoridade. `CLAUDE.md:11-16` |
| L-003 | Medição pela autoridade real. `CLAUDE.md:28-29` |
| L-007 | Escritor único e trilha do ato. `CLAUDE.md:23-26` |
| LEIS-UI L2 | Oferta e ação consultam a mesma função. `app/docs/LEIS-UI.md:23-27` |
| LEIS-UI L4 | Sem ação disponível, sem controle que a prometa. `app/docs/LEIS-UI.md:39-54` |
| LEIS-UI L7 | Vocabulário compartilhado. `app/docs/LEIS-UI.md:77-85` |
| L-130 | Resposta exige instante e texto não vazio. `app/docs/LEIS.md:153` |
| FIO-LE-O-JUIZ | Vida pelo C6, com tratamento distinto entre acervo administrativo e fio do titular. `app/docs/CORTES.md:530,536` |
| Âncora única | Destino primeiro, container na ausência de destino. `app/chamados/services/fio.py:98-119` |
| Tranca C7 | Tranca viva cala a pergunta, ressalvado toque humano posterior. `app/chamados/juizes.py:1092-1120,1220-1227` |
| Entrada de obra | Necessidade da cura, colaboradores e dias medidos e insuficiência da saída simples. `CLAUDE.md:233-239` |

## 4. Contrato de entrada e alcance

| Dimensão | Item 5 | Item 4 |
|---|---|---|
| Fonte | C6, espera do titular, âncora e janela. `app/chamados/services/fio.py:98-119,226-252` | Motor, perfil efetivo e autorização contextual. `app/chamados/models.py:133-165`, `app/chamados/utils.py:68-81` |
| Unidade | Chamado distinto, colaborador distinto e par colaborador/dia do fato | Chamado, gestor, superfície e destino oferecido/recusado |
| Universo | Chamados visíveis do colaborador, com perguntas ancoradas. `app/chamados/services/janela_colab.py:43-73` | Seletores efetivamente renderizados, conforme condições do censo |
| Exclusões | Silenciados, módulos internos, chamados fora da janela sem exceção de pergunta e perguntas de disputas fechadas. `app/chamados/services/janela_colab.py:29-73`, `app/chamados/services/fio.py:321-325` | Destinos ausentes na superfície, áreas sem autorização e controles suprimidos |

**Medição fornecida:**

- Item 5 — 380 de 501 colaboradores, 3.687 de 8.787 chamados, incluindo 683 resolvidos/fechados. Os 3.434 pares medidos utilizam criação, e o total por dia do fato permanece [nao verificado]. `medida.md`, item 5 (referência `mede.py:22-32`).
- Item 4 — 39.306 de 45.031 chamados com divergência potencial para gestor comum. A sonda exclui o próprio estado e inclui acervo que pode ficar fora dos seletores. Colaboradores distintos, dias, cliques recusados e alcance GLPI [nao verificado]. `medida.md`, item 4 (referência `mede.py:17-19`).

O dia deve ser obtido por `dia_do_fato`, com ausência de data declarada quando indeterminável. `app/chamados/juizes.py:90-139`.

Dinheiro errado já exportado [nao verificado].

**Entrada:** item 5 ultrapassa o limiar de dez colaboradores. Ambos permanecem condicionados à medição exigida pela lei de entrada. `CLAUDE.md:233-239`.

## 5. Matriz RED — resposta da regra antes do código

### Item 5

| RED | Caso | Resposta esperada pela lei |
|---|---|---|
| 5.1 | Aberto ou em análise, pergunta viva sem resposta | `Falta a sua resposta`. `app/chamados/services/verbos.py:162-167` |
| 5.2 | Resolvido ou fechado, mesma pergunta | `Falta a sua resposta`, com código de estado preservado. `app/chamados/services/fio.py:602-604`, `app/chamados/services/verbos.py:162-167` |
| 5.3 | Viva com instante e texto | Rótulo normal do estado. `app/chamados/juizes.py:1745-1755` |
| 5.4 | Viva com instante e texto vazio, ou texto sem instante | Espera contextual. `app/chamados/services/fio.py:240-252` |
| 5.5 | Duas vivas, apenas uma respondida | Espera até a última resposta. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:350-364` |
| 5.6 | Morta, validada ou absolvida pelo C6 | Rótulo normal. `app/chamados/juizes.py:1595-1665` |
| 5.7 | Trancada sem toque / após toque, ainda viva | Primeiro sem espera, segundo com espera. `app/chamados/juizes.py:1092-1120,1220-1227` |
| 5.8 | Destino distinto do container | Espera somente no cartão de destino. `app/chamados/services/fio.py:98-119` |
| 5.9 | Pergunta sem destino | Espera no container. `app/chamados/services/fio.py:117-119` |
| 5.10 | Pergunta viva de disputa fechada | Fora da espera do titular. `app/chamados/services/fio.py:321-325` |
| 5.11 | Disputas concorrentes ou eleição externa | Rótulo conforme o universo real do cartão e titularidade preservada. `app/chamados/services/fio.py:137-183,260-349` |
| 5.12 | Uma e cinco perguntas, mesma fotografia | Acréscimo de zero consultas pela reutilização do memo válido. `app/chamados/tests/test_selo_memo_pergunta_viva.py:170-181` |

### Item 4

A matriz geométrica esperada para gestor comum, considerando os destinos do detalhe local, é a seguinte. `app/chamados/catalogo/motor.py:100-108,140-155`.

| RED | Origem | Destinos permitidos |
|---|---|---|
| 4.1 | Aberto | Em análise, resolvido, fechado |
| 4.2 | Em análise | Resolvido, fechado, aberto |
| 4.3 | Resolvido | Em análise, fechado |
| 4.4 | Fechado | Nenhum |
| 4.5 | Cancelado ou superado | Nenhum |
| 4.6 | Registrado | Em análise, fechado |

Para fio, modal e painel de turno, aplicar a interseção com os três destinos dessas superfícies. `app/templates/chamados/fio_colaborador.html:269-274`, `app/templates/chamados/partials/modal_fio.html:707-712`, `app/templates/chamados/partials/painel_chamado_turno.html:75-79`.

| RED | Caso | Resposta esperada pela lei |
|---|---|---|
| 4.7 | [nome] em fechado | Destinos distintos permitidos pela matriz, sujeitos às guardas. `app/chamados/catalogo/motor.py:148-155` |
| 4.8 | Mesmo estado, inclusive admin TI | Opção ausente. POST direto recusado. `app/chamados/catalogo/motor.py:148-149` |
| 4.9 | Gestor de outra área | Movimento indisponível. `app/chamados/utils.py:68-81`, `app/docs/LEIS-UI.md:39-54` |
| 4.10 | Justificativa pendente, disputa viva ou furo irregular | Recusa pela guarda existente. `app/chamados/models.py:168-231` |
| 4.11 | Movimento permitido e premissas satisfeitas | POST efetivamente altera o estado pela porta canônica. `app/chamados/services/fecho_runtime.py:146-190` |
| 4.12 | Assumir apuração | Continua em `COBRANCA`. Manual deve ensinar esse resultado. `app/chamados/catalogo/motor.py:29`, `app/templates/core/manual.html:209-210` |
| 4.13 | GLPI com PK local diferente do ID externo | Comentário chega ao ticket correto. Qualquer movimento anunciado possui efeito autorizado. `app/chamados/urls.py:13`, `app/chamados/glpi_client.py:219-230`, `app/docs/LEIS-UI.md:39-54` |

Execução dos REDs [nao verificado].

## 6. Padrões

- **Item 5 — Single Source of Truth / Aggregate Root**, associado a **Identity Map** para aproveitar as instâncias já julgadas. `app/docs/GLOSSARIO.md:11,31`, `app/docs/PLANO-PADROES.md:44-49`.
- **Item 4 — Policy Enforcement Point / Policy Decision Point**, com **Single Writer Principle** no movimento efetivo. `app/docs/GLOSSARIO.md:12,33`.

## 7. Arquivos que o construtor tocaria

**Item 5:**

- `app/api/views.py:989-1013,1116`.
- `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-90`.
- `app/folha/tests/test_os6_botao_do_dia_c6.py:300-325`, cujo ambiente AST precisa fornecer qualquer nova dependência do serializador.
- Selo de consultas específico do GET v2, seguindo `app/chamados/tests/test_e3_v4_orm.py:86-99`.

**Item 4:**

- `app/chamados/templatetags/chamados_tags.py:98-108`.
- Os cinco templates enumerados no censo.
- `app/chamados/views.py:304-339,377-386`, pela porta GLPI e preparação do painel de turno.
- `app/templates/core/manual.html:209-210`.
- `app/chamados/tests/test_bo_rotulo_encerrado.py:72-80,136-143,404-417`.

A necessidade de alterar o cliente GLPI depende da decisão abaixo.

**Fatias sem arquivo em comum: sim.** O item 5 consegue consumir o serviço existente pela API. O item 4 concentra a oferta dos movimentos nos templates, tag e portas web. O teste compartilhado do vocabulário pode conservar sua prova do manual se os quatro nomes continuarem documentados com as condições corretas. `app/api/views.py:1005,1116`, `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:159-173`.

## 8. Perguntas de lei

**Item 5: 0. Item 4 local: 0.**

**Item 4 GLPI: 1**, caso se mantenha o requisito do anexo de efetivar o movimento anunciado.

1. **O movimento do chamado GLPI deve existir como transição local, transição também no ticket externo, ou a superfície deve oferecer somente comentários?**

   Leis candidatas lidas:

   - LEIS-UI L2 e L4 determinam que a oferta corresponda à ação real. Resolvem a retirada do controle inoperante, mas não instituem uma ação de alteração externa. `app/docs/LEIS-UI.md:23-54`.
   - L-007 determina escritor único para o estado local. Não define a coordenação com um segundo sistema. `CLAUDE.md:23-26`.
   - O motor define os estados e movimentos locais. O cliente GLPI possui vocabulário próprio de seis estados externos. `app/chamados/catalogo/motor.py:19-32,100-108`, `app/chamados/glpi_client.py:126-153`.
   - O backlog registro BO-ROTULO-GLPI-SELETOR-MORTO assinala aval próprio para a mudança da oferta. `ap

[truncado em 20000 de 20822 caracteres]

_5380 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
