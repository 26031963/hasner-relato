# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 23:41** · publicado em **13/12/2026 23:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 23:41 · sessao 00b998b0de0f · FILA-LIVRE · leitura · origem=Code

RESUMO: achado 4 | proximo: corrigir o filtro da sonda J2 e medir as divergencias de reabertura e validacao | onde: app/chamados/services/materializacao.py:603

Os quatro achados do resumo são quatro recortes interrompidos pelo mesmo diagnóstico. Pela entrada de obra, o número que vale é o de colaboradores e dias atingidos pelo comportamento descrito. Abaixo de 10 colaboradores, sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. Aviso ou validação na origem encerram o item quando resolvem o caso. `CLAUDE.md:233–238`

## 1. Decisão por item

**HJ-093 — obra já registrada para o pagamento da justificativa. Caso nominal da pergunta para admin e DP.** A J2 encontrou 181 colaboradores em 405 dias-colaborador com justificativa aprovada, 135 colaboradores com alguma divergência em 277 dias e três colaboradores com resposta pendente. O rótulo `caso` reúne sinais diferentes. Só em outubro, na empresa 2, **24 dias de 22 colaboradores** combinam dispensa por justificativa na ata, realizado zero e abono divergente. Os dois dias com desconto coexistente formam outra contagem. A saída não registrou falta do motor ou perda de DSR atribuível pelo predicado da sonda. O recorte não exige `esqueci_saida`, saída informada vazia ou vínculo com a batida de entrada. A frota exata da sequência da JUST 3331 é [nao verificado]. A pergunta #50873 tem outro desfecho: resposta sem veredito segue viva para decisão humana, e `isento_ponto` é cadastro do DP. `x_saida_j2.txt` (`HJ-093`), `x_sonda_j2.py` (`hj093`), `app/docs/BACKLOG.md:808`, `app/escala/services/leitor_celula.py:127`, `app/chamados/juizes.py:1654`

A menor forma da obra é completar o corte existente nos leitores de `app/ponto/services/dia_pago.py:399`, `app/ponto/services/fechamento.py:1301` e na porta de HE de `app/ponto/services/he_pendente_lavrado.py:58`, com o motor e o espelho consumindo a mesma conta. **Vermelho:** `esqueci_saida` aprovada sem saída informada, previsto 480 e realizado zero, deve abonar 480 sem fabricar batida, falta ou perda de DSR. Controle com realizado 300 deve abonar 180. **Mutante:** voltar a abonar somente quando `tipo_dia == 'ausencia'`, ou pagar o previsto inteiro mesmo com 300 minutos realizados. O corte exige zero falta ou DSR a mais e exportada intacta. **Dinheiro:** abono e HE são candidatos a mudar a conta. Valor errado no TXT ou holerite já entregue, por pessoa, é [nao verificado]. `app/docs/CORTES.md:574`, `app/ponto/services/dia_pago.py:421–435`, `app/ponto/services/justificativa.py:173–175`, `app/folha/export.py:743–764`

**API-RETIDOS-ROTULO — saída simples na API.** São **140 colaboradores distintos de 704**, em 166 ocorrências colaborador–competência, sem unidade diária. Aqui a sonda marca o defeito exato ao vivo: `fora` no classificador e `modulo_proprio` no retrato. Os snapshots são outra evidência, agregada. Em outubro, na empresa 2, há 59 ressalvas no snapshot contra 61 ao vivo e 11 `retidos` a mais no snapshot. Isso não identifica as pessoas do snapshot nem mede pagamento. Usar a separação que o retrato já faz, nos três retornos da API: empresa ao vivo, empresa por snapshot e frota. **Dinheiro:** a classificação que gera o TXT vem antes do rótulo JSON. O erro de rótulo não muda o valor nem a inclusão no TXT. `x_saida_j2.txt` (`API-RETIDOS-ROTULO`), `x_sonda_j2.py` (`api_retidos`), `app/api/views_mensageria.py:215–238`, `app/api/views_mensageria.py:257–302`, `app/folha/retrato_folha.py:124–130`

**BACKFILL-ATO-DO-DIA-REABRIR — medir antes de abrir obra.** O desacordo estrutural existe. A tarefa forma `_pendentes_app` no instante da carga. A prévia do backfill e a execução da reabertura omitem `agora`, e a prévia põe até uma recusa em `pids['reabrir_credor']`. O recorte pretendia contar resposta que muda quando se fixa o relógio, oferta acionável no app coexistindo com `reabriria` e recusa listada como ato. A terceira classe, sozinha, é divergência de plano, sem reabertura consumada. Colaboradores e dias de cada classe são [nao verificado]. **Dinheiro:** a reabertura relê a pergunta e a cascata e recusa competência entregue ou guardada conforme o modo. Mudança de dinheiro já exportado é [nao verificado]. `x_saida_j2.txt` (`perguntas_datadas`), `x_sonda_j2.py` (`backfill`), `app/chamados/services/tarefa_do_dia.py:667–685`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–100`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:213–219`, `app/chamados/services/disputa_emissao.py:1980–2027`

**RAIZ-DA-DISPUTA-FILA — decidir por letra.**

