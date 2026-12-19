# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 05:06** · publicado em **19/12/2026 05:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 05:06 · sessao 24b66e5aa9fa · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/colaboradores/views.py:3107

**Entrega construída. Verificação estática concluída.** Execução Django e homologação [nao verificado].

## 1. Mudanças

- x_1 aplicado integralmente por `git apply`. O blob de `drawer.py` corresponde a `82d37b010076c19264c888300b985ebbc9ddf903`. Os testes de x_1 foram preservados integralmente, com o blob original `db4d5c20365eb3d6b5b250c5a959a5eb77ca7c0d` conferido antes dos acréscimos.
- A view exige `ACAO_ABRIR_CALENDARIO`, devolvendo 403 quando ausente. Busca o colaborador no queryset de `get_colaboradores_visiveis`, devolvendo 404 fora do escopo. `app/colaboradores/views.py:3107-3113`.
- Supervisão e DP possuem `ver_cadastro` no catálogo existente. Os novos testes utilizam setores reais, com permissões semeadas pelo signal. `app/colaboradores/mixins.py:355-368`, `app/colaboradores/signals.py:24-33`.
- D4 conserva a condição original para janela invertida, exercitada pelo controle que espera o calendário do mês civil. `app/colaboradores/services/drawer.py:115-118`, `app/colaboradores/tests/test_drawer_caracterizacao.py:97-103`.

`git diff --check`, análise sintática via AST e conferência dos blobs passaram. A identidade da base foi confirmada como `1cce2d11c5e377bf164361cfffc323869b6d8038`.

## 2. Censo D9

| Leitor | Acesso conferido pelo código |
|---|---|
| `test_guarda_views_smoke.py:24,34,60` | Superusuário |
| `test_volta_calendario_chamado.py:25,140` | Superusuário e renderização direta do parcial |
| `test_chip_ausencia_duas_linhas.py:146,168,403` | Superusuário |
| `test_kaua_feriado_pela_tela.py:46,115` | Superusuário |
| `test_kaua_feriado_pela_tela.py:47,125-126,139` | Staff com `ver_cadastro` explícito, perfil legado `dp_rh` |
| `test_selo_volta_ao_contexto.py:557-575` | Renderização direta do parcial |

O perfil legado `dp_rh` possui visibilidade integral. D9 não encontrou impedimento na leitura estática. `app/colaboradores/mixins.py:177-178,248-250`.

## 3. REDs

Respostas previstas pela leitura da base. Resultados efetivos [nao verificado].

Todos os testes pertencem a `app/colaboradores/tests/test_drawer_caracterizacao.py`.

| Caso | Linha | Base esperada | Entrega esperada |
|---|---:|---|---|
| A — Encerrado com batidas | 125 | `cal=None` | Calendário contém D |
| B — Encerrado sem batidas | 137 | `cal=None` | Calendário contém D |
| C — Sem vigência declarada | 142 | `cal=None` | `cal=None` |
| D — Ativo | 73 | Calendário presente | Calendário presente |
| E — Troca com geradora válida | 155 | Aviso verdadeiro | Calendário presente, aviso falso |
| F — Lote | 216 | Nenhuma chamada à autoridade em lote | Uma chamada para toda a janela, consultas constantes |
| Personalizado encerrado | 194 | Aviso falso | Aviso verdadeiro |
| Ativo fora da janela | 203 | Calendário presente | `cal=None` |
| G — Colaborador comum | 252 | HTTP 200 | HTTP 403 |
| H — Supervisão fora da empresa | 269 | HTTP 200 | HTTP 404 |
| I — Supervisão dentro da empresa | 298 | HTTP 200 | HTTP 200 |
| J — DP e superusuário | 292 | HTTP 200 | HTTP 200 |

G e H verificam o status, a ausência do nome e posto do colaborador, a ausência do marcador do drawer e a ausência de renderização do parcial. `app/colaboradores/tests/test_drawer_caracterizacao.py:264-267,303-306`.

## 4. Mutantes

Os sete diffs abaixo passaram em `git apply --check` sobre a entrega. A morte efetiva de cada mutante permanece [nao verificado].

### M1 — Voltar a decidir pelo vínculo ativo

Devem morrer A, B, E, personalizado encerrado, ativo fora da janela e F.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -112,16 +112,7 @@
     if _ini < _floor:
         _ini = _floor
 
-    if _ini > _fim:
-        # D4: conserva a condicao original para a janela invertida, que o
-        # contexto_calendario ja interpreta como mes civil.
-        tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
-    else:
-        # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+    tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
 
     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
```

### M2 — Substituir a autoridade por filtro próprio

Deve morrer E na primeira consulta, pois o candidato encerrado com blocos passa a abrir o calendário mesmo quando o ativo sem blocos vence. `app/colaboradores/tests/test_drawer_caracterizacao.py:168-173`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -118,10 +118,14 @@
         tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        from django.db.models import Q
+        candidatos = EscalaColaborador.objects.filter(
+            colaborador=colab, data_inicio__lte=_fim,
+        ).filter(
+            Q(ativa=True) | Q(data_fim__isnull=False),
+            Q(data_fim__isnull=True) | Q(data_fim__gte=_ini),
+        ).select_related('tipo_escala')
+        tipos = [v.tipo_escala for v in candidatos]
 
     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
```

### M3 — Ignorar o tipo do vínculo do dia

Devem morrer E, personalizado encerrado e F, pela abertura indevida da grade quando todos os tipos são personalizados sem blocos. `app/colaboradores/tests/test_drawer_caracterizacao.py:172,200-201,242-243`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -123,7 +123,7 @@
         )
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
 
