# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 09:50** · publicado em **03/12/2026 09:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 09:50 · sessao 3c767db8b789 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

RESUMO: os dois bloqueios da c10 foram tratados na cópia. O lançador espera o fechamento para publicar o JSON, e os três controles de falha esperada exigem saída 1 e `pronto: false`. [Lançador:324](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:324) · [Controles:637](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:637)

| Item | Sítio | RED na c10 | Mutante | rc do teste em memória | [nao verificado]
|---|---|---|---|---|
| 1. Falha no encerramento | [Canal comum:17](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:17) · [Sessão:104](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:104) · [JSON final:330](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:330) | A perda da sessão deixa o lançador sair 0. Com um quadro inválido seguido de erro CDP no mesmo lote, falta o diagnóstico de `Runtime.evaluate`. [REDs:451](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:451) | Restaurar a guarda `!encerrando`, manter `pronto: true` após erro de fechamento ou voltar a abortar o lote no primeiro quadro inválido. | c10 **1** · c11 **0** · mutantes **1** |
| 2. Controles de falha esperada | [Validador:527](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527) · [Código de saída:613](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:613) | Os três controles rejeitam a saída 1 e o booleano `false`. O validador também aceita etapa intermediária quando a geometria esperada omite a etapa. [REDs:812](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:812) | Voltar a exigir saída 0 para falha esperada, voltar a exigir `pronto: true` nesses controles ou retirar a exigência de `medição concluída` no sucesso. | c10 **1** · c11 **0** · mutantes **1** |

Passaram 40 checagens de CDP simulado e seis verificações Python com o subprocesso simulado. Os testes anteriores de fechamento preservam as checagens de canal, motivo e saída 1, e agora exigem a invalidação do JSON. A suíte integral c4–c10 em Node e Chromium real fica [nao verificado]. A execução direta parou na ausência de `node`. [Teste de fechamento:492](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:492) · [Teste que invoca Node:462](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:462) [nao verificado]

```text
PISTA3-CHROMIUM-SAI c11: invalida medição após falha no fechamento CDP

Publica o veredito após o fechamento e ajusta os controles de falha
esperada para saída 1, medição parcial e motivo.

OBRA: PISTA3-CHROMIUM-SAI
LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium_sonda.js:104 e app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527, testemunha=veredito JSON e diagnóstico CDP dos lançadores, RED=app/core/tests/test_smoke_feriado_chromium.py:451 e app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:812, quem-mais-le=app/core/tests/test_smoke_clique_ausencia_efeito.py:162, juizes novos=0, padrao=n/a (instrumento)
```

**FILA** · Code para suíte, motivo dos RED e mutantes. Depois, Opus verificador. [nao verificado]

## 03/12 09:49 · sessao 763dbf44d96b · - · - · origem=Ronald (tmux)

Os oito mutantes compilam em memória, têm `ANTES` único e são detectados por `core.tests.test_selo_leitores_de_desligamento`. Os dois testes do selo passam na cópia. `app/core/tests/test_selo_leitores_de_desligamento.py:143–159,183–216`

Use as âncoras abaixo com o newline final. Substitua `~esta_desligado(filtro=True)` pelo `situacao__in` indicado.

| Arquivo e âncora | Substituição |
|---|---|
| `app/relatorios/views.py:1614` | `situacao__in=('ativo', 'afastado', 'ferias')` |
| `app/relatorios/furos.py:123` | `situacao__in=('ativo', 'afastado', 'ferias')` |
| `app/relatorios/services.py:172` | `situacoes=None` → `situacoes=('ativo', 'afastado', 'ferias')` |
| `app/inteligencia/views.py:62–64` | `situacao__in=['ativo', 'afastado', 'ferias']` |
| `app/inteligencia/calculadores.py:36–39` | `situacao__in=('ativo', 'afastado', 'ferias')` |
| `app/inteligencia/calculadores.py:137–140` | `situacao__in=('ativo', 'afastado', 'ferias')` |

As janelas `app/inteligencia/views.py:207–213` e `:510–516` são idênticas. Para API e PDF, use respectivamente `:206–209` e `:509–512` como `ANTES`, incluindo o newline final. O `DEPOIS` é cada âncora seguida de `    qs_colab = Colaborador.objects.filter(situacao__in=['ativo', 'afastado', 'ferias'])\n    # `. O `# ` comenta a próxima linha e retira o filtro anterior do código executável. O selo detecta a lista restaurada em `app/inteligencia/views.py:210,513`.

O hash pai e os literais históricos estão [nao verificado]. A cópia disponível veio sem `.git` e os mutantes restauram as condições descritas no anexo.

## 03/12 09:49 · sessao d22e584a21cd · - · - · origem=Ronald (tmux)

