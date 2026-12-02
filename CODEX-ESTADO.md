# CODEX-ESTADO

> Ultima resposta processada: **02/12/2026 19:19** · publicado em **02/12/2026 19:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/12 19:19 · sessao ccdfd304e10e · E4C-F5-82-FALTA · verificador · origem=Code

APROVA

1. **Eleitor.** Cabeçalho e corpo compartilham o mapa do fio. Guarda e API v2 chamam o mesmo eleitor, com a ordem `-aberta_em, -pk` definida no serviço. A guarda recorta por chamado e a API por colaborador. `app/chamados/services/fio.py:136`, `app/chamados/services/fio.py:154`, `app/chamados/services/fio.py:256`, `app/chamados/juizes.py:2591`, `app/api/views.py:1016`.
3. **Lote.** A ação da mensageria dispara a proposta. Só `fila_validar_classificada()['refs_lote']` abastece a sessão lida pelo `sim`. O teste compara a lista ordenada recebida pelo executor com a da tela. `app/core/views_ia.py:133`, `app/core/views_ia.py:140`, `app/core/views_ia.py:149`, `app/core/views_ia.py:180`, `app/chamados/tests/test_fila_validar_lote.py:224`, `app/chamados/tests/test_fila_validar_lote.py:243`.

- **RED.** Trocar o eleitor por consulta própria derruba a asserção de chamada. Restaurar a exigência de `refs` derruba o caso sem refs no `sim`. Usar a ordem sugerida derruba a igualdade de listas. Restaurar a comparação por conjunto para decidir o texto derruba a asserção do rótulo no caso invertido. Execução dos mutantes [nao verificado]. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:341`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:351`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:362`, `app/chamados/tests/test_fila_validar_lote.py:228`, `app/chamados/tests/test_fila_validar_lote.py:241`.
- **Outros leitores.** `disputas_do_chamado_em_lote`, também chamado por `_disputa_do_chamado`, conserva o recorte de abertas e recebe os mesmos IDs para o fallback. A carga do fio conserva o recorte do histórico e a ordem. Outros leitores fora do delta [nao verificado]. `app/chamados/services/fio.py:133`, `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:172`, `app/chamados/services/fio.py:256`.

**FILA**

- **Relógio e exceções.** O chat continua passando `agora` da borda. A leitura interna preexistente continua disponível para proposta, contador e prévia da tela. Os trechos alterados não acrescentam `except`. `app/core/views_ia.py:139`, `app/chamados/services/validacao.py:1367`, `app/chamados/views_cobrar.py:306`, `app/chamados/views_cobrar.py:369`, `app/chamados/views_cobrar.py:382`, `app/chamados/services/fio.py:136`, `app/chamados/juizes.py:2591`, `app/api/views.py:1016`.
- **Segundo juiz.** A mensageria conserva o recorte de exibição registrado no c11. As refs desse recorte ficam sem efeito no lote executável. `mensageria/nucleo/ferramentas.py:194`, `mensageria/nucleo/ferramentas.py:218`, `app/core/views_ia.py:140`, `app/core/views_ia.py:149`.

## 02/12 19:19 · sessao 42e2681bc4dc · C7-TELA-ADMIN-ENCERRA · construtor · origem=Code

| Item | Sítio arquivo:linha | RED | Mutante | rc |
|---|---|---|---|---|
| 1(a) Comentário | [models.py:4510](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/models.py:4510) | O comentário agora descreve o máximo aplicado a `SILENCIO.ato_em` e `materializada_em`. | — | Compilação `0` | [nao verificado]
| 1(b) I23, ato adiantado | [auditar_invariantes_chamados.py:1128](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/management/commands/auditar_invariantes_chamados.py:1128) · [test_f5_contrato_v2_itens_3_5.py:175](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:175) | Na c8, um `SILENCIO` com `ato_em` futuro retorna `0` e o teste exige `1`. Com os dois campos adiantados, exige uma única contagem. | Retirar do I23 o ramo `SILENCIO`, mantendo `ATOS_QUE_COMPENSAM`. O teste volta a falhar com `0 != 1`. | c8 `1` · cura `0` · mutante `1` | [nao verificado]
| 1(b) I23, carimbo adiantado | [auditar_invariantes_chamados.py:1133](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/management/commands/auditar_invariantes_chamados.py:1133) · [test_f5_contrato_v2_itens_3_5.py:183](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:183) | Na c8, só `materializada_em` está adiantado e o contador dá `0`. O teste exige `1` mesmo com um silêncio anterior no histórico. | Retirar só o filtro por `materializada_em`. O teste volta a falhar com `0 != 1`. | c8 `1` · cura `0` · mutante `1` | [nao verificado]

Os rcs de RED, cura e mutante são do ensaio em memória com o bloco do I23 e os dois testes novos. O recorte Django parou com `rc 1` no import de `django.test`. A execução com ORM fica [nao verificado]. [test_f5_contrato_v2_itens_3_5.py:30](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:30) [nao verificado]

## 02/12 19:18 · sessao 501c2e69fa4c · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

O recorte dos dois módulos alterados passou com **17 testes, `rc=0`**. Os seis REDs da tabela falharam na base r3 por asserção. Cada mutante listado foi executado isoladamente em memória. [nao verificado]

| Item | Sítio arquivo:linha | RED | Mutante | rc |
|---|---|---|---|---|
| B2 · S144, saída | `chamados/juizes.py:451`, `chamados/juizes.py:872`, `ponto/turnos.py:1872` | A saída de 01:01 deixa a pergunta pendente às 01:00 e autoriza o carimbo às 01:01. Exercita a consulta e o pareador reais. `chamados/tests/test_os6_relogio_memoria.py:337` | Omitir o corte na chamada ao juiz do turno, omiti-lo na consulta ou retirar `timestamp__lte`. | r3 `1`, cada mutante `1`, cura `0` |
| B2 · S144, pausa | `ponto/turnos.py:1908` | Uma batida futura fora da janela do turno deixa a pausa aberta no corte. `chamados/tests/test_os6_relogio_memoria.py:340` | Restaurar o agregado da última batida sem teto de instante. | r3 `1`, mutante `1`, cura `0` |
| B2 · S144, dia civil | `chamados/services/materializacao.py:2365` | O fecho obtém `hoje` pelo `_hoje` compartilhado. `chamados/tests/test_os6_relogio_memoria.py:310` | Voltar a chamar `_tz.localdate(agora)` em linha. | r3 `1`, mutante `1`, cura `0` |
| B2 · S143, validação | `chamados/models.py:3518`, `chamados/models.py:3527` | Grava o ato para a resposta vigente no corte e preserva a projeção da validação posterior. `chamados/tests/test_os6_relogio_memoria.py:160` | Voltar a barrar o ato histórico pela coluna corrente ou forçar a projeção histórica sobre o ato posterior. | r3 `1`, cada mutante `1`, cura `0` |
| B2 · S143, reabertura | `chamados/services/disputa_emissao.py:2147` | A irmã que aguardava validação no corte faz o pai reabrir. `chamados/tests/test_os6_relogio_memoria.py:231` | Omitir `**corte` na chamada ao juiz das irmãs. | r3 `1`, mutante `1`, cura `0` |
| K6 · trilha de setembro | `core/observ.py:110`, `chamados/reconciliador.py:528`, `chamados/reconciliador.py:1532` | A falha injetada no `LogAuditoria.objects.create` deixa o evento pendente e registra a tentativa. A segunda passada grava a retenção e dá baixa. `ponto/tests/test_os6_turno_aberto_saida.py:410`, `ponto/tests/test_os6_turno_aberto_saida.py:550` | Retirar `estrito=True` da retenção por item ou fazer `evento` engolir a exceção mesmo em modo estrito. | r3 `1`, cada mutante `1`, cura `0` |

O recorte ampliado retornou `rc=1`. Reproduzi na r3 os dois erros de importação do Django isolados nessa rodada. `chamados/tests/test_e4b_c4v14_memoria.py:51`, `chamados/tests/test_e3_c8b_sem_banco.py:347`. Execução com PostgreSQL e efeito nos seis casos de produção [nao verificado].

### FILA

- A leitura de turnos em lote do C6 ainda recorta por janela de datas. O efeito sobre a paridade entre lote e consulta avulsa [nao verificado]. `chamados/juizes.py:451`, `chamados/services/carga_pergunta_viva.py:165`

## 02/12 19:18 · sessao d3df7d196b55 · INVENTARIO-PELA-REGRA · sonda · origem=Code

**A linha da Sonda é `FERIADO pk=32`**, o único registro da janela de 21/11/2026 a 20/12/2026. Ela traz **Aniversario de Londrina**, em **10/12/2026**, com abrangência **municipal**, UF **PR**, município **LONDRINA** e fonte `Lei municipal de Londrina (aniversario da cidade)`. Dado raspado, linhas `FERIADO pk=32` e `FERIADO total=1`. [app/core/models.py:5–22](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/core/models.py:5)

**Os casos são CMP-02**, feriado municipal trabalhado sem compensação, **e CMP-03**, folga compensatória integral que tira a dobra. O relato da L4 confirma **10/12** e a abrangência **municipal** para os cenários de dobra e compensação. Os endereços dos casos vêm do anexo fornecido, `app/folha/tests/test_inventario_competencia.py:162–183` e `:185–211`. [app/docs/RELATO.md:15084](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/docs/RELATO.md:15084)

**O cadastro coincide nos quatro campos com a fixture disponível na cópia**: 10/12/2026, municipal, PR, Londrina. O código normaliza `LONDRINA` e `Londrina` para a mesma grafia e exige coincidência de UF e município para aplicar o feriado. A conferência direta da UF e do município nas fixtures de **CMP-02/03** fica **[nao verificado]**, pois o módulo da C3 só está referenciado no anexo. [app/colaboradores/tests/test_feriado_por_posto.py:46](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/colaboradores/tests/test_feriado_por_posto.py:46), [app/colaboradores/tests/test_feriado_por_posto.py:69–70](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/colaboradores/tests/test_feriado_por_posto.py:69), [app/core/feriados.py:32–66](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/core/feriados.py:32)

**O que falta:** a linha raspada fecha a pendência de cadastro da **Sonda**. Para fechar os casos, falta a saída nominal da **C5** com a fixture corrigida. A triagem da C3 registrou posto sem município em CMP-02/03/04. O resultado após a correção segue **[nao verificado]**. [app/docs/RELATO.md:15195](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/docs/RELATO.md:15195), [app/docs/RELATO.md:15200](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/docs/RELATO.md:15200)

## 02/12 19:17 · sessao 680a95b9bc18 · E4C-F5-82-FALTA · construtor · origem=Code

| Item | Sítio arquivo:linha | RED na c11 | Mutante | rc em memória |
|---|---|---|---|---|
| 1 | Cabeçalho, corpo, guarda e API v2 usam o eleitor de `app/chamados/services/fio.py:136`, com ordem `-aberta_em, -pk` e recortes por parâmetro. `app/chamados/services/fio.py:256`, `app/chamados/juizes.py:2591`, `app/api/views.py:1016` | A guarda e a API passam consultas prontas em vez dos parâmetros de recorte. As duas asserções falham. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:352`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:363` | Em duas execuções, a guarda ou a API volta a fazer consulta própria com `-aberta_em, pk`. O selo falha por zero chamadas ao eleitor. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:351`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:362` | c11 **1**, cura **0**, guarda **1**, API **1** |
| 3 | Com `validar_classe_a`, o core monta a confirmação a partir da fila e guarda `refs_lote` na ordem recebida. O `sim` entrega essa lista ao executor. `app/core/views_ia.py:133`, `app/core/views_ia.py:140`, `app/core/views_ia.py:180` | Sem `refs`, o `sim` não aplica. Com as mesmas 200 refs em ordem inversa, a confirmação deixa de usar o rótulo da fila. `app/chamados/tests/test_fila_validar_lote.py:241`, `app/chamados/tests/test_fila_validar_lote.py:244` | Guardar `p.get('refs', [])` na sessão. A comparação da lista ordenada do chat com a da tela falha nos três cenários de sugestão. `app/core/views_ia.py:150`, `app/chamados/tests/test_fila_validar_lote.py:243` | c11 **1**, cura **0**, mutante **1** |

O recorte em memória passou com **14 testes**, usando dublês de Django, consultas e sessão. O recorte pelo `manage.py test` saiu com **rc 1** na importação de `django.core`. Integração Django [nao verificado]. `app/manage.py:11`, `app/chamados/tests/test_disputa_s127.py:39`, `app/core/tests/test_ia_escreve_com_sim.py:97`, `app/core/tests/test_ia_escreve_com_sim.py:155`

### FILA

A API v2 usa a disputa da pergunta de menor PK como representante de um destino sem entrada no mapa de eleitas. Efeito em produção [nao verificado]. `app/api/views.py:1037`

## 02/12 19:17 · sessao c33779661a81 · RAMO2-HERANCA-VAO · leitura · origem=Code

# BRIEF DO APPLY — RAMO2-HERANCA-VAO c17b

**Escopo proposto de escrita: empresa 2, competência 11/2026, somente col922.** O dado raspado mede `horas_reflexo_dsr` de `0` para `5,4463 h` na sombra. Esse é o único colaborador identificado com efeito na 11. A prova cobre a frota inteira do schema `juliani`. O col297 fica na lista do DP, fora da escrita. Pouso em produção, valores gravados e vigência atual da 10 **[nao verificado]**. (`aviso_dp.md:2–4`, `app/docs/RELATO.md:10`, `app/docs/RELATO.md:24`, `app/docs/RELATO.md:16920`)

## 1. Conferir a porta de recálculo

O comando é `recalcular_fechamento`. Recebe `--mes` e `--ano` obrigatórios, `--empresa` opcional, `--colabs` com PKs separados por vírgula, `--apply` para gravar e `--motivo-exportada` para a trilha. Sem `--colabs`, processa o universo da empresa na competência. Sem `--apply`, só fotografa os mensais já gravados da empresa, inclusive quando `--colabs` é informado. A simulação real é `recalcular_fechamento_mes(11, 2026, empresa_id=2, colaborador_ids=[922], somente_leitura=True)`. (`app/ponto/management/commands/recalcular_fechamento.py:57–71`, `app/ponto/management/commands/recalcular_fechamento.py:77–97`, `app/ponto/management/commands/recalcular_fechamento.py:110–132`, `app/ponto/services/fechamento.py:528–550`, `app/ponto/services/fechamento.py:611–624`)

```bash
docker exec -w /app saas_core python manage.py tenant_command recalcular_fechamento \
  --schema=juliani --empresa 2 --mes 11 --ano 2026 --colabs 922
```

O roteiro usa o serviço diretamente para reunir snapshot prévio, apply e verificação em uma transação externa. O `--apply` do comando existente grava sua foto em `/app/logs/recalculo` **depois** do recálculo e pode terminar com aviso de falha ao gravar a foto. A lista em `GUARDA_COMPETENCIA` contém a 09. O serviço genérico pode recalcular uma exportada fora dessa guarda, por isso o roteiro consulta `competencia_entregue` antes de autorizar a escrita na 11. (`app/ponto/management/commands/recalcular_fechamento.py:130–151`, `app/ponto/services/fechamento.py:37–51`, `app/ponto/services/fechamento.py:568–581`, `app/ponto/services/fechamento.py:611–642`, `CLAUDE.md:484–488`)

## 2. Fotografar o que o recálculo grava

- **`FechamentoMensal`** pode nascer por `get_or_create`. A escrita recalcula as 24 rubricas e contadores de `CAMPOS` além das chaves `mes` e `ano`, incluindo horas, extras e seus desdobramentos, previsto, realizado, abono, DSR e banco. Também grava `motivos_espelho`, `causa_espelho`, `previsto_em`, `derivado_em` e `atualizado_em`. A reversão deve guardar a linha inteira com PK, `colaborador_id`, chaves, decimais e nulos. (`app/ponto/services/fechamento.py:1031–1054`, `app/ponto/services/fechamento.py:1238–1291`, `app/ponto/management/commands/aplicar_09_corte_b.py:71–78`, `app/ponto/models.py:401–488`)
- **`DiaPago`** é apagado e recriado por colaborador, competência e versão. O serviço lavra `motor` e tenta `oraculo` a partir da 10/2026. A recusa de procedência do oráculo tem tratamento próprio. Guardar todas as colunas e linhas das duas versões, inclusive `data=NULL` no ajuste mensal, `furo_apurado`, `detalhe`, versões, origem e `lavrado_em`. O reflexo de DSR fica no ajuste mensal. O snapshot também precisa representar conjuntos vazios. (`app/ponto/services/fechamento.py:1292–1348`, `app/ponto/services/fechamento.py:1364–1404`, `app/ponto/services/dia_pago.py:372–395`, `app/ponto/models.py:314–391`)

## 3. Ler os hashes da competência 10

O hash existente de `FechamentoMensal` por empresa é `lavrar_dias_pagos.Command()._hash_dos_fechamentos(2, 10, 2026)`. É um MD5 truncado a 12 caracteres com exclusões de campos de controle. Para `ExportacaoDominio`, `competencia_entregue(2, 10, 2026, registro=True)` retorna o registro vigente ou `None`. A prova do TXT usa `registro.pk`, `registro.hash_sha256` e `hash_do_txt(registro.conteudo)`. O roteiro acrescenta SHA-256 da linha inteira do mensal, da lavra diária e do histórico de exportações da empresa para cobrir também carimbos, substituições e invalidações. (`app/ponto/management/commands/lavrar_dias_pagos.py:54–78`, `app/folha/export.py:568–579`, `app/folha/export.py:661–699`, `app/folha/models.py:75–102`)

**Condição de parada.** O código registra que a 10 saiu da guarda após uma medição sem TXT em 25/11. Se o juiz devolver `None` no marco, registrar `PAROU: 10/2026 da emp2 sem TXT vigente para a prova pedida`. O hash das linhas da 10 continua legível. A condição de *exportada* para a 10 nesse marco **[nao verificado]**. (`app/ponto/services/fechamento.py:37–50`, `app/folha/export.py:677–699`, `CLAUDE.md:484–490`)

## 4. No marco do apply, gravar o snapshot antes e conferir o depois

O bloco usa o escopo acima, grava `reversao.json` com criação exclusiva e `fsync` antes da chamada de escrita e só confirma o apply se o mensal reproduzir o delta esperado, o ajuste `motor` conferir e os hashes da 10 forem iguais. `frota_11` guarda a base por PK para a prova posterior. Se o gravado já tiver mudado, ou se a leitura real mostrar outra rubrica, a checagem para antes de escrever. O invólucro abaixo é uma composição proposta, com execução **[nao verificado]**. (`CLAUDE.md:484–488`, `app/ponto/management/commands/aplicar_09_corte_b.py:219–224`, `app/folha/export.py:599–611`, `app/ponto/services/fechamento.py:1397–1409`, `app/ponto/services/fechamento.py:1430–1433`)

```bash
cd /home/ronald/saas-hasner
MARCO=$(date -u +%Y%m%dT%H%M%SZ)
PASTA="/app/logs/RAMO2-HERANCA-VAO/$MARCO"

