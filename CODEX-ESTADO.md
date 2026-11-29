# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 19:23** · publicado em **29/11/2026 19:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 19:23 · sessao 823cf7a1a341 · CUSTO-DE-COORDENACAO · leitura · origem=Code

## Item (3) — CLEAR

**Hoje.** O Stop recebe `transcript_path` e chama o orçamento depois da prova do RELATO e do B4. O PreToolUse entra por `disjuntor.py pretool`, lê o payload e, numa chamada comum como `Read`, passa pelo retorno rápido de `_pretool`. Esse caminho explica por que um turno longo fica sem atualizar a medida. O anexo informa última medida às 17:10, compacts às 17:10 e 19:12 e zero disparos em 18 h. `.claude/settings.json:3`, `.claude/settings.json:62`, `bin/hook_stop_fila1.py:1642`, `bin/hook_stop_fila1.py:1684`, `bin/disjuntor.py:2446`, `bin/disjuntor.py:2512`, `b3_solta_e_clear_2911_1915.txt:1` (anexo fornecido).

**Medida e estado.** O avaliador lê a cauda de 4 MiB do JSONL e soma `input_tokens`, `cache_read_input_tokens` e `cache_creation_input_tokens` do último turno principal do assistente. O C1-PISO dispara em `tokens >= (piso + 200000) // 2`, com o piso do primeiro turno após o compact mais recente. Piso ausente ou ≥ 200 mil desliga o C1. Percentual, horas e marcos de deploy são medidas de painel. O Stop grava `ultima_medida` em `logs/sessao/orcamento_estado.json`, apenda os eventos em `orcamento.log` depois da gravação e chama o escritor de `pisos.log`. O `SessionStart` de clear ou compact grava `ultimo_clear.json`. `bin/orcamento_contexto.py:114`, `bin/orcamento_contexto.py:223`, `bin/orcamento_contexto.py:250`, `bin/orcamento_contexto.py:290`, `bin/orcamento_contexto.py:346`, `bin/hook_stop_fila1.py:915`, `bin/hook_stop_fila1.py:1089`, `bin/hook_stop_fila1.py:1269`, `.claude/settings.json:34`, `bin/marco_de_clear.py:55`.

**Ponto seguro.** O Stop registra `PENDENTE` enquanto houver espera provada, `PAREI` comum, suite/régua/push, agente de fundo sem entrega ou DIFF/apply. Em borda livre grava um `DISPARO` por ciclo. O handoff novo testemunha o fim do marco. O par handoff + `PAREI: ! CLEAR` passa novamente pela guarda e vale por 10 min. Marco novo encerra o ciclo e rearma. Sem operador, o caminho atual pede `AVISO`. A guarda de DIFF/apply tenta `flock` compartilhado sem espera em `logs/sombra.lock`, cuja trava exclusiva é tomada por `trancar_sombra`. `bin/hook_stop_fila1.py:1138`, `bin/hook_stop_fila1.py:1243`, `bin/hook_stop_fila1.py:1287`, `bin/hook_stop_fila1.py:1342`, `bin/hook_stop_fila1.py:1396`, `bin/hook_stop_fila1.py:1409`, `bin/orcamento_contexto.py:56`, `bin/disjuntor.py:415`, `bin/sombra_trava.sh:21`.

**Desenho do diff.** Chamadas admitidas da sessão principal entregam o recado em `additionalContext`, sem decisão de permissão pelo orçamento. A escolha é medir a cada 15 s por transcript enquanto o ciclo estiver estável, com uma tentativa sem espera na trava do orçamento. A queda da trava da sombra permite reexaminar imediatamente um pendente de DIFF sem reler a medida. O throttle importa porque, além da cauda, o avaliador percorre o histórico de deploy e a obtenção do piso pode ler o JSONL inteiro. No ramo que tenta armar, reservei o topo ocupado e limitei o `ps` a 250 ms. O recado remete ao handoff e ao Stop já existentes. `bin/disjuntor.py:2512`, `bin/hook_stop_fila1.py:436`, `bin/hook_stop_fila1.py:516`, `bin/hook_stop_fila1.py:1151`, `bin/hook_stop_fila1.py:1409`, `bin/orcamento_contexto.py:192`, `bin/orcamento_contexto.py:265`, `bin/orcamento_contexto.py:346`.

### Diff unificado

`git apply --check` retornou 0 sobre os arquivos da cópia. Os dois Python compilaram em memória e o diff acrescenta zero linhas `except`. `bin/disjuntor.py:2512`, `bin/hook_stop_fila1.py:1151`, `bin/hook_stop_fila1.py:1457`.

```diff
diff --git a/bin/disjuntor.py b/bin/disjuntor.py
--- a/bin/disjuntor.py
+++ b/bin/disjuntor.py
@@ -2514,2 +2514,3 @@
     cru, payload, lida = '', None, {}          # `lida`: a fila 1 desta chamada, UMA leitura (Codex ver2 #8)
+    medindo_clear = False
     try:
@@ -2532,3 +2533,16 @@
             relato_negacao(neg, payload, agora)
+        else:
+            tp = payload.get('transcript_path')
+            if isinstance(tp, str) and tp and not payload.get('agent_id'):
+                medindo_clear = True
+                from hook_stop_fila1 import _orcamento_contido
+                recado = _orcamento_contido(tp, pretool=True)
+                if recado:
+                    print(json.dumps({'hookSpecificOutput': {'hookEventName': 'PreToolUse',
+                                                             'additionalContext': 'PREPARA-CLEAR: ' + recado[1]}},
+                                     ensure_ascii=False))
     except Exception as e:                     # noqa: BLE001 -- FALHA ABERTO, salvo no ramo B3 e no CENSO
+        if medindo_clear:
+            trilha('FALHA', 'orcamento pretool (%s: %s)' % (e.__class__.__name__, e))
+            return 0
         try:
diff --git a/bin/hook_stop_fila1.py b/bin/hook_stop_fila1.py
--- a/bin/hook_stop_fila1.py
+++ b/bin/hook_stop_fila1.py
@@ -435,3 +435,3 @@
 
-def _tem_trabalho_em_curso():
+def _tem_trabalho_em_curso(timeout=10, indisponivel=False):
     """Ha suite, regua ou push RODANDO agora? -> bool [nao verificado]
@@ -443,3 +443,3 @@
 
-    FALHA PARA O LADO DE "NAO HA": se nao consigo olhar, respondo False (o ORCAMENTO entao nao adia o gatilho).
+    Se nao consigo olhar, respondo `indisponivel` (True no PreToolUse).
     """
@@ -447,5 +447,8 @@
     try:
-        _ps = subprocess.run(['ps', '-eo', 'args'], capture_output=True, text=True, timeout=10).stdout
+        _ps = subprocess.run(['ps', '-eo', 'args'], capture_output=True, text=True, timeout=timeout)
     except Exception:                                       # noqa: BLE001 -- nao pude olhar: conta
-        return False
+        return indisponivel
+    if _ps.returncode and indisponivel:
+        return True
+    _ps = _ps.stdout
     for _ln in _ps.splitlines():
@@ -916,2 +919,4 @@
 ORC_TRILHA = os.path.join(RAIZ, 'logs', 'sessao', 'orcamento.log')
+_ORC_PRETOOL_S = 15
+_DIFF_CLEAR = 'DIFF/apply em curso (logs/sombra.lock tomada)'
 _CLEAR_FORMA = 'PAREI: ! CLEAR'
@@ -1143,3 +1148,3 @@
     if DJ.diff_apply_em_curso(RAIZ):
-        return 'DIFF/apply em curso (logs/sombra.lock tomada)'
+        return _DIFF_CLEAR
     ags = DJ.agentes_sem_entrega(transcript_path) if transcript_path else None
@@ -1150,3 +1155,3 @@
 
-def _orcamento(transcript_path, backlog=None):
+def _orcamento(transcript_path, backlog=None, *, pretool=False):
     """-> None (segue o caminho de hoje) | ('libera', motivo) | ('siga', recado).
@@ -1161,2 +1166,4 @@
     if os.environ.get('ORCAMENTO_CONTEXTO') == '0':
+        if pretool:
+            return None
         # o CORTE vem antes da trava (achado 3 da volta 3): desligado nao depende de conseguir a vez. A trilha do
@@ -1176,3 +1183,3 @@
     try:
-        for _ in range(10):
+        for _ in range(1 if pretool else 10):
             try:
@@ -1181,2 +1188,4 @@
             except BlockingIOError:
+                if pretool:
+                    return None
                 time.sleep(0.1)
@@ -1185,3 +1194,3 @@
             return None
-        return _orcamento_travado(transcript_path, backlog)
+        return _orcamento_travado(transcript_path, backlog, pretool=pretool)
     finally:
@@ -1211,3 +1220,3 @@
 
-def _orcamento_travado(transcript_path, backlog=None):
+def _orcamento_travado(transcript_path, backlog=None, *, pretool=False):
     import time
@@ -1216,3 +1225,3 @@
     del _ORC_EVENTOS[:]
-    agora = time.time()                                     # a BORDA: o relogio do Stop, passado ao avaliador
+    agora = time.time()                                     # a borda da medida, sob a trava
     janela = OC.EXPIRA_CLEAR_MIN * 60
@@ -1268,9 +1277,18 @@
             est['aviso_desde'] = _av
-    # C1-PISO: o 1o Stop de cada ciclo (marco de clear ou compact novo) REGISTRA o piso antes de avaliar, entao o
-    # gatilho deste ciclo ja nasce acima dele. Uma vez por ciclo, com ou sem medida (o 2o Stop nao e o 1o).
-    # So no Stop que VIU o marco novo (piso_pendente): o estado que ja estava no ciclo ao instalar nao registra o
-    # meio do ciclo como piso.
+    medir = True
+    if pretool and est.get('pretool_transcript') == transcript_path and not _ORC_EVENTOS:
+        ultima = est.get('ultima_medida')
+        hora = ultima.get('hora') if isinstance(ultima, dict) else None
+        if isinstance(hora, (int, float)) and 0 <= agora - hora < _ORC_PRETOOL_S:
+            if not (est.get('pendente') and est.get('pendente_diff')):
+                return None
+            import disjuntor as DJ
+            if DJ.diff_apply_em_curso(RAIZ):
+                return None
+            medir = False                   # a trava da sombra caiu: reexamina o pendente sem medir de novo
+    # C1-PISO: a primeira borda capaz de medir o piso do ciclo registra-o antes de avaliar.
+    # A pendencia so nasce ao ver um marco novo, nunca ao instalar no meio do ciclo.
     if marco and est.get('piso_pendente'):
         # o PISO e o 1o TURNO do assistente depois do marco (definicao Ronald 23:4x), nao este Stop. A pendencia so
-        # se consome quando MEDIU (P18): Stop sem o 1o turno ainda (ou sem usage) espera o Stop seguinte
+        # se consome quando MEDIU (P18): sem o 1o turno ou sem usage, espera a proxima borda
         _tk = OC.piso_do_ciclo(transcript_path, marco['origem'])
@@ -1280,6 +1298,15 @@
             _orc_evento('PISO', '%s %d tokens no 1o turno do ciclo' % (marco['origem'], _tk))
-    gatilho, motivo, med = OC.avaliar(RAIZ, transcript_path, agora, marco=marco)
-    est['ultima_medida'] = dict(med.get('contexto') or {}, hora=agora, base=med.get('base'),
-                                base_epoch=med.get('base_epoch'), gatilho=med.get('gatilho'),
-                                gatilho_motivo=med.get('gatilho_motivo'))
+    gatilho, motivo = False, ''
+    if medir:
+        gatilho, motivo, med = OC.avaliar(RAIZ, transcript_path, agora, marco=marco)
+        est['ultima_medida'] = dict(med.get('contexto') or {}, hora=agora, base=med.get('base'),
+                                    base_epoch=med.get('base_epoch'), gatilho=med.get('gatilho'),
+                                    gatilho_motivo=med.get('gatilho_motivo'))
+    if pretool:
+        est['pretool_transcript'] = transcript_path
+        if est.get('disparo') or (est.get('piso_pendente') and (marco or {}).get('origem') == 'compact'):
+            _orc_salva(est)
+            return None
+        return _prepara_clear(est, transcript_path, backlog, agora, gatilho, motivo, None, pretool=True)
+    est.pop('pretool_transcript', None)
     linha = _linha_do_topo() or ''
@@ -1408,3 +1435,7 @@
         return None
-    # PENDENTE SOBREVIVE ate o 1o Stop sem produtor (achado 3 do Codex): o gatilho registrado durante a espera
+    return _prepara_clear(est, transcript_path, backlog, agora, gatilho, motivo, fora)
+
+
+def _prepara_clear(est, transcript_path, backlog, agora, gatilho, motivo, fora, *, pretool=False):
+    # PENDENTE SOBREVIVE ate a primeira borda livre: o gatilho registrado durante a espera
     # entra quando a espera acaba, mesmo que a medida de agora tenha caido abaixo do limiar.
@@ -1418,8 +1449,22 @@
     # (`_tem_trabalho_em_curso`; achado 4 do Codex). Libera ou segue como hoje e
-    # registra PENDENTE; o PREPARA-CLEAR entra no 1o Stop em que nenhum vale.
-    _declarou, _sem, _lin = _esperando_uma_vez()
-    _quem = ('ESPERANDO com prova' if (_declarou and not _sem) else
-             'PAREI comum' if _relato_parou(_texto_do(backlog)) else
-             'suite/regua/push em curso' if _tem_trabalho_em_curso() else [nao verificado]
-             _guarda_clear(transcript_path))
+    # registra PENDENTE; o PREPARA-CLEAR entra na primeira borda livre.
+    if pretool:
+        import disjuntor as DJ
+        _quem = _guarda_clear(transcript_path)
+        if not _quem:
+            topo = _topo()
+            if (topo is None or topo[0]
+                    or (topo[1] and topo[1][0].startswith(('ESPERANDO:', 'PAREI:', 'lei:', '!:')))):
+                _quem = 'topo reservado ou ilegivel'  # nao consome a prova de mtime que cabe ao Stop
+            elif _tem_trabalho_em_curso(timeout=0.25, indisponivel=True):
+                _quem = 'suite/regua/push em curso ou sem prova de ociosidade' [nao verificado]
+            elif DJ.diff_apply_em_curso(RAIZ):
+                _quem = _DIFF_CLEAR
+        est['pendente_diff'] = _quem == _DIFF_CLEAR
+    else:
+        _declarou, _sem, _lin = _esperando_uma_vez()
+        _quem = ('ESPERANDO com prova' if (_declarou and not _sem) else
+                 'PAREI comum' if _relato_parou(_texto_do(backlog)) else
+                 'suite/regua/push em curso' if _tem_trabalho_em_curso() else [nao verificado]
+                 _guarda_clear(transcript_path))
     if _quem:
@@ -1427,3 +1472,3 @@
             est['pendente'] = motivo
-            _orc_evento('PENDENTE', '%s; o gatilho espera o 1o Stop sem ele (%s)' % (_quem, motivo))
+            _orc_evento('PENDENTE', '%s; o gatilho espera uma borda livre (%s)' % (_quem, motivo))
         _orc_salva(est)
@@ -1434,3 +1479,7 @@
     est.pop('pendente', None)
+    est.pop('pendente_diff', None)
     _orc_evento('DISPARO', motivo)
+    if pretool:
+        import orcamento_contexto as OC
+        fora = OC.janela_ausente(transcript_path, agora, hora_local=_hora_do_selo())
     if fora:
@@ -1456,6 +1505,6 @@
 
-def _orcamento_contido(transcript_path, backlog=None):
+def _orcamento_contido(transcript_path, backlog=None, *, pretool=False):
     """O ORCAMENTO nunca derruba nem abre a porta por bug proprio: excecao -> trilha + caminho de hoje."""
     try:
-        return _orcamento(transcript_path, backlog)
+        return _orcamento(transcript_path, backlog, pretool=pretool)
     except Exception as e:                                  # noqa: BLE001
@@ -1465,2 +1514,4 @@
         _orc_trilha('FALHA', 'orcamento falhou (%s: %s); caminho de hoje (AVISO)' % (e.__class__.__name__, e))
+        if pretool:
+            return None
         # P14 (volta FINAL): o `PAREI: ! CLEAR` nao e PAREI generico (`_relato_parou` o exclui), entao com o orcamento
```

### Selo proposto — `bin/tests/test_clear_sem_stop.sh`

**RED e mutante.** Em memória, a base e o mutante `recado = None` no lugar de `recado = _orcamento_contido(tp, pretool=True)` falharam por falta de medida. O diff mediu 150 mil, segurou `PENDENTE` com a trava simulada, disparou uma vez ao soltá-la e adiou o `PAREI` no Stop com a trava novamente tomada. O selo abaixo passou na checagem de sintaxe. A execução dele com `flock` real ficou [nao verificado]. `bin/disjuntor.py:2512`, `bin/hook_stop_fila1.py:1358`, `bin/hook_stop_fila1.py:1409`, `bin/tests/test_disjuntor.sh:218`.

```bash
#!/usr/bin/env bash
set -euo pipefail
python3 -B - "${1:-$(cd "$(dirname "$0")/../.." && pwd)}" <<'PY'
import datetime, fcntl, json, os, pathlib, subprocess, sys, tempfile, time

hook = pathlib.Path(sys.argv[1]).resolve() / 'bin' / 'disjuntor.py'
with tempfile.TemporaryDirectory() as tmp:
    raiz = pathlib.Path(tmp)
    sessao = raiz / 'logs/sessao'
    docs = raiz / 'app/docs'
    sessao.mkdir(parents=True)
    docs.mkdir(parents=True)
    relato = docs / 'RELATO.md'
    relato.write_text('# RELATO\n\nTopo neutro\n')
    ps = raiz / 'ps'
    ps.write_text('#!/bin/sh\nexit 0\n')
    ps.chmod(0o700)
    env = dict(os.environ, PATH=f"{raiz}:{os.environ['PATH']}", HOOK_STOP_RAIZ=tmp,
               HOOK_STOP_HORA_LOCAL='12', ORCAMENTO_CONTEXTO='1')
    (sessao / 'ultimo_clear.json').write_text(json.dumps(
        dict(hora=time.time(), origem='compact', session_id='selo')))
    fala = datetime.datetime.now(datetime.timezone.utc).isoformat()
    tp = raiz / 'principal.jsonl'
    linhas = [dict(type='system', subtype='compact_boundary')]
    for tokens in (100_000, 150_000):
        linhas.append(dict(type='assistant', message=dict(model='claude-opus-5-5',
                                                           usage=dict(input_tokens=tokens))))
    linhas.append(dict(type='user', timestamp=fala, message=dict(content='aval de selo')))
    tp.write_text(''.join(json.dumps(e) + '\n' for e in linhas))
    payload = json.dumps(dict(tool_name='Read', tool_input=dict(file_path=str(relato)),
                              session_id='selo', transcript_path=str(tp)))
    estado = sessao / 'orcamento_estado.json'

    def pretool():
        r = subprocess.run([sys.executable, '-B', str(hook), 'pretool'], input=payload,
                           env=env, text=True, capture_output=True, check=True)
        return json.loads(r.stdout or '{}').get('hookSpecificOutput', {})

    with (raiz / 'logs/sombra.lock').open('w') as trava:
        fcntl.flock(trava, fcntl.LOCK_EX | fcntl.LOCK_NB)
        assert pretool() == {}, 'CLEAR_SEM_STOP: recado ou deny durante DIFF'
        est = json.loads(estado.read_text()) if estado.exists() else {}
        medida = est.get('ultima_medida', {})
        assert medida.get('tokens') == 150_000, 'CLEAR_SEM_STOP: sem medida PreToolUse'
        assert medida['gatilho'] == 150_000 and est.get('pendente') and not est.get('disparo')
    out = pretool()
    assert 'PREPARA-CLEAR' in out.get('additionalContext', '') and 'permissionDecision' not in out
    assert json.loads(estado.read_text()).get('disparo') and pretool() == {}
    assert 'PAREI:' not in relato.read_text() and not (docs / 'HANDOFF-SESSAO.md').exists()
    trilha = (sessao / 'orcamento.log').read_text()
    assert trilha.count(' DISPARO ') == 1 and ' CLEAR-LIBERA ' not in trilha
PY
```

### Leitores e limite da prova

- **Estado direto.** O Stop relê JSON e marco sob a trava. `gerar_estado.py` chama `orcamento_contexto.ler` para o painel e `disjuntor.ler` para a última medida, pisos e eventos `ATENDIDO`/`CLEAR-NOITE`. `bin/hook_stop_fila1.py:1174`, `bin/hook_stop_fila1.py:1219`, `bin/gerar_estado.py:288`, `bin/orcamento_contexto.py:377`, `bin/disjuntor.py:2588`, `bin/disjuntor.py:2640`.
- **Handoff e tmux.** O handoff lê o topo do RELATO e a trava da sombra. O `keepalive.sh` lê o painel. O registro do vigia tmux o marca congelado. O registro do `clear_auto` descreve consumo do topo `PAREI: ! CLEAR` com a sessão parada e relata uma execução com jobs destacados. `bin/handoff_sessao.sh:94`, `bin/handoff_sessao.sh:267`, `bin/keepalive.sh:5`, `app/docs/CORTES.json:2398`, `app/docs/PROMPTS.md:3275`, `app/docs/RELATO.md:47`.
- **Limite importante.** Com um `PAREI ! CLEAR` já no topo e a mesma guarda ainda ativa, o Stop manda retirar a linha uma vez. Na repetição, devolve ao fluxo comum. A proteção ponta a ponta nesse caso depende da guarda do executor externo. `bin/hook_stop_fila1.py:1358`, `bin/hook_stop_fila1.py:1693`, `bin/hook_stop_fila1.py:1719`, `app/docs/PROMPTS.md:3275`.

**[nao verificado]** SHA por metadados Git dessa cópia, custo em produção, entrega de `additionalContext` pelo harness, execução do selo de host e rechecagem de DIFF/apply pelo `clear_auto` no instante do `/clear`.

## 29/11 19:21 · sessao 1cf5d9dfd28d · E4C-F8 · leitura · origem=Code

## 1. Mapa — E4C-F8

**3 de 9 unidades já leem o instante da resposta pelo ato: U3, U7 e U8. U6 migrou o juiz, mas seu pré-filtro ainda lê a coluna. O saldo de migração está em U1, U2 e U6.** U4 conserva a via. U5 e U9 já usam o texto corrente exigido pelo corte. `app/ponto/services/cartorio.py:1690`, `app/colaboradores/services/ficha.py:169`, `app/folha/previa.py:139`, `app/colaboradores/services/calendario.py:498`, `app/chamados/juizes.py:1679`, `app/docs/CORTES.md:587`.

| Unidade | Leitura hoje | Quem chama ou consome |
|---|---|---|
| **U1** `procedencia` | Validação e materialização, ambas por autor e instante da coluna. Falta a validação pelo ato. `app/ponto/services/procedencia_batida.py:69` | Calendário, espelho e PDF. `app/colaboradores/services/calendario.py:651`, `app/ponto/services/espelho.py:770`, `app/relatorios/pdf_espelho.py:956` |
| **U2** `fila_flip_recusas` | Via, motivo técnico e corte de dias pela coluna de validação. Falta o instante vigente de validação. `app/ponto/services/flip_auto.py:126` | `fila_flip` → `avaliar_fila` → tela e cron. O cron com `--apply` chega a `flip_tipo`. `app/ponto/services/flip_auto.py:148`, `app/ponto/services/flip_auto.py:268`, `app/ponto/views.py:3510`, `app/config/crons.py:707`, `app/ponto/management/commands/flip_automatico.py:68` |
| **U3** `_tem_resposta_do_colab` | C21 sobre `DecisaoPergunta.composta`, já migrada. `app/ponto/services/cartorio.py:1690` | Isenção no laço e no dedup C8. `app/ponto/services/cartorio.py:1703`, `app/ponto/services/cartorio.py:1720` |
| **U4** FIO-DUP | `via_resolucao == duplicata`, exceção A06. `app/ponto/services/cartorio.py:1705`, `app/docs/BACKLOG.md:2415` | Cartório → `transicionar_com_pauta` → `reconciliar`. `app/ponto/services/cartorio.py:1706`, `app/chamados/services/fecho_runtime.py:146` |
| **U5** `fechar_o_fio_do_dia` | `q_vivas` seleciona, C6 confirma sob trava. SILÊNCIO usa texto corrente e instante do carimbo do mesmo ato. `app/ponto/services/veredito_celula.py:180`, `app/ponto/services/veredito_celula.py:189`, `app/ponto/services/veredito_celula.py:200` | Veredito, declaração do dia e validação. `app/ponto/services/veredito_celula.py:352`, `app/ponto/services/declarar_dia.py:206`, `app/chamados/services/validacao.py:577` |
| **U6** `contexto_calendario` | C21 em SQL lê as duas colunas. C6 lê o ato com `agora`. Falta julgar a **resposta** no mesmo horizonte antes de bloquear Resolver dia. `app/colaboradores/services/calendario.py:498`, `app/colaboradores/services/calendario.py:774`, `app/chamados/juizes.py:1486`, `app/chamados/juizes.py:1502`, `app/chamados/juizes.py:1679` | Tela, drawer, relatório de furos, ponto e carga da tarefa. `app/colaboradores/views.py:2018`, `app/colaboradores/services/drawer.py:123`, `app/relatorios/furos.py:164`, `app/ponto/views.py:3624`, `app/chamados/services/tarefa_do_dia.py:758` |
| **U7** `ficha_do_colab` | Sem veredito e sem resposta pela composta. Entrega contagens e ações. `app/colaboradores/services/ficha.py:166`, `app/colaboradores/services/ficha.py:192`, `app/chamados/models.py:2024` | Cabeçalho e ficha do copiloto. `app/colaboradores/services/ficha.py:271`, `app/colaboradores/services/ficha.py:277` |
| **U8** `_material` | C21 pela composta, com decisões pré-carregadas. Entrega rótulo de material da prévia. `app/folha/previa.py:64`, `app/folha/previa.py:139` | `montar_previa` e tela da folha. `app/folha/previa.py:95`, `app/folha/views.py:740` |
| **U9** `dia_do_colab` | Texto corrente no JSON e C6 em `ainda_viva`. `app/ponto/services/dia_do_colab.py:64` | Ficha do copiloto e API de mensageria. `app/colaboradores/services/ficha.py:282`, `app/api/views_mensageria.py:1979` |

**Pousos registrados na cópia.** E3-R3 `f8ee770a5`, F1 B1 `3adf703e3`, F1 B2a `4eb10f99f`, F2 P2 `8ae23ad62`, F5-INSTANTE `eb3611186`. Para a base recente, constam FDS `2ec3775a5`, AUSÊNCIA `e62b7091c` e pouso da RAIZ a partir de `66008373a`. A cópia é um `git archive`; `git log`, confirmação do SHA informado e ancestralidade [nao verificado]. `app/docs/BACKLOG.md:772`, `app/docs/CORTES.md:569`, `app/docs/RELATO.md:3047`, `app/docs/BACKLOG.md:2698`, `app/docs/BACKLOG.md:2272`, `app/docs/BACKLOG.md:2237`, `app/docs/BACKLOG.md:847`, `app/docs/RELATO.md:16576`, `CLAUDE.md:381`.

