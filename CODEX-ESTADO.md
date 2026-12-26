# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 20:03** · publicado em **26/12/2026 20:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 20:03 · sessao 15ab75803fee · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar recorte de 251 testes e mutantes | onde: app/core/tests/test_smoke_resolver_portas.py:526

- Folga coletiva: renomeado `fim` para `fimLista`, preservando as asserções (app/core/tests/test_smoke_resolver_portas.py:526).
- Responder e encerrar: publica o veredito antes do retorno (app/core/tests/test_smoke_resolver_portas.py:714).
- Cobrar: simula push aceito na fronteira da view e exige um envio aceito por casca (app/core/tests/test_smoke_resolver_portas.py:762).
- Varredura: o outro `const fim` está protegido pelo escopo do laço (:486). O `return` da :428 pertence à navegação entre páginas.
- Nenhuma das três armadilhas encontrada em app/core/tests/test_smoke_drawer_resposta_atrasada.py:16.
- Sintaxe validada e as duas falhas JavaScript reproduzidas e corrigidas com DOM simulado (:526, :714). Recorte Chromium [nao verificado].
- Mutantes para o Code: remover `preencherFim(fim)` em app/templates/chamados/partials/_js_resolver.html:26, apagar o registro de reenvio incerto na :408 e retirar a recusa diária em app/chamados/views_cobrar.py:49. Execução [nao verificado].

LEI-AKITA: origem=app/core/tests/test_smoke_resolver_portas.py:526,714,762; testemunha=app/chamados/views_cobrar.py:49; RED=pista x_2; quem-mais-le=app/core/tests/test_smoke_drawer_resposta_atrasada.py:12; juizes novos=0; padrao=n/a (instrumento).

## 26/12 20:03 · sessao 69a454801720 · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 16 | proximo: Ronald decidir a colisao pre_fechamento/health_crawl; leitura da (b) segue | onde: app/chamados/tests/test_contract_crons.py:372
ITENS: 1 vermelho | 2 verde | 3 verde | 4 verde | 5 verde [nao verificado]

### DIVERGENCIA

- **D1 — Item (1) e Pronto.** O aval manda que “o pre_fechamento e tudo o que vem depois ficam onde estao”. Pela duração de x_2, `pre_fechamento` começa 05:35 e termina 05:38:34, invadindo `health_crawl` em 34 segundos. O B6 exige `assertEqual(len(viol), 0)`, sem tolerância de sobreposição. A colisão precede a mudança proposta, mas impede cumprir a suite verde. Requer decisão do Ronald sobre o vizinho. `app/config/crons.py:443,447`; `app/chamados/tests/test_contract_crons.py:354-373`.

### OBSERVACAO

1. **Conta da sombra:** 13.708 s = 229 min arredondados. 00:13 + 229 + 2 = 04:04. Com backup às 04:25, sobram 21 min e o corredor útil passa a 250 min. A derivação aceita. `app/config/crons.py:269-305`.

2. **Os cinco horários cabem entre si**, pelas durações fornecidas em x_2.

   | Cron | Início | Fim orçado |
   |---|---|---|
   | Backup | 04:25 | 04:25:32 |
   | Check | 04:30 | 04:30:30 |
   | Métricas | 04:32 | 04:32:30 |
   | Scores | 04:34 | 04:40:10 |
   | Reload | 04:41 | 04:41:30 |

   A simulação em memória, com as demais durações da cópia, encontrou somente D1. `app/config/orcamento_cron.py:67-112`.

3. **Crons recorrentes:** backup coincide com `fabrica_estado` e */5; check com */5, */10, */15 e */30; scores atravessam 04:40, inclusive `fechar_cobranca_com_lastro`. Os crons de minuto correm durante todos eles. O B6 exclui horários com asterisco ou passos no minuto/hora. Essas coincidências não reprovam o selo. `app/config/orcamento_cron.py:67-81`; `app/config/crons.py:397-433,781`.

4. **Ordem e dependências:** backup, check e reload são `infra`; métricas, scores e exame são `madrugada`. O estágio permanece anterior à grade. Nenhuma entrada declara dependência dos seis processos remanejados. `app/config/crons.py:309-359,435-467,639`; `app/chamados/tests/test_contract_crons.py:87-100,288-309`.

5. **Exame noturno:** piso mínimo 04:42, pois o reload termina orçado 04:41:30. O corredor útil é 51 min. A derivação continua dando 05:02, com término 05:32:02 e tolerância até 05:34:02. Portanto cabe e, com a medida atual, sua linha instalada continua igual. `app/config/crons.py:291-305,636-640`.

6. **PISO_DEPOIS_DO_DUMP:** 04:05 é argumento padrão ainda usado pelos testes; os dois derivados reais informam piso próprio. Acertar sua semântica e preservar as janelas fabricadas dos testes. `app/config/crons.py:190,269,385,639`; `app/chamados/tests/test_cron_longo_sai_da_medida.py:144-169`.

7. **Carimbos e corrente:** `cron_run.sh` carimba por nome, empresa e dia em rc 0/2. A corrente espera o arquivo do cartório, com prazo derivado da raiz às 06:27/07:10/07:22. Métricas e scores conservam sua ordem no bloco da sombra. `bin/cron_run.sh:15-26`; `bin/encadeado.sh:85-107`; `app/config/crons.py:671,2049-2093`.

8. **Travas e scripts:** `bin/trava.sh:28-36` fecha inclusive 04:45, reabrindo às 04:46. O reload cabe antes disso. `bin/deploy.sh:127-149,193-196` dispensa a antiga janela de auth e mantém os demais portões. `bin/sombra.sh:327-343` faz dump próprio no cron; o `--refazer` avulso passa a encontrar o backup do dia mais tarde.

9. **Medidor:** `bin/crons_duracao.py:43-64,98-118` lê os horários instalados. Após a troca, as amostras dos cinco horários antigos saem do filtro; a medida anterior permanece até haver amostra válida nova. Nenhuma alteração funcional em `bin/` foi demonstrada necessária por esse deslocamento.

10. **Vigias:** o placar das 08:40 lê a grade declarada e cobra ausência após 30 min; seus prazos acompanham os horários novos. O vigia de quebra lê rc e janela de 26 h. Hoje, a falha de render também derruba `pipeline_placar`; `placar_code.sh` pode contar zero divergências porque procura somente linhas `>`/`<`. `app/core/management/commands/pipeline_placar.py:16,40-53,112-145`; `app/core/services/crons_quebrados.py:24-48`; `bin/placar_code.sh:37-39`.

11. **Item (2):** atualizar também os selos com literais de check e reload, além dos documentos e testes do derivador. O selo B6 atual exige zero invasões; os dois minutos pertencem à derivação. `app/core/tests/test_cron_mede_as_0405.py:15-20`; `app/core/tests/test_contract_reciclagem.py:74-80`; `app/core/tests/test_crons_na_documentacao.py:53-85`.

12. **Item (3):** `install --seco` imprime o diff e sai antes da instalação. O install efetivo salva o crontab anterior e substitui-o integralmente pelo render; recusa falha de render, leitura ou instalação. A conferência das linhas adicionais é responsabilidade da sessão que instala após o deploy. `bin/crons.sh:18-40`; `.claude/skills/raias-e-pouso/SKILL.md:46-49`.

13. **Janela da ESMERIL:** da largada da suite até o pouso, somente `app/docs/` entra na main, por até três horas; não abre depois de 20:30. A grade deve aguardar sua janela terminar, conforme o aval. O deploy agendado avulso usa `/etc/cron.d` e arquivo `.done`, independentemente do crontab do usuário. `app/docs/CORTES.md:2288-2292`; `bin/deploy_agendado.sh:49-81`.

14. **QUEM E COMO — carona:** corte literal para diff restrito a `app/`, sem arquivo em comum. Uma árvore reunindo os dois diffs antes da suite, uma inteira e bateria sobre essa árvore, leitura final de cada obra, comparação antes do merge e separação se vermelho. Teto de espera de 30 min. Classificar mão única pelo diff conjunto; APROVA-DIFF de cada obra quando o portão exigir. Instrumento em `bin/` conserva pouso próprio. `.claude/skills/raias-e-pouso/SKILL.md:36-49`; `.claude/skills/codex-e-agentes/SKILL.md:28-34`; `bin/mao_unica.py:254-293`.

15. **Item (4):** pelos números fornecidos, crescimento de 1.358 s em 11 noites = 123 s/noite. O teto antes da folga é 166min40s: aproximadamente sete dias restantes. A leitura cabe em vaga sem passo da precedência, respeitando as cotas e a janela da ESMERIL; construção futura exige decisão e teto. `app/docs/CORTES.md:999-1004,1678-1683,2289-2291`; `CLAUDE.md:255-283`.

16. **Item (5), Proibido e Pronto:** estimativa do Haiku é permitida, sem abrir obra nem propor lei. RED, volta intermediária, verificador, inteira, bateria e leitura final continuam devidos, inclusive o checador de import tardio. A primeira madrugada medida satisfaz a exigência de efeito real do cron. `app/docs/LEIS.md:140`; `CLAUDE.md:22,150-154,331`; `app/docs/CORTES.md:2342-2347`; `.claude/skills/raias-e-pouso/SKILL.md:67-72`.

### NAO VERIFICADO

- Cópia externa do backup, horários de serviços externos e durações vigentes dos demais crons. Os scripts encontrados fazem backup e retenção locais. `scripts/backup_all.sh:5-8`; `scripts/backup_tenant.sh:7-18`.
- Diff integral do crontab instalado, impacto efetivo de 0 colabs/0 min, capacidade simultânea da VM, tempos por etapa do ensaio e estimativa numérica dos casos adicionais do Haiku. [nao verificado]
- Registro do aval das 19:40 e BACKLOG atualizado às 19:37 na cópia. A linha anterior existe em `app/docs/BACKLOG.md:890`; a atualização está no anexo fornecido. [nao verificado]

## 26/12 20:02 · sessao faa39c7376e5 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: registrar conferencia e ler contrato da fatia 2 em vaga livre | onde: app/docs/BACKLOG.md:2946
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde [nao verificado]

### DIVERGENCIA

Nenhuma regra viva encontrada que seja contrariada sem dispensa expressa. A decisão de escopo e ordem tem força de corte Ronald (CLAUDE.md:211-215).

### OBSERVACAO

1. **Item (1).** As 12 portas de escala pertencem à ESCOPO-POR-BASE. A 13ª fecha a consulta geral da IA, cujo acesso hoje é concedido pela união das ações. Preservar o catálogo recortado do Haiku e a responsabilidade da IA-DOMINIO-POR-FERRAMENTA. (app/docs/BACKLOG.md:2946,3067,832; app/core/ia_acoes.py:63-69; app/docs/CORTES.md:2116)

2. **Item (2).** Perfil próprio e proibição de juiz novo são compatíveis. O perfil limitado deve ter precedência no `get_perfil`, o `get_postos_visiveis` deve consumir a ligação viva e os postos efetivos da pessoa, e `get_colaboradores_visiveis` deve consumir esse mesmo universo. A autorização por ação continua em `tem_acao`. (app/colaboradores/mixins.py:154-179,200-265,322-332)

3. **Item (2) × Gestão de Campo.** Compatível com o corte que exige conta válida para receber posto, recusa desligamento de conta enquanto houver postos e permite troca atômica. A troca deve fazer a conta limitada antiga perder o alcance e a nova ler os postos atuais, conforme seu próprio perfil. (app/docs/CORTES.md:2213; app/colaboradores/models.py:670-690)

4. **Item (3), fatos do código.**
   - **(a) Confere.** Conta de gestão sem colaborador recebe recusa no app com `X-Hasner-Client` e no navegador com UA móvel. (app/api/login_helpers.py:153-163)
   - **(b) Confere**, para staff sem setor ativo, sem perfil de colaborador e sem superusuário. Cai em `dp_rh`. (app/colaboradores/mixins.py:154-179)
   - **(c) Confere parcialmente.** Setor DP, RH e outras competências amplas abrem todo o universo; setor de supervisão abre as empresas vinculadas. A competência de maior prioridade vence. (app/colaboradores/mixins.py:59-71,110-123,209-220,247-257)
   - **(d) Confere.** O perfil é escolhido na criação. A ficha existente permite alterar setores, dados, senha e situação. (app/core/views_usuarios.py:119,191-212,262-305,324-353)
   - **(e) Confere.** `alterar_perfil` marca `supervisor_posto` como staff, e o login móvel recusa staff. (app/core/credenciais.py:126-146; app/api/login_helpers.py:88-99,169-173)

5. **Item (3), contrato da fatia 2.** Deve incluir também os caminhos que aceitam staff independentemente das permissões RBAC. As três portas laterais de escala já identificadas no contrato ilustram o risco. (app/chamados/views.py:42-45; app/escala/views.py:675-744)

6. **Item (4).** Registrar a fatia 3 preserva o produto originalmente aprovado: bases com várias praças, entrada automática de posto e vínculo pela UI. (app/docs/PROMPTS.md:3417; app/docs/BACKLOG.md:2946)

7. **Item (5).** A ordem coincide com o RELATO e os três PROXIMO fornecidos em x_4. A trava antiga da ACORDA está superada pelo corte fornecido em x_2. Nenhuma outra posição específica da ESCOPO-POR-BASE foi encontrada na ordem registrada da cópia. (app/docs/BACKLOG.md:8,2946; anexo x_4, RELATO:24410-24435)

8. **Leitura em vaga livre.** Permitida, respeitada a precedência das obras com passo andável e a condição de ausência de bateria de host na VM. As moratórias de ferramenta e lei não impedem este contrato de produto em leitura. (app/docs/CORTES.md:961,1001; app/docs/PROMPTS.md:3502,3870; app/docs/LEIS.md:140)

9. **QUEM E COMO.** Codex construtor, RED, mutante, verificador, inteira e opus final são compatíveis com o rito. O censo de leitores e escritores e a volta intermediária também continuam exigíveis. (CLAUDE.md:150-154,175-178,326-332; .claude/skills/cura-e-selos/SKILL.md:31-57)

10. **Proibido.** Preservar os perfis amplos, reutilizar os juízes e manter motor, folha e batida fora do escopo respeita as zonas invioláveis. O problema do login móvel fica registrado, conforme solicitado. (CLAUDE.md:11-15,74-76,122-136; app/docs/BACKLOG.md:3061)

11. **Pronto.** Além da medida antes/depois e do navegador real, a casa exige RED pela asserção correta, fronteiras adversariais, censo de consumidores, commit com LEI-AKITA e suite verde na árvore que pousa. Ações de gravação críticas exigem trilha. (CLAUDE.md:22-30,62-70,175-178; app/docs/PROMPTS.md:3225; .claude/skills/raias-e-pouso/SKILL.md:41-49)

12. **Prova de permissão.** Conferir identidade, ausência de vínculo, posto retirado, endereço direto, gravação forjada, busca e contagens. O contador e a lista devem consumir o mesmo universo, e tela e ação devem consultar a mesma autoridade. (app/docs/LEIS-UI.md:12-29,39-49)

### NAO VERIFICADO

- Registro dos avais das 19:10 e 19:30 na cópia, recibo da conferência e marcação efetiva do PAREI como RESPONDIDA. [nao verificado]
- A medida registrada de 26 contas e zero exposição excedente vale para `ver_escalas`; exposição nas demais portas, os 594 colaboradores e os demais números de produção não foram aferidos independentemente. (app/docs/BACKLOG.md:3067) [nao verificado]
- Existência de vínculos duplicados, desligados ou inválidos em produção que possam alterar o universo dos juízes ao adotar o dono efetivo. (app/colaboradores/services/estrutura.py:146-161) [nao verificado]

## 26/12 20:01 · sessao cb8f7c794fcf · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/services/carga_semanal.py:86

- Recadastro considera apenas duplicatas ativas (`app/core/services/carga_semanal.py:86`). Nova vigência recebe trilha própria.
- Cinco imports tardios subiram ao topo (`app/core/regua_cct.py:41`, `app/core/views_config.py:12`).
- Selo de imports contra `252703fe`: 5 acusações antes, 0 depois (`bin/import_tardio_contra_o_ar.py:150`).
- Mutante 1 — retirar `ativo=True`. RED esperado na comparação dos IDs e na contagem das linhas pela tela (`app/core/tests/test_carga_semanal.py:421`, `:455`).
- Mutante 2 — restaurar individualmente cada import tardio. O selo acima acusa o símbolo novo.
- Ciclo direto descartado por leitura (`app/core/models.py:1-5`). Inicialização Django, RED funcional, mutantes e suite [nao verificado].

LEI-AKITA: origem=cadastrar, testemunha=regua_para e lista_cargas_semanais, RED=app/core/tests/test_carga_semanal.py:413,441, quem-mais-le=app/core/regua_cct.py:390 e app/core/views_config.py:475, juizes novos=0, padrao=idempotencia pela chave do fato (app/docs/GLOSSARIO.md:30).

## 26/12 20:00 · sessao f93cbc2d1780 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/colaboradores/tests/test_ui_painel_mostra_o_app.py:74

- `test_RED_projecao_preserva_listas_e_contrato_nos_tres_casos`: dublê corrigido, chamadas ao universo e ao filtro conferidas, demais asserções preservadas. app/colaboradores/tests/test_ui_painel_mostra_o_app.py:94
- `test_E3_alvos_movidos_continuam_morrendo_por_assertion`: mantido integralmente. O alvo `vermelho_autor_errado` permanece em app/chamados/services/pergunta_no_app.py:149. Morte dos três mutantes por asserção [nao verificado].

Mutante: trocar `autor_tipo='dp_rh'` por `autor_tipo='colaborador'`. A asserção da linha 108 deve pegá-lo. app/chamados/tests/e3_mutantes.py:89