-    _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
+    _posicionavel = bool(tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
     cal = None
     if _posicionavel:
```

### M4 — Retirar a ação da view

Deve morrer G. O escopo restante devolve 404, contrariando o 403 obrigatório. `app/colaboradores/tests/test_drawer_caracterizacao.py:264`.

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3104,8 +3104,6 @@
 @login_required
 def colab_diagnostico_drawer(request, cid):
     """Diagnostico seco para o drawer (casca F2.3/F5)."""
-    if not tem_acao(request.user, ACAO_ABRIR_CALENDARIO):
-        return HttpResponse(status=403)
     from colaboradores.mixins import get_colaboradores_visiveis
     colab = get_object_or_404(get_colaboradores_visiveis(request.user), pk=cid)
     from colaboradores.services.drawer import contexto_drawer
```

### M5 — Retirar o escopo de visibilidade

Deve morrer H, recebendo HTTP 200 da outra empresa. `app/colaboradores/tests/test_drawer_caracterizacao.py:303`.

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3107,7 +3107,7 @@
     if not tem_acao(request.user, ACAO_ABRIR_CALENDARIO):
         return HttpResponse(status=403)
     from colaboradores.mixins import get_colaboradores_visiveis
-    colab = get_object_or_404(get_colaboradores_visiveis(request.user), pk=cid)
+    colab = get_object_or_404(Colaborador.objects, pk=cid)
     from colaboradores.services.drawer import contexto_drawer
     return render(request, 'colaboradores/partials/_drawer_diagnostico.html',
                   contexto_drawer(colab, request.user))
```

### M6 — Consultar um dia por vez

Deve morrer F, pela multiplicação das consultas e das chamadas. `app/colaboradores/tests/test_drawer_caracterizacao.py:248-250`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -118,9 +118,9 @@
         tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
+        vinculos = {}
+        for i in range((_fim - _ini).days + 1):
+            vinculos.update(vinculos_dos_dias([(colab.pk, _ini + timedelta(days=i))]))
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
 
     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

### M7 — Apagar a preservação da janela invertida

Deve morrer o controle D4. `app/colaboradores/tests/test_drawer_caracterizacao.py:102`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -115,7 +115,7 @@
     if _ini > _fim:
         # D4: conserva a condicao original para a janela invertida, que o
         # contexto_calendario ja interpreta como mes civil.
-        tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []
+        tipos = []
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
         vinculos = vinculos_dos_dias(
```

## 5. Comandos para a sessão

Executar na raiz da cópia de verificação, com os testes da entrega preservados. A porta de recorte aceita labels pontuados. `bin/suite.sh:26,226-231`.

**RED contra a base**

```bash
patch_red="$(mktemp /tmp/vinculo-red.XXXXXX)"
git diff 1cce2d11c5e377bf164361cfffc323869b6d8038 \
  -- app/colaboradores/views.py \
     app/colaboradores/services/drawer.py > "$patch_red"

git apply -R "$patch_red"
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir "$PWD" \
  --only colaboradores.tests.test_drawer_caracterizacao --parallel 1
git apply "$patch_red"
```

**Entrega e leitores**

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir "$PWD" --parallel 1 --only \
"colaboradores.tests.test_drawer_caracterizacao \
colaboradores.tests.test_guarda_views_smoke \
colaboradores.tests.test_volta_calendario_chamado \
colaboradores.tests.test_chip_ausencia_duas_linhas \
ponto.tests.test_kaua_feriado_pela_tela \
core.tests.test_selo_volta_ao_contexto \
ponto.tests.test_e3_badge_chamado \
ponto.tests.test_o137_esmeril_ausencia_le_o_cadastro \
chamados.tests.test_e3_r3_c16_sem_banco \
escala.tests.test_semselo5_ativo_nao_responde_por_dia"
```

Para cada mutante, aplicar seu diff individualmente, executar `test_drawer_caracterizacao` pelo mesmo recorte, conferir o motivo da falha e reverter com `git apply -R`.

**Inteira**

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh --dir "$PWD" \
  --motivo "pre-opus VINCULO-DE-HOJE-FORA-DO-CENSO"
```

## 6. Pendências de prova

- Motivos efetivos dos REDs, morte dos mutantes, controles HTTP e suíte inteira [nao verificado]. [nao verificado]
- Igualdade efetiva das consultas em F [nao verificado].
- Permanecem as ressalvas de x_2 sobre o piso visual em trocas normais e o relógio dos testes. `app/ponto/services/espelho.py:44-51`, `app/colaboradores/tests/test_drawer_caracterizacao.py:40,225-250`.
- O anexo x_3 informa oito acessos, todos de `admin_ti`, zero fora do escopo. Conferência independente em produção [nao verificado].

**LEI-AKITA:** origem=app/colaboradores/services/drawer.py::contexto_drawer, testemunha=app/escala/alimentacao.py::vinculos_dos_dias, RED=casos a, b, e de D5 e g, h de D8, quem-mais-le=colaboradores/views.py e o parcial do drawer, juizes novos=0, padrao=juiz unico.

A entrega contém alterações nos três arquivos autorizados. Nenhum commit foi criado e nenhum Django foi executado. [nao verificado]

## 19/12 04:57 · sessao b9338f63e5bb · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir o escopo de acesso e repetir os REDs HTTP | onde: app/colaboradores/views.py:3107

## 1. Autoridade — conforme

- A entrega consulta `vinculos_dos_dias` uma única vez, incluindo ambas as extremidades da janela. A decisão de abertura do calendário usa exclusivamente os tipos dos vínculos devolvidos pela autoridade. `app/colaboradores/services/drawer.py:119-128`.
- A vigência é inclusiva. Sem geradora, vence o vínculo ativo mais recente que cobre o dia. Com geradora válida, prevalece o vínculo que gerou a célula. `app/escala/alimentacao.py:213-225,281-298`.
- A janela invertida conserva a condição da MAIN, conforme D4. Na implementação atual, o piso é limitado a hoje e a competência corrente contém hoje. `app/colaboradores/services/drawer.py:106-118`, `app/ponto/services/espelho.py:44-51`, `app/ponto/janelas.py:36-45`.

**Ressalva sobre a troca normal:** o produtor encerra o vínculo anterior em D−1 e o novo começa em D. O piso visual pode excluir D−1. Portanto, uma troca normal para personalizado sem blocos pode continuar sem calendário. A MAIN já apresenta esse comportamento e D4 determina a conservação do piso. O teste E exercita especificamente a sobreposição inclusiva. `app/colaboradores/services/vinculo.py:241-247`, `app/ponto/services/espelho.py:44-51`, `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192`.

## 2. Leitores

| Leitor | Resultado da conferência |
|---|---|
| View do diagnóstico | Consome diretamente `contexto_drawer`. `app/colaboradores/views.py:3105-3110` |
| Casca da gaveta | Aceita `cal=None` e apresenta o rótulo independentemente da grade. `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7,32-39` |
| Calendário do perfil | Consome `contexto_calendario` diretamente. `app/colaboradores/views.py:2081-2116` |
| Ficha | Possui leitura própria do vínculo vigente. `app/colaboradores/services/ficha.py:121-129` |
| Componente compartilhado | As cascas usam a mesma grade, nos layouts fita e mês. `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`, `app/templates/colaboradores/calendario_partial.html:72` |

A combinação de rótulo atual vazio com calendário histórico é compatível com D1 e D2. O envelope de retorno aceita filtros vazios quando `cal=None`. `app/core/templatetags/nav_extras.py:60-72`.

### BLOQUEIA 1 — Ampliação da exposição de dados entre empresas

A rota do diagnóstico exige autenticação e busca o colaborador por PK, sem aplicar o escopo de colaboradores visíveis. Esse escopo já existe e restringe a supervisão às suas empresas e o colaborador comum à própria pessoa. `app/colaboradores/views.py:3104-3110`, `app/colaboradores/mixins.py:238-267`.

**Contraexemplo:** usuário comum da empresa A consulta o diagnóstico de um colaborador da empresa B cujo vínculo terminou há 14 dias, dentro da janela. Na MAIN, esse encerramento impedia a abertura da grade. Na entrega, a grade pode revelar marcações históricas anteriores aos sete dias já exibidos. `app/colaboradores/services/drawer.py:24-30,40-42,121-136`, `app/templates/colaboradores/partials/_calendario_grade.html:141`.

**Produtor existente:** a porta de desvinculação grava o encerramento, assim como o fluxo de desligamento. `app/escala/views.py:490-505`, `app/colaboradores/services/desligamento.py:232`.

A falha de autorização já existia na MAIN. O dado histórico adicional exposto é consequência da entrega. Ocorrência efetiva de acesso indevido em produção [nao verificado].

### FILA 1 — Controle de retratação sem motivos

A grade oferece retratação de marcações, mas o contexto da gaveta não fornece `motivos_retratacao`. O servidor exige um motivo válido. Um gestor pode abrir o formulário de uma batida histórica e encontrar o seletor vazio. A MAIN já apresentava essa deficiência nos calendários que abria. `app/templates/colaboradores/partials/_calendario_grade.html:141`, `app/colaboradores/services/drawer.py:153-174`, `app/ponto/services/retratar_humano.py:175-183`.

## 3. Ativo fora da janela — conforme

Com início em `_fim + 1 dia`, o vínculo ativo continua fornecendo o rótulo atual, mas nenhum dia da janela lhe pertence. `cal=None` e aviso falso cumprem D1–D3. A alteração em relação à MAIN é intencional e está coberta pelo RED. `app/colaboradores/services/drawer.py:28-38,119-128`, `app/colaboradores/tests/test_drawer_caracterizacao.py:203-214`.

## 4. Custo

| Caminho | Variação estrutural |
|---|---|
| Calendário presente antes e depois | +2 a +3 consultas |
| Calendário ausente antes e depois | +3 a +4 consultas, mais uma se a empresa precisar ser carregada |
| Calendário passa a aparecer | Custo anterior, acrescido da execução do calendário |
| Calendário deixa de aparecer | +2 a +3 consultas, descontado o custo do calendário dispensado |

A autoridade executa uma consulta às células, uma aos vínculos candidatos e, quando necessário, outra às geradoras faltantes. O piso custa uma consulta. `app/escala/alimentacao.py:76-79,149-162,364-370`, `app/ponto/services/espelho.py:44-51`, `app/colaboradores/services/drawer.py:107-124`.

### FILA 2 — Consultas por dia preexistentes na grade

A nova decisão de abertura possui custo constante em consultas. O calendário compartilhado consulta a trilha de inversões por dia com batida. Assim, abrir uma grade histórica de dez dias com marcações pode acrescentar dez consultas dessa espécie. A MAIN já tinha esse custo quando montava a grade. `app/colaboradores/services/calendario.py:722-731`, `app/ponto/services/flip_batida.py:77-89`.

O teste F isola corretamente o custo da nova decisão, mantendo o calendário dispensado. O total efetivo de consultas HTTP com calendário aberto permanece [nao verificado]. [nao verificado]

## 5. Testes [nao verificado]

- A, B, C e D exercitam as expectativas do brief pela porta HTTP, incluindo a ausência de batidas e a falta de vigência declarada. `app/colaboradores/tests/test_drawer_caracterizacao.py:68-103,125-153`.
- E distingue candidato, vínculo escolhido e geradora fora da vigência. `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192`.
- F verifica chamada única, conjunto completo de dias e igualdade das contagens. A captura de `perguntas` por argumento default mantém o registro da iteração correspondente. `app/colaboradores/tests/test_drawer_caracterizacao.py:233-250`.
- As asserções antigas de caracterização foram conservadas no diff fornecido. `app/colaboradores/tests/test_drawer_caracterizacao.py:73-115`.

### FILA 3 — Relógio solto nos testes [nao verificado]

O serviço preserva um único instante para a janela e entrega esse mesmo instante ao calendário. `app/colaboradores/services/drawer.py:24-25,135-136`.

Os testes capturam `cls.hoje` durante a preparação, enquanto a requisição consulta o relógio real. Contraexemplo: preparação no dia 20 e execução após a meia-noite do dia 21, quando muda a competência. As datas esperadas pelo teste F podem divergir da janela real. A MAIN já utilizava datas relativas ao relógio real. `app/colaboradores/tests/test_drawer_caracterizacao.py:40,56,225-250`, `app/ponto/janelas.py:36-45`.

O placar fornecido registra 59 testes de controle aprovados, seis falhas no RED e a morte dos quatro mutantes. Execução independente, motivos exatos das falhas, comparação integral entre a1 e a2 e suíte inteira [nao verificado]. [nao verificado]

## 6. Classes de reprovação

| Classe | Parecer |
|---|---|
| Segundo juiz | Ausente na nova decisão. `app/colaboradores/services/drawer.py:121-127` |
| Segundo escritor | Ausente no trecho alterado. `app/colaboradores/services/drawer.py:106-136` |
| Derivação paralela de dinheiro | Nenhuma introduzida. As rubricas seguem a linha lavrada. `app/colaboradores/services/calendario.py:769-773` |
| `except` que engole | Nenhum introduzido na nova decisão. `app/colaboradores/services/drawer.py:106-136` |
| Vínculo de outro colaborador | A autoridade agrupa os vínculos pelo colaborador proprietário e consulta somente o balde correspondente. `app/escala/alimentacao.py:152-162,366-370` |
| Dado de outra empresa | **Bloqueio 1**, pela ampliação da exposição na porta HTTP. `app/colaboradores/views.py:3107` |

**Parecer:** a alteração da autoridade satisfaz D1–D4. O bloqueio está na exposição do calendário histórico pela rota sem controle de escopo. `app/colaboradores/services/drawer.py:106-136`, `app/colaboradores/views.py:3107`.

A identidade Git da cópia e a confirmação independente do hash da MAIN permanecem [nao verificado]. A comparação utilizou o código disponível e o diff fornecido.

## 19/12 04:53 · sessao 2ba81e9407d5 · LASTRO-FAIXA-SEM-DEFAULT · construtor · origem=Code

RESUMO: achado 0 | proximo: Code certificar os RED, os mutantes e a volta inteira | onde: app/ponto/services/cartorio.py:2498

## 1. Entrega

Corrigi os dublês, as fixtures incompatíveis com o contrato A2 e a borda unitária do cartório. O mapa explícito e a recusa `TipoSemFaixa` continuam sendo a autoridade da precedência. `app/ponto/precedencia.py:50–109`

Foram executados **57 testes em memória, todos passando**, com o `Q` de teste do próprio repositório. A certificação pelo Code, os três casos dependentes de banco e a volta inteira permanecem [nao verificado]. [nao verificado]

A comparação por AST confirmou as asserções existentes idênticas nos oito arquivos de teste alterados. Os nove arquivos modificados passaram pela compilação sintática. [nao verificado]

## 2. Pré-conferência do cartório — D2

A pré-conferência precisa detectar qualquer ausência não rejeitada com tipo sem faixa, inclusive quando outra ausência vence a disputa. A grade recebe somente a cobertura aprovada vencedora. `ausencia_cobre` também devolve uma única linha. Esses insumos são insuficientes para responder à pergunta da A2. `app/escala/utils.py:1274–1310`, `app/ponto/turnos.py:2599–2608,2625–2644,2867–2920`

**Conta de consultas:** uma consulta adicional de `Ausencia` por passada do corpo do cartório em relação à main, já introduzida pela h4. Até três passadas possíveis por ato. O catálogo pode exigir uma leitura adicional quando seu cache estiver frio. A contagem SQL efetiva permanece [nao verificado]. A entrega preserva a consulta da h4. `app/ponto/services/cartorio.py:1113,1148,1205,1286–1293`, `app/ponto/precedencia.py:291–331`, `app/ponto/catalogo/ausencias.py:257–281`

## 3. Censo individual das falhas — D1

### Cartório C13

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_ata_nominal_sem_carimbo_e_lavrada_com_dono_travado` | Importação antecipada de `registrar_engolido` | (a) Restaurar a borda `engolir` | `app/ponto/tests/test_cartorio_c13_sem_banco.py:88` |
| `test_RED_lavra_ordinaria_acontece_no_ato_com_dono_travado` | Mesma importação | (a) Mesma cura | `app/ponto/tests/test_cartorio_c13_sem_banco.py:69` |

A cura utiliza `engolir` para falhas ordinárias e propaga a recusa A2 após a saída do savepoint, permitindo o rollback do ato. `app/ponto/services/cartorio.py:2498–2513`

### O66

O dublê passa a fornecer as ausências descritas pelos próprios casos, inclusive declaração aprovada e férias integrais. `app/chamados/tests/test_o66_classe_c_memoria.py:162–174,271–275,315–319`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_cura_pos_demissao_aberta` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:200` |
| `test_RED_d5_em_entregue_encontra_status_completavel_nos_dois_ramos` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:415` |
| `test_RED_demissao_sem_situacao_desligada_pergunta_ao_t42` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:258` |
| `test_RED_ferias_integrais_dentro_do_vinculo_conservam_ausencia` | Dublê sem a ausência de férias | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:315` |
| `test_RED_k9_congela_cura_dp_e_bordas` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:390` |
| `test_RED_k9_nao_congela_reativacao_que_voltou_ao_vinculo` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:339` |
| `test_RED_pos_demissao_aberta_com_batida_no_dia_e_dp` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:296` |
| `test_RED_pos_demissao_com_batida_apuravel_em_outro_dia_pergunta_ao_t42` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:279` |
| `test_RED_pos_demissao_sem_desligamento_efetivado_continua_exigivel` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:306` |
| `test_RED_sem_adesao_com_veredito_canonico_recebe_primeiro_carimbo` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:360` |
| `test_RED_t42_conta_lampada_dispensada_nos_limites_do_vinculo` | Dublê sem a declaração | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:271` |
| `test_demissao_com_batida_preserva_o_fio` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:247` |
| `test_demissao_sem_batida_apuravel` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:209` |
| `test_dia_antes_da_admissao` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:228` |
| `test_reativacao_relavra_na_competencia_aberta` | Falta de `Ausencia` | (b) | `app/chamados/tests/test_o66_classe_c_memoria.py:352` |

Os erros de serialização dos subtestes aparecem subsequentemente ao `ImportError` nas pilhas de x_1. A correção da alimentação passou pelos subtestes na execução em memória. [nao verificado]

### C7

O modelo de ausência recebe a consulta vazia correspondente aos casos de sobra, com suporte ao conjunto de tipos em aberto. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:115–116`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_primeiro_supra_le_a_ata_em_curso_com_a_razao_da_sobra` | Dublê sem `TIPOS_EM_ABERTO` | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:169` |
| `test_fato_novo_rejulga_antes_do_horizonte_pela_v4` | Mesma falta | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:176` |
| `test_foto_antes_do_horizonte_com_impressao_vencida_sem_fato_novo` | Mesma falta | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:150` |
| `test_horizonte_invalida_a_impressao_v4_e_lavra_a_razao` | Mesma falta | (b) | `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160` |

### E4B

A alimentação compartilhada passou a fornecer `Ausencia`. No caso de cobertura pendente, escolhi `atestado`, faixa declarada, conservando a pendência descrita pelo teste. `app/ponto/tests/test_e4b_c5_sem_banco.py:1200–1203,1238–1239,1553–1555`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_c21_cartorio_respeita_as_guardas_do_classificador` | Falta de modelo e alimentação da cobertura pendente | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1553` |
| `test_RED_c21_folga_editada_com_admin_trabalhou` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1562` |
| `test_RED_c21_folga_sem_admin_lavra_pelo_escritor_unico` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1535` |
| `test_RED_c32_carimbo_nao_decide_despacho_da_folga` | Falha da pré-conferência durante regeneração | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1515` |
| `test_RED_c32_folga_com_decisao_humana_chega_ao_juiz` | Mesma falha | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1528` |
| `test_RED_cartorio_conserva_conversa_com_e_sem_fio` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1644` |
| `test_RED_cartorio_lavra_e_baixa_cobranca_com_dia_so_na_fk` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1571` |
| `test_RED_cartorio_ordinario_le_lavra_gravada_antes_do_fecho` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1592` |
| `test_RED_cartorio_preserva_nota_do_marco_aceso_no_dia_da_fk` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1580` |
| `test_RED_cartorio_reclassifica_antes_de_tentar_fechar_lavra_existente` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1653` |
| `test_RED_com_recalculo_reescrita_lavra_antes_do_evento` | Falha da pré-conferência durante regeneração | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1508` |
| `test_RED_csf_baixa_a_ancora_sem_resposta_antes_do_fecho` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1601` |
| `test_RED_folga_conta_apenas_cobrancas_legadas_da_fila` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1542` |
| `test_RED_folga_legada_lavra_antes_do_c6_e_fecha_antes_de_reler` | Falta de `Ausencia` | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1666` |
| `test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo` | ImportError capturado durante regeneração | (b) | `app/ponto/tests/test_e4b_c5_sem_banco.py:1490` |

### A tela sem par

Os seis testes compartilham a alimentação corrigida em E4B. `app/ponto/tests/test_e4b_c5_sem_banco.py:1238–1239`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_c10_B5_o_cartorio_lavra_o_furo_classificado_fora_da_cobertura` | Falta de `Ausencia` em E4B | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:53` |
| `test_RED_reserva_csf_le_a_lavra_deste_julgamento` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:29` |
| `test_RED_B3_entrega_com_impressao_igual_preserva_a_ata_gravada` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:105` |
| `test_RED_c10_B3_instancia_do_lote_anterior_a_lavra_e_entrega` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:82` |
| `test_RED_c11_B3_unitaria_e_vinculo_releem_a_ata_sob_a_trava` | Mesma falta nas três portas | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:67` |
| `test_RED_c9_B3_entrega_entre_leitura_e_lavra_preserva_a_fotografia` | Mesma falta | (b) | `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:94` |

### OS6 — exame específico de D4

Reproduzi os oito RED da h4 em memória. Em todos, o receiver registrou o `ImportError` de `Ausencia`. A saída ficava registrada, porém o julgamento conservava o furo anterior. A seleção de perguntas absolvíveis exclui células que acusam. `app/ponto/signals.py:97–114`, `app/ponto/tests/test_os6_turno_aberto_saida.py:164–171`, `app/chamados/reconciliador.py:798–825`

A alimentação foi completada com a coleção vazia de ausências que o caso já descrevia. Os oito testes passaram posteriormente em memória. `app/ponto/tests/test_os6_turno_aberto_saida.py:504–506,528`

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | Total 5 contra 4, uma falha adicional do receiver | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:103,668` |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | Total 12 contra 11, mesma operação adicional | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:106,668` |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | Outbox com zero falhas porque a pergunta ficou fora do caminho de C7 | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:109,632` |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | Mesmo impedimento anterior à falha preparada em C6 | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:112,632` |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | Carimbo preparado para falhar ficava fora da execução | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:115,632` |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | A cópia da célula de setembro herdava o veredito acusador | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:118,581–591` |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | A mesma exclusão impedia chegar à retenção K6 | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:121,591` |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | A fábrica falhava posteriormente, mas a materialização anterior continuava `None` | (b) | `app/ponto/tests/test_os6_turno_aberto_saida.py:124,622` |

**Relógio 13:59 contra 14:00.** Reproduzi também os dois subcasos da frota na h4. A regeneração registrava 14:00, o rejulgamento encontrava o mesmo `ImportError` e a captura em `salvar_tipo` deixava persistir a lavra de 13:59. Com a alimentação corrigida, ambos passaram. `app/ponto/tests/test_e4b_c5_sem_banco.py:37,989,1366`, `app/escala/services/cadastro_tipo.py:328`

### Calendário, R6, inventário e RC1

| Teste | Causa | Destino | Arquivo:linha | [nao verificado]
|---|---|---|---|
| `test_pedido_da_competencia_corrente_le_c6_e_d4_em_um_lote_sem_calendario` | Dublê D4 sem `fonte`, exigida pelo leitor | (b) Completar com `lavrado` | `app/chamados/tests/test_e3_r3_c5_sem_banco.py:282,298–299` |
| `test_MORDE_tipo_novo_que_desconta_e_falta_na_tela` | `desconto_teste` sem faixa | (c) `abono` com efeito `desconta` | `app/colaboradores/tests/test_calendario_ausencia_pela_autoridade.py:52–60` |
| `test_AUS_10_licenca_casamento_tres_dias` | `licenca_casamento_inventario` sem faixa | (c) `abono`, efeito `abona`, documento e três dias preservados | `app/ponto/tests/test_inventario_ausencia.py:229–254` |
| `test_recebimento_anexo_e_lancamentos_administrativos` | `comprovante_rc1` e `sem_exigencia_rc1` sem faixa | (c) `abono` e `treinamento`, ambos com efeito `desconta` e respectivas exigências documentais | `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37–84` |

A escolha de `abono` no calendário conserva a capacidade de detectar uma implementação que decide falta pelo código cru. O código continua diferente de `falta`, com efeito cadastrado `desconta`. `app/ponto/status_dia.py:323–325`

Em RC1, `desconta` era o efeito padrão das fixtures inventadas. Os códigos substitutos têm faixa declarada e cadastro semeado. `app/ponto/models.py:586`, `app/ponto/precedencia.py:50–75`, `app/ponto/migrations/0052_seed_tipoausencia.py:24–25`

Os três casos dependentes de banco permanecem [nao verificado].

## 4. Mutantes para certificação

### M1 — Reintroduzir a dependência antecipada de `registrar_engolido`

Reproduz o defeito da h4. Na execução diagnóstica em memória, os dois testes C13 abaixo morreram por `ImportError`. [nao verificado]

- `test_RED_lavra_ordinaria_acontece_no_ato_com_dono_travado`
- `test_RED_ata_nominal_sem_carimbo_e_lavrada_com_dono_travado`

`app/ponto/tests/test_cartorio_c13_sem_banco.py:37,69,88`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -2495,22 +2495,19 @@
             relida = selecao.celula
             if (apply_ and not out.get('lavras_o66_bloqueadas_competencia_fechada')
                     and relida is not None and getattr(relida, 'data', None) is not None):
-                from core.observ import engolir
+                from core.observ import registrar_engolido
                 from ponto.precedencia import TipoSemFaixa
 
                 # Só abre savepoint se o julgamento iniciou a transação da lavra.
                 savepoint = _tx_fecho.atomic() if selecao.em_transacao else nullcontext()
-                # A recusa sai do savepoint com rollback e chega à transação
-                # do ato após a borda best-effort dos demais erros.
-                recusa = None
-                with engolir('ponto.cartorio', 'aplicar_precedencia_na_celula', colab=colaborador.pk, data=data):
-                    try:
-                        with savepoint:
-                            aplicar_precedencia_na_celula(relida)
-                    except TipoSemFaixa as exc:
-                        recusa = exc
-                if recusa is not None:
-                    raise recusa
+                try:
+                    with savepoint:
+                        aplicar_precedencia_na_celula(relida)
+                except TipoSemFaixa:
+                    raise
+                except Exception as exc:
+                    registrar_engolido('ponto.cartorio', 'aplicar_precedencia_na_celula', exc,
+                                       colab=colaborador.pk, data=data)
     except LavraRequerTravaDaEntrega:
         # O savepoint saiu com rollback. Só a unidade inteira volta após o commit. [nao verificado]
         _linhas.clear()
```

### M2 — Suprimir a propagação da recusa

Teste que deve morrer: `test_legado_recusa_no_carimbo_unitario_desfaz_o_ato`. A recusa deixaria de chegar à transação do ato. `app/ponto/tests/test_faixa_sem_default.py:325–342`

Execução desse selo com o mutante [nao verificado].

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -2510,7 +2510,7 @@
                     except TipoSemFaixa as exc:
                         recusa = exc
                 if recusa is not None:
-                    raise recusa
+                    pass
     except LavraRequerTravaDaEntrega:
         # O savepoint saiu com rollback. Só a unidade inteira volta após o commit. [nao verificado]
         _linhas.clear()
```

## 5. Fecho

- A reprodução diagnóstica confirmou a causa dos oito RED de OS6 e dos dois subcasos do relógio da frota.
- Os 57 testes em memória passaram após a correção. Durante a construção, identifiquei e corrigi uma colisão entre o nome do módulo de precedência e o mock local de E4B. `app/ponto/tests/test_e4b_c5_sem_banco.py:28,1239`
- A entrega contém uma alteração de produção e oito arquivos de teste. As asserções preexistentes foram preservadas, conforme comparação por AST. [nao verificado]
- Não identifiquei conflito entre as asserções de x_1 e o contrato de x_3 após a adequação das fixtures. A confirmação dos três casos com banco permanece [nao verificado].
- Volta inteira, teto efetivo de consultas e homologação dos mutantes pelo Code e pelo opus verificador [nao verificado].

## 19/12 04:49 · sessao 505750383689 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 5 arquivaveis | proximo: arquivar 5 e manter os restos de ORFAS e E4B | onde: app/docs/CORTES.md:745, app/docs/GRADE-MESTRA.md:765.

Leitura da cópia indicada. Execução dos testes, logs externos, produção e confirmação independente do hash [nao verificado]. As provas abaixo são do código e das asserções existentes nos testes. [nao verificado]

## 1. QUEIMA-ATE-1800

Anexo BACKLOG.md:2168; cópia `app/docs/BACKLOG.md:2160`.

| Item pedido | Estado | Prova |
|---|---|---|
| FERIADO-SEM-LIMITE | **FEITO** | Motor corrige a dobra e o vigia consulta o cálculo corrigido. `app/ponto/motor_calculo_v2.py:774`, `app/folha/porta_export.py:341`. Testes `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:172`, `:367`. |
| E4d matriz e respostas de lei | **SUPERADO** | Aval E4D-MATRIZ-RESPOSTAS-2511 encaminhou à E4D-CONTRATO-ROTA-B. `app/docs/PROMPTS.md:2950`, `app/docs/BACKLOG.md:841`. Implementação e teste da reabertura em `app/chamados/views.py:1459`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:121`. |
| DXG apply33 e col516 | **SUPERADO** | O despacho v11g passou à DXG-R1-RODA-2511, v11k. `app/docs/PROMPTS.md:2961`, `app/docs/BACKLOG.md:2153`. Cura efetiva, rollback e apply [nao verificado]. |

**Destino: ARQUIVA SUPERADA.** A ordem de abertura paralela foi absorvida pelas linhas das três obras. A pendência DXG permanece na sua linha própria. `app/docs/PROMPTS.md:2946`, `app/docs/BACKLOG.md:2142`, `:841`, `:2153`.

## 2. GUARDA-LE-O-JUIZ

Anexo BACKLOG.md:2175; cópia `app/docs/BACKLOG.md:2167`.

- **SUPERADO — substituir cadastro manual pelo juiz das exportadas.** LEI-EXPORTADA-B-2511 e DINHEIRO-2-x-L113-2511 mantiveram a guarda nas competências cadastradas. Código `app/ponto/services/fechamento.py:39`, `:1867`, `:1932`. Aval `app/docs/PROMPTS.md:2957`, `:2958`. Lei `app/docs/LEIS.md:161`.
- **SUPERADO — incluir 06/07/08.** O aval determina expressamente que essas competências não pousam na guarda. Outubro também saiu pelo GUARDA-10-B. O teste demonstra recálculo de outubro exportada sem chave de guarda. `app/docs/PROMPTS.md:2957`, `:2967`, `app/ponto/tests/test_guarda_10_b.py:152`.

**Destino: ARQUIVA SUPERADA.** `app/docs/PROMPTS.md:2957`.

## 3. ORFAS-VOLTOU

Anexo BACKLOG.md:2255; cópia `app/docs/BACKLOG.md:2247`. O prefixo FATIA 2 NO AR e a fila ORFAS-FILA-DO-VERIFICADOR constam do anexo. Deploy informado [nao verificado].

| Item pedido | Estado | Prova |
|---|---|---|
| Reatar pela porta existente | **FEITO** | `app/chamados/reconciliador.py:1890`, `app/chamados/services/disputa_emissao.py:490`. Teste `app/chamados/tests/test_reconciliar_pergunta_orfa.py:53`, `:114`. |
| Trilha de nascimento e tentativa de reate | **FEITO** | `app/chamados/models.py:3690`, `app/chamados/services/disputa_emissao.py:492`. Teste `app/chamados/tests/test_emissao_reata_orfa.py:57`, `:123`, `:294`. Registro `app/docs/RELATO.md:10386`. |
| Vigia da frota | **FEITO** | `app/chamados/reconciliador.py:1842`, `app/chamados/management/commands/reconciliar_chamados.py:113`. Teste `app/chamados/tests/test_selo_universo_reconciliador.py:70`. |
| Publicação do contador | **ABERTO** | Fila VIGIA-ORFAS-NO-ESTADO, `app/docs/BACKLOG.md:2192`. |
| Estancar a causa na emissão | **ABERTO** | Continua possível nascer com destino nulo. O teste admite permanência da órfã após tentativa. `app/chamados/models.py:3679`, `app/chamados/tests/test_emissao_reata_orfa.py:137`. |
| Destino terminal e coerência pai/disputa | **ABERTO** | Existe tratamento da premissa morta, mas o teste preserva pergunta viva sem destino. `app/chamados/reconciliador.py:1968`, `app/chamados/tests/test_raiz_disputa_acervo.py:174`. Acervo pai/disputa em `app/docs/BACKLOG.md:2348`. |
| Retenção do colaborador | **FEITO** | Regra de retenção implementada e testada. `app/folha/export.py:1096`, `app/folha/tests/test_classificar_export.py:55`. Aval `app/docs/PROMPTS.md:3197`. |
| Layout TXT e casos sem porta | **SUPERADO** | CODIGO-DOMINIO-VALIDO, OS6 e RAIZ-DA-DISPUTA-17-SEM-PORTA. `app/docs/BACKLOG.md:2179`, `:2181`, `:2187`. |

**Aceite ainda pendente:**

- Queda dos 4.758 registros do anexo [nao verificado]. Função `app/chamados/reconciliador.py:1842`, `perguntas_orfas_reatavies`.
- Validação das perguntas 72012 a 72015 na tela [nao verificado]. Função `app/chamados/services/fio.py:380`, `pode_validar_pergunta_no_fio`. Caminho testado em `app/chamados/tests/test_raiz_disputa_acervo.py:133`.
- DIFF de dinheiro [nao verificado]. Funções `app/folha/services/vigia_txt.py:120`, `diff_de_linhas`, e `app/folha/export.py:802`, `montar_linhas_export`.

**Destino: ABERTA COM RESTO.**

Estancar nascimento sem destino, destinar estoque, alinhar pai/disputa, publicar vigia e provar queda, validação dos quatro casos e DIFF.

`app/docs/CORTES.md:745`, `app/docs/BACKLOG.md:2192`.

## 4. E4C-F5-FILA-OPUS

Anexo BACKLOG.md:2474; cópia `app/docs/BACKLOG.md:2465`.

| Item pedido | Estado | Código e teste | [nao verificado]
|---|---|---|
| Unificar três fontes de respondida | **FEITO** | `app/chamados/models.py:5150`, `:4450`, `app/chamados/services/pergunta_no_app.py:106`, `app/chamados/services/fio.py:240`. Testes `app/chamados/tests/test_e4c_f5_voltaA_sitios.py:45`, `test_e4c_f5_opus_models.py:88`. |
| Iterator no vigia | **FEITO** | `app/chamados/services/vigia_texto_resposta.py:11`. Teste `app/chamados/tests/test_e4c_f5_contador_texto.py:89`. |
| Contador sem leitor | **FEITO** | Retirado de `app/chamados/management/commands/vigiar_fio_morto.py:294`. Teste `app/chamados/tests/test_e4c_f5_contador_texto.py:55`. |
| Selo dependente do nome `p` | **FEITO** | Selo deriva parâmetro e alvo. Mutantes de renomeação em `app/chamados/tests/test_e4c_f5_volta1_leem_o_ato.py:155`, `:222`, `:232`. |
| Casefold | **FEITO** | Comparação literal em `app/chamados/services/vigia_texto_resposta.py:21`. Teste `app/chamados/tests/test_e4c_f5_contador_texto.py:52`. |

Registros complementares em `app/docs/RELATO.md:11852`, `:11982`, `:13205`, `app/docs/RELATO-ARQUIVO.md:44490`.

**Destino: ARQUIVA FEITA.**

## 5. FIO-E0-V4-E4B

Anexo BACKLOG.md:2603; cópia `app/docs/BACKLOG.md:2594`.

- **FEITO — backfill pela porta canônica e append-only.** Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:79`, `:202`, `:241`. Testes `app/chamados/tests/test_e4_backfill.py:117`, `:167`, `app/chamados/tests/test_e4_passivo.py:57`.
- **FEITO — DRY padrão, competência, DIFF e lista de exportadas.** Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:358`, `:435`, `:594`, `:646`. Teste `app/chamados/tests/test_e4b_classe_e_memoria.py:733`. Ordem executada em produção [nao verificado].
- **SUPERADO — divergência tarefa/vigia de 116+112.** E3-TROCA-PELO-DIFF. Vigia consulta a tarefa em `app/chamados/services/vigia_fio.py:644`. Teste `app/chamados/tests/test_e3_leitores_c17_chamadores.py:174`. Aval `app/docs/PROMPTS.md:2078`.
- **SUPERADO — lei dos 42+3 sem porta.** E4B-CLASSE-E-ALCANCE. `app/docs/PROMPTS.md:2075`, `app/chamados/services/disputa_emissao.py:2102`, `app/chamados/tests/test_e4_passivo.py:74`.
- **ABERTO — itens 18–19.** Permanecem expressamente no fim do programa. `app/docs/PROMPTS.md:2141`, `:2320`, `:2326`, `app/docs/GRADE-MESTRA.md:765`. Apply dos 24 condicionado à COMP-PAGA, `app/docs/BACKLOG.md:2411`. Execução, push e números atuais [nao verificado].

**Destino: ABERTA COM RESTO.**

Itens 18–19: DIFF das exportadas, autorização ! e apply/recálculo.

`app/docs/GRADE-MESTRA.md:765`, `app/docs/PROMPTS.md:2320`.

## 6. GRADE-MESTRA

Anexo BACKLOG.md:2659; cópia `app/docs/BACKLOG.md:2650`.

- **FEITO — grade por obra, nove casas, contagem, complementos e obsoletas.** `app/docs/GRADE-MESTRA.md:1`, `:574`, `:1608`. Gerador `bin/placar_grade.py:32`, `:415`, `:443`. Teste `bin/tests/test_grade_fonte_em_dados.py:146`.
- **SUPERADO — Markdown como fonte e ausência de montador.** Aval GRADE-FONTE-EM-DADOS tornou o JSON a fonte e o Markdown uma projeção. `app/docs/PROMPTS.md:3495`, `:3551`, `app/docs/GRADE-MESTRA.json:3`, `bin/placar_grade.py:520`.
- **FEITO — escritor único do PLACAR e cabeçalho, selo e publicação.** `bin/placar_grade.py:520`, `:722`, `bin/relato.sh:114`, `:224`. Testes `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_grade_fonte_em_dados.py:289`.
- **FEITO — estrutura da segunda passada e manutenção prevista pela L-106.** `app/docs/GRADE-MESTRA.md:7`, `app/docs/LEIS.md:134`. Amostras históricas, publicação externa e cumprimento em cada commit [nao verificado].

**Destino: ARQUIVA FEITA.** A entrega material existe na forma aprovada pela GRADE-FONTE-EM-DADOS. `bin/placar_grade.py:520`, `bin/tests/test_grade_fonte_em_dados.py:146`.

## 7. E3-10-CURA-NO-ESCRITOR

Anexo BACKLOG.md:2661; cópia `app/docs/BACKLOG.md:2652`.

- **SUPERADO — censo do escritor pela trilha.** O registro da apuração encaminhou a cura às duas portas candidatas, `_nascer` e `responder_automaticamente`. `app/docs/RELATO-ARQUIVO.md:46486`. Atribuição individual das 143 perguntas [nao verificado].
- **FEITO — cura nas portas.** Ambas recusam o par ilegal através de `recusa_par_ilegal`. `app/chamados/models.py:3492`, `app/chamados/services/disputa_emissao.py:1910`, `app/chamados/services/fio.py:2075`. REDs em `app/chamados/tests/test_e3_10_cura_no_escritor.py:55`, `:96`, `:162`. Selo de escritores com mutantes em `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:261`. Resultado histórico dos mutantes M1–M3 [nao verificado].
- **FEITO — respostas_sem_veredito consulta o predicado vigente.** Delega a `pergunta_respondida` da L-130. `app/chamados/models.py:2103`, `app/chamados/juizes.py:1745`. Teste `app/chamados/tests/test_e3_10_cura_no_escritor.py:127`.
- **SUPERADO — 142 passivas na lista do admin sem zerar carimbo.** L-130 e F5-L1-VALE-L130-1811 determinam pendência no app para instante sem texto em disputa aberta. `app/docs/LEIS.md:153`, `app/docs/CORTES.md:649`. Código `app/chamados/services/pergunta_no_app.py:106`. Teste `app/chamados/tests/test_o261e_f5_alcance.py:184`.
- **SUPERADO — tratamento do estoque pelo critério anterior.** L-130 define devolução com trilha das abertas e autorização própria para entregues. Porta `app/chamados/services/validacao.py:442`, comando `app/chamados/management/commands/estoque_l130_instante_sem_texto.py:31`, teste `app/chamados/tests/test_f1nova_b2_leitores.py:258`. Apply efetivo e situação atual de #22394 [nao verificado].

**Destino: ARQUIVA SUPERADA.** Cura na origem implementada. O estoque segue o corte posterior L-130. `app/docs/LEIS.md:153`, `app/docs/CORTES.md:649`.

## 19/12 04:48 · sessao 91c211756336 · - · - · origem=Ronald (tmux)

### E4C-F5-FILA-OPUS — ARQUIVA FEITA

Todos os cinco itens têm implementação e testes na cópia. [nao verificado]

- **FEITO:** três fontes unificadas por `DecisaoPergunta.composta`. `app/chamados/models.py:4450,5150`, `app/chamados/services/pergunta_no_app.py:106`, `app/chamados/services/fio.py:240`. Testes `app/chamados/tests/test_e4c_f5_voltaA_sitios.py:45,55,67` e `test_e4c_f5_opus_models.py:88`.
- **FEITO:** iteração em lotes com prefetch. `app/chamados/services/vigia_texto_resposta.py:11`, teste `app/chamados/tests/test_e4c_f5_contador_texto.py:89`.
- **FEITO:** campo sem leitor removido. `app/chamados/management/commands/vigiar_fio_morto.py:294`, teste de ausência `app/chamados/tests/test_e4c_f5_contador_texto.py:71`.
- **FEITO:** selo identifica variáveis renomeadas. `app/chamados/tests/test_e4c_f5_volta1_leem_o_ato.py:155,222,232`.
- **FEITO:** comparação literal de caixa e espaços. `app/chamados/services/vigia_texto_resposta.py:23`, testes `app/chamados/tests/test_e4c_f5_contador_texto.py:41,52`.

Avais e decisões registrados em `app/docs/RELATO-ARQUIVO.md:44476,44490` e `app/docs/RELATO.md:11852,13205,13214`. Execução das suítes [nao verificado].

### ORFAS-VOLTOU — ABERTA COM RESTO

- **FEITO:** trilhas do nascimento e reate. `app/chamados/models.py:3690`, `app/chamados/services/disputa_emissao.py:492`, testes `app/chamados/tests/test_emissao_reata_orfa.py:57,137,151,230,257,294,303`.
- **FEITO:** porta canônica de reate e contador. `app/chamados/reconciliador.py:1842,1890`, `app/chamados/management/commands/reconciliar_chamados.py:113,132`, testes `app/chamados/tests/test_reconciliar_pergunta_orfa.py:53,61,114` e `test_selo_universo_reconciliador.py:70`.
- **ABERTO:** publicação do contador no estado e RELATO. `app/docs/BACKLOG.md:2192`.
- **SUPERADO:** layout inválido pela CODIGO-DOMINIO-VALIDO. `app/docs/BACKLOG.md:2181`, `app/folha/export.py:993`, `app/folha/tests/test_codigo_dominio_invalido.py:90,96`. Correção cadastral individual [nao verificado].
- **ABERTO:** estancar o nascimento sem destino. `app/chamados/services/disputa_emissao.py:490`, teste que conserva órfã `app/chamados/tests/test_emissao_reata_orfa.py:137`.
- **FEITO:** validação pela porta existente, inclusive órfã no cartão do pai. `app/chamados/services/fio.py:845`, teste `app/chamados/tests/test_raiz_disputa_acervo.py:133`.
- **ABERTO:** destino terminal de todo estoque residual. `app/chamados/tests/test_raiz_disputa_acervo.py:174`, `app/chamados/services/vigia_fio.py:210`.
- **ABERTO:** alinhamento do acervo pai/disputa. `app/docs/BACKLOG.md:2348`. Guarda existente em `app/chamados/models.py:185`, teste `app/chamados/tests/test_disputa_s127.py:58`.
- **ABERTO:** critérios do corte de reabertura, queda do contador, quatro perguntas 72012–72015 validáveis e DIFF de dinheiro [nao verificado]. Funções reais `app/chamados/reconciliador.py:1842`, `app/chamados/services/fio.py:380`, `app/folha/services/vigia_txt.py:120`.

**Resto:** Estancar nascimento sem destino, dar destino terminal ao estoque, alinhar pai/disputa, publicar vigia e provar queda, quatro validações e DIFF. `app/docs/CORTES.md:745-750`.

## 19/12 04:48 · sessao 39dbc46812d9 · - · - · origem=Ronald (tmux)

### FIO-E0-V4-E4B — ABERTA COM RESTO

- **FEITO** — backfill pela porta canônica, com planejamento pelo C19, reabertura pelo S143, registro append-only e fábrica/materializador. Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-121,202-238`. Testes `app/chamados/tests/test_e4_backfill.py:117-145,167-184` e `test_e4_passivo.py:57-97`. Aval `app/docs/PROMPTS.md:2042,2075`.
- **FEITO** — DRY padrão por competência, rollback, DIFF, relação de exportadas, guarda e revalidação. Código `app/chamados/management/commands/backfill_fio_morto_e4b.py:358-405,435-446,509-510,594-613,646-656`. Testes `app/chamados/tests/test_e4b_classe_e_memoria.py:733-798` e `test_e4b_c4_orm.py:668-687`.
- **SUPERADO** — divergência de 116+112 dias entre tarefa e vigia, pela E3-TROCA-PELO-DIFF (`app/docs/PROMPTS.md:2078`, `app/docs/BACKLOG.md:2570`). O vigia consulta a tarefa em `app/chamados/services/vigia_fio.py:644-654`, testado em `app/chamados/tests/test_e3_leitores_c17_chamadores.py:174-198`. Contagem atual [nao verificado].
- **SUPERADO** — pergunta de lei dos 42+3 dias pelo aval E4B-CLASSE-E-ALCANCE (`app/docs/PROMPTS.md:2075`, `app/docs/RELATO-ARQUIVO.md:46969`). Implementação `app/chamados/services/disputa_emissao.py:2102-2150`, testes `app/chamados/tests/test_e4_passivo.py:74-97`.
- **ABERTO** — itens 18–19 permanecem no fim do programa, expressamente em `app/docs/PROMPTS.md:2141,2320,2326` e `app/docs/GRADE-MESTRA.md:765`. O apply dos 24 depende da COMP-PAGA (`app/docs/BACKLOG.md:2411`). Execução produtiva, DIFF atual, push e números atuais [nao verificado]. Funções reais `app/chamados/services/vigia_fio.py:524`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:365`.

**Resto** — Itens 18–19 no fim do programa: DIFF das exportadas, autorização ! e apply/recalculo. (`app/docs/GRADE-MESTRA.md:765`, `app/docs/PROMPTS.md:2320,2326`)

### GRADE-MESTRA — ARQUIVA FEITA

- **FEITO** — documento por obra, nove casas, estados, contagem por balde, complementos por mãe e obsoletas separadas. `app/docs/GRADE-MESTRA.md:1-30,574,1608`, `bin/placar_grade.py:32-45,72-85,415-511`. Testes `bin/tests/test_grade_fonte_em_dados.py:146-175,608-656`.
- **SUPERADO** — Markdown como fonte, pelo aval GRADE-FONTE-EM-DADOS (`app/docs/PROMPTS.md:3495,3551`). JSON com um registro por linha (`app/docs/GRADE-MESTRA.json:3-8`), Markdown gerado (`bin/placar_grade.py:520-550`). MAPA-20-DERIVADO declarado obsoleto em `app/docs/GRADE-MESTRA.md:1674`.
- **FEITO** — escritor único do cabeçalho e placar, selo e caminho de publicação. `bin/placar_grade.py:520-550,722-746`, `bin/relato.sh:114-127,224,246,260-262`, `bin/tests/test_placar_grade.sh:8-21`, `bin/tests/test_grade_fonte_em_dados.py:289-332`.
- A segunda passada histórica está registrada em `app/docs/GRADE-MESTRA.md:7`. O instrumento prova a existência das categorias, a amostra histórica, os logs e a publicação externa permanecem [nao verificado]. A manutenção em cada commit é conduta pela L-106, `app/docs/LEIS.md:134`. Cumprimento em todos os commits [nao verificado].

## 19/12 04:47 · sessao bbe992f5a8be · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, R1–R4, tetos e suite | onde: app/chamados/reconciliador.py:1141

## 1. Cura entregue

- **D1.** A posse da trava é consultada antes da primeira leitura de `_ex`. Quem chega a `abrir` sem essa posse adquire a trava e relê o chamado. A recusa barata antecede o atomic. `app/chamados/reconciliador.py:1111-1152`.
- **D2.** A função local `_vetada` reúne os vetos existentes. Quando B perde a condição de vivo, eles voltam a valer sob a trava, seguidos da consulta de cobrança viva. `app/chamados/reconciliador.py:1042-1108,1144-1152`.
- **D3.** A classificação é atualizada nos dois sentidos. Se B passou a vivo, a costura prossegue pelo destino vigente. `app/chamados/reconciliador.py:1145-1152`.
- **D6.** R1–R3 foram preservados integralmente. Os testes novos foram acrescentados depois deles. `app/chamados/tests/test_emissao_reemite_c2.py:402-441,496-587`.

A chamada da régua permanece na origem, avaliada sob demanda, para preservar o censo AST existente. A conferência isolada desse censo em memória encontrou a ocorrência esperada. `app/chamados/reconciliador.py:1039,1104`, `app/chamados/tests/test_o261_veto_na_porta.py:186,292`.

`abrir` continua sendo a porta de nascimento e renascimento. O reaponte permanece posterior ao atomic da emissão. `app/chamados/models.py:998-1024`, `app/chamados/reconciliador.py:1171,1215`.

## 2. D5 — lavra no mesmo ato

**A lavra pode invalidar a classificação mesmo com o Colaborador travado.**

`julgar_celula` admite julgamento síncrono sob essa trava e o cartório pode executar `reconciliar` por dedup. `app/ponto/services/cartorio.py:2426-2447,2482,1113,1966`.

Por isso, `_ctx_c2` registra a tentativa de lavra. Depois dela, o C2 relê B e recompõe a autorização, inclusive quando a tentativa levantou uma exceção capturada pelo contexto. `app/chamados/reconciliador.py:865,895,1162-1170`.

Acrescentei um RED específico que simula a chamada síncrona do cartório utilizando as portas reais de lavra e encerramento. `app/chamados/tests/test_emissao_reemite_c2.py:557-587`. Execução PostgreSQL [nao verificado].

## 3. D4 — conta de consultas

Convenções da conta estática:

- **G** — consultas dos gates comuns.
- **E** — consultas adicionais dos vetos de emissão.
- **V** — custo de reaplicar `_vetada(False)`.
- **Q** — consulta C8 e eventual busca das outras cobranças.
- **A** — preparação do contexto, `abrir` e costura, quando autorizados.

`app/chamados/reconciliador.py:1042-1137,1159-1215`.

| Caminho | Base | Entrega | Delta |
|---|---:|---:|---:|
| Recusa barata de emissão | Mesmo prefixo de gates | Mesmo prefixo | 0 |
| B vivo, C já travado | 1 + G + 1 + A | 1 + G + A | −1 |
| B continua vivo, C ainda livre | 1 + G + 1 + A | 1 + G + 4 + A | +3 |
| Emissão, C já travado | 1 + G + E + 3 + Q + A | 1 + G + E + 2 + Q + A | −1 |
| Emissão, C ainda livre | 1 + G + E + 3 + Q + A | 1 + G + E + 4 + Q + A | +1 |

A conta considera uma execução sem tentativa de lavra, com o custo transacional equivalente ao caminho medido no anexo x_3. A consulta de protestos anteriormente feita na costura viva foi dispensada. `app/chamados/reconciliador.py:1068-1075,1141-1152`.

Nos caminhos de mudança de estado:

- **Vivo → terminal:** a emissão passa a pagar V e, se autorizada, Q.
- **Terminal → vivo:** a releitura acrescenta uma consulta e dispensa Q.
- **Tentativa de lavra:** acrescenta uma releitura, com reposição dos vetos se B perdeu a condição de vivo.

`app/chamados/reconciliador.py:1144-1170`.

**Teto 224:** a fixture cria os chamados pela porta que registra C antes da medição. A costura ordinária reutiliza essa posse, com delta estático de −1 por costura. `app/ponto/tests/test_selo_chokepoint_escrita.py:512-534`, `app/chamados/models.py:1157-1165`, `app/chamados/services/trava_do_colaborador.py:55-84`.

**Teto 32:** o veto barato permanece anterior à aquisição da trava, com delta estático zero. `app/ponto/tests/test_selo_chokepoint_escrita.py:404-414`, `app/chamados/reconciliador.py:1111-1118`.

Os dois tetos permanecem intactos. Resultado medido [nao verificado].

## 4. RED-CERTO

| Teste | Resultado exigido | Mutante | [nao verificado]
|---|---|---|
| RED A — B fecha por dedup | False, B resolvido, T único vivo, zero renascimentos | M1 |
| RED B — B renasce durante a espera | True, pergunta costurada em B | M3 |
| Controle — B continua vivo | Costura mesmo abaixo do piso e com T vivo | Controle |
| RED C — B fecha sem T | False, B terminal, zero renascimentos | M2 |
| RED da lavra síncrona | B terminal, T único vivo, zero renascimentos | M4 |

`app/chamados/tests/test_emissao_reemite_c2.py:496,515,534,547,557`.

O intercalador existente confirma a espera pela trava através de `pg_blocking_pids`. O primeiro encerramento permanece sem commit enquanto a segunda conexão lê o estado anteriormente confirmado. A trilha de renascimento é conferida diretamente em `LogAuditoria`. `app/chamados/tests/test_emissao_reemite_c2.py:327-384,466-493`.

Os REDs A e C também verificam que o próprio gate admitiria o renascimento pelo marco de saída, evitando um teste verde por recusa independente da cura. `app/chamados/tests/test_emissao_reemite_c2.py:466-475`.

Execução dos REDs e morte dos mutantes [nao verificado].

## 5. Mutantes sobre a entrega

Os quatro textos mutantes foram compilados em memória. Execução ORM [nao verificado].

### M1 — retira a releitura sob C

RED esperado em `test_RED_A_b_fecha_por_dedup_entre_leitura_e_trava`, pela transição indevida de renascimento. `app/chamados/tests/test_emissao_reemite_c2.py:486,496`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1142,8 +1142,6 @@
         if not _ja_travado:
             PerguntaDisputa.trava_do_colaborador(colab)
             _era_costura = _costura_no_vivo
-            _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
-            _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
             # Se perdeu a dispensa de emissao, os vetos antes dispensados voltam sob C.
             if _era_costura and not _costura_no_vivo and _vetada(False):
                 return False
```

### M2 — relê sem repor os vetos de emissão

RED esperado em `test_RED_C_b_fecha_sem_outra_cobranca_e_o_piso_veta_renascimento`. A consulta C8 encontra o dia sem cobrança viva e o piso deixa de impedir o renascimento. `app/chamados/tests/test_emissao_reemite_c2.py:547`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1144,9 +1144,6 @@
             _era_costura = _costura_no_vivo
             _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
             _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
-            # Se perdeu a dispensa de emissao, os vetos antes dispensados voltam sob C.
-            if _era_costura and not _costura_no_vivo and _vetada(False):
-                return False
         if not _costura_no_vivo and _outra_cobranca_responde():
             return False
 
```

### M3 — elimina o sentido inverso

RED esperado em `test_RED_B_b_renasce_entre_leitura_e_trava`, porque C8 veta a costura no próprio B renascido. `app/chamados/tests/test_emissao_reemite_c2.py:515`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1143,7 +1143,7 @@
             PerguntaDisputa.trava_do_colaborador(colab)
             _era_costura = _costura_no_vivo
             _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
-            _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
+            _costura_no_vivo = _era_costura and _ex is not None and _ex.status_local in VIVOS
             # Se perdeu a dispensa de emissao, os vetos antes dispensados voltam sob C.
             if _era_costura and not _costura_no_vivo and _vetada(False):
                 return False
```

### M4 — elimina a revalidação após a lavra

RED esperado em `test_RED_lavra_do_contexto_fecha_b_sob_a_trava`, pela possibilidade de renascimento de B após o encerramento síncrono. `app/chamados/tests/test_emissao_reemite_c2.py:557`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1159,15 +1159,6 @@
         contexto = _ctx_c2(colab, dia, data_ctx, ao_tentar_lavra=_avisar_lavra)
         # A lavra pode emitir ou reconciliar chamados no proprio ato, mesmo sob C.
         # Revalida apos a tentativa, inclusive se a nomeacao do marco falhou.
-        if tentou_lavrar:
-            _era_costura = _costura_no_vivo
-            _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
-            _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
-            if not _costura_no_vivo:
-                if _era_costura and _vetada(False):
-                    return False
-                if _outra_cobranca_responde():
-                    return False
         ch_novo, _cr = ChamadoColaborador.abrir(
             colaborador=colab, **_chave_c2,
             defaults={
```

## 6. Verificações realizadas

- Compilação em memória dos três arquivos alterados: OK.
- Selo de memória: 2 testes OK, com ajuste exclusivo dos dublês. `app/chamados/tests/test_e4b_c4v11_memoria.py:89,115`.
- Censo AST isolado da régua: ocorrência esperada preservada. `app/chamados/tests/test_o261_veto_na_porta.py:186,292`.

Django, PostgreSQL, R1–R4, REDs ORM, mutantes executados, tetos medidos, suite integral e causalidade em produção [nao verificado]. [nao verificado]

**LEI-AKITA** — origem=`app/chamados/reconciliador.py:953`, testemunha=`_ex` lido sob a trava em `:1145`, RED=`app/chamados/tests/test_emissao_reemite_c2.py:496`, quem-mais-le=reates por batida, emissão e encerramento de filho (`app/ponto/signals.py:245`, `app/chamados/services/disputa_emissao.py:498`, `app/chamados/signals.py:383`), juízes novos=0, padrão=escritor único.

## 19/12 04:47 · sessao 1c0b80c038fe · - · - · origem=Ronald (tmux)

## QUEIMA-ATE-1800

- **FEITO — FERIADO-SEM-LIMITE.** O motor desconta a intra indenizada da dobra, e o vigia usa a mesma função. Testes reproduzem a geometria dos dois casos e demonstram que o vigia aceita o cálculo corrigido e acusa o anterior. `app/ponto/motor_calculo_v2.py:774`, `:1994`, `app/folha/porta_export.py:341`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:172`, `:367`. Pouso registrado em `app/docs/BACKLOG.md:2142`. DIFF e contador atual em produção [nao verificado].
- **SUPERADO — E4d matriz.** Os nove grupos receberam resposta pelo aval E4D-MATRIZ-RESPOSTAS-2511 e passaram à E4D-CONTRATO-ROTA-B. `app/docs/PROMPTS.md:2950`, `app/docs/BACKLOG.md:841`. A reabertura pelo caminho autorizado está implementada e testada em `app/chamados/views.py:1459`, `app/chamados/services/acoes_disputa.py:105`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:121`. Resultados integrais da matriz [nao verificado].
- **SUPERADO — despacho DXG v11g.** A continuidade passou a DXG-R1-RODA-2511, versão v11k. `app/docs/PROMPTS.md:2961`, `app/docs/BACKLOG.md:2153`. Cura de apply33:709, causa dos pushes do col516 e COMMIT [nao verificado]. O relato registra 516 ainda barrado e rollback falso. `app/docs/RELATO.md:11243`. O teste anterior do col516 trata da recusa por paridade de outubro. `app/chamados/tests/test_o261_recusa_fala.py:1`.

**Destino: ARQUIVA SUPERADA.** O despacho de abertura paralela foi absorvido pelas linhas próprias das três obras. `app/docs/PROMPTS.md:2946`, `app/docs/BACKLOG.md:2142`, `:841`, `:2153`. A pendência DXG continua na última.

## GUARDA-LE-O-JUIZ

- **SUPERADO — substituir cadastro manual pelo juiz de exportação.** Os avais LEI-EXPORTADA-B-2511 e DINHEIRO-2-x-L113-2511 restringiram a guarda às competências cadastradas. `app/docs/PROMPTS.md:2957`, `:2958`, `app/docs/LEIS.md:161`. O código mantém apenas setembro e consulta as empresas exportadoras dentro dessa competência. `app/ponto/services/fechamento.py:39`, `:1867`, `:1932`. O teste prova que outubro com TXT e sem chave recalcula, com zero barrados. `app/ponto/tests/test_guarda_10_b.py:152`.
- **SUPERADO — incluir 06/07/08.** O aval posterior determina expressamente que essas competências não pousam na guarda. `app/docs/PROMPTS.md:2957`. Outubro também saiu pelo GUARDA-10-B. `app/docs/PROMPTS.md:2967`, `app/ponto/services/fechamento.py:39`.

**Destino: ARQUIVA SUPERADA**, pelo aval LEI-EXPORTADA-B-2511. `app/docs/PROMPTS.md:2957`.

## 19/12 04:38 · sessao 4980c40b9d9b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 7 | proximo: Code certificar os REDs, mutantes e inteira | onde: app/ponto/juiz_batida.py:285

## D1 a D3 — Valoração da pausa

O juiz existente passa a distinguir `ABAIXO_PISO` de `UMA_PONTA`. A reserva do dia curto incide sobre o déficit antes da valoração histórica da ponta única. `app/ponto/juiz_batida.py:285-324`.

| Caso | Trabalhado (min) | Desconto (min) | Indenização (min) |
|---|---:|---:|---:|
| D1 — 07h–19h, pausa batida de 2 min | 720 | 0 | 60 |
| D2 — 07h–11h, uma ponta | 240 | 0 | 0 |
| D3 — B5, 07h–12h55, uma ponta | 355 | 0 | 0 |
| D3 — 07h–19h, uma ponta | 720 | 0 | 60 |

- **D1.** Os 2 minutos ficam abaixo do piso de reconhecimento de 15 minutos. Gozo zero, déficit de 60. Acrescentei a cobrança explícita do desconto zero ao RED existente. `app/ponto/turnos.py:482`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217-223`.
- **D2.** Base de 240 minutos com déficit potencial de 60 publica `DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA`. Reforcei o teste com o estado `UMA_PONTA` e os minutos conservados. `app/ponto/juiz_batida.py:311-312`, `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:258-261`.
- **D3.** Os contratos B5 são compatíveis com D1 e D2 pela leitura da regra. A jornada de 355 minutos conserva indenização zero e a de 720 conserva os 60 minutos históricos. `app/ponto/juiz_batida.py:313-318`, `app/ponto/tests/test_intervalo_reducao_f9.py:96`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:210`. Execução [nao verificado].

## D4 — Os cinco casos corrigidos

| Caso | Conta pela regra | Esperado | Onde |
|---|---|---|---|
| 37 — API | 721 − 60 = 661 min | 11,0 h online, fotografia 12,0 h | `app/api/tests/test_espelho_app_fonte_e_geometria.py:92-125` |
| 38 — G03 | Assumido: 420 − 60 = 360 min noturnos. Folga: 420 min noturnos | 6,857142… h e 8,00 h legais | `app/ponto/tests/test_o10b_editar_dia_troca.py:171-198` |
| 39 — Régua por fatia | A: 540 − 60 = 480 min noturnos. B: 420 min noturnos, pausa no diurno | 9,14 + 8,00 = 17,14 h | `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-100` |
| 40 — PDF | Mesmos 480 + 420 min noturnos de relógio | 17,14 h legais | `app/ponto/tests/test_regua_por_fatia_na_janela.py:212-224` |
| 42 — O317 | Prorrogação ligada: 480 min noturnos. Desligada: 420 min | 9,14 h e depois 8,00 h | `app/chamados/tests/test_o317_b1_lavra_unica.py:627-709` |

A duração de 60 minutos e a flag `False` estão explícitas nos cadastros corrigidos. A régua CLT está explícita no G03, que ganhou também o controle do plantão normal de 05/11 com os mesmos marcos. `app/api/tests/test_espelho_app_fonte_e_geometria.py:59`, `app/ponto/tests/test_o10b_editar_dia_troca.py:76-82,191-198`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:129-133`, `app/chamados/tests/test_o317_b1_lavra_unica.py:629`.

Ajustei ainda a alimentação do controle **isolado** das duas réguas, pois o juiz exige o vínculo e as células da fatia para decidir a pausa. A chamada continua pelo motor real e conserva sua asserção. `app/ponto/juiz_batida.py:879-882`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:170-191`.

A rejeição dos 16,00 h, as tolerâncias originais e as cobranças da lavra única foram preservadas. `app/ponto/tests/test_regua_por_fatia_na_janela.py:203-224`, `app/chamados/tests/test_o317_b1_lavra_unica.py:698-712`.

## RED-CERTO — Mutantes sobre a entrega

Os três patches abaixo foram gerados sobre o arquivo entregue e conferidos sintaticamente em memória. Aplicação e morte dos mutantes [nao verificado].

### 1. ABAIXO_PISO volta à conservação histórica

Deve morrer `test_red_10_duas_marcas_abaixo_do_piso`, pelo retorno aos 718 minutos trabalhados e 58 indenizados informados no brief. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -293,5 +293,5 @@
     deficit = 0.0
     legado = contexto.get('valoracao_main')
-    if pausa['estado'] == 'UMA_PONTA':
+    if pausa['estado'] in ('UMA_PONTA', 'ABAIXO_PISO'):
         # Uma pausa sem par não permite recompor o déficit de várias pausas.
         if quantidade != 1 or (legado is not None and legado['intervalos']):
@@ -301,5 +301,5 @@
         pausa['devido'] = devido_total
         deficit = max(0.0, devido_total - desconto_base)
-    elif pausa['estado'] in ('BATIDA', 'ABAIXO_PISO'):
+    elif pausa['estado'] == 'BATIDA':
         # L-031: duas marcas abaixo do piso comprovam supressão integral do gozo.
         if contexto['familia'] == '12x36' and bruto <= 360 and desconto > 0:
@@ -311,5 +311,5 @@
     if deficit > 0 and base <= 240:
         return 'DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA'
-    if pausa['estado'] == 'UMA_PONTA':
+    if pausa['estado'] in ('UMA_PONTA', 'ABAIXO_PISO'):
         # B5: a indenização da pausa sem par conserva a valoração histórica.
         if legado is not None:
```

### 2. UMA_PONTA cria déficit indevido

Deve morrer `test_B5_uma_ponta_curta_preserva_valor_historico`, pela criação de 60 minutos de indenização no dia de 355 minutos. `app/ponto/tests/test_intervalo_reducao_f9.py:96`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -311,10 +311,4 @@
     if deficit > 0 and base <= 240:
         return 'DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA'
-    if pausa['estado'] == 'UMA_PONTA':
-        # B5: a indenização da pausa sem par conserva a valoração histórica.
-        if legado is not None:
-            deficit = _valoracao_intervalo_main(contexto)['deficit']
-        else:
-            deficit = devido_total if base > 360 and devido_total > TOLERANCIA_INTRA_MIN else 0.0
     noturno = minutos_noturnos_dos_intervalos(
         e, s, recorte, prorrogacao=contexto['prorrogacao_pos5h'])
```

### 3. Dia curto perde a classe reservada

Deve morrer `test_conservacao_sem_pausa_dia_curto_e_ajuste_nao_comprovado`, pela publicação de `DETERMINADO` no lugar da classe exigida. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:229,256`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -309,6 +309,4 @@
         pausa['devido'] = devido_total if quantidade == 1 else pausa['nominal']
         deficit = max(0.0, pausa['devido'] - desconto_base)
-    if deficit > 0 and base <= 240:
-        return 'DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA'
     if pausa['estado'] == 'UMA_PONTA':
         # B5: a indenização da pausa sem par conserva a valoração histórica.
```

## D5 — Conferências

- Parse AST concluído nos sete arquivos entregues.
- Censo AST antes e depois com composição idêntica de **82 funções**, oito pareadores e 53 derivações de dia. A condição para registrar alteração da composição no `r.md` ficou ausente. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:134-136`.

**LEI-AKITA** — origem `app/ponto/juiz_batida.py:285`. Testemunha da decisão da pausa consumida pelo motor e pelo calculador. Juízes novos = 0. `app/ponto/motor_calculo_v2.py:2120`, `app/ponto/calculador/regras.py:866`.

REDs, controles, mutantes executados, mypy, inteira, DIFF sombra e opus final **[nao verificado]**. A certificação cabe ao Code e ao verificador.

## 19/12 04:37 · sessao 74d619c3a4f6 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado | proximo: medir os reenvios antes do pouso | onde: app/api/views.py:1992-1993.

## 1. As duas portas

**FILA 11 confirmada por leitura.**

| Porta | Main | Versão nova (x_2) |
|---|---|---|
| Aplicativo | Cria outra justificativa pendente, ignora a recusa do vínculo e retorna sucesso. `app/api/views.py:1972-1993` | Desfaz a gravação quando o vínculo falha. O 400 é informado pelo x_1, que cita `app/ponto/services/justificativa.py:172-178`. |
| Web | Desfaz a gravação e informa que não conseguiu vincular. `app/ponto/views.py:1714-1735` | A mesma recusa passa pelo serviço compartilhado, conforme x_1, `app/ponto/views.py:1639-1648`. |

A causa é a regra **PRIMEIRO VALE**. O escritor do vínculo recusa qualquer substituição de justificativa já apontada, inclusive quando rejeitada. `app/chamados/services/vinculos.py:81-90`.

O teste existente confirma que a rejeição pelo DP conserva o chamado vivo. `app/ponto/tests/test_justificativa_encerra_origem.py:131-139`.

Há outros caminhos de contato:

- Aplicativo permite enviar mensagem no chamado pelo POST de `chamados/v2/`. `app/api/views.py:955-985`.
- Web permite declarar horário ou motivo de não trabalho nas cobranças de furo e enviar mensagens nos demais chamados. `app/chamados/views.py:1079-1143`.
- Ambas as portas permitem responder perguntas de disputa que continuem vivas. `app/api/views.py:2616-2638`, `app/chamados/views.py:1278-1320`.

Portanto, perde-se o caminho de reenvio formal da justificativa pelo aplicativo. A disponibilidade efetiva desses outros caminhos para cada colaborador rejeitado permanece [nao verificado].

A cópia fornecida não contém metadados Git para conferir o hash, nem as views novas completas. A tradução HTTP da recusa nova foi informada pelo x_1. [nao verificado]

## 2. Lei e contrato escrito

- `app/docs/PROMPTS.md:2105` determina serviço único, vínculo pelo dia do fato e abertura de envelope quando não houver cobrança.
- `app/docs/PROMPTS.md:1616`, combinado com `app/ponto/services/justificativa.py:37-55`, registra a obra que atribui à **aprovação** o efeito de encerrar o chamado.
- `app/docs/LEIS.md:153` (L-130) disciplina a resposta e a reabertura de **PerguntaDisputa**.
- `app/docs/LEIS.md:143` (L-120) exige ausência de travas sem saída decorrentes de defeito do sistema.

Não encontrei nos três documentos decisão explícita sobre o direito de reenviar uma justificativa rejeitada. O contrato D5/R4 mencionado pelo x_1 não está disponível para conferência. [nao verificado]

## 3. Sonda somente leitura

A unidade é a rejeição datada desde 01/10/2026. O mesmo dia de trabalho significa igualdade de `data_turno`, independentemente da data civil do reenvio. `app/ponto/models.py:149,169`.

Campos e autoridades utilizados:

| Campo ou regra | Fonte |
|---|---|
| Justificativa: colaborador, entrada, dia, saída | `app/ponto/models.py:141-157` |
| Status, autor e instante da decisão | `app/ponto/models.py:164-170` |
| Chamado de origem e criação | `app/ponto/models.py:178-185` |
| Chamado: colaborador, módulo, célula, estado e ponteiro | `app/chamados/models.py:52-87` |
| Módulos de cobrança e estados vivos | `app/chamados/catalogo/modulos.py:83`, `app/chamados/catalogo/motor.py:24` |
| Dia canônico | `app/chamados/juizes.py:90-141` |
| Trilha histórica de estado | `app/core/models.py:296-307`, `app/chamados/models.py:330-333,1319-1322` |

A sonda imprime totais, contagens mensais e IDs internos. Reconstrói o estado histórico pela trilha e apresenta os casos indeterminados. Execução prevista por `bin/sonda_leitura.sh <arquivo.py>`, conforme `bin/sonda_leitura.sh:3-5,239-240`.

```python
import logging
from collections import defaultdict
from datetime import datetime

from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.modulos import COBRANCAS_DO_TURNO
from chamados.catalogo.motor import VIVOS
from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador
from core.models import LogAuditoria
from ponto.models import Justificativa

inicio = timezone.make_aware(datetime(2026, 10, 1))
agora = timezone.now()

medidas = defaultdict(lambda: defaultdict(set))
reenvios_por_mes = defaultdict(set)

def registrar(mes, campo, identificador):
    medidas["TOTAL"][campo].add(identificador)
    medidas[mes][campo].add(identificador)

def mes_de(instante):
    return timezone.localtime(instante).strftime("%Y-%m")

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )

    rejeitadas = list(
        Justificativa.objects.filter(
            status="rejeitada",
            aprovada_em__gte=inicio,
            aprovada_em__lte=agora,
        ).values_list(
            "pk", "colaborador_id", "data_turno",
            "aprovada_em", "aprovada_por_id",
        )
    )

    chaves = {(r[1], r[2]) for r in rejeitadas}
    colabs = {r[1] for r in rejeitadas}
    dias = {r[2] for r in rejeitadas}

    cobrancas = ChamadoColaborador.objects.filter(
        colaborador_id__in=colabs,
        modulo_origem__in=COBRANCAS_DO_TURNO,
    ).select_related("celula")

    por_dia = defaultdict(list)

    nivel_log = logging.root.manager.disable
    logging.disable(logging.CRITICAL)
    try:
        for ch in cobrancas.iterator(chunk_size=500):
            chave = (ch.colaborador_id, dia_do_fato(ch))
            if chave in chaves:
                por_dia[chave].append(ch)
    finally:
        logging.disable(nivel_log)

    ids_ch = {ch.pk for cs in por_dia.values() for ch in cs}
    trilhas = defaultdict(list)

    for cid, instante, antes, depois in (
        LogAuditoria.objects.filter(
            modelo="ChamadoColaborador",
            objeto_id__in=ids_ch,
            acao__in=("estado_chamado", "nascimento_chamado"),
        ).order_by("criado_em", "pk").values_list(
            "objeto_id", "criado_em",
            "valor_antes__status_local",
            "valor_depois__status_local",
        ).iterator(chunk_size=2000)
    ):
        trilhas[cid].append((instante, antes, depois))

    estados = set(dict(ChamadoColaborador.STATUS_CHOICES))

    def viva_em(ch, instante):
        if ch.criado_em > instante:
            return False

        anterior = None
        posterior = ch.status_local

        for em, antes, depois in trilhas[ch.pk]:
            if em <= instante:
                anterior = depois
            else:
                posterior = antes
                break

        if anterior is None:
            if trilhas[ch.pk] and posterior in estados:
                return posterior in VIVOS
            return None

        if anterior not in estados or anterior != posterior:
            return None

        return anterior in VIVOS

    posteriores = defaultdict(list)

    for linha in Justificativa.objects.filter(
        colaborador_id__in=colabs,
        data_turno__in=dias,
        criado_em__gt=inicio,
        criado_em__lte=agora,
    ).values_list(
        "pk", "colaborador_id", "data_turno", "criado_em",
        "chamado_origem_id", "batida_entrada_id",
        "saida_informada",
    ).iterator(chunk_size=1000):
        posteriores[(linha[1], linha[2])].append(linha)

    for jid, colab, dia, rejeicao, autor in rejeitadas:
        mes = mes_de(rejeicao)
        registrar(mes, "rejeitadas_datadas", jid)

        if autor is None:
            registrar(mes, "rejeitadas_sem_autor", jid)

        cs = por_dia[(colab, dia)]
        estados_rejeicao = {ch.pk: viva_em(ch, rejeicao) for ch in cs}

        if any(v is True for v in estados_rejeicao.values()):
            registrar(mes, "rejeitadas_com_viva_pela_trilha", jid)
        elif not cs or any(v is None for v in estados_rejeicao.values()):
            registrar(mes, "rejeitadas_estado_indeterminado", jid)
        else:
            registrar(mes, "rejeitadas_sem_viva_pela_trilha", jid)

        if any(ch.status_local in VIVOS for ch in cs):
            registrar(mes, "rejeitadas_com_viva_hoje", jid)

        por_id = {ch.pk: ch for ch in cs}

        for novo, _, _, criado, origem, entrada, saida in (
            posteriores[(colab, dia)]
        ):
            if novo == jid or criado <= rejeicao:
                continue

            registrar(mes, "colabs_com_nova_justificativa", colab)

            ch = por_id.get(origem)
            if ch is None:
                continue

            if ch.justificativa_relacionada_id != jid:
                continue

            if entrada is not None or saida is not None:
                continue

            registrar(mes, "colabs_compativeis_app", colab)
            registrar(mes, "pares_compativeis_app",
                      (jid, novo, ch.pk))

            if (
                estados_rejeicao[ch.pk] is True
                and viva_em(ch, criado) is True
            ):
                registrar(mes, "colabs_compativeis_app_viva", colab)
                registrar(mes, "pares_compativeis_app_viva",
                          (jid, novo, ch.pk))

            reenvios_por_mes[mes_de(criado)].add(colab)