**Sonda, sem rodar.** `bin/sonda_leitura.sh --sombra <sonda_f8.py>`. Medir U1 por batida retornada por `procedencia`, U2 por linha e batida distinta em `fila_flip_recusas(30)`, U6 por colab-dia em `resolver_dia_oferecido_nas_datas` e pela saída de `tarefa_do_dia`. Comparar texto e instantes pelos vigias existentes. Para o caminho completo do flip, o comando existente é `cd app && python manage.py flip_automatico --dias 30`, sem `--apply`. `bin/sonda_leitura.sh:55`, `app/ponto/services/procedencia_batida.py:54`, `app/ponto/services/flip_auto.py:116`, `app/colaboradores/services/calendario.py:125`, `app/chamados/services/tarefa_do_dia.py:764`, `app/chamados/services/vigia_texto_resposta.py:11`, `app/chamados/services/vigia_ato_x_coluna.py:12`, `app/ponto/management/commands/flip_automatico.py:14`, `app/ponto/management/commands/flip_automatico.py:51`.

## 2. Censo de leitura e escrita

Os leitores e chamadores das nove unidades estão na tabela acima. Abaixo estão as portas dos campos que entram nesses caminhos. `app/core/portas.py:388`, `app/core/censo_escritas.py:67`.

| Campo | Escritores e autoridades lidas |
|---|---|
| **R** `resposta_colab`, `respondida_em` | Nascimento assinado e carimbo. Resposta humana, automática e pela trilha. Limpeza por reabertura, ressuscitação e L-130. A composta lê instante do ato e texto corrente. C6 e C21 recebem essa leitura nos pontos migrados. `app/chamados/models.py:3322`, `app/chamados/models.py:3481`, `app/chamados/services/disputa_emissao.py:1532`, `app/chamados/services/disputa_emissao.py:1665`, `app/chamados/services/disputa_emissao.py:1762`, `app/chamados/services/disputa_emissao.py:1798`, `app/chamados/models.py:1730`, `app/chamados/services/validacao.py:489`, `app/chamados/models.py:4660` |
| **V** `validada_em`, `validada_por` | Validação e carimbo. Limpam V a resposta humana, reabertura, ressuscitação, L-130 e as duas devoluções. U1/U2 ainda leem a coluna. `leitura` entrega o instante, e a face SQL entrega presença. O autor está na linha real ou na síntese do passivo. A face pública atual não o retorna. `app/chamados/services/validacao.py:164`, `app/chamados/models.py:3487`, `app/chamados/services/disputa_emissao.py:1544`, `app/chamados/services/disputa_emissao.py:1665`, `app/chamados/models.py:1730`, `app/chamados/services/validacao.py:310`, `app/chamados/services/validacao.py:388`, `app/chamados/services/validacao.py:489`, `app/chamados/models.py:3727`, `app/chamados/models.py:4521`, `app/chamados/models.py:4573` |
| **C** `materializada_em`, `materializada_por` e **via** | Carimbo e descarimbo, individual e em lote. Via também tem as portas de fato no espelho e relavra. U1 lê C, U5 usa o instante recém-carimbado, U2/U4 leem via. `app/chamados/models.py:3386`, `app/chamados/models.py:3541`, `app/chamados/models.py:3587`, `app/chamados/models.py:3673`, `app/chamados/models.py:3684`, `app/chamados/services/relavra_via.py:125` |
| **`recusa_motivo`** | Cinco origens: escape na resposta humana, pendência técnica, `_carimbar_recusa`, duplicata e recusa do admin. `carimbar_identidade` também persiste o motivo recebido da porta. U2 lê a recusa técnica que identifica a batida vizinha. `app/chamados/services/disputa_emissao.py:1561`, `app/chamados/services/materializacao.py:1482`, `app/chamados/services/materializacao.py:1800`, `app/chamados/services/fio.py:1755`, `app/chamados/services/validacao.py:1016`, `app/chamados/models.py:3570`, `app/ponto/services/flip_auto.py:132` |
| **Ato** `ato`, `ato_em`, `ato_por`, `ato_texto`, `ato_motivo` | Inserção só por `DecisaoPergunta.registrar`. U5 fornece SILÊNCIO pela porta do carimbo. A redução lê a sequência e conserva o passivo. Há outro produtor de SILÊNCIO em `DisputaSupervisao.fechar`, fora de U5, que hoje tira o texto de `leitura`. `app/chamados/models.py:4347`, `app/chamados/models.py:4788`, `app/chamados/models.py:4827`, `app/chamados/models.py:4548`, `app/chamados/models.py:2182`, `app/ponto/services/veredito_celula.py:200` |

## 3. Leis herdadas

- **L-130 e juiz único.** C21 exige instante e texto após trim. C6 decide vitalidade. A célula fornece a lâmpada. Uma porta grava o ato, com RED e mutante antes da cura. `app/docs/LEIS.md:65`, `app/docs/LEIS.md:95`, `app/docs/LEIS.md:151`, `app/core/juizes.py:298`, `app/core/juizes.py:313`, `CLAUDE.md:20`, `CLAUDE.md:28`, `CLAUDE.md:182`.
- **Dois cortes F8.** Validação legada sobrevive a resposta sintética posterior. Leitores e SILÊNCIO usam o texto corrente da pergunta. A via de identidade e a recusa técnica têm exceções declaradas. [CORTES.md:565](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/docs/CORTES.md:565) [CORTES.md:587](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/docs/CORTES.md:587) `app/docs/BACKLOG.md:2415`, `app/docs/BACKLOG.md:2417`.
- **Efeito de folha.** U2 alimenta a porta que pode alterar tipo de batida e recomputar turnos. Valem a guarda de competência, a medida do efeito e a proteção do gravado exportado. `app/ponto/services/flip_batida.py:37`, `app/ponto/services/flip_batida.py:46`, `app/ponto/services/flip_batida.py:55`, `app/docs/LEIS.md:112`, `app/docs/LEIS.md:125`, `CLAUDE.md:35`.

## 4. Contrato de entrada

**Fonte e unidade.** Uma pergunta com sequência ordenada por `ato_em, pk`, mais R/V sem linha correspondente. U1 conta batidas fora do relógio, com ou sem pergunta de origem. U2 seleciona recusas de paridade no corte inclusivo de dias e só emite candidato quando encontra a batida vizinha. U6 conta colab-dia na janela solicitada, com `agora` da borda. U5 seleciona perguntas do fato no dia do turno, exclui conversa e confirma C6 sob trava. U8 limita a prévia aos dias anteriores a hoje, dentro do vínculo, com lâmpada apagada e hora, excluído art. 62. `app/chamados/models.py:4491`, `app/chamados/models.py:4584`, `app/ponto/services/procedencia_batida.py:54`, `app/ponto/services/flip_auto.py:126`, `app/colaboradores/services/calendario.py:498`, `app/ponto/services/veredito_celula.py:178`, `app/ponto/services/veredito_celula.py:189`, `app/folha/previa.py:74`.

**Escala do anexo de 15/11.** Foram relatadas 50.042 perguntas, 8.157 textos conservados com zero divergências, 187 validações legadas com resposta posterior, seis batidas ligadas a essas perguntas e zero delas com via `paridade_recusada`. O anexo relata 40 candidatas d30 pela projeção e 12 pela leitura crua antiga. O conteúdo do motivo técnico é mascarado. O corte vigente manda conservar as 187 validações, e o código atual já aplica essa regra. `brief.md` anexo, §§3–4 [nao verificado]. `bin/sombra_regras_pessoais.py:85`, `app/docs/CORTES.md:565`, `app/chamados/models.py:4513`, `app/chamados/models.py:4569`.

## 5. Matriz RED

| Caso | Regra e asserção | Mutante que deve morrer |
|---|---|---|
| **U1 — V real, V legada e devolução** | V real fornece instante e autor da mesma linha. V legada `T1` sobrevive a R sintética `T2`. Devolução posterior faz a procedência recorrer a C. Manter o selo de uma consulta para cinco batidas. `app/chamados/models.py:4520`, `app/chamados/models.py:4588`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:112`, `app/ponto/tests/test_procedencia_batida.py:117` | Ler V da coluna, usar autor de V derrubada, limpar V por R sintética ou consultar decisões por batida. |
| **U2 — janela e vizinha** | V vigente exatamente no corte entra. V antiga ou compensada sai. Motivo técnico com vizinha existente funciona mesmo sem ato RECUSA. `app/ponto/services/flip_auto.py:126`, `app/chamados/models.py:3727`, `app/chamados/tests/test_a27_recusa_com_dono.py:81` | Filtrar V pela coluna, usar só a presença de V, trocar `>=` por `>` ou buscar motivo no ato RECUSA. |
| **U3/U7/U8 — passivo e compensação** | R legada com instante e texto conta. RECUSA ou REABERTURA posterior derruba o instante vigente mesmo com texto residual. R posterior conservada volta a contar. FIO-DUP preserva a cobrança protegida, ficha e prévia classificam pelo mesmo C21. `app/ponto/tests/test_fechar3_troca_escala_gate.py:342`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:532`, `app/chamados/models.py:4513`, `app/chamados/models.py:4590` | Ignorar o passivo, usar texto isolado ou usar instante antigo da coluna. |
| **U4 — duplicata** | Fio morto, sem resposta vigente, com via duplicata, passa pelo gate de transição. No dedup C8 sobrevive a cobrança apontada pelo juiz. `app/ponto/services/cartorio.py:1700`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:305` | Fechar pela ordem do laço ou ignorar a via. |
| **U5/U9 — corrente e histórico** | Com textos diferentes, U5 grava e U9 exibe o texto corrente. SILÊNCIO leva o instante do mesmo carimbo, uma única vez. Conversa e pergunta morta pelo C6 ficam fora do fechamento. `app/docs/CORTES.md:587`, `app/ponto/services/veredito_celula.py:178`, `app/ponto/services/veredito_celula.py:200`, `app/ponto/services/dia_do_colab.py:70`, `app/chamados/tests/test_e4c_f5_c4_red.py:728` | Copiar o texto histórico, gerar outro relógio ou gravar a partir da seleção SQL sem conferir C6. |
| **U6 — resposta no horizonte** | Pergunta viva com texto corrente e instante vigente no ato bloqueia Resolver dia mesmo sem instante na coluna. Resposta futura, compensada ou só de brancos não bloqueia. Medir 1 e N perguntas na mesma janela. `app/colaboradores/services/calendario.py:498`, `app/colaboradores/services/calendario.py:774`, `app/chamados/juizes.py:1486`, `app/colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py:51` | Manter o pré-filtro pela coluna, consultar C6 sem conferir a resposta no horizonte ou buscar decisões por pergunta. |

## 6. Padrão

**Parallel Change / Expand-Contract**, com **Single Writer Principle** na sequência e **Clock Injection** na consulta temporal do calendário. `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:19`, `app/docs/GLOSSARIO.md:20`, `app/docs/PLANO-PADROES.md:88`.

## 7. Mão única, arquivos e vez

**MÃO ÚNICA.** O saldo direto aponta para `procedencia_batida.py`, `flip_auto.py` e `calendario.py`, mais selos. Se a autoria de V exigir ampliar a leitura comum, `chamados/models.py` entra no cruzamento. A comparação de raias é por arquivo. `bin/mao_unica.py:23`, `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `CLAUDE.md:323`, `app/chamados/models.py:4573`, `app/core/tests/test_medida_turno_do_par.py:336`.

| Obras pedidas | Cruzamento registrado ou ponto a conferir |
|---|---|
| **RAMO2-HERANCA-VAO**, **FERIADO-L097-MOTOR**, **PAR-PELO-TURNO** | Motor e pareamento são vizinhos funcionais. Espelho é chamador de U1 e aparece em L097 c15 e na PAR. Conferir se entrar no diff F8. A PAR tem sua própria cadeia RAMO2-B + HERANÇA. `app/docs/BACKLOG.md:1940`, `app/docs/BACKLOG.md:2220`, `app/docs/BACKLOG.md:2230`, `app/docs/RELATO.md:16517`, `app/docs/RELATO.md:14904`, `app/ponto/services/espelho.py:770` |
| **FIM-DE-SEMANA-JA-OS-6-DO-RETRATO**, **RAZAO-DA-SOBRA** | `cartorio.py` aparece em ambas e contém U3/U4. U6 alimenta a oferta usada pela tarefa. O backlog atribui dois `FURO_PARCIAL/passivo_sem_linha` à F8. O efeito atual nesses casos [nao verificado]. `app/docs/RELATO.md:16409`, `app/docs/RELATO.md:16439`, `app/docs/BACKLOG.md:2236`, `app/chamados/services/tarefa_do_dia.py:764` |
| **DESLIGADO-PORTA-DO-CHAMADO** | Conferir `chamados/models.py` se mudar a face de autoria e `test_medida_turno_do_par.py` se mover pinos do flip. `app/docs/RELATO.md:16109`, `app/docs/RELATO.md:16111`, `app/core/tests/test_medida_turno_do_par.py:336` |
| **N-PELA-MEDIDA**, **CUSTO-DE-COORDENACAO** | Perímetro registrado de instrumento e selos. N4 é pré-requisito da vaga, junto da sequência do aval. `app/docs/BACKLOG.md:2205`, `app/docs/BACKLOG.md:2285`, `app/docs/RELATO.md:16562`, `app/docs/RELATO.md:16573` |

**Trava de abertura.** A cópia ainda tem `vagas_codex=3` e marcador `1700`. O aval anexo manda N4 primeiro, B3-SOLTA em paralelo sem arquivo em comum, publicação da `1910` com o marcador no mesmo commit e **vaga 4 exclusiva: CLASSE-D → F8 → E4C-F1-B2b**. O coletor, a guarda OS6(a) e o CENSO-F0 seguem na B2b. As vagas 1–3 seguem PRODUTO. `bin/codex_vagas.conf:1`, `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:1940`, `CLAUDE.md:436`, `CLAUDE.md:469`, `app/docs/RELATO.md:13`, `app/docs/RELATO.md:14`, `app/chamados/services/fio.py:1666`. `espinha_na_vaga_4_2911_1910.txt` anexo [nao verificado].

## 8. Perguntas de lei

**0 — abre pela lei, na vez da vaga 4.** A pergunta de validação que ainda consta na Grade-Mestra foi respondida pelo item 8 do corte. A pergunta do texto foi respondida pelo item 4 do segundo corte. Autoria de V, corte d30 e custo de consulta são desenho e prova do construtor. `app/docs/GRADE-MESTRA.md:1858`, `app/docs/CORTES.md:565`, `app/docs/CORTES.md:587`, `app/chamados/models.py:4573`, `app/ponto/services/flip_auto.py:126`, `app/ponto/tests/test_procedencia_batida.py:126`, `CLAUDE.md:469`.

**Pendências de verificação.** Uso e impacto atuais por função, execução dos REDs, diffs integrais das oito raias, `verordem` da 1910 e abertura efetiva da vaga 4 [nao verificado].

## 29/11 19:20 · sessao d456f5c0af85 · E4C-F1-B2b · leitura · origem=Code

## E4C-F1-B2b · Dossiê de leitura · Vaga 4

**A F0 está na cópia e o coletor segue desligado.** A fila da OS6 já tem decisão de lei. A abertura do construtor depende da vaga 4 e da sequência da Espinha. A cópia ainda declara `vagas_codex=3` e aponta `ORDEM-VIVA-2911-1700`. `app/docs/RELATO.md:13–15,708` · `bin/codex_vagas.conf:1` · `app/docs/BACKLOG.md:8,1940`

### 1. Mapa

- **Já pousou.** B2a `4eb10f99f`, da raia `c26d0941f`, trouxe a cerca de quatro atos. F0, da raia `f3bac95b7`, trouxe a leitura única dos dias, o coletor, `RETIDA` nas duas portas e a trilha por item. Os SHAs vêm do RELATO. `git log`, a ancestralidade e o SHA do merge da F0 estão [nao verificado]. `app/docs/RELATO.md:3047,708` · `app/chamados/services/fio.py:1562,1625,1666,1696` · `app/chamados/reconciliador.py:466,512`
- **CENSO-F0.** `coletor_de_retidas` mora em `fio.py:1666` e tem **0 referências de produção** no censo AST. `dias_das_perguntas` tem **2** chamadas na cópia, pela guarda e pelo julgador do coletor. `logs/E4C-F1-B2b/F0` é o rebrief e a revisão de 19/11. `logs/E4C-F1-B2b-F0` é o brief e censo fechados de 24/11. Os diretórios são referenciados na cópia, com conteúdo integral [nao verificado]. `app/chamados/tests/test_e4c_b2b_f0_espinha.py:600,620–640` · `app/chamados/services/fio.py:1614,1704` · `app/docs/PROMPTS.md:2634,2636` · `app/docs/RELATO.md:714–715`
- **FILA OS6-GUARDA-X-ESCRITOR (a).** O BACKLOG registra a B2b e as condições para ligar. O RELATO detalha a fila: ligar o coletor em volta do **E2**, limitar a guarda do CSF ao **K6 da data da célula** e retirar o terceiro leitor de dias. A OS6 interina recebeu aval para consultar as perguntas ligadas à célula antes da lavra, com terceiro leitor somente de leitura e selo motivado. Ele ainda não aparece na cópia. A queda da retenção do CSF no segundo ato também entrou na fila. `app/docs/BACKLOG.md:829,2313` · `app/docs/RELATO.md:13–15,16570–16575` · `app/ponto/services/cartorio.py:1016–1045`
- **Travessia e uso.** Cartório → lavra da célula → E2 em Chamados → porta de carimbo → janela da empresa → K6 em Folha. A F7 alcança também o app/API do colaborador, a validação do gestor e card/modal. A sonda histórica de 18/11 registrou **3.056/11.381** vivas em entregue e destrancada, todas na 09, e **79** respostas posteriores ao TXT em 60 dias, com um erro por falta de dia. Uso atual e impacto da OS6 na frota [nao verificado]. `app/ponto/services/cartorio.py:1020–1034` · `app/chamados/reconciliador.py:695–707` · `app/chamados/services/vigia_fio.py:833–855` · `app/api/views.py:2549–2553,2609` · `app/docs/RELATO.md:2817,13`

**Sonda proposta, sem rodar.** Em ambiente de leitura já configurado, conta candidatas do E2 e quantas a porta reteria na fotografia consultada. `app/chamados/reconciliador.py:740–794` · `app/chamados/services/fio.py:1666–1678,1696–1711` · `bin/sonda_leitura.sh:238–240`

```bash
cd app && python manage.py tenant_command shell --schema=juliani --command '
from collections import Counter
from django.db.models import Exists, OuterRef
from colaboradores.models import Colaborador
from chamados.reconciliador import qs_perguntas_absolviveis, perguntas_absolvidas_pela_celula
from chamados.services.fio import coletor_de_retidas, reter_se_vetada

donos = Colaborador.objects.filter(Exists(qs_perguntas_absolviveis(OuterRef("pk"))))
with coletor_de_retidas():
    print(Counter("retida" if reter_se_vetada(p) else "passa"
                  for c in donos.iterator() for p in perguntas_absolvidas_pela_celula(c)))
'
```

### 2. Censo de escritores e leitores

| Campo ou função | Escritores e leitores na cópia |
|---|---|
| Coletor, `RETIDA`, guarda | O coletor abre e restaura o contexto. `reter_se_vetada` é o único que anota `(pk, alvo)`. `carimbar` e `carimbar_identidade` são os dois chamadores e produtores de `RETIDA`, com zero consumidores explícitos do sentinela em produção. A guarda da cerca é chamada por `save` de existente e `descarimbar_em_lote`. Os quatro abridores estão em `app/chamados/reconciliador.py:592,1812`, `app/chamados/services/becos.py:67` e `app/chamados/services/disputa_emissao.py:2013`. `app/chamados/services/fio.py:1666–1711` · `app/chamados/models.py:3510–3513,3562–3564,3667,3866` · `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620–640` |
| Trilhas e motivo da recusa | `registrar_retencao` tem seis chamadores e zero com `alvo`. O ramo por item lê a última trilha, deduplica pelos PKs e pelo motivo e grava em `LogAuditoria`. Leitores de `recusa_do_carimbo` a conferir antes de ligar: materialização `1125,2118,2378–2384` e passivo `151`. `app/chamados/reconciliador.py:466–529,541,590,595,1815` · `app/chamados/services/becos.py:71` · `app/chamados/services/disputa_emissao.py:2017` · `app/chamados/services/materializacao.py:1125,2118,2378–2384` · `app/chamados/services/passivo_validado.py:151` |
| Dia, conversa, destino e dono | `data_evento` passa por `gravar_dia_do_fato`, chamado no nascimento e nas costuras. `conversa` é persistida no nascimento. `chamado_destino` é escrito no nascimento, reuso e reaponte, com `SET_NULL` na exclusão do destino. A guarda lê o dia corrente e o gravado, discriminados por `conversa`, e busca a empresa por `disputa.colaborador_id`. Os três nascimentos encontrados de `DisputaSupervisao` estão em `disputa_emissao.py`. `app/chamados/services/fio.py:962–995,1147–1149,1258–1264,1575–1594` · `app/chamados/models.py:3305–3325,3827–3833` · `app/chamados/services/disputa_emissao.py:601–602,1137–1138,1372–1373` |
| Carimbo, resposta e lavra | O trio `materializada_em/por/via` passa pelas portas do modelo, incluindo o descarimbo unitário e em lote. C6, E2 e a projeção do ato leem o estado. B6 grava os três **campos da lavra** por `bulk_update`, fora da guarda. O `force_insert` também fica fora por regra de nascimento. A migração histórica `0051` atualiza identidade diretamente. `app/chamados/models.py:3419–3423,3522,3574,3596,3673–3675,3684–3685,3862–3871,4660` · `app/chamados/juizes.py:914` · `app/chamados/reconciliador.py:740–794` · `app/chamados/veredito_lavrado.py:237–250` · `app/chamados/migrations/0051_decisao_pergunta.py:25–27` |

O censo de funções F0 fecha dentro do escopo do selo. Rodei também o scanner estático da casa, que atribuiu **19 sítios de escrita** a `PerguntaDisputa`. O scanner deixa casos sem atribuição, e o mapa de leitores de `data_evento` registra exceções. A exaustividade dos leitores de todos os campos e das escritas fora da guarda está [nao verificado]. `app/core/censo_escritas.py:43–56,720–743` · `app/chamados/services/fio.py:1783–1804`

### 3. Leis herdadas

- **R2 por item** nos atos de sistema fora de cerca. Na cerca, o abridor externo desfaz o ato mesmo se um receiver capturar a exceção. Portas humanas têm regra própria. `app/docs/PROMPTS.md:2493` · `app/chamados/services/fio.py:1597–1653`
- **K6** é o TXT vigente e não invalidado por empresa e competência. L-092/L-113 preservam a foto entregue e a trilha, com a recusa específica dada pelo aval da porta. L-061 manda ler a lâmpada. L-130 exige instante e texto na resposta, com os dois limpos na reabertura. `app/docs/CORTES.md:418,643` · `app/docs/LEIS.md:95,125,151,155` · `app/folha/export.py:661–696`
- **F7 vigente** é o corte de 24/11. Recusar, Conferir data e Aceitar folga barram em entregue e sem dia, para todo motivo. Entregue sai da lista do colaborador, resposta tardia vai à Pauta DP e a tela lê a própria decisão da porta. Isso substitui os ramos de 19/11 que liberavam Recusar e Conferir sem dia. `app/docs/PROMPTS.md:2870` · `app/docs/BACKLOG.md:830`
- Um juiz por pergunta, um escritor por estado, RED antes da cura, escopo literal e dossiê antes do construtor. `CLAUDE.md:17–39,180–183,455–457,467–470`

### 4. Contrato de entrada

**Fonte e unidade.** Pergunta existente e alvo da escrita, pelo dia do turno em memória e pelo dia persistido. A empresa vem do dono da disputa. A guarda CSF usa célula/dia. K6 usa empresa/mês/ano pela janela da empresa. `app/chamados/services/fio.py:1562–1594,1696–1711` · `app/chamados/services/vigia_fio.py:833–855` · `app/docs/RELATO.md:15`

**Universo, exclusões e escala.** Atos de sistema classe (ii) fora de cerca, com E2 relido sob trava. Conversa pura dá conjunto vazio, dia indecidível veta, e uma mudança de dia consulta as duas pontas. A busca dos dias persistidos é uma consulta **por chamada**. Hoje o julgador do coletor chama por pergunta, com memo de dono e competência. A escala de frota e de consultas do E2 ligado está [nao verificado]. `app/chamados/juizes.py:339–343` · `app/chamados/services/fio.py:1531–1541,1562–1585,1696–1711` · `app/chamados/reconciliador.py:673–704`

### 5. Matriz de transições e sítios abertos

O código ainda registra **39 abertos**. A lista abaixo reconstitui os IDs do brief retirando X1 duplicado de A9c, P14 duplicado de P13 e B8 já na B2a. A reconciliação histórica também exclui P21, B9a e B9b da lista bruta. A tabela canônica e a confirmação individual dos 39 na árvore atual estão [nao verificado]. Os REDs abaixo são propostos, salvo o selo F0 já existente. `app/chamados/services/fio.py:1605–1609,1633–1635` · `app/docs/RELATO.md:2727,3043,3060` · `app/chamados/tests/test_e4c_b2b_f0_espinha.py:518–530`

