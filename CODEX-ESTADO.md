# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 07:15** · publicado em **29/12/2026 07:17** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 07:15 · sessao 6ec90b04cafb · ESMERIL-V2 · leitura · origem=Code

RESUMO: verde | bibliotecas 11 | passos 6 | teto 180 linhas de produto e 220 de teste, 6 voltas | urgente: certifi, DRF, pdfminer, pypdf, urllib3, PyJWT | proximo: passo 1 | onde: app/requirements.txt:13
RECOMENDACAO: aprovar as trocas em seis fatias, mantendo o login, a leitura de holerites e o recebimento de avisos funcionando para quem usa o sistema. (x_1–x_4)

**AVISO — ESMERIL-V2, contrato do item 2**

Conferência do aval verde para leitura. O anexo x_1 complementa o corte registrado em `app/docs/CORTES.md:3662`. Construção aguarda novo aval. Nenhuma alteração ou teste executado.

## 1. Biblioteca por biblioteca

| Biblioteca | Hoje → alvo | Motivo e possível quebra | Teste da casa | [nao verificado]
|---|---|---|---|
| Django core | 5.2.14 → **5.2.20** | Corrige as falhas da série. A 6.1.4 representa salto maior, sem notas fornecidas. Mudanças em lookups espaciais, `range` e cabeçalhos. Nenhuma quebra nominal localizada. (x_2/x_3; `app/core/busca.py:139-146`) | `app/core/tests/test_busca_pessoa_por_palavras.py:30-58`; `app/tenants/test_isolamento.py:28-63` |
| Django mensageria | 5.1.15 → **5.2.20** | Alinha os dois serviços na série corrigida e elimina `5.1.*`. Incompatibilidades específicas de 5.1 para 5.2 [nao verificado]. (`mensageria/requirements.txt:1`; x_2/x_4) | `mensageria/nucleo/tests/test_api_perguntar.py:39-91` |
| DRF | 3.17.1 → **3.18.3** | A mais nova corrige também a regressão de `order_by_precedence` da 3.18.2. Limites de JSON e formulário podem rejeitar corpos antes tolerados. Mudança de erros `many=True` para dicionário sem consumidor localizado. (x_3; `app/api/corpo_recebido.py:45-77`) | `app/api/tests/test_login_campos.py:34-58`; `app/api/tests/test_corpo_chegou_inteiro.py:69-86` |
| PyJWT | 2.14.0 → **2.15.1** | A mais nova corrige recursão, tipos de claims e padding. As exceções alteradas já são capturadas. Nenhuma quebra identificada em tokens válidos. (x_3; `app/api/credencial.py:228-240`) | `app/api/tests/test_401_diz_qual.py:39-86`; `app/api/tests/test_api_login.py:221-255` |
| urllib3 | 2.7.0 → **2.8.1** | A 2.8.1 acrescenta três correções altas à 2.8.0. Respostas HTTP malformadas passam a ser tratadas mais estritamente. Configuração de proxy que dependesse do comportamento antigo pode falhar. (x_3; `app/chamados/glpi_client.py:61-114`) | `app/chamados/tests/test_glpi_offline.py:43-129` |
| certifi | 2026.7.22 → **2026.11.20** | A mais nova supera a correção mínima 2026.10.18. Certificados retirados podem interromper conexões. Notas específicas ausentes de x_3. Cadeias utilizadas [nao verificado]. (x_2/x_4) | `mensageria/nucleo/tests/test_whatsapp_driver.py:31-38`; `app/chamados/tests/test_push_fcm.py:198-217` |
| pypdf | 6.14.2 → **7.4.2** | Inclui limites de memória adicionais posteriores à 7.2.0. Remoções de APIs depreciadas sem uso identificado. Pode alterar leitura, clonagem e serialização de páginas. (x_3; `app/holerite/motor.py:47-53,94-98`) | `app/holerite/tests/test_selo_c1_parser_vivo.py:70-108`; `app/holerite/tests/test_selo_carona_comunicado.py:69-86` |
| pdfminer.six | 20250506 → **20260107** | Corrige execução de código e desserialização insegura. Novos CMaps e tratamento de erros podem mudar o texto extraído e, consequentemente, o casamento de holerites. (x_3/x_4; `app/holerite/motor.py:98-114`) | `app/holerite/tests/test_selo_c1_parser_vivo.py:70-95` |
| pdfplumber | 0.11.7 → **0.11.11** | Necessário para levar o pdfminer corrigido. Mudanças na extração e nas exceções podem alterar o resultado dos parsers. (x_2/x_3; `app/holerite/motor.py:139-154`) | `app/holerite/tests/test_selo_c1_parser_vivo.py:70-108` |
| Pillow | 11.0.0 → **13.0.0** | Necessária para corrigir as críticas e acompanhar pdfplumber. Remoções de ImageCms, ImageMath e conversões antigas sem consumidor direto localizado. (x_3/x_4; `app/holerite/comprovante.py:82-95`) | `app/holerite/tests/test_selo_comprovante.py:96-105`; `app/holerite/tests/test_selo_verbos.py:201-211` |
| pypdfium2 | 5.13.0 → **5.15.2** | Dependência obrigatória do pdfplumber novo. Versão mínima exigida, sem notas próprias fornecidas. (x_2/x_3) | Mesmo teste real do parser. Cobertura específica da renderização [nao verificado]. | [nao verificado]

## 2. As amarras

- **pdfplumber 0.11.11 + pdfminer 20260107 + Pillow 13.0.0 + pypdfium2 5.15.2** precisam subir juntos. (x_2/x_3)
- SimpleJWT 5.5.1 aceita os alvos Django, DRF e PyJWT pelos mínimos declarados. (`app/requirements.txt:13-15`; x_2)
- django-tenants 4.1.3 aceita Django 5.2 até abaixo de 6.2. As exigências completas da instalada 3.9.0 [nao verificado]. (`app/requirements.txt:16`; x_2)
- ReportLab 5.2.0 exige Pillow 13. A compatibilidade das versões instaladas de ReportLab e qrcode com Pillow 13 deve passar pelo resolvedor e pelos testes de PDF e QR. (`app/requirements.txt:27-28`; x_2)
- Firebase-admin 7.8.0 exige PyJWT ≥2.15.1, cryptography ≥50.0.2, httpx 0.28.1 e novas bibliotecas Google. Preservar 7.4.0 nesta obra. (x_2)
- Requests aceita urllib3 abaixo de 3 na versão mais nova consultada. Os requisitos completos da versão instalada [nao verificado]. (x_2)

## 3. Ordem e fatias propostas

| Passo | Rebuild | Motivo |
|---|---|---|
| 1 | Core, certifi + urllib3 + PyJWT | Corrige confiança TLS, respostas HTTP e leitura de tokens, com alterações pequenas. (x_3/x_4) |
| 2 | Mensageria, certifi | Fecha a mesma crítica no segundo contêiner, isolando o risco TLS. (x_4) |
| 3 | Core, Django + DRF | Protege a entrada pública e permite provar conjuntamente o framework e os parsers. (`app/api/views.py:215-225`; x_3) |
| 4 | Core, bloco obrigatório PDF/Pillow | Corrige execução de código na extração de PDFs externos. (x_2/x_4) |
| 5 | Core, pypdf | Rebuild próprio pelo salto de versão e pela necessidade de atribuir diferenças de leitura e clonagem. (x_3) |
| 6 | Mensageria, Django | Rebuild próprio pelo salto de série e pelas migrações executadas no boot. (`docker-compose.mensageria.yml:24`) |

## 4. O que realmente nos alcança

**Urgente**

- **Certifi CVE-2026-144304, crítica.** Saídas HTTPS para WhatsApp, IA e FCM. Cadeia emSign efetivamente utilizada [nao verificado]. (`mensageria/nucleo/whatsapp.py:55-61`; `mensageria/nucleo/ia.py:79-91`; `app/chamados/fcm_utils.py:88`; x_4)
- **DRF 114136 e 114138.** Login público → negociação de Accept e parser de `request.data`. O caminho existe antes da autenticação. (`app/api/views.py:215-225`; `app/api/login_helpers.py:108-118`; x_4)
- **PyJWT 101918.** Bearer externo → decode sem assinatura em dois sítios. Ambos capturam exceções. Indisponibilidade efetiva [nao verificado]. (`app/api/credencial.py:228-240`; `app/core/middleware.py:187-199`; x_4)
- **urllib3 97689, 141413 e 141414.** Resposta externa do GLPI → requests → leitura JSON/texto. Gatilho interno de streaming [nao verificado]. (`app/chamados/glpi_client.py:61-114`; x_3/x_4)
- **pdfminer 64512 e 70559.** PDF entregue pelo DP → job → pdfplumber → pdfminer. O parser recebe o arquivo externo. Exploração efetiva e acesso a CMap local [nao verificado]. (`app/holerite/views.py:1719-1736`; `app/holerite/motor.py:87-98`; x_4)
- **pypdf 102994–102997, 115572/580/585, 119203–119205, 119207–119209 e 150312.** Mesmo PDF chega à leitura de objetos, fontes, páginas, referências e clonagem. Percurso interno individual [nao verificado]. (`app/holerite/motor.py:47-53,94-98,139-143`; x_4)
- **Django 84429**, moderada, também chega pelos cabeçalhos do login público. (`app/api/views_core.py:195-205`; x_3)

**Demais altas e críticas**

- **Django 132092.** A injeção exige `%` em alias ou transformação de chave, associado a `range` irregular ou `in` bilateral. Na busca, `%` é valor de `contains`, com alias fixo. Nenhum caminho vulnerável localizado. (`app/core/busca.py:139-146`; x_3)
- **Django 15307/124827.** Os usos exigem campos espaciais ou `RasterField`. Os dois serviços usam PostgreSQL comum, sem GeoDjango nos apps configurados. (`app/config/settings/saas.py:22-54,83-94`; `mensageria/config/settings.py:6-10,30-36`)
- **DRF 114137.** A falha de exclusão exige `TokenProxy`. A autenticação da casa usa JWT. (`app/config/settings/base.py:29-51`; x_3)
- **urllib3 97687/141412.** Exigem proxy HTTPS ou redirecionamento de baixo nível. Configuração real [nao verificado]. Endpoint Web Push é fornecido pelo colaborador, mas seu transporte transitivo [nao verificado]. (`app/ponto/views.py:1982-2006`; `app/chamados/push_utils.py:40-47`)
- **pypdf 102993/103000/119206, 102998 e 102999.** APIs de rótulos de página, geração de aparências e anexos embutidos sem chamada direta localizada. Efeito indireto pela clonagem [nao verificado]. (`app/holerite/motor.py:47-53`; x_4)
- **Pillow, decodificadores:** 112398/403/404/897, 96637/39/43/44, 112390/399/400/892, 25990, 42311, 40192, 54058, 59204 e OpenJPEG. As fotos recebidas são guardadas como arquivos; caminho até decodificação vulnerável [nao verificado]. (`app/core/views.py:1060-1074`; `app/ponto/registro_batida.py:460-476`; x_3/x_4)
- **Pillow, encoders:** 112393/896/902, 128067 e 96778 requerem gravação TIFF/JPEG com condições específicas. O QR da casa é PNG gerado localmente. (`app/holerite/comprovante.py:82-95`; x_3/x_4)
- **Pillow, PDF:** 112406/894/895, 96640 e 59200 exigem o parser/escritor PDF da Pillow. Holerites usam pypdf e pdfplumber. (`app/holerite/motor.py:87-98`; x_3/x_4)
- **Pillow, APIs especializadas:** 112392/397/402/893/900, 59197/99, 59205, 54059/60, 55379/80 e 96642. Nenhum uso direto identificado dos filtros, fontes externas, transforms, Ghostscript ou TarIO afetados. Uso transitivo [nao verificado]. (x_3/x_4)
- **cryptography 69247.** Exige decifração PKCS#7 EnvelopedData. A casa usa Fernet, HKDF e assinaturas RSA/EC. Caminho vulnerável transitivo [nao verificado]. Fora das seis fatias. (`app/core/crypto_fields.py:5-27`; `app/api/views.py:180-182`; x_4)
- **aiohttp, msgpack 114613, pyasn1 119194–119197 e sqlparse 54284/59893/71491.** Alcance dos decodificadores vulneráveis por dependência transitiva [nao verificado]. Os 11 avisos altos do aiohttp não vêm detalhados. Permanecem registrados. (x_4)
- A Pillow ainda tem CVE-2026-137940 sem correção indicada. (x_4)

## 5. Como se prova

