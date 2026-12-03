# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 18:38** · publicado em **03/12/2026 18:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 18:38 · sessao 9db96cae2478 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

| item | sítio | prova |
|---|---|---|
| 1. Cadeia dos 34 pares | `logs/ABONO-X-SAIDA-ANTECIPADA/` | O relato registra `diff_roteiro/r.rc` (14:54) → `diff_frota22/r.rc` (15:14), com `comparacao.txt` de 45 linhas → `diff_frota22_tri/r.rc` (15:21), com 34 mudanças em `fm.minutos_abonados` e soma de −8.167,66 min. [RELATO.md:256](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:256) · [RELATO.md:248](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:248) · [RELATO.md:237](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:237) |
| 1. Entradas efetivas e metadados | `diff_roteiro/`, `diff_frota22/`, `diff_frota22_tri/` | O `find` retornou `No such file or directory` nos três diretórios. Caminhos dos arquivos efetivamente lidos, tamanhos em bytes e `mtime` [nao verificado]. |
| 2(a). Contagem por campo | `DIFF-FROTA/{antes_11,depois_11,antes_12,depois_12}.json` | Rodei o comando do anexo com `stderr` visível. Saída: `FileNotFoundError: [Errno 2] No such file or directory: 'logs/ABONO-X-SAIDA-ANTECIPADA/DIFF-FROTA/antes_11.json'`. Código de saída 1, `stdout` vazio. O `stat` retornou `No such file or directory` para os quatro caminhos. |
| 2(b) e 3(b). Contagem e reprodução | Entradas da `diff_frota22_tri` | Sem execução em (b). O `find` falhou nos diretórios da cadeia e o relato registra o total histórico. Contagem por campo e reprodução dos 34 pares [nao verificado]. [RELATO.md:237](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:237) |
| 3(a). Divergência publicada | `DIFF-FROTA` de 26/11 e `diff_frota22_tri` | Segundo `r_dia_c8.md`, item 1, o DIFF de 26/11 publicou zero mudanças em `minutos_abonados` para 11 e 12, com mudanças em atraso e saída antecipada. A cadeia dos 34 também registra atividade na competência 10. Identidade das entradas, igualdade integral dos dumps e causa da divergência [nao verificado]. [RELATO.md:1102](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:1102) · [RELATO.md:248](/home/ronald/codex_ws/cb6b3398929cf9d04a3a15abc93fba01f9e97e04/app/docs/RELATO.md:248) |

CAUSA: outra ([nao verificado] para a divergência histórica; entradas indisponíveis para reprodução) | prova: app/docs/RELATO.md:237,248,1102 e saídas de `find` e `stat` acima

## 03/12 18:38 · sessao 41cde8bb0eb2 · ESCALA-NAO-DESCREVE · construtor · origem=Code

Entreguei a cura e o relato em [r.md](/home/ronald/wt-codex-escala-nao-descreve-144940/app/r.md:1).

- **Caso 3.** O `DoesNotExist` vinha da fixture: a ata já tinha sido relavrada, mas a folga sem batidas podia deixar apenas a linha de ajuste da competência. O teste agora usa um dia batido, mantém a consulta estrita por `DiaPago` e verifica que a ata muda antes do recálculo. [Causa e correção](/home/ronald/wt-codex-escala-nao-descreve-144940/app/r.md:3) [nao verificado]
- **Caso 8.** O Plano individual e em lote mostra quem editou, quando e o que muda. O aceite do DIFF habilita a edição pela porta existente, com trilha L-007 e Pauta DP quando o cálculo muda. [Resumo do diff](/home/ronald/wt-codex-escala-nao-descreve-144940/app/r.md:9)
- **Verificação.** A tentativa de RED anterior à implementação e a rodada das quatro suítes pararam antes da coleta por falta de `django.core`. As sondas em memória reproduziram o efeito dos dois mutantes. RED, GREEN e morte dos mutantes no Django **[nao verificado]**. [Execuções e mutantes](/home/ronald/wt-codex-escala-nao-descreve-144940/app/r.md:16)

LEI-AKITA: origem=escala/folgas.py:416 e ponto/portas/celula.py:586, testemunha=ESPELHO-ONLINE-0312-1810 item 3 (literal do brief) + docs/CORTES.md:658 + docs/LEIS.md:65, RED=escala/tests/test_folga_alcanca_o_dia.py:323 e escala/tests/test_folga_alcanca_o_dia.py:348, quem-mais-le=toggle e lote em escala/views_plano_folgas.py:159 e escala/views_plano_folgas.py:227, diálogo em templates/escala/plano_folgas.html:158, declaração em ponto/services/declarar_dia.py:191, feriado em ponto/views.py:3636 e troca em ponto/portas/celula.py:754, juizes novos=0, padrao=Single Writer Principle (docs/GLOSSARIO.md:12)

## 03/12 18:36 · sessao 303169643623 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

| item | sítio | prova |
|---|---|---|
| 1. Origem dos 34 pares e de −8167,66 min | `app/docs/RELATO.md:232,243,251` · `dia_c7/diagnostico.py:16–23` | A referência vem da triagem `diff_frota22_tri`. O RELATO registra 34 mudanças em `fm.minutos_abonados`, somando −8167,66 min, com −307 min para o colab 42 em 11/2026. A cadeia registrada é `diff_roteiro/r.rc` → `diff_frota22/r.rc` e `comparacao.txt` de 45 linhas → `diff_frota22_tri/r.rc`. O comando literal e os JSON de entrada dessa rodada estão [nao verificado]. A rodada inclui a comp. 10, mas a divisão dos 34 por competência está [nao verificado]. |
| 1. Medida do `DIFF.md` anexado | `DIFF.md`, trechos “ANTES”, tabelas de 11 e 12 e “Prova sombra / nada gravado” · `app/docs/RELATO.md:1097` | A medida de 26/11 rodou `recalcular_fechamento_mes(mes, 2026, empresa_id=e, somente_leitura=True)` na sombra, para as empresas 2, 3 e 4, em `transaction.atomic()` com rollback. O anexo identifica `bin/sombra.sh --rodar` como executor. O nome do script passado ao comando está [nao verificado]. O conjunto informado é `DIFF-FROTA/{antes_11,depois_11,antes_12,depois_12}.json`, com resumo em `DIFF.md` e evidência de parciais em `evidencia_parciais.out`. As duas tabelas publicam zero mudanças em `minutos_abonados`. Os movimentos publicados são em atraso e saída antecipada. |
| 2. Chave, campo e filtro | `dia_c7/diagnostico.py:62–126` | O leitor percorre `dump["dados"]`. Monta `(empresa, colab_id, ano, mes)` com o ID na chave JSON e os demais valores no registro, validando a competência contra o topo. Lê `registro["minutos_abonados"]` como `Decimal` ou `None`. Conta só chaves comuns com dois valores numéricos diferentes e soma `obra − antes`. Iguais são pulados. Chaves exclusivas e transições com `null` têm contadores próprios. |
| 3. Causa e alcance | `dia_c7/sonda.err:1–3` · `dia_c7/diagnostico.py:91–126,149–159` · `dia_c7/lanca_sombra.sh:24–31,38–43,72–75` | A sonda publicou zero nas duas competências, sem chaves exclusivas nem transições com `null`. Portanto, o campo lido coincidiu para cada chave dos arquivos que ela abriu. Um campo ausente em registro lido interromperia o acesso direto da linha 91. A divergência está na referência usada pelo diagnóstico: ele aplicou o total da `diff_frota22_tri` à leitura de quatro entradas configuráveis. A identidade histórica dessas entradas com os quatro arquivos de 26/11 está [nao verificado]. O hash do FM publicado no `DIFF.md`, trecho “Prova sombra / nada gravado”, cobre sete colunas e deixa `minutos_abonados` fora. A igualdade integral dos quatro dumps e do estado do FM está [nao verificado]. |
| 4. Como interpretar a contagem | Comando abaixo · `dia_c7/diagnostico.py:96–131` · `DIFF.md`, tabelas de 11 e 12 | `minutos_abonados` com `sem_campo=0`, `transicoes_null=0`, `mudam=0` e zero chaves exclusivas reproduz o zero nos arquivos testados. Se atraso ou saída tiver `mudam>0`, há registros diferentes nesses mesmos pares de dumps. Se `minutos_abonados` tiver `mudam>0`, esses arquivos produzem deltas e a reprodução diverge da sonda. `sem_campo>0` identifica campo ausente, `transicoes_null>0` identifica mudança excluída do delta numérico e chaves exclusivas indicam universos diferentes. Erro de leitura ou formato deixa a competência sem resultado [nao verificado]. Execute também com os quatro caminhos efetivos de `TRI_C6_*`, se recuperados, na mesma ordem. |

