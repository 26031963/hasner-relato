# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 14:36** · publicado em **17/12/2026 14:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 17/12 14:21 · sessao 4cb51b2449f3 · A4-HISTORICO-UMA-ESPERA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: refazer o RED da colagem antiga com falha na frase | onde: app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:116

A c2 removeu a frase padrão órfã apontada em x_5. `PENDENTE` sem `espera` agora levanta `ValueError`, e o teste antigo que exigia a frase padrão deu lugar a um teste desse contrato. As duas chamadas de produção que podem montar uma palavra `PENDENTE` passam a espera. O bloqueio desta volta é a prova do RED da colagem antiga. `app/ponto/services/dia_decidido.py:259–267,476–479,669–674` · `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:58–64`

## BLOQUEIO

**M1 não demonstra a regressão de texto.** O anexo x_9 registra 147 `ERROR` em m1. A colagem da base chamava o compositor sem `espera`, o que, com a guarda da c2, levanta antes de devolver o rótulo. O RED precisa chegar à comparação entre a frase antiga e a nova na matriz, no drawer e na prévia e CSV. O RED de x_5 era da c1. `x_9_red.txt:2` · `app/ponto/services/dia_decidido.py:265–267,669–674` · `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:116` · `app/ponto/tests/test_drawer_ausencia_no_molde.py:146–149` · `app/relatorios/tests/test_atestados_lote_tela.py:182–192`

## Censo e comportamento

- **Quatro chamadas de produção.** `do_dia` recebe do espelho um pedido filtrado por `ABERTAS` e passa `ESPERA[status]`. O histórico usa `veredito_do_lancamento` e passa o texto de `ESPERA` ou de `get_status_display()`. As outras chamadas, no fim de `do_dia` e em `rotulo_de`, recebem vereditos que excluem `PENDENTE`. O parâmetro continua com um significado, o texto da espera do pedido aberto. O `None` default permite omitir o argumento nos outros vereditos. Nenhum outro órfão apareceu nos pontos tocados. `app/ponto/services/espelho.py:314–332,900–907` · `app/ponto/services/ausencia.py:1030` · `app/ponto/services/dia_decidido.py:217–218,398–431,476–494,498–540,551–556,669–674`
- **Escrita e leitura do rótulo.** `cartao_do_dia` escreve o rótulo inicial e `linha_do_tempo` o substitui para abertos com a mesma composição do dia. O drawer imprime o rótulo na linha e o passa com `escapejs` ao lightbox, que usa `textContent`. A prévia imprime a frase na tabela e em “Documentos faltando”. O CSV escreve a frase em `situacao` e o código em `status`. O PDF do espelho lê `palavra_dia` pronta. A rota de lote oferece HTML, CSV e ZIP. Leitor de e-mail ou consumidor externo do CSV [nao verificado]. `app/ponto/services/dia_decidido.py:571–578,669–674` · `app/ponto/views.py:2103–2125` · `app/templates/ponto/partials/painel_ausencia.html:198,228` · `app/templates/core/_drawer_generico.html:46–67` · `app/templates/relatorios/atestados_lote.html:79–94` · `app/ponto/services/atestados_lote.py:118–131` · `app/relatorios/pdf_espelho.py:625–627` · `app/relatorios/views.py:378–398`
- **Nenhum leitor interno encontrado depende de `Tipo (espera)`.** A busca da lista mira as linhas da tabela de ausências. Os filtros leem datas, tipo e status. Cor e resumo usam o veredito. Filhas são excluídas por `documento_referencia`, e o ZIP resolve colisões pelo nome de arquivo. O selo antigo exigia a presença de `aguardando`, sem depender dos parênteses. As contagens saem das mesmas linhas renderizadas, conforme L1. A c2 usa o compositor existente e mantém separados rótulo, status e veredito. `app/templates/ponto/ausencias.html:97–100` · `app/ponto/services/atestados_lote.py:57–84,145–155` · `app/ponto/services/dia_decidido.py:646–652,669–674,689–703` · `app/ponto/tests/test_linha_do_tempo.py:86–93` · `app/docs/LEIS-UI.md:12–25`
- **Matriz e estados fechados.** São 136 combinações dos 17 tipos do catálogo congelado, dois estados, com e sem anexo, zero e 90 minutos. A frase usa o nome de apresentação seguido de uma espera. O caso cadastrado `Exame (tr.)` preserva o parêntese. Os dois estados abertos reais da árvore constam no mapa. Ao esvaziá-lo, o teste prova que o histórico usa o texto devolvido pelo modelo. Aprovada e rejeitada seguem pelo cartão original, com o mesmo texto e a mesma cor da base. Catálogo vigente e dados reais de produção [nao verificado]. `app/ponto/catalogo/ausencias.py:87–105,161–175` · `app/ponto/services/ausencia.py:1030` · `app/ponto/services/dia_decidido.py:146–149,498–540,669–674` · `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:110–166`

## Testes e limites da prova [nao verificado]

- **M2 a M5.** As falhas listadas em x_9 atingem as asserções esperadas para mapa copiado, mesma frase nos dois estados, corte no parêntese e alteração da rejeitada. **N02 e N03** falham no teste que exige `ValueError` sem espera. **N04** também registra 147 `ERROR`. Para a mutação que omite `espera`, o erro é coerente com a guarda, mas o anexo resumido não traz o traceback para confirmar a causa de cada erro [nao verificado]. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:62–64,110–166` · `app/ponto/services/dia_decidido.py:265–267,673–674`
- **Os dublês limitam o alcance da matriz.** Ela fixa o catálogo, a consulta e `tipo_real`. O drawer usa rota e ORM reais, com storage em memória e um cabeçalho PNG suficiente para a identificação do tipo. Isso cobra o HTML e o título do lightbox. A entrega do arquivo, sua decodificação no navegador e o storage de produção ficam [nao verificado]. O lote usa ORM real e lê o CSV da resposta. As antigas asserções de cardinalidade, veredito, data e resumo têm equivalentes ou cobertura mais forte. A expectativa da frase padrão foi retirada de propósito e substituída pela do erro. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:62–64,88–123` · `app/ponto/tests/test_drawer_ausencia_no_molde.py:116–149` · `app/ponto/models.py:859–868` · `app/ponto/views.py:2207–2224` · `app/relatorios/tests/test_atestados_lote_tela.py:155–192`

## FILA

1. O catálogo já encurta nomes e usa `Licença` tanto para maternidade quanto para paternidade. `app/ponto/catalogo/ausencias.py:129–175`
2. O botão do rodapé usa o partial da L9, mas abre um histórico anual em HTML com consulta própria, só de aprovadas. O teste do drawer cobra a URL e `hx-btn`. `app/templates/ponto/partials/painel_ausencia.html:258` · `app/ponto/views.py:3091–3106,3145` · `app/ponto/tests/test_drawer_ausencia_no_molde.py:137–139`
3. O rodapé de decisão ainda escreve “Aguardando o documento” no template, fora do mapa da espera, ponto anterior de L7. `app/templates/ponto/partials/painel_ausencia.html:322,341` · `app/ponto/models.py:736–745` · `app/docs/LEIS-UI.md:77–80`
4. O push ao DP ainda diz “Aguarda validacao do DP.” mesmo quando o chamado recém-criado registra que falta o documento. `app/ponto/services/ausencia.py:923–946` · `app/ponto/views.py:2773–2784`
5. O alerta do histórico anual ainda imprime emoji, ponto anterior de L10. `app/templates/ponto/historico_atestados.html:10–14` · `app/docs/LEIS-UI.md:120–122`
6. O dia exige a chave em `ESPERA`, enquanto o histórico tem fallback. Os dois estados atuais estão no mapa. `app/ponto/services/dia_decidido.py:146–149,479,674` · `app/ponto/services/ausencia.py:1030`
7. O aviso de reversão monta a espera à mão e pode dizer “o anexo ja esta la” ao devolver ao DP uma ausência sem anexo de um tipo que dispensa documento. A confirmação de envio também tem frases próprias. `app/ponto/views.py:2792–2794,2828–2832` · `app/ponto/services/ausencia.py:1055–1062,1499`

Os quatro blobs conferem com o diff anexado. A cópia é um export sem metadados Git, então a identidade do commit completo fica [nao verificado]. O anexo x_9 relata 125 testes verdes na candidata. A execução independente e a contagem de produção ficam [nao verificado]. `bin/codex_pergunta.sh:860–866` · `x_9_red.txt:1`

## 17/12 14:19 · sessao 30b3447400dd · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 5 | proximo: fechar as entradas de sombra e corrigir os vereditos da matriz | onde: bin/codex_runner_compara.py:492

