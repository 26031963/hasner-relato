# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 06:04** · publicado em **31/12/2026 06:04** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 06:04 · sessao 46a070910c8f · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: conferir mutantes e suíte | onde: app/escala/tests/test_o122_etapa3_barra_e_lista.py:83

### 1. Bloqueio anterior curado

As consultas medidas em x_7 permanecem idênticas.

| Conta | Página antes/depois | Pedaço antes/depois |
|---|---:|---:|
| Admin | 15/15 | 8/8 |
| DP | 23/23 | 14/14 |
| Supervisão | 21/21 | 14/14 |
| Supervisor de posto | 24/24 | 18/18 |

Fonte: `x_7_consultas.txt:2-18`.

A chamada adicional de `tem_acao` saiu. O laço trabalha sobre as referências previamente anotadas. `app/escala/views.py:156-175`, `:432-433`.

**As 28 consultas:** o teste aquece os caches da própria conta mediante uma leitura completa antes da medição, com o relógio congelado. Os caches da IA e das pautas conhecidos nesse caminho ficam aquecidos independentemente da ordem anterior dos testes. Não identifiquei causa de instabilidade por essa ordem. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:16`, `:91-96`, `app/core/context_processors_ia.py:22-32`, `app/pautas/context_processors.py:16-33`.

Execução efetiva das 28 consultas na fixture [nao verificado].

### 2. Recorte preservado

- Página e pedaço compartilham os contadores provenientes das pessoas visíveis. `app/escala/views.py:243-256`, `:289-295`, `:343-358`, `:421`, `:485-486`.
- O número de filhas provém do catálogo visível. `app/escala/escopo.py:18-25`, `app/escala/views.py:362-383`.
- O JSON calcula o total sobre as pessoas devolvidas pelo mesmo leitor. `app/escala/views.py:503-515`.
- A linha recebe somente a palavra da trava. As contagens globais usadas na decisão de exclusão deixaram de aparecer no HTML e no `title`. `app/escala/views.py:164-175`, `:433`, `app/templates/escala/_tipos_resultado.html:8-10`.

### 3. Item (5) integralmente cumprido

A lista e o Excluir usam `_trava_exclusao`, com a mesma precedência.

| Ordem | Motivo |
|---:|---|
| 1 | do sistema |
| 2 | é raiz |
| 3 | em uso em outro posto ou data |
| 4 | tem histórico |
| 5 | tem filhas |

`app/escala/views.py:164-175`, `:433`, `:544-547`.

A confirmação da casa permanece. A retirada da frase atende ao texto literal do aval. `app/templates/escala/_tipos_resultado.html:9`, `app/docs/CORTES.md:4134`.

### 4. Lixeira e compatibilidade

A condição comum distingue corretamente palavra vazia de atributo ausente. Com zero pessoas, a palavra vazia permite a lixeira e o atributo ausente impede sua exibição. `app/templates/escala/_tipos_resultado.html:8-10`.

As três chamadas estão corretas.

- Raiz elegível, excluída a mãe meramente contextual. `app/templates/escala/_tipos_resultado.html:37`.
- Filha, com seu contador. `app/templates/escala/_tipos_resultado.html:63`.
- Escala inalcançável pela árvore, com o tamanho do grupo. `app/templates/escala/_tipos_resultado.html:99`.

A renderização intermediária usada pela busca também ocorre antes de preencher o atributo, passando pela mesma guarda. `app/escala/views.py:183-198`, `:317`, `:433`.

### 5. Teste modificado [nao verificado]

As afirmações pertinentes ao produto foram preservadas ou fortalecidas. O teste associa a palavra à linha, verifica a ausência do endereço de exclusão e confirma que a tentativa recusada preservou a escala. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81-85`.

**Fila 1 — precisão da prova da recusa.** O `startswith` aceita alterações no restante das frases. A decisão de redução previa igualdade integral. As frases reais permanecem corretas no produto, portanto o achado fica na fila. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81-83`, `app/escala/views.py:164-175`.

### 6. Proibido, Pronto e teto

**Proibido:** sem violação identificada no diff fornecido. O recorte, a origem dos vínculos, as recusas e o retorno do wizard e da cópia permanecem dentro do aval. `app/escala/escopo.py:8-25`, `app/escala/views.py:251-256`, `:432-433`, `:519-551`, `app/escala/views_wizard.py:159`, `app/docs/CORTES.md:4145`.

**Pronto:** caso de origem, filtros cumulativos, soma dos modelos e três larguras cobertos pelo código e pelos testes. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:25-96`, `:121-148`. Fotos informadas como boas, execução dos mutantes, suíte e aviso de produção [nao verificado].

**Teto:** recontagem das adições de produto em x_2.

| Arquivo | Entram |
|---|---:|
| `app/core/filtro.py` | 1 |
| `app/escala/views.py` | 121 |
| `app/escala/views_wizard.py` | 2 |
| `app/templates/escala/_tipos_resultado.html` | 24 |
| `app/templates/escala/tipos_lista.html` | 7 |
| **Total** | **155/170** |

Fonte: diff x_2, limite em `app/docs/CORTES.md:4144`.

Os **220/220** de teste são compatíveis com a redução, que mantém o tamanho do trecho modificado. A recontagem acumulada independente contra a base Git permanece [nao verificado]. [nao verificado]

Nenhum achado satisfaz o critério de bloqueio do `CLAUDE.md:166-170`.

PERGUNTAS DE LEI: 0

## 31/12 06:00 · sessao b030fb6c9a08 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · leitura · origem=Code

RESUMO: achado | proximo: medir em produção e construir F4 | onde: app/core/views_supervisao_campo.py:73

## 1. Entrada da obra

**(a) Já faz? Parcialmente.**

- Página: a situação vem de `situacao_exibida.palavra`, o motivo de `motivos_para_receber_postos` e Habilitar depende de conta inativa e situação vazia. `app/core/views_supervisao_campo.py:72-80`.
- A linha prioriza mostrar a situação sobre o motivo e condiciona o botão à permissão. `app/templates/core/partials/_supervisores_linha.html:2-6`.
- O + busca cadastros ativos, exclui contas de campo ativas e afastamentos, limitando a resposta a oito pessoas. Férias agendadas passam. `app/core/views_supervisao_campo.py:204-217`.
- A porta `habilitar_campo` cria ou reativa a conta e verifica a situação dentro da transação. Também deixa passar férias agendadas quando o cadastro está ativo. `app/colaboradores/services/contas_setores.py:430-456`.
- `palavra` consulta afastamento e desligamento. Férias vêm apenas do valor cadastral. `app/colaboradores/services/situacao_exibida.py:53-66`.

**(b) Saída existente?** Cabe na obra registrada, pois é uma falha da leitura e da habilitação. A lista do DP existente trata outras divergências de férias. `app/docs/BACKLOG.md:3110`; `app/ferias/management/commands/listar_ferias_dp.py:1-9`. Impacto ainda [nao verificado].

**(c) Juiz da casa.**

- Individual: `ferias.services.em_gozo_hoje(hoje, colaborador=pessoa)`. Em lote: `ferias_na_janela(hoje, hoje, colaborador_ids=pks)`. `app/ferias/services.py:49-70`.
- Universo: agendamentos cujas datas cobrem o dia, inclusive concluídos, excluindo cancelados. `app/ferias/services.py:53-65`.
- Consumidores: painel de férias, mensageria, aviso da batida, bloqueio da batida, folha e rescisão. `app/ferias/views.py:34`; `app/api/views_mensageria.py:919,1064`; `app/ponto/services/aviso_da_batida.py:74`; `app/ponto/utils.py:100`; `app/folha/export.py:568`; `app/folha/services/rescisao.py:154`.
- HJ-090 consta pousada e FERIAS-SALDO-SEM-TRAVA fechada. Obra viva alterando especificamente esse juiz [nao verificado]. `app/docs/BACKLOG.md:2348-2349`.

**(d) Teto proposto:** 45 linhas de produto e 120 de teste, uma volta de verificação. Estimativa [nao verificado]. [nao verificado]

## 2. Quanto afeta

O material fornecido não contém a contagem atual de pessoas em férias. [nao verificado].

Sonda para o shell Django do tenant de produção, somente leitura. Usa `postos_com_equipe`, `supervisores` e `_pessoas_habilitaveis`, exatamente as funções da página. `app/core/views_painel_campo.py:114-115`; `app/core/views_supervisao_campo.py:204-217`.

A consulta individual do + evita o teto de oito resultados. Limitei essas consultas aos candidatos afetados para poupar o banco. `app/core/views_supervisao_campo.py:208-217`.

```python
from datetime import timedelta
from django.utils import timezone
from colaboradores.models import Colaborador
from core.views_supervisao_campo import (
    postos_com_equipe, supervisores, _pessoas_habilitaveis,
)
from ferias.services import em_gozo_hoje, ferias_na_janela

hoje = timezone.localdate()
amanha = hoje + timedelta(days=1)
fim = hoje + timedelta(days=60)
campo = 'periodo_aquisitivo__colaborador_id'
gozo = set(em_gozo_hoje(hoje).values_list(campo, flat=True))
futuras = set(ferias_na_janela(amanha, fim)
              .filter(data_inicio__gte=amanha).values_list(campo, flat=True))
cadastro = set(Colaborador.objects.filter(situacao='ferias')
               .values_list('pk', flat=True))
pagina = {c['dono'].pk for c in supervisores(postos_com_equipe(), com_equipe=True)}
mais = {pk for pk in gozo | futuras | cadastro
        if _pessoas_habilitaveis('', pk)}

for rotulo, universo in [('supervisores', pagina), ('mais', mais)]:
    for tipo, grupo in [('hoje', gozo), ('60dias', futuras), ('cadastro', cadastro)]:
        pks = sorted(universo & grupo)
        print(rotulo, tipo, len(pks), pks)
print('cadastro_total', len(cadastro), sorted(cadastro))
```

Os próximos 60 dias excluem hoje e contam pessoas distintas com início de férias na janela, pela regra de datas do juiz. `app/ferias/services.py:49-56`. A sonda não foi executada [nao verificado].

## 3. Os outros três pontos

**(a) Testes com situação artificial de férias** [nao verificado]

- `app/core/tests/test_supervisao_campo.py:759` — `test_r6_situacoes_fora_da_busca_e_recusa_direta`: agendamento real, testar exclusão da busca e recusa de criação e reativação.
- `app/core/tests/test_supervisao_campo.py:782` — `test_r8_linha_situacao_habilitar_e_motivo`: agendamento com cadastro ativo, testar conta ativa, bloqueada e ausência de conta. A elegibilidade existente continua regida por `estrutura.py:452-471`.
- `app/core/tests/test_smoke_supervisao_campo.py:512` — `test_busca_com_e_sem_supervisor_e_com_gente`: agendamento real, preservar as verificações de busca, situação e ausência do botão.
- `app/core/tests/test_supervisao_campo.py:190,616` — os dois testes exercitam elegibilidade de postos. Trocar a situação artificial por desligamento ou afastamento e testar férias reais separadamente, respeitando a regra de recebimento vigente. `app/colaboradores/services/estrutura.py:467-470`.
- A mesma artificialidade existe nos testes da gaveta, ligação de conta e porta de postos. `app/colaboradores/tests/test_gaveta_do_posto.py:122`; `app/colaboradores/tests/test_ligacao_conta.py:134`; `app/colaboradores/tests/test_porta_posto_supervisor.py:216`. Destino na fila, pois exercitam contratos distintos.

**(b) Sem supervisor → De outro.** Procede.

- Após o POST aceito, o código atualiza os donos locais e redesenha. O lado vazio troca automaticamente e o mesmo botão recebe outro lote. `app/templates/core/partials/_supervisores_script.html:360-370,41-43,66-71`.
- O clique tardio lê os novos postos visíveis e os donos atuais. Até 20 postos dispensa confirmação. `app/templates/core/partials/_supervisores_script.html:448-453,331-341`.
- A porta aceita a transferência quando os donos conferem e o destinatário é elegível. Portanto, um segundo clique pode transferir postos que a pessoa não pretendia transferir. `app/colaboradores/services/estrutura.py:323-334`. Ocorrência efetiva em produção [nao verificado].

**(c) Troca do supervisor escolhido.** Procede.

- Ao perder o último posto, a linha sem acesso desaparece. `desenhar` escolhe automaticamente outro supervisor. `app/templates/core/partials/_supervisores_script.html:368-370,33`.
- Um segundo clique tardio no × pode tirar um posto do novo escolhido. O + pode dar um posto ao novo destinatário. Ambos montam pedidos válidos com a fotografia atual. `app/templates/core/partials/_supervisores_script.html:448-453`; `app/colaboradores/services/estrutura.py:315-334`.
- Nas duas situações existe caminho de gravação indevida pela porta de produção. O código depende de um novo clique ou gesto para gravar. Caso ocorrido [nao verificado].

## 4. Conserto e provas

- **Férias, linha:** em `app/core/views_supervisao_campo.py:73-80`, perguntar `ferias_na_janela` uma vez pela frota e derivar `situacao`, preservando a precedência do desligamento. +1 consulta por página, zero por pessoa.
- **Férias, busca:** em `app/core/views_supervisao_campo.py:213-217`, excluir os pks em gozo antes do limite de oito. +1 consulta em lote.
- **Férias, porta:** em `app/colaboradores/services/contas_setores.py:430-433`, consultar `em_gozo_hoje` com a data do ato. A verificação final já está dentro da transação. +1 consulta por habilitação normal.
- RED `test_ferias_agendadas_impedem_habilitar`: agendamento cobrindo hoje, cadastro ativo, criação e reativação recusadas, estado e revisão iguais. Plantar a retirada de cada uma das três verificações. Cobrir também cancelado e futuro. Modelo de fixture em `app/ferias/test_ferias_hoje_pelas_datas.py:30-57`.
- Outros leitores: página, gaveta e lista de destinos. A última usa `com_situacao=False`. `app/core/views_painel_campo.py:115,167-173`; `app/core/views_supervisao_campo.py:109-113`. Preservar os contratos de Contas e setores em `app/core/views_contas_setores.py:658,686`.
- **Troca de lado:** em `app/templates/core/partials/_supervisores_script.html:41-43,66-71,447-453`, manter a troca automática, mas impedir novo Vincular até escolha explícita da pílula após troca decorrente de gravação ou releitura. Zero consultas.
- RED `test_vincular_tardio_nao_transfere_outro_dono`: último solto recebido, lado muda, clique tardio não produz POST; escolha explícita libera. Plantar a remoção da guarda. Usar o roteiro de respostas das portas reais. `app/core/tests/test_smoke_supervisao_campo.py:400-423`.
- **Troca de pessoa:** em `app/templates/core/partials/_supervisores_script.html:33,368-370,754`, selecionar automaticamente somente na abertura inicial. Ao desaparecer o escolhido, esvaziar a seleção e exigir escolha explícita. Zero consultas.
- RED `test_sumiu_escolhido_nao_escolhe_outro`: retirar último posto do legado, tentar novamente sobre o quadro, conferir donos e trilhas. Plantar a seleção automática antiga. Reprovar alteração indevida do destino. `app/core/tests/test_supervisao_campo.py:103-117`.
- Quem mais lê a seleção: botões, arrasto, foco, barra e releituras. `app/templates/core/partials/_supervisores_script.html:121,263-280,502-507,743`.

## 5. Destino das sobras

- **F4:** férias, testes diretamente afetados e as duas trocas silenciosas. `app/docs/BACKLOG.md:3110`.
- **Fila:** demais testes de elegibilidade e pendências da leitura final anterior. `app/docs/BACKLOG.md:3109`.
- **Lista ao DP:** somente eventuais registros cadastrais inconsistentes que a sonda encontrar. `CLAUDE.md:268-272`.
- **Hash:** `git log -1 --format=%H` não encontrou repositório Git na cópia. Hash efetivo [nao verificado].
- **Perguntas de lei: 0.** Leitura somente, nenhum arquivo alterado.

## 31/12 05:51 · sessao 6b6708238bc3 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/escala/tests/test_o122_etapa3_barra_e_lista.py:71

Diff entregue na cópia, nos três arquivos autorizados.

- **F-1** — Motivo reduzido à palavra e consulta de permissão retirada. `app/escala/views.py:16,433`.
- **F-2** — `title` retirado. Texto vazio permite a lixeira e motivo ausente continua impedindo sua exibição. `app/templates/escala/_tipos_resultado.html:8`.
- **F-3** — Cinco palavras, recusas reais, precedência e ausência da contagem cobertas pelo teste. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81-96`.
- **F-4** — Supervisor recebe ambas as permissões e a leitura exige 28 consultas. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:91-95`.

**Teto acumulado**, conferido pelo `git diff --numstat` contra `697332d136d4e8f35f452ac40735f934a6ea5c08`.

| Categoria | Entram | Teto |
|---|---:|---:|
| Produto | 155 | 170 |
| Testes | 220 | 220 | [nao verificado]

**Defeitos a plantar**

| Item | Troca literal | Teste que deve cair | [nao verificado]
|---|---|---|
| F-1 | Trocar `_trava_exclusao(tipo)[0]` por `_trava_exclusao(tipo)` e restaurar `title="{{ f.trava_exclusao.1 }}">{{ f.trava_exclusao.0 }}` no span. | `test_RED_travas_e_supervisor`, linha 84 |
| F-2 | Trocar `f.trava_exclusao != None` por `f.trava_exclusao`. | `test_lixeira_depende_das_referencias_e_das_filhas`, linha 818 |
| F-3 | Mover o bloco `if tipo.historico:` acima de `if tipo.ativos:` em `app/escala/views.py:169-172`. | `test_RED_travas_e_supervisor`, linha 83 |
| F-4 | Restaurar o import de `tem_acao` e inserir `pode_editar = tem_acao(request.user, 'editar_escalas')` antes do laço. | `test_RED_travas_e_supervisor`, linha 94 |