A4d e F1p têm trechos únicos na cópia. As reversões individuais compilam e fazem cair `chamados.tests.test_auditor_desligamento`, com contagem de 2 em ambos os casos. O selo também identifica cada reversão. `app/chamados/management/commands/auditar_invariantes_chamados.py:1502`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1689`, `app/chamados/tests/test_auditor_desligamento.py:44–63`, `app/core/tests/test_selo_leitores_de_desligamento.py:183–186`.

O mutante do item c faz cair somente os cinco subtestes positivos, com zero erros. Os quatro testes passam na cópia sem mutação. `app/core/tests/test_selo_leitores_de_desligamento.py:154–159`, `app/core/tests/test_selo_leitores_de_desligamento.py:183–216`, `app/chamados/tests/test_auditor_desligamento.py:44–63`.

SHA pai, diff exato e execução de `RED_base` contra o pai [nao verificado].

## 03/12 09:49 · sessao 3141681e0c8b · FIO-DUP · construtor · origem=Code

RESUMO — FIO-DUP c4: O168 e C6 compartilham a leitura de origem e destino no `reconciliar()`. Os 8 casos OS6 passaram em memória. Os 4 tetos, a ressurreição e os REDs 1 e 2 da c3 seguem [nao verificado]. `app/chamados/models.py:716`, `app/ponto/tests/test_os6_turno_aberto_saida.py:90`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:436`.

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1. Quatro tetos | `app/chamados/models.py:355`, `:716` e `app/ponto/supra_juiz.py:561` | Anexo c3: `64>62`, `32>30`, `255>254`, `321>318`. Tetos mantidos em `app/ponto/tests/test_selo_chokepoint_escrita.py:124`, `:134`, `:218`, `:254`. | Restaurar as consultas separadas de origem e destino no O168 antes da leitura do C6. `app/ponto/supra_juiz.py:573`, `app/chamados/models.py:716`. | `1` no import de `django.contrib`. Contagem SQL [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:61`. |
| 2. Ressurreição | `app/ponto/tests/test_fechar3_troca_escala_gate.py:589` | A fixture desfaz a primeira passada e confirma o chamado vivo, o fio inteiro morto e sem resposta, e uma única pergunta elegível. As asserções da segunda passada mostram `out` e `linhas`. `app/ponto/tests/test_fechar3_troca_escala_gate.py:606`, `:632`, `:646`. | Pular a chamada a `ressuscitar_perguntas()` derruba a asserção de uma chamada. `app/ponto/services/cartorio.py:1728`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:649`. | `1` no import de `django.contrib`. Chamada à porta e mutante [nao verificado]. `app/ponto/tests/test_fechar3_troca_escala_gate.py:16`. |
| 3. OS6 | `app/ponto/tests/test_os6_turno_aberto_saida.py:481` | Na c3, 7 falhas por import e 1 com o chamado ainda aberto. `app/ponto/tests/test_os6_turno_aberto_saida.py:568`, `:588`. | Remover `perguntas_que_seguram_csf` do dublê reproduziu as 8 falhas. `app/ponto/tests/test_os6_turno_aberto_saida.py:483`. | c3 `1`, c4 `0`, mutante `1`. `app/ponto/tests/test_os6_turno_aberto_saida.py:90`. |
| REDs 1 e 2 da c3 | `app/ponto/tests/test_fechar3_troca_escala_gate.py:436`, `:468` | No selo complementar em memória, o pai `8cca5719b` autorizou o fecho de `Ausencia` com resposta pendente na origem e no destino. `app/chamados/tests/test_os6_relogio_memoria.py:462`, `:487`. | Restaurar `if not self.pk or self.categoria != 'disputa_supervisao': return True` derrubou os dois subcasos em memória. `app/chamados/models.py:739`, `app/chamados/tests/test_os6_relogio_memoria.py:493`. | Selo em memória: pai `1`, c4 `0`, mutante `1`. RC dos dois REDs com ORM [nao verificado]. `app/ponto/tests/test_fechar3_troca_escala_gate.py:16`. |

```text
OBRA: FIO-DUP

Compartilhar a leitura de origem e destino entre O168 e C6
Corrigir as fixtures de ressurreição e de saída OS6

LEI-AKITA: origem=app/chamados/models.py:735, testemunha=juiz O168 em app/ponto/supra_juiz.py:561, RED=casos 1 e 2 em app/ponto/tests/test_fechar3_troca_escala_gate.py:436 e :468 [nao verificado] e selo em memória em app/chamados/tests/test_os6_relogio_memoria.py:452 (pai 1, c4 0, mutante 1), quem-mais-le=CSF em app/ponto/supra_juiz.py:588 e fechos do cartório em app/ponto/services/cartorio.py:1034, :1587, :1605, :1626, :1706 e :1721, juizes novos=0, padrao=Policy Enforcement Point
```

## 03/12 09:47 · sessao bb69853bc72a · RAMO2-B-EM-TURNO-QUE-CRUZA · verificador · origem=Code

RESUMO O teste do pai sobre o SHA e o mutante falham na igualdade de `MotorTurnoPartido` (`app/ponto/tests/test_ramo2b_c2u_escopo.py:79`). No RED_base que reverte só código, nenhum módulo deve cair, pois o diff altera apenas o comentário e o hash do teste (`app/ponto/tests/test_ramo2b_c2u_escopo.py:73`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:75`). O trecho do mutante ocorre uma vez e a troca compila em memória (`app/ponto/motor_calculo_v2.py:3165`). Execução pelo Django [nao verificado].

```json
{
  "pai": "f4ac27a9c787ab6da7ab4f8d47ec4bcab37c62af",
  "modulos": ["ponto.tests.test_ramo2b_c2u_escopo"],
  "codigo_da_volta": [],
  "mutantes": [
    {
      "nome": "MUT_AUT_INTRA_MAX_S",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "    AUT_INTRA_MAX_S = 0          # gap S->E = jornada partida, nao intra\n",
      "depois": "    AUT_INTRA_MAX_S = 1          # gap S->E = jornada partida, nao intra\n",
      "deve_cair": "ponto.tests.test_ramo2b_c2u_escopo"
    }
  ]
}
```

## 03/12 09:43 · sessao 0db4c6da88e1 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

RESUMO — Selo de host com os oito casos da seção 4 e 11 mutantes. Conferi a sintaxe do selo e as âncoras dos patches em memória. Execução integral, morte dos mutantes e identidade do HEAD [nao verificado]. `bin/acorda.py:19–108` · `bin/pausar.sh:33–63,73–91` · `bin/suite.sh:348–360,459–530`

O selo usa dublês de SSH, trava e Docker no padrão do vizinho. O dublê de Git fornece a cópia limpa, a ref da pista e o BACKLOG de teste sem criar commits. No caso 8, o selo captura a geração efetivamente entregue ao shell e a passa à suite depois de pausar e soltar. O `lanca.sh` só incrementa o contador. `bin/tests/test_suite_rota_pista.sh:27–66,129–149` · `bin/rc_sem_colher.py:378–409` · `bin/suite.sh:374–386,436–464` · `bin/acorda.py:83–91` · `bin/pausar.sh:49–63,73–90`

### `bin/tests/test_acorda.sh`

~~~bash
#!/usr/bin/env bash
# SELO ACORDA FATIA 2. bin/acorda.py:19-108, bin/pausar.sh:33-63,73-91.
set -uo pipefail
unset BASH_ENV ENV PYTHONPATH PYTHONHOME
export PATH=/usr/bin:/bin LC_ALL=C TZ=UTC
R=$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd -P) || exit 1
for f in acorda.py pausar.sh rc_sem_colher.py suite.sh; do [nao verificado]
  [[ -f "$R/bin/$f" ]] || { printf 'FALHA: falta bin/%s\n' "$f" >&2; exit 1; }
done
T=$(mktemp -d /tmp/selo-acorda.XXXXXX) || exit 1
trap 'rm -rf -- "${T:?}"' EXIT
fis=$(cd "$T" && pwd -P) || exit 1
T=$fis
SHA=0123456789abcdef0123456789abcdef01234567

_igual() {
  [[ "$2" == "$3" ]] && return 0
  printf 'FALHA %s: esperado <%s>, veio <%s>\n' "$1" "$2" "$3" >&2
  return 1
}

_linhas() {
  if [[ -f "$1" ]]; then wc -l < "$1"; else printf '0\n'; fi
}

_espera_contador() {
  local esperado=$1 prazo=$((SECONDS + 5)) n
  while :; do
    n=$(_linhas "$C")
    [[ "$n" == "$esperado" ]] && return 0
    if (( n > esperado || SECONDS >= prazo )); then
      _igual contador "$esperado" "$n"
      return 1
    fi
    /usr/bin/sleep 0.05
  done
}

_quieto() {
  local esperado=$1 prazo=$((SECONDS + 2))
  while (( SECONDS < prazo )); do
    _igual contador "$esperado" "$(_linhas "$C")" || return 1
    /usr/bin/sleep 0.05
  done
  _igual contador "$esperado" "$(_linhas "$C")"
}

# Plano exato e publicacao por rename. bin/acorda.py:19-42.
_arvore() {
  A="$T/c$1"
  O="$A/logs/OBRA-SELO"
  D="$A/logs/acorda/disparos.tsv"
  C="$A/contador"
  mkdir -p "$O/red" "$O/outro" "$A/logs/acorda"
  _lancador inteira
}

_lancador() {
  mkdir -p "$O/$1"
  cat > "$O/$1/lanca.sh" <<'LANCA'
#!/bin/bash
printf '%s\n' disparo >> "$SELO_CONTADOR"
LANCA
}

_plano() {
  local rc=$1 lanca=${2-}
  {
    printf '%s\n' '- estado: armada' '- quem: pista' "- travada por: $rc/r.rc"
    if [[ -n "$lanca" ]]; then printf '%s\n' "- lanca: $lanca/lanca.sh"; fi
  } > "$O/PROXIMO.md.novo"
  mv -T -- "$O/PROXIMO.md.novo" "$O/PROXIMO.md"
}

_publica() {
  printf 'rc=%s 12:34:56\n' "$2" > "$O/$1/r.rc.novo"
  mv -T -- "$O/$1/r.rc.novo" "$O/$1/r.rc"
}

_evento() {
  printf '%s\tlogs/OBRA-SELO/%s/r.rc\tlogs/OBRA-SELO/%s/lanca.sh\t%s\n' \
    "$1" "$2" "$3" "${4:-0}"
}

_par() {
  _evento RESERVADO "$@"
  _evento LANCADO "$@"
}

_rastro() {
  local atual=''
  if [[ -f "$D" ]]; then atual=$(cut -f2,4,5,6 "$D"); fi
  _igual trilha "$(printf '%s\n' "$@")" "$atual"
}

_passa() {
  SELO_CONTADOR="$C" timeout -k 1 10 python3 -B "$R/bin/acorda.py" --raiz "$A" --uma-vez
}

# Intercepta a chamada no limite de Popen. bin/acorda.py:45-54,62-91.
_borda() {
  SELO_CONTADOR="$C" timeout -k 1 10 python3 -B - "$R/bin/acorda.py" "$A" "$1" <<'PY'
import os
from pathlib import Path
import runpy
import subprocess
import sys

script, raiz, modo = sys.argv[1:]
a = Path(raiz)
abre = subprocess.Popen

def borda(argv, **kwargs):
    if modo == 'queda':
        os._exit(44)
    if modo == 'confere':
        registro = a / 'logs' / 'acorda'
        trava = registro / 'lanca.lock'
        rc = abre(['/usr/bin/flock', '-n', '-E', '42', str(trava), '/bin/true']).wait()
        assert rc == 42, f'lanca.lock livre ao abrir o shell (flock rc={rc})'
        trilha = registro / 'disparos.tsv'
        campos = [linha.split('\t') for linha in trilha.read_text().splitlines()]
        par = ['logs/OBRA-SELO/red/r.rc', 'logs/OBRA-SELO/inteira/lanca.sh', '0']
        assert [c[1] for c in campos if c[3:6] == par] == ['RESERVADO'], (
            'reserva do par precisa estar gravada antes do shell'
        )
    filho = abre(argv, **kwargs)
    if modo == 'captura':
        (a / 'geracao.shell').write_text(kwargs['env']['ACORDA_GERACAO'] + '\n')
    return filho

subprocess.Popen = borda
sys.argv = [script, '--raiz', raiz, '--uma-vez']
runpy.run_path(script, run_name='__main__')
PY
}

caso_1() (
  set -e
  _arvore 1
  _plano red inteira
  _publica red 0
  _passa
  _espera_contador 1
  _rastro "$(_par red inteira)"
)

caso_2() (
  set -e
  _arvore 2
  _plano red inteira
  _publica outro 0
  _passa
  _rastro
  _quieto 0
  _publica red 0
  _passa
  _espera_contador 1
  _rastro "$(_par red inteira)"
)

caso_3() (
  set -e
  _arvore 3
  _plano red inteira
  _publica red 1
  _passa
  _rastro
  _quieto 0
  _publica red 0
  _passa
  _espera_contador 1
  _rastro "$(_par red inteira)"
)

caso_4() (
  set -e
  _arvore 4
  _plano red inteira
  _publica red 0
  _borda confere & p1=$!
  _borda confere & p2=$!
  s1=0
  s2=0
  wait "$p1" || s1=$?
  wait "$p2" || s2=$?
  _igual executor_1 0 "$s1"
  _igual executor_2 0 "$s2"
  _espera_contador 1
  _passa
  _rastro "$(_par red inteira)"
  mkdir -p "$O/red2"
  _publica red2 0
  _plano red2 inteira
  _passa
  _rastro "$(_par red inteira)"
  _quieto 1
  _lancador inteira2
  _plano red inteira2
  _passa
  _rastro "$(_par red inteira)"
  _quieto 1
  _plano red2 inteira2
  _passa
  _espera_contador 2
  _rastro "$(_par red inteira)" "$(_par red2 inteira2)"
)

caso_5() (
  set -e
  _arvore 5
  _plano red inteira
  _publica red 0
  rc=0
  _borda queda || rc=$?
  _igual queda 44 "$rc"
  _rastro "$(_evento RESERVADO red inteira)"
  antes=$(cat "$D")
  _passa
  _igual reserva_preservada "$antes" "$(cat "$D")"
  _quieto 0
  mkdir -p "$O/red2"
  _lancador inteira2
  _plano red2 inteira2
  _publica red2 0
  _passa
  _espera_contador 1
  _rastro "$(_evento RESERVADO red inteira)" "$(_par red2 inteira2)"
)

# Git de fixture para a consulta do BACKLOG e a copia limpa da suite. [nao verificado]
# bin/rc_sem_colher.py:378-409; bin/suite.sh:374-386,436-459.
_duble_git() {
  mkdir -p "$A/fakebin" "$A/git-comum"
  cat > "$A/fakebin/git" <<'GIT'
#!/bin/bash
set -u
[[ "${1:-}" != --no-optional-locks ]] || shift
[[ "${1:-}" == -C ]] || exit 98
arvore=$2
shift 2
case "$*" in
  'show HEAD:app/docs/BACKLOG.md')
    [[ "$arvore" == "$SELO_RAIZ" ]] && cat "$SELO_RAIZ/backlog.head" ;;
  'rev-parse --verify -q HEAD^{commit}') [nao verificado]
    [[ "$arvore" == "$SELO_COPIA" ]] && printf '%s\n' "$SELO_SHA" ;;
  'rev-parse --show-toplevel')
    [[ "$arvore" == "$SELO_COPIA" ]] && printf '%s\n' "$arvore" ;;
  'rev-parse --path-format=absolute --git-common-dir')
    [[ "$arvore" == "$SELO_RAIZ" || "$arvore" == "$SELO_COPIA" ]] &&
      printf '%s\n' "$SELO_RAIZ/git-comum" ;;
  'status --porcelain --ignore-submodules=none --untracked-files=all --ignored=matching')
    [[ "$arvore" == "$SELO_COPIA" ]] ;;
  'config --bool core.sparseCheckout') exit 1 ;;
  "update-ref refs/pista/$SELO_SHA $SELO_SHA")
    [[ "$arvore" == "$SELO_COPIA" ]] && printf '%s\n' "$SELO_SHA" > "$SELO_RAIZ/pista.ref" ;;
  *) printf 'git inesperado: %s\n' "$*" >&2; exit 98 ;;
esac
GIT
  chmod +x "$A/fakebin/git"
}

_orfao() {
  local rc=0
  PATH="$A/fakebin:$PATH" SELO_RAIZ="$A" SELO_COPIA='' SELO_SHA="$SHA" \
    timeout -k 1 10 python3 -B "$R/bin/rc_sem_colher.py" --raiz "$A" > "$1" || rc=$?
  _igual rc_sem_colher 3 "$rc"
}

# bin/rc_sem_colher.py:168-181,441-467; bin/tests/test_rc_sem_colher.sh:73-79.
caso_6() (
  set -e
  _arvore 6
  _duble_git
  mkdir -p "$A/app/docs"
  printf '# RELATO\n' > "$A/app/docs/RELATO.md"
  cat > "$A/app/docs/BACKLOG.md" <<'BACKLOG'
<!-- ORDEM-VIVA-TOPO: OB-ORDEM -->
<!-- RAIAS OB-ORDEM: PRODUTO=; INSTRUMENTO= -->
<!-- OBRAS:INICIO -->
| id | o que | estado | aval | nota | quando |
|---|---|---|---|---|---|
| OB-ORDEM | a ordem | em curso | - | - | 26/11 |
<!-- OBRAS:FIM -->
BACKLOG
  cp "$A/app/docs/BACKLOG.md" "$A/backlog.head"
  _plano red
  touch -d '2 minutes ago' "$O/PROXIMO.md" "$O/inteira/lanca.sh"
  _publica red 0
  _orfao "$A/antes"
  _igual orfao "RC SEM COLHER OBRA-SELO red/r.rc $(date -r "$O/red/r.rc" +%H:%M) rc=0" "$(cat "$A/antes")"
  _passa
  _rastro
  _quieto 0
  _orfao "$A/depois"
  cmp "$A/antes" "$A/depois"
  _plano red inteira
  _passa
  _espera_contador 1
  _rastro "$(_par red inteira)"
)

# SSH/trava nos moldes de bin/tests/test_suite_rota_pista.sh:27-66,108-140.
_arvore_suite() {
  _duble_git
  COPIA="$A-copia"
  mkdir -p "$A/bin" "$COPIA/app"
  cp "$R/bin/suite.sh" "$R/bin/pausar.sh" "$A/bin/" [nao verificado]
  cat > "$A/bin/recursos.sh" <<'RECURSOS'
TESTE_DOCKER=''
TESTE_ENVFILE=/dev/null
teste_envfile() { :; }
camadas_da_imagem() { echo sha256:camadas-duble; }
RECURSOS
  printf 'LABELS="appA appB"\n' > "$A/bin/regua.sh"
  printf '#!/bin/bash\nprintf "\\n"\n' > "$A/bin/arvore_do_push.sh"
  cat > "$A/bin/trava_teste.sh" <<'TRAVA'
#!/bin/bash
printf '%s\n' "$*" >> "$SELO_RAIZ/trava.chamada"
exit 0
TRAVA
  cat > "$A/fakebin/docker" <<'DOCKER'
#!/bin/bash
[[ "$*" == 'image inspect -f {{.Id}} saas-hasner-core:latest' ]] || exit 98
printf 'sha256:duble\n'
DOCKER
  cat > "$A/fakebin/ssh" <<'SSH'
#!/bin/bash
set -eu
while (($#)) && [[ "$1" != pista3 ]]; do shift; done
[[ "${1:-}" == pista3 ]] || exit 98
shift
printf '%s\n' "$*" >> "$SELO_RAIZ/ssh.chamadas"
case "$1" in
  ping) printf 'pista ok srv-glpi nucleos=16 2026-11-26 12:00:00\n' ;;
  estado) printf '1126090000_bbbbbbbb fim rc=0\n' ;;
  pede)
    [[ "$2" == "$(cat "$SELO_RAIZ/pista.ref")" ]] || exit 98
    printf '%s\n' "$2" > "$SELO_RAIZ/pede.sha"
    if [[ "$SELO_PISTA" == sem_id ]]; then
      printf 'Connection reset by peer\n' >&2
      exit 255
    fi
    printf '1126120000_%s\n' "${2:0:8}" ;;
  espera)
    sha=$(cat "$SELO_RAIZ/pede.sha")
    [[ "$2" == "1126120000_${sha:0:8}" ]] || exit 98
    printf 'id=%s sha=%s rc=0 inicio=2026-11-26 12:00:01 fim=2026-11-26 12:01:00\n' "$2" "$sha"
    printf 'imagem=5397516d7fb4 pg=postgres nucleos=8 oom=0\nRan 2 tests in 0.5s\nOK\n' ;;
  log)
    sha=$(cat "$SELO_RAIZ/pede.sha")
    [[ "$2" == "1126120000_${sha:0:8}" ]] || exit 98
    printf 'Ran 2 tests in 0.5s\nOK\n' ;;
  *) exit 98 ;;
esac
SSH
  chmod +x "$A/fakebin/ssh" "$A/fakebin/docker"
}

_suite() {
  : > "$A/ssh.chamadas"
  : > "$A/trava.chamada"
  rm -f -- "$A/pede.sha" "$A/pista.ref"
  SUITE_RC=0
  env -i PATH="$A/fakebin:$PATH" LC_ALL=C TZ=UTC TMPDIR="$T" \
    SELO_RAIZ="$A" SELO_COPIA="$COPIA" SELO_SHA="$SHA" SELO_PISTA="$1" \
    ACORDA_GERACAO="$2" ACORDA_SHA="$SHA" \
    /usr/bin/timeout -k 1 12 /bin/bash "$A/bin/suite.sh" \ [nao verificado]
    --dir "$COPIA" --motivo 'pre-opus OBRA-SELO' > "$A/suite.out" 2>&1 || SUITE_RC=$? [nao verificado]
}

_pedes() { grep -c '^pede ' "$A/ssh.chamadas" || :; }

_pedido() {
  _igual pede 1 "$(_pedes)"
  grep -Fxq "pede $SHA --only appA appB" "$A/ssh.chamadas"
  _igual sha_recebido "$SHA" "$(cat "$A/pede.sha")"
}

_pista_ok() {
  _suite ok "$1"
  _igual suite_rc 0 "$SUITE_RC"
  _pedido
  _igual trava 0 "$(_linhas "$A/trava.chamada")"
  grep -Fxq "ROTA PISTA: fim job=1126120000_${SHA:0:8} rc=0 -> 0" "$A/suite.out" [nao verificado]
}

# bin/suite.sh:459-469,521-530,574-585.
caso_7() (
  set -e
  _arvore 7
  _arvore_suite
  _suite sem_id 0
  _pedido
  _igual trava 0 "$(_linhas "$A/trava.chamada")"
  _igual suite_rc 71 "$SUITE_RC"
  _pista_ok 0
)

# bin/acorda.py:55-60,84-90; bin/pausar.sh:49-63,73-90; bin/suite.sh:348-360,464-468,527-530.
caso_8() (
  set -e
  _arvore 8
  _arvore_suite
  _plano red inteira
  _publica red 0
  _borda captura
  _espera_contador 1
  antiga=$(cat "$A/geracao.shell")
  _igual geracao_do_shell 0 "$antiga"
  pausa="$A/logs/acorda/pausada"
  timeout -k 1 10 bash "$A/bin/pausar.sh" "$pausa" selo pulso soltar >/dev/null
  [[ -f "$pausa" ]]
  timeout -k 1 10 bash "$A/bin/pausar.sh" --soltar "$pausa" selo >/dev/null
  [[ ! -e "$pausa" && ! -L "$pausa" ]]
  nova=$(cat "$A/logs/acorda/geracao")
  _igual geracao_apos_pulso 1 "$nova"
  _suite ok "$antiga"
  _igual pede 0 "$(_pedes)"
  _igual trava 0 "$(_linhas "$A/trava.chamada")"
  _igual suite_rc 71 "$SUITE_RC"
  grep -Fq 'ACORDA: pausa ou geracao superada' "$A/suite.out" [nao verificado]
  _pista_ok "$nova"
)

falhou=0
for n in {1..8}; do
  "caso_$n"
  rc=$?
  if (( rc == 0 )); then
    printf 'OK caso %s\n' "$n"
  else
    printf 'FALHA caso %s (rc=%s)\n' "$n" "$rc" >&2
    if [[ -f "$T/c$n/suite.out" ]]; then cat "$T/c$n/suite.out" >&2; fi [nao verificado]
    falhou=1
  fi
done
exit "$falhou"
~~~

### Mutantes

Cada chamada abaixo aplica um mutante sobre uma cópia limpa da árvore. As âncoras são as da cópia fornecida. A coluna final indica a primeira asserção esperada no caso-alvo. Mortes em execução [nao verificado].

| mutante | patch | caso que morre |
|---|---|---|
| Só registra | `mut_acorda so_registra` | **1** — o contador fica em zero. `bin/acorda.py:83–91` |
| Usa qualquer recibo da obra | `mut_acorda qualquer_rc` | **2** — `outro/r.rc` gera reserva com `red/r.rc` ausente. `bin/acorda.py:32–42` |
| Dispensa o recibo ausente | `mut_acorda dispensa_rc` | **2** — o plano sem `red/r.rc` gera reserva. `bin/acorda.py:37–42` |
| Aceita recibo vermelho | `mut_acorda aceita_vermelho` | **3** — `rc=1 12:34:56` gera reserva. `bin/acorda.py:37–42` |
| Retira o `flock` | `mut_acorda sem_flock` | **4** — a sonda independente consegue tomar a trava na abertura do shell. `bin/acorda.py:52–54,83–89` |
| Reserva depois de abrir o shell | `mut_acorda reserva_depois` | **4** — falta `RESERVADO` na borda de `Popen`. **5** também cai, pois a queda deixa a trilha sem reserva. `bin/acorda.py:45–49,83–91` |
| Deduplica pelo par completo | `mut_acorda dedup_par` | **4** — trocar só o recibo acrescenta uma reserva. O selo também testa a troca isolada do lançador. `bin/acorda.py:63–71,79–84` |
| Deduplica por `LANCADO` | `mut_acorda dedup_lancado` | **5** — a retomada altera a trilha que continha só `RESERVADO`. `bin/acorda.py:63–71,79–91` |
| Descobre lançador | `mut_acorda descobre_lanca` | **6** — o plano sem `lanca` gera reserva. `bin/acorda.py:32–42,73–84` |
| Restaura fallback à VM | `mut_suite fallback_vm` | **7** — o pedido sem ID chega à trava simulada. `bin/suite.sh:464–468,521–530,574–585` |
| Confere só a pausa atual | `mut_suite so_pausa_atual` | **8** — a geração anterior envia um `pede` depois de soltar. `bin/suite.sh:348–360` · `bin/pausar.sh:49–63,73–79` |

#### Patches de `bin/acorda.py`

~~~bash
mut_acorda() {
  python3 -B - "$1" bin/acorda.py <<'PY'
from pathlib import Path
import sys

nome, arquivo = sys.argv[1:]
p = Path(arquivo)
s = p.read_text()

def troca(antes, depois):
    global s
    assert s.count(antes) == 1, antes
    s = s.replace(antes, depois, 1)

rc_campo = "    rc = campos.get('- travada por', '')\n"
lanca_campo = "    lanca = campos.get('- lanca', '')\n"
verde = "rc.read_text().split()[:1] in (['rc=0'], ['0'])" [nao verificado]
valida = f"    if _arquivo(rc) and _arquivo(lanca) and {verde}:\n" [nao verificado]
reserva = "_registra(trilha, 'RESERVADO', rc_rel, lanca_rel, geracao)\n"
lancado = "                _registra(trilha, 'LANCADO', rc_rel, lanca_rel, geracao, filho.pid)\n"

if nome == 'so_registra':
    abre = """                    filho = subprocess.Popen(
                        ['/bin/bash', str(lanca)], cwd=raiz, start_new_session=True,
                        env=dict(os.environ, ACORDA_GERACAO=geracao),
                        stdin=subprocess.DEVNULL, stdout=saida, stderr=subprocess.STDOUT,
                    )
"""
    troca(abre + lancado + '                filhos.append(filho)\n',
          lancado.replace('filho.pid', 'os.getpid()'))
elif nome == 'qualquer_rc':
    troca(rc_campo, rc_campo + """    if not (p.parent / rc).is_file():
        rc = next((str(q.relative_to(p.parent)) for q in sorted(p.parent.glob('*/r.rc'))), rc)
""")
elif nome == 'dispensa_rc':
    troca(valida, f"    if _arquivo(lanca) and (not rc.exists() or (_arquivo(rc) and {verde})):\n") [nao verificado]
elif nome == 'aceita_vermelho':
    troca(valida, '    if _arquivo(rc) and _arquivo(lanca):\n')
elif nome == 'sem_flock':
    troca('        fcntl.flock(trava, fcntl.LOCK_EX)\n', '')
elif nome == 'reserva_depois':
    troca('                    ' + reserva, '')
    troca(lancado, '                ' + reserva + lancado)
elif nome == 'dedup_par':
    troca('            rcs, lancas = set(), set()\n', '            pares = set()\n')
    troca('                    rcs.add(rc)\n                    lancas.add(lanca)\n',
          '                    pares.add((rc, lanca))\n')
    troca('                if rc_rel in rcs or lanca_rel in lancas:\n',
          '                if (rc_rel, lanca_rel) in pares:\n')
elif nome == 'dedup_lancado':
    troca("                if evento == 'RESERVADO':\n", "                if evento == 'LANCADO':\n")
elif nome == 'descobre_lanca':
    troca(lanca_campo, lanca_campo + """    if not lanca:
        lanca = next((str(q.relative_to(p.parent)) for q in sorted(p.parent.glob('*/lanca.sh'))), '')
""")
else:
    raise SystemExit(f'mutante desconhecido: {nome}')

p.write_text(s)
PY
}
~~~

#### Patches de `bin/suite.sh`

~~~bash
mut_suite() {
  python3 -B - "$1" bin/suite.sh <<'PY'
from pathlib import Path
import sys

nome, arquivo = sys.argv[1:]
p = Path(arquivo)
s = p.read_text()

if nome == 'fallback_vm':
    antes = '''if [ -n "${ACORDA_GERACAO:-}" ]; then
  _rota_infra "ACORDA: pedido de pista sem comprovacao de execucao"
  exit 71
fi
'''
    depois = ''
elif nome == 'so_pausa_atual':
    antes = ' || [ "$geracao" != "$ACORDA_GERACAO" ]'
    depois = ''
else:
    raise SystemExit(f'mutante desconhecido: {nome}')

assert s.count(antes) == 1, antes
p.write_text(s.replace(antes, depois, 1))
PY
}
~~~

## 03/12 09:39 · sessao 5cc147643041 · SITUACAO-LEITOR-CRU · construtor · origem=Code

**RESUMO —** A4d, F1p e os oito filtros passaram a consultar `esta_desligado`. Na c5, os dois testes do auditor contaram `2` em vez de `1`, e o selo apontou os dez sítios. Na c6, os quatro testes locais passaram, `rc=0`, e as dez reversões individuais falharam no selo, cada uma com `rc=1`. A integração dos módulos vizinhos segue [nao verificado]. `colaboradores/services/desligamento.py:25–52`, `chamados/tests/test_auditor_desligamento.py:44–63`, `core/tests/test_selo_leitores_de_desligamento.py:183–215`

| Item | Sítio | RED | Mutante | rc | Muda valor? |
|---|---|---|---|---|---|
| a | `chamados/management/commands/auditar_invariantes_chamados.py:1502` | A4d contou o afastado junto com o desligado | Restaurar `situacao != 'ativo'` | RED 1, c6 0, mutante 1 | Sim. Na fixture, A4d passa de 2 para 1 e o afastado segue para A4. `chamados/tests/test_auditor_desligamento.py:44–54` |
| a | `chamados/management/commands/auditar_invariantes_chamados.py:1689` | F1p contou o afastado junto com o desligado | Restaurar `situacao != 'ativo'` | RED 1, c6 0, mutante 1 | Sim. Na fixture, F1p passa de 2 para 1 e o afastado segue para o recorte sem dia. `chamados/tests/test_auditor_desligamento.py:56–63` |
| b | `relatorios/views.py:1613–1616` | Selo da árvore | Restaurar a tupla em `situacao__in` | Mutante 1 | O universo contado pode aumentar. |
| b | `relatorios/furos.py:123–132` | Selo da árvore | Restaurar a tupla em `situacao__in` | Mutante 1 | O conjunto avaliado pode aumentar. |
| b | `relatorios/services.py:106–112`, `:172`, `:224` | Selo da árvore | Restaurar a tupla padrão encaminhada ao filtro | Mutante 1 | A fila padrão pode aumentar. A lista explícita continua sendo aplicada quando fornecida. |
| b | `inteligencia/views.py:64–83` | Selo da árvore | Restaurar a lista em `situacao__in` | Mutante 1 | A contagem de afastamentos pode aumentar se houver ausência que cubra o dia. |
| b | `inteligencia/views.py:210–233`, `:261`, `:294` | Selo da árvore | Restaurar a lista em `situacao__in` | Mutante 1 | O filtro inicial muda. As saídas que o usam continuam exigindo `situacao='ativo'`. |
| b | `inteligencia/views.py:513–535`, `:579` | Selo da árvore | Restaurar a lista em `situacao__in` | Mutante 1 | A contagem de afastamentos e o nome da empresa no PDF podem mudar. |
| b | `inteligencia/calculadores.py:39–41`, `:140–142` | Selo da árvore nos dois sítios | Restaurar a tupla em cada filtro, em rodadas individuais | Mutante 1 em cada | O conjunto avaliado por ambas as métricas pode aumentar. |
| c | `core/tests/test_selo_leitores_de_desligamento.py:71–158`, `:183–215` | O selo apontou dez sítios na c5 | Restaurar o analisador da c5. Cinco casos positivos deixaram de ser detectados. | RED 1, c6 0, mutante 1 | O selo verifica `==` e `!=` nos ramos que alimentam o contador rotulado e a coleção em qualquer ordem. |

As quatro escolhas mantêm a mesma seleção nos oito filtros. Todos passam a incluir valores fora das escolhas, caso existam. O campo tem `null=False`, `blank=False` e `default="ativo"`. A quantidade de registros fora das escolhas e o efeito em produção estão [nao verificado]. `colaboradores/models.py:295–300`, `:323`, `colaboradores/services/desligamento.py:36–46`

Os módulos vizinhos pararam na importação do Django, antes dos testes. A certificação permanece com Code e opus [nao verificado]. `requirements.txt:13`, `docs/LEIS.md:147`

- Chamados auditor, `rc=1`. `chamados/tests/test_selo_a4_um_juiz.py:35`, `chamados/tests/test_selo_a4_turno_do_chamado.py:34`, `chamados/tests/test_selo_f1_cego.py:37`
- Relatórios, `rc=1`. `relatorios/tests/test_relatorios.py:3`, `relatorios/tests/test_e4_8_furos_le_a_lavra.py:31`, `relatorios/tests/test_selo_job_lote_espelho.py:39`
- Inteligência, `rc=1`. `inteligencia/tests/test_intel_juiz.py:7`, `inteligencia/tests/test_metrica_preenchimento.py:10`, `inteligencia/tests/test_metrica_marcos.py:9`

```text
OBRA: SITUACAO-LEITOR-CRU
LEI-AKITA origem=auditar_invariantes_chamados.py:1502, testemunha=esta_desligado, RED=test_auditor_desligamento.py:44 e :56 + test_selo_leitores_de_desligamento.py:183 e :200, quem-mais-le=F1p/relatorios/inteligencia, juizes novos=0, padrao=Single Source of Truth
```

- Achado fora do escopo. O teste antigo do F1 ainda procura `+ N de colaborador DESLIGADO`. O rótulo atual usa `PISO do F1: N de colaborador DESLIGADO`. `chamados/tests/test_selo_f1_cego.py:152`, `chamados/management/commands/auditar_invariantes_chamados.py:1754`

## 03/12 09:39 · sessao f2bf4ee160ce · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

RESUMO: cura implementada na cópia. C1–C7 passaram em memória. A suíte com banco e a certificação pelo Code e pelo opus ficam [nao verificado]. `app/ponto/tests/test_resolver_passa_na_frente.py:266`

| Caso | Sítio | rc sem cura | rc com cura | Mutante |
|---|---|---:|---:|---|
| C1 — encerra, lavra a célula e registra as três trilhas | `app/ponto/tests/test_resolver_passa_na_frente.py:266` | 1 | 0 | Remove a frase fixa e conserva o motivo. C1 falha, rc 1. |
| C2 — resposta posterior preserva o silêncio | `app/ponto/tests/test_resolver_passa_na_frente.py:285` | 1 | 0 | Descarta a seleção anterior à escrita e usa só o C6 posterior. O `SILENCIO` some, rc 1. |
| C3 — viva com resposta segue sem oferta | `app/ponto/tests/test_resolver_passa_na_frente.py:337` | 0 | 0 | Remove em memória a exclusão por pergunta viva. A oferta aparece, rc 1. |
| C4 — branco recusa com pergunta aberta, avulso e lote | `app/ponto/tests/test_resolver_passa_na_frente.py:296` | 1 | 0 | Remove a recusa por branco. O POST resolve o dia, rc 1. |
| C5 — lote recusa só o trancado | `app/ponto/tests/test_resolver_passa_na_frente.py:343` | 1 | 0 | Remove a guarda da tranca. O lote devolve sucesso integral, rc 1. |
| C6 — competência corrente segue sem oferta | `app/ponto/tests/test_resolver_passa_na_frente.py:361` | 0 | 0 | Remove em memória o corte de competência da oferta. A oferta aparece, rc 1. |
| C7 — histórico exige célula admin e expira na virada | `app/ponto/tests/test_resolver_passa_na_frente.py:313` | 1 | 0 | Remove a exigência da célula admin. A pergunta aparece indevidamente, rc 1. Remover apenas o recorte da competência também dá rc 1. |

C3 e C6 são controles da regra já presente na base. A matriz cobre esquecimento com horário e intervalo primeiro. Escala × jornada praticada e atestado ficaram fora. `app/colaboradores/services/calendario.py:117`, `app/ponto/tests/test_resolver_passa_na_frente.py:18`

| Caminho | Escritor único |
|---|---|
| Resolver | `fechar_o_fio_do_dia` entrega a `fechar_por_admin` a seleção feita sob a trava. O fechamento ocorre depois da escrita do dia. `app/ponto/services/veredito_celula.py:268`, `app/ponto/services/veredito_celula.py:220`, `app/ponto/services/veredito_celula.py:421` |
| C7 administrativa | `DisputaSupervisao.fechar` também chama `fechar_por_admin`. A C7 conduz a seleção e o estado da disputa. O carimbo e o `SILENCIO` convergem em `DecisaoPergunta.registrar`. `app/chamados/models.py:2304`, `app/chamados/models.py:2327`, `app/chamados/models.py:3752` |

**Censo quem-mais-lê**

- A grade continua a ler a oferta existente para o botão e o checkbox. Os formulários enviam o motivo, e a porta o exige só quando o C6 encontra pergunta aberta sem resposta. `app/colaboradores/services/calendario.py:117`, `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/ponto/views.py:3546`, `app/ponto/services/veredito_celula.py:278`
- O modal administrativo e o histórico do chamado leem a nota. O modal lê `ato_motivo` nas linhas que recebe de `respostas_anteriores`. A tela de auditoria lê a descrição, e o calendário lê autor e hora da decisão. `app/templates/chamados/partials/modal_fio.html:214`, `app/templates/chamados/partials/modal_fio.html:513`, `app/chamados/services/historico.py:80`, `app/templates/core/log_auditoria.html:73`, `app/ponto/services/veredito_celula.py:118`
- O GET do app lê o `SILENCIO` do Resolver e a célula admin na competência vigente. Cobrança e aviso de pendência seguem lendo a partição de pendentes. A renderização no cliente nativo está [nao verificado]. `app/api/views.py:2596`, `app/chamados/services/pergunta_no_app.py:80`, `app/chamados/services/cobranca.py:45`, `app/chamados/services/aviso_pendencia.py:7`
- A reconciliação final recebe trechos contíguos de dias aceitos, inclusive em lotes com datas esparsas. Retomar o intervalo inteiro ou recompor o turno vizinho trancado fez C5 falhar, rc 1 para cada mutante. `app/ponto/views.py:3550`, `app/ponto/nucleo.py:46`, `app/ponto/tests/test_resolver_passa_na_frente.py:343`

O recorte de vizinhos com `--only --seco` retornou rc 0. A matriz e os vizinhos executáveis sem banco somaram 21 testes verdes. A execução do recorte via `--only` usa a pista por rede ou Docker com banco, fora das permissões desta volta. `bin/suite.sh:302`, `bin/suite.sh:321`, `bin/suite.sh:564`, `app/chamados/tests/test_e4c_f6f7_c7_sem_banco.py:87`, `app/chamados/tests/test_e3_r3_c5_sem_banco.py:270`

```text
OBRA: RESOLVER-PASSA-NA-FRENTE

Exigir motivo no Resolver com pergunta aberta e publicar o encerramento no histórico do app

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:268, testemunha=app/docs/CORTES.md:634 e app/docs/RELATO.md:1059, RED=app/ponto/tests/test_resolver_passa_na_frente.py:266, quem-mais-le=grade do calendário e auditoria e fio do chamado e histórico do app e cobrança e reconciliação pós-vínculo, juizes novos=0, padrao=escritor unico
```

## 03/12 09:38 · sessao 9b646624e12b · RAMO2-B-EM-TURNO-QUE-CRUZA · construtor · origem=Code

**RESUMO** Atualizei a referência do teste para o `main` `57796e460`. O teste isolado passou com `rc 0` e falhou com o mutante em memória com `rc 1`. O patch ficou restrito ao comentário e ao hash de `MotorTurnoPartido`. [app/ponto/tests/test_ramo2b_c2u_escopo.py:73](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_ramo2b_c2u_escopo.py:73)

| item | sítio | RED | mutante | rc |
|---|---|---|---|---|
| SHA-256 do corpo das duas classes | `app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79` | O literal de `59600163c` falhou na igualdade de `MotorTurnoPartido`, na linha 79. O recálculo confirmou o literal de `MotorTurnoPartidoNoturno` na linha 76. Fonte dos dois hashes: `57796e460:app/ponto/motor_calculo_v2.py:3062,3755`. | Em memória, troquei `AUT_INTRA_MAX_S = 0` por `AUT_INTRA_MAX_S = 1` em `MotorTurnoPartido`, na linha `app/ponto/motor_calculo_v2.py:3165`. A igualdade falhou na linha 79 do teste. | Referência antiga **1** · corrigida **0** · mutante **1** |

O motor e o RED da c2y ficaram intactos no diff. A execução direta parou no import de `django.test`. Os três resultados da tabela vieram de `unittest` com a asserção original e as classes da cópia. Execução pelo Django e suíte completa **[nao verificado]**. `app/ponto/tests/test_ramo2b_c2u_escopo.py:8,79`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:509,524`.

```text
RAMO2-B c2z atualiza a referência dos motores partidos

OBRA: RAMO2-B-EM-TURNO-QUE-CRUZA
LEI-AKITA: origem=app/ponto/tests/test_ramo2b_c2u_escopo.py:73-75, testemunha=corpo das classes no main 57796e460, RED=referência antiga falha para MotorTurnoPartido em app/ponto/tests/test_ramo2b_c2u_escopo.py:79, quem-mais-le=app/ponto/tests/test_ramo2b_c2u_escopo.py:79, juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 09:35 · sessao 6178eb83240b · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

**RESUMO — 9 da obra | 0 de ambiente atribuídas | próximo: c2 construtor com dublê da carga da tarefa, atualização da cadeia da porta mantendo o teto de três e lastro no único `append` de `_retem`.** [app/folha/tests/test_retrato_por_que_por_dia.py:350] [app/folha/tests/test_retrato_por_que_por_dia.py:1363] [app/folha/export.py:1395]

| Teste | Causa | Sítio | Cura | [nao verificado]
|---|---|---|---|
| `test_RED_a_lavra_grava_motivos_por_dia_com_os_3_pares_da_fonte` | **Fixture.** `AttributeError` em `carga.tarefa` antes de comparar `motivos_por_dia` com `PARES`. A lista esperada tem quatro pares. | `app/folha/tests/test_retrato_por_que_por_dia.py:66`, `:352`, `:360`, `:362` · `app/chamados/services/tarefa_do_dia.py:909` | Em `_lavra`, devolver `_Carga()` no patch de `_carga` e retirar o patch de `_porta`. `_Carga().tarefa(...)` já devolve uma tarefa sem rota. `app/folha/tests/test_retrato_por_que_por_dia.py:352` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:33`, `:51` |
| `test_RED_a_linha_gravada_e_JSON_puro` | **Fixture.** Mesmo `AttributeError`, antes de conferir a chave e o round-trip JSON. | `app/folha/tests/test_retrato_por_que_por_dia.py:389`, `:391`, `:392` · `app/chamados/services/tarefa_do_dia.py:909` | Corrigir o dublê compartilhado em `_lavra` e manter a comparação da linha inteira após `json.dumps` e `json.loads`. `app/folha/tests/test_retrato_por_que_por_dia.py:352`, `:392` |
| `test_a_lavra_NAO_chama_o_retentor_de_novo` | **Fixture.** Mesmo `AttributeError`, antes de `assertEqual(1, _ret.call_count)` e das checagens de datas. | `app/folha/tests/test_retrato_por_que_por_dia.py:372`, `:373`, `:374` · `app/chamados/services/tarefa_do_dia.py:909` | Corrigir o dublê compartilhado e manter a expectativa de uma chamada ao retentor. `app/folha/tests/test_retrato_por_que_por_dia.py:352`, `:373` |
| `test_ferias_segue_com_as_datas_planas_e_SEM_par` | **Fixture.** O furo da mesma bancada dispara o `AttributeError` antes de o teste chegar à linha de férias e conferir as datas e a ausência de pares. | `app/folha/tests/test_retrato_por_que_por_dia.py:345`, `:380`, `:382`, `:383` · `app/folha/fora_da_folha.py:221` · `app/chamados/services/tarefa_do_dia.py:909` | Corrigir o mesmo dublê em `_lavra` e manter as duas asserções de férias. `app/folha/tests/test_retrato_por_que_por_dia.py:352`, `:382`, `:383` |
| `test_a_lavra_REAL_faz_NO_MAXIMO_as_TRES_chamadas_medidas_ao_laco_cada_uma_com_dono` | **Teste com cadeia antiga.** A asserção exige que cada cadeia observada esteja na lista permitida. A terceira ainda exige `fora_da_folha._porta`, que saiu desse caminho na c1. A contagem e a pilha efetivas da pista ficam [não verificado]. | `app/folha/tests/test_retrato_por_que_por_dia.py:1368`, `:1450`, `:1472` · `app/folha/fora_da_folha.py:221` · `app/chamados/services/tarefa_do_dia.py:909` | Fazer o coletor incluir o quadro `tarefa_do_dia.publicacao_da_retencao` e usá-lo no lugar de `_porta` na terceira cadeia esperada. Manter o teto, uma ocorrência por cadeia, a antivacuidade e zero chamadas para o isento. `app/folha/tests/test_retrato_por_que_por_dia.py:1368`, `:1373`, `:1450`, `:1475`, `:1480` |
| `test_a_fonte_REAL_passa_o_fecho` | **Produção da c1.** A primeira asserção recebe `DENTRO DE _retem` pela segunda escrita na coleção, `dias[-1]['chamados_acusadores'] = …`. | `app/folha/tests/test_retrato_por_que_por_dia.py:638`, `:723`, `:1107` · `app/folha/export.py:1397`, `:1400` | Preencher `chamados_acusadores` no próprio dicionário do único `dias.append`. Usar a tupla lida da ata quando `com_lastro` e `espelho_cobranca_indevida` se aplicarem, e `()` nos demais casos. Remover a escrita posterior. `app/folha/export.py:1395` |
| `test_RED_todo_codigo_emitido_tem_rotulo_no_mapa_de_export` | **Produção da c1.** `assertEqual([], _problemas(...))` recebe `FORMA NAO RESOLVIDA` pela mesma escrita posterior. Os oito códigos têm rótulo. | `app/folha/tests/test_retrato_por_que_por_dia.py:981`, `:1005` · `app/folha/export.py:1355`, `:1400` · `app/escala/models.py:1780` | Montar o lastro no `append` de `_retem` e manter o mapa e a asserção. `app/folha/export.py:1355`, `:1397` · `app/folha/tests/test_retrato_por_que_por_dia.py:1005` |
| `test_a_varredura_real_NAO_e_vazia` | **Produção da c1.** Falha em `assertEqual([], _nr)`. A varredura encontra os oito códigos e também acusa a escrita posterior. | `app/folha/tests/test_retrato_por_que_por_dia.py:586`, `:1019`, `:1020` · `app/folha/export.py:1400` | Montar o lastro no `append` de `_retem` e manter a verificação da varredura contra `VEREDITOS_ACUSAM`. `app/folha/export.py:1397` · `app/folha/tests/test_retrato_por_que_por_dia.py:1019`, `:1020` |
| `test_o_selo_FICA_verde_com_mapa_completo` | **Produção da c1.** `assertEqual([], _problemas(..., self._falso()))` recebe a mesma `FORMA NAO RESOLVIDA`, mesmo com o mapa sintético completo. | `app/folha/tests/test_retrato_por_que_por_dia.py:981`, `:1025`, `:1028` · `app/folha/export.py:1400` | Montar o lastro no `append` de `_retem` e manter o selo do mapa completo. `app/folha/export.py:1397` · `app/folha/tests/test_retrato_por_que_por_dia.py:1028` |

**Os quatro `ERROR` têm a mesma causa reproduzível na c1.** A fixture entrega `None` como carga e intercepta `_porta`. A lavra chama `publicacao_da_retencao` diretamente. Executei esse corpo isolado com a carga da fixture e reproduzi `AttributeError: 'NoneType' object has no attribute 'tarefa'` na linha 909. Os tracebacks da pista ficam [não verificado]. [app/folha/tests/test_retrato_por_que_por_dia.py:350] [app/folha/fora_da_folha.py:208] [app/folha/fora_da_folha.py:221] [app/chamados/services/tarefa_do_dia.py:909] [nao verificado]

**Ambiente e base.** O anexo também lista os testes de pares e de JSON como `ERROR` no `RED_base`. No pai `8cca5719b`, o caminho passa pela `_porta` que a fixture intercepta. A causa dos dois erros do pai e qualquer efeito do repouso C7 `57796e460` sobre o resultado da pista ficam [não verificado]. A checagem isolada dos quatro selos passou com o produtor do pai, falhou com o da c1 e passou com a cura proposta em memória. [8cca5719b/app/folha/fora_da_folha.py:233] [app/folha/tests/test_retrato_por_que_por_dia.py:353] [app/folha/tests/test_retrato_por_que_por_dia.py:977] [app/folha/export.py:1395]

## 03/12 09:33 · sessao 862edb03cea5 · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

**RESUMO** Referência antiga no teste, com a divergência já presente na base da c2y (`59600163c:app/ponto/motor_calculo_v2.py:3213`, `039c869f3:app/ponto/motor_calculo_v2.py:3432`) | Cura em `app/ponto/tests/test_ramo2b_c2u_escopo.py:73–75` | Próximo passo proposto: **c2z construtor, só no teste**.

1. **O que o teste compara.** Para cada classe, calcula o SHA-256 do texto-fonte inteiro retornado por `inspect.getsource`, retirando as quebras de linha finais, e compara com um hash literal. Os dois literais foram extraídos de `59600163c`. O teste consulta o fonte das classes importadas na execução e usa os hashes fixos como referência. `app/ponto/tests/test_ramo2b_c2u_escopo.py:13,72–79`, `59600163c:app/ponto/motor_calculo_v2.py:2975,3677`.

2. **Por que caiu e de quem é a queda.** No corpo antigo de `MotorTurnoPartido`, o laço registrava todos os minutos trabalhados de cada período na dobra do feriado e o alerta usava `trab_dia`. Na c2y, o bloco chama `_escrever_dobra_do_dia(periodos_dia)`, que exclui o suprimido da dobra, e o alerta usa `_dobra`. A mudança veio de `20d14dfaa` e entrou no `main` em `03e430f59`, antes da C7. Os corpos das duas classes são idênticos no `main` usado no encaixe (`bf674e931`), na base `039c869f3`, na c2y e em `57796e460`. A falha registrada é do teste com a referência antiga. `59600163c:app/ponto/motor_calculo_v2.py:3213–3228`, `20d14dfaa:app/ponto/motor_calculo_v2.py:3272`, `03e430f59:app/ponto/motor_calculo_v2.py:3287`, `bf674e931:app/ponto/motor_calculo_v2.py:3062,3755`, `039c869f3:app/ponto/motor_calculo_v2.py:3193,3902`, `f4ac27a9c:app/ponto/motor_calculo_v2.py:3164,3402–3411,3873`, `57796e460:app/ponto/motor_calculo_v2.py:3062,3755`, `green_falha.txt:18–32`.

3. **Cura exata.** Na linha 73, documentar `bf674e931:app/ponto/motor_calculo_v2.py` como fonte dos hashes. Na linha 75, trocar o esperado de `MotorTurnoPartido` por `1f7ea603d29fdfbd9c499be22f1b1c63db9b870a14ce7e068d8a6decfbde0152`. Preservar o hash de `MotorTurnoPartidoNoturno` e a igualdade exata do SHA-256 do fonte inteiro para as duas classes. O recálculo em leitura bateu para ambas na base e na c2y. `app/ponto/tests/test_ramo2b_c2u_escopo.py:73–79`, `bf674e931:app/ponto/motor_calculo_v2.py:3062,3755`, `039c869f3:app/ponto/motor_calculo_v2.py:3193,3902`, `f4ac27a9c:app/ponto/motor_calculo_v2.py:3164,3873`. Placar da pista após a cura: [nao verificado].

## 03/12 09:32 · sessao 06ff8a0ae23c · PISTA3-CHROMIUM-SAI · verificador · origem=Code

RESUMO: BLOQUEIA 2 | próximo: tratar falhas CDP durante o encerramento e ajustar os controles de falha esperada | onde: [smoke_feriado_chromium_sonda.js:107](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:107), [test_smoke_clique_feriado_vira_trabalho.py:611](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:611)

### 1. Os três bloqueios da c9

1. **Aceite sem medição concluída — curado no lançador, com regressão nos testes consumidores.** Na c9, o coletor de console podia emitir `pronto: true` com `motivo` antes de o corpo da medição rodar, e o lançador aceitava esse sinal. A c10 exige a etapa final e `motivo` nulo ou ausente. A rejeição preserva as medidas, grava `pronto: false` e marca saída `1`. Com isso, os três controles de falha esperada — gatilho ausente, drawer fechado e exceção na medição — param na exigência de saída `0`, antes de conferir o diagnóstico. O validador desses controles também exige `pronto: true`. [Coletor:44](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:44) · [Lançador:182](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium.js:182) · [Validador:532](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:532) · [Controles:634](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:634)
2. **Erros CDP e de pipe — cura parcial.** O auxiliar da c9 aceitava `exceptionDetails` com texto vazio, o prazo podia terminar com saída `0` e JSON inválido ou falhas dos pipes herdados escapavam do diagnóstico estruturado. A c10 trata esses casos e invalida o sinal se a limpeza do auxiliar falhar. Ainda há uma saída `0` com erro de CDP no encerramento, descrita no item 3. [Resposta CDP:58](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:58) · [Leitura e escrita:27](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:27) · [Prazo:318](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium.js:318) · [Limpeza:264](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_controlado.js:264)
3. **Ponte de ações do feriado — curada.** Na c9, a string local `acao`, lida do JSON, encobria a função da ponte. A c10 usa `pedeAcao` nas chamadas geradas. Em memória, a fonte atual pediu `temDrawer`, `abreDrawer` e `fechaDrawer` tanto para `feriado` quanto para `batida`. Com o nome antigo, as duas variantes falharam antes do primeiro pedido com `acao is not a function`. [String local:136](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:136) · [Ponte:190](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:190) · [Transformação:237](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:237)

### 2. A página consegue produzir sucesso sem a sonda?

**Nenhum caminho encontrado no código revisado.** O aceite exige o binding nativo do mundo isolado, na sessão e no frame esperados. O lançador ainda compara a identidade do documento. Atribuições a `window.*` e `postMessage` ficam fora desse caminho. O encaminhamento do console chama o coletor isolado com um texto serializado e produz um `motivo`, inclusive quando o texto é vazio. A c10 rejeita esse terminal. O simulador pode fabricar um evento de binding sem executar a medição, por construção. Esse evento vem do filho CDP controlado. Chromium real fica [nao verificado]. [Registro do binding:292](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium.js:292) · [Identidade:165](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium.js:165) · [Console:243](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium.js:243) · [Simulador:88](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_controlado.js:88)

### 3. Diagnóstico e código de saída

- **Saída `0` com erro confirmado em memória.** Após publicar `pronto: true`, o lançador entra em encerramento. A guarda `!encerrando` descarta `Inspector.targetCrashed` mesmo na sessão correta. Com o filho fechando em `0` e os pipes completos, o lançador também termina em `0`, sem diagnóstico do crash. A ocorrência dessa sequência em Chromium real fica [nao verificado]. [Guarda:105](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:105) · [Fechamento:129](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:129)
- **Saída `1` com diagnóstico incompleto, também confirmado em memória.** Um quadro inválido aborta o laço de leitura do lote. Um erro válido de `Runtime.evaluate` que venha logo depois, no mesmo trecho, é descartado. Só o erro de JSON do `CDP fd 4` aparece. [Parser:27](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:27)

### 4. Onde os testes novos mordem [nao verificado]

Os resultados e diagnósticos esperados apareceram em memória, com CDP e pipes simulados. A execução integral da suíte em Node e Chromium fica [nao verificado]. [nao verificado]

| Caso | Primeira asserção que acusa a falta da cura |
|---|---|
| Três terminais inválidos | Espera saída `1`. Sem a guarda, os três saem `0`. [Teste:166](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:166) |
| Prazo sem medição e com parcial | O motivo já existia. A diferença é a saída `1`. A largura parcial também é conferida. [Teste:180](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:180) |
| Alvo fechado com Chromium vivo | Exige o par `Target.detachedFromTarget` e motivo. Sem o tratamento, só aparece o prazo. [Caso:186](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:186) · [Asserção:560](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:560) |
| JSON inválido | Exige diagnóstico estruturado de `CDP fd 4`. Na c9 o parser lançava antes do diagnóstico. [Teste:232](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:232) |
| Exceção CDP com texto vazio | Exige o diagnóstico de `Runtime.evaluate`. Sem a cura, o sinal sobrevive e a saída é `0`. [Teste:258](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:258) |
| Pipes herdados, fd 3 e fd 4 | Exige o canal e o motivo no diagnóstico do simulador. Na c9 faltava o tratador de leitura e a escrita síncrona podia lançar direto. [Teste:289](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:289) |
| Ponte do drawer, nas duas ações | Com o nome antigo, o processo ainda sai `0`. A comparação dos pedidos e do motivo acusa a regressão. [Teste:335](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:335) · [Asserção:338](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:338) |

### 5. Capturas e escopo

Os novos tratadores de rejeição registram por método ou canal, ou devolvem o erro como resposta CDP. A deduplicação suprime a repetição do mesmo objeto de erro após o primeiro registro. Os silêncios que encontrei são a guarda de encerramento e o descarte do restante do lote. [Deduplicação:17](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:17) · [Resposta do auxiliar:335](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_controlado.js:335)

Os quatro blobs da cópia conferem com o `delta.diff` anexo e estão no escopo autorizado. O `HEAD~1..HEAD` completo e a ausência de alterações fora do anexo ficam [nao verificado].

## 03/12 09:31 · sessao 20583d251025 · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO — A c17 verifica por AST as duas chamadas da cadeia `montar_chamados_fio → carga_dos_cartoes_do_fio → chamado_que_lista`. O selo passou com rc 0 e caiu com rc 1 em cada mutante. O diff ficou restrito ao teste. `app/chamados/tests/test_validar_pergunta_listada.py:83`

| item | sitio | RED | mutante | rc |
|---|---|---|---|---:|
| c16 | `dfb96e003:app/chamados/tests/test_validar_pergunta_listada.py:87` | A busca textual falha porque a chamada ao juiz está no helper. | — | 1 |
| c17 | `app/chamados/tests/test_validar_pergunta_listada.py:89` | — | — | 0 |
| Helper → juiz | `app/chamados/services/fio.py:346` | A asserção da linha 98 acusa a falta de `chamado_que_lista`. | Usa só `p.chamado_destino_id` e deixa a chamada original em comentário. | 1 |
| Montador → helper | `app/chamados/services/fio.py:377` | A asserção da linha 98 acusa a falta de `carga_dos_cartoes_do_fio`. | Atribui cinco dicionários vazios e deixa a chamada original em comentário. | 1 |

Executei apenas `test_um_juiz_tres_consumidores` com `unittest`, sem banco e com os mutantes em memória. O módulo completo no runner Django fica [nao verificado]. `app/chamados/tests/test_validar_pergunta_listada.py:54` · `app/chamados/tests/test_validar_pergunta_listada.py:83`

```text
OBRA: E4C-F5-82-FALTA

Verifica por AST a cadeia de chamadas do fio ao juiz da âncora

LEI-AKITA origem=app/chamados/tests/test_validar_pergunta_listada.py:87, testemunha=chamado_que_lista, RED=c16 falha na busca textual e a c17 falha pela chamada ausente em cada mutante (rc 1), quem-mais-le=processar_post_fio (app/chamados/services/fio.py:784) e detalhe_local (app/chamados/views.py:506), juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 09:31 · sessao 921f61ae5795 · FIO-DUP · leitura · origem=Code

**RESUMO — 13 falhas: 4 tetos de queries excedidos após a ampliação do gate, 1 teste novo de ressurreição que registrou zero chamadas à porta e 7 falhas de OS6 ligadas ao mesmo dublê incompleto. Nenhuma queda em `8cca5719b` está demonstrada [nao verificado].** `app/ponto/tests/test_selo_chokepoint_escrita.py:349`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:622`, `app/ponto/tests/test_os6_turno_aberto_saida.py:481`, `app/chamados/models.py:733`.

| teste | causa | sítio | da c3? | [nao verificado]
|---|---|---|---|
| `test_gate_da_premissa_fecha_com_dia_e_celula` | Teto **64 > 62**. O fechamento passou na asserção anterior. `app/ponto/tests/test_selo_chokepoint_escrita.py:453–454` | **Código:** reduzir as leituras do gate de conversa em `app/chamados/models.py:735–736` e `app/ponto/supra_juiz.py:572–575`. O teto está em `app/ponto/tests/test_selo_chokepoint_escrita.py:134`. | **Sim, pelo caminho de código.** A categoria `Ausencia` antes pulava o gate. `app/ponto/tests/test_selo_chokepoint_escrita.py:439–442`, `8cca5719b:app/chamados/models.py:743`. |
| `test_gravar_estado_sem_pergunta` | Teto **32 > 30**. Apesar do nome, a captura envolve `reconciliar()` inteiro, que chama o gate antes de gravar o estado. `app/ponto/tests/test_selo_chokepoint_escrita.py:417–421`, `app/chamados/models.py:678–682`, `:713` | **Código:** mesmo gate e mesmas leituras. O teto está em `app/ponto/tests/test_selo_chokepoint_escrita.py:124`. | **Sim, pelo caminho de código.** A categoria `turno_aberto` antes pulava o gate. `app/ponto/tests/test_selo_chokepoint_escrita.py:356–360`, `8cca5719b:app/chamados/models.py:743`. |
| `test_registrar_batida_com_1_furo_vivo_que_ela_fecha` | Teto **255 > 254**. O chamado fechou. `app/ponto/tests/test_selo_chokepoint_escrita.py:491–494` | **Código:** reaproveitar a carga de destino do cartório e tratar em lote a leitura de origem que hoje roda no gate de cada chamado. `app/ponto/services/cartorio.py:145–146`, `:1583–1587`, `app/ponto/supra_juiz.py:552–575`. Teto em `app/ponto/tests/test_selo_chokepoint_escrita.py:218`. | **Sim, pelo caminho de código.** A batida leva um chamado `Ausencia` ao gate ampliado. `app/ponto/tests/test_selo_chokepoint_escrita.py:472–485`, `app/chamados/models.py:733–736`. |
| `test_registrar_batida_com_3_furos_vivos_que_ela_fecha` | Teto **321 > 318**. Os três chamados fecharam. O excesso de **+3**, ante **+1** com um chamado, é compatível com a consulta de origem por chamado. A atribuição de cada SQL é [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:491–499`, `app/ponto/supra_juiz.py:558`, `:573` | **Código:** mesma correção em lote. `app/ponto/services/cartorio.py:145–146`, `:1583–1587`, `app/ponto/supra_juiz.py:572–575`. Teto em `app/ponto/tests/test_selo_chokepoint_escrita.py:254`. | **Sim, pelo caminho de código.** O lote chama `reconciliar()` para cada candidato. `app/ponto/services/cartorio.py:1587`, `app/chamados/models.py:713`, `:733–736`. |
| `test_fio_dup_pula_sem_resolvedora_e_fio_vivo_mas_ressuscita_fio_morto` | **Zero chamadas** a `ressuscitar_perguntas`. A fixture prova que `p` morreu, mas o cartório decide pelo conjunto de resolvedoras e pelo estado do chamado. O desvio exato antes da chamada é [nao verificado]. `app/ponto/tests/test_fechar3_troca_escala_gate.py:602–622`, `app/ponto/services/cartorio.py:1697–1728` | **Teste:** montar o caso positivo com chamado vivo, fio inteiro morto, sem resposta e com uma pergunta elegível. Há uma fixture de referência em `app/ponto/tests/test_o261_cobrado_le_o_fio.py:267–291`. Validar essas pré-condições antes da segunda chamada e incluir `out` e `linhas` no diagnóstico em `app/ponto/tests/test_fechar3_troca_escala_gate.py:602–629`. | **O teste é novo na c3.** A porta de ressurreição fica fora do gate alterado. Regressão funcional da c3 [nao verificado]. `app/ponto/tests/test_fechar3_troca_escala_gate.py:589`, `app/ponto/services/cartorio.py:1705–1728`. |
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | `ImportError` na retratação de premissa. O dublê de `ponto.supra_juiz` omite `perguntas_que_seguram_csf`. `app/ponto/tests/test_os6_turno_aberto_saida.py:481`, `:587` | **Teste:** fornecer essa função no dublê, com `**corte` e retorno `[]` para o cenário sem resposta pendente. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`, `app/chamados/models.py:735–738`. | **Sim, efeito da c3 sobre a fixture.** |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | Mesmo `ImportError` na segunda passada, após a falha de C7 injetada. `app/ponto/tests/test_os6_turno_aberto_saida.py:544–545`, `:570–587` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | Mesmo `ImportError` na repetição após a falha de carimbo injetada. `app/ponto/tests/test_os6_turno_aberto_saida.py:180–185`, `:570–587` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | Mesmo `ImportError` na repetição após a falha de C6 injetada. `app/ponto/tests/test_os6_turno_aberto_saida.py:546–554`, `:570–587` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | Mesmo `ImportError` no consumidor, antes das asserções finais de retenção. `app/ponto/tests/test_os6_turno_aberto_saida.py:586–605` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | O trace mostra o chamado ainda `aberto`. O código explica o sintoma: a retratação captura o erro da premissa e o consumidor ainda chega à fábrica. A falha injetada da fábrica, o carimbo e o fecho da disputa passam nas asserções anteriores. `app/chamados/reconciliador.py:1655–1660`, `:1532–1546`, `app/ponto/tests/test_os6_turno_aberto_saida.py:558–567` | **Teste:** completar o mesmo dublê e manter a asserção de fechamento. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`, `:567`. | **Sim, por inferência da mesma lacuna no dublê.** O trace deste caso mostra o status, e o import vem do gate. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`, `:567`, `app/chamados/models.py:733–736`. |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | Mesmo `ImportError` na repetição, depois das asserções sobre a falha de inserção K6. `app/ponto/tests/test_os6_turno_aberto_saida.py:570–587` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | Mesmo `ImportError` no evento corrente. O teste cai antes de conferir que o evento futuro ficou pendente. `app/ponto/tests/test_os6_turno_aberto_saida.py:555–557`, `:586–592` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |

Os sete testes OS6 **já estão em `8cca5719b`**. Nessa base, o gate retorna antes do import para a categoria `turno_aberto` usada pela fixture. Isso explica por que o dublê passou a quebrar com a c3. O resultado da suíte na base segue [nao verificado]. `8cca5719b:app/ponto/tests/test_os6_turno_aberto_saida.py:91–113`, `8cca5719b:app/chamados/models.py:743–746`, `app/ponto/management/commands/processar_alertas_turno.py:335–345`.

Para os quatro tetos, a c4 deve preservar a proteção de **origem e destino** e medir o custo após reduzir as leituras. Se sobrar um custo legítimo, C8 exige justificar a subida ao lado de cada teto. `app/ponto/supra_juiz.py:561–576`, `PLANO_PISCADA.md:10–15`.

## 03/12 09:28 · sessao 42db9795c9cf · E4C-F5-82-FALTA · leitura · origem=Code

RESUMO — A c16 quebrou a asserção textual da linha 87 ao extrair a carga do fio para um helper. A base da worktree já satisfazia essa asserção. A cura é no teste. `app/chamados/tests/test_validar_pergunta_listada.py:87` · `app/chamados/services/fio.py:346` · `app/chamados/services/fio.py:377` · `dc4b9867d:app/chamados/services/fio.py:332`

1. **Causa.** O trace falha no `assertIn` que procura `chamado_que_lista` no fonte de `montar_chamados_fio`. Na c16, o montador chama `carga_dos_cartoes_do_fio` na linha 377. O helper chama `chamado_que_lista` na linha 346 e usa o resultado para agrupar as perguntas por cartão na linha 349. `app/chamados/tests/test_validar_pergunta_listada.py:87` · `app/chamados/services/fio.py:377` · `app/chamados/services/fio.py:346` · `app/chamados/services/fio.py:349`

2. **Efeito da c16.** Conferi as três buscas textuais no fonte. Todas são satisfeitas na base `dc4b9867d` e no pai imediato `5b3135424`. Na c16, só a busca da linha 87 falha. A chamada direta ainda estava dentro do montador na linha 332 da base e na linha 354 do pai. Execução do teste Django nesses dois commits [nao verificado]. `app/chamados/tests/test_validar_pergunta_listada.py:87` · `app/chamados/tests/test_validar_pergunta_listada.py:88` · `app/chamados/tests/test_validar_pergunta_listada.py:89` · `dc4b9867d:app/chamados/services/fio.py:332` · `5b3135424:app/chamados/services/fio.py:354`

3. **Cura.** Na linha 87, verificar a cadeia `montar_chamados_fio` → `carga_dos_cartoes_do_fio` → `chamado_que_lista`. A **Lei Única da Âncora** exige que a listagem e a validação usem a mesma regra: a pergunta fica no `chamado_destino` quando ele existe e cai no chamado da disputa quando falta destino. A listagem em lote e as duas portas de validação já leem essa regra. `app/chamados/tests/test_validar_pergunta_listada.py:87` · `app/chamados/services/fio.py:100` · `app/chamados/services/fio.py:117` · `app/chamados/services/fio.py:377` · `app/chamados/services/fio.py:346` · `app/chamados/services/fio.py:784` · `app/chamados/views.py:506`

## 03/12 09:27 · sessao 7f64aad74f38 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

RESUMO — A `ESPERA_UNICA` já detecta a chegada do `.rc`. O rascunho põe o disparo em `bin/acorda.py`, fora do turno da sessão, para executar uma vez o `lanca.sh` que a sessão armou no `PROXIMO.md`. O diff passou em `git apply --check` contra a cópia. A identidade do HEAD e a meta de 6 h estão [nao verificado]. `bin/disjuntor.py:2767–2774` · `app/docs/PROMPTS.md:3402–3404`

## 1. Onde o rc chega

- **`ESPERA_UNICA` é o ponto que já vê a chegada.** Ela consulta os órfãos ao entrar, procura `.rc` por `ctime` para pegar publicação por `rename`, e lista os caminhos encontrados. Seu laço depende de um comando da sessão e só entra se a consulta inicial devolver `0`. Há registro de `rc 3` por OCIOSA impedindo que ela durma. Serve como referência de observação. O escritor único do disparo proposto é o executor destacado. `bin/disjuntor.py:2767–2774` · `app/docs/RELATO.md:87`
- **`rc_sem_colher.py` é a consulta.** Ele seleciona o `.rc` mais recente da obra e cruza caminho, hora e marcas de colheita. O Stop prova `ESPERANDO` e libera ou avisa no fechamento do turno. O wrapper publica um sidecar terminal do construtor, uma borda específica desse produtor. `bin/rc_sem_colher.py:135–181,441–467` · `bin/hook_stop_fila1.py:896–905,1818–1828` · `bin/codex_pergunta.sh:723–744`

## 2. O mínimo no `PROXIMO.md`

A sessão admite a obra, prepara a cópia e escreve o lançador. Para esta fatia, proponho armar **RED-CERTO e inteira pré-Opus**. O RED pode ser armado quando o produtor publicar um `r.rc` verde que certifique que `mut.json` e os insumos foram preparados. A inteira pode ser armada no `r.rc` verde do RED-CERTO da mesma candidata congelada. Chamadas Codex ficam com a sessão nesta entrega. A entrada interna ainda precisa da porta comum de anexos e B3 e da vinculação da reserva ao início efetivo. `app/docs/PROMPTS.md:3364,3402–3404` · `app/docs/RELATO.md:72–79` · `bin/disjuntor.py:2340–2379,3078–3102` · `bin/codex_pergunta.sh:938–984`

Formato proposto, com caminhos relativos a `logs/<OBRA>/`. Os literais `armada` e `pista` são a adesão explícita ao disparo. Os valores dos arquivos vivos estão [nao verificado]. `app/docs/PROMPTS.md:3404` · `app/docs/RELATO.md:75` · `bin/acorda.py:19–42` no diff

```markdown
- estado: armada
- quem: pista
- travada por: red19/r.rc
- proximo: inteira pre-opus da volta 19
- lanca: inteira19/lanca.sh
```

A sessão publica o cabeçalho por `rename` sob `logs/acorda/lanca.lock`. Para passo armado, `travada por` aponta para **um recibo terminal exato**, publicado por `rename` com `rc=0` ou `0`. Se houver várias condições, a sessão aponta para um recibo que já as certifique ou deixa a etapa para despacho manual. Cada execução usa caminhos novos e imutáveis, inclusive para o recibo e o lançador. A sessão deixa `ACORDA_SHA` fixado no lançador para cada chamada à suite. `proximo` é texto para a sessão. `bin/acorda.py:19–42,52–91` no diff · `bin/suite.sh:344–365` no diff · `app/docs/PROMPTS.md:3404`

## 3. Rascunho do patch

Depois do gatilho autorizado, a sessão pode subir o executor destacado a partir da raiz com `mkdir -p logs/acorda && setsid -f python3 bin/acorda.py </dev/null >>logs/acorda/observador.log 2>&1`. Ele confere os planos armados a cada 5 s, inclusive na retomada, sem ordenar obras ou inferir etapas. A `ESPERA_UNICA` desta cópia continua podendo acordar por `.rc`. O disparo automático independe desse turno. O re-pouso que autoriza a ativação está [nao verificado]. `app/docs/PROMPTS.md:3402` · `bin/disjuntor.py:2767–2774` · `bin/acorda.py:52–112` no diff

- **Uma vez e com trilha.** Sob a mesma trava, `RESERVADO` grava e sincroniza a marca antes de abrir o shell. Tanto o caminho do `rc` quanto o do `lanca.sh` impedem repetição. `LANCADO` grava data, `HH:MM:SS`, PID do executor e do shell, recibo e lançador. Prova de início do job vem do ID e do recibo da suite. Uma reserva sem confirmação fica pendente de reconciliação. A trilha fica em `logs/acorda/disparos.tsv`, fora da pasta da obra que o leitor usa para inferir colheita. `bin/acorda.py:45–91` no diff · `bin/suite.sh:446–498` · `bin/rc_sem_colher.py:135–181`
- **Banco e sombra.** A VM já passa por `trava_teste.sh`. A rota remota chama `pista3 pede` e acompanha o ID aceito. O executor remoto e a exclusão por banco na pista viva estão [nao verificado]. A sombra já usa `logs/sombra.lock` para `--refazer`, `--bloco` e `--com-a-sombra`. O rascunho reaproveita as filas existentes, sem acrescentar trava de banco ou de sombra. A trava nova ordena reserva, pausa e envio. O ajuste na suite fecha a ida à VM quando a rota automática encontra um aceite incerto. A ordem do portão da sombra segue sendo uma decisão da sessão. `bin/suite.sh:441–453,501–507,559–570` · `bin/trava_teste.sh:21–42` · `bin/sombra_trava.sh:15–38` · `bin/sombra.sh:436–461` · `app/docs/PROMPTS.md:3403`
- **Verificação.** A cópia veio sem `.git`. Conferi a aplicação do diff em modo de checagem, a sintaxe e, em memória, o disparo, as recusas e a deduplicação com `Popen` simulado. Pista, concorrência real e recuperação após queda estão [nao verificado]. `bin/acorda.py:19–91` no diff · `bin/tests/test_suite_rota_pista.sh:189–213`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
new file mode 100644
--- /dev/null
+++ b/bin/acorda.py
@@ -0,0 +1,112 @@
+#!/usr/bin/env python3
+"""Dispara passos mecanicos ja armados no PROXIMO.md da obra."""
+import argparse
+import fcntl
+import os
+import re
+import subprocess
+import time
+from pathlib import Path
+
+
+_CAMPOS = {'- estado', '- quem', '- travada por', '- lanca'}
+
+
+def _arquivo(p):
+    return p.is_file() and p.resolve() == p
+
+
+def _plano(p):
+    if not _arquivo(p):
+        return None
+    campos = {}
+    for linha in p.read_text().splitlines():
+        chave, _, valor = linha.partition(':')
+        if chave in _CAMPOS:
+            if chave in campos:
+                return None
+            campos[chave] = valor.strip()
+    if (campos.get('- estado'), campos.get('- quem')) != ('armada', 'pista'):
+        return None
+
+    etapa = r'[A-Za-z0-9][A-Za-z0-9_.-]*'
+    rc = campos.get('- travada por', '')
+    lanca = campos.get('- lanca', '')
+    if not re.fullmatch(etapa + r'/r\.rc', rc) or not re.fullmatch(etapa + r'/lanca\.sh', lanca):
+        return None
+    rc, lanca = p.parent / rc, p.parent / lanca
+    if rc.parent == lanca.parent or os.path.lexists(lanca.with_name('r.rc')):
+        return None
+    if _arquivo(rc) and _arquivo(lanca) and rc.read_text().strip() in ('rc=0', '0'):
+        return rc, lanca
+    return None
+
+
+def _registra(trilha, evento, rc, lanca, geracao, filho='-'):
+    hora = time.strftime('%Y-%m-%d %H:%M:%S')
+    trilha.write(f'{hora}\t{evento}\tacorda:{os.getpid()}\t{rc}\t{lanca}\t{geracao}\t{filho}\n')
+    trilha.flush()
+    os.fsync(trilha.fileno())
+
+
+def _passagem(raiz, registro, filhos):
+    with (registro / 'lanca.lock').open('a') as trava:
+        fcntl.flock(trava, fcntl.LOCK_EX)
+        if os.path.lexists(registro / 'pausada'):
+            return
+        seq = registro / 'geracao'
+        geracao = seq.read_text().strip() if seq.exists() else '0'
+        if not re.fullmatch(r'[0-9]+', geracao):
+            raise ValueError('acorda: geracao invalida')
+
+        with (registro / 'disparos.tsv').open('a+') as trilha:
+            trilha.seek(0)
+            rcs, lancas = set(), set()
+            for linha in trilha:
+                if not linha.endswith('\n'):
+                    raise ValueError('acorda: trilha incompleta')
+                _, evento, _, rc, lanca, _, _ = linha.rstrip('\n').split('\t')
+                if evento == 'RESERVADO':
+                    rcs.add(rc)
+                    lancas.add(lanca)
+
+            for p in (raiz / 'logs').glob('*/PROXIMO.md'):
+                if not re.fullmatch(r'[A-Z0-9][A-Z0-9-]+', p.parent.name):
+                    continue
+                plano = _plano(p)
+                if plano is None:
+                    continue
+                rc, lanca = plano
+                rc_rel, lanca_rel = str(rc.relative_to(raiz)), str(lanca.relative_to(raiz))
+                if rc_rel in rcs or lanca_rel in lancas:
+                    continue
+                with (registro / f'{p.parent.name}.{lanca.parent.name}.out').open('ab') as saida:
+                    _registra(trilha, 'RESERVADO', rc_rel, lanca_rel, geracao)
+                    filho = subprocess.Popen(
+                        ['/bin/bash', str(lanca)], cwd=raiz, start_new_session=True,
+                        env=dict(os.environ, ACORDA_GERACAO=geracao),
+                        stdin=subprocess.DEVNULL, stdout=saida, stderr=subprocess.STDOUT,
+                    )
+                _registra(trilha, 'LANCADO', rc_rel, lanca_rel, geracao, filho.pid)
+                filhos.append(filho)
+
+
+def main():
+    parser = argparse.ArgumentParser(description=__doc__)
+    parser.add_argument('--raiz', type=Path, default=Path(__file__).resolve().parent.parent)
+    parser.add_argument('--uma-vez', action='store_true')
+    args = parser.parse_args()
+    raiz = args.raiz.resolve()
+    registro = raiz / 'logs' / 'acorda'
+    registro.mkdir(parents=True, exist_ok=True)
+    filhos = []
+    while True:
+        _passagem(raiz, registro, filhos)
+        filhos[:] = [filho for filho in filhos if filho.poll() is None]
+        if args.uma_vez:
+            return
+        time.sleep(5)
+
+
+if __name__ == '__main__':
+    main()
diff --git a/bin/pausar.sh b/bin/pausar.sh
--- a/bin/pausar.sh
+++ b/bin/pausar.sh
@@ -30,4 +30,14 @@
   flock -w 30 "$_PM" || { echo "pausar: meta-trava $_VG/meta.lock nao veio em 30 s: nada mudou" >&2; exit 3; }   #V:meta
 }
 
+_ACORDA_SEQ=''
+_meta_acorda() {
+  local registro="$RAIZ/logs/acorda"
+  [ "$(realpath -m -- "$1")" = "$registro/pausada" ] || return 0
+  exec {_PA}>>"$registro/lanca.lock" && flock -w 75 "$_PA" || {
+    echo "pausar: trava do ACORDA indisponivel" >&2; exit 3;
+  }
+  _ACORDA_SEQ="$registro/geracao"
+}
+
 case "${1:-}" in
@@ -39,3 +49,4 @@
   --soltar)
     f="${2:?uso: --soltar <arquivo> \"<quem>\"}"; quem="${3:-?}"
+    _meta_acorda "$f"
     [ -f "$f" ] || { echo "nao estava pausado: $f"; exit 0; }
@@ -62,3 +73,10 @@
 cobre="${5:-}"
+_meta_acorda "$f"
+if [ -n "$_ACORDA_SEQ" ]; then
+  s=0
+  [ ! -e "$_ACORDA_SEQ" ] || s=$(cat "$_ACORDA_SEQ") || exit 3
+  [[ "$s" =~ ^[0-9]+$ ]] || exit 3
+  printf '%s\n' "$((10#$s + 1))" > "$_ACORDA_SEQ.novo" && mv -fT "$_ACORDA_SEQ.novo" "$_ACORDA_SEQ" || exit 3
+fi
 {
   echo "QUEM=$quem"
diff --git a/bin/suite.sh b/bin/suite.sh
--- a/bin/suite.sh
+++ b/bin/suite.sh
@@ -344,7 +344,21 @@
 _RP_SSH=(ssh -o BatchMode=yes -o ConnectTimeout=5)
 _RP_VM=''
 _rota_vm() { echo "ROTA VM: $*"; _RP_VM=1; }
 _rota_infra() { echo "ERRO-INFRA PISTA: $*"; echo "bin/suite.sh: ERRO-INFRA PISTA: $* -- rc 71, nao cai na VM" >&2; return 71; } [nao verificado]
+_pede_pista() (
+  local sha_pedido="$1" registro="$RAIZ/logs/acorda" geracao=0
+  shift
+  if [ -n "${ACORDA_GERACAO:-}" ]; then
+    [ "$sha_pedido" = "${ACORDA_SHA:-}" ] || { echo "ACORDA: SHA fora do plano" >&2; return 71; }
+    exec 9>>"$registro/lanca.lock" && flock -w 75 9 || return 71
+    [ ! -e "$registro/geracao" ] || geracao=$(cat "$registro/geracao") || return 71
+    if [ -e "$registro/pausada" ] || [ -L "$registro/pausada" ] || [ "$geracao" != "$ACORDA_GERACAO" ]; then
+      echo "ACORDA: pausa ou geracao superada" >&2
+      return 71
+    fi
+  fi
+  timeout -k 5 60 "${_RP_SSH[@]}" pista3 "$@" 2>&1
+)
 _rp_ts() {   # "AAAA-MM-DD HH:MM:SS" -> epoch; saida vazia = nao leu (o `date -d ""` do GNU daria a meia-noite)
   [[ "$1" =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}\ [0-9]{2}:[0-9]{2}:[0-9]{2}$ ]] || return 0
   date -d "$1" +%s 2>/dev/null
@@ -369,3 +383,7 @@
   st=$(timeout -k 5 30 git --no-optional-locks -C "$DIR" status --porcelain --ignore-submodules=none --untracked-files=all --ignored=matching 2>/dev/null) \
     || { _rota_vm "git status de '$DIR' falhou"; return; }
+  if [ -n "${ACORDA_GERACAO:-}" ] && [ -n "$(sed '/^!! /d' <<< "$st")" ]; then
+    _rota_infra "ACORDA: copia suja"
+    return 71
+  fi
   # o run da VM monta app/ inteiro; a foto so leva o que o git ve: IGNORADO em app/ (fora __pycache__/.pyc e o
@@ -443,5 +461,5 @@
   # --only por ultimo: o resto sao labels (ja na forma de label, sem glob: set -f). Sem recorte (a inteira pre-opus) vao as
   # LABELS da regua, a MESMA fonte que o executor da VM usa (${ONLY:-$LABELS}); recorte explicito leva o argv que a VM receberia
   args+=(--only ${ONLY:-$LABELS})
-  out=$(timeout -k 5 60 "${_RP_SSH[@]}" pista3 "${args[@]}" 2>&1); rc=$?
+  out=$(_pede_pista "$sha" "${args[@]}" 2>&1); rc=$?
   id=$(/bin/grep -xE "[0-9]{10}_${sha:0:8}" <<< "$out" | tail -1)   # a linha do id; aviso no stderr nao a apaga
@@ -505,6 +523,10 @@
   case "$MOTIVO" in pouso*) _rota_vm "--motivo '$MOTIVO': pouso fica na VM (a pista nao certifica pouso por esta porta)" ;; [nao verificado]
     *) _rota_pista; _rp=$? ;; esac
   [ -n "$_RP_VM" ] || exit "$_rp"   # aceito: o rc e o do job (ou 71 ERRO-INFRA); so ROTA VM segue para a trava
 fi