campos = (
    "rejeitadas_datadas",
    "rejeitadas_sem_autor",
    "rejeitadas_com_viva_pela_trilha",
    "rejeitadas_estado_indeterminado",
    "rejeitadas_sem_viva_pela_trilha",
    "rejeitadas_com_viva_hoje",
    "colabs_com_nova_justificativa",
    "colabs_compativeis_app",
    "pares_compativeis_app",
    "colabs_compativeis_app_viva",
    "pares_compativeis_app_viva",
)

medidas["TOTAL"]

for periodo, grupos in sorted(medidas.items()):
    print(periodo)
    for campo in campos:
        ids = sorted(grupos[campo])
        print(campo, len(ids), ids)

for mes, ids in sorted(reenvios_por_mes.items()):
    print("mes_do_reenvio", mes, len(ids), sorted(ids))
```

**Limites da medida:**

- O modelo não grava a porta de envio. Outra justificativa posterior, sem entrada e saída informadas, vinculada à cobrança que conserva o ponteiro rejeitado é compatível com o comportamento da API. Sua origem efetiva permanece [nao verificado]. `app/ponto/models.py:141-185`, `app/api/views.py:1982-1993`.
- Reenvios que apenas atualizaram uma pendente existente não são individualizáveis pelo registro atual. `app/api/views.py:1975-1980`.
- Rejeições automáticas não necessariamente gravam instante de decisão. `app/ponto/services/justificativa.py:329-340`.
- A trilha de estado é best effort e teve um defeito de ordenação identificado antes da correção de 26/10. `app/core/observ.py:94-110`, `app/chamados/models.py:313-333`. A situação histórica exata de todos os chamados permanece [nao verificado].
- A sonda não foi executada em produção. Frequência e quantidade real de colaboradores [nao verificado].

## 4. Recomendação

**Manter o 400**, com a mensagem “O DP já rejeitou a justificativa desta cobrança. Para complementar, envie uma mensagem no atendimento desse dia.” Menor diff: especializar a mensagem quando o ponteiro estiver rejeitado, preservando a recusa genérica nos demais casos. `app/ponto/services/justificativa.py:172-178` (x_2), `app/chamados/services/vinculos.py:81-90`.

## 19/12 04:30 · sessao 61ab63526d11 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: verificação pelo Code e opus | onde: app/core/tests/test_medida_turno_do_par.py:518

**D1 — Registro corrigido**

Os quatro nomes de `x_1` foram acrescentados em ordem, com o comentário da causa. Todos integram o juiz do turno.

- `_compor_fechos_adiados` — exige concordância dos dois donos. `app/ponto/turnos.py:1942`
- `_compor_fechos_adiados.assinatura` — identifica as peças do fecho. `app/ponto/turnos.py:1947`
- `_materializar_fecho_com_aviso` — efetiva o fecho autorizado. `app/ponto/turnos.py:1178`
- `_pks_do_turno` — identifica as batidas para verificar exclusividade. `app/ponto/turnos.py:1958`

**D2/D3 — Censo AST após a edição**

| Registro | Registrado | Medido | Local |
|---|---:|---:|---|
| Pareadores | 9 | 9 | test_medida_turno_do_par.py:131 |
| Derivações de dia | 54 | 54 | test_medida_turno_do_par.py:131 |
| A1 | 6 | 6 | test_medida_turno_do_par.py:132 |
| B1 | 51 | 51 | test_medida_turno_do_par.py:132 |
| Composição | 60 | 60 | test_medida_turno_do_par.py:133 |
| Identidades de REGISTRO | 63 | 63 | test_medida_turno_do_par.py:198 |
| Contagens por ocorrência | 117 | 117 | test_medida_turno_do_par.py:263 |
| CLASSIFICAR | 135 | 135 | test_medida_turno_do_par.py:327 |

Igualdade integral dos registros, inclusive identidades e contagens individuais. O diff contém somente quatro entradas e um comentário. `app/core/tests/test_medida_turno_do_par.py:157`

**RED-CERTO**

- Antes da edição, 3 verdes e 1 RED por ausência dos quatro nomes.
- Depois da edição, 4 verdes.
- Mutante equivalente ao estado anterior — retirar as quatro entradas acrescentadas de `COMPOSICAO_REGISTRADA`. O RED reproduzido foi `composicao mudou: registrar no MESMO commit`. `app/core/tests/test_medida_turno_do_par.py:515`

Execução em memória, sem Django e com bytecode desabilitado. `app/core/tests/test_medida_turno_do_par.py:44`

Suite completa de 131 testes e certificação pelo Code e opus: [nao verificado]. [nao verificado]

## 19/12 04:28 · sessao c5463220c830 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 5 | proximo: corrigir os cinco casos pela regra, certificar os REDs e medir na sombra | onde: app/docs/LEIS.md:82

# INTERVALO-PRE-ASSINALADO-CONTRATO

**DECIDIDO PELA LEI:** as cinco asserções precisam de correção nos casos de teste. A duração de 60 minutos integra o cadastro vigente. No G03, a célula do dia assumido declara pausa, enquanto a célula de folga carece desse marco. A distinção tem fundamento em decisões anteriores à obra. `app/docs/LEIS.md:71,82,138`, `app/docs/BACKLOG.md:1270,1669`.

A execução dos testes, a incidência atual em produção e a identidade Git do hash informado permanecem [nao verificado]. A cópia disponibilizada não oferece metadados Git. Nenhum arquivo foi criado, editado ou apagado. [nao verificado]

## 1. As cinco asserções pela regra

Para a conversão noturna, uma hora legal corresponde a 52,5 minutos de relógio, salvo afastamento pela CCT cadastrada. A distribuição da pausa por duração segue a resposta do Ronald na pergunta 2, com prioridade para a base e o trecho diurno. `app/docs/LEIS.md:85-86`; anexo `x_2_respostas_ronald.txt:3`.

### 37 — API, fonte dos totais

`app/api/tests/test_espelho_app_fonte_e_geometria.py:120`

**Cadastro e batidas**

- Ciclo 12x36, entrada prevista 19h, saída prevista 07h, `minutos_jornada=660`. `app/api/tests/test_espelho_app_fonte_e_geometria.py:56-65`.
- Modo derivado `duracao`, duração 60, flag `False`, sem marcos internos de pausa. `app/escala/models.py:51-56,105-109,241-251,928-932`.
- Entrada em 01/09 às 19h00 e saída em 02/09 às 07h01. A fotografia do fechamento declara 11 horas. `app/api/tests/test_espelho_app_fonte_e_geometria.py:96-99`.

**Conta**

| Parcela | Minutos |
|---|---:|
| 19h–00h | 300 |
| 00h–07h01 | 421 |
| Presença bruta | 721 |
| Pausa cadastrada | −60 |
| Trabalhado líquido | **661** |
| Intrajornada indenizada | **0** |

A L-032 determina a dedução do cadastro. O minuto posterior ao marco integra o trabalhado pela emenda da L-097. O corte do turno curto permite o desconto nessa jornada. `app/docs/LEIS.md:82,117`, `app/docs/CORTES.md:719`.

661 ÷ 60 = 11,016666… horas. Na precisão de uma casa decimal do leitor, o resultado é **11,0 horas**. `app/api/views.py:1411`.

**Veredito:** a fixture perdeu a capacidade de distinguir a fotografia da apuração online. A asserção de diferença ficou errada porque os dois valores passaram a coincidir. A lei exige a leitura online da célula. `app/api/tests/test_espelho_app_fonte_e_geometria.py:103-124`, `app/docs/CORTES.md:361,699`.

**Correção do caso:** declarar `intervalo_duracao_min=60` e `intervalo_indenizavel=False` explicitamente. Gravar fotografia de 12,0 horas e exigir:

- Rótulo `folha`.
- Autoridade online igual a 11,0 na precisão do leitor.
- Autoridade diferente da fotografia de 12,0.
- Payload igual à autoridade.

Isso conserva o teste contra a leitura da fotografia e a igualdade exata na precisão publicada. `app/api/tests/test_espelho_app_fonte_e_geometria.py:100-124`, `app/api/views.py:1411`.

### 38 — G03, troca de plantão

`app/ponto/tests/test_o10b_editar_dia_troca.py:187`

**Cadastro e batidas**

- Mesmo tipo 12x36 para substituto e controle, 19h–07h, pausa fixa 23h–00h, duração escalar padrão 60, flag `False`, jornada cadastrada de 660 minutos. `app/ponto/tests/test_o10b_editar_dia_troca.py:79-89`, `app/escala/models.py:105-109`.
- Ambos batem entrada em 03/11 às 19h00 e saída em 04/11 às 07h00. `app/ponto/tests/test_o10b_editar_dia_troca.py:172-173`.
- O substituto assume o plantão por ato de troca. O controle permanece em folga trabalhada. `app/ponto/tests/test_o10b_editar_dia_troca.py:175-185`.

Considerando a régua noturna estrita de 22h–05h com hora reduzida:

| Trecho | Dia assumido | Folga trabalhada |
|---|---:|---:|
| 19h–22h | 180 | 180 |
| 22h–23h | 60 | 60 |
| 23h–00h | 0 | 60 |
| 00h–05h | 300 | 300 |
| 05h–07h | 120 | 120 |
| Trabalhado, minutos | **660** | **720** |
| Noturno de relógio, minutos | **360** | **420** |
| Noturno legal, horas | **6,857142857…** | **8,0** |

A diferença vem da pausa declarada no dia assumido e da ausência de marco de pausa na célula de folga. `app/docs/LEIS.md:71,82,85`, `app/escala/models.py:1282-1305,1349-1355`.

**Há também uma omissão na fixture:** a empresa nasce com regime trabalhista vazio. Para certificar literalmente os dois valores acima, o caso deve declarar CLT, conforme exige a L-035 para afastar a prorrogação no 12x36. `app/ponto/tests/test_o10b_editar_dia_troca.py:75-76`, `app/colaboradores/models.py:150-157`, `app/docs/LEIS.md:85`.

**Veredito:** a igualdade antiga está errada. O fundamento e o destino preciso do caso estão na seção 3 deste relatório.

### 39 — Régua por fatia

`app/ponto/tests/test_regua_por_fatia_na_janela.py:198`

**Cadastro**

A empresa declara CLT. A primeira escala é 6x1 e a segunda 12x36, ambas com geometria 22h–07h, `tipo_base='12x36'`, modo duração derivado, duração 60, ausência de marcos internos e flag `False`. `app/ponto/tests/test_regua_por_fatia_na_janela.py:115-132`, `app/escala/models.py:105-109,241-251`.

**Batidas**

- Fatia A: E23/09 22h00, S24/09 07h00.
- Fatia B: E10/10 22h00, S11/10 07h00.

`app/ponto/tests/test_regua_por_fatia_na_janela.py:140-152`.

**Conta pela regra**

| Parcela, minutos | A — 6x1 | B — 12x36 CLT |
|---|---:|---:|
| 22h–05h | 420 | 420 |
| 05h–07h | 120 | 120 |
| Presença | 540 | 540 |
| Noturno antes da pausa | 540 | 420 |
| Diurno antes da pausa | 0 | 120 |
| Pausa retirada do diurno | 0 | 60 |
| Pausa retirada do noturno | 60 | 0 |
| Trabalhado líquido | **480** | **480** |
| Noturno líquido de relógio | **480** | **420** |
| Intrajornada indenizada | **0** | **0** |
| Noturno legal, horas | **9,142857…** | **8,0** |

Fundamento: L-032, L-035, CLT art. 73, §§ 1º e 5º, art. 59-A, parágrafo único, e a resposta 2 do Ronald. `app/docs/LEIS.md:79-82,85`; `x_2_respostas_ronald.txt:3`.

A soma devida é **17,142857… horas noturnas**, publicada como **17,14**. Os antigos 18,29 correspondem à ausência de dedução da pausa na fatia A. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99`.