ramo2() {
  docker exec -i -w /app -e "RAMO2_PASTA=$PASTA" -e "RAMO2_MODO=$1" \
    saas_core python manage.py tenant_command shell --schema=juliani <<'PY'
import hashlib
import json
import os
from pathlib import Path

from django.db import connection, transaction
from colaboradores.models import Colaborador
from folha.export import competencia_entregue, hash_do_txt, travar_entrega
from folha.models import ExportacaoDominio
from ponto.management.commands.lavrar_dias_pagos import Command as Lavra
from ponto.management.commands.recalcular_fechamento import RUBRICAS
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes, restaurar_fechamento

pasta = Path(os.environ["RAMO2_PASTA"])
modo = os.environ["RAMO2_MODO"]
escopo = dict(mes=11, ano=2026, colaborador__empresa_id=2, colaborador_id=922)
fm = FechamentoMensal.objects.filter(**escopo)
dp = DiaPago.objects.filter(**escopo, versao__in=("motor", "oraculo"))

def exigir(condicao, motivo):
    if not condicao:
        raise SystemExit(f"PAROU: {motivo}")

def json_texto(dado):
    return json.dumps(dado, default=str, sort_keys=True, ensure_ascii=False)

def linhas(qs):
    return list(qs.order_by("pk").values())

def sha(dado):
    return hashlib.sha256(json_texto(dado).encode()).hexdigest()

def salvar(nome, dado):
    pasta.mkdir(parents=True, exist_ok=True)
    with (pasta / nome).open("x", encoding="utf-8") as arquivo:
        arquivo.write(json_texto(dado) + "\n")
        arquivo.flush()
        os.fsync(arquivo.fileno())

def foto_alvo():
    return {"fm": linhas(fm), "dp": linhas(dp)}

def foto_frota():
    return {
        str(r.pop("colaborador_id")): r
        for r in FechamentoMensal.objects.filter(mes=11, ano=2026)
        .order_by("colaborador_id").values("colaborador_id", *RUBRICAS)
    }

def prova_10():
    escopo10 = dict(mes=10, ano=2026, colaborador__empresa_id=2)
    mensal = linhas(FechamentoMensal.objects.filter(**escopo10))
    diario = linhas(DiaPago.objects.filter(**escopo10))
    historico = linhas(ExportacaoDominio.objects.filter(empresa_id=2, mes=10, ano=2026))
    vigente = competencia_entregue(2, 10, 2026, registro=True)
    return {
        "fm_md5_12": Lavra()._hash_dos_fechamentos(2, 10, 2026),
        "fm_sha256": sha(mensal), "fm_linhas": len(mensal),
        "dp_sha256": sha(diario), "dp_linhas": len(diario),
        "ed_sha256": sha(historico), "ed_linhas": len(historico),
        "vigente": None if vigente is None else {
            "pk": vigente.pk, "gravado": vigente.hash_sha256,
            "conteudo": hash_do_txt(vigente.conteudo),
        },
    }

exigir(connection.schema_name == "juliani", "schema diferente de juliani")

if modo == "hash10":
    print(json_texto(prova_10()))
else:
    exigir(modo in ("aplicar", "reverter"), "modo desconhecido")
    with transaction.atomic():
        travar_entrega(2)
        Colaborador.objects.select_for_update(no_key=True).get(pk=922, empresa_id=2)
        exigir(not competencia_entregue(2, 11, 2026), "11/2026 emp2 tem TXT vigente")
        if modo == "aplicar":
            hash_antes = prova_10()
            print("10 ANTES", json_texto(hash_antes))
            exigir(hash_antes["vigente"] is not None, "10/2026 emp2 sem TXT vigente")
            vigente = hash_antes["vigente"]
            exigir(vigente["gravado"] == vigente["conteudo"], "SHA do TXT vigente divergente")
            antes = foto_alvo()
            exigir(len(antes["fm"]) == 1, "mensal anterior do col922 ausente")
            gravado = antes["fm"][0]
            lido = recalcular_fechamento_mes(
                11, 2026, empresa_id=2, colaborador_ids=[922],
                somente_leitura=True, propagar_falha=True,
            ).get(922)
            exigir(lido is not None, "motor sem leitura para col922")
            delta = {k: (gravado[k], lido[k]) for k in RUBRICAS if gravado[k] != lido[k]}
            exigir(delta == {"horas_reflexo_dsr": (0, 5.4463)}, repr(delta))
            salvar("reversao.json", {
                "empresa": 2, "competencia": [11, 2026], "colaborador": 922,
                "alvo": antes, "frota_11": foto_frota(), "hash_10": hash_antes,
            })
            n = recalcular_fechamento_mes(
                11, 2026, empresa_id=2, colaborador_ids=[922], propagar_falha=True,
            )
            depois = foto_alvo()
            exigir(n == 1 and len(depois["fm"]) == 1, "processamento diferente de um mensal")
            exigir(all(depois["fm"][0][k] == lido[k] for k in RUBRICAS), "gravado difere do motor")
            ajuste = dp.get(versao="motor", tipo=DiaPago.TIPO_AJUSTE, data__isnull=True)
            exigir(ajuste.horas_reflexo_dsr == 5.4463, "reflexo divergente no ajuste motor")
            hash_depois = prova_10()
            print("10 DEPOIS", json_texto(hash_depois))
            exigir(hash_depois == hash_antes, "a prova da 10 mudou")
            salvar("apply.json", {
                "alvo": depois, "frota_11": foto_frota(), "hash_10": hash_depois,
            })
        else:
            antes = json.loads((pasta / "reversao.json").read_text())
            depois = json.loads((pasta / "apply.json").read_text())
            exigir(json.loads(json_texto(foto_alvo())) == depois["alvo"],
                   "col922 mudou desde o apply")
            velho = antes["alvo"]["fm"][0]
            campos = (*RUBRICAS, "motivos_espelho", "causa_espelho", "previsto_em", "derivado_em")
            escritos, veto = restaurar_fechamento(
                922, 11, 2026, {k: velho[k] for k in campos},
                motivo=f"Reversão RAMO2-HERANCA-VAO c17b {pasta.name}", retornar_motivo=True,
            )
            exigir(not veto and set(escritos) == set(campos), f"restauro mensal: {veto}")
            linhas_antigas = antes["alvo"]["dp"]
            dp.delete()
            DiaPago.objects.bulk_create([DiaPago(**r) for r in linhas_antigas])
            for r in linhas_antigas:
                dp.filter(pk=r["id"]).update(lavrado_em=r["lavrado_em"])
            exigir(json.loads(json_texto(linhas(dp))) == linhas_antigas, "restauro DiaPago divergente")
    print(modo, "confirmado", pasta)
PY
}