- Cada fatia exige `pip check`, inventário de versões e suite inteira com a **imagem candidata**, antes da troca. A suite da casa certifica ID, camadas e árvore executada. (`bin/suite.sh:876-895`; `bin/pista_certifica.sh:48-49`)
- Core: `bin/suite.sh --dir <copia> --motivo "pouso ESMERIL-V2"` e control-plane separado com `manage.py test tenants`. (`.claude/skills/suite-e-pistas/SKILL.md:12-26`; `bin/pre-push.sh:198-199`)
- Mensageria: `python manage.py test nucleo` em contêiner irmão com banco isolado, mais prova das rotas compartilhadas. (`mensageria/config/settings.py:30-36,53`; `bin/regua_rotas_mensageria.sh:21-45`)
- Passos 1–3: entrada pelo aplicativo com access e refresh emitidos pela imagem anterior, sem trocar chaves. Validar também token torto, expirado e senha alterada. Adicionar casos de Accept excessivo, charset indevido, JSON acima do limite e JWT aninhado. (`app/api/tests/test_401_diz_qual.py:39-86`; x_3)
- Passos 4–5: mesmo holerite verdadeiro nas duas imagens, localmente, na sombra. Comparar páginas, identificadores, CNPJ, pareamento, tipos, contagem e páginas anexadas usando `dry_run=True`. Nenhum dado pessoal sai da máquina. (`app/holerite/motor.py:312-329,390-395`; x_1)
- Passos 1, 2 e 6: aviso sintético para destinatário de teste, com confirmação de entrega e verificação real do TLS. Os testes existentes simulam o transporte. (`app/chamados/tests/test_push_fcm.py:106-129`; `mensageria/nucleo/runner.py:42-54`)
- A suite pode passar sem o PDF real de bancada, sem rede externa e sem reproduzir os arquivos hostis ou os tokens antigos. Essas são provas adicionais obrigatórias do contrato. (`app/holerite/tests/test_selo_c1_parser_vivo.py:83-95`; `mensageria/nucleo/runner.py:42-54`)

## 6. O ato e a volta

- Construir a imagem candidata em cópia, guardar a imagem anterior por ID e tag, conferir dependências e certificar a candidata. A pista importa a imagem `saas-hasner-core:latest` da VM. A troca dessa tag deverá ocorrer em janela exclusiva, com as cascas antigas ainda rodando. (`bin/pista_roda.sh:36-51`; `bin/suite.sh:876-895`)
- O comando da casa que efetivamente troca a imagem é `docker compose up -d core ui`. Para mensageria, o equivalente é recriar exclusivamente seu serviço com a imagem candidata. O compose principal não está na cópia; invocação exata da mensageria [nao verificado]. (`app/docs/TICKETS.md:903`; `docker-compose.mensageria.yml:1-4`)
- Depois, `bin/deploy.sh --sem-migrate` prova as três cascas, condicionada à conferência das migrações. HUP e restart comum não trocam imagem. (`bin/deploy.sh:20-22,390-396`)
- Indisponibilidade durante a recriação [nao verificado]. Medir em ensaio o intervalo entre a última resposta antiga e a primeira resposta saudável nova, incluindo collectstatic e boot da mensageria. (`app/Dockerfile:44`; `docker-compose.mensageria.yml:24`)
- Reversão proposta: restabelecer a tag da imagem anterior, recriar os mesmos serviços e repetir as provas. Se aparecer migração nova, provar também sua reversibilidade antes do pouso. (`app/docs/INFRA.md:88-97`; procedimento de reversão ainda [nao verificado])
- O rebuild hoje pode atualizar silenciosamente PyJWT, certifi, pdfminer, pdfium, aiohttp, dependências Google, msgpack, pyasn1, sqlparse e outras transitivas. Mensageria também deixa Django, psycopg, gunicorn, httpx e anthropic abertos. (`app/requirements.txt:1-33`; `mensageria/requirements.txt:1-5`; x_2)
- Fixar as dependências transitivas a partir do inventário das duas imagens e permitir diferenças somente pelas amarras acima. As bases Python e pacotes apt também precisam ser conferidos. (`app/Dockerfile:1,30-38`; `mensageria/Dockerfile:1-4`)

## 7. Teto da obra

- **Seis fatias, uma volta por fatia.** Teto proposto de 180 linhas de produto, incluindo os dois requirements, arquivos de constraints e ajustes necessários nos Dockerfiles; 220 linhas de testes. Estimativa [nao verificado], sujeita ao inventário da mensageria. [nao verificado]
- Cruzamentos com obra viva: Contas pela autenticação, arquivos pelo acesso aos holerites e HAIKU-OPERADOR-PERGUNTA pela mensageria. (x_1; `app/docs/BACKLOG.md:3101`)
- O HEIC pendente também depende de janela de rebuild, mas pertence à O30. (`app/docs/BACKLOG.md:3511`)
- O comboio já montado conserva sua vez. Primeiro a cópia externa, depois a permissão dos arquivos, então estas fatias com novo aval. (x_1)

## 29/12 07:15 · sessao 1ed7f3af60c2 · FOLGA-NO-RESOLVER-DIA · leitura · origem=Code

RESUMO: decisao (c) | mesma classe: sim | segura: pontos 1 e 2 | proximo: retirar do comboio e devolver ao autor do corte | onde: app/ponto/services/ausencia.py:1316

**1. Mesma classe: sim.**

- x_2: “Desfazer grava veredito em competência trancada”.
- x_3, ponto 1: “O Desfazer pode passar com mensal aberto e tranca vigente”.
- x_3, ponto 2: “Pode intercalar sua gravação entre o retorno favorável do juiz e `_decidir_no_ato`”.

Os três achados pertencem à classe de escrita em competência protegida.

**2. Ponto 1 — Trancada, sem TXT, mensal aberto**

- O juiz já responde favoravelmente nessa situação, salvo holerite publicado. Sem TXT, a F6 examina o mensal individual. `app/ponto/services/fechamento.py:2079-2111`, `app/ponto/janelas.py:105-114`.
- O defeito do juiz antecede a peça (x_4). Entretanto, o Resolver dia possui também uma consulta à tranca. Portanto, a autorização efetiva de todos os atos humanos não é necessariamente igual. `app/ponto/services/veredito_celula.py:534-539`.
- A volta melhora a proteção do cancelamento onde o juiz veta. Na situação específica examinada, permanece o cancelamento anteriormente permitido e acrescenta-se uma escrita: o veredito `faltou` na célula, quando existe falta aprovada por baixo. `app/ponto/services/ausencia.py:1308-1326`, x_6.
- A peça, portanto, herda a deficiência do juiz e amplia sua consequência sobre a célula.
- Produção possui a condição de competência trancada com mensal aberto sem TXT em nove pares empresa/competência. A coincidência com os abonos candidatos não aparece na sonda. x_5.

**3. Ponto 2 — Corrida**

- A aprovação em lote executa `qs.update()` sem adquirir as mesmas travas do cancelamento. `app/ponto/services/fechamento.py:1647-1656`, `app/ponto/services/ausencia.py:118-145`.
- O problema de sincronização antecede a peça nos cancelamentos e nos atos que consultam a guarda antes de escrever. Sua ocorrência em absolutamente todos os atos [nao verificado]. x_4.
- A volta melhora a proteção antes da consulta favorável, mas permanece a janela concorrente para o cancelamento e a nova lavratura da célula. `app/ponto/services/ausencia.py:1314-1326`.
- A classe já estava registrada no saldo da O121-GERAR-TXT-F2, atualmente encerrada. `app/docs/BACKLOG.md:1419`. Reprodução concorrente executada [nao verificado].

**4. O que segura**

- **Ponto 1: segura.** O corte exige impedir “gravar em competencia que nao aceita ato” (x_1). A nova lavratura fica exposta à deficiência preexistente da guarda.
- **Ponto 2: segura.** A janela concorrente deixa sem garantia a mesma exigência do corte. Aplica-se expressamente “Duvida bloqueia”. `CLAUDE.md:171`.
- Nenhum dos dois constitui regressão introduzida pela volta corretiva em si. Ambos são insuficiências da proteção acrescentada pela volta. x_2, x_3, x_6.
- Dinheiro efetivamente gravado errado ou alteração de competência exportada por esses dois pontos [nao verificado]. O PRINCÍPIO também protege o cumprimento obrigatório do corte. `CLAUDE.md:166-171`.

**5. Decisão (c)**

O teto de uma volta acabou (x_1, x_3). Retirar a relavratura eliminaria parte obrigatória do Desfazer, prevista no item (6) do corte. Redução que preserve o Pronto e resolva os dois bloqueios dentro do teto [nao verificado].

Subir como está conta como **continuar**. A lei não permite continuar dessa forma sem nova palavra do autor do corte. Estourado o teto, permite somente reduzir ou encerrar, sujeitos ao PRINCÍPIO. `CLAUDE.md:277-281`.

**6. Quanto afeta hoje**

- Escrita nova efetivamente alcançada: **0 pessoas, 0 dias, 0 minutos**, pois a marca ainda inexiste em produção. x_5.
- Ponto 1: nove pares empresa/competência, somando 1.895 registros mensais abertos, entre 04 e 08/2026. x_5.
- Exposição potencial após ativação: 192 abonos aprovados, 22 com célula justificada pelo admin, dos quais três com falta aprovada por baixo. Distribuição dos 22: setembro 4, outubro 12, novembro 6. x_5.
- Os candidatos apresentados não coincidem com as competências trancadas apresentadas. x_5.
- Pessoas distintas, dias e minutos do passivo preexistente e impacto efetivo da corrida [nao verificado]. A pergunta (2) permanece parcialmente respondida. `CLAUDE.md:263-269`.

**7. Achado próprio da aprovação selecionada**

Sim. A seleção restringe o conjunto aprovado, mas `_pulados` considera somente impedimentos dentro desse conjunto. Se nenhum selecionado for impedido, a empresa inteira pode ser trancada. `app/ponto/views.py:1302-1304`, `:1347-1358`, `:1390-1395`, x_4.

A dona técnica é a porta de aprovação do Fechamento Mensal, em `app/ponto/views.py:1394`. Obra específica já registrada para esse defeito [nao verificado].

## 29/12 07:13 · sessao 1cc64d6674cc · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 1 | fila 4 | commit b76617d9137cc888309b148427c7736ea510ffc3 | proximo: fechar acesso por sessão anterior à migration | onde: app/core/middleware.py:13

**1. Miolo — encaixe correto.** As diferenças de x_2 preservam o comportamento do produto. Mudam importações, numeração, dependências e referências dos testes. O mapa conserva os dois lados. `app/colaboradores/services/estrutura.py:11-23`, `app/core/tests/test_medida_turno_do_par.py:362-365`.

**2. Migrations — ordem compatível.**

- Colaboradores segue 0059 → 0060 → 0061 → 0062 → 0063, sem bifurcação nova. `app/colaboradores/migrations/0060_empresa_data_inicio_rescisao.py:5`, `0061_contas_e_setores.py:171`, `0062_nome_reservado_conta.py:8`, `0063_conta_praca.py:6`.
- Core 0019 e folha 0015 dependem dos respectivos antecessores e de colaboradores 0059. Ponto 0083 depende de 0082. `app/core/migrations/0019_troca_obrigatoria_da_conta.py:42-45`, `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:74-78`, `app/ponto/migrations/0083_tipo_ausencia_botao_no_resolver_dia.py:5`.
- As dependências permitem a ordem proposta. Aplicação isolada de cada peça em banco [nao verificado].

**3. Cruzamentos — os dois lados estão presentes.**

- `app/colaboradores/views.py:29-30,637-655,1625-1627,2307-2311` — reserva de nomes, configuração da rescisão e botão ADMIN.
- `app/colaboradores/services/estrutura.py:30-104,611-615` — guarda do corte da empresa, trilha da rescisão e encerramento da cobertura.
- `app/colaboradores/models.py:47,752-790` — data da rescisão e cadastro das contas.
- `app/core/urls.py:46-57` — endereços das contas e da gestão de campo.
- `app/core/juizes.py:767-768` e `app/docs/MAPA.md:244-245` — juiz do Resolver dia e juiz da oferta do abono.
- `app/core/portas.py:474-481,536-537` — escritores das contas, senha e rescisão.
- `app/core/configuracao_efeito.py:132,218-219` e `app/core/tests/test_contract_configuracao_nao_mente.py:253-259` — ambos os campos declarados, contagens correspondentes.
- `app/templates/chamados/resolver.html:40-41` e `app/templates/colaboradores/calendario_partial.html:53` — datas digitadas e carregamento do botão ADMIN.

**4. Direitos — preservados antes da virada.** `tem_acao` continua lendo permissões antigas. O abono exige `regularizar_batida`, ADMIN exige `ver_saude_sistema`, e a rescisão exige `ver_folha`, `editar_folha` ou `autorizar_he`, conforme o ato. `app/colaboradores/mixins.py:316-353`, `app/ponto/views.py:3600-3605`, `app/folha/views_rescisao.py:197-216,245-253`.

**5. BLOQUEIO — sessão anterior à migration.**

- Caminho concreto: conta de gestão com direito à folha, senha temporária e sessão vigente anterior ao deploy. A migration 0019 semeia a obrigação de troca sem invalidar essa sessão. `app/core/migrations/0019_troca_obrigatoria_da_conta.py:15-38`.
- O carimbo é preenchido no login. A sessão anterior pode chegar sem ele, passando pelo middleware diretamente à nova tela `/folha/rescisao/`, que aceita a permissão antiga. `app/core/signals.py:75-88`, `app/core/middleware.py:13-15`, `app/folha/urls.py:13`, `app/folha/views_rescisao.py:41-46`.
- RED proposto: autenticar antes da semeadura, semear a marca e exigir recusa nesse endereço. Os testes atuais marcam antes de autenticar. `app/core/tests/test_senha_da_conta_de_gestao.py:85-106`.
- Sessões efetivamente atingidas em produção e inventário completo das novas APIs [nao verificado].

