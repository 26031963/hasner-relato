# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 14:42** · publicado em **17/12/2026 14:42** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 14:42 · sessao e7c483d036dd · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: selar as três recusas na origem | onde: bin/rc_sem_colher.py:637

### 1. Mesmo recibo, outro `lanca.sh` — bloqueia

**Porta.** A sessão escreve e pode sobrescrever `lanca.sh` pelos dois `cat >` do roteiro. A cópia também registra uma troca de comando num lançador ainda por rodar. Para mudar o destino de um gatilho, a sessão pode republicar `PROXIMO.md` diretamente ou usar `colher_rc.py`, cujo veto à substituição depende de o plano anterior ainda ter passo utilizável. O terceiro escritor do plano é `_enc_grava`, de `--encadeia`, que referencia lançadores já preparados e só arma sobre o `construindo` da própria volta. O caso do mesmo recibo com outro destino cabe na porta de colheita porque o legado trava o par anterior e deixa o novo par elegível. `app/docs/MODO-CHAT-CODEX.md:24`, `app/docs/MODO-CHAT-CODEX.md:43`, `app/docs/RELATO.md:500`, `app/docs/RELATO.md:553`, `bin/colher_rc.py:130`, `bin/colher_rc.py:170`, `bin/codex_pergunta.sh:593`, `bin/codex_pergunta.sh:599`, `bin/codex_pergunta.sh:1057`, `bin/rc_sem_colher.py:637`

**Decisão.** Bloqueia pela porta de publicação e pelo dado dos 16 pares PID único sem `FIM`. `aberta` exclui o legado do índice da obra, `_reservado` consulta o par exato e `consumiu` aceita a hora do `LANCADO` legado como prova para o plano armado. A ocorrência exata no host é [nao verificado]. **Medir:** entre os 16 pares, algum `PROXIMO.md` passou a apontar o mesmo gatilho e a mesma identidade de `r.rc` para outro `lanca.sh`? Para cada caso, qual porta publicou, quais eram os dois caminhos e quais eram o mtime do recibo e a hora do `LANCADO`? `x_5_principio.txt:4`, `x_2_brief.md:34`, `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:487`, `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:787`

**Cura e RED.** Em `Acorda._proximo_passo`, procure o `LANCADO` legado sem `FIM` pelo caminho do **gatilho**, antes de oferecer `Pendencia`. Se a trilha não permite distinguir o recibo atual do já disparado, registre a devolução pelo caminho existente de `devolvidos` e recuse o GO. Em `consumiu`, no ramo do plano armado, exija vínculo com o recibo para calá-lo. No selo, preserve o mesmo `r.rc` e troque só o lançador para outro caminho que execute o mesmo elo. Exija zero GO e devolução. Depois publique um verde novo no caminho antigo com mtime anterior ao `LANCADO` legado e exija que o juiz o mostre. Use outro caminho de gatilho como controle elegível. `bin/rc_sem_colher.py:547`, `bin/rc_sem_colher.py:681`, `bin/rc_sem_colher.py:737`, `bin/rc_sem_colher.py:774`, `bin/rc_sem_colher.py:1089`, `bin/tests/test_colher_rc.sh:1291`

### 2. Pasta registrada difere da pasta travada — bloqueia por dúvida

**Porta.** A lease em questão é a de `logs/<OBRA>/<etapa>`, passada como `lanca.parent` ao titular. A cópia documenta criação de `wt-*` por `git worktree add`, mudança de nome pela sessão com `git worktree move` depois de `PRE_CHECK` e descarte por `git worktree remove` sob `flock`. A limpeza da suíte remove apenas pontos de montagem vazios em `app/<nome>`. O rename com retorno da retenção atua em `~/codex_ws/<hash>`. Nenhuma dessas portas da cópia faz a sequência A→B→A **na pasta da etapa**. O único escritor dessa troca encontrado na etapa é o selo, que faz uma troca após a admissão. `bin/rc_sem_colher.py:519`, `bin/acorda.py:264`, `app/docs/MODO-CHAT-CODEX.md:19`, `app/docs/RELATO.md:6465`, `app/docs/RELATO.md:6467`, `bin/codex_pergunta.sh:1139`, `bin/suite.sh:63`, `bin/suite.sh:75`, `bin/retencao_disco.py:308`, `bin/retencao_disco.py:530`, `bin/tests/test_colher_rc.sh:1229`

**Decisão.** A ausência ficou demonstrada para as portas acima. A operação manual sobre `logs/` e o script externo do despertador ficam [nao verificado]. Sem fechar essas portas, a dúvida bloqueia. **Medir:** qual comando da sessão, do despertador ou da manutenção pode mover, substituir e devolver ao mesmo caminho uma pasta `logs/<OBRA>/<etapa>` entre o primeiro `lstat` e o GO? Para uma ocorrência, trazer caminho canônico, comando e `dev:ino` no primeiro `lstat`, no descritor do titular durante `CONFERE` e imediatamente antes do GO. `x_5_principio.txt:4`, `app/config/crons.py:345`, `bin/acorda.py:563`, `bin/acorda.py:582`, `bin/codex_admissao.py:276`, `bin/codex_admissao.py:294`

**Cura e RED.** Em `acorda._admissao`, leve o `dev:ino` esperado no `CONFERE` que já existe. Em `codex_admissao.titular`, faça o aceite da ACORDA depender do `fstat(fd_wt)` coincidir com esse valor e com o caminho. Grave na reserva a identidade que o titular confirmou. Reconfira o caminho contra o mesmo descritor antes de subir o executor. Divergência antes da reserva recusa a admissão e deixa o recibo para a sessão pelo juiz existente. Divergência no GO usa a resposta já tratada como `SEM_GO`. O RED sincroniza A→B→A com o titular real, mantendo igual o texto do lançador, e exige recusa sem executor e sem `FIM` de morte. Cubra também a troca após `CONFERE`, que deve dar `SEM_GO`, e a pasta estável, que deve dar um único GO. O titular está na lista fechada e entra pelo rito pétreo. `bin/acorda.py:275`, `bin/acorda.py:518`, `bin/acorda.py:588`, `bin/acorda.py:601`, `bin/acorda.py:605`, `bin/rc_sem_colher.py:830`, `bin/codex_admissao.py:207`, `bin/codex_admissao.py:288`, `bin/codex_pergunta.sh:297`, `CLAUDE.md:301`

### 3. Baixa de reserva f2 sem inode — bloqueia

**Porta.** O escritor histórico é `acorda._passagem` da f2. O lado base do diff monta `publicação identidade papel`, grava `RESERVADO` com esses três campos e depois grava `LANCADO` com executor e leitor. Na candidata, o único `RESERVADO` executável encontrado acrescenta o inode antes de gravar. A entrada periódica declarada é `acorda.py --uma-vez`. A baixa da candidata aceita a tentativa f2 aberta, tenta a lease do caminho atual e só procura a lease deslocada em `/proc/locks` se a reserva tem o quarto campo. `bin/acorda.py:496`, `bin/acorda.py:509`, `bin/acorda.py:521` (lado base de `x_4_diff.patch`), `bin/acorda.py:570`, `bin/acorda.py:588`, `bin/acorda.py:601`, `app/config/crons.py:346`, `bin/acorda.py:480`, `bin/acorda.py:489`, `bin/acorda.py:498`

**Decisão.** Bloqueia pelo escritor histórico e pela baixa que aceita seu formato, com a presença desse formato misto no host [nao verificado]. O dado dos 16 pares comprova `LANCADO` PID único. **Medir:** quantas últimas tentativas por par têm `RESERVADO` de três campos, `LANCADO` de quatro ou cinco campos na mesma geração e nenhum `FIM` ou `SEM_GO`? Para cada uma, qual versão escreveu a reserva e há prova do inode original ou de lease herdada ainda viva? `x_5_principio.txt:4`, `x_2_brief.md:34`, `bin/rc_sem_colher.py:381`, `bin/rc_sem_colher.py:390`, `bin/acorda.py:498`

**Cura e RED.** Em `_baixa_manual`, sob `lanca.lock`, recuse com rc 1 e motivo explícito se a reserva aberta não traz `dev:ino` válido. Faça isso antes de abrir a pasta atual ou escrever `FIM`. No RED, use o formato f2, executor e leitor mortos e um descendente segurando a lease da pasta movida, com substituta livre no caminho. Exija rc 1, trilha idêntica e tentativa ainda aberta. Use a reserva com quatro campos como controle de baixa após soltar a lease original. `bin/acorda.py:476`, `bin/acorda.py:483`, `bin/acorda.py:489`, `bin/acorda.py:502`, `bin/acorda.py:629`, `bin/tests/test_colher_rc.sh:1243`, `bin/tests/test_colher_rc.sh:1269`

Identidade Git da cópia no hash pedido e execução dos RED [nao verificado]. Fila de cinco itens herdada do laudo. `x_1_laudo_f3b.md:1`

## CENSO FECHADO

**Leitores**

- Plano e lançador na ACORDA, com nova leitura antes da reserva. `bin/acorda.py:42`, `bin/acorda.py:101`, `bin/rc_sem_colher.py:519`, `bin/rc_sem_colher.py:825`
- Trilha, vínculo de recibo, deduplicação, consumo e devolução à sessão. `bin/rc_sem_colher.py:356`, `bin/rc_sem_colher.py:547`, `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:774`, `bin/rc_sem_colher.py:1089`, `bin/disjuntor.py:4019`
- Colheita antes de publicar o plano. `bin/rito.py:43`, `bin/colher_rc.py:113`, `bin/colher_rc.py:130`
- Titular, conferência de inode, reconciliação, leitor de `FIM` e baixa. `bin/codex_admissao.py:179`, `bin/codex_admissao.py:194`, `bin/acorda.py:377`, `bin/acorda.py:419`, `bin/acorda.py:456`, `bin/acorda.py:480`
- Selos da trilha e das três fronteiras. `bin/tests/test_acorda.sh:175`, `bin/tests/test_rc_sem_colher.sh:1139`, `bin/tests/test_colher_rc.sh:1215`, `bin/tests/test_colher_rc.sh:1243`, `bin/tests/test_colher_rc.sh:1291`

**Escritores**

- Sessão para `lanca.sh` e `PROXIMO.md`, mais `colher_rc` e `--encadeia` para `PROXIMO.md`. `app/docs/MODO-CHAT-CODEX.md:24`, `app/docs/MODO-CHAT-CODEX.md:43`, `app/docs/RELATO.md:500`, `bin/colher_rc.py:170`, `bin/codex_pergunta.sh:611`
- Sessão para criação, mudança de nome e descarte de `wt-*`. A retenção renomeia cópias de leitura sob `codex_ws`. Escritor da troca A→B→A na pasta da etapa em produção [nao verificado]. `app/docs/MODO-CHAT-CODEX.md:19`, `app/docs/RELATO.md:6465`, `bin/codex_pergunta.sh:1139`, `bin/retencao_disco.py:308`, `bin/retencao_disco.py:530`
- `_passagem` da f2 para a reserva de três campos e `_passagem` da candidata para `RECUSA`, `SHA_PLANO`, `RESERVADO`, `SEM_GO` e `LANCADO`. Leitor, reconciliação e baixa escrevem `FIM`. `bin/acorda.py:509` (lado base de `x_4_diff.patch`), `bin/acorda.py:580`, `bin/acorda.py:600`, `bin/acorda.py:605`, `bin/acorda.py:612`, `bin/acorda.py:379`, `bin/acorda.py:446`, `bin/acorda.py:502`

**DECISOES:**

1. Recusar repetição ambígua pelo gatilho legado e devolver o verde cujo consumo carece de vínculo. Selar troca de lançador com o mesmo recibo e recibo novo com relógio recuado. `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:774`, `bin/tests/test_colher_rc.sh:1291`
2. Vincular a reserva ao descritor confirmado pelo titular e recusar a troca antes de subir o executor. Selar A→B→A e a troca no GO pelo rito pétreo. `bin/acorda.py:275`, `bin/acorda.py:601`, `bin/codex_admissao.py:276`, `bin/codex_admissao.py:294`, `CLAUDE.md:301`
3. Recusar baixa sem identidade da pasta reservada. Selar a lease herdada no diretório movido com uma linha f2. `bin/acorda.py:483`, `bin/acorda.py:498`, `bin/tests/test_colher_rc.sh:1243`

perguntas de lei: 0 (`x_5_principio.txt:4`)

## 17/12 14:42 · sessao 7f084a46ff72 · O317 · censo · origem=Code

RESUMO: achado | proximo: registrar o RED do comando com commit real e uma lavra por pessoa e competência | onde: app/ponto/portas/regen_exportada.py:274

## A. ENTRADA-DE-OBRA

**Já faz duas lavras? O caminho existe na cópia.** O comando agrupa por pessoa e competência. Uma batida nova planta pelo escritor oficial e agenda o mensal no `on_commit`. Se a competência foi entregue e o lote registrou plantio, o mesmo ato chama a REGEN, que recalcula antes do commit. Fora da GUARDA, os dois caminhos chegam ao mesmo escritor de mensal e `DiaPago motor`. A segunda passagem pode substituir as mesmas linhas mesmo quando o valor fica igual. Dobro de pagamento e ocorrência efetiva em produção [nao verificado]. `app/chamados/management/commands/materializar_passivo_validado.py:113` · `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:526` · `app/ponto/registro_batida.py:223` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1425` · `app/ponto/services/fechamento.py:2195`

**Diferença entre o laudo e a cópia.** Nesta cópia, a REGEN chama `regenerar_celulas_vinculo` sem `apos_julgar`. Se a célula muda, ela também pode pedir o mensal. Com cobrança viva, a porta pode encaminhar o pedido pelo evento durável da célula. O RED precisa contar lavras efetivas de qualquer desses caminhos. A ocorrência desse disparo adicional no dado fornecido [nao verificado]. `app/ponto/portas/regen_exportada.py:269` · `app/ponto/portas/celula.py:265` · `app/ponto/portas/celula.py:454` · `app/ponto/portas/celula.py:565` · `app/chamados/reconciliador.py:1591`

**Quanto afeta?** O BACKLOG registra **121 perguntas em 64 mensais entregues** no recorte da PAR. O histórico da O317 registra **735 perguntas em exportadas** e um ensaio de **381 plantas e 638 recusas** no universo de **1.019**. São recortes diferentes. O número de colaboradores distintos entre os 64, o estoque atual e os números de mensais e colaboradores que efetivamente sofreram duas lavras estão [nao verificado]. A linha do BACKLOG dá a medida de exposição anotada. A trilha da REGEN guarda os dois hashes dessa porta, enquanto o evento registra `processados` em log e a diária guarda a última lavra com rótulo genérico do escritor. Um snapshot do banco pode contar REGENs históricas e exposição atual. Para contar incidentes consumados, falta correlação histórica entre as duas lavras do mesmo ato, inclusive quando a segunda preservou o hash. `app/docs/BACKLOG.md:1808` · `app/docs/BACKLOG.md:3337` · `app/ponto/portas/regen_exportada.py:293` · `app/ponto/services/fechamento.py:1462` · `app/ponto/services/fechamento.py:2202` · `app/ponto/services/dia_pago.py:393`

**Cabe na origem? Sim.** A porta do lote já conhece o ato, o titular, a competência e os plantios aceitos. Um aviso ajuda a medir o problema. A trava existente ajuda a serializar atos concorrentes. A unicidade exige que o próprio ato atribua a lavra de cada chave a um único caminho. Entra como fatia da O317, seguindo o requisito de RED pela porta real e a classificação de mão única. `CLAUDE.md:159` · `CLAUDE.md:233` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:515` · `app/ponto/services/fechamento.py:2185` · `app/docs/BACKLOG.md:3337`

### Sonda de leitura

Executar futuramente sobre uma sessão `juliani` já provisionada com a role `leitor`, usando o código desta cópia. O envelope do repositório monta o `app/` em leitura, mas o próprio wrapper provisiona permissões e grava trilha. Para uma execução sem criar ou editar arquivo algum, usar a sessão leitora já existente e passar o bloco inline. O script emite só agregados. Ele usa o universo inteiro do classificador e permite recortar pela competência da empresa. Mede exposição de hora avulsa e conta à parte candidatos `data_hora`, que têm outro ramo no escritor. O filtro é uma prévia: a admissão final depende da conferência sob trava, do juiz pós-plantio e da geometria do dia. Execução e resultado [nao verificado]. `bin/sonda_leitura.sh:28` · `bin/sonda_leitura.sh:232` · `bin/sonda_leitura.sh:245` · `app/chamados/services/vigia_carimbo.py:82` · `app/chamados/services/materializacao.py:996` · `app/chamados/services/materializacao.py:2202` · `app/chamados/services/passivo_validado.py:439` · `app/chamados/services/passivo_validado.py:626`

```python
import io
import json
import logging
import re
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from functools import lru_cache

from django.db import connection, transaction

from chamados.juizes import pergunta_respondida
from chamados.models import DecisaoPergunta
from chamados.services.materializacao import (
    _batidas_na_janela_do_plantio,
    _competencia_que_barra,
    _dia_do_plantio,
    _estado_pelo_derivador,
)
from chamados.services.passivo_validado import (
    MOTIVO,
    _competencia,
    _dia_admitido_no_lote,
)
from chamados.services.vigia_carimbo import classificar
from core.models import LogAuditoria
from folha.export import competencia_entregue
from ponto.models import FechamentoMensal
from ponto.registro_batida import colisoes_tipo_oposto
from ponto.services.fechamento import GUARDA_COMPETENCIA, universo_da_competencia

# Vazio = todas. Para reproduzir o recorte do anexo, {(11, 2026), (12, 2026)}.
COMPETENCIAS = set()
PREFIXO = re.compile(r"^REGEN-EM-EXPORTADA competencia (\d{2})/(\d{4}),")


def totais(chaves):
    return {"mensais": len(chaves), "colabs": len({cid for cid, _, _ in chaves})}


def contar():
    entregue = lru_cache(None)(competencia_entregue)

    @lru_cache(None)
    def no_universo(empresa, cid, mes, ano):
        return universo_da_competencia(mes, ano, empresa).filter(pk=cid).exists()

    grupos = defaultdict(set)
    recusas = Counter()
    for p, classe, slot in classificar(com_slot=True):
        if classe != "sem_plantio_nenhum":
            continue
        composta = DecisaoPergunta.composta(p)
        if composta.validada_em is None or not pergunta_respondida(composta):
            recusas["sem_anuencia_e_validacao_vigentes"] += 1
            continue
        c = p.disputa.colaborador
        dia, veto = _dia_admitido_no_lote(p, _dia_do_plantio(p, slot.ts), slot)
        if veto or dia is None:
            recusas["ancora_ou_dia_recusado"] += 1
            continue
        mes, ano = _competencia(dia, c.empresa)
        if COMPETENCIAS and (mes, ano) not in COMPETENCIAS:
            continue
        if not entregue(c.empresa_id, mes, ano):
            continue
        chave = (c.pk, mes, ano)
        if (mes, ano) in GUARDA_COMPETENCIA:
            grupos["entregue_guardada"].add(chave)
            continue
        if _competencia_que_barra(c, (slot.ts, p), perguntas=(p,)):
            recusas["veto_k6_ou_f6"] += 1
            continue
        existente, retratada = _batidas_na_janela_do_plantio(c, slot.ts, slot.tipo)
        _, opostas = colisoes_tipo_oposto(c, slot.ts, slot.tipo, com_batidas=True)
        if existente is not None or retratada or opostas:
            recusas["sem_plantio_novo_no_slot"] += 1
            continue
        if not no_universo(c.empresa_id, c.pk, mes, ano):
            recusas["fora_do_universo_do_mensal"] += 1
            continue
        if p.tipo_resposta != "hora":
            grupos["data_hora_a_conferir"].add(chave)
            continue
        if _estado_pelo_derivador(p.disputa, p)["estado"] != "aplicavel":
            recusas["derivador_de_hora_recusou"] += 1
            continue
        status = FechamentoMensal.objects.filter(
            colaborador_id=c.pk, mes=mes, ano=ano,
        ).values_list("status", flat=True).first()
        if status in (None, "aberto"):
            grupos["hora_avulsa_exposta"].add(chave)
            grupos["mensal_existente" if status else "mensal_a_criar"].add(chave)

    historico = set()
    atos_regen = 0
    trilhas = LogAuditoria.objects.filter(
        modelo="FechamentoMensal", acao="regen_em_exportada",
        descricao__contains=MOTIVO[:200], objeto_id__isnull=False,
    ).values_list("objeto_id", "descricao")
    for cid, descricao in trilhas.iterator(chunk_size=500):
        m = PREFIXO.match(descricao)
        if m:
            mes, ano = map(int, m.groups())
            if not COMPETENCIAS or (mes, ano) in COMPETENCIAS:
                historico.add((cid, mes, ano))
                atos_regen += 1

    return {
        "exposicao_hora_avulsa": totais(grupos["hora_avulsa_exposta"]),
        "exposicao_mensal_existente": totais(grupos["mensal_existente"]),
        "exposicao_mensal_a_criar": totais(grupos["mensal_a_criar"]),
        "data_hora_a_conferir": totais(grupos["data_hora_a_conferir"]),
        "entregues_guardadas_triadas": totais(grupos["entregue_guardada"]),
        "perguntas_em_recortes_de_recusa": dict(recusas),
        "historico_com_trilha_regen_o317": {**totais(historico), "atos": atos_regen},
        "historico_dupla_lavra_confirmada": {
            "mensais": None, "colabs": None, "estado": "[nao verificado]",
        },
    }


logging.disable(logging.CRITICAL)
try:
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        with transaction.atomic(durable=True):
            with connection.cursor() as cur:
                cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                cur.execute(
                    "SELECT current_user, current_database(), current_schema(), "
                    "current_setting('transaction_read_only')"
                )
                if cur.fetchone() != ("leitor", "saas_hasner", "juliani", "on"):
                    raise RuntimeError("envelope divergente")
            resultado = contar()
except Exception:
    print(json.dumps({"sonda_incompleta": 1}))
    raise SystemExit(1) from None

print(json.dumps(resultado, sort_keys=True))
```

Para preencher o histórico confirmado, usar somente trilha preexistente que identifique **o mesmo ato**, a mesma pessoa e competência, uma lavra efetiva da REGEN e uma lavra efetiva de evento após o commit daquele ato. Agrupar primeiro por ato e chave, depois contar chaves distintas e pessoas distintas. Preservar `null` sem essa correlação. Proximidade de horário, Pauta de diferença e hash igual são insuficientes. A disponibilidade dessa trilha [nao verificado]. `app/ponto/portas/regen_exportada.py:293` · `app/ponto/services/fechamento.py:613` · `app/ponto/services/fechamento.py:2195` · `app/ponto/services/fechamento.py:2202` · `app/ponto/services/fechamento.py:2216`

## B. CENSO FECHADO

O fechamento do censo é pela cadeia B1: resposta/validação e lastro, criação e alteração da batida, célula e despacho, competência entregue e estado do mensal, mensal/diária gravados, Pauta e trilha do ato. Os pontos abaixo identificam as portas e seus consumidores diretos na cópia. Instalação efetiva dos crons, acessos manuais ao banco e árvores das obras em voo [nao verificado]. `app/chamados/services/passivo_validado.py:354` · `app/chamados/services/passivo_validado.py:515` · `app/ponto/services/fechamento.py:627` · `app/config/crons.py:945`

**Leitores**

| Superfície | Leitores |
|---|---|
| Resposta, validação, via e lastro | `DecisaoPergunta.composta`, classificador do passivo, testemunha do fio do admin, conferência do lote sob trava. O classificador também alimenta `vigiar_carimbo_sem_registro` e o vigia de fio morto. `app/chamados/models.py:5003` · `app/chamados/services/vigia_carimbo.py:65` · `app/chamados/services/materializacao.py:968` · `app/chamados/services/passivo_validado.py:490` · `app/chamados/management/commands/vigiar_carimbo_sem_registro.py:63` · `app/chamados/services/vigia_fio.py:309` · `app/config/crons.py:1894` |
| Batida, célula, vínculo e dias atingidos | Django admin de Batida, dedup e colisão, juiz de dias do save, geometria do lote, regeneração por vínculo do dia, evento da batida e evento da célula. `app/ponto/admin.py:11` · `app/ponto/registro_batida.py:186` · `app/ponto/registro_batida.py:213` · `app/ponto/turnos.py:3281` · `app/chamados/services/passivo_validado.py:606` · `app/ponto/portas/regen_exportada.py:233` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/celula.py:1387` |
| Entrega, status e GUARDA | Juiz K6 lê o TXT vigente e sua invalidação. F6 lê estado dos mensais do dia de turno e do instante. Lote, escritor, tela e POST do TXT leem esses estados pelas respectivas portas. `app/folha/export.py:668` · `app/ponto/janelas.py:87` · `app/chamados/services/passivo_validado.py:438` · `app/ponto/services/fechamento.py:1827` · `app/ponto/services/fechamento.py:1867` · `app/ponto/views.py:1159` · `app/folha/views.py:156` |
| Mensal e diária | REGEN e Pauta pago × devido, TXT e sua porta, retificação parcial da O317, retrato, espelho/cartão/calendário, ranking e inteligência. Leituras de diagnóstico incluem `carimbo_gravado`, `diff_frota` e os comandos que conferem ou reconstroem diária. `app/ponto/portas/regen_exportada.py:62` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:101` · `app/folha/export.py:832` · `app/folha/porta_export.py:74` · `app/chamados/management/commands/materializar_passivo_validado.py:291` · `app/folha/retrato_folha.py:1171` · `app/ponto/views.py:1015` · `app/relatorios/cartao_pela_celula.py:238` · `app/colaboradores/services/calendario.py:411` · `app/folha/services/ranking_he.py:202` · `app/inteligencia/resumo.py:36` · `app/ponto/management/commands/carimbo_gravado.py:53` · `app/ponto/services/diff_frota.py:62` · `app/ponto/management/commands/lavrar_dias_pagos.py:73` |
| Pauta, trilha e vigias do gravado | O passivo consulta a cabeça da Pauta para idempotência. `medir_ramo_slot_celula` lê trilhas de Batida. O vigia de TXT compara com o vigente; o retrato de folha vem na mesma cadeia de crons. `app/chamados/services/passivo_validado.py:178` · `app/chamados/management/commands/medir_ramo_slot_celula.py:173` · `app/folha/management/commands/vigiar_txt_dominio.py:52` · `app/config/crons.py:1729` · `app/config/crons.py:1769` |

**Escritores e entradas que os acionam**

| Estado | Escritores e portas |
|---|---|
| Pergunta e validação | Declaração do colaborador, `validar_pergunta` e seu carimbo; carimbo de materialização, recusa e descarimbo nas portas da pergunta. Entradas do admin de negócio pelo card/fio/ação da disputa; comandos `validar_classe_a`, `backfill_fio_morto_e4b` e lote O317. O lote e o laço do admin compartilham `_materializar_uma`. `app/chamados/services/declaracao_texto.py:738` · `app/chamados/services/validacao.py:164` · `app/chamados/services/validacao.py:704` · `app/chamados/models.py:3671` · `app/chamados/models.py:3856` · `app/chamados/services/materializacao.py:1905` · `app/chamados/views.py:502` · `app/chamados/services/fio.py:941` · `app/chamados/services/acoes_disputa.py:146` · `app/chamados/management/commands/validar_classe_a.py:132` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:235` · `app/chamados/services/passivo_validado.py:617` |
| Batida e origem | `registrar_batida` cria; `anotar` liga `pergunta_origem`; portas de retratação, restauração e exclusão alteram a marca e têm efeitos próprios. Entram app/API, ajuste humano, regularização, veredito e os ramos `hora`/`data_hora` da materialização. O Django admin de Batida veda adicionar, mudar e apagar. `app/ponto/registro_batida.py:223` · `app/chamados/services/materializacao.py:1763` · `app/chamados/services/materializacao.py:1827` · `app/ponto/registro_batida.py:315` · `app/ponto/registro_batida.py:377` · `app/ponto/registro_batida.py:389` · `app/ponto/registro_batida.py:409` · `app/api/views_core.py:649` · `app/ponto/services/triagem_batida.py:699` · `app/chamados/services/regularizacao_ext.py:67` · `app/ponto/services/veredito_celula.py:490` · `app/ponto/admin.py:12` · `app/core/admin.py:59` |
| Célula e pedidos de mensal | REGEN chama a regeneração; a porta da célula julga, agenda ou entrega os dias ao chamador. A REGEN da cópia ainda pode passar pelo consumidor da célula. `gerar_celulas` e `consumir_eventos_celula` estão agendados; `reconciliar_chamados` e `reavaliar_ausencias_feriado` aparecem como vigias. `app/ponto/portas/regen_exportada.py:269` · `app/ponto/portas/celula.py:265` · `app/ponto/portas/celula.py:454` · `app/ponto/portas/celula.py:565` · `app/chamados/reconciliador.py:1641` · `app/config/crons.py:429` · `app/config/crons.py:430` · `app/config/crons.py:467` · `app/config/crons.py:660` |
| Mensal e diária | `recalcular_fechamento_mes` grava mensal aberto ou atualiza cifras do já carimbado. `dia_pago.lavrar` substitui diária e ajuste; `retratar_exportada` complementa a projeção de grade. Entram REGEN, eventos de Batida/Célula/HE, POST Recalcular, comandos `recalcular_fechamento`, `lavrar_dias_pagos`, `apurar_furo_da_exportada` e `regen_previsto_exato`. O cron de HE pode chegar ao escritor por revogação. Aprovação, reabertura, restauração e invalidação têm escritores próprios para seus campos. `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/dia_pago.py:393` · `app/ponto/services/dia_pago.py:571` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` · `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/ponto/management/commands/lavrar_dias_pagos.py:108` · `app/ponto/services/dia_pago.py:710` · `app/ponto/management/commands/regen_previsto_exato.py:67` · `app/config/crons.py:1691` · `app/ponto/services/fechamento.py:1590` · `app/ponto/services/fechamento.py:1611` · `app/ponto/services/fechamento.py:1645` · `app/ponto/services/fechamento.py:1954` |
| TXT, Pauta e auditoria | `ExportacaoDominio.registrar` e `invalidar` escrevem a entrega pelo POST e pelo comando de regeração. O TXT parcial da O317 é arquivo e hash. A REGEN audita, o passivo escreve a Pauta própria e o evento pode publicar Pauta por movimento do gravado. A persistência da auditoria passa por `core.observ.evento`. O comando O317 está no catálogo de atos sob aval, fora da rotina de aplicação. `app/folha/models.py:143` · `app/folha/models.py:174` · `app/folha/views.py:105` · `app/folha/management/commands/regerar_txt_dominio.py:141` · `app/chamados/management/commands/materializar_passivo_validado.py:276` · `app/ponto/portas/regen_exportada.py:293` · `app/chamados/services/passivo_validado.py:538` · `app/ponto/services/fechamento.py:613` · `app/core/observ.py:152` · `app/config/crons.py:945` |

## C. Matriz de transições e RED