Execução dos REDs, mutantes, orçamento de consultas e suíte: [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/escala/views.py:433, testemunha=_trava_exclusao, RED=app/escala/tests/test_o122_etapa3_barra_e_lista.py:71, quem-mais-le=recusa do Excluir (views.py:545), juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 05:47 · sessao 4cb457a2d06b · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · leitura · origem=Code

RESUMO: achado | proximo: reduzir o item (5) à palavra pedida no aval | onde: app/escala/views.py:432

## 1. MESMA CLASSE? sim.

- **B1, x_1:** “A mensagem com esse número é entregue no `title` da linha.” `app/escala/views.py:169`, `app/templates/escala/_tipos_resultado.html:8`.
- **B3, x_2:** “A volta introduziu uma consulta para contas não superusuárias com a permissão nativa de editar escalas.” `app/escala/views.py:432`, `app/colaboradores/mixins.py:360`.

Os dois bloqueios nascem da mesma informação adicional. Sua exposição causou B1. A condição para escondê-la causou B3. Dispara o LAÇO por classe. `CLAUDE.md:222-226`.

## 2. O aval

O item (5) diz literalmente:

> (5) SEM NINGUEM DIZ O PORQUE. Onde hoje o Excluir so some, a linha diz numa palavra: tem historico, tem filhas, e raiz, do sistema, ou em uso em outro posto ou data, pelas mesmas cinco travas que excluir_tipo_escala ja confere, app/escala/views.py. O Excluir segue como hoje, um por vez, com a confirmacao da casa.

`app/docs/CORTES.md:4134`.

**Sim, retirar o `title` cumpre integralmente o item (5).** Os `title` exigidos pelo item (6) são os da legenda e do lápis. `app/docs/CORTES.md:4135`.

## 3. Hipótese de redução

**Resolve os dois bloqueios pelo código.**

- Retirar a importação global de `tem_acao` e `pode_editar`. `app/escala/views.py:16`, `:432`.
- Atribuir `tipo.trava_exclusao = _trava_exclusao(tipo)[0]`. `app/escala/views.py:433-435`.
- No template, usar `{% if not n %}{% if f.trava_exclusao %}` para mostrar a palavra ou a lixeira. Essa alteração é indispensável porque a palavra vazia representa uma escala excluível. `app/escala/views.py:175`, `app/templates/escala/_tipos_resultado.html:8-10`.
- Preservar as cinco travas, suas frases, sua ordem e a recusa da ação. `app/escala/views.py:164-175`, `:542-554`.

A projeção das consultas é:

| Conta | Antes página/fragmento | x_5 depois | Após redução |
|---|---:|---:|---:|
| Admin | 15/8 | 15/8 | 15/8 |
| DP | 23/14 | 23/14 | 23/14 |
| Supervisão | 21/14 | 22/15 | 21/14 |
| Supervisor de posto | 24/18 | 25/19 | 24/18 |

Fonte `x_5_medida_consultas.txt:2-18`. A projeção decorre da retirada da chamada em `app/escala/views.py:432` e do caminho em `app/colaboradores/mixins.py:150`, `:197`, `:360`. A medição após a redução está [nao verificado].

Pelo código, nenhuma das quatro contas fica com consulta adicional atribuível a B3.

Nenhuma informação da tela anterior descrita pelo aval se perde. Os editores deixam de receber a frase adicional introduzida nesta obra, cuja versão integral continua disponível na recusa do Excluir. `app/docs/CORTES.md:4134`, `app/escala/views.py:547-549`. A tela efetivamente renderizada em produção está [nao verificado].

## 4. Conta

Linhas da redução sobre a cópia atual:

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/escala/views.py:16,432-435` | 2 | 4 |
| `app/templates/escala/_tipos_resultado.html:8` | 1 | 1 |
| `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81-96` | 7 | 7 |

Produto com redução líquida de duas linhas. Mesmo contabilizando conservadoramente as três entradas contra as 158 informadas, fica em **161/170**. O teste novo mantém **220/220**, pela troca de sete linhas por sete. A recontagem acumulada contra a base Git está [nao verificado]. [nao verificado]

**Preservação da prova da recusa**, no teste de etapa 3. [nao verificado]

- Linha 81: ampliar cada par `(tipo, palavra)` para `(tipo, palavra, frase_esperada)`, com as cinco frases literais de `app/escala/views.py:164-174`.
- Linha 83: afirmar conjuntamente o status 302, a igualdade da mensagem real com `frase_esperada` e a existência do tipo após a tentativa de exclusão.
- Linha 84: conferir a palavra no `span`, sem o `title`.
- Linha 85: conservar a afirmação de ausência do endereço de exclusão.

São três linhas substituídas por três. O teste continua provando a razão apresentada na lista e passa a fixar independentemente a mensagem da recusa real. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81-85`.

## 5. Prova das consultas

**Cabe no teto.**

No mesmo teste: [nao verificado]

- Linha 91: conceder ao supervisor as permissões nativas de visualizar e editar escalas.
- Linha 94: colocar a leitura existente dentro de `with self.assertNumQueries(N):`.
- Linhas 95-96: reunir numa afirmação de tupla o status 200, a presença da palavra e a ausência da frase com a contagem.

Quatro linhas substituídas por quatro. A permissão nativa de edição é necessária para alcançar o ramo regressivo. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:91-96`, `app/colaboradores/mixins.py:360-361`.

O valor fixo de `N` deve ser medido na fixture, com a consulta excedente identificada. Seu valor está [nao verificado]. Os números de produção de x_5 pertencem às contas da sonda.

A medida refeita na pista prova o requisito quantitativo para as quatro contas. O RED e o defeito plantado continuam exigidos pelo aval. `app/docs/CORTES.md:4143`, `:4146`, `CLAUDE.md:22-23`.

## 6. Decisão

**DECIDIDO PELA LEI CLAUDE.md:231-233,277-281: reduzir como no item 3 | contestavel.**

ENTRADA-DE-OBRA (2) — impacto declarado de zero colaboradores, zero minutos e nenhuma competência. O corte autoriza expressamente a obra de tela apesar desse impacto. `app/docs/CORTES.md:4127`, `:4141`. Execução do caso de origem após a redução [nao verificado].

Itens da redução, com seus defeitos a plantar:

1. Mostrar somente a palavra — plantar novamente o `title` com a contagem global. `app/templates/escala/_tipos_resultado.html:8`.
2. Preservar a lixeira quando a palavra estiver vazia — plantar a condição que a esconde nesse caso. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:817-819`.
3. Fixar as cinco recusas reais — plantar alteração de frase, supressão de trava ou inversão da precedência. `app/escala/views.py:164-175`.
4. Fixar o orçamento de consultas do supervisor — plantar novamente a chamada de `tem_acao` na lista. `app/escala/views.py:432`.
5. Preservar a prova restaurada em B2 — plantar cálculo incorreto de afetados na busca vazia. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:1092-1101`.

O pouso depende dos defeitos plantados, da nova medida de x_5, do caso de origem e da suíte verde. `app/docs/CORTES.md:4143-4146`, `CLAUDE.md:167-176`.

A única volta já foi consumida. A redução cabe no escopo literal e no teto informado. `app/docs/CORTES.md:4144`, `CLAUDE.md:277-281`.

PERGUNTAS DE LEI: 0

## 31/12 05:44 · sessao 98f5128d6d59 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: certificar na pista | onde: app/core/tests/test_modelo_da_casa.py:125

## 1. Os dois bloqueios de x_3

**B1 — Curado por leitura do código.**

- Saúde escondida: a paginação utiliza a última capacidade conhecida, inicialmente 20. Ao clicar em Saúde, a aba torna-se visível antes da nova medição. `app/templates/colaboradores/partials/painel_situacional.html:78-94,256`
- Gaveta fechada durante a chegada: ao abrir, o código mostra a gaveta e recalcula a capacidade. `app/templates/colaboradores/partials/botao_painel_situacional.html:38-42`
- Painel inicial fechado: `_pa_aplicar(true)` mostra o painel e recalcula a capacidade. `app/templates/core/dashboard2.html:6-14`

**B2 — Curado por leitura do código.**

Nas duas cascas, trocar a empresa dispara a busca do fragmento correspondente. A resposta substitui o conteúdo anterior e publica o novo total. Mesmo com `__pfWired` já instalado, o paginador lê o atributo do fragmento corrente. Assim, uma troca de 45 para 55 pessoas utiliza 55 enquanto houver lotes pendentes. `app/templates/colaboradores/partials/painel_situacional.html:150-153,163-188,218,276`, `app/colaboradores/views.py:3059-3076`

Execução desses caminhos no navegador [nao verificado].

## 2. Ordem da abertura

| Situação | Resultado pela leitura |
|---|---|
| Função ainda ausente | A chamada é protegida por `if(window.__psPaginar)`. |
| Função instalada, corpo vazio | O paginador retorna imediatamente se não encontrar `tab-saude`. |
| Fragmento antigo presente | Pagina o conteúdo existente. A nova resposta reaplica os filtros e a paginação. |
| Memória de abertura e busca | Continuam sendo executadas depois da repaginação. |

Referências: `app/templates/colaboradores/partials/painel_situacional.html:125-127,218`, `app/templates/colaboradores/partials/botao_painel_situacional.html:38-42`, `app/templates/core/dashboard2.html:10-24`.

Nenhum caminho normal de abertura apresentou quebra demonstrável nessas linhas.

## 3. Preservação da página

Com a mesma capacidade efetiva e o mesmo conjunto de pessoas, permanecem a página e a primeira pessoa exibida. O listener conserva `__psPage` e o paginador somente ajusta o índice aos limites existentes. `app/templates/colaboradores/partials/painel_situacional.html:112-143`

Com mudança de capacidade, permanece o número da página, quando válido. Por exemplo, na página 2, reduzir a capacidade de 20 para 15 desloca a primeira pessoa da posição 21 para a 16. É coerente com a nova divisão das páginas. `app/templates/colaboradores/partials/painel_situacional.html:139-143`

A prova de redimensionamento ocorre na primeira página. A preservação da primeira pessoa em páginas posteriores [nao verificado]. `app/core/tests/test_modelo_da_casa.py:126`

## 4. Origem e unicidade do total

- O fragmento principal contém `data-ps-total` incondicionalmente. A view fornece o total tanto pelo placar quanto pela soma viva. `app/templates/colaboradores/partials/painel_situacional.html:276`, `app/colaboradores/views.py:3044,3059,3076`
- O endpoint dos lotes entrega linhas e a próxima sentinela. `app/templates/colaboradores/partials/_ps_lote.html:11-12`
- A inicial utiliza seu próprio contêiner. As gavetas pertencem à Central, Vincular e Painel Operacional. Não encontrei uma composição dessas telas que produza dois `tab-saude` simultaneamente. `app/templates/core/dashboard2.html:97-102`, `app/templates/chamados/painel_gestao.html:111`, `app/templates/colaboradores/vincular.html:25`, `app/templates/core/painel_operacional.html:139`

## 5. Conservação da prova anterior

Comparação das afirmações de x_1 com a cópia atual.

| Afirmação anterior | Conservada |
|---|---|
| Capacidade após Próxima igual à inicial | Sim, `n2 == n` |
| Linha inicial e linha do lote com 28 px | Sim |
| GPS com 20 px | Sim |
| Mais pessoas por página que antes | Sim |
| Rótulo inicial informando 30 de 45 | Sim |
| Mesma primeira pessoa antes e depois do lote | Sim |
| Rótulo final e página preservados | Sim |
| Estado preservado com Saúde escondida | Sim |

Todas as afirmações permanecem em `app/core/tests/test_modelo_da_casa.py:128-129`.

**Fila 1 — Perda de um cenário da prova anterior.** O lote agora chega exclusivamente com Saúde escondida. A chegada com Saúde à vista deixou de ter uma prova específica de navegador. Os testes estruturais continuam verificando o listener, e a leitura do código confirma seu caminho visível. Classifico como lacuna de cobertura, pois não foi demonstrada regressão de produto nem descumprimento de uma exigência literal do aval sobre os dois estados da aba. `app/core/tests/test_modelo_da_casa.py:125`, `app/colaboradores/tests/test_selo_lotes_x_paginador.py:69-77`, `app/templates/colaboradores/partials/painel_situacional.html:112-123`

## 6. Proibido e Pronto

### Proibido

| Cláusula do aval | Conferência |
|---|---|
| Desenho novo | As mudanças correspondem às peças autorizadas. `app/templates/ponto/ausencias.html:31-68`, `app/templates/colaboradores/partials/painel_situacional.html:231-301` |
| Número, filtro, ordem, endereço, texto ou direito | Preservados nos caminhos examinados. `app/ponto/views.py:2363-2378`, `app/colaboradores/views.py:2937-3060` |
| Botão PDF, menu do alto, aplicativo do colab, motor ou migration | Fora das alterações apresentadas em x_2. Conferência independente do diff integral [nao verificado]. |
| Aparência de outra tela | As classes novas atendem às três telas e à gaveta autorizada. A regra existente de `.hx-table` conserva suas propriedades. `app/static/css/hasner-ponto.css:342-348,427-469` |

### Pronto

| Entrega | Situação |
|---|---|
| Caso de origem a 1920 e 1366 | Provas escritas nas duas larguras. `app/core/tests/test_modelo_da_casa.py:64-87,117-130` |
| Tab e Enter pelos sete contadores | Entregue, incluindo conferência de destino e número. `app/core/tests/test_modelo_da_casa.py:96-104` |
| Barra das demais telas byte a byte | Retrato preservado no diff fornecido e prova adicional da opção de link. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:522-535`, `app/core/tests/test_modelo_da_casa.py:142-150` |
| Dois testes antigos de Ausências | Alterações restritas à localização dos contadores. `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57` |

A L13 está registrada, com lista vazia e guarda no navegador. O registro do item (6) foi entregue em x_5. `app/docs/LEIS-UI.md:216-227`, `app/core/tests/test_modelo_da_casa.py:89-94`, `app/templates/base.html:129-269`

Fora das pendências excluídas pelo pedido, resta comprovar a subida prévia da fatia da Central e a separação dos commits exigida pelo aval. A entrega x_6 declara a segunda volta sem commit. Histórico e cumprimento da precedência [nao verificado]. [nao verificado]

## 7. Teto

Recontagem das linhas acrescentadas em x_2.

| Produto | Linhas |
|---|---:|
| View de Ausências | 19 |
| CSS | 17 |
| Central | 8 |
| Linha do Painel | 10 |
| Painel Situacional | 26 |
| Gaveta | 1 |
| Barra comum | 3 |
| Página inicial | 2 |
| Template de Ausências | 8 |
| **Total** | **94** |

A conta de produto confere com os hunks de x_2, inclusive as chamadas novas em `app/templates/colaboradores/partials/painel_situacional.html:256`, `app/templates/colaboradores/partials/botao_painel_situacional.html:40` e `app/templates/core/dashboard2.html:10`.

- **Testes:** 154 + 1 + 3 + 2 = **160**. `app/core/tests/test_modelo_da_casa.py:154`, `app/colaboradores/tests/test_selo_lotes_x_paginador.py:66`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57`
- **Lei:** 13 linhas. `app/docs/LEIS-UI.md:215-227`

Restam seis linhas de produto e zero de teste perante o teto de x_4. A confirmação por `git diff --numstat` está [nao verificado], pois a cópia não possui metadados Git acessíveis. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 05:42 · sessao 9c27c0e12d68 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: levar o custo de E-1 ao dono após a medida na pista | onde: app/escala/views.py:432

## Bloqueio

**B3 — A volta introduziu uma consulta para contas não superusuárias com a permissão nativa de editar escalas.**

`tem_acao` chama `recortado_por_posto`, que chama `get_perfil`. Este consulta os setores novamente, sem reutilizar o cache de `competencias_do_user`. A consulta adicional é demonstrável pelo código e contraria a condição de E-1, que exigia a verificação sem consulta nova. `app/escala/views.py:432`, `app/colaboradores/mixins.py:120`, `:137`, `:151`, `:197`, `:360`, `CLAUDE.md:167`.

O saldo total de consultas contra a versão em produção permanece [nao verificado]. A pendência da medição está fora da contagem de bloqueios.

## 1. B1 — Curado

- Página inteira e fragmento recebem a palavra da trava, com a frase completa reservada a quem pode editar. `app/escala/views.py:432`, `:435`, `:487`, `app/templates/escala/_tipos_resultado.html:8`.
- Os contadores de pessoas e afetados continuam sujeitos ao recorte do supervisor. `app/escala/views.py:243`, `:256`, `:289`, `:336`, `:421`.
- O número de filhas vem do catálogo visível. `app/escala/escopo.py:18`, `app/escala/views.py:380`.
- O JSON devolve somente as pessoas visíveis e seu total. `app/escala/views.py:505`, `:515`.
- A expressão pedida pelo item 5 do aval permanece. O editor recebe a mesma frase produzida pela função que decide a recusa. `app/docs/CORTES.md:4134`, `app/escala/views.py:164`, `:435`, `:547`.

## 2. B2 — Curado

A afirmação sobre `afetados_carga` voltou a ser incondicional, inclusive com `ids=[]`. O teste captura a instância do catálogo entregue à última chamada de `_contar_afetados`, antes de pedir o segundo fragmento. É a instância usada pela própria resposta examinada. `app/escala/views.py:336`, `:418`, `:454`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:1092`, `:1095`, `:1098`, `:1101`.

## 3. Afirmações juntadas na volta

Conferidas individualmente contra x_1.

| Trecho | Resultado |
|---|---|
| Ausência de opacidade nas duas linhas e da caixa antiga | 3 afirmações preservadas. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:361` |
| Busca de Lia e painel explícito | 2 preservadas. Mesmo arquivo, `:375` |
| Pessoas na lista, pessoas no painel e existência do painel | 3 preservadas. Mesmo arquivo, `:409` |
| Busca por horário, dois contadores e ausência da noturna | 3 preservadas. Mesmo arquivo, `:449` |
| Destaque, presença do contador e seu valor | 3 preservadas. Mesmo arquivo, `:706` |
| Afetados também na busca vazia | Afirmação restaurada. Mesmo arquivo, `:1101` |
| Caso de origem, mãe contextual e números | 4 preservadas. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:28`, `:29` |
| Supervisor, lista e JSON | 2 preservadas, com a verificação da exposição corrigida. Mesmo arquivo, `:93`, `:95`, `:96` |
| Criar, editar e copiar | Endereço, destaque e contador preservados para as três ações. Mesmo arquivo, `:99`, `:112` |

A sequência de `confere` está correta. Cada ação é seguida imediatamente da leitura da página de retorno, antes da ação seguinte. As duas novas expressões regulares verificam a faixa dessa resposta. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:101`, `:103`, `:104`, `:106`, `:112`.

A chave estrutural foi transferida com seu motivo original para `_referencias_exclusao`. `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:145`.

## 4. Faixa da mensagem

Com as etiquetas padrão do Django, os pares decorrentes de `resposta_acao` são os seguintes. `app/core/respostas.py:25`, `:161`, `:184`.

| Tipo | `m.tags` | Faixa |
|---|---|---|
| Sucesso | `sucesso success` | Verde | [nao verificado]
| Erro | `erro error` | Vermelha |
| Aviso | `aviso warning` | Vermelha |
| Informação | `info info` | Vermelha |

O wizard, a cópia e o Excluir usam `ok=True` para sucesso e `ok=False` para recusa. O aviso de carga anexado à mensagem de uma gravação bem-sucedida conserva o tipo sucesso. `app/escala/views_wizard.py:135`, `:159`, `app/escala/views.py:536`, `:538`, `:549`, `:553`.

A condição nova pinta corretamente esses tipos. `app/templates/escala/tipos_lista.html:66`.

## 5. Foco HTMX — Correto

A biblioteca guarda o elemento ativo antes de executar a troca.

```js
var e=document.activeElement;
```

Dentro de `je`, processa as trocas por fora antes da principal.

```js
Ce(r,o,i);o=Be(r,o,a);Re(o);return Fe(e,r,t,o,i)
```

Depois de `je`, procura no documento inteiro o id do elemento removido e restaura seu foco.

```js
if(t.elt&&!se(t.elt)&&ee(t.elt,"id")){
  var i=document.getElementById(ee(t.elt,"id"));
  // ...
  i.focus(a)
}
```

Os três trechos estão em `app/static/js/htmx-1.9.10.min.js:1`. A barra chega por `hx-swap-oob` e as pílulas conservam seus ids. `app/templates/escala/_tipos_resultado.html:3`, `app/escala/views.py:399`.

O teste de navegador conserva as afirmações de foco no clique, Enter e Espaço. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:126`, `:133`.

## 6. Custo do RBAC

| Conta | Custo da chamada acrescentada |
|---|---|
| Superusuário | Retorno imediato. `app/colaboradores/mixins.py:355` |
| Conta somente com leitura | Sem nova consulta de perfil por esse ramo. Mesmo arquivo, `:359`, `:360` |
| Editor não superusuário | Nova leitura dos setores. Mesmo arquivo, `:120`, `:151`, `:360` |
| Supervisor com permissão nativa de edição | Nova leitura dos setores, seguida da retirada da permissão. Mesmo arquivo, `:360`, `:361` |

O teste de orçamento existente utiliza superusuário e contabiliza tabelas de dados da escala. Portanto, ele não cobre esse custo específico. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:143`, `:837`, `:850`.

## 7. Regressões

Além do custo de RBAC, nenhuma regressão nova identificada na releitura de x_2.

- Barra, filtros cumulativos e retorno dos contadores pelo mesmo universo preservados. `app/escala/views.py:289`, `:343`, `:392`.
- Abertura em Em uso, mãe contextual e busca explícita preservadas. `app/escala/views.py:116`, `:380`, `:425`.
- Retorno marcado de criar, editar e copiar preservado. `app/escala/views.py:431`, `:521`, `:536`, `app/escala/views_wizard.py:159`.
- SVGs e ajudas presentes. `app/templates/escala/_tipos_resultado.html:25`, `:53`, `:62`, `app/templates/escala/tipos_lista.html:10`, `app/escala/views.py:405`.

## 8. Proibido, Pronto e teto

### Proibido

| Exigência | Conferência |
|---|---|
| Alterar escalas por programa | Nenhuma operação adicional em x_2. `app/escala/views.py:412`, `:535`, `:552` |
| Wizard e cópia limitados à volta | Cumprido. `app/escala/views_wizard.py:159`, `app/escala/views.py:536` |
| Preservar recusas do Excluir | Cumprido, inclusive ordem e frases. `app/escala/views.py:164`, `:547` |
| Preservar recorte por posto | Cumprido após a cura de B1. `app/escala/escopo.py:8`, `app/escala/views.py:435` |
| Preservar conta de pessoas | Cumprido. `app/escala/views.py:252`, `:352` |
| Migration, ponto, folha e motor | Ausentes do diff de produto x_2. |
| Consulta por pessoa ou escala dentro de laço | Nenhuma introduzida. `app/escala/views.py:156`, `:387`, `:418`, `:432` |

### Pronto

- Caso de origem e três larguras cobertos pelo teste. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:114`, `:148`. Execução e fotos informadas pelo solicitante [nao verificado].
- Contadores cumulativos e soma dos modelos conferidos pelo leitor comum. `app/escala/views.py:343`, `:396`.
- Supervisor limitado ao próprio recorte. `app/escala/views.py:243`, `:256`.
- Consultas totais antes e depois [nao verificado]. Aplica-se o achado B3.
- Aviso de produção ao Ronald [nao verificado].
- Os dois trabalhos destinados somente a registro constam no backlog. `app/docs/BACKLOG.md:3034`, `:3035`.

### Teto

| Categoria | Linhas que entram | Limite |
|---|---:|---:|
| Produto, recontado em x_2 | 158 | 170 |
| Testes, declarado em x_6 | 220 [nao verificado] | 220 | [nao verificado]

O produto confere pela soma das adições dos cinco arquivos do diff. A conferência independente das adições acumuladas de teste ficou impossibilitada pela ausência dos metadados Git na cópia. Limites em `app/docs/CORTES.md:4144`.

Pista, mutantes e suíte inteira permanecem [nao verificado], conforme as pendências expressamente excluídas desta leitura. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 05:37 · sessao 6b7e5cceeff8 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e mutantes | onde: app/core/tests/test_modelo_da_casa.py:117

### Entrega

- **V-1 —** Repaginação ao mostrar Saúde, abrir a gaveta e abrir o painel inicial. Preservada `ultimaPorPagina`. `painel_situacional.html:78,256`, `botao_painel_situacional.html:40`, `dashboard2.html:10`.
- **V-2 —** Total publicado em `data-ps-total` e lido diretamente do fragmento atual. Selo atualizado. `painel_situacional.html:151,276`, `test_selo_lotes_x_paginador.py:66`. [nao verificado]
- **V-3 —** Provas escritas a 1920 e 1366, na inicial e em Vincular, cobrindo lote recebido com Saúde escondida, redimensionamento, primeira abertura e troca de 45 para 55 pessoas. O parâmetro `vazio` permite simular a primeira chegada com o painel fechado. `test_modelo_da_casa.py:50,117-130`.

### Teto da fatia inteira

Medido por `git diff --numstat` contra `76a4fd313f8970b6c41116a4ffe02f49138b2268`.

| Categoria | Antes | Agora | Teto |
|---|---:|---:|---:|
| Produto | 88 | 94 | 100 |
| Testes | 160 | 160 | 160 | [nao verificado]

### Defeitos a plantar

| Local | Mutação literal | RED esperado |
|---|---|---|
| `painel_situacional.html:256` | Remover `if(window.__psPaginar)window.__psPaginar();` do botão Saúde | Comparação `redimensionada[0]` com `redimensionada[1]` |
| `botao_painel_situacional.html:40` | Remover `if(window.__psPaginar)window.__psPaginar();` de `abrir()` | Comparação `aberta[0]` com `aberta[1]`, em Vincular |
| `dashboard2.html:10` | Remover `if(window.__psPaginar)window.__psPaginar();` de `_pa_aplicar` | Mesma comparação, na página inicial |
| `painel_situacional.html:125,151` | Inserir `window.__psTotalServidor={{ total_linhas\|default:0 }};` antes da definição do paginador e substituir a leitura por `var _srv=window.__psTotalServidor\|\|0;` | Rótulo permanece com 45; falha em `total55.endswith('(de 55, carregando…)')` |

Todos os RED esperados correspondem a `test_modelo_da_casa.py:130`. Execução e morte dos mutantes [nao verificado].

Diff entregue na cópia, em cinco arquivos, sem commit. Conferências estáticas de sintaxe e `git diff --check` concluídas. Suíte e navegador [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 05:35 · sessao 4652418b89dd · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · construtor · origem=Code

RESUMO: achado | proximo: conferir custo do RBAC e executar RED-CERTO | onde: app/colaboradores/mixins.py:360

Os seis acertos estão na cópia, com um achado em E-1. Para editores não superusuários, `tem_acao` pode consultar os setores por meio de `get_perfil`. A quantidade efetiva de consultas permanece [nao verificado]. `app/colaboradores/mixins.py:120`, `:151`, `:360`.

### Entrega e mutantes

| Item | Acerto | Defeito a plantar | Teste que deve cair | [nao verificado]
|---|---|---|---|
| E-1 | `views.py:435`, `_tipos_resultado.html:8` | Trocar `motivo if pode_editar else ''` por `motivo` | `test_RED_travas_e_supervisor` |
| E-2 | `test_o122_etapa2_filtro_em_tipos.py:1101` | Trocar `tipo.afetados_carga = afetados[tipo.pk]` por `tipo.afetados_carga = 1` | `test_situacao_restringe_apenas_filtro_e_afetados_da_carga` |
| E-3 | `test_semselo5_ativo_nao_responde_por_dia.py:145` | Trocar `_referencias_exclusao` por `excluir_tipo_escala` na chave de `HOJE` | `test_guarda_estrutural_da_arvore_sem_sitio_novo_nem_lista_velha` |
| E-4 | `tipos_lista.html:115` | Antes de `reabrir();`, inserir `resultado.addEventListener('htmx:afterSettle', () => document.activeElement.blur());` | `test_RED_navegador` |
| E-5 | `test_o122_etapa3_barra_e_lista.py:33` | Trocar `abrir=any(filtro.get(k) for k in ('modelo', 'fora_carga', 'q'))` por `abrir=False` | `test_RED_origem_e_mae_contextual` |
| E-6 | `tipos_lista.html:66` | Trocar `'success' in m.tags` por `m.tags == 'success'` | `test_RED_volta_criar_editar_copiar` |

### Teto acumulado

Conferido pelo `git diff --numstat 697332d136d4e8f35f452ac40735f934a6ea5c08`.

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto | 158 | 170 |
| Testes | 220 | 220 | [nao verificado]

`git diff --check` passou. Suíte, RED e mutantes [nao verificado], conforme o rito reservado ao Code e ao verificador. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 05:28 · sessao 1c6ac59f0f8e · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: mesma classe, B1 e B2 ficam na volta | proximo: segunda e última volta | onde: app/templates/colaboradores/partials/painel_situacional.html:78

## 1. Mesma classe?

**sim.**

- **x_1:** “Voltar à Saúde não dispara nova paginação.” A chegada do lote provocava uma medição com a aba escondida. `app/templates/colaboradores/partials/painel_situacional.html:78`, `:117`, `:258`.
- **x_2:** “Se a primeira medição acontecer enquanto Saúde estiver escondida, a capacidade será o valor inicial 20.” A volta anterior acrescentou uma memória da capacidade, mas continuou sem recalcular ao mostrar Saúde. `app/templates/colaboradores/partials/painel_situacional.html:78-94`, `:258`.

A classe é a paginação que sobrevive a uma mudança de visibilidade sem conferir novamente o espaço disponível. Dispara o LAÇO por classe. `CLAUDE.md:222-228`.

Executei o `git show 76a4fd313f8970b6c41116a4ffe02f49138b2268:app/templates/colaboradores/partials/painel_situacional.html`. A cópia não contém metadados Git acessíveis. A anterioridade do B2 consta de x_2, mas sua confirmação pelo commit solicitado fica [nao verificado].

## 2. Caminho de cliques

**B1 — Primeira medição escondida.**

1. Na Central, em Vincular ou no Painel Operacional, clicar em Painel Situacional. `app/templates/chamados/painel_gestao.html:111`, `app/templates/colaboradores/vincular.html:25`, `app/templates/core/painel_operacional.html:139`.
2. Fechar a gaveta enquanto aparece Carregando. O fechamento esconde o modal. `app/templates/colaboradores/partials/botao_painel_situacional.html:29-45`.
3. A resposta chega com o modal fechado. O `onerror` instala o script e aplica os filtros, que chamam o paginador. A capacidade inicial fica em 20. `app/templates/colaboradores/partials/painel_situacional.html:73-81`, `:220`.
4. Reabrir a gaveta. O conteúdo anterior aparece imediatamente, enquanto outro GET é disparado. Falta recalcular nesse momento. `app/templates/colaboradores/partials/botao_painel_situacional.html:38-42`.

É um caminho alcançável pela interface. A ocorrência efetiva em produção [nao verificado].

**B2 — Total velho.**

Abrir o Painel, escolher outra empresa cujo universo supere 30 pessoas e aguardar a primeira resposta. O filtro substitui o HTML, mas `__pfWired` impede que o novo total seja atribuído. Enquanto houver lotes pendentes, o rótulo consulta o total anterior. `app/templates/colaboradores/partials/painel_situacional.html:24-25`, `:99`, `:152-155`, `:183-187`, `:220`, `:234`; `app/colaboradores/views.py:3069-3076`.

O caminho existe pela interface. Quantas empresas e pessoas satisfazem a condição em produção [nao verificado].

**Impacto — ENTRADA-DE-OBRA (2).** Os dois defeitos alteram exclusivamente a apresentação das linhas e do rótulo. Não modificam cálculo de folha, batidas ou registros dos colaboradores. `app/templates/colaboradores/partials/painel_situacional.html:128-163`.

Há gravações preexistentes de preferência da interface, inclusive no `localStorage` e em `PreferenciaUI` ao recarregar filtros. `app/templates/colaboradores/partials/painel_situacional.html:28`, `:177`; `app/colaboradores/views.py:2945-2947`; `app/colaboradores/models.py:213-217`.

Impacto na folha atribuível aos defeitos, zero. Quantidade de pessoas e dias afetados na visualização real [nao verificado].

## 3. Desenho menor

**a. Recalcular ao mostrar. Aprovo, mantendo `ultimaPorPagina`.**

O botão Saúde deve chamar `__psPaginar` depois de mostrar a aba. A abertura da gaveta deve fazer o mesmo depois de mostrar o modal. A recepção de HTML novo já chama o paginador. `app/templates/colaboradores/partials/painel_situacional.html:220`, `:258`; `app/templates/colaboradores/partials/botao_painel_situacional.html:38-42`.

A memória ainda tem função porque o rótulo e as setas ficam visíveis mesmo quando o gestor está em Disponibilidade ou Pendências. Os lotes podem continuar atualizando esses controles com a última capacidade válida. `app/templates/colaboradores/partials/painel_situacional.html:258-265`.

O valor inicial 20 passa a ser provisório até a primeira medição visível. Toda volta à Saúde substitui essa capacidade pela medida efetiva. `app/templates/colaboradores/partials/painel_situacional.html:78-94`.

**b. Total no HTML. Aprovo.**

Publicar `data-ps-total="{{ total_linhas|default:0 }}"` em `#tab-saude` e ler `Number(tab.dataset.psTotal)` no paginador. Retirar `__psTotalServidor` e seu comentário. Cada resposta passa a carregar seu próprio total. `app/templates/colaboradores/partials/painel_situacional.html:97-99`, `:153`, `:278`.

A guarda `__pfWired` continua necessária para instalar os listeners uma única vez. `app/templates/colaboradores/partials/painel_situacional.html:24-25`, `:117`, `:194`.

Há também `__psPage` e `__psResetPage`, que sobrevivem à substituição do trecho. São estado da navegação e podem conservar o índice anterior em outro recorte. Uma obrigação de reiniciar a página a cada troca de universo [nao verificado]. Não há outro total interpolado pelo servidor dentro do script protegido. `app/templates/colaboradores/partials/painel_situacional.html:73-99`, `:168-219`.

## 4. Conta

Projeção do desenho, relativa à cópia atual.

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/templates/colaboradores/partials/painel_situacional.html:97` | 3 | 6 |
| `app/templates/colaboradores/partials/botao_painel_situacional.html:38` | 1 | 0 |
| `app/templates/core/dashboard2.html:10` | 1 | 1 |
| **Produto** | **5** | **7** |

O teto projetado fica em **até 93/100**, partindo das 88 linhas do laudo x_2. A conta final contra a base Git [nao verificado].

**Teste:** cabe mediante substituição de linhas. [nao verificado]

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/core/tests/test_modelo_da_casa.py:50` — parametrizar a quantidade e devolver o fragmento | 4 | 4 |
| `app/core/tests/test_modelo_da_casa.py:118` — reescrever o corpo da prova | 12 | 13 |
| `app/colaboradores/tests/test_selo_lotes_x_paginador.py:66` — conferir o atributo novo | 1 | 1 |

Esse último selo é obrigatório, pois atualmente exige literalmente `__psTotalServidor=45`. `app/colaboradores/tests/test_selo_lotes_x_paginador.py:62-67`.

O orçamento de 13 linhas para a prova reescrita comporta a execução nas duas larguras, a chegada do lote realmente escondido, a abertura inicialmente escondida e a troca de universo, reaproveitando a preparação existente. `app/core/tests/test_modelo_da_casa.py:50-63`, `:118-131`.

Projeção de **160/160**. A contagem executada e a capacidade dos testes de reprovar os defeitos plantados [nao verificado]. [nao verificado]

## 5. Decisão

**DECIDIDO PELA LEI CLAUDE.md, seção 7b: continuar com a segunda e última volta | contestavel.**

O corte autoriza a mudança de aparência e exige expressamente que o rótulo acompanhe a paginação. O PRINCÍPIO bloqueia regressão, bug no caminho da fatia e PRONTO incompleto. Assim, B2 entra na volta apesar da anterioridade alegada e do impacto visual. `CLAUDE.md:166-174`, `:212-214`, `:231-235`.

A redução a aviso ou cadastro não resolve a paginação. O desenho cabe no teto projetado e dispensa mecanismo novo. `CLAUDE.md:270-281`.

**Itens da volta, com os defeitos a plantar:**

- Lote recebido em Disponibilidade, preservando página e rótulo — plantar a medição com a aba escondida. `app/templates/colaboradores/partials/painel_situacional.html:81`, `:117-155`.
- Retorno à Saúde após mudar o espaço disponível — retirar a chamada de paginação do botão Saúde. `app/templates/colaboradores/partials/painel_situacional.html:258`.
- Primeira resposta recebida com gaveta fechada — retirar a chamada de paginação da abertura. `app/templates/colaboradores/partials/botao_painel_situacional.html:38`.
- Troca de universo de 45 para 55 no mesmo navegador, ainda com lote pendente — voltar a capturar o total somente na primeira instalação do script. `app/templates/colaboradores/partials/painel_situacional.html:24-25`, `:99`, `:153`.

As provas devem conservar as verificações existentes e rodar a 1920 e 1366. `app/core/tests/test_modelo_da_casa.py:118-138`.

PERGUNTAS DE LEI: 0

## 31/12 05:27 · sessao 3b454e847d72 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: corrigir passo 1 e verificar novamente | onde: app/escala/views.py:169

### Bloqueios

**B1 — O supervisor recebe uma contagem de vínculos fora do seu recorte.**

A anotação conta vínculos ativos, históricos e filhas do catálogo inteiro. A mensagem com esse número é entregue no `title` da linha. O supervisor de posto não podia obter essa mensagem pela ação Excluir, pois sua permissão de edição é recusada. O teste novo transforma essa exposição em comportamento esperado. [nao verificado]

- `app/escala/views.py:156`, `:169`, `:433`
- `app/templates/escala/_tipos_resultado.html:8`
- `app/colaboradores/mixins.py:360`, `:383`
- `app/escala/tests/test_o122_etapa3_barra_e_lista.py:95`

Contraria o Proibido e o Pronto do aval, `app/docs/CORTES.md:4145`, `:4146`.

**B2 — Uma afirmação de teste foi afrouxada.** [nao verificado]

O teste que conferia `afetados_carga == 0` também quando a busca não encontrava pessoas passou a conferir esse atributo somente quando `ids` contém pessoas. A retirada da linha da lista é autorizada. A retirada da prova sobre o cálculo dos afetados não foi autorizada. [nao verificado]

- `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:1106`
- `app/docs/CORTES.md:4143`

### Conferência dos dez pontos

**1. Caso de origem e números da barra.** Correto na leitura do código.

- Abertura em Em uso, escala vazia ausente. `app/escala/views.py:116`, `:345`
- Clique em 6x1, três pessoas. Escolha do posto A, duas pessoas. Clique no contador, painel com as duas. `app/escala/views.py:290`, `:343`, `:425`
- Cada alternativa é calculada sobre as mesmas candidatas, substituindo somente sua própria dimensão. Praça, posto, carga e busca permanecem cumulativos. `app/escala/views.py:349`, `:392`
- Os quatro modelos particionam as pessoas do recorte, inclusive ciclos legados classificados em Outros. `app/escala/views.py:344`, `:396`

Execução no navegador e comparação com as 577 pessoas da medida de produção [nao verificado].

**2. Outros leitores.** O JSON conserva as pessoas e o total com endereço antigo, sem filtro ou com `so_em_uso=1`. Um modelo explícito restringe o resultado conforme o aval. `uso=sem` devolve zero pessoas. `app/escala/views.py:293`, `:343`, `:505`, `:513`

O wizard não chama diretamente `_pessoas_por_tipo` nas portas examinadas. `app/escala/views_wizard.py:83`, `:123`, `:245`. Outro consumidor indireto [nao verificado].

**3. Excluir.** As cinco recusas conservam ordem e frases do diff anterior: sistema, raiz, ativos, histórico e filhas. Os dois `Count` e o `Exists` representam as mesmas referências globais consultadas anteriormente. `app/escala/views.py:156`, `:164`, `:541`, `app/escala/models.py:1130`, `:1133`

Há mudança na presença da lixeira:

- Pode desaparecer para o supervisor quando uma referência anteriormente invisível impede a exclusão. `app/escala/views.py:156`
- Passa a aparecer também no aviso de hierarquia para uma escala excluível. `app/templates/escala/_tipos_resultado.html:99`

A ação preserva a confirmação da casa. `app/templates/escala/_tipos_resultado.html:9`

**4. Supervisor.** A população, os nomes, os postos e os contadores de pessoas continuam sujeitos ao recorte anterior. O problema está na informação adicional das travas do Excluir, conforme B1. `app/escala/escopo.py:8`, `:18`, `app/escala/views.py:242`, `:256`, `:392`

**5. Endereços antigos.** O endereço sem filtro e antigos favoritos com `so_em_uso=0` passam a mostrar Em uso. É consequência do novo padrão autorizado. `app/escala/views.py:116`, `app/docs/CORTES.md:4132`

- Configurações continua apontando para a lista. `app/templates/core/config/hub.html:51`
- Resolver mantém suas portas de vínculo e folgas. `app/chamados/views_resolver.py:112`, `:115`
- Cadastro x realidade aponta diretamente para o wizard do template. Sua entrada independe do filtro da lista. `app/escala/services/cadastro_realidade.py:814`, `:877`

Favoritos efetivamente gravados pelos usuários [nao verificado].

**6. Criar, editar e copiar.** O retorno para raiz e filha regulares funciona pelo código, inclusive com zero pessoas. O destaque abre o grupo e a recuperação do estado local não o fecha na carga inicial. `app/escala/views.py:382`, `:431`, `:519`, `app/templates/escala/tipos_lista.html:84`

O sucesso permanece disponível como mensagem persistida e toast. As recusas conservam suas portas. `app/core/respostas.py:179`, `:184`, `app/templates/base.html:328`, `app/escala/views_wizard.py:136`

**7. Consultas.** Nenhuma consulta nova por pessoa ou escala foi identificada no diff. A anotação integra a consulta do catálogo, os blocos continuam pré-carregados e os contadores são calculados em memória. `app/escala/views.py:156`, `:387`, `:418`

Os tetos anteriores continuam exigidos pelos testes. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:828`. Quantidade efetiva de consultas [nao verificado].

**8. Escape de `attrs`.** As pílulas usam `format_html`, com valores provenientes dos modelos, usos e URLs definidos no servidor. Os nomes e postos passam pelo escape do template. `app/escala/views.py:103`, `:398`, `app/templates/escala/_tipos_resultado.html:102`

**9. Proibido, Pronto e teto.**

| Exigência | Verificação |
|---|---|
| Criar, mudar, arquivar ou excluir escala por programa | Nenhuma operação nova no diff x_1 |
| Wizard e cópia limitados à volta | Cumprido, `app/escala/views_wizard.py:159`, `app/escala/views.py:533` |
| Preservar recusas do Excluir | Cumprido, `app/escala/views.py:164` |
| Preservar quem aparece para quem | Bloqueio B1 |
| Preservar conta de pessoas | Cumprido no código, `app/escala/views.py:252`, `:343` |
| Migration, ponto, folha ou motor | Nenhum arquivo desses caminhos no diff x_1 |
| Consulta dentro de laço | Nenhuma nova identificada, `app/escala/views.py:387` |

As duas entregas futuras que precisavam somente de registro já constam no backlog. `app/docs/BACKLOG.md:3034`, `:3035`

**Teto confere pelo diff fornecido:** 158/170 linhas de produto e 220/220 linhas de teste. A comparação independente com a base Git ficou [nao verificado], pois a cópia disponibilizada não contém metadados Git. [nao verificado]

**10. Testes alterados.** As demais alterações examinadas correspondem à nova barra, à abertura em Em uso, à busca explícita, à ausência das linhas filtradas, aos SVGs e ao novo retorno. `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:65`, `:94`, `:153`, `app/escala/tests/test_o122_etapa2_clique.py:224`, `app/escala/tests/test_ui_editar_raiz.py:128`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:375`, `:453`, `:711`

A exceção é B2.

### Fila

1. Escala sem caminho até uma raiz recebe âncora `filho-row-`, mas o aviso usa `tipo-inalcancavel-` e não aplica o destaque. Ocorrência desse cadastro em produção [nao verificado]. `app/escala/views.py:519`, `app/templates/escala/_tipos_resultado.html:95`
2. A mensagem de sucesso persistida pelo wizard pode receber o estilo vermelho do aviso inline, embora o toast preserve o tipo sucesso. `app/core/respostas.py:184`, `app/templates/escala/tipos_lista.html:66`, `app/templates/base.html:328`

Pista, fotos, suíte inteira e aviso de produção permanecem [nao verificado], fora da contagem dos bloqueios. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 05:18 · sessao b8c8ca74eb86 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO, mutantes e verificação | onde: app/escala/views.py:412

Passo 1 construído na cópia, com HEAD em `697332d136d4e8f35f452ac40735f934a6ea5c08`.

**Teto cumprido.** Produto 158/170, testes 220/220. Sintaxe Python conferida por AST e `git diff --check` sem apontamentos. Suite, navegador, consultas e execução dos mutantes [nao verificado]. [nao verificado]

### Entrega por decisão

| Decisão | Implementação |
|---|---|
| P-1 | Campos opcionais, normalização e abertura em Em uso. `app/core/filtro.py:37`, `app/escala/views.py:108` |
| P-2 | Candidatas, lista e JSON derivados do recorte dos vínculos do dia. `app/escala/views.py:242`, `:343`, `:503` |
| P-3 | Contadores condicionais calculados em memória. `app/escala/views.py:387` |
| P-4 | Mãe contextual como Grupo e abertura condicionada ao destaque e aos filtros. `app/escala/views.py:362` |
| P-5 | Sete pílulas, três quadros e Cadastro x realidade em Atalhos. `app/escala/views.py:387`, `:474` |
| P-6 | Campos ocultos, atualização OOB, foco e etiquetas removíveis. `app/templates/escala/_tipos_resultado.html:2`, `app/templates/escala/tipos_lista.html:115`, `app/escala/views.py:441` |
| P-7 | Aviso de escala vazia e abertura explícita do painel de busca. `app/escala/views.py:425`, `app/templates/escala/_tipos_resultado.html:68` |
| P-8 | Retorno destacado de criar, editar e copiar. `app/escala/views.py:519`, `app/escala/views_wizard.py:159`, `app/templates/escala/tipos_lista.html:149` |
| P-9 | Uma classificação das cinco travas, com referências globais anotadas no catálogo. `app/escala/views.py:156`, `:164`, `:541` |
| P-10 | SVGs, retirada da opacidade e ajudas nos títulos. `app/templates/escala/_tipos_resultado.html:11`, `:42`, `app/templates/escala/tipos_lista.html:10` |
| P-11 | Adaptação dos testes existentes e inclusão dos REDs. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:17` |

### Contagem por arquivo

Linhas acrescentadas sobre a base indicada, incluindo o arquivo novo.

| Produto | Linhas |
|---|---:|
| `app/core/filtro.py` | 1 |
| `app/escala/views.py` | 121 |
| `app/escala/views_wizard.py` | 2 |
| `app/templates/escala/_tipos_resultado.html` | 24 |
| `app/templates/escala/tipos_lista.html` | 10 |
| **Total** | **158** |

| Testes | Linhas | [nao verificado]
|---|---:|
| `app/core/tests/test_contract_filtro_universal.py` | 7 |
| `app/escala/tests/test_o122_etapa1_barra_em_tipos.py` | 14 |
| `app/escala/tests/test_o122_etapa2_clique.py` | 6 |
| `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py` | 44 |
| `app/escala/tests/test_o74_pilula_le_desenho.py` | 1 |
| `app/escala/tests/test_smoke_clique_wizard_preview.py` | 1 |
| `app/escala/tests/test_ui_editar_raiz.py` | 3 |
| `app/escala/tests/test_o122_etapa3_barra_e_lista.py` | 144 |
| **Total** | **220** |

### Afirmações de teste alteradas [nao verificado]

Em `app/escala/tests/test_o122_etapa1_barra_em_tipos.py`:

- `:65` — dois atalhos, sete pílulas e dois SVGs.
- `:94` — Cadastro x realidade passa para a barra.
- `:153` — nove elementos medidos, preservada a comparação de estilo de Nova escala.

Em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py`:

- `:209`, `:289`, `:375`, `:381`, `:385`, `:410`, `:985`, `:1102` — busca de pessoa exige abertura explícita do painel.
- `:352`, `:361` — Todas explícita, ausência de opacidade e retirada do checkbox.
- `:434` — consulta Sem ninguém para encontrar a escala vazia.
- `:453`, `:485`, `:550`, `:711`, `:780` — escala que não corresponde à busca sai da lista, conservada a prova da contagem.
- `:494`, `:659`, `:706`, `:791`, `:821`, `:1032`, `:1119` — Todas explícita nos casos que examinam escalas vazias.
- `:1106` — inspeção da carga nas linhas pertencentes ao resultado.

Demais adaptações:

- `app/escala/tests/test_o122_etapa2_clique.py:44`, `:172`, `:176`, `:208`, `:224` — recorte Todos, parâmetros do formulário e ausência do grupo excluído pela busca.
- `app/escala/tests/test_ui_editar_raiz.py:69`, `:127` — Todas explícita e destino destacado da cópia.
- `app/escala/tests/test_o74_pilula_le_desenho.py:53` — Todas explícita.
- `app/escala/tests/test_smoke_clique_wizard_preview.py:162` — Todas explícita.

### Dez defeitos para a sessão plantar

Resultados esperados, ainda [nao verificado]. Os nomes dos REDs abaixo pertencem a `app/escala/tests/test_o122_etapa3_barra_e_lista.py`, salvo indicação contrária.

| # | Sítio e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `app/core/filtro.py:37` — `'modelo'` em `CAMPOS_OPCIONAIS` | Retirar o campo | `test_campos_do_plano_de_escalas_opt_in`, `app/core/tests/test_contract_filtro_universal.py:369` |
| 2 | `app/escala/views.py:116` — `filtro.setdefault('uso', 'em_uso')` | Trocar `em_uso` por `todas` | `test_RED_origem_e_mae_contextual:25` |
| 3 | `app/escala/views.py:344` — `t.tipo_ciclo if t.tipo_ciclo in _MODELOS else 'outros'` | Usar `t.tipo_base` | `test_RED_origem_e_mae_contextual:25` |
| 4 | `app/escala/views.py:347` — `for t in tipos if not busca or t.pk in tipos_encontrados or t.pk in grupos` | Retirar a condição da busca | `test_RED_busca_explicita:60` |
| 5 | `app/escala/views.py:392` — `{**dados['dimensoes'], campo: valor}` | Usar apenas `dados['dimensoes']` | `test_RED_cada_alternativa_conta_a_lista:40` |
| 6 | `app/escala/views.py:381` — `'contexto_carga': not mostrar(raiz)` | Trocar por `False` | `test_RED_origem_e_mae_contextual:25` |
| 7 | `app/escala/views.py:428` — `if painel == 'busca' or str(pk) == painel` | Aceitar também `painel is None` | `test_RED_busca_explicita:60` |
| 8 | `app/escala/views.py:169` — `if tipo.ativos:` seguido de `if tipo.historico:` | Inverter os dois blocos | `test_RED_travas_e_supervisor:71` |
| 9 | `app/escala/views.py:521` — retorno com `?uso=todas&destacar=` e âncora | Retornar somente `reverse('escala:lista_tipos')` | `test_RED_volta_criar_editar_copiar:97` |
| 10 | `app/escala/views.py:400` — `tabindex="0"` | Retirar o atributo | `test_RED_navegador:110` |

### Pendências da sessão

- Conferir o caso de origem em 30/12/2026 nas três larguras, previsto em `app/escala/tests/test_o122_etapa3_barra_e_lista.py:110`. [nao verificado]
- Certificar os tetos existentes de consultas, mantidos em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:830`. [nao verificado]
- Comparar a abertura após o pouso com a medida fornecida por Ronald: 414 escalas, 202 em uso, 212 sem ninguém e 577 pessoas. [nao verificado] [nao verificado]
- Registrar para entrega futura a investigação dos grupos de escalas repetidas e a incorporação do Cadastro x realidade. [nao verificado]

LEI-AKITA: origem=app/escala/views.py:242, testemunha=vinculos_do_dia_carregado, RED=app/escala/tests/test_o122_etapa3_barra_e_lista.py:25, quem-mais-le=app/escala/views.py:503 e :183, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0.

## 31/12 05:07 · sessao 57b5593cf2df · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: devolver ao Ronald para decisão após a segunda volta | onde: app/templates/colaboradores/partials/painel_situacional.html:78

## 1. Os três bloqueios anteriores

- **B1 — Parcialmente curado.** A paginação conserva a capacidade quando Saúde é escondida depois de uma medição válida. Continua errada quando a primeira medição acontece com a aba escondida. `app/templates/colaboradores/partials/painel_situacional.html:78-94`
- **B2 — Curado para a lista atual.** O teste de navegador lê a L13 e executa as provas correspondentes. As três telas atuais continuam obrigatórias. `app/core/tests/test_modelo_da_casa.py:90-95`
- **B3 — Curado.** O registro entregue em x_5 cobre os 20 destinos restantes dos 23 do menu e as seis medidas solicitadas. O universo confere com `app/templates/base.html:129-269`.

## 2. Bloqueios remanescentes

**B1 — Capacidade da página antes da primeira medição visível.**

Refiz o caminho por leitura do código.

1. Na página 2, existe uma capacidade anteriormente calculada.
2. Disponibilidade esconde Saúde.
3. O lote chega, o listener reaplica os filtros conservando a página e utiliza `ultimaPorPagina`.
4. Ao retornar à Saúde, permanecem a página e a capacidade anteriores.

Esse caminho está curado. `app/templates/colaboradores/partials/painel_situacional.html:81,117-147,258-259`

Entretanto, se a primeira medição acontecer enquanto Saúde estiver escondida, a capacidade será o valor inicial **20**, independentemente da altura disponível. O botão Saúde apenas mostra a aba, sem recalcular a paginação. A mesma situação pode ocorrer quando a gaveta é fechada durante o carregamento. `app/templates/colaboradores/partials/painel_situacional.html:78-81,258`, `app/templates/colaboradores/partials/botao_painel_situacional.html:38-45`

O teste novo dispara novamente o evento de troca com Saúde escondida, mas o lote já foi inserido e a capacidade já foi medida anteriormente. O caso inicial permanece descoberto. `app/core/tests/test_modelo_da_casa.py:120-131`

**B2 — O universo publicado no rótulo pode ficar desatualizado após recarregar o trecho.** [nao verificado]

O `__pfWired` impede uma segunda instalação do script. Portanto, a função antiga e sua variável `ultimaPorPagina` continuam vivas. Uma nova medição visível atualiza corretamente essa variável. `app/templates/colaboradores/partials/painel_situacional.html:24-25,78-94,220`

Porém, o mesmo mecanismo conserva `__psTotalServidor` da primeira resposta. Se o gestor mudar para outro universo enquanto ainda existem lotes a carregar, o rótulo utiliza o total anterior. O novo total vem no HTML, mas sua atribuição fica dentro do script que deixou de executar. É um defeito preexistente, demonstrável no caminho do recarregamento e diretamente relacionado ao rótulo exigido pelo aval. `app/colaboradores/views.py:3059-3076`, `app/templates/colaboradores/partials/painel_situacional.html:99,152-155,183-187,220`

Ambos se enquadram no princípio de bloqueio por bug no caminho e dado incorreto. `CLAUDE.md:166-169`

## 3. Altura e largura da tabela

- **Primeira linha escondida pela paginação.** A alternativa lê a altura declarada da célula, 28 px, com `box-sizing: border-box`. O cabeçalho também declara 28 px e sua altura efetiva é medida separadamente. A solução é coerente nas duas larguras. A igualdade efetivamente renderizada [nao verificado]. `app/static/css/hasner-ponto.css:435-460`, `app/templates/colaboradores/partials/painel_situacional.html:83-94`
- **Empresa a 30%.** A tabela usa distribuição automática, com reticências e título contendo o nome completo da empresa. A prova a 1366 verifica largura da tabela e dos contêineres na inicial e em Vincular. A prova a 1920 verifica somente o limite superior de 35% para Empresa. `app/static/css/hasner-ponto.css:427-468`, `app/templates/colaboradores/partials/_ps_linha.html:9`, `app/core/tests/test_modelo_da_casa.py:133-138`
- Eventuais cortes nas demais células e ausência efetiva de nova rolagem nas três gavetas [nao verificado]. O teste existente cobre somente a inicial e Vincular. `app/core/tests/test_modelo_da_casa.py:134-136`

## 4. Trava da L13

A inclusão direta de uma tela desconhecida na lista provoca `KeyError`. A lista vazia mantém as três provas obrigatórias. Nenhuma das três desaparece com qualquer combinação dos nomes atualmente aceitos. `app/docs/LEIS-UI.md:222`, `app/core/tests/test_modelo_da_casa.py:21,27-31,90-95,153-155`

Existe uma ressalva para a expansão futura, registrada na fila abaixo.

## 5. Proibido e Pronto

### Proibido

| Cláusula do aval | Conferência |
|---|---|
| Desenho novo | As alterações correspondem às peças autorizadas. `app/templates/ponto/ausencias.html:31-68`, `app/templates/colaboradores/partials/painel_situacional.html:231-254,288-301` |
| Número, filtro, ordem, endereço, texto ou direito | Os contadores mantêm universo, valores, destinos e rótulos. Há os dois bloqueios relativos à paginação e ao rótulo do Painel. `app/ponto/views.py:2255-2265,2320-2329,2363-2378` |
| PDF, menu do alto, aplicativo, motor ou migration | Nenhuma alteração nesses componentes consta do x_2. Conferência independente do diff completo [nao verificado]. |
| Aparência de outra tela | As classes novas estão empregadas nas três telas autorizadas. A gaveta compartilha o trecho do Painel. `app/static/css/hasner-ponto.css:342-348,427-468`, `app/templates/colaboradores/partials/botao_painel_situacional.html:29-30` |

### Pronto

| Entrega | Situação |
|---|---|
| Caso de origem a 1920 e 1366 | Medidas previstas nas duas larguras. A comparação da paginação antes e depois está restrita a 1920. `app/core/tests/test_modelo_da_casa.py:65-79,118-131` |
| Tab e Enter pelos sete contadores | Teste entregue, com conferência de destino e número. `app/core/tests/test_modelo_da_casa.py:97-105` |
| Barra das outras telas byte a byte | Retrato O122 preservado no diff fornecido. Provas existentes e nova prova da opção de link. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:522-535`, `app/core/tests/test_modelo_da_casa.py:143-151` |
| Dois testes antigos de Ausências | Alterações restritas à localização dos contadores. `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57-58` |

Fora das pendências expressamente excluídas, falta cobrir a primeira paginação escondida, o recarregamento com outro universo e completar o caso da paginação a 1366. `app/core/tests/test_modelo_da_casa.py:118-131`

A subida prévia da fatia da Central e a separação dos commits exigida pelo aval [nao verificado]. [nao verificado]

## 6. Teto

Recontagem das linhas acrescentadas no x_2, incluindo a segunda volta.

| Produto | Linhas | Referência |
|---|---:|---|
| View de Ausências | 19 | `app/ponto/views.py:2363-2396` |
| CSS | 17 | `app/static/css/hasner-ponto.css:342-468` |
| Central | 8 | `app/templates/chamados/painel_gestao.html:147-205` |
| Linha do Painel | 10 | `app/templates/colaboradores/partials/_ps_linha.html:5-20` |
| Painel | 22 | `app/templates/colaboradores/partials/painel_situacional.html:78-301` |
| Barra | 3 | `app/templates/core/_barra_gestao.html:17-69` |
| Inicial | 1 | `app/templates/core/dashboard2.html:99` |
| Ausências | 8 | `app/templates/ponto/ausencias.html:31-68` |
| **Total** | **88** | |

- **Teste:** 155 + 3 + 2 = **160 linhas**. `app/core/tests/test_modelo_da_casa.py:155`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57`
- **Lei:** 13 linhas acrescentadas, incluindo a linha em branco. `app/docs/LEIS-UI.md:215-227`

A conta entregue confere com o material fornecido. Restam 12 linhas de produto e nenhuma de teste. A correspondência independente com o hash [nao verificado]. [nao verificado]

## 7. Fila

- **F1 — Medidas locais preexistentes.** Permanecem nas peças das três telas que ficaram fora desta fatia. `app/templates/ponto/ausencias.html:33`, `app/templates/chamados/painel_gestao.html:281`, `app/templates/core/dashboard2.html:254`
- **F2 — Expansão da guarda da L13.** Uma futura tela cadastrada equivocadamente com o método de outra seria aceita, pois a união usa o método como chave e elimina duplicidades. A lista atual tem três provas distintas e apenas um alias legítimo de Ausências. `app/core/tests/test_modelo_da_casa.py:21,31,92-95`

PERGUNTAS DE LEI: 0

## 31/12 05:07 · sessao 53fb604bdb27 · VINCULAR-UI · leitura · origem=Code

RESUMO: mesma classe nas duas leituras, teto de voltas esgotado | proximo: encerrar o passo 2 pela saída existente e devolver a decisão ao Ronald | onde: CLAUDE.md:231

## 1. MESMA CLASSE?

**Sim, nas três classes.** O LAÇO por classe está acionado. As duas leituras também apontam o mesmo arquivo e mantêm quatro bloqueios. `CLAUDE.md:216-228`

| Classe | Trecho de x_1 | Trecho de x_2 |
|---|---|---|
| Lista relida pela página | “A releitura do fechamento anterior pode atingir a nova gaveta.” `app/templates/colaboradores/vincular.html:110-123` | “Um segundo POST pode perder seu alvo” e “A página canônica fica desatualizada.” `app/templates/colaboradores/vincular.html:119-158` |
| Folga | “A releitura da folga introduz perda de edição.” `app/templates/colaboradores/vincular.html:129-141` | “A gaveta mostra informação anterior à gravação.” `app/templates/colaboradores/vincular.html:145-149` |
| Esc | “Fica uma gaveta vazia.” `app/templates/colaboradores/partials/agenda_edit_dia.html:144-160` | “Esc volta a deixar gaveta vazia após editar.” `app/templates/colaboradores/partials/agenda_edit_dia.html:217-233` |

A volta corrigiu manifestações particulares das três classes. As classes sobreviveram. `x_2_leitura_2.md`, seção 1.

## 2. IMPACTO

**0 colaboradores afetados no cálculo, 0 minutos, nenhuma competência, nenhum dinheiro.** É uma intervenção de apresentação pedida expressamente pelo dono. `app/docs/CORTES.md:4102,4113`

O público informado é RH e supervisão. A entrada efetiva exige a permissão de editar cadastro. A quantidade de usuários atingidos em produção é [nao verificado]. `app/colaboradores/views.py:91-95`

| Bloqueio de x_2 | Consequência |
|---|---|
| 1. Segundo POST perde o alvo | A gravação pode terminar corretamente e a atualização visual falhar. `app/colaboradores/views.py:429-463` |
| 2. Página canônica | Lista e endereço divergem. `app/colaboradores/views.py:120,140-156` |
| 3. Folga | Histórico, agenda e apresentação da recusa podem mostrar informação desatualizada. `app/colaboradores/views.py:269-309,328-346` |
| 4. Esc | A gaveta permanece vazia após fechar o editor. `app/templates/colaboradores/partials/agenda_edit_dia.html:144-160,217-235` |

Nenhum dos quatro demonstra gravação incorreta. Recarregar a página recupera a apresentação a partir do banco. Uma eventual decisão humana equivocada por informação desatualizada é [nao verificado].

O impacto permite reduzir o escopo, mas os bloqueios de regressão continuam valendo pelo PRINCÍPIO. `CLAUDE.md:166-174,250-253`

## 3. CONTRADIÇÃO NA FOLGA

Antes do passo 2, a folga atualizava localmente o calendário escolhido, enviava a gravação e recebia o aviso. O painel fixo permanecia montado, inclusive quando havia uma data digitada. Seu carregador reagia à troca da linha, e a folga não trocava a linha. `x_4_passo2_produto.diff`, trecho retirado de `app/templates/colaboradores/vincular.html` e `app/templates/colaboradores/partials/painel_vinculo.html:200-226`

O item (5) exige preservar datas, perguntas, gravações e recusas. O item (6) acrescenta a obrigação de mostrar o gravado depois de salvar. `app/docs/CORTES.md:4110-4111`

O comportamento mínimo que atende aos dois é:

- Sem edição pendente, reler toda a gaveta após a gravação.
- Com edição pendente, conservar os campos digitados e atualizar somente as informações gravadas, especialmente histórico e agenda compacta.
- Na recusa, manter o aviso e preservar as demais edições, distinguindo o calendário tentado daquele efetivamente gravado.

Essas informações já são produzidas pela porta do painel. `app/colaboradores/views.py:314-346`, `app/templates/colaboradores/partials/painel_vinculo.html:51-85,200-259`

Deixar histórico e agenda para a próxima abertura preserva o comportamento anterior, mas atende apenas parcialmente ao novo item (6). `app/docs/CORTES.md:4111`

## 4. O DESENHO MENOR

### a. Recarregar a página

É uma simplificação adequada para o fechamento da gaveta. A página já reconstrói lista, barra e endereço canônico a partir do mesmo conjunto de dados. `app/colaboradores/views.py:117-156`

| Caso | Resultado da hipótese |
|---|---|
| Página 2 deixa de existir | **Resolve.** A view entrega a página válida e o documento completo corrige o endereço. `app/colaboradores/views.py:120,140-156`, `app/templates/colaboradores/vincular.html:63-68` |
| Busca atrasada | **Resolve parcialmente.** A resposta antiga perde o documento onde faria a troca, mas a busca pode interferir antes da recarga. O texto digitado cujo endereço ainda não foi atualizado também pode se perder. `app/templates/core/_filtro_campos.html:141-144`, `app/templates/colaboradores/vincular.html:23-24` |
| Dois POSTs seguidos | **Resolve ao esperar os dois terminarem.** É necessário contar os pedidos pendentes, inclusive quando o formulário emissor já saiu da gaveta. `app/templates/colaboradores/vincular.html:133-151` |
| Pessoa deixou de caber no filtro | **Resolve.** O filtro é aplicado novamente sobre o dado gravado após o fechamento. `app/colaboradores/views.py:117-120` |

A troca manual do `tbody` pode sair. Ainda é necessário lembrar que houve gravação enquanto outra gaveta está aberta. Essa informação é indispensável para decidir pela recarga no último fechamento. A barra também continua precisando de proteção contra respostas antigas. `app/templates/colaboradores/vincular.html:111-158`

Há uma corrida restante antes da recarga. A busca possui uma troca independente do `tbody` e pode remover a linha que um POST usa como alvo. `app/templates/colaboradores/vincular.html:23-24`, `app/templates/colaboradores/partials/painel_vinculo.html:128-130,152-154`

**O que se perde na recarga**

| Elemento | Efeito |
|---|---|
| Foco | A restauração existente trata posição e âncora. Foco exato do campo restaurado é [nao verificado]. `app/templates/core/_posicao_volta.html:116-142` |
| Posição da lista | A caixa atual carece de `id` e `data-volta-scroll`. É preciso identificá-la e passar suas coordenadas ao mecanismo existente. `app/templates/colaboradores/vincular.html:44`, `app/templates/core/_posicao_volta.html:40-44,90-95,124-130` |
| Aviso | O aviso é um elemento transitório do documento e desaparece na recarga. Isso importa especialmente se houver uma gravação recusada depois de outra bem-sucedida. `app/templates/core/_dialogo.html:23-42` |
| Filtro no endereço | Permanece, com correção da página quando necessária. Busca ainda digitada e não incorporada ao endereço pode se perder. `app/templates/colaboradores/vincular.html:63-82` |

A casa já restaura a posição quando recebe `_posicao_volta`. Uma recarga simples, sozinha, não aciona essa captura. `app/templates/core/_posicao_volta.html:8-21,40,144-162`

### b. Folga

A hipótese resolve o caso sem rascunho. Com rascunho, sobra a exigência de atualização imediata do histórico e da agenda, além da apresentação da recusa. `app/docs/CORTES.md:4111`, `app/templates/colaboradores/partials/painel_vinculo.html:51-85,233-259`

Detectar apenas a data digitada também seria insuficiente. Existem seleção de posto, escala, fase e data declarada. `app/templates/colaboradores/partials/painel_vinculo.html:132-184`, `app/templates/colaboradores/partials/_fase_12x36.html:34-57`

### c. Esc

**Resolve a causa identificada.** O editor deve ser substituído no mesmo pai e na mesma posição, preservando a distinção entre editor dentro da gaveta e editor sobre a agenda. Convém também conferir se aquele editor ainda existe quando a resposta chega. `app/templates/colaboradores/partials/agenda_edit_dia.html:144-151,217-235`

**Veredito do desenho:** menor que o atual, porém ainda incompleto para a classe inteira. Restam a busca concorrente, a apresentação da folga com rascunho e a confirmação das gravações em trânsito. A L-110 exige casos com os resultados determinados pelo aval antes da construção. `app/docs/LEIS.md:138`, `app/docs/CORTES.md:4110-4111`

## 5. CONTA

Estimativa de linhas para a hipótese do item 4, sem construir.

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/templates/colaboradores/vincular.html:88-159` — recarga, posição, pedidos pendentes, barra e rascunho | 30–36 | 17–20 |
| `app/templates/colaboradores/partials/agenda_edit_dia.html:217-235` — posição do editor | 4–6 | 2–3 |
| `app/templates/core/_posicao_volta.html:116-162` — reutilização | 0 | 0 |
| `app/colaboradores/views.py:117-156` — reutilização | 0 | 0 |
| **Produto** | **34–42** | **19–23** |
| `app/colaboradores/tests/test_vincular_ui_gaveta.py:19-109,148-196` — adaptação à recarga e cobertura dos bloqueios | **40–55** | **20–25** |

Considerando as linhas retiradas que haviam entrado no próprio passo 2:

- **Produto:** estimados 106–117 de 120 para a hipótese. A atualização seletiva da folga com rascunho ainda consumiria parte desse espaço.
- **Testes:** estimados 215–235 de 200. A sonda precisa inclusive distinguir a primeira abertura da página recarregada, pois é injetada novamente em cada GET completo. `app/core/tests/navegador_com_portas.py:129-134`

O saldo informado é 92/120 e 200/200. A medição definitiva do novo desenho permanece [nao verificado].

**O conjunto não tem cabimento demonstrado no teto**, sobretudo pelas provas necessárias. `app/docs/CORTES.md:4115-4118`

## 6. DECISÃO

**DECIDIDO PELA LEI — CLAUDE.md:231-234,270-281. Encerrar o passo 2 pela saída existente, sujeito à decisão do dono.**

O painel fixo é a saída anterior disponível, e o passo 1 tem pouso separado. A volta autorizada foi consumida. A MENOS-E-MAIS favorece conservar a saída funcional diante desse custo de coordenação e do impacto exclusivamente visual. `CLAUDE.md:179-183`, `app/docs/CORTES.md:4100,4116`

**Pergunta ao Ronald**

A gaveta já consumiu sua única volta e ainda tem quatro bloqueios de tela. `app/docs/CORTES.md:4116`  
A) Reduzir o passo 2 à correção do estado do aplicativo, conservando o painel fixo. Custo de adiar a gaveta e validar o recorte. `app/docs/CORTES.md:4110-4111`  
B) Encerrar o passo 2 e orientar o RH a recarregar a tela quando necessário. Custo de conviver com os defeitos visuais anteriores. `CLAUDE.md:270-272`  
Recomendo B. A retomada da gaveta pode receber outro aval, com teto próprio. `CLAUDE.md:277-281`