+if [ -n "${ACORDA_GERACAO:-}" ]; then
+  _rota_infra "ACORDA: pedido de pista sem comprovacao de execucao"
+  exit 71
+fi
 
 # A SENHA SO PELO ARQUIVO, NUNCA NO ARGV (corte 25/09 08:4x, SEGREDO-FORA-DO-ARGV): argv e publico e
```

## 4. RED e mutantes

Num selo de host, usar uma árvore descartável, um `lanca.sh` que só acrescente uma linha a um contador e `acorda.py --raiz <árvore> --uma-vez`. Esperar o contador aparecer antes de concluir o positivo. Nos negativos, usar o mesmo lançador e terminar com um controle positivo para provar que o preparo estava válido. Para a suite, reaproveitar o SSH e a trava simulados do selo da rota. Os resultados abaixo são asserções propostas. O ensaio ponta a ponta está [nao verificado]. `bin/acorda.py:82–108` no diff · `bin/tests/test_rc_sem_colher.sh:835–843` · `bin/tests/test_suite_rota_pista.sh:189–213`

| caso | sitio | sem patch | com patch |
|---|---|---|---|
| Publicar por `rename` o `r.rc` verde nomeado no plano armado | `bin/disjuntor.py:2767–2774` · `bin/acorda.py:19–42,73–91` no diff | A espera vê o rc. Contador `0`, RED. | Contador `1`, uma reserva e um lançamento para o par. Morre o mutante que só registra e omite `Popen`. |
| Chega `outro/r.rc`, enquanto `travada por: red/r.rc` segue ausente | `bin/acorda.py:32–42` no diff | Contador `0`. Controle negativo. | Contador `0` e zero reservas. Ao publicar `red/r.rc` verde, sobe para `1`. Morrem os mutantes que usam qualquer rc da obra ou dispensam o rc da trava. |
| O rc da trava chega vermelho | `bin/acorda.py:36–42` no diff | Contador `0`. Controle negativo. | Contador `0`. Morre o mutante que aceita qualquer conteúdo terminal. |
| Repetir a observação, inclusive com dois executores concorrentes. Depois trocar só o rc ou só o lançador | `bin/acorda.py:52–91` no diff | Contador `0`, RED na asserção de exatamente um. | Contador `1`. Morrem os mutantes que retiram a trava, registram só depois de abrir o shell ou deduplicam apenas pelo par completo. |
| Simular queda após persistir `RESERVADO`, antes de `LANCADO` | `bin/acorda.py:45–50,63–91` no diff | A reserva inexiste. | A retomada conserva a reserva. Morre o mutante que deduplica só por `LANCADO`. |
| `PROXIMO.md` sem `lanca`, escrito antes do rc órfão | `bin/rc_sem_colher.py:168–181,447–454` · `bin/acorda.py:32–42` no diff | Contador `0` e `RC SEM COLHER`. Controle de regressão. | Mesma saída e zero reservas. Morre o mutante que descobre um lançador por conta própria. |
| A pista pode ter aceitado o pedido, mas a resposta vem sem ID | `bin/suite.sh:446–453,501–507` · `bin/suite.sh:523–532` no diff | A rota atual pode chegar à trava da VM. | Um `pede`, zero idas à VM, `rc 71`. Morre o mutante que restaura o fallback no disparo armado. |
| Pausar e soltar entre a abertura do shell e o envio à pista | `bin/pausar.sh:73–82` · `bin/suite.sh:348–361` no diff | A borda de envio desconhece a geração do piloto. | Zero `pede` para a geração anterior. Morre o mutante que confere só a presença atual do arquivo de pausa. |

## 5. Medida do PRONTO

Medir **do `fim` da tentativa anterior ao `ini` da seguinte, na mesma obra**, com os dois `ini` dentro da janela de 6 h. O comando casa `ini` e `fim` pela chave do wrapper, conta sobreposição como zero espera e informa pares cujo `fim` ficou fora da janela ou faltou. `chamadas.log` mede tentativas do wrapper. Os disparos mecânicos têm prova na trilha do ACORDA. A linha de base publicada informa 70 passagens e mediana de 16 min. O algoritmo usado para produzi-la e o resultado pós-patch estão [nao verificado]. `bin/codex_pergunta.sh:709–714,729–734,772–773` · `app/docs/PROMPTS.md:3402` · `bin/acorda.py:45–50,82–91` no diff

Rodar na raiz, no relógio local do log, ao fechar as 6 h de uso. Para repetir a mesma janela, substituir `$(date '+%F %T')` pelo fim impresso na primeira execução. A saída é `0` para mediana **estritamente abaixo** de 5 min, `1` para 5 min ou mais e `2` para janela sem pares mensuráveis. `bin/codex_pergunta.sh:729–734,772–773` · `app/docs/PROMPTS.md:3402`

```bash
python3 - logs/codex/chamadas.log "$(date '+%F %T')" <<'PY'
from collections import defaultdict
from datetime import datetime, timedelta
from itertools import pairwise
from statistics import median
import sys