Sintaxe conferida em memória. Somente o arquivo autorizado foi alterado. Suite pendente [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/janela_colab.py:49, testemunha=app/chamados/services/pergunta_no_app.py:146, RED=app/colaboradores/tests/test_ui_painel_mostra_o_app.py:74, quem-mais-le=app/api/views.py:324+app/api/views_core.py:310+app/core/views.py:254+app/colaboradores/views.py:1170, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:20 · sessao 29cdc5ac9c10 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/core/views_supervisao_campo.py:43

## Lote 2 de 5 — Decisões

- Corrigidas as duas provas de ordenação das travas com um auxiliar compartilhado que aceita a ordenação nominal e a posicional pelo ID. `app/colaboradores/tests/test_ligacao_conta.py:26,445` e `app/colaboradores/tests/test_porta_posto_supervisor.py:164`.
- Carga única de postos, empresas, donos, equipe, turno e nomes. Retirada a anotação independente de pessoas. `app/core/views_supervisao_campo.py:24-51`.
- Totais por praça e supervisor derivados da mesma equipe. `app/core/views_supervisao_campo.py:55,85`.
- Lista da gaveta e busca de colaboradores mantêm a leitura leve. `app/core/views_supervisao_campo.py:140,153`.
- Competências dos setores ativos consultadas em lote, preservando aliases e cache por request. `app/colaboradores/mixins.py:110,132`.
- Contas livres e vinculadas recebem perfil pela mesma função. `app/core/views_supervisao_campo.py:64,101,121`.
- Busca inclui a praça e preserva os nomes dos colaboradores em linhas separadas. `app/core/views_supervisao_campo.py:37`.
- Exibição atual da empresa no quadro Supervisores preservada pelo template. `app/templates/core/partials/_supervisores_quadros.html:65`.

## RED-CERTO — Defeitos a plantar

| Mutante | Teste que deve reprová-lo | [nao verificado]
|---|---|
| Reintroduzir o `Count` independente | `app/core/tests/test_painel_campo_postos.py:56` |
| Carregar a equipe duas vezes | Mesmo teste, linha 68 | [nao verificado]
| Excluir posto vazio | Mesmo teste, linha 75 | [nao verificado]
| Incluir afastado ou desligado | Mesmo teste, linha 75 | [nao verificado]
| Contar toda equipe como em turno | Mesmo teste, linha 75 | [nao verificado]
| Calcular incorretamente o total por praça | Mesmo teste, linha 90 | [nao verificado]
| Calcular incorretamente a carga do supervisor | Mesmo teste, linha 94 | [nao verificado]
| Omitir empresa de posto com nome único | `app/core/tests/test_supervisao_campo.py:224` |
| Exibir empresa em todos os postos dos quadros atuais | Mesmo teste, linha 232 | [nao verificado]
| Omitir o supervisor legado sem conta | `app/core/tests/test_supervisao_campo.py:235` |
| Omitir supervisor com conta sem posto | Mesmo teste | [nao verificado]
| Ignorar superusuário | Mesmo teste | [nao verificado]
| Repetir competência | Mesmo teste | [nao verificado]
| Incluir setor inativo | Mesmo teste | [nao verificado]
| Ignorar prioridade das competências | Mesmo teste | [nao verificado]
| Alterar aliases ou invalidar cache por request | Mesmo teste | [nao verificado]
| Omitir praça da busca | `app/core/tests/test_painel_campo_postos.py:105` |
| Juntar nomes de colaboradores | `app/core/tests/test_painel_campo_postos.py:114` |
| Carregar equipe na lista ou busca | `app/core/tests/test_supervisao_campo.py:287` |
| Consultar individualmente postos, pessoas ou contas | `app/core/tests/test_supervisao_campo.py:322` e `app/core/tests/test_painel_campo_postos.py:120` |

Execução do RED e dos mutantes **[nao verificado]**.

## Consultas por aba

Contagem por leitura estática do código, considerando postos, equipe e contas presentes.

| Aba | Antes | Depois |
|---|---:|---:|
| Postos | 9 | 10 |
| Supervisores | 7 | 14 |
| Histórico | 4 + H | 4 + H |
| Postos + Supervisores | 16 | 24 |

A abertura de Supervisores passa a carregar os dados completos em 14 consultas previstas, diante das 16 necessárias anteriormente para abrir as duas abas.

A equipe representa 5 consultas, com uma adicional quando houver geradora fora da janela carregada. H representa as consultas do Histórico, dependentes dos tipos de atos encontrados. `app/colaboradores/services/gaveta_posto.py:28`, `app/ponto/turnos.py:2408`, `app/escala/alimentacao.py:158`, `app/core/atos_de_gestao.py:599`.

Custos da autenticação, casca, execução SQL e latência **[nao verificado]**.

## Testes alterados [nao verificado]

- `app/colaboradores/tests/test_ligacao_conta.py:445`
- `app/colaboradores/tests/test_porta_posto_supervisor.py:164`
- `app/core/tests/test_supervisao_campo.py:224,235,287,322`
- `app/core/tests/test_painel_campo_postos.py:56,105,114`

Análise sintática por AST dos sete arquivos Python editados concluída. O auxiliar de ordenação foi conferido isoladamente com sete casos de aceitação e recusa. Certificação da suíte **[nao verificado]**. [nao verificado]

## Entrega ao lote 3

O contexto da página disponibiliza `postos`, `cargas`, `totais_pracas` e, na aba Supervisores, `contas` com seus perfis. Cada posto contém também `busca`, `equipe`, `em_turno` e `nomes`. `app/core/views_painel_campo.py:78-89`, `app/core/views_supervisao_campo.py:43`.

Quantidade atual de contas livres por perfil **[nao verificado]**.

LEI-AKITA: origem=app/core/views_supervisao_campo.py:43, testemunha=app/colaboradores/services/gaveta_posto.py:28 e app/colaboradores/mixins.py:110, RED=app/core/tests/test_painel_campo_postos.py:56 e app/core/tests/test_supervisao_campo.py:235, quem-mais-le=app/core/views_painel_campo.py:78 e app/chamados/utils.py:54, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:18 · sessao 46129347aefc · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: verde | obras 144 | vencidas 79 | so ordem 6 | proximo: corrigir travas vencidas na vez de cada obra e submeter as 6 de so ordem ao Ronald | onde: app/docs/PROMPTS.md:3677
TIPOS: VENCIDA 79 | ARQUIVO 6 | LEI 2 | PALAVRA 16 | OBRA 20 | PROVA 15 | SO-ORDEM 6

## 1. Travas das 144 obras

Datas conforme x_2, usando a data de escrita do PROXIMO quando a origem da trava é anterior ou indeterminada. [nao verificado: histórico integral dos PROXIMO e dos arquivos em logs/]

A-TELA-PARTE-2 | pouso da FOLGA-TRABALHADA-RESOLVE | 21/12 08:34 | OBRA | juiz do botão Resolver dia em comum; FOLGA encerrou sem pouso. Rever destino (app/docs/RELATO.md:6399; app/docs/BACKLOG.md:1165).  
A4-PUSH-E-BOTAO-DA-ESPERA | inteira_cb2/r.rc da UI-PILULA | 20/12 02:23 | VENCIDA | rc=0, 20991 testes verdes (app/docs/RELATO.md:4249).  
A4-PUSH-FILA-DO-VERIF-PB2 | verif_g3/r.rc do AVISO-ABONO | 20/12 07:56 | VENCIDA | rc=0, verificador colhido (app/docs/RELATO.md:4592).  
ABONO-X-SAIDA-ANTECIPADA | red_c2b/r.rc e pouso SMOKE | 04/12 00:23 | VENCIDA | rc=0 no x_2 e SMOKE pousada em 557110fab (app/docs/BACKLOG.md:860).  
ABRANGENCIA-DOS-QUATRO-INSTRUMENTOS-SEM-PDF | leitura_c1 e chegada dos PDFs | 11/12 02:02 | LEI | leitura concluída; faltam PR000655 e RS000041 (app/docs/RELATO.md:7715,7734).  
ABSOLVIDA-PELA-FOLGA | aval novo | 23/12 04:46 | PALAVRA | encerrada sem construir; candidata à exclusão da lista de vivas (app/docs/BACKLOG.md:2771).  
ANEXO-CORTADO | aval novo do Ronald | 14/12 00:15 | PALAVRA | espera expressamente determinada (app/docs/BACKLOG.md:3385).  
API-RETIDOS-ROTULO | laco_c8/r.rc | 16/12 21:44 | VENCIDA | rc=0, parte 2 encerrada sem pouso (app/docs/RELATO.md:11860).  
APP-LE-PROXIMA-BATIDA | nova versão nativa | 17/12 03:09 | PROVA | contrato Android e iOS (app/docs/BACKLOG.md:2549); [nao verificado: distribuição da versão com a cura].  
APP-MENSAGENS | E4C D05 e RAIZ F1 | 20/12 03:26 | OBRA | etapas de mensagem dependem da porta única; [nao verificado: estado atual dos dois pré-requisitos] (app/docs/RELATO.md:4272,4273).  
ATELA-PERGUNTA-PROPRIA-SEM-PAR | limite Codex até 10/12 04:27 | 10/12 | VENCIDA | prazo passou e pousou em effbd15e4 (app/docs/BACKLOG.md:2314).  
ATOMICIDADE-PORTA-NO-MAIN | construtor_c1a/r.rc | 12/12 01:29 | VENCIDA | pouso c3f1a165d (app/docs/BACKLOG.md:2716).  
AUDITA-REGISTROS | aval Ronald | 18/12 18:23 | PALAVRA | limpeza e reorganização exigem aval [nao verificado: linha original do PROXIMO fornecido em x_2].  
AVAIS-1712 | sombra_1/r.rc | 17/12 12:19 | VENCIDA | quatro sondas colhidas rc=0 (app/docs/RELATO.md:15009).  
BECO-FATIA-3-EXPORT-FORA | aval novo | 23/12 04:39 | PALAVRA | encerrada com lista ao DP (app/docs/BACKLOG.md:1563).  
BECO-FIO-FECHADO-CELULA-ABERTA | dinheiro_r2331/r.rc | 06/12 23:32 | VENCIDA | DINHEIRO 1 rc=0 e repouso 703fa07b3 após revert (app/docs/RELATO.md:7032,7058).  
BLOQUEIO-POR-ACHADO-1212-1840 | confere/r.rc | 12/12 18:40 | VENCIDA | rc=0 e aval retirado sem execução (app/docs/RELATO.md:10736; app/docs/BACKLOG.md:3398).  
BO-[nome]-719 | três dias sem retenção até 03/12 | 30/11 15:05 | PROVA | prazo passou; [nao verificado: ausência de retenção nos três dias].   [nao verificado]
BO-ROTULO-FILA-DO-LAUDO-J1 | pouso_rd5b/r.rc | 20/12 23:21 | VENCIDA | rc=0, merge 86c488ede (app/docs/RELATO.md:3716).  
BO-ROTULO-TERCEIRO-VOCABULARIO | próxima lavra do Retrato | 19/12 09:35 | PROVA | pousada; falta conferir os dois dias após lavra (app/docs/BACKLOG.md:2759); [nao verificado: conferência].  
CANARIO-MODELO | confere_aval/r.rc | 11/12 18:57 | VENCIDA | rc=0 e decisão da via registrada (app/docs/RELATO.md:8288).  
CASO-DE-ORIGEM-1812-0825 | PETREA e lista | 18/12 08:29 | VENCIDA | PETREA 4ea9994d6, lista rc=0 (app/docs/BACKLOG.md:3028; app/docs/RELATO.md:16064).  
CENTRAL-DE-ACAO-GAVETA | p19/verif/r.rc | 26/12 19:08 | OBRA | resultado da última volta decide junção ou encerramento (app/docs/BACKLOG.md:3052); rc ausente no x_2.  
CENTRAL-DE-ACAO-LISTA | pouso da GAVETA | 26/12 19:06 | ARQUIVO | app/chamados/views_resolver.py:84,110; lista e gaveta compartilham o juiz do caso (app/docs/CORTES.md:2139).  
CERCA-DO-DEV-0612 | janela até 07/12 14:33 | 06/12 14:47 | VENCIDA | data passou (app/docs/BACKLOG.md:2431); [nao verificado: medição posterior].  
CHAMADO-INTERNO-NA-GAVETA-DO-COLAB | construtor_e3/r.rc | 26/12 19:08 | VENCIDA | rc=0 às 19:08:33 (logs/CHAMADO-INTERNO-NA-GAVETA-DO-COLAB/construtor_e3/r.rc:1).  
CHAMADOS-NAO-LIDO-FORA-DA-TELA | fatia 2 CHAMADO-INTERNO e LISTA | 26/12 16:38 | ARQUIVO | app/api/views_core.py:311,313; contador e universo visível compartilhados (app/docs/CORTES.md:2258).  
[nome]-NA-IMPRESSAO | RAZAO-DA-SOBRA e simulação item 1 | 12/12 15:45 | PROVA | RAZAO pousada c45e9d33a; obra fechada pela medida (app/docs/RELATO.md:6657,10976); [nao verificado: simulação original].  
CODEX-CUSTO-POR-OBRA | ordem/vaga | 30/11 00:51 | SO-ORDEM | Soltar pouso quando pronto, pois o pré-requisito CLAUDE-MD-ENXUTO pousou (app/docs/BACKLOG.md:1001,1123).  
CODEX-FAZ-TUDO-WRAPPER-2 | célula velha | 30/11 01:11 | VENCIDA | pouso c8fe9d364 (app/docs/BACKLOG.md:2078).  
CODEX-UPDATE-1212-0750 | pouso do comboio PAR+INTERVALO | 17/12 00:36 | SO-ORDEM | Deixar até Ronald revisar a sequência de troca; PAR encerrou sem pouso (app/docs/CORTES.md:862; app/docs/BACKLOG.md:2198).  
CONFERENCIA-MAO-DUPLA-1312-1940 | pouso da PETREA | 13/12 20:08 | VENCIDA | wrapper e disjuntor pousados em 4ea9994d6 (app/docs/BACKLOG.md:3028).  
COPIAR-TIPO-PERDE-HORARIO | entrada_c1/r.rc | 12/12 21:32 | VENCIDA | rc=0; entrada concluiu que obra própria não abre (app/docs/RELATO.md:10593; app/docs/BACKLOG.md:835).  
CRON-MORTO-APARECE-1212-1226 | entrada/r.rc | 12/12 12:25 | VENCIDA | rc=0 (app/docs/RELATO.md:9491).  
CRON-NAO-CABE-SOMBRA-155-MIN | data 25/12 04:05 | 23/12 08:13 | VENCIDA | prazo passou (app/docs/BACKLOG.md:890); [nao verificado: resultado do crons.sh check].  
CRON-NAO-CABE-SOMBRA-87-MIN | inteira_c22/r.rc | 12/12 13:15 | VENCIDA | rc=0 e pouso 8efc5be9a (app/docs/RELATO.md:9592; app/docs/BACKLOG.md:886).  
CURA-DE-FASE-NO-OP-APOS-FALHA | pouso SELO-LE-O-RELATO-ROTACIONADO | 06/12 19:59 | VENCIDA | própria obra pousada e8b7816b9 (app/docs/BACKLOG.md:2983; x_2).  
CUSTO-DE-COORDENACAO-TURNOS-0912-1830 | limite Codex até 10/12 04:27 | 09/12 18:31 | VENCIDA | prazo passou; aval substituído (app/docs/BACKLOG.md:3015).  
CUSTO-DE-COORDENACAO-TURNOS-1012-0235 | primeiro efeito real de B1 | 18/12 17:06 | PROVA | aguarda comprovação do efeito (app/docs/CORTES.md:926); [nao verificado: agente poupado com filho vivo].  
CUSTO-DE-COORDENACAO | os dois rc | 02/12 18:52 | VENCIDA | pouso ba5074c67 (app/docs/RELATO.md:14160).  
DESLIGADO-PORTA-DO-CHAMADO | caso real | 20/12 00:56 | PROVA | fatia 2 registrada (app/docs/BACKLOG.md:2391); [nao verificado: novo caso real].  
DIA-DA-BATIDA-JUIZ-UNICO | palavra do Ronald sobre TXT 12 | 26/12 12:49 | PALAVRA | medir antes da geração e curar após entrega declarada (app/docs/BACKLOG.md:1946).  
DIETA-CODEX-1212-0055 | inteira_p1/r.rc | 12/12 12:28 | VENCIDA | pouso d3b518723 (app/docs/RELATO.md:9609).  
DISJUNTOR-B3-TARDIO | ACORDA e V6-FURO-OUTPUT | 04/12 08:25 | ARQUIVO | bin/disjuntor.py; V6 fechada sem vez, obra congelada. Rever destino (app/docs/BACKLOG.md:2483,2589).  
E2-PAI-FECHADO-COM-DISPUTA-VIVA | lei E2 | 30/11 00:51 | LEI | perguntas do dossiê e registro sem construir (app/docs/RELATO.md:13212; app/docs/BACKLOG.md:2388).  
EC141-JORNADA-42H-1012-1110 | construtor_txt12_l1/r.rc | 26/12 17:33 | VENCIDA | rc=0 às 19:07:11 (logs/EC141-JORNADA-42H-1012-1110/construtor_txt12_l1/r.rc:1).  
EMENDA-V3-1212-1845 | conferência | 12/12 18:42 | PROVA | rc ausente; substituir o registro por encerramento conforme aval posterior (app/docs/BACKLOG.md:3397).  
EMENDA-V3-1212-1850 | conferência | 12/12 18:45 | VENCIDA | rc=0 (logs/EMENDA-V3-1212-1850/confere/r.rc:1); superada (app/docs/BACKLOG.md:3396).  
EMENDA-V3-1212-1950 | conferência | 12/12 19:56 | VENCIDA | rc=0 (logs/EMENDA-V3-1212-1950/confere/r.rc:1); superada (app/docs/BACKLOG.md:3394).  
EMENDA-V3-1212-2015 | inteira_k1 | 13/12 13:26 | VENCIDA | rc=0 e pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3393).  
ENTRADA-COM-APETITE | construtor_ea1 | 20/12 19:21 | VENCIDA | rc=0 às 19:26:15 (logs/ENTRADA-DE-OBRA-1112-1620/construtor_ea1/r.rc:1).  
ENTRADA-LOTE-2312 | resultado do lote 2 | 23/12 14:09 | VENCIDA | rc=0 às 14:29:33 (logs/ENTRADA-LOTE2-2312/r.rc:1).  
ENTRADA-LOTE2-2312 | resultado da leitura | 23/12 14:09 | VENCIDA | rc=0 às 14:29:33 (logs/ENTRADA-LOTE2-2312/r.rc:1).  
ESCADA-PELA-COTA-1312-1825 | LIMPEZA-3-ORIGEM | 18/12 23:32 | VENCIDA | pouso f1be46164 em 24/12 (app/docs/BACKLOG.md:3029).  
ESCOPO-POR-BASE | contrato_2612/r.rc | 26/12 19:06 | OBRA | falta resultado do contrato de recorte dos leitores de escala (app/docs/BACKLOG.md:2946); rc ausente no x_2.  
ESCREVER-CORTA-PAUTA-EM-SILENCIO | censo_1 | 17/12 14:26 | VENCIDA | rc=0, fechada sem obra (app/docs/BACKLOG.md:1854).  
ESMERIL-DA-FABRICA | inteira_reg6 | 26/12 18:57 | OBRA | falta certificar a árvore do registro antes do pouso (app/docs/BACKLOG.md:3025); rc ausente no x_2.  
EXAME-NOTURNO-SEM-VEREDITO | HAIKU-OPERADOR-PERGUNTA | 26/12 04:56 | ARQUIVO | eval/harness.py e eval/juiz.py em comum; extensão da parte (f) (app/docs/RELATO.md:23773).  
FANTASMAS-CRONICOS-1212-1312 | sonda | 12/12 13:15 | VENCIDA | rc=0, tabela colhida (app/docs/RELATO.md:9536).  
FERIADO-L097-HERANCA-D1 | DIFF na sombra | 06/12 14:47 | PROVA | falta DIFF próprio da comp 10 sobre herança de HE100 (app/docs/BACKLOG.md:2375).  
FILA-LIVRE | entrada_hj068 | 20/12 20:05 | VENCIDA | rc=0 às 20:05:07 (logs/FILA-LIVRE/entrada_hj068/r.rc:1).  
FIO-DUP | ! B3 | 04/12 00:00 | PALAVRA | resposta e pouso be537f593 registrados; trava protegida pelo aval desta leitura (app/docs/RELATO.md:12135,13497).  
FOLHA-GESTAO-ETAPA-2 | vez atrás da PILHA | 26/12 13:49 | SO-ORDEM | Deixar na vez; sem urgência e consulta independente do escritor da batida (app/folha/views_gestao.py:55; app/ponto/registro_batida.py:276).  
GESTAO-DE-CAMPO-PAGINA-UNICA | construtor_l2 | 26/12 19:06 | OBRA | rc=2, falta resultado válido do lote 2 (logs/GESTAO-DE-CAMPO-PAGINA-UNICA/construtor_l2/r.rc:1; app/docs/BACKLOG.md:3063).  
GRADE-FOLGA-GERADOR | lista do DP | 19/12 17:56 | PROVA | fora da entrada, depende de nova evidência (app/docs/BACKLOG.md:1134); [nao verificado: retorno do DP].  
HAIKU-OPERADOR-PERGUNTA | construtor_v3b | 26/12 18:36 | OBRA | falta resultado das curas e provas antes da junção (app/docs/BACKLOG.md:3066); rc ausente no x_2.  
HAIKU-OPERADOR | HAIKU-OPERADOR-PERGUNTA | 26/12 02:01 | OBRA | etapa de perguntas fornece os leitores oficiais da obra maior (app/docs/CORTES.md:928,2106).  
HOLERITE-SHARE-WEBVIEW | verif_c1 | 13/12 07:45 | VENCIDA | rc=0 e pouso ffbefbfed (app/docs/BACKLOG.md:2009).  
HOOK-STOP-9G-1012-1335 | vaga depois dos produtos | 13/12 05:26 | SO-ORDEM | Soltar pouso quando pronto; [nao verificado: conflito específico nos diffs pendentes] (app/docs/BACKLOG.md:3021).  
INSTRUMENTO-SO-COM-EFEITO | inteira_pouso3_p2 | 03/12 17:32 | VENCIDA | rc=0 cert=0 (logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso3_p2/r.rc:1); pouso 0dc008ed3 no x_2.  
INTERVALO-ABAIXO-DO-MINIMO-1112-0912 | pouso_comboio7 | 13/12 09:47 | OBRA | rc=3; falta recibo integral do comboio apesar do pouso próprio 149a38f6d (logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/pouso_comboio7/r.rc:1; app/docs/BACKLOG.md:3008).  
INTERVALO-SEM-PREVISTO | E4B e SMOKE | 04/12 08:07 | VENCIDA | E4B dd003c450 e SMOKE 557110fab pousadas (app/docs/RELATO.md:6708,6830).  
JUIZ-VE-AVAIS-1112-2245 | censo do disjuntor | 11/12 22:47 | VENCIDA | censo rc=0 (app/docs/RELATO.md:8453), pouso 40e30c8b8 no x_2.  
JULGA-B3-INCREMENTAL | pouso SELO-LE-O-RELATO-ROTACIONADO | 06/12 20:02 | VENCIDA | pouso próprio 6f2df8585 e efeito medido (app/docs/BACKLOG.md:2429).  
JUSTIFICATIVA-ADMIN-FORA-DA-PORTA | pouso_j1 | 16/12 19:23 | VENCIDA | rc=0, 076f44eb1 (logs/JUSTIFICATIVA-ADMIN-FORA-DA-PORTA/pouso_j1/r.rc:1).  
JUSTIFICATIVA-PAGA-O-PERIODO | dossie_2312 | 23/12 14:48 | VENCIDA | rc=0, entrada concluída (logs/JUSTIFICATIVA-PAGA-O-PERIODO/dossie_2312/r.rc:1; app/docs/BACKLOG.md:2576).  
LACO-SUITE-1112-0820 | pouso | 11/12 08:37 | VENCIDA | f02977b26 no ar (app/docs/BACKLOG.md:2998).  
LEI-PELO-CODEX-1112-0120 | recibo de pouso | 11/12 08:37 | VENCIDA | 0844e7bab no ar (app/docs/RELATO.md:7889).  
LEIS-NA-VOLTA | ! B3-NAO-SEI-TRIAGEM | 04/12 13:21 | PALAVRA | inteira verde, pouso sujeito à autorização do B3 (app/docs/RELATO.md:23079,23111).  
LIMPEZA-1-1212-0850 | inteira_k1 | 13/12 13:26 | VENCIDA | rc=0, pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3361).  
LIMPEZA-2-ALARME-1212-0850 | inteira_k1 | 13/12 13:26 | VENCIDA | rc=0, pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3362).  
LIMPEZA-3-DISCO-1212-0935 | censo | 12/12 09:33 | VENCIDA | rc=0 e obra substituída (logs/LIMPEZA-3-DISCO-1212-0935/censo/r.rc:1; app/docs/BACKLOG.md:3402).  
LIMPEZA-3-DISCO-1212-1318 | passada da retenção | 13/12 18:29 | PROVA | falta comprovar a baixa das 101 cópias após e136489d6 (app/docs/BACKLOG.md:3401); [nao verificado: efeito].  
LISTA-DE-QUARENTENA | ordem | 30/11 00:51 | OBRA | falta o juiz colab_em_quarentena da QUARENTENA-DO-COLAB (app/docs/BACKLOG.md:837,929).  
LOST-UPDATE-AUSENCIA | ! Ronald B3 | 14/12 03:09 | PALAVRA | Ronald respondeu e pousou 1b3b1f618; trava protegida pelo aval desta leitura (app/docs/RELATO.md:637,11702).  
MAIN-ESCALA | resposta ao ! | 04/12 10:47 | PALAVRA | E4B-NAMEERROR respondeu à premissa; trava protegida pelo aval desta leitura (app/docs/PROMPTS.md:3487).  
MAPA-TRAVAS | corte de ordem | 20/12 18:31 | PALAVRA | obras resultantes dependem de corte para ingressar na ordem (app/docs/BACKLOG.md:2234,2239).  
MENOS-E-MAIS-1112-1615 | confere_pousam_ja | 11/12 17:36 | VENCIDA | rc=0 (logs/MENOS-E-MAIS-1112-1615/confere_pousam_ja/r.rc:1); pouso 50a0afb51 no x_2.  
MOTOR-PASSA-O-TURNO-A-VOLTA | INTERVALO-PRE-ASSINALADO-CONTRATO | 20/12 03:52 | OBRA | INTERVALO pousada d45c06645; fatia da DIA que exige medir o resíduo (app/docs/BACKLOG.md:2962,959; app/escala/regua_defesa.py:454).  
NOTURNO-NAO-APURADO | DIFF e5c | 21/12 11:35 | VENCIDA | rc=0 às 11:50:04 (logs/NOTURNO-NAO-APURADO/sonda_diff_e5c/r.rc:1).  
O-OUTBOX-PUSH-ANTES-DO-COMMIT | prova de alcance do push | 19/12 19:27 | PROVA | [nao verificado: ato desfeito acompanhado de push].   [nao verificado]
O155 | gerador da O50 e passivo com ! próprio | 17/12 11:19 | PALAVRA | O50 encerrada sem construir; tratamento do passivo exige ! (app/docs/BACKLOG.md:1527,1622).  
O175 | verif_c3 | 13/12 07:45 | VENCIDA | rc=0 às 07:48:32 (logs/O175/verif_c3/r.rc:1); pouso 62519ac61 no x_2.  
ORACULO-E6-43-DEFEITOS | limite Codex até 10/12 04:27 | 10/12 | VENCIDA | data passou, aposentada em 12/12 conforme x_2 [nao verificado: linha original do PROXIMO].   [nao verificado]
ORFAS-VOLTOU | O38 e REABRIR-QUESTIONARIO-DESTRUTIVO | 20/12 12:29 | ARQUIVO | app/chamados/services/fio.py e modal_fio.html em comum; O38 pousou, REABRIR encerrou sem pouso (app/docs/RELATO.md:4640).  
ORIGEM-DISPUTA-S84-RETRO | pouso_k1 | 13/12 16:56 | VENCIDA | rc=0, pouso 23528f0b5 (logs/ORIGEM-DISPUTA-S84-RETRO/pouso_k1/r.rc:1).  
PAR-PELO-TURNO | resposta do Ronald | 17/12 14:49 | PALAVRA | encerrada sem pouso pelo PAR-ENCERRA; retirar da lista de vivas (app/docs/BACKLOG.md:3377; app/docs/RELATO.md:15241).  
PECA-E-PISTA-1312-2100 | PETREA wrapper e disjuntor | 13/12 21:02 | VENCIDA | pouso 4ea9994d6 em 18/12 20:07 (app/docs/BACKLOG.md:3028).  
PETREA-WRAPPER-SALDO | entrada de obra | 19/12 23:09 | VENCIDA | rc=0, fechada sem obra (logs/PETREA-WRAPPER-SALDO/entrada/r.rc:1; app/docs/BACKLOG.md:3403).  
PILHA-DA-BATIDA-RECALCULO-INLINE | LISTA e CAMPO | 26/12 19:06 | SO-ORDEM | Deixar na vez expressamente determinada pelo aval de hoje (x_1, item 1; app/docs/CORTES.md:2212,2213).  
PORTA-DO-EXPORT-SEM-BECO | pouso_e1 | 18/12 08:37 | VENCIDA | rc=0, pouso b488a493a (logs/PORTA-DO-EXPORT-SEM-BECO/pouso_e1/r.rc:1).  
PORTA-MEDE-A-QUE-VAI-SAIR | carimbo da porta de 23/12 | 22/12 19:45 | PROVA | carimbo anterior com uma divergência (app/docs/RELATO.md:259); [nao verificado: carimbo de 23/12].  
POUSO-REGRAVA | pouso da frase na skill | 22/12 19:45 | VENCIDA | rc=0, a34ccafb6 no ar às 22:07 (logs/POUSO-REGRAVA-NA-SKILL/pouso_1/r.rc:1; app/docs/BACKLOG.md:1420).  
PUBLICADOR-NUMA-PASSADA | inteira cj2 dos SELOS-LENTOS | 20/12 10:06 | OBRA | rc=9, falta prova exitosa do comboio; PISTA-PESO posteriormente fechada (logs/SELOS-LENTOS-CENSO-300/inteira_cj2/r.rc:1; app/docs/BACKLOG.md:2950).  
PWA-CIRCULO-TEXTO-INTERVALO | pouso_reg6 da ESMERIL | 26/12 17:15 | OBRA | janela exclusiva do registro impede junção na main (app/docs/BACKLOG.md:3044); rc ausente no x_2.  
Q-VIVAS-LEITORES-SEM-JUIZ | pouso_ja14 | 20/12 18:13 | VENCIDA | rc=0, pouso 02f8a79ea (logs/Q-VIVAS-LEITORES-SEM-JUIZ/pouso_ja14/r.rc:1).  
RC1-2-VENCENDO-EXCLUI-VENCIDO | entrada_c1 | 12/12 21:23 | VENCIDA | rc=0 colhido às 21:25; zero afetados (app/docs/RELATO.md:10600). O x_2 já contém a declaração de trava nada.  
RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER | ordem dos escritores de ausência | 30/11 00:51 | VENCIDA | LOST-UPDATE 1b3b1f618 e DP-LOTE d0c687aea no ar; virou saída simples (app/docs/BACKLOG.md:833,2537,2715).  
REGUA-DO-PERIODO | construtor_c1 da dona | 17/12 12:12 | VENCIDA | rc=0 às 12:23:00 (logs/REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE/construtor_c1/r.rc:1).  
RELATO-ENXUTO-1212-1305 | pouso CRON | 12/12 13:15 | VENCIDA | CRON pousada 8efc5be9a em 12/12 (app/docs/BACKLOG.md:886), embora o rc antigo esteja ausente no x_2.  
REMEDE-FIM-DE-FESTA-0412 | pouso da E4B | 04/12 23:16 | VENCIDA | dd003c450, rc=0 e deploy OK; conferir célula de contrato (app/docs/RELATO.md:6708; app/docs/BACKLOG.md:850).  
RESOLVER-F1 | smoke do Ronald | 22/12 12:18 | PALAVRA | falta smoke nominal (app/docs/BACKLOG.md:2592).  
ROTULO-APLICADA-SEM-BATIDA | pouso O38 | 20/12 12:47 | VENCIDA | O38 pousada a682f237e em 21/12; saldo deve passar pela entrada (app/docs/BACKLOG.md:2547).  
SAIDA-NOTURNA-NO-DIA-CERTO | K1 ORDEM-CADASTRO-CELULA | 21/12 07:50 | VENCIDA | K1 no ar em bdf65214a e 2f0783f3f, 23/12 21:38 (app/docs/BACKLOG.md:2235).  
SELO-ALARME-NO-BWRAP-1212-0058 | construtor_c1 | 12/12 00:59 | VENCIDA | rc=0 (logs/SELO-ALARME-NO-BWRAP-1212-0058/construtor_c1/r.rc:1), absorvida pela LIMPEZA-2 conforme x_2.  
SELO-LE-O-RELATO-ROTACIONADO | volta_c2 | 06/12 19:54 | OBRA | rc=1 pelo selo de alarme, c3 também rc=1 pelo host; falta prova exitosa (app/docs/RELATO.md:6892,6903,6928).  
SELO-PERFORMANCE-RESPOSTA-NO-FUTURO | inteira_c49b da SAIDA | 13/12 05:13 | VENCIDA | rc=0, pouso a4ef445af (logs/SAIDA-NOTURNA-NO-DIA-CERTO/inteira_c49b/r.rc:1; app/docs/BACKLOG.md:3011).  
SELO-SO-QUANDO-MUDA-1212-0840 | construtor_c2 | 12/12 09:34 | VENCIDA | rc=0 (logs/SELO-SO-QUANDO-MUDA-1212-0840/construtor_c2/r.rc:1); pouso e2132d093 no x_2.  
SELOS-DE-HOST-VERMELHOS-NO-MAIN | volta_o1 dos SELOS-LENTOS | 18/12 02:15 | OBRA | rc=1, falta prova verde dessa volta (logs/SELOS-LENTOS-CENSO-300/volta_o1/r.rc:1).  
SELOS-LENTOS | inteira_k1 do comboio de host | 13/12 13:26 | VENCIDA | rc=0, pouso 9a9ce8eb9 (logs/SELOS-DE-HOST-VERMELHOS-NO-MAIN/inteira_k1/r.rc:1; app/docs/BACKLOG.md:1544).  
SITUACAO-LEITOR-CRU | inteira_pouso_c11_p2 | 03/12 19:21 | VENCIDA | rc=0 cert=0 (logs/SITUACAO-LEITOR-CRU/inteira_pouso_c11_p2/r.rc:1); pouso c06ed46c7 no x_2.  
SMOKE-NAVEGADOR-NAO-FECHA | pouso da LISTA | 26/12 16:04 | OBRA | leitura do veredito e encerramento do navegador; arquivo da GAVETA em comum registrado (app/docs/RELATO.md:24138,24217); [nao verificado: arquivo exato em comum com a LISTA].  
SMOKE-PRAZO-CURTO-DEMAIS | inteira_comboio4 | 13/12 07:19 | VENCIDA | rc=0, pouso 67bf17b71 (logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/inteira_comboio4/r.rc:1; app/docs/BACKLOG.md:3012).  
SUITE-POR-IMPACTO | decisão do Ronald | 05/12 10:52 | PALAVRA | congelada pelo CORRIGE-NOITE-0512-1050; [nao verificado: novo aval].   [nao verificado]


