# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 13:31** · publicado em **30/12/2026 13:32** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 13:31 · sessao 1b40197fb47d · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar suíte e RED | onde: app/chamados/tests/test_central_rapida.py:154

- **N-1.** Dois avisos inseridos antes do primeiro `self.get()`, ambos com `lido_dp_em=None`. Conferências preservadas. `app/chamados/tests/test_central_rapida.py:154-157`
- **N-2.** Antes: 222 linhas. Depois: 222 linhas. `app/chamados/tests/test_central_rapida.py:222`
- **N-3.** Diff restrito ao teste indicado, sem alterações no produto. `app/chamados/tests/test_central_rapida.py:154-155`

**RED esperado:** retirar `autor_tipo='colaborador'` em `app/chamados/services/painel.py:240` faz a contagem subir de 1 para 2. [nao verificado]

Diff pronto, sem commit. Suíte e RED pendentes de certificação. [nao verificado]

## 30/12 13:30 · sessao 403cba6e7940 · FOLHA-GESTAO-ETAPA-4 · leitura · origem=Code

RESUMO: achado | cabe nao | produto ~690 | teste ~275 | proximo: fechar teto da extracao e escrever RED | onde: app/templates/chamados/partials/_js_resolver.html:24

O `x_1_aval.txt` não está na cópia. As referências a ele usam as linhas do anexo fornecido. O hash e a contagem efetiva do futuro diff estão [nao verificado].

## 1. Já faz?

- Na Folha, clicar no nome abre `painel_colaborador`, com mês e ano escolhidos. A seta abre os detalhes do fechamento. Isso vale também em colunas. `app/templates/folha/_gestao_lista.html:27-43`, `app/templates/folha/_gestao_colunas.html:10-17`.
- A Resolver já tem gaveta, decisões, conversa, calendário, troca de plantão, GPS, mensagens de recusa e releitura após gravar. Tudo pode ser reaproveitado. `app/templates/chamados/partials/_js_resolver.html:513-725,786-995`.
- A gaveta genérica já oferece largura adaptável, descarte de respostas atrasadas e fechamento por Esc. Falta devolver o foco ao nome que a abriu. `app/templates/core/_drawer_generico.html:13-52,86-102`.

## 2. Quanto afeta e quem usa

- Impacto autorizado de **0 colaboradores, 0 minutos, nenhuma competência alterada pelo pouso**. As decisões continuam gravando pelas portas existentes. `x_1_aval.txt:3,15`, `app/chamados/views_resolver.py:638-690`.
- Folha exige `ver_folha`. A ficha atual exige `ver_cadastro`. Resolver exige gestor e `ver_saude_sistema`. `app/folha/views_gestao.py:31-34,341`, `app/colaboradores/mixins.py:348-371`.
- Gestor é staff ou membro dos grupos `dp_rh`, `gestor`, `admin_ti`. Na semeadura padrão, DP tem Folha e TI tem ambas as permissões. Direitos efetivamente concedidos em produção [nao verificado]. `app/chamados/views.py:40,51-54`, `app/colaboradores/mixins.py:393-425`.

## 3. A peça própria

A divisão proposta preserva uma única implementação dos gestos da gaveta.

| Parte | Destino e referência atual |
|---|---|
| POST, mensagens, travas, reenvio incerto, releitura | Peça compartilhada. `_js_resolver.html:261-289,513-725` |
| Espelho, popovers, troca, GPS | Peça compartilhada. `_js_resolver.html:786-819,847-900,914-995` |
| Filtros, histórico, atualização da lista | Coordenador exclusivo da Resolver. `_js_resolver.html:24-258` |
| Próxima pessoa, antecipação, remoção de linha, diferenças de contadores | Coordenador da Resolver. `_js_resolver.html:291-511` |
| Cobrança e validação em massa | Coordenador da Resolver. `_js_resolver.html:727-784` |

Referências da tabela relativas a `app/templates/chamados/partials/`.

- As dependências da lista incluem `#tela-resolver`, `data-pessoa`, `data-contados`, `data-abrir-pessoa`, `atualizarLista`, `avancar`, `antecipar`, `listaMudou` e `atualizarListaCompleta`. `app/templates/chamados/partials/_js_resolver.html:24-258,291-555`.
- A Folha fornece sua abertura e sua reação à decisão. A Resolver conserva seu coordenador, incluindo as proteções contra concorrência entre POST, navegação e releitura. `app/templates/chamados/partials/_js_resolver.html:637-674`.
- A peça nova deve ter `<script>` completo ou ser JS próprio, para continuar coberta pelo selo de fonte. `app/core/selo_js.py:46-59`.

## 4. Sem caso

Hoje `pessoa` devolve HTML com zero casos, `espelho_url` vazio, a mensagem de ausência de casos e o botão Próxima pessoa. Na abertura normal da Resolver, o JS avança quando confirma zero. `app/chamados/views_resolver.py:519-585`, `app/templates/chamados/partials/_resolver_pessoa.html:9-24,66-69,234-244`, `app/templates/chamados/partials/_js_resolver.html:353-378`.

Proposta para a Folha:

- Reutilizar a rota e o partial atuais. Em zero caso, carregar `calendario_ponto` com `modo=competencia`, mantendo a gaveta aberta. Ocultar Próxima pessoa e Atualizar a lista. `x_1_aval.txt:15`, `app/chamados/views_resolver.py:555-566`.
- Gerar no servidor um envelope assinado com usuário, tenant, pessoa, mês, ano e motivo escolhido. Validá-lo junto das permissões. Há precedente de assinatura em `app/chamados/views_resolver.py:322-324,363-365`.
- Propagar o envelope em `busca`, usado pelos endereços internos e pelas releituras. `app/templates/chamados/partials/_resolver_pessoa.html:9-15,48,58,75`.
- Respeitar também o direito existente de abrir o calendário. `app/colaboradores/views.py:2263-2267`.

## 5. Período e motivo

O servidor usa `janela_fechamento(mes, ano, colab.empresa)` e entrega `de_data` e `ate_data` em ISO ao leitor da Resolver. Inclusive em Todas as empresas, vale o corte da pessoa. `app/ponto/janelas.py:22-34,66-69`, `app/chamados/views_resolver.py:119-145`.

Com bloco escolhido, proponho passar seu rótulo ao filtro existente. Batida, Escala, Ausência e HE coincidem. Cadastro e Sem causa caem no filtro padrão pelo sanitizador existente. Sem bloco escolhido, a gaveta abre sem filtro de motivo. `app/folha/retrato_folha.py:1036-1043`, `app/chamados/catalogo/modulos.py:204-214`, `app/chamados/views_resolver.py:127`.

## 6. Resolvido agora e direito

- Após decisão confirmada e releitura com zero casos no recorte, marcar a linha **Resolvido agora**. A abertura inicial com zero casos, a cobrança, a conversa e o POST incerto não disparam essa marca. `app/templates/chamados/partials/_js_resolver.html:520-555,648-725`.
- Guardar a marca em memória da página, por pessoa, competência e motivo, reaplicando-a após trocas HTMX da lista. Ao recarregar o documento, vale a foto. `x_1_aval.txt:15`, `app/templates/folha/gestao.html:58-95`.
- Perguntar `pode_abrir_resolver` no servidor da Folha, inclusive na resposta parcial de colunas. Na tela, usar a resposta para escolher o link. A rota Resolver já repete a guarda. `app/folha/views_gestao.py:229-235,330-343`, `app/chamados/views_resolver.py:47-50,511`.
- Oferecer o botão **Ficha**, pelo endereço atual do painel e com `ver_cadastro`. Quem não abre Resolver conserva o comportamento atual do nome. `app/templates/folha/_gestao_lista.html:34`, `app/templates/folha/_gestao_colunas.html:17`.

## 7. Menor diff e apetite

Estimativa de construção [nao verificado]:

| Produto | Linhas funcionais |
|---|---:|
| Separação, abertura e coordenação do JS | 78 |
| Origem assinada, período e zero caso no servidor | 55 |
| Folha, dois modos, Ficha e marca temporária | 43 |
| Ajustes no partial da gaveta | 16 |
| **Total funcional** | **192/200** |
| Testes de servidor, navegador e contratos | **275/300** | [nao verificado]

A separação física movimenta aproximadamente outras 498 linhas da lista. São cerca de **690 entradas no diff**, antes de contar as saídas. `app/templates/chamados/partials/_js_resolver.html:24-258,291-346,380-511,727-784,820-826,903-912`.

O aval não concede expressamente exclusão das linhas movimentadas. Adoto a contagem conservadora. `x_1_aval.txt:20`, `app/docs/CORTES.md:2873,2881`.

**Uma volta.** Primeiro ficam fora as limpezas adicionais do JS, do mapa e dos demais componentes. A extração requerida continua acima do teto textual estimado. Se o movimento contar, devolver o diff previsto ao Ronald antes de ultrapassar o apetite. `CLAUDE.md:277-289`.

## 8. RED — resposta do aval antes do código

| Caso | Resposta esperada |
|---|---|
| Com caso | Mesma gaveta, mesma decisão e mesma porta. |
| Sem caso | Zero caso, espelho da competência, gaveta aberta. |
| Competência passada | Datas do corte da empresa naquela competência. |
| Motivo escolhido | Filtro existente aplicado conforme o item 5. | [nao verificado]
| Sem direito | Ficha atual ou nome simples. GET Resolver recusado. |
| Decidiu | Último caso resolvido confirma a marca temporária na linha. Pilulas conservam os números da foto. |
| Recarregou | Marca temporária desaparece. |
| Celular estreito | Gaveta utilizável, comandos e calendário acessíveis. |
| Esc | Fecha e devolve o foco ao nome. |
| Resolver | Fluxo, avanço, contadores, GPS, troca e recusas iguais aos atuais. |

Fonte do resultado esperado `x_1_aval.txt:15,17,20,22`. Acrescentar mutantes de origem adulterada, perda da permissão e resposta atrasada após fechar a gaveta. `CLAUDE.md:11-32,41-49`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:102-104,156-163`.

## 9. Sonda do item (10)

**RELATO:** quantidade de pessoas do Admin com zero caso, por motivo e empresa, [nao verificado]. O anexo traz somente os totais do exemplo de origem.

Não chamar `_recorte_da_barra`, pois pode gravar preferência de empresa. Usar os próprios leitores que ela chama. `app/folha/views_retrato.py:155-167,199-209,240`.

A sessão preenche o tenant e a conta autorizada. A sonda mede tanto a abertura padrão quanto a abertura pelo bloco do motivo. `app/folha/retrato_folha.py:135-145,751-779,1062-1065`, `app/chamados/services/resolver.py:302-335`.

```bash
SCHEMA=... USUARIO_ID=... MES=12 ANO=2026 python manage.py shell <<'PY'
import os
from collections import Counter
from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context
from colaboradores.mixins import pode_abrir_resolver, tem_acao
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from folha.models import RetratoFolha
from folha.retrato_folha import linhas_do_retrato, recortar, motivo_da_gestao
from ponto.janelas import janela_fechamento
from chamados.views import _pendencia_de_he
from chamados.views_resolver import _leitura_get
from chamados.services import resolver
with schema_context(os.environ['SCHEMA']), transaction.atomic():
    with connection.cursor() as c:
        c.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
    u = get_user_model().objects.get(pk=int(os.environ['USUARIO_ID']))
    assert pode_abrir_resolver(u) and tem_acao(u, 'ver_folha')
    mes, ano = int(os.environ['MES']), int(os.environ['ANO'])
    agora = timezone.now()
    emps = list(empresas_visiveis())
    he = _pendencia_de_he(u)
    total, padrao, bloco, ausente = (Counter() for _ in range(4))
    for foto in RetratoFolha.objects.filter(empresa__in=emps, mes=mes, ano=ano):
        linhas = recortar(linhas_do_retrato(foto), {'f':['bloqueado'], 'dono':['admin']}, hoje=timezone.localdate(agora))
        pessoas = Colaborador.objects.select_related('empresa','posto__praca').in_bulk([l['colab'] for l in linhas])
        for l in linhas:
            k = (foto.empresa_id, motivo_da_gestao(l))
            total[k] += 1
            p = pessoas.get(l['colab'])
            if p is None:
                ausente[k] += 1
                continue
            ini, fim = janela_fechamento(mes, ano, p.empresa)
            for m, contador in (('', padrao), (k[1], bloco)):
                leitura, *_ = _leitura_get(dict(empresa=str(p.empresa_id), de_data=ini.isoformat(), ate_data=fim.isoformat(), motivo=m), agora=agora, empresas=emps)
                casos, _, _ = resolver.da_pessoa(p, he, agora, **leitura, user=u, julgadas={}, dias_batidas={})
                contador[k] += int(not casos)
    print('empresa_id motivo total zero_padrao zero_bloco cadastro_ausente')
    for k in sorted(total):
        print(*k, total[k], padrao[k], bloco[k], ausente[k])