| Fatia e IDs reconstituídos | RED pela regra → mutante que deve cair |
|---|---|
| **F1 (9)** A9c/X1, A9d, B1a, B1b, B2a, B3a, B3b, X13, X14 | Fecho misto preserva a pergunta vetada, grava a aberta e diz a retenção por item. No E2, célula aberta com pergunta vetada e célula entregue exercitam guardas distintas, incluindo o segundo julgamento. → Ignorar `RETIDA`, voltar à guarda larga ou perder a retenção na segunda passada. `app/chamados/reconciliador.py:695–715,1267–1291` · `app/chamados/signals.py:150–167` · `app/docs/RELATO.md:13–15,16571` |
| **F2 (7)** A4–A7, B5–B7 | Relavra mista conserva a transição e só atualiza a lavra elegível, inclusive no lote B6. → Vetar a transição inteira ou deixar `bulk_update` gravar a vetada. `app/chamados/models.py:319–325,661–675,1770–1805` · `app/chamados/veredito_lavrado.py:240–250` · `app/chamados/services/relavra_via.py:106–127` · `app/docs/RELATO.md:3133` |
| **F3 (9)** B4, B2b, B2d, X6–X10, X12 | Reaponte que toca entregue em qualquer ponta preserva dia e destino. Retratação retida não conta como feita. → Olhar só o dia novo ou X6 devolver `True` apesar da retenção. `app/chamados/services/fio.py:983–1004,1147–1149,1740–1758` · `app/chamados/reconciliador.py:1812–1823` |
| **F4 (4)** P11, P12, P13/P14, P15 | No laço misto, a retida fica intacta, a vizinha segue e a trilha corresponde ao resultado. → `finally` regravar a retida ou saída anunciar sucesso. `app/chamados/services/materializacao.py:1477–1483,2116–2141` · `app/ponto/services/veredito_celula.py:200–203` |
| **F5 (9)** A8, P1, P3–P5, P17–P20 | Exercitar lote misto e releitura concorrente no A8, reuso versus nascimento no P1 e par de resposta legal nos avulsos. → Escrever o conjunto pré-trava, vetar o nascimento como alteração ou limpar meia resposta. O resultado por ID nos demais avulsos está [nao verificado]. `app/chamados/models.py:1671,1730,3305–3327,3636–3675,3862–3871` · `app/docs/LEIS.md:151` |
| **F6 (1)** X15 | Callback após a cerca exercita o veto do seu próprio ato. → Executar com o contexto anterior ainda ativo. O callback correspondente em código está [nao verificado]. `app/docs/RELATO.md:2727,3124` · `app/chamados/services/fio.py:1640–1653` |
| **F7** portas humanas | Para **cada** porta, testar entregue com motivo fora do intervalo, sem dia e controle em aberta. Testar lista do app, POST tardio e igualdade card/modal. → Remover a guarda de uma porta, deixar o atalho da folga passar ou esconder só o botão. `app/chamados/services/validacao.py:549–561,792–799,969–987,1052–1102` · `app/chamados/services/materializacao.py:819–836` · `app/docs/PROMPTS.md:2870` |

Antes de ligar, o pouso da F0 deixou quatro retornos diretos de `carimbar_identidade` ignorados, leitores sem ramo `RETIDA`, recusa antiga sem reset na porta de identidade e dedup em dois corpos. Esses são casos de RED da ativação, além do E2. `app/docs/RELATO.md:708` · `app/chamados/models.py:2323,3452,3541–3564` · `app/chamados/services/fio.py:1754–1758` · `app/chamados/services/materializacao.py:1591,1816–1820` · `app/chamados/reconciliador.py:505–529`

### 6. Padrão

**Policy Enforcement Point.** A porta de escrita aplica o veto de competência. K6 continua sendo a autoridade consultada. O coletor registra a retenção em memória e quem o abre publica a trilha pela porta existente. `app/docs/GLOSSARIO.md:33` · `app/core/juizes.py:350` · `app/chamados/services/fio.py:1656–1661,1696–1711`

### 7. Mão, arquivos em comum e pré-requisitos

**MÃO ÚNICA no escopo integrado**, pelo `app/ponto/services/cartorio.py`. O juiz estático deu **MÃO DUPLA** para `models.py`, `fio.py`, `reconciliador.py` e `materializacao.py` isolados. O diff de cada fatia determina o resultado. A regra de concorrência é por arquivo. `bin/mao_unica.py:199–237` · `CLAUDE.md:256–264,323–325`

| Obras | Cruzamento com o escopo |
|---|---|
| **OS6**, **DESLIGADO**, **RAZÃO** | OS6 cruza `cartorio.py` e o E2 de `reconciliador.py`. DESLIGADO cruza `chamados/models.py` e tem pontos documentados em `fio.py` e `acoes_disputa.py`. Na RAZÃO, c7 cruzava `cartorio.py`, `fio.py` e `reconciliador.py`. A cerca saiu para obra própria, c10 ainda tocava comentário em `models.py` e o diff c11 está [nao verificado]. `app/ponto/services/cartorio.py:1026–1027` · `app/docs/RELATO.md:16033,16099,16301,16439,16452,16506,16527,16571` |
| **RAMO2-HERANÇA**, **L097**, **PAR** | Os recortes documentados são motor/fechamento/espelho para HERANÇA, motor e selos para L097, e pareamento para PAR. A interseção literal com o diff a abrir está [nao verificado]. PAR tem dependência própria de RAMO2-B e HERANÇA. `app/docs/RELATO.md:1,11–12,16205,16539,16569,16574` · `app/docs/BACKLOG.md:1940,2066,2220,2230` |
| **N-PELA-MEDIDA**, **CUSTO** | N4 é o pré-requisito instrumental da vaga. `ca25f1051` está registrado na raia, com teste integral em timeout. CUSTO e B3-SOLTA têm escopo instrumental documentado. Interseção dos diffs vivos e estado atual do B3 [nao verificado]. `app/docs/RELATO.md:16508,16562–16573` · `app/docs/BACKLOG.md:2285` |

O aval fornecido reserva a vaga 4 para **CLASSE-D → F8 → B2b** após N4. O RELATO registra um pouso de CLASSE-D em `16630e80c`. F8 ainda consta aberta e é a fatia de leitores de ponto, colaboradores e folha. A cópia ainda tem a ordem 1700, portanto o marcador 1910, `verordem` verde e o atendimento dos pré-requisitos da nova puxada estão [nao verificado]. `app/docs/RELATO.md:632,2565,16562` · `app/docs/BACKLOG.md:8,830,1940,2314` · `bin/codex_pergunta.sh:542–543,934–935`

### 8. Perguntas de lei

**0 para OS6(a), CENSO-F0 e F7.** Os cortes disponíveis já decidem esses pontos. Para a abertura integral, ainda faltam a conferência da tabela canônica por sítio, o fecho do censo ampliado, a identificação de X15 e a confirmação da vaga e dos pousos precedentes. `app/docs/RELATO.md:13–15,2727,3043` · `app/docs/PROMPTS.md:2870` · `CLAUDE.md:467–470` · [nao verificado]

## 29/11 19:20 · sessao 5ce2f0ff5a17 · - · - · origem=Ronald (tmux)

- A F0 consta como pousada em `f3bac95b7`. O coletor está em `app/chamados/services/fio.py:1666`. O censo AST da cópia confirmou zero chamadores de produção do coletor, dois leitores de `dias_das_perguntas`, dois de `reter_se_vetada` e seis chamadores de `registrar_retencao`, nenhum com `alvo`. `app/docs/BACKLOG.md:2313`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:600–639`.
- Os 39 da classe (ii) permanecem declarados abertos. Reconstrução dos anexos por fatia: F1 A9c/X1, A9d, B1a, B1b, B2a, B3a, B3b, X13, X14; F2 A4–A7, B5–B7; F3 B4, B2b, B2d, X6–X10, X12; F4 P11, P12, P13/P14, P15; F5 A8, P1, P3–P5, P17–P20; F6 X15. A fonte canônica e a correspondência integral de cada ID ao código atual ficam [nao verificado]. `app/docs/BACKLOG.md:829`, `app/docs/RELATO.md:2727`, `app/docs/RELATO.md:3043`, `app/chamados/services/fio.py:1605–1609`.
- OS6 (a) liga o coletor em volta do E2 e reduz o veto do CSF à data da própria célula. O terceiro leitor do censo, somente leitura e autorizado para a guarda larga interina da OS6, sai no pouso da B2b. A cópia tem dois leitores. `app/docs/RELATO.md:13–15`, `app/ponto/services/cartorio.py:1020–1027`, `app/chamados/services/fio.py:1614`, `app/chamados/services/fio.py:1704`.
- A regra vigente das portas humanas é o aval de 24/11. K6 para todos os motivos, com recusa também quando faltar dia, encaminhamento à Pauta DP e mesmo bloqueio nas telas. Hoje Corrigir grava nota e resposta antes de validar, logo o RED precisa testar o POST direto e as duas escritas. `app/docs/BACKLOG.md:830`, `app/docs/PROMPTS.md:2870`, `app/chamados/services/acoes_disputa.py:385–423`.
- Antes de ligar o coletor, os quatro retornos de `carimbar_identidade` ignorados, os leitores de `recusa_do_carimbo`, a limpeza do motivo em memória e a deduplicação da trilha continuam na fila da F0. Os pontos atuais são `app/chamados/models.py:2323`, `app/chamados/models.py:3452`, `app/chamados/models.py:3553–3564`, `app/chamados/services/fio.py:1754`, `app/chamados/services/materializacao.py:1125`, `app/chamados/services/materializacao.py:1591`, `app/chamados/services/materializacao.py:1816`, `app/chamados/services/materializacao.py:2118`, `app/chamados/services/materializacao.py:2378`, `app/chamados/services/passivo_validado.py:151` e `app/chamados/reconciliador.py:505–529`. `app/docs/RELATO.md:708`.
- O histórico `git`, os logs F0, a identidade canônica de X15 e o uso real em produção ficam [nao verificado].

## 29/11 19:20 · sessao 646e3d4161a6 · - · - · origem=Ronald (tmux)

- `coletor_de_retidas` tem 0 referências estáticas de produção. `reter_se_vetada` e `RETIDA` têm dois usos, nas portas `carimbar` e `carimbar_identidade`. `dias_das_perguntas` tem dois, na guarda e no julgador do coletor. `registrar_retencao` tem seis, todos sem `alvo`. O AST puro da própria catraca confirmou o inventário. `app/chamados/services/fio.py:1614`, `:1666`, `:1704`, `app/chamados/models.py:3510`, `:3562`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:600`, `:620`.
- O CENSO-F0 foi registrado em `logs/E4C-F1-B2b-F0/brief_2411.md` e `censo.r`. A revisão e o brief inicial estão referenciados em `logs/E4C-F1-B2b/F0/revisao_1315/` e `brief_1911.md`. O corte F0 fixou dois chamadores. O aval posterior permite um terceiro de leitura no cartório da OS6 até a B2b. Essa chamada ainda falta no código da cópia. O merge F0 `f3bac95b7` consta no registro de pouso. `app/docs/RELATO.md:13`, `:14`, `:708`, `:714`, `:715`, `app/docs/PROMPTS.md:2636`, `app/docs/CORTES.md:643`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:13`.
- OS6(a) manda ligar o coletor em volta do E2, reduzir a guarda CSF a K6 da data da célula e retirar o terceiro chamador. A interina lê todas as perguntas por `celula_id`. A queda de CSF no segundo ato após resolver o chamado foi acrescentada à fila da B2b. Hoje o cartório lava, chama `_e2(c)` e reconcilia. O E2 relê o universo do colaborador sob trava própria e carimba por item. `app/docs/RELATO.md:13`, `:15`, `:16570`, `:16571`, `app/ponto/services/cartorio.py:1016`, `:1027`, `:1034`, `app/chamados/reconciliador.py:673`, `:695`, `:699`. Sonda sem rodar `cd app && python3 manage.py reconciliar_chamados --colab <PK>` mede `perguntas_absolvidas_pela_celula` no recorte sem evento pendente. Para impacto K6, aplicar `reter_se_vetada` com coletor em memória às candidatas da função de leitura. `app/chamados/management/commands/reconciliar_chamados.py:38`, `:89`, `app/chamados/reconciliador.py:765`, `app/chamados/services/fio.py:1696`.
- `data_evento` é atribuído por `gravar_dia_do_fato`, chamado no nascimento, reaponte e rechaveamento. `conversa` persiste no nascimento, com `abrir` e `abrir_conversa` como entradas. O veto lê os dois campos em memória e no banco. `chamado_destino` é gravado por nascimento/reuso e reaponte, com `SET_NULL` na FK. `materializada_em/por/via` são atribuídos em `_escrever_carimbo`, persistidos nas duas portas e em `descarimbar`, e limpos no update em lote. `DisputaSupervisao.colaborador` tem três criações encontradas e é lido pelo veto para resolver `empresa_id`. `app/chamados/services/fio.py:962`, `:1078`, `:1147`, `:1258`, `:1575`, `:1591`, `app/chamados/models.py:3093`, `:3105`, `:3305`, `:3322`, `:3419`, `:3522`, `:3574`, `:3596`, `:3673`, `:3827`, `app/chamados/services/disputa_emissao.py:601`, `:1137`, `:1372`.
- Leitores diretos fora do veto incluem C6 e projeção temporal, identidade/horizonte, dono do chamado, outbox, E2, frescor da lavra e tarefa da célula. Censo global completo de leitores e caminhos dinâmicos [nao verificado]. `app/chamados/juizes.py:339`, `:1479`, `:1502`, `:2417`, `app/chamados/models.py:3050`, `:3604`, `app/chamados/services/fio.py:97`, `:1783`, `app/chamados/reconciliador.py:740`, `app/chamados/veredito_lavrado.py:202`, `app/chamados/services/tarefa_do_dia.py:577`.
- Para ligar F0, o opus pede tratar recusas RETIDA nos leitores, quatro retornos ignorados, reset de recusa na porta de identidade e deduplicação da trilha. Há falso sucesso adicional no fecho do dia que acrescenta `acoes` sem checar `fechar_por_admin`. B6 grava os três campos da lavra por `bulk_update`; a migration 0051 escreve `colaborador_id` e `instancia_marco`. `app/docs/RELATO.md:708`, `app/chamados/services/materializacao.py:1125`, `:1591`, `:1816`, `:2118`, `:2141`, `:2378`, `app/chamados/services/passivo_validado.py:151`, `app/chamados/models.py:2316`, `:2323`, `:3556`, `app/chamados/services/fio.py:1754`, `app/chamados/reconciliador.py:505`, `:525`, `app/ponto/services/veredito_celula.py:200`, `app/chamados/veredito_lavrado.py:237`, `:250`, `app/chamados/migrations/0051_decisao_pergunta.py:25`.
- A F7 mais recente barra recusar, conferir data e aceitar folga por K6 para todo motivo e sem dia do fato, retira a pergunta entregue da lista do colaborador, encaminha a resposta tardia à Pauta DP e exige que card e modal leiam o mesmo bloqueio. A regra está registrada, com divergência em relação à matriz antiga. `app/docs/PROMPTS.md:2870`, `app/docs/BACKLOG.md:830`, `app/chamados/services/validacao.py:219`, `:520`, `:923`, `:1052`.

## 29/11 19:20 · sessao 37c7ade61b93 · - · - · origem=Ronald (tmux)

- F0 pousou de `f3bac95b7`, segundo `app/docs/RELATO.md:708` e `app/docs/BACKLOG.md:2313`. O coletor vive em `app/chamados/services/fio.py:1662-1678`; tem zero referências de produção no selo AST. `dias_das_perguntas` tem dois chamadores na cópia, a guarda e o julgador do coletor. `app/chamados/tests/test_e4c_b2b_f0_espinha.py:600-636`; `app/chamados/services/fio.py:1614,1704`.
- A fila OS6 (a) liga o coletor em volta do E2, reduz a guarda do CSF à competência da célula e elimina o terceiro chamador interino de `dias_das_perguntas`. O interino (b) consulta todas as perguntas com `celula_id=cel.pk`. O CENSO-F0 autoriza essa terceira leitura temporária e exige retorno a duas no pouso da B2b. A perda de CSF no segundo ato também entra na fila; a solução de memória do ato foi recusada. `app/docs/RELATO.md:13-15,16564,16570-16571`; `app/docs/BACKLOG.md:829,2313`; `app/docs/CORTES.md:643`.
- Os dois destinos de F0 são documentados como revisão/brief em `logs/E4C-F1-B2b/F0/` e censo/brief posterior em `logs/E4C-F1-B2b-F0/`. Conteúdo dos diretórios [nao verificado]. `app/docs/RELATO.md:715,2558,2565`; `app/chamados/tests/test_e4c_b2b_f0_espinha.py:13`; `.gitignore:53`.
- Sonda proposta, sem executar, `bin/sonda_leitura.sh --sombra <script_da_sonda.py>`. Ler `perguntas_absolvidas_pela_celula`, o seletor do escritor real E2, e compor `dias_das_perguntas` + `veto_de_competencia`; comparar candidatos/vetados com a guarda da data da célula por empresa, competência e colab-dia. Para o F7, `perguntas_do_app` / `pergunta_viva` + `competencia_do_fato` e K6/K7. Uso de produção [nao verificado]. `bin/sonda_leitura.sh:4-5,56`; `app/ponto/services/cartorio.py:1021-1027`; `app/chamados/reconciliador.py:695-707,765-794`; `app/chamados/services/fio.py:1531,1562`; `app/docs/RELATO.md:2817`.
- Contrato da guarda: uma pergunta existente e alvo por unidade; dia de turno atual e anterior persistido, ignorando cada versão que é conversa, veto por dia indefinido ou por TXT vigente em qualquer dia; empresa vem do colaborador da disputa; carga por lote e memo da janela da empresa. `app/chamados/services/fio.py:1531-1541,1562-1594,1696-1711`; `app/chamados/services/vigia_fio.py:833-855`; `app/folha/export.py:661-679`.
- O brief de 19/11 caiu para o F7 onde diverge do aval de 24/11: Recusar, Conferir data e Aceitar folga barram para qualquer motivo em entregue e sem dia de fato; tela lê o bloqueio, pergunta entregue sai da lista do colaborador e resposta tardia vai à Pauta DP. `app/docs/PROMPTS.md:2870`; `app/docs/BACKLOG.md:830`; portas atuais `app/chamados/services/validacao.py:520,923,1052`.
- A B2b integrada é mão única por `app/ponto/services/cartorio.py:1026`, com núcleo restrito aos caminhos verificados de `chamados` classificando mão dupla isoladamente. Sobreposição direta com OS6 e Razão da Sobra (`cartorio.py`, `reconciliador.py`, `fio.py`) e Desligado (`chamados/models.py`, potencial em `acoes_disputa.py` e `fio.py`). HERANÇA, L097, PAR, N4 e CUSTO têm perímetros documentados sem interseção demonstrada com esse núcleo; diffs correntes [nao verificado]. `bin/mao_unica.py:199-237,281`; `CLAUDE.md:323-325`; `app/docs/RELATO.md:1,9,16033,16099,16301,16327,16439,16503,16510,16517,16562,16569,16575`.
- CLASSE-D anterior registra pouso `16630e80c`; a cauda segue o aval anexo. E4C-F8 aparece aberta, nove unidades de ponto/colaboradores/folha. O marcador da cópia ainda é 1700 e o teto de configuração é 3; o N4 `ca25f1051` corresponde à worktree reportada. Estado vivo, verordem 1910 e disponibilidade da vaga 4 [nao verificado]. `app/docs/RELATO.md:632,16562`; `app/docs/BACKLOG.md:8,830,2314`; `bin/codex_vagas.conf:1`; `bin/codex_pergunta.sh:542-543`.
- Padrão `Policy Enforcement Point` na porta do escritor, aplicado ao K6 existente. A matriz F0 já declara os mutantes de escopo, reset, dedup por PK, hooks, consulta sob cerca e data indefinida. Caso OS6 proposto: lote misto preserva pergunta entregue, carimba vizinha aberta, registra uma trilha e continua; mutantes desligam coletor, restauram guarda larga ou engolem `RETIDA`. Caso independente do segundo ato exige corte sobre qual fato preserva o CSF depois do fechamento ordinário. `app/docs/GLOSSARIO.md:33`; `app/core/juizes.py:341-350`; `app/chamados/tests/test_e4c_b2b_f0_espinha.py:518-531`; `app/ponto/services/cartorio.py:1016-1049`; `app/docs/RELATO.md:16564,16570-16571`.

## 29/11 19:19 · sessao 62e9d7277dae · CLASSE-D-NA-FRENTE-DA-E4D · leitura · origem=Code

1. **Mapa.** `E4C-CLASSE-D` corresponde a `CLASSE-D-NA-FRENTE-DA-E4D`. `FIO-MORTO-CLASSE-D` foi a leitura histórica de 212 dias. `CLASSE-D-FILA-OPUS-2411` é a fila de oito pendências, sem vez. O RELATO registra **R1 + LU2-07 fechada em 24/11**, merge `16630e80c` de `803b8f8e8`, com árvore certificada `adf6c752d`. A cópia contém a implementação. A ancestralidade do hash-base via `git log` é [nao verificado]. `app/docs/BACKLOG.md:2166,2342` · `app/docs/RELATO.md:632–646,3837` · `app/escala/services/cadastro_realidade.py:205–243` · `app/chamados/services/vigia_fio.py:554–560`

   **Causa d hoje: [nao verificado].** Os **31** de 24/11 eram 7 da emp1, 2 C5, 2 `fato_em_ausencia` e 20 `indefinida`. **22** era a projeção C1 para a mesma fotografia. O RELATO deixou a sonda pós-P2 incompleta. A medida é `censo_alcance(agora=...)['alcance_d']`, pois ela parte dos dias que seguram a **Folha**. O `censo()` parte de chamados vivos com célula. Os 21 do FDS são `fio_ninguem_nao_sei` no recorte J.A. `brief.md:53` · `app/docs/RELATO.md:646,699` · `app/docs/BACKLOG.md:2236` · `app/chamados/services/vigia_fio.py:477–478,569–583,680–699`

   O caminho é **Ponto/cartório → `CelulaDia.veredito` → Escala/C5 por dia → lista do admin → Chamados/vigia**. A Folha fornece os dias retidos e a tarefa publica a porta. A tela e o PDF leem a lista. A ação C5 abre a ficha da pessoa para adesão ou ausência. Sonda descrita, sem execução: `SONDA_ARVORE="$PWD/app" bash bin/sonda_leitura.sh --sombra /caminho/sonda_censo_alcance.py`. O script captura `agora` uma vez, chama `censo_alcance` sob `tranca_em_lote()` e imprime `alcance_d`, `alcance_universo`, `fio_morto_alcance`, `alcance_competencias` e `alcance_cego`. `app/ponto/services/cartorio.py:1320–1328` · `app/escala/services/cadastro_realidade.py:239–243,757–759,1318–1328` · `app/escala/views.py:524–540` · `app/chamados/services/vigia_fio.py:569–587,630–649` · `app/chamados/management/commands/vigiar_fio_morto.py:178–193` · `bin/sonda_leitura.sh:67–94,227–240`

2. **Censo dos campos e funções da fatia.**
   - **Lâmpada C5 e dono.** O cartório produz `nunca_bateu` pela porta de lavra. `colabs_nunca_bateu` lê `veredito`, `data` e `colaborador_id`. Seus consumidores diretos são `_nunca_bateu`, `contador_nunca_bateu` e `vigia_retido_calado`. `_nunca_bateu` escreve `codigo`, `data`, `detalhe` e `dono_do_dia` em memória. `InsumosDoDono.dono` consulta o juiz E6. `um_dono_por_dia` normaliza donos divergentes e `_dono_resolvido` lê `DONO_PELO_JUIZ`. O cartório é produtor da lâmpada. `app/ponto/services/cartorio.py:1320–1328` · `app/ponto/portas/celula.py:1069,1130` · `app/escala/services/cadastro_realidade.py:139–175,221–243,1181–1246` · `app/chamados/management/commands/disparar_perguntas_competencia.py:52–71` · `app/folha/vigia_retido_calado.py:71–80` · `app/ponto/management/commands/e6_oraculo.py:182–195`
   - **Lista.** `lista()` monta assinaturas, `postos`, `linhas` e `por_assinatura`. Leitores diretos são tela/PDF, `ListaDoAdmin` via `dias_na_lista` e `dias_da_pauta_dp`, e os fechadores de C7/C8. `dias_na_lista` lê `colab_id`, `data`, `codigo`, `dono_do_dia` e `encaminhamento`. C5 tem N assinaturas por pessoa, `colabs` distintos e `ocorrencias` por assinatura. A ordenação usa carga e nome. `app/escala/services/cadastro_realidade.py:1104–1126,1151–1174,1249–1282,1318–1328` · `app/templates/escala/cadastro_x_realidade.html:20,31` · `app/chamados/services/vigia_fio.py:185–245` · `app/escala/management/commands/fechar_avisos_regua_na_lista.py:27–34` · `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31–42`
   - **`Empresa.em_rollout`.** O formulário grava pela porta `estrutura`; o Django Admin também deixa o campo editável. Leitores encontrados são o próprio formulário, `_em_operacao`, consultas e painel de colaboradores, painel de chamados, apurador de furos, vigia de cobrança e selo de relatórios. O recorte entra dentro de `censo_alcance` e na chamada de `censo` pelo alarme. A lista conserva a visibilidade da tela, e `censo()` conserva as empresas dadas pelo ensaio de materialização. `app/colaboradores/models.py:45` · `app/colaboradores/views.py:519,545–564,2658` · `app/colaboradores/services/estrutura.py:13–22` · `app/colaboradores/admin.py:7–19` · `app/templates/colaboradores/empresa_form.html:34` · `app/colaboradores/queries.py:65` · `app/chamados/services/painel.py:411` · `app/escala/management/commands/apurar_furos_diarios.py:9` · `app/ponto/services/furos_sem_cobranca.py:59` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:51` · `app/chamados/services/vigia_fio.py:185–198,282–293,319–325,554–560` · `app/chamados/management/commands/vigiar_fio_morto.py:192–193` · `app/chamados/management/commands/materializar_passivo_validado.py:204`
   - **Saída do alcance.** `censo_alcance` produz contadores e `alcance_dias`. O command imprime e carimba, e `fio_estado` lê o carimbo. O backfill E4b lê `sem_porta` e pode escrever pelas portas após revalidar K6. Empresa fora de operação sai desse seletor. O diagnóstico separado de exportadas classe e ainda pode listá-la em `BANG`. O delta da emp1 e a paridade das empresas em operação são [nao verificado]. `app/chamados/services/vigia_fio.py:622–628,698–710` · `app/chamados/management/commands/vigiar_fio_morto.py:220–221,273–307` · `bin/fio_estado.py:148–161` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:79–82,175–202,316–343,383–404`

3. **Leis herdadas.** L-061 manda ler a lâmpada. L-099 destina CADASTRO/BATIDA à mesa do admin e reserva cura estrutural para ESTRUTURA. L-006 e LU2-07 dão a `Empresa.em_rollout` a autoridade sobre operação. O corte de 17/11 já dá `FATO_EM_AUSENCIA` a CADASTRO. Valem ainda origem, um juiz por pergunta, RED primeiro, escopo literal, proteção do gravado exportado e pouso da raia verde. O aval original exige porta existente e publicação junto com o censo. `app/docs/LEIS.md:59,64,95,122,125,131` · `app/docs/CORTES.md:576,587` · `CLAUDE.md:17–37,173–183,278–281,467–470` · `classe_d_na_frente_da_e4d.txt:1`

4. **Contrato de entrada.** Fonte: `dias_que_seguram`, com retenção `furo_espelho`, e porta publicada por `tarefa_do_dia`. Unidade: `(colab_id, data ISO)` deduplicado. Universo: empresas ativas, visíveis e em operação, na competência corrente mais a anterior se K6 disser que ainda não foi entregue. Para cair em **d**, o dia é passado, tem célula, chega sem porta nem destino anterior pela regra, está sem pergunta viva e falta na lista, embora o colaborador esteja nela. C5 lê a janela anterior até ontem, exclui desligados e carrega por janela. A escala é em dias-colab, inteira; `limite` abrevia outras linhas e preserva todos os `sem_porta`. `app/folha/fora_da_folha.py:134–174` · `app/colaboradores/queries.py:78–87` · `app/ponto/services/he_pendente_lavrado.py:215–231` · `app/chamados/services/vigia_fio.py:554–593,622–687` · `app/escala/services/cadastro_realidade.py:139–175,229–240`

5. **Matriz de REDs da fatia pousada.** O resultado histórico dos testes e mutantes está registrado no RELATO. `app/docs/RELATO.md:646,659`

   | Transição | RED, motivo e mutante |
   |---|---|
   | C5 por pessoa → C5 por dia | Data ISO, dois dias distintos e um colab no agregado. A lista precisa nomear o dia. Mata tirar `data`, voltar a um item por pessoa ou retirar C5 do ramo de dono. `app/escala/tests/test_classe_d_c5_por_dia.py:103–140` |
   | Sem porta + CADASTRO/BATIDA → `fio_do_admin` | A mesa lê o dono do dia pela L-099. Mata ignorar data/dono ou recusar BATIDA. `app/escala/tests/test_classe_d_c5_por_dia.py:275–280` · `app/chamados/tests/test_o261e_f5_alcance.py:257–266` |
   | Dia listado + `None`/ESTRUTURA → `e`; só colaborador listado → `d` | Preserva a distinção entre dia presente e ausente. Mata CADASTRO fixo ou classificar pelo colaborador sozinho. `app/escala/tests/test_classe_d_c5_por_dia.py:283–287` · `app/chamados/tests/test_o261e_f5_alcance.py:251–266` |
   | Fora de operação → fora do alarme; tela e ensaio preservados | Mata trocar rollout por visibilidade, retirar o corte da borda, recortar a tela ou filtrar dentro de `censo()`. | `app/escala/tests/test_classe_d_c5_por_dia.py:290–303` · `app/chamados/tests/test_o261_vigia_fio.py:204–248` |
   | Falha C5 → `lista_sem_resposta`, dia contado e inelegível | Falha de leitura preserva o dia no contador. Mata engolir a falha para o vigia ou ignorar o papel no backfill. `app/escala/tests/test_classe_d_c5_por_dia.py:187–201` · `app/chamados/tests/test_e4_backfill.py:149–181` |
   | Janela corta ontem; mais dias usam o mesmo lote | Mata fim integral, carga C5/C11 duplicada ou consulta por dia. `app/escala/tests/test_classe_d_c5_por_dia.py:142–186,219–228` |

6. **Padrão.** `lampada`. O C5 lê o veredito lavrado, e o vigia lê a porta publicada pela tarefa e o dia publicado pela lista. `app/docs/GLOSSARIO.md:13` · `app/docs/RELATO.md:3805` · `app/escala/services/cadastro_realidade.py:168–174` · `app/chamados/services/vigia_fio.py:196–198,633–648`

7. **Mão e pré-requisito.** **Mão dupla** nos nove caminhos identificados e classificados por `bin/mao_unica.py`: `cadastro_realidade.py`, `vigia_fio.py`, commands `vigiar_fio_morto.py` e `backfill_fio_morto_e4b.py`, e testes C5, O261, E4 backfill e E3 C5/C6. O cruzamento comprovado para eventual reedição é **PAR-PELO-TURNO**, em `cadastro_realidade.py`. Os perímetros documentados das demais são RAMO2-HERANCA-VAO no motor, FERIADO-L097-MOTOR em motor/espelho/lavra de HE, OS6 em cartório/lavra, RAZAO-DA-SOBRA em sua própria cura após separar o desenho A, DESLIGADO-PORTA-DO-CHAMADO na porta do chamado, N-PELA-MEDIDA no teto e selos, e CUSTO-DE-COORDENACAO no instrumento e teste de vocabulário. A interseção integral dos diffs em voo é [nao verificado]. `bin/mao_unica.py:199–237` · `app/docs/RELATO.md:16257–16260,16288,16452,16510,16517,16559,16562,16573–16574` · `app/docs/BACKLOG.md:2229–2230`

   O pré-requisito da vaga 4 é **N4 pousada e teto efetivo 4**. A cópia tem teto 3 e marcador 1700. O anexo 1910 reserva a quarta vaga à Espinha, na ordem CLASSE-D → F8 → B2b, com coletor de retidas, OS6(a) e CENSO-F0 na B2b. `bin/codex_vagas.conf:1` · `app/docs/BACKLOG.md:8–9,830,2205` · `app/docs/RELATO.md:13–14,16562` · `espinha_na_vaga_4_2911_1910.txt:1`

8. **Perguntas de lei.** **0 na fatia entregue. 1 de escopo para abrir novo construtor.** `app/docs/RELATO.md:632,646,699` · `CLAUDE.md:35–38,467–470`

   1. O item `E4C-CLASSE-D` da 1910 dá a fatia já pousada por cumprida e passa a vez à F8, ou designa uma fatia residual nominal para a vaga 4? D1 ainda precisa de sonda para ligar os dias remanescentes ao produtor datado e ao dono. O C11 exige pergunta viva. D2 e LU2-08 ficaram fora de R1/LU2-07, e o dono de `FATO_EM_AUSENCIA` já foi cortado. `espinha_na_vaga_4_2911_1910.txt:1` · `app/docs/RELATO.md:632,699` · `app/escala/services/cadastro_realidade.py:554–558` · `app/docs/CORTES.md:587`

   `alcance_d` de hoje, composição nominal da cauda, ancestralidade Git, `verordem` verde na 1910 e vaga 4 efetiva [nao verificado]. [nao verificado]

## 29/11 19:19 · sessao a6abf2eeb541 · - · - · origem=Ronald (tmux)

**Mão única.** O juiz retorna `MAO UNICA: ponto/: app/ponto/services/procedencia_batida.py` para os oito arquivos do brief. O código também classifica todo caminho em `folha/`. A abertura exige dossiê, vaga e pré-requisito pousado. `bin/mao_unica.py:23,199,220,281`; `CLAUDE.md:257,323,436,469,470`.

**Vaga 4.** A cópia traz marcador 1700 e três vagas, com teto três na admissão. O aval fornecido determina N4 primeiro e, na vaga 4, CLASSE-D → F8 → B2b. A regra de cruzamento usa caminhos de arquivos. `app/docs/BACKLOG.md:8,1940`; `bin/codex_vagas.conf:1`; `bin/codex_admissao.py:55,68`; `espinha_na_vaga_4_2911_1910.txt:1`; `CLAUDE.md:323`.

- HERANÇA tem motor, fechamento e espelho no perímetro documentado. `espelho.py` é consumidor de U1, portanto um cruzamento dependeria de incluí-lo no diff F8. `app/docs/BACKLOG.md:2230`; `app/docs/PROMPTS.md:3303,3307`; `app/ponto/services/fechamento.py:176`; `app/ponto/services/espelho.py:770`.
- L097 tem motor no perímetro documentado. PAR tem pareamento e Gestão HE, com RAMO2-B e HERANÇA como pré-requisitos próprios. `app/docs/BACKLOG.md:2220,1940,2066`; `app/ponto/motor_calculo_v2.py:1587`; `app/ponto/turnos.py:1192`.
- OS6 cruza o fluxo por calendário → tarefa do dia → retrato. A guarda (a) e o CENSO-F0 seguem para B2b. RAZÃO aponta para classificador de órfãs, porta HE e vigia de hora. `app/docs/PROMPTS.md:3293,3303`; `app/colaboradores/services/calendario.py:125`; `app/chamados/services/tarefa_do_dia.py:764`; `app/docs/BACKLOG.md:2139`.
- DESLIGADO engloba `chamados/models.py`, arquivo potencialmente comum se F8 ampliar a face de autoria V. N4 usa conf, admissão, wrapper e selo. CUSTO cobre `bin/`, `CLAUDE.md` e selo de vocabulário, conforme as fatias documentadas. `app/docs/BACKLOG.md:2229,2205,2285`; `app/docs/PROMPTS.md:3064,3066,3200,3201,3309`. Interseção dos diffs completos das oito raias [nao verificado].

**Leis e deltas decisivos.** O corte F8 preserva a validação legada quando a resposta posterior é sintética. O código já a preserva e tem teste que distingue a resposta humana posterior. A Grade-Mestra conserva a pergunta antiga. O segundo corte fixa texto corrente para leitores e SILÊNCIO. `app/docs/CORTES.md:565,587`; `app/docs/GRADE-MESTRA.md:1858`; `app/chamados/models.py:4513,4533,4567`; `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:112,118`. A composta entrega os instantes do ato e o texto corrente da projeção, considerado no RED da resposta existente somente no ato. A face `leitura` entrega três valores e não expõe autoria V. `app/chamados/models.py:19,4548,4573,4660`; `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:496,532`. Padrão **Parallel Change / Expand-Contract**. `app/docs/GLOSSARIO.md:19`; `app/docs/PLANO-PADROES.md:88`; `app/docs/LEIS.md:148`.

**Pousos documentados.** E3-R3 `f8ee770a5`, F1 B1 `3adf703e3`, B2a `c26d0941f` como ponta da raia, F2 P2 `8ae23ad62`, F4 `b9ba42282`, F5-INSTANTE `eb3611186`, FDS `2ec3775a5`, AUSÊNCIA `e62b7091c`. `app/docs/BACKLOG.md:772,827,2698,2272,2237,847`; `app/docs/CORTES.md:571`. Histórico Git indisponível nesta cópia fornecida por `git archive`. `CLAUDE.md:381`; `bin/codex_pergunta.sh:34`.

**Sonda sem executar.** `python manage.py flip_automatico --dias 30`, no diretório `app`, usa `avaliar_fila` e retorna antes de aplicar. Para a fonte exata U2, o corpo da sonda futura chama `fila_flip_recusas(30)` e conta itens e batidas distintas. `app/ponto/management/commands/flip_automatico.py:14,32,50`; `app/ponto/services/flip_auto.py:116`; `bin/sonda_leitura.sh:55`.

## 29/11 19:19 · sessao e6bacaf31ced · - · - · origem=Ronald (tmux)

**Lei 0 para F8.** A validação humana do passivo permanece quando a resposta posterior é sintética. O texto corrente é a fonte para leitores e SILÊNCIO. A foto do ato fica no histórico. `app/docs/CORTES.md:565`, `app/docs/CORTES.md:587`, `app/chamados/models.py:4513–4522`, `app/chamados/models.py:4548–4573`, `app/chamados/models.py:4660–4668`.

**3/9 migraram o instante no ponto antigo, 4/9 já nomeiam C21.** U3, U7 e U8 usam a leitura composta. U6 chama C21 pela face SQL de duas colunas e depois C6, que lê o ato. U1 e U2 ainda leem validação da projeção. U4 conserva a via pela exceção A06. U5 já usa C6 sob trava e grava SILÊNCIO com texto corrente e carimbo do mesmo ato. U9 exibe o texto corrente e calcula `ainda_viva` por C6. `app/ponto/services/cartorio.py:1690–1705`, `app/colaboradores/services/ficha.py:166–173`, `app/folha/previa.py:139–147`, `app/colaboradores/services/calendario.py:498–508`, `app/chamados/juizes.py:1502–1524`, `app/chamados/juizes.py:1679–1684`, `app/ponto/services/procedencia_batida.py:65–76`, `app/ponto/services/flip_auto.py:126–140`, `app/docs/BACKLOG.md:2415`, `app/ponto/services/veredito_celula.py:180–202`, `app/ponto/services/dia_do_colab.py:62–71`.

**REDs do saldo.** U1 precisa provar instante e autor da mesma validação, queda para C quando há ato compensador e preservação do limite de uma query. A face pública atual devolve instante e texto, sem autor. Em U2, a fronteira de dias precisa ler o instante vigente e manter a recusa técnica. Em U6, o mutante que mantém o pré-filtro cru perde a resposta do ato sem carimbo. Em U5 e U9, uma foto histórica com texto diferente deve morder o mutante que a exibe ou grava como texto corrente. `app/chamados/models.py:17–25`, `app/chamados/models.py:3727–3749`, `app/ponto/tests/test_procedencia_batida.py:117–128`, `app/chamados/tests/test_a27_recusa_com_dono.py:73–87`, `app/colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py:51–71`, `app/chamados/tests/test_e1_v5_portas_backfill.py:85–94`, `app/docs/CORTES.md:587`.

**Sonda proposta.** `SOMBRA_ARVORE=<copia>/app bin/sombra.sh --rodar <script_f8.py> f8` com `procedencia`, `fila_flip_recusas` e `avaliar_fila`, a oferta pelo `contexto_calendario` e a propagação por `tarefa_do_dia`. `vigia_texto_resposta.contar` mede divergência de texto em lote. Resultados atuais, custo SQL, tamanho real da fila e existência do script proposto [nao verificado]. `bin/sombra.sh:13–16`, `bin/sombra.sh:483–493`, `app/ponto/services/procedencia_batida.py:54`, `app/ponto/services/flip_auto.py:116`, `app/ponto/services/flip_auto.py:250`, `app/colaboradores/services/calendario.py:188`, `app/chamados/services/tarefa_do_dia.py:748–769`, `app/chamados/services/vigia_texto_resposta.py:11–25`.

## 29/11 19:18 · sessao ef3ee4682567 · - · - · origem=Ronald (tmux)

R1 e LU2-07 já estão na cópia. O pouso registrado foi `16630e80c`, merge de `803b8f8e8`, e a fila de oito achados do opus é separada. A cópia veio sem `.git`, portanto a filiação ao HEAD informado está [nao verificado]. `app/docs/RELATO.md:632-646`, `app/docs/BACKLOG.md:2166`, `app/escala/services/cadastro_realidade.py:205-243`, `app/chamados/services/vigia_fio.py:554-583`.

**Censo.** O cartório grava `nunca_bateu` pela porta da célula. `colabs_nunca_bateu` lê essa lâmpada e os três leitores diretos são `_nunca_bateu`, o contador de disparo e o vigia da folha. `lista()` monta a assinatura em memória, `um_dono_por_dia` normaliza divergências e `dias_na_lista` projeta dia e dono. `ListaDoAdmin` lê a projeção para os dois censos, e tela, PDF e fechadores C7/C8 leem a lista. `app/ponto/services/cartorio.py:1320-1328`, `app/ponto/portas/celula.py:1069-1130`, `app/escala/services/cadastro_realidade.py:139-243,1044-1053,1104-1126,1181-1271,1315-1328`, `app/chamados/management/commands/disparar_perguntas_competencia.py:52-71`, `app/folha/vigia_retido_calado.py:71-80`, `app/chamados/services/vigia_fio.py:185-241`, `app/templates/escala/cadastro_x_realidade.html:20,31`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:27-34`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31-42`.

`censo_alcance` é lido pelo vigia e pelo backfill E4b. O backfill executa atos pelas portas após revalidar K6, e o ramo complementar de exportadas ainda pode exibir emp1 como diagnóstico BANG. `censo` simples conserva o universo do reparo, e o command recorta somente seu uso de alarme. `app/chamados/management/commands/vigiar_fio_morto.py:184-193,273-307`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82,175-202,316-343,383-404`, `app/chamados/services/vigia_fio.py:282-293`, `app/chamados/management/commands/materializar_passivo_validado.py:204`.