**6. Desligamento — sem conflito demonstrado.** Data de saída e bloqueio da conta elegível ficam no mesmo `atomic`. A rescisão rele o colaborador sob trava e distingue desligamento agendado do efetivado. `app/colaboradores/services/desligamento.py:157-199,243-246`, `app/core/credenciais.py:412-441`, `app/folha/services/rescisao_veredito.py:42-54,230-250`.

**7. Data digitada.** O campo novo `data_inicio_rescisao` usa formulário com Salvar explícito e validação no servidor. Pode permanecer assim. Os filtros De e Até da Resolver usam a peça compartilhada. `app/templates/colaboradores/empresa_form.html:58-64`, `app/colaboradores/views.py:637-644`, `app/templates/chamados/resolver.html:40-41`.

**Fila — 4**

- Autoria da criação de cliente, dispensada pelo aval x_1. `app/core/observ.py:119`.
- Concentração de apresentação na tela das contas. `app/core/views_contas_setores.py:262`.
- Enter seguido imediatamente da seta do mês, conforme x_1. `app/templates/core/_data_digitada.html:1-7`.
- Data do dia a dia da gestão de campo. `app/templates/core/partials/_painel_campo_dia.html:8-9`.

Identidade Git independente, suíte inteira e ocorrência em produção [nao verificado]. [nao verificado]

## 29/12 07:13 · sessao f2570377066e · - · - · origem=Ronald (tmux)

- **PDF:** pypdf 7.4.2 em rebuild próprio. pdfplumber 0.11.11, pdfminer.six 20260107, Pillow 13.0.0 e pypdfium2 5.15.2 juntos, pelas dependências exatas e correções posteriores às propostas iniciais (x_2–x_4).
- **Urgência:** PDF externo entregue pelo DP chega efetivamente aos parsers e à clonagem de páginas (`app/holerite/views.py:1719-1736`, `app/holerite/motor.py:47-53`, `94-98`, `139-143`). Exploração efetiva [nao verificado].
- **Pillow:** uploads guardam os bytes (`app/core/views.py:1060-1074`, `app/ponto/registro_batida.py:460-476`). O QR gerado localmente chega ao ReportLab (`app/holerite/comprovante.py:82-95`, `app/core/relatorio_pdf.py:102-112`). Os caminhos até decodificadores vulneráveis de imagens externas permanecem [nao verificado].
- **Provas:** testes reais do parser, bancada opcional, publicação simulada, maço, comunicação anexada e QR (`app/holerite/tests/test_selo_c1_parser_vivo.py:70-108`, `test_selo_carona_comunicado.py:69-86`, `test_selo_verbos.py:154-173`, `201-211`, `test_selo_comprovante.py:96-105`). Comparar na sombra os resultados do parser e o placar sem publicar (`app/holerite/motor.py:312-329`, `390-395`).

## 29/12 07:13 · sessao bbe6d1860743 · - · - · origem=Ronald (tmux)

- Django core 5.2.14 → 5.2.20 e mensageria 5.1.15 → 5.2.20. Corrigem as falhas registradas na série 5.2, sem antecipar Django 6.1.4, cujas notas de incompatibilidade faltam (x_2, x_3, x_4).
- DRF 3.17.1 → 3.18.3. A .2 corrige as falhas de segurança, a .3 restaura a compatibilidade de `order_by_precedence`. Login público expõe parsing JSON e negociação `Accept` (`app/api/views.py:215-225`, `app/api/views_core.py:195-205`, `app/api/login_helpers.py:108-118`). Nenhum uso direto de `ListSerializer`, `TokenProxy` ou serializers próprios localizado. O limite agora aplicado ao JSON pode recusar cargas antes aceitas. Testes `app/api/tests/test_login_campos.py:34-58`, `test_corpo_chegou_inteiro.py:69-86`, `test_o19_ausencia_diz_por_que_falhou.py:92-100`.
- PyJWT 2.14.0 → 2.15.1. Corrige recursão e aceita padding válido. Bearer externo chega aos dois decodes sem assinatura, já protegidos por `except Exception` (`app/api/credencial.py:228-240`, `app/core/middleware.py:187-199`). Indisponibilidade efetiva [nao verificado]. Testes `app/api/tests/test_401_diz_qual.py:39-86`, `app/core/tests/test_401_com_dono.py:46-99`, `app/api/tests/test_api_login.py:221-255`.
- CVE-2026-132092 exige `%` em alias ou key transform, associado a `range` com cardinalidade incorreta ou `in` bilateral (x_3). O `%` fornecido à busca é valor de `contains`, com alias fixo e `pk__in` (`app/core/busca.py:139-146`). Nenhum caminho de injeção localizado. CVEs GIS 15307/124827 não encontram GeoDjango nos apps configurados (`app/config/settings/base.py:9-31`, `app/config/settings/saas.py:22-54`, `mensageria/config/settings.py:6-10`).
- Amarras SimpleJWT atendidas pelas versões propostas (x_2). Compatibilidade declarada da versão instalada de django-tenants com versões posteriores [nao verificado]. Teste de isolamento de schemas `app/tenants/test_isolamento.py:28-63`.
- Mensageria exige rebuild próprio. O core envia `application/json` fixo e o serviço verifica token antes do JSON (`app/core/views_ia.py:37-46`, `mensageria/nucleo/views.py:113-136`). Acesso externo direto [nao verificado]. Teste `mensageria/nucleo/tests/test_api_perguntar.py:39-91`.
- Risco de regressão silenciosa de parser Django/DRF: o juiz de integridade do upload lê atributos internos (`app/api/corpo_recebido.py:45-77`). O teste exige respostas booleanas para corpo íntegro/truncado (`app/api/tests/test_corpo_chegou_inteiro.py:69-86`). Completar com JSON acima do teto, Accept excessivo, charset não textual e Bearer profundamente aninhado.

## 29/12 07:12 · sessao 93f156379030 · - · - · origem=Ronald (tmux)

- **urllib3 2.7.0 → 2.8.1.** A versão 2.8.1 acrescenta três correções altas à 2.8.0, sem remoção de API usada identificada. O cliente GLPI usa `requests` e lê respostas JSON/texto, podendo alcançar as falhas de chunk/gzip por um servidor externo. Os requisitos das falhas de proxy HTTPS e redirecionamento de baixo nível, assim como o transporte transitivo do Web Push, permanecem [nao verificado]. (x_2, x_3, x_4; `app/chamados/glpi_client.py:61-114`; `app/ponto/views.py:1982-2006`; `app/chamados/push_utils.py:40-47`).
- **certifi 2026.7.22 → 2026.11.20 nos dois contêineres.** Correção mínima 2026.10.18, CVE-2026-144304 crítica. Saídas HTTPS para Meta, IA e FCM existem, cadeia comprometida efetivamente usada [nao verificado]. Notas da versão ausentes de x_3, quebra [nao verificado]. (`mensageria/nucleo/whatsapp.py:18,55-61`; `mensageria/nucleo/ia.py:17,79-91`; `app/chamados/fcm_utils.py:88`; x_2, x_4).
- **Testes existentes:** GLPI offline simula `requests` (`app/chamados/tests/test_glpi_offline.py:46-129`), Web Push e FCM usam dublês (`app/chamados/tests/test_push_fcm.py:108-165,214-217`), WhatsApp simula HTTP (`mensageria/nucleo/tests/test_whatsapp_driver.py:31-38`), IA substitui a chamada externa (`mensageria/nucleo/tests/test_ia.py:33`). A suite de mensageria bloqueia transporte real (`mensageria/nucleo/runner.py:37-54`). Prova de TLS e decodificação de respostas exige integração específica.
- **cryptography:** CVE-2026-69247 afeta PKCS#7 EnvelopedData decrypt. Uso confirmado restringe-se a Fernet/HKDF e verificação de assinaturas EC/RSA por PEM. Uso transitivo vulnerável [nao verificado]. (`app/core/crypto_fields.py:5-27`; `app/api/views.py:180-182`; `app/api/views_core.py:94-96`; x_4).
- **aiohttp, msgpack, pyasn1 e sqlparse:** nenhum caminho direto de entrada externa aos decodificadores afetados identificado. A sonda sequer detalha CVEs do aiohttp. Alcance transitivo [nao verificado] (x_4).
- **Amarras:** firebase-admin 7.8.0 exigiria PyJWT ≥2.15.1, cryptography ≥50.0.2, httpx ==0.28.1 e atualização de bibliotecas Google. Manter 7.4.0 limita o alcance da troca, seus requisitos completos [nao verificado] (x_2).

## 29/12 07:10 · sessao 6e7a49623c2a · FOLGA-NO-RESOLVER-DIA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit 53c5d85ce5adb9dc291ae937fdc66ea8cc33686a | proximo: devolver ao corte | onde: app/ponto/services/ausencia.py:1316

**BLOQUEIO 1 — Competência trancada sem mensal aprovado**

- O juiz consulta a tranca somente quando existe TXT. Sem TXT, a F6 consulta exclusivamente o status do mensal. O Desfazer pode passar com mensal aberto e tranca vigente. `app/ponto/services/fechamento.py:2079-2111`, `app/ponto/janelas.py:105-114`.
- Reprodução pela tela: conceder abono sobre falta, aprovar somente outro colaborador da mesma empresa pela seleção do fechamento e cancelar o abono original. A aprovação selecionada pode trancar a empresa inteira. `app/ponto/views.py:1302-1304`, `:1390-1395`, `:2498`.
- RED: repetir `test_desfaz_com_falta_por_baixo` mantendo o mensal aberto, com a tranca vigente. A recusa esperada falharia. `app/ponto/tests/test_folga_no_resolver_dia.py:234-245`.

**BLOQUEIO 2 — Corrida entre a consulta e a aprovação**

- A aprovação pela tela grava o mensal sem adquirir as mesmas travas do cancelamento. Pode intercalar sua gravação entre o retorno favorável do juiz e `_decidir_no_ato`. `app/ponto/services/fechamento.py:1647-1656`, `app/ponto/views.py:1390-1395`, `app/ponto/services/ausencia.py:1316-1320`.
- RED concorrente: pausar o cancelamento após o juiz, aprovar e trancar pela outra sessão, retomar o cancelamento e exigir preservação da ausência e da célula. `app/ponto/tests/test_folga_no_resolver_dia.py:234-245`. Execução [nao verificado].

**Demais conferências**

- **Guarda:** aprovação, holerite publicado e TXT na guarda são recusados antes da escrita. A F6 verifica mensal aprovado ou exportado. `app/ponto/services/fechamento.py:2078-2111`, `app/ponto/janelas.py:105-114`.
- **Trilhas:** quando há veto, a exceção antecede as gravações e os registros do cancelamento. A recusa possui registro próprio. `app/ponto/services/ausencia.py:1314-1324`, `app/ponto/views.py:2970-2986`, `app/core/respostas.py:164-166`.
- **Escopo:** a guarda nova alcança ausência aprovada de tipo marcado com célula justificada pelo admin, inclusive lançamento manual. Tipo não marcado ganha somente a consulta de marca, introduzida antes desta volta. Férias conservam a recusa própria. `app/ponto/services/ausencia.py:173-179`, `:1308-1318`. Cadastro efetivo em produção [nao verificado].
- **Recusas:** individual devolve a frase pelo envelope existente. Lote devolve JSON com a primeira recusa e continua processando os demais registros. `app/ponto/views.py:2503-2517`, `:2985-2986`.
- **Chamado e gaveta:** o chamado oferece rejeição de ausência aberta. A gaveta apresenta a recusa do Resolver e encaminha o Desfazer para Ausências. `app/chamados/services/resolver_caso.py:217-256`, `app/templates/chamados/partials/_js_resolver.html:575-579`, `app/templates/colaboradores/partials/_calendario_grade.html:156`.
- **Sem veto:** Desfazer, refazer e preservação do outro dia continuam cobertos pelos testes existentes. `app/ponto/tests/test_folga_no_resolver_dia.py:207-264`.

**Fila — 1 achado novo:** o link Desfazer abre o registro, mas o painel da ausência aprovada não oferece cancelamento próprio. O cancelamento disponível fica na barra de seleção da lista. `app/templates/ponto/ausencias.html:116-151`, `app/templates/ponto/partials/painel_ausencia.html:293-352`.

Leitura estática concluída. Hash independente, execução dos REDs, pista e produção [nao verificado].

## 29/12 07:10 · sessao 84c78f997ace · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

Acerto entregue na cópia.

- D-1. Fotografia antes da primeira medição. `app/core/tests/test_gestao_campo.py:467`
- D-2. Comparação das medidas ao final da captura SQL. `app/core/tests/test_gestao_campo.py:476`