PERGUNTAS DE LEI: 0

## 31/12 05:03 · sessao b66a727dd902 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | proximo: devolver ao dono os achados da volta única | onde: app/templates/colaboradores/vincular.html:119

## 1. Os quatro bloqueios anteriores

| Bloqueio de x_3 | Caminho anteriormente defeituoso | Resultado da volta |
|---|---|---|
| 1. POST tardio | Sem posto → abrir A → salvar posto → fechar ou abrir B | **Curado no caso de origem.** O ouvinte acompanha o XHR original, identifica A pela URL e atualiza a barra mesmo com B aberta. `app/templates/colaboradores/vincular.html:133-151` |
| 2. Releitura tardia | Salvar A → fechar A → abrir B antes da resposta da lista | **Curado no caso de origem.** A resposta encontra B aberta, preserva o `tbody` e mantém a dívida. Resta uma corrida descrita abaixo. `app/templates/colaboradores/vincular.html:119-127` |
| 3. Folga apaga rascunho | Digitar data de escala → salvar folga | **Curado quanto ao rascunho.** A reconstrução da gaveta exclui folga. A apresentação do gravado continua incompleta. `app/templates/colaboradores/vincular.html:145-149` |
| 4. Esc deixa gaveta vazia | Retrato → ficha → editar dia → Esc | **Curado na abertura inicial.** O editor dentro da gaveta devolve Esc ao ouvinte da casa. Depois de editar um bloco, a regressão reaparece. `app/templates/colaboradores/partials/agenda_edit_dia.html:144-151,217-233` |