O anexo registra **40 iguais, sete `NAO COBERTO` e 13 controles declarados mortos no RED**. O laudo abaixo é de leitura. A identidade Git da cópia no hash pedido, a execução dos selos e o estado do vivo ficam [nao verificado]. `x_7_matriz.txt:2–4`

## BLOQUEIO

1. **As entradas internas ainda podem executar código real.** No fluxo nominal, o `PATH` da fixture tem o `codex` falso na frente, o comparador comprova a resolução antes de rodar o wrapper e o titular toma vaga no repositório descartável. Na entrada direta, `--runner` carrega o Python indicado e aceita `fakebin/codex` pelo caminho. `rodar()` aceita qualquer executável regular dentro da pasta e o lança com as permissões do processo. Os argumentos de sandbox só têm efeito se o executável os aplicar. A CLI pública do runner, sem estado preparado nem executor, recusa antes desse ponto. `bin/codex_runner_compara.py:200–209`, `:261–275`, `:312–326`, `:492–504`, `bin/codex_runner.py:369–389`, `:409–420`, `bin/codex_pergunta.sh:671–695`

2. **A proteção de caminho ainda deixa uma janela de escrita fora da cópia.** A checagem barra symlink estático para a raiz principal identificada e arquivo regular já com hardlink. Depois dela, o replay reabre a trilha em append pelo nome e o runner abre JSONL e stderr pelos caminhos originais. Um ancestral trocado entre checagem e abertura pode redirecionar a escrita. `limite.log` tem defesa mais forte por descritor, `O_NOFOLLOW` e contagem de links, mas o diretório ainda é aberto pelo caminho. Com `SIGKILL` no comparador, a limpeza da pasta temporária pode ficar pendente. O timeout de `rodar()` também carece da garantia de encerramento do grupo que o titular usa ao receber EOF. O anexo registra que `vagas.log` cresceu duas linhas e que `bin` vivo ficou igual. O caminho do log e a autoria dessas linhas ficam [nao verificado]. `bin/codex_runner.py:120–149`, `:295–311`, `:371–393`, `bin/codex_runner_compara.py:286–306`, `:521`, `bin/codex_admissao.py:139–163`, `x_7_matriz.txt:6`

3. **Fora do Git, `DIVERGENTE rc 1` atribui ao runner uma decisão que ele não tomou.** A recusa `ARVORE_VIVA_INDETERMINADA` é correta. Ela ocorre na preparação do runner, antes das guardas, e chega ao comparador como mero retorno do subprocesso. O resultado certo para os 40 pares é `NAO EXECUTADO`, com rc global `3`. Vale fechar no pré-check. Se o wrapper já rodou os sete casos exclusivos dele, esses sete podem conservar `NAO COBERTO`. `bin/codex_runner.py:105–118`, `:344–351`, `bin/codex_runner_compara.py:446–452`, `:525–559`, `x_7_matriz.txt:12–20`

4. **O RED de isolamento depende do chamador e pode contar a falha errada como morte.** `replay_vivo()` chama o replay no próprio processo. Ao retirar a guarda do destino, o mutante passa a consultar o pai do comparador, que pode ser `timeout`. O RED conta qualquer perda do texto esperado como morte. Se a execução avançar até um erro de fixture, a exceção do controle pode escapar e derrubar o resumo inteiro. Rode o controle com pai e fixture próprios e exija o efeito previsto, com verificação do destino descartável. O controle de `LOGD` também precisa chegar a uma tentativa de escrita com executor preparado. Hoje entrega pergunta ausente e nenhum executor. `bin/codex_runner_compara.py:286–302`, `:705–713`, `:805–832`, `:546–559`, `bin/codex_runner.py:173–179`, `:369–370`

5. **A matriz pode dizer `IGUAL` com artefato indevido.** `ler()` devolve `None` para diretório, FIFO e symlink pendente, assim como para caminho ausente. Um runner que deixe um diretório em `exec.jsonl` após uma recusa ainda satisfaz a checagem de ausência. Compare existência e tipo antes de comparar bytes. Preserve a distinção para o diretório de `limite.log` plantado de propósito no caso de falha de abertura. `bin/codex_runner_compara.py:245–250`, `:329–330`, `:373–376`, `:470–477`

## Os cinco bloqueios da volta 1

| Volta 1 | Situação na r2 |
|---|---|
| 1. Oráculo recortado, topologia e `final/` | **Curado para os casos citados.** A fixture copia o wrapper byte a byte, relê a cópia e roda o arquivo inteiro com Bash. A topologia sem sítio e a saída em `final/` aparecem como `NAO COBERTO`. `bin/codex_runner_compara.py:96–99`, `:218–221`, `:409–437`, `:484–489` |
| 2. Estado, promoção, fecho e marcador | **Curado para os casos citados.** O titular é o real da cópia. Promoção falha, inventário, zero bruto e falha de `.rc` têm veredito próprio do wrapper. O marcador, quando esperado, é único e o último do stderr. A comparação de artefatos ainda tem o bloqueio 5. `bin/codex_runner_compara.py:100–108`, `:222–223`, `:338–346`, `:355–397`, `bin/codex_pergunta.sh:691–704`, `:1071–1085` |
| 3. Locale e NUL | **Curado nos casos exercitados.** A matriz fornece `C` e `C.UTF-8` aos dois lados. O runner corta a mensagem em bytes e retira NUL como a substituição de comando do Bash. `bin/codex_runner_compara.py:93–112`, `:200–202`, `bin/codex_runner.py:275–283`, `bin/codex_pergunta.sh:1148–1154` |
| 4. Temporário no `bin/` vivo | **Curado no caminho nominal.** O comparador confere o próprio caminho antes de criar o temporário sob `--pasta`. A garantia contra troca de caminho e morte no meio segue no bloqueio 2. `bin/codex_runner_compara.py:513–524`, `bin/codex_runner.py:102–149` |
| 5. Entradas injetadas fora da cópia | **Parcial.** `--replay`, `--runner` e `rodar()` ganharam checagens de destino. A identidade do código executado e o vínculo entre checagem e escrita continuam abertos. `bin/codex_runner_compara.py:279–326`, `:492–504`, `bin/codex_runner.py:344–393` |

## FILA

1. **Delimitar a prova da fixture.** O titular, o raspador e o mascarador vêm da cópia. A fixture provisiona vagas livres com `N=1`, força o censo a aceitar, fornece nomes e envelope sintéticos, fixa uma CPU e o relógio e fornece saúde `200`. O `mv` delega ao real, salvo na falha de `.rc` injetada. O vivo pode recusar no censo, na vaga, no portão ou na montagem do dado antes do mesmo executor. O relógio fixo também impede medir o vencimento da espera por slot. O `124` da matriz é injetado, e a execução do runner tem um teto externo de 10 s. `IGUAL` vale para as guardas 1 e 2 sob esse estado. Nos sete casos marcados o runner nem roda e o veredito é `NAO COBERTO`. Nos demais, há subprocesso do runner mesmo nas recusas com zero chamadas ao executor. O prompt copiado do wrapper prova o repasse de stdin. Ele deixa a resolução, raspagem e montagem para a guarda 3. `bin/codex_runner_compara.py:144–164`, `:183–184`, `:217–244`, `:409–458`, `:484–489`, `bin/codex_pergunta.sh:664–735`, `:872–884`, `:933–959`, `bin/codex_runner.py:387–389`

2. **Fechar o contrato de saída do runner.** Com o wrapper atual, a ajuda automática foi retirada, `LIMITE` vale 75 e o zero bruto vira recusa `3` antes de qualquer fecho. A fonte fornecida ainda pode declarar `LIMITE=256`. Com quota, a API devolve `256` e a porta interna pode terminar com status de processo `0`. Valide o intervalo do status na fonte. O stderr do executor também é repassado literalmente e pode conter uma linha com aparência de sucesso. `bin/codex_pergunta.sh:108`, `bin/codex_runner.py:35–37`, `:322–330`, `:394–424`, `bin/codex_runner_compara.py:501–504`, `:865–866`

3. **Selos.** A leitura estática dos selos conferidos não aponta vermelho pela inclusão dos dois `.py`. Os censos `#G` e `#V` leem fontes nomeadas. O `JUIZ-FECHADA` confere 12 caminhos e os selos que os citam. As varreduras de `bin/*.py` procuram cortes no topo do `RELATO` ou uma âncora específica. Resultado executado [nao verificado]. `bin/tests/test_codex_pergunta.sh:1533–1534`, `bin/tests/test_codex_n_vagas.sh:1368–1372`, `bin/tests/test_wrapper2_lista_fechada.sh:25–45`, `bin/tests/test_parei_estaciona_so_a_obra.sh:426–459`, `bin/tests/test_vigia_arvore_delega_no_relato.sh:29`, `:65–72`