**Diff:** 2 inserções, 2 remoções. Contagem contra `9241031b` preservada em todos os arquivos. `git diff --check` passou.

**R1:** o mutante grava `viu_em` ao abrir a tela. A nova ordem deve detectar essa gravação. `app/core/views_gestao_campo.py:110`

RED e verde aguardam certificação da sessão. [nao verificado] [nao verificado]

## 29/12 07:10 · sessao 43d0a36db1b3 · ESMERIL-V2 · leitura · origem=Code

RESUMO: verde | pastas 12 | teto 500 linhas de produto e 600 de teste, 3 voltas | sobe depois da virada | proximo: aval para construir | onde: app/core/media_protegida.py:14
RECOMENDACAO: liberar cada arquivo somente para quem tem o direito de consultar aquele documento e alcança a pessoa a quem ele pertence, preservando o acesso do próprio colaborador. (x_1, app/colaboradores/mixins.py:238)

### 1. Contrato por pasta

São 12 pastas encontradas em produção, duas adicionais previstas pelo código e arquivos soltos na raiz. Os direitos abaixo são o contrato proposto. (x_2; app/ponto/models.py:942; app/chamados/services/competencia_trancada.py:47)

| Pasta e quantidade (x_2) | Conteúdo, escritor e tela | Direito hoje | Módulo depois da virada (x_3) |
|---|---|---|---|
| `ausencias/` — 6.121 | Atestados e documentos enviados pelo DP ou colaborador. Lista de ausências, gaveta e Resolver. `app/ponto/views.py:2154`, `app/api/views.py:1830`, `app/templates/ponto/ausencias.html:172` | `ver_ausencias` | Faltas — DP, SUP |
| `batidas/` — 151.664 | Selfies gravadas pelo registro da batida. Dashboard e ficha. `app/ponto/registro_batida.py:460`, `app/templates/colaboradores/detalhe.html:186` | `ver_inconsistencias`, escolhida sobre `ver_dashboard_gestao` por pertencer ao Ponto | Ponto — SUP, DP, GER |
| `fotos_batidas/` — 152.567 | Segundo registro da selfie, alimentado pela API. Tela pelo campo da batida. `app/ponto/registro_batida.py:463`, `app/api/views.py:851` | Mesmo direito de `batidas/` | Ponto |
| `colaboradores/` — 193 | Foto cadastral, gravada no cadastro e onboarding. Ficha, edição e cobertura. `app/core/views.py:1071`, `app/colaboradores/views.py:1600`, `app/ponto/views.py:3324` | `ver_cadastro`, escolhida sobre `editar_cobertura` por ser foto cadastral | Cadastro — DP, SUP, GER |
| `chamados/` — 757 | PDF de espelho anexado ao chamado. Detalhe do chamado. `app/relatorios/services.py:92`, `app/relatorios/views.py:1078` | `ver_relatorios` com `ver_inconsistencias`, pois contém espelho de ponto. Alternativa: `gerir_chamados` | Ponto |
| `holerites/` — 1.839 | PDF individual e original dos lotes, gravados pelo processamento da folha. Holerites e histórico. `app/holerite/motor.py:424`, `:504`, `app/templates/holerite/historico_lotes.html:32` | Individual: `ver_folha`. Original: `editar_folha`, direito já exigido no histórico (`views.py:1787`) | Folha — DP, GER vê; original exige Faz |
| `cartoes_lote/` — 794 | Cadernos PDF e logs da geração. Tela de progresso e download. `app/relatorios/lote_espelho.py:124`, `:253`, `app/relatorios/views.py:1361` | PDF: `ver_relatorios` com `ver_inconsistencias`. Logs: Sistema | Ponto; Sistema para logs |
| `importacoes/` — 5 | Arquivos AEJ. Importador legado e administração somente leitura. `app/ponto/models.py:205`, `app/ponto/admin.py:25` | `ver_inconsistencias`, escolhida sobre `ver_relatorios`, com alcance integral comprovado | Ponto |
| `envios/` — 1 | Logs de envio de holerites. `app/holerite/views.py:650-676`. URL em tela [nao verificado] | `ver_saude_sistema`, escolhida sobre `editar_folha`, por serem logs operacionais | Sistema — TI, GER |
| `lotes/` — 16 | Logs do processamento de holerites. `app/holerite/views.py:1640-1675`. URL em tela [nao verificado] | Mesmo critério de `envios/` | Sistema |
| `porta_export/` — 44 KB | Logs da medição da exportação. `app/folha/porta_export.py:1495`. Quantidade e tela [nao verificado] | `ver_saude_sistema`, escolhida sobre `ver_folha` | Sistema |
| `plano/` — 9 | Servida diretamente pelo Caddy. Conteúdo e escritor [nao verificado]. `Caddyfile:34-36` | Sistema, mediante origem comprovada. Acesso público depende de comprovação do conteúdo | Sistema |
| `cartas_permuta/` — presença [nao verificado] | Documentos da permuta. `app/ponto/portas/carta_permuta.py:29`. Tela direta [nao verificado] | `ver_ausencias`, escolhida sobre `ver_escalas`, pois a decisão exige `editar_ausencias` (`:18-26`) | Faltas |
| `competencia_trancada/` — presença [nao verificado] | Logs operacionais. `app/chamados/services/competencia_trancada.py:317`. Tela [nao verificado] | `ver_saude_sistema`, escolhida sobre `gerir_chamados` | Sistema |
| Raiz da mídia — 12 arquivos | HTML, CSV, PDF e PNG listados no x_2. Escritor confirmado de `invariantes_chamados.html` em `app/chamados/management/commands/auditar_invariantes_chamados.py:1891` | Sistema com origem comprovada; demais recusados | Sistema |

A raiz inclui `smoke_lote_faltas.pdf`, `img_test.png`, `furos_preview.html`, `prontidao_ra.html`, `invariantes_chamados.html`, `perseguicao.html`, `mapa_chamados_v1.html`, `furos_batidas_2026-07-18.csv`, `painel.html`, `evolucao.html`, `auditoria_folha_jun2026.html` e `teste_espelho.pdf`. Conteúdo efetivo [nao verificado]. (x_2)

### 2. A pessoa e a autoridade

O contrato exige cumulativamente conta ativa, `tem_acao`, registro pertencente ao cliente da requisição e titular dentro de `get_colaboradores_visiveis`. As autoridades existentes são `app/colaboradores/mixins.py:198-266,322-337`.

- DP e demais perfis amplos alcançam todos; Supervisão alcança empresas dos seus setores; supervisor de posto alcança os postos dos quais é efetivamente dono. (`mixins.py:198-266`)
- A conta CAMPO será um vínculo ativo, sem login próprio. O login pessoal abre Minha equipe pelos postos de que é dono. Campo fica sem os módulos Faltas, Férias, Escala e Postos, pela emenda posterior ao x_3. (`app/docs/CORTES.md:3569-3575`)
- Portanto, ter `gestao_campo` não dá acesso aos atestados, holerites ou selfies de terceiros. Sua consulta de ausências permanece restrita aos dias. (`app/docs/CORTES.md:3530,3573`)

**Identificação pelo caminho completo gravado no banco**

| Campo | Caminho até o titular ou universo |
|---|---|
| `Ausencia.documento` | Ausência → colaborador, inclusive documento referenciado pela raiz. `app/ponto/models.py:748,782`, `app/ponto/views.py:2140` |
| `Batida.foto` | Batida → colaborador. `app/ponto/models.py:27,83` |
| `FotoBatida.foto` | Foto → batida → colaborador. `app/ponto/models.py:1072-1076` |
| `Colaborador.foto` | O próprio registro cadastral. `app/colaboradores/models.py:355` |
| `Holerite.arquivo` | Holerite → colaborador, respeitando também a empresa histórica do documento. `app/holerite/models.py:103-126` |
| `FollowupChamado.anexo_pdf` | Followup → chamado → colaborador. `app/chamados/models.py:52,1893,1906` |
| `CartaPermuta.documento` | Colaborador e contraparte. O mesmo arquivo pode ter duas referências. `app/ponto/models.py:938-942`, `app/ponto/services/troca_de_plantao.py:139-144` |
| `LoteEspelho.arquivo` | Empresa e alvo. Alvo vazio significa empresa inteira, sem lista histórica congelada. `app/relatorios/models.py:98-135` |
| `LoteHolerite.arquivo_original` | Lote possivelmente multiempresa, inclusive páginas sem identificação. `app/holerite/models.py:13-25` |
| `ImportacaoAEJ.arquivo` | Importação → importador; titular individual e empresa ausentes do modelo. `app/ponto/models.py:205-220` |

Para arquivos coletivos, exigir alcance comprovado sobre todo o conteúdo. Quando faltar a composição histórica, exigir autoridade de alcance integral no cliente. Referências múltiplas precisam ser examinadas juntas. (`app/relatorios/models.py:98-123`, `app/holerite/models.py:13-25`)

### 3. O que muda hoje

- Das 27 contas de equipe, 10 são superusuárias e 17 comuns. Para cada direito medido, 16 comuns possuem o direito e uma abre arquivos apesar de não possuí-lo. A proteção pelo direito beneficia imediatamente **1 de 17 comuns (5,9%)**. (x_2)
- As outras 26 contas passam pelo requisito do direito medido. O número adicional barrado pelo alcance pessoal é [nao verificado]. (x_2)
- Antes da virada, o valor principal está no isolamento por titular, cliente e origem do arquivo. Depois, a divisão dos módulos passa a restringir efetivamente os documentos. (x_3, x_4)

### 4. Outras portas de abertura