[truncado em 20000 de 24989 caracteres]

## 26/12 19:16 · sessao 556d62adb3b5 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: verde | leitores 69 | portas da fatia 1 13 | cadastro de base sim | teto 2 voltas | proximo: aval do Ronald ao contrato | onde: app/docs/BACKLOG.md:2946
PERGUNTA: Ronald, aprova (A, recomendada) proteger as 12 portas de escala e fechar a consulta geral da IA para o perfil de posto que já existe, usando os postos cadastrados, em até 2 voltas; ou (B) incluir também a própria conta de gestão do supervisor, com um perfil de alcance limitado e revisão dos seus acessos, em duas fatias de até 2 voltas cada?

## 1. ENTRADA-DE-OBRA

1. **Já faz ou é produção?** É obra de autorização. O juiz de visibilidade existe, mas as portas de escala consultam pessoas e vínculos sem aplicá-lo. `app/colaboradores/mixins.py:200-265`, `app/escala/views_plano_folgas.py:61-76`, `CLAUDE.md:261-262`

2. **Quanto afeta?** A sonda fornecida de 26/12 registra 26 contas com `ver_escalas`, 594 colaboradores em quatro empresas e zero contas com exposição excedente. O BACKLOG confirma as 26 contas e a ausência de exposição excedente. Dias, minutos, exposição nas demais portas e quantidade de futuros supervisores [nao verificado]. A trava quantitativa foi dispensada expressamente pelo item (2) de x_1. `app/docs/BACKLOG.md:3067`, `CLAUDE.md:263-269`