**Contrato.** Um colab-dia retido por `furo_espelho`, em empresa ativa, visível e em rollout, na competência corrente ou anterior enquanto K6 disser que falta entregar. O juiz publica a porta. `alcance_d` requer dia passado com célula, sem porta, sem balde legal, sem véu nem pergunta viva, colaborador presente e dia ausente da lista. `limite` abrevia apenas a amostra de outras rotas. O C5 lê as duas janelas até ontem e exclui desligados. `app/folha/fora_da_folha.py:134-174`, `app/colaboradores/queries.py:78-87`, `app/ponto/services/he_pendente_lavrado.py:215-231`, `app/chamados/services/vigia_fio.py:550-589,622-706`, `app/escala/services/cadastro_realidade.py:139-175`.

**REDs.** Em `app/escala/tests/test_classe_d_c5_por_dia.py`, `:103` mata tirar data ou publicar uma assinatura por pessoa, `:112,119` matam dono fixo, `:134` mata tirar ramo/C5 do conjunto do juiz, `:142,167` matam fim integral ou carga paralela C5/C11, `:187` mata engolir falha da C5 no vigia, `:219` mata consultas por dia, `:275` exige CADASTRO na mesa do admin, `:283` exige None em causa e, `:290,300` matam recorte por visibilidade ou recorte na tela. `app/chamados/tests/test_o261e_f5_alcance.py:251-266,523-526` fecha causa d, BATIDA, ESTRUTURA e ausência de dono. `app/chamados/tests/test_o261_vigia_fio.py:204,225,235` fecha o alarme, o universo vazio e o censo do reparo. `app/chamados/tests/test_e4_backfill.py:149-181` mata transformar erro de lista em candidato ao backfill. O RED/GREEN histórico está registrado em `app/docs/RELATO.md:646`. Execução nesta cópia [nao verificado].

**Número.** `31` é a recontagem de 24/11. `22` é o critério de projeção no mesmo snapshot, pelo recorte de sete dias emp1 e a datação de dois C5. Hoje é [nao verificado]. A sonda usa `SONDA_ARVORE="$PWD/app" bash bin/sonda_leitura.sh --sombra <arquivo.py>`, chamando `censo_alcance(agora=timezone.now())` e imprimindo `alcance_d`, `fio_morto_alcance`, `alcance_universo` e `alcance_cego`. `app/docs/RELATO.md:699`, `app/chamados/services/vigia_fio.py:524,698-706`, `bin/sonda_leitura.sh:225-240`.

## 29/11 19:18 · sessao 322a6f8dcea8 · - · - · origem=Ronald (tmux)

- **Identidade e estado.** `E4C-CLASSE-D` é a obra `CLASSE-D-NA-FRENTE-DA-E4D`. `FIO-MORTO-CLASSE-D` foi a leitura de 212 dias e `CLASSE-D-FILA-OPUS-2411` é a fila sem vez de oito achados do pouso. R1 + LU2-07 constam fechadas no merge `16630e80c` de `803b8f8e8`. A cópia veio sem metadados Git e esses hashes são do relato. `app/docs/BACKLOG.md:2342`, `app/docs/BACKLOG.md:2166`, `app/docs/RELATO.md:632`, `app/docs/RELATO.md:633`, `app/docs/RELATO.md:3777`.
- **Leis e padrão.** L-099 determina CADASTRO/BATIDA à lista do admin e ESTRUTURA como cura. L-006 e CORTE-LU2-07 dão `Empresa.em_rollout` como autoridade, pela UI. L-061 fixa a leitura da lâmpada e L-007 preserva o escritor canônico. `lampada` é o padrão nominal, registrado no brief antigo. Leitura da fonte, RED e escopo literal em `CLAUDE.md:17`, `CLAUDE.md:28`, `CLAUDE.md:35`, `CLAUDE.md:37`. `app/docs/LEIS.md:122`, `app/docs/LEIS.md:64`, `app/docs/CORTES.md:576`, `app/docs/LEIS.md:95`, `app/docs/LEIS.md:65`, `app/docs/GLOSSARIO.md:13`, `app/docs/RELATO.md:3805`.
- **Mão e voo.** Mão dupla, rc 0 do classificador estático nos sete caminhos identificados desta fatia, `cadastro_realidade.py`, `vigia_fio.py`, `vigiar_fio_morto.py`, `backfill_fio_morto_e4b.py` e seus três testes. PAR é conflito nominal comprovado em `cadastro_realidade.py::lista`, C9 após `um_dono_por_dia`. Núcleos documentados das demais obras são RAMO2-HERANÇA e FERIADO no motor, FERIADO também espelho/lavra de HE, OS6 no cartório/CSF, RAZÃO na sobra lavrada, DESLIGADO em modelos/ações, N4 em admissão/configuração e CUSTO F4 em `app/pautas/tests/test_contract_vocabulario.py`. Interseção integral com essas wts [nao verificado]. `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `app/docs/RELATO.md:16257`, `app/docs/RELATO.md:16288`, `app/docs/RELATO.md:16574`, `app/docs/RELATO.md:16474`, `app/docs/RELATO.md:16517`, `app/docs/RELATO.md:16559`, `app/docs/RELATO.md:16467`, `app/docs/BACKLOG.md:2229`, `app/docs/RELATO.md:16562`, `app/docs/RELATO.md:16503`.
- **Pré-requisito e perguntas.** A cópia marca 1700 e `vagas_codex=3`; N4 está documentada na wt `ca25f1051`. Vaga 4 depende de N4 pousada e publicação da ordem 1910. Há zero lei para refazer a fatia fechada. A questão operativa é corrigir a primeira puxada para F8 ou obter escopo nominal para um residual que uma sonda confirme; a fila do opus tem estado próprio. D1/D2/LU2-08 ficaram fora da fatia. Já há lei para `FATO_EM_AUSENCIA` e parcial sem período como CADASTRO. O Retrato projeta destinos por motivo, mas isso independe de colocar o dia na CxR. `app/docs/BACKLOG.md:8`, `bin/codex_vagas.conf:1`, `app/docs/RELATO.md:16562`, `CLAUDE.md:436`, `CLAUDE.md:470`, `app/docs/RELATO.md:699`, `app/docs/CORTES.md:587`, `app/docs/CORTES.md:462`, `app/folha/portas_retencao.py:37`, `app/folha/portas_retencao.py:96`, `app/escala/services/cadastro_realidade.py:554`.
- **Medida.** 31 foi a medição de 24/11 pré-cura. A projeção de 22 pertence àquele mesmo snapshot. Os 21 `fio_ninguem_nao_sei` do FDS diferem em universo e métrica. O valor atual de `censo_alcance(..., agora=...)['alcance_d']` [nao verificado]. `app/docs/RELATO.md:699`, `app/docs/RELATO.md:15043`, `app/chamados/services/vigia_fio.py:524`, `app/chamados/services/vigia_fio.py:680`.

## 29/11 19:18 · sessao 2131fd6e8c1c · - · - · origem=Ronald (tmux)

**Censo da cópia.** Três das nove unidades já leem o instante da resposta pelo ato composto. U3, U7 e U8 conservam o texto corrente, conforme o corte. U6 usa o C6 pelo ato para vitalidade, com pré-filtro da resposta pela coluna. U5 e U9 também consultam C6 para seleção ou vitalidade. (`app/chamados/models.py:4660–4668`, `app/chamados/juizes.py:1502–1505`, `app/docs/CORTES.md:587`)

| Unidade | Leitura atual |
|---|---|
| U1 Procedência | V e C por autor/instante da coluna. A interface pública do ato hoje devolve o instante de V, e a redução interna mantém a linha efetiva. (`app/ponto/services/procedencia_batida.py:69–76`, `app/chamados/models.py:4572–4595`) |
| U2 Flip | Via, janela de V e motivo técnico da coluna. A face SQL de V devolve presença, portanto o corte de dias exige o instante vigente. (`app/ponto/services/flip_auto.py:126–140`, `app/chamados/models.py:3727–3749`) |
| U3 Cartório | Isenção da resposta usa C21 sobre a composta. (`app/ponto/services/cartorio.py:1690–1696`) |
| U4 FIO-DUP | Via `duplicata` da coluna, decisão pela transição existente. (`app/ponto/services/cartorio.py:1700–1706`) |
| U5 Fechamento | C6 seleciona sob trava. `SILENCIO` grava o texto corrente e `ato_em` do mesmo carimbo. (`app/ponto/services/veredito_celula.py:189–202`, `app/chamados/models.py:3553–3574`) |
| U6 Calendário | SQL lê resposta da coluna. C6 lê vitalidade no `agora`. RED já indicado: resposta futura ainda qualifica no pré-filtro e a pergunta pode continuar viva sem resposta naquele horizonte. (`app/colaboradores/services/calendario.py:498–511`, `app/chamados/juizes.py:1486–1524`, `app/chamados/juizes.py:1679–1684`, `app/docs/RELATO.md:3011`) |
| U7 Ficha | `respostas_sem_veredito` e C21 sobre a composta. (`app/colaboradores/services/ficha.py:166–173`, `app/chamados/models.py:2024–2036`) |
| U8 Prévia | C21 sobre a composta, com prefetch. (`app/folha/previa.py:64–67`, `app/folha/previa.py:139–147`) |
| U9 Dia do colaborador | Texto corrente para exibição e C6 para `ainda_viva`. (`app/ponto/services/dia_do_colab.py:64–71`) |

**Escritores.** A sequência tem uma porta de inserção, `DecisaoPergunta.registrar`. R nasce assinada ou no carimbo, passa pelas portas humana, automática e da trilha e limpa por reabertura, ressuscitação e devolução L-130. V passa pela validação, carimbo e devoluções, com as limpezas de R pertinentes. C/via passam pelo carimbo e pelo descarimbo individual ou em lote. As escritas só de via incluem fato no espelho e relavra. O motivo técnico tem escritores adicionais ao par do brief, incluindo `carimbar_identidade` para dedup/materializador, pendência do materializador e resposta humana de escape. (`app/chamados/models.py:3322–3327`, `app/chamados/models.py:3421–3423`, `app/chamados/models.py:3481–3522`, `app/chamados/models.py:3565–3596`, `app/chamados/models.py:3673–3685`, `app/chamados/models.py:4788–4827`, `app/chamados/models.py:1681–1731`, `app/chamados/services/disputa_emissao.py:1532–1571`, `app/chamados/services/disputa_emissao.py:1665–1718`, `app/chamados/services/disputa_emissao.py:1762–1802`, `app/chamados/services/validacao.py:171–178`, `app/chamados/services/validacao.py:310–316`, `app/chamados/services/validacao.py:388–396`, `app/chamados/services/validacao.py:485–490`, `app/chamados/services/validacao.py:1013–1021`, `app/chamados/services/fio.py:1754–1757`, `app/chamados/services/materializacao.py:1482–1483`, `app/chamados/services/materializacao.py:1800–1824`, `app/chamados/services/relavra_via.py:125–127`)

**Lei 0.** O passivo com R sintética posterior mantém V. Resposta humana posterior derruba V, com RED no teste da face. Leitores F8 e seu `SILENCIO` mantêm o texto corrente mesmo se a foto do último ato divergir. A Grade-Mestra ainda registra a pergunta de V antiga. (`app/docs/CORTES.md:565`, `app/docs/CORTES.md:587`, `app/chamados/models.py:4513–4522`, `app/chamados/models.py:4533–4545`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:112–135`, `app/docs/GRADE-MESTRA.md:1858`)

## 29/11 19:17 · sessao d36c08dc82d1 · - · - · origem=Ronald (tmux)