4. **Enxugar o comparador.** Grave em `caso.json` só os cinco campos que o replay consome. Concentre as asserções detalhadas de `.id`, `.rc` e vínculo com `ini/fim` nos casos que provam essas fases. Emita o diff unificado sob demanda e preserve os patches na entrega. Preserve também a prova do falso, a contagem de chamadas, o argv, os bytes e tipos dos artefatos, a ordem do marcador e o efeito específico de cada RED. `bin/codex_runner_compara.py:234`, `:292–309`, `:355–397`, `:447–477`, `:678–682`, `:823–861`

5. **Próxima fatia — guarda 3, em cópia e sombra.** Resolver pergunta e anexos uma vez e montar o prompt de cada lado com os mesmos insumos iniciais, nomes sintéticos e envelope local de um argumento. Medir separadamente a pergunta raspada no `ini` e o dado raspado no prompt. `bin/codex_pergunta.sh:123–126`, `:162–165`, `:832–913`  
   **CENSO FECHADO.** Leitores dos insumos: censo, projeção e revalidação da vaga, raspagem do `ini`, agregador e stdin do executor. Escritores: wrapper para `q.txt`, `ini`, bruto, recorte e `CAB`, e raspador para `SESSAO.md`. `bin/codex_pergunta.sh:422–433`, `:669`, `:841–858`, `:873–913`, `:1074–1089`, `bin/raspar_publico.py:19–40`  
   **RED.** Comparar bytes, ordem e argv. Cobrir troca de symlink após resolução, lista inválida, envelope que falha, UTF-8 inválido, NUL e 299.999, 300.000 e 300.001 bytes após raspar, inclusive corte multibyte. Exigir zero chamadas nas recusas e um efeito específico por mutante. Sem pouso. Troca do wrapper só com aval do Ronald. `bin/codex_pergunta.sh:124–126`, `:551`, `:873–913`, `bin/raspar_publico.py:25–40`, `x_6_aval.txt:1`

## 17/12 14:14 · sessao 6731d50b8229 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo Opus verificador | onde: app/folha/tests/test_bo_deise_destrava.py:303

A gaveta orienta a definir a folga do mês civil da data. Quem tem acesso recebe o botão do Plano de Folgas. Quem precisa encaminhar recebe a instrução na própria data. `app/folha/retrato_folha.py:1061` `app/folha/tests/test_bo_deise_destrava.py:243` `app/folha/tests/test_bo_deise_destrava.py:268`

| Decisão | Alteração e leitores | O que ficou vermelho na base |
|---|---|---|
| Tranca | A lavra consulta `dias_trancados` em lote e consulta `competencia_entregue`. A gaveta revalida pelo C19 e mostra **Competência trancada** sem botão quando a tranca é posterior. O comando de lavra e a sonda passam por esses caminhos. `app/folha/fora_da_folha.py:224` `app/folha/portas_retencao.py:264` `app/folha/retrato_folha.py:1061` `app/folha/management/commands/lavrar_retrato_folha.py:65` `app/folha/management/commands/sondar_botoes_do_retrato.py:69` | A chave era gravada em dia trancado ou competência exportada. O botão sobrevivia à tranca posterior. `app/folha/tests/test_bo_deise_destrava.py:303` `app/folha/tests/test_bo_deise_destrava.py:309` `app/folha/tests/test_bo_deise_destrava.py:314` |
| Linha mista | O resumo conserva **Validar no fio** uma vez. A data com plano ou encaminhamento sai de **Sem porta**, inclusive ao abrir uma foto antiga que gravou os dois. No caso de duas datas, a sonda contou dois estados. `app/folha/retrato_folha.py:987` `app/folha/retrato_folha.py:1129` `app/folha/fora_da_folha.py:274` `app/templates/folha/_retrato_o_que_fazer.html:47` `app/folha/tests/test_bo_deise_destrava.py:324` | O resumo omitia o rótulo de validação e a foto marcava a data da folga como **Sem porta**. `app/folha/tests/test_bo_deise_destrava.py:277` `app/folha/tests/test_bo_deise_destrava.py:324` |
| LIMBO | A lavra grava a classificação e o destino do Plano. A consulta de pai saiu desse caminho. O Beco continua lendo `pais_limbo_vivos`. `app/escala/services/cadastro_realidade.py:213` `app/folha/portas_retencao.py:249` `app/folha/portas_retencao.py:298` `app/escala/services/cadastro_realidade.py:561` | A lavra consultava o pai e gravava `limbo_id`. `app/folha/tests/test_bo_deise_destrava.py:243` `app/folha/tests/test_bo_deise_destrava.py:358` |
| Consultas | A carga lê `FolgaDia` uma vez por janela de meses civis completos. Na fonte em memória, houve uma chamada ao filtro para uma pessoa e uma para três. A janela iniciada em 30/10 viu a folga de 01/10. O juiz manteve a resposta avulsa e recebeu a carga pelo vínculo da data. Cartório, `supra_juiz` e `emitir_furo_retroativo` continuam usando a interface avulsa. `app/escala/alimentacao.py:83` `app/escala/services/cadastro_realidade.py:202` `app/escala/models.py:1380` `app/ponto/supra_juiz.py:162` `app/ponto/services/cartorio.py:1318` `app/ponto/management/commands/supra_juiz.py:150` `app/ponto/management/commands/emitir_furo_retroativo.py:68` | A base fazia duas consultas para dois pares vínculo/mês e três para três pessoas. O caso de janela parcial esperava o filtro por mês completo, e o juiz avulso ainda não aceitava `folgas`. `app/folha/tests/test_bo_deise_destrava.py:344` `app/folha/tests/test_bo_deise_destrava.py:365` `app/folha/tests/test_bo_deise_destrava.py:372` `app/folha/tests/test_bo_deise_destrava.py:389` |
| Dublê | Os selos OS6 e Retrato por motivo alimentam `_carga_do_cadastro`. O selo de retenção exige a chamada com a pessoa, a janela e `com_folgas=True`. `app/folha/tests/test_os6_botao_do_dia.py:19` `app/folha/tests/test_os6_fio_unico_sem_banco.py:153` `app/folha/tests/test_retrato_porta_pelo_motivo.py:138` | O dublê devolvia a resposta mensal inteira e o teste não via a chamada à carga. `app/folha/tests/test_os6_fio_unico_sem_banco.py:153` |

A rodada ampliada executou 181 testes, com 177 aprovados e quatro pulados. Na revisão final, os 43 focais passaram. Os casos selecionados falharam na base, e os 14 mutantes abaixo passaram em `git apply --check` e derrubaram suas asserções quando executados isoladamente em memória. `app/folha/tests/test_bo_deise_destrava.py:277` `app/folha/tests/test_os6_fio_unico_sem_banco.py:243`

O módulo que importa `django.template` ficou sem execução por falta dessa dependência. Suíte completa, SQL em banco e comportamento em produção [nao verificado]. `app/folha/tests/test_retrato_porta_pelo_motivo.py:19`

## Mutantes independentes

**1. Ignorar a tranca só na lavra.** `app/folha/tests/test_bo_deise_destrava.py:303`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -268,5 +268,5 @@
             dono_folga = donos_folga.get(cid, {}).get(d['data'])
             if com_motivos_por_dia:
-                if dono_folga is not None and (cid, d['data']) not in trancados:
+                if dono_folga is not None:
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(dono_folga, empresa.pk, _data)
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
```

**2. Publicar em competência exportada.** `app/folha/tests/test_bo_deise_destrava.py:309`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -227,5 +227,5 @@
             from folha.export import competencia_entregue
 
-            if competencia_entregue(empresa.pk, mes, ano):
+            if False and competencia_entregue(empresa.pk, mes, ano):
                 donos_folga = {}
             else:
```

**3. Ignorar a tranca só na gaveta.** `app/folha/tests/test_bo_deise_destrava.py:314`

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -281,7 +281,5 @@
                                     pode_abrir=pode_abrir, retidos=retidos)
     for dia, plano in planos.items():
-        if (tarefas[dia] or {}).get('razao') == 'competencia_trancada':
-            resultados[dia] = ((), 'sem_acao_exigivel', False)
-        elif pode_abrir(plano['tela']):
+        if pode_abrir(plano['tela']):
             resultados[dia] = ((plano,), 'com_botao', False)
         else:
```

**4. Retirar do resumo as portas das outras datas.** `app/folha/tests/test_bo_deise_destrava.py:277`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1129,6 +1129,4 @@
     if folgas:
         rotulos = [DEFINIR_FOLGA_DO_MES]
-        rotulos.extend(porta['rotulo'] for porta in portas_visiveis or ()
-                       if not (porta['tela'] == 'plano_folgas' and porta.get('data') in folgas))
         if datas_de_resposta_gravadas(linha, folgas):
             rotulos.append(DESTRAVA['colab'])
```

