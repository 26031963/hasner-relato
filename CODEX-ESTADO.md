# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 19:29** · publicado em **13/12/2026 19:32** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 19:29 · sessao f3d6fb1ca208 · RC1-1-AUSENCIA-SEM-COMPROVANTE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a frase e verificar a nova volta | onde: app/ponto/models.py:588

### 1. O pedido original

O corte manda corrigir o texto do campo para explicar que a falta do comprovante, por si só, leva o pedido recebido a `aguardando_documento`, com RED e selo próprios. **O texto do campo já estava no pedido.** A frase literal do c2 e a migration `0080` são escolhas da implementação. O corte aponta a linha 584, e o campo está na 588 da cópia. `x_registros.txt:1` `app/docs/CORTES.md:534` `app/docs/BACKLOG.md:768` `app/ponto/models.py:588` `x_diff.txt:22` `x_diff.txt:35`

### 2. O que bloqueia e o que vai para a fila

**O c2 bloqueia pelo texto entregue.** O 7b bloqueia uma regressão criada pela volta e uma entrega obrigatória incorreta. A guarda de férias é anterior à obra. A candidata introduz a promessa de que o pedido do colaborador será recebido e ficará aguardando, mas PWA e API oferecem Férias e encaminham o pedido avulso ao escritor, que o recusa por falta de agendamento de origem, com ou sem comprovante. O bloqueio é corrigir essa promessa no campo. `CLAUDE.md:162` `app/docs/CORTES.md:534` `x_diff.txt:35` `app/ponto/views.py:2766` `app/ponto/views.py:2791` `app/api/views.py:1777` `app/api/views.py:1842` `app/ponto/services/ausencia.py:328`

**A frase antiga erra em mais caminhos na cópia.** “Recusa o lancamento sem comprovante anexado” prevê recusa para atestado, afastamento INSS e licenças com exigência ativa, embora pedidos novos válidos do colaborador entrem em espera no PWA e na API. Também prevê recusa onde o painel administrativo, inclusive no INSS, grava `aprovada` sem arquivo e onde férias agendadas nascem `aprovada`. Em férias avulsas, acerta o resultado e erra a causa. O c2 acerta o caso comum e restringe a frase ao pedido do colaborador, mas ainda promete demais em férias avulsas e em pedidos de tipos que dispensam comprovante, que nascem em `aguardando_decisao`. A comparação usa o literal antigo da cópia. A main viva fica [nao verificado]. `app/ponto/models.py:588` `app/ponto/migrations/0052_seed_tipoausencia.py:14` `app/ponto/migrations/0052_seed_tipoausencia.py:17` `app/ponto/migrations/0052_seed_tipoausencia.py:19` `app/ponto/services/ausencia.py:330` `app/ponto/services/ausencia.py:938` `app/ponto/services/ausencia.py:1389` `app/ponto/views.py:2631` `x_diff.txt:35`

**Fila pelo 7b.** O “obrigatório” do PWA com envio vazio permitido, a mensagem genérica da aprovação em lote e a instrução de atestado por horas que também abrange o lançamento administrativo são achados preexistentes fora da correção do campo. `CLAUDE.md:168` `.claude/skills/paradas-e-avais/SKILL.md:12` `app/templates/ponto/submeter_ausencia.html:50` `app/templates/ponto/submeter_ausencia.html:83` `app/ponto/services/ausencia.py:774` `app/ponto/views.py:2472` `mensageria/nucleo/cards/procedimento_atestado_por_horas.md:19`

### 3. Quem vê o texto

- **Literal do `help_text`.** Nenhuma tela leitora encontrada na cópia. Em **Tipos de ausência**, superusuários e usuários com `editar_ausencias` veem “exige” ou um traço na lista e “Exige documento comprobatorio” no painel lateral. Ambos leem o booleano. O Django Admin de Ponto registra `Ausencia`, e o cadastro de `TipoAusencia` usa os templates próprios. `app/ponto/views_tipos_ausencia.py:19` `app/ponto/views_tipos_ausencia.py:37` `app/ponto/views_tipos_ausencia.py:48` `app/templates/ponto/tipos_ausencia.html:43` `app/templates/ponto/partials/painel_tipo_ausencia.html:36` `app/ponto/admin.py:37`
- **Booleano e mensagens.** O catálogo lê a flag. Usuários com acesso a **Atestados Lote** veem a contagem de tipos que exigem documento e estão sem ele, e o CSV leva `sim` ou `nao`. O colaborador vê instruções próprias em **Solicitar Ausência** no PWA e recebe uma mensagem com prazo quando o pedido entra em espera. A API retorna opções e estados, sem o literal. A tela do app nativo fica [nao verificado]. `app/ponto/catalogo/ausencias.py:249` `app/relatorios/views.py:347` `app/templates/relatorios/atestados_lote.html:53` `app/ponto/services/atestados_lote.py:119` `app/ponto/services/atestados_lote.py:130` `app/templates/ponto/submeter_ausencia.html:9` `app/ponto/views.py:2785` `app/api/views.py:1832` `app/api/views.py:1842`

### 4. Decisão — continuar

> Um novo pedido enviado pelo próprio colaborador, válido nos demais requisitos, é registrado como “Aguardando documento do colaborador” se faltar o comprovante exigido nesse fluxo.

A frase descreve o nascimento do pedido e usa o rótulo do estado no modelo. Conferência por leitura do código. `app/ponto/models.py:705` `app/ponto/services/ausencia.py:473` `app/ponto/services/ausencia.py:926`

| Caso | Resultado da conferência |
|---|---|
| Férias | O avulso falha na validação de origem. O agendado é materializado como `aprovada`, e férias estão fora da cobrança de documento ao colaborador. `app/ponto/services/ausencia.py:330` `app/ponto/services/ausencia.py:894` `app/ponto/services/ausencia.py:1389` |
| Atestado | Com a exigência ativa, o pedido novo válido sem anexo entra em `aguardando_documento`. O anexo posterior o move para `aguardando_decisao`. `app/ponto/migrations/0052_seed_tipoausencia.py:17` `app/ponto/services/ausencia.py:942` `app/ponto/services/ausencia.py:1034` |
| Afastamento INSS | O pedido válido do colaborador segue o juiz comum quando a exigência está ativa. O lançamento administrativo passa `aprovada` explicitamente. `app/ponto/migrations/0052_seed_tipoausencia.py:15` `app/ponto/services/ausencia.py:942` `app/ponto/views.py:2622` `app/ponto/views.py:2636` |
| Licença | Paternidade, luto e maternidade têm exigência no seed. Com a flag ativa, ficam em espera sem anexo. Se a flag for desligada, o pedido entra em `aguardando_decisao`. `app/ponto/migrations/0052_seed_tipoausencia.py:19` `app/ponto/catalogo/ausencias.py:250` `app/ponto/services/ausencia.py:942` |
| Lançamento administrativo | O painel grava `aprovada`. O escritor calcula o prazo separadamente, de modo que pode haver prazo mesmo na ausência já aprovada. `app/ponto/views.py:2631` `app/ponto/services/ausencia.py:475` `app/ponto/services/ausencia.py:486` |
| App | PWA e API delegam o estado do pedido novo ao escritor comum. O reenvio pela API pode devolver `ja_recebido`. A operação de anexar a um registro existente exige arquivo. `app/ponto/views.py:2766` `app/api/views.py:1777` `app/api/views.py:1811` `app/api/views.py:3093` |

**Próximo ato do Code.** Conferir as referências e registrar no RELATO `DECIDIDO PELA LEI 7b: continuar com a frase condicionada | contestavel`. Em seguida, despachar em cópia a correção do literal no modelo e na mesma `0080`, com o selo conferindo os dois textos, o recebimento, a guarda de férias na porta e a aprovação administrativa. Colher RED, mutantes e verificação independente antes do pouso. O corte já dá o escopo dessa volta. `CLAUDE.md:171` `CLAUDE.md:204` `CLAUDE.md:212` `.claude/skills/raias-e-pouso/SKILL.md:36` `app/docs/CORTES.md:534` `app/docs/LEIS.md:149` `x_diff.txt:1`

Execução da suíte, RED independente, SQL efetivo da migration, cadastro ativo, acessos e comportamento em produção [nao verificado]. [nao verificado]

## 13/12 19:26 · sessao d41aba62c297 · RC1-1-AUSENCIA-SEM-COMPROVANTE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: limitar a promessa aos pedidos que aceitam envio sem comprovante | onde: app/ponto/models.py:588

**BLOQUEIA**

1. **A obra criou a promessa, a recusa já existia.** Férias vêm com `exige_documento=True` no seed e aparecem nas opções do PWA e da API. O pedido avulso recebe `ferias_derivada` por faltar o agendamento de origem. Confirmei a guarda em memória com e sem arquivo. `app/ponto/migrations/0052_seed_tipoausencia.py:23` `app/ponto/views.py:2791` `app/api/views.py:1842` `app/ponto/services/ausencia.py:330`

**Brief**

- **D1 — Cumprida no literal.** Modelo e mesma `0080` têm a frase pedida. `app/ponto/models.py:588` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16`
- **D2 — Cumprida pela ressalva.** Com datas fixas, o teste cobre recebimento, anexo e aprovação administrativa. A aprovação sem anexo tem prazo se o tipo exige documento e `None` se dispensa. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:27` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:55` `app/ponto/services/ausencia.py:477`
- **D3 — Cumprida no diff fornecido.** Só mudam os três arquivos previstos, sem alteração de fluxo. `x_diff_obra.txt:1`

**Migration.** A `0080` depende da `0079_alter_batida_origem_s84` e é a única folha de `ponto` na cópia. O `AlterField` muda apenas `help_text` no estado do Django. O efeito esperado no banco é o registro em `django_migrations`, sem DDL nem alteração dos dados de ausências. SQL efetivo e colisão na main viva [nao verificado]. `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6` `app/ponto/migrations/0051_tipoausencia.py:20`

**Portas.** PWA e API recebem pedido novo sem anexo em `aguardando_documento` quando o tipo exige e a origem é válida. API e painel exigem arquivo na operação de anexar. Painel, INSS administrativo e férias agendadas gravam `aprovada`. O cron de abandono lança falta pelo escritor comum, e o de documentos encaminha vencidos ao DP. App nativo [nao verificado]. `app/ponto/views.py:2766` `app/api/views.py:1777` `app/ponto/services/ausencia.py:938` `app/api/views.py:3093` `app/ponto/views.py:2236` `app/ponto/views.py:2636` `app/ponto/views.py:2648` `app/ponto/services/ausencia.py:1391` `app/ponto/management/commands/marcar_abandono_provisorio.py:76` `app/ponto/services/ausencia.py:1177`

**FILA**

1. **Preexistente.** O PWA pede anexo e mostra “obrigatório” por tipo pago, com envio vazio permitido. Cadastro e lista têm rótulos próprios. A ajuda generaliza a espera para o lançamento administrativo. `app/templates/ponto/submeter_ausencia.html:9` `app/templates/ponto/submeter_ausencia.html:50` `app/templates/ponto/submeter_ausencia.html:83` `app/templates/ponto/partials/painel_tipo_ausencia.html:36` `app/templates/ponto/tipos_ausencia.html:43` `mensageria/nucleo/cards/procedimento_atestado_por_horas.md:23`
2. **Preexistente.** Atestados Lote consulta e exporta. Aprovação em lote pode barrar um pedido já recebido sem anexo e atribuir o bloqueio a “anexo com tipo que desconta”. `app/relatorios/views.py:385` `app/ponto/services/ausencia.py:774` `app/ponto/views.py:2455` `app/ponto/views.py:2472`
3. **Preexistente.** O literal antigo fica na `0051`. O ticket registra a recusa histórica, e o selo ainda a descreve no presente, embora teste o recebimento. `app/ponto/migrations/0051_tipoausencia.py:20` `app/docs/TICKETS.md:1039` `app/ponto/tests/test_a4_estados_com_porta.py:27` `app/ponto/tests/test_a4_estados_com_porta.py:112`

**RED.** O anexo simulado mostra as oito falhas esperadas, em ordem: frase do modelo, frase da migration, recusa, prazo do pedido, transição após anexo, aprovação explícita, prazo da aprovação com exigência e prazo indevido sem exigência. Os oito patches passaram em `git apply --check`. A entrega relata o RED da base c1 pela frase antiga. `volta rc=0` sozinho não demonstra essa falha. RED independente na base, suíte Django e produção [nao verificado]. `x_red.txt:1` `x_red.txt:3` `x_red.txt:10` `x_entrega.md:7` [nao verificado]

## 13/12 19:25 · sessao 0b4dc75c5fb2 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: decidir se dias_furo inclui lampada apagada de parcial sem periodo | onde: app/docs/CORTES.md:478

## 1. Zero realizado com ponta pendente ou dispensada

**A lei decide a contagem. A palavra mensal é decisão técnica.** A L-024 diz que “a grade é fonte única de previsto”. A L-061 manda “ler a lâmpada”, e a L-073 exige comparar o instante ou ter fato encerrado. Assim, uma parcial com previsão lavrada entra em `dias_previstos`. A ponta pendente (`acesa=None`) e a dispensada (acesa, sem batida e com carimbo) somam zero em `dias_furo`. Essas leis definem fonte, previsão e vencimento. A L-102 define “Sem turno pareado” nos leitores do dia. A L-103 define o zero declarado no fechamento. Nenhuma delas escolhe a palavra do diagnóstico mensal. `app/docs/LEIS.md:75,97,102,130–131` · `app/ponto/services/cartorio.py:623–627,970–983` · `app/escala/services/leitor_celula.py:173–203`

**Saída técnica: `indeterminado`.** Exemplo, uma única parcial com entrada dispensada, saída pendente, previsto positivo, zero minuto realizado e sem veredito da régua ou órfã. A saída é **1 previsto / 0 furos**, com a evidência “1 dia previsto, zero minuto realizado. Entrada dispensada, saída pendente.” A lista mostra **a apurar**. Para item cujo motivo já seja `furo_espelho`, o Retrato mostra **Sem causa**. O ramo atual escreveria “células ok” e daria a pílula **Não bate**. Ao vencer a saída ainda apagada, a mesma janela passa a **1/1**. `app/folha/causas.py:58–90` · `app/templates/ponto/_fech_linha.html:29–32` · `app/folha/retrato_folha.py:241–244,283–291,416–427` · `app/ponto/services/cartorio.py:945–955,970–983`

## 2. Furo com batida casada no mesmo dia

**DECIDIDO PELA LEI L-039 e L-088:** o marco apagado é “em aberto”. Falta é decidida e exige dia previsto sem trabalho e sem justificativa. O corte **FALTA-UM-SIGNIFICADO** manda exibir separadamente o furo em aberto no cartão. O corte **RESPOSTA-LEI-A-TELA-2411-0050** admite `FURO_PARCIAL` com batida em casos do dia encerrado. A L-033 trata da retenção quando só falta intervalo. Esses textos decidem o significado do furo, o que o dia pode acusar e, no último caso, o que pode reter. A palavra mensal e sua pílula ficam como decisão técnica. **SEM-SELO-CAUSA-ESPELHO-09** e **RESPOSTAS-TOPO-2710-1720** fixam a régua do vínculo de referência e delimitam aquele pouso de causa/hash. O `BACKLOG` registra a divergência do leitor na fila 1, sem prescrever a palavra. `app/docs/LEIS.md:83,89,122` · `app/docs/CORTES.md:338,468,471,658` · `app/docs/BACKLOG.md:929`

**Saída técnica: `indeterminado` quando a causa depender da inferência que a batida desmente.** Exemplo, uma parcial com uma batida casada e outra ponta vencida e apagada, sem órfã nem veredito de escala. A saída é **1/1**, com a evidência “1 de 1 dia previsto com marco apagado. Há batida casada no mesmo dia.” Se houver também órfã na folga, a evidência pode registrar esse fato. A conta continua **1/1** e a troca de dias segue sem prova. Leia a hora casada da ata e preserve a precedência da régua. Se a classe for `FASE_INVERTIDA`, saem **1/1**, `escala_fase_deslocada` e a evidência da régua ou a própria classe. A fase não declarada também continua disponível quando `sem_ancora` vier lavrado e o ramo for alcançado. `app/ponto/supra_juiz.py:104–123` · `app/escala/services/leitor_celula.py:173–203,546–553` · `app/folha/causas.py:13–20,58–72,92–108`

## 3. Parcial sem período em mês com outros furos

**DECIDIDO PELO CORTE COBERTURA-PARCIAL-PERIODO e pelas L-006 e L-099:** “parcial sem período” é **CADASTRO**, vai à lista do admin e fica sem chamado. O teste da cópia mostra duas lâmpadas apagadas, nenhuma dispensa e `PARCIAL_SEM_PERIODO` como resultado do dia. A L-089 limita o efeito da ausência a dia previsto. **COBERTURA-ABONO-DO-PERIODO** separa ausência de justificativa e fixa o dia de início na virada. **PARCIAL-BORDA-V2-2511** fixa a borda da dispensa. **JUSTIFICATIVA-B-NAO-FECHA** exclui casos de CADASTRO da contagem específica de dias que virariam falta inteira no DIFF. Cada um desses textos tem um objeto definido. O contrato de `dias_furo` quando a janela mistura CADASTRO e BATIDA segue **[nao verificado]**. É a única decisão de negócio pendente. `app/docs/LEIS.md:64,123–124` · `app/docs/CORTES.md:478,489,512,664` · `app/ponto/services/cartorio.py:424–455` · `app/ponto/tests/test_cobparc_marco_no_periodo.py:196–204`

## Entrega menor

**Dá para recuperar os 23 como evidência factual.** O próprio classificador pode devolver um subtotal explícito de **dias de parcial carimbada com marco nominal apagado na ata**, junto do diagnóstico existente. Isso cobre **23/23** dias no recorte medido (`8 + 10 + 2 + 2 + 1`), entre **52** dias previstos omitidos. A sonda isolada registrou **8** dias com troca de palavra. O cruzamento desses 8 com os 23 e a parcela dos 23 com `sem_periodo` estão **[nao verificado]**. O subtotal mantém `causa`, a evidência atual, `dias_previstos` e `dias_furo` do diagnóstico intactos. Mantém também o tipo do Retrato, a prontidão, o ranking e a retenção, que têm suas próprias entradas. Para mostrar o subtotal na lista mesmo quando a palavra antiga é `sem_furo`, a célula da lista precisaria exibi-lo explicitamente. Hoje ela mostra um traço nesse caso. `x_medida.txt:17–39` · `app/folha/causas.py:23–46,74–90` · `app/templates/ponto/_fech_linha.html:29–32` · `app/folha/retrato_folha.py:1171–1174` · `app/folha/export.py:1093–1098,1176–1183` · `app/escala/services/furos_diarios.py:176–179`

**Trocar só os dois contadores oficiais pode deixar palavra e contagem em contradição.** Uma janela antes `sem_furo` pode passar a `dias_furo > 0` e ainda carregar “nenhuma célula missing”. O subtotal factual, com o universo explícito, evita atribuir os 23 à causa antiga, mas deixa aberta a correção do diagnóstico mensal. Uma fatia mensal restrita a parciais com período declarado já pode usar as saídas técnicas acima. Quantos dos 23 ela cobre está **[nao verificado]**. `app/folha/causas.py:39–46,74–108` · `app/escala/services/leitor_celula.py:558–565` · `x_medida.txt:17–39`

## Sobreposição com JUSTIFICATIVA-PAGA-O-PERIODO

**Sim, no ramo de `realizado_zero`.** A c12 foi registrada como entregue e commitada na raia `a73c61dd4`, com `sem ata → indeterminado` em `classificar_causa`. A cópia lida ainda tem o ramo de zero sem essa guarda por dia. A obra reabriu como lateral pelo **CORTE-LU2-06-PAGA**. A entrada de **11/12 16:49** no `BACKLOG` pede **MEDIR** colaboradores, dias e deltas de abono, faltas e DSR. O encaixe é técnico: ambos os casos precisam impedir uma conclusão indevida no ramo de zero, um por falta de ata e o outro pelos estados que a ata efetivamente lavrou. Pouso da c12, estado atual da raia, identidade Git da cópia e execução dos REDs desta leitura estão **[nao verificado]**. `app/docs/RELATO-ARQUIVO.md:45894` · `app/docs/CORTES.md:589` · `app/docs/BACKLOG.md:2527` · `app/folha/causas.py:74–90`

## O que o construtor recebe como decidido

- **Fonte e contagem.** **A, aplicar:** ler o carimbo existente e contar uma vez cada dia com `missing` lavrado, preservando isenção, `_preve` diário e régua. Custo: exercitar integral, pendência, dispensa e vencimento pela ata. **B, filtrar só por `trabalho`:** alteração zero, com os 23 dias ainda omitidos. `app/chamados/juizes.py:494–504` · `app/folha/causas.py:23–72` · `app/docs/LEIS.md:60,97,99` · `x_medida.txt:17–39`
- **Palavra nos casos 1 e 2.** **A, aplicar:** usar `indeterminado` com o fato lavrado quando faltar prova para uma causa específica. Custo: a pílula fica **Sem causa** nesses casos. **B, preservar as heurísticas atuais após ampliar o filtro:** diff menor, com risco demonstrável de “células ok”, “nenhuma batida” ou “previsto sem batida” em desacordo com a ata. `app/folha/causas.py:74–108` · `app/folha/retrato_folha.py:278–291` · `.claude/skills/paradas-e-avais/SKILL.md:40–46`

## O que só o Ronald pode responder

- **Qual é o universo de `dias_furo` na janela mista?** Exemplo: um dia de trabalho com furo de BATIDA e uma parcial `sem_periodo` com lâmpada apagada, ambos previstos. **A — contar marcos nominais apagados:** **2/2**. A evidência mensal precisa identificar o dia de CADASTRO e o dia de BATIDA. Custo: um contador reúne dois donos e exige explicar a composição. **B — contar furos de BATIDA:** **2/1**. A evidência registra a parcial como CADASTRO, e a palavra de batida se apoia no outro dia. Custo: `dias_furo` deixa de representar todas as lâmpadas nominais apagadas. Nas duas opções, a parcial segue na lista do admin. Quantos dos 23 mudariam entre A e B está **[nao verificado]**. `app/docs/CORTES.md:478,512` · `app/docs/LEIS.md:122,124,140` · `app/ponto/tests/test_cobparc_marco_no_periodo.py:196–204` · `app/folha/causas.py:39–46` · `CLAUDE.md:195–221` · `x_medida.txt:17–39`

## 13/12 19:21 · sessao 8d407f167f10 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 5 | proximo: rodar a sonda na copia de ensaio e conferir as unioes observaveis | onde: app/chamados/services/materializacao.py:603

```python
import sys

sys.dont_write_bytecode = True

import json
import logging
import re
from collections import Counter, defaultdict
from contextlib import ExitStack, redirect_stderr, redirect_stdout
from copy import copy
from datetime import date, datetime, time, timedelta
from functools import lru_cache
from pathlib import Path
from unittest.mock import patch

from django.db import DatabaseError, connection, connections, transaction
from django.db.models import BooleanField, Case, OuterRef, Q, Value, When
from django.utils import timezone
from django.utils.dateparse import parse_datetime

NV = "[nao verificado]"
COMPETENCIAS = ((10, 2026), (11, 2026), (12, 2026))
SEM_DATA = "sem data"
UM_DIA = timedelta(days=1)
UM_MICROSSEGUNDO = timedelta(microseconds=1)
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)