```bash
d=logs/ABONO-X-SAIDA-ANTECIPADA/DIFF-FROTA
setsid --wait python3 -I -B -c '
import json
import sys
from decimal import Decimal

def objeto(pares):
    resultado = dict(pares)
    assert len(resultado) == len(pares)
    return resultado

def ler(caminho, mes):
    with open(caminho, encoding="utf-8") as arquivo:
        dump = json.load(arquivo, parse_float=Decimal, object_pairs_hook=objeto)
    assert (dump["ano"], dump["mes"]) == (2026, mes)
    foto = {}
    for cid, registro in dump["dados"].items():
        assert cid.isascii() and cid.isdecimal()
        chave = (registro["empresa"], int(cid), registro["ano"], registro["mes"])
        assert chave[0] > 0 and chave[1] > 0
        assert chave[2:] == (2026, mes) and chave not in foto
        foto[chave] = registro
    return foto

for mes, a, b in ((11, *sys.argv[1:3]), (12, *sys.argv[3:5])):
    antes, depois = ler(a, mes), ler(b, mes)
    comuns = antes.keys() & depois.keys()
    print(mes, "comuns", len(comuns),
          "so_antes", len(antes.keys() - depois.keys()),
          "so_depois", len(depois.keys() - antes.keys()))
    for campo in ("minutos_abonados", "horas_atraso", "horas_saida_antecipada"):
        ausentes = sum(campo not in r for foto in (antes, depois) for r in foto.values())
        pares = [(antes[k][campo], depois[k][campo]) for k in comuns
                 if campo in antes[k] and campo in depois[k]]
        nulos = sum((x is None) != (y is None) for x, y in pares)
        mudam = sum(Decimal(str(x)) != Decimal(str(y)) for x, y in pares
                    if x is not None and y is not None)
        print(mes, campo, "sem_campo", ausentes, "transicoes_null", nulos, "mudam", mudam)
' "$d/antes_11.json" "$d/depois_11.json" "$d/antes_12.json" "$d/depois_12.json" 2>/dev/null
```

HIPOTESE: c | prova: app/docs/RELATO.md:232,1097 e dia_c7/diagnostico.py:16–23,96–126

## 03/12 18:32 · sessao ee0320d557d2 · E4C-F5-82-FALTA · construtor · origem=Code

Escrevi o [teste c24](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82_falta.py:11). Ele exige que a guarda recuse a correção quando a disputa eleita, relida sob a trava, já atingiu o limite e `self` ainda tem o contador antigo. [nao verificado]

A sonda em memória passou com `eleita`, falhou na asserção de negócio com `MUT_C23_SELF_NA_ELEITA` e passou após a retirada do mutante. A execução dos quatro módulos parou com `ModuleNotFoundError: No module named 'django.core'`. O resultado da suíte e da trava no banco fica [não verificado]. [Saídas e veredito em r.md](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/r.md:7) [nao verificado]

LEI-AKITA: origem=app/chamados/models.py:2495, testemunha=DisputaSupervisao.permite_correcao_no_cartao na eleita (app/chamados/models.py:2468), RED=test_RED_c24_disponibilidade_rele_a_eleita_sob_a_trava (app/chamados/tests/test_e4c_f5_82_falta.py:11), quem-mais-le=D1 antes e sob a trava (app/chamados/models.py:2547 e app/chamados/models.py:2569) + cartão Web (app/chamados/services/fio.py:526 e app/templates/chamados/partials/_card_atendimento.html:199) + API v2 (app/api/views.py:1164), juizes novos=0, padrao=fonte unica

## 03/12 18:31 · sessao e583eff0ba8e · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

O [r.md](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-175612/app/r.md:1) contém o caso, as duas saídas do teste e a linha LEI-AKITA. [nao verificado]

O teste novo passou com o código atual (`rc=0`). Com `MUT_C9_SEM_FILTRO_MOTIVO`, falhou (`rc=1`) porque `espelho_nunca_bateu` recebeu `(41, 42)` onde esperava `()`. O controle de cobrança indevida passou nas duas execuções. O export foi restaurado byte a byte. (`app/ponto/tests/test_os6_lastro_sem_banco.py:49`, `app/folha/export.py:1412`, `app/r.md:9`)

O módulo sem banco passou com 3 testes. Os dois módulos de folha pararam na importação de `django.contrib` e `freezegun`, respectivamente. Seus testes ficam [nao verificado]. (`app/r.md:53`)

## 03/12 18:28 · sessao ae489538c8f6 · FIO-DUP · construtor · origem=Code

RESUMO — FIO-DUP c10 restaurou [fecho_runtime.py](/home/ronald/wt-codex-fio-dup-143112/app/chamados/services/fecho_runtime.py:146) à base `c4b20682b` e corrigiu os dois textos sobre a recusa exclusiva do gate de `disputa_supervisao`. [juizes.py](/home/ronald/wt-codex-fio-dup-143112/app/chamados/juizes.py:2717) · [JUIZES.md](/home/ronald/wt-codex-fio-dup-143112/app/docs/JUIZES.md:113)

**LEI-AKITA** — origem=`app/ponto/services/cartorio.py:1706/1722` e gate=`app/chamados/models.py:742`, quem-mais-le=`app/chamados/models.py:745`, `app/ponto/supra_juiz.py:588`, `app/chamados/juizes.py:2729` e os chamadores de `transicionar_com_pauta` no censo abaixo, padrao=juiz unico (`app/docs/GLOSSARIO.md:12`).

| Item | Sítio | Prova | rc |
|---|---|---|---|
| 1 | `app/chamados/services/fecho_runtime.py:146` | Antes da restauração, `git grep -w condicao_do_ato` encontrou apenas a implementação; os sítios alterados do cartório passavam `ato=` em `app/ponto/services/cartorio.py:1706/1722`. Depois da restauração, `git diff c4b20682b -- app/chamados/services/fecho_runtime.py` ficou vazio. | 0 |
| 2 | `app/chamados/juizes.py:2717/2729` | A comparação por AST mostrou alteração apenas na docstring. O filtro está em `:2729`; a categoria e a escrita do motivo estão em `app/chamados/models.py:742/757`. | 0 |
| 3 | `app/docs/JUIZES.md:113` | O texto registra que os dois fechos passam por `reconciliar` e que a recusa na trilha e no fio vem do gate de `disputa_supervisao`. `app/ponto/services/cartorio.py:1706/1722`, `app/chamados/models.py:742/749/757/764`. | 0 |
| 4 | `app/ponto/services/cartorio.py:1706/1722` | LEI-AKITA e censo de 55 chamadas no código de aplicação, em 33 arquivos, listados abaixo. | 0 |
| `py_compile` | `app/chamados/juizes.py:2717`, `app/chamados/services/fecho_runtime.py:146` | Compilação dos dois arquivos Python editados com a escrita de bytecode interceptada. | 0 |
| Ruff | `app/chamados/juizes.py:2717`, `app/chamados/services/fecho_runtime.py:146` | Os dois arquivos passaram com o Ruff 0.17.4 disponível no cache. A versão fixada em `app/requirements.txt:34` ficou [nao verificado]. | 0 |
| `chamados.tests.test_e4b_c12_selo` | `app/chamados/tests/test_e4b_c12_selo.py:21` | 11 testes passaram. | 0 |
| `chamados.tests.test_e4b_c12_base_sitio_mudou` | `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19` | 5 testes passaram. | 0 |
| `chamados.tests.test_laco_hx_x_bug31` | `app/chamados/tests/test_laco_hx_x_bug31.py:24/45` | A tentativa parou na importação de `django.conf`. Resultado do módulo [nao verificado]. | 1 |
| `ponto.tests.test_fechar3_troca_escala_gate` | `app/ponto/tests/test_fechar3_troca_escala_gate.py:16/30` | A tentativa parou na importação de `django.conf`. Resultado do módulo [nao verificado]. | 1 |
| `chamados.tests.test_o168_fechadores_fora_do_gate` | `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:22/169/189` | A tentativa nativa parou na importação de `django.conf`. Os 9 testes passaram com `unittest.TestCase` e `FORA_DE_PIPELINE` lido por AST. | 1 nativo, 0 por AST |
| `chamados.tests.test_fio_disputa_resolvido` | `app/chamados/tests/test_fio_disputa_resolvido.py:1/22` | A tentativa parou na importação de `django.conf`. Resultado do módulo [nao verificado]. | 1 |
| `ponto.tests.test_selo_chokepoint_escrita` | `app/ponto/tests/test_selo_chokepoint_escrita.py:61/322` | A tentativa parou na importação de `django.conf`. Resultado do módulo [nao verificado]. | 1 |
| `ponto.tests.test_os6_turno_aberto_saida` | `app/ponto/tests/test_os6_turno_aberto_saida.py:90` | 8 testes passaram. | 0 |
| RED em memória | `app/chamados/tests/test_os6_relogio_memoria.py:452/493` | O módulo passou com 16 testes. `MUT_pula_guarda_do_pai`, aplicado em memória, fez a asserção de `:493` falhar nos subtestes de origem e destino. | 0 sem mutação, 1 com mutação |

Os RED da c9 e da c7 foram preservados. Os quatro mutantes abaixo têm âncoras únicas e sintaxe válida na cópia. A execução ORM desses mutantes nesta volta fica [nao verificado]. `app/ponto/tests/test_fechar3_troca_escala_gate.py:463/477/495/528`, `app/chamados/tests/test_laco_hx_x_bug31.py:133`, `app/chamados/tests/test_os6_relogio_memoria.py:452`.

**Censo de `git grep -w transicionar_com_pauta`**