**5. Repetir os rótulos no resumo.** `app/folha/tests/test_bo_deise_destrava.py:277`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1133,5 +1133,5 @@
         if datas_de_resposta_gravadas(linha, folgas):
             rotulos.append(DESTRAVA['colab'])
-        _destrava = ' · '.join(dict.fromkeys(rotulos))
+        _destrava = ' · '.join(rotulos)
     elif portas_visiveis is not None:
         _destrava = texto_das_portas(portas_visiveis)
```

**6. Gravar “Sem porta” junto da orientação de folga.** `app/folha/tests/test_bo_deise_destrava.py:324`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -274,5 +274,5 @@
             if _f == 'nao_sei' and 'folga_do_mes' not in _publicacao:
                 _sem_leitura.append(_data)
-            if _f == 'nada' and 'folga_do_mes' not in _publicacao:
+            if _f == 'nada':
                 _sem_porta.append(_data)
             if _acao['acao']:
```

**7. Deixar “Sem porta” reaparecer ao ler uma foto antiga.** `app/folha/tests/test_bo_deise_destrava.py:324`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -987,11 +987,5 @@
 def linha_do_colab(retrato, colab_id):
     """A linha com os dias do colaborador na leitura do retrato gravado."""
-    from folha.portas_retencao import folgas_do_mes_gravadas
-
-    linha = linhas_por_colab_do_retrato(retrato).get(str(colab_id))
-    if linha is not None and (folgas := folgas_do_mes_gravadas(linha)):
-        return dict(linha, **{campo: [dia for dia in linha.get(campo) or () if dia not in folgas]
-                              for campo in ('dias_sem_porta', 'dias_sem_leitura')})
-    return linha
+    return linhas_por_colab_do_retrato(retrato).get(str(colab_id))
 
 
```

**8. Usar o primeiro vínculo em todas as datas.** `app/folha/tests/test_bo_deise_destrava.py:344`

```diff
--- a/app/ponto/supra_juiz.py
+++ b/app/ponto/supra_juiz.py
@@ -184,5 +184,5 @@
 
     def _f(data):
-        return _insumos_do_vinculo(vinculo_do_dia(colaborador_id, data, escalas, celulas=celulas), data, _cache,
+        return _insumos_do_vinculo(escalas[0] if escalas else None, data, _cache,
                                    celulas.get((colaborador_id, data)), julgar_vinculo, folgas=folgas)
     return _f
```

**9. Reusar a resposta de um mês em outro.** `app/folha/tests/test_bo_deise_destrava.py:344`

```diff
--- a/app/ponto/supra_juiz.py
+++ b/app/ponto/supra_juiz.py
@@ -220,5 +220,5 @@
                 'sem_vinculo_em_dia_de_trabalho': bool(celula is not None and celula.trabalha
                                                        and not julgar_vinculo(data, celula.ata).apos_demissao)}
-    k = (ec.pk, data.year, data.month)
+    k = ec.pk
     if k not in cache:
         argumento = {} if folgas is None else {'folgas': folgas}
```

**10. Voltar a consultar e gravar o pai LIMBO da pessoa.** `app/folha/tests/test_bo_deise_destrava.py:243` `app/folha/tests/test_bo_deise_destrava.py:358`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -270,4 +270,9 @@
                 if dono_folga is not None and (cid, d['data']) not in trancados:
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(dono_folga, empresa.pk, _data)
+                    from chamados.services.limbo_folgas import pais_limbo_vivos
+
+                    pai = pais_limbo_vivos([cid]).get(cid)
+                    if pai is not None:
+                        _publicacao['folga_do_mes']['limbo_id'] = pai.pk
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
```

**11. Trocar a carga em lote pela consulta por par vínculo/mês.** `app/folha/tests/test_bo_deise_destrava.py:372`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -222,5 +222,5 @@
     ini = min(map(min, candidatas.values()))
     fim = max(map(max, candidatas.values()))
-    _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs, com_folgas=True)
+    _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs)
     folgas = {cid: [dia for dia in dias if cadastro[cid, ini](dia)['folga_nao_definida']]
               for cid, dias in candidatas.items()}
```

**12. Cortar da carga as folgas fora das datas candidatas.** `app/folha/tests/test_bo_deise_destrava.py:365`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -205,5 +205,6 @@
 
             vinculos = sorted({ec.pk for escalas in escs.values() for ec in escalas})
-            insumos['folgas'] = folgas_do_periodo(vinculos, ini, fim)
+            insumos['folgas'] = {pk: frozenset(d for d in dias if ini <= d <= fim)
+                                 for pk, dias in folgas_do_periodo(vinculos, ini, fim).items()}
         for cid in cids:
             cad[(cid, ini)] = cadastro_do_dia(col[cid], escs.get(cid, []), celulas, **insumos)
```

**13. Fazer o juiz aceitar qualquer folga do vínculo, independentemente do mês e ano.** `app/folha/tests/test_bo_deise_destrava.py:389`

```diff
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -1390,6 +1390,5 @@
             return False
         if folgas is not None:
-            return not any(d.year == data.year and d.month == data.month
-                           for d in folgas.get(self.pk, ()))
+            return not folgas.get(self.pk)
         return not FolgaDia.objects.filter(
             escala_colaborador=self, data__year=data.year, data__month=data.month).exists()
```

**14. Voltar a dublar a resposta mensal inteira.** `app/folha/tests/test_os6_fio_unico_sem_banco.py:153`

```diff
--- a/app/folha/tests/test_os6_botao_do_dia.py
+++ b/app/folha/tests/test_os6_botao_do_dia.py
@@ -18,11 +18,5 @@
 
 def cadastro_com_folga_definida():
-    def carga(por_jan, colabs, *, com_folgas=False):
-        def ler_dia(data):
-            return {'folga_nao_definida': False}
-
-        return {}, {(cid, ini): ler_dia for (ini, _), cids in por_jan.items() for cid in cids}
-
-    return patch('escala.services.cadastro_realidade._carga_do_cadastro', side_effect=carga)
+    return patch('escala.services.cadastro_realidade.folgas_indefinidas_do_mes', return_value={})
 
 
```

## 17/12 14:12 · sessao 407a3152c2c4 · CAL-RODAPE-E-PDF-SEM-CERTIDAO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: testar a associação entre data, estado e rótulo no PDF | onde: app/relatorios/tests/test_furos_pdf_vocabulario.py:155

## BLOQUEIO

**O bloqueio da c1 foi curado no ponto em que o rótulo se perdia.** A view agora leva o estado e o `status_rotulo` da mesma data para `semanas_calendario`. O PDF pinta a célula pelo estado e imprime o rótulo inteiro, com escape, uma vez por par distinto. A legenda segue a ordem do vocabulário e depois a ordem alfabética dos rótulos de cada estado. A mudança fica na apresentação. `app/relatorios/views.py:1604` · `app/relatorios/views.py:1613` · `app/relatorios/furos.py:199` · `app/relatorios/furos_pdf.py:60` · `app/relatorios/furos_pdf.py:89` · `app/relatorios/furos_pdf.py:105`

| Caso da c1 | Origem do texto que chega à legenda |
|---|---|
| Isento sem batida | A lavra retorna `ok` com “isento de ponto”. A porta grava o par e o D4 lê o rótulo lavrado. `app/ponto/status_dia.py:52` · `app/ponto/status_dia.py:94` · `app/ponto/status_dia.py:147` · `app/ponto/portas/celula.py:1192` · `app/ponto/portas/celula.py:1199` · `app/ponto/status_dia.py:287` |
| Dia em andamento com saída | O D4 retorna `aberto` com “Dia em andamento: as batidas do dia tem saida, e o dia ainda nao encerrou” quando há batida, o dia segue em curso e o ramo de turno vivo já foi descartado. `app/ponto/status_dia.py:56` · `app/ponto/status_dia.py:280` · `app/ponto/status_dia.py:283` |
| Próprio dia de trabalho, antes do fim e sem batida | O D4 retorna `previsto` com “Dia ainda nao encerrado, sem batida”. A condição `data <= hoje` escolhe essa frase no ramo `previsto`. `app/ponto/status_dia.py:61` · `app/ponto/status_dia.py:314` · `app/ponto/status_dia.py:319` |

Nos três casos, o calendário lê o D4 para a janela inteira e publica `status` e `status_rotulo` no dia. O dataset entrega esse calendário em `card['cal']`, e a view encaminha o par à legenda. `app/colaboradores/services/calendario.py:716` · `app/colaboradores/services/calendario.py:779` · `app/colaboradores/services/calendario.py:841` · `app/relatorios/furos.py:184` · `app/relatorios/views.py:1613` · `app/relatorios/furos_pdf.py:108`