3. **Cabe em saída existente?** A autoridade existente deve ser reaproveitada, mas cadastro, aviso ou lista ao DP não corrigem a consulta que entrega pessoas de outros postos. `app/colaboradores/mixins.py:238-265`, `app/escala/views.py:357-369`, `CLAUDE.md:270-272`

4. **Depende de juiz em obra?**

   - ESCOPO-POR-BASE é a dona do juiz de visibilidade por posto. A PLANO-DE-FOLGAS-RECORTE já foi incorporada a ela. `app/docs/BACKLOG.md:2946,3067`
   - HAIKU-OPERADOR-PERGUNTA consome o juiz de colaboradores existente. Está em curso, mas seu contrato não manda substituí-lo. `app/docs/CORTES.md:2116,2242`, `app/docs/BACKLOG.md:3066`
   - GESTAO-DE-CAMPO-PAGINA-UNICA está em curso e altera as condições de escrita do vínculo de supervisão, que será entrada do juiz. Exige conferência conjunta dessa entrada. `app/docs/BACKLOG.md:3063`, `app/docs/LEIS.md:766`
   - IA-DOMINIO-POR-FERRAMENTA tem a responsabilidade pelo recorte das consultas da IA. Existe uma dependência de autorização que deve ser resolvida antes de qualquer habilitação de escala ao perfil restrito. `app/docs/BACKLOG.md:832`, `app/core/ia_acoes.py:11-15,34-37`
   - Outra obra viva unificando diretamente os dois juízes de visibilidade [nao verificado].

5. **Apetite.** Uma primeira fatia, com teto proposto de duas voltas, abrangendo as 12 portas registradas e uma porta adicional de isolamento da IA. Construção condicionada à resposta do Ronald. `CLAUDE.md:277-282`, `app/docs/BACKLOG.md:2946`, `app/core/views_ia.py:881-889`

O aval original e a incorporação das 12 portas conferem com a finalidade da leitura. O registro literal do novo aval x_1 na cópia [nao verificado]. `app/docs/PROMPTS.md:3417`, `app/docs/BACKLOG.md:2946`, `app/docs/CORTES.md:2242`

## 2. LISTA DE HOJE

**69 leitores e portas confirmados na cópia**, contando as saídas agrupadas conforme x_2 e incluindo as seis portas de gravação de x_3. O universo completo de todas as rotas individuais por ID [nao verificado].

Na coluna de autorização, as ações são permissões RBAC efetivas, com passe de superusuário. A IA usa a união das ações e token do cliente. `app/colaboradores/mixins.py:322-349`, `app/core/ia_acoes.py:63-69`, `app/core/views_ia.py:881-936`

### Core — 12

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/core/views.py:627-656` | `/painel/` | KPI global de postos e cobertura | ver_painel_situacional | Não |
| `app/core/views.py:762-764,845-877` | `/painel/tv/` | Postos, equipe e cobertura | ver_painel_situacional | Empresa opcional |
| `app/core/services/painel_op.py:246-278`, `app/core/views.py:595-640` | `/painel/`, `/painel/lote/` | Grade, cobertura, pessoas e alertas | ver_painel_situacional | Empresa e situação opcionais |
| `app/core/busca.py:116-177,207-216`, `app/core/views.py:90-106` | `/buscar/` | Busca de posto, pessoa e chamado | Staff; também IA | Empresa opcional |
| `app/core/views_config.py:512-540` | `/configuracoes/saude/` | Total de postos e pessoas ativos | ver_saude_sistema | Não |
| `app/core/views_painel_campo.py:66-114`, `app/core/views_supervisao_campo.py:25-54` | `/gestao-de-campo/?aba=postos` ou `supervisores` | Postos, donos, equipe e turno | gerir_usuarios | Praça, estado e busca |
| `app/core/views_supervisao_campo.py:80-105` | `/configuracoes/supervisao-campo/busca/` | Candidatos a supervisor | gerir_usuarios | Ativos e ainda não supervisores |
| `app/core/views_supervisao_campo.py:89-96` | `/configuracoes/supervisao-campo/supervisores/` | Supervisores elegíveis | gerir_usuarios | Ativos |
| `app/core/views_painel_campo.py:48-64,105-114` | `/gestao-de-campo/?aba=historico` | Pessoas, contas e atividade | gerir_usuarios | Dia e busca |
| `app/core/views_painel_campo.py:116-160` | `/gestao-de-campo/<tipo>/<pk>/` e PDF | Atos de gestão por pessoa | gerir_usuarios | Alvo e dia solicitados |
| `app/core/views.py:182-220,1152-1195` | `/`, `/dashboard/dados/` | Pessoas, postos, batidas e alertas | ver_dashboard_gestao | Data e fila |
| `app/core/views.py:971-1015` | `/api/batida/<id>/detalhe/` | Nome, matrícula, posto e histórico | ver_dashboard_gestao | ID solicitado |

### Colaboradores — 22

Rotas relativas a `/colaboradores/`, salvo admin e API. `app/config/urls.py:24-26,37`

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/colaboradores/views.py:316-325,379-393` | `vincular/<cid>/painel/` | Pessoa e seletor de postos | ver_cadastro | Ativos |
| `app/colaboradores/views.py:871-902` | `postos/` | Postos e quantidade de pessoas | ver_postos | Empresa, praça, situação |
| `app/colaboradores/views.py:707-725`, `app/colaboradores/services/gaveta_posto.py:28-68` | `postos/<pid>/painel/` | Equipe e grade semanal | ver_postos + ver_cadastro | Posto solicitado |
| `app/colaboradores/views.py:1334-1338` | `novo/` | Seletor de postos | editar_cadastro | Ativos |
| `app/colaboradores/views.py:1476-1481` | `<cid>/editar/` | Pessoa e postos | editar_cadastro | Ativos |
| `app/colaboradores/views.py:1929-1965,2017-2032` | `beneficios/` | Pessoas e postos | ver_beneficios | Filtros opcionais |
| `app/templates/colaboradores/empresas.html:40`, `app/colaboradores/views.py:589-594` | `empresas/` | Total de postos por empresa | ver_cadastro | Empresas da UI |
| `app/templates/colaboradores/pracas.html:31`, `app/colaboradores/views.py:662-666` | `pracas/` | Total de postos por praça | ver_cadastro | Não |
| `app/colaboradores/admin.py:33-36` | `/admin/colaboradores/posto/` | Cadastro de postos | Admin Django | Filtros opcionais |
| `app/colaboradores/admin.py:75-93` | `/admin/colaboradores/devicecolaborador/`, `/admin/autocomplete/` | Aparelho, pessoa e posto | Admin Django | Busca |
| `app/colaboradores/services/geofence_raios.py:35-101` | `/api/mensageria/revisao-semanal/` | Postos com problemas de cerca | Token/IA | Critério do diagnóstico |
| `app/colaboradores/views.py:33-66,125-150` | `vincular/` | Pessoas e postos | editar_cadastro | Empresa e busca |
| `app/colaboradores/views.py:1241-1312` | `/colaboradores/` | Cadastro nominal e posto | ver_cadastro | Filtros opcionais |
| `app/colaboradores/views.py:738-759` | `postos/<pid>/colabs/buscar/` | Candidatos, matrícula e posto atual | ver_postos + ver_cadastro | Ativos fora do posto solicitado |
| `app/colaboradores/admin.py:48-51` | `/admin/colaboradores/colaborador/` | Pessoas e postos | Admin Django | Filtros opcionais |
| `app/colaboradores/views.py:1713-1724` | `usuarios/` | Pessoas, postos e logins | gerir_usuarios | Situação |
| `app/colaboradores/views.py:2845-2938,3027-3095` | `painel-situacional/` e `linhas/` | Pessoas, postos e contadores | ver_painel_situacional | Operação e filtros |
| `app/colaboradores/views.py:3098-3156,3175-3219` | `disponibilidade/` | Pessoas disponíveis e postos | ver_inconsistencias | Data e empresa |
| `app/colaboradores/views.py:3284-3302` | `pendencias-disputa/` | Pessoas na fila de disputas | ver_painel_situacional | Situação da disputa |
| `app/colaboradores/views.py:2037-2083` | `beneficios/novo/` | Seletor nominal | editar_beneficios | Ativos |
| `app/colaboradores/views.py:2159-2187` | `beneficios/exportar/` | CSV de pessoas | ver_beneficios | Competência e situação |
| `app/colaboradores/views.py:2295-2315` | `beneficios/solicitacoes/` | Pessoas e pedidos | ver_beneficios | Situação |

### Escala — 15

As primeiras 12 linhas são as portas registradas em x_3. Rotas relativas a `/escala/`. `app/escala/urls.py:8-39`, `app/docs/BACKLOG.md:2946`

| Arquivo:linha | Rota | O que mostra ou altera | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/escala/views_plano_folgas.py:25-76` | `plano-folgas/` | Pessoas, postos e folgas | ver_escalas | Empresa e posto solicitados |
| `app/escala/views.py:166-189,267-319` | `tipos/` | Pessoas, contagens e busca | ver_escalas | Filtros opcionais |
| `app/escala/views.py:357-369` | `tipos/<tid>/colaboradores/` | Nome, matrícula, empresa e posto | ver_escalas | Tipo solicitado |
| `app/escala/views.py:465-486` | `tipos/<tid>/colaboradores/buscar/` | Pessoas candidatas | ver_escalas | Ativos e disponíveis |
| `app/escala/views.py:518-546` | `folgas/` | Pessoas e contagens por calendário | ver_escalas | Vínculos do calendário |
| `app/escala/views.py:390-410` | `tipos/<tid>/excluir/` | Contagens ativas e históricas na recusa | editar_escalas | Tipo solicitado |
| `app/escala/views_plano_folgas.py:132-176` | `plano-folgas/toggle/` | Prévia e alteração de folga | editar_escalas | ID do vínculo |
| `app/escala/views_plano_folgas.py:179-252` | `plano-folgas/aplicar/` | Prévia e gravação em lote | editar_escalas | IDs solicitados |
| `app/escala/views.py:488-514` | `tipos/<tid>/colaboradores/remove/` | Encerra vínculo de pessoa | editar_escalas | Tipo e pessoa solicitados |
| `app/escala/views.py:609-659` | `folgas/<cid>/aplicar/` | Altera vínculos e células | editar_escalas | Tipo solicitado |
| `app/escala/views.py:549-605` | `folgas/<cid>/editar/` | Calendário compartilhado e vínculos | editar_escalas | Calendário solicitado |
| `app/escala/views_wizard.py:95-125` | `tipos/<tid>/wizard/salvar/` | Altera template e vínculos | editar_escalas | Tipo solicitado |
| `app/escala/services/semana_do_posto.py:232-259` | `/api/mensageria/semana-do-posto/` | Ranking semanal dos postos | Token/IA | Semana |
| `app/escala/views.py:746-772` | `cadastro-x-realidade/` e `?formato=pdf` | Lista nominal e PDF | ver_escala, singular | Juiz aplicado somente ao botão de revisão |
| `app/escala/admin.py:30-44` | `/admin/escala/escalacolaborador/` | Pessoas, postos, tipos e datas | Admin Django | Filtros do admin |

### Ponto — 2

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/ponto/worklist.py:38-99`, `app/colaboradores/views.py:3306-3322` | `/colaboradores/painel-inconsistencias-posto/` | Pessoas e lacunas por posto | ver_inconsistencias | Chamados vivos e escalas ativas |
| `app/ponto/views.py:3284-3330` | `/ponto/cobertura/disponiveis/` | Pessoas, matrículas e postos de origem | editar_cobertura | Disponibilidade |