fim = datetime.fromisoformat(sys.argv[2])
inicio = fim - timedelta(hours=6)
por_obra = defaultdict(list)
pendentes = {}

with open(sys.argv[1], encoding='utf-8', errors='replace') as entrada:
    for linha in entrada:
        p = linha.split('\t', 6)
        if len(p) < 7 or p[5] not in ('ini', 'fim'):
            continue
        hora = datetime.fromisoformat(p[0])
        chave = (p[1], p[3], p[4])
        if p[5] == 'ini':
            chamada = [hora, None]
            pendentes[chave] = chamada
            if inicio <= hora < fim:
                por_obra[p[1]].append(chamada)
        elif chave in pendentes:
            pendentes.pop(chave)[1] = hora

intervalos = []
sem_fim = sobrepostas = 0
for chamadas in por_obra.values():
    chamadas.sort(key=lambda c: c[0])
    for anterior, atual in pairwise(chamadas):
        if anterior[1] is None or anterior[1] >= fim:
            sem_fim += 1
            continue
        segundos = (atual[0] - anterior[1]).total_seconds()
        sobrepostas += segundos < 0
        intervalos.append(max(0, segundos))

print(f'janela=[{inicio}, {fim}) n={len(intervalos)} sem_fim_na_janela={sem_fim} sobrepostas={sobrepostas}')
if not intervalos:
    raise SystemExit(2)