PY
```

Sonda proposta, execução [nao verificado]. Zero significa zero casos exibidos pela gaveta, cujo leitor exclui casos de folha paga e aplica o lado Resolver. `app/chamados/services/resolver.py:314-335`. A medida não segura a fatia. `x_1_aval.txt:16`.

## 10. Leitores, escritores e selos vizinhos

- Foto tem escritor único `lavrar_retrato_folha --apply`. Seus leitores permanecem `linhas_do_retrato`, `recortar`, `quadros_da_gestao`. `app/folha/models.py:389-410`, `app/folha/management/commands/lavrar_retrato_folha.py:65-77`.
- A decisão continua em `processar_post_fio` e nas portas da HE e do espelho. Nenhuma migration ou rota nova é necessária. `app/chamados/views_resolver.py:638-690`, `app/chamados/urls.py:36-39`.
- **Fonte JS:** adaptar o teste que lê o arquivo cru; preservar os testes de gaveta sem lista. `app/chamados/tests/test_resolver_decide.py:1306-1311,1478-1514,1598-1635`.
- **Posição e lápide:** seletores por nome, comentários de template válidos. `app/core/tests/test_selo_js_por_posicao.py:15-27`, `app/holerite/tests/test_contract_lapide_nao_vaza.py:65-92,167-183`.
- **Consultas:** não acrescentar consultas por pessoa à abertura da Folha. Preservar os tetos existentes. `app/folha/tests/test_gestao_folha.py:461-490`, `app/chamados/tests/test_resolver_lista.py:395-428`, `app/chamados/tests/test_resolver_gaveta.py:68-85`.
- **Mapa:** engine única em `app/static/js/geo-colab-map.js:112-152`, já carregada nas duas cascas. `app/colaboradores/tests/test_geo_painel.py:20-42`.
- **Vizinhos:** `app/folha/tests/test_gestao_folha.py:327-335`, `app/folha/tests/test_smoke_gestao_folha.py:682-724`, `app/core/tests/test_smoke_resolver_portas.py:427,468,1019`.

**Padrão:** Single Source of Truth, Single Writer, CQRS e Policy Enforcement Point. `app/docs/GLOSSARIO.md:11-15,25-26,33`.

**Perguntas de lei: 0.** O achado é de tamanho da extração, com o teto expresso no aval. `x_1_aval.txt:20`.

## 30/12 13:30 · sessao 81be6b665e09 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar pista e mutantes | onde: app/chamados/tests/test_n1_perguntas_do_app.py:70

**E-1 a E-4 entregues na cópia, sem commit.** [nao verificado]

| Decisão | Implementação |
|---|---|
| E-1 | `tranca_viva` e `periodo_trancado` restaurado. `app/ponto/services/fechamento.py:1849` |
| E-2 | União em uma consulta, com import local. `app/chamados/juizes.py:1249` |
| E-3 | Memo financeiro sob trava, seleção e leitura separada do arquivo. `app/chamados/services/competencia_trancada.py:253` e `app/chamados/juizes.py:2754` |
| E-4 | Dublê corrigido, dezembro no chamado próprio, resposta `17:00` e montagem consolidada. `app/ponto/tests/test_resolver_passa_na_frente.py:151` e `app/chamados/tests/test_arquivo_competencia.py:153` |

**Teto**, medido por `git diff --numstat 700c4a2ca1365a372f717dfe747ce18a5e57a088`, contando somente inserções.

- Produto **400/400**.
- Testes **500/500**. [nao verificado]

Sintaxe dos cinco arquivos conferida por AST. Suíte e mutantes [nao verificado]. [nao verificado]

### C-1 a C-8

| Decisão | Onde está |
|---|---|
| C-1 | `app/chamados/models.py:46`, `app/chamados/migrations/0066_competencia_arquivada.py:12` |
| C-2 | `app/chamados/services/competencia_trancada.py:243` e `:283` |
| C-3 | `app/chamados/services/competencia_trancada.py:298`, `app/chamados/models.py:1887` |
| C-4 | `app/chamados/services/competencia_trancada.py:388`, `:401` e `:422` |
| C-5 | `app/chamados/services/competencia_trancada.py:213` e `:446` |
| C-6 | `app/chamados/juizes.py:2700` e `:1230`, `app/chamados/views_arquivar.py:81` |
| C-7 | `app/ponto/services/fechamento.py:1849`, `app/chamados/juizes.py:1249` |
| C-8 | `app/chamados/juizes.py:1153`, `app/ponto/services/fechamento.py:1849` |

### Seis mutantes propostos

1. `app/chamados/juizes.py:2705` — substituir a atribuição completa de `estados` por `estados = []`. Deve cair `test_RED_mes_do_chamado_guardado_antes_do_silencio` (`test_arquivo_competencia.py:107`).

2. `app/chamados/services/competencia_trancada.py:423` — trocar `d.motivo_fechamento not in ('admin_encerra', 'desligamento')` por `d.motivo_fechamento == 'competencia_arquivo'`. Deve cair o teste da disputa mista (`test_arquivo_competencia.py:146`).

3. `app/chamados/services/competencia_trancada.py:402` — acrescentar `colaborador__empresa_id=empresa_id` ao `Q(pk__in=alcance.get('chamados', {}), via_encerramento='competencia_arquivo')`. Deve cair o teste da transferência (`test_arquivo_competencia.py:167`).

4. `app/chamados/management/commands/encerrar_por_competencia_trancada.py:30` — na chamada `r = encerrar(o['empresa'], mes, ano, aplicar=o['apply'], autor=autor, arquivo=o['arquivo'])`, substituir o instante recebido pelo `arquivado_em.isoformat()` do arquivo atualmente ativo. Deve cair o teste da geração anterior (`test_arquivo_competencia.py:179`).

5. `app/chamados/services/competencia_trancada.py:422` — apagar `d.refresh_from_db()` imediatamente após a trava. Deve cair o teste da reconferência do motivo (`test_arquivo_competencia.py:198`).

6. `app/chamados/views_arquivar.py:81` — retirar o bloco `if ch.via_encerramento == motor.VIA_COMPETENCIA_ARQUIVO:` e incluir essa via em `_pela_tranca`. Deve cair a asserção da recusa do resgate individual (`test_arquivo_competencia.py:219`).

Morte efetiva dos seis mutantes [nao verificado].

### Achado fora de E-5

Há selos antigos que ainda dublam ou contam chamadas a `periodo_trancado`, agora desviadas para `_marcos_do_periodo` no C20. `app/chamados/tests/test_n1_perguntas_do_app.py:70`, `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:349` e `app/chamados/tests/test_e4b_c4v14_memoria.py:76`.

Quedas efetivas [nao verificado].

## 30/12 13:29 · sessao c1ebcc925a44 · - · - · origem=Ronald (tmux)

- **Leis** — `CLAUDE.md:11–32,41–49,62–69`; `app/docs/CORTES.md:2134–2143,3003–3007,3023–3024`. A foto permanece fonte única, decisão pelas portas existentes e RED antes do código. Padrões CQRS, Single Source of Truth, Single Writer e Policy Enforcement Point (`app/docs/GLOSSARIO.md:11–15,25–26,33`).
- **Contratos de fonte** — JS por atributos nomeados (`app/core/tests/test_selo_js_por_posicao.py:15–27`); lápides com `{% comment %}` (`app/holerite/tests/test_contract_lapide_nao_vaza.py:65–92,167–183`); teto de consulta sem duplicação (`app/chamados/tests/test_ui_resposta_diz_o_que_e.py:495–511`); mapa único nas duas cascas (`app/colaboradores/tests/test_geo_painel.py:20–42`).
- **Testes vizinhos** — `app/folha/tests/test_gestao_folha.py:327–335,461–490`; `app/chamados/tests/test_resolver_decide.py:660–689,1306–1311,1478–1514,1598–1635`; `app/chamados/tests/test_resolver_gaveta.py:68–85`; `app/chamados/tests/test_resolver_lista.py:395–428`.
- **Smoke** — a fixture Folha usa superusuário, portanto os percursos da ficha precisam explicitar qual permissão exercitam (`app/folha/tests/test_gestao_folha.py:42–80`, `app/folha/tests/test_smoke_gestao_folha.py:682–724,1076,1289`). Esc já existe, foco de retorno ainda precisa ser implementado para a Folha (`app/templates/core/_drawer_generico.html:86–102`).
- **Teto** — não há regra geral identificada de exclusão de linhas movidas. Os precedentes `app/docs/CORTES.md:2873,2881` têm critérios específicos de contagem. A contagem desta fatia permanece estimativa [nao verificado].

## 30/12 13:28 · sessao 4943c41c79cc · - · - · origem=Ronald (tmux)

**Gaveta compartilhada.** O corte deve preservar os gestos, travas, POST, releitura, tratamento de incerteza, calendário, troca e GPS já existentes. A Folha fornece abertura e atualização da própria linha, sem avançar para a próxima nem atualizar os contadores da Resolver. O script atual liga diretamente esses gestos à lista (`app/templates/chamados/partials/_js_resolver.html:291-555,637-725,828-900`).

A gaveta genérica já oferece largura adaptável, descarte de respostas atrasadas, processamento HTMX e Esc. O retorno de foco à linha precisa ser ligado ao evento `drawer:fechou` (`app/templates/core/_drawer_generico.html:13-52,87-101`).

**Teto.** A separação movimenta aproximadamente 498 linhas específicas da lista, antes das alterações funcionais. O teto de 200 só parece viável contando movimentações intactas à parte, critério [não verificado]. A extração deve manter um `<script>` completo ou arquivo JS, pois fragmentos nus ficam invisíveis ao selo (`app/core/selo_js.py:46-59`).

**Contratos.** Atualizar o leitor de fonte crua `app/chamados/tests/test_resolver_decide.py:1306-1311`. Preservar os testes de gaveta sem lista, calendário e mapa `:1478-1634`, os limites de consulta `app/chamados/tests/test_resolver.py:612-652`, e seletores por nome `app/core/tests/test_selo_js_por_posicao.py:13-29`. O mapa continua usando `app/static/js/geo-colab-map.js:112-152`, carregado nas duas cascas (`app/colaboradores/tests/test_geo_painel.py:20-42`).

Padrões aplicáveis ao desenho são CQRS com projeções reconstruíveis e eliminação de lógica duplicada (`app/docs/GLOSSARIO.md:25-26`). Zero novos juízes.

## 30/12 13:27 · sessao d045c30c11fb · - · - · origem=Ronald (tmux)

Conferência enviada ao agente principal.

O ponto crítico da sonda é que `_recorte_da_barra` pode gravar preferência de empresa. A sonda deve chamar os leitores reais da foto diretamente, dentro de transação `READ ONLY`, e usar `resolver.da_pessoa` com o período calculado por `janela_fechamento`. `app/folha/views_retrato.py:160-167`, `app/folha/retrato_folha.py:135-145,751-779`, `app/chamados/services/resolver.py:302-335`, `app/ponto/janelas.py:66-69`.

A contagem de produção permanece [nao verificado].

## 30/12 13:10 · sessao e7fdbaae1dbf · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar os oito selos | onde: app/chamados/services/painel.py:240

Diff pronto na cópia, sem commit. [nao verificado]

| Decisão | Entrega |
|---|---|
| C-1 | Subconsulta de followups em `painel.py:240`. |
| C-2 | Leitura das notas em `views.py:1035` e das aberturas em `views.py:1045`. |
| C-3 | `fio-carregando` e guardas `isConnected` em `painel_gestao.html:499`, `:508` e `:527`. |
| C-4 | Espaço no CSS em `painel_gestao.html:27`. |
| C-5 | Pendência substituída pelo comentário datado em `core/juizes.py:823`. |
| C-6 | Legado curado retirado de `core/selo_js.py:40`. |
| C-7 | Nove números atualizados, conferidos por `grep -n`, em `e4b_c12_ast.py:20`. |
| C-8 | Nove linhas compensadas conforme abaixo. |
| C-9 | O diff contém exclusivamente os oito arquivos autorizados. |

**Compensação C-8**

| Arquivo | Linhas na BASE | Montagem reunida | Economia |
|---|---|---|---:|
| `test_central_rapida.py` | 27–28 | Empresas | 1 |
| | 58–59 | Mensagens | 1 |
| | 63–64 | Silenciamentos | 1 |
| | 84–85 | Janelas do placar | 1 |
| `test_smoke_central_limpa.py` | 45–47 | Envio de entrada | 2 |
| | 48–50 | Laço de teclado | 2 |
| | 200–201 | Laço das recusas | 1 |
| | | **Total** | **9** |

Maior linha nova da compensação tem 175 caracteres.

**Contas conferidas por `git diff --numstat`**

- Produto contra `b02e680`: **10 inserções / 13 permitidas**.
- Testes contra `be8ea43`: **471 + 9 − 9 = 471 / 471 permitidas**.

**Mutantes para certificação**

- C-1: restaurar filtro reverso em `painel.py:240`.
- C-2: restaurar `aberturas` na chamada inicial e retirar a chamada de `views.py:1045`.
- C-3: restaurar os três acessos posicionais em `painel_gestao.html:499`.
- C-4: retirar o espaço em `painel_gestao.html:27`.
- C-5/C-6: recolocar as entradas antigas em `juizes.py:823` e `selo_js.py:40`.
- C-7: restaurar os nove números anteriores em `e4b_c12_ast.py:20`.

RED de origem documentado no anexo x_1. Suíte, mutantes, teto de consultas e equivalência da tela após a cura [nao verificado], conforme o rito solicitado. [nao verificado]

## 30/12 13:09 · sessao e420c48b31ed · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code validar x_1 | onde: app/ponto/apps.py:7

- **G-1:** import e decorator removidos. Assinatura restaurada em `app/ponto/signals.py:337`.
- **G-2:** ouvinte registrado no `ready`, com `**kwargs`, `weak=False` e `dispatch_uid`. Reavaliação agendada após o commit. `app/ponto/apps.py:7`, `app/ponto/signals.py:350`.
- **G-3:** imports de `ponto` transferidos para as respectivas funções. `app/chamados/services/resolver_caso.py:189`, `:443`, `:534`.
- **G-4:** filtro `obsoleto_em__isnull=True` aplicado, preservando a distância da ocorrência. `app/chamados/services/resolver_caso.py:196`, `:205`.
- **G-5:** diff restrito aos três arquivos autorizados. Zero linhas de teste alteradas. [nao verificado]

**Teto de produto:** contra `d18bbaaa19622fdb437472677d6df897f5201648`, a contagem medida por `git diff --numstat` passou de 140 para **143/145 linhas adicionadas**.

**Mutantes para o Code:**

- Restaurar o import de topo do sinal. `app/ponto/tests/test_juiz_unico_eventos.py:163`.
- Retirar `**kwargs` do ouvinte. `app/ponto/apps.py:10`.
- Recolocar os imports de `ponto` no topo da gaveta. `app/core/tests/test_contract_direcao_a16.py:112`.
- Retirar o filtro de obsolescência. `app/ponto/tests/test_contract_alerta_vivo.py:31`.

Diff pronto, sem commit e com `git diff --check` limpo. Suíte, mutantes e funcionamento em DEBUG [nao verificado]. [nao verificado]

## 30/12 13:05 · sessao b75dd02d3a51 · O280 · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code | onde: app/core/tests/test_medida_turno_do_par.py:40

- **R-1.** Histórico, números, critérios, composição, registro e contagens atualizados (`app/core/tests/test_medida_turno_do_par.py:40,143,144,185,206,261`).
- **R-2.** A1 caiu de 6 para 5 e A2 de 16 para 15, pela absorção do mesmo leitor. B2 já media 182 antes da fatia (`app/core/medida_turno_do_par.py:228,393`).
- **R-3.** Confirmada a chamada a `_pares_marcados` dentro de `parear_turnos`, sem novo pareador externo (`app/ponto/turnos.py:1578`).
- **R-4.** Diff local de 6 inserções e 4 exclusões, exclusivamente no registro do teste (`app/core/tests/test_medida_turno_do_par.py:40`).

**Instrumento em memória** (`app/core/medida_turno_do_par.py:447`)

```text
A1=5, A2=15, B1=42, B2=182
Nomeados=3
Pareadores=8, derivações_de_dia=45
Ocorrências=8/95
Arquivos=839, ilegíveis=0
Todos os registros coincidem.
```

**Defeito a plantar.** Introduzir um pareador externo que percorra batidas com `range(..., 2)`. Mutante executado em memória, rejeitado com `pareadores SUBIU` (9 > 8), conforme `app/core/tests/test_medida_turno_do_par.py:805`.

Os sete RED do anexo aguardam certificação pelo Code [não verificado].

## 30/12 13:03 · sessao 9d08f428b0f2 · ARQUIVO-DO-MES-DEVOLVE-UM-NO-CALENDARIO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: pousar o mes inteiro e preparar o dossie da peca | onde: app/docs/LEIS.md:133

O pouso separado respeita a L-105. A ordem, o calendário e o teto da peça estão expressos no aval (anexo x_1_aval.txt:1). [nao verificado]

1. O atendimento às perguntas de entrada, incluindo colaboradores, dias e minutos afetados, permanece [nao verificado]. CLAUDE.md:259.
2. O calendário e a tarefa do dia devem continuar lendo o mesmo juiz. app/colaboradores/services/calendario.py:233 e app/chamados/services/tarefa_do_dia.py:239.
3. Preservar os resgates existentes, o direito atual e as guardas financeiras. app/chamados/views_arquivar.py:62 e app/ponto/services/fechamento.py:2044.
4. O rito prevê RED primeiro. A aprovação do RED e do mutante também é exigida. .claude/skills/codex-e-agentes/SKILL.md:22.
5. O comboio mantém o limite de espera de 30 minutos e a identidade da árvore certificada. .claude/skills/raias-e-pouso/SKILL.md:41.
6. Os dois anexos foram lidos pelo texto fornecido. Seus originais na cópia e o registro do aval de 30/12 ficaram [nao verificado].

## 30/12 13:02 · sessao 34da2537f1a7 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: validar a sequência RED na sessão | onde: app/chamados/tests/test_origem_mensagem_dp.py:33

- **M-1** — Restauração pelas folhas do grafo, com ida mantida na 0063. `app/chamados/tests/test_origem_mensagem_dp.py:31-52`
- **M-2** — Estoque e comparação preservados. `app/chamados/tests/test_origem_mensagem_dp.py:36-54`
- **M-3** — Linhas 159 e 160 originais reunidas, preservando a conferência. `app/chamados/tests/test_central_rapida.py:159`
- **M-4** — Diff restrito aos dois arquivos autorizados.

**Teto contra `be8ea4308245309974a8528a22d8cabef7775b49`**

| Testes | Antes | Depois | [nao verificado]
|---|---:|---:|
| Central rápida | 227 | 226 |
| Origem mensagem DP | 5 | 6 |
| Demais | 239 | 239 |
| **Total** | **471** | **471** |

**Mutante** — Restaurar o alvo fixo 0064 na linha 33. A sequência com `test_resolver_lavrado` deverá reproduzir o erro de coluna ausente do anexo x_2 [nao verificado por execução].

Diff entregue na cópia, sem commit. `git diff --check` passou. Suíte pendente de validação pela sessão. [nao verificado]

## 30/12 13:02 · sessao bb451a7e4ddb · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: validar na sessão | onde: app/ponto/signals.py:338

- D-1. Ouvinte próprio criado com `**kwargs`. `app/ponto/signals.py:338-340`.
- D-2. Assinatura restaurada e corpo preservado. `app/ponto/signals.py:343`.
- D-3. Import preservado. `app/ponto/signals.py:11`.
- D-4. Nenhuma outra alteração. `app/ponto/signals.py:338`.

`git diff --numstat`:

```text
5	1	app/ponto/signals.py
```

Saldo de +4 linhas. `git diff --check` passou. [nao verificado]

Mutante RED: restaurar o decorador diretamente sobre a função sem `**kwargs`, reproduzindo a queda descrita em x_2. `app/ponto/signals.py:338`.

Suíte e mutante [não verificado]. Sem commit. [nao verificado]

## 30/12 11:49 · sessao a9113e860a0f · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar RED, mutantes e suíte | onde: app/colaboradores/models.py:453

### S-1 a S-7

- **S-1.** Sinal declarado e emitido dentro da transação existente. Import tardio retirado. `app/colaboradores/models.py:6` e `:453`.
- **S-2.** Receiver registrado, aceitando `sender` e `signal`, com reavaliação após commit. `app/ponto/signals.py:338` e `:352`.
- **S-3.** Trava, comparação e saídas antecipadas preservadas. `app/colaboradores/models.py:440`.
- **S-4.** Import de `PerguntaDisputa` preservado. `app/colaboradores/models.py:446`.
- **S-5.** Teste cobra raio atual de 250 m, distância atual de 149 m, distância histórica de 405 m, mapa oculto sem coordenadas e botão Aceitar. `app/chamados/tests/test_resolver_decide.py:1363`.
- **S-6.** Montagens repetidas reunidas, preservando as conferências. `app/ponto/tests/test_reconciliar_geofence.py:133` e `app/chamados/tests/test_resolver_gaveta.py:76`.
- **S-7.** Diff restrito aos cinco arquivos autorizados. Nenhum defeito adicional identificado na leitura da gaveta. `app/chamados/services/resolver_caso.py:190`.

### Contagem contra `0c62ce892e4a`

Medida pelo `git diff --numstat` solicitado.

| Categoria | Antes | Depois | Teto |
|---|---:|---:|---:|
| Produto | 139 | **140** | 145 |
| Testes | 190 | **190** | 190 | [nao verificado]

A contagem efetiva de produto na base foi 139, ante os 144 informados no brief. O crescimento foi de uma linha.

### Ciclo de imports

- `ponto.signals` é carregado pelo `ready`, após os modelos. `app/ponto/apps.py:8`.
- Seus demais importadores de produção são `app/ponto/services/par_relampago_na_lista.py:318`, `:517` e `app/chamados/management/commands/backfill_fio_morto_e4b.py:197`, todos com imports locais.
- Entre os importadores de `colaboradores.models` estão `app/ponto/models.py:6`, `app/chamados/models.py:9`, `app/escala/models.py:6` e `app/core/signals.py:14`. A leitura desses caminhos indica ausência de ciclo novo.

### Quatro defeitos a plantar

| Arquivo e linha | Trecho literal | Troca | Caso que deve cair |
|---|---|---|---|
| `app/colaboradores/models.py:453` | `posto_da_pessoa_trocado.send(sender=Colaborador, colaborador_id=self.pk)` | Restaurar o import tardio e a chamada direta | `test_import_tardio_contra_o_ar.sh` |
| `app/ponto/signals.py:338` | `@receiver(posto_da_pessoa_trocado)` | Apagar a linha | `test_evento_so_para_posto_gravado_e_commit` |
| `app/templates/chamados/partials/_resolver_pessoa.html:87` | `{{ colab.posto.latitude\|default_if_none:''\|unlocalize }}` | Usar `caso.chamado.contexto_json.posto_lat` | `test_mapa_com_coordenadas_e_texto_sem_os_pontos` |
| `app/chamados/services/resolver_caso.py:204` | `blat=lat, blon=lon, dist=dist,` | Trocar `dist=dist` por `dist=occ.get('distancia_metros')` | Mesmo teste do mapa |

AST dos cinco arquivos e `git diff --check` passaram. Diff entregue na cópia, sem commit. [nao verificado]

RED, mutantes e suíte pela sessão **[nao verificado]**. [nao verificado]

## 30/12 11:14 · sessao 704317ef5b55 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

RESUMO: achado | correcoes 12 | PISTA 51 | FABRICA 81 | MADRUGADA 12 | MAQUINA 4 | proximo: AVISO | onde: bin/tests/test_tentativa.sh:125

## 1. Conferência da soma

**148 de 148. Nenhuma repetição, falta ou sobra.** Comparei os nomes da tabela fornecida com os arquivos da árvore. A contagem coincide com a bateria verde. (x_2_tabela.md:5-152; x_4_bateria_verde.txt:3; bin/suite_impacto_host.sh:21)

A bateria verde dispensou 14 casos do selo `test_tentativa.sh` por falta do systemd de usuário. (x_4_bateria_verde.txt:2) [nao verificado]

O hash informado coincide com o do anexo. A cópia local não contém o repositório Git necessário para confirmar seu HEAD. [nao verificado]

## 2. Os 11 selos originalmente em MAQUINA e MADRUGADA

| Selo | Fato vivo que consulta | Lugar mantido |
|---|---|---|
| cpuset_de_teste | Containers ativos e seus cpusets. `bin/tests/test_cpuset_de_teste.sh:48-76` | MAQUINA |
| ensaio_fora_do_postgres_de_prod | Catálogo de bancos do PostgreSQL de produção. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:34-52` | MAQUINA |
| import_tardio_contra_o_ar | Commit registrado no carimbo do deploy. `bin/import_tardio_contra_o_ar.py:45-55` | MAQUINA |
| publicacao_sem_nome | Nomes atuais do banco e arquivos do repositório público. `bin/tests/test_publicacao_sem_nome.sh:30-79` | MAQUINA |
| baixa_diferida_host | Pacotes existentes na `.esteira`. `bin/tests/test_baixa_diferida_host.sh:47-63` | MADRUGADA |
| cortes_registrados | Cortes, idade dos registros e pausa local. `bin/tests/test_cortes_registrados.sh:11-69` | MADRUGADA |
| deck_tamanho | Arquivo externo do deck e histórico Git. `bin/tests/test_deck_tamanho.sh:15-45` | MADRUGADA |
| fabricante_seco | Crontab efetivamente instalado. `bin/tests/test_fabricante_seco.sh:233-256` | MADRUGADA |
| hook_mensagem_em_toda_copia | Worktrees e hooks instalados. `bin/tests/test_hook_mensagem_em_toda_copia.sh:28-53` | MADRUGADA |
| hook_nao_e_copia | Arquivo efetivo do hook pre-push. `bin/tests/test_hook_nao_e_copia.sh:28-55` | MADRUGADA |
| hook_stop_vivo | Configuração instalada, execução do hook e idade da trilha. `bin/tests/test_hook_stop_vivo.sh:21-74` | MADRUGADA |