class FalhaDeLeitura(BaseException):
    def __init__(self, tipo, mensagem, origem=None):
        super().__init__(mensagem)
        self.tipo = tipo
        self.origem = origem


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def local(arquivo, linha):
    partes = Path(arquivo).parts
    nome = "/".join(partes[partes.index("app"):]) if "app" in partes else Path(arquivo).name
    return f"{nome}:{linha}"


def origem_do_erro(erro):
    tb = erro.__traceback__
    ultimo = None
    ultimo_do_app = None
    while tb is not None:
        arquivo = tb.tb_frame.f_code.co_filename
        ultimo = local(arquivo, tb.tb_lineno)
        if "app" in Path(arquivo).parts:
            ultimo_do_app = ultimo
        tb = tb.tb_next
    return ultimo_do_app or ultimo or NV


def erro_publico(erro):
    if isinstance(erro, FalhaDeLeitura):
        return {
            "tipo": erro.tipo,
            "onde": erro.origem or origem_do_erro(erro),
            "mensagem": str(erro),
        }
    mensagens = {
        "TimeoutError": "Prazo da leitura excedido.",
        "OperationalError": "A operacao de leitura do banco falhou.",
        "AttributeError": "A resposta veio sem um atributo exigido.",
        "KeyError": "A resposta veio sem uma chave exigida.",
        "TypeError": "A chamada de leitura recebeu uma forma inesperada.",
        "ValueError": "A leitura devolveu um valor fora do contrato.",
    }
    tipo = type(erro).__name__
    return {
        "tipo": tipo,
        "onde": origem_do_erro(erro),
        "mensagem": mensagens.get(tipo, "A leitura levantou uma excecao."),
    }


def proteger_sql(executar, sql, params, many, contexto):
    if contexto["connection"].alias != connection.alias:
        raise FalhaDeLeitura("OutraConexao", "Consulta fora da conexao protegida.")
    if many or not re.match(r"^\s*(SELECT|WITH|SHOW|SAVEPOINT|RELEASE|ROLLBACK)\b", sql, re.I):
        raise FalhaDeLeitura("ComandoForaDaLeitura", "Comando SQL recusado.")
    if re.search(r"\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b|\bFOR\s+(?:KEY\s+)?SHARE\b", sql, re.I):
        raise FalhaDeLeitura("TravaDeLinha", "Pedido de trava de linha recusado.")
    try:
        return executar(sql, params, many, contexto)
    except DatabaseError as erro:
        causa = erro.__cause__
        estado = getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)
        mensagem = {
            "57014": "Consulta SQL cancelada ou com prazo excedido.",
            "25006": "PostgreSQL recusou comando em transacao de leitura.",
            "42P01": "Relacao esperada ausente da copia.",
            "42703": "Coluna esperada ausente da copia.",
        }.get(estado, "Consulta PostgreSQL falhou.")
        raise FalhaDeLeitura(type(erro).__name__, mensagem, origem_do_erro(erro)) from erro


@lru_cache(maxsize=1)
def usuario_sistema_lido():
    # app/core/utils.py:6
    from django.contrib.auth.models import User

    return User.objects.only("pk").get(username="sistema")


class Sonda:
    def __init__(self, item, *, total_exato, balde_sem_data=False):
        from chamados.services.vigia_fio import _em_operacao
        from colaboradores.queries import empresas_visiveis
        from ponto.janelas import janela_fechamento

        # app/chamados/services/vigia_fio.py:282; app/ponto/janelas.py:66
        self.item = item
        self.total_exato = total_exato
        self.balde_sem_data = balde_sem_data
        self.empresas = {e.pk: e for e in _em_operacao(empresas_visiveis())}
        self.janelas = {
            (eid, mes, ano): janela_fechamento(mes, ano, emp)
            for eid, emp in self.empresas.items()
            for mes, ano in COMPETENCIAS
        }
        self.linhas = defaultdict(dict)
        self.erros = []

    def envelope(self):
        return (
            min(ini for ini, _ in self.janelas.values()),
            max(fim for _, fim in self.janelas.values()),
        )

    def chave(self, empresa, dia):
        if dia is None:
            if self.balde_sem_data and empresa in self.empresas:
                return empresa, SEM_DATA, None
            return None
        for mes, ano in COMPETENCIAS:
            chave = empresa, mes, ano
            janela = self.janelas.get(chave)
            if janela is not None and janela[0] <= dia <= janela[1]:
                return chave
        return None

    def marcar(self, colab, dia, unidade, rotulos, *, positivo=False, incerto=False):
        chave = self.chave(colab.empresa_id, dia)
        if chave is not None:
            assinatura = tuple(sorted(rotulos))
            self.linhas[chave][unidade] = colab.pk, assinatura, positivo, incerto

    def falha_registrada(self, logger, operacao, erro, **_contexto):
        if (logger, operacao) == ("chamados.materializacao", "tipo_marco_divergente"):
            # app/chamados/services/materializacao.py:603
            return
        if self.item == "CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA" and (
            logger, operacao
        ) == ("chamados.vigia_fio", "fio_do_admin_lista"):
            # app/chamados/services/vigia_fio.py:185
            self.erros.append({"etapa": "lista", "erro": erro_publico(erro)})
            return
        frame = sys._getframe(1)
        onde = origem_do_erro(erro) if erro.__traceback__ else local(
            frame.f_code.co_filename, frame.f_lineno,
        )
        raise FalhaDeLeitura(
            type(erro).__name__, "O leitor registrou falha interna.", onde,
        ) from erro

    def publicar(self):
        chaves = list(sorted(self.janelas))
        if self.balde_sem_data:
            chaves.extend((eid, SEM_DATA, None) for eid in sorted(self.empresas))
        if not chaves:
            print({"item": self.item, "universo": "universo vazio"}, flush=True)
            return

        bases = {}
        for chave in chaves:
            eid, mes, ano = chave
            bases[chave] = {
                "item": self.item,
                "empresa_id": eid,
                "competencia": mes if ano is None else f"{mes:02d}/{ano}",
            }
            linhas = self.linhas[chave].values()
            universo = (
                {"unidades": len(linhas), "colaboradores_distintos": len({r[0] for r in linhas})}
                if linhas else "universo vazio"
            )
            print({**bases[chave], "universo": universo}, flush=True)

        unioes = defaultdict(set)
        com_lacunas = defaultdict(set)
        universos = defaultdict(set)
        for chave in chaves:
            linhas = self.linhas[chave].values()
            if not linhas:
                continue
            eid = chave[0]
            por_unidade = Counter()
            por_colab = defaultdict(set)
            positivos = set()
            incertos = set()
            for cid, rotulos, positivo, incerto in linhas:
                assinatura = (
                    *rotulos,
                    "positivo_observavel" if positivo else "sem_positivo_observavel",
                    "indeterminado" if incerto else "leitura_concluida",
                )
                por_unidade[assinatura] += 1
                por_colab[cid].add(assinatura)
                if positivo:
                    positivos.add(cid)
                if incerto:
                    incertos.add(cid)
            perfis = Counter(tuple(sorted(perfil)) for perfil in por_colab.values())
            print({
                **bases[chave],
                "resultado": dict(sorted(por_unidade.items())),
                "combinacoes_por_colaborador": dict(sorted(perfis.items())),
                "uniao_observavel": len(positivos),
                "uniao": len(positivos) if self.total_exato and not incertos else NV,
            }, flush=True)
            universos[eid].update(por_colab)
            unioes[eid].update(positivos)
            com_lacunas[eid].update(incertos)

        periodo = "10-12/2026 + sem data" if self.balde_sem_data else "10-12/2026"
        for eid in sorted(self.empresas):
            base = {"item": self.item, "empresa_id": eid, "competencia": periodo}
            if not universos[eid]:
                print({**base, "universo": "universo vazio"}, flush=True)
                continue
            print({
                **base,
                "universo_colaboradores_distintos": len(universos[eid]),
                "uniao_observavel": len(unioes[eid]),
                "colaboradores_com_leitura_indeterminada": len(com_lacunas[eid]),
                "uniao": len(unioes[eid]) if self.total_exato and not com_lacunas[eid] else NV,
            }, flush=True)
        for erro in self.erros:
            print({"item": self.item, **erro}, flush=True)


def perguntas(sonda):
    from chamados.models import PerguntaDisputa

    return PerguntaDisputa.objects.filter(disputa__colaborador__empresa_id__in=sonda.empresas)


def carregar(qs):
    return qs.select_related(
        "disputa__colaborador__empresa", "disputa__chamado__celula",
        "chamado_destino__celula", "celula", "batida_origem",
    ).prefetch_related("decisoes")


def data_do_contexto(valor):
    if not valor:
        return None
    try:
        return date.fromisoformat(str(valor)[:10])
    except ValueError:
        return None


def bloco_1(s):
    from chamados.catalogo.modulos import CALADOS_POR_ISENCAO
    from chamados.catalogo.motor import COBRANCA
    from chamados.juizes import _celula_furada
    from chamados.models import ChamadoColaborador
    from chamados.services import disputa_emissao as de, pergunta_no_app as app
    from chamados.services.declaracao_texto import _marcos_faltantes
    from chamados.services.fabrica_da_celula import limbo_vai_a_pauta, motivos_a_perguntar
    from colaboradores.models import Colaborador
    from ponto.models import Ausencia
    from ponto.services.cartorio import parcial_so_lista
    from ponto.turnos import (
        CargaDaJanela, _pelo_efeito, _q_cobertura, ausencia_cobre,
        ausencia_explica_o_dia_inteiro, dia_do_turno_da_celula,
    )

    # app/docs/PROMPTS.md:1984; app/chamados/services/materializacao.py:60
    def ausencia_inteira(colab, dia):
        a = ausencia_cobre(colab, dia, para="cobranca") if dia is not None else None
        return a is not None and ausencia_explica_o_dia_inteiro(a)

    for (eid, _mes, _ano), (ini, fim) in s.janelas.items():
        ids = _pelo_efeito(
            Ausencia.objects.filter(colaborador__empresa_id=eid), "cobranca",
        ).filter(_q_cobertura(ini, fim)).order_by().values("colaborador_id")
        colabs = list(Colaborador.objects.filter(pk__in=ids).select_related("empresa"))
        if not colabs:
            continue
        carga = CargaDaJanela(colabs, ini, fim)
        chamados = defaultdict(list)
        for ch in ChamadoColaborador.objects.filter(
            colaborador_id__in=[c.pk for c in colabs],
            colaborador__situacao="ativo", status_local__in=COBRANCA,
            modulo_origem__in=CALADOS_POR_ISENCAO,
        ).select_related("celula"):
            dia = app._dia(ch)
            if dia is not None and ini <= dia <= fim:
                chamados[ch.colaborador_id, dia].append(ch)
        por_dia = defaultdict(list)
        for p in carregar(perguntas(s).filter(
            disputa__colaborador_id__in=[c.pk for c in colabs],
            conversa=False, data_evento__range=(ini, fim),
        )):
            por_dia[p.disputa.colaborador_id, p.data_evento].append(p)

        for c in colabs:
            vivas = app.perguntas_do_app(c, em_lote=True, agora=AGORA)
            no_app = {p.chamado_destino_id for p in vivas}
            for d in carga.cobertura(c, "cobranca"):
                dia = dia_do_turno_da_celula(d)
                a = de._coberto_por_ausencia(c, dia)
                a_proposto = ausencia_inteira(c, dia)
                b = _celula_furada(c, dia.isoformat())
                flags = {
                    "a_cala" if a else "a_passaria",
                    {True: "b_acusa", False: "b_cala", None: "b_indeterminado"}[b],
                }
                cel = carga.celula(c.pk, d)
                estado, _ = _marcos_faltantes(c, dia.isoformat())
                if cel is None or estado == "sem_celula":
                    flags.add("ata_sem_resposta")
                else:
                    lista = parcial_so_lista(c.pk, d, cel.ata, cel.julgada_em, AGORA)
                    flags.add("lista_dp" if lista else "fora_da_lista_dp")
                    motivos = motivos_a_perguntar(cel, HOJE, AGORA)
                    if motivos:
                        flags.add("emissao_pauta_dp" if limbo_vai_a_pauta(cel, motivos)
                                  else "emissao_com_motivo")
                    else:
                        flags.add("emissao_sem_motivo")

                # app/chamados/services/pergunta_no_app.py:164
                mudou = False
                for ch in chamados[c.pk, d]:
                    ch.colaborador = c
                    if estado == "sem_celula":
                        continue
                    antes = app.retencao(ch, no_app, vivas, HOJE)
                    with patch.object(de, "_coberto_por_ausencia", ausencia_inteira):
                        depois = app.retencao(ch, no_app, vivas, HOJE)
                    if antes != depois:
                        mudou = True
                        flags.add("muda_resposta_do_passivo")
                        if app.dono(antes) != app.dono(depois):
                            flags.add("muda_dono_do_passivo")
                    else:
                        flags.add("passivo_sem_mudanca")
                # app/chamados/services/disputa_emissao.py:1961
                for p in por_dia[c.pk, d]:
                    plano = de.reabrir_credor_de_pergunta_viva(p, executar=False, agora=AGORA)
                    if plano == "reabriria":
                        flags.add("reabertura_planejada")
                    elif plano and "credor_toca_exportada" in plano:
                        flags.add("reabertura_recusada_k6")
                    elif plano:
                        flags.add("reabertura_recusada")
                    else:
                        flags.add("sem_ato_de_reabertura")
                if a != a_proposto:
                    flags.add("a_sensivel_ao_aval")
                s.marcar(c, d, (c.pk, d), flags, positivo=mudou, incerto=a != a_proposto)


def recusa_de_origem(p, memo, origem=None):
    from chamados.models import BatidaRetratadaNaoEFato, EpisodioSemDiaDoTurno
    from chamados.services.fio import recusa_batida_retratada

    prova = copy(p)
    prova.conversa = False
    if origem is not None:
        prova.batida_origem_id = origem
    try:
        recusa_batida_retratada(prova, memo)
    except BatidaRetratadaNaoEFato:
        return "retratada"
    except EpisodioSemDiaDoTurno:
        return "episodio_sem_dia"
    return "sem_recusa"


def bloco_2(s):
    from chamados.catalogo.motivos import FAMILIA_BATIDA, motivos_da_familia
    from chamados.management.commands.backfill_decisoes_pergunta import (
        _grupos_fora, admin_decidiu_sem_ato, horizonte_por_empresa,
    )
    from chamados.models import PerguntaDisputa
    from chamados.services.fio import CHAVE_DA_FAMILIA, universo_da_linha, veto_de_competencia
    from ponto.turnos import batidas_apuraveis

    # app/chamados/services/fio.py:1874; app/chamados/migrations/0053_pergunta_unica_por_familia.py:42
    campos = CHAVE_DA_FAMILIA[FAMILIA_BATIDA]
    motivos = motivos_da_familia(FAMILIA_BATIDA)
    ini, fim = s.envelope()
    sementes = perguntas(s).filter(
        Q(data_evento__range=(ini, fim)) | Q(data_evento__isnull=True),
        motivo__in=motivos, batida_origem__isnull=False,
    ).exclude(batida_origem_id__in=batidas_apuraveis(None).order_by().values("pk"))
    indice = next(x for x in PerguntaDisputa._meta.constraints
                  if x.name == "pergunta_unica_por_episodio")
    qs = PerguntaDisputa.objects.filter(
        batida_origem_id__in=sementes.order_by().values("batida_origem_id"),
        motivo__in=motivos,
    ).annotate(
        no_indice=Case(When(indice.condition, then=Value(True)),
                      default=Value(False), output_field=BooleanField()),
    )
    grupos = defaultdict(list)
    memo = {}
    for p in carregar(qs).iterator(chunk_size=500):
        grupos[tuple(getattr(p, campo) for campo in campos)].append(p)
    grupos = [ps for ps in grupos.values()
              if any(recusa_de_origem(p, memo) == "retratada" for p in ps)]
    pks = [p.pk for ps in grupos for p in ps]
    if not pks:
        return

    # app/chamados/management/commands/backfill_decisoes_pergunta.py:121
    candidatos = set(admin_decidiu_sem_ato(pks=pks))
    sem_data = set(admin_decidiu_sem_ato(sem_dia=True, pks=pks))
    horizonte_diverge = any(linha[3] for linha in horizonte_por_empresa())
    por_dono = defaultdict(list)
    for ps in grupos:
        for p in ps:
            if p.pk in candidatos:
                por_dono[p.colaborador_id].append(p)
    vetadas, sem_competencia = set(), set()
    for ps in por_dono.values():
        empresa = ps[0].colaborador.empresa
        memo_k6 = {}
        componentes = [{p.pk, *(q.pk for q in universo_da_linha(p))} for p in ps]
        fora, _, sem_comp = _grupos_fora(
            componentes, lambda dias: veto_de_competencia(empresa, dias, memo_k6),
        )
        vetadas.update(fora)
        sem_competencia.update(sem_comp)

    for ps in grupos:
        duplicado = len(ps) > 1
        colide = sum(p.no_indice for p in ps) > 1
        tem_sem_data = any(p.data_evento is None for p in ps)
        for p in ps:
            c = p.disputa.colaborador
            flags = {"grupo_duplicado" if duplicado else "grupo_unitario"}
            if colide:
                flags.add("colide_no_indice")
            if tem_sem_data:
                flags.add("grupo_com_sem_data")
            if p.pk in sem_data:
                flags.add("admin_sem_ato_fora_do_horizonte_sem_data")
            elegivel = p.pk in candidatos and not (
                horizonte_diverge or p.pk in vetadas or p.pk in sem_competencia
            )
            if p.pk in candidatos:
                flags.add("silencio_elegivel_na_leitura" if elegivel else "silencio_barrado")
            if p.pk in vetadas:
                flags.add("veto_k6")
            if p.pk in sem_competencia:
                flags.add("competencia_indeterminada")
            if horizonte_diverge and p.pk in candidatos:
                flags.add("horizonte_diverge")
            s.marcar(c, p.data_evento, p.pk, flags, positivo=duplicado or elegivel)


def bloco_3(s):
    from chamados.catalogo.motivos import FAMILIA_BATIDA, motivos_da_familia
    from chamados.juizes import perguntas_corrigiveis
    from chamados.models import DecisaoPergunta, PerguntaDisputa
    from core.models import LogAuditoria
    from ponto.turnos import batidas_apuraveis

    ini, fim = s.env

[truncado em 20000 de 49521 caracteres]

## 13/12 19:20 · sessao 7575aae29d2f · COBPARC-FUROS-LEITOR-PARCIAL · censo · origem=Code

RESUMO: achado | bloqueia 3 | proximo: fechar as tres respostas de lei antes de abrir o construtor | onde: app/folha/causas.py:79

# Dossiê — COBPARC-FUROS-LEITOR-PARCIAL

A entrada como **OBRA** está demonstrada para o diagnóstico. O filtro atual descarta a parcial carimbada antes de contar previstos e furos. A sonda encontrou **52 dias previstos omitidos em 17–36 colaboradores**, **23 dias com furo nominal omitido em 11–22**, e **8 dias cuja inclusão mudou a palavra da causa em 5–8**. Só a empresa 2 em novembro teve **10 colaboradores distintos** com furo omitido, atingindo o limiar da obra. A troca isolada do filtro também muda quais casos chegam às heurísticas de causa. É aí que a proposta do anexo precisa de corte. (`app/folha/causas.py:39–46`, `app/folha/causas.py:79–108`, `CLAUDE.md:233–238`, `x_medida.txt:17–39`)

## 1. Mapa curto

`classificar_causa` devolve `causa`, `evidencia`, `dias_previstos` e `dias_furo` para o plano de ação do fechamento. O fechamento materializa o resultado para a lista do DP e para o Retrato. Hoje, a parcial rotulada `ausencia` fica em `uteis`, pode contribuir com órfãs e minutos realizados, e fica fora de `prev` e `furo`. (`app/folha/causas.py:1–8`, `app/folha/causas.py:28–46`, `app/folha/causas.py:84–85`, `app/ponto/services/fechamento.py:1316–1328`, `app/ponto/services/fechamento_lista.py:124–126`, `app/folha/retrato_folha.py:1153–1174`)

| Ordem atual | Resposta e papel da parcial hoje |
|---|---|
| Grade ausente ou isenção | `indeterminado` ou `sem_furo`, ambos com `0/0`, antes de ler os dias. (`app/folha/causas.py:32–37`) |
| Sem previsão | `sem_escala` ou `sem_previsao_escala`. Minutos e células da parcial ficam fora de `_preve`, mas sua órfã pode escolher a segunda palavra. (`app/folha/causas.py:39–64`) |
| Régua com classe reconhecida | A classe do vínculo de referência da janela escolhe a causa depois de `_preve`. A parcial hoje pode deixar a janela sem previsão e impedir que se chegue à régua. (`app/folha/causas.py:13–20`, `app/folha/causas.py:56–70`, `app/ponto/services/fechamento.py:1061–1064`, `app/ponto/services/fechamento.py:1320–1327`) |
| Sem furo nominal entre os previstos | `orfa_isolada` até dois dias com órfãs, `indeterminado` acima disso, depois `realizado_zero` ou `sem_furo`. A parcial já pesa em órfãs e realizado, mas seus minutos previstos e suas pontas apagadas ficam fora. (`app/folha/causas.py:72–90`) |
| Com furo e sem veredito da régua | Em ordem, `adesao_zero`, `escala_fase_nao_declarada`, `dias_trocados`, `falta_real`. Furo e fase da parcial ficam fora. A órfã da parcial já pode impedir `adesao_zero`, mas só órfã de `folga` abre `dias_trocados`. (`app/folha/causas.py:41–46`, `app/folha/causas.py:92–108`) |

## 2. Censo de leitores e escritores

Há três contagens homônimas relevantes. O JSON conta dias do diagnóstico. A coluna mensal `dias_previstos` conta `trabalho` **e** `ausencia` para prontidão. O ranking conta linhas de `FuroDiario` que têm marcos furados. (`app/folha/causas.py:39–46`, `app/ponto/services/fechamento.py:1292–1296`, `app/folha/export.py:1176–1183`, `app/escala/services/furos_diarios.py:176–181`)