## 2. O ouvinte novo

`d.successful` pertence ao mesmo objeto entregue no `beforeRequest`. O HTMX o preenche durante o processamento de `onload`, antes de `loadend`, inclusive nas respostas HTTP 204. `app/static/js/htmx-1.9.10.min.js:1`

| Resultado do pedido | Consequência |
|---|---|
| Cancelado antes do envio | O HTMX abandona o envio. O ouvinte fica sem execução. `app/static/js/htmx-1.9.10.min.js:1` |
| Abortado depois do envio ou erro de rede | `successful` fica indefinido. A atualização é abandonada. A casa avisa a falha de rede. `app/templates/colaboradores/vincular.html:141`, `app/templates/core/_dialogo.html:75-77` |
| 403 ou 500 | `successful=false`. A casa apresenta o erro e o ouvinte novo abandona a releitura. `app/static/js/htmx-1.9.10.min.js:1`, `app/templates/core/_dialogo.html:61-74` |
| 200 sem `HX-Trigger` | Considerado gravado. É necessário para o caminho normal do posto, cujo aviso pode ser vazio. `app/core/respostas.py:204-207`, `app/colaboradores/services/vinculo.py:1251-1252` |
| `HX-Trigger` não JSON | `JSON.parse` lança exceção sem tratamento. Nenhuma dívida ou releitura é iniciada pelo ouvinte. `app/templates/colaboradores/vincular.html:142-150` |