**Dias sem par.** Todo dia retornado pelo calendário tem as duas chaves. O D4 resolve lavra vazia pelos ramos de relógio, natureza ou disponibilidade, e usa o rótulo do vocabulário quando só o rótulo lavrado está vazio. Se uma data faltar no mapa, o PDF imprime o número sem a cor de estado e sem item de legenda. O preenchimento fora do intervalo fica em branco. Se faltar uma chave em um dia entregue à view, a indexação levanta `KeyError` antes do PDF. Dados lavrados fora do contrato em produção [nao verificado]. `app/ponto/status_dia.py:195` · `app/ponto/status_dia.py:287` · `app/ponto/status_dia.py:291` · `app/ponto/status_dia.py:308` · `app/colaboradores/services/calendario.py:841` · `app/relatorios/views.py:1613` · `app/relatorios/furos.py:194` · `app/relatorios/furos_pdf.py:57` · `app/relatorios/furos_pdf.py:94`

**Leitores de `semanas`.** Os dois leitores desse cartão na árvore são a grade e a legenda do PDF. O teste direto já fabrica a nova tupla, e o teste da rota passa pela view. O HTML inclui a grade com `card.cal.dias` e `card.cal.resumo`. O espelho individual e a gestão de HE produzem suas próprias `semanas`. A busca na cópia encontrou a rota de furos como única chamada de produção ao gerador. `app/relatorios/furos_pdf.py:54` · `app/relatorios/furos_pdf.py:92` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:31` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:151` · `app/templates/relatorios/furos.html:44` · `app/ponto/views.py:203` · `app/ponto/services/gestao_he.py:328` · `app/relatorios/views.py:1625`

**Tamanho da legenda.** Os escritores da árvore produzem até **14 pares distintos**, com **743 caracteres** ao juntar todos, incluindo título e separadores. São 11 rótulos do vocabulário e três variantes fixas. Feriado vira `folga`, e o tipo de ausência escolhe entre `falta` e `ausencia`. O calendário guarda o texto do chip de ausência e o indicador de feriado em campos próprios. Esses dados podem variar por dia sem multiplicar os itens da legenda. O D4 também aceita texto já gravado na célula, cujo conteúdo em produção fica [nao verificado]. No anexo, o caso de 11 itens e dois cartões coube em uma página. A legenda usa 7 pt com entrelinha de 9 pt. A legibilidade impressa e a paginação com os 14 itens ficam [nao verificado]. `app/ponto/status_dia.py:30` · `app/ponto/status_dia.py:52` · `app/ponto/status_dia.py:56` · `app/ponto/status_dia.py:61` · `app/ponto/status_dia.py:289` · `app/ponto/status_dia.py:310` · `app/colaboradores/services/calendario.py:783` · `app/colaboradores/services/calendario.py:865` · `app/relatorios/furos_pdf.py:105` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:113` · `x_9_red.txt:1`

## RED e mutantes

O anexo registra **258 testes verdes** na candidata e falha nos cinco mutantes. Os nomes das falhas batem com as asserções abaixo. Os valores dos tracebacks e o RED contra a base inteira ficam [nao verificado]. `x_9_red.txt:1` · `x_9_red.txt:2` · `x_9_red.txt:7` · `x_9_red.txt:9` · `x_9_red.txt:12` · `x_9_red.txt:14` [nao verificado]

| Mutante | O que a falha cobre |
|---|---|
| Rótulo genérico | A rota acusa a troca das três frases. Os testes de ordem e de 11 estados também cobram texto específico. O teste de cor perde os textos de ausência que procura. `x_9_red.txt:2` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:88` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:101` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:121` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:155` |
| Rótulo do dia anterior | A lista ordenada da rota acusa a associação de cada estado ao texto de outro dia. `x_9_red.txt:7` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:130` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:155` |
| Um rótulo por estado | Somem o segundo texto de `ausencia` e seu fundo. `x_9_red.txt:9` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:88` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:103` |
| Legenda sem cor | O teste dedicado cobra tanto a cor dos dois textos quanto os dois fundos. A lacuna apontada na c1 está coberta. `x_9_red.txt:12` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:92` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:103` |
| Estado ausente | Aparecem um item e um fundo a mais. O caso sem cartões também exige ausência de legenda. `x_9_red.txt:14` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:88` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:104` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:111` |

Os dois testes que passam nesses cinco mutantes verificam a igualdade entre as chaves das paletas e do vocabulário, e as cores de fundo e número de cinco células. Nenhum dos cinco mutantes altera diretamente essas regras. `app/relatorios/tests/test_furos_pdf_vocabulario.py:62` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:67` · `x_9_red.txt:2`

## FILA

1. **Faltou girar o par inteiro entre datas na view.** Esse mutante preserva o conjunto ordenado da legenda e troca as cores dos dias. O teste da rota lê só a legenda, enquanto o teste que confere a cor de cada número monta as semanas diretamente. A asserção que falta é conferir também a cor por data no PDF da rota. `app/relatorios/views.py:1613` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:31` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:74` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:155`
2. **Pendência anterior do HTML.** `sem_certidao` e `sem_dados` ainda compartilham o fundo da célula, embora tenham cards distintos no rodapé. `ausencias` e `previstos` já são contados pelo serviço e continuam sem card próprio. `app/templates/colaboradores/partials/_calendario_grade.html:79` · `app/templates/colaboradores/partials/_calendario_grade.html:173` · `app/templates/colaboradores/partials/_calendario_grade.html:208` · `app/colaboradores/services/calendario.py:913`

Os três blobs alterados conferem com o diff fornecido. A identificação Git independente do commit completo fica [nao verificado]. A execução dos testes é a registrada no anexo. Na leitura, duas janelas em `status_dia.py` passaram do limite aproximado de 120 linhas sem justificativa prévia. `x_1_diff.patch:1` · `x_9_red.txt:1` · `app/ponto/status_dia.py:30` · `app/ponto/status_dia.py:195`

## 17/12 14:11 · sessao 32ab96b9dd38 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: repetir a volta com fixtures em uma raiz autorizada | onde: .gitignore:53

A volta é **descartada, rc 3**, pela regra do brief. Rodei o selo com `TMPDIR` sob `bin/`. O selo criou e removeu diretórios temporários `logs/`, que casam com a regra de arquivos ignorados. O diff restante tem três arquivos: `bin/acorda.py`, `bin/rc_sem_colher.py` e `bin/tests/test_colher_rc.sh`. (`.gitignore:53`, `bin/tests/test_colher_rc.sh:6`, `bin/tests/test_colher_rc.sh:68`)

Na execução local dessa volta, os oito casos falharam na base com rc 1, os 44 casos passaram na candidata com rc 0 e cada um dos 14 mutantes abaixo falhou com rc 1 no caso indicado. A conferência do Code e do Opus, os selos protegidos e o comportamento em produção ficam [nao verificado]. (`bin/tests/test_colher_rc.sh:1363`)