**Veredito:** asserção errada.

**Correção do caso:** explicitar duração 60 e flag `False` nos dois tipos. Alterar `NOT_FATIA_A` para `round(480 / 52.5, 2)`, conservar `NOT_FATIA_B=8` e atualizar os casos dependentes para 17,14. Manter a rejeição de 16,00, que continua sendo o resultado da aplicação da régua 12x36 às duas fatias. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99,124-132,160-201`.

### 40 — PDF

`app/ponto/tests/test_regua_por_fatia_na_janela.py:214`

Utiliza exatamente o cadastro, os dois turnos e a conta da asserção 39. O total devido é **17,14 horas noturnas**, resultante de 9,142857… + 8. `app/ponto/tests/test_regua_por_fatia_na_janela.py:115-152,204-216`.

**Veredito:** asserção errada.

**Correção do caso:** compartilhar o valor corrigido `NOT_PELA_REGRA`. Preservar a cobrança de que o PDF apresenta a mesma apuração da tela e a precisão de duas casas decimais. A pergunta continua sendo a da L-095, um dinheiro para todos os leitores. `app/docs/LEIS.md:115`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:204-216`.

### 42 — O317, alteração da CCT após a lavra coberta

`app/chamados/tests/test_o317_b1_lavra_unica.py:671`

**Cadastro e batidas**

- CCT da fixture com prorrogação inicialmente ligada, escala 6x1 de base 12x36, 22h–07h, modo duração, 60 minutos por default, flag `False`, sem marcos internos. `app/chamados/tests/test_o317_b1_lavra_unica.py:615-633`, `app/escala/models.py:105-109,241-251`.
- E02/07 às 22h00, S03/07 às 07h00. `app/chamados/tests/test_o317_b1_lavra_unica.py:634-638`.
- O passivo adicional é diurno. `app/chamados/tests/test_o317_passivo_pela_porta.py:58-63,93-97,130-139`.

| Parcela, minutos | Prorrogação ligada | Prorrogação desligada |
|---|---:|---:|
| Presença | 540 | 540 |
| Noturno bruto | 540 | 420 |
| Diurno bruto | 0 | 120 |
| Desconto no diurno | 0 | 60 |
| Desconto no noturno | 60 | 0 |
| Trabalhado líquido | 480 | 480 |
| Noturno líquido de relógio | 480 | 420 |
| Noturno legal, horas | **9,142857…** | **8,0** |

`app/docs/LEIS.md:82,85`, `x_2_respostas_ronald.txt:3`, `app/chamados/tests/test_o317_b1_lavra_unica.py:674-685`.

**Veredito:** asserção errada.

**Correção do caso:** cadastrar explicitamente duração 60 e flag `False` no tipo noturno. Trocar 10,29 por **9,14** na primeira lavra. Conservar as verificações de baixa do pedido coberto, ausência de nova apuração ao consumi-lo e o valor 8,00 quando ocorre o novo fato que exige apuração pela régua alterada. `app/chamados/tests/test_o317_b1_lavra_unica.py:627-630,656-712`.

## 2. Os 60 minutos por default são cadastro?