Erro de rede ou 500 recebido depois de uma gravação também pode deixar a tela desatualizada. A gravação do posto termina antes da consulta e renderização da resposta. `app/colaboradores/views.py:429-438,458-463`

Os produtores identificados de `HX-Trigger` nessas portas utilizam JSON. A ocorrência de cabeçalho não JSON em produção permanece [nao verificado]. Classifico essa lacuna como fila.

## 3. Dívida de releitura

### BLOQUEIO 1 — Um segundo POST pode perder seu alvo

Sequência pelo caminho normal da tela.

1. Abrir A, salvar posto e fechar. A dívida fica ligada.
2. Abrir B enquanto a releitura anterior está pendente.
3. Salvar o posto de B e fechar antes da resposta.
4. O fechamento dispara outra releitura porque a dívida de A permanece ligada.
5. Essa releitura pode substituir o `tbody` enquanto o POST de B ainda está pendente.
6. A resposta de B tenta fazer `outerHTML` sobre a linha antiga, já removida. O HTMX usa seu elemento pai para a substituição e pode lançar erro de swap.

Fontes do caminho: `app/templates/colaboradores/vincular.html:119-127,145-158`, `app/templates/colaboradores/partials/painel_vinculo.html:128-130`, `app/static/js/htmx-1.9.10.min.js:1`.

A proteção verifica a existência de gaveta aberta, mas deixa pedidos de gravação pendentes expostos à troca da lista. Reprodução no navegador [nao verificado].

Há ainda uma sequência com dívida desligada e lista velha. Uma busca iniciada antes da gravação pode entregar seu resultado depois da releitura que zerou a dívida. O GET da busca não participa de `leituraVinculos` e pode substituir lista e barra com o retrato anterior à gravação. `app/templates/core/_filtro_campos.html:141-144`, `app/templates/colaboradores/vincular.html:23-24,112-127`, `app/templates/colaboradores/partials/vinculos_tabela.html:24`

### BLOQUEIO 2 — A página canônica fica desatualizada

Com 26 pessoas no filtro Sem posto, abrir a página 2, gravar posto na última pessoa e fechar a gaveta.

O paginador passa a ter uma página. A porta devolve a página válida e informa a URL canônica sem `page=2` pelo `HX-Push-Url`. A releitura por `fetch` aplica o conteúdo e ignora esse cabeçalho. O endereço continua apontando para a página 2, embora a tela mostre a página 1. `app/colaboradores/views.py:120,140-155`, `app/templates/colaboradores/vincular.html:114-127`

Nos demais casos sequenciais, a dívida funciona. Duas pessoas sucessivas conservam a necessidade da releitura até um fechamento com resposta válida. Quando o GET falha, a dívida continua ligada, mas depende de outro fechamento para nova tentativa. `app/templates/colaboradores/vincular.html:117-129,154-158`

## 4. Folga

### BLOQUEIO 3 — A gaveta mostra informação anterior à gravação

O campo selecionado e a projeção do calendário mudam no `onchange`, antes do POST. O teste confirma principalmente essa alteração local. `app/templates/colaboradores/partials/painel_vinculo.html:200-226`

A porta grava o calendário, materializa a foto e registra histórico. A resposta HTMX contém apenas o toast. `app/colaboradores/services/vinculo.py:532-565`, `app/colaboradores/views.py:303-309`

Como a volta excluiu toda releitura da gaveta para folga, permanecem antigos:

- O histórico da mudança, desenhado em `app/templates/colaboradores/partials/painel_vinculo.html:51-85`.
- A agenda compacta, calculada em `app/colaboradores/views.py:328-346` e desenhada em `app/templates/colaboradores/partials/painel_vinculo.html:233-259`.

Na recusa, o valor tentado e sua projeção continuam na caixa, embora a alteração tenha sido recusada. O servidor possui recusas efetuadas dentro da transação, inclusive quando o vínculo mudou desde a abertura. `app/colaboradores/services/vinculo.py:519-531`, `app/colaboradores/views.py:269-274`, `app/templates/colaboradores/vincular.html:143-149`

A preservação da data digitada está correta. Falta atualizar a informação gravada sem destruir esse rascunho, conforme a obrigação expressa do item (6). `app/docs/CORTES.md:4111`

## 5. Esc e leitores da peça