m = median(intervalos)
print(f'mediana_min={m / 60:.3f} pronto={int(m < 300)}')
raise SystemExit(0 if m < 300 else 1)
PY
```

## 03/12 09:22 · sessao 1ba597f117a7 · C7-TELA-ADMIN-ENCERRA · sonda · origem=Code

RESUMO — Melhor candidato da saída: colab `1058`, disputa `8649`. Marcar só `#66135` e observar `#66136`. Competência aberta, ausência de tranca no dia e elegibilidade de `#66135` para o encerramento em produção [nao verificado].

**Por que esse caso.** O recorte lista exatamente duas vivas, ambas em `02/12/2026`, o par mais recente entre os casos com duas vivas [nao verificado]. O juiz elimina perguntas quando a tranca se aplica, mas um toque administrativo posterior pode devolver a pergunta à fila mesmo com a competência trancada. A seleção também pode ser recusada se `#66135` tiver resposta sem veredito. `app/chamados/juizes.py:1132`, `app/chamados/juizes.py:1141`, `app/chamados/juizes.py:1515`, `app/chamados/models.py:2215`

**Antes.** `/chamados/colaborador/1058/disputas/` lista as disputas abertas. O cartão `#8649` mostra todas as perguntas com caixa de seleção, estado, marco, dia e texto. Marcar só `#66135`, preencher o motivo e enviar. `app/chamados/urls.py:23`, `app/chamados/views_disputa_admin.py:43`, `app/templates/chamados/disputa_admin.html:13`