| Caso | Resposta pela regra e prova |
|---|---|
| C1. Entregue fora da GUARDA, mensal aberto, plantio novo | **Uma** lavra do mensal e **uma** do `DiaPago motor` ao fim do comando e dos callbacks. Uma trilha de REGEN e uma Pauta do ato. TXT vigente íntegro. RED principal de B1. `app/docs/LEIS.md:115` · `app/docs/LEIS.md:161` · `app/chamados/services/passivo_validado.py:534` · `app/ponto/services/fechamento.py:2216` |
| C2. Dois dias aceitos no mesmo grupo livre | Duas batidas, uma lavra, zero REGEN. Nova execução sem fato novo acrescenta zero lavras. `app/docs/GLOSSARIO.md:30` · `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/vigia_carimbo.py:70` |
| C3. Mensal aprovado ou competência entregue sob GUARDA | F6 preserva o aprovado e recusa o plantio. A GUARDA preserva mensal e diária na competência protegida. Cada caminho tem seu próprio controle. `app/ponto/janelas.py:87` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1867` · `app/docs/LEIS.md:161` |
| C4. Rollback depois de plantar e passar pela REGEN | O banco volta ao estado anterior e o evento da batida não lavra depois do rollback. A recusa da REGEN também desfaz o plantio do par. `app/chamados/services/passivo_va

[truncado em 20000 de 39115 caracteres]

## 17/12 14:41 · sessao bb9b05ab9750 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: medir a comp 11 na sombra e rodar o controle 540/0/540 no banco de teste | onde: x_1_aval.txt:1 [nao verificado]

O item 2 do aval retira a espera pela PAR. Nesta obra ficam o desconto pré-assinalado, a indenização da pausa e a atribuição da indenização já apurada. O fecho oficial C9 e a HE por jornada saem do escopo. A medida da comp. 11 segue como condição para o construtor. O controle de troca de vínculo serve para encaminhar eventual divergência ao DP ou ao chat. [x_1_aval.txt:1] [app/docs/PROMPTS.md:3916] [app/docs/RELATO.md:1961]

## 1. Casos do contrato

**Régua aplicada.** Pela CLT art. 71 como registrada na cópia, acima de 6 h o piso geral é 60 min e acima de 4 h até 6 h é 15 min. O § 4º indeniza o intervalo suprimido com acréscimo de 50%. A L‑031 distingue a pausa sem batida, para a qual importa o cadastro, da pausa batida curta, que indeniza o déficit nas duas flags. O complemento admite 30 min quando há ajuste aplicável. A L‑032 rege o desconto e a L‑131 põe o déficit inteiro no período após o último vão reconhecido. A pausa daquele dia vem do vínculo e do DNA congelado. Uma ponta isolada segue o corte do miolo. [app/escala/models.py:6] [app/docs/LEIS.md:71,79–82,154] [app/docs/RELATO.md:1792] [app/docs/PROMPTS.md:3718] [nao verificado]

### Bateria da PAR

A matriz integral e os insumos dos casos estão [nao verificado]. Para os nove controles, o aval registra que batiam na main na conferência de 11/12. O destino abaixo preserva esse veredito documentado. Os valores individuais e a repetição sobre esta cópia estão [nao verificado]. [app/docs/PROMPTS.md:3756] [app/docs/RELATO.md:2243–2244]

| Caso | Resposta da regra | O que a cópia faz ou documenta | Destino |
|---|---|---|---|
| 1 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 2 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 3 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 4 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 5 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 6 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 7 | A saída órfã herda a véspera quando o juiz a atribui à jornada. [app/docs/PROMPTS.md:3025] | A divergência registrada é D−1 × D com mapa vazio. O adaptador leva `data_turno` da autoridade à anomalia. Resultado desta cópia com a fixture original [nao verificado]. [app/docs/RELATO.md:2243] [app/ponto/adaptador_motor.py:61–69] | lista ao DP |
| 8 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 9 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 10 | Cauda do Partido. Gabarito histórico de 583 min trabalhados, com a cauda comprovada e HE pela porta vigente. [app/docs/PROMPTS.md:3756] [app/docs/CORTES.md:654] | O cotejo histórico registrou 540 × 583. O Partido calcula o trecho que recebe de `_janela_do_par`. Resultado da fixture original na cópia [nao verificado]. [app/docs/RELATO.md:2243] [app/ponto/motor_calculo_v2.py:3189–3209] | lista ao DP |
| 11 | Controle de regressão. Gabarito individual [nao verificado]. | Paridade registrada no aval. [app/docs/PROMPTS.md:3756] | já certo na main |
| 12 | Pré-assinalação válida sem pausa batida, flag `False`. Descontar o cadastrado e publicar `I=0`. [app/docs/LEIS.md:79,82] | O caso registrou `I=30` contra `0`. Os ramos calculam o suprimido a partir do gozo medido e a flag fica fora da decisão. [app/docs/RELATO.md:2243] [app/ponto/motor_calculo_v2.py:925–935,3072–3092,3533–3549] | fica na obra |
| 13 | `08:09 E`. Aplicar a tolerância do cadastro do sindicato. O controle distingue `0 × 9` min. [x_2_reaponta4.md:7] [app/docs/PROMPTS.md:3921] | O motor usa a constante 10. `09` de desvio dá `0` nesse ramo mesmo quando o cadastro deveria produzir `9`. [app/ponto/motor_calculo_v2.py:60,2259–2263] | lista ao DP para o resíduo medido. Ligação da régua à conta é da TOLERÂNCIA. [x_1_aval.txt:1] |
| 14, intervalo | Se existe par efetivo elegível de 540 min, devido `60` pelo art. 71. No controle de pré-assinalação com flag `False`, `I=0`. [app/docs/RELATO.md:2263] [app/docs/LEIS.md:79] [app/escala/models.py:6] | O mínimo pode sair `0` com previsto de `240` e cadastro `0`. O fato só substitui previsto vazio na função atual. Se o juiz não fecha o par, o período aberto retorna antes dessa conta. [app/ponto/motor_calculo_v2.py:2077–2084,3044–3049] | fica na obra para valorar o par efetivamente entregue |
| 14, fecho | O contrato antigo pedia par fechado e sinalizado acima do teto do dia, dentro de 26 h, com C9 `540/480`. [app/docs/PROMPTS.md:2852,3756] | O pareador ainda pode separar pelo teto do dia. A matriz registrou `0 × 540` no fecho. [app/ponto/turnos.py:1430–1458] [app/docs/RELATO.md:2243] | lista ao DP para os pares separados e seu efeito |
| 15 | `T=240/105/135`, devido `60`, gozado `30`, `I=0/0/30`. [app/docs/LEIS.md:154] | Comercial com um par e dois vãos internos pode dar `T=480, I=30` no próprio par. No Partido, o laço pode cobrar o mínimo por vão e creditar cada sucessor. Com dois vãos de 15 reconhecidos nesse laço e mínimo 60, seriam `0/45/45`. Saída mensal desta fixture [nao verificado]. [app/ponto/motor_calculo_v2.py:3269–3295,3525–3551] | fica na obra |

### Métodos do x_5

As referências aos métodos históricos abaixo são as origens indicadas no anexo x_5. Os julgamentos da coluna «Cópia» vêm do código atual. Execução dos métodos históricos nesta árvore [nao verificado]. [x_5_metodos.md:1–5]

| Método ou cenário | Gabarito recalculado pela regra | Cópia e destino |
|---|---|---|
| p25 `pre_assinalada_sai_da_jornada_sem_indenizacao` | `T/D/I=660/60/0` com pré-assinalação válida. [app/docs/LEIS.md:79,82] | 12x36 desconta pausa julgada. Sem ela, grava déficit de 60 na figura. **Fica na obra.** [app/ponto/motor_calculo_v2.py:3068–3093] |
| p25 `pausa_do_dia_vence_template_e_preserva_piso` | Com os 30 min do dia sob ajuste válido, `devido/gozado/I=30/30/0`. Se o dia está sob piso geral de 60, `60/30/30`. A validade do ajuste na fixture [nao verificado]. [app/docs/LEIS.md:71,80] [app/docs/RELATO.md:1792] | A inicialização lê o template e o mínimo pode usar seus 90 min. **Fica na obra.** [app/ponto/motor_calculo_v2.py:935–950,2077–2084] |
| p25 `partido_publica_intervalo_no_par_unico_do_c9` | Preservar `T=530` e o noturno de relógio `410` se as pontas forem aquelas e o vão de 10 min ficar entre jornadas. O `I=60` do anexo exige que o dia e o déficit tenham sido julgados. [app/docs/LEIS.md:79,117] [app/ponto/turnos.py:482,527] [app/ponto/tests/test_par_pelo_turno_p25.py:51, anexo x_5] | O Partido calcula por bloco e apura déficit no laço mensal. **Lista ao DP** para par único, cauda de 290 e C9 histórico. **Fica na obra** a valoração da pausa que a porta atual reconhecer. [app/ponto/motor_calculo_v2.py:3189–3209,3253–3295] [x_1_aval.txt:1] |
| p25 `falha_da_pausa_sobe_sem_consultar_template` | Fonte do dia indisponível deve ficar explícita. O método histórico exige o mesmo `RuntimeError`. [app/docs/LEIS.md:71] [app/ponto/tests/test_par_pelo_turno_p25.py:72, anexo x_5] | O leitor apanha a exceção e segue ao template. **Fica na obra**, no leitor de origem. [app/ponto/juiz_batida.py:165–180] |
| p30 `o_12x36_desconta_a_pausa_batida_do_par_curto` | `270/60/0`. A pausa reconhecida sai do trabalho e cobre o mínimo aplicável. [app/docs/LEIS.md:80,82] [app/escala/models.py:6] | O desconto só roda com par integral `>360`. Com 330 brutos, o ramo deixa `330/0/0`. **Fica na obra.** [app/ponto/motor_calculo_v2.py:3057–3093] |
| p30 `duracao_do_template_desconta_sem_posicionar_a_pausa` | `660/60/0`, sem inventar janela para a duração. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_par_pelo_turno_p30.py:37, anexo x_5] | Lê a duração declarada para o mínimo. A soma do gozado usa janelas julgadas. **Fica na obra.** [app/ponto/motor_calculo_v2.py:935–950,2145–2164,3072–3093] |
| p30 `janela_pre_assinalada_so_desconta_dentro_do_par` | `525/75/0`, `345/30/0`, `540/0/0`, com interseção da janela fixa. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_par_pelo_turno_p30.py:51, anexo x_5] | O Comercial já recorta intervalos recebidos. Falta entregar a janela pré-assinalada como desconto sem batida. **Fica na obra.** [app/ponto/motor_calculo_v2.py:2134–2142,3525–3551] |
| p36 `pausa_batida_de_45_min...` | `T=675, devido=60, gozado=45, I=15` em ambas as flags. [app/docs/LEIS.md:80] | 12x36 e Comercial atingem `I=15` se entregues um par e um vão de 45. A rota Partido deve provar os mesmos totais pela geometria disponível. **Fica na obra** como controle da pausa. **Lista ao DP** para o subcaso que exige C9 e par único. [app/ponto/motor_calculo_v2.py:3072–3093,3269–3295,3533–3551] [x_1_aval.txt:1] |
| p36 `pausa_cadastrada_so_por_duracao...` | `False` pré-assinalado `660/60/0`. `True` com supressão comprovada `720/0/60`. As duas figuras têm `intervalos_do_motor=()`. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_par_pelo_turno_p36.py:118, anexo x_5] | O escritor ignora a flag e caminha para o segundo resultado nas duas figuras. **Fica na obra.** [app/ponto/motor_calculo_v2.py:925–935,3072–3093] |
| `test_l131_publica_os_30_min_apos_o_ultimo_vao` | `T=240/105/135`, `I=0/0/30`. [app/docs/LEIS.md:154] | Mesma divergência do caso 15. Repetir pela porta real sem HE por jornada. **Fica na obra.** [app/ponto/motor_calculo_v2.py:3253–3295] |
| p27 `he_com_pausa_suprimida_sem_indenizacao...` | O método antigo esperava acusar `HE=60, teto=0` com `intra_suprimida=60` e `I=0`. [app/folha/tests/test_par_pelo_turno_p27.py:9, anexo x_5] | O vigia atual soma I e pula o dia se I é zero. A regra de intervalo fecha o caso pré-assinalado pelo desconto na origem. O pedido de mudar o vigia para consumir supressão sem I **volta ao chat** se ainda houver HE indevida após o desconto. [app/docs/LEIS.md:79,82] [app/folha/porta_export.py:344–367] |
| `test_janela_pre_assinalada_com_cadastro_false` | `devido/D/T/I/HE=60/60/660/0/0`. [app/docs/LEIS.md:79,82] | O teste vizinho da main espera I de 60 sem batida e HE zero. **Fica na obra.** [app/ponto/tests/test_he_intra_dobrada.py:77–87] | [nao verificado]
| `test_sem_pausa_com_cadastro_false_nao_indeniza` | `devido/I=60/0` se houver pré-assinalação válida. [app/docs/LEIS.md:79,82] | O controle atual desse cenário exige I positiva. **Fica na obra.** [app/ponto/tests/test_bug100_intra_da_autoridade.py:128–136] |
| `test_lavra_zero_intra_com_cadastro_false` | `DiaPago.motor.horas_intra_indenizada=0` no dia pré-assinalado. [app/docs/LEIS.md:79,82] | A lavra soma I do período, portanto reproduz o erro do escritor. **Fica na obra** como prova de ponta a ponta. [app/ponto/services/dia_pago.py:197–210,228–240] |
| `test_pausa_pre_assinalada_sai_do_noturno...` | Janela de pausa dentro da noturna `N/D/I=360/60/0`. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_noturno_desconta_intervalo.py:50–62] | O controle atual mede `420` quando não há batida de pausa. **Fica na obra.** [app/ponto/tests/test_noturno_desconta_intervalo.py:57–62] |
| `test_dobra_com_cadastro_false_desconta_pausa_sem_indenizar` | `D/I=60/0` e `HE100 noturna=8 h` na fixture histórica. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_v3_dobra_split_noturno_porta.py:97, anexo x_5] | Pode haver coincidência de rubrica com desconto e I errados. O teste vizinho sem batida retira 60 como **suprimido** da dobra. **Fica na obra.** [app/ponto/tests/test_v3_dobra_split_noturno_porta.py:85–94] [app/ponto/motor_calculo_v2.py:1994–2015] | [nao verificado]
| `test_V1_cadastro_false_dobra_sem_indenizar` | `540−60=480` trabalhados, `HE100 feriado=8 h`, `I=0`. [app/docs/LEIS.md:79,82] [app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:381, anexo x_5] | O controle atual passa com `540` trabalhados, `480` de HE100 e `60` de I. **Fica na obra.** [app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:367–378] |
| `test_12x36_em_dobra_com_cadastro_false_tem_intra_zero` | `devido/suprimido/I=60/0/0` com pré-assinalação válida. [app/docs/LEIS.md:79,82] | A dobra consome I já gravada pelo 12x36. **Fica na obra.** [app/ponto/motor_calculo_v2.py:1994–2015,3072–3093] |
| `test_o_cadastro_false_chega_sem_indenizacao_somente_no_dia_dele` | Nas duas fatias da fixture, `I=0/2 h`, cada qual com seu cadastro. [app/docs/LEIS.md:71,79] [app/ponto/tests/test_s5b_vinculo_do_dia_efeito.py:110, anexo x_5] | O calculador seleciona o vínculo por dia, mas ainda deriva a indenização por mínimo e gozo. **Fica na obra** como controle contra vazamento da régua da última fatia. [app/ponto/calculador/alimentacao.py:492–502] [app/ponto/calculador/regras.py:850–865] |

Controles adicionais do complemento L‑031, com pausa julgada e ambas as flags. `60/20 → 40` já bate no ramo de par longo e deve entrar como regressão. `30/20 → 10` com ajuste válido pode hoje virar `40` pelo piso aplicado sobre o cadastro. `60/50 → 10` hoje vira `0` pelo corte de 10 min. Os dois últimos **ficam na obra**. O piso que o pareador usa para **reconhecer** um vão curto é outra decisão. O corte mandou medir esse universo e preservar o piso nesta obra. [app/docs/LEIS.md:80] [app/ponto/motor_calculo_v2.py:69,2077–2084,3075–3092] [app/ponto/turnos.py:482,527] [app/docs/PROMPTS.md:3709,3715] [nao verificado]

## 2. Controle 540/0/540 pela porta real

São os dois pares `20/11 22:00 → 21/11 02:00` e `21/11 06:00 → 11:00`, com virada em 21/11. Os três resultados são **comp. 11, comp. 12 e janela conjunta**. O teste exige também as pontas e o dia publicado de cada par. A fixture sem células reproduz as duas direções do controle histórico. A apuração vai por `apurar_por_fatia`, usada pelo fechamento, com a fábrica real `get_motor_cct`, vínculos do ORM e batidas persistidas pela porta de semeadura de teste. [app/ponto/tests/test_ramo2_heranca_vao.py:397–451] [app/ponto/services/fechamento.py:935–967] [app/ponto/registro_batida.py:458–480] [nao verificado]

No ambiente da suíte, com o PostgreSQL de teste `juliani_db_test` disponível e as credenciais `DB_USER` e `DB_PASSWORD` da suíte, cole o bloco a partir da raiz da cópia. O runner usa um banco descartável com nome próprio. A conexão, as migrations e a execução do roteiro estão [nao verificado]. [app/config/settings/ci.py:6–18,35–41] [nao verificado]

```bash
cd app
DB_HOST=juliani_db_test REGUA_DB="test_intervalo_540_$$" \
DJANGO_SETTINGS_MODULE=config.settings.ci python -B - <<'PY'
from datetime import date, datetime, time

import django
django.setup()

from django.test import TestCase
from django.test.runner import DiscoverRunner
from colaboradores.models import Colaborador, Empresa, Posto, Praca
from core.regua_cct import get_motor_cct
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo
from escala.models import EscalaColaborador, TipoEscala
from ponto.janelas import periodo_apuracao
from ponto.motor_calculo_v2 import localizar
from ponto.registro_batida import semear
from ponto.services.fechamento import apurar_por_fatia
from ponto.turnos import batidas_apuraveis

D = date(2026, 11, 20)
D1 = date(2026, 11, 21)
NOV = periodo_apuracao(11, 2026, 21)
DEZ = periodo_apuracao(12, 2026, 21)
TOTAL = (NOV[0], DEZ[1])

def instante(dia, hora):
    return localizar(datetime.combine(dia, time.fromisoformat(hora)))

class Virada540(TestCase):
    def test_troca_nas_duas_direcoes(self):
        empresa = Empresa.objects.create(
            razao_social="Ensaio 540", cnpj="11222333000424",
            dia_inicio_competencia=21, janela_he_ativa=False,
        )
        praca = Praca.objects.create(nome="Ensaio 540")
        posto = Posto.objects.create(nome="Ensaio 540", praca=praca, empresa=empresa)
        # Cadastros sintéticos sem pausa, como no controle de herança.
        noturno, diurno = TipoEscala.objects.bulk_create([
            TipoEscala(
                codigo=codigo, descricao=codigo, tipo_base="12x36",
                tipo_ciclo="12x36", hora_inicio=time.fromisoformat(inicio),
                hora_fim=time.fromisoformat(fim), minutos_jornada=720,
                intervalo_modo="duracao", intervalo_duracao_min=0,
            )
            for codigo, inicio, fim in (
                ("ENSAIO-540-N", "19:00", "07:00"),
                ("ENSAIO-540-D", "06:00", "11:00"),
            )
        ])
        marcas = (
            (instante(D, "22:00"), "E"), (instante(D1, "02:00"), "S"),
            (instante(D1, "06:00"), "E"), (instante(D1, "11:00"), "S"),
        )
        esperados = [
            (marcas[0][0], marcas[1][0], D, 240),
            (marcas[2][0], marcas[3][0], D, 300),
        ]

        for nome, antigo, novo, cpf in (
            ("noturno→diurno", noturno, diurno, "[cpf]"),
            ("diurno→noturno", diurno, noturno, "[cpf]"),
        ):
            with self.subTest(direcao=nome):
                colab = Colaborador.objects.create(
                    nome="Ensaio " + nome, cpf=cpf, empresa=empresa, posto=posto,
                    situacao="ativo", data_admissao=NOV[0],
                )
                EscalaColaborador.objects.create(
                    colaborador=colab, posto=posto, tipo_escala=antigo,
                    data_inicio=NOV[0], data_fim=D, ativa=False,
                    data_ancora_colaborador=D,
                )
                EscalaColaborador.objects.create(
                    colaborador=colab, posto=posto, tipo_escala=novo,
                    data_inicio=D1, ativa=True, data_ancora_colaborador=D1,
                )
                semear([
                    dict(colaborador=colab, timestamp=ts, tipo=tipo,
                         origem="app", aprovada=True)
                    for ts, tipo in marcas
                ], comando="ensaio_intervalo_540")

                lote = list(batidas_apuraveis(colab))
                vinculos = escalas_do_periodo(colab.pk, *TOTAL)
                celulas = celulas_do_periodo([colab.pk], *TOTAL)
                self.assertEqual(4, len(lote))
                self.assertEqual(2, len(vinculos))
                self.assertFalse(celulas, "A fixture sem DNA ganhou células")

                def montar(vinculo, inicio, fim):
                    motor = get_motor_cct(
                        colab, inicio, tipo_escala=vinculo.tipo_escala, feriados=set(),
                    )
                    motor.celulas_alimentadas = celulas
                    return motor

                linhas = []
                for janela, comp in ((NOV, (2026, 11)), (DEZ, (2026, 12)), (TOTAL, None)):
                    resultado = apurar_por_fatia(
                        colab, *janela, lote, vinculos, celulas, montar,
                        competencia=comp, carregar_bordas_da_geometria=True,
                    ).resultado
                    pares = sorted(resultado.periodos + resultado.periodos_ft,
                                    key=lambda par: par.entrada)
                    linhas.append([
                        (par.entrada, par.saida, resultado.dia_da_jornada.get(id(par)),
                         par.minutos_trabalhados)
                        for par in pares if par.saida is not None
                    ])
                totais = tuple(sum(linha[3] for linha in janela) for janela in linhas)
                print(nome, totais, linhas, flush=True)
                self.assertEqual((540, 0, 540), totais)
                self.assertEqual([esperados, [], esperados], linhas)

raise SystemExit(bo

[truncado em 20000 de 31951 caracteres]

## 17/12 14:41 · sessao cd6c110beef5 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir a seleção das fatias, a carga de folgas e o alcance do except | onde: app/ponto/services/esmeril_espelho.py:188

## BLOQUEIO

1. **Um candidato da borda pode virar dono de dias sem vínculo.** O Esmeril inclui no `mais=` as geradoras do pad. Um vínculo desativado sem `data_fim`, citado só por uma célula da borda, entra por essa via. Se dentro da janela houver célula sem geradora e nenhum dia com dono, `apurar_por_fatia` usa o intervalo inteiro da fatia, pois `_julgados` fica vazio. A base, sem vínculo no fim, pulava o motor. A mesma guarda permite que duas vigências sobrepostas recebam as mesmas batidas quando nenhuma célula atribui os dias. A composição concatena os períodos, e A6 pode contar a mesma data duas vezes. `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:188`, `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:213`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:297`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/fechamento.py:423`, `app/ponto/services/esmeril_espelho.py:88`, anexo `x_1_diff.patch`.

2. **A carga de folgas pode mudar A1 e A6 com vínculo único e sem feriado.** A folha e a base deixam a busca da folga mais próxima consultar datas fora da janela. O mapa novo só carrega os meses do pad. Exemplo pela regra do código, com um único 12x36, janela começando em 03/12, dias 03, 05 e 07 sem célula e folgas em 30/11 e 29/12. A busca direta escolhe 30/11 e classifica os três dias como trabalho. A carga nova começa em 01/12, escolhe 29/12 e classifica os três como folga. Isso move os períodos para `periodos_ft`, que A1 e A6 deixam de fora. `app/ponto/services/esmeril_espelho.py:121`, `app/ponto/services/esmeril_espelho.py:202`, `app/ponto/turnos.py:1848`, `app/escala/alimentacao.py:83`, `app/escala/models.py:1419`, `app/escala/models.py:1490`, `app/ponto/services/fechamento.py:959`, `app/ponto/motor_calculo_v2.py:2731`, `app/ponto/motor_calculo_v2.py:2776`, `app/ponto/services/esmeril_espelho.py:218`.

3. **O `except` ganhou operações que podem apagar A1 e A6 da janela inteira.** Na base, a resolução do vínculo final, o acesso a `ec.tipo_escala` na guarda e a consulta de batidas ficavam fora. Na cópia, a carga de células, a busca de vínculos e a consulta inicial de batidas continuam propagando erro. O acesso ao tipo que passou para dentro de `apurar_por_fatia`, a carga de feriados e folgas, a preparação das atas e a composição agora caem no `except`. Uma falha numa fatia posterior também descarta os sinais das fatias anteriores. O erro no motor e na ausência inteira já era tolerado. `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:188`, `app/ponto/services/esmeril_espelho.py:196`, `app/ponto/services/esmeril_espelho.py:215`, `app/ponto/services/fechamento.py:334`, `app/ponto/services/fechamento.py:404`, anexo `x_1_diff.patch`.

## FILA

1. **Data publicada e recorrência.** A1 e A6 continuam exibindo a data civil da entrada. A6 continua contando períodos, inclusive mais de um na mesma data. A composição disponibiliza `dia_da_jornada`, e a L-085 define a jornada pelo dia de início. A extração de `_sinais_do_motor` preservou a regra anterior. `app/ponto/services/esmeril_espelho.py:79`, `app/ponto/services/fechamento.py:434`, `app/docs/LEIS.md:119`, anexo `x_1_diff.patch`.
2. **Último segundo da borda.** O Esmeril continua incluindo frações de segundo após `23:59:59` no dia seguinte ao fim. A folha encerra em `23:59:59`. Impacto observado em A1/A6 [nao verificado]. `app/ponto/services/esmeril_espelho.py:192`, `app/ponto/janelas.py:12`, `app/ponto/turnos.py:3022`, anexo `x_1_diff.patch`.
3. **Teto de SQL por pessoa e efeito na frota** [nao verificado]. A sonda do anexo `x_3_entrega.md` mediu chamadas simuladas. A lavra executa a entrada completa dentro do laço de colaboradores. `app/ponto/tests/test_esmeril_regua_por_dia.py:93`, `app/ponto/services/esmeril_espelho.py:258`.

## Alimentação e comportamento

| Campo | Comparação com a folha |
|---|---|
| Células e vínculos | A folha usa o envelope da frota, com geradoras da janela individual em `mais=`. O Esmeril carrega uma pessoa em `ini−2…fim+1`, recorta as células da fatia para `ini…fim` e entrega o mapa ampliado ao motor e à geometria. A folha liga `carregar_bordas_da_geometria`; o Esmeril resolve as bordas com o mapa e os candidatos já carregados. O DNA pode mudar o pareamento e, portanto, A1/A6. `app/ponto/services/fechamento.py:814`, `app/ponto/services/fechamento.py:865`, `app/ponto/services/fechamento.py:965`, `app/ponto/services/fechamento.py:266`, `app/ponto/services/esmeril_espelho.py:121`, `app/ponto/services/esmeril_espelho.py:188`, `app/ponto/motor_calculo_v2.py:970`. |
| Folgas | O Esmeril injeta o mapa mensal. A folha deixa o motor consultar sob demanda. A diferença de alcance muda a classificação no caso do bloqueio 2. `app/ponto/services/esmeril_espelho.py:202`, `app/ponto/services/esmeril_espelho.py:209`, `app/ponto/services/fechamento.py:959`, `app/escala/models.py:1490`. |
| Feriados | Ambos usam `feriados_do_colab`, pelo posto do vínculo de cada dia. A folha reaproveita as linhas de feriado do envelope e resolve seus candidatos. O Esmeril carrega as linhas de `ini−1…fim+1` e passa os candidatos e as células do pad. A diferença de universo pode aparecer na borda. `app/core/feriados.py:124`, `app/core/feriados.py:150`, `app/ponto/services/fechamento.py:804`, `app/ponto/services/fechamento.py:859`, `app/ponto/services/esmeril_espelho.py:200`. |
| Ausências, previstos e justificativas | A ausência inteira abonada vem da mesma cobertura `para='folha'` e zera a pontualidade nos dois caminhos. A folha também fornece justificativas aprovadas, efeitos de supressão e datas previstas. As justificativas entram no DSR. O conjunto de previstos também pode interferir no ramo de folga semanal sem resposta direta do vínculo. Nos vínculos comuns, trabalho ou folga vem de `eh_dia_trabalho`. Diferença observada em A1/A6 por essas listas [nao verificado]. `app/ponto/turnos.py:2813`, `app/ponto/turnos.py:2827`, `app/ponto/services/fechamento.py:871`, `app/ponto/services/fechamento.py:904`, `app/ponto/services/fechamento.py:935`, `app/ponto/motor_calculo_v2.py:1056`, `app/ponto/motor_calculo_v2.py:1187`, `app/ponto/motor_calculo_v2.py:2731`, `app/ponto/motor_calculo_v2.py:2874`. |
| CCT e memos | Ambos montam o motor pelo tipo e pela data inicial da fatia e chamam `exige_memos` antes de alimentar. A porta confere os atributos. `autoridade_do_periodo` acrescentaria previstos, justificativas e o preenchimento antecipado dos memos de previsto e intervalo. `app/ponto/services/esmeril_espelho.py:205`, `app/ponto/services/fechamento.py:935`, `app/ponto/calculador/nucleo.py:478`, `app/ponto/services/espelho.py:1162`, `app/ponto/services/espelho.py:1191`. |
| Batidas | Ambos consultam `batidas_apuraveis`, excluem retratadas e carregam um dia civil de cada lado, com a diferença de frações de segundo já em fila. A porta reaplica o filtro em memória e recorta as batidas por dia local para cada fatia. `app/ponto/services/esmeril_espelho.py:192`, `app/ponto/services/fechamento.py:842`, `app/ponto/services/fechamento.py:252`, `app/ponto/services/fechamento.py:394`, `app/ponto/turnos.py:3014`. |

**Decisão de feriado.** Vale o item 2. As leis e cortes localizados tratam do dia de início da jornada e da precedência da dobra por ciclo. Nenhum deles contraria o feriado pelo vínculo do dia. A L-095 rege o dinheiro lavrado. A1/A6 são sinais diagnósticos. O anexo relata HE `30/30/30 → 30/510/30`, com perda de A6 no feriado municipal. Fora do feriado, além do bloqueio 2, um vínculo único iniciado dentro da janela muda a data da consulta CCT e deixa de apurar os dias anteriores à vigência. Efeito nominal desse segundo caso [nao verificado]. `app/docs/LEIS.md:115`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:632`, `app/ponto/services/esmeril_espelho.py:15`, `app/ponto/services/fechamento.py:278`, anexo `x_3_entrega.md`.