| Letra | Leitura e decisão | Dinheiro já exportado |
|---|---|---|
| **K9** | **13.024 dias de 501 colaboradores**, em outubro nas empresas 2 e 3, passaram em `_recusa_do_dia` e tinham holerite publicado. Isso mede o universo em que a declaração passa pela prévia. A cópia já aplica K9 à **relavra da célula**: `lancar_folga` perdeu o parâmetro `respeitar_k9` e delega à porta que pula a janela fechada. A declaração ainda pode gravar `FolgaDia`, informar a relavra barrada e fechar o fio. Para a declaração, cabe a saída simples na origem que já informa a recusa da relavra. O recorte não mediu foto gravada nem fio fechado. `x_saida_j2.txt` (`K9`), `x_sonda_j2.py` (`raiz_k9`), `app/escala/folgas.py:305–319`, `app/escala/folgas.py:353–361`, `app/ponto/portas/celula.py:244–247`, `app/ponto/portas/celula.py:332–336`, `app/ponto/services/declarar_dia.py:191–209` | Os positivos trazem `holerite`, sem o marcador `exportacao` do K6. Nenhuma diferença de valor foi medida. Efeito da foto ou do fecho do fio sobre dinheiro entregue é [nao verificado]. `app/folha/export.py:709–740` |
| **(a)** | **Já faz a recusa segura.** Arquivo antigo sem `gravada=True` só lista candidatas e não prova escrita na ida. O comando recusa a reversão dessas linhas. Quantos arquivos ou colaboradores existem nesse passivo é [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:525–548` | A reversão também veta os grupos que tocam competência exportada. Mudança de dinheiro por essa recusa não decorre do caminho lido. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:549–555` |
| **(b), (e)** | **Sem obra pelo recorte.** Quatro perguntas/dias com FK nula: três fora do alcance ou sem vida, uma sem célula, zero no ramo discriminante. A divergência de código existe: o evento exige o próprio marco aceso, e a costura no fio exige dia exato e vida em competência aberta, sem essa prova adicional de lâmpada. A FK nula é permitida. O recorte testa candidatas atuais, sem reproduzir a execução dos dois escritores ou reconstituir o passivo. `x_saida_j2.txt` (`b_e`), `x_sonda_j2.py` (`raiz_be`), `app/chamados/models.py:2931`, `app/chamados/rejuncao.py:131–153`, `app/chamados/services/fio.py:1235–1245` | A religação pode mudar o que o fio lê da célula. Valor entregue alterado é [nao verificado]. `app/chamados/services/fio.py:1089–1106`, `app/chamados/juizes.py:1055–1074` |
| **(c)** | **Saída simples de observação, se precisar do número.** O lote soma o retorno da rejunção geral e chama a rejunção por evento sem somar seu resultado. A costura já deixa trilha. A J2 não tem recorte para essa letra. Colaboradores e dias são [nao verificado]. `app/chamados/reconciliador.py:1669–1674`, `app/chamados/rejuncao.py:149–153`, `app/chamados/services/fio.py:1093–1106` | A lacuna é no contador. A gravação da costura acontece antes de qualquer contagem proposta. `app/chamados/rejuncao.py:151–153` |
| **(d)** | **Medir antes de abrir obra.** `validavel_no_fio` nasce de critérios de passivo, âncora e resposta. A porta de escrita lê ainda resposta vigente, espera declarado × gravado, confirmação e K6. A sonda interrompeu antes do resultado. Mesmo corrigida, ela confirma as recusas que de fato consulta e deixa as demais ofertas indeterminadas, inclusive a porta própria de aceite de folga. `x_saida_j2.txt` (`d`), `x_sonda_j2.py` (`raiz_d`), `app/chamados/services/tarefa_do_dia.py:457–482`, `app/chamados/services/validacao.py:776–812` | O `Validar` comum consulta K6 antes do carimbo. O aceite de folga tem porta própria. Valor exportado alterado é [nao verificado]. `app/chamados/services/validacao.py:801–812` |

Os **501** da união de RAIZ vêm inteiramente do cruzamento K9. O **668** é o universo dos recortes publicados, com `(d)` faltando. Nenhum dos dois é um total de colaboradores afetados pela linha inteira do BACKLOG. `x_saida_j2.txt` (`RAIZ-DA-DISPUTA-FILA`), `x_sonda_j2.py` (`raiz_k9`, `rodar`), `app/docs/BACKLOG.md:858`

**VINCULO-DE-UM-DIA — lista ao DP.** Há **30 vínculos de um dia em 26 colaboradores**. Quinze colaboradores, em 15 unidades, têm lacuna, sobreposição ou candidato sem eleição em pelo menos um dia de D−1, D ou D+1. Só três das unidades marcadas têm problema no próprio D, duas com sobreposição e uma com candidato sem eleito. A sonda guarda D como unidade. Ela não soma os dias vizinhos afetados nem mostra que alguma lacuna seja indevida. A vigência é inclusiva e o modelo admite início igual ao fim. **Dinheiro:** um vínculo eleito diferente pode mudar a escala que alimenta o fechamento. O recorte não compara o previsto nem o valor entregue. Casos com dinheiro exportado alterado são [nao verificado]. `x_saida_j2.txt` (`VINCULO-DE-UM-DIA`), `x_sonda_j2.py` (`vinculo_unitario`), `app/docs/BACKLOG.md:870`, `app/escala/alimentacao.py:213–224`, `app/escala/models.py:1178–1179`, `app/ponto/services/fechamento.py:852–868`

**E3-RESTO-I3a — saída simples no texto do comando.** `medir` lê empresas ativas, inclusive diagnóstico, e o recorte da UI exclui diagnóstico. A sonda mediria presença fora do recorte visível ou em operação, distinguindo alvo de alvo sem canal. Colaboradores e dias são [nao verificado]. Para declarar “empresas ativas, inclusive diagnóstico”, o código já decide. Igualar escopos depende do corte registrado. **Dinheiro:** o universo é de um contador de diagnóstico. Sua saída não decide o TXT. `x_sonda_j2.py` (`e3a`), `app/docs/BACKLOG.md:772`, `app/chamados/services/furo_sem_canal.py:59–89`, `app/colaboradores/queries.py:78–87`, `app/chamados/management/commands/lavrar_furo_sem_canal.py:30–43`

**E3-RESTO-I3b — declarar a unidade nas saídas.** O Vigia conta colaborador-dia que segura folha, a Folha exibe datas por colaborador retido e o furo conta células com veredito que cobra. A sonda pretendia cruzar presença por `(colaborador, dia)` em quatro fontes. Uma diferença ali provaria diferença de conjuntos, além da diferença de unidade, e não provaria retenção indevida. Contagens são [nao verificado]. O código já decide a saída de texto. **Dinheiro:** declarar a unidade não altera `classificar_export`. Retenção ou dinheiro errado atribuível a esse contraste é [nao verificado]. `x_sonda_j2.py` (`e3b`), `app/docs/BACKLOG.md:773`, `app/chamados/services/vigia_fio.py:572–591`, `app/folha/fora_da_folha.py:129–169`, `app/chamados/services/furo_sem_canal.py:82–112`

**HJ-091-REJEITADA-SOBREVIVE-A-JANELA — aviso ao DP na edição de férias.** A sonda viu **18 colaboradores em 20 dias**, zero sequências completas comprovadas e 18 colaboradores indeterminados. Três dias de um colaborador ainda têm a rejeitada com FK própria. A prova exigia edições de ida e volta, rejeição da linha anterior, desaparecimento daquela linha e nascimento de outra aprovada com a mesma FK. Anomalia de espelho ou rejeição atual sozinha não satisfaz essa prova. O código confirma o caminho possível: dentro da janela o espelho respeita a rejeitada existente, ao sair a exclusão remove pela FK sem filtro de status, e ao voltar o dia pode nascer aprovado se passar pelo veto. O aviso pode dizer isso na edição. Preservar a rejeição após a saída da janela depende do corte já apontado no BACKLOG. **Dinheiro:** a ausência aprovada alimenta o fechamento e a exclusão aciona a projeção. A sequência em competência já exportada e seu valor são [nao verificado]. `x_saida_j2.txt` (`HJ-091-REJEITADA-SOBREVIVE-A-JANELA`), `x_sonda_j2.py` (`provas_hj091`, `hj091`), `app/docs/BACKLOG.md:742`, `app/ferias/services.py:738–746`, `app/ponto/services/ausencia.py:1384–1403`, `app/ponto/services/ausencia.py:1451–1464`

**FRAC5-FILA — aviso e lista ao DP pelo juiz atual.** São **40 colaboradores em 854 dias de agendamento**, com zero ocorrências dos predicados medidos: mínimo de cinco, `caput`, `par1` ou duração incoerente. A sonda lê o estado atual dos agendamentos que espelham e as frações irmãs dos períodos alcançados. Ela não reconstitui remarcações, cancelamentos, versões históricas ou escritores que foram acionados. O código confirma as diferenças de porta: `clean` verifica o agregado e a duração, `save` não chama `clean`, o histórico valida duração e saldo antes de salvar, a remarcação vai pelo saldo e pela troca de janela, e cancelar pode retirar a única fração de 14. Os dois leitores consultam as irmãs separadamente. **Dinheiro:** datas e cancelamento podem mudar as ausências que o motor lê. Erro em competência já exportada é [nao verificado]. `x_saida_j2.txt` (`FRAC5-FILA`), `x_sonda_j2.py` (`frac5`), `app/docs/BACKLOG.md:797`, `app/ferias/models.py:264–273`, `app/ferias/models.py:357–394`, `app/ferias/models.py:444–449`, `app/ferias/services.py:540–558`, `app/ferias/services.py:661–674`, `app/ferias/services.py:729–746`, `app/ferias/situacao.py:115–122`

## 2. Os quatro erros na linha 606

`_tipo_pelo_marco` leu um tipo E/S nos marcos faltantes do chamado-destino e o tipo oposto na lâmpada da ata mais próxima da hora respondida. A linha 606 **registra** uma `Exception` construída como diagnóstico. O registrador normal incrementa o contador e escreve no log. A função então devolve o tipo do marco cobrado e o sinal de divergência. Para metade de intervalo, o derivador usa esse sinal para devolver a resposta à correção. Esse diagnóstico tem caminho real de leitura e de materialização na cópia. Quem produziu a discordância de dados e se ela ocorreu em produção são [nao verificado]. `app/chamados/services/materializacao.py:575–611`, `app/chamados/services/materializacao.py:741–776`, `app/core/observ.py:73–82`

A interrupção dos quatro recortes veio do `patch` da J2, que levanta `FalhaDeLeitura` a cada chamada do registrador. A mensagem fornecida é a dessa substituição. Um erro de SQL passaria pelo tratamento distinto de `sql_de_leitura`. A correção abaixo mantém o modo somente leitura e a parada para as demais falhas. `x_sonda_j2.py` (`sql_de_leitura`, `falha_engolida`, `rodar`), `x_saida_j2.txt` (`perguntas_datadas`, `d`, `alvo_do_medidor_por_escopo`, `dias_no_escopo_comum`), `app/chamados/services/materializacao.py:603–611`

```python
def falha_engolida(logger, operacao, exc, **_contexto):
    if (logger, operacao) == ("chamados.materializacao", "tipo_marco_divergente"):
        return
    raise FalhaDeLeitura("O leitor registrou uma falha interna.") from exc
```

Dos três itens, **BACKFILL e RAIZ(d) ainda precisam da medida** para decidir entrada de obra. **E3-I3a/I3b** já têm saída simples decidida pelo código. Só precisam repetir a leitura se o objetivo for publicar o tamanho das diferenças de escopo ou de conjuntos. `CLAUDE.md:233–238`, `app/docs/BACKLOG.md:772–773`, `app/docs/BACKLOG.md:786`, `app/docs/BACKLOG.md:858`

## 3. C6-TETO-MARCO-PENDENTE

**A guarda do carimbo automático já existe para o caso descrito. A oferta no app é observável por outro caminho.** O cartório grava `acesa=None, pendente=True`. O C6 trata o veredito que não acusa como provisório enquanto houver pendência na ata e o marco cobrado não estiver comprovadamente aceso. Sem carimbo, a pergunta pode seguir viva. Para as pontas de entrada e saída, a leitura preserva `None`. O leitor booleano das pausas agrega por `all(bool(...))`, mas nesse degrau o C6 só encerra pelo marco se o resultado for `True`. `app/ponto/services/cartorio.py:970–983`, `app/chamados/juizes.py:1071–1107`, `app/chamados/juizes.py:1689–1714`

- **App e tarefa.** O app usa C6 e põe a viva sem resposta de disputa aberta em `pendentes`, sem consultar o teto nominal nessa partição. Na tarefa, a instância nominal em dia de trabalho para em `lampada_nao_sabe` ou `nao_venceu`, antes de emitir ação para o marco. Portanto, uma oferta no app antes do teto é possível pelo código. Sua frequência é [nao verificado]. `app/chamados/services/pergunta_no_app.py:45–79`, `app/chamados/services/pergunta_no_app.py:106–118`, `app/chamados/services/tarefa_do_dia.py:303–327`
- **Escritores automáticos.** O consumidor da célula chama E2, que pula a pergunta viva e só depois chama `carimbar`. A porta volta a consultar C6 com o carimbo em memória. O gancho S143 de chamado resolvido também pula as vivas, inclusive no ramo sem credor. A via de órfã exige lâmpada acesa e fim do turno. O fecho de CSF barra a ata com marco pendente. Esses caminhos não sustentam o carimbo antecipado alegado para uma pergunta aberta cujo próprio marco segue pendente. `app/chamados/reconciliador.py:749–753`, `app/chamados/reconciliador.py:842–855`, `app/chamados/models.py:3764–3791`, `app/chamados/signals.py:114–121`, `app/chamados/services/disputa_emissao.py:2192–2219`, `app/chamados/services/disputa_emissao.py:2265–2282`, `app/chamados/reconciliador.py:1285–1301`, `app/ponto/supra_juiz.py:666–684`
- **Decisão humana.** Há escritor que pode encerrar uma pergunta ainda viva antes do teto: `Resolver dia` captura as abertas, exige motivo e registra `fechar_por_admin` com ato de silêncio. Isso é uma decisão explícita sobre o dia. Ocorrência na frota é [nao verificado]. **Dinheiro entregue:** C6 lê estado e os carimbos automáticos examinados não demonstram mudança de valor. Uma decisão humana pode ter efeitos próprios no dia. Valor exportado alterado neste recorte é [nao verificado]. `app/ponto/services/veredito_celula.py:369–383`, `app/ponto/services/veredito_celula.py:204–236`, `app/chamados/models.py:3604`

**Onde os 27 minutos foram gastos.** A saída só localiza o prazo em `medir(empresa 2, outubro)` inteiro. `colaboradores_lidos=0` significa que nenhuma medição voltou e foi consolidada, mesmo se consultas e cálculos internos já haviam ocorrido. A sonda seleciona perguntas de marco de toda a janela sem exigir que estejam abertas, que sejam noturnas ou que tenham o marco pendente. Depois carrega e lê grades mensais, cria até três cortes por pergunta mais o corte atual quando aplicável, e repete carga da tarefa e consulta do app por instante. `CargaDaTarefa` lê fatos e fio antes de publicar tarefa. A fração dos 1.620,39 segundos em cada etapa é [nao verificado]. `x_saida_c6.txt` (empresa 2, `10/2026`), `x_sonda_c6.py` (`medir`, `rodar`), `app/ponto/turnos.py:3313–3335`, `app/chamados/services/tarefa_do_dia.py:563–599`

**Decisão:** já faz a guarda do carimbo automático examinado, sem necessidade de censo para decidir esse ponto. Para quantificar a exposição restante no app, a medida é indispensável. A sonda abaixo mede o retrato atual dos turnos noturnos com o próprio marco pendente e ainda abaixo do teto. Chama o C6 real, a partição real do app e o seletor real de E2, sem acionar o escritor. O prazo interrompe a leitura em até 19 minutos e publica parciais por colaborador. Completar a frota nesse tempo e reconstituir atas substituídas no passado são [nao verificado]. `app/chamados/juizes.py:971`, `app/chamados/models.py:4085–4103`, `app/chamados/services/pergunta_no_app.py:106–118`, `app/chamados/reconciliador.py:798–849`, `app/ponto/turnos.py:3394–3407`

```python
import sys

sys.dont_write_bytecode = True

import signal
from itertools import groupby
from unittest.mock import patch

from django.db import DatabaseError, connection, connections, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import juizes
from chamados.models import PerguntaDisputa
from chamados.reconciliador import (
    perguntas_absolvidas_pela_celula,
    qs_perguntas_absolviveis,
)
from chamados.services.pergunta_no_app import particao_do_app
from chamados.services.tarefa_do_dia import _casar_teto, _pos_da_pergun

[truncado em 20000 de 25415 caracteres]

## 13/12 23:37 · sessao 8aa8cd089799 · O143 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir autoria, dry e leitura da C14 | onde: app/chamados/services/fabrica_da_celula.py:319

**Bloqueios da c2**

1. **Selo resolvido por decisão da sessão.** A lavra consta como chamadora da porta existente. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:27`
2. **C3 preservada.** A falha da C14 sobe depois de gravar a C3 de hoje e antes de criar pauta. Falta sinalizar o caso da lista vazia. `app/escala/management/commands/lavrar_previsto_cego.py:45` · `app/escala/services/cadastro_realidade.py:1062`
3. **Precedência removida no conflito entre donos do juiz.** Vínculo ainda ausente dá `CADASTRO`. Com vínculo corrigido e juiz respondendo `BATIDA`, a ação muda. A C14 isolada e o encontro com C13 escapam desse desempate. `app/escala/services/cadastro_realidade.py:1223` · `app/ponto/supra_juiz.py:217` · `app/ponto/management/commands/e6_oraculo.py:98`
4. **Filtro parcial.** Escritor e seletor chamam `autor_sistema('ti')`. A função pode devolver uma pessoa e o resultado pode mudar entre escrita e leitura. `app/chamados/services/fabrica_da_celula.py:319` · `app/chamados/services/fabrica_da_celula.py:386` · `app/pautas/services.py:89`

**BLOQUEIA**

- **G1, criado pela obra.** Entre as gravações ou após falha da C14, a lista mostra `C14 sem medida` se chegar ao resumo. Sem outras assinaturas, retorna antes e o HTML diz que o retrato ainda não foi lavrado, apesar da C3 de hoje. O PDF também fica indisponível. `app/escala/services/cadastro_realidade.py:1062` · `app/escala/services/cadastro_realidade.py:1180` · `app/templates/escala/cadastro_x_realidade.html:14` · `app/escala/views.py:540`
- **G2, criado pela obra.** Após corrigir o vínculo pela tela, uma C14 isolada segue oferecendo **Conferir vínculo** até nova lavra. Com C13, a C14 antiga ainda troca `BATIDA` por `CADASTRO` antes de pular a consulta ao juiz. `app/colaboradores/views.py:449` · `app/escala/services/cadastro_realidade.py:1124` · `app/escala/services/cadastro_realidade.py:1223`
- **G3, criado para o prefixo novo.** Se `sistema` estiver fora do TI e sem privilégio de superusuário, o primeiro superusuário ativo pode escrever pela tela uma pauta manual que conta e cala as duas entregas. Se esse autor perder o privilégio e o resolvedor passar a escolher outro, uma pauta automática anterior some da deduplicação. `app/pautas/services.py:89` · `app/pautas/views.py:76` · `app/core/views_usuarios.py:82` · `app/chamados/services/fabrica_da_celula.py:334`
- **Dry com escrita, criado pela obra.** Com candidato nominal e sem usuário `sistema`, a prévia executa `get_or_create`. Na main, a prévia só media e imprimia. O contador do vigia também alcança essa escrita. O HTML/PDF do Cadastro e a aba DP usam outros leitores. `app/escala/management/commands/lavrar_previsto_cego.py:84` · `app/core/utils.py:18` · `x_diff.txt:1` · `app/chamados/management/commands/vigiar_fio_morto.py:205` · `app/escala/views.py:539` · `app/pautas/views.py:33`

**FILA**

- **Guarda por carimbo, criada pela obra.** Com carimbos distintos, a primeira lavra cede e não pauta. Com carimbos iguais, reproduzi em memória a sobrescrita do detalhe, inclusive a divergência com o numerador da outra lavra, e a expedição. Ocorrência em produção [nao verificado]. O teste só cobre diferença de um segundo. `app/escala/management/commands/lavrar_previsto_cego.py:45` · `app/escala/tests/test_o143_batida_sem_vinculo.py:401`
- **Prova RED incompleta na obra.** O recorte traz `volta rc=0`, candidata verde e os mutantes c3/c4 com sintomas esperados. `noturno` e `retratada` mostram primeiro contagem de consultas. `lista` e `snapshot` mostram `KeyError`. A morte de cada mutante pela asserção-alvo fica [nao verificado]. K2 devolveu as duas asserções ao teste da pauta, que perdeu a checagem explícita de `data_ref=HOJE`. Rodei os seis E4, cujo dublê ignora o `Q`. `x_red.txt:1` · `x_red.txt:5` · `x_red.txt:26` · `x_red.txt:31` · `app/escala/tests/test_o143_batida_sem_vinculo.py:365` · `app/chamados/tests/test_e4_c20.py:56`

`medir(..., incluir_batida_sem_vinculo=False)` só omite a chave nova, com os mesmos campos e contas da C3 sob dados estáveis. Cadastro lê o nominal e `c14_sem_medida`. A mensageria omite o nominal. Ambos leem `medido_em`, que agora marca a última escrita do snapshot. A ordem segue `data_ref` e depois `calculado_em`. `app/escala/services/previsto_cego.py:255` · `app/escala/services/previsto_cego.py:277` · `app/escala/services/previsto_cego.py:286` · `app/escala/services/cadastro_realidade.py:719` · `app/api/views_mensageria.py:647`

O vigia usa o dono publicado pela lista para a mesa do admin. O encaminhamento à Pauta DP em `dias_da_pauta_dp` é o do C13. O seletor por prefixo lê vivas e histórico para deduplicar, enquanto o contador conta só vivas por colaborador e a aba DP lista por destinatário. Suíte integral e efeitos em produção [nao verificado]. `app/chamados/services/vigia_fio.py:197` · `app/escala/services/cadastro_realidade.py:1291` · `app/chamados/services/fabrica_da_celula.py:334` · `app/chamados/services/fabrica_da_celula.py:352` · `app/pautas/services.py:327`

## 13/12 23:34 · sessao f76347318d84 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: pedir aval para valorar a HE da Pauta da 09 antes do DSR | onde: app/ponto/motor_calculo_v2.py:2158–2169

**1. O que os avais deixam na fatia 1.** O 1945 reduz o alcance da regra em produção. Os oito casos de 08 a 10 ficam na regra da competência e vão ao DP como aviso. O 2005 mantém esse corte, restringe o desenho aos leitores do `Motor12x36ComEscala` no ciclo `12x36` desde a competência 11 e manda a lei de 23/11 e o C9 do Partido e do Comercial para a fatia 2. A Pauta da 09 continua devida pelo 1530 e consta expressamente na decisão 4 da volta 4. O horizonte da regra em produção e a simulação em memória da 09 são obrigações distintas. `x_aval_1945.txt:1–4` · `x_aval_2005.txt:1` · `x_aval_1530.txt:1` · `x_brief_v6_4.md:27` · `app/docs/LEIS.md:147`

A Pauta deve trazer, por colaborador e rubrica, **gravado → devido pela regra da 09 → devido com HE por jornada sobre os mesmos pares, dias e decisões**. A primeira diferença registra a divergência que já existia. A segunda isola o efeito da cura. Sem resposta, sai uma linha com motivo e os demais seguem. A prova exige repetição sem duplicata e mensal e `DiaPago` idênticos antes e depois. O PRONTO da fatia inclui v6 conferido com os 19 itens classificados, RED por motor nas seções 4d e 5, inteira verde e certificação pelo Code/opus. A medida por colaborador e rubrica na 09 e a de HE, noturno e banco na 11 e 12 são entregas de impacto. As decisões 1, 2, 3 e 5 foram declaradas entregues. A certificação e a execução integrada continuam [nao verificado]. `x_aval_1505.txt:1` · `x_aval_1945.txt:4–5` · `x_brief_v6_4.md:24–28` · `x_entrega_v6_4.md:3,25,31` · `app/docs/LEIS.md:138,159`

**2. O que cabe sem tocar o motor.** O comando pode ler o gravado por `valores_do_gravado` e obter o devido histórico por `recalcular_fechamento_mes(..., somente_leitura=True, calcular_devido=True)`, sem pedir lavra de `DiaPago`. A fábrica continua resolvendo a versão da própria competência. Isso entrega o aviso de dois lados pela autoridade existente, sem criar uma segunda fórmula de HE. `app/ponto/portas/regen_exportada.py:77–84` · `app/ponto/services/fechamento.py:663–687,756,802–815,971–988` · `app/core/regua_cct.py:428–444`

Para o terceiro lado, a função existente é `_apurar_he_por_jornada`. Reutilizá-la em memória preserva uma só fórmula. A chamada direta sobre par legado falha em `particao_do_par['autorizadas']`, pois o ramo histórico publica segmento e base, mas deixa a partição ausente. Forçar a versão 6 desde a entrada muda o pareamento. Chamar a função depois de `calcular_mes` deixa o DSR semanal com a HE anterior. A cópia não mostra uma porta existente que entregue os três lados com as mesmas entradas e todos os reflexos. Completar essa saída com fórmulas no comando criaria um segundo cálculo, vedado pela L-002 e pela L-003. `app/ponto/motor_calculo_v2.py:1049–1066,2158–2175,3097–3112,3175–3199,3327–3383` · `x_entrega_v6_4.md:25` · `app/docs/LEIS.md:60–61`

**3. Menor mudança a pedir.** Autorizar `app/ponto/motor_calculo_v2.py:2158–2175` a receber os insumos históricos para a valoração e `:3097–3112` a chamá-la em modo explícito de simulação, depois de fixar os pares e antes do DSR. Reusar a base, a pausa e a decisão da passagem histórica. Se faltar prova da partição que a HE precisa, devolver ausência com motivo. Tratar toda partição ausente como `autorizadas=()` pode inventar uma resposta. A entrada mensal é de `MotorBase`. Partido e Comercial passam pelo `super()`, e Plantão e Intermitente compartilham `Motor12x36.calcular_periodo`. A simulação precisa ficar cercada por classe exata, ciclo e chamada em memória da Pauta. O `!` geral vale no escopo da obra, e o 1530 autoriza a finalidade da medida. Nenhum dos avais fornecidos libera literalmente esse ponto histórico além da âncora da volta 4. `app/ponto/motor_calculo_v2.py:899–905,1213–1252,2158–2175,2705–2717,3097–3112,3203–3208,4115–4118,4152–4161` · `app/docs/PROMPTS.md:3700,3840–3841` · `x_brief_v6_4.md:32` · `app/docs/LEIS.md:62`

De 08 a 10, o delta da PAR no cálculo oficial deve ser zero. Na 09, só o terceiro lado pode mostrar o efeito da HE por jornada. Na 11 e 12, o caminho elegível pode mudar HE50/100, suas parcelas noturnas, reflexo no DSR e contribuição por par ao banco. Essa contribuição é um campo distinto do saldo mensal gravado. No dado raspado, se os dois pares de `col570` da 09 compuserem uma jornada com a base e o limite exibidos, o exemplo passa de **0/0 para 120/590,5384 min de HE50/100**. Os valores mensais dos três lados e os deltas efetivos de 11 e 12 estão [nao verificado]. `app/ponto/services/cartorio.py:162–167,304–321` · `app/ponto/motor_calculo_v2.py:2158–2175,3106–3111,3182–3199` · `app/ponto/services/fechamento.py:1393–1396` · `x_gabarito_e_limites_do_motor.md:17,28,32–39`

**4. O comando atual induz o DP a erro na 09.** O texto promete “cálculo de hoje”, mas a chamada sem `calcular_devido=True` lê o próprio mensal gravado para a empresa guardada. A comparação pode sair como `sem_movimento` e deixar de gerar a Pauta sem ter apurado o devido. O defeito é anterior à PAR. A guarda da 09 é de 23/10, o comando foi registrado em 06/11 e o primeiro aval da PAR é de 23/11. Emissão efetiva desse resultado ao DP na 09 [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:54–63,121–132,160–166,222–227` · `app/ponto/services/fechamento.py:39–45,802–815` · `app/docs/LEIS.md:188` · `app/docs/PROMPTS.md:2817`

**5. Decisão.** A Pauta da 09 **segura o pouso da fatia 1** por entrega obrigatória pendente. A EMENDA-V3-1212-2015 manda bloquear nesse caso. A lista do DP recebe os oito casos históricos e as ausências com motivo. Mover a própria Pauta para outra fatia exige corte explícito do Ronald. `CLAUDE.md:157–170` · `app/docs/LEIS.md:62,124,159` · `x_aval_1945.txt:2–4` · `x_brief_v6_4.md:27`

A conferência foi estática. As janelas iniciais de 142, 150 e 129 linhas excederam o limite de leitura pedido. Ancestralidade Git e execução da suíte [nao verificado]. [nao verificado]

**Ronald, qual corte você dá para a Pauta da 09?** `x_brief_v6_4.md:27,32`  
**A — Recomendada.** Liberar `app/ponto/motor_calculo_v2.py:2158–2175,3097–3112` só para a simulação. Custo: nova volta com RED, mutantes, medição e conferência antes do pouso. `x_aval_1530.txt:1` · `x_brief_v6_4.md:27`  
**B.** Autorizar aviso de dois lados na fatia 1 e mover a simulação para fatia própria. Custo: o DP recebe o aviso agora e fica sem o delta isolado da cura até a entrega seguinte. `app/docs/LEIS.md:62` · `CLAUDE.md:162–170`

## 13/12 23:34 · sessao 712ff945c037 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte com Postgres e conferir o encaixe de `sem_ata` antes do pouso | onde: app/folha/causas.py:102

**Cura.** Em janela com parcial, a contagem nominal continua sendo um furo por dia. Cada uma das três frases usa a mesma seleção de dias furados. Realizado positivo, batida casada, órfã ou pendência lavrada retiram da frase apenas o dia que traz o sinal. No cenário noturno, a ata com **240 minutos**, E apagada e S desconhecida dá **1/1, `indeterminado`**, com o realizado na evidência. Na janela mista, o dia comum sem sinal sustenta sozinho **“1 de 2 dia(s) previsto(s) sem batida”**. `app/folha/causas.py:53–83,113–120,171–181` · `app/folha/tests/test_causas.py:312–350,478–523`

**RED e guardas.** Em memória, passaram **33 testes** e as asserções de **11 casos** com persistência simulada. O RED contra a base deu **9 falhas de asserção**, sem erros. Os quatro mutantes abaixo falharam por asserção. Reexecutei as guardas de lâmpada antiga, pendência antes e no teto inclusivo, órfã, casada, dispensa, CADASTRO, integral, isenção e ata agregada. Comparei também **50.000 janelas sem parcial** com a base, com igualdade do JSON. `app/folha/tests/test_causas.py:95–194,215–397,478–630,719–744` · `app/escala/tests/test_t41_leitor_celula.py:279` · `app/folha/causas.py:50–83`

**Porta noturna.** Rodei o pareador, a montagem da grade, a produção da ata e a leitura em memória. A prova de zero batidas casadas usa o juiz que exige hora. O agregado `n_casadas` conta a S desconhecida por ela não estar `missing`. O teste com banco chama `julgar_celula` e recarrega a ata. A consulta da célula, a gravação real e a suíte em Postgres estão **[nao verificado]**. `app/ponto/supra_juiz.py:104–111` · `app/escala/services/leitor_celula.py:141–167` · `app/folha/tests/test_causas.py:472–523` · `app/ponto/services/cartorio.py:2418,2178–2214`

**Encaixe com `sem_ata`.** Em memória, o encaixe literal da guarda da raia `a73c61dd4` produziu a evidência correta de realizado sem apuração em janela sem parcial. Em janela mista com **2/0**, o retorno anterior de `zero_realizado_parcial` ainda registrou **“zero minuto realizado”**. Esse é o ponto a resolver no encaixe antes do pouso. A integração das raias e a certificação pelo Code e pelo Opus estão **[nao verificado]**. `app/folha/causas.py:102–106,152–169` · `app/folha/causas.py:86–94` na raia `a73c61dd4`

**ESMERIL.** O traço de `sem_furo` na lista e no lote continua como item de fila. O teste confere o JSON completo **1/0**, com **0 dispensadas / 1 pendente**, e a precedência da régua sobre a fase. `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/fechamento.html:268` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/tests/test_causas.py:369–397`

**Mutantes anteriores.** Os patches que dependiam de `furos_parciais_sem_batida`, do `pendentes_no_dia` no filtro anterior ou da soma antiga de `furos_para_causa` perderam essas âncoras. Reexecutei variantes das guardas a partir das descrições fornecidas. A correspondência nominal e a aplicação dos **28 patches originais** estão **[nao verificado]**. `app/folha/causas.py:53–83` · `x_laudo_c4.md:17`

### Patches dos mutantes novos

**C5a.** Ignorar o realizado permite novamente adesão, falta e troca sem lastro. Foram seis falhas no recorte em memória. `app/folha/tests/test_causas.py:312–367`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -75,6 +75,4 @@
                 orfas_trabalho += orfa
                 pendentes_trabalho += pendencia
-        elif (d.get('minutos_realizados') or 0) > 0:
-            com_realizado += 1
         else:
             sem_batida.append(d)
```

**C5b.** Retirar a saída comum de `sem_furo` apaga a casada e a pendência do JSON. `app/folha/tests/test_causas.py:394–397`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -167,5 +167,5 @@
                         evidencia='%d dia(s) previsto(s) com celulas ok e zero minuto realizado'
                                   % n_prev)
-        return resultado(causa='sem_furo', evidencia='nenhuma celula missing')
+        return dict(base, causa='sem_furo', evidencia='nenhuma celula missing')
 
     # 4. furo real, sem veredito de escala
```

**C5c.** Fazer a régua perder para a fase só com zero furos derruba o caso **1/0** de `FASE_INVERTIDA`. `app/folha/tests/test_causas.py:389–393`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -138,5 +138,5 @@
     # 2. a REGUA manda quando ja tem veredito de escala
     cls = (regua or {}).get('classe')
-    if cls in DA_REGUA:
+    if cls in DA_REGUA and (n_furo or not any(d.get('sem_ancora') for d in parciais)):
         return resultado(causa=DA_REGUA[cls], evidencia=(regua or {}).get('evidencia') or cls)
 
```

**C5d.** Dispensar o filtro no dia comum derruba os quatro casos de janela mista, um para cada sinal. `app/folha/tests/test_causas.py:353–367`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -65,5 +65,6 @@
     sem_batida = []
     com_realizado = casadas_trabalho = orfas_trabalho = pendentes_trabalho = 0
-    for d in furos if parciais else ():
+    sem_batida.extend(furos_trabalho)
+    for d in furos_parciais:
         celulas = d.get('celulas') or []
         casada = bool(_celulas_com_hora(celulas))
```

## 13/12 23:28 · sessao 543be008b5eb · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: liberar a âncora da Pauta da 09 e executar o RED-CERTO no Code | onde: app/ponto/motor_calculo_v2.py:2169

Entreguei as decisões **1, 2, 3 e 5**. A **Pauta da 09** ficou pendente por depender de um ponto do motor fora da âncora autorizada. Os 16 arquivos alterados compilaram em memória e `git diff --check` passou. A suíte Django, Ruff, mypy e a certificação pelo Code e pelo opus ficam [nao verificado]. `app/manage.py:10` · `app/ponto/motor_calculo_v2.py:905,2169` · `app/folha/porta_export.py:1537`

### 1. Quatro provas da volta 3

O CNPJ saiu do prefixo excluído. Os três cenários protegidos exigem a mensagem do veto e preservam a foto. A competência aberta exige a gravação do retrato com o carimbo de uma rodada distinta. A prova da pausa entrega `_PapeisDaAta`, fixa as capturas por iteração e conserva os dois gabaritos. A fixture da sobra C11 expõe o leitor consumido pelo adaptador. `app/ponto/tests/test_par_pelo_turno_acervo.py:51,159,184` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:211` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:36` · `app/ponto/adaptador_motor.py:82`

**RED.** Os quatro casos C11 passaram com `_hoje` da fonte e o fuso injetado. Retirar o leitor da fixture reproduziu quatro erros de importação. Nessa rodada isolada, 31 dos 33 casos C11 passaram e os dois casos de HTML pararam na ausência de `django.template`. A matriz do retrato, a prova da pausa e o Ruff B023 ficam [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:637,741,751,868` · `app/ponto/tests/test_par_pelo_turno_acervo.py:159` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:211`

### 2. Versão da HE

Motor, pré-teste do fechamento e lista do teto leem a mesma decisão cumulativa. A tabela preserva o formato de pares versão–horizonte, com adesão explícita das versões exclusivas da HE. O motor continua exigindo a classe exata e o ciclo `12x36`. `app/ponto/services/cartorio.py:162,288,320` · `app/ponto/motor_calculo_v2.py:899` · `app/ponto/services/fechamento.py:1920` · `app/ponto/services/teto_na_lista.py:81`

**RED e contraprova.** Em memória, as versões HE 5, 6 e 7 deram falso, verdadeiro e verdadeiro no motor e no pré-teste. Cada igualdade derrubou a versão 7 no leitor alterado. Na lista do teto, a versão 7 publicou o par fechado e a igualdade deixou a lista vazia. Passaram 23 selos O219 isolados. A base deixou a versão 7 do cartório entrar na HE de setembro e outubro. A candidata preservou as respostas `None`, `1` e `4` para 08 a 10. O selo com `freezegun` e a prova integrada ficam [nao verificado]. `app/ponto/tests/test_o219_versao_da_regra.py:84,143,220` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:65,490`

### 3. Veto do acervo

O backfill devolve o motivo antes de alterar `furo_apurado` ou `lavrado_em`, e o comando publica a recusa. A retificação usa `RegenRecusada` antes da primeira escrita de célula. Esse é o sinal que o consumidor do passivo validado já converte em recusa com reversão do ato. Quando o chamador já tomou a trava do colaborador, a retificação verifica a ordem antes de tentar adquirir a trava da empresa. `app/ponto/services/dia_pago.py:725` · `app/ponto/management/commands/apurar_furo_da_exportada.py:131,172` · `app/ponto/portas/regen_exportada.py:268` · `app/chamados/services/passivo_validado.py:449,534`

**RED e contraprova.** Com uma linha nula na sonda, novembro foi recusado e outubro atualizou os dois campos. O mutante atualizou os dois em novembro. Na retificação, a candidata recusou e o mutante alcançou o escritor da primeira célula. Os testes Django cobram exportada, paga sem TXT e ambas, com competência aberta como controle do backfill. Persistência e concorrência pela porta real ficam [nao verificado]. O furo é consumido pelo espelho e pela testemunha da folha. `app/ponto/tests/test_par_pelo_turno_acervo.py:220,251` · `app/ponto/services/espelho.py:450` · `app/folha/porta_export.py:479`

### 4. Pauta da 09

O comando atual omite `calcular_devido=True`. Na competência guardada, esse ramo devolve o próprio gravado. Para completar os três lados, o ponto que precisa de aval é o **tratamento da partição histórica na valoração por jornada**, em `app/ponto/motor_calculo_v2.py:2158`, com a chamada antes do reflexo semanal. A apuração antiga conserva o segmento e a base, mas não publica `particao_do_par`. A chamada direta sobre um par legado reproduziu `TypeError` ao ler `['autorizadas']`. Forçar a versão 6 na apuração inteira também muda o despacho do pareamento. Calcular as faixas após a composição deixaria o reflexo semanal com a HE anterior. Deixei a Pauta sem alteração parcial. Seus REDs, mutantes, deduplicação e os valores dos três colaboradores da 09 ficam [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121,184` · `app/ponto/services/fechamento.py:802` · `app/ponto/motor_calculo_v2.py:1066,2169,3104,3182,3382` · `app/pautas/services.py:334`

### 5. Emissão do TXT

A testemunha registra a versão e os casos sem medida. POST, modelo e regerador consultam a mesma função. O POST consulta antes da aprovação, e o regerador consulta antes de `NOVO` também no ensaio. Nas entradas que registram o TXT, a consulta toma a trava do pedido vigente. A comparação usa o `DiaPago` e os formatadores Domínio para conferir as rubricas do candidato. A montagem do arquivo continua nas portas existentes. O download lê os bytes registrados. `app/folha/porta_export.py:537,844,1187,1460,1537` · `app/folha/views.py:228,240,567` · `app/folha/models.py:185` · `app/folha/management/commands/regerar_txt_dominio.py:102`

**RED e contraprova.** A sonda da função comum recusou lista ausente, lista não vazia, versão ausente e HE divergente. Os quatro mutantes correspondentes aceitaram. O registro válido da rubrica `0150` trouxe `125` centésimos, e a competência histórica passou pela saída legada. Os testes Django cobram a falta de medida ao lado de um apto, a recusa nas três entradas e a igualdade entre o registro `10` do ensaio, do POST e do modelo. Essas execuções ficam [nao verificado]. `app/folha/porta_export.py:1543,1554` · `app/folha/tests/test_porta_do_export.py:715,740,768`

### Mutantes independentes

Os blocos passaram por `git apply --check --unidiff-zero` a partir da raiz. As mortes observadas foram nas sondas descritas acima. A execução dos demais mutantes pelo Code fica [nao verificado].

**1. Repor o CNPJ excluído.** `app/ponto/tests/test_par_pelo_turno_acervo.py:51`

```diff
diff --git a/app/ponto/tests/test_par_pelo_turno_acervo.py b/app/ponto/tests/test_par_pelo_turno_acervo.py
--- a/app/ponto/tests/test_par_pelo_turno_acervo.py
+++ b/app/ponto/tests/test_par_pelo_turno_acervo.py
@@ -51 +51 @@
-                razao_social=f'PAR acervo {situacao}', cnpj=f'[cpf]{numero:03d}',
+                razao_social=f'PAR acervo {situacao}', cnpj=f'[cpf]{numero:03d}',
```

**1. Repor o `dict` na fixture da ata.** `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:213`

```diff
diff --git a/app/ponto/tests/test_par_pelo_turno_v6_volta2.py b/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
--- a/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
+++ b/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
@@ -213 +212,0 @@
-        from ponto.turnos import _PapeisDaAta
@@ -221,3 +220,2 @@
-                papeis = _PapeisDaAta()
-                papeis.update((b.timestamp.replace(tzinfo=None), papel)
-                              for b, papel in zip(lote, ('E', 'Xi', 'Xi', 'S'), strict=True))
+                papeis = {b.timestamp.replace(tzinfo=None): papel
+                          for b, papel in zip(lote, ('E', 'Xi', 'Xi', 'S'), strict=True)}
```

**1. Recapturar as variáveis do laço.** `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:226`

```diff
diff --git a/app/ponto/tests/test_par_pelo_turno_v6_volta2.py b/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
--- a/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
+++ b/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
@@ -226 +226 @@
-                def observar(*args, transportadas=transportadas, entrada=lote[0].timestamp, **kwargs):
+                def observar(*args, **kwargs):
@@ -228 +228 @@
-                    transportadas.append(trio[2][entrada])
+                    transportadas.append(trio[2][lote[0].timestamp])
```

**1. Retirar o leitor do módulo falso C11.** `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:38`

```diff
diff --git a/app/ponto/tests/test_razao_sobra_c11_sem_banco.py b/app/ponto/tests/test_razao_sobra_c11_sem_banco.py
--- a/app/ponto/tests/test_razao_sobra_c11_sem_banco.py
+++ b/app/ponto/tests/test_razao_sobra_c11_sem_banco.py
@@ -38 +37,0 @@
-             pausas_batidas_do_turno=lambda _: (),
```

**2. Admitir na HE a versão de outro assunto.** `app/ponto/services/cartorio.py:313`

```diff
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -313 +313 @@
-            (v < VERSAO_HE_POR_JORNADA or v in VERSOES_EXCLUSIVAS_HE) if assunto == 'he'
+            True if assunto == 'he'
```

**2. Exigir igualdade no motor.** `app/ponto/motor_calculo_v2.py:905`

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -905 +905 @@
-            self.he_por_jornada = versao_he_por_jornada(versao_he)
+            self.he_por_jornada = versao_he_por_jornada(versao_he) and versao_he == 6
```

**2. Exigir igualdade no pré-teste.** `app/ponto/services/fechamento.py:1934`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1934 +1934 @@
-    if not versao_he_por_jornada(versao):
+    if not versao_he_por_jornada(versao) or versao != 6:
```

**2. Exigir igualdade na lista do teto.** `app/ponto/services/teto_na_lista.py:81`

```diff
diff --git a/app/ponto/services/teto_na_lista.py b/app/ponto/services/teto_na_lista.py
--- a/app/ponto/services/teto_na_lista.py
+++ b/app/ponto/services/teto_na_lista.py
@@ -81 +81 @@
-                    if versao_he_por_jornada(versao):
+                    if versao_he_por_jornada(versao) and versao == 6:
```

**3. Ignorar o veto no backfill do furo.** `app/ponto/services/dia_pago.py:733`

```diff
diff --git a/app/ponto/services/dia_pago.py b/app/ponto/services/dia_pago.py
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -733 +733 @@
-                if competencia_entregue_ou_paga(colab.empresa_id, mes, ano):
+                if competencia_entregue_ou_paga(colab.empresa_id, mes, ano) and False:
```

**3. Ignorar o veto na retificação.** `app/ponto/portas/regen_exportada.py:270`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -270 +270 @@
-        if (empresa
+        if (False and empresa
```

**5. Omitir `cadastro_zero` da testemunha.** `app/folha/porta_export.py:540`

```diff
diff --git a/app/folha/porta_export.py b/app/folha/porta_export.py
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -540,2 +539,0 @@
-        if versao_he is not None and it.get('motivo') == 'cadastro_zero':
-            sem_medida_he.append({'colab': it['colaborador_id'], 'motivo': it['detalhe']})
```

**5. Ler lista ausente como lista vazia.** `app/folha/porta_export.py:1556`

```diff
diff --git a/app/folha/porta_export.py b/app/folha/porta_export.py
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1556 +1556 @@
-    sem_medida = detalhe.get('sem_medida_he')
+    sem_medida = detalhe.get('sem_medida_he', [])
```

**5. Aceitar lista não vazia.** `app/folha/porta_export.py:1557`

```diff
diff --git a/app/folha/porta_export.py b/app/folha/porta_export.py
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1557 +1557 @@
-    if sem_medida != []:
+    if sem_medida is None:
```

**5. Presumir a versão quando ausente.** `app/folha/porta_export.py:1554`

```diff
diff --git a/app/folha/porta_export.py b/app/folha/porta_export.py
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1554 +1554 @@
-    if not versao_he_por_jornada(versao) or detalhe.get('versao_he') != versao:
+    if not versao_he_por_jornada(versao) or detalhe.get('versao_he', versao) != versao:
```

**5. Omitir a comparação com a lavra.** `app/folha/porta_export.py:1559`

```diff
diff --git a/app/folha/porta_export.py b/app/folha/porta_export.py
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1559 +1559 @@
-    return _conferir_valores_do_txt(empresa, mes, ano, conteudo)
+    return ''
```

**5. Pular a consulta no POST.** `app/folha/views.py:231`

```diff
diff --git a/app/folha/views.py b/app/folha/views.py
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -134 +133,0 @@
-    from folha.porta_export import conferir_emissao_he
@@ -231 +230 @@
-        recusa = conferir_emissao_he(empresa, mes, ano, conteudo, travar=True)
+        recusa = ''
```

**5. Pular a consulta no modelo.** `app/folha/models.py:186`

```diff
diff --git a/app/folha/models.py b/app/folha/models.py
--- a/app/folha/models.py
+++ b/app/folha/models.py
@@ -183 +182,0 @@
-        from folha.porta_export import conferir_emissao_he
@@ -186 +185 @@
-            recusa = conferir_emissao_he(empresa, mes, ano, conteudo, travar=True)
+            recusa = ''
```

**5. Pular a consulta no regerador.** `app/folha/management/commands/regerar_txt_dominio.py:102`

```diff
diff --git a/app/folha/management/commands/regerar_txt_dominio.py b/app/folha/management/commands/regerar_txt_dominio.py
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -50 +49,0 @@
-        from folha.porta_export import conferir_emissao_he
@@ -102 +101 @@
-                recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
+                recusa = ''
```

## 13/12 23:22 · sessao e08402ff5892 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: CONTINUAR com uma volta curta para corrigir a inferência de “sem batida” | onde: app/folha/causas.py:68

## 1. Realizado positivo, entrada apagada e saída desconhecida

**Há caminho de produção capaz de lavrar essa combinação.** A c4 reproduziu o resultado pelo produtor da ata e pelo leitor em memória. A composição abaixo mostra como a grade de produção pode fornecer os insumos. A execução ponta a ponta e a ocorrência na base real ficam [nao verificado]. `x_laudo_c4.md:5` · `app/escala/utils.py:1849–1895,2031–2049,2198–2218` · `app/ponto/services/cartorio.py:1365–1371,1604–1608`

- **Parcial e dispensa.** A grade escreve `tipo_dia='ausencia'`, `cobertura_parcial` e `periodo_parcial` para a ausência aprovada que cobre parte do dia. Com período declarado, dispensa a posição ainda `missing` cujo marco previsto cai dentro do período. O cartório leva a dispensa à lâmpada e copia os carimbos da parcial para a ata. `app/escala/utils.py:1309–1313,1341–1378` · `app/ponto/services/cartorio.py:623–627,744–748,801–806`
- **Realizado.** O juiz soma os trechos fechados dos turnos atribuídos ao dia, inclusive o trecho já fechado de um turno ainda aberto. A grade escreve zero quando recebe `sem_turno` e leva o número nos demais casos. O cartório copia esse número. **Pode haver minutos positivos sem par casado nas lâmpadas da mesma ata** porque o pareamento do turno e a atribuição às posições da régua são operações distintas. `app/ponto/turnos.py:592–605,690–754` · `app/escala/utils.py:2198–2218` · `app/ponto/services/cartorio.py:770–780`
- **Apagada, desconhecida e pendente.** `lampadas_do_dia` grava a E como `acesa=False` se sua chave está na régua e a posição está vazia ou `missing`. Para a S do DNA sem posição na régua, com realizado positivo e sem hora conhecida nas posições ou órfãs da linha, grava `acesa=None, luz=None`. `_ata_ate_o_teto` só acrescenta `pendente=True` a uma lâmpada **apagada** cujo marco ainda não venceu. A S já desconhecida passa intacta. O vencimento é inclusivo em `marco + 30 min`. `app/ponto/services/cartorio.py:658–714,744–748,945–955,970–983`
- **Gravação e leitura.** Em `apply_`, o cartório chama `lavrar_veredito` e `carimbar` persiste a ata. A grade mensal lê essa ata e projeta o realizado, o `missing` e os carimbos. Só projeta `pendente` quando a lâmpada o traz. `app/ponto/services/cartorio.py:2178–2214,2480–2485` · `app/ponto/portas/celula.py:1281–1289,1374–1395` · `app/folha/export.py:329–338` · `app/escala/services/leitor_celula.py:173–205,543–567`

**Cenário para o RED pela porta.** No último dia D da competência, o DNA congelado prevê **23h–07h30**, mas a régua dos templates tem E às **23h** e S às **06h**, sem S às **07h30**. D+1 prevê **03h–07h**, sem intervalo, e recebe as duas batidas nesses horários. A grade percorre as datas em ordem inversa e pode consumir as duas batidas na linha de D+1. O pareador pode fechar o mesmo par na véspera D, pois a entrada antecede o fim noturno e a saída cabe no envelope. D fica com **240 minutos**, sem hora casada ou órfã na linha. Uma parcial aprovada fora dos marcos conserva a E apagada. A S sem coluna sai desconhecida, sem `pendente`. O caso é derivado do código. Sua execução integral está [nao verificado]. `app/ponto/management/commands/gerar_celulas.py:73–103` · `app/escala/utils.py:258–296,1470–1497,1533–1546,1849–1895,1961–1983,2114–2119` · `app/ponto/turnos.py:223–238,292–331,1283–1290,1493–1499,3230–3234` · `app/escala/utils.py:1341–1378` · `app/ponto/services/cartorio.py:658–714`

## 2. Contrato e comparação com a main

A comparação usa a main reconstruída do diff fornecido. O hash Git da cópia e a versão implantada ficam [nao verificado]. Em cada linha, a mesma ata é o único dia candidato a previsto, sem isenção, órfã ou veredito da régua. `x_diff.txt:45` · `x_dossie.md:13–17` · `app/folha/causas.py:32–76,114–132`

| Achado | Main do diff | C4 e efeito para o DP |
|---|---|---|
| **1. Realizado positivo, E apagada, S desconhecida** | **0/0**, `sem_escala`. Omite a parcial. | **1/1**, `adesao_zero`, com **“nunca bateu”** na lista. A omissão já existia na main. A acusação é regressão da obra e pior para o DP porque contradiz a própria ata. O erro está reproduzido em memória e o caminho de lavra está identificado pelo código. **Bloqueia.** `x_diff.txt:45` · `x_laudo_c4.md:5` · `app/folha/causas.py:55–76,125–127` · `app/templates/ponto/_fech_linha.html:29–32` · `app/docs/LEIS.md:122` · `CLAUDE.md:162–167` |
| **2. E casada, realizado positivo, S pendente, fase declarada** | **0/0**, `sem_escala`, com tooltip genérico. | **1/0**, `sem_furo`, com **0 dispensadas / 1 pendente** no JSON. Lista e lote mostram traço. “Sem escala” é pior para o diagnóstico do DP porque contradiz a previsão lavrada. Acrescentando um dia comum completo, ambas mostram o mesmo traço de `sem_furo`, com **1/0** na main e **2/0** na c4. A condição do template é anterior à obra. **Fila, sem bloqueio.** `x_diff.txt:45` · `x_laudo_c4.md:6` · `app/folha/causas.py:92–112,137–151` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/fechamento.html:268` · `app/templates/ponto/_fech_lote.html:8` |

O **dossiê** contrata o diagnóstico mensal sobre a ata e descreve como a lista lê palavra e evidência. O brief limita a edição ao classificador e aos testes. A decisão 2 do brief c3 exige os fatos nos retornos aplicáveis do classificador, inclusive no JSON de `sem_furo`. O **BACKLOG** nomeia a divergência de `folha/causas.py` e pede medição do leitor. O tooltip de `sem_furo` fica fora desse aceite e segue para ESMERIL. `x_dossie.md:9,25` · `x_decisao_laco_c2.md`, brief c3, decisão 2 · `app/docs/BACKLOG.md:929` · `app/ponto/services/fechamento_lista.py:124–126` · `app/templates/ponto/_fech_linha.html:29–32` · `CLAUDE.md:162–170`

## 3. Forma menor

Conte pela lista de **dias com furo nominal** e filtre essa mesma lista uma vez para sustentar “sem batida”. Em janela com parcial, aplique o filtro a cada dia que entraria na frase, inclusive o dia comum. Uma guarda global seria mais curta, mas silenciaria um dia comum comprovadamente sem batida se outro previsto da janela tivesse minutos, batida ou pendência. O filtro por dia conserva a resposta útil da janela mista. `app/folha/causas.py:50–76,125–163` · `app/folha/tests/test_causas.py:302–310` · `app/ponto/supra_juiz.py:104–111`

```python
furos = [d for d in prev if d not in cadastro and _miss(d)]
sem_batida = [
    d for d in furos if not parciais or not (
        minutos_positivos(d) or _celulas_com_hora(d["celulas"])
        or d.get("orfas") or tem_carimbo_pendente(d)
    )
]
```

Os nomes do esboço representam leituras dos campos existentes. `len(furos)` dá a contagem nominal. Só `sem_batida` sustenta as frases de adesão, troca e falta. A régua mantém a precedência, a fase lavrada pode decidir em **1/0** e a evidência usa o mesmo `resultado`, inclusive em `sem_furo`. Assim o diagnóstico deixa de afirmar ausência de batida quando a ata traz sinal em contrário, conserva a pendência expressa e pode dizer **“marco apagado e realizado positivo lavrado”** sem atribuir uma batida à ponta desconhecida. `app/escala/services/leitor_celula.py:173–205,549–567` · `app/ponto/services/lastro.py:150–162` · `app/folha/causas.py:92–112,120–163` · `app/docs/LEIS.md:97,122`

**Só contar a parcial é insuficiente.** Trocar os contadores e conservar as frases pode produzir `sem_furo` com furo positivo ou “sem batida” em desacordo com a ata. Um subtotal factual deixaria o diagnóstico mensal por corrigir. A entrada da obra segue demonstrada no recorte relatado no dossiê, com **52 dias previstos omitidos**, **23 com furo nominal omitido** e **10 colaboradores distintos** com furo omitido na empresa 2 em novembro. A origem já publica os fatos, e o ajuste cabe no leitor. `x_dossie.md:5` · `app/folha/causas.py:41–76,137–163` · `app/escala/services/leitor_celula.py:543–567` · `app/docs/BACKLOG.md:929` · `CLAUDE.md:175–179,233–238`

## 4. Minutos, valores, retenção e exportada

**Com as mesmas entradas, o efeito do diff é zero em minutos, valores, retenção e linhas de TXT pelo código.** O fechamento deriva os minutos e a coluna mensal de previstos à parte. A retenção lê seus próprios motivos, o TXT seleciona os itens `entra` e monta rubricas, e o ranking usa `FuroDiario`. Depois de nova lavra, o Retrato pode mudar o tipo e o recorte de linhas já retidas por `furo_espelho`. `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:823–855,1093–1098,1448–1454` · `app/escala/services/furos_diarios.py:171–179` · `app/folha/retrato_folha.py:416–427,1171–1175,1254`

**Exportada.** O dossiê relata zero cruzamentos com TXT vigente no recorte da sonda. Escrita efetiva em exportada [nao verificado]. Fora da guarda, um recálculo futuro pode regravar o JSON inclusive em mensal aprovado e mudar o hash. A emissão de um novo TXT é outro ato. A causa isolada fica fora do comparador numérico que aciona o aviso automático da Pauta DP. Na guarda da cópia, **09/2026**, a porta genérica veta a empresa com TXT vigente e reconfirma sob trava. `x_dossie.md`, §§6 e 8 · `app/docs/LEIS.md:160–161` · `app/ponto/services/fechamento.py:39–53,613–624,1079–1111,1363–1415,1867–1879` · `app/ponto/portas/regen_exportada.py:56–90`

**DECIDIDO PELA LEI 7b, PARADA 3(c): CONTINUAR com uma volta curta | contestavel.** Resta uma regressão no leitor mensal. Uma seleção única dos furos que sustentam a frase resolve a classe com os fatos já lavrados. `CLAUDE.md:162–179,212–219` · `app/docs/LEIS.md:60,97,122`

## Brief da volta

**CENSO FECHADO**

Escritores

- app/ponto/management/commands/gerar_celulas.py:73 — congela o DNA do dia.
- app/ponto/turnos.py:690 — calcula o realizado dos turnos pareados.
- app/escala/utils.py:1341 — escreve parcial, período e dispensa na grade.
- app/escala/utils.py:1890 — guarda posições, órfãs e fase.
- app/escala/utils.py:2198 — escreve o realizado na grade.
- app/ponto/services/cartorio.py:630 — monta as lâmpadas.
- app/ponto/services/cartorio.py:763 — monta a ata com os fatos da grade.
- app/ponto/services/cartorio.py:970 — carimba a pendência no teto.
- app/ponto/services/cartorio.py:2178 — entrega a ata à porta.
- app/ponto/portas/celula.py:1281 — atribui `CelulaDia.ata`.
- app/ponto/portas/celula.py:1374 — persiste a lavra.
- app/folha/causas.py:28 — monta o JSON do diagnóstico.
- app/ponto/services/fechamento.py:1323 — atribui a causa mensal.
- app/ponto/services/fechamento.py:1363 — persiste o mensal aberto ou já gravado.
- app/folha/management/commands/lavrar_retrato_folha.py:77 — materializa o Retrato.

Leitores

- app/folha/export.py:329 — delimita a janela mensal.
- app/escala/services/leitor_celula.py:170 — projeta as lâmpadas e seus carimbos.
- app/escala/services/leitor_celula.py:543 — transporta realizado, órfãs, fase e parcial.
- app/ponto/services/lastro.py:150 — lê a pendência lavrada para conferência.
- app/chamados/juizes.py:494 — reconhece a parcial carimbada.
- app/ponto/supra_juiz.py:104 — lê a batida casada e exclui a isenção sintética.
- app/folha/causas.py:89 — lê previsão diária e aplica a régua recebida.
- app/ponto/services/fechamento_lista.py:126 — entrega o JSON à lista.
- app/templates/ponto/_fech_linha.html:29 — renderiza palavra, tooltip ou traço.
- app/templates/ponto/fechamento.html:268 — inclui a linha na lista inicial.
- app/templates/ponto/_fech_lote.html:8 — inclui a mesma linha no lote.
- app/folha/retrato_folha.py:1171 — lê a palavra gravada.
- app/ponto/portas/regen_exportada.py:56 — inclui o JSON no hash.

**DECISÕES**

1. Preserve isenção, `_preve`, integral fora, parcial carimbada dentro e um furo por dia com `missing`. `sem_periodo` soma previsto e vai à evidência de CADASTRO. Preserve a saída integral de janelas sem parcial e o tratamento de atas agregadas sem carimbo. `app/folha/causas.py:32–89` · `app/escala/services/leitor_celula.py:205–233,560–567` · `app/docs/CORTES.md:478`
2. Em janela com parcial, use uma seleção por dia para as três frases. Com furo nominal e sem dia que sustente a frase, use `indeterminado` com os fatos, salvo decisão da régua ou da fase lavrada. Preserve os fatos de marco apagado, casada, órfã, dispensa, pendência e CADASTRO na saída comum. Registre o realizado positivo já lavrado quando ele for o fato que impede a frase. `app/folha/causas.py:92–163` · `app/docs/LEIS.md:97,122`
3. Preserve a prioridade da régua reconhecida sobre a fase **inclusive em 1/0** e a evidência no JSON de `sem_furo`. Encaminhe o traço da lista e do lote para ESMERIL. `app/folha/causas.py:108–151` · `app/templates/ponto/_fech_linha.html:29–32` · `CLAUDE.md:168–170`

**RED e mutantes**

1. **Realizado positivo pela porta.** Monte o cenário noturno, julgue D passado, recarregue a ata e leia a grade. Afirme **240 minutos**, E apagada, S desconhecida, zero pendentes, zero casadas e órfãs em D, e **1/1, `indeterminado`**, com realizado positivo na evidência. Na janela mista, outro dia comum furado e sem sinal ainda sustenta a frase sozinho. Mate o mutante que ignora o realizado nos três caminhos de adesão, falta e troca. `app/ponto/services/cartorio.py:658–714,770–780,2397–2485` · `app/folha/causas.py:55–76,125–163`
2. **Dois sobreviventes da c4.** Com **1/0, `sem_furo`**, E casada, realizado positivo e S pendente, afirme o JSON completo com **0 dispensadas / 1 pendente**. Mate o mutante que retira os fatos de `sem_furo`. Com **1/0** e `sem_ancora` lavrado, afirme fase sem régua e vitória da régua reconhecida com os mesmos fatos quando fornecida. Mate o mutante que faz a régua perder só para fase com zero furos. `x_laudo_c4.md:17` · `app/folha/causas.py:92–112,120–151` · `app/folha/tests/test_causas.py:312–330`
3. **Guardas anteriores.** Reexecute lâmpada antiga desconhecida, só pendência com furo antes e no teto inclusivo, órfã no dia furado, casada com furo, dispensa, CADASTRO, integral, isenção e igualdade integral sem parcial. Mate os mutantes que inventam pendência pelo estado, só a mostram junto de dispensa ou com zero furos, ignoram casada ou órfã, escondem fase sem furo, restauram o filtro só por `trabalho` ou contam CADASTRO como furo de batida. `app/folha/tests/test_causas.py:95–194,215–330,412–489,601–627` · `app/escala/tests/test_t41_leitor_celula.py:279` · `app/docs/LEIS.md:99`

**Limites.** A futura edição fica em `app/folha/causas.py` e `app/folha/tests/test_causas.py`. Use a ata como fonte única, com os juízes e portas existentes. A volta fica no diagnóstico mensal, sem relavra histórica, escrita em exportada ou alteração de template, grade, ata, emissão, retenção, ranking ou TXT. Confira o encaixe com a guarda `sem_ata` de JUSTIFICATIVA-PAGA-O-PERIODO antes do pouso. Esta revisão foi somente leitura. RED novo, suíte em banco e integração com `sem_ata` [nao verificado]. `app/docs/GLOSSARIO.md:11–12` · `app/docs/BACKLOG.md:2527` · `app/docs/RELATO-ARQUIVO.md:45894` · `CLAUDE.md:171–178,189–192`

## 13/12 23:20 · sessao e08402ff5892 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: CONTINUAR com uma volta curta em folha/causas.py para corrigir a inferência de “sem batida” | onde: app/folha/causas.py:68

## 1. Realizado positivo com entrada apagada e saída desconhecida

**Há caminho de produção capaz de lavrar essa ata.** O laudo c4 reproduziu a combinação pelo produtor da ata e pelo leitor em memória. A leitura da cópia mostra como a grade de produção pode fornecer os insumos. A execução ponta a ponta e a ocorrência em produção ficam [nao verificado]. `x_laudo_c4.md:5` · `app/escala/utils.py:1849–1895,2031–2049,2198–2218` · `app/ponto/services/cartorio.py:1365–1371,1604–1608`

- **Parcial e período.** A grade marca `tipo_dia='ausencia'`, `cobertura_parcial` e `periodo_parcial` para a ausência aprovada que cobre parte do dia. Com período declarado, só dispensa a posição ainda `missing` cujo marco previsto cai dentro dele. `ata_do_dia` copia os carimbos da parcial. `app/escala/utils.py:1309–1313,1341–1378` · `app/ponto/turnos.py:2682–2699` · `app/ponto/services/cartorio.py:801–806`
- **Minutos.** `realizado_dos_turnos` soma os trechos fechados pelo pareador na data do turno, inclusive um trecho já fechado de turno ainda aberto. A grade escreve zero quando a autoridade devolve `sem_turno` e leva o número nos demais casos. O cartório copia esse número: **pode haver realizado positivo sem par casado nas lâmpadas da mesma ata**, pois o par do juiz e a atribuição nominal à régua são duas operações. `app/ponto/turnos.py:592–605,690–754` · `app/escala/utils.py:2198–2218` · `app/ponto/services/cartorio.py:770–780`
- **Entrada apagada, saída desconhecida e pendência.** `lampadas_do_dia` escreve `acesa=False` para a E presente na régua cuja posição está vazia ou `missing`. Para uma S do DNA sem posição na régua, sem hora real atribuível e com realizado positivo sem hora conhecida na linha, grava `acesa=None, luz=None`. Em outra operação, `_ata_ate_o_teto` acrescenta `pendente=True` somente a uma lâmpada **apagada** cujo marco ainda não venceu. O vencimento é inclusivo em `marco + 30 min`. A S já desconhecida passa intacta. `app/ponto/services/cartorio.py:658–714,744–748,945–955,970–983`
- **Persistência e leitura.** `julgar_celula` chama o julgamento do lote para uma célula. Com `apply_`, o cartório entrega a ata a `lavrar_veredito` e `carimbar` a persiste. O leitor mensal projeta `missing`, hora, minutos e carimbos da ata. Ele só publica `pendente` quando a lâmpada traz esse carimbo. `app/ponto/services/cartorio.py:2178–2214,2480–2485` · `app/ponto/portas/celula.py:1281–1289,1374–1395` · `app/folha/export.py:329–338` · `app/escala/services/leitor_celula.py:173–205,543–567`

**Cenário para provar pela porta.** Em D, o DNA noturno congelou **23h–07h30**, mas a régua dos templates ainda tem a E das **23h** e já usa **06h** como saída, sem coluna S às **07h30**. Em D+1, a previsão é **03h–07h**, sem intervalo, com essas duas batidas apuráveis. A grade percorre as datas em ordem inversa e pode consumir ambas em D+1. O pareador pode atribuir o par à véspera D porque a entrada cai antes do fim noturno e a saída cabe no envelope. Assim D recebe **240 minutos**, com a E apagada e sem hora ou órfã naquela linha. Uma parcial aprovada em D, fora dos marcos, preserva a E apagada. A S ausente da régua sai desconhecida, sem `pendente`. É um cenário derivado do código para o RED, com passagem integral [nao verificado]. `app/ponto/management/commands/gerar_celulas.py:73–103` · `app/escala/utils.py:258–296,1470–1497,1533–1546,1849–1895,1961–1983,2114–2119` · `app/ponto/turnos.py:223–238,292–331,1283–1290,1493–1499,3230–3234` · `app/escala/utils.py:1341–1378` · `app/ponto/services/cartorio.py:658–714`

## 2. Comparação com a main e contrato

A comparação usa o lado removido do diff fornecido. O hash Git da cópia e a versão implantada ficam [nao verificado]. Nas duas linhas abaixo, a mesma ata é o único dia candidato a previsto, sem isenção, órfã ou veredito da régua. `x_diff.txt:45` · `x_dossie.md:13–17` · `app/folha/causas.py:32–76,114–132`

| Achado | Main do diff | C4 e efeito para o DP |
|---|---|---|
| **1. Realizado positivo, E apagada, S desconhecida** | **0/0**, `sem_escala`. A parcial fica fora da previsão. | **1/1**, `adesao_zero`, com **“nunca bateu”** na lista. A omissão da main já era um defeito. A acusação é regressão da obra e pior para o DP, pois contradiz o realizado da própria ata. O erro do classificador está reproduzido em memória, há caminho de lavra pelo código e a execução completa segue [nao verificado]. **Bloqueia.** `x_diff.txt:45` · `x_laudo_c4.md:5` · `app/folha/causas.py:55–76,125–127` · `app/templates/ponto/_fech_linha.html:29–32` · `app/docs/LEIS.md:122` · `CLAUDE.md:162–167` |
| **2. E casada, realizado positivo, S pendente, fase declarada** | **0/0**, `sem_escala`, com tooltip genérico. | **1/0**, `sem_furo`, com **0 dispensadas / 1 pendente** no JSON. Lista e lote mostram traço sem tooltip. Para o diagnóstico do DP, “sem escala” é pior porque contradiz a previsão lavrada. Com um dia normal completo junto, a main dá **1/0** e a c4 **2/0**, ambas `sem_furo` e com o mesmo traço. A regra de exibição é anterior à obra. **Fila, sem bloqueio.** `x_diff.txt:45` · `x_laudo_c4.md:6` · `app/folha/causas.py:92–112,137–151` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/fechamento.html:268` · `app/templates/ponto/_fech_lote.html:8` |

O **dossiê**, §§1–2 e 6, contrata o diagnóstico mensal sobre a ata e descreve a lista como leitora da palavra e da evidência. O brief limita a edição a `causas.py` e seus testes. A decisão 2 do brief c3 exige que os fatos cheguem às saídas aplicáveis do classificador, o que inclui o JSON de `sem_furo`. O **BACKLOG** registra a divergência de `folha/causas.py` e a medição desse leitor. O tooltip de `sem_furo` fica fora desse aceite e segue para ESMERIL. `x_dossie.md:9,25` · `x_decisao_laco_c2.md`, brief c3, DECISÕES 2 · `app/docs/BACKLOG.md:929` · `app/ponto/services/fechamento_lista.py:124–126` · `app/templates/ponto/_fech_linha.html:29–32` · `CLAUDE.md:162–170`

## 3. Forma menor

Use a lista dos **dias com furo nominal** para contar e filtre essa mesma lista uma vez para saber quais dias sustentam “sem batida”. Nas janelas com parcial, faça a mesma pergunta para cada dia candidato à frase, inclusive o dia comum. Assim outro dia genuinamente sem batida continua sustentando a frase numa janela mista. A guarda em toda a janela seria mais curta, mas silenciaria esse outro dia ao encontrar qualquer batida ou minuto em um previsto. `app/folha/causas.py:50–76,125–163` · `app/folha/tests/test_causas.py:302–310` · `app/ponto/supra_juiz.py:104–111`

```python
furos = [d for d in prev if d not in cadastro and _miss(d)]
sem_batida = [
    d for d in furos if not parciais or not (
        minutos_positivos(d) or _celulas_com_hora(d["celulas"])
        or d.get("orfas") or tem_carimbo_pendente(d)
    )
]
```

Os nomes no esboço representam leituras diretas dos campos já projetados. `len(furos)` dá a contagem nominal, e só `sem_batida` alimenta as três frases de adesão, troca e falta. A régua mantém a precedência, a fase lavrada pode decidir mesmo em **1/0**, e a evidência passa pelo mesmo `resultado`, inclusive em `sem_furo`. Isso deixa de afirmar ausência de batida quando há realizado, casada, órfã ou pendência no dia, e reserva “pendente” para o carimbo efetivo. A evidência pode dizer **“marco apagado e realizado positivo lavrado”** sem atribuir uma batida a uma ponta. `app/escala/services/leitor_celula.py:173–205,549–567` · `app/ponto/services/lastro.py:150–162` · `app/folha/causas.py:92–112,120–163` · `app/docs/LEIS.md:97,122`

**Só contar a parcial é insuficiente para o contrato.** Ampliar os contadores oficiais e conservar a palavra pode produzir `sem_furo` com furo positivo, ou “sem batida” em desacordo com a ata. Um subtotal factual seria uma entrega menor, com a divergência do diagnóstico ainda aberta. A entrada da obra segue demonstrada no recorte relatado pelo dossiê: **52 dias previstos omitidos**, **23 com furo nominal omitido** e **10 colaboradores distintos** com furo omitido na empresa 2 em novembro. A origem já publica os fatos, e o ajuste cabe no leitor mensal. `x_dossie.md:5` · `app/folha/causas.py:41–76,137–163` · `app/escala/services/leitor_celula.py:543–567` · `app/docs/BACKLOG.md:929` · `CLAUDE.md:175–179,233–238`

## 4. Minutos, valores, retenção e exportada

**Com as mesmas entradas, o diff muda o diagnóstico, com efeito zero sobre minutos, valores, retenção e linhas de TXT pelo código.** Minutos e coluna mensal de previstos são calculados à parte, a retenção lê seus próprios motivos, e o TXT seleciona os itens `entra` e monta rubricas. O ranking usa `FuroDiario`. O Retrato pode mudar a palavra e o recorte após nova lavra de linhas já retidas por `furo_espelho`. `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:823–855,1093–1098,1448–1454` · `app/escala/services/furos_diarios.py:171–179` · `app/folha/retrato_folha.py:416–427,1171–1175,1254`

**Exportada.** O dossiê relata **zero cruzamentos com TXT vigente** no recorte da sonda. Escrita efetiva em exportada [nao verificado]. Fora da guarda, um recálculo futuro pode regravar o JSON até em mensal aprovado e mudar o hash, sem emitir TXT nesse ato. A causa isolada fica fora do comparador numérico que aciona o aviso automático da Pauta DP. Na guarda da cópia, **09/2026**, a porta genérica veta a empresa com TXT vigente e reconfirma sob trava. A volta fica restrita à cópia e ao diagnóstico. `x_dossie.md`, §§6 e 8 · `app/docs/LEIS.md:160–161` · `app/ponto/services/fechamento.py:39–53,613–624,1079–1111,1363–1415,1867–1879` · `app/ponto/portas/regen_exportada.py:56–90` · `CLAUDE.md:189–192`

**DECIDIDO PELA LEI 7b, PARADA 3(c): CONTINUAR com uma volta curta | contestavel.** Resta uma regressão no leitor mensal. Uma única seleção dos furos que sustentam a frase resolve a classe usando a ata já lavrada. `CLAUDE.md:162–179,212–219` · `app/docs/LEIS.md:60,97,122`

## Brief da volta

**CENSO FECHADO**

Escritores

- app/ponto/management/commands/gerar_celulas.py:73 — congela o DNA do dia.
- app/ponto/turnos.py:690 — calcula o realizado do turno pareado.
- app/escala/utils.py:1341 — escreve parcial, período e dispensa.
- app/escala/utils.py:1890 — guarda posições, órfãs e fase da grade.
- app/escala/utils.py:2198 — publica o realizado por dia na grade.
- app/ponto/services/cartorio.py:630 — monta as lâmpadas.
- app/ponto/services/cartorio.py:763 — monta a ata com os fatos da grade.
- app/ponto/services/cartorio.py:970 — carimba a pendência no teto.
- app/ponto/services/cartorio.py:2178 — entrega a ata à porta de persistência.
- app/ponto/portas/celula.py:1281 — atribui `CelulaDia.ata`.
- app/ponto/portas/celula.py:1374 — persiste a lavra.
- app/folha/causas.py:28 — monta o JSON do diagnóstico.
- app/ponto/services/fechamento.py:1323 — atribui a causa mensal.
- app/ponto/services/fechamento.py:1363 — persiste o mensal aberto ou já gravado.
- app/folha/management/commands/lavrar_retrato_folha.py:77 — materializa o Retrato.

Leitores

- app/folha/export.py:329 — delimita a janela de leitura mensal.
- app/escala/services/leitor_celula.py:170 — projeta o estado e os carimbos das lâmpadas.
- app/escala/services/leitor_celula.py:543 — transporta realizado, órfãs, fase e parcial.
- app/ponto/services/lastro.py:150 — lê a pendência lavrada para a conferência.
- app/chamados/juizes.py:494 — reconhece a parcial pelos carimbos existentes.
- app/ponto/supra_juiz.py:104 — lê a batida casada e exclui a isenção sintética.
- app/folha/causas.py:89 — lê previsão diária e aplica a régua recebida.
- app/ponto/services/fechamento_lista.py:126 — entrega o JSON à lista.
- app/templates/ponto/_fech_linha.html:29 — renderiza palavra, tooltip ou traço.
- app/templates/ponto/fechamento.html:268 — inclui a linha na lista inicial.
- app/templates/ponto/_fech_lote.html:8 — inclui a mesma linha no lote.
- app/folha/retrato_folha.py:1171 — lê a palavra gravada para o Retrato.
- app/ponto/portas/regen_exportada.py:56 — inclui o JSON gravado no hash.

**DECISÕES**

1. Preserve isenção, `_preve`, integral fora, parcial carimbada dentro e um furo por dia com `missing`. `sem_periodo` soma previsto e vai à evidência de CADASTRO. Preserve a saída integral de janelas sem parcial, incluindo atas agregadas sem o carimbo. `app/folha/causas.py:32–89` · `app/escala/services/leitor_celula.py:205–233,560–567` · `app/docs/CORTES.md:478`
2. Nas janelas com parcial, derive as três frases de uma só seleção por dia. Com furo nominal e sem dia que sustente a frase, use `indeterminado` com os fatos, salvo decisão da régua ou da fase lavrada. Preserve os fatos de marco apagado, casada, órfã, dispensa, pendência e CADASTRO na saída comum. Use o realizado positivo já lavrado como evidência quando ele impedir a frase. `app/folha/causas.py:92–163` · `app/docs/LEIS.md:97,122`
3. Preserve a prioridade da régua reconhecida sobre fase **inclusive em 1/0**. Preserve a evidência no JSON de `sem_furo`. O traço da lista e do lote segue para ESMERIL. `app/folha/causas.py:108–151` · `app/templates/ponto/_fech_linha.html:29–32` · `CLAUDE.md:168–170`

**RED e mutantes**

1. **Novo RED pela porta.** Monte o cenário noturno com DNA histórico, template atual, batidas apuráveis e parcial aprovada. Julgue D passado pela porta, recarregue a ata e leia a grade. Afirme **240 minutos**, E apagada, S desconhecida, zero pendentes, ausência de casada e órfã em D, e **1/1, `indeterminado`** com realizado positivo na evidência. Em janela mista, um dia comum furado e sem sinal ainda sustenta a frase sozinho. Mate o mutante que ignora o realizado, inclusive nos retornos de falta e troca. `app/ponto/services/cartorio.py:658–714,770–780,2397–2485` · `app/folha/causas.py:55–76,125–163`
2. **Dois sobreviventes da c4.** Com **1/0, `sem_furo`**, E casada, realizado positivo e S pendente, afirme o JSON completo com **0 dispensadas / 1 pendente**. Mate o mutante que retira os fatos de `sem_furo`. Em **1/0** com `sem_ancora` lavrado, afirme fase sem régua e vitória da régua reconhecida com os mesmos fatos quando fornecida. Mate o mutante que faz a régua perder apenas para fase com zero furos. `x_laudo_c4.md:17` · `app/folha/causas.py:92–112,120–151` · `app/folha/tests/test_causas.py:312–330`
3. **Guardas anteriores.** Reexecute lâmpada antiga de estado desconhecido, só pendência com furo antes e no teto inclusivo, órfã no dia furado, casada com furo, dispensa, CADASTRO, integral, isenção e igualdade integral sem parcial. Mate os mutantes que inventam pendência pelo estado, só a mostram junto de dispensa ou com zero furos, ignoram casada ou órfã, escondem fase sem furo, restauram o filtro só por `trabalho` ou contam CADASTRO como furo de batida. `app/folha/tests/test_causas.py:95–194,215–330,412–489,601–627` · `app/escala/tests/test_t41_leitor_celula.py:279` · `app/docs/LEIS.md:99`

**Limites.** A futura edição fica em `app/folha/causas.py` e `app/folha/tests/test_causas.py`. Reuse a ata como **Single Source of Truth**, com os juízes e portas existentes. O escopo é o diagnóstico mensal, sem relavra histórica, escrita em exportada ou alteração de template, grade, ata, emissão, retenção, ranking ou TXT. Confira o encaixe com a guarda `sem_ata` de JUSTIFICATIVA-PAGA-O-PERIODO antes do pouso. Esta revisão foi somente leitura. RED novo, suíte em banco e integração com `sem_ata` [nao verificado]. `app/docs/GLOSSARIO.md:11–12` · `app/docs/BACKLOG.md:2527` · `app/docs/RELATO-ARQUIVO.md:45894` · `CLAUDE.md:171–178,189–192`

## 13/12 23:19 · sessao 5243f9f841fc · - · - · origem=Ronald (tmux)

O primeiro bloqueio permanece. A c4 demonstrou `1/1, adesao_zero` pelo produtor da ata e pelo leitor em memória. O caminho de produção tem condições para lavrar a combinação. A ocorrência na base real e a execução integrada do exemplo abaixo estão [nao verificado]. `x_laudo_c4.md:5` · `app/ponto/services/cartorio.py:658–714,770–780,1596–1608,2178–2214`

- A grade grava o rótulo de ausência, a parcialidade e o período após ler a ausência aprovada. O número vem de `realizado_do_dia`, sobre os turnos pareados pelo juiz, e a grade declara zero quando o juiz retorna `sem_turno`. Um par real contado pelo juiz pode existir sem duas luzes casadas na ata do mesmo dia. `app/escala/utils.py:1310–1313,1341–1378,2031–2049,2198–2216` · `app/ponto/turnos.py:690–754,757–778`
- O cartório grava a E `False` quando a chave do DNA está na régua e a coluna é `missing` ou não é um dicionário. Grava a S `None`, sem `pendente`, quando a chave do DNA falta na régua, há realizado positivo e o dia montado não tem horas casadas nem órfãs conhecidas. O teto tem outro escritor. `_ata_ate_o_teto` só converte apagadas ainda não vencidas em `None, pendente=True`. `app/ponto/services/cartorio.py:658–714,744–748,770–780,945–955,970–983`
- Um caminho estático usa o último dia da competência D, DNA congelado `E23:00/S07:30`, template com `E23:00/S06:00`, D+1 com previsão `E03:00/S07:00`, duas batidas exatamente nesses horários de D+1 e parcial declarada em D fora do marco E. A união dos templates contém a E de D e omite a S do DNA. O alinhamento visita D+1 primeiro e consome as duas batidas. O juiz do par ainda pode atribuir as 03h–07h à véspera noturna pelo DNA e pelo envelope, e a reconciliação só move bordas órfãs quando dispõe dos slots das duas pontas. Assim D pode chegar ao cartório com 240 minutos, E apagada e S desconhecida. `app/config/settings/base.py:160–166` · `app/escala/utils.py:85–109,258–286,660–704,1496–1497,1542–1545,1755–1766,1849–1858,2115–2118,2146–2161` · `app/ponto/turnos.py:62,223–238,292–315,1283–1290,1497–1498,3230–3234`
- Em `apply_`, `lavrar_veredito` recebe a ata e `carimbar` persiste os campos pela porta. A grade de fechamento recorta a competência e conserva `missing`, `acesa_lavrada`, `pendente` expresso e realizado. Para uma janela cujo único previsto seja D, sem régua e sem fase, a main produz `0/0 sem_escala`. A c4 devolve `1/1 adesao_zero`. A acusação **nunca bateu** é pior para o DP porque contradiz o realizado da mesma ata. `app/ponto/services/cartorio.py:1352–1371,1596–1608,2178–2214` · `app/ponto/portas/celula.py:1281–1287,1374–1395` · `app/folha/export.py:329–338` · `app/escala/services/leitor_celula.py:173–205,514–526,543–567` · `x_diff.txt:45` · `app/folha/causas.py:55–73,125–127` · `app/templates/ponto/_fech_linha.html:31`

## 13/12 23:18 · sessao b5b79af0bd56 · - · - · origem=Ronald (tmux)

A classificação grava somente `causa_espelho`. Minutos e coluna mensal têm derivação própria. Retenção lê o veredito da célula e o TXT seleciona `entra` e monta rubricas pelos valores do fechamento. O Retrato pode mudar de tipo e recorte após nova lavra, pois usa a palavra gravada nas linhas já retidas por `furo_espelho`. `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:823–855,1093–1098,1448–1454` · `app/folha/retrato_folha.py:416–427,1171–1175,1254`

A sonda registra zero cruzamentos com TXT vigente. Um recálculo futuro fora da guarda pode gravar o JSON inclusive em mensal aprovado e mudar o hash. O comparador numérico da Pauta deixa a causa de fora. A guarda de 09/2026 veta a escrita genérica para a empresa com TXT vigente e reconfirma sob trava. Escrita efetiva e produção [nao verificado]. `x_medida.txt:17–39` · `app/docs/LEIS.md:160–161` · `app/ponto/services/fechamento.py:39–53,613–624,1079–1111,1363–1415` · `app/ponto/portas/regen_exportada.py:56–90`

Para o primeiro bloqueio, há um cenário de alcance pela composição das portas. O DNA congelado de um noturno pode trazer S `07:50` enquanto a régua-uniao dos templates vivos traz outra saída. No dia seguinte a grade pode consumir as duas batidas nas colunas do dia seguinte, pois enumera em ordem reversa, enquanto o pareador atribui seu turno completo à véspera quando a entrada está antes do fim noturno e a saída cabe no envelope. Os minutos são então da véspera. Sem hora real nem órfã em D, o cartório mantém a E da régua apagada e escreve a S presente só no DNA como desconhecida. O teto carimba pendência apenas quando a lâmpada era apagada. Passagem integral em banco e ocorrência real [nao verificado]. `app/escala/models.py:1238–1273` · `app/escala/utils.py:1469–1497,1536–1546,1849–1895,2199–2216` · `app/ponto/turnos.py:295–318,702–753,1283–1290,1493–1499` · `app/ponto/services/cartorio.py:657–712,770–780,970–983`

## 13/12 23:18 · sessao 3f59d36cbc6d · - · - · origem=Ronald (tmux)

**Bloqueio 2 fica em fila.** A regra do traço sem tooltip para `sem_furo` já existia na base do diff e é compartilhada pela lista inicial e pelo lote. O JSON da c4 conserva a pendência verdadeira. O dossiê delimita a obra ao diagnóstico mensal e descreve como o template exibe palavra e evidência. O BACKLOG registra a divergência de `folha/causas.py`, sem exigir tooltip para `sem_furo`. A comparação usa a main reconstruída do diff. Main implantada [nao verificado]. `x_dossie.md:9,25` · `app/docs/BACKLOG.md:929` · `app/ponto/services/fechamento_lista.py:124–126` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/fechamento.html:268` · `app/templates/ponto/_fech_lote.html:8`

Para a mesma parcial como único dia previsto, com E casada, realizado positivo, S pendente e sem órfã, régua ou fase, a main dá **0/0, sem escala** com tooltip genérico. A c4 dá **1/0, sem_furo** com pendência no JSON e traço na tela. Para o DP, **sem escala** é pior porque indica ausência de previsão quando a ata a fornece. Acrescentando um dia normal completo, ambos mostram traço, com **1/0** na main e **2/0** na c4. `x_diff.txt:45` · `x_dossie.md:14,16` · `app/folha/causas.py:43–76,92–112,114–123,137–151` · `app/templates/ponto/_fech_linha.html:29–32`

Uma volta por outro bloqueio deve matar os dois mutantes sobreviventes com asserções na saída completa. Para `sem_furo`, exigir evidência com **0 dispensadas / 1 pendente**. Para fase lavrada com **1/0**, exigir que a classe reconhecida da régua ganhe e preserve os fatos da parcial. Isso mantém o aceite no JSON e cabe nos dois arquivos da fatia. `x_laudo_c4.md:17` · `app/folha/causas.py:92–112,120–132,151` · `CLAUDE.md:162–179`

## 13/12 23:16 · sessao c88909f461b9 · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e reproduzir o RED e o mutante | onde: app/colaboradores/tests/test_legenda_calendario.py:32

- **L1.** A tela e o Copiloto dizem que a marcação retratada continua registrada, aparece riscada e fica fora do cálculo (Portaria 671). Só a retratação por decisão humana tem ícone e tooltip com autoria, data e motivo. A chave `decisoes_humanas` e os demais verbetes foram preservados. A ponte devolve o payload de `legenda()` inteiro, e a ferramenta do Copiloto o inclui em `legenda_do_calendario`. `app/colaboradores/legenda_calendario.py:31` `app/colaboradores/legenda_calendario.py:48` `app/templates/colaboradores/partials/_calendario_legenda.html:27` `app/api/views_mensageria.py:1784` `mensageria/nucleo/ferramentas.py:765`
- **L2.** O teste lê `legenda()['decisoes_humanas']`, compara o significado de `hora riscada` com o tooltip da tela e exige a distinção da decisão humana. Na base, falhou por `AssertionError` na igualdade dos textos. Com a cura, passaram o teste novo, o teste de rótulos e a verificação isolada do selo de contagem. `app/colaboradores/tests/test_legenda_calendario.py:14` `app/colaboradores/tests/test_legenda_calendario.py:23` `app/colaboradores/tests/test_legenda_calendario.py:32` `app/core/tests/test_selo_espelho_sinais.py:111`
- **L3.** O dublê da sondagem ganhou `timestamp`, e a montagem da caracterização aceita a ausência de `retratadas_por_dia`. As asserções ficaram iguais à base. A sondagem e os quatro casos de geometria passaram sem banco. A montagem com o atributo ausente foi conferida em memória. `app/ponto/tests/test_resolver_f1a_grade.py:84` `app/ponto/tests/test_resolver_f1a_grade.py:87` `app/ponto/tests/test_caracterizacao_espelho_unit.py:36` `app/ponto/tests/test_caracterizacao_espelho_unit.py:48`
- **L4.** O mutante abaixo restaura somente o texto antigo do payload. Aplicado em memória, caiu na mesma comparação que falhou na base. `app/colaboradores/legenda_calendario.py:31` `app/colaboradores/tests/test_legenda_calendario.py:32`

```diff
--- a/app/colaboradores/legenda_calendario.py
+++ b/app/colaboradores/legenda_calendario.py
@@ -31,3 +31,3 @@
-    ('hora riscada', 'Marcação retratada', 'A marcação retratada continua registrada, aparece riscada e fica fora do '
-                                          'cálculo (Portaria 671). Decisão humana é o único caso com ícone e tooltip. '
-                                          'O tooltip informa autoria, data e motivo.'),
+    ('hora riscada', 'Marcação retratada', 'decisao humana: a marcacao nao foi trabalho. Ela continua REGISTRADA, '
+                                           'riscada, e fora do calculo (Portaria 671); o tooltip diz por quem, quando '
+                                           'e o motivo'),
```

A validação local usou `unittest` com dublês mínimos de Django onde necessário. A suíte Django, o endpoint HTTP, a rodada contra a main e o efeito em produção ficam [nao verificado]. [nao verificado]

## 13/12 23:15 · sessao 0c35eb66cc4a · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir a inferência de “sem batida” e publicar a evidência de `sem_furo` | onde: app/folha/causas.py:60

**BLOQUEIA**

1. **A parcial pode virar “nunca bateu” com realizado positivo na própria ata.** Reproduzi em memória pelo produtor e pelo leitor reais. Com 240 minutos lavrados, E apagada na régua e S sem atribuição nominal, a ata conserva S como desconhecida. O classificador devolve **1 previsto / 1 furo**, `adesao_zero`, “nenhuma batida”. A conta residual ignora o realizado lavrado e a lista acusa **nunca bateu**. A ocorrência desse formato em produção está [nao verificado]. `app/ponto/services/cartorio.py:657–712,770–780` · `app/folha/causas.py:55–73,125–127` · `app/templates/ponto/_fech_linha.html:31` · `app/docs/LEIS.md:122`
2. **A lista esconde pendência real quando o mês sai `sem_furo`.** Reproduzi E casada, realizado positivo, S pendente e fase declarada. O JSON sai **1/0** e registra **0 dispensadas / 1 pendente**, mas a lista inicial e o lote mostram um traço sem tooltip. A cura da c2 chega ao JSON e ainda perde o fato no leitor do DP. `app/folha/causas.py:92–112,137–151` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/fechamento.html:268` · `app/templates/ponto/_fech_lote.html:8`

**FILA**

- Dois itens já registrados. Acrescento o atalho anterior à obra no cartório para quem nunca bateu. Com E dispensada das 08h às 09h, às 10h o vigia pode chegar ao ramo que grava S apagada antes das 17h30. Reproduzi a diferença na classificação da ata, **1/1** nesse ramo e **1/0** com o recorte do teto. A execução ponta a ponta está [nao verificado]. `x_laudo_c2.md:19` · `app/ponto/services/vigia_de_hora.py:163–183` · `app/ponto/services/cartorio.py:1420–1425,1466,1537–1546,1596–1608`

**Conferência**

- **Contagem e origem.** Após a isenção, entram `trabalho` e a parcial reconhecida por `ausencia_parcial_cobra_o_resto`. Cada dia com `missing` soma um furo. Dispensa e pendência lavradas somam zero por ponta. `sem_periodo` soma só previsto e vai a CADASTRO. Casada e órfã conservam o furo nominal e retiram a parcial da frase “sem batida”. O cartório tem ainda as condições de cobrança, fato novo e lista do admin. A grade escreve período, dispensa, fase e células. A ata lavra os fatos e o leitor projeta `hora_prevista`, `acesa_lavrada` e `pendente`. Ata antiga sem carimbo de parcial fica no legado, com `missing` anônimo quando agregado. Os imports reutilizam os predicados e a contagem de pendência lê o mesmo carimbo de `lastro`. Ciclo novo [nao verificado]. `app/chamados/juizes.py:494–504` · `app/escala/utils.py:1341–1381,1951–1956` · `app/ponto/services/cartorio.py:424–455,763–809,970–983,2076–2100` · `app/escala/services/leitor_celula.py:170–234,543–567` · `app/ponto/services/lastro.py:150–162`
- **Legado e variantes.** Comparei 50 mil janelas sem parcial com a main reconstruída do diff. Causa, contagens e evidência coincidiram. Sem parcial, previsão e régua ainda vêm primeiro, adesão exige todos os previstos furados e fase exige algum furo. Os retornos sem furo e os residuais conservam suas condições. A pendência com órfã em outra data e a órfã no dia furado com fase lavrada conservaram os fatos no JSON. Em janela mista, o dia **comum** furado ainda entra inteiro na frase, mesmo com batida casada, órfã ou pendência. Dia sem `missing` e parcial de CADASTRO ficam fora dessa conta. `x_diff.txt:45` · `app/folha/causas.py:32–76,113–163`
- **Leitores.** Lista e lote leem causa e evidência. O hash mensal lê o JSON inteiro, inclusive os dois contadores. O Retrato lê só a palavra e pode mudar tipo e recorte em tela, PDF e Raio‑X após nova lavra. **Fase não declarada** com zero furos aparece na linha mensal do DP e só vira **Escala** no Retrato em linha já retida por `furo_espelho`. Nenhum desses leitores exige furo positivo para a fase. Espelho, PDF e API usam campos selecionados da célula. As comparações integrais encontradas são de teste. Minutos, valores, status, retenção, ranking, coluna mensal e linhas do TXT seguem fontes próprias. `app/ponto/services/fechamento_lista.py:126` · `app/ponto/portas/regen_exportada.py:56–73` · `app/folha/retrato_folha.py:276,416–427,1173,1254` · `app/folha/views_retrato.py:260,394,520` · `app/escala/utils.py:1182–1208` · `app/api/views.py:1296` · `app/relatorios/pdf_espelho.py:174` · `app/escala/tests/test_t41_leitor_celula.py:279` · `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:1093–1105` · `app/escala/services/furos_diarios.py:178`
- **C4 e testes.** A batida posterior fecha a pausa sem volta. A ata relavrada já traz 12:02 na saída das 17h, sem dispensa, e a grade conserva esse resultado. No caso irmão, 12:02 ainda ocupa a pausa. O teto continua **17h30**. O histórico acrescentado alcança o ramo correto e as asserções ficaram mais fortes. No recorte em memória, passaram **31 testes**, o RED c2 reconstruído falhou por asserção e os **28 mutantes fornecidos** morderam. Sobreviveram duas mutações adicionais, retirar os fatos de `sem_furo` e fazer a régua perder só para fase com zero furos. O anexo registra **176 verdes**. Postgres nesta revisão, merge de `sem_ata`, identidade Git e efeito em produção [nao verificado]. `app/ponto/turnos.py:1153–1173,3286` · `app/ponto/signals.py:101–105,159–162` · `app/escala/utils.py:581–582,1372–1378` · `app/ponto/services/cartorio.py:925–983` · `app/folha/tests/test_causas.py:254–330,412–460,562–599` · `app/folha/causas.py:121–151` · `x_red.txt:1–2`

## 13/12 23:11 · sessao d93590944b29 · ESPURIA-TELA-RETRATADA-UM-JEITO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: alinhar a legenda da ponte com a do calendário e testar a distinção | onde: app/colaboradores/legenda_calendario.py:31

## Bloqueio de produto

A tela passou a dizer que toda retratada continua registrada e que o ícone e o tooltip identificam a decisão humana. A legenda entregue ao Copiloto ainda classifica toda hora riscada como decisão humana e promete autoria, data e motivo. Assim, a ponte dá uma explicação errada para a recusa de geofence que a grade agora mostra só com o rótulo-base. O selo atual compara os rótulos, e o selo de sinais conta ocorrências da expressão “Decisão humana”. Os dois deixam passar a divergência de significado. `app/templates/colaboradores/partials/_calendario_legenda.html:27` `app/colaboradores/legenda_calendario.py:31` `app/colaboradores/legenda_calendario.py:48` `app/api/views_mensageria.py:1783` `app/ponto/tests/test_retratada_um_jeito.py:318` `app/colaboradores/tests/test_legenda_calendario.py:14` `app/core/tests/test_selo_espelho_sinais.py:111`

## Prova dos mutantes e da main

- **01, reagrupamento por data civil.** `test_saida_01h_de_d_mais_2_aparece_em_dia_na_borda` dá `Lists differ: [] != [datetime.date(2026, 9, 8)]` no calendário e nos quatro caminhos de PDF, e `AssertionError: 0 != 2` no espelho. `test_saida_02h_retratada_aparece_na_vespera_inclusive_na_borda` também perde o dia 8. O patch usa a data civil do `timestamp` e descarta a saída na borda em que o juiz a atribui à véspera. `x_mutantes.txt:11` `x_erros.txt:61` `x_erros.txt:73` `app/ponto/tests/test_retratada_um_jeito.py:227` `app/ponto/tests/test_retratada_um_jeito.py:265`
- **02, deduplicação pelo minuto.** `test_mesmo_minuto_tem_duas_marcas_e_so_uma_viva` dá `Lists differ: [] != [3]`. A viva das 08h ocupa a chave `08:00` e o laço descarta a retratada de outra PK. Ambos os mutantes têm falhas funcionais por asserção. Ambos ainda têm um erro colateral de montagem na sondagem, `AttributeError: 'types.SimpleNamespace' object has no attribute 'timestamp'`, no subcaso `existe=True`. `x_mutantes.txt:25` `x_erros.txt:59` `x_erros.txt:90` `app/ponto/tests/test_retratada_um_jeito.py:184` `app/ponto/tests/test_resolver_f1a_grade.py:86`

Contra a main com o módulo novo preservado, o anexo registra **16 falhas funcionais, 8 estruturais e 4 erros de montagem**. A candidata registra 176 testes verdes. `x_red.txt:2` `x_red.txt:3` `x_erros.txt:10` `x_erros.txt:42` [nao verificado]

| Caso | Primeira asserção que cai e motivo |
|---|---|
| Saídas de madrugada | A de 02h em D+1 perde a véspera no calendário. A de 01h em D+2 perde D no calendário e nos quatro PDFs, e o espelho imprime zero das duas ocorrências esperadas. O calendário antigo recorta por dia civil, a rescisão antiga usa `marcacoes` e as demais saídas antigas omitem a projeção nova. `x_erros.txt:22` `x_erros.txt:34` `app/ponto/tests/test_retratada_um_jeito.py:227` `app/ponto/tests/test_retratada_um_jeito.py:270` `x_producao.txt:7` |
| Mesmo minuto e PDF sem previsto | No primeiro, falta a inscrição da retratada no PDF, `0 != 1`. No segundo, a célula contém `—` onde se espera `08:00 (Marcação retratada)`. `x_erros.txt:10` `x_erros.txt:20` `app/ponto/tests/test_retratada_um_jeito.py:198` `app/ponto/tests/test_retratada_um_jeito.py:315` |
| Retratada única | Falta `href="#dia-20260908"` nas duas bases do espelho. A marca sozinha ainda não abre a faixa e o card na main. `x_erros.txt:36` `app/ponto/tests/test_retratada_um_jeito.py:211` `app/ponto/services/espelho.py:155` |
| Motivo humano e geofence | Faltam `Marcação retratada` e `<s>08:00</s> Marcação retratada`, respectivamente. Essas são as primeiras asserções. O log dessa rodada não demonstra as asserções seguintes de escape ou de ausência de ícone. `x_erros.txt:12` `app/ponto/tests/test_retratada_um_jeito.py:146` `app/ponto/tests/test_retratada_um_jeito.py:318` |
| Restauração | O caso de retorno à vida para antes do desfazer, porque a retratada ainda não aparece em D no espelho. O caso de nova retratação pelo geofence devolve a decisão humana antiga em vez de `{}`. `x_erros.txt:16` `app/ponto/tests/test_retratada_um_jeito.py:173` `app/ponto/tests/test_retratada_um_jeito.py:339` |
| Prévia da rescisão | A resposta não contém `07:00 (Marcação retratada)`. O teste para na prévia, antes da asserção do PDF. `x_erros.txt:40` `app/folha/tests/test_rescisao.py:499` |

Nenhum dos casos funcionais novos acima cai por import ou nome ausente. Os quatro `AttributeError` vêm do `setUp` da caracterização existente. O dublê tenta substituir `ponto.services.espelho.retratadas_por_dia`, atributo que a produção da main não tem. A sondagem direta e o caso da retratada antiga não têm falha registrada nessa rodada, que preserva o módulo onde a sondagem mora. `x_erros.txt:2` `x_red.txt:3` `app/ponto/tests/test_caracterizacao_espelho_unit.py:28` `app/ponto/tests/test_resolver_f1a_grade.py:99` `app/ponto/tests/test_retratada_um_jeito.py:294`

## Escritores, leitores e curas anteriores

- **Estado, decisão e desfazer.** A porta grava `retratada_em` e `aprovada`, com os estados anterior e posterior na trilha. A porta humana acrescenta motivo e observação. Geofence usa ação própria. Desfazer limpa `retratada_em`. O calendário usa a trilha em lote para preencher `decisao`, `prazo_desfazer` e `pode_desfazer`. A grade lê esses campos para o tooltip e o formulário. A decisão lê a transição vigente, com desempate por ID. O prazo em lote e a porta de desfazer continuam exigindo que a última ação seja a retratação humana. `app/ponto/registro_batida.py:336` `app/ponto/registro_batida.py:365` `app/ponto/services/retratar_humano.py:38` `app/ponto/services/retratar_humano.py:52` `app/ponto/services/retratar_humano.py:98` `app/ponto/services/retratar_humano.py:185` `app/ponto/services/retratar_humano.py:217` `app/chamados/services/acoes_chamado.py:277` `app/colaboradores/services/calendario.py:370` `app/templates/colaboradores/partials/_calendario_grade.html:140`
- **Listas e rótulo.** O juiz publica as marcas cruas por PK e dia. `retratadas_por_dia` filtra essa projeção. O calendário escreve `dia.retratadas` e `dia.rotulo_retratada` para a grade. `montar_semanas` escreve `retratadas` e `tem_card` para a faixa e o card. As últimas batidas vêm da consulta crua da view e leem o rótulo de `semanas`. Na rescisão, a coleta escreve `marcacoes` e o rótulo para a prévia e reaproveita o mapa cru para `retratadas`. O PDF põe as retratadas na anotação em cinza e mantém as marcas vivas na lista própria. A apuração exclui `retratada_em` preenchido na origem. `app/ponto/turnos.py:3026` `app/ponto/turnos.py:3126` `app/ponto/services/marcacao_exibida.py:22` `app/colaboradores/services/calendario.py:845` `app/ponto/services/espelho.py:158` `app/ponto/services/espelho.py:186` `app/ponto/views.py:203` `app/ponto/views.py:210` `app/templates/ponto/espelho.html:80` `app/templates/ponto/espelho.html:153` `app/templates/ponto/espelho.html:267` `app/relatorios/pdf_espelho.py:264` `app/relatorios/pdf_espelho.py:569` `app/relatorios/pdf_espelho.py:587` `app/folha/services/rescisao.py:123` `app/templates/folha/_rescisao_posicao.html:51`
- **Curas e testes na cópia.** Seguem presentes os testes da retratada única no calendário com desfazer, da saída noturna no dia do turno, do cartão de sobra e da identidade da função real no apoio da c3. A caracterização conserva as asserções de geometria e ganhou o dublê que quebra na main. A rescisão passou a exigir o rótulo novo na prévia e no PDF. A comparação integral entre todas as voltas fica [nao verificado]. `app/ponto/tests/test_porta_retratar_batida.py:201` `app/ponto/tests/test_porta_retratar_batida.py:223` `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:82` `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:619` `app/ponto/tests/test_resolver_f1a_grade.py:64` `app/ponto/tests/test_caracterizacao_espelho_unit.py:48` `app/folha/tests/test_rescisao.py:499`

## Fila

1. **Limpar a montagem das rodadas.** Dar `timestamp` ao dublê da sondagem e fazer a caracterização aceitar a ausência do atributo na main. Os REDs funcionais já aparecem por asserção. `app/ponto/tests/test_resolver_f1a_grade.py:86` `app/ponto/tests/test_caracterizacao_espelho_unit.py:33` `x_erros.txt:59` `x_erros.txt:90`
2. **Completar a prova isolada.** O rótulo em “Últimas batidas” tem asserção com semanas preenchidas. A lista vazia só é comparada com `[]`. Falta prova específica no material para recentes com semanas vazias, quebra visual da faixa, reaproveitamento da carga crua na rescisão e trilha posterior que só fotografa o estado. O caso da retratada antiga roda também com seu módulo preservado na main, então esse RED não isola a sondagem nova. `app/ponto/tests/test_retratada_um_jeito.py:157` `app/ponto/tests/test_retratada_um_jeito.py:287` `app/ponto/tests/test_caracterizacao_espelho_unit.py:76` `app/templates/ponto/espelho.html:105` `app/templates/ponto/espelho.html:114` `app/relatorios/pdf_espelho.py:271` `app/ponto/services/retratar_humano.py:98` `x_red.txt:3`
3. **Medir o custo com histórico de retratadas.** A sondagem é por colaborador e pode abrir a carga crua mesmo quando a retratada é antiga. Estouro dos tetos 55 e 63 nesse cenário [nao verificado]. `app/ponto/services/marcacao_exibida.py:13` `app/ponto/turnos.py:3131` `app/core/tests/test_selo_performance.py:260` `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:52`
4. **Dia corrente.** Calendário e espelho web podem incluir hoje. PDF e prévia cortam em ontem. `app/colaboradores/services/calendario.py:344` `app/ponto/services/espelho.py:1286` `app/relatorios/cartao_pela_celula.py:37` `app/folha/services/rescisao.py:103`
5. **Troca de vínculo em D+1.** O sumiço na borda com troca de vínculo consta do laudo anterior. O caso novo cobre o vínculo contínuo. O recorte por segmento fica no juiz já usado pela projeção crua. `x_laudo_c5.txt:11` `app/ponto/tests/test_retratada_um_jeito.py:247` `app/ponto/turnos.py:1950` `app/ponto/turnos.py:3144`

A conferência foi só por leitura. Nova execução da suíte, aplicação dos patches e efeito em produção [nao verificado]. [nao verificado]

## 13/12 23:09 · sessao b692c9e267fd · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir as quatro provas e repetir candidata e vizinhos | onde: app/ponto/tests/test_par_pelo_turno_acervo.py:50

## 1. Retrato da competência aberta — PROVA

**O comando fica sem empresa antes de chegar à gravação.** O recálculo mensal passou pela asserção `(1, {})`. Em seguida, o teste chamou `lavrar_retrato_folha --apply` para uma empresa cujo CNPJ começa com `11222333`. `empresas_visiveis()` exclui esse prefixo, e `--empresa` só filtra por PK dentro desse mesmo universo. O laço fica vazio, `_n` permanece em zero e o comando imprime apenas `GRAVADO: 0 retrato(s)`. O veto de entrega ou pagamento fica dentro do laço e, quando acionado, imprime o motivo. `app/ponto/tests/test_par_pelo_turno_acervo.py:49–53,182–189` · `app/colaboradores/queries.py:78–87` · `app/folha/management/commands/lavrar_retrato_folha.py:54–90` · `x_candidata.txt:160`

**Em produção, uma competência aberta de 11 em diante, de empresa visível e selecionada para a rodada, segue para `update_or_create`.** Mesmo com fatia elegível, o comando só pula a escrita se o marco indicar exportação ou pagamento. O cron chama o mesmo comando com `--apply`. Ocorrência em produção [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:54–89` · `app/ponto/services/fechamento.py:1915–1917` · `app/config/crons.py:1769–1771`

**Quem lê `RetratoFolha`.** A tela do DP, seu PDF e seu Raio-X compartilham a consulta do retrato gravado. A gaveta do colaborador lê a linha individual. O indicador de frescor compara a lavra com o fechamento mais recente, e o vigia de retidos calados lê as linhas e acusa competências sem retrato. `app/folha/views_retrato.py:194–214,260,394,520` · `app/colaboradores/views.py:1040–1047` · `app/folha/retrato_folha.py:1423–1435` · `app/folha/vigia_retido_calado.py:59–77,105–109`

**Volta 2.** A triagem anterior lista cinco falhas da candidata, todas em outros casos. Ela cita o arquivo do acervo no brief, sem registrar a execução nominal deste teste. A volta 3 é a primeira ocorrência demonstrada pelos anexos. Se a volta 2 já combinava esse prefixo com o mesmo filtro, também obteria zero. Presença dessa combinação e resultado do caso na volta 2 [nao verificado]. `x_triagem_v6_2.txt:5,13–16,48` · `x_candidata.txt:160` · `app/colaboradores/queries.py:78–87`

**Correção mínima.** Usar CNPJs de fixture fora do prefixo excluído e manter todas as asserções. Nos três cenários protegidos, exigir também a mensagem `competência entregue ou paga`, pois hoje o zero e a foto intacta passam com o laço vazio. No cenário aberto, conferir `lavrado_em` no banco com um instante de execução distinto do usado para semear a foto. `app/ponto/tests/test_par_pelo_turno_acervo.py:49–53,87–90,158–192` · `app/folha/management/commands/lavrar_retrato_folha.py:80–90`

## 2. `dict` em `atas_no_ato` — PROVA

O próprio teste monta um `dict` e o entrega pelo `patch` de `ponto.turnos.papel_por_minuto_da_ata`. A fixture chama `apurar_por_fatia`, que repassa o retorno diretamente a `atas_no_ato`. Na porta de produção encontrada, o produtor devolve `_PapeisDaAta` mesmo com mapa vazio, ou reutiliza o objeto já publicado no contexto. Ambos carregam `atas_recusadas`. A troca mínima é instanciar `_PapeisDaAta()` na fixture e preenchê-lo com os mesmos `E/Xi/Xi/S`. Preservar os dois subcasos e as asserções de identidade, transporte, trabalhado, noturno, gozo e indenização. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:197–223` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:125` · `app/ponto/services/fechamento.py:419–431` · `app/ponto/juiz_batida.py:201–208` · `app/ponto/turnos.py:1626–1629,1654–1660,1813,1915`

## 3. Quatro erros da sobra C11 — PROVA

Os quatro casos instalam o mesmo `ponto.turnos` falso via `sys.modules`. O adaptador importa os dois leitores antes de escolher o ramo, e o módulo real fornece `pausas_batidas_do_turno`. Basta acrescentar `pausas_batidas_do_turno=lambda _: ()` ao helper `turnos_do_adaptador`. Os quatro vetores já usam o ramo padrão e fornecem turnos sem pausa. Ficam intactos o adaptador real e as asserções de PK, data, anomalias, abertos e PDF. `app/ponto/adaptador_motor.py:37,55–56,82–89` · `app/ponto/turnos.py:825–827` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:36–38,636–700,867–889`

## 4. Ruff B023 — PROVA

O observador fecha sobre `adaptar`, `transportadas` e `lote` atribuídos no laço. Capturar `adaptar` uma vez antes do laço e vincular `transportadas` e `entrada=lote[0].timestamp` como parâmetros com valor padrão de `observar`. Manter o `side_effect`, o retorno do trio, as asserções e o selo Ruff. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:201–223` · `app/core/tests/test_contract_esmeril.py:22–24` · `x_candidata.txt:183`

## Brief da volta 4

**DECISOES**

1. Corrigir a visibilidade da fixture do acervo. Provar a gravação aberta pelo contador e pelo carimbo persistido, e a preservação das três situações protegidas pela mensagem de veto e pela foto intacta. `app/ponto/tests/test_par_pelo_turno_acervo.py:49–53,158–192`
2. Entregar `_PapeisDaAta` na prova da pausa e vincular as capturas do observador por iteração. Manter os dois gabaritos e exigir Ruff verde. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:197–223` · `app/core/tests/test_contract_esmeril.py:22–24`
3. Completar o módulo falso da sobra C11 e repetir candidata e vizinhos com as asserções atuais. Os quatro achados pedem correções de prova. RED e mutante de produto ficam sem caso demonstrado nesta leitura. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:36–38` · `app/ponto/tests/test_par_pelo_turno_acervo.py:49–53` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:205–216` · `x_red.txt:1–14`

**ARQUIVOS**

- `app/ponto/tests/test_par_pelo_turno_acervo.py:49`
- `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:197`
- `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:36`

## 13/12 23:08 · sessao 7977d8388afc · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: fechar o veto do acervo, a Pauta da 09 e a emissão do TXT | onde: app/folha/views.py:190

## A. Acervo, Pauta e TXT

O recorte é a classe exata `Motor12x36ComEscala`, ciclo `12x36`, a partir da competência empresarial 11/2026. A guarda genérica continua restrita à 09/2026 e à existência de TXT vigente. O veto específico da obra também lê holerite de lote publicado, pela empresa da folha ou, se ausente, pela empresa do colaborador. Pagamento externo e o estado **atual** de entrega ou pagamento das competências 11 e 12 em produção ficam **[nao verificado]**. O anexo de acervo descreve 08–10 e deixa os marcos reais de 11 em aberto. `x_aval_b_2005.txt:1` · `x_gabarito_e_limites_do_motor.md:84` · `app/ponto/motor_calculo_v2.py:899` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1875` · `app/folha/export.py:700`

### Censo de escritores e leitores da volta 3

| Porta e destino | Alcança a passagem nova? | Veto que existe na cópia |
|---|---|---|
| **Mensal e lavra normal** — `recalcular_fechamento_mes`, inclusive lote, evento e revisão. Leitores do mensal incluem `fechamento_lido` e o montador do TXT quando recebe o gravado. | Sim. A fábrica recebe a competência empresarial, a apuração sinaliza a passagem e o mesmo resultado alimenta mensal e lavra. Há criação, `save` e `update` do aprovado. | Consulta depois da apuração e reconfirma sob a trava de Empresa, antes da primeira escrita. Leitura pura sai pelo objeto em memória. O veto alcança a chamada com `somente_leitura=True, lavrar_dias_pagos=True`. `app/ponto/services/fechamento.py:605` · `app/ponto/services/fechamento.py:756` · `app/ponto/services/fechamento.py:971` · `app/ponto/services/fechamento.py:1004` · `app/ponto/services/fechamento.py:1120` · `app/ponto/services/fechamento.py:1155` · `app/ponto/services/fechamento.py:1211` · `app/ponto/services/fechamento.py:1402` · `app/ponto/services/fechamento.py:1432` · `app/ponto/services/fechamento.py:1471` · `app/ponto/services/fechamento.py:2184` · `app/ponto/services/fechamento.py:2225` · `app/ponto/services/fechamento.py:2346` · `app/folha/export.py:829` |
| **`DiaPago` diário e ajuste** — `lavrar`; o comando `lavrar_dias_pagos` escolhe entre apuração e retrato. Espelho, calendário e testemunha leem a lavra. | Sim. `lavrar` recebe as rubricas do fechamento, apaga e recria as linhas da versão, inclusive o ajuste. | `lavrar` depende do veto do chamador financeiro. Para TXT vigente o comando chama `retratar_exportada`, que usa mensal e grade gravados e tem seu próprio veto antes do `bulk_update`, da criação e do `save` do ajuste. `app/ponto/services/dia_pago.py:164` · `app/ponto/services/dia_pago.py:194` · `app/ponto/services/dia_pago.py:388` · `app/ponto/services/dia_pago.py:492` · `app/ponto/services/dia_pago.py:539` · `app/ponto/services/dia_pago.py:574` · `app/ponto/management/commands/lavrar_dias_pagos.py:105` · `app/ponto/services/espelho.py:450` · `app/colaboradores/services/calendario.py:25` · `app/folha/porta_export.py:393` |
| **`DiaPago.furo_apurado` e `lavrado_em`** — `apurar_furo_da_exportada`. | Sim. O comando aceita mês/ano e colhe faltas pela apuração real. O `--apply` grava as duas colunas nas linhas existentes. | Falta o veto específico. Até o dry chama o escritor dentro de rollback. O RED precisa usar uma linha ainda sem `furo_apurado`; uma linha já apurada tornaria o teste vacuamente verde. `app/ponto/management/commands/apurar_furo_da_exportada.py:73` · `app/ponto/management/commands/apurar_furo_da_exportada.py:108` · `app/ponto/management/commands/apurar_furo_da_exportada.py:131` · `app/ponto/management/commands/apurar_furo_da_exportada.py:160` · `app/ponto/services/dia_pago.py:647` · `app/ponto/services/dia_pago.py:710` · `app/ponto/services/dia_pago.py:726` |
| **Ata** — `julgar_colab` e `julgar_celula` → `lavrar_veredito` e precedência na porta da célula. A ata volta como insumo do juiz. | Sim, no ponto em que decide se pode relavrar a célula. A versão HE continua fora da impressão. | Os dois ramos de lavra consultam o veto e a recusa do dia também tira a célula da etapa de precedência. A trava precisa estar registrada; a ordem inversa pode terminar em recusa. A limpeza de ata de célula futura é uma operação de cadastro com data própria, fora da apuração da PAR. `app/ponto/services/cartorio.py:308` · `app/ponto/services/cartorio.py:1062` · `app/ponto/services/cartorio.py:1246` · `app/ponto/services/cartorio.py:1295` · `app/ponto/services/cartorio.py:1494` · `app/ponto/services/cartorio.py:1638` · `app/ponto/services/cartorio.py:2210` · `app/ponto/services/cartorio.py:2514` · `app/ponto/portas/celula.py:1203` · `app/ponto/portas/celula.py:1337` · `app/ponto/portas/celula.py:1398` |
| **Retificação e restauração** — `regenerar_em_exportada`, `_repor_previsto_da_regen`, `restaurar_fechamento`. | A retificação regenera células antes de chamar mensal e retrato de dias. A restauração direta escreve valores recebidos e aceita a competência como argumento. A reposição exata de `previsto_em` exige a guarda, cujo recorte atual é 09. | Mensal e retrato de dias consultam o veto nas chamadas internas. A retificação ainda pode iniciar a regeneração e prosseguir após a recusa dessas chamadas. A restauração direta barra a linha da guarda e, fora dela, registra a exportação para trilha, mas executa o `update`. São caminhos distintos do simples recálculo. `app/chamados/services/passivo_validado.py:534` · `app/ponto/portas/regen_exportada.py:148` · `app/ponto/portas/regen_exportada.py:156` · `app/ponto/portas/regen_exportada.py:266` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/services/fechamento.py:1681` · `app/ponto/services/fechamento.py:1723` · `app/ponto/services/fechamento.py:1734` |
| **Carimbos e limpeza do mensal** — aprovação, reabertura, invalidação e exclusão de ensaio. | As portas de carimbo e invalidação recebem linhas que podem ser de 11 em diante, sem rodar a apuração nova. A exclusão exige banco de ensaio. | Essas operações têm regras próprias. O `save` do modelo protege a transição aprovado → aprovado e o escritor financeiro usa `update` no ramo aprovado. A aprovação pelo POST está dentro do veto do POST e precisa também ficar depois da testemunha da PAR. `app/ponto/services/fechamento.py:1416` · `app/ponto/services/fechamento.py:1638` · `app/ponto/services/fechamento.py:2034` · `app/ponto/services/fechamento.py:2088` · `app/ponto/services/fechamento.py:2195` · `app/ponto/models.py:497` · `app/folha/views.py:223` |
| **`RetratoFolha --apply`** — classificação → `update_or_create`. Tela e vigia leem o retrato. | Sim, pelo universo da empresa. Monta as linhas antes de decidir se grava. | Consulta a passagem para a empresa e, se elegível, toma a trava de Empresa e consulta entregue ou paga antes do `update_or_create`. A execução sem `--apply` só monta e mostra o placar. `app/folha/management/commands/lavrar_retrato_folha.py:68` · `app/folha/management/commands/lavrar_retrato_folha.py:75` · `app/folha/management/commands/lavrar_retrato_folha.py:80` · `app/folha/retrato_folha.py:1178` · `app/folha/views_retrato.py:194` · `app/folha/vigia_retido_calado.py:59` |
| **TXT pelo POST** — `gerar_dominio_txt`. | Sim. Recalcula a competência em leitura e usa os objetos dessa resposta para classificar e montar o TXT. Também pode carimbar aprovação. | Antes da apuração e da aprovação, barra empresa entregue ou paga se encontrar passagem elegível, sob a trava de Empresa. A porta chamada em seguida verifica a tentativa genérica; falta o selo com versão e lista de não medidos da PAR. `app/folha/views.py:104` · `app/folha/views.py:133` · `app/folha/views.py:190` · `app/folha/views.py:223` · `app/folha/views.py:245` · `app/folha/views.py:274` · `app/folha/porta_export.py:1393` |
| **TXT pelo comando** — `regerar_txt_dominio`. | Sim, pelos mensais gravados da competência. Salva `ANTERIOR` se houver e escreve `NOVO` em disco antes do teste de identidade. Com `--aplicar`, registra o novo e invalida o anterior. | Toma a trava de Empresa no apply. O teste de identidade e a validação de layout deixam passar uma substituição divergente. Faltam o veto de acervo e a testemunha antes de `NOVO`, inclusive no dry. `app/folha/management/commands/regerar_txt_dominio.py:60` · `app/folha/management/commands/regerar_txt_dominio.py:70` · `app/folha/management/commands/regerar_txt_dominio.py:86` · `app/folha/management/commands/regerar_txt_dominio.py:99` · `app/folha/management/commands/regerar_txt_dominio.py:119` |
| **TXT pelos escritores do modelo** — `ExportacaoDominio.registrar` e `invalidar`. Download usa o conteúdo persistido. | Sim. `registrar` aceita bytes prontos de qualquer competência. `invalidar` muda a vigência sem remontar os valores. | `registrar` calcula hash, consulta existência e cria. `invalidar` exige motivo, é idempotente e salva o vínculo de substituição. Nenhum consulta a passagem, o acervo ou a testemunha da tentativa. `app/folha/models.py:143` · `app/folha/models.py:174` · `app/folha/export.py:668` · `app/folha/views.py:546` |
| **Testemunha `porta_export`** — `medir`, `concluir` e `lavrar`; `estado_da_porta`, `conferir` e `abrir_a_porta` leem o carimbo. | Sim, como leitora de classificação, espelho e lavra. Seus escritores persistem pedido e carimbo em `MetricaSnapshot`. | Já confere se o carimbo pertence à tentativa concluída e tem valor zero. O comparador pode receber períodos vazios quando falta resultado e o laço principal pula os que ficaram fora do TXT. Falta exigir versão e lista explícita de não medidos da PAR antes de liberar. A pendência de HE tem o veto próprio condicionado a `he_pendente_trava_export`. `app/folha/porta_export.py:530` · `app/folha/porta_export.py:595` · `app/folha/porta_export.py:716` · `app/folha/porta_export.py:804` · `app/folha/porta_export.py:1294` · `app/folha/porta_export.py:1420` · `app/folha/porta_export.py:1456` |

A trava de Empresa protege a ordem com os escritores que participam dela. A publicação do lote de holerite marca `publicado_em` sob trava do lote, sem a trava de Empresa nesse caminho. Assim, a releitura dos marcos pelos escritores da volta 3 ainda deixa uma janela entre verificar `paga` e gravar. A ocorrência dessa corrida em produção fica **[nao verificado]**. `app/folha/export.py:599` · `app/ponto/services/fechamento.py:1143` · `app/ponto/services/fechamento.py:1155` · `app/holerite/management/commands/processar_lote_holerite.py:124`

### Pauta

- O comando `pauta_pago_x_devido_exportada` já compara campos monetários do **mensal gravado** com os campos retornados pela leitura. Mostra apenas diferenças, em Pauta-pai e filhas para `dp`, na âncora da competência. Deduplica e revalida o hash do mensal sob trava. A entrada aceita TXT vigente; pago sem TXT fica fora desse comando. A aba de Pautas lê os itens recebidos via `listar_por_aba`. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:107` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:166` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:184` · `app/pautas/services.py:113` · `app/pautas/services.py:334` · `app/pautas/views.py:29`
- O outro produtor é `_pauta_da_competencia`, chamado pelo passivo validado e pela trilha do fechamento. Formata os valores gravados **antes e depois** de uma escrita, com campos movidos, hashes e régua/causa quando fornecidas. Essa trilha serve ao ato de retificação. A Pauta da PAR precisa do contrafactual antes de qualquer escrita. `app/chamados/services/passivo_validado.py:168` · `app/chamados/services/passivo_validado.py:198` · `app/chamados/services/passivo_validado.py:253` · `app/chamados/services/passivo_validado.py:539` · `app/ponto/services/fechamento.py:649` · `app/ponto/services/fechamento.py:1568` · `x_leis.txt:12`
- **Bloqueia** a entrega da 09 para os três casos. O comando atual omite `calcular_devido=True`, então uma empresa guardada devolve o próprio gravado no lado chamado «devido». A entrega pede **gravado, devido antigo e devido com HE por jornada** por rubrica, sobre o mesmo pareamento histórico. Isso distingue o delta da cura do restante da diferença. Forçar a versão 6 na apuração inteira da 09 também mudaria o juiz e a partição. Quando falta resposta, o comando hoje aborta o lote; o contrato pede uma linha na lista DP existente, com motivo, batidas, escala e rubricas sem resposta. Os cinco avisos de 08/10 são simples. Envio e valores de produção ficam **[nao verificado]**. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121` · `app/ponto/services/fechamento.py:802` · `app/ponto/motor_calculo_v2.py:1066` · `app/ponto/motor_calculo_v2.py:2158` · `app/ponto/motor_calculo_v2.py:3377` · `x_casos_e_itens.md:13` · `x_leis.txt:1` · `x_leis.txt:4` · `x_leis.txt:12`
- A comparação geral de toda exportada, os selos adicionais dessa comparação e as projeções por família ficam na fila. A falta da Pauta nominal da 09 e a possibilidade de emitir com valores divergentes ou com caso sem medida entram no pouso pelo PRINCIPIO. `x_casos_e_itens.md:78` · `x_casos_e_itens.md:79` · `CLAUDE.md:162` · `app/folha/porta_export.py:1422`

### Da rubrica até o TXT de 11

No **POST**, o mensal existente serve de entrada para a checagem inicial e para os turnos abertos do carimbo. Os valores das linhas vêm do **mensal recalculado em memória**. No **regerador**, o montador recebe `fechamentos=None` e busca o **mensal gravado**. O download devolve os bytes já registrados. `app/folha/views.py:164` · `app/folha/views.py:190` · `app/folha/views.py:245` · `app/folha/views.py:559` · `app/folha/management/commands/regerar_txt_dominio.py:86` · `app/folha/export.py:823`

| Rubrica | Caminho na cópia |
|---|---|
| **HE 50** | O motor publica `minutos_extra_50` por par. `ResultadoMes` soma os períodos regulares, o fechamento escreve `horas_extras_50` e a lavra lê o mesmo campo do período. Sai pelo evento `hora_extra_diurna`, com a HE50 inteira. `app/ponto/motor_calculo_v2.py:398` · `app/ponto/motor_calculo_v2.py:2158` · `app/ponto/services/fechamento.py:1236` · `app/ponto/services/dia_pago.py:208` · `app/folha/export.py:455` |
| **HE 100** | O motor publica `minutos_extra_100` e distingue a parcela de feriado. O mensal grava total e subconjunto, com a dobra de FT julgada no fechamento. O TXT de 11 emite a normal como total menos feriado em `hora_extra_100_diurna` e o feriado em `hora_extra_feriado_diurna`. FT tem evento próprio. `app/ponto/motor_calculo_v2.py:402` · `app/ponto/motor_calculo_v2.py:2169` · `app/ponto/motor_calculo_v2.py:2198` · `app/ponto/services/fechamento.py:1238` · `app/ponto/services/fechamento.py:1247` · `app/folha/export.py:438` · `app/folha/export.py:456` · `app/folha/export.py:1145` |
| **HE 50 noturna e HE 100 noturna** | `_aplicar_he_noturna` publica os dois subconjuntos, somados no resultado e transportados ao mensal e ao `DiaPago`. O TXT omite eventos separados para esses subconjuntos. A HE já está nas respectivas faixas e o adicional noturno já recebe o noturno trabalhado, inclusive o das extras. `app/ponto/motor_calculo_v2.py:412` · `app/ponto/motor_calculo_v2.py:1213` · `app/ponto/services/fechamento.py:1237` · `app/ponto/services/fechamento.py:1240` · `app/ponto/services/dia_pago.py:209` · `app/folha/export.py:442` |
| **Noturno de relógio e legal** | `_escrever_noturnas` publica os dois minutos no par, segundo a régua. `ResultadoMes.horas_noturnas` soma os **legais**, inclusive FT. Esse é o campo mensal e diário que chega ao evento `adicional_noturno`. O relógio fica no período, sem linha própria. `app/ponto/motor_calculo_v2.py:377` · `app/ponto/motor_calculo_v2.py:1198` · `app/ponto/services/fechamento.py:1234` · `app/ponto/services/dia_pago.py:207` · `app/folha/export.py:461` |
| **Banco** | A passagem publica `contribuicao_banco_min` no par. O saldo mensal é outro campo, produzido pelo Comercial, composto no fechamento e repassado ao ajuste `DiaPago`. O catálogo de eventos que monta o TXT deixa o banco sem linha. `app/ponto/motor_calculo_v2.py:3105` · `app/ponto/motor_calculo_v2.py:4033` · `app/ponto/services/fechamento.py:124` · `app/ponto/services/fechamento.py:1396` · `app/ponto/services/dia_pago.py:388` · `app/folha/export.py:454` |

O montador resolve o código pelo cadastro de rubrica, pula evento de valor zero ou sem mapeamento e escreve registro `10`, em centésimos de hora para rubrica de horas. Os códigos configurados por empresa em produção ficam **[nao verificado]**. A prova de transporte deve conferir também a ausência intencional das linhas de subconjuntos, relógio e banco para evitar duplicar pagamento. `app/folha/export.py:34` · `app/folha/export.py:843` · `app/folha/export.py:1109`

### Versão 7 e custo das leituras

**Versão 7.** Se uma entrada 7 passar a ser a maior aplicável, `versao_para(..., assunto='he')` hoje devolve 7. O `== 6` desliga HE por jornada **e** o caminho de teto/C9 no motor. O mensal perde o sinal de passagem, e o pré-teste dos escritores sem apuração retorna falso antes de carregar os vínculos. O leitor da lista C9 tem `>=` no teste preliminar e volta a depender da resposta falsa do motor. Para uma versão cumulativa, a forma é **`versao_he is not None and versao_he >= VERSAO_HE_POR_JORNADA`**, com a mesma decisão no motor e no pré-teste. Uma versão só do cartório deve ficar fora da seleção do assunto `he`, ou o mesmo horizonte de 11 precisa ser garantido separadamente. Assim um 7 de outro assunto com horizonte anterior também preserva 08–10. `app/ponto/services/cartorio.py:162` · `app/ponto/services/cartorio.py:286` · `app/ponto/motor_calculo_v2.py:899` · `app/ponto/motor_calculo_v2.py:1066` · `app/ponto/services/fechamento.py:1004` · `app/ponto/services/fechamento.py:1920` · `app/ponto/services/teto_na_lista.py:81` · `x_leis.txt:12`

**Contagem estática das consultas novas, excluindo as travas e as leituras que cada porta já fazia.** Uma chamada de `competencia_entregue_ou_paga` faz **4 SQL sem registros de TXT, 5 com registros**. São aprovação, TXT, tranca e holerite, mais a anotação de vigência quando a lista de TXT veio preenchida. O `or` usa o dicionário já carregado. `app/ponto/services/fechamento.py:1888` · `app/ponto/services/fechamento.py:1915` · `app/folha/export.py:700` · `app/folha/models.py:203`

`tem_fatia_com_he_por_jornada` custa **zero SQL** se a versão sai no primeiro teste. Na passagem nova, custa **1–2 por colaborador** já carregado, para vínculos e, quando há candidato, células. Para a **empresa inteira**, são **2–4 SQL**: corte da empresa buscado por PK no universo, IDs, vínculos se houver IDs e células se houver candidatos. Percorrer os dias e construir o motor com `tipo_escala` já carregado ocorre em memória. Uma relação `colab.empresa` que o chamador ainda não carregou acrescenta a leitura da FK. `app/ponto/services/fechamento.py:593` · `app/ponto/services/fechamento.py:1920` · `app/ponto/janelas.py:48` · `app/escala/alimentacao.py:54` · `app/escala/alimentacao.py:144` · `app/escala/alimentacao.py:240` · `app/ponto/motor_calculo_v2.py:4212`

| Porta | Multiplicador na volta 3 |
|---|---|
| **Mensal e lavra pelo fechamento** | Usa a elegibilidade da apuração, sem chamar `tem_fatia…`. O primeiro veto custa **4–5 por colaborador elegível**, inclusive quando barra. Se chegar à reconfirmação, soma outros **4–5**, dando **8–10 por elegível** em competência aberta. A consulta inicial preexistente de exportação ainda lê os marcos por empresa. Dá para evitar o N+1 com a resposta por empresa/competência no trecho em que a trava estiver efetivamente mantida. Leitura pura custa zero nessas duas chamadas. `app/ponto/services/fechamento.py:756` · `app/ponto/services/fechamento.py:1004` · `app/ponto/services/fechamento.py:1155` · `app/ponto/services/fechamento.py:1872` |
| **Retrato de `DiaPago`** | **1–2 por colaborador** que chega à guarda específica, mais **4–5** se elegível. O comando que faz o retrato em lote repete os marcos da mesma empresa em cada chamada elegível e já os consul

[truncado em 20000 de 37681 caracteres]

## 13/12 23:07 · sessao c518c8f4ad2d · LOST-UPDATE-AUSENCIA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar a suíte Django/PostgreSQL, o RED na base e o mutante | onde: app/ponto/views.py:2777

- **H1.** A trilha da aprovação confirmada e os quatro avisos usam o tipo da instância que `decidir` releu sob trava. O callback lê o tipo em memória. `app/ponto/services/ausencia.py:88`, `app/ponto/services/ausencia.py:1201`, `app/ponto/views.py:2873`, `app/ponto/views.py:2879`, `app/ponto/views.py:2885`, `app/ponto/views.py:2889`, `app/ponto/views.py:2947`, `app/ponto/views.py:2955`, `app/ponto/views.py:2959`.
- **H2.** O PK da URL seleciona a instância usada no texto, seja ela a raiz ou uma irmã do evento. `app/ponto/views.py:2841`, `app/ponto/views.py:2873`, `app/ponto/views.py:2933`, `app/ponto/views.py:2947`.
- **H3.** Se o alvo já saiu das abertas quando o grupo é consultado, a view decide só as linhas ainda abertas e responde com a contagem delas, inclusive zero. Os avisos e, quando confirmada, a trilha da aprovação usam a foto inicial do alvo. Se o alvo entrar no laço e a mudança de estado for detectada na releitura, o serviço recusa o ato, a transação desfaz o lote e o aviso fica sem agendamento. `app/ponto/views.py:2842`, `app/ponto/views.py:2866`, `app/ponto/views.py:2893`, `app/ponto/views.py:2934`, `app/ponto/views.py:2942`, `app/ponto/views.py:2963`, `app/ponto/services/ausencia.py:1201`.
- **H4.** Os dois testes cobrem raiz e irmã, com e sem edição intercalada, em datas fixas. Conferem a trilha confirmada, os quatro avisos e o agendamento dos avisos para depois do commit. `app/ponto/tests/test_lost_update_ausencia_c13.py:20`, `app/ponto/tests/test_lost_update_ausencia_c13.py:35`, `app/ponto/tests/test_lost_update_ausencia_c13.py:45`, `app/ponto/tests/test_lost_update_ausencia_c13.py:53`, `app/ponto/tests/test_lost_update_ausencia_c13.py:68`.
- **H5.** A mudança se limita à fonte do tipo. Gate, confirmação, ordem das travas, transação, contagem, momento do aviso e redação seguem pelos caminhos existentes. `app/ponto/views.py:2835`, `app/ponto/views.py:2868`, `app/ponto/views.py:2893`, `app/ponto/views.py:2943`, `app/ponto/views.py:2963`, `app/ponto/services/ausencia.py:75`.

**Censo remanescente.** O uso da foto inicial nas portas individuais fica no caso H3. Os cancelamentos e a edição usam dados do ato relido, e a reversão explícita consulta o status novamente antes de responder. Na reabertura pela submissão PWA, o aviso ao DP e a contagem da resposta ainda usam o intervalo do formulário. Na execução em memória, o formulário informou um dia e a linha reaberta conservou três. O trecho ficou fora da alteração. Ocorrência em produção [nao verificado]. `app/ponto/views.py:2542`, `app/ponto/views.py:2818`, `app/ponto/views.py:2990`, `app/ponto/views.py:3060`, `app/ponto/views.py:2775`, `app/ponto/views.py:2781`, `app/ponto/services/ausencia.py:538`, `app/ponto/services/ausencia.py:1484`.

**RED-CERTO.** Na execução isolada com persistência em memória, passaram os três testes c12 e os dois c13 com a cura. A base e o mutante tiveram as mesmas dez falhas de asserção, sem erros de montagem. Em `test_aprovar_cita_alvo_relido_na_trilha_e_nos_avisos` falharam a trilha e os dois avisos para raiz e irmã. Em `test_rejeitar_cita_alvo_relido_nos_avisos` falharam os dois avisos para ambos os alvos. A foto devolveu `falta` e `Falta injustificada` após a edição para `saida_antecipada` e `Saída antecipada`. Compilação em memória, `git diff --check` e `git apply --check` passaram. Suíte com banco e certificação pelo Code e pelo Opus [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c12.py:55`, `app/ponto/tests/test_lost_update_ausencia_c13.py:64`, `app/ponto/tests/test_lost_update_ausencia_c13.py:79`, `app/ponto/tests/test_lost_update_ausencia_c13.py:83`, `app/ponto/views.py:2873`, `app/ponto/views.py:2947`.

**Mutante.** Remove a seleção da instância relida nas duas portas, deixando `alvo_do_texto` com a foto inicial. `app/ponto/views.py:2866`, `app/ponto/views.py:2873`, `app/ponto/views.py:2942`, `app/ponto/views.py:2947`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2870,8 +2870,6 @@
                 _a4_decidir(_irmao, 'aprovada', por=request.user, request=request,
                             decisor=request.user, aprovada_em=timezone.now(), hora_ini=_ini_p, hora_fim=_fim_p,
                             confirmado=_irmao.pk != a.pk or confirmado)
-                if _irmao.pk == a.pk:
-                    alvo_do_texto = _irmao
                 n += 1
             if confirmado:
                 from core.auditoria import registrar_log
@@ -2944,8 +2942,6 @@
             for _irmao in irmaos:
                 _a4_decidir(_irmao, 'rejeitada', por=request.user, request=request,
                             decisor=request.user, aprovada_em=timezone.now())
-                if _irmao.pk == a.pk:
-                    alvo_do_texto = _irmao
                 n += 1
 
         def avisar():
```

## 13/12 23:01 · sessao 8a2fcec33481 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado 1 | proximo: registrar a lacuna de cobertura, sem abrir obra | onde: app/ponto/services/cxr_na_lista.py:68

O anexo `x_saida_7.txt` registra **96 dias de 11 colaboradores** na competência 12/2026. São 85 dias de 10 pessoas na empresa 2 e 11 dias de uma pessoa na empresa 3. Nos 96, a sonda marcou `beco_real`, `lacuna_da_lavra` e `motor_manteve_estrutura`, com `uniao_observavel=0`. O código confirma a lacuna: `medir` só visita quem tem uma `Batida` na janela e só marca como coberto quem conseguiu ler. A presença dos 96 em telas ou carimbos efetivos de produção fica [nao verificado]. `app/ponto/services/cxr_na_lista.py:62–79`, `app/ponto/services/cxr_na_lista.py:111–133`

### 1. Onde esses dias podem aparecer

| Caminho | Quem entra e o que se vê |
|---|---|
| **Vigia do fio** | O censo de alcance aceita zero batida. Parte dos dias que retêm a folha por `furo_espelho`, nas competências e empresas da rodada. O dia passado sem porta que chega ao beco soma em `fio_morto_alcance` e fica no carimbo por célula, colaborador e data, mesmo acima do limite da lista. O censo antigo exige chamado vivo ligado à célula. Zero batida por si só não exclui, mas o anexo não mostra quais dos 96 tinham esse chamado. `app/folha/fora_da_folha.py:150–169`, `app/chamados/services/vigia_fio.py:319–325`, `app/chamados/services/vigia_fio.py:566–591`, `app/chamados/services/vigia_fio.py:632–633`, `app/chamados/services/vigia_fio.py:704–712`, `app/chamados/management/commands/vigiar_fio_morto.py:299–310` |
| **Alarme de dono ausente** | Um dia listado com dono vazio devolve `(True, None)`. O contador `fio_do_admin_sem_resposta` é para falha da lista na rodada, quando `_dias` fica `None`. Se o dia listado cair na classe `e` sem pergunta viva, o detalhe pode ser `dia_na_lista_dono_nenhum`. Com `ESTRUTURA`, vira `dia_na_lista_dono_estrutura`. Ambos seguem no alcance. O alcance tem esperado zero no carimbo e fica fora das chaves que disparam a saída de alarme do cron. `app/chamados/services/vigia_fio.py:185–216`, `app/chamados/services/vigia_fio.py:686–712`, `app/chamados/management/commands/vigiar_fio_morto.py:85–109` |
| **Lista do DP** | **C12 exclui** quem tem zero batida, pois só mostra itens da lavra. **C5 inclui** dias com veredito lavrado `nunca_bateu`, até ontem e com a guarda de desligamento. O DP pode ver a data, o dono `-` e o link de adesão ou ausência. **C11 admite** quem tem zero batida, mas exige folga não definida, célula indefinida, pergunta viva nas condições do beco e ausência de porta. Com esses insumos, o juiz real devolve **CADASTRO** antes de consultar a CXR. O teste que produz `None` ou `ESTRUTURA` na C11 substitui esse juiz por um `mock`. O enquadramento dos 96 por assinatura fica [nao verificado]. `app/escala/views.py:525–545`, `app/escala/services/cadastro_realidade.py:165–174`, `app/escala/services/cadastro_realidade.py:233–243`, `app/escala/services/cadastro_realidade.py:446–464`, `app/escala/services/cadastro_realidade.py:542–597`, `app/escala/services/cadastro_realidade.py:1091–1103`, `app/ponto/management/commands/e6_oraculo.py:99–111`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:399–434` |
| **Previsto sem batida** | Espelho e cartão conseguem mostrar o dia sem marcação. Quando há furo apurado e nenhuma decisão, a pessoa vê **Em aberto (a decidir)**. A auditoria do DP lista os dias cujo status é `irregular`. Na prévia do TXT, o DP pode ver a pessoa em **Mês vazio**, com nome, código e situação no TXT, sem proposta de horário. Já a pauta de dias em aberto só conta quem **entra** no TXT, então deixa de fora quem está retido. O anexo não traz os status exibidos para os 96. `app/ponto/services/espelho.py:1067–1085`, `app/relatorios/cartao_pela_celula.py:291–312`, `app/relatorios/furos.py:139–171`, `app/folha/previa.py:53–60`, `app/folha/previa.py:95–107`, `app/folha/views.py:788–799`, `app/ponto/services/dias_em_aberto.py:107–119` |
| **Tabuleiro** | No **ESTADO**, quem acompanha a operação vê o total de `fio_morto_alcance` contra o esperado e o universo do carimbo, sem linhas por pessoa. Um dia com zero batida pode contribuir pelo censo de alcance. O diagrama do **Tabuleiro** mostra os papéis dos crons, sem ler dias de colaboradores. `bin/gerar_estado.py:235–243`, `bin/fio_estado.py:165–194`, `app/core/management/commands/gerar_diagrama.py:229–256` |

### 2. O que muda com `ESTRUTURA`

Para DP e colaborador, a troca por `ESTRUTURA` **não cria ação nova**. Onde a lista usa o dono para escolher a porta, a linha muda de “Dono ainda nao lavrado” para “Com o sistema: em cura”, ambas sem link. Na C5, o link de adesão ou ausência independe do dono. Para o vigia, ambos ficam fora da mesa de BATIDA/CADASTRO e, quando entram no detalhe da classe `e`, muda o rótulo. `app/escala/services/cadastro_realidade.py:756–758`, `app/escala/services/cadastro_realidade.py:813–827`, `app/chamados/services/vigia_fio.py:202–208`, `app/chamados/services/vigia_fio.py:686–707`

O efeito demonstrável é de **rótulo e contagem**. O exportador tira o desconto das faltas decididas. O comando que reata perguntas da C11 usa as perguntas e o pai LIMBO na fila, sem decidir pelo `dono_do_dia`. A L-099 destina divergências estruturais à equipe do sistema. Dinheiro errado já exportado ou mudança de chamado atribuível à lacuna dos 96 fica [nao verificado]. `app/folha/export.py:169–181`, `app/folha/export.py:843–855`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54–72`, `app/docs/LEIS.md:124`

### 3. Motivo do recorte e leitores afetados

O motivo escrito é para **lavrar fora do request**: o espelho da frota em duas competências custa caro. A L-040 e o corte registram que a C12 lê a publicação do motor. O relato de `6a5e5ad8` registra a exclusão dos sem batida como achado deixado em fila. Uma justificativa específica para escolher `Batida` como universo em comentário, LEIS, CORTES, LÁPIDES ou no commit citado fica [nao verificado]. `app/ponto/services/cxr_na_lista.py:7–15`, `app/config/crons.py:1910–1918`, `app/docs/LEIS.md:176`, `app/docs/CORTES.md:477`, `app/docs/RELATO-ARQUIVO.md:47393–47400`

Ampliar `medir` muda o denominador e a cobertura da lavra. A cobertura é lida pela **C5, C11 e conciliação de dono por dia**, pela **classificação das sobras na grade** e pelo comando de **férias com batida**, que ainda exige batida apurável no dia. A **C12** lê os itens publicados, então só ganha linha quando o motor publica um item. `app/ponto/services/cxr_na_lista.py:118–148`, `app/escala/services/cadastro_realidade.py:233–243`, `app/escala/services/cadastro_realidade.py:446–464`, `app/escala/services/cadastro_realidade.py:587–597`, `app/escala/services/cadastro_realidade.py:1217–1229`, `app/escala/utils.py:1028–1057`, `app/ferias/management/commands/listar_ferias_com_batida.py:39–57`

### 4. Decisão

**Saída simples na origem, por registro no item existente.** O motor já responde e a lavra deixa uma lacuna real de cobertura. Os 11 colaboradores passam do limiar numérico da ENTRADA-DE-OBRA, mas o efeito demonstrado de lavrar `ESTRUTURA` é diagnóstico e não pede ação nova do DP nem do colaborador. A conclusão para o backlog é **96 dias medidos na sombra, cobertura ausente, classificação direta ESTRUTURA, sem ação humana decorrente demonstrada**. `CLAUDE.md:233–238`, `app/docs/BACKLOG.md:945`, `app/ponto/services/cxr_na_lista.py:165–184`, `app/escala/services/cadastro_realidade.py:813–827`

## 13/12 22:59 · sessao 4aa404e2a801 · LOST-UPDATE-AUSENCIA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar a suite e os dois mutantes com banco | onde: app/ponto/views.py:2876

- **H1** — As três views passam o acréscimo e sua posição. `decidir` compõe a descrição após `_abrir_ato`, preservando o separador, a descrição vazia e a rejeição sem motivo. `app/ponto/views.py:2497`, `:2534`, `:2979`, `app/ponto/services/ausencia.py:1201`, `:1226`.
- **H2** — `decidir` captura `status`, `tipo`, `data`, `data_fim` e `minutos` da linha relida, com o formato anterior. As duas trilhas usam essa captura para `valor_antes` e para o tipo e a data da frase. `app/ponto/services/ausencia.py:1223`, `app/ponto/views.py:2542`, `:2984`.
- **H3** — Removi o parâmetro `descricao` de `decidir`. O censo encontrou zero chamadores que ainda passam a descrição pronta. `app/ponto/services/ausencia.py:1188`, `app/ponto/views.py:86`, `:2497`, `:2534`, `:2979`.
- **H4** — Os três testes intercalam uma edição real entre a leitura da view e a decisão. Conferem a descrição nas três portas e a trilha nos dois cancelamentos, incluindo a mudança de tipo, data, data final e minutos. Também cobrem descrição vazia e preenchida sem edição concorrente. `app/ponto/tests/test_lost_update_ausencia_c12.py:29`, `:55`, `:72`.
- **H5** — A distinção entre cancelar e rejeitar continua a usar a foto quando o chamador deixa a escolha para o serviço. A ordem das travas, as validações, a transição, os avisos e a projeção seguem pelos mesmos caminhos. Os testes fixam a data e a hora. `app/ponto/services/ausencia.py:75`, `:88`, `:1192`, `:1202`, `:1257`, `:1277`, `app/ponto/views.py:2888`, `:2957`, `app/ponto/tests/test_lost_update_ausencia_c12.py:21`.

**Verificação.** Na execução isolada, com substitutos em memória para Django e persistência, a base teve cinco falhas de asserção: três de descrição e duas de `valor_antes`. A c12 passou os três testes. Os mutantes reproduziram, respectivamente, as três e as duas falhas, sem erros de montagem. A compilação em memória e `git apply --check` dos dois patches passaram. Suíte Django/PostgreSQL e certificação pelo Code e pelo Opus [não verificado]. `app/ponto/tests/test_lost_update_ausencia_c12.py:55`, `:69`, `:91`, `:98`, `:102`.

**Achado remanescente da c5.** Pelo anexo, a aprovação e a rejeição individuais deixaram de passar a instância `a` do alvo à decisão do grupo. A trilha da aprovação confirmada ainda usa `a.tipo`, e os avisos das duas portas ainda usam `a.get_tipo_display()`. Uma edição intercalada pode, portanto, deixar o tipo antigo nesses textos. O trecho ficou fora da cura c12. Reprodução com banco [não verificado]. `app/ponto/views.py:2834`, `:2869`, `:2876`, `:2882`, `:2886`, `:2926`, `:2941`, `:2949`, `:2953`.

**Mutante 1 — descrição pela foto**

Lê `texto_atual` antes de `_abrir_ato`. `test_rejeitar_lote_compoe_descricao_relida` e os dois testes de cancelamento falham porque a descrição guarda `texto velho` no lugar de `texto fresco`. `app/ponto/tests/test_lost_update_ausencia_c12.py:55`, `:92`, `:98`, `:102`.

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1197,6 +1197,7 @@
     dados_do_gate_na_foto = (ausencia.tipo, ausencia.documento.name, ausencia.registrado_por_id)
     if veredito not in ('aprovada', 'rejeitada'):
         raise TransicaoInvalida('Veredito invalido: %r.' % veredito)
+    texto_atual = ausencia.descricao or ''
     _abrir_ato(ausencia)
     _recusar_derivada_de_ferias(ausencia)
     if editar_periodo:
@@ -1225,7 +1226,6 @@
                                  'data_fim': str(ausencia.data_fim), 'minutos': ausencia.minutos}
     descricao = None
     if acrescimo_descricao is not None:
-        texto_atual = ausencia.descricao or ''
         if antepor_descricao:
             descricao = acrescimo_descricao + texto_atual
         else:
```

**Mutante 2 — `valor_antes` pela foto**

Captura `_antes_do_ato` antes de `_abrir_ato`. `test_cancelar_lote_usa_descricao_e_trilha_relidas` e `test_cancelar_individual_usa_descricao_e_trilha_relidas` falham porque `valor_antes` registra `falta`, as datas antigas e `480` minutos, em vez de `saida_antecipada`, da nova data com fim vazio e de `45` minutos. `app/ponto/tests/test_lost_update_ausencia_c12.py:78`, `:94`, `:98`, `:102`.

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1197,6 +1197,9 @@
     dados_do_gate_na_foto = (ausencia.tipo, ausencia.documento.name, ausencia.registrado_por_id)
     if veredito not in ('aprovada', 'rejeitada'):
         raise TransicaoInvalida('Veredito invalido: %r.' % veredito)
+    if cancelar and veredito == 'rejeitada':
+        ausencia._antes_do_ato = {'status': ausencia.status, 'tipo': ausencia.tipo, 'data': str(ausencia.data),
+                                 'data_fim': str(ausencia.data_fim), 'minutos': ausencia.minutos}
     _abrir_ato(ausencia)
     _recusar_derivada_de_ferias(ausencia)
     if editar_periodo:
@@ -1220,9 +1223,6 @@
         _validar_periodo(ausencia, hora_ini, hora_fim)
         _antes_periodo = {'hora_ini': ausencia.hora_ini.strftime('%H:%M') if ausencia.hora_ini else None,
                           'hora_fim': ausencia.hora_fim.strftime('%H:%M') if ausencia.hora_fim else None}
-    if cancelar and veredito == 'rejeitada':
-        ausencia._antes_do_ato = {'status': ausencia.status, 'tipo': ausencia.tipo, 'data': str(ausencia.data),
-                                 'data_fim': str(ausencia.data_fim), 'minutos': ausencia.minutos}
     descricao = None
     if acrescimo_descricao is not None:
         texto_atual = ausencia.descricao or ''
```

## 13/12 22:54 · sessao 849164353867 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado 1 | proximo: tratar a lacuna de dono no aviso existente e medir o impacto ainda indeterminado | onde: app/ponto/services/cxr_na_lista.py:68

A régua exige **10 colaboradores com efeito errado ou dinheiro errado já exportado**, além de verificar se o sistema já resolve o caso e se cadastro ou aviso bastam. Abaixo, «dias» são pares **colaborador × dia**, salvo na leitura histórica, que publica também datas distintas. Os três itens da sonda 134 saíram com `sem_exportacao` na cópia. Isso representa ausência de registro de exportação no recorte consultado. O valor que teria saído e a situação em produção ficam [nao verificado]. `CLAUDE.md:233–238`, `x_saida_134.txt:3–29`, `app/folha/export.py:668–705`.

## 1 e 2. Medição e entrada de obra

### COBPARC-AUSENCIA-CALA-DOIS-JUIZES

- **Efeito e limite.** **0 colaboradores e 0 dias** mudaram a retenção na comparação feita. Ficaram **22 dias de 12 a 18 colaboradores distintos** sem resposta sobre o efeito de cadastrar as horas. Dos 22 dias, em **12** o juiz do furo acusou e em **10** também calou. Todos os 22 já estavam na lista do DP. O intervalo de pessoas decorre da falta de identificadores para deduplicar entre meses. O total de efeito após preencher o período é [nao verificado]. `x_saida_134.txt:3–11`, `app/colaboradores/models.py:321`.
- **O que a sonda conta.** `cobparc` compara a causa devolvida por `pergunta_no_app.retencao` para os chamados ativos elegíveis do mesmo dia. A segunda chamada troca `_coberto_por_ausencia` por um predicado que só aceita ausência integral. O código real também cala a parcial sem período, enquanto `_celula_furada` deixa a parcial para a lâmpada. A retenção consulta a lista do DP **antes** da cobertura, o que explica como os juízes podem divergir sem mudar a resposta final. A sonda manteve a ata e as perguntas do app fixas. O efeito de preencher início e fim, relavrar a ata e voltar a julgar os marcos ficou [nao verificado]. `app/chamados/services/pergunta_no_app.py:164–196`, `app/chamados/services/materializacao.py:60–87`, `app/chamados/juizes.py:525–560`, `app/ponto/services/cartorio.py:424–455`.
- **Saída — cadastro pela lista do DP.** A origem já encaminha a parcial sem período como cadastro e valida o par de horas quando ele é informado. O dado sustenta conferir os 22 dias nessa lista e preencher apenas os períodos documentados. Para abrir obra, falta demonstrar efeito errado depois dessa correção ou em algum caminho que deixe de encaminhar o dia. `app/ponto/services/cartorio.py:433–455`, `app/ponto/services/ausencia.py:1040–1071`, `x_saida_134.txt:3–11`, `CLAUDE.md:233–238`.

### RETRATADA-CONVERSA-E-REABRIR

- **Efeito e limite.** **0 colaboradores e 0 dias** com ato errado comprovado. Na empresa 2 ficaram **19 atos indeterminados**, em **14 dias de 6 a 9 colaboradores distintos**. Novembro tem 16 atos de estoque, em 11 dias de 6 pessoas. Dezembro tem 3 atos sem estado histórico comprovado, em 3 dias de 3 pessoas. Há ainda **1 pergunta elegível hoje**, de **1 pessoa em 1 dia**, na empresa 2 em novembro. É exposição atual. As cinco combinações com universo vazio ficam sem medida de efeito. `x_saida_134.txt:12–20`.
- **O que a sonda conta.** `retratada` chama `batidas_apuraveis` e `recusa_batida_retratada`. Para a elegibilidade atual, combina a resposta com texto, `pergunta_sem_lastro_ou_viva` e a exclusão terminal, os critérios do seletor e da escrita. Para o efeito histórico, exige ato novo com foto e evidência de que a batida já estava retratada no instante do ato. Conversa sem episódio preservado no nascimento e ato de estoque sem estado naquele instante ficam [nao verificado]. `app/ponto/turnos.py:3001–3026`, `app/chamados/services/fio.py:2114–2128`, `app/chamados/juizes.py:1997–2002`, `app/chamados/services/disputa_emissao.py:1730–1750`, `x_saida_134.txt:12–20`.
- **Saída — lista ao DP para verificar o caso elegível.** A porta do fato já recusa a retratada. A emissão ainda tem o ramo de conversa sem dia, e o seletor da correção ainda pode devolver a linha elegível observada. Se for preciso impedir a oferta, a guarda cabe nesses chamadores. Para fechar a medição histórica ou abrir obra, faltam o episódio no nascimento das conversas e o estado da batida nos atos indeterminados. `app/chamados/services/fio.py:2114–2128`, `app/chamados/services/disputa_emissao.py:434–462`, `app/chamados/juizes.py:1997–2002`, `x_saida_134.txt:13–14`, `CLAUDE.md:233–238`.

### JUSTIFICATIVA-ADMIN-FORA-DA-PORTA

- **Efeito e limite.** **0 colaboradores e 0 dias** com efeito atribuível ao Admin comprovado. Ficaram **392 aprovações em 392 dias de 148 a 203 colaboradores distintos** com procedência indeterminada. As três empresas tiveram universo vazio em dezembro. A falta de trilha canônica, por si só, deixa a origem da aprovação [nao verificado]. `x_saida_134.txt:21–29`, `app/colaboradores/models.py:321`.
- **O que a sonda conta.** `justificativa` cruza a aprovação atual, o registro de inclusão ou mudança de status no Admin e os carimbos da porta. Para contar efeito, exige uma aprovação atribuível ao Admin, uma lavra anterior à edição e `invalidar_fechamento(..., somente_leitura=True)` positivo. Essa função conta projeções que seriam invalidadas. A leitura da origem viva testa retenção e reconciliação, com a cerca do ato ainda por demonstrar. Aprovações depois sobrescritas, efeito efetivo no chamado e diferença em dinheiro ficam [nao verificado]. `app/ponto/services/fechamento.py:1963–2007`, `app/chamados/reconciliador.py:433–442`, `x_saida_134.txt:21–29`.
- **Saída — aviso para aprovar pela porta do DP.** A aprovação do DP já invalida o fechamento, encerra a origem e registra a aprovação. O Admin ainda permite edição, e o `AusenciaAdmin` oferece o precedente de restringir a escrita na origem. Para decidir obra pelo passivo, falta atribuir as gravações ao Admin e provar a consequência de cada uma. `app/ponto/admin.py:18–22`, `app/ponto/admin.py:37–45`, `app/ponto/services/justificativa.py:226–251`, `CLAUDE.md:233–238`.

### CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA

- **Efeito comprovado.** Em dezembro, **11 colaboradores em 96 dias** chegaram ao beco sem dono pela lavra. Com leitura direta do motor, o juiz devolveu **ESTRUTURA** nos 96 dias. São **10 colaboradores e 85 dias** na empresa 2 e **1 colaborador e 11 dias** na empresa 3. Para o positivo que a sonda publica, **ganhar dono CADASTRO**, foram **0 colaboradores e 0 dias**. O universo trimestral foi de **98 pessoas distintas e 2.780 dias previstos** nas três empresas. `x_saida_7.txt:3–23`, `app/ponto/management/commands/e6_oraculo.py:182–195`.
- **O que a sonda conta.** O `bloco_7` transcrito parte dos dias previstos de colaboradores sem nenhuma `Batida` na janela. Cruza `censo_alcance` com `cxr_lavrado` e, no beco retido sem porta, compara `InsumosDoDono.dono` sem motor com a resposta via `espelho_do_colab`. `medir` só inclui colaboradores com batida na competência, e `cxr_lavrado` devolve `None` para competência sem cobertura. O teste do motor fica restrito aos becos selecionados. Valor exportado e efeito fora desse recorte ficam [nao verificado]. `app/ponto/services/cxr_na_lista.py:47–79`, `app/ponto/services/cxr_na_lista.py:165–185`, `app/chamados/services/vigia_fio.py:571–590`, `app/ponto/management/commands/e6_oraculo.py:182–195`, `x_saida_7.txt:12–23`.
- **Saída — aviso de cobertura pelo vigia.** O motor já dá o dono estrutural. A lacuna está na entrada da lavra e atingiu 11 pessoas, passando a régua numérica **para perda de classificação**. O zero em CADASTRO fecha a hipótese de pendência cadastral omitida no recorte. Para decidir obra de cobertura, falta provar se o aviso existente atende esses 96 dias ou se a falta do dono lavrado deixou trabalho sem encaminhamento. `app/ponto/services/cxr_na_lista.py:68–79`, `app/ponto/services/cxr_na_lista.py:165–184`, `app/escala/services/cadastro_realidade.py:1180–1190`, `x_saida_7.txt:14–23`, `CLAUDE.md:233–238`.

### REATAR-ESCREVE-EM-DIA-TRANCADO

- **Leitura atual.** `x_saida_5` devolveu **universo vazio** nas nove combinações e nos três totais por empresa. Colaboradores e dias com efeito ficam **[nao verificado]**. O `bloco_5` transcrito seleciona com `perguntas_orfas_reatavies`, deriva o destino, lê `dias_trancados` e consulta `resolvedora_valida` ou as condições que precedem o carimbo C1. Conta exposição das órfãs elegíveis hoje. A escrita efetiva e perguntas já materializadas ou reatadas ficam fora desse número. `x_saida_5.txt:3–14`, `app/chamados/reconciliador.py:1842–1863`, `app/chamados/reconciliador.py:1913–1925`, `app/chamados/juizes.py:1161–1166`, `app/chamados/juizes.py:2563`.
- **Histórico.** `x_saida_5h` trouxe **0 pessoas, 0 datas e 0 pares pessoa-dia** em `certo`, `incerto`, `teto_rastreavel` e `trancado_hoje_C7`, nas sete empresas de setembro a dezembro, com contador de erros vazio. `medir` busca vestígios de religação, rechaveamento, carimbo C1 e criação ou renascimento C2. A prova forte cruza o dia e o carimbo com o intervalo do `PeriodoFechado`, usando `dias_trancados` ou `_admin_tocou_os_dias_depois`. A saída não informa quantos períodos e vestígios brutos foram encontrados. Uma nova tranca sobrescreve as datas da linha do período, e o teste de toque posterior ao fechamento pode incluir toque posterior ao próprio ato. O total histórico real fica [nao verificado]. `x_saida_5h.txt:3–31`, `app/ponto/models.py:924–953`, `app/ponto/services/fechamento.py:1706–1725`, `app/chamados/juizes.py:1161–1166`, `app/chamados/juizes.py:1413–1435`.
- **Saída — decisão pendente.** C7 já cala por leitura. A reata mantém o caminho HIST antigo fora do alcance novo, e C1 pode chegar ao carimbo após o teste de vitalidade. A cerca do HIST protege a competência **entregue**. A proteção pedida para **dia trancado** cabe na origem da escrita, por classe. Cadastro ou aviso simples não barram esse ato. Para decidir obra ou fechar, faltam os atos efetivos com a tranca e os toques reconstruídos no instante da escrita, ou prova de dinheiro errado exportado. `app/chamados/reconciliador.py:906–924`, `app/chamados/reconciliador.py:1942–2017`, `app/chamados/reconciliador.py:398–419`, `app/chamados/services/fio.py:1732–1757`, `CLAUDE.md:233–238`.

A correspondência entre os `bloco_5` e `bloco_7` transcritos e os arquivos avulsos identificados pelos hashes dos cabeçalhos ficou [nao verificado]. As contagens acima usam as saídas fornecidas e as funções da cópia citadas em cada item.

## 3. Sonda 6

O custo visível no código está nas repetições. A preparação abre `CargaDaTarefa` mensal só para localizar o teto, embora essa carga também consulte cadastro, perguntas, decisões, passivo, fila, lavra e trancas. Depois, cada `(dia, instante)` abre uma nova carga. Em cada uma, `consulta_do_app` percorre as perguntas candidatas de cada colaborador, mesmo quando só interessa saber se determinados IDs estão nas pendentes. A tarefa ainda pode consultar a oferta do calendário quando fica sem rota. A publicação original só ocorre depois de todo o bloco. A divisão dos 90 minutos entre essas etapas ficou [nao verificado]. `app/chamados/services/tarefa_do_dia.py:563–606`, `app/chamados/services/tarefa_do_dia.py:708–767`, `app/chamados/services/pergunta_no_app.py:45–79`, `app/colaboradores/services/calendario.py:218–264`.

O script abaixo usa a carga de janela para localizar o teto, restringe a entrada da consulta real do app aos IDs procurados e executa a tarefa real uma vez por colaborador, dia e instante. Mantém as leituras antes, no teto, depois e no `agora` anterior ao teto. Publica cada empresa e competência assim que termina, em uma única transação de leitura. O orçamento de leitura é de 27 minutos e cortes aparecem como `[nao verificado]`. A conclusão de todo o universo em menos de 30 minutos é [nao verificado]. `app/ponto/turnos.py:3304–3348`, `app/ponto/turnos.py:3401–3407`, `app/ponto/services/cartorio.py:945–956`, `app/chamados/services/pergunta_no_app.py:45–79`, `app/chamados/juizes.py:1343–1367`, `app/chamados/services/tarefa_do_dia.py:1185–1206`, `app/chamados/services/tarefa_do_dia.py:1235–1251`.

```python
import sys

sys.dont_write_bytecode = True

import logging
import re
import signal
from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager, redirect_stderr, redirect_stdout
from datetime import timedelta
from functools import lru_cache
from time import monotonic
from unittest.mock import patch

from django.db import DatabaseError, connection, connections, transaction
from django.utils import timezone

from chamados import juizes
from chamados.models import PerguntaDisputa
from chamados.services.pergunta_no_app import consulta_do_app
from chamados.services.tarefa_do_dia import (
    _casar_teto, _lampadas_do_dia, _pos_da_pergunta, _posicoes,
    carga_da_tarefa, porta_da_tarefa, tarefa_do_dia,
)
from chamados.services.vigia_fio import _em_operacao
from colaboradores.queries import empresas_visiveis
from escala.services.leitor_celula import grade_da_celula
from ponto.janelas import janela_fechamento
from ponto.marcos import marco_vencido
from ponto.services.cartorio import TETO_MARCO_MIN
from ponto.turnos import CargaDaJanela

ITEM = "C6-TETO-MARCO-PENDENTE"
NV = "[nao verificado]"
ANO, MESES = 2026, (10, 11, 12)
MICROSSEGUNDO = timedelta(microseconds=1)
AGORA = timezone.now()


class FalhaDeLeitura(BaseException):
    pass


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def proteger_sql(executar, sql, params, many, contexto):
    if contexto["connection"].alias != connection.alias:
        raise FalhaDeLeitura("outra_conexao")
    if many or not re.match(r"^\s*(SELECT|WITH|SHOW|SAVEPOINT|RELEASE|ROLLBACK)\b", sql, re.I):
        raise FalhaDeLeitura("comando_recusado")
    if re.search(r"\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b|\bFOR\s+(?:KEY\s+)?SHARE\b", sql, re.I):
        raise FalhaDeLeitura("trava_de_linha_recusada")
    try:
        return executar(sql, params, many, contexto)
    except DatabaseError as erro:
        causa = erro.__cause__
        estado = getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)
        raise FalhaDeLeitura("prazo_sql" if estado == "57014" else "falha_sql") from erro


def expirou(*_):
    raise FalhaDeLeitura("prazo_global")


@contextmanager
def prazo(limite):
    restante = limite - monotonic()
    if restante <= 0:
        expirou()
    anterior = signal.signal(signal.SIGALRM, expirou)
    try:
        signal.setitimer(signal.ITIMER_REAL, restante)
        yield
    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)


@lru_cache(maxsize=1)
def usuario_sistema_lido():
    from django.contrib.auth.models import User

    return User.objects.only("pk").get(username="sistema")


def falha_interna(logger, operacao, erro, **_):
    if (logger, operacao) != ("chamados.materializacao", "tipo_marco_divergente"):
        raise FalhaDeLeitura("falha_interna_de_leitura") from erro


def pendentes_alvo(colab, instante, ids):
    # pergunta_no_app.py:45–79. Recorta o queryset antes da leitura do C6.
    mapear = juizes.um_colaborador_por_identidade
    primeira_chamada = True

    def mapear_alvos(perguntas, *args, **kwargs):
        nonlocal primeira_chamada
        if primeira_chamada:
            primeira_chamada = False
            perguntas = perguntas.filter(pk__in=ids)
        return mapear(perguntas, *args, **kwargs)

    with patch.object(juizes, "um_colaborador_por_identidade", mapear_alvos):
        return {p.pk for p in consulta_do_app(colab, agora=instante)["pendentes"]}


def medir(empresa, mes):
    ini, fim = janela_fechamento(mes, ANO, empresa)
    perguntas = list(PerguntaDisputa.objects.filter(
        disputa__colaborador__empresa_id=empresa.pk,
        conversa=False,
        data_evento__range=(ini, fim),
        motivo__in=juizes.MARCO_DA_PERGUNTA,
    ).select_related("disputa__colaborador__empresa", "celula").order_by("pk"))
    if not perguntas:
        return {}, {}, {}

    colabs = {p.disputa.colaborador_id: p.disputa.colaborador for p in perguntas}
    janela = CargaDaJanela(colabs.values(), ini, fim)
    grades, nominais = {}, {}
    agendas, alvos_app = defaultdict(list), defaultdict(set)
    pendencias, pessoas, saidas = {}, {}, {}

    for p in perguntas:
        cid, dia = p.disputa.colaborador_id, p.data_evento
        if cid not in grades:
            celulas = {d: c for (_, d), c in janela.celulas_de(cid, ini, fim).items()}
            grade = grade_da_celula(
                colabs[cid], ini, fim, celulas=celulas, escalas=janela.vinculos_de(cid),
            )
            grades[cid] = {d["data"]: d for d in grade["dias"]}
        if (cid, dia) not in nominais:
            posicoes = _posicoes(_lampadas_do_dia(grades[cid].get(dia)))
            nominais[cid, dia] = _casar_teto(posicoes, janela.marcos_com_teto(cid, dia, AGORA))

        flags = saidas[p.pk] = set()
        pessoas[p.pk] = cid
        papeis = juizes.fato_do_marco_no_espelho(p, ler_lampada=True)
        if not papeis:
            flags.add("sem_papel_lavrado_na_pergunta")
        elif any(m["acesa"] is None and not m["luz"] for m in papeis):
            flags.add("papel_indeterminado_na_ata_atual")

        pos = _pos_da_pergunta(p)
        nominal = nominais[cid, dia].get(pos)
        if nominal is None:
            flags.add("sem_teto_comprovado")
            continue
        teto = nominal[0] + timedelta(minutes=TETO_MARCO_MIN)
        pedidos = [
            ("antes", teto - MICROSSEGUNDO),
            ("no_teto", teto),
            ("depois", teto + MICROSSEGUNDO),
        ]
        if not marco_vencido(dia, None, None, AGORA, instante=teto):
            pedidos.append(("agora_antes", AGORA))
        for rotulo, instante in pedidos:
            if instante > AGORA:
                flags.add(rotulo + "_instante_futuro")
                continue
            agendas[dia, instante].append((p.pk, cid, rotulo, pos))
            alvos_app[cid, instante].add(p.pk)

    for (dia, instante), pedidos in sorted(agendas.items()):
        ids = {cid for _, cid, _, _ in pedidos}
        carga = carga_da_tarefa([colabs[cid] for cid in sorted(ids)], dia, dia, instante)
        tarefas = {}
        for pk, cid, rotulo, pos in pedidos:
            if (cid, instante) not in pendencias:
                pendencias[cid, instante] = pendentes_alvo(
                    colabs[cid], instante, alvos_app[cid, instante],
                )
            if cid not in tarefas:
                tarefa = tarefa_do_dia(colabs[cid], dia, instante, carga=carga)
                porta = porta_da_tarefa(tarefa) or {}
                alvos = porta.get("alvos") or ([porta["alvo"]] if "alvo" in porta else [])
                tarefas[cid] = tarefa, {a.get("consulta", {}).get("pergunta_id") for a in alvos}

            tarefa, alvos_admin = tarefas[cid]
            alvo_app = pk in pendencias[cid, instante]
            alvo_admin = pk in alvos_admin
            instancia = any(
                linha["instancia"] == pos and linha["pergunta_id"] == pk and linha["acoes"]
                for linha in tarefa["instancias"]
            )
            flags = saidas[pk]
            if tarefa.get("nao_sei"):
                flags.add(rotulo + "_tarefa_indeterminada")
            elif not instancia:
                flags.add(rotulo + "_sem_acao_nominal_na_tarefa")
            if instancia:
                flags.add(rotulo + "_acao_nominal_na_tarefa")
            if alvo_app:
                flags.add(rotulo + "_oferta_app")
            if alvo_admin:
                flags.add(rotulo + "_alvo_admin")
            if not alvo_app and not alvo_admin:
                flags.add(rotulo + "_sem_oferta_comprovada")

    por_unidade, por_colab, positivos = Counter(), defaultdict(set), set()
    for pk, flags in saidas.items():
        cid = pessoas[pk]
        positivo = bool({"agora_antes_oferta_app", "agora_antes_alvo_admin"} & fla

[truncado em 20000 de 24084 caracteres]

## 13/12 22:53 · sessao aec2c9325e97 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: executar o RED-CERTO no Code, fechar Pauta/TXT e medir 11/12 | onde: app/ponto/tests/test_par_pelo_turno_v6_volta2.py:363

A cópia aplica a versão HE 6 à classe exata `Motor12x36ComEscala`, no ciclo `12x36`, a partir da competência empresarial 11/2026. O fechamento e o espelho passaram a transportar a competência do ato. O cartório continua imprimindo pela versão 5 na borda de 21/10. `app/core/regua_cct.py:428` · `app/ponto/motor_calculo_v2.py:902` · `app/ponto/services/fechamento.py:974` · `app/ponto/services/espelho.py:1158` · `app/ponto/tests/test_o219_versao_da_regra.py:84`

| Caso e etiqueta | Resultado |
|---|---|
| L-097 e split legado · `compatibilidade_temporaria` | Na sonda isolada, a base interrompeu a consulta antes de `vigentes()` e falhou ao receber período sem `particao_do_par`. A candidata chamou `vigentes()`, distinguiu `{}` de `None` e delegou o split legado. A foto voltou a chamar o carregador sem argumento. As duas fixtures expõem o leitor real. Bateria Django dos 48 erros e cinco falhas L-097 [nao verificado]. `app/ponto/motor_calculo_v2.py:1224,1678` · `app/ponto/tests/test_feriado_l097_c11.py:254` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:251` |
| Porta, O219 e catraca · `regra_vigente` | Base **10/62**, candidata **9/55**, com **9/109** ocorrências. O mutante de segundo despacho levou a contagem a **10/56**. Passaram **43 testes da catraca** em execução host com `unittest.TestCase` no lugar de `SimpleTestCase` e **22 selos O219** com as funções puras carregadas da fonte. O selo O219 que usa `freezegun` ficou [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:33,132,497` · `app/ponto/tests/test_o219_versao_da_regra.py:84,206` |
| C38 · `compatibilidade_temporaria` e `regra_vigente` | O controle agora roda em outubro com a expectativa original. A v6 verifica as seis combinações de borda e feriado, com **HE120/120** no segundo par comum quando ele herda o dia. O vão de **345 min** tem prova separada pela saída julgada. Execução Django [nao verificado]. `app/ponto/tests/test_par_pelo_turno_fronteira.py:473` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:108,161` |
| P12 e O85 · `regra_vigente` | Com DNA alimentado diretamente, o juiz fechou os dois pares de P12 em 12 e 13/11 e atribuiu o `02–06` de O85 a 12/11. A leitura encontrou um caminho de alteração dos insumos da fixture ao salvar a vigência. Fixei as células declaradas como editadas e acrescentei asserções de insumos, IDs, dia, regular/FT e composição antes dos totais. P12 cobra uma foto por passagem no fechamento e na testemunha. O85 verifica também as marcas que a passada órfã recebeu. O ponto efetivo da divergência original pela porta Django, a renovação `T240/HE0/G30 → T270/HE30/G0` e a lavra do O85 uma vez no dia 12 ficam [nao verificado]. `app/escala/signals.py:34` · `app/ponto/portas/celula.py:330` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:280,363,491` |
| Par disjunto e pausa · `regra_vigente` e `compatibilidade_temporaria` | O teste da fatia real cobra `08–10` e `14–18` em 11/v6, com **T120/HE0** e **T240/HE50 120**. Outubro e Comercial cobram só `14–18`, com **T240/HE0**. Execução na main e na candidata [nao verificado]. Na sonda isolada, o adaptador da base omitiu a pausa de 10 min. A candidata transportou os dois instantes e a origem da ata e valorou **0 min de gozo**. A pausa válida de 30 min conservou **30 min de gozo**. O desconto único no trabalhado e no noturno recebeu teste pela apuração [nao verificado]. `app/ponto/tests/test_ata_com_par_disjunto.py:92` · `app/ponto/adaptador_motor.py:87` · `app/ponto/turnos.py:572` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:197` |
| Dinheiro e cobertura · `regra_vigente` | O C9 cobra **T540/N420** de relógio, **intra60** e **dobra 0→480**. Foram preservados os gabaritos **C37 HE120/240** e **banco 244 min**. O Plano B conta o dia-pessoa pelos papéis dos pares publicados e deduplica o dia. O controle de ata vazia e o contador legado estão nos testes. Mensal, `DiaPago`, calculador e comando [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:67,176,316,438` · `app/ponto/management/commands/plano_b_no_dinheiro.py:87,174` |
| Acervo e POST do TXT · `regra_vigente` | Acrescentei os vetos da passagem elegível ao mensal, à lavra avulsa, ao retrato de `DiaPago`, à ata, ao `RetratoFolha --apply` e ao POST do TXT. Os testes fotografam os quatro gravados, o ajuste e o TXT vigente. A proteção foi aplicada à passagem elegível de 11 em diante. A execução da matriz e a serialização com a publicação concorrente do holerite ficam [nao verificado]. `app/ponto/services/fechamento.py:1004,1155` · `app/ponto/services/dia_pago.py:574` · `app/ponto/services/cartorio.py:1295` · `app/folha/management/commands/lavrar_retrato_folha.py:80` · `app/folha/views.py:133` · `app/ponto/tests/test_par_pelo_turno_acervo.py:158,194` |

**Bloqueios para o pouso** [nao verificado]

1. **Inteira e RED-CERTO.** Os 20 arquivos Python alterados compilaram em memória. O runner Django parou na importação de `django.core`, e Ruff e mypy estavam indisponíveis. As quatro correções estáticas estão na origem. A inteira, os controles da main pela porta real e a morte dos demais mutantes ficam [nao verificado]. `app/manage.py:11` · `app/ponto/motor_calculo_v2.py:2851,2871,3098` · `app/ponto/services/fechamento.py:974` · `app/core/tests/test_contract_esmeril.py:22` · `app/core/tests/test_contract_mypy.py:19`
2. **Pauta e TXT.** Ficaram pendentes a Pauta de devido × gravado por rubrica, a testemunha da tentativa vigente, o transporte das rubricas pela lavra e o bloqueio por falta de medida. O POST ainda monta o TXT com a leitura recalculada. As portas diretas de registro e regeração estão em arquivos fora da lista autorizada desta volta. `app/ponto/services/fechamento.py:649` · `app/folha/views.py:190,245` · `app/folha/porta_export.py:1393,1456` · `app/folha/models.py:174` · `app/folha/management/commands/regerar_txt_dominio.py:123`
3. **Impacto L-110.** O antes, depois e delta de **HE50, HE100, HE noturna por faixa, noturno de relógio e legal, e banco**, por empresa e colaborador, em **11 e 12**, ficam [nao verificado]. Os gabaritos transpostos continuam condicionais ao grupo, à partição, à decisão e ao destino financeiro. `x_gabarito_e_limites_do_motor.md:31–48` · `x_casos_e_itens.md:26–41` · `app/docs/LEIS.md:138,159`

### Mutantes

Cada `diff --git` abaixo é um mutante independente para `git apply --unidiff-zero` a partir da raiz. Todos passaram por `git apply --check`. Os hunks representam a obrigação removida ou invertida. A execução financeira dos mutantes fica [nao verificado]. `app/docs/LEIS.md:159`

**Carregador, leitores legados, despacho, competência e impressão**

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1682 +1682 @@
-            self._carregar_decisoes_he()
+            self._carregar_decisoes_he(colaborador_id)
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1708 +1708 @@
-                    em_transacao = (hasattr(self, '_colab_da_foto_he')
+                    em_transacao = (self.he_por_jornada
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1224 +1224 @@
-        particao = getattr(periodo, 'particao_do_par', None)
+        particao = periodo.particao_do_par
diff --git a/app/ponto/tests/test_feriado_l097_c11.py b/app/ponto/tests/test_feriado_l097_c11.py
--- a/app/ponto/tests/test_feriado_l097_c11.py
+++ b/app/ponto/tests/test_feriado_l097_c11.py
@@ -256 +255,0 @@
-                pendencias_publicadas_por_dia=pendencias_publicadas_por_dia,
diff --git a/app/ponto/tests/test_razao_sobra_c11_sem_banco.py b/app/ponto/tests/test_razao_sobra_c11_sem_banco.py
--- a/app/ponto/tests/test_razao_sobra_c11_sem_banco.py
+++ b/app/ponto/tests/test_razao_sobra_c11_sem_banco.py
@@ -252 +251,0 @@
-                                pendencias_publicadas_por_dia=pendencias_publicadas_por_dia,
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1063,0 +1064 @@
+        turnos_de_batidas(self.remover_duplicatas(lote), te, marcos_por_dia=mpd)
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -306 +306 @@
-        ano, mes = fim.year, fim.month
+        ano, mes = data.year, data.month
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -902 +902 @@
-        if type(self) is Motor12x36ComEscala and getattr(tipo_escala, 'tipo_ciclo', None) == '12x36':
+        if isinstance(self, Motor12x36) and getattr(tipo_escala, 'tipo_ciclo', None) == '12x36':
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -902 +902 @@
-        if type(self) is Motor12x36ComEscala and getattr(tipo_escala, 'tipo_ciclo', None) == '12x36':
+        if type(self) is Motor12x36ComEscala:
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -309 +309 @@
-                  if horizonte <= comp and (assunto == 'he' or v != VERSAO_HE_POR_JORNADA)]
+                  if horizonte <= comp]
```

**Feriado inclusivo, saída financeira no vão, foto por fatia ou tardia, reuso no O85 e perda do par disjunto**

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2915 +2915 @@
-                            self.he_por_jornada and _gap_h == 6 and self.eh_feriado(_prev_dj)):
+                            False):
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2934 +2934 @@
-            _prev_fim = localizar(saida_julgada) if saida_julgada else None
+            _prev_fim = self._saida_efetiva(entrada_local, localizar(saida_julgada))[0] if saida_julgada else None
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -348 +348 @@
-            if isinstance(motor, MotorBase) and motor.he_por_jornada and foto_he is Ellipsis:
+            if isinstance(motor, MotorBase) and motor.he_por_jornada:
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -348,2 +347,0 @@
-            if isinstance(motor, MotorBase) and motor.he_por_jornada and foto_he is Ellipsis:
-                foto_he = motor._foto_decisoes_he(colab.pk)
@@ -389,2 +386,0 @@
-                                if juiz.he_por_jornada and foto_he is Ellipsis:
-                                    foto_he = juiz._foto_decisoes_he(colab.pk)
@@ -404,0 +401,2 @@
+            if isinstance(motor, MotorBase) and motor.he_por_jornada and foto_he is Ellipsis:
+                foto_he = motor._foto_decisoes_he(colab.pk)
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1071 +1071 @@
-                _bat_orfas = [b for b in _bat_orfas if b.pk not in marcas_he]
+                pass
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -635 +635 @@
-        return periodos_de_turnos(turnos, preservar_veredito=True)
+        return _periodos_pelo_marco(motor, batidas, periodos_de_turnos(turnos, preservar_veredito=True))
```

**Perda da pausa curta, retirada do piso, desconto duplo, dobra cheia e contagem do Plano B**

```diff
diff --git a/app/ponto/adaptador_motor.py b/app/ponto/adaptador_motor.py
--- a/app/ponto/adaptador_motor.py
+++ b/app/ponto/adaptador_motor.py
@@ -87 +87 @@
-            intervalos[e_ts] = (pausas_batidas_do_turno(t) if preservar_veredito
+            intervalos[e_ts] = ([p for p in pausas_batidas_do_turno(t) if p[:2] in intervalos_do_turno(t)] if preservar_veredito
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -574,2 +574 @@
-    return [(a, z) for a, z, _declarada in pausas
-            if (z - a).total_seconds() >= PISO_INTERVALO_SEGUNDOS]
+    return [(a, z) for a, z, _declarada in pausas]
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2154 +2154 @@
-        periodo.minutos_trabalhados = _medir_trechos((*base, *cauda))
+        periodo.minutos_trabalhados = _medir_trechos((*base, *cauda)) - _medir_trechos(pausas)
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2196 +2196 @@
-            partes.append((base, p.minutos_intrajornada_indenizada, p.minutos_extra_100_noturna))
+            partes.append((base, 0, p.minutos_extra_100_noturna))
diff --git a/app/ponto/management/commands/plano_b_no_dinheiro.py b/app/ponto/management/commands/plano_b_no_dinheiro.py
--- a/app/ponto/management/commands/plano_b_no_dinheiro.py
+++ b/app/ponto/management/commands/plano_b_no_dinheiro.py
@@ -174 +174 @@
-        bom = total['_dias_pelo_marco'] + len(dias_explicados)
+        bom = total['_dias_pelo_marco']
diff --git a/app/ponto/management/commands/plano_b_no_dinheiro.py b/app/ponto/management/commands/plano_b_no_dinheiro.py
--- a/app/ponto/management/commands/plano_b_no_dinheiro.py
+++ b/app/ponto/management/commands/plano_b_no_dinheiro.py
@@ -73 +73 @@
-        dias_explicados = set()
+        dias_explicados = []
@@ -95 +95 @@
-                        dias_explicados.update(
+                        dias_explicados.extend(
```

**Acervo restrito à guarda, acervo restrito à exportação, escrita avulsa e regressões de Ruff/mypy**

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1915,0 +1916,2 @@
+    if (mes, ano) not in GUARDA_COMPETENCIA:
+        return False
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1917 +1917 @@
-    return marcos['exportada'] or marcos['paga']
+    return marcos['exportada']
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1004 +1004 @@
-        passagem_he = bool(colab.empresa_id and getattr(_ap, 'tem_he_por_jornada', False))
+        passagem_he = bool(not somente_leitura and colab.empresa_id and getattr(_ap, 'tem_he_por_jornada', False))
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2851 +2851 @@
-        _prev_fim = _prev_par = _prev_identidade = None
+        _prev_fim = _prev_par = None
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -983 +983 @@
-            motor = _gmc(colab, fatia_ini, competencia_he=competencia_he,
+            motor = _gmc(colab, fatia_ini, competencia_he=inicio.date(),
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2871 +2870,0 @@
-        self._veredito_em_calculo: Optional[tuple] = None
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3098 +3098 @@
-            grupos: dict[datetime.date, list[PeriodoCalculo]] = {}
+            grupos = {}
```

_3214 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