| Leitor | Efeito da obra e uso do valor |
|---|---|
| **Lista do fechamento, tela inicial e lote** | `montar_resumos` passa o JSON gravado. A célula mostra a palavra, usa a evidência no tooltip e publica a palavra como valor da coluna. Palavra e evidência podem mudar após regravar. Os dois contadores do JSON ficam dentro do objeto e só aparecem quando a frase os inclui. Uso de conferência. (`app/ponto/views.py:1063–1075`, `app/ponto/views.py:1172–1174`, `app/ponto/services/fechamento_lista.py:124–126`, `app/templates/ponto/_fech_linha.html:29–32`, `app/templates/ponto/_fech_lote.html:8`) |
| **Lavrador do Retrato, tela, PDF e Raio-X** | `_causas_gravadas` extrai somente `causa`. Para item já classificado como `furo_espelho`, a palavra escolhe o `tipo`. Após nova lavra, podem mudar a pílula, sua contagem e as linhas do recorte filtrado. Status, motivo, datas e saldo vêm de outras entradas. O comando soma status no relatório e grava as linhas em `--apply`. Tela, PDF e Raio-X leem o recorte do Retrato. (`app/folha/retrato_folha.py:416–427`, `app/folha/retrato_folha.py:629–675`, `app/folha/retrato_folha.py:1153–1174`, `app/folha/retrato_folha.py:1215–1255`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`, `app/folha/views_retrato.py:196–200`, `app/folha/views_retrato.py:260`, `app/folha/views_retrato.py:394–419`, `app/folha/views_retrato.py:520`) |
| **Prontidão da lista** | O número fica igual. `prontidao` compara a **coluna mensal** com zero e usa as horas previstas como denominador. O classificador escreve outro valor, dentro do JSON. (`app/ponto/services/fechamento_lista.py:89`, `app/folha/export.py:1176–1211`, `app/ponto/services/fechamento.py:1323–1331`) |
| **Retenção, TXT, PDF dos retidos e PDF de validação** | O diagnóstico deixa os números e a seleção dessas portas intactos pelo código. O bloqueio `furo_espelho` vem de `motivos_retencao_celula`. O TXT seleciona os itens `entra` e monta rubricas. O PDF dos retidos usa os itens e dias do preview. O vínculo com valor efetivamente entregue está **[nao verificado]**. (`app/folha/export.py:802–858`, `app/folha/export.py:1093–1105`, `app/folha/export.py:1448–1454`, `app/folha/views.py:826–847`, `app/folha/views.py:855`, `x_medida.txt:17–39`) |
| **Ranking web/PDF e listas de pendências** | A contagem própria fica igual. `ranking_colabs` agrega e ordena `dias_furo` de `FuroDiario`. O ranking web e PDF exibem a razão, e as listas exibem o número. A seleção dos retidos de cadastro usa `classificar_export` em separado. (`app/escala/services/furos_diarios.py:176–181`, `app/escala/services/furos_diarios.py:231–236`, `app/templates/relatorios/ranking_furos.html:58–72`, `app/relatorios/views.py:1704–1739`, `app/relatorios/views_pend.py:23–26`, `app/relatorios/views_pend.py:55–96`, `app/templates/relatorios/pendencias_cadastro.html:50`, `app/templates/relatorios/pendencias_espelho.html:50`) |
| **Comandos de recálculo, comparação e restauração** | `recalcular_fechamento` soma e compara `CAMPOS`, inclusive a coluna mensal, e seu `fechamentos_mexidos` pode deixar passar uma mudança só na causa. As fotos de `aplicar_09_corte_b`, `aplicar_09_he_intra`, os diffs `diff_col900`, `diff_passivo_s84`, `diff_janela_he_total` e os snapshots/restores leem a coluna mensal. `e6_piso_autopsia` a imprime. `mapa_divergencia` soma e cruza um conjunto local homônimo. Esses números ficam iguais com a troca no classificador. (`app/ponto/management/commands/aplicar_09_corte_b.py:71–78`, `app/ponto/management/commands/aplicar_09_corte_b.py:204–205`, `app/ponto/management/commands/aplicar_09_he_intra.py:43–48`, `app/ponto/management/commands/aplicar_09_he_intra.py:125–128`, `app/ponto/management/commands/recalcular_fechamento.py:54–66`, `app/ponto/management/commands/recalcular_fechamento.py:153–166`, `app/ponto/management/commands/diff_col900.py:38–45`, `app/ponto/management/commands/diff_passivo_s84.py:42–50`, `app/ponto/management/commands/diff_janela_he_total.py:87–115`, `bin/snapshot_relavratura_10_2026.py:22–31`, `bin/snapshot_o263_comp10.py:38–58`, `bin/diff_o118_col221.py:23–38`, `app/ponto/management/commands/e6_piso_autopsia.py:124`, `app/ponto/management/commands/mapa_divergencia.py:235–262`) |
| **Hash e Pauta DP** | O hash inclui a causa inteira e a coluna mensal. Uma alteração só no JSON pode mexer no hash e acionar a conferência de concorrência do comando de Pauta. O comparador numérico da Pauta usa `CAMPOS`, que deixa o JSON fora, e uma mudança só nele não cria aviso automático por `_publicar_movimento_exportado`. Essa comparação protege a escrita da Pauta. (`app/ponto/portas/regen_exportada.py:37–38`, `app/ponto/portas/regen_exportada.py:56–91`, `app/ponto/services/fechamento.py:613–624`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:111–130`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:185–190`) |
| **Testes** | Leitura direta do resultado em `test_causas`, `test_causas_sem_previsao`, fronteira do remap e razão das sobras. O teste do vínculo espiona a entrada da régua. Os testes do Retrato verificam a tabela de causas, o tipo gravado e a ausência de segunda chamada. Os de ranking conferem a contagem própria. Os de fechamento, export e recálculo exercitam a coluna mensal. São asserções e fixtures, sem efeito financeiro em execução de produção. (`app/folha/tests/test_causas.py:22–85`, `app/folha/tests/test_causas_sem_previsao.py:38–69`, `app/escala/tests/test_fronteira_remap.py:45–78`, `app/ponto/tests/test_razao_sobra_leitores.py:330–338`, `app/ponto/tests/test_semselo5_causa_espelho_pelo_vinculo_da_janela.py:42–66`, `app/folha/tests/test_retrato_folha_quadros.py:292–311`, `app/folha/tests/test_retrato_folha_quadros.py:1343–1373`, `app/folha/tests/test_retrato_folha_tela2.py:580–584`, `app/escala/tests/test_furos_diarios.py:87`, `app/ponto/tests/test_o48_sem_celula_nao_e_zero.py:178–210`, `app/folha/tests/test_porta_do_export.py:540`, `app/ponto/tests/test_o208_contador_do_recalculo.py:32`) |

**Escritores.** `classificar_causa` monta as chaves do JSON. `recalcular_fechamento_mes` atribui a causa, atribui `None` se o classificador falhar e persiste pelo `save()` de aberto ou pelo `update()` dos demais. A mesma porta deriva a coluna mensal de `_dt_trab` e usa `None` quando a grade fica sem resposta. O modo em memória entrega o objeto inteiro ou o recorte de `CAMPOS`. `restaurar_fechamento` aceita esses campos por nome e repõe valores conhecidos. Os scripts históricos de restore também escrevem a coluna via `CAMPOS`. O lavrador escreve `RetratoFolha.linhas`, e `apurar` escreve a base `FuroDiario` do ranking. O `dias_previstos` do propositor é `len(prev)` da proposta de escala e viaja no seu payload, com fonte própria. (`app/folha/causas.py:28–46`, `app/ponto/services/fechamento.py:1292–1345`, `app/ponto/services/fechamento.py:1357–1415`, `app/ponto/services/fechamento.py:1664–1704`, `app/ponto/services/fechamento.py:2097–2112`, `bin/restore_relavratura_10_2026.py:34–80`, `bin/restore_o263_comp10.py:27–50`, `app/folha/management/commands/lavrar_retrato_folha.py:77–79`, `app/escala/services/furos_diarios.py:53–57`, `app/escala/services/propositor.py:558–589`, `app/api/views_mensageria.py:2036`)

## 3. O que muda nos ramos que leem `prev`

| Ramo | Com a inclusão isolada | Resposta pela lei |
|---|---|---|
| `_preve` | Só uma parcial com minutos lavrados ou células já tira a janela de `sem_escala` ou `sem_previsao_escala` e permite consultar a régua. | Correto para a pergunta sobre previsão. A parcial conserva a previsão do dia. O carimbo sozinho, sem minutos ou células, continua insuficiente para `_preve`. (`app/folha/causas.py:47–70`, `app/chamados/juizes.py:494–504`, `app/docs/LEIS.md:97`) |
| `realizado_zero` | Os minutos previstos da parcial passam a abrir o ramo. Com uma ponta dispensada e outra pendente, `n_furo=0` e realizado zero já bastam para escrever “células ok”. | O zero de realizado tem sentido próprio. A pendência da ata continua indeterminada e a dispensa continua sem batida. A evidência atual e a pílula `nao_bate` exigem resposta no item 10.1. (`app/folha/causas.py:79–90`, `app/ponto/services/cartorio.py:970–983`, `app/escala/services/leitor_celula.py:173–203`, `app/folha/retrato_folha.py:283–285`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:131`) |
| `adesao_zero` | Uma ou mais parciais furadas podem completar `n_furo == n_prev`, mesmo com batida casada e sem órfãs. Uma parcial sem furo também pode quebrar a igualdade antiga. | A igualdade mede dias com algum marco apagado. Ela é insuficiente para afirmar “nenhuma batida” ou escolher `nao_bate`. Item 10.2. (`app/folha/causas.py:41–46`, `app/folha/causas.py:92–95`, `app/folha/retrato_folha.py:283–287`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:122`) |
| `sem_ancora` | A parcial pode passar a contar na evidência e levar a `escala_fase_nao_declarada`, se alcançar o ramo depois da régua e de `adesao_zero`. | Correto ler a fase já declarada na ata. A entrada nova expõe a precedência de `adesao_zero` no caso anterior. (`app/folha/causas.py:66–70`, `app/folha/causas.py:92–99`, `app/ponto/services/cartorio.py:763–779`, `app/escala/services/leitor_celula.py:546–553`, `app/docs/LEIS.md:73`, `app/docs/LEIS.md:97`) |
| `dias_trocados` e residual `falta_real` | O furo da parcial pode abrir `dias_trocados` com órfã na folga e aumentar o número na evidência. Sem órfã na folga, pode abrir `falta_real`. | A ata sustenta a existência dos fatos em cada dia. Um marco apagado com batida no mesmo dia não prova “previsto sem batida”, troca de dias ou falta do dia. O Retrato traduz as palavras para `folga` e `falta`. Item 10.2. (`app/folha/causas.py:100–108`, `app/folha/retrato_folha.py:278–287`, `app/docs/LEIS.md:122`) |

## 4. `missing` nas duas grades

- **Montador.** Na parcial aprovada com período, a posição antes `missing` cujo marco previsto cai dentro do período vira `missing=False`, `hora=None`, `status=None`, `dispensada=<tipo>`. Fora do período, a posição sem batida continua `missing=True` na grade viva. A integral limpa as posições. `sem_periodo` conserva as posições e segue como cadastro. O teto pertence à lavra. (`app/escala/utils.py:1290–1313`, `app/escala/utils.py:1341–1384`, `app/ponto/services/cartorio.py:1596–1608`, `app/docs/CORTES.md:478`)
- **Ata e leitor.** O cartório grava a dispensada com `acesa=True`, sem `luz`, e leva `dispensada`. Uma cobrada vencida e apagada tem `acesa=False` e volta como `missing=True`. Uma cobrada pendente tem `acesa=None` e volta como `missing=False`, sem hora, com `acesa_lavrada=None`. A ata agregada conserva `n_missing`, mas perde a identidade do marco. (`app/ponto/services/cartorio.py:626–627`, `app/ponto/services/cartorio.py:713–759`, `app/ponto/services/cartorio.py:970–983`, `app/escala/services/leitor_celula.py:170–233`)
- **Dado suficiente.** `ausencia_parcial_cobra_o_resto` basta para reconhecer o **dia** carimbado. `_miss` basta para contar dias com ao menos um `missing` na projeção lavrada. A afirmação de que houve batida, de que todas as células estão resolvidas ou de que o período está cadastrado exige ler os respectivos sinais já publicados. A ata sem carimbo fica fora da ampliação. O leitor transporta o carimbo da ata e não consulta a ausência atual para completar o passado. (`app/chamados/juizes.py:494–504`, `app/folha/causas.py:23–25`, `app/escala/services/leitor_celula.py:173–233`, `app/escala/services/leitor_celula.py:558–579`)

## 5. Leis herdadas

- **L-002, L-061 e L-099.** Ler a mesma autoridade e a lâmpada lavrada. Corrigir a divergência do leitor. Cadastro e batida têm tratamento pelo seu dono. (`app/docs/LEIS.md:60`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:124`)
- **L-006, L-088, L-089 e L-103.** O período é cadastro. Furo é marco em aberto. Falta exige dia previsto sem trabalho e sem justificativa. Ausência com efeito só alcança dia de trabalho. Zero de realizado sem par é zero declarado. Os cortes **COBERTURA-PARCIAL-PERIODO**, **COBERTURA-ABONO-DO-PERIODO** e **PARCIAL-BORDA-V2-2511** fixam a ida a cadastro sem horas, a virada pelo dia de início e a borda inclusiva do marco previsto. (`app/docs/LEIS.md:64`, `app/docs/LEIS.md:122–123`, `app/docs/LEIS.md:131`, `app/docs/CORTES.md:478`, `app/docs/CORTES.md:489`, `app/docs/CORTES.md:664`)
- **L-070, L-110, L-121 e L-124.** Caso que morde, resposta primeiro pela regra, reconstrução da competência aberta pela porta quando couber e horizonte para frente com passado em foto até fato novo. **SEM-SELO-CAUSA-ESPELHO-09** e **RESPOSTAS-TOPO-2710-1720** tratam de um precedente delimitado de causa/hash e vínculo de referência. (`app/docs/LEIS.md:99`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:144–147`, `app/docs/CORTES.md:468`, `app/docs/CORTES.md:471`, `app/docs/CORTES.md:521`)
- **L-092 e L-113 com DINHEIRO 2.** A distinção vigente é a guarda da competência, detalhada no item 8. (`app/docs/LEIS.md:127`, `app/docs/LEIS.md:160–161`)

## 6. Contrato de entrada e escala

Uma janela inclusiva de **um colaborador por competência**, pelo corte de sua empresa. O insumo é `grade_do_fechamento` → `grade_da_celula` → `CelulaDia.ata`. A régua é a `regua_classe` do vínculo de referência da janela. A unidade do resultado é **dia do turno**. Várias pontas apagadas somam um dia furado. Para a ampliação, entram `trabalho` e parcial reconhecida pelo predicado existente. Isentos saem antes da conta. `fora_envelope` e `fora_vinculo` ficam fora de `uteis`. Integral, folga, falta aprovada e `sem_celula` ficam fora de `prev`. A porta trata uma janela toda sem célula dentro do vínculo como sem resposta. (`app/folha/export.py:329–338`, `app/escala/services/leitor_celula.py:487–526`, `app/ponto/services/fechamento.py:1061–1064`, `app/ponto/services/fechamento.py:1289–1296`, `app/ponto/services/fechamento.py:1323–1345`, `app/folha/causas.py:10`, `app/folha/causas.py:23–46`, `app/chamados/juizes.py:494–504`)

A escala observada é empresas **2, 3 e 4**, competências **10–12/2026**, parciais carimbadas, fora os isentos. A empresa 3 e dezembro da empresa 4 tiveram universo vazio no recorte de causa. As faixas de pessoas são limites a partir dos subtotais mensais por empresa. A união exata, as atas sem carimbo, a distribuição das trocas por ramo e o dinheiro entregue estão **[nao verificado]**. Houve **zero** cruzamentos com TXT vigente nos dias publicados e o recorte de emissão sem data veio vazio. (`x_medida.txt:17–39`, `app/folha/export.py:668–706`)

## 7. Matriz RED

Montar a grade a partir da **ata real**, usando um cenário de escala, batidas e ausência como o teste de marco dentro/fora do período. Para o teto, passar pela lavra e pelo leitor. A população nominal da sonda foi agregada, então os cenários abaixo são reproduções de regra. Execução dos REDs e dos mutantes **[nao verificado]**. (`app/ponto/tests/test_cobparc_marco_no_periodo.py:124–204`, `app/ponto/services/cartorio.py:1596–1608`, `app/escala/services/leitor_celula.py:541–565`, `x_medida.txt:17–39`)

| RED | Entrada → resposta da regra | Mutante que cai |
|---|---|---|
| 1 | Normal completo + parcial aprovada com uma ponta dentro do período e outra vencida e apagada, sem veredito de escala → **2 previstos, 1 furo**, com a ponta descoberta identificada. O anexo propõe `falta_real`, que é a queda atual após incluir o dia. A palavra de apresentação depende de 10.2. (`app/ponto/tests/test_cobparc_marco_no_periodo.py:176–194`, `app/folha/causas.py:39–46`, `app/folha/causas.py:92–108`) | Restaurar filtro só por `trabalho`; excluir a parcial inteira ao ver uma dispensada. |
| 2 | Mesmo normal + ausência integral → **1 previsto, 0 furos**. Repetir com parcial isento → **0/0**, `sem_furo`. (`app/folha/causas.py:35–43`, `app/escala/utils.py:1380–1382`) | Admitir qualquer `ausencia`; passar pelo filtro antes de respeitar a isenção. |
| 3 | Parcial com entrada dispensada e saída sem luz, antes do teto e no instante inclusivo de vencimento → **1/0** antes, **1/1** no teto. Antes, pendência fica indeterminada e dispensa fica sem hora. A palavra de zero fica em 10.1. (`app/ponto/services/cartorio.py:925–955`, `app/ponto/services/cartorio.py:970–983`, `app/escala/services/leitor_celula.py:173–203`) | Contar `hora=None` como furo, ou tratar `acesa=None` como apagada. |
| 4 | Uma parcial com previsão lavrada, uma batida casada e outra ponta cobrada apagada, sem órfãs → **1/1**; existe batida e existe furo. Repetir com classe `FASE_INVERTIDA` → **1/1**, `escala_fase_deslocada`. (`app/folha/causas.py:13–20`, `app/folha/causas.py:56–70`, `app/folha/causas.py:92–95`, `app/docs/LEIS.md:122`) | Conservar a afirmação “nenhuma batida” pela igualdade dos dias; deixar `_preve` fora da ampliação; deslocar a precedência da régua. |
| 5 | Normal completo + parcial furada com `sem_ancora` lavrado → **2/1**, `escala_fase_nao_declarada`. Repetir sem `sem_ancora`, com órfã de folga e batida casada 

[truncado em 20000 de 27770 caracteres]

## 13/12 19:16 · sessao b27f690bd358 · - · - · origem=Ronald (tmux)

**E1.** Agrupar pela chave inteira de `CHAVE_DA_FAMILIA['batida']`, carregando todos os membros antes do corte por competência. A condição do índice e o fecho do fato servem a classificações distintas. O fecho exclui a batida retratada. `admin_decidiu_sem_ato` identifica candidatos a SILÊNCIO, incluindo a consulta separada sem data. `_grupos_fora`, `veto_de_competencia` e `horizonte_por_empresa` permitem ler as guardas do apply. O escritor `aplicar` exige transação e travas. [app/chamados/services/fio.py:1638](app/chamados/services/fio.py:1638) [app/chamados/services/fio.py:1874](app/chamados/services/fio.py:1874) [app/chamados/services/fio.py:2261](app/chamados/services/fio.py:2261) [app/chamados/management/commands/backfill_decisoes_pergunta.py:121](app/chamados/management/commands/backfill_decisoes_pergunta.py:121) [app/chamados/management/commands/backfill_decisoes_pergunta.py:175](app/chamados/management/commands/backfill_decisoes_pergunta.py:175) [app/chamados/management/commands/backfill_decisoes_pergunta.py:193](app/chamados/management/commands/backfill_decisoes_pergunta.py:193) [app/chamados/management/commands/backfill_decisoes_pergunta.py:389](app/chamados/management/commands/backfill_decisoes_pergunta.py:389)

**Retratada.** Para conversa persistida sem FK, `batida_origem_do_nascimento` e `recusa_batida_retratada` em uma cópia em memória medem a suspeita pelo contexto atual. A atribuição ao nascimento fica [nao verificado] porque o contexto da disputa pode receber outra batida. Na reabertura, `perguntas_corrigiveis` responde pela seleção usual. `fora_do_fato` responde pela exclusão terminal do lote. A trilha `DecisaoPergunta.ATOS_COM_FOTO`, considerando `es_da_ressuscitacao` e a temporalidade da retratação, dá evidência de escrita observada. O alcance efetivo de um novo pedido depende do escritor `reabrir_para_correcao`. [app/chamados/models.py:4258](app/chamados/models.py:4258) [app/chamados/services/fio.py:2114](app/chamados/services/fio.py:2114) [app/chamados/services/disputa_emissao.py:554](app/chamados/services/disputa_emissao.py:554) [app/chamados/juizes.py:1997](app/chamados/juizes.py:1997) [app/chamados/models.py:3846](app/chamados/models.py:3846) [app/chamados/models.py:3954](app/chamados/models.py:3954) [app/chamados/models.py:4699](app/chamados/models.py:4699) [app/chamados/models.py:4802](app/chamados/models.py:4802) [app/chamados/services/disputa_emissao.py:1663](app/chamados/services/disputa_emissao.py:1663)

## 13/12 19:16 · sessao 3f28bb77a496 · - · - · origem=Ronald (tmux)

**4. Admin.** O `JustificativaAdmin` herda o formulário genérico. Use `LogEntry` para localizar edição de `Status`, compare o último ato encontrado com `Justificativa.atualizado_em` e confronte com a auditoria `aprovar` e `mat_saida_retro`. A edição genérica registra campos alterados. O valor histórico, a aprovação em lote sem auditoria própria e o que ocorreu na hora do ato ficam [nao verificado]. O `post_save` genérico também aciona o cartório. (`app/ponto/admin.py:18`, `app/ponto/models.py:183`, `app/ponto/services/justificativa.py:251`, `app/ponto/services/justificativa.py:558`, `app/ponto/views.py:1875`, `app/ponto/views.py:1916`, `app/ponto/signals.py:188`)

Para contar o resíduo no retrato atual, use `invalidar_fechamento(..., somente_leitura=True)`. Um `derivado_em` anterior à edição de status fortalece o indício de invalidação faltante. Para origem viva, use `retencao_da_retratacao(ch, via_reconciliar=True)` sob `no_ato_de_aprovar(j.pk)`. `ch.reconciliaria()` consulta o mesmo juiz da transição, mas pede travas dentro de `atomic`. No protocolo anterior, `_gate_premissa_do_fechamento(registrar=False)` fornece só a resposta da premissa. O resultado da cerca e do resolver permanece [nao verificado]. (`app/ponto/services/fechamento.py:1963`, `app/ponto/models.py:468`, `app/chamados/reconciliador.py:433`, `app/chamados/reconciliador.py:593`, `app/chamados/models.py:686`, `app/chamados/models.py:762`, `app/chamados/models.py:784`)

**5. Reatar.** `perguntas_orfas_reatavies` delimita a entrada e `_derivar_chamado_destino` encontra o destino vivo. Passe o dia do fato da linha e do destino comprovado ao juiz em lote `dias_trancados`, no modo padrão que considera toque humano. Para HIST, c1 e c2, identifique separadamente a referência de contexto sobre a qual a porta tentaria operar. Conte trancas nos dias comprovados e referências de tranca em rótulo próprio. `resolvedora_valida` julga a legitimidade da costura. `pergunta_viva` e `pode_fechar` dão as respostas atuais dos juízes, com o fecho ainda dependente do estado pós-carimbo. (`app/chamados/reconciliador.py:1842`, `app/chamados/services/disputa_emissao.py:167`, `app/chamados/reconciliador.py:1924`, `app/chamados/juizes.py:1161`, `app/chamados/juizes.py:2563`, `app/chamados/models.py:2077`)

A chegada exata à escrita permanece [nao verificado]. O HIST executa costura e S128 dentro da cerca. A função de c1 chama `carimbar`, que aplica o estado em memória, julga e persiste. A de c2 chama o escritor de chamado e pode lavrar a célula ao preparar seu contexto. Essas funções ficam fora da execução da sonda. (`app/chamados/reconciliador.py:2002`, `app/chamados/reconciliador.py:410`, `app/chamados/models.py:3764`, `app/chamados/models.py:3791`, `app/chamados/reconciliador.py:892`, `app/chamados/reconciliador.py:1100`)

## 13/12 19:15 · sessao b26bff8067fd · - · - · origem=Ronald (tmux)

A sonda anterior promove a erro o aviso `tipo_marco_divergente`. O aplicativo fabrica `Exception(...)` como argumento de `registrar_engolido` e devolve seu veredito normalmente. O registro raspado omite a origem, então a causa daquela execução permanece [nao verificado]. Ignore apenas a dupla `('chamados.materializacao', 'tipo_marco_divergente')` no gancho, preservando as falhas reais e os estados de lista sem resposta. [app/chamados/services/materializacao.py:603](app/chamados/services/materializacao.py#L603) [app/core/observ.py:73](app/core/observ.py#L73) [x1_medicao.txt:125]

Cruze os dias previstos de colaboradores com zero `Batida` bruta na janela civil com as linhas `sem_porta` de `censo_alcance`, de tarefa conhecida e lista respondida. Onde `cxr_lavrado()(cid, ini)` é `None`, pergunte a `InsumosDoDono.dono` com `sem_motor=True`. Se continuar sem resposta, repita com os mesmos insumos e o espelho real. Conte `CADASTRO` como dono encontrado. `ESTRUTURA` é a resposta residual e o vigia mantém esse caso no beco. Preserve na partição as empresas guardadas, lista sem resposta, cobertura sem divergência e falha do motor. [app/escala/alimentacao.py:373](app/escala/alimentacao.py#L373) [app/ponto/services/cxr_na_lista.py:66](app/ponto/services/cxr_na_lista.py#L66) [app/ponto/services/cxr_na_lista.py:165](app/ponto/services/cxr_na_lista.py#L165) [app/chamados/services/vigia_fio.py:576](app/chamados/services/vigia_fio.py#L576) [app/chamados/services/vigia_fio.py:689](app/chamados/services/vigia_fio.py#L689) [app/ponto/management/commands/e6_oraculo.py:182](app/ponto/management/commands/e6_oraculo.py#L182)

## 13/12 19:12 · sessao db881ee5b563 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: decidir o alcance da fatia, que tem zero caso medido elegível pelo horizonte | onde: x_aval.txt:2

### 1. Os oito casos medidos

Valores em minutos. As faixas estão na ordem HE50/HE100. As datas são de 2026. `x_casos_medidos.txt:2`–`:9` · `app/ponto/motor_calculo_v2.py:3308`

| Comp. | Emp. | Colab. | Dia | Previsto | Versão HE | Bases dos pares | Faixas por par → por jornada | Δ min | Fonte |
|---|---:|---|---|---:|---|---|---|---:|---|
| 08 | 2 | col278 | 24/07 | 420 | `None` | 132,7 + 300,9 | 0/0 → 13,5/0 | +13,5 | `x_casos_medidos.txt:2` |
| 08 | 2 | col442 | 19/08 | 720 | `None` | 130,3 + 659,3 | 0/0 → 69,6/0 | +69,6 | `x_casos_medidos.txt:3` |
| 09 | 2 | col570 | 22/08 | 720 | 1 | 712,4 + 718,1 | 0/0 → 120/590,5 | +710,5 | `x_casos_medidos.txt:4` |
| 09 | 2 | col820 | 03/09 | 660 | 1 | 151,4 + 660 + 0 | 0/0 → 120/31,4 | +151,4 | `x_casos_medidos.txt:5` |
| 09 | 3 | col876 | 13/09 | 660 | 1 | 668,4 + 240 | 0/0 → 120/100,4 | +220,4 | `x_casos_medidos.txt:6` |
| 10 | 2 | col599 | 16/10 | 660 | 4 | 335,7 + 337,7 | 0/0 → 13,4/0 | +13,4 | `x_casos_medidos.txt:7` |
| 10 | 2 | col788 | 30/09 | 420 | 4 | 57,4 + 1.018 | 120/418 → 120/475,4 | +57,4 | `x_casos_medidos.txt:8` |
| 10 | 2 | col992 | 16/10 | 660 | 4 | 485,2 + 656,3 | 0/0 → 120/301,5 | +421,5 | `x_casos_medidos.txt:9` |

A sonda comparou HE do **12x36** por par e por jornada em **113 dias com 2+ pares**, distribuídos em 26/33/31/16/7 nas comps. 08–12. Nas comps. **11 e 12**, examinou 16 e 7 dias, com **zero diferença** nessa comparação. Jornada estendida, noturno, corte por duração, banco, reflexo em DSR, efeito gravado e cobertura dos demais motores por essa sonda ficam [nao verificado]. `x_casos_medidos.txt:1`–`:12` · `app/docs/RELATO.md:3830`

### 2 e 5. Divergências que voltam ao Ronald

1. **A fatia fica só com aviso e prova histórica ou passa a cobrir uma classe de casos com evidência elegível desde 11/2026?** **A)** Fechar a entrega como aviso e prova histórica. **B)** Autorizar um recorte funcional por classe e medir essa classe desde 11. O objetivo restringe a fatia aos oito casos, e o veto deixa os oito na regra antiga. Efeito literal **08**: aviso ao DP de 83,1 min. **09**: gravado intacto, devido em memória na Pauta DP de 1.082,3 min. **10**: aviso ao DP de 492,3 min. **11 e 12**: zero caso medido com delta para a fatia. O recorte serve ao aviso histórico e deixa vazia a entrega funcional anunciada. `x_aval.txt:2`–`:3` · `x_casos_medidos.txt:10`–`:12` · `app/docs/RELATO.md:3682`–`:3683`, `:3830`

2. **A cura da HE do 12x36 fica no v6 da PAR ou segue em entrega própria?** **A)** Preservar no v6 o adendo HE-12X36-1212-1530 com C37. **B)** Transferir expressamente a entrega para **HE-12X36-DOIS-PARES**, com o mesmo horizonte e portões. O aval vigente exige versão nova desde 11, devido da 09 em memória, Pauta por rubrica e impacto de 09 e 11. A cópia já seleciona a versão 6 por competência e desconta o previsto uma vez por jornada no ramo novo. A sonda com zero delta em 11 e 12 não elimina essa obrigação. `app/docs/PROMPTS.md:3839`–`:3840` · `app/docs/BACKLOG.md:2426` · `app/ponto/services/cartorio.py:163` · `app/ponto/motor_calculo_v2.py:848`, `:3315`, `:3331` · `x_contrato_v5_2.md:190`

3. **A entrega da lei de 23/11 e do C9 fica no v6 para as classes que ela alcança ou segue em fatia própria antes do pouso?** **A)** Preservar essa entrega no v6, inclusive nos leitores exigidos pelo PAR-POUSO. **B)** Dar-lhe fatia explícita e condicionar o pouso à entrega. A lei de 23/11 mantém antecipação e prorrogação na jornada, preserva o separador de cada classe, troca o corte `previsto + 4 h` pelo sinal C9 e conserva o teto de 26 h. Os oito deltas de HE não medem essa classe. O PAR-POUSO é compatível com preservar 08–10 e avisar os cinco da 08/10. A volta geral à main precisa preservar também o C9 vindo do juiz do turno em todos os leitores, exigência que o PAR-POUSO mantém. `app/docs/PROMPTS.md:2852`, `:3667`, `:3859` · `app/docs/RELATO.md:133`, `:3682` · `app/docs/LEIS.md:146` · `x_aval.txt:2`

### 3 e 4. Contagem e a6

- **18** é a soma dos bloqueios dos laudos **A (11) + B (7)**. Nessa soma ficaram fora **C1–C5** e o segundo vermelho da suíte, o **riscado**. A triagem tira **A6/C1**, reúne **A11/B1/B2** e **B3/C3**, conta **C4** uma vez e acrescenta o riscado. O v6 deve classificar **os 19 itens da lista única**, mantendo as **oito linhas de fila** rastreáveis. `x_laudo_a.md:1` · `x_laudo_b.md:1` · `x_laudo_c.md:1` · `x_triagem.md:5`–`:7`, `:11`–`:40` [nao verificado]
- **a6 confere.** Na cópia, a troca confirmada pelos dois juízos vem primeiro. Sem ela, o ramo de feriado herda com vão `< 6 h`. No exemplo da troca, são **240 min em D e 240 em D+1**. A ordem coincide com a **L-132** e com o corte de herança do feriado. O laudo atribui a mesma ordem à main pelo diff anexado. A main atual, de forma independente, fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2799`–`:2813` · `app/ponto/tests/test_par_pelo_turno_p1.py:442` · `app/docs/LEIS.md:155` · `app/docs/CORTES.md:658` · `x_laudo_a.md:17`

### 6. Donos e outros achados

- **HE e reflexo de DSR a menor por descontar o previsto em cada par** têm dono em **HE-12X36-DOIS-PARES**. O BACKLOG registra exposição na sombra de **25 dias/11 colabs na 09** e **12 dias/9 colabs na 11**. Exposição e delta financeiro são medidas distintas. O **noturno zerado em trecho fechado de turno aberto** tem dono em **NOTURNO-NAO-APURADO**. O **recorte do Partido de 43 min num par de 11** nasceu na PAR e fica na PAR, com retirada do delta ou cura segundo o recorte decidido. Gravação em produção dos demais defeitos dos laudos [nao verificado]. `app/docs/BACKLOG.md:2426`, `:2120` · `app/docs/RELATO.md:1426` · `app/docs/PROMPTS.md:3682` · `x_triagem.md:7`
- O veto à escrita **pela PAR** preserva o gravado deste pouso. Um veto **genérico** contrariaria a L-113, que admite recálculo fora da guarda, e a L-124, que preserva o tratamento de fato novo. A igualdade com a main em 4d/5 vale como controle de compatibilidade. A certificação continua pela bateria da regra, com DIFF de impacto. Lista existente ao DP, inteira verde e opus final são compatíveis com o rito conferido. `app/docs/LEIS.md:147`, `:159`–`:161` · `CLAUDE.md:163`–`:172` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` · `.claude/skills/validacao-do-calculo/SKILL.md:14` · `.claude/skills/cura-e-selos/SKILL.md:44` · `x_aval.txt:3`–`:5`

## 13/12 19:11 · sessao b1a4e0f7aff5 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 6 | proximo: corrigir o classificador da causa parcial e fechar os recortes pendentes | onde: app/folha/causas.py:41

A entrada em **OBRA** está demonstrada para o diagnóstico de causa em `COBPARC-FUROS-LEITOR-PARCIAL`. Há também um caso corrigível para lista do DP em `RETRATADA-CONVERSA-E-REABRIR`. Os outros seis itens precisam medir o efeito que decidiria a entrada. Usei a cópia no diretório indicado, em leitura. A identidade Git do hash e a execução dos REDs estão [nao verificado]. (`CLAUDE.md:233–238`, `x1_medicao.txt:17–39`, `x1_medicao.txt:66–75`)

A sonda cobre as empresas visíveis em operação 2, 3 e 4, nas janelas de 10–12/2026. Conto dias como pares **colaborador × dia do turno**. Onde só existe `data_evento`, reporto referências. O mesmo PK pertence a uma empresa no snapshot do bloco. Para unir meses, uso o maior subtotal mensal de cada empresa como piso e a soma dos subtotais como teto. O total exato exige a união dos PKs. A sonda publica `universo vazio` separadamente e, se o bloco falha, não publica suas contagens parciais. (`x1_medicao.txt:3–125`, `x2_sonda.py`, `app/colaboradores/queries.py:78–87`, `app/colaboradores/models.py:319`, `app/chamados/services/vigia_fio.py:282–292`, `app/ponto/janelas.py:64–83`)

**Exportação.** O zero reportado nos recortes com dados é o cruzamento com **TXT vigente pelo K6**. Dinheiro errado já exportado está **[nao verificado] nos oito itens**. A prova exigiria ligar colaborador, competência e rubrica ao TXT efetivamente entregue, recuperar os fatos da época e comparar o valor entregue com o devido pela porta real em leitura. A L-113 rege fora da guarda e a DINHEIRO 2 rege dentro dela. O recorte pedido termina na conferência e na Pauta DP. (`app/folha/export.py:668–706`, `app/folha/haiku_export.py:76–101`, `app/docs/LEIS.md:160–161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:29–44`)

### 1. COBPARC-AUSENCIA-CALA-DOIS-JUIZES — FALTA MEDIR

- **Mediu a divergência dos leitores.** O universo tem **51 dias**, com ausência parcial vencedora para cobrança. A usa `ausencia_cobre` e B usa `_celula_furada`. Ficaram fora as integrais, as parciais que perderam a precedência e o efeito nas portas de emissão, lista e reabertura. A empresa 3 inteira e a empresa 4 em dezembro vieram vazias. `a_cala_b_sem_resposta` teve zero no universo publicado. Ainda há 16 dias sem qualquer rótulo de resultado, pois a sonda não publica todas as combinações de A/B. (`x1_medicao.txt:3–16`, `x2_sonda.py`, `app/ponto/turnos.py:2608–2655`, `app/chamados/services/materializacao.py:60–87`, `app/chamados/juizes.py:525–588`)
- **Contagem.** A cala e B acusa em **8–11 colaboradores, 12 dias**. Ambos calam em **5–8 colaboradores, 10 dias**, com **0** sob o predicado específico de prova apagada no rótulo de ausência. B cala e A não em **5–11 colaboradores, 13 dias**. A união de colaboradores desses ramos não sai das contagens. **0 dias em entregue** nos recortes publicados. (`x1_medicao.txt:3–16`, `app/chamados/juizes.py:506–588`, `app/folha/export.py:668`)
- **Lei e entrada.** A divergência é estrutural. O aval manda A ler `ausencia_explica_o_dia_inteiro`. Parcial sem horas segue para a lista de cadastro e o #23109 entregue segue para Pauta DP, com zero reabertura. Os **8–11** são exposição ao ramo que o ajuste de A pode mudar. Decide a união dos colaboradores cujo resultado **na porta** muda após as guardas de lista, emissão e reabertura. Para conferir dinheiro, falta demonstrar qual efeito atravessou essas guardas e chegou a uma rubrica entregue. (`app/docs/PROMPTS.md:1984`, `app/docs/CORTES.md:478`, `app/docs/LEIS.md:60,97,147`, `app/chamados/services/disputa_emissao.py:848–859,936–959,1961–2022`)

### 2. COBPARC-FUROS-LEITOR-PARCIAL — OBRA no classificador de causa

- **Mediu a causa diretamente.** Nas grades de 52 dias parciais carimbados, fora os isentos, a sonda mudou somente `tipo_dia` de uma linha por vez. O classificador omitiu dia previsto em **17–36 colaboradores, 52 dias**, omitiu furo nominal em **11–22 colaboradores, 23 dias**, e mudou a palavra da causa em **5–8 colaboradores, 8 dias**. Os grupos se sobrepõem. Houve **0 dias em entregue**. O recorte de causa veio vazio na empresa 3 e na empresa 4 em dezembro. Atas sem carimbo de parcial ficaram fora. (`x1_medicao.txt:17–39`, `x2_sonda.py`, `app/escala/services/leitor_celula.py:541–565`, `app/folha/causas.py:28–46`)
- **Emissão sem data ficou sem medida.** Os nove recortes vieram vazios. A sonda exige motivo datado sem texto com data e que o `ref` interno coincida com um dia parcial furado. Sem batida de referência resolvida pelo juiz, a disputa cai fora antes da contagem. O leitor ainda aceita somente `tipo_dia == 'trabalho'`. A sonda também não mede defasagem do `FuroDiario` gravado nem exercita `simular_dia` e `veredito_celula`. Os leitores principais de furos e indicadores já incluem o resto da parcial. (`x1_medicao.txt:17–39`, `x2_sonda.py`, `app/chamados/services/disputa_emissao.py:47–92,354–376`, `app/escala/services/furos_diarios.py:34–51`, `app/inteligencia/calculadores.py:42–73,141–159`, `app/ponto/services/simular_dia.py:11–23`, `app/ponto/services/veredito_celula.py:395–401`)
- **Lei, número decisório e dinheiro.** L-002, L-061 e L-099 mandam ler a mesma ata. O diagnóstico perde um furo nominal já apurado, em **10 colaboradores distintos só na empresa 2 em novembro**. Esse piso sozinho passa a entrada. A troca da palavra da causa, em 5–8 pessoas, é um efeito adicional. Os dados demonstram erro no diagnóstico calculado. Para provar erro financeiro, falta ligar esse diagnóstico a uma diferença em rubrica entregue. (`x1_medicao.txt:21`, `CLAUDE.md:233–238`, `app/docs/LEIS.md:60,97,124`, `app/folha/causas.py:39–46`, `app/ponto/services/fechamento.py:1323–1331`)
- **Menor diff.** Em `app/folha/causas.py:39–43`, incluir no conjunto `prev` o dia que `ausencia_parcial_cobra_o_resto` reconhece. Usar a projeção de `missing` da grade para o furo nominal. A ata é escrita pelo cartório e transportada pelo leitor da célula. O fechamento escreve `causa_espelho`, que alimenta a lista do fechamento e o Retrato. O diff fica no classificador e em `app/folha/tests/test_causas.py:62`. Padrão **Single Source of Truth**, com zero juiz novo. (`app/chamados/juizes.py:494–504`, `app/ponto/services/cartorio.py:801–802`, `app/escala/services/leitor_celula.py:173–203,558–565`, `app/ponto/services/fechamento.py:1323–1328,1363–1370,1413`, `app/ponto/services/fechamento_lista.py:126`, `app/folha/retrato_folha.py:1153–1174`, `app/docs/GLOSSARIO.md:11`)
- **REDs e mutantes.** Dia normal completo + parcial com saída descoberta e apagada, sem veredito de régua → **2 previstos, 1 furo, `falta_real`**. Mutante restaura o filtro só por `trabalho`. Dia normal completo + ausência integral → **1 previsto, 0 furos**. Mutante admite qualquer `ausencia`. Parcial com um marco dispensado e a outra ponta ainda pendente → **1 previsto, 0 furos**. Mutante conta lâmpada pendente sem marca como apagada. O último RED deve montar a grade a partir da ata, para observar a semântica de `missing` na origem. (`app/folha/causas.py:23–46,79–105`, `app/folha/tests/test_causas.py:62–79`, `app/ponto/services/cartorio.py:970–983`, `app/escala/services/leitor_celula.py:173–203`)
- **Arquivos em voo.** Os dois arquivos do diff ficam fora dos caminhos identificados na cópia para **PAR-PELO-TURNO**, **LOST-UPDATE-AUSENCIA**, **DP-LOTE-SEM-TRAVA**, **ESPURIA-TELA-RETRATADA-UM-JEITO**, **RC1-1-AUSENCIA-SEM-COMPROVANTE** e **O143**. Há vizinhança de leitura com a futura fatia de Retrato/PDF da PAR. A interseção com os diffs integrais fora da main está [nao verificado]. (`app/docs/BACKLOG.md:768,1592,2160,2268,2488,2665,3323–3325`)

### 3. E1-DUPLICATA-SOBRE-RETRATADA — FALTA MEDIR

- **Mediu o cruzamento no acervo publicável.** São **32 perguntas, 8–13 colaboradores, 21 referências e 0 dias do turno**, em 2 e 3, novembro e dezembro. Entre elas houve **0 duplicadas, 0 colisões 0053, 0 `admin_sem_ato` e 0 interseções**, com **0 referências em entregue**. Outubro e a empresa 4 vieram vazios. A sonda agrupa as retratadas antes de publicar, então uma irmã sem data pode marcar o grupo de uma linha com referência. Um grupo inteiro sem referência publicável desaparece da saída. Também ficam fora conversas, vias fora do fato e membros da chave que o leitor de retratadas exclui. A aplicação da migration no ambiente está [nao verificado]. (`x1_medicao.txt:40–65`, `x2_sonda.py`, `app/chamados/services/fio.py:2401–2425`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:24–46`)
- **Lei e entrada.** Pelo aval E1, tirar a retratada do fecho do fato é correto. A 0053 julga a chave do índice no horizonte e o dry exige um fecho com duas linhas. O backfill ainda pode gravar `SILENCIO` a partir de `sem_ato`. Falta lei para o mérito entre, por exemplo, duas linhas históricas da mesma retratada, uma respondida e outra só com carimbo legado. O **0** baixa a hipótese no acervo publicado. Para decidir o item inteiro, contar a união de colaboradores com grupo histórico duplicado ou elegível à escrita, tomando toda a chave e declarando um balde sem data. Para dinheiro, falta ligar grupo ou ato a uma rubrica efetivamente entregue. (`app/docs/PROMPTS.md:1986–1989`, `app/chamados/services/fio.py:2428–2436,2470–2508`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:121–135,328–365`, `CLAUDE.md:233–238`)

### 4. RETRATADA-CONVERSA-E-REABRIR — CADASTRO/LISTA no caso medido

- **Mediu corrigibilidade.** A consulta pegou perguntas persistidas, respondidas com texto, data de referência e origem fora da apuração. Encontrou **1 colaborador, 1 referência, 0 dias do turno e 0 referências em entregue**, na empresa 2 em novembro. A linha é corrigível e tem `conversa=False`. Os outros oito recortes vieram vazios. Ficaram fora conversas sem FK de origem, tentativas de nascimento, linhas sem data e a chegada efetiva ao escritor por chamada direta. (`x1_medicao.txt:66–75`, `x2_sonda.py`, `app/ponto/turnos.py:3001–3028`, `app/chamados/juizes.py:1812–1821,1997–2001`)
- **Lei e entrada.** O aval exige recusa declarada `batida_retratada`. O chamador pode perder a origem no fallback para conversa, enquanto a seleção de correção admite a pergunta sem carimbo e o escritor pode fotografar e limpar a resposta. São caminhos de defeito. O **1** autoriza só listar o caso medido para conferência do DP. A frequência de nascimentos e das reaberturas que chegam à escrita fica [nao verificado]. Para subir a obra, medir a união dessas duas portas. Para dinheiro, falta provar a escrita, o efeito no fechamento e a rubrica entregue. (`app/docs/PROMPTS.md:1986`, `app/chamados/services/disputa_emissao.py:394–462,1696–1751`, `app/chamados/juizes.py:1729–1733`, `CLAUDE.md:233–238`)

### 5. JUSTIFICATIVA-ADMIN-FORA-DA-PORTA — FALTA MEDIR

- **Mediu sintomas das aprovadas.** Houve **405 dias de aprovadas**. São **0** sem autor ou instante e **0** com origem viva sem retenção nesse leitor. As origens vivas somam **5–7 colaboradores, 7 dias**, todos retidos pela guarda atual. **0 dias em entregue**. Dezembro veio vazio nas três empresas. O bloco não identifica quem mudou o status pelo Django Admin, o estado das guardas na hora da aprovação nem a invalidação do fechamento. Também não executa a cadeia inteira do encerramento. (`x1_medicao.txt:76–90`, `x2_sonda.py`, `app/ponto/admin.py:18–22`, `app/chamados/reconciliador.py:433–466`, `app/ponto/services/justificativa.py:37–68,225–273`)
- **Lei e entrada.** A retenção atual por irmã ou justificativa pendente é correta. A edição de aprovação pelo admin genérico é um escritor fora da porta, contra L-007 e o aval que põe aprovação e tentativa de encerrar origem no mesmo atomic. Decide o número de colaboradores com aprovação atribuível ao admin genérico e efeito de porta faltante, como invalidação ou encerramento que passaria pelas guardas. O zero dos sintomas publicados não mede essa procedência. Para dinheiro, falta comparar o fechamento que alcançou o TXT com o devido após a aprovação regular. (`app/docs/LEIS.md:65`, `app/docs/BACKLOG.md:952,1229`, `app/ponto/admin.py:18–22`, `app/ponto/services/justificativa.py:225–273`, `app/ponto/services/fechamento.py:871–881`)

### 6. REATAR-ESCREVE-EM-DIA-TRANCADO — FALTA MEDIR

- **Mediu tranca em candidatas, antes do ato.** São **2.919 órfãs reatáveis, 100–239 colaboradores e 906 dias**. Houve **0 colaboradores e 0 dias** com o dia da pergunta trancado nesse recorte. Houve um destino vivo derivado, de **1 colaborador e 1 dia**, destrancado. **0 dias em entregue**. A empresa 4 veio vazia e só a empresa 2 em novembro teve destino vivo no recorte. A sonda não percorreu HIST, `c1` e `c2` até as escritas. Um destino sem dia comprovado é enviado ao juiz como `None`, e a linha sem dia e sem referência sequer entra na publicação. (`x1_medicao.txt:91–115`, `x2_sonda.py`, `app/chamados/juizes.py:1161–1191`, `app/chamados/reconciliador.py:1842–1863,1890–2028`)
- **Lei e entrada.** L-051 e o corte posterior preservam a história e calam pela leitura da tranca, com retorno ao destrancar. O HIST legado ainda pode tentar costura e fecho, e o `c1` pode tentar carimbar quando C6 cala pela própria tranca. A cerca de competência entregue responde a outra pergunta. Decide o número de colaboradores que chegariam a carimbo, costura, reemissão ou fecho com tranca viva **no dia efetivo da escrita**, considerado o toque humano. Para dinheiro, falta alcançar a escrita e demonstrar que ela alterou uma rubrica entregue. (`app/docs/LEIS.md:94`, `app/docs/CORTES.md:379,523`, `app/docs/PROMPTS.md:1338`, `app/chamados/reconciliador.py:403–418,930–939,1947–2028`, `app/chamados/juizes.py:1161–1172`)

### 7. C6-TETO-MARCO-PENDENTE — FALTA MEDIR

- **O universo inteiro veio vazio.** O bloco só admite pergunta datada de marco, sem conversa, ligada a célula que acusa e tem pendência gravada. Só testa a borda do teto nas candidatas com a própria ponta pendente sem luz e já vivas em `AGORA`. Ficaram fora episódios cuja ata já mudou, células sem acusação, perguntas sem vínculo com célula e a própria porta do carimbo. **Colaboradores, dias e quantos em entregue [nao verificado].** (`x1_medicao.txt:116–124`, `x2_sonda.py`, `app/chamados/juizes.py:1039–1107,1630–1709`, `app/chamados/models.py:3764`)
- **Lei e entrada.** A ata mantém pendente como indeterminado. L-061 e o teto temporal exigem instante ou fato encerrado para tratar a ponta como prova. O C6 pode manter viva a pergunta pelo veredito acusador da célula, comportamento que tem teste explícito. A lacuna é a ação oferecida quando, por exemplo, a entrada já acusa e só a saída noturna perguntada ainda está antes do teto. Decide o número de colaboradores com **ação prematura apoiada nessa saída**. Para medir, observar ata, juiz e porta antes, no limite inclusivo e depois, com os fatos de cada instante. Para dinheiro, falta demonstrar que a ação passou e alterou uma rubrica do TXT. (`app/docs/LEIS.md:97`, `.claude/skills/ponto-e-escala/SKILL.md:11–12`, `app/docs/PROMPTS.md:1387`, `app/ponto/marcos.py:117–133`, `app/ponto/services/cartorio.py:925,970–983`, `app/chamados/tests/test_o261_pergunta_viva_teto.py:52–81`)

### 8. CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA — FALTA MEDIR

- **O bloco falhou com `Exception`.** A etapa, a causa, os colaboradores, os dias e o cruzamento com entregue estão [nao verificado]. A busca pretendida parte de dia previsto e zero **batidas brutas na janela civil**, deixando fora quem tem só batida retratada ou uma marca em outro dia da mesma janela. Para o beco, usa `sem_porta` no universo de dias retidos do vigia. O censo explícito exclui empresas guardadas e pode registrar `sem_porta` por falta de resposta da lista. `limite=0` preserva as linhas `sem_porta`. (`x1_medicao.txt:125`, `x2_sonda.py`, `app/escala/alimentacao.py:373`, `app/ponto/turnos.py:3001–3028`, `app/chamados/services/vigia_fio.py:524–538,571–590,629–635,689–712`)
- **Lei e entrada.** A lavra hoje parte de `Batida`. O leitor distingue chave ausente (`None`) de chave coberta sem divergência (conjunto vazio). Preservar essa distinção é correto. L-040 e L-099 mandam lista/PDF comum e dono pela autoridade. Falta corte sobre ampliar a lavra para, por exemplo, um trabalhador previsto, sem batida na janela, retido e sem dono pelos demais insumos. Decide o número de colaboradores **em beco real** que ganham dono com leitura bem-sucedida do motor. A remedição precisa publicar o denominador, distinguir falha da lista e da lavra e contar a interseção entre beco e resposta do motor. Para dinheiro, falta demonstrar o efeito na retenção ou liberação e conferir a rubrica entregue. (`app/ponto/services/cxr_na_lista.py:47–79,111–148,165–185`, `app/ponto/management/commands/e6_oraculo.py:182–195`, `app/docs/LEIS.md:90,124`, `app/docs/CORTES.md:614`, `app/docs/PROMPTS.md:1978`)

| Item | Colaboradores | Dias | Veredito |
|---|---:|---:|---|
| COBPARC-AUSENCIA-CALA-DOIS-JUIZES | 8–11 em A cala/B acusa | 12 nesse ramo | FALTA MEDIR · `x1_medicao.txt:3–16` |
| COBPARC-FUROS-LEITOR-PARCIAL | 17–36 com previsto omitido, 11–22 com furo nominal omitido | 52 com previsto omitido, 23 com furo nominal omitido | OBRA na causa · `x1_medicao.txt:17–39` |
| E1-DUPLICATA-SOBRE-RETRATADA | 0 no cruzamento publicado, 8–13 no universo publicado | 0 dias de turno, 21 referências no universo | FALTA MEDIR · `x1_medicao.txt:40–65` | [nao verificado]
| RETRATADA-CONVERSA-E-REABRIR | 1 corrigível | 0 dias de turno, 1 referência | CADASTRO/LISTA no caso medido · `x1_medicao.txt:66–75` |
| JUSTIFICATIVA-ADMIN-FORA-DA-PORTA | 0 nos sintomas de quebra, 5–7 com origem viva retida | 0 nos sintomas de quebra, 7 com retenção | FALTA MEDIR · `x1_medicao.txt:76–90` |
| REATAR-ESCREVE-EM-DIA-TRANCADO | 0 com tranca nos dias testados, escritas [nao verificado] | 0 trancados nos dias testados, escritas [nao verificado] | FALTA MEDIR · `x1_medicao.txt:91–115` |
| C6-TETO-MARCO-PENDENTE | [nao verificado] | [nao verificado] | FALTA MEDIR · `x1_medicao.txt:116–124` |
| CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA | [nao verificado] | [nao verificado] | FALTA MEDIR · `x1_medicao.txt:125` |

## 13/12 19:09 · sessao 52f91a450dbf · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: vermelho | proximo: reproduzir o timeout parcial e corrigir a leitura no forno do selo | onde: bin/tests/test_censo_antes_da_vaga.sh:536

1. **Selo e protocolo.** O selo é `test_censo_antes_da_vaga.sh`, da obra `SELOS-CANON-I1`. O executor é o **forno**, um Python persistente por lote. Ele atende o CLI no controle e nos mutantes e também recebe operações `:mao`. O canal `0` é o padrão das chamadas em série. A mensagem `EXECUTOR (forno)` sai do Bash, em `_forno_cai`. [bin/tests/test_censo_antes_da_vaga.sh:219](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:219), [bin/tests/test_censo_antes_da_vaga.sh:346](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:346), [bin/tests/test_censo_antes_da_vaga.sh:506](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:506), [app/docs/BACKLOG.md:812](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/app/docs/BACKLOG.md:812)

   `_pede` incrementa o contador do canal, monta a senha `0.40`, grava o pedido com campos separados por NUL e manda o byte `0` no FIFO de pedidos. O Python abre o arquivo do canal, exige a próxima senha exata e devolve `senha rc\n` no FIFO do canal. Para o CLI, devolve após colher o filho. `0.40` é **canal 0, pedido 40**. `.40` é o `id` que o Bash leu, compatível com a mesma senha sem o primeiro byte. Como a mensagem saiu depois da validação do `rc`, o restante da linha ainda continha um `rc` numérico. O log prova a divergência textual. A chegada de uma resposta de outro pedido e os argumentos exatos do pedido 40 ficam [nao verificado]. [bin/tests/test_censo_antes_da_vaga.sh:409](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:409), [bin/tests/test_censo_antes_da_vaga.sh:439](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:439), [bin/tests/test_censo_antes_da_vaga.sh:529](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:529)

2. **Origem e duplicação.** Pelo diff fornecido em x3, o selo e seu forno já vinham da base. A alteração da `.claude/skills/codex-e-agentes/SKILL.md` aparece em x1 como o motivo para acionar a bateria de host, que percorre os `test_*.sh` da candidata. O bloco em x1 é da **mesma execução, impressa duas vezes**. O seletor escreve em `.porque`, `suite.sh` imprime esse arquivo ao falhar e `volta_intermediaria.sh` imprime o mesmo arquivo ao retomar. A comparação independente com o pai e a reprodução nele ficam [nao verificado]. [bin/suite_impacto.py:199](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/suite_impacto.py:199), [bin/suite_impacto.py:296](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/suite_impacto.py:296), [bin/suite_impacto_host.sh:5](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/suite_impacto_host.sh:5), [bin/suite.sh:272](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/suite.sh:272), [bin/volta_intermediaria.sh:44](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/volta_intermediaria.sh:44)

3. **Corrida.** A janela está em `read -r -t 1 id rc`. Se a leitura consumir `0` e vencer antes do `\n`, o laço repete o `read` sem guardar o fragmento. A tentativa seguinte lê `.40` e o `rc`, e a comparação derruba o executor. Essa sequência depende do instante em que vence o prazo de 1 segundo e é possível com um único leitor, mesmo com a resposta escrita em um só `os.write`. O instante exato do corte, a carga do host e a contribuição do paralelismo naquela rodada ficam [nao verificado]. [bin/tests/test_censo_antes_da_vaga.sh:409](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:409), [bin/tests/test_censo_antes_da_vaga.sh:536](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:536)

4. **Cura mínima na origem.** Em `_pede`, ler com `IFS= read -r -t 1` para uma variável de fragmento, acumular os bytes devolvidos a cada tentativa e só separar `id` e `rc` ao completar a linha. Manter o limite de espera, a checagem de vida do forno e a validação da senha. O arquivo é da `SELOS-CANON-I1` e cai na `JUIZ-FECHADA` porque o selo nomeia `disjuntor.py`, `hook_stop_fila1.py` e `codex_pergunta.sh`. [bin/tests/test_censo_antes_da_vaga.sh:536](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:536), [bin/tests/test_censo_antes_da_vaga.sh:25](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:25), [bin/codex_pergunta.sh:312](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/codex_pergunta.sh:312), [app/docs/BACKLOG.md:812](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/app/docs/BACKLOG.md:812)

5. **RED e mutante.** Exercitar `_pede` no canal 0 com contador em `39`. Usar uma barreira para forçar a primeira leitura a consumir `0` e devolver timeout com esse fragmento. Só então liberar `.40 0\n`. O código atual deve emitir o erro de senha e sair `1`. Com a cura, deve aceitar `0.40` e pôr `0` em `_PRC`. O mutante descarta o fragmento quando a leitura vence e deve reproduzir a mesma queda. `SO_CASOS` sozinho passa ao largo desse teste, pois sai antes de acender o forno. Execução do RED [nao verificado]. [bin/tests/test_censo_antes_da_vaga.sh:529](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:529), [bin/tests/test_censo_antes_da_vaga.sh:2201](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:2201)

6. **Unidades sem julgamento.** Só a unidade 14, `controle casos_linha`. `_forno_cai` remove `forno.vale` e sai `1`. Se a falha veio de um subshell, `_familia` propaga a queda ao ver a marca ausente. O lote 3 sai antes de fechar a unidade e publicar sua declaração final. O pai registra essas duas falhas, a falta do recibo da unidade 14 e a anti-vacuidade. Em x1, as outras 183 unidades têm recibo correspondente. Os `mutante … VERMELHO` são quedas esperadas dos mutantes. [bin/tests/test_censo_antes_da_vaga.sh:140](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:140), [bin/tests/test_censo_antes_da_vaga.sh:516](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:516), [bin/tests/test_censo_antes_da_vaga.sh:2195](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:2195), [bin/tests/test_censo_antes_da_vaga.sh:2225](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:2225), [bin/tests/test_censo_antes_da_vaga.sh:2243](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:2243), [bin/tests/test_censo_antes_da_vaga.sh:2557](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:2557)

## 13/12 19:07 · sessao 6bac1f197eed · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 6 | proximo: anexar o aval explícito do Ronald para editar o motor | onde: CLAUDE.md:119

O item 1 do aval está atendido pelo material fornecido. O recibo identifica a execução isolada da he_c32, com 20.286 testes, 79 erros e 82 falhas. Os tracebacks, a triagem por origem e o contrato v5.2 completam a prova. A conferência independente da execução fica [nao verificado]. `x_aval.txt:1` · `x_recibo_he_c32.txt:3` · `x_tracebacks_he_c32.txt:1` · `x_triagem_he_c32.md:3` · `x_contrato_v5_2.md:1` [nao verificado]

Apliquei as curas **1, 2, 8, 16 e 19**. Os itens **3, 4, 5, 6, 7 e 9** têm testes escritos na c43 e aguardam o aval específico da zona inviolável. O laudo menciona `x_aval_motor_2130.txt`, cujo teor não consta dos anexos. `CLAUDE.md:119` · `x_laudo_a.md:43` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:158`

| Nº | Causa, cura e leitores |
|---|---|
| **1** | O envelope de um bloco escapava da associação com o fragmento contido. O adaptador registra todos os envelopes fechados e veta o fragmento quando o envelope recebe crédito. A sonda mensal ficou com `1/4`, **825 min**, HE zero e uma antecipação de **75 min**. O mensal e o DiaPago leem a seleção. `app/ponto/adaptador_motor.py:137` · `app/ponto/adaptador_motor.py:179` · `app/ponto/motor_calculo_v2.py:2707` · `app/ponto/services/dia_pago.py:213` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:95` |
| **2** | O fecho procurava a última marca num turno isolado e levantava `StopIteration` quando ela já estava no próprio turno. O juiz fecha ali e conserva a pausa posicional. A sonda deu `1/4`, pausa `2/3` e **270 − 15 = 255 min**. O realizado e o adaptador leem o mesmo fecho. `app/ponto/turnos.py:716` · `app/ponto/turnos.py:793` · `app/ponto/turnos.py:1561` · `app/ponto/adaptador_motor.py:129` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:128` |
| **3** | Pendente. O Intermitente herda o ramo que repõe a saída bruta no C9. O RED cobra **720 min e 30 de recorte** no C32 e separação quando **975 > 960** no DNA. Mensal e lavra leem essa geometria. `app/ponto/motor_calculo_v2.py:3221` · `app/ponto/motor_calculo_v2.py:3980` · `app/ponto/services/dia_pago.py:213` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:158` |
| **4** | Pendente. O ramo antigo do 12x36 usa a cauda autorizada como piso de HE. Em outubro, **240 trabalhados < 480 previstos** dá HE zero, mesmo com 30 min de cauda autorizada. A fábrica fornece a versão e o DiaPago lê a rubrica. `app/ponto/motor_calculo_v2.py:3297` · `app/core/regua_cct.py:462` · `app/ponto/services/dia_pago.py:221` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:187` |
| **5** | Pendente. O escritor diário lança todo o excedente no último par. O RED cobra HE **60/30** e contribuição ao banco **480/0**, mantendo HE total de **90 min**. O split noturno e o banco leem a rubrica de cada par. `app/ponto/motor_calculo_v2.py:1183` · `app/ponto/motor_calculo_v2.py:1205` · `app/ponto/motor_calculo_v2.py:3175` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:208` |
| **6** | Pendente. A foto nasce dentro do motor da fatia, após o primeiro juiz da virada. O RED grava o `sim` durante o primeiro juiz e cobra **T240/HE0/G30** na primeira passagem e **T270/HE30/G0** na seguinte. A mesma foto ainda precisa chegar às fatias e ao O85. `app/ponto/services/fechamento.py:372` · `app/ponto/services/fechamento.py:1053` · `app/ponto/motor_calculo_v2.py:2662` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:230` |
| **7** | Pendente. A segunda passada do Comercial ignora a falha de HE na guarda semanal. O RED cobra zero DSR novo na semana desconhecida e um DSR OK na semana sadia. O fechamento lê esses contadores. `app/ponto/motor_calculo_v2.py:3072` · `app/ponto/motor_calculo_v2.py:3885` · `app/ponto/services/fechamento.py:1211` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:264` |
| **8** | Os avisos do segundo motor eram descartados. O O85 agora agrega os avisos dos dias órfãos, deduplica e entrega o resultado antes da decisão de preservar o mensal e a lavra. A sonda conferiu a agregação. A preservação pelo escritor ficou [nao verificado]. `app/ponto/services/fechamento.py:1057` · `app/ponto/services/fechamento.py:1095` · `app/ponto/services/fechamento.py:1211` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:295` |
| **9** | Pendente. A busca da empresa pode falhar antes do savepoint da foto. O RED escrito cobre o vínculo sem cache pela chamada avulsa. Ainda falta a prova dessa falha pelas portas do espelho e do fechamento. Os leitores são C9, dia sem previsto e janela. `app/ponto/motor_calculo_v2.py:1608` · `app/ponto/motor_calculo_v2.py:1671` · `app/ponto/motor_calculo_v2.py:1732` · `app/ponto/motor_calculo_v2.py:1837` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:350` |
| **16** | O montador publicava a identidade na célula e o cartório a copiava para a ata. Retirei a chave dos dois escritores e dos selos que a cobravam. A sonda confirmou as **seis chaves** da célula, a forma legada da lâmpada e a identidade interna do par. O fuzz segue com a asserção original. `app/escala/utils.py:315` · `app/ponto/services/cartorio.py:634` · `app/ponto/turnos.py:56` · `app/escala/tests/test_grade_fuzz.py:96` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:383` |
| **19** | O teste comparava o dicionário inteiro do aviso. Agora compara `hora`, `marco`, `minutos` e `sentido`. A sonda aceitou `04:06 / 04:00 / 6 / depois` com os campos adicionais, e a assertiva antiga falhou. As asserções de tela continuam iguais. `app/colaboradores/tests/test_relogio_riscado_calendario.py:155` · `app/ponto/services/espelho.py:737` |

**Mutantes das curas aplicadas.** Cada comando, executado separadamente a partir da raiz da cópia, reverte só a cura indicada. Conferi os cinco com `git apply --check -R`. As sondas dos itens 1 e 2 falharam pelo crédito duplicado e pelo `StopIteration`, respectivamente. A execução dos REDs pela porta com Django fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c43.py:6` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:95`

```bash
# 1 — volta a exigir mais de um bloco para associar a proposta contida
git diff -- app/ponto/adaptador_motor.py | git apply -R
# 2 — volta a exigir outro turno unitário para a última marca
git diff -- app/ponto/turnos.py | git apply -R
# 8 — volta a decidir a preservação com os avisos da primeira passada
git diff -- app/ponto/services/fechamento.py | git apply -R
# 16 — recoloca identidade na célula e na lâmpada
git diff -- app/escala/utils.py app/ponto/services/cartorio.py | git apply -R
# 19 — restaura a igualdade do dicionário inteiro
git diff -- app/colaboradores/tests/test_relogio_riscado_calendario.py | git apply -R
```

**Verificação local.** `git diff --check` e a análise sintática dos dez arquivos passaram. Os nove testes da c31 e c42 passaram em memória, com as fronteiras de Django substituídas. A execução da c43 pela porta de registro, mensal e lavra parou na importação de `django.test`. Suíte, RED-CERTO pela porta, impacto na frota e certificação ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c31.py:12` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:15` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:6`

**Próxima volta.** Ficam os nº **10 a 15, 17 e 18**. O nº 16 remove a chave nova da ata, resolvendo essa parte do nº 10. O nº 8 faz os avisos do O85 chegarem também à condição que pode omitir a linha do devido no nº 15. A paridade da escrita em exportada e os efeitos nos demais itens adiados ficam [nao verificado]. `x_triagem.md:1` · `app/ponto/services/cartorio.py:734` · `app/ponto/services/fechamento.py:1095` · `app/ponto/services/fechamento.py:1430`

## 13/12 18:52 · sessao a098696ed376 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: anexar a seção TRACEBACKS com os 161 blocos da he_c32 | onde: x_indice_vermelhos_he_c32.txt:1

O recibo registra o SHA `3e7a96c313caaf4be6ab0d58173a2401263694ea`, a cópia dedicada limpa ao fim e a suíte inteira com 20.286 testes, 82 falhas e 79 erros. A triagem registra que recebeu os 161 tracebacks e os agrupou por exceção e arquivo:linha. O contrato v5.2 está anexado. `x_recibo_he_c32.txt:3` · `x_recibo_he_c32.txt:5` · `x_triagem_he_c32.md:3` · `x_contrato_v5_2.md:1`

Falta a prova conferível do item 1(a). O índice traz os grupos, o caminho e o SHA-256 do arquivo completo, mas declara que a seção com os 161 tracebacks ficou fora do anexo. A conferência de cada traceback fica **[nao verificado]**. Parei antes de editar arquivos ou rodar testes. `x_indice_vermelhos_he_c32.txt:1` · `x_triagem.md`, §7, passo 1 · `x_aval.txt:1` [nao verificado]

## 13/12 18:51 · sessao 3b042845a521 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir o alcance do veto da PAR no recálculo futuro e provar a escrita pela porta real | onde: app/ponto/services/fechamento.py:978

1. **Lei que vale.** A L-092 (27/09/2026) congelava o gravado. A L-095 (28/09) exige escritor único e versão nova com DIFF por rubrica para mudar regra. A L-113 (07/10) revogou a recusa genérica e a Pauta como pré-condição. Os dois avais de 25/11 fizeram a L-113 prevalecer fora da guarda. O GUARDA-10-B deixou só 09/2026. A hierarquia é lei viva > corte > dossiê/BACKLOG/brief. Corte literal vale nos seus limites. `app/docs/LEIS.md:115,127,160–161` · `app/docs/BACKLOG.md:2149` · `x_avais_2207_0015_0115.txt:3` · `CLAUDE.md:196–202`

2. **Recálculo pedido fora da guarda: permitido com condições.** Vale a regra certificada e vigente para a competência, com trilha de quem fez e aviso ao DP com os dois números quando houver mudança. A lei exige DIFF publicado antes de ato de frota. O ESPELHO-ONLINE (03/12) dispensa impacto prévio como portão de pouso e manda lista ao DP no ato, sem TXT de reposição. Se houver reemissão própria, o anterior fica intacto. A cópia tem `WARNING`, Pauta antes/depois quando muda o mensal e porta separada de reemissão. O comando aceita motivo vazio apesar da ajuda e do CONFERE-0115 (11/12), e o POST chama sem motivo. Identificação do solicitante na trilha genérica e publicação do DIFF [nao verificado]. `app/docs/LEIS.md:138,147,160–161` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33` · `app/ponto/services/fechamento.py:625–636,743–751,1574–1575` · `app/folha/management/commands/regerar_txt_dominio.py:136–146` · `x_avais_2207_0015_0115.txt:3` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` · `app/ponto/views.py:1276`

3. **“Tocar exportada”.** PAR-POUSO (12/12) manda manter 08 e 10 na regra antiga, preservar o gravado de 08/09/10 no pouso e avisar o DP sobre cinco colaboradores. O aval e o v5.2 (13/12) vedam tocar exportada. A EMENDA-V3 (12/12) bloqueia por achado e manda bloquear na dúvida. Esses textos cobrem a escrita da obra e **não dizem expressamente** se o veto alcança o efeito do código novo num pedido futuro. `app/docs/PROMPTS.md:3859` · `app/docs/BACKLOG.md:2001` · `x_aval.txt:1` · `x_contrato_v5_2.md:14,238` · `x_emenda_v3.txt:1`

4. **Guarda e vigência.** O recálculo genérico barra a escrita da 09 para empresa com TXT vigente, reconfere na transação e devolve o gravado na leitura comum. A vigência é outra decisão: o corte HE-12X36 de 12/12 usa `versao_para` pela competência da jornada. A cópia seleciona HE por jornada com múltiplos pares desde 11/2026 e por par antes. O ramo antigo ainda aplica o piso da cauda autorizada. Há seleção da versão de HE, mas a apuração da PAR é compartilhada. A paridade integral com a main [nao verificado]. `app/ponto/services/fechamento.py:39–49,778–789,978,1103–1113,1927–1931` · `app/folha/export.py:665–672` · `app/docs/PROMPTS.md:3840` · `app/ponto/services/cartorio.py:163–165,286–307` · `app/core/regua_cct.py:437–439,462,484` · `app/ponto/motor_calculo_v2.py:3297–3306,3331–3337`

5. **Aviso sem resposta: sim, pode haver mensal parcial com dia e ajuste antigos.** A exportada pula a retenção do mensal. Com dia conhecido, `DiaPago` conserva a linha e o ajuste. Sem data e sem outro dia retido, essa proteção fica vazia. Conservar a lavra antiga é correto. Publicar o parcial como novo total oficial incoerente com ela é defeito por si. A menor cura é reaproveitar `preservar_lavra` para qualquer `VereditoAusente`, manter os valores e mandar motivo, batidas e escala à lista existente do DP. `app/ponto/services/fechamento.py:983–989,1195–1205,1394–1402,1439,1505` · `app/ponto/services/dia_pago.py:202–203,390–419` · `app/docs/LEIS.md:115,159` · `x_aval.txt:1`

6. **Para baixar o nº 10.** Corrigir a escrita parcial e provar pelas portas reais, em banco de teste, a guarda da 09, a regra antiga de 08/10 e o resultado autorizado de mensal, DiaPago, ajuste, ata, retrato, Pauta e TXT. O veto da PAR não se resolve só com a cura do aviso. A pergunta é: **com os mesmos insumos, um pedido futuro numa exportada fora da guarda e dentro da vigência pode gravar a regra nova da PAR?** A L-092/DINHEIRO 2 só congela a guardada. A L-113/ESPELHO-ONLINE abre a porta geral, sem interpretar o veto da PAR. A L-095/L-124 define versão e horizonte, sem decidir essa autorização. Aval, contrato e emenda vedam o toque sem definir o alcance futuro. **A)** Usar a versão vigente, com trilha e aviso. Custo: reconciliar diferenças com o DP. **B)** Preservar o caminho anterior nessas escritas, desde antes do juiz. Custo: manter esse caminho ou recortar a entrega. Via legada integral selecionável e gravação efetiva em produção [nao verificado]. `app/docs/LEIS.md:115,147,159–161` · `app/docs/CORTES.md:663` · `x_aval.txt:1` · `x_contrato_v5_2.md:14,238` · `x_emenda_v3.txt:1` · `app/ponto/services/fechamento.py:977–989` · `app/ponto/services/cartorio.py:751,2191` · `app/folha/management/commands/lavrar_retrato_folha.py:77`

## 13/12 18:50 · sessao 7ca229ae4364 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: anexar o recibo isolado da he_c32 com os tracebacks e a triagem por origem, ou registrar a dispensa expressa de Ronald | onde: x_aval.txt:1

A construção da he_c43 ficou bloqueada pelo item 1 do aval. O recibo fornecido cobre a he_c42, SHA `78d23fccc412f804f782baa2f6c72ff38ca0381e`, com 3.931 testes e dois vermelhos. A triagem registra a medição isolada da he_c32 como [nao verificado]. `x_aval.txt:1` · `x_vizinhos.txt:2` · `x_vizinhos.txt:26` · `x_triagem.md`, §7, item 1.

A cópia estava no SHA solicitado e terminou sem alterações. As 12 fontes existentes do escopo passaram em `ast.parse`. Os selos c32 e c42 pararam na importação por falta de `django.test`. Curas, REDs, mutantes e suíte integral ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c32.py:6` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:7`.

Para a próxima volta, a leitura confirmou duas interseções com o nº 10. A cura 16 retiraria da ata a chave apontada no laudo, e a cura 4 eliminaria o vetor específico de HE30 na versão antiga do 12x36. A paridade das demais escritas de competência entregue e os efeitos sobre os nº 11–15, 17 e 18 ficam [nao verificado]. `app/ponto/services/cartorio.py:751` · `app/ponto/motor_calculo_v2.py:3297` · `app/ponto/services/fechamento.py:989` · `app/ponto/services/fechamento.py:1505`.

## 13/12 18:45 · sessao 8e577f88bedb · O143 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a matriz O143 e decidir a allowlist da lavra no selo D11 | onde: app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25

Implementei a **C14 — Batida sem vínculo** e a pauta ao DP na cópia da O143. O bloqueio constatado é o selo que autoriza a fábrica de pauta a ser chamada apenas por `perguntar_pela_celula`. A D6 acrescenta a lavra como chamador da mesma porta. Na execução isolada do selo, essa foi a única falha em 14 casos. O selo ficou sem edição. `app/escala/services/cadastro_realidade.py:136` · `app/escala/management/commands/lavrar_previsto_cego.py:77` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25,153,260`

### Decisões

| Decisão | Entrega |
|---|---|
| D1 | A carga atribui cada PK ao dia do turno e resolve o vínculo desse dia. O oráculo recebe `sem_vinculo_no_dia=True`. Uma marca apurável basta. `app/escala/services/previsto_cego.py:144` · `app/ponto/turnos.py:3389` · `app/ponto/management/commands/e6_oraculo.py:98` |
| D2 | A medida usa a competência corrente e as duas anteriores. Tranca e entrega são verificadas por competência. O lote exclui empresa inativa, isento, desligado e afastado na data da lavra. O afastamento usa o lote de `afastamentos_no_dia` com efeito `cobranca` e a guarda de situação usada por `afastado_na_batida`. `app/escala/services/previsto_cego.py:117,188` · `app/ponto/services/afastado_avisa.py:20` · `app/ponto/turnos.py:2848` |
| D3 | O detalhe do snapshot inclui `batida_sem_vinculo` com colaboradores, dias e lista inteira. O C3 mantém sua janela, seu mínimo de duas batidas e suas contas. O teste de consultas cobre o lote O143 com colaboradores cobertos e descobertos. O C3 legado ainda pode consultar célula e folga por dia quando há par e vínculo. `app/escala/services/previsto_cego.py:193,224,264` · `app/escala/tests/test_o143_batida_sem_vinculo.py:331` · `app/escala/utils.py:2417` · `app/escala/models.py:1208,1391` |
| D4 | `ultimo_lavrado()` entrega o payload legado. O leitor nominal pede `incluir_nominal=True`. A amostra legada do C3 conserva seus campos, inclusive o nome quando presente. `app/escala/services/previsto_cego.py:234,272` · `app/api/views_mensageria.py:646` |
| D5 | A C14 leva data, dono, detalhe e ação **Conferir vínculo** à lista, ao HTML e ao PDF. Aplica o recorte da empresa lavrada e da empresa visível na lista. Em conflito de assinaturas do mesmo dia, usa o dono lavrado pela C14, seguindo a precedência que o oráculo dá à falta de vínculo. A pauta viva deixa a C14 visível. A ausência de snapshot conserva `sem_medida`. `app/escala/services/cadastro_realidade.py:704,763,1060,1123,1227,1266` · `app/escala/services/previsto_cego.py:278` · `app/templates/escala/cadastro_x_realidade.html:18,31` |
| D6 | O `--apply` grava o snapshot antes da entrega. A lavra percorre os dias em ordem e usa a trava, o juiz de entrega e a porta existentes. O dry informa quantas pautas nasceriam. `app/escala/management/commands/lavrar_previsto_cego.py:34,55` · `app/chamados/services/fabrica_da_celula.py:321,371` |
| D7 | A pauta O143 usa o texto do brief e a mesma data no texto e em `prazo`. O seletor reconhece os dois prefixos entre vivas e encerradas. O texto legado foi preservado. `app/chamados/services/fabrica_da_celula.py:305,309,321,376` |
| D8 | O prazo é o fim da competência do dia mais `PRAZO_DEPOIS_DO_FIM`. Quando esse vencimento passou, vale a data da lavra. `app/escala/management/commands/lavrar_previsto_cego.py:62,75` · `app/folha/management/commands/pre_fechamento.py:30` |
| D9 | O contador de cadastro soma colaboradores distintos com pauta viva de qualquer dos dois textos. O vigia usa esse total na linha `VFM` e no carimbo. `app/chamados/services/fabrica_da_celula.py:309,343` · `app/chamados/management/commands/vigiar_fio_morto.py:205,251,299` |
| D10 | A falha da fábrica sobe depois da gravação do snapshot. As escritas da obra passam pelo snapshot existente e pela porta de pauta. `app/escala/management/commands/lavrar_previsto_cego.py:44,77` · `app/chamados/services/fabrica_da_celula.py:371,383` · `app/pautas/services.py:176,204` |
| D11 | O ponto a decidir é a inclusão da lavra na allowlist de `CHAMA_ESCRITOR`. A checagem da ordem trava → juiz → escrita passou na execução isolada. A suite Django completa fica [nao verificado]. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25,241,262` |
| D12 | Acrescentei 17 testes com datas fixas e relógio congelado. A matriz com Django e banco fica [nao verificado]. `app/escala/tests/test_o143_batida_sem_vinculo.py:36,97,352` |

### Leitores do censo

| Leitor | O que passa a ver |
|---|---|
| `cadastro_realidade._previsto_cego` | C3 e C14 a partir do mesmo snapshot. HTML e PDF recebem a mesma lista. `app/escala/services/cadastro_realidade.py:704,1302` · `app/escala/views.py:537` |
| `cadastro_realidade.dias_na_lista` | O par colaborador e dia da C14 com dono `CADASTRO`. `app/escala/services/cadastro_realidade.py:1193,1266` |
| API de mensageria | O contador C3 no formato legado, com a lista O143 reservada ao leitor nominal. `app/api/views_mensageria.py:646` · `app/escala/services/previsto_cego.py:272` |
| `contador_cadastro_sem_turno` e `vigiar_fio_morto` | A família de pautas dos dois textos, contada por colaborador nas vivas. `app/chamados/services/fabrica_da_celula.py:343` · `app/chamados/management/commands/vigiar_fio_morto.py:205,251` |
| Aba do DP | O texto da O143 e a mesma data no campo serializado `prazo`. `app/pautas/views.py:37` · `app/chamados/services/fabrica_da_celula.py:380` |
| `core/placar_estrutural.py` e `core/espelho_verdade.py` | As referências existentes ao C3 e às provas históricas. A C14 fica disponível pela lavra e pelos leitores acima. `app/core/placar_estrutural.py:362,631` · `app/core/espelho_verdade.py:61,200` |

### RED-CERTO

Compilei os cinco arquivos em memória e passei `git diff --check`. Em execução isolada, passaram seis casos estáticos de cron e os dois testes AST de leitura do C3. No contrato da escala, 15 casos terminaram com sucesso e um parou por falta de `django.db`. A execução dos testes de integração e a certificação ficam [nao verificado]. `app/chamados/tests/test_contract_crons.py:280` · `app/escala/tests/test_contador_previsto_cego.py:166` · `app/escala/tests/test_c3_na_lista_e_contador_por_codigo.py:135` · `app/escala/tests/test_contract_juiz_escala.py:358`

Conferi 33 patches com `git apply --check`. Em memória, com dependências simuladas, observei o RED de `dono`, `api`, `lista`, `visao`, `campo`, `dry`, `falha` e `snapshot`. A morte dos demais mutantes na matriz de integração fica [nao verificado]. `app/escala/services/previsto_cego.py:155,281` · `app/escala/services/cadastro_realidade.py:736` · `app/escala/management/commands/lavrar_previsto_cego.py:39,44` · `app/chamados/services/fabrica_da_celula.py:383`

| Caso | Mutante e motivo do RED esperado |
|---|---|
| Vínculo encerrado | `fim` estende a cobertura em um dia e apaga o dia 07. `app/escala/tests/test_o143_batida_sem_vinculo.py:97` |
| Vínculo futuro e marca única | `futuro` antecipa a vigência, `par` exige duas marcas e `dono` pula a chamada ao oráculo. `app/escala/tests/test_o143_batida_sem_vinculo.py:115` |
| Troca de geradora | `troca` usa o vínculo de hoje e acusa o dia 06 coberto por A. `app/escala/tests/test_o143_batida_sem_vinculo.py:131` |
| Saída noturna | `noturno` usa a data civil e acusa indevidamente o dia 07. `app/escala/tests/test_o143_batida_sem_vinculo.py:146` |
| Outro dia previsto | `previsto` omite o descoberto assim que encontra previsto na competência. `app/escala/tests/test_o143_batida_sem_vinculo.py:159` |
| Pauta viva e encerrada | `viva` permite reentrega, `familia` perde o prefixo novo, `historico` reabre no dia do fecho e `ordem` entrega o dia 09 antes do dia 08. `app/escala/tests/test_o143_batida_sem_vinculo.py:173,188` |
| Retratada | `retratada` reinsere a marca crua e cria uma entrada indevida. `app/escala/tests/test_o143_batida_sem_vinculo.py:207` |
| Exclusões | `desligado`, `afastamento`, `status`, `isento` e `inativa` admitem cada excluído. `janela` perde outubro, `tranca` readmite outubro trancado e `entrega` readmite dezembro entregue. `app/escala/tests/test_o143_batida_sem_vinculo.py:215,232` |
| Prazo | `campo` deixa `prazo` vazio, `corte` aplica o corte padrão e `vencido` grava uma data anterior à lavra. `app/escala/tests/test_o143_batida_sem_vinculo.py:252,268` |
| Dry | `dry` grava, `conta-dry` inclui a pessoa já entregue. `app/escala/tests/test_o143_batida_sem_vinculo.py:277` |
| Lista e mensageria | `lista` tira a data usada por `dias_na_lista`, `visao` inclui a empresa oculta, `api` divulga a chave nova e `sem-medida` inventa medida zero. `app/escala/tests/test_o143_batida_sem_vinculo.py:289,317` |
| Lote e lista inteira | `nmais1` carrega por pessoa e `teto` limita a lista a 20. `app/escala/tests/test_o143_batida_sem_vinculo.py:331` |
| Falha após lavra | `falha` engole a exceção e `snapshot` chama a pauta antes de gravar. `app/escala/tests/test_o143_batida_sem_vinculo.py:352` |

O bloco gera um patch unificado por nome, a partir de `app/`. Troque `fim` pelo mutante desejado. O comando abaixo confere o patch sem aplicá-lo. Os caminhos são os quatro arquivos de produção listados no brief.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 - fim <<'PY' | git apply --check
from difflib import unified_diff
from pathlib import Path
import sys

M = 'escala/services/previsto_cego.py'
L = 'escala/services/cadastro_realidade.py'
F = 'chamados/services/fabrica_da_celula.py'
C = 'escala/management/commands/lavrar_previsto_cego.py'

cobertura = 'if carga.vinculo(colab, dia) is not None:'
dono = '            dono = dono_da_divergencia(marcas, False, sem_vinculo_no_dia=True)'
ler_dia = '            por_dia.setdefault(dia, []).append(pk)'
por_dia = '        for dia, marcas in sorted(por_dia.items()):'
lote = '    carga = CargaDaJanela(aptos, terceira[0], corrente[1])'
laco = '    itens = []\n    for colab in aptos:'
pautas = '        pautas = _encaminhar_ao_dp(itens, hoje, aplicar=True)\n'
gravar = (
    '        MetricaSnapshot.objects.update_or_create(\n'
    "            chave=CHAVE, escopo='frota', escopo_id=None, data_ref=hoje,\n"
    "            defaults={'data_ini': hoje, 'numerador': d['total'], 'denominador': d['universo'],\n"
    "                      'valor': None, 'detalhe': d})\n"
)

mutantes = {
    'fim': (M, cobertura, cobertura[:-1] +
            " or getattr(carga.vinculo(colab, dia - um_dia), 'data_fim', None) == dia - um_dia:"),
    'futuro': (M, cobertura, cobertura[:-1] +
               " or getattr(carga.vinculo(colab, dia + um_dia), 'data_inicio', None) == dia + um_dia:"),
    'troca': (M, cobertura,
              "if getattr(carga.vinculo(colab, hoje), 'data_inicio', _dt.date.max) <= dia:"),
    'noturno': (M, ler_dia,
                '            from ponto.models import Batida\n'
                '            from ponto.turnos import data_local\n'
                '            por_dia.setdefault(data_local(Batida.objects.get(pk=pk).timestamp), []).append(pk)'),
    'par': (M, dono, '            if len(marcas) < PAR_MINIMO:\n                continue\n' + dono),
    'dono': (M, dono, "            dono = 'CADASTRO'"),
    'previsto': (M, '    for colab in aptos:\n        por_dia = {}',
                 '    for colab in aptos:\n'
                 '        from escala.utils import minutos_previstos_do_dia\n'
                 '        if any(minutos_previstos_do_dia(colab, corrente[0] + _dt.timedelta(days=i),'
                 ' escalas=carga.vinculos_de(colab))\n'
                 '               for i in range((corrente[1] - corrente[0]).days + 1)):\n'
                 '            continue\n        por_dia = {}'),
    'retratada': (M, por_dia,
                  '        from ponto.models import Batida\n'
                  '        from ponto.turnos import data_local\n'
                  '        for b in Batida.objects.filter(colaborador=colab, retratada_em__isnull=False):\n'
                  '            por_dia.setdefault(data_local(b.timestamp), []).append(b.pk)\n' + por_dia),
    'desligado': (M, 'if not esta_desligado(c)', 'if True'),
    'afastamento': (M, ' and c.pk not in afastados', ''),
    'status': (M, 'c.situacao != SITUACAO_AFASTADO and c.pk not in afastados', 'c.pk not in afastados'),
    'isento': (M, 'empresa_id=emp.pk, isento_ponto=False', 'empresa_id=emp.pk'),
    'inativa': (M, 'Empresa.objects.filter(ativa=True)', 'Empresa.objects.all()'),
    'janela': (M, 'terceira = janela_atual(anterior[0] - um_dia, empresa)', 'terceira = anterior'),
    'tranca': (M, 'if not competencia_trancada(empresa.pk, fim.month, fim.year)', 'if True'),
    'entrega': (M, 'and not competencia_entregue(empresa.pk, fim.month, fim.year)', ''),
    'teto': (M, "'lista': batida_sem_vinculo,", "'lista': batida_sem_vinculo[:20],"),
    'nmais1': (M, lote + '\n' + laco,
               laco + '\n        carga = CargaDaJanela([colab], terceira[0], corrente[1])'),
    'api': (M, "    if not incluir_nominal:\n        d.pop('batida_sem_vinculo', None)\n", ''),
    'sem-medida': (M, "return {'total': None, 'esperado': 0, 'sem_medida': True}",
                   "return {'total': 0, 'esperado': 0, 'sem_medida': False}"),
    'lista': (L, "'codigo': 'C14', 'data': item['dia'], 'dono_do_dia': item['dono'],",
              "'codigo': 'C14', 'dono_do_dia': item['dono'],"),
    'visao': (L, "        if empresas is not None and item['empresa'] not in empresas:\n            continue\n", ''),
    'viva': (F, 'if pauta_cadastro_existente(cel.colaborador_id, cel.data):', 'if False:'),
    'historico': (F, 'timezone.localdate(fechou) >= dia', 'timezone.localdate(fechou) > dia'),
    'familia': (F, ' | Q(texto__startswith=PAUTA_BATIDA_SEM_VINCULO)', ''),
    'ordem': (C, "sorted(itens, key=itemgetter('dia', 'colaborador'))",
              "sorted(itens, key=itemgetter('dia', 'colaborador'), reverse=True)"),
    'campo': (F, 'texto=texto, prazo=prazo)', 'texto=texto)'),
    'corte': (C, "_, fim = janela_atual(dia, empresas[item['empresa']])", '_, fim = janela_atual(dia)'),
    'vencido': (C, 'prazo = max(hoje, fim + timedelta(days=PRAZO_DEPOIS_DO_FIM))',
                'prazo = fim + timedelta(days=PRAZO_DEPOIS_DO_FIM)'),
    'dry': (C, "if not o.get('apply'):", 'if False:'),
    'conta-dry': (C, 'elif not pauta_cadastro_existente(cid, dia):', 'elif True:'),
    'falha': (C, pautas, '        try:\n    ' + pautas + '        except RuntimeError:\n            pautas = 0\n'),
    'snapshot': (C, gravar + pautas, pautas + gravar),
}

arquivo, antes, depois = mutantes[sys.argv[1]]
fonte = Path(arquivo).read_text(encoding='utf-8')
assert fonte.count(antes) == 1, arquivo
mutada = fonte.replace(antes, depois, 1)
sys.stdout.writelines(unified_diff(fonte.splitlines(True), mutada.splitlines(True),
                                   'a/app/' + arquivo, 'b/app/' + arquivo))
PY
```

**Pontos para o verificador.** O alcance do teto de consultas precisa ser explicitado caso também cubra o C3 legado com pares e vínculos. A prova das oito horas verifica o pareamento e as marcas preservadas. As rubricas e os valores do fechamento em produção ficam [nao verificado]. `app/escala/utils.py:2417` · `app/escala/tests/test_o143_batida_sem_vinculo.py:97,331` · `app/ponto/services/fechamento.py:1220`

## 13/12 18:42 · sessao 41b154c44508 · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: verde 1 | proximo: Code e Opus verificarem suíte, RED e mutante | onde: app/ponto/tests/test_resolver_f1a_grade.py:63

- **D1.** O apoio captura `leitor_celula` ao carregar e usa essa referência para entregar `sobras_das_linhas` ao dublê. `app/chamados/tests/e3_lu3_apoio.py:12`, `app/chamados/tests/e3_lu3_apoio.py:128`
- **Censo D1.** No `unittest` direto, os 15 pontos de import foram alcançados antes de `django.setup()` e com o dublê ausente. Em processos separados, confirmei o primeiro carregamento com o leitor real nos dois imports de topo e em um método de cada arquivo com import dentro do teste. O leitor tem apenas imports da biblioteca padrão no topo. `app/ponto/tests/test_resolver_f1a_grade.py:10`, `app/ponto/tests/test_resolver_passa_na_frente.py:14`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:786`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:109`, `app/escala/services/leitor_celula.py:11`
- **D2.** O teste instala um dublê que só oferece `grade_da_celula`, remove o atributo do pacote e compara por identidade a função entregue pelo apoio. O `finally` e o `patch.dict` restauram os dois estados. `app/ponto/tests/test_resolver_f1a_grade.py:63`
- **D3.** O diff se limita aos dois arquivos autorizados. As expectativas dos testes existentes foram preservadas. `app/chamados/tests/e3_lu3_apoio.py:12`, `app/ponto/tests/test_resolver_f1a_grade.py:62`
- **RED e mutante.** O teste novo falhou com a base e com o mutante pelo mesmo `AttributeError` em `sobras_das_linhas`. Passou com a correção e voltou a passar após reverter o mutante. `app/ponto/tests/test_resolver_f1a_grade.py:75`, `app/chamados/tests/e3_lu3_apoio.py:129` na base e no mutante.
- **Verificação e pendência.** O recorte local teve 46 testes aprovados. A execução ampliada rodou 146 testes e registrou 36 erros de import de `django.db` e 8 de `django.template`. Os seis testes originais da grade pelo runner Django ficam **[nao verificado]**. `app/ponto/tests/test_resolver_passa_na_frente.py:116`, `app/ponto/tests/test_resolver_f1a.py:62`, `app/chamados/veredito_lavrado.py:90`, `app/ponto/tests/test_resolver_f1a_grade.py:23`

O patch abaixo devolve o import ao corpo de `calendario_inteiro`. Apliquei e reverti esse patch com `git apply` na raiz da cópia. `app/chamados/tests/e3_lu3_apoio.py:12`, `app/chamados/tests/e3_lu3_apoio.py:31`

```diff
diff --git a/app/chamados/tests/e3_lu3_apoio.py b/app/chamados/tests/e3_lu3_apoio.py
--- a/app/chamados/tests/e3_lu3_apoio.py
+++ b/app/chamados/tests/e3_lu3_apoio.py
@@ -9,7 +9,6 @@ from unittest.mock import Mock, patch
 from chamados.tests.duble_pergunta import DecisaoPergunta, pergunta as pergunta_duble
 from chamados.tests.e4_apoio import funcao, juiz_respondida
 from chamados.tests.e3_portas_apoio import modulo
-from escala.services import leitor_celula
 from ponto.janela_he import ponta_recortada, recortes_da_janela_por_dia
 
 
@@ -36,6 +35,8 @@ def calendario_inteiro(agora, *, falha=None, aberto=False, batida=None,
     C21 e a projecao temporal executam os corpos reais; a estampa e de fora de transacao.
     folha_manda e ate_ontem sao os corpos reais, inclusive o except do contexto.
     """
+    from escala.services import leitor_celula
+
     entrada = agora - datetime.timedelta(days=3)
     dia = entrada.date()
     colab = N(pk=7, empresa=None, empresa_id=None)
```

## 13/12 18:41 · sessao ff8e31a06fae · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 19 | fila 8 | proximo: reduzir escopo e provar paridade da porta generica da exportada antes do pouso | onde: app/ponto/services/fechamento.py:978

## 1. Lista única

Concordo com a correção da premissa. Na troca confirmada pelos dois juízos, `20:00–00:00` fica em D e `05:00–09:00` fica em D+1, mesmo com feriado em D. No mesmo vínculo, o vão de 300 minutos permite que o segundo par herde D. A L-132 também põe o par único que atravessa a troca no dia da entrada. **A6 e C1 saem da contagem.** A menção ao alerta de interjornada na L-132 tem uma ressalva no BACKLOG, que o registra como ainda sem construção. `x_l132.txt:1` · `app/docs/LEIS.md:155` · `app/docs/CORTES.md:658` · `app/docs/BACKLOG.md:2157` · `app/ponto/motor_calculo_v2.py:2799` · `app/ponto/motor_calculo_v2.py:2809` · `x_contrato_v5_2.md:137`

Dos 23 apontamentos originais, retiro A6/C1, junto A11/B1/B2 e B3/C3, e incluo o segundo vermelho da suíte. C4 conta uma vez, pelas lacunas obrigatórias. As oito linhas de fila consolidam os apontamentos relacionados dos três laudos. Ocorrência e valores efetivamente gravados em produção [nao verificado]. As portas abaixo foram conferidas por leitura. Os REDs são propostas para banco de teste. `x_laudo_a.md:1` · `x_laudo_b.md:1` · `x_laudo_c.md:1` · `x_vizinhos.txt:26` · `x_emenda_v3.txt:1` · `app/docs/LEIS.md:159`

| Nº | Achado | Código do hash, origem e porta | Contrato e veredito |
|---|---|---|---|
| 1 | A1, crédito duplo no Partido | A obra registra contenção da segunda receita só para envelopes com mais de um bloco. O veto mensal depende desse registro. As quatro marcas espaçadas entram por `registrar_batida` e chegam ao mensal. `app/ponto/adaptador_motor.py:132` · `app/ponto/adaptador_motor.py:176` · `app/ponto/motor_calculo_v2.py:2707` · `app/ponto/registro_batida.py:187` · `app/ponto/services/fechamento.py:414` | **BLOQUEIA.** Envelope e fragmento podem creditar o mesmo trecho e a mesma ponta. Seleção, D4, P7, C06b/C07. `x_contrato_v5_2.md:21` · `x_contrato_v5_2.md:58` · `x_contrato_v5_2.md:98` · `x_contrato_v5_2.md:141` |
| 2 | A2, `StopIteration` no fecho | A passagem nova do juiz exige que a última marca julgada esteja sozinha em outro turno. O julgamento posicional também devolve uma marca do próprio turno. O `next()` falha antes do tratamento por colaborador. O registro aceita essas marcas. Na main, a `_borda_posicional` era lida no realizado. `app/ponto/turnos.py:672` · `app/ponto/turnos.py:1546` · `app/ponto/turnos.py:1555` · `app/ponto/registro_batida.py:213` · `app/ponto/services/fechamento.py:977` · `app/ponto/services/fechamento.py:1103` | **BLOQUEIA.** Um lote admitido interrompe a apuração. D2 e transporte do fecho. `x_contrato_v5_2.md:22` · `x_contrato_v5_2.md:54` · `app/docs/LEIS.md:158` |
| 3 | A3, Intermitente com C9 | A obra passa C9 do juiz ao motor e repõe a saída bruta depois do corte da janela. O Intermitente herda esse ramo. Cadastro com DNA e batidas reais alcançam o mensal. O laudo identifica o corte financeiro de 720 min no corpo da main **para a mesma geometria**. O diff do juiz também mostra que a main podia separar o par acima do teto do dia. `app/ponto/turnos.py:1462` · `app/ponto/turnos.py:1620` · `app/ponto/motor_calculo_v2.py:2886` · `app/ponto/motor_calculo_v2.py:3221` · `app/ponto/motor_calculo_v2.py:3980` · `x_laudo_a.md:11` | **BLOQUEIA.** A obra amplia o crédito num regime de compatibilidade expressa. D6(d), C32 e §5. `x_contrato_v5_2.md:77` · `x_contrato_v5_2.md:185` · `x_contrato_v5_2.md:234` |
| 4 | A4, HE da versão antiga do 12x36 | A obra aplica o piso da cauda autorizada ao cálculo antigo por par. A fábrica já distingue a versão de HE pelo horizonte, e a decisão entra pela porta de HE. No vetor de outubro, a cauda de 30 vira HE onde o excedente antigo sobre 480 era zero. `app/ponto/motor_calculo_v2.py:3297` · `app/ponto/motor_calculo_v2.py:3331` · `app/core/regua_cct.py:462` · `app/core/regua_cct.py:484` · `app/ponto/portas/he.py:178` · `x_laudo_a.md:13` | **BLOQUEIA.** Muda a rubrica anterior a 11/2026. C37 e §5. `x_contrato_v5_2.md:190` · `x_contrato_v5_2.md:238` · `app/docs/BACKLOG.md:2426` |
| 5 | A5, dono do excedente diário | A imputação ao último par vem da main. A obra a usa para publicar a contribuição por par, permitindo 90 min de HE num par de 30 e contribuição de −60, enquanto os 540 do primeiro ficam no banco. Comercial e Partido diário chamam o escritor. `app/ponto/motor_calculo_v2.py:1205` · `app/ponto/motor_calculo_v2.py:3175` · `app/ponto/motor_calculo_v2.py:3596` · `app/ponto/motor_calculo_v2.py:3825` · `x_laudo_a.md:15` | **BLOQUEIA.** A igualdade do total esconde o mesmo minuto no banco e na HE pela atribuição por par. D3, tabela do banco e P4. `x_contrato_v5_2.md:56` · `x_contrato_v5_2.md:86` · `x_contrato_v5_2.md:95` |
| 6 | A7, foto de HE por fatia | A main lia sob demanda. A obra antecipa a foto ao juiz de `calcular_mes`, mas o fechamento já consulta os dois juízos da virada e chama um motor por fatia. O O85 também chama outro motor. Uma decisão entre chamadas pode entrar na mesma apuração. `app/ponto/services/fechamento.py:372` · `app/ponto/services/fechamento.py:414` · `app/ponto/services/fechamento.py:1060` · `app/ponto/motor_calculo_v2.py:2653` · `app/ponto/motor_calculo_v2.py:2700` · `x_laudo_a.md:19` | **BLOQUEIA.** O mensal pode combinar fotos. Foto única e P12. `x_contrato_v5_2.md:9` · `x_contrato_v5_2.md:109` |
| 7 | A8, DSR do Comercial após falha de HE | A segunda passada do Comercial é legada. A obra pulou a semana desconhecida no laço base e deixou a segunda passada pular somente falha do previsto. Na aberta, o escritor preserva a lavra anterior se recebeu o aviso. `app/ponto/motor_calculo_v2.py:3072` · `app/ponto/motor_calculo_v2.py:3871` · `app/ponto/motor_calculo_v2.py:3885` · `app/ponto/services/fechamento.py:1195` | **BLOQUEIA.** O resultado da porta já afirma DSR numa semana sem resposta. C30 e P8. `x_contrato_v5_2.md:23` · `x_contrato_v5_2.md:99` · `x_contrato_v5_2.md:178` |
| 8 | A9, aviso descartado no O85 | O segundo motor é legado. A obra coleta os novos avisos antes dele e depois lê só seus períodos. Um buraco entre vigências com batidas aciona o O85 e pode entregar zero após falha de HE sem levar o aviso à lavra. `app/ponto/services/fechamento.py:983` · `app/ponto/services/fechamento.py:1025` · `app/ponto/services/fechamento.py:1060` · `app/ponto/services/fechamento.py:1071` · `app/ponto/motor_calculo_v2.py:1776` | **BLOQUEIA.** Um desconhecido produzido no próprio mensal pode virar total parcial silencioso. P8 e C30. `x_contrato_v5_2.md:99` · `x_contrato_v5_2.md:178` |
| 9 | A10, falha ao buscar empresa | A obra antecipou a busca e retirou a captura que, segundo o diff descrito, desativava a janela na main. A busca ficou fora do savepoint da foto. A porta do espelho pode receber o vínculo com colaborador e empresa ainda por carregar. `app/ponto/motor_calculo_v2.py:1615` · `app/ponto/motor_calculo_v2.py:1635` · `app/ponto/motor_calculo_v2.py:2662` · `app/ponto/services/espelho.py:1030` · `app/escala/alimentacao.py:154` · `x_laudo_a.md:25` | **BLOQUEIA.** A regressão interrompe a leitura em vez de publicar a falha. P8 e C30. `x_contrato_v5_2.md:23` · `x_contrato_v5_2.md:99` · `x_contrato_v5_2.md:178` |
| 10 | A11/B1/B2, escrita de exportada | Recalcular, aceitar motivo vazio, relavrar ata e gravar retrato têm caminhos legados. A obra põe o novo cálculo na porta genérica, muda o tratamento da lavra e pode levar conteúdo novo à ata e ao retrato por comandos próprios. A guarda da 09 continua presente. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:978` · `app/ponto/services/fechamento.py:989` · `app/ponto/services/cartorio.py:751` · `app/ponto/services/cartorio.py:2191` · `app/folha/management/commands/lavrar_retrato_folha.py:77` · `x_laudo_b.md:5` | **BLOQUEIA.** Há delta da PAR em portas que podem escrever dado já entregue. §0 e §5. `x_contrato_v5_2.md:14` · `x_contrato_v5_2.md:238` |
| 11 | B3/C3, evidência perdida no TXT | A obra criou o atestado. `medir` salta `cadastro_zero` se o aviso gravado faltar, e a lavra carimba versão e exceções sem transportar a evidência positiva de dia, base e estado. O selo real produz o carimbo consumido pelas três portas. `app/folha/porta_export.py:585` · `app/folha/porta_export.py:669` · `app/folha/porta_export.py:797` · `app/folha/porta_export.py:889` · `app/folha/porta_export.py:1495` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` | **BLOQUEIA.** Ausência de evidência pode virar `[]` limpo. Transporte e veto obrigatórios, inclusive para zero. `x_contrato_v5_2.md:15` · `x_contrato_v5_2.md:246` · `x_contrato_v5_2.md:247` |
| 12 | B4, falso veto de HE autorizada | A comparação já existia. A obra entrega base sem cauda de um lado e HE com cauda autorizada do outro. No vetor Comercial, compara 30 de HE a teto 0. O selo inclui a divergência no veto. `app/ponto/motor_calculo_v2.py:2136` · `app/ponto/motor_calculo_v2.py:3825` · `app/folha/porta_export.py:356` · `app/folha/porta_export.py:687` · `app/folha/porta_export.py:789` | **BLOQUEIA.** A mudança de significado pode barrar TXT válido. A conta refeita é diagnóstico no aceite da PAR. `x_contrato_v5_2.md:248` · `x_contrato_v5_2.md:249` |
| 13 | B5, crédito parcial por data civil | Legado. O fechamento passa os períodos sem o mapa julgado. `atraso_por_dia` usa a data local da entrada, e mensal e lavra recebem esse mapa. O recálculo e a relavra por evento têm produtor para jornada noturna ancorada na véspera. `app/ponto/turnos.py:244` · `app/ponto/services/credito_parcial.py:73` · `app/ponto/services/fechamento.py:1275` · `app/ponto/services/dia_pago.py:305` · `x_laudo_b.md:13` | **BLOQUEIA.** Pode abater atraso com crédito de outro dia e lavrar na data errada. Dia do juiz e coerência mensal/lavra. `x_contrato_v5_2.md:24` · `x_contrato_v5_2.md:54` · `app/docs/LEIS.md:119` |
| 14 | B6, aviso de HE vira recusa acionável | A obra publica `pendente=0` no desconhecido e ainda publica a medida para exibição. O espelho entrega os avisos ao somador usado pelo reconciliador. A porta protege decisão vigente e competência entregue. Numa aberta sem decisão vigente, essas guardas permitem gravar `nao`. Chamada produtiva direta com `data=None` [nao verificado]. `app/ponto/motor_calculo_v2.py:2152` · `app/ponto/services/espelho.py:419` · `app/ponto/services/he_pendente_lavrado.py:86` · `app/ponto/services/ponta_pequena.py:74` · `app/chamados/reconciliador.py:1609` · `app/ponto/portas/he.py:366` | **BLOQUEIA.** Um estado desconhecido pode virar decisão do sistema. D1b e leitores mínimos do aviso. `x_contrato_v5_2.md:23` · `x_contrato_v5_2.md:44` |
| 15 | B7, devido desconhecido some da Pauta | A obra omite o colaborador no retorno `calcular_devido=True` sem objeto. A correção de folga lê com `.get` e o formatador aceita ausência como lista vazia. Podem subsistir itens da correção de folga, enquanto somem a comparação e seu aviso. `app/ponto/services/fechamento.py:1195` · `app/ponto/services/fechamento.py:1414` · `app/escala/folgas.py:840` · `app/pautas/services.py:117` | **BLOQUEIA.** Regressão da entrega de linha e do aviso ao DP. P8 e item 4 do aval. `x_contrato_v5_2.md:99` · `x_aval.txt:1` |
| 16 | C2, fuzz da grade | A obra acrescenta `identidade_batida` à célula casada, inclusive com identidade de objeto sem PK, e o cartório copia a chave para a ata. O fuzz exige seis chaves. A falha veio na suíte do SHA. `app/escala/utils.py:328` · `app/escala/utils.py:734` · `app/escala/tests/test_grade_fuzz.py:96` · `app/ponto/services/cartorio.py:751` · `x_vizinhos.txt:2` | **BLOQUEIA.** Suíte vermelha por um delta de grade/ata que sai no recorte. C37 exige versão e grupo de HE. `x_contrato_v5_2.md:8` · `x_contrato_v5_2.md:11` · `x_contrato_v5_2.md:190` · `x_contrato_v5_2.md:241` |
| 17 | C4, provas obrigatórias incompletas | O comparador da matriz não cobra IDs, papéis nem rubricas. C19 aceita referência AST como chamador. O teste do TXT pode recusar por `valor=1` antes de atingir a lista não vazia. São lacunas da bateria da obra, com as portas identificadas na seção 5 abaixo. `app/ponto/tests/test_par_pelo_turno_he_c20.py:14` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:73` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:47` · `app/folha/porta_export.py:1500` | **BLOQUEIA.** Falta prova de aceite. P9, rótulos, C19, C30 e §6. `x_contrato_v5_2.md:101` · `x_contrato_v5_2.md:126` · `x_contrato_v5_2.md:158` · `x_contrato_v5_2.md:178` · `x_contrato_v5_2.md:241` |
| 18 | C5, C9 fechado gravado como separado | Na main a projeção exigia E aberta e S órfã com carimbo. A obra projeta todo C9, que agora nasce em par fechado. `lavrar_teto_do_dia --apply` persiste o rótulo antigo, repetido no Cadastro × Realidade. `app/ponto/turnos.py:204` · `app/ponto/turnos.py:1620` · `app/ponto/services/teto_na_lista.py:100` · `app/ponto/services/teto_na_lista.py:109` · `app/escala/services/cadastro_realidade.py:438` | **BLOQUEIA.** O snapshot grava estado falso. A projeção fica fora da lista normal, com a exceção da emenda para mistura silenciosa. `x_contrato_v5_2.md:13` · `x_contrato_v5_2.md:32` · `x_emenda_v3.txt:1` |
| 19 | Segundo vizinho, teste do riscado | A obra publica o aviso de seis minutos com identidade do par e instante. O espelho o entrega, e o teste procura um dicionário completo de quatro chaves. O traceback mostra os quatro valores esperados presentes. `app/ponto/motor_calculo_v2.py:2159` · `app/ponto/services/espelho.py:687` · `app/ponto/services/espelho.py:737` · `app/colaboradores/tests/test_relogio_riscado_calendario.py:155` · `x_vizinhos.txt:26` | **BLOQUEIA.** A suíte está vermelha por formato da asserção. O portão exige a inteira. `x_contrato_v5_2.md:241` · `x_emenda_v3.txt:1` |

| Fila | Código, origem, produtor e motivo |
|---|---|
| F1. Semanal, A fila 1 | **FILA.** O DSR roda antes da HE semanal. A sonda usa `semanal_44`, mas a fábrica do mensal oferece `relogio` ou `legais`. Origem do zero de reflexo na main e produtor de `semanal_44` pelo mensal [nao verificado]. Regime semanal fica fora da cura. A conta C26 continua na bateria. `app/core/regua_cct.py:40` · `app/core/regua_cct.py:378` · `app/ponto/motor_calculo_v2.py:3082` · `app/ponto/motor_calculo_v2.py:3619` · `x_contrato_v5_2.md:238` · `x_contrato_v5_2.md:249` |
| F2. Deduplicação, A fila 2/B fila 2 | **FILA.** A obra desempata por identidade, onde a main guardava a primeira. A chave do banco impede duas marcas persistidas do mesmo colaborador no mesmo instante. Eco de mesmo tipo entre 60 s e 180 s tem produtor e já podia cair na main. Perda de marca legítima com dano [nao verificado]. A garantia mínima P10/C06 continua no aceite. `app/ponto/models.py:109` · `app/ponto/registro_batida.py:187` · `app/ponto/motor_calculo_v2.py:1066` · `app/ponto/motor_calculo_v2.py:1082` · `x_contrato_v5_2.md:116` · `x_contrato_v5_2.md:123` |
| F3. Reservas, A fila 3 | **FILA.** Há reserva de 480 no Comercial e tentativas no leitor de intervalo. O fallback do template aparece no trecho da main descrito pelo laudo. A porta executa esses leitores, mas o caso cadastral que produziria gravado errado e a origem dos demais fallbacks [nao verificado]. A revisão geral sai. C10 e C30 continuam obrigatórios. `app/ponto/motor_calculo_v2.py:1512` · `app/ponto/motor_calculo_v2.py:3800` · `app/ponto/juiz_batida.py:159` · `x_contrato_v5_2.md:148` · `x_contrato_v5_2.md:178` |
| F4. Conta da sombra, A fila 4/B fila 3/C fila 4 | **FILA.** A obra injeta no ramo C9 a HE já publicada pelo motor, e o noturno compartilhado pode mudar o diagnóstico. Fechamento e DIFF produzem `versao='oraculo'` no savepoint. Dano autônomo na lavra oficial [nao verificado]. A conta da sombra sai do aceite e da correção desta volta. `app/ponto/calculador/alimentacao.py:623` · `app/ponto/calculador/regras.py:886` · `app/ponto/services/fechamento.py:1525` · `app/docs/BACKLOG.md:2887` · `x_contrato_v5_2.md:34` |
| F5. `reler`, A fila 5 e parte de B fila 3/C fila 4 | **FILA.** A zeragem nova também alcança folga-feriado sem C9. Os chamadores encontrados para essa figura são testes. A sombra do fechamento chama `rubricas_por_dia`. Produtor financeiro da mutação [nao verificado]. `app/ponto/calculador/periodo.py:550` · `app/ponto/calculador/periodo.py:826` · `app/ponto/tests/test_par_pelo_turno_he_c40.py:40` · `app/ponto/services/fechamento.py:1535` · `x_contrato_v5_2.md:34` |
| F6. Projeções, B fila 1/C filas 1–2 | **FILA.** A projeção ainda colide em `HH:MM` e sentido, e há perdas de prova da ata antiga, do calendário, do espelho e do PDF. Há portas de tela e emissão. A perda de cobertura desde c28 consta no laudo, com origem integral contra a main e dano autônomo [nao verificado]. Famílias e projeções seguem nas fatias 2–4. As escritas de exportada já entram no nº 10. `app/ponto/janela_he.py:210` · `app/ponto/services/espelho.py:748` · `app/escala/services/leitor_celula.py:177` · `app/folha/views.py:247` · `x_contrato_v5_2.md:31` · `x_contrato_v5_2.md:33` |
| F7. Pauta comparativa da exportada, C fila 3 | **FILA.** O comando pede leitura única, que pode devolver o gravado na guardada. Produz Pauta. A retirada dos testes contra a main e efeito sobre o gravado [nao verificado]. A comparação dupla da 09 é extra. O sumiço efetivo do aviso de desconhecido é o nº 15. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197` · `app/ponto/services/fechamento.py:778` · `x_contrato_v5_2.md:238` |
| F8. Catálogos e catracas, C fila 5 | **FILA.** Os deltas descritos são de inventário e selos, com funções ainda presentes. Origem integral contra a main e produtor financeiro [nao verificado]. C19 continua obrigatório para qualquer órfão desta volta. `app/core/tests/test_medida_turno_do_par.py:138` · `app/core/tests/test_medida_turno_do_par.py:640` · `app/ponto/turnos.py:1658` · `app/ponto/tests/test_o280_bateria_da_lei.py:4957` · `x_contrato_v5_2.md:158` · `x_emenda_v3.txt:1` |

## 2. Curas agrupadas por origem e REDs

**Juiz e adaptador, nº 1–2.** No adaptador, associe a proposta contida a todo envelope fechado vencedor, inclusive se tiver um bloco. Use a identidade nas pontas coincidentes e mantenha os blocos legítimos quando o envelope não for creditado. No juiz posicional, feche no próprio turno quando ele já contém a última marca. Consuma outro turno apenas quando o julgamento identificar a marca isolada nele. O mensal, o realizado e a lavra leem essas respostas. `app/ponto/adaptador_motor.py:67` · `app/ponto/adaptador_motor.py:132` · `app/ponto/turnos.py:716` · `app/ponto/turnos.py:1546` · `app/ponto/motor_calculo_v2.py:2707` · `app/ponto/services/dia_pago.py:213`

- **RED 1.** Partido 6x1, 08–17, pausa cadastrada 11–14, janela ativa. Registre `06:45 E, 11:30 S, 11:45 S, 20:30 S` e passe pelo mensal. Cobre envelope `1/4` uma vez, seus 825 min na figura reproduzida, e uma só medida de 75 na Gestão. O fragmento `1/2` de 210 fica sem crédito. Controle de contato e de blocos legítimos. Mutante `len(blocos)>1` na lista de envelopes que podem vetar. `app/ponto/registro_batida.py:187` · `app/ponto/adaptador_motor.py:132` · `app/ponto/services/fechamento.py:414` · `x_laudo_a.md:7` · `x_contrato_v5_2.md:140`
- **RED 2.** Mesmo cadastro, `09:00 E, 10:45 E, 11:00 S, 13:30 S`. Cobre IDs `1/4`, pausa posicional `2/3`, 270 min de envelope e 255 após a pausa de 15 no realizado, cada marca usada uma vez, mensal e linha do dia presentes. Gabarito de rubricas adicionais dessa fixture [nao verificado]. Mutante `next()` que exige um turno unitário externo. `app/ponto/turnos.py:672` · `app/ponto/turnos.py:716` · `app/ponto/turnos.py:1555` · `app/ponto/services/fechamento.py:977`

**Ramos financeiros, nº 3–5.** Preserve no Intermitente a resposta da main no juiz e no corte financeiro, inclusive quando o novo sinal de C9 alcançaria a reposição da saída. No 12x36 antigo, retire o piso da cauda do ramo de excedente por par e use a versão j

[truncado em 20000 de 47873 caracteres]

## 13/12 18:41 · sessao a173b2ff59de · TIPO-DE-BATIDA-DE-PERGUNTA-SEM-AVISO · censo · origem=Code

RESUMO: achado | proximo: fechar sem código pelo recorte medido | onde: app/docs/BACKLOG.md:806

## 1. Mapa da resposta até o espelho

1. **Colaborador responde.** O formulário web e o POST do app chegam ao mesmo núcleo. Ele valida `tipo_resposta` e opções, grava o ato `RESPOSTA` e registra a pergunta e a resposta no fio. No atendimento web, o colaborador lê “Resposta enviada”, o horário que informou e “Aguardando a supervisão conferir”. `app/chamados/views.py:1233` `app/api/views.py:2564–2618` `app/chamados/services/disputa_emissao.py:1470–1508,1598–1603,1640–1647` `app/templates/chamados/partials/_card_atendimento.html:93–108`
2. **Admin valida.** Detalhe e modal chegam a `acao_validar_pergunta` → `validar_pergunta`. A porta relê a resposta sob trava, carimba a validação e chama o plantio. O admin vê a resposta, o horário previsto quando há comparação, os alertas aplicáveis e o resultado geral da validação, inclusive reuso ou recusa. `app/chamados/views.py:483–502` `app/chamados/services/fio.py:843–880` `app/chamados/services/acoes_disputa.py:13–25,57–74` `app/chamados/services/validacao.py:764–797,811–847,892–915` `app/templates/chamados/partials/_pergunta_card.html:33–67` `app/templates/chamados/partials/modal_fio.html:221–234,285–322`
3. **A batida nasce ou é reaproveitada.** `_tipo_pelo_marco` usa primeiro o marco cobrado (`t1`), depois o marco mais próximo na grade (`t2`). Se divergem, `t1` prevalece e a divergência vai à observação interna. Se ambos faltam, há caminho que usa o motivo e grava pendência para o admin. Há também recusas, inclusive para resposta de escape e certas divergências no par de intervalo. A porta `registrar_batida` distingue criação efetiva de reuso, e o plantio vincula a pergunta de origem. `app/chamados/services/materializacao.py:547–611,714–780,1572–1605,1702–1716,1760–1786` `app/ponto/registro_batida.py:219–230`
4. **Depois do ato.** O espelho da API entrega hora, tipo e origem gravados. O calendário mostra as marcações e, quando há inversão posterior, indica de qual tipo para qual, quando e por quem. Essa inversão tem porta e trilha próprias. A renderização do espelho no APK instalado está [nao verificado]. `app/api/views.py:1436–1442` `app/templates/colaboradores/partials/_calendario_grade.html:136–137` `app/ponto/services/flip_batida.py:10–53,64–103`

## 2. Censo dos leitores da pergunta

| Superfície | O que lê hoje |
|---|---|
| Card do admin | Enunciado, estado, resposta e evidências. Quando pode validar, mostra alerta de horário incompatível ou a frase de validação existente. `app/templates/chamados/detalhe_local.html:284–287` `app/templates/chamados/partials/_pergunta_card.html:24–67,90–110` |
| Modal do fio | Enunciado, dia do fato, resposta, pendência e ações. A correção de hora já tem ramo próprio. A gaveta de detalhes repete o enunciado abreviado. `app/templates/chamados/partials/modal_fio.html:159–186,221–234,285–351,481–486` |
| Atendimento web do colaborador | Enunciado e dia, opções para escolha, relógio e opções de escape para hora. No histórico, enunciado, resposta e desfecho. `app/templates/chamados/partials/_card_atendimento.html:90–108,110–179,183–194` |
| Lote do admin | Prévia com enunciado truncado, resposta, previsto e diferença. A classe A pode incluir `hora` e `data_hora`; a classe, por si, não identifica o escopo do aviso. `app/chamados/views_cobrar.py:375–393` `app/templates/chamados/partials/_lote_preview.html:13–27` `app/chamados/services/validacao.py:1300–1337` |
| Histórico do fio | Respostas anteriores e atos da decisão. O follow-up de resposta também leva uma cópia do enunciado. `app/templates/chamados/partials/modal_fio.html:207–219` `app/chamados/models.py:4311` `app/chamados/services/disputa_emissao.py:1640–1647` |
| Outras telas do admin | “No app dele agora” lista pergunta, dia e marco. Encerramento de disputa lista pergunta, estado, marco e dia. “Resolver dia” mostra pergunta, hora declarada e ação disponível. `app/templates/colaboradores/partials/painel_colaborador.html:194–205` `app/templates/chamados/disputa_admin.html:21–29` `app/templates/ponto/partials/_veredito_dia.html:9–22` `app/colaboradores/services/calendario.py:106–138` |
| API do colaborador | `/chamados/v2/` mistura pendentes e histórico da disputa aberta em `perguntas_disputa`. `/disputa/perguntas/` usa `_item` para `perguntas`, `respondidas` e `historico`. Ambos já entregam `pergunta` e `tipo_resposta`. `app/api/views.py:988–1012,1126–1146,2485–2489,2502–2558` |
| API interna de mensageria | A fila de validação entrega enunciado, tipo, resposta e previsto. A consulta do dia entrega enunciado, resposta e vitalidade. `app/api/views_mensageria.py:524–575,1979–1980` `app/ponto/services/dia_do_colab.py:65–75` |
| Push | Abertura e recobrança convidam a responder. A regularização avisa o resultado geral. Esses corpos usam rótulos de motivo ou texto genérico. `app/chamados/services/disputa_emissao.py:1882–1887,1913–1941` `app/chamados/services/fio.py:950–961` |

A fonte para distinguir os formatos é **`PerguntaDisputa.tipo_resposta`**. O catálogo já distingue `hora`, `escolha` e `data_hora`; `conversa` é um atributo separado. Há precedente para compor um texto em `chamados/rotulos.py` e servi-lo aos dois cartões. O filtro de resposta existente é voltado à validação. O aviso preventivo pode ter um único literal no mesmo módulo, com cada leitor usando o estado que já recebe. `app/chamados/models.py:2953–2962,3331–3338` `app/chamados/catalogo/perguntas.py:41–60,112–134` `app/chamados/rotulos.py:114` `app/chamados/templatetags/chamados_tags.py:162–173` `app/templates/chamados/partials/modal_fio.html:309`

## 3. Cliente instalado e menor diff, se o aviso for mantido

**Campo novo no APK instalado:** [nao verificado]. A cópia documenta o cliente Android em outro repositório e cita as duas telas nativas, mas a leitura disponível não comprova o que a versão instalada faz com uma chave nova. O campo existente a aproveitar é **`pergunta`**, somente na apresentação da pergunta pendente. Em `/disputa/perguntas/`, aplique no uso de `_item` que monta `perguntas`. Em `/chamados/v2/`, use a pertença à partição `pendentes`, pois a lista também inclui histórico. Assim a forma do JSON fica igual e o texto gravado, usado em outras telas, continua sendo a fonte do enunciado. A exibição do campo em ambas as telas do APK instalado está [nao verificado]. `app/docs/APP-ATESTADO.md:3–6,157–164` `app/api/views.py:1005–1012,1126–1146,2502–2558` `app/chamados/services/pergunta_no_app.py:106–117`

**Diff proposto.** Um formatador puro em `app/chamados/rotulos.py` e um adaptador em `app/chamados/templatetags/chamados_tags.py`. O card e o modal chamariam o adaptador junto da validação disponível de uma hora declarada. O atendimento web o chamaria junto ao relógio da pergunta pendente. `api_chamados_v2` e `api_disputa_perguntas` usariam o mesmo formatador na apresentação de `pergunta`. É uma proposta de encaixe, com a inclusão do web para cobrir o formulário que o colaborador já usa. O conjunto fica em `chamados/`, seus templates e `api/`, fora de `ponto/`, `folha/`, fechamento e célula. `app/chamados/rotulos.py:114` `app/chamados/templatetags/chamados_tags.py:280–291` `app/chamados/services/validacao.py:195–204` `app/templates/chamados/partials/_pergunta_card.html:54` `app/templates/chamados/partials/modal_fio.html:285` `app/templates/chamados/partials/_card_atendimento.html:100–118` `app/api/views.py:1138,2512,2556` `CLAUDE.md:175–180`

- **Colaborador:** “Quando a marcação pedida está identificada, ela define se a batida será de entrada ou de saída. Confira a hora e o tipo no espelho.” `app/chamados/services/materializacao.py:547–563,749–765` `app/api/views.py:1436–1442`
- **Admin:** “Quando a marcação pedida está identificada, ela define se a batida será de entrada ou de saída. Confira a hora e o tipo no espelho do colaborador.” `app/chamados/services/materializacao.py:547–563,749–765` `app/chamados/services/validacao.py:905–915`

## 4. RED proposto

| Caso | Resultado esperado e um mutante |
|---|---|
| Hora | Uma ocorrência na pergunta pendente do colaborador e na validação correspondente do admin. **Mutante:** formatador sempre devolve vazio. `app/templates/chamados/partials/_card_atendimento.html:117` `app/templates/chamados/partials/_pergunta_card.html:54` `app/templates/chamados/partials/modal_fio.html:285` `app/api/views.py:2556` |
| Escolha | Uma pergunta de escolha fica sem aviso, mesmo com “horário” no enunciado. **Mutante:** decide pelo texto do enunciado. `app/chamados/catalogo/perguntas.py:82–85` |
| Batida falsa | A conferência de identidade de uma batida existente fica sem aviso de plantio. **Mutante:** estende o aviso a toda pergunta sobre uma batida existente. A equivalência entre “batida falsa” e algum motivo específico em produção está [nao verificado]. `app/chamados/catalogo/perguntas.py:112–115` `app/chamados/models.py:2957–2962` |
| Já respondida | Some da apresentação preventiva do colaborador. Com hora declarada, aparece ao admin enquanto a validação estiver disponível; após a validação, fica fora. **Mutante:** acrescenta a frase a toda saída de `_item`, inclusive ao histórico. `app/chamados/services/pergunta_no_app.py:106–117` `app/api/views.py:2523–2536` `app/chamados/services/fio.py:380–383` |
| Conversa | Uma conversa com `tipo_resposta='hora'` fica sem aviso. **Mutante:** remove a condição de `conversa`. `app/chamados/models.py:3331–3338` `app/chamados/tests/test_e1_v15f.py:70` |
| Texto escapado | Enunciado com `<b>&</b>` aparece como texto no HTML, com o aviso legível; no JSON, o valor decodificado continua sendo texto. **Mutante:** marca o enunciado composto como HTML seguro. `app/templates/chamados/partials/_pergunta_card.html:33` `app/templates/chamados/partials/modal_fio.html:163` `app/api/views.py:1138,2512` |

## 5. Padrão e arquivos em comum

**Single Source of Truth / fonte única.** A apresentação lê formato, estado e hora declarada das fontes já usadas. A frase tem uma origem, como o texto de validação compartilhado pelos cartões. L-001 e L-002 regem a origem e os leitores; L-007 rege a escrita do estado; L-130 define resposta vigente. `app/docs/GLOSSARIO.md:11` `app/docs/LEIS.md:59–60,65,153` `app/templates/chamados/partials/_pergunta_card.html:90–98`

| Obra | Interseção com o diff proposto |
|---|---|
| O143 | Nenhuma com os quatro arquivos indicados. `app/escala/services/previsto_cego.py:114` `app/escala/management/commands/lavrar_previsto_cego.py:23` `app/escala/services/cadastro_realidade.py:703` `app/chamados/services/fabrica_da_celula.py:354` `app/docs/BACKLOG.md:1592` |
| PAR-PELO-TURNO | Nenhuma nos pontos documentados para o núcleo e as fatias de TXT, grade/ata/espelho e retrato. Interseção com o diff em andamento [nao verificado]. `app/docs/BACKLOG.md:2160,3323–3325` |
| LOST-UPDATE-AUSENCIA | Nenhuma no serviço de ausência apontado pela fila. `app/docs/BACKLOG.md:2665` `app/ponto/services/ausencia.py:614,1743` |
| DP-LOTE-SEM-TRAVA | A porta principal documentada fica em `ponto/views.py`. `app/api/views.py` é comum **ao achado de fila** sobre justificativa, em outro trecho. Inclusão desse trecho no diff da obra [nao verificado]. `app/docs/BACKLOG.md:2488,3318` `app/ponto/views.py:1938` `app/api/views.py:1950–1970` |
| ESPURIA-TELA-RETRATADA-UM-JEITO | Nenhuma nas telas de calendário, espelho e PDF listadas. `app/docs/BACKLOG.md:2268` |
| TROCA-DE-POSTO-SEM-VINCULO | Nenhuma. O aviso daquela obra está apontado para `vincular_posto`. `app/docs/BACKLOG.md:884` `app/colaboradores/views.py:329` |

O anexo mais recente registra espera pela **SAÍDA NOTURNA** por `materializacao.py` em comum. O recorte de apresentação acima fica fora desse arquivo. A linha 807 da cópia ainda traz o registro anterior. `x3_backlog.md:1` `app/docs/BACKLOG.md:807,2602` `app/chamados/services/materializacao.py:696`

## 6. Decisão da obra e perguntas de lei

**Fechar sem código é a decisão que recomendo pelo recorte.** O HJ-092(A) já decidiu a precedência e destinou os **15 casos em que a grade estava certa** à lista do admin por colaborador e dia. Os **469** ficaram sem ação porque o recorte não permitiu dizer qual tipo estava certo. Entrega efetiva da lista, número de colaboradores distintos, inversões posteriores e dinheiro errado já exportado estão [nao verificado]. Pela L-099, o passivo de batida tem como saída a lista do admin. Pela ENTRADA-DE-OBRA, cabe registrar a saída simples e fechar. `app/docs/PROMPTS.md:2239` `app/docs/RELATO-ARQUIVO.md:46332` `app/docs/BACKLOG.md:806–807` `app/docs/LEIS.md:124` `CLAUDE.md:233–238`

O texto preventivo escolhido no anexo explica a regra antes do envio. Ele apareceria tanto quando os tipos concordam quanto quando divergem e não diria que uma batida específica mudou. O dado sustenta a lista dos 15, mas o alcance de uma queixa de comunicação ainda ativa está [nao verificado]. Isso deixa o aviso geral sem benefício demonstrado no recorte e potencialmente repetitivo. `x1_entrada.md:5,7` `x3_backlog.md:1` `app/chamados/services/materializacao.py:603–611` `CLAUDE.md:175–180,233–238`

**Perguntas de lei a subir: nenhuma neste escopo.** HJ-092(A) responde qual tipo prevalece, L-099 responde o destino do passivo e o anexo escolhe a pergunta de hora como lugar do texto. HJ-092(A) trata do plantio e, por isso, não decide aviso de inversão posterior. A ocorrência dessas inversões no recorte e sua inclusão na queixa estão [nao verificado]. Pela regra de parada, uma lacuna factual desse tipo não sobe como pergunta de lei. `app/docs/PROMPTS.md:2239` `app/docs/LEIS.md:124` `x1_entrada.md:3,7` `app/ponto/services/flip_batida.py:64–103` `CLAUDE.md:199–203`

A leitura foi feita na cópia fornecida. A confirmação independente do hash Git está [nao verificado].

## 13/12 18:40 · sessao c4b6041ec227 · RC1-1-AUSENCIA-SEM-COMPROVANTE · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e o RED-CERTO com banco, depois passar ao opus | onde: app/ponto/services/ausencia.py:475

- **D1.** O campo agora diz “Sem comprovante, o pedido do colaborador é recebido e fica aguardando o documento.” A `0080` existente usa a mesma frase, e o teste confere os dois literais. `app/ponto/models.py:588` · `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16` · `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:70`
- **D2.** O teste usa datas fixas e relê os lançamentos feitos por `criar_ausencia`. O pedido do colaborador entra em `aguardando_documento` e passa a `aguardando_decisao` após o anexo. Os dois lançamentos administrativos sem anexo nascem `aprovada`. O tipo que exige comprovante recebe prazo de 30/06/2026, e o tipo sem exigência recebe `None`. A condição que impede prazo nulo no primeiro caso é `if _precisa_prazo`, calculada pelo tipo e pela presença de anexo. O status explícito é aplicado separadamente. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:27` · `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:55` · `app/ponto/services/ausencia.py:475` · `app/ponto/services/ausencia.py:486` · `app/ponto/services/ausencia.py:942`
- **D3.** O diff contém só os três arquivos do brief. Em produção, as duas alterações se limitam aos literais de `help_text`. `git diff --check` passou. `app/ponto/models.py:588` · `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16` · `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:21`

**RED.** A candidata passou no ensaio em memória com persistência, precedência e efeitos externos simulados. O teste c2 sobre a base c1 falhou na comparação do `help_text` do modelo por faltar “do colaborador”. Cada patch abaixo passou isoladamente em `git apply --check` sobre a candidata e produziu a falha indicada no mesmo ensaio. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37` · `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:74`

**Dúvidas e pendências.** A suíte Django, o RED com persistência real, o SQL efetivo da `0080` e o estado em produção seguem [nao verificado]. [nao verificado]

### Mutantes independentes para `git apply` na raiz

**M1 — Modelo volta à frase c1.** Falha na comparação do `help_text`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:71`

```diff
diff --git a/app/ponto/models.py b/app/ponto/models.py
--- a/app/ponto/models.py
+++ b/app/ponto/models.py
@@ -587,3 +587,3 @@
     exige_documento = models.BooleanField(default=False,
-        help_text='Sem comprovante, o pedido do colaborador é recebido e fica aguardando o documento.')
+        help_text='Sem comprovante, o pedido é recebido e fica aguardando o documento.')
     bloqueia_ponto = models.BooleanField(default=False,
```

**M2 — Migration volta à frase c1.** Falha na comparação do `help_text` da `0080`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:74`

```diff
diff --git a/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py b/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py
--- a/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py
+++ b/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py
@@ -15,3 +15,3 @@
                 default=False,
-                help_text='Sem comprovante, o pedido do colaborador é recebido e fica aguardando o documento.',
+                help_text='Sem comprovante, o pedido é recebido e fica aguardando o documento.',
             ),