### Demais apps — 18

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/comunicados/views.py:88-135` | `/comunicados/console/` | Seletores de pessoas e postos | gerir_comunicados | Pessoas ativas |
| `app/ferias/views.py:23-75` | `/ferias/` | Pessoas, saldos e postos | ver_ferias | Empresa e posto opcionais |
| `app/inteligencia/views.py:25-70,108-110` | `/inteligencia/` | KPIs de postos | ver_dashboard_gestao | Empresa opcional |
| `app/inteligencia/views.py:201-230,301-316` | `/inteligencia/api/<slug>/` | Listas de postos e pessoas | ver_dashboard_gestao | Empresa opcional |
| `app/relatorios/views.py:865-921` | `/relatorios/filtro-search/` | Busca de postos e contagens | ver_relatorios | Termo e IDs |
| `app/relatorios/views.py:1494-1497,1565-1567` | `/relatorios/builder/` | Seletor de postos | ver_relatorios | Empresas da UI |
| `app/relatorios/views.py:1427,1484-1488,1504-1562` | `/relatorios/builder/?formato=csv/pdf` | Pessoas agrupadas por posto | ver_relatorios | Filtros solicitados |
| `app/relatorios/views.py:1637-1678,1705-1710` | `/relatorios/ranking-furos/` | Postos, contagens e percentuais | Staff | Empresa |
| `app/relatorios/views.py:840-863` | `/relatorios/colab-search/` | Busca nominal | ver_relatorios | Termo |
| `app/folha/views_retrato.py:104-121,258-264,297-303` | `/folha/exportar/retrato/` e `retrato.pdf` | Pessoas e postos do retrato | ver_folha | Empresa e competência |
| `app/folha/views_gestao.py:21-32,55-69` | `/folha/gestao/` | Pessoas e postos | ver_folha + ver_saude_sistema | Empresa e competência |
| `app/holerite/views.py:414-463` | `/holerite/celula/<empresa>/<ano>/<mes>/` | Pessoas e postos | ver_folha | Empresa e competência |
| `app/chamados/services/disputa_emissao.py:351-359,466-476` | `/chamados/meu-atendimento/`, `/api/disputa/perguntas/` | Opções de postos | Colaborador autenticado | Empresa da pergunta |
| `app/chamados/views_resolver.py:28-31,84-105` | `/chamados/resolver/` | Pessoas, postos e praças da fila | Gestor + ver_saude_sistema | Empresa e filtros |
| `app/chamados/views_resolver.py:110-124` | `/chamados/resolver/<id>/` | Gaveta nominal | Gestor + ver_saude_sistema | ID solicitado |
| `app/api/views_mensageria.py:596-638` | `/api/mensageria/saude/` | Ranking de postos | Token/IA | Retrato global |
| `app/api/views_mensageria.py:1221-1229,1285-1325` | `/api/mensageria/pendencias-cadastro/` | Postos e pessoas com pendências | Token/IA | Cadastro ativo |
| `app/api/views_mensageria.py:2119-2153` | `/api/mensageria/semana-do-posto/?posto=...` | Pessoas e pendências do posto | Token/IA | Posto escolhido |

### Fechamento do censo

| App | Confirmados |
|---|---:|
| Core | 12 |
| Colaboradores | 22 |
| Escala | 15 |
| Ponto | 2 |
| Comunicados | 1 |
| Férias | 1 |
| Inteligência | 2 |
| Relatórios | 5 |
| Folha | 2 |
| Holerite | 1 |
| Chamados | 3 |
| API | 3 |
| **Total** | **69** |

Dos 33 leitores de x_2, todos continuam presentes na classe investigada. A tabela acrescenta 11 portas de x_3 sem duplicar o Plano de Folgas, 17 leitores de core e colaboradores, o detalhe de batida, dois leitores adicionais de escala e cinco dos demais apps. Referências nas linhas acima.

**Já recortados, fora da contagem:**

- Dashboard do supervisor. `app/core/views.py:341-358`
- Diagnóstico da gaveta do colaborador. `app/colaboradores/views.py:3222-3227`
- Rescisões e histórico de rescisões. `app/folha/views_rescisao.py:29-109`, `app/folha/views_gestao.py:84-88`
- Seleção de pessoas para troca de plantão. `app/ponto/views_troca_de_plantao.py:15,49`, `app/ponto/services/troca_de_plantao.py:47-55`

Os leitores novos comprovados incluem Gestão de Campo, Resolver e Folha Gestão. A data de nascimento das demais omissões do mapa anterior [nao verificado]. `app/docs/BACKLOG.md:3051,3056,3060`

## 3. O CADASTRO DE BASE AINDA É PRECISO?

**Sim, para cumprir o produto de 03/12. A primeira fatia pode usar o cadastro de postos já existente.** `app/docs/BACKLOG.md:2946`, `app/colaboradores/models.py:646-664`

| Questão | Resposta |
|---|---|
| Onde se guarda supervisor → posto? | `PostoSupervisor.supervisor`, `posto` e `ativo`. O par é único. `app/colaboradores/models.py:646-664` |
| Tem vigência por data? | Tem `criado_em` e estado ativo/inativo, sem intervalo de vigência da atribuição. `app/colaboradores/models.py:646-664` |
| Onde se guarda conta → supervisor? | `LigacaoConta.usuario`, `colaborador`, `inicio` e `fim`. Essa ligação identifica quem usa a conta. `app/colaboradores/models.py:670-687` |
| Quem escreve? | Gestão de Campo, pela porta protegida por `gerir_usuarios`, usando o escritor de estrutura. `app/core/views_supervisao_campo.py:140-208`, `app/colaboradores/services/estrutura.py:250-301,325-375` |
| O juiz pode ler dali? | Sim. Já lê `PostoSupervisor` no ramo `supervisor_posto`. Precisa respeitar o dono efetivo que a Gestão de Campo reconhece, inclusive vínculos antigos duplicados e desligamentos. `app/colaboradores/mixins.py:221-229`, `app/colaboradores/services/estrutura.py:146-162` |

**O cuidado decisivo:** a conta de gestão ligada pela Gestão de Campo é diferente do login cadastral do colaborador. A ligação exige conta sem `user.colaborador`, enquanto o juiz de supervisor de posto procura justamente `user.colaborador`. `app/colaboradores/services/estrutura.py:310-322`, `app/colaboradores/mixins.py:154-179,221-229`

O cadastro de usuários oferece Supervisão, DP, Chefe e [nome]. O perfil Supervisor de Posto existe no cadastro de colaboradores. `app/core/views_usuarios.py:35-59`, `app/colaboradores/models.py:283-290`

Portanto, o cadastro de campo já resolve a atribuição individual de postos. O cadastro de base continua necessário para representar:

- Uma base com nome e várias praças.
- Uma conta responsável por várias bases.
- A entrada automática de um posto novo pela sua praça.
- O aviso de supervisão sem base e o tratamento gerencial de praças indefinidas.

`app/docs/PROMPTS.md:3417`, `app/docs/BACKLOG.md:2946`, `app/colaboradores/models.py:177-190,221-237`

Sem o cadastro de base, perderíamos essas quatro capacidades previstas no aval original.

## 4. CONTRATO DA MENOR PRIMEIRA FATIA

**13 portas, teto de duas voltas, com isolamento do perfil de posto existente.** A ampliação para contas de gestão vinculadas pelo campo depende da escolha de Ronald sobre o perfil limitado. `app/docs/BACKLOG.md:2946`, `app/core/views_usuarios.py:35-59`, `app/core/ia_acoes.py:34-69`

### Origem única

O universo de pessoas vem de `get_colaboradores_visiveis`, e o de postos de `get_postos_visiveis`. Ambos já existem. A origem da atribuição individual é o cadastro de supervisão existente, com a semântica do dono efetivo. `app/colaboradores/mixins.py:200-265`, `app/colaboradores/services/estrutura.py:146-162`

É indispensável conferir também o posto do vínculo de escala. Hoje o juiz de pessoas lê o posto cadastral, enquanto o vínculo de escala guarda seu próprio posto. O RED inclui uma pessoa cadastrada no posto A, mas escalada no B. `app/colaboradores/mixins.py:258-260`, `app/escala/models.py:1007-1009`, `app/escala/views_plano_folgas.py:68-76`

### Portas e RED contratados

| Porta | RED obrigatório proposto |
|---|---|
| 1. GET `plano-folgas/` | Supervisor de A recebe somente pessoas, postos e folgas permitidos. Forçar B no endereço retorna recusa sem dados de B. `app/escala/views_plano_folgas.py:37-76` |
| 2. GET `tipos/` | HTML, HTMX, pesquisa nominal, contagens e opção de escala em uso respeitam o recorte. `app/escala/views.py:166-189,267-319` |
| 3. GET `tipos/<tid>/colaboradores/` | JSON contém somente pessoas autorizadas. `app/escala/views.py:357-369` |
| 4. GET `tipos/<tid>/colaboradores/buscar/` | Buscar nome de pessoa de B devolve zero resultados. `app/escala/views.py:465-486` |
| 5. GET `folgas/` | Nomes e contagens por calendário respeitam o recorte. `app/escala/views.py:518-546` |
| 6. POST `tipos/<tid>/excluir/` | Recusa de exclusão sem revelar contagens de vínculos alheios e sem excluir definição compartilhada. `app/escala/views.py:390-410` |
| 7. POST `plano-folgas/toggle/` | ID de B recusado na prévia e na confirmação, sem gravação. `app/escala/views_plano_folgas.py:132-176` |
| 8. POST `plano-folgas/aplicar/` | Lote contendo A e B é recusado integralmente. `app/escala/views_plano_folgas.py:179-252` |
| 9. POST `tipos/<tid>/colaboradores/remove/` | ID forjado de pessoa de B não encerra vínculo. `app/escala/views.py:488-514` |
| 10. POST `folgas/<cid>/aplicar/` | Calendário aplicado a tipo compartilhado com B é recusado antes de qualquer escrita. `app/escala/views.py:609-659` |
| 11. GET/POST `folgas/<cid>/edita

[truncado em 20000 de 24449 caracteres]

## 26/12 19:15 · sessao 889345d2e0fb · - · - · origem=Ronald (tmux)

55 entradas. VENCIDA 31 | ARQUIVO 2 | LEI 0 | PALAVRA 6 | OBRA 9 | PROVA 5 | SO-ORDEM 2.

NOTURNO-NAO-APURADO | DIFF e5c | 21/12 11:35 | VENCIDA | logs/NOTURNO-NAO-APURADO/sonda_diff_e5c/r.rc:1 rc=0 às 11:50:04; colher o mérito.

O-OUTBOX-PUSH-ANTES-DO-COMMIT | prova de ato desfeito com push | 19/12 19:27 | PROVA | alcance inicial zero; [nao verificado: prova de ato desfeito]. [nao verificado]

O155 | gerador da O50 e passivo com ! próprio | 17/12 11:19 | PALAVRA | O50 fechada sem construir, 214 células na lista DP; o contador depende de retirar células pós-demissão, passivo requer ! (app/docs/BACKLOG.md:1527,1622).

O175 | verif_c3 | 13/12 07:45 | VENCIDA | logs/O175/verif_c3/r.rc:1 rc=0 07:48:32; pouso 62519ac61.

ORACULO-E6-43-DEFEITOS | limite Codex até 10/12 04:27 | 10/12 04:27 (prazo) | VENCIDA | data passou; PROXIMO de 12/12 já registra aposentadoria; [nao verificado: linha do PROXIMO]. [nao verificado]

ORFAS-VOLTOU | O38 e REABRIR-QUESTIONARIO-DESTRUTIVO | 20/12 12:29 | ARQUIVO | app/chamados/services/fio.py e modal_fio.html em comum (app/docs/RELATO.md:4640); O38 pousou, REABRIR encerrou sem pouso; [nao verificado: resolução da condição de pouso da REABRIR].

ORIGEM-DISPUTA-S84-RETRO | pouso_k1 | 13/12 16:56 | VENCIDA | logs/ORIGEM-DISPUTA-S84-RETRO/pouso_k1/r.rc:1 rc=0, pouso 23528f0b5.

PAR-PELO-TURNO | resposta Ronald | 17/12 14:49 | PALAVRA | PAR encerrada sem pouso por aval PAR-ENCERRA-1712-1430, donas definidas (app/docs/BACKLOG.md:3377, app/docs/RELATO.md:15241); retirar da lista de vivas.

PECA-E-PISTA-1312-2100 | PETREA wrapper e disjuntor | 13/12 21:02 | VENCIDA | fatia wrapper/disjuntor/selo pousada 4ea9994d6 em 18/12 20:07 (app/docs/BACKLOG.md:3028).

PETREA-WRAPPER-SALDO | entrada de obra | 19/12 23:09 | VENCIDA | logs/PETREA-WRAPPER-SALDO/entrada/r.rc:1 rc=0; fechada sem obra (app/docs/BACKLOG.md:3403).

PILHA-DA-BATIDA-RECALCULO-INLINE | LISTA e CAMPO | 26/12 19:06 | SO-ORDEM | deixar a vez expressa no aval; chave segue subordinada a Ronald (app/docs/CORTES.md:2212-2213).

PORTA-DO-EXPORT-SEM-BECO | pouso_e1 | 18/12 08:37 | VENCIDA | logs/PORTA-DO-EXPORT-SEM-BECO/pouso_e1/r.rc:1 rc=0, pouso b488a493a.

PORTA-MEDE-A-QUE-VAI-SAIR | carimbo da porta de 23/12 | 22/12 19:45 | PROVA | carimbo de 22/12 tinha uma divergência; [nao verificado: carimbo de 23/12] (app/docs/RELATO.md:259).

POUSO-REGRAVA | pouso da frase na skill | 22/12 19:45 | VENCIDA | logs/POUSO-REGRAVA-NA-SKILL/pouso_1/r.rc:1 rc=0, a34ccafb6 no ar em 22/12 22:07 (app/docs/BACKLOG.md:1420).

PUBLICADOR-NUMA-PASSADA | inteira cj2 dos SELOS-LENTOS | 20/12 10:06 | OBRA | logs/SELOS-LENTOS-CENSO-300/inteira_cj2/r.rc:1 rc=9; falta prova exitosa do comboio; PISTA-PESO fechada posteriormente (app/docs/BACKLOG.md:2950).

PWA-CIRCULO-TEXTO-INTERVALO | pouso_reg6 da ESMERIL | 26/12 17:15 | OBRA | janela exclusiva do registro impede junção na main; falta rc do pouso (app/docs/BACKLOG.md:3044; [nao verificado: pouso_reg6]).

Q-VIVAS-LEITORES-SEM-JUIZ | pouso_ja14 | 20/12 18:13 | VENCIDA | logs/Q-VIVAS-LEITORES-SEM-JUIZ/pouso_ja14/r.rc:1 rc=0, pouso 02f8a79ea (app/docs/BACKLOG.md:1736).

RC1-2-VENCENDO-EXCLUI-VENCIDO | entrada_c1 | 12/12 21:23 | VENCIDA | rc=0 colhido 21:25, 0 afetados (app/docs/RELATO.md:10600); a última linha do PROXIMO diz nada.

RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER | ordem dos escritores de ausência | 30/11 00:51 | VENCIDA | LOST-UPDATE 1b3b1f618 e DP-LOTE d0c687aea no ar; passou a saída simples sem obra própria (app/docs/BACKLOG.md:833,2537,2715).

REGUA-DO-PERIODO | construtor_c1 da dona | 17/12 12:12 | VENCIDA | logs/REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE/construtor_c1/r.rc:1 rc=0 às 12:23:00.

RELATO-ENXUTO-1212-1305 | pouso CRON | 12/12 13:15 | VENCIDA | CRON pousada 8efc5be9a em 12/12 (app/docs/BACKLOG.md:886), embora o r.rc antigo não exista.

REMEDE-FIM-DE-FESTA-0412 | pouso da E4B | 04/12 23:16 | VENCIDA | dd003c450 pousado, r.rc=0, deploy OK (app/docs/RELATO.md:6708); ainda conferir a célula de contrato (app/docs/BACKLOG.md:850).

RESOLVER-F1 | smoke do Ronald | 22/12 12:18 | PALAVRA | smoke nominal falta demonstrar (app/docs/BACKLOG.md:2592).

ROTULO-APLICADA-SEM-BATIDA | pouso O38 | 20/12 12:47 | VENCIDA | a682f237e em 21/12, obra fechada com O38 (app/docs/BACKLOG.md:2547).

SAIDA-NOTURNA-NO-DIA-CERTO | K1 ORDEM-CADASTRO-CELULA | 21/12 07:50 | VENCIDA | K1 no ar em bdf65214a e 2f0783f3f, 23/12 21:38 (app/docs/BACKLOG.md:2235).

SELO-ALARME-NO-BWRAP-1212-0058 | construtor_c1 | 12/12 00:59 | VENCIDA | logs/SELO-ALARME-NO-BWRAP-1212-0058/construtor_c1/r.rc:1 rc=0, absorvida pela LIMPEZA-2 [nao verificado: linha PROXIMO].

SELO-LE-O-RELATO-ROTACIONADO | volta_c2 | 06/12 19:54 | OBRA | rc=1 por selo de alarme; c3 depois também rc=1 por host, espera cura dos selos (app/docs/RELATO.md:6892,6903,6928). Falta prova exitosa da volta.

SELO-PERFORMANCE-RESPOSTA-NO-FUTURO | inteira_c49b da SAIDA | 13/12 05:13 | VENCIDA | logs/SAIDA-NOTURNA-NO-DIA-CERTO/inteira_c49b/r.rc:1 rc=0; pouso a4ef445af (app/docs/BACKLOG.md:3011).

SELO-SO-QUANDO-MUDA-1212-0840 | construtor_c2 | 12/12 09:34 | VENCIDA | logs/SELO-SO-QUANDO-MUDA-1212-0840/construtor_c2/r.rc:1 rc=0; e2132d093.

SELOS-DE-HOST-VERMELHOS-NO-MAIN | volta_o1 dos SELOS-LENTOS | 18/12 02:15 | OBRA | logs/SELOS-LENTOS-CENSO-300/volta_o1/r.rc:1 rc=1; falta prova verde dessa volta.

SELOS-LENTOS | inteira_k1 do comboio de host | 13/12 13:26 | VENCIDA | logs/SELOS-DE-HOST-VERMELHOS-NO-MAIN/inteira_k1/r.rc:1 rc=0; pouso 9a9ce8eb9 (app/docs/BACKLOG.md:1544).

SITUACAO-LEITOR-CRU | inteira_pouso_c11_p2 | 03/12 19:21 | VENCIDA | logs/SITUACAO-LEITOR-CRU/inteira_pouso_c11_p2/r.rc:1 rc=0 cert=0; pouso c06ed46c7.

SMOKE-NAVEGADOR-NAO-FECHA | pouso da LISTA | 26/12 16:04 | OBRA | leitura do veredito e encerramento do navegador; RELATO registra arquivo da GAVETA em comum (app/docs/RELATO.md:24138,24217); [nao verificado: nome exato do arquivo].

SMOKE-PRAZO-CURTO-DEMAIS | inteira_comboio4 | 13/12 07:19 | VENCIDA | logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/inteira_comboio4/r.rc:1 rc=0; pouso 67bf17b71 (app/docs/BACKLOG.md:3012).

SUITE-POR-IMPACTO | decisão Ronald | 05/12 10:52 | PALAVRA | tentativa congelada no CORRIGE-NOITE-0512-1050; [nao verificado: novo aval]. [nao verificado]

TELA-DO-COLAB-NAVEGADOR-V2 | aval novo | 23/12 02:27 | PALAVRA | volta encerrada, bloqueios permanecem; [nao verificado: novo aval].

TELA-VOLTA-AO-CONTEXTO | final_c6d | 04/12 02:50 | VENCIDA | logs/TELA-VOLTA-AO-CONTEXTO/final_c6d/r.rc:1 rc=0 APROVADO; pouso 7869d27e3.

TESTE-RETRATADA-INTERMITENTE | inteira_p1b da ORFAOS | 17/12 00:05 | VENCIDA | logs/ORFAOS-DOS-CENSOS-DE-HOST/inteira_p1b/r.rc:1 rc=0; pouso 242458ef5 (app/docs/BACKLOG.md:3389).

TIPO-NA-FONTE | pouso ATELA e RED item 3 | 06/12 17:03 | PROVA | ATELA pousada effbd15e4 (app/docs/BACKLOG.md:2314); falta provar o RED específico que lê a porta da ata (app/docs/RELATO.md:6744; [nao verificado: RED]).

TOLERANCIA-SEM-LEITOR | INTERVALO na valoração da pausa | 17/12 14:35 (topo 20/12) | VENCIDA | teto da pausa batida no ar d45c06645 em 22/12; INTERVALO fechada (app/docs/BACKLOG.md:1867,2962).

TRAVA-DA-VM-POR-CHEGADA | construtor_t2 ESMERIL | 20/12 21:58 | VENCIDA | logs/ESMERIL-DA-FABRICA/construtor_t2/r.rc:1 rc=0 22:07:44.

TRIAGEM-DAS-PENDURADAS | Codex leitura | 30/11 01:03 | VENCIDA | r.rc=0 01:13, aplicada em b6d106c7d (app/docs/RELATO-ARQUIVO.md:58192,58219).

TRIAGEM-TOPO-1212-1820 | aval corrigido Ronald | 12/12 18:21 | PALAVRA | substituído pelo 1826; nada marcado pelo próprio aval (app/docs/BACKLOG.md:3400).

TRIAGEM-TOPO-1212-1826 | confere/r.rc | 12/12 18:28 | VENCIDA | logs/TRIAGEM-TOPO-1212-1826/confere/r.rc:1 rc=0; aval superado (app/docs/BACKLOG.md:3399).

TRIAGEM-TOPO-1212-1951 | confere/r.rc | 12/12 19:56 | VENCIDA | logs/TRIAGEM-TOPO-1212-1951/confere/r.rc:1 rc=0; fechada com 10 marcas (app/docs/BACKLOG.md:3395).

TXT-RESCISAO-DOMINIO | parte A da FOLHA-GESTAO-ETAPA-2 | 26/12 14:15 | OBRA | usa a lista/gaveta da mesma tela, reorganizada pela parte A; app/folha/views_gestao.py:41-45,84-88 e app/docs/CORTES.md:2208-2209.

UI-GAVETA-ESCRITOR-UNICO | caso real | 18/12 22:38 | PROVA | 1 candidato em 90 dias; falta caso de erro demonstrado (app/docs/BACKLOG.md:3418).

