# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 14:30** · publicado em **18/12/2026 14:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 14:30 · sessao df6b8100ce2d · BO-ROTULO-TERCEIRO-VOCABULARIO · leitura · origem=Code

RESUMO: achado | proximo: unificar a publicação do dono cadastral por dia e garantir sua entrada na lista do admin | onde: app/folha/retrato_folha.py:1213

## 1. Tela e origem da divergência

A tela identificada é a **gaveta do colaborador aberta pelo Retrato da Folha**, no bloco **O que fazer · folha**. Os textos literais do relato não foram localizados, mas os geradores encontrados reproduzem a contradição descrita. `app/folha/urls.py:31`, `app/colaboradores/urls.py:48`, `app/templates/folha/_retrato_o_que_fazer.html:27-48`

### Caminho do detalhe

| Passo | Sítio |
|---|---|
| Seleciona os dias retidos por `espelho_indefinida` | `app/folha/retrato_folha.py:1189-1198` |
| Carrega o vínculo correspondente à data | `app/folha/retrato_folha.py:1200-1205` |
| Consulta `defeito_folga_nao_definida` | `app/folha/retrato_folha.py:1206-1212` |
| Consulta `dono_da_divergencia`, que devolve `CADASTRO` | `app/folha/retrato_folha.py:1213-1215` |
| Gera a frase sobre cadastro de folga pendente e Plano de Folgas | `app/folha/retrato_folha.py:1216-1220` |
| Grava o aviso dentro da linha do Retrato | `app/folha/retrato_folha.py:1263`, `app/folha/retrato_folha.py:1310-1311` |
| Acrescenta o aviso ao rótulo da data na gaveta | `app/folha/retrato_folha.py:1057-1060` |
| Exibe data e rótulo | `app/templates/folha/_retrato_o_que_fazer.html:92-96` |

### Caminho do resumo

| Passo | Sítio |
|---|---|
| Obtém os dias que retêm o colaborador | `app/folha/fora_da_folha.py:129-165` |
| Consulta a tarefa do dia e sua porta | `app/folha/fora_da_folha.py:70-77` |
| Decide o fio operacional, incluindo responder, validar e decidir | `app/chamados/services/tarefa_do_dia.py:811-877` |
| Publica fio, dono e ação por data | `app/folha/portas_retencao.py:328-352` |
| Agrega os fios dos dias no grupo da pessoa | `app/folha/fora_da_folha.py:98-116`, `app/folha/fora_da_folha.py:253-274` |
| Grava o fio agregado na chave `dono` | `app/folha/retrato_folha.py:1276-1299` |
| Converte o fio gravado em responsável da interface | `app/folha/retrato_folha.py:477-490`, `app/folha/retrato_folha.py:509-537` |
| Produz **Depende de** e **O que destrava** | `app/folha/retrato_folha.py:1104-1139` |
| Exibe o resumo na gaveta | `app/templates/folha/_retrato_o_que_fazer.html:33-41` |

O texto equivalente a mandar validar no chamado tem duas origens possíveis.

- A frase `o colaborador responder a pergunta; depois o admin valida`, em `app/folha/fora_da_folha.py:50`.
- O botão **Validar no fio**, em `app/chamados/services/tarefa_do_dia.py:917-923`.

**O defeito está comprovado no código.** O aviso cadastral é acrescentado depois de produzidos o dono e as ações do Retrato, sem reconciliar essas respostas. `app/folha/retrato_folha.py:1057-1060,1261-1263,1276-1299,1310-1311`

Há inclusive um [teste de coexistência:140](/home/ronald/codex_ws/8338ce24e2c14ab2e3f58f189c28b35baa405b70/app/folha/tests/test_bo_deise_destrava.py:140) que verifica o fio `colab` junto ao aviso cadastral e aceita a frase que manda o colaborador responder.

A ocorrência específica em 13/12/2026 e 16/12/2026 permanece [nao verificado].

## 2. Autoridade registrada

| Pergunta | Autoridade |
|---|---|
| De quem é a divergência do dia, pela L-099? | `dono_da_divergencia`, em `app/ponto/management/commands/e6_oraculo.py:53-110` |
| Quais ações estão exigíveis, de quem e por qual porta? | C19, `tarefa_do_dia`, registrado em `app/docs/JUIZES.md:86-101`, `app/core/juizes.py:152-158,313` |
| Qual o destino de CADASTRO e BATIDA? | Lista do admin, conforme `app/docs/LEIS.md:124` e `app/docs/CORTES.md:648` |

A regra da L-099 é inequívoca para esta classe. **Folga não definida implica CADASTRO, inclusive quando há batidas ímpares.** Essa condição tem precedência no próprio juiz. `app/ponto/management/commands/e6_oraculo.py:77-83,98-110`

O C19 também tem contrato explícito. Uma resposta efetivamente devida e alcançável no app dá o fio ao colaborador, conforme L-129. `app/docs/LEIS.md:151`, `app/docs/CORTES.md:539,567`

**O resumo não consulta o dono da divergência da L-099.** Ele consulta o C19. O detalhe consulta a L-099 especificamente para o aviso de folga. `app/folha/fora_da_folha.py:70-95`, `app/folha/retrato_folha.py:1213-1218`

A obra `JUIZ-DE-DONO-DO-DIA` já registra a questão geral de encaminhamento dos dias de perguntas pela L-099. Para a classe de folga indefinida, a autoridade necessária existe e já possui leitores de produção. `app/docs/BACKLOG.md:1239`, `app/docs/CORTES.md:648`, `app/escala/services/cadastro_realidade.py:592-598`

## 3. Tabela dos estados

O aviso cadastral exige dia retido como `espelho_indefinida`, vínculo encontrado e defeito de folga confirmado. A vida da pergunta, o chamado aberto e a existência de resposta ficam fora desse predicado. `app/folha/retrato_folha.py:1189-1221`

Considerando um dia retido, os estados possíveis são:

| Célula indefinida | Defeito de folga | Pergunta viva | Chamado/porta | Resposta | Detalhe | Publicação diária atual |
|---|---|---|---|---|---|---|
| Não | Sim | Qualquer | Qualquer | Qualquer | Sem aviso desta classe | C19 |
| Sim | Não | Qualquer | Qualquer | Qualquer | Sem aviso desta classe | C19 |
| Sim | Sim | Sim | Ação alcançável no app | Não | CADASTRO | **Colab** |
| Sim | Sim | Sim | Validação alcançável na Central | Sim | CADASTRO | **Admin / Validar no fio** |
| Sim | Sim | Sim | Sem âncora ou âncora terminal, sem porta | Sim | CADASTRO | Sem ação disponível ou ação direta do DP, conforme o C19 |
| Sim | Sim | Não | Chamado residual com verbo `decidir` | — | CADASTRO | **Admin / Decidir no fio** |
| Sim | Sim | Não | Sem rota anterior, ação cadastral ofertada | — | CADASTRO | Admin / Plano de Folgas |
| Sim | Sim | Qualquer | Leitura inconclusiva, sem ação alcançável | Qualquer | CADASTRO | Sem leitura ou sem ação disponível |

Fontes da tabela: `app/folha/retrato_folha.py:1189-1221`, `app/chamados/services/tarefa_do_dia.py:150-205,775-785,811-877`, `app/folha/portas_retencao.py:14-30,112-131`

Há três agravantes:

- `aberto` sozinho é insuficiente para determinar o responsável. O C19 verifica a ação exigível, a disponibilidade da porta e a participação na fila. `app/chamados/services/tarefa_do_dia.py:800-850`
- O resumo é agregado por pessoa. Um dia com fio `colab` pode influenciar o responsável apresentado para toda a linha, incluindo outros dias de cadastro. `app/folha/fora_da_folha.py:98-116`
- O resumo lê o fio da foto gravada, enquanto os destinos dos botões podem ser consultados novamente no instante de abertura da gaveta. Isso permite divergência adicional por atualização temporal. `app/folha/retrato_folha.py:477-490,1041-1056`, `app/folha/portas_retencao.py:281-305`

## 4. Censo dos leitores

### Leitores da autoridade L-099

| Leitor | Fonte |
|---|---|
| Aviso cadastral do Retrato | `app/folha/retrato_folha.py:1213-1218` |
| Cadastro x Realidade, C5/C9/C10/C11/C12/C14 | `app/escala/services/cadastro_realidade.py:1198-1267` |
| Lista do teto do dia | `app/ponto/services/teto_na_lista.py:19,103-106` |
| Lista das divergências publicadas pelo motor | `app/ponto/services/cxr_na_lista.py:17,135-138` |
| Censo da fase 12x36 | `app/ponto/management/commands/censo_fase_12x36.py:284-313` |
| Previsto cego | `app/escala/services/previsto_cego.py:121,155` |
| Pautas dos discordantes | `app/ponto/management/commands/pautas_discordantes.py:70-102` |
| Listagem de férias com batida | `app/ferias/management/commands/listar_ferias_com_batida.py:2-22` |
| Vigia que consulta a mesa do admin | `app/chamados/services/vigia_fio.py:197-221` |

### Leitores do C19

| Leitor | Fonte |
|---|---|
| `fora_da_folha` e `o_que_segura` | `app/folha/fora_da_folha.py:70-95,307-353` |
| Retrato, dono, LED, filtros e pílulas | `app/folha/retrato_folha.py:509-537,560-576,632-634,948-956` |
| PDF e Raio-X do Retrato | `app/folha/views_retrato.py:425-461,529-550` |
| Destinos por data na gaveta | `app/folha/portas_retencao.py:281-305` |
| Calendário, ação de resolver dia | `app/colaboradores/services/calendario.py:141-164` |
| API das perguntas, campo `aguarda_admin` | `app/api/views.py:2506-2533` |
| Vigia de alcance e fio | `app/chamados/services/vigia_fio.py:310,391,545,644` |
| Furo sem canal | `app/chamados/services/furo_sem_canal.py:51,90-98` |
| Beco C11 da lista admin | `app/escala/services/cadastro_realidade.py:527,558` |
| Pauta dos dias sem fio | `app/ponto/services/pautas_dos_discordantes.py:46-55` |

### Leitores com critérios próprios ou de outras autoridades

Estes pontos precisam entrar na análise de impacto da cura, especialmente quando apresentam uma ação sobre o mesmo dia.

| Leitor | Autoridade ou regra atual |
|---|---|
| Central de Atendimento e pílulas | Natureza e partição dos chamados por verbo. `app/chamados/services/painel.py:229-230,382-384`, `app/chamados/catalogo/natureza.py:41-75` |
| Modal do fio e desenlace | Estado da pergunta, lastro e pendência administrativa. `app/chamados/services/fio.py:98-147,560-572`, `app/chamados/services/desenlace.py:84-101` |
| Pílula do titular | Leitura da pergunta e da oferta de formulário. `app/chamados/views.py:224-237`, `app/chamados/services/fio.py:226-251` |
| Badge de chamados do admin | Contagem de validar e decidir. `app/core/management/commands/lavrar_badge_navbar.py:68-76` |
| App, pendências, avisos e contadores | C6, resposta e disputa aberta. `app/chamados/services/pergunta_no_app.py:45-78,107-152` |
| API de chamados do app | Estado do chamado e permissão de resposta por `ENCERRADOS`. `app/api/views.py:1114-1154` |
| API `/me` e dashboard do colaborador | Contagem das perguntas do app. `app/api/views.py:322-326,366-367`, `app/api/views_core.py:307-311,351-352`, `app/core/views.py:248-251` |
| Ficha do colaborador | Mapeamento de responsáveis e próximas ações pelos verbos. `app/colaboradores/services/ficha.py:153-196` |
| API mensageria, pendências e validação | Fila por verbo e respostas a validar. `app/api/views_mensageria.py:403-436,537-565` |
| API mensageria, dia do colaborador | Leitura de fatos, ata e perguntas daquele dia. `app/ponto/services/dia_do_colab.py:8-164` |
| Fila por causa | Escada própria de causas, donos e ações. `app/chamados/services/fila_por_causa.py:92-112,214-292` |
| API mensageria, cadastro pendente | Consulta de 6x1 ativo sem calendário, com recomendação de cadastrar folga. `app/api/views_mensageria.py:1221-1284` |
| Relatório Pendências de Cadastro/Espelho | Receitas por classificação da escala. `app/relatorios/pendencias.py:10-33` |
| Relatório de Furos | Detecção de LIMBO e recomendação cadastral. `app/relatorios/furos.py:70-118` |
| Ranking Quem Cobrar | Classificação por furos e batidas no período. `app/escala/services/furos_diarios.py:258-287` |
| Esmeril e respectivas pautas | Assinaturas A1–A11, incluindo LIMBO. `app/ponto/services/esmeril_espelho.py:14-27,96-101`, `app/ponto/services/pautas_do_esmeril.py:14-40` |
| Gestão de HE | Autoridade própria sobre limite e decisão de HE. `app/ponto/services/gestao_he.py:32-40,360-361` |
| Ausências | Estado documental e decisão do DP. `app/ponto/services/ausencia.py:998-1016` |
| Cobrança efetiva | Perguntas pendentes no app e C6. `app/chamados/services/cobranca.py:47-48,225-242` |
| Cobrança pela mensageria | Consumo da fila do servidor por verbo. `mensageria/nucleo/management/commands/cobrar.py:2-17,50` |

Completude de leitores em clientes externos ao código disponível [nao verificado].

## 5. O dia já entra na lista do admin?

**Pode entrar, mas não existe garantia de que todo dia com o aviso de folga apareça individualmente na lista.** O aviso do Retrato e a assinatura C11 possuem condições distintas. `app/folha/retrato_folha.py:1189-1221`, `app/escala/services/cadastro_realidade.py:538-598`

Para entrar pela C11, todas estas condições precisam valer:

1. Empresa ativa, competência atual ou anterior ainda não entregue, com data até ontem. `app/escala/services/cadastro_realidade.py:612-641`
2. Colaborador ativo, célula `indefinida` e protesto `PREVISTO_COM_DIA_INDEFINIDO`. `app/escala/services/cadastro_realidade.py:538-542`
3. Pergunta viva e `porta_da_tarefa(...) is None`. `app/escala/services/cadastro_realidade.py:546-560`
4. Alguma pergunta viva sob âncora terminal, ou todas as vivas sem âncora e respondidas. `app/escala/services/cadastro_realidade.py:575-585`
5. Folga não definida no vínculo e mês civil daquele dia. `app/escala/services/cadastro_realidade.py:585`, `app/escala/models.py:1388-1397`

A existência de uma porta `colab` ou `admin` no C19 já exclui o dia da C11. `app/escala/services/cadastro_realidade.py:558-560`

O dia também pode aparecer por C12, caso o motor tenha publicado a divergência, ou por outra assinatura datada. A assinatura A11 indica LIMBO da pessoa de forma agregada. `app/escala/services/cadastro_realidade.py:129-134,1041-1047,1141-1147,1278-1300`

O que retira o dia da C11:

- Correção da folga no cadastro.
- Mudança do veredito ou protesto da célula.
- Extinção da pergunta viva.
- Surgimento de porta alcançável.
- Saída da janela de competência aberta.

`app/escala/services/cadastro_realidade.py:538-585,612-641`

A presença real de cada um dos dois dias relatados deve ser verificada com `dias_na_lista(lista(...))`, que identifica o dia individualmente. `app/escala/services/cadastro_realidade.py:1278-1300`

## 6. Contrato de cura da classe

### Sítios

| Sítio | Contrato proposto |
|---|---|
| `app/folha/fora_da_folha.py:247-274` | Publicar o dono da divergência junto ao dia antes da agregação do resumo. |
| `app/folha/portas_retencao.py:328-352` | A publicação de uma retenção cadastral deve carregar a ação cadastral correspondente. |
| `app/folha/retrato_folha.py:1189-1221` | O aviso consume a mesma resposta diária que alimenta o resumo. |
| `app/folha/retrato_folha.py:1027-1139` | Resumo, detalhe e botões leem a publicação coerente, respeitando permissões. |
| `app/folha/retrato_folha.py:983-990` | Na união de linhas, impedir que o dono da primeira linha seja imputado aos dias das demais. |
| `app/escala/services/cadastro_realidade.py:501-641,1278-1300` | Garantir a entrada datada dos dias CADASTRO desta classe pelo mecanismo existente da lista admin. |
| `app/chamados/services/tarefa_do_dia.py:775-785,925-950` | Reutilizar a porta existente Plano de Folgas para o tratamento cadastral. |

O contrato reaproveita `InsumosDoDono.dono`, `dono_da_divergencia`, a publicação diária do Retrato e a lista Cadastro x Realidade. `app/ponto/management/commands/e6_oraculo.py:113-125,182-195`, `app/folha/portas_retencao.py:328-352`, `app/escala/services/cadastro_realidade.py:1278-1300`

A C11 também alimenta o procedimento de reatar perguntas a chamados LIMBO. Qualquer ampliação da cobertura precisa preservar o predicado específico desse procedimento. `app/escala/services/cadastro_realidade.py:596-607`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-54`

### Casos RED exigidos

| Caso | Resultado esperado |
|---|---|
| Indefinida, folga ausente, pergunta pendente no app | Pendência cadastral apresentada como CADASTRO/Admin nas duas partes e dia na lista admin. `app/docs/LEIS.md:124`, `app/folha/retrato_folha.py:1213-1218` |
| Idem, com resposta aguardando validação | A ação indicada para corrigir a folga é Plano de Folgas. `app/folha/portas_retencao.py:14-30,53` |
| Idem, sem chamado ou com chamado terminal | Encaminhamento cadastral continua disponível. `app/escala/services/cadastro_realidade.py:575-607` |
| Folga ausente e quantidade ímpar de batidas | CADASTRO. `app/ponto/management/commands/e6_oraculo.py:98-110` |
| Folga já cadastrada no mês do dia | Cessa o aviso desta classe. `app/folha/retrato_folha.py:1206-1212` |
| Dois dias CADASTRO e um terceiro com resposta legítima devida | Cada data conserva seu próprio responsável, respeitando L-129. `app/docs/LEIS.md:151`, `app/folha/fora_da_folha.py:98-116` |
| Vínculo trocado durante a competência | Plano de Folgas corresponde ao vínculo e mês civil históricos do dia. `app/folha/retrato_folha.py:1200-1210`, `app/escala/services/cadastro_realidade.py:799-804` |
| Retrato antigo, várias linhas ou usuário sem acesso ao Plano de Folgas | Dono consistente e indisponibilidade da porta explicitada. `app/folha/retrato_folha.py:983-990,1041-1060` |
| Competência exportada | Preservação do gravado, conforme L-092. `app/docs/LEIS.md:127` |

### Dinheiro e cobrança

- **Dinheiro:** a cura da publicação e do encaminhamento é de leitura. O juiz que determina retenção e entrada no TXT permanece sendo `classificar_export`. A igualdade financeira precisa ser aferida no DIFF da implementação. `app/folha/export.py:879-900`
- **Cobrança:** existe impacto potencial se a implementação também retirar do app as perguntas atribuídas ao defeito cadastral. A cobrança efetiva consulta as perguntas pendentes. O corte que registrou essa questão é `app/docs/CORTES.md:503`, e a cobrança utiliza `app/chamados/services/cobranca.py:47-48,225-242`.

Recomenda-se que a implementação comprove separadamente a divergência de apresentação e a existência de cobrança indevida, preservando o contrato das perguntas legítimas da L-129. `app/docs/LEIS.md:151`

## 7. Sonda somente de leitura

O script abaixo consulta a foto gravada que a gaveta lê, a derivação atual em memória, o C19, o dono da L-099 e a lista admin. Usa as funções reais de `app/folha/retrato_folha.py:992,1027,1079,1224`, `app/chamados/services/tarefa_do_dia.py:1264` e `app/escala/services/cadastro_realidade.py:1278`.

Conta pares distintos `(colaborador_id, data)` com aviso CADASTRO e publicação diária incompatível com a ação cadastral. Também conta quando o resumo agregado atribui a pendência ao colaborador. Essas métricas preservam a distinção entre o dia e a agregação da pessoa. `app/folha/fora_da_folha.py:98-116`, `app/folha/portas_retencao.py:328-352`

Mede tanto a competência 12/2026 quanto dezembro civil, pois o corte da competência depende da empresa. `app/ponto/janelas.py:20-44,66-76`

**Como achar o ID:** pela matrícula interna, que possui restrição de unicidade. `app/colaboradores/models.py:302-305`

```python
from colaboradores.models import Colaborador