- `app/chamados/management/commands/` — `auditar_chamados_orfaos.py:68`, `smoke_chamados.py:135/148/164`.
- `app/chamados/` — `models.py:484`, `reconciliador.py:542/606`, `signals.py:45`.
- `app/chamados/services/` — `acoes_chamado.py:71/110/155/229/241/286/325`, `adesao.py:116/151`, `competencia_trancada.py:209`, `feriado_reavaliar.py:48`, `fio.py:888`, `limbo_folgas.py:102/284/287`, `materializacao.py:1175/1387`, `regularizacao_ext.py:206`, `silencio_ausencia.py:102`.
- `app/colaboradores/` — `services/desligamento.py:187`, `services/feriado_do_posto.py:354`, `services/pos_vinculo.py:43`, `services/vinculo.py:406`, `views.py:2145`.
- `app/escala/management/commands/fechar_avisos_regua_na_lista.py:48`.
- `app/ponto/management/commands/` — `curar_residuo_bug115.py:155`, `detectar_ausencias.py:159/826/837/849`, `detectar_intervalo_ausente.py:139`, `fechar_chamados_meio_periodo.py:110`, `fechar_chamados_vinculo_na_lista.py:58`.
- `app/ponto/services/` — `ausencia.py:841`, `cartorio.py:1034/1587/1605/1626/1706/1722`, `cluster_espurio.py:190`, `cobertura.py:123/319`, `entrada_sincronizada.py:32`, `lastro.py:402`, `triagem_batida.py:598`, `veredito_celula.py:208`.

```json
[
  {
    "nome": "MUT_guarda_em_x",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "                    if transicionar_com_pauta(\n                            x, 'resolvido', None, ato=x.reconciliar):",
    "depois": "                    from ponto.supra_juiz import pode_executar_csf\n                    if pode_executar_csf(x) and transicionar_com_pauta(\n                            x, 'resolvido', None, ato=x.reconciliar):",
    "deve_cair": ["app/ponto/tests/test_fechar3_troca_escala_gate.py:463"]
  },
  {
    "nome": "MUT_guarda_em_y",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "                        _out_dup = [y for y in vivos\n                                    if y is not x and y.status_local in VIVOS\n                                    and y.modulo_origem in CALADOS_POR_ISENCAO\n                                    # a MESMA isencao do laco, pelo MESMO predicado (achado 2 do verificador Codex)\n                                    and not _tem_resposta_do_colab(y.perguntas_que_resolvem.all())\n                                    and transicionar_com_pauta(\n                                        y, 'resolvido', None, ato=y.reconciliar)]",
    "depois": "                        from ponto.supra_juiz import pode_executar_csf\n                        _out_dup = [y for y in vivos\n                                    if y is not x and y.status_local in VIVOS\n                                    and y.modulo_origem in CALADOS_POR_ISENCAO\n                                    # a MESMA isencao do laco, pelo MESMO predicado (achado 2 do verificador Codex)\n                                    and not _tem_resposta_do_colab(y.perguntas_que_resolvem.all())\n                                    and pode_executar_csf(y)\n                                    and transicionar_com_pauta(\n                                        y, 'resolvido', None, ato=y.reconciliar)]",
    "deve_cair": ["app/ponto/tests/test_fechar3_troca_escala_gate.py:477"]
  },
  {
    "nome": "MUT_gate_sem_categoria",
    "arquivo": "app/chamados/models.py",
    "antes": "        if not self.pk or self.categoria != 'disputa_supervisao':\n            return True\n        from ponto.supra_juiz import perguntas_que_seguram_csf",
    "depois": "        if not self.pk:\n            return True\n        from ponto.supra_juiz import perguntas_que_seguram_csf",
    "deve_cair": [
      "app/ponto/tests/test_fechar3_troca_escala_gate.py:463",
      "app/ponto/tests/test_fechar3_troca_escala_gate.py:477"
    ]
  },
  {
    "nome": "MUT_pula_guarda_do_pai",
    "arquivo": "app/chamados/models.py",
    "antes": "        if not self._gate_conversa_do_pai(registrar=registrar, perguntas=perguntas, **corte):\n            self._f1_ancoradas = None\n            return None     # a trilha do DEDUP pendente cai com a recusa: o chamado nao fechou\n",
    "depois": "",
    "deve_cair": [
      "app/ponto/tests/test_fechar3_troca_escala_gate.py:495",
      "app/ponto/tests/test_fechar3_troca_escala_gate.py:528",
      "app/chamados/tests/test_laco_hx_x_bug31.py:133",
      "app/chamados/tests/test_os6_relogio_memoria.py:452"
    ]
  }
]
```

## 03/12 18:26 · sessao feb5e1190289 · ROTA-PISTA-PRIMEIRO · construtor · origem=Code

Implementei a rota c6. Vermelho comprovado sai com `rc 1` sem repetir. Só o smoke Chromium da pista3 refaz uma vez na pista 2. Pedido sem id e infra de pouso após recibo final tentam a outra pista elegível antes da VM. A coleta fica no host do aceite, e a saída do certificador passa inteira. [bin/suite.sh](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/suite.sh:635) · [classificação do resultado](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/suite.sh:790) [nao verificado]

Os três selos pedidos saíram com **rc 0** na cópia: `test_suite_sh.sh`, `test_suite_pista_c16.sh` e `test_suite_pouso_na_pista.sh`. [Execuções](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/r.md:92)

O `r.md` traz a LEI-AKITA, as saídas exatas e os mutantes. Eles preservam o rc remoto, repetem vermelho real, desativam a repetição do Chromium, pulam a outra pista em infra, mandam o pedido sem id direto à VM, cortam a saída do juiz ou removem o host do aceite. O aceite com host e a repetição do Chromium já passavam isoladamente em `711894cda`. As linhas do c5 são [nao verificado]. [Casos para o opus](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/r.md:7) · [RED dos selos](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/r.md:85)

O selo fechado fica para o opus. `cheia/sem_prova` e `cheia/esgota_log` ainda esperam `rc 71`. Com os dublês, ambos concluíram na pista3 com `rc 0`. A execução integral do selo fechado é [nao verificado]. [Selo fechado](/home/ronald/wt-codex-rota-pista-primeiro-180730/bin/r.md:100)

## 03/12 18:25 · sessao c568118092c7 · RAMO2-HERANCA-VAO · construtor · origem=Code

O fechamento agora conta as anomalias pelo dia atribuído pelo pareador, dentro dos dias cobertos por cada fatia. Com corte 21, uma anomalia julgada em 20/11 pertence à competência 11. O corte da empresa e o dia julgado no caso de produção estão [não verificado]. [fechamento.py:405](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/ponto/services/fechamento.py:405) · [teste sintético](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/ponto/tests/test_ramo2_heranca_vao.py:796) [nao verificado]

O teste passou com a cura e falhou por asserção nas duas bases. Os três mutantes também falharam em memória com substitutos do Django. [RED-CERTO](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/r.md:42) [nao verificado]

- Remover o filtro da fatia fez a competência 12 contar anomalias da borda. [fechamento.py:410](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/ponto/services/fechamento.py:410)
- Trocar o filtro da fatia pela janela inteira duplicou uma anomalia entre duas fatias. [fechamento.py:410](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/ponto/services/fechamento.py:410)
- Trocar `t.data_turno` pela data civil da saída deslocou a anomalia noturna da competência 11 para a 12. [adaptador_motor.py:48](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/ponto/adaptador_motor.py:48)

A cura está na árvore de trabalho sobre `6e8c40463`. A proibição inicial de `git commit` prevaleceu. O `r.md` reúne a mensagem com `LEI-AKITA`, o dono de crédito parcial, o comando de leitura da 09 e a matriz RED. Hashes da 09, execução na pista e certificação pelo Code e pelo opus seguem [não verificado]. [r.md](/home/ronald/wt-codex-ramo2-heranca-vao-181357/app/r.md:1)

## 03/12 18:24 · sessao 3091fc0d11fa · RAZAO-DA-SOBRA · construtor · origem=Code

Reapliquei o delta nos quatro arquivos da cópia. O calendário preserva a projeção temporal de C6 da main, vincula as sobras por ocorrência e consulta `dia_aberto_descontada_a_sobra`. [calendario.py:519](/home/ronald/wt-codex-razao-da-sobra-181451/app/colaboradores/services/calendario.py:519)

O censo AST confirmou 137 asserções no módulo do dublê e sete deslocamentos B1. A leitura estática encontrou `classificar_orfas` apenas na lápide e no teste de remoção. [r.md:8](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:8) [nao verificado]

A entrega ficou no diff local, sem commit, conforme a regra inicial. O relatório inclui a linha `LEI-AKITA` e os mutantes por teste, com arquivo, linha e troca. A execução da suíte e dos mutantes fica com a sessão. Certificação e efeito em produção [nao verificado]. [r.md:14](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:14) [nao verificado]

## 03/12 18:13 · sessao 292e52d5eaf8 · RAZAO-DA-SOBRA · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 18:10 · sessao 706c1cac02f9 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

