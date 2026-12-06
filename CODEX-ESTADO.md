# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 13:24** · publicado em **06/12/2026 13:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 13:24 · sessao 6373ae987ebf · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: achado | proximo: medir 10 e 11/2026 na sombra antes do pouso | onde: app/docs/PROMPTS.md:3579
leis lidas: LEI-AKITA 2, 8 e 9 (`CLAUDE.md:14–16`, `:29–32`), DINHEIRO 1–3 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15–44`), L-085, L-086, L-092, L-097, L-110 e L-113 (`app/docs/LEIS.md:115–118`, `:125`, `:136`, `:155–156`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:38–51`), CINCO item 1 e aval HERANCA-PELO-CINCO-0612-1315 (`app/docs/PROMPTS.md:3462`, `:3579`), RAMO2-LEI-A (`app/docs/CORTES.md:657`).

```python
import logging
from decimal import Decimal

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from folha.export import competencia_entregue
from ponto.management.commands.recalcular_fechamento import RUBRICAS
from ponto.models import FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

ano = 2026
rubrica_feriado = "horas_extras_100_feriado"
rubricas = (rubrica_feriado, *(r for r in RUBRICAS if r != rubrica_feriado))
ausente = "AUSENTE"
pares_medidos = total_linhas = 0
exportadas_ignoradas = []
nivel_log = logging.root.manager.disable

with transaction.atomic():
    try:
        if not getattr(settings, "HASNER_SOMBRA", False) or connection.schema_name != "juliani":
            raise SystemExit("FIM_SONDA status=erro motivo=ambiente_fora_da_sombra_juliani")

        logging.disable(logging.CRITICAL)
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

        agora = timezone.now()
        empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))

        for mes in (10, 11):
            competencia = f"{mes:02d}/{ano}"
            for empresa_id in empresas:
                if competencia_entregue(empresa_id, mes, ano):
                    exportadas_ignoradas.append(f"{competencia}@{empresa_id}")
                    continue

                mensais = FechamentoMensal.objects.filter(
                    mes=mes, ano=ano, colaborador__empresa_id=empresa_id,
                ).order_by()
                gravados = {
                    pk: dict(zip(rubricas, valores))
                    for pk, *valores in mensais.values_list("colaborador_id", *rubricas)
                }
                if not gravados and not universo_da_competencia(mes, ano, empresa_id).exists():
                    continue

                motor = recalcular_fechamento_mes(
                    mes, ano, empresa_id,
                    somente_leitura=True, propagar_falha=True, agora=agora,
                )
                pares_medidos += 1
                contagem = dict.fromkeys(rubricas, 0)
                for pk in sorted(gravados.keys() | motor.keys()):
                    linha_gravada = gravados.get(pk)
                    linha_motor = motor.get(pk)
                    for rubrica in rubricas:
                        gravado = ausente if linha_gravada is None else linha_gravada[rubrica]
                        hoje = ausente if linha_motor is None else linha_motor[rubrica]
                        if isinstance(gravado, Decimal) and isinstance(hoje, float):
                            hoje = Decimal(str(hoje))
                        if gravado == hoje:
                            continue

                        contagem[rubrica] += 1
                        total_linhas += 1
                        print(
                            f"LINHA comp={competencia} empresa_id={empresa_id} "
                            f"colaborador_pk={pk} rubrica={rubrica} "
                            f"gravado={gravado if gravado is not None else 'NULL'} "
                            f"hoje={hoje if hoje is not None else 'NULL'}"
                        )

                for rubrica, quantidade in contagem.items():
                    print(
                        f"CONTA comp={competencia} empresa_id={empresa_id} "
                        f"rubrica={rubrica} linhas={quantidade}"
                    )
    finally:
        transaction.set_rollback(True)
        logging.disable(nivel_log)

print(
    f"FIM_SONDA status=ok pares_medidos={pares_medidos} linhas={total_linhas} "
    f"exportadas_ignoradas={','.join(exportadas_ignoradas) or '-'}"
)
```