ramo2 hash10
```

Após confirmar o pouso pelo carimbo de deploy, executar o apply abaixo. O carimbo real do deploy **[nao verificado]**. (`bin/deploy.sh:430–436`, `app/docs/RELATO.md:10`)

```bash
ramo2 aplicar
```

## 5. Produzir a prova de frota depois do apply

A sonda chama **`ponto.services.fechamento.recalcular_fechamento_mes(..., somente_leitura=True)`**, a mesma função escritora, sem filtro de empresa ou colaborador. A prova compara **gravado antes × gravado depois × motor depois** por PK e rubrica, imprime o total de horas de cada colaborador (`horas_trabalhadas + horas_folga_trabalhada`) e conserva `horas_reflexo_dsr` a quatro casas. O coletor roda pelo `bin/sonda_frota.sh`, que usa `tenant_command shell --schema=juliani` no CPU de teste. (`app/ponto/services/fechamento.py:528–550`, `app/ponto/services/fechamento.py:611–620`, `app/ponto/services/fechamento.py:1889–1893`, `app/ponto/management/commands/aplicar_09_corte_b.py:155–157`, `bin/sonda_frota.sh:14–21`, `bin/sonda_frota.sh:38–47`)

```bash
OUT="/home/ronald/saas-hasner$PASTA"
(
  set -e
  {
    python3 -c 'import json, sys
for nome, arq in zip(("antes", "depois"), sys.argv[1:]):
    with open(arq) as f:
        print(nome + " = " + repr(json.load(f)["frota_11"]))' \
      "$OUT/reversao.json" "$OUT/apply.json"
    cat <<'PY'
import json
from decimal import Decimal
from ponto.management.commands.recalcular_fechamento import RUBRICAS
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

motor = {str(pk): r for pk, r in recalcular_fechamento_mes(
    11, 2026, somente_leitura=True, propagar_falha=True,
).items()}
universo = {str(pk) for pk in universo_da_competencia(11, 2026).values_list("pk", flat=True)}

def num(v):
    return None if v is None else Decimal(str(v))

def total(linha):
    if linha is None:
        return None
    return sum(num(linha[k]) for k in ("horas_trabalhadas", "horas_folga_trabalhada"))

def dif(a, b):
    if a is None or b is None:
        return None
    return {k: (a[k], b[k]) for k in RUBRICAS if num(a[k]) != num(b[k])}

mudaram = set()
for pk in sorted(universo | set(antes) | set(depois) | set(motor), key=int):
    a, d, m = antes.get(pk), depois.get(pk), motor.get(pk)
    delta = dif(a, d)
    if a != d:
        mudaram.add(pk)
    print(json.dumps({
        "colab": pk, "total_h_antes_depois_motor": [total(r) for r in (a, d, m)],
        "dsr_antes_depois_motor": [None if r is None else r["horas_reflexo_dsr"] for r in (a, d, m)],
        "presenca_antes_depois_motor": [r is not None for r in (a, d, m)],
        "delta_apply": delta, "divergencia_gravado_motor": dif(d, m),
    }, default=str))
print("universo", len(universo), "motor", len(motor), "gravado_antes", len(antes),
      "gravado_depois", len(depois), "mudaram", sorted(mudaram, key=int))
if (set(motor) != universo or mudaram != {"922"}
        or dif(antes.get("922"), depois.get("922")) != {"horas_reflexo_dsr": (0.0, 5.4463)}
        or dif(depois.get("922"), motor.get("922")) != {}):
    raise SystemExit("PAROU: prova de frota divergiu")
PY
  } > "$OUT/sonda.py"
  bash bin/sonda_frota.sh "$OUT/sonda.py" > "$OUT/frota.out"
  ramo2 hash10
)
```

No mesmo marco, anexar `frota.out` e os hashes antes/depois ao `RELATO`, com contagens de cobertura, o delta do col922 e o resultado da comparação da 10. Registrar em `PENDENTES` `aplicado, revise` se as verificações conferirem, ou `PAROU: <motivo>` se houver surpresa. Os resultados de produção **[nao verificado]**. (`CLAUDE.md:484–488`) [nao verificado]

## 6. Reverter, se necessário

Usar o mesmo `MARCO` e `PASTA`. `ramo2 reverter` confere o estado deixado pelo apply antes de restaurar, repõe o mensal pela porta `restaurar_fechamento` e recompõe o conjunto fotografado de `DiaPago` das duas versões na mesma transação. A porta registra um novo `atualizado_em` e restaura `derivado_em` quando ele é passado explicitamente. Se o mensal anterior estiver ausente, o roteiro para no apply, antes de qualquer criação. O restaurador antigo do repositório tem escopo 10/2026 e versão `motor`. (`app/ponto/services/fechamento.py:1480–1524`, `app/ponto/services/dia_pago.py:391–395`, `app/ponto/models.py:376–383`, `bin/restore_relavratura_10_2026.py:31–34`, `bin/restore_relavratura_10_2026.py:68–86`)

```bash
ramo2 reverter
ramo2 hash10
```

Execução do roteiro, hashes de produção e confirmação Git independente do hash da cópia **[nao verificado]**.

## 02/12 19:17 · sessao fb017d9316df · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 2

1. **Pre-opus após aceite — curado.** Recusa `71`, com ou sem cabeçalho, termina em infra quando falta recibo completo. A mesma mudança vale para recorte com `--dir`. `bin/suite.sh:542–548,602–622,662–689`
2. **Exceção antes de `pede` — curada.** Cabeçalho, `inicio=` ou `fim=` repetido descarta a amostra. Se nenhuma medir duração, a fila segue pela saída existente para a VM. `bin/suite.sh:483–504,537–548`
3. **Borda de 30 min — curada.** O corte compara a estimativa dobrada com `2 * lim`. Conferi em memória que `1799,5` e `1800` passam, e `1800,5` e `1801` excedem o teto. O cálculo usa o relógio do `ping`. Um `rodando desde` futuro ainda pode inflar o restante. `bin/suite.sh:359–361,462–470,475–479,505–512`
4. **Entrega parcial — curada no caso do pre_ver15.** Cabeçalho seguido de dois `255` vazios pode ficar guardado, mas sem a linha `imagem=` sai `71` antes de `log` e do certificador. `bin/suite.sh:574–610,624–640`
5. **BLOQUEIA — ainda há veto de OOM no pouso com `espera` não zero.** Com `espera` efetivo `0`, `oom=` duplicado ou ausente chega ao certificador. No outro ramo, a suite ainda exige `oom=0` antes de buscar o log, o que pode impedir a repetição de um vermelho remoto. `bin/suite.sh:390–419,605–626,640–670`, `bin/pista_certifica.sh:60–72`

**BLOQUEIA — selos anteriores incompatíveis com a c16.** O de rota ainda exige trava nas duas recusas após aceite e usa âncoras removidas. O de pouso ainda exige infra para OOM na coleta e histórico ambíguo. A régua roda esses selos e aborta antes da suíte se um falhar. `bin/tests/test_suite_rota_pista.sh:327–339,379–380,407–446`, `bin/tests/test_suite_pouso_na_pista.sh:451–465,544–546,592–610,981–985`, `bin/regua.sh:138–145`

- **RED novos.** Por leitura, as mutações atingem os efeitos esperados: avanço após recusa ou coleta parcial, descarte incorreto do histórico, passagem de `1800,5 s` e veto antes do juiz. `reprova` exige o diagnóstico esperado. `bin/tests/test_suite_pista_c16.sh:151–203,247–281`
- **Chamadores.** Pre-push roda via trava própria, sombra usa sua própria trava e `--only` efetivamente recortado sem `--dir` segue pela trava local. A régua ganha o selo c16 pelo glob de host. A volta intermediária entra com `--volta --dir` e lê `71` como vermelho. `bin/pre-push.sh:142–145`, `bin/sombra.sh:20–21,87,182–190`, `bin/suite.sh:681–689,756–766`, `bin/regua.sh:138–145,165–169`, `bin/volta_intermediaria.sh:32–40`

**FILA**

- Alinhar os selos anteriores e resolver o veto de OOM no ramo de vermelho remoto. `bin/tests/test_suite_rota_pista.sh:327–339,430–446`, `bin/tests/test_suite_pouso_na_pista.sh:451–465,544–546,592–610`, `bin/suite.sh:618–626,662–670`
- Execução integral dos selos, `--red-base` e comportamento do relógio e dos recibos na pista real [nao verificado].

## 02/12 19:15 · sessao 6c22282c264a · CLAUDE-MD-ENXUTO-2 · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 02/12 19:14 · sessao 949b3a8cbb16 · INVENTARIO-PELA-REGRA · censo · origem=Code

## A. Skips e vereditos da C3

A cópia tem **50 métodos**, **7 decoradores `@unittest.skip` de LEI** e **39 chamadas a `sem_campo`**: 13 de ESC, 10 de AUS e 16 de FOL. Cada chamada registra um skip de subteste com a mensagem `sem campo: {campo}. {motivo}`. O total coincide com os 7 skips LEI e 39 SEM-CAMPO informados para a C3. Quatro IDs combinam skip de subteste e falha, e aparecem como **vermelho** na tabela. `app/folha/tests/_inventario_c3_mutantes.py:12–22,74–103` · `app/ponto/tests/test_inventario_escala.py:173–175` · `censo_item1b/r.md:3` · `vermelhos.txt:1–10` (resumo fornecido)

O trecho fornecido resume `s.log:9–16` como cinco marcas `.`. A confirmação nominal pelo log fica **[nao verificado]** para os cinco métodos sem skip e fora dos vermelhos. Usei a cópia indicada para `39cac5b51`. A confirmação independente do hash pelo Git ficou **[nao verificado]**.

| ID | Método | Decorador ou skip e motivo | Arquivo:linha | Veredito C3 |
|---|---|---|---|---|
| ESC-01 | `test_ESC_01_comercial_semana_com_sabado_e_dsr` | SEM-CAMPO · “classificação DSR. A grade classifica o domingo como folga.”<br>“normais 2.640. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:180,191–192` | Skip SEM-CAMPO |
| ESC-02 | `test_ESC_02_plantoes_diurnos_e_descanso` | SEM-CAMPO · “normais 660 / 0 / 660. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:201,211` | Skip SEM-CAMPO |
| ESC-03 | `test_ESC_03_troca_de_vinculo_na_competencia` | SEM-CAMPO · “normais 480 / 660 / 0. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_escala.py:219,232` | Skip SEM-CAMPO |
| ESC-04 | `test_ESC_04_plantao_noturno_cct_pertence_a_entrada` | SEM-CAMPO · “normais 660. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:243,252` | Skip SEM-CAMPO |
| ESC-05 | `test_ESC_05_plantao_noturno_clt_relogio_e_hora_reduzida` | SEM-CAMPO · “diurno de relógio 240. O período expõe trabalhado total e noturno de relógio.” | `test_inventario_escala.py:263,272` | Skip SEM-CAMPO |
| ESC-06 | `test_ESC_06_plantao_previsto_em_feriado` | SEM-CAMPO · “normais 660. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:285,295` | Skip SEM-CAMPO |
| ESC-07 | `test_ESC_07_feriado_na_folga_do_plantao` | SEM-CAMPO · “normais 0. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:300,311` | Skip SEM-CAMPO |
| ESC-08 | Ausente na C3 | — | `test_inventario_escala.py:300–317` · `parcial_interrompida.diff:371–391` | Não rodou | [nao verificado]
| ESC-09 | Ausente na C3 | — | `test_inventario_escala.py:300–317` · `parcial_interrompida.diff:393–412` | Não rodou | [nao verificado]
| ESC-10 | `test_ESC_10_hora_extra_autorizada` | SEM-CAMPO · “normais 480. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:317,327` | Skip SEM-CAMPO |
| ESC-11 | `test_ESC_11_extra_integral_acima_de_duas_horas` | SEM-CAMPO · “normais 480. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:332,342` | Skip SEM-CAMPO |
| ESC-12 | `test_ESC_12_domingo_dsr_trabalhado` | SEM-CAMPO · “normais 0 e HE100 específica de DSR 240. DiaPago não distingue essas parcelas.” | `test_inventario_escala.py:353,366` · `vermelhos.txt:9` | **Vermelho** |
| ESC-13 | `test_ESC_13_comercial_trabalhado_em_feriado_dispensado` | SEM-CAMPO · “normais 0. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_escala.py:374,385` | Skip SEM-CAMPO |
| ESC-14 | Ausente na C3 | — | `test_inventario_escala.py:374–392` · `parcial_interrompida.diff:421–444` | Não rodou | [nao verificado]
| ESC-15 | `test_ESC_15_quatro_horas_e_saida_antecipada` | SEM-CAMPO · “normais 240 / 210. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:392,402` | Skip SEM-CAMPO |
| AUS-01 | `test_AUS_01_falta_decidida_e_dsr_do_horista` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“DSR descontado 240 e DSR devido 0 em minutos. A apuração expõe semanas com DSR e reflexo, sem essas duas bases.” | `test_inventario_ausencia.py:31,42–44` | Skip SEM-CAMPO |
| AUS-02 | `test_AUS_02_atestado_de_dia_previsto` | SEM-CAMPO · “DSR descontado 0 pelo evento. A lavra diária não contém desconto de DSR.” | `test_inventario_ausencia.py:50,59` | Skip SEM-CAMPO |
| AUS-03 | `test_AUS_03_atestado_em_folga_de_plantao` | SEM-CAMPO · “consumo de saldo 0 por atestado. O atestado não expõe consumo de saldo.” | `test_inventario_ausencia.py:65,76` · `vermelhos.txt:1–2` | **Vermelho** |
| AUS-04 | `test_AUS_04_atraso_sem_falta_integral` | SEM-CAMPO · “normais 450. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_ausencia.py:83,92` | Skip SEM-CAMPO |
| AUS-05 | `test_AUS_05_uma_batida_com_pergunta_em_aberto` | SEM-CAMPO · “DSR descontado 0 pelo evento. A lavra diária não contém desconto de DSR.” | `test_inventario_ausencia.py:98,120` · `vermelhos.txt:1–2` | **Vermelho** |
| AUS-06 | `test_AUS_06_ferias_de_trinta_dias_com_salario_fixo` | SEM-CAMPO · “férias brutas R$ 3.000, terço R$ 1.000, total R$ 4.000 e pagamento até 28/02. O agendamento expõe gozo e dias. A apuração de ponto não expõe verbas nem pagamento de férias.” | `test_inventario_ausencia.py:130,143–144` | Skip SEM-CAMPO |
| AUS-07 | `test_AUS_07_gozo_continuo_no_corte_do_dia_21` | Sem skip | `test_inventario_ausencia.py:149–165` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| AUS-08 | `test_AUS_08_feriado_conta_dentro_do_gozo` | SEM-CAMPO · “normais 480 no retorno. A apuração não tem parcela exclusiva de normais.” | `test_inventario_ausencia.py:167,178` | Skip SEM-CAMPO |
| AUS-09 | Ausente na C3 | — | `test_inventario_ausencia.py:167–187` · `parcial_interrompida.diff:296–306` | Não rodou | [nao verificado]
| AUS-10 | `test_AUS_10_licenca_casamento_tres_dias` | SEM-CAMPO · “DSR descontado 0 pelo evento. A lavra diária não contém desconto de DSR.”<br>“normais 480 no retorno. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_ausencia.py:187,204–205` | Skip SEM-CAMPO |
| AUS-11 | Ausente na C3 | — | `test_inventario_ausencia.py:187–212` · `parcial_interrompida.diff:316–320` | Não rodou | [nao verificado]
| AUS-12 | Ausente na C3 | — | `test_inventario_ausencia.py:187–212` · `parcial_interrompida.diff:322–337` | Não rodou | [nao verificado]
| FOL-01 | `test_FOL_01_dia_comum_contribui_para_folha` | SEM-CAMPO · “480 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:130,138` | Skip SEM-CAMPO |
| FOL-02 | `test_FOL_02_extra_autorizada_no_txt` | SEM-CAMPO · “480 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:146,155` | Skip SEM-CAMPO |
| FOL-03 | `test_FOL_03_dsr_trabalhado_em_rubrica_propria` | Sem skip | `test_inventario_folha.py:159–173` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| FOL-04 | `test_FOL_04_feriado_trabalhado_em_rubrica_propria` | SEM-CAMPO · “0 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:175,185` | Skip SEM-CAMPO |
| FOL-05 | `test_FOL_05_noturno_cct_base_da_0025` | SEM-CAMPO · “660 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:189,198` | Skip SEM-CAMPO |
| FOL-06 | `test_FOL_06_semana_integral_do_horista` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“1.440 normais, DSR devido 240 e DSR descontado 0 no TXT. O emissor não publica normais nem as duas bases de DSR.” | `test_inventario_folha.py:204,210–212` | Skip SEM-CAMPO |
| FOL-07 | `test_FOL_07_falta_decidida_na_rubrica` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“240 minutos na linha de falta. O TXT registra faltas em dias, com as datas em registros 11.” | `test_inventario_folha.py:218,226–227` | Skip SEM-CAMPO |
| FOL-08 | `test_FOL_08_falta_e_dsr_ficam_em_rubricas_distintas` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“DSR descontado 240 e DSR devido 0 no TXT. O emissor não publica essas duas bases em minutos.” | `test_inventario_folha.py:239,245–246` | Skip SEM-CAMPO |
| FOL-09 | `test_FOL_09_atraso_sem_falta_nem_antecipada` | SEM-CAMPO · “450 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:254,262` | Skip SEM-CAMPO |
| FOL-10 | `test_FOL_10_partes_do_trabalhado_e_desconto` | SEM-CAMPO · “1.410 normais no TXT e soma das parcelas com normais. O emissor não tem evento de normais e a lavra não tem essa parcela exclusiva.” | `test_inventario_folha.py:268,282–283` | Skip SEM-CAMPO |
| FOL-11 | `test_FOL_11_quatro_dias_de_borda_do_corte` | SEM-CAMPO · “480 normais de 21/10 no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:292,305` | Skip SEM-CAMPO |
| FOL-12 | `test_FOL_12_noturno_na_virada_da_competencia` | SEM-CAMPO · “660 normais no TXT de outubro. O emissor não tem evento de normais.” | `test_inventario_folha.py:315,324` | Skip SEM-CAMPO |
| FOL-13 | `test_FOL_13_gerar_duas_vezes_mesmos_bytes_e_totais` | Sem skip | `test_inventario_folha.py:333–354` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| FOL-14 | `test_FOL_14_correcao_reemite_e_preserva_historico_e_controles` | SEM-CAMPO · “normais de 450 para 480 no TXT. O emissor não tem evento de normais.”<br>“antes/depois estruturado no aviso ao DP. Pauta expõe texto livre, sem campos de valores por rubrica.” | `test_inventario_folha.py:356,376–377` · `vermelhos.txt:10` | **Vermelho** |
| FOL-15 | Ausente na C3 | — | `test_inventario_folha.py:356–420` · `parcial_interrompida.diff:242–246` | Não rodou | [nao verificado]
| CMP-01 | `test_CMP_01_feriado_fecha_competencia_e_sabado_abre_a_seguinte` | Sem skip | `test_inventario_competencia.py:143–160` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| CMP-02 | `test_CMP_02_feriado_municipal_trabalhado_sem_compensacao` | Sem skip | `test_inventario_competencia.py:162–183` · `vermelhos.txt:3–5` | **Vermelho** |
| CMP-03 | `test_CMP_03_folga_compensatoria_integral_tira_a_dobra` | Sem skip | `test_inventario_competencia.py:185–211` · `vermelhos.txt:3–5` | **Vermelho** |
| CMP-04 | `test_CMP_04_feriado_estadual_coincide_com_um_dsr` | Sem skip | `test_inventario_competencia.py:213–228` · `vermelhos.txt:3–5` | **Vermelho** |
| CMP-05 | `test_CMP_05_plantao_diurno_previsto_no_natal_sem_dobra` | Sem skip | `test_inventario_competencia.py:230–245` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| CMP-06 | `test_CMP_06_vigilante_entra_no_feriado_de_ano_novo` | `@unittest.skip` · “lei: A CCT dos vigilantes concede dobra ao plantão previsto e com qual base?” | `test_inventario_competencia.py:247–248` | Skip LEI |
| CMP-07 | `test_CMP_07_vigilante_entra_na_vespera_de_natal` | `@unittest.skip` · “lei: Havendo dobra na CCT, qual corte aplica a rubrica às horas civis do Natal diante da L-085?” | `test_inventario_competencia.py:257–258` | Skip LEI |
| CMP-08 | `test_CMP_08_vigilante_entra_na_vespera_de_ano_novo` | `@unittest.skip` · “lei: Havendo dobra na CCT, qual corte aplica a rubrica às horas civis do Ano-Novo diante da L-085?” | `test_inventario_competencia.py:265–266` | Skip LEI |
| CMP-09 | `test_CMP_09_horista_admitido_no_sabado_de_dezembro` | `@unittest.skip` · “lei: Qual fórmula e arredondamento apuram o primeiro DSR do horista admitido no sábado?” | `test_inventario_competencia.py:273–274` | Skip LEI |
| CMP-10 | `test_CMP_10_horista_admitido_no_dia_21_apos_feriado` | `@unittest.skip` · “lei: Qual fórmula e arredondamento apuram o DSR do horista admitido no primeiro dia da competência?” | `test_inventario_competencia.py:291–292` | Skip LEI |
| CMP-11 | `test_CMP_11_horista_admitido_no_dia_20_com_dois_repousos` | `@unittest.skip` · “lei: Qual base, divisor e arredondamento apuram os dois DSR quando a primeira semana cruza o corte?” | `test_inventario_competencia.py:312–313` | Skip LEI |
| CMP-12 | `test_CMP_12_desligado_no_dia_20_com_pendencia_entra_no_txt` | Sem skip | `test_inventario_competencia.py:335–359` · `vermelhos.txt:6–8` | **Vermelho** |
| CMP-13 | `test_CMP_13_desligado_no_dia_21_entra_em_dois_txt` | Sem skip | `test_inventario_competencia.py:361–380` · `vermelhos.txt:6–8` | **Vermelho** |
| CMP-14 | `test_CMP_14_desligado_no_meio_da_semana_nao_gera_dsr_posterior` | Sem skip | `test_inventario_competencia.py:382–406` · `vermelhos.txt:6–8` | **Vermelho** |
| CMP-15 | `test_CMP_15_ferias_de_30_dias_atravessam_o_dia_21` | `@unittest.skip` · “lei: Qual competência e unidade da rubrica de férias e do terço no TXT quando o gozo cruza o corte?” | `test_inventario_competencia.py:408–409` | Skip LEI |
| BAT-01–15 | Ausentes dos quatro módulos | — | `app/folha/tests/_inventario_c3_mutantes.py:12–16,74–103` · `L3/r.md:9–23` · `censo_item1b/r.md:14` | Não rodaram |
| CCT-01–12 | Ausentes dos quatro módulos | — | `app/folha/tests/_inventario_c3_mutantes.py:12–16,74–103` · `L5/r.md:15–26` · `censo_item1b/r.md:23` | Não rodaram |
| INT-01–05 | Ausentes dos quatro módulos | — | `app/folha/tests/_inventario_c3_mutantes.py:12–16,74–103` · `L5/r.md:34–38` · `censo_item1b/r.md:15` | Não rodaram |

## B. Conferência do catálogo

[`app/folha/catalogo_rubricas.py:13`](/home/ronald/codex_ws/39cac5b51f20d6bd161a3d71f47133f8b3f4c182/app/folha/catalogo_rubricas.py:13) importa linhas TSV para `RubricaCatalogo`. O arquivo inteiro contém **zero entradas literais de rubrica**. A existência de registros importados fica **[nao verificado]**. O código associa falta diurna ao **8792** no TXT, e um teste cadastra esse código como `Falta Diurna` na sua fixture. `app/folha/catalogo_rubricas.py:1–46` · `app/folha/export.py:233–236,749–753` · `app/folha/tests/test_pdf_export_conservacao.py:44–46`

| ID | O que o caso espera e onde | Rubrica e linha no código |
|---|---|---|
| CMP-09 | A C3 descreve o primeiro DSR do horista, sem código de rubrica nas asserções. O parcial C4 checa ausência de falta, desconto e cobrança no DSR de 06/12. `app/folha/tests/test_inventario_competencia.py:273–289` · `parcial_interrompida.diff:117–136,271–286` | `dsr` aparece como opção de evento em `app/folha/models.py:31`. A associação do caso a um código é **[nao verificado]**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. |
| CMP-10 | A C3 descreve o primeiro DSR após admissão no dia 21, sem código de rubrica nas asserções. O parcial C4 checa ausência de falta, desconto e cobrança no repouso seguinte. `app/folha/tests/test_inventario_competencia.py:291–310` · `parcial_interrompida.diff:138–157,271–286` | `dsr` aparece como opção de evento em `app/folha/models.py:31`. A associação do caso a um código é **[nao verificado]**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. |
| CMP-11 | A C3 descreve dois repousos após admissão no dia 20, sem código de rubrica nas asserções. O parcial C4 checa ausência de falta, desconto e cobrança nos dois repousos. `app/folha/tests/test_inventario_competencia.py:312–333` · `parcial_interrompida.diff:159–183,271–286` | `dsr` aparece como opção de evento em `app/folha/models.py:31`. A associação do caso a um código é **[nao verificado]**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. |
| CMP-15 | A C3 menciona férias e terço como lançamentos candidatos, sem código fixado. O parcial C4 checa ausência de falta, desconto e cobrança nos dois recortes. `app/folha/tests/test_inventario_competencia.py:408–414,434–442` · `parcial_interrompida.diff:191–225,271–286` | O export documenta férias e terço no módulo próprio do Domínio e identifica **8792** como a falta a evitar. Códigos de férias e terço **[nao verificado]**. Sem entradas literais em `app/folha/catalogo_rubricas.py:1–46`. `app/folha/export.py:207–214` |
| AUS-09 | O caso aparece no parcial C4, que checa ausência de falta, desconto e cobrança nos cinco dias de afastamento INSS. Código de rubrica esperado pelo caso **[nao verificado]**. `parcial_interrompida.diff:271–286,296–306` | A referência no export para falta diurna é **8792**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. `app/folha/export.py:233–236,749–753` |
| AUS-12 | O caso aparece no parcial C4, que checa ausência de falta, desconto e cobrança nos recortes de 12 e 18 dias de férias. Código de rubrica esperado pelo caso **[nao verificado]**. `parcial_interrompida.diff:271–286,322–337` | O export identifica **8792** como a falta a evitar durante férias. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. `app/folha/export.py:207–214` |

## FALTA PARA FECHAR O ITEM 1

- **Censo.** Recuperar as entregas L2/L4 e a saída nominal da C3 para confirmar os verdes de **AUS-07, FOL-03, FOL-13, CMP-01 e CMP-05**. `censo_item1b/r.md:56` · `s.log:9–16`
- **Sonda.** Obter a linha raspada do `Feriado` da A1 com nome, data, abrangência, UF, município e fonte. A data municipal da competência 12 segue **[nao verificado]**. `app/docs/RELATO.md:15054` · `app/core/models.py:5–22`
- **Leitura.** Obter a cláusula de feriado no 12×36 e a decisão sobre dobra e base de apuração para CMP-06/07/08 e ESC-14. Recuperar o texto e a decisão de Q1–Q7 da L2. `censo_item1b/r.md:58` · `app/docs/RELATO.md:149,15042,15167,15187`
- **Leitura.** Fechar as quatro perguntas de BAT-02/03/04/05/12 e as sete perguntas de regra da L5. Vincular INT-01–05 ao corte de 17/11 e reconciliar INT-03 com o S6. `L3/r.md:34–37` · `L5/r.md:42–49` · `app/docs/PROMPTS.md:2535–2536` · `app/docs/RELATO.md:3110`
- **Censo.** Obter a especificação externa do Domínio para FOL-15. A presença de rubricas no catálogo efetivamente importado segue **[nao verificado]**. `parcial_interrompida.diff:242–246` · `app/folha/catalogo_rubricas.py:13–43`
- **Construtor.** Confirmar `ID → teste` de BAT, CCT e INT nas demais rodadas, implementar os casos faltantes com gabarito decidido e colher saída nominal com hash. Colher a mesma evidência para a C4 retomada, incluindo as seis checagens da tabela B. `L3/r.md:3,9–23` · `L5/r.md:3,15–38` · `app/docs/RELATO.md:15169–15175,15187`
- **Construtor.** Colher a saída nominal da C5 para CMP-02/03/04 e AUS-05 com o instrumento corrigido, e para CMP-12/13 com H12. Registrar o veredito posterior da asserção de DSR de CMP-14. `app/docs/RELATO.md:15171,15176` · `app/folha/export.py:54–60` · `app/docs/BACKLOG.md:2264`

## 02/12 19:14 · sessao 3e374c886cda · PISTA3-NA-ESTEIRA · construtor · origem=Code

A cura dos cinco itens está na worktree em `bin/suite.sh` e `bin/tests/test_suite_pista_c16.sh`. O HEAD segue em `f36297260f971e546f46281425695ea6a62a8353` pelo veto a `git commit` do brief. O selo de host e o modo `--red-base` retornaram `0`. Em cada RED, a asserção do cenário retornou `1` pelo motivo esperado. `bin/suite.sh:390–419,483–512,548–670`, `bin/tests/test_suite_pista_c16.sh:195–281`

| Item | Sítio | RED na c15 | Mutante acusado | rc do selo |
|---|---|---|---|---|
| 1 | `bin/suite.sh:548,602–618` | `pre-opus` aceito com `espera` rc `71`, com e sem cabeçalho, chamava a trava. A cura devolve `71` sem chamar a trava. `bin/tests/test_suite_pista_c16.sh:154–157,212–214` | `repete_recusa` reinsere a ida à VM após o aceite. `bin/tests/test_suite_pista_c16.sh:247–256` | `0` |
| 2 | `bin/suite.sh:483–504` | Cabeçalho, `inicio=` ou `fim=` repetido interrompia a estimativa antes da próxima amostra. Com outra amostra válida, o pouso certifica e chama a trava zero vezes. `bin/tests/test_suite_pista_c16.sh:158–169,215–218` | `infra_historico` e `infra_data` restauram o rc `71` prematuro. `usa_cabecalho_ambiguo` e `usa_data_repetida` deixam a amostra ambígua contaminar a estimativa. `bin/tests/test_suite_pista_c16.sh:257–270` | `0` |
| 3 | `bin/suite.sh:508–512` | `1800,5 s` chegava a `pede`. O cenário também confere que `1800 s` exatos passam. `bin/tests/test_suite_pista_c16.sh:170–179,219` | `trunca_espera` volta a dividir por dois antes de comparar. `bin/tests/test_suite_pista_c16.sh:271–272` | `0` |
| 4 | `bin/suite.sh:595–610` | Cabeçalho seguido de dois `255` vazios chegava ao juiz, inclusive na variante com `oom=0` no cabeçalho. A cura dá `71` na terceira tentativa, com zero chamadas a `log`, juiz e trava. `bin/tests/test_suite_pista_c16.sh:180–184,220–222` | `entrega_cabecalho` substitui a exigência de `imagem=` pela presença de qualquer bloco. `bin/tests/test_suite_pista_c16.sh:273–277` | `0` |
| 5 | `bin/suite.sh:390–419,635–645`, `bin/pista_certifica.sh:60–72,106–112` | `oom=` contraditório ou ausente na releitura barrava a prova antes do juiz. O selo compara os bytes entregues, confere a recusa do juiz e uma única ida à trava. `bin/tests/test_suite_pista_c16.sh:51–62,185–191,223–225` | `veto_oom` devolve `oom=` aos campos julgados pelo coletor no pouso. `bin/tests/test_suite_pista_c16.sh:278–281` | `0` |

No item 2, se o recibo descartado era a única amostra, vale a regra já selada de **fila sem medida**. A trava entra antes do aceite, com zero `pede`. `bin/suite.sh:483–504`, `bin/tests/test_suite_pouso_na_pista.sh:660–676`, `bin/tests/test_suite_pista_c16.sh:158–163`

### FILA

- As âncoras de `veredito_de_outro_job`, `id_do_recibo_frouxo` e `sha_do_recibo_frouxo` já estão ausentes na c15. A execução integral do selo de rota está [nao verificado]. A preparação original dele cria commits Git. `bin/tests/test_suite_rota_pista.sh:145–151,407–414,427,442–443`, `bin/suite.sh:599`
- O selo estático retornou `0`. A proposta abaixo passou em `patch --dry-run` e o selo de pouso proposto retornou `0` numa cópia, com as pausas retiradas e o juiz redirecionado para a fixture. Certificação pelo Code, verificação pelo opus e pista real estão [nao verificado]. `bin/tests/test_suite_sh.sh:139–140`, `bin/tests/test_suite_pouso_na_pista.sh:45–61,981–1003,1176`, `CLAUDE.md:387–392`

### Patch para o opus

Os dois selos referenciam o certificador da lista fechada. O diff fica na resposta para aplicação pelo opus. `CLAUDE.md:389–393`, `bin/tests/test_suite_rota_pista.sh:35`, `bin/tests/test_suite_pouso_na_pista.sh:45–47`

```diff
--- a/bin/tests/test_suite_rota_pista.sh
+++ b/bin/tests/test_suite_rota_pista.sh
@@ -8,5 +8,5 @@
 # antes do aceite, recusa do certificador e vermelho remoto ficam no selo test_suite_pouso_na_pista.sh); o RECORTE de pouso, [nao verificado]