| Decisão | Causa, cura e leitores | Caso |
|---|---|---|
| 1. Verificador | O prazo da fila e `CODEX_RESULTADO` são do construtor. O leitor de `FIM` reconhece a linha exata de `LIMITE`, e o juiz rejeita motivo de vez para o verificador, inclusive em `FIM` já gravado. (`bin/codex_pergunta.sh:828`, `bin/codex_pergunta.sh:938`, `bin/codex_pergunta.sh:940`, `bin/codex_pergunta.sh:955`, `bin/codex_pergunta.sh:1155`, `bin/acorda.py:301`, `bin/rc_sem_colher.py:572`) | `bin/tests/test_colher_rc.sh:1158` |
| 2. Suíte direta | A trava escreve a recusa antes de chamar o teste. Com rc 75, o leitor exige a frase da trava no trecho da chamada e verifica se há sinais de execução de teste nesse trecho. O juiz lê `SUITE_SEM_VEZ` e mantém o gatilho. (`bin/trava_teste.sh:36`, `bin/trava_teste.sh:42`, `bin/suite.sh:888`, `bin/acorda.py:322`, `bin/rc_sem_colher.py:651`) | `bin/tests/test_colher_rc.sh:1170` |
| 3. Republicação | A comparação com a publicação anterior descartava a recusa. O juiz usa o par e a identidade do recibo para manter os 120 s tanto de `RECUSA` quanto de `FIM` sem vez. O lançador consulta esse prazo antes do GO. (`bin/rc_sem_colher.py:651`, `bin/rc_sem_colher.py:798`, `bin/acorda.py:559`) | `bin/tests/test_colher_rc.sh:1194` |
| 4. Diretório | A reconciliação usava a lease da pasta encontrada no caminho. `RESERVADO` agora carrega dispositivo e inode, e a reconciliação exige essa identidade antes de gravar morte. O juiz ainda lê as reservas de três campos. (`bin/acorda.py:436`, `bin/acorda.py:587`, `bin/acorda.py:601`, `bin/rc_sem_colher.py:356`, `bin/rc_sem_colher.py:547`) | `bin/tests/test_colher_rc.sh:1215` |
| 5. Baixa | Uma reserva sem `FIM` bloqueava outros pares e podia omitir o lançador do aviso. O juiz mostra o lançador e o motivo em `OBRA PARADA`. Sob `lanca.lock`, a baixa verifica os processos registrados e a lease da etapa, inclusive a do inode original se a pasta foi movida. O `FIM` manual fecha a reserva e libera os outros pares. O recibo do lançador continua sendo a fonte do resultado. (`bin/rc_sem_colher.py:486`, `bin/rc_sem_colher.py:1057`, `bin/acorda.py:456`, `bin/acorda.py:468`, `bin/rc_sem_colher.py:405`) | `bin/tests/test_colher_rc.sh:1243` |
| 6. Legado | O `LANCADO` antigo com PID único entrava no conjunto de reservas abertas. O parser reconhece o formato, e o juiz conserva a deduplicação do próprio par sem gerar o aviso de reserva órfã. (`bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:390`, `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:774`) | `bin/tests/test_colher_rc.sh:1291` |
| 7. rc 1 comum | `_diagnostico` acrescentava `motivo ausente` ao vermelho comum. O diagnóstico vazio agora deixa a linha em `rc=1`. (`bin/rc_sem_colher.py:577`, `bin/rc_sem_colher.py:1374`) | `bin/tests/test_colher_rc.sh:1306` |
| 8. Offset | Um marcador anterior no `.out` compartilhado poderia classificar o 75 atual. O leitor usa o inode e o offset registrados antes do GO e lê até o tamanho observado ao colher o retorno. O caso exige divergência mesmo com um `LIMITE` válido na chamada anterior. (`bin/acorda.py:301`, `bin/acorda.py:311`, `bin/acorda.py:347`, `bin/acorda.py:588`) | `bin/tests/test_colher_rc.sh:1312` |

A porta da sessão é `bin/acorda.py --baixa-manual GATILHO LANCADOR MOTIVO`, com os dois caminhos relativos à raiz. O juiz e `colher_rc.py` compartilham o parser da trilha. (`bin/acorda.py:468`, `bin/acorda.py:617`, `bin/rc_sem_colher.py:356`, `bin/colher_rc.py:113`)

### Patch para o selo protegido

O patch passou em `git apply --check`. A expectativa de `rc=1` sem sufixo já consta de `test_rc_sem_colher.sh`. A execução dos dois selos protegidos fica [nao verificado]. (`bin/tests/test_acorda.sh:168`, `bin/tests/test_acorda.sh:950`, `bin/tests/test_rc_sem_colher.sh:1151`, `bin/tests/test_rc_sem_colher.sh:1163`)

```diff
--- a/bin/tests/test_acorda.sh
+++ b/bin/tests/test_acorda.sh
@@ -167,5 +167,5 @@
 
 # Eventos na ordem (o FIM incluido) e as sete colunas de cada linha: escritor, instante, SHA do plano, reserva
-# (publicacao, identidade do gatilho, tipo), PID, e o FIM com o PID do LANCADO do mesmo par, codigo, instante e recibo.
+# (publicacao, identidade do gatilho, tipo, dev:inode da pasta), PID e o FIM do mesmo par, com codigo, instante e recibo.
 _rastro() {
   local atual='' esperado
@@ -180,5 +180,6 @@
       $2 == "SHA_PLANO" { if ($7 !~ /^[0-9a-f]{40}$/) ruim(); next }
       $2 == "RESERVADO" || $2 == "SEM_GO" {
-        if (n != 3 || d[2] !~ /^[0-9]+:[0-9a-f]{64}$/ || d[3] !~ /^(red|mutantes|inteira|verificador)$/) ruim(); next }
+        if (n != 4 || d[2] !~ /^[0-9]+:[0-9a-f]{64}$/ || d[3] !~ /^(red|mutantes|inteira|verificador)$/ ||
+            d[4] !~ /^[0-9]+:[0-9]+$/) ruim(); next }
       $2 == "RECUSA" {
         if (n != 6 || d[1] !~ /^[0-9a-f]{40}$/ || d[5] !~ /^(SEM_VAGA|META_OCUPADA|PAUSADO)$/ ||
@@ -947,7 +948,5 @@
   _rastro "$andou"
   _orfao "$A/devolvido"
-  local detalhe=''
-  if [[ "$4" == 1 ]]; then detalhe=' (divergencia: motivo ausente)'; fi
-  _igual "devolvido ($1)" "RC SEM COLHER OBRA-SELO $fica/r.rc $(date -r "$O/$fica/r.rc" +%H:%M) rc=$4$detalhe" \
+  _igual "devolvido ($1)" "RC SEM COLHER OBRA-SELO $fica/r.rc $(date -r "$O/$fica/r.rc" +%H:%M) rc=$4" \
     "$(cat "$A/devolvido")"
 }
```

### Mutantes da f3