**SIM, para a aplicação da regra financeira vigente.** Há decisão anterior específica sobre o comportamento do campo vazio. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`.

### Origem e significado do valor

| Evidência | Resultado da leitura |
|---|---|
| Modelo | O comentário define duração deduzida das batidas. O campo possui `default=60` e a flag possui `default=False`. `app/escala/models.py:93-109`. |
| Derivação do modo | Sem par de marcos fixos escalares ou no horário por dia, o modo torna-se `duracao`. `app/escala/models.py:241-251,928-932`. |
| Migration | A `0018` introduz duração 60, flag False e modo inicialmente fixo. O preenchimento automático alcança registros preexistentes. `app/escala/migrations/0018_escala_universal_intervalo.py:12-27`. |
| Tela | A duração é campo opcional. A ajuda declara que vazio na criação grava 60, vazio na edição conserva a duração anterior e zero declara zero minutos, sujeito à validação. `app/templates/escala/wizard_tipo_escala.html:95-99`. |
| Escritor | Atribui duração recebida quando o valor contém dígitos. A omissão conserva o valor anterior ou o default na criação. `app/escala/services/cadastro_tipo.py:240-248`. |
| Validação | O cadastro verifica o piso legal aplicável à jornada. O teste O235 exige que vazio crie 60, edição vazia conserve 90 e zero seja recusado na jornada de nove horas. `app/escala/models.py:594-623`, `app/escala/tests/test_o235_ajuda_do_intervalo.py:29-55`. |

### A decisão escrita que responde à dúvida

O aval **BO-WIZARD-DIZ-O-QUE-GRAVA**, de 10/10, reconheceu precisamente o problema do campo vazio. A tela antiga prometia ausência de desconto, embora o vazio gravasse 60. Ronald determinou acertar a informação da tela. A O235 consta concluída em 13/12. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`.

Consequentemente, o valor armazenado representa a duração declarada pelo cadastro para o cálculo. A intenção individual de quem criou um cadastro sob o rótulo antigo permanece [nao verificado]. `app/docs/LEIS.md:82,124`.

### O que a main já descontava

É necessário distinguir as rubricas.

- Na criação de escalas comerciais ou partidas, a derivação de `minutos_jornada` já retirava a duração quando o bruto ultrapassava seis horas e faltavam marcos de pausa. `app/escala/services/cadastro_tipo.py:271-301`.
- O previsto diário pela geometria desconta as pausas com marcos. A duração escalar, isoladamente, fica fora desse desconto. `app/escala/utils.py:2358-2395,2466-2481`.
- Desde E3-METADE, o motor já utilizava a duração cadastrada para o mínimo de indenização, substituindo o antigo 60 cravado. `app/docs/PROMPTS.md:38`, `app/ponto/motor_calculo_v2.py:922-956,2094-2118`.
- No universo R2 do dado fornecido, a main conservava no trabalhado os 60 minutos agora deduzidos. A sonda informa reduções de 58.260, 61.560 e 51.360 minutos em 971, 1.026 e 856 dias, respectivamente. Anexo x_4, seção 2, que referencia `x_1_custo.txt:170,175-176,340,345-346,510,515-516`.

A comparação independente com os bytes da main está [nao verificado]. Pelo dado fornecido, a mudança de trabalhado é precisamente a aplicação da nova política aos casos R2.

### Invariante (b) do motor

O 60 vindo de `intervalo_duracao_min` **satisfaz a invariante quanto à decisão da pausa**. O corte designa o leitor cadastral `intervalo_cadastrado`, e o juiz recebe o valor existente e determina o desconto. `app/docs/PROMPTS.md:3700`, `app/docs/CORTES.md:767`, `app/ponto/juiz_batida.py:136-157,262-272,797-830`.

O aval E3-METADE distingue expressamente a duração cadastrada da ativação financeira da flag histórica. A flag aguarda cadastro com trilha. A substituição do 60 cravado pela duração cadastral foi autorizada. `app/docs/PROMPTS.md:38`, `app/docs/LEIS.md:79`.

Existe uma ressalva registrada sobre converter o default em sentença de **indenização**, especialmente nas jornadas de quatro a seis horas. Separar 60 digitado de 60 automático foi identificado como predicado novo nessa discussão. `app/ponto/calculador/periodo.py:315-327`.

### Leis candidatas e alcance

| Lei | Resposta à dúvida |
|---|---|
| L-006 | Requer cadastro pela UI e leitor. A duração dispõe de ambos. `app/docs/LEIS.md:64`. |
| L-020 | Estabelece a soberania dos marcos do dia, indispensável diante de pausa fixa ou célula de folga. `app/docs/LEIS.md:71`. |
| L-031 | Decide indenização por intervalo não batido e registra a reserva da flag histórica. `app/docs/LEIS.md:79`. |
| L-031 complemento | Define devido cadastral de 30 ou 60 e indenização exata do suprimido batido. `app/docs/LEIS.md:80`. |
| L-031 SDF | Exceção de indenização mediante identificação cadastral própria do SDF. `app/docs/LEIS.md:81`. |
| L-032 / CLT art. 74 §2 | **Responde diretamente:** o intervalo cadastrado sai da jornada. `app/docs/LEIS.md:82`. |
| L-033 | Autoriza pagar dia com entrada e saída e furo de pausa. Seu objeto é a retenção da folha. `app/docs/LEIS.md:83`. |
| CLT art. 71 | Determina o piso de zero, 15 ou 60 minutos conforme a jornada. O piso sozinho é insuficiente para demonstrar pré-assinalação ou gozo. `app/escala/models.py:6-20`. |
| CCT PR000251/2026, cl. 35, 36 e 37 | Autoriza ajuste de 30 minutos, pré-anotação e disciplina tolerâncias de desconto e HE. A procedência individual dos 60 minutos continua indeterminada. `app/docs/LEIS.md:649-651`. |
| CCT PR000573/2026 e PR000687/2026, cl. 35 | Condicionam a pré-assinalação a ACT. A existência desses acordos nos registros de produção está [nao verificado]. `app/docs/LEIS.md:697,759`. |
| CORTE INTERVALO-TURNO-CURTO | Determina que duração cadastrada incida acima de quatro horas, preservando o dia interrompido até quatro horas. `app/docs/CORTES.md:719`. |
| O235 | **Responde diretamente à omissão:** vazio na criação grava 60 e a tela deve informar esse comportamento. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`. |
| Resposta 2 do Ronald | Determina a distribuição do desconto cadastrado, primeiro da base e do diurno. Anexo `x_2_respostas_ronald.txt:3`. |
| L-099 | Determina coerência com o cadastro existente e encaminhamento de dado incorreto ao administrador. `app/docs/LEIS.md:124`. |
| L-110 | Determina a construção do esperado pela regra aplicada ao cadastro e às batidas. `app/docs/LEIS.md:138`. |

A conferência dos instrumentos originais da CLT e das CCTs ficou limitada às disposições reproduzidas e citadas no repositório. A aplicabilidade convencional individual está [nao verificado].

## 3. G03 — por que 6,857 e 8 horas?

**DECIDIDO PELA L-020 E PELA R4.**

O tipo de escala é comum aos dois colaboradores. O cadastro efetivo dos dias difere.

- A troca escreve o dia assumido como trabalho e congela sua geometria, incluindo a pausa 23h–00h. `app/ponto/portas/celula.py:736,752-758,903-907`.
- A célula de folga possui `marcos=None`. A geração distingue expressamente trabalho de folga. `app/ponto/management/commands/gerar_celulas.py:73-93,104-112`.
- O leitor da pausa respeita a célula existente sem marcos e devolve ausência de pausa declarada. `app/escala/models.py:1282-1305,1349-1355`.

### Sítio exato da diferença

1. O motor alimenta o contexto com a condição de folga. `app/ponto/motor_calculo_v2.py:2841-2846`.
2. O juiz devolve `FOLGA_SEM_MARCO`. `app/ponto/juiz_batida.py:892-893`.
3. A decisão reservada recebe a valoração conservada. `app/ponto/juiz_batida.py:1128-1129`.
4. A valoração desconta os segmentos de pausa reconhecidos. Na ausência deles, o desconto é zero. `app/ponto/juiz_batida.py:755-780`.
5. O escritor noturno consome o abatimento decidido. `app/ponto/motor_calculo_v2.py:1110-1147`.

### A decisão anterior

A R4 corrigiu justamente a herança indevida da pausa do template em dia cuja célula existente carecia de marcos. O caso registrado passou de 661 para 721 minutos. `app/docs/PROMPTS.md:197`, `app/docs/BACKLOG.md:1270`.

Além disso:

- O contrato da troca estabelece dia assumido normal, com adicional noturno e intrajornada, sem HE100 pela troca. `app/docs/CORTES.md:374`.
- A lei da folga trabalhada assegura adicional noturno sobre as horas trabalhadas e indenização do intervalo suprimido. `app/docs/PROMPTS.md:299`, `app/docs/CORTES.md:715`.
- A reserva `FOLGA_SEM_MARCO` já possui caso específico de conservação na fatia 2. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:178-186,217-227`.

**Conclusão:** a folga trabalhada deve conservar os 60 minutos de trabalho correspondentes a 23h–00h diante daquela célula e daquelas batidas. A indenização da pausa suprimida é rubrica própria. A igualdade do adicional noturno exigida pelo G03 carece de fundamento nas leis acima. `app/docs/LEIS.md:71,82`, `app/docs/PROMPTS.md:299`.

A reserva está decidida anteriormente. A diferença de adicional noturno respeita o contrato da pausa aplicado ao dia. `app/docs/BACKLOG.md:1270`.

### Como conservar a pergunta do G03

Manter todas as verificações da troca, do status e das HE, e substituir a igualdade da linha 187 por cobranças exatas dos dois valores. `app/ponto/tests/test_o10b_editar_dia_troca.py:175-187`.

Com CLT explicitamente cadastrada:

- Assumido: `360 * (60 / 52.5) / 60`.
- Controle em folga: `420 * (60 / 52.5) / 60`.

Essas expressões preservam a precisão integral do `DiaPago`, que guarda horas em campo float e recebe minutos legais divididos por 60. `app/ponto/models.py:332`, `app/ponto/services/dia_pago.py:203,239`.

A comparação de adicional noturno com um dia normal sem troca pode ser conservada mediante um controle adicional que possua os mesmos marcos efetivos do dia assumido. `app/docs/CORTES.md:374`, `app/docs/LEIS.md:71,82`.

## 4. Destino consolidado

| Nº | Destino | Alteração |
|---|---|---|
| 37 | Corrigir caso | Duração explícita 60, fotografia 12,0, leitor 11,0. `app/api/tests/test_espelho_app_fonte_e_geometria.py:96-124`. |
| 38 | Corrigir caso | Régua CLT explícita, cobrança da pausa efetiva do dia, AN 6,857142857… e 8,0. `app/ponto/tests/test_o10b_editar_dia_troca.py:75-89,187`. |
| 39 | Corrigir caso | Duração explícita 60 nas duas fatias, AN total 17,14, preservando a rejeição de 16,00. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99,198`. |
| 40 | Corrigir caso | PDF exige os mesmos 17,14. `app/ponto/tests/test_regua_por_fatia_na_janela.py:214`. |
| 42 | Corrigir caso | Duração explícita 60, primeira lavra 9,14, nova apuração 8,00, conservação do selo de lavra única. `app/chamados/tests/test_o317_b1_lavra_unica.py:627-630,671,706-712`. |

Os cinco destinos conservam as perguntas originais e suas demais asserções. Nenhum exige ampliar a tolerância. Execução dos casos corrigidos [nao verificado].

## 5. Consulta de contagem, somente leitura

### A. Estoque cadastral

Contar tipos distintos com `intervalo_duracao_min=60`, modo `duracao`, vinculados a `EscalaColaborador.ativa=True`. Contar colaboradores distintos desses vínculos e publicar também o recorte de situação ativa. `app/escala/models.py:93-109,1007-1013`, `app/colaboradores/models.py:295-300,321-325`.

Essa população constitui o teto cadastral da exposição. A origem automática comprovada exige evidência adicional. `app/docs/BACKLOG.md:1669`.

### B. Dias das competências 10, 11 e 12

Para cada empresa e competência de 2026:

1. Usar a janela de fechamento da empresa. `app/ponto/janelas.py:65-70`.
2. Resolver o vínculo vigente no dia da jornada, incluindo os vínculos encerrados que

[truncado em 20000 de 23515 caracteres]

## 19/12 04:25 · sessao 788d1c2de1d3 · - · - · origem=Ronald (tmux)

### Questão 2 — os 60 minutos são cadastro

**DECIDIDO PELA LEI.** O valor armazenado de 60 minutos no modo duração integra o cadastro financeiro. O juiz aplica a L-032 à duração cadastral em jornadas acima de quatro horas. A existência desse valor não comprova que o administrador o digitou pessoalmente. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:719`, `app/docs/BACKLOG.md:1669`.

- O modelo define duração mínima de intervalo deduzido, com `default=60`, e flag `False`. A ausência de marcos escalares ou por dia determina o modo duração. `app/escala/models.py:93-109,241-250,914-935`.
- A migration introduziu duração 60, flag False e modo fixo como defaults dos campos adicionados. `app/escala/migrations/0018_escala_universal_intervalo.py:12-27`.
- A tela atual declara expressamente que vazio na criação grava 60, vazio na edição conserva o valor e zero declara ausência de pausa sujeita à validação. `app/templates/escala/wizard_tipo_escala.html:95-99`.
- O POST encaminha o campo e o serviço só atribui um novo valor quando recebe dígitos. O comentário antigo promete `None`, mas a implementação mantém o default. `app/escala/views_wizard.py:30-34`, `app/escala/services/cadastro_tipo.py:177-180,240-248`.
- A validação exige piso legal segundo a jornada. O teste existente exige que vazio na criação grave 60, que vazio na edição conserve 90, que zero em quatro horas seja aceito e zero em nove horas seja recusado. `app/escala/models.py:594-623`, `app/escala/tests/test_o235_ajuda_do_intervalo.py:29-55`.

**Existe decisão anterior diretamente aplicável.** O235, `BO-WIZARD-DIZ-O-QUE-GRAVA`, reconheceu em outubro que a tela prometia ausência de desconto quando o vazio gravava 60. Ronald determinou corrigir a explicação da tela. A obra consta como concluída em 13/12. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`.

O que já havia na main tem três consequências distintas:

- O cadastro de comercial/partido derivava `minutos_jornada` deduzindo a duração quando bruto >360. `app/escala/services/cadastro_tipo.py:271-301`.
- O previsto diário desconta somente pausas com marcos, sem consultar `intervalo_duracao_min`. O auxiliar que informa quanto o previsto já descontou retorna zero na ausência de marcos. `app/escala/utils.py:2358-2388,2391-2395,2466-2481`.
- O motor desde E3-METADE já lia a duração como mínimo de indenização. A política de desconto de duração sem batida ficou pendente. `app/docs/PROMPTS.md:38`, `app/ponto/motor_calculo_v2.py:922-956`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:1-23,63-66`.

A sonda fornecida demonstra que a alteração do trabalhado em 2.853 dias R2 é exatamente −60 minutos por dia. Ronald autorizou na resposta 2 dedução primeiro da base e do diurno. `x_4_leitura_das_lacunas.md`, seção 2, e `x_2_respostas_ronald.txt`, pergunta 2, transcritos no enunciado.

**A invariante (b) permanece satisfeita quanto ao campo.** O valor armazenado chega pelo leitor único designado e a decisão financeira é feita no juiz. O antigo número de 60 cravado no motor foi expressamente substituído pelo cadastro. `app/docs/PROMPTS.md:38,3700`, `app/docs/CORTES.md:767`, `app/ponto/juiz_batida.py:136-157,185-188,262-272`.

Leis candidatas:

| Lei | Resposta |
|---|---|
| L-032, CLT art. 74 §2 | Determina a dedução do cadastrado. `app/docs/LEIS.md:82`. |
| L-031 | Governa indenização. A ativação da flag histórica foi adiada até existir declaração com trilha. A reserva expressa incide na flag. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:38`. |
| L-031 complemento, CLT art. 71 §4 | Define montante devido e déficit batido, independentemente da flag. `app/docs/LEIS.md:80`. |
| Art. 71 | Piso zero até 240 minutos, 15 até 360 e 60 acima. O piso sozinho não prova pré-assinalação ou gozo. `app/escala/models.py:6-20`. |
| CCT PR000251, cl. 35/36/37 | Autoriza ajuste de 30 minutos, pré-anotação e tolerância de marcações de desconto/HE. Não resolve a procedência de um valor omitido. `app/docs/LEIS.md:649-651`. |
| CCT PR000573 cl. 35 e PR000687 cl. 35 | Exigem ACT para substituir marcação pela pré-assinalação. Existência do ACT aplicável [nao verificado]. `app/docs/LEIS.md:697,759`. |
| Corte do turno curto | Autoriza a duração cadastrada acima de 240 minutos, preservando os dias interrompidos até quatro horas. `app/docs/CORTES.md:719`. |
| L-099 | O sistema deve ser coerente com o cadastro que tem. Erro do dado vai ao administrador. `app/docs/LEIS.md:124`. |

A distinção entre 60 digitado e automático foi reconhecida como predicado novo para indenização, com o risco de converter o default em sentença. `app/ponto/calculador/periodo.py:315-327`. A intenção individual dos administradores sob a tela antiga permanece [nao verificado]. A lei interna autoriza calcular pelo valor cadastral existente.

### Questão 5 — consulta de exposição e procedência

1. Contar IDs distintos de tipos com `intervalo_duracao_min=60`, `intervalo_modo='duracao'`, vinculados a `EscalaColaborador.ativa=True`. Contar colaboradores distintos desses vínculos, publicando também o recorte `situacao='ativo'`. `app/escala/models.py:93-109,1007-1013`, `app/colaboradores/models.py:295-300,321-325`.
2. Para as competências 10/11/12, usar a janela de fechamento de cada empresa e o vínculo válido no dia da jornada, incluindo vínculos encerrados cuja vigência atravessa a competência. `app/folha/export.py:47-51`, `app/escala/alimentacao.py:240-298`.
3. Em leitura, apurar por fatia com a classe efetiva do motor. Contar separadamente exposição cadastral e dias efetivos com pausa duração B1 determinada, sem pares internos reconhecidos e desconto positivo de 60. Dias de até quatro horas e respostas reservadas integram contadores próprios. Agrupar por empresa, competência, tipo distinto, colaborador distinto e dia-colaborador distinto. `app/core/regua_cct.py:428-479`, `app/ponto/services/fechamento.py:167-223`, `app/ponto/juiz_batida.py:255-272,783-830`.
4. Consultar `LogAuditoria` por modelo/objeto e campos antes/depois, eventual registro de criação ou ato explícito relativo ao valor. `app/core/models.py:285-316`. O wizard salva e retorna sem registro específico de procedência do campo. `app/escala/views_wizard.py:101-126`. O histórico do vínculo registra escala, posto, âncora e folgas, sem campo de procedência da duração. `app/colaboradores/models.py:548-585`. O DNA congela modo livre e marcos, sem duração ou origem da atribuição dos minutos. `app/ponto/management/commands/gerar_celulas.py:104-132`.
5. Publicar somente “explicitamente comprovado”, “automático comprovado” e “origem indeterminada”, utilizando eventual documentação positiva. A ausência de auditoria não prova omissão. A cópia de tipo também omite a atribuição explícita da duração. `app/escala/services/cadastro_tipo.py:391-412`.

O registro histórico O235 já constatou que o valor não é nullable e que o tipo não tinha campo de criação nem trilha apta a separar vazio de 60 digitado. `app/docs/PROMPTS.md:1123`, `app/docs/BACKLOG.md:1669`. Contagem efetiva de dezembro e procedência individual [nao verificado]. Nenhum arquivo alterado.

## 19/12 04:24 · sessao ece238a74ccd · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code validar Ruff, REDs, mutantes e suite | onde: app/colaboradores/tests/test_drawer_caracterizacao.py:234

## Entrega

- `x_1` aplicado integralmente por `git apply`. [nao verificado]
- Correção exclusiva do B023 em [test_drawer_caracterizacao.py:234](colaboradores/tests/test_drawer_caracterizacao.py:234), com captura explícita da lista de cada iteração.

```diff
-            def carregar(pares):
+            def carregar(pares, perguntas=perguntas):
```

- [drawer.py](colaboradores/services/drawer.py) idêntico byte a byte ao x_1, confirmado pelo hash `82d37b010076c19264c888300b985ebbc9ddf903`.
- A reversão isolada da assinatura de `carregar` reproduz exatamente o hash do teste em x_1. Todas as asserções foram preservadas. [nao verificado]

## Decisões preservadas

| Decisão | Implementação |
|---|---|
| D1 | Rótulo e posto respondem pela escala atual. `drawer.py:28-38` |
| D2 | Consulta em lote dos vínculos da janela inteira. `drawer.py:119-136` |
| D3 | Aviso condicionado aos tipos dos vínculos válidos. `drawer.py:124-128` |
| D4 | Janela, piso visual e instante único preservados. `drawer.py:24-25,106-118,135-136` |
| D5 | Seis novos testes pela porta HTTP existente e controles de caracterização. `test_drawer_caracterizacao.py:68-103,125-250` | [nao verificado]
| D6 | Autoridade existente reutilizada. `drawer.py:121-124`, `app/escala/alimentacao.py:346-370` |

A janela invertida conserva a condição original e o tratamento de mês civil, exercitado por piso simulado. `drawer.py:115-118`, `app/colaboradores/services/calendario.py:331-342`, `test_drawer_caracterizacao.py:97-103`.

## RED-CERTO

Respostas da base inferidas pela leitura de `drawer.py:28-30,103-127` no hash `1cce2d11c5e377bf164361cfffc323869b6d8038`. Execução dos REDs [nao verificado].

| Caso | Resposta da base | Asserção da entrega em `test_drawer_caracterizacao.py` |
|---|---|---|
| A — Encerrado com batidas | `cal=None` | Calendário presente e D na lista. `:134-135` |
| B — Encerrado sem batidas | `cal=None` | Calendário presente e D na lista. `:152-153` |
| C — Inativo sem fim nem geradora | `cal=None` | Controle preservado. `:139-145` |
| D — Ativo | Calendário presente | Caracterização preservada. `:73-95` |
| E — Troca de escala | `cal=None`, aviso verdadeiro | Calendário presente, aviso falso. `:183-186` |
| F — Consulta em lote | Nenhuma chamada à autoridade | Uma chamada por janela completa e igualdade de consultas. `:248-250` |
| Personalizado histórico sem blocos | Aviso falso | Aviso verdadeiro, `cal=None`. `:200-201` |
| Ativo fora da janela | Calendário presente | `cal=None`, aviso falso. `:213-214` |

O caso E exercita a precedência da geradora válida, o desempate pelo ativo na ausência de geradora e a perda de autoridade quando a geradora deixa de cobrir D. `test_drawer_caracterizacao.py:155-192`, `app/escala/alimentacao.py:281-298`.

## Mutantes

Os quatro diffs passaram em `git apply --check` sobre a entrega. A morte efetiva dos mutantes permanece [nao verificado].

**M1 — Retornar à condição do vínculo ativo.**

Devem falhar os casos A, B, E, F, personalizado histórico e ativo fora da janela. `test_drawer_caracterizacao.py:134,152,183,250,201,213`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,8 +119,5 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []

     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

**M2 — Substituir a autoridade por filtro próprio.**

Deve falhar o controle inicial do caso E, pois o candidato histórico com blocos abre indevidamente o calendário. `test_drawer_caracterizacao.py:169-173`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,8 +119,11 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        from django.db.models import Q
+        candidatos = EscalaColaborador.objects.filter(
+            colaborador=colab, data_inicio__lte=_fim,
+        ).filter(Q(ativa=True) | Q(data_fim__isnull=False)).filter(
+            Q(data_fim__isnull=True) | Q(data_fim__gte=_ini),
+        ).select_related('tipo_escala')
+        tipos = [v.tipo_escala for v in candidatos]

     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

**M3 — Ignorar o tipo do vínculo escolhido para o dia.**

Devem falhar o controle inicial do caso E e o personalizado histórico sem blocos. `test_drawer_caracterizacao.py:172,200`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -124,5 +124,5 @@
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]

-    _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
+    _posicionavel = bool(tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
     cal = None
```

**M4 — Consultar individualmente cada dia.**

Deve falhar o caso F pela contagem crescente de consultas e pela violação do contrato de chamada única. `test_drawer_caracterizacao.py:248-250`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,7 +119,7 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
+        vinculos = {}
+        for i in range((_fim - _ini).days + 1):
+            vinculos.update(vinculos_dos_dias([(colab.pk, _ini + timedelta(days=i))]))
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]

```

## Comandos para a sessão verificadora

Ruff e volta intermediária, conforme `bin/volta_intermediaria.sh:3,62-71`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/volta_intermediaria.sh" \
  "$COPIA_ENTREGA" \
  1cce2d11c5e377bf164361cfffc323869b6d8038 \
  "$SAIDA"
```

RED sobre a base com os testes entregues, conforme `bin/suite.sh:25-34`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_RED/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_RED" --parallel 1 \
  --only "colaboradores.tests.test_drawer_caracterizacao"
```

Recorte da entrega.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_ENTREGA" \
  --only "colaboradores.tests.test_drawer_caracterizacao ponto.tests.test_e3_badge_chamado ponto.tests.test_o137_esmeril_ausencia_le_o_cadastro chamados.tests.test_e3_r3_c16_sem_banco escala.tests.test_semselo5_ativo_nao_responde_por_dia"
```