-# --seco, chamada sem --dir, REGUA_DB e flag depois de `--` NAO vao. Antes do aceite (pista fora, fila acima de 30 min, chamada incompativel) e na
-# recusa sem execucao (71) a porta cai na VM pela trava com `ROTA VM: <motivo>`; DEPOIS do aceite nunca cai: o veredito
-# e o do job, e a falha de transporte e `ERRO-INFRA PISTA` (rc 71).
+# --seco, chamada sem --dir, REGUA_DB e flag depois de `--` NAO vao. Antes do aceite (pista fora, fila acima de 30 min, chamada incompativel)
+# a porta cai na VM pela trava com `ROTA VM: <motivo>`; depois do aceite, para recorte e pre-opus, vale o veredito do
+# job e falha de transporte sai `ERRO-INFRA PISTA` (rc 71).
 #
@@ -326,6 +326,6 @@
   /bin/grep -q '^ROTA ESTIMATIVA: ' "$a/out" || { echo "  fila cheia: o calculo da estimativa nao foi ao log"; ok=1; }
-  _caso_vm "$a" recusa 'recusa' 1 --dir "$c" --only appA || ok=1
+  _caso_infra "$a" recusa 'recibo incompleto' || ok=1
   _caso_vermelho "$a" || ok=1
   _caso_cai "$a" || ok=1
-  _caso_infra "$a" recusa255 || ok=1
+  _caso_infra_recusa255 "$a" || ok=1
   _caso_infra_parcial "$a" || ok=1
@@ -338,3 +338,3 @@
   _caso_infra_ran0 "$a" || ok=1
-  _caso_vm_recusa_nua "$a" || ok=1
+  _caso_infra "$a" recusa_nua 'espera sem o recibo' || ok=1
   _caso_infra_recusa_nua_ran "$a" || ok=1
@@ -359,3 +359,3 @@
   _caso_rc "$a" curto_verm 1 || ok=1
-  _caso_rc "$a" recusa_img 71 || ok=1
+  _caso_rc_recusa_img "$a" || ok=1
   _caso_pouso "$a" || ok=1
@@ -367,3 +367,3 @@
 
-_caso_infra_recusa255() { _caso_infra "$1" recusa255; }
+_caso_infra_recusa255() { _caso_infra "$1" recusa255 'status do ssh'; }
 _caso_infra_parcial() { local ok=0; _caso_infra "$1" parcial 'recibo incompleto' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
@@ -378,4 +378,2 @@
 _caso_infra_ran0() { _caso_infra "$1" ran0 'rc 0 sem prova no log'; }
-# 71 SEM cabecalho depois do aceite: so e recusa (VM) se nada rodou; com Ran ou com o recibo de outro job e ERRO-INFRA [nao verificado]
-_caso_vm_recusa_nua() { _caso_vm "$1" recusa_nua 'sem recibo nem Ran' 1 --dir "$1_copia" --only appA; }
 _caso_infra_recusa_nua_ran() { _caso_infra "$1" recusa_nua_ran 'espera sem o recibo'; }
@@ -424,3 +422,3 @@
 _mutante recusa_qualquer_71 '  [ "$jrc" = "$erc" ] || { _rota_infra' '  [ "$jrc" = 71 ] || [ "$jrc" = "$erc" ] || { _rota_infra' \
-  "_caso_infra_recusa255" 'caiu na VM depois do aceite'
+  _caso_infra_recusa255 "o ERRO-INFRA nao nomeia 'status do ssh'"
 # (o recibo parcial sem imagem= cai em DUAS guardas, completo e oom=0: o mutante oom_ignorado prova a segunda)
@@ -429,4 +427,2 @@
 _mutante ran_so_do_recibo '{ [ -z "$ran_r" ] || [ "$ran_r" = "$ran_l" ]; }' '[ "$ran_r" = "$ran_l" ]' _caso_rc_curto 'rc 71 (esperado 0)'
-_mutante recusa_com_imagem '[ "$jrc" = 71 ] && [ -z "$completo" ] && [ -z "$ran_r" ]' '[ "$jrc" = 71 ] && [ -z "$ran_r" ]' \
-  _caso_rc_recusa_img 'caiu na VM depois do aceite'
 _mutante foto_leva_o_index_inteiro '&& GIT_INDEX_FILE="$idx/foto" git -C "$DIR" write-tree)' '&& GIT_INDEX_FILE="$idx/index" git -C "$DIR" write-tree)' \
@@ -437,12 +433,6 @@
 _mutante rc0_com_ran0_no_log ' && [[ "$ran_l" =~ ^Ran\ [1-9] ]]' '' _caso_infra_ran0 'rc 0 (esperado 71)'
-_mutante recusa_nua_vira_infra '&& { _rota_vm "recusa sem execucao (job=$id: espera rc 71 sem recibo nem Ran)"; return; }' '&& :' \
-  _caso_vm_recusa_nua 'esperado 1 ida a trava, veio 0'
-_mutante recusa_nua_com_ran '[ -z "$ran_r$ver_r" ] && ' '' _caso_infra_recusa_nua_ran 'caiu na VM depois do aceite'
-_mutante recusa_nua_de_outro_id " && ! /bin/grep -q '^id=' <<< \"\$esp\"" '' _caso_infra_recusa_outro_id 'caiu na VM depois do aceite'
 _mutante id_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=$sha rc=[0-9]+( |\$)"' _caso_infra_outro_id 'rc 0 (esperado 71)'
 _mutante sha_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=$id sha=[^ ]+ rc=[0-9]+( |\$)"' _caso_infra_outro_sha 'rc 0 (esperado 71)'
-_mutante recusa_nua_com_imagem '[ -z "$ran_r$ver_r" ] && [ -z "$completo" ] && ' '[ -z "$ran_r$ver_r" ] && ' _caso_infra_recusa_nua_img 'caiu na VM depois do aceite'
-_mutante recusa_cab_com_ran '[ -z "$ran_r" ] && [ -z "$ver_r" ] && { _rota_vm' '[ -z "$ver_r" ] && { _rota_vm' _caso_infra_recusa_cab_ran 'caiu na VM depois do aceite'
-_mutante recusa_cab_com_veredito '[ -z "$ver_r" ] && { _rota_vm' '{ _rota_vm' _caso_infra_recusa_cab_ver 'caiu na VM depois do aceite'
-_mutante incompleto_mascarado '[ -n "$completo" ] || { _rota_infra' 'true || { _rota_infra' _caso_infra_parcial "o ERRO-INFRA nao nomeia 'recibo incompleto'"
+_mutante incompleto_mascarado '[ -n "$completo" ] || { _rota_infra "job=$id recibo incompleto' \
+  'true || { _rota_infra "job=$id recibo incompleto' _caso_infra_parcial "o ERRO-INFRA nao nomeia 'recibo incompleto'"
 _mutante veredito_so_do_recibo '{ [ -z "$ver_r" ] || [ "$ver_r" = "$ver_l" ]; }' '[ "$ver_r" = "$ver_l" ]' _caso_rc_curto 'rc 71 (esperado 0)'
@@ -455,4 +445,2 @@
 _mutante espera_71_sem_break '[ "$erc" = 71 ] && break' ':' _caso_infra_recusa_cab_ran 'espera chamado 3 vez(es) (esperado 1)'
-_mutante recusa_nua_ignora_ran '[ -z "$ran_r$ver_r" ]' '[ -z "$ver_r" ]' _caso_infra_recusa_nua_so_ran 'caiu na VM depois do aceite'
-_mutante recusa_nua_ignora_veredito '[ -z "$ran_r$ver_r" ]' '[ -z "$ran_r" ]' _caso_infra_recusa_nua_so_ver 'caiu na VM depois do aceite'
 _mutante rc0_com_qualquer_veredito '[[ "$ver_l" == OK* ]]' '[ -n "$ver_l" ]' _caso_infra_rc0_failed 'rc 0 (esperado 71)'
--- a/bin/tests/test_suite_pouso_na_pista.sh
+++ b/bin/tests/test_suite_pouso_na_pista.sh
@@ -183,3 +183,5 @@
           1:*) ;;
-          2:recibo_mais_novo) ;;
+          2:recibo_mais_novo)
+            printf 'id=%s sha=%s rc=0 oom=0 leitura=2\nimagem=sha256:remota\n' "$2" "$sha" | tee "$SELO_DIR/espera.job"
+            exit 0 ;;
           2:255_com_saida_contraditoria)
@@ -417,4 +419,4 @@
   pouso recibo_mais_novo 7 [nao verificado]
-  igual 3 "$(conta "^pista3 espera $JOB$")" 'coleta com dois recibos perdeu o limite de tres esperas' \
-    && igual 1 "$(conta "^juiz $SELO_HEAD$")" 'recibo mais novo nao chegou ao certificador uma vez' \
+  igual 1 "$(conta "^juiz $SELO_HEAD$")" 'recibo mais novo nao chegou ao certificador uma vez' \
+    && igual 2 "$(conta "^pista3 espera $JOB$")" 'coleta ignorou o recibo completo da segunda espera' \
     && contem out "RECIBO PISTA: id=$JOB sha=$SELO_HEAD rc=0 oom=0 leitura=2" 'segundo recibo nao substituiu o primeiro' \
@@ -543,3 +545,3 @@
 