O estado atual dessas dependências é [nao verificado].

## 3. Selos com dependência viva esquecida

Cinco correções de lugar.

- `test_handoff_sessao.sh`: de PISTA para MADRUGADA, porque confere o hook instalado na máquina. (bin/tests/test_handoff_sessao.sh:15-19)
- `test_commit_so_o_declarado.sh`: de FABRICA para MADRUGADA, porque confere o pre-commit efetivamente instalado. (bin/tests/test_commit_so_o_declarado.sh:57-61)
- `test_vigia_logins.sh`: de FABRICA para MADRUGADA, porque chama o vigia que consulta os logs recentes do container. (bin/tests/test_vigia_logins.sh:43-47; bin/vigia_logins.sh:45)
- `test_trava_a_vazia_le_a_pausa.sh`: de FABRICA para MADRUGADA, porque consulta a pausa real e o contador que lê o log do fabricante. (bin/tests/test_trava_a_vazia_le_a_pausa.sh:19-34; bin/trava_a_vazia.sh:21-48)
- `test_segredo_fora_do_argv.sh`: de FABRICA para MADRUGADA, porque verifica a permissão do arquivo de ambiente existente em `logs/`. (bin/tests/test_segredo_fora_do_argv.sh:49-55)

O caminho fixo `/home/ronald/saas-hasner` recebe a montagem da candidata durante a bateria. Isso permite manter `test_sem_arquivo_de_mount.sh` na PISTA. (bin/suite_impacto_host.sh:340-369; bin/tests/test_sem_arquivo_de_mount.sh:23-26)

## 4. Conferência da FABRICA

Dos 15 sorteados, dois precisam mudar, `test_tentativa.sh` e `test_trava_a_vazia_le_a_pausa.sh`. (bin/tests/test_tentativa.sh:125-143; bin/tests/test_trava_a_vazia_le_a_pausa.sh:19-34)

Os outros 13 passaram pelo critério.