**Universo das células.** O filtro novo traz a mesma pessoa e preserva células com geradora nula. Depois do recorte inclusivo, há uma célula por pessoa e dia. A5, a medida de órfãs, A9 e A2/A8 recebem os mesmos dias e a mesma chamada de turnos. `so_escala` conserva o filtro direto e retorna antes das novas cargas. `app/escala/alimentacao.py:75`, `app/escala/models.py:1831`, `app/escala/models.py:1975`, `app/ponto/services/esmeril_espelho.py:66`, `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:145`.

**Encerrado, LIMBO e intermitente.** Um vínculo encerrado com data de fim dentro da janela pode gerar A1/A6 nos dias da sua vigência. Na base, sem vínculo no dia final, esses sinais ficavam ausentes. Encerrado antes da janela é pulado. Sem vínculo válido em dia algum, vale a ressalva do bloqueio 1. A11 continua vindo do LIMBO no dia final, inclusive sem célula, e LIMBO por si só não impede o motor. A fatia intermitente usa `MotorIntermitente`, que apura o par sem atraso ou HE por estouro de jornada. Na base, se o vínculo final fosse de outro ciclo, o tipo final julgava também os dias intermitentes. A lavra da frota exige vínculo vigente hoje. `app/ponto/services/esmeril_espelho.py:114`, `app/ponto/services/esmeril_espelho.py:188`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:314`, `app/ponto/motor_calculo_v2.py:3868`, `app/colaboradores/queries.py:50`, anexo `x_1_diff.patch`.

**Consumidores.** O copiloto calcula o retrato individual e lê a lavra para a frota. Tela e PDF do Cadastro x Realidade exibem os sinais da lavra, e a prévia do DP inclui seus códigos no texto de cadastro. A lavra grava diagnóstico em snapshot e arquivo. A1/A6 não entram nas pautas automáticas nem no juiz do 100% da folga, que lê A2/A8. Há efeito indireto possível: se A1/A6 forem os únicos sinais, sua presença pode fazer a lavra gerar proposta. Aplicá-la requer POST de gestor, que grava o vínculo, regenera células e pode disparar recálculo. `mensageria/nucleo/ferramentas.py:1043`, `app/api/views_mensageria.py:1808`, `app/escala/views.py:526`, `app/escala/services/cadastro_realidade.py:1141`, `app/chamados/services/validacao.py:1349`, `app/ponto/services/esmeril_espelho.py:268`, `app/ponto/services/esmeril_espelho.py:350`, `app/ponto/services/pautas_do_esmeril.py:15`, `app/escala/services/escala_certa.py:42`, `app/escala/views.py:489`, `app/colaboradores/services/vinculo.py:324`, `app/ponto/portas/celula.py:554`.

**Custo por pessoa.** A consulta inicial de vínculo em A11 custa 2–3 SQL nos dois lados. A carga inicial de células continua sendo uma consulta. No caminho completo, a segunda resolução de vínculo no fim, de 2–3 SQL, dá lugar à carga de candidatos do período, de 1–2. Com candidatos, entram um lote de feriados e um de folgas. A fábrica CCT passa de uma montagem para uma por fatia e ainda consulta o switch a cada montagem. Previsto e intervalo ainda podem buscar colaborador e vínculo por dia. O anexo mediu células `11→2`, feriados `6→1` ou `15→1`, fábrica CCT `1→1` ou `1→2`. O laço da frota multiplica o custo por pessoa e pode chamar o propositor quando sobra algum sinal. `app/escala/alimentacao.py:75`, `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:301`, `app/ponto/services/esmeril_espelho.py:188`, `app/core/feriados.py:157`, `app/core/regua_cct.py:441`, `app/ponto/motor_calculo_v2.py:1410`, `app/ponto/motor_calculo_v2.py:1493`, `app/ponto/services/esmeril_espelho.py:258`, anexo `x_3_entrega.md`.

## REDs e selos

| Teste | O que a falha demonstra | [nao verificado]
|---|---|
| Tipos diferentes | A6 na base já tinha as mesmas datas. O RED exige os tipos e períodos certos. M03 derruba também o sinal quando o limiar passa a valer por fatia. `app/ponto/tests/test_esmeril_regua_por_dia.py:135`, anexos `x_3_entrega.md` e `x_5_red_c2.txt`. |
| Mesmo tipo, fases diferentes | A1 agrega três saídas antecipadas de duas fases. Vínculo final e limiar por fatia quebram a expectativa. `app/ponto/tests/test_esmeril_regua_por_dia.py:147`, anexo `x_5_red_c2.txt`. |
| CCT no corte | M02 usa a data inicial errada e volta a gerar A6, conforme a entrega. A CCT do teste é simulada. `app/ponto/tests/test_esmeril_regua_por_dia.py:78`, `app/ponto/tests/test_esmeril_regua_por_dia.py:159`, anexos `x_3_entrega.md` e `x_5_red_c2.txt`. |
| Virada na volta da pausa | O RED cobra um período de 660 min no vínculo antigo. M05 volta a separar 570 e 90 min segundo a entrega. `app/ponto/tests/test_esmeril_regua_por_dia.py:170`, anexos `x_3_entrega.md` e `x_5_red_c2.txt`. |
| Buraco de duas horas | M04 inclui o par. A asserção que morde é a ausência de períodos. A1/A6 já ficavam vazios com um único par. `app/ponto/tests/test_esmeril_regua_por_dia.py:180`, anexos `x_3_entrega.md` e `x_5_red_c2.txt`. |
| Vínculo único | É controle verde na base e na candidata. A fixture fornece folgas e feriados vazios. `app/ponto/tests/test_esmeril_regua_por_dia.py:93`, `app/ponto/tests/test_esmeril_regua_por_dia.py:189`, anexo `x_3_entrega.md`. |
| Intermitente | Cobra a classe do motor, os três períodos e a ausência de folga trabalhada. M01/M05 falham nesse contrato. `app/ponto/tests/test_esmeril_regua_por_dia.py:200`, anexo `x_5_red_c2.txt`. |

Os testes antigos do Esmeril usam registros ORM e exercitam a entrada real, sem mock de `get_motor_cct` ou `batidas_apuraveis`. Os REDs novos simulam as portas de origem. O mock de batidas aceita também a chamada `batidas=` que a composição passou a fazer. Faltou um mutante que retire o feriado local mantendo a apuração por fatia, com um RED de vínculo único que exija a divergência aprovada. Faltaram também casos para folga mais próxima fora da carga, geradora apenas no pad e erro de carga dentro do `except`. `app/ponto/tests/test_esmeril_espelho.py:21`, `app/ponto/tests/test_esmeril_espelho.py:48`, `app/ponto/tests/test_esmeril_regua_por_dia.py:64`, `app/ponto/tests/test_esmeril_regua_por_dia.py:93`, `app/ponto/services/esmeril_espelho.py:188`, `app/ponto/services/esmeril_espelho.py:200`.

O anexo da c2 registra 32 testes verdes e o mutante que repõe o Esmeril no censo S3 falhando no selo da lista. O anexo da c3 registra 65 testes verdes e a volta do registro antigo falhando no contrato por sítio. A árvore traz `_sinais_do_motor` nos registros, com duas ocorrências B1. Falha isolada ao reverter apenas o registro B1, execução independente da suíte, identidade Git do hash nesta cópia e alcance em produção [nao verificado]. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:262`, `app/ponto/tests/test_contract_no_batida_date.py:364`, `app/ponto/tests/test_contract_no_batida_date.py:466`, `app/core/tests/test_medida_turno_do_par.py:240`, `app/core/tests/test_medida_turno_do_par.py:305`, anexos `x_5_red_c2.txt` e `x_9_red.txt`.

## 17/12 14:40 · sessao ca132aaa2d94 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar matriz e RED completos | onde: bin/codex_runner_compara.py:551

O diff está na cópia, sobre `2b99ef7aa4a12b6ffbe5cb2e875bf8969cd888ee`. Só `bin/codex_runner_compara.py` foi alterado. `git diff --check` passou. Juízes novos 0, `padrao=n/a (instrumento)`. [bin/codex_runner_compara.py:874](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:874)

| Controle | Antes | Cura e mutante |
|---|---|---|
| Executor | A recusa vinha depois de o substituto gravar a sentinela. | A cura devolveu `EXECUTOR_NAO_PROVADO` com a sentinela ausente. Antecipar a execução no mutante voltou a gravá-la, com a mesma recusa. [bin/codex_runner_compara.py:979](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:979) |
| Pasta fora do Git | O comparador tentava criar a fixture. | Com teto de descoberta Git na sonda, foram 47 `NAO EXECUTADO`, zero divergências e rc 3 antes da fixture. A seleção de dois casos produziu duas recusas. Remover a checagem do destino voltou a atingir a criação da fixture. [bin/codex_runner_compara.py:774](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:774) |
| Replay | A chamada direta do controle antigo podia parar em `REPLAY_SEM_TIMEOUT`. | Sob timeout próprio, a guarda recusou sem resposta nem registro. Remover a checagem de `-o` gravou a resposta no destino descartável e registrou uma chamada, com stdout, stderr e rc esperados. [bin/codex_runner_compara.py:963](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:963) |
| `LOGD` | O mutante chegava a `pergunta ilegivel`, rc 2, sem escrita. | A sonda de confinamento recusou sem efeitos. Com pergunta válida, estado preparado e falso de quota, trocar o confinamento por mera resolução de caminho fez o mutante gravar `limite.log`, registrar uma chamada e sair rc 75. [bin/codex_runner_compara.py:972](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:972) |
| Tipo do artefato | O runner que plantava um diretório `exec.jsonl` saía `IGUAL`. | Com `lstat`, saiu `DIVERGENTE` em `ausencia de exec.jsonl`, rc 2 e zero chamadas nos dois lados. Voltar a tratar o diretório como ausência restaurou `IGUAL`. `falha_abre_limite` exige o diretório plantado nos dois lados. [bin/codex_runner_compara.py:422](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:422) [bin/codex_runner_compara.py:986](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:986) |
| Configuração do replay | `caso.json` tinha chaves extras. | A cura gravou só `texto`, `falha`, `jsonl`, `stderr` e `bruto`. Reintroduzir `nome` quebrou o contrato das chaves e preservou o replay observado. [bin/codex_runner_compara.py:248](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:248) [bin/codex_runner_compara.py:967](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:967) |

As sondas de replay e `LOGD` usaram fixtures direcionadas. A matriz, os controles integrados e o par real `abriu`/`fechou` da fixture ficam **[nao verificado]**. O comparador emite `VAGA` com o caminho do `vagas.log` da fixture e as linhas filtradas pela obra e pelo PID do wrapper. [bin/codex_runner_compara.py:477](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:477) [bin/codex_runner_compara.py:604](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:604)

Da raiz da worktree, rode a matriz e depois o RED. `--red` emite os patches dos mutantes. [bin/codex_runner_compara.py:570](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:570) [bin/codex_runner_compara.py:1055](/home/ronald/wt-codex-esmeril-da-fabrica-134517/bin/codex_runner_compara.py:1055)

```bash
pasta=$(mktemp -d -p app sombra-XXXXXX)
args=(--pasta "$pasta" --wrapper bin/codex_pergunta.sh --runner bin/codex_runner.py)
PYTHONDONTWRITEBYTECODE=1 python3 -B bin/codex_runner_compara.py "${args[@]}"
PYTHONDONTWRITEBYTECODE=1 python3 -B bin/codex_runner_compara.py "${args[@]}" --red
rmdir -- "$pasta"
```

## 17/12 14:38 · sessao 2bbc6587a6dd · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: achado | proximo: preparar o julgamento diário pela régua do Sindicato e medir a comp. 11 na sombra | onde: app/core/regua_cct.py:374

O aval retira a espera pela PAR e mantém a dependência da INTERVALO na valoração da pausa. O escopo abaixo parte dos caminhos da cópia. A identidade Git do hash informado e os resultados de execução estão [nao verificado]. `x_1_aval.txt:1`, `app/ponto/motor_calculo_v2.py:2663`, `app/docs/RELATO.md:6008`

## 1. Quem lê o cadastro e quem usa constante

| Sítio | Leitura na cópia |
|---|---|
| Cadastro | O modelo declara os dois campos e lê ambos no `clean`. O formulário exibe os valores. A view recebe o POST, grava e lê o antes/depois na trilha. `app/core/models.py:59`, `app/core/models.py:81`, `app/templates/core/config/sindicato_form.html:63`, `app/templates/core/config/sindicato_form.html:68`, `app/core/views_config.py:220`, `app/core/views_config.py:235`, `app/core/views_config.py:283`, `app/core/views_config.py:305`, `app/core/views_config.py:324`, `app/core/views_config.py:339` |
| Régua CCT | `regua_para` lê os dois campos via `_CAMPOS` e `getattr`, resolve vínculo, empresa, praça e aplicação vigente na data consultada. O piso central é `5/10`. `get_motor_cct` descarta esses dois valores ao montar o motor. A consulta direta do TXT extrai apenas a dobra de feriado. `app/core/regua_cct.py:45`, `app/core/regua_cct.py:54`, `app/core/regua_cct.py:74`, `app/core/regua_cct.py:210`, `app/core/regua_cct.py:231`, `app/core/regua_cct.py:328`, `app/core/regua_cct.py:353`, `app/core/regua_cct.py:366`, `app/core/regua_cct.py:374`, `app/core/regua_cct.py:449`, `app/core/regua_cct.py:458`, `app/folha/export.py:380` |
| Pontualidade | `aplicar_tolerancia` usa **10 por marca**, nas duas pontas. Chegam ali o caminho comum de Comercial e 12x36 com escala, o Partido e a V3. Os **20 diários** de conformidade têm declaração e selo de orfandade. `app/ponto/motor_calculo_v2.py:60`, `app/ponto/motor_calculo_v2.py:61`, `app/ponto/motor_calculo_v2.py:2259`, `app/ponto/motor_calculo_v2.py:2261`, `app/ponto/motor_calculo_v2.py:2470`, `app/ponto/motor_calculo_v2.py:3368`, `app/ponto/motor_calculo_v2.py:3600`, `app/ponto/motor_calculo_v2.py:3856`, `app/ponto/calculador/regras.py:114`, `app/ponto/calculador/regras.py:274`, `app/ponto/calculador/periodo.py:468`, `app/ponto/tests/test_o280_bateria_da_lei.py:669` |
| HE | **10 min** no 12x36, no Partido diário, no Comercial mensal e nos dois caminhos da V3. O Partido semanal faz **10 × dias apurados**. O Comercial avulso usa excedente positivo sem esse corte, antes da reapuração mensal. O calendário aplica novamente o corte fixo ao selo de HE. `app/ponto/motor_calculo_v2.py:51`, `app/ponto/motor_calculo_v2.py:3156`, `app/ponto/motor_calculo_v2.py:3436`, `app/ponto/motor_calculo_v2.py:3464`, `app/ponto/motor_calculo_v2.py:3578`, `app/ponto/motor_calculo_v2.py:3625`, `app/ponto/motor_calculo_v2.py:3706`, `app/ponto/calculador/periodo.py:412`, `app/ponto/calculador/regras.py:872`, `app/colaboradores/services/calendario.py:73`, `app/colaboradores/services/calendario.py:781`, `app/colaboradores/legenda_calendario.py:12` |
| Grade, defesa, frase e lote | A grade e o leitor da célula pintam pelo `status_do_delta`. A defesa da volta da pausa usa o mesmo 10 e participa da escolha do marco no motor e na V3. A frase da folha e o lote seguro comparam o próprio delta com o mesmo 10. `app/escala/utils.py:307`, `app/escala/utils.py:328`, `app/escala/utils.py:689`, `app/escala/services/leitor_celula.py:115`, `app/escala/regua_defesa.py:485`, `app/escala/regua_defesa.py:490`, `app/ponto/motor_calculo_v2.py:2361`, `app/ponto/calculador/regras.py:219`, `app/chamados/rotulos.py:133`, `app/chamados/rotulos.py:154`, `app/chamados/rotulos.py:169`, `app/chamados/services/validacao.py:1244`, `app/chamados/services/validacao.py:1259`, `app/chamados/services/validacao.py:1270`, `app/chamados/services/validacao.py:1316` |

Também há limites próprios de **classe A/B** (`5`), **gravidade visual e raio de atribuição** (`90`), **intra** (`10`), **janela de HE** (cadastro da empresa) e **comparação numérica de artefatos**. O acoplamento da conformidade à escolha de marco merece atenção porque a escolha do papel tem de preceder o julgamento da tolerância. `app/chamados/juizes.py:2161`, `app/chamados/juizes.py:2167`, `app/escala/utils.py:307`, `app/escala/utils.py:660`, `app/escala/utils.py:707`, `app/ponto/motor_calculo_v2.py:65`, `app/ponto/motor_calculo_v2.py:69`, `app/ponto/motor_calculo_v2.py:3084`, `app/ponto/motor_calculo_v2.py:3289`, `app/ponto/motor_calculo_v2.py:3541`, `app/ponto/calculador/periodo.py:331`, `app/ponto/calculador/regras.py:827`, `app/ponto/calculador/regras.py:863`, `app/colaboradores/models.py:69`, `app/ponto/janela_he.py:197`, `app/folha/porta_export.py:150`, `app/folha/porta_export.py:281`, `app/ponto/portas/regen_exportada.py:342`

## 2. Menor desenho e linhas de `!`

**Uma consulta por colaborador e dia de jornada, um julgamento por conjunto de marcas.** A fábrica entrega ao motor um resolvedor por dia que chama `regua_para` e carrega os dois limites e a fonte. A própria régua resolve valor ausente pelo piso legal. O motor reúne as variações das marcas com papel confirmado, soma seus valores absolutos e perdoa se cada marca e o total couberem nos limites. Ultrapassado qualquer limite, considera a variação integral pela sua natureza. A L-093 limita o desconto, a L-097 decide a janela e a semana reconcilia dias já julgados. Dia incerto fica sem julgamento de tolerância. `app/core/regua_cct.py:45`, `app/core/regua_cct.py:297`, `app/core/regua_cct.py:374`, `app/docs/RELATO.md:1392`, `app/docs/RELATO.md:1393`, `app/docs/LEIS.md:113`, `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:3700`

O motor já tem o dia do juiz e a atribuição mensal, inclusive o tratamento da virada. A consulta deve distinguir o dia confirmado do fallback civil presente hoje. O fechamento e o espelho montam a régua no **início da fatia**, data que sozinha perde uma mudança de vigência dentro dela. Grade, frase, calendário e lote passam a consumir o julgamento cabível na porta que já usam. `app/ponto/motor_calculo_v2.py:1052`, `app/ponto/motor_calculo_v2.py:2663`, `app/ponto/motor_calculo_v2.py:2689`, `app/ponto/motor_calculo_v2.py:2743`, `app/ponto/services/fechamento.py:947`, `app/ponto/services/espelho.py:1161`, `app/docs/LEIS.md:60`

Os pontos de `!` em `app/ponto/motor_calculo_v2.py` são:

- **Entrada da régua e pontualidade.** Fábrica e construtor em `:3928`, `:3997` e `:841`. Comparação e chamada em `:2204`, `:2259`, `:2261`, `:2306`, `:2463`, `:2470` e `:3368`. Aplicar o julgamento diário antes da chamada ao teto já existente em `:3012` e nos fechamentos em `:3480` e `:3802`. `app/docs/PROMPTS.md:3636`, `CLAUDE.md:119`
- **Dia da jornada.** Entrega ordinária em `:2743`, chamada de crédito de par fechado com turno aberto em `:2838`, que já dispõe de `_d_a`, e chamadas de pontualidade com escala em `:3600` e `:3856`. O caminho avulso precisa explicitar o que recebeu de dia em `:1052`. `app/docs/PROMPTS.md:3698`, `app/docs/PROMPTS.md:3700`
- **HE.** Cortes em `:3156`, `:3436`, `:3464` e `:3706`, com a saída avulsa do Comercial em `:3578`. Os números fixos estão em `:51`, `:60` e `:61`. O aval registrado cobre os consumidores de tolerância no escopo e exige DIFF de sombra e opus. `app/docs/PROMPTS.md:3636`, `app/docs/PROMPTS.md:3700`

**Pela régua já recebida, não há caminho para completar a ligação sem tocar o motor.** Os quatro parâmetros existentes tratam de excedente, prorrogação, hora reduzida e feriado. A `Regua` da V3 leva previsto e intervalo. Nenhuma das duas consegue alterar as comparações fixas do motor. Dá para preparar o resolvedor, a bateria e a sonda antes da intervenção. `app/core/regua_cct.py:84`, `app/core/regua_cct.py:458`, `app/ponto/calculador/periodo.py:510`, `app/ponto/motor_calculo_v2.py:2259`, `app/ponto/motor_calculo_v2.py:3156`

## 3. Seis REDs e caso 13

Os valores da coluna “Na cópia” são inferências estáticas. Execução dos casos [nao verificado]. `app/ponto/motor_calculo_v2.py:2259`, `app/ponto/motor_calculo_v2.py:3464`

| Caso | Veredito sobre a main |
|---|---|
| **1. Marca e duas pontas** | **Fica.** Com `08:09 E / 16:51 S` contra `08:00–17:00`, a cópia perdoa as duas pontas nos dois cadastros. O gabarito é `5/10` → **9 atraso + 9 antecipada**, `10/20` → **0 + 0**, HE zero em ambos. `app/ponto/motor_calculo_v2.py:2259`, `app/ponto/motor_calculo_v2.py:2261`, `app/docs/PROMPTS.md:3636`, `app/docs/RELATO.md:1393` |
| **2. Soma diária e teto no Partido** | **Fica, com ajuste de fixture.** `4+4+4+0 = 12` rompe o limite diário. Com 476 de 480 trabalhados, o teto deixa **4 min de desconto e HE zero**. A cópia perdoa cada 4. Na fábrica, o vão original de 60 min cai no Comercial. Para exercitar o Partido real, usar, por exemplo, `08–12 / 14:10–18:10`, com `08:04 / 12:04 / 14:14 / 18:10`. `app/docs/RELATO.md:1393`, `app/docs/LEIS.md:113`, `app/escala/servico_jornada.py:159`, `app/ponto/motor_calculo_v2.py:3368`, `app/ponto/motor_calculo_v2.py:3962` |
| **3. Semanal e integralidade** | **Fica.** No ramo `semanal_44`, cinco dias de 528 min e sexta com `+15 / +3 / +7` dão **0/0/0** pelo teto fixo de 50. Com `5/10` e janela desligada, o gabarito é **15/0/7 min de HE50**. A fixture precisa selecionar de fato o Partido e a política semanal. `app/docs/RELATO.md:1391`, `app/docs/RELATO.md:1392`, `app/ponto/motor_calculo_v2.py:3405`, `app/ponto/motor_calculo_v2.py:3464`, `app/ponto/motor_calculo_v2.py:3962` |
| **4. Pendência pequena na virada** | **Muda a resposta.** Com janela vigente, saída ligada, piso da empresa **0**, sem extra declarada ou autorização, `D+1 07:08` contra `07:00` dá **8 min pendentes em D e HE automática zero** nos dois cadastros. A L-097 rege a pendência e a porta atual lê o espelho. Para provar a escolha entre a régua de D e a de D+1, usar um controle com janela desligada, com HE **0/8** num ramo elegível, ou um controle de pontualidade. `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/PROMPTS.md:32`, `app/ponto/janela_he.py:183`, `app/ponto/janela_he.py:197`, `app/ponto/services/espelho.py:746`, `app/folha/porta_export.py:187` |
| **5. Tela e lote com ocupante** | **Muda a prova.** Se o juiz confirma que `08:09` ocupa a entrada de `08:00`, o gabarito é **9 min** com `5/10`. Se corrige o papel, usa-se o marco desse papel. Se falta lastro, fica sem julgamento. A grade já recebe papéis do turno e pinta pelo delta fixo. Para o lote, testar uma proposta de `08:09` sem batida próxima que a vete por outro motivo. `app/escala/utils.py:307`, `app/escala/utils.py:617`, `app/ponto/juiz_batida.py:337`, `app/ponto/juiz_batida.py:348`, `app/chamados/services/validacao.py:1313`, `app/chamados/services/validacao.py:1327` |
| **6. Pausa** | **Sai dos REDs de entrega da TOLERANCIA e fica como controle.** Pré-assinalada de 60 min com flag `False` → **660/0/0** em trabalhado/HE/intra. Pausa batida de 50 min, fora de SDF → **670/0/10**. A cópia ignora a flag no cálculo e perdoa 10 min de supressão. A INTERVALO assume a cura. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:82`, `app/ponto/motor_calculo_v2.py:925`, `app/ponto/motor_calculo_v2.py:3072`, `app/ponto/motor_calculo_v2.py:3084` |
| **13. `08:09 E`** | **Fica como RED isolado.** Se ocupa a entrada de `08:00` e as outras marcações são exatas, o atraso esperado é **9** com `5/10` e **0** com `10/20`. O comparador atual dá **0** em ambos. O caso histórico registra `0 × 9`. Cadastro efetivo, demais marcas e resultado nesta cópia [nao verificado]. `app/docs/RELATO.md:2243`, `app/docs/PROMPTS.md:3756`, `app/ponto/motor_calculo_v2.py:2259` |

## 4. Roteiro da lista ao DP, competência 11

**A matriz histórica 4/6/8 está [nao verificado].** O dado fornece a faixa de 2 a 8 min e os três totais, sem as chaves, os predicados dos três recortes ou a foto usada. O DIFF anterior das empresas 2/3/4 é outra medição. O roteiro abaixo produz a lista atual e permite confrontar os três totais quando os recortes forem recuperados. `app/docs/RELATO.md:1800`, `app/docs/RELATO.md:1801`, `app/docs/RELATO.md:6008`, `app/docs/BACKLOG.md:3367`

1. **Fixar a comparação.** Usar a mesma restauração de sombra, o mesmo instante `agora`, a mesma lista de empresas e dois códigos identificados, main e candidata com a ligação ao cadastro. Se só houver main, medir o lado base. A comparação com `DiaPago` já lavrado é diagnóstico de apurado × gravado. A lista de impacto da ligação requer o lado candidato. Enumerar o universo com `universo_da_competencia(11, 2026, empresa_id)` e obter a janela por `janela_fechamento(11, 2026, empresa_id)`. `app/ponto/services/fechamento.py:505`, `app/ponto/services/fechamento.py:650`, `app/ponto/janelas.py:66`, `app/ponto/models.py:286`
2. **Capturar o cálculo real.** No Python da sonda, usar `unittest.mock.patch` em `ponto.calculador.regras.particionar_ft`. O wrapper chama o original, guarda `(resultado, particao)` por `colab.pk` em memória e devolve a partição intacta. Para cada empresa, chamar a porta abaixo. Conferir a cobertura do universo contra as capturas e marcar ausência explicitamente. O `diff_frota.medir` sozinho devolve totais mensais. `app/ponto/management/commands/diff_calculador.py:120`, `app/ponto/management/commands/diff_calculador.py:132`, `app/ponto/services/fechamento.py:627`, `app/ponto/services/fechamento.py:720`, `app/ponto/services/fechamento.py:1195`, `app/ponto/services/diff_frota.py:84`

   ```python
   mensal = recalcular_fechamento_mes(
       11, 2026, empresa_id=empresa_id, colaborador_ids=ids,
       somente_leitura=True, lavrar_dias_pagos=False,
       calcular_devido=True, retornar_objeto=True,
       propagar_falha=True, agora=agora,
   )
   ```

3. **Projetar por dia e rubrica.** Agrupar os períodos pelo `resultado.dia_da_jornada`. Para HE, levar HE50, HE100 normal e HE100 feriado, incluindo a dobra de `particao[1]` via `dobra_da_folga_feriado`. Os subconjuntos noturnos já fazem parte dos totais. Para 8069, obter o mapa `atraso_por_dia`, aplicar `creditos_por_dia` com `abater_no_proprio_dia` por chave de dia e compor com a antecipada via `rubrica_atraso_parcial`. O crédito vigente usa a data local da entrada. Registrar qualquer divergência dessa chave com o mapa de jornada. Converter horas em minutos e conferir a soma de cada evento contra `eventos_do_fechamento_da_competencia(mensal[pk])`, considerando o arredondamento mensal. Usar `_rubricas_map(empresa)` se o DP precisar dos códigos do catálogo. `app/ponto/services/dia_pago.py:197`, `app/ponto/services/dia_pago.py:261`, `app/ponto/services/dia_pago.py:291`, `app/ponto/services/credito_parcial.py:73`, `app/ponto/services/credito_parcial.py:91`, `app/folha/export.py:388`, `app/folha/export.py:400`, `app/folha/export.py:441`, `app/folha/export.py:1109`
4. **Emitir só a lista raspada.** Atribuir `colNN` pelo ordinal dos PKs ordenados no universo fixado e conferir o mesmo manifesto de universo nas duas passagens. O programa emite apenas registros estruturados com prefixo `SONDA11`, sob lista fechada de campos. Suprimir logs do Django e capturar exceções em código de erro fixo com saída diferente de zero, pois o envelope combina stdout e stderr. Rodar o mesmo arquivo regular, de propriedade do operador, uma vez em cada árvore. `bin/sonda_leitura.sh:66`, `bin/sonda_leitura.sh:84`, `bin/sonda_leitura.sh:232`, `bin/sonda_leitura.sh:239`, `bin/sonda_leitura.sh:241`

   ```bash
   set -o pipefail
   SONDA_ARVORE="$MAIN_APP" bin/sonda_leitura.sh --sombra "$SONDA_PY" |
     sed -n 's/^SONDA11 //p'
   SONDA_ARVORE="$CANDIDATA_APP" bin/sonda_leitura.sh --sombra "$SONDA_PY" |
     sed -n 's/^SONDA11 //p'
   ```

5. **Cruzar e contar.** Fazer união das chaves `colNN,dia,rubrica`, calcular `delta_min = candidata_min − base_min` e entregar `colNN,dia,rubrica,base_min,candidata_min,delta_min,estado`. Valor ausente fica vazio com estado explícito. Contar colaboradores **distintos** com ao menos uma rubrica-dia em `2 ≤ abs(delta_min) ≤ 8`, mantendo a precisão até calcular o delta. Informar também cobertura, ausências e deltas fora da faixa. Aplicar separadamente os três predicados históricos quando houver fonte para eles. `app/docs/RELATO.md:6008`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`

O roteiro foi entregue em leitura. A execução e a lista resultante estão [nao verificado]. O envelope operacional cria temporário, reescreve a credencial do leitor, reafirma privilégios e acrescenta a trilha. `bin/sonda_leitura.sh:126`, `bin/sonda_leitura.sh:140`, `bin/sonda_leitura.sh:153`, `bin/sonda_leitura.sh:216`, `bin/sonda_leitura.sh:248`

## 5. O que espera a INTERVALO