**1.** Aceitar motivo de vez gravado para o verificador volta a esconder o `75` da sessão. (`bin/tests/test_colher_rc.sh:1158`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -572,4 +572,3 @@
     def _sem_vez(t):
-        return (len(t.fim) >= 3 and t.fim[0] == '75' and t.fim[1].isdigit() and t.motivo in AC.SEM_VEZ
-                and t.reserva[2:3] != ('verificador',))
+        return (len(t.fim) >= 3 and t.fim[0] == '75' and t.fim[1].isdigit() and t.motivo in AC.SEM_VEZ)
 
```

**2.** Aceitar a frase da trava após execução de testes mantém a posição indevidamente. (`bin/tests/test_colher_rc.sh:1170`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -323,3 +323,3 @@
                     rodou |= bool(_RODOU_SUITE.match(linha)) [nao verificado]
-            if suite and recusou and not rodou: [nao verificado]
+            if suite and recusou: [nao verificado]
                 provas.add(('75', 'SUITE_SEM_VEZ'))
```

**3.** Voltar a exigir a mesma publicação libera GO aos 60 s. (`bin/tests/test_colher_rc.sh:1194`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -650,3 +650,3 @@
 
-    def _vez(self, rc, lanca, foto, recibo):
+    def _vez(self, rc, lanca, versao, foto, recibo):
         par = self._rel(rc), self._rel(lanca)
@@ -654,3 +654,3 @@
         for t in self.trilha.tentativas.get(par, ()):
-            if not self._mesmo_recibo(t, foto) or not self._sem_vez(t):
+            if not self._mesmo_recibo(t, foto) or t.reserva[0] != versao or not self._sem_vez(t):
                 continue
@@ -662,3 +662,3 @@
         espera = int(tentativa.fim[1]) / 10**9 if tentativa else None
-        if recusa and recusa[2][2] == self._chave_recibo(foto):
+        if recusa and recusa[2][1:3] == (versao, self._chave_recibo(foto)):
             espera = max(espera or 0, recusa[0])
@@ -698,3 +698,3 @@
             recibo = self.le_rc(saida) if existe_saida else None
-            recusa, espera = self._vez(rc, lanca, foto, recibo)
+            recusa, espera = self._vez(rc, lanca, versao, foto, recibo)
             if recusa and recibo:
```

**4.** Tirar a comparação com o inode registrado permite gravar morte com a lease original viva. (`bin/tests/test_colher_rc.sh:1215`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -436,3 +436,3 @@
             lease = ADM._abre_wt(etapa)
-            if _inode(os.fstat(lease)) != t.reserva[3] or not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
+            if not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
                 continue
```

**5.** Retirar a sondagem da lease original permite baixar uma reserva cuja pasta movida segue travada. (`bin/tests/test_colher_rc.sh:1243`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -497,4 +497,2 @@
                     atual = _inode(os.fstat(lease))
-                if len(t.reserva) == 4 and t.reserva[3] != atual and _flock_no_inode(t.reserva[3]):
-                    raise ValueError('lease do diretorio reservado ainda viva')
                 trilha.seek(0, os.SEEK_END)
```

**6.** Tratar o PID legado como reserva aberta expõe a obra. (`bin/tests/test_colher_rc.sh:1291`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -337,3 +337,3 @@
     def aberta(self):
-        return not (self.fim or self.sem_go or self.legado)
+        return not (self.fim or self.sem_go)
 
```

**7.** Retirar o diagnóstico vazio devolve o sufixo ao rc 1 comum. (`bin/tests/test_colher_rc.sh:1306`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -577,4 +577,2 @@
     def _diagnostico(codigo, motivo='', papel=''):
-        if codigo == '1' and not motivo:
-            return ''
         if motivo == 'LIMITE' and codigo == '75':
```

**8.** Ler desde o byte zero reaproveita o `LIMITE` da chamada anterior. (`bin/tests/test_colher_rc.sh:1312`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -310,3 +310,3 @@
                 return 'MOTIVO_ILEGIVEL'
-            arquivo.seek(offset)
+            arquivo.seek(0)
             restante = info.st_size - arquivo.tell()
```

### Seis mutantes da f2 contra a candidata

Reconstruí os seis pelos casos do selo, incluindo os dois do contrato. A identidade literal com os patches originais fica [nao verificado]. (`bin/tests/test_colher_rc.sh:974`, `bin/tests/test_colher_rc.sh:1124`)

**1.** Excluir `SEM_VAGA` dos motivos de vez devolve o recibo à sessão antes da retomada. (`bin/tests/test_colher_rc.sh:974`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -573,3 +573,3 @@
         return (len(t.fim) >= 3 and t.fim[0] == '75' and t.fim[1].isdigit() and t.motivo in AC.SEM_VEZ
-                and t.reserva[2:3] != ('verificador',))
+                and t.reserva[2:3] != ('verificador',) and t.motivo != 'SEM_VAGA')
 
```

**2.** Tratar todo 75 como `LIMITE` apaga a divergência do 75 sem prova. (`bin/tests/test_colher_rc.sh:1037`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -579,3 +579,3 @@
             return ''
-        if motivo == 'LIMITE' and codigo == '75':
+        if codigo == '75':
             return f'{papel}: LIMITE'
```

**3.** Descartar a linha exata do wrapper apaga o diagnóstico de limite. (`bin/tests/test_colher_rc.sh:1052`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -317,3 +317,3 @@
                     if linha == _LIMITE:
-                        return 'LIMITE' if codigo == '75' else 'MOTIVO_CONTRADITORIO'
+                        continue
                     elif linha.startswith(b'codex: LIMITE'):
```

**4.** Exigir `r.rc` impede o `FIM` de morte sem recibo. (`bin/tests/test_colher_rc.sh:1081`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -438,3 +438,3 @@
                 continue
-            if os.path.lexists(recibo) and (not t.saida_anterior or identidade(recibo) != t.saida_anterior):
+            if not os.path.lexists(recibo) or (not t.saida_anterior or identidade(recibo) != t.saida_anterior):
                 continue
```

**5.** Pular o `flock` na reconciliação declara morte com a lease viva. (`bin/tests/test_colher_rc.sh:1096`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -436,3 +436,3 @@
             lease = ADM._abre_wt(etapa)
-            if _inode(os.fstat(lease)) != t.reserva[3] or not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
+            if _inode(os.fstat(lease)) != t.reserva[3] or not ADM._mesmo_inode(lease, etapa):
                 continue
```

**6.** Tratar um PID de outro início como o processo registrado cala o aviso de PID reaproveitado. (`bin/tests/test_colher_rc.sh:1124`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -414,3 +414,3 @@
     if inicio.isdigit() and str(atual) != inicio:
-        return 'reaproveitado'
+        return 'vivo'
     return 'morto' if estado in ('Z', 'X') else 'vivo'
```

## 17/12 14:06 · sessao 6333569eef3b · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado 7 | proximo: Code rodar a matriz e conferir os REDs, depois Opus verificar | onde: bin/codex_runner_compara.py:492

A execução local de `--red` terminou com **40 iguais, 0 divergentes, 7 não cobertos e 0 não executados**. Os **40 mutantes da matriz** e os **13 mutantes dos controles** foram detectados. A limpeza deixou somente `bin/codex_runner.py` e `bin/codex_runner_compara.py` modificados sobre a base informada. (`bin/codex_runner_compara.py:492`, `bin/codex_runner_compara.py:685`, `bin/codex_runner_compara.py:835`)

| Decisão | Entrega |
|---|---|
| 1 | O comparador copia o wrapper byte a byte e o executa inteiro em um repositório descartável, com configuração, vagas provisionadas e titular da lease. A fixture fornece um veredito local para o censo e um envelope falso. (`bin/codex_runner_compara.py:167`, `bin/codex_runner_compara.py:212`, `bin/codex_runner_compara.py:409`) |
| 2 | Antes de chamar o wrapper, o comparador confere o primeiro diretório do `PATH`, o resultado de `command -v codex` e a resposta do falso. Falha da prova dá rc 3. (`bin/codex_runner_compara.py:261`, `bin/codex_runner_compara.py:409`, `bin/codex_runner_compara.py:492`) |
| 3 | A matriz só conta como igual o resultado das guardas 1 e 2. O runner recebe o prompt já montado na fronteira do executor e recusa o fecho quando o rc bruto é zero. (`bin/codex_runner_compara.py:409`, `bin/codex_runner_compara.py:484`, `bin/codex_runner.py:394`) |
| 4 | O comparador exige marcador único na última linha, com rc e motivo, ou ausência conforme o caso. Uma linha vazia depois do marcador reprova. `stdout` é conferido separadamente. (`bin/codex_runner_compara.py:338`, `bin/codex_runner_compara.py:355`) |
| 5 | Os casos de `LIMITE` rodam em `C` e `C.UTF-8`. `é429é` deu `75 LIMITE` em `C` e `7 FALHA_EXECUCAO` em `C.UTF-8`. O NUL aparece no stderr bruto e é descartado na mensagem gravada, como na substituição de comando do Bash. (`bin/codex_runner_compara.py:56`, `bin/codex_runner_compara.py:110`, `bin/codex_runner.py:275`, `bin/codex_pergunta.sh:1148`) |
| 6 | As duas CLIs exigem `--pasta` existente e vazia. A proteção usa o diretório comum do Git e a raiz da árvore principal. As duas CLIs devolveram rc 3 para um link que apontava para a árvore viva, antes de criar a fixture. (`bin/codex_runner.py:102`, `bin/codex_runner.py:409`, `bin/codex_runner_compara.py:492`) |
| 7 | `--replay`, `--runner` e `rodar()` conferem seus destinos antes de escrever. `rodar()` confina o executor à pasta de trabalho. (`bin/codex_runner_compara.py:279`, `bin/codex_runner_compara.py:312`, `bin/codex_runner.py:344`) |
| 8 | A leitura da fonte recusa `TETO-POR-PAPEL_DUPLICADO` e `LIMITE_ZERO`. Os controles exercitam essas recusas e a precedência com papel sem teto usando texto em memória. (`bin/codex_runner.py:21`, `bin/codex_runner_compara.py:649`) |

Os sete `NAO COBERTO` foram topologia sem sítio de vaga (`2 PRE_CHECK`), saída em `final/` (`2`, sem marcador), cota com falha de promoção (`3 FALHA_TRILHA`), inventário antes da cota (`3 INVENTARIO`), admissão sem meta (`2 PRE_CHECK`), rc bruto zero com publicação (`0 OK`) e falha do `.rc` no fecho (`3 FALHA_TRILHA`). (`bin/codex_runner_compara.py:94`, `bin/codex_runner_compara.py:355`)

O relógio e a CPU são fixados na fixture. A comparação remapeia os caminhos das cópias e o nome do temporário após conferir seu vínculo com a chamada. A fixture confere as relações entre PID, JSONL, `chamadas.log`, `.rc` e `.id`. Os diagnósticos de slot, espera e sessão são conferidos no wrapper antes da comparação da saída da fatia. (`bin/codex_runner_compara.py:142`, `bin/codex_runner_compara.py:350`, `bin/codex_runner_compara.py:409`)

Teto, vocabulário de motivos, padrão e tamanho da mensagem de `LIMITE` vêm da fonte do wrapper. O runner implementa localmente as mensagens de CLI, o argv do executor e a abertura de `limite.log`. Suite do selo, vereditos dos consumidores em produção e certificação pelo Code e pelo Opus ficam [nao verificado]. (`bin/codex_runner.py:21`, `bin/codex_runner.py:152`, `bin/codex_runner.py:252`, `bin/codex_runner.py:286`)

## Mutantes da matriz

Cada patch é independente. Quando dois casos aparecem juntos, o mesmo patch foi executado e detectado nos dois. (`bin/codex_runner_compara.py:573`, `bin/codex_runner_compara.py:835`)

**`flag_sem_valor`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -160 +160 @@
-            raise Recusa(2, f"{flag} pede <{valores[flag]}>")
+            break
```

**`aridade_antes_pergunta`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -165,0 +166,3 @@
+
+    if len(argv) == 2 and not os.access(argv[1], os.R_OK):
+        raise Recusa(2, f"pergunta ilegivel: {argv[1]}")
```

**`pergunta_antes_repo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -174,6 +173,0 @@
-    if not os.access(pergunta, os.R_OK):
-        raise Recusa(2, f"pergunta ilegivel: {pergunta}")
-    try:
-        Path(pergunta).resolve(strict=True)
-    except (OSError, RuntimeError):
-        raise Recusa(2, f"pergunta sem caminho resolvido: {pergunta}") from None
@@ -188,0 +183,6 @@
+    if not os.access(pergunta, os.R_OK):
+        raise Recusa(2, f"pergunta ilegivel: {pergunta}")
+    try:
+        Path(pergunta).resolve(strict=True)
+    except (OSError, RuntimeError):
+        raise Recusa(2, f"pergunta sem caminho resolvido: {pergunta}") from None
```

**`repo_antes_ref`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -187,2 +187 @@
-    if comum is None:
-        raise Recusa(2, f"repo vivo ilegivel: {vivo}")
+    comum = comum or "."
```

**`reserva_antes_ref`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -188,0 +189,2 @@
+    if not git(vivo, "rev-parse", "--verify", f"{ref}^{{commit}}", teto=pasta): [nao verificado]
+        raise Recusa(2, f"hash invalido: {ref}")
@@ -199,2 +200,0 @@
-    if not git(vivo, "rev-parse", "--verify", f"{ref}^{{commit}}", teto=pasta): [nao verificado]
-        raise Recusa(2, f"hash invalido: {ref}")
```

**`ref_antes_obra`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -200 +200 @@
-        raise Recusa(2, f"hash invalido: {ref}")
+        pass
```

**`obra_antes_papel`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -204,2 +203,0 @@
-    if not obra:
-        raise Recusa(2, "CODEX_OBRA obrigatoria (id da obra); chamada sem obra e recusada")
@@ -208,0 +207,2 @@
+    if not obra:
+        raise Recusa(2, "CODEX_OBRA obrigatoria (id da obra); chamada sem obra e recusada")
```

**`papel_ausente`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -353 +353 @@
-    papel = env.get("CODEX_PAPEL", "")
+    papel = env.get("CODEX_PAPEL") or "leitura"
```

**`papel_antes_encadeia`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -205,0 +206,3 @@
+    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
+        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
+                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
@@ -209,3 +211,0 @@
-    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
-        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
-                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
```

**`encadeia_antes_timeout`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -209,3 +208,0 @@
-    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
-        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
-                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
@@ -222,0 +220,3 @@
+    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
+        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
+                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
```

**`timeout_antes_sonda`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -363 +362,0 @@
-        timeout = configurar(regras, flags, obra, papel, env.get("CODEX_TIMEOUT"))
@@ -365,0 +365 @@
+        timeout = configurar(regras, flags, obra, papel, env.get("CODEX_TIMEOUT"))
```

**`timeout_zero_inicial`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -217 +217 @@
-    if not re.fullmatch(r"[0-9]+", timeout) or timeout == "0" or zero_inicial:
+    if not re.fullmatch(r"[0-9]+", timeout) or timeout == "0":
```

**`sonda_antes_anexo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -227,2 +226,0 @@
-    if sonda and not Path(sonda).is_file():
-        raise Recusa(2, f"sonda ilegivel: {sonda}")
@@ -235,0 +234,3 @@
+
+    if sonda and not Path(sonda).is_file():
+        raise Recusa(2, f"sonda ilegivel: {sonda}")
```

**`anexo_antes_ramo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -365 +364,0 @@
-        conferir_insumos(sonda, anexos)
@@ -368,0 +368 @@
+        conferir_insumos(sonda, anexos)
```

**`papel_antes_sonda_ramo` e `flag_antes_sonda_ramo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -240 +240,3 @@
-    if papel != "construtor":
+    if sonda:
+        problema = "--sonda nao existe"
+    elif papel != "construtor":
```

**`sonda_antes_obra_ramo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -244 +244 @@
-    elif sonda:
+    elif False and sonda:
```

**`obra_antes_topologia`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -246 +246 @@
-    elif not re.fullmatch(r"[A-Z0-9-]+", obra):
+    elif False and not re.fullmatch(r"[A-Z0-9-]+", obra):
```

**`timeout_acima_teto`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -220 +220 @@
-    if pedido is None or pedido > teto:
+    if pedido is None:
```

**`sonda_timeout_longo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -220 +220 @@
-    if pedido is None or pedido > teto:
+    if pedido is not None and pedido > teto:
```

**`rc_124` e `rc_124_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -324 +324 @@
-    if rc not in regras.rc_ignora_limite:
+    if rc != 0:
```

**`rc_2`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -331 +331 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if papel == "construtor" and rc != 2 and rc in regras.remapeia:
```

**`rc_75`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -331 +331 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if papel == "construtor" and rc != 75 and rc in regras.remapeia:
```

**`rc_3_bruto`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -336 +336 @@
-        return rc, regras.motivos_executor.get(str(rc), regras.motivos_executor["*"])
+        return rc, None
```

**`limite_jsonl` e `limite_jsonl_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(resultado.stderr, env, "-i", "-E", regras.padrao_limite)
```

**`limite_stderr` e `limite_stderr_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(eventos, env, "-i", "-E", regras.padrao_limite)
```

**`quota_so_resposta` e `quota_so_resposta_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -395,0 +396 @@
+        resultado = Execucao(resultado.rc, resultado.jsonl, resultado.stderr + preparado.nova.read_bytes())
```

**`falha_abre_limite` e `falha_abre_limite_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -294 +294 @@
-        falha("nao e arquivo regular (pasta, fifo ou outro)")
+        return
```

**`falha_grava_limite` e `falha_grava_limite_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -313,0 +314 @@
+            return
```

**`leitura_rc_75`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -331 +331 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if rc in regras.remapeia:
```

**`limite_locale_C`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(eventos + resultado.stderr, env | {"LC_ALL": "C.UTF-8"}, "-i", "-E", regras.padrao_limite)
```

**`limite_locale_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(eventos + resultado.stderr, env | {"LC_ALL": "C"}, "-i", "-E", regras.padrao_limite)
```

**`limite_nul` e `limite_nul_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -283 +283 @@
-    return msg.replace(b"\0", b"")
+    return msg
```

## Mutantes dos controles

Os controles verificam o motivo da recusa, o contrato do marcador e a classificação dos sete casos fora da fatia. (`bin/codex_runner_compara.py:685`)

**`teto_duplicado`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -29 +29 @@
-                if papel in self.tetos:
+                if False and papel in self.tetos:
```

**`limite_zero`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -36 +36 @@
-        if self.limite == 0:
+        if False:
```

**`encadeia_antes_tabela`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -208,0 +209,2 @@
+    if papel not in regras.tetos:
+        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
@@ -212,2 +213,0 @@
-    if papel not in regras.tetos:
-        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
```

**`tabela_antes_timeout`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -212,3 +212 @@
-    if papel not in regras.tetos:
-        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
-    teto = regras.tetos[papel]
+    teto = regras.tetos.get(papel, 1)
@@ -222,0 +221,2 @@
+    if papel not in regras.tetos:
+        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
```

**`marcador_fora_ultima`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -343 +343 @@
-    if (len(marcas) != 1 or linhas[-1] != marcas[0]
+    if (len(marcas) != 1
```

**`marcador_ausente`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -342 +342 @@
-        return marcas or None
+        return None
```

**`comparador_na_viva`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -514 +513,0 @@
-    politica.conferir(script_atual)
```

**`replay_saida_viva_por_link`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -286 +286 @@
-    alvo = politica.conferir(argv[argv.index("-o") + 1], pasta)
+    alvo = Path(argv[argv.index("-o") + 1])
```

**`runner_arquivo_vivo_por_link`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -315 +315 @@
-    arquivo = politica.conferir(arquivo, pasta)
+    arquivo = Path(arquivo)
```

**`rodar_logd_vivo_por_link`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -360,2 +360 @@
-        logd = destinos.conferir(env.get("CODEX_LOGD") or raiz / "logs/codex", pasta)
-        destinos.conferir(logd / "limite.log", pasta)
+        logd = Path(env.get("CODEX_LOGD") or raiz / "logs/codex")
```

**`executor_nao_provado`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -266 +266 @@
-        raise ValueError(f"EXECUTOR_NAO_PROVADO: {r.stdout!r} {r.stderr!r}")
+        return
```

**`rc_zero_recusado`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -398 +398 @@
-            raise Recusa(3, "sombra: FORA_ESCOPO fecho da trilha (rc bruto=0)")
+            return 0
```

**`fora_da_fatia`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -488 +488 @@
-        return "NAO COBERTO"
+        return "IGUAL"
```

_3799 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