- **Identidade e pouso.** `E4C-CLASSE-D` aponta para `CLASSE-D-NA-FRENTE-DA-E4D`. A leitura `FIO-MORTO-CLASSE-D` apurou 212, e `CLASSE-D-FILA-OPUS-2411` reúne oito itens residuais sem vez. R1 + LU2-07 estão na cópia e o RELATO registra a obra fechada, merge `16630e80c` de `803b8f8e8`, deploy rc 0. Sem `.git` na cópia, HEAD e git log [nao verificado]. `app/docs/BACKLOG.md:2166,2342`, `app/docs/RELATO.md:632–635,646,3837`, `app/escala/services/cadastro_realidade.py:205–243`, `app/chamados/services/vigia_fio.py:554–560`.
- **Número.** 31 foi o resultado pré-cura de 24/11, decomposto em 7 emp1, 2 C5, 2 `fato_em_ausencia` e 20 `indefinida`. 22 é a expectativa do brief para a mesma fotografia. A volta 3 declara a sombra pós-P2 incompleta. Os 21 `fio_ninguem` da J.A são outro recorte. `alcance_d` hoje [nao verificado]. `app/docs/RELATO.md:646,699,15043–15045`, `app/docs/BACKLOG.md:2236`, `brief.md:38–42`.
- **Medida e mapa.** `censo_alcance(agora=agora)` mede `alcance_d` em dia-colab retido por `furo_espelho` na Folha, com célula, sem porta publicada, sem pergunta viva e sem item para o dia de um colaborador presente na lista. A Escala fornece C5 pela lâmpada `CelulaDia.veredito`, com o dono de `InsumosDoDono`; Chamados consome `ListaDoAdmin` e a porta publicada de `tarefa_do_dia`; o backfill consome `sem_porta` e marca lista sem resposta como inelegível. `app/folha/fora_da_folha.py:134–174`, `app/escala/services/cadastro_realidade.py:168–174,205–243`, `app/chamados/services/vigia_fio.py:185–216,524–537,554–593,630–705`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:79–82,335–341`.
- **Sonda descrita.** `SONDA_ARVORE=/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app bash bin/sonda_leitura.sh --sombra <sonda_censo_alcance.py>`. O script lê o relógio uma vez, chama a função sob `tranca_em_lote()` e imprime `alcance_d`, `alcance_universo`, `fio_morto_alcance`, `alcance_competencias` e `alcance_cego`. O wrapper monta a cópia e requer arquivo do chamador. `bin/sonda_leitura.sh:56,67,84–94,227–240`, `app/chamados/management/commands/vigiar_fio_morto.py:178–193`, `app/chamados/services/vigia_fio.py:561–587,698–705`.
- **Abertura.** A cópia ainda tem topo 1700 e três vagas. O aval 1910 exige a quarta vaga após N4. O escopo de uma nova cura precisa ser identificado porque R1/LU2-07 já fechou e a fila do opus está sem vez. Se a nova fatia tocar `cadastro_realidade.py`, há interseção comprovada com PAR-PELO-TURNO. Dono de `FATO_EM_AUSENCIA` já é CADASTRO pelo corte. `app/docs/BACKLOG.md:8–9,2166`, `bin/codex_vagas.conf:1`, `espinha_na_vaga_4_2911_1910.txt:2`, `app/docs/RELATO.md:632,16260,16529,16562`, `app/docs/CORTES.md:587`.

## 29/11 19:14 · sessao 8ab42f9e4968 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA a c15 em (c) e (d).** O candidato a CSF recebe o relógio do ato, mas a leitura do fio que alimenta a impressão, o E2 e o fecho ainda usam relógios próprios. Os REDs de banco também deixam de fora o fecho ordinário com destino direto e o consumo dos eventos da segunda lavra. `app/ponto/services/cartorio.py:985`, `app/ponto/services/cartorio.py:1479`, `app/chamados/reconciliador.py:783`, `app/chamados/models.py:256`, `app/ponto/tests/test_csf_turno_sem_marcos.py:325`, `app/ponto/tests/test_csf_turno_sem_marcos.py:342`.

Rodei em somente leitura. Passaram os **18 testes de adesão**, os **31 testes do recorte sem banco com dublês mínimos de Django** e o **selo AST da espinha desligada**. A execução local do módulo ORM parou no import de `django.contrib`. O `OK, Ran 12950` foi informado no enunciado. A confirmação independente desse resultado, a mordida ORM e os efeitos em produção ficam **[nao verificado]**. `app/ponto/tests/test_adesao_cartorio_memoria.py:32`, `app/ponto/tests/test_e3_nb_impressao_memoria.py:187`, `app/chamados/tests/test_e3_pos_suite_sem_banco.py:123`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/ponto/tests/test_csf_turno_sem_marcos.py:5`.

### (a) FILA — proteção geral depois do fecho

A c15 retirou `_tl.csf_vetado`, o `append` de `veto_anterior`, o `continue` especial, `pergunta_vetada_no_csf` e o retorno antecipado de S2. O memo K6 é local ao corpo. B5.3b e O222 reabrem o corpo com nova leitura de adesão e chamados e com `compor_csf=False`. As filas do ato são drenadas e limpas no `finally`. Há uma sobra observável entre passadas: se a segunda lavra cair em `nunca_bateu`, ela grava protestos vazios e deixa o `out['cods'][dia]` da primeira passada. O teste afirma expressamente essa divergência. `app/ponto/services/cartorio.py:993`, `app/ponto/services/cartorio.py:1091`, `app/ponto/services/cartorio.py:1149`, `app/ponto/services/cartorio.py:1170`, `app/ponto/services/cartorio.py:1366`, `app/ponto/services/cartorio.py:1395`, `app/ponto/services/cartorio.py:1442`, `app/chamados/veredito_lavrado.py:254`, `app/ponto/tests/test_adesao_cartorio_memoria.py:535`.

O fecho ordinário pode retirar o CSF **no mesmo ato**. O gate pula a pergunta de competência entregue. Se o chamado fechar, B5.3b relê os vivos e o suprajuiz deixa de emitir CSF quando perde o último protestante. Com destino direto, `_gravar_estado` também pode chamar S2 e salvar os três campos da lavra da pergunta. Se uma lavra posterior deixar a célula em `concorde`, o consumidor pode voltar a selecionar a pergunta para `celula_absolveu`, conforme C6, C20 e a porta de carimbo. É a lacuna da proteção no escritor. Gravação efetiva nesses casos em produção **[nao verificado]**. `app/chamados/models.py:315`, `app/chamados/models.py:383`, `app/chamados/veredito_lavrado.py:270`, `app/ponto/services/cartorio.py:1693`, `app/ponto/services/cartorio.py:1091`, `app/ponto/supra_juiz.py:480`, `app/chamados/reconciliador.py:695`, `app/chamados/reconciliador.py:747`, `app/chamados/reconciliador.py:783`.

### (b) SEM ACHADO — guarda larga e lavra ordinária

Encontrado um candidato, a consulta usa só `celula_id`. Ela inclui perguntas validadas, materializadas e de outras disputas ligadas à célula. F6 reúne o dia da pergunta e o dia gravado para perguntas de fato. O cartório acrescenta `cel.data` e chama **um** `veto_de_competencia`, que delega a K6. Entregue ou indecidível mantém a classificação ordinária e incrementa o contador. A lavra do dia aberto segue, inclusive a das demais células do lote, conforme L-124. `app/ponto/services/cartorio.py:1561`, `app/ponto/services/cartorio.py:1573`, `app/ponto/services/cartorio.py:1973`, `app/chamados/services/fio.py:1470`, `app/chamados/services/fio.py:1501`, `app/chamados/services/vigia_fio.py:845`, `app/docs/LEIS.md:145`, `app/ponto/tests/test_adesao_cartorio_memoria.py:273`, `app/ponto/tests/test_adesao_cartorio_memoria.py:542`.

**Custo contado pelo código.** Por célula que chega à guarda, há uma leitura de todas as perguntas e uma releitura dos dias gravados. Cada competência distinta alcançada antes do curto-circuito custa uma chamada a K6 por corpo. K6 faz uma consulta ao TXT e, se houver registros, outra para anotar a vigência. Antes da guarda, cada chamado examinado pode carregar as ancoradas e suas decisões, além das leituras condicionais de C6, premissa e O168. Tempo e volume em produção **[nao verificado]**. `app/ponto/services/cartorio.py:1442`, `app/ponto/services/cartorio.py:1564`, `app/chamados/services/fio.py:1513`, `app/chamados/models.py:361`, `app/chamados/reconciliador.py:287`, `app/ponto/supra_juiz.py:573`, `app/chamados/services/vigia_fio.py:849`, `app/folha/export.py:693`, `app/folha/models.py:207`.

### (c) BLOQUEIA — relógio fora da borda

A chamada nova passa `hoje` e `agora` ao C6, que os usa na projeção temporal, na janela e na classificação da falta. Antes dela, `fio_vivo` chama C6 sem os dois argumentos e seu resultado entra na impressão, que pode pular a célula antes de chegar à composição. Depois da lavra, o E2 chamado pelo cartório volta a consultar C6 sem o instante e chama `carimbar` sem `quando`. O gate repete C6 sem relógio, `_gravar_estado` lê `_tz.now()` e S2 lê `timezone.now()`. No avulso, `localdate()` e o teto do turno também podem usar a hora corrente mesmo com `agora` fornecido. O R4 cobre a chamada direta do candidato com dublês para as dependências. `app/ponto/services/cartorio.py:985`, `app/chamados/juizes.py:1505`, `app/chamados/juizes.py:1571`, `app/ponto/services/cartorio.py:1479`, `app/ponto/services/cartorio.py:1503`, `app/chamados/juizes.py:1622`, `app/ponto/services/cartorio.py:1068`, `app/chamados/reconciliador.py:699`, `app/chamados/reconciliador.py:783`, `app/chamados/models.py:3461`, `app/chamados/models.py:387`, `app/chamados/models.py:256`, `app/chamados/veredito_lavrado.py:271`, `app/ponto/services/cartorio.py:2152`, `app/ponto/services/cartorio.py:2179`, `app/ponto/tests/test_adesao_cartorio_memoria.py:239`, `app/docs/PLANO-PADROES.md:97`.

### (d) BLOQUEIA — mordida e alcance dos REDs

| RED | Verificação |
|---|---|
| **R2** | Em memória, composição desligada e veto liberado falharam no contador. O mutante que repõe CSF na releitura falhou na sequência das duas lavras. `app/ponto/tests/test_adesao_cartorio_memoria.py:217`, `app/ponto/tests/test_adesao_cartorio_memoria.py:530`. |
| **R4** | O mutante que omite os dois argumentos falhou por chamada a `localdate()`. A prova direta confere a janela e o `agora` entregue à falta. `app/ponto/tests/test_adesao_cartorio_memoria.py:260`. |
| **R5** | Composição desligada e veto sempre ligado falharam em `cods == []`. Retirar o dia da célula também matou o RED específico de K6 pela data da célula. `app/ponto/tests/test_adesao_cartorio_memoria.py:270`, `app/ponto/tests/test_adesao_cartorio_memoria.py:289`, `app/ponto/tests/test_adesao_cartorio_memoria.py:522`. |
| **R1/R3** | A segunda lavra exige impressão nova, `cods=[]`, protestos vazios e ausência de retenção. A pergunta tem foto integral, decisões, `materializada_em=None` e zero `save`. A âncora pela disputa, com destino nulo, tira a pergunta do alvo de S2. O teste não consome os eventos da segunda lavra. A memória da c14 já era reiniciada entre atos, portanto o mutante proposto de reaproveitar o CSF persistido cobre outro mecanismo. Execução e mordida ORM **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:234`, `app/ponto/tests/test_csf_turno_sem_marcos.py:342`, `app/ponto/tests/test_csf_turno_sem_marcos.py:368`, `app/chamados/models.py:315`, `c14/opus/laudo.md:4`. |
| **R6** | As duas variantes conferem `cods`, protestos relidos, retenção, IDs novos, chamada ao E2 real e `processado_em` para cada ID da primeira lavra. O segundo `cods` é a leitura do mesmo `out`. A pergunta aberta adicional segura o chamado no gate, retirando o fecho ordinário que os casos da c14 exigiam. A cobertura desse fecho passou ao dublê de R2. Execução e mordida ORM **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:271`, `app/ponto/tests/test_csf_turno_sem_marcos.py:308`, `app/ponto/tests/test_csf_turno_sem_marcos.py:325`, `app/ponto/tests/test_adesao_cartorio_memoria.py:329`, `c14/opus/laudo.md:4`. |

### (e) FILA — `cods` pode descrever a passada anterior

**Zero `except` novos** no diff fornecido. O erro da consulta nova propaga. Os fallbacks novos são de carregamento: anotação ausente permite pré-carregar chamados, e `chamados=None` leva à consulta no corpo quando há adesão. `None` no veto já significa dia indecidível. Os predicados novos selecionam candidatos com autoridades existentes, e a reclassificação volta ao mesmo suprajuiz. As escritas persistidas passam pelas portas existentes. `app/ponto/services/cartorio.py:1016`, `app/ponto/services/cartorio.py:1396`, `app/ponto/services/cartorio.py:1564`, `app/chamados/services/fio.py:1470`, `app/ponto/services/cartorio.py:1581`, `app/ponto/services/cartorio.py:1976`, `app/chamados/reconciliador.py:699`.

| Campo | Quem escreve → quem lê |
|---|---|
| `Batida.colaborador_id`, `timestamp`, `retratada_em`; primeira batida e `adesao` | Registro, retratação e restauração → `batidas_apuraveis` → `primeira_batida` → cartório e suprajuiz. `app/ponto/registro_batida.py:118`, `app/ponto/registro_batida.py:287`, `app/ponto/registro_batida.py:305`, `app/ponto/turnos.py:2960`, `app/ponto/services/adesao.py:30`, `app/ponto/services/cartorio.py:1278`, `app/ponto/services/cartorio.py:1434`. |
| Célula `pk`, colaborador, `data`, `dna`, `trabalha`, vínculo; colaborador `empresa`, `data_demissao`, `isento_ponto`; corte da empresa | Cadastro e portas de geração/edição → cartório, juiz do fato, classificador e janela de K6. `app/colaboradores/services/colaborador.py:126`, `app/colaboradores/views.py:182`, `app/colaboradores/views.py:556`, `app/ponto/portas/celula.py:293`, `app/ponto/portas/celula.py:655`, `app/ponto/services/cartorio.py:1216`, `app/ponto/services/cartorio.py:1561`, `app/chamados/juizes.py:100`, `app/ponto/janelas.py:36`. |
| Chamado `pk`, `celula_id`, `modulo_origem`, `subcategoria`, `contexto_json`, `status_local`, `resolvido_em`, `via_encerramento`; `_tem_chamado_vivo_de_batida` | Emissor/portas de nascimento e atualização de marcos gravam os insumos. `_gravar_estado` grava a transição. Catálogo, cartório, gate e S143 leem. O `Exists` do avulso produz a anotação transitória que `julgar_colab` lê. `app/ponto/management/commands/processar_alertas_avancados.py:121`, `app/ponto/management/commands/detectar_ausencias.py:544`, `app/chamados/models.py:233`, `app/ponto/services/cartorio.py:132`, `app/ponto/services/cartorio.py:964`, `app/chamados/models.py:683`, `app/chamados/signals.py:91`, `app/ponto/services/cartorio.py:2163`, `app/ponto/services/cartorio.py:1020`. |
| Pergunta `pk`, `disputa_id`, `celula_id`, `chamado_destino_id`, `motivo`, `instancia_marco`, `conversa`, `data_evento`; disputa `fechada_em` | Nascimento, reuso, reaponte, rechaveamento e `DisputaSupervisao.fechar` → candidato, F6, gate, E2 e S143. `data_evento` tem dois significados declarados: dia do turno no fato e dia civil na conversa. F6 exclui a data da conversa. `app/chamados/models.py:2191`, `app/chamados/models.py:3271`, `app/chamados/models.py:3318`, `app/chamados/services/fio.py:950`, `app/chamados/services/fio.py:1084`, `app/chamados/services/fio.py:1194`, `app/chamados/juizes.py:339`, `app/ponto/services/cartorio.py:982`, `app/chamados/services/fio.py:1517`, `app/chamados/services/disputa_emissao.py:2044`. |
| Resposta, validação, `materializada_em`, `materializada_por_id`, `via_resolucao`, decisões e `veredito_lavrado`/`julgado_em`/`janela_expira_em` | Emissão/validação e carimbo gravam a projeção pela porta da pergunta e `DecisaoPergunta.registrar`. S2 calcula seus três campos e grava por `save` ou pela porta de lote. C6, O168, E2 e a tarefa do dia leem. `app/chamados/services/disputa_emissao.py:1532`, `app/chamados/services/validacao.py:164`, `app/chamados/models.py:3420`, `app/chamados/models.py:3523`, `app/chamados/veredito_lavrado.py:240`, `app/chamados/veredito_lavrado.py:254`, `app/chamados/juizes.py:1502`, `app/ponto/supra_juiz.py:573`, `app/chamados/reconciliador.py:747`, `app/chamados/services/tarefa_do_dia.py:440`. |
| `cods`, `ata`, `veredito`, `veredito_via`, `veredito_em`, `protestos`, status, `julgada_em`, `impressao`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em` | Suprajuiz → cartório → `lavrar_veredito`/`carimbar`. O cartório usa `cods` para classificação e para escolher dias da fábrica. C6/E2 leem a célula; a folha deriva a retenção de veredito/protestos e `o_que_segura` a publica. A divergência de `cods` no ramo sem adesão está em (a). `app/ponto/supra_juiz.py:480`, `app/ponto/services/cartorio.py:1104`, `app/ponto/services/cartorio.py:1584`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1231`, `app/folha/export.py:1409`, `app/folha/fora_da_folha.py:302`. |
| `hoje`/`agora`, memo K6, filas e contador de proteção | Bordas fornecem os instantes. Corpo e vigia alimentam o memo. O corpo escreve `julgadas`, `reconciliados`, `rejulgar`, `_adiados_pela_lampada` e `csf_competencia_protegida`; o orquestrador consome as filas, o comando e os REDs leem os contadores. O contador agrega veto por entrega ou por data indecidível e pode subir em dry-run. `app/ponto/management/commands/processar_cartorio.py:38`, `app/ponto/services/cartorio.py:1061`, `app/ponto/services/cartorio.py:1576`, `app/ponto/services/cartorio.py:1645`, `app/ponto/services/cartorio.py:1695`, `app/chamados/services/vigia_fio.py:849`, `app/ponto/management/commands/processar_cartorio.py:66`. |
| TXT, retrato, trilha, `EventoCelula` e `processado_em` | `ExportacaoDominio.registrar`/`invalidar` → K6. Comando do retrato → `linhas`/`lavrado_em`. `core.observ.evento` → auditoria. A porta da célula insere os eventos; o consumidor lê os pendentes e atualiza `processado_em` ou `tentativas`/`erro`. Os REDs fotografam esses registros. `app/folha/views.py:305`, `app/folha/models.py:143`, `app/folha/export.py:685`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/core/observ.py:94`, `app/ponto/portas/celula.py:981`, `app/chamados/reconciliador.py:1389`, `app/chamados/reconciliador.py:1547`, `app/ponto/tests/test_csf_turno_sem_marcos.py:261`. |

### (f) SEM ACHADO — antecipação da B2b

O selo executado confirmou **zero referências de produção ao coletor**, `RETIDA` e `reter_se_vetada` nas duas portas previstas, três chamadores de F6 e seis de `registrar_retencao`, todos sem `alvo`. O cartório é o terceiro leitor de F6, conforme o item 4 do aval. O E2 mantém a assinatura `(colab)` e o cartório usa a chamada existente, sem abrir cerca própria. Ligar o coletor segue na **FILA E4C-F1-B2b**. `leis_do_fim_da_tarde_2911_1630.txt:1`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/ponto/tests/test_adesao_cartorio_memoria.py:292`, `app/ponto/tests/test_adesao_cartorio_memoria.py:582`, `app/ponto/services/cartorio.py:1068`, `app/chamados/reconciliador.py:629`.

## 29/11 19:08 · sessao 9b12905a03ce · RAMO2-HERANCA-VAO · leitura · origem=Code

A lista mensal inclui os IDs com virada em qualquer lado. Quando falta o registro do outro lado, a contagem é zero. Os diagnósticos por colaborador exibem IDs e contagens. `logs/sombra/herancadiff_compara_c7.py:40`, `logs/sombra/herancadiff_compara_c7.py:87`, `logs/sombra/herancadiff_compara_c7.py:91`, `logs/sombra/herancadiff_compara_c7.py:93`

O tamanho do universo com virada e o RC da nova versão com os dumps reais seguem [nao verificado].

```python
import argparse
import json
from pathlib import Path

ANO = 2026
MESES = (11, 12)
EMPRESAS = [2, 3, 4]
ARQUIVO_MOTOR = "/app/ponto/motor_calculo_v2.py"
MD5_C7 = "3a972f6d7a7d17aeb1c258330ff4be43"


def ler(rotulo, mes):
    caminho = Path("logs/sombra") / f"herancadiff_{rotulo}_{mes:02d}.json"
    with caminho.open(encoding="utf-8") as entrada:
        dump = json.load(entrada)
    if (dump["rotulo"], dump["ano"], dump["mes"], dump["empresas"]) != (
        rotulo, ANO, mes, EMPRESAS,
    ):
        raise ValueError(f"Identificação incorreta: {caminho}")
    if dump["banco"] != "sombra" or dump["arquivo"] != ARQUIVO_MOTOR:
        raise ValueError(f"Banco ou módulo fora da sombra: {caminho}")
    if dump["colabs"] != len(dump["dados"]) or not dump["dados"]:
        raise ValueError(f"Universo vazio ou contagem inválida: {caminho}")
    return dump


def comparar(mes, antes, depois):
    dados_a = antes["dados"]
    dados_d = depois["dados"]
    ids_a, ids_d = dados_a.keys(), dados_d.keys()
    mesmo_universo = ids_a == ids_d
    ids_virada_a = {
        cid for cid, dado in dados_a.items()
        if dado["dias_virada"] or dado["virada_borda_seguinte"]
    }
    ids_virada_d = {
        cid for cid, dado in dados_d.items()
        if dado["dias_virada"] or dado["virada_borda_seguinte"]
    }
    ids_virada = ids_virada_a | ids_virada_d
    fm_a = antes["fm_antes"] == antes["fm_depois"]
    fm_d = depois["fm_antes"] == depois["fm_depois"]
    mesmo_fm_base = antes["fm_antes"] == depois["fm_antes"]
    motores_diferem = antes["motor_md5"] != depois["motor_md5"]
    c7_confere = depois["motor_md5"] == MD5_C7

    print(f"\n{mes:02d}/{ANO}")
    print(f"FM intacto ANTES={fm_a} DEPOIS={fm_d} FM-base igual={mesmo_fm_base}")
    print(f"motor_md5 ANTES={antes['motor_md5']} ({antes['arquivo']}) "
          f"DEPOIS={depois['motor_md5']} ({depois['arquivo']}) "
          f"diferem={motores_diferem} c7_confere={c7_confere}")
    print(f"Universo ANTES={len(ids_a)} DEPOIS={len(ids_d)} IDs iguais={mesmo_universo}")
    if not mesmo_universo:
        print(f"IDs só ANTES={sorted(ids_a - ids_d, key=int)} "
              f"só DEPOIS={sorted(ids_d - ids_a, key=int)}")
    print(f"Universo COM virada ANTES={len(ids_virada_a)} "
          f"DEPOIS={len(ids_virada_d)} IDs iguais={ids_virada_a == ids_virada_d}")

    grupos = {"SEM virada": [], "COM virada": []}
    metadados = ("empresa", "janela", "dias_virada", "virada_borda_seguinte")
    contexto_divergente = []
    campos_comparados = {}
    ausente = {"campo_ausente": True}

    for cid in sorted(ids_a & ids_d, key=int):
        a, d = dados_a[cid], dados_d[cid]
        contexto_a = {chave: a[chave] for chave in metadados}
        contexto_d = {chave: d[chave] for chave in metadados}
        if contexto_a != contexto_d:
            contexto_divergente.append(int(cid))

        campos_a, campos_d = a["campos"], d["campos"]
        campos = campos_a.keys() | campos_d.keys()
        campos_comparados[cid] = len(campos)
        mudancas = 0
        for campo in sorted(campos):
            valor_a = campos_a.get(campo, ausente)
            valor_d = campos_d.get(campo, ausente)
            if json.dumps(valor_a, sort_keys=True) != json.dumps(valor_d, sort_keys=True):
                mudancas += 1

        if mudancas:
            grupo = "COM virada" if cid in ids_virada_d else "SEM virada"
            grupos[grupo].append((int(cid), mudancas))

    for cid in sorted(ids_virada, key=int):
        print(f"COM virada id={int(cid)} campos_comparados={campos_comparados.get(cid, 0)}")
    for grupo, colaboradores in grupos.items():
        print(f"{grupo}: {len(colaboradores)} colaboradores com mudança")
        for cid, mudancas in colaboradores:
            print(f"id={cid} campos_com_mudanca={mudancas}")
    for cid in contexto_divergente:
        print(f"Contexto de vínculo divergente id={cid}")

    valido = all((fm_a, fm_d, mesmo_fm_base, motores_diferem, c7_confere, mesmo_universo,
                  not contexto_divergente, not grupos["SEM virada"]))
    return valido, bool(ids_virada)


parser = argparse.ArgumentParser()
parser.add_argument("antes")
parser.add_argument("depois")
args = parser.parse_args()

resultados = []
universos_com_virada = []
motores = set()
for mes in MESES:
    a, d = ler(args.antes, mes), ler(args.depois, mes)
    valido, tem_virada = comparar(mes, a, d)
    resultados.append(valido)
    universos_com_virada.append(tem_virada)
    motores.add((a["motor_md5"], d["motor_md5"]))
if len(motores) != 1:
    print("Os MD5 de um mesmo lado variam entre competências.")
    resultados.append(False)
if not any(universos_com_virada):
    print("Universo COM virada vazio em todas as competências.")
    resultados.append(False)

raise SystemExit(0 if all(resultados) else 1)
```

## 29/11 19:04 · sessao 3fae2415ca13 · N-PELA-MEDIDA · leitura · origem=Code

## N4-CONTRATO-V2-2911-1855 · rascunho para o Opus

**CPUSET.** Na cópia, `:785` antecede o bloco de sonda. O construtor monta o argv em `:966–971`, envia `GO` em `:974` e o titular chama `Popen` com `pass_fds` e sessão própria. Leitura, censo, verificador e sonda usam o `timeout … codex … --sandbox read-only` de `:979–980`. Os dois lançamentos herdam a afinidade do pai. O anexo relata execução nos vCPU 0–3. A máscara efetiva em produção está [nao verificado]. [bin/codex_pergunta.sh:785](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:785) · [bin/codex_pergunta.sh:966](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:966) · [bin/codex_pergunta.sh:979](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:979) · [bin/codex_admissao.py:294](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_admissao.py:294)