```

**M3 — Restaura a recusa do pedido sem comprovante.** Falha com `Documento obrigatorio`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -475,2 +475,4 @@
     _st_inicial, _precisa_prazo = estado_inicial(tipo, bool(documento))
+    if _precisa_prazo and not status:
+        raise AusenciaInvalida('Documento obrigatorio')
     _prazo_doc = None
```

**M4 — Retira o prazo do pedido do colaborador.** A asserção recebe `None` em vez de 30/06/2026. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:41`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -476,3 +476,3 @@
     _prazo_doc = None
-    if _precisa_prazo:
+    if _precisa_prazo and status:
         import datetime as _dt_a4
```

**M5 — Suprime a transição após o anexo.** O estado permanece `aguardando_documento`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:49`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1033,3 +1033,3 @@
             antes={'documento': _nome_antes}, depois={'documento': getattr(ausencia.documento, 'name', None)})
-    if ausencia.status == 'aguardando_documento':
+    if False:
         mudar_estado(ausencia, 'aguardando_decisao', por=por,
```

**M6 — Ignora a aprovação explícita.** Os dois lançamentos administrativos falham na asserção de `aprovada`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:66`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -485,3 +485,3 @@
         data_fim=data_fim, minutos=minutos, hora_extra_100=hora_extra_100,
-        descricao=descricao, status=(status or _st_inicial),
+        descricao=descricao, status=_st_inicial,
         prazo_documento=_prazo_doc, registrado_por=registrado_por,
```

**M7 — Retira o prazo da aprovação para tipo que exige comprovante.** A asserção recebe `None` em vez de 30/06/2026. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:67`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -476,3 +476,3 @@
     _prazo_doc = None
-    if _precisa_prazo:
+    if _precisa_prazo and status != 'aprovada':
         import datetime as _dt_a4
```

**M8 — Atribui prazo à aprovação para tipo sem exigência.** A asserção recebe 30/06/2026 em vez de `None`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:67`

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -476,3 +476,3 @@
     _prazo_doc = None
-    if _precisa_prazo:
+    if _precisa_prazo or status == 'aprovada':
         import datetime as _dt_a4
```

_3121 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