`PARES_ESPERADOS` vale **34**. É uma constante escrita no anexo `diagnostico.py:19`. O relato de `diff_frota22_tri` registra 34 mudanças em `fm.minutos_abonados`, somando −8.167,66 minutos. O relato que aponta para `DIFF-FROTA/DIFF.md` descreve mudanças em saída antecipada e atraso nas competências 11 e 12. A correspondência entre os quatro JSONs montados e o universo dos 34 pares está [nao verificado]. [app/docs/RELATO.md:198](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/docs/RELATO.md:198) [app/docs/RELATO.md:1063](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/docs/RELATO.md:1063)

| Medida pedida | Resultado |
|---|---|
| Pares com delta em 11/2026 | [nao verificado] |
| Pares com delta em 12/2026 | [nao verificado] |
| Total de pares com delta nos dumps | [nao verificado] |
| IDs no DIFF fora dos deltas dos dumps | [nao verificado] |
| IDs nos deltas dos dumps fora do DIFF | [nao verificado] |

Os quatro JSONs e a lista integral dos 34 pares ficaram indisponíveis na cópia. A mensagem fornecida indica que a guarda de contagem disparou, com o número observado [nao verificado]. `sonda.err:1` (anexo), `lanca_sombra.sh:24–31` (anexo).

O texto completo abaixo preserva o JSON de `antes` para `obra` e publica `CONTAGENS` e `DIFERENCAS` antes do veredito. `CHAVES_DIFF` fica em `None` até haver a lista integral de chaves do DIFF. O lançador fornecido aponta para `dia_c6` na linha 11. Para executar o texto no destino pedido, o lançador de `dia_c7` precisa apontar `sonda` para `dia_c7`. Execução na sombra [nao verificado]. `lanca_sombra.sh:11,71–94` (anexo), `diagnostico.py:23,129,380` (texto abaixo).