- **Retorno real.** `recalcular_fechamento_mes` preenche `leitura[colab.pk]` e, com `somente_leitura=True`, retorna esse mapa. Na chamada acima, cada valor é um dicionário `{campo: valor}` montado a partir de `CAMPOS`. `RUBRICAS` reutiliza essa lista e retira `mes` e `ano`. `app/ponto/services/fechamento.py:1351–1357`, `:1554–1557`, `:2056–2060`; `app/ponto/management/commands/recalcular_fechamento.py:32–54`.
- **Escopo e contagem.** A sonda consulta `competencia_entregue` antes de carregar o gravado ou chamar o motor. Para cada empresa e competência elegível, compara a união dos PKs do gravado e do retorno do motor, que usa `universo_da_competencia` e a janela da empresa. `AUSENTE` indica falta da linha no respectivo lado. `NULL` indica campo nulo numa linha existente. Cada `CONTA` soma as `LINHA` da mesma empresa, competência e rubrica, inclusive quando a contagem é zero. A 09 fica fora do laço. `app/folha/export.py:661–699`; `app/ponto/services/fechamento.py:38–51`, `:550–565`, `:716–723`, `:824–831`, `:1328–1339`; `app/ponto/models.py:484–488`.
- **Atribuição à regra.** Com o gravado e o motor de hoje, a sonda entrega o diff total. O motor publica o dia herdado por par no resultado intermediário, e o retorno do recálculo contém os valores mensais. Mesmo quando o motor encontra o caso D/D+1, a ocorrência por si só não demonstra a causa do delta mensal. Isolar esse efeito exigiria duas apurações dos mesmos insumos, com a regra como única diferença. A atribuição dos deltas desta frota fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2660–2691`, `:2738–2745`, `:3011–3015`; `app/ponto/services/fechamento.py:2056–2060`; `app/ponto/services/diff_frota.py:7–12`.
- **Envelope.** A chamada prevista é `bin/sonda_leitura.sh --sombra <arquivo.py>`, com `SONDA_ARVORE=<cópia>/app` para selecionar esta árvore. O envelope usa o schema `juliani`, monta a árvore em leitura e tem escritas próprias de credencial, temporário e trilha. As leituras e comparações do Python ficam na transação, e `FIM_SONDA status=ok` sai depois do rollback. Execução na sombra, PKs, valores e contagens reais [nao verificado]. `bin/sonda_leitura.sh:84–95`, `:115–143`, `:216–240`, `:245–250`; `app/chamados/management/commands/medir_ramo_slot_celula.py:264–268`.

## 06/12 13:19 · sessao 754deb9d6991 · REMEDE-R1-0612 · leitura · origem=Code

RESUMO: achado | proximo: medir 11 e 12 na sombra já carimbada e registrar a diferença entre a data citada no R1 e a data usada pelo placar | onde: app/docs/RELATO.md:1244  
leis lidas: LEI-AKITA 2, 8 e 9 (CLAUDE.md:14–16,29–32), L-099, L-114 e L-123 (app/docs/LEIS.md:122,154,144).

### 1. Método do aval

O aval de 06/12 repete o método de 24/11 **uma execução real do `e6_oraculo` por competência**, com tabela e CSV do mesmo julgamento. ESTRUTURA + CADASTRO + BATIDA somam o total de divergências. O aval original pediu as comps 10 e 11. O novo pede 11 e 12 parcial. `aval_remede_r1_0612_1320.txt:1`, `app/docs/PROMPTS.md:2874`, `app/core/placar_estrutural.py:133`.

Os dois anexos cumprem o método. Cada um chama `call_command('e6_oraculo', ...)` uma vez e agrupa o CSV pela coluna `dono_da_divergencia` já preenchida pelo comando. A sonda lê o julgamento sem criar leitor próprio de dia, hora ou dono. A lista de ESTRUTURA traz os dias, e a atribuição de cada dia à obra dona fica para a leitura posterior, como no precedente de 04/12. `script_c11.py:8–26`, `script_c12.py:8–26`, `app/ponto/management/commands/e6_oraculo.py:378–404,425–451`, `app/docs/RELATO.md:1235,1244`.

### 2. Competência parcial

O comando aceita `mes=12, ano=2026` em curso. Para empresas com corte 21, a janela nominal é **21/11 a 20/12**. Em 06/12 o E6 pode comparar **de 21/11 até 06/12 inclusive**, pois chama o espelho no modo cujo teto é `hoje`. O laço percorre até o fim nominal, mas as **14 datas futuras**, de 07/12 a 20/12 nesse corte, só entram em `dia_sem_linha_no_espelho`. **Zero divergências por dia futuro.** O corte efetivo por empresa e a presença de fechamentos da comp 12 na sombra estão [nao verificado]. `app/ponto/janelas.py:22–33,48–69`, `app/ponto/management/commands/e6_oraculo.py:276–280,296–338`, `app/ponto/services/espelho.py:1237–1238,1272–1279,1300–1305`.

A janela parcial permite o PRONTO. Os totais de 06/12 e a lista de dias ESTRUTURA com obra dona estão [nao verificado]. `aval_remede_r1_0612_1320.txt:1`, `app/ponto/management/commands/e6_oraculo.py:425–451`.

### 3. Envelope e portão

O envelope chama `sonda_leitura.sh --sombra`. A rota usa `sombra_db/sombra` com a role `leitor`, e os anexos marcam rollback no `finally`. A preparação sobe ou ajusta o Postgres de ensaio, sem restaurar o dump ou acessar o banco de prod. Credencial, grants, trilha e CSV temporário ficam fora do rollback. `envelope.sh:3–4`, `script_c11.py:6–12`, `script_c12.py:6–12`, `bin/sonda_leitura.sh:38–45,93–108,115–164,235–251`, `bin/sombra_db.sh:86–109`.

A sonda não toma a trava da sombra. O portão do deploy chama `sombra.sh --conferir`, que lê **`.sombra_stamp`**, exige dia atual e status `OK` e consulta `juliani.django_migrations` na sombra. `logs/fim/sombra.sh.-.<dia>` segue o formato do carimbo do cron. O estado do carimbo de hoje e da fila de pousos está [nao verificado]. O envelope imprime o retorno da sonda em `rc_sombra`, mas seu próprio retorno é o do `echo`. `bin/deploy.sh:132–149`, `bin/sombra.sh:81–83,542–565,568–595`, `bin/cron_run.sh:15–25`, `envelope.sh:4`.

### 4. Referência de 24/11

| Competência | Total | ESTRUTURA | CADASTRO | BATIDA | Fonte |
|---|---:|---:|---:|---:|---|
| 10/2026 | 318 | 26 | 75 | 217 | `app/docs/BACKLOG.md:835` |
| 11/2026 | 391 | 37 | 79 | 275 | `app/docs/BACKLOG.md:835` |

A comparação direta com a rodada do aval é a da comp 11. Para 12/2026 em 24/11, a referência está [nao verificado]. `app/docs/BACKLOG.md:835`, `aval_remede_r1_0612_1320.txt:1`.

### 5. Placar e registro do achado

A frase **“termometro em dia”** sai de `veredito()` e é publicada no `ESTADO.md` por `bin/gerar_estado.py`. As ocorrências históricas no RELATO arquivado citam 09/10. O texto e a prova do R1 na cópia citam **24/11/2026**, 12 dias antes do aval. Já o campo `medido em` usa a maior data encontrada no nome dos arquivos da fonte declarada. O RELATO registra uma medição de **04/12/2026** nessa fonte, dois dias antes do aval. `app/core/placar_estrutural.py:126–135,682–697`, `bin/gerar_estado.py:32–58,79–85,106–121,419–422`, `app/docs/RELATO-ARQUIVO.md:41090–41092`, `app/docs/RELATO.md:1244`.

Com `medido em 24/11`, o código daria **AMARELO**, pois vence a partir de sete dias. O achado comprovado é que o texto do R1 ainda cita 24/11 enquanto o RELATO registra 04/12 na fonte usada para a data. A saída publicada em 06/12 está [nao verificado]. O registro cabe no **RELATO de 06/12**, junto ao resultado do REMEDE-R1-0612, seguindo o precedente de `app/docs/RELATO.md:1244`. `app/core/placar_estrutural.py:64,133–135,660–697`, `app/docs/RELATO.md:401–402,1244`.

## 06/12 13:10 · sessao 8d8f739b6e94 · CURA-DE-FASE-NO-OP-APOS-FALHA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o RED-CERTO com Django e PostgreSQL de teste, depois opus verificar | onde: app/escala/tests/test_cura_de_fase_virada_data.py:155  
leis lidas: L-001, L-002, L-007, L-020, L-021, L-092, L-099, L-112, L-113, L-117, L-123, L-126 e L-128 (`app/docs/LEIS.md:59,60,65,71,72,122,125,138,144,147,150,155,157`), LEI-AKITA 7 e P13 (`CLAUDE.md:26,126,131`), RED-CERTO (`app/docs/PROMPTS.md:3224,3225,3258,3265`).

**Arquivos tocados**

- [app/colaboradores/services/vinculo.py](/home/ronald/wt-codex-cura-de-fase-no-op-apos-falha-130422/app/colaboradores/services/vinculo.py:330) — a falha da regeneração retroativa sai pelo `atomic` externo e desfaz o segmento. O censo usa a saída `RECUSADO` existente. `app/colaboradores/services/vinculo.py:170`, `app/ponto/management/commands/censo_fase_12x36.py:425`.
- [app/ponto/tests/test_cadastro_futuro_c3.py](/home/ronald/wt-codex-cura-de-fase-no-op-apos-falha-130422/app/ponto/tests/test_cadastro_futuro_c3.py:128) — RED antes da reescrita. Na base e no mutante, caiu na asserção com `Escala vinculada`, juíza `None` e uma chamada ao histórico. O recorte local sem banco passou com **108 testes**. `app/ponto/tests/test_cadastro_futuro_c3.py:159`, `app/ponto/tests/test_cadastro_futuro_c5e.py:1`.
- [app/escala/tests/test_cura_de_fase_virada_data.py](/home/ronald/wt-codex-cura-de-fase-no-op-apos-falha-130422/app/escala/tests/test_cura_de_fase_virada_data.py:155) — injeta a falha após a reescrita real e exige rollback de vínculos, células, carimbos, eventos e trilhas. A mesma lista deve aplicar na retomada e dar `NO_OP` sem chamar o executor na repetição seguinte. O ambiente falhou no import de `django.contrib`. Execução ORM na base, na cura e no mutante [nao verificado]. `app/escala/tests/test_cura_de_fase_virada_data.py:26,175,184,198,203,212`.

**Mutante.** Recolocar o `try/except Exception` em `app/colaboradores/services/vinculo.py:324–332`, com o handler da base `:334–335` que só registra o erro e segue. O RED sem banco caiu novamente em `app/ponto/tests/test_cadastro_futuro_c3.py:159`. No ORM, a asserção que deve cair exige `RECUSADO` em `app/escala/tests/test_cura_de_fase_virada_data.py:198` [nao verificado].

**Quem mais lê.** Os chamadores diretos do executor são o censo, a tela de vínculo, a troca pelo chat e a régua de defesa. A juíza consultada no `NO_OP` também alimenta o supra-juiz e o espelho. O vizinho citado em `alimentacao.py:269` é documentação da juíza. `app/ponto/management/commands/censo_fase_12x36.py:417,427`, `app/colaboradores/views.py:449`, `app/colaboradores/services/troca_pelo_chat.py:75`, `app/escala/regua_defesa.py:324`, `app/escala/servico_jornada.py:63`, `app/ponto/supra_juiz.py:174`, `app/ponto/services/espelho.py:272`, `app/escala/alimentacao.py:240,269`.

## 06/12 13:08 · sessao f11ebcf086c5 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: achado | proximo: certificar o RED vigente e medir a frota 10/11 na sombra | onde: app/ponto/tests/test_feriado_um_juiz_porta.py:1253
leis lidas: DINHEIRO 1–3 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15–44`), L-085, L-086, L-092, L-097, L-110 e L-113 (`app/docs/LEIS.md:115–118`, `:125`, `:136`, `:155–156`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:38–51`), CINCO item 1 e aval de 06/12 (`app/docs/PROMPTS.md:3462`, `:3579`), RAMO2-LEI-A (`app/docs/CORTES.md:657`).

### 1. Confere do aval

**Nenhuma contradição com as leis vigentes consultadas.** CINCO item 1, L-085 e RAMO2-LEI-A atribuem o segundo par à jornada iniciada em D. A L-097 mantém a folga comum pendente sem autorização. A dobra de feriado segue o ciclo e o dia de início, conforme a emenda da L-086. A instrução anterior de pagar 4 h em D+1 está expressamente revogada pelo aval de 06/12. `app/docs/PROMPTS.md:3187`, `:3462`, `:3579`, `app/docs/LEIS.md:115–118`, `app/docs/CORTES.md:657`.

A L-113 permite o recálculo genérico fora da guarda e preserva a trilha e o TXT anterior. A L-092 segue protegendo a 09 na guarda. O aval desta obra exclui qualquer exportada e exige a lista por colaborador e rubrica antes do pouso. Esse prazo é condição expressa do aval, embora o rito geral do ESPELHO-ONLINE dispense a medição antecipada como portão. `app/docs/LEIS.md:125`, `:155–156`, `app/ponto/services/fechamento.py:38–51`, `app/docs/PROMPTS.md:3437`, `:3579`.

### 2. Motor e testes [nao verificado]

**Sim, pela leitura da cópia.** No cenário do RED, com vínculo único, escala certa, previsto zero, janela vigente e sem autorização, o vão de 5 h faz o segundo par herdar D. O laço usa D para consultar a folga e passa D à guarda. Como D é comum, a guarda zera as rubricas e registra **0 h HE100-feriado e duas pendências em D**, uma de **240 min às 18:00** e outra de **240 min às 03:00**. A partição também lê o dia publicado da jornada. `app/ponto/motor_calculo_v2.py:2660–2691`, `:2729–2745`, `:1620–1675`, `:3011–3014`, `app/ponto/calculador/regras.py:398–431`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1213–1257`.

- O **RED alvo** é teste comum, sem `expectedFailure` ou `skip`. Confere zero no `FechamentoMensal` e a lista exata das duas pendências do motor. O controle parcial confere a pendência das 18:00. O inverso, com D feriado, exige 8 h, zero pendência e ambos os pares em D. Os três são testes comuns. `app/ponto/tests/test_feriado_um_juiz_porta.py:1182–1211`, `:1240–1257`.
- A virada confirmada `12x36 → 6x1` tem teste comum que exige 4 h no feriado de D+1. O RAMO2 também tem teste comum de herança e rubrica para o vão de 5 h. A fronteira de **6 h exatas** tem teste próprio e ficou em outra fatia. `app/ponto/tests/test_feriado_um_juiz_porta.py:1280–1283`, `app/ponto/tests/test_ramo2_heranca_vao.py:123–149`, `:377–395`, `app/docs/PROMPTS.md:3481`.

**obra = so prova e frota.** O diff de produção necessário para este caso é zero. O `!` v2 tinha escopo literal para implementar as 4 h revogadas. Qualquer outra intervenção no motor exige `!` específico. O registro antigo de dois `xfail` ficou desatualizado. Faltam a certificação dos testes vigentes e o DIFF nominal antes do pouso. Execução dos testes e identidade Git do HEAD da cópia [nao verificado]. `CLAUDE.md:170–173`, `app/docs/PROMPTS.md:3187`, `:3579`, `app/docs/BACKLOG.md:2296`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257`, `:1280–1283`.

### 3. DINHEIRO

- **10/2026** saiu da guarda. O registro descreve pagamento manual sem TXT. Medir o DIFF pela L-113 e levar ao DP **pago × devido** por colaborador e rubrica. **11/2026 J.A.** é a competência corrente do recorte. A sonda registrada a encontrou aberta nas quatro empresas. A lista nominal da 11 faz parte do pronto. Estado atual de entrega por empresa e impacto desta obra [nao verificado]. `app/ponto/services/fechamento.py:38–51`, `app/docs/RELATO.md:1652`, `app/docs/BACKLOG.md:2123`, `:2296`.
- **Medida na sombra.** Usar o mesmo retrato e a janela de cada empresa, com a frota de `universo_da_competencia`. O comando real é `recalcular_fechamento --mes <mes> --ano 2026 --empresa <id> --apply`. Para medir, chamar na sombra a mesma função do comando e do botão, `recalcular_fechamento_mes(mes, 2026, empresa_id, somente_leitura=True, propagar_falha=True)`. O CLI sem `--apply` só fotografa o gravado. `app/ponto/management/commands/recalcular_fechamento.py:77–81`, `:110–132`, `app/ponto/views.py:1284`, `app/ponto/services/fechamento.py:626–650`, `:716–723`, `app/ponto/janelas.py:66–69`.
- **Entrega antes do pouso.** Publicar no RELATO a tabela completa por competência, empresa, `colNN` e rubrica, com **gravado, base reapurada, árvore candidata e deltas**. Incluir as rubricas canônicas, começando por `horas_extras_100_feriado`, e registrar linhas novas ou ausentes. Guardar o snapshot anterior por colaborador em `logs/FERIADO-L097-HERANCA-D1/reversao_antes.json` como caminho proposto. Para eventual aplicação autorizada, provar por hash a integridade das exportadas, inclusive a 09, e publicar a prova de frota depois. Lista, deltas, snapshot e hashes desta obra [nao verificado]. `app/ponto/services/diff_frota.py:7–12`, `:101–126`, `app/ponto/management/commands/recalcular_fechamento.py:32–71`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–24`, `app/docs/PROMPTS.md:3579`.

## 06/12 13:08 · sessao ee45d8512ddb · INVENTARIO-GERADOR · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 06/12 13:06 · sessao 486cf826d69e · INVENTARIO-GERADOR · leitura · origem=Code

RESUMO: achado | proximo: transcrever DESENHO, conferir sombra verde na sessao e pousar na vez | onde: app/docs/PROMPTS.md:3577  
leis lidas: app/docs/PROMPTS.md:3568,3569,3574,3575,3577 · .claude/skills/paradas-e-avais/SKILL.md:20 · .claude/skills/dinheiro-e-exportacao/SKILL.md:15 · app/docs/LEIS.md:155 · .claude/skills/codex-e-agentes/SKILL.md:28

### 1. Árvore e recibo da INV

**A árvore bate.** `git rev-parse 'cbd6437f9^{tree}'` na worktree indicada devolveu `991877187acce0ddec1036b0b188877d9460f543`, idêntica à do aval e à do APROVA c20. O aval estava na última linha na primeira leitura e segue na linha 3577 do PROMPTS vivo. `app/docs/PROMPTS.md:3577` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:1` · `/home/ronald/saas-hasner/.git/worktrees/wt-fila-inv-121050/HEAD:1`

A base comum é `30ed57d31`. Conferi o histórico até `55093e3de` e até `659cd8703`, o `main` vivo na última leitura. As mudanças desde a base ficaram em `app/docs/BACKLOG.md`, `app/docs/PROMPTS.md` e `app/docs/RELATO.md`. A INV muda `app/docs/FILA.md` e dez caminhos fora de `app/docs/`. A composição em memória do merge sobre `55093e3de` deu `85dea93e1d335263c061fb7e3a2882a311831c64`, com **zero diferenças fora de `app/docs/`** contra a árvore aprovada. O digest medido com o `main` como base bate com o recibo c20, `0ca0ee6ded14b96dfb2c1eefa961d17e8db5c4ce94cb9a45fbb38b412c4860ae`. `logs/INVENTARIO-GERADOR/final/laudo_c20.md:2` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:4` · `bin/disjuntor.py:1203` · `bin/disjuntor.py:2243`

### 2. Linha que o B3 lê

Transcrição literal proposta da palavra do Ronald, testada no reconhecedor. Deve ficar em uma das **duas primeiras linhas úteis** do RELATO, abaixo de eventual faixa de censo. A frase `libera B3 ...` do aval precisa dessa forma para casar com o parser. `app/docs/PROMPTS.md:3577` · `bin/disjuntor.py:804` · `bin/disjuntor.py:2346` · `bin/hook_stop_fila1.py:473` · `bin/hook_stop_fila1.py:500`

```text
DESENHO INVENTARIO-GERADOR: lei=juiz unico pergunta=A arvore aprovada no laudo c20 pode pousar? Sim, somente arvore=991877187acce0ddec1036b0b188877d9460f543, aval LIBERA-INVENTARIO-0612-1305 app/docs/PROMPTS.md:3577 logs/INVENTARIO-GERADOR/final/laudo_c20.md:1
```

A sessão marca o `PAREI` da INV como `RESPONDIDA por LIBERA-INVENTARIO-0612-1305 (06/12 13:05): antes: PAREI: ! b3-INVENTARIO-GERADOR | espera Ronald`. A linha `DESENHO` fica disponível para o B3 consumir. O reconhecimento de `DESENHO` não reescreve o `PAREI` nem grava `arvore_solta`, então a sessão confere a restrição literal de árvore antes do commit. O marcador atual `b3-INVENTARIO-GERADOR` também fica fora do padrão que o rearme automático marca. `app/docs/RELATO.md:5` · `.claude/skills/paradas-e-avais/SKILL.md:47` · `bin/disjuntor.py:1671` · `bin/disjuntor.py:1882`

O commit de etiqueta prova o OID, mas `_tree_da_obra` devolveu `False` para a INV. O pai alcançável `b1578ee5d` tem a mesma árvore e não declara `OBRA:`. Isso afeta a prova de soltura automática, não a via `DESENHO` do aval. A função citada como `_aprovacao_que_solta` aparece no código vivo como `_candidata_solta`, e o c20 declara que `ERRO-BOBO` não cabe. `bin/disjuntor.py:1298` · `bin/disjuntor.py:1682` · `bin/disjuntor.py:1731` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:3` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:9`

### 3. O que medir logo após o pouso [nao verificado]

- **REGEN-09 c8** ganhou APROVADO, `APROVA-DIFF` e `ERRO-BOBO` durante a conferência. A árvore `1c33ed9c57354c6887a823eb7239d74425ec6063` já contém a INV. A recomposição em memória depois da INV manteve essa árvore fora de `app/docs/`. Com a INV como base, o delta próprio da REGEN tem sete arquivos e `--digest-guardado` devolve `guardado=nenhum`. O recibo `1533aeb4…` cobre o diff combinado que ainda incluía o `bin/` da INV. **O pouso isolado da INV preserva a equivalência da árvore aprovada da REGEN.** `logs/REGEN-09-PREVISTO-612-935/final/laudo_c8.md:3` · `logs/REGEN-09-PREVISTO-612-935/final/laudo_c8.md:8` · `app/docs/RELATO.md:407` · `bin/disjuntor.py:2243`
- **E4B** estava na c45, com REPROVA no último laudo final encontrado. **EXPIRAÇÃO c9** teve inteira vermelha. A soltura da c8 para `d55026ffb088` já havia envelhecido na recomposição sobre `30ed57d31`, antes da INV. Nessas duas voltas, nenhuma soltura aprovada foi encontrada para o pouso da INV fazer caducar. `logs/E4B-SCA-25-COBRANCA-INDEVIDA/final/laudo_c41.md:1` · `app/docs/RELATO.md:414` · `app/docs/RELATO.md:415` · `app/docs/RELATO.md:443`

Depois do pouso, releia os laudos e o topo do RELATO, liste o delta efetivo da INV e compare cada árvore aprovada com a árvore que a respectiva obra gravaria sobre a nova base. Diff vazio fora de docs preserva a equivalência da árvore. Se o novo delta tocar `bin/` ou `migrations/`, o digest precisa casar com o `APROVA-DIFF` daquela obra. `app/docs/PROMPTS.md:3577` · `bin/disjuntor.py:1203` · `bin/disjuntor.py:2223`

```bash
git diff-tree -r --no-renames --name-status "$pouso_inv^1" "$pouso_inv" -- . ':(exclude)app/docs/**'
git diff-tree -r --no-renames --name-status "$arvore_aprovada" "$arvore_recomposta" -- . ':(exclude)app/docs/**'
python3 -I -B bin/disjuntor.py --digest-guardado "$arvore_recomposta" "$pouso_inv"
```

### 4. Leis candidatas

- **DINHEIRO e exportada.** Nenhuma contradição encontrada. O c20 classifica a INV como mão única pelo caminho e registra que ela não move dinheiro. O aval libera o pouso da INV. As condições de apply e da competência guardada seguem aplicáveis à REGEN. `logs/INVENTARIO-GERADOR/final/laudo_c20.md:8` · `app/docs/PROMPTS.md:3577` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` · `app/docs/LEIS.md:156`
- **Sombra.** Nenhuma contradição encontrada. `SOMBRA-DIVERGE-1-0612-0200` veda `--sem-sombra` sem palavra do Ronald, e `SOLTA-POS-JANELA-0612-0900` exige `--conferir` verde em cada pouso. O carimbo tem `OK`, `diverge=0`, `erros=0`. Nesta sessão, `--conferir` retornou 1 porque o acesso ao socket do Docker foi negado. **Verde do portão na hora do pouso: [nao verificado].** `app/docs/PROMPTS.md:3568` · `app/docs/PROMPTS.md:3569` · `.sombra_stamp:9` · `.sombra_stamp:14` · `.sombra_stamp:17` · `bin/sombra.sh:542` · `bin/sombra.sh:561`
- **APROVA-DIFF para `bin/`.** Nenhuma contradição encontrada. Os quatro caminhos de `bin/` da INV acionam o portão e o recibo c20 bate com o digest medido. `logs/INVENTARIO-GERADOR/final/laudo_c20.md:2` · `.claude/skills/codex-e-agentes/SKILL.md:28` · `bin/disjuntor.py:2313`

## 06/12 13:05 · sessao 75160dd712df · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: bloqueia 73 | proximo: Code rodar a suite com as dependências, conferir os RED e mutantes e encaminhar ao opus verificador | onde: app/r.md:22  
leis lidas: LEI-AKITA, cláusula pétrea, L-020, L-099, L-113, L-123, L-124, L-126, L-128, RED-CERTO e cortes E4B. [Referências em r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/r.md:2)

- **C7.** Os dois casos falhavam no import de `anexar_nota_de_lastro`. Corrigi esse dublê e o retorno de `dias_encerrados(motivos=True)`, que introduzia `enc:0` nas impressões. Os quatro testes passaram com as asserções intactas. Remover o horizonte da v5 ou a condição de fato novo produziu zero lavras nos casos respectivos. Suprimir `razoes_orfas` também derrubou a asserção da ata. [Dublês e asserções](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/ponto/tests/test_c7_razao_sobra_sem_banco.py:117) · [Resultados dos mutantes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/r.md:8) [nao verificado]
- **S4.** A chamada é o **escritor** do recálculo mensal solicitado pelo outbox. Declarei o evento e seu motivo no censo, preservando o teto de 12 para os demais sítios. O selo acusava `chamados/reconciliador.py:1648` fora do censo. Os três testes passaram com um dublê em memória de `SimpleTestCase`. Remover a entrada reproduziu a falha, e um leitor sintético também foi rejeitado. [Consumidor](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/chamados/reconciliador.py:1648) · [Gravação mensal](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/ponto/services/fechamento.py:1368) · [Censo e mutantes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/r.md:10)

Na varredura nativa, **24 de 97 módulos passaram e 73 tiveram erros de importação**. O relatório lista os módulos e os pontos de falha, incluindo Django e `freezegun`. Suite completa, banco e efeito em produção **[nao verificado]**. [Varredura em r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123358/app/r.md:20) [nao verificado]

## 06/12 13:04 · sessao 51b13facd3ec · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o recorte Django e a inteira c10, conferir RED e mutantes, depois encaminhar ao opus | onde: app/manage.py:11  
leis lidas: LEI-AKITA (CLAUDE.md:8), L-025, L-026, L-085 e L-126 (app/docs/LEIS.md:76, :77, :117, :147), RED-CERTO e avais do construtor (app/docs/PROMPTS.md:3225, :3258, :3265).

**Rescisão.** As duas falhas eram regressões de comportamento. Os símbolos observados pelos testes continuavam no caminho, mas a guarda de presença da c9 retornava antes deles para a fixture desligada. `folha_manda` agora pede `para_apuracao=True` ao mesmo juiz e repassa o dia civil recebido. A consulta de presença continua vetando desligados, e o pareador continua recebendo as marcas pela porta `batidas_apuraveis`. `app/folha/tests/test_rescisao.py:40`, `app/ponto/turnos.py:2259`, `app/ponto/turnos.py:2343`, `app/relatorios/cartao_pela_celula.py:450`.

**RED e mutantes.** Executei os corpos dos dois testes com adaptadores locais para Django, ORM e a carga do espelho. Antes da cura, reproduziram `_turno_aberto_calc` chamado zero vezes e `False is not true`. Depois, ambos passaram com as asserções originais. Reaplicar a guarda de desligamento à apuração derrubou os dois. Trocar `hoje` por `agora.date()` derrubou o primeiro com `07/10` em vez de `06/10`. Ler `Batida.objects` diretamente derrubou o segundo com duas marcas em vez de uma. `app/folha/tests/test_rescisao.py:430`, `app/folha/tests/test_rescisao.py:431`, `app/folha/tests/test_rescisao.py:780`, `app/folha/tests/test_rescisao.py:782`.

**Diagrama.** Regenerei `ARQUITETURA.mmd` e `MAPA.md` pela função que o selo chama. Os 21 testes do selo passaram com o adaptador local. Nenhuma aresta mudou. O nó `tela` passou de 109 para 108 pendentes e a pergunta de turno vivo, de 9 para 8. A c9 passou a importar `turnos_abertos_de` nos leitores de presença, e o gerador refletiu a redução no contador. `app/core/tests/test_selo_diagrama_do_codigo.py:29`, `app/core/tests/test_selo_diagrama_do_codigo.py:98`, `app/docs/ARQUITETURA.mmd:360`, `app/docs/MAPA.md:222`, `app/core/views.py:119`, `app/ponto/views.py:385`.

**Varredura.** Zero falhas nos três testes de período de rescisão e nos 25 testes de ponto executados localmente. O recorte Django parou antes da coleta por falta de `django.core`. As demais falhas e o resultado da inteira c10 ficam **[nao verificado]**. `app/folha/tests/test_rescisao_periodo.py:10`, `app/manage.py:11`. [Relato completo](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-125438/app/r.md)

## 06/12 13:02 · sessao 0a1fa7db6209 · NASCE-EM-ENTREGUE · sonda · origem=Code

RESUMO: achado 1 | proximo: encaminhar NASCE-EM-ENTREGUE à fila própria fora da cerca | onde: app/docs/BACKLOG.md:2837  
leis lidas: L-113 (app/docs/LEIS.md:155) e L-113 x DINHEIRO 2 (app/docs/LEIS.md:156)

**Sim. `com_guarda + exportada_sem_guarda = 11 + 21 = 32 > 0`.** O grupo `usuarios` concentra **20 dos 32 casos (62,5%)**, com 7 `com_guarda` e 13 `exportada_sem_guarda`. `sistema:vigia_de_hora` responde pelos outros 12 e tem o maior total geral, 8.751. `sonda/anexos:4–14`

Na cópia, a regra da **fila própria fora da cerca** está no [BACKLOG.md:2837](/home/ronald/codex_ws/55093e3de25cf775d8037c56c558408aeb2a8a81/app/docs/BACKLOG.md:2837) e no [RELATO.md:5931](/home/ronald/codex_ws/55093e3de25cf775d8037c56c558408aeb2a8a81/app/docs/RELATO.md:5931). A linha 2836 é de `C6-PROJECAO-X-QVIVAS-ATO`. `app/docs/BACKLOG.md:2836`

As referências `sonda/anexos` apontam para o bloco fornecido, com o cabeçalho `sonda_leitura` na linha 1.

| Emissor | `com_guarda` | `exportada_sem_guarda` | `aberta` | Total | Fonte |
|---|---:|---:|---:|---:|---|
| `sistema:censo_fase_12x36` | 0 | 0 | 24 | 24 | `sonda/anexos:4` |
| `sistema:consumir_eventos_celula` | 0 | 0 | 26 | 26 | `sonda/anexos:5` |
| `sistema:detectar_ausencias` | 0 | 0 | 2 | 2 | `sonda/anexos:6` |
| `sistema:disparar_perguntas_competencia` | 0 | 0 | 5 | 5 | `sonda/anexos:7` |
| `sistema:lavrar_foto_folgas` | 0 | 0 | 2 | 2 | `sonda/anexos:8` |
| `sistema:marcar_foto_ausente_retro` | 0 | 0 | 102 | 102 | `sonda/anexos:9` |
| `sistema:processar_alertas_avancados` | 0 | 0 | 2 | 2 | `sonda/anexos:10` |
| `sistema:processar_alertas_turno` | 0 | 0 | 631 | 631 | `sonda/anexos:11` |
| `sistema:processar_cartorio` | 0 | 0 | 363 | 363 | `sonda/anexos:12` |
| `sistema:vigia_de_hora` | 4 | 8 | 8.739 | 8.751 | `sonda/anexos:13` |
| `usuarios` | 7 | 13 | 3.006 | 3.026 | `sonda/anexos:14` |
| **Total** | **11** | **21** | **12.902** | **12.934** | `sonda/anexos:4–14` |

**Controle do stderr.** `trilhas_excluidas {'conversa': 1}`, uma trilha excluída da matriz. O trecho fornecido termina nesse controle, sem linha de erro. `sonda/anexos:3–15`

Outros contadores, o código de saída e a correspondência entre o script executado e o texto do dossiê ficam [nao verificado].

## 06/12 13:01 · sessao 03d848beef42 · CURA-DE-FASE-NO-OP-APOS-FALHA · leitura · origem=Code

RESUMO: achado | proximo: abrir RED da falha de regeneracao retroativa no executor de vinculo | onde: app/colaboradores/services/vinculo.py:334  
leis lidas: L-002, L-007, L-020, L-021, L-092, L-099, L-112, L-113, L-117, L-123, L-128 (`app/docs/LEIS.md:60`, `:65`, `:71`, `:72`, `:125`, `:122`, `:157`, `:155`, `:138`, `:144`, `:150`), P13 e LEI-AKITA 7 (`CLAUDE.md:126`, `:131`, `:26`), FAMILIA-FASE-12x36, VINCULO-LINHA-DO-TEMPO, E1 opção A e recusa sem vigência (`app/docs/PROMPTS.md:265`, `:272`, `:1409`, `:1450`), K9 e CURA-DE-FASE-1800 (`app/docs/CORTES.md:426`, `:607`).

# CURA-DE-FASE-NO-OP-APOS-FALHA · dossie_c1 · MÃO ÚNICA

A obra está registrada e a ordem viva manda serializar arquivos em comum. O RELATO confirma o lançamento de `vagas_c2`. A colheita nominal desta puxada e o hash `50ee59a6c44a941dc9e0d4912aa0c66721ae4539` ficaram [nao verificado]. Entrega em texto, em somente leitura. `app/docs/BACKLOG.md:2838`, `app/docs/BACKLOG.md:1982`, `app/docs/PROMPTS.md:3575`, `app/docs/RELATO.md:406`.

## 1. Mapa curto

- **Já faz no caminho íntegro.** `_curar` converte a virada ISO para `date`, pergunta `escala_vigente` e imprime `NO_OP` quando o vínculo devolvido começa na virada e tem a âncora proposta. O R2 usa a mesma lista duas vezes e confere a geradora da célula e os vínculos campo a campo. Na célula existente que ainda nomeia a geradora encerrada em D−1, a juíza devolve `None`. Dia sem célula ou sem geradora segue o caminho de vigência previsto pela própria juíza. `app/ponto/management/commands/censo_fase_12x36.py:400`, `app/escala/services_jornada.py:63` [nao verificado], `app/escala/servico_jornada.py:63`, `app/escala/alimentacao.py:281`, `app/escala/tests/test_cura_de_fase_virada_data.py:121`.
- **Atravessa** `_curar` → `julgar_vinculo` → `executar_vinculo` → fechamento e absorção de vigências → regeneração retroativa pela porta da célula → suplemento futuro → reconciliação e trilha. O executor tem um `atomic` externo. Uma exceção capturada na chamada retroativa que deixe a transação utilizável permite seguir com o vínculo gravado e a célula velha. Na repetição, o juiz do cadastro pode dizer `no_op` para a linha já existente, mas `_curar` ainda chama o executor. Ele volta a fechar, absorver e salvar. `app/ponto/management/commands/censo_fase_12x36.py:423`, `app/colaboradores/services/vinculo.py:101`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:170`, `app/colaboradores/services/vinculo.py:215`, `app/colaboradores/services/vinculo.py:254`, `app/colaboradores/services/vinculo.py:284`, `app/colaboradores/services/vinculo.py:318`.
- **Quanto se usa pela função real.** `_curar` tem uma entrada produtiva estática, sob `--curar`, com teto padrão de **5 colaboradores**. O cron das 07:38 usa `--lavrar`. O RELATO registra duas corridas de setembro antes da quebra, uma queda em 17/11 com zero escrita e a corrida real de 18/11 com **4 colaboradores, 76 células regeneradas e 32 chamados encerrados**. Frequência atual da falha retroativa e estoque atual de células afetadas [nao verificado]. `app/ponto/management/commands/censo_fase_12x36.py:34`, `app/ponto/management/commands/censo_fase_12x36.py:267`, `app/ponto/management/commands/censo_fase_12x36.py:371`, `app/config/crons.py:638`, `app/docs/RELATO.md:5901`, `app/docs/RELATO.md:5818`.

## 2. Censo fechado do ato

**Escritores.** Para esta cura, `executar_vinculo` grava o vínculo da virada, delega os fins a `fechar_vigencia` e a absorção a `absorver_vigencias_posteriores`. A âncora explícita faz a recalibração voltar sem escrita. A casa da proveniência da célula é `ponto/portas/celula.py`: nascimento em `gerar_celulas_periodo`, correção em `regenerar_celulas_vinculo`, edição humana em `editar_dia` e reversão por `dna_anterior` em `reverter_regeneracao_dia`. O FK também pode ficar nulo por `SET_NULL` na exclusão do vínculo. `app/colaboradores/services/vinculo.py:215`, `app/colaboradores/services/vinculo.py:242`, `app/colaboradores/services/vinculo.py:254`, `app/colaboradores/services/vinculo.py:281`, `app/colaboradores/services/vinculo.py:288`, `app/colaboradores/services/vinculo.py:644`, `app/colaboradores/services/vinculo.py:802`, `app/escala/utils.py:2244`, `app/ponto/portas/celula.py:285`, `app/ponto/portas/celula.py:318`, `app/ponto/portas/celula.py:331`, `app/ponto/portas/celula.py:683`, `app/ponto/portas/celula.py:897`, `app/ponto/portas/celula.py:998`, `app/escala/models.py:1703`.

**Entradas do executor.** Quatro chamadas diretas. Tela, chat e régua de defesa respeitam o `no_op` do juiz do cadastro antes de invocar o executor. No comando de fase, a juíza do dia decide o `NO_OP` e, se ela calar, o comando chama o executor mesmo com `v['acao'] == 'no_op'`. `app/colaboradores/views.py:442`, `app/colaboradores/services/troca_pelo_chat.py:72`, `app/escala/regua_defesa.py:319`, `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/ponto/management/commands/censo_fase_12x36.py:425`.

**Chamadas à regeneração.** São **16 sítios diretos em 10 arquivos**, por varredura estática de código Python fora de testes e migrações, incluindo o reexport do comando. A implementação é `app/ponto/portas/celula.py:137` e o reexport está em `app/ponto/management/commands/gerar_celulas.py:13`.

| Chamador | Sítio |
|---|---|
| Executor de vínculo, alteração de feriado no vínculo, alteração de município do posto | `app/colaboradores/services/vinculo.py:331`, `:918`, `:967` |
| Correção retroativa por comando | `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231` |
| Sinais de vigência e âncora | `app/escala/signals.py:73`, `:125` |
| Relavra da foto de folgas e correção de folgas | `app/escala/folgas.py:308`, `:408`, `:414` |
| Propagação de template | `app/escala/services/cadastro_tipo.py:352` |
| Escala automática e desfazimento | `app/escala/services/escala_auto_executor.py:107`, `:147` |
| Suplemento futuro do cadastro | `app/ponto/services/cadastro_futuro.py:58` |
| Regeneração autorizada em exportada | `app/ponto/portas/regen_exportada.py:185` |
| Gerador, manutenção de hoje | `app/ponto/management/commands/gerar_celulas.py:323` |
| Casca de regeneração de um dia, usada pelo apply e pelo diff COL900 | `app/ponto/portas/celula.py:829`, `app/ponto/management/commands/aplicar_col900.py:236`, `app/ponto/management/commands/diff_col900.py:72` |

**Quem lê o `None` deste estado.**

| Leitor | Consequência no caminho |
|---|---|
| Censo da fase | Exclui o dia do agrupamento 12x36. Se nenhum dia responder, pula a linha. `app/ponto/management/commands/censo_fase_12x36.py:157` |
| Repetição da mesma lista em `_curar` | `escala_vigente` entrega à juíza a geradora nomeada. `None` impede o `NO_OP` e a linha cai na porta de vínculo. `app/escala/servico_jornada.py:46`, `app/escala/servico_jornada.py:61`, `app/escala/alimentacao.py:291`, `app/ponto/management/commands/censo_fase_12x36.py:417` |
| Suplemento futuro e gerador de hoje | O suplemento de atributo admite o dia com `None` no universo estritamente futuro. A manutenção de hoje pula `None`. O gerador de período cria a célula ausente e pode completar DNA histórico nulo. A célula antiga com DNA e geradora já gravados fica para a porta de correção. `app/ponto/services/cadastro_futuro.py:22`, `app/ponto/services/cadastro_futuro.py:49`, `app/ponto/management/commands/gerar_celulas.py:321`, `app/ponto/portas/celula.py:997` |
| Diagnóstico do dia, espelho, fechamento e cartório | O supra-juiz aproveita `None` para alimentar o diagnóstico de cadastro com a célula e a demissão. O espelho consulta a mesma juíza. O fechamento deixa de atribuir esse dia à geradora na primeira passagem por dono. O cartório recebe lista vazia de marcos nessa leitura. `app/ponto/supra_juiz.py:174`, `app/ponto/supra_juiz.py:185`, `app/ponto/supra_juiz.py:194`, `app/ponto/services/espelho.py:272`, `app/ponto/services/fechamento.py:235`, `app/ponto/services/cartorio.py:925`, `app/ponto/services/cartorio.py:940` |
| Auditoria e lavra da fase | O auditor consulta a juíza para identificar geradora fora da vigência. A reabertura da lavra de fase lê os carimbos da célula, inclusive `regenerada_em`. `app/chamados/management/commands/auditar_invariantes_chamados.py:390`, `app/escala/services/fase_12x36.py:151`, `app/escala/services/fase_12x36.py:188` |

O censo fecha as chamadas de regeneração e as **duas decisões de leitura dentro da cura de fase**. O resultado também circula pelas cascas gerais da juíza, incluindo o carregador de pares e a carga de turnos. O inventário transitivo de todas as telas, relatórios e consumidores a jusante ficou [nao verificado]. Em vínculo novo, os sinais de vigência e âncora pulam `created`. Ao salvar vínculo existente, eles podem regenerar se o respectivo campo mudar e também capturam falhas do passado. Isso exige fixture separada para atribuir a falha ao sítio certo. `app/escala/alimentacao.py:329`, `app/escala/alimentacao.py:342`, `app/escala/alimentacao.py:370`, `app/ponto/turnos.py:3276`, `app/escala/signals.py:54`, `app/escala/signals.py:76`, `app/escala/signals.py:111`, `app/escala/signals.py:128`.

## 3. Leis herdadas

| Lei | Obrigação para a volta |
|---|---|
| **L-020, célula soberana, e P13** | Dia e marcos são dados com DNA congelado. A escrita automática passa pela porta da célula. A mão humana fica identificada por `origem='editada'`. `CLAUDE.md:126`, `CLAUDE.md:131`, `app/docs/LEIS.md:71` |
| **Exceção formal de 16/08** | Passado errado por cadastro pode ser corrigido por `regenerar_celulas_vinculo`. A célula registra `dna_anterior`, `regenerada_em` e `regeneracoes` na reescrita em jogo. `app/ponto/portas/celula.py:137`, `app/ponto/portas/celula.py:322`, `app/escala/models.py:1715` |
| **L-007 e LEI-AKITA 7** | Um escritor canônico por estado, tripwire, ato crítico com usuário, antes/depois e motivo. Log de erro identifica falha. A trilha do ato identifica a mudança efetivada. `CLAUDE.md:26`, `app/docs/LEIS.md:65`, `app/ponto/portas/celula.py:395` |
| **L-002, L-021, E1 opção A e L-099** | A juíza decide pela geradora nomeada dentro da vigência. Fora dela, `None` preserva o diagnóstico de cadastro. A falha técnica de concluir o ato é o defeito estrutural desta obra. `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:281`, `app/docs/PROMPTS.md:1409`, `app/docs/LEIS.md:72`, `app/docs/LEIS.md:122` |
| **Família de fase e linha do tempo** | O ato aceito fecha a vigência anterior em D−1, regenera e re-julga com trilha. A repetição de cura concluída deve dar `NO_OP`. Uma reaplicação indevida pode absorver as vigências posteriores. `app/docs/PROMPTS.md:265`, `app/docs/PROMPTS.md:272`, `app/docs/RELATO.md:5900` |
| **K9, L-092 e L-113 × DINHEIRO 2** | Preservar a guarda de célula vigente, que distingue TXT entregue e holerite publicado da pessoa, e o regime próprio do fechamento guardado. O corte de REGEN-09 tem universo e exceção nominais. `app/docs/CORTES.md:426`, `app/folha/export.py:702`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`, `app/docs/PROMPTS.md:3562` |

## 4. Contrato de entrada

- **Fonte e unidade.** Uma lista `_auto` produzida pelo censo, com uma linha por colaborador × competência e um segmento a aplicar por virada. O previsto vem de `eh_dia_trabalho` sobre as células, o realizado de `turnos_do_colab`, a hipótese de `_previsto_do_template`. Campos usados por `_curar`: `colab`, `competencia`, `virada` e `proposta_ancora`. Virada e âncora saem em ISO. A consulta da juíza recebe `date`, o POST mantém o formato da porta. `app/ponto/management/commands/censo_fase_12x36.py:98`, `:174`, `:203`, `:213`, `:224`, `:371`, `:402`, `:417`, `:423`.
- **Universo, escala e exclusões.** Seleção com no mínimo seis plantões, paridade do cadastro abaixo de 90% e proposta de pelo menos 90%. Janelas reabertas ficam fora da cura. Linha sem virada fica fora da execução. O teto conta colaboradores, os segmentos entram por virada crescente e a execução exige autor ativo capaz de assinar. `app/ponto/management/commands/censo_fase_12x36.py:254`, `:339`, `:367`, `:371`, `:402`.
- **Entrada do escritor.** Vínculo alvo, intervalo inclusivo `[virada, hoje]`, autor, motivo, `barrados`, `julgados` e `hoje` da borda, com `estender_horizonte=False`. A porta conta células alteradas. Zero pode significar igualdade, falta de vigência declarada ou dias excluídos pelas guardas. O suplemento futuro tem recorte próprio. `app/colaboradores/services/vinculo.py:190`, `:321`, `:331`, `:341`, `app/ponto/portas/celula.py:137`, `:163`, `:178`, `:309`, `:322`, `:421`, `app/ponto/services/cadastro_futuro.py:22`.
- **Prova do estado.** Comparar vigências e células campo a campo, inclusive geradora, DNA e carimbos. Confirmar a virada pela função real `escala_vigente`. O JSON de reversão é gravado antes da execução e do `NO_OP`, fora do `atomic` do executor. A colisão de nome por minuto já tem item próprio. `app/escala/tests/test_cura_de_fase_virada_data.py:134`, `:145`, `app/ponto/management/commands/censo_fase_12x36.py:380`, `:397`, `app/colaboradores/services/vinculo.py:170`, `app/docs/BACKLOG.md:2839`.

## 5. Matriz de transições e REDs

A decisão técnica proposta para a falha nova é usar o `atomic` externo existente para desfazer o segmento quando a regeneração necessária falhar. O comando deve tornar a falha observável. Se o ato foi desfeito, a próxima tentativa é uma aplicação efetiva. O `NO_OP` é devido na primeira repetição **depois que a cura se completou**. O suplemento futuro já tem um teste de contrato de propagação e rollback com dublê. `app/colaboradores/services/vinculo.py:170`, `:318`, `:336`, `app/ponto/management/commands/censo_fase_12x36.py:418`, `app/ponto/tests/test_cadastro_futuro_c3.py:118`, `.claude/skills/paradas-e-avais/SKILL.md:35`.

| Caso | RED e asserção de aceite |
|---|---|
| **R1. Falha antes de reescrever o passado** | Começar com célula `gerada` do vínculo velho e injetar exceção na regeneração retroativa do executor, depois de ele gravar a nova vigência. Exigir falha observável, sem recibo de cura, e igualdade do estado de negócio anterior para vínculos, células e trilhas de sucesso. O retorno normal após só registrar o erro deve derrubar o RED. `app/colaboradores/services/vinculo.py:170`, `:288`, `:331`, `:334`, `app/ponto/management/commands/censo_fase_12x36.py:425` |
| **R2. Falha depois de começar a regeneração** | Injetar falha após uma escrita real de célula e antes de concluir o ato. Conferir rollback do vínculo, da célula, dos três carimbos e dos efeitos transacionais do segmento. Usar banco no RED para provar a fronteira entre o `atomic` interno da reescrita e o externo do vínculo. `app/ponto/portas/celula.py:250`, `:330`, `:395`, `:417`, `app/colaboradores/services/vinculo.py:170` |
| **R3. Mesma lista depois de rollback** | Retirar a injeção. A tentativa seguinte deve aplicar pela porta, a célula deve nomear o vínculo certo e a juíza deve devolver início e âncora esperados. Repetir a lista mais uma vez e exigir `NO_OP`, zero nova entrada no executor e snapshots iguais. O R2 existente já cobre a parte íntegra. `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/escala/tests/test_cura_de_fase_virada_data.py:121`, `:134`, `:145` |
| **R4. Estado parcial legado** | Montar vínculo da proposta já gravado, célula ainda apontando para o vencido e uma vigência posterior válida. Pré-condição pela função real: juíza retorna `None`. Exigir que a repetição preserve cada vigência e explicite a pendência se a célula continuar divergente. Onde houver correção demonstrada e admissível, ela passa pela porta canônica da célula, com seu próprio registro de ato. Um `NO_OP` com `None` ou uma nova absorção derruba o RED. `app/escala/alimentacao.py:291`, `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/colaboradores/services/vinculo.py:119`, `:254`, `:791`, `app/ponto/portas/celula.py:137` |
| **R5. Duas viradas e falha na primeira** | Fixar D1 e D2 do mesmo colaborador, mais uma linha independente. Fazer D1 falhar e repetir a lista. Exigir que a retomada de D1 preserve qualquer D2 já confirmada, com a saída indicando o que ficou pendente. Verificar separadamente a linha independente. A ordem atual é crescente e o laço segue depois de imprimir `RECUSADO`. `app/ponto/management/commands/censo_fase_12x36.py:339`, `:400`, `:425`, `app/colaboradores/services/vinculo.py:254`, `app/docs/PROMPTS.md:272` |
| **R6. Lavra barra a virada** | Cobrir TXT entregue e holerite publicado por pessoa. Exigir célula e gravado protegido intactos, com dia e autoridade do barrado visíveis na saída. A CLI recorta a mensagem atual em 120 caracteres. Peça a guarda real na fixture e confira a razão completa para o dia alvo. `app/folha/export.py:702`, `app/ponto/portas/celula.py:309`, `:421`, `app/colaboradores/services/vinculo.py:344`, `app/ponto/management/commands/censo_fase_12x36.py:428` |
| **R7. Edição humana, recusa de vigência e zero legítimo** | Três fixtures. Célula `editada` conserva seus campos. Vínculo sem vigência declarada devolve recusa motivada. Célula gerada já igual pode produzir zero alterações com leitura coerente da juíza. Um teste que trate todos os zeros como cura ou todos como exceção deve falhar. `app/ponto/portas/celula.py:140`, `:178`, `:317`, `:322`, `:427`, `app/escala/alimentacao.py:281` |
| **R8. Controles da juíza e da trilha** | Preservar R3/R4/R5 existentes para início, âncora e inativo que a juíza aceita. Em correção efetiva, verificar autor, motivo, antes/depois e carimbos no ato. A captura de falha de trilha e as capturas de re-julgamento e agendamento são sítios distintos da exceção em `executar_vinculo`. `app/escala/tests/test_cura_de_fase_virada_data.py:155`, `:175`, `:196`, `CLAUDE.md:26`, `app/ponto/portas/celula.py:330`, `:395`, `:413`, `:500`, `:516`, `app/colaboradores/services/vinculo.py:334` |

O RED principal deve falhar pela asserção esperada na base e voltar a falhar com o mutante que restaura a captura e a continuação. Em R1, usar criação de vínculo para que os dois sinais de `post_save` não façam uma segunda regeneração do passado. A matriz é de aceite para construção. Execução dos REDs com banco [nao verificado]. `app/docs/PROMPTS.md:3224`, `app/docs/PROMPTS.md:3225`, `app/escala/signals.py:54`, `app/escala/signals.py:111`.

## 6. Padrão nomeado

`padrao=celula soberana` é o alias registrado de **Single Source of Truth / Aggregate Root**. O vínculo explica qual cadastro deveria reger o dia. A porta efetiva a correção na célula e a juíza confirma o que o leitor pode afirmar. O P13 e a L-007 mantêm essa escrita na mesma casa. `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:144`, `CLAUDE.md:126`, `app/escala/alimentacao.py:240`.

## 7. Arquivos candidatos × obras em voo

O recorte de construção indicado é `app/colaboradores/services/vinculo.py` para a falha, `app/ponto/management/commands/censo_fase_12x36.py` para a saída e a reentrada, e `app/escala/tests/test_cura_de_fase_virada_data.py` para a prova. `app/escala/signals.py` entra na revisão do caso de vínculo existente. A alteração desses arquivos é uma indicação de sítio, sujeita ao RED e à conferência dos diffs em voo. `app/colaboradores/services/vinculo.py:318`, `app/ponto/management/commands/censo_fase_12x36.py:417`, `app/escala/tests/test_cura_de_fase_virada_data.py:121`, `app/escala/signals.py:54`, `app/escala/signals.py:111`, `app/docs/PROMPTS.md:3575`.

| Voo | Arquivos reservados e cruzamento |
|---|---|
| **E4B** | `app/chamados/models.py`, `app/ponto/portas/celula.py`, `app/escala/services/cadastro_tipo.py`, `app/ponto/services/fechamento.py`. A cura chama a porta de célula. Se o RED exigir editar o escritor compartilhado, entra em série. O recálculo da regeneração já tem encaminhamento próprio na E4B. `app/docs/RELATO.md:5`, `:414`, `:415`, `:417`, `app/docs/PROMPTS.md:3575` |
| **REG** | `app/ponto/portas/regen_exportada.py` e `app/ponto/services/fechamento.py` no previsto da 09. O recorte da cura usa a regeneração 

[truncado em 20000 de 23408 caracteres]

## 06/12 13:00 · sessao 3734360e2e70 · NASCE-EM-ENTREGUE · leitura · origem=Code

RESUMO: achado | proximo: rodar sonda de leitura em juliani | onde: app/docs/BACKLOG.md:2836
leis lidas: L-050/O44 (`app/docs/LEIS.md:91`, `app/docs/RELATO.md:8953`), L-092 (`app/docs/LEIS.md:125`), L-113 × DINHEIRO 2 (`app/docs/LEIS.md:155–156`), F1C4-3-EMISSORES (`app/docs/PROMPTS.md:1719`), RESPOSTAS-1711-1750 item 1 (`app/docs/PROMPTS.md:2489`, `app/docs/RELATO.md:5942`).

## Mapa curto

A ORDEM-VIVA-0612-1210 manda puxar o bloco estrutural depois das vagas nomeadas, e o RELATO registra o despacho de `vagas_c2`. A puxada específica de NASCE-EM-ENTREGUE em `vagas_c2` está [nao verificado] na árvore consultada. `app/docs/BACKLOG.md:1982` · `app/docs/RELATO.md:406`

A medição anterior encontrou **1.845 de 13.909 perguntas de fato** com o dia em competência entregue **na hora da consulta**. Eram 13.910 trilhas, com uma conversa, zero duplicadas e zero sem objeto. Das 1.845, 1.804 estavam atribuídas a `sistema:processar_cartorio`. O número ao nascer segue [nao verificado]. `app/docs/BACKLOG.md:2836` · `app/docs/RELATO.md:5923`

## Censo de escritores e leitores

| Superfície | Escritores e leitores |
|---|---|
| Nascimento e trilha | `abrir` e `abrir_conversa` convergem em `_nascer`. O reuso retorna antes da trilha. O INSERT novo emite `pergunta_emitida` via `registrar_log` → `core.observ.evento`. A tela de auditoria lê `LogAuditoria` e o selo verifica uma trilha para duas chamadas idênticas. `app/chamados/models.py:3273–3325,3509–3532` · `app/core/auditoria.py:17–26` · `app/core/observ.py:94–102,137–152` · `app/core/views.py:709–737` · `app/chamados/tests/test_porta_pergunta_identidade.py:162–176` |
| Entradas da porta | Quatro chamadas diretas de fato, duas em `disputa_emissao` e duas em `declaracao_texto`. Três de conversa, duas em `disputa_emissao` e uma em `acoes_disputa`. `app/chamados/services/disputa_emissao.py:448,453,851,1385` · `app/chamados/services/declaracao_texto.py:404,702` · `app/chamados/services/acoes_disputa.py:272` |
| Emissores a montante | Cartório, vigia de hora e consumidor de eventos chegam à fábrica da célula. Há também entradas pelas APIs de batida, triagem e foto retroativa. `reconciliar_chamados` aparece como ator na medida anterior e o comando na revisão consultada é um vigia de leitura. `app/ponto/management/commands/processar_cartorio.py:65` · `app/ponto/services/cartorio.py:1104,2173` · `app/ponto/services/vigia_de_hora.py:183–186` · `app/chamados/reconciliador.py:1545` · `app/chamados/services/fabrica_da_celula.py:288–301` · `app/api/views.py:775` · `app/api/views_core.py:767` · `app/ponto/services/triagem_batida.py:734` · `app/ponto/management/commands/marcar_foto_ausente_retro.py:96` · `app/docs/RELATO.md:5923` · `app/chamados/management/commands/reconciliar_chamados.py:16–29` |
| Destino e consumo | A fábrica emite a pergunta ou escreve a Pauta DP pela porta de Pautas. `motivos_que_o_evento_deixou` lê o mesmo predicado e a mesma deduplicação. O contador de fio mudo ainda lê os motivos antes do desvio, divergência já registrada. O app e a tarefa do dia leem a vida da pergunta pelo C6. `app/chamados/services/fabrica_da_celula.py:210–245,251–285` · `app/chamados/management/commands/disparar_perguntas_competencia.py:110–119,181–189` · `app/docs/BACKLOG.md:2678` · `app/chamados/services/pergunta_no_app.py:45–79` · `app/chamados/services/tarefa_do_dia.py:671–688` |
| Exportação e guarda | A exportação web e a regeração usam `ExportacaoDominio.registrar`. A regeração invalida o anterior com trilha, preservando o registro. K6 lê a versão vigente por empresa e competência. A guarda de fechamento exige linha cadastrada e exportação vigente da mesma empresa. `app/folha/views.py:254–270` · `app/folha/management/commands/regerar_txt_dominio.py:121–129` · `app/folha/models.py:143–188` · `app/folha/export.py:661–699` · `app/ponto/services/fechamento.py:1826–1838` |

## Destino e decisão de fila

**DECIDIDO PELA LEI L-050/O44 e F1C4-3-EMISSORES.** `limbo_vai_a_pauta` manda **limbo com motivo e competência entregue** para a **Pauta DP**, com dia e motivo, antes de emitir pergunta ao colaborador. Dia de trabalho confirmado segue podendo perguntar. A L-113 permite que chamado nasça em competência já paga, e RESPOSTAS-1711-1750 põe a inserção da pergunta fora da cerca B2. `app/docs/RELATO.md:8953,5942` · `app/chamados/services/fabrica_da_celula.py:210–231,268–285` · `app/docs/LEIS.md:155`

A **L-092** dá destino à diferença do gravado protegido, com os dois números na Pauta DP. A **L-113 × DINHEIRO 2** limita essa proteção às competências com linha de guarda. Fora dela, vale o recálculo genérico, com preservação do TXT anterior, DIFF antes de ato de frota e aviso ao DP se os números mudarem. A fórmula **“exportada = Pauta DP”** se aplica ao limbo entregue e aos casos expressamente encaminhados, como o sinal C13. `app/docs/LEIS.md:125,155–156` · `app/chamados/services/fabrica_da_celula.py:210–231` · `app/ponto/services/par_relampago_na_lista.py:24–26`

**Perguntas de lei para esta volta: 0.** Pelo aval, `com_guarda + exportada_sem_guarda > 0` põe a investigação em **fila própria, fora da cerca**. A soma mede nascimentos em competência entregue. Para identificar quais eram limbo, seria preciso comprovar `trabalha=None` no ato, valor que a trilha de emissão não carimba. `app/docs/BACKLOG.md:2836` · `app/docs/PROMPTS.md:2489` · `app/chamados/models.py:3524–3528` · `app/chamados/services/fabrica_da_celula.py:223–231`

## Contrato de entrada

- **Fonte** — `LogAuditoria` com `acao='pergunta_emitida'` e `modelo='PerguntaDisputa'`. `criado_em` é o instante e `dia=` da descrição é o dia registrado na emissão. O dia da pergunta pode ser rechaveado depois. A competência é o mês e ano do fim de `janela_atual(dia, empresa)`. `app/core/models.py:295–307` · `app/chamados/models.py:3431–3459,3524–3528` · `app/chamados/services/vigia_fio.py:839–861`
- **Unidade** — Uma pergunta de fato por `objeto_id`, pela primeira trilha em ordem `(criado_em, pk)`. O emissor é o comando em `ator` ou o grupo `usuarios` quando há autoria humana. A ausência de autoria fica em `sem_atribuicao`. `app/chamados/models.py:2916–2924,3509–3532` · `app/core/observ.py:22–32,112–127`
- **Universo** — Tenant `juliani`, 30 dias em `[fim − 30 dias, fim)`, por horário da trilha. Para cada tripla `(empresa, mês, ano)`, a sonda escolhe o último TXT com `gerado_em < criado_em`, desempata por maior `pk` e **depois** testa a invalidação. Pelo literal “não invalidada antes”, igualdade em `invalidada_em` entra. Uma versão anterior substituída continua fora. `bin/sombra.sh:502–505` · `app/docs/BACKLOG.md:2836` · `app/folha/models.py:75–102,120–137,192–200` · `app/folha/export.py:669–699`
- **Exclusões e limites** — Conversas, duplicatas, alvos ausentes e casos sem dia ou identidade recuperável saem em contagens de controle. A trilha é parcial. A sonda usa **empresa e corte do cadastro disponível**, pois a emissão não os fotografa e ambos podem mudar. A classe `com_guarda` cruza a exportação histórica com a **linha da guarda nesta revisão**, que lista 09/2026. Sem TXT vigente no instante, a classe é `aberta`, mesmo quando a chave consta na guarda. `app/chamados/models.py:2916–2924,3524–3531` · `app/core/observ.py:128–152` · `app/colaboradores/views.py:545–549,1389–1390,1462–1484` · `app/ponto/services/par_relampago_na_lista.py:68–77` · `app/ponto/services/fechamento.py:38–52,1826–1838`

## Texto da sonda

Corpo para o Django shell já aberto no schema `juliani` com conexão de leitura. A saída padrão é a matriz CSV por emissor e classe. As exclusões vão para `stderr` em contagens agregadas. Ambos os fluxos omitem nomes, CPF e identificadores individuais. Execução no tenant e resultado histórico [nao verificado]. `bin/sombra.sh:502–505` · `bin/sonda_leitura.sh:223–240` · `app/core/observ.py:112–127`

```python
import csv
import re
import sys
from bisect import bisect_left
from collections import Counter, defaultdict
from datetime import date, timedelta
from operator import itemgetter
from types import SimpleNamespace

from django.db import connection
from django.db.models import OuterRef, Subquery
from django.utils import timezone

from chamados.models import PerguntaDisputa
from core.models import LogAuditoria
from folha.models import ExportacaoDominio
from ponto.janelas import janela_atual
from ponto.services.fechamento import GUARDA_COMPETENCIA

if connection.schema_name != "juliani":
    raise SystemExit("Abra o shell no schema juliani.")

fim = timezone.now()
inicio = fim - timedelta(days=30)
origem = LogAuditoria.objects.filter(acao="pergunta_emitida", modelo="PerguntaDisputa")
janela = origem.filter(criado_em__gte=inicio, criado_em__lt=fim)
primeiro_log = origem.filter(objeto_id=OuterRef("objeto_id")).order_by("criado_em", "pk")
logs = janela.annotate(primeiro_pk=Subquery(primeiro_log.values("pk")[:1]))
perguntas = {
    pk: (conversa, colab, empresa, corte)
    for pk, conversa, colab, empresa, corte in PerguntaDisputa.objects.filter(
        pk__in=janela.order_by().values("objeto_id")
    ).values_list(
        "pk", "conversa", "colaborador_id", "colaborador__empresa_id",
        "colaborador__empresa__dia_inicio_competencia",
    )
}

formato = re.compile(r"^HX-LOG-EMISSAO: colab=([0-9]+) motivo=.+? dia=(\d{4}-\d{2}-\d{2}) disputa=")
comando = re.compile(r"sistema:[a-z][a-z0-9_]*")
exclusoes = Counter()
chaves = set()
nascimentos = []
linhas = logs.order_by().values_list(
    "pk", "primeiro_pk", "objeto_id", "criado_em", "descricao", "ator", "usuario_id"
)

for pk, primeiro_pk, alvo, instante, descricao, ator, usuario in linhas.iterator(chunk_size=2000):
    if alvo is None:
        exclusoes["sem_objeto_id"] += 1
        continue
    if pk != primeiro_pk:
        exclusoes["trilha_duplicada"] += 1
        continue
    if alvo not in perguntas:
        exclusoes["alvo_ausente"] += 1
        continue
    conversa, colab, empresa, corte = perguntas[alvo]
    if conversa:
        exclusoes["conversa"] += 1
        continue
    marca = formato.match(descricao)
    if marca is None:
        exclusoes["sem_dia_de_emissao"] += 1
        continue
    try:
        dia = date.fromisoformat(marca[2])
    except ValueError:
        exclusoes["sem_dia_de_emissao"] += 1
        continue
    if colab != int(marca[1]) or empresa is None:
        exclusoes["sem_empresa_confirmavel"] += 1
        continue

    fim_comp = janela_atual(dia, SimpleNamespace(dia_inicio_competencia=corte))[1]
    chave = (empresa, fim_comp.month, fim_comp.year)
    emissor = "usuarios" if usuario is not None else "sem_atribuicao"
    if ator:
        emissor = ator if comando.fullmatch(ator) else "ator_fora_do_formato"
    chaves.add(chave)
    nascimentos.append((emissor, chave, instante))

historico = defaultdict(list)
exportacoes = ExportacaoDominio.objects.filter(
    empresa_id__in={empresa for empresa, mes, ano in chaves},
    mes__in={mes for empresa, mes, ano in chaves},
    ano__in={ano for empresa, mes, ano in chaves},
    gerado_em__lt=fim,
).order_by("gerado_em", "pk").values_list(
    "empresa_id", "mes", "ano", "gerado_em", "invalidada_em",
)
for empresa, mes, ano, gerado, invalidada in exportacoes.iterator(chunk_size=2000):
    if (empresa, mes, ano) in chaves:
        historico[empresa, mes, ano].append((gerado, invalidada))

classes = ("com_guarda", "exportada_sem_guarda", "aberta")
contagens = defaultdict(Counter)
for emissor, chave, instante in nascimentos:
    versoes = historico[chave]
    indice = bisect_left(versoes, instante, key=itemgetter(0)) - 1
    vigente = indice >= 0 and (versoes[indice][1] is None or versoes[indice][1] >= instante)
    classe = "aberta"
    if vigente:
        classe = "com_guarda" if chave[1:] in GUARDA_COMPETENCIA else "exportada_sem_guarda"
    contagens[emissor][classe] += 1

saida = csv.writer(sys.stdout)
saida.writerow(("emissor", *classes))
for emissor, contagem in sorted(contagens.items()):
    saida.writerow((emissor, *(contagem[classe] for classe in classes)))
print("trilhas_excluidas", dict(sorted(exclusoes.items())), file=sys.stderr)
```

## 06/12 12:59 · sessao ceb51f914cf0 · - · - · origem=Ronald (tmux)

- A falha está no ato composto. `_curar` usa `escala_vigente` sobre a data da virada e exige início e âncora iguais para declarar `NO_OP`. O carregador consulta a geradora nomeada na célula, e a juíza devolve `None` se essa vigência terminou antes da virada. A linha reentra no executor mesmo quando o juiz de cadastro devolve `acao='no_op'`. [censo_fase_12x36.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/ponto/management/commands/censo_fase_12x36.py:417), [servico_jornada.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/escala/servico_jornada.py:46), [alimentacao.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/escala/alimentacao.py:281), [vinculo.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/colaboradores/services/vinculo.py:119).
- A exceção de reescrita passada é engolida dentro do `atomic` externo. A guarda do futuro deixa a falha subir no mesmo `atomic`. Nos REDs, a falha técnica precisa aparecer na saída e preservar o estado inicial da unidade em falha. A primeira reaplicação que completa o ato é uma aplicação efetiva, e a próxima passagem da mesma linha é `NO_OP`. O aval exige cadastro, regeneração e rejulgamento, e o selo anterior só prova a repetição quando a célula já nomeia o vínculo correto. [vinculo.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/colaboradores/services/vinculo.py:170), [vinculo.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/colaboradores/services/vinculo.py:318), [PROMPTS.md](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/docs/PROMPTS.md:265), [test_cura_de_fase_virada_data.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/escala/tests/test_cura_de_fase_virada_data.py:121).
- O censo de 16 chamadas diretas à regeneração e das quatro entradas do executor foi enviado à raiz com nomes e sítios. A leitura de fase tem dois consumidores imediatos do `None`: a montagem omite o dia, podendo omitir a linha inteira, e o executor da cura volta à porta. A geração diária também pula `None` e não resolve o defeito por varredura. [censo_fase_12x36.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/ponto/management/commands/censo_fase_12x36.py:157), [censo_fase_12x36.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/ponto/management/commands/censo_fase_12x36.py:417), [gerar_celulas.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/ponto/management/commands/gerar_celulas.py:319).
- A auditoria exige distinguir a trilha de banco do arquivo externo de reversão, escrito antes da tentativa. A guarda de lavra é um caso legal separado da exceção técnica, com prova histórica de células barradas pela porta ordinária e corrigidas pela porta própria. [censo_fase_12x36.py](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/ponto/management/commands/censo_fase_12x36.py:380), [RELATO-ARQUIVO.md](/home/ronald/codex_ws/50ee59a6c44a941dc9e0d4912aa0c66721ae4539/app/docs/RELATO-ARQUIVO.md:20776).

## 06/12 12:58 · sessao 032e2be761ae · - · - · origem=Ronald (tmux)

- **Escritor único da trilha.** `PerguntaDisputa.abrir` e `abrir_conversa` convergem em `_nascer`. A inserção real escreve `pergunta_emitida` com `objeto_id=p.pk`, `colab`, `motivo`, `dia`, `disputa` e `celula`. Reuso retorna antes do log. A auditoria usa `criado_em`, `ator` para comandos e `usuario_id` para autoria humana. A falha de auditoria pode deixar uma pergunta sem trilha. `app/chamados/models.py:3273,3291,3303,3322,3509,3517–3531`; `app/core/models.py:295–307`; `app/core/observ.py:22–32,94–102,112–127,137–152`.
- **Entradas diretas confirmadas via AST.** Quatro de fato, duas de geração e repasse e duas de declaração. Três de conversa, pela geração, âncora ausente e reabertura do admin. `app/chamados/services/disputa_emissao.py:448,453,851,1385`; `app/chamados/services/declaracao_texto.py:404,702`; `app/chamados/services/acoes_disputa.py:272`.
- **Emissores a montante.** `processar_cartorio` e `vigia_de_hora` passam pelo cartório e pela fábrica, e o consumidor de eventos também chama a fábrica. Entram ainda a triagem da batida, a foto retroativa, as APIs e o repasse de chamados órfãos. O ator histórico `reconciliar_chamados` consta no relato, enquanto o comando na árvore é vigia de leitura. `app/ponto/management/commands/processar_cartorio.py:65`; `app/ponto/services/vigia_de_hora.py:183–186`; `app/ponto/services/cartorio.py:1104,2173`; `app/chamados/reconciliador.py:1545`; `app/chamados/services/fabrica_da_celula.py:160–174,288–301`; `app/ponto/services/triagem_batida.py:734`; `app/ponto/management/commands/marcar_foto_ausente_retro.py:96`; `app/api/views.py:775`; `app/api/views_core.py:767`; `app/chamados/services/disputa_emissao.py:1041,1167,1227,1258`; `app/docs/RELATO.md:5923`; `app/chamados/management/commands/reconciliar_chamados.py:16–29`.
- **Leitores.** Tela de auditoria filtra a trilha. Selo testa um log para duas chamadas idênticas. Fábrica e vigia leem fato, deduplicação e Pauta. C6, projeção do aplicativo e tarefa do dia leem o estado das perguntas. `app/core/views.py:709–737`; `app/chamados/tests/test_porta_pergunta_identidade.py:162–176`; `app/chamados/services/fabrica_da_celula.py:145–154,234–245,251–265`; `app/chamados/juizes.py:961,1669`; `app/chamados/services/pergunta_no_app.py:45–79`; `app/chamados/services/tarefa_do_dia.py:676–688`.
- **Contrato temporal.** Use o `dia` gravado na descrição, pois a pergunta pode ser rechaveada. Associe a janela pelo corte da empresa. Leia a exportação mais recente anterior a `criado_em`, com desempate por `pk`, e só então teste a invalidação. Filtrar a invalidação primeiro pode ressuscitar TXT substituído implicitamente. O cadastro atual é aproximação para empresa e corte alteráveis, e a trilha não carimba `trabalha`. `app/chamados/models.py:3431–3455,3526–3528`; `app/chamados/services/vigia_fio.py:839–861`; `app/folha/export.py:661–696`; `app/folha/models.py:192–225`; `app/colaboradores/views.py:521–549,1462–1483`.
- **Destino já decidido.** Limbo vai à Pauta DP e dia de trabalho segue cobrando pela L-050/O44. A inserção foi explicitamente deixada fora da cerca. L-092 e L-113 governam efeitos no gravado e no TXT, com precedência da L-113 fora da guarda. Contagem positiva nas duas classes exportadas aciona a obra de fila pelo registro, e a sonda ainda não mede quais eram limbo. `app/docs/RELATO.md:5942,8953`; `app/chamados/services/fabrica_da_celula.py:210–245`; `app/docs/LEIS.md:91,125,155–156`; `app/docs/BACKLOG.md:2836`.

## 06/12 12:58 · sessao 73918d78e07c · - · - · origem=Ronald (tmux)

**Fila e escopo.** A obra está registrada em `app/docs/BACKLOG.md:2838`. A ORDEM-VIVA-0612-1210 está no marcador e manda serializar arquivo em comum (`app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:1982`, `app/docs/PROMPTS.md:3575`). O lançamento de `vagas_c2` consta em `app/docs/RELATO.md:406`. A colheita nominal da CURA e os diffs atuais das worktrees ficaram [nao verificado]. O formato da primeira linha consta em `.claude/skills/codex-e-agentes/SKILL.md:59`, o conteúdo do dossiê em `.claude/skills/fila-e-dossie/SKILL.md:32-34` e o campo de leis em `app/docs/PROMPTS.md:3454`.

**Cruzamentos.** A origem da falha é `app/colaboradores/services/vinculo.py:318-335` e a reentrada está em `app/ponto/management/commands/censo_fase_12x36.py:417-433`. O recorte de prova tem o teste existente `app/escala/tests/test_cura_de_fase_virada_data.py:121-153`. Se a cura alterar `app/ponto/portas/celula.py`, entra em série com E4B, que também ocupa `cadastro_tipo.py`, `fechamento.py` e `chamados/models.py` (`app/docs/RELATO.md:415-417`). REG reserva `fechamento.py` e `regen_exportada.py` (`app/docs/PROMPTS.md:3562`, `app/docs/BACKLOG.md:1519`, `app/docs/RELATO.md:403`). EXP ocupa `ponto/turnos.py`, `ponto/selecao_periodo.py`, `core/views.py` e `ponto/views.py` (`app/docs/PROMPTS.md:3570`, `app/docs/RELATO.md:394`). BECO ocupa `cartorio.py` (`app/docs/RELATO.md:8`, `app/docs/RELATO.md:417`). O voo de INV e o cruzamento com FOLGA-TRAB estão registrados (`app/docs/RELATO.md:406`, `app/docs/RELATO.md:417`), mas o arquivo `cartorio.py` no diff de INV ficou [nao verificado].

**Uso medido.** A execução real registrada em `app/docs/RELATO.md:5818` atingiu 4 colaboradores, 76 células e 32 chamados encerrados. O cron chama só `--lavrar` (`app/config/crons.py:638`). Executei também o juiz puro do código atual, extraído em memória, com seis entradas sintéticas. Geradora vencida ou ausente da carga deu `None`. Geradora nova deu o novo vínculo. Ausência de célula ou de carimbo permitiu o fallback. Geradora inativa com vigência na data respondeu por ela (`app/escala/alimentacao.py:240-298`). A frequência atual de falhas em produção ficou [nao verificado].

**REDs adversariais.** A ação declarada `no_op` no julgamento continua fazendo escritas no executor quando atravessa essa borda. Provar que a repetição legada com célula velha e vigência posterior preserva os vínculos campo a campo e não leva a uma nova absorção (`app/colaboradores/services/vinculo.py:119-125`, `app/colaboradores/services/vinculo.py:197-258`, `app/colaboradores/services/vinculo.py:260-301`). A execução ordena segmentos por data e, após `RECUSADO`, segue. Provar com duas viradas do mesmo colaborador que uma falha da primeira nunca leva a desfazer a segunda em nova passagem (`app/ponto/management/commands/censo_fase_12x36.py:400-433`, `app/docs/PROMPTS.md:265`, `app/docs/PROMPTS.md:272`). O executor já tem `atomic` externo. Existe prova de rollback na falha do futuro, e falta o RED equivalente do passado (`app/colaboradores/services/vinculo.py:170-175`, `app/colaboradores/services/vinculo.py:318-343`, `app/ponto/tests/test_cadastro_futuro_c3.py:104-126`). Guardas de célula humana e dia lavrado merecem controles próprios. O barrado retorna intervalo e autoridade e a CLI trunca a mensagem em 120 caracteres (`app/ponto/portas/celula.py:140-154`, `app/ponto/portas/celula.py:309-336`, `app/ponto/portas/celula.py:421-426`, `app/colaboradores/services/vinculo.py:344-345`, `app/ponto/management/commands/censo_fase_12x36.py:428-430`).

**Leis e padrão.** `celula soberana` é o alias registrado mais aderente (`app/docs/GLOSSARIO.md:11`). A exceção formal, a autoridade do DNA e P13 constam em `CLAUDE.md:125-132`. A exigência de autor, antes/depois e motivo está em `CLAUDE.md:26-28`. `FAMILIA-FASE-12x36` já determina escritor, regeneração, re-julgamento, trilha, reversão e repetir = `no_op` (`app/docs/PROMPTS.md:265`). A atomicidade e a retomada do mesmo ato são decisões técnicas sustentadas por essas leis. O filtro para perguntas de lei está em `CLAUDE.md:174-184`.

## 06/12 12:57 · sessao 3cc4b89110ed · - · - · origem=Ronald (tmux)

A reconstrução temporal do K6 usa a exportação da mesma `(empresa_id, mes, ano)` mais recente entre as que têm `gerado_em < LogAuditoria.criado_em`, com desempate pelo maior `pk`. Verifique `invalidada_em` somente depois de escolher essa versão, para preservar a regra que impede uma versão anterior de voltar a valer. Pelo literal “não invalidada antes”, `invalidada_em == criado_em` entra. `app/folha/models.py:75–102`, `app/folha/models.py:120–137`, `app/folha/models.py:192–200`, `app/folha/export.py:662–699`.

A competência vem do mês e ano do fim de `janela_atual(dia, empresa)`. O dia registrado no nascimento aparece na descrição da trilha, e o `data_evento` atual pode ter sido rechaveado. Exclua conversas pela flag, pois elas também podem carregar dia. `app/ponto/janelas.py:48–75`, `app/chamados/models.py:3442–3459`, `app/chamados/models.py:3514–3532`, `app/chamados/models.py:2916–2924`, `app/chamados/services/fio.py:2132–2156`.

A trilha não captura a empresa nem seu dia de corte. Empresa do colaborador e corte podem mudar no cadastro. `HistoricoVinculo` guarda posto e datas, sem capturar esses dois valores. A sonda pode reconstruir o estado da exportação no instante da trilha sob o cadastro disponível, com essa ressalva explícita. `app/chamados/models.py:3524–3528`, `app/colaboradores/models.py:46`, `app/colaboradores/models.py:321`, `app/colaboradores/models.py:548–584`, `app/colaboradores/views.py:545–549`, `app/colaboradores/views.py:1461–1484`.

A classe guardada exige exportação da mesma empresa e linha em `GUARDA_COMPETENCIA`. A revisão lista somente 09/2026, com indicação de início em 23/10; a antiga linha de 10/2026 saiu e, segundo o código, nunca agiu. `app/ponto/services/fechamento.py:27–52`, `app/ponto/services/fechamento.py:1826–1838`.

A exportação web registra cada nova geração. O apply de regeração usa o mesmo escritor e invalida a versão anterior e seus dados de substituição, preservando a evidência. `app/folha/views.py:254–270`, `app/folha/models.py:143–188`, `app/folha/management/commands/regerar_txt_dominio.py:121–129`.

O padrão de shell `tenant_command shell --schema=juliani` aceita texto por stdin. O wrapper `bin/sonda_leitura.sh` em si regrava arquivo de credenciais, provisiona role, cria temporário e anexa log. Para a entrega textual sem arquivos, use o shell no schema já provisionado com uma conexão de leitura. `bin/sombra.sh:502–505`, `bin/sonda_leitura.sh:115–143`, `bin/sonda_leitura.sh:215–218`, `bin/sonda_leitura.sh:235–250`.

## 06/12 12:57 · sessao 5045c488657d · - · - · origem=Ronald (tmux)

O aval RESPOSTAS-1711-1750 item 1 já fixa a decisão operacional. Medida histórica positiva entra em fila própria, fora da cerca. A medição anterior documenta 1.845 de 13.909 por estado atual. A ordem vigente e o lançamento de `vagas_c2` estão documentados. A puxada específica fornecida pelo usuário está [nao verificado] no recorte. `app/docs/BACKLOG.md:2836`, `app/docs/PROMPTS.md:2489`, `app/docs/PROMPTS.md:3575`, `app/docs/RELATO.md:406`, `app/docs/RELATO.md:5923`.

**Zero perguntas de lei.** A L-113 permite nascer em competência paga. Para a classe específica, o aval F1C4-3-EMISSORES interpretado pela L-050/O44 dá ao limbo com motivo e competência entregue o destino Pauta DP, com dia e motivo. Dia de trabalho confirmado continua a perguntar. A L-092 regula a diferença no gravado, e a consolidação L-113 × DINHEIRO 2 aplica a proteção do gravado às exportadas com guarda. Fora da guarda, exportada recalcula pela via genérica, conserva o TXT anterior e avisa o DP com os dois números quando houver alteração. A fórmula “exportada = Pauta DP” também é expressa para o sinal C13. `app/docs/LEIS.md:91`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`, `app/docs/PROMPTS.md:1719`, `app/docs/RELATO.md:8953`, `app/chamados/services/fabrica_da_celula.py:210`, `app/chamados/services/fabrica_da_celula.py:223`, `app/ponto/services/par_relampago_na_lista.py:24`, `CLAUDE.md:174`.

O escritor é `perguntar_pela_celula`, inclusive pelo lote C20. A Pauta sai pela porta `pautas.services.escrever`. `motivos_que_o_evento_deixou` lê o mesmo predicado e dedup. O contador de fio mudo lê motivos crus, divergência já registrada. `app/chamados/services/fabrica_da_celula.py:214`, `app/chamados/services/fabrica_da_celula.py:234`, `app/chamados/services/fabrica_da_celula.py:251`, `app/chamados/services/fabrica_da_celula.py:268`, `app/chamados/services/fabrica_da_celula.py:288`, `app/chamados/management/commands/disparar_perguntas_competencia.py:110`, `app/docs/BACKLOG.md:2678`.

Na sonda, use o `dia` da descrição, pois `data_evento` pode ser rechaveada. A trilha parcial e sem retrato de empresa ou corte sustenta a ressalva de usar a empresa/corte cadastrados conforme a composição do escritor. Antes de testar invalidação, selecione o TXT mais recente estritamente anterior à trilha, com desempate por PK. Isso reproduz a escolha de K6 e evita ressuscitar TXT antigo quando o último foi revogado. Cruze apenas a classe exportada com o cadastro atual da `GUARDA_COMPETENCIA`, cuja única linha é 09/2026. `app/chamados/models.py:3521`, `app/chamados/services/fio.py:1068`, `app/core/observ.py:94`, `app/chamados/services/fabrica_da_celula.py:230`, `app/chamados/services/vigia_fio.py:839`, `app/folha/models.py:120`, `app/folha/export.py:661`, `app/folha/export.py:693`, `app/ponto/services/fechamento.py:38`.

## 06/12 12:55 · sessao 0b340c528331 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: achado 2 | proximo: Code conferir os vizinhos e certificar a suite e os RED, com revisão final do opus | onde: app/ponto/tests/test_c7_razao_sobra_sem_banco.py:148  
leis lidas: LEI-AKITA e cláusula pétrea (`CLAUDE.md:8`, `CLAUDE.md:239`), L-020, L-099, L-113, L-123, L-126 e L-128 (`app/docs/LEIS.md:71`, `:122`, `:155`, `:144`, `:147`, `:150`), RED-CERTO e cortes E4B (`app/docs/PROMPTS.md:3225`, `:3258`, `:3265`, `:3559`, `:3572`).

### Três curas da c44

- **C5 — 60 testes passaram.** Antes, faltavam `invalidar_mensal_da_frota` e `Counter`, e o extrator falhava com `ValueError: malformed node or string` ao resolver o `ContextVar`. O teste agora fornece os `ContextVar`, usa o escopo real de invalidação, extrai a medição da sobra do cartório e executa os callbacks de pós-commit em memória. `app/chamados/tests/e4_apoio.py:75` · `app/ponto/tests/test_e4b_c5_sem_banco.py:51`, `:968`, `:1206`, `:1221`.
- **Razão C15n — 11 testes passaram.** Antes, `AttributeError: 'list' object has no attribute 'order_by'` interrompia a regeneração e deixava o carimbo de novembro preenchido. O dublê agora usa a `Query` que implementa a ordenação. A asserção continua exigindo novembro e dezembro invalidados, janeiro preservado e nenhuma lavra mensal no pós-commit. `app/escala/services/cadastro_tipo.py:343` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:191` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:341`, `:381`.
- **Encerramento CDP — 8 cenários passaram em V8 com transporte simulado.** Antes, seis expiravam com `Chromium sem medição concluída` e o caso de erro com recarga devolvia `frameId=undefined, loaderId=?`. O dublê agora entrega sessão, frame, loader e contexto e verifica uma única chamada a `kill`. Os sete cenários do selo vizinho de interceptação também passaram em V8. `app/core/tests/test_smoke_feriado_encerramento.py:33`, `:83`, `:111`, `:117` · `app/core/tests/test_smoke_chromium_interceptacao.py:135`.

### Mutantes em memória

- Forçar `recalculo_no_outbox=False` deixou **um evento em vez de dois**. Antecipar a emissão à lavra entregou o carimbo anterior no primeiro evento. Remover a guarda do callback agendou um mensal paralelo. Remover os filtros de cobrança e decisão humana fez o cartório julgar, respectivamente, a folga sem cobrança e o dia já decidido. `app/ponto/portas/celula.py:367`, `:399`, `:525`, `:595` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1290`, `:1300`, `:1303`, `:1511`.
- Suprimir `dias_frota.update(_tocadas)` manteve o carimbo de novembro preenchido e derrubou a asserção da Razão. `app/ponto/portas/celula.py:505` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:381`.
- Reavaliar dentro do lote CDP devolveu `motivo=None` nos dois modos. Remover a guarda de `conclui` chamou `kill` duas vezes. Os dois mutantes derrubaram as asserções do selo. `app/core/tests/smoke_feriado_chromium.js:38`, `:125` · `app/core/tests/test_smoke_feriado_encerramento.py:83`, `:117`.

### Achados vizinhos reproduzidos

- **Razão C7.** `test_horizonte_invalida_a_impressao_v4_e_lavra_a_razao` e `test_fato_novo_rejulga_antes_do_horizonte_pela_v4` falham no import de `anexar_nota_de_lastro` pelo dublê. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:148`, `:157` · `app/ponto/services/cartorio.py:1571`.
- **Censo S4.** `test_toda_chamada_do_recalculo_esta_no_censo_declarado` acusa a chamada do consumidor do outbox fora do censo. `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:119` · `app/chamados/reconciliador.py:1648`.

A varredura Python encontrou também bloqueios de importação do Django. A rodada nativa do selo CDP parou por ausência de `node`. Suite inteira, banco, Node/Chromium reais e efeito em produção **[nao verificado]**. `app/chamados/models.py:7` · `app/ponto/services/fechamento.py:14` · `app/core/tests/test_smoke_feriado_encerramento.py:103`.

## 06/12 12:44 · sessao 732c594e2021 · ORDEM-VIVA-0612-1210 · leitura · origem=Code

RESUMO: achado 2 | proximo: NASCE-EM-ENTREGUE, CURA-DE-FASE-NO-OP-APOS-FALHA | onde: app/docs/BACKLOG.md:2836  
leis lidas: L-002, L-050, L-092, L-113 e L-117 (app/docs/LEIS.md:60, :91, :125, :155 e :138). Aval vigente em app/docs/PROMPTS.md:3575 e regra de dossiê em .claude/skills/fila-e-dossie/SKILL.md:32.

Retomei na linha seguinte a `[nome]-NA-IMPRESSAO`, última obra citada na colheita de `vagas_c1`. Usei o registro do RELATO para fixar o ponto de retomada. O `vagas_c1/r.md` original e os diffs integrais das árvores em voo ficaram [nao verificado]. (app/docs/RELATO.md:411, app/docs/BACKLOG.md:2826)

1. **`NASCE-EM-ENTREGUE`** — **censo Codex**, `travada por: nada` para a leitura. Medir a situação da competência no instante de `pergunta_emitida`, por emissor. A célula aponta a sonda anterior e o cruzamento temporal. As fontes são a trilha em `app/core/models.py:307` e os carimbos de geração e invalidação em `app/folha/models.py:80` e `app/folha/models.py:96`. O passo é uma sonda de leitura, com zero arquivos de produto a editar. O emissor em `app/chamados/models.py:3526`, em comum com a E4B, serve de referência para a trilha. (app/docs/BACKLOG.md:2836, app/docs/RELATO.md:5915, app/docs/RELATO.md:5917, app/docs/RELATO.md:411)
2. **`CURA-DE-FASE-NO-OP-APOS-FALHA`** — **dossiê Codex**, `travada por: nada` para o dossiê. É MÃO ÚNICA pelo escopo de regeneração de célula. A célula cita `alimentacao.py:269` e `vinculo.py:328`. Na cópia lida, a juíza usa a geradora em `app/escala/alimentacao.py:281` e devolve `None` por vigência incompatível em `app/escala/alimentacao.py:294`. A falha na regeneração do passado é capturada em `app/colaboradores/services/vinculo.py:334`. Esses dois caminhos são distintos dos arquivos em voo identificados. O dossiê deve fechar a lista de arquivos antes do construtor. A existência prévia de `logs/CURA-DE-FASE-NO-OP-APOS-FALHA/DOSSIE/` ficou [nao verificado]. (app/docs/BACKLOG.md:2838, CLAUDE.md:154, .claude/skills/fila-e-dossie/SKILL.md:34, app/docs/RELATO.md:392, :404, :405, :409, :414 e app/docs/PROMPTS.md:3570)

**Puladas nesta passada**

- `PRONTO-CHEGA-A-FROTA` — registro de critério de pronto, com contador no marco da [nome]. (app/docs/BACKLOG.md:2827)
- `SONDA-CHEGA-A-FROTA` — sonda de sombra em fila própria. (app/docs/BACKLOG.md:2828)
- `DECLARADO-X-GRAVADO` — esta ocorrência é o complemento de sondagem da DXG. (app/docs/BACKLOG.md:2829)
- `BATIDA-DEDUP` — sonda em fila própria. (app/docs/BACKLOG.md:2830)
- `AUDITORIA-ESPURIAS-FECHA` — complemento de leitura com item já despachado. (app/docs/BACKLOG.md:2831)
- `ORDEM-VIVA-1811-MANHA` — aval de fila anterior. (app/docs/BACKLOG.md:2832, :8)
- `RESPOSTAS-DE-LEI-1811-1010` — registro de aval e complementos em curso. (app/docs/BACKLOG.md:2833)
- `CURA-DE-FASE` — pousada. (app/docs/BACKLOG.md:2834, app/docs/RELATO.md:5880)
- `C6-PROJECAO-X-QVIVAS-ATO` — registro de desenho. Os dois leitores estão em arquivos da E4B, `app/chamados/juizes.py:1542` e `app/chamados/models.py:4004`. (app/docs/BACKLOG.md:2835, app/docs/RELATO.md:411)
- `E4C-COMBOIOS-LEITURA` — fechada. (app/docs/BACKLOG.md:2837)

Os dois nomes abertos pela passada anterior ficam `travada por: lei`: `ATELA-PERGUNTA-PROPRIA-SEM-PAR` (app/docs/RELATO.md:2) e `FERIADO-L097-HERANCA-D1` (app/docs/RELATO.md:1).

## 06/12 12:44 · sessao 9b02d8fd6ea0 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: achado 3 | proximo: Code conferir os selos vizinhos e certificar a suite e os RED | onde: app/ponto/tests/test_e4b_c5_sem_banco.py:1158  
leis lidas: LEI-AKITA e cláusula pétrea (`CLAUDE.md:8`, `CLAUDE.md:239`), L-020, L-099, L-113, L-123, L-126 e L-128 (`app/docs/LEIS.md:71`, `:122`, `:155`, `:144`, `:147`, `:150`), cortes E4B de despacho e recálculo (`app/docs/PROMPTS.md:3559`, `:3572`).

### Fusão por arquivo

- **`app/core/tests/smoke_feriado_chromium.js`**. A E4B identifica a recarga pelo documento, loader e contexto e trata a interceptação auxiliar cancelada. O main mantém o encerramento único e a captura de erros dos dois pipes, inclusive no modo sem recarga. A decisão de sucesso espera o lote inteiro para que um erro de CDP no mesmo lote prevaleça. `app/core/tests/smoke_feriado_chromium.js:38`, `:52`, `:90`, `:107`, `:129`.
- **`app/core/tests/test_medida_turno_do_par.py`**. Ficaram a renomeação para `_espelho_do_mes`, o registro de `resumo_abertos_do_periodo` e as remoções do main. A E4B acrescenta `impedimento_csf` à classificação. `app/core/tests/test_medida_turno_do_par.py:355`, `:455`, `:467`.
- **`app/escala/services/cadastro_tipo.py`**. A consulta dos vínculos ativos ganhou a ordem da E4B por `colaborador_id, pk`, que ordena a aquisição das travas. O main mantém a invalidação mensal por competência tocada e o suplemento de futuras. A chamada da frota conserva `recalculo=False`. `app/escala/services/cadastro_tipo.py:342`, `:350`, `:363`.
- **`app/ponto/portas/celula.py` — regeneração e entrega.** A E4B calcula `tem_cobranca`, adquire a trava antes da escrita e lavra a folga cobrada antes de emitir seu evento. A limpeza futura conserva a regra de DNA do main. A edição humana publica a folga no mesmo `atomic`. O pré-filtro `competencia_do_dia_entregue` fica fora da emissão, com o veto nominal decidido pelo fechamento. `app/ponto/portas/celula.py:264`, `:299`, `:367`, `:399`, `:751` · `app/ponto/services/fechamento.py:1564`.
- **`app/ponto/portas/celula.py` — lavra e mensal.** A E4B acrescenta `lavra_csf`, `VIA_HUMANA`, `recalculo_no_outbox` e `_emitir_pedido_recalculo`. O pedido usa `competencia_do_fato`, a mesma autoridade do agendamento do main e do consumidor. A fusão preserva a invalidação de frota, `pautas_dp` e os efeitos de pós-commit do main. Quando há pedido durável, o julgamento, a limpeza da futura e o callback de reavaliação deixam o mensal a cargo do outbox. `app/ponto/portas/celula.py:109`, `:463`, `:528`, `:595`, `:971`, `:1086`, `:1120`, `:1234`, `:1359` · `app/chamados/reconciliador.py:1647`.
- **`app/ponto/services/fechamento.py`**. A assinatura reúne `pedido_regen` da E4B e os parâmetros de Pauta DP do main. O pedido fornece o motivo à publicação quando a chamada não passa outro motivo. O veto ordinário conserva `evento_kw` e o veto da regen registra o pedido e seu autor com `evento(ACAO_BARRADO_GUARDA, ..., estrito=True)`. Permanecem o juiz da sobra, a publicação da Pauta DP, a restauração e a serialização do main. `app/ponto/services/fechamento.py:626`, `:715`, `:1242`, `:1521`, `:1550`, `:1564`, `:1623`, `:2123`.
- **`app/ponto/tests/test_os6_lastro_sem_banco.py`**. A extração da E4B acha a lavra pela chamada AST a `cel.lavrar_veredito` e fornece os insumos de CSF. O dublê mantém `incluir_razoes=True` do main. `app/ponto/tests/test_os6_lastro_sem_banco.py:23`, `:33`.
- **`app/ponto/tests/test_os6_turno_aberto_saida.py`**. Entraram a consulta em memória, os dublês de CSF e a extração das dependências do reconciliador da E4B. O cartório mantém `Counter` e a razão da sobra do main, e a batida mantém o dublê do agendamento mensal. `app/ponto/tests/test_os6_turno_aberto_saida.py:57`, `:265`, `:289`, `:302`, `:341`, `:393`, `:509`.

### Quem mais lê

- **E4B.** O reconciliador consome o pedido e chama o mensal. O cartório envia `cobranca_da_folga` pela porta do modelo. C42 cobre recálculo após o `atomic`, veto nominal e rollback. C5 cobre lavra antes da entrega, presença de cobrança e decisão humana. `app/chamados/reconciliador.py:1634` · `app/ponto/services/cartorio.py:2014` · `app/escala/models.py:1832` · `app/ponto/tests/test_e4b_c42_recalculo_regen.py:87`, `:99`, `:125` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1259`, `:1277`, `:1297`, `:1487`.
- **Cadastro e Razão da Sobra.** Wizard, execução do vínculo e foto de folgas chegam à regeneração. Os testes de Razão exercitam a invalidação da frota, o mensal por evento, o veto e o desconto da sobra. `app/escala/views_wizard.py:108` · `app/colaboradores/services/vinculo.py:918` · `app/escala/folgas.py:308` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:251`, `:310`, `:320` · `app/ponto/tests/test_razao_sobra_fechamento.py:115`, `:147`, `:156`.
- **OS6-BOTAO-DO-DIA e UI-RESCISAO.** O OS6 lê a retenção e os acusadores da ata. A Rescisão usa o mesmo driver Chromium sem URL de recarga e lê o saldo do fechamento gravado. `app/folha/export.py:1408`, `:1441` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:193` · `app/folha/tests/test_os6_botao_do_dia_c6.py:37` · `app/core/tests/test_smoke_clique_rescisao.py:98`, `:133` · `app/folha/services/rescisao.py:71`.
- **Smokes e medição.** Os testes de feriado, interceptação e encerramento usam o driver. O registro de medição aponta para as autoridades de espelho e impedimento de CSF. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561` · `app/core/tests/test_smoke_chromium_interceptacao.py:135` · `app/core/tests/test_smoke_feriado_encerramento.py:80` · `app/api/views.py:1313` · `app/ponto/services/espelho.py:375` · `app/ponto/supra_juiz.py:607`.

### Verificação e RED

- `py_compile` passou nos seis Python, com a escrita de bytecode interceptada. A rodada de `unittest` sem banco passou em 74 testes, incluindo OS6, Razão da Sobra no fechamento, E4B C12e e cadastro futuro. A medição em memória passou em 43 testes. `app/ponto/tests/test_os6_lastro_sem_banco.py:17` · `app/ponto/tests/test_os6_turno_aberto_saida.py:112` · `app/ponto/tests/test_razao_sobra_fechamento.py:125` · `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:20` · `app/ponto/tests/test_cadastro_futuro_c5.py:42` · `app/core/tests/test_medida_turno_do_par.py:39`.
- **Mutantes observados em memória.** Forçar `recalculo_no_outbox=False` deixou a entrega com um evento em vez de dois no C5, com o dublê adaptado só em memória. Retirar a supressão no callback ou no save fez o mensal paralelo voltar a ser agendado. Trocar `estrito=True` por `False` engoliu a falha injetada na trilha. Remover a escrita de `chamados_acusadores` perdeu os IDs 41 e 42. Retirar `impedimento_csf` falhou na comparação da medida. Retirar `order_by` devolveu a ordem de entrada. Na simulação V8, ignorar o tratamento do auxiliar cancelado devolveu a foto antiga com erro, e reavaliar dentro do lote deixou escapar o erro de CDP. `app/ponto/tests/test_e4b_c5_sem_banco.py:1279` · `app/ponto/portas/celula.py:595`, `:1120` · `app/ponto/services/fechamento.py:1564` · `app/ponto/tests/test_os6_lastro_sem_banco.py:46` · `app/core/tests/test_medida_turno_do_par.py:653` · `app/escala/services/cadastro_tipo.py:343` · `app/core/tests/smoke_feriado_chromium.js:90`, `:125`.
- **Três achados fora dos sete.** O C5 sem adaptação falha nos dublês de frota, cartório e `ContextVar`. O teste de invalidação da Razão devolve uma lista onde a consulta real aceita `order_by`; a asserção do carimbo falhou. O dublê CDP de encerramento do main omite sessão, frame, loader e contexto e, na simulação, expirou esperando a medição. `app/ponto/tests/test_e4b_c5_sem_banco.py:1158`, `:1234`, `:1487` · `app/chamados/tests/e4_apoio.py:75` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:340`, `:380` · `app/core/tests/test_smoke_feriado_encerramento.py:29`, `:50`, `:91`.
- A execução do C42 com banco, a suite inteira, os smokes em Node/Chromium e o efeito em produção ficam **[nao verificado]**. Para o RED do C42, os mutantes propostos ao Code são suprimir o pedido durável, trocar a trilha nominal por `evento_kw`, retirar `tem_cobranca` do gate ou mover o INSERT para `on_commit`. `app/ponto/tests/test_e4b_c42_recalculo_regen.py:87`, `:99`, `:125`.

## 06/12 12:42 · sessao f4bfa495c4ae · REGEN-09-PREVISTO-612-935 · construtor · origem=Code

RESUMO: verde | proximo: Code certifica a suíte e o RED, opus verifica | onde: app/ponto/portas/regen_exportada.py:87  
leis lidas: LEI-AKITA 5, 7, 9 e 11 (`CLAUDE.md:22`, `:26`, `:31`, `:35`), L-092, L-113, L-126 e L-128 (`app/docs/LEIS.md:125`, `:155`, `:147`, `:150`).

### Recomposição por bloco

- **MAIN — comparação do gravado.** `campos_do_gravado_que_mudaram` continua sendo o único comparador de campos persistidos na regeneração. A mesma lista alimenta a trilha e o retorno. `_diferente` permanece para os leitores que comparam pago e devido com tolerância. `app/ponto/portas/regen_exportada.py:87`, `:287`, `:303`, `:313`, `app/pautas/services.py:120`.
- **REGEN — restauro exato.** `restaurar_previsto_exato` conserva a recusa sem snapshot, a projeção do hash em `dry` e a gravação do snapshot sob trava antes de chamar o escritor do fechamento. O `update` literal está no dono. O hash do gravado e `RegenRecusada` também permanecem na porta. `app/ponto/portas/regen_exportada.py:52`, `:62`, `:111`, `:142`, `:170`, `:173`, `:177`, `app/ponto/services/fechamento.py:1622`.
- **Fusão — `regenerar_em_exportada`.** A assinatura do MAIN ficou com `pauta_dp_propria=False` e repassa o argumento ao fechamento, como exige a chamada do passivo com `True`. As duas operações usam `_validar_ato` para conferir colaborador, staff e motivo. Só o bloco conflitante desse arquivo foi editado. O formato de `r.md` está nesta resposta. `app/ponto/portas/regen_exportada.py:87`, `:93`, `:131`, `:186`, `:207`, `:275`, `app/chamados/services/passivo_validado.py:509`.

### Quem mais lê

- **Restauro exato:** o comando chama a porta, e o escritor confere a identidade da função chamadora. Os testes chamam a mesma operação em memória e via ORM. `app/ponto/management/commands/regen_previsto_exato.py:67`, `app/ponto/services/fechamento.py:1619`, `app/ponto/tests/test_regen_previsto_exato.py:163`, `app/ponto/tests/test_regen_previsto_exato_orm.py:56`.
- **Regeneração e comparação:** passivo validado chama a regeneração. Fechamento e folgas leem o comparador, também coberto pelos testes da razão da sobra e de folgas sem banco. `app/chamados/services/passivo_validado.py:509`, `app/ponto/services/fechamento.py:618`, `app/escala/folgas.py:848`, `app/ponto/tests/test_razao_sobra_fechamento.py:75`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:87`. A chamada da porta também é exercitada em `app/ponto/tests/test_regen_em_exportada.py:59` e `app/ponto/tests/test_semselo5_regen_pelo_vinculo_do_dia.py:61`.
- **Hash do gravado:** os dois testes E4C-F5 usam o hash para conferir a preservação do fechamento exportado. Há também leitores nas pautas, no comando de retificação e nos testes de grade, reversão e folgas. `app/chamados/tests/test_e4c_f5_c4_red.py:1249`, `app/chamados/tests/test_e4c_f5_instante_c1.py:280`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:111`, `app/ponto/management/commands/aplicar_col900.py:74`, `app/ponto/tests/test_grade_v5_cartorio_rejulga_a_exportada.py:127`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:150`, `app/escala/tests/test_folga_alcanca_o_dia.py:279`.
- **INVENTARIO:** os quatro módulos da bateria chegam ao fechamento por recálculo ou leitura, sem chamadas diretas à porta. O selo do gerador lê a bateria de etiquetas e verifica a publicação. `app/folha/tests/_inventario_bateria.py:9`, `app/ponto/tests/test_inventario_escala.py:161`, `app/ponto/tests/test_inventario_ausencia.py:84`, `app/folha/tests/test_inventario_folha.py:90`, `app/folha/tests/test_inventario_competencia.py:105`, `bin/tests/test_grade_fonte_em_dados.py:836`, `bin/tests/test_inventario_gerador.sh:6`.

### Verificação local

O `py_compile` acusou `SyntaxError` no marcador da linha 190 antes da edição e retornou `0` após a fusão, com a escrita do bytecode interceptada em memória. A busca em `app/` e `bin/` encontrou **zero marcadores**. Passaram **28 testes existentes sem banco**. `app/ponto/portas/regen_exportada.py:186`, `app/ponto/tests/test_regen_previsto_exato.py:1`, `app/ponto/tests/test_razao_sobra_fechamento.py:1`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:87`.

Os quatro mutantes em memória falharam por asserção. Nenhum arquivo de teste foi acrescentado. `app/ponto/portas/regen_exportada.py:142`, `:173`, `:177`, `:275`, `:287`.

- Retirar o repasse de `pauta_dp_propria` fez o recálculo perder o `True` enviado pelo chamador. `app/ponto/portas/regen_exportada.py:275`.
- Voltar à comparação por tolerância fez desaparecer uma alteração persistida de `0,01`. `app/ponto/portas/regen_exportada.py:287`.
- Tornar o snapshot opcional eliminou a recusa esperada no apply. `app/ponto/tests/test_regen_previsto_exato.py:327`.
- Retirar a chamada ao escritor deixou o carimbo anterior no lugar do alvo. `app/ponto/tests/test_regen_previsto_exato.py:190`.

ORM, suíte integral e certificação Code/opus [nao verificado]. [nao verificado]

_10926 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