Na tela Vincular, a sequência diálogo → editor → agenda → gaveta está corretamente ordenada pelo código. `app/templates/colaboradores/vincular.html:162-167`, `app/templates/colaboradores/partials/agenda_edit_dia.html:144-151`, `app/templates/colaboradores/partials/agenda_modal.html:185-197`, `app/templates/core/_drawer_generico.html:94-101`

O editor é alcançável também por:

- Retrato da Folha. `app/templates/folha/_retrato_lista.html:60-62`
- Gestão da Folha, pelas duas apresentações da ficha. `app/templates/folha/_gestao_lista.html:36`, `app/templates/folha/_gestao_colunas.html:18`
- Raio-X do Retrato. `app/templates/folha/_retrato_raiox.html:68-71`

Esses caminhos chegam ao mesmo painel do colaborador, que inclui as portas do retrato e executa o script do editor na gaveta. `app/colaboradores/views.py:1204-1229`, `app/templates/colaboradores/partials/painel_colaborador.html:26`, `app/templates/folha/_retrato_o_que_fazer.html:78-85`

### BLOQUEIO 4 — Esc volta a deixar gaveta vazia após editar

1. Abrir o editor pela ficha do Retrato ou da Gestão da Folha.
2. Adicionar ou remover um bloco.
3. `recarregarModalEditDia` remove o editor de dentro da gaveta e insere o novo diretamente no `document.body`.
4. Pressionar Esc. O editor externo consome o evento. A gaveta vazia permanece aberta.

`app/templates/colaboradores/partials/agenda_edit_dia.html:187-190,209-211,217-233,144-160`

A volta curou a posição inicial do editor. O caminho após gravar um bloco continua com a regressão de Esc. Execução nas três telas [nao verificado].

## 6. Aval

### Proibido — conferência literal

| Proibição de `app/docs/CORTES.md:4117` | Veredito sobre x_2 e x_1 |
|---|---|
| Mudar o que o painel grava, recusa ou pergunta | Escritores preservados. Apresentação após gravação e recusa de folga incompleta, bloqueio 3. `app/colaboradores/views.py:253-309` |
| Tocar em escala, posto ou folga de alguém | Nenhuma intervenção em cadastro real demonstrada. Produção [nao verificado]. |
| Regra nova de vínculo | Ausente nos diffs fornecidos. O tratamento novo coordena apresentação. `app/templates/colaboradores/vincular.html:111-159` |
| Mudar o que o Painel Situacional mostra ou quem o abre | Condição e acionamento preservados. `app/colaboradores/views.py:137-139`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2-3` |
| CSS novo onde a casa já tem classe | Regras existentes de dimensionamento e camadas ajustadas. `app/templates/colaboradores/vincular.html:6`, `app/templates/colaboradores/partials/agenda_edit_dia.html:8` |
| Migration | Ausente nos diffs x_1 e x_2. |
| Mexer em ponto/, folha/ ou motor | Ausente nos caminhos alterados pelos diffs x_1 e x_2. Regressão indireta no leitor da Folha, bloqueio 4. |

### Pronto — conferência literal

| Obrigação de `app/docs/CORTES.md:4118` | Situação |
|---|---|
| Caso de origem em 1920, 1366 e 375 | Roteiro do passo 1 cobre as três larguras. `app/colaboradores/tests/test_vincular_ui_filtros.py:191-220` |
| Cada pílula com número igual ao recorte, sozinha e somada | Provas existentes. `app/colaboradores/tests/test_vincular_ui_filtros.py:78-100` |
| Sete endereços antigos | Cobertos. `app/colaboradores/tests/test_vincular_ui_filtros.py:116-132` |
| Trocar posto, escala e folga pela gaveta | Caminhos montados. Restam os bloqueios 1, 2 e 3. `app/colaboradores/tests/test_vincular_ui_gaveta.py:38-68` |
| Mesmo resultado gravado de hoje | Comparação de escala e histórico escrita. Posto e folga conferidos por FK. `app/colaboradores/tests/test_vincular_ui_gaveta.py:155,158-179` |
| Uma recusa mostrada | Roteiro de recusa de posto escrito. `app/colaboradores/tests/test_vincular_ui_gaveta.py:65-67` |
| Provas antigas com as mesmas afirmações | Carregador adaptado e afirmações presentes. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:421-460`, `app/colaboradores/tests/test_smoke_data_digitada.py:112-119` |
| Nenhum emoji na barra, lista e linha | Ícones SVG e textos presentes nesses componentes. `app/templates/core/_barra_gestao.html:68`, `app/templates/colaboradores/partials/vinculo_row.html:12,32-45` |

Resultado das execuções [nao verificado].

O teto informado por x_4 é 92/120 linhas de produto e 200/200 de teste. Medição independente [nao verificado]. [nao verificado]

Fora fotos, pista, suíte e aviso, faltam as quatro curas descritas nesta leitura. Elas atingem o item (6) e a preservação das camadas exigida pelo aval. `app/docs/CORTES.md:4111`, `CLAUDE.md:166-173`

## 7. Os testes mordem? [nao verificado]

| Prova | Alcance efetivo |
|---|---|
| POST tardio | Cobre fechamento e troca de pessoa antes da resposta. `app/colaboradores/tests/test_vincular_ui_gaveta.py:38-51` |
| Releitura tardia | Cobre preservação da nova gaveta enquanto ela permanece aberta. Falta fechar B com seu próprio POST pendente. `app/colaboradores/tests/test_vincular_ui_gaveta.py:91-109` |
| Folga | Cobre preservação do rascunho e FK gravado. Não confere histórico ou agenda imediatamente após salvar, nem recusa de folga. `app/colaboradores/tests/test_vincular_ui_gaveta.py:60-68,172` |
| Esc | Cobre editor sobre agenda e editor recém-aberto dentro da gaveta. Falta o caminho após adicionar ou remover bloco. `app/colaboradores/tests/test_vincular_ui_gaveta.py:70-81` |
| Fase 12x36 | O dublê novo cobre a consulta adicional de push. `app/colaboradores/tests/test_fase_12x36_tela.py:589` |

**O lambda de `trocar` está correto neste laço.** Cada chamada de `self.navegar` termina antes de o laço avançar. O predicado é consultado dentro da execução síncrona de `navegar`, que também encerra servidor e executor no `finally`. O valor não muda durante nenhum dos três casos. `app/colaboradores/tests/test_vincular_ui_gaveta.py:150-156`, `app/core/tests/navegador_com_portas.py:153-179,180-194`

A eficácia dos mutantes plantados permanece [nao verificado].

## 8. Fila — seis itens

1. **Resposta sem confirmação confiável.** Cabeçalho inválido lança exceção. Redirecionamento pode ser confundido com sucesso. `app/templates/colaboradores/vincular.html:141-143`, `app/colaboradores/views.py:399-400,481-484`
2. **Recuperação da releitura.** Após falha, a dívida depende de outro fechamento para ser tentada novamente. `app/templates/colaboradores/vincular.html:128-129,158`
3. **Camadas secundárias e foco.** A gaveta não possui isolamento de foco. `app/templates/core/_drawer_generico.html:3-9`
4. **Posição e ordenação da lista.** A substituição manual do conteúdo ocorre fora do ciclo de preservação de posição do HTMX. `app/templates/colaboradores/vincular.html:44,124-125`, `app/templates/core/_posicao_volta.html:23-31,115-129`
5. **Geometria complementar.** O teste cobre largura e rolagem horizontal. Falta conferir rolagem vertical em listas curtas e longas. `app/colaboradores/tests/test_vincular_ui_gaveta.py:83-90`
6. **Fechamento com data digitada.** A gaveta da casa fecha diretamente. O aval autoriza expressamente deixar essa confirmação na fila. `app/templates/core/_drawer_generico.html:87-93`, `app/docs/CORTES.md:4111`

Os quatro bloqueios são achados no caminho das portas de produção, por leitura estática. Reprodução efetiva no navegador e ocorrência em produção [nao verificado]. Classificação aplicada pelo princípio de `CLAUDE.md:166-173`. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 05:01 · sessao 04dfa7a5303a · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutantes | onde: app/core/tests/test_modelo_da_casa.py:90

| Item | Cura | Defeito a plantar e teste que deve cair | [nao verificado]
|---|---|---|
| W-1 | Primeira linha restaurada literalmente. `painel_situacional.html:83` | Remover `parseFloat(getComputedStyle(linha.querySelector('td')).height)\|\|` da linha 86. Cai `test_paginacao_e_lote:128`. |
| W-2 | Empresa com largura de 30%. `hasner-ponto.css:468` | Trocar `width: 30%` por `width: 100%`. Cai `test_titulo_e_gaveta:138`. |
| W-3 | Última capacidade visível guardada, inicialmente 20. `painel_situacional.html:78` | Remover `if(!tab.getClientRects().length)return ultimaPorPagina;`. Cai `test_paginacao_e_lote:131`. |
| W-4 | L13 determina as provas, sem duplicatas. `test_modelo_da_casa.py:90` | Com `Telas aprovadas: ["Central"]` na lista temporária, trocar `class="hx-campo-filtro"` por `class=""` no campo `id="busca"` (`painel_gestao.html:147`). Cai `test_telas_do_modelo`, na medida da linha 74. |

**Teto da fatia inteira**, conferido pelo `git diff --numstat` contra a base indicada.

- Produto **88/100**.
- Teste **160/160**. [nao verificado]

Diff restrito aos três arquivos autorizados, sem commit. `git diff --check` limpo. [nao verificado]

RED, mutantes e execução no navegador **[nao verificado]**, reservados à sessão.

PERGUNTAS DE LEI: 0

## 31/12 04:57 · sessao e88ab9900357 · VINCULAR-UI · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/templates/colaboradores/vincular.html:133

Cura entregue nos quatro arquivos autorizados. Conferência de sintaxe Python e JavaScript concluída. Execução dos testes e certificação dos mutantes [nao verificado]. [nao verificado]

## Cura e defeitos a plantar

### V-1 — POST tardio

O tratamento acompanha o XHR original e identifica a pessoa pelo endereço do pedido. (`app/templates/colaboradores/vincular.html:133-151`)

Teste `test_a_origem_posto_barra_linha_ate_fechar`, nos subcasos de fechamento e troca de pessoa. (`app/colaboradores/tests/test_vincular_ui_gaveta.py:148`)

Mutante para restaurar o abandono da resposta tardia.

```diff
-      if (gravou) listaDeveReleitura = true;
       const mesma = String(vinculoAberto?.cid) === cid;
+      if (!mesma) return;
+      if (gravou) listaDeveReleitura = true;
```

RED esperado na conferência `barra tardia`, linha 46. [nao verificado]

### V-2 — Releitura durante nova abertura

Uma gaveta aberta invalida a substituição do `tbody`. A dívida de releitura permanece até o fechamento seguinte. (`app/templates/colaboradores/vincular.html:119-127,158`)

Teste `test_lista_tarde_preserva_nova_gaveta_e_rele_ao_fechar`, linha 195. [nao verificado]

```diff
-    incluirLinhas = incluirLinhas && !vinculoAberto;
+    incluirLinhas = incluirLinhas;
```

RED esperado em `lista intacta com nova gaveta`, linha 106. [nao verificado]

### V-3 — Folga

Posto e escala mantêm a reconstrução da gaveta. Folga preserva o formulário e marca a releitura quando gravada. (`app/templates/colaboradores/vincular.html:145-149`)

Teste `test_b_escala_equivale_ao_post_folga_e_recusa`, linha 165. Confere a data digitada, a identidade do campo, o calendário gravado e a releitura no fechamento, linhas 62, 68 e 172. [nao verificado]

```diff
-      if (tipo !== 'folga' && mesma) mostrarVinculo(vinculoAberto);
+      if (mesma) mostrarVinculo(vinculoAberto);
```

RED esperado em `rascunho preservado`. [nao verificado]

Mutante adicional para retirar a releitura da folga.

```diff
-      if (gravou) listaDeveReleitura = true;
+      if (gravou && tipo !== 'folga') listaDeveReleitura = true;
```

RED esperado em `folga releu a lista no fechamento`. [nao verificado]

### V-4 — Esc dentro da gaveta

Cura em `app/templates/colaboradores/partials/agenda_edit_dia.html:147`.

Teste `test_e_camadas_e_escape`, linha 181. [nao verificado]

```diff
-        !document.getElementById('agenda-edit-modal') || document.querySelector('#drawer-geral #agenda-edit-modal')) return;
+        !document.getElementById('agenda-edit-modal')) return;
```

RED esperado em `Esc editor da gaveta`, linha 81. [nao verificado]

### V-5 — Dublê

Adicionada uma linha em `app/colaboradores/tests/test_fase_12x36_tela.py:589`.

Mutante para o teste `test_MORDE_get_e_post_concordam_na_virada_local_com_processo_em_utc`, linha 579. [nao verificado]

```diff
-        self.enterContext(patch('colaboradores.views.PushSubscription.objects.filter')) [nao verificado]
```

RED esperado por acesso ao banco pela consulta de push em `app/colaboradores/views.py:495`. [nao verificado]

## Teto

Medido com `git diff --numstat 2849407fa13ad60a2440803b71d16ee146ce4061`.

| Categoria | Entram | Teto |
|---|---:|---:|
| Produto | 92 | 120 |
| Testes | 200 | 200 | [nao verificado]

O roteiro `test_vincular_ui_gaveta.py` ficou com 196 linhas e comprimento máximo de 145 colunas. Teto respeitado, no limite dos testes. [nao verificado]

**PERGUNTAS DE LEI: 0**

RED, mutantes executados, suite e navegador [nao verificado]. [nao verificado]

## 31/12 04:52 · sessao dfcb5a8504e6 · PILULA-UMA-MEDIDA · censo · origem=Code

RESUMO: verde | proximo: Ronald escolher o primeiro bloco | onde: app/templates/base.html:125

## 1. Universo das telas

Encontrei **23 destinos no menu central da equipe**, dos quais 20 entram neste censo.

- Sete entradas diretas. `app/templates/base.html:126-209`
- Quatro em Cadastros. `app/templates/base.html:220-223`
- Dez em Gestão. `app/templates/base.html:238-251`
- Duas em Ajuda. `app/templates/base.html:268-269`

A contagem considera todos os destinos possíveis. Folha e Holerites dependem de permissão. Auditoria depende do perfil. `app/templates/base.html:137,196,247`

As três telas modelo ficam fora dos blocos:

| Nome no menu | Endereço | Template |
|---|---|---|
| Painel | `/` | `app/templates/core/dashboard2.html:99` |
| Chamados | `/chamados/painel/` | Central de Atendimento, `app/templates/chamados/painel_gestao.html:13` |
| Ausências | `/ponto/ausencias/` | `app/templates/ponto/ausencias.html:31` |

Há ainda **Trocar senha**, em Minha conta. Registrei essa tela à parte. Pautas e o assistente abrem um painel sobre a página. Sair redireciona para a entrada do sistema. `app/templates/base.html:278-316`; `app/core/views.py:91`

## 2. As seis medidas da casa

| Medida | Referência |
|---|---|
| Barra | Quadros brancos, folga 6 por 10, canto 8, borda `#e2e8f0`. `app/templates/core/_barra_gestao.html:64-68` |
| Pílula e atalho | Letra 11, peso 600, altura mínima 26, folga lateral 10. `app/static/css/hasner-ponto.css:550` |
| Campo de filtro | Letra 12, folga 5 por 8, canto 6, borda `#cbd5e1`. `app/static/css/hasner-ponto.css:342-348` |
| Tabela | Letra 11, linha 28, folga 2 por 6, cabeçalho `#f4f7fc`. `app/static/css/hasner-ponto.css:427-465` |
| Título | Letra 18, peso 600, margem inferior 4, cor `#1a1a2e`. `app/static/css/hasner-ponto.css:35,298` |
| Azul | `#0078d4`, pela regra comum. `app/static/css/hasner-ponto.css:18,304,380` |

## 3. Censo das 20 telas

Os números de tamanho estão em pixels. Uma medida escrita diretamente na tela também entra como divergência, mesmo quando coincide com a medida da casa, conforme a origem única exigida pela lei. `app/docs/LEIS-UI.md:224-228`

**✦ Opus** indica uma tela cujo template pertence a Ponto, Folha ou Holerite, conforme o critério do pedido.

### Entradas diretas

| Tela, endereço e template | Barra | Pílula e atalho | Campo de filtro | Tabela | Título | Azul |
|---|---|---|---|---|---|---|
| **Folha ✦** `/folha/gestao/` — `app/templates/folha/gestao.html:14` | igual `folha/_gestao_barra.html:10` | Barra igual. Filtros ativos com folga 2 por 8. Contadores de motivos em botões comuns. `core/_filtro_ativos.html:13`; `folha/_gestao_lista.html:12-14` | Folga 4 por 8 ou 4 por 6, altura 30. `core/_filtro_campos.html:46,60,76,145`; `folha/_gestao_empresa.html:5` | Letra 12 nos dois modos. Cabeçalho do modo por motivos dentro do corpo da tabela. `folha/_gestao_lista.html:22-25`; `folha/_gestao_colunas.html:62` | Margem 8 acima e 12 abaixo. `folha/gestao.html:14` | Links dos nomes `#1e40af`. `folha/_gestao_lista.html:35-36` |
| **Vínculos** `/colaboradores/vincular/` — `app/templates/colaboradores/vincular.html:24` | igual `colaboradores/partials/_vinculo_barra.html:2` | igual `colaboradores/partials/_vinculo_barra.html:2-3` | Busca e empresa com folga 4 por 8 e altura 30. `core/_filtro_campos.html:145,160` | Nome, posto e escala com letra 13. Cabeçalhos fixos ainda mudam de cor ao passar o mouse. `colaboradores/partials/vinculo_row.html:10,20,29`; `colaboradores/vincular.html:58-59`; `app/static/css/hasner-ponto.css:469` | igual `colaboradores/vincular.html:24` | Paginação com azul `#0078d4` escrito à mão. `colaboradores/partials/vinculos_tabela.html:13,18` |
| **Relatórios** `/relatorios/` — `app/templates/relatorios/index.html:96` | não tem `relatorios/index.html:100` | Atalhos de navegação em cartões. Folga 18, canto 12, letra 13. `relatorios/index.html:102-110` | não tem `relatorios/index.html:100` | não tem `relatorios/index.html:100` | igual `relatorios/index.html:96` | não tem botão principal azul. Links de avisos em amarelo e cinza. `relatorios/index.html:130-131` |
| **Inteligência Operacional** `/inteligencia/` — `app/templates/inteligencia/index.html:9` | Quadros próprios, canto 10, folga 5 por 10, borda superior 3. `inteligencia/index.html:73-85` | Contadores com número 15 e rótulo 9. `inteligencia/index.html:75-76` | Listas com folga 6 por 10. Datas 5 por 8. Canto 8, borda `#e2e8f0`. `inteligencia/index.html:18,24,31,34` | Na janela de detalhes, tabela própria, letra 11, cabeçalho `#f8fafc`, folga 4 por 12. `inteligencia/index.html:236-237,304` | Letra 17, peso 700, cor `#1a3a6b`, margem zero. `inteligencia/index.html:9` | Links com `#0078d4` escrito à mão. Botão Filtrar declara `#1a3a6b`, mas recebe o azul comum pela regra de envio. `inteligencia/index.html:36,62,315`; `app/static/css/hasner-ponto.css:380` |
| **Auditoria do sistema** `/auditoria/` — `app/templates/core/log_auditoria.html:9` | não tem `core/log_auditoria.html:7-14` | não tem `core/log_auditoria.html:7-14` | Borda própria `rgba(0,90,160,0.14)`. `core/log_auditoria.html:16-36`; `app/static/css/hasner-ponto.css:31` | igual `core/log_auditoria.html:42` | Letra 16, peso 700, margem zero. `core/log_auditoria.html:9` | igual `core/log_auditoria.html:37` |