UI-PILULA-HE-CENTRAL-COMPETENCIA-EM-FECHAMENTO | main congelada por COBPARC e O10-D | 17/12 06:40 | VENCIDA | prazo alternativo de 17/12 08:00 passou; 103884bac no ar (app/docs/BACKLOG.md:2316).

UI-RESCISAO | SMOKE e fila de pousos vazia | 06/12 18:16 | SO-ORDEM | deixar até conferir a fila; SMOKE pousou 557110fab (app/docs/BACKLOG.md:860); [nao verificado: fila vazia].

V3-BATERIA-DE-CASOS-PELA-REGRA | O280 | 26/12 11:23 | OBRA | turno aberto com crédito depende da cura O280, motor de cálculo e produtor do período (app/docs/BACKLOG.md:1780,1782).

VAO-DA-JORNADA-JUIZ | contratos estruturais 20/20 | 05/12 18:30 | PROVA | a fatia restante da ESMERIL-V2 ainda requer 20/20 e ! motor (app/docs/BACKLOG.md:2437).

VIGIA-ORFAS-NO-ESTADO | ordem dos instrumentos | 30/11 00:51 | ARQUIVO | bin/relato.sh em comum com PUBLICADOR-NUMA-PASSADA (app/docs/BACKLOG.md:2225,3392; bin/relato.sh:50-53).

VINCULO-DE-HOJE-FORA-DO-CENSO | host_t3 ESMERIL | 21/12 06:22 | OBRA | logs/ESMERIL-DA-FABRICA/host_t3/r.rc:1 rc=9; falta cura do censo no teto e volta verde.

VOLTA-DO-MEIO-1212-0032 | volta_c80 da FOLHA | 12/12 00:36 | OBRA | logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/volta_c80/r.rc:1 rc=1; falta resultado esperado apesar do próprio pouso 6d4b3f393.

WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA | pouso_e2 | 18/12 03:20 | VENCIDA | logs/WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA/pouso_e2/r.rc:1 rc=0; pouso 283c6f0a1.

## 26/12 19:13 · sessao b375a2750a16 · - · - · origem=Ronald (tmux)

45 obras, VENCIDA 24 | ARQUIVO 3 | LEI 2 | PALAVRA 5 | OBRA 3 | PROVA 6 | SO-ORDEM 2.

A-TELA-PARTE-2 | pouso da FOLGA-TRABALHADA-RESOLVE | 21/12 | OBRA | ambas usam o juiz do botão Resolver dia; FOLGA encerrou sem pouso, redefinir destino (app/docs/RELATO.md:6399; app/docs/BACKLOG.md:1165).
A4-PUSH-E-BOTAO-DA-ESPERA | inteira_cb2/r.rc da UI-PILULA | 20/12 | VENCIDA | rc=0, 20991 testes verdes (app/docs/RELATO.md:4249).
A4-PUSH-FILA-DO-VERIF-PB2 | verif_g3/r.rc do AVISO-ABONO | 20/12 | VENCIDA | rc=0, verificador colhido com um bloqueio próprio do AVISO (app/docs/RELATO.md:4592).
ABONO-X-SAIDA-ANTECIPADA | red_c2b/r.rc e pouso SMOKE | 04/12 | VENCIDA | rc=0 no x_2; SMOKE pousada 557110fab em 06/12 (app/docs/BACKLOG.md:860).
ABRANGENCIA-DOS-QUATRO-INSTRUMENTOS-SEM-PDF | leitura_c1 e chegada dos PDFs | 11/12 | LEI | leitura_c1 rc=0; PR000573 recebido, faltam PR000655 e RS000041 (app/docs/RELATO.md:7715,7734).
ABSOLVIDA-PELA-FOLGA | aval novo | 23/12 | PALAVRA | encerrada sem construir (app/docs/BACKLOG.md:2771).
ANEXO-CORTADO | aval novo do Ronald | 14/12 | PALAVRA | espera expressamente registrada (app/docs/BACKLOG.md:3385).
API-RETIDOS-ROTULO | laco_c8/r.rc | 16/12 | VENCIDA | rc=0, parte 2 fechada sem pouso (app/docs/RELATO.md:11860).
APP-LE-PROXIMA-BATIDA | nova versão nativa | 17/12 | PROVA | contrato para Android e iOS, [nao verificado: versão distribuída com cura] (app/docs/BACKLOG.md:2549).
APP-MENSAGENS | E4C D05 e RAIZ F1 | 20/12 | OBRA | MSG-2 usa porta única criada pela MSG-1 (app/docs/RELATO.md:4272-4273).
ATELA-PERGUNTA-PROPRIA-SEM-PAR | limite Codex até 10/12 04:27 | 10/12 | VENCIDA | pousada em effbd15e4 (app/docs/BACKLOG.md:2314).
ATOMICIDADE-PORTA-NO-MAIN | construtor_c1a/r.rc | 12/12 | VENCIDA | pousada em c3f1a165d (app/docs/BACKLOG.md:2716).
AUDITA-REGISTROS | aval Ronald | 18/12 | PALAVRA | limpeza/reorganização exige aval, [nao verificado: linha do PROXIMO, x_2].
AVAIS-1712 | sombra_1/r.rc | 17/12 | VENCIDA | quatro sondas colhidas rc=0 (app/docs/RELATO.md:15009).
BECO-FATIA-3-EXPORT-FORA | aval novo | 23/12 | PALAVRA | fechada com lista ao DP, apenas nova autorização reabre (app/docs/BACKLOG.md:1563).
BECO-FIO-FECHADO-CELULA-ABERTA | dinheiro_r2331/r.rc | 06/12 23:32 | VENCIDA | DINHEIRO 1 rc=0; pouso efetivo 703fa07b3 após revert (app/docs/RELATO.md:7032,7058).
BLOQUEIO-POR-ACHADO-1212-1840 | confere/r.rc e decisão | 12/12 | VENCIDA | conferência rc=0, aval retirado sem executar; não aplicar texto (app/docs/RELATO.md:10736; app/docs/BACKLOG.md:3398).
BO-[nome]-719 | três dias sem retenção até 03/12 | 30/11 | PROVA | prazo passou, [nao verificado: ausência de retenção nos três dias, x_2]. [nao verificado]
BO-ROTULO-FILA-DO-LAUDO-J1 | pouso_rd5b/r.rc | 20/12 | VENCIDA | rc=0, merge 86c488ede (app/docs/RELATO.md:3716).
BO-ROTULO-TERCEIRO-VOCABULARIO | próxima lavra do Retrato | 19/12 | PROVA | pousada, [nao verificado: conferência dos dias 13 e 16 após lavra] (app/docs/BACKLOG.md:2759).
CANARIO-MODELO | confere_aval/r.rc | 11/12 | VENCIDA | rc=0 e decisão da via registrada (app/docs/RELATO.md:8288).
CASO-DE-ORIGEM-1812-0825 | PETREA e lista | 18/12 | VENCIDA | PETREA 4ea9994d6, lista rc=0 (app/docs/BACKLOG.md:3028; app/docs/RELATO.md:16064).
CENTRAL-DE-ACAO-GAVETA | p19/verif/r.rc | 26/12 19:08 | OBRA | última volta, resultado decide junção ou encerramento (app/docs/BACKLOG.md:3052; x_2, r.rc ausente).
CENTRAL-DE-ACAO-LISTA | pouso da GAVETA | 26/12 19:06 | ARQUIVO | app/chamados/views_resolver.py:84,110; lista e gaveta compartilham frase/juiz de caso (app/docs/CORTES.md:2139).
CERCA-DO-DEV-0612 | janela até 07/12 14:33 | 06/12 | VENCIDA | data ultrapassada, falta verificar medição (app/docs/BACKLOG.md:2431).
CHAMADO-INTERNO-NA-GAVETA-DO-COLAB | construtor_e3/r.rc | 26/12 19:08 | VENCIDA | rc=0 às 19:08:33 no x_2, [nao verificado: linha do rc fora da cópia]; fatia 2 segue em prova.
CHAMADOS-NAO-LIDO-FORA-DA-TELA | fatia 2 CHAMADO-INTERNO e LISTA | 26/12 | ARQUIVO | app/api/views_core.py:311,313; contador compartilhado e universo visível fornecido pela fatia anterior (app/docs/CORTES.md:2258-2263).
[nome]-NA-IMPRESSAO | RAZAO-DA-SOBRA e simulação item 1 | 12/12 | PROVA | RAZAO pousada c45e9d33a, obra fechada pela medida; [nao verificado: simulação original] (app/docs/RELATO.md:6657,10976-10977).
CODEX-CUSTO-POR-OBRA | ordem/vaga | 30/11 | SO-ORDEM | Soltar pouso na vez, pré-requisito CLAUDE-MD-ENXUTO já pousado (app/docs/BACKLOG.md:1001,1123).
CODEX-FAZ-TUDO-WRAPPER-2 | célula velha | 30/11 | VENCIDA | pousada c8fe9d364 (app/docs/BACKLOG.md:2078).
CODEX-UPDATE-1212-0750 | pouso do comboio PAR+INTERVALO | 17/12 | SO-ORDEM | Deixar até Ronald revisar sequência de troca, PAR encerrou sem pouso (app/docs/CORTES.md:862; app/docs/BACKLOG.md:2198).
CONFERENCIA-MAO-DUPLA-1312-1940 | pouso da PETREA | 13/12 | VENCIDA | wrapper e disjuntor pousados 4ea9994d6 (app/docs/BACKLOG.md:3028).
COPIAR-TIPO-PERDE-HORARIO | entrada_c1/r.rc | 12/12 | VENCIDA | rc=0, obra própria não abre (app/docs/RELATO.md:10593; app/docs/BACKLOG.md:835).
CRON-MORTO-APARECE-1212-1226 | entrada/r.rc | 12/12 | VENCIDA | rc=0 (app/docs/RELATO.md:9491).
CRON-NAO-CABE-SOMBRA-155-MIN | data 25/12 04:05 | 23/12 | VENCIDA | prazo passou, [nao verificado: resultado do crons.sh check] (app/docs/BACKLOG.md:890).
CRON-NAO-CABE-SOMBRA-87-MIN | inteira_c22/r.rc | 12/12 | VENCIDA | rc=0, pouso 8efc5be9a (app/docs/RELATO.md:9592; app/docs/BACKLOG.md:886).
CURA-DE-FASE-NO-OP-APOS-FALHA | pouso SELO-LE-O-RELATO-ROTACIONADO | 06/12 | VENCIDA | própria obra pousada e8b7816b9, fechada pela entrada posterior (app/docs/BACKLOG.md:2983; commit no x_2).
CUSTO-DE-COORDENACAO-TURNOS-0912-1830 | limite Codex até 10/12 | 09/12 | VENCIDA | prazo passou, aval substituído (app/docs/BACKLOG.md:3015).
CUSTO-DE-COORDENACAO-TURNOS-1012-0235 | primeiro efeito real de B1 | 18/12 | PROVA | [nao verificado: registro de agente poupado com filho vivo] (app/docs/CORTES.md:926).
CUSTO-DE-COORDENACAO | os dois rc | 02/12 | VENCIDA | pousada ba5074c67 (app/docs/RELATO.md:14160).
DESLIGADO-PORTA-DO-CHAMADO | caso real | 20/12 | PROVA | fatia 2 apenas registrada, [nao verificado: novo caso real] (app/docs/BACKLOG.md:2391).
DIA-DA-BATIDA-JUIZ-UNICO | palavra de Ronald sobre TXT 12 | 26/12 | PALAVRA | medir novamente antes de gerar, cura após entrega declarada (app/docs/BACKLOG.md:1946).
DIETA-CODEX-1212-0055 | inteira_p1/r.rc | 12/12 | VENCIDA | pouso d3b518723 (app/docs/RELATO.md:9609).
DISJUNTOR-B3-TARDIO | ACORDA e V6-FURO-OUTPUT | 04/12 | ARQUIVO | bin/disjuntor.py, V6 fechada sem vez, DISJUNTOR congelada; rever destino (app/docs/BACKLOG.md:2483,2589).
E2-PAI-FECHADO-COM-DISPUTA-VIVA | lei E2 | 30/11 | LEI | quatro perguntas do dossiê e registro sem construir (app/docs/RELATO.md:13212; app/docs/BACKLOG.md:2388).

## 26/12 19:13 · sessao d19c4709589f · - · - · origem=Ronald (tmux)

44 entradas. VENCIDA 24 | ARQUIVO 1 | LEI 0 | PALAVRA 5 | OBRA 8 | PROVA 4 | SO-ORDEM 2.

EC141-JORNADA-42H-1012-1110 | construtor_txt12_l1 | 26/12 17:33 | VENCIDA | rc=0 às 19:07:11 (logs/EC141-JORNADA-42H-1012-1110/construtor_txt12_l1/r.rc:1); colher o cadastro conforme app/docs/BACKLOG.md:2044.

EMENDA-V3-1212-1845 | conferência | 12/12 18:42 | PROVA | Falta rc; excluível por substituição expressa (app/docs/BACKLOG.md:3397).

EMENDA-V3-1212-1850 | conferência | 12/12 18:45 | VENCIDA | logs/EMENDA-V3-1212-1850/confere/r.rc:1, rc=0; superada (app/docs/BACKLOG.md:3396).

EMENDA-V3-1212-1950 | conferência | 12/12 19:56 | VENCIDA | logs/EMENDA-V3-1212-1950/confere/r.rc:1, rc=0; superada (app/docs/BACKLOG.md:3394).

EMENDA-V3-1212-2015 | inteira_k1 | 13/12 13:26 | VENCIDA | logs/SELOS-DE-HOST-VERMELHOS-NO-MAIN/inteira_k1/r.rc:1, rc=0; pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3393).

ENTRADA-COM-APETITE | construtor_ea1 | 20/12 19:21 | VENCIDA | logs/ENTRADA-DE-OBRA-1112-1620/construtor_ea1/r.rc:1, rc=0 às 19:26:15.

ENTRADA-LOTE-2312 | lote 2 | 23/12 14:09 | VENCIDA | logs/ENTRADA-LOTE2-2312/r.rc:1, rc=0 às 14:29:33.

ENTRADA-LOTE2-2312 | resultado da leitura | 23/12 14:09 | VENCIDA | logs/ENTRADA-LOTE2-2312/r.rc:1, rc=0 às 14:29:33.

ESCADA-PELA-COTA-1312-1825 | LIMPEZA-3-ORIGEM | 18/12 23:32 | VENCIDA | Pouso f1be46164 em 24/12 (app/docs/BACKLOG.md:3029).

ESCOPO-POR-BASE | contrato_2612 | 26/12 19:06 | OBRA | Falta resultado do contrato de recorte dos leitores de escala, logs/ESCOPO-POR-BASE/contrato_2612/r.rc ausente (app/docs/BACKLOG.md:2946).

ESCREVER-CORTA-PAUTA-EM-SILENCIO | censo_1 | 17/12 14:26 | VENCIDA | logs/ESCREVER-CORTA-PAUTA-EM-SILENCIO/censo_1/r.rc:1, rc=0; fechada sem obra (app/docs/BACKLOG.md:1854).

ESMERIL-DA-FABRICA | inteira_reg6 | 26/12 18:57 | OBRA | Falta inteira do registro para certificar a árvore antes do pouso, logs/ESMERIL-DA-FABRICA/inteira_reg6/r.rc ausente (app/docs/BACKLOG.md:3025).

EXAME-NOTURNO-SEM-VEREDITO | HAIKU-OPERADOR-PERGUNTA | 26/12 04:56 | ARQUIVO | eval/harness.py e eval/juiz.py em comum; extensão da parte (f) (app/docs/RELATO.md:23773).

FANTASMAS-CRONICOS-1212-1312 | sonda | 12/12 13:15 | VENCIDA | logs/FANTASMAS-CRONICOS-1212-1312/sonda/r.rc:1, rc=0; tabela colhida (app/docs/RELATO.md:9536).

FERIADO-L097-HERANCA-D1 | DIFF na sombra | 06/12 14:47 | PROVA | Falta DIFF próprio da comp 10; herança afeta HE100 no motor (app/docs/BACKLOG.md:2375).

FILA-LIVRE | entrada_hj068 | 20/12 20:05 | VENCIDA | logs/FILA-LIVRE/entrada_hj068/r.rc:1, rc=0 às 20:05:07.

FIO-DUP | ! B3 | 04/12 00:00 | PALAVRA | Protegida pelo aval desta leitura; resposta e pouso be537f593 registrados (app/docs/RELATO.md:12135,13497).

FOLHA-GESTAO-ETAPA-2 | vez atrás da PILHA | 26/12 13:49 | SO-ORDEM | Deixar na vez, tela de consulta independente do escritor da batida (app/folha/views_gestao.py:55; app/ponto/registro_batida.py:276).

GESTAO-DE-CAMPO-PAGINA-UNICA | construtor_l2 | 26/12 19:06 | OBRA | rc=2 em logs/GESTAO-DE-CAMPO-PAGINA-UNICA/construtor_l2/r.rc:1; falta resultado válido do lote 2 (app/docs/BACKLOG.md:3063).

GRADE-FOLGA-GERADOR | lista do DP | 19/12 17:56 | PROVA | Fora da entrada, depende de nova evidência do defeito no gerador (app/docs/BACKLOG.md:1134; [nao verificado: retorno do DP]).

HAIKU-OPERADOR-PERGUNTA | construtor_v3b | 26/12 18:36 | OBRA | Falta resultado da cura e suas provas antes de juntar (app/docs/BACKLOG.md:3066; logs/HAIKU-OPERADOR-PERGUNTA/construtor_v3b/r.rc ausente).

HAIKU-OPERADOR | HAIKU-OPERADOR-PERGUNTA | 26/12 02:01 | OBRA | A etapa de perguntas implementa os leitores oficiais que compõem os olhos da obra maior (app/docs/CORTES.md:928,2106).