O wrapper atual não executa `recursos.sh`. O diff extrai só o literal da atribuição versionada `TESTE_CPUSET` (`4-7`) e põe `taskset -c` antes de `timeout` nos dois ramos. A afinidade passa aos descendentes por herança. No construtor, o mesmo `Popen` entrega os descritores da vaga, da gêmea quando aplicável e da wt pela cadeia `taskset → timeout → codex`. O patch atua no executor do host. [bin/recursos.sh:41](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/recursos.sh:41) · [bin/codex_admissao.py:249](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_admissao.py:249) · [bin/codex_admissao.py:267](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_admissao.py:267) · [bin/codex_admissao.py:294](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_admissao.py:294)

**Portão atual.** Sob a meta-trava e com outra vaga viva, exige média `ldavg-5 ≤ 7` em `:635–636`, `load5 < nproc-2` em `:637–640`, hora fora de 06:00–07:30 com bordas fechadas em `:641–644`, último `STATUS 200` do helper sob `timeout 5` em `:645–646` e ausência de lançador legado sem lease de wt em `:647`. A recusa é `2 PORTAO`. `CODEX_TESTE_LOADAVG` troca o arquivo em `:549–556`, exclusivamente no cenário de selo. No selo, `TESTE_HM` é lido por `date`, `TESTE_NPROC` por `nproc`, `TESTE_SAR` por `sar`, e `TESTE_HEALTH`, `TESTE_HEALTH_SONO` e `TESTE_DOCKER_ARGV` pelo `docker` falso. O ambiente é montado em `:196–201`. [bin/codex_pergunta.sh:604](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:604) · [bin/codex_pergunta.sh:632](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:632) · [bin/codex_pergunta.sh:549](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:549) · [bin/tests/test_codex_n_vagas.sh:125](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_n_vagas.sh:125) · [bin/tests/test_codex_n_vagas.sh:159](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_n_vagas.sh:159) · [bin/tests/test_codex_n_vagas.sh:196](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_n_vagas.sh:196)

**Série e limite.** O Gunicorn do core já registra rota, status e duração `%(L)s` em `/app/logs/access-core.log`, com rotação às 00:12. O deploy e o helper atual usam o `Client` do Django e imprimem status. O `health_crawl` registra status e contagens, e `selo_paginas_500.sh` conta 5xx. O comentário do wrapper registra uma medição HTTPS histórica. As amostras e o p95 vivo estão [nao verificado]. [app/gunicorn.core.conf.py:40](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/app/gunicorn.core.conf.py:40) · [app/gunicorn.core.conf.py:89](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/app/gunicorn.core.conf.py:89) · [app/config/crons.py:359](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/app/config/crons.py:359) · [bin/deploy.sh:395](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/deploy.sh:395) · [bin/codex_health.sh:8](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_health.sh:8) · [app/core/management/commands/health_crawl.py:43](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/app/core/management/commands/health_crawl.py:43) · [bin/selo_paginas_500.sh:15](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/selo_paginas_500.sh:15) · [bin/codex_pergunta.sh:16](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:16)

Escolha do rascunho: medir o tempo total HTTPS pela rota que o Caddy encaminha ao core. Antes da rajada, o Opus coleta uma amostra por minuto com o próprio helper do diff, em período saudável representativo, e publica por renomeação `logs/vagas/health.serie` na viva. Cada linha contém `status segundos`. O wrapper calcula `ceil(0,95 × n)` sobre as latências ordenadas dos `200` nas últimas 100 linhas, com piso de 20 amostras válidas. Série ausente ou insuficiente fecha as vagas extras. A janela e a guarda do legado continuam no bloco. [Caddyfile:8](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/Caddyfile:8) · [Caddyfile:32](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/Caddyfile:32) · [bin/codex_pergunta.sh:593](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:593) · [bin/codex_pergunta.sh:641](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_pergunta.sh:641)

**RED e leitores.** Com só os hunks do selo, rodar `SO_CASOS='carga health_lento cpuset' bash bin/tests/test_codex_n_vagas.sh` sobre o wrapper anterior. Os mutantes do diff recolocam `load5` e `sar`, neutralizam a recusa por latência e retiram `taskset` de cada ramo. O Codex falso lê `Cpus_allowed_list` de si e de um filho, com uma CPU escolhida de uma máscara inicial de pelo menos duas. `CLAUDE.md` descreve o portão, `test_codex_sonda.sh` cobra o helper e a chamada read-only, e os selos de wrapper e disjuntor montam cópias que agora precisam de `recursos.sh`. O ESTADO lê os cinco campos de `vagas.log`, cujo formato o diff preserva. [bin/tests/test_codex_n_vagas.sh:337](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_n_vagas.sh:337) · [bin/tests/test_codex_n_vagas.sh:1098](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_n_vagas.sh:1098) · [CLAUDE.md:416](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/CLAUDE.md:416) · [bin/tests/test_codex_sonda.sh:112](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_sonda.sh:112) · [bin/tests/test_codex_pergunta.sh:80](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_codex_pergunta.sh:80) · [bin/tests/test_disjuntor.sh:1626](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/tests/test_disjuntor.sh:1626) · [bin/codex_vagas_estado.py:30](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_vagas_estado.py:30)

`git apply --check` contra a cópia, `bash -n` e as provas isoladas do portão e de `taskset` com `pass_fds` passaram. O hash Git da cópia, o selo completo, a série real e o RELATO da primeira rajada com quatro vagas, por vCPU e `/health/`, ficam [nao verificado]. O teto na cópia é 4. **CHECK-DESEMPENHO** `consumir_eventos_celula` roda a cada minuto. Os ~90% de um núcleo são o valor do anexo, [nao verificado] em produção nesta sessão. [bin/codex_admissao.py:53](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_admissao.py:53) · [bin/codex_vagas.conf:1](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/bin/codex_vagas.conf:1) · [app/config/crons.py:394](/home/ronald/codex_ws/ca25f1051baa004866de0c3557dff87860e57bf1/app/config/crons.py:394)

```diff
diff --git a/bin/codex_pergunta.sh b/bin/codex_pergunta.sh
--- a/bin/codex_pergunta.sh
+++ b/bin/codex_pergunta.sh
@@ -67,6 +67,6 @@
 #       construtor termina com `CODEX_RESULTADO rc=<rc> motivo=<MOTIVO>` (CENSO-RC); rc bruto 2 ou 75 do executor sem
-#       evidencia de limite = 1 FALHA_EXECUCAO. Com OUTRA vaga viva, entrar exige o PORTAO, lido na abertura: load5 (2o campo de /proc/loadavg) <
-#       nproc-2; fora de 06:00-07:30 (`date`, bordas fechadas); media do dia do ldavg-5 (`sar -q`) <= 7 (o DESLIGADOR: acima,
-#       volta a 1 vaga sozinho); /health/ do saas_core = 200 em 5 s (o caminho do prova() do deploy); k=1 presa so pelo [nao verificado]
-#       lancador legado = recusa (ele nao toma lease de wt). UMA chamada por wt (aval WRAPPER-N-VAGAS-ENTRA-V2): o titular
+#       evidencia de limite = 1 FALHA_EXECUCAO. Com OUTRA vaga viva, entrar exige o PORTAO, lido na abertura:
+#       fora de 06:00-07:30 (bordas fechadas) e /health/ do saas_core HTTP 200 com latencia <= p95 da serie de referencia
+#       em logs/vagas/health.serie; k=1 presa so pelo lancador legado = recusa (ele nao toma lease de wt).
+#       UMA chamada por wt (aval WRAPPER-N-VAGAS-ENTRA-V2): o titular
 #       tambem segura flock no DIRETORIO da wt (o inode decide, nao o caminho; vai ao executor por pass_fds como a vaga);
@@ -548,10 +548,2 @@
   [[ "$META_S" =~ ^[1-9][0-9]{0,2}$ ]] || _recusa2 "meta_timeout_s='$META_S' fora de 1..999 (conf de main)"   #V:meta_s
-  # /proc/loadavg e a fonte do load5; o selo troca por CODEX_TESTE_LOADAVG, que so vale com a raiz do script FORA de repo
-  #   git e fora da viva de prod (a raiz temporaria do selo): em qualquer arvore real o override recusa, nunca vale calado
-  LOADAVG_F=/proc/loadavg
-  if [ -n "${CODEX_TESTE_LOADAVG:-}" ]; then
-    { ! git -C "$R" rev-parse --git-dir >/dev/null 2>&1 && [ "$(realpath -m "$VIVO")" != /home/ronald/saas-hasner ]; } \
-      || _recusa2 "CODEX_TESTE_LOADAVG so vale no selo (raiz $R dentro de repo git ou viva de prod)"                  #V:teste_guarda
-    LOADAVG_F="$CODEX_TESTE_LOADAVG"
-  fi
   # (3) pausa ANTES de qualquer escrita
@@ -633,10 +625,4 @@
   _portao() {
-    local sar_ld l5 np hm h
-    sar_ld="$(LC_ALL=C sar -q 2>/dev/null | awk '$1=="Average:" {print $(NF-2); exit}')"
-    { [[ "$sar_ld" =~ ^[0-9]+([.][0-9]+)?$ ]] && awk -v x="$sar_ld" 'BEGIN {exit !(x <= 7)}'; } || _recusa_portao "desligador: media do dia do ldavg-5 (sar -q) '${sar_ld:-ilegivel}' > 7 ou sem dado: 1 vaga so"   #V:desligador
-    l5="$(awk '{print $2}' "$LOADAVG_F" 2>/dev/null)"                                                                 #V:carga
-    np="$(nproc 2>/dev/null)"
-    { [[ "$l5" =~ ^[0-9]+([.][0-9]+)?$ ]] && [[ "$np" =~ ^[0-9]+$ ]] && awk -v l="$l5" -v n="$np" 'BEGIN {exit !(l < n-2)}'; } \
-      || _recusa_portao "load5 ${l5:-ilegivel} nao e < nproc-2 (nproc ${np:-ilegivel})"                               #V:carga
-    hm="$(date +%H%M)"
+    local hm h lat limite
+    hm="$(date +%H%M)"   #V:janela
     [[ "$hm" =~ ^[0-9]{4}$ ]] || _recusa_portao "janela 06:00-07:30: hora ilegivel ('$hm')"                            #V:janela
@@ -644,4 +630,14 @@
     { [ "$hm" -lt 600 ] || [ "$hm" -gt 730 ]; } || _recusa_portao "janela 06:00-07:30 (agora $hm, bordas fechadas)"   #V:janela
-    h="$(timeout 5 "$R/bin/codex_health.sh" 2>/dev/null | sed -n 's/^STATUS //p' | tail -1)"   #V:health
-    [ "$h" = 200 ] || _recusa_portao "/health/ do saas_core = '${h:-sem resposta em 5 s}' (prova do deploy, so 200 passa)"   #V:health [nao verificado]
+    h="$(timeout 5 "$R/bin/codex_health.sh" 2>/dev/null)" || _recusa_portao "/health/ do saas_core: sonda falhou ou passou de 5 s"   #V:health [nao verificado]
+    [[ "$h" =~ ^200\ [0-9]+[.][0-9]+$ ]] || _recusa_portao "/health/ do saas_core: esperado HTTP 200 com latencia (recebi '$h')"   #V:health
+    lat="${h#* }"
+    # Mesma sonda HTTPS no portao e na referencia. Janela de ate 100 registros, p95 por posto.
+    [ -f "$VV/health.serie" ] && [ ! -L "$VV/health.serie" ] || _recusa_portao "/health/ do saas_core: serie de referencia ausente"
+    limite="$(tail -n 100 "$VV/health.serie" |
+      LC_ALL=C awk 'NF==2 && $1=="200" && $2 ~ /^[0-9]+[.][0-9]+$/ {print $2}' |
+      LC_ALL=C sort -n |
+      awk '{a[NR]=$0} END {if (NR<20) exit 1; print a[int((95*NR+99)/100)]}')" \
+      || _recusa_portao "/health/ do saas_core: serie de referencia ilegivel ou com menos de 20 respostas 200"
+    LC_ALL=C awk -v x="$lat" -v p="$limite" 'BEGIN {exit !(x <= p)}' \
+      || _recusa_portao "/health/ do saas_core: latencia ${lat}s acima do p95 ${limite}s"   #V:health_lento
     [ "$_LEG" = 0 ] || _recusa_portao "construtor.vaga presa pelo lancador legado (k=1 sem lease de wt): uma chamada por wt nao se prova contra ele"   #V:gemea_nao_sei
@@ -930,2 +926,5 @@
 rm -f "$RP.novo.$$"; NOVA="$DADOS/novo"; [ "$PAPEL" != construtor ] || NOVA="$RESPOSTA.novo.$$"; rm -f "$NOVA"
+# Le so o valor literal da declaracao em recursos.sh, sem executar o arquivo.
+_CPUSET="$(sed -nE 's/^TESTE_CPUSET=\$\{TESTE_CPUSET:-([0-9]+(-[0-9]+)?(,[0-9]+(-[0-9]+)?)*)\}$/\1/p' "$R/bin/recursos.sh")" \
+  && [[ -n "$_CPUSET" && "$_CPUSET" != *$'\n'* ]] || _trava_quebrada "TESTE_CPUSET ilegivel em $R/bin/recursos.sh"
 if [ "$PAPEL" = construtor ]; then
@@ -964,5 +963,6 @@
   # o EXECUTOR sobe pelo titular da lease (GO): stdin/stdout/stderr e argv num arquivo NUL; pass_fds = SO a vaga
+  _PIN_CONSTRUTOR=(taskset -c "$_CPUSET")   #V:cpu_construtor
   _ARGV="$(mktemp)" || { MOTIVO=FALHA_OPERACIONAL; echo "mktemp falhou" >&2; exit 3; }
   printf '%s\0' "$CAB" "$JLP" "$ELP" \
-  timeout -k "$_KILL_S" "$TIMEOUT" codex --ask-for-approval never exec --skip-git-repo-check --sandbox workspace-write \
+    "${_PIN_CONSTRUTOR[@]}" timeout -k "$_KILL_S" "$TIMEOUT" codex --ask-for-approval never exec --skip-git-repo-check --sandbox workspace-write \
     -c sandbox_workspace_write.network_access=false -c sandbox_workspace_write.exclude_slash_tmp=true \
@@ -978,3 +978,4 @@
 else
-timeout "$TIMEOUT" codex --ask-for-approval never exec --skip-git-repo-check --sandbox read-only \
+_PIN_LEITURA=(taskset -c "$_CPUSET")   #V:cpu_leitura
+"${_PIN_LEITURA[@]}" timeout "$TIMEOUT" codex --ask-for-approval never exec --skip-git-repo-check --sandbox read-only \
   -c model_reasoning_effort=high -C "$WS" --json -o "$NOVA" - < "$CAB" >&"$JF" 2>&"$EF" {LDF}<&- {RDF}<&- {CHFD}>&- {JF}>&- {EF}>&-
diff --git a/bin/codex_health.sh b/bin/codex_health.sh
--- a/bin/codex_health.sh
+++ b/bin/codex_health.sh
@@ -1,9 +1,4 @@
 #!/usr/bin/env bash
-# HELPER de health do PORTAO do construtor Codex (WRAPPER-N-VAGAS volta 3; r.txt "Helper do wrapper mede status e rc em
-# separado", S1 "selo de forma com consulta no helper"). O wrapper bin/codex_pergunta.sh NAO toca container nem
-# manage.py (selo bin/tests/test_codex_sonda.sh): a consulta mora aqui, e o wrapper so le a linha.
-# Mesmo caminho do prova() do bin/deploy.sh: rota /health/ do saas_core com o host do tenant, pelo Client do Django.
-# Saida: a do shell do Django, com a linha `STATUS <codigo http>` (o wrapper le so ela; nada = sem resposta); rc = o do
-#   docker exec. O prazo (5 s) e do chamador: `exec` para que o `timeout` dele alcance o proprio docker, sem filho orfao.
-exec docker exec saas_core python manage.py shell --command "from django.test import Client
-print('STATUS', Client(HTTP_HOST='juliani.hasner.com.br').get('/health/').status_code)"
+# Sonda HTTPS do core para o portao e sua serie de referencia (codigo HTTP e segundos).
+exec curl -q --noproxy '*' --silent --show-error --max-time 5 --output /dev/null \
+  --write-out '%{http_code} %{time_total}\n' https://juliani.hasner.com.br/health/
diff --git a/CLAUDE.md b/CLAUDE.md
--- a/CLAUDE.md
+++ b/CLAUDE.md
@@ -415,4 +415,4 @@
      (prazo `meta_timeout_s`, nunca espera vaga); sem vaga = 75 SEM_VAGA; toda saida termina com
-     `CODEX_RESULTADO rc=<rc> motivo=<MOTIVO>`; com outra vaga viva so entra quem passa o PORTAO lido na abertura (load5 < nproc-2, fora de 06:00-07:30, media do
-     dia do ldavg-5 <= 7, /health/ do saas_core 200 em 5 s); UMA chamada por wt (o titular segura tambem flock no diretorio da wt; presa = 2 MESMA_WT); arquivo em comum entre wts diferentes e conduta do Code (RAIAS item 1) e o merge acusa no pouso (L-107); trilha [nao verificado]
+     `CODEX_RESULTADO rc=<rc> motivo=<MOTIVO>`. Com outra vaga viva, o PORTAO exige hora fora de 06:00-07:30 (bordas fechadas) e /health/ do saas_core HTTP 200 com tempo total ate o p95 da serie da mesma sonda em `logs/vagas/health.serie`.
+     O executor de cada papel roda com o TESTE_CPUSET de `bin/recursos.sh`. UMA chamada por wt (o titular segura tambem flock no diretorio da wt; presa = 2 MESMA_WT); arquivo em comum entre wts diferentes e conduta do Code (RAIAS item 1) e o merge acusa no pouso (L-107); trilha
      `logs/codex/vagas.log`, leitor `bin/codex_vagas_estado.py`, selo `bin/tests/test_codex_n_vagas.sh`; o opus
diff --git a/bin/tests/test_codex_n_vagas.sh b/bin/tests/test_codex_n_vagas.sh
--- a/bin/tests/test_codex_n_vagas.sh
+++ b/bin/tests/test_codex_n_vagas.sh
@@ -7,10 +7,7 @@
 #   `meta_timeout_s` do mesmo blob; com OUTRA vaga viva so entra quem passa o PORTAO, lido NA ABERTURA:
-#   load5 (2o campo de /proc/loadavg) < nproc-2, fora de 06:00-07:30 (bordas fechadas), media do dia do ldavg-5 (sar) <= 7,
-#   /health/ do saas_core = 200 em 5 s (caminho do prova() do deploy); V2: uma chamada por wt (lease do diretorio) [nao verificado]
+#   fora de 06:00-07:30 (bordas fechadas), /health/ HTTP 200 com latencia ate o p95 da serie; uma chamada por wt (lease do diretorio)
 #   (k=1 presa so pela gemea = "nao sei" = recusa: a gemea nao tem registro).
 #   Trilha logs/codex/vagas.log (hora obra pid k abriu|fechou), leitor bin/codex_vagas_estado.py (ESTADO).
-# Raiz temporaria, Codex FALSO no PATH (bloqueia ate um arquivo de soltura quando pedido) e nproc/sar/docker FALSOS, mais
-#   date FALSO so no `+%H%M` da janela: a carga e o saas_core nunca sao os de verdade; o relogio real ainda e lido no
-#   `date +%s` do c_health e no `time.strftime` da projecao (verif_v5 P5). /proc/loadavg sai de CODEX_TESTE_LOADAVG, que o wrapper so
-#   aceita fora de repo git e fora da viva de prod (#V:teste_guarda).
+# Raiz temporaria, Codex e sonda HTTPS falsos. Afinidade real, lida do kernel pelo Codex falso e pelo seu filho.
+# date falso so em +%H%M. A carga e o docker falsos permitem a rodada RED contra o wrapper anterior.
 # MUTANTES: cada guarda `#V:<nome>` do wrapper e neutralizada, uma por vez; o caso dela TEM de ficar VERMELHO com a FALHA
@@ -41,2 +38,4 @@
 cp "$W_ORIG" "$T/orig.sh"; cp "$W_ORIG" "$T/root/bin/codex_pergunta.sh"; W="$T/root/bin/codex_pergunta.sh"
+CPU_SELO="$(python3 -I -c 'import os; a=sorted(os.sched_getaffinity(0)); assert len(a)>1, "selo precisa de duas CPUs permitidas"; print(a[0])')" || exit 1
+printf 'TESTE_CPUSET=${TESTE_CPUSET:-%s}\n' "$CPU_SELO" > "$T/root/bin/recursos.sh"
 # disjuntor: o `--censo` e FALSO (grava nada; recusa rc 1 com root/censo_recusa) e o IMPORT e o REAL (o coletor de briefs
@@ -92,2 +91,3 @@
 _prov
+{ for _i in $(seq 18); do echo '200 0.080'; done; printf '%s\n' '200 0.100' '200 0.800'; } > "$VV/health.serie"
 # fd de VAGA visto por git/python3 (nunca deve ser): os shims gravam em $SHIM_FD.<bin> e seguem pelo binario real
@@ -108,2 +108,4 @@
 echo $$ > "$CAPTURA.pid"
+awk '/^Cpus_allowed_list:/ {print $2}' "/proc/$$/status" > "$CAPTURA.cpu"
+awk '/^Cpus_allowed_list:/ {print $2}' /proc/self/status >> "$CAPTURA.cpu"
 # v13 (mata): TERM_LENTO=1 = o executor leva 1 s para morrer no TERM e marca $CAPTURA.morto: quem espera o RC o ve antes de sair
@@ -179,2 +181,13 @@
 FK