A dependência cobre **quanto da pausa sai do trabalhado e da base de HE, quanto vira intra e em qual período a intra é lançada**. Com pausa pré-assinalada e flag `False`, deduzir o cadastro, HE e intra zero pela pausa, com a pergunta cabível pela marca faltante. Com flag `True` na pausa sem batida, indenizar o suprimido. Na pausa batida curta, indenizar `devido − batido` integralmente, com adicional de 50%, qualquer que seja a flag. SDF usa o cadastro reconhecível e gera intra zero. O caso 15 já tem destino no período após o último vão, **I 0/0/30**. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:81`, `app/docs/LEIS.md:82`, `app/docs/LEIS.md:154`, `app/docs/PROMPTS.md:3715`

Para abrir o construtor da INTERVALO, falta a medida **540/0/540** da troca de vínculo na comp. 11, minutos nas duas fatias e total. Resultado [nao verificado]. Se divergir, o aval destina o caso à lista ao DP com número ou à devolução ao chat. A TOLERANCIA já pode preparar o resolvedor, o julgamento de marcas e soma diária, a prova semanal, o caso 13 e a sonda, com pausas controladas nos cenários. `x_1_aval.txt:1`, `app/docs/PROMPTS.md:3916`, `app/docs/RELATO.md:9213`, `app/docs/RELATO.md:1391`, `app/docs/RELATO.md:1393`

**Perguntas de lei abertas no escopo proposto — 0.** A L-097 dá a resposta da pendência do RED 4. Atribuir ao Sindicato poder para dispensar essa pendência seria um novo corte. A L-031, a L-032 e a L-131 respondem à valoração e ao lançamento da pausa descritos acima. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:82`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:154`

## 17/12 14:36 · sessao ea8268e97ce0 · - · - · origem=Ronald (tmux)

Na cópia, seguem como RED os casos de marca, soma diária no Partido, reconciliação semanal e caso 13. A marca de 9 min fica em zero hoje nos dois cadastros. Pela régua proposta, `5/10` dá 9 min e `10/20` dá zero. No Partido, `4+4+4=12` rompe o limite diário, mas a L-093 limita o desconto a 4 min e a HE é zero. No semanal, a main perdoa as três sextas pelo teto `10 × 5`. O contrato diário dá respectivamente 15, 0 e 7 min de HE50. O cadastro e as demais batidas do caso 13 original ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:2259`, `:3368`, `:3464`, `app/docs/RELATO.md:1391`, `:1393`, `:2243`, `app/docs/LEIS.md:113`, `app/docs/CORTES.md:538`.

O RED de virada muda. Com janela vigente, saída ligada, piso zero e sem autorização ou extra declarada, a L-097 sustenta 8 min pendentes em D nos dois cadastros e HE automática zero. O art. 58 rege a HE e o desconto. A janela usa piso da empresa e o corte contém RED explícito de saída de 6 min pendentes. Provar a vigência D/D+1 na tolerância por meio de um controle com janela desligada. A porta atual lê a medida do espelho. `app/docs/LEIS.md:117`, `:119`, `app/docs/PROMPTS.md:32`, `:3636`, `app/ponto/motor_calculo_v2.py:1719`, `app/ponto/services/espelho.py:746`, `app/folha/porta_export.py:187`, `:556`.

O RED de tela/lote fica com duas provas. A grade deve usar o papel do juiz existente. Os 9 min decorrem da ocupação da entrada de 08:00. Caso a ata mude o papel, usa-se o marco correspondente, com ausência de julgamento se faltar dado. O lote deve testar 08:09 como proposta sem batida em conflito, porque `BATIDA_PROXIMA` já exclui a proposta quando há batida na faixa. `app/escala/utils.py:617`, `:628`, `app/ponto/juiz_batida.py:337`, `:348`, `app/chamados/services/validacao.py:1313`, `:1321`, `:1327`.

A pausa sai como RED de entrega da TOLERANCIA e fica como controle de escopo. A INTERVALO decide dedução da pausa pré-assinalada, flag para ausência de batida, déficit batido sem franquia de 10 min, exceção SDF pelo cadastro, efeito no líquido/base de HE sem duplicar indenização e localização da indenização pelo último vão. Para o controle de 60 min cadastrados e `False`, o alvo é `660/0/0` em trabalhado/HE/intra. Com 50 batidos, o alvo é `670/0/10`. Main ignora a flag e zera o suprimido de até 10 min. Caso 14, devido sobre 540 efetivos, tem remessa à INTERVALO registrada. Caso 15 está decidido como `I 0/0/30`. `app/docs/LEIS.md:79`, `:80`, `:81`, `:82`, `:154`, `app/docs/RELATO.md:2263`, `app/ponto/motor_calculo_v2.py:925`, `:2018`, `:3084`.

A exigência prévia da INTERVALO é medir na main a troca de vínculo na comp. 11, gabarito `540/0/540` nas duas fatias e no total, com falha encaminhada conforme o aval. A medida está [nao verificado]. Podem andar a régua e o desenho, REDs de marcas, teto e semanal com pausas controladas e roteiro DP. Perguntas de lei obrigatórias neste escopo, **0**. Suprimir por CCT a pendência ordenada pela L-097 seria um novo corte. `x_1_aval.txt:1`, `app/docs/PROMPTS.md:3700`, `:3916`, `app/docs/RELATO.md:9213`, `app/docs/LEIS.md:117`.

## 17/12 14:36 · sessao 7faca494f428 · - · - · origem=Ronald (tmux)

O cadastro tem leitores na tela, na validação do modelo, na trilha e em `regua_para`. A fábrica descarta os dois valores na passagem para o motor. Fechamento e espelho consultam a régua no início da fatia. A ligação precisa consultar a vigência por dia da jornada. `app/templates/core/config/sindicato_form.html:63,68`, `app/core/models.py:81`, `app/core/views_config.py:220,235,283,305,324,339`, `app/core/regua_cct.py:374,458,479`, `app/ponto/services/fechamento.py:947`, `app/ponto/services/espelho.py:1161`.

- **Pontualidade e conformidade** usam 10 por marca no motor, na grade, na defesa da volta de intervalo, na frase e no lote. A V3 delega ao motor. A constante diária de conformidade 20 aparece como órfã no selo. `app/ponto/motor_calculo_v2.py:60,61,2259,2261,2470,3368`, `app/ponto/calculador/regras.py:114,219,274`, `app/escala/utils.py:307,328,689`, `app/escala/services/leitor_celula.py:115`, `app/escala/regua_defesa.py:485,490`, `app/chamados/rotulos.py:133,154,169`, `app/chamados/services/validacao.py:1244,1259,1270,1316`, `app/ponto/tests/test_o280_bateria_da_lei.py:669`.
- **HE** usa 10 no 12x36, Partido diário, Comercial mensal e V3. O Partido semanal multiplica 10 pelos dias apurados. O Comercial calcula HE positiva por par antes de zerar e reapurar no mês. O calendário refiltra a HE apurada em 10. `app/ponto/motor_calculo_v2.py:51,3156,3436,3464,3578,3625,3706`, `app/ponto/calculador/periodo.py:412`, `app/ponto/calculador/regras.py:872`, `app/colaboradores/services/calendario.py:73,781`.
- **Classe A/B, gravidade visual, intra, janela da empresa e comparação de artefatos** têm seus próprios limites. `app/ponto/motor_calculo_v2.py:47,65,69,1833,3084,3289,3541`, `app/chamados/juizes.py:2167`, `app/escala/utils.py:307`, `app/ponto/calculador/periodo.py:331`, `app/ponto/calculador/regras.py:827,863`, `app/ponto/janela_he.py:72,133,197,294`, `app/folha/porta_export.py:122,150,245,281,516,563,573`.

A chamada ordinária já passa `dia_jornada`, enquanto o crédito de par fechado em turno aberto já tem `_d_a` e deixa de passá-lo ao cálculo. Esse crédito carrega trabalhado, fora da janela e base de HE. A guarda temporal zera a pontualidade do aberto. `app/ponto/motor_calculo_v2.py:1258,2743,2800,2803,2838,2849`.

## 17/12 14:35 · sessao a74a21b63ae6 · - · - · origem=Ronald (tmux)

A matriz histórica de 14/12 segue [nao verificado]. O registro confirma a ausência das linhas dos 4/6/8 colaboradores. O DIFF anterior de empresas 2/3/4 mediu outro recorte, com 611 comparados, zero diferença em atraso e HE e +7 turnos abertos. `app/docs/RELATO.md:195`, `app/docs/RELATO.md:1800`, `app/docs/RELATO.md:6008`

O operador deve executar o mesmo programa na mesma restauração, uma vez na main e outra na candidata, usando `SONDA_ARVORE=<copia>/app bin/sonda_leitura.sh --sombra /caminho/sonda.py`. O envelope exige arquivo regular de propriedade do chamador, cria temporário e registra trilha. O roteiro foi entregue em leitura, sem execução. `bin/sonda_leitura.sh:66`, `bin/sonda_leitura.sh:84`, `bin/sonda_leitura.sh:216`, `bin/sonda_leitura.sh:232`, `bin/sonda_leitura.sh:239`, `bin/sonda_leitura.sh:248`

1. Fixar competência 11/2026, empresas, instante `agora` e comparação no mesmo snapshot. Derivar o universo por `universo_da_competencia` e a janela de cada empresa por `janela_fechamento`. Usar o mesmo universo nas duas passagens. `app/ponto/services/fechamento.py:505`, `app/ponto/services/fechamento.py:722`, `app/ponto/janelas.py:66`
2. Capturar em memória o retorno de `ponto.calculador.regras.particionar_ft` com um `patch` que chama a função real e retém `colab`, `resultado` e partição. Rodar `recalcular_fechamento_mes(11, 2026, ..., somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True, retornar_objeto=True, propagar_falha=True, agora=...)`. Registrar ausência de captura como estado. `app/ponto/management/commands/diff_calculador.py:132`, `app/ponto/services/fechamento.py:627`, `app/ponto/services/fechamento.py:650`, `app/ponto/services/fechamento.py:720`, `app/ponto/services/fechamento.py:1195`
3. Somar HE50, HE100, HE100 feriado e antecipada pelo `resultado.dia_da_jornada`. Incluir a dobra da parte feriado por `dobra_da_folga_feriado`. Para 8069, usar o `atraso_por_dia` da lavra vigente, subtrair o crédito de ausência pago do próprio dia até o limite do atraso e somar antecipada via `rubrica_atraso_parcial`. Conferir a série mensal com `eventos_do_fechamento_da_competencia`. `app/ponto/services/espelho.py:360`, `app/ponto/services/dia_pago.py:197`, `app/ponto/services/dia_pago.py:261`, `app/ponto/services/dia_pago.py:291`, `app/ponto/services/credito_parcial.py:73`, `app/folha/export.py:388`, `app/folha/export.py:400`
4. Cruzar por pseudônimo estável `colNN`, dia e evento. Publicar somente `colNN,dia,rubrica,base_min,candidata_min,delta_min,estado`, com contagem de colaboradores distintos que tenham pelo menos um delta absoluto entre 2 e 8 minutos em cada recorte recuperado. Suprimir logs e exceções brutas antes de compartilhar, pois o envelope combina a saída do programa com stderr. A relação entre os recortes históricos e qualquer filtro de empresa, rubrica ou limiar segue [nao verificado]. `bin/sonda_leitura.sh:241`, `app/docs/RELATO.md:6008`

## 17/12 14:35 · sessao d0bf8ab856e0 · REAPONTA-SEM-PAR-1712-1435 · verificador · origem=Code

RESUMO: verde | proximo: baixar a f9b e medir a comp. 11 na sombra | onde: x_aval.txt:1 [nao verificado]

### 1. Aval e regras vivas

Nenhum dos cinco itens contraria as regras conferidas. Cancelar jobs de volta superada é rotina prevista, com registro no RELATO. A vaga liberada volta à ordem viva. O aval muda as dependências da PAR e preserva o RED pela porta real, o `!` de motor, a guarda do gravado e a bateria como certificação do cálculo. A baixa efetiva da f9b e a atualização dos cinco `PROXIMO` ficam [nao verificado]. `x_aval.txt:1` · `.claude/skills/paradas-e-avais/SKILL.md:52` · `.claude/skills/fila-e-dossie/SKILL.md:25` · `CLAUDE.md:165` · `CLAUDE.md:189` · `app/docs/LEIS.md:159`

### 2. INTERVALO

- **Caso 12 e pausa batida a menor.** Cabe ligar a flag de cadastro à pausa **não batida**. No caso 12, com a flag falsa, a pausa pré-assinalada sai da jornada e a indenização é zero. Se a pausa foi batida a menor, indeniza-se a diferença entre o devido cadastrado e o gozado, sem tolerância e qualquer que seja a flag. A cópia já soma as pausas julgadas, ainda deixa a flag fora do cálculo e ainda zera supressões de até 10 min. A falta apenas da batida de intervalo segue pagável. `app/docs/BACKLOG.md:2900` · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:82` · `app/docs/LEIS.md:83` · `app/ponto/motor_calculo_v2.py:925` · `app/ponto/motor_calculo_v2.py:2145` · `app/ponto/motor_calculo_v2.py:3084`
- **Casos 14 e 15.** Cabe provar **60 × 0** de pausa devida no caso 14 quando o par efetivo de 540 min já chega julgado. Hoje `_intra_minima` usa o previsto e só recorre ao bruto quando falta previsto. A matriz também usa o número **14** para o caso acima do teto com **C9 540/480**. Esse resultado depende do juiz da PAR. No caso 15, com os vãos já reconhecidos, cabe lançar **I 0/0/30** no período após o último vão e conferir DiaPago, mensal, TXT, HE100 e noturno. O Partido hoje pode lançar supressão no período seguinte a cada vão. `app/docs/BACKLOG.md:2900` · `app/ponto/motor_calculo_v2.py:2077` · `app/docs/PROMPTS.md:3756` · `app/docs/LEIS.md:154` · `app/ponto/motor_calculo_v2.py:3291`
- **Troca de vínculo.** `540/0/540` é o controle da primeira fatia, da segunda e da janela conjunta. Há teste para duplicação ou perda dos 300 min quando divergem os juízos dos vínculos. O resultado da medida na cópia fica [nao verificado]. Se falhar, a atribuição sai da INTERVALO. Essa falha, o C9 oficial e os resultados que dependem de HE por jornada têm a saída prevista no aval, **lista ao DP com número ou volta ao chat**. Para HE por jornada, com diferença na 11, o chat decide sobre o apurador isolado. Com zero, os casos vão à bateria v3 e à lista mensal do DP. A lei de 23/11 segue vigente. `app/ponto/tests/test_ramo2_heranca_vao.py:437` · `app/docs/PROMPTS.md:3916` · `app/docs/CORTES.md:654` · `x_aval.txt:1` · `x_aval_encerra.txt:1`

### 3. TOLERÂNCIA

**Cabe na main.** `regua_para` já resolve o vínculo pela data e lê os dois campos do Sindicato. `get_motor_cct` ainda deixa esses campos fora do cálculo. A ligação pode usar o dia resolvido pelo caminho atual do par. O caso 13, `08:09 E` com **0 × 9 min** de atraso conforme a régua, cabe nesse caminho. O p31 e a publicação das pontas de HE eram entregas da PAR. A valoração da pausa segue com INTERVALO. `app/core/regua_cct.py:329` · `app/core/regua_cct.py:374` · `app/core/regua_cct.py:458` · `app/ponto/motor_calculo_v2.py:2742` · `app/docs/BACKLOG.md:1845` · `x_aval.txt:1`

Os leitores atuais incluem **motor** na pontualidade e na HE, **calculadores** na pontualidade e no excesso, **grade e calendário** na graduação da lâmpada, e **frase e validação em lote** nas tolerâncias de folha. Espelho, Gestão, retrato, PDF e TXT devem ler a medida publicada pela autoridade. O corte mantém o `!` no escopo dos consumidores, o DIFF da 11 e a lista ao DP dos **4 a 8 colaboradores, de 2 a 8 min**. A composição nominal da lista fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2259` · `app/ponto/motor_calculo_v2.py:3156` · `app/ponto/calculador/regras.py:274` · `app/ponto/calculador/periodo.py:412` · `app/escala/utils.py:300` · `app/escala/services/leitor_celula.py:116` · `app/chamados/rotulos.py:134` · `app/chamados/services/validacao.py:1246` · `x_vivo.txt:20` · `app/docs/PROMPTS.md:3636` · `x_aval.txt:1`

### 4. PREVISTO

São **dois `save()` integrais na mesma linha de `FechamentoMensal`**. `aprovar()` pode regravar cifras e carimbos a partir da instância que a view leu. No B8, o recálculo faz o inverso: sua instância antiga, ainda `aberto`, pode apagar a aprovação. O veto do modelo cobre `aprovado → aprovado` e deixa passar a instância antiga como `aberto`. Os dois caminhos cabem com a mesma dona do B8. `app/ponto/views.py:1493` · `app/ponto/views.py:1539` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1602` · `app/ponto/models.py:502` · `x_aval.txt:1`

Seguem **DESLIGADO-PORTA-DO-CHAMADO** e **FOLHA-ONLINE certificada**. O saldo da PREVISTO inclui o invalidador de vínculo, `reabrir_periodo` e a revisão do retorno parcial. O pronto segue com RED, mutante e hash da 09 estável após editar vínculo. Restaurar o gravado da 09 exige `!` e a porta REGEN. As “outras quatro” travas citadas no anexo ficam [nao verificado]. `x_vivo.txt:23` · `x_vivo.txt:24` · `app/docs/BACKLOG.md:1532` · `app/escala/signals.py:137` · `app/ponto/services/fechamento.py:1755` · `app/ponto/services/fechamento.py:1954` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:33`

### 5. FOLHA

**Esperar a O317 para aplicar o passivo é compatível com as regras vivas.** O B1 cruza a REGEN dentro do ato com o recálculo que a batida agenda para depois do commit. O corte troca a dependência da aplicação e a cadeia c95 segue com DIFF por evento, junção, opus final e pouso com `migrate`. O apply continua vedado pelo aval de encerramento. Para um ato futuro, seguem a porta oficial, o DIFF, a reversão, a trilha e as travas de competência entregue e guardada. Estado da c95 e execução do passivo [nao verificado]. `app/docs/BACKLOG.md:1808` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:534` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/services/fechamento.py:2216` · `app/docs/CORTES.md:581` · `x_vivo.txt:28` · `x_aval_encerra.txt:1` · `x_aval.txt:1`

## 17/12 14:34 · sessao 5e9a1bc0475c · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra com a V2 do anexo | onde: app/docs/PROMPTS.md:2829

- A medida usa a V2 pedida no anexo, com teto e repouso de 11 h. A cópia registra que a V3 retirou o teto como corte. O roteiro explicita a versão e usa a amplitude dos marcos mais 240 min como teto provisório. O cadastro empresarial específico desse limite fica [nao verificado]. `x_4_lei_2311.txt:1` · `app/docs/PROMPTS.md:2829` · `app/ponto/turnos.py:73`
- A main vem de `autoridade_do_periodo` → `apurar_por_fatia` → motor real. A sonda lê `periodos_do_resultado` e aplica `particionar_ft` e `dobra_da_folga_feriado` à HE100 e ao noturno de folga em feriado. Preserva créditos repetidos da main quando os períodos pertencem à mesma jornada observada. `app/ponto/services/espelho.py:1021` · `app/ponto/services/fechamento.py:167` · `app/ponto/calculador/nucleo.py:367` · `app/ponto/services/fechamento.py:1188` · `app/ponto/services/dia_pago.py:139`
- A regra recompõe a jornada, explicita pausas, base da HE, pendência de autorização e minutos noturnos legais. No DSR, observa as parcelas reais da main por fatia e refaz a base semanal da regra pelo dia da jornada, com os demais períodos como contexto. Semana com insumo incerto sai `NAO MEDIDO`. O resultado mede exposição em minutos. Pagamento efetivo, valores em reais e reflexo no Domínio ficam [nao verificado]. `x_4_lei_2311.txt:1` · `app/docs/LEIS.md:119` · `app/ponto/motor_calculo_v2.py:2944` · `app/ponto/motor_calculo_v2.py:3793` · `app/folha/export.py:468`
- A sonda usa dois dias nas pontas para a geometria V2. A coluna main usa a carga nativa de um dia por ponta. A expectativa é de 2–8 min na frota [nao verificado]. A referência histórica é 117 s para uma derivação de frota. O roteiro valida a sessão `leitor/sombra/juliani`; o comando de infraestrutura tem trilha própria. `app/ponto/janelas.py:12` · `app/ponto/turnos.py:1848` · `app/ponto/services/fechamento.py:1978` · `bin/sonda_leitura.sh:28` · `bin/sonda_leitura.sh:237`