**Depois, se o ato for aceito e `#66136` seguir viva.** O cartão `#8649` continua na tela com `#66135` como **Resolvida** e `#66136` ainda listada. O aviso exibe `_SEGUE_ABERTA` seguido de `_ENCERRADAS`: “O motivo ficou registrado. A disputa segue aberta: ainda há pergunta viva ou resposta sem veredito. Perguntas encerradas: #66135.” `app/chamados/models.py:2325`, `app/chamados/models.py:3518`, `app/templates/chamados/disputa_admin.html:21`, `app/chamados/views_disputa_admin.py:28`, `app/chamados/views_disputa_admin.py:83`, `app/chamados/views_disputa_admin.py:105`

**Sonda.** Não sei se falhou. O recorte termina em `TOTAL`. `rc`, eventual erro e hash da cópia [nao verificado].

## 03/12 09:17 · sessao 060175cf84e7 · RESOLVER-PASSA-NA-FRENTE · censo · origem=Code

RESUMO: achado 3 | proximo: c1 construtor | onde: app/ponto/services/veredito_celula.py:216

## CENSO

leitores:

- Oferta do Resolver. `resolver_dia_oferecido` lê último recurso, data passada e status do dia. O cálculo de último recurso exclui dia com pergunta viva. A grade lê a oferta para exibir o botão avulso e o checkbox do lote. app/colaboradores/services/calendario.py:97 app/colaboradores/services/calendario.py:117 app/colaboradores/services/calendario.py:779 app/templates/colaboradores/partials/_calendario_grade.html:138
- Perguntas do dia. `fechar_o_fio_do_dia` lê as candidatas por colaborador e dia do turno, exclui conversas e confirma a vitalidade pelo C6 sob a trava. O app identifica pendência pela leitura composta, pelo juiz `pergunta_respondida` e pela disputa aberta. app/ponto/services/veredito_celula.py:176 app/ponto/services/veredito_celula.py:180 app/ponto/services/veredito_celula.py:193 app/chamados/services/pergunta_no_app.py:88
- `ato_motivo`. O modal do fio exibe esse campo nas linhas que recebe de `respostas_anteriores`. Essa seleção inclui respostas superadas, reaberturas e recusas. O `SILENCIO` gravado pelo Resolver fica fora dessa seleção. app/templates/chamados/partials/modal_fio.html:207 app/templates/chamados/partials/modal_fio.html:214 app/chamados/models.py:4197 app/chamados/models.py:4585
- Nota do chamado. O modal administrativo mostra `FollowupChamado.conteudo` e o histórico do chamado lê o mesmo conteúdo. A API de chamados também lê os followups, mas o filtro do colaborador só deixa passar nota de sistema que contenha `justificativa`. app/templates/chamados/partials/modal_fio.html:501 app/templates/chamados/partials/modal_fio.html:513 app/chamados/services/historico.py:80 app/api/views.py:1118 app/api/views.py:62
- `LogAuditoria` do Resolver. A tela de auditoria consulta as linhas e exibe `descricao`. O leitor `decisao_do_dia` busca a ação `veredito_celula` para obter autor e hora. app/core/views.py:709 app/templates/core/log_auditoria.html:73 app/ponto/services/veredito_celula.py:74 app/ponto/services/veredito_celula.py:115
- HISTÓRICO do app. `GET disputa/perguntas/` serializa `consulta_do_app()['historico']` com `DecisaoPergunta.composta`. Hoje a partição começa pelo universo vivo do C6, portanto o histórico atual não retém as perguntas encerradas pelo Resolver. app/api/urls.py:92 app/api/views.py:2553 app/api/views.py:2585 app/chamados/services/pergunta_no_app.py:65 app/chamados/services/pergunta_no_app.py:77
- Célula decidida pelo admin. `decisao_do_dia` lê `CelulaDia.veredito`, `veredito_via` e `veredito_em`, seleciona a via `admin` e já alimenta o calendário. `janela_atual(data, empresa)` dá o fim da competência que contém o dia. app/ponto/services/veredito_celula.py:76 app/ponto/services/veredito_celula.py:85 app/ponto/services/veredito_celula.py:107 app/colaboradores/services/calendario.py:445 app/ponto/janelas.py:60
- Trava e exportação. `competencia_trancada` lê a linha viva de `PeriodoFechado`. `competencia_entregue` lê o TXT vigente. A guarda de batida e flip consulta `ponto.janelas.competencia_fechada`, que lê `FechamentoMensal` aprovado ou exportado. O POST do Resolver segue direto ao serviço sem recusa geral de competência, e o C6 só consulta a tranca no fechamento das perguntas. app/ponto/services/fechamento.py:1600 app/folha/export.py:661 app/ponto/janelas.py:75 app/ponto/registro_batida.py:156 app/ponto/services/flip_batida.py:37 app/ponto/views.py:3546 app/ponto/services/veredito_celula.py:189 app/chamados/juizes.py:1515
- `VIAS_QUE_VENCEM_A_RESPOSTA` mora em `PerguntaDisputa`. Leem a tupla o C6 em `_pergunta_viva_calc` e a face SQL `q_vivas`. app/chamados/models.py:2981 app/chamados/juizes.py:1522 app/chamados/models.py:4004

