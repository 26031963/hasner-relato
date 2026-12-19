# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 06:32** · publicado em **19/12/2026 06:32** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 06:32 · sessao 7aa7a8f8f693 · - · - · origem=Ronald (tmux)

**Q3 — Prevalece o julgamento válido da lavra atual.**

- L-061 manda o consumidor ler a lâmpada. L-099 exige coerência entre os consumidores do mesmo dado. `app/docs/LEIS.md:97,124`.
- O comentário de 23/10 estabelece que o C2 só cobra o que a emissão cobra, exigindo protesto cobrável. `app/chamados/reconciliador.py:1068-1082`.
- O corte de 31/10 expressamente manda consultar a ata deste julgamento. A exposição da ata e do veredito em curso foi criada precisamente porque consultar o julgamento anterior gerava decisões erradas. `app/docs/CORTES.md:547`, `app/ponto/services/cartorio.py:69-87`.
- O comentário de falha na nomeação do marco protege a cobrança quando a tentativa falha. A sonda demonstrou julgamento novo que concluiu `nunca_bateu`, hipótese distinta. `app/chamados/reconciliador.py:892-907`, anexo x_11.

**Q4 — Existe uma regressão temporal potencial na parcial.**

A lei JUIZ-PERIODO-DA-PARCIAL determina que ausência parcial declarada com fato novo emite. Sem fato novo, vai à lista. Ausência parcial sem período permanece na lista. `app/docs/CORTES.md:506,510`, `app/ponto/services/cartorio.py:424-455`.

A cadeia causal é demonstrável:

1. `julgar_colab` captura o julgamento anterior e o relógio antes do corpo. `app/ponto/services/cartorio.py:1105-1113`.
2. A emissão interna consulta essa referência temporal. `app/ponto/services/cartorio.py:2076-2077,2093-2112,2147-2156`.
3. O escritor grava a ata atual e `julgada_em=agora`. `app/ponto/services/cartorio.py:2183-2215`, `app/ponto/portas/celula.py:1817-1838`.
4. Ao retornar, o cartório restaura o contexto anterior. Fora de julgamento, os leitores devolvem o carimbo persistido e `agora=None`. `app/ponto/services/cartorio.py:90-108,1263-1266,2481-2485`.
5. O C2 pergunta novamente pela parcial, usando esse carimbo recém-gravado como limite inferior estrito da busca de fatos novos. `app/chamados/reconciliador.py:1093-1101,1184-1198`, `app/ponto/services/cartorio.py:383-421,450-455`.

Logo, a releitura pode produzir `PARCIAL_SO_LISTA` após a própria lavra mesmo quando existia fato novo no início dela. Se a lavra já tornou B vivo, a costura dispensa esse veto. A incidência efetiva de cobrança devida perdida quando B permanece encerrado está [nao verificado]. `app/chamados/reconciliador.py:1192-1198`.

O selo COBPARC v7 atual monta a ata pronta e o contexto temporal manualmente. Ele assegura o instante anterior dentro do ato, mas a chamada que relavra e retorna ao C2 precisa de RED próprio. `app/ponto/tests/test_cobparc7_instante_do_ato.py:62-92`.

**Decisão C.** Preservar a revalidação da fotografia atual, corrigir a fixture incoerente e fazer a parcial pós-lavra receber a ata atual com os instantes próprios daquela lavra, conservando `parcial_so_lista` como predicado único. RED com parcial declarada e fato novo ou primeiro julgamento, sem cobrança viva após a lavra, exigindo emissão e destino. Controles sem fato novo e sem período exigem recusa. Mutante restaura a leitura do carimbo recém-gravado como julgamento anterior. Execução e custo [nao verificado]. `app/chamados/reconciliador.py:884-900,1083-1101,1184-1198`, `app/ponto/services/cartorio.py:424-455,1105-1113`.

## 19/12 06:25 · sessao 5564cc39d188 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes, tetos 224/32 e suite | onde: app/chamados/reconciliador.py:1166-1198

## 1. Cura entregue

- **D1 — Autorização atualizada.** Todo nascimento ou renascimento passa pelos vetos sob a trava do Colaborador, inclusive quando B permanece encerrado nas duas leituras. A tentativa de lavra exige nova classificação e autorização. `app/chamados/reconciliador.py:1166-1198`.
- **D2 — Dono atualizado.** As autorizações empregam uma leitura atualizada de Colaborador e Empresa. `app/chamados/reconciliador.py:1042-1051,1123-1138`.
- **D3 — Isolamento.** A releitura posterior à tentativa de lavra recebe savepoint no ramo da costura previamente travada. Os demais ramos já possuem atomic envolvente. `app/chamados/reconciliador.py:1166-1198`.
- **D6 — Cobrança viva e sentido inverso.** A classificação pelos estados vigentes, a consulta C8 e a chave forte continuam presentes. `app/chamados/reconciliador.py:1146-1176`.

O nascimento e o renascimento continuam pela porta `ChamadoColaborador.abrir`. Juízes novos: **0**. `app/chamados/reconciliador.py:1199`, `app/chamados/models.py:998-1024`.

### Atualidade do memo por leitura

| Leitura | Situação do memo | Tratamento |
|---|---|---|
| Primeira, sem C | Instância recebida pode estar velha | Recusa preliminar |
| Primeira, com C | A aquisição pode possuir memo anterior | Uma consulta conjunta de dono e estado de B |
| Depois de adquirir C | A aquisição nova possui estampa própria | Nova leitura do dono para autorizar a emissão |
| Depois da tentativa de lavra | A mesma estampa pode conservar o dono anterior à alteração | Nova leitura de Colaborador e Empresa |

`app/chamados/services/trava_do_colaborador.py:65-84,103-145`, `app/chamados/reconciliador.py:1042-1051,1123-1139,1170-1198`.

Preservei também a leitura única da parcial dentro do ato do cartório. Quando o relógio desse ato está definido e C ainda precisa ser adquirida, a consulta da parcial ocorre na autorização sob C. Essa escolha preserva a asserção existente de COBPARC v7. `app/chamados/reconciliador.py:1093-1102`, `app/ponto/tests/test_cobparc7_instante_do_ato.py:63-91`. Execução [nao verificado].

### D5 — Limite

Os escritores de Empresa e de régua podem alterar seus insumos independentemente da trava do Colaborador. A janela entre a última autorização e `abrir` permanece possível nesses casos. `app/colaboradores/services/estrutura.py:18-22`, `app/colaboradores/services/vinculo.py:1104-1122`.

Incidência efetiva em produção [nao verificado].

## 2. Conta de consultas

Conta estática local do C2:

- **V** — consultas dos sete vetos de emissão, conforme os predicados alcançados.
- **G** — consultas dos vetos comuns à costura.
- **Q** — C8 e eventual consulta das demais cobranças, de uma a duas consultas.
- **A** — preparação do contexto, porta `abrir` e costura.

`app/chamados/reconciliador.py:1042-1116,1146-1243`.

| Caminho sem tentativa de lavra | Conta local | Delta sobre c10 |
|---|---:|---:|
| Recusa barata por protesto | Mesmo prefixo de consulta | 0 |
| B vivo, C previamente adquirida | 1 + G + A | 0 |
| B continua vivo, C adquirida pelo C2 | 1 + G + 4 + A | 0 |
| Emissão, C previamente adquirida | 1 + V + 2 + Q + A | 0 |
| B permanece encerrado, C adquirida pelo C2 | 1 + V + 4 + 1 + V + Q + A | +1 + V |
| B vivo passa a encerrado durante a espera | 1 + G + 4 + 1 + V + Q + A | Até +1 |
| B encerrado passa a vivo durante a espera | 1 + V + 4 + A | 0 |

Os quatro custos da aquisição são a consulta da trava, a releitura de B e o par transacional. O `+1` da autorização renovada corresponde à leitura do dono com Empresa. A eventual consulta anterior da Empresa por atributo não está incluída em V. `app/chamados/models.py:3301-3306`, `app/chamados/reconciliador.py:1042-1051,1166-1176`.

### Depois da tentativa de lavra

| Caminho | Custo local da etapa posterior |
|---|---:|
| Costura previamente travada, B continua vivo | 1 releitura + 2 comandos de savepoint |
| Costura previamente travada, B passa a encerrado | 1 releitura + 2 comandos de savepoint + 1 dono + V + Q |
| Emissão ou aquisição de C pelo C2 | 1 releitura e, se B estiver encerrado, 1 dono + V + Q |
| Erro SQL no ramo previamente travado | SAVEPOINT, ROLLBACK TO SAVEPOINT e RELEASE |

`app/chamados/reconciliador.py:1187-1198`.

**Teto 224.** A costura estável previamente travada conserva uma consulta inicial e zero savepoints adicionais. Permanece a economia de uma consulta de protestos em relação à referência histórica. `app/chamados/reconciliador.py:1078-1083,1123-1138,1166-1198`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291,512-534`.

**Teto 32.** A recusa barata permanece anterior à aquisição de C, à cerca, à revalidação e ao savepoint novo. Delta estático zero nesse recorte. `app/chamados/reconciliador.py:1078-1083,1139-1144`, `app/ponto/tests/test_selo_chokepoint_escrita.py:296,404-414`.

Totais efetivos dos dois tetos e contador de `on_commit` [nao verificado].

## 3. RED-CERTO

| Teste acrescentado | Resultado exigido | Mutante | [nao verificado]
|---|---|---|
| Encerrado nas duas leituras, corte alterado de 21 para 28 | Recusa e zero renascimentos | M1 |
| Encerrado nas duas leituras, ausência integral aguardando decisão | Recusa e zero renascimentos | M1 |
| Encerrado nas duas leituras com autorização vigente | Renascimento e costura | Controle |
| Veto alterado durante lavra | Recusa antes de `abrir` | M2 |
| Veto alterado durante tentativa de lavra que falha | Recusa antes de `abrir` | M2 |
| SQL real `SELECT 1/0` na releitura posterior à lavra | Transação utilizável, aprovação e batida persistidas | M3 |

`app/chamados/tests/test_emissao_reemite_c2.py:586,608,629,637,681,684,687`.

Os dois primeiros REDs utilizam o intercalador existente com espera PostgreSQL comprovada por `pg_blocking_pids`. O teste de SQL percorre a aprovação real, injeta a falha na primeira consulta posterior ao contexto e exige `INTRANS` quando a exceção chega ao tratador do reate. `app/chamados/tests/test_emissao_reemite_c2.py:327-384,687-768`.

Execução dos REDs, motivo observado de falha e morte dos mutantes [nao verificado].

## 4. Mutantes sobre a entrega

### M1 — Suprime a revalidação de B encerrado nas duas leituras

Devem morrer os testes de piso e de ausência integral, pela autorização vencida. `app/chamados/tests/test_emissao_reemite_c2.py:586,608`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1136,6 +1136,7 @@
     else:
         _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
         _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
+        _encerrado_na_primeira = _ex is not None and _ex.status_local in ENCERRADOS
     if _vetada(_costura_no_vivo, antes_da_trava=not _ja_travado):
         return False
     if not _decidir(_NASC, 'EMITIR').permitido:
@@ -1170,7 +1171,9 @@
             _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
             _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
         if not _costura_no_vivo:
-            if not _ja_travado and _vetada(False, reler_dono=True):
+            if (not _ja_travado
+                    and not (_encerrado_na_primeira and _ex is not None and _ex.status_local in ENCERRADOS)
+                    and _vetada(False, reler_dono=True)):
                 return False
             if _outra_cobranca_responde():
                 return False
```

### M2 — Suprime a revalidação posterior à tentativa de lavra

Devem morrer os dois REDs da lavra, inclusive o que provoca `RuntimeError` depois de alterar o veto. `app/chamados/tests/test_emissao_reemite_c2.py:637-685`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1192,8 +1192,6 @@
                 _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
                 _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
                 if not _costura_no_vivo:
-                    if _vetada(False, reler_dono=True):
-                        return False
                     if _outra_cobranca_responde():
                         return False
         ch_novo, _cr = ChamadoColaborador.abrir(
```

### M3 — Retira o savepoint posterior à lavra

Deve morrer o RED de SQL real, pela conexão em `INERROR` quando a exceção chega ao reate. `app/chamados/tests/test_emissao_reemite_c2.py:736-768`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1188,7 +1188,7 @@
             # No ramo pretravado da costura, o reate pode capturar um erro SQL
             # aqui. Desfaz o savepoint antes de devolver o erro a transacao da
             # batida; nos demais ramos o atomic externo ja protege este SQL.
-            with transaction.atomic() if _costura_pretravada else nullcontext():
+            with nullcontext():
                 _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
                 _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
                 if not _costura_no_vivo:
```

Os três textos mutantes compilam em memória. Execução [nao verificado].

## 5. Conferências realizadas

- HEAD conferido em `8fc63937bc8eb3b1896e6d2d931362fb4ad66644`.
- Diff restrito aos três arquivos autorizados. `git diff --check` sem ocorrências.
- Compilação em memória dos três arquivos concluída.
- Selo de memória com **2 testes aprovados**, após adequação do dublê da leitura do dono. `app/chamados/tests/test_e4b_c4v11_memoria.py:69-123`.
- Asserções existentes preservadas no diff. `app/chamados/tests/test_emissao_reemite_c2.py:49-585`.

Django, PostgreSQL, RED-CERTO, R1–R4, mutantes executados, tetos medidos e suíte integral [nao verificado]. A certificação permanece com Code e opus. [nao verificado]

**LEI-AKITA** — origem=`app/chamados/reconciliador.py:955`, testemunha=vetos lidos sob C em `:1139,1173,1195`, RED=`app/chamados/tests/test_emissao_reemite_c2.py:586,608`, quem-mais-le=batida, emissão e encerramento de filho (`app/ponto/signals.py:245`, `app/chamados/services/disputa_emissao.py:704-720`, `app/chamados/signals.py:397-403`), juízes novos=0, padrão=escritor único.

## 19/12 06:10 · sessao 768de75e3235 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 2 | proximo: executar a medida na sessão sombra/leitor | onde: app/ponto/juiz_batida.py:255-322,337-356

```python
import sys

sys.dont_write_bytecode = True

import logging
import traceback

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime
from decimal import Decimal
from types import SimpleNamespace
from unittest.mock import patch

logging.disable(logging.CRITICAL)

ALVOS = ((2026, 10), (2026, 11), (2026, 12))
AGORA = datetime.fromisoformat("2026-12-19T02:00:00-03:00")

ZERO = Decimal(0)
EPS = Decimal("0.0000001")

GRUPOS_M2 = (
    "M2A/fixo",
    "M2A/duracao",
    "M2B",
    "M2C/False",
    "M2C/True",
)


class Silencio:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def numero(v):
    if isinstance(v, bool):
        raise TypeError()
    n = Decimal(str(v))
    if not n.is_finite():
        raise ValueError()
    return n


def minutos(v):
    return format(round(v, 6), "f")


def iguais(a, b):
    return all(abs(x - y) <= EPS for x, y in zip(a, b))


def colabs(chaves):
    return len({k[1] for k in chaves})


def erros_limpos(erro):
    vistos = set()
    while erro is not None and id(erro) not in vistos:
        vistos.add(id(erro))
        quadros = traceback.extract_tb(erro.__traceback__)
        local = (
            f"{quadros[-1].filename}:{quadros[-1].lineno}"
            if quadros else "[nao verificado]"
        )
        yield type(erro).__name__, local
        erro = erro.__cause__


class Relatorio:
    def __init__(self):
        self.c = Counter()
        self.erros = Counter()
        self.oficiais = set()
        self.apurados = set()
        self.dias = {}
        self.trilha = None

    def erro(self, exc):
        self.erros.update(erros_limpos(exc))

    def casos_m2(self, nomes):
        return {
            k: [g for nome, g in d.m2.items() if nome in nomes]
            for k, d in self.dias.items()
            if any(nome in nomes for nome in d.m2)
        }

    def tipos_m2(self, nomes):
        casos = self.casos_m2(nomes)
        return {
            tid
            for grupos in casos.values()
            for grupo in grupos
            for tid in grupo.tipos
        }

    def imprimir_m1(self):
        universo = {
            k: d for k, d in self.dias.items() if d.m1
        }

        print(
            "M1_UNIVERSO",
            "dias", len(universo),
            "colabs", colabs(universo),
            "envelopes", sum(len(d.m1) for d in universo.values()),
        )

        for nome, predicado in (
            (
                "M1_INCOMPATIVEL",
                lambda d: any(x.impossivel for x in d.m1),
            ),
            (
                "M1_AB_DIFERE",
                lambda d: any(x.difere is True for x in d.m1),
            ),
        ):
            casos = {
                k: d for k, d in universo.items() if predicado(d)
            }

            deltas = [
                x.delta
                for d in casos.values()
                for x in d.m1
                if x.delta is not None
            ]

            totais = [
                sum((v[i] for v in deltas), ZERO)
                for i in range(3)
            ]

            print(
                nome,
                "dias", len(casos),
                "colabs", colabs(casos),
                "B-A_base", minutos(totais[0]),
                "B-A_cauda", minutos(totais[1]),
                "B-A_noturno_relogio", minutos(totais[2]),
                "dias_HE_paga_positiva",
                sum(d.he is True for d in casos.values()),
                "dias_HE_indeterminada",
                sum(d.he is None for d in casos.values()),
                "dias_delta_parcial",
                sum(
                    any(x.delta is None for x in d.m1)
                    for d in casos.values()
                ),
            )

        # Uma identidade de dia, ainda que existam vários envelopes.
        # Exige concordância com a leitura em TODOS os envelopes do dia.
        classificadas = defaultdict(lambda: defaultdict(list))

        for (emp, cid, dia), d in universo.items():
            if any(x.delta is None for x in d.m1):
                classe = "indeterminada"
            else:
                a = all(x.a for x in d.m1)
                b = all(x.b for x in d.m1)

                classe = {
                    (True, False): "A",
                    (False, True): "B",
                    (True, True): "ambas",
                    (False, False): "nenhuma",
                }[(a, b)]

            impossivel = int(any(x.impossivel for x in d.m1))

            if any(x.difere is True for x in d.m1):
                difere = 1
            elif any(x.difere is None for x in d.m1):
                difere = -1
            else:
                difere = 0

            chave = (classe, impossivel, difere, d.dono)

            classificadas[chave][emp, cid].append(
                int(dia.strftime("%Y%m%d"))
            )

        for (classe, imp, dif, dono), grupos in sorted(
            classificadas.items()
        ):
            ids = [
                (emp, cid, sorted(dias))
                for (emp, cid), dias in sorted(grupos.items())
            ]

            print(
                "M1_F11", classe,
                "incompativel", imp,
                "AB_difere", dif,
                "dono", dono,
                "dias", sum(len(x[2]) for x in ids),
                "ids", ids,
            )

    def imprimir_m2(self):
        for nome in GRUPOS_M2:
            casos = {
                k: d.m2[nome]
                for k, d in self.dias.items()
                if nome in d.m2
            }

            m = sum((g.m for g in casos.values()), ZERO)
            n = sum((g.n for g in casos.values()), ZERO)

            linha = [
                nome,
                "dias", len(casos),
                "colabs", colabs(casos),
            ]

            if nome.startswith("M2A/"):
                linha += [
                    "delta_trabalhado_literal", minutos(m),
                    "delta_indenizacao_literal", minutos(n),
                ]

            elif nome == "M2B":
                linha += [
                    "deficit_f11", minutos(m),
                ]

            else:
                positivos = {
                    k for k, g in casos.items() if g.m > ZERO
                }

                linha += [
                    "intra_historica", minutos(m),
                    "dias_intra_positiva", len(positivos),
                    "colabs_intra_positiva", colabs(positivos),
                    "dias_com_multiplas_pausas",
                    sum(g.multipla for g in casos.values()),
                ]

            print(*linha)

        for nome, grupos, flag in (
            ("M2_TIPO_A", ("M2A/fixo", "M2A/duracao"), True),
            ("M2_TIPO_B", ("M2B",), False),
        ):
            tipos = self.tipos_m2(grupos)
            casos = self.casos_m2(grupos)

            linha = [
                nome,
                "tipos", len(tipos),
                "ids", sorted(tipos),
                "dias_sem_tipo",
                sum(
                    any(g.sem_tipo for g in gs)
                    for gs in casos.values()
                ),
            ]

            if self.trilha is None:
                linha += [
                    "trilha_indeterminada", len(tipos),
                ]
            else:
                com = {
                    tid for tid in tipos
                    if self.trilha.get(tid) is flag
                }

                sem = tipos - com

                linha += [
                    "com_trilha_explicita", len(com),
                    "ids", sorted(com),
                    "sem trilha", len(sem),
                    "ids", sorted(sem),
                ]

            print(*linha)

    def falha(self):
        return bool(
            self.erros
            or self.oficiais - self.apurados
            or any(
                self.c[k]
                for k in (
                    "periodos_sem_dia",
                    "dias_sem_dono",
                    "dias_sem_tipo",
                    "envelopes_regua_nao_aditiva",
                    "envelopes_sem_delta",
                )
            )
        )

    def imprimir(self, ano, mes):
        print("COMPETENCIA", f"{mes:02d}/{ano}")

        print(
            "ESCOPO",
            *(
                item
                for k in (
                    "empresas",
                    "exportadas",
                    "guardadas",
                    "exportadas_e_guardadas",
                    "excluidas",
                    "empresas_medidas",
                    "empresas_com_falha",
                )
                for item in (k, self.c[k])
            ),
        )

        print(
            "APURACAO",
            "oficiais", len(self.oficiais),
            "colabs_apurados", len(self.apurados),
            "oficiais_sem_apuracao",
            len(self.oficiais - self.apurados),
            "periodos_sem_dia", self.c["periodos_sem_dia"],
            "dias_sem_dono", self.c["dias_sem_dono"],
            "dias_sem_tipo", self.c["dias_sem_tipo"],
            "dias_conservados", self.c["dias_conservados"],
            "dias_pendencia_credito",
            self.c["dias_pendencia_credito"],
            "envelopes_regua_nao_aditiva",
            self.c["envelopes_regua_nao_aditiva"],
            "envelopes_sem_delta",
            self.c["envelopes_sem_delta"],
        )

        self.imprimir_m1()
        self.imprimir_m2()

        parcial = (
            self.falha()
            or self.c["excluidas"]
            or self.c["dias_conservados"]
        )

        print(
            "COBERTURA",
            "PARCIAL" if parcial else "COMPLETA_NO_ESCOPO",
        )

        for (tipo, local), quantidade in sorted(self.erros.items()):
            print("ERRO", tipo, local, quantidade)


def medir_envelope(p, d, mv):
    # Decisão composta: juiz_batida.py:1097-1099.
    # Decisão simples: motor_calculo_v2.py:242-255,2023-2028.
    if d.get("composicao_aberta"):
        bordas = (
            d["efetivo_entrada"],
            d["efetivo_saida"],
            d["saida_base_he"],
        )
    else:
        bordas = (
            p.efetivo_entrada,
            p.efetivo_saida,
            p.saida_da_base_da_he or p.efetivo_saida,
        )

    if any(v is None for v in bordas):
        raise ValueError()

    # juiz_batida.py:244-252.
    # motor_calculo_v2.py:73-82.
    e, s, z = map(mv.localizar, bordas)

    if not e <= z <= s:
        raise ValueError()

    B = numero((z - e).total_seconds()) / 60
    C = numero((s - z).total_seconds()) / 60

    # Régua publicada pelo juiz. [nao verificado]
    # juiz_batida.py:1085,1113-1114,1134.
    pr, _hora_reduzida_afastada = d["regua_noturna"]

    # Autoridades existentes, em minutos de relógio.
    # motor_calculo_v2.py:82-121,162-196.
    NB = numero(mv.minutos_noturnos_dos_intervalos(
        e, s, ((e, z),), prorrogacao=pr
    ))

    NC = numero(mv.minutos_noturnos_dos_intervalos(
        e, s, ((z, s),), prorrogacao=pr
    ))

    N = numero(mv.minutos_noturnos(e, s, prorrogacao=pr))

    DB = B - NB
    DC = C - NC

    # Escalares publicados: juiz_batida.py:262-272,335-357. [nao verificado]
    D = numero(d["desconto"])
    X = numero(d["desconto_base"])
    Y = numero(d["desconto_noturno"])

    # Predicado de x_1, seção 4, bloqueio 2.
    inferior = max(ZERO, X - DB) + max(ZERO, D - X - DC)
    superior = min(X, NB) + min(D - X, NC)

    impossivel = Y < inferior - EPS or Y > superior + EPS

    # Ressalva de aditividade do medidor existente.
    # motor_calculo_v2.py:150-161.
    nao_aditiva = abs(N - NB - NC) > EPS

    resposta = SimpleNamespace(
        impossivel=impossivel,
        nao_aditiva=nao_aditiva,
        difere=None,
        delta=None,
        a=None,
        b=None,
    )

    capacidade = (DB, NB, DC, NC)

    if (
        min(capacidade) < -EPS
        or D < -EPS
        or D > B + C + EPS
    ):
        return resposta

    capacidade = tuple(max(ZERO, v) for v in capacidade)

    def distribuir(ordem):
        abatido = [ZERO] * 4
        restante = D

        for i in ordem:
            abatido[i] = min(restante, capacidade[i])
            restante -= abatido[i]

        if restante > EPS:
            raise ValueError()

        db, nb, dc, nc = abatido

        return (
            B - db - nb,
            C - dc - nc,
            NB + NC - nb - nc,
        )

    # A: base antes da cauda, diurno dentro de cada região.
    A = distribuir((0, 1, 2, 3))

    # B: diurno antes do noturno, base dentro de cada região.
    alternativa_B = distribuir((0, 2, 1, 3))

    # Vetor líquido f11.
    # juiz_batida.py:335-357,1068-1095.
    # motor_calculo_v2.py:1111-1116,1142-1145.
    f11 = (
        B - X,
        C - (D - X),
        N - Y,
    )

    resposta.delta = tuple(
        b - a for a, b in zip(A, alternativa_B)
    )

    resposta.difere = not iguais(A, alternativa_B)
    resposta.a = iguais(f11, A)
    resposta.b = iguais(f11, alternativa_B)

    return resposta


def coletar():
    from django.db import connection, transaction
    from django.utils import timezone
    from django_tenants.utils import schema_context

    # app/colaboradores/models.py:40.
    from colaboradores.models import Empresa

    # app/core/models.py:285-315.
    from core.models import LogAuditoria

    from ponto import juiz_batida as jb
    from ponto import motor_calculo_v2 as mv
    from ponto.calculador import regras

    # app/ponto/calculador/alimentacao.py:355-368.
    from ponto.calculador.alimentacao import insumos_do_calculador

    # app/ponto/calculador/nucleo.py:367-398.
    from ponto.calculador.nucleo import periodos_do_resultado

    # app/ponto/management/commands/e6_oraculo.py:113-195.
    from ponto.management.commands.e6_oraculo import InsumosDoDono

    # app/ponto/janelas.py:66.
    from ponto.janelas import janela_fechamento

    from ponto.services import dia_pago, fechamento

    def tentar(rel, funcao):
        try:
            with transaction.atomic():
                return True, funcao()
        except Exception as exc:
            rel.erro(exc)
            return False, None

    def calcular_empresa(emp, ano, mes, universo):
        observadas = {}
        particoes = {}

        apurar_real = fechamento.apurar_por_fatia
        particionar_real = regras.particionar_ft
        juiz_real = jb.periodos_do_dia

        # fechamento.py:1222-1239.
        # calculador/regras.py:404-460.
        def particionar(colab, resultado, contexto, cache, **kw):
            particao = particionar_real(
                colab, resultado, contexto, cache, **kw
            )

            a = observadas.get(colab.pk)

            if a is not None and resultado is a.ap.resultado:
                particoes[colab.pk] = particao

            return particao

        # fechamento.py:167-169,413-443.
        def observar(colab, ini, fim, batidas, escalas,
                     celulas, montar_motor, **kw):
            tipos = {}

            # Captura a autoridade efetiva da pausa.
            # motor_calculo_v2.py:2122-2144,2841-2849,2977-2986.
            # juiz_batida.py:376-403,889-899,974-979,1102-1134.
            # escala/models.py:1010.
            def observar_juiz(*args, **kwargs):
                resposta = juiz_real(*args, **kwargs)
                contexto = kwargs.get("contexto_intervalo")

                if contexto is not None:
                    decisao = resposta["decisao_intervalo"]
                    vinculo = contexto.get("vinculo")

                    tid = (
                        vinculo.tipo_escala_id
                        if vinculo is not None else None
                    )

                    # Referência forte: impede reutilização do id.
                    tipos[id(decisao)] = (decisao, tid)

                return resposta

            with patch.object(jb, "periodos_do_dia", new=observar_juiz):
                ap = apurar_real(
                    colab, ini, fim, batidas, escalas,
                    celulas, montar_motor, **kw
                )

            if colab.pk in observadas:
                raise RuntimeError()

            observadas[colab.pk] = SimpleNamespace(
                colab=colab,
                ap=ap,
                celulas=celulas,
                tipos=tipos,
            )

            return ap

        # Apuração real. fechamento.py:648-678,1383-1390,1574-1577.
        with (
            patch.object(fechamento, "apurar_por_fatia", new=observar),
            patch.object(regras, "particionar_ft", new=particionar),
        ):
            calculado = fechamento.recalcular_fechamento_mes(
                mes,
                ano,
                empresa_id=emp.pk,
                colaborador_ids=sorted(universo),
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                propagar_falha=True,
                agora=AGORA,
            )

        if (
            set(calculado) - universo
            or set(observadas) - universo
            or set(particoes) - universo
        ):
            raise ValueError()

        return calculado, observadas, particoes

    def medir_colab(rel, emp, ini, fim, a, particao):
        c = a.colab
        r = a.ap.resultado
        cont = Counter()
        linhas = {}

        # Dia do juiz e objetos publicados. [nao verificado]
        # alimentacao.py:95-108,355-368.
        # motor_calculo_v2.py:295-296,314.
        insumos = insumos_do_calculador(
            c, r, ini, fim, celulas=a.celulas
        )

        por_dia = insumos["periodos_com_decisao_intervalo"]

        todos = periodos_do_resultado(r)

        sem_mapa = {
            id(p) for p in todos
            if id(p) not in r.dia_da_jornada
        }

        cont["periodos_sem_dia"] = max(
            len(sem_mapa),
            insumos["contadores"].get("sem_dia_da_jornada", 0),
        )

        # HE paga do dia, incluindo FT promovida a folga-feriado.
        # motor_calculo_v2.py:217-218,295-296,314.
        # fechamento.py:1217-1239.
        # dia_pago.py:139-158,195-210,253-267.
        # calculador/regras.py:385-390,404-460.
        he_por_dia = defaultdict(lambda: ZERO)
        he_sem_mapa = False

        def creditar_he(p, valor):
            nonlocal he_sem_mapa

            dia = r.dia_da_jornada.get(id(p))

            if dia is None:
                if valor > ZERO:
                    he_sem_mapa = True
            else:
                he_por_dia[dia] += valor

        for p in r.periodos:
            creditar_he(
                p,
                numero(p.minutos_extra_50)
                + numero(p.minutos_extra_100),
            )

        for f, he, _noturna in dia_pago.dobra_da_folga_feriado(
            particao[1], r.dia_da_jornada
        ):
            creditar_he(f.periodo, numero(he))

        # Não duplicar decisões de parcelas reescritas.
        # juiz_batida.py:1083-1099.
        # motor_calculo_v2.py:2986-2998.
        filhas = {
            id(parte["decisao"])
            for ps in por_dia.values()
            for p in ps
            if p.decisao_intervalo
            and p.decisao_intervalo.get("composicao_aberta")
            for parte in p.decisao_intervalo["parcelas"]
        }

        # Dono pela autoridade existente.
        # motor_calculo_v2.py:310.
        # e6_oraculo.py:113-195.
        ok, juiz_dono = tentar(
            rel,
            lambda: InsumosDoDono(
                c, ini, fim, AGORA.date(), agora=AGORA,
                cxr=[x["dia"] for x in r.dias_cadastro_x_realidade],
            ),
        )

        if not ok:
            juiz_dono = None

        for dia, ps in sorted(por_dia.items()):
     

[truncado em 20000 de 36322 caracteres]

## 19/12 06:09 · sessao ceb2466bfd10 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: conferir suite inteira e registrar as filas | onde: app/colaboradores/views.py:3107

**A guarda que bloqueou a a2 está curada na rota da gaveta.** A entrega aplica as duas autoridades exigidas e conserva a decisão de abertura do calendário pelo vínculo do dia. `app/colaboradores/views.py:3107-3113`, `app/colaboradores/services/drawer.py:121-136`.

Os três blobs da cópia correspondem aos indicados em x_4. A identidade Git da MAIN e do commit completo permanece [nao verificado], pois a cópia não contém metadados Git. [nao verificado]

## 1. Autoridade — conforme

- A janela começa na competência anterior, respeitando o piso visual, e termina no último dia da competência corrente. O `range(... + 1)` inclui ambas as pontas. `app/colaboradores/services/drawer.py:106-124`.
- Existe uma única chamada a `vinculos_dos_dias`, para todos os dias da janela. A gaveta decide se apresenta o calendário pelos tipos devolvidos pela autoridade. `app/colaboradores/services/drawer.py:121-128`.
- O encerramento em D inclui D. O início em D inclui D. Sem geradora, prevalece o vínculo ativo mais recente que cobre a data. Com geradora, vale a resposta da autoridade sobre aquele vínculo. `app/escala/alimentacao.py:213-225,281-298`.
- A autoridade também admite a geradora de vínculo inativo sem fim declarado, dentro dos limites de datas que possui. Existe teste anterior que exige precisamente esse comportamento. `app/escala/tests/test_o142_morto_sem_fim_nao_e_dono.py:151-158`.
- A janela invertida conserva o resultado da MAIN, conforme D4. O calendário interpreta esse intervalo como mês civil. No funcionamento ordinário, o piso é limitado a hoje e a competência corrente contém hoje. `app/colaboradores/services/drawer.py:115-118`, `app/colaboradores/services/calendario.py:331-342`, `app/ponto/services/espelho.py:44-51`.

**Ressalva já conhecida:** na troca normal, o vínculo anterior termina em D−1 e o novo começa em D. O piso visual pode excluir D−1. Uma troca para escala personalizada sem blocos pode continuar sem calendário. A MAIN já apresentava esse comportamento e D4 determina a conservação do piso. O teste E exercita a sobreposição em D. `app/colaboradores/services/vinculo.py:241-247`, `app/ponto/services/espelho.py:44-51`, `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192`.

## 2. Leitores

| Leitor | Conferência |
|---|---|
| View da gaveta | Consome diretamente `contexto_drawer`. `app/colaboradores/views.py:3111-3113` |
| Template da gaveta | Aceita calendário ausente e apresenta o rótulo independentemente da grade. `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7,32-40` |
| Calendário do perfil | Chama diretamente `contexto_calendario`. `app/colaboradores/views.py:2081-2116` |
| Grade compartilhada | Utilizada pelas duas cascas, nos layouts fita e mês. `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`, `app/templates/colaboradores/calendario_partial.html:72` |
| Ficha | Consulta o vínculo vigente por autoridade própria de leitura. `app/colaboradores/services/ficha.py:121-129` |
| Retorno ao contexto | Aceita filtros vazios quando `cal=None`. `app/core/templatetags/nav_extras.py:60-72` |

Com vínculo encerrado, o rótulo pode aparecer vazio enquanto o calendário apresenta os dias históricos. A combinação cumpre D1 e D2. Os estados dos dias e as rubricas continuam provenientes das autoridades utilizadas pelo calendário compartilhado. `app/colaboradores/services/drawer.py:28-38,121-136`, `app/colaboradores/services/calendario.py:719-720,769-780`.

### FILA 1 — Retratação sem motivos disponíveis

**Contraexemplo:** um administrador abre o calendário histórico de um colaborador cujo vínculo terminou e tenta retratar uma batida. A grade apresenta o formulário, mas a gaveta omite `motivos_retratacao`. A porta exige motivo válido. `app/templates/colaboradores/partials/_calendario_grade.html:141`, `app/colaboradores/services/drawer.py:153-174`, `app/ponto/services/retratar_humano.py:175-183`.

**MAIN:** já apresentava o defeito nos calendários que abria. Ocorrência efetiva em produção [nao verificado].

## 3. Ativo fora da janela — conforme

Se o vínculo começa em `_fim + 1 dia`, nenhum dia da janela lhe pertence. É correto conservar o rótulo cadastral e devolver `cal=None`, com aviso falso, quando inexistem outros vínculos válidos na janela. A mudança em relação à MAIN é exigida por D1–D3. `app/colaboradores/services/drawer.py:28-38,119-128`, `app/colaboradores/tests/test_drawer_caracterizacao.py:203-214`.

## 4. Custo

Variação estrutural do serviço em relação à MAIN.

| Caminho | Variação |
|---|---:|
| Calendário presente antes e depois | +2 a +3 consultas |
| Calendário ausente antes e depois | +3 a +4 consultas, eventualmente +1 para carregar a empresa |
| Calendário passa a aparecer | +3 a +4, acrescidas das consultas do calendário e eventual carga da empresa |
| Calendário deixa de aparecer | +2 a +3, descontadas as consultas do calendário dispensado |

A autoridade consulta células e vínculos candidatos, com uma consulta adicional quando faltam geradoras. O piso visual custa uma consulta. `app/escala/alimentacao.py:76-79,149-162,364-370`, `app/ponto/services/espelho.py:44-51`, `app/colaboradores/services/drawer.py:107-136`.

A nova guarda também tem custo de resolução do perfil para usuários comuns. A supervisão consulta os setores para determinar suas empresas, utilizando subconsulta no queryset de colaboradores. O total adicional efetivo de permissões e escopo por requisição permanece [nao verificado]. `app/colaboradores/mixins.py:110-124,154-179,248-267,322-331`.

### FILA 2 — Consultas por dia preexistentes no calendário

**Contraexemplo:** uma grade histórica com dez dias contendo batidas executa dez consultas da trilha de inversões. A abertura de calendários anteriormente ausentes amplia o uso desse caminho. `app/colaboradores/services/calendario.py:722-731`, `app/ponto/services/flip_batida.py:77-89`.

**MAIN:** já possuía esse custo quando montava a grade. A nova decisão de abertura possui quantidade constante de consultas em relação ao tamanho da janela. `app/escala/alimentacao.py:361-370`.

## 5. Testes [nao verificado]

| Caso | Parecer |
|---|---|
| A, B e C | Exercitam encerramento com e sem batidas, e ausência de vigência declarada sem geradora. `app/colaboradores/tests/test_drawer_caracterizacao.py:125-153` |
| D | Conserva as verificações antigas e acrescenta a presença de D na grade. `app/colaboradores/tests/test_drawer_caracterizacao.py:73-103` |
| E | Distingue vínculo candidato, vínculo escolhido e geradora fora da vigência. `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192` |
| F | Confere chamada única, conjunto completo de dias e igualdade das consultas capturadas. `app/colaboradores/tests/test_drawer_caracterizacao.py:216-250` |
| G–J | Exercitam as respostas HTTP e a ausência de conteúdo do colaborador nas recusas. `app/colaboradores/tests/test_drawer_caracterizacao.py:252-306` |

As expectativas correspondem às decisões do brief. As asserções antigas de caracterização foram preservadas. A correção de lint em F conserva a pergunta do teste, pois o argumento default `perguntas=perguntas` vincula cada captura à lista da iteração correspondente. `app/colaboradores/tests/test_drawer_caracterizacao.py:73-116,233-250`.

### FILA 3 — Relógio solto nos testes [nao verificado]

**Contraexemplo:** preparação dos dados no dia 20, seguida da execução da requisição após a meia-noite do dia 21. A competência real pode divergir daquela utilizada nas expectativas do teste F. `app/colaboradores/tests/test_drawer_caracterizacao.py:40,225-250`, `app/ponto/janelas.py:36-45`.

**MAIN:** já utilizava datas relativas ao relógio real. O serviço da entrega conserva um único instante e o fornece ao calendário. `app/colaboradores/services/drawer.py:24-25,135-136`.

**Placar fornecido:** 73 controles aprovados, oito falhas no RED e sete mutantes mortos, incluindo os dois da guarda HTTP e o da janela invertida. `x_3_placar.txt:2-10`. Execução independente, motivos completos das falhas e suíte inteira [nao verificado]. [nao verificado]

## 6. Classes de reprovação

| Classe | Parecer |
|---|---|
| Segundo juiz | Ausente na nova decisão de vigência. `app/colaboradores/services/drawer.py:121-127` |
| Segundo escritor | Ausente no trecho alterado. `app/colaboradores/services/drawer.py:106-136` |
| Derivação paralela de dinheiro | As rubricas continuam sendo lidas da linha lavrada. `app/colaboradores/services/calendario.py:769-773` |
| `except` que engole | Nenhum introduzido na decisão de abertura. `app/colaboradores/services/drawer.py:106-136` |
| Vínculo de outro colaborador | A autoridade agrupa vínculos pelo proprietário e consulta o balde daquele colaborador. `app/escala/alimentacao.py:152-162,366-370` |
| Colaborador de outra empresa fora do escopo | A nova guarda recusa o acesso antes de construir o contexto. `app/colaboradores/views.py:3107-3113` |

O escopo é determinado pelo cadastro atual do colaborador. Uma transferência entre empresas pode modificar esse cadastro, preservando vínculos históricos associados ao posto anterior. A existência de uma regra adicional de sigilo por empresa histórica e sua incidência em produção permanecem [nao verificado]. `app/colaboradores/views.py:1504-1527`, `app/escala/models.py:1008-1012`.

## 7. Acesso

**O bloqueio da a2 está resolvido conforme D7.** A ação `ver_cadastro` determina o 403. A visibilidade do colaborador determina o 404. Ambas precedem a chamada ao serviço. `app/colaboradores/views.py:20,3107-3113`.

| Usuário | Resultado na entrega |
|---|---|
| Superusuário | Ação e visibilidade integral, inclusive desligados e pessoas sem posto. `app/colaboradores/mixins.py:163-164,248-251,328-329` |
| DP / DP-RH | Com a ação, visibilidade integral, inclusive desligados e pessoas sem posto. `app/colaboradores/mixins.py:248-251,322-331,362-368` |
| Supervisão | Com a ação, 200 para colaboradores das empresas dos setores ativos e 404 para as demais. Inclui desligados e pessoas sem posto da própria empresa. `app/colaboradores/mixins.py:252-257,355-361` |
| Gestor regional | Com a ação, alcança colaboradores dos postos ativos. Colaborador sem posto recebe 404. `app/colaboradores/mixins.py:210-212,258-260` |
| Supervisor de posto | Com a ação, alcança colaboradores dos postos ativos sob sua supervisão ativa. Colaborador sem posto recebe 404. `app/colaboradores/mixins.py:221-226,258-260` |
| Colaborador comum | Sem a ação, 403. Caso receba explicitamente a ação, seu escopo continua limitado à própria pessoa. `app/colaboradores/mixins.py:261-267,322-331` |
| Usuário sem colaborador | Pode receber perfil pelo setor ou pela condição de superusuário. Staff legado recebe `dp_rh`, sujeito à ação. Um usuário sem setor, sem colaborador e sem privilégios recebe 403 ou 404, conforme a ação. `app/colaboradores/mixins.py:154-179,261-267,322-331` |

Os testes de supervisão e DP criam setores reais, cujos grupos recebem as permissões do catálogo pelo signal. Não há simulação do juiz de acesso. `app/colaboradores/tests/test_drawer_caracterizacao.py:280-306`, `app/colaboradores/signals.py:24-33`, `app/colaboradores/mixins.py:355-368`.

Os leitores antigos exercitam superusuário, staff legado com concessão explícita de `ver_cadastro` ou renderização direta do parcial. `app/colaboradores/tests/test_guarda_views_smoke.py:23-34`, `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:146-168`, `app/ponto/tests/test_kaua_feriado_pela_tela.py:46-47,125-139`, `app/core/tests/test_selo_volta_ao_contexto.py:557-575`.

O dado fornecido registra oito acessos de três usuários `admin_ti` com `ver_cadastro`, envolvendo cinco pares, todos dentro do escopo. Nenhuma recusa nova incide sobre os acessos medidos. O uso legítimo por outros perfis, fora dessa amostra, permanece [nao verificado]. `x_6_uso_da_rota.txt:3-9`.

### FILA 4 — Painel oferece cliques que a nova guarda recusa

**Contraexemplo:** supervisão da empresa A abre o painel situacional, encontra uma linha da empresa B e clica nela. O painel continua listando o universo em operação sem aplicar `get_colaboradores_visiveis`. A gaveta agora responde 404 e a interface apresenta o erro HTTP. `app/colaboradores/views.py:2725,2756-2758`, `app/templates/colaboradores/partials/_ps_linha.html:1-4`, `app/templates/core/_drawer_generico.html:20-38`.

A aba de pendências também oferece a gaveta para colaboradores de disputas abertas de todas as empresas. O retorno automático pode repetir o clique recusado. `app/colaboradores/views.py:3167-3180`, `app/chamados/relatorios_disputa.py:40-53`, `app/templates/colaboradores/partials/pendencias_disputa.html:9-10`, `app/templates/core/_posicao_volta.html:145-153`.

**MAIN:** o clique abria a gaveta. A recusa fora do escopo é intencional em D7. A inconsistência visual fica em fila, pois o dado fornecido registra zero acessos fora do escopo. Regressão da volta para usuário autorizado [nao verificado]. `x_6_uso_da_rota.txt:3`.

### FILA 5 — Portas irmãs continuam com escopo mais amplo

**Contraexemplo:** supervisão da empresa A, com `ver_cadastro`, recebe 404 na gaveta de um colaborador de B, mas consegue solicitar diretamente o calendário do perfil desse colaborador. Essa rota verifica a ação e busca o objeto por PK. `app/colaboradores/views.py:2083-2089,3107-3110`.

As portas de regularização, geolocalização, retratação, veredito e edição de feriado conservam seus controles anteriores. Algumas também consultam os objetos diretamente por PK. `app/colaboradores/views.py:3127-3129`, `app/ponto/views.py:3509-3518,3537-3549,3601-3609,3713-3722`.

**MAIN:** já apresentava esse comportamento. A cura de D7 alcança especificamente a gaveta. A exploração efetiva das demais portas em produção [nao verificado].

**Parecer final:** nenhum bloqueio novo demonstrado na fatia. O bloqueio da a2 está curado e permanecem as cinco filas acima. `app/colaboradores/services/drawer.py:106-136`, `app/colaboradores/views.py:3107-3113`.

## 19/12 06:09 · sessao 7ff99b496020 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, inteira e opus final [nao verificado] | onde: app/ponto/motor_calculo_v2.py:3074.

**Verde na checagem estática.** Os dois arquivos foram escritos e compilados em memória. [nao verificado]

## 1. Cura

- Extraí a fórmula de HE por par para `MotorBase._escrever_he_por_par`. A comparação AST confirmou que a fórmula extraída é idêntica à da base. `app/ponto/motor_calculo_v2.py:2094-2168`.
- Acrescentei a reapuração depois da recomposição financeira, sob as guardas existentes e exclusivamente para parcelas anteriormente pagas da família 12x36. `app/ponto/motor_calculo_v2.py:3035,3063-3075`.
- A escrita reinicializa HE total, HE50, HE100, feriado, splits noturnos e `hora_extra_100`. O alerta financeiro de feriado também é atualizado. `app/ponto/motor_calculo_v2.py:2096-2105`.
- O crédito temporário conserva o transporte existente dos minutos para o portador aberto. `app/ponto/motor_calculo_v2.py:3080-3096`.

### Chamadores

| Motor | Caminho |
|---|---|
| 12x36 | Chamada direta ao escritor. `app/ponto/motor_calculo_v2.py:3312` |
| 12x36ComEscala | Herança. `app/ponto/motor_calculo_v2.py:3958` |
| Plantão | Reutilização do cálculo do 12x36. `app/ponto/motor_calculo_v2.py:3945` |
| Intermitente | Herança do 12x36. `app/ponto/motor_calculo_v2.py:3980` |
| Comercial | Reapuração própria preservada. `app/ponto/motor_calculo_v2.py:3726-3828` |

**LEI-AKITA:** origem `app/ponto/motor_calculo_v2.py:3074`, testemunha nos campos de HE do período, leitores `app/ponto/calculador/alimentacao.py:734-738` e `app/ponto/services/dia_pago.py:204-208`. Juízes novos = 0. Padrão escritor único.

## 2. REDs e controles

Todos os casos declaram `livre=True`, `pausa=None`, `nominal_previsto=0` e `previsto=480`. `app/ponto/tests/test_intervalo_he_parcela_f12.py:31-37`.

Gabaritos pela regra extraída. Execução [nao verificado].

| Caso | Conta em minutos | Teste | [nao verificado]
|---|---|---|
| a | 600 − 60 = 540. HE50 = 540 − 480 = **60**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:64` |
| b | 545 − 60 = 485. Excesso de 5 dentro da tolerância de 10. **HE zero**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:68` |
| c | 660 − 60 = 600. HE50 = **120**, HE100 = **0**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:72` |
| d1 | 19h–04h = 540. Após desconto, 480. HE50 e respectivo split noturno passam de 60 para **0**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:76` |
| d2 | 17h–04h = 660. Após desconto, 600. HE50 noturna = **120**, HE100 noturna = **0**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:82` |
| e | Par fechado, 600 − 60 = 540. HE50 = **60**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:88` |
| f1 | Crédito temporário de 540. HE do portador = **0**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:97` |
| f2 | Par pago de 60 + crédito posicional de 510 = 570. HE paga = **0**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:111` |
| g | Plantão 1.440 − 480 = **960** excedentes, divididos em 120 HE50 e 840 HE100. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:129` |

Os cinco primeiros testes são REDs da regressão. Os quatro controles têm resultado esperado preservado na base e mutantes próprios. Confirmação pelo Code [nao verificado]. [nao verificado]

## 3. Mutantes

Os diffs abaixo foram gerados sobre a entrega e compilados em memória. Execução dos mutantes [nao verificado].

**M1 — suprimir a reapuração.** O teste da linha 64 deve morrer com HE50 de 120 em lugar de 60. Os testes das linhas 68, 72, 76 e 82 também exigem a reapuração. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3071,8 +3071,6 @@
                             p.minutos_trabalhados = liquido
                             self._gravar_base_da_he(p, base, s, s_he)
                             self._escrever_noturnas(p, e, s, segmentos)
-                            if not _comercial and not _parte['creditada']:
-                                self._escrever_he_por_par(p, base, e, _d_a)
                         self._consumir_intervalo(_portador, None, None, None, (),
                                                  comercial=_comercial, decisao=_decisao)
                         self._escrever_noturnas(_portador, None, None)
```

**M2 — conservar splits antigos.** Devem morrer os testes das linhas 72, 76 e 82, pela conservação da HE100 ou da HE noturna anterior. `app/ponto/tests/test_intervalo_he_parcela_f12.py:39-43`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2095,10 +2095,6 @@
         """Valora a HE por par sobre a base e a pausa já julgadas."""
         periodo.minutos_extra = 0.0
         periodo.minutos_extra_50 = 0.0
-        periodo.minutos_extra_100 = 0.0
-        periodo.minutos_extra_100_feriado = 0.0
-        periodo.minutos_extra_50_noturna = 0.0
-        periodo.minutos_extra_100_noturna = 0.0
         periodo.hora_extra_100 = False
         # Na recomposição, o alerta financeiro também precisa refletir a nova HE.
         prefixo = f"Feriado em {dia_par.strftime('%d/%m/%Y')} "
```

**M3 — apurar HE pela soma da jornada no portador.** Devem morrer os controles das linhas 97 e 111, respectivamente por HE50 de 60 e 90 no portador aberto.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3090,6 +3090,10 @@
                     self._escrever_base_da_he(_portador, None, None)
                 else:
                     self._escrever_base_da_he(_portador, _base_a, _saida_base_a)
+                if _continua and not _comercial and not _decisao['conservar_main']:
+                    self._escrever_he_por_par(
+                        _portador, sum(_trabalhado_da_base_da_he(q) for q in _partes),
+                        _portador.entrada, _d_a)
                 _abs[0].alertas.append(
                     'Turno aberto em %s: %d min contados dos pares fechados (juiz de turno), sem saida '
                     'presumida (R3).' % (_d_a.strftime('%d/%m/%Y'), round(_cred_a)))
```

**M4 — controle adicional da chamada original.** Devem morrer os controles do par fechado e do Plantão, linhas 88 e 129.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3309,7 +3309,6 @@
         # O cálculo mensal fornece o dia resolvido da jornada (L-085).
         # O cálculo avulso lê o dia geométrico pela entrada original.
         dia_par = dia_jornada or self._dia_do_turno_do_par(entrada)[0]
-        self._escrever_he_por_par(periodo, duracao, e, dia_par)
         return periodo
 
 
```

## 4. Conferência da entrega

- HEAD conferido com o hash fornecido.
- Compilação em memória e comparação AST com a base concluídas. As alterações concentram-se nos três métodos indicados em `app/ponto/motor_calculo_v2.py:2094,3074,3312`.
- Os dois arquivos autorizados constituem a entrega.
- Registro da dieta de leitura. Houve sobreposição após truncamento da saída inicial em `app/ponto/motor_calculo_v2.py:2960-3026` e `CLAUDE.md:110-125`.

**Certificação pendente:** Django, RED-CERTO, morte dos mutantes, inteira, DIFF de sombra e opus final [nao verificado].

## 19/12 06:08 · sessao 4f475a0d44c1 · LASTRO-FAIXA-SEM-DEFAULT · verificador · origem=Code

RESUMO: bloqueia 1 | fila 14 | proximo: certificar os tetos de consultas e a volta inteira da h5 | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:348

Verificação estática da cópia e dos anexos fornecidos. A certificação independente do hash, da execução dos testes e da coleta de produção permanece [nao verificado]. [nao verificado]

## 1. Tabela

**Conforme.** As 30 entradas correspondem à tabela A, incluindo os quatro códigos históricos, com a seguinte distribuição. `app/ponto/precedencia.py:45–109`

| Faixa | Códigos |
|---|---|
| Férias | ferias |
| Afastamento | afastamento_inss, suspensao, licenca_maternidade, licenca_paternidade, licenca_luto |
| Atestado | atestado, atestado_inss, abon_hr, abono, atraso, aviso_home_office, declaracao, declaracao_acompanhante_sem_ab, declaracao_de_acompanhante, desligamento, falta, reciclagem, reducao_de_7_dias_do_aviso, saida_antecipada, treinamento, atestado_medico, atestado_acompanhante, obito, outros |
| Folga | folga_compensatoria, feriado_folga, folga, folga_abonada, troca_de_plantao |

As choices atuais, o catálogo congelado e a migration de semeadura estão integralmente contemplados. `app/ponto/models.py:666–683` · `app/ponto/catalogo/ausencias.py:85–104` · `app/ponto/migrations/0052_seed_tipoausencia.py:9–26`

A sonda fornecida registra 5.735 ausências, zero código gravado fora do mapa e somente `troca_de_posto`, inativo, fora do mapa cadastrado. `x_7_sonda_prod.txt:3–6`

## 2. Porta

A busca pelos produtores encontrou as seguintes entradas de produção:

- Tela administrativa e API passam por `criar_ausencia`. `app/ponto/views.py:2637,2772` · `app/api/views.py:1792`
- Materialização de disputas, regularização e abandono passam pela mesma porta. `app/chamados/services/materializacao.py:1087,1126` · `app/ponto/services/regularizacao.py:116` · `app/ponto/management/commands/marcar_abandono_provisorio.py:104`
- Férias materializam pela porta, e edição passa por `editar_ausencia_registro`. `app/ponto/services/ausencia.py:1615` · `app/ponto/views.py:3053`

A guarda antecede os retornos idempotentes. Para tipo mapeado, o reenvio vivo continua devolvendo o registro existente e a API responde `ja_recebido`. `app/ponto/services/ausencia.py:418,516–526` · `app/api/views.py:1818–1824`

O `save` do modelo ainda admite escrita bruta. Nenhum produtor operacional de código fora do mapa foi identificado na busca realizada. `app/ponto/models.py:883–926`

**FILA 9 — Prévia divergente da confirmação.** O cadastro pode criar um tipo ativo sem faixa. O copiloto lê o catálogo vivo, oferece a confirmação do lançamento e só depois recebe a recusa A2. Na MAIN, esse lançamento poderia prosperar. O defeito exige cadastrar um novo tipo sem faixa, possibilidade autorizada pelo brief. `app/ponto/views_tipos_ausencia.py:87–95` · `app/core/intake.py:359–369` · `app/ponto/services/checar_ausencia.py:23–40` · `app/core/views_ia.py:943–955,1000–1005`

## 3. Troca de plantão

O juiz lê `CelulaDia.trabalha` e retira a carta `troca_de_plantao` dos candidatos. A porta da troca confirmada edita cedente e substituto dentro do mesmo ato atômico. `app/ponto/precedencia.py:426–456` · `app/ponto/portas/celula.py:855–911`

| Situação | MAIN, pela regra anterior | H5 |
|---|---|---|
| Pedido pendente ou aprovado sem par | Disputa como atestado | Prevalece o previsto e os demais fatos |
| Par confirmado, sem fato superior concorrente | Carta disputa como atestado | Cedente folga, substituto trabalho |
| Rejeitado | Excluído | Excluído |
| Cancelado por remoção ou rejeição | Excluído | Excluído |

`app/ponto/precedencia.py:291–306,447–481` · `x_1_producao.diff` [nao verificado quanto à linha do anexo]

Cancelamento por outro estado persistido e eventual reversão de override [nao verificado].

**FILA 10 — Cobertura da carta aprovada.** A2 passa a seguir o previsto, mas a cobertura da folha continua admitindo qualquer ausência aprovada. Contraexemplo: carta solo aprovada, com efeito `abona`, em jornada prevista sem batida. A grade ainda pode classificá-la como ausência e abonar o previsto, inclusive na h5. A MAIN já tem esse comportamento. O efeito cadastrado das 78 incidências de troca e sua situação documental estão [nao verificado]. `app/ponto/turnos.py:2599–2608,2888–2920` · `app/escala/utils.py:1310–1356` · `app/ponto/services/dia_pago.py:421–437`

O teste novo comprova a natureza A2. Faltam as comparações de diária, cobrança e cancelamento nos dois lados. `app/ponto/tests/test_faixa_sem_default.py:346–366`

## 4. Mudança de faixa e dinheiro

Há dois caminhos relevantes na cópia.

**Caminho do dinheiro.** A cobertura aprovada escolhe a ausência mais recente. O efeito cadastrado alimenta justificadas, suprimidas e crédito parcial. O fechamento entrega esses insumos ao motor e deriva da grade os minutos previstos, abonados e realizados. `app/ponto/turnos.py:2888–2920` · `app/ponto/services/fechamento.py:918–981,1333–1356` · `app/ponto/services/dia_pago.py:421–437`

**Caminho da decisão.** A2 altera natureza, rótulo e fatos suprimidos. Seus consumidores podem alterar a apresentação, a seleção de chamados espúrios e o veto do emissor por feriado. `app/ponto/precedencia.py:447–503` · `app/ponto/status_dia.py:323–334` · `app/chamados/services/feriado_reavaliar.py:24–57` · `app/ponto/management/commands/detectar_ausencias.py:623–625`

| Código | Delta possível em relação à MAIN |
|---|---|
| `folga` | Dia passa de atestado a folga. Pode entrar na seleção de chamados espúrios. |
| `folga_abonada` | Folga ou vitória de feriado efetivo/ausência superior. Pode mudar D4 e veto por feriado. |
| `licenca_luto` | Ganha de atestado, inclusive de falta anteriormente vencedora na A2. |
| `troca_de_plantao` | Carta deixa de determinar a natureza A2, expondo o previsto de cada lado. |

`app/ponto/precedencia.py:45–83,447–503` · `app/chamados/services/feriado_reavaliar.py:34–41` · `app/ponto/status_dia.py:323–334`

Os quatro códigos continuam submetidos à cobertura e ao efeito cadastrado no caminho financeiro. DSR, HE, falta e demais rubricas saem do motor e do fechamento. `app/ponto/services/efeito_ausencia.py:30–64` · `app/ponto/services/fechamento.py:1215–1271,1376,1462–1468`

O TXT também depende da retenção pelo **veredito gravado** e seus protestos. Uma diferença de cobrança pode alcançar esse caminho mesmo quando os totais mensais inicialmente coincidem. `app/folha/export.py:1096,1356–1373,1482–1499`

**FILA 11 — Alcance da medida na sombra.** O x_11 informa identidade das competências 10, 11 e 12, com `rc=0`. A linha de campos fornecida está truncada. `x_11_folha_na_sombra.txt:1–5`

A medida ainda precisa distinguir:

- Valores mensais dos valores de cada `DiaPago`, evitando compensações entre dias. `app/ponto/services/fechamento.py:1333–1356,1462–1468`
- Natureza ao vivo, status lavrado, veredito, cobranças e retenção do export. `app/ponto/status_dia.py:300–334` · `app/folha/export.py:1482–1499`
- Os quatro códigos alterados, concorrências entre ausências, feriado efetivo, feriado só no pagamento e troca por lado/status. `app/ponto/precedencia.py:444–503`
- O delta adicional de `folga_compensatoria` e `feriado_folga`. O novo `folga_humana_ou_feriado` reconhece esses subtipos mesmo sem `FolgaDia`, podendo alterar o status diante de `indefinida`. `app/ponto/precedencia.py:208–223` · `app/ponto/status_dia.py:143–147`

A identidade do TXT, das retenções e das diárias individualizadas, bem como o impacto financeiro depois de relavrar, permanece [nao verificado].

**FILA 12 — Competência exportada.** A guarda financeira de 09/2026 barra a escrita genérica de mensal e diária nas empresas com entrega vigente. Fora da guarda, a L-113 autoriza recálculo. `app/ponto/services/fechamento.py:39–53,745–774,1106–1134` · `app/docs/LEIS.md:160–161`

Existe, contudo, produtor operacional de alteração da **ata** em competência antiga. O signal de ausência chama o cartório unitário, cujo carimbo de precedência grava a ata quando o conteúdo difere. A exclusão de dias entregues no cartório está associada a ramos específicos. A MAIN já admitia o carimbo ordinário. `app/ponto/signals.py:179–184` · `app/ponto/services/cartorio.py:1239,1490,1660,2496–2513` · `app/ponto/portas/celula.py:1841–1853`

Contraexemplo: folga já registrada em 09, com ata ordinária contendo a faixa antiga, submetida posteriormente a julgamento unitário. Há diferença nova de conteúdo da ata. A ocorrência concreta em empresa efetivamente exportada e a alteração de valores financeiros guardados estão [nao verificado]. O x_11 não abrange 09/2026. `x_11_folha_na_sombra.txt:1`

## 5. Status do dia e contrato de consultas

A consulta de recusas custa um SELECT por chamada não vazia sem `fatos` fornecidos. Com `fatos`, o D4 aproveita a alimentação. Lote vazio continua sem consultas. `app/ponto/status_dia.py:267–280` · `app/ponto/precedencia.py:309–331`

O calendário fornece os fatos completos. Painel, espelho e API têm chamadas sem essa alimentação. `app/colaboradores/services/calendario.py:722–723` · `app/core/services/painel_op.py:308` · `app/ponto/services/espelho.py:180` · `app/api/views.py:1458`

Sem código recusado, a consulta isoladamente conserva a resposta. Os deltas dos códigos mapeados aparecem no ramo de natureza ao vivo, depois da preferência pela lavra existente. `app/ponto/status_dia.py:277–334`

**BLOQUEIA 1 — Contrato de custo no caminho da batida.**

A pré-conferência do cartório acrescenta uma consulta em **toda passada do corpo**, inclusive no acervo limpo. Pode executar até três vezes por ato. `app/ponto/services/cartorio.py:1113,1148,1205,1286–1293`

O produtor é real: o signal da batida executa o cartório unitário. `app/ponto/signals.py:97–114,168–171`

O selo de escrita possui tetos explícitos, declarados com folga zero:

| Caso | Teto |
|---|---:|
| Um chamado fecha | 254 |
| Três chamados fecham | 318 |
| Um chamado fica | 148 |
| Três chamados ficam | 224 |

`app/ponto/tests/test_selo_chokepoint_escrita.py:218,254,277,291`

As asserções percorrem o caminho real e exigem o comportamento dos chamados antes de cobrar o teto. `app/ponto/tests/test_selo_chokepoint_escrita.py:343–354,462–535`

A MAIN não pagava essa pré-conferência. O incremento está demonstrado pelo código, enquanto o total SQL efetivo da h5 e eventual margem surgida desde a última medição do selo permanecem [nao verificado]. A certificação desse contrato está pendente.

O selo D4 de custo constante para 1, 50 e 500 pessoas permanece compatível com o acréscimo de uma consulta por lote. O limite absoluto do calendário continua sendo 63. `app/core/tests/test_e4_7iii_lote_d4.py:43–61,149–153` · `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:52,230–237`

## 6. Cartório

A pré-conferência encontra também a ausência sem faixa suprimida por outro fato. Ela reutiliza a consulta temporal e o predicado de cobertura da A2. A grade, por sua vez, só fornece a cobertura aprovada vencedora. `app/ponto/precedencia.py:291–331` · `app/escala/utils.py:1310–1313` · `app/ponto/services/cartorio.py:1286–1293`

No comando, a recusa interrompe o colaborador afetado e prossegue para o seguinte. `app/ponto/management/commands/processar_cartorio.py:64–77`

**FILA 13 — Ordem com limite.** Com `--limite=1`, a MAIN selecionava o primeiro identificador devolvido pelo banco, sem ordenação explícita. A h5 seleciona o menor identificador. É uma diferença real de seleção para execução limitada. O cron declarado executa todos os colaboradores, sem esse argumento. Uso operacional de `--limite` [nao verificado]. `app/ponto/management/commands/processar_cartorio.py:28,51–61` · `app/config/crons.py:671`

## 7. Calendário, espelho, ficha e semana do posto

| Consumidor | Verificação |
|---|---|
| Calendário | Recebe recusa por dia, monta palavra e impede `resolver_dia_oferecido`. O template apresenta a mensagem tanto no chip quanto no ramo sem ausência. `app/colaboradores/services/calendario.py:102,794,830–850` · `app/templates/colaboradores/partials/_calendario_grade.html:109–110` |
| Espelho/PDF | Publica a palavra da recusa e o D4 entrega seu rótulo. O PDF consome a palavra pronta. `app/ponto/services/espelho.py:180–185,326–333,665–668` · `app/relatorios/pdf_espelho.py:641–643` |
| Ficha | O diagnóstico passa pelo leitor `dia_do_colab`, cujo veredito retorna a recusa. `app/ponto/services/dia_do_colab.py:18,89–92,124–125` · `app/colaboradores/services/ficha.py:281–282` |
| Semana | Mantém o buraco, acrescenta `recusa` e exclui a linha das propostas cruzadas. `app/escala/services/semana_do_posto.py:153–159,206–208` |

### Saldo previamente decidido

Mantidas as oito bordas fora da obra, pois a sonda registra zero lançamento sem faixa e a porta recusa novos lançamentos. Não identifiquei produtor que derrote essa premissa. `x_7_sonda_prod.txt:3–6` · `app/ponto/services/ausencia.py:75–81,418,779`

| Fila | Contraexemplo condicionado à existência de legado |
|---|---|
| 1 | API de espelho futuro pode perder o diagnóstico. `app/api/views.py:1558–1585` |
| 2 | Lote de espúrios pode ser interrompido pela exceção. `app/chamados/services/feriado_reavaliar.py:34` |
| 3 | Emissor de chamados pode propagar a recusa. `app/ponto/management/commands/detectar_ausencias.py:624` |
| 4 | Abriu e não bateu pode propagar. `app/ponto/services/abriu_nao_bateu.py:123` |
| 5 | Faltas de hoje pode propagar. `app/ponto/services/faltas_de_hoje.py:61` |
| 6 | Deslogados pode propagar. `app/ponto/services/deslogados.py:166` |
| 7 | Placar sem furo pode interromper a leitura. `app/folha/services/sem_furo.py:28` |
| 8 | A API da semana conta o buraco recusado, mas omite seu motivo na resposta. `app/api/views_mensageria.py:2136–2155` |

Na MAIN esses casos recebiam a classificação padrão atestado. A captura ou perda de diagnóstico após o pouso em produção está [nao verificado]. [nao verificado]

## 8. Testes [nao verificado]

As expectativas principais correspondem às respostas do dossiê: tabela literal, folga lançada, feriado concorrente, luto, histórico, recusa, isolamento da janela, troca e parcial. `app/ponto/tests/test_faixa_sem_default.py:25–45,75–151,192–342,346–382`

A troca das asserções antigas de oito contadores e do rótulo de tipo inédito tem substitutas compatíveis com a regra nova. `app/ponto/tests/test_a6_vigia_familia_ausencia.py:141–144` · `app/relatorios/tests/test_rotulo_ausencia_pdf.py:57–95`

Os testes novos dependentes de data estão congelados. `app/ponto/tests/test_faixa_sem_default.py:19,48,344,369`

**FILA 14 — Certificação e cobertura restante.** O placar fornecido registra controle verde de 42 testes na h4 e 24 na h5, RED e mutantes mortos nos respectivos recortes. A volta inteira da h5, a matriz de cobrança/diária da troca e a execução dos tetos permanecem [nao verificado]. `x_8_placares.txt:1–38` · `app/ponto/tests/test_faixa_sem_default.py:346–366`

## 9. Classes de reprovação

- **Segundo juiz de faixa:** `faixa_de` continua sendo a autoridade. `recusas_de_faixa` reutiliza o universo e o predicado temporal da A2. `app/ponto/precedencia.py:104–109,291–331,447–456`
- **Segundo escritor:** a publicação da precedência continua passando por `carimbar_precedencia`. `app/ponto/services/cartorio.py:2393–2403` · `app/ponto/portas/celula.py:1841–1853`
- **Derivação paralela:** a prévia do copiloto apresenta a divergência descrita na fila 9. `app/ponto/services/checar_ausencia.py:15–46`
- **Except que engole:** a captura genérica da semana continua herdada, enquanto `TipoSemFaixa` passa a propagar até o tratamento específico. `app/escala/services/semana_do_posto.py:181–190`

## 10. H5 — conservação dos testes e rollback [nao verificado]

| Alteração | Parecer estático |
|---|---|
| R6 | Completa `fonte`, preservando os status simulados. `app/chamados/tests/test_e3_r3_c5_sem_banco.py:298–299` |
| O66 | Fornece declaração e férias efetivamente usadas nos casos. `app/chamados/tests/test_o66_classe_c_memoria.py:162–174,272,318` |
| C7 | Coleção vazia coerente com os casos de sobra. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:115–116` |
| E4B e tela sem par | Completa o modelo e a cobertura pendente, conservando as guardas e asserções. `app/ponto/tests/test_e4b_c5_sem_banco.py:1199–1203,1238–1239,1553–1558` |
| OS6 | Completa ausência vazia e mantém a asserção de que nenhum receiver falhou. `app/ponto/tests/test_os6_turno_aberto_saida.py:505–506,668` |
| Calendário | `abono` com efeito `desconta` continua matando decisão exclusiva pelo código `falta`. `app/colaboradores/tests/test_calendario_ausencia_pela_autoridade.py:53–60` |
| Inventário | Conserva três dias, documento, 1.440 minutos abonados e 480 em cada diária. `app/ponto/tests/test_inventario_ausencia.py:233–254` |
| RC1 | Conserva os efeitos e as exigências documentais distintos, com as mesmas asserções de estado e prazo. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37–84` |

A recusa no carimbo sai do savepoint como exceção, é capturada depois do rollback e relançada após a saída de `engolir`. O `ExitStack` externo recebe a exceção e desfaz a transação do ato. `app/ponto/services/cartorio.py:1082–1089,2490–2513`

A falha ordinária também sai do savepoint, sendo registrada uma vez pelo `engolir`, que chama `registrar_engolido`. É a mesma borda best-effort da MAIN. `app/ponto/services/cartorio.py:2506–2513` · `app/core/observ.py:73–92`

O selo unitário verifica a ausência de julgamento e de precedência gravada após a recusa. O placar fornecido acusa a morte do mutante que suprime a propagação. `app/ponto/tests/test_faixa_sem_default.py:325–342` · `x_8_placares.txt:36`

**Fecho:** a h5 conserva a finalidade observável das fixtures alteradas. O bloqueio encontrado está no contrato de custo do caminho operacional do cartório. A coleta financeira fornecida é favorável, com o alcance limitado às competências e campos demonstrados no anexo. `app/ponto/services/cartorio.py:1286–1293` · `app/ponto/tests/test_selo_chokepoint_escrita.py:348–354` · `x_11_folha_na_sombra.txt:1–5`

## 19/12 06:05 · sessao 37b7acf842a9 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: manter D1, fechar a estratificacao causal e certificar os dois bloqueios | onde: app/chamados/reconciliador.py:1141-1170

## 1. Decisão do laço

**Ramo A para o recorte medido em x_1. A redução pelo ramo B ainda não tem condição demonstrada.** A incidência efetiva com o código atualmente no ar permanece [nao verificado]. Aplicam-se `app/docs/CORTES.md:717,724`, `app/docs/LEIS.md:62` e `CLAUDE.md:167,233-238`.

### O que diz cada lei candidata

| Autoridade | Resposta |
|---|---|
| LACO-MEDE-IMPACTO — `app/docs/CORTES.md:717` | Exige colaboradores e minutos por competência, medidos pela função real. Abaixo de dez colaboradores e sem dinheiro exportado errado, reduz-se a obra. A janela temporal da medida não está definida. |
| ENTRADA-DE-OBRA — `CLAUDE.md:233-238` | Pergunta no presente se o sistema já faz e quanto afeta. Estabelece o mesmo limite. Não determina uma data a partir da qual excluir o histórico. |
| FOLHA-ESTRATIFICA — `app/docs/CORTES.md:724` | Aplica expressamente a estratificação causal a toda abertura, LACO e BO. Encerrou uma obra com 161 colaboradores na competência 10, zero na 11 e quatro na 12 porque “o problema vivo acabou e o que sobra e historia”. Exige filtro causal certificado no universo da competência e na anterior. |
| FOLHA-ONLINE-MEDE-ANTES — `app/docs/CORTES.md:722` | Tratava expressamente do impacto atual e do limite por competência. Foi integralmente substituído pelo corte de `:724`. |
| L-003 e L-004 — `app/docs/LEIS.md:61-62` | Exigem medida pela fonte real e determinam PAROU quando a condição de um aval condicional não fecha. |
| L-099 — `app/docs/LEIS.md:124` | Define o destino de cadastro, batida e estrutura. Não define a janela de incidência. |
| L-114 — `app/docs/LEIS.md:159` | Distingue certificação pela regra de medida de impacto. Não estabelece a janela quantitativa do LACO. |
| L-117 — `app/docs/LEIS.md:140` | Impede criar uma regra temporal nova por iniciativa do agente. |

A aplicação mais recente da lei favorece medir **o problema que continua vivo, depois de demonstrada a causa que eliminou o histórico**. O precedente da FOLHA é explícito nesse sentido. Ele não transforma automaticamente 29/10 em fronteira válida para a MSG-0. `app/docs/CORTES.md:724`.

Na abrangência originalmente medida por x_1, há 37 colaboradores confirmados, acima do corte. Na abrangência posterior a 29/10, há um confirmado e indeterminados suficientes para ainda ultrapassar dez. `x_2_numeros.txt:175-180`, `x_3_datas.txt:36,74-103`.

**Decisão operacional:** conservar A. A liberação de B depende de demonstrar o impacto vivo inferior ao limite. A lei estabelece essa condição e manda parar quando ela não fecha. Não há fundamento para liberar a próxima construção apenas com o número de um confirmado. `app/docs/LEIS.md:62`, `CLAUDE.md:212-238`.

O grupo (ii) fica excluído da incidência, pois a própria sonda consulta os vetos atuais. A incidência dos vetos no instante de cada renascimento é [nao verificado].

## 2. O que mudou por volta de 29/10

Há uma sequência de curas documentadas compatíveis com a redução observada.

| Data | Mudança encontrada |
|---|---|
| 23/10 | O C2 passou a respeitar o piso de emissão e os protestos cobráveis do cartório. Os comentários registram emissões anteriores abaixo do piso e sobre protestos vetados. `app/chamados/reconciliador.py:1023-1027,1061-1074` |
| 25–26/10 | A reabertura passou a perguntar pela mesma premissa do fechamento e a exigir fato novo depois de decisão administrativa. O comentário registra 338 chamados e 1.257 trocas em sete dias antes da cura. `app/docs/BACKLOG.md:1884`, `app/chamados/models.py:1442-1464,1479-1493` |
| 27/10 | O fechamento sistêmico passou a consultar a premissa compartilhada. `app/docs/BACKLOG.md:1896`, `app/chamados/models.py:810-832` |
| 28–31/10 | O dedup ganhou identificação do sobrevivente e trilha. A escolha pelo C8 foi posteriormente concentrada no próprio gate. `app/docs/BACKLOG.md:933`, `app/chamados/models.py:834-859`, `app/chamados/juizes.py:2486-2489` |
| 29/10 | O-OUTBOX e ORFAS avançaram para o julgamento por evento. O registro informa vigia de 332 para zero e 81 órfãs reabertas. O selo distingue marco regularizado de furo verdadeiro. `app/docs/BACKLOG.md:26-28`, `app/docs/PROMPTS.md:1616`, `app/chamados/tests/test_orfas_pelo_evento.py:1-16` |
| 30/10 | A régua passou a ser consultada diretamente na porta de renascimento automático. `app/docs/BACKLOG.md:1181`, `app/chamados/models.py:1113-1122,1424-1428` |
| 05/11 | O cron `reconciliar_chamados` deixou de executar o reate periódico e passou ao papel de vigia. Emissão e batida continuam podendo chamar o reate. `app/chamados/management/commands/reconciliar_chamados.py:1-15,29`, `app/chamados/reconciliador.py:1961-1968` |

Essas mudanças reduziram caminhos capazes de alimentar o ciclo de fechamento e renascimento. A atribuição da queda específica dos 135 eventos a qualquer uma delas, isoladamente ou em conjunto, permanece [nao verificado].

### A main já protege o caso sequencial de (i)?

**Não. Existe contraexemplo estrutural na main descrita pelo diff x_5.**

1. A chave do C2 identifica `batida_ausente` pelo dia. `app/chamados/reconciliador.py:1033`.
2. `abrir` encontra B encerrado pela mesma chave e tenta renascê-lo pela porta canônica. `app/chamados/models.py:998-1024`.
3. A guarda de irmão vivo usa a identidade do turno pelo `entrada_timestamp`. Sem esse carimbo, devolve `None`. O dia sozinho é insuficiente para aquele juiz. `app/chamados/juizes.py:2457-2464,2492-2526`.
4. O contexto do C2 fornece dia, origem e marcos faltantes, sem exigir `entrada_timestamp`. `app/chamados/reconciliador.py:882,898-907`.
5. O RED sequencial acrescentado pela MSG-0 monta justamente B encerrado e T vivo, com a fixture sem aquele carimbo, e exige recusa antes de `abrir`. `app/chamados/tests/test_emissao_reemite_c2.py:126-134,148-161,194-199`.

O lado main de x_5 não possui a consulta D1 atualmente presente em `app/chamados/reconciliador.py:1124-1137,1151-1152`.

Portanto, há prova estática de que a main ainda admite a classe sequencial. A execução independente desse RED contra a main permanece [nao verificado].

## 3. Os indeterminados depois de 29/10

Somando as linhas INDET posteriores a 29/10:

| Medida | Número |
|---|---:|
| Eventos confirmados de (i) | 1 |
| Eventos indeterminados | **54** |
| Datas de ocorrência dos indeterminados | 30 |
| Soma das contagens diárias de colaboradores indeterminados | 41 |
| Limite superior de colaboradores distintos, incluindo o confirmado | 42 |

Fonte dos números: `x_3_datas.txt:36,74-103`, numerando o anexo a partir da linha `sonda_leitura`.

Há ainda um dado decisivo. A competência 12 possui **18 eventos indeterminados em 12 colaboradores distintos**, todos posteriores a 29/10. `x_2_numeros.txt:122-124`, `x_3_datas.txt:74-103`.

Assim:

- Os 54 indeterminados deixam aberta a possibilidade de superar o corte, inclusive dentro de uma única competência.
- A quantidade efetiva de colaboradores distintos atingidos pela classe (i) depois de 29/10 permanece [nao verificado].
- A exposição registrada a competência exportada ou com TXT gerado é zero no universo da sonda. `x_2_numeros.txt:173-180`.

**Os indeterminados impedem concluir B pela incidência posterior a 29/10.** `app/docs/LEIS.md:61-62`, `app/docs/CORTES.md:717,724`.

## 4. Contrato da próxima volta — ramo A

O contrato abaixo fecha o comportamento exigido e os portões de aceitação. Uma implementação que satisfaça simultaneamente a concorrência e os dois tetos ainda não está demonstrada. `app/chamados/reconciliador.py:1042-1183`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296`.

### Arquivos da fatia C2

| Arquivo e trecho na c10 | Mudança exigida |
|---|---|
| `app/chamados/reconciliador.py:865-907` | Conservar o contexto com marco nomeado e a indicação de tentativa de lavra. A tentativa continua obrigando reclassificação posterior. |
| `app/chamados/reconciliador.py:1042-1108` | Reutilizar os sete predicados existentes na autorização efetiva. |
| `app/chamados/reconciliador.py:1110-1119` | Conservar a recusa barata anterior à cerca e ao trabalho concorrente. |
| `app/chamados/reconciliador.py:1124-1137` | Conservar integralmente D1, inclusive a outra cobrança que responde ao motivo e a chave forte do catálogo sem FK. |
| `app/chamados/reconciliador.py:1139-1152` | Para emissão ou renascimento, exigir autorização atualizada sob C, inclusive quando B permaneceu encerrado nas duas leituras. |
| `app/chamados/reconciliador.py:1154-1170` | Após tentativa de lavra, reclassificar e revalidar a emissão. Isolar o SQL acrescentado mediante savepoint no caminho pré-travado. |
| `app/chamados/tests/test_emissao_reemite_c2.py:248-587` | Acrescentar os REDs específicos dos dois bloqueios, reutilizando o intercalador existente. |

A autorização deve receber o dono atualizado. `donos_relidos_sob_a_trava` já fornece colaborador com empresa, mas possui memo por aquisição da trava. A atualidade após alterações independentes ou após lavra precisa ser demonstrada. `app/chamados/services/trava_do_colaborador.py:103-145`.

**Limite do desenho:** Empresa e régua possuem escritores que podem alterar o veto independentemente de C. Uma simples troca de condição em `:1148` e `:1167` não certifica estabilidade conjunta dos sete vetos até `abrir`. Essa prova continua exigida antes da aprovação. `app/colaboradores/services/estrutura.py:18-22`, `app/colaboradores/services/vinculo.py:1104-1122`.

### O que fica da entrega original

O aval original está em `app/docs/BACKLOG.md:2693` e `app/docs/PROMPTS.md:2105`.

- Escritor único, eleição C8, dia canônico, envelope por dia, releitura da pendente e rollback da vinculação. `app/ponto/services/justificativa.py:16-180`.
- Delegação pelas portas app e web. `app/api/views.py:1938-1944`, `app/ponto/views.py:1639-1648`.
- Ícones Justificar e formulário com dias de cobrança viva. `app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador_v2.html:82`, `app/templates/ponto/justificativa_form.html:17-53`.
- A porta de apontamento usada pelo cron. `app/ponto/management/commands/processar_alertas_turno.py:409-414`.

### Testes que ficam e que saem [nao verificado]

No ramo A, **nenhum selo D1 sai**.

| Selos preservados | Onde |
|---|---|
| Quatro testes originais do piso e costura no vivo | `app/chamados/tests/test_emissao_reemite_c2.py:49-103` |
| Cinco REDs sequenciais D1 e quatro controles | `app/chamados/tests/test_emissao_reemite_c2.py:163-247` |
| R1, R2 e R3, incluindo a assimetria do alertador | `app/chamados/tests/test_emissao_reemite_c2.py:402-440` |
| A, B, C, controle de B vivo e RED da lavra | `app/chamados/tests/test_emissao_reemite_c2.py:496-587` |
| Eleição, envelope, virada, formulário, escritor único, disputa concorrente da pendente | `app/ponto/tests/test_envio_justificativa_unico.py:147-483` |
| Dublês e leitores da entrega original | `app/ponto/tests/test_justificativa_entrada_c13.py:19-79`, `app/ponto/tests/test_justificativa_celula_c14.py:47-74`, `app/ponto/tests/test_justificativa_sem_pk_c15.py:83-109`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:113-173` |

### Novos REDs e mutantes

1. **B encerrado nas duas leituras, piso alterado entre elas.** Exigir recusa e zero renascimento registrado. Mutante retira a reaplicação do veto nesse caminho. `app/chamados/reconciliador.py:1143-1149`, `app/chamados/tests/test_emissao_reemite_c2.py:477-494`.

2. **B encerrado nas duas leituras, ausência integral pendente criada no intervalo.** Exigir a mesma recusa pela porta real. Mutante conserva a autorização anterior. `app/ponto/services/ausencia.py:466-478`, `app/ponto/turnos.py:2599-2608`.

3. **Tentativa de lavra seguida de B ainda encerrado e veto alterado.** Exigir nova autorização, inclusive no caso de falha da tentativa de lavra. Mutante suprime somente a revalidação posterior. `app/chamados/reconciliador.py:1162-1170`.

4. **Erro SQL real na nova releitura posterior à lavra, com C previamente adquirida.** O erro chega ao tratador do reate, mas a transação da batida permite continuar consultando e gravando, com a aprovação preservada. Mutante retira somente o isolamento. O molde executável usa `SELECT 1/0` e verifica que a conexão não ficou em `INERROR`. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:440-454`, `app/chamados/reconciliador.py:1953-1958`, `app/ponto/services/justificativa.py:362-397`.

Os mutantes anteriores de D1, da trava e da entrega original permanecem no portão. Pela regra mais recente, as voltas intermediárias rodam RED-CERTO e os testes da fatia. Os mutantes são executados na cadeia que abre o opus final. `app/docs/CORTES.md:720`.

### Conta de consultas

Os tetos são independentes e permanecem **224 e 32**. A referência histórica documentada do primeiro é 223 → 224, e a do segundo é 30 + 2 → 32. `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296`.

Custo estático de uma passagem pelo C2:

| Operação | Delta |
|---|---:|
| Dispensar a leitura de protestos na costura viva | −1 |
| Adquirir C antecipadamente quando ainda não adquirida | +1 |
| Reler B depois de adquirir C | +1 |
| Atomic adicional dentro da transação da batida | +2 |
| Reler B após tentativa de lavra | +1 |
| Consultar C8 e, quando necessário, o restante do universo D1 | +1 a +2 |
| Reler colaborador com empresa, sem memo utilizável | +1 |
| Repetir os sete vetos | Variável |

Fontes: `app/chamados/reconciliador.py:1042-1108,1124-1170`, `app/chamados/juizes.py:2467-2483`, `app/chamados/services/trava_do_colaborador.py:103-145`.

**Teto 224:** na costura estável, sem lavra, com C previamente adquirida, a c10 economiza estaticamente uma consulta por passagem. Sem C prévia, o delta líquido desse caminho é +3. O isolamento adicional da próxima volta deve alcançar o caminho de SQL novo sem cobrar indiscriminadamente um par de savepoint da costura estável. O total efetivo da próxima volta permanece [nao verificado]. Selo: `app/ponto/tests/test_selo_chokepoint_escrita.py:501-534`.

**Teto 32:** as consultas e o isolamento novos precisam ficar depois da recusa barata da órfã vetada. O delta pretendido nesse cenário é zero. Selo: `app/ponto/tests/test_selo_chokepoint_escrita.py:404-414`.

A aceitação exige captura efetiva dos dois totais em `registrar_batida`, contador de `on_commit`, REDs pela porta, mutantes no portão final e suíte integral verde. Sem fechar essa conta e a atualidade dos vetos, a volta continua bloqueada. `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354`, `CLAUDE.md:168-175`.

### Contrato exato da redução, caso B venha a fechar

Como a decisão quantitativa sobre a incidência viva permanece aberta, deixo também delimitada a redução prevista em x_1. Ela está completamente identificada no lado removido de x_5.

| Arquivo | Restauração sobre a c10 |
|---|---|
| `app/chamados/reconciliador.py:865-907` | Restaurar `_ctx_c2` sem callback, inclusive a assinatura e a lavra original. |
| `app/chamados/reconciliador.py:976-1183` | Restaurar literalmente o corpo da main de `reemitir_chamado_do_dia`: vetos lineares, consulta original de protestos, cerca, `abrir` com `_ctx_c2` nos defaults. Retirar trava antecipada, D1, gerador de régua, classificação adicional e releitura posterior à lavra. |
| `app/chamados/tests/test_emissao_reemite_c2.py:11-19,104-587` | Restaurar imports anteriores e retirar todo o acréscimo D1, incluindo os testes sequenciais e concorrentes. Conservar os quatro testes anteriores em `:49-103`. |
| `app/chamados/tests/test_e4b_c4v11_memoria.py:69-116` | Restaurar o dublê anterior às adaptações D1, conservando as asserções de `:119-122`. |

O reconciliador voltaria a ser **textualmente idêntico à main representada pelo x_5**, blob `b730fd093`. Identidade independente com a árvore Git da main [nao verificado].

Nenhuma entrega do aval original depende do trecho retirado. As mudanças originais de justificativa, eleição, envelope, formulário e seus respectivos selos permanecem. `app/docs/BACKLOG.md:2693`, `app/docs/PROMPTS.md:2105`, `app/ponto/services/justificativa.py:16-180`.

O delta estático do C2 voltaria a zero em relação à main, inclusive com a restauração da consulta de protestos na costura. A aprovação efetiva dos tetos 224 e 32 ainda exigiria os respectivos selos. `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296,404-414,531-534`.

## 5. Destino dos dois bloqueios de x_4

| Bloqueio | Ramo A escolhido | Se B for autorizado |
|---|---|---|
| 1 — autorização vencida | Continua bloqueando até a revalidação demonstrada sob C e após lavra. `app/chamados/reconciliador.py:1148,1167` | Sai o compromisso concorrente incompleto da c10. A janela original dos vetos volta à forma da main e vira saldo. |
| 2 — nova consulta SQL sem savepoint | Continua bloqueando até o RED de isolamento passar pela transação real da batida. `app/chamados/reconciliador.py:1162-1170` | Desaparece a consulta nova de `:1164` e, com ela, a regressão específica da c10. |

A classe anterior de falha SQL continua identificável nas consultas do contexto, nos vetos e na costura. `app/chamados/reconciliador.py:883-900,1070-1089,1953-1958`, `app/chamados/services/fio.py:1177-1188`.

Pelo ramo A, os dois bloqueios continuam pertencendo ao PRONTO da fatia. Pelo ramo B, os contraexemplos D1 e a autorização original vencida passariam ao saldo, junto da classe transacional preexistente. `CLAUDE.md:163-175`, `app/docs/CORTES.md:717`.

**Linha proposta para o BACKLOG agora**, vinculada a `app/docs/BACKLOG.md:2693`:

> APP-MENSAGENS-MSG-0 — C2-CONCORRENCIA | D1 mantida. Incidencia historica: 37 colabs, 50 colab-dias, 135 renascimentos sobre outra cobranca viva; apos 29/10: 1 confirmado e 54 indeterminados, destes 18 eventos em 12 colabs distintos da comp 12; zero exposicao exportada/TXT. Impacto vivo e minutos [nao verificado]. BLOQUEIA 2: autorizacao vencida e SQL novo sem savepoint. Saldo preexistente: classe de falha SQL no reate. A reducao fica condicionada a estratificacao causal pelo LACO-MEDE-IMPACTO e FOLHA-ESTRATIFICA.

Fontes: `x_2_numeros.txt:119-124,175-180`, `x_3_datas.txt:36,74-103`, `app/docs/CORTES.md:717,724`, `app/chamados/reconciliador.py:1141-1170`.

**Conclusão:** a queda temporal é real no dado fornecido. A eliminação da causa no código em produção não foi demonstrada, a main ainda admite o caso sequencial e os indeterminados impedem certificar o limite inferior a dez. O ramo B, portanto, não está liberado. `app/chamados/juizes.py:2492-2526`, `app/chamados/tests/test_emissao_reemite_c2.py:194-199`, `app/docs/LEIS.md:62`.

## 19/12 06:04 · sessao 3d70d752c17e · - · - · origem=Ronald (tmux)

- `B1 True`: somar `q["desconto"]` para trabalhado recuperado e `q["devido"]` para indenização pela leitura literal nominal. Na pausa fixa parcialmente alcançada, os valores podem divergir. `app/ponto/juiz_batida.py:255-272,285-322,462-479`; `app/docs/LEIS.md:79`.
- `UMA_PONTA False` determinada: somar `q["deficit"]`. A conservação pode conter várias pausas, todas com a mesma flag. Contar `p.minutos_intrajornada_indenizada` uma vez por período, pois o déficit individual fica indeterminado. `app/ponto/juiz_batida.py:225-230,294-322,462-518`; `app/ponto/motor_calculo_v2.py:2143-2153`.
- A composição determinada compartilha a tupla `pausas` com suas decisões filhas. Excluir filhas pelo `id` da decisão. Composição não publica `UMA_PONTA`. `app/ponto/juiz_batida.py:950-971,1083-1099`.
- O tipo efetivo é `contexto_intervalo["vinculo"].tipo_escala_id`, capturado durante o juiz real. A decisão verifica a autoridade da geradora antes de publicar as pausas. `app/escala/models.py:1010`; `app/ponto/motor_calculo_v2.py:2125-2140,2841-2849,2977-2986`; `app/ponto/juiz_batida.py:376-403,559-574,889-899,974-979`.
- A trilha existente é `LogAuditoria`, escrita por `core.observ.evento`. Consultar `modelo="TipoEscala"`, `objeto_id`, `usuario_id` e `valor_depois` explícito para a flag. A trilha específica de declaração financeira continua pendente. A chamada localizada para `TipoEscala` registra folga fixa. `app/core/models.py:285-311`; `app/core/observ.py:94-152`; `app/chamados/services/limbo_folgas.py:95-97`; `app/core/juizes.py:1262-1266`. A presença atual de registros explícitos está [nao verificado].

## 19/12 06:03 · sessao c4ceccf7ebd2 · - · - · origem=Ronald (tmux)

Porta confirmada na árvore.

- A apuração real deve entrar por `recalcular_fechamento_mes`, com `somente_leitura=True`, `lavrar_dias_pagos=False`, `calcular_devido=True` e `propagar_falha=True`. `app/ponto/services/fechamento.py:648-678,1383-1390,1574-1577`.
- Capturar `apurar_por_fatia`, seus resultados e `tipo_escala` efetivamente passado a `motor.calcular_mes`. A composição mantém as identidades dos períodos e o mapa do dia julgado. `app/ponto/services/fechamento.py:167-169,413-443`.
- A alimentação oficial disponibiliza `periodos_com_decisao_intervalo` por dia julgado e conta `sem_dia_da_jornada`. `app/ponto/calculador/alimentacao.py:95-108,355-368`.
- HE paga por dia é a soma de HE50 e HE100 dos períodos normais, acrescida das promoções de folga-feriado retornadas por `dobra_da_folga_feriado(particao[1], resultado.dia_da_jornada)`. A promoção integra o fechamento inclusive em outubro, conforme a partição histórica. `app/ponto/services/fechamento.py:1217-1239`; `app/ponto/services/dia_pago.py:139-158,195-210,253-267`; `app/ponto/calculador/regras.py:385-429`.
- O dono é obtido de `InsumosDoDono.dono(dia)`, alimentado com `cxr=[x["dia"] for x in resultado.dias_cadastro_x_realidade]`. `app/ponto/management/commands/e6_oraculo.py:113-195`.
- As exclusões devem anteceder a apuração, pelas autoridades `empresas_exportadas_no_escopo` e `empresas_com_competencia_guardada`. `app/ponto/services/fechamento.py:1867-1889,1932-1944`.
- Declarar cobertura parcial nos casos de falha, colaboradores oficiais sem retorno completo, ausência de mapa, ausência de dono ou recusa. `app/ponto/services/fechamento.py:505-568,1574-1577`; `app/ponto/calculador/alimentacao.py:95-108`; `app/ponto/management/commands/e6_oraculo.py:182-195`.

Execução da medida e números da sombra [nao verificado].

## 19/12 06:03 · sessao e1f155472e32 · - · - · origem=Ronald (tmux)

## Contrato B, se autorizado pelo corte

- Restaurar integralmente os lados removidos de x_5 em `app/chamados/reconciliador.py:865-907,976-1183`. Retirar callback de lavra, imports novos, gerador da régua, `_vetada`, aquisição antecipada de C, classificação repetida de B, consulta D1 e releitura após lavra. Restaurar vetos lineares, consulta de protestos também na costura viva e `_ctx_c2` diretamente nos `defaults` de `abrir`. Preservar o trecho de `:1184-1219`.
- Restaurar `app/chamados/tests/test_emissao_reemite_c2.py:11-19,105-587` ao lado removido de x_5. Saem os cinco REDs sequenciais D1, quatro controles novos e a classe concorrente inteira, incluindo R1–R3, A/B/C e lavra. Permanecem os quatro testes originais de `:49-103`.
- Reverter exclusivamente as adaptações do dublê em `app/chamados/tests/test_e4b_c4v11_memoria.py:70,86,89,91-92,115-116`. Permanecem as asserções de `:119-122` e os mutantes anteriores de `:8-10`.

O reconciliador restaurado fica integralmente idêntico à versão da main fornecida por x_5, cujo blob anterior é `b730fd093`. Identidade contra checkout Git independente [nao verificado].

Os outros 13 arquivos do diff conservam suas alterações. O aval original exige escritor único, eleição pelo dia, envelope e formulário, conforme `app/docs/BACKLOG.md:2693` e `app/docs/PROMPTS.md:2105`. Nenhum deles exige D1.

Devem permanecer os selos originais do envio único em `app/ponto/tests/test_envio_justificativa_unico.py:147-483` e as adaptações da API, C10, C13, C14 e C15 presentes em x_5. Os REDs e mutantes D1 retirados documentam o saldo. Os mutantes do escopo conservado continuam obrigatórios, executados na cadeia que abre o opus final, conforme `app/docs/CORTES.md:720`.

### Consultas

- **224**, cenário dos três furos vivos que permanecem. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,501-535`.
- **32**, cenário da órfã de intervalo vetada antes da cerca cara. `app/ponto/tests/test_selo_chokepoint_escrita.py:292-296,404-414`.

A reversão integral faz o delta estático do C2 contra a main voltar a zero nos dois cenários. A passagem efetiva pelos tetos e a contagem de `on_commit` permanecem critérios independentes, conforme `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354`. Execução após redução [nao verificado].

### Bloqueios

- Autorização vencida. Desaparece a promessa introduzida pela c10 de que somente a leitura sob C autoriza escrita. A lacuna temporal permanece igual à main e integra o saldo.
- SQL fora do savepoint. Desaparece a consulta nova de `app/chamados/reconciliador.py:1164`. A classe de falha já existente permanece igual à main, demonstrada pelo precedente de `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:440-454`.

Ambos os resultados decorrem da reversão de x_5.

## Se o ramo A prevalecer

Exigir autorização atualizada nos ramos terminais antes e após lavra em `app/chamados/reconciliador.py:1042-1170`, usando os sete predicados existentes e a releitura canônica do dono em `app/chamados/services/trava_do_colaborador.py:103-145`. Exigir isolamento da releitura pós-lavra no ramo previamente travado, com RED de falha SQL real reproduzindo `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:440-454`.

A c10 economiza um SELECT de protestos na costura. Quando C ainda está livre, acrescenta a trava, releitura de B e duas operações de savepoint, delta líquido de três operações. Quando já está travado, a costura sem lavra economiza um SELECT. A lavra acrescenta releitura de B e eventualmente consultas D1 e vetos. `app/chamados/reconciliador.py:1070-1074,1121-1170`.

A revalidação dos sete vetos acrescenta custo variável. O isolamento adicional custa duas operações no sucesso. Uma solução que garanta os tetos e estabilidade diante dos escritores independentes de C, em `app/colaboradores/services/estrutura.py:18-22` e `app/colaboradores/services/vinculo.py:1104-1122`, permanece [nao verificado].

## Medida e lei posterior relevante

`app/docs/CORTES.md:724` determina estratificação causal para toda abertura, laço e BO. O exemplo da FOLHA distingue 161 colaboradores históricos de quatro na competência atual, mas a cláusula geral exige filtro causal testado. A data isolada da ocorrência não certifica essa estratificação.

Em x_3, após 29/10 há **54 eventos INDET**, em 30 datas, com soma diária de 41 colaboradores. O número de pessoas distintas no período está [nao verificado]. Incluindo o evento confirmado de 17/11, o limite superior observável é 55 eventos e 42 pessoas, sem prova de que os indeterminados pertençam à classe (i).

## 19/12 06:03 · sessao bd76c69cbb52 · - · - · origem=Ronald (tmux)

- Medida 1 usa uma única pausa de duração B1 por decisão determinada. Uma composição com desconto escalar e mais de uma parcela é recusada. `app/ponto/juiz_batida.py:827-835,1056-1058`.
- Bordas simples em `p.efetivo_entrada`, `p.efetivo_saida` e `p.saida_da_base_da_he or p.efetivo_saida`. Bordas compostas em `d["efetivo_entrada"]`, `d["efetivo_saida"]`, `d["saida_base_he"]`. Normalizar as três com `localizar`. `app/ponto/motor_calculo_v2.py:73-79,242-255,2023-2028`; `app/ponto/juiz_batida.py:244-252,1097-1099`.
- Capacidade noturna de base e cauda calculada por `minutos_noturnos_dos_intervalos`, usando o envelope integral e `d["regua_noturna"][0]`. Noturno bruto publicado calculado por `minutos_noturnos`. `app/ponto/motor_calculo_v2.py:82,121,162-196`; `app/ponto/juiz_batida.py:244-252,1113-1114,1134`.
- A consome DB, NB, DC, NC. B consome DB, DC, NB, NC. Comparar descontos totais publicados e somar deltas líquidos por dia. A incompatibilidade é avaliada pelas desigualdades de x1, independentemente da divergência A/B. `app/ponto/juiz_batida.py:335-356`; `x_1_leitura_da_lei.md`, seção 4 [nao verificado quanto à linha do anexo].
- Declarar separadamente eventual diferença entre noturno bruto e NB+NC, pois o medidor bruto possui dupla contagem documentada em recortes longos. `app/ponto/motor_calculo_v2.py:151-161`.
- Excluir filhas da contagem pela identidade do dicionário publicado em `parte["decisao"]`. `app/ponto/juiz_batida.py:1083-1099`; `app/ponto/motor_calculo_v2.py:2144,2986-2998`.

Desvio da dieta informado ao agente principal: janela `app/ponto/juiz_batida.py:225-358`, de 134 linhas. Nenhuma execução da medida ou escrita de arquivo.

## 19/12 06:01 · sessao 496d45250cbd · - · - · origem=Ronald (tmux)

**Item 2 — A queda tem mecanismos documentados, mas sua causa específica permanece [nao verificado].**

- 25–26/10, a reabertura passou a consultar a premissa e exigir fato novo após fechamento administrativo. `app/docs/BACKLOG.md:1884`, `app/chamados/models.py:1442-1464,1479-1493`.
- 27/10, o fechamento sistêmico passou a consultar a mesma premissa, interrompendo ciclos por julgamentos divergentes. `app/docs/BACKLOG.md:1896`, `app/chamados/models.py:810-832`.
- 28/10, o dedup ganhou identificação e trilha do sobrevivente. A revisão de 31/10 concentrou no próprio gate a escolha determinística pelo C8. `app/docs/BACKLOG.md:933`, `app/chamados/models.py:834-854`.
- 29/10, O-OUTBOX e ORFAS passaram ao julgamento por evento, com vigia registrado de 332 para zero. `app/docs/BACKLOG.md:26-28,818-820`, `app/chamados/tests/test_orfas_pelo_evento.py:1-16`.
- 30/10, a régua passou a vetar diretamente na porta de renascimento. `app/docs/BACKLOG.md:1181`, `app/chamados/models.py:1113-1122`.
- 05/11, `reconciliar_chamados` deixou de reatar órfãs a cada quinze minutos. Emissão e batida continuam chamando a porta. `app/chamados/management/commands/reconciliar_chamados.py:1-15,29`, `app/chamados/reconciliador.py:1961-1968`.

**A main ainda admite o caso sequencial (i).** O lookup de `abrir` identifica o módulo e dia, conforme x_5 e `app/chamados/reconciliador.py:1033`. O dedup renasce encerrado com premissa viva em `app/chamados/models.py:998-1024`. A guarda posterior de irmão exige o mesmo `entrada_timestamp` e devolve `None` sem ele. `app/chamados/juizes.py:2457-2464,2492-2526`. O contexto C2 não fornece esse timestamp. `app/chamados/reconciliador.py:882,898-907`.

O teste sequencial acrescentado instancia precisamente B resolvido e T vivo, ambos sem `entrada_timestamp`, exigindo recusa antes de `abrir`. `app/chamados/tests/test_emissao_reemite_c2.py:126-134,148-161,194-199`. O lado main de x_5 não contém o predicado D1 que atende essa asserção. Resultado executado do RED [nao verificado].

A redução temporal dos eventos é compatível com as curas documentadas, mas o material não atribui cada evento a um escritor, nem prova a supressão da classe sequencial em produção. [nao verificado]

## 19/12 06:01 · sessao e15da84b3cca · - · - · origem=Ronald (tmux)

**Lei viva.** `app/docs/CORTES.md:717` exige medida por competência de colaboradores e minutos, pela função real, e redução abaixo de dez colaboradores sem dinheiro exportado errado. `CLAUDE.md:233-238` estabelece o mesmo limite. Nenhum dos dois determina expressamente uma janela histórica ou uma data de início da incidência atual.

Há precedente relevante em `app/docs/CORTES.md:724`: encerrou a FOLHA-ONLINE com 161 colaboradores na competência 10, zero na 11 e quatro na 12, porque “o problema vivo acabou e o que sobra e historia”. A regra geral desse mesmo corte exige estratificação pela causa, com falsos positivos e negativos zerados. O encerramento da FOLHA é específico daquela obra.

**Resultado para MSG-0.** O ramo A satisfaz o número histórico de 37 colaboradores, conforme x_2. O ramo B não tem condição demonstrada para o impacto atual. A lei favorece investigar o problema vivo, mas definir 29/10 como início da janela relevante exige demonstração causal. Diante da condição ambígua, valem `app/docs/LEIS.md:61-62`, `CLAUDE.md:167,199-203,212-228`. Não há base para declarar B definitivamente pela lei.

**Indeterminados.** Após 29/10, x_3 contém 54 eventos INDET em 30 datas de ocorrência, com soma de 41 contagens diárias de colaboradores. O número distinto permanece [nao verificado]. Os 18 eventos INDET da competência 12, associados a 12 colaboradores distintos em x_2, são posteriores a 29/10. Portanto, só nessa competência existem candidatos suficientes para ultrapassar o corte, caso se confirmem como incidência. Um caso confirmado permanece em 17/11. Incidência efetiva atual entre os indeterminados [nao verificado].

`app/docs/CORTES.md:720` também determina que os mutantes sejam executados na cadeia do opus final, preservando o portão obrigatório. Nas voltas anteriores, RED-CERTO e testes da fatia.

## 19/12 06:00 · sessao e2fdd5ec9864 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 3 | proximo: curar a HE por parcela e resolver os dois conflitos de aval | onde: app/ponto/motor_calculo_v2.py:2992

## 1. BLOQUEIO 1 — HE da parcela recomposta

**CONFIRMADO. A main já calcula os 120 minutos de HE50. A regressão da obra consiste em conservá-los depois de reduzir a base de cálculo para 540 minutos.** A diferença contra a main é zero em HE, mas existe excesso de 60 minutos contra a regra recomposta. `app/ponto/motor_calculo_v2.py:2965-2998,3275-3296`; `x_2_producao.patch`, hunk antigo de `Motor12x36.calcular_periodo`.

### Caminho completo

Caso 12x36, dia comum, escala 07h–15h, pausa por duração de 60 minutos, flag falsa, janela desligada. Batidas 07h E, 17h S, 21h E.

O previsto geométrico é 480 minutos. Sem marcos internos, o previsto não subtrai a duração cadastrada. `app/escala/utils.py:2378-2389,2466-2481`.

| Rubrica, em minutos | Main | f11 | Regra recomposta |
|---|---:|---:|---:|
| Trabalhado | 600 | 540 | 540 |
| Base HE | 600 | 540 | 540 |
| Intrajornada indenizada | 60 | 0 | 0 |
| HE50 | 120 | **120** | **60** |
| HE100 | 0 | 0 | 0 |

Fontes da conta histórica e recomposta: `app/ponto/juiz_batida.py:262-272,766-782`; `app/ponto/motor_calculo_v2.py:2054-2084,2990-2998,3282-3296`.

1. O primeiro cálculo conserva a valoração histórica porque a jornada está aberta. `app/ponto/juiz_batida.py:873-877`.
2. O par 07h–17h entra nas parcelas anteriormente pagas, com `creditada=False` e referência financeira de 600 minutos. `app/ponto/motor_calculo_v2.py:2965-2975`.
3. O juiz recompõe a parte fechada e decide desconto de 60 minutos. `app/ponto/juiz_batida.py:1049-1099`.
4. O motor reescreve trabalhado, base, indenização e noturno. A HE anterior permanece. `app/ponto/motor_calculo_v2.py:2990-2998`.
5. As propriedades mensais somam a HE dos períodos. O fechamento entrega esses períodos à lavra, que soma os mesmos 120 minutos. `app/ponto/motor_calculo_v2.py:346-364`; `app/ponto/services/fechamento.py:1215-1221,1454-1505`; `app/ponto/services/dia_pago.py:202-208`.
6. O oráculo copia os campos de HE da composição. A concordância motor/oráculo, nesse caso, admite o mesmo erro. `app/ponto/calculador/alimentacao.py:728-741`; `app/ponto/services/fechamento.py:1514-1544`.

Pagamento efetivo em produção e execução do contraexemplo [nao verificado].

### Menor cura na origem

**DECIDIDO PELA LEI L-007/L-095 e pelo aval R1 de x_4 — reapurar a HE da própria parcela cuja base foi substituída.** `app/docs/LEIS.md:65,115`; `app/docs/CORTES.md:699`; `x_4_aval_0015.txt:2`.

- Extrair o cálculo de HE que já existe em `Motor12x36.calcular_periodo`, mantendo sua fórmula em um único sítio acessível ao `MotorBase`. `app/ponto/motor_calculo_v2.py:3231-3298`.
- Reutilizar esse cálculo depois da recomposição, exclusivamente para parcelas anteriormente pagas da família que apura HE por par. `app/ponto/motor_calculo_v2.py:2990-2998`.
- Reutilizar `_limite_com_suprimido`, `_escrever_dobra_do_dia` e `_aplicar_he_noturna`. A reescrita precisa substituir os valores anteriores, inclusive os splits que passaram a zero. `app/ponto/motor_calculo_v2.py:2030-2084,1147-1167`.
- Preservar a chamada do Plantão ao método do 12x36 e a reapuração própria do Comercial. `app/ponto/motor_calculo_v2.py:3927-3930,3715-3812`.

O cálculo integral de `calcular_periodo` repetiria a janela e o juízo da pausa. A extração do bloco existente permite reutilizar a mesma aritmética com a pausa já decidida. `app/ponto/motor_calculo_v2.py:3205-3298`.

A HE por jornada e a incorporação da HE de créditos temporários continuam fora do recorte. `app/docs/CORTES.md:713,732`; `app/ponto/motor_calculo_v2.py:3002-3014`.

**Classificação:** regressão financeira da obra, com cura determinada pela lei.

---

## 2. BLOQUEIO 2 — precedência da base e do diurno

**CONFIRMADO. O corte escolheu a prioridade da base e do diurno, mas deixou indeterminado o desempate quando essas prioridades disputam os mesmos 60 minutos.** O x_3 formula a opção A como desconto primeiro da base HE, privilegiando o diurno. O x_4 acolhe A com a redação conjunta das duas prioridades. `x_3_brief_f2.md:105-110`, conforme transcrição em x_3; `x_4_aval_0015.txt:3`.

### A conta das duas leituras

Turno 22h–05h, saída real 06h, duração cadastrada 60, janela ativa, saída sem autorização, noturno estrito, flag falsa. Previsto geométrico de 420 minutos. `app/escala/utils.py:2378-2389,2430-2480`; `app/ponto/motor_calculo_v2.py:1936-1984`.

| Minutos | Main | f11 | A — base primeiro | B — diurno primeiro |
|---|---:|---:|---:|---:|
| Trabalhado | 480 | 420 | 420 | 420 |
| Base HE | 420 | 360 | 360 | 420 |
| Cauda líquida | 60 | 60 | 60 | 0 |
| Desconto da base | 0 | 60 | 60 | 0 |
| Desconto noturno | 0 | 0 | 60 | 0 |
| Noturno de relógio | 420 | **420** | **360** | **420** |
| HE paga | 0 | 0 | 0 | 0 |
| Indenização | 60 | 0 | 0 | 0 |

Fontes: `app/ponto/juiz_batida.py:262-272,759-782`; `app/ponto/motor_calculo_v2.py:3219-3226,3282-3296`; `x_2_producao.patch`, hunk antigo do cálculo 12x36. Execução [nao verificado].

A f11 aplica `desconto_base=min(60,420)` e `desconto_noturno=max(0,60-(480-420))`. Isso produz 360 minutos de base inteiramente noturna, 60 de cauda inteiramente diurna e 420 de noturno líquido. Os três valores são incompatíveis entre si. As guardas conferem os totais marginais do envelope. `app/ponto/juiz_batida.py:270-272,337-356`.

Com a hora reduzida afastada, a diferença entre A e B vale 60 minutos legais de adicional noturno. Com fator 8/7, vale 68,571429 minutos legais, respectivamente 411,428571 e 480 minutos legais. `app/ponto/motor_calculo_v2.py:46,1120-1122`.

### A cauda sem autorização

Os 60 minutos da cauda entram no trabalhado pela emenda da L-097, mas ficam fora da base de HE. A pendência administrativa considera a batida em relação ao marco. Nas duas leituras acima, a pendência geométrica continua sendo de 60 minutos, ainda que a opção B consuma toda a cauda no desconto escalar. `app/docs/LEIS.md:117`; `app/ponto/motor_calculo_v2.py:1936-1984`; `app/ponto/janela_he.py:234-310`; `app/folha/porta_export.py:155-243`.

Pagamento da cauda como HE sem autorização, zero neste caso. `app/ponto/motor_calculo_v2.py:3282-3296`.

### Lei viva consultada

| Candidata | Alcance da resposta |
|---|---|
| L-032 | Fixa o desconto total da pausa. Falta sua distribuição entre base e cauda. `app/docs/LEIS.md:82`. |
| L-035/L-036 | Fixam a régua noturna e a conversão. Falta localizar o desconto escalar. `app/docs/LEIS.md:85-86`. |
| L-097 | Classifica a cauda e a HE pendente. Falta a precedência entre base noturna e cauda diurna. `app/docs/LEIS.md:117`. |
| L-093 | Trata o teto e a proporção da pontualidade. `app/docs/LEIS.md:113`. |
| RAMO2-B-C2 | Responde à pausa de localização conhecida. `app/docs/PROMPTS.md:3071`. |
| INTERVALO-TURNO-CURTO | Resolve quando a duração incide, acima de quatro horas. `app/docs/CORTES.md:719`. |
| «Noturno como na base» | Remete à base sem ordenar as duas prioridades. `app/docs/PROMPTS.md:3718`. |
| x_3 e x_4 | A redação de x_3 favorece a leitura base primeiro. A escolha de A em x_4 mantém juntas as duas prioridades, sem explicitar seu desempate. `x_3_brief_f2.md:105-110`; `x_4_aval_0015.txt:3`. |

A opção de **rateio proporcional** do x_3 já foi decidida e descartada pelo x_4. Os 103.041,6 minutos de diferença de adicional noturno exportável mediam aquela comparação, conforme as fontes transcritas em x_3. `x_1_custo.txt:241,411,572`.

### Pergunta de lei que resta

`lei: INTERVALO-PRE-ASSINALADO-CONTRATO R2-PRECEDENCIA`

Quando a base é noturna e a cauda é diurna:

- **A — base primeiro.** Desconto 60 na base noturna. Trabalhado 420, base 360, cauda 60, HE 0, noturno 360.
- **B — diurno primeiro.** Desconto 60 na cauda diurna. Trabalhado 420, base 420, cauda 0, HE 0, noturno 420.

Custo por ocorrência sintética de B frente a A, +60 minutos na base, −60 na cauda líquida e +60 de noturno de relógio. `app/ponto/juiz_batida.py:244-272`; `app/ponto/motor_calculo_v2.py:3282-3296`.

Custo agregado desse desempate [nao verificado].

**Classificação:** regressão da distribuição produzida pela obra, com lacuna quantitativa de precedência. Aplica-se a PARADA 3. `CLAUDE.md:193-203`.

---

## 3. BLOQUEIO 3 — flag `intervalo_indenizavel`

**O descumprimento literal da flag é anterior à obra. O B1 da f11 criou, porém, um efeito financeiro novo nos dias de flag verdadeira. Há uma incompatibilidade entre o adiamento registrado e a condição literal reafirmada por x_4.** `app/docs/LEIS.md:79`; `app/ponto/motor_calculo_v2.py:933-938`; `app/ponto/juiz_batida.py:255-272,316-318`; `x_4_aval_0015.txt:4`; `x_5_aval_motor.txt:1`.

### História que governa a decisão

| Registro | Decisão |
|---|---|
| L-031 | Flag verdadeira indeniza o suprimido. Flag falsa pré-assinala, com pergunta pela batida faltante. `app/docs/LEIS.md:79`. |
| E3 metade, 26/09 | Adia expressamente o leitor financeiro da flag até existir cadastro declarado por escala, com trilha. `app/docs/PROMPTS.md:38`; `app/docs/BACKLOG.md:1538`. |
| V2, 24/11 | B1 deduz o cadastrado e zera a intra, sem cadastro novo. B2 conserva o tratamento anterior. `app/docs/PROMPTS.md:2901`; `app/docs/BACKLOG.md:2903`. |
| 03/12 | Reafirma L-031 para os 568 dias do contraste5 e atribui a obra à INTERVALO. `app/docs/PROMPTS.md:3419`. |
| 10/12 | Invariante (c) do comboio exige a flag. O complemento acrescenta a indenização da pausa batida a menor independentemente dela. `app/docs/PROMPTS.md:3700,3703-3704`; `x_5_aval_motor.txt:1`. |
| 11/12 | Há registro explícito de «flag adiada» no aval 0105, posteriormente substituído inteiro pelo 0115. `app/docs/PROMPTS.md:3717-3718`. |
| 19/12 | x_4 reafirma as quatro invariantes do aval de 10/12. `x_4_aval_0015.txt:4`. |

A condição cadastral anterior continua documentada no próprio motor: 53 cadastros fixos False, 27 por duração True, zero trilha e exposição histórica de 198 vigilantes. `app/ponto/motor_calculo_v2.py:933-938`.

O ato exigido para tornar essas flags declarações financeiras confiáveis, ou sua dispensa literal, está [nao verificado].

### Quadro completo em minutos

Controle diurno fechado de 720 minutos, nominal 60, dia comum, janela desligada. As células abaixo representam **trabalhado / desconto / indenização**. Para a pausa fixa, previsto líquido de 660 minutos. Para duração sem marcos, o previsto geométrico pode ser 720. Nos exemplos tabelados, a HE paga é zero, considerada a regra vigente do 12x36. `app/escala/utils.py:2378-2389`; `app/ponto/motor_calculo_v2.py:2054-2084,3282-3296`.

| Cadastro | Estado | Flag | L-031 literal, com flag ativa | f11 | Main |
|---|---|---|---|---|---|
| Fixo | Não batida | F | 660/60/0 | 660/60/0 | 720/0/60 |
| Fixo | Não batida | T | 720/0/60¹ | 660/60/0 | 720/0/60 |
| Duração | Não batida | F | 660/60/0 | 660/60/0 | 720/0/60 |
| Duração | Não batida | T | 720/0/60¹ | 660/60/0 | 720/0/60 |
| Fixo | Batida 58 | F/T | 662/58/2 | 662/58/2 | 662/58/0 |
| Duração | Batida 58 | F/T | 662/58/2 | 662/58/2 | 662/58/0 |
| Fixo | Batida 20 | F/T | 700/20/40 | 700/20/40 | 700/20/40 |
| Duração | Batida 20 | F/T | 700/20/40 | 700/20/40 | 700/20/40 |
| Fixo | Uma ponta, sem validação | F | 660/60/0² | 720/0/60 | 720/0/60 |
| Fixo | Uma ponta, sem validação | T | 720/0/60¹ | 720/0/60 | 720/0/60 |
| Duração | Uma ponta | F | Depende do papel julgado | Sem classe `UMA_PONTA` | Depende do par julgado |
| Duração | Uma ponta | T | Depende do papel julgado | Sem classe `UMA_PONTA` | Depende do par julgado |

Fontes: `app/docs/LEIS.md:79-83`; `app/docs/BACKLOG.md:1507,1516`; `app/ponto/juiz_batida.py:255-322,479-518,766-782,803-856`; `app/ponto/motor_calculo_v2.py:69,744-777,3282-3296`; hunks históricos de `x_2_producao.patch`. Execução [nao verificado].

¹ A política histórica considera trabalhado o intervalo suprimido e o indeniza. Essa leitura é sustentada pelo O49 e pela regra do limite HE. A L-032, que dispõe sobre pré-assinalação, tem redação geral de que o cadastrado sempre sai. A combinação 660/60/60 carece de decisão explícita para o B1 True. `app/docs/LEIS.md:79,82`; `app/docs/BACKLOG.md:1507,1516`; `app/ponto/motor_calculo_v2.py:2054-2084`.

² A leitura aplica a L-031 à inexistência de par de pausa apurável. O V2 conserva B2 e o aval posterior menciona o corte do miolo. Se houver validação sem par apurável, o juiz atual conserva a valoração histórica. `app/docs/PROMPTS.md:2901,3718`; `app/ponto/juiz_batida.py:481-501,1131-1132`.

Uma ponta no modo duração pode resultar em recusa por evidência interna sem papel resolvido. O caminho geométrico produz B1, BATIDA ou ABAIXO_PISO. Os minutos dependem dos pares efetivamente reconhecidos. `app/ponto/juiz_batida.py:820-856`.

### Demais fronteiras da L-031 e da L-032

- **60/50:** trabalhado 670, desconto 50, indenização 10 pela lei e pela f11 determinada. A main zera a indenização pela tolerância histórica. Ambas as flags. `app/docs/LEIS.md:80`; `app/ponto/juiz_batida.py:303-322,771-782`.
- **30/20 com ajuste comprovado:** a lei manda indenizar 10. A f11 pode devolver `MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO` para jornada cadastrada superior a 360 minutos. Nesse ramo, conserva o mínimo histórico de 60, com indenização 40, ou o perfil de 30, com indenização zero pela tolerância. A prova cadastral do ajuste é indispensável para exigir o RED de 10 minutos. `app/docs/LEIS.md:80`; `app/ponto/juiz_batida.py:235-240,275-283,303-310,771-782`; `app/ponto/tests/test_intervalo_nucleo_f2.py:295-299`.
- **Duas marcas de dois minutos:** a f11 entrega 720 trabalhados e 60 indenizados, gozo reconhecido zero. Na main, a ata fixa podia admitir 718/2/58, enquanto a geometria por duração respeitava o piso. `app/docs/PROMPTS.md:3718`; `app/ponto/turnos.py:482,527-529`; `app/ponto/juiz_batida.py:505-514`; `app/ponto/motor_calculo_v2.py:744-777,2242-2245`.
- **Uma ponta, base 355:** a conservação atual entrega 355 trabalhados e zero indenizado. `app/ponto/tests/test_intervalo_reducao_f9.py:96-107`.
- **Duração, dia interrompido até 240 minutos:** presença integral, desconto e indenização zero. `app/docs/CORTES.md:719`; `app/ponto/juiz_batida.py:262-264`; `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:178`.
- **Pausa fixa parcialmente alcançada:** descontar a interseção efetiva. `app/docs/PROMPTS.md:3990`; `app/ponto/juiz_batida.py:285-322`.

A flag também pode influenciar indiretamente a conservação de cadastro sublegal, pela validação do piso chamada por `_devido_intervalo`. Portanto, mesmo nas classes conservadas, a independência financeira integral da flag exige conferência. `app/ponto/juiz_batida.py:275-283`; `app/escala/models.py:594-607`.

### L-131

No exemplo legal dos blocos 08h–12h, 12h15–14h e 14h15–16h30, o trabalhado é 240/105/135, totalizando 480. O devido é 60 e o gozado 30. A indenização deve ser **0/0/30**. `app/docs/LEIS.md:154`.

O destino após o último vão reconhecido já tem representação na composição. O caso de último gozo interno a período fundido continua sujeito à ressalva analisada em x_3, seção 3. `app/ponto/juiz_batida.py:1059-1085`; `x_4_censo.txt:1,38`, conforme citado em x_3, censo original [nao verificado].

### Veredito e decisão restante

| Achado | Classificação |
|---|---|
| B1 False sem indenização | Cura sustentada pela L-031 e pelo V2. `app/docs/LEIS.md:79`; `app/docs/BACKLOG.md:2903`. |
| B1 True passa de 60 indenizados para zero | Efeito financeiro novo da obra, incompatível com a leitura literal ativa de L-031 e com x_5. `app/ponto/juiz_batida.py:255-272`; `x_5_aval_motor.txt:1`. |
| UMA_PONTA False conserva indenização | Comportamento histórico conservado. A obrigação literal da flag permanece descumprida. `app/ponto/juiz_batida.py:313-318,778-782`. |
| BATIDA a menor com déficit exato | Regra nova expressamente decidida, para ambas as flags. `app/docs/LEIS.md:80`. |

**O bloqueio literal do verificador é procedente.** A decisão financeira da flag em si está escrita. A pendência é a condição para sua ativação e a compatibilidade do B1 com o adiamento já registrado. `app/docs/LEIS.md:79`; `app/docs/PROMPTS.md:38,3700,3717-3718`; `x_4_aval_0015.txt:4`.

`lei: INTERVALO-PRE-ASSINALADO-CONTRATO FLAG-ADIADA-X-B1`

- **A — ratificar o adiamento e o V2.** B1 continua 660/60/0 para ambas as flags. Uma ponta conserva 720/0/60 no exemplo histórico. Delta zero frente à f11 nesses casos.
- **B — ratificar a aplicação literal da flag sobre o cadastro vigente.** B1 True passa a 720/0/60, com +60 trabalhados e +60 indenizados frente à f11. Uma ponta fixa False, tratada como pausa não batida, passa a 660/60/0, com −60 trabalhados e −60 indenizados.

Fontes das duas alternativas: `app/docs/LEIS.md:79-82`; `app/docs/BACKLOG.md:2903`; `app/docs/PROMPTS.md:38,3700,3718`; `app/ponto/motor_calculo_v2.py:933-938`.

A alternativa B exige resposta expressa sobre a condição de cadastro com trilha. Ativar as flags históricas indiscriminadamente contraria o adiamento documentado. `app/docs/PROMPTS.md:38,1153`; `app/ponto/motor_calculo_v2.py:933-938`.

---

## 4. Universo exato para a sombra

### Porta comum aos três bloqueios

Usar a alimentação de `diff_calculador` com `--periodos-do-fechamento --pares-da-autoridade --intervalos-f5`, capturando os resultados da apuração real e os objetos publicados por `insumos_do_calculador`. `app/ponto/management/commands/diff_calculador.py:50-61,132-171,301-328,431-440`.

A chave de contagem é `(competência, empresa, colaborador, dia_do_juiz)`, com dia obtido de `resultado.dia_da_jornada[id(periodo)]`. Contar colaboradores distintos e dias distintos. `app/ponto/calculador/alimentacao.py:95-108`.

A identificação do dono usa `InsumosDoDono.dono(dia)`. Erros, ausência de mapa e recusas precisam permanecer declarados. `app/ponto/management/commands/e6_oraculo.py:182-195`; `app/ponto/management/commands/diff_calculador.py:161-169,440-467`.

### Bloqueio 1

Predicado de entrada, aplicado ao portador aberto: [nao verificado]

```python
p.turno_aberto
and d.get("composicao_aberta")
and not d["conservar_main"]
```

Para cada `parte` em `d["parcelas"]`, selecionar `not parte["creditada"]`. Localizar o período fechado pelo par `(entrada, saida)` e pelo dia julgado. `app/ponto/motor_calculo_v2.py:2965-2998`.

A exposição financeira ocorre quando o trabalhado, a base ou o déficit recomposto difere de `parte["referencia"]`. A incidência exata da HE obsoleta exige comparar o vetor publicado da f11 com a resposta da mesma rotina HE reaplicada na f12: [nao verificado]

```text
minutos_extra
minutos_extra_50
minutos_extra_100
minutos_extra_100_feriado
minutos_extra_50_noturna
minutos_extra_100_noturna
hora_extra_100
```

A referência da parcela publica trabalhado, base, déficit, desconto, fora e noturno. Ela não contém a HE de referência. A projeção textual existente agrega por dia. A comparação exata deve usar os períodos reais de ambas as versões. `app/ponto/motor_calculo_v2.py:2966-2975,3282-3296`; `app/ponto/management/commands/diff_calculador.py:539-570`.

### Bloqueio 2

Selecionar as decisões determinadas com alguma pausa:

```python
not d["conservar_main"]
and any(
    q["modo"] == "duracao"
    and q["estado"] == "B1"
    and q["desconto"] > 0
    for q in d["pausas"]
)
```

Esse é o predicado R2 já usado pela alimentação. `app/ponto/calculador/alimentacao.py:721-728`.

Medir pelo envelope publicado: [nao verificado]

- B e C, minutos brutos da base e da cauda.
- NB e NC, seus minutos noturnos brutos, usando `minutos_noturnos` e `minutos_noturnos_dos_intervalos`, com a `regua_noturna` da decisão.
- DB = B − NB e DC = C − NC.
- D, X, Y = `desconto`, `desconto_base`, `desconto_noturno`.

`app/ponto/juiz_batida.py:244-252,348-350,1099`.

A f11 apresenta desconto sem distribuição possível quando:

```text
Y < max(0, X-DB) + max(0, D-X-DC) - 1e-7

ou

Y > min(X, NB) + min(D-X, NC) + 1e-7
```

A desigualdade verifica se os descontos publicados cabem simultaneamente nas quatro interseções. Trata-se da conferência aritmética da resposta já julgada, com a mesma tolerância das guardas existen

[truncado em 20000 de 31973 caracteres]

## 19/12 05:57 · sessao 4444c839d7e0 · - · - · origem=Ronald (tmux)

**Bloqueio 3: descumprimento literal anterior à obra, com efeito financeiro novo no B1.** A ativação da flag histórica foi expressamente adiada até existir cadastro declarado por escala, com trilha. A f11 preserva esse adiamento em `UMA_PONTA`, mas altera o B1 inclusive quando a flag é verdadeira. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:38,1153,3717`, `app/docs/BACKLOG.md:444-448,1538,2903`, `app/core/juizes.py:1262-1266`, `app/ponto/motor_calculo_v2.py:933-938`.

A reafirmação de L-031 em 03/12 e a invariante do aval x_5, reiterada por x_4, exigem observar a flag na pausa não batida. O contrato V2 manda descontar o cadastro e zerar a indenização de B1. Falta decisão explícita conciliando esse B1 com a flag verdadeira enquanto a condição cadastral permanece pendente. `app/docs/PROMPTS.md:2901,3419,3700,3703-3704`, `app/docs/BACKLOG.md:2903`.

### Quadro em minutos

Exemplo 12x36 diurno de 720 minutos, previsto líquido 660, pausa nominal 60, sem janela ou feriado. Triplas `(trabalhado, desconto, indenização)`. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:27-91,167-198`.

| Caso | Flag | L-031 literal | f11 | Main |
|---|---|---|---|---|
| B1 fixa | F | 660/60/0 | 660/60/0 | 720/0/60 |
| B1 fixa | T | 720/0/60* | 660/60/0 | 720/0/60 |
| B1 duração | F | 660/60/0 | 660/60/0 | 720/0/60 |
| B1 duração | T | 720/0/60* | 660/60/0 | 720/0/60 |
| Batida 58, fixa ou duração | F/T | 662/58/2 | 662/58/2 | 662/58/0 |
| Batida 20, fixa ou duração | F/T | 700/20/40 | 700/20/40 | 700/20/40 |
| Uma ponta fixa, sem validação | F | 660/60/0* | 720/0/60 | 720/0/60 |
| Uma ponta fixa, sem validação | T | 720/0/60* | 720/0/60 | 720/0/60 |
| Uma ponta duração | F/T | Depende do par julgado | Não produz `UMA_PONTA` | Depende do par julgado |

Fontes: `app/docs/LEIS.md:79-82`, `app/docs/BACKLOG.md:1507,1516`, `app/ponto/juiz_batida.py:255-322,479-518,758-784,803-856`, `app/ponto/motor_calculo_v2.py:69,744-777,2054-2084,3282-3296`, `x_2_producao.patch` hunks dos métodos históricos comercial e 12x36. Execução [nao verificado].

\* A política histórica registrada preserva os 720 minutos trabalhados quando o intervalo foi suprimido e indeniza 60. A redação geral de L-032 permitiria deduzir 60 e indenizar 60 numa leitura cumulativa, mas a combinação nova exige conciliação com B1 do V2 e o adiamento cadastral. `app/ponto/motor_calculo_v2.py:2054-2084`, `app/docs/LEIS.md:79,82`, `app/docs/BACKLOG.md:1507,2903`.

Para o cadastro ajustado de 30 minutos e gozo de 20, a lei exige 10 minutos. A f11 conserva a main em jornada cadastrada superior a 360 minutos por `MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO`. Sem perfil, o mínimo histórico pode ser 60 e indenizar 40. Com perfil de 30, a tolerância histórica zera os 10. `app/docs/LEIS.md:80`, `app/ponto/juiz_batida.py:235-240,275-283,303-310,771-782,1131-1132`, `app/ponto/tests/test_intervalo_nucleo_f2.py:295-299`.

### Universo da sombra

Usar os períodos reais agrupados em `periodos_com_decisao_intervalo` por dia julgado. Para cada decisão `d` e cada pausa `q`, contar colaboradores distintos e dias distintos por competência, empresa, estado, modo, flag e classe.

- B1 True candidato a divergência: `not d['conservar_main'] and q['estado']=='B1' and q['flag_indenizavel'] is True and q['desconto']>0 and q['deficit']==0`.
- UMA_PONTA False determinada com indenização: `not d['conservar_main'] and q['estado']=='UMA_PONTA' and q['flag_indenizavel'] is False and q['deficit']>0`.
- UMA_PONTA conservada: `d['conservar_main'] and q['estado']=='UMA_PONTA' and p.minutos_intrajornada_indenizada>0`, discriminando ambas as flags.
- BATIDA e ABAIXO_PISO: comparar ambas as flags, `devido`, `desconto`, `deficit` e a classe `MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO`.

A publicação existente fornece o mapa e os períodos, mas o texto de `--intervalos-f5` não inclui toda B1 fixa nem flag nos escalares R2. O censo completo usa a resposta em memória da porta existente. `app/ponto/calculador/alimentacao.py:95-108,705-728`, `app/ponto/management/commands/diff_calculador.py:301-328,542-569`.

O histórico informa 921, 977 e 818 dias R2 com flag verdadeira. Caso todos tenham nominal de 60, preservar a presença devolveria respectivamente 55.260, 58.620 e 49.080 minutos de trabalhado. A restituição exata de indenização por flag e a incidência na f11 estão [nao verificado]. `x_3_leitura_f3.md`, seção 2, referências `x_1_custo.txt:179,349,518`.

### Contrato f12

A cura determinada de B1 e UMA_PONTA depende da resolução da incompatibilidade registrada. Manter a regra inequívoca da pausa batida curta sem tolerância, testar ambas as flags e preservar o piso de duas marcas. Os testes existentes cobrem B1 com flag verdadeira, déficit exato, uma ponta de 355 minutos com indenização zero e dois minutos de pausa com indenização 60. `app/ponto/tests/test_intervalo_nucleo_f2.py:168-172`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:179-198,210-273,461-465`, `app/ponto/tests/test_intervalo_reducao_f9.py:96-107`.

O caso L-131 exige trabalhado de 240/105/135 e indenização de 0/0/30, ou 480 trabalhados e 30 indenizados no dia. O juiz posiciona o déficit após o último vão reconhecido. `app/docs/LEIS.md:154`, `app/ponto/juiz_batida.py:1059-1085`.

Os mutantes devem derrubar a dependência indevida da flag na pausa batida, a tolerância restaurada, a nova indenização em UMA_PONTA de 355 minutos e a duplicação do déficit L-131. A decisão financeira determinada chega ao motor por `_consumir_intervalo`, e os leitores consomem o déficit entregue. `app/ponto/motor_calculo_v2.py:2138-2166`, `app/ponto/calculador/regras.py:866-875`, `app/ponto/services/dia_pago.py:202-211`.

Leitura estática, sem gravação. Contagens atuais, execução dos REDs e dos mutantes [nao verificado].

## 19/12 05:55 · sessao baee23938702 · - · - · origem=Ronald (tmux)

**Bloqueio 2 confirmado. Há uma lacuna de precedência.** A f11 determina separadamente o desconto da base e o desconto noturno, admitindo uma combinação sem distribuição física possível. `app/ponto/juiz_batida.py:262-272,337-356`.

### Respostas em minutos

Turno cadastrado 22h–05h, saída 06h, pausa escalar de 60 minutos, janela ativa, sem autorização, sem prorrogação noturna, flag falsa, dia comum com previsto geométrico de 420 minutos.

| Medida | Main | f11 | Base primeiro | Diurno primeiro |
|---|---:|---:|---:|---:|
| Trabalhado | 480 | 420 | 420 | 420 |
| Base HE | 420 | 360 | 360 | 420 |
| Cauda líquida | 60 | 60 | 60 | 0 |
| HE paga | 0 | 0 | 0 | 0 |
| Noturno relógio | 420 | 420 | 360 | 420 |
| Indenização | 60 | 0 | 0 | 0 |

Fontes: patch x_2, `app/ponto/juiz_batida.py:262-272,759-782`, `app/ponto/motor_calculo_v2.py:1978-1984,3219-3226,3282-3296`, `app/escala/utils.py:2430-2480`. Execução [nao verificado].

Com previsto explicitamente fixado em 360 no teste, a opção base primeiro entrega HE zero e a opção diurno primeiro entrega HE50 de 60, inteiramente noturna. O noturno legal de cada escolha será respectivamente 360/420 com afastamento da redução, ou 411,428571/480 com fator 8/7. `app/ponto/motor_calculo_v2.py:46,1120-1122,3282-3296`.

X_3 §2 descreve A como desconto primeiro da base HE, privilegiando o trecho diurno. X_4 escolhe A e repete as duas prioridades. A primeira leitura tem apoio textual mais direto, mas falta decidir se o privilégio diurno tem alcance dentro da base ou também entre base e cauda. O rateio B do x_3 já foi rejeitado. O impacto de 103.041,6 minutos exportáveis entre A e rateio não mede o desempate atual. X_3 §2 e x_4, dado fornecido.

As candidatas não resolvem esse desempate: L-032 fixa desconto total, L-035/L-036 determinam régua noturna, L-097 classifica a cauda, L-093 trata pontualidade, RAMO2-B-C2 resolve a pausa localizada, INTERVALO-TURNO-CURTO determina incidência acima de quatro horas, e a remissão “noturno como na base” carece da precedência quantitativa. `app/docs/LEIS.md:82,85-86,113,117`, `app/docs/PROMPTS.md:3071,3718`, `app/docs/CORTES.md:719,767`.

Custo sintético do desempate: base primeiro reduz 60 minutos de noturno de relógio, diurno primeiro reduz 60 minutos da cauda líquida. Custo agregado específico [nao verificado].

A cauda sem autorização fica fora da HE paga. A pendência administrativa geométrica continua de 60 minutos nas duas opções porque lê a batida contra o marco, inclusive quando integralmente incluída no envelope efetivo. `app/ponto/motor_calculo_v2.py:1936-1984,3282-3296`, `app/ponto/janela_he.py:234-310`, `app/ponto/services/espelho.py:743-762`, `app/folha/porta_export.py:155-243`.

### Universo exato

Consumir `periodos_com_decisao_intervalo` da alimentação real do fechamento. Candidatos R2 têm decisão determinada, pausa `modo='duracao'`, `estado='B1'`, `desconto>0`. `app/ponto/calculador/alimentacao.py:99-106,721-726`, `app/ponto/management/commands/diff_calculador.py:301,325-328,539-570`.

Sejam B/C os minutos brutos da base/cauda, NB/NC os respectivos noturnos brutos e DB/DC os diurnos. Medir pelo carimbo `efetivo_entrada`, `efetivo_saida`, `saida_da_base_da_he` e régua `regua_noturna`, usando `minutos_noturnos` e `minutos_noturnos_dos_intervalos` como o próprio juiz. Em composição, ler o envelope publicado na decisão. `app/ponto/juiz_batida.py:244-252,348-350,1098-1101`.

Para D = `desconto`, X = `desconto_base`, Y = `desconto_noturno`, o predicado de inconsistência é:

- `Y < max(0,X-DB)+max(0,D-X-DC)-1e-7`, ou
- `Y > min(X,NB)+min(D-X,NC)+1e-7`.

As duas desigualdades testam a existência de uma distribuição nas quatro interseções. Aplicam a tolerância das guardas atuais. `app/ponto/juiz_batida.py:337-356`.

Contar conjuntos de colaborador/dia julgado por competência e empresa, deduplicando o envelope composto. A saída textual atual só publica os escalares D/X/Y e o booleano de base integral noturna, logo exige acesso ao resultado real em memória. `app/ponto/management/commands/diff_calculador.py:539-570`. O censo marginal de x_3 registra 77/971, 84/1.026 e 86/856 colaboradores/dias R2, respectivamente. A incidência do conflito específico [nao verificado].

### Contrato da f12, condicionado à decisão da precedência

- Origem em `_valorar_duracao_b1` e `_concluir_intervalo`. Distribuição coerente nos quatro trechos, sem inventar segmentos. `app/ponto/juiz_batida.py:262-272,326-356`.
- Consumidores existentes: `_consumir_intervalo`, `_escrever_noturnas`, `_gravar_base_da_he`, `_aplicar_he_noturna`, oráculo e releitura. `app/ponto/motor_calculo_v2.py:2120-2164,1124-1162,2023-2029`, `app/ponto/calculador/regras.py:945-969`, `app/ponto/calculador/periodo.py:796-808`.
- RED com a geometria 22h–05h, saída 06h, nominal 60 e previsto 420. Exigir os valores da tabela, descontos coerentes, segmentos vazios e acordo com lavra. Controle com previsto 360 para morder a classificação de HE e HE noturna. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:129-158`, `app/ponto/tests/test_intervalo_reducao_f9.py:55-78`.
- Mutantes: restaurar os dois descontos independentes atuais e inverter a precedência decidida. Preservar dia curto, pausa localizada, jornada inteiramente noturna, mista, base insuficiente e ponta autorizada. `app/ponto/juiz_batida.py:262-272`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:129-180`.

Nenhum arquivo escrito. Registro uma releitura incidental das linhas 352–356 do juiz ao completar seu retorno. Execução, mutantes e censo [nao verificado].

## 19/12 05:55 · sessao cf0d3a89946f · - · - · origem=Ronald (tmux)

**Bloqueio 1 confirmado.** A main já apura 120 minutos de HE50 para o caso indicado. A regressão da f11 é conservar esses minutos após reduzir a base da parcela. A diferença de HE contra a main é zero, enquanto a diferença contra a regra recomposta é de 60 minutos. `app/ponto/motor_calculo_v2.py:2965-2998,3275-3296`; anexo x_2, hunks antigos de `calcular_periodo` e crédito aberto.

| 12x36, 07h E / 17h S / 21h E, duração 60 | Main | f11 | f12 pela R1 |
|---|---:|---:|---:|
| Trabalhado e base | 600 | 540 | 540 |
| Indenização | 60 | 0 | 0 |
| HE50 | 120 | 120 | 60 |

Previsto geométrico 480, declaração descontada no previsto zero, flag False, janela desligada, dia não feriado. O previsto ignora duração sem marcos e o limite devolve apenas a pausa efetivamente subtraída do previsto. `app/escala/utils.py:2378-2389,2466-2481`; `app/ponto/motor_calculo_v2.py:2055-2084`. Execução [nao verificado].

**Cura:** mover literalmente o cálculo existente da HE12x36 para uma rotina reutilizável no MotorBase, mantendo os leitores e a fórmula de `calcular_periodo`. Reutilizá-la após a recomposição apenas nas parcelas previamente pagas. Zerar antes todos os valores de HE, seus subconjuntos e `hora_extra_100`, pois o split só atribui valores positivos. MotorPlantao reutiliza o método da classe irmã, motivo pelo qual a rotina precisa estar acessível na base. Comercial já recalcula o dia no próprio override. `app/ponto/motor_calculo_v2.py:3231-3298,2990-2998,1147-1167,3927-3930,3715-3812`.

A R1 está resolvida pelo aval x_4 e pelo corte `app/docs/CORTES.md:699`. HE por jornada no 12x36 permanece fora do recorte `app/docs/CORTES.md:713,732`; `app/docs/BACKLOG.md:2903`.

**Lavra:** as propriedades mensais somam os campos dos períodos, o fechamento chama a lavra única com o mapa do dia e o oráculo copia os mesmos campos de HE da composição. `app/ponto/motor_calculo_v2.py:346-364`; `app/ponto/services/fechamento.py:1215-1221,1454-1505,1514-1544`; `app/ponto/services/dia_pago.py:202-209,356-395`; `app/ponto/calculador/alimentacao.py:728-741`. Pagamento em produção [nao verificado].

**Universo:** composição aberta determinada, parcela `creditada=False` e alteração de base ou déficit em relação a `referencia`. Para identificar divergência financeira exata, comparar o vetor completo de HE da parcela f11 com a resposta da própria rotina reaplicada nos mesmos insumos da f12. A referência publicada não carrega HE anterior e o DIFF existente publica agregados por dia. Deduplicar por colaborador e dia do juiz, por competência e empresa. `app/ponto/motor_calculo_v2.py:2965-2975`; `app/ponto/calculador/alimentacao.py:94-108`; `app/ponto/management/commands/diff_calculador.py:132-171,539-570`. Incidência específica [nao verificado].

**REDs:** principal 540/0/60; tolerância 07h–16h05, 485 de base e 0 HE; cruzamento do teto HE50 07h–18h, 600 de base, 120 HE50 e 0 HE100; crédito novo mantém HE zero no 12x36; plantão 1440 conserva 480 normais e 960 HE. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:38-62`; `app/ponto/motor_calculo_v2.py:3282-3296,3002-3014`; `app/ponto/tests/test_intervalo_reducao_f9.py:20`. Mutantes devem omitir revaloração, introduzir HE por jornada/crédito novo, conservar HE100 antiga ou deixar split antigo.

A fixture de duração deve declarar explicitamente `livre=True`, `pausa=None`, `nominal_previsto=0`. O padrão de `rodar` simula 60 minutos subtraídos do previsto inclusive no modo duração, inadequado para esse RED. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:22-27,63-66`.

Leitura estática somente. Houve sobreposição acidental de oito linhas em duas janelas de `dia_pago.py:198-205`. Nenhum arquivo foi criado, editado ou apagado.

## 19/12 05:52 · sessao ce50a148d5d7 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado 2 | proximo: continuar, medir o impacto antes de abrir construtor e aplicar a reducao se abaixo do corte | onde: app/chamados/reconciliador.py:1141

**DECIDIDO PELA LEI — LACO-MEDE-IMPACTO-1712-1530 e ENTRADA-DE-OBRA: decisão condicional, contestável.** O número de colaboradores efetivamente atingidos e o impacto financeiro em produção estão [nao verificado]. O corte determina a saída abaixo de dez colaboradores, sem dinheiro exportado errado. `app/docs/CORTES.md:717`, `CLAUDE.md:212-238`.

## 1. BLOQUEIA 1 — Autorização vencida

A main já possuía a mesma lacuna lógica para B encerrado. Os sete vetos eram consultados antes de `_ctx_c2` e de `abrir`. A c10 acrescentou a aquisição antecipada de C e as releituras, aumentando o trabalho entre a autorização inicial e a abertura. A autorização continua sendo reaplicada somente quando B passa de vivo para encerrado. `x_5_diff_inteiro.patch`, `app/chamados/reconciliador.py:1111-1171`.

Há três níveis de compromisso.

- **Aval original x_6:** escritor único da justificativa, eleição da cobrança pelo dia, envelope e formulário. A proteção concorrente do C2 ficou fora desse pedido literal. `app/docs/BACKLOG.md:2693`, `app/docs/PROMPTS.md:2105`.
- **Contrato posterior x_3:** classificação de B e consulta D1 sob C, inclusive quando a costura se transforma em renascimento. O caso encerrado → encerrado com alteração independente de cadastro ultrapassa a corrida especificamente examinada naquele contrato. `x_3_laco_c9.md`, `app/chamados/reconciliador.py:1143-1152`.
- **Promessa escrita pela c10:** a leitura antecipada somente autoriza recusa. O ramo encerrado → encerrado contraria essa afirmação, pois conserva a autorização inicial dos sete vetos. `app/chamados/reconciliador.py:1139-1170`.

### Os sete vetos

| Veto | Proteção posterior em `abrir` ou no renascimento | Escritor que pode alterar a resposta |
|---|---|---|
| Piso | Dispensado pela porta de renascimento. `app/chamados/models.py:1105-1126` | Alteração do corte da empresa. `app/colaboradores/views.py:550-578`, `app/colaboradores/services/estrutura.py:18-22` |
| Isenção | A releitura do colaborador existe, porém o fluxo verifica desligamento e régua. O silenciador posterior mantém o estado do chamado. `app/chamados/models.py:1105-1126,1560-1567`, `app/chamados/services/silencio_isentos.py:44-50` | Passe livre, pela porta `gravar`. `app/colaboradores/views.py:181-185`, `app/colaboradores/services/colaborador.py:126-137` |
| Ausência | Proteção parcial. O renascimento pede efeito de folha, que considera aprovada. A emissão pede efeito de cobrança, que inclui pendente. `app/chamados/models.py:1452-1454`, `app/ponto/turnos.py:2599-2608` | Lançamento pela porta de ausência, que adquire os donos do ato. `app/ponto/services/ausencia.py:75-85,466-478` |
| Protesto | A premissa consulta a célula, mas o veredito `furo` pode coexistir com `FURO_PRE_ADOCAO`. O conjunto de protestos cobráveis do C2 é mais específico. `app/escala/models.py:1770,1927`, `app/chamados/reconciliador.py:1070-1074,1291-1295` | `lavrar_veredito`. `app/ponto/portas/celula.py:1724-1739` |
| Parcial | A premissa consulta cobertura e lâmpadas. A condição específica `parcial_so_lista`, dependente também do fato novo, permanece no emissor. `app/chamados/models.py:1376-1403`, `app/ponto/services/cartorio.py:424-455` | Lavra da ata pelo cartório. `app/ponto/portas/celula.py:1670-1685,1724-1739` |
| Célula | Existem proteções posteriores para célula absolutória, folga, decisão humana e marcos regularizados. Equivalência integral com `celula_veta_cobranca` [nao verificado]. `app/chamados/models.py:1204-1217,1376-1403`, `app/ponto/marcos.py:205-210` | Lavra do veredito da célula. `app/escala/models.py:1979-1989` |
| Régua | Reconsulta explícita pelo juiz canônico no nascimento e no renascimento automático. `app/chamados/models.py:1068-1072,1115-1120,1227-1244` | Alteração do template ou do escore do vínculo. `app/escala/services/cadastro_tipo.py:310-311`, `app/colaboradores/services/vinculo.py:1086-1122` |

**Uma ressalva decisiva para a cura proposta em x_1:** reaplicar `_vetada(False)` sob C pode continuar lendo a instância antiga de `colab.empresa`. Além disso, a atualização do corte da empresa e a gravação do escore da régua possuem escritores próprios que não adquirem explicitamente C. A trava do colaborador, por si, não garante estabilidade conjunta dos sete vetos. `app/chamados/reconciliador.py:1043-1044`, `app/ponto/janelas.py:49-62`, `app/colaboradores/services/estrutura.py:18-22`, `app/colaboradores/services/vinculo.py:1104-1122`.

**Classificação:**

- Regressão de autorização causada pela c10: [nao verificado].
- Bug demonstrável por caminhos de produção: autorização anterior pode permitir renascimento posteriormente vetado, inclusive pelo piso. `app/chamados/reconciliador.py:1148,1167`, `app/chamados/models.py:1105-1126`.
- Resíduo anterior à MSG-0: a lacuna temporal dos vetos no emissor. Ela volta a ser relevante enquanto a proteção concorrente integrar o contrato da obra. `x_5_diff_inteiro.patch`, `CLAUDE.md:163-170`.

## 2. BLOQUEIA 2 — SQL fora do savepoint

**A consulta de `:1164` é regressão da c10. A classe de falha já existia na main.** `x_4_volta_c10.patch`, `app/chamados/reconciliador.py:1162-1170`.

Na main, o caminho já executava consultas capazes de falhar dentro da transação da batida:

| Sítio | Operação anterior |
|---|---|
| `app/chamados/reconciliador.py:1111-1114` | Primeira leitura de B e vetos. |
| `app/chamados/reconciliador.py:1070-1089` | Consultas de protestos e ata. |
| `app/chamados/reconciliador.py:883-900` | Consultas da célula antes e depois de tentar lavrá-la. |
| `app/chamados/services/fio.py:1177-1188` | Costura sob `atomic(savepoint=False)`. |

O tratador externo captura a exceção individualmente. Capturá-la não recupera uma transação PostgreSQL abortada. A aprovação que criou a batida pode falhar nas consultas seguintes e sofrer rollback integral. `app/chamados/reconciliador.py:1953-1958`, `app/ponto/services/justificativa.py:362-397`.

A c10 acrescenta uma oportunidade concreta dessa falha no ramo pré-travado, que utiliza `nullcontext()`. No ramo que adquire C, o atomic externo oferece isolamento adicional em relação à main. `app/chamados/reconciliador.py:1141-1184`.

O precedente executável da classe de falha está em `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:440-454`. Perda efetiva de batida em produção [nao verificado].

## 3. A fonte — Comparação das três alternativas

**Existe uma redução por subtração. A cura integral dos dois bloqueios, preservando toda a ampliação D1 e sem consultas adicionais, permanece [nao verificado].** `app/chamados/reconciliador.py:1111-1184`.

| Alternativa | Resultado |
|---|---|
| **(a) Reaplicar autorização sob C** | Pode fechar a variação encerrado → encerrado ocorrida antes de C, desde que leia dados atuais. Conserva as proteções de x_2 e da lavra. Exige resolver também a fronteira transacional de `:1164`. Escritores independentes de C continuam exigindo demonstração específica. `app/chamados/reconciliador.py:1042-1108,1141-1170` |
| **(b) Retirar a releitura posterior à lavra** | Elimina a consulta nova apontada pelo BLOQUEIA 2. Conserva a classificação protegida na entrada, mas devolve a corrida em que a própria lavra encerra B, mantendo T vivo. Reabre o caso do RED da lavra. `app/chamados/tests/test_emissao_reemite_c2.py:557-587` |
| **(c) Restaurar o trecho da main** | Retira a ampliação D1, a trava antecipada, a classificação adicional e a releitura posterior à lavra. Devolve as corridas antigas e o comportamento sequencial de emitir ou renascer mesmo havendo outra cobrança do dia. Elimina a regressão SQL específica da c10. `x_5_diff_inteiro.patch`, `app/chamados/reconciliador.py:1111-1184` |

A opção **(b) é insuficiente** para conservar o contrato D1. A opção **(c) é a redução coerente** quando o corte quantitativo permite retirar essa ampliação da MSG-0. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

### Consultas

| Alternativa | Custo estático |
|---|---|
| (a) | Cada reaplicação integral pode repetir ausência, protestos, parcial, célula e régua. A releitura do dono pode acrescentar um SELECT. Um savepoint adicional custa SAVEPOINT + RELEASE no caminho bem-sucedido. `app/chamados/reconciliador.py:1042-1108`, `app/chamados/services/trava_do_colaborador.py:103-105,137-145` |
| (b) | Retira um SELECT de B por tentativa de lavra e, quando B está encerrado, a eventual repetição dos vetos e da consulta D1. `app/chamados/reconciliador.py:1162-1170` |
| (c) | Retira os custos acrescentados pelo bloco concorrente. A main volta a executar a consulta de protestos também na costura viva. `x_5_diff_inteiro.patch`, `app/chamados/reconciliador.py:1070-1074,1124-1170` |

Os tetos são **224 e 32**, com contagem efetiva em `registrar_batida`. O cenário de 32 exige que a órfã vetada saia antes da cerca cara. A c8 acrescentou três operações no cenário de costura, segundo x_2. A aprovação independente dos totais da c10 está [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296,404-414,519-534`.

### REDs e mutantes

| Selo | (a), mantendo a proteção da c10 | (b) | (c) |
|---|---|---|---|
| REDs sequenciais D1 | Preservados | Preservados | Perdem a proteção introduzida pela obra |
| R1, alertador primeiro | Preservado | Preservado | Volta o contraexemplo original |
| A, B fecha entre as leituras | Preservado | Preservado | Volta o contraexemplo de x_2 |
| B, B renasce entre as leituras | Preservado | Preservado | `abrir` ainda relê B, podendo costurá-lo |
| C, piso após fechamento | Preservado | Preservado | Pode voltar a autorização vencida |
| RED da lavra | Preservado | Reaberto | Reaberto |

Fontes: `app/chamados/tests/test_emissao_reemite_c2.py:163-248,402-440,496-587`, `app/chamados/models.py:1005-1024`.

No ramo (a), faltam os REDs de B encerrado nas duas leituras com mudança de veto e de erro SQL após lavra no ramo pré-travado. Os mutantes correspondentes devem retirar somente a revalidação ou o isolamento, respectivamente. `app/chamados/reconciliador.py:1141-1170`, `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:440-454`.

No ramo (c), saem junto os testes e dublês acrescentados exclusivamente para certificar D1. Os selos anteriores à obra conservam suas asserções. Os REDs retirados ficam documentados como evidência do saldo. `x_5_diff_inteiro.patch`, `app/docs/LEIS.md:139`, `CLAUDE.md:168-175`.

## 4. SONDA — Quanto afeta

A sonda abaixo mede três coisas pelas autoridades existentes:

- Renascimentos registrados pela transição `ENCERRADOS → VIVOS`, com outra cobrança compatível com os motivos do C2 viva naquele instante pela trilha. `app/chamados/models.py:330-337`, `app/chamados/juizes.py:2443-2455`.
- Os sete vetos aplicáveis **hoje**, consultando os mesmos predicados do emissor. `app/chamados/reconciliador.py:1042-1108`.
- Competência pelo dia forte e pelo corte da empresa, com exportação vigente pelo K6. `app/chamados/juizes.py:90-133`, `app/ponto/janelas.py:72-75`, `app/folha/export.py:668-706`.

A trilha permite reconstruir a sequência registrada dos estados. Visibilidade exata entre transações, completude da auditoria e autoria específica do C2 permanecem [nao verificado]. O escritor de auditoria trabalha em regime best-effort. `app/core/observ.py:94-110`.

O vigia existente serve como confirmação complementar de chamados em loop. Para identificar o evento individual, a sonda usa a trilha e o mesmo juiz `houve_fato_novo`. `app/chamados/services/vigia_loop.py:19-58`.

O número de renascimentos em competência entregue e o número de TXT divergentes são medidas de exposição. A atribuição de minutos errados ao renascimento permanece [nao verificado], inclusive quando existe divergência atual do TXT. `app/folha/export.py:743-793`.

Script para `bin/sonda_leitura.sh`, sem `--sombra`. O wrapper fornece a role de leitura e a árvore montada em modo somente leitura. `bin/sonda_leitura.sh:4-17,235-241`. Execução em produção [nao verificado].

```python
import logging
from collections import defaultdict

from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.modulos import MOTIVOS, cala_para_isento
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, motivos_atendidos
from chamados.models import ChamadoColaborador, MOTIVOS_DO_DIA_SEM_FECHAR
from chamados.services.materializacao import _coberto_por_ausencia
from chamados.services.vigia_loop import trocas_de_estado_em_loop
from core.constants import isento_ponto
from core.models import LogAuditoria
from escala.models import CelulaDia
from folha.export import competencia_entregue, txt_vigente_x_gravado
from folha.models import ExportacaoDominio
from ponto.janelas import janela_atual
from ponto.marcos import celula_veta_cobranca
from ponto.services.cartorio import (
    emissao_no_horizonte,
    houve_fato_novo,
    parcial_so_lista,
    julgada_antes_deste_julgamento,
)
from ponto.services.furos_sem_cobranca import PROTESTOS_QUE_COBRAM
from ponto.services.furos_vetados import motivo_do_veto, vinculo_do_emissor

COMPS = ("2026-10", "2026-11", "2026-12")
ESTADOS = set(dict(ChamadoColaborador.STATUS_CHOICES))

# app/chamados/reconciliador.py:1042-1108
def vetos_hoje(colab, dia, agora):
    cel = CelulaDia.objects.filter(
        colaborador_id=colab.pk, data=dia
    ).values("protestos", "ata", "julgada_em").first()

    parcial = bool(
        cel and parcial_so_lista(
            colab.pk, dia, cel["ata"],
            julgada_antes_deste_julgamento(
                colab.pk, dia, cel["julgada_em"]
            ),
            agora,
        )
    )
    motivos = {
        "piso": not emissao_no_horizonte(dia, colab.empresa),
        "isento": cala_para_isento("batida_ausente") and isento_ponto(colab),
        "ausencia": _coberto_por_ausencia(colab, dia),
        "protesto": not bool(
            set((cel or {}).get("protestos") or [])
            & set(PROTESTOS_QUE_COBRAM)
        ),
        "parcial": parcial,
        "celula": bool(celula_veta_cobranca(colab.pk, dia)),
        "regua": bool(
            motivo_do_veto(colab, vinculo_do_emissor(colab, dia), dia)
        ),
    }
    return {nome for nome, veta in motivos.items() if veta}


medidas = defaultdict(lambda: defaultdict(set))
exemplos = []
exportacoes = {}
empresas_afetadas = {}

def registrar(comp, grupo, evento, cid, dia, exportada, ja_gerou):
    for periodo in (comp, "TOTAL"):
        for sufixo in ("", "_exportada", "_ja_gerou_txt"):
            if sufixo == "_exportada" and not exportada:
                continue
            if sufixo == "_ja_gerou_txt" and not ja_gerou:
                continue
            campos = medidas[periodo]
            campos[grupo + sufixo].add((evento, cid, dia))


def imprimir(comp, grupo):
    linhas = medidas[comp][grupo]
    if not medidas[comp]["universo"]:
        print(grupo, "nao sei")
        return
    print(
        grupo,
        "eventos", len({e for e, c, d in linhas}),
        "datas", len({d for e, c, d in linhas}),
        "colab_dias", len({(c, d) for e, c, d in linhas}),
        "colabs", len({c for e, c, d in linhas}),
    )


# Reconstrucao da trilha pelo molde x_7.
# app/chamados/models.py:330-337,1310-1322
def viva_em(ch, instante):
    if ch.criado_em > instante[0]:
        return False

    anterior = None
    posterior = ch.status_local
    encontrou_anterior = False
    encontrou_posterior = False

    for chave, acao, antes, depois in trilhas[ch.pk]:
        if acao == "fechamento_por_dedup":
            continue
        if chave < instante:
            anterior = (depois or {}).get("status_local")
            encontrou_anterior = True
        else:
            posterior = (antes or {}).get("status_local")
            encontrou_posterior = True
            break

    if not encontrou_anterior:
        if encontrou_posterior and posterior in ESTADOS:
            return posterior in VIVOS
        return None

    if anterior not in ESTADOS or anterior != posterior:
        return None
    return anterior in VIVOS


nivel_log = logging.root.manager.disable
logging.disable(logging.CRITICAL)

try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )

        agora = timezone.now()

        # Transicoes, inclusive as que ocorreram depois do mes do fato.
        # app/chamados/catalogo/motor.py:24-30
        renascimentos = LogAuditoria.objects.filter(
            modelo="ChamadoColaborador",
            acao="estado_chamado",
            criado_em__lte=agora,
            valor_antes__status_local__in=ENCERRADOS,
            valor_depois__status_local__in=VIVOS,
        )

        bases = {}
        sem_dia_forte = 0
        sem_competencia = 0

        qs = ChamadoColaborador.objects.filter(
            modulo_origem="batida_ausente",
            pk__in=renascimentos.values("objeto_id"),
        ).select_related("celula", "colaborador__empresa")

        for b in qs.iterator(chunk_size=500):
            dia = dia_do_fato(b, fortes=True)
            if dia is None:
                sem_dia_forte += 1
                continue

            colab = b.colaborador
            if colab.empresa_id is None:
                sem_competencia += 1
                continue

            _, fim = janela_atual(dia, colab.empresa)
            comp = fim.strftime("%Y-%m")
            if comp in COMPS:
                bases[b.pk] = (b, dia, comp, fim)

        chaves = {
            (b.colaborador_id, dia)
            for b, dia, comp, fim in bases.values()
        }
        colabs = {cid for cid, _ in chaves}

        # Mesmo universo e mesmas autoridades de D1.
        # app/chamados/reconciliador.py:1124-1137
        por_dia = defaultdict(list)
        sem_dia = defaultdict(list)
        chamados = {pk: base[0] for pk, base in bases.items()}

        outras = ChamadoColaborador.objects.filter(
            colaborador_id__in=colabs,
            modulo_origem__in=MOTIVOS,
        ).select_related("celula")

        for ch in outras.iterator(chunk_size=500):
            if not set(motivos_atendidos(
                ch.categoria, ch.subcategoria
            )).intersection(MOTIVOS_DO_DIA_SEM_FECHAR):
                continue

            dia = dia_do_fato(ch, fortes=True)
            if dia is None:
                sem_dia[ch.colaborador_id].append(ch)
                chamados[ch.pk] = ch
            elif (ch.colaborador_id, dia) in chaves:
                por_dia[(ch.colaborador_id, dia)].append(ch)
                chamados[ch.pk] = ch

        trilhas = defaultdict(list)

        for oid, pk, em, acao, antes, depois in (
            LogAuditoria.objects.filter(
                modelo="ChamadoColaborador",
                objeto_id__in=list(chamados),
                criado_em__lte=agora,
                acao__in=(
                    "estado_chamado",
                    "nascimento_chamado",
                    "fechamento_por_dedup",
                ),
            ).order_by("criado_em", "pk").values_list(
                "objeto_id", "pk", "criado_em", "acao",
                "valor_antes", "valor_depois",
            ).iterator(chunk_size=2000)
        ):
            trilhas[oid].append(((em, pk), acao, antes, depois))

        vetos_por_dia = {}
        inicio_vigia = None

        for chave, acao, antes, depois in (
            linha
            for pk in bases
            for linha in trilhas[pk]
            if linha[1] == "estado_chamado"
        ):
            # Os eventos sao processados abaixo por objeto.
            # A trilha de cada objeto preserva a ordem cronologica.
            pass

        for pk, (b, dia, comp, fim) in bases.items():
            colab = b.colaborador
            cid = b.colaborador_id
            dia_colab = (cid, dia)
       

[truncado em 20000 de 32332 caracteres]

## 19/12 05:51 · sessao f2980fc2a88a · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda na sombra e cruzar com o DIFF de folha | onde: app/ponto/services/fechamento.py:648

A medição pode usar o fechamento real em modo leitura, observando os motores efetivamente instanciados em cada fatia e os dias publicados por eles. `app/ponto/services/fechamento.py:342`, `:413`, `:438`, `:648`.

O script abaixo segue quatro cuidados:

- **B1 e B2:** mede a incidência na f11 e as HE que chegam à folha. Os minutos devidos pela main dependem da comparação externa. `app/ponto/motor_calculo_v2.py:3275`, `:2959`, `app/ponto/services/dia_pago.py:195`.
- **B3 e B5:** utiliza as valorações publicadas pelo juiz e observa o retorno da função histórica quando efetivamente chamada. `app/ponto/juiz_batida.py:285`, `:343`, `:758`.
- **B4:** preserva a distinção entre perda do crédito, perda do trabalhado das parcelas e recusa do calculador. `app/ponto/motor_calculo_v2.py:2964`, `:3002`, `app/ponto/calculador/alimentacao.py:601`.
- **Saldo misto:** exige evidência de base líquida mista. Na presença de cauda, utiliza o medidor noturno empregado pelo próprio juiz e os descontos publicados. `app/ponto/juiz_batida.py:343`, `app/ponto/motor_calculo_v2.py:121`.

## Script

Executar o conteúdo abaixo mediante `SONDA_ARVORE=<copia>/app bin/sonda_leitura.sh --sombra <sonda.py>`. O envelope monta a árvore selecionada em modo somente leitura e utiliza a role `leitor`. `bin/sonda_leitura.sh:42`, `:232`, `:238`.

```python
import logging
import sys
import traceback

from collections import Counter, defaultdict
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from datetime import datetime
from decimal import Decimal
from types import SimpleNamespace
from unittest.mock import patch

sys.dont_write_bytecode = True
logging.disable(logging.CRITICAL)

ALVOS = ((2026, 10), (2026, 11), (2026, 12))
AGORA = datetime.fromisoformat("2026-12-19T02:00:00-03:00")

ZERO = Decimal(0)
EPS = Decimal("0.0000001")
NS = "nao sei"

CRITERIOS = ("B1", "B2", "B3", "B4", "B5", "SALDO_MISTO")

# app/ponto/motor_calculo_v2.py:213-225
RUBRICAS_HE = (
    "he50", "he100", "he50_noturna",
    "he100_noturna", "he100_feriado",
)


class Silencio:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def numero(v):
    if isinstance(v, bool):
        raise TypeError()
    n = Decimal(str(v))
    if not n.is_finite():
        raise ValueError()
    return n


def opcional(v):
    return None if v is None else numero(v)


def soma(valores):
    valores = list(valores)
    if any(v is None for v in valores):
        return None
    return sum(valores, ZERO)


def diferenca(a, b):
    return None if a is None or b is None else a - b


def absoluto(v):
    return None if v is None else abs(v)


def positivo(v):
    return v is not None and v > EPS


def mostrar(v):
    if v is None:
        return NS
    if isinstance(v, Decimal):
        return str(round(v, 6))
    return v


def erros_limpos(erro):
    vistos = set()
    while erro is not None and id(erro) not in vistos:
        vistos.add(id(erro))
        quadros = traceback.extract_tb(erro.__traceback__)
        local = (
            f"{quadros[-1].filename}:{quadros[-1].lineno}"
            if quadros else "[nao verificado]"
        )
        yield type(erro).__name__, local
        erro = erro.__cause__


class Medida:
    def __init__(self):
        self.universo = set()
        self.casos = {}

    def registrar(self, chave, caso, valores):
        self.universo.add(chave)
        if not caso:
            return

        linha = self.casos.setdefault(chave, {})
        for campo, valor in valores.items():
            linha[campo] = soma(
                (linha.get(campo, ZERO), valor)
            )

    def imprimir(self, nome, universo=None, exemplos=False):
        u = self.universo if universo is None else universo
        casos = {k: v for k, v in self.casos.items() if k in u}

        print(
            nome,
            "universo_dias", len(u) if u else NS,
            "universo_colabs", len({k[1] for k in u}) if u else NS,
            "dias", len(casos) if u else NS,
            "colabs", len({k[1] for k in casos}) if u else NS,
        )

        campos = {"minutos_afetados"}
        for valores in casos.values():
            campos.update(valores)

        for campo in sorted(campos):
            valores = [
                linha.get(campo)
                for linha in casos.values()
            ]

            total = soma(valores) if u else None

            if campo == "minutos_afetados" and (
                nome.split("/")[0] in ("B1", "B2")
            ):
                total = None

            print(" ", campo, mostrar(total))

            if campo.startswith("delta_"):
                print(
                    " ", campo + "_absoluto",
                    mostrar(soma(absoluto(v) for v in valores)
                            if u else None),
                )

            if any(v is None for v in valores):
                conhecidos = [v for v in valores if v is not None]
                print(
                    " ", campo + "_subtotal_conhecido",
                    mostrar(soma(conhecidos) if conhecidos else None),
                    "dias_conhecidos", len(conhecidos),
                    "dias_sem_resposta", len(valores) - len(conhecidos),
                )

        if exemplos:
            print(
                " EXEMPLOS",
                [(k[1], k[2].isoformat())
                 for k in sorted(casos)[:10]],
            )


class Relatorio:
    def __init__(self):
        self.medidas = defaultdict(Medida)
        for criterio in CRITERIOS:
            self.medidas[criterio]

        for subtipo in (
            "B4/perda_integral_credito",
            "B4/perda_parcial_credito",
            "B4/perda_integral_trabalhado",
            "B4/perda_parcial_trabalhado",
            "B4/recusa_declarada",
            "B4/sem_rubrica",
            "B4/credito_indeterminado",
            "SALDO_MISTO/base_indeterminada",
        ):
            self.medidas[subtipo]

        self.erros = []
        self.contadores = Counter()
        self.oficial = set()
        self.apurados = set()

    def erro(self, exc):
        self.erros.extend(erros_limpos(exc))

    def imprimir(self, ano, mes):
        print("\nCOMPETENCIA", f"{mes:02d}/{ano}")

        total = self.contadores["empresas"]
        for campo in (
            "empresas",
            "exportadas",
            "guardadas",
            "exportadas_e_guardadas",
            "excluidas",
            "empresas_medidas",
            "empresas_com_falha",
        ):
            print(campo, self.contadores[campo] if total else NS)

        print("universo_oficial_colabs",
              len(self.oficial) if self.oficial else NS)
        print("apurados",
              len(self.apurados) if self.oficial else NS)
        print("oficiais_sem_apuracao",
              len(self.oficial - self.apurados) if self.oficial else NS)

        # Pares temporarios observados sem identidade publicada no resultado. [nao verificado]
        # app/ponto/motor_calculo_v2.py:2950-2954
        print("B1_pares_sem_dia_publicado",
              self.contadores["b1_sem_dia"] if self.apurados else NS)

        for nome, medida in sorted(self.medidas.items()):
            medida.imprimir(nome, exemplos=nome in CRITERIOS)

            if nome not in CRITERIOS:
                continue

            grupos = defaultdict(set)
            for chave in medida.universo:
                empresa, _, _, dono = chave
                grupos[(empresa, dono)].add(chave)

            for (empresa, dono), universo in sorted(grupos.items()):
                medida.imprimir(
                    f"{nome}/emp{empresa}/{dono}",
                    universo=universo,
                )

        if self.erros:
            print("COBERTURA", "PARCIAL")
            for tipo, local in self.erros:
                print("ERRO", tipo, local)

        print("DELTA_MAIN", NS)


def coletar():
    from django.db import connection, transaction
    from django.utils import timezone
    from django_tenants.utils import schema_context

    # app/colaboradores/models.py:40
    from colaboradores.models import Empresa

    from folha import export as folha_export
    from ponto import juiz_batida as jb
    from ponto import motor_calculo_v2 as mv
    from ponto.calculador import regras

    # app/ponto/calculador/alimentacao.py:355,449
    from ponto.calculador.alimentacao import (
        insumos_do_calculador,
        rubricas_por_dia,
    )

    # app/ponto/calculador/nucleo.py:367
    from ponto.calculador.nucleo import periodos_do_resultado

    # app/ponto/management/commands/e6_oraculo.py:113,182
    from ponto.management.commands.e6_oraculo import InsumosDoDono

    # app/ponto/models.py:1301,1322,1353,1400
    from ponto.models import DecisaoHE

    # app/ponto/janelas.py:66
    from ponto.janelas import janela_fechamento

    from ponto.services import dia_pago, fechamento

    def tentar(rel, funcao):
        try:
            with transaction.atomic():
                return True, funcao()
        except Exception as exc:
            rel.erro(exc)
            return False, None

    def calcular_empresa(emp, ano, mes, universo):
        observadas = {}
        particoes = {}
        apurar_real = fechamento.apurar_por_fatia
        particionar_real = regras.particionar_ft
        juiz_real = jb.periodos_do_dia
        valorar_real = jb._valorar_pausa
        historico_real = jb._valoracao_intervalo_main

        def particionar(colab, resultado, contexto, cache, **kw):
            resposta = particionar_real(
                colab, resultado, contexto, cache, **kw
            )
            a = observadas.get(colab.pk)
            if a is not None and resultado is a.ap.resultado:
                particoes[colab.pk] = resposta, cache
            return resposta

        # app/ponto/services/fechamento.py:167,342,413,991
        def observar(colab, ini, fim, batidas, escalas,
                     celulas, montar_motor, **kw):
            fatias = []
            atingiram_excedente = {}
            eventos_juiz = {}
            defaults = montar_motor.__kwdefaults__ or {}

            # app/ponto/juiz_batida.py:285,483-514,758,1102
            # Observar UMA_PONTA somente apos a porta de validacao.
            def observar_juiz(*args, **kwargs):
                if kwargs.get("contexto_intervalo") is None:
                    return juiz_real(*args, **kwargs)

                pontas = []
                referencias = []

                def valorar(pausa, pecas, devido, qtd, contexto):
                    resposta = valorar_real(
                        pausa, pecas, devido, qtd, contexto
                    )
                    if (
                        pausa["modo"] == "fixo"
                        and pausa["estado"] == "UMA_PONTA"
                    ):
                        e = mv.localizar(contexto["efetivo_entrada"])
                        z = mv.localizar(contexto["saida_base_he"])
                        base = numero((z - e).total_seconds()) / 60

                        pontas.append((
                            tuple(pausa["chaves"]),
                            pausa["flag_indenizavel"],
                            base,
                        ))
                    return resposta

                def historico(contexto):
                    resposta = historico_real(contexto)
                    referencias.append(numero(resposta["deficit"]))
                    return resposta

                with (
                    patch.object(jb, "_valorar_pausa", new=valorar),
                    patch.object(
                        jb, "_valoracao_intervalo_main", new=historico
                    ),
                ):
                    resposta = juiz_real(*args, **kwargs)

                decisao = resposta["decisao_intervalo"]
                eventos_juiz[id(decisao)] = (
                    decisao, pontas, referencias
                )
                return resposta

            with ExitStack() as pilha:

                def montar(esc, inicio_fatia, fim_fatia):
                    motor = montar_motor(esc, inicio_fatia, fim_fatia)
                    calcular_real = motor.calcular_mes

                    def calcular(*args, **kwargs):
                        r = calcular_real(*args, **kwargs)
                        fatias.append((motor, r))
                        return r

                    pilha.enter_context(
                        patch.object(motor, "calcular_mes", new=calcular)
                    )

                    # app/ponto/motor_calculo_v2.py:3275,3927
                    if isinstance(motor, mv.MotorPlantao):
                        periodo_real = motor.calcular_periodo
                        jornada_real = motor._jornada_do_dia

                        def periodo(*args, **kwargs):
                            chamadas = []

                            def jornada(*aa, **kk):
                                resposta = jornada_real(*aa, **kk)
                                chamadas.append(resposta)
                                return resposta

                            with patch.object(
                                motor, "_jornada_do_dia", new=jornada
                            ):
                                p = periodo_real(*args, **kwargs)

                            if chamadas and p.saida is not None:
                                # Conservar a identidade do objeto.
                                atingiram_excedente[id(p)] = p

                            return p

                        pilha.enter_context(patch.object(
                            motor, "calcular_periodo", new=periodo
                        ))

                    return motor

                pilha.enter_context(patch.object(
                    jb, "periodos_do_dia", new=observar_juiz
                ))

                ap = apurar_real(
                    colab, ini, fim, batidas, escalas,
                    celulas, montar, **kw
                )

            if colab.pk in observadas:
                raise RuntimeError()

            observadas[colab.pk] = SimpleNamespace(
                colab=colab,
                ap=ap,
                fatias=fatias,
                atingiram_excedente=atingiram_excedente,
                eventos_juiz=eventos_juiz,
                batidas=batidas,
                escalas=escalas,
                celulas=celulas,
                defaults=defaults,
            )

            return ap

        # app/ponto/services/fechamento.py:648-678,746,1383
        # calcular_devido somente nas empresas previamente liberadas.
        with (
            patch.object(
                fechamento, "apurar_por_fatia", new=observar
            ),
            patch.object(
                regras, "particionar_ft", new=particionar
            ),
        ):
            calculado = fechamento.recalcular_fechamento_mes(
                mes,
                ano,
                empresa_id=emp.pk,
                colaborador_ids=sorted(universo),
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                propagar_falha=True,
                agora=AGORA,
            )

        if set(calculado) - universo or set(observadas) - universo:
            raise ValueError()

        return calculado, observadas, particoes

    def hes_pagas(r, particao):
        # app/ponto/services/dia_pago.py:195-210,240-280
        # app/ponto/services/fechamento.py:1217-1248
        por_periodo = {}

        for p in r.periodos:
            por_periodo[id(p)] = tuple(map(numero, (
                p.minutos_extra_50,
                p.minutos_extra_100,
                p.minutos_extra_50_noturna,
                p.minutos_extra_100_noturna,
                p.minutos_extra_100_feriado,
            )))

        for p in r.periodos_ft:
            por_periodo[id(p)] = (ZERO,) * 5

        # Autoridade real da promocao de folga-feriado.
        # app/ponto/services/dia_pago.py:139-158
        for f, he, noturna in dia_pago.dobra_da_folga_feriado(
            particao[1], r.dia_da_jornada
        ):
            por_periodo[id(f.periodo)] = (
                ZERO, numero(he), ZERO,
                numero(noturna), numero(he),
            )

        return por_periodo

    def valores_he(ps, pagas):
        valores = [
            soma(pagas[id(p)][i] for p in ps)
            for i in range(5)
        ]

        return {
            "f11_" + campo: v
            for campo, v in zip(RUBRICAS_HE, valores)
        }

    def duracao_b1(dec):
        # app/ponto/juiz_batida.py:255-271,352-357
        return (
            dec is not None
            and dec["classe"] == "DETERMINADO"
            and any(
                pausa["modo"] == "duracao"
                and pausa["estado"] == "B1"
                and positivo(opcional(pausa["desconto"]))
                for pausa in dec["pausas"]
            )
        )

    def base_mista(p, dec, motor):
        # app/ponto/motor_calculo_v2.py:282-286
        base_liquida = numero(mv._trabalhado_da_base_da_he(p))
        if base_liquida <= EPS:
            return False

        if dec["base_integral_noturna"]:
            return False

        if p.saida_da_base_da_he is None:
            noturno = numero(p.minutos_noturnos_relogio)
            return EPS < noturno < base_liquida - EPS

        # app/ponto/juiz_batida.py:343-350
        # Usa o medidor existente, no envelope do juiz.
        # Limites do desconto escalar noturno na base.
        e = p.efetivo_entrada
        s = p.efetivo_saida
        z = p.saida_da_base_da_he

        if e is None or s is None:
            return None

        bruto_noturno = numero(mv.minutos_noturnos_dos_intervalos(
            e, s, ((e, z),),
            prorrogacao=motor.prorrogacao_noturna_pos5h,
        ))

        desconto = numero(dec["desconto"])
        desconto_base = numero(dec["desconto_base"])
        desconto_noturno = numero(dec["desconto_noturno"])

        inferior = bruto_noturno - min(
            desconto_base, desconto_noturno
        )
        superior = bruto_noturno - max(
            ZERO, desconto_noturno - (desconto - desconto_base)
        )

        if superior <= EPS:
            return False
        if inferior > EPS and superior < base_liquida - EPS:
            return True

        return None

    def ler_oraculo(a, ano, mes, ini, fim, particao, cache):
        # app/ponto/services/fechamento.py:1087,1514-1524
        r = a.ap.resultado
        c = a.colab

        insumos = insumos_do_calculador(
            c, r, ini, fim, celulas=a.celulas
        )

        esc = fechamento.vinculo_de_referencia(
            c.pk, ini, fim, a.escalas, a.celulas
        )

        classificado = (
            (ano, mes) >= folha_export._FERIADO_CLASSIFICADO_NO_MENSAL
        )

        return rubricas_por_dia(
            c, r, ini, fim,
            insumos=insumos,
            celulas=a.celulas,
            certa_cache=cache,
            tipo_escala=esc.tipo_escala if esc else None,
            escala_colaborador=esc,
            feriados=a.defaults["feriados"],
            particao_ft=particao if classificado else None,
            feriado_classificado=classificado,
            batidas_locais=[
                timezone.localtime(b.timestamp)
                for b in a.batidas
            ],
            dias_com_ausencia_inteira=a.defaults["_dias_aus_inteira"],
        )

    def medir_colab(rel, emp, ano, mes, ini, fim, a, particao_cache):
        c = a.colab
        r = a.ap.resultado
        particao, cache = particao_cache
        pagas = hes_pagas(r, particao)

        motores = {}
        por_dia = defaultdict(list)

        # app/ponto/services/fechamento.py:413-443
        # app/ponto/motor_calculo_v2.py:

[truncado em 20000 de 42816 caracteres]

## 19/12 05:51 · sessao 2fd6d41093f6 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: curar a HE da parcela recomposta, a distribuição noturna e conferir o cumprimento da flag | onde: app/ponto/motor_calculo_v2.py:2992

**Veredito da f11:** confirmo o argumento de inalcançabilidade de `UMA_PONTA` sem `valoracao_main` pelos produtores financeiros localizados na árvore. Os três bloqueios abaixo independem da retirada da tolerância. `app/ponto/juiz_batida.py:316,965,1125`, `app/ponto/motor_calculo_v2.py:2138,2979`.

A identidade Git da cópia, a íntegra dos anexos x_7, x_8 e x_9, a inteira e a incidência dos contraexemplos na produção estão [nao verificado].

## BLOQUEIOS

### 1. Jornada aberta recomposta conserva HE de uma parcela cujo trabalhado mudou

O motor recalcula trabalhado, base, indenização e noturno das parcelas anteriormente pagas. A HE dessas parcelas permanece com o valor calculado antes da recomposição. O oráculo copia essa HE. `app/ponto/motor_calculo_v2.py:2990-2998`, `app/ponto/calculador/alimentacao.py:728-741`.

Contraexemplo sintético pela mesma geometria admitida em `test_r1_recompoe_par_anteriormente_pago`, com o juiz de turno entregando um par fechado e uma entrada aberta.

- Escala 07h–15h, duração cadastrada de pausa de 60 minutos, previsto geométrico de 480 minutos.
- Batidas 07h E, 17h S, 21h E.
- Janela desligada.

`app/ponto/tests/test_intervalo_duas_lacunas_f5.py:38,62`, `app/escala/utils.py:2358,2466`.

| Parcela | Valoração histórica | Após recomposição | Pela regra |
|---|---:|---:|---:|
| Trabalhado | 600 | 540 | 540 |
| Indenização | 60 | 0 | 0 |
| HE50 | 120 | **120** | **60** |

O previsto por geometria sem marcos internos não devolve duração ao limite da HE. O excesso inicialmente calculado é 120 minutos. Após o desconto de 60, o excesso passa a 60, porém o escritor conserva 120. `app/escala/utils.py:2378-2389`, `app/ponto/motor_calculo_v2.py:2084,3282-3296,2992-2998`.

A lavra soma a HE conservada e o oráculo a reproduz. **Excesso de 60 minutos pagos na nova apuração.** `app/ponto/services/dia_pago.py:202-208`, `app/ponto/calculador/alimentacao.py:728-741`.

Execução deste contraexemplo [nao verificado].

### 2. R2 admite distribuição incompatível entre base, cauda e adicional noturno

Considere um turno 22h–05h com duração cadastrada de 60 minutos, saída real às 06h, janela ativa, cauda sem autorização e régua noturna estrita. A janela mantém a cauda no trabalhado e no noturno, deixando a base terminar às 05h. `app/ponto/motor_calculo_v2.py:1978-1984`.

| Medida, em minutos | Resultado do juiz |
|---|---:|
| Presença bruta | 480 |
| Base bruta | 420 |
| Noturno bruto | 420 |
| Desconto total | 60 |
| Desconto da base | 60 |
| Desconto noturno | **0** |
| Base líquida | 360 |
| Cauda líquida | 60 |
| Noturno líquido | **420** |

Os valores decorrem diretamente de `min(nominal, base)` e `max(0, nominal - (bruto - n_bruto))`. `app/ponto/juiz_batida.py:262-272`.

A base é inteiramente noturna e perdeu 60 minutos. A cauda é inteiramente diurna e conservou seus 60 minutos. Portanto, o noturno líquido de 420 não cabe nas parcelas resultantes. As guardas atuais conferem somente os totais do envelope. `app/ponto/juiz_batida.py:337-356`.

Falta resolver a precedência quando a prioridade da base e a prioridade do diurno entram em conflito. Os testes de R2 exercitam uma base que já possui diurno suficiente ou uma jornada inteira noturna. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:129,144,158`. A resposta literal de x_8 sobre esse conflito [nao verificado].

### 3. A flag não determina a indenização da pausa não batida

A invariante escrita exige indenização pela flag. A L-031 atribui essa decisão ao cadastro, com ressalva histórica sobre sua ativação. `app/docs/PROMPTS.md:3700`, `app/docs/LEIS.md:79-80`.

Entretanto:

- B1 com `flag=True` desconta 60 minutos e entrega indenização zero. `app/ponto/juiz_batida.py:255-272,462-479,294-322`.
- `UMA_PONTA` com `flag=False` pode indenizar 60 minutos pela valoração histórica. `app/ponto/juiz_batida.py:316-318,778-782`.

A situação anterior da flag está documentada como adiada. A resposta financeira B1 muda o dinheiro inclusive quando ela é verdadeira. O teste novo exige expressamente esse resultado. `app/ponto/motor_calculo_v2.py:933-938`, `app/ponto/tests/test_intervalo_nucleo_f2.py:168`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:461`.

Pelo invariante literal do pedido, a certificação fica bloqueada. Eventual autorização posterior para essa exceção em x_7 [nao verificado].

## FILA

| Nº | Achado preexistente ou conservado |
|---|---|
| F1 | O Partido continua calculando mínimo, déficit e tolerância. Oráculo e releitura mantêm fórmulas próprias para classes reservadas. `app/ponto/motor_calculo_v2.py:3415-3426`, `app/ponto/calculador/regras.py:831-876`, `app/ponto/calculador/periodo.py:308-332`. |
| F2 | A valoração histórica ainda consulta o previsto pela data civil do instante efetivo. O problema permanece especialmente relevante na madrugada. `app/ponto/juiz_batida.py:778`, `app/ponto/motor_calculo_v2.py:1394-1418,2114-2117`. |
| F3 | A publicação L-084 da janela foi deduplicada. A pontualidade conserva seu `append` por chamada, e o caso com janela desligada ainda admite dia L-084 sem acusação. `app/ponto/motor_calculo_v2.py:1845-1873,2322-2343`, `app/ponto/tests/test_l084_acusa_com_dia.py:75-81`. |

## 0. Os cinco bloqueios da f8

Identificados pelos cinco casos B1–B5 e pelos respectivos mutantes de x_10. A redação integral de x_9 está [nao verificado].

| Bloqueio | Veredito do caso original | Teste que morde | [nao verificado]
|---|---|---|
| B1 — Plantão 24x48 | **CURADO.** Preserva 480 minutos de jornada legal e 960 de excedente. `app/ponto/motor_calculo_v2.py:3901-3930`. | `test_B1_plantao_24x48_excedente_da_oitava_hora`, `app/ponto/tests/test_intervalo_reducao_f9.py:20`. D1 morto [nao verificado independentemente de x_10]. |
| B2 — Borda posicional | **CURADO no caso original.** Trabalhado 780, déficit 30 e HE zero. O oráculo lê a HE do motor. `app/ponto/calculador/alimentacao.py:728-741`. | `test_B2_borda_posicional_sem_he_por_jornada`, `app/ponto/tests/test_intervalo_reducao_f9.py:35`. D2 morto [nao verificado independentemente de x_10]. |
| B3 — Base líquida noturna | **MUDOU.** O caso autorizado com base integralmente noturna está coberto. A distribuição com cauda diurna continua inconsistente, conforme bloqueio 2. `app/ponto/juiz_batida.py:343-356`, `app/ponto/motor_calculo_v2.py:458-459`. | `test_B3_base_liquida_noturna_inclui_toda_he`, `app/ponto/tests/test_intervalo_reducao_f9.py:55`. |
| B4 — Crédito pendente | **CURADO.** A recusa explícita conserva os 300 minutos do motor. `app/ponto/calculador/alimentacao.py:601-615`, `app/ponto/services/dia_pago.py:356-365`. | `test_B4_credito_pendente_recusa_rubrica_e_preserva_300`, `app/ponto/tests/test_intervalo_reducao_f9.py:82`. |
| B5 — Uma ponta curta | **CURADO.** A presença de 355 minutos conserva déficit zero. `app/ponto/juiz_batida.py:313-318`. | `test_B5_uma_ponta_curta_preserva_valor_historico`, `app/ponto/tests/test_intervalo_reducao_f9.py:96`. |

Duas marcas abaixo do piso continuam entregando gozo zero. O teste exige 720 minutos trabalhados e déficit de 60. O dia curto por duração até quatro horas conserva a presença integral. `app/ponto/juiz_batida.py:264,507-514`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:254-273`.

### A prova específica da f11

| Caminho | Resultado |
|---|---|
| Comercial e 12x36, par fechado | `_consumir_intervalo` fornece obrigatoriamente `valoracao_main`. `app/ponto/motor_calculo_v2.py:2130-2141`. |
| Plantão e intermitente | Reutilizam a porta do 12x36, com classe de conservação. `app/ponto/motor_calculo_v2.py:2131-2134,3927-3930,3964`. |
| Jornada aberta | `parcelas_fechadas` encaminha à composição, que injeta `evidencia_composicao` e segue pela geometria. `app/ponto/juiz_batida.py:1049-1052,1111-1125,940-965`. |
| Geometria | Produz `B1`, `BATIDA` ou `ABAIXO_PISO`. `UMA_PONTA` não nasce nesse caminho. `app/ponto/juiz_batida.py:829-856`. |
| Ata legada | Os chamadores localizados deixam `contexto_intervalo` ausente. A decisão financeira exige esse contexto. `app/ponto/motor_calculo_v2.py:670`, `app/ponto/turnos.py:1645`, `app/ponto/juiz_batida.py:750-754`. |
| Testes com contexto artificial | Podem remover `valoracao_main` e alcançar `UMA_PONTA`. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:217-240`, `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:97-125`. |

A ressalva numérica do construtor procede. Jornada cadastrada de 240 minutos, nominal de 1 minuto e presença de 361 podem alcançar devido de 1. Em produção, a tolerância histórica chega no contexto e conserva déficit zero. `app/ponto/juiz_batida.py:275-283,316-318`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:242-251`.

O selo AST proíbe precisamente o nome removido pela f11. `app/ponto/tests/test_juiz_batida.py:222-242`.

## 1. Escopo das mudanças do motor

Os trechos de x_1 ligados ao transporte da decisão, atribuição ao dia, carimbo da base, abatimento noturno e composição da jornada aberta têm relação direta com o contrato. `app/ponto/motor_calculo_v2.py:263,1133-1145,2120-2166,2838-2858,2960-3008,3219,3643`.

A publicação L-084 também possui fundamento explícito no corte de 18/12. `app/docs/PROMPTS.md:3996`, `app/ponto/motor_calculo_v2.py:1777,1817,1845-1873`.

Os efeitos que excedem a cura demonstrada são a conservação da HE após mudar o trabalhado da parcela e a combinação incompatível de descontos de R2, descritas nos bloqueios 1 e 2. `app/ponto/motor_calculo_v2.py:2992-2998`, `app/ponto/juiz_batida.py:270-272`.

## 2. As quatro invariantes

| Invariante | Veredito |
|---|---|
| (a) Juiz único | **Cumpre quanto à autoridade nova.** `periodos_do_dia` continua registrado em `app/core/juizes.py:1220`. A migração dos leitores históricos permanece parcial, F1. |
| (b) Sem default fora do juiz ou data civil substituindo o dia julgado | **Parcial.** A resposta determinada exige coincidência dos dias e vínculo válido. A referência conservada mantém o problema F2. `app/ponto/juiz_batida.py:867-903,778`. |
| (c) L-031, L-032, CLT 58 §1 e flag | **Não cumpre integralmente.** Bloqueio 3. O limite de tolerância da HE permanece nos escritores, e o déficit de pausa batida determinada é exato. `app/ponto/motor_calculo_v2.py:3285,3800`, `app/ponto/juiz_batida.py:305-322`. |
| (d) DIFF e opus final | Portões posteriores, conforme `app/docs/CORTES.md:767`. Resultado [nao verificado]. |

## 3. Respostas R1/R2 nos quatro motores e respectivos leitores

| Família | R1 e R2 |
|---|---|
| Comercial | Consome decisão por par e composição aberta. `app/ponto/motor_calculo_v2.py:2958-2998,3643`. |
| 12x36 | Mesma porta, inclusive na classe com escala. `app/ponto/motor_calculo_v2.py:3219,3941-3942`. |
| Plantão | Conservação histórica. `app/ponto/motor_calculo_v2.py:2131-2134,3927-3930`. |
| Partido | Valoração própria histórica. `app/ponto/motor_calculo_v2.py:3387-3426`. |

O oráculo transporta a decisão determinada pelo próprio `PeriodoCalculo`, mas recompõe a valoração nas classes conservadas e chamadas avulsas. `app/ponto/calculador/alimentacao.py:106-108,616-638`, `app/ponto/calculador/regras.py:866-876`.

O `diff_calculador` lê `rubricas_por_dia` quando recebe os pares da autoridade. `app/ponto/management/commands/diff_calculador.py:301,325-328,431-440`.

A cobertura integral dos quatro motores exigida no enunciado permanece aberta, F1. O alcance exato das exceções autorizadas pelo contrato integral [nao verificado].

## 4. Conservação dos minutos

| Caso | Conferência |
|---|---|
| Dois pares no dia | O juiz recusa destinatário múltiplo e conserva a referência. `app/ponto/juiz_batida.py:895-903`. |
| Cauda de madrugada | A soma aritmética de base líquida e cauda líquida fecha o trabalhado. A distribuição noturna pode falhar, bloqueio 2. `app/ponto/juiz_batida.py:337-356`. |
| Jornada aberta | O juiz confere trabalhado, base e noturno pela soma das parcelas. A HE fica inconsistente após recomposição, bloqueio 1. `app/ponto/juiz_batida.py:1068-1097`. |
| Par herdado da véspera | Divergência entre dia original e dia pago produz conservação. `app/ponto/juiz_batida.py:873-874`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:391`. |
| Dia autorizado | O controle B3 prende 390 trabalhados, 30 HE e 30 HE noturna. `app/ponto/tests/test_intervalo_reducao_f9.py:55-67`. |
| Dia L-084 | A decisão devolve a valoração histórica. `app/ponto/juiz_batida.py:895-925,1131-1132`. |

A base da HE inclui a parcela que pode virar HE paga. A conservação deve conferir o trabalho normal, a HE paga e a cauda trabalhada pendente como parcelas distintas de minutos. `app/ponto/motor_calculo_v2.py:282,3276-3296`.

## 5. HE e noturno adicionais

Existem dois aumentos explicitamente previstos pelo contrato.

- Na pausa fixa parcialmente alcançada, o caso C71 entrega 450 trabalhados, 30 descontados e 90 HE, preservando 60 fora da janela. Há aval expresso para o desconto parcial e o excedente normal. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:380`, `app/docs/PROMPTS.md:3990`.
- Na parte fechada da jornada aberta noturna, R1 passa a pagar o adicional correspondente. O teste exige 360 trabalhados e 180 noturnos. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:81-101`.

Os aumentos indevidos ou inconsistentes identificados são os dos bloqueios 1 e 2. A incidência em colaboradores reais está [nao verificado].

## 6. Publicação L-084

**A linha nova da janela está protegida contra duplicação pelos dois ramos.** A pontualidade prevalece, e as demais linhas conservam sua ordem relativa. `app/ponto/motor_calculo_v2.py:1845-1873,2322-2343`.

A lista e as pendências são reiniciadas por cálculo. A composição mensal usa o dia do juiz e mantém as referências dos períodos. `app/ponto/motor_calculo_v2.py:2620,2743-2744,2839-2857`.

| Leitor | Resultado |
|---|---|
| `cxr_na_lista` | Aceita `causa` e os campos da L-084, filtra a competência e conta repetidos. `app/ponto/services/cxr_na_lista.py:30,79-113`. |
| Espelho | O filtro de chegada acima do teto exige a causa específica. `app/ponto/services/espelho.py:1319-1321`. |
| `janela_he` | `pontas_do_relato` exige a expressão `janela de HE` na causa. `l084_do_dia` fica fora. `app/ponto/janela_he.py:355-360`. |
| `e6_oraculo` | Consome o conjunto dos dias publicados. `app/ponto/management/commands/e6_oraculo.py:170-171,194-195`. |

Os testes cobrem precedência, dois pares, madrugada, ausência de mapa e ausência de nova pendência. `app/ponto/tests/test_l084_acusa_com_dia.py:65,85,112,137`.

Ressalva F3. A unicidade absoluta de todas as acusações de pontualidade do mesmo dia permanece sem garantia. Equivalência monetária de toda a frota nessa mudança [nao verificado].

## 7. As cinco asserções antigas de x_11

| Nº | Conta pela regra | Conferência na f11 |
|---|---|---|
| 37 | 721 − 60 = 661 min. Uma casa decimal = 11,0 h. | **Correta.** Fotografia 12,0, autoridade 11,0, igualdade com payload preservada. `app/api/tests/test_espelho_app_fonte_e_geometria.py:98,120-124`. |
| 38 | Assumido (420 − 60) ÷ 52,5 = 6,857142857 h. Folga 420 ÷ 52,5 = 8 h. | **Correta.** CLT explícita e controle adicional do turno normal com os mesmos marcos. `app/ponto/tests/test_o10b_editar_dia_troca.py:75-89,188-198`. |
| 39 | Fatia A 480 ÷ 52,5 = 9,14. Fatia B 420 ÷ 52,5 = 8,00. Soma 17,14. | **Correta.** Preserva a rejeição de 16,00. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99,203-209`. |
| 40 | PDF deve entregar 17,14, pela mesma conta. | **Correta.** `app/ponto/tests/test_regua_por_fatia_na_janela.py:223-224`. |
| 42 | Prorrogação ligada 480 ÷ 52,5 = 9,14. Desligada 420 ÷ 52,5 = 8,00. | **Correta.** Conserva a pergunta da lavra única. `app/chamados/tests/test_o317_b1_lavra_unica.py:669-673,691,709`. |

As cinco expectativas têm fundamento na L-020, L-032 e L-035. `app/docs/LEIS.md:71,82,85`.

Outras alterações dos selos antigos:

- Déficit de um minuto passa a ser indenizado por força do complemento da L-031. `app/ponto/tests/test_intra_tolerancia.py:19`, `app/docs/LEIS.md:80`.
- O selo do mínimo cadastral acompanha a chamada até o juiz e continua exigindo o piso legal. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:201-206`.
- O selo do escritor noturno passa a exigir o transporte do abatimento decidido. `app/ponto/tests/test_noturno_sitio_unico.py:154-158`.
- A alteração da catraca de 9/54 para 8/53 registra a mudança da composição. A contagem independente e a mordida da catraca inteira estão [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:134-136,537,563`.

A expectativa de B1 com flag verdadeira merece tratamento próprio, pelo bloqueio 3. `app/ponto/tests/test_intervalo_nucleo_f2.py:168-172`.

## 8. Exportadas, guarda, batidas e banco

A mudança financeira alcança o fechamento pelos escritores existentes de `DiaPago`. `app/ponto/services/fechamento.py:1514-1544`, `app/ponto/services/dia_pago.py:202-208,356-365`.

A guarda da competência 09 permanece definida e reconfirmada no caminho de escrita. `app/ponto/services/fechamento.py:39-45,1106-1130`.

Competência entregue fora de `GUARDA_COMPETENCIA` pode passar pelo recálculo vigente da L-113. A integridade das exportadas exige comprovação no DIFF. `app/ponto/services/fechamento.py:755-774,1932-1944`.

O juiz financeiro consulta perguntas validadas. A consulta localizada é de leitura. `app/ponto/juiz_batida.py:483-499`. Alterações efetivas em batidas, atas, banco ou exportadas em produção [nao verificado].

## 9. DIFF obrigatório na sombra de 10, 11 e 12

A comparação deve usar os períodos do fechamento e os pares da autoridade. A opção `--intervalos-f5` publica R1/R2 e uma ponta quando essa alimentação está presente. `app/ponto/management/commands/diff_calculador.py:50-61,301,440-467,539-570`.

Separar por empresa, competência, colaborador, dia do juiz, dono e rubrica:

1. **B1 fixa** integral, parcialmente alcançada e fora da presença. `app/ponto/juiz_batida.py:479-480,285-322`.
2. **B1 duração/R2** diurno, misto, inteiramente noturno, base insuficiente, cauda diurna e dia até quatro horas. `app/ponto/juiz_batida.py:262-272,343-356`.
3. **Pausa batida** déficit exato, segundos reais, duas marcas abaixo do piso e múltiplas pausas. `app/ponto/juiz_batida.py:505-518,294-322`.
4. **Uma ponta** com e sem validação, base até 240, 241–360 e acima de 360, flag verdadeira e falsa. `app/ponto/juiz_batida.py:313-318,481-501`.
5. **R1** crédito novo, parcela anteriormente paga, conflito, composição recusada e HE preservada após recomposição. `app/ponto/motor_calculo_v2.py:2920-3008`.
6. **Conservação** L-084, folga, véspera, ausência de vínculo, perfil divergente e famílias reservadas. `app/ponto/juiz_batida.py:867-936,968-974`.
7. **Financeiro** trabalhado, base da HE, pendente, HE50, HE100, splits noturnos, adicional noturno, indenização, pontualidade, DSR e banco. `app/ponto/motor_calculo_v2.py:282,317-364,3731-3820`.
8. **Competência entregue e guarda**, incluindo equivalência do gravado anterior e posterior. `app/ponto/services/fechamento.py:39-55,755-774`.

O dado de x_11 registra historicamente 2.853 dias R2 e redução de 171.180 minutos nas três competências. A reprodução desse universo na f11 está [nao verificado].

**Conclusão:** a retirada da tolerância na f11 está fundamentada pelos caminhos de produção localizados. Os três bloqueios restantes envolvem recomposição financeira, distribuição noturna e cumprimento literal da flag. `app/ponto/juiz_batida.py:270-272,316-318`, `app/ponto/motor_calculo_v2.py:2992-2998`, `app/docs/PROMPTS.md:3700`.

A inteira, a prova na sombra e o opus final permanecem [nao verificado].

_4839 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