| Selo sorteado | Evidência |
|---|---|
| rc_sem_colher_trava_vencida | Processo de ensaio. `bin/tests/test_rc_sem_colher_trava_vencida.sh:36-68` |
| disjuntor_agentes_em_fluxo | Ensaio temporário. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:23-35` |
| suite_pouso_na_pista | Aplicativos sintéticos. `bin/tests/test_suite_pouso_na_pista.sh:114-139` |
| codex_pergunta | Executor simulado. `bin/tests/test_codex_pergunta.sh:2-16` |
| parei_estaciona_so_a_obra | Registro sintético. `bin/tests/test_parei_estaciona_so_a_obra.sh:13-26` |
| sondas_rollback | AST do instrumento. `bin/tests/test_sondas_rollback.sh:8-13` |
| selo_proporcao | Repositório sintético. `bin/tests/test_selo_proporcao.sh:12-34` |
| medicao_de_cron_nao_expira | Cron e relógio simulados. `bin/tests/test_medicao_de_cron_nao_expira.sh:43-73` |
| codex_estado_evento | Ensaio temporário. `bin/tests/test_codex_estado_evento.sh:2-8` |
| pista_certifica | Docker simulado. `bin/tests/test_pista_certifica.sh:8-31` |
| deploy_reload_gracioso | Docker simulado. `bin/tests/test_deploy_reload_gracioso.sh:9-15` |
| raia_declarada_no_estado | Git temporário. `bin/tests/test_raia_declarada_no_estado.sh:39-55` |
| crons_sh_nao_passa_o_crontab_do_host | Crontab simulado. `bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:45-67` |

A busca por dependências reais de `app/`, fora de `app/docs/`, revelou sete correções adicionais.

- `test_tentativa.sh`: de FABRICA para PISTA, porque varre código real de `bin/` e `app/`. (bin/tests/test_tentativa.sh:125-143)
- `test_mao_unica.sh`: de FABRICA para PISTA, porque copia código real dos juízes e da esteira. (bin/tests/test_mao_unica.sh:285-298)
- `test_wrapper2_lista_fechada.sh`: de FABRICA para PISTA, porque copia código do produto para o ensaio. (bin/tests/test_wrapper2_lista_fechada.sh:245-266)
- `test_recursos_sourced.sh`: de FABRICA para PISTA, porque varre `app/` real. (bin/tests/test_recursos_sourced.sh:26-35)
- `test_montagem_vem_do_arvore_do_push.sh`: de FABRICA para PISTA, porque consulta os arquivos estáticos reais. (bin/tests/test_montagem_vem_do_arvore_do_push.sh:92-98)
- `test_vigia_arvore_delega_no_relato.sh`: de FABRICA para PISTA, porque exige a existência de código em `app/core/`. (bin/tests/test_vigia_arvore_delega_no_relato.sh:25-35)
- `test_rm_com_guarda.sh`: de FABRICA para PISTA, porque consulta diretórios e metadados de `app/`. (bin/tests/test_rm_com_guarda.sh:176-191)

**As duas leituras aplicaram o critério de forma diferente.** A primeira colocou o censo na PISTA pela dependência de `app/core/`. A segunda conservou na FABRICA selos com essa mesma dependência. (bin/tests/test_censo_antes_da_vaga.sh:1368; bin/tests/test_mao_unica.sh:286; bin/tests/test_wrapper2_lista_fechada.sh:245)

## 5. Incidente de origem e data

Dez selos sorteados.

| Selo | Conferência |
|---|---|
| grep_q_sem_sigpipe | SIGPIPE, 08/11. Confirmado no cabeçalho. `bin/tests/test_grep_q_sem_sigpipe.sh:2-8` |
| hook_stop_vivo | Hook mudo, 28/09. Confirmado no cabeçalho. `bin/tests/test_hook_stop_vivo.sh:2-10` |
| crons_sh_nao_passa_o_crontab_do_host | Obra confirmada no cabeçalho. Data [nao verificado]. `bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:2-5` |
| disco_estado | VIGIA-DISCO-V2, 26/11. Confirmado no cabeçalho. `bin/tests/test_disco_estado.sh:2-4` |
| atomicidade_da_porta | Dois erros 500, 22/10. Confirmado no cabeçalho. `bin/tests/test_atomicidade_da_porta.sh:2-12` |
| pista_admissao | Registro de criação em 19/12. Data do incidente [nao verificado]. `x_6_registro.md:526` |
| furo_encadeado_ao_cartorio | Finalidade confirmada. Incidente e data de origem [nao verificado]. `bin/tests/test_furo_encadeado_ao_cartorio.sh:2-12` |
| handoff_sessao | HIGIENE-DE-CONTEXTO, 01/10. Confirmado no cabeçalho. `bin/tests/test_handoff_sessao.sh:2-9` |
| hook_mensagem_em_toda_copia | HOOKMSG, 14/11. Confirmado no cabeçalho. `bin/tests/test_hook_mensagem_em_toda_copia.sh:2-10` |
| selo_proporcao | PROPORCAO-POR-RISCO, 11/11. Confirmado no cabeçalho. `bin/tests/test_selo_proporcao.sh:2-8` |

## 6. Contagem corrigida

Reconstituí exatamente a contagem original de x_5 usando a maior medida disponível de cada selo em 22/12. Apliquei as 12 mudanças pelo mesmo critério. (x_5_contagem.txt:2; x_2_tabela.md:5-152) [nao verificado]

| Lugar | Selos | Segundos medidos | Sem medida |
|---|---:|---:|---:|
| PISTA | 51 | 1.394 | 22 |
| FABRICA | 81 | 1.548 | 42 |
| MADRUGADA | 12 | 26 | 6 |
| MAQUINA | 4 | 87 | 0 |
| **Total** | **148** | **3.055** | **70** |

**MAQUINA fica com 1 minuto e 27 segundos medidos.** O tempo efetivo após a mudança permanece [nao verificado].

### AVISO AO RONALD

Quando abrir o passo 1, comece por provar os selos no ambiente de destino, garantindo a execução dos 14 casos hoje dispensados do `test_tentativa.sh`. Assim, o alívio preservará todas as provas obrigatórias. (x_4_bateria_verde.txt:2; bin/tests/test_tentativa.sh:301-309)

## 30/12 11:11 · sessao f938c2d8f049 · - · - · origem=Ronald (tmux)

**Item 4 — 15 sorteados, 2 classificados incorretamente.**

- `test_tentativa.sh: de FABRICA para PISTA, porque varre os leitores do registro em bin/ e app/ reais. (bin/tests/test_tentativa.sh:125-143)` Sem medida.
- `test_trava_a_vazia_le_a_pausa.sh: de FABRICA para MADRUGADA, porque consulta a pausa e o log atual do fabricante. (bin/tests/test_trava_a_vazia_le_a_pausa.sh:19-34; bin/trava_a_vazia.sh:21-48)` Sem medida.

Outros erros encontrados na busca por dependências de `app/`:

- `test_mao_unica.sh: de FABRICA para PISTA, porque copia o registro de juízes e esteira_vigia reais. (bin/tests/test_mao_unica.sh:285-298)` 46/53 s.
- `test_wrapper2_lista_fechada.sh: de FABRICA para PISTA, porque copia o mesmo código do produto para o ensaio. (bin/tests/test_wrapper2_lista_fechada.sh:245-266)` 71 s.
- `test_recursos_sourced.sh: de FABRICA para PISTA, porque varre bin/ e app/ reais. (bin/tests/test_recursos_sourced.sh:26-35)` 2 s.
- `test_montagem_vem_do_arvore_do_push.sh: de FABRICA para PISTA, porque consulta a presença dos arquivos estáticos no ambiente de ensaio. (bin/tests/test_montagem_vem_do_arvore_do_push.sh:92-98)` Sem medida.
- `test_vigia_arvore_delega_no_relato.sh: de FABRICA para PISTA, porque exige a existência de app/core/esteira_vigia.py. (bin/tests/test_vigia_arvore_delega_no_relato.sh:25-35)` Sem medida.

Os outros 13 sorteados podem permanecer na FABRICA:

| Selo | Evidência |
|---|---|
| rc_sem_colher_trava_vencida | Cópia, processo próprio. `bin/tests/test_rc_sem_colher_trava_vencida.sh:36-68` |
| disjuntor_agentes_em_fluxo | Ensaio temporário. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:23-35` |
| suite_pouso_na_pista | Aplicativos sintéticos. `bin/tests/test_suite_pouso_na_pista.sh:114-139` |
| codex_pergunta | Executor falso. `bin/tests/test_codex_pergunta.sh:2-16` |
| parei_estaciona_so_a_obra | RELATO e BACKLOG sintéticos. `bin/tests/test_parei_estaciona_so_a_obra.sh:13-26` |
| sondas_rollback | AST do instrumento. `bin/tests/test_sondas_rollback.sh:8-13` |
| selo_proporcao | Git sintético. `bin/tests/test_selo_proporcao.sh:12-34` |
| medicao_de_cron_nao_expira | Crontab e relógio simulados. `bin/tests/test_medicao_de_cron_nao_expira.sh:43-73` |
| codex_estado_evento | Ensaio sintético, unit transitória facultativa. `bin/tests/test_codex_estado_evento.sh:2-8` |
| pista_certifica | Docker simulado. `bin/tests/test_pista_certifica.sh:8-31` |
| deploy_reload_gracioso | Docker simulado. `bin/tests/test_deploy_reload_gracioso.sh:9-15` |
| raia_declarada_no_estado | Git temporário. `bin/tests/test_raia_declarada_no_estado.sh:39-55` |
| crons_sh_nao_passa_o_crontab_do_host | Crontab simulado. `bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:45-67` |

A aplicação do critério foi inconsistente. A primeira leitura considerou dependência real de `app/core/` como motivo de PISTA (`bin/tests/test_censo_antes_da_vaga.sh:1368`), mas a segunda conservou em FABRICA selos que copiam código desse mesmo diretório (`bin/tests/test_mao_unica.sh:286`, `bin/tests/test_wrapper2_lista_fechada.sh:245`).

## 30/12 11:10 · sessao a4f2c3c20bb0 · - · - · origem=Ronald (tmux)

Achados do item 3:

- `test_handoff_sessao.sh`: de PISTA para MADRUGADA, porque confere os hooks instalados e a raiz efetiva das montagens Git (bin/tests/test_handoff_sessao.sh:15–19,80–82,129–130).
- `test_commit_so_o_declarado.sh`: de FABRICA para MADRUGADA, porque confere o `pre-commit` efetivamente instalado (bin/tests/test_commit_so_o_declarado.sh:57–61).
- `test_vigia_logins.sh`: de FABRICA para MADRUGADA, porque chama o vigia que consulta logs recentes do container de produção (bin/tests/test_vigia_logins.sh:43–47; bin/vigia_logins.sh:45).

Outras correções pelo critério FABRICA:

- `test_rm_com_guarda.sh`: de FABRICA para PISTA, porque consulta metadados e diretórios de `app/` (bin/tests/test_rm_com_guarda.sh:176–191).
- `test_recursos_sourced.sh`: de FABRICA para PISTA, porque varre código em `app/` (bin/tests/test_recursos_sourced.sh:31).
- `test_montagem_vem_do_arvore_do_push.sh`: de FABRICA para PISTA, porque confere `app/staticfiles` (bin/tests/test_montagem_vem_do_arvore_do_push.sh:92–98).

O executor monta a candidata no caminho fixo da produção (bin/suite_impacto_host.sh:340–369). Portanto, esse caminho sozinho não demonstra dependência da produção.

`test_tentativa.sh` e `test_codex_estado_evento.sh` podem permanecer na FABRICA com barramento systemd de usuário disponível, pois exercitam serviços de ensaio (bin/tests/test_tentativa.sh:301–309; bin/tests/test_codex_estado_evento.sh:101–109).

O verde informado não comprova que `test_vigia_logins.sh` conseguiu acessar o log, dada a ocultação de `/run` pelo executor e a tolerância à falha na consulta (bin/suite_impacto_host.sh:241–243; bin/vigia_logins.sh:45).

## 30/12 11:10 · sessao 7b5e1d3e9041 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 3 | fila 2 | proximo: reduzir escopo e provar o alcance gravado do arquivo | onde: app/chamados/services/competencia_trancada.py:270

## 1. Os bloqueios

| Caso | Medida fornecida | Decisão |
|---|---:|---|
| B1 | 7 chamados | Bloqueia. |
| B2 | 310 disputas mistas abertas | Bloqueia. |
| B3 | 35 resgates por resposta | Fila. |
| B4 | 1 incompatibilidade restante no core e no processo avulso | Bloqueia. |

Fontes: `x_2_medida.txt:4-6`, `x_6_dois_elos.txt:7-18`.

**B1 — Real pela porta de produção.**

1. Chamado de outubro recebe pergunta de novembro pela disputa existente.
2. O juiz passa a considerar novembro como sua competência.
3. Arquivar novembro cala a pergunta antes da seleção definitiva.
4. O chamado volta a ser classificado em outubro e escapa do encerramento.

Mistura o alcance dos meses em silêncio. Dinheiro gravado errado [nao verificado]. `app/chamados/services/disputa_emissao.py:581`, `app/chamados/juizes.py:2694`, `app/chamados/services/competencia_trancada.py:265-278`.

**B2 — Real pela porta de produção.**

1. Uma disputa contém perguntas de novembro e dezembro.
2. Arquivar novembro cala a primeira pergunta.
3. Validar dezembro encerra a disputa por `veredito`.
4. Devolver novembro devolve a vitalidade da pergunta antiga, mas a disputa permanece fechada.
5. O aplicativo oferece a pergunta somente no histórico.

Há perda silenciosa da possibilidade de responder pelo aplicativo. Dinheiro errado [nao verificado]. `app/chamados/services/validacao.py:904`, `app/chamados/services/materializacao.py:2377`, `app/chamados/services/competencia_trancada.py:399`, `app/chamados/services/pergunta_no_app.py:127`.

**B3 — Real, mas fila.** O resgate libera a pergunta no C6. A tarefa do calendário ainda cala o dia inteiro. Existe a porta alternativa de validação pelo detalhe do chamado, quando a pergunta e a disputa satisfazem suas guardas. `app/chamados/juizes.py:1258`, `app/chamados/services/tarefa_do_dia.py:239,551`, `app/chamados/views.py:544-561`.

Os 35 resgates medidos são por resposta. Quantos sofreriam especificamente o B3 [nao verificado]. `x_2_medida.txt:6`.

## 2. A cura na origem

**Mesma classe literal, B1 e B2? Não.** B1 recalcula a competência. B2 perde o vínculo entre o arquivamento e uma disputa posteriormente encerrada por outra via. Ambos admitem a mesma cura. B3 pertence à leitura da tarefa do dia. `app/chamados/services/competencia_trancada.py:199,399`, `app/chamados/services/tarefa_do_dia.py:551`.

**DECIDIDO PELA LEI L-099 e ENTRADA-DE-OBRA (5): guardar o alcance do ato | contestavel.** `app/docs/LEIS.md:124`, `CLAUDE.md:277-283`.

Na própria `CompetenciaArquivada`, guardar:

- IDs dos chamados selecionados e seus dias de competência antes do silêncio.
- IDs das disputas e perguntas vivas alcançadas, inclusive as disputas mistas.
- O instante do ato, que já existe e identifica sua geração.

A confirmação grava o alcance junto do estado e da trilha. O encerramento e a devolução leem esse alcance. As portas existentes continuam conferindo vitalidade, motivo, permissões e tranca financeira. `app/chamados/models.py:41,473,1889,2379`, `app/chamados/services/competencia_trancada.py:265`.

Isso permite substituir ou apagar estes trechos acrescentados pelo diff:

| Arquivo | Trecho que perde a função |
|---|---|
| `competencia_trancada.py:194-205` | Seleção de devolução pelo mês recalculado. |
| `competencia_trancada.py:217-224` | Redescoberta das disputas depois do silêncio. |
| `competencia_trancada.py:274-278` | Nova varredura de travas depois da confirmação. A trava coletiva existente pode preceder a seleção. |
| `competencia_trancada.py:381-405` | Redescoberta de chamados e disputas para devolver. |
| `models.py:1887-1892` | Conferência do mês recalculado para autorizar o encerramento do arquivo. |

Referência da trava coletiva existente: `app/chamados/models.py:3339`.

## 3. Teto e redução de escopo

A obra alcança potencialmente 2.997 chamados de 411 pessoas. Os afetados distintos por B2 e os minutos por competência estão [nao verificado]. Os sete casos de B1, isoladamente, justificariam lista ao DP pelo limite da ENTRADA-DE-OBRA. A correção conjunta aproveita a obra mensal já autorizada. `x_2_medida.txt:2-5`, `CLAUDE.md:263-272`.