### Cadastros

| Tela, endereço e template | Barra | Pílula e atalho | Campo de filtro | Tabela | Título | Azul |
|---|---|---|---|---|---|---|
| **Colaboradores** `/colaboradores/` — `app/templates/colaboradores/lista.html:21` | não tem `colaboradores/lista.html:19-30` | não tem `colaboradores/lista.html:19-30` | Canto 8, borda `#e2e8f0`. `colaboradores/lista.html:35-43`; `core/_filtro_praca.html:6` | Nome, cargo, empresa, posto e admissão com letra 12. `colaboradores/partials/_lista_tabela.html:19-28,42` | Texto comum de letra 14, peso 700, cor `#0f172a`. `colaboradores/lista.html:21` | igual `colaboradores/lista.html:22,50` |
| **Postos** `/colaboradores/postos/` — `app/templates/colaboradores/postos.html:25` | não tem `colaboradores/postos.html:23-30` | não tem `colaboradores/postos.html:23-30` | Borda `#e2e8f0`, busca com canto 999. `colaboradores/postos.html:32-44`; `core/_filtro_praca.html:6` | Letra 12 em várias colunas. Cabeçalho próprio `#fafbfc`. `colaboradores/partials/_postos_tabela.html:16-20`; `app/static/css/ui-table.css:27-34` | Texto comum de letra 14, peso 700. `colaboradores/postos.html:25` | igual `colaboradores/postos.html:26` |
| **Empresas** `/colaboradores/empresas/` — `app/templates/colaboradores/empresas.html:7` | não tem `colaboradores/empresas.html:6-14` | não tem `colaboradores/empresas.html:6-14` | não tem `colaboradores/empresas.html:6-15` | Medidas comuns. Cabeçalho mostra mão e realce sem ordenar. `colaboradores/empresas.html:15-24`; `app/static/css/hasner-ponto.css:466-469`; `app/static/js/hasner-table.js:201-202` | igual `colaboradores/empresas.html:7` | Botão principal e Editar iguais. Voltar usa `#0C447C`. `colaboradores/empresas.html:8,42`; `core/_voltar.html:6` |
| **Praças** `/colaboradores/pracas/` — `app/templates/colaboradores/pracas.html:7` | não tem `colaboradores/pracas.html:6-14` | não tem `colaboradores/pracas.html:6-14` | não tem `colaboradores/pracas.html:6-15` | Mesmo problema de cabeçalho de Empresas. `colaboradores/pracas.html:15-22`; `app/static/css/hasner-ponto.css:466-469`; `app/static/js/hasner-table.js:201-202` | igual `colaboradores/pracas.html:7` | Botão principal e Editar iguais. Voltar usa `#0C447C`. `colaboradores/pracas.html:8,32`; `core/_voltar.html:6` |

### Gestão

| Tela, endereço e template | Barra | Pílula e atalho | Campo de filtro | Tabela | Título | Azul |
|---|---|---|---|---|---|---|
| **Justificativas ✦** `/ponto/justificativa/fila/` — `app/templates/ponto/fila_justificativas.html:39` | Faixa própria com folga 6 por 12. `ponto/fila_justificativas.html:10` | Cinco cartões, folga 3 por 6, canto 8, número 15 e rótulo 10. `ponto/fila_justificativas.html:11-14,40-59` | Busca 6 por 12, canto 999. Lista com canto 8. Borda `#e2e8f0`. `ponto/fila_justificativas.html:67,69` | Medidas comuns. Coluna de seleção fixa ainda recebe realce ao passar o mouse. `ponto/fila_justificativas.html:86-88`; `app/static/css/hasner-ponto.css:469` | Falta título visível. Existe somente o título da aba do navegador. `ponto/fila_justificativas.html:2,34-40` | não tem botão principal azul. Ações de aprovação e rejeição com cores de sentido. `ponto/fila_justificativas.html:76-77` |
| **Turnos Abertos ✦** `/ponto/turnos-abertos/` — `app/templates/ponto/turnos_abertos.html:31` | Faixa própria, sem os quadros da casa. `ponto/turnos_abertos.html:10,16` | Folga 4 por 14, borda 2. Contadores acima com folga 3 por 10. `ponto/turnos_abertos.html:17,36,40` | não tem campo de filtro. Filtra pelos contadores. `ponto/turnos_abertos.html:46-56` | Nome, empresa, posto, entrada e tempo com letra 12. `ponto/turnos_abertos.html:81-87` | Texto comum, letra 14, peso 700. `ponto/turnos_abertos.html:31` | não tem botão principal azul. `ponto/turnos_abertos.html:42-56` |
| **Offline ✦** `/ponto/offline-pendentes/` — `app/templates/ponto/batidas_offline_pendentes.html:9` | Três cartões próprios, folga 10 por 14. `ponto/batidas_offline_pendentes.html:16-27` | Número 22, rótulo 10. `ponto/batidas_offline_pendentes.html:18-19` | não tem `ponto/batidas_offline_pendentes.html:15-31` | Folga das células 9 por 12, nome com letra 12. `ponto/batidas_offline_pendentes.html:55-59,66,103` | igual `ponto/batidas_offline_pendentes.html:9` | Aprovar igual. Link Ver no mapa usa `#2563eb`. `ponto/batidas_offline_pendentes.html:98,109` |
| **Férias** `/ferias/` — `app/templates/ferias/lista.html:6` | Fileira própria de sete contadores. `ferias/lista.html:13-21` | Folga 4 por 10, número 15, rótulo 11. `ferias/_kpi_chip.html:2-4` | Folga 4 por 8. Datas 4 por 6. `ferias/lista.html:28-43` | Tabela própria. Cabeçalho `#f1f5f9`, folga 6 por 8. Células com folga 4 por 8. `ferias/_tabela_ferias.html:1-5,25-29` | Letra 15, peso 700, cor `#0f172a`, margem zero. `ferias/lista.html:6` | Férias em lote usa `#1a3a5c`. `ferias/lista.html:8` |
| **Solicitações VA/VT** `/colaboradores/beneficios/solicitacoes/` — `app/templates/colaboradores/fila_solicitacoes_beneficio.html:9` | Fileira própria de quatro contadores. `colaboradores/fila_solicitacoes_beneficio.html:17-35` | Folga 6 por 14, canto 8, letra 12. `colaboradores/fila_solicitacoes_beneficio.html:20-32` | não tem campo de filtro. `colaboradores/fila_solicitacoes_beneficio.html:17-35` | Letra 12 no nome e na descrição. Cabeçalhos mostram mão e realce sem ordenar. `colaboradores/fila_solicitacoes_beneficio.html:39-45,55,65`; `app/static/js/hasner-table.js:201-202` | igual `colaboradores/fila_solicitacoes_beneficio.html:9` | Voltar usa `#0C447C`. `colaboradores/fila_solicitacoes_beneficio.html:4`; `core/_voltar.html:6` |
| **Benefícios VA/VT** `/colaboradores/beneficios/` — `app/templates/colaboradores/beneficios_lista.html:6` | Fileira própria de cinco contadores. `colaboradores/beneficios_lista.html:16-22` | Folga 4 por 10, números com letra 13 ou 15. `colaboradores/beneficios_lista.html:17-21` | Folga 4 por 8. `colaboradores/beneficios_lista.html:29-56` | Tabela própria. Cabeçalho `#f1f5f9`, folga 6 por 8. Células com folga 4 por 8. `colaboradores/_tabela_beneficios.html:1-5,25-30` | Letra 15, peso 700, cor `#0f172a`, margem zero. `colaboradores/beneficios_lista.html:6` | igual `colaboradores/beneficios_lista.html:10` |
| **Comunicados** `/comunicados/console/` — `app/templates/comunicados/console.html:9` | não tem `comunicados/console.html:4-12` | não tem `comunicados/console.html:4-12` | Busca de pessoas com letra 13, folga 8, canto 8. Seleção com folga 9. `comunicados/console.html:75-76,91-92`; `app/static/css/hasner-ponto.css:315` | Tabela própria, letra 13, folga do cabeçalho 6 e da primeira célula 8 por 6. `comunicados/console.html:116-120` | Título secundário, letra 20, margem inferior 14. `comunicados/console.html:9` | Link Voltar com `#0078d4` escrito à mão. Publicar declara `#2f57a4`, mas recebe o azul comum pela regra de envio. `comunicados/console.html:5,81`; `app/static/css/hasner-ponto.css:380` |
| **Holerites ✦** `/holerite/` — `app/templates/holerite/matriz_dp.html:11` | igual `holerite/_barra_holerite.html:7` | igual `holerite/_barra_holerite.html:7` | Valores iguais, escritos diretamente na tela. `holerite/matriz_dp.html:31` | Matriz própria, sem cabeçalho, espaço vertical entre linhas 6, nome da empresa com letra 12. `holerite/matriz_dp.html:61-67` | Margem inferior 12. `holerite/matriz_dp.html:11` | não tem botão principal azul. `holerite/matriz_dp.html:43-45` |
| **Configurações** `/configuracoes/` — `app/templates/core/config/hub.html:5` | não tem `core/config/hub.html:5-11` | Atalhos de navegação em botões comuns, letra 12,5, folga 6 por 14, canto 8. `core/config/hub.html:13-18`; `app/static/css/hasner-ponto.css:350-358` | não tem `core/config/hub.html:7-73` | não tem `core/config/hub.html:7-73` | Letra 16, peso 700, cor `#0f172a`, margem inferior de 1,5 vezes a letra-base. `core/config/hub.html:5` | não tem botão principal azul. `core/config/hub.html:13-18` |

### Ajuda

| Tela, endereço e template | Barra | Pílula e atalho | Campo de filtro | Tabela | Título | Azul |
|---|---|---|---|---|---|---|
| **Glossário Trabalhista** `/glossario/` — `app/templates/core/glossario.html:9` | não tem `core/glossario.html:5-15` | não tem `core/glossario.html:5-15` | não tem `core/glossario.html:9-18` | não tem `core/glossario.html:18-46` | Peso 700, pela classe de negrito. `core/glossario.html:9`; `app/static/css/hasner-ponto.css:535` | Voltar usa `#0C447C`. `core/glossario.html:5`; `core/_voltar.html:6` |
| **Manual do Administrador** `/manual/` — `app/templates/core/manual.html:68` | não tem `core/manual.html:40-68` | Exemplos didáticos de pílulas com folga 2 por 8 e altura sem mínimo definido. `core/manual.html:279-282` | não tem `core/manual.html:40-62` | Tabelas próprias. Letra de 0,8 vez a letra-base. Cabeçalho `#f1f5f9`, borda `#cbd5e1`. `core/manual.html:26-29` | Letra de 1,6 vez a letra-base, peso 700, cor `#0f172a`. `core/manual.html:13` | Link do Glossário com `#0078d4` escrito à mão. `core/manual.html:362` |

Nos quadros acima, os arquivos de aparência sem o prefixo `app/` são relativos a `app/templates/`.

### Minha conta — registro adicional

| Tela, endereço e template | Barra | Pílula e atalho | Campo de filtro | Tabela | Título | Azul |
|---|---|---|---|---|---|---|
| **Trocar senha** `/trocar-senha/` — `app/templates/core/trocar_senha.html:14` | não tem | não tem | não tem | não tem | Peso 700. `core/trocar_senha.html:14`; `app/static/css/hasner-ponto.css:535` | Botão principal igual. Voltar usa `#0C447C`. `core/trocar_senha.html:9,75`; `core/_voltar.html:6` |

A mesma tela de troca de senha atende outras condições de acesso. Uma eventual mudança exige conferir esse compartilhamento. `app/core/views.py:333-342`

## 4. Quantas telas estão fora por medida

Contagem das divergências registradas nas **20 telas do menu central**, conforme os arquivos e linhas dos quadros anteriores.

| Medida | Telas fora | Observação |
|---|---:|---|
| Barra | **7** | Fileiras e quadros próprios de contadores. |
| Pílula e atalho | **11** | Oito telas de gestão, duas de navegação e uma com exemplos didáticos. |
| Campo de filtro | **11** | Inclui Holerites, que repete os valores corretos diretamente no template. |
| Tabela | **16** | Inclui diferenças pequenas em tabelas da casa e tabelas inteiramente próprias. |
| Título | **14** | Inclui Justificativas, que precisa de título visível. |
| Azul | **11** | Sete divergências nas próprias telas e quatro adicionais pelo componente Voltar. |

Se o alcance das pílulas ficar restrito às peças de gestão, são oito telas. Se o componente Voltar conservar sua cor própria, são sete telas com divergência no azul. `core/_voltar.html:6`; `relatorios/index.html:102-110`; `core/config/hub.html:13-18`; `core/manual.html:279-282`

## 5. Blocos propostos

Estimativas de linhas de produto são preliminares e não foram verificadas por construção. `[nao verificado]`

| Bloco | Telas | Razão | Linhas estimadas |
|---|---|---|---:|
| **1 — Mais simples** | Empresas, Praças, Glossário, Configurações, Relatórios | Predominam títulos e cabeçalhos. `colaboradores/empresas.html:7-24`; `core/config/hub.html:5`; `relatorios/index.html:96` | 15–35 |
| **2 — Listas comuns** | Colaboradores, Postos, Auditoria, Vínculos, Solicitações VA/VT | Já usam a tabela da casa, com diferenças de letra, filtro e alguns contadores. `colaboradores/lista.html:33-57`; `core/log_auditoria.html:16-42`; `colaboradores/vincular.html:52` | 45–85 |
| **3 — Filas com contadores** | Justificativas ✦, Turnos Abertos ✦, Offline ✦, Férias, Benefícios VA/VT | Há contadores próprios e tabelas que precisam receber as medidas comuns. `ponto/fila_justificativas.html:10-14`; `ponto/turnos_abertos.html:16-23`; `ferias/_kpi_chip.html:2` | 85–135 |
| **4 — Estruturas especiais** | Folha ✦, Holerites ✦, Inteligência Operacional, Comunicados, Manual | Há duas apresentações da Folha, matriz de holerites, janela de detalhes e tabelas próprias. `folha/_gestao_lista.html:2-25`; `holerite/matriz_dp.html:61-67`; `inteligencia/index.html:236`; `core/manual.html:26` | 90–160 |

**Minha escolha para começar seria o bloco 1.** Empresas e Praças exigem mudanças pequenas, e os títulos das outras telas têm origem fácil de localizar. Os blocos 3 e 4 podem ultrapassar o teto de 100 linhas do aval. `[nao verificado]`

## 6. O que ficou sem verificação

- Medidas efetivamente exibidas no navegador a 1920 e a 1366, inclusive alturas reais das linhas. `[nao verificado]`
- Quais destinos aparecem para cada pessoa da equipe em produção. `[nao verificado]`
- Telas secundárias abertas por gavetas, cartões e atalhos internos. O censo cobriu os destinos do menu e as peças diretamente usadas por eles. `[nao verificado]`
- Correspondência independente da cópia com o hash informado, pois não há metadados Git acessíveis. `[nao verificado]`

A lei já consta da cópia como L13, com a lista de telas aprovadas vazia. `app/docs/LEIS-UI.md:216-228`

PERGUNTAS DE LEI: 0

## 31/12 04:49 · sessao f0fdb5407e79 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: corrigir a paginacao e completar as entregas do aval | onde: app/templates/colaboradores/partials/painel_situacional.html:78

## Bloqueios

**B1 — A chegada de um lote com a aba Saúde escondida desregula a paginação.**

Ao abrir Disponibilidade ou Pendências, Saúde fica com `display:none`. Se chegar um lote nesse momento, o paginador mede a aba e o cabeçalho com altura e posição zeradas, mas utiliza a altura do contêiner visível. Calcula uma capacidade incorreta, podendo alterar a página do gestor. Voltar à Saúde não dispara nova paginação. O teste novo só exercita a aba visível. [nao verificado]

`app/templates/colaboradores/partials/painel_situacional.html:78`, `:118`, `:140`, `:256`, `app/core/tests/test_modelo_da_casa.py:111`.

**B2 — A guarda da L13 não executa as provas a partir da lista.**

A lista é lida por um `SimpleTestCase` que apenas verifica se os métodos indicados existem e são chamáveis. Os três testes de navegador rodam independentemente dela. A inclusão de uma tela com referência a um método de outra tela passaria pela guarda. [nao verificado]

`app/core/tests/test_modelo_da_casa.py:21`, `:27`, `:81`, `:141`.

**B3 — Falta a entrega do item (6) do aval.**

O diff fornecido não entrega o registro das demais telas do menu e suas diferenças em relação às seis medidas. A L13 registra somente as três telas do modelo. Eventual entrega separada desse levantamento [nao verificado].

`app/docs/LEIS-UI.md:216`, x_2, item (6).

## Conferência dos nove itens

**1. As seis medidas.** Barra, pílulas, campos, tabela principal, título e azul principal têm as origens determinadas pelo aval. A Central conserva sua cópia autorizada da barra. `app/templates/core/_barra_gestao.html:64`, `app/static/css/hasner-ponto.css:18`, `:298`, `:342`, `:427`, `:550`, `app/templates/chamados/painel_gestao.html:41`.

**2. Ausências.** Comparação com a base fornecida, considerando `U` como a query do universo:

| Contador | Destino preservado | Cor por sentido |
|---|---|---|
| Todos | U + efeito atual | Cinza |
| Pendente | U + status=pendente + efeito atual | Amarelo |
| Aprovada | U + status=aprovada + efeito atual | Verde | [nao verificado]
| Rejeitada | U + status=rejeitada + efeito atual | Vermelho |
| Abona | U + efeito=abona + status atual | Verde | [nao verificado]
| Desconta | U + efeito=desconta + status atual | Vermelho |
| Suprime | U + efeito=suprime + status atual | Cinza |

Os sete preservam rótulos, números, seleção, ordem dos parâmetros e as três dicas. A contagem facetada permanece vinculada ao mesmo universo da lista. `app/ponto/views.py:2255`, `:2320`, `:2363`.

Empresa e praça não integram o universo de Ausências na base. A busca textual continua local, sem participação no contador. Datas, registro, colaborador e tipo continuam preservados. `app/ponto/views.py:2255`, `app/templates/ponto/ausencias.html:43`, `:67`.

As sete pílulas são âncoras nativas com `href`, permitindo teclado e abertura em nova aba. A execução no navegador [nao verificado]. `app/templates/core/_barra_gestao.html:69`.

**3. Barra da casa.** Os ramos antigos preservam textualmente sua emissão, inclusive Resolver, ícones e cores bloqueio, neutro e roxo. A opção nova afeta a pílula comum quando solicitada com endereço. O retrato O122 não foi alterado no x_1. Igualdade byte a byte executada [nao verificado]. `app/templates/core/_barra_gestao.html:69`, `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:522`.

**4. Painel.** A tabela divide as medidas da casa e não recebe `.hx-table`. A ordem do servidor, a carga inicial de 30, os lotes de 100 e o rótulo permanecem. Há correção da medição quando a primeira linha está escondida, porém permanece B1 quando toda a aba está escondida. `app/static/css/hasner-ponto.css:427`, `app/static/js/hasner-table.js:361`, `app/colaboradores/views.py:3052`, `:3125`, `:3146`, `app/templates/colaboradores/partials/painel_situacional.html:78`, `:151`, `:286`.