```python
import io
import json
import logging
import os
import sys
from collections import Counter
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from hashlib import sha256
from zoneinfo import ZoneInfo

INCERTO = "[nao verificado]"
ZERO = Decimal("0")
CENTESIMO = Decimal("0.01")
PARES_ESPERADOS = 34  # Anexo diagnostico.py:19 e app/docs/RELATO.md:198.
TOTAL_DIFF = Decimal("-8167.66")  # app/docs/RELATO.md:198.
REFERENCIA = (4, 42, 2026, 11)  # Anexo diagnostico.py:18.
DELTA_REFERENCIA = Decimal("-307")  # app/docs/RELATO.md:198.

# Preencher somente com a lista integral do diff_frota22_tri.
# Cada chave tem a forma (empresa_id, colab_id, ano, mes).
CHAVES_DIFF = None


class Falha(RuntimeError):
    pass


def numero(valor):
    resultado = Decimal(str(valor))
    if not resultado.is_finite():
        raise Falha("minutos fora do dominio numerico")
    return resultado


def minutos(valor):
    return None if valor is None else format(numero(valor), "f")


def inteiro_fm(valor):
    if type(valor) is int:
        return valor
    if (
        isinstance(valor, Decimal)
        and valor.is_finite()
        and valor == valor.to_integral_value()
    ):
        return int(valor)
    raise Falha("valor nao inteiro na chave FM ou na competencia do dump")


def objeto_fm(pares):
    objeto = {}
    for chave, valor in pares:
        if chave in objeto:
            raise Falha("chave JSON repetida no dump FM")
        objeto[chave] = valor
    return objeto


def ler_dump_fm(caminho_11, caminho_12):
    foto = {}
    competencias = set()
    for mes_esperado, caminho in ((11, caminho_11), (12, caminho_12)):
        with open(caminho, encoding="utf-8") as arquivo:
            dump = json.load(arquivo, parse_float=Decimal, object_pairs_hook=objeto_fm)
        if not isinstance(dump, dict) or not isinstance(dump.get("dados"), dict):
            raise Falha("dump FM fora do formato esperado")

        ano_topo = inteiro_fm(dump["ano"])
        mes_topo = inteiro_fm(dump["mes"])
        if mes_topo != mes_esperado:
            raise Falha("mes do topo do dump FM diverge do mes esperado")
        date(ano_topo, mes_topo, 1)
        competencias.add((ano_topo, mes_topo))
        for colab_id, registro in dump["dados"].items():
            if not colab_id.isascii() or not colab_id.isdecimal():
                raise Falha("colab_id invalido no dump FM")
            if not isinstance(registro, dict):
                raise Falha("registro fora do formato esperado no dump FM")
            empresa = inteiro_fm(registro["empresa"])
            cid = int(colab_id)
            ano = inteiro_fm(registro["ano"])
            mes = inteiro_fm(registro["mes"])
            if (ano, mes) != (ano_topo, mes_topo):
                raise Falha("competencia do registro FM diverge do topo do dump")
            chave = empresa, cid, ano, mes
            if empresa <= 0 or cid <= 0 or chave in foto:
                raise Falha("chave FM invalida ou repetida")
            valor = registro["minutos_abonados"]
            foto[chave] = None if valor is None else numero(valor)
    return foto, competencias


def medir_dumps(contagens, diferencas):
    antes, comps_antes = ler_dump_fm("/fm-antes-11.json", "/fm-antes-12.json")
    obra, comps_obra = ler_dump_fm("/fm-obra-11.json", "/fm-obra-12.json")

    deltas = {}
    com_null = []
    for par in sorted(antes.keys() & obra.keys()):
        valor_antes, valor_obra = antes[par], obra[par]
        if valor_antes == valor_obra:
            continue
        if valor_antes is None or valor_obra is None:
            com_null.append(par)
            continue
        deltas[par] = valor_obra - valor_antes

    por_comp = Counter(par[2:] for par in deltas)
    contagens.update(
        pares_dumps=len(deltas),
        pares_dumps_por_competencia={
            f"{ano:04d}-{mes:02d}": por_comp[ano, mes]
            for ano, mes in sorted(comps_antes | comps_obra)
        },
        soma_delta_fm=minutos(sum(deltas.values(), ZERO)),
        delta_fm_id_42=minutos(deltas.get(REFERENCIA)),
    )
    diferencas.update(
        chaves_apenas_antes=sorted(antes.keys() - obra.keys()),
        chaves_apenas_obra=sorted(obra.keys() - antes.keys()),
        transicoes_com_null=com_null,
    )
    return deltas


def medir_diferencas(deltas, diferencas):
    if CHAVES_DIFF is None:
        return

    chaves = set()
    for chave in CHAVES_DIFF:
        empresa, cid, ano, mes = chave
        if any(type(valor) is not int or valor <= 0 for valor in chave):
            raise Falha("chave invalida na lista do DIFF")
        date(ano, mes, 1)
        chaves.add((empresa, cid, ano, mes))
    if len(chaves) != len(CHAVES_DIFF) or len(chaves) != PARES_ESPERADOS:
        raise Falha("lista do DIFF deve conter as 34 chaves distintas")

    diferencas.update(
        diff_fora_dos_dumps=sorted(chaves - deltas.keys()),
        dumps_fora_do_diff=sorted(deltas.keys() - chaves),
    )


def divergencia(deltas, diferencas):
    if diferencas["chaves_apenas_antes"] or diferencas["chaves_apenas_obra"]:
        return "universos dos dumps FM divergem"
    if diferencas["transicoes_com_null"]:
        return "delta FM envolve NULL e a regra do DIFF esta [nao verificado]"
    if len(deltas) != PARES_ESPERADOS:
        return "contagem de pares dos dumps diverge da referencia do DIFF"
    if deltas.get(REFERENCIA) != DELTA_REFERENCIA:
        return "delta FM do ID 42 em 11/2026 diverge da referencia"
    if sum(deltas.values(), ZERO).quantize(CENTESIMO) != TOTAL_DIFF:
        return "soma dos deltas dos dumps diverge da referencia do DIFF"
    if CHAVES_DIFF is not None and (
        diferencas["diff_fora_dos_dumps"] or diferencas["dumps_fora_do_diff"]
    ):
        return "conjuntos de pares dos dumps e do DIFF divergem"
    return None


def candidatos_relavra(fech, celulas, agora):
    from django.utils import timezone
    from escala.utils import montar_grade_prevista_periodo
    from folha.export import competencia_entregue
    from ponto.turnos import batidas_apuraveis

    colab = fech.colaborador
    hoje = timezone.localtime(agora).date()
    datas = sorted(dia for dia in celulas if dia < hoje)
    if not datas or competencia_entregue(colab.empresa_id, fech.mes, fech.ano):
        return set()

    d0, d1 = datas[0], datas[-1]
    ini = timezone.make_aware(datetime.combine(d0 - timedelta(days=1), time.min))
    fim = timezone.make_aware(datetime.combine(d1 + timedelta(days=3), time.min))
    batidas = list(batidas_apuraveis(colab, ini, fim - timedelta(microseconds=1)))
    ref = d1 + timedelta(days=1)
    grade = montar_grade_prevista_periodo(
        colab, batidas, dias=(d1 - d0).days + 2, ref=ref, agora=agora,
    )
    por_data = {
        ref - timedelta(days=i): dia
        for i, dia in enumerate(grade["dias"])
    }
    if not set(datas) <= por_data.keys():
        raise Falha("grade da jornada incompleta")
    return {
        dia for dia in datas
        if (por_data[dia].get("minutos_abonados") or 0) > 0
    }


def retrato_dia(dia, ata, abono, realizado_fm):
    tipo = dia["tipo_dia"]
    cobertura = dia.get("cobertura_parcial")
    periodo = dia.get("periodo_parcial")
    if tipo not in {
        "trabalho", "ausencia", "falta", "folga", "indefinido",
        "fora_vinculo", "sem_celula",
    }:
        raise Falha("tipo de dia fora do dominio esperado")
    if periodo not in (None, "sem_periodo", "dentro", "fora", "nao_sei"):
        raise Falha("periodo parcial fora do dominio esperado")
    return {
        "tipo_dia": tipo,
        "cobertura_parcial": None if cobertura is None else bool(cobertura),
        "periodo_parcial": periodo,
        "ata.minutos_abonados_presente": "minutos_abonados" in ata,
        "ata.minutos_abonados": minutos(ata.get("minutos_abonados")),
        "previsto": minutos(dia["minutos_previstos"]),
        "realizado": minutos(dia["minutos_realizados"]),
        "realizado_fm": minutos(realizado_fm),
        "abono": minutos(abono),
    }


def coletar(lado, deltas, agora):
    from escala.models import CelulaDia
    from folha.export import grade_do_fechamento, janela_competencia
    from ponto.models import FechamentoMensal
    from ponto.services.dia_pago import por_dia_da_grade

    linhas = []
    insumos = []
    for par in sorted(deltas, key=lambda chave: (chave != REFERENCIA, chave)):
        empresa, cid, ano, mes = par
        fech = FechamentoMensal.objects.select_related("colaborador__empresa").get(
            colaborador__empresa_id=empresa, colaborador_id=cid, ano=ano, mes=mes,
        )
        ini, fim = janela_competencia(fech.colaborador.empresa, mes, ano)
        celulas = {
            dia: (pk, trabalha, ata)
            for dia, pk, trabalha, ata in CelulaDia.objects.filter(
                colaborador_id=cid, data__range=(ini, fim),
            ).values_list("data", "pk", "trabalha", "ata")
        }
        insumos.append([
            par, fech.pk, fech.minutos_abonados,
            [(dia.isoformat(), *celulas[dia]) for dia in sorted(celulas)],
        ])

        grade = grade_do_fechamento(fech)
        abono, _, realizado_fm = por_dia_da_grade(grade)
        dias = {dia["data"]: dia for dia in grade["dias"]}
        datas = {ini + timedelta(days=i) for i in range((fim - ini).days + 1)}
        if dias.keys() != datas or len(dias) != len(grade["dias"]):
            raise Falha("grade do FM incompleta ou com data repetida")
        candidatos = candidatos_relavra(fech, celulas, agora) if lado == "obra" else set()

        for dia in sorted(datas):
            ata = celulas[dia][2] if dia in celulas else None
            foto = retrato_dia(
                dias[dia], {} if ata is None else ata,
                abono.get(dia, ZERO), realizado_fm.get(dia),
            )
            if lado == "obra":
                foto["candidato_relavra"] = "S" if dia in candidatos else "N"
            linhas.append((par, dia.isoformat(), foto))

    selo = sha256(json.dumps(insumos, sort_keys=True, allow_nan=False).encode()).hexdigest()
    return {"selo": selo, "linhas": linhas}


def indexar(foto):
    indice = {}
    for (empresa, cid, ano, mes), dia, retrato in foto["linhas"]:
        chave = empresa, cid, dia
        if chave in indice:
            raise Falha("empresa, colab e data repetidos na coleta")
        indice[chave] = ((empresa, cid, ano, mes), retrato)
    return indice


def comparar(foto_antes, foto_obra, deltas_fm, publicar):
    antes = indexar(foto_antes)
    obra = indexar(foto_obra)
    if foto_antes["selo"] != foto_obra["selo"] or antes.keys() != obra.keys():
        raise Falha("FM, atas ou chaves diarias mudaram entre as leituras")

    saidas = []
    somas = dict.fromkeys(deltas_fm, ZERO)
    for (empresa, cid, dia), (par, retrato_obra) in obra.items():
        par_antes, retrato_antes = antes[empresa, cid, dia]
        if par_antes != par:
            raise Falha("competencia mudou entre as leituras")
        _, _, ano, mes = par
        a = numero(retrato_antes["abono"])
        o = numero(retrato_obra["abono"])
        delta = o - a
        somas[par] += delta
        saidas.append(("DIA", {
            "empresa": empresa,
            "colab_id": cid,
            "comp": f"{mes:02d}/{ano}",
            "data": dia,
            "antes": retrato_antes,
            "obra": {k: v for k, v in retrato_obra.items() if k != "candidato_relavra"},
            "abono_antes": minutos(a),
            "abono_obra": minutos(o),
            "delta": minutos(delta),
            "candidato_relavra": retrato_obra["candidato_relavra"],
            "fonte": (
                "app/escala/services/leitor_celula.py:375-440, "
                "app/ponto/services/dia_pago.py:399-437, "
                "app/ponto/services/cartorio.py:1192-1223, antes [nao verificado]"
            ),
        }))

    for (empresa, cid, ano, mes), soma in somas.items():
        delta_fm = deltas_fm[empresa, cid, ano, mes]
        saidas.append(("PAR", {
            "empresa": empresa,
            "colab_id": cid,
            "comp": f"{mes:02d}/{ano}",
            "soma_delta_dias": minutos(soma),
            "delta_fm": minutos(delta_fm),
            "residuo": minutos(soma - delta_fm),
            "fonte": "app/ponto/services/fechamento.py:1181-1183, dumps montados",
        }))

    total = sum(somas.values(), ZERO)
    saidas.append(("TOTAL", {
        "pares": len(somas),
        "soma_delta_dias": minutos(total),
        "soma_delta_fm": minutos(sum(deltas_fm.values(), ZERO)),
        "referencia_fm": minutos(TOTAL_DIFF),
        "residuo": minutos(total - TOTAL_DIFF),
        "fonte": "app/docs/RELATO.md:198, app/ponto/services/fechamento.py:1181-1183",
    }))
    textos = [f"{tipo} {json.dumps(linha, allow_nan=False)}" for tipo, linha in saidas]
    publicar("\n".join(textos))


def coletar_sombra(lado, deltas):
    import django
    from django.conf import settings
    from freezegun import freeze_time

    instante = datetime.fromisoformat(os.environ["TRI_C7_INSTANTE"])
    fuso = ZoneInfo("America/Sao_Paulo")
    if instante.utcoffset() is None or (
        instante.astimezone(fuso).date().isoformat() != os.environ["TRI_C7_DIA"]
    ):
        raise Falha("instante fora do dia da sombra")

    with freeze_time(instante):
        settings.LOGGING_CONFIG = None
        logging.disable(logging.CRITICAL)
        alvo = settings.DATABASES["default"]
        # app/config/settings/sombra.py:29,47-51.
        if (alvo["HOST"], alvo["NAME"]) != ("sombra_db", "sombra"):
            raise Falha("banco fora da sombra")
        opcoes = alvo.setdefault("OPTIONS", {})
        opcoes["options"] = (
            opcoes.get("options", "") + " -c default_transaction_read_only=on"
        ).strip()
        django.setup()
        from django.db import connection, transaction
        from django.utils import timezone
        from django_tenants.utils import schema_context

        with schema_context("juliani"), transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                cursor.execute(
                    "SELECT current_database(), current_schema(), "
                    "current_setting('transaction_read_only')"
                )
                if cursor.fetchone() != ("sombra", "juliani", "on"):
                    raise Falha("banco, schema ou modo da transacao invalido")
            return coletar(lado, deltas, timezone.now())


def executar():
    saida = sys.stdout
    contagens = {
        "pares_dumps": INCERTO,
        "pares_dumps_por_competencia": INCERTO,
        "pares_esperados": PARES_ESPERADOS,
        "soma_delta_fm": INCERTO,
        "soma_referencia_fm": minutos(TOTAL_DIFF),
        "delta_fm_id_42": INCERTO,
        "delta_referencia_id_42": minutos(DELTA_REFERENCIA),
    }
    diferencas = dict.fromkeys((
        "diff_fora_dos_dumps", "dumps_fora_do_diff",
        "chaves_apenas_antes", "chaves_apenas_obra", "transicoes_com_null",
    ), INCERTO)
    medicao_publicada = False

    def publicar(texto):
        print(texto, file=saida, flush=True)

    def publicar_medicao():
        nonlocal medicao_publicada
        if medicao_publicada:
            return
        publicar(f"CONTAGENS {json.dumps(contagens, allow_nan=False)}")
        publicar(f"DIFERENCAS {json.dumps(diferencas, allow_nan=False)}")
        medicao_publicada = True

    def veredito(causa):
        publicar_medicao()
        publicar(
            f"VEREDITO: pares_dumps={contagens['pares_dumps']} "
            f"pares_esperados={PARES_ESPERADOS} causa={causa}"
        )

    def erro(tipo, valor, trilha):
        while trilha.tb_next is not None:
            trilha = trilha.tb_next
        codigo = trilha.tb_frame.f_code
        local = f"{codigo.co_filename}:{trilha.tb_lineno}"
        causa = str(valor) if tipo is Falha else f"falha {tipo.__name__}"
        publicar_medicao()
        publicar(f"FALHA {causa} {local} {INCERTO}")
        veredito(f"{causa} {local} {INCERTO}")

    sys.excepthook = erro
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        if len(sys.argv) != 2 or sys.argv[1] not in ("antes", "obra"):
            raise Falha("lado invalido")
        lado = sys.argv[1]
        deltas = medir_dumps(contagens, diferencas)
        medir_diferencas(deltas, diferencas)
        motivo = divergencia(deltas, diferencas)
        if lado == "antes":
            # null leva o launcher ao lado obra para publicar a divergencia.
            foto = None if motivo else coletar_sombra(lado, deltas)
            publicar(json.dumps(foto, allow_nan=False))
            return 0

        publicar_medicao()
        if motivo:
            veredito(motivo)
            return 1

        foto_antes = json.load(sys.stdin)
        if not isinstance(foto_antes, dict):
            raise Falha("coleta antes ausente ou invalida")
        foto_obra = coletar_sombra(lado, deltas)
        comparar(foto_antes, foto_obra, deltas, publicar)
        causa = "contagem dos dumps coincide com a referencia do DIFF"
        if CHAVES_DIFF is None:
            causa += f" com a igualdade dos conjuntos {INCERTO}"
        veredito(causa)
        return 0


if __name__ == "__main__":
    sys.exit(executar())
```