HOLERITE-SHARE-WEBVIEW | verif_c1 | 13/12 07:45 | VENCIDA | logs/HOLERITE-SHARE-WEBVIEW/verif_c1/r.rc:1, rc=0; pouso ffbefbfed (app/docs/BACKLOG.md:2009).

HOOK-STOP-9G-1012-1335 | vaga depois dos produtos | 13/12 05:26 | SO-ORDEM | Soltar pouso quando pronto, mantendo a fila; nenhum conflito específico provado (app/docs/BACKLOG.md:3021; [nao verificado: diffs pendentes]).

INSTRUMENTO-SO-COM-EFEITO | inteira_pouso3_p2 | 03/12 17:32 | VENCIDA | logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso3_p2/r.rc:1, rc=0 cert=0; pouso 0dc008ed3, x_2.

INTERVALO-ABAIXO-DO-MINIMO-1112-0912 | pouso_comboio7 | 13/12 09:47 | OBRA | logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/pouso_comboio7/r.rc:1, rc=3; falta recibo do comboio completo; pouso próprio 149a38f6d consta (app/docs/BACKLOG.md:3008).

INTERVALO-SEM-PREVISTO | E4B e SMOKE | 04/12 08:07 | VENCIDA | E4B dd003c450 e SMOKE 557110fab pousadas (app/docs/RELATO.md:6708,6830).

JUIZ-VE-AVAIS-1112-2245 | censo do disjuntor | 11/12 22:47 | VENCIDA | Censo rc=0 (app/docs/RELATO.md:8453); pouso 40e30c8b8, x_2.

JULGA-B3-INCREMENTAL | pouso SELO-LE-O-RELATO-ROTACIONADO | 06/12 20:02 | VENCIDA | Pouso próprio 6f2df8585 e efeito medido (app/docs/BACKLOG.md:2429).

JUSTIFICATIVA-ADMIN-FORA-DA-PORTA | pouso_j1 | 16/12 19:23 | VENCIDA | logs/JUSTIFICATIVA-ADMIN-FORA-DA-PORTA/pouso_j1/r.rc:1, rc=0, 076f44eb1.

JUSTIFICATIVA-PAGA-O-PERIODO | dossie_2312 | 23/12 14:48 | VENCIDA | logs/JUSTIFICATIVA-PAGA-O-PERIODO/dossie_2312/r.rc:1, rc=0; entrada concluída (app/docs/BACKLOG.md:2576).

LACO-SUITE-1112-0820 | pouso | 11/12 08:37 | VENCIDA | f02977b26 no ar (app/docs/BACKLOG.md:2998).

LEI-PELO-CODEX-1112-0120 | pouso | 11/12 08:37 | VENCIDA | 0844e7bab no ar (app/docs/RELATO.md:7889); a trava é o recibo, não uma decisão de lei.

LEIS-NA-VOLTA | ! B3-NAO-SEI-TRIAGEM | 04/12 13:21 | PALAVRA | Inteira verde, pouso sujeito ao B3 (app/docs/RELATO.md:23079,23111).

LIMPEZA-1-1212-0850 | inteira_k1 | 13/12 13:26 | VENCIDA | rc=0, pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3361).

LIMPEZA-2-ALARME-1212-0850 | inteira_k1 | 13/12 13:26 | VENCIDA | rc=0, pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3362).

LIMPEZA-3-DISCO-1212-0935 | censo | 12/12 09:33 | VENCIDA | logs/LIMPEZA-3-DISCO-1212-0935/censo/r.rc:1, rc=0; substituída (app/docs/BACKLOG.md:3402).

LIMPEZA-3-DISCO-1212-1318 | passada da retenção | 13/12 18:29 | PROVA | Falta comprovar baixa das 101 cópias após pouso e136489d6 (app/docs/BACKLOG.md:3401; [nao verificado: efeito da retenção]).

LISTA-DE-QUARENTENA | ordem | 30/11 00:51 | OBRA | Depende do juiz colab_em_quarentena que deve nascer na QUARENTENA-DO-COLAB (app/docs/BACKLOG.md:837,929).

LOST-UPDATE-AUSENCIA | ! Ronald B3 | 14/12 03:09 | PALAVRA | Protegida pelo aval desta leitura; Ronald respondeu e o pouso 1b3b1f618 consta (app/docs/RELATO.md:637,11702).

MAIN-ESCALA | resposta ao ! | 04/12 10:47 | PALAVRA | Protegida pelo aval desta leitura; resposta E4B-NAMEERROR corrigiu a premissa (app/docs/PROMPTS.md:3487).

MAPA-TRAVAS | corte de ordem | 20/12 18:31 | PALAVRA | Entrada concluída, as filhas dependem de corte para entrar na ordem (app/docs/BACKLOG.md:2234,2239).

MENOS-E-MAIS-1112-1615 | confere_pousam_ja | 11/12 17:36 | VENCIDA | logs/MENOS-E-MAIS-1112-1615/confere_pousam_ja/r.rc:1, rc=0; pouso 50a0afb51, x_2.

MOTOR-PASSA-O-TURNO-A-VOLTA | INTERVALO-PRE-ASSINALADO-CONTRATO | 20/12 03:52 | OBRA | INTERVALO pousada d45c06645 (app/docs/BACKLOG.md:2962); fatia da DIA, requer medida residual da volta do intervalo (app/docs/BACKLOG.md:959; app/escala/regua_defesa.py:454).

## 26/12 19:12 · sessao c646377c4d47 · - · - · origem=Ronald (tmux)

Conferidas as 12 portas de escala, todas ainda sem recorte por ator. A fatia está registrada expressamente em `app/docs/BACKLOG.md:2946` e ratificada em `app/docs/CORTES.md:2242`.

Há três condicionantes para o contrato:

- A conta de gestão ligada ao colaborador pelo campo não é reconhecida hoje como `supervisor_posto`. A UI de usuários não oferece esse perfil. `app/colaboradores/models.py:668-687`, `app/colaboradores/mixins.py:154-179,221-229`, `app/core/views_usuarios.py:35-59`.
- O juiz de pessoas usa posto cadastral, enquanto as telas mostram posto do vínculo de escala. O RED precisa cobrir a divergência entre eles. `app/colaboradores/mixins.py:258-260`, `app/escala/views.py:166-189`, `app/escala/views_plano_folgas.py:61-76`.
- `ver_escalas` também abre o Copiloto, cuja autorização atual permite ferramentas sem recorte individual. A obra própria está registrada. O isolamento dessa porta é condição adicional de entrega. `app/core/ia_acoes.py:11-15,34-37,63-69`, `app/core/views_ia.py:882-886`, `app/docs/BACKLOG.md:832`.

A lista detalhada das 12 portas e respectivos RED foi encaminhada ao agente principal. Contagem de escala para o censo ampliado, 15 entradas: as 12 portas, o contador semanal já em x2, Cadastro x Realidade HTML/PDF e a leitura de vínculo no Django admin. `app/escala/urls.py:8-39`, `app/escala/services/semana_do_posto.py:232-259`, `app/escala/views.py:746-772`, `app/escala/admin.py:30-44`.

## 26/12 19:12 · sessao 9d7589413db1 · - · - · origem=Ronald (tmux)

**15 leitores anteriores confirmados, 3 leitores novos comprovados e 2 leitores adicionais identificados, cuja data de nascimento é [nao verificado].** Referências e contagem por aplicação encaminhadas ao agente principal.

A autorização `ver_escalas` também abre o Copiloto por meio da união das ações permitidas. A proteção da primeira fatia precisa contemplar essa porta antes de qualquer concessão de acesso. `app/core/ia_acoes.py:34-37,65-69`; `app/core/views_ia.py:879-889,929-932`.

## 26/12 19:12 · sessao c51b615c447b · - · - · origem=Ronald (tmux)

Censo conferido e enviado ao agente principal. **34 leitores** agrupados por saída ao usuário, sendo 11 em core, 22 em colaboradores e 1 em ponto. Dos 17 do mapa anterior sob minha responsabilidade, todos permanecem. Data de nascimento dos leitores adicionais [nao verificado].

A Gestão de Campo acrescenta cinco leitores de postos, supervisores, candidatos e histórico, todos protegidos por `gerir_usuarios` (app/core/views_painel_campo.py:84-160; app/core/views_supervisao_campo.py:25-105).

A concessão futura de `ver_escalas` também exige considerar o Copiloto, cuja autorização atual aceita qualquer ação da união do mapa, incluindo aquela permissão (app/core/ia_acoes.py:34-37,63-69; app/core/views_ia.py:881-889). Nenhum arquivo foi alterado.

## 26/12 19:09 · sessao c107e27a98a6 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: seguir os quatro itens na vez definida | onde: CLAUDE.md:214 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

**DIVERGENCIA**

Nenhuma regra viva contrariada sem dispensa expressa. O texto tem autoridade de corte Ronald (CLAUDE.md:211-215).

**OBSERVACAO**

1. **(1) CAMPO:** a espera pela LISTA cai expressamente. A ordem anterior registrada em app/docs/CORTES.md:2213 e app/docs/BACKLOG.md:3063 fica emendada. Escopo, teto e portões de pouso permanecem exigíveis (CLAUDE.md:175-178).

2. **(1) LISTA:** continua esperando a GAVETA no ar ou encerrada. A sequência sigilo, Gaveta, EC141 está confirmada em app/docs/CORTES.md:2330. As três correções do QUATRO-RESPOSTAS continuam valendo (app/docs/CORTES.md:2165-2169).

3. **(1) PILHA:** continua depois da LISTA e da PAGINA-UNICA, antes da parte A da Folha. O BATIDA-RESPONDE-ANTES e o TARDE-TRES-ITENS são compatíveis com o novo corte. Nenhum outro aval conflitante identificado na cópia (app/docs/CORTES.md:2212-2214; app/docs/BACKLOG.md:826).

4. **(1) Arquivos comuns:** identificados `painel_campo.html` e `estrutura.py`. A LISTA consome `donos_dos_postos`, enquanto o CAMPO altera o escritor `por_postos_supervisor`. A junção da última obra sobre a primeira respeita a L-107 (app/colaboradores/services/estrutura.py:146-164; app/docs/CORTES.md:2133,2213; app/docs/LEIS.md:135). A PILHA também compartilha `estrutura.py` com o CAMPO (RELATO:24225, anexo).

5. **(2) ENTRADA-DE-OBRA:** a dispensa expressa do bloqueio pela pergunta (2) é escolha de produto do Ronald, com precedente na própria GESTAO-DE-CAMPO. As perguntas (1), (3), (4) e (5) continuam obrigatórias (app/docs/LEIS.md:631,669; CLAUDE.md:258-289). A ACORDA fatia 2 consta como pousada em 4f68724a8 (app/docs/BACKLOG.md:2434).

6. **(2) Contrato:** o código distingue supervisão por empresa de supervisor por posto. `get_colaboradores_visiveis` já utiliza o recorte de postos para `supervisor_posto`. O contrato precisa considerar essa diferença ao avaliar a necessidade do cadastro BASE e as permissões de escala (app/colaboradores/mixins.py:213-226,251-260,322-347; app/docs/BACKLOG.md:2946).

7. **(3) Fila e moratórias:** corrigir trava comprovadamente vencida e devolver a obra à sua posição respeita DEPENDENCIA-PUXA, a ordem do BACKLOG e TUDO-ANDA. Nenhuma ferramenta nova é autorizada. Eventual defeito deve ser registrado com referência à fatia TRAVA-VENCIDA-FONTE já existente (.claude/skills/fila-e-dossie/SKILL.md:25-36; app/docs/PROMPTS.md:3677; app/docs/BACKLOG.md:1543,3365; app/docs/LEIS.md:140).

8. **(3) `rc_sem_colher.py`:** há três causas possíveis para a omissão da ESCOPO-POR-BASE:
   - Pastas de obra sem atualização nas últimas 24 horas ficam fora do universo (bin/rc_sem_colher.py:155,238-243).
   - O leitor exige a chave literal `- travada por:`, e o reconhecimento de pouso exige o ID da obra (bin/rc_sem_colher.py:174,613-618,639-645).
   - A confirmação da dependência ainda consulta o BACKLOG, enquanto o fim da própria obra também consulta commits. É a duplicidade de fonte já registrada (bin/rc_sem_colher.py:431-456,663; app/docs/BACKLOG.md:1543).

9. **(4) e Proibido:** compatíveis. A leitura cabe ao Codex após os construtores indicados, respeitando a exclusividade da bateria de host, a janela do registro, o TXT da 12, as permissões e as paradas por lei ou `!` (app/docs/LEIS.md:673; app/docs/CORTES.md:2289-2292,2330; CLAUDE.md:193-207).

10. **Pronto:** os quatro PROXIMO fornecidos já refletem a nova ordem, inclusive a espera da ESCOPO-POR-BASE somente para leitura e contrato. A tabela operacional das travas e o contrato são entregas compatíveis, observando o teto de 25 linhas por seção de marco do RELATO (x_3_estado_de_hoje.txt:2,8,14,21-23; app/docs/LEIS.md:157).

**NAO VERIFICADO**

- Existência de terceiro arquivo compartilhado entre CAMPO e LISTA. Os diffs completos e os contratos dos lotes não foram fornecidos [nao verificado].
- Qual das condições do `rc_sem_colher.py` efetivamente impediu o alerta antes das 19:06. Falta o PROXIMO anterior e seus metadados [nao verificado].
- A contagem de 317/354 travas, os mapas completos, o término dos construtores das 18:05 e o estado atual da bateria de host [nao verificado].
- Registro do próprio aval SOLTA-O-QUE-SO-A-ORDEM-SEGURA-2612-1910 no commit da cópia [nao verificado]. [nao verificado]

## 26/12 19:09 · sessao 5de617f6d1c1 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code confere diff, RED e mutantes | onde: app/core/views_ia.py:28

**Os doze sítios corrigidos**

- `core/views_ia.py:92` → `core/views_ia.py:96`
- `core/views_ia.py:532` → `core/views_ia.py:532`
- `core/views_ia.py:909` → `core/views_ia.py:915`
- `core/views_ia.py:949` → `core/views_ia.py:996`
- `core/views_ia.py:1016` → `core/views_ia.py:1013`
- `relatorios/views.py:1549` → `relatorios/views.py:1554`
- `relatorios/views.py:1550` → `relatorios/views.py:1550`
- `ferias/test_a3_situacao_de_ferias.py:426` → `ferias/test_a3_situacao_de_ferias.py:424`
- `ferias/test_a3_situacao_de_ferias.py:496` → `ferias/test_a3_situacao_de_ferias.py:489`
- `ferias/test_a3_situacao_de_ferias.py:596` → `ferias/test_a3_situacao_de_ferias.py:593`
- `ferias/test_a3_situacao_de_ferias.py:972` → `ferias/test_a3_situacao_de_ferias.py:966`
- `ferias/test_a3_situacao_de_ferias.py:1003` → `ferias/test_a3_situacao_de_ferias.py:998`

**Ciclo de imports.** A inspeção estática transitiva alcançou 37 módulos locais, sem caminho de importação de topo até `relatorios.views`. A referência de retorno permanece dentro de `_ler_cadastro` (`app/core/ia_catalogo.py:448-449`). Inicialização efetiva do Django [nao verificado].

**Conferência.** Sintaxe aprovada em memória nos três arquivos. A comparação por AST confirmou os doze imports removidos, os demais preservados e os corpos equivalentes após a qualificação dos nomes. Nenhuma asserção mudou.

**RED e mutante.** O RED existente consta no anexo x_1. Para cada sítio, o mutante consiste em restaurar individualmente o import tardio original e suas referências. O motivo esperado da reprovação é o símbolo ou módulo ausente no commit em produção (`bin/tests/test_import_tardio_contra_o_ar.sh:1-22`). Execução do mutante e suite [nao verificado].

LEI-AKITA: origem=app/core/ia_catalogo.py:15-32, testemunha=app/docs/LEIS.md:60, RED=bin/tests/test_import_tardio_contra_o_ar.sh:1-22, quem-mais-le=app/core/urls.py:15-16 e app/core/context_processors_ia.py:10, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:08 · sessao ff7521adfa0b · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | proximo: Code conferir diff, RED, mutantes e suite | onde: app/chamados/tests/test_e4b_c6_memoria.py:159

- `test_RED_fio_entra_no_runtime_pela_acao_real` — dublê do universo do titular corrigido, asserções anteriores preservadas e envio único pelos dois canais exigido. `app/chamados/tests/test_e4b_c6_memoria.py:159-177`

Mutantes a conferir:

- Remover o dublê deve reproduzir o erro informado no anexo x_4.
- Suprimir qualquer um dos avisos deve reprovar a respectiva asserção. `app/chamados/tests/test_e4b_c6_memoria.py:176-177`