matricula = int(input("Matrícula interna: "))
print(list(
    Colaborador.objects.filter(matricula_hasner=matricula)
    .values_list("pk", flat=True)
))
```

Para a sonda completa, cole o código no shell aberto com `python -B manage.py shell`. A transação PostgreSQL é configurada como somente leitura, de acordo com o backend de produção em `app/config/settings/prod.py:9-11`.

```python
from datetime import date
from collections import defaultdict
from types import SimpleNamespace
from contextlib import redirect_stdout, redirect_stderr
from io import StringIO
import logging

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from colaboradores.views import (
    _pode_ver_retratos_na_gaveta,
    _pode_abrir_porta_do_retrato,
)
from folha.models import RetratoFolha
from folha.retrato_folha import (
    linha_do_colab,
    linhas_por_colab_do_retrato,
    montar_linhas,
    dono_da_linha,
    portas_e_dias_da_linha,
    o_que_fazer,
)
from folha.fora_da_folha import o_que_segura
from chamados.services.tarefa_do_dia import (
    tarefa_do_dia,
    porta_da_tarefa,
)
from escala.services.cadastro_realidade import (
    lista,
    dias_na_lista,
)
from ponto.management.commands.e6_oraculo import InsumosDoDono
from ponto.services.cxr_na_lista import cxr_lavrado
from ponto.janelas import janela_atual


# Preencher com os IDs reais.
PARES = [
    # (123, "2026-12-13"),
    # (123, "2026-12-16"),
]

ADMIN_ID = int(input("ID do admin que abre a gaveta: "))

INI = date(2026, 12, 1)
FIM = date(2026, 12, 31)

saida = []


def emitir(*campos):
    saida.append(campos)