| Porta | O que confere hoje |
|---|---|
| Atestado por ID | `ver_ausencias`, registro e documento raiz. Falta alcance pessoal. `app/ponto/views.py:2127-2152` |
| Holerite web | Titular ou `ver_folha`. Falta alcance do gestor. `app/holerite/views.py:1237-1251` |
| Holerite por token | Assinatura, ID, titular atual e validade de 24 horas. Token sem schema explícito; possibilidade efetiva de colisão entre clientes [nao verificado]. `app/holerite/link_temporario.py:29-55` |
| Foto do aplicativo | POST autenticado, batida própria. GET nativo independente [nao verificado]. `app/api/views.py:839-864`, `app/api/views_core.py:814-839` |
| API nativa de holerite | Autenticação e holerite do próprio titular. `app/api/views.py:1197-1272` |
| Anexo de chamado | `ver_relatorios` ou chamado do universo permitido ao titular. `app/relatorios/views.py:1078-1105` |
| Espelho PDF, avulso e lote | `ver_relatorios`; busca pessoa ou lote sem recorte pessoal explícito. `app/relatorios/views.py:1110-1193,1360-1379` |
| Exportações | Maço de holerites exige `ver_folha`; ZIP de atestados exige `ver_relatorios`, `ver_folha`, `ver_ausencias` e empresa selecionada. TXT/PDF da folha exige `ver_folha`. `app/holerite/views.py:917-948`, `app/relatorios/views.py:350-398`, `app/folha/views.py:664-679` |
| Cron e jobs | Processamento do lote escolhe schema e lê o arquivo internamente. Cron de selfie verifica registros no banco. `app/holerite/management/commands/processar_lote_holerite.py:29-54,88`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:60-76` |
| Caddy | `/plano/*` aberto diretamente; a mídia protegida recebe autorização do Django. `Caddyfile:11-16,34-36` |

As portas administrativas que entregam os mesmos documentos precisam compartilhar a guarda proposta. A emissão pública de comprovante de autenticidade, que confere HMAC e devolve dados da prova, conserva seu contrato. (`app/holerite/views.py:871-914`)

### 5. O próprio colaborador

Preservar as próprias selfies, foto cadastral, holerites no site e aplicativo, links temporários válidos e anexos de chamados autorizados. A porta `/media` já recusa os demais arquivos ao colaborador comum. (`app/core/media_protegida.py:20-43`, `app/holerite/views.py:1237-1251`, `app/api/views.py:1231-1272`, `app/relatorios/views.py:1091-1105`)

### 6. Órfãos e isolamento

O código registra quatro atestados órfãos medidos em outubro e admite PDFs órfãos após rollback. Existência e quantidade atuais [nao verificado]. (`app/ponto/services/ausencia.py:715-725`, `app/holerite/motor.py:405-408`)

**Contrato:** recusar e registrar, inclusive para superusuário, quando faltar vínculo ou origem comprovada. Preservar o arquivo. A mídia usa raiz compartilhada; logs com nomes por ID podem colidir entre clientes. (`app/config/settings/base.py:103`, `app/config/settings/saas.py:109-112`, `app/holerite/views.py:662`)

### 7. Custo

Hoje, a autorização de staff acrescenta zero consultas na porta. A ficha carrega até 60 batidas e o dashboard até 30. (`app/core/media_protegida.py:14-17`, `app/colaboradores/views.py:1151-1167`, `app/core/views.py:1170-1180`)

Caminho proposto: índice nos dois campos de selfie, consulta `EXISTS` pelo caminho exato com subconsulta dos titulares visíveis, mais o custo das autoridades de acesso. Uma busca de titular por foto; permissões conferidas a cada requisição. Resposta efetiva do Caddy com `private, no-store`. Quantidade total de consultas e latência [nao verificado]. (`app/ponto/models.py:83,1072-1080`, `Caddyfile:11-16`)

### 8. Trilha

Existe log HTTP com ator, endereço e status, com retenção configurada de sete dias. Abertura documental por gestor carece de evento próprio; o `visto_em` do holerite é do titular. (`app/gunicorn.conf.py:48-50`, `app/core/middleware.py:150-163`, `app/core/management/commands/rotacionar_access_log.py:31`, `app/holerite/views.py:1281-1303`)

Nesta obra cabe o registro de recusa por vínculo ausente. A auditoria completa de leitura documental fica como outra obra, apoiada no escritor existente. (`app/core/observ.py:94-106`)

### 9. Ordem

Depois da virada, conforme a preservação de direitos antes dela. A espera pela competência 12 foi revogada; permanece o aval específico da virada. (`app/docs/CORTES.md:2926,3315-3321`)

Senha, miolo e tela seguem no primeiro comboio disponível pelo x_1. T2 antecede a conta CAMPO e as três telas do celular. Ler as autoridades resultantes e renumerar as migrations sobre a base consolidada. (`app/docs/CORTES.md:3458-3459,3578`)

Cruzamentos conhecidos são `colaboradores/mixins.py` com ESCOPO-POR-BASE, `ponto/models.py` com Cobertura e `relatorios/views.py` com a proteção do universo de chamados. A correção de autoria do `core/observ.py` vem pelo x_1. Sobreposição efetiva com cópias em construção [nao verificado]. (`app/docs/CORTES.md:2918,3065,2332`)

### 10. Teto da obra

Estimativa proposta de **500 linhas de produto, 600 de teste, três voltas**, ainda sem construção. [nao verificado] [nao verificado]

| Fatia | Arquivos previstos | Produto/teste | [nao verificado]
|---|---|---:|
| 1. Titulares e direitos | `core/media_protegida.py`, `ponto/models.py`, migrations de índices, `core/tests/test_media_protegida.py` | 180/220 |
| 2. Portas diretas e lotes | `ponto/views.py`, `holerite/views.py`, `relatorios/views.py` e testes correspondentes | 200/240 |
| 3. Origem, órfãos e entrega | `core/media_protegida.py`, `Caddyfile` e testes de integração | 120/140 |

O Caddyfile exige encaminhamento fora da faixa de escrita do construtor Codex. Pouso coordenado das fatias, após RED, defeitos plantados, suíte inteira e verificação. (`.claude/skills/codex-e-agentes/SKILL.md:35-43`, `app/docs/CORTES.md:2925`)

| Caso | Defeito a plantar |
|---|---|
| 1. Equipe sem direito, com URL conhecida | Restaurar a liberação por `is_staff`. |
| 2. Direito válido, titular fora do alcance | Retirar o filtro de colaboradores visíveis. |
| 3. Cliente diferente, IDs coincidentes | Consultar fora do cliente da requisição. |
| 4. Titular acessa seus próprios documentos | Retirar a autorização pelo titular. |
| 5. Arquivo coletivo com uma pessoa fora do alcance | Autorizar apenas pela primeira referência. |
| 6. Órfão ou caminho desconhecido | Liberar por prefixo ou superusuário. |
| 7. Atestado, holerite ou anexo por porta direta | Suprimir a guarda compartilhada. |
| 8. Permissão retirada entre duas aberturas | Reutilizar autorização anterior ou cache público. |

Casos propostos para as brechas demonstradas em `app/core/media_protegida.py:14-43`, `app/ponto/views.py:2132`, `app/holerite/views.py:1244`, `app/relatorios/views.py:1091` e `Caddyfile:34-36`.

Contrato entregue em leitura, conforme x_1. Nenhum arquivo alterado.

## 29/12 07:08 · sessao 7d1b1650be8d · - · - · origem=Ronald (tmux)

- Atestados: `app/ponto/views.py:2127-2152` exige `ver_ausencias`, busca ausência pelo ID, segue `documento_referencia` e devolve bytes. Não confere alcance pessoal nem registra evento explícito de abertura.
- Holerite web: titular ou `ver_folha`, sem recorte pessoal para gestor (`app/holerite/views.py:1237-1251`). O token assina ID do holerite e titular atual, expira em 24 horas e não exige sessão (`app/holerite/link_temporario.py:29-52`). Schema não integra o token; colisão real entre clientes [nao verificado].
- Holerite nativo: autenticado, restrito ao titular, consulta os 24 últimos holerites e entrega PDF próprio (`app/api/views.py:1197-1272`).
- Foto pelo aplicativo: POST autenticado restrito à própria batida (`app/api/views_core.py:814-839`, `app/api/views.py:839-864`). GET nativo de foto fora `/media` [nao verificado]. O onboarding também grava somente foto própria (`app/core/views.py:1048-1075`).
- Anexos de chamados: `ver_relatorios` ou chamado pertencente ao colaborador no universo autorizado (`app/relatorios/views.py:1078-1105`, `app/chamados/services/janela_colab.py:49-53`). Preservar o acesso próprio.
- PDF avulso e lote: `ver_relatorios`, sem recorte individual explícito (`app/relatorios/views.py:22-25,1110-1193,1360-1379`). ZIP/CSV de atestados exige ainda `ver_folha` e `ver_ausencias` (`app/relatorios/views.py:350-398`). Maço de holerites exige `ver_folha` e registra ator (`app/holerite/views.py:917-948`).
- Exportações TXT/PDF: `ver_folha`, registro e conteúdo gravados (`app/folha/views.py:664-679,957-975`). Geração exige `editar_folha` (`app/folha/views.py:119-133`).
- Verificação pública de autenticidade calcula hash do arquivo, confere HMAC e apresenta apenas os dados da prova (`app/holerite/views.py:871-914`, `app/holerite/comprovante.py:41-52`).
- Jobs de holerites e cartões são disparados pelas views com schema determinado, fora do HTTP (`app/config/crons.py:1513-1515`, `app/holerite/management/commands/processar_lote_holerite.py:29-54,88`, `app/relatorios/management/commands/gerar_cartoes_em_lote.py:28-47`). Cron de selfie verifica registros no banco (`app/ponto/management/commands/marcar_foto_ausente_retro.py:60-76`).
- Caddy serve `/plano/*` diretamente, enquanto `/media` passa pelo X-Accel (`Caddyfile:11-16,33-38`).
- Trilha documental: holerite grava primeira entrega do titular, geração e uso de link; abertura por gestor sem evento individual explícito (`app/holerite/views.py:1281-1303,1415-1486`). Existe access log genérico com ator, path, status e IP, retenção configurada de sete dias (`app/core/middleware.py:130-163`, `app/gunicorn.conf.py:48-50,97-104`, `app/core/management/commands/rotacionar_access_log.py:31-32,63-84`). Disponibilidade efetiva em produção [nao verificado]. Trilha documental completa cabe em obra posterior.

## 29/12 07:07 · sessao 6fdcb4cb89ff · - · - · origem=Ronald (tmux)

**Inventário:** 12 pastas físicas do anexo x_2, incluindo `porta_export`, cujo volume aparece sem contagem. Uma pasta adicional prevista pelo código, `cartas_permuta`, não consta do inventário de produção.

- **Ausências:** `Ausencia.documento → colaborador`, inclusive referência ao registro raiz. `ver_ausencias → faltas`, DP/SUP. CAMPO somente datas, sem documento médico (x_3; `app/ponto/models.py:748,782`; `app/ponto/views.py:2132-2143`).
- **Batidas e fotos_batidas:** `Batida.foto → colaborador`; `FotoBatida.foto → batida → colaborador`. `ver_inconsistencias` como ação de Ponto, considerando também os leitores legítimos do dashboard e cadastro (`app/ponto/models.py:27,83,1072-1076`; `app/core/views.py:982,1013`; `app/colaboradores/views.py:1151-1167`).
- **Colaboradores:** `Colaborador.foto → próprio registro`. `ver_cadastro → cadastro` DP/SUP/GER; seleção de cobertura também apresenta fotos (`app/colaboradores/models.py:355`; `app/core/views.py:1071`; `app/colaboradores/views.py:1600`; `app/ponto/views.py:3300-3324`).
- **Chamados:** `FollowupChamado.anexo_pdf → chamado → colaborador`. Escolher `ver_relatorios` contra `gerir_chamados`, pois o arquivo é espelho auditável. Futuro Ponto/acompanhamento de relatórios (x_3; `app/chamados/models.py:52,1893,1906`; `app/relatorios/services.py:91-92`; `app/relatorios/views.py:1080-1104`).
- **Holerites:** individual `Holerite.arquivo → colaborador`, `ver_folha → folha`; original `LoteHolerite.arquivo_original` pode incluir várias empresas e páginas sem identificação, `editar_folha → folha` com alcance integral demonstrado (`app/holerite/models.py:13-25,103-126`; `app/holerite/views.py:1787-1793`).
- **Cartões_lote:** `LoteEspelho.arquivo → empresa/alvo`, `ver_relatorios → ponto/acompanhamento`. `alvo=[]` significa empresa inteira, sem lista congelada, o que exige comprovar alcance integral. Logs na mesma pasta recebem tratamento operacional (`app/relatorios/models.py:98-135`; `app/relatorios/lote_espelho.py:124-125,253-255`; `app/relatorios/views.py:1372-1379`).
- **Importações:** `ImportacaoAEJ.arquivo → importado_por`, sem vínculo individual ou empresa; importador desativado, admin somente leitura. Restrição integral e `ver_inconsistencias → ponto`; candidato alternativo `ver_relatorios` (`app/ponto/models.py:205-220`; `app/ponto/legacy/aej_importer.py.disabled:193-200`; `app/ponto/admin.py:25-26`).
- **Envios, lotes, porta_export:** logs operacionais, nomes por PK ou empresa/período sem identificação de tenant no caminho. Escolher Sistema restrito, exigindo vínculo de tenant demonstrável, contra permissões de Folha (`app/holerite/views.py:650-676,1640-1675`; `app/folha/porta_export.py:1485-1516`).
- **Plano:** Caddy aberto diretamente, produtor e conteúdo [nao verificado]. Sistema restrito salvo arquivos explicitamente públicos (`Caddyfile:34-36`).
- **Raiz:** auditorias, HTML, CSV, PDF e PNG pelos nomes no x_2. Conteúdo [nao verificado]. Escritor confirmado de `invariantes_chamados.html` (`app/chamados/management/commands/auditar_invariantes_chamados.py:1888-1892`); recusar onde faltar origem demonstrável.
- **Cartas_permuta:** `CartaPermuta.documento → colaborador e contraparte`, com mesma foto referenciada em duas cartas da pessoa. `ver_ausencias → faltas` contra Escala, porque a gravação exige `editar_ausencias`. Tela direta [nao verificado] (`app/ponto/models.py:925-946`; `app/ponto/portas/carta_permuta.py:18-41`; `app/ponto/services/troca_de_plantao.py:139-144`).

Quatro órfãos históricos medidos em outubro aparecem no comentário da cura de gravação (`app/ponto/services/ausencia.py:715-725`), contagem atual [nao verificado]. Dashboard carrega até 30 fotos, ficha até 60 batidas (`app/core/views.py:1170-1180`; `app/colaboradores/views.py:1151-1167`). Consulta indexada por caminho exato, com `EXISTS` filtrado pelo alcance do titular, evita carregar objetos completos. As permissões devem ser verificadas a cada pedido.

## 29/12 07:06 · sessao f5ce8d7fcbfb · - · - · origem=Ronald (tmux)

- **Acesso atual:** `tem_acao` exige usuário autenticado e ativo, aceita superusuário e consulta permissões nativas (`app/colaboradores/mixins.py:322-337`). Além do direito, consultar `get_colaboradores_visiveis`: DP e demais perfis amplos veem todos, Supervisão vê empresas dos setores, supervisor de posto vê titulares dos postos que efetivamente possui, colaborador vê a si mesmo (`app/colaboradores/mixins.py:198-266`; `app/colaboradores/services/estrutura.py:149-161`).
- **Campo:** a última emenda prevalece sobre x3. Conta CAMPO será vínculo ativo sem senha ou acesso direto. Login pessoal abre Minha equipe pelos postos próprios. Campo não terá módulo Faltas, documento, tipo de ausência ou anexo. SUP/GER perdem Minha equipe como módulo independente (`app/docs/CORTES.md:3528-3530,3568-3575`). As telas atuais usam `tem_acao('gestao_campo')` e carimbo do aplicativo (`app/core/views_gestao_campo.py:9-18`).
- **Impacto:** por cada direito medido, 26/27 contas de equipe passam (96,3%), incluindo 10 superusuários e 16 comuns. Só 1/17 comuns (5,9%) perde pelo direito. Total afetado por titular [nao verificado]. Fonte x2.
- **Custo:** dashboard entrega até 30 selfies (`app/core/views.py:184-197,1163-1180`). Hoje a equipe tem zero consultas adicionais de autorização na porta (`app/core/media_protegida.py:14-17`). Contrato futuro: uma consulta indexada de existência por caminho exato no campo correspondente, subconsulta do titular visível, mais resolução atual do direito/perfil. Campos de ambas as tabelas de selfie não têm índice de caminho (`app/ponto/models.py:83,107-114,1072-1080`). Criar índice, sem cache de autorização entre requisições. Medir consultas e tempo reais [nao verificado]. Resposta real do Caddy `private, no-store`, pois o middleware atual protege somente HTML (`app/core/middleware.py:202-213`; `Caddyfile:11-16`).
- **Ordem:** depois da virada, que exige competência 12 entregue nas três empresas e autorização (`app/docs/CORTES.md:2924-2926`). Antes, o corte preserva acesso das internas. Senha e miolo precedem tela; T2 precede conta CAMPO e três telas móveis (`app/docs/CORTES.md:3457-3460,3578`; x1). Reutilizar autoridades e evitar edição concorrente de `mixins.py`; renumerar migrações depois do comboio. Colisão efetiva de arquivo em cópias externas [nao verificado].
- **Órfãos:** registro histórico de quatro atestados órfãos e proibição de apagá-los sem autorização (`app/docs/BACKLOG.md:3390`). Existência e quantidades atuais [nao verificado]. Recusar e registrar ausência de vínculo, inclusive para superusuário, preservando arquivos e omitindo dado pessoal da trilha.

## 29/12 07:04 · sessao 91454ef64c39 · INTERVALO-PELO-ADMIN · leitura · origem=Code

RESUMO: verde | alcanca 11 pessoas e 18 dias na 11 e 12 e 17 na 12 | teto 340 linhas de produto e 260 de teste, 2 voltas | proximo: aguardar aval para fatia da RESOLVER-F1 | onde: app/docs/BACKLOG.md:2598
RECOMENDACAO: Dar ao admin o botão Intervalo e o respectivo Desfazer no Espelho, com confirmação das duas marcações e recálculo no ato, aproveitando a mesma tela na Resolver. (x_1; app/ponto/registro_batida.py:337)

### 1. O meio da jornada

- O universo vem de `batidas_do_dia_turno`, pelo dia da jornada, inclusive quando cruza a meia-noite. Os 18 dias da comp 11 e os 17 da comp 12 têm dois ou três turnos antes do ato. (app/ponto/turnos.py:3442-3471; x_2)
- Exigir pausa paga, saída e retorno consecutivos, uma marca anterior e outra posterior, vão suficiente pela L-031 e máximo de 120 minutos. O devido vem do cadastro e do piso já aplicado pelo motor. (app/ponto/juiz_batida.py:136-189; app/ponto/motor_calculo_v2.py:2166-2192; x_1)
- Ensaiar as duas marcas com `is_intervalo=True` em memória, pelo juiz existente, preservando suas identidades. Ele já reconhece essas marcas como internas ao turno. (app/ponto/services/simular_dia.py:5-9; app/ponto/turnos.py:1177-1191,1333-1386)
- **O admin é a autoridade sobre o fato de ter sido intervalo.** O juiz responde pela geometria e pelo valor. Dois serviços em postos diferentes podem ter exatamente a mesma sequência de marcas que uma jornada com pausa. O ensaio deve preservar vínculo e dias vizinhos, inclusive no 12x36. (app/docs/LEIS.md:119,155; x_2)

### 2. O ato

- O campo já existe, `Batida.is_intervalo`. O escritor é `registro_batida.anotar`, cuja lista de campos permitidos ainda não inclui essa marca. (app/ponto/models.py:31; app/ponto/registro_batida.py:304-307)
- Cabe ampliar o escritor existente. A interface precisa de uma ação POST própria, com a permissão `regularizar_batida` já usada para inverter e retratar. (app/ponto/views.py:3493-3531)
- Contrato proposto: gravar as duas marcas em uma transação, com as duas PKs identificadas na trilha, usuário, instante, motivo obrigatório e antes/depois. Desfazer pela mesma porta. Repetir o ato é idempotente. (app/ponto/registro_batida.py:327-397)
- A falha de auditoria precisa impedir o sucesso do ato administrativo, pois hoje o registrador captura essa exceção. O número de batidas permanece idêntico, conforme L-030. (app/core/auditoria.py:17-27; app/docs/LEIS.md:78)

### 3. A célula se rejulga

- O `post_save` já recompõe os turnos, chama o cartório para julgar as células afetadas e reconcilia chamados. Essa cadeia deve receber o estado final das duas marcas. (app/ponto/signals.py:20-49,100-138,167-171,245-258)
- A alteração exclusiva de `is_intervalo` não dispara hoje o recálculo mensal pelo escritor. A célula também pode conservar a mesma classificação, deixando a conta antiga. (app/ponto/registro_batida.py:380-397; app/ponto/portas/celula.py:1780-1802)
- Usar o recálculo síncrono existente, `recalcular_por_evento`, com propagação de falha, uma vez por competência afetada. A mesma conta produz `FechamentoMensal` e `DiaPago`. Aplicar igualmente ao desfazer. (app/ponto/services/fechamento.py:1470-1506,2318-2383)
- O aceite exige célula, valor lavrado e total mensal coerentes antes de confirmar sucesso. O caminho assíncrono atual pode apenas registrar falha no log. (app/ponto/services/fechamento.py:2419-2432)

### 4. Competência entregue ou paga

- Marcar e desfazer ficam indisponíveis, com indicação do motivo e encaminhamento ao DP. Consultar `competencia_ja_paga`, que reconhece TXT vigente e pagamento externo declarado, além das guardas existentes de holerite e competência. (app/folha/services/competencia_paga.py:23-63; app/ponto/services/fechamento.py:2043-2110; x_1)
- Verificar as competências atingidas antes e depois do ensaio, sob a trava da empresa. A guarda genérica atual permite certas alterações após entrega, portanto sozinha é insuficiente para este aval. (app/folha/export.py:601-619; app/ponto/services/fechamento.py:2043-2110)
- O estado de entrega das competências medidas é [nao verificado].

### 5. Depois do ato

Hoje a inversão, retratação, restauração e ajuste podem conservar `is_intervalo`. O pareador admite uma só ponta marcada para reconhecer determinado par, podendo descontar outro vão indevidamente. (app/ponto/services/flip_batida.py:77-83; app/ponto/registro_batida.py:399-427; app/chamados/services/regularizacao_ext.py:149-164; app/ponto/turnos.py:801-868)

Contrato proposto, enquanto a competência estiver aberta:

- Inverter, retratar ou ajustar uma das duas marcas invalida o par inteiro, com trilha. Desfazer a retratação exige nova confirmação do intervalo. (app/ponto/registro_batida.py:337-427)
- Nova batida entre as pontas entra normalmente e provoca revalidação. Se o par perder a validade, caem ambas as marcas de intervalo. (app/docs/LEIS.md:78; app/ponto/signals.py:245-258)
- O aviso segue pelo mecanismo existente da Resolver e pelo DP. Se entretanto a competência foi entregue, o botão e sua reversão permanecem vedados e eventual conflito segue ao DP. (app/chamados/services/lista_resolver_lavrada.py:324-335,363-379; x_1)

### 6. Dia terminado em entrada

O botão deve oferecer a confirmação da pausa nos quatro dias do col468, sujeito às demais guardas. (x_2)

A L-115 permite reconhecer uma última entrada como saída pela posição, mas o juiz exige condições adicionais de cadastro, proximidade do marco e ausência de papel contrário na ata. Se continuar aberto, permanece a pendência de batida, resolvível pelo ato existente de inversão. O efeito exato nesses quatro dias é [nao verificado]. (app/docs/LEIS.md:158; app/ponto/turnos.py:928-1011,1049-1086; app/ponto/urls.py:65)

### 7. A gaveta da Resolver

A gaveta já reutiliza o calendário do Espelho. O mesmo botão cabe junto aos atos da marcação, sem outra interface. (app/templates/chamados/partials/_resolver_pessoa.html:156-160; app/templates/colaboradores/partials/_calendario_grade.html:142)

O caminho será **Resolver → pessoa → dia → horário da saída → Intervalo → confirmar**. A lista é atualizada pelo aviso existente, que hoje ignora mudanças exclusivas de `is_intervalo`. (app/chamados/signals.py:454-457; app/templates/chamados/partials/_js_resolver.html:613-649)

Sai da lista o caso cuja causa o novo julgamento resolveu. Outras pendências continuam vivas. Nem todo dia que paga pausa necessariamente tem chamado na Resolver. (app/chamados/services/resolver.py:288-315)

### 8. Alcance e dinheiro

Todos os números abaixo vêm de x_2. Pessoas podem aparecer em mais de uma classe.

| Classe | Comp 11 pessoas/dias/min | Comp 12 pessoas/dias/min |
|---|---:|---:|
| Pausa paga, universo total | 272 / 2.116 / 118.705 | 267 / 2.108 / 117.996 |
| Candidatos ao botão | 11 / 18 / 1.110 | 12 / 17 / 1.040 |
| Lista DP, acima de 120 min | 2 / 2 / 120 | 8 / 9 / 640 |
| Pausa batida aquém da tolerância | 79 / 204 / 4.014 | 77 / 219 / 4.404 |
| Sem saída e retorno no meio | 194 / 1.861 / 111.734 | 191 / 1.823 / 109.576 |
| Par inteiro, tipo trocado | 16 / 31 / 1.726 | 18 / 40 / 2.336 |

- O alcance bruto do botão é de 35 dias e 2.150 minutos indenizados. A eliminação efetiva desses minutos depende da confirmação humana, das guardas e do resultado do juiz. (x_2)
- Fora do botão permanecem 2.098 dias na 11 e 2.091 na 12. Pela soma total, 117.595 e 116.956 minutos, respectivamente. A quantidade de pessoas distintas que permanecem recebendo é [nao verificado]. (x_2)
- Entre os candidatos, **um dia na 11 parece dois serviços**, col922 em 01/11, com extensão de 24h10 para 480 minutos previstos. Na 12, nenhum caso tão evidente pelas marcas. São indícios, pois os postos não constam do dado. Os quatro dias do col468 têm outra dúvida, a última entrada. (x_2)
- As quatro jornadas ensaiadas fecharam com a escala atual. Uma delas já tinha zero de pausa paga e recuperou 60 minutos de trabalho. Corrigir o cadastro também pode mudar o trabalhado, como o caso que passou de 499,56 para 496,05 minutos. (x_3) [nao verificado]
- A pausa devida não deve ser inferida pelo valor pago: há duas divergências dessa equivalência na comp 12. (x_2)

### 9. Lista ao DP

A saída existente é a **Pauta DP do dia**, botão DP no Espelho da ficha, já ancorado no colaborador e na data. Os 11 dias com vão acima de 120 minutos podem ser encaminhados pela lista medida, usando essa porta manual. (app/templates/colaboradores/partials/_calendario_grade.html:161; app/pautas/urls.py:9-10; x_2)

### 10. Entrada de obra

- O cálculo já entende a marca, mas falta o ato humano que a grave. Corrigir apenas a escala não resolveu todos os casos medidos. O alcance supera dez pessoas em ambas as competências. (x_2; x_3; app/ponto/registro_batida.py:304-307)
- PAR-PELO-TURNO e MOTOR-LE-O-TURNO foram encerradas sem pouso, INTERVALO-PRE-ASSINALADO foi fechada e DIA-DA-BATIDA está congelada. O contrato aproveita os juízes que já existem. (app/docs/BACKLOG.md:2202,2586,2973; app/docs/CORTES.md:3612)
- INTERVALO-DECLARADO trata da saída ausente. Este botão trata de duas marcas existentes. Ambos cruzam no ensaio, na gaveta e no recálculo da RESOLVER-F1, atualmente em obra. (app/docs/BACKLOG.md:1722,2598)
- **Não é obra independente.** Cabe como fatia de ato administrativo da RESOLVER-F1, conforme a ENTRADA-DE-OBRA, itens 3 e 4. (CLAUDE.md:269-276)

### 11. Teto e prova

Teto proposto, sujeito à confirmação pelo construtor [nao verificado]: **340 linhas de produto, 260 de teste e duas voltas.** [nao verificado]

- 120 linhas para escritor, invalidação do par e eventos. `app/ponto/registro_batida.py:337`, `app/ponto/signals.py:245`.
- 140 para serviço do ato, guardas, ensaio e relavra. `app/ponto/services/simular_dia.py:5`, `app/ponto/services/fechamento.py:2318`.
- 60 para apresentação e ação POST. `app/ponto/views.py:3493`, `app/templates/colaboradores/partials/_calendario_grade.html:142`.
- 20 para atualização da Resolver. `app/chamados/signals.py:454`, `app/chamados/services/lista_resolver_lavrada.py:324`.

Oito casos de aceite propostos, com respectivos defeitos a plantar:

| Caso | Resultado pela regra | Defeito a plantar |
|---|---|---|
| 1. Col990, dia partido, e variante noturna | Pausa paga zero (x_1, x_3) | Exigir turno único antes do ato |
| 2. Marcar e desfazer | Restaurar a conta anterior e as duas flags (x_1) | Desfazer apenas uma ponta |
| 3. Vão 109 min | Entra para devida de 60; fica pago para devida de 120 (x_4) | Ignorar a tolerância de 10 min |
| 4. Vãos 120 e 121 min | 120 admite, 121 vai ao DP (x_1) | Admitir 121 |
| 5. Entregue ou paga externamente | Recusa com gravado intacto (x_1) | Omitir a consulta K10 |
| 6. Alteração posterior | Invalidar par afetado; batida de chão entra (LEIS.md:78) | Conservar marca órfã |
| 7. Última entrada | Julgamento pela autoridade existente (LEIS.md:158) | Forçar o fechamento |
| 8. Gaveta e recálculo | Célula, DiaPago, mês e lista coerentes (CLAUDE.md:12-16) | Omitir a atualização da Resolver |

Mão única, RED antes da construção, mutantes, verificação, inteira e opus final. Se o teto acabar, encerra-se pela lista ao DP. (CLAUDE.md:166-180,277-286)

Nenhuma construção autorizada por este contrato. (x_1)

## 29/12 07:02 · sessao 176f00992c28 · - · - · origem=Ronald (tmux)

- Meio da jornada: `batidas_do_dia_turno` fornece o universo apurável do dia da jornada (`app/ponto/turnos.py:3442-3471`), e `turnos_do_colab` admite ensaio com histórico em memória (`:1864-1884`). O pareador já consome `is_intervalo` como marca interna (`:1177-1191`, `:1333-1386`). A autoridade sobre a intenção da saída é a confirmação do admin. O relógio sozinho não distingue pausa de ressunção de outro serviço. O ensaio deve preservar vínculo, dias vizinhos e identidade das marcas, reconhecendo o par pela autoridade `intervalos_do_turno` (`:485-530`).
- Última E: os quatro dias do col468 são candidatos segundo x_2. A L-115 (`app/docs/LEIS.md:158`) pode fechar a saída pela posição depois de reconhecer a pausa, mas o juiz exige DNA, candidata unitária aberta, proximidade da saída e abstenção da ata (`app/ponto/turnos.py:928-1011`, `:1049-1086`). Se permanecer aberto, conserva a pendência e a porta de inversão, sem inventar saída. Efeito específico não verificado.
- Dois serviços suspeitos: comp11 col922 em 01/11, jornada aparente de 24h10 para 480 min previstos; comp12 nenhum caso inequívoco entre os candidatos até 120 min. São inferências das marcas x_2, não confirmação de postos.
- Entrada: PAR encerrada (`app/docs/BACKLOG.md:2202`), INTERVALO-PRE-ASSINALADO fechada (`:2973`), MOTOR-LE-O-TURNO encerrada (`:2586`), DIA congelada (`app/docs/CORTES.md:3612`, `app/docs/BACKLOG.md:1950`). Não reabrir juiz. INTERVALO-DECLARADO pertence à RESOLVER-F1 (`:1722`, `:2598`) e trata da saída ausente; o botão trata de duas batidas existentes. Compartilham ensaio e recálculo. Alteração de autoridade ainda em unificação deve ser fatia da dona (`CLAUDE.md:273-276`). A ação humana ainda não existe, apesar de o cálculo reconhecer as marcas conforme x_3.
- Casos de limite: 109 min para devida 60 entra; 109 para devida 120 fica pago; 110 para devida 120 entra; 121 segue para DP (x_1/x_4). Piso de descanso reconhecido de 15 min (`app/ponto/turnos.py:525-530`) exige verificar o resultado do juiz em pausas devidas curtas.

## 29/12 07:02 · sessao 825fc76a3b87 · - · - · origem=Ronald (tmux)

O recálculo já possui a cadeia necessária de sinais, cartório, fechamento e DiaPago. A alteração da marca exige acrescentar `is_intervalo` à porta `anotar` e ao gatilho de atualização da Resolver, além de assegurar a relavra final do par. (`app/ponto/registro_batida.py:301-395`, `app/ponto/signals.py:167-171,245-258`, `app/chamados/signals.py:458-473`).

A Resolver reutiliza o calendário do Espelho, permitindo oferecer o mesmo botão sem outra interface. O caso sai quando sua premissa é refutada pelo cartório, permanecendo os demais casos vivos. (`app/chamados/views_resolver.py:367-378`, `app/chamados/services/resolver.py:288-315`).

A Pauta DP já oferece a saída manual ancorada no dia, usando `/pautas/contexto-dia/` e `/pautas/escrever/`. (`app/templates/core/_copiloto.html:535-543,629-650`, `app/pautas/urls.py:9-10`).

## 29/12 07:01 · sessao ad0c9895d4a6 · - · - · origem=Ronald (tmux)

- **Ato.** A marca `Batida.is_intervalo` já existe (`app/ponto/models.py:31`). A porta de alteração é `anotar`, que hoje rejeita esse campo pela lista `CAMPOS_ANOTAVEIS`; cabe ampliá-la e aproveitar a trilha, idempotência e bloqueio de linha existentes (`app/ponto/registro_batida.py:304-307,337-397`). Nova ação HTTP com permissão `regularizar_batida`, duas PKs, motivo obrigatório e reversão conjunta. A trilha precisa ter êxito confirmado, pois o registrador de auditoria captura falhas (`app/core/auditoria.py:17-27`). Zero criação de batidas.

- **Competência.** O ato deve consultar K10, que compõe TXT vigente e marca ativa de pagamento externo (`app/folha/services/competencia_paga.py:23-63`), sob a trava da empresa (`app/folha/export.py:601-619`), além das guardas de holerite e F6. A guarda genérica permite TXT não trancado, portanto é insuficiente para o aval específico (`app/ponto/services/fechamento.py:2043-2110`). Conferir dia do turno e instantes das duas marcas antes e depois.

- **Mudanças posteriores.** Flip, retratação, restauração e ajuste deixam `is_intervalo` persistido (`app/ponto/services/flip_batida.py:77-83`, `app/ponto/registro_batida.py:399-427`, `app/chamados/services/regularizacao_ext.py:149-164`). O pareador aceita uma ponta marcada e S→E adjacentes, podendo descontar outro vão (`app/ponto/turnos.py:801-868`). O contrato deve invalidar ambas as marcas quando a composição se torna inválida, com trilha. Batida nova de chão entra normalmente (L-030, `app/docs/LEIS.md:78`).

- **Recálculo e aviso.** `post_save` recompõe turno, julga células e reconcilia chamados (`app/ponto/signals.py:21-49,97-115,167-172,245-258`). A relavra mensal necessita `motivo_fechamento` explícito, pois `is_intervalo` está fora do disparador automático (`app/ponto/registro_batida.py:380-397`). O sinal Resolver também ignora alterações exclusivas da flag (`app/chamados/signals.py:454-457`), exigindo ampliação do filtro e registro da rota (`app/chamados/services/lista_resolver_lavrada.py:302-308`). Aproveitar o mecanismo de aviso existente. O ato administrativo deve exigir relavra bem-sucedida, visto que os sinais são defensivos e podem engolir falhas.

## 29/12 06:56 · sessao d1c9f678ff23 · ESMERIL-V2 · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 29/12 06:55 · sessao 48750c038b87 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: mesma classe sim | recomenda a | linhas 22 | proximo: pedir novo aval | onde: app/docs/CORTES.md:3244

**1. Mesma classe?**

- B1 — **Sim.** Leitura anterior: «o placar de produção descarta o contador». Hoje: «o placar continua descartando». `bin/placar_code.sh:330-332`.
- B2 — **Não.** Anteriormente, «tranca perdida após selecionar todos». Hoje, tranca indevida durante reabertura simultânea. `app/ponto/views.py:1450-1453`.
- A volta autorizada terminou. Outra exige decisão expressa. `app/docs/CORTES.md:3244`.

**2. Placar**

- O placar fazia parte do plano de correção do ponto 1, com pouso separado por ser instrumento. `app/docs/RELATO.md:27534-27537`.
- O comando `cartao_x_txt_divergentes` publica o número. A porta de exportação exclui entregues, acusa falha e exibe a quantidade na prévia da folha. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:94`, `app/folha/porta_export.py:540-543,1456`, `app/templates/folha/_estado_da_porta.html:8-11`.
- Falta a publicação no painel interno. Nenhuma alteração incorreta de valores da folha decorre dessa omissão. `bin/placar_code.sh:330-332`. Disponibilidade efetiva desses leitores em produção [nao verificado].

**3. Concorrência**

- A janela já existe no ar. O código anterior aprova e depois tranca. A obra diminui a janela ao reconferir os abertos, mas ainda deixa essa consulta fora da trava e acrescenta outro caminho de fechamento. `x_4_no_ar_hoje.txt:59-66`, `app/ponto/views.py:1450-1453`.
- Pode nascer uma tranca com mensal aberto, retirando chamados e perguntas da fila. `app/ponto/services/fechamento.py:1731-1737,1844-1864`.
- Desfaz-se pela reabertura do período, com motivo, devolução à fila e reabertura de todos os mensais aprovados. `app/ponto/views.py:1643-1666`, `app/ponto/services/fechamento.py:1866-1887`.

**4. Competência entregue**

- **Alcança.** O caminho novo pode criar ou reativar a tranca e disparar o encerramento de chamados sem consultar `competencia_entregue`. `app/ponto/views.py:1396-1399`, `app/ponto/services/fechamento.py:1834-1864`.
- Das 39 combinações empresa/competência fornecidas, **zero** satisfazem as condições. As três sem tranca que possuem aprovados somam 201 aprovados e 403 abertos, todas em 09/2026. `x_5_producao.txt:1-39`. Ocorrências de concorrência e minutos afetados [nao verificado].

**5. Conserto mínimo — estimativa**

- B1: 2 linhas de instrumento, extraindo e publicando o contador da saída existente. Até 12 de teste, incluindo o selo de raspagem do placar. `bin/placar_code.sh:332`, `bin/tests/test_placar_conta_o_retido_do_lastro.sh:503,624-656`.
- B2: até 12 de produto, conferindo os mensais sob trava da Empresa e das próprias linhas antes de trancar, com retorno de recusa à tela. Até 30 de teste, intercalando os dois POSTs. `app/ponto/services/fechamento.py:1834`, `app/ponto/views.py:1452`, `app/ponto/tests/test_recalculo_apaga_aprovacao.py:236`.
- Entregue: até 8 de produto, usando `competencia_entregue` no botão, no POST e sob trava no escritor para o caminho novo. Até 25 de teste. `app/folha/export.py:724`, `app/ponto/views.py:1217,1396`, `app/ponto/services/fechamento.py:1834`.
- **Total: 20 de produto + 2 de instrumento + 67 de teste = 89 linhas estimadas, zero juízes novos.** Contagem após implementação [nao verificado]. [nao verificado]

**6. Decisão**

- **(a) Recomendo:** autorizar última volta com teto de 20 linhas de produto, 2 de instrumento em pouso próprio e 67 de teste. Preserva o botão de fechamento e impede as duas trancas indevidas. `app/docs/LEIS.md:133`, `app/ponto/views.py:1396-1453`.
- (b) Reduzir: retirar somente o fechamento sem seleção. Perde-se a possibilidade de trancar mês inteiramente aprovado sem tranca, hoje com zero casos no recorte. A concorrência anterior permanece. `app/ponto/views.py:1217-1224,1396-1399`, `x_5_producao.txt:1-39`.
- (c) Subir como está: conserva o botão novo, a omissão do placar e o risco de trancar competência entregue. Exige novo aval. `app/docs/CORTES.md:3244`, `app/ponto/views.py:1450-1453`.

## 29/12 06:52 · sessao 88965d49557a · CRON-NAO-CABE-SOMBRA-155-MIN · leitura · origem=Code

RESUMO: verde | ganho 1.810 s projetados | sobra depois 37,6 min | teto 2 voltas | proximo: aval do portao por comando | onde: app/docs/BACKLOG.md:924
RECOMENDACAO: tirar o selo dos leitores e a auditoria de chamados do ensaio obrigatório de toda madrugada, mantendo a execução diária em produção e exigindo ensaio na sombra antes de pousos que os afetem. Perde-se a prova antecipada diária desses dois comandos. (x_2; app/docs/CORTES.md:761)

### 1. A saída

Aplicar o corte de 28/10, que já prevê o portão de deploy pelos comandos afetados pela fatia. (app/docs/BACKLOG.md:924)

| Comando retirado da corrida obrigatória | Economia em 29/12 |
|---|---:|
| `selo_leitores_no_mesmo_numero --rollout --origem cron`, inteiro | 1.302 s |
| `auditar_invariantes_chamados --html` | 508 s |
| **Total (x_2)** | **1.810 s** |

- Corrida projetada: 9.306 − 1.810 = **7.496 s**, deixando 41,7 min de sobra na base de 29/12. Com duas noites de crescimento, sobram **37,6 min**. Ganho efetivo após a mudança [nao verificado]. (x_1, x_2)
- O selo continua na VM saas-hasner-sp, em produção, no encadeamento de aproximadamente 07:37. A auditoria continua às 07:56. Ambos conservam seus argumentos, universos e escritores. (app/config/crons.py:1956,605; x_3; .claude/skills/infra-operacional/SKILL.md:13)
- Quando uma fatia afetar esses comandos ou seus insumos, exigir ensaio completo na mesma sombra, na primeira janela disponível após as 04:45, antes do pouso. Impacto desconhecido também exige ensaio completo. Disponibilidade dessa janela [nao verificado]. (app/docs/BACKLOG.md:924; bin/trava.sh:23-52)
- A escolha evita uma alteração nas contas de HE, CXR e folha. A auditoria retirada é somente leitura dos dados, com publicação de HTML. (x_8; app/chamados/management/commands/auditar_invariantes_chamados.py:1-3)

### 2. O que se perde

Hoje o carimbo comprova restauração, máscaras, completude, correspondência de schema e execução ordenada do bloco sem erro técnico. Aceita retorno 2 como alarme de negócio. (bin/sombra.sh:327-431,508-568)

O carimbo reduzido precisa declarar expressamente os dois comandos pendentes. O selo também pode relavrar HE, portanto o estado observado pelos comandos seguintes pode mudar. (app/config/crons.py:2073-2117; x_5)

| Leitor | Comportamento exigido |
|---|---|
| Deploy e trava de dinheiro | Aceitar cobertura suficiente para a fatia. Recusar cobertura desconhecida ou insuficiente. Hoje consultam o verde geral. (bin/deploy.sh:144-147; bin/trava.sh:52) |
| Aviso da esteira | Exibir o alcance do ensaio e os dois resultados pendentes. Hoje o placar lê `sombra_nao_verde_hoje`. (bin/placar_code.sh:151-161) |
| Cron das 08:40 | Continua conferindo as execuções de produção. Sua lista de esperados não inclui diretamente os encadeados, como o selo. (app/core/management/commands/pipeline_placar.py:35-50,113-150) |

A porta do TXT continua lendo o carimbo próprio dos leitores por empresa e competência. O comando registra a recusa crítica quando a medição falha ou diverge. (app/folha/porta_export.py:1267-1292,1377-1410)

O envelope já encaminha falha técnica à Pauta de TI. Para alarmes de negócio, exigir que o responsável Code leia a saída dos dois comandos, inclusive o HTML da auditoria. Aviso automático específico desses alarmes [nao verificado]. (bin/cron_run.sh:19-38; app/chamados/management/commands/auditar_invariantes_chamados.py:1891-1897)

Um defeito detectado às 02:16 pelo selo ou às 02:30 pela auditoria passaria, em condições comparáveis, a ser detectado aproximadamente seis horas depois. Defeitos exclusivos da sombra poderiam esperar o ensaio sob demanda. (x_3; app/config/crons.py:605,1956)

### 3. Por quanto tempo

Projeção mantendo integralmente o crescimento de 123 s/noite. (x_1; ritmo informado)

| Data | Sobra medida projetada |
|---|---:|
| 29/12, base corrigida | 41,7 min |
| 31/12, pouso hipotético | 37,6 min | [nao verificado]
| 03/01 | 31,5 min |
| 04/01 | **29,4 min** |
| 18/01 | 0,7 min |
| 19/01 | **Corredor excedido** |

A saída também retira duas varreduras cujo custo combinado cresceu 727 s entre 15 e 29/12. Parte desse aumento foi o degrau do selo. A redução futura do ritmo permanece [nao verificado]. (x_2)

**Atenção à medida da grade:** o p95 conserva as corridas antigas durante sete dias. Com pouso em 31/12 e crescimento integral de 123 s/noite, a folga de 30 min na grade renderizada não está assegurada, mesmo recuperando essa folga na corrida diária. (bin/crons_duracao.py:69-101)

### 4. Cortes vivos

- Outubro recusou cortar cobertura calado e empurrar o vizinho. Autorizou a solução por cobertura declarada e portão por comando. (app/docs/CORTES.md:761; app/docs/BACKLOG.md:924)
- Duas sombras independentes perderiam os efeitos acumulados dos escritores. A ordem do bloco integra a prova. (x_5; app/config/crons.py:2100-2117)
- O corredor de 250 min, a folga de 1,5 e a tolerância de 2 min estão preservados pelo corte de 26/12. (app/docs/CORTES.md:2461-2475)
- O aval de 26/12 proibiu mexer em HE, CXR e no selo. O de 28/12 retirou a espera pelo TXT da 12. O de 29/12 autorizou somente este contrato. A implementação do portão ainda exige palavra expressa. (x_8; app/docs/CORTES.md:3311-3329; x_0)

### 5. As outras

| Saída | Ganho e motivo para perder |
|---|---|
| Retirar somente o selo inteiro | 1.302 s. Sobra 32,6 min hoje e apenas 28,5 min após duas noites. (x_2) |
| Retirar somente a competência 12 | 709 s medidos isoladamente. A 01/2027 levou 834 s e encontrou divergência. As duas somaram 1.543 s isoladas contra 1.302 s no bloco, impossibilitando atribuir diretamente a economia. (x_7) |
| Recuperar o custo antigo do selo | 673 s projetados. Insuficiente sozinho. (x_2) |
| HE e CXR com recorte protegido | 924 s projetados anteriormente. Sobra 26,97 min mesmo sem crescimento. A guarda teria de conservar a janela antiga quando houver vínculos sobrepostos, evitando 480 min no lugar de 240. Ganho após a guarda [nao verificado]. (x_4) |
| Paralelizar máscaras e selo pessoal | Teto ideal de 219 s. Ganho real [nao verificado]. (x_1, x_3) |
| Paralelizar cartórios | Teto ideal de 201 s, com alteração da ordem das escritas. (x_2, x_5) |
| Dividir internamente os seis maiores com mais CPU | Teto ideal de 2.922 s. Ganho real e contenção [nao verificado]. (x_2, x_5) |
| Duas sombras | Economia ideal de milhares de segundos, com perda de estado acumulado. (x_5) |

### 6. Teto proposto

- **2 voltas.** Uma para provar cobertura e dependências, outra para construir e verificar. Primeira noite possível de efeito em 31/12 [nao verificado].
- **0 linhas de produto em app/**. Instrumentação em `bin/sombra.sh`, `bin/deploy.sh`, `bin/trava.sh`, `bin/placar_code.sh` e respectivos selos. Teto proposto: 180 linhas de instrumento e 120 de teste. Suficiência [nao verificado].
- Dispensa mudança em `app/config/crons.py`. O instrumento de deploy exige construtor Opus, pela lista fechada. (bin/codex_pergunta.sh:317-340)

### 7. Casos obrigatórios

1. **Cobertura:** plantar comando afetado fora do ensaio. Deploy deve recusar. (app/docs/BACKLOG.md:924)
2. **Carimbo:** plantar resultado pendente apresentado como verde integral. O aviso deve denunciar a cobertura incompleta. (bin/placar_code.sh:151-161)
3. **Leitores:** plantar divergência da competência 01/2027. A porta do TXT permanece fechada. (x_7; app/folha/porta_export.py:1377-1410)
4. **Ordem:** plantar relavra de HE cuja ausência altera um leitor posterior. Exigir ensaio completo da fatia. (x_5; app/config/crons.py:2100-2117)
5. **Falha:** plantar retorno técnico diferente de 0 e 2, ou resultado ausente. Deve haver recusa e aviso. (bin/cron_run.sh:19-38)
6. **Economia:** plantar execução inadvertida dos dois comandos na corrida reduzida. O histórico deve demonstrar duração inferior a 8.200 s. (bin/sombra.sh:521-524; x_0, x_2)

**Conclusão:** há uma saída projetada acima dos 30 minutos de sobra na corrida medida. Sua abertura depende da aprovação expressa da cobertura reduzida e da prova do novo portão. (x_0; app/docs/BACKLOG.md:924)

## 29/12 06:51 · sessao a9ed53a3db11 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 0 | commit e1bd4063d687133ba62fe1c752b04388494c172a | proximo: devolver a Ronald | onde: bin/placar_code.sh:332

### 1. Ponto 1 — parcialmente corrigido

- A conferência conta uma vez cada pessoa com lavratura do motor e sem mensal. Exclui as recuperáveis. A porta desconsidera a ausência de referência nas empresas entregues, pelo juiz existente. `app/relatorios/cartao_pela_celula.py:225-238`, `app/folha/porta_export.py:540-543`.
- **Bloqueio 1:** o placar continua descartando `sem_referencia_gravada_competencia`. O comando publica o contador, mas o placar extrai somente as divergências. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:93-95`, `bin/placar_code.sh:330-332`.
- **Reprodução:** lavrar dia pago sem mensal pela porta `lavrar_dias_pagos`. O comando acusa uma referência ausente e o placar omite esse resultado. `app/ponto/management/commands/lavrar_dias_pagos.py:113-114`.
- **RED:** ampliar `app/folha/tests/test_porta_conta_pendente.py:189` para conferir também a publicação do contador pelo placar.

### 2. Ponto 2 — corrigido no percurso sequencial

- Marcar todos tranca. Marcar parte mantém aberto enquanto houver mensal aberto. O último aprovado tranca. O botão reaparece para o mês aprovado sem tranca. Mês vazio recebe «Nada aprovado». `app/ponto/views.py:1217-1224,1396-1414,1450-1453`.
- Dois aprovadores simultâneos passam pelo mesmo escritor de tranca, serializado pela Empresa. A unicidade e o predicado `ato` impedem repetir a trilha. `app/ponto/services/fechamento.py:1834-1864`, `app/ponto/models.py:990`.
- **Bloqueio 2:** o caminho novo de tranca consulta os mensais abertos antes de adquirir a trava da Empresa. O escritor reconfere somente contas pendentes. `app/ponto/views.py:1450-1453`, `app/ponto/services/fechamento.py:1834-1844`.
- **Reprodução:** DP A aprova todos e passa pela consulta de abertos. DP B reabre uma dessas contas pelo POST de reabertura individual. DP A prossegue e grava a tranca com uma conta aberta. `app/ponto/urls.py:33-35`, `app/ponto/views.py:1549-1568`, `app/ponto/services/fechamento.py:1731-1737`.
- **RED:** ampliar `app/ponto/tests/test_recalculo_apaga_aprovacao.py:236` com essa intercalação, exigindo ausência de tranca após a reabertura.

### 3. Encaixe com o comboio

- A falta coberta pelo abono integral conserva o horizonte de 12/2026. O mensal, o cartão e o leitor da conta pendente continuam passando pelo juiz da falta. `app/folha/export.py:130-160,232-238`, `app/relatorios/cartao_pela_celula.py:99-100,370-415`, `app/ponto/services/fechamento.py:1181-1184`.
- A Folha em colunas apresenta a marca conta chegando, suprime prontidão e números e impede oferecer aprovação da conta pendente. `app/ponto/services/fechamento_lista.py:99-136`, `app/folha/services/gestao_fechamento.py:122-147`, `app/templates/folha/_gestao_colunas.html:28-48`.
- O calendário conserva a oferta de abono e a marca da conta. O espelho conserva o valor diário lavrado. `app/colaboradores/services/calendario.py:1028-1029,1057-1086`, `app/ponto/services/espelho.py:178-188`. Botão ADMIN e relavra individual da Resolver em funcionamento [nao verificado].

### 4. Encaixe com TXT da rescisão

- Data de início, corte e chave permanecem no mesmo ato transacional, com as respectivas trilhas. Os chamadores antigos conservam compatibilidade por parâmetros opcionais. `app/colaboradores/services/estrutura.py:77-121`, `app/colaboradores/views.py:638-679`, `app/colaboradores/admin.py:35-44`.
- A rescisão conserva as faltas do período recortado. O TXT mensal conserva a montagem existente e a pendência afeta o carimbo de aprovação. `app/folha/services/rescisao_txt.py:203-207`, `app/folha/export.py:904-934,1028-1034`, `app/folha/views.py:273-316`.
- O PDF identifica os emissores efetivos e conserva o alerta de código repetido. `app/folha/validacao_pdf.py:70-77,103-128`. Igualdade efetiva dos bytes [nao verificado].

### 5. Proibido e conclusão

- O novo caminho de tranca alcança também competência entregue com mensais aprovados e sem tranca viva. Pode gravar a tranca e disparar o encerramento de chamados naquela competência. `app/ponto/views.py:1396-1399,1450-1453`, `app/ponto/services/fechamento.py:1834-1864`.
- Ausência de outras alterações proibidas no commit integral e identidade Git independente [nao verificado]. Execução da pista, suíte, sombra e produção [nao verificado]. [nao verificado]
- Fila de novos achados desta releitura: 0. Os dois bloqueios exigem retorno a Ronald conforme o aval. `app/docs/CORTES.md:3244`.

_8339 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