escritores:

- Porta do Resolver. `POST celula/veredito/` recebe `data` no avulso ou `datas` no lote, exige `regularizar_batida` e despacha uma vez por dia distinto. Hoje o despacho segue sem ler ou passar motivo. app/ponto/urls.py:58 app/ponto/views.py:3524 app/ponto/views.py:3528 app/ponto/views.py:3548
- Fechamento de sempre do Resolver. `veredito_celula` chama `fechar_o_fio_do_dia`, que monta o `SILENCIO` com `ato_motivo` hoje fixado em `dia_decidido_pelo_admin: <data>`. `PerguntaDisputa.fechar_por_admin` carimba `admin_decidiu` por `carimbar_identidade`, que entrega projeção e ato ao mesmo `DecisaoPergunta.registrar`. app/ponto/services/veredito_celula.py:352 app/ponto/services/veredito_celula.py:200 app/chamados/models.py:3524 app/chamados/models.py:3752 app/chamados/models.py:5068
- Encerramento da C7. `encerrar_disputa_admin` lê o motivo e as perguntas escolhidas, chama `DisputaSupervisao.admin_encerra` e chega a `DisputaSupervisao.fechar`. A C7 monta seu `SILENCIO` e chama o mesmo `fechar_por_admin`. A view grava auditoria própria quando o ato fecha a disputa. app/chamados/views_disputa_admin.py:74 app/chamados/models.py:2350 app/chamados/models.py:2304 app/chamados/views_disputa_admin.py:88
- Chamado e nota. O fechamento do dia chama `transicionar_com_pauta` com `ChamadoColaborador.reconciliar`, que passa por `_gravar_estado`. Quando a transição ocorre, o fechamento chama `nota.anexar_ocorrencia` para gravar o `FollowupChamado`. O sinal da disputa fechada também passa por `reconciliar` para o chamado-pai e usa a mesma porta de nota. app/ponto/services/veredito_celula.py:207 app/chamados/models.py:682 app/chamados/models.py:213 app/chamados/services/nota.py:75 app/chamados/signals.py:44
- Célula e auditoria. O Resolver pede `lavrar_veredito(via='admin')` à porta da célula e registra o ato via `registrar_log`, que delega a `core.observ.evento`. A lavra também emite `veredito_celula` para a célula. app/ponto/services/veredito_celula.py:357 app/ponto/services/veredito_celula.py:361 app/ponto/portas/celula.py:1137 app/core/auditoria.py:19 app/core/observ.py:152

decisoes:

