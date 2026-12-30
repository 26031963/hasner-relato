# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 13:35** · publicado em **30/12/2026 13:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 13:35 · sessao 3d7e8e658693 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 6 | fila 2 | proximo: corrigir e verificar novamente | onde: app/ponto/services/geofence.py:409

**Elo 1 — Central**

- **Bloqueia 1.** No histórico, uma mensagem não lida pode deixar o chamado em negrito e a mesma pessoa sem destaque. Os dois leitores usam universos diferentes. `app/chamados/services/painel.py:238,383,516`.
- O placar periódico também atualiza a pílula sem atualizar os negritos da lista. `app/templates/chamados/painel_gestao.html:336,374`.
- A abertura pelo site nasce falsa quando tem texto. A abertura pela equipe fica nula. App e benefício registram a abertura como nota. `app/chamados/services/abertura.py:53,182`, `app/api/views.py:2149`, `app/colaboradores/views.py:2352`.
- **Fila 1.** Modal e recibo do Resolver marcam a abertura como lida. A página independente do fio e o detalhe continuam sem esse carimbo pelo DP. Confirmar o alcance desejado. `app/chamados/views.py:263,784,1045`, `app/chamados/services/resolver_caso.py:330`.

**Elo 2 — Troca de posto**

- **Bloqueia 2.** Chamado legado com batida original fora recebe uma ocorrência nova dentro. A reavaliação passa a considerar somente a lista agregada, esquecendo a original. Pode encerrar indevidamente. `app/ponto/services/geofence.py:366,409`, `app/chamados/services/contexto.py:146`.
- **Bloqueia 3.** A reavaliação decide antes de tomar a trava. Outra batida fora pode entrar no chamado nesse intervalo. A porta de fechamento relê o estado, sem rejulgar as ocorrências. `app/ponto/services/geofence.py:450,457`, `app/chamados/reconciliador.py:578`, `app/chamados/models.py:789`.
- **Bloqueia 4.** Uma edição concorrente do cadastro pode devolver o posto antigo: a gravação integral preserva o posto da instância anterior à trava. O sinal novo então reavalia pelo posto devolvido indevidamente. `app/colaboradores/views.py:1520,1634`, `app/colaboradores/services/colaborador.py:156,176`, `app/colaboradores/models.py:454`.
- As portas examinadas de troca passam pelo save. A escrita em lote recusa posto. `app/colaboradores/views.py:443,849,883,1694`, `app/colaboradores/services/colaborador.py:181`.
- O consumidor é registrado uma vez e agenda a reavaliação após o commit. Duas trocas efetivas na mesma transação podem agendar duas reavaliações. `app/ponto/apps.py:10`, `app/ponto/signals.py:337`.
- A cerca de competência entregue protege escritas de perguntas. O fechamento isolado de um chamado GPS sem pergunta não tem esse veto pelo dia da batida. `app/chamados/reconciliador.py:562`, `app/chamados/services/fio.py:2036`.

**Elo 3 — Gaveta GPS**

- **Bloqueia 5.** Com todas as batidas retiradas, a gaveta ainda oferece “Aceitar a batida” e “Aceitar com advertência”. A porta permite registrar essa aceitação. `app/chamados/services/resolver_caso.py:216`, `app/chamados/services/acoes_chamado.py:223`.
- **Bloqueia 6.** A confirmação protege somente o JSON do chamado. Se outra batida for retirada ou restaurada entre a abertura e a decisão, o conjunto aceito pode divergir do anunciado. `app/chamados/services/acoes_chamado.py:35,346`, `app/chamados/services/fio.py:986`.
- A seleção da linha atualiza o mapa, o rótulo e o ID enviado à recusa. `app/templates/chamados/partials/_js_resolver.html:848`.
- Sem posto ou coordenadas, o raio tem valor padrão e o mapa fica oculto. A gaveta identifica a pessoa sem posto. `app/ponto/services/geofence.py:199`, `app/static/js/geo-colab-map.js:119`, `app/templates/chamados/partials/_resolver_pessoa.html:20`.

**Elo 4 — Uniformes**

- Lista, histórico, PDF e gaveta usam `ler_pedidos`. O prazo do encerrado termina no dia do último passo. `app/colaboradores/views_uniformes.py:42,64,109`, `app/colaboradores/services/uniformes.py:155`.
- Não encontrei dependência da pílula retirada no painel da Central. [nao verificado]

**Elo 5 — Gestão de campo**

- A seleção automática de supervisor muda o estado visual. As gravações examinadas exigem clique ou arrasto e conferem o dono observado sob trava. `app/templates/core/partials/_supervisores_script.html:31,331,528`, `app/colaboradores/services/estrutura.py:304,332`.

**Recarga e comprovação**

- **Fila 2.** Conferir processos avulsos e cron antigos. O painel novo consulta `abertura_lida_dp`, que o modelo antigo desconhece. O cron importa o serviço durante a execução. `app/chamados/services/painel.py:240`, `app/core/management/commands/lavrar_badge_navbar.py:24`.
- O caminho de batida do core usa o serviço de geofence. A execução durante a recarga e a ordem das migrações permanecem [nao verificado]. `app/api/views_core.py:777`.
- Mensagens dos commits, hash Git, testes executados e estado efetivo de produção [nao verificado]. [nao verificado]

## 30/12 13:34 · sessao a33a44b33a41 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar x_1 | onde: app/ponto/apps.py:2

Diff pronto na cópia, sem commit. [nao verificado]

- **H-1** — Aviso próprio com `Signal()` e comentário explicativo. `app/colaboradores/sinais.py:1`.
- **H-2** — Import no topo, emissão preservada. `app/colaboradores/models.py:5` e `:452`.
- **H-3** — Import no topo e conexão preservada com `weak=False`, `**kwargs` e mesmo `dispatch_uid`. `app/ponto/apps.py:2` e `:10`.
- **H-4** — Somente os três arquivos autorizados foram alterados, conforme `git status --short`.

**Teto de produto** — 80 + 2 = **82/82 linhas** contra `cd3ee990ee07d21a6084d3eaf6159917408fb6d5`, incluindo o arquivo novo `app/colaboradores/sinais.py:1`. Zero linhas de teste adicionadas.

**RED e mutante** — O anexo x_1 comprova o vermelho na BASE. O mutante restaura o import tardio de `colaboradores.models` dentro de `ready`. Espera-se que o selo volte a acusá-lo (`bin/tests/test_import_tardio_contra_o_ar.sh:25`).

Resultado do selo após a cura [nao verificado]. Certificação a cargo do Code.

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

_8797 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