Para cada mutante aplicado individualmente. [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_MUTANTE/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_MUTANTE" --parallel 1 \
  --only "colaboradores.tests.test_drawer_caracterizacao"
```

Suite inteira, conforme `bin/suite.sh:30`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_ENTREGA" \
  --motivo "pre-opus VINCULO-DE-HOJE-FORA-DO-CENSO"
```

## LEI-AKITA

LEI-AKITA: origem=app/colaboradores/services/drawer.py::contexto_drawer, testemunha=app/escala/alimentacao.py::vinculos_dos_dias, RED=casos a, b, e de D5, quem-mais-le=colaboradores/views.py e o parcial do drawer, juizes novos=0, padrao=juiz unico

Referências:

- Origem — `app/colaboradores/services/drawer.py:121-136`.
- Testemunha — `app/escala/alimentacao.py:346-370`.
- Porta HTTP — `app/colaboradores/views.py:3105-3110`.
- Renderização — `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7,32-39`.

## Verificação e limites

- AST dos dois arquivos válido e `git diff --check` aprovado.
- Uma chamada a `timezone.now()` e uma a `vinculos_dos_dias`. `drawer.py:24,121`.
- Ruff indisponível no executável e no Python local. Resultado do lint [nao verificado]. A execução oficial utiliza Docker em `bin/volta_intermediaria.sh:61-63`.
- Motivo efetivo dos REDs, morte dos mutantes, contagem de consultas, suite inteira e efeito em produção [nao verificado]. [nao verificado]
- Demais sítios do BACKLOG [nao verificado].

A entrega contém exclusivamente os dois arquivos autorizados. Django não foi executado. A certificação cabe ao Code e ao opus verificador.

## 19/12 04:24 · sessao fd048654000c · - · - · origem=Ronald (tmux)

**G03 — corrigir a asserção da fixture, com fundamento na L-020 e na decisão R4.** `app/docs/LEIS.md:71`, `app/docs/PROMPTS.md:197`, `app/docs/BACKLOG.md:1270`.

- Cadastro comum de 12x36, 19h–07h, pausa fixa 23h–00h, jornada 660 minutos, flag `False` e duração padrão 60. `app/ponto/tests/test_o10b_editar_dia_troca.py:79-89`, `app/escala/models.py:105-109,915-930`.
- Ambos batem entrada às 19h de 03/11 e saída às 07h de 04/11. `app/ponto/tests/test_o10b_editar_dia_troca.py:172-173`.
- Assumido: 720 − 60 = 660 minutos trabalhados. Noturno de relógio: 420 − 60 = 360 minutos, equivalentes a 6,857142857 horas legais. `app/docs/LEIS.md:82,85`, `app/ponto/motor_calculo_v2.py:1097-1122`.
- Controle: 720 minutos trabalhados, com 420 noturnos de relógio, equivalentes a 8 horas legais. A célula de folga carece de pausa declarada. A R4 impede herdar os marcos do template nesse caso. `app/escala/models.py:1282-1305,1349-1355`, `app/docs/BACKLOG.md:1270`.

A troca escreve `trabalha=True` e congela os marcos do dia assumido. A folga do controle conserva `marcos=None`. `app/ponto/portas/celula.py:905-907,736,752-758`, `app/ponto/management/commands/gerar_celulas.py:73-93,104-112`.

O sítio exato da reserva é `app/ponto/juiz_batida.py:892-893`, que devolve `FOLGA_SEM_MARCO`. `:1128-1129` encaminha a valoração reservada, cujo desconto depende dos segmentos efetivamente reconhecidos (`:763-780`). Já existe controle explícito dessa reserva em `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:178-186,217-227`.

O contrato da troca exige dia normal com AN/intra e sem HE100. O contrato da folga trabalhada exige o adicional noturno sobre os minutos trabalhados e indenização pela pausa suprimida. As duas leis são compatíveis com a diferença entre os dias. `app/docs/CORTES.md:374,715`, `app/docs/PROMPTS.md:299`.

**Destino do teste:** conservar as verificações do status e das HE, substituindo a igualdade de `:187` pelos dois valores calculados acima, com verificação explícita da pausa declarada no DNA. Declarar também `regime_trabalhista='clt'` no caso, pois a empresa atualmente nasce com regime vazio, enquanto a L-035 condiciona a janela estrita à CLT declarada ou à CCT correspondente. `app/ponto/tests/test_o10b_editar_dia_troca.py:75-76,175-187`, `app/colaboradores/models.py:150-157`, `app/docs/LEIS.md:85`.

Execução e incidência em produção [nao verificado].

## 19/12 04:23 · sessao fea81b8a27be · - · - · origem=Ronald (tmux)

**39 e 40 — corrigir os casos.** As duas escalas são cadastradas em 22h–07h, sem horários de pausa, com duração padrão de 60 minutos e flag False. Os ciclos são 6x1 e 12x36, ambos com empresa CLT declarada. `app/ponto/tests/test_regua_por_fatia_na_janela.py:115-152`; `app/escala/models.py:105-109,241-251,928-932`.

- **6x1, 23/09:** E22h, S07h do dia seguinte. 420 minutos de janela noturna + 120 de prorrogação − 60 de pausa = 480 minutos trabalhados, integralmente noturnos. 480 ÷ 52,5 = **9,14 h**. L-032, L-035, CLT art. 73 §§1º e 5º, `app/docs/LEIS.md:82,85`; `x_2_respostas_ronald.txt:3`.
- **12x36, 10/10:** E22h, S07h do dia seguinte. 420 minutos noturnos e 120 diurnos. A pausa sai primeiro dos diurnos, restando 480 trabalhados e 420 noturnos. 420 ÷ 52,5 = **8 h**. L-035, CLT art. 59-A, parágrafo único, `app/docs/LEIS.md:85`; `x_2_respostas_ronald.txt:3`.

**Total devido pela regra: 17,14 h noturnas**, com indenização zero pela flag False e pausa pre-assinalada. `app/docs/LEIS.md:79,82`; `app/docs/CORTES.md:719`.

Declarar expressamente os 60 minutos e a flag False nas duas fixtures e mudar `NOT_FATIA_A` para `round(480 / 52.5, 2)`. A soma passa a 17,14. Conservar a rejeição de 16 h, que continuaria sendo o resultado de aplicar a régua 12x36 às duas fatias. O controle isolado, o espelho e o PDF devem cobrar os mesmos valores novos, sem mudar tolerâncias. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99,124-132,160-216`; `app/docs/LEIS.md:115,138`.

**42 — corrigir o caso.** A CCT fictícia está inicialmente cadastrada com prorrogação True, e a escala 6x1/base12x36 tem E22h de 02/07 e S07h de 03/07. Modo duração derivado, 60 minutos por default, sem marcos e flag False. `app/chamados/tests/test_o317_b1_lavra_unica.py:615-638`; `app/escala/models.py:105-109,241-251,928-932`.

- Antes da edição, `(540 − 60) ÷ 52,5 = 9,14 h`.
- Após a edição que desliga a prorrogação, os 60 minutos saem dos 120 diurnos, deixando `420 ÷ 52,5 = 8 h`.

`app/docs/LEIS.md:82,85`; `x_2_respostas_ronald.txt:3`; `app/chamados/tests/test_o317_b1_lavra_unica.py:674-685,706-712`.

O passivo adicional é diurno, com escala 08h–17h, saída 17h02 e entrada 08h03 validada. `app/chamados/tests/test_o317_passivo_pela_porta.py:43,58-63,93-97,130-139,157-168`.

Declarar os 60 minutos e a flag False no tipo noturno, corrigir 10,29 para 9,14 na asserção da lavra e manter 8 h após a nova apuração. Conservar todas as verificações da baixa, da lavra única e da ausência de reapuração no consumo do pedido coberto. `app/chamados/tests/test_o317_b1_lavra_unica.py:627-630,656-712`.

As conclusões financeiras pressupõem a validade cadastral dos 60 minutos. Execução dos testes [nao verificado]. Nenhuma escrita realizada. [nao verificado]

## 19/12 04:20 · sessao 0848a1b2c0b7 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 5 | proximo: resolver a compatibilidade dos valores históricos, certificar REDs e rodar DIFF na sombra | onde: app/ponto/juiz_batida.py:262

A redução f9 foi implementada na cópia. Os cinco bloqueios técnicos B1–B5 têm alterações de produção e casos de regressão preparados. A execução desses casos permanece [nao verificado].

Identifiquei cinco asserções históricas cuja compatibilidade com o contrato da pausa continua pendente. Elas estão discriminadas abaixo.

## 1. Entrega por decisão

| Decisão | Alteração |
|---|---|
| D1 | Excedente restaurado dentro de `Motor12x36.calcular_periodo`, acessível pelo Plantão. Helper `_escrever_excedente_12x36` removido. `app/ponto/motor_calculo_v2.py:3275` |
| D2 | Retiradas a HE recomposta por jornada, `por_dia` e `he_pontas_credito`. Conservada a recomposição da pausa e o transporte do crédito. `app/ponto/motor_calculo_v2.py:2950`, `app/ponto/motor_calculo_v2.py:3002` |
| D3 | A decisão da pausa declara `base_integral_noturna`. Motor e calculador consomem essa resposta pela função compartilhada de split. `app/ponto/juiz_batida.py:343`, `app/ponto/motor_calculo_v2.py:458`, `app/ponto/calculador/regras.py:949` |
| D4 | Pendência de crédito produz `nao_decide` quando há autoridade para o dia. A recusa de procedência histórica permanece disponível nos dias sem essa autoridade. `app/ponto/juiz_batida.py:1116`, `app/ponto/calculador/alimentacao.py:605` |
| D5 | `UMA_PONTA` e `ABAIXO_PISO` conservam a valoração histórica. O déficit exato da pausa batida permanece no ramo `BATIDA`. `app/ponto/juiz_batida.py:294` |
| D6 | Corrigidos os sítios de acesso aos testemunhos incompletos, leitura da validação, leitura de `acesa`, carimbo, corpo do Partido e registro da catraca. Cinco asserções financeiras permanecem com compatibilidade pendente. `app/ponto/juiz_batida.py:859`, `app/ponto/juiz_batida.py:470`, `app/ponto/juiz_batida.py:488`, `app/core/tests/test_medida_turno_do_par.py:134` |
| D7 | Cinco casos com valores literais da regra, passando pela apuração por fatia e pelo motor mensal. B2–B5 também exercitam o oráculo e a lavra. `app/ponto/tests/test_intervalo_reducao_f9.py:20`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:96` |
| D8 | Publicação da L-084 conservada, inclusive precedência da pontualidade. Tolerância da HE mantida e déficit batido exato preservado. `app/ponto/motor_calculo_v2.py:1861`, `app/ponto/motor_calculo_v2.py:2325`, `app/ponto/motor_calculo_v2.py:3285`, `app/ponto/juiz_batida.py:313` |

## 2. Saldo de produção contra a main

Comparação por leitura do patch x_4 fornecido e do código entregue.

| Arquivo | Diferença que permanece e fundamento |
|---|---|
| `app/ponto/juiz_batida.py:224` | Contrato financeiro dentro da autoridade existente `periodos_do_dia`. Conservação histórica, mínimo legado, pausa localizada e duração escalar. |
| `app/ponto/juiz_batida.py:323` | Consolidação dos descontos e declaração da integralidade noturna determinada pela pausa. |
| `app/ponto/juiz_batida.py:859` | Conferência da autoridade do vínculo, jornada, ata e cadastro. |
| `app/ponto/juiz_batida.py:980` | R1, composição da parte fechada, distribuição da pausa pelas parcelas e declaração das pendências. |
| `app/ponto/motor_calculo_v2.py:263` | Portador da decisão da pausa. |
| `app/ponto/motor_calculo_v2.py:586` | Identificação da testemunha da ata e do dia julgados. |
| `app/ponto/motor_calculo_v2.py:1097` | Abatimento noturno decidido pelo juiz, consumido pelo escritor existente. |
| `app/ponto/motor_calculo_v2.py:1147` | Split histórico com leitura adicional da consequência noturna determinada. |
| `app/ponto/motor_calculo_v2.py:1845` | Publicação da L-084 da f8. |
| `app/ponto/motor_calculo_v2.py:2094` | Leitura do mínimo legado e consumo financeiro da decisão da pausa. |
| `app/ponto/motor_calculo_v2.py:2746` | Alimentação das testemunhas por jornada. |
| `app/ponto/motor_calculo_v2.py:2950` | Crédito da parte fechada com aplicação da R1. Excedente por jornada removido. |
| `app/ponto/motor_calculo_v2.py:3205` | Consumo da pausa no 12x36, com o excedente novamente no corpo histórico. |
| `app/ponto/motor_calculo_v2.py:3629` | Consumo da pausa no Comercial. |
| `app/ponto/calculador/alimentacao.py:35` | Transporte dos segmentos e escalares do juiz. |
| `app/ponto/calculador/alimentacao.py:605` | Recusa das rubricas de composição pendente. |
| `app/ponto/calculador/alimentacao.py:620` | Leitura do envelope recomposto e, em R1, conservação das HE apuradas pelo motor. |
| `app/ponto/calculador/periodo.py:335` | Consumo dos escalares da pausa na releitura. |
| `app/ponto/calculador/periodo.py:627` | Conservação financeira das composições abertas determinadas e pendentes. |
| `app/ponto/calculador/regras.py:66` | Desconto noturno escalar declarado pelo juiz. |
| `app/ponto/calculador/regras.py:866` | Déficit determinado pelo juiz. |
| `app/ponto/management/commands/diff_calculador.py:57` | Projeção R1/R2, pendências, casos de uma ponta, rubricas recusadas e escalares noturnos para medição. |

Identidade integral contra a main na execução [nao verificado].

## 3. D6 — tratamento das 57 falhas

Os destinos abaixo descrevem a cura implementada por inspeção. O resultado da inteira f9 permanece [nao verificado].

| Nº | Teste | Causa e destino | [nao verificado]
|---:|---|---|
| 1 | `test_he_nao_acumula_no_banco` | Vínculo incompleto. Guarda de testemunha em `app/ponto/juiz_batida.py:859`. |
| 2 | `test_jornada_exata_44h_semana_saldo_zero` | Mesma guarda em `app/ponto/juiz_batida.py:859`. |
| 3 | `test_MORDE_6x1_semana_cortada_no_sabado_nao_joga_o_dia_inteiro_no_banco` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 4 | `test_MORDE_folga_trocada_para_quarta_conta_o_sabado` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 5 | `test_conservacao_plantao` | Helper exclusivo do 12x36 retirado. `app/ponto/motor_calculo_v2.py:3275`. |
| 6 | `test_folga_trabalhada_ciclo_impar` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 7 | `test_plantao_24h` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 8 | `test_plantao_24h_inclui_noturno` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 9 | `test_MORDE_folga_na_celula_dia_par_e_folga_trabalhada` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 10 | `test_MORDE_troca_de_fase_na_celula_dia_impar_e_trabalho` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 11 | `test_alimentacao_do_chamador_chega_ao_vinculo` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 12 | `test_dia_sem_previsao_no_vinculo_nao_vira_folga` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 13 | `test_sem_celula_segue_a_fase_declarada` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 14 | `test_MORDE_intervalo_do_dna_nao_fecha_o_turno` | Testemunha sem dados de vigência ou modo. `app/ponto/juiz_batida.py:875`. |
| 15 | `test_v3_B_I27f_o_plantao_de_24h_MORDE_a_comparacao_que_nao_e_juiz` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 16 | `test_plantao_2x_semana_reflexo_conservador` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 17 | `test_plantao_24h_sem_intra_gera_16h_he` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 18 | `test_plantao_24h_distribui_he50_he100` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 19 | `test_limite_mensal_comercial_vem_da_celula` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 20 | `test_controle_entrada_antes_da_meia_noite_nao_muda` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 21 | `test_entrada_depois_da_meia_noite_com_d1_de_folga_tem_atraso_abatido_pela_parcial` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 22 | `test_sem_parcial_o_atraso_e_o_bruto` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 23 | `test_comercial_banco_semanal_exclui_cauda_de_30_minutos` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 24 | `test_plantao_trabalhado_noturno_e_base_param_no_marco` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 25 | `test_comercial_sem_cauda_usa_limite_e_saldo_do_main` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 26 | `test_saida_no_marco_e_um_minuto_depois_tem_a_he_e_o_banco_do_main` — 07:00 | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 27 | Mesmo teste — 07:01 | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 28 | Mesmo teste — 07:20 | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 29 | `test_RED_c10_R2_fechado_nao_declara_dono_para_o_aberto` | Guarda da autoridade e D4. `app/ponto/juiz_batida.py:859`, `app/ponto/calculador/alimentacao.py:581`. |
| 30 | `test_RED_c10_R3_antecipada_sem_trabalhado_tambem_exige_dono` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 31 | `test_RED_c14_resumo_publica_zero_falhas_tecnicas` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 32 | `test_RED_c7_oraculo_recusa_par_de_4h_sem_procedencia` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 33 | `test_c10_R7_duas_passadas_preservam_os_valores_e_o_retorno` | Vínculo incompleto e conservação da recusa histórica. `app/ponto/calculador/alimentacao.py:581`. |
| 34 | `test_RED_alerta_de_folga_semanal_nomeia_o_dia_herdado` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 35 | `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira` | Vínculo incompleto. `app/ponto/juiz_batida.py:879`. |
| 36 | `test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera` | Vínculo incompleto. `app/ponto/juiz_batida.py:879`. |
| 37 | `test_MORDE_com_fechamento_gravado_o_payload_diz_FOLHA` | **Pendente.** Duração de 60 minutos faz a fixture coincidir com a foto. `app/api/tests/test_espelho_app_fonte_e_geometria.py:120`. |
| 38 | `test_G03_substituto_dia_assumido_e_normal_sem_HE100_e_deixa_de_ser_folga_trabalhada` | **Pendente.** Pausa fixa no dia normal e conservação histórica da folga. `app/ponto/tests/test_o10b_editar_dia_troca.py:187`. |
| 39 | `test_RED_a_testemunha_paga_a_regua_de_hoje_na_janela_inteira` | **Pendente.** 17,14 × 18,29 horas. `app/ponto/tests/test_regua_por_fatia_na_janela.py:198`. |
| 40 | `test_RED_o_cartao_em_pdf_mostra_o_mesmo_numero_da_regra` | **Pendente.** Mesmo efeito financeiro. `app/ponto/tests/test_regua_por_fatia_na_janela.py:214`. |
| 41 | `test_ninguem_julga_vitalidade_por_carimbo_cru` | Leitura pela face existente `q_validada_pelo_ato`. `app/ponto/juiz_batida.py:488`. |
| 42 | `test_r13_cct_alterada_pela_tela_depois_da_lavra_coberta` | **Pendente.** 9,14 × 10,29 horas. `app/chamados/tests/test_o317_b1_lavra_unica.py:671`. |
| 43 | `test_mypy_zero` | Anotações dos portadores e retirada do chamado de classe irmã. `app/ponto/motor_calculo_v2.py:833`, `app/ponto/motor_calculo_v2.py:2691`, `app/ponto/motor_calculo_v2.py:2746`. Mypy [nao verificado]. |
| 44 | `test_CATRACA_composicao_congelada_exige_registro_no_mesmo_commit` | Composição registrada pela medida real. `app/core/tests/test_medida_turno_do_par.py:136`. |
| 45 | `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | Ocorrências registradas. `app/core/tests/test_medida_turno_do_par.py:285`. |
| 46 | `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | Números registrados. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 47 | `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | Registro atualizado. `app/core/tests/test_medida_turno_do_par.py:347`. |
| 48 | `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | Registro atualizado. `app/core/tests/test_medida_turno_do_par.py:136`. |
| 49 | `test_MORDE_dia_novo_sobe_contador_2_e_catraca_fica_RED` | Piso medido atualizado. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 50 | `test_MORDE_pareador_novo_sobe_contador_1_e_catraca_fica_RED` | Piso medido atualizado. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 51 | `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | Publicação registrada. `app/core/tests/test_medida_turno_do_par.py:347`. |
| 52 | `test_partido_e_partido_noturno_tem_o_corpo_do_main` | Corpo restaurado, hash conferido. `app/ponto/motor_calculo_v2.py:3300`. |
| 53 | `test_MORDE_o_escritor_do_carimbo_e_UM` | Escritor único chamado pelos três ramos e pela recomposição. `app/ponto/motor_calculo_v2.py:2167`. |
| 54 | `test_selo_turno_sem_derivacao_nova` | Registro atualizado pela medida real. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 55 | `test_leitores_delegam_a_interpretacao_do_campo_acesa` | Leitura por `estado_da_lampada`. `app/ponto/juiz_batida.py:470`. |
| 56 | `test_RED_c10_R1_aberto_preserva_357_min_e_conta_recusa` | Preservação do universo histórico da recusa. `app/ponto/calculador/alimentacao.py:581`. |
| 57 | `test_RED_c13_recusa_de_procedencia_nao_propaga_na_revisao` | Mesma conservação da recusa. `app/ponto/calculador/alimentacao.py:581`. |

### Os cinco bloqueios de compatibilidade

Há três situações financeiras distintas entre as cinco asserções.

- **API.** A presença de 721 minutos menos a duração de 60 resulta em 661 minutos, que o leitor apresenta como 11,0 horas. A asserção antiga exige diferença em relação à foto de 11,0 horas. `app/api/tests/test_espelho_app_fonte_e_geometria.py:120`, `app/ponto/juiz_batida.py:262`.

- **Régua por fatia, PDF e O317.** Em 22h–07h com prorrogação, descontar uma duração de 60 minutos dos 540 noturnos deixa 480 minutos de relógio, equivalentes a 9,14 horas legais. As fixtures exigem 10,29 horas legais. A soma das duas fatias torna-se 17,14 em vez de 18,29. O modelo fornece duração padrão de 60 e deriva o modo pela ausência dos marcos fixos. `app/escala/models.py:109`, `app/escala/models.py:928`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:198`, `app/chamados/tests/test_o317_b1_lavra_unica.py:671`.

- **G03.** O cadastro contém pausa fixa 23h–00h. O dia assumido tem 360 minutos noturnos líquidos, equivalentes a 6,857 horas legais. A folga trabalhada conserva a valoração histórica de 420 minutos, equivalentes a 8 horas legais. A asserção exige igualdade. `app/ponto/tests/test_o10b_editar_dia_troca.py:79`, `app/ponto/tests/test_o10b_editar_dia_troca.py:187`.

A distinção entre duração de 60 minutos preenchida pelo administrador e duração de 60 minutos recebida automaticamente pelo cadastro está [nao verificado]. Introduzir um discriminador sem esse dado comprometeria o caso B3 e os controles R2. Preservei as asserções antigas e a regra autorizada.

## 4. Medida da catraca

Executei o censo AST puro de `app/core/medida_turno_do_par.py:447`.

| Contador | Registro anterior | Medida da entrega |
|---|---:|---:|
| Pareadores | 9 | 8 |
| Derivações de dia | 54 | 53 |
| A1 | 6 | 5 |
| B1 | 51 | 50 |

A queda decorre da entrada de `_pares_marcados` e `minutos_noturnos` na composição transitiva do juiz. O registro contém também as 28 entradas adicionais de composição. `app/core/tests/test_medida_turno_do_par.py:131`.

Conferi igualdade entre o censo e os seis registros, incluindo identidades, ocorrências e candidatos amplos. `app/core/tests/test_medida_turno_do_par.py:134`, `app/core/tests/test_medida_turno_do_par.py:136`, `app/core/tests/test_medida_turno_do_par.py:222`, `app/core/tests/test_medida_turno_do_par.py:285`, `app/core/tests/test_medida_turno_do_par.py:347`.

A execução dos testes Django da catraca permanece [nao verificado]. [nao verificado]

## 5. RED-CERTO

Os casos foram escritos em `app/ponto/tests/test_intervalo_reducao_f9.py`. A fixture permite a passagem por `apurar_por_fatia`, com a régua alimentada explicitamente. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:81`.

| RED | Minutos exigidos | Resultado na base f8 |
|---|---|---|
| B1, linha 20 | Trabalhado 1.440, HE50 120, HE100 840 | `AttributeError` relatado em x_5. Minutos efetivamente obtidos [nao verificado]. |
| B2, linha 35 | Trabalhado 780, pausa realizada 30, déficit 30, HE50/100 zero | HE50 de 90 pela leitura aritmética da recomposição f8. Execução [nao verificado]. |
| B3, linha 55 | Trabalhado/base/noturno 390, déficit zero, HE50 30, HE50 noturna 30 | HE50 noturna zero pelo ancoramento bruto descrito em x_2. Execução [nao verificado]. |
| B4, linha 82 | Trabalhado 300, desconto e indenização zero, dois abertos, oráculo conserva 300 | Possibilidade de zero no oráculo, descrita em x_2. Execução [nao verificado]. |
| B5, linha 96 | Trabalhado 355, desconto zero, indenização zero, HE zero | Déficit de 60 pela fórmula f8 neste cadastro. Execução [nao verificado]. |

### Controles

- R1 determinada, anteriormente paga e pendente. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:57`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:62`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:105`.
- R2 diurna, mista, toda noturna, com cauda e dia curto. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:126`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:129`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:151`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:178`.
- Controle do split misto com 660 minutos trabalhados, 420 noturnos e HE50 de 30, integralmente diurna. `app/ponto/tests/test_intervalo_reducao_f9.py:68`.
- Controle Intermitente de 600 minutos trabalhados e HE zero. `app/ponto/tests/test_intervalo_reducao_f9.py:27`.
- Déficit batido exato e jornada longa com uma ponta. `app/ponto/tests/test_intra_tolerancia.py:19`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:210`.
- Col1023 e publicação L-084. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:267`, `app/ponto/tests/test_l084_acusa_com_dia.py:65`, `app/ponto/tests/test_l084_acusa_com_dia.py:85`.

Execução dos REDs e controles [nao verificado].

## 6. Mutantes para certificação pelo Code

Patches preparados sobre a entrega, sem aplicação na cópia. Resultado dos mutantes [nao verificado].

### D1 — retirar o excedente do Plantão

Morre `test_B1_plantao_24x48_excedente_da_oitava_hora`, pela perda dos 960 minutos de HE. `app/ponto/tests/test_intervalo_reducao_f9.py:20`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3280,4 +3280,6 @@
             extra = duracao - (self._limite_com_suprimido(_prev_dia, [periodo], e)
                                if _prev_dia else duracao)
+            if not isinstance(self, Motor12x36):
+                extra = 0.0
             # A6-CURA / bug A (aval Ronald 19/09): Art. 58 par.1 CLT + Sumula 366 tambem no 12x36 -- variacao de ate
             # 10 min no dia nao e extraordinaria; passou do teto, conta INTEGRAL. Mesmo teto (TOLERANCIA_HE_MIN_DIA) que o [nao verificado]
```

### D2 — reintroduzir HE por jornada aberta

Morre `test_B2_borda_posicional_sem_he_por_jornada`, pelos 90 minutos de HE indevida. `app/ponto/tests/test_intervalo_reducao_f9.py:35`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3013,4 +3013,12 @@
                 else:
                     self._escrever_base_da_he(_portador, _base_a, _saida_base_a)
+                if _continua and not _comercial and not _portador.decisao_intervalo['conservar_main']:
+                    _financeiros = _pagos_dia + [_portador]
+                    _base_dia = sum(_trabalhado_da_base_da_he(p) for p in _financeiros)
+                    extra = _base_dia - self._limite_com_suprimido(self._jornada_do_dia(_d_a), _financeiros, _d_a)
+                    if extra > TOLERANCIA_HE_MIN_DIA:
+                        _portador.minutos_extra = extra
+                        _portador.minutos_extra_50 = min(extra, 120.0)
+                        _portador.minutos_extra_100 = max(0.0, extra - 120.0)
                 _abs[0].alertas.append(
                     'Turno aberto em %s: %d min contados dos pares fechados (juiz de turno), sem saida '
```

### D3 — ignorar a base líquida integralmente noturna

Morre `test_B3_base_liquida_noturna_inclui_toda_he`, pela perda dos 30 minutos do subconjunto noturno. `app/ponto/tests/test_intervalo_reducao_f9.py:55`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -456,6 +456,4 @@
     if total_extra <= 0:
         re

[truncado em 20000 de 25281 caracteres]

## 19/12 04:18 · sessao e47361ec3263 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code validar REDs, mutantes e suite | onde: app/colaboradores/services/drawer.py:121

## Construção entregue

- **D1.** `escala_label` e `posto_nome` conservam a consulta da escala atual. `app/colaboradores/services/drawer.py:28-38`.
- **D2.** Uma chamada a `vinculos_dos_dias` cobre toda a janela, inclusive suas extremidades. O calendário é montado quando algum vínculo escolhido tem previsão por dia. `app/colaboradores/services/drawer.py:119-136`.
- **D3.** O aviso de escala sem previsão exige vínculo válido na janela e ausência de tipos posicionáveis. `app/colaboradores/services/drawer.py:124-128`.
- **D4.** Janela, piso visual e instante único preservados. O caso de janela invertida conserva a condição original, incluindo o tratamento de mês civil pelo calendário. `app/colaboradores/services/drawer.py:24-25,106-118,135-136`, `app/colaboradores/services/calendario.py:333-342`.
- **D5.** Seis novos testes pela porta HTTP existente, além dos controles incorporados à caracterização. `app/colaboradores/tests/test_drawer_caracterizacao.py:68-103,125-250`.

Arquivos alterados:

- [drawer.py](app/colaboradores/services/drawer.py)
- [test_drawer_caracterizacao.py](app/colaboradores/tests/test_drawer_caracterizacao.py)

## RED-CERTO

Respostas da base inferidas por leitura de `drawer.py:28-30,103-127` do hash `1cce2d11c5e377bf164361cfffc323869b6d8038`. Execução dos REDs [nao verificado].

| Caso | Resposta esperada da base | Asserção da entrega |
|---|---|---|
| A — Encerrado com batidas | `cal=None` | `cal` presente e D na lista. `test_drawer_caracterizacao.py:125-135` |
| B — Encerrado sem batidas | `cal=None` | `cal` presente e D na lista. `test_drawer_caracterizacao.py:137-153` |
| C — Inativo sem fim nem geradora | `cal=None` | Controle preservado. `test_drawer_caracterizacao.py:139-145` |
| D — Ativo | Calendário presente | Caracterização preservada. `test_drawer_caracterizacao.py:73-95` |
| E — Troca para personalizado sem blocos | `cal=None`, aviso verdadeiro | Calendário presente, aviso falso. `test_drawer_caracterizacao.py:155-192` |
| F — Consulta em lote | Nenhuma chamada à autoridade | Uma chamada para cada janela completa e igualdade da contagem de consultas. `test_drawer_caracterizacao.py:216-250` |
| Personalizado histórico sem blocos | Aviso falso | Aviso verdadeiro e `cal=None`. `test_drawer_caracterizacao.py:194-201` |
| Ativo fora da janela | Calendário presente | `cal=None`, aviso falso. `test_drawer_caracterizacao.py:203-214` |

O caso E usa uma fronteira inclusiva entre os dois vínculos. Sem geradora, vence o ativo. Com a geradora histórica válida, vence o antigo. Ao encerrar a vigência antes de D, a geradora perde autoridade. Essa sequência preserva o piso visual real e exercita a precedência existente. `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192`, `app/escala/alimentacao.py:281-298`.

### Janela invertida

O piso real é limitado a hoje e a janela corrente contém hoje. A inversão é, portanto, inalcançável pelas implementações atuais dessas duas funções. A compatibilidade solicitada está preservada e tem controle com piso simulado. `app/ponto/services/espelho.py:44-51`, `app/ponto/janelas.py:36-45`, `app/colaboradores/tests/test_drawer_caracterizacao.py:97-103`.

## Mutantes

Os quatro diffs abaixo passaram em `git apply --check` sobre a entrega. A morte dos mutantes durante os testes permanece [nao verificado]. [nao verificado]

**M1 — Voltar à condição do vínculo ativo.**

Devem falhar os casos A, B, E, personalizado histórico e ativo fora da janela. `app/colaboradores/tests/test_drawer_caracterizacao.py:134,152,183,201,213`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,8 +119,5 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []

     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

**M2 — Substituir a autoridade por filtro próprio de candidatos.**

Deve falhar o caso E antes mesmo de gravar a geradora, pois o filtro encontra o vínculo antigo com blocos e abre indevidamente o calendário. `app/colaboradores/tests/test_drawer_caracterizacao.py:169-173`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,8 +119,11 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        from django.db.models import Q
+        candidatos = EscalaColaborador.objects.filter(
+            colaborador=colab, data_inicio__lte=_fim,
+        ).filter(Q(ativa=True) | Q(data_fim__isnull=False)).filter(
+            Q(data_fim__isnull=True) | Q(data_fim__gte=_ini),
+        ).select_related('tipo_escala')
+        tipos = [v.tipo_escala for v in candidatos]

     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

**M3 — Ignorar o tipo escolhido para o dia.**

Devem falhar o personalizado histórico e o controle inicial do caso E. `app/colaboradores/tests/test_drawer_caracterizacao.py:172,200`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -124,5 +124,5 @@
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]