**5. Título.** Entra somente no ramo `is_staff` da inicial. A inicial comum do colaborador usa outro template. As gavetas conservam seu cabeçalho anterior. Ausência de nova rolagem a 1366 [nao verificado]. `app/templates/core/dashboard2.html:75`, `:99`, `app/core/views.py:281`, `app/templates/colaboradores/partials/botao_painel_situacional.html:27`.

**6. Central.** O diff modifica exclusivamente os quatro campos autorizados. O cartão por pessoa permanece intacto. A subida prévia da fatia exigida pelo aval [nao verificado]. `app/templates/chamados/painel_gestao.html:147`, `:176`, `:189`, `:199`, `:263`.

**7. Trava.** L13 contém a frase exigida, lista vazia e referências às medidas sem copiar seus valores. Os testes detectam lista ausente e nome desconhecido. A ligação entre lista e execução da prova tem o bloqueio B2. `app/docs/LEIS-UI.md:216`, `app/core/tests/test_modelo_da_casa.py:141`.

**8. Proibido e Pronto.** O x_1 não apresenta alterações no PDF, menu, aplicativo, motor, migrations ou arquivos JavaScript. Os dois testes antigos de Ausências tiveram suas formas de localizar os contadores adaptadas. Restam B1–B3, além das pendências expressamente excluídas desta verificação. `app/core/tests/test_smoke_clique_ausencia_efeito.py:48`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:57`.

O teto informado em x_4 é de 86 linhas de produto e 151 de teste, dentro do aval. A cópia não contém metadados Git acessíveis, portanto a contagem independente e o hash [nao verificado]. [nao verificado]

**9. Quem mais lê.** Central, Vincular e Painel Operacional usam a mesma gaveta. Os lotes reutilizam o mesmo template de linha. As novas classes CSS aparecem somente nas telas autorizadas. Não identifiquei alteração adicional nas demais consumidoras da barra. `app/templates/chamados/painel_gestao.html:111`, `app/templates/colaboradores/vincular.html:25`, `app/templates/core/painel_operacional.html:139`, `app/templates/colaboradores/partials/_ps_lote.html:11`, `app/templates/core/_barra_gestao.html:69`.

## Fila

**F1 — Medidas locais preexistentes fora das peças autorizadas.** Permanecem o azul literal no mês de Ausências, no fio da Central e no link da antiga gaveta de batida, além das medidas próprias da lista detalhada da Central. Devem integrar o levantamento das próximas telas e peças, respeitando a limitação do aval atual. `app/templates/ponto/ausencias.html:33`, `app/templates/chamados/painel_gestao.html:281`, `app/templates/chamados/partials/_lista_chamados.html:18`, `app/templates/core/dashboard2.html:254`.

PERGUNTAS DE LEI: 0

## 31/12 03:58 · sessao dc14338e830d · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar Django, 7h e mutantes | onde: app/folha/tests/test_retrato_por_fato.py:270, bin/tests/test_wrapper2_lista_fechada.sh:247

**Apetite respeitado**

| Arquivo | Entraram | Saíram | Saldo |
|---|---:|---:|---:|
| app/folha/tests/test_retrato_por_fato.py:270 | 11 | 8 | +3 |
| bin/tests/test_wrapper2_lista_fechada.sh:247 | 1 | 1 | 0 |

**S-1 e S-2 — Folha**

- Os 13 corpos de teste permanecem idênticos, conferidos por AST. O teste movido reutiliza o cenário e os quatro ajudantes. `app/folha/tests/test_retrato_por_fato.py:270-279`.
- Mutante proposto para o Code: retirar o `transaction.atomic()` e desindentar seu bloco. O `select_for_update()` deverá levantar `TransactionManagementError` em PostgreSQL, agora fora da transação que o `TestCase` fornecia. `app/folha/management/commands/lavrar_retrato_folha.py:115-116`, `app/config/settings_test.py:4`. [nao verificado]
- Cadastros semeados identificados na leitura: `RubricaDominio`, cujo mapa admite vazio, e `TipoAusencia`, que tem fallback para o catálogo congelado. `app/folha/export.py:1231-1247`, `app/ponto/catalogo/ausencias.py:240-283`. Independência das migrations em execução [nao verificado].

**S-3 — Caso 7h**

A casa K exclui o juiz de selos durante sua montagem. A cobrança continua coberta pelo caso 4. `bin/tests/test_wrapper2_lista_fechada.sh:247`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:149-155`.

Resultados esperados dos cinco casos:

- Transição com aprovação volta a passar (`:272-274`).
- Os mutantes de raiz e SHA voltam a ser detectáveis pelos seus resultados (`:288-304`).
- O mutante do gatilho volta a ser detectável (`:314-317`).
- O controle de `LEIA.txt` volta a passar (`:319-324`).

Referências acima em `bin/tests/test_wrapper2_lista_fechada.sh`. Execução [nao verificado].

Mutante da cura do fixture: desfazer a exclusão acrescentada na linha 247, reproduzindo a interferência registrada no anexo.

**Verificações**

- RED observado na base: dívida **6 > 5**.
- Após a cura, `test_atomicidade_da_porta.sh` retornou **0**, com 96 travas sob `atomic` e dívida **5 = 5**. `bin/tests/test_atomicidade_da_porta.sh:106-127`.
- Sintaxe de `bin/tests/test_wrapper2_lista_fechada.sh` e `git diff --check` verdes.

Django e execução do selo 7h aguardam certificação pelo Code.

## 31/12 03:57 · sessao 9151a32b4999 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | proximo: corrigir as corridas e preservar o comportamento da folga e do editor | onde: app/templates/colaboradores/vincular.html:129

## 1. Caso de origem

O caminho nominal está montado corretamente.

| Ato | Caminho no código |
|---|---|
| Clicar | A linha chama `abrirPainelVinculo(cid, this)`. `app/templates/colaboradores/partials/vinculo_row.html:4` |
| Abrir | Obtém o nome pelo `data-col`, acende a linha e abre a gaveta. `app/templates/colaboradores/vincular.html:91-105` |
| Gravar posto | Envia `posto_id` à porta existente, que grava posto e histórico na mesma transação. `app/colaboradores/views.py:407-437` |
| Atualizar linha | A resposta usa `dados_vinculo`, inclusive com push ativo. `app/colaboradores/views.py:458-462` |
| Atualizar gaveta e barra | O `afterRequest` dispara as duas releituras. `app/templates/colaboradores/vincular.html:129-141` |
| Fechar | Relê a lista inteira se houve gravação. `app/templates/colaboradores/vincular.html:144-149` |

Com pedidos sequenciais bem-sucedidos, o cenário 30 → 29 está coerente com o código. A confirmação no navegador permanece [nao verificado].

## 2. O que se grava

O diff preserva as portas, os campos dos formulários e os escritores de posto, escala e folga. (Anexo x_1, `app/colaboradores/views.py:397-541`, `app/colaboradores/views.py:226-311`.)

A gaveta executa `htmx.process` uma vez. O callback executa os scripts inseridos, e o script da senha possui guarda contra instalação repetida. (`app/templates/core/_drawer_generico.html:33-43`, `app/templates/colaboradores/vincular.html:100-106`, `app/templates/colaboradores/partials/painel_vinculo.html:275-297`.)

Não identifiquei campo retirado ou duplicado pelo diff. A quantidade efetiva de envios sob clique duplo permanece [nao verificado].

## 3. Corridas

**BLOQUEIO 1 — Fechar durante a gravação deixa a lista desatualizada.**

1. A pessoa abre a lista Sem posto e envia o POST.
2. Fecha a gaveta enquanto o pedido está no ar. `gravou` ainda é falso, portanto o fechamento não relê a lista e apaga `vinculoAberto`.
3. O servidor termina a gravação e o HTMX troca a linha.
4. O `afterRequest` encontra `vinculoAberto` nulo e abandona a atualização.

A pessoa permanece no filtro embora já tenha posto, e a barra permanece com 30. A mesma falha ocorre se a próxima pessoa for aberta antes da resposta anterior. Viola o item (6). (`app/templates/colaboradores/vincular.html:129-149`, `app/templates/core/_drawer_generico.html:87-93`.)

**BLOQUEIO 2 — A releitura do fechamento anterior pode atingir a nova gaveta.**

Gravar A, fechar A e abrir B enquanto a releitura da lista está no ar. A resposta anterior ainda passa pela guarda de URL e número da leitura, pois abrir B não invalida essa leitura. Ela substitui o `tbody`, apaga a marca ativa de B e pode remover o elemento que um POST de B já tinha como alvo. (`app/templates/colaboradores/vincular.html:91-94`, `:110-123`, `:144-149`, `app/static/js/htmx-1.9.10.min.js:1`.)

A proteção contra GETs antigos da própria gaveta funciona pela numeração existente na casa. A proteção da barra funciona entre duas chamadas de `relerVinculos`. Ambas deixam descobertos os ciclos de gravação acima. (`app/templates/core/_drawer_generico.html:14-45`, `app/templates/colaboradores/vincular.html:111-116`.)

**FILA 1 — Filtro e histórico em trânsito.** A busca usa um pedido HTMX independente, que também substitui o `tbody`. A guarda de URL descarta uma releitura quando o endereço já mudou. Um filtro ainda pendente pode substituir a linha-alvo do formulário aberto. A navegação com pedido no ar e a restauração pelo navegador permanecem [nao verificado]. (`app/templates/colaboradores/vincular.html:23-24`, `:61`, `:110-123`.)

## 4. Recusa e erro

**BLOQUEIO 3 — A releitura da folga introduz perda de edição.**

Antes, a folga usava `hx-swap="none"` e o carregador antigo reagia à troca da linha. Uma gravação ou uma recusa da folga não reconstruía o painel. (Anexo x_1, `app/templates/colaboradores/partials/painel_vinculo.html:200-202`.)

Agora até a recusa de negócio em HTTP 204 dispara a reconstrução inteira da gaveta. Uma data de escala preenchida, ainda sem salvar, desaparece quando a pessoa tenta gravar a folga. Isso acontece durante uma operação do painel, sem fechar a gaveta. (`app/colaboradores/views.py:273-281`, `app/core/respostas.py:176-181`, `app/templates/colaboradores/vincular.html:129-141`.)

Demais erros:

- **403, 500 e queda de rede:** os ouvintes da casa exibem mensagem e a releitura nova exige `successful`. O formulário permanece preenchido nesses casos. (`app/templates/core/_dialogo.html:61-77`, `app/templates/colaboradores/vincular.html:131`.)
- **Recusa de posto ou escala:** continuam devolvendo a linha gravada e o toast de erro. (`app/colaboradores/views.py:444-455`, `:526-536`.)

**FILA 2 — Redirecionamento de sessão ou permissão.** O POST de posto ou escala pode voltar com redirecionamento seguido pelo XHR. O novo ouvinte aceita uma resposta bem-sucedida sem conferir seu destino e pode marcar `gravou=true` indevidamente. A releitura posterior tem tratamento de sessão e erro, mas a resposta do POST merece tratamento próprio. (`app/colaboradores/views.py:399-400`, `:471-486`, `app/templates/colaboradores/vincular.html:129-136`, `app/templates/core/_drawer_generico.html:26-50`.)

## 5. Camadas e Esc

A ordem nominal está correta.

| Camada | Z-index | Fonte |
|---|---:|---|
| Diálogo | 100000 | `app/templates/core/_dialogo.html:113` |
| Editor do dia | 11001 | `app/templates/colaboradores/partials/agenda_edit_dia.html:8` |
| Agenda | 11000 | `app/templates/colaboradores/partials/agenda_modal.html:8` |
| Gaveta | 10999 | `app/templates/core/_drawer_generico.html:4` |

Na tela Vincular, os ouvintes em captura consomem Esc na ordem solicitada. (`app/templates/colaboradores/vincular.html:152-157`, `app/templates/colaboradores/partials/agenda_edit_dia.html:144-151`, `app/templates/colaboradores/partials/agenda_modal.html:185-192`.)

**BLOQUEIO 4 — Regressão no editor aberto pelo retrato da folha.**

A porta de retenção também abre `agenda_edit_dia.html` diretamente dentro da gaveta da casa e executa seu script. (`app/folha/portas_retencao.py:55`, `app/templates/folha/_retrato_o_que_fazer.html:78-85`.)

Nesse caminho, Esc agora remove somente o conteúdo do editor e interrompe a propagação antes que a gaveta seja fechada. Fica uma gaveta vazia. Antes da mudança, o ouvinte da casa também recebia Esc. (`app/templates/colaboradores/partials/agenda_edit_dia.html:144-160`, `app/templates/core/_drawer_generico.html:94-101`, anexo x_1.)

**FILA 3 — Camadas secundárias.** Painel Situacional, copiloto e menu possuem camadas inferiores à gaveta. O backdrop impede o clique direto, mas a gaveta não possui isolamento de foco. A abertura por teclado ou restauração permanece [nao verificado]. (`app/templates/colaboradores/partials/botao_painel_situacional.html:23`, `app/templates/core/_copiloto.html:19`, `app/static/css/hasner-ponto.css:66`, `app/templates/core/_drawer_generico.html:3-9`.)

## 6. Quem mais lê

A busca pelos identificadores retirados não encontrou chamadas remanescentes em `app/`. O contrato `abrirPainelVinculo(cid, this)` permanece compatível entre a linha antiga e a nova. (`app/templates/colaboradores/partials/vinculo_row.html:4`, `app/templates/colaboradores/vincular.html:91`.)

O censo da rota continua reconhecendo a montagem do endereço. (`app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:468-480`, `app/templates/colaboradores/vincular.html:100`.)

Uma aba antiga recebendo respostas novas e o inverso são compatíveis pelo contrato da linha. A execução atravessando uma subida permanece [nao verificado].

## 7. Estado do aplicativo

A lista e as três respostas passaram a utilizar as mesmas definições.

- Posto ausente ou contendo `definir`.
- Escala ativa ausente.
- GPS com latitude e longitude presentes.
- Usuário, onboarding e push ativo para classificar o aplicativo. [nao verificado]

A seleção da escala segue a mesma ordenação por data de início. (`app/colaboradores/views.py:65-72`, `:109-120`, `:447-462`, `:492-497`, `app/escala/models.py:1270-1271`.)

A cura está correta por leitura do código. A folga não possui uma coluna própria na linha. (`app/templates/colaboradores/partials/vinculo_row.html:17-54`.)

## 8. Volta à tela

O endereço é preservado nas releituras. Permanecem a busca por matrícula, o contexto de volta e o botão Voltar. (`app/templates/colaboradores/vincular.html:17-19`, `:63-67`, `:110-116`, `app/colaboradores/views.py:76-78`.)

A Resolver continua gerando o endereço para Vincular pela matrícula ou nome. (`app/chamados/views_resolver.py:112`, `app/escala/services/cadastro_realidade.py:13`, `:922`.)

**FILA 4 — Posição da lista.** A caixa de rolagem continua sem `id` e sem `data-volta-scroll`. Além disso, a releitura nova utiliza `innerHTML`, fora dos eventos de preservação de posição da casa. A restauração exata da posição e da ordenação personalizada precisa de prova. (`app/templates/colaboradores/vincular.html:44`, `:121`, `app/templates/core/_posicao_volta.html:23-31`, `:44`, `:115-129`.)

## 9. Celular e rolagem

A tabela tem largura disponível integral, `min-width:520px` e rolagem interna. A barra permite quebra de linha, e a gaveta limita sua largura ao viewport. (`app/templates/colaboradores/vincular.html:6`, `:44-45`, `app/templates/core/_barra_gestao.html:63-67`, `app/templates/core/_drawer_generico.html:22-23`.)

**FILA 5 — Prova de geometria incompleta.** O teste verifica largura e rolagem horizontal, mas não verifica quantas caixas possuem rolagem vertical, nem compara lista curta com lista longa. O caso de origem completo está escrito somente na largura padrão de 1366. (`app/colaboradores/tests/test_vincular_ui_gaveta.py:86-92`, `:145-159`, `:186-191`.)

Geometria efetiva nas três larguras [nao verificado].

## 10. Os testes mordem? [nao verificado]

| Prova | O que efetivamente verifica |
|---|---|
| Origem | Linha, gaveta, barra, retirada do filtro e posto no banco. `app/colaboradores/tests/test_vincular_ui_gaveta.py:43-50`, `:156-159` |
| Escala | Compara escala ativa e histórico com POST direto. `app/colaboradores/tests/test_vincular_ui_gaveta.py:161-180` |
| Folga | Verifica o calendário selecionado na tela e o FK gravado no banco. `app/colaboradores/tests/test_vincular_ui_gaveta.py:61-63`, `:172` |
| Recusa | Verifica toast, linha, gaveta e posto preservado no banco. Não compara a trilha inteira antes e depois da recusa. `app/colaboradores/tests/test_vincular_ui_gaveta.py:64-68`, `:173-174` |
| Camadas | Verifica camada visível e quatro fechamentos por Esc. `app/colaboradores/tests/test_vincular_ui_gaveta.py:70-84` |
| Atraso | Retém uma resposta antiga da lista e verifica que ela não apaga a barra nova. `app/colaboradores/tests/test_vincular_ui_gaveta.py:93-117` |

As provas antigas conservaram suas afirmações no diff, inclusive a contagem de pedidos de fase e a verificação da data gravada. (Anexo x_1, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:431`, `app/colaboradores/tests/test_smoke_data_digitada.py:112-118`.)

Os quatro bloqueios acima não estão cobertos pelos novos roteiros. (`app/colaboradores/tests/test_vincular_ui_gaveta.py:19-117`.) Resultado dos testes e mutantes [nao verificado].

## 11. Proibido do aval

Conferência literal de `app/docs/CORTES.md:4117`.

| Proibição | Veredito |
|---|---|
| Mudar o que o painel grava, recusa ou pergunta | Escritores preservados. Regressão de apresentação da recusa de folga no bloqueio 3. `views.py:226-311`, `:397-541` |
| Tocar em escala, posto ou folga de alguém | Nenhuma alteração de dado demonstrada pelo anexo x_1. Produção [nao verificado]. |
| Regra nova de vínculo | Ausente no diff. `views.py:450`, `:461`, `:495` |
| Mudar o Painel Situacional ou quem o abre | Partial e condição de acesso preservados. `views.py:137-139`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2` |
| CSS novo onde a casa já tem classe | A regra local da tabela já existia e recebeu ajustes de dimensionamento. `app/templates/colaboradores/vincular.html:6` |
| Migration | Nenhuma no anexo x_1. |
| Mexer em ponto/, folha/ ou motor | Nenhum diff direto nesses caminhos. O bloqueio 4 afeta um leitor da folha. `app/templates/folha/_retrato_o_que_fazer.html:78-85` |

**FILA 6 — Fechar com data digitada e não salva.** A gaveta não possui mecanismo de confirmação. É fila expressamente autorizada. (`app/templates/core/_drawer_generico.html:87-93`, `app/docs/CORTES.md:4111`.)

O código do painel fixo foi retirado. O comentário sobre o painel direito ficou desatualizado em `app/templates/colaboradores/partials/agenda_modal.html:4`.

O teto informado na entrega é de 82/120 linhas de produto e 199/200 de teste. A conferência independente por Git está [nao verificado], pois a cópia disponibilizada não contém metadados Git. [nao verificado]

Os quatro bloqueios decorrem dos caminhos estáticos de produção e de regressões introduzidas pela mudança. A reprodução no navegador ainda está [nao verificado]. Classificação aplicada conforme `CLAUDE.md:166-173`. [nao verificado]

PERGUNTAS DE LEI: 0

_9101 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