```python
import io
import json
import logging
import math
import re
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from dataclasses import dataclass, field
from datetime import date, datetime, time, timedelta
from time import monotonic
from types import SimpleNamespace
from unittest.mock import patch

from django.core.cache import CacheHandler
from django.db import connection, transaction
from django.db.backends.base.base import BaseDatabaseWrapper
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core.regua_cct import _aplicacao_vigente, regua_para
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, folgas_do_periodo, vinculo_do_dia,
)
from escala.models import piso_intervalo_art71
from escala.servico_jornada import eh_turno_partido_do_tipo, marcos_turno
from escala.utils import intervalo_declarado_do_dia, minutos_previstos_do_dia
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.calculador.regras import particionar_ft
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.models import DecisaoHE
from ponto.motor_calculo_v2 import MotorBase, MotorComercial
from ponto.services.dia_pago import dobra_da_folga_feriado
from ponto.services.espelho import autoridade_do_periodo
from ponto.services.fechamento import apurar_por_fatia
from ponto.turnos import (
    Turno, batidas_apuraveis, intervalos_do_turno, pares_separados_pelo_teto,
    turnos_do_colab,
)

ANO, MES = 2026, 11
UM = timedelta(days=1)
RUBRICAS = ("HE50", "HE100", "NOTURNO", "DSR")
CLASSES = {
    "a": "pares_separados_pelo_teto",
    "b": "cruza_meia_noite",
    "c": "partida_entre_dias_ou_fatias",
    "d": "trabalho_apos_05_na_mesma_jornada_noturna",
}
[nome] = {
    "UNIVERSO": ["app/ponto/janelas.py:12", "app/ponto/janelas.py:66",
                 "app/ponto/turnos.py:2992"],
    "CLASSE": ["app/ponto/turnos.py:190", "app/ponto/services/fechamento.py:419",
               "app/ponto/motor_calculo_v2.py:82", "x_4_lei_2311.txt:1"],
    "JORNADA": ["app/ponto/services/espelho.py:1021", "app/ponto/janela_he.py:107",
                "app/ponto/motor_calculo_v2.py:208", "app/ponto/motor_calculo_v2.py:3419",
                "app/ponto/motor_calculo_v2.py:3701", "app/core/regua_cct.py:297",
                "x_4_lei_2311.txt:1"],
}
ERROS = Counter()


def emitir(linha, **dados):
    fontes = [nome].get(linha, [nome]["JORNADA"])
    print(linha, json.dumps(dict(dados, fontes=fontes), sort_keys=True,
                            ensure_ascii=True, default=str, allow_nan=False))


class LeituraBloqueada(RuntimeError):
    pass


class FalhaDeLeitura(RuntimeError):
    pass


class Indisponivel(ValueError):
    pass


class Sorvedouro(io.TextIOBase):
    def write(self, texto):
        return len(texto)


OPERACAO = re.compile(r"^\s*(SELECT|SHOW)\b", re.I)
EFEITO_SQL = re.compile(
    r";|/\*|--|\bINTO\b|\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b|"
    r"\bFOR\s+(?:KEY\s+)?SHARE\b|\b(?:nextval|setval|set_config|"
    r"pg_\w*advisory\w*|pg_notify|lo_\w+)\s*\(",
    re.I,
)


def ler(funcao):
    """Fronteira por chamada. O savepoint recupera uma leitura PostgreSQL abortada."""
    erros = []

    def registrar(exc):
        if all(exc is not anterior for anterior in erros):
            erros.append(exc)

    def bloquear(*args, **kwargs):
        exc = LeituraBloqueada()
        registrar(exc)
        raise exc

    def sql(execute, consulta, params, many, context):
        if many or not OPERACAO.match(consulta) or EFEITO_SQL.search(consulta):
            bloquear()
        try:
            return execute(consulta, params, many, context)
        except Exception as exc:
            registrar(exc)
            raise

    def log(logger, registro):
        if registro.exc_info and registro.exc_info[1] is not None:
            registrar(registro.exc_info[1])

    try:
        with transaction.atomic():
            with (
                connection.execute_wrapper(sql),
                patch.object(CacheHandler, "__getitem__", bloquear),
                patch.object(BaseDatabaseWrapper, "on_commit", bloquear),
                patch.object(logging.Logger, "handle", log),
                redirect_stdout(Sorvedouro()),
                redirect_stderr(Sorvedouro()),
            ):
                valor = funcao()
                if erros:
                    raise FalhaDeLeitura()
        return valor, ()
    except Exception as exc:
        if not isinstance(exc, FalhaDeLeitura) or not erros:
            registrar(exc)
        tipos = Counter(type(erro).__name__ for erro in erros)
        ERROS.update(tipos)
        return None, dict(tipos)


def dias(inicio, fim):
    return (inicio + n * UM for n in range(max(0, (fim - inicio).days + 1)))


def local(ts):
    return timezone.localtime(ts) if ts is not None else None


def instante(dia, hora):
    return timezone.make_aware(datetime.combine(dia, time(hora)))


def minutos(a, b):
    return (b - a).total_seconds() / 60


def recortar(blocos, inicio, fim):
    return [(max(a, inicio), min(b, fim)) for a, b in blocos
            if max(a, inicio) < min(b, fim)]


def duracao(blocos):
    return math.fsum(minutos(a, b) for a, b in blocos)


def uniao(blocos):
    saida = []
    for a, b in sorted(blocos):
        if saida and a <= saida[-1][1]:
            saida[-1] = (saida[-1][0], max(b, saida[-1][1]))
        else:
            saida.append((a, b))
    return saida


def noite(blocos, prorroga):
    # app/ponto/motor_calculo_v2.py:82. Mede a união sobre trabalho efetivo.
    if not blocos:
        return 0.0, 0.0
    inicio, fim = blocos[0][0], blocos[-1][1]
    janelas, caudas = [], []
    for d in dias(inicio.date() - UM, fim.date()):
        zero, cinco = instante(d, 0), instante(d, 5)
        janelas.append((instante(d - UM, 22), cinco))
        if fim > cinco and recortar(blocos, zero, cinco):
            caudas.append((cinco, fim))
    cauda = duracao(uniao([p for a, b in caudas for p in recortar(blocos, a, b)]))
    if prorroga:
        janelas.extend(caudas)
    dentro = [p for a, b in uniao(janelas) for p in recortar(blocos, a, b)]
    return duracao(dentro), cauda


@dataclass(eq=False)
class Grupo:
    marcas: dict = field(default_factory=dict)
    partes: list = field(default_factory=list)
    tetos: list = field(default_factory=list)
    classes: set = field(default_factory=set)
    problemas: set = field(default_factory=set)
    dia: object = None
    marco: object = None
    blocos: list = field(default_factory=list)
    periodos: list = field(default_factory=list)
    regra: dict = field(default_factory=dict)
    main: dict = field(default_factory=dict)
    conta: dict = field(default_factory=dict)
    motivos: dict = field(default_factory=dict)

    def pontas(self):
        entradas = [local(t.entrada.timestamp) for t in self.partes if t.entrada]
        saidas = [local(t.saida.timestamp) for t in self.partes if t.saida]
        return min(entradas, default=None), max(saidas, default=None)


def ancora(e, s, marcos):
    """Uma ponta a até 180 min. Duas pontas prevalecem sobre uma em caso de disputa."""
    opcoes = []
    for dia in dias(e.date() - UM, s.date()):
        marco = marcos.get(dia)
        if marco is None:
            continue
        hi, hf, _ = marco
        amplitude = minutos(hi, hf)
        if not 0 < amplitude < 1440:
            continue
        pontos = sum(abs(valor) <= 180 for valor in (minutos(hi, e), minutos(hf, s)))
        if pontos:
            opcoes.append((pontos, dia, marco, amplitude + 240))
    if not opcoes:
        return None, None, None, "sem_ancora_ou_teto_provisorio_indisponivel"
    fortes = [o for o in opcoes if o[0] == max(p[0] for p in opcoes)]
    if len(fortes) != 1:
        return None, None, None, "ancoras_concorrentes"
    _, dia, marco, teto = fortes[0]
    motivo = "acima_do_teto_provisorio_V2" if minutos(e, s) > teto else None
    return dia, marco, teto, motivo


def geometria(batidas, turnos, cortes, marcos):
    por_pk = {b.pk: b for b in batidas}
    donos = {}
    ativos = set()

    def incorporar(marcas):
        anteriores = {donos[pk] for pk in marcas if pk in donos}
        g = Grupo()
        for outro in anteriores:
            g.marcas.update(outro.marcas)
            g.partes.extend(outro.partes)
            g.tetos.extend(outro.tetos)
            g.classes.update(outro.classes)
            g.problemas.update(outro.problemas)
            ativos.remove(outro)
        g.marcas.update(marcas)
        donos.update((pk, g) for pk in g.marcas)
        ativos.add(g)
        return g

    for t in turnos:
        marcas = {b.pk: b for b in (*t.batidas, t.entrada, t.saida) if b is not None}
        if por_pk.keys().isdisjoint(marcas):
            continue
        g = incorporar(marcas)
        g.partes.append(t)
        if marcas.keys() - por_pk.keys():
            g.problemas.add("turno_ultrapassa_margem")

    for corte in cortes:
        par = {corte[k].pk: corte[k] for k in ("entrada", "saida")}
        if por_pk.keys().isdisjoint(par):
            continue
        g = incorporar(par)
        g.classes.add("a")
        g.tetos.append({k: corte[k] for k in ("data_turno", "teto_min", "vao_min")})
        if par.keys() - por_pk.keys():
            g.problemas.add("par_do_teto_ultrapassa_margem")

    ordem = sorted(ativos, key=lambda g: min(b.timestamp for b in g.marcas.values()))
    for esquerda, direita in zip(ordem, ordem[1:]):
        a = donos[next(iter(esquerda.marcas))]
        b = donos[next(iter(direita.marcas))]
        if a is b:
            continue
        ea, sa = a.pontas()
        eb, sb = b.pontas()
        if ea is None or sb is None or ea >= sb:
            continue
        dias_a = {t.data_turno for t in a.partes}
        dias_b = {t.data_turno for t in b.partes}
        separados = bool(dias_a and dias_b and dias_a.isdisjoint(dias_b))
        blocos = sa is not None and eb is not None and 0 <= minutos(sa, eb) < 660
        pontas = sa is None and eb is None and separados
        if (blocos or pontas) and ancora(ea, sb, marcos)[3] is None:
            incorporar({**a.marcas, **b.marcas})

    ordem = sorted(ativos, key=lambda g: min(b.timestamp for b in g.marcas.values()))
    for g in ordem:
        e, s = g.pontas()
        if "a" in g.classes:
            cortes_g = [c for c in cortes
                        if c["entrada"].pk in g.marcas and c["saida"].pk in g.marcas]
            e = min([local(c["entrada"].timestamp) for c in cortes_g] + ([e] if e else []))
            s = max([local(c["saida"].timestamp) for c in cortes_g] + ([s] if s else []))
        if e is None or s is None or e >= s:
            g.problemas.add("pontas_incompletas")
            continue
        if e.date() != s.date():
            g.classes.add("b")
        if len({t.data_turno for t in g.partes}) > 1:
            g.classes.add("c")
        g.dia, g.marco, teto, motivo = ancora(e, s, marcos)
        g.conta.update(pontas=(e, s), amplitude_min=minutos(e, s), teto_V2_min=teto)
        if motivo:
            g.problemas.add(motivo)
        if g.marco:
            hi, hf, _ = g.marco
            g.conta.update(marcos=(hi, hf), distancia_E_min=minutos(hi, e),
                           distancia_S_min=minutos(hf, s))
        if "a" in g.classes or any(not t.entrada or not t.saida for t in g.partes):
            # Para recuperar uma ponta, todas as marcas intermediárias devem
            # dar uma única sequência E/S. Ecos e conflitos ficam explícitos.
            marcas = sorted((x for x in batidas if e <= local(x.timestamp) <= s),
                            key=lambda x: (x.timestamp, x.pk))
            if (not marcas or local(marcas[0].timestamp) != e
                    or local(marcas[-1].timestamp) != s
                    or [x.tipo for x in marcas] != ["E", "S"] * (len(marcas) // 2)):
                g.problemas.add("pausas_ou_papeis_ambiguos_na_recomposicao")
            elif any(x.pk not in g.marcas for x in marcas):
                g.problemas.add("marcas_intermediarias_sem_atribuicao_unica")
            else:
                g.blocos = [(local(x.timestamp), local(y.timestamp))
                            for x, y in zip(marcas[::2], marcas[1::2])]
        else:
            blocos_g = []
            for t in g.partes:
                a, b = local(t.entrada.timestamp), local(t.saida.timestamp)
                for x, y in uniao(recortar(
                    [(local(x), local(y)) for x, y in intervalos_do_turno(t)], a, b
                )):
                    blocos_g.extend(recortar([(a, b)], a, x))
                    a = y
                blocos_g.extend(recortar([(a, b)], a, b))
            g.blocos = uniao(blocos_g)
        if not g.blocos:
            g.problemas.add("trabalho_efetivo_indeterminado")
        elif noite(g.blocos, True)[1] > 0:
            g.classes.add("d")
    return ordem


def he_autorizavel(blocos, hi, hf, politica):
    """A L-097 corta a base autorizável. A geometria e o noturno ficam integrais."""
    inicio, fim = blocos[0][0], blocos[-1][1]
    e, s = inicio, fim
    e0 = hi - timedelta(minutes=politica["antes"])
    s0 = hf + timedelta(minutes=politica["depois"])
    if politica["ativa"] and politica["decisao"] != DecisaoHE.AUTORIZADO:
        if minutos(e, e0) > politica["piso"]:
            e = e0
        if politica["saida_ativa"] and minutos(s0, s) > politica["piso"]:
            s = s0
    elegiveis = recortar(blocos, e, s)
    return elegiveis, duracao(blocos) - duracao(elegiveis)


def regra_numerica(blocos, hi, hf, p):
    """x_4_lei_2311.txt:1 e regras correntes citadas no cabeçalho."""
    relogio, cauda = noite(blocos, p["prorroga"])
    fator = 1 if p["sem_reducao"] else 60 / 52.5
    elegiveis, pendente = he_autorizavel(blocos, hi, hf, p)
    trabalhado = duracao(blocos)
    pausa = minutos(blocos[0][0], blocos[-1][1]) - trabalhado
    suprimido = max(0, p["intra_min"] - pausa)
    trabalho_he = duracao(elegiveis)
    ganho = noite(elegiveis, p["prorroga"])[0] * (fator - 1) if p["he_legal"] else 0
    limite = min(p["previsto"], 480) if p["he_legal"] else p["previsto"]
    base = trabalho_he + ganho
    limite += min(suprimido, p["intra_declarada"])
    excedente = max(0, base - limite)
    he = excedente if excedente > p["tolerancia"] else 0
    he50, he100 = min(120, he), max(0, he - 120)
    feriado = 0.0
    if p["folga"]:
        he50, he100 = 0.0, 0.0
    if p["dobra"]:
        he50 = 0.0
        he100 = feriado = max(0, trabalho_he - suprimido)
    conta = dict(
        trabalho_min=trabalhado, pausa_min=pausa, noturno_relogio_min=relogio,
        cauda_geometrica_min=cauda, fator_noturno=fator, adicional_pct=p["adicional"],
        base_HE_min=base, previsto_liquido_min=p["previsto"], limite_HE_min=limite,
        excedente_min=excedente, tolerancia_min=p["tolerancia"],
        faixas_HE_pct=(50, 100), primeira_faixa_min=120,
        fora_da_base_HE_min=pendente, decisao_HE=p["decisao"],
        intra_suprimida_min=suprimido, HE100_feriado_min=feriado,
        folga=p["folga"], dobra=p["dobra"], prorrogacao=p["prorroga"],
    )
    return {"HE50": he50, "HE100": he100, "NOTURNO": relogio * fator}, conta


def peso_dsr(trabalhados, obrigatorios, justificados, no_recorte):
    faltas = (obrigatorios & no_recorte) - trabalhados - justificados
    repousos = max(0, len(no_recorte) - len(trabalhados))
    peso = repousos / len(trabalhados) if trabalhados and not faltas else 0.0
    return peso, len(trabalhados), repousos, len(faltas)


def sinteticos():
    # Gabaritos antes da execução, x_4_lei_2311.txt:1.
    # a: 19–12 tem 1.020 min contra teto de 960. A regra deixa NAO MEDIDO.
    # b: 22–05 tem 420 min de relógio = 480 noturnos legais e HE zero.
    # c: 18–23 + 00–03:30 tem 510 trabalhados, 60 de pausa, HE50 30,
    #    noturno 270 × 8/7 e DSR 6 com 5 dias trabalhados e 1 repouso.
    # d: 22–06 tem 480 min noturnos de relógio pela cauda de 60;
    #    noturno legal 3.840/7, HE zero pela janela sem autorização.
    dia = date(2026, 11, 10)
    base = dict(antes=0, depois=0, ativa=False, decisao=None, piso=0,
                saida_ativa=True, prorroga=True, sem_reducao=False,
                intra_min=0, intra_declarada=0, he_legal=False, previsto=480,
                tolerancia=10, folga=False, dobra=False, adicional=20)
    casos = (
        ("a", [(19, 0, 0), (12, 0, 1)], (19, 7, 1), 660, None),
        ("b", [(22, 0, 0), (5, 0, 1)], (22, 5, 1), 420, (0, 0, 480, 0)),
        ("c", [(18, 0, 0), (23, 0, 0), (0, 0, 1), (3, 30, 1)],
         (18, 3, 1), 480, (30, 0, 2160 / 7, 6)),
        ("d", [(22, 0, 0), (6, 0, 1)], (22, 5, 1), 420, (0, 0, 3840 / 7, 0)),
    )
    vinculo = SimpleNamespace(pk=1)
    for classe, tempos, (hi, hf, virada), prev, esperado in casos:
        try:
            bs = [SimpleNamespace(pk=i, tipo="ES"[(i - 1) % 2],
                                  timestamp=instante(dia + d * UM, h)
                                  + timedelta(minutes=m))
                  for i, (h, m, d) in enumerate(tempos, 1)]
            if classe == "a":
                turnos = [Turno(dia, bs[0], None, [bs[0]], True, False),
                          Turno(dia + UM, None, bs[1], [bs[1]], False, False)]
                cortes = [dict(entrada=bs[0], saida=bs[1], data_turno=dia,
                               teto_min=960, vao_min=1020)]
            else:
                turnos = [Turno(x.timestamp.date(), x, y, [x, y], False,
                                x.timestamp.date() != y.timestamp.date())
                          for x, y in zip(bs[::2], bs[1::2])]
                cortes = []
            marcos = {dia: (instante(dia, hi), instante(dia + virada * UM, hf), vinculo)}
            grupos = geometria(bs, turnos, cortes, marcos)
            if len(grupos) != 1 or classe not in grupos[0].classes:
                raise AssertionError()
            g = gr

[truncado em 20000 de 42204 caracteres]

## 17/12 14:34 · sessao 355a3aca1aee · ESCREVER-CORTA-PAUTA-EM-SILENCIO · censo · origem=Code

RESUMO: achado | proximo: RED pela porta real e recusa na origem, com migração do empacotador de dia em aberto | onde: app/pautas/services.py:208

## 1. ENTRADA-DE-OBRA

- **Já faz? A recusa ainda falta.** `escrever` normaliza o corpo com `strip()`, recusa texto vazio e grava `texto[:500]`. O campo tem teto de 500 e `partir_em_pautas` já existe para listas de itens. A obra está registrada. `app/pautas/services.py:126`, `app/pautas/services.py:175`, `app/pautas/services.py:185`, `app/pautas/services.py:208`, `app/pautas/models.py:89`, `app/docs/BACKLOG.md:1832`
- **Quanto afeta?** O anexo registra corpo de **561** caracteres com 7 campos e **1.647** com 26 campos, além do transbordo histórico em `3ea519d7`. A cabeça de **375** cabe. O caminho correspondente na cópia, `_pauta_da_competencia`, já valida a cabeça e empacota as filhas. A contagem de pautas vivas com exatamente 500 caracteres vem da sua sonda separada. Quantos colabs e dias sofreram perda, e se houve efeito em dinheiro exportado, ficam **[nao verificado]**. Uma pauta legítima e um corpo cortado podem ambos ocupar 500. A parte quantitativa da ENTRADA fica pendente. `app/docs/BACKLOG.md:1832`, `app/chamados/services/passivo_validado.py:223`, `app/chamados/services/passivo_validado.py:236`, `app/pautas/services.py:208`, `CLAUDE.md:233`
- **Cabe na origem? Sim.** Validar o corpo normalizado com o `max_length` do campo antes da escrita. Os produtores de listas preservam os itens com o empacotador existente. A decisão de quais listas precisam de filhas pertence a quem monta o texto. `CLAUDE.md:11`, `CLAUDE.md:175`, `app/pautas/services.py:145`, `app/pautas/services.py:175`

## 2. Censo fechado na cópia

**34 chamadas em 25 módulos Python de produção**, contando `responder` no módulo da porta. Os apelidos somam cinco chamadas: `sv` uma, `_ps` duas, `pautas` duas. A contagem de 22 módulos é a da linha histórica. A tabela cobre os 34 sítios, agrupando as chamadas da mesma operação. Os comprimentos são do corpo entregue à porta, antes do contexto de dia. Toda chamada tem o `atomic` de `escrever`. A coluna de efeito indica quando há uma unidade maior. O leitor comum é o destinatário na aba, com o fio de respostas e a vista de enviadas para o autor. `app/docs/BACKLOG.md:1832`, `app/pautas/services.py:175`, `app/pautas/services.py:217`, `app/pautas/views.py:37`, `app/pautas/views.py:63`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197`, `app/escala/folgas.py:858`

| Chamador | Corpo máximo ou limite demonstrável | Quem usa o retorno e efeito de `ValidationError` |
|---|---|---|
| **Compositor `sv`** `app/pautas/views.py:76` | Campo da tela 500. O POST aceita texto sem esse limite. `app/templates/core/_copiloto.html:109`, `app/pautas/views.py:81` | Departamento recebe a pauta. A view usa PK e remetente. Devolve JSON 400 com a mensagem, mas o toast atual exibe só `HTTP 400`. Sem lote. `app/pautas/views.py:22`, `app/pautas/views.py:85`, `app/templates/core/_copiloto.html:373`, `app/templates/core/_copiloto.html:557` |
| **Resposta no fio** `app/pautas/services.py:217` | Campo da tela 500. POST sem limite de texto na view. `app/templates/core/_copiloto.html:456`, `app/pautas/views.py:112` | Autor da pauta original ou departamento remetente recebe a filha. A view ignora o objeto e devolve 204 no sucesso. Hoje a exceção escapa, com erro genérico no toast. Sem lote. `app/pautas/services.py:215`, `app/pautas/views.py:109`, `app/templates/core/_copiloto.html:463` |
| **Revisão semanal** `app/pautas/semanal.py:276` | Sem teto efetivo em caracteres. Cabeçalho com assinatura e até quatro linhas inteiras, ou três mais a cauda. O ramo repetido usa título e assinatura. `app/pautas/semanal.py:171`, `app/pautas/semanal.py:245` | DP ou Supervisão. Os vigias usam o dict, não o objeto. A exceção aborta a revisão antes do retorno, com atomicidade só da escrita. `app/ponto/services/vigia_ausencia.py:239`, `app/escala/services/fase_12x36.py:277`, `app/ponto/management/commands/vigiar_familia_escala.py:33`, `app/pautas/semanal.py:276` |
| **Pago × devido `_ps`**, cabeça e filha `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:201` | Cabeça de molde curto com PK, competência e contagem de campos. Filhas ≤500 ou `ValueError` no empacotamento. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:44`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:54`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:167` | DP. Cabeça vira pai e PKs entram na reversão. Recusa aborta o comando, desfaz o colab corrente e preserva os anteriores. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:179`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:203` |
| **Dia em aberto**, completar, cabeça e filha `app/pautas/management/commands/pauta_dia_em_aberto.py:127`, `app/pautas/management/commands/pauta_dia_em_aberto.py:139`, `app/pautas/management/commands/pauta_dia_em_aberto.py:142` | Cabeça ≤500 por corte local. Filha comum cabe pelo laço, mas um item isolado pode sair com seu comprimento + 8, pois o `(cont.) ` é acrescentado sem nova checagem. Os itens atuais são nome, posto, contagem, rótulo e instruções fixas. `app/pautas/management/commands/pauta_dia_em_aberto.py:34`, `app/pautas/management/commands/pauta_dia_em_aberto.py:46`, `app/ponto/services/dias_em_aberto.py:68` | DP. A cabeça nova fornece pai e PK. Recusa numa filha para o comando e pode deixar cabeça ou filhas parciais. No retry, `--completar` pula uma cabeça que já tenha qualquer filha. Só há atomicidade por linha. `app/pautas/management/commands/pauta_dia_em_aberto.py:107`, `app/pautas/management/commands/pauta_dia_em_aberto.py:125` |
| **Folga não definida exportada**, cabeça e filha `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:134`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:139` | Cabeça de molde curto, razão social até 24. Filhas ≤500 ou `ValueError` antes da escrita daquela empresa. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:31`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:114` | DP. PKs alimentam reversão, cabeça vira pai. Recusa aborta o comando e desfaz a empresa corrente. As anteriores ficam e o JSON pode citar PK já revertido. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:133`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:149` |
| **Cron quebrado** `app/core/services/crons_quebrados.py:71` | Sem teto local para nome, empresa ou caminho de log. `app/core/services/crons_quebrados.py:68` | TI. O comando imprime o PK. A recusa encerra essa execução. O envelope descarta a saída e só cria a flag no sucesso. Sem lote. `app/core/management/commands/cron_quebrado.py:37`, `bin/cron_run.sh:33` |
| **Alarme da árvore** `app/core/management/commands/alarme_arvore.py:50` | **516** pelo CLI, com os 380 caracteres permitidos para a nota. O vigia automático monta uma nota menor, com até 260 caracteres da lista de falhas mais o cabeçalho. `app/core/management/commands/alarme_arvore.py:52`, `bin/vigia_arvore.sh:149` | TI. O comando imprime o PK. Recusa encerra o comando, sem lote. O vigia recebe a saída via `tail`. `app/core/management/commands/alarme_arvore.py:54`, `bin/vigia_arvore.sh:173` |
| **Alarme da esteira** `app/core/management/commands/alarme_esteira.py:54` | **480**, por corte local já existente. `app/core/management/commands/alarme_esteira.py:56` | TI. O comando imprime o PK. A nova guarda fica fora de alcance. Uma pauta por execução. `app/core/management/commands/alarme_esteira.py:54` |
| **Pautas de férias** `app/ferias/management/commands/pautas_de_ferias.py:167` | Pode passar de 500. Até oito nomes por lista, até duas listas no corpo de cadastro, nome com até 200. O corte a 120 é só na prévia impressa. `app/ferias/management/commands/pautas_de_ferias.py:106`, `app/ferias/management/commands/pautas_de_ferias.py:130`, `app/ferias/management/commands/pautas_de_ferias.py:160`, `app/colaboradores/models.py:320` | DP. O objeto é descartado e o comando soma 1. Recusa interrompe assunto e empresa correntes e pula os seguintes, com as pautas anteriores já escritas. `app/ferias/management/commands/pautas_de_ferias.py:61`, `app/ferias/management/commands/pautas_de_ferias.py:83`, `app/ferias/management/commands/pautas_de_ferias.py:167` |
| **Correção de folgas `pautas`**, cabeça e filha `app/escala/folgas.py:858`, `app/escala/folgas.py:864` | Cabeça curta, até 101 com PKs positivos de 19 dígitos e ano de quatro. Filhas ≤500 ou `ValueError` por item. `app/config/settings/base.py:105`, `app/escala/folgas.py:846`, `app/escala/folgas.py:858` | DP. Cabeça só vira pai. Tanto a recusa como a falha do empacotador escapam da view e desfazem a correção inteira, individual ou em lote. A chamada de empacotamento hoje vem depois da cabeça, dentro desse atomic externo. `app/escala/views_plano_folgas.py:134`, `app/escala/views_plano_folgas.py:175`, `app/escala/views_plano_folgas.py:181`, `app/escala/views_plano_folgas.py:252` |
| **Esmeril** `app/ponto/services/pautas_do_esmeril.py:76` | ≤500 porque já corta o corpo montado com até 25 matrículas. `app/ponto/services/pautas_do_esmeril.py:44` | Supervisão. Comando lê contagens. A guarda nova fica fora de alcance. Se o corte local sair sozinho, uma recusa interrompe o laço de aberturas antes dos fechamentos seguintes. `app/ponto/services/pautas_do_esmeril.py:75`, `app/ponto/management/commands/pautas_do_esmeril.py:16` |
| **HE por período** `app/ponto/services/autorizacao_he_periodo.py:244` | ≤500 ou `DecisaoHERecusada`; motivo, autoria e rubricas têm ordem explícita para ceder. `app/ponto/services/autorizacao_he_periodo.py:194`, `app/ponto/services/autorizacao_he_periodo.py:209`, `app/ponto/services/autorizacao_he_periodo.py:226` | DP, e o resultado do ato recebe a pauta. A recusa atual de domínio aparece na tela. Uma `ValidationError` crua, se alcançada, sairia do atomic da prévia/confirmação e escaparia da captura específica da view. `app/ponto/services/autorizacao_he_periodo.py:300`, `app/ponto/services/autorizacao_he_periodo.py:321`, `app/ponto/services/autorizacao_he_periodo.py:343`, `app/ponto/views.py:716`, `app/ponto/views.py:762` |
| **Deslogados** `app/ponto/services/pautas_dos_deslogados.py:77` | ≤500 pelo corte local, nome até 60. `app/ponto/services/pautas_dos_deslogados.py:39` | Supervisão. `lavrar_deslogados` lê contagens. A guarda nova fica fora de alcance. Uma recusa hipotética interromperia as aberturas antes dos fechamentos, com as anteriores preservadas. `app/ponto/services/pautas_dos_deslogados.py:74`, `app/ponto/management/commands/lavrar_deslogados.py:81` |
| **Afastado bateu** `app/ponto/services/afastado_avisa.py:74` | **455**, com as duas frases fixas. `app/ponto/services/afastado_avisa.py:11`, `app/ponto/services/afastado_avisa.py:16` | Supervisão. A batida ignora o retorno. A exceção é registrada e convertida em `None`, sem interromper a batida. `app/ponto/services/afastado_avisa.py:80`, `app/api/views_core.py:403`, `app/ponto/services/triagem_batida.py:54` |
| **Discordantes** `app/ponto/services/pautas_dos_discordantes.py:205` | Dez datas e contador do restante. O selo cobre ≤500 com 31 dias e PK de cinco dígitos. `app/ponto/services/pautas_dos_discordantes.py:120`, `app/ponto/tests/test_o320_pauta_dos_discordantes.py:135` | DP. O comando lê contagens. Uma recusa interromperia o laço antes dos próximos pares e dos fechamentos, com atomicidade por gravação. `app/ponto/services/pautas_dos_discordantes.py:203`, `app/ponto/management/commands/pautas_discordantes.py:123` |
| **Competência trancada** `app/chamados/services/competencia_trancada.py:260` | 25 IDs mais `e mais N`, sem orçamento de caracteres. O molde pode passar de 500 com IDs largos. `app/chamados/services/competencia_trancada.py:249`, `app/chamados/apps.py:5` | DP. `encerrar` entrega o PK ao comando. Recusa chega depois dos atomics dos fechamentos anteriores e aborta a saída do comando. No gancho síncrono, a falha é registrada e a tranca permanece. `app/chamados/services/competencia_trancada.py:207`, `app/chamados/services/competencia_trancada.py:222`, `app/chamados/services/competencia_trancada.py:236`, `app/chamados/management/commands/encerrar_por_competencia_trancada.py:28`, `app/ponto/services/fechamento.py:1725` |
| **Resposta tardia de chamado** `app/chamados/services/resposta_tardia.py:63` | Até **391** com PK positivo de 19 dígitos, maior rótulo declarado e trecho de 300. A nota recebe a resposta inteira. `app/chamados/models.py:41`, `app/chamados/apps.py:5`, `app/chamados/services/resposta_tardia.py:52`, `app/chamados/services/resposta_tardia.py:63` | DP. O serviço retorna PK, a view usa estado e mensagem. Se alcançada, a exceção escapa da view depois da nota e da trilha, sem bloco comum nesse caminho. `app/chamados/services/resposta_tardia.py:53`, `app/chamados/views.py:1040`, `app/chamados/views.py:1054` |
| **Passivo validado / recálculo**, cabeça e filha `app/chamados/services/passivo_validado.py:256`, `app/chamados/services/passivo_validado.py:260` | Cabeça e filhas ≤500 ou recusa antes de gravar. `app/chamados/services/passivo_validado.py:236` | DP. A cabeça alimenta placar ou trilha do mensal. A `RegenRecusadaDoPar` atual desfaz o par e segue o lote. Uma `ValidationError` crua desfaria o par e escaparia do loop. No recálculo mensal, a captura por colab registra e segue ou propaga, conforme `propagar_falha`. Na restauração, sai do atomic. `app/chamados/services/passivo_validado.py:426`, `app/chamados/services/passivo_validado.py:449`, `app/chamados/services/passivo_validado.py:473`, `app/ponto/services/fechamento.py:1077`, `app/ponto/services/fechamento.py:1523`, `app/ponto/services/fechamento.py:1686` |
| **Passivo, quem saiu** `app/chamados/services/passivo_validado.py:293` | Até 500 ao chegar à porta. Motivo pode estourar na montagem e já dá `ValueError`. `app/chamados/services/passivo_validado.py:286` | DP. A cabeça entra no mesmo placar. Exceção genérica desfaz o par e escapa do lote. `app/chamados/services/passivo_validado.py:426`, `app/chamados/services/passivo_validado.py:449`, `app/chamados/services/passivo_validado.py:546` |
| **Fecho S143** `app/chamados/services/fecho_runtime.py:139` | ≤500 quando o formatador retorna. Já levanta `ValueError` se a contagem mínima não cabe. `app/chamados/services/fecho_runtime.py:43`, `app/chamados/services/fecho_runtime.py:63` | DP. A rotina soma pautas e a transição devolve o resultado do ato ou a contagem. Falha desfaz o fecho e suas pautas no atomic externo. O tratamento final depende do chamador da transição. `app/chamados/services/fecho_runtime.py:132`, `app/chamados/services/fecho_runtime.py:164`, `app/chamados/services/fecho_runtime.py:181` |
| **Fábrica, limbo exportado** `app/chamados/services/fabrica_da_celula.py:279` | **231** no corpo de produção com os quatro motivos distintos. Contexto do dia usa a sobra. `app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/services/fabrica_da_celula.py:277`, `app/chamados/services/declaracao_texto.py:43` | DP. A fábrica devolve motivos, sem usar a instância. Exceção escapa. No consumidor de eventos, impede marcar o lote como processado. Não há atomic multic­olaborador nesse caminho. `app/chamados/services/fabrica_da_celula.py:284`, `app/chamados/services/fabrica_da_celula.py:287` |
| **Fábrica, cadastro sem turno/vínculo** `app/chamados/services/fabrica_da_celula.py:392` | **169** sem turno, até **344** no molde sem vínculo com nome de 200. `app/chamados/services/fabrica_da_celula.py:305`, `app/chamados/services/fabrica_da_celula.py:386`, `app/colaboradores/models.py:320` | DP/Cadastro. Fábrica e comando leem booleano. Recusa desfaz a tentativa sob a trava do colab e escapa do chamador. `app/chamados/services/fabrica_da_celula.py:381`, `app/chamados/services/fabrica_da_celula.py:395`, `app/escala/management/commands/lavrar_previsto_cego.py:82` |
| **Cobertura passada, nome a confirmar** `app/ponto/services/cobertura.py:343` | Até **514** com os dois nomes de 200, antes do contexto. `app/ponto/services/cobertura.py:213`, `app/ponto/services/cobertura.py:346`, `app/colaboradores/models.py:220`, `app/colaboradores/models.py:320` | Supervisão. O resultado inclui a pauta. A exceção vira `CoberturaRecusada` e desfaz o ato inteiro. Rota de tela para esse serviço **[nao verificado]**. `app/ponto/services/cobertura.py:292`, `app/ponto/services/cobertura.py:348` |
| **Aparelhos compartilhados** `app/colaboradores/management/commands/pauta_aparelhos_compartilhados.py:107` | Lista de terceiros sem teto de caracteres, com primeiro nome e posto por pessoa. Pode passar de 500. `app/colaboradores/management/commands/pauta_aparelhos_compartilhados.py:96` | Supervisão. O comando só soma o sucesso. Recusa para o lote no aparelho corrente, com os anteriores preservados. `app/colaboradores/management/commands/pauta_aparelhos_compartilhados.py:95` |
| **Pré-fechamento** `app/folha/management/commands/pre_fechamento.py:110` | Molde fixo com até oito gavetas e contagens de largura variável, sem checagem do total. `app/folha/management/commands/pre_fechamento.py:105`, `app/chamados/services/fila_por_causa.py:343` | DP. O comando soma o sucesso. A recusa para o lote **depois** de marcar feitas as pautas anteriores da empresa; não há atomic que reúna fechamento e substituição. `app/folha/management/commands/pre_fechamento.py:52`, `app/folha/management/commands/pre_fechamento.py:98` |
| **A4, documento vencido** `app/ponto/services/ausencia.py:1430` | Até **379** com nome de 200 e código de tipo de 30. `app/ponto/services/ausencia.py:1432`, `app/colaboradores/models.py:320`, `app/ponto/catalogo/ausencias.py:58` | DP. O chamador recebe contador booleano de pauta. A tentativa é atômica, e a exceção vira registro de falha e `False`. `app/ponto/services/ausencia.py:1383`, `app/ponto/services/ausencia.py:1425`, `app/ponto/services/ausencia.py:1447` |
| **A1, férias recusadas** `app/ponto/services/ausencia.py:1619` | Cinco datas mais contagem, nome até 200 e motivo de exceção interpolado sem teto local. `app/ponto/services/ausencia.py:1582`, `app/ponto/services/ausencia.py:1616`, `app/colaboradores/models.py:320` | DP. A sincronização preserva a lista de recusadas no retorno e ignora o booleano da pauta. A falha da pauta é registrada e a sincronização segue. `app/ponto/services/ausencia.py:1589`, `app/ponto/services/ausencia.py:1629` |

## 3. Quem precisa partir e quem precisa recusar

- **Transbordo observado no anexo:** pago × devido do passivo exportado. A cópia já reparte esse corpo. Também já repartem `pauta_pago_x_devido_exportada`, `pauta_folga_nao_definida_exportada` e a correção do Plano de Folgas. O anexo não mede estouro em produção atribuível aos demais emissores. **[nao verificado]** `app/docs/BACKLOG.md:1832`, `app/chamados/services/passivo_validado.py:236`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:167`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:119`, `app/escala/folgas.py:863`
- **Migrar `pauta_dia_em_aberto` no mesmo pouso.** É o empacotador paralelo já registrado. Usar `partir_em_pautas` antes de gravar, manter a cabeça com decisão e levar os itens que excederiam a cabeça para as filhas. A criação e o `--completar` precisam de um atomic por empresa, porque a existência de qualquer filha bloqueia a retomada. `app/docs/BACKLOG.md:1833`, `app/pautas/management/commands/pauta_dia_em_aberto.py:34`, `app/pautas/management/commands/pauta_dia_em_aberto.py:117`, `app/pautas/management/commands/pauta_dia_em_aberto.py:139`
- **Listas com estouro possível no código:** férias, aparelhos compartilhados e tranca. Proponho empacotar os itens nesses produtores antes do pouso da recusa, pois hoje uma falha pode parar um lote ou deixar uma tranca aplicada sem o avis

[truncado em 20000 de 25857 caracteres]

## 17/12 14:33 · sessao b1d50a9d9e42 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: contar chamados vivos de cluster com fato sem medição | onde: app/docs/BACKLOG.md:2100

Percorri o anexo vivo de **EFEITO-NONE-UM-LEITOR** até **REGULARIZACAO-ORDEM-DE-TRAVA**, linhas **2092–2495** do BACKLOG da cópia. A próxima candidata que depende de contagem é **O169-CONTADOR-NAO-MEDIDO**. A identidade Git da cópia com o hash informado e o estado individual de B3 sem registro fornecido ficam [nao verificado]. `app/docs/BACKLOG.md:2092,2100,2495`

A entrada exige defeito atual, medida em colaboradores e dias, e avaliação da saída na origem. Abaixo de 10 colaboradores, a exceção exige dinheiro errado já exportado. O placar registrado é **19/20**. O corte do 20 preserva a exceção de bug provado em produção. A moratória geral de instrumento caiu, com pouso próprio pela L-105. B3 armado segura o merge de mão única. `CLAUDE.md:233–238` · `app/docs/HANDOFF-SESSAO.md:35` · `app/docs/CORTES.md:530,647` · `app/docs/RELATO.md:4498` · `app/docs/LEIS.md:133,140` · `bin/disjuntor.py:2464–2507`

## Primeiras decisões, na ordem