Com o teto cheio, **não aprovo acrescentar a cura integral ao diff atual**.

Reduzo uma função: o resgate individual específico do arquivo mensal fica para depois. Permanecem Arquivar mês, Devolver mês e o toque administrativo por dia. Os resgates individuais anteriores continuam pelas suas portas existentes. O dono perde temporariamente a possibilidade de devolver apenas um chamado do arquivo mensal. `app/chamados/juizes.py:1258,1270`, `app/chamados/views_arquivar.py:81-115`.

Estimativa de linhas da revisão, descontando somente trechos introduzidos pelo diff. Contagem efetiva [nao verificado].

| Produto | Entram | Saem |
|---|---:|---:|
| `competencia_trancada.py` | 42 | 42 |
| `models.py` | 9 | 15 |
| Migration `0066` | 1 | 0 |
| `juizes.py` | 12 | 25 |
| `fechamento.py` | 4 | 10 |
| Comando de encerramento | 3 | 1 |
| `views_arquivar.py` | 5 | 15 |
| `carga_pergunta_viva.py` | 2 | 4 |
| `raiox.py` | 1 | 1 |
| **Total** | **79** | **113** |

Estimativa de produto final: **366/400**. [nao verificado].

| Testes | Entram | Saem | [nao verificado]
|---|---:|---:|
| `test_arquivo_competencia.py` | 39 | 43 |
| `test_o44_tranca_nao_barra_o_toque.py` | 2 | 2 |
| `test_o169_cluster_encerrado_sem_lastro.py` | 1 | 0 |
| **Total** | **42** | **45** |

Estimativa de testes final: **497/500**. [nao verificado]. [nao verificado]

As economias de teste vêm da retirada da funcionalidade de resgate mensal individual. As provas das funcionalidades mantidas permanecem exigidas. `app/chamados/tests/test_arquivo_competencia.py:150-190`, `CLAUDE.md:277-283`.

## 4. B4 — Os dois elos

**Mover somente `fechamento.py` para B não fecha.** O elo A já chama `periodo_trancado(com_arquivo=True)`. Durante o intervalo entre os elos, a versão anterior de `fechamento.py` recusaria esse argumento. `app/chamados/juizes.py:1229`, `x_5_produto.diff`, hunk de `fechamento.py:1849`.

A menor alteração é conservar `fechamento.py` em A, expondo sua seleção financeira existente para o C20 combinar com o arquivo dentro de `juizes.py`. Assim desaparece a importação de `CompetenciaArquivada` pelo serviço financeiro. `app/ponto/services/fechamento.py:1854-1864`.

Além disso:

- Mover `cluster_espurio.py` e seu selo de rótulos para A, junto do catálogo do motor. `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:236`.
- Dividir a atualização da allowlist de O44 conforme os leitores que entram em cada elo. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:467`.
- As telas de B entram após a disponibilidade da rota. `app/templates/chamados/partials/_busca_arquivados.html:9`.
- Conferir a saída dos processos antigos antes de publicar B. O HUP deixa sobreviver comandos avulsos. `bin/deploy.sh:302-307`.

A divisão corrigida precisa repetir a sonda x_6. Resultado de zero quebras [nao verificado].

## 5. As quatro filas do laudo

| Fila | Destino | Motivo |
|---|---|---|
| F1 — Transferência | Junto | A devolução encontra os IDs originalmente arquivados. `competencia_trancada.py:381`. |
| F2 — Corrida entre gerações | Junto | O processo confere o instante do ato que recebeu. `models.py:1889`. |
| F3 — Motivo sob trava | Junto | A devolução confere novamente o fechamento e a vitalidade. `competencia_trancada.py:402`. |
| F4 — Palavras da tela | BACKLOG | A contagem pode aproveitar o alcance efetivamente devolvível. A revisão dos rótulos fica em fila. `views_arquivar.py:283`, `_busca_arquivados.html:58`. |

Segunda linha de BACKLOG: **B3 — Resgate individual do arquivo mensal e oferta de validação no calendário**, com a prova pela tarefa do dia. `app/chamados/services/tarefa_do_dia.py:239`.

## 6. Contrato do construtor

### Vermelhos primeiro

Em `app/chamados/tests/test_arquivo_competencia.py`, reutilizar os cenários existentes e acrescentar as seguintes provas pelas portas reais. Nomes propostos [nao verificado].

| Teste | Defeito plantado que deve pegar | [nao verificado]
|---|---|
| `test_RED_mes_do_chamado_guardado_antes_do_silencio` | Recalcular o mês depois de calar e deixar escapar o chamado. |
| `test_RED_devolver_disputa_mista_fechada_por_veredito` | Devolver somente disputas com motivo `competencia_arquivo`. Validar dezembro e conferir novembro pendente no app após a devolução. |
| `test_RED_devolver_apos_transferencia` | Filtrar os IDs guardados exclusivamente pela empresa atual. |
| `test_RED_processo_de_geracao_anterior_recusa` | Aceitar o processo da primeira arquivação durante a segunda. |
| `test_RED_devolver_reconfere_motivo` | Reabrir disputa encerrada deliberadamente pelo administrador enquanto aguardava a trava. |
| `test_RED_resgate_mensal_individual_recusado` | Permitir resgate parcial do arquivo mensal enquanto essa funcionalidade estiver fora do escopo. |

Reaproveitar os testes de exceções, ciclos, crédito da resposta, processo grande e devolução já presentes em `app/chamados/tests/test_arquivo_competencia.py:114,175,212,280,400`.

### Construção

- **`models.py` e migration `0066`:** guardar o alcance na tabela já criada. Conferir geração e pertinência na porta de encerramento. `app/chamados/models.py:41,1889`.
- **`competencia_trancada.py`:** selecionar sob trava antes do silêncio. Confirmar estado, alcance e trilha juntos. Encerrar pela lista guardada. Devolver os IDs dessa lista, preservando outros motivos de fechamento e a tranca financeira. Manter o caso de devolução posterior à reabertura financeira. `app/chamados/services/competencia_trancada.py:244,265,369`.
- **`juizes.py`:** reconhecer o chamado já alcançado pelo arquivo usando seu dia guardado. Manter o juiz de competência para os nascimentos novos. Retirar a exceção específica do resgate individual mensal. `app/chamados/juizes.py:1250-1262,2704`.
- **`fechamento.py`:** manter a fonte financeira e corrigir a dependência entre os elos. `app/ponto/services/fechamento.py:1849`.
- **Comando:** receber e conferir a geração do arquivamento. Preservar o comando financeiro usado para os 166 autorizados, com lista guardada antes. `app/chamados/management/commands/encerrar_por_competencia_trancada.py:14`, `x_3_aval.txt:1`.
- **`views_arquivar.py`, `carga_pergunta_viva.py`, `raiox.py`:** ajustar os leitores à redução do resgate individual. Preservar a prévia, os meses protegidos, as perguntas de conversa e as permissões. `app/chamados/views_arquivar.py:247`, `app/chamados/services/carga_pergunta_viva.py:89`, `app/chamados/services/raiox.py:168`.
- **Catálogo, contador, portas, rotas e templates:** publicar na ordem dos elos corrigidos. `app/chamados/catalogo/motor.py:93`, `app/ponto/services/cluster_espurio.py:145`, `app/core/portas.py:251`, `app/chamados/urls.py:44`.

**Pronto:** B1 e B2 pelas portas reais, financeiro preservado, segunda passagem sem residual, teto respeitado, selos antigos verdes e sonda dos dois elos sem quebra. `app/chamados/tests/test_arquivo_competencia.py:192,239,280`, `CLAUDE.md:175-178`.

A execução, os mutantes, a contagem final de linhas e a comparação financeira estão [nao verificado]. A decisão foi feita em leitura da cópia e dos anexos fornecidos.

## 30/12 11:09 · sessao 86f744c98d29 · - · - · origem=Ronald (tmux)

**Item 2 — os 11 lugares estão coerentes com as dependências.**

| Selo | Lugar | Fato vivo consultado |
|---|---|---|
| `test_cpuset_de_teste.sh` | MAQUINA | Contêineres ativos e seus cpusets, diretamente ou por fotografia. `:48-76` |
| `test_ensaio_fora_do_postgres_de_prod.sh` | MAQUINA | Catálogo de bancos do PostgreSQL de produção. `:34-52` |
| `test_import_tardio_contra_o_ar.sh` | MAQUINA | Commit registrado no `deploy.stamp`. `bin/import_tardio_contra_o_ar.py:45-55` |
| `test_publicacao_sem_nome.sh` | MAQUINA | Nomes atuais do banco e documentos públicos rastreados. `:30-79` |
| `test_baixa_diferida_host.sh` | MADRUGADA | Pacotes existentes na `.esteira`. `:47-63` |
| `test_cortes_registrados.sh` | MADRUGADA | Cortes registrados, idade e pausa local. `:11-69` |
| `test_deck_tamanho.sh` | MADRUGADA | Deck externo e histórico Git. `:15-45` |
| `test_fabricante_seco.sh` | MADRUGADA | Crontab instalado e agenda renderizada. `:233-256` |
| `test_hook_mensagem_em_toda_copia.sh` | MADRUGADA | Worktrees e hooks efetivamente instalados. `:28-53`, `:95-102` |
| `test_hook_nao_e_copia.sh` | MADRUGADA | Arquivo efetivo do hook pre-push. `:28-55` | [nao verificado]
| `test_hook_stop_vivo.sh` | MADRUGADA | Configuração instalada, decisão do hook e data da trilha. `:21-74` |

O estado atual das dependências permanece [nao verificado]. Os caminhos abreviados na tabela referem-se aos respectivos arquivos em `bin/tests/`.

## 30/12 11:05 · sessao 7d22b55ab65d · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

RESUMO: verde | arquivos 74 | PISTA 22 | FABRICA 51 | MADRUGADA 0 | MAQUINA 1 | sem medida 40 | onde: tabela [nao verificado]

Os arquivos citados na tabela ficam em `bin/tests/`. As referências a `x_2_registro.md` correspondem às linhas do anexo enviado no chat. As curas da coluna g são propostas cuja capacidade de aposentar o selo ainda é [nao verificado].

arquivo | a) defeito e origem | b) o que lê | c) protege | d) tempo | e) vermelhos | f) onde | g) cura na origem
--- | --- | --- | --- | --- | --- | --- | ---
test_interrompidas_estado.sh | Obra interrompida permanece esquecida. O261, L-119. | ARQUIVO — BACKLOG e contador (test_interrompidas_estado.sh:2-14) | FABRICA | 2 s (22/12 09:48) | sem registro (x_2_registro.md:3-7) | FABRICA | Retomada automática vinculada ao encerramento da obra interruptora.
test_inventario_gerador.sh | Divergência na geração e retenção do inventário. GRADE-FONTE-EM-DADOS. | ARQUIVO — JSON, histórico sintético (test_inventario_gerador.sh:2-9) | FABRICA | 25 s (22/12 09:48), 24 s (22/12 11:23) | sem registro (x_2_registro.md:8-12) | FABRICA | Inventário e apresentação gerados integralmente da mesma fonte.
test_inventario_pessoal_no_commit.sh | Colunas pessoais sem inventário cegaram o portão do deploy em 01/10. | DOCKER — modelos Django e regras de máscara (test_inventario_pessoal_no_commit.sh:4-35) | SUBIDA | sem medida | vermelho sem motivo escrito (26/12, x_2_registro.md:13-18) | PISTA | Classificação obrigatória de dado pessoal na própria declaração do campo. [nao verificado]
test_juiz_novo_tem_corte.sh | Autoridade concorrente nasceu sem corte em 24/09, divergindo em 650 batidas. | ARQUIVO — juizes.py, CORTES e base histórica (test_juiz_novo_tem_corte.sh:2-38) | PRODUTO | sem medida | sem registro (x_2_registro.md:19-23) | PISTA | Registro de autoridade nova condicionado ao corte correspondente.
test_labels_fonte_unica.sh | Aplicativo omitido da suite deixou defeito invisível por 58 minutos em 24/09. | ARQUIVO — aplicativos, testes e chamadas da suite (test_labels_fonte_unica.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:24-28) | PISTA | Descoberta automática dos aplicativos testáveis por uma única porta. [nao verificado]
test_lei_akita.sh | Violações das regras estruturais da LEI-AKITA, instituída em 23/09. | ARQUIVO — CLAUDE.md, código do produto e Git (test_lei_akita.sh:2-14) | PRODUTO | 132 s (22/12 09:48), 134 s (22/12 11:23) | sem registro (x_2_registro.md:29-33) | PISTA | nenhuma
test_lei_protege_sitio.sh | Alteração de função protegida sem citar sua lei. Tentativa de apagar minutos realizados em 04/10. | ARQUIVO — LEIS.md, diff e commits (test_lei_protege_sitio.sh:8-14,180) | PRODUTO | 2 s (22/12 11:25) | sem registro (x_2_registro.md:34-38) | PISTA | Autorização da alteração vinculada à declaração do sítio protegido. [nao verificado]
test_leis_indice.sh | Corte sem classificação no índice das leis. LEIS-INDICE de 25/09. | ARQUIVO — CORTES.json e LEIS.md (test_leis_indice.sh:2-14) | FABRICA | sem medida | vermelho sem motivo escrito (21/12 e 22/12, x_2_registro.md:39-46; demais datas [nao verificado]) | FABRICA | Gerar índice e classificação dos cortes da mesma fonte estruturada.
test_leitor_dia_estado.sh | Contador omite leitores com derivação própria do dia. PROGRAMA-CELULA-E-O-DIA. | ARQUIVO — código Python e medidor AST (test_leitor_dia_estado.sh:2-12) | PRODUTO | 2 s (22/12 09:50), 2 s (22/12 11:25) | sem registro (x_2_registro.md:47-51) | PISTA | Todos os leitores consumirem exclusivamente o dia decidido pelo juiz.
test_leitores_de_chave.sh | Inventário incompleto de acessos às chaves de ata e DNA. TIPO-NA-FONTE. | ARQUIVO — AST do código Python (test_leitores_de_chave.sh:2-14) | PRODUTO | 140 s (22/12 09:50), 142 s (22/12 11:25) | sem registro (x_2_registro.md:52-56) | PISTA | Acessores tipados obrigatórios para todas as chaves.
test_mao_unica.sh | Classificação incorreta de concorrência entre obras. CUSTO-DE-COORDENACAO-F1. | ARQUIVO — juiz de caminhos, diff e repositório de ensaio (test_mao_unica.sh:2-14) | FABRICA | 46 s (22/12 09:53), 53 s (22/12 11:28) | sem registro (x_2_registro.md:57-61) | FABRICA | nenhuma
test_mapa_juizes.sh | Juiz declarado sem entrada no mapa. LEIS-INDICE de 25/09. | ARQUIVO — juizes.py e MAPA-JUIZES.md (test_mapa_juizes.sh:2-14) | PRODUTO | sem medida | sem registro (x_2_registro.md:62-66) | PISTA | Mapa gerado diretamente do registro de juízes.
test_medicao_de_cron_nao_expira.sh | Medida da sombra desaparecia e podia ressuscitar colisão O107. O112. | ARQUIVO — medidas, placar e crontab simulados (test_medicao_de_cron_nao_expira.sh:2,42-73) | FABRICA | sem medida | sem registro (x_2_registro.md:67-71) | FABRICA | Conservar medida válida até mudança efetiva do comando medido.
test_montagem_vem_do_arvore_do_push.sh | Montagem incompleta derrubou smokes e deixou 2,1 GB de cópias em 03/10. | ARQUIVO — scripts, montagem declarada e staticfiles (test_montagem_vem_do_arvore_do_push.sh:2-14,92-124) | SUBIDA | sem medida | vermelho sem motivo escrito (21/12 e 24/12, x_2_registro.md:72-78) | FABRICA | Pacote fechado com arquivos estáticos e áreas temporárias próprias.
test_nome_numa_varredura.sh | Raspagem repetida ou incompleta de nomes. PUBLICADOR-NUMA-PASSADA. | ARQUIVO — módulo de raspagem e textos sintéticos (test_nome_numa_varredura.sh:11,29-94) | FABRICA | sem medida | sem registro (x_2_registro.md:79-83) | FABRICA | nenhuma [nao verificado]
test_orcamento_contexto.sh | Gatilhos e contagem incorretos de contexto. ORCAMENTO-DE-CONTEXTO. | ARQUIVO — transcript de ensaio, contadores e hooks (test_orcamento_contexto.sh:2-14) | FABRICA | 39 s (22/12 09:54), 39 s (22/12 11:29) | sem registro (x_2_registro.md:84-88) | FABRICA | nenhuma
test_painel_e_do_code.sh | ESTADO confundiu painel do Code com Codex em 29/10. | ARQUIVO — gerador e tmux simulado (test_painel_e_do_code.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:89-93) | FABRICA | Identificação inequívoca da sessão por identificador próprio.
test_papel_prazo_nao_deriva.sh | Cron renomeado para prazo conservava derivação própria. L-101, O221. | ARQUIVO — crons.py, autoridade e código dos leitores (test_papel_prazo_nao_deriva.sh:2-23) | PRODUTO | sem medida | sem registro (x_2_registro.md:94-98) | PISTA | Cron de prazo receber exclusivamente prazo decidido pela autoridade.
test_parei_estaciona_so_a_obra.sh | Parada individual pode paralisar toda a fábrica. DUAS-PARADAS. | ARQUIVO — hooks e RELATO de ensaio (test_parei_estaciona_so_a_obra.sh:2-14) | FABRICA | 2 s (22/12 09:54), 2 s (22/12 11:29) | sem registro (x_2_registro.md:99-103) | FABRICA | Estado de paralisação individualizado por obra na fonte.
test_pista_admissao.sh | Erros na admissão, exclusão e concorrência das pistas. PISTA-PESO. | MAQUINA — processos de ensaio em `/proc`, infraestrutura simulada (test_pista_admissao.sh:2,247-258) | FABRICA | sem medida | vermelho sem motivo escrito (23/12, x_2_registro.md:104-109) | FABRICA | nenhuma
test_pista_certifica.sh | Aceite de suite com ambiente ou execução incompatíveis. SIMPLIFICA-V3. | ARQUIVO — recibos, logs sintéticos e Docker simulado (test_pista_certifica.sh:2-14) | SUBIDA | 4 s (22/12 09:54), 4 s (22/12 11:29) | sem registro (x_2_registro.md:110-114) | FABRICA | Certificação vinculada ao identificador imutável do pacote ensaiado. [nao verificado]
test_placar_conta_o_retido_do_lastro.sh | Quatro chamados retidos sumiram do total em 05/11. | ARQUIVO — formato do comando, placar e Docker simulado (test_placar_conta_o_retido_do_lastro.sh:2-16) | FABRICA | sem medida | sem registro (x_2_registro.md:115-119) | PISTA | Comando emitir total estruturado diretamente ao placar.
test_placar_grade.sh | Placar diverge da grade e dos recibos. PLACAR-DA-GRADE. | ARQUIVO — GRADE-MESTRA.json e publicador (test_placar_grade.sh:2-14) | FABRICA | 2 s (22/12 09:54), 2 s (22/12 11:29) | sem registro (x_2_registro.md:120-124) | FABRICA | Placar publicado exclusivamente como projeção do JSON. [nao verificado]
test_placar_nao_afirma_fora_do_ar.sh | O130 permaneceu declarada fora do ar cinco dias após pousar. | ARQUIVO — placar e ancestralidade Git (test_placar_nao_afirma_fora_do_ar.sh:2-14,29) | FABRICA | sem medida | sem registro (x_2_registro.md:125-129) | PISTA | Gerar situação de entrega do recibo efetivo de publicação.
test_pos_push_fecha_o_topo.sh | Derivado do topo desatualizado após push. O112. | ARQUIVO — scripts de push, pós-push e TICKETS (test_pos_push_fecha_o_topo.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:130-134) | FABRICA | Atualização do derivado na mesma transação lógica do push. [nao verificado]
test_prepush_testa_o_commit.sh | Suite testava árvore de trabalho diferente do commit e podia liberar código não ensaiado. O56. | DOCKER — commit extraído, montagem e staticfiles (test_prepush_testa_o_commit.sh:2-8,104-125) | SUBIDA | sem medida | sem registro (x_2_registro.md:135-139) | PISTA | Ensaiar e publicar o mesmo pacote imutável. [nao verificado]
test_prepush_veredito_e_o_rc.sh | Filtro de saída confundiu veredito e ocultou causa da recusa em 25/09. | ARQUIVO — script e resultados de processos simulados (test_prepush_veredito_e_o_rc.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:140-144) | FABRICA | Veredito estruturado emitido pelo executor da suite. [nao verificado]
test_prompt_virou_item.sh | Cinco ordens registradas como recebidas não existiam no BACKLOG. ESTEIRA-SECA. | ARQUIVO — PROMPTS.md e BACKLOG (test_prompt_virou_item.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:145-149) | FABRICA | Recebimento criar diretamente item identificado na fila.
test_publicacao_sem_nome.sh | Nomes pessoais chegaram ao repositório público em 26/09 e 16/10. | BANCO — lista atual de nomes e arquivos rastreados no repositório público (test_publicacao_sem_nome.sh:23-44,66-79) | FABRICA | 4 s (22/12 09:54), 4 s (22/12 11:29) | sem registro (x_2_registro.md:150-154) | MAQUINA | Publicação exclusivamente por uma porta de raspagem obrigatória, antes de disponibilizar qualquer documento.
test_raia_declarada_no_estado.sh | ESTADO omitia raias ou confundia declaração com existência de processo. RAIAS-ANDAM-JA. | ARQUIVO — declarações, gerador e worktree de ensaio (test_raia_declarada_no_estado.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:155-159) | FABRICA | Gerar ESTADO diretamente do registro único de raias.
test_raias_viva.sh | Bloco de raias ausente ou desatualizado ao mover ordem viva. ACORDA. | ARQUIVO — BACKLOG atual, ponteiro e HEAD (test_raias_viva.sh:2-17,65-84) | FABRICA | sem medida | vermelho sem motivo escrito (22/12, x_2_registro.md:160-166) | FABRICA | Ponteiro e raias mantidos numa única estrutura atualizada conjuntamente.
test_rc_sem_colher.sh | Resultado órfão não acorda a espera ou desaparece da lista. V6-LISTA-ORFAS. | MAQUINA — processos de ensaio, logs e RELATO sintéticos (test_rc_sem_colher.sh:2-14,810,1616) | FABRICA | 207 s (22/12 09:54), 207 s (22/12 11:30) | sem registro (x_2_registro.md:167-171) | FABRICA | Resultado entregue por fila persistente com confirmação explícita de colheita.
test_rc_sem_colher_trava_vencida.sh | Trava vencida não reconhecida como obra parada. TRAVA-VENCIDA. | MAQUINA — processo de ensaio e arquivos temporários (test_rc_sem_colher_trava_vencida.sh:2-3,140-146) | FABRICA | 2 s (22/12 11:33) | sem registro (x_2_registro.md:172-176) | FABRICA | Trava vinculada ao ciclo de vida do trabalho e sua validade.
test_recursos_sourced.sh | Suite disputava CPU com clientes em produção antes de 22/09. | ARQUIVO — recursos.sh e chamadas de containers (test_recursos_sourced.sh:2-14) | SUBIDA | 2 s (22/12 09:58) | sem registro (x_2_registro.md:177-181) | FABRICA | Separação física entre máquinas de produção e testes. [nao verificado]
test_recusa_estado.sh | Recusas do Resolver dia invisíveis ou mal contadas. BO-RESOLVER-DIA-MUDO. | ARQUIVO — leitor, gerador e log sintético (test_recusa_estado.sh:2-9) | PRODUTO | 18 s (22/12 09:58), 21 s (22/12 11:33) | sem registro (x_2_registro.md:182-186) | PISTA | Evento estruturado de recusa consumido diretamente pelo contador.
test_regua_tickets_padrao_de_fatia.sh | Literais entre colchetes barraram push indevidamente em 25/11. | ARQUIVO — régua e repositório descartável (test_regua_tickets_padrao_de_fatia.sh:2-11) | FABRICA | sem medida | sem registro (x_2_registro.md:187-191) | FABRICA | Identificador de fatia em campo estruturado do commit. [nao verificado]
test_relato_afirma_com_prova.sh | RELATO afirmou aplicação em 17 colaboradores sem executar o recálculo. 26/09. | ARQUIVO — checador e textos de ensaio (test_relato_afirma_com_prova.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:192-196) | FABRICA | Publicar atos executados exclusivamente a partir de recibos de execução.
test_relato_guarda_pedido_de_patch.sh | Arquivamento levou contratos de pedidos ainda abertos em 02/10 e 05/10. | ARQUIVO — RELATO e testes que o consultam (test_relato_guarda_pedido_de_patch.sh:2-17) | FABRICA | 43 s (22/12 09:58), 40 s (22/12 11:33) | sem registro (x_2_registro.md:197-201) | PISTA | Contratos de pedidos abertos armazenados separadamente do relato histórico. [nao verificado]
test_relato_prova_no_stop.sh | Afirmação de publicação sem prova passou pelo Stop em 24/10. | ARQUIVO — hook e RELATO sintético (test_relato_prova_no_stop.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:202-206) | FABRICA | Afirmações de publicação geradas pelos recibos correspondentes. [nao verificado]
test_relato_publica_claude_md.sh | Publicação incompleta da lei da fábrica. CLAUDE-MD-NO-RELATO. | ARQUIVO — relato.sh e raspador (test_relato_publica_claude_md.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:207-211) | FABRICA | Manifesto único de documentos a publicar e raspar.
test_reversao_o263.sh | Reversão com fotografia, escopo ou restauração incorretos. INTERVALO-PRE-ASSINALADO-CONTRATO. | ARQUIVO — instrumentos e modelos Django simulados (test_reversao_o263.sh:2-3,221-307) | PRODUTO | sem medida | sem registro (x_2_registro.md:212-216) | PISTA | nenhuma
test_rito.sh | Ritos podem perder resultados, executar portas indevidas ou abrir trabalho sem cópia. CUSTO-DE-COORDENACAO-TURNOS. | ARQUIVO — rito.py e ensaios temporários (test_rito.sh:90-129,162-214) | FABRICA | sem medida | sem registro (x_2_registro.md:217-221) | FABRICA | nenhuma
test_rm_com_guarda.sh | Remoção recursiva com variável desprotegida e limpeza incorreta de montagens. RMDIR-COM-GUARDA. | ARQUIVO — scripts e montagens sintéticas (test_rm_com_guarda.sh:2-14) | FABRICA | 90 s (22/12 09:59), 90 s (22/12 11:34) | vermelho sem motivo escrito (22/12 e 26/12, x_2_registro.md:222-229; demais datas [nao verificado]) | FABRICA | Ciclo de vida das cópias administrado por uma única porta de limpeza.
test_segredo_fora_do_argv.sh | Credencial apareceu em transcript de chat em 25/09. | ARQUIVO — comandos de bin/, CLAUDE.md e skills (test_segredo_fora_do_argv.sh:2-14,32-34) | FABRICA | sem medida | sem registro (x_2_registro.md:230-234) | FABRICA | Injeção de credenciais exclusivamente pelo executor responsável.
test_selo_espera_processo_morde.sh | Comentário disparava selo e parava esteira em 25/09. PRONTA-QUE-NAO-POUSA. | ARQUIVO — selo, scripts e censo_codigo.py (test_selo_espera_processo_morde.sh:2-19) | FABRICA | 2 s (22/12 10:00) | sem registro (x_2_registro.md:235-239) | PISTA | Espera por resultados oferecida por uma única porta obrigatória.
test_selo_nao_nasce_vazio.sh | Arquivo de teste rastreado vazio por três meses. O97 e resync de 30/06. | ARQUIVO — testes rastreados pelo Git (test_selo_nao_nasce_vazio.sh:2-19) | FABRICA | 4 s (22/12 10:00) | sem registro (x_2_registro.md:240-244) | PISTA | Aceite de novo módulo de teste condicionado à execução de seus casos. [nao verificado]
test_selo_proporcao.sh | Alteração de risco classificada indevidamente como B. PROPORCAO-POR-RISCO. | ARQUIVO — diffs sintéticos e regras de classificação (test_selo_proporcao.sh:2-8,39-43) | FABRICA | 8 s (22/12 10:01) | sem registro (x_2_registro.md:245-249) | FABRICA | nenhuma
test_sem_arquivo_de_mount.sh | Docker criou arquivo fantasma que entrou no Git em 28/09. | ARQUIVO — tamanho e proprietário dos arquivos na pasta de trabalho (test_sem_arquivo_de_mount.sh:2-16,23-26) | FABRICA | sem medida | sem registro (x_2_registro.md:250-254) | PISTA | Montagens exclusivamente sobre cópias descartáveis fora da árvore versionada.
test_smoke_lancadores.sh | Lançamento ou encerramento incorreto de smoke. SMOKE-CHROMIUM-ENCERRA-0. | ARQUIVO — lançadores e esteira_vigia.py com processos simulados (test_smoke_lancadores.sh:16-62) | FABRICA | sem medida | sem registro (x_2_registro.md:255-259) | PISTA | Lançamento e encerramento pelo mesmo gerenciador de execução.
test_sombra_bloco_falhou_rc.sh | Resultado de bloco da sombra diverge do retorno e carimbo. CRON-NAO-CABE-SOMBRA-87-MIN. | ARQUIVO — sombra.sh, comandos e carimbos de ensaio (test_sombra_bloco_falhou_rc.sh:2,60-85) | SUBIDA | sem medida | sem registro (x_2_registro.md:260-264) | FABRICA | Carimbo produzido pelo resultado efetivo do bloco.
test_sombra_captura_teste.sh | Máscara perde identidade de colaborador de teste antes da captura. INTERVALO-PRE-ASSINALADO-CONTRATO. | ARQUIVO — sombra.sh e sombra_cobertura.py (test_sombra_captura_teste.sh:14-16,67-97) | FABRICA | sem medida | sem registro (x_2_registro.md:265-269) | PISTA | Identificação de registros de teste independente dos campos mascarados. [nao verificado]
test_sombra_guarda_num_sitio.sh | Guarda da sombra duplicada durante abertura da porta de execução em 10/10. | ARQUIVO — código de sombra.sh (test_sombra_guarda_num_sitio.sh:2-19) | SUBIDA | sem medida | sem registro (x_2_registro.md:270-274) | FABRICA | Banco de ensaio inacessível pelas credenciais e conexões de produção.
test_sombra_texto_todo.sh | Texto pessoal livre chega legível à cópia de testes. Obra de 29/12. | ARQUIVO — regras de máscara e textos sintéticos (test_sombra_texto_todo.sh:12-57) | FABRICA | sem medida | sem registro (x_2_registro.md:275-279) | FABRICA | Tratamento obrigatório de texto pessoal pela classificação do campo na fonte. [nao verificado]
test_sondas_rollback.sh | Sonda de leitura pode gravar dados. SONDA-PARA-O-RONALD. | ARQUIVO — envelope transacional e script de sondas (test_sondas_rollback.sh:2-12) | PRODUTO | sem medida | sem registro (x_2_registro.md:280-284) | FABRICA | Sondas executadas com conexão de banco estritamente somente leitura.
test_suite_impacto.sh | Seleção omite testes afetados ou aceita recorte quando exige inteira. SUITE-POR-IMPACTO. | ARQUIVO — mapa e repositórios de ensaio (test_suite_impacto.sh:4; test_suite_impacto.py:797-855) | FABRICA | 16 s (22/12 10:01) | sem registro (x_2_registro.md:285-289) | FABRICA | nenhuma [nao verificado]
test_suite_impacto_host_mundo.sh | Selos de host escapam do isolamento ou ensaiam árvore errada. SELOS-LENTOS-CENSO-300. | ARQUIVO — Git, configuração da sombra, isolamento e Docker simulado (test_suite_impacto_host_mundo.sh:2-8,169-172) | FABRICA | 2 s (22/12 10:01) | sem registro (x_2_registro.md:290-294) | PISTA | Executor isolado receber exclusivamente pacote identificado e seus insumos.
test_suite_motivo.sh | Suite inteira sem motivo válido causa fila e disputa. TRAVA-MENOS-FILA-COM-SELO. | ARQUIVO — suite real, trava e régua simuladas (test_suite_motivo.sh:2-10) | FABRICA | 96 s (22/12 10:01) | FORMA 17/12, fora da lista com zero vermelhos vivos; vermelho sem motivo escrito 19/12 (x_2_registro.md:295-302) | FABRICA | Solicitação de suite criada com finalidade obrigatória e estruturada. [nao verificado]
test_suite_pista_c16.sh | Rota aceita pode devolver retorno errado ou cair indevidamente na VM. PISTA3-NA-ESTEIRA c16. | ARQUIVO — instrumentos copiados, relógio fixo e efeitos simulados (test_suite_pista_c16.sh:2-14) | FABRICA | 22 s (22/12 10:03) | sem registro (x_2_registro.md:303-307) | FABRICA | Roteamento e resultados gove

[truncado em 20000 de 27289 caracteres]

## 30/12 11:05 · sessao db92e6643bb8 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

RESUMO: verde | arquivos 74 | PISTA 23 | FABRICA 41 | MADRUGADA 7 | MAQUINA 3 | sem medida 30 | onde: tabela [nao verificado]

```text
arquivo | a) defeito e origem | b) o que le | c) protege | d) tempo | e) vermelhos | f) onde | g) cura na origem