def publicacoes(linha, dia):
    return [
        p for p in linha.get("tarefas_retencao") or ()
        if 

[truncado em 20000 de 31040 caracteres]

## 18/12 14:29 · sessao 01970209ff8e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado 12 | proximo: certificar a retirada das derivações civis, sítio por sítio | onde: app/ponto/tests/test_contract_no_batida_date.py:445

Há caminhos de alteração real do código para os 12 sítios examinados. A dificuldade é que o juiz já calcula o dia físico e o dia da jornada internamente, mas sua interface pública devolve apenas o mapa do dia atribuído à jornada. `app/ponto/turnos.py:3027-3054`, `app/ponto/turnos.py:3187-3191`, `app/ponto/turnos.py:3226-3232`.

Os exemplos abaixo são contracasos construídos a partir do código. Sua ocorrência em produção, os REDs executados e os impactos financeiros estão [nao verificado].

## Exame individual

### 04 — Plantio na hora do slot

`app/chamados/juizes.py:283`

1. **Pergunta e efeito da troca.** Busca uma marca plantada a até 20 minutos do horário ajustado. Sem `data_evento`, utiliza o dia físico desse instante e o seguinte. Exemplo: E dia 10 às 19h, S dia 11 às 07h. A busca atual examina os dias 11 e 12. Usando o dia da jornada, examinaria 10 e 11, podendo selecionar uma plantada anterior, do dia 10 às 07h, pelo menor PK. `app/chamados/juizes.py:261-294`.
2. **Lei.** O slot deve conservar o instante ajustado e a âncora forte quando existente. L-061, L-085 e corte LEIS-AGRUPA-87, item 2. `app/docs/LEIS.md:97`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:690`.
3. **Saída.** Quando há `data_evento`, conservar a construção atual dos dois instantes. Quando inexiste, usar diretamente `localtime(ts)` e esse instante acrescido de um dia civil, preservando a hora local e `fold`. Aplicar as mesmas janelas de 20 minutos. Desaparece `_local.date()`. `app/chamados/juizes.py:279-294`.

### 06 — Data física da entrada

`app/chamados/services/disputa_emissao.py:790`

1. **Pergunta e efeito da troca.** Compara o dia físico da entrada com o da saída. Exemplo: jornada prevista do dia 10, E dia 11 às 00h10, S dia 11 às 07h50, ambas reclamadas pelo dia 10. Hoje `de == ds` e o predicado retorna `False`. Substituir apenas `de` pelo dia julgado produz `True`. `app/chamados/services/disputa_emissao.py:783-795`, `app/ponto/turnos.py:264-308`.
2. **Lei.** A jornada pertence ao dia julgado. A guarda existente também protege a supressão de falsos órfãos com contexto legado, inclusive quando o contexto informa a data física. `app/docs/LEIS.md:119`, `app/chamados/tests/test_guard_cross_meianoite.py:30-48`.
3. **Saída.** Construir os limites de meia-noite do `dref` já recebido do juiz `dia_do_fato`. Substituir `de` por `entrada_no_dia = inicio <= entrada.timestamp < fim`. O predicado passa a ser `entrada_no_dia != (ds == dref)`. A equivalência decorre da condição original `de != ds and dref in (de, ds)`. `app/chamados/services/disputa_emissao.py:790-792`, `app/chamados/services/disputa_emissao.py:859-861`.

### 07 — Data física da saída

`app/chamados/services/disputa_emissao.py:791`

1. **Pergunta e efeito da troca.** Determina se uma saída fechou fisicamente um turno atravessando a meia-noite. E dia 10 às 22h, S dia 11 às 06h, jornada julgada dia 10. Hoje retorna `True`. Substituindo apenas `ds` pelo dia do turno, retorna `False`, perdendo a guarda do par fechado. `app/chamados/services/disputa_emissao.py:783-795`, `app/chamados/tests/test_cross_meianoite_nucleo.py:39-45`.
2. **Lei.** O fechamento pertence ao dia 10. A cobertura de contextos legados da saída física também tem teste próprio. `app/docs/LEIS.md:119`, `app/chamados/tests/test_guard_cross_meianoite.py:30-48`.
3. **Saída.** Substituir `ds` por `saida_no_dia = inicio <= saida.timestamp < fim`. Depois da baixa do 06, a condição completa fica `entrada_no_dia != saida_no_dia`. Preserva exatamente o predicado físico, usando o dia recebido. `app/chamados/services/disputa_emissao.py:790-795`.

**Pendência de lei dos sítios 06 e 07.** Uma órfã independente do dia 11 pode encontrar a guarda satisfeita pelo par fechado do dia 10. Trocar tudo por `t.data_turno == dref and t.cross_meianoite` quebraria a proteção do contexto legado. A identificação inequívoca da órfã quando falta PK está [nao verificado]. A retirada das duas derivações pode anteceder essa decisão de negócio. `app/chamados/services/disputa_emissao.py:783-795`, `app/chamados/tests/test_guard_cross_meianoite.py:30-48`, `app/ponto/turnos.py:329`.

### 09 — Borda inferior da semana muda

`app/chamados/services/limbo_folgas.py:158`

1. **Pergunta e efeito da troca.** Houve comparecimento apurável desde o primeiro dia da janela? Janela 8–14/12, E dia 7 às 22h e S dia 8 às 02h, sem outras marcas. Hoje `semana_muda=False`. Pela jornada do dia 7, a saída seria excluída e `semana_muda=True`, impedindo o silenciamento. `app/chamados/services/limbo_folgas.py:145-170`.
2. **Lei.** A pergunta é presença apurável em dias corridos. L-025 e LEIS-AGRUPA-87, item 4. `app/docs/LEIS.md:76`, `app/docs/CORTES.md:690`.
3. **Saída.** Receber `ini`, já calculado, construir sua meia-noite local e utilizar `batidas_apuraveis(colab, inicio)`. Manter a borda superior nesta primeira alteração. Desaparece `timestamp__date__gte`. `app/ponto/turnos.py:2992-3025`.

### 10 — Borda superior da semana muda

`app/chamados/services/limbo_folgas.py:158`

1. **Pergunta e efeito da troca.** Houve comparecimento até o último dia civil? Janela 8–14/12, E dia 15 às 00h10 e S às 05h, reclamadas pelo plantão previsto do dia 14. Sem outras marcas, hoje `semana_muda=True`. Pela jornada, admitiria as marcas e passaria a `False`. `app/chamados/services/limbo_folgas.py:145-170`, `app/ponto/turnos.py:57-61`.
2. **Lei.** Preservar o comparecimento efetivo dentro dos sete dias corridos e excluir retratadas. `app/docs/LEIS.md:76`, `app/docs/CORTES.md:690`.
3. **Saída.** Usar `timestamp__lt=fim_exclusivo`, sendo esse limite a meia-noite do dia seguinte a `data`. A consulta continua sendo de existência, incluindo o último dia inteiro. `app/chamados/services/limbo_folgas.py:155-158`, `app/ponto/turnos.py:3017-3024`.

### 11 — Plantio sem pergunta

`app/chamados/services/materializacao.py:454`

1. **Pergunta e efeito da troca.** Qual célula deve fornecer os furos para um plantio sem pergunta? Plantão do dia 21, plantios às 01h e 02h do dia 22, célula 21 com furo e 22 de folga. Hoje consulta 22 e recusa a absolvição. Usando 21, poderia absolver pelo furo da véspera. Esse contracaso está escrito em teste. `app/chamados/services/materializacao.py:453-461`, `app/chamados/tests/test_bug_par_sem_banco.py:52-80`.
2. **Lei.** O corte preserva expressamente o dia civil do plantio sem pergunta. Quando há pergunta, prevalecem a célula dona e a âncora forte. `app/docs/CORTES.md:599`, `app/docs/CORTES.md:690`.
3. **Saída.** Receber `dia_civil` pronto como argumento obrigatório no ramo sem pergunta e selecionar `data=dia_civil`. Todos os três chamadores diretos de produção localizados já fornecem `pergunta`. Outra possibilidade é delegar a normalização à função existente `core.filtro.dia_de(loc)`. `app/chamados/services/materializacao.py:236`, `app/chamados/services/materializacao.py:1032`, `app/chamados/services/materializacao.py:1607`, `app/core/filtro.py:118-138`.

A inexistência de chamador dinâmico sem pergunta está [nao verificado].

### 13 — Destino da sobra da grade

`app/escala/utils.py:1965`

1. **Pergunta e efeito da troca.** Em qual linha civil colocar provisoriamente uma marca ainda não consumida pela grade? Existe o caso E 03/10 18h55, S 22h, E 23h e S 04/10 08h59. O juiz fecha o turno de 03/10. A reconciliação recolhe a saída inicialmente posicionada em 04/10. Trocando isoladamente pelo dia julgado, a sobra iria para 03/10 e a reconciliação continuaria procurando em 04/10. `app/escala/tests/test_saida_valida_cross_meia_noite.py:60-92`, `app/escala/utils.py:2121-2159`.
2. **Lei.** A atribuição final é do juiz. A sobra genuinamente sem reclamante fica no dia físico. A saída posicional reconhecida deve ser conservada. L-085, L-115 e PDF-SEM-REGRA-PROPRIA. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:158`, `app/docs/CORTES.md:361`.
3. **Saída.** Construir os intervalos civis das linhas já conhecidas em `_idx_por_data`, usando `_aware(d, time.min)`. Localizar a sobra pelo intervalo que contém seu instante e recuperar a própria data da linha. Preservar a reconciliação posterior pelo turno julgado. Desaparece `locs[_k][0].date()`. `app/escala/utils.py:1421-1422`, `app/escala/utils.py:1961-1983`, `app/escala/utils.py:2107-2159`.

### 14 — Marca dentro de férias

`app/folha/export.py:518`

1. **Pergunta e efeito da troca.** Houve marca apurável fisicamente dentro das férias? E dia 10 às 22h, S dia 11 às 02h, férias iniciando dia 11. Hoje retém pelo dia civil 11 e informa separadamente a jornada 10. A substituição pelo dia do turno eliminaria a retenção. `app/folha/export.py:478-531`, `app/folha/export.py:999-1010`.
2. **Lei.** Conservar o universo apurável e a atribuição da jornada ao seu início. O contrato do export exige o cruzamento físico com as férias. `app/docs/LEIS.md:76`, `app/docs/LEIS.md:119`, `app/folha/export.py:478-496`. Corte específico adicional sobre essa retenção [nao verificado].
3. **Saída.** Usar as datas já fornecidas pelas faixas de férias para construir intervalos de instantes. Acumular a data da faixa que contém cada marca e conservar suas PKs. O mapa de jornadas continua vindo de `dia_das_batidas`, como hoje. `app/folha/export.py:502-531`.

Também é possível publicar, pela própria autoridade existente, o mapa `dias_civis` que ela já calcula junto do mapa julgado. `app/ponto/turnos.py:3187`, `app/ponto/turnos.py:3226-3232`.

### 17 — Competência fechada

`app/ponto/janelas.py:96`

1. **Pergunta e efeito da troca.** A correção alcança alguma competência fechada? Corte 21, E 20/10 às 22h, S 21/10 às 02h, jornada do dia 20. Competência 10 aberta e 11 aprovada. Hoje bloqueia pela competência 11. Usando exclusivamente o dia do turno, liberaria a correção. `app/ponto/janelas.py:96-105`.
2. **Lei.** Competência pelo corte cadastrado da empresa, conforme L-026, L-090 e K8. `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`, `app/docs/CORTES.md:392`.
3. **Saída.** Obter diretamente a competência física com `periodo_apuracao_atual(_tz.localtime(timestamp), corte)[1]`. A função existente já opera sobre `day`, `month` e `year`. Obter separadamente a competência de `data_turno` quando fornecida, conservando ordem, deduplicação e guarda dos fechamentos. `app/ponto/janelas.py:36-45`, `app/ponto/janelas.py:96-105`.

### 30 — Alimentação física da fatia

`app/ponto/services/fechamento.py:253`

1. **Pergunta e efeito da troca.** Quais marcas entram na carga física da fatia e de suas bordas? Fatia do dia 21/10, pad 20–22, E dia 19 às 22h e S dia 20 às 02h. Hoje a S entra na borda. Atribuí-la ao dia julgado 19 retiraria essa marca da carga. A geometria também pode perder a quantidade mínima de marcas para examinar a virada. `app/ponto/services/fechamento.py:253-261`, `app/ponto/services/fechamento.py:317-318`, `app/ponto/services/fechamento.py:349-357`, `app/ponto/services/fechamento.py:395-397`.
2. **Lei.** A geometria necessita da carga física. O julgamento da jornada deve respeitar seu início e a troca de vínculo. L-085 e L-132. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`.
3. **Saída.** Trabalhar com o lote apurável e recortar por intervalos de instantes dos dias já fornecidos pela fatia, da virada e das bordas. Preservar ordem, identidade das marcas e o julgamento que já ocorre em `_turnos_do_juiz`. A comparação por instantes tem precedente explícito. `app/ponto/services/fechamento.py:349-418`, `app/ponto/services/vigia_pareador_celula.py:32-33`, `app/ponto/services/vigia_pareador_celula.py:84-89`.

A equivalência integral desse recorte e seu DIFF financeiro estão [nao verificado].

### 33 — Normalização de datetime aware

`app/ponto/services/fechamento.py:1958`

1. **Pergunta e efeito da troca.** Qual a data civil do instante do evento? E 20/10 às 22h, S 21/10 às 02h, turno do dia 20. A revisão reúne os dias 20 e 21, alcançando competências 10 e 11. Substituir a data física por 20 eliminaria a competência 11 da revisão. `app/ponto/services/fechamento.py:1947-1959`, `app/ponto/services/fechamento.py:2355-2360`.
2. **Lei.** Normalizar no fuso local e identificar competências pelo corte cadastrado. L-080, L-026 e L-090. `app/docs/LEIS.md:109`, `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`.
3. **Saída.** Delegar o corte civil à função já existente `core.filtro.dia_de(timezone.localtime(quando))`. Preservar a união com `dias_do_fato`, que contém os dias julgados fornecidos ao evento. `app/core/filtro.py:118-138`, `app/ponto/services/fechamento.py:2355`.

### 34 — Normalização de datetime naive

`app/ponto/services/fechamento.py:1958`

1. **Pergunta e efeito da troca.** Qual data veio no datetime sem informação de fuso? A saída anterior, entregue como `datetime` naive de 21/10 às 02h, hoje devolve 21/10. Forçar o dia da jornada devolveria 20/10. O mesmo normalizador recebe extremos de intervalos de ausência, que podem atravessar várias competências. `app/ponto/services/fechamento.py:1947-1989`.
2. **Lei.** Preservar as competências atravessadas pelo fato inteiro, seguindo L-026 e L-090. `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`.
3. **Saída.** Delegar a normalização do datetime naive a `core.filtro.dia_de(quando)`, preservando o retorno original para entradas que não sejam datetime. A função existente contempla ambos os tipos de datetime. `app/core/filtro.py:118-138`, `app/ponto/services/fechamento.py:1956-1959`.

Chamador de produção que forneça especificamente uma batida naive e comportamento com objetos de fuso inválidos [nao verificado].

## Limite literal do corte

As mudanças propostas removem derivações locais reais. Algumas reformulam a pergunta em termos de instantes e datas já fornecidas. Outras reutilizam a normalização civil existente. O mapa público de `dia_das_batidas` continua sendo o responsável pela atribuição da jornada. `app/ponto/turnos.py:3027-3054`, `app/core/filtro.py:118-138`.

**SEM SAIDA PELA LEI**, caso se exija substituir toda resposta civil exclusivamente pelo valor de jornada devolvido pelo juiz. Nesse entendimento há duas opções.

- Conservar as respostas civis legítimas, com a retirada das derivações demonstrada acima. O custo é explicitar que essas perguntas podem consumir limites físicos ou a projeção civil já calculada pela autoridade.
- Impor o dia da jornada em todos os sítios. O custo é alterar materialização, cobrança, retenção de férias e competências, conforme os contracasos 04, 06, 07, 09, 10, 11, 13, 14, 17, 30, 33 e 34. Isso colide com as respectivas regras e com a proibição de mudar cálculo durante a troca. `x_1_corte_dia.md.txt:1`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:599`, `app/docs/CORTES.md:690`.

## Trocar J por P ou E afrouxaria a allowlist?

**Sim, para uma ocorrência que permanecesse no código.** A sequência documental sustenta essa conclusão.

| Marco | Evidência |
|---|---|
| 27/10 | O corte original determina três classes, registro motivado por sítio e célula vermelha enquanto persistir juízo paralelo. `app/docs/PROMPTS.md:1535-1536`, `app/docs/BACKLOG.md:1925` |
| 26/11 | A célula volta a vermelho com a introdução da catraca, então declarada com 102 J. `app/core/placar_estrutural.py:445-448` |
| 06/12 | Censo de 87 J e agrupamento por pergunta. Corte das sete perguntas da C1 pelo juiz existente. `app/docs/PROMPTS.md:3599-3601`, `app/docs/CORTES.md:690` |
| 11/12 | Registro de 38 baixas dos 87, restando 49. `app/docs/PROMPTS.md:3782`, `app/docs/BACKLOG.md:1925` |
| 16/12 | Determinação expressa de que `DIVIDA_DIA_DA_BATIDA` só desce. `app/docs/BACKLOG.md:3370` |
| 18/12 | Alvo zero e proibição de afrouxar catraca ou allowlist. `x_1_corte_dia.md.txt:1` |

O mecanismo atual torna a adulteração particularmente simples:

- A identidade registrada inclui arquivo, função, expressão AST e ordinal. `app/ponto/tests/test_contract_no_batida_date.py:110-129`.
- A classe fica no valor associado à chave. A catraca filtra somente os valores J. `app/ponto/tests/test_contract_no_batida_date.py:426-445`.
- O selo de cobertura compara as **chaves** dos sítios existentes e registrados. Uma mera troca J → P/E conserva a chave e reduz artificialmente a dívida. `app/ponto/tests/test_contract_no_batida_date.py:452-472`.

Portanto, a baixa legítima exige desaparecer a ocorrência que originou a dívida, com a retirada correspondente do registro. Há precedente dessa modalidade na migração da adesão pós-vínculo e seu mutante de retorno das duas chaves. `app/ponto/tests/test_contract_no_batida_date.py:146-149`, `app/ponto/tests/test_contract_no_batida_date.py:559-569`.

O histórico completo de alterações individuais do registro por commits e a identidade da baixa de 49 para 48 estão [nao verificado]. [nao verificado]

## L-111 — retirada por ausência de chamador

Nenhuma das funções integrais dos 12 sítios está comprovadamente órfã.

| Sítio | Chamador localizado |
|---|---|
| 04 | `app/chamados/juizes.py:853` |
| 06 | `app/chamados/services/disputa_emissao.py:861` |
| 07 | `app/chamados/services/disputa_emissao.py:861` |
| 09 | `app/chamados/services/limbo_folgas.py:167` |
| 10 | `app/chamados/services/limbo_folgas.py:167` |
| 11 | `app/chamados/services/materializacao.py:236` |
| 13 | `app/ponto/management/commands/reconciliar_grade.py:118` |
| 14 | `app/folha/export.py:1000-1009` |
| 17 | `app/ponto/registro_batida.py:208` |
| 30 | `app/ponto/services/fechamento.py:991` |
| 33 | `app/ponto/services/fechamento.py:2355` |
| 34 | `app/ponto/services/fechamento.py:1984-1985` |

O sítio **11** é o candidato mais próximo de código sem uso localizado. Entretanto, o ramo sem pergunta possui proteção explícita em corte e testes próprios. Sua retirada pela L-111 exigiria resolver essa proteção. `app/docs/CORTES.md:599`, `app/chamados/tests/test_bug_par_sem_banco.py:52-80`, `app/docs/LEIS.md:139`.

A L-111 estabelece a retirada da função órfã, dos testes que a sustentam e do pendente no mesmo ato. **Baixas comprovadas por L-111 nesta leitura: zero.** `app/docs/LEIS.md:139`, `app/docs/CORTES.md:417`.

## Conclusão

A catraca permanece em **48 J**, com a célula turno/marcos declarada vermelha. Os 12 sítios têm propostas de alterações reais, condicionadas à certificação da equivalência e à resolução dos casos ambíguos identificados. `app/ponto/tests/test_contract_no_batida_date.py:445`, `app/core/contratos_estruturais.py:225-231`.

Nenhum arquivo foi alterado. Execução dos REDs, placar efetivo 20/20 e DIFF das competências 10, 11 e 12 [nao verificado].

## 18/12 14:28 · sessao da6276027950 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a fonte da F1 e resolver os sítios civis | onde: app/ponto/motor_calculo_v2.py:2663

**A. Conferência do aval**

- **48 sítios: 34 fora + 14 no motor.** x_2 corrige a contagem de 49 pelos ordinais do registro. A meta zero permanece. `app/ponto/tests/test_contract_no_batida_date.py:150-380,431-445`
- BACKLOG confirma o registro do c25, pouso `1bed50241`, smoke verde e a32 no ar. A execução em produção e a cura efetiva de col673 estão [nao verificado]. Isso não altera a divergência encontrada no código. `app/docs/BACKLOG.md:1925`
- `dia_das_batidas` é a autoridade existente, com resposta por PK e histórico. `app/ponto/turnos.py:3027-3054`

**B. Escopo**

- F1 tem os dois sítios indicados. Contudo, o mapa publicado pelo motor ainda recebe derivação civil e herança de jornada próprias. Usá-lo como resposta do mesmo juiz exige comprovar sua proveniência. `app/ponto/services/esmeril_espelho.py:175-191`, `app/ponto/motor_calculo_v2.py:2663-2691,2744,3011`
- O próprio teste existente prevê dias distintos entre o leitor do par e o mapa final. `app/ponto/tests/test_ramo2_heranca_vao.py:846-851`
- O limite dos 14 sítios do motor e o DIFF previsto em x_2 respeitam o aval fornecido. `app/ponto/tests/test_contract_no_batida_date.py:333-344`

**C. Leis vivas**

- L-001/L-002 exigem leitura da autoridade. A ressalva da F1 precisa ser resolvida antes da baixa. `app/docs/LEIS.md:59-60`
- Há incompatibilidade literal no sítio 11. O corte vigente preserva expressamente o dia civil do plantio sem pergunta. x_2 adia esse sítio, deixando seu destino pendente para alcançar zero. `app/docs/CORTES.md:599`, `app/chamados/services/materializacao.py:453-454`
- O aval explícito satisfaz a exigência de autorização para tocar o motor. Permanecem RED pela regra, mutante e DIFF de impacto. `CLAUDE.md:118-119,171-175`, `app/docs/LEIS.md:138,159`

**D. PRONTO verificável**

- Catraca zero e `test_registro_por_sitio` verde. `app/ponto/tests/test_contract_no_batida_date.py:445,466-472`
- Célula verde, exceções vazias e `linha_do_placar()` retornando literalmente `contratos_estruturais: 20/20 verdes`. `app/core/tests/test_selo_contratos_estruturais.py:81-96`, `app/core/contratos_estruturais.py:1068-1069`
- REDs, mutantes e DIFF das competências 10, 11 e 12 ainda [nao verificado].

perguntas de lei: 0

A lei escrita resolve a autoridade e a preservação do dia civil. Falta ajustar a execução e o escopo literal para cumprir ambas. `app/docs/LEIS.md:59-62`, `app/docs/CORTES.md:599`

## 18/12 14:28 · sessao 8f9482744730 · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: vermelho | proximo: ajustar item 4 à L-129 | onde: app/docs/LEIS.md:151

**A. Conferência**

- **Item 1 — Confere.** Com o toggle desmarcado, aparecem tipos com uso zero. O teste exige precisamente esse comportamento. Fecha pelo smoke. `app/docs/PROMPTS.md:1524`, `app/escala/views.py:259`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:314`.
- **Item 2 — Bug confirmado pelo código.** O link transmite empresa, mês e ano, mas a chegada ignora os parâmetros. A dona é UI-SETAS-CLASSE. `app/templates/ponto/fechamento.html:86`, `app/folha/views.py:87`, `app/docs/BACKLOG.md:3380`.
- **Item 4 — Ressalva.** O aviso cadastral lê `dono_da_divergencia`, enquanto a responsabilidade pela próxima ação lê o fio da tarefa. O teste existente exige a coexistência dessas duas informações. x_2 ainda precisa explicitar essa distinção. `app/folha/retrato_folha.py:1214`, `app/folha/tests/test_bo_deise_destrava.py:157-164`.

**B. Escopo.** A execução proposta cabe nas obras nomeadas e respeita os PROIBIDOS, condicionada à ressalva do item 4. `CLAUDE.md:29`, `app/docs/LEIS.md:124`.

**C. Lei viva.** A L-129 exige manter a responsabilidade do colaborador quando existe pergunta alcançável. A L-099 destina o defeito cadastral ao admin. Ambas devem ser respeitadas. `app/docs/LEIS.md:124`, `app/docs/LEIS.md:151`, `app/docs/CORTES.md:567`.

**D. PRONTO verificável**

- 1 — Smoke com toggle ligado e desligado.
- 2 — RED invertendo a expectativa atual dos seletores, verificando empresa autorizada e competência preservada. `app/folha/tests/test_volta_do_fechamento.py:125`.
- 4 — RED de concordância entre resumo e detalhe, preservando a L-129. `app/folha/tests/test_bo_deise_destrava.py:140`.

Produção: confirmações 3, 5 e 7, item 6 pendente, competências 11/12, dias 13 e 16 e alcance da frota [nao verificado]. A ausência da medição impede fechar o item 4. `CLAUDE.md:27`.

perguntas de lei: 0

## 18/12 14:28 · sessao 5a97b2e4bdcf · - · - · origem=Ronald (tmux)

**Censo e prova do caso**

A tela é fortemente identificada como a gaveta do colaborador, bloco “O que fazer” do Retrato da Folha. O teste existente verifica expressamente que a mesma gaveta imprime um aviso cadastral por dia e a instrução de o colaborador responder para o admin validar. Evidência em `app/folha/tests/test_bo_deise_destrava.py:25-27,82-88,140-164`. Os literais exatos do relato em produção permanecem [nao verificado].

| Leitor | Fonte e classificação |
|---|---|
| Retrato, LED, pílulas, filtros, PDF e Raio-X | Fio agregado de C19, com projeções de `dono_da_linha`. `app/folha/retrato_folha.py:509-537,563-576,632-634,948-956`, `app/folha/views_retrato.py:425-461,529-550`. |
| Gaveta por data | C19 para destinos vigentes. E6 para aviso cadastral, anexado posteriormente. `app/folha/portas_retencao.py:281-305`, `app/folha/retrato_folha.py:1057-1060,1189-1221`. |
| Calendário, Resolver dia | C19 para opções por pergunta, com guardas de competência e oferta. `app/colaboradores/services/calendario.py:142-164`. |
| API de perguntas do app | Face por pergunta de C19 para `aguarda_admin`. `app/api/views.py:2506-2533`, `app/chamados/services/tarefa_do_dia.py:504-535`. |
| API chamados v2 | Estado cru e mapa próprio de exibição, permissão de resposta por encerramento. `app/api/views.py:1114-1154`. |
| Cartão de furo e regularização pela supervisão | Projeção própria da porta de declaração por marco. `app/chamados/services/declaracao_texto.py:456-515,528-559`, `app/chamados/services/fio.py:635-638`, `app/api/views.py:1070-1077`. |
| Central de Chamados, pílulas de verbo | Natureza do chamado e créditos de perguntas. `app/chamados/services/painel.py:229-230,382-384`, `app/chamados/services/verbos.py:30-61`, `app/chamados/catalogo/natureza.py:41-56,72-75`. |
| Badge admin da navbar | Soma Validar + Decidir da mesma partição de chamados. `app/core/management/commands/lavrar_badge_navbar.py:68-76`, `app/core/context_processors.py:79-90`. |
| Badge “Responder DP”, dois `/me`, dashboard e painel colaborador | C6, C21, disputa aberta e chamado não lido. `app/chamados/services/pergunta_no_app.py:70-78,107-152`, `app/api/views.py:322-326,366-367`, `app/api/views_core.py:307-311,351-352`, `app/core/views.py:248-251`, `app/colaboradores/views.py:1046-1047`. |
| Modal do fio e explicador | Natureza do chamado, estado da pergunta, pendência admin, lastro e slot. `app/chamados/services/fio.py:560-572,644-670`, `app/chamados/services/explicador.py:98-145`, `app/chamados/services/desenlace.py:50-101`. |
| Rótulo da espera do titular | C6 e espera do texto, formatação por `rotulo_para_pessoa`. `app/chamados/views.py:224-237`, `app/chamados/services/fio.py:226-251,602-603`, `app/chamados/services/verbos.py:162-178`. |
| Relatório pendências de disputa | C7 e `aguarda_o_colaborador`. `app/chamados/relatorios_disputa.py:11-30`, `app/colaboradores/views.py:3177`. |
| Ficha do colaborador e API correspondente | Verbo → dono, mais proposta, validação e resposta por alavanca. `app/colaboradores/services/ficha.py:153-196`, `app/api/views_mensageria.py:1128`. |
| APIs mensageria pendências, sinais, decidir, validar | Partição de verbos ou fila de respostas a validar. `app/api/views_mensageria.py:403-436,466,537-565,1153-1168`. |
| Fila por causa, donos, próxima ação e toques | Tabela e classificação próprias por chamado/dia. `app/chamados/services/fila_por_causa.py:92-112,214-292`, `app/api/views_mensageria.py:1602-1618`. |
| API Dia do Colaborador | Fatos, ata, C6 e veredito próprio. `app/api/views_mensageria.py:1949-1992`, `app/ponto/services/dia_do_colab.py:8-106,110-164`. |
| Cadastro x Realidade, C11 | E6 para o dono, C19 para presença de porta. `app/escala/services/cadastro_realidade.py:527,558,585-598`. |
| Vigia do fio | C19 e dono lavrado da lista admin. `app/chamados/services/vigia_fio.py:197,218,272-274,310,391,545,644`. |
| Furo sem canal | C19 para porta. `app/chamados/services/furo_sem_canal.py:51,90-98`. |
| Pautas dos discordantes | C19 e E6. `app/ponto/services/pautas_dos_discordantes.py:52-55`, `app/ponto/management/commands/pautas_discordantes.py:70,102`. |
| Vigia de retidos calados | Balde agregado de `dono_da_linha`. `app/folha/vigia_retido_calado.py:78`. |
| Censos teto, motor, fase, previsto cego | E6. `app/ponto/services/teto_na_lista.py:19,103-106`, `app/ponto/services/cxr_na_lista.py:17,135-138,168-172`, `app/ponto/management/commands/censo_fase_12x36.py:284-313`, `app/escala/services/previsto_cego.py:121,155`. |
| Relatório Furos | Regra LIMBO por previsão de dois dias, encaminha a cadastro. `app/relatorios/furos.py:70-118`, `app/templates/relatorios/furos.html:23`. |
| Quem cobrar | Regra própria por 100% de furos e existência de batidas na janela. `app/escala/services/furos_diarios.py:258-287`, `app/templates/relatorios/ranking_furos.html:45-48`. |
| Esmeril, pautas e placar | Tabela própria de assinaturas, donos e ações por colaborador/período. `app/ponto/services/esmeril_espelho.py:14-27`, `app/ponto/services/pautas_do_esmeril.py:14-40`. |
| Gestor HE | Juiz específico `acima_do_limite`, dono admin/sistema. `app/ponto/services/gestao_he.py:32-40,298-310,360-361`. |
| Ausência pendente | Estado de documento ou decisão, com respectivos donos. `app/ponto/services/ausencia.py:998-1016`, `app/ponto/services/dia_decidido.py:264-267`. |

**Contrato da cura**

- Unificar a publicação diária, antes de compor o grupo agregado e o aviso. Os campos de identidade, ação, dono e destino já existem em `app/folha/portas_retencao.py:313-352` e são consumidos em `app/folha/fora_da_folha.py:247-284`.
- Testar união de várias linhas, pois a rotina copia escalares da primeira linha e une listas de todas as linhas. `app/folha/retrato_folha.py:974-994`.
- Substituir a expectativa de coexistência contraditória do teste mencionado por uma expectativa de concordância do dono, incluindo os perfis DP e editor. `app/folha/tests/test_bo_deise_destrava.py:140-191`.
- O retentor e o dinheiro pertencem ao juiz separado de elegibilidade do TXT. A cobrança possui seus próprios leitores de C6 e espera de resposta. Uma correção restrita à publicação do dono e encaminhamento no Retrato é de apresentação e roteamento. `app/folha/export.py:879,1098,1414,1432`, `app/chamados/services/cobranca.py:47-48,227-242`.

**Sonda**

`app/folha/management/commands/sondar_botoes_do_retrato.py:20-24,39-73,85-102` fornece o padrão de leitura por IDs, universo dos dias e retratos. A sonda pedida deve chamar `portas_e_dias_da_linha` sem `somente_estados=True`, pois esse modo retorna antes da incorporação dos avisos cadastrais. `app/folha/retrato_folha.py:1054-1060`.

A execução em produção, identificação do colaborador dos dias relatados e contagem de divergências de dezembro permanecem [nao verificado]. Nenhum arquivo foi alterado.

## 18/12 14:27 · sessao 0772357fb8b2 · - · - · origem=Ronald (tmux)

**Ordem proposta das fatias**

1. **Caso de origem, independente.** RED da navegação e validação das quatro perguntas pelo pai, incluindo o par de intervalo. Arquivos `services/fio.py`, `views.py`, `views_cobrar.py`, templates existentes e `services/validacao.py`. Controles existentes em `app/chamados/tests/test_validar_pergunta_listada.py:79,145–163`. Expor a porta não planta batida. O ato de validação pode recalcular o dia mesmo sem plantar. `app/chamados/services/validacao.py:777–842`
2. **Nascimento e cobrança remanescente juntos.** RED dos quatro motivos, nove vereditos, vetos adicionais, destino único ou ambíguo, reuso, conversa, ausência de filho e preservação da batida. Arquivos `models.py`, `services/disputa_emissao.py`, `services/fabrica_da_celula.py`, `services/tarefa_do_dia.py`, `cadastro_realidade.py` e triagem. A expectativa atual de nascer órfã precisa ser invertida. `app/chamados/tests/test_emissao_reata_orfa.py:102–109`
3. **Passivo mudo e lista.** RED de absolvição, lâmpada própria, teto, tranca, CSF, S128, C1, resposta protegida, trilha e repetição. Arquivos `reconciliador.py`, `models.py`, `services/disputa_emissao.py`, `services/tarefa_do_dia.py`, `cadastro_realidade.py`. O carimbo acorda eventos da célula, portanto o efeito monetário indireto precisa de DIFF. `app/chamados/models.py:3915–3935,4010–4063`
4. **Pai e disputa.** RED dos dois sentidos do fechamento, falha do signal, reabertura, resposta sem veredito e competência trancada. Arquivos `models.py`, `signals.py`, `services/disputa_emissao.py`, `services/competencia_trancada.py`. C7 é a autoridade existente, mas os receivers admitem falha independente. `app/chamados/models.py:2137–2146,2389–2407,2655–2689`; `app/chamados/signals.py:20–55,91–128`
5. **Certificação e DIFF.** Vigia no mesmo universo, retenção, valores e competência entregue. `app/chamados/reconciliador.py:1842–1863`; `app/folha/export.py:1356–1394,1422–1492`; `app/docs/LEIS.md:144,159,161`

**Correções que importam ao dossiê**

- Exportadas fora da `GUARDA_COMPETENCIA` recalculam genericamente pela L-113, com DIFF e aviso ao DP quando mudarem. A única guarda explícita na cópia é 09/2026, para empresas que exportaram. `app/docs/LEIS.md:161`; `app/ponto/services/fechamento.py:30–53,773–805`
- O encerramento explícito administrativo lista todas as perguntas das disputas abertas, inclusive órfãs, pelo acesso no fio do colaborador. Ele exige escolha e motivo e preserva respostas sem veredito. É uma decisão humana, cuja possibilidade não demonstra resolução prévia do fato. `app/templates/chamados/fio_colaborador.html:13`; `app/chamados/views_disputa_admin.py:38–77`; `app/templates/chamados/disputa_admin.html:15–35`; `app/chamados/models.py:2410–2420`
- A trilha `pergunta_emitida` permite agrupar as órfãs atuais pela semana de emissão, mas omite o chamado de destino no nascimento. Quantas realmente nasceram nulas [nao verificado]. `app/chamados/models.py:3689–3699`; `app/core/models.py:295–307`
- Tratar 44 pais sem retorno como pais todos resolvidos é [nao verificado]. `app/chamados/services/disputa_emissao.py:2223–2228`

**Leitores para a sonda**

- Absolvição por `perguntas_absolvidas_pela_celula(colab, agora=agora, estrito=True)`. `app/chamados/reconciliador.py:798–862`
- Lâmpada por `_orfas_abertas([cid])` e `veredito_orfa(p, agora)`, somente nos dois motivos elegíveis. `app/chamados/reconciliador.py:1247–1314`
- CSF por `consultar_csf_da_premissa_morta` ou `pode_executar_csf`, respeitando universo efetivo dos chamados e ancoragem no pai. `app/chamados/reconciliador.py:609–644,1792–1828`; `app/ponto/supra_juiz.py:648–688,777–788`
- C1 e S128 não possuem predicado seco integral. A sonda pode medir candidatas pelas guardas de leitura e deve declarar a recusa posterior do escritor [nao verificado]. `app/chamados/reconciliador.py:343–419`; `app/chamados/services/disputa_emissao.py:2369–2412`; `app/chamados/models.py:3840–3935`
- Lista e Pauta DP por `dias_na_lista` e `dias_da_pauta_dp`, sobre a mesma saída de `lista`, com empresas visíveis. `app/escala/services/cadastro_realidade.py:945–1061,1278–1313`; `app/colaboradores/queries.py:78–87`
- Rota ordinária do dia por `porta_da_tarefa(tarefa_do_dia(...))`, distinguindo rota ausente de desconhecimento. `app/chamados/services/tarefa_do_dia.py:1198–1219,1259–1276`
- Competência pela composição real `competencia_do_dia_entregue(dia, empresa, memo=...)`. `app/chamados/services/vigia_fio.py:839–859`

Nenhum arquivo criado, editado ou removido. Execução da sonda e dos REDs [nao verificado].

## 18/12 14:27 · sessao 49140cae063b · - · - · origem=Ronald (tmux)

**Nascimento bloqueado na recusa sem destino humano.** O escritor único é `PerguntaDisputa._nascer`, alcançado pelas duas portas sob `_sob_contrato`. A proteção deve abranger a criação datada dos quatro motivos de `MOTIVOS_DO_DIA_SEM_FECHAR`, preservando o contrato de conversa e o tratamento das identidades existentes. `app/chamados/models.py:3424–3506,3628–3685,4659–4660`

A recusa regular deve retornar `(None, False, None)` e alcançar o rollback da emissão vazia. A tentativa atual de reate sucede o INSERT. A resolvedora deve ser admissível pelo motivo, dia do fato, colaborador e estado vivo sob trava. `resolvedora_valida` isoladamente admite `None` e desconhecimento do dia. `app/chamados/services/disputa_emissao.py:195–248,466–501,698–763`; `app/chamados/juizes.py:2481–2493,2593–2627`; `app/chamados/services/fio.py:1023–1068`

Os quatro motivos identificam `hi`, `hf`, `hii`, `hfi`, respectivamente para saída sem entrada, órfão 14h, saída e volta do intervalo. A matriz depende da lâmpada específica do marco. A ausência da pergunta elimina sua ação RESPONDER. A tarefa ainda pode publicar PERGUNTAR/SISTEMA, sem porta humana. `app/chamados/services/declaracao_texto.py:44–47`; `app/chamados/juizes.py:1034–1039`; `app/chamados/services/tarefa_do_dia.py:298–350,811–825`

| Veredito | Cobrança remanescente nos quatro motivos |
|---|---|
| `furo` | Chamado diário nos protestos cobradores e demais guardas, por `cartorio` e `detectar_ausencias._abrir_chamado`. Régua degenerada encaminha cadastro por `vetar_cobranca_se_degenerada`. Pré-adoção não cobra do colaborador; destino residual sem porta é LACUNA. `app/ponto/services/cartorio.py:2046–2159`; `app/escala/regua_defesa.py:36–80`; `app/ponto/supra_juiz.py:34–51` |
| `indefinida` | C11 exige pergunta viva, logo pode desaparecer com a recusa. Parcial sem período ou reclassificação sem fato novo tem destino administrativo decidido. Limbo exportado vai à Pauta DP. Residual de limbo exigível sem porta é LACUNA. `app/escala/services/cadastro_realidade.py:535–608`; `app/docs/CORTES.md:495,499,536`; `app/chamados/services/fabrica_da_celula.py:212–233,270–289` |
| `nunca_bateu` | C5 lista dias da competência corrente ou anterior, até ontem, excluindo desligados. Fora desse universo e sem outra porta, LACUNA. `app/escala/services/cadastro_realidade.py:140–176,206–245`; `app/chamados/services/fabrica_da_celula.py:105–106,185–186` |
| `concorde` | A fábrica cala. Marco cumprido ou dispensado tem destino pela própria lâmpada. Se houver marco ainda exigível, LACUNA de incoerência da lavra. `app/chamados/services/fabrica_da_celula.py:120–121`; `app/chamados/services/tarefa_do_dia.py:307–337`; `app/docs/LEIS.md:97` |
| `discordante` | C9/C10/C12 podem publicar dia e dono, conforme insumos. Ausência de assinatura e porta humana deixa LACUNA. `app/escala/services/cadastro_realidade.py:431–489,827–841` |
| `fato_sem_previsao` | C3/C14 ou Pauta cadastral, conforme a causa. Sem vínculo vigente, a lei veta cobrança automática e destina cadastro. `app/escala/services/cadastro_realidade.py:704–744`; `app/docs/CORTES.md:533,541`; `app/docs/LEIS.md:113` |
| `fato_em_ausencia` | `tarefa_do_dia` publica VALIDAR/ADMIN se não exportada, sem trabalho e sem pergunta viva. Sem âncora, essa ação pode ficar inalcançável. LACUNA residual para competência corrente/exportada sem outra porta. `app/chamados/services/tarefa_do_dia.py:376–383,816–825` |
| `cobrado` | Verbo residual do chamado pode conferir porta administrativa. Sem chamado alcançável, LACUNA. `app/chamados/services/tarefa_do_dia.py:798–861` |
| `sem_celula` | `_chamado_dia_sem_grade` publica pendência de cadastro quando o emissor de ausência passa pela sua guarda. Passado sem turno previsto tem Pauta DP. Fora dessas condições, cobertura não demonstrada. `app/ponto/management/commands/detectar_ausencias.py:505–545,642–676`; `app/docs/CORTES.md:541` |

Para cada LACUNA com fato exigível, as alternativas são obter a resolvedora legítima pela emissão existente, preservando a cobrança do colaborador, ou publicar o dia com o dono administrativo conforme L-099, ampliando a cobertura da lista e a carga de decisão. O furo apenas de intervalo exige tratamento adicional porque a L-033 determina que a pergunta permaneça aberta sem reter a folha. `app/docs/LEIS.md:83,122,124`; `app/docs/CORTES.md:439,502,567`

A lei do dono alcançável impede classificar o dia como dívida do colaborador quando a pergunta não nasceu. A competência exportada também não constitui veto geral à emissão. A L-113 altera a L-092 quanto ao recálculo, preservando fotografia anterior, trilha e DIFF. `app/docs/CORTES.md:567`; `app/docs/LEIS.md:93,151,160` 

Quantidades por combinação e cobertura efetiva das portas permanecem [nao verificado].

## 18/12 14:27 · sessao 256b49ee360a · - · - · origem=Ronald (tmux)

- **17 — saída viável.** E 20/10 22h, S 21/10 02h, jornada do dia 20. Com competência 10 aberta e 11 aprovada, a guarda atual barra a correção. Usar exclusivamente o dia da jornada liberaria a correção. Preservar as duas competências, obtendo a data civil pela função existente `core/filtro.py::dia_de`, e manter a resposta de `data_turno`. A regra de competência vem da L-026, L-090 e do corte K8. `app/ponto/janelas.py:87-104`, `app/core/filtro.py:118-138`, `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`, `app/docs/CORTES.md:392`.

- **30 — saída viável por recorte de instantes.** Fatia de 21/10, pad 20–22, E 19/10 22h e S 20/10 02h pertencentes à jornada de 19/10. Atualmente a S entra na borda física. Trocando por dia julgado, sai da carga, inclusive da seleção geométrica quando inexiste lote geométrico separado. Remover a conversão por batida nos dois conjuntos e filtrar diretamente pelas janelas de instantes dos dias donos, bordas e viradas. Preservar o julgamento dos pares pelo juiz existente. O precedente usa comparação com meias-noites, inclusive com a justificativa explícita da catraca. `app/ponto/services/fechamento.py:252-261`, `app/ponto/services/fechamento.py:317-325`, `app/ponto/services/fechamento.py:349-418`, `app/ponto/services/vigia_pareador_celula.py:32-33`, `app/ponto/services/vigia_pareador_celula.py:84-89`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`. Impacto financeiro [nao verificado].

- **33 — saída viável.** E 20/10 22h, S 21/10 02h local, timestamp aware. A revisão reúne os dias 20 e 21, recalculando competências distintas se permitido pelo K6. Substituir pela jornada elimina a competência 11. Compartilhar a normalização existente `dia_de` para datetimes válidos, preservando a união dos dias. `app/ponto/services/fechamento.py:1947-1959`, `app/ponto/services/fechamento.py:2345-2360`, `app/core/filtro.py:118-138`, `app/docs/LEIS.md:109`, `app/docs/LEIS.md:125`, `app/docs/CORTES.md:392`.

- **34 — saída viável.** A mesma saída apresentada como datetime naive de 21/10 02h conserva o dia 21. Converter à jornada 20 mudaria a competência; passar diretamente esse instante ao juiz pode falhar, pois ele usa `localtime`. Um intervalo naive de 20/10 22h até 21/10 02h deve atravessar as duas competências. Compartilhar `dia_de` com o caso anterior, mantendo o retorno intacto para entradas que não sejam datetime. Chamador de produção que entregue especificamente batida naive [nao verificado]. Equivalência para datetimes com fuso inválido [nao verificado]. `app/ponto/turnos.py:52-55`, `app/ponto/turnos.py:3070-3096`, `app/ponto/services/fechamento.py:1947-1988`, `app/ponto/services/dia_pago.py:748-765`, `app/core/filtro.py:118-138`, `app/docs/LEIS.md:77`, `app/docs/LEIS.md:125`.

L-111: as funções possuem chamadores. `app/ponto/registro_batida.py:208`, `app/ponto/registro_batida.py:419-420`, `app/ponto/services/fechamento.py:991`, `app/ponto/services/fechamento.py:1984-1985`, `app/ponto/services/fechamento.py:2251`, `app/ponto/services/fechamento.py:2355`, `app/docs/LEIS.md:139`. Nenhuma retirada integral comprovada. Execução dos exemplos e DIFF [nao verificado].

## 18/12 14:27 · sessao def32d763afe · - · - · origem=Ronald (tmux)

**Origem.** As quatro perguntas pertencem ao cartão do pai 45261 pelo juiz `chamado_que_lista`. O cartão do furo de 11/12 não as recebe. `app/chamados/services/fio.py:98–118,331–347`

| Entrada administrativa | Resultado |
|---|---|
| Central, lista | Crédito ao pai pelo leitor de respostas. Se verbo VALIDAR, oferece validação inline. `app/chamados/services/raiox.py:150–175`; `app/templates/chamados/partials/_lista_chamados.html:82–84` |
| Central, resumo | Abre modal do fio pelo chamado. `app/templates/chamados/partials/_lista_resumo.html:55–62` |
| Modal do pai | Apresenta a validação se a disputa 8979 foi eleita e as guardas permitem. Eleição e testemunha efetivas [nao verificado]. `app/chamados/services/fio.py:137–183,260–276,380–386`; `app/templates/chamados/partials/modal_fio.html:125–126,163–166,285–322` |
| Detalhe local do pai | Tem cartão e formulário existentes, condicionado à disputa eleita e guardas. `app/chamados/services/acoes_chamado.py:341–381`; `app/templates/chamados/detalhe_local.html:277–290` |
| Fio completo do colaborador | **Sumiço comprovável.** A view carrega perguntas e possui POST canônico, mas o template renderiza thread, texto e status sem formulário das perguntas. `app/chamados/views.py:694–715`; `app/templates/chamados/fio_colaborador.html:171–298` |
| Disputas administrativas | Mostra perguntas da disputa aberta. Oferece encerramento motivado, sem validação de resposta. `app/chamados/views_disputa_admin.py:43–77`; `app/templates/chamados/disputa_admin.html:16–35` |
| Calendário | Se as quatro forem as únicas perguntas vivas, desaparece Resolver dia. Respondidas não alimentam `_perg_aberta` e impedem último recurso. Existência de outras perguntas [nao verificado]. `app/colaboradores/services/calendario.py:96–103,177–182,570–611,854,892` |
| Fora da Folha | C19 pode apontar ao pai, mas reconfere formulário, dia, vida e permissão. Retenção e oferta efetivas [nao verificado]. `app/chamados/services/tarefa_do_dia.py:150–183,997–1061`; `app/chamados/services/fio.py:405–445`; `app/folha/portas_retencao.py:280–303` |
| Lote global | Classe A, teto de 200, recebe formulário; demais classes agrupadas. Classificação e posição das quatro [nao verificado]. `app/chamados/services/validacao.py:1308–1344,1382–1407`; `app/templates/chamados/partials/_lote_preview.html:13–28` |

**Menor cura proposta.** Expor as respostas vivas ancoradas no pai pela carga administrativa do fio, inclusive quando a disputa delas perde a eleição do cabeçalho. O POST já identifica a disputa pela própria pergunta, verifica âncora e dono sob trava e encaminha à autoridade existente. Acrescentar na ficha acesso ao cartão correspondente. Independente da cura do nascimento. RED com disputa concorrente, GET apresentando os quatro IDs e POST legítimo. `app/chamados/services/fio.py:260–276,331–349,845–882`; `app/chamados/views.py:694–715`; `app/templates/chamados/fio_colaborador.html:171–298`

**Batida.** A escrita ocorre antes da emissão no PWA, API e kernel gêmeo. A recusa deve usar o retorno normal `(None, False)` do nascimento, alimentar `identidades_recusadas` e chegar ao rollback da transação própria de `criar_ou_atualizar_disputa`. PWA ignora o retorno; API determina `em_disputa` pelo resultado. `app/ponto/services/triagem_batida.py:715–773`; `app/api/views.py:661–763`; `app/api/views_core.py:648–751`; `app/chamados/models.py:3424–3470`; `app/chamados/services/disputa_emissao.py:480–483,698–763`

O perfil SaaS declara banco sem `ATOMIC_REQUESTS`. O registro ocorre antes do atomic da emissão. O fechamento é agendado após commit e tem tratamento de falhas. `app/config/settings/saas.py:83–92`; `app/ponto/registro_batida.py:210–235,244–278`; `app/ponto/services/fechamento.py:2210–2289`

Também há emissão no julgamento disparado pelo próprio registro. O signal chama cartório sob `engolir`; cartório chama a fábrica; fábrica chama emissão atômica. A recusa de nascimento precisa ficar restrita ao atomic da emissão, preservando a batida e a lavra. `app/ponto/signals.py:97–116,167–172`; `app/ponto/services/cartorio.py:1159–1173`; `app/chamados/services/fabrica_da_celula.py:161–177,206–225`

RED pela entrada PWA, API, kernel gêmeo e signal da célula, exigindo batida persistida, resposta de sucesso, ausência de pergunta recusada e de disputa vazia. Execução [nao verificado].

## 18/12 14:26 · sessao e984c4525d91 · - · - · origem=Ronald (tmux)

- **04** — Há saída estrutural. A janela já recebe `ts` ajustado pelo plantio. Quando `data_evento` existe, combinar essa data e a seguinte com a hora local. Quando inexiste, usar diretamente o instante local e o instante local acrescido de um dia, preservando `fold` e as janelas ±20 minutos. Isso conserva a seleção física sem projetar novamente o dia nem chamar o juiz por candidata. `app/chamados/juizes.py:261-294,313-349,853-855`; `app/docs/CORTES.md:690`; `app/docs/LEIS.md:97,119`.

- **06** — E às 00h10 e S às 07h50 de D+1, reclamadas pelo turno D. Atualmente as datas físicas iguais produzem `False`. Substituir apenas a data da entrada por D produz `True` para D e D+1. A possibilidade dessa entrada atrasada pertencer à véspera está documentada no próprio juiz. `app/chamados/services/disputa_emissao.py:783-795`; `app/ponto/turnos.py:264-308`.

- **07** — E às 22h de D, S às 06h de D+1, ambas julgadas D. Hoje `True` para ambas as datas físicas. Substituir apenas a data da saída por D produz `False`. O fechamento legítimo na virada tem teste próprio. `app/chamados/services/disputa_emissao.py:790-795`; `app/chamados/tests/test_cross_meianoite_nucleo.py:39-45`.

  Para retirar as duas projeções físicas preservando integralmente o predicado, calcular os limites civis do dia já recebido de `dia_do_fato` e testar a pertença de cada instante a esse intervalo. O XOR dos dois booleanos equivale a `de != ds and dref in (de, ds)`. Existe precedente para limites civis recebidos prontos. `app/chamados/services/disputa_emissao.py:859-861`; `app/ponto/turnos.py:2210-2217`; `app/chamados/services/materializacao.py:684-690`.

  A pertinência à jornada merece cura distinta. Um par encerrado D não deveria absolver outra órfã D+1, pela L-085. Porém há teste que exige absolver saída pareada quando o contexto legado declara D+1 sem PK. A troca indiscriminada para `t.data_turno == dref and t.cross_meianoite` altera esse resultado. A associação definitiva desses contextos ambíguos está [nao verificado]. `app/docs/LEIS.md:119`; `app/chamados/tests/test_guard_cross_meianoite.py:30-48`; `app/chamados/juizes.py:105-165`; `app/ponto/turnos.py:321-331`.

- **11** — O corte conserva explicitamente o dia civil do plantio sem pergunta. O teste com célula de 21/10 e folga em 22/10 demonstra a diferença para plantios de madrugada. O ramo sem pergunta deve continuar selecionando 22/10. `app/docs/CORTES.md:599`; `app/chamados/tests/test_bug_par_sem_banco.py:52-80`. Pode receber `dia_civil` pronto como argumento obrigatório nesse ramo. Os três chamadores de produção encontrados fornecem pergunta. `app/chamados/services/materializacao.py:236,453-461,1032,1607`. Há também normalizador civil existente `core.filtro.dia_de`, mas seu emprego isolado não atende à exigência literal de consultar o juiz de jornada. `app/core/filtro.py:118-138`. Excluir o ramo contrariaria o corte expresso e a L-111, que prevê retirada da função integralmente órfã. `app/docs/LEIS.md:139`; `app/docs/CORTES.md:599`. Chamador dinâmico sem pergunta [nao verificado].

Nenhuma execução de teste, alteração de arquivo ou consulta à produção foi realizada. [nao verificado]

## 18/12 14:26 · sessao ddf6b515caa1 · - · - · origem=Ronald (tmux)

**09 — Borda inferior de `semana_muda`.** Janela de 8 a 14/12. Entrada 7/12 22h e saída 8/12 02h pertencentes ao turno de 7/12. Hoje existe comparecimento e `semana_muda=False`. Consultar o dia do turno excluiria a saída, fazendo `semana_muda=True` e impedindo o silenciamento. A pergunta é presença apurável durante sete dias corridos, conforme L-025 e corte de presença apurável. `app/chamados/services/limbo_folgas.py:145-170`, `app/docs/LEIS.md:76,119`, `app/docs/CORTES.md:690`.

**10 — Borda superior de `semana_muda`.** Mesma janela. Entrada 15/12 00h10 e saída 05h, reclamadas pelo turno previsto de 14/12. Hoje a semana está muda. A borda superior baseada no turno admitiria essas marcas, permitindo silenciamento. Uma entrada após meia-noite pode pertencer à véspera. `app/ponto/turnos.py:57-61`, `app/chamados/services/limbo_folgas.py:145-170`.

Para ambas, eliminar efetivamente os dois `timestamp__date` consultando `batidas_apuraveis(colab, inicio).filter(timestamp__lt=fim_exclusivo).exists()`. Os limites são as meias-noites das datas já recebidas, incluindo o último dia inteiro. A função existente preserva a exclusão de retratadas e a consulta de existência. `app/ponto/turnos.py:2992-3025`. Há precedente de comparação com meias-noites em `app/ponto/services/vigia_pareador_celula.py:32-33`. Os chamadores existem em `app/chamados/services/limbo_folgas.py:325` e `app/ponto/management/commands/detectar_ausencias.py:770`.

**13 — Destino intermediário da sobra da grade.** O teste existente descreve 03/10 E18h55, S22h, E23h e 04/10 S08h59, escala 19–07. O juiz fecha o turno de 03/10. A sobra inicialmente registrada em 04/10 é recolhida pela reconciliação para preencher a saída de 03/10. Trocar isoladamente o sítio pelo dia julgado colocaria a sobra em 03/10, enquanto a reconciliação continuaria procurando em 04/10. `app/escala/tests/test_saida_valida_cross_meia_noite.py:10-14,60-92`, `app/escala/utils.py:1961-1983,2121-2123,2146-2159,2195-2197`.

A L-115 protege essa saída posicional. A L-085 e o corte do PDF determinam a atribuição final pelo juiz e o dia civil da marca sem reclamante. `app/docs/LEIS.md:119,158`, `app/docs/CORTES.md:361`.

Saída sem mudança do estágio intermediário pela utilização das datas já declaradas em `_idx_por_data` e comparação dos instantes com os limites produzidos por `_aware(d, time.min)`. A reconciliação já lê os turnos do juiz. Alternativamente, entregar as duas coordenadas já calculadas pela autoridade, civil e julgada, mantendo civil na carga intermediária. O carregador já produz ambas e os leitores de turnos descartam o mapa. `app/escala/utils.py:1421-1422,1961,2049`, `app/ponto/turnos.py:1876-1879,3187-3191,3226-3232,3363-3372`. A cobertura de todas as marcas por PK requer cuidado, pois a grade admite entradas cruas em um chamador e só filtra explicitamente retratadas no ramo intermitente. `app/ponto/management/commands/reconciliar_grade.py:118`, `app/escala/utils.py:1528-1533`.

**14 — Presença física em férias.** Entrada 10/12 22h, saída 11/12 02h, férias iniciadas 11/12. Hoje o gate retém pelo dia 11 e publica também o turno 10. Trocar a data física pelo dia do turno elimina a retenção. `app/folha/export.py:478-531,999-1010`. A lei conserva o universo apurável e a atribuição da jornada ao seu início. `app/docs/LEIS.md:76,119`, `app/docs/CORTES.md:361,690`. Corte específico de retenção de férias [nao verificado].

Saída real pela utilização das datas de férias já fornecidas em `faixas`, comparando os timestamps do lote apurável com os intervalos dessas datas. As mesmas PKs retidas alimentam o juiz já chamado em `app/folha/export.py:525-528`. Uma alternativa ainda mais literal ao corte é disponibilizar também o mapa civil que o próprio juiz já calcula em `app/ponto/turnos.py:3187,3226-3232`, preservando sua assinatura padrão e evitando uma segunda autoridade. A separação entre listas civil e julgada é exigida pelo teste `app/folha/tests/test_os6_fio_unico_sem_banco.py:357-401`.

Se a interpretação do corte exigir exclusivamente a resposta de jornada para todas as perguntas civis, há conflito de significado. O mapa de jornadas não responde à existência física na janela nem ao cruzamento civil com férias. A autoridade de jornada documenta expressamente essas duas situações em `app/ponto/turnos.py:3027-3034`. A solução por instantes elimina as derivações sem reclassificação. A execução das propostas e a equivalência integral dos resultados permanecem [nao verificado].

## 18/12 14:26 · sessao 683f6e435b7e · - · - · origem=Ronald (tmux)

Sonda completa enviada ao agente principal, com leitura do retrato gravado e derivação atual em memória, comparação diária de dono e ação, censo por competência e mês civil, consulta à lista Cadastro × Realidade e identificação por matrícula. A proteção da transação PostgreSQL é somente leitura. `app/folha/retrato_folha.py:1027`, `app/folha/retrato_folha.py:1079`, `app/folha/retrato_folha.py:1224`, `app/escala/services/cadastro_realidade.py:1278`, `app/colaboradores/models.py:301`.

A execução contra dados de produção permanece [nao verificado].

## 18/12 14:25 · sessao 119928a84773 · UI-SETAS-CLASSE · leitura · origem=Code

RESUMO: achado | proximo: RED da preservacao de empresa e competencia na ida e na volta | onde: app/folha/views.py:87-100

**O defeito principal está comprovado no código de chegada.** O atalho do Fechamento envia empresa e competência corretamente. A tela de Exportar descarta os parâmetros e inicializa os seletores pelo mês civil atual. Existe inclusive um teste que exige esse descarte. (`app/templates/ponto/fechamento.html:86`, `app/folha/views.py:87-100`, `app/folha/tests/test_volta_do_fechamento.py:125-146`)

## 1. Censo das saídas

Considerando empresa `E` e competência 11/2026, foram identificadas quatro saídas explícitas para o namespace Folha, além da seta de retorno contextual. (`app/templates/ponto/fechamento.html:6-11,86-87`, `app/templates/base.html:153,259`)

| Local | URL gerada | Resultado |
|---|---|---|
| Fechamento, **Folha / Exportar** | `/folha/exportar/?empresa=E&mes=11&ano=2026` | **Perde ambos na chegada.** `app/templates/ponto/fechamento.html:86`, `app/folha/views.py:87-100` |
| Fechamento, **Raio-X da competência** | `/folha/exportar/raiox/?empresa=E&mes=11&ano=2026` | Preserva ambos quando válidos. `app/templates/ponto/fechamento.html:87`, `app/folha/views.py:594-610` |
| Navbar, **Fechamento** | `/folha/exportar/retrato/` | Perde o contexto explícito. Recupera empresa pela preferência e calcula competência corrente. `app/templates/base.html:153`, `app/folha/views_retrato.py:149-184` |
| Menu Gestão, **Folha/Exportação** | `/folha/` | **Perde ambos.** `app/templates/base.html:259`, `app/folha/views.py:458-475` |
| **Voltar**, no Fechamento | Destino variável do `contexto_volta` ou dos parâmetros legados | Preserva a URL de origem quando devidamente informada. Folha e Exportar descartam o recorte recebido. `app/templates/ponto/fechamento.html:6-11`, `app/core/respostas.py:38-48,80-114` |

### Barra do Fechamento novo — Retrato

| Controle | Destino e parâmetros |
|---|---|
| PDF | `/folha/exportar/retrato.pdf?empresa=E&mes=11&ano=2026`, mais filtros do recorte. Preserva ambos. `app/templates/folha/_retrato_barra.html:51`, `app/folha/views_retrato.py:321,341` |
| Raio-X | `/folha/exportar/retrato-raiox/?empresa=E&mes=11&ano=2026`, mais filtros. Preserva ambos, inclusive na abertura por JS. `app/templates/folha/_retrato_barra.html:72-75`, `app/folha/views_retrato.py:349` |
| Pílulas e LEDs | Query relativa ao Retrato, com empresa, competência e filtros. `app/folha/views_retrato.py:237-239`, `app/folha/retrato_folha.py:609,886` |
| Setas de competência | Retrato com empresa e filtros, substituindo mês/ano pela competência solicitada. `app/templates/folha/_retrato_barra.html:15-19`, `app/folha/views_retrato.py:272-278` |

A barra genérica renderiza os `href` e `onclick` recebidos de seus produtores. O JS do Fechamento antigo abre o painel de Ponto, e os links dinâmicos das linhas levam à Gestão de HE. (`app/templates/core/_barra_gestao.html:67`, `app/templates/ponto/fechamento.html:361`, `app/templates/ponto/_fech_linha.html:27-29`, `app/ponto/services/fechamento_lista.py:45-48`)

Há também dois destinos associados:

- **Holerites**, no menu, abre `/holerite/` sem parâmetros. Possui contrato próprio de competência. (`app/templates/base.html:258`, `app/holerite/urls.py:7`, `app/holerite/views.py:55-75`)
- **Quadro de rubricas**, alcançável pela ação de retenção no painel individual, recebe empresa. (`app/folha/portas_retencao.py:70-71`, `app/templates/colaboradores/partials/painel_colaborador.html:26`, `app/templates/folha/_retrato_o_que_fazer.html:73-79`)

## 2. Como cada chegada resolve o contexto

| Tela | Empresa | Competência | Referência |
|---|---|---|---|
| Folha | Seletor vazio | Mês e ano civis atuais | `app/folha/views.py:458-475`, `app/templates/folha/index.html:83-116` |
| Exportar | Seletor vazio | Mês e ano civis atuais | `app/folha/views.py:87-100`, `app/templates/folha/exportar.html:26-46` |
| Retrato, PDF e Raio-X do Retrato | GET `empresa`, preferência persistida ou primeira empresa visível. Aceita `todas` | GET `mes`, `ano`, com default da competência corrente pelo corte da empresa | `app/folha/views_retrato.py:149-184,260,397-398,520-524` |
| Raio-X da exportação | GET `empresa` | GET `mes`, `ano`, sem default | `app/folha/views.py:594-610` |
| Prévia da exportação | GET `empresa` | GET `mes`, `ano`, sem default | `app/folha/views.py:319-338` |
| Holerites | Todas as empresas visíveis | GET `comp=AAAA-MM`, padrão última competência fechada | `app/holerite/views.py:55-75` |

### Persistência e nomes

- Folha e Exportar ignoram os parâmetros GET e não consultam sessão, cookie ou preferência para inicializar esses seletores. (`app/folha/views.py:87-100,458-475`)
- O Retrato utiliza `PreferenciaUI`, persistida em banco por usuário. O parâmetro explícito prevalece sobre a preferência. (`app/folha/views_retrato.py:153-166`, `app/colaboradores/models.py:197-216`)
- Fechamento e Folha compartilham os nomes GET `empresa`, `mes`, `ano`. `empresa_id` é usado internamente no contexto do Fechamento. (`app/ponto/views.py:1122-1133,1203-1212`, `app/folha/views.py:329-335`)
- Holerites utiliza `comp`. O envelope de retorno admite também `competencia`. (`app/holerite/views.py:64-69`, `app/core/respostas.py:33,109-111`)

## 3. Origem do defeito e sentido inverso

**Há dois pontos de perda na classe.**

1. O menu gera URLs sem o recorte. (`app/templates/base.html:153,259`)
2. As views principais de Folha descartam o recorte, inclusive quando o emissor o envia corretamente. (`app/folha/views.py:87-100,458-475`)

### Mecanismo existente

Já existe `next_para`, que recebe os parâmetros da tela de destino e monta o `contexto_volta`. `envelope_volta` empacota origem e filtros. `destino_volta` valida e resolve o retorno. (`app/core/templatetags/nav_extras.py:60-107`, `app/core/respostas.py:80-114`)

Esse mecanismo já é utilizado pelas setas de competência do Fechamento, pelo atalho do Retrato e pelos links de aprovação da Prévia e Raio-X da Folha. (`app/templates/ponto/fechamento.html:36-40`, `app/templates/folha/_retrato_barra.html:93`, `app/folha/views.py:386-391,724-728`)

O envelope não inicializa automaticamente os seletores da tela receptora. (`app/core/templatetags/nav_extras.py:91-107`, `app/folha/views.py:87-100`)

### Folha → Fechamento → Folha

| Origem | Ida ao Fechamento | Retorno |
|---|---|---|
| Folha principal | JS acrescenta empresa, mês e ano quando há empresa selecionada | Origem `/folha/` sem seleção. `app/templates/folha/index.html:17-48` |
| Prévia e Raio-X | Enviam o trio por `next_para` | Origem recuperada pelo referer, possivelmente sem os seletores atuais. `app/folha/views.py:386-391,724-728`, `app/core/respostas.py:83-90` |
| Retrato, **Tela anterior** | Envia empresa, mês e ano | Envelope contém o recorte do Retrato. `app/templates/folha/_retrato_barra.html:93`, `app/folha/views_retrato.py:343` |

Logo, também existe perda no percurso inverso completo, principalmente no retorno à Folha principal e ao Exportar. (`app/folha/tests/test_volta_do_fechamento.py:195-244`, `app/core/tests/test_setas_voltar_origem.py:207-235`)

## 4. A qual obra pertence

**UI-SETAS-CLASSE.**

A evidência histórica é particularmente direta. A decisão da obra registrada em `app/docs/RELATO.md:8953` reduziu seu escopo e retirou expressamente o preenchimento de Folha e Exportar pela URL.

| Obra | Evidência documental e arquivos |
|---|---|
| **UI-SETAS-CLASSE** | Classificação Up/Back e migração para a tag `voltar`. `app/docs/BACKLOG.md:3380` |
| **UI-SETAS-CLASSE** | Fechamento e Retrato incluídos na fatia. `app/docs/RELATO.md:8400-8411` |
| **UI-SETAS-CLASSE** | Alterações de navegação em `app/templates/ponto/fechamento.html:39-40` e teste `app/folha/tests/test_volta_do_fechamento.py:275-288`, atribuídos à obra em `app/docs/RELATO.md:9637-9640` |
| **WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA** | Alcance da fase do vínculo, data inicial e piso permitido. `app/docs/BACKLOG.md:1278`, `app/colaboradores/views_fase.py:69-115`, `app/escala/services/fase_na_tela.py:125-166`, `app/colaboradores/services/vinculo.py:64-102`, `app/templates/colaboradores/partials/_fase_12x36.html:51-52` |

O requisito atual reabre exatamente o comportamento retirado da UI-SETAS-CLASSE. (`app/docs/RELATO.md:8953`, `app/folha/tests/test_volta_do_fechamento.py:125-146`)

O diff integral dos commits de cada obra ficou [nao verificado]. [nao verificado]

## 5. Contrato de cura da classe inteira

### Sítios a mudar e consumidores

| Sítio | Cura proposta e consumidores |
|---|---|
| `app/folha/views.py:87-100,458-475` | Resolver o trio GET autorizado nas duas telas principais. |
| `app/templates/folha/index.html:76-125`, `app/templates/folha/exportar.html:26-56` | Refletir a seleção nos campos e alimentar a prévia existente. |
| `app/templates/base.html:153,259` | Transportar o recorte efetivo quando a navegação partir do Fechamento. |
| `app/templates/ponto/fechamento.html:6-11,86-87` | Aplicar o mecanismo existente de origem e retorno aos atalhos pertinentes. |
| `app/templates/folha/index.html:17-48`, `app/folha/views.py:386-391,724-728` | Preservar no envelope o recorte efetivamente escolhido. |
| `app/folha/views_retrato.py:149-184` | Validar empresa antes de selecioná-la e persistir a preferência. Afeta Retrato, PDF e Raio-X. |
| `app/api/views_mensageria.py:50-67` | Atualizar o catálogo de navegação, que atualmente declara Exportar sem parâmetros. |

O trio validado deve alimentar também a prévia, Raio-X e eventual POST explícito de geração do TXT. Esses consumidores recebem os mesmos campos. (`app/templates/folha/index.html:76-125`, `app/folha/views.py:105-133,429-452,594-610`)

### Permissão e parâmetros inválidos

`empresas_visiveis()` filtra empresas ativas e exclui cadastros de diagnóstico. `tem_acao()` verifica permissão global da ação. A visibilidade individual dos colaboradores possui regras por perfil, setor e posto. (`app/colaboradores/queries.py:78-87`, `app/colaboradores/mixins.py:238-266,322-331`)

A cura deve reutilizar essas autoridades de acesso conforme o escopo aplicável à Folha. Uma autorização única específica por empresa e ação de Folha ficou [nao verificado].

Já existem sanitizadores para inteiro, mês e ano, incluindo limites do PostgreSQL. (`app/core/sanitiza.py:11-35`)

Há pontos adicionais a cobrir porque Retrato e Raio-X consultam diretamente a empresa recebida, e o Retrato grava a preferência antes de validá-la. (`app/folha/views_retrato.py:155-166`, `app/folha/views.py:606-610`)

### Casos RED obrigatórios

| Cenário | Resultado exigido e referência |
|---|---|
| Fechamento com E, 11/2026, relógio em dezembro | Chegar em Folha/Exportar com E, 11/2026 selecionados. `app/templates/ponto/fechamento.html:86`, `app/folha/tests/test_volta_do_fechamento.py:125-146` |
| Menu e navbar partindo do Fechamento | Mesmo recorte efetivo. `app/templates/base.html:153,259` |
| Ida e volta pela Folha, Prévia e Raio-X | Restaurar origem e seleção efetiva. `app/folha/tests/test_volta_do_fechamento.py:195-244`, `app/core/tests/test_setas_voltar_origem.py:207-235` |
| Trocar filtros via HTMX e depois navegar | Transportar os valores novos. `app/folha/tests/test_volta_do_fechamento.py:164-172` |
| Acesso direto sem parâmetros, trio parcial e seleção de todas as empresas | Degradação coerente com o contrato de cada tela. `app/folha/views.py:87-100`, `app/folha/views_retrato.py:153-184` |
| Empresa inexistente, inativa, diagnóstica ou ID inválido | Recusa controlada, sem 500 ou seleção indevida. `app/core/sanitiza.py:11-35`, `app/colaboradores/queries.py:78-87` |
| Pessoa autorizada à empresa A tenta acessar B pela URL | Recusar acesso aos dados, prévia e exportação de B. `app/colaboradores/mixins.py:238-266,322-331` |
| Pessoa sem permissão de visualizar ou editar Folha | Respeitar os respectivos portões das views. `app/folha/views.py:90-91,106-107,459-460` |
| Mês 0/13, ano inválido, inteiro gigantesco e virada dezembro/janeiro | Sanitização e navegação coerentes. `app/core/sanitiza.py:11-35`, `app/ponto/views.py:1150-1153` |
| GET de navegação com trio válido | Selecionar os campos, mantendo a geração do TXT condicionada ao POST autorizado. `app/folha/views.py:105-133` |

**Atenção aos testes existentes:** as asserções que exigem ignorar o GET e voltar com os seletores civis precisam ser revistas junto com a cura. (`app/folha/tests/test_volta_do_fechamento.py:125-146,195-244`, `app/core/tests/test_setas_voltar_origem.py:149-235`)

### As duas cascas

- **saas_ui:** executar RED e smoke dos cliques reais. Contém as rotas de Ponto e Folha. (`app/config/urls.py:29,34`, `Caddyfile:8-10`)
- **saas_core:** verificar a integridade do URLConf restrito a health e API. (`app/config/urls_core.py:4-7`, `bin/prova_de_casca.py:68`)

**Veredito:** o contrato requerido pode ser atendido reutilizando `next_para`, `envelope_volta`, `destino_volta` e os sanitizadores existentes. A correção precisa alcançar emissores, receptores e os testes que hoje exigem a perda do contexto. (`app/core/templatetags/nav_extras.py:60-107`, `app/core/respostas.py:80-114`, `app/core/sanitiza.py:11-35`, `app/folha/tests/test_volta_do_fechamento.py:125-146`)

---

Auditoria somente de leitura. Execução dos RED, reprodução no ambiente de produção e confirmação independente do hash [nao verificado].

Limitação da dieta de leitura: duas janelas excederam aproximadamente 120 linhas (`app/ponto/views.py:1115-1248`, `app/folha/tests/test_volta_do_fechamento.py:120-249`).

## 18/12 14:25 · sessao 209740d74d82 · O317 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: medir impacto e fechar a fronteira entre lavra sincrona e fato novo silencioso | onde: app/docs/CORTES.md:706

# CONTRATO — O317, fatia 2/2

**MAO UNICA. REDESENHAR.** Reunir os pedidos pendentes do mensal antes de chamar seu escritor, mantendo a entrega financeira da fatia 1/2 e estendendo a composição à competência aberta e à lavra da célula. O PRONTO atualizado está no registro fornecido, posterior ao BACKLOG da cópia. `x_3_registro.txt:1`, `app/docs/BACKLOG.md:1809`, `CLAUDE.md:157-170`.

Há dois impedimentos para abrir o construtor: a medida de impacto exigida pelo corte de 17/12 e a garantia universal de lavra única diante de alterações silenciosas posteriores a uma lavra síncrona. A contagem de colaboradores efetivamente afetados e os minutos errados por competência estão [nao verificado]. `app/docs/CORTES.md:706`, `app/chamados/tests/test_o317_b1_lavra_unica.py:471-564`.

## 1. Desenho

### 1.1. Unidade de composição

A chave é **(empresa_id, colaborador_id, mes, ano)**, relativa à competência do fato, determinada por `competencia_do_fato`. A origem deve declarar todos os dias da jornada atingidos, inclusive a competência vizinha. `app/ponto/services/fechamento.py:2175-2221`, `app/ponto/registro_batida.py:254-261`, `app/docs/LEIS.md:77,125`.

A unidade de entrega é o conjunto de pedidos pendentes dessa chave que pertence à mesma fronteira causal. O construtor deve conservar os motivos, os pedidos duráveis, os coletores de pauta e as obrigações `apos_lavra` de cada participante. `app/ponto/services/fechamento.py:863-872,2438-2507`, `app/ponto/portas/celula.py:1525-1553`.

### 1.2. Nascimento e entrega

| Momento | Contrato |
|---|---|
| Declaração | O grupo nasce na origem do despacho, em `recalcular_por_evento`, usando `EfeitoMensalDeUmDia` e a fila já utilizada por ele. As declarações de batida com vários dias precisam participar da mesma composição. `app/ponto/services/efeito_mensal.py:12-18`, `app/ponto/services/fechamento.py:2475-2517`. |
| Savepoint | Cada pedido pertence ao savepoint que o registrou. A fila transacional determina quais declarações sobreviveram. Um pedido revertido desaparece, inclusive quando o grupo nasceu antes do savepoint. O mesmo vale para uma entrega síncrona revertida. `app/ponto/services/efeito_mensal.py:43-65,105-113`. |
| Commit | Entregar os pedidos sobreviventes, agrupados, antes de qualquer consumidor que dependa do mensal. Chamar `recalcular_fechamento_mes` uma vez para cada chave efetivamente reunida. `app/ponto/services/fechamento.py:833-838`, `app/ponto/management/commands/aplicar_col900.py:199-203`. |
| Autocommit | A propriedade do grupo pertence à operação produtora explicitamente delimitada. O `on_commit` em autocommit executa imediatamente, portanto registrar outro callback para tentar formar uma cauda é insuficiente. `app/ponto/portas/celula.py:523-525`. |
| Travas | Resolver a empresa atual e a competência sob a ordem Empresa → Colaborador. Preservar os vetos e a releitura da empresa da GUARDA. `app/ponto/services/fechamento.py:1318-1350,2546-2567`. |
| Encerramento | Entregar o resultado às obrigações daquele grupo e descartá-lo. Um ato independente, outra conexão ou outra transação recebe suas próprias declarações. `app/ponto/services/efeito_mensal.py:76-81,116-153`, `app/chamados/tests/test_o317_b1_lavra_unica.py:797-806,962-969,1258-1302`. |

O aproveitamento das sentinelas existentes deve servir à propriedade e à composição dos pedidos sobreviventes. A confirmação armazenada das lavras passadas deixa de decidir se uma solicitação posterior merece cálculo. `app/ponto/services/efeito_mensal.py:55-113`, `app/docs/LEIS.md:59,65`.

### 1.3. Efeitos encadeados e ordem

A fila contém também produtores de novos fatos e consumidores do gravado. A composição precisa respeitar essa ordem.

- Os rabos conhecidos que produzem pedidos financeiros devem completar suas declarações antes da entrega do grupo, sempre que a ordem operacional permitir. Exemplos são o julgamento, a reavaliação de faltas e os rabos de troca e permuta. `app/ponto/portas/celula.py:610-626,791-812`, `app/ponto/services/cartorio.py:2429-2437`.
- Quando um callback seguinte pode observar o mensal ou executar uma alteração independente, deve existir uma fronteira de entrega antes dele. Pedidos posteriores pertencem à próxima composição. R35 exige expressamente observar **10,29 h antes** da alteração e **8 h depois**. `app/chamados/tests/test_o317_b1_lavra_unica.py:1111-1130`.
- Callbacks desconhecidos conservam suas fronteiras e sua posição na fila. A autorização para executar callbacks dentro da E4B continua sendo a lista censada da própria cerca. `app/chamados/services/foto_e4b.py:30-95`.
- Na E4B, reunir os pedidos admitidos e entregá-los dentro do atomic, sob a cerca e antes da foto. Consumir também a cauda produzida pelos efeitos admitidos. Preservar as recusas de efeito fora do colaborador, competência alvo ou condições permitidas. `app/chamados/services/foto_e4b.py:54-95`, `app/ponto/services/fechamento.py:2523-2542`.
- Em comandos com vários commits, a composição integral exige fronteira explícita na operação produtora e tratamento dos fatos já efetivados caso uma etapa posterior falhe. A segurança dessa composição permanece [nao verificado] para a correção retroativa e `aplicar_col900 --reverter`. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:212-248`, `app/ponto/management/commands/aplicar_col900.py:174-203`.

### 1.4. Entrega síncrona obrigatória

A chamada síncrona encerra e entrega o grupo de pedidos anteriores que pode legitimamente absorver. O escritor deve terminar dentro da transação exigida pelo chamador.

| Porta | Obrigação |
|---|---|
| Revogação de recusa HE | Recalcular e executar `relavrar_colaborador` antes de retornar, com propagação de falha. `app/ponto/portas/he.py:549-550`, `app/ponto/services/fechamento.py:2454-2469`. |
| Restauração de batida | Recalcular no atomic da revisão, sob Empresa → Colaborador → Batida, antes de pedir nova medição à porta do export. `app/ponto/registro_batida.py:389-405`, `app/ponto/services/fechamento.py:2569-2595`, `app/ponto/services/par_relampago_na_lista.py:434-453`. |
| E4B | Lavrar antes da foto e dentro da cerca transacional. `app/chamados/services/foto_e4b.py:71-95`. |
| Plano de Folgas | Entregar o resultado antes da comparação e publicação de pauta. Preservar o cálculo devido em memória quando guardada. `app/escala/folgas.py:833-862`. |
| REGEN | Lavrar antes do retrato, do fechamento da régua e da comparação antes/depois. `app/ponto/portas/regen_exportada.py:269-335`. |

O grupo só pode retirar da fila os pedidos efetivamente satisfeitos por essa entrega. `apos_lavra` deve executar para cada obrigação satisfeita, ainda que vários pedidos tenham participado da mesma escritura financeira. `app/ponto/services/fechamento.py:2462-2467,2496-2507`.

### 1.5. REGEN e pedido durável

O par do passivo é a fronteira natural de composição da fatia exportada, pois o plantio e a REGEN já pertencem ao mesmo atomic. `app/chamados/services/passivo_validado.py:431-447,521-552`.

A ordem contratada é:

1. Plantar pelas portas oficiais e concluir os fatos que a lavra precisa ler. `app/chamados/services/passivo_validado.py:533-541`.
2. Reunir as demandas da chave alvo, incluindo as originadas pela batida e pela célula. Preservar separadamente as competências vizinhas. `app/ponto/registro_batida.py:254-261`, `app/ponto/portas/celula.py:1402-1411`.
3. Executar a REGEN síncrona pelo escritor existente, com suas condições de autorização e pauta própria. `app/ponto/portas/regen_exportada.py:186-211,269-286`.
4. Publicar a conclusão integral da chave somente com grade completa, diária motor bem-sucedida e oráculo aplicável bem-sucedido. Hash financeiro igual continua sendo lavra. `app/ponto/services/fechamento.py:1715-1719,1761-1798`, `app/chamados/tests/test_o317_b1_lavra_unica.py:172-190`.
5. Baixar apenas os IDs de pedidos pertencentes à entrega integral daquele grupo, no atomic correspondente. A entrega da célula ao consumidor continua pendente. Pedidos anteriores independentes e pedidos vizinhos conservam sua obrigação financeira. `app/ponto/portas/celula.py:1517-1553`, `app/ponto/portas/regen_exportada.py:297-305`.
6. Preservar retrato, hash, régua, pauta, autoria, motivo e relógio da borda. `app/ponto/portas/regen_exportada.py:269-335`.

O retorno de conclusão deve distinguir lavra efetiva, entrega integral, veto e falha. O contador `processados` continua contando escrituras efetivas. Grade incompleta deixa aberta a recuperação do grupo. O consumidor durável independente conserva o contrato da main, conforme B2. `app/ponto/services/fechamento.py:867-872,1777-1807`, `app/chamados/reconciliador.py:1640-1664`.

### 1.6. Limite demonstrado do PRONTO

| Caso | Cabe no redesenho? |
|---|---|
| Dois pedidos conhecidos, ambos pendentes antes da primeira lavra | Sim, composição pela chave. `app/chamados/tests/test_o317_b1_lavra_unica.py:755-766`. |
| Ausência, feriado ou CCT alterados por callback interposto entre dois pedidos | Sim, por fronteira entre as entregas. São duas lavras necessárias. `app/chamados/tests/test_o317_b1_lavra_unica.py:786-796,1061-1130`. |
| Julgamento adiado altera a ata | Sim, o fato posterior demanda sua própria entrega. R36 espera duas lavras. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`. |
| Julgamento adiado conserva a ata | Cabe quando os pedidos ainda podem ser reunidos antes da lavra ou a porta produz evidência de que nenhum novo efeito foi declarado. R37 precisa de testemunha própria. `app/ponto/portas/celula.py:1826-1863`, `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`. |
| REGEN síncrona concluída, seguida de alteração independente sem novo pedido financeiro | A garantia universal está [nao verificado]. `app/chamados/tests/test_o317_b1_lavra_unica.py:471-564`. |

**O último caso é a lacuna estrutural.** R10/R11 inserem uma callback de teste entre a REGEN e o despacho da batida. Ela representa uma escrita concorrente que venceu a corrida após o commit e usa produtores reais de feriado e alteração do corte. A barreira visível dessa fixture permite preservar duas lavras. `app/chamados/tests/test_o317_b1_lavra_unica.py:471-564`, `app/colaboradores/services/estrutura.py:18-22`.

Uma escrita equivalente realizada por outra transação, sem declaração financeira observável pelo grupo, pode deixar a mesma sequência de pedidos tanto quando houve alteração quanto quando nada mudou. A origem já dispõe de portas que apenas invalidam projeções, e essa invalidação admite falha absorvida. `app/ponto/services/fechamento.py:2256-2311`.

Nesse caso, suprimir a segunda lavra arrisca perder atualização financeira. Conservá-la incondicionalmente pode descumprir a lavra única da fatia 1/2. A existência de um sinal universal que resolva essa distinção está [nao verificado].

## 2. Destino do diff x_2

### 2.1. Sai

| Mudança | Destino |
|---|---|
| **B2** | Restaurar a condição da main `lavrados or veto == 'competencia_entregue'` no consumidor durável independente. Retirar seus argumentos `ato` e `lavras_completas`. `app/chamados/reconciliador.py:1640-1664`. |
| **B3** | Retirar o import de `transaction` e o `@transaction.atomic` externo de `_aplicar`. Preservar as fronteiras anteriores da correção retroativa. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:23,165-166,212-248`. |
| Fotografia de autoridades | Retirar `_feriados_da_lavra`, `_insumos_da_lavra`, `_gravado_da_lavra`, `_insumos_da_lavra_conferem` e `_fotografar_insumos_da_lavra`. Inclui a fotografia estreita herdada da fatia 1/2. `app/ponto/services/fechamento.py:627-770`. |
| Supressão dentro do escritor | Retirar `_entregar_cobertura`, `_sob_trava_da_lavra`, ativação de contexto, conferências e recargas exclusivas da fotografia. Adquirir as travas na entrada operacional do grupo. `app/ponto/services/fechamento.py:787-832,935-941,1053-1069,1351-1354`. |
| Publicação da prova | Retirar as cópias de entrada, gravado, furos e sobras associadas à prova. Preservar as leituras financeiras efetivamente utilizadas pelo escritor. `app/ponto/services/fechamento.py:1489-1494,1785-1796`. |
| Despacho condicionado a lavra passada | Retirar o gatilho `registrar_pedido` baseado em prova anterior. O pedido passa a integrar a composição antes da entrega. `app/ponto/portas/celula.py:1529,1549-1553`. |

A retirada de B3 também elimina a inversão potencial Vínculo → Empresa/Colaborador. O Plano de Folgas adquire Empresa → Colaborador → Vínculo. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:212-248`, `app/escala/views_plano_folgas.py:115-124`.

### 2.2. Fica

| Sítio | Contrato preservado |
|---|---|
| `app/ponto/services/efeito_mensal.py:12-18` | Declaração `EfeitoMensalDeUmDia`. |
| `app/chamados/services/passivo_validado.py:521-552` | Plantio, REGEN e pauta por par. |
| `app/ponto/registro_batida.py:254-261` | Todos os dias atingidos pela batida e retirada do mapa anexado às instâncias do colaborador. |
| `app/chamados/services/validacao.py:809-827` | Evento da resposta validada, inclusive quando não cria batida, na data do fato. |
| `app/ponto/portas/celula.py:407-420,467-482,1402-1411,1517-1547` | Pedido durável, agrupamento de dias e retirada do parâmetro `lavras_regen`. |
| `app/ponto/portas/regen_exportada.py:186-211,269-335` | REGEN síncrona, chave integral no retorno, retrato, motivo, hash, pauta própria e relógio da borda. |
| `app/ponto/services/fechamento.py:1777-1798` | Critério de completude, contador efetivo e entrega da pauta. |
| `app/ponto/services/fechamento.py:2438-2595` | Portas existentes, entrega síncrona e diferida, propagação ou absorção de falha conforme o chamador. |
| `app/escala/folgas.py:833-862` | Conclusão financeira e leitura devida guardada. |
| `app/chamados/services/foto_e4b.py:30-95` | Cerca, whitelist, recusa de desconhecido, consumo de cauda e sentinela da trava. |

Conservar o encadeamento dos callbacks em `app/chamados/signals.py:158,269,319,348,379,415`, `app/ponto/signals.py:313,350`, `app/ponto/portas/celula.py:626,812` e `app/ponto/services/cartorio.py:2437`. Os wrappers ficam somente quando servirem à composição real, preservando a identidade dos callbacks e o `robust=True` existente.

### 2.3. Órfãos que saem no mesmo commit — L-111 [nao verificado]

- `_RegistroDaLavra`, `confirmadas`, `prova`, `publicar` e os componentes exclusivos do cache de lavras. Revisar `_PedidoDoAto`, `_AtoNaTransacao`, `callback_do_ato`, `contexto_da_lavra`, `em_callback_da_lavra`, `SENTINELAS_DA_LAVRA`, `weakref` e `unwrap` conforme os leitores que restarem da composição. `app/ponto/services/efeito_mensal.py:23-155`, `app/chamados/services/foto_e4b.py:51-94`.
- `_baixar_pedidos_da_lavra`, se a baixa dos IDs integrantes do grupo passar diretamente pela porta existente. `app/ponto/services/fechamento.py:773-785`, `app/ponto/portas/celula.py:1517-1522`.
- Testes exclusivos da fotografia D11 e f5. As provas financeiras de retratação, catálogo e lote por colaborador devem sobreviver pelos caminhos reais. `app/chamados/tests/test_o317_b1_lavra_unica.py:1457-1616`.
- Asserções sobre `ato.prova`, igualdade de dicionários de insumos e chamadas de conferência. Reformular os REDs para observar pedidos sobreviventes, lavras, grade, ata e rubricas. `app/chamados/tests/test_o317_b1_lavra_unica.py:471-564,733-737,922-938,1226-1255,1433-1455`.
- A promessa de rollback integral acrescentada pelo D12, conservando a prova de contagem e a segurança das fronteiras anteriores. `app/chamados/tests/test_o317_b1_lavra_unica.py:1617-1654`.
- A entrada `_insumos_da_lavra` em `CLASSIFICAR`, preservando o selo de igualdade do censo. `app/core/tests/test_medida_turno_do_par.py:440,637`.
- Os dublês e argumentos exclusivos do contexto antigo. `app/chamados/tests/test_e4b_c4v7_memoria.py:207-251`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:35,62`, `app/chamados/tests/test_dia_batida_c1.py:146`, `app/ponto/tests/test_juiz_unico_eventos.py:653`.

A condição de saída é zero chamador ou leitor órfão, com lápide e remoção dos testes que certificavam exclusivamente o sítio retirado, conforme `app/docs/LEIS.md:139`.

## 3. Censo fechado da cópia

Censo estático por nomes, aliases e encaminhamentos do mensal, incluindo comandos e scripts fora de `app`. A cobertura de invocações externas à cópia está [nao verificado].

### 3.1. Agendadores imediatos

| Origem | Sítio |
|---|---|
| Validação e aceite de folga | `app/chamados/services/validacao.py:636,817` |
| Decisão de HE e revogação síncrona | `app/ponto/portas/he.py:250,549-550` |
| Registro e anotação de batida | `app/ponto/registro_batida.py:228,254-261,372` |
| Retratação, restauração e exclusão | `app/ponto/registro_batida.py:377-405,431` |
| Células agrupadas por competência | `app/ponto/portas/celula.py:570,1402-1411,1493` |
| Pedido tardio da candidata | `app/ponto/portas/celula.py:1553` |
| Lavra de veredito ou ata | `app/ponto/portas/celula.py:1566-1586` |
| Restauração de vínculo e referências | `app/colaboradores/services/vinculo.py:1073,1176` |
| Pedido durável de regeneração | `app/ponto/portas/celula.py:407-422,1525-1553` |

A composição antecipada já existente entre batida e célula está em `app/ponto/registro_batida.py:30-51` e `app/ponto/portas/celula.py:1585`. Ela recolhe os dias que precisarão integrar o pedido da batida.

### 3.2. Produtores que chegam aos agendadores

| Família | Sítios |
|---|---|
| Passivo validado | `app/chamados/services/passivo_validado.py:431-447,533-541` |
| Escrita de célula, edição e reversão | `app/ponto/portas/celula.py:379,410-422,465-470,784,1299,1395` |
| Troca e permuta | `app/ponto/portas/celula.py:808,932,1255` |
| Veredito, limpeza e carimbos | `app/ponto/portas/celula.py:1709,1726,1741,1812,1846,1861` |
| Vigência e âncora | `app/escala/signals.py:73,125` |
| Cadastro futuro | `app/ponto/services/cadastro_futuro.py:65` |
| Ajuste automático e reversão | `app/escala/services/escala_auto_executor.py:107,147` |
| Plano de Folgas e regenerações | `app/escala/folgas.py:308,408,414,841`, `app/escala/views_plano_folgas.py:175,252` |
| Vínculo, trabalho em feriado e alteração de cadastro | `app/colaboradores/services/vinculo.py:943,992,996` |
| Gerador | `app/ponto/management/commands/gerar_celulas.py:323` |
| Correção retroativa | `app/colaboradores/management/commands/corrigir_escala_retroativa.py:233-248` |
| Col900 | `app/ponto/management/commands/aplicar_col900.py:188` |
| Cartório e vigia | `app/ponto/management/commands/processar_cartorio.py:68`, `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78`, `app/ponto/services/vigia_de_hora.py:183` |

### 3.3. Callbacks que podem produzir novos pedidos

| Callback | Sítio |
|---|---|
| Retomada de regularização | `app/chamados/signals.py:146-158`, `app/chamados/services/regularizacao_ext.py:67,228` |
| Fechamento de beco | `app/chamados/signals.py:264-269`, `app/chamados/services/becos.py:80` |
| Silêncio dos isentos | `app/chamados/signals.py:314-319,343-348`, `app/chamados/services/silencio_isentos.py:52` |
| Feriado | `app/chamados/signals.py:374-379`, `app/chamados/services/feriado_reavaliar.py:66,88` |
| Filho encerrado acorda pai | `app/chamados/signals.py:409-415`, `app/chamados/reconciliador.py:1742` |
| Ausência | `app/ponto/signals.py:293-313`, `app/ponto/services/silencio_ausencia.py:123`, `app/ponto/services/ausencia.py:986` |
| Cerca do posto | `app/ponto/signals.py:338-350`, `app/ponto/services/geofence.py:417` |
| Rabos de célula | `app/ponto/portas/celula.py:610-626,805-812` |
| Julgamento adiado | `app/ponto/services/cartorio.py:2429-2437` |
| Consumo dentro da E4B | `app/chamados/services/foto_e4b.py:71-95`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:547` |

### 3.4. Entradas diretas do escritor mensal

| Natureza | Sítio |
|---|---|
| Frota | `app/ponto/services/fechamento.py:573,580` |
| Evento sínc

[truncado em 20000 de 45250 caracteres]

## 18/12 14:24 · sessao 3dc790eb048b · - · - · origem=Ronald (tmux)

**Censo consolidado**

| Origem | URL gerada para empresa E, 11/2026 | Resultado |
|---|---|---|
| Atalho Folha / Exportar, `app/templates/ponto/fechamento.html:86` | `/folha/exportar/?empresa=E&mes=11&ano=2026` | Envia o trio, porém a view ignora os parâmetros e renderiza mês civil e empresa vazia (`app/folha/views.py:87-100`, `app/templates/folha/exportar.html:26-48`). |
| Raio-X, `app/templates/ponto/fechamento.html:87` | `/folha/exportar/raiox/?empresa=E&mes=11&ano=2026` | Conserva o trio (`app/folha/views.py:594-610`). |
| Menu Fechamento, `app/templates/base.html:153` | `/folha/exportar/retrato/` | Descarta o trio na URL e resolve preferência de empresa e competência corrente (`app/folha/views_retrato.py:153-184`). |
| Gestão → Folha/Exportação, `app/templates/base.html:259` | `/folha/` | Descarta o trio, renderiza empresa vazia e mês civil (`app/folha/views.py:458-477`, `app/templates/folha/index.html:83-117`). |
| Voltar, `app/templates/ponto/fechamento.html:6-11` | Origem presente no envelope ou dashboard | Origem nua da Folha perde seleção; origem do Retrato conserva recorte (`app/templates/folha/index.html:18`, `app/folha/views_retrato.py:343`, `app/core/respostas.py:80-119`). |

Os dois menus ficam na navbar de usuário autenticado e staff (`app/templates/base.html:112,126,265-267`). As rotas são definidas em `app/config/urls.py:29,34`, `app/folha/urls.py:7,20,27,31`.

O Retrato também navega dentro da própria Folha: setas de competência, PDF, Raio-X e pílulas. Todos carregam empresa e competência pelo recorte existente (`app/templates/folha/_retrato_barra.html:15-19,51,72-75,120`, `app/folha/views_retrato.py:275-278,321-349`, `app/folha/retrato_folha.py:819-826,886`). A barra genérica apenas renderiza os destinos recebidos (`app/templates/core/_barra_gestao.html:67`).

O painel situacional oferece entrada em `/ponto/fechamento/?next=/`, sem trio (`app/colaboradores/views.py:2707-2708`). As linhas de Fechamento levam à Gestão de HE, painel de ponto e operações de fechamento (`app/templates/ponto/_fech_linha.html:27-29`, `app/ponto/services/fechamento_lista.py:45-48`, `app/templates/ponto/partials/painel_fechamento.html:16,20,86,116`, `app/templates/ponto/fechamento.html:361`). Outros destinos Folha dinâmicos [não verificado].

**Sentido inverso**

- Folha → Fechamento usa `next_para` com origem nua e JS que anexa o trio somente se houver empresa selecionada (`app/templates/folha/index.html:17-47`).
- Prévia e Raio-X enviam o trio ao Fechamento, porém usam o referer como origem da volta, que pode conter seleção anterior à escolha nos seletores (`app/folha/views.py:385-391,723-728`, `app/core/respostas.py:83-90`).
- Retrato → Tela anterior envia trio com origem completa, inclusive após troca HTMX (`app/templates/folha/_retrato_barra.html:93`, `app/folha/views_retrato.py:343,351-352`).

**Contrato existente a revisar**

Os testes atualmente exigem ignorar deliberadamente GET na Folha e Exportar (`app/folha/tests/test_volta_do_fechamento.py:125-147`), retornar à Folha sem parâmetros pelo botão Voltar e descartar seleção nos seletores (`app/core/tests/test_setas_voltar_origem.py:149-169,207-235`). O catálogo consumido pela mensageria declara Exportar com parâmetros vazios (`app/api/views_mensageria.py:62-67`).

O mecanismo comum é `next_para` e `envelope_volta` (`app/core/templatetags/nav_extras.py:60-106`). O JS compartilhado de volta captura formulários e requisições HTMX (`app/templates/core/_posicao_volta.html:57-110`).

A visibilidade de empresas exclui inativas e diagnósticas, mas recebe zero argumentos relativos ao usuário (`app/colaboradores/queries.py:78-87`). `tem_acao` autoriza por codename global (`app/colaboradores/mixins.py:322-331`). Restrição individual por empresa [não verificado].

Como limite adjacente, o menu também oferece Holerites (`app/templates/base.html:258`), `/holerite/`, com universo de empresas visíveis e parâmetro `comp=ano-mes`, padrão última competência fechada (`app/config/urls.py:33`, `app/holerite/urls.py:7`, `app/holerite/views.py:55-75`).

## 18/12 14:24 · sessao 038bffc8bb6a · - · - · origem=Ronald (tmux)

**Autoridade registrada**

- `app/docs/JUIZES.md:86-101`, `app/core/juizes.py:152-158,313` e `app/docs/CORTES.md:539` registram o C19 `tarefa_do_dia` como autoridade sobre as ações exigíveis por instância de marco, responsável e porta.
- `app/docs/LEIS.md:151` estabelece a L-129, com prioridade do colaborador que deve resposta. `app/docs/CORTES.md:567` esclarece que o responsável é o primeiro com ação alcançável na ordem colaborador, admin, ou sem porta.
- A classificação da divergência pela L-099 tem autoridade em `app/ponto/management/commands/e6_oraculo.py:53-110`, conforme `app/docs/LEIS.md:124` e `app/docs/CORTES.md:648`. Folga indefinida implica CADASTRO inclusive com batidas ímpares.

**Lista do admin**

A assinatura C11 exige cumulativamente:

1. Empresa ativa, competência atual ou anterior ainda não entregue, até ontem. `app/escala/services/cadastro_realidade.py:612-641`, `app/ponto/services/he_pendente_lavrado.py:330-346`.
2. Colaborador ativo, célula indefinida e protesto `PREVISTO_COM_DIA_INDEFINIDO`. `app/escala/services/cadastro_realidade.py:538-542`.
3. Pergunta viva e `porta_da_tarefa(...) is None`. `app/escala/services/cadastro_realidade.py:546-560`.
4. Alguma pergunta viva ancorada em chamado terminal, ou todas as vivas sem âncora e respondidas. `app/escala/services/cadastro_realidade.py:575-585`.
5. Defeito de folga no cadastro do dia. `app/escala/services/cadastro_realidade.py:585`, `app/escala/models.py:1388-1397`.

O dono vem de `InsumosDoDono.dono` e a ação apresentada é cadastrar a folga no Plano de Folgas do mês civil e posto do vínculo do dia. A existência de pai LIMBO vivo é dispensável. `app/escala/services/cadastro_realidade.py:592-607,799-804,827-841,1106-1110`.

Qualquer condição que deixe de valer retira C11. Outra assinatura pode manter o mesmo dia na lista. `app/escala/services/cadastro_realidade.py:538-585,1278-1300`. A11 também lista colaboradores cujo vínculo no fim da janela tem classe LIMBO, porém a assinatura é agregada e não identifica dias específicos. `app/ponto/services/esmeril_espelho.py:26,96-101,231-258`, `app/escala/services/cadastro_realidade.py:1141-1147,1283-1284`.

A presença dos dois dias relatados na lista em produção permanece [nao verificado].

**Ponto adicional para a cura**

`app/folha/retrato_folha.py:1189-1221` gera avisos cadastrais para dias `espelho_indefinida`, consultando o vínculo do dia, o defeito de folga e o juiz L-099. A lavra incorpora o resultado em `app/folha/retrato_folha.py:1263,1311`, e o leitor o consulta em `app/folha/retrato_folha.py:1057`. A regra da tela registrada em `app/docs/BACKLOG.md:1259` exige que o próximo responsável diário venha de `tarefa_do_dia`.

## 18/12 14:24 · sessao 9e366e61fc48 · - · - · origem=Ronald (tmux)

- **Defeito comprovado na chegada.** O atalho `Folha / Exportar` envia `/folha/exportar/?empresa=ID&mes=11&ano=2026`, mas a view ignora a querystring. As duas telas principais de Folha inicializam empresa vazia e mês/ano civis atuais. (`app/templates/ponto/fechamento.html:86`, `app/folha/views.py:87-100,458-475`, `app/templates/folha/exportar.html:26-46`, `app/templates/folha/index.html:83-116`).
- **Teste cristaliza o comportamento.** `test_folha_e_exportar_renderizam_os_seletores_civis_independente_do_get` exige empresa vazia e dezembro de 2026 inclusive quando recebe o trio válido. O contrato desse teste precisa mudar juntamente com os consumidores. (`app/folha/tests/test_volta_do_fechamento.py:124-146`).
- **Origem histórica documentada.** UI-SETAS-CLASSE retirou o preenchimento pela URL ao reduzir o escopo na s8. O requisito atual exige reabrir esse ponto. (`app/docs/RELATO.md:8952-8954`).
- **Autorização.** `empresas_visiveis()` filtra empresas ativas e exclui diagnósticas, sem considerar o usuário. `tem_acao()` verifica permissões globais. A regra individual existente para colaboradores usa perfil, setor e posto. (`app/colaboradores/queries.py:78-88`, `app/colaboradores/mixins.py:238-266,322-331`).
- **Contexto de navegação existente.** `next_para` monta querystring e envelope de retorno. `destino_volta` valida e resolve a volta. Os parâmetros diretos são `empresa`, `mes`, `ano`, enquanto `empresa_id` aparece no contexto interno de Fechamento. (`app/core/templatetags/nav_extras.py:91-105`, `app/core/respostas.py:76-114`, `app/ponto/views.py:1122-1133,1203-1212`).
- **Duas cascas.** As telas estão no URLConf de saas_ui e no correspondente CI. saas_core registra apenas health e API própria. (`app/config/urls.py:29,34`, `app/config/urls_ci.py:10,15`, `app/config/urls_core.py:4-7`, `app/core/tests/test_rota_pede_sessao.py:50-57`).

## 18/12 14:24 · sessao 3451cf95b791 · - · - · origem=Ronald (tmux)

A navegação pertence à **UI-SETAS-CLASSE**. A fatia f2 inclui expressamente Fechamento e Retrato, com registros de correções posteriores em `fechamento.html` e `test_volta_do_fechamento.py`. (`app/docs/BACKLOG.md:3380`, `app/docs/RELATO.md:8400-8411`, `app/docs/RELATO.md:9637-9640`).

A redução de escopo da obra retirou deliberadamente o preenchimento de Folha e Exportar via URL. Os testes atuais cristalizam esse comportamento, inclusive o retorno sem seleção. (`app/docs/RELATO.md:8953`, `app/folha/tests/test_volta_do_fechamento.py:125-146`, `app/core/tests/test_setas_voltar_origem.py:207-235`).

O Wizard trata do alcance da correção de fase do vínculo, da data proposta e do piso permitido. (`app/docs/BACKLOG.md:1278`, `app/colaboradores/views_fase.py:69-115`, `app/escala/services/fase_na_tela.py:125-166`, `app/colaboradores/services/vinculo.py:64-102`, `app/templates/colaboradores/partials/_fase_12x36.html:51-52`). A lista integral dos arquivos alterados por commit permanece [nao verificado].

**Contrato RED proposto**

- Validar o trio `empresa`, `mes`, `ano` recebido por GET e refletir a seleção em ambos os templates, na prévia e no POST explícito de exportação. (`app/folha/views.py:88-102`, `app/folha/views.py:458-478`, `app/templates/folha/index.html:76-125`, `app/templates/folha/exportar.html:20-56`).
- Aproveitar `next_para`, `envelope_volta` e `destino_volta` para transportar o trio efetivamente escolhido nos dois sentidos. (`app/core/templatetags/nav_extras.py:60-108`, `app/core/respostas.py:80-115`).
- Cobrir acesso direto sem seleção, troca de empresa, troca de competência, virada de ano, todas as empresas, retorno via HTMX, empresa inexistente/inativa/diagnóstica, parâmetros malformados e acesso a outra empresa. `empresas_visiveis()` filtra visibilidade cadastral e `tem_acao()` determina a autorização global da ação. O escopo individual já possui leitores próprios. (`app/colaboradores/queries.py:78-87`, `app/colaboradores/mixins.py:239-265`, `app/colaboradores/mixins.py:322-331`).
- Atualizar os testes que exigem o descarte da seleção e conservar os testes das duas setas de competência, inclusive sem empresa. (`app/folha/tests/test_volta_do_fechamento.py:125-146`, `app/folha/tests/test_volta_do_fechamento.py:195-288`, `app/core/tests/test_setas_voltar_origem.py:149-235`).
- Exercitar a navegação na `saas_ui` e seu equivalente CI. A `saas_core` possui URLConf de API e health, cuja segregação deve ser testada. (`Caddyfile:8-10`, `app/config/urls.py:29-34`, `app/config/urls_ci.py:10-15`, `app/config/urls_core.py:4-7`, `app/core/tests/test_rota_pede_sessao.py:95-96`).

## 18/12 14:23 · sessao e65f7d2a1224 · O317 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir gravacoes sobreviventes e divergencia financeira na sombra | onde: app/docs/CORTES.md:706

## A. Histórico gravado — somente leitura

A quantidade de pessoas que receberam múltiplas lavras mensais pelo mesmo ato e tiveram resultados diferentes está **[nao verificado]**.

| Registro | Evidência disponível |
|---|---|
| `FechamentoMensal` | Uma linha por colaborador e competência, sobrescrita pelo escritor. `app/ponto/models.py:490-493`, `app/ponto/services/fechamento.py:1612-1668` |
| `DiaPago` | Substituição das linhas anteriores da mesma versão. `app/ponto/services/dia_pago.py:394-395` |
| `EventoCelula` | Evento da célula e eventual baixa financeira, inclusive por cobertura ou veto. `app/ponto/portas/celula.py:1514-1553` |
| `derivado_em` | Carimbo da última derivação, sujeito a invalidação. `app/ponto/services/fechamento.py:1656,2294-2300` |
| `LogAuditoria` | A REGEN conserva os valores anteriores e posteriores à porta. A multiplicidade de lavras internas permanece [nao verificado]. `app/ponto/portas/regen_exportada.py:313-326` |

Nenhum desses registros examinados individualmente permite reconstruir a sequência completa de lavras mensais vinculada ao mesmo ato. A existência de outra fonte histórica suficiente está [nao verificado].

O bloco mede a cobertura do gravado e o movimento comprovado pela auditoria REGEN. Universo de 10, 11 e 12/2026, unidade pessoa-competência e custo de zero passagens pelo motor. Execução [nao verificado].

```python
from collections import Counter
from django.db import connection, transaction
from ponto.models import FechamentoMensal
from core.models import LogAuditoria

MESES = (10, 11, 12)
assert not connection.in_atomic_block

with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute("SET TRANSACTION READ ONLY")

    mensais = Counter()
    derivados = Counter()
    pessoas = set()

    for cid, mes, carimbo in (
        FechamentoMensal.objects
        .filter(ano=2026, mes__in=MESES)
        .order_by()
        .values_list("colaborador_id", "mes", "derivado_em")
        .iterator()
    ):
        pessoas.add(cid)
        mensais[mes] += 1
        derivados[mes] += int(carimbo is not None)

    movimentos = set()
    for cid, antes, depois in (
        LogAuditoria.objects
        .filter(acao="regen_em_exportada", modelo="FechamentoMensal")
        .order_by()
        .values_list("objeto_id", "valor_antes", "valor_depois")
        .iterator()
    ):
        a = (antes or {}).get("campos")
        d = (depois or {}).get("campos")
        if not isinstance(a, dict) or not isinstance(d, dict):
            continue
        if d.get("ano") != 2026 or d.get("mes") not in MESES:
            continue
        if any(a[k] != d[k] for k in a.keys() & d.keys()
               if k not in ("mes", "ano")):
            movimentos.add((cid, d["mes"]))

    for mes in MESES:
        print(2026, mes, "pares_gravados", mensais[mes],
              "derivados", derivados[mes],
              "pares_movimento_regen",
              sum(m == mes for _, m in movimentos))
        print(2026, mes, "lavras_repetidas_mesmo_ato",
              "[nao verificado]",
              "gravados_divergentes", "[nao verificado]")

    print("pessoas_gravadas", len(pessoas))
    print("pares_gravados", sum(mensais.values()))
    print("motor", 0)
```

## B. Impacto pela função real — sombra com rollback

A medida proposta compara três resultados financeiros.

- Primeira lavra sobrevivente da cadeia da main.
- Gravado final da main, depois de todos os callbacks e pedidos financeiros nascidos no caso.
- Gravado final da candidata O317.

Essa comparação permite medir também o efeito de conservar somente a primeira lavra. O R36/R37 demonstra uma situação em que a ata muda entre os efeitos e exige nova lavra. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`.

**Universo do ensaio**

- Caso 1 — censo dos pares admitidos pelo DRY do passivo em competência aberta, aplicados pela porta real. `app/chamados/services/passivo_validado.py:316-447`.
- Caso 2 — julgamento real de cada célula existente até o dia do ensaio, dentro das janelas oficiais do universo do escritor. `app/ponto/services/cartorio.py:2397-2460`, `app/ponto/services/fechamento.py:505,2219`.
- Caso 3 — reprodução da composição de efeitos do R36/R37 nas células existentes com `batida_sem_par` na ata. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`.

Exclusões propostas: competências trancadas, empresas barradas pela GUARDA, células futuras, pedidos anteriores ao caso e processamento posterior da etapa de chamados do outbox. A incidência histórica dos casos 2 e 3 permanece [nao verificado].

**Como rodar:** o mesmo bloco na main real, seguido da candidata, sobre restaurações equivalentes da sombra. Na segunda execução, fornecer a linha JSON produzida pela primeira. A equivalência das restaurações e a disponibilidade da main estão [nao verificado].

O uso das duas árvores é necessário porque desabilitar apenas a fotografia na candidata preservaria as alterações do despacho tardio e da baixa durável. `app/ponto/portas/celula.py:1545-1553`, `app/chamados/reconciliador.py:1652-1663`.

```python
import inspect
import json
import logging
import io
import re
import time
import traceback

from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager, redirect_stdout, redirect_stderr
from datetime import datetime
from decimal import Decimal
from functools import wraps
from unittest.mock import patch

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.db.models import Max
from django.utils import timezone
from freezegun import freeze_time

from colaboradores.models import Colaborador
from escala.models import CelulaDia, EventoCelula
from chamados.models import PerguntaDisputa
from chamados import reconciliador
from chamados.services import passivo_validado as pv
from folha.export import competencia_entregue
from ponto.janelas import janela_fechamento
from ponto.models import FechamentoMensal
from ponto.services import fechamento as fe, cartorio as ca, dia_pago as dp
from ponto.motor_calculo_v2 import MotorBase, MotorComercial, MotorTurnoPartido
from ponto.portas.regen_exportada import valores_do_gravado
from ponto.management.commands.aplicar_09_corte_b import CAMPOS

with connection.cursor() as cur:
    cur.execute("SELECT current_database()")
    assert cur.fetchone()[0] == "sombra"
assert connection.settings_dict["HOST"] == "sombra_db"
assert not connection.in_atomic_block
assert not connection.run_on_commit

MESES = (10, 11, 12)
RUBRICAS = tuple(k for k in CAMPOS if
                 k.startswith(("horas_", "minutos_")) or
                 k == "saldo_banco_horas")
NOVA = "ato" in inspect.signature(
    fe.recalcular_fechamento_mes).parameters

BASE = json.loads(input("JSON MAIN: ")) if NOVA else None
AGORA = datetime.fromisoformat(BASE["agora"]) if BASE else timezone.now()
HOJE = timezone.localdate(AGORA)

autor = get_user_model().objects.filter(
    is_active=True, is_staff=True, is_superuser=True
).order_by("pk").first()
assert autor is not None

def foto(cid, mes, ano):
    v = valores_do_gravado(cid, mes, ano)
    if v is None:
        return None
    return [
        None if v[k] is None else str(
            Decimal(str(v[k])) *
            (1 if k.startswith("minutos_") else 60)
        )
        for k in RUBRICAS
    ]

class ErroCaso(RuntimeError):
    pass

# Commit lógico por savepoint, dentro do rollback físico. [nao verificado]
@contextmanager
def sombra(erros, cont):
    conn = connection
    root = transaction.atomic()
    Atomic = transaction.Atomic
    enter_real, exit_real = Atomic.__enter__, Atomic.__exit__

    def proibido(*args, **kwargs):
        raise ErroCaso("fronteira fisica")

    def drenar():
        fila, conn.run_on_commit = conn.run_on_commit, []
        # A fila mantém vivos os registros referenciados pela sentinela.
        while fila:
            _, cb, robust = fila.pop(0)
            cont["callbacks"] += 1
            cont[type(cb).__name__] += 1
            if cont["callbacks"] > 5000:
                raise ErroCaso("teto callbacks")
            try:
                cb()
            except Exception as exc:
                erros.append(["callback", type(cb).__name__,
                             type(exc).__name__])
                if not robust:
                    raise

    def entrar(obj):
        externa = not conn.in_atomic_block
        if not externa:
            return enter_real(obj)
        conn.in_atomic_block = True
        savepoint = obj.savepoint
        obj.savepoint = True
        try:
            return enter_real(obj)
        finally:
            obj.savepoint = savepoint

    def sair(obj, *exc):
        externa = len(conn.atomic_blocks) == 2
        resultado = exit_real(obj, *exc)
        if externa:
            if conn.needs_rollback:
                raise ErroCaso("rollback logico pendente")
            conn.in_atomic_block = False
            drenar()
        return resultado

    with root:
        root._from_testcase = True
        try:
            with ExitStack() as stack:
                stack.enter_context(patch.object(Atomic, "__enter__", entrar))
                stack.enter_context(patch.object(Atomic, "__exit__", sair))
                stack.enter_context(patch.object(
                    conn, "get_autocommit", lambda: not conn.in_atomic_block))
                for metodo in ("commit", "rollback", "set_autocommit", "close"): [nao verificado]
                    stack.enter_context(patch.object(conn, metodo, proibido))

                conn.in_atomic_block = False
                yield
                assert conn.atomic_blocks == [root]
                assert not conn.run_on_commit
        finally:
            conn.in_atomic_block = True
            transaction.set_rollback(True)

# Censo das portas.
pares = {}
exclusoes = Counter()
casos = []

with freeze_time(AGORA):
    for mes in MESES:
        for c in fe.universo_da_competencia(mes, 2026).select_related(
                "empresa").order_by("pk"):
            if fe.competencia_trancada(c.empresa_id, mes, 2026):
                exclusoes[(mes, "trancada")] += 1
                continue
            if fe.empresas_com_competencia_guardada(
                    mes, 2026, empresa_id=c.empresa_id):
                exclusoes[(mes, "guardada")] += 1
                continue

            exp = int(bool(competencia_entregue(c.empresa_id, mes, 2026)))
            pares[(c.pk, mes, 2026)] = exp
            ini, fim = janela_fechamento(mes, 2026, c.empresa)

            for pk, dia, ata in CelulaDia.objects.filter(
                    colaborador_id=c.pk, data__range=(ini, min(fim, HOJE))
            ).order_by("pk").values_list("pk", "data", "ata"):
                casos.append((2, c.pk, mes, 2026, pk, exp))
                if (ata or {}).get("batida_sem_par"):
                    casos.append((3, c.pk, mes, 2026, pk, exp))

    # O DRY tem warning de resumo normal.
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        dry = pv.reparar(
            apply=False, hoje=HOJE,
            competencias={(m, 2026) for m in MESES})

    for l in dry["competencias"]:
        chave = (l["colab_id"], l["mes"], l["ano"])
        if chave in pares and pares[chave] == 0 and not l["exportada"]:
            casos.append((1, *chave, 0, 0))

casos = sorted(set(casos))
print("universo", len(pares), "casos", len(casos))
print("exclusoes", sorted((m, t, n)
                          for (m, t), n in exclusoes.items()))
print("dry_erros", len(dry["erros"]))

ATUALIZACOES = FechamentoMensal._meta.db_table.lower()
update_real = re.compile(r'"id"\s*=\s*%s', re.I)

def executar(caso):
    tipo, cid, mes, ano, celpk, exp = caso
    alvo = (cid, mes, ano)
    erros, journal, marcas = [], [], {}
    cont = Counter()
    log_original = logging.Logger.handle
    lavrar_real = dp.lavrar
    profundidade_motor = 0

    # Toda gravação observada entra no journal.
    # ROLLBACK TO SAVEPOINT retira as gravações revertidas.
    def sqlspy(execute, sql, params, many, ctx):
        resultado = execute(sql, params, many, ctx)
        s = sql.strip()
        u = s.upper()

        if u.startswith("SAVEPOINT "):
            marcas[s.split()[-1]] = len(journal)
        elif u.startswith("ROLLBACK TO SAVEPOINT "):
            sid = s.split()[-1]
            del journal[marcas[sid]:]
        elif u.startswith("RELEASE SAVEPOINT "):
            marcas.pop(s.split()[-1], None)

        elif (u.startswith("UPDATE ") and
              ATUALIZACOES in s.lower().split(" SET ")[0] and
              '"horas_trabalhadas"' in s and '"derivado_em"' in s):
            n = ctx["cursor"].rowcount
            if n != 1 or many:
                raise ErroCaso("rowcount mensal")

            pos = u.index(" WHERE ")
            match = update_real.search(s, pos)
            if match is None:
                raise ErroCaso("identidade mensal")
            pk = params[s[:match.end()].count("%s") - 1]
            chave = FechamentoMensal.objects.filter(pk=pk).values_list(
                "colaborador_id", "mes", "ano").get()
            journal.append(("mensal", chave, foto(*chave)))
        return resultado

    def diaria(c, m, a, *args, **kwargs):
        n = lavrar_real(c, m, a, *args, **kwargs)
        if not isinstance(n, int) or n <= 0:
            raise ErroCaso("diaria sem escrita")
        journal.append(("diaria", (c.pk, m, a),
                        kwargs.get("versao", "motor"), n))
        return n

    # Motor conta custo computacional, nunca lavras.
    def observar_motor(original):
        @wraps(original)
        def rodar(*args, **kwargs):
            nonlocal profundidade_motor
            externa = profundidade_motor == 0
            profundidade_motor += 1
            try:
                if externa:
                    cont["motor_passagens"] += 1
                return original(*args, **kwargs)
            finally:
                profundidade_motor -= 1
        return rodar

    # Registra localização e nível, sem formatar mensagens do sistema.
    def log_seguro(logger, registro):
        if registro.levelno < logging.WARNING:
            return
        if (registro.name == pv.__name__ and
                str(registro.msg).startswith("O317 passivo:")):
            return
        erros.append(["log", registro.name,
                      registro.lineno, registro.levelno])

    # Saídas externas substituídas por respostas locais.
    def transporte_bloqueado(*args, **kwargs):
        erros.append(["transporte", 1])
        raise ErroCaso("transporte externo")

    resultado = None
    inicio = time.perf_counter()

    try:
        with freeze_time(AGORA), ExitStack() as stack:
            stack.enter_context(redirect_stdout(io.StringIO()))
            stack.enter_context(redirect_stderr(io.StringIO()))
            stack.enter_context(patch.object(
                logging.Logger, "handle", log_seguro))
            stack.enter_context(patch(
                "pywebpush.webpush", return_value=None))
            stack.enter_context(patch(
                "chamados.fcm_utils.push_fcm", [nao verificado]
                return_value={"ok": True, "motivo": "sombra",
                              "token_invalido": False}))
            stack.enter_context(patch(
                "socket.socket.connect", transporte_bloqueado))
            stack.enter_context(patch(
                "socket.socket.connect_ex", transporte_bloqueado))
            stack.enter_context(patch.object(dp, "lavrar", diaria))

            for cls in (MotorBase, MotorComercial, MotorTurnoPartido):
                stack.enter_context(patch.object(
                    cls, "calcular_mes", observar_motor(cls.calcular_mes)))

            with sombra(erros, cont), connection.execute_wrapper(sqlspy):
                c = Colaborador.objects.select_related("empresa").get(pk=cid)
                antes = foto(*alvo)
                ev0 = EventoCelula.objects.aggregate(pk=Max("pk"))["pk"] or 0

                if tipo == 1:
                    kw = {}
                    if "agora" in inspect.signature(pv.reparar).parameters:
                        kw["agora"] = AGORA
                    r = pv.reparar(
                        apply=True, user=autor, hoje=HOJE,
                        empresas=[c.empresa],
                        competencias={(mes, ano)},
                        colaboradores=[cid], **kw)
                    cont["plantadas"] = r["plantada"]
                    cont["recusadas"] = sum(r["recusada"].values())
                    if r["erros"]:
                        erros.append(["passivo", len(r["erros"])])

                else:
                    cel = CelulaDia.objects.get(pk=celpk)
                    if tipo == 2:
                        ca.julgar_celula(
                            c, cel.data, agora=AGORA, forcar=True)
                    else:
                        # Composição R36/R37 usando as portas reais.
                        with transaction.atomic():
                            PerguntaDisputa.trava_na_ordem(cid)
                            kw = {}
                            if NOVA:
                                from ponto.services.efeito_mensal import (
                                    contexto_da_lavra)
                                kw["ato"] = contexto_da_lavra()
                            fe.recalcular_fechamento_mes(
                                mes, ano, colaborador_ids=[cid],
                                propagar_falha=True, **kw)
                            ca.julgar_celula(
                                c, cel.data, agora=AGORA, forcar=True)
                            fe.recalcular_por_evento(
                                c, cel.data, motivo="O317 medida",
                                serializar=True)

                # Etapa financeira real dos pedidos nascidos neste ensaio.
                vistos = set()
                while True:
                    pendentes = list(EventoCelula.objects.filter(
                        pk__gt=ev0, pedido_recalculo__isnull=False,
                        recalculado_em__isnull=True
                    ).order_by("pk").values_list("pk", flat=True))
                    if not pendentes:
                        break
                    for pk in pendentes:
                        if pk in vistos or len(vistos) >= 500:
                            raise ErroCaso("pedido sem baixa")
                        vistos.add(pk)
                        reconciliador._consumir_recalculo_da_regen(pk, AGORA)

                # Escritas laterais exigem ampliação do caso.
                if any(e[1] != alvo for e in journal):
                    erros.append(["lavra_fora_do_par", 1])

                mensais = [e[2] for e in journal
                           if e[0] == "mensal" and e[1] == alvo]
                for e in journal:
                    if e[0] == "diaria":
                        cont["lavras_" + e[2]] += 1
                        cont["linhas_" + e[2]] += e[3]

                cont["mensais"] = len(mensais)
                final = foto(*alvo)

                if mensais:
                    if not cont["lavras_motor"]:
                        erros.append(["mensal_sem_motor", 1])
                    if final is None or any(v is None for v in final):
                        erros.append(["grade_ou_mensal_incompleto", 1])

                resultado = {
                    "caso": list(caso),
                    "antes": antes,
                    "primeira": mensais[0] if mensais else None,
                    "final": final,
                    "cont": dict(cont),
                }

    except Exception as exc:
        frame = traceback.extract_tb(exc.__traceback__)[-1]
        erros.append(["exception", type(exc).__name__,
                      frame

[truncado em 20000 de 26205 caracteres]

## 18/12 14:22 · sessao 519f1dd6a937 · O122-ETAPA-2 · leitura · origem=Code

RESUMO: verde | proximo: validar em tela com Só em uso marcado | onde: app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:314

### 1. Comportamento atual

A rota `tipos/` chama `lista_tipos_escala`, que executa os seguintes passos. (`app/escala/urls.py:12`)

- Carrega o catálogo completo de tipos de escala. (`app/escala/views.py:126-131`)
- Obtém os vínculos de hoje pela função `vinculos_do_dia_carregado`, que delega a decisão a `vinculo_do_dia`. (`app/escala/views.py:166-168`, `app/escala/alimentacao.py:332-370`)
- Recorta os colaboradores pelo posto do vínculo e agrupa-os por escala. (`app/escala/views.py:185-199`, `app/core/filtro.py:181-183`, `app/escala/views.py:237-243`)
- Calcula `uso` por tipo e aplica o toggle na montagem da árvore. (`app/escala/views.py:277-278`, `app/escala/views.py:246-263`)

| Estado | Resultado |
|---|---|
| Desmarcado | Catálogo completo, com tipos de uso zero exibidos com `opacity:.5`. (`app/escala/views.py:259-263`, `app/templates/escala/_tipos_resultado.html:4,30`) |
| Marcado | Somente tipos com uso no recorte, preservando raízes que tenham descendentes em uso. (`app/escala/views.py:259-263`) |

A página completa e a resposta HTMX consomem o mesmo contexto e o mesmo partial de resultados. (`app/escala/views.py:300-319,353`, `app/templates/escala/tipos_lista.html:85`)

### 2. Contrato da obra

- **BACKLOG:** “universo = vinculo HOJE pela juiza `vinculo_do_dia`” e “toggle 'so em uso'”. (`app/docs/BACKLOG.md:1916`)
- **PROMPTS:** “escala com 0 apagada, toggle 'so em uso'”. (`app/docs/PROMPTS.md:1524`)
- **CORTES:** determina o compartilhamento do componente de filtro universal. (`app/docs/CORTES.md:467`)

**O comportamento relatado é compatível com o pedido.** A interpretação de “apagada” como visualmente atenuada está materializada no template e expressamente exigida pelo teste. O contrato textual deixa implícita a extensão do catálogo quando o toggle está desmarcado. (`app/docs/PROMPTS.md:1524`, `app/templates/escala/_tipos_resultado.html:4,30`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:324-332`)