| Linha | Julgamento |
|---|---|
| **EFEITO-NONE-UM-LEITOR** | **Lista ao DP**, como já anotado. A divergência permanece na cópia: `None` suprime no fechamento, fica fora dos dois conjuntos no coletor, vira `ABONADO` no rótulo e recebe a faixa `atestado` na precedência. O dado mede **6 registros, 3 aprovados em entregue e 0 em aberta**. Colaboradores distintos, dias e dinheiro errado já exportado [nao verificado]. A cura cruza `fechamento.py` da **FOLHA-ONLINE** e `dia_decidido.py` da **A4** e da **HJ-071**. `app/docs/BACKLOG.md:2092` · `app/ponto/services/fechamento.py:889–912` · `app/ponto/services/efeito_ausencia.py:53–65` · `app/ponto/services/dia_decidido.py:517–537` · `app/ponto/precedencia.py:76–79` · `x_arquivos_em_voo.md:2–3,159,164–165` |
| **SNC2-FILA a C20-O169** | SNC2, os dois censos concluídos e C20-O169 têm baixa. **MEDE-CLEAR-X-COMPACT** é medida em curso. **CODEX-QUEIMA-B** tem baixa na conciliação. `app/docs/BACKLOG.md:2093–2098` |
| **O169-ATA-VAZIA-FOLGA** | **Já faz.** O juiz reconhece `trabalha=False` antes de exigir `orfas` e `lampadas`. O teste existente dá à folga uma ata com listas vazias. O saldo é o caso de teste com `ata={}`. Colaboradores e dias de defeito [nao verificado]. `app/docs/BACKLOG.md:2099` · `app/chamados/juizes.py:507–522` · `app/ponto/services/cluster_espurio.py:23–39` · `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:108–109` |
| **O169-CONTADOR-NAO-MEDIDO** | **Falta medir colaboradores e dias.** O runtime conserva o chamado vivo quando o fato é `None`. O vigia mede pendências de abertura/fecho e encerrados com assinatura viva. Falta a contagem dos **vivos com fato sem medição**. A validação de cadastro ou o aviso na emissão não cobre uma célula ou ata que falte depois; o próprio vigia é o ponto de leitura do saldo. Os dois arquivos desse recorte ficam fora da lista em voo. O registro posterior sobre **encerrados** tem outro universo. `app/docs/BACKLOG.md:2100,2743` · `app/ponto/services/cluster_espurio.py:55–80,90–101` · `app/ponto/management/commands/detectar_cluster_espurio.py:65–104` · `x_arquivos_em_voo.md:1–236` |
| **O169-LIMIAR-15-DUPLO** | Os dois limites continuam em **15 minutos**. A classificação da sobra usa instantes; a assinatura do chamado usa `HH:MM` da ata e exige lâmpada apagada. A duplicação está confirmada. Divergência em colaboradores e dias [nao verificado]. O registro pede definir a assinatura comum antes da cura. `app/docs/BACKLOG.md:2101` · `app/escala/orfa_classe.py:14–24,88` · `app/ponto/services/cluster_espurio.py:29–39` |
| **HJ-INGESTAO a PAUTA-08-FILA-OPUS** | HJ-INGESTAO e H12H06-SEPARA têm baixa, F-346 pousou e B-SIMPLES foi absorvida. **B-COMPLEMENTO** segue com B-A. O saldo de **B-A** é apply/recalculo e pauta, com `!` registrado para a 08. **PAUTA-08** mediu **6 entregues + 1 fora de entregue**, com 3 diferenças e dias [nao verificado]. **PAUTA-08-FILA-OPUS** cruza o comando de pauta da **PAR**; a cópia ainda pula cada pauta feita individualmente na reversão. `app/docs/BACKLOG.md:2102–2109` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:251–273` · `x_arquivos_em_voo.md:187–190` |
| **ESPURIA-E-O-QUE-E a CL14-FERIADO** | **ESPÚRIA** mediu **477 dias**, 175 na classe dia sem trabalho; colaboradores [nao verificado]. Segue como quadro e decisões de dono, porta ou tela. **H12H06-A-FILA** tem saída de rótulo/teste. **LASTRO-FOLGA** perdeu a premissa para **83 dos 89 registros**: o saldo vai à LASTRO-FAIXA. **TIPO** e **CADEIA** saíram da grade; **PREPARA** encerrou a leitura. **FERIADO-POR-POSTO** pousou e deixou o P4 à parte. **CL14** traz **3 colaboradores e 4 dias**, com conferência caso a caso e proibição de editar célula/escala por código. `app/docs/BACKLOG.md:2110–2117,2253` |
| **UMA-OBRA-FERIADO a A-TELA-V18-FILA** | **UMA-OBRA** encerrou. **P4-TRAVA-N** espera resposta. **SUITE-OOM** cruza `bin/suite.sh` da **ACORDA**. **HOOK-COBRA** pede contrato; **MAPA-F5** é leitura e **F5-V1** foi substituído. **PORTA-CONFERE** e **C3** cruzam `chamados/models.py` do **DESLIGADO** e da **FOLHA-ONLINE**. A tela principal pousou; na **V18-FILA**, os saldos de cartório e K6 cruzam a **FOLHA-ONLINE** e o volume de cada defeito fica [nao verificado]. `app/docs/BACKLOG.md:2118–2127` · `x_arquivos_em_voo.md:13,61,109,155` |

## Restante do trecho

| Linhas do BACKLOG | Julgamento |
|---|---|
| **2128–2136** | **NOTURNO** foi desdobrada, e a janela A pousou. **RÉGUA-TICKETS** tem pouso próprio; efeito operacional atual [nao verificado]. **DIA-DO-PAR** espera a **PAR** e cruza `turnos.py` da **ACORDA**. **RAIZ-REAGE** espera liberação do caso e **CARTÃO-DIZ-O-FATO** segue como registro; os caminhos de regeneração e fio estão em voo. **REG-EXTERNA-FATO-DE-CHAO** ainda omite a classificação explícita na chamada. O dado traz **0 na comp. 11 e 2 pessoas no estoque**, ambas em exportadas; dias e diferença paga [nao verificado]. Cruza `regularizacao_ext.py` e `registro_batida.py`. **CARIMBO-SEM-PLANTIO** fechou com **3 pessoas/8 dias**. Os achados restantes da janela A seguem no motor e fechamento. `app/docs/BACKLOG.md:2128–2136` · `app/chamados/services/regularizacao_ext.py:61–72` · `app/ponto/registro_batida.py:202–210` · `x_arquivos_em_voo.md:5,70–72,152,159,193` |
| **2137–2149** | **SEGREDO-ARGV** e **VIGIA-IDS** são instrumentos; incidente operacional e alcance [nao verificado]. **PARTIDO-HE** tem contraste registrado de **0 × 25,7 min**, sem frota medida; o recorte de motor exige `!`. **PAUSA-ENTRE-PARES** também exige `!` de escopo. **FERIADO-SEM-LIMITE** e **A4-ESPELHO** pousaram. **A4-FILA** cruza `dia_decidido.py` e `api/views.py`; o item **HISTÓRICO** já está em voo, com **12 pessoas/21 lançamentos**, dias distintos [nao verificado]. **A4-TEXTO** é correção na fonte da frase, no mesmo arquivo. **PASTA-HOST** mede 9 selos, com efeito atual [nao verificado]. **BORDA-SEMIABERTA** já tem construtor no registro. **GUARDA-EXPORTADAS** encerrou; **REG33** é **1 pessoa**, com DIFF anterior e aviso ao DP pela L-113, e cruza a porta de regularização em voo. `app/docs/BACKLOG.md:2137–2149` · `app/ponto/motor_calculo_v2.py:1127–1143` · `app/ponto/services/dia_decidido.py:148` · `app/docs/LEIS.md:160` · `x_arquivos_em_voo.md:2–3,55,72,164–165` |
| **2150–2162** | **E1-PREVISAO** cruza cadastro de tipo, célula e fechamento. **GUARDADAS** acompanha a E1 e a pauta exportada. **DXG** e **E1-LEIS** já trazem construção. **INTERMITENTE-PAR-LONGO** pede identificar qual juiz decide o par antes de virar fatia. **FILA-DA-TRAVA** é ordem de instrumento; **WRAPPER-MODELO** foi despachado e **WT-REUSADA** cruza a área do wrapper em voo. **GUARDA-10** pousou. **QUEIMA** é despacho e **MEDE-PRE-EXPORT** é medida. **MESA-BOTOES** ainda expõe os dois POSTs que caem no aviso final, cruza `modal_fio.html` e `fio.py` e traz um chamado literal; dias [nao verificado]. **MESA-VALIDA** tem três chamados de prova, ainda pede leitura de lei e cruza os serviços de validação e materialização. `app/docs/BACKLOG.md:2150–2162` · `app/templates/chamados/partials/modal_fio.html:188–205` · `app/chamados/services/fio.py:1014` · `x_arquivos_em_voo.md:71,76,95,135,151,159,196–205` |
| **2163–2178** | **UI-EDITAR-RAIZ** e **RESOLVER-PASSA-NA-FRENTE** pousaram. **PAR** já tem execução e ordem próprias. **INTERMITENTE-19H** espera a PAR. **GUARDA-LE-O-JUIZ** cruza `fechamento.py`. **INTERJORNADA** tem lei escrita e está registrada como alerta. A guarda de 11 h da cópia é da **permuta**; alcance do alerta geral [nao verificado]. **PORTA-DO-RESOLVER** está sem vez. **HORA-FALTOU-APLICADA** cruza materialização. **A-TELA-PARTE-2** espera PAR, com **55 pessoas/79 dias** para calendário × PDF e **66/101** para aberto e ok. **VIGIA-TMUX** tem congelamento próprio e **HEARTBEAT** pede contrato. A tela de feriado pousou. **BOTÃO-CORTADO** já põe o botão em área própria acima da região rolável; **FAIXA** tem uma ressalva de smoke, com alcance em pessoas e dias [nao verificado]. **FERIADO-L086** exige apuração e motor; **RAIZ-17** é insumo da RAIZ, com **17 perguntas**, pessoas e dias [nao verificado]. `app/docs/BACKLOG.md:2163–2178` · `app/docs/LEIS.md:155` · `app/ponto/portas/celula.py:1057–1079` · `app/templates/colaboradores/partials/_calendario_grade.html:97–100` · `x_arquivos_em_voo.md:70–71,116,159,195` |
| **2179–2209** | **PDF-CORTA-POR-QUÊ** pede dossiê; a contagem de corte [nao verificado]. **CDV** pousou; D1, D4 e 11 dígitos têm baixa. **D2** ainda deixa a chave crua no copiloto; cabe publicar o rótulo pela origem, que já tem a frase. Pessoas e dias de exibição [nao verificado]. **D3** cruza os escritores de vínculo/desligamento em voo. **OS6** pousou; **TURNO-ABERTO-CLASSE** tem **160 saídas** no registro e pede DIFF, reversão e prova de frota para o apply. **VESTIBULINHO** é leitura; **CSF-B2b** e **RELÓGIO** seguem para E4C. **VIGIA-ÓRFÃS** mede **3.735 órfãs reatáveis** como insumo do leitor de instrumento; pessoas/dias do efeito [nao verificado]. **PRECEDÊNCIA-FERIADO** pede aval; **FILA-OPUS** e **BOTÃO-EM-FOLGA** pedem avaliação pela origem; **VIEW-EMPRESAS** cruza `ponto/views.py` e pede censo das portas irmãs. **CHAVE-PELA-TELA**, **MARCA-NO-POST** e **P4** pedem corte/aval ou MAPA-TRAVAS. **FALTA-SEM-JORNADA** fechou com **2 dias de cadastro**. **MAPA-TRAVAS**, **WATCHDOG** e **SUITE-OOM-ESTADOS** são registro, instrumento ou especificação. **P4-MÍNIMO** tem aval devolvido. **SIMPLIFICA** tem duas versões substituídas e V3 pousada; **FILA**, **PODA** e **QUARENTENA** seguem como saldos de instrumento, conduta ou teste, com efeito atual [nao verificado]. `app/docs/BACKLOG.md:2179–2209` · `mensageria/nucleo/ferramentas.py:1198–1203,1247–1252` · `app/folha/views.py:15–18` · `x_arquivos_em_voo.md:82–84,91,121–122,226–227` |
| **2210–2247** | **E4D-ENSAIO** foi feito. Os complementos **FERIADO** aguardam revisão, condição ou confirmação; **A5** é só prévia de sombra. **F5-82**, **REABERTURA**, **EXPLICADOR**, **SILÊNCIO-ADMIN** e **ATO-EM** seguem na espinha e cruzam arquivos de chamados em voo. Os **119 cartões** da reabertura são cartões, com pessoas/dias [nao verificado]. **MEDIDA-FOLHA11**, **FOLHA11-PELA-PRÁTICA** e os registros de **CADERNO/CRUZA** são leitura, ordem ou corte; **RAIZ-F1** exige aval próprio. **E4D-LINHA-FÍSICA** é da E4D. **OUTBOX-PUSH** cruza emissores em voo e pede migração; **3 fluxos**, com atos revertidos e alcance [nao verificado]. **REGENERA-TOMA-CÉLULA** pede dono e cruza `portas/celula.py`. **PREVISTO-SEM-RECORTE** ainda invalida pelo colaborador inteiro e cruza `signals.py` e `fechamento.py`. **CODEX-FECHA-VOLTA** tem congelamento registrado. **FERIADO-NASCER**, **PONTA** e **CADEIA-V2M** são saldos registrados, com arquivos das respectivas origens em voo. **TIPO-ITEM3** segue no desenho, **RAZÃO** cruza o escritor do fechamento, **COL306** é caso de prova, **CASO-LITERAL-14** foi homologado, **ÓRFÃS-VOLTOU** tem rito próprio de apply e **TIPO-ITEM1** já registra construção de instrumento. `app/docs/BACKLOG.md:2210–2247` · `app/escala/signals.py:137–151` · `app/ponto/services/fechamento.py:1954–1960` · `x_arquivos_em_voo.md:61,67,70–71,86,128,134,151,155,159,192,207–209` |
| **2248–2287** | **FIO-DUP** cruza `chamados/models.py` e `cartorio.py`; **BUG31** pousou. **LEIS-NA-VOLTA** tem congelamento próprio; **CODEX-FAZ-TUDO** pede prova de uso; **PENDURADAS** é despacho de recomposição. **LASTRO-FAIXA** é condição do 20 e cruza a FOLHA-ONLINE no recorte de 41 arquivos. **PDF-HHMM**, **C20-JUIZ**, **FIO-MUDO** e as portas ESPÚRIA já fechadas têm baixa. **TRIAGEM-V6** é POS-20. Os dois saldos **FIO-MUDO** cruzam modelos, fio e emissão; **LEI-FIO-MUDO-B** tem desenho parado. **DST-SAÍDA** vai ao motor; **DIAPAGO-FOLGA** mediu **0 dias causais**; **COL741** tem **1 pessoa/1 dia**, com dono pendente e fechamento em voo. **AUSÊNCIA-UMA-VIGENTE** mantém o defeito de somar faltas sem passar pela cobertura vencedora: **4 dias, 3 exportados**, com `!` para o apply; o leitor `folha/export.py` está em voo. **ESPÚRIA-TELA** tem saída simples, e **DECLARADA** e **CARD-FERIADO** são perguntas registradas. **RETRATADA-NO-APP** cruza a API. **ATELA-PERGUNTA** e a **PÍLULA** principal pousaram; o **SALDO DA PÍLULA** cruza views e os **930 dias** são da lista ao DP. **CLASSE-D** está sem vez. **PAINEL**, **PLANTIO**, **PUSH** e **VIGIA-PLANTIO** têm baixa. **SELO-SEM-RELÓGIO** pertence ao ESMERIL-V2. **ESMERIL-SEMÂNTICA** tem saída simples; **INSTANTE** pousou; **DIA-DO-TURNO**, **BORDA** e **DIAS-PREVISTOS** cruzam leitores em voo. Os **2 colaboradores** citados para dias previstos são casos da 08; dias afetados na frota [nao verificado]. `app/docs/BACKLOG.md:2248–2287` · `app/folha/export.py:125–143` · `x_arquivos_em_voo.md:55,61,67,70,139,155,159,170–172` |
| **2288–2364** | **PUSH-14**, **L-123**, **COTA**, **VIGIA-DISCO**, **N4**, **PORTÃO**, **B4**, **ROTA** e os comboios são instrumentos, despachos, provas em curso ou saldos com vez própria. **ESMERIL-V2-PLACAR** e **SEM-POLÍTICA** aguardam a obra dona ou cruzam leitores em voo. **V2-MOTOR**, **LOTE-VALIDAR**, **E-SEM-VIVA**, **PWA**, **DUAS-TELAS**, **FÉRIAS** e **UI-CÂMERA** têm baixa, pouso ou registro de medida. **BO-V2** espera as portas apontadas. **COL451** mede **1 pessoa/3 dias** e **FURO-ABONO** **1/1**. **ABONO-CATÁLOGO** mede **12 pessoas e 73.380 min**; dias [nao verificado]. A cópia ainda soma previsto descoberto pela classe genérica `ausencia`, e `dia_pago.py` está em voo. **ABONO-PARCIAL-TETO** fechou; **ABONO-SAÍDA** já tem candidata e rito de pouso. **R1** mede **2 dias-colab**, com cura no dossiê da obra. **RAMO2-B**, **HERANÇA** e **L097** têm pousos registrados com saldos próprios. **PAUSA-PARTIDO** mediu **0** no universo da comp. 11. **PAR-RELÂMPAGO-OPUS** cruza motor protegido, export e turnos. **FERIADO-UM-JUIZ**, **HERANÇA-D1** e **K1** seguem as dependências do motor; a classe comercial com previsto zero está sem vez. **DESLIGADO** está em voo e **OS7** espera atos de tela. **FDS-C6** mede **3 pessoas/3 dias** e cruza `turnos.py`. **FDS-C7** tem baixa; **S1-C1/C2/C4/C5** têm donos de obra. **S1-C2** mede **38 chamados/10 pessoas**, dias [nao verificado], e segue na **F5-82**. **S1-C3** está sem vez. `app/docs/BACKLOG.md:2288–2364` · `app/ponto/services/dia_pago.py:421–437` · `app/docs/RELATO.md:6609–6610,7586` · `x_arquivos_em_voo.md:5,13,52,53–97,139,156,165,196–205` |
| **2365–2429** | Os **INVENTÁRIOS**, **REMÉDE**, **CENSOS**, **PIRÂMIDE**, **TESTE-DO-ESTRANHO** e os registros de colheita são leitura, medida, documentação ou passos de obras já abertas. **DOCS** espera o fim de semana; **SEÇÃO-TESTES** também. **UI-RESCISÃO-UNIVERSO** registra **8 de 475 FM**, com pessoas/dias [nao verificado], e pede dossiê do escritor e leitor. **GRADE** tem congelamento e condição nomeada no registro. **B3-NAO-SEI** cruza `disjuntor.py` em voo. **VÃO-JUIZ** está sem vez antes do 20. **OS6-BOTÃO** tem baixa. **L130-DUPLO**, **ABSORÇÃO-PAR** e **RETRATAÇÃO-PAR** cruzam validação, materialização e modelos. **RELAVRA-11** está em preparo de apply; **E4B-NOS-24** é a leitura prévia; **CONTADOR-ELEGÍVEIS** pede contrato. **E4D-PROJEÇÃO** espera F6/F7, F9, F5, F3 e B2b; os itens de ensaio, conclusão, ato futuro e pureza ficam nessa sequência. **CADERNO/F5** e **DST** têm estados próprios. **RESTORE** tem condição expressa. **RAJADA** segue com E4C, com **19 chamados de 1 pessoa**. **SUITE-ROTEIA**, **V6-LISTA** e **O30-MÍNIMA** têm pouso registrado. `app/docs/BACKLOG.md:2365–2429` · `x_arquivos_em_voo.md:52,61,71,76,109,116,203` |
| **2430–2495** | **CRON-SOMBRA** espera desenho; **CRON-MORTO**, **RELATO-ENXUTO** e **SELO-SÓ-FILA** têm pré-requisitos escritos. **RETRATO-LINK**, **CRON-PRAZO-14**, **MAPA-LIGADO**, **CODEX-ESTADO**, **PENDÊNCIAS** e **V6-OUTPUT** têm pouso, baixa ou encerramento. **HE-DOIS-PARES** é da PAR, com **11 pessoas/25 dias na 09** e **9/12 na 11**; valor [nao verificado]. **ROTA-D** cruza a suíte em voo. **SONDA-RAMO2** é medida. **CUSTO**, **ACORDA**, **SOMBRA-PORTÃO** e **B3-POR-EFEITO** seguem os próprios recortes, com `disjuntor.py` e scripts de coordenação em voo. **E4D** recebe as corridas, carimbos e grupos de F5. **FALTA-MOVE-TXT** tem **53 pares colab-comp**, com causa em aberto para 19 retidos; dias [nao verificado]. **F5-H4**, **CONTADOR-TEXTO**, os saldos do **OPUS**, **MUTANTES-MAIN** e **T43** são teste, contador ou complemento, vários em arquivos de chamados já ocupados. **CRON-HOST** e **E4B-BASE** são instrumento; **MOTIVO-DO-SUCESSO** cruza `validacao.py`. **INVALIDAR-PREVISTO** ainda alcança toda competência com carimbo e cruza `escala/signals.py` e `fechamento.py`; a linha mede **6 FM**, com **zero mudança do valor gravado**. **CODEX-MODELO**, **B3-REPROVAÇÃO** e **POSTMORTEM** estão registrados como instrumento. **E4C-F0/F8**, **DST-C6/C7** e **DP-LOTE** têm pouso. **ESPÚRIA-C11** tem saldos no espelho/juiz em voo; **OPUS-1** fechou, e **OPUS-2–5** ainda são prova, leitor ou rótulo. **CADEIA-PASSO-1** cruza cartório. **DST-ESCRITOR** cruza `triagem_batida.py` e `justificativa.py`. **REGULARIZAÇÃO-ORDEM** segue no problema de ordem de travas e cruza o fecho de chamados. Reprodução atual, colaboradores e dias [nao verificado]. `app/docs/BACKLOG.md:2430–2495` · `app/escala/signals.py:137–151` · `app/ponto/services/fechamento.py:1954–1960` · `x_arquivos_em_voo.md:13,61,76,89,109,155,159,161,165–168,203,207–209` |

## Sonda única de contagem

Para **O169-CONTADOR-NAO-MEDIDO**, a sonda usa o recorte do vigia, o juiz do dia forte e o mesmo leitor da célula. Distingue chamado sem dia forte de par com dia conhecido e fato `None`. A janela de 14 dias pertence à abertura, então a contagem dos vivos usa todas as idades. Adotei o molde da 1712ad enviada, com transação de leitura e saída só de totais. O texto da 1712ab e o resultado da execução ficam [nao verificado]. `app/docs/BACKLOG.md:2100` · `app/ponto/services/cluster_espurio.py:42–80,178–191` · `app/ponto/management/commands/detectar_cluster_espurio.py:65–85` · `app/chamados/juizes.py:90–133` · `app/docs/RELATO.md:8733` · `x_lista_1712ad.md:5`

```python
import logging
from collections import Counter

from django.db import connection, transaction
from chamados.catalogo.motor import VIVOS
from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador
from escala.models import CelulaDia, EscalaColaborador
from ponto.services.cluster_espurio import MODULO_ORIGEM, _leitura_da_celula

logging.disable(logging.CRITICAL)
totais = Counter(vivos=0, sem_dia_forte=0, fato_none=0)
pares = set()

with transaction.atomic(), connection.cursor() as cursor:
    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    escalas = EscalaColaborador.objects.filter(
        ativa=True, data_fim__isnull=True, colaborador__situacao="ativo",
    ).values("colaborador_id")
    vivos = ChamadoColaborador.objects.filt

[truncado em 20000 de 20671 caracteres]

## 17/12 14:32 · sessao 732b221f0bf9 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: preservar a deduplicação do recibo legado e vincular morte e baixa à lease realmente adquirida | onde: bin/rc_sem_colher.py:487

## Cinco bloqueios de `x_6`, na ordem do laudo

1. **Disparo duplo — parcialmente curado. BLOQUEIO 1.** O `75` do verificador deixou de autorizar retry. Para o mesmo par e recibo, `RECUSA` ocorre antes do GO, uma reserva sem `FIM` continua segurando o par se o leitor morrer, e o relógio recuado adia a tentativa pela comparação de idade. A republicação por si só preserva esses freios. O furo novo é republicar **o mesmo recibo** apontando para outro `lanca.sh` que execute o mesmo elo. Um `LANCADO` legado sem `FIM` sai do índice da obra, e a deduplicação só consulta o novo par. Com a admissão livre, sai outro GO. O selo do legado troca o recibo e deixa esse caso descoberto. O mesmo tratamento pode calar um recibo verde novo no caminho antigo se o relógio recuar: `consumiu()` aceita a hora do `LANCADO` legado sem comprovar a identidade do recibo. `bin/acorda.py:574`, `bin/acorda.py:600`, `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:487`, `bin/rc_sem_colher.py:572`, `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:787`, `bin/rc_sem_colher.py:798`, `bin/tests/test_colher_rc.sh:1291`

2. **Reserva órfã — há saída operacional, com a falha de segurança do item 3.** O leitor fecha com `FIM`. Se ele morrer, o cron configurado para rodar a cada minuto reconcilia na primeira passagem com prova suficiente. A sessão pode pedir a baixa sob `lanca.lock`, sem prazo automático. `SEM_GO` libera o mesmo par a partir de 180 s, se houver plano elegível. A cauda sem quebra de linha impede inclusive a baixa e depende de reparo da trilha. Dos 16 pares de produção descritos, o formato PID único por si só deixa de travar *outros* pares. Quais obras e recibos estão envolvidos e o que ficou preso depois do pouso [nao verificado]. `bin/acorda.py:373`, `bin/acorda.py:419`, `bin/acorda.py:468`, `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:737`, `app/config/crons.py:346`, `x_2_brief.md:34`

3. **Morte por suposição — parcialmente curada. BLOQUEIOS 2 e 3.** Com a pasta original registrada corretamente, a lease herdada barra `MORTE_SEM_RECIBO`. PID `0`, início ausente e erro de leitura como `EACCES` ficam incertos. `ENOENT` conta como morte do PID, e reserva antiga sem inode fica fora da reconciliação automática. `bin/acorda.py:403`, `bin/acorda.py:427`, `bin/acorda.py:436`, `bin/rc_sem_colher.py:340`, `bin/codex_admissao.py:265`, `bin/codex_admissao.py:294`

   - **BLOQUEIO 2 — o inode registrado pode ser o da pasta errada.** A ACORDA fotografa a pasta A. Antes da admissão, B ocupa o caminho e o titular toma e confere a lease de B. A volta ao caminho depois de `CONFERE` e antes do segundo `lstat`. A ACORDA grava A e dá GO com a lease de B, pois o titular abre o executor sem revalidar a pasta no GO. Se executor e leitor morrerem, um descendente ainda pode segurar B enquanto a reconciliação trava A e grava `MORTE_SEM_RECIBO`. `bin/acorda.py:563`, `bin/acorda.py:275`, `bin/acorda.py:582`, `bin/acorda.py:588`, `bin/acorda.py:436`, `bin/acorda.py:446`, `bin/codex_admissao.py:276`, `bin/codex_admissao.py:288`
   - **BLOQUEIO 3 — a baixa pode fechar uma reserva antiga com descendente vivo.** Numa reserva da f2 com três campos e `LANCADO` com executor e leitor, ambos podem ter saído enquanto um descendente mantém a lease da pasta movida. A baixa toma a lease da pasta substituta e só consulta `/proc/locks` para reservas de quatro campos. A sessão chama `--baixa-manual GATILHO LANCADOR MOTIVO`; a porta usa `lanca.lock` exclusivo e grava `FIM` com código `?`, recibo `-`, `origem=manual` e justificativa em hexadecimal. Para o mesmo par e a mesma identidade de recibo, esse `FIM` continua barrando outro GO. Presença do formato misto no host [nao verificado]. `bin/acorda.py:476`, `bin/acorda.py:484`, `bin/acorda.py:495`, `bin/acorda.py:498`, `bin/acorda.py:501`, `bin/acorda.py:622`, `bin/rc_sem_colher.py:407`, `bin/rc_sem_colher.py:637`

4. **Recusas reais de vez — curado para o verificador; suíte real ainda sem cobertura.** O único papel que a ACORDA lança pelo wrapper é `verificador`. O gate bloqueante e a espera de slot desse papel ficam fora de `_prazo_espera`, que só recusa por prazo no construtor. É coerente devolver o `75` do verificador à sessão, com `LIMITE` ou divergência. A suíte direta é outra porta. O selo comprova a classificação de um `75` simulado, mas a suíte da cópia traduz o `75` remoto em `1` e, com `ACORDA_GERACAO` preenchida, devolve `71` antes de chegar à trava local. Essa perda na rota já existia na base. `bin/acorda.py:162`, `bin/acorda.py:177`, `bin/acorda.py:569`, `bin/codex_pergunta.sh:938`, `bin/codex_pergunta.sh:955`, `bin/rc_sem_colher.py:572`, `bin/suite.sh:390`, `bin/suite.sh:807`, `bin/suite.sh:829`, `bin/tests/test_colher_rc.sh:1181`

5. **Republicação durante os 120 s — curado para a recusa registrada do mesmo par e recibo.** `_vez()` conserva a espera pela identidade do recibo, inclusive após republicar o plano. O cron exige idade de pelo menos 120 s e janela inferior a 180 s. O selo cobre a republicação tanto após `RECUSA` quanto após `FIM` sem vez. `bin/rc_sem_colher.py:158`, `bin/rc_sem_colher.py:651`, `bin/rc_sem_colher.py:798`, `bin/tests/test_colher_rc.sh:1194`

## Prova, censo, selo, custo e mutante

**Prova da chamada.** `SEM_VAGA` de admissão sai da sondagem de vagas ou da resposta do titular e é gravado antes do GO. Para `LIMITE`, inode, offset e tamanho observado eliminam o prefixo de uma chamada anterior e rejeitam a troca do arquivo. O titular ainda abre o `.out` pelo nome, em append, e o leitor mede o fim quando recebe o RC. Um append de outro escritor no mesmo inode dentro desse intervalo entra na leitura. O laudo `.md` vai para arquivo próprio, mas o stderr do CLI é recopiado e pode fornecer a frase literal antes de o wrapper decidir `LIMITE`. A classificação por essa frase já existia na f2. Ocorrência no host [nao verificado]. `bin/acorda.py:252`, `bin/acorda.py:275`, `bin/acorda.py:301`, `bin/acorda.py:352`, `bin/acorda.py:576`, `bin/acorda.py:590`, `bin/codex_admissao.py:294`, `bin/codex_pergunta.sh:1088`, `bin/codex_pergunta.sh:1099`, `bin/codex_pergunta.sh:1142`, `bin/codex_pergunta.sh:1194`, `x_6_laudo_f2.md:5`