-caso_oom_contraditorio() {
+caso_oom_contraditorio_historico() {
   releitura_infra oom_contraditorio oom 'primeiro oom contraditorio chegou ao juiz e a VM'
@@ -547,2 +549,23 @@
 
+caso_oom_contraditorio() {
+  pouso oom_contraditorio 7 [nao verificado]
+  igual 7 "$RC" 'OOM contraditorio perdeu o rc da repeticao' \
+    && contem out 'oom= no recibo: 2)' 'juiz nao contou as duas chaves oom=' \
+    && contem out 'certifica_rc=1' 'recusa nao veio do juiz' \
+    && igual 1 "$(conta '^juiz ')" 'juiz nao recebeu o recibo bruto uma vez' \
+    && igual 1 "$(conta '^trava$')" 'recusa do juiz nao repetiu uma vez pela trava'
+}
+
+coleta_incompleta() {
+  local modo="$1" origem="$2"
+  pouso "$modo" 7 [nao verificado]
+  igual 3 "$(conta "^pista3 espera $JOB$")" 'coleta incompleta perdeu o limite' \
+    && contem out "ROTA PISTA: coleta job=$JOB espera_rc=255 recibo_rc=$origem" 'coleta perdeu a origem do recibo' \
+    && igual 71 "$RC" 'bloco sem imagem saiu da coleta' \
+    && igual 0 "$(conta '^(pista3 log |juiz |trava$|vm )')" 'bloco sem imagem avancou alem da espera'
+}
+caso_queda_incompleta() { coleta_incompleta recibo_antes_da_queda 0; }
+caso_255_identico_incompleto() { coleta_incompleta releitura_identica 255; }
+caso_dois_255_identicos_incompletos() { coleta_incompleta releitura_identica_2x 255; }
+
 caso_parcial_255() {
@@ -856,4 +879,5 @@
 brancos=(CR VT FF)
-casos=(caso_rota caso_recibo_parcial caso_imagem_com_tab caso_recibo_antes_da_queda caso_recibo_sem_sucesso caso_recibo_mais_novo
-       c_255_com_saida_contraditoria caso_perde_oom caso_releitura_rc71 caso_releitura_sha caso_releitura_identica caso_releitura_identica_2x caso_releitura_retorna
+casos=(caso_rota caso_recibo_parcial caso_imagem_com_tab caso_queda_incompleta caso_recibo_sem_sucesso caso_recibo_mais_novo
+       c_255_com_saida_contraditoria caso_releitura_rc71 caso_releitura_sha
+       caso_255_identico_incompleto caso_dois_255_identicos_incompletos caso_releitura_retorna
        caso_releitura_duplicada caso_releitura_cr caso_releitura_vt caso_releitura_ff
@@ -861,3 +885,3 @@
        caso_legado_cabecalho caso_legado_oom caso_legado_imagem_de_outro caso_legado_rc_contraditorio
-       caso_estimativa_brancos caso_estimativa_duplicada caso_estimativa_inicio_repetido caso_estimativa_fim_repetido
+       caso_estimativa_brancos
        caso_certificacao caso_fora caso_vermelho caso_raiz_limpa caso_sha_log caso_sha_vm caso_infra caso_limites
@@ -894,3 +918,3 @@
   done
-  reprova base_c13_oom caso_oom_contraditorio 'primeiro oom contraditorio chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
+  reprova base_c13_oom caso_oom_contraditorio_historico 'primeiro oom contraditorio chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
   reprova base_c13_legado_cabecalho caso_legado_cabecalho 'legado_cabecalho: brancos esconderam o vermelho da pista (esperado 7, veio 71)' || falhou=1
@@ -1015,6 +1039,6 @@
   '        recibo_efetivo=' \
-  caso_recibo_antes_da_queda 'queda nas releituras apagou o primeiro recibo (esperado 0, veio 71)' || falhou=1
+  caso_queda_incompleta 'coleta perdeu a origem do recibo' || falhou=1
 mutante guarda_recibo_sem_sucesso 'if [ "$erc" = 255 ] && [ "$recibo_efetivo" = 0 ]' \
   'if [ "$erc" = 255 ] && [ -n "$recibo_efetivo" ]' \
-  caso_recibo_sem_sucesso 'coleta recuperou recibo de espera sem rc 0 (esperado 71, veio 7)' || falhou=1
+  caso_recibo_sem_sucesso 'coleta sem sucesso perdeu a falha de transporte' || falhou=1
 publicacao='if [ "$ultimo_erc" != 255 ] || [ -s "$_RP_PROVAS/espera.leitura" ] || [ "$erc" != 0 ]; then'
@@ -1022,3 +1046,3 @@
   'if [ "$recibo_rc" != 0 ]; then' \
-  caso_recibo_mais_novo 'segundo recibo nao substituiu o primeiro' || falhou=1
+  caso_recibo_mais_novo 'recibo mais novo nao chegou ao certificador uma vez' || falhou=1
 saida_contraditoria='if { [ "$erc" = 255 ] && [ -s "$_RP_PROVAS/espera" ]; } || [ "$faixa" = d ]; then'
@@ -1026,3 +1050,3 @@
   'if [ "$erc" = 255 ] && [ -s "$_RP_PROVAS/espera.leitura" ]; then' \
-  c_255_com_saida_contraditoria '255 com saida contraditoria certificou recibo antigo (esperado 71, veio 0)' || falhou=1
+  c_255_com_saida_contraditoria 'infra perdeu a contradicao ou confundiu os status' || falhou=1
 preserva_guardado=$(cat <<'SH'
@@ -1037,7 +1061,5 @@
 # Preservar o guardado quando o bloco novo perde oom=.
-mutante preserva_guardado_ao_perder_oom '      if [ -s "$_RP_PROVAS/espera.leitura" ]; then' "$preserva_guardado" \
-  caso_perde_oom 'perda de oom= certificou recibo antigo (esperado 71, veio 0)' || falhou=1
 mutante preserva_guardado_ao_perder_oom/rc71 '      if [ -s "$_RP_PROVAS/espera.leitura" ]; then' "$preserva_guardado" \
-  caso_releitura_rc71 'releitura com rc=71 certificou recibo antigo (esperado 71, veio 0)' || falhou=1
-mutante ignora_sha_da_releitura 'for campo in rc sha oom; do' 'for campo in rc oom; do' \
+  caso_releitura_rc71 'infra sem o campo contraditorio' || falhou=1
+mutante ignora_sha_da_releitura 'local -a tokens=() campos=(rc sha)' 'local -a tokens=() campos=(rc)' \
   caso_releitura_sha 'releitura com SHA diferente chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
@@ -1057,3 +1079,3 @@
 mutante aceita_primeiro_campo_contraditorio 'if [[ -n "${atual[$campo]:-}" && "${atual[$campo]}" != "$token "* ]]; then' 'if false; then' \
-  caso_oom_contraditorio 'primeiro oom contraditorio chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
+  caso_legado_rc_contraditorio 'legado tomou o primeiro rc= contraditorio (esperado 71, veio 0)' || falhou=1
 mutante 255_aceita_bytes_novos 'cmp -s "$_RP_PROVAS/espera" "$_RP_PROVAS/espera.job"' 'true' \
@@ -1066,10 +1088,5 @@
   caso_estimativa_brancos 'brancos esconderam a duracao do recibo da estimativa (esperado 0, veio 7)' || falhou=1
-mutante estimativa_awk_campo_1 'if (cabecalho == pedido)' 'if ($1 == pedido)' \
-  caso_estimativa_duplicada 'estimativa aceitou recibo com cabecalho duplicado (esperado 71, veio 0)' || falhou=1
-for campo in inicio fim; do
-  mutante "estimativa_aceita_campo_repetido/$campo" 'if [[ " $l " == *" $campo="*" $campo="* ]]; then' 'if false; then' \
-    "caso_estimativa_${campo}_repetido" "estimativa tomou o ultimo $campo= (esperado 71, veio 0)" || falhou=1
-done
+# Historico ambiguo, corte da fila e OOM do pouso: test_suite_pista_c16.sh. [nao verificado]
 mutante rejeita_releitura_identica 'cmp -s "$_RP_PROVAS/espera" "$_RP_PROVAS/espera.job"' 'false' \
-  caso_releitura_identica 'releitura identica com SSH 255 foi tratada como contradicao (esperado 0, veio 71)' || falhou=1
+  caso_255_identico_incompleto 'coleta incompleta perdeu o limite (esperado 3, veio 2)' || falhou=1
 # recibo_rc x recibo_efetivo (verificador ver8 item 3, laudo c10): a linha `coleta` diz o status do SSH que trouxe os
@@ -1077,17 +1094,17 @@
 mutante grava_erc_normalizado 'recibo_rc=$ultimo_erc' 'recibo_rc=$erc' \
-  caso_releitura_identica 'recibo_rc nao e o status do SSH que trouxe os bytes publicados' || falhou=1 [nao verificado]
+  caso_255_identico_incompleto 'coleta perdeu a origem do recibo' || falhou=1
 mutante origem_sobrescrita_a_cada_leitura '      esp=$(<"$_RP_PROVAS/espera.job")' \
   $'      recibo_rc=$ultimo_erc\n      esp=$(<"$_RP_PROVAS/espera.job")' \
-  caso_recibo_antes_da_queda 'recuperacao confundiu os status da ultima espera e do recibo' || falhou=1
+  caso_queda_incompleta 'coleta perdeu a origem do recibo' || falhou=1
 mutante reaproveita_pelo_rc_do_ssh 'if [ "$erc" = 255 ] && [ "$recibo_efetivo" = 0 ]' \
   'if [ "$erc" = 255 ] && [ "$recibo_rc" = 0 ]' \
-  caso_releitura_identica 'releitura identica parou por outro motivo' || falhou=1
+  caso_255_identico_incompleto 'coleta perdeu a origem do recibo' || falhou=1
 mutante compara_pelo_rc_do_ssh '[ "$recibo_efetivo" = 0 ] && cmp -s' '[ "$recibo_rc" = 0 ] && cmp -s' \
-  caso_releitura_identica_2x 'releitura identica 2x reaproveitou pelo status do SSH, nao pelo efetivo' || falhou=1
+  caso_dois_255_identicos_incompletos 'coleta perdeu a origem do recibo' || falhou=1
 mutante ignora_leitura_ssh_nao_zero '      if [ -s "$_RP_PROVAS/espera.leitura" ]; then' \
   '      if [ "$erc" = 0 ] && [ -s "$_RP_PROVAS/espera.leitura" ]; then' \
-  caso_releitura_retorna 'terceira leitura apagou a contradicao da segunda (esperado 71, veio 0)' || falhou=1
+  caso_releitura_retorna 'infra sem o campo contraditorio' || falhou=1
 mutante ignora_blocos_duplicados "$saida_contraditoria" \
   'if [ "$erc" = 255 ] && [ -s "$_RP_PROVAS/espera" ]; then' \
-  caso_releitura_duplicada 'releitura com blocos conflitantes do job foi descartada (esperado 71, veio 0)' || falhou=1
+  caso_releitura_duplicada 'infra sem contradicao na leitura duplicada' || falhou=1
 mutante sem_juiz 'bash "$RAIZ/bin/'"$juiz"'" "$sha" "$_RP_PROVAS/log" "$_RP_PROVAS/espera.job"; cert_rc=$?' 'cert_rc=0' \
@@ -1105,4 +1122,2 @@
   caso_sha_vm 'repetiu com HEAD alterado' || falhou=1
-mutante fallback_depois_da_recusa '&& [ "$_RP_POUSO" = 0 ] && { _rota_vm' '&& { _rota_vm' \
-  caso_infra 'recusa apos aceite virou fallback de pouso' || falhou=1 [nao verificado]
 mutante inclui_recorte 'in 0:pouso*) _rota_vm' 'in 0:pousoXX*) _rota_vm' \ [nao verificado]
```

## 02/12 19:08 · sessao 37cf0dcb5190 · INVENTARIO-PELA-REGRA · leitura · origem=Code

## Item 1 — Inventário pela regra

A C3 rodou quatro módulos na VM sobre `39cac5b51`. O resultado foi `Ran 50`, `rc=1`, 17 falhas em **10 IDs** e 46 skips. O registro da publicação discrimina **7 `skip LEI` e 39 `skip SEM-CAMPO`**. As cinco marcas `.` do log compacto e os skips `SEM-CAMPO` ficam **[nao verificado] por ID**. Os sete `skip LEI` têm identificação pelos decoradores da base da C3, visíveis no lado removido do diff da C4. `s.log:9–16,397–399` · `s.rc:1` · `vermelhos.txt:1–10` · `app/docs/RELATO.md:15074,15082,15167,15170` · `parcial_interrompida.diff:74,89,103,117,138,159,191`

### Tabela refeita

Os três anexos chamados `r.md` aparecem abaixo como `censo_item1/r.md`, `L3/r.md` e `L5/r.md`. As linhas são contadas a partir do conteúdo de cada anexo.

| Requisito | Caso escrito e veredito por ID | Lacuna |
|---|---|---|
| **Escala** | 15 casos escritos. **Vermelho C3:** ESC-12, com 0 de 240 min. **Não rodado na C3:** ESC-08, ESC-09 e ESC-14, cujos métodos entram no parcial da C4. **Verde C2:** ESC-11. `censo_item1/r.md:9` · `vermelhos.txt:9` · `s.log:18–36` · `parcial_interrompida.diff:371–412,421–444` · `app/docs/RELATO.md:15063` | C3 para ESC-01–07, ESC-10, ESC-11, ESC-13 e ESC-15 **[nao verificado]**. `s.log:9–16` |
| **Ausência/férias** | 12 casos escritos. **Vermelho C3:** AUS-03 e AUS-05. **Não rodado na C3:** AUS-09, AUS-11 e AUS-12, cujos métodos entram no parcial. A T2 classificou a asserção de AUS-05 como problema de instrumento. `censo_item1/r.md:10` · `vermelhos.txt:1–2` · `parcial_interrompida.diff:296–306,316–337` · `app/docs/RELATO.md:15171` | C3 para AUS-01, AUS-02, AUS-04, AUS-06–08 e AUS-10 **[nao verificado]**. `s.log:9–16` |
| **Folha/export** | 15 casos escritos. **Vermelho C3:** FOL-14, nas verificações de reemissão, vigência e aviso ao DP. **Não rodado na C3:** FOL-15, cujo método entra no parcial com skip externo. **Verde C2:** FOL-03 e FOL-13. `censo_item1/r.md:11` · `vermelhos.txt:10` · `s.log:337–394` · `parcial_interrompida.diff:242–246` · `app/docs/RELATO.md:15063` | C3 para FOL-01–13 e especificação do leiaute Domínio de FOL-15 **[nao verificado]**. `s.log:9–16` · `parcial_interrompida.diff:242–246` |
| **Batida/espúria — L3** | **15 escritos**, BAT-01–15. **0 incorporados e 0 rodados na C3**. Veredito nesse recorte para BAT-01–15: **não rodado**. `L3/r.md:3,9–23` · `app/docs/RELATO.md:15073–15074,15082` | Quantos viraram teste ou rodaram em outra rodada do Inventário **[nao verificado]**. A rodada histórica do cartão pertence à CADEIA-20. `L3/r.md:3` · `app/docs/RELATO.md:2483` |
| **Intermitente — L5** | **5 escritos**, INT-01–05. **0 incorporados e 0 rodados na C3**. Veredito nesse recorte para INT-01–05: **não rodado**. O S6 tem execução histórica própria, `Ran 31 OK`, e asserção de 720 min trabalhados, zero HE100 e zero HE100-feriado. `L5/r.md:3,34–38` · `app/docs/RELATO.md:15073–15074,15082,3087` · `app/ponto/tests/test_s6_intermitente_feriado.py:115–137` | Quantos viraram teste ou rodaram em outra rodada do Inventário **[nao verificado]**. INT-03 escreve 240 min em dobro para a chamada avulsa em feriado. Falta registrar como esse gabarito se aplica ao corte de 17/11 e ao complemento de 18/11. `L5/r.md:3,36,49` · `app/docs/PROMPTS.md:2535–2536` · `app/docs/RELATO.md:3110` |
| **Feriado da comp. 12** | **Vermelho C3:** CMP-02, municipal trabalhado, CMP-03, compensação integral, e CMP-04, estadual coincidente com DSR. Os três falharam na presença do feriado no conjunto da fixture. A T2 registrou município ausente no posto. `vermelhos.txt:3–5` · `s.log:98–167` · `app/docs/RELATO.md:15171` | Data do cadastro municipal e rodada com fixture corrigida **[nao verificado]**. 10/12 é a data usada no teste. Veredito nominal de CMP-01 e CMP-05 **[nao verificado]**. `s.log:9–16,98–143` · `app/docs/RELATO.md:15054,15060,15176` |
| **Admissão na borda 20/21** | **Skip LEI C3:** CMP-09, admissão no sábado e primeiro DSR, CMP-10, admissão no dia 21 após feriado, e CMP-11, admissão no dia 20 com dois repousos. `parcial_interrompida.diff:117–125,138–146,159–169` · `app/docs/RELATO.md:15167,15170` | A C4 escreveu a checagem de falta e cobrança para os três. Conferência do catálogo e execução **[nao verificado]**. `parcial_interrompida.diff:136,157,183` · `app/docs/RELATO.md:15169–15175` |
| **Desligamento na borda 20/21** | **Vermelho C3:** CMP-12, desligamento no dia 20, CMP-13, no dia 21, e CMP-14, DSR posterior ao desligamento. Em CMP-14, a asserção de DSR recebeu 1 semana e esperava 0. H12 manda as verbas para a rescisão quando a demissão ocorre até o fim da janela. `vermelhos.txt:6–8` · `s.log:170–334` · `app/folha/export.py:54–60` | Rodada da C5 com CMP-12/13 revistos e veredito posterior de CMP-14 **[nao verificado]**. `app/docs/RELATO.md:15171,15176` · `app/docs/BACKLOG.md:2264` |
| **Férias na borda 20/21** | **Skip LEI C3:** CMP-15, férias de 30 dias cruzando o dia 21. O parcial troca a checagem pela ausência de falta e cobrança nos dois recortes. `parcial_interrompida.diff:191–225` · `app/docs/RELATO.md:15167,15169–15170` | Conferência do catálogo e execução da nova checagem **[nao verificado]**. O código registra férias e terço no módulo próprio do Domínio. `app/folha/export.py:207–214` · `app/docs/RELATO.md:15169–15175` |

### CCT vigilantes — L5

**12 escritos**, CCT-01–12, cobrindo os dez parâmetros pedidos e dois casos adicionais das cláusulas 10 e 38-d. **0 incorporados e 0 rodados na C3**. Veredito nesse recorte para CCT-01–12: **não rodado**. Quantos viraram teste ou rodaram em outra rodada do Inventário **[nao verificado]**. A L5 inteira soma **17 escritos**, com os cinco INT. `L5/r.md:3,15–26,34–38` · `app/docs/PROMPTS.md:3156` · `app/docs/RELATO.md:15073–15074,15082`

| ID | Parâmetro ou cláusula escrita |
|---|---|
| CCT-01, CCT-02, CCT-03, CCT-04 | `regua_excedente`, `prorrogacao_noturna_pos5h`, `hora_reduzida_afastada_12x36`, `adicional_noturno_pct`, respectivamente. `L5/r.md:15–18` |
| CCT-05, CCT-06, CCT-07 | `tolerancia_marcacao_min`, `tolerancia_dia_min`, `intrajornada_minima_min`, respectivamente. `L5/r.md:19–21` |
| CCT-08, CCT-09, CCT-10 | `compensacao_autorizada`, `compensacao_janela`, `teto_prorrogacao_dia_min`, respectivamente. `L5/r.md:22–24` |
| CCT-11, CCT-12 | Cl. 10 com janela 22h–05h fixada no caso e cl. 38-d com hora de 60 min, respectivamente. `L5/r.md:25–26` |
| `feriado_12x36_em_dobra` | Campo adicional da cópia. **Skip LEI C3** para CMP-06, CMP-07 e CMP-08. **Não rodado na C3** para ESC-14. Os quatro estão registrados como suspensos pela cláusula de feriado. `L5/r.md:15–26` · `app/core/regua_cct.py:473–478` · `parcial_interrompida.diff:74,89,103,421–444` · `app/docs/RELATO.md:149,15187` |

### C4 — conteúdo do parcial

O parcial contém **12 IDs com asserção nova ou substituída**, um caminho `SEM-CAMPO` e um skip externo declarado. **Execução das alterações [nao verificado] para todos os IDs.** O `rc 143` registra a interrupção e não traz veredito de suíte. `parcial_interrompida.diff:38–66,74–225,242–246,271–286,296–337,371–444` · `app/docs/RELATO.md:15174–15175`

| ID | Asserção nova no parcial |
|---|---|
| CMP-06 | **Sim.** Remove `skip LEI`. Confere 12×36 sem dobra e acrescenta controle 6×1 com 240 min de dobra quando o turno começa no feriado. `parcial_interrompida.diff:38–66,74–87` |
| CMP-07 | **Sim.** Remove `skip LEI`. Confere 12×36 sem dobra e controle 6×1 com zero de dobra na madrugada de Natal atribuída a 24/12. `parcial_interrompida.diff:38–66,89–101` |
| CMP-08 | **Sim.** Remove `skip LEI`. Confere 12×36 sem dobra e controle 6×1 com zero de dobra na madrugada de Ano-Novo atribuída a 31/12. `parcial_interrompida.diff:38–66,103–115` |
| CMP-09 | **Sim.** Troca as checagens de janela e vínculo por ausência de falta, desconto e cobrança no DSR de 06/12. `parcial_interrompida.diff:117–136,271–286` |
| CMP-10 | **Sim.** Aplica a mesma checagem ao DSR após admissão no dia 21. `parcial_interrompida.diff:138–157,271–286` |
| CMP-11 | **Sim.** Aplica a checagem aos dois repousos após admissão no dia 20. `parcial_interrompida.diff:159–183,271–286` |
| CMP-15 | **Sim.** Aplica a checagem aos dias de férias em cada lado do corte. `parcial_interrompida.diff:191–225,271–286` |
| ESC-08 | **Sim.** Cobra 240 min na parcela exclusiva de folga trabalhada, com zero de normais, HE50 e HE100. `parcial_interrompida.diff:371–391` |
| ESC-09 | **Sim.** Confere 600 min entre jornadas e 60 min de HE50 no dia seguinte e no fechamento. `parcial_interrompida.diff:393–412` |
| ESC-14 | **Sim.** Registra TXT histórico e confere 660 min previstos e trabalhados, com zero de extras e folga trabalhada. `parcial_interrompida.diff:421–444` |
| AUS-09 | **Sim.** Checa ausência de falta, desconto e cobrança nos cinco dias de afastamento INSS. `parcial_interrompida.diff:271–286,296–306` |
| AUS-11 | **Não.** O corpo chama `sem_campo('remunerada', ...)`. O modelo da cópia declara `efeito` com `abona`, `desconta` ou `suprime`. `parcial_interrompida.diff:316–320` · `app/ponto/models.py:574–585` |
| AUS-12 | **Sim.** Checa ausência de falta, desconto e cobrança nos recortes de 12 e 18 dias de férias. `parcial_interrompida.diff:271–286,322–337` |
| FOL-15 | **Não.** Método com docstring e skip `externo`, à espera dos códigos, unidades, arredondamento, sinal e zeros do leiaute Domínio. `parcial_interrompida.diff:242–246` |

### FALTA PARA FECHAR O ITEM 1

- **Censo · sem dependência de lei** — Recuperar a lista de skips por ID e sítio de `39cac5b51`, a entrega L2/L4 e a saída nominal da C3 para fechar os verdes e `SEM-CAMPO` ainda sem identificação. `app/docs/RELATO.md:15042,15060,15082,15167` · `s.log:9–16`
- **Sonda · sem dependência de lei** — Colher a linha raspada de `Feriado` da A1, com nome, data, abrangência, UF, município e fonte, para fechar a data municipal da comp. 12. `app/docs/RELATO.md:15054` · `app/core/models.py:5–22`
- **Leitura · depende de lei** — Obter a cláusula aplicável de feriado no 12×36 e a decisão sobre dobra e base de apuração para CMP-06/07/08 e ESC-14. Recuperar o texto e a decisão de **Q1–Q7 da L2**, registrados como perguntas sem caso. Texto e resolução individual de Q1–Q7 **[nao verificado]**. `app/docs/RELATO.md:149,15042,15167,15187`
- **Leitura · depende de lei nos IDs com pergunta aberta** — Fechar as quatro perguntas de BAT-02/03/04/05/12 e as sete perguntas de regra da L5. Vincular INT-01–05 ao corte de 17/11 e reconciliar o gabarito de INT-03 com o S6. `L3/r.md:34–37` · `L5/r.md:42–49` · `app/docs/PROMPTS.md:2535–2536` · `app/docs/RELATO.md:3110`
- **Censo · sem dependência de lei** — Registrar a conferência do catálogo para CMP-09/10/11/15 e AUS-09/12 e obter a especificação externa do Domínio para FOL-15. `app/docs/RELATO.md:15169–15170` · `app/folha/catalogo_rubricas.py:1–5` · `parcial_interrompida.diff:242–246`
- **Construtor · depende de lei nos quatro suspensos da C4 e nos gabaritos abertos de L3/L5** — Confirmar a correspondência `ID → teste` de BAT, CCT e INT, implementar os casos faltantes com gabarito decidido e colher saída nominal com hash. Para a C4, colher a mesma evidência sobre o parcial retomado, após a conferência do catálogo nos seis casos fora do TXT. `L3/r.md:3,9–23` · `L5/r.md:3,15–38` · `app/docs/RELATO.md:15169–15175,15187`
- **Construtor · sem nova dependência de lei na C5** — Colher resultado nominal de CMP-02/03/04 e AUS-05 com o instrumento corrigido e de CMP-12/13 com H12. Registrar o veredito posterior de CMP-14 para a asserção de DSR após desligamento. `app/docs/RELATO.md:15171,15176` · `app/folha/export.py:54–60` · `app/docs/BACKLOG.md:2264`

## 02/12 19:08 · sessao 65251c400603 · E4C-F5-82-FALTA · verificador · origem=Code

BLOQUEIA 3

1. **Disputa aberta.** Cabeçalho e corpo compartilham a eleição por `-aberta_em, -pk`. A guarda usa o mesmo seletor em consulta própria. O selo exige duas eleições, uma no cartão e outra na guarda. A API v2 também consulta o seletor por conta própria, com recorte por colaborador. `app/chamados/services/fio.py:136`, `app/chamados/services/fio.py:252`, `app/chamados/services/fio.py:333`, `app/chamados/services/fio.py:360`, `app/chamados/juizes.py:2591`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:350`, `app/api/views.py:1017`.

2. **RED anterior.** A citação de `red9_recibo.txt` no corpo do commit e o `FAIL` pré-cura pela asserção esperada seguem [nao verificado]. A cópia não tem metadados Git e o anexo não traz o recibo. [nao verificado] [nao verificado]

3. **Lote.** Para a mesma fila, tela e chat entregam a mesma lista ordenada ao executor. `fila_validar_classificada` escreve `refs_lote` com seu `TETO_LOTE = 200`, pela ordem `respondida_em, pk`. A tela lê as refs no JSON e no formulário oculto. O chat guarda essas refs na sessão antes do `sim`, que lê e aplica a lista guardada. Ainda há uma seleção paralela: a mensageria fatia os itens de exibição com outro `TETO_LOTE = 200` e envia `refs` como sugestão. O core compara os conjuntos e troca a resposta quando divergem. O selo de 201 itens simula a sugestão e compara o chat por conjunto, deixando a ordem do chat sem asserção. `app/chamados/juizes.py:1876`, `app/chamados/services/validacao.py:1357`, `app/chamados/services/validacao.py:1380`, `app/chamados/views_cobrar.py:307`, `app/chamados/views_cobrar.py:385`, `app/templates/chamados/partials/_lote_preview.html:22`, `app/core/views_ia.py:135`, `app/core/views_ia.py:148`, `app/core/views_ia.py:153`, `app/core/views_ia.py:184`, `app/core/views_ia.py:887`, `app/api/views_mensageria.py:545`, `mensageria/nucleo/ferramentas.py:53`, `mensageria/nucleo/ferramentas.py:194`, `mensageria/nucleo/ferramentas.py:218`, `app/chamados/tests/test_fila_validar_lote.py:218`, `app/chamados/tests/test_fila_validar_lote.py:232`.

**FILA**

- **Relógio.** O chat lê `timezone.now()` na borda e passa `agora`. Proposta, contador e prévia da tela ainda acionam a leitura interna preexistente. O delta não acrescenta `except`. `app/core/views_ia.py:142`, `app/core/views_ia.py:923`, `app/chamados/services/validacao.py:1367`, `app/chamados/views_cobrar.py:306`, `app/chamados/views_cobrar.py:369`, `app/chamados/views_cobrar.py:382`.
- **Campo com dois significados.** `data_evento` continua sendo dia do turno ou dia civil da conversa. Canal e dia do colaborador leem a data bruta. Efeito em produção [nao verificado]. `app/chamados/models.py:3094`, `app/chamados/models.py:3112`, `app/chamados/canal.py:74`, `app/ponto/services/dia_do_colab.py:65`.

## 02/12 19:08 · sessao fdf0c83ae398 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA 2**

1. **Sim. E2 e segunda tentativa.** No outbox, `estrito=True` propaga as exceções de C6/C20 que chegam ao iterador e as falhas de carimbo e C7. O rollback desfaz o carimbo, e a tentativa grava `tentativas` e `erro` sem dar baixa. O RED confirma que a segunda passada fecha a disputa. `app/chamados/reconciliador.py:675–736,791–811,1523–1547,1566–1567`, `app/ponto/tests/test_os6_turno_aberto_saida.py:531–553`
2. **Não. O corte ainda diverge no fecho síncrono.** O delta corrige o texto histórico do S143, o slot anterior do S2 e a passagem do corte por O168/C7. No S144, reproduzi em memória uma saída às 01:01 autorizando carimbo às 01:00. O juiz recebe `agora`, mas a consulta do turno usa limites por dia e entrega a saída posterior. O RED do S144 simula o juiz e só confere os argumentos. O S143 ainda consulta `validada_em` corrente para decidir a validação histórica e chama o juiz das irmãs sem corte na reabertura do pai. `app/chamados/models.py:713–746,2041–2056,3504–3523`, `app/chamados/juizes.py:368–385,438–452,870–872`, `app/ponto/turnos.py:1867–1871`, `app/chamados/services/materializacao.py:2360–2378`, `app/chamados/services/disputa_emissao.py:2140–2151`, `app/chamados/tests/test_os6_relogio_memoria.py:263–283`
3. **Sim. O RED de 42148 morde.** Dos 22 testes focados em memória, todos passaram. Retirar isoladamente a religação, o E2, a retratação por premissa, a fábrica ou o corte na leitura e na lavra da religação fez o RED falhar. `app/ponto/tests/test_os6_turno_aberto_saida.py:90–107,380–394,482–495,544–583`, `app/chamados/rejuncao.py:148–152`, `app/chamados/reconciliador.py:1565–1589`, `app/chamados/tests/test_os6_relogio_memoria.py:113–283`, `app/chamados/tests/test_sentinela_volta5_sem_banco.py:42–46`
4. **Sim no consumidor.** O coletor ativa K6 na porta existente. A pergunta de setembro com C20 liberado chega à porta, é retida antes da escrita e novembro segue. O RED falha ao desligar o coletor ou o veto na porta. `app/chamados/reconciliador.py:1566–1569`, `app/chamados/models.py:3541–3553`, `app/chamados/services/fio.py:1697–1712`, `app/ponto/tests/test_os6_turno_aberto_saida.py:496–512,554–562`

**Novo bloqueio — exceção engolida na trilha de K6.** Confirmei em memória que a falha do `INSERT` da retenção vira `False` e o grupo segue sem falha nem adiamento, permitindo a baixa. O RED de setembro confere a chamada de um mock. O selo F0 injeta falha apenas na leitura. `app/core/observ.py:85–91,108–110,138–154`, `app/chamados/reconciliador.py:518–528,1535–1547,1568–1569`, `app/ponto/tests/test_os6_turno_aberto_saida.py:396–398,554–562`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:493–501`

**Demais classes.** O S144 deriva `hoje` em linha, em paralelo a `_hoje`, já usado por C6 e S2. É parte do bloqueio 2. Por inspeção do delta, C6/C7 e K6 seguem como autoridades, `carimbar` e `evento` seguem como portas de escrita, e a ordem continua `Colaborador → Disputa → Chamado → Pergunta`. `app/chamados/services/materializacao.py:2361–2378`, `app/chamados/juizes.py:940–942`, `app/chamados/veredito_lavrado.py:95–104,260–265`, `app/chamados/models.py:2043–2056,2949–2969,3541–3553`, `app/chamados/reconciliador.py:688–702,1525–1529`, `app/core/observ.py:138–154`

### Quem escreve e quem lê

| Campos | Escrita e leitura |
|---|---|
| `agora`, `corte`, `_agora_do_fecho`, `quando`, `hoje` | O consumidor captura `agora` na entrada. Chamado e Disputa expõem `_agora_do_fecho` durante o `save`. Os receivers do pai, S143 e S144 leem o atributo. `agora` limita a leitura dos atos. `quando` data o carimbo e seus atos. S144 deriva `hoje` para o lastro, e a consulta do turno segue pelo dia. `app/chamados/reconciliador.py:1504–1508`, `app/chamados/models.py:309–314,2204–2213,3444–3448,3485–3489,3511–3523,4640–4643`, `app/chamados/signals.py:42–48,119–121,159–173`, `app/chamados/services/materializacao.py:2361–2378`, `app/chamados/juizes.py:438–452` |
| `respondida_em`, `resposta_colab`, `validada_em`, `validada_por` e `DecisaoPergunta.{pergunta_id,ato,ato_em,ato_por,ato_texto,ato_motivo,resposta_mantem_validacao}` | Respostas humana/automática, validação/devolução e `carimbar` montam projeção e atos. `registrar` persiste. `leitura`/`composta` alimentam C6, C7, S2 e o carimbo. `_slot_esperado` também consulta o `respondida_em` corrente quando falta resposta no corte, para o `VETO_TEMPORAL`. `app/chamados/services/disputa_emissao.py:1531–1546,1761–1768`, `app/chamados/services/validacao.py:164–179,307–319`, `app/chamados/models.py:3504–3526,4629–4665,4730–4739,4891–4898`, `app/chamados/juizes.py:368–385,1505–1509` |
| `materializada_em`, `materializada_por`, `via_resolucao`, `fechada_em`, `fechada_por` | As portas de carimbo gravam os três primeiros. A composta, C6/C7 e os seletores do E2/S144 leem carimbo e via. `Disputa.fechar` grava instante e autor do fecho, lidos pelo E2 e pelos receivers. `app/chamados/models.py:2043–2056,2204–2213,3444–3448,3552–3554,3589–3605,4736–4739`, `app/chamados/reconciliador.py:711–726,754–774`, `app/chamados/services/materializacao.py:2364–2378`, `app/chamados/signals.py:159–171` |
| Vínculos e insumos de K6 | Emissão, nascimento e costura gravam os vínculos e os campos `conversa`, `data_evento` e `celula_id`. O168 lê origem e destino, e a retenção das irmãs lê também `status_local`, gravado por `_gravar_estado`. K6 lê dia, conversa e empresa do dono. A janela lê `Empresa.dia_inicio_competencia`, gravado no cadastro. `ExportacaoDominio.registrar` e `invalidar` gravam os dados de entrega que K6 consulta. `app/chamados/services/disputa_emissao.py:601,3347`, `app/chamados/models.py:287–314,3347`, `app/chamados/services/fio.py:962–995,1573–1595`, `app/chamados/juizes.py:2228–2232`, `app/ponto/supra_juiz.py:558–575`, `app/colaboradores/views.py:524–563`, `app/ponto/janelas.py:36–63`, `app/folha/models.py:143–188`, `app/folha/export.py:685–699` |
| Coleta e auditoria da retenção | `coletor_de_retidas` abre `retidas`, `memo` e `empresa`. `reter_se_vetada` alimenta o conjunto e o consumidor o drena. `evento` grava `LogAuditoria.{acao,modelo,objeto_id,descricao,valor_depois}`. O dedup lê a chave e o JSON `perguntas_retidas`/`motivo`. Outros leitores específicos da ação [nao verificado]. `app/chamados/services/fio.py:1667–1679,1697–1712`, `app/chamados/reconciliador.py:518–528,1566–1569`, `app/core/observ.py:138–154` |

### FILA

- **E4C-F1-B2b.** Cartório ordinário e batida ainda chamam o E2 por colaborador inteiro com o coletor desligado. `app/ponto/services/cartorio.py:1019–1027`, `app/chamados/reconciliador.py:1614–1619`, `app/chamados/services/fio.py:1702–1704`
- Execução com ORM/PostgreSQL, estado de 42148 e 36403 e efeito nos seis casos de produção [nao verificado].

## 02/12 19:07 · sessao 943d97cd8e5b · - · - · origem=Ronald (tmux)

**3. Sim.** Os 12 testes em memória passaram. O RED 42148 falhou ao retirar, um por vez, religação, E2, retratação por premissa, corte do C6, corte da costura e fábrica. O RED de setembro falhou sem o coletor ou sem a chamada de retenção. Os dois métodos do selo AST passaram. `app/ponto/tests/test_os6_turno_aberto_saida.py:90–107,380–394,482–495,544–583`, `app/chamados/reconciliador.py:1564–1589`, `app/chamados/rejuncao.py:148–152`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:600–655`.

**S144 ainda mistura instantes.** Reproduzi em memória o carimbo às 01h00 com saída às 01h01. O receiver herda o corte e grava nesse instante, enquanto o juiz de pergunta texto usa o turno corrente como lastro. O RED verifica os argumentos com um `Mock`. `app/chamados/signals.py:168–173`, `app/chamados/services/materializacao.py:2361–2378`, `app/chamados/juizes.py:429–452,870–872,1557–1573`, `app/chamados/tests/test_os6_relogio_memoria.py:263–283`.

**A auditoria de retenção passou a poder falhar antes da baixa.** Reproduzi em memória o erro de `LogAuditoria.objects.create` absorvido no savepoint, seguido de fábrica executada, `adiar=False` e `falhas=[]`. O teste de setembro inspeciona a chamada por `Mock`. `app/core/observ.py:85–110,138–154`, `app/chamados/reconciliador.py:511–528,1535–1547,1566–1569`, `app/ponto/tests/test_os6_turno_aberto_saida.py:397–398,561–562`.

Banco e produção [nao verificado].

## 02/12 19:07 · sessao 0ff544e2efc5 · - · - · origem=Ronald (tmux)

**2. Não.** O delta acerta o texto histórico do S143, o slot da resposta anterior no S2 e a propagação do corte no O168 e no C7. No S144, reproduzi em memória uma saída às 01:01 que autoriza carimbo às 01:00. O corte chega ao juiz, mas a testemunha de turno vem da consulta corrente. O RED substitui esse juiz por um `Mock`. `app/chamados/models.py:713–746,2041–2056,3504–3523`, `app/chamados/juizes.py:368–385,438–452,870–872`, `app/chamados/services/materializacao.py:2360–2378`, `app/ponto/turnos.py:1867–1871`, `app/chamados/tests/test_os6_relogio_memoria.py:263–283`

- O S143 ainda cruza a validação histórica com `self.validada_em` corrente e usa a mesma lista de irmãs sem corte para decidir se reabre o pai. O S144 repete `localdate(agora)` onde C6 e S2 usam `_hoje(agora)`. `app/chamados/models.py:3504–3523,1513–1516`, `app/chamados/services/disputa_emissao.py:2140–2151`, `app/chamados/juizes.py:940–942,2229–2232`, `app/chamados/services/materializacao.py:2361–2363`, `app/chamados/veredito_lavrado.py:95–104,260–265`
- A nova trilha por item pode falhar na inserção e ainda permitir baixa do evento. O escritor de auditoria engole a falha em savepoint próprio, e o consumidor ignora o retorno. `app/chamados/reconciliador.py:518–528,1535–1545,1566–1570`, `app/core/observ.py:84–91,108–110,129–154`
- As três suítes em memória somaram 22 casos verdes. ORM e produção [não verificado]. `app/chamados/tests/test_os6_relogio_memoria.py:1–284`, `app/chamados/tests/test_sentinela_volta5_sem_banco.py:1`, `app/ponto/tests/test_os6_turno_aberto_saida.py:1`

## 02/12 19:07 · sessao 8f8628bef125 · - · - · origem=Ronald (tmux)

- **1. Sim para as falhas descritas no laudo.** O modo estrito repropaga as falhas externas do C6/C20, do carimbo e do C7. O grupo sofre rollback e o consumidor registra tentativa e erro sem baixar o evento. Os seis testes de memória passaram. `app/chamados/reconciliador.py:675–730,791–811,1523–1547,1566–1567`, `app/ponto/tests/test_os6_turno_aberto_saida.py:90–107,531–553`
- **3. Sim.** Mutações em memória fizeram o RED de 42148 falhar ao retirar isoladamente religação, corte do C6 na religação, corte da lavra, E2, premissa e fábrica. O RED de setembro falhou isoladamente sem coletor e sem K6 na porta. `app/ponto/tests/test_os6_turno_aberto_saida.py:378–388,491–512,544–582`, `app/chamados/rejuncao.py:148–152`, `app/chamados/reconciliador.py:1565–1589`, `app/chamados/models.py:3541`
- **4. Sim no consumidor.** O coletor ativa K6 antes da escrita e a porta restaura os campos em memória ao reter a pergunta. Na chamada ordinária do cartório e na batida, o E2 continua alcançando o colaborador inteiro sem o coletor. `app/chamados/reconciliador.py:1566–1569,1614–1619`, `app/chamados/models.py:3538–3553`, `app/chamados/services/fio.py:1697–1712`, `app/ponto/services/cartorio.py:1019–1027`
- **Nova classe bloqueante.** O novo chamador da trilha K6 pode baixar o evento após falha do `INSERT` da retenção. Confirmei em memória que o escritor devolve `False` e conta a exceção como engolida. O consumidor ignora o retorno. O RED de setembro só confere a chamada de um mock e o selo F0 só injeta falha na leitura. `app/chamados/reconciliador.py:518–528,1535–1547,1568–1569`, `app/core/observ.py:85–91,110,138–154`, `app/ponto/tests/test_os6_turno_aberto_saida.py:396–400,554–562`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:493–501`

## 02/12 19:05 · sessao 5aa634ad8dd1 · E4C-F5-82-FALTA · construtor · origem=Code

A cura ficou na wt sobre `9006cd8ca`. A vedação a `git commit` do brief foi respeitada. O recorte do `manage.py test` retornou `rc 1` ao importar `django.core`, antes de executar os testes. [app/manage.py:11](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/manage.py:11)

| Item | Sítio | RED | Mutante | rc do recorte |
|---|---|---|---|---|
| 1. Empate da disputa própria | Cabeçalho e corpo compartilham a eleição, e a guarda usa o mesmo seletor. [fio.py:136](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/fio.py:136), [fio.py:360](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/fio.py:360), [juizes.py:2589](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/juizes.py:2589) | Em memória, a base divergiu entre cabeçalho, corpo e guarda. A cura fez os três apontarem para o maior PK. [Selo:331](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:331) | Remover `-pk` da eleição única fez a asserção do maior PK falhar em memória. | `1`, importação |
| 2. Recibo c9 | `red9_recibo.txt:2`, `red9_recibo.txt:15` | Os nove métodos RED da c9 aparecem nas dez falhas do recibo. O modal aparece em GET e POST. Nenhum falta. | — | `1` histórico |
| 3. Lote da tela e do chat | A fila corta 200 por `respondida_em`, com PK no empate. O chat guarda o lote antes do “sim”. [juizes.py:1872](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/juizes.py:1872), [validacao.py:1380](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/validacao.py:1380), [views_ia.py:142](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/views_ia.py:142) | Com 201 elegíveis e ordens invertidas, a base enviou a ref 201 só pelo chat e a ref 1 só pela tela. A cura enviou as mesmas 200 ao executor em memória. [Selo:196](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_fila_validar_lote.py:196) | Voltar a guardar as refs sugeridas a partir da ordem de exibição reproduziu a diferença na igualdade dos conjuntos. | `1`, importação |

**Nomes conferidos no recibo**

- `test_RED_A8_corpo_do_modal_segue_a_gaveta` (GET e POST), `test_RED_A8_cartao_web_segue_a_ordem_da_gaveta`, `test_RED_A8_api_v2_ordena_juntas_pendentes_e_historico`, `test_RED_A8_detalhe_avulso_segue_a_ordem_da_gaveta`, `test_RED_A8_api_disputa_ordena_pendentes_historico_e_respondidas`, `test_RED_A8_aba_mensagens_segue_a_ordem_da_gaveta`, `test_RED_A8_mensageria_valida_lista_por_data_do_evento`. [CartaoMistoTest:461](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:461)
- `test_RED_A8_amostra_ordena_perguntas_e_preserva_refs_do_lote`, `test_RED_A8_previa_ordena_perguntas_e_preserva_refs_do_lote`. [FilaValidarLoteTest:180](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_fila_validar_lote.py:180)

**FILA**

- Relógios preexistentes no cálculo de idade da fila e na borda da mensageria. [validacao.py:1368](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/validacao.py:1368), [views_mensageria.py:544](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/api/views_mensageria.py:544)
- Canal e dia do colaborador usam `data_evento` bruto no recorte. Efeito em produção [nao verificado]. [canal.py:74](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/canal.py:74), [dia_do_colab.py:65](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/ponto/services/dia_do_colab.py:65)

## 02/12 19:03 · sessao 93c90e48fffa · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Apliquei as curas dos bloqueios 1, 2 e 4 na cópia. No bloqueio 3, refiz a prova de 42148 para exigir a execução do consumidor. A rodada local passou em 74 testes, mais 10 da sentinela do slot e 3 selos de fonte. Os 23 mutantes falharam nas asserções previstas. A certificação do Code e do opus segue [nao verificado]. [test_os6_turno_aberto_saida.py:91](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:91), [test_os6_relogio_memoria.py:116](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:116) [nao verificado]

### Curas e arquivos

| Bloqueio | Cura e localização |
|---|---|
| **1 · Repetição do E2** | Erro no juiz, no carimbo ou no C7 desfaz a tentativa do colaborador. O tratamento existente incrementa `tentativas`, grava `erro` e mantém o evento pendente. Na segunda passada, a pergunta volta ao seletor e o C7 pode fechar a disputa. [chamados/reconciliador.py:699](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:699), [chamados/reconciliador.py:807](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:807), [chamados/reconciliador.py:1525](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:1525) |
| **2 · Resposta no corte** | O carimbo acionado por S143 usa o texto da resposta vigente no corte. O S2 deriva o slot desse mesmo par histórico. A retenção da retratação, o gate O168 e o S144 recebem o corte do fecho. O C7 reutiliza a projeção temporal do C6. [chamados/models.py:3503](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:3503), [chamados/juizes.py:360](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/juizes.py:360), [chamados/reconciliador.py:587](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:587), [chamados/models.py:713](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:713), [ponto/supra_juiz.py:561](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/supra_juiz.py:561), [chamados/models.py:2019](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:2019), [chamados/signals.py:168](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/signals.py:168), [chamados/services/materializacao.py:2361](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/services/materializacao.py:2361) |
| **3 · Prova de 42148** | A fixture parte de pergunta sem FK, com marco nomeado e outra entrada ainda aberta. A recomposição emite o evento. O relógio avança durante o consumo e uma validação posterior distingue a leitura corrente da leitura no corte. A prova exige religação, carimbo, fecho, fábrica antes da baixa e segunda passada vazia. [ponto/tests/test_os6_turno_aberto_saida.py:91](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:91), [ponto/tests/test_os6_turno_aberto_saida.py:480](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:480), [chamados/rejuncao.py:148](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/rejuncao.py:148) |
| **4 · MÃO ÚNICA** | O E2 do outbox ativa o coletor existente. A porta retém a pergunta de setembro entregue mesmo quando o toque administrativo libera C20. Novembro segue e a retenção ganha trilha por item. [chamados/reconciliador.py:1566](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:1566), [chamados/models.py:3534](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:3534), [ponto/tests/test_os6_turno_aberto_saida.py:494](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:494) |

Além dos arquivos alterados acima, atualizei os REDs de relógio, os dois selos de fonte e o dublê da sentinela para repassar `agora`. [test_os6_relogio_memoria.py:116](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:116), [test_contract_dedup_status.py:160](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_contract_dedup_status.py:160), [test_e4c_b2b_f0_espinha.py:617](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_b2b_f0_espinha.py:617), [test_sentinela_volta5_sem_banco.py:45](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_sentinela_volta5_sem_banco.py:45)

### RED × mutante

| RED | Regra apagada e motivo da falha |
|---|---|
| **1 · Falha transitória do E2** | Restaurar a continuação após falha de C7 deixa o carimbo persistido. Restaurar a continuação após falha de carimbo deixa a fábrica rodar. Engolir a exceção Python do C6 permite a baixa. [test_os6_turno_aberto_saida.py:97](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:97) |
| **2 · S2 e S143** | Ler a composta corrente no slot troca a lavra de `sim` para `nao`. Usar o texto corrente no carimbo cria validação retroativa com o texto da resposta automática posterior. [test_os6_relogio_memoria.py:116](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:116), [test_os6_relogio_memoria.py:156](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:156) |
| **2 · O168, C7 e S144** | Remover o corte no gate, na origem, no destino ou na retenção muda a decisão do fecho. Ler o carimbo corrente no C7 libera uma resposta que ainda segurava o fecho no corte. Retirar o repasse no receiver, no juiz ou na porta do S144 perde a materialização esperada ou seu corte. [test_os6_relogio_memoria.py:219](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:219), [test_os6_relogio_memoria.py:263](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:263) |
| **3 · Consumidor de 42148** | Suprimir emissão, religação, E2 ou premissa elimina o efeito correspondente. Tirar `agora` do C6 impede a religação. Tirar `agora` da costura desloca a lavra. Pôr a fábrica sob `if False` elimina seu efeito. Remover o limite de criação consome o evento posterior. [test_os6_turno_aberto_saida.py:91](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:91) |
| **4 · Setembro entregue** | Desligar o coletor deixa o E2 carimbar setembro. Suprimir o registro da retenção preserva a pergunta, mas perde a trilha exigida. [test_os6_turno_aberto_saida.py:106](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:106), [test_os6_turno_aberto_saida.py:551](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:551) |

### Comandos e rc

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_os6_turno_aberto_saida chamados.tests.test_os6_relogio_memoria \
  chamados.tests.test_e4c_f5_selo_chamada ponto.tests.test_os6_ordem_trava_he_memoria \
  chamados.tests.test_e4b_classe_e_memoria
# rc 0 · 74 testes [nao verificado]

PYTHONDONTWRITEBYTECODE=1 python3 -m unittest chamados.tests.test_sentinela_volta5_sem_banco
# rc 0 · 10 testes [nao verificado]
```

`PYTHONDONTWRITEBYTECODE=1 python3 -` executou os selos por extração de fonte, com **rc 0**, e a bateria por `FONTES_MUTADAS`, com **rc 0** no verificador local e **rc 1** em cada um dos 23 testes mutados. [test_e4c_b2b_f0_espinha.py:617](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_b2b_f0_espinha.py:617), [e4_catracas.py:8](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/e4_catracas.py:8) [nao verificado]

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  chamados.tests.test_e4_c20 chamados.tests.test_c20_juiz3_outbox \
  chamados.tests.test_e4c_b2b_f0_espinha chamados.tests.test_e4c_f2_leitura_do_ato \
  chamados.tests.test_o168_pai_com_conversa_no_gate ponto.tests.test_atomicidade_porta_he
# rc 1 · 6 erros por dependências de importação
```

A rodada ampliada de regressões via `python3 -` terminou com **rc 1**, 126 testes, 30 erros de importação de Django e zero falhas de asserção. A paridade SQL em PostgreSQL, a concorrência HE, o controle ORM do furo retido, o estado de 42148 e 36403 e o efeito nos seis casos de produção ficam **[nao verificado]**. [requirements.txt:13](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/requirements.txt:13), [test_c20_juiz3_outbox.py:270](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_c20_juiz3_outbox.py:270) [nao verificado]

### Perguntas de desenho

- **E4C-F1-B2b.** Para 1 colaborador e 2 células, com a candidata de novembro e a pergunta elegível de setembro entregue, qual proteção deve valer no E2 do cartório ordinário em lote e no avulso? A composição do CSF fica na B2b. [ponto/services/cartorio.py:1019](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/services/cartorio.py:1019)
- **Passivo anterior à cura.** Se houver 1 evento pendente com 1 pergunta já carimbada e 1 disputa ainda aberta por uma tentativa anterior, deve haver saneamento desse estado? A cura atômica vale para novas tentativas e o seletor continua excluindo perguntas já materializadas. Existência desse passivo em produção **[nao verificado]**. [chamados/reconciliador.py:728](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:728), [chamados/reconciliador.py:754](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:754)

## 02/12 19:02 · sessao 060c7a8c5ec8 · INVENTARIO-PELA-REGRA · leitura · origem=Code

## Item 1 do aval INVENTARIO-PELA-REGRA-FINAL-2711-1520

**A C3 comprova uma rodada de escala, ausência/férias, folha/export e dos casos CMP da L4.** O quarto módulo era o de competência, com CMP-01 a CMP-15. Na VM, a árvore `39cac5b51` registrou `Ran 50`, `rc 1`, 17 falhas em 10 casos e 46 skips. A publicação detalha os skips em 7 `LEI` e 39 `SEM-CAMPO`. Entrega da L3 e da L5 e inclusão de seus casos nessa rodada **[nao verificado]**. `app/docs/PROMPTS.md:3156–3157`, `app/docs/RELATO.md:15053–15055`, `app/docs/RELATO.md:15073–15074`, `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15167`

**Da C4 há registro de um diff parcial de 448 linhas em quatro arquivos de teste.** O despacho previa 7 casos que virariam asserção, 6 casos fora do TXT sujeitos à conferência do catálogo e FOL-15 externo. A C4 foi interrompida com `rc 143`. Quais alterações ficaram no parcial, retomada e rodada por caso **[nao verificado]**. Os artefatos são `logs/INVENTARIO/C4/parcial_interrompida.diff` e a saída nominal de uma suíte da C4 vinculada ao hash testado. CMP-06/07/08 e ESC-14 aparecem depois como suspensos pela dúvida sobre a cláusula de feriado no 12×36. `app/docs/PROMPTS.md:3170`, `app/docs/RELATO.md:15169–15175`, `app/docs/RELATO.md:15187`

| Requisito | Caso escrito pela regra | Evidência da rodada | Lacuna e artefato |
|---|---|---|---|
| **Escala** | L2 registrou 15 ESC. ESC-12 espera 240 min de DSR trabalhado no domingo. `app/docs/RELATO.md:15042`, `app/docs/RELATO.md:15056` | C2 registrou ESC-11 verde. C3 registrou ESC-12 vermelho, com 0 de 240 min na triagem. `app/docs/RELATO.md:15063`, `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15056` | **[nao verificado]** veredito dos demais ESC por ID. Usar a entrega da L2, `logs/INVENTARIO/lista.md` §5 e a saída nominal da suíte C3 que gerou `logs/INVENTARIO/C3/suite/s.rc`. `app/docs/RELATO.md:15074`, `app/docs/RELATO.md:15167` |
| **Ausência/férias** | L2 registrou 12 AUS. AUS-03 espera preservar a folga com atestado. `app/docs/RELATO.md:15042`, `app/docs/RELATO.md:15056` | C3 registrou AUS-03 e AUS-05 vermelhos. AUS-05 chegou ao julgamento após a correção do stub, e a T2 classificou a asserção de parcela como problema de instrumento. `app/docs/RELATO.md:15074`, `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15171` | **[nao verificado]** veredito dos demais AUS por ID. Usar a entrega da L2, `logs/INVENTARIO/lista.md` §5 e a saída nominal da C3. `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15167` |
| **Folha/export** | L2 registrou 15 FOL. FOL-13 exige dois downloads iguais. FOL-14 cobre reemissão ao zerar a única linha e aviso ao DP. `app/docs/RELATO.md:15042`, `app/docs/RELATO.md:15056`, `app/docs/RELATO.md:15062` | C2 registrou FOL-03 e FOL-13 verdes. C3 registrou FOL-14 vermelho. FOL-15 ficou externo, dependente do leiaute Domínio. `app/docs/RELATO.md:15063`, `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15169` | **[nao verificado]** veredito dos demais FOL por ID e resposta de FOL-15. Usar a saída nominal da C3 e a especificação do registro correspondente no leiaute Domínio. `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15169` |
| **Batida/espúria** | O despacho identifica a L3. Na cópia, há casos de cartão que exigem manter a espúria visível e marcada, preservar a marcação das batidas do turno e contar zero turnos abertos por causa da espúria. `app/docs/RELATO.md:15053`, `app/relatorios/tests/test_cartao_marca_espuria.py:55–76` | Há rodada histórica desse módulo em outra obra, com duas falhas registradas. Rodada da família no Inventário **[nao verificado]**. `app/docs/RELATO.md:2483`, `app/docs/RELATO.md:15074`, `app/docs/RELATO.md:15082` | **[nao verificado]** entrega da L3 e correspondência com a bateria. Usar o relatório de casos e o `r.rc` de `logs/INVENTARIO/L3/`, mais a saída nominal da suíte com os IDs da L3. `app/docs/RELATO.md:15053` |
| **Intermitente, corte de 17/11** | O S6 das 23:15 tem caso pela regra. Em feriado, o par 07h–19h vale 720 min trabalhados, zero HE100 e zero HE100-feriado, com o dia fora da pendência L-097. O motor injeta o conjunto vazio, que responde sem fallback. `app/docs/PROMPTS.md:2536`, `app/ponto/tests/test_s6_intermitente_feriado.py:115–152`, `app/ponto/motor_calculo_v2.py:1050–1061`, `app/ponto/motor_calculo_v2.py:3772–3776` | O S6 tem registro histórico de `Ran 31 OK` e de mutantes que falharam. Rodada da L5 no Inventário **[nao verificado]**. `app/docs/RELATO.md:3087`, `app/docs/RELATO.md:15054`, `app/docs/RELATO.md:15074` | **[nao verificado]** entrega da L5 e execução dos seus IDs. Usar o relatório e o `r.rc` de `logs/INVENTARIO/L5/` e a saída nominal da bateria com os casos do corte de 17/11. `app/docs/RELATO.md:15054` |
| **Feriado municipal da comp. 12** | L4 escreveu cenário de dobra/compensação usando **10/12 como data de teste**. A cópia também tem caso 6×1 com 8 h trabalhadas e 8 h de HE100-feriado. `app/docs/RELATO.md:15060`, `app/colaboradores/tests/test_feriado_por_posto.py:476–486` | CMP-02/03/04 ficaram vermelhos na C3. A T2 atribuiu as três falhas à fixture sem município no posto. `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15171`, `app/core/feriados.py:57–66` | **Data do cadastro [nao verificado].** Falta a linha raspada de `Feriado` na saída da sonda A1, com nome, data, abrangência, UF, município e fonte. Para comprovar o cálculo, falta também a saída nominal dos CMP com o município preenchido na fixture. `app/core/feriados.py:27–29`, `app/core/models.py:5–22`, `app/docs/RELATO.md:15054`, `app/docs/RELATO.md:15176` |
| **Admissão na borda 20/21** | L4 registra o cenário e três perguntas de DSR proporcional do horista admitido. No código, o dia 20 encerra a competência com corte 21, e a retenção recorta o início pela admissão. `app/docs/RELATO.md:15060`, `app/ponto/janelas.py:10–21`, `app/folha/export.py:1375–1383` | C3 rodou o módulo CMP. Resultado nominal das variantes de admissão **[nao verificado]**. `app/docs/RELATO.md:15074`, `app/docs/RELATO.md:15082` | **[nao verificado]** IDs, gabaritos e resultados por variante. Usar a entrega CMP-01 a CMP-15 de `logs/INVENTARIO/L4/`, a saída nominal da C3 e, para as asserções revistas, o diff parcial e a saída da C4. `app/docs/RELATO.md:15060`, `app/docs/RELATO.md:15169–15174` |
| **Desligamento na borda 20/21** | H12 tem teste explícito para o último dia da janela e o dia seguinte. Demissão até o fim da janela sai pelo módulo de rescisão. `app/folha/tests/test_rescisao_modulo_proprio.py:43–76`, `app/folha/export.py:54–60` | CMP-12/13/14 ficaram vermelhos na C3. A T2 apontou os gabaritos do TXT à H12 e registrou em CMP-14 o DSR contado após o desligamento. `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15171`, `app/docs/BACKLOG.md:2264` | **[nao verificado]** nova rodada com CMP-12/13 ajustados à H12 e veredito posterior de CMP-14. Usar a saída nominal da C5 para CMP-12/13 e a saída do teste CMP-14 com as semanas de DSR apuradas. `app/docs/RELATO.md:15176`, `app/docs/BACKLOG.md:2264` |
| **Férias na borda 20/21** | L4 registra férias cruzando 20/21 e a pergunta de férias + terço no TXT. Na cópia há teste de férias de 18 a 23/10 que preserva os dias até 20/10 e invalida a competência dos dias retirados. `app/docs/RELATO.md:15060`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:502–510` | C3 rodou o módulo CMP. Resultado nominal do caso de férias do Inventário **[nao verificado]**. A ordem para a C4 agrupou CMP-09/10/11/15 em “fora do TXT”, com conferência prévia de rubricas. `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15169` | **[nao verificado]** vínculo entre o cenário de férias e o ID CMP, conferência do catálogo e execução da asserção de ausência de falta ou cobrança. Usar a entrega da L4, `logs/INVENTARIO/C4/parcial_interrompida.diff` e a saída nominal da C4. `app/docs/RELATO.md:15060`, `app/docs/RELATO.md:15169–15174` |

### CCT vigilantes

O aval pede **dez** parâmetros. A cópia declara **onze** além de `fonte`, quatro que chegam ao motor e sete declarados sem efeito no cálculo. Usei a dobra do feriado 12×36 como linha adicional porque ela foi acrescentada pela migração do BUG 91. A seleção literal dos dez pela L5 **[nao verificado]**. Nas lacunas abaixo, **entrega L5** significa o relatório com IDs, cláusula, cadastro e resultado esperado em `logs/INVENTARIO/L5/`. **Saída L5** significa a saída nominal da suíte que executou esses IDs, com hash. `app/docs/PROMPTS.md:3156`, `app/core/regua_cct.py:39–54`, `app/core/regua_cct.py:72–89`, `app/core/migrations/0014_sindicato_feriado_12x36_em_dobra_alter_feriado_fonte.py:12–17`, `app/docs/RELATO.md:15054`

| Parâmetro | Caso ou contrato escrito | Evidência da rodada | Lacuna e artefato |
|---|---|---|---|
| `regua_excedente` | O caso C4 da bateria O280 compara os três valores no mesmo 12×36. A régua declara consumo apenas no turno partido. `app/ponto/tests/test_o280_bateria_da_lei.py:3225–3253`, `app/core/regua_cct.py:92–108` | **[nao verificado]** na L5. | Entrega e saída L5 com os três valores por ciclo. |
| `prorrogacao_noturna_pos5h` **(cl. 10)** | O caso E1 de vigilante 19h–07h, com pausa 01h–02h, espera 6 h noturnas. F4b troca a flag e cobra 360 contra 480 min de relógio. O aval da cl. 10 do SINEEPRES registra o corte às 05h. `app/docs/RELATO.md:6744`, `app/ponto/tests/test_o280_bateria_da_lei.py:4410–4428`, `app/docs/PROMPTS.md:1293` | O323 registra smoke histórico `Ran 4`, `OK`, para o campo na tela. Rodada L5 de cálculo para Vigilantes **[nao verificado]**. `app/docs/TICKETS.md:120` | Entrega e saída L5 com a cláusula aplicável ao sindicato do caso e as duas variantes da flag. |
| `hora_reduzida_afastada_12x36` **(cl. 38-d)** | No 12×36 de Vigilantes Londrina, 360 min de relógio dão 360 legais com a cláusula e 411,43 com o redutor. O adicional de 20% segue devido. Há controle 6×1. `app/ponto/tests/test_o280_bateria_da_lei.py:4430–4449`, `app/ponto/tests/test_cl38d_hora_reduzida_12x36.py:132–140`, `app/docs/LEIS.md:84` | A L-036 registra auditoria histórica do código e dos testes. Rodada nominal da L5 **[nao verificado]**. `app/docs/LEIS.md:84` | Entrega e saída L5 com os resultados de 12×36 e 6×1. |
| `adicional_noturno_pct` | O campo consta no contrato de parâmetros sem efeito. O motor usa o adicional legal fixo de 20%. `app/core/regua_cct.py:42`, `app/core/regua_cct.py:72–74`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com variação do percentual cadastrado e resultado na rubrica 0025. |
| `tolerancia_marcacao_min` | Piso declarado de 5 min por marcação. O contrato exige o rótulo de campo sem efeito. `app/core/regua_cct.py:45`, `app/core/regua_cct.py:74`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com batida na fronteira e variação do campo. |
| `tolerancia_dia_min` | Piso declarado de 10 min por dia. O contrato exige o rótulo de campo sem efeito. `app/core/regua_cct.py:46`, `app/core/regua_cct.py:75`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com soma diária na fronteira e variação do campo. |
| `intrajornada_minima_min` | Piso declarado de 60 min. O contrato declara o campo sem efeito e a intrajornada segue regra fixa. `app/core/regua_cct.py:47`, `app/core/regua_cct.py:76`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com a mesma pausa e mínimo cadastrado de 30/60 min. |
| `compensacao_autorizada` | Default `False`. O contrato declara o campo sem efeito no cálculo. `app/core/regua_cct.py:48`, `app/core/regua_cct.py:77`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com autorização ligada e desligada. |
| `compensacao_janela` | O cadastro oferece janela vazia, semanal e mensal. O contrato declara o campo sem efeito. `app/core/models.py:67–69`, `app/core/regua_cct.py:78`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com as três opções de janela. |
| `teto_prorrogacao_dia_min` | O cadastro valida o teto de 120 min. O contrato declara o campo sem efeito no cálculo. `app/core/models.py:70–71`, `app/core/models.py:87–88`, `app/core/regua_cct.py:79` | **[nao verificado]** na L5. | Entrega e saída L5 com a validação do cadastro e a mesma jornada sob dois tetos válidos. |
| `feriado_12x36_em_dobra` **(campo adicional)** | E1 tem o par de casos com e sem cláusula cadastrada. A fábrica ativa a dobra no 12×36 pela cláusula. `app/docs/RELATO.md:6750–6751`, `app/core/regua_cct.py:473–478` | CMP-06/07/08 e ESC-14 constam como suspensos. Resultado de asserção da C4 **[nao verificado]**. `app/docs/RELATO.md:15169`, `app/docs/RELATO.md:15187` | Texto da cláusula aplicável, parcial da C4 e saída nominal com o resultado dos quatro IDs. `app/docs/RELATO.md:149`, `app/docs/RELATO.md:15174` |

## 02/12 19:02 · sessao f63b8ee9a9c8 · PISTA3-NA-ESTEIRA · verificador · origem=Code

**BLOQUEIA 5**

1. **Pre-opus ainda cai na VM depois do aceite.** `espera` rc `71` sem sinais de execução chama a trava, com ou sem cabeçalho. A exceção já existia e o selo a exige. A seção 3 diz “nunca”. Para `pouso`, a seção autoriza expressamente uma repetição quando o certificador recusa ou o vermelho remoto é comprovado. `CLAUDE.md:99–102`, `bin/suite.sh:615–626,647–652,669–678`, `bin/tests/test_suite_rota_pista.sh:327,339,380`
2. **Exceção nova antes do aceite.** Cabeçalho, `inicio=` ou `fim=` repetido no recibo histórico devolve `ERRO-INFRA PISTA` rc `71` antes de `pede`. O selo de pouso exige zero chamadas à trava nesse caso. `CLAUDE.md:102`, `bin/suite.sh:483–506,531–542,690–697`, `bin/tests/test_suite_pouso_na_pista.sh:592–610`
3. **A borda de 30 min perde meio segundo.** A divisão inteira transforma `3601 / 2` em `1800`. Confirmei em memória que a comparação deixa passar essa estimativa de `1800,5 s`. `bin/suite.sh:472–475,501–506`
4. **Uma queda pode virar repetição de pouso na VM.** Um primeiro `espera` rc `0` com apenas o cabeçalho, seguido por dois `255` vazios, conserva o bloco parcial. Com o log disponível, a rota o entrega ao certificador. A falta de `oom=0` resulta em rc `1` do certificador e chama a VM. `bin/suite.sh:552–604,631–652`, `bin/pista_certifica.sh:69–72,106–112`
5. **O coletor também julga conteúdo da prova.** Um único bloco do job com `oom=0 oom=1` já pode ser barrado pelo coletor com rc `71`. O certificador tem sua própria regra para o mesmo campo, que recusaria com rc `1`. A primeira decisão impede a repetição prevista para a segunda. O selo exige o veto do coletor. `bin/suite.sh:390–419,559–562,647–652`, `bin/pista_certifica.sh:60–72,106–112`, `bin/tests/test_suite_pouso_na_pista.sh:429–441,544–546`

**Rota e mordida do selo**

- A porta usa `pista3` para `ping`, `estado`, `pede`, `espera` e `log`. Inteira `pre-opus` e inteira certificável de `pouso` com `--dir` entram nessa rota. Falha de `ping` ou `estado` vai à VM. O destino efetivo dos aliases e a fila real estão [nao verificado]. `bin/suite.sh:459–469,484,531–542,552–585,631–641,684–696`
- **Morde as duas mutações pedidas.** Trocar o host por `pista` ou `pista2` faz o dublê deixar de registrar um `pede` válido, e a asserção da inteira falha. `fallback_apos_aceite` faz a trava ser chamada no cenário de queda após aceite, e `_caso_cai` acusa essa chamada. Conferi os caminhos em memória. Execução integral do selo com o patch aplicado [nao verificado]. `bin/tests/test_suite_rota_pista.sh:41–50,135,182–195,215–222,295–309,403–422`
- **As três âncoras alteradas pelo patch mordem.** Nos trechos exercitados em memória, ID errado e SHA errado dão `71` com três esperas na c15. Afrouxar cada guarda dá `0`. Antecipar o `break` com SHA errado mantém `71`, mas reduz para uma espera, que é o que a nova asserção acusa. `bin/suite.sh:363–383,580–598,615–621`, `bin/tests/test_suite_rota_pista.sh:99–102,383–385,407–414,442–454`

**Escritores → leitores**

| Campo ou arquivo | Escritor → leitor |
|---|---|
| `DIR`, `MOTIVO`, `ONLY`, `VOLTA`, `ESPERA`, `PARALELO_DADO`, `EXTRA`, `LABELS` | Parser, helper de `--volta` e `regua.sh` → guardas, estimativa, `pede` e argv da VM. O certificador relê `LABELS` da régua e `_FLAG_SO` da suite. `bin/suite.sh:179–225,243–244,283–302,428–429,472–475,532–536,684–696,764–773`, `bin/regua.sh:23`, `bin/pista_certifica.sh:79–99` |
| `base`, `top`, `cd_d`, `cd_r`, `st`, `ign`, `sha`, `id`, `refs/pista/<sha>` | Git e `_rota_pista` → guardas, foto, publicação da ref e chamadas do job. O `pede` do dublê lê a ref. O leitor remoto efetivo está [nao verificado]. `bin/suite.sh:433–458,512–543,554,580,633–636`, `bin/tests/test_suite_rota_pista.sh:58–63` |
| `ping`, `agora_txt`, `agora`, `est`, `id_fim`, `ini_rod`, `n_rod`, `n_fila`, `l`, `di`, `df`, `dd`, `d_max`, `rest`, `lim`, `espera_s` | Respostas SSH, parser e `date -d` → cálculo, linha `ROTA ESTIMATIVA` e decisão de fila. `bin/suite.sh:359–361,459–506` |
| `faixa`, `resposta`, `esp_bruto`, `esp`, `completo`, `cab`, `jrc`, `prova_execucao`, `ran_r`, `ver_r`, `lg`, `lrc`, `ran_l`, `ver_l`, `final` | Coletores de `espera` e `log` → isolamento, cotejo, diagnóstico e saída. `completo` contém as linhas `imagem=`. `esp_bruto` preserva o bloco para exibição e `esp` recebe a forma normalizada. `bin/suite.sh:363–389,552–682` |
| `ultimo_erc`, `erc`, `recibo_rc`, `recibo_efetivo`, `blocos_pouso`, `divergencia`, `certificar_pouso`, `cert_rc` | A coleta grava o rc bruto em `ultimo_erc`, usa `erc` como status efetivo e publica a origem em `recibo_rc`. Só `recibo_efetivo` habilita reaproveitamento. O coletor lê os blocos e o retorno do certificador decide a saída. `ROTA PISTA: fim rc=` imprime `erc` no ramo certificado e `jrc` nos demais. `bin/suite.sh:423–427,554–604,620–623,642–682` |
| `_RP_PROVAS/{espera,espera.leitura,espera.job,log}` e `L1`, `TOK`, `ESP_TXT`, `ESP_TOK`, `NCHAVE`, `RUN_JOB` | SSH grava `espera` e `log`. A suite recorta `espera.leitura` e publica `espera.job` por `mv`. O certificador copia `log` e `espera.job` para seu próprio temporário, lê cabeçalho e tokens, e cruza o recibo com `AMBIENTE job=`. A suite remove `_RP_PROVAS`. `bin/suite.sh:544–578,631–647,692–695`, `bin/pista_certifica.sh:22–39,59–72`, `app/core/tests/test_ambiente_do_run.py:50–56` |
| `_RP_POUSO`, `_RP_POUSO_SHA`, `_RP_VM`, `_RP_VM_JOB`, `POUSO_ARQUIVO`, `ARVORE`, `MONTAGEM`, `ALVOS`, `SHA_RUN`, `ARVORE_RUN`, `SUITE_POUSO_SHA`, `SUITE_ARVORE_MEDIDA`, `_RCF`, `_RC_RUN` | A suite marca rota, SHA e job. `arvore_do_push.sh` extrai `app/` e emite a montagem. O pai fixa o bind e passa a medição, `--na-vez` relê a cópia sob a trava, Docker recebe o bind e `HASNER_*`. O filho grava `_RCF`, o pai lê e devolve o rc. `bin/suite.sh:125–164,354–358,456–458,647–675,684–696,708–725,758–773,784–826`, `bin/arvore_do_push.sh:28–81,94–119`, `bin/trava_teste.sh:35–42` |
| `CLAUDE.md` e os quatro selos tocados | `test_suite_sh.sh` lê a seção 3. O selo de rota escreve as cópias mutadas, o dublê registra SSH e trava, e os casos leem os registros e o rc. O selo de pouso escreve fixtures, provas e eventos que os casos conferem. O selo do certificador escreve `log` e `espera` para o juiz ler. O selo de motivo escreve as cópias mutadas e compara o ambiente entregue à trava. `bin/tests/test_suite_sh.sh:16–49`, `bin/tests/test_suite_rota_pista.sh:29–46,146–158,402–414`, `bin/tests/test_suite_pouso_na_pista.sh:23–61,88–129,261–282,320–344,981–1003`, `bin/tests/test_pista_certifica.sh:32–70,117–154`, `bin/tests/test_suite_motivo.sh:182–199,252–267` |

**FILA**

- Fechar as exceções de aceite e de estimativa, corrigir o corte de 30 min e definir uma única decisão para recibo inválido e coleta incompleta. `CLAUDE.md:99–102`, `bin/suite.sh:483–506,552–629,642–652`
- Rodada integral dos selos sobre c15 mais patch e resultado em pista real [nao verificado].

_9610 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