+cat > "$T/fakebin/curl" <<'FK'
+#!/usr/bin/env bash
+if [ -n "${SHIM_FD:-}" ]; then
+  for f in /proc/$$/fd/*; do
+    case "$(readlink "$f" 2>/dev/null)" in *construtor.vaga*|*/vagas/vaga.*) echo curl >> "$SHIM_FD.curl";; esac
+  done
+fi
+[ "${@: -1}" = https://juliani.hasner.com.br/health/ ] || exit 9
+[ -z "${TESTE_HEALTH_SONO:-}" ] || /usr/bin/sleep "$TESTE_HEALTH_SONO" </dev/n

[truncado em 20000 de 27879 caracteres]

## 29/11 19:03 · sessao 79973ba496c3 · CUSTO-DE-COORDENACAO · leitura · origem=Code

## Mapa no HEAD

| Campo ou evento | Quem escreve e quem lê |
|---|---|
| `reprovados` | `decide_b3` acrescenta IDs de verificadores finais reprovados e lê a contagem para armar. A migração do limiar, a liberação e o rearme esvaziam a lista. `rearma_b3` também a lê para arquivar os IDs. `bin/disjuntor.py:801–818, :844–858, :1003–1024, :1043–1047, :1123–1127` |
| `disparado` | `decide_b3` inicializa, arma, consulta e baixa. `rearma_b3` inicializa ou baixa. O merge lê o resultado de `estado_b3`, que chama o mesmo juiz. O Stop usa o resultado para avisar. `bin/disjuntor.py:1003–1049, :1084–1101, :1118–1127, :1318–1332` · `bin/commit_msg.sh:33–41` · `bin/hook_stop_fila1.py:1506–1514` |
| `rearmado` | `_migra_limiar` e `rearma_b3` arquivam IDs. `decide_b3` lê a lista para excluir reprovações e voltas Codex já tratadas. `bin/disjuntor.py:813–817, :1003–1014, :1123–1127` |
| `topo_no_disparo` | `_fotografa` grava hashes das linhas observadas, ou `None` quando a fotografia é ilegível. `decide_b3` pede fotografia tardia quando falta e recusa linha já presente no disparo. `bin/disjuntor.py:821–841, :1032–1042` |
| `codex` | `decide_b3` recalcula pela trilha de triagem e lê a contagem. `_triagens` lê a lista gravada para detectar perda da fonte. Liberação e rearme arquivam e limpam os IDs. `bin/disjuntor.py:931–967, :1009–1023, :1043–1047, :1123–1127` |
| `REARMA B3` | `--rearma-b3` chama `rearma_b3`. O callback grava a linha depois do JSON, sob a trava. O nome vem de `$USER`. A decisão lê estado e RELATO. O placar lê `LIBERA`, e sua lista de eventos não inclui `REARMA`. `bin/disjuntor.py:203–210, :345–395, :991–997, :1131–1140, :2594–2623, :2997–3000` |

- **PAREI.** A PARADA 4 manda publicar a reprovação no topo. A cópia contém `PAREI: ! <obra> B3` na linha 7, fora das duas primeiras linhas úteis. O Stop testa `PAREI:` na primeira linha útil e cruza com o item em curso. O handoff procura até o primeiro `##` e consulta o Stop para o veredito. O alarme de ociosidade ainda busca `PAREI:` por substring nas primeiras 40 linhas, inclusive dentro de `RESPONDIDA`. `CLAUDE.md:277–292` · `app/docs/RELATO.md:1–7` · `bin/hook_stop_fila1.py:500–538, :1533–1578` · `bin/handoff_sessao.sh:94–142` · `bin/alarme_sessao_ociosa.py:119–145`
- **Liberação hoje.** `linhas_libera_b3` lê `DESENHO` e `ERRO-BOBO` nas duas linhas úteis do RELATO. Exige lei, pergunta e sítio válido para `DESENHO`, e motivo para `ERRO-BOBO`. `decide_b3` verifica foto, mtime e consumo. A trilha recebe `LIBERA` como consequência. O RELATO contém exemplos de `ERRO-BOBO` transcrito de aval. `bin/disjuntor.py:734–762, :770–798, :1032–1049` · `app/docs/RELATO.md:33–43`
- **Laudo hoje.** Para armar, o B3 lê `agent-*.jsonl` com `.meta.json` de `agentType=verificador`. Identifica obra e leitura final pelo primeiro prompt e lê o prefixo do `SubagentHandback`. Para merge com `bin/` ou migrations, a porta procura `APROVA-DIFF <obra> guardado=<sha256>` em qualquer arquivo regular direto de `logs/<OBRA>/final/`. `laudo.md` é um nome usado no RELATO, sem exigência desse nome no leitor. A fronteira do wrapper reserva a pasta contra saída do Codex e declara que isso não prova autoria do opus. O leitor do B3 na cópia não extrai nem grava classe `ACHADO|DESENHO`. `bin/disjuntor.py:443–471, :654–676, :844–858, :1003–1008, :1335–1455` · `bin/codex_pergunta.sh:151–170` · `app/docs/RELATO.md:16324`

## Rascunho para o opus

A primeira linha da entrega passa a valer por igualdade literal com `APROVADO` para a liberação automática. O opus que reprova escreve a classe e o OID da árvore revisada na segunda linha. O novo opus entrega `ERRO-BOBO` com a referência à reprovação e outro OID. O B3 exige evento de assistente `SubagentHandback`, modelo Opus, metadado de verificador final, mesma obra, outro ID e instante posterior. O escritor publica a linha no RELATO e o juiz reaproveita foto, mtime e consumo. Reprovação antiga sem classe, causas finais simultâneas ou limiar Codex também atingido ficam na via manual. `.claude/agents/verificador.md:2–7, :18` · `bin/disjuntor.py:654–676, :844–858, :1017–1049, :2175–2181`

O REARMA usa a mesma trava do estado e o escritor existente do RELATO. Guarda a operação pendente, grava a trilha com um identificador, prefixa o PAREI exato antes do primeiro `##` e conclui o estado. Se o ato for interrompido, o B3 continua retido até a repetição do comando, que reaproveita a mesma linha de trilha. O alarme passa a respeitar linha respondida. `bin/disjuntor.py:345–396, :1110–1140` · `app/core/esteira_vigia.py:846–862, :915–933` · `bin/handoff_sessao.sh:106–126` · `bin/alarme_sessao_ociosa.py:119–145`

**Fora do diff** ficam `bin/mao_unica.py`, `bin/commit_msg.sh` e a porta `APROVA-DIFF`. O aval humano de `DESENHO` segue pela via existente. **[nao verificado]** Logs e laudos reais, permissões efetivas dos transcripts contra escrita pelo mesmo usuário, formato emitido pelo harness instalado, correspondência do OID atestado com o merge fora de `APROVA-DIFF`, tempos do anexo e execução do RED, GREEN e mutantes. Conferi `git apply --check` contra os arquivos da cópia e a sintaxe Python e Bash em memória. A identidade Git da cópia com o hash informado fica **[nao verificado]**. `bin/mao_unica.py:220` · `bin/commit_msg.sh:33–41` · `bin/disjuntor.py:1313–1332, :1415–1455` · `CLAUDE.md:288–292, :305–311`

O selo tem um mutante por caso. Na base, `--red` exige falha de ACHADO, autoria da sessão, REARMA e repetição. Com a cura, a execução normal exige todos os controles verdes e todos os mutantes mortos. `bin/tests/test_b3_solta_sozinho.sh:1` no diff.

```diff
--- a/.claude/agents/verificador.md
+++ b/.claude/agents/verificador.md
@@ -18,1 +18,7 @@
 Saida: primeira linha APROVADO ou REPROVADO; depois no maximo 15 linhas, so os itens com problema, cada um com arquivo:linha e o porque. Sem elogio, sem resumo do que esta certo.
+
+Na entrega da LEITURA FINAL via SubagentHandback, use APROVADO ou REPROVADO exatamente na primeira linha.
+Se REPROVADO, escreva na segunda linha `CLASSE-REPROVACAO: ACHADO arvore=<oid da arvore revisada>`
+para a correcao de implementacao, ou `CLASSE-REPROVACAO: DESENHO arvore=<oid>` se exige decisao de desenho.
+Se APROVADO na volta curada de ACHADO, escreva na segunda linha `ERRO-BOBO <OBRA>: reprova=<id do agente que reprovou> arvore=<oid da arvore revisada>`.
+Confirme a arvore e a referencia da reprovacao antes de emitir a linha. Mantenha a entrega no SubagentHandback.
--- a/bin/alarme_sessao_ociosa.py
+++ b/bin/alarme_sessao_ociosa.py
@@ -138,2 +138,4 @@
     for l in topo:
+        if H is not None and H._ESTADO_TERMINAL.match(l.strip().lstrip('> ')):
+            continue
         if 'PAREI:' not in l or DE.LINHA_TOPO.match(l.strip()):
--- a/bin/disjuntor.py
+++ b/bin/disjuntor.py
@@ -10,4 +10,4 @@
   B2  LAPIDE (SIMPLIFICA-2211-1040): a fila 1 nao bloqueia mais o Stop, e o B2 so escapava daquele bloqueio.
-  B3  REPROVA-E-DESENHO (aval Ronald 31/10 12:4x, substitui o limiar 3 de 30/10): a 1a reprovacao do verificador em
-      LEITURA FINAL de uma obra PARA a obra -> o PreToolUse nega o proximo verificador final dela (e o Stop pede) ate o
+  B3  REPROVA-E-DESENHO: a 1a reprovacao do verificador em LEITURA FINAL arma o B3 da obra.
+      O B3 recusa apenas o merge de mao unica ate o
       topo do RELATO trazer UMA das duas linhas (`linhas_libera_b3`, o reconhecedor UNICO):
@@ -15,3 +15,3 @@
           (o `arquivo:linha` EXISTE na raiz do repo)
-        `ERRO-BOBO <obra>: <motivo>`
+        `ERRO-BOBO <obra>: reprova=<id> arvore=<oid>` (publicada de entrega estruturada do novo opus final) [nao verificado]
       escrita DEPOIS do disparo; a linha e CONSUMIDA uma vez (sha guardado) e a reprovacao seguinte dispara de novo.
@@ -202,9 +202,20 @@
 
+def _grava_trilha(cam, linha, unica=False):
+    os.makedirs(os.path.dirname(cam), exist_ok=True)
+    if unica and os.path.lexists(cam):
+        with _abre(cam, encoding='utf-8', newline='') as fh:
+            anterior = fh.read()
+        if linha in anterior.splitlines(keepends=True):
+            return
+        if anterior and not anterior.endswith('\n'):
+            linha = '\n' + linha
+    with _abre(cam, 'a', encoding='utf-8') as fh:
+        fh.write(linha)
+
+
 def trilha(evento, detalhe='', raiz=None):
     try:
-        cam = _cam(TRILHA, raiz)
-        os.makedirs(os.path.dirname(cam), exist_ok=True)
-        with _abre(cam, 'a', encoding='utf-8') as fh:
-            fh.write('%s %s %s\n' % (datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S'), evento,
-                                     ' '.join(str(detalhe).split())[:300]))
+        _grava_trilha(_cam(TRILHA, raiz), '%s %s %s\n' % (
+            datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S'), evento,
+            ' '.join(str(detalhe).split())[:300]))
     except Exception:                          # noqa: BLE001 -- trilha nunca derruba a porta
@@ -237,3 +248,3 @@
     if tool == 'Bash' and '--rearma-b3' in str(inp.get('command') or ''):
-        return 'DISJUNTOR CHAVE: o rearme do B3 e so do Ronald (terminal dele); o Code libera por DESENHO ou ERRO-BOBO no topo'
+        return 'DISJUNTOR CHAVE: o rearme do B3 e so do Ronald (terminal dele); DESENHO no topo exige aval, e ERRO-BOBO e do opus final independente'
     if cam and os.path.basename(cam).startswith('DISJUNTOR_DESLIG'):
@@ -344,3 +355,3 @@
 
-def _com_estado(fn, raiz=None, gravou=None, anuncia=None):
+def _com_estado(fn, raiz=None, gravou=None, anuncia=None, finaliza=None):
     """Le o estado, chama fn(est) e grava, sob flock. -> o retorno de fn.
@@ -351,3 +362,4 @@
     `anuncia(ok)` (volta 4, item 4): chamado AINDA SOB a trava, depois da tentativa de gravar -- dois anuncios de
-    transicoes concorrentes saem na trilha na ordem em que as transicoes foram gravadas."""
+    transicoes concorrentes saem na trilha na ordem em que as transicoes foram gravadas.
+    `finaliza(est)` roda sob a mesma trava depois do estado pendente de REARMA. True pede a gravacao final."""
     import fcntl
@@ -375,16 +387,23 @@
             raise RuntimeError('estado do disjuntor ilegivel (nao e objeto JSON)')
-        r = fn(est)
-        tmp, ok = None, False
-        try:
-            t_fd, tmp = tempfile.mkstemp(prefix='.disjuntor_estado.', dir=os.path.dirname(cam))
-            with os.fdopen(t_fd, 'w', encoding='utf-8') as fh:
-                json.dump(est, fh)
-            os.replace(tmp, cam)
-            ok = True
-        except Exception as e:                 # noqa: BLE001
+        def _grava():
+            tmp, ok = None, False
             try:
-                os.unlink(tmp)
-            except Exception:                  # noqa: BLE001
-                pass
-            trilha('FALHA', 'estado nao gravado (%s: %s); a decisao tomada vale' % (e.__class__.__name__, e), raiz)
+                t_fd, tmp = tempfile.mkstemp(prefix='.disjuntor_estado.', dir=os.path.dirname(cam))
+                with os.fdopen(t_fd, 'w', encoding='utf-8') as fh:
+                    json.dump(est, fh)
+                os.replace(tmp, cam)
+                ok = True
+            except Exception as e:                 # noqa: BLE001
+                try:
+                    os.unlink(tmp)
+                except Exception:                  # noqa: BLE001
+                    pass
+                trilha('FALHA', 'estado nao gravado (%s: %s); a decisao tomada vale' % (e.__class__.__name__, e), raiz)
+            return ok
+
+        anterior = json.dumps(est) if finaliza else None
+        r = fn(est)
+        ok = bool(finaliza and anterior == json.dumps(est)) or _grava()
+        if ok and r and finaliza and finaliza(est):
+            ok = _grava()
         if gravou is not None:
@@ -653,6 +672,27 @@
 
+_B3_ARVORE = r'([0-9a-f]{40}|[0-9a-f]{64})'
+_B3_INSTANTE = re.compile(r'([0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2})(?:\.([0-9]{1,6}))?(?:Z|\+00:00)')
+
+
+def _selo_b3(obra, msg, evento):
+    ts = _B3_INSTANTE.fullmatch(str(evento.get('timestamp') or ''))
+    if _familia(evento['message'].get('model')) != 'opus' or not ts:
+        return None
+    instante = ts[1] + '.' + (ts[2] or '').ljust(6, '0') + 'Z'
+    linhas = msg.splitlines()
+    if len(linhas) < 2:
+        return None
+    if linhas[0] == 'REPROVADO':
+        m = re.fullmatch(r'CLASSE-REPROVACAO: (ACHADO|DESENHO) arvore=' + _B3_ARVORE, linhas[1])
+    elif linhas[0] == 'APROVADO':
+        m = re.fullmatch(r'ERRO-BOBO ' + re.escape(obra) + r': reprova=([A-Za-z0-9_-]+) arvore='
+                         + _B3_ARVORE, linhas[1])
+    else:
+        return None
+    return [*m.groups(), instante] if m else None
+
+
 def _veredito_e_obra(jsonl):
-    """Verificador FINAL: (obra, 'REPROVADO'|'APROVADO'|None); (None, None) se nao e final; ('', ver) se e final e a obra
-    nao se le (anotada em `b3_sem_obra_obs`; contador = IDs distintos, esperado 0)."""
-    obra, ver, primeiro = None, None, True
+    """(obra, veredito legado, selo estruturado da ultima entrega)."""
+    obra, ver, selo, primeiro = None, None, None, True
     for d in _linhas(jsonl):
@@ -663,3 +703,3 @@
             if not _eh_final(p):
-                return None, None
+                return None, None, None
             obra = _obra_de(p) or ''
@@ -669,4 +709,5 @@
             if isinstance(x, dict) and x.get('type') == 'tool_use' and x.get('name') == 'SubagentHandback':
-                msg = str((x.get('input') or {}).get('message') or '').strip()
-                ln1 = msg.split('\n', 1)[0].strip().lstrip('*_` ').upper()
+                msg = str((x.get('input') or {}).get('message') or '')
+                selo = _selo_b3(obra, msg, d) if obra else None
+                ln1 = msg.strip().split('\n', 1)[0].strip().lstrip('*_` ').upper()
                 if ln1.startswith('REPROVADO'):
@@ -675,3 +716,3 @@
                     ver = 'APROVADO'
-    return obra, ver
+    return obra, ver, selo
 
@@ -844,5 +885,5 @@
 def _reprovacoes_finais(transcript_path):
-    """Leitura dos transcripts (sem estado): -> ({agent_id: obra} de REPROVADO final, [agent_id final sem obra])."""
+    """Reprovados, finais sem obra e selos dos veredictos, por agent_id do harness."""
     sub = dir_subagentes(transcript_path)
-    achados, sem_obra = {}, []
+    achados, sem_obra, selos = {}, [], {}
     if sub and os.path.isdir(sub):
@@ -851,3 +892,3 @@
                 continue
-            obra, ver = _veredito_e_obra(jl)
+            obra, ver, selo = _veredito_e_obra(jl)
             aid = os.path.basename(jl)[len('agent-'):-len('.jsonl')]
@@ -857,5 +898,58 @@
                 achados[aid] = obra
-    return achados, sem_obra
+            if selo:
+                selos[aid] = (obra, ver, selo)
+    return achados, sem_obra, selos
 
 
+def _edita_relato_b3(raiz, edita):
+    import tempfile
+    import hook_stop_fila1 as H
+
+    ev = _no_relato()
+    ev.RELATO = _cam(RELATO, raiz)
+
+    def _travado():
+        with _abre(ev.RELATO, encoding='utf-8', newline='') as fh:
+            antes = fh.read()
+        linhas = antes.splitlines(keepends=True)
+        edita(H, linhas)
+        depois = ''.join(linhas)
+        if depois != antes:
+            ev._grava_relato(depois, tempfile)
+
+    ev._sob_trava_do_relato(_travado)
+
+
+def _erro_bobo_b3(obra, r, selos):
+    rejeicoes = r.get('reprovados') or []
+    arma = r.get('b3_disparo_final')
+    if len(rejeicoes) != 1 or not arma or len(r.get('codex') or []) >= B3_CODEX_VOLTAS:
+        return None
+    rejeitado, classe, antiga, instante = arma
+    if rejeicoes != [rejeitado] or classe != 'ACHADO':
+        return None
+    for aid, (ob, ver, (ref, arvore, fim)) in sorted(selos.items()):
+        if (ob, ver, ref) != (obra, 'APROVADO', rejeitado):
+            continue
+        if aid != rejeitado and arvore != antiga and fim > instante:
+            return 'ERRO-BOBO %s: reprova=%s arvore=%s' % (obra, ref, arvore)
+    return None
+
+
+def _publica_erro_bobo(raiz, linha):
+    import io
+
+    def _edita(H, linhas):
+        indices = []
+        H._topo(io.StringIO(''.join(linhas)), indices)
+        if any(linhas[i].rstrip('\r\n') == linha for i in indices):
+            return
+        i = indices[0] + 1 if indices else len(linhas)
+        if i and not linhas[i - 1].endswith('\n'):
+            linhas[i - 1] += '\n'
+        linhas.insert(i, linha + '\n')
+
+    _edita_relato_b3(raiz, _edita)
+
+
 def _le_id(caminho_r):
@@ -987,3 +1081,3 @@
     agora = time.time() if agora is None else agora
-    achados, sem_obra = _reprovacoes_finais(transcript_path)
+    achados, sem_obra, selos = _reprovacoes_finais(transcript_path)
     avisos, liberadas, nao_sei = [], set(), []
@@ -992,2 +1086,3 @@
         topo, mt = _topo_consistente()
+        mt_topo = mt
         tri = _triagens(raiz, est)             # Codex v1 #7: a triagem se le SOB a trava, junto do estado que ela muda
@@ -1018,4 +1113,12 @@
             nc = len(r.get('codex') or [])
+            if r.get('rearma_pendente'):
+                out[obra] = (n, nc)
+                continue
             if (n >= B3_REPROVACOES or nc >= B3_CODEX_VOLTAS) and not r.get('disparado'):
                 r['disparado'] = True
+                r.pop('b3_disparo_final', None)
+                if n == 1 and nc < B3_CODEX_VOLTAS:
+                    aid = r['reprovados'][0]
+                    if aid in selos:
+                        r['b3_disparo_final'] = [aid, *selos[aid][2]]
                 novas.append((obra, 'disparo'))
@@ -1024,4 +1127,3 @@
                 avisos.append(('DISJUNTOR', 'B3 %s: %s | obra PARADA: topo do RELATO com DESENHO (lei + pergunta '
-                               'arquivo:linha) ou ERRO-BOBO (motivo); proximo verificador final e proxima volta Codex '
-                               'verificador negados ate la' % (obra, quem)))
+                               'arquivo:linha) ou ERRO-BOBO do opus final independente se ACHADO' % (obra, quem)))
                 out[obra] = (n, nc)
@@ -1036,3 +1138,11 @@
                 continue
-            for tipo, ln in linhas_libera_b3(obra, topo, raiz):
+            candidatas = [(tipo, ln, mt_topo) for tipo, ln in linhas_libera_b3(obra, topo, raiz)
+                          if tipo != 'erro-bobo']
+            erro = _erro_bobo_b3(obra, r, selos)
+            if erro and _sha_b3(erro) not in (r.get('consumidas') or []) + r['topo_no_disparo']:
+                _publica_erro_bobo(raiz, erro)
+                novas_linhas, novo_mt = _topo_consistente()
+                candidatas += [(tipo, ln, novo_mt)
+                               for tipo, ln in linhas_libera_b3(obra, novas_linhas, raiz) if ln == erro]
+            for tipo, ln, mt in candidatas:
                 sha = _sha_b3(ln)
@@ -1110,7 +1220,7 @@
 def rearma_b3(obra, motivo, raiz=None):
-    antes = []
+    import uuid
 
-    def _fn(est):
+    def _prepara(est):
         tri = _triagens(raiz, est)
-        if tri is None:                        # Codex v2 #8/#9: trilha de triagem que nao se leu nao se rearma
+        if tri is None:
             trilha('FALHA', 'B3 %s: rearme recusado, trilha de triagem Codex ilegivel ou truncada' % obra, raiz)
@@ -1118,3 +1228,3 @@
         r = (est.get('b3') or {}).get(obra)
-        if not r and tri.get(obra):            # Codex v2 #7: obra so com triagens (nenhuma decisao ainda) tambem rearma
+        if not r and tri.get(obra):
             r = est.setdefault('b3', {})[obra] = {'reprovados': [], 'disparado': False}
@@ -1122,22 +1232,48 @@
             return False
-        antes.append(len(r.get('reprovados') or []) + len(r.get('codex') or []))
-        # Codex v1 #8 + v2 #6: TODA volta ja triada da obra (qualquer veredito) fica para tras -- nao volta a contar
-        r['rearmado'] = sorted(set(r.get('rearmado') or []) | set(r.get('reprovados') or []) | set(r.get('codex') or [])
-                               | set(tri.get(obra, {})))
-        r['reprovados'], r['codex'], r['disparado'] = [], [], False

[truncado em 20000 de 35223 caracteres]

## 29/11 18:59 · sessao 830467deaedf · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Retirei a memória de veto da c14 e o retorno antecipado de S2. A guarda larga voltou a consultar todas as perguntas ligadas à célula e a incluir o dia da própria célula. O candidato ao CSF passa `hoje` e `agora` do ato a `pergunta_viva`. **Padrão = lâmpada. Juízes novos = 0.** [cartorio.py:973](ponto/services/cartorio.py:973) · [cartorio.py:1560](ponto/services/cartorio.py:1560) · [veredito_lavrado.py:254](chamados/veredito_lavrado.py:254) · [GLOSSARIO.md:13](docs/GLOSSARIO.md:13)

**Testes sem banco.** Os 18 testes de adesão passaram. Com os mesmos dublês mínimos de Django, o recorte de 31 testes reproduziu os 24 `NameError: _tl` da c14 e passou com zero erros na cópia corrigida. A contagem AST nos quatro arquivos tocados deu **0 `except` novos**. [test_adesao_cartorio_memoria.py:217](ponto/tests/test_adesao_cartorio_memoria.py:217) · [test_e3_nb_impressao_memoria.py:181](ponto/tests/test_e3_nb_impressao_memoria.py:181) · [test_e3_pos_suite_sem_banco.py:123](chamados/tests/test_e3_pos_suite_sem_banco.py:123)

| RED | Base e mutante |
|---|---|
| **R2** | Na c14, a segunda passada reapõe o CSF. Na cópia, o mutante `veto_de_competencia → False` falhou por asserção no contador de proteção. A releitura sem adesão também falhou na c14, pela falta da segunda lavra. [test_adesao_cartorio_memoria.py:217](ponto/tests/test_adesao_cartorio_memoria.py:217) · [test_adesao_cartorio_memoria.py:530](ponto/tests/test_adesao_cartorio_memoria.py:530) |
| **R4** | A c13 e o mutante que omite `hoje=` e `agora=` chamaram `localdate()` e falharam por asserção. [test_adesao_cartorio_memoria.py:223](ponto/tests/test_adesao_cartorio_memoria.py:223) |
| **R5** | A c13 levou em conta um carimbo posterior ao ato e deixou `cods=[CSF]`. Com o relógio do ato, a pergunta só de novembro compõe e sai com `cods=[]`. O mutante de guarda sempre vetada falhou nessa igualdade. [test_adesao_cartorio_memoria.py:270](ponto/tests/test_adesao_cartorio_memoria.py:270) · [test_adesao_cartorio_memoria.py:481](ponto/tests/test_adesao_cartorio_memoria.py:481) |
| **R1** | O teste ORM fecha pela porta canônica após a primeira lavra e força o próximo ato, exigindo impressão nova, `cods=[]` e protestos vazios. Mutante proposto: reaproveitar o CSF gravado quando a classificação já saiu sem chamado vivo. A memória original da c14 era reiniciada entre atos. Base e mutante ORM **[nao verificado]**. [test_csf_turno_sem_marcos.py:234](ponto/tests/test_csf_turno_sem_marcos.py:234) · [test_csf_turno_sem_marcos.py:342](ponto/tests/test_csf_turno_sem_marcos.py:342) |
| **R3 / R6** | R6 usa uma pergunta de novembro para o gate existente manter o chamado vivo durante a primeira lavra e o consumo. R3 fotografa a pergunta de setembro após duas lavras, com `materializada_em=None` e zero `save` da pergunta. Mutante proposto: liberar o veto da primeira lavra para o E2 alcançar a pergunta. Base e mutante ORM **[nao verificado]**. [test_csf_turno_sem_marcos.py:271](ponto/tests/test_csf_turno_sem_marcos.py:271) · [test_csf_turno_sem_marcos.py:302](ponto/tests/test_csf_turno_sem_marcos.py:302) · [test_csf_turno_sem_marcos.py:368](ponto/tests/test_csf_turno_sem_marcos.py:368) |

**Limite da entrega.** O módulo ORM parou no import de `django.contrib`. Em R1/R3, a pergunta de setembro foi ancorada pela disputa, com `chamado_destino_id=None`, e o sinal de rejulgamento foi calado durante o fecho. Isso isola o segundo ato e deixa a pergunta fora do alvo de S2. Para uma pergunta com destino direto, o fecho ainda pode acionar S2. Se o próprio B5.3b fechar o chamado, a releitura no mesmo ato já pode retirar o CSF. O consumo dos eventos da segunda lavra, o efeito em produção e a suíte integral ficam **[nao verificado]**. [test_csf_turno_sem_marcos.py:5](ponto/tests/test_csf_turno_sem_marcos.py:5) · [test_csf_turno_sem_marcos.py:342](ponto/tests/test_csf_turno_sem_marcos.py:342) · [models.py:315](chamados/models.py:315) · [cartorio.py:1087](ponto/services/cartorio.py:1087) · [cartorio.py:1685](ponto/services/cartorio.py:1685)

| Campo | Quem escreve e quem lê |
|---|---|
| `cods` | O suprajuiz emite CSF com chamado vivo. O cartório escreve `out['cods']`. A lavra e B5.3b leem a classificação. [supra_juiz.py:479](ponto/supra_juiz.py:479) · [cartorio.py:1584](ponto/services/cartorio.py:1584) · [cartorio.py:1617](ponto/services/cartorio.py:1617) · [cartorio.py:1685](ponto/services/cartorio.py:1685) |
| `protestos` e retenção | A porta da célula grava `protestos`. A folha lê `veredito` e `protestos` e deriva a retenção, que `o_que_segura` publica. O E2 lê `veredito` para selecionar candidatas. [celula.py:1127](ponto/portas/celula.py:1127) · [export.py:1409](folha/export.py:1409) · [fora_da_folha.py:302](folha/fora_da_folha.py:302) · [reconciliador.py:740](chamados/reconciliador.py:740) |
| Estado do chamado | `_gravar_estado` persiste a transição após o gate de fechamento. Cartório e S143 leem o estado. [models.py:240](chamados/models.py:240) · [models.py:308](chamados/models.py:308) · [models.py:683](chamados/models.py:683) · [cartorio.py:1474](ponto/services/cartorio.py:1474) · [signals.py:91](chamados/signals.py:91) |
| Carimbos | A porta da célula grava `julgada_em` e `impressao`, lidos pelo cartório. A porta da pergunta grava a materialização lida pelo E2. S2 grava `veredito_lavrado`, `julgado_em` e `janela_expira_em`. [celula.py:1231](ponto/portas/celula.py:1231) · [cartorio.py:1498](ponto/services/cartorio.py:1498) · [models.py:3420](chamados/models.py:3420) · [reconciliador.py:749](chamados/reconciliador.py:749) · [veredito_lavrado.py:270](chamados/veredito_lavrado.py:270) |

**Arquivos tocados:** [cartorio.py](ponto/services/cartorio.py:973), [veredito_lavrado.py](chamados/veredito_lavrado.py:254), [test_adesao_cartorio_memoria.py](ponto/tests/test_adesao_cartorio_memoria.py:217) e [test_csf_turno_sem_marcos.py](ponto/tests/test_csf_turno_sem_marcos.py:228). Os testes que exigiam a memória da c14 foram revistos para exigir a releitura, e a prova de S2 passou para a foto e o `save` observados em R3. A certificação fica com o Code e o opus. [test_adesao_cartorio_memoria.py:217](ponto/tests/test_adesao_cartorio_memoria.py:217) · [test_csf_turno_sem_marcos.py:368](ponto/tests/test_csf_turno_sem_marcos.py:368) · [LEIS.md:147](docs/LEIS.md:147)

## 29/11 18:48 · sessao b2d9356b0630 · RAMO2-HERANCA-VAO · construtor · origem=Code

Implementei a c7 na cópia. Em vínculo único, o vão de até 6 h volta a herdar o dia do período anterior fechado. Na troca de vínculo, a herança só cede quando os dois juízos reconhecem as duas pontas dos pares e atribuem cada par ao seu dia. Conferi byte a byte que o diff do motor está dentro do bloco c6:2562–2611. A contagem de `except` ficou em **37 → 37** nos arquivos tocados, sendo **18 → 18** no motor. [motor_calculo_v2.py:2562](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2562)

### Os dois REDs da bateria