- Contrato V2 (1). Exigir motivo no avulso e no lote quando o dia tem pergunta aberta. Conferir a abertura antes das escritas do Resolver. app/ponto/views.py:3528 app/ponto/views.py:3548 app/ponto/services/veredito_celula.py:229 app/docs/RELATO.md:1059
- Contrato V2 (2). Com motivo, gravar `resolvido pelo supervisor antes da resposta` no `LogAuditoria`, na nota do chamado e no `ato_motivo` das perguntas encerradas pelo ato. app/ponto/services/veredito_celula.py:200 app/ponto/services/veredito_celula.py:210 app/ponto/services/veredito_celula.py:361 app/docs/BACKLOG.md:2107
- Contrato V2 (3). Mostrar `resolvido pelo supervisor` no HISTÓRICO do app até o fim da competência do dia, lendo a célula decidida pelo admin. app/api/views.py:2585 app/ponto/services/veredito_celula.py:85 app/ponto/janelas.py:60
- Contrato V2 (4). Recusar o dia trancado na porta, antes da primeira escrita, pela competência do dia. No lote, a reconciliação final hoje recebe o intervalo de todas as datas pedidas quando alguma tem sucesso. Esse caminho também precisa respeitar a recusa. app/ponto/services/veredito_celula.py:229 app/ponto/services/fechamento.py:1600 app/folha/export.py:661 app/ponto/views.py:3558 app/colaboradores/services/pos_vinculo.py:64
- Fechar pelo escritor de sempre deixado pela C7, sem fechamento novo. Manter `fechar_o_fio_do_dia` no Resolver e a cadeia comum `fechar_por_admin` → `carimbar_identidade` → `DecisaoPergunta.registrar`. Usar os escritores atuais de estado e de nota do chamado. app/ponto/services/veredito_celula.py:200 app/ponto/services/veredito_celula.py:208 app/chamados/models.py:2304 app/chamados/models.py:3541 app/chamados/models.py:3752
- Motivo só com pergunta aberta. Dia sem pergunta aberta segue pelo Resolver sem exigência de motivo e sem a frase reservada ao encerramento antes da resposta. app/ponto/views.py:3548 app/ponto/services/veredito_celula.py:180 app/docs/RELATO.md:1059
- Zero juiz novo. Reusar o C6, a leitura da célula e os juízes de competência existentes. app/chamados/juizes.py:919 app/ponto/services/veredito_celula.py:85 app/ponto/services/fechamento.py:1600 app/folha/export.py:661
- Zero migration. Usar os campos existentes de `DecisaoPergunta`, `FollowupChamado`, `LogAuditoria` e `CelulaDia`. app/chamados/models.py:4596 app/chamados/models.py:1834 app/core/models.py:285 app/escala/models.py:1783
- Sem tocar `VIAS_QUE_VENCEM_A_RESPOSTA` nem a oferta. A conferência da oferta no POST está registrada sem vez. app/chamados/models.py:2981 app/colaboradores/services/calendario.py:97 app/docs/BACKLOG.md:2108
- RED primeiro pela matriz C1-C7, cobrindo as portas e leitores do contrato V2. O requisito da matriz consta na cópia. O conteúdo de cada caso está [nao verificado]. app/docs/BACKLOG.md:2107 app/docs/RELATO.md:1059

Perguntas de lei: 0

## NOTAS

Há **um escritor de encerramento da pergunta e dois caminhos que o chamam**. O Resolver fecha o fio do dia por `fechar_o_fio_do_dia`. A C7 encerra as perguntas selecionadas por `DisputaSupervisao.fechar`, que também grava o estado da disputa quando ela pode fechar. Ambos chegam a `fechar_por_admin` e `DecisaoPergunta.registrar`. app/ponto/services/veredito_celula.py:160 app/ponto/services/veredito_celula.py:200 app/chamados/models.py:2304 app/chamados/models.py:2327 app/chamados/models.py:2340 app/chamados/models.py:3752

Censo por leitura estática da cópia entregue. Hash Git e execução dos fluxos [nao verificado].

## 03/12 09:17 · sessao 69cfb681f295 · RAZAO-DA-SOBRA · verificador · origem=Code

RESUMO — Quatro módulos caem no RED_base em memória. Os casos #1 e #2 falham pelas asserções esperadas. Cada `antes` ocorre uma vez em `ea98b6dc9` e cada troca compila isoladamente. A propriedade HTML × PDF reutiliza o mutante #2 e sua execução com banco fica [nao verificado]. O mutante da folha derrubou a sonda em memória e seu módulo dotted fica [nao verificado]. O censo S3 passou nas duas versões, sem mutante de código para a edição de comentários. O teste vizinho do calendário ainda exige o título antigo e sua execução fica [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:128`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:145`, `app/colaboradores/tests/test_calendario_le_dia_pago.py:276`, `app/escala/tests/test_contract_juiz_escala.py:162`, `app/ponto/tests/test_impar_em_aberto.py:94`, `app/ponto/tests/test_razao_sobra_leitores.py:127`, `app/ponto/tests/test_razao_sobra_leitores.py:177`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:88`, `app/ponto/tests/test_contract_juiz_turno.py:24`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:25`, `app/ponto/tests/test_impar_tela.py:61`, `app/colaboradores/tests/test_espuria_tela_retratar_orfa.py:39`, `app/relatorios/tests/test_cartao_pela_celula.py:63`, `app/relatorios/tests/test_o197_futuro_nao_e_em_aberto.py:331`, `app/relatorios/tests/test_palavra_do_dia.py:228`, `app/relatorios/tests/test_r3_em_aberto_alcanca_turno_aberto.py:247`. O RED_base remove o juiz novo. `app/ponto/juiz_dia_aberto.py:4`. Sítios das trocas e do diff em `app/core/juizes.py:221`, `app/core/juizes.py:1337`, `app/ponto/juiz_dia_aberto.py:14`, `app/ponto/services/espelho.py:677`, `app/ponto/services/espelho.py:797`, `app/ponto/services/espelho.py:830`, `app/colaboradores/services/calendario.py:600`, `app/ponto/services/dia_decidido.py:324`, `app/relatorios/cartao_pela_celula.py:353`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:85`, `app/relatorios/pdf_espelho.py:551`, `app/relatorios/pdf_espelho.py:630`, `app/templates/colaboradores/partials/_calendario_grade.html:132` e `app/templates/ponto/espelho.html:209`.

```json
{
  "fs": [
    "app/colaboradores/services/calendario.py",
    "app/core/juizes.py",
    "app/ponto/juiz_dia_aberto.py",
    "app/ponto/services/dia_decidido.py",
    "app/ponto/services/espelho.py",
    "app/relatorios/cartao_pela_celula.py",
    "app/relatorios/management/commands/pdf_x_espelho_divergentes.py",
    "app/relatorios/pdf_espelho.py",
    "app/templates/colaboradores/partials/_calendario_grade.html",
    "app/templates/ponto/espelho.html"
  ],
  "novos": [
    "app/ponto/juiz_dia_aberto.py"
  ],
  "modulos": [
    "colaboradores.tests.test_calendario_le_dia_pago",
    "colaboradores.tests.test_espuria_tela_retratar_orfa",
    "escala.tests.test_contract_juiz_escala",
    "ponto.tests.test_c7_razao_sobra_sem_banco",
    "ponto.tests.test_contract_juiz_turno",
    "ponto.tests.test_impar_em_aberto",
    "ponto.tests.test_impar_tela",
    "ponto.tests.test_razao_sobra_c11_sem_banco",
    "ponto.tests.test_razao_sobra_leitores",
    "ponto.tests.test_s3_leitor_nao_chama_motor",
    "relatorios.tests.test_cartao_pela_celula",
    "relatorios.tests.test_o197_futuro_nao_e_em_aberto",
    "relatorios.tests.test_palavra_do_dia",
    "relatorios.tests.test_r3_em_aberto_alcanca_turno_aberto"
  ],
  "red_base_deve_cair": [
    "colaboradores.tests.test_calendario_le_dia_pago",
    "escala.tests.test_contract_juiz_escala",
    "ponto.tests.test_impar_em_aberto",
    "ponto.tests.test_razao_sobra_c11_sem_banco"
  ],
  "mutantes": [
    {
      "nome": "MUT_REGISTRO_RAZAO",
      "arquivo": "app/core/juizes.py",
      "antes": "                    _E2: 'escala/alimentacao.py::vinculo_cobre_a_data',\n                    # ORDEM-ACERTO-0303-0850-RAZAO-1, item 4.\n                    'qual a razao desta ocorrencia que sobrou na grade?': 'escala/orfa_classe.py::razao_da_sobra'}",
      "depois": "                    _E2: 'escala/alimentacao.py::vinculo_cobre_a_data'}",
      "deve_cair": "escala.tests.test_contract_juiz_escala"
    },
    {
      "nome": "MUT_REGISTRO_DIA_ABERTO",
      "arquivo": "app/core/juizes.py",
      "antes": "        'este dia tem turno aberto descontada a sobra?': 'ponto/juiz_dia_aberto.py::dia_aberto_descontada_a_sobra',",
      "depois": "        'este dia tem turno aberto descontada a sobra?': 'ponto/juiz_dia_aberto.py::turno_aberto_de',",
      "deve_cair": "ponto.tests.test_contract_juiz_turno"
    },
    {
      "nome": "MUT_PK31_SEM_PROJECAO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "        if any(not marco.get('missing') and marco['hora'] in horas_de_sobras_vinculadas\n               for marco in _real_grade):",
      "depois": "        if False:",
      "deve_cair": "ponto.tests.test_razao_sobra_c11_sem_banco"
    },
    {
      "nome": "MUT_ABERTO_BRUTO_NO_ESPELHO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "        n_abertos = sum(p.entrada in entradas_abertas for p in turnos_dia)",
      "depois": "        n_abertos = sum(p.turno_aberto for p in turnos_dia)",
      "deve_cair": "ponto.tests.test_razao_sobra_c11_sem_banco"
    },
    {
      "nome": "MUT_HTML_PDF_ABERTO_BRUTO_NO_ESPELHO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "        n_abertos = sum(p.entrada in entradas_abertas for p in turnos_dia)",
      "depois": "        n_abertos = sum(p.turno_aberto for p in turnos_dia)",
      "deve_cair": "ponto.tests.test_razao_sobra_leitores"
    },
    {
      "nome": "MUT_JUIZ_ACEITA_ENTRADA_VINCULADA",
      "arquivo": "app/ponto/juiz_dia_aberto.py",
      "antes": "    return [periodo for periodo in periodos\n            if periodo.turno_aberto and periodo.entrada not in entradas_vetadas]",
      "depois": "    return [periodo for periodo in periodos if periodo.turno_aberto]",
      "deve_cair": "ponto.tests.test_razao_sobra_c11_sem_banco"
    },
    {
      "nome": "MUT_CALENDARIO_SEM_JUIZ",
      "arquivo": "app/colaboradores/services/calendario.py",
      "antes": "            abertos = dia_aberto_descontada_a_sobra(\n                _aut.resultado.periodos + _aut.resultado.periodos_ft,\n                (vinculo for sobras in sobras_por_data.values() for vinculo in sobras),\n            )",
      "depois": "            abertos = [periodo for periodo in _aut.resultado.periodos + _aut.resultado.periodos_ft\n                       if periodo.turno_aberto]",
      "deve_cair": "colaboradores.tests.test_calendario_le_dia_pago"
    },
    {
      "nome": "MUT_PUBLICA_ABERTO_BRUTO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "            'realizado_aberto': dia_aberto,",
      "depois": "            'realizado_aberto': _real_dia.aberto,",
      "deve_cair": "ponto.tests.test_impar_em_aberto"
    },
    {
      "nome": "MUT_PDF_IGNORA_PLACAR",
      "arquivo": "app/relatorios/pdf_espelho.py",
      "antes": "            if periodo.entrada not in entradas_abertas:\n                continue\n            yield 'turno aberto'",
      "depois": "            yield 'turno aberto'",
      "deve_cair": "ponto.tests.test_c7_razao_sobra_sem_banco"
    },
    {
      "nome": "MUT_FOLHA_SOBRESCREVE_ABERTOS",
      "arquivo": "app/relatorios/cartao_pela_celula.py",
      "antes": "        if _tot:\n            _tot = {chave: valor for chave, valor in _tot.items() if chave != 'turnos_abertos'}\n        aplicar_nos_totais(resumo, _tot)",
      "depois": "        aplicar_nos_totais(resumo, _tot)",
      "deve_cair": "[nao verificado]"
    }
  ]
}
```

## 03/12 09:15 · sessao d092438498a2 · ABONO-X-SAIDA-ANTECIPADA · verificador · origem=Code

RESUMO — `RED_base` derrubou os dois módulos em memória, com substitutos para Django e ORM (`app/escala/tests/test_abono_parcial_sem_par_fechado.py:173`, `app/escala/tests/test_abono_parcial_sem_par_fechado.py:181`, `app/core/tests/test_medida_turno_do_par.py:567`). O diff tem um arquivo de produção e zero novos. Os cinco trechos são únicos no SHA e cada troca compila e derruba o teste indicado (`app/escala/utils.py:1298`, `app/escala/utils.py:1299`, `app/escala/utils.py:2157`, `app/escala/utils.py:2167`, `app/ponto/services/credito_parcial.py:122`). Suíte oficial [nao verificado].

```json
{
  "fs": ["app/escala/utils.py"],
  "novos": [],
  "modulos": [
    "core.tests.test_medida_turno_do_par",
    "escala.tests.test_abono_parcial_sem_par_fechado"
  ],
  "red_base_deve_cair": [
    "core.tests.test_medida_turno_do_par",
    "escala.tests.test_abono_parcial_sem_par_fechado"
  ],
  "mutantes": [
    {
      "nome": "MUT_C4_ZERA_ABONO_TURNO_ABERTO",
      "arquivo": "app/escala/utils.py",
      "antes": "            _dia['minutos_abonados'] = round(min(saldo, coberto), 2)",
      "depois": "            _dia['minutos_abonados'] = 0 if trabalhado and _real.aberto else round(min(saldo, coberto), 2)",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_C5_REMOVE_DESLOCAMENTO_MADRUGADA",
      "arquivo": "app/ponto/services/credito_parcial.py",
      "antes": "            deslocamento = (data - dia).days * 1440",
      "depois": "            deslocamento = 0",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_C6_ESTENDE_ULTIMA_PONTA_ATE_MEIA_NOITE",
      "arquivo": "app/escala/utils.py",
      "antes": "                trechos = ([(ini, min(fim, entrada)) for ini, fim in trechos]\n                           + [(max(ini, saida), fim) for ini, fim in trechos])",
      "depois": "                trechos = ([(ini, min(fim, entrada)) for ini, fim in trechos]\n                           + [(max(ini, saida), (fim + datetime.timedelta(days=1)).replace(hour=0, minute=0, second=0, microsecond=0)\n                               if fim == trechos[-1][1] else fim) for ini, fim in trechos])",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_OVERLAY_RESTAURA_ZERO_INCONDICIONAL",
      "arquivo": "app/escala/utils.py",
      "antes": "                if turnos is None or d not in pontas_abonadas or dia.get('tipo_dia') != 'trabalho':",
      "depois": "                if True:",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_CATRACA_DESLOCA_LINHAS_DA_GRADE",
      "arquivo": "app/escala/utils.py",
      "antes": "                # Na grade por turno, o abono da ponta paga sai depois do realizado.\n",
      "depois": "",
      "deve_cair": "core.tests.test_medida_turno_do_par"
    }
  ]
}
```

_9839 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