Somente o arquivo autorizado mudou. Sintaxe e `git diff --check` conferidos. Execução do teste, mutantes e suite [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/tests/test_e4b_c6_memoria.py:165, testemunha=app/chamados/services/janela_colab.py:49, RED=app/chamados/tests/test_e4b_c6_memoria.py:159, quem-mais-le=app/chamados/services/fio.py:1096, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:07 · sessao 8326653aef55 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suíte | onde: app/core/regua_cct.py:299

Construção do lote 1 concluída, com 26 novos testes escritos. Conferência estática dos 11 arquivos Python realizada por AST. Execução dos testes e certificação [nao verificado]. [nao verificado]

## Decisões e alterações em relação ao x_3

- Três vigências gerais semeadas reversivelmente, com 44h/1, 42h/2 e 40h/2. `app/core/migrations/0018_carga_semanal.py:13`
- Repousos obrigatórios na linha geral e nulos na particular, protegidos pela porta e pelo banco. `app/core/models.py:225`, `app/core/services/carga_semanal.py:78`
- Autoridade única de consulta singular e em lote, com minutos e fonte pelo posto e folgas pela vigência geral. `app/core/regua_cct.py:299`, `app/core/regua_cct.py:339`
- Posto resolvido pelo vínculo do dia solicitado. Lacunas devolvem valores vazios. `app/core/regua_cct.py:329`, `app/core/regua_cct.py:375`
- Porta do x_3 preservada, com autorização, serialização, idempotência e trilha estrita na mesma transação. `app/core/services/carga_semanal.py:24`, `app/core/services/carga_semanal.py:53`, `app/core/services/carga_semanal.py:64`
- Formulário condiciona o campo de folgas à regra geral. Lista e correção apresentam a carga em horas, com o aviso explícito sobre a folha. `app/templates/core/config/carga_semanal_form.html:46`, `app/templates/core/config/carga_semanal.html:25`, `app/core/configuracao_efeito.py:262`
- Rotas e acesso pelo hub reancorados sobre a configuração atual. `app/core/urls.py:73`, `app/templates/core/config/hub.html:46`
- Fábrica do motor preservada. A comparação estática com a base encontrou somente a inclusão de `incluir_carga=False` na chamada à régua. `app/core/regua_cct.py:510`

## Defeitos a plantar

Os números abaixo referenciam `app/core/tests/test_carga_semanal.py`. A morte dos mutantes permanece [nao verificado].

| Defeito a plantar | Teste que deve pegar | [nao verificado]
|---|---|
| Tornar o fim exclusivo | `test_fim_inclusivo_nas_duas_fases_fechadas`, linha 80 |
| Tornar o início exclusivo | `test_inicio_inclusivo_nas_duas_viradas`, linha 84 |
| Consultar a lotação atual | `test_posto_do_dia_vence_lotacao_atual_e_ausencia_de_vinculo`, linha 88 |
| Usar os repousos particulares | `test_posto_altera_so_minutos_e_fonte_em_todas_as_fases`, linha 97 |
| Usar a fonte geral quando o posto fornece os minutos | Mesmo teste, linha 97 | [nao verificado]
| Preencher a lacuna com carga padrão | `test_lacuna_explicita_e_posto_sem_geral`, linha 105 |
| Consultar individualmente cada par do lote | `test_lote_uma_consulta_e_mesma_resposta_singular_sem_cache`, linha 113 |
| Conservar resultado após gravação | Mesmo teste, linha 113 | [nao verificado]
| Acrescentar uma segunda consulta à régua | `test_regua_consulta_carga_uma_vez`, linha 132 |
| Omitir carga em algum regime | `test_geral_independe_do_regime_inclusive_cct_aplicada`, linha 143 |
| Alterar parâmetros convencionais | `test_controle_da_regua_anterior_e_da_impressao_do_motor`, linha 163 |
| Consultar ou injetar carga na fábrica | `test_parametros_do_motor_iguais_sem_cadastro_com_geral_e_com_posto`, linha 179 |
| Retirar a recusa de sobreposição da porta | `test_porta_recusa_sobreposicao_inclusive_no_fim_geral_e_posto`, linha 211 |
| Retirar cada restrição de sobreposição do banco | `test_postgres_recusa_sobreposicao_fora_da_porta`, linha 221 |
| Permitir repousos no posto ou omiti-los no geral, na porta ou no banco | `test_porta_e_banco_exigem_repousos_so_na_linha_geral`, linha 234 |
| Recusar períodos consecutivos | `test_aceita_periodos_em_dias_consecutivos`, linha 246 |
| Permitir período invertido na porta ou no banco | `test_recusa_periodo_invertido_na_porta_e_no_banco`, linha 251 |
| Dispensar motivo, fonte ou autor | `test_recusa_motivo_fonte_ou_usuario_ausentes`, linha 261 |
| Retirar a idempotência da criação | `test_repetir_criacao_grava_uma_linha_e_uma_trilha`, linha 277 |
| Estender vigência ou retirar a trilha do encerramento | `test_encerrar_preserva_historia_e_a_correcao_tem_antes_e_depois`, linha 288 |
| Omitir a trilha da desativação | `test_desativar_com_antes_depois_autor_motivo_e_reenvio`, linha 306 |
| Retirar `estrito=True` ou a transação | `test_falha_de_auditoria_desfaz_criacao_e_correcoes`, linha 318 |
| Dispensar `gerir_usuarios` na tela ou na porta | `test_supervisao_sem_permissao_nao_grava_pelo_post_nem_pela_porta`, linha 339 |
| Exigir folgas particulares ou omitir o aviso da folha | `test_dp_grava_posto_pela_tela_e_reexibe_recusas`, linha 354 |
| Impedir o cadastro geral pelo DP | `test_dp_pode_preencher_lacuna_geral_com_as_folgas_pela_tela`, linha 378 |
| Permitir alteração da carga pela tela de encerramento | `test_tela_de_correcao_so_altera_a_vigencia`, linha 387 |
| Retirar a idempotência ou a reversão da semente | `test_semente_reexecutavel_e_reversao_restrita_as_fases`, linha 397 |
| Omitir a semeadura na migration | `test_migration_de_esquema_vai_volta_e_vai_de_novo`, linha 416 |

## Consultas adicionais

Contagem estática pelo caminho do código.

| Caminho | Consultas adicionais |
|---|---:|
| `regua_para` com carga, `app/core/regua_cct.py:389` | +1 por chamada |
| `cargas_nas_datas`, `app/core/regua_cct.py:315` | 1 por lote não vazio |
| `get_motor_cct`, `app/core/regua_cct.py:510` | 0 |
| Fechamento, espelho, alimentação, esmeril e juízes pela fábrica | 0 |
| Leitor direto de `app/folha/export.py:380` | +1 por chamada |

Optei pelo seletor `incluir_carga=False` na fábrica para preservar o orçamento dos caminhos de apuração. Tetos efetivos de desempenho [nao verificado].

## Censo do contrato

Contagem por AST da declaração real: **39 → 45 CONSUMIDO; 64 → 72 declarações**.

- Consumidos: `inicio`, `fim`, `posto`, `minutos_semana`, `repousos_semana`, `ativo`.
- Cadastro: `fonte`, `motivo`.

`app/core/configuracao_efeito.py:238`, `app/core/tests/test_contract_configuracao_nao_mente.py:253`

## Testes anteriores alterados [nao verificado]

- `test_sem_sindicato_devolve_legal` — `app/core/tests/test_regua_para.py:32`
- `test_date_continua_passando` — `app/core/tests/test_regua_valida_tipo.py:63`
- `test_o_numero_do_E0_esta_de_pe` — `app/core/tests/test_contract_configuracao_nao_mente.py:230`

Os dois primeiros incorporam os três campos publicados pela régua. O terceiro incorpora o censo efetivo. [nao verificado]

**Pendente da sessão:** regeneração do MAPA, execução do RED, mutantes, migration, suíte, prova de sombra 12/01 e APROVA-DIFF. Resultados [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/services/carga_semanal.py:64, testemunha=app/core/regua_cct.py:299, RED=app/core/tests/test_carga_semanal.py:80, quem-mais-le=app/core/regua_cct.py:510 e app/folha/export.py:380, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:05 · sessao 1ac633a918af · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, suite e opus final | onde: app/templates/core/_drawer_generico.html:12

### Quatro curas

- **(i) HE:** lote transporta `data:minutos`, confere a fotografia sob a trava e nomeia as recusas. `app/chamados/services/resolver_he.py:82,120`
- **(ii) Fim da página:** conta as linhas presentes, considera ambos os marcadores e recalcula após a atualização coletiva. `app/templates/chamados/partials/_js_resolver.html:170`
- **(iv) Resposta atrasada:** abertura aposentada descarta conteúdo, erro, callbacks, eventos e mantém a promessa pendente. `app/templates/core/_drawer_generico.html:12,88`
- **(v) Resposta perdida:** memória por chamado e ato, com confirmação de reenvio pelo `hxConfirm`. `app/templates/chamados/partials/_js_resolver.html:373,398`

### Defeitos a plantar

| Mutante | RED correspondente |
|---|---|
| Enviar somente datas no lote de HE | `app/core/tests/test_smoke_resolver_portas.py:195` |
| Suprimir a conferência dos minutos | `app/chamados/tests/test_resolver_atos.py:498,510` |
| Aceitar minutos ausentes ou ilegíveis | `app/chamados/tests/test_resolver_atos.py:522` |
| Ignorar linhas, marcadores ou retorno ao começo | `app/core/tests/test_smoke_resolver_portas.py:453` |
| Suprimir o recálculo após a folga coletiva | `app/core/tests/test_smoke_resolver_portas.py:500` |
| Suprimir a aposentadoria ao fechar ou trocar de gaveta | `app/core/tests/test_smoke_drawer_resposta_atrasada.py:145,156,163` |
| Entregar erro ou resolver a promessa aposentada | `app/core/tests/test_smoke_resolver_portas.py:812` |
| Suprimir memória, confirmação, cancelamento ou liberação após resposta verdadeira | `app/core/tests/test_smoke_resolver_portas.py:746,752,758` |
| Compartilhar a incerteza entre casos ou atos | `app/core/tests/test_smoke_resolver_portas.py:764` |

### Testes existentes ajustados [nao verificado]

- `app/chamados/tests/test_resolver_atos.py:436` — `test_lote_antigo_preserva_autorizacao_de_outro_admin`.
- `app/chamados/tests/test_resolver_atos.py:574` — `test_lote_nomeia_entrada_invalida_e_dia_fora_do_periodo`.
- `app/chamados/tests/test_resolver_decide.py:640` — `test_ciencia_nos_dias_mostrados_diz_qual_nao_entrou`.
- `app/chamados/tests/test_resolver_decide.py:1236` — `test_o_ato_diz_se_fica_no_mesmo_caso`.
- `app/core/tests/test_smoke_resolver.py:346,400,420` — expectativas do fim da página.

### Censo da gaveta

- Reaberturas intencionais pelo Raio-X, seleção de dia, casos da Resolver e avanço automático. `app/templates/chamados/partials/_raiox_lente.html:5`, `app/templates/core/partials/_painel_campo_dia.html:6`, `app/templates/chamados/partials/_resolver_pessoa.html:27`, `app/templates/chamados/partials/_js_resolver.html:118`.
- Central fecha a gaveta para abrir o painel do fio. `app/templates/chamados/painel_gestao.html:658,526`.
- `abrirPainelColab` consome a promessa para reabrir o calendário. `app/templates/core/_drawer_generico.html:129`.

Escritores externos ao componente, preservados:

- `app/templates/chamados/partials/_busca_arquivados.html:70`
- `app/templates/chamados/partials/_meus_arquivados.html:50`
- `app/static/js/geo-colab-map.js:38`
- `app/templates/chamados/fio_colaborador.html:318`
- `app/templates/chamados/painel_gestao.html:619`
- `app/templates/colaboradores/partials/_gaveta_posto_script.html:143,180,231`
- `app/templates/holerite/_lote_drawer.html:19`
- `app/templates/ponto/partials/_troca_de_plantao.html:46`

### Verificação pendente

AST dos oito arquivos Python editados conferido. Node indisponível no ambiente. Chromium, RED-CERTO, mutantes e suíte **[nao verificado]**. [nao verificado]

A Central e a lista de colaboradores declaram `base.html` literalmente. O teste troca exclusivamente o template-pai durante a prova da casca app. `app/core/tests/test_smoke_drawer_resposta_atrasada.py:118`.

O registro posterior da trava de Cobrar permanece para a sessão, em `app/docs/BACKLOG.md:3050`, fora dos arquivos autorizados nesta volta.

LEI-AKITA: origem=app/templates/core/_drawer_generico.html:12 e app/chamados/services/resolver_he.py:82, testemunha=app/ponto/portas/he.py:254 e app/templates/chamados/resolver.html:37, RED=app/core/tests/test_smoke_drawer_resposta_atrasada.py:145 e app/core/tests/test_smoke_resolver_portas.py:195, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth.

## 26/12 18:53 · sessao b9a1a49c17df · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 10 | proximo: corrigir item (3); demais itens seguem | onde: app/core/tests/test_contract_direcao_a16.py:112
ITENS: 1 verde | 2 verde | 3 vermelho | 4 verde | 5 verde [nao verificado]

## DIVERGENCIA

**D1 — Item (3).** O aval manda subir o import ao topo e ressalva somente ciclo de import (`x_1_aval.txt:7`). O contrato HX-DIRECAO-A16 estabelece: `chamados -> ponto no TOPO: PROIBIDO` e `ponto -> chamados no TOPO: so de modulos da lista INERTE` (`app/core/tests/test_contract_direcao_a16.py:22-29,112-135`). A restrição vale mesmo sem ciclo.
Correção necessária: ressalvar também os contratos estruturais vigentes e encaminhar seu encaixe pela PARADA 5 (`.claude/skills/paradas-e-avais/SKILL.md:40-46`).

## OBSERVACAO

1. **Item (1) — Lancador.** A chamada reutiliza o checador existente, preservando a fonte única e a volta do meio. O precedente de alteração de lançadores em `logs/` como conduta consta em `app/docs/CORTES.md:1462`. Nenhuma proibição aplicável foi encontrada (`CLAUDE.md:29-30,150-154`).

2. **Item (1) — Contrato e VM.** A nova regra de pista deve ter o contrato de cinco linhas no RELATO antes da implantação (`.claude/skills/fila-e-dossie/SKILL.md:36`). Preservar a exclusividade da bateria e a coordenação existente em `x_4_conduta_da_vm_nos_lancadores.txt:24-43`.

3. **Item (2) — Retornos reais do checador:**
   - Commit inexistente ou cópia sem repositório Git: cada `git show` falha e retorna `None`. Saem `IMPORT_TARDIO no_ar=... acusados=N`, `IMPORT_TARDIO FALHOU -- 500 agendado...` e acusações `o MODULO ... nao existe no que esta no ar`. **rc 1**, potencialmente com muitos acusados (`bin/import_tardio_contra_o_ar.py:141-147,176-184,204-216`).
   - Executável `git` ausente: `FileNotFoundError` não tratado, traceback, rc 1 sem veredito (`bin/import_tardio_contra_o_ar.py:144,222`).
   - `COMMIT_NO_AR` ausente ou vazio: tenta o stamp. Sem ambos, imprime `IMPORT_TARDIO FALHOU: nao sei qual commit esta no ar ...` e retorna **rc 2** (`bin/import_tardio_contra_o_ar.py:45-55,150-156`).

4. **Item (2) — Distinção sem alterar o checador.** Validar previamente a existência de Git, a raiz da cópia com `git rev-parse --show-toplevel` e o commit com `git rev-parse --verify --end-of-options "$COMMIT_NO_AR^{commit}"`. Há precedente dessas validações em `bin/suite_impacto.py:188-204`. O rc isolado é insuficiente.

5. **Item (2) — Interseção.** Sim, perde antecipadamente o caso em que o ar atual contém X, a obra de baixo remove X e a empilhada ainda importa X tardiamente. Somente a segunda rodada acusa. A bateria após o pouso da primeira continua sendo o portão que captura esse caso (`bin/import_tardio_contra_o_ar.py:196-202`, `x_1_aval.txt:6`).

6. **Item (2) — Mudança do ar.** O checador fixa o commit no início. A prova pode envelhecer antes da bateria. Passar `COMMIT_NO_AR` somente à chamada individual, pois o selo posterior lê o stamp vivo montado na candidata e a jaula não elimina essa variável do ambiente (`bin/import_tardio_contra_o_ar.py:45-55,150`, `bin/suite_impacto_host.sh:235-237,358`).

7. **Item (3) — Teto.** O vermelho de construção anterior à primeira verificação pode ser corrigido fora da contagem de voltas (`CLAUDE.md:150-154,277-282`, `x_3_relato_de_26_12.txt:1`). Limites específicos de correções continuam exigíveis. Há exemplo de até duas correções em `app/docs/CORTES.md:2148` e de vermelho de regra da casa sem gastar volta em `app/docs/CORTES.md:2193`. A resposta de 25/12 confere com `app/docs/PROMPTS.md:4404`.

8. **Item (4).** Compatível com a conduta de medir pela ferramenta real e registrar a prova, sem interromper a bateria em curso (`CLAUDE.md:29-30`, `x_1_aval.txt:8,10`).

9. **Item (5) — Outra regra e selos.** A skill também fixa o conteúdo da volta (`.claude/skills/suite-e-pistas/SKILL.md:20-24`) e deve ser alinhada no futuro pouso, conforme `CLAUDE.md:363-366`. O escopo da bateria é cobrado por `bin/tests/test_suite_impacto.py:791-825,920-924`. O teste de selo avulso trata chamadas a `bin/tests/`, permitindo a distinção do Python direto (`bin/tests/test_suite_impacto.py:685-688`). Preservar também o contrato de rc (`bin/tests/test_volta_intermediaria_rc.sh:117-132,164-171`).

10. **Proibido e Pronto — Verdes.** Mantêm L-005, L-107, bateria integral e caso de origem (`app/docs/LEIS.md:63,135`, `bin/suite_impacto_host.sh:20-76`, `CLAUDE.md:46-49`). O futuro encaixe deve acompanhar pouso de instrumento, conforme L-105 (`app/docs/LEIS.md:133`).

## NAO VERIFICADO

- Execução efetiva nos commits 454c6073a e 40d837635, medição de um minuto e número atual de commits pendentes [nao verificado].
- Estado atual da VM, do deploy.stamp e dos lançadores externos além do anexo fornecido [nao verificado]. [nao verificado]
- Caminho exato do teste de férias entre os 12 acusados. O checador exclui diretórios `tests/`, mas pode alcançar testes fora deles (`bin/import_tardio_contra_o_ar.py:160-167`).
- Registro deste novo aval no CORTES, BACKLOG e RELATO [nao verificado].

_7221 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