**6. Censo.** Em execução, o parser de `rc_sem_colher.py` lê os dois formatos de reserva e `LANCADO`, `RECUSA`, `FIM` comum e `FIM` manual. `colher_rc.py` usa o mesmo parser. A ACORDA o usa na passagem, no fechamento pelo leitor e na baixa, além de conferir a última quebra de linha. Nos selos, `test_colher_rc.sh` lê eventos e detalhes de fixtures. `test_rc_sem_colher.sh` escreve formatos de fixture e lê o veredito. Em `test_acorda.sh`, os leitores por coluna aceitam o envelope de sete colunas, mas `_rastro` exige quatro campos em `RESERVADO`/`SEM_GO` e cinco em `LANCADO`; rejeita o PID único e o `FIM` manual. Consumidores externos [nao verificado]. `bin/rc_sem_colher.py:356`, `bin/colher_rc.py:113`, `bin/acorda.py:375`, `bin/acorda.py:478`, `bin/acorda.py:553`, `bin/tests/test_colher_rc.sh:474`, `bin/tests/test_colher_rc.sh:1347`, `bin/tests/test_rc_sem_colher.sh:1139`, `bin/tests/test_acorda.sh:162`, `bin/tests/test_acorda.sh:175`, `bin/tests/test_acorda.sh:181`, `bin/tests/test_acorda.sh:207`, `bin/tests/test_acorda.sh:251`, `bin/tests/test_acorda.sh:841`

**7. Selo.** A f3 mantém a garantia da f2 de segurar o par independente enquanto a reserva estiver incerta. O caso 5 agora cobra trilha vazia se a saída falhar antes da reserva e força a falha depois da reserva para continuar exigindo `SEM_GO`, espera antes de 180 s e um único GO depois. A saída por baixa do par independente é coberta em `test_colher_rc.sh`. Retirar o sufixo de `rc=1` mantém a exigência de devolver o recibo e confere com a decisão de rótulo. O dado registra falhas iniciais nos dois selos protegidos e `rc=0` nas últimas linhas. Reexecução nesta verificação [nao verificado]. `bin/tests/test_acorda.sh:373`, `bin/tests/test_acorda.sh:399`, `bin/tests/test_acorda.sh:956`, `bin/tests/test_colher_rc.sh:1243`, `x_2_brief.md:33`, `x_2_brief.md:35`, `x_4_contrato.md:56`, `x_9_red.txt:1`, `x_9_red.txt:18`

**8. Custo por pergunta.** Sobre a leitura integral já existente, o diff acrescenta classificação do legado, parsing do `FIM` manual e indexação da última tentativa aberta de cada par por obra. A consulta pode voltar a percorrer obras com mais de 24 h se tiverem reserva aberta e fazer até duas leituras de `/proc/<pid>/stat` por reserva examinada no diagnóstico. A nova varredura integral da trilha para validar um `FIM`, a leitura do `.out` e a sondagem de `/proc/locks` ficam fora da pergunta ao juiz. Tempo medido [nao verificado]. `bin/rc_sem_colher.py:246`, `bin/rc_sem_colher.py:390`, `bin/rc_sem_colher.py:407`, `bin/rc_sem_colher.py:487`, `bin/rc_sem_colher.py:1065`, `bin/acorda.py:362`, `bin/acorda.py:377`, `bin/acorda.py:459`

**9. Mutante provável.** Retirar só a checagem do PID do **leitor** na baixa manual. A fixture põe o PID vivo no campo do executor e grava `0 ?` para o leitor. Falta o controle inverso, com executor morto, leitor vivo e lease já solta, que é possível entre o fechamento do descritor e a tomada de `lanca.lock` para gravar `FIM`. Sobrevivência por execução [nao verificado]. `bin/acorda.py:367`, `bin/acorda.py:373`, `bin/acorda.py:485`, `bin/tests/test_colher_rc.sh:1282`

## FILA

1. **Suíte real.** A tradução de `75` remoto em `1` antecede a candidata. O selo com `suite.sh` substituída deixa essa rota sem prova. `bin/suite.sh:390`, `bin/suite.sh:807`, `bin/tests/test_colher_rc.sh:1181`
2. **Origem de `LIMITE`.** A janela de bytes melhorou, mas o stderr compartilhado ainda pode fornecer o marcador literal. `bin/acorda.py:306`, `bin/acorda.py:317`, `bin/codex_pergunta.sh:1142`, `x_6_laudo_f2.md:5`
3. **Cauda incompleta.** O escritor termina a linha ou a manutenção da trilha a recompõe sob `lanca.lock`. Cron, leitor de `FIM` e baixa param até lá, sem teto automático. `bin/acorda.py:373`, `bin/acorda.py:382`, `bin/acorda.py:476`, `bin/acorda.py:544`
4. **Espera já aberta.** O laço repete o filtro a cada 5 s. Só chama o juiz de novo se houver `.rc` com ctime suficiente. Um `FIM` de morte sozinho pode deixar a espera ir até o teto de 300 s. `bin/disjuntor.py:4008`, `bin/disjuntor.py:4019`, `bin/acorda.py:446`
5. **Recusa de recibo novo no mesmo par.** Uma recusa de A em T pode impedir o registro da recusa de B em T+60, pois o limitador de escrita olha só o par. Se a vaga abrir em T+120, B pode lançar 60 s depois da sua própria recusa. O limitador é da base. `bin/acorda.py:576`, `bin/rc_sem_colher.py:663`, `bin/rc_sem_colher.py:803`, `x_6_laudo_f2.md:13`

Os cinco blobs conferem com os destinos do diff fornecido. A identidade Git da árvore no hash pedido e os efeitos no host [nao verificado]. `x_1_diff_f3.patch:2`, `x_9_red.txt:1`

## 17/12 14:30 · sessao c6861121ab10 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: nomear a dona do B3 na porta do TXT e confirmar os destinos de A1 e B7 | onde: app/docs/BACKLOG.md:2185

## 1. Aval e ordem viva

A divergência está no item 3. Ele manda encaminhar os cinco defeitos às donas citadas no laudo, mas a única dona inequívoca entre A1, B1, B3 e B7 é a O317. No B3, o laudo cita uma dona para **limitar a matrícula no cadastro**, uma mudança separada da correção do **POST que aprova antes de validar**. A linha do cadastro também está fechada sem obra. A distinção muda o destino do RED e o cumprimento do `PRONTO`. `x_aval.txt:1` · `x_laudo.md:33` · `x_laudo.md:41` · `app/docs/BACKLOG.md:2185`

- **ORDEM-VIVA-1712-1320.** O novo corte retira a primeira vaga de Codex e de pista reservada à PAR e substitui, para a PAR, o `PRONTO` de estar no ar pelo encerramento sem pouso. Seguem a ordem das demais obras, as dependências reais e os portões de pouso. A vaga volta à primeira obra apta pela ordem vigente. `x_aval.txt:1` · `app/docs/BACKLOG.md:8` · `app/docs/BACKLOG.md:2009` · `.claude/skills/fila-e-dossie/SKILL.md:25` · `.claude/skills/fila-e-dossie/SKILL.md:35`
- **PAR-TXT-O10D-RUNNER-1612-1825.** Cai a prioridade total da PAR. Seguem a catraca `DIVIDA_DIA_DA_BATIDA` só descer, o teto medido e O10-D em vaga de sobra. A reserva da ACORDA já perdeu objeto na ordem das 13:20, que a registra entre as obras que saíram. A permissão para **construir** o runner em cópia e sombra já veio do corte das 13:20. A troca exige novo aval, com a sequência de pouso ESMERIL, PETREA wrapper e depois o restante. `app/docs/BACKLOG.md:3366` · `app/docs/BACKLOG.md:2009` · `app/docs/CORTES.md:684` · `x_aval.txt:1`
- **PAR-RECORTE-B-V2-1712-1050.** Segue a guarda de `f7b7d8cc0` e o tratamento das dependências pela fatia efetiva. Caem o recomeço da 1/7 depois da 7/7 e a concentração dos cinco defeitos na PAR. O passivo continua proibido neste aval. B1 antes de qualquer aplicação é pré-requisito para um ato futuro, cujo aval segue exigível. `app/docs/PROMPTS.md:3958` · `app/docs/BACKLOG.md:2164` · `app/docs/BACKLOG.md:3337` · `CLAUDE.md:189` · `x_aval.txt:1`
- **Lei e prova.** A sonda de leitura e o RED pela porta real cabem no rito. A medida usa as batidas apuráveis **antes do pareamento** da 11, cobre os quatro recortes do aval e apura HE, noturno e DSR por colaborador e jornada, com positivos e negativos em separado. Com diferença, volta ao chat para decidir o apurador isolado. Com zero, os casos vão à bateria v3 e à lista mensal do DP. A medida encerra uma entrega de leitura, enquanto a certificação de cálculo segue pela bateria. A lei de 23/11 e a regra da troca de vínculo continuam vigentes. A abertura de B8 como obra própria passa pela `ENTRADA-DE-OBRA` e pelo dossiê antes de construtor. Exposição de B8 e resultado da medida [nao verificado]. `x_aval.txt:1` · `CLAUDE.md:165` · `CLAUDE.md:233` · `.claude/skills/fila-e-dossie/SKILL.md:32` · `app/docs/CORTES.md:654` · `app/docs/LEIS.md:155` · `app/docs/LEIS.md:159`

## 2. Donas dos cinco defeitos

| Caso | O que o laudo cita e o que consta na cópia |
|---|---|
| **A1** | Cita `BACKLOG.md:1549` ao falar de admissão dos mesmos PKs e põe a prova na volta 22. Dona nominal ausente. A referência literal cai na O68 nesta cópia. A **O69 — VÍNCULO-DO-DIA**, que trata de dobra por sobreposição e está fechada, é a correspondência temática a confirmar. `x_laudo.md:11` · `app/docs/BACKLOG.md:1549` · `app/docs/BACKLOG.md:1551` |
| **B1** | **O317 — O306-PASSIVO-ENTRA-PELA-PORTA**, expressamente nomeada. A referência `:1806` do laudo corresponde à obra que está na linha `:1808` da cópia. `x_laudo.md:33` · `app/docs/BACKLOG.md:1808` |
| **B3** | Cita `BACKLOG.md:2176` para a mudança **separada** de cadastro. A linha correspondente é **CDV-CODIGO-11-DIGITOS**, fechada sem obra. Dona do defeito de aprovação antes da validação ausente no laudo. `x_laudo.md:41` · `app/docs/BACKLOG.md:2185` |
| **B7** | Cita `BACKLOG.md:2147` e `:2432` como referências da finalidade já avalizada. Dona nominal ausente no laudo. **PAUTA-09-TERCEIRO-LADO** é a linha viva que identifica B7 expressamente e ainda remete a cura à 7/7. É o destino a confirmar no encerramento. `x_laudo.md:53` · `app/docs/BACKLOG.md:2151` · `app/docs/BACKLOG.md:2438` · `app/docs/BACKLOG.md:3343` |
| **B8** | Sem dona citada. Já existe a **mesma classe geral** de perda de atualização por `save()` integral de instância antiga em **LOST-UPDATE-AUSENCIA**. **PREVISTO-ZERADO-SEM-GUARDA** também registra `save()` integral na aprovação do mensal. As duas linhas tratam de outros caminhos. A corrida específica em que o recálculo apaga a aprovação está sem linha própria identificada. `x_laudo.md:55` · `x_laudo.md:57` · `app/docs/BACKLOG.md:1532` · `app/docs/BACKLOG.md:2671` |

## 3. Fatias que encerram

| Numeração do aval | Numeração viva | Fatia |
|---|---|---|
| 2/6 | 2/7 | Partido e Comercial. `app/docs/BACKLOG.md:3338` |
| 3/6 | 3/7 | TXT. `app/docs/BACKLOG.md:3340` |
| 4/6 | 4/7 | Grade, ata e espelho. `app/docs/BACKLOG.md:3341` |
| 5/6 | 5/7 | Retrato e PDF. `app/docs/BACKLOG.md:3342` |
| 6/6 | 6/7 | Dobra legada, já registrada como fechada pela medida. `app/docs/BACKLOG.md:3339` |

**A 7/7 encerra junto**, por efeito dos itens 1 e 3. Ela foi aberta para curar os cinco casos e perdeu esse escopo com a transferência. A 1/7 encerra como candidata sem pouso. HE por jornada, lei de 23/11 e noturno ficam no encaminhamento condicionado à medida. O `PRONTO` exige o `PROXIMO` com `encerrada sem pouso`, as cinco linhas de destino no BACKLOG e a entrega da medida. `x_aval.txt:1` · `app/docs/BACKLOG.md:2164` · `app/docs/BACKLOG.md:3337`

## 4. Existência no código e porta real do RED

Os cinco caminhos são alcançáveis no código da cópia. A execução dos REDs, a incidência em produção e o SHA da `main` remota ficam [nao verificado].

| Caso | Caminho conferido e RED pela porta real |
|---|---|
| **A1** | **POST `/ponto/fechamento/recalcular/`**. Com dois vínculos sobrepostos e ambas as fatias sem dia atribuído por célula, cada fatia usa a faixa inteira, admite as mesmas batidas e concatena os períodos no resultado que alimenta a lavra. O RED usa um par de 240 min que ambas as fatias apuram e exige um único crédito de 240 min no mensal e na diária. `app/ponto/urls.py:31` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:330` · `app/ponto/services/fechamento.py:394` · `app/ponto/services/fechamento.py:429` · `app/ponto/services/fechamento.py:965` · `app/ponto/services/fechamento.py:1426` |
| **B1** | **`materializar_passivo_validado --apply`**, em banco de teste, com complemento avulso validado, mensal aberto em competência entregue fora da GUARDA e plantio real admitido. A batida agenda recálculo pós-commit. O mesmo ato chama a REGEN, que recalcula dentro da transação. O RED observa o commit e exige **uma lavra** para a mesma pessoa e competência. `app/chamados/management/commands/materializar_passivo_validado.py:113` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:534` · `app/chamados/services/materializacao.py:1703` · `app/ponto/janelas.py:102` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/services/fechamento.py:2195` · `app/ponto/services/fechamento.py:2216` |
| **B3** | **POST `/folha/exportar/gerar/`**, com a porta de emissão liberada, rubrica emitível e matrícula de 11 dígitos. O cadastro aceita dígitos sem limitar a dez, `zfill(10)` preserva o excedente, a view aprova e audita antes de montar e recusar a linha de 44 caracteres. O RED exige que a recusa preserve status, carimbos e trilha de aprovação do lote. `app/folha/urls.py:21` · `app/colaboradores/services/cadastro.py:53` · `app/folha/export.py:35` · `app/folha/export.py:273` · `app/folha/views.py:136` · `app/folha/views.py:221` · `app/folha/views.py:244` |
| **B7** | **`pauta_pago_x_devido_exportada` em dry**, com competência 09 entregue e guardada e um devido de referência diferente do pago. A chamada usa `somente_leitura=True` e deixa `calcular_devido=False`. A GUARDA devolve o próprio gravado e o comando cai em `sem_movimento`. O RED exige a diferença no plano da Pauta e o hash do gravado intacto. A prova do devido pela regra nova inclui conferir a régua usada pela fábrica. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:65` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132` · `app/ponto/services/fechamento.py:631` · `app/ponto/services/fechamento.py:766` · `app/ponto/services/fechamento.py:946` |
| **B8** | **Dois POSTs reais**, `/ponto/fechamento/recalcular/` e `/ponto/fechamento/aprovar-colaborador/`, com transações distintas em banco de teste. Intercalar a leitura do mensal aberto no recálculo, o commit da aprovação e o `save()` integral da instância antiga. O modelo veta `aprovado → aprovado`, deixando passar a instância antiga como `aberto`. O RED exige cifras novas **e** aprovação preservada. Nesta cópia, a aprovação individual lê por `get_object_or_404` e chama `aprovar` com a mesma instância, sem a releitura sob trava descrita no laudo. `app/ponto/urls.py:31` · `app/ponto/urls.py:33` · `app/ponto/views.py:1493` · `app/ponto/views.py:1539` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1602` · `app/ponto/models.py:502` · `x_laudo.md:55` |

## 5. Obras com espera pela PAR no BACKLOG

Com o encerramento, sai a espera pela **vaga ou pelos arquivos em disputa**. Quando a linha exige um resultado que viria do pouso, esse resultado precisa ser conferido na main ou reapontado para a obra que o entregará. O encerramento sem pouso por si só deixa esse requisito em aberto. `x_aval.txt:1` · `app/docs/PROMPTS.md:3958` · `.claude/skills/fila-e-dossie/SKILL.md:35`

| Obra | Efeito do encerramento |
|---|---|
| **RC1-4-TOLERANCIA-58** | Sai a disputa pela raia do motor e calculador. Seguem o DIFF da 11 e o `!` do motor. `app/docs/BACKLOG.md:801` · `CLAUDE.md:189` |
| **RC1-6-EXPORT-FILTRO-NO-JUIZ** | Sai a disputa por `folha/export.py` e `folha/views.py`. A linha ainda exige TXT idêntico e 09/10 intactas. `app/docs/BACKLOG.md:803` |
| **GESTAO-HE-FATIA-2-LOTE-E-LIMITE** | Cai a trava PAR. Persiste a ordem de esperar a troca da S5b antes de construir. `app/docs/BACKLOG.md:1445` |
| **PREVISTO-ZERADO-SEM-GUARDA** | A referência à 7/7 precisa apontar para os escritores e defeitos efetivamente transferidos. Seguem DESLIGADO e FOLHA-ONLINE. `app/docs/BACKLOG.md:1532` |
| **TOLERANCIA-SEM-LEITOR** | Dia julgado e pontas publicadas precisam de prova na main ou de nova dependência. A valoração da pausa segue ligada a INTERVALO. A linha de preparação também precisa abandonar a espera pelo pouso da PAR. `app/docs/BACKLOG.md:1845` · `app/docs/BACKLOG.md:3367` |
| **EC141-JORNADA-42H-1012-1110** | Sai a espera pelo pouso da PAR. Seguem INTERVALO e as condições próprias de motor e exportação. `app/docs/BACKLOG.md:2009` · `app/docs/BACKLOG.md:2010` |
| **V3-AUTORIDADE2-DIVERGE** | Sai a espera nominal. A divergência entre as autoridades precisa ser conferida na main antes do encaminhamento. `app/docs/BACKLOG.md:2077` |
| **MOTOR-LE-O-TURNO / MOTOR-LE-O-TURNO-DIA-DO-PAR** | O plano da fatia seguinte e a cura de `_vespera` precisam de conferência na main, pois a linha previa verificá-la no pouso da PAR. `app/docs/BACKLOG.md:2537` · `app/docs/BACKLOG.md:2131` |
| **INTERMITENTE-MARCO-19H-PERDE-30MIN** | Sai a espera pelo pouso da PAR. O encaminhamento continua em LEIS-2711-1610 / S6-DOBRA. `app/docs/BACKLOG.md:2165` |
| **A-TELA-PARTE-2** | Sai a trava PAR registrada. A obra segue pela fila com o próprio escopo de juiz único para `Em aberto`. `app/docs/BACKLOG.md:2171` |
| **COMPETENCIA-PAGA-UM-JUIZ** | Sai a espera pela PAR nos arquivos compartilhados. Segue a dependência da FOLHA. `app/docs/BACKLOG.md:2530` |
| **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO** | A construção já podia andar na main. A referência à 7/7 era para o passivo, que segue proibido neste aval e tem B1 como pré-requisito futuro. `app/docs/BACKLOG.md:2617` · `x_aval.txt:1` |
| **INTERVALO-PRE-ASSINALADO-CONTRATO** | A trava escrita é de resultado da 1/7. Reavaliar na main o gabarito `540/0/540`, o `!` do motor e o DIFF da 11 antes de considerar a construção apta. `app/docs/BACKLOG.md:2900` |
| **APOSENTA-ORACULO / SDF-CADASTRO / CODEX-UPDATE** | As linhas ainda nomeiam o comboio antigo. Retira-se a espera pelo pouso da PAR. Seguem INTERVALO e, nas duas primeiras, TOLERANCIA, conforme as respectivas linhas. `app/docs/BACKLOG.md:2902` · `app/docs/BACKLOG.md:2903` · `app/docs/BACKLOG.md:2944` |
| **BUG-ORFAO-COM-PAR** | Sai a trava PAR. Segue DESLIGADO. `app/docs/BACKLOG.md:3423` |
| **JUSTIFICATIVA-K2-MOTOR-X-ATA** | Sai a trava PAR. Segue o `!` de motor. `app/docs/BACKLOG.md:3445` |

## 17/12 14:29 · sessao a0293b3fa188 · - · - · origem=Ronald (tmux)

- DSR da main vem de `ResultadoMes.horas_reflexo_dsr × 60`, somado por fatia. O motor usa `HE50 + HE100 − HE100_feriado` dos períodos normais e multiplica pelo número de repousos dividido pelos dias trabalhados. A semana perde o DSR quando falta um dia obrigatório sem justificativa. A folga trabalhada fica fora dessa base. `app/ponto/motor_calculo_v2.py:2865-2949` · `app/ponto/services/fechamento.py:122` · `app/ponto/services/fechamento.py:434`
- A atribuição exata por jornada pode observar as adições reais com `sys.settrace` nas linhas 2944 e 3793. Em `MotorComercial`, descartar a adição da classe base, pois o override zera e recompõe. `MotorTurnoPartido` conserva o DSR calculado pela base antes de substituir a HE dos períodos. Ratear pela HE final perde essa diferença. Validar a soma das parcelas contra o agregado real. `app/ponto/motor_calculo_v2.py:2944` · `app/ponto/motor_calculo_v2.py:3220` · `app/ponto/motor_calculo_v2.py:3243` · `app/ponto/motor_calculo_v2.py:3481` · `app/ponto/motor_calculo_v2.py:3755-3795`
- Para uma medida marginal, rotular a base comum de presença, justificativas, repousos e fatias. Caso a lei altere esses dados, a recomposição exige a semana inteira. O reflexo efetivamente calculado no Domínio fica [nao verificado]. `app/docs/LEIS.md:119` · `app/folha/export.py:468-474`
- `autoridade_do_periodo` usa o motor real por fatia e fornece períodos, contexto da FT e calendário. O fallback sem vínculo diverge do escritor. A promoção da FT de feriado exige `particionar_ft` e `dobra_da_folga_feriado` para obter HE100 e noturno finais de cada período. `app/ponto/services/espelho.py:1216-1247` · `app/ponto/services/fechamento.py:1188-1215` · `app/ponto/services/dia_pago.py:139`
- Validar `('leitor', 'sombra', 'juliani', 'on')`, usar savepoint por caso e registrar tentativas bloqueadas mesmo quando a função as engole. O envelope operacional registra trilha própria. A derivação anterior da frota levou 117 s. A expectativa de 2–5 min para esta sonda fica [nao verificado]. `bin/sonda_leitura.sh:42-45` · `bin/sonda_leitura.sh:237-250` · `app/ponto/services/fechamento.py:1978`

## 17/12 14:28 · sessao 27ebd72b71a3 · - · - · origem=Ronald (tmux)