VEREDITO: pares_dumps=[nao verificado] pares_esperados=34 causa=Os quatro JSONs e a lista integral dos pares do DIFF ficaram indisponíveis para conferência [nao verificado].

## 03/12 18:09 · sessao d11f62233fa9 · - · - · origem=Ronald (tmux)

A fonte da medição é `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True)`, com censo por `universo_da_competencia`. A lista `RUBRICAS` do próprio comando de recálculo contém as 24 grandezas mensais. Some os valores retornados e compare cada ID antes de agregar. Preserve os nulos e conte mudanças de disponibilidade à parte. [app/ponto/services/fechamento.py:444](../../app/ponto/services/fechamento.py#L444) [app/ponto/services/fechamento.py:528](../../app/ponto/services/fechamento.py#L528) [app/ponto/services/fechamento.py:1208](../../app/ponto/services/fechamento.py#L1208) [app/ponto/management/commands/recalcular_fechamento.py:54](../../app/ponto/management/commands/recalcular_fechamento.py#L54)

Se o relatório também trouxer rubricas do Domínio, `montar_linhas_export` aceita os fechamentos destacados, chama o juiz de entrada e aplica o cadastro de rubricas. `partes_da_linha` extrai os valores no formato original. Atrele as matrículas emitidas aos IDs somente em memória e interrompa se uma matrícula emitida tiver mais de um ID na empresa. [app/folha/export.py:224](../../app/folha/export.py#L224) [app/folha/export.py:795](../../app/folha/export.py#L795) [app/colaboradores/models.py:311](../../app/colaboradores/models.py#L311)

Use o molde com flock contínuo, verificação dos hashes Git e do carimbo da sombra, código em bind somente leitura, mesmo instante congelado e transação PostgreSQL `REPEATABLE READ, READ ONLY`. A configuração precisa encontrar `/app/logs` no import, portanto o `tmpfs` do lançador existente resolve o caso da worktree sem esse diretório. [logs/ABONO-X-SAIDA-ANTECIPADA/dia_c6/lanca_sombra.sh:33] [app/config/settings/saas.py:118](../../app/config/settings/saas.py#L118) [bin/simular_folha.sh:47](../../bin/simular_folha.sh#L47)

O resultado mede diferença das duas árvores sobre as atas existentes. O dry-run do cartório lê a coluna vigente e descarta as atas temporárias, enquanto a relavratura e a persistência entram por `apply_`. O efeito pós-relavratura fica [nao verificado]. [obra app/ponto/services/cartorio.py:1152] [obra app/ponto/services/cartorio.py:1197] [obra app/ponto/services/cartorio.py:1960]

## 03/12 18:07 · sessao 3ce9054b58d4 · - · - · origem=Ronald (tmux)

A reversão deve ler `FechamentoMensal` pelo `CAMPOS` canônico, que o próprio fechamento usa, e `DiaPago` pelo `CAMPOS` de lavratura. Preserve identificadores, competência, versão, valores `NULL` e decimais. Inclua os IDs do universo do escritor para identificar ausências de linha no snapshot. Gere o SHA-256 dos bytes exatos de `reversao_antes.json`. [Campos do mensal](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/ponto/management/commands/aplicar_09_corte_b.py:71) [Campos diários](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/ponto/services/dia_pago.py:33) [Universo](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/ponto/services/fechamento.py:444) [Aval do SHA](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/docs/PROMPTS.md:3435)

A sombra pode chamar `recalcular_fechamento_mes` em leitura e passar os objetos a `montar_linhas_export` e `agregar_export_dominio`. Inclua a apuração dos retidos para capturar movimentos que o TXT omite. O `julgar_colab(apply_=False)` conserva a ata gravada, então o efeito pós-relavratura permanece [nao verificado]. [Recálculo](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/fechamento.py:528) [Montagem do TXT](/home/ronald/wt-codex-razao-da-sobra-121013/app/folha/export.py:795) [Agregação](/home/ronald/wt-codex-razao-da-sobra-121013/app/folha/export.py:310) [Retidos](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/folha/management/commands/simular_folha.py:46) [Cartório](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/cartorio.py:1148)

O SHA das exportações deve usar `hash_do_txt`, a mesma função chamada na gravação de `ExportacaoDominio`. [Hash](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/folha/export.py:568) [Registro](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/folha/models.py:174)

Para inicializar Django com as cópias montadas somente para leitura, monte o código em `/codigo` e deixe `/app/logs` em tmpfs sob `/app` da imagem. A configuração cria `/app/logs` na importação e o lançador comum exige o ponto de montagem preexistente quando sobrepõe `/app`. [Configuração](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/config/settings/saas.py:118) [Lançador](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/bin/sombra.sh:180) [Imagem](/home/ronald/codex_ws/a9ad14fcc39f24d713d95c5c2b4917842160f023/app/Dockerfile:8)

## 03/12 18:07 · sessao 01fd53714680 · - · - · origem=Ronald (tmux)

`hash_exportadas.py` deve ler o acervo completo de `ExportacaoDominio`, agrupar por `(empresa_id, ano, mes)` e publicar o SHA-256 de cada revisão, em ordem de PK. A rotina real é `folha.export.hash_do_txt(reg.conteudo)`, usada também na gravação da prova. Para marcar as competências entregues, use `anotar_vigencia` sobre o lote e chame `competencia_entregue(..., exportacoes=grupo)`. Inclua as revisões substituídas e revogadas no manifesto para que sua remoção ou alteração apareça na comparação. `app/folha/models.py:75–102,173–187,203–226`; `app/folha/export.py:568–579,661–699`; `app/folha/services/vigia_txt.py:287–321`.

Mantenha no manifesto somente IDs, competência, hashes e indicadores de vigência, invalidação e presença de cópia. Para conteúdo vazio, o SHA-256 descreve o valor persistido. Os bytes do TXT original ficam [nao verificado] quando a cópia histórica não existe. `app/folha/migrations/0005_exportacaodominio_conteudo.py:12–17`; `app/folha/views.py:575–588`.

Os artefatos podem usar a transação PostgreSQL `REPEATABLE READ, READ ONLY` com `schema_context('juliani')`, conforme a sonda do projeto. Para a sombra, o cálculo real é `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True)`. `eventos_do_fechamento_da_competencia` e `datas_falta` dão as rubricas apuradas. `montar_linhas_export` dá as linhas que passariam pelas portas do TXT. Os retidos podem ter valores de rubrica alterados mesmo quando o TXT fica idêntico. `app/chamados/tests/cef_c3_sonda.py:16–25`; `app/ponto/services/fechamento.py:528–549,611–620`; `app/folha/export.py:169–185,388–466,795–850`; `app/folha/management/commands/simular_folha.py:46–51`.

Para iniciar Django no contêiner com a árvore montada em somente leitura, use a cópia em `/codigo` e um `tmpfs` em `/app/logs` sobre o filesystem da imagem. O settings cria `/app/logs` durante o import, e os pontos de montagem inexistentes dentro de um bind somente leitura impedem a inicialização. O `LOGGING_CONFIG=None` antes de `django.setup()` evita que os handlers em arquivo abram logs. `app/config/settings/saas.py:117–119,136–139,160–163`; `app/Dockerfile:8,40`; `bin/sombra.sh:179–189`; `bin/sonda_leitura.sh:197–203`.

## 03/12 18:03 · sessao 69577c565be8 · ROTA-PISTA-PRIMEIRO · construtor · origem=Code

Implementei a c5. Vermelho comprovado sai com rc 1 sem repetição. O smoke Chromium isolado na pista3 ganha uma tentativa na pista 2. Pedido sem ID e infra após o encerramento do job passam pela outra pista elegível antes da VM. A coleta de um job cujo encerramento ainda não foi comprovado devolve rc 71. A saída do certificador passa inteira. [Rota em suite.sh](/home/ronald/wt-codex-rota-pista-primeiro-161343/bin/suite.sh:636) · [Saída do certificador](/home/ronald/wt-codex-rota-pista-primeiro-161343/bin/suite.sh:790) [nao verificado]

Os quatro selos pedidos saíram com **rc 0**. Os cinco casos novos deram **rc 1** em `711894cda` pelos motivos registrados e rejeitaram os mutantes correspondentes. A fixture da rota usou índices isolados em um repositório bare temporário. [r.md com LEI-AKITA, comandos e resultados](/home/ronald/wt-codex-rota-pista-primeiro-161343/bin/r.md:3)

- `vermelho_rc_do_runner` devolve o rc bruto do job.
- `chromium_perde_vermelho` perde o rc 1 quando a tentativa na pista 2 fica sem ID.
- `infra_sem_pista2` encerra após a recusa de camadas, antes de tentar a pista 2.
- `sem_id_na_vm` abre a rota VM assim que o `pede` fica sem ID.
- `corta_saida_do_certificador` volta a apagar a frase da testemunha. [Definições dos cinco mutantes](/home/ronald/wt-codex-rota-pista-primeiro-161343/bin/tests/test_suite_rota_pista.sh:793)

Certificação por Code e Opus verificador e comportamento em produção [nao verificado].

## 03/12 18:00 · sessao 8ea3dd19ee3a · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

`chamados_acusadores` agora nasce em um único ponto e só sai com `com_lastro=True`. O informativo do DP volta a devolver exatamente cinco campos. A linha `LEI-AKITA` e o censo dos leitores estão em `r.md`. [export.py:1404](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-175612/app/folha/export.py:1404) · [r.md:5](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-175612/app/r.md:5)

- **RED em memória.** A asserção original do CMP_12 e o caso novo falharam na base pela sexta chave e passaram após a correção. Trocar `if com_lastro` por `if True` reproduziu as duas falhas. Remover a expansão fez o caso com lastro falhar pela chave ausente. [r.md:13](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-175612/app/r.md:13)
- **Selo AST.** Ajustei o selo existente para reconhecer a expansão específica de `chamados_acusadores`. O mutante que aceitava qualquer chave fez falhar a contraprova de `motivo` computado. A execução em memória passou com 45 casos, e os dois módulos OS6 passaram com 5 testes. [r.md:15](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-175612/app/r.md:15) [nao verificado]
- **Suíte do inventário.** Na cópia, `manage.py test` saiu com `rc=1` na importação de `django.core.management`. A tentativa via `unittest` parou na importação de `freezegun`. CMP_12 integral e suíte integral [nao verificado]. [r.md:17](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-175612/app/r.md:17) [nao verificado]

## 03/12 17:58 · sessao 2a971f733afa · RAZAO-DA-SOBRA · leitura · origem=Code

As referências `saída anexada:N` contam a partir de `sonda_leitura` como linha 1, incluindo a linha em branco. No resumo, as contagens de `FechamentoMensal` somam as sete empresas, e `FECHADA` e `GUARDA_COMPETENCIA` refletem os valores das sete linhas por empresa.

| Competência | Empresa | EXPORTADA | FECHADA | Linha na GUARDA_COMPETENCIA | Total | Aberto | Aprovado | Exportado | Outros | Fonte |
|---|---|:---:|:---:|:---:|---:|---:|---:|---:|---:|---|
| 11/2026 | 1 | N | N | N | 3 | 3 | 0 | 0 | 0 | `saída anexada:3` |
| 11/2026 | 2 | N | N | N | 479 | 479 | 0 | 0 | 0 | `saída anexada:4` |
| 11/2026 | 3 | N | N | N | 116 | 116 | 0 | 0 | 0 | `saída anexada:5` |
| 11/2026 | 4 | N | N | N | 23 | 23 | 0 | 0 | 0 | `saída anexada:6` |
| 11/2026 | 20 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:7` |
| 11/2026 | 21 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:8` |
| 11/2026 | 29 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:9` |
| **11/2026** | **Resumo** | **N (0/7)** | **N** | **N** | **621** | **621** | **0** | **0** | **0** | `saída anexada:3–10` |
| 12/2026 | 1 | N | N | N | 1 | 1 | 0 | 0 | 0 | `saída anexada:11` |
| 12/2026 | 2 | N | N | N | 397 | 397 | 0 | 0 | 0 | `saída anexada:12` |
| 12/2026 | 3 | N | N | N | 93 | 93 | 0 | 0 | 0 | `saída anexada:13` |
| 12/2026 | 4 | N | N | N | 17 | 17 | 0 | 0 | 0 | `saída anexada:14` |
| 12/2026 | 20 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:15` |
| 12/2026 | 21 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:16` |
| 12/2026 | 29 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:17` |
| **12/2026** | **Resumo** | **N (0/7)** | **N** | **N** | **508** | **508** | **0** | **0** | **0** | `saída anexada:11–18` |

VEREDITO: comp11 exportada=N guardada=N; comp12 exportada=N guardada=N

## 03/12 17:53 · sessao d8caafc323eb · RAZAO-DA-SOBRA · leitura · origem=Code

## r.md

| Competência | EXPORTADA em produção |
|---|---|
| 11/2026 | [nao verificado] |
| 12/2026 | [nao verificado] |

O anexo fornecido é o código de uma sonda parametrizada para 10/2026. A execução em produção da sonda abaixo está [nao verificado].

- **EXPORTADA S/N.** Por empresa e competência, `S` se `competencia_entregue(..., registro=True)` devolver um registro e `N` se devolver `None`. O juiz considera o registro mais recente por `(gerado_em, pk)`. Se ele estiver invalidado, o juiz devolve `None`. O resumo mensal dá `S` quando pelo menos uma empresa deu `S`. [app/folha/export.py:661](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/folha/export.py:661) · [app/folha/models.py:203](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/folha/models.py:203) · `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:94`
- **FECHADA S/N.** A sonda chama `competencia_trancada`, que verifica se há `PeriodoFechado` sem reabertura. As contagens de `FechamentoMensal` usam a empresa do cadastro do colaborador e os estados gravados `aberto`, `aprovado` e `exportado`. `outros` conta registros fora dessas opções. [app/ponto/services/fechamento.py:1600](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/ponto/services/fechamento.py:1600) · [app/ponto/services/fechamento.py:1663](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/ponto/services/fechamento.py:1663) · [app/ponto/models.py:401](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/ponto/models.py:401) · `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:46`
- **Guarda.** Na cópia, 11/2026 e 12/2026 não têm linha em `GUARDA_COMPETENCIA`. A sonda consulta o dicionário importado no ambiente de execução. [app/ponto/services/fechamento.py:37](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/ponto/services/fechamento.py:37) · `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:61`

**Formato esperado**

- `COMPETENCIA <JSON>` por empresa cadastrada, inclusive inativa, em cada mês. Inclui os três indicadores `S/N`, o ID retornado pelo juiz ou `null`, as contagens de exportações e de fechamentos e as listas de metadados. Cada item das listas contém somente `id`, `gerado_em` em ISO 8601 e `hash_sha256`. A lista `vigentes` inclui o registro aceito pelo juiz quando `substituida_por_id` é nulo. `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:22` · `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:30` · `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:80`
- `RESUMO <JSON>` por mês, com `exportada`, a contagem de empresas consultadas, a contagem de empresas exportadas e os pares de IDs de empresa e exportação. Se novembro der `S`, sai também `PAREI: ! RAZAO-DA-SOBRA <JSON>` com a contagem e os IDs de novembro. A saída bem-sucedida termina em `FIM-DA-SONDA`. `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:86`
- A sonda valida banco, schema e papel dentro da transação `REPEATABLE READ, READ ONLY`. Um erro aborta a sonda e o wrapper devolve `rc=4` se o envelope falhar. O wrapper exige que o caminho passado a `--sonda` já aponte para um arquivo. `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:70` · [bin/sonda_leitura.sh:235](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/bin/sonda_leitura.sh:235) · [bin/codex_pergunta.sh:793](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/bin/codex_pergunta.sh:793) · [bin/codex_pergunta.sh:147](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/bin/codex_pergunta.sh:147)

ARQUIVO: logs/RAZAO-DA-SOBRA/exp_c2/sonda.py

```python
import json

from django.db import connection, transaction
from django.db.models import Count, Q

from colaboradores.models import Empresa
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto.models import FechamentoMensal
from ponto.services.fechamento import GUARDA_COMPETENCIA, competencia_trancada


ANO = 2026
MESES = (11, 12)
ESTADOS_MENSAL = tuple(valor for valor, _ in FechamentoMensal.STATUS_CHOICES)


def emitir(tag, dados):
    print(tag, json.dumps(dados, separators=(",", ":")), flush=True)


def metadados(exportacao):
    return {
        "id": exportacao.pk,
        "gerado_em": exportacao.gerado_em.isoformat(),
        "hash_sha256": exportacao.hash_sha256,
    }


def competencia(empresa_id, mes):
    exportacoes = list(
        ExportacaoDominio.objects.filter(empresa_id=empresa_id, mes=mes, ano=ANO)
        .only("id", "empresa_id", "mes", "ano", "gerado_em", "hash_sha256",
              "invalidada_em", "substituida_por_id")
        .order_by("-gerado_em", "-pk")
    )
    # app/folha/export.py:661-699; app/folha/models.py:192-226
    registro = competencia_entregue(
        empresa_id, mes, ANO, registro=True, exportacoes=anotar_vigencia(exportacoes),
    )
    vigentes = []
    if registro is not None and registro.substituida_por_id is None:
        vigentes.append(metadados(registro))

    # app/ponto/services/fechamento.py:1600-1607; app/ponto/models.py:401-413
    fechada = competencia_trancada(empresa_id, mes, ANO)
    mensal = FechamentoMensal.objects.filter(
        colaborador__empresa_id=empresa_id, mes=mes, ano=ANO,
    )
    contagens = mensal.aggregate(
        total=Count("pk"),
        **{estado: Count("pk", filter=Q(status=estado)) for estado in ESTADOS_MENSAL},
    )
    contagens["outros"] = contagens["total"] - sum(contagens[e] for e in ESTADOS_MENSAL)
    return {
        "empresa_id": empresa_id,
        "competencia": f"{mes:02d}/{ANO}",
        "exportada": "S" if registro is not None else "N",
        "exportacao_do_juiz_id": registro.pk if registro is not None else None,
        "fechada": "S" if fechada else "N",
        "linha_na_guarda": "S" if (mes, ANO) in GUARDA_COMPETENCIA else "N",
        "exportacoes_total": len(exportacoes),
        "exportacoes": [metadados(e) for e in exportacoes],
        "vigentes_total": len(vigentes),
        "vigentes": vigentes,
        "fechamentos": contagens,
    }


def sondar():
    if connection.vendor != "postgresql" or not connection.get_autocommit():
        raise RuntimeError("A sonda requer PostgreSQL e uma transacao propria.")

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema(), current_user")
            if cursor.fetchone() != ("saas_hasner", "juliani", "leitor"):
                raise RuntimeError("Banco, schema ou papel fora do envelope de producao.")
        empresa_ids = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
        por_mes = {
            mes: [competencia(empresa_id, mes) for empresa_id in empresa_ids]
            for mes in MESES
        }

    exportadas_novembro = []
    for mes, linhas in por_mes.items():
        for linha in linhas:
            emitir("COMPETENCIA", linha)
        exportadas = [
            {"empresa_id": linha["empresa_id"], "exportacao_id": linha["exportacao_do_juiz_id"]}
            for linha in linhas if linha["exportada"] == "S"
        ]
        emitir("RESUMO", {
            "competencia": f"{mes:02d}/{ANO}",
            "exportada": "S" if exportadas else "N",
            "empresas_total": len(linhas),
            "empresas_exportadas": len(exportadas),
            "exportacoes": exportadas,
        })
        if mes == 11:
            exportadas_novembro = exportadas

    if exportadas_novembro:
        emitir("PAREI: ! RAZAO-DA-SOBRA", {
            "competencia": f"11/{ANO}",
            "empresas_exportadas": len(exportadas_novembro),
            "exportacoes": exportadas_novembro,
        })
    print("FIM-DA-SONDA", flush=True)


sondar()
```

## 03/12 17:52 · sessao 69e0d5232cc0 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 17:51 · sessao 2a178458f1fe · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO — A D1 decide a correção pelas perguntas da disputa eleita para o chamado. A checagem em memória passou com a cura. A suíte Django e o RED-CERTO de integração seguem [nao verificado]. [app/chamados/models.py:2468](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2468) · [app/manage.py:11](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/manage.py:11) [nao verificado]

| Sítio | Antes → depois | Prova |
|---|---|---|
| Disponibilidade na D1 | Perguntas do cartão inteiro → só as perguntas com `p.disputa_id == self.pk`. | [models.py:2468](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2468) |
| Guarda e reabertura | Uma resposta de outra disputa podia autorizar `_corrig(self)` → a guarda consulta a eleita antes e sob a trava, exige que ela seja `self` e só então reabre. | [models.py:2493](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2493) · [models.py:2547](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2547) · [models.py:2569](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2569) |
| Destino misto, eleita sem container | O teste esperava botão `True` e simulava a reabertura → exige `False` na Web e na API, recusa real da D1, validação e resposta de B intactas e zero reaberturas gastas. | [test_chamados_v2_destino.py:103](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/tests/test_chamados_v2_destino.py:103) | [nao verificado]
| Destino misto, eleita com resposta | A pendência de outra disputa bloqueava a correção → o teste exige botão `True`, POST real, uma reabertura só na eleita e preservação da validada da outra disputa. Os testes c20 usam pendência da própria eleita. | [test_e4c_f5_82c3c_cartao_misto.py:409](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:409) · [test_e4c_f5_82c3c_cartao_misto.py:447](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:447) | [nao verificado]

**Censo feito antes da edição.** `permite_correcao_no_cartao` é lida pela guarda da D1 e pelo leitor comum dos botões Web e API. `_correcao_disponivel_no_fio` é lida duas vezes por `reabrir_por_colab`. As outras ocorrências são o teste do botão e a lista de nomes do selo das cascas. As cascas POST chamam `reabrir_por_colab`. [models.py:2495](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2495) · [models.py:2547](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2547) · [models.py:2569](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2569) · [fio.py:256](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:256) · [fio.py:526](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:526) · [api/views.py:1164](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:1164) · [test_e4c_f5_82c3c_cartao_misto.py:513](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:513) · [test_porta_disputa_ciclo.py:218](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_porta_disputa_ciclo.py:218) · [api/views.py:2712](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2712) · [chamados/views.py:1343](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:1343) [nao verificado]

**Execuções.** Todos os grupos Django abaixo retornaram `rc 1` no carregamento, com `ModuleNotFoundError: No module named 'django.core'`. Nenhum teste Django chegou às asserções. [app/manage.py:11](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/manage.py:11) [nao verificado]

| Módulos tentados | rc |
|---|---:|
| `api.tests.test_chamados_v2_destino` | 1 |
| `chamados.tests` — `test_e4c_f5_82c3c_cartao_misto`, `test_e4c_f5_82_render_le_o_juiz`, `test_porta_disputa_ciclo`, `test_e3_leitores_fio_disputa`, `test_meu_atendimento_caracterizacao` | 1 |
| `chamados.tests` — `test_e1_v13_cadeia`, `test_e4_expand_orm`, `test_e4c_f5_guarda_par_s143`, `test_e4c_f5_guarda_reconciliador`, `test_f5_v4_guarda_sob_trava`, `test_f5_v5_guarda_sob_trava`, `test_f7_validada_conservada` | 1 |

Sintaxe e `git diff --check` retornaram `rc 0`. Na checagem em memória, com carga e pendências simuladas, a base e o mutante retornaram `rc 1` por inverterem os dois casos mistos na guarda e no leitor do botão. A cura retornou `rc 0`. A escrita real e a certificação seguem [nao verificado]. [models.py:2468](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2468) · [fio.py:254](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:254)

**Mutante para o RED-CERTO**

| Nome | Âncora única | Troca | Testes que devem cair | [nao verificado]
|---|---|---|---|
| `cartao_inteiro` | `perguntas_da_disputa = [p for p in perguntas if p.disputa_id == self.pk]` em [models.py:2472](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2472) | `perguntas_da_disputa = list(perguntas)` | O negativo espera `False` e recusa da D1. O positivo espera `True` e POST `200`. [test_chamados_v2_destino.py:127](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/tests/test_chamados_v2_destino.py:127) · [test_e4c_f5_82c3c_cartao_misto.py:430](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:430) |

**Mensagem de commit** — Entregue em texto conforme a proibição de `git commit` no brief. A segunda linha `LEI-AKITA:` cobre a tradução de ID da c21 `c17149aa5`. [test_chamados_v2_destino.py:140](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/tests/test_chamados_v2_destino.py:140)

```text
OBRA: E4C-F5-82-FALTA

Restringe a correção às perguntas da disputa eleita para o chamado

A guarda e os botões leem a disponibilidade da mesma disputa que a D1
reabre. Completa a linha de conduta da c21 c17149aa5, que traduziu o ID
do cartão nas cascas REST e Web.

LEI-AKITA: origem=app/chamados/models.py:2468, testemunha=DisputaSupervisao.permite_correcao_no_cartao na disputa eleita por carga_dos_cartoes_do_fio, RED=app/api/tests/test_chamados_v2_destino.py:103 + app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:409, quem-mais-le=app/chamados/models.py:2495 + :2547 + :2569 + app/chamados/services/fio.py:256 + :526 + app/api/views.py:1164 + app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:513 + app/chamados/tests/test_porta_disputa_ciclo.py:218, juizes novos=0, padrao=juiz unico
LEI-AKITA: origem=app/chamados/models.py:2499, testemunha=DisputaSupervisao.reabrir_por_colab com o ID do chamado visto pelo colaborador, RED=app/api/tests/test_chamados_v2_destino.py:140 + :152, quem-mais-le=app/api/views.py:2712 + app/chamados/views.py:1343, juizes novos=0, padrao=juiz unico
```

_10024 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