| Caso | Linha da c6 e efeito observado |
|---|---|
| **F10i** | `ponto/motor_calculo_v2.py:2595` marcava `_novo_turno` pelo juízo local mesmo sem troca. Em `:2607`, isso impedia a herança e deixava a cauda de 120 min fora dos períodos de trabalho do caso. A c6 deu **1 par e 270 min**. A c7 deu **2 pares, 390 min e os mesmos 90 min noturnos de relógio e 102,86 legais**. [Bateria:1696](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_o280_bateria_da_lei.py:1696) |
| **B-I28** | O mesmo veto da c6 em `:2595` e `:2607` deixava a cauda de 11 min cair no dia de folga. A reprodução deu **1 período de trabalho e 1 de folga trabalhada**. A asserção própria de B-I28 na cópia é **2 períodos de trabalho, zero de folga trabalhada, 731 min trabalhados e 11 min de HE50**. Ela passou na c7 com a bateria intacta. Os 390/270 min são do F10i. [Bateria:5179](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_o280_bateria_da_lei.py:5179) · [Bateria:5225](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_o280_bateria_da_lei.py:5225) | [nao verificado]

### Bloqueios do ver1 e fluxo dos dados

| Campo ou função | Quem escreve e quem lê |
|---|---|
| **Batidas, vínculo e DNA da borda** | O registro grava `timestamp` e `tipo`. As portas de vínculo e célula gravam vigência, tipo de escala, geradora e DNA. `batidas_apuraveis` fornece as marcações. `apurar_por_fatia` carrega a célula e os candidatos da borda antes de chamar `vinculo_do_dia`. Folha, Espelho e PDF usam o mesmo limite de busca para a geometria. O PDF conserva seu recorte anterior de apresentação. [registro_batida.py:170](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/registro_batida.py:170) · [vinculo.py:1121](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/colaboradores/services/vinculo.py:1121) · [celula.py:289](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/portas/celula.py:289) · [turnos.py:2941](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/turnos.py:2941) · [alimentacao.py:229](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/escala/alimentacao.py:229) · [fechamento.py:305](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:305) · [janelas.py:10](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/janelas.py:10) · [pdf_espelho.py:271](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/relatorios/pdf_espelho.py:271) |
| **`_turnos_na_virada`, `data_jornada` e `_dias_do_corte_da_virada`** | `apurar_por_fatia` obtém as respostas de `_turnos_do_juiz` e instala os mapas na instância. O laço de `MotorBase` lê `_turnos_na_virada`, decide `data_jornada`, publica o dia por entrada e usa o mesmo dia no corte. A adaptação de `_dia_do_turno`, instalada só durante a fatia, entrega esse dia ao agrupamento diário de Comercial e Turno Partido. O `finally` restaura a instância. [fechamento.py:178](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:178) · [fechamento.py:410](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:410) · [motor_calculo_v2.py:2601](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2601) · [motor_calculo_v2.py:2632](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2632) · [Turno Partido:3128](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:3128) · [Comercial:3524](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:3524) |
| **`dia_da_jornada`, `dia_do_corte_da_virada`, `periodos` e `periodos_ft`** | O motor cria os períodos e o mapa de jornada. `apurar_por_fatia` mescla o mapa e publica os dias decididos na virada por `id(periodo)`. Na virada, o filtro de feriado entrega os pares ao laço e `particionar_ft` lê o dia publicado. `DiaPago` agrupa pelo mapa composto. O TXT novo usa os objetos do fechamento em leitura. [motor_calculo_v2.py:2661](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2661) · [fechamento.py:431](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:431) · [fechamento.py:471](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:471) · [regras.py:428](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/calculador/regras.py:428) · [dia_pago.py:197](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/dia_pago.py:197) · [folha/views.py:215](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/folha/views.py:215) · [folha/views.py:276](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/folha/views.py:276) | [nao verificado]
| **Resumo e linhas do Espelho e do PDF** | `montar_dias` lê o dia publicado para os totais e cartões de turno na virada. O GET e o PDF recebem essas linhas do Espelho. Para os totais do período livre, o PDF soma os períodos devolvidos pela mesma `apurar_por_fatia`. No caso de sobreposição reproduzido, o PDF da c6 dava **5 h** e o Espelho **0 h**. Com a cura, os dois deram **0 h**. [espelho.py:430](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/espelho.py:430) · [ponto/views.py:162](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/views.py:162) · [pdf_espelho.py:422](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/relatorios/pdf_espelho.py:422) · [pdf_espelho.py:603](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/relatorios/pdf_espelho.py:603) · [Teste PDF:237](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:237) | [nao verificado]

**Cartório e `supra_juiz`.** A divergência apontada descreve dois campos com contratos próprios. `realizado_dos_turnos` mede o fato pelas marcações e pela pausa. O Cartório grava esse realizado na ata e o `supra_juiz` lê o campo da grade lavrada. O corte da fatia atribui períodos da apuração. No Comercial, o agrupamento diário e o mapa publicado leem o corte, e os filtros semanais de banco e DSR ainda usam a data civil nos pontos fora do bloco autorizado. Efeito desses caminhos na frota **[nao verificado]**. [turnos.py:707](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/turnos.py:707) · [cartorio.py:759](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/cartorio.py:759) · [supra_juiz.py:237](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/supra_juiz.py:237) · [Banco:3642](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:3642) · [DSR:3663](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:3663) [nao verificado]

### RED → mutante

- **F10i, B-I28 e vínculo único.** Recolocar o veto pelo juízo local quando falta a virada reproduziu os dois REDs da bateria e derrubou A, B e os subcasos de D sem troca em 0 h e 6 h. As expectativas de A, B e do trecho sem troca de D seguem a herança anterior à c1. [F10i:1696](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_o280_bateria_da_lei.py:1696) · [B-I28:5179](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_o280_bateria_da_lei.py:5179) · [A e B:53](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:53) · [D:109](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:109)
- **`_juizos=None`.** Substituir a leitura do mapa por `None` causou **8 falhas de asserção e zero erros**. Em D, a virada perde o dia 21 nos vãos de 0 h e 6 h. O controle de 6 h + 1 s passa. [Leitura mutada:2601](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2601) · [D:109](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:109)
- **Comercial e Turno Partido.** Devolver o juízo local no leitor da fatia fez os dois motores publicarem a cauda no dia 21. [Teste:172](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:172) [nao verificado]
- **PDF e Espelho.** Carregar a célula da borda só quando a vigência não responde, ou entregar ao PDF só as batidas do envelope curto, fez o PDF divergir do Espelho. Os mutantes foram rodados separadamente. [Teste:237](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:237) [nao verificado]
- **Resumo e cartões.** Recortar a soma pela data civil fez o resumo voltar de **9 h / 0 h** para **4 h / 5 h**. Tirar a leitura do corte dos cartões voltou a exibir um cartão em cada dia. [Teste:299](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:299) [nao verificado]
- **Feriado e folga trabalhada.** Recolocar o filtro de feriado na virada fez a fatia perder 300 min. Em outra execução, fazer `particionar_ft` consultar novamente o turno local moveu a cauda do dia 20 para o 21. [Teste:340](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:340) [nao verificado]

**Validação sem banco.** Rodei **53 testes** com substitutos de Django, ORM e renderização em memória e `PYTHONDONTWRITEBYTECODE=1`. Passaram os 16 testes da obra, incluindo os casos 1–3 e D, os dois métodos originais da bateria e 35 regressões de composição, Espelho e feriado, incluindo o C7. `git diff --check` passou. [Testes da obra:35](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:35) · [Composição:67](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_composicao_de_fatias_e_total.py:67) · [Espelho:132](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:132) · [C7:1092](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_feriado_um_juiz.py:1092) [nao verificado]

**Arquivos tocados.** [motor_calculo_v2.py:2562](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/motor_calculo_v2.py:2562), [fechamento.py:178](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:178), [janelas.py:10](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/janelas.py:10), [espelho.py:51](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/espelho.py:51), [regras.py:398](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/calculador/regras.py:398), [pdf_espelho.py:271](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/relatorios/pdf_espelho.py:271) e [test_ramo2_heranca_vao.py:53](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/tests/test_ramo2_heranca_vao.py:53).

**Pendente de Code e Opus [nao verificado].** Suite com ORM real, GET completo, renderização do PDF, diff de frota em pista e sombra, lista das viradas por colaborador e efeito sobre exportadas. A guarda da 09 continua no caminho de escrita, a leitura guardada busca o mensal gravado e o PDF do TXT lê a exportação gravada. [Guarda 09:37](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:37) · [Leitura guardada:761](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/ponto/services/fechamento.py:761) · [PDF do TXT:845](/home/ronald/wt-codex-ramo2-heranca-vao-150705/app/folha/views.py:845) [nao verificado]

## 29/11 18:40 · sessao d6d25837a1b4 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA a c14.** O fecho ordinário preserva o CSF dentro do mesmo ato, e a prova do candidato agora usa o relógio do ato. A proteção da pergunta volta a ficar exposta quando outro ato rejulga a célula. Reproduzi em memória a passagem de `cobranca_indevida` para `concorde` e a volta da pergunta ao seletor de E2. O carimbo efetivo depois desse segundo ato e o verde dos RED_4 com ORM ficam [nao verificado]. `app/ponto/services/cartorio.py:1046–1050,1209–1212,1493–1524,1580–1612`, `app/chamados/reconciliador.py:747–762`, `app/ponto/tests/test_csf_turno_sem_marcos.py:5,228–232`.

## (a) Os três bloqueios da c13

| Bloqueio da c13 | Triagem da c14 |
|---|---|
| **(b) Fecho ordinário** | **SEM ACHADO dentro do mesmo ato.** O B5.3b continua podendo resolver o chamado. A passada seguinte classifica com os vivos relidos e repõe `COBRANCA_SEM_FURO` antes da lavra. O fecho usa `cobranca_indevida`, calculada antes dessa reposição. Se a releitura perder a adesão, o ramo sem adesão pula a célula já protegida e conserva a primeira lavra. **BLOQUEIA** no rejulgamento posterior, descrito em (b). `app/ponto/services/cartorio.py:1102–1106,1300–1304,1493–1498,1580–1612,1713–1726,2001–2028`. |
| **(d) Fixture e mordida** | **SEM ACHADO na fixture. BLOQUEIA na prova ORM.** Os dois RED_4 deixam só a pergunta de setembro na disputa do caso, exigem plano `([], [])` antes do ato e conferem o chamado resolvido por `sistema` depois. A pergunta de novembro e a conversa que seguravam o fecho saíram. A execução ORM parou no import de `django.contrib`. `app/ponto/tests/test_csf_turno_sem_marcos.py:5,262–275,285–305`. |
| **(e) Relógio da prova** | **SEM ACHADO no caminho apontado pelo ver1.** O candidato passa `hoje` e `agora` a C6, e C6 os repassa à janela e à classificação da falta. O mutante que omite os argumentos voltou a chamar `localdate()` e falhou por asserção. `app/ponto/services/cartorio.py:973–989,1584–1586`, `app/chamados/juizes.py:633–646,914–946,1571–1578`, `app/ponto/tests/test_adesao_cartorio_memoria.py:254–299`. |

## (b) Memória do veto, alcance e cura 1

**SEM ACHADO no escopo por thread e por ato.** `_tl.csf_vetado` é estado novo em memória. `julgar_colab` instala `{}` ao entrar e restaura o valor anterior no `finally`. O corpo escreve, por PK da célula, o `codigo`, os `dias_por_pergunta` que F6 leu e a referência ao `memo_competencia`. O corpo lê a entrada no ramo sem adesão e nas passadas de classificação. `pergunta_vetada_no_csf` lê a entrada por FK da célula e PK da pergunta, e consulta o veto canônico com os dias guardados. O memo de K6 guarda o resultado por empresa, mês e ano. `app/ponto/services/cartorio.py:32–35,993–1004,1046–1050,1185–1212,1219,1300–1304,1461,1580–1609`, `app/chamados/services/fio.py:1470–1480,1501–1524`, `app/chamados/services/vigia_fio.py:845–855`.

- **Outro colaborador ou thread.** O próximo `julgar_colab` do mesmo processo começa com mapa vazio. Uma chamada incidental na mesma thread só encontra o veto se coincidirem FK da célula e PK da pergunta. O helper usa a empresa de `_tl.colaborador` e faz a identificação por essas duas chaves. Outra thread tem seu próprio `_tl`. `calado()` só altera `_tl.ativo`. `app/ponto/services/cartorio.py:32–35,109–129,993–1004,1046–1050,1209–1212`, `app/ponto/management/commands/processar_cartorio.py:59–65`.
- **Cron e view fora do ato.** Sem entrada no mapa, `lavrar` segue pela S2 usual. O cron `lavrar_perguntas_stale --apply` seleciona perguntas com destino vivo, então o chamado resolvido da fixture fica fora desse recorte. O GET do placar lê a projeção ou monta o painel, e o leitor do fio consulta o campo ou o juiz. Uma transição iniciada por request pode chegar a `_gravar_estado` e relavrar pela S2 usual. O consumidor de eventos chama E2 para o colaborador inteiro e relê a célula gravada. `app/config/crons.py:390–394`, `app/chamados/management/commands/lavrar_perguntas_stale.py:50–60,86–90`, `app/chamados/views.py:848–870`, `app/chamados/services/raiox.py:182–194`, `app/chamados/models.py:211–215,308–325`, `app/chamados/reconciliador.py:1493–1515`.
- **Cura 1 da c9.** A primeira lavra de novembro e a precedência do avulso seguem. O `continue` da c14 tem efeito na releitura sem adesão, depois que essa célula já foi julgada no ato. Nesse ramo conserva a ata, a impressão e o veredito da primeira passada. O mutante que devolve o descarte da ata e o `continue` à primeira passada falha em `julgada_em`. `c9/opus/laudo.md:14`, `app/ponto/services/cartorio.py:1300–1304,1593–1612,2001–2028,2215–2234`, `app/ponto/tests/test_adesao_cartorio_memoria.py:215–222,521–551`.

**BLOQUEIA no ato seguinte que efetivamente rejulga.** Mantive os insumos da sonda de memória e forcei só a segunda rodada. O primeiro ato resolveu o chamado e deixou `cobranca_indevida` com `[CSF]`. O segundo lavrou `concorde` com `[]`, e o seletor real de E2, com ORM dublado, voltou a devolver a pergunta. O código explica o resultado: o mapa foi limpo, o chamado resolvido saiu de `vivos` e o classificador exige chamado vivo para emitir CSF. O cron ordinário pode pular pela impressão. Com `--forcar` ou uma impressão nova, chega de novo à classificação. A folha deriva a retenção do veredito e dos protestos gravados. `app/ponto/tests/test_adesao_cartorio_memoria.py:345–354,428–435,499–569`, `app/ponto/services/cartorio.py:1046–1050,1209,1493–1524,1580–1612`, `app/ponto/supra_juiz.py:476–484`, `app/folha/export.py:1409–1433`, `app/config/crons.py:616`.

**FILA para a lacuna geral da B2b.** No caminho específico acima, se C6 der a pergunta por morta, C20 deixar passar e a porta aceitar, E2 pode gravar `celula_absolveu`. E2 chama `carimbar` diretamente, e a guarda geral de escrita depende de cerca ou coletor. A gravação depois do segundo ato, alterações no TXT ou no retrato, ocorrência e quantidade em produção são [nao verificado]. `app/chamados/reconciliador.py:695–704,747–794`, `app/chamados/models.py:3497–3523,3863–3867`, `app/chamados/services/fio.py:1544–1551,1635–1649`.

## (c) `lavrar(p)` e chamadores

**SEM ACHADO de segundo juiz ou segundo escritor.** É uma guarda adicional de escrita na S2. O cartório já decidiu o veto agregado para a célula. `pergunta_vetada_no_csf` aplica o mesmo `veto_de_competencia` aos dias guardados daquela pergunta. É uma segunda **consulta** ao veto, com universo menor e o mesmo memo. Se vetada com `salvar=True`, `lavrar` devolve `p.veredito_lavrado` da instância antes de chamar o juiz S2, ler o relógio, atribuir os três campos ou salvar. K6 continua em `folha.export.competencia_entregue`. `app/ponto/services/cartorio.py:993–1004,1593–1600`, `app/chamados/veredito_lavrado.py:254–280`, `app/chamados/services/fio.py:1470–1480`, `app/core/juizes.py:350`.

| Modo | Chamadores diretos na cópia |
|---|---|
| `salvar=True` por padrão | `_gravar_estado`, após cruzar a fronteira dos encerrados, para perguntas de destino ainda sem validação pelo ato. Também o comando `lavrar_perguntas_stale`. `app/chamados/models.py:285,308–325`, `app/chamados/management/commands/lavrar_perguntas_stale.py:86–90`. |
| `salvar=False` | Reuso em `_nascer`, `carimbar` quando pede S2, `reapontar_resolvedora`, `rechavear_data_evento` e `relavra_via.relavrar`. Esses caminhos calculam em memória e gravam com a operação que os chamou. A guarda nova cobre o modo `salvar=True`. `app/chamados/veredito_lavrado.py:260–279`, `app/chamados/models.py:3306–3315,3511–3523`, `app/chamados/services/fio.py:1084–1088,1194–1203`, `app/chamados/services/relavra_via.py:114–128`. |

## (d) Mordida e RED_4 ORM

**SEM ACHADO nos alvos de memória.** Rodei os 18 testes do arquivo, todos verdes. Em memória, desabilitar a composição na primeira passada deu três falhas de asserção no contador e zero erros. Os mutantes isolados falharam com `cods=[]` sem a reposição do CSF, `nunca_bateu` com protestos vazios sem o pulo da releitura sem adesão, `save()` indevido sem a guarda da S2, `localdate()` chamado sem o relógio do ato e `julgada_em` antigo ao reintroduzir o raio da c9. Ao forçar somente o veto de competência a liberar, o caso avulso falhou no contador e o caso em lote bateu num `NameError` do dublê no ramo adiado. Esse erro fica fora da prova de mordida. `app/ponto/tests/test_adesao_cartorio_memoria.py:215–299,345–381,465–486,521–551`, `app/ponto/services/cartorio.py:1072–1073,1083–1096,1300–1304,1597–1612`.

**BLOQUEIA na execução ORM.** Os dois RED_4 **afirmam** `cods == [CSF]`, `protestos == [CSF]` e retenção `espelho_cobranca_indevida` antes e depois do consumo. Exigem IDs novos, zero falhas, chamada ao E2 real por `wraps` e `processado_em == self.agora` para cada ID. Também comparam pergunta, decisões, foto de setembro, TXT e retrato. O `cods` pós-consumo é o mesmo `out` em memória. As releituras de célula, retenção e eventos são as verificações persistidas. O módulo falhou no import, antes da fixture. Verde ORM, mordida ORM sem a regra e com mutante, e suíte integral ficam [nao verificado]. `app/ponto/tests/test_csf_turno_sem_marcos.py:5,247–260,277–330`, `app/chamados/reconciliador.py:1483–1488,1547–1558`.

## (e) Quem escreve e quem lê

| Campo ou valor | Escritor → leitor |
|---|---|
| `_tl.colaborador`, `_tl.csf_vetado`, `codigo`, `dias_por_pergunta`, `memo` | `julgar_colab` instala e restaura o estado. O corpo grava a entrada a partir de `cods` e F6. O corpo relê a presença e o código. S2 lê os dias por `celula_id` e `pk`, e o vigia preenche e lê o memo de K6. `app/ponto/services/cartorio.py:993–1004,1046–1050,1209,1300–1304,1461,1580–1609`, `app/chamados/services/vigia_fio.py:849–855`. |
| `hoje`, `agora`, `compor_csf`, `salvar` | O comando e o avulso fornecem os relógios. `julgar_colab` habilita composição na primeira passada. O corpo, o candidato, C6 e a porta da célula consomem os relógios. Cada chamador S2 escolhe o modo de gravação. `app/ponto/management/commands/processar_cartorio.py:38–39,65`, `app/ponto/services/cartorio.py:973–985,1058–1073,1102–1106,1215–1219,2001–2028,2180,2215–2218`, `app/chamados/veredito_lavrado.py:254–279`. |
| Pergunta e disputa: `pk`, `celula_id`, `disputa_id`, `chamado_destino_id`, `motivo`, `instancia_marco`, `conversa`, `data_evento`, `fechada_em` | `_nascer` insere, `gravar_dia_do_fato` atribui a data, o reaponte muda o destino, o rechaveamento pode mudar a célula e `DisputaSupervisao.fechar` grava o fecho. Candidato, F6, S2, gate do chamado e S143 leem essas identidades e datas. `app/chamados/models.py:361–387,2191–2193,3318–3328`, `app/chamados/services/fio.py:950–961,1084–1088,1194–1203,1501–1524`, `app/ponto/services/cartorio.py:973–1004,1593–1596`, `app/chamados/services/disputa_emissao.py:2044–2048`. |
| Resposta, validação, `materializada_em`, `materializada_por_id`, `via_resolucao`, decisões e os três campos S2 | Emissão e validação gravam resposta e validação. A porta de carimbo atribui a materialização e a via. `DecisaoPergunta.registrar` persiste a sequência e a projeção aplicável. S2 atribui `veredito_lavrado`, `julgado_em`, `janela_expira_em`. C6 lê a decisão composta, E2 lê os carimbos, a varredura stale e a tarefa do dia leem a lavra S2. `app/chamados/services/disputa_emissao.py:1532–1533,1762–1768`, `app/chamados/services/validacao.py:164–179`, `app/chamados/models.py:3420–3424,3508–3523,4789–4824`, `app/chamados/veredito_lavrado.py:213–234,254–279`, `app/chamados/juizes.py:1502–1524`, `app/chamados/reconciliador.py:747–762`, `app/chamados/services/raiox.py:31–48`, `app/chamados/services/tarefa_do_dia.py:440–444`. |
| Chamado: identidade, `modulo_origem`, `subcategoria`, `contexto_json`, `status_local`, `resolvido_em`, `via_encerramento` | `abrir` e `criar` inserem, o emissor fornece contexto e `_gravar_estado` faz a transição. Cartório e catálogo leem identidade, classe e contexto. Cartório e S143 leem estado. RED_4 confirma estado, via e instante. `app/chamados/models.py:233–257,304–325,899,1120–1165`, `app/ponto/management/commands/processar_alertas_avancados.py:121–129`, `app/ponto/services/cartorio.py:964–970,1493–1498,1713–1726`, `app/chamados/signals.py:91–117`, `app/ponto/tests/test_csf_turno_sem_marcos.py:292–299`. |
| Célula e adesão: `pk`, colaborador, `data`, `dna`, `trabalha`, vínculo, primeira batida; lavra de `ata`, `veredito`, `veredito_via`, `veredito_em`, `protestos`, `status_dia`, `julgada_em`, `impressao`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em` | Geração e edição escrevem a previsão. Registro, retratação e restauração definem as batidas que `primeira_batida` lê. `lavrar_veredito` e `carimbar` escrevem a lavra. O cartório lê impressão e carimbos, C6 e E2 leem a célula, e a folha lê veredito e protestos. `app/ponto/portas/celula.py:289–310,646–659,1127–1141,1226–1238`, `app/ponto/registro_batida.py:170–178,287–318`, `app/ponto/services/adesao.py:30–36`, `app/ponto/services/cartorio.py:1258–1266,1294–1304,1507–1524,2001–2028`, `app/chamados/juizes.py:1547–1570`, `app/chamados/reconciliador.py:747–762`, `app/folha/export.py:1409–1433`. |
| `cods`, `cobranca_indevida`, `rejulgar`, `julgadas`, `reconciliados`, `csf_competencia_protegida` | O corpo produz. B5.3b lê o bool da passada e escreve a fila. O orquestrador drena a fila, usa as datas de `cods` na fábrica e agrega o resultado ao lote. A projeção da lavra e a porta leem a lista de códigos, que agora pode conter CSF da passada anterior. O comando lê o contador de proteção e o RED lê o resultado do ato. `app/ponto/services/cartorio.py:1102–1133,1182–1209,1597–1612,1642–1646,1713–1726,2004,2031–2038`, `app/ponto/management/commands/processar_cartorio.py:66–72`, `app/ponto/tests/test_csf_turno_sem_marcos.py:290–299,319–322`. |
| Empresa, corte, competência, TXT, retrato, retenção e outbox | Cadastro grava o corte, a janela o lê, registro e invalidação do TXT alimentam K6, e o comando do retrato grava `linhas` e `lavrado_em`. A folha deriva a retenção e `o_que_segura` a publica. A porta da célula emite `EventoCelula`. O consumidor lê pendentes e atualiza `processado_em` ou `tentativas` e `erro`. RED_4 fotografa esses registros e a trilha. `app/colaboradores/views.py:547–563`, `app/ponto/janelas.py:42–63`, `app/folha/models.py:143–187`, `app/folha/export.py:685–699,1395–1433`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`, `app/folha/fora_da_folha.py:298–319`, `app/ponto/portas/celula.py:981–1002`, `app/chamados/reconciliador.py:1389–1392,1493–1502,1547–1558`, `app/ponto/tests/test_csf_turno_sem_marcos.py:252–260,307–330`. |

- **SEM ACHADO de `except` novo. FILA para o alcance da falha.** A consulta nova fica antes do `try` de S2. Se a consulta levantar dentro de `_gravar_estado`, o savepoint da relavra e o `engolir` existentes tratam a falha do lote de relavra, com registro de erro. A transição já escrita fica no atomic externo. `app/chamados/veredito_lavrado.py:260–273`, `app/chamados/models.py:292–325`, `app/core/observ.py:73–91`.
- **FILA para os relógios preexistentes.** `_gravar_estado` ainda lê `_tz.now()` para `resolvido_em`. S2 chama o juiz sem relógio explícito e lê `timezone.now()` para `julgado_em`. O RED_4 congela `timezone.now`, então a igualdade com `self.agora` confere o valor gravado, sem provar sua propagação desde a borda. `app/chamados/models.py:252–257`, `app/chamados/veredito_lavrado.py:265–279`, `app/ponto/tests/test_csf_turno_sem_marcos.py:59–61,295–297`.
- **SEM ACHADO no tratamento de dia indecidível.** Mapa, célula ou dias ausentes fazem o helper devolver `False` e seguir pela S2 usual. Um conjunto com `None` chega ao veto canônico e preserva a lavra antiga. A ausência do mapa no ato seguinte é o alcance que bloqueia em (b). `app/ponto/services/cartorio.py:993–1004`, `app/chamados/services/fio.py:1470–1480`, `app/chamados/veredito_lavrado.py:260–279`.
- **SEM ACHADO na troca deliberada de asserção.** A foto integral do chamado foi substituída por três campos esperados de uma transição e por `reconciliados == 1`. As demais colunas do chamado deixaram de ser comparadas. As fotos da pergunta, das decisões e da 09 continuam integrais, com nova conferência da pergunta depois do consumo. `app/ponto/tests/test_csf_turno_sem_marcos.py:252–260,277–305,324–330`.

_9323 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