A main em memória pode ser lida por `autoridade_do_periodo` e `periodos_do_resultado`. Os períodos registram pontas cruas, dia da jornada, HE 50/100 e noturno legal. O vínculo com batidas exige correspondência unívoca pelo instante. Períodos repetidos por fatia permanecem na leitura. `app/ponto/services/espelho.py:1021` · `app/ponto/services/espelho.py:1214` · `app/ponto/calculador/nucleo.py:367` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/services/fechamento.py:425`

O DSR da main sai como reflexo semanal agregado sobre HE 50/100, excluída a dobra de feriado. A contribuição por jornada pode ser reconstruída na fatia única se reconciliar com o agregado real. O reflexo no Domínio depende da folha. `app/ponto/motor_calculo_v2.py:2859` · `app/ponto/motor_calculo_v2.py:3751` · `app/folha/export.py:467`

O anexo fixa V2 para a medida. A cópia também registra V3, que retirou o teto como corte e o cadastro de maior jornada. Convém identificar V2 na saída para que os resultados sejam interpretados no recorte solicitado. `x_4_lei_2311.txt:1` · `app/docs/PROMPTS.md:2829`

## 17/12 14:28 · sessao a42fba8da617 · - · - · origem=Ronald (tmux)

- `regua_para` seleciona vínculo e regime. Para empresa CCT, `_aplicacao_vigente` distingue convenção válida, empate e falta de aplicação. Empate, ausência de convenção ou regime vazio devem sair como `NAO MEDIDO` na simulação. `app/core/regua_cct.py:231` · `app/core/regua_cct.py:297`
- O previsto líquido vem de `minutos_previstos_do_dia`. Os marcos vêm do vínculo e da célula vigente. Para o limite geométrico provisório, o teto atual mede a amplitude dos marcos mais 240 minutos. Afastamento de 180 minutos em ambas as pontas e vão de 660 minutos são condições distintas. `app/escala/utils.py:2391` · `app/escala/models.py:1237` · `app/ponto/turnos.py:73` · `app/docs/CORTES.md:654`
- O noturno soma as interseções entre os blocos efetivamente trabalhados e 22h–05h, mais a prorrogação quando habilitada. O fator é `60/52,5` ou `1` quando a CCT afasta a hora reduzida no 12x36. O adicional percentual deve aparecer como parâmetro, pois a unidade medida é minutos. `app/ponto/motor_calculo_v2.py:82` · `app/core/regua_cct.py:153` · `app/core/regua_cct.py:469`
- O HE comum usa excedente após limite previsto e tolerância, com até 120 minutos a 50% e restante a 100%. A regra CCT de minutos legais e limite de 480 é consumida apenas pela família turno partido na main. Decisão vigente, HE declarada e configuração de janela têm de entrar na classificação. Compensação declarada exige acordo escrito. `app/ponto/motor_calculo_v2.py:1825` · `app/ponto/motor_calculo_v2.py:3419` · `app/ponto/motor_calculo_v2.py:3701` · `app/core/regua_cct.py:91` · `app/core/models.py:65`
- O reflexo de DSR publicado pelo motor usa uma base semanal, exclui HE100 de feriado, e depende de presença, dias previstos e justificativas. Atribuir parte desse reflexo a uma jornada é uma convenção da sonda e requer reconciliação com o agregado real. `app/ponto/motor_calculo_v2.py:2885` · `app/ponto/motor_calculo_v2.py:2923` · `app/ponto/motor_calculo_v2.py:3772`
- O wrapper indicado pelo usuário aprovisiona permissões, gera temporário e grava trilha. O roteiro pode validar `leitor` / `sombra` / `juliani` / `READ ONLY` e preservar a leitura estrita no seu próprio escopo. `bin/sonda_leitura.sh:28` · `bin/sonda_leitura.sh:216` · `bin/sonda_leitura.sh:225` · `bin/sonda_leitura.sh:246`

## 17/12 14:24 · sessao b1f85620fb77 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: medir fichas com vínculo diferente do carimbo da célula | onde: app/docs/BACKLOG.md:1953

Percorri o anexo vivo de **CELULA-DE-ESTADO-TEM-FORMA** a **BO-[nome]-0511-CENSO**, linhas **1823–2091** do BACKLOG da cópia, pulando as linhas já julgadas pela 1712ac. O bloco na cópia continua até a linha 2965. A ordem viva depois da última linha fornecida e a identidade Git da cópia com o hash informado ficam [nao verificado]. `x_lista_1712ac.md:3` · `app/docs/BACKLOG.md:1823,2091,2965`

O placar registrado é **19/20**. POS-20 mantém as condições do corte, com exceção para bug provado em produção e para quebra de contrato ou fio morto novo com prova numérica. A moratória geral de instrumento caiu. A L-105 ainda exige pouso próprio de instrumento. B3 armado barra o merge de mão única. O estado individual de B3 que o material não declara fica [nao verificado]. `app/docs/HANDOFF-SESSAO.md:35` · `app/docs/CORTES.md:530` · `app/docs/RELATO.md:4498` · `app/docs/LEIS.md:133,140` · `bin/disjuntor.py:2464–2506`

### Primeiras linhas, na ordem

| Linha | Julgamento |
|---|---|
| **1823 · CELULA-DE-ESTADO-TEM-FORMA** | Fechada na conciliação. A cauda antiga descreve um selo de forma e deixa o desenho da coluna de estado para corte próprio. Os números são de linhas de tabela. `app/docs/BACKLOG.md:1823` |
| **1824 · CONTROLE-SEM-PLANTIO** | O comando ainda tem `--ensaiar` e `--apply`, sem modo de controle. É instrumento ligado ao ensaio do O317, com `passivo_validado.py` em voo. O `!` histórico é do **apply**. O DIFF citado mede 17 colaboradores perdendo e 8 ganhando; a parcela devida só à relavra e os dias [nao verificado]. `app/docs/BACKLOG.md:1824` · `app/chamados/management/commands/materializar_passivo_validado.py:50–68` · `x_arquivos_em_voo.md:115,202` |
| **1825 · BO-CARTAO-ESTRELA-X-REALIZADO** | Complemento da R4/O256. A foto histórica dá **2 colaboradores e 3 datas**, com RED em col1128 de 29/08. O censo da classe e o dono L-099 ainda faltam. O braço da régua e da invalidação cruza a FOLHA-ONLINE. O `!` citado para emp3 trata do apply do O317. `app/docs/BACKLOG.md:1825` · `app/docs/LEIS.md:124` · `x_arquivos_em_voo.md:119–127,153–157` |
| **1826 · GRAVADO-NAO-CARIMBA-A-REGUA** | A cópia carimba por dia. O leitor de causa consulta `DiaPago`, e o `FechamentoMensal` segue sem carimbo próprio. A linha mede **17 de 17 colaboradores sem linhas de dia** nas respectivas competências; dias afetados [nao verificado]. Espera censo fechado e ESPELHO-VERDADE. A cura cruza `models.py` e `fechamento.py` da FOLHA-ONLINE. `app/docs/BACKLOG.md:1826` · `app/ponto/models.py:403–474` · `app/folha/porta_export.py:286–292` · `x_arquivos_em_voo.md:149,157` |
| **1827 · CADASTRO-DE-CCT-SEM-CARTORIO** | A trilha de criar, ativar e desativar já está na porta. O saldo espera o corte **invalidar a lavra ou só avisar**, e a porta está em voo. A medida histórica é **396 colaboradores sob uma régua e 28 sob outra** na comp. 10; dias [nao verificado]. Aviso na origem é a opção que aguarda o corte. `app/docs/BACKLOG.md:1827` · `app/core/services/aplicacao_convencao.py:89,123–156` · `x_arquivos_em_voo.md:125` |
| **1828 · DECIMO-LEITOR-A-PRACA** | **Já faz.** `regua_para` busca o vínculo da data de referência. A linha histórica mede **38/594 colaboradores e 0 mudanças de sindicato**. O código registra a medida posterior de **135 dias-colab** com praça diferente antes da cura. `app/docs/BACKLOG.md:1828` · `app/core/regua_cct.py:321–329` |
| **1829–1831 · PROTEGE / REGUA-COMPLEMENTO / BO-CARTAO-COMPLEMENTO** | **PROTEGE** pede `!` para mover células de leis existentes e tem pouso próprio; o parser ainda pula células vazias. **REGUA-COMPLEMENTO** foi absorvida. **BO-CARTAO-COMPLEMENTO** mantém o RED de col1128, depende da medida causal da 09 × 10 e segue na obra dona do cartão. `app/docs/BACKLOG.md:1829–1831` · `bin/tests/test_lei_protege_sitio.sh:58–92` |
| **1832 · ESCREVER-CORTA-PAUTA-EM-SILENCIO** | **Defeito confirmado.** `escrever` ainda grava `texto[:500]`. A linha registra **22 chamadores**, texto real de **561 caracteres** e pior caso de **1.647**. Colaboradores, dias e pautas vivas no teto [nao verificado]. A obra exige o **censo fechado dos chamadores**. Cabe validação no ponto de escrita para expor o erro; preservar todo o conteúdo das emissões automáticas também exige conferir como cada chamador trata a recusa ou empacota o texto. `app/docs/BACKLOG.md:1832` · `app/pautas/services.py:126–173,176–208` |
| **1833 · PAUTA-DIA-EM-ABERTO-USA-O-PACKER** | O empacotador comum existe e o comando ainda usa o laço próprio. A hipótese de uma **filha** individual maior que 500 não se sustenta para as entradas previstas pelo produtor: nome e posto têm até 200 caracteres cada, e o restante vem de índice, número de dias e rótulos fixos. A cabeça tem corte próprio na linha 43. Perda em produção e colaboradores/dias afetados [nao verificado]. `app/docs/BACKLOG.md:1833` · `app/pautas/management/commands/pauta_dia_em_aberto.py:26–61` · `app/ponto/services/dias_em_aberto.py:34–51,68–74,120–144` · `app/colaboradores/models.py:219–220,320` |
| **1834–1837 · IMPORT TARDIO / PREMIG / CARIMBO DA 09 / REVERSÃO DA 10** | **IMPORT TARDIO** é instrumento; a linha comprova um incidente e um contorno manual. **PREMIG** pede `!` para apagar. **CARIMBO DA 09** mede **25 linhas `DiaPago`**, com dono pendente pela L-099 e competência paga. **REVERSÃO DA 10** é instrumento antes do apply; os restauradores ainda importam `CAMPOS`, e o escritor grava os quatro campos apontados. O comando que fornece `CAMPOS` está em voo. `app/docs/BACKLOG.md:1834–1837` · `bin/restore_relavratura_10_2026.py:29–34` · `bin/restore_o263_comp10.py:21–27` · `app/ponto/services/fechamento.py:1313–1369` · `x_arquivos_em_voo.md:141` |
| **1838 · APLICACAO-CONVENCAO-SEM-VIGENCIA** | Espera a vez da raia CCT e o pouso da RÉGUA-DO-PERÍODO. `AplicacaoConvencao` e sua porta estão em voo. A vigência da linha segue ausente; a seleção confere a vigência do sindicato. Validação pode recusar cadastro ambíguo, mas a consulta histórica precisa da vigência da própria aplicação. Dias afetados [nao verificado]. `app/docs/BACKLOG.md:1838` · `app/core/models.py:119–164` · `app/core/regua_cct.py:231–274` · `x_arquivos_em_voo.md:122,125` |
| **1839–1841 · APLICAÇÃO ATIVA / COL30 / ABRANGÊNCIA** | **APLICAÇÃO ATIVA:** o cálculo retorna o piso para empresa sem regime CCT antes de consultar a aplicação. O dado traz **1 → 0** linhas; cabe validação ou aviso de cadastro, e a porta está em voo. **COL30:** **1 colaborador**, dias e causa da exclusão [nao verificado]; investigar antes de relavrar, com export e lista `fora` em voo. **ABRANGÊNCIA:** a triagem mais nova manda cadastro/lista ao DP e registra **271/560 ativos** no recorte da hora de 60 min; dias e enquadramento dos instrumentos ainda pendentes [nao verificado]. `app/docs/BACKLOG.md:1839–1841` · `app/core/regua_cct.py:349–366` · `app/folha/fora_da_folha.py:147–151,190–199` · `x_arquivos_em_voo.md:24–25,125,137` |
| **1842–1849 · NOTURNO / TOLERÂNCIA / PRONTIDÃO / FURO** | **PERCENTUAL:** campo rotulado sem efeito; ligar exige DIFF e aval, e o cadastro está em voo. **JANELA:** `!` no motor inviolável. **EXCEDENTE**, **INTERVALO MÍNIMO** e **TETO 12×36** têm baixa. **TOLERÂNCIA** espera PAR e INTERVALO. **PRONTIDÃO** precisa da regra cadastrável; **3 bombeiros** é o universo nomeado, com dias e incidência da cláusula [nao verificado]. **FURO `False`** persiste quando a lista foi consultada e omite o dia ainda em curso; `dia_pago.py`, `fechamento.py` e `models.py` estão em voo. `app/docs/BACKLOG.md:1842–1849` · `app/core/regua_cct.py:57–78` · `app/ponto/motor_calculo_v2.py:44–45` · `app/ponto/services/fechamento.py:473–500` · `app/ponto/services/dia_pago.py:378` · `x_arquivos_em_voo.md:127,149,154,157` |
| **1850–1857 · SUPRA / LAPIDE / CENSO CCT / O325** | **TRES-GRAFIAS**, **O323**, **O324** e **O326** têm baixa. **SUPRA** é ponteiro para O258/C1, com `supra_juiz.py` em voo. **LAPIDE** acompanha o marco do O197 pela L-106. **CENSO CCT** é leitura para DP/Jurídico, condicionada aos instrumentos. **O325** mede **601/607 fechamentos** vencidos na 09; dias [nao verificado]. A invalidação ainda zera `derivado_em`; a cura cruza o escritor em voo e tocar a 09 exige `!`. `app/docs/BACKLOG.md:1850–1857,1874` · `app/docs/LEIS.md:134` · `app/ponto/services/fechamento.py:1963,2007` · `x_arquivos_em_voo.md:27,157,206` |
| **1858–1866 · ORÁCULO / RETIFICAÇÃO** | **O327** tem a trava de lei registrada para ancoramento e mede **107/608 colaboradores** recusados no ensaio da 10; o recorte **C11-93** fechou por medida própria. **V3-BATERIA** vem depois da O261 e os dimensionamentos pendem de lei. **RETIFICAÇÃO** mede **109 dias-colab/26 colaboradores** de estrutura: a **8069** vem primeiro, mas a porta de export em comum está em voo; a **243** tem corte próprio. **BO-HE**, **SEM-CELULA**, **BREAKER**, **PLACAR-R6** e **JUIZ-CLASSIFICAR-POSICAO** têm baixa. `app/docs/BACKLOG.md:1858–1866` · `x_arquivos_em_voo.md:137–139,201` |
| **1867–1872 · ORIGEM S84 / ÓRFÃS / FALTA EM FOLGA** | **S84 já faz:** o rótulo consta de `ORIGEM_CHOICES`. A medida anterior foi **1.019 batidas/177 colaboradores**; dias [nao verificado]. **ITEM-4 já faz:** o reconciliador consulta a lâmpada do marco. **FALTA-EM-FOLGA:** o cartório já deriva o veredito para cobertura integral ou dia sem trabalho. Das **2.525 folgas em 40 colaboradores** do dado histórico, a interseção atual com falta aprovada fica [nao verificado]; eventual cura no cartório cruza a FOLHA-ONLINE. **ITEM-3**, **REJULGAR-4** e **CENSO-DAS-DUAS-CASAS** têm baixa. `app/docs/BACKLOG.md:1867–1872` · `app/ponto/models.py:17–24` · `app/chamados/reconciliador.py:1263–1296` · `app/ponto/services/cartorio.py:1452–1517` · `x_arquivos_em_voo.md:153` |

### Demais linhas abertas do anexo

| Trecho | Julgamento |
|---|---|
| **1873–1886 · CASAS / TERMÔMETRO** | **E1, C1, PERGUNTA-RESPONDIDA, E2, E3, PAR-RELÂMPAGO, REABRIR** e **FECHADOR** têm baixa. **C2** já tem vigia; o fechamento do legado depende da prova de inclusão na lista. **C3** tem 4/7 no ar no registro histórico, e a cópia já julga órfãs pela lâmpada; o saldo do termômetro pede censo dos leitores. **E4** separa os escritores, que esperam `!`, dos leitores; o censo da pergunta 2 já zerou na cópia documentada. **E5** já aparece declarada no código. **TERMÔMETRO-VIRA-LISTA** já lê o escore no Cadastro x Realidade. **REABRIR-PREMISSA-DO-MARCO** fechou por medida sem defeito. `app/docs/BACKLOG.md:1873–1886` · `app/ponto/management/commands/detectar_vinculo_divergente.py:8–23` · `app/chamados/reconciliador.py:1263–1296` · `app/docs/RELATO.md:13370` · `app/core/regua_cct.py:321–328` · `app/escala/services/cadastro_realidade.py:88` |
| **1887–1904 · CONTADOR / BUILDER / RETRATADOR / FLAP** | **CONTADOR** já tem leitor no placar. **BUILDER** já filtra por posto e agrupa o PDF. **O249** descreve o escritor retirado: a cópia lavra sinal para a lista do admin; a reprodução dos **2 colaboradores/2 dias** no fluxo novo fica [nao verificado]. **ADMIN-RESOLVE-FLAP** aponta para a cura de trilha do CONTRATO-19; `_gravar_estado` está em arquivo em voo. As linhas restantes do trecho têm baixa, medida encerrada ou são ponteiros da raia. `app/docs/BACKLOG.md:1887–1904` · `bin/placar_code.sh:202–210` · `app/relatorios/views.py:1409–1422,1490–1515` · `app/ponto/management/commands/detectar_par_relampago.py:126–130` · `app/chamados/models.py:214,337` · `x_arquivos_em_voo.md:54,107` |
| **1905–1928 · ORÁCULO / EVENTOS / DIA** | **ORÁCULO-SÓ-FOLGA** ainda pede medida do defeito; **79** é universo residual. **LOTE-VAZA** mede **1 colaborador/1 dia** no DIFF antigo; a causa falta e `fechamento.py` está em voo. **RELÂMPAGO-DURAÇÃO** pede medida de cron. **CONTRATO-20-DOIS-EVENTOS** tem saída parcial registrada; saldo atual [nao verificado]. **EMISSOR** cruza `detectar_ausencias.py`; **PAR-COMPLETO**, `turnos.py`; **O122** está em construção. **ESMERIL-7** vai aos marcos das famílias pela L-111. **C2-OS-19** vai ao DP (**6 chamados/6 pessoas**). **SELFIE-RETRO** já produz `ultima_batida` e o upload consulta `batida_origem`. **C5** pede remedição e dono L-099; **27 dias/18 colaboradores** são históricos. **DIA-CHAO-S148** cruza `registro_batida.py` e pede volume. **SELO-RELATO** já tinha construtor e espera o portão de selos de host. As demais linhas do trecho têm baixa ou saída simples. `app/docs/BACKLOG.md:1905–1928` · `app/ponto/management/commands/marcar_foto_ausente_retro.py:98` · `app/api/foto_recebida.py:39–45` · `app/docs/RELATO.md:1034` · `x_arquivos_em_voo.md:5,79,151,157,205,230–235` |
| **1929–1955 · ATA / ESMERIL / FICHA** | **ATA-X-TURNO-PAUSA** tem **122 dias-colab/40 colaboradores históricos**, mas a retomada exige refazer a prova por competência, incluindo a 09, e resolver duas falhas de suíte. **ESMERIL-V2** espera 20/20 e disparo explícito. **DESCARTADAS-SEM-LEITOR** tem função, mas a falta é de projeção do contador; volume [nao verificado]. **VÍNCULO-DE-HOJE-FORA-DO-CENSO** pede medida por leitor e cruza `espelho.py` e `regen_exportada.py`. **SELO-IMPORT-TARDIO-INSTAVEL** tem dois incidentes; causa e reprodução [nao verificado]. **EMPRESA-ID-ISDIGIT já faz**, com teste ASCII e decimal. **FICHA** omite a célula ao alimentar o juiz; requer medir a diferença e preservar o orçamento do modal. Validação ou aviso na origem não fornece o vínculo que a ficha deve mostrar. **CATRACA** tem selo pousado, com o saldo de dinheiro na E4. As outras linhas do trecho têm baixa, inclusive os itens R1, o retrato de HE e o subtipo de folga que foi para cadastro. `app/docs/BACKLOG.md:1929–1955` · `app/api/hora_do_aparelho.py:156` · `app/relatorios/views.py:1592` · `app/colaboradores/services/ficha.py:121–129,224–239` · `app/escala/alimentacao.py:240–298` · `app/core/tests/test_selo_performance.py:407` · `x_arquivos_em_voo.md:164,204` |
| **1956–1978 · LASTRO / INSTRUMENTOS / CCT / FASE** | **DOIS-DESTINOS** tem ordem de espera, **2 colaboradores** no smoke e `regua_defesa.py` em voo. **BUG-LASTRO** e **CLASSE-2** foram absorvidas por REABRIR. **SETE-CRONS** segue pelos eventos e vigias já registrados; o saldo isolado [nao verificado]. **LASTRO-DEGRAU-2** espera o juiz do par e cruza `lastro.py`. **GERAR-DIAGRAMA** ainda chama `saas_core`; é instrumento com saída simples pela mensagem do selo, e alcance em colaboradores/dias [nao verificado]. **DEPLOY-AGENDADO** já converte em base dez. **R1-ESTRUTURA-91** ainda pede a medida do defeito. **CARIMBO-DA-CONVENÇÃO** já aparece na tela e no PDF por fatia. **RÉGUA-VOLTA** mede parâmetros iguais no ensaio e cruza a porta em voo. **V-FASE-PENDENTE-912** espera O141/L-118; **DONO-DEPENDE-DA-JANELA** tem corte aplicado no leitor as-of; **MIUDOS** segue registrado sem contagem; **LAVRA-TODAS-AS-COMPS** pede medida de custo. **HOLERITE** já pousou e espera o clique. **AUDIT** é insumo de leitura. As demais baixas constam nas próprias linhas. `app/docs/BACKLOG.md:1956–1978` · `app/config/crons.py:2181–2209` · `bin/gerar_diagrama.py:9–15` · `bin/deploy_agendado.sh:90–92` · `app/ponto/services/espelho.py:985–1004,1384` · `app/relatorios/pdf_espelho.py:415` · `app/escala/services/fase_12x36.py:117–166` · `x_arquivos_em_voo.md:77,125,169` |
| **1979–2053 · ORDENS / ACOMPANHAMENTOS / INSTRUMENTOS** | **F3-RECORTE** publicou a medida A; a cauda B espera MODO-COMUM. As ordens históricas foram sucedidas pela **1712-1320**, que governa o topo e devolve a vaga ao bloco. **EC141** espera PAR+INTERVALO e compartilha o motor. **ACORDA-DESPACHA** espera o CUSTO e cruza o wrapper em voo. **RAZÃO-DESENHO-A** e **ACORDA-V5-RESTO** estão sem vez por corte. **B3-ARMADAS** é leitura. As duas **FERIADO** fecham com zero; **DESLIGADO-REVERSÃO** só abre se houver apply do passivo. **ISOLAMENTO** e **WRAPPER-ABRIDOR** são trabalhos de instrumento, com alcance e prova atual [nao verificado], na área do wrapper em voo. **OS6-VOLTA-SMOKE** mede **3 + 1 colaboradores**, abaixo de 10, com dias e dinheiro errado exportado [nao verificado]; **OS6-B53B** segue como complemento. **ESPERA-NEGA** cruza `disjuntor.py`; **SESSAO-LE-SO-O-RESUMO** espera ENXUTO. O restante são baixas, ordens substituídas ou registros de despacho. `app/docs/BACKLOG.md:1979–2053` · `x_arquivos_em_voo.md:15,216–223` |
| **2054–2091 · TRAVAS / LASTRO / V3 / SOMBRA** | **TRAVAS-SEM-MEMÓRIA** tem pré-requisito de pouso e escopo de instrumento em arquivos reservados; **CODEX-N-VAGAS** já tem configuração versionada e `flock`, com a medida operacional de N=2 [nao verificado]. **PORTÃO-NAO-REGRESSÃO** tem congelamento próprio; **AUDITORIA-DE-TRAVAS** é leitura e **TRAVAS-T2** é só registro. **F3-PORTA-E-CRON** combina medida, prazo e `!` de motor. **LASTRO-FILA-OPUS** está em voo. **R1-E6PLACAR** e **R1-RÓTULOS** são instrumento de placar; **V3-IMPACTO** tem cobertura incompleta; **V3-AUTORIDADE2** espera PAR; **V3-ALIMENTAÇÃO** depende da autoridade V3 e cruza `dia_pago.py`. **CODEX-BANCO** aguarda instrumento próprio. **H12/H06** já têm a pergunta de rescisão e a falta pela grade na cópia. **SOMBRA-NAO-CABE-2** tem saldo de medição/cadência; **BATERIA-DINHEIRO** espera espúrias e E4D. **MODO-COMUM-PASSE** ainda lê a flag atual, com desenho e contagem pendentes. **BO-[nome]** é censo de leitura; o material desse censo fica [nao verificado]. As demais linhas são medidas encerradas, baixas ou ordens anteriores. `app/docs/BACKLOG.md:2054–2091` · `bin/codex_pergunta.sh:556–558` · `app/folha/export.py:54` · `app/chamados/services/materializacao.py:1146` · `app/core/constants.py:13–18` · `x_arquivos_em_voo.md:154,167–170,216–223` |

### Sonda única de leitura

A sonda mede **FICHA-LE-O-CARIMBO** em colaboradores ativos com célula de hoje que nomeia uma geradora. Compara as duas chamadas ao mesmo juiz. Conta à parte os casos em que o carimbo não produz vínculo válido, para não atribuí-los de saída à ficha. É um recorte de um dia, portanto cada divergência conta uma pessoa e um dia-colab. Uso efetivo do modal, orçamento de consultas após uma cura e resultado da sonda [nao verificado]. `app/docs/BACKLOG.md:1953` · `app/colaboradores/services/ficha.py:121–129` · `app/escala/alimentacao.py:240–298` · `app/core/tests/test_selo_performance.py:407`

```python
from collections import Counter

from django.db import connection, transaction
from django.utils import timezone
from escala.alimentacao import vinculo_do_dia
from escala.models import CelulaDia, EscalaColaborador

hoje = timezone.localdate()
totais = Counter(medidos=0, colabs=0, dias_colab=0, carimbo_sem_vinculo=0)

with transaction.atomic(), connection.cursor() as cursor:
    cursor.execute("SET TRANSACTION READ ONLY")
    celulas = CelulaDia.objects.filter(
        data=hoje, colaborador__situacao="ativo", escala_geradora__isnull=False,
    )
    for cel in celulas.iterator():
        pk = cel.colaborador_id
        vinculos = list(EscalaColaborador.objects.filter(
            colaborador_id=pk,
        ).order_by("-data_inicio"))
        atual = vinculo_do_dia(pk, hoje, vinculos)
        pela_celula = vinculo_do_dia(pk, hoje, vinculos, celulas={(pk, hoje): cel})
        totais["medidos"] += 1
        if pela_celula is None:
            totais["carimbo_sem_vinculo"] += 1
        elif getattr(atual, "pk", None) != pela_celula.pk:
            totais.update(colabs=1, dias_colab=1)

print(dict(totais))
```

## 17/12 14:23 · sessao 76cd146fec08 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | decisao: reduzir | proximo: Code confere e registra o LACO, depois volta 3 para corrigir o placar e o RED | onde: bin/codex_runner_compara.py:525

**DECIDIDO PELA LEI, PARADA 3(c) — reduzir escopo | contestável.** Os dois laudos registram cinco bloqueios e apontam o mesmo arquivo. O Code deve conferir, aplicar e registrar a decisão antes de abrir outro construtor. A volta 2 já substituiu o oráculo recortado pelo wrapper integral, copiado byte a byte. A volta 3 fica com a prova das guardas 1 e 2 e com o isolamento da execução normal. O corte do Ronald autoriza construir em cópia e sombra e reserva a troca do wrapper ao aval dele. (`x_1_laudo_r1.md:1`, `x_2_laudo_r2.md:1`, `CLAUDE.md:204–219`, `bin/codex_runner_compara.py:218–223`, `bin/codex_runner_compara.py:409–418`, `app/docs/BACKLOG.md:3360`, `app/docs/BACKLOG.md:3367`, `x_5_aval.txt:1`)

O **PRINCÍPIO** julga o bloqueio por achado. A emenda exige porta de produção ou dado real para a prova da LEI-AKITA 6 e também manda corrigir regressão da volta ou entrega obrigatória incompleta. É por esse último critério que ficam os erros no placar e no RED. **MENOS-E-MAIS** manda cortar o endurecimento que dependeria de alguém adulterar a própria cópia, preservando a prova de destino e do executor falso na chamada normal. Incidente de produção demonstrado [nao verificado]. (`CLAUDE.md:22–34`, `CLAUDE.md:158–179`, `app/docs/LEIS.md:63`, `app/docs/LEIS.md:214–224`, `app/docs/CORTES.md:646`, `app/docs/BACKLOG.md:3344`, `.claude/skills/cura-e-selos/SKILL.md:35–53`)

### Os cinco bloqueios e a menor volta

| Laudo 2 | Decisão, mudança e RED |
|---|---|
| **1. Entradas internas executam código arbitrário** | **Sai o endurecimento das entradas internas.** `--runner` carrega o módulo indicado e `rodar()` aceita o executável preparado. A CLI pública chega à recusa por falta de estado e executor. A prova fornecida dessa execução arbitrária depende de trocar os insumos da própria cópia. **Fica um ajuste na chamada normal:** `provar_executor()` hoje executa `codex --prova-falso` antes de conferir o caminho resolvido. Confira o caminho primeiro e só então invoque o falso pelo caminho absoluto. **RED:** ponha no `PATH` um substituto inofensivo que gravaria uma sentinela. Exija `EXECUTOR_NAO_PROVADO` e sentinela ausente. (`bin/codex_runner_compara.py:261–275`, `bin/codex_runner_compara.py:312–326`, `bin/codex_runner_compara.py:492–504`, `bin/codex_runner.py:369–389`, `bin/codex_runner.py:409–420`) |
| **2. Corrida de caminho, SIGKILL e grupo do executor** | **Sai o endurecimento contra troca concorrente de ancestral, limpeza após `SIGKILL` e paridade de encerramento com o titular.** Ficam a pasta descartável e as recusas estáticas de destino vivo, symlink e hardlink. O anexo relata duas linhas novas em `vagas.log` e `bin` vivo igual. O wrapper escreve `abriu` e `fechou` no log derivado do repositório da chamada, e a fixture fornece seu próprio repositório. Caminho e autoria das duas linhas relatadas [nao verificado]. A evidência da volta 3 deve identificar o caminho do log da fixture e os registros da chamada. (`bin/codex_runner.py:120–149`, `bin/codex_runner.py:295–311`, `bin/codex_runner.py:371–393`, `bin/codex_runner_compara.py:200–208`, `bin/codex_runner_compara.py:513–524`, `bin/codex_pergunta.sh:515`, `bin/codex_pergunta.sh:672`, `bin/codex_pergunta.sh:749`, `x_4_matriz.txt:6`) |
| **3. Fora do Git vira `DIVERGENTE`** | **Corrige agora.** Selecione os casos e reutilize `Destinos` no pré-check, inclusive para o diretório que receberia a cópia do runner. A origem pode ser identificável para o comparador e indeterminada para os dois arquivos copiados sob `--pasta`. Emita `NAO EXECUTADO` por caso selecionado e rc global `3` antes de criar a fixture. **RED:** fontes em worktree válida e `--pasta` vazia fora do Git. Na matriz inteira, exija 47 `NAO EXECUTADO`, zero divergências e nenhum wrapper chamado. Os sete ficam `NAO COBERTO` quando o wrapper de fato os executa. (`bin/codex_runner.py:105–118`, `bin/codex_runner.py:344–351`, `bin/codex_runner_compara.py:444–452`, `bin/codex_runner_compara.py:484–489`, `bin/codex_runner_compara.py:513–559`, `x_2_laudo_r2.md:11`) |
| **4. RED de isolamento aceita a falha errada** | **Corrige agora.** Rode o controle de replay sob `timeout` próprio, com fixture completa e destino descartável. No controle de `LOGD`, forneça pergunta válida, estado preparado e falso que devolva quota. Compare a recusa e os efeitos esperados em cada execução. **RED do replay:** retirar a checagem deve criar o arquivo esperado no destino descartável. **RED de `LOGD`:** retirar o confinamento deve produzir a tentativa de gravar `limite.log` no destino descartável, com efeito observado. Erro de pai, erro de fixture ou simples perda de texto deixa o RED sem prova. (`bin/codex_runner_compara.py:279–309`, `bin/codex_runner_compara.py:705–713`, `bin/codex_runner_compara.py:760–769`, `bin/codex_runner_compara.py:805–832`, `bin/codex_runner.py:322–330`, `bin/codex_runner.py:357–370`) |
| **5. Artefato indevido vira ausência** | **Corrige agora.** Observe com `lstat` a presença e o tipo antes de ler bytes. Exija ausência nas recusas e arquivo regular onde houver conteúdo esperado. No caso `falha_abre_limite`, exija o diretório plantado nos dois lados. **RED:** um runner mutante deixa um diretório `exec.jsonl` após `flag_sem_valor`; exija `DIVERGENTE` no campo de ausência, com o mesmo rc e zero chamadas ao executor. (`bin/codex_runner_compara.py:57`, `bin/codex_runner_compara.py:88–89`, `bin/codex_runner_compara.py:245–250`, `bin/codex_runner_compara.py:329–335`, `bin/codex_runner_compara.py:373–376`, `bin/codex_runner_compara.py:470–477`) |

Do comparador saem a sondagem que executa antes de conferir o caminho, a morte de mutante por mera perda de texto e o `asdict` de `caso.json`. O replay lê só `texto`, `falha`, `jsonl`, `stderr` e `bruto`. O RED desse corte é exigir essas cinco chaves e o mesmo replay. Os patches continuam disponíveis com `--red`. (`bin/codex_runner_compara.py:16`, `bin/codex_runner_compara.py:234`, `bin/codex_runner_compara.py:261–266`, `bin/codex_runner_compara.py:292–309`, `bin/codex_runner_compara.py:546–549`, `bin/codex_runner_compara.py:678–682`, `bin/codex_runner_compara.py:816–830`)

### Prova para o Ronald

**Ainda falta a rodada corrigida e conferida.** O anexo registra **40 iguais, 0 divergentes, 7 não cobertos**, 40 mutantes de runner e 13 controles declarados mortos. A matriz já inclui `sonda` e a precedência sonda inválida × anexo inválido. Para levar o resultado como prova, refaça a matriz e os REDs com os bytes da cópia identificados, com as quatro contagens, o efeito específico de cada RED e a trilha da vaga atribuída à fixture. O alcance é o cálculo do timeout, o argv e a classificação do `124` injetado, sob a fixture com vaga livre, censo aceito e relógio fixo. Identidade Git desta cópia, execução dos selos e vencimento real do timeout [nao verificado]. (`x_4_matriz.txt:2–6`, `bin/codex_runner_compara.py:67–79`, `bin/codex_runner_compara.py:152–164`, `bin/codex_runner_compara.py:183–184`, `bin/codex_runner_compara.py:217–244`, `bin/codex_runner_compara.py:546–551`, `.claude/skills/cura-e-selos/SKILL.md:35–44`)

**A guarda 3 espera.** Hoje o runner recebe os bytes do prompt já montado pelo wrapper. Isso prova o repasse ao executor. A guarda 3 tem prova própria de resolução, ordem dos anexos, envelope e raspagem, incluindo os limites em bytes. (`bin/codex_runner_compara.py:438–441`, `bin/codex_runner.py:387–389`, `bin/codex_pergunta.sh:123–126`, `bin/codex_pergunta.sh:162–166`, `bin/codex_pergunta.sh:873–913`, `x_2_laudo_r2.md:49–51`)

### Censo fechado da volta 3 proposta

| Dado ou efeito | Escritores | Leitores |
|---|---|---|
| Executor falso e parâmetros do replay | `preparar()` escreve `fakebin/codex` e `caso.json`. (`bin/codex_runner_compara.py:227–234`) | `provar_executor()`, `replay()` e `executar_runner()`. (`bin/codex_runner_compara.py:261–266`, `bin/codex_runner_compara.py:279–326`) |
| Pré-check e placar | Git fornece a origem a `Destinos`; `entrada()` emite os vereditos e o total. (`bin/codex_runner.py:91–118`, `bin/codex_runner_compara.py:513–551`) | `comparar()`, `veredito()`, `controles()` e `red()` consomem a preparação e as observações. O Code confere o resultado para o RELATO. (`bin/codex_runner_compara.py:409–426`, `bin/codex_runner_compara.py:484–489`, `bin/codex_runner_compara.py:525–549`, `bin/codex_runner_compara.py:835–862`, `CLAUDE.md:204–217`) |
| Artefatos da matriz e sentinelas do RED | A fixture planta `limite.log` nos casos de falha. Replay escreve registro e resposta. Runner escreve JSONL, stderr e `limite.log`. Wrapper abre a trilha do executor, publica a resposta e escreve seu `limite.log`. Os controles escrevem os mutantes na pasta descartável. (`bin/codex_runner_compara.py:245–250`, `bin/codex_runner_compara.py:292–309`, `bin/codex_runner_compara.py:816–823`, `bin/codex_runner.py:295–311`, `bin/codex_runner.py:390–396`, `bin/codex_pergunta.sh:995–1010`, `bin/codex_pergunta.sh:1092–1107`, `bin/codex_pergunta.sh:1152–1157`) | `chamadas()`, `contrato_wrapper()`, `comparar()`, `controles()` e `red()` leem os registros, tipos, bytes e efeitos. (`bin/codex_runner_compara.py:329–335`, `bin/codex_runner_compara.py:355–398`, `bin/codex_runner_compara.py:447–477`, `bin/codex_runner_compara.py:778–832`, `bin/codex_runner_compara.py:835–862`) |
| Trilha da vaga da fixture | Wrapper escreve `abriu` e `fechou` pelo mesmo escritor. (`bin/codex_pergunta.sh:449`, `bin/codex_pergunta.sh:515`, `bin/codex_pergunta.sh:672`, `bin/codex_pergunta.sh:749`) | A prova proposta lê o caminho e os registros da fixture. Os leitores existentes são o ESTADO e o selo de vagas. (`bin/codex_vagas_estado.py:18–53`, `bin/tests/test_codex_n_vagas.sh:163`, `bin/tests/test_codex_n_vagas.sh:404–444`) |

A proposta de código se limita a `bin/codex_runner_compara.py`, com zero juízes novos e `padrao=n/a (instrumento)`. REDs propostos acima ainda sem execução [nao verificado]. (`CLAUDE.md:58–63`, `CLAUDE.md:212–218`, `app/docs/LEIS.md:146`, `x_3_brief_r2.md:5`, `x_5_aval.txt:1`)

_3805 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