-    _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
+    _posicionavel = bool(tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
     cal = None
```

**M4 — Reintroduzir uma consulta por dia.**

Deve falhar o caso F pela contagem crescente de consultas e pela violação do contrato de chamada única. `app/colaboradores/tests/test_drawer_caracterizacao.py:248-250`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,7 +119,7 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
+        vinculos = {}
+        for i in range((_fim - _ini).days + 1):
+            vinculos.update(vinculos_dos_dias([(colab.pk, _ini + timedelta(days=i))]))
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]

```

## Comandos para a sessão verificadora

Na cópia RED, preparar os testes entregues sobre o `drawer.py` da base. Executar o mesmo recorte sobre a entrega e, individualmente, sobre cada mutante. A porta de recorte está em `bin/suite.sh:25-34`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_RED/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_RED" --parallel 1 \
  --only "colaboradores.tests.test_drawer_caracterizacao"

PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_ENTREGA" \
  --only "colaboradores.tests.test_drawer_caracterizacao ponto.tests.test_e3_badge_chamado ponto.tests.test_o137_esmeril_ausencia_le_o_cadastro chamados.tests.test_e3_r3_c16_sem_banco escala.tests.test_semselo5_ativo_nao_responde_por_dia"
```

Para cada cópia com um mutante aplicado: [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_MUTANTE/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_MUTANTE" --parallel 1 \
  --only "colaboradores.tests.test_drawer_caracterizacao"
```

Suite inteira da entrega, conforme `bin/suite.sh:30`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_ENTREGA" \
  --motivo "pre-opus VINCULO-DE-HOJE-FORA-DO-CENSO"
```

## LEI-AKITA

LEI-AKITA: origem=app/colaboradores/services/drawer.py::contexto_drawer, testemunha=app/escala/alimentacao.py::vinculos_dos_dias, RED=casos a, b, e de D5, quem-mais-le=colaboradores/views.py e o parcial do drawer, juizes novos=0, padrao=juiz unico

Referências:

- Origem e consumo da autoridade — `app/colaboradores/services/drawer.py:121-136`.
- Testemunha — `app/escala/alimentacao.py:346-370`.
- Porta HTTP — `app/colaboradores/views.py:3105-3110`.
- Renderização — `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7,32-39`.

## Verificação e limites

Validação sintática por AST concluída nos dois arquivos. `git diff --check` passou. A inspeção AST encontrou uma chamada a `timezone.now()` e uma a `vinculos_dos_dias`. `app/colaboradores/services/drawer.py:24,121`.

- Motivos efetivos dos REDs e mortes dos mutantes [nao verificado].
- Contagem efetiva das consultas HTTP. O teste mede duas janelas com a mesma presença de sete dias e calendário dispensado, isolando a mudança solicitada. `app/colaboradores/tests/test_drawer_caracterizacao.py:216-250` [nao verificado].
- Suite inteira, renderização em execução e impacto pós-cura em produção [nao verificado]. [nao verificado]
- Demais sítios do BACKLOG [nao verificado].

Django não foi executado nesta construção. A certificação permanece com o Code e o opus verificador.

## 19/12 04:16 · sessao 0d5c8a062344 · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir a prontidão da competência integralmente suprimida | onde: app/folha/export.py:1227-1247

## 1. Prontidão

**O achado que faltava no dossiê é a contradição entre o previsto da folha e o previsto da prontidão.**

- Sim. Corrigir somente o abono transforma os 100% de um afastamento integral em 0%, quando existe previsto positivo e nenhuma batida. No caminho ao vivo, a derivação antiga continuaria respondendo 100%. `app/folha/export.py:1252-1256,1272-1289`
- O catálogo determina expressamente que SUPRIME retira o dia do previsto. O serviço de efeito da ausência confirma essa interpretação. `app/ponto/catalogo/ausencias.py:9-12`, `app/ponto/services/efeito_ausencia.py:10-13`
- O fechamento já aplica essa regra ao alimentar o motor. Exclui as datas suprimidas das previstas para trabalho. `app/ponto/services/fechamento.py:930-938,966-977`
- A projeção mensal contradiz essa regra ao incluir indiscriminadamente `trabalho` e `ausencia`. Também calcula o previsto independentemente do mapa retornado pelo derivador. `app/ponto/services/fechamento.py:1319-1337,1356-1359`
- B-B21 estabelece o teto diário da cobertura pelas batidas. Seu comando disciplina quanto abonar quando existe abono. `app/docs/CORTES.md:464`, `app/ponto/services/dia_pago.py:410-419`

**Censo dos consumidores**

| Consumidor | Consequência |
|---|---|
| Tela e tooltip de prontidão | Percentual, horas, barra e cores nas faixas 100/80/50. `app/templates/ponto/_fech_linha.html:5-11` |
| Ordem padrão e paginação | Pior-primeiro, depois cegos e sem cálculo. `app/ponto/services/fechamento_lista.py:9-15,137-143` |
| Ordenação manual | Valor numérico da coluna. `app/templates/ponto/fechamento.html:264`, `app/static/js/hasner-table.js:190-209` |
| Contadores e filtros | Faixas `ok`, `p80`, `p50`, `p0`, `cego`. `app/ponto/services/fechamento_lista.py:124-129`, `app/ponto/views.py:1240-1244`, `app/templates/ponto/fechamento.html:196-200` |
| Aprovação do fechamento | Travas próprias por conta vazia, turno aberto e ausência de âncora. `app/folha/export.py:945-965`, `app/ponto/views.py:1319-1321,1528-1531` |
| Elegibilidade do TXT | Código, rescisão, férias com batida, cadastro, espelho, homologação e HE pendente. `app/folha/export.py:983-1151` |
| Simulação | `apto_folha` dos retidos contém `pct`, `cego` e `motivo`. Uma mudança isolada pode aumentar `DIFF_FOLHA`. `app/folha/management/commands/simular_folha.py:64-90,208-225` |
| Inteligência e mensageria | Prontidão por empresa mede elegíveis/total pelo `classificar_export`. `app/inteligencia/calculadores.py:208-234,269-294`, `app/api/views_mensageria.py:196,212,264` |
| Alertas de ausência | Consultam cadastro e cobertura. `app/inteligencia/management/commands/gerar_alertas.py:53-69`, `app/ponto/services/alertas_ausencia.py:49-50` |
| Cartão e espelho | Horas de abono do mensal ou da lavratura. `app/relatorios/cartao_pela_celula.py:111,133-143,176-177,424-425` |
| PDF e posição rescisória | Dias e horas de abono. `app/relatorios/pdf_espelho.py:474-485`, `app/templates/folha/_rescisao_posicao.html:33-35` |
| Contagem de dias abonados | DiaPago com `minutos_abonados > 0`. `app/ponto/services/dia_pago.py:726-738` |
| Agregações e conferência | Soma diária/mensal, comparação do gravado com lavratura e grade. `app/ponto/services/dia_pago.py:34-47,583-602,834-836`, `app/folha/porta_export.py:514-530` |
| Instrumentos de DIFF e reversão | Campo incluído nas fotos, idempotência e restauração. `app/ponto/management/commands/aplicar_09_corte_b.py:76`, `bin/r5_idempotencia_frota.py:75`, `bin/restore_relavratura_10_2026.py:29-34` |

O tique de entrada na folha consulta o veredito do export. A divergência da soma de DiaPago tem publicação própria e está fora de `falhas` da porta. Portanto, a queda isolada do percentual afeta a apresentação, a ordem e a simulação dos retidos. `app/ponto/services/fechamento_lista.py:99-114`, `app/folha/porta_export.py:713-732`

**Desenho proposto, sem migration**

- Lavrar o efeito da ausência na ata, preservando os minutos originais da grade. A ata já é JSON. `app/escala/models.py:1934-1938`
- Estender `por_dia_da_grade` para representar o previsto exigível pela folha. ABONA conserva o previsto e completa somente o descoberto. DESCONTA conserva o previsto e zera o abono. SUPRIME zera o previsto exigível e o abono. `app/ponto/services/efeito_ausencia.py:10-13`, `app/ponto/services/dia_pago.py:410-419`
- Preservar o realizado pelas batidas, limitado ao previsto original do dia. Para a prontidão, considerar apenas o realizado que cobre previsto exigível daquele mesmo dia. `app/ponto/services/dia_pago.py:417-436`
- Materializar mensal e DiaPago pelos mesmos mapas. Eliminar a soma independente do previsto mensal. `app/ponto/services/fechamento.py:1321-1337,1356,1473,1533`
- O caminho gravado usa os mapas diários lavrados. O caminho ao vivo usa os mapas produzidos pelo mesmo derivador sobre a ata. Ambos reduzem `100 × Σ(min(realizado_dia, previsto_exigível_dia) + abono_dia) / Σ(previsto_exigível_dia)`, mantendo teto 100. Desenho sustentado pelos campos existentes em `app/ponto/models.py:354-356,437-451`.

**Prova da insuficiência dos três totais mensais**, se o realizado do afastamento for preservado.

| Caso sintético | Previsto exigível | Realizado | Abono | Prontidão |
|---|---:|---:|---:|---:|
| INSS com 300 min batidos + trabalho sem batida | 660 | 300 | 0 | 0% |
| INSS sem batida + trabalho com 300 min batidos | 660 | 300 | 0 | 45% |

Os totais são idênticos e as respostas diárias diferem. Há informação suficiente na ata e nas linhas de DiaPago para resolver os dois casos sem coluna nova. `app/ponto/models.py:354-356`, `app/ponto/services/dia_pago.py:417-437`

A alteração do previsto também alcança horas previstas e saldo do cartão. Esses valores precisam entrar no DIFF. `app/relatorios/cartao_pela_celula.py:110-114,158-162`

## 2. Ata e relavra

**O efeito deve entrar pela grade e ser lavrado pelo cartório.**

- `_marcar_ausencias` já possui a ausência aprovada vencedora e seu tipo. Acrescentar o efeito proveniente dessa mesma instância. `app/escala/utils.py:1309-1345`, `app/ponto/models.py:856-857`
- `ata_do_dia` transporta a informação para a ata, seguindo o precedente de `cobertura_parcial`. Os dois ramos do cartório passam por essa função. `app/ponto/services/cartorio.py:763-806,1466,1606-1608`
- `grade_da_celula` transporta a chave lavrada. L-061 exige que o consumidor leia a resposta, e L-020 protege o DNA histórico da célula. `app/escala/services/leitor_celula.py:547-565`, `app/docs/LEIS.md:71,97`
- Consultar o catálogo vigente durante a leitura permitiria que uma edição de tipo mudasse retroativamente a interpretação da ata. A edição atualmente grava o tipo e invalida o cache do catálogo. `app/ponto/services/ausencia.py:1974-1987`, `app/ponto/models.py:1281-1284`

**Portas existentes**

- Julgamento da ata tem duas entradas, `julgar_celula` unitário e `julgar_colab` em lote. A entrada unitária delega à segunda. `app/ponto/services/cartorio.py:2397-2399,2482-2485`
- A escrita converge na porta de lavra e carimbo da célula. `app/ponto/services/cartorio.py:1516,2183,2212`, `app/ponto/portas/celula.py:1817-1838`
- Para DiaPago existem duas portas, `lavrar` e `retratar_exportada`. Nas abertas utiliza-se o recálculo normal, que alimenta a primeira. `app/ponto/services/dia_pago.py:160,440-458`, `app/ponto/services/fechamento.py:1473,1533`

**Passivo das atas abertas**

Usar a versão de regra do cartório dentro do horizonte de L-124. O lote já rejulga quando a impressão muda. `app/ponto/services/cartorio.py:284-303,500-529,1656-1659`, `app/docs/LEIS.md:147`

O comando `processar_cartorio --forcar` também existe, porém seu universo atual abrange todas as células passadas da empresa. A relavra desta obra precisa respeitar o horizonte autorizado. `app/ponto/management/commands/processar_cartorio.py:25-29,50-70`, `app/docs/CORTES.md:549`

Incluir o efeito entre os insumos da impressão, dentro da versão aplicável. Atualmente a assinatura recebe o status da ausência e a cobertura parcial. `app/ponto/services/cartorio.py:500-514,1631-1637`

Para ata legada sem a chave, a resposta deve conservar a derivação histórica. Exemplo, ausência com previsto 660 e realizado 300 continua retornando abono 360 até sua relavra autorizada. `app/ponto/services/dia_pago.py:428-437`, `app/docs/LEIS.md:147`

## 3. DESCONTA

**Sim, um tipo DESCONTA criado pela tela abona hoje.**

A tela permite efeito DESCONTA e código próprio. A grade identifica como falta somente o código literal `falta`. Qualquer outro código aprovado entra como `ausencia`. `app/ponto/views_tipos_ausencia.py:64-94`, `app/escala/utils.py:1332-1345`

Consequentemente, os outros DESCONTA recebem o saldo descoberto como abono. Simultaneamente, o TXT consulta os tipos que descontam pelo catálogo. `app/ponto/services/dia_pago.py:430-431`, `app/folha/export.py:169-181`

Há uma segunda assimetria, pois `falta` literal fica fora do universo atual de previsto da projeção, embora a regra determine que DESCONTA conserve o previsto. A bateria deve cobrir ambos os códigos. `app/ponto/services/dia_pago.py:422-423`, `app/ponto/services/efeito_ausencia.py:13`

## 4. Exportada 09

- `retratar_exportada` retorna `barrado_pela_guarda=True` antes de chamar o derivador, quando a empresa está protegida pela guarda vigente da 09. `app/ponto/services/dia_pago.py:481-497`, `app/ponto/services/fechamento.py:39-45,1932-1944`
- `_gravado_x_grade` lê diretamente o derivador. Retorna verdadeiro quando a soma diária coincide com a grade e o escalar mensal diverge. Uma alteração retroativa da derivação pode trocar a classificação dessa divergência. `app/folha/porta_export.py:128-151,522-530`
- É possível preservar a resposta histórica por construção. A chave ausente mantém a derivação legada e a nova chave nasce somente no horizonte aplicável. O recorte usa a versão existente do cartório. `app/ponto/services/cartorio.py:284-303`, `app/docs/CORTES.md:549`
- L-113 protege a versão anterior do TXT, e L-124 preserva a foto até o ato correspondente. A guarda específica da 09 permanece declarada. `app/docs/LEIS.md:147,160`, `app/ponto/services/fechamento.py:39-45`

Quantidade de atas, minutos e divergências efetivamente preservados na 09 **[nao verificado]**.

## 5. Dinheiro no TXT

**Zero rubricas consomem `minutos_abonados` diretamente.** Censo do emissor único:

- HE50, HE100 normal, HE100 feriado e folga trabalhada. `app/folha/export.py:437-460`
- Adicional noturno e intrajornada. `app/folha/export.py:461-462`
- 8069, atraso mais saída antecipada. `app/folha/export.py:400-416,465-466`
- Falta, datas de ausência aprovada cujo efeito é DESCONTA. `app/folha/export.py:179-181,851-855`
- A autoridade auxiliar da 8932 consulta os tipos ABONA do catálogo. O montador atual emite os eventos-hora e o bloco de falta. `app/folha/export.py:193-206,843-857`

O próprio DiaPago identifica os três campos como campos de grade. `app/ponto/services/dia_pago.py:46-47`

A identidade efetiva do TXT antes/depois e o impacto indireto sobre elegibilidade **[nao verificado]**.

## 6. Contrato para o construtor

**Arquivos de construção propostos**

- `app/escala/utils.py:1310` — transportar efeito.
- `app/ponto/services/cartorio.py:500,763,1466,1606` — impressão, horizonte e ata.
- `app/escala/services/leitor_celula.py:547` — leitura da chave.
- `app/ponto/services/dia_pago.py:399` — derivação única.
- `app/ponto/services/fechamento.py:1319` — materialização pelo mesmo mapa.
- `app/folha/export.py:1201` — prontidão pelos mapas.
- `app/templates/ponto/_fech_linha.html:5-11` — motivo correspondente à decisão de lei.

**Casos RED propostos** — jornadas de 660 min, salvo indicação. Valores sintéticos pela regra do catálogo, B-B21 e teto diário. `app/ponto/catalogo/ausencias.py:9-12`, `app/ponto/services/dia_pago.py:410-419`

| Caso | Previsto exigível | Realizado | Abono | Prontidão |
|---|---:|---:|---:|---:|
| ABONA, nenhuma batida | 660 | 0 | 660 | 100% |
| ABONA, 300 min batidos | 660 | 300 | 360 | 100% |
| ABONA, jornada cumprida | 660 | 660 | 0 | 100% |
| DESCONTA cadastrado, nenhuma batida | 660 | 0 | 0 | 0% |
| Falta literal, nenhuma batida | 660 | 0 | 0 | 0% |
| INSS integral | 0 | 0 | 0 | A decidir |
| INSS integral, 300 min batidos | 0 | 300 | 0 | A decidir |
| INSS integral + trabalho cumprido | 660 | 660 | 0 | 100% |
| INSS com 300 min batidos + trabalho sem batida | 660 | 300 | 0 | 0% |
| Ausência pendente/rejeitada, nenhuma batida | 660 | 0 | 0 | 0% |
| Folga, ABONA aprovado | 0 | 0 | 0 | Sem régua |
| Ata legada de ausência, 300 min batidos | 660 | 300 | 360 | 100% |

Acrescentar igualdade gravado/ao vivo, ausência de transferência de excedente entre dias, idempotência da relavra e preservação da ata legada e do TXT exportado. `app/docs/LEIS.md:138,147,160`

**Pergunta de lei — 1**

Quando todos os dias previstos são SUPRIME, a competência tem **0 minutos exigíveis e 0 abonados**. A prontidão deve mostrar percentual indefinido, com motivo próprio de afastamento integral, ou 100% por competência resolvida?

Candidatas conferidas:

- Catálogo e serviço de efeito determinam a supressão do previsto, deixando indefinida a apresentação do percentual. `app/ponto/catalogo/ausencias.py:9-12`, `app/ponto/services/efeito_ausencia.py:10-13`
- L-024 determina a fonte única do previsto. `app/docs/LEIS.md:75`
- L-089 restringe o efeito aos dias de trabalho. `app/docs/LEIS.md:123`
- B-B21 determina a cobertura pelas batidas. `app/docs/CORTES.md:464`
- A prontidão atual trata denominador zero como rescisão ou sem escala. O afastamento integral é uma terceira causa, com escala conhecida. `app/folha/export.py:1227-1247`

Proposta para a resposta de lei: percentual indefinido com motivo de afastamento integral. O denominador é zero e existe resposta do cadastro.

Nenhum arquivo alterado. Execução da bateria, hash Git e impacto em produção **[nao verificado]**.

## 19/12 04:07 · sessao efdf5734ad50 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 28 | proximo: ABONO-LE-O-CATALOGO | onde: app/ponto/services/dia_pago.py:430

## 1. Peneira das dívidas

**ABONO-LE-O-CATALOGO passa nas três perguntas da ENTRADA-DE-OBRA.** Existe erro de cálculo demonstrável, o alcance supera dez colaboradores por competência e a correção cabe na cadeia de alimentação existente. `app/docs/BACKLOG.md:2311`, `app/ponto/services/dia_pago.py:421-437`, `CLAUDE.md:233-238`.

Convenções da tabela:

- Números apresentados como **colabs/dias**, por competência de 2026, salvo janeiro de 2027.
- `EE` representa o campo `exportada_errada` da sonda. `?` significa **[nao verificado]**.
- `A*` indica competência aberta para efeitos de cálculo pelo corte de 17/12. `G*` indica setembro protegido por esse corte. O estado efetivo da exportação por empresa depende de `competencia_entregue`. `app/docs/CORTES.md:725`, `app/folha/export.py:668-707`.
- As referências aos anexos contam a primeira linha `sonda_leitura` como linha 1. Os IDs foram conferidos diretamente no BACKLOG.

| ID e BACKLOG | Medida por competência | Dinheiro / EE | Competência | Balde | Razão |
|---|---|---|---|---|---|
| APP-MENSAGENS-MSG-0 — `app/docs/BACKLOG.md:2693` | 11 e 12: 0/0 | ? | A* | FECHA POR ZERO | Zero divergência de cobrança no recorte. `x_2_medidas_d1.txt:3-4` |
| ABSOLVIDA-PELA-FOLGA — `app/docs/BACKLOG.md:2725` | 07: 0/0 · 08: 11/13 · 09: 15/18 · 10: 14/14 · 11: 16/16 · 12: 2/2 | ? | 07–08 ? · 09 G* · 10–12 A* | OBRA | 63 dias reconhecíveis pelo turno. Outros 493 casos sem prova ficam fora dessa contagem. `x_2_medidas_d1.txt:5-10` |
| REGULARIZAR-TRAVA-PELO-DIA — `app/docs/BACKLOG.md:2606` | 11 e 12: 0/0 | ? | A* | FECHA POR ZERO | Zero itens confirmados atingidos pela guarda atual. `x_2_medidas_d1.txt:11-12` |
| FERIADO-NASCER-ACHADOS-V1 — `app/docs/BACKLOG.md:2239` | 11 e 12: 0/0 | ? | A* | FECHA POR ZERO | Exposição medida zerada. `x_2_medidas_d1.txt:13-14` |
| DATA-EVENTO-CRU — `app/docs/BACKLOG.md:2708` | 11: 1/1 · 12: 0/0 | ? | A* | ADMIN | Caso isolado. A autoridade do dia do turno já existe. `x_2_medidas_d1.txt:15-16`, `app/chamados/juizes.py:346-350` |
| O70 — `app/docs/BACKLOG.md:1553` | 08, 09, 11 e 12: 0/0 | ? | 08 ? · 09 G* · 11–12 A* | FECHA POR ZERO | Zero célula sem geradora com vínculo no recorte. `x_2_medidas_d1.txt:17-20` |
| PAR-NAO-ADJACENTE — `app/docs/BACKLOG.md:1369` | 08: 13/14 · 09: 3/4 · 10: 3/4 · 11: 3/3 · 12: 0/0 | Dinheiro ? · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | OBRA | 25 papéis de par omitidos. A restrição por adjacência persiste. `x_3_medidas_d2.txt:3-24`, `app/escala/utils.py:476-485` |
| ABONO-LE-O-CATALOGO — `app/docs/BACKLOG.md:2311` | 08: 14/149 · 09: 5/66 · 10: 17/273 · 11: 16/253 · 12: 16/243 | 676.495 min medidos · R$ ? · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | **OBRA** | Ausência que SUPRIME entra na derivação do abono. `x_3_medidas_d2.txt:4-25`, `app/ponto/services/dia_pago.py:430-431` |
| BUG-8792 — `app/docs/BACKLOG.md:1402` | 08: 0/0 · 09: 5/8 · 10–12: 0/0 | FN/FP zero · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | ADMIN | Resíduo abaixo do piso. O leitor cru ainda existe. `x_3_medidas_d2.txt:5-26`, `app/folha/export.py:169-181` |
| LASTRO-FILA-PREVERIF-C11 — `app/docs/BACKLOG.md:2832` | 09: 132/380 · 10: 100/246 · 11: 124/303 · 12: 93/148 | ? · EE não em 10–12 | 09 G* · 10–12 A* | OBRA | A medição alcança a mesma causa do LASTRO, fallback de faixa. Os demais achados C11 ainda carecem de medida própria. `x_3_medidas_d2.txt:6-23`, `app/ponto/precedencia.py:52-79` |
| REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO — `app/docs/BACKLOG.md:2235` | 09 e 10: 0/0 · 11: 2/54 · 12: 3/31 | ? · EE não em 10–12 | 09 G* · 10–12 A* | ADMIN | Exposição em até cinco colaboradores somados nas duas competências. `x_3_medidas_d2.txt:10-28`, `app/ponto/portas/celula.py:333-356` |
| FERIADO-L097-FILA-OPUS-FINAL — `app/docs/BACKLOG.md:2702` | 10: 12/42 · 11: 5/6 · 12: 14/35 | FN/FP zero · EE não | A* | AVISO | A recusa sistêmica revogada é considerada intencionalmente pelo motor. `x_3_medidas_d2.txt:15-27`, `app/ponto/motor_calculo_v2.py:1584-1590` |
| H12H06-B-FILA-OPUS — `app/docs/BACKLOG.md:2799` | 05, 06, 11, 12: 0/0 · 01/27: 69/2139 | ? · EE não | 05–06 ? · 11–12 A* · 01/27 ? | AVISO | A projeção futura é contemplada expressamente pelo código e pelo teste. `x_4_medidas_d3.txt:3-24`, `app/ponto/services/ausencia.py:181-208`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:419-424` |
| O67b — `app/docs/BACKLOG.md:1549` | 08: 3/4 · 09: 25/69 · 10: 17/34 · 11: 19/40 · 12: 20/50 | Abono zero nos casos medidos · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | AVISO | Item 9, rótulo de abonado em folga. O cálculo usa o previsto, que é zero nesse caso. `x_4_medidas_d3.txt:5-22`, `app/ponto/services/dia_pago.py:422-435`, `app/ponto/services/dia_decidido.py:526-555` |
| VINCULO-DE-HOJE-FORA-DO-CENSO — `app/docs/BACKLOG.md:1941` | 09 e 10: 0/0, zero examinados · 11: 89/1626 · 12: 33/426 | ? · EE não | 09 G* · 10–12 A* | **OBRA** | O drawer exclui vínculos históricos válidos pela seleção do vínculo ativo. `x_4_medidas_d3.txt:7-23`, `app/colaboradores/services/drawer.py:28-30`, `:100-127` |
| [nome]-PRECEDENCIA-FERIADO-EDITADA — `app/docs/BACKLOG.md:2193` | 11: 8/13 · 12: 2/2 | ? · EE não | A* | ADMIN | FP do filtro 6 em novembro e zero em dezembro. `x_4_medidas_d3.txt:10-17`, `app/ponto/precedencia.py:369-383` |
| LASTRO-FAIXA-SEM-DEFAULT — `app/docs/BACKLOG.md:2254` | 11: 124/304 · 12: 93/148 | ? · EE não | A* | OBRA | 17 tipos ativos sem faixa, com fallback. Cura estrutural já pertencente ao LASTRO. `x_4_medidas_d3.txt:11-18`, `app/ponto/precedencia.py:52-79` |
| FAIXA-NO-CADASTRO — `app/docs/BACKLOG.md:2830` | 11: 124/304 · 12: 93/148 | ? · EE não | A* | ADMIN | Mesma população da 2254. Cadastro absorvido pela causa existente, sem duplicar a medida. `x_4_medidas_d3.txt:12-19` |
| TIPO-ATA-12-CHAVES-B — `app/docs/BACKLOG.md:2844` | 11: 517/7989 · 12: 518/7012 | ? · EE não | A* | FALTA MEDIR | Muito estoque sem instante explícito. O leitor consegue derivar o instante relativo aos marcos, faltando medir respostas efetivamente erradas. `x_4_medidas_d3.txt:13-20`, `app/ponto/juiz_batida.py:89-119` |
| MODO-COMUM-PASSE-LIVRE-PELO-DIA — `app/docs/BACKLOG.md:2091` | 10: 0/0 · 11: 1/3 · 12: 1/10 | ? | A* | ADMIN | Resíduo pequeno. Os indeterminados carecem de prova adicional. `x_5_medidas_d4.txt:18-36`, `app/core/constants.py:13-18` |
| REG-EXTERNA-FATO-DE-CHAO — `app/docs/BACKLOG.md:2135` | 05–07: 0/0 · 08: 2/2 · 09–12: 0/0 | ? · EE não em 08–12 | 05–08 ? · 09 G* · 10–12 A* | ADMIN | Dois casos para a porta existente e lista DP. `x_5_medidas_d4.txt:3-37`, `app/chamados/services/regularizacao_ext.py:67-73` |
| E1-PREVISAO-24H — `app/docs/BACKLOG.md:2151` | 05–07: 0/0 · 08: 1/15 · 09: 1/6 · 10: 1/15 · 11: 1/16 · 12: 1/15 | ? · EE não em 08–12 | 05–08 ? · 09 G* · 10–12 A* | ADMIN | Validação no cadastro do tipo de escala. `x_5_medidas_d4.txt:4-38`, `app/escala/models.py:356-361` |
| E1-INTERMITENTE-PAR-LONGO — `app/docs/BACKLOG.md:2155` | 10–12: 0/0 | ? | A* | FECHA POR ZERO | Zero par fechado fora da regra medida. `x_5_medidas_d4.txt:21-39` |
| MESA-VALIDA-SEM-BATIDA — `app/docs/BACKLOG.md:2163` | 10: 38/88 · 11: 25/46 · 12: 5/5 | ? | A* | AVISO | O escritor atual exige prova da materialização e desfaz a tentativa recusada. Resta etiqueta enganosa no estoque. Dano do escritor atual [nao verificado]. `x_5_medidas_d4.txt:22-40`, `app/chamados/services/materializacao.py:2185-2206`, `:948-976` |
| FDS-C6-ESC12-SAIDA-NA-PAUSA — `app/docs/BACKLOG.md:2358` | 10 e 11: 0/0 · 12: 1/1 | ? | A* | ADMIN | Um caso residual, no pareador ocupado. `x_5_medidas_d4.txt:23-41`, `app/ponto/turnos.py:1217-1237` |
| INVENTARIO-CLASSES-SEM-OBRA-T2 — `app/docs/BACKLOG.md:2405` | 10: 13/30 · 11: 12/32 · 12: 18/45 | ? | A* | AVISO | AUS-03 é classificação de atestado em folga, com apuração pelos dias previstos. ESC-12 ADMIN. CMP-14 FALTA MEDIR. `x_5_medidas_d4.txt:24-42`, `app/docs/LEIS.md:185`, `app/ponto/motor_calculo_v2.py:2888-2915` |
| E4D-CONTRATO-ATO-FUTURO — `app/docs/BACKLOG.md:2416` | 10–12: 0/0 | ? | A* | FECHA POR ZERO | Zero divergência da leitura da tarefa. `x_5_medidas_d4.txt:25-43` |
| E4B-FILA-OPUS-C14 — `app/docs/BACKLOG.md:2596` | 05–09: 0/0 · 10: 1/1 · 11–12: 0/0 | ? · EE não em 08–12 | 05–08 ? · 09 G* · 10–12 A* | ADMIN | Uma âncora aberta e zero limbo sem exportada. `x_5_medidas_d4.txt:5-44`, `app/chamados/services/disputa_emissao.py:2124-2174` |

Os demais IDs destinados a MEDIR em x_1, sem resultado em x_2 a x_5, permanecem **FALTA MEDIR**.

## 2. Arquivos e cruzamento com as obras em voo

Confirmei todos os caminhos ocupados fornecidos.

| Raia | Caminhos confirmados |
|---|---|
| INTERVALO | `app/ponto/motor_calculo_v2.py:30`, `app/ponto/juiz_batida.py:75`, `app/ponto/calculador/nucleo.py:28`, `app/ponto/calculador/periodo.py:187`, `app/ponto/calculador/alimentacao.py:35`, `app/ponto/calculador/regras.py:39` |
| MOTOR | `app/ponto/turnos.py:46` |
| LASTRO | `app/ponto/precedencia.py:72`, `app/ponto/services/ausencia.py:59`, `app/ponto/services/vigia_ausencia.py:46` |
| APP | `app/chamados/reconciliador.py:84`, `app/ponto/services/justificativa.py:16`, `app/ponto/views.py:44`, `app/api/views.py:17` |
| BO-ROTULO | `app/ponto/services/esmeril_espelho.py:31` |
| COMPETENCIA | `app/ponto/services/fechamento.py:57` |

| Obra | Arquivos da cura | Cruzamento |
|---|---|---|
| ABONO-LE-O-CATALOGO | `escala/utils.py:1304-1345`, `ponto/services/cartorio.py:763-808`, `escala/services/leitor_celula.py:547-576`, `ponto/services/dia_pago.py:421-437`, `folha/export.py:1271-1290`, sob `app/` | Livre perante os caminhos ocupados informados. |
| VINCULO-DE-HOJE-FORA-DO-CENSO | `app/colaboradores/services/drawer.py:100-127`, `app/colaboradores/tests/test_drawer_caracterizacao.py:63-86` | Livre na fatia medida do drawer. |
| PAR-NAO-ADJACENTE | `app/escala/utils.py:476-485`, `app/escala/tests/test_montador_realizado_pela_autoridade.py:24` | Compartilha `escala/utils.py` com ABONO. |
| ABSOLVIDA-PELA-FOLGA | `app/chamados/services/fio.py:1313`, `app/chamados/reconciliador.py:829-858` | APP. |
| LASTRO-FAIXA-SEM-DEFAULT e medida correspondente de LASTRO-FILA-PREVERIF-C11 | `app/ponto/precedencia.py:52-79`, `app/ponto/services/ausencia.py:1974-1987` | LASTRO. |

Interseções adicionais com diffs em andamento fora dos caminhos informados **[nao verificado]**.

## 3. Ordem das obras livres

1. **ABONO-LE-O-CATALOGO.** 984 dias e 676.495 minutos medidos. Prioridade pelo erro em campo de dinheiro da lavratura. `x_3_medidas_d2.txt:4-25`, `app/ponto/services/dia_pago.py:40-41`.
2. **VINCULO-DE-HOJE-FORA-DO-CENSO.** 2.052 dias excluídos do drawer em novembro e dezembro. Maior alcance visual medido. `x_4_medidas_d3.txt:16-23`, `app/colaboradores/services/drawer.py:100-127`.

PAR-NAO-ADJACENTE fica imediatamente atrás do ABONO pelo arquivo comum. Tem 25 dias medidos. `x_3_medidas_d2.txt:3-24`, `app/escala/utils.py:476-485`.

### Dossiê 1 — ABONO-LE-O-CATALOGO

**Já faz?** Parcialmente. A autoridade do catálogo distingue ABONA, DESCONTA e SUPRIME. A derivação da grade soma abono sem consultar esse efeito e a prontidão repete a derivação. `app/ponto/catalogo/ausencias.py:293-310`, `app/ponto/services/dia_pago.py:430-431`, `app/folha/export.py:1276-1277`.

**Contrato de entrada**

Dia, previsto, realizado, ausência aprovada que cobre a folha e seu efeito pelo catálogo existente. O efeito acompanha a grade e a ata até o leitor. O universo do previsto e a cobertura pelas batidas seguem a regra existente. `app/ponto/turnos.py:2599-2609`, `:2867-2890`, `app/ponto/services/fechamento.py:1288-1291`, `app/ponto/services/dia_pago.py:399-437`.

**Censo da derivação e dos campos atingidos**

| Responsabilidade | Sítio |
|---|---|
| Cadastro e autoridade do efeito | `app/ponto/services/ausencia.py:1974`, `app/ponto/catalogo/ausencias.py:293` |
| Cobertura folha e montagem da grade | `app/ponto/turnos.py:2867-2890`, `app/escala/utils.py:1304-1345` |
| Escritor da ata e porta da célula | `app/ponto/services/cartorio.py:763-808`, `:1466`, `:2212`, `app/ponto/portas/celula.py:1817-1839` |
| Leitura da grade | `app/escala/services/leitor_celula.py:487-576`, `app/folha/export.py:329-339` |
| Derivação | `app/ponto/services/dia_pago.py:399-437` |
| Três chamadores diretos da derivação | `app/ponto/services/fechamento.py:1334`, `app/ponto/services/dia_pago.py:497`, `app/folha/porta_export.py:145` |
| Derivação paralela a absorver | `app/folha/export.py:1271-1290` |
| Escrita mensal e diária | `app/ponto/services/fechamento.py:1335`, `:1441`, `:1473`, `:1533`, `app/ponto/services/dia_pago.py:319-321`, `:509-572` |
| Leitores dos campos | `app/relatorios/cartao_pela_celula.py:111`, `:142`, `:176`, `:424-425`, `app/relatorios/pdf_espelho.py:476-477`, `app/folha/export.py:1254`, `app/ponto/services/fechamento_lista.py:62`, `:97` |
| Conferência e retrato | `app/folha/porta_export.py:145`, `:524`, `app/ponto/portas/regen_exportada.py:302`, `app/ponto/services/dia_pago.py:738` |

**Leis herdadas.** L-002, L-061, L-089, L-095, L-099, L-110, L-124 e B-B21, que limita o abono à parte do previsto descoberta pelas batidas. `app/docs/LEIS.md:60`, `:97`, `:123-124`, `:115`, `:138`, `:147`, `app/ponto/services/dia_pago.py:410-419`.

**Matriz de casos pela regra**

Exemplos sintéticos para a bateria, com jornada prevista de 660 minutos nos dias de trabalho.

| Cadastro | Batidas | Resposta esperada |
|---|---|---|
| Atestado aprovado, ABONA | Nenhuma | Abono 660 min. |
| Atestado aprovado, ABONA | 07h–12h | Realizado 300 min, abono 360 min. |
| Atestado aprovado, ABONA | Previsto integral cumprido | Abono zero. |
| INSS, SUPRIME | Nenhuma | Abono zero. |
| INSS, SUPRIME | 07h–12h | Realizado 300 min, abono zero. |
| Ausência DESCONTA | Nenhuma | Abono zero, efeito pelo catálogo. |
| Atestado pendente ou rejeitado | Nenhuma | Zero cobertura de folha por essa ausência. |
| Folga, previsto zero | Nenhuma | Abono zero. |
| Ata legada sem efeito registrado | Batidas históricas | Preservar foto e usar a relavra existente quando autorizada. |

Fontes da matriz: `app/ponto/services/dia_pago.py:410-437`, `:440-495`, `app/ponto/catalogo/ausencias.py:89-94`, `app/ponto/turnos.py:2599-2609`.

**Arquivos da construção.** Os cinco arquivos indicados na seção 2, conferência do contrato em `app/folha/porta_export.py:128-150` e testes existentes `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:46`, `app/ponto/tests/test_retrato_exportada.py:43`.

**Pronto.** Bateria pela regra, DIFF por dia e rubrica nas abertas, foto guardada preservada. Alteração efetiva do TXT **[nao verificado]**. `app/docs/LEIS.md:127`, `:159`.

**Perguntas de lei — 0. Juízes novos — 0.** O efeito já tem autoridade escrita. `app/ponto/catalogo/ausencias.py:293-310`, `app/docs/BACKLOG.md:2311`.

### Dossiê 2 — VINCULO-DE-HOJE-FORA-DO-CENSO

**Já faz?** A autoridade do vínculo por dia existe. O drawer condiciona a renderização do período à escala ativa atual, escondendo dias de vínculos históricos válidos. `app/escala/alimentacao.py:240-299`, `app/colaboradores/services/drawer.py:28-30`, `:100-127`.

A obra cabe na **fatia medida do drawer**. O impacto dos demais sítios mencionados no BACKLOG permanece [nao verificado]. `app/docs/BACKLOG.md:1941`, `x_4_medidas_d3.txt:7-23`.

**Censo fechado da fatia**

| Responsabilidade | Sítio |
|---|---|
| Entrada HTTP | `app/colaboradores/urls.py:86`, `app/colaboradores/views.py:3105-3110` |
| Seleção atual e montagem do contexto | `app/colaboradores/services/drawer.py:28-39`, `:61-68`, `:100-127`, `:143-165` |
| Autoridade existente | `app/escala/alimentacao.py:280-299`, `:346-370` |
| Consumidor do calendário | `app/colaboradores/services/calendario.py:350-360`, `:431-470` |
| Seleção diária | `app/ponto/precedencia.py:316-349` |
| Escritores das fontes | `app/colaboradores/services/vinculo.py:608`, `:854`, `app/ponto/portas/celula.py:346-352` |
| Renderização | `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7`, `:31-39` |

O escritor da projeção é o próprio `contexto_drawer`, que entrega seu contexto à view. `app/colaboradores/services/drawer.py:143-165`, `app/colaboradores/views.py:3110`.

**Leis herdadas.** L-002, L-021, L-099, L-110 e O69. A autoridade é o vínculo do dia e a geradora da célula. `app/docs/LEIS.md:60`, `:72`, `:124`, `:138`, `app/docs/BACKLOG.md:1552`.

**Contrato de entrada.** Colaborador, janela da empresa, data de referência, vínculos que cobrem cada dia e célula geradora. A consulta em lote existente entrega os vínculos diários. `app/escala/alimentacao.py:213-223`, `:346-370`.

**Matriz de casos pela regra**

| Cadastro | Batidas | Resposta esperada |
|---|---|---|
| 12x36 vigente, previsto 07h–19h | E07/S19 | Dia visível pelo vínculo vigente. |
| Vínculo encerrado hoje, válido durante D | E07/S19 em D | D histórico visível pelo vínculo de D. |
| Mesmo vínculo histórico válido | Nenhuma | D visível, estado pela autoridade existente. |
| Vínculo inativo sem fim declarado e sem geradora válida | Nenhuma | Ausência de vínculo válido, lista de cadastro. |
| Vínculo novo ativo e geradora histórica válida em D | E07/S19 em D | Geradora histórica selecionada em D. |
| Geradora fora da vigência declarada | Nenhuma | Autoridade retorna ausência de vínculo válido. |

Fonte da matriz: `app/escala/alimentacao.py:240-299`, `app/ponto/precedencia.py:316-349`.

**Arquivos da construção.** `app/colaboradores/services/drawer.py:100-127` e `app/colaboradores/tests/test_drawer_caracterizacao.py:63-86`.

**Perguntas de lei — 0. Juízes novos — 0.** A cura usa o seletor diário existente. `app/escala/alimentacao.py:346-370`.

---

**Decisão de despacho:** liberar **ABONO-LE-O-CATALOGO** para a vaga disponível. Manter **VINCULO-DE-HOJE-FORA-DO-CENSO**, na fatia do drawer, como próxima obra independente.

Leitura realizada sem alteração de arquivos. Hash Git da cópia [nao verificado].

_4809 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