bin/tests/test_achado_por.sh:2 | Commit de cura sem autoria do achado. QUEM-ACHA-O-BUG, 26/10 | ARQUIVO (git) | FABRICA | sem medida | vermelho sem motivo escrito 18/12 e 19/12 (x_2_registro.md:3) | PISTA | Gerar o trailer na porta unica de registro da cura.
bin/tests/test_acorda.sh:2 | Coordenacao que nao acorda a obra. ACORDA FATIA 2 | ARQUIVO (raiz sintetica) | FABRICA | 59/57 s (22/12) | sem registro (x_2_registro.md:10) | FABRICA | Orquestrador unico com transicoes e retomadas garantidas.
bin/tests/test_agente_no_modelo.sh:3,482 | Agente aberto com papel, modelo ou escopo indevido. AGENTE-NO-MODELO | ARQUIVO | FABRICA | 18/21 s (22/12) | sem registro (x_2_registro.md:15) | PISTA | Admissao por uma unica porta com papel e escopo tipados.
bin/tests/test_apagar_residuo_tudo_ou_nada.sh:2 | Limpeza parcial fez quatro residuos mudarem de classe em 01/10 | ARQUIVO (pacotes e git sinteticos) | FABRICA | sem medida | sem registro (x_2_registro.md:20) | FABRICA | Retirada atomica do pacote e classificacao independente dos arquivos internos.
bin/tests/test_artefato_de_estado.sh:2,21 | Carimbo obsoleto tomado como prova boa. O3, cinco casos em 22/09 | ARQUIVO (censo e leitores) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:25) | PISTA | Estado tipado, com dono, validade e leitor unico obrigatorio.
bin/tests/test_atomicidade_da_porta.sh:2 | Select_for_update sem transacao. Dois erros 500 na porta HE, 22/10 | ARQUIVO (AST) | PRODUTO | 8/10 s (22/12) | vermelho sem motivo escrito 28/12 (x_2_registro.md:30) | PISTA | Toda escrita passar por porta transacional obrigatoria.
bin/tests/test_avais_na_mesa.sh:2,44 | Aval aberto sem frase pronta ou estado valido. AVAIS NA MESA | ARQUIVO (JSON e Markdown) | FABRICA | sem medida | sem registro (x_2_registro.md:38) | FABRICA | Registro tipado de aval que exija frase e estado na criacao.
bin/tests/test_b3_solta_sozinho.sh:2,2201 | B3 continua travado depois da cura. B3-POR-EFEITO | ARQUIVO (raiz sintetica) | FABRICA | 92/98 s (22/12) | FORMA 17/12 (fora da lista); vermelho sem motivo escrito 17–18/12; PRAZO 19 e 21/12 (x_2_registro.md:43) | PISTA | Maquina de estados unica para reprovacao, cura e rearme.
bin/tests/test_backup_recusa_lista_vazia.sh:2,27 | Copia termina verde sem cliente ou sem arquivo. DOIS-SIMS, 29/12 | ARQUIVO (Docker e banco simulados) | PRODUTO | sem medida | sem registro (x_2_registro.md:54) | PISTA | Manifesto obrigatorio com copia confirmada de cada cliente.
bin/tests/test_baixa_diferida_host.sh:2,47 | Fatias concorrentes editam diretamente o registro quente. BAIXA-DIFERIDA, 23/09 | ARQUIVO (.esteira e pacotes sinteticos) | FABRICA | sem medida | sem registro (x_2_registro.md:59) | MADRUGADA | Integrador como unico escritor do registro.
bin/tests/test_bloco_repoe_a_lavra.sh:2 | Dois blocos perdidos em 29/09 por lavra trocada e apostrofo quebrado | ARQUIVO (script da sombra) | FABRICA | sem medida | sem registro (x_2_registro.md:64) | FABRICA | Lavra imutavel por ensaio e chamada estruturada dos comandos.
bin/tests/test_catalogo_le_o_vivo.sh:2 | Catalogo congelado produziu rotulo e efeito errados em 24/09 | ARQUIVO (chamadores no app) | PRODUTO | sem medida | sem registro (x_2_registro.md:69) | PISTA | Eliminar as portas concorrentes de consulta ao catalogo.
bin/tests/test_censo_antes_da_vaga.sh:2,1368 | Construtor admitido sem censo, decisoes ou lei conferida. SELOS-CANON-I1 | ARQUIVO (briefs, git e casos sinteticos) | FABRICA | 210/270 s (22/12) | FORMA 24 e 28/12 (entrada diferente/sem recibo em mutante); PRAZO 28/12 (x_2_registro.md:74) | PISTA | Admissao unica vinculada a recibo estruturado do censo e das decisoes.
bin/tests/test_claude_md_regras_preservadas.sh:2 | Regra ou lapide desaparece durante a dieta do CLAUDE.md. CLAUDE-MD-ENXUTO | ARQUIVO | FABRICA | 11/10 s (22/12) | vermelho sem motivo escrito 20/12 (x_2_registro.md:85) | FABRICA | Regras em fonte canonica versionada, com historico gerado.
bin/tests/test_codex_estado.sh:2 | Publicacao de dado privado ou afirmacao sem prova. CODEX-ESTADO-NO-RELATO | ARQUIVO (JSONL sintetico) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:91) | FABRICA | Publicador que aceite exclusivamente campos publicaveis por contrato.
bin/tests/test_codex_estado_evento.sh:2 | Resposta final deixa de ser publicada por evento. PUBLICA-NO-EVENTO | ARQUIVO (repositorio sintetico; unit transitoria opcional) | FABRICA | 10/8 s (22/12) | sem registro (x_2_registro.md:96) | FABRICA | nenhuma
bin/tests/test_codex_limite.sh:2 | Limite do Codex confundido com outro erro. CODE-CHAMA-CODEX-LIMITE | ARQUIVO (Codex simulado) | FABRICA | 2/2 s (22/12) | sem registro (x_2_registro.md:101) | FABRICA | Resultado tipado de chamada compartilhado pelo wrapper e painel.
bin/tests/test_codex_n_vagas.sh:2 | Admissao desrespeita vagas, exclusividade ou portao de saude. WRAPPER-N-VAGAS | ARQUIVO (Codex, curl e repositorio simulados) | FABRICA | 171/156 s (22/12) | vermelho sem motivo escrito 18/12; PRAZO 20, 21 e 23/12 (x_2_registro.md:106) | FABRICA | Gerenciador central de vagas e leases.
bin/tests/test_codex_papel_estado.sh:2 | Painel atribui papel, origem ou consumo incorretos. CODEX-PADRAO-PRO e PROCEDENCIA | ARQUIVO (trilhas sinteticas) | FABRICA | sem medida | sem registro (x_2_registro.md:117) | FABRICA | Papel, origem e consumo registrados na propria chamada.
bin/tests/test_codex_pergunta.sh:2 | Wrapper aceita escrita fora do escopo ou retorno invalido. CODE-CHAMA-CODEX | ARQUIVO (Codex e git simulados) | FABRICA | 149/141 s (22/12) | FORMA 17/12 (fora da lista); vermelho sem motivo escrito 17/12; PRAZO 16/12 (x_2_registro.md:122) | FABRICA | Isolamento por capacidade e retorno tipado na porta unica.
bin/tests/test_codex_pergunta_mutantes.sh:2 | Guarda do wrapper neutralizada sem deteccao. ORFAOS dos censos, 17/12 | ARQUIVO | FABRICA | 86/84 s (22/12) | sem registro (x_2_registro.md:131) | FABRICA | nenhuma
bin/tests/test_codex_sonda.sh:2 | Sonda entrega dado sem raspagem ou permite escrita. CODEX-SONDA-LEITURA | ARQUIVO (sonda e Codex simulados) | FABRICA | 2/4 s (22/12) | sem registro (x_2_registro.md:136) | FABRICA | Envelope de entrada que somente aceite dados ja raspados.
bin/tests/test_colher_rc.sh:25 | Retorno colhido sem publicar o proximo estado. ACORDA-FATIA2 | ARQUIVO (casos sinteticos) | FABRICA | 2/2 s (22/12) | sem registro (x_2_registro.md:141) | FABRICA | Colheita e transicao do estado no mesmo ato transacional.
bin/tests/test_commit_so_o_declarado.sh:2 | Commit carregou delecao alheia do indice. O57, 26/09 | ARQUIVO (indice simulado) | FABRICA | sem medida | sem registro (x_2_registro.md:146) | FABRICA | Indice isolado por construtor e commit de escopo explicito.
bin/tests/test_copias_por_obra.sh:2 | Regra de retencao das copias desaparece da skill. LIMPEZA-3-ORIGEM | ARQUIVO (skill) | FABRICA | sem medida | sem registro (x_2_registro.md:151) | FABRICA | nenhuma
bin/tests/test_cortes_registrados.sh:2,35 | Corte sem fatia, sem registro ou envelhecido. CORTES-DO-RONALD | ARQUIVO (CORTES, RELATO e prazo) | FABRICA | sem medida | vermelho sem motivo escrito 12 e 19/12 (x_2_registro.md:156) | MADRUGADA | Registro unico com encaminhamento obrigatorio e alarme de prazo.
bin/tests/test_cpuset_de_teste.sh:2,61 | Suite pode disputar nucleos do cliente. Container observado em 25/09 | DOCKER (cpuset dos containers de teste vivos) | FABRICA | 2 s (22/12) | vermelho sem motivo escrito 18/12 (x_2_registro.md:164) | MAQUINA | Separacao fisica da capacidade de teste e da producao.
bin/tests/test_crons_na_documentacao.sh:3,18 | Horarios duplicados nos scripts. Obra CRON-NAO-CABE-SOMBRA-87-MIN | ARQUIVO | FABRICA | sem medida | sem registro (x_2_registro.md:170) | FABRICA | Horario declarado exclusivamente no render canonico.
bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:2 | Check e install divergem ou modo seco escreve. CRON-NAO-CABE-SOMBRA-87-MIN | ARQUIVO (Docker e crontab simulados) | SUBIDA | sem medida | sem registro (x_2_registro.md:175) | FABRICA | Render unico consumido pelas duas portas.
bin/tests/test_deck_tamanho.sh:2,15 | Grafico mistura criterios de tamanho. G1 em 29/08 e G2 em 01/10 | ARQUIVO (deck externo e git) | FABRICA | 6/8 s (22/12) | sem registro (x_2_registro.md:180) | MADRUGADA | Gerar a serie automaticamente pela receita versionada.
bin/tests/test_deploy_portoes_antes_do_migrate.sh:2 | Migration aplicada antes de portao recusar. Quatorze erros 500 em 08/11 | ARQUIVO (deploy e comandos simulados) | SUBIDA | 4/2 s (22/12) | sem registro (x_2_registro.md:185) | FABRICA | Preflight indivisivel antes da primeira alteracao irreversivel.
bin/tests/test_deploy_recusa_conflito.sh:2 | Conflito Git chegou ao bind-mount e derrubou workers em 03/10 | ARQUIVO (arvore, indice e scripts) | SUBIDA | 2 s (22/12) | sem registro (x_2_registro.md:190) | PISTA | Pacote fechado produzido exclusivamente de arvore limpa e validada.
bin/tests/test_deploy_reload_gracioso.sh:2 | Restart de deploy matou cron em andamento e sete elos em 02/11 | ARQUIVO (Docker simulado) | SUBIDA | 34/34 s (22/12) | sem registro (x_2_registro.md:195) | FABRICA | Separar workers de execucao dos processos recarregados no deploy.
bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:2 | Dinheiro le jornada contraditoria aos marcos. 127 templates em 26/09 | ARQUIVO (leitores de dinheiro) | PRODUTO | sem medida | sem registro (x_2_registro.md:200) | PISTA | Retirar o campo obsoleto apos migrar todos os leitores ao juiz.
bin/tests/test_disco_estado.sh:2,31 | Retencao perde arquivo protegido ou painel mente sobre disco. VIGIA-DISCO-V2 | ARQUIVO (git, disco e medicoes sinteticos) | FABRICA | 91/94 s (22/12) | sem registro (x_2_registro.md:205) | PISTA | nenhuma
bin/tests/test_disjuntor.sh:2,1991 | Disjuntores disparam ou liberam fora das condicoes. DISJUNTOR-E-CLEAR-RAPIDO | ARQUIVO (raiz e processos simulados) | FABRICA | 115/114 s (22/12) | FORMA 17/12 (fora da lista); vermelho sem motivo escrito 12–13/12; sem prazo (x_2_registro.md:210) | PISTA | Orquestrador unico com transicoes explicitamente definidas.
bin/tests/test_disjuntor_agentes_em_fluxo.sh:2 | Leitura do transcript excede memoria ou perde estado do agente. HOOK-STOP-9G | ARQUIVO (transcripts sinteticos) | FABRICA | sem medida | sem registro (x_2_registro.md:218) | FABRICA | Estado dos agentes mantido incrementalmente em fonte propria.
bin/tests/test_disjuntor_b3cx.sh:2 | B3 e triagem Codex perdem guardas. ORFAOS dos censos | ARQUIVO (segunda parte do disjuntor) | FABRICA | 50/52 s (22/12) | sem registro (x_2_registro.md:223) | PISTA | Orquestrador unico com transicoes de reprovacao e admissibilidade.
bin/tests/test_ensaio_de_dinheiro_sincroniza_lavra.sh:2 | Ensaio financeiro inicia sem lavra da producao. Ordem de 27/09 | ARQUIVO (script da sombra) | FABRICA | sem medida | sem registro (x_2_registro.md:228) | FABRICA | Lavra de origem obrigatoria e imutavel por ensaio.
bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:2,42 | Banco de ensaio consumia CPU do cliente. Medido em 15/10 | BANCO (pg_database da producao) | FABRICA | 2 s (22/12) | vermelho sem motivo escrito 18/12 (x_2_registro.md:233) | MAQUINA | Isolamento fisico dos bancos e das credenciais de ensaio.
bin/tests/test_esmeril_batida_censo.sh:2 | Escrita fora da porta ou leitura de batida retratada. B5-F1 | ARQUIVO (AST e censo) | PRODUTO | 10/10 s (22/12) | vermelho sem motivo escrito 29/12 (x_2_registro.md:241) | PISTA | Repositorio unico de batidas com leitura e escrita obrigatoriamente mediadas.
bin/tests/test_esmeril_celula_censo.sh:2 | Sitio da familia celula fica sem chamador nem dono. O228 | ARQUIVO (AST e censo) | PRODUTO | 38/39 s (22/12) | FORMA 17/12 (fora da lista) (x_2_registro.md:249) | PISTA | Consumidores e portas declarados como dependencias estruturais.
bin/tests/test_esmeril_chamado_censo.sh:2 | Chamado ou disputa escritos fora das portas. Censo confundiu leitura com escrita em 30/09 | ARQUIVO (AST e censo) | PRODUTO | 49/48 s (22/12) | FORMA 17/12 (fora da lista) (x_2_registro.md:255) | PISTA | Transicoes de chamado e disputa acessiveis exclusivamente por suas portas.
bin/tests/test_esmeril_familias.sh:2 | Contador de familias diverge das fontes declaradas. O137 | ARQUIVO (contratos e censos) | FABRICA | sem medida | sem registro (x_2_registro.md:261) | PISTA | Declaracao unica das familias e do seu estado estrutural.
bin/tests/test_esmeril_turno_censo.sh:2 | Leitores orfaos ou juizes de turno sem uso. O228 | ARQUIVO (AST e censo) | PRODUTO | 37/39 s (22/12) | FORMA 17/12 (fora da lista) (x_2_registro.md:266) | PISTA | Concentrar calculo de turno e marcos em portas com consumidores declarados.
bin/tests/test_esmeril_vinculo_censo.sh:2 | Vinte e quatro leitores escolhiam vinculo pela ordem das vigencias. ESMERIL-MECANICO | ARQUIVO (AST e censo) | PRODUTO | sem medida | sem registro (x_2_registro.md:272) | PISTA | Resolver vinculo exclusivamente pelo juiz do dia.
bin/tests/test_fabricante_backlog.sh:2,17 | Fabricante seco com cortes e obras livres. FABRICANTE-LE-O-BACKLOG, 23/09 | ARQUIVO (BACKLOG e CORTES) | FABRICA | sem medida | sem registro (x_2_registro.md:277) | FABRICA | Fila unica de trabalhos elegiveis com classificacao explicita.
bin/tests/test_fabricante_le_a_ordem.sh:2 | Escalonador sorteia item que espera Ronald. ESTEIRA-SECA, 25/09 | ARQUIVO (BACKLOG e leitor) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:282) | FABRICA | Elegibilidade calculada por uma maquina de estados unica.
bin/tests/test_fabricante_seco.sh:2,240 | Cem pacotes residuais ocupavam alvos livres. BO de 23/09 | MAQUINA (crontab instalado; tambem fila e render) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:287) | MADRUGADA | Fila persistente com liberacao de alvos ao confirmar o commit.
bin/tests/test_fio_estado.sh:2,117 | Painel interpreta errado limiar, idade ou ausencia de carimbo. O261 | ARQUIVO (carimbos sinteticos e comando) | PRODUTO | 2/2 s (22/12) | sem registro (x_2_registro.md:292) | PISTA | Carimbo tipado com veredito emitido pelo proprio vigia.
bin/tests/test_fonte_unica_antes_do_uso.sh:2 | Regua usava funcao antes do source e ficou 36 horas muda. 27/09 | ARQUIVO (scripts) | FABRICA | 4/4 s (22/12) | sem registro (x_2_registro.md:297) | FABRICA | Entrada unica que carregue dependencias antes de executar.
bin/tests/test_furo_encadeado_ao_cartorio.sh:2,15 | Furo perde encadeamento ou ganha minuto proprio; origem nao escrita | ARQUIVO (grade e runner simulados) | PRODUTO | 4/4 s (22/12) | sem registro (x_2_registro.md:302) | PISTA | Agendador que expresse a dependencia diretamente no grafo de tarefas.
bin/tests/test_git_b3_direto.sh:2 | Git do B3 custa processos desnecessarios ou altera retorno. A/B de 13/12 | ARQUIVO (git e codigo) | FABRICA | 20/21 s (22/12) | sem registro (x_2_registro.md:307) | FABRICA | nenhuma
bin/tests/test_grep_q_sem_sigpipe.sh:2 | SIGPIPE inverte veredito de pipeline. Selo de import tardio em 08/11 | ARQUIVO (scripts bin/) | FABRICA | sem medida | sem registro (x_2_registro.md:312) | FABRICA | Busca por conteudo em API unica que preserve o resultado correto.
bin/tests/test_handoff_sessao.sh:2,177 | Handoff truncava texto, contava esperadores ou dependia de Django. HIGIENE-DE-CONTEXTO | ARQUIVO (scripts e raizes sinteticas) | FABRICA | 6/4 s (22/12) | sem registro (x_2_registro.md:317) | PISTA | Handoff gerado diretamente do estado estruturado da sessao.
bin/tests/test_hook_esperando_com_prova.sh:2,110 | Stop libera espera sem produtor ou prende espera comprovada. ESPERA-SEM-TURNO | ARQUIVO (raiz e processos de ensaio) | FABRICA | 14/14 s (22/12) | sem registro (x_2_registro.md:322) | FABRICA | Espera registrada pelo proprio gerenciador do trabalho assincromo.
bin/tests/test_hook_estado_e_a_coluna.sh:2 | Descricao contendo fechado encerrava item aberto. BUG-SOBRA-TIPO-TROCADO, 14/10 | ARQUIVO (BACKLOG e hook) | FABRICA | sem medida | sem registro (x_2_registro.md:327) | FABRICA | Estado tipado em registro independente da descricao.
bin/tests/test_hook_le_o_marcador.sh:2 | Hook recalculava ordem diferente da autoridade. O158 e PLACAR-ESTRUTURAL | ARQUIVO (marcador e hook) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:332) | FABRICA | Consumidores obrigados a consultar o juiz unico da ordem.
bin/tests/test_hook_mensagem_em_toda_copia.sh:2,30 | Commit-msg ausente ou desviado em worktree. HOOKMSG, 14/11 | ARQUIVO (git e hooks instalados) | FABRICA | 6/6 s (22/12) | vermelho sem motivo escrito 17–18/12 (x_2_registro.md:337) | MADRUGADA | Imagem de fabrica com hook unico e configuracao comum obrigatoria.
bin/tests/test_hook_nao_cobra_congelado.sh:2 | Hook cobrava obra congelada pela L-096 em 28/09 | ARQUIVO (hook e fila sintetica) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:344) | FABRICA | Fila com elegibilidade definida pelo mesmo juiz do estado.
bin/tests/test_hook_nao_e_copia.sh:2,27 | Hook copiado usava senha antiga; tres pushes perdidos em 25/09 | ARQUIVO (git e hook instalado) | FABRICA | sem medida | sem registro (x_2_registro.md:349) | MADRUGADA | Instalar delegador unico por configuracao central da fabrica.
bin/tests/test_hook_nao_escreve_parei.sh:2 | Hook escreveu PAREI obsoleto e tomou voz do dono em 28/09 | ARQUIVO (codigo do hook) | FABRICA | sem medida | sem registro (x_2_registro.md:354) | FABRICA | Permissoes distintas para vigia e escritor do registro de decisoes.
bin/tests/test_hook_nao_para_por_processo.sh:2,27 | Esperar processo encerrava turno com fila andavel. Ordem de 02/10 | ARQUIVO (processos simulados) | FABRICA | sem medida | sem registro (x_2_registro.md:359) | FABRICA | Orquestrador decide proximos trabalhos independentemente de tarefas assincronas.
bin/tests/test_hook_parei_casa_id_inteiro.sh:2 | O1 casava O142 por substring. O30, 04/10 | ARQUIVO (hook e casos sinteticos) | FABRICA | sem medida | sem registro (x_2_registro.md:364) | FABRICA | Identificador de obra armazenado em campo proprio e comparado por igualdade.
bin/tests/test_hook_parei_com_andavel.sh:2 | Stop liberou turno apesar de duas obras livres em 23–24/10 | ARQUIVO (fila sintetica) | FABRICA | sem medida | sem registro (x_2_registro.md:369) | FABRICA | Encerramento condicionado ao estado agregado da fila pelo juiz unico.
bin/tests/test_hook_parei_so_lei.sh:2 | Pergunta de lei parava todo turno. PAREI-SO-LEI, 29–30/09 | ARQUIVO (hook e fila sintetica) | FABRICA | sem medida | sem registro (x_2_registro.md:374) | FABRICA | Bloqueios tipados por motivo e dependencia de obra.
bin/tests/test_hook_parei_trava_o_item_em_curso.sh:2 | PAREI de outro assunto parava O261 em 23/10 | ARQUIVO (hook e casos sinteticos) | FABRICA | sem medida | sem registro (x_2_registro.md:379) | FABRICA | Trava vinculada estruturalmente ao identificador do trabalho bloqueado.
bin/tests/test_hook_stop_borda.sh:2 | Aviso se repete sem mudanca de estado. CUSTO-DE-COORDENACAO-F1 | ARQUIVO (raiz e trilha sinteticas) | FABRICA | 81/79 s (22/12) | PRAZO 20/12 (x_2_registro.md:384) | FABRICA | Emissao de avisos pelo evento de transicao do estado.
bin/tests/test_hook_stop_saida_valida.sh:2 | JSON invalido do Stop despejava schema no tmux em 28/09 | ARQUIVO (hook e arvore sintetica) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:390) | FABRICA | Serializador unico das saidas permitidas pelo schema.
bin/tests/test_hook_stop_vivo.sh:2,66 | Hook instalado durante sessao nunca executou. Achado em 28/09 | MAQUINA (settings instalados, decisao atual e trilha do hook) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:395) | MADRUGADA | Inicializacao de sessao com confirmacao efetiva dos hooks carregados.
bin/tests/test_hora_da_secao_nao_e_futura.sh:2 | Horas do RELATO publicadas adiantadas em 24/10 | ARQUIVO (git blame, RELATO e relogio) | FABRICA | 10/13 s (22/

[truncado em 20000 de 22766 caracteres]

_8795 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