### 3. Contagens

- **Pessoas por escala:** são do posto selecionado, considerando os demais filtros, em ambos os estados do toggle. (`app/escala/views.py:197-243,275-278`)
- **Quantidade de filhos:** corresponde a todos os descendentes cadastrados daquela raiz. (`app/escala/views.py:258-261`)
- **Contador geral do filtro:** apresenta o número de pessoas do recorte sobre o total da população carregada. (`app/escala/views.py:241,308`)

A indicação ao usuário é indireta. O filtro mostra o posto selecionado, mas os contadores individuais têm apenas os textos “Pessoas nesta escala” ou “Ver pessoas nesta escala”, sem explicitar o alcance da contagem. (`app/templates/core/_filtro_campos.html:82-89`, `app/templates/escala/_tipos_resultado.html:18-22,39-43`)

### 4. Teste existente [nao verificado]

`test_so_em_uso_preserva_raiz_com_uso_proprio_ou_de_filha` fixa exatamente o cenário relatado. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:314-335`)

Ele exige:

- Desmarcado — raiz e filha de outro posto aparecem atenuadas. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:324-332`)
- Marcado — desaparecem os tipos sem uso no recorte, preservando raízes com uso próprio ou de uma filha. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:324-329`)

Outro teste exige igualdade das pessoas e contagens na página completa, no fragmento HTMX e no JSON. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:159-181`)

### 5. Correção e RED

Uma exigência de ocultar tipos de outros postos mesmo com o toggle desmarcado demandaria revisão do contrato e da expectativa expressa no teste existente. (`app/docs/PROMPTS.md:1524`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:324-332`)

O resultado da execução dos testes e o comportamento efetivo em produção permanecem [nao verificado]. [nao verificado]

_4278 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
