# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 12:46** · publicado em **01/01/2027 12:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 12:46 · sessao 7df3adf0bb9a · AEJ-GERADOR · leitura · origem=Code

RESUMO: parte 2 690/920, parte 3 930/1280 | perguntas ao dono 6 | falta na parte 1: fuso, condição on-line/off-line e identidade do toque | onde: app/static/pwa.js:107-119,160-169 [nao verificado]

Tamanhos estimados em linhas de produto/teste. Os anexos foram lidos pelo texto fornecido. A versão compilada da Portaria, o hash da cópia e o estado da construção da parte 1 estão [nao verificado]. [nao verificado]

## 1. PARTE 2 — O contrato

**P2-1.** Recebem NSR cinco tipos de registro:

- 2 — Inclusão ou alteração do empregador. AFD, p. 3.
- 4 — Ajuste do relógio. AFD, p. 3.
- 5 — Inclusão, alteração ou exclusão do empregado. AFD, p. 4.
- 6 — Eventos sensíveis do REP-P, códigos 02, 07 e 08. AFD, p. 4.
- 7 — Marcação de ponto. AFD, pp. 4–5.

**P2-2.** Todos esses tipos compartilham a mesma numeração, crescente de um em um, por estabelecimento identificado pelo CNPJ completo ou CPF. Anexo IX, item 6, observação; pergunta 41.

**P2-3.** Uma empresa com um CNPJ e dez postos possui uma sequência. Dois estabelecimentos com CNPJs diferentes possuem duas sequências. O cadastro atual permite agrupar postos numa empresa. app/colaboradores/models.py:40-43,220-222; pergunta 41.

**P2-4.** O número nasce na gravação fiscal definitiva, antes do julgamento da batida. Proposta de uma tabela fiscal imutável ligada ao livro da parte 1 pelo identificador do toque. Anexo IX, itens 7–8; aval x_1, item 6.

**P2-5.** Uma trava exclusiva por estabelecimento protege a leitura do último número, o cálculo do código e a gravação. Os três atos terminam juntos. Se falharem, nenhum número é consumido. Precedente em app/core/services/carga_semanal.py:35-40.

**P2-6.** Dois toques simultâneos no mesmo estabelecimento recebem números consecutivos pela ordem da gravação. Estabelecimentos diferentes podem gravar simultaneamente. Anexo IX, item 6; proposta de construção [nao verificado].

**P2-7.** O código SHA-256 da marcação usa, nesta ordem, os campos abaixo. AFD, p. 5.

| Campo | Formato |
|---|---|
| NSR | 9 posições |
| Tipo | `7` |
| Hora da marcação | 24 posições |
| CPF | 12 posições |
| Hora da gravação | 24 posições |
| Coletor | 2 posições |
| Conexão | `0` on-line, `1` off-line |
| Código anterior | 64 posições, quando existente |

**P2-8.** Proposta de representação fixa: concatenar os campos sem separadores, em ISO-8859-1, CPF com zero à esquerda, segundos `00` e fuso `±HHMM`. O código produzido ocupa 64 caracteres hexadecimais. AFD, pp. 1,5; pergunta 50. A representação exata dos bytes do cálculo e a caixa das letras hexadecimais estão [nao verificado].

**P2-9.** A primeira marcação não possui código anterior. A interpretação proposta é encadear com a última marcação tipo 7 do estabelecimento, inclusive quando houver eventos cadastrais intermediários. O leiaute chama esse antecessor de registro anterior, sem esclarecer expressamente a intercalação [nao verificado]. AFD, pp. 3–5.

**P2-10.** O código permanece associado à marcação original. Alterações na apuração, inversões, retratações e inclusões manuais ficam no tratamento. Art. 82; Anexo IX, item 7; app/docs/LEIS.md:76.

**P2-11.** Toque identificado, com pedido E/S, posterior ao marco, recebe NSR mesmo quando o cadastro ou a apuração recusarem a batida. Reenvio comprovadamente idêntico recupera o número existente. Art. 74; aval x_1, itens 1–2.

**P2-12.** Alteração de razão social ou endereço gera tipo 2, preservando os dados anteriores. A mudança meramente de formatação do CNPJ mantém a identidade fiscal. AFD, p. 3; app/colaboradores/services/estrutura.py:88-111.

**P2-13.** Mudança efetiva de CNPJ passa para a sequência daquele outro estabelecimento. Se já existir sequência, continua dela. Os registros antigos permanecem no CNPJ original. Pergunta 41.

**P2-14.** Inclusão, alteração e exclusão do cadastro fiscal do empregado geram tipo 5, com CPF, nome, operação, identificação adicional e responsável. Guardar as versões em registros fiscais próprios. AFD, p. 4; Anexo IX, item 6.3.

**P2-15.** Transferência entre empresas gera exclusão fiscal na origem e inclusão no destino. Marcações anteriores permanecem vinculadas à empresa e identificação histórica pertinentes. Anexo IX, itens 6.3, 6.5 e 7; app/colaboradores/models.py:321-324.

**P2-16.** O marco zero é cadastrado por empresa depois da homologação da folha, por operador autorizado mediante decisão de Ronald. Proposta de início à meia-noite, horário de São Paulo, com registro do responsável e do instante de ativação. app/docs/CORTES.md:4954; app/config/settings/base.py:95-97; app/colaboradores/views.py:586-587.

**P2-17.** Na ativação, gravar a identificação inicial do empregador e a inclusão dos empregados já cadastrados. A primeira operação recebe NSR 1. A primeira marcação poderá ter número maior. Anexo IX, item 6; pergunta 41.

**P2-18.** Comparar o instante original da marcação com o marco zero, inclusive no envio atrasado. Toques anteriores ficam preservados no livro sem NSR. Depois da ativação, impedir alteração retroativa do marco. Aval x_1, item 6; Anexo IX, item 7.

## 2. PARTE 3 — O contrato

**P3-1.** A marcação desconectada é excepcional e facultativa no REP-P. Quando oferecida, deve ser transmitida na primeira reconexão. Anexo IX, itens 4–5; pergunta 52.

**P3-2.** Preservar hora e fuso da marcação, hora e fuso da gravação, coletor e indicador de conexão no momento do toque. O NSR nasce ao ingressar no armazenamento fiscal. AFD, p. 5; Anexo IX, itens 6.5 e 10.

**P3-3.** Aplicativo mobile recebe código `01`; navegador, inclusive PWA, `02`. A classificação atual baseada na presença de `device_id` precisa ser conferida para os clientes nativos. AFD, p. 5; app/ponto/registro_batida.py:83-91.

**P3-4.** A fila local preserva a identidade do trabalhador e da empresa no toque, além de um identificador único criado e guardado antes do primeiro envio. O mesmo identificador acompanha todas as tentativas. Hoje a fila envia usando a sessão corrente. app/static/pwa.js:107-119,146-173.

**P3-5.** Remover da fila somente quando houver confirmação da gravação fiscal correspondente. Uma recusa da apuração pode coexistir com essa confirmação. Hoje a fila decide pela resposta `ok` ou `ja_registrada`. app/static/pwa.js:176-183; Anexo IX, itens 5–8.

**P3-6.** O limite de 48 horas atualmente substitui a hora antiga pela hora do servidor. A marcação fiscal atrasada deve conservar a hora original confiável. As 48 horas do art. 80 dizem respeito à disponibilidade de comprovantes. app/api/hora_do_aparelho.py:141-153; Anexo IX, item 5; pergunta 40.

**P3-7.** Horário ilegível, futuro ou desconfiável exige preservação do dado bruto e sinalização para conferência. A escolha de uma hora fiscal confiável precisa de evidência. Anexo IX, itens 2,8.2; app/api/hora_do_aparelho.py:98-119,124-153.

**P3-8.** O relógio de referência deve acompanhar a Hora Legal Brasileira com desvio máximo de 30 segundos. O endpoint atual fornece a hora do servidor. Seu sincronismo efetivo está [nao verificado]. Anexo IX, item 2; app/core/views.py:21-32.

**P3-9.** Um ajuste efetivo do relógio utilizado pelo REP gera tipo 4, com instante antes, depois e CPF do responsável. A compensação de diferença do navegador e a correção de horário da apuração são atos distintos. AFD, p. 3; app/static/pwa.js:83-105; app/api/hora_do_aparelho.py:141-153.

**P3-10.** Registrar ajustes automáticos efetivos com prova da origem e da responsabilidade. A forma de preencher o CPF quando a sincronização é automática está [nao verificado]. Anexo IX, item 6.2; AFD, p. 3.

**P3-11.** Registrar retorno de energia (`02`), disponibilidade (`07`) e indisponibilidade (`08`) quando efetivamente constatados. AFD, p. 4.

**P3-12.** Se o armazenamento fiscal falhar, preservar o toque numa fila durável independente. A retomada deve processar pendências por estabelecimento na ordem comprovada, sem ultrapassar pendências anteriores conhecidas. Anexo IX, itens 6,13; proposta [nao verificado].

**P3-13.** Conferir último NSR, sequência sem buracos, unicidade do toque, cadeia SHA-256, eventos pendentes e correspondência com o livro. Executar na retomada, após restauração e diariamente, aproveitando o vigia existente. app/chamados/management/commands/vigiar_fio_morto.py:157-168; Anexo IX, itens 6–7.

**P3-14.** Buraco ou código divergente interrompe a continuação daquela cadeia até recuperação de uma cópia íntegra. Preservar os novos toques na contingência e comunicar a falha. Proibido preencher lacunas com eventos inventados ou recalcular códigos antigos. Anexo IX, itens 6–7,13.

**P3-15.** O navegador que perde a resposta reutiliza identificador, tipo, hora original e fuso. A confirmação de turno aberto também mantém o mesmo identificador. app/templates/ponto/bater_ponto_v2.html:376-421; app/ponto/views.py:337-351.

**P3-16.** O trabalhador autenticado, ainda com senha provisória ou cadastro inicial incompleto, precisa conseguir marcar ponto. A obrigação de completar o cadastro permanece para os demais atos. Art. 74; Anexo IX, item 8.1; app/core/middleware.py:7-26; app/ponto/views.py:263-266.

**P3-17.** Se o trabalhador não chegou a apertar E/S por causa de uma tela impeditiva, abrir o acesso à marcação. Um acesso à tela, login recusado ou cadastro incompleto sozinho não constitui marcação. Art. 74, II; aval x_1, item 2.

## 3. CASOS PELA REGRA

Cenários de aceitação propostos, sem execução nesta leitura [nao verificado].

### Parte 2

| Caso | Entrada → resposta |
|---|---|
| 1 | Ativação de empresa → tipo 2, NSR 1. P2-17. |
| 2 | Inclusão do primeiro empregado → tipo 5, NSR 2. P2-14. |
| 3 | Primeira marcação → tipo 7, NSR 3. P2-17. |
| 4 | Dois postos do mesmo CNPJ batem simultaneamente → NSR 4 e 5. P2-3,6. |
| 5 | Outro CNPJ faz sua primeira operação → NSR 1 próprio. P2-2. |
| 6 | Reenvio idêntico do NSR 5 → conserva NSR 5. P2-11. |
| 7 | Novo toque do mesmo tipo poucos segundos depois → NSR 6. P2-11. |
| 8 | Toque oposto colado, recusado pela apuração → NSR 7. P2-11. |
| 9 | Trabalhador identificado em férias → NSR 8, independente da recusa atual. P2-11. |
| 10 | Falha antes da confirmação da gravação → nenhum NSR consumido. P2-5. |
| 11 | Alteração da razão social → tipo 2, NSR 9. P2-12. |
| 12 | Alteração do endereço fiscal → tipo 2, NSR 10. P2-12. |
| 13 | Transferência de empregado → tipo 5 E na origem e tipo 5 I no destino. P2-15. |
| 14 | CNPJ efetivamente substituído → sequência correspondente ao novo CNPJ. P2-13. |
| 15 | Toque anterior ao marco zero → livro, sem NSR. P2-18. |
| 16 | Ajuste efetivo de relógio e nova marcação → dois NSRs, tipos 4 e 7. P2-1. |

### Exemplo completo de três marcações consecutivas

Estabelecimento já possui tipos 2 e 5 nos NSRs 1 e 2. CPF fictício para demonstração. Representação proposta conforme P2-7 a P2-9; AFD, pp. 1,5; pergunta 50.

- **NSR 3:** texto que entra no SHA-256:
  `00000000372027-01-02T08:00:00-03000111111111112027-01-02T08:00:00-0300020`
- **NSR 4:** texto que entra no SHA-256:
  `00000000472027-01-02T12:00:00-03000111111111112027-01-02T12:00:00-0300010` + H3
- **NSR 5:** texto que entra no SHA-256:
  `00000000572027-01-02T13:00:00-03000111111111112027-01-02T13:20:00-0300011` + H4

H3 e H4 representam os respectivos códigos anteriores de 64 caracteres, acrescentados diretamente ao texto, sem espaço ou sinal de adição. Cada entrada possui 73 caracteres antes do código anterior. A terceira marcação foi desconectada. AFD, p. 5.

### Parte 3

| Caso | Entrada → resposta |
|---|---|
| 1 | Toque sem rede às 08h, conexão às 10h → marcação 08h, gravação 10h, indicador 1. P3-1,2. |
| 2 | Marcação em fuso −0400, gravação em −0300 → ambos preservados. P3-2. |
| 3 | Toque recebido após 72 horas → hora original fiscal preservada. P3-6. |
| 4 | Resposta perdida após gravação → reenvio recupera o NSR existente. P3-15. |
| 5 | Duas pessoas usam o mesmo celular → cada toque permanece com seu autor original. P3-4. |
| 6 | Relógio fiscal efetivamente ajustado → tipo 4, antes e depois preservados. P3-9. |
| 7 | Banco indisponível → fila durável; recuperação posterior na ordem comprovada. P3-12. |
| 8 | NSR 20 seguido de 22, ou código divergente → contingência e recuperação de cópia íntegra. P3-14. |
| 9 | Senha provisória, trabalhador autenticado → acesso à marcação. P3-16. |
| 10 | Cadastro inicial incompleto, trabalhador autenticado → acesso à marcação. P3-16. |
| 11 | Toque anterior ao marco recebido depois dele → sem NSR. P2-18. |
| 12 | Trabalhador muda de empresa enquanto possui toque pendente → envio conserva o vínculo original. P2-15, P3-4. |

## 4. O que a parte 1 precisa guardar hoje

| Informação | Decisão |
|---|---|
| Fuso original do aparelho | Guardar explicitamente. A PWA converte a hora para UTC, perdendo o fuso local. app/static/pwa.js:115; AFD, p. 5. |
| Fuso da gravação | Preservar o fuso aplicado ao instante do servidor. Anexo IX, item 6.5. | [nao verificado]
| On-line/off-line | Guardar quando informado pelo coletor, admitindo desconhecido nos clientes antigos. AFD, p. 5; app/static/pwa.js:160-169. |
| Identificador único do toque | Reservar campo opcional desde já. Sua geração e transmissão ficam na parte 3. Aval x_1, item 2. |
| Precisão da chegada | Preservar segundos e frações no campo já previsto. Uma coluna adicional de milissegundos é dispensável na proposta. AFD, p. 1. |
| Versão do aplicativo e identificador físico | Úteis para diagnóstico, mas dispensáveis ao cálculo fiscal descrito. AFD, p. 5. |

Nome, CPF, foto e localização continuam sujeitos à proibição do aval. Para o histórico fiscal, usar registros próprios com referência interna à pessoa e ao estabelecimento. Aval x_1, item 1; Anexo IX, itens 6.1,6.3.

Os campos adicionais são uma proposta de emenda ao aval da parte 1. Estado real desses campos [nao verificado].

## 5. TAMANHO

Estimativas de linhas novas ou alteradas, incluindo migrations. Nomes de arquivos novos são propostos [nao verificado].

| Fatia | Produto | Teste | Migrations | Voltas | [nao verificado]
|---|---:|---:|---:|---:|
| P2A — Número, código, imutabilidade | 350 | 460 | 1 | 2 |
| P2B — Cadastro e marco zero | 340 | 460 | 1 | 2 |
| **Parte 2** | **690** | **920** | **2** | **4** |
| P3A — Coleta, fila e reenvio | 470 | 600 | 1 | 3 |
| P3B — Relógio e recuperação | 360 | 480 | 1 | 3 |
| P3C — Acesso antes da porta | 100 | 200 | 0 | 2 |
| **Parte 3** | **930** | **1.280** | **2** | **8** |

**Conta por arquivo de produto**, caminhos relativos a `app/` [nao verificado].

- P2A — `ponto/models.py` 40; migration 80; `ponto/services/livro_fiscal.py` 150; `hash_afd.py` 45; escritor da parte 1 35. Total 350.
- P2B — `colaboradores/models.py` 15; migration 25; `services/estrutura.py` 50; `services/colaborador.py` 55; `services/desligamento.py` 25; `views.py` 30; `templates/colaboradores/empresa_form.html` 15; `admin.py` 10; `core/configuracao_efeito.py` 10; `ponto/services/vigencia_fiscal.py` 70; `colaboradores/services/vinculo.py` 25; command de normalização 10. Total 340.
- P3A — `static/pwa.js` 95; `static/sw.js` 25; templates `bater_ponto_v2` 40, `bater_ponto` 35, `triagem/apto` 25, `triagem/turno_confirmar` 15; cada API 20; `ponto/views.py` 25; escritor do livro 65; `ponto/services/offline_fiscal.py` 65; `ponto/models.py` 15; migration 25. Total 470.
- P3B — `core/views.py` 10; `ponto/services/relogio_fiscal.py` 55; `contingencia_fiscal.py` 95; `livro_fiscal.py` 30; `ponto/models.py` 20; migration 30; `vigiar_fio_morto.py` 35; `cron_healthcheck.py` 20; command `recuperar_livro.py` 45; `api/hora_do_aparelho.py` 20. Total 360.
- P3C — `core/middleware.py` 25; `core/views.py` 20; `ponto/views.py` 20; `ponto/urls.py` 5; templates `bater_ponto_v2`, `trocar_senha` e `onboarding`, 10 cada. Total 100.

**Conta por arquivo de teste proposto** [nao verificado]. [nao verificado]

- P2A — `test_livro_fiscal.py` 150; `test_hash_afd.py` 80; `test_livro_concorrencia.py` 130; `test_livro_fiscal_portas.py` 100.
- P2B — `test_marco_fiscal.py` 130; `test_historico_fiscal.py` 180; `test_transferencia_fiscal.py` 90; `test_selo_cadastro_fiscal.py` 60.
- P3A — `test_fila_offline_recusa.py` 140; `test_livro_reenvio.py` 160; `test_offline_fiscal.py` 160; `test_livro_navegador.py` 140.
- P3B — `test_relogio_fiscal.py` 120; `test_contingencia_fiscal.py` 200; `test_vigiar_livro.py` 100; `test_restauracao_livro.py` 60.
- P3C — `test_contrato_trocar_senha.py` 100; `test_onboarding_marcacao.py` 100.

O tamanho supera a estimativa preliminar do dossiê porque inclui recuperação, concorrência, histórico cadastral e as portas impeditivas. Anexo x_3, seção 8; aval x_1, item 6.

Recomendo separar as cinco fatias indicadas. Ativação fiscal somente depois das provas conjuntas. Custo do aplicativo nativo e da infraestrutura redundante [nao verificado].

## 6. PERGUNTAS AO DONO

Custos das alternativas estimados [nao verificado].

1. **Hora do marco.** Meia-noite, incluída na estimativa, ou horário escolhido, mais 15/25 linhas. Recomendo começar no primeiro minuto do dia escolhido. app/docs/CORTES.md:4954.
2. **Endereço do estabelecimento.** Cadastro próprio na empresa, incluído, ou escolha de um posto como endereço oficial, cerca de 15/30 linhas. Recomendo cadastrar o endereço oficial na empresa. app/colaboradores/models.py:40-47,220-239.
3. **Envio após 48 horas na apuração.** Manter a regra atual com aviso ao DP, 30/50 linhas, ou encaminhar a hora original diretamente à apuração, 60/100. Recomendo guardar a hora verdadeira e deixar o DP decidir os efeitos na folha. app/api/hora_do_aparelho.py:141-153.
4. **Aplicativos antigos.** Atualizar antes do marco, custo nativo [nao verificado], ou fornecer acesso pelo navegador durante a transição, cerca de 40/60 linhas adicionais. Recomendo só iniciar quando todos os empregados tiverem um caminho comprovado para bater. Anexo IX, itens 8,13.
5. **Contingência.** Fila independente e durável, incluída, ou segundo banco fiscal independente, mais 100/150 linhas e infraestrutura. Recomendo guardar o toque num segundo lugar seguro quando o primeiro falhar. Anexo IX, itens 6,13.
6. **Senha provisória e cadastro incompleto.** Acesso exclusivo à marcação nessas telas, incluído, ou adiar a conclusão do cadastro até depois da primeira marcação, mais 30/50 linhas. Recomendo deixar o botão de bater disponível durante o preenchimento. app/core/middleware.py:7-26; app/ponto/views.py:263-266.

## 7. O QUE CONTINUARIA FALTANDO

- Gerador AFD por estabelecimento e período, com CRC, assinatura CAdES e entrega fiscal. Art. 81; perguntas 28,35,39.
- Comprovante individual, PDF PAdES e acesso às marcações das últimas 48 horas. Arts. 79–80.
- Gerador AEJ, motivos dos tratamentos, jornada contratual e movimentos datados de banco de horas. Arts. 82–83; AEJ, pp. 3–5.
- Complemento do espelho, incluindo marcações originais e intervalos pré-assinalados. Art. 84; pergunta 54.
- Tela AEJ/AFD, em Relatórios. Aval x_1, item 7.
- Registro efetivo no INPI, certificado da Hasner, atestado e validação da Portaria compilada. Arts. 88–91.
- Prova de alta disponibilidade, recuperação integral, precisão do relógio e funcionamento nos aparelhos reais. Anexo IX, itens 2,6,13 [nao verificado].

**Leitura encerrada.** Nenhum arquivo foi criado, editado ou apagado.

## 01/01 12:43 · sessao f7ac26a8032b · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 5 | proximo: conferir fotos e provas dos leitores antes da subida | onde: app/colaboradores/tests/test_ficha_no_modelo.py:57

**1. Pronto do aval — peça 2**

- a) Entregue. Título h1, identificação completa e Voltar preservados. `app/templates/colaboradores/detalhe.html:9-15`.
- b) Entregue. Três quadros, valores, condições, cores e números estáticos conforme o aval. `app/colaboradores/services/detalhe.py:120-144`.
- c) Entregue. Seis quadros na ordem original e duas tabelas `hx-table-modelo`. `app/templates/colaboradores/detalhe.html:35-175`.
- d) Entregue. Campos, Ver, Limpar, quebra de linha e substituição dos cinco emojis. `app/templates/colaboradores/detalhe.html:69,123-129,156`.
- e) Entregue. Ambos os botões condicionados ao direito correto, com endereço e retorno. `app/templates/colaboradores/detalhe.html:17-22`.
- f) Entregue. Miolo do calendário e script do mapa preservados pelo diff fornecido. `app/templates/colaboradores/detalhe.html:177-223`.
- Navegador entregue nas oito combinações previstas. `app/colaboradores/tests/test_ficha_no_modelo.py:57-66`.
- Fotos antes/depois, execução individual de todos os leitores e aviso na subida. Parcial quanto à comprovação [nao verificado].

**2. Informação — inventário do pai contra a peça**

- Nome, matrícula, empresa, posto se existente, escala ativa com código alternativo e Voltar. `app/templates/colaboradores/detalhe.html:9-15`.
- Total de batidas e com GPS, inclusive zero. Fora do posto e sem GPS somente quando positivos. `app/colaboradores/services/detalhe.py:120-127`.
- Score total, Assiduidade, Pontualidade, Escala e Incidentes somente com nota. `app/colaboradores/services/detalhe.py:129-136`.
- HE, Inconsistências e DSR perdido somente com nota e fechamento. Zeros permanecem. `app/colaboradores/services/detalhe.py:137-144`.
- Escrita preservada, por exemplo, `3`, `11,00`, `1,5h` e `0,0h`. Os decimais continuam com duas casas e HE usa o mesmo `floatformat:1`. `app/inteligencia/models.py:13-19`, `app/colaboradores/services/detalhe.py:139`, `app/templates/core/_barra_gestao.html:69`.
- Ausências recentes com data `d/m/Y` e tipo, somente com nota e ausências. `app/templates/colaboradores/detalhe.html:33-53`.
- Mapa com quantidade, indicação de período e mensagem vazia. `app/templates/colaboradores/detalhe.html:62-73`.
- Pautas com departamentos, data/hora, estado, texto até 180 caracteres e mensagem vazia. `app/templates/colaboradores/detalhe.html:76-90`.
- Alertas com ícone, tipo, data/hora, link Ver condicionado à latitude e mensagem vazia. `app/templates/colaboradores/detalhe.html:94-117`.
- GPS com datas, tipo, origem, selfie clicável ou travessão, link de localização e mensagem vazia. Miniatura passa de 28 para 22 px. `app/templates/colaboradores/detalhe.html:130-165`.
- Calendário, carregamento, marcadores do mapa, Entrada/Saída, horário e origem preservados. `app/templates/colaboradores/detalhe.html:174-223`.

**3. Botões e direitos**

- A ficha exige `ver_cadastro`. Os botões exigem `editar_cadastro`, exatamente como os destinos. `app/colaboradores/views.py:96,560,568,1507`.
- Editar recebe o ID; Vincular recebe a busca pelo nome, como na gaveta. `app/templates/colaboradores/detalhe.html:19-20`, `app/templates/colaboradores/partials/painel_colaborador.html:155-172`.
- O retorno leva o endereço completo da ficha, inclusive `de`, `ate` e eventual `next`. `app/core/templatetags/nav_extras.py:56-65,91-104`.
- As duas telas oferecem Voltar. A conta sem direito continua abrindo a ficha e recebe recusa nos destinos. `app/templates/colaboradores/editar.html:14`, `app/templates/colaboradores/vincular.html:26-27`, `app/colaboradores/tests/test_detalhe_caracterizacao.py:157-162`.

**4. Barra comum**

- Contexto isolado pelo `only`, regra CSS limitada ao ID da ficha e partial comum preservado. `app/templates/colaboradores/detalhe.html:25-30`.
- Pílulas são spans sem link, papel de botão, foco ou ação. A regra local neutraliza cursor, movimento e sombra. `app/templates/core/_barra_gestao.html:69`, `app/templates/colaboradores/detalhe.html:26`.

**5. Calendário e mapa**

- 1366 e 1920 cobertos pela prova de sete colunas, mapa de 130 px, modal e rolagem final. `app/colaboradores/tests/test_ficha_no_modelo.py:36-40,57`.
- 1024 conserva a divisão de 420 px mais calendário e possui prova anterior específica. `app/templates/colaboradores/detalhe.html:56`, `app/colaboradores/tests/test_calendario_sete_colunas.py:53,170`.
- 480 conserva a limitação anterior da grade fixa, com pouco espaço para o calendário. A barra e o filtro agora quebram linha. Comparação visual efetiva [nao verificado]. `app/templates/colaboradores/detalhe.html:29,56,123`.

**6. Consultas**

- Pílulas montadas exclusivamente com valores já carregados. A consulta de permissão reutiliza as permissões pedidas por `ver_cadastro`. `app/colaboradores/services/detalhe.py:120-144`, `app/colaboradores/mixins.py:348-363`.
- Provas cobram nove consultas imediatas do serviço e igualdade do custo com a checagem de edição substituída. `app/colaboradores/tests/test_detalhe_caracterizacao.py:137,154-156`.

**7. Provas e fila**

O placar fornecido registra quatro execuções verdes, RED da tela anterior e 12 defeitos plantados detectados. `x_5_placar.txt:1-17` (anexo).

- **Fila 1:** comparação de consultas contra a BASE real permanece [nao verificado]. O teste compara a peça com uma checagem substituída. `app/colaboradores/tests/test_detalhe_caracterizacao.py:154-156`.
- **Fila 2:** navegador não exercita selfie, pautas preenchidas, todos os alertas ou todos os ícones. `app/colaboradores/tests/test_ficha_no_modelo.py:51-53`.
- **Fila 3:** Vincular tem o endereço conferido, mas falta percorrer a volta pelo navegador. `app/colaboradores/tests/test_detalhe_caracterizacao.py:160`, `app/colaboradores/tests/test_ficha_no_modelo.py:44-46`.
- **Fila 4:** comparação visual a 480 [nao verificado]. `app/colaboradores/tests/test_ficha_no_modelo.py:57`.
- **Fila 5:** fotos, execução nominal dos leitores e aviso [nao verificado].

**8. Teto e proibidos**

- Pelo diff fornecido, produto **115/130**, testes **130/130**. Conferência direta pelo numstat contra o pai [nao verificado], pois a cópia não contém `.git`. `x_2_construtor.md:26-34` (anexo). [nao verificado]
- Maior linha conferida: 239 colunas. `app/colaboradores/tests/test_ficha_no_modelo.py:31`.
- Restaram 21 estilos inline dos 110 informados. `app/templates/colaboradores/detalhe.html:18-200`.
- O diff fornecido respeita os cinco arquivos autorizados, sem alteração de gravação, barra comum, calendário interno, migration, CSS comum ou remoção de testes. Comparação integral da árvore contra o pai [nao verificado]. [nao verificado]

## 01/01 12:42 · sessao 1a5e80374dd5 · O280 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir os dois casos de borda | onde: app/ponto/calculador/ajustes_semanais.py:88

### Os quatro pontos anteriores

1. **Poeira — fechou no caso original.** 216 − 297 + 202 + 25 − 146 = 0 segundos. Trabalho exato de 2.520 minutos. Excedente zero, sem trechos. `app/ponto/calculador/ajustes_semanais.py:87–95`
   - Com −145 segundos, sobra 1 segundo, ou 1/60 minuto. As pontas positivas toleradas somam 443 segundos. Excedente de um segundo, sem extra semanal. `app/ponto/tests/test_v3_ajustes_semanais.py:41–46`
2. **PR000573 — fechou.** A semana com trabalho noturno publica `ja_pago_conhecido=None`, junto dos demais valores indeterminados. `app/ponto/calculador/ajustes_semanais.py:48,60–62,84–86`
3. **S-12 — fechou pelo corte técnico já decidido.** Uma carga adicional de convenções por empresa, com sindicato e praça previamente carregados. `app/ponto/management/commands/diff_calculador.py:86,108–110`, `app/ponto/calculador/cadastro.py:21–22`, `app/core/regua_cct.py:240–249,272–280`
4. **Regressão do pareamento — fechou no caso anterior.** A saída das 09:00 volta a fechar o par, mesmo com `agora=08:30`. O dia continua não encerrado. `app/ponto/tests/test_v3_ajustes_semanais.py:129–135`

### Bloqueios encontrados

- **S-4/S-6 — o corte elimina extra verdadeira.** `1e-7` minuto vale seis microssegundos. A marca aceita microssegundos, e a medição os conserva. `app/ponto/models.py:28`, `app/api/views.py:522–534`, `app/ponto/calculador/he_diaria.py:16–17`
  - Contraexemplo de papel: quatro dias de 498 minutos e um de 528, acrescentando um microssegundo ao realizado do primeiro. Limite 2.520, sem extra diária nem ponta positiva tolerada. Há excedente semanal verdadeiro, mas o corte devolve zero. `app/ponto/calculador/ajustes_semanais.py:79–95`
- **S-11 — saída futura em jornada da véspera.** Domingo, escala 21:00–05:00, saída registrada segunda às 06:00 e `agora` segunda às 05:30. O par fecha, domingo é anterior a hoje e o fim previsto passou. O juiz aceita o dia como encerrado, permitindo número semanal antes do fim efetivo. `app/ponto/calculador/dia_e_pares.py:79–80,109–116`, `app/ponto/turnos.py:328–331,2100–2114,2208–2225`

### Demais conferências

- Os cortes podem discordar. O bruto usa `<`, o laço usa `<=` e ainda considera as deduções. Um saldo positivo abaixo do corte desaparece dos trechos. `app/ponto/calculador/ajustes_semanais.py:87–98`
- Autorizada, pendente e recusada repartem todos os trechos publicados, dentro da precisão flutuante. `app/ponto/calculador/ajustes_semanais.py:96–100`
- A poeira permanece em `trabalho`. O leitor de produto encontrado apenas imprime a resposta semanal. `app/ponto/calculador/ajustes_semanais.py:79,105`, `app/ponto/management/commands/diff_calculador.py:112–114`
- PR000573 sem noturno continua com número quando os demais requisitos conferem. `app/ponto/calculador/ajustes_semanais.py:60–62,84–107`, `app/ponto/tests/test_v3_ajustes_semanais.py:91`
- Sem `agora`, `encerrados` continua `None`. A última batida de toda a história continua alimentando o pareamento. `app/ponto/calculador/dia_e_pares.py:86,97,106–107`, `app/ponto/turnos.py:3161–3167`
- A volta retirou o import de `Max` e acrescentou três verificações, sem afrouxar as anteriores. `x_2_so_a_volta.patch:1` (anexo).

### Defeitos plantados

| Defeito | Teste e motivo da queda | [nao verificado]
|---|---|
| n1 | Poeira positiva. `app/ponto/tests/test_v3_ajustes_semanais.py:41–46` |
| n1b | Segundo verdadeiro eliminado. `app/ponto/tests/test_v3_ajustes_semanais.py:41–46` |
| n2 | Subtotal noturno indevido. `app/ponto/tests/test_v3_ajustes_semanais.py:111` |
| n3 | Par desaparece. `app/ponto/tests/test_v3_ajustes_semanais.py:135` |
| n3b | Última batida incorreta. `app/ponto/tests/test_v3_ajustes_semanais.py:135` |

Cinco curas verdes e 23 defeitos mortos no placar fornecido. Os dois erros por TypeError contam conforme a informação dada. `x_5_placar.txt:1–28` (anexo).

**Teto:** pelo patch integral fornecido, 167/175 de produto e 142/124 de teste (+14,52%). Dentro do limite autorizado. Nenhum arquivo expressamente proibido aparece no patch. `x_1_peca.patch:1`, `x_4_aval.txt:20` (anexos). [nao verificado]

### Fila

1. Hash e contagem diretamente contra o pai, pois a cópia não tem `.git`. [nao verificado]
2. Consultas medidas na cadeia completa com uma e 30 pessoas. [nao verificado]
3. RED na BASE e rastros individuais dos mutantes. [nao verificado]
4. Medida das 174 pessoas e igualdade da folha paga. [nao verificado]
5. Registro do excesso de linhas de teste no AVISO ao Ronald. [nao verificado] [nao verificado]

## 01/01 12:42 · sessao 7d8c072d827c · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir a exibição do nome com rev a 480 | onde: app/templates/colaboradores/postos.html:13

**1. Pronto do aval**

- a) Entregue. H1 com a mesma contagem de postos. `postos.html:23`.
- b) Entregue. Campos, Filtrar, Limpar, aplicação da praça e persistência da busca. `postos.html:29-42`.
- c) Entregue. Sete colunas, letra 11, linha 28 e paginação de 50. `_postos_tabela.html:1-35`, `hasner-ponto.css:432-456`, `hasner-table.js:286-329`.
- d) Entregue. Rev amarelo, ícone, raio e travessão preservados. `_postos_tabela.html:18-29`.
- e) Parcial. Botão, foco e abertura única entregues. Problema de espaço para o nome com rev a 480. `postos.html:13-16`.
- f) Entregue. Painel morto retirado. A view não fornece `page_obj`. `postos.html:46-54`, `views.py:900-911`.

**2. Informação**

- Cidade, praça, empresa, quantidade de colaboradores, situação e raio mantêm suas fontes. `_postos_tabela.html:21-35`.
- A ordenação textual do GPS é equivalente à anterior. `_postos_tabela.html:24`, `hasner-table.js:193-213`.
- **B1 — A 480**, a célula tem aproximadamente 49px úteis. O rev reserva 16px de preenchimento, suas letras e mais 4px de espaço. Sobram menos de 29px para o nome, mesmo antes de descontar as letras do rev. Nomes antes legíveis podem ficar reduzidos a reticências. A perda de espaço está demonstrada pelo CSS. A quantidade exata de letras visíveis está [nao verificado]. `postos.html:13-16`, `hasner-ponto.css:277-288,442-456,498-506,537-539`.

**3. Gesto e filtros**

- O botão propaga um único clique à linha, inclusive quando ativado por Enter. `_postos_tabela.html:14-17`, `_gaveta_posto_script.html:26-33`.
- Praça aguarda Filtrar. Empresa e situação enviam imediatamente. Enter na busca equivale a Filtrar. `core/_filtro_praca.html:27-31`, `postos.html:29-42`.
- A palavra volta pelo endereço e é filtrada no navegador. A view mantém as consultas anteriores. `core/_posicao_volta.html:134-140`, `hasner-table.js:233-245`, `views.py:885-911`.

**4. Preferências e leitores**

- A chave `postos` e os sete identificadores de coluna permanecem. Largura, visibilidade e ordenação guardadas continuam aplicáveis. `_postos_tabela.html:2-10`, `hasner-table.js:63-115`.
- A gaveta atualiza células pelos mesmos identificadores, preservando os atributos das linhas. Gestão de campo utiliza seu próprio molde. `_gaveta_posto_script.html:251-270`, `_supervisores_moldes_postos.html:2-4`.

**5. CSS**

- Regras novas locais à tela. A tabela interna concentra a rolagem e contém o paginador. Com poucas linhas, sua altura continua natural. `postos.html:4-17`, `hasner-ponto.css:423-429`, `hasner-table.js:308-329`.
- Alcance efetivo com aviso e a 480 [nao verificado].

**6. Provas e fila**

- P-8 entregue pelo placar fornecido. Vermelho anterior, treze defeitos detectados, oito combinações de navegador, 64/61 consultas e recusa de acesso. `test_postos_no_modelo.py:23-89`, anexo `x_5_placar.txt:1-19`.
- F1. Faltam conferência dos valores de todas as células e visibilidade a 480. `test_postos_no_modelo.py:33-44,82`.
- F2. Preferências testadas após alteração nova, sem preferência antiga de coluna oculta. `test_postos_no_modelo.py:45-56`.
- F3. Empresa e situação no modo mouse usam evento sintético. `test_postos_no_modelo.py:32`.
- F4. A casca app é forçada pelo teste, conforme o molde de Colaboradores. `test_postos_no_modelo.py:79-89`, `postos.html:1`. [nao verificado]

**7. Teto**

- Pelo patch fornecido, produto **27/50**, teste **90/90**. Nenhuma linha acima de 240 colunas nos três arquivos. [nao verificado]
- O patch fornecido respeita os caminhos autorizados. `numstat` contra o pai e comparação integral [nao verificado], pois a cópia não contém `.git`.
- Fotos de antes e depois e identificação individual das suítes verdes [nao verificado].

## 01/01 12:40 · sessao 8083ec4a28e5 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registrar os quatro pontos | onde: app/docs/LEIS.md:83

**a) Conferência do aval**

- (1) Conforme. A L-088 sustenta a dúvida e a L-033 exige entrada e saída batidas para isentar a pausa. O registro respeita a construção futura da fatia 12. app/docs/LEIS.md:83,122; app/docs/CORTES.md:5097.
- (2) Conforme. O aval emenda expressamente o conteúdo da lista mensal e usa a autoridade existente do dinheiro do dia. CLAUDE.md:14-16; app/ponto/services/dia_pago.py:964-991.
- (3) Conforme. Batida faltante vai à lista do DP, pela L-099. app/docs/LEIS.md:124.

**b) Os quatro registros estão corretos, pelo aval fornecido.**

- Fatia 12: ambos os casos, resposta esperada pela regra e AVISO se não houver dúvida. CLAUDE.md:39-45.
- Fatia 13: retenção por dúvida de entrada ou saída, incluída no tamanho da troca. app/docs/BACKLOG.md:3616.
- Lista mensal: ampliar o universo, inclusive no mês sem batida atrasada, sem novo contador. Anexos x_1, item (2), e x_2, item (3).
- Lista imediata: col37 em 14/12 e col852 em 29/12, entrada das 19:00. Col109, col302, col727 e col37 de outubro e novembro, somente conferência. Anexo x_1, item (3).

**c) Resultado provável no motor novo**

- col37, 14/11: `saida orfa`, se a saída das 02:00 formar bloco sem entrada. O par 03:00–07:01 pode fechar normalmente. app/ponto/calculador/dia_e_pares.py:47-49.
- col109, 05/10: provavelmente nenhuma das duas dúvidas se 22:00–22:10 formar par fechado. O atraso perante o início previsto, por si só, não gera essas pendências nesse arquivo. app/ponto/calculador/dia_e_pares.py:45-64.

**Observações**

1. Os anexos foram lidos pelo texto fornecido. Arquivos físicos e registro dos dois avais novos na cópia [nao verificado].
2. `pago_do_dia` distingue zero de `None`, inclusive quando todas as rubricas estão zeradas. A seleção precisa respeitar essa distinção. app/ponto/services/dia_pago.py:987-991.
3. Na fatia 13, observar as isenções vigentes de desligado e isento. app/folha/export.py:1447-1461.
4. O pareamento efetivo depende das atas, células, vínculos e demais batidas. Os resultados reais dos dois casos e os números de produção permanecem [nao verificado]. app/ponto/calculador/dia_e_pares.py:17-38.

## 01/01 11:50 · sessao 9bc6337b6004 · AEJ-GERADOR · leitura · origem=Code

RESUMO: cabe | perguntas de lei 0 | proximo: construtor | onde: app/api/views_core.py:397

O aval colado autoriza expressamente esta fatia, emenda o corte anterior e preserva a L-025 e a L-030. Não encontrei divergência de lei. `app/docs/CORTES.md:4950-4972`, `app/docs/LEIS.md:76-78`, `CLAUDE.md:124-125`.

**1. As três portas**

- Core: inserir após a linha 396, antes da primeira recusa em 406. Pessoa `colab`, tipo `request.data.get('tipo')`, hora `timestamp_dispositivo`, canal derivado de `device_id`. `app/api/views_core.py:394-424,511-513`.
- UI: inserir após 417, antes de 427. Mesmos campos. `app/api/views.py:415-445,532-534`.
- Navegador: inserir após 270, antes da triagem em 282, condicionado a POST, colaborador identificado e tipo E/S. Usar `request.POST`. `app/ponto/views.py:265-295`.
- Reutilizar `canal_da_batida`: device_id presente = apk, ausente = pwa. Guardar também a identificação da porta. `app/ponto/registro_batida.py:83-91`.
- Caddy direciona `/api/ponto/bater/` para core. A UI também registra a rota. `Caddyfile:8-10`, `app/config/urls_core.py:6`, `app/api/urls_core.py:14`, `app/config/urls.py:39`, `app/api/urls.py:67`. Operação efetiva em produção [nao verificado].
- Antes das portas há autenticação JWT/session, login obrigatório, CSRF, senha provisória, onboarding e gate de plataforma no navegador. Token inválido, expirado ou revogado também pode impedir a chegada. `app/config/settings/base.py:33-64`, `app/api/credencial.py:189-260`, `app/core/middleware.py:11-26,268-330`, `app/ponto/views.py:263-266`.
- Nenhum throttle configurado nas portas examinadas. `app/config/settings/base.py:33-45`, `app/core/service_class.py:16-25,69-72`.
- Cuidado com payload malformado. Antecipar `request.data` pode antecipar erro de parsing sobre o 403 vigente. Preservar a exceção para o ponto original de leitura. `app/api/views_core.py:406-424`, `app/api/views.py:427-445`. Implementação [nao verificado].

**2. Transação**

- As três portas estão sem `ATOMIC_REQUESTS` e sem atomic externo. O atomic do navegador em 308 protege o chamado posterior. `app/config/settings/saas.py:83-95`, `app/ponto/views.py:308`, `app/ponto/tests/test_anexo_nao_sobrevive_a_linha_que_nao_nasceu.py:147`.
- Gravar imediatamente em autocommit, antes dos juízes. O 403 ou erro posterior preservará a linha. Usar atomic local ao INSERT, com o `except` fora do bloco, para isolar falha SQL. Nunca envolver toda a visão.
- Custo estimado de um INSERT, até três comandos incluindo abertura e fechamento da transação. Medição [nao verificado]. Precedente de isolamento em `app/ponto/signals.py:101-106`.

**3. Mesmo toque**

- PWA guarda ISO no IndexedDB e retransmite exatamente o campo armazenado. O service worker deixa o POST passar. `app/static/pwa.js:108-121,152-169`, `app/static/sw.js:35-37`.
- APK usa epoch em ms no caso documentado. O formato de retransmissão nativo [nao verificado]. `app/api/hora_do_aparelho.py:3-4,27-32`.
- Proposta: preservar texto cru e guardar auxiliar `hora_lida`, pela função pura existente. Usar instante UTC como chave quando interpretável, texto cru como fallback quando ilegível. `app/api/hora_do_aparelho.py:72-122`.
- UNIQUE parcial em `(colaborador_id, tipo, chave_hora)` quando chave não nula. Chave de tamanho fixo derivada desses valores evita limite do índice sobre texto arbitrário. Sem hora, NULL. `bulk_create(ignore_conflicts=True)` faz INSERT concorrente sem consulta prévia nem erro esperado de duplicata. Proposta [nao verificado].

**4. Navegador**

- `confirmar=sim` distingue a confirmação. Já existe `confirmacao_pendente` na sessão, consumida pelo ramo quente. `app/templates/ponto/triagem/turno_confirmar.html:10-11`, `app/ponto/views.py:295,337-351`, `app/ponto/services/triagem_batida.py:515-527`.
- Proposta: gerar UUID do toque antes da primeira captura e conservar UUID e dados originais nessa pendência. A confirmação vinculada reutiliza o UUID, inclusive se a primeira gravação falhou. Confirmação solta conta como chegada nova [nao verificado].
- Formulário online não envia hora do aparelho. Se perder a resposta, a fila cria ISO novo e retransmite pela API. É a duplicação expressamente adiada para parte 3. `app/templates/ponto/bater_ponto_v2.html:104-109,389-410`, `app/static/pwa.js:115,163`.

**5. Nunca muda**

- Molde pronto: função PL/pgSQL com `BEFORE UPDATE OR DELETE FOR EACH ROW`, `RAISE EXCEPTION` e reversão da migration. `app/colaboradores/migrations/0061_contas_e_setores.py:100-119,150-155,286`.
- Usar gatilho incondicional. TRUNCATE da TransactionTestCase não dispara esse gatilho de linha [nao verificado por execução].
- Modelo em `ponto/models.py`, migration 0084 após 0083. `ponto` pertence a TENANT_APPS, portanto nasce nos schemas de clientes. `app/config/settings/saas.py:34-53,83-95`.
- IDs escalares de colaborador e empresa. PROTECT acrescentaria bloqueio de exclusão e DO_NOTHING com FK conservaria a restrição do banco. Hoje Batida já protege o colaborador. `app/ponto/models.py:27`.
- Troca de empresa é permitida. Guardar empresa_id contemporâneo à chegada. `app/colaboradores/views.py:1586,1611-1622`. Exclusão efetiva de colaborador em produção [nao verificado].
- Sombra completa restaura a tabela. Incremental substitui quatro tabelas por DELETE/COPY e deve deixar o livro fora nesta fatia. `bin/sombra.sh:349-362`, `bin/sombra_incremental.sh:32-68`.
- Hora crua inválida pode conter texto pessoal arbitrário. Inventariar e mascarar na sombra por reconstrução sanitizada da tabela, preservando quantidade de linhas e gatilho. A máscara atual usa UPDATE e a completude rejeita tabela vazia. `bin/sombra_mascara_pessoal.py:13-58`, `bin/sombra.sh:434-451`.
- Política publicada prevê cinco anos de guarda dos registros de jornada. Expurgo posterior do livro [nao verificado]. `app/templates/core/exclusao_dados.html:51-62`.

**6. Erro engolido**

Novo `app/ponto/livro_marcacao.py`, escritor único, com dependências de model, timezone, leitura da hora e canal. Importação nas três visões sem importação reversa [nao verificado]. Chamar `registrar_engolido('ponto.livro_marcacao', 'gravar', exc, colaborador_id=...)`. `app/core/observ.py:73-91`.

**7. Contagens do vigia**

- Chamar contador após a medição existente, antes do carimbo. `app/chamados/management/commands/vigiar_fio_morto.py:183-207,289-307`.
- `censo['batida_sem_toque'] = inteiro`, `esperado['batida_sem_toque'] = 0`. O ESTADO compara automaticamente valores e publica divergências na próxima geração matinal. `bin/fio_estado.py:121-126,191-194`, `bin/gerar_estado.py:237-243`.
- Marco técnico pela data `applied` da migration, inclusive livro vazio. A primeira linha esconderia falhas iniciais. Precedente `app/chamados/models.py:5114-5120`. Intervalo real migration/ativação [nao verificado].
- Ontem civil por `Batida.criado_em`, canal preenchido. Procurar mesma pessoa por `hora_lida = timestamp_dispositivo` ou chegada anterior próxima, inclusive livro de dia anterior. Ignorar tipo e hora efetiva corrigidos. `app/ponto/models.py:50-84`, `app/api/views_core.py:674`.
- Proposta de proximidade de cinco minutos, usando índices e matching em lote. Confirmação web muito tardia pode ultrapassar essa janela. `app/ponto/services/triagem_batida.py:686,721-733`. Precisão dessa associação [nao verificado].
- Admin somente leitura e importador desativado. Criador com canal fora das portas encontrado é ensaio exclusivo da sombra, com rollback. `app/ponto/admin.py:11-15`, `app/ponto/views.py:62-75`, `app/ponto/management/commands/medir_p95_juiz_unico.py:26-32,88-98`.
- Segunda contagem em `censo`, sem `esperado`. Associar cada Batida a um toque candidato, e contar sobras. Em lote, indicar duplicata provável, oposta próxima, férias, desligado ou situação inválida atual. Motivo histórico incerto fica indeterminado. `app/colaboradores/services/desligamento.py:29-42`, `app/api/views_core.py:406-418,533-550`, `app/ponto/registro_batida.py:124-157`.
- Após sete dias civis completos, publicar acumulado no carimbo para o AVISO da sessão no RELATO. Manter grupos de alarme atuais. `app/docs/RELATO.md:4-10`, `app/chamados/management/commands/vigiar_fio_morto.py:85-113`.

**8. Selos e testes** [nao verificado]

- `bin/sombra_regras_pessoais.py:193-198` e `bin/sombra_selo_pessoal.py:24-36`. Inventariar o texto cru e provar sanitização.
- `app/core/tests/test_fio_mudo_placar.py:81-150,251-295`. Dublar contador, testar zero silencioso e informativo sem esperado.
- `app/chamados/tests/test_o261_vigia_fio.py:950-995`. Acrescentar chaves às igualdades integrais.
- `app/chamados/tests/test_e4a2_c5_memoria.py:125-136`. Incluir dublê do leitor novo.
- `app/core/portas.py:40-42,108-115`. Inscrever modelo e escritor único. Cobrir no `app/ponto/tests/test_chokepoint_batida_gate.py:27-45,72-74`.
- `app/core/tests/test_selo_diagrama_do_codigo.py:44-60`. Regenerar MAPA/diagrama. CLASSIFICAR só se mudar o inventário de leitores, `app/core/tests/test_medida_turno_do_par.py:646-648`.
- Contrato geral de índices DB [nao verificado]. Molde de teste de índices parciais em `app/chamados/tests/test_e1_v5_familia.py:98`.
- `app/core/tests/test_selo_performance.py:104,365-371`, `app/api/tests/test_f2_teto_consultas_app.py:48-61` e `app/ponto/tests/test_selo_chokepoint_escrita.py:110-111,344-355` medem outros caminhos. Acrescentar teto próprio dos POSTs de +3 consultas.
- `bin/atomicidade_da_porta.py:58-76` fiscaliza select_for_update. A inserção proposta dispensa essa trava.
- `app/colaboradores/tests/test_uniformes_pessoa.py:273-285` restaura migration fixa. Conferir dependências e restaurar folhas atuais se necessário [nao verificado].

**9. Casos de aceite**

- Férias → livro 1, batida 0, 403. `app/api/views_core.py:411-413`.
- Desligado → livro 1, batida 0, 403. `app/api/views_core.py:406-410`.
- Situação inválida → livro 1, batida 0, 403. `app/api/views_core.py:414-416`.
- Repetido de mesmo tipo, hora distinta em cinco minutos → livro 2, batida 1, `ja_registrada`. `app/api/views_core.py:533-550`.
- Oposto colado efetivamente julgado → livro 2, batida 1, `ignorada_intervalo`. `app/ponto/registro_batida.py:221-228`.
- Reenvio idêntico → livro 1, batida e resposta pelo comportamento vigente. `app/ponto/registro_batida.py:189-204`.
- Duas chegadas sem hora → livro 2, batida conforme dedup vigente. `app/api/views_core.py:511-550`.
- Tipo inválido, colaborador ativo → livro 0, batida 0, 400. `app/api/views_core.py:430-431`.
- Turno aberto com confirmação → livro 1 na primeira chegada, batida julgada na confirmação. `app/ponto/views.py:337-375`.
- Livro quebrado → batida e resposta vigentes, erro registrado. `app/core/observ.py:73-91`.
- UPDATE e DELETE → banco recusa e linha permanece. Molde `app/colaboradores/migrations/0061_contas_e_setores.py:100-119`.
- Dois pedidos simultâneos com mesma chave → livro 1. A corrida preexistente da Batida permanece fora desta fatia. `app/ponto/registro_batida.py:189-232`.

**10. Cabe no teto?**

Produto estimado [nao verificado].

- Models 22, migration 35, escritor 29, API core 8, API UI 8, navegador 14.
- Leitor do vigia 50, command 10, regras da sombra 4, máscara 12, portas 2, mapa/diagrama 4.
- **Total 198/200.**

Testes estimados [nao verificado]. [nao verificado]

- API 72, navegador 35, banco/concorrência 78, vigia 65, adequações dos selos e sombra 50, teto de consultas 15.
- **Total 315/320.**

Se ultrapassar, cortar primeiro detalhamento de motivos inferidos do vigia, conservando o total e os motivos inequívocos. Se ainda exceder, aplicar o teto do aval e emitir AVISO. Nenhuma medição de consultas, latência ou execução de teste foi realizada [nao verificado]. [nao verificado]

## 01/01 11:48 · sessao 9a2174be0484 · - · - · origem=Ronald (tmux)

Q5 — O gatilho existente de `BEFORE UPDATE OR DELETE` está em `app/colaboradores/migrations/0061_contas_e_setores.py:100-119,286`. Para o livro, a recusa deve ser incondicional. O comportamento do TRUNCATE da suíte permanece [não verificado].

Guardar `colaborador_id` e `empresa_id` escalares preserva a identidade histórica sem acrescentar bloqueios de exclusão. Já existem proteções em `app/ponto/models.py:27` e `app/colaboradores/models.py:573,679`. A troca de empresa ocorre em `app/colaboradores/views.py:1586,1611-1622`. A tabela pertence ao app `ponto`, migrado por tenant (`app/config/settings/saas.py:34-53,83-95`).

A sombra completa restaura todas as tabelas (`bin/sombra.sh:349-362`). O incremental substitui quatro tabelas, usando DELETE (`bin/sombra_incremental.sh:32-68`). O livro deve acompanhar somente a sombra completa nesta fatia. Esvaziá-lo prejudicaria a prova de completude (`bin/sombra.sh:434-451`).

O timestamp cru pode conter texto pessoal arbitrário. A máscara atual realiza UPDATE (`bin/sombra_mascara_pessoal.py:17-58`), incompatível com o gatilho. Proponho reconstrução sanitizada exclusivamente na sombra, preservando a quantidade de linhas [não verificado]. A política publicada prevê cinco anos de guarda para registros de jornada (`app/templates/core/exclusao_dados.html:51-62`).

Q8 — Adequações:

- Inventário de dados pessoais e classificação dos campos em `bin/sombra_regras_pessoais.py:193-198`. O selo consulta esse inventário em `bin/sombra_selo_pessoal.py:24-36`.
- Novo contador nas fixtures e dublês de `app/core/tests/test_fio_mudo_placar.py:81-150`. Asserir esperado apenas para a primeira contagem.
- Comparações integrais de censo e esperado em `app/chamados/tests/test_o261_vigia_fio.py:950-995`.
- Declarar modelo e escritor único em `app/core/portas.py:40-42,108-115`, reforçando `app/ponto/tests/test_chokepoint_batida_gate.py:27-45,72-74`.
- Regenerar mapas pelo gerador (`app/core/tests/test_selo_diagrama_do_codigo.py:44-60`). Atualizar CLASSIFICAR somente se o resultado mudar (`app/core/tests/test_medida_turno_do_par.py:646-648`).
- O teste de migração com alvo fixo está em `app/colaboradores/tests/test_uniformes_pessoa.py:273-285`. A influência da migration nova depende das dependências declaradas [não verificado].
- A atomicidade existente fiscaliza `select_for_update` (`bin/atomicidade_da_porta.py:58-76`). O custo do livro exige medição própria nos POSTs. O teto de `registrar_batida` é medido diretamente (`app/ponto/tests/test_selo_chokepoint_escrita.py:110-111,344-355`).
- Contrato geral de índices de banco não localizado [não verificado]. O índice parcial novo deverá ter teste de unicidade concorrente. [nao verificado]

Estimativa parcial de produto de 69–87 linhas, incluindo modelo, migration, mapa de escritores e sombra. Testes de banco, concorrência e vigia somariam 80–120 linhas [não verificado]. [nao verificado]

## 01/01 11:47 · sessao 6695bfafd68c · - · - · origem=Ronald (tmux)

Encaixe nas três portas:

- API core imediatamente após `app/api/views_core.py:396`, antes da recusa em 406. API UI após `app/api/views.py:417`, antes da recusa em 427. Capturar `request.data.get('tipo')`, `timestamp_dispositivo`, `device_id`. Canal definido em `app/ponto/registro_batida.py:83–91`.
- Navegador após `app/ponto/views.py:270`, antes da triagem em 282. Somente POST identificado com E/S. Usa `request.POST`, canal PWA conforme `app/ponto/services/triagem_batida.py:719–728`.
- Caddy encaminha a rota do aplicativo para core, `Caddyfile:8–10`, `app/config/urls_core.py:6`, `app/api/urls_core.py:14`. A UI mantém a segunda rota em `app/config/urls.py:39`, `app/api/urls.py:67`. Acesso efetivo em produção [nao verificado].
- Barreiras anteriores incluem JWT inválido/expirado/trocado e conta de campo, login obrigatório, CSRF, gate Android/admin do navegador, senha provisória e onboarding. `app/api/credencial.py:106–115,189–260`, `app/config/settings/base.py:33–64`, `app/core/middleware.py:11–26,268–330`, `app/ponto/views.py:263–266`. Nenhum throttle nas configurações/decoradores citados. ServiceClass deixa a batida passar, `app/core/service_class.py:16–25,69–72`.
- Preservar a precedência da recusa de situação sobre erro de parsing. Se a leitura antecipada de `request.data` lançar erro, guardar a exceção e relançá-la somente no ponto original 424/445, caso alcançado [nao verificado]. As recusas antecedem a leitura em `app/api/views_core.py:406–424`, `app/api/views.py:427–445`.
- Sem `ATOMIC_REQUESTS` e sem atomic externo nas views. INSERT em autocommit precede as rejeições. `app/config/settings/saas.py:83–95`, `app/ponto/tests/test_anexo_nao_sobrevive_a_linha_que_nao_nasceu.py:147`; atomic web localizado em `app/ponto/views.py:308`. `bulk_create(ignore_conflicts=True)` e engolir exceção fora de eventual atomic [nao verificado].
- Escritor novo `app/ponto/livro_marcacao.py` pode depender de model, canal, `core.observ` e timezone, sem imports reversos das views [nao verificado]. Usar `registrar_engolido('ponto.livro_marcacao','gravar',exc,colaborador_id=...)` ou `engolir(...)`, `app/core/observ.py:73–91`.
- PWA mantém ISO cru idêntico entre reenvios, `app/static/pwa.js:108–121,135–169`, SW não intercepta POST, `app/static/sw.js:35–37`. APK usa epoch-ms no caso documentado, mas código nativo e formato no reenvio [nao verificado], `app/api/hora_do_aparelho.py:3–4,27–32`. Parser comum aceita ISO/epoch em 72–122. Chave parcial textual atende o reenvio demonstrado. Para igualdade semântica entre formatos, guardar também instante lido e aplicar unicidade por ele quando interpretável, fallback cru quando ilegível [nao verificado].
- Web confirma com `confirmar=sim`, `app/templates/ponto/triagem/turno_confirmar.html:10–11`, consulta em `app/ponto/views.py:295,337`, sessão pendente em 340–343, consumo em `app/ponto/services/triagem_batida.py:515–527`. Proposta de UUID primário gerado antes da primeira captura, reutilizado com hora de chegada e dados originais na confirmação vinculada à sessão. Assim uma falha inicial pode ser recuperada e confirmações simultâneas colidem na PK. Confirmação solta deve contar chegada nova [nao verificado].
- Formulário online não envia hora, `app/templates/ponto/triagem/apto.html:86–92`, `bater_ponto.html:237–243`, `bater_ponto_v2.html:104–109`. Perda da resposta leva à fila que cria ISO novo, `bater_ponto.html:530–546`, `bater_ponto_v2.html:389–410`, `app/static/pwa.js:115,163`. É a exceção da parte 3.

Casos API preservam 403 férias/desligado/situação inválida, respectivamente, e 400 tipo inválido. `app/api/views_core.py:406–431`, `app/api/views.py:427–452`. Mesmo tipo em ±5min retorna `ja_registrada`, oposto colado efetivamente julgado retorna `ignorada_intervalo`, `app/api/views_core.py:533–550,678–692`, `app/api/views.py:554–571,694–708`. A batida concorrente continua sujeita à corrida preexistente entre busca e escrita, `app/ponto/registro_batida.py:189–204,229–232`. A unicidade concorrente exigida é a do livro [nao verificado].

## 01/01 11:47 · sessao ec070b956d1e · - · - · origem=Ronald (tmux)

- O contador entra após a medição única de `agora/hoje`, com chamada depois de `cnb`, em `app/chamados/management/commands/vigiar_fio_morto.py:183-207`. Publicar `batida_sem_toque` em `esperado` e `censo`, `toque_sem_batida` em `censo` e os motivos agregados no carimbo. Manter os grupos de alarme existentes (`:87-88,107-113,277-319`).
- O ESTADO enumera automaticamente divergências do carimbo e mostra somente valores diferentes do esperado, na próxima geração após a medição matinal. `bin/fio_estado.py:121-126,191-194`, `bin/gerar_estado.py:237-243`, `app/config/crons.py:1888-1890`.
- Marco pela data `applied` da migration, inclusive livro vazio, conforme `app/chamados/models.py:5114-5120`. Primeira linha mascara falhas anteriores. A diferença entre migration e ativação efetiva é [nao verificado].
- Recortar ontem civil por criação e chegada. Comparar mesma pessoa e hora interpretada do aparelho, independentemente de tipo/hora efetivos. Buscar também livros anteriores, pois retransmissão deduplicada pode chegar dias depois. Alternativa por proximidade de chegada anterior à criação. `app/api/hora_do_aparelho.py:98-122`, `app/api/views_core.py:674`, `app/api/views.py:690`, `app/ponto/models.py:80-84`.
- Hora normalizada adicional permite `Exists` e índices, conservando texto original. Proposta [nao verificado]. Confirmação web tardia pode escapar da proximidade, pois usa `agora` e não grava `timestamp_dispositivo`. `app/ponto/views.py:337-351`, `app/ponto/services/triagem_batida.py:721-733`.
- Motivos informativos por lote: possível duplicata de mesmo tipo, colisão com oposta e situação cadastral atual. A exceção do marco próprio impede inferir colisão definitiva. `app/api/views_core.py:533-550`, `app/ponto/services/triagem_batida.py:689-695`, `app/ponto/registro_batida.py:67-77,124-157`, `app/colaboradores/models.py:325`. Histórico exato da recusa [nao verificado].
- Web sempre grava canal PWA na ausência de `device_id`. Admin somente leitura, importador desativado. Command com canal fora das portas é exclusivo da sombra e reverte amostra. `app/ponto/registro_batida.py:83-91`, `app/ponto/admin.py:11-15`, `app/ponto/views.py:62-75`, `app/ponto/management/commands/medir_p95_juiz_unico.py:26-32,88-98`. Sincronização externa Nexti [nao verificado].
- Após sete dias completos, recalcular total acumulado e publicar no carimbo. A sessão registra AVISO no topo do RELATO, conforme exemplos `app/docs/RELATO.md:4-10` e `app/docs/CORTES.md:4326`. Entrega automatizada [nao verificado].
- Atualizar igualdade integral de censo e esperado em `app/chamados/tests/test_o261_vigia_fio.py:951-995`; grupos de alarme ficam conforme `:845-872`. Dublar novo contador em `app/core/tests/test_fio_mudo_placar.py:118-150` e `app/chamados/tests/test_e4a2_c5_memoria.py:125-136`, que executa `handle` isolado. Provar informativo sem esperado, anonimato, marco vazio e retrospectiva.
- Estimativa de 40–50 linhas do contador, 8–12 de integração, 10–15 de ajuste dos selos, além dos testes específicos [nao verificado]. [nao verificado]

## 01/01 11:46 · sessao de139aabcb23 · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: dossiê curto de construção | onde: .claude/skills/fila-e-dossie/SKILL.md:34

**a) Conferência item por item**

1. Verde. Capturar antes das recusas preserva a L-030 e suas exceções vigentes. `app/docs/LEIS.md:78`
2. Verde. Deduplicação e confirmação única respeitam o corte literal e o fluxo do navegador. `app/ponto/views.py:337`
3. Verde. Escritor único, proteção no banco e apuração preservada atendem às L-007 e L-025. `app/docs/LEIS.md:65,76`
4. Verde. Isolar a falha do livro é coerente com a proteção da batida. `app/core/observ.py:129`
5. Verde. O vigia pode publicar ambas as contagens sem novo juiz ou cron. `.claude/skills/crons-e-tabuleiro/SKILL.md:16`
6. Verde. Contrato das partes seguintes somente em leitura, conforme o aval fornecido (`x_1_aval.txt:10`, anexo). [nao verificado]
7. Verde. Registro da tela e retirada futura do importador, cuja página já está desativada. `app/ponto/views.py:61`

**b) Teto e vez.** Leitura correta. 200 linhas de produto, 320 de teste, incluindo migration, duas voltas e exatamente os cinco bloqueadores enumerados. Guardar com AVISO se não fechar. A precedência das telas e o adiamento das outras peças estão expressos no aval (`x_1_aval.txt:12-15`, anexo). [nao verificado]

**c) Proteção no banco.** Há molde parcial em `app/colaboradores/migrations/0061_contas_e_setores.py:61-87`. O gatilho `concessao_fixa` recusa todo DELETE e alterações dos campos protegidos. A instalação usa `RunSQL` na linha 286. Tabela integralmente imutável [nao verificado].

**d) Erro engolido e custo**

- `registrar_engolido` registra ERROR e incrementa o contador em `app/core/observ.py:73-83`. As duas APIs já o utilizam em `app/api/views_core.py:771` e `app/api/views.py:787`.
- Sim, SAVEPOINT e RELEASE contam como duas consultas pelo critério vigente. Uma inserção isolada consumiria a terceira. Há exceção nominal para outra obra, inaplicável automaticamente aqui. `app/ponto/tests/test_selo_chokepoint_escrita.py:110,124`

**e) Vigia.** Cabe. A primeira contagem entra em `censo` e `esperado`, fora das listas de alarme. A informativa entra somente no carimbo. O ESTADO já percorre genericamente as diferenças. `app/chamados/management/commands/vigiar_fio_morto.py:288-308`, `bin/fio_estado.py:125-126,191-195`

**Observações que não seguram**

1. O dossiê curto deve incluir contrato de entrada, matriz RED, padrão nomeado e cruzamento de arquivos em voo. `.claude/skills/fila-e-dossie/SKILL.md:34`
2. O espelho precisará considerar o livro cru na fatia futura, conforme a L-025. `app/docs/LEIS.md:76`
3. Incluir no acompanhamento após o pouso o primeiro dia inteiro com contagem zero, além do AVISO de sete dias (`x_1_aval.txt:17`, anexo). [nao verificado]
4. Anexos físicos, hash Git, situação atual das vagas e disponibilidade do c74 [nao verificado].

Todos os sete itens seguem.

## 01/01 11:41 · sessao 582ac6fb52c3 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e suíte | onde: app/ponto/calculador/ajustes_semanais.py:87

### Entrega

- **N-1.** Corte único em `CORTE_MINUTOS`, aplicado ao excedente bruto e aos trechos. `app/ponto/calculador/ajustes_semanais.py:14,88,94`
- **N-2.** PR000573 com trabalho noturno publica `ja_pago_conhecido=None`. `app/ponto/calculador/ajustes_semanais.py:60,85`
- **N-3.** Restaurada a carga integral das marcas e da última batida. `agora` determina o encerramento. `app/ponto/calculador/dia_e_pares.py:79,86,107`
- **N-4.** Preservadas a consulta de escala certa e sua memória. A convenção continua carregada por empresa. `app/ponto/calculador/dia_e_pares.py:95,102–105`, `app/ponto/management/commands/diff_calculador.py:86`

### Teto medido

| Arquivo | Linhas inseridas |
|---|---:|
| ajustes_semanais.py | 7 |
| dia_e_pares.py | 2 |
| **Produto** | **9/12** |
| test_v3_ajustes_semanais.py | **18/18** |

### REDs escritos

| Caso | Motivo esperado na BASE |
|---|---|
| Origem | Excedente positivo por poeira numérica. `test_v3_ajustes_semanais.py:41–46` |
| Um segundo adicional | Controle de fronteira contra corte excessivo. Deve passar também na BASE. `test_v3_ajustes_semanais.py:42–46` |
| PR000573 com cotas noturnas | Subtotal conhecido publicado em unidade indeterminada. `test_v3_ajustes_semanais.py:111` | [nao verificado]
| Saída posterior a `agora` | Par aberto e última marca truncada. Teste pela carga real. `test_v3_ajustes_semanais.py:129–135` | [nao verificado]

### Cinco defeitos para plantar

| Arquivo e linha | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `ajustes_semanais.py:88–89` | Apagar `if bruto < CORTE_MINUTOS:` e seu `bruto = 0` | `test_resto_de_conta_e_segundo_real`, zero |
| `ajustes_semanais.py:14` | `CORTE_MINUTOS = 1e-7` → `CORTE_MINUTOS = 1` | Mesmo teste, um segundo | [nao verificado]
| `ajustes_semanais.py:85` | `ja_pago_conhecido=None if noite_sem_cadastro else pago` → `ja_pago_conhecido=pago` | `test_B15_a_B18_duvida_pausa_noturno_ciclo` |
| `dia_e_pares.py:79` | Acrescentar `.filter(timestamp__lte=agora)` à consulta das marcas | `test_carga_preserva_marcas_e_ultima_apos_agora` |
| `dia_e_pares.py:86` | Trocar `ultimas = ultimas_batidas_apuraveis(ids)` pela agregação da BASE com `timestamp__lte=agora` e `Max('timestamp')`, restaurando o import de `Max` | Mesmo teste, última marca | [nao verificado]

Diferença conferida com `git diff --numstat HEAD` e `git diff --check HEAD`. Sintaxe dos três arquivos analisada via AST. REDs, mutantes e suíte **[nao verificado]**, conforme o rito da sessão. [nao verificado]

LEI-AKITA: origem=app/ponto/calculador/ajustes_semanais.py:87, testemunha=cotas e carga do cadastro, RED=test_v3_ajustes_semanais.py:41, quem-mais-le=diff_calculador.py:112, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 01/01 11:39 · sessao f1efa0ab15ad · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 10 | proximo: aplicar o limite do aval e guardar com AVISO | onde: bin/prova_pistas.sh:8

**Bloqueios**

1. Pasta com espaço: `2>$log.pede` gera redirecionamento ambíguo e impede o pedido. Há outros caminhos sem aspas, inclusive na coleta. Uma cura válida pode sair vermelha. `bin/prova_pistas.sh:8-11`, `bin/prova_p2.sh:1-2`.
2. Duas chamadas simultâneas passam pela recusa de `r.rc` ausente. Disputam os mesmos `.v`, logs e recibos, podendo misturar vereditos ou sobrescrever um `rc=9`. `bin/prova.sh:14-17,25-34`.

**Pronto e proibido**

- Histórico: o anexo informa 21 pastas equivalentes e três recusadas corretamente. `x_8_pastas_antigas.txt:1-4`.
- Recusas de pasta, título, arquivos ausentes, lista vazia, sem cura e recibo existente estão implementadas antes dos traps. `bin/prova.sh:3-18`.
- Em pasta comum, nenhuma pista aceitando produz `p2rc=71` e recibo vermelho. `bin/prova.sh:27-34`, `bin/prova_pistas.sh:10`.
- Os formatos servem aos leitores existentes. `bin/rc_sem_colher.py:219-221`, `bin/acorda.py:82`.
- A peça apresentada não altera os arquivos proibidos, `app/` ou bibliotecas antigas de logs. `x_1_peca.patch:1`.
- Sem orquestrador, cron, unidade, hook, banco, opção nova ou `eval` no código entregue. `bin/prova.sh:3-34`.
- Teto: 53/60 linhas brutas de ferramenta, mesmo sem descontar reaproveitamento, e 84/90 de teste. `x_2_construtor.md:22`, `bin/tests/test_prova.sh:84`.
- Tempo informado de 5,672 segundos, com SSH falso e Git temporário. `x_2_construtor.md:19`, `bin/tests/test_prova.sh:11-48`.

**Bibliotecas, nomes e caminhos**

- Casa pelo Git: correto para worktree convencional. A trava aponta para o repositório principal. `bin/prova.sh:19-21`, `bin/prova_pistas.sh:6`.
- `>>` conserva conteúdo e usa o mesmo arquivo de trava. `bin/prova_pistas.sh:6`, `bin/tests/test_prova.sh:58-59`.
- `sleep` pelo PATH é a adaptação autorizada. `bin/prova_pistas.sh:8-9`.
- `cabe` conserva exatamente o teto do lançador r_f8k, oito pedidos e folga de três núcleos. `x_6_lancador_antigo.sh:5`, `bin/prova_pistas.sh:3`.
- Sem colisão encontrada entre variáveis da receita e de recursos. `bin/prova.sh:15-24`, `bin/recursos.sh:39-99,229-236`.
- Pasta relativa comum e título contendo aspas ou cifrão literal são preservados pelas aspas. `bin/prova.sh:7-8,26`, `bin/prova_pistas.sh:15`.

**Teste e skill** [nao verificado]

- Verde cobra árvores, rótulos, paralelo, fotos e placar. Segunda pista cobra ordem, coleta e trava. `bin/tests/test_prova.sh:50-59`.
- Passa, errado, recusa, cheia e peso cobram os respectivos vereditos. `bin/tests/test_prova.sh:60-69`.
- TERM cobra saída 9 e recibo. As recusas cobram ausência de chamadas e preservação do recibo existente. `bin/tests/test_prova.sh:70-83`.
- Todos os 16 casos chamam a receita. Os 12 defeitos plantados ficaram vermelhos no dado fornecido. `bin/tests/test_prova.sh:50-84`, `x_5_placar.txt:1-13`.
- Skill no lugar correto, fora do comando canônico. SHA256 da linha conferido e igual à referência ordenada. `.claude/skills/suite-e-pistas/SKILL.md:29`, `bin/tests/claude_md_linhas.ref:221`.

**Fila**

1. Histórico não explicita comparação do paralelo nem comprova seleção das pastas mais novas. `x_8_pastas_antigas.txt:1-4`.
2. Três primeiras provas reais após o pouso. [nao verificado] [nao verificado]
3. Cópia sem metadados Git para conferir independentemente todo o diff contra a base. [nao verificado]
4. Igualdade literal de `p2espera` com a biblioteca histórica não fornecida. [nao verificado]
5. TERM deixa filhos vivos, inclusive aguardando pista ou mantendo a vez durante o pedido. Comportamento herdado. `bin/prova.sh:18,30`, `bin/prova_pistas.sh:6-9`.
6. INT e HUP não são exercitados pelo teste. `bin/prova.sh:18`, `bin/tests/test_prova.sh:70-73`.
7. Cheia e peso podem passar sem demonstrar que houve consulta de estado ou ping. `bin/tests/test_prova.sh:65-69`.
8. Lista sem quebra final perde a última linha, defeito herdado. `bin/prova.sh:30-33`.
9. Nome com ponto permanece usado como expressão regular. `bin/prova.sh:32`.
10. Literal original do item 9 do dossiê não fornecido para comparação. [nao verificado]

## 01/01 11:30 · sessao da8598af11d8 · O280 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir e plantar os quatro defeitos | onde: app/ponto/calculador/ajustes_semanais.py:85

**Bloqueios**

1. **Poeira numérica.** Cinco dias de 504 minutos, com variações nas saídas de +216, −297, +202, +25 e −146 segundos, somam exatamente 2.520 pela regra. A conta flutuante produz 2.520,0000000000005. O excedente publicado fica positivo. O corte de `1e-7` protege os trechos, mas deixa o excedente errado. `app/ponto/calculador/ajustes_semanais.py:77–101`
2. **S-9. Número em unidade indeterminada.** Uma cota noturna de 60 minutos físicos da PR000573 pode entrar como 68,571 em `ja_pago_conhecido`, mesmo quando a semana declara indisponível o fator correto. `app/ponto/calculador/ajustes_semanais.py:22–29,59–83`
3. **S-12. Consultas adicionais por pessoa.** Na competência 02/2027, uma folga trabalhada entre 18 e 20/01 passa a chamar `escala_certa_no_dia`. Há consultas por colaborador e competência anterior, além da consulta adicional da convenção. O teto de uma por empresa pode ser ultrapassado. `app/ponto/calculador/dia_e_pares.py:111–114`, `app/escala/services/escala_certa.py:31–42`
4. **Regressão das fatias anteriores.** Uma saída registrada para depois de `agora`, dentro da competência, antes alimentava o pareamento. Agora desaparece. A resposta diária do comando pode passar de par completo a aberto. `app/ponto/calculador/dia_e_pares.py:80–95`, `app/ponto/management/commands/diff_calculador.py:92–104`

**B01 a B18, refeitos pela regra**

- B01: 5 × 480 + 240 = 2.640. Extra semanal zero.
- B02: 2.645 − 2.640 − 5 tolerados = zero.
- B03: 2.646 − 2.640 − 6 pagos = zero.
- B04: 2.650 − 2.640 − 10 tolerados = zero.
- B05: 2.651 − 2.640 − 11 pagos = zero. Os cinco conferem com `app/ponto/tests/test_v3_ajustes_semanais.py:37–44`
- B06: 5 × 528 + 60 = 2.700. Excedente 180, pago 60, semanal 120. `app/ponto/tests/test_v3_ajustes_semanais.py:46–49`
- B07: 2.640 + 120 = 2.760. Excedente 240, folga paga 120, semanal 120, sexta das 15:48 às 17:48. `app/ponto/tests/test_v3_ajustes_semanais.py:50–53`
- B08: 540 + 570 + 480 + 480 + 300 = 2.370. Pagos 450. Excedente e semanal zero. `app/ponto/tests/test_v3_ajustes_semanais.py:54–57`
- B09: 2.700 − 2.520 = 180. Domingo 24/01 pertence a fevereiro no corte 21 e a janeiro no corte 25. `app/ponto/janelas.py:22–33`, `app/ponto/tests/test_v3_ajustes_semanais.py:60–65`
- B10: (2 × 2.640 + 5 × 2.520)/7 = 2.554,2857. Limite 2.554, extra 146. `app/ponto/tests/test_v3_ajustes_semanais.py:66–67`
- B11: 2 × 540 + 3 × 510 = 2.610. Extra 90. `app/ponto/tests/test_v3_ajustes_semanais.py:68–70`
- B12: 3 × 528 = 1.584. Limite inteiro 2.520, extra zero. `app/ponto/tests/test_v3_ajustes_semanais.py:71–73`
- B15: quarta aberta, semana indeterminada, 60 conhecidos na segunda. `app/ponto/tests/test_v3_ajustes_semanais.py:84–87`
- B16: 5 × 504 + 60 = 2.580. Indenizados 60, semanal zero. `app/ponto/tests/test_v3_ajustes_semanais.py:76–79`
- B17: 2 × (60 + 360 × 8/7) + 1.800 = 2.742,857. Extra 222,857 diurna no sábado. Duas cotas noturnas de 60 físicos consomem 137,143 legais, restando 85,714. `app/ponto/tests/test_v3_ajustes_semanais.py:88–101`
- B18: 4 × 660 = 2.640. Ciclo excluído, resposta indeterminada com causa. `app/ponto/tests/test_v3_ajustes_semanais.py:102–103`

**Seis casos adicionais, por inspeção**

- Extra recusada na sexta: 2.700 trabalhados, nenhum pago, excedente 180, autorizado zero pela decisão da sexta. Confere. `app/ponto/calculador/ajustes_semanais.py:85–96`
- Folga de 120 sem decisão sobre semana normal de 2.640: excedente 240, pendentes 120, autorizados 120. Confere. `app/ponto/calculador/he_diaria.py:93–94`, `app/ponto/calculador/ajustes_semanais.py:89–98`
- Jornada 21:30–05:00 com 60 indenizados: 30 diurnos + 30 noturnos = 64,286 legais deduzidos. Confere. `app/ponto/calculador/he_diaria.py:25–33`, `app/ponto/calculador/ajustes_semanais.py:16–29`
- Dois dias entregues fora de ordem, restando 90: prevalece o trecho de fim mais recente. Se terminar às 01:00 inteiramente na noite, o corte começa às 23:41:15. Confere. `app/ponto/calculador/ajustes_semanais.py:89–94`
- Uma falta encerrada em semana de 5 × 528: trabalho 2.112, extra zero. Confere. `app/ponto/calculador/ajustes_semanais.py:63–68,85`
- Trabalho 2.580, dos quais 180 pagos pela folga: excedente 60, semanal zero. Confere. `app/ponto/calculador/ajustes_semanais.py:85–90`

**Demais conferências**

- A média recebe cargas inteiras e arredonda uma vez. A poeira está na soma do realizado. `app/core/models.py:195`, `app/ponto/calculador/ajustes_semanais.py:45–46,77`
- Cotas, pausa e tolerância usam o mesmo fator diário. A união dos trechos físicos evita reconverter o valor legal da cota e descontar sobreposições duas vezes. `app/ponto/calculador/ajustes_semanais.py:20–29`
- Os trechos representam autorizados, pendentes e recusados. O corte é pelo fim absoluto, separado na fronteira noturna. A soma respeita o saldo, dentro da precisão do corte. `app/ponto/calculador/ajustes_semanais.py:89–96`
- Existe uma decisão por colaborador e dia, garantida por restrição. Todos os blocos recebem a mesma decisão. Sem decisão, há pendência. Sem célula, a classificação carregada continua disponível. `app/ponto/models.py:1411–1415`, `app/ponto/calculador/pausa_janela.py:58–62,129–130`
- Sem `agora`, o caminho anterior é preservado. Com `agora`, usa o juiz da casa acrescido de guarda civil e exceções. Folga passada sem marca e dia passado sem vínculo encerram. Hoje e futuro ficam abertos, inclusive quando o turno de hoje já terminou. `app/ponto/calculador/dia_e_pares.py:80–95,115–126`, `app/ponto/turnos.py:2208–2225`
- Dias anteriores à competência aparecem nas saídas diárias. A resposta semanal pertence à competência do domingo. `app/ponto/management/commands/diff_calculador.py:83–104`, `app/ponto/calculador/ajustes_semanais.py:38–42`
- O sindicato é resolvido pela praça do vínculo do dia e pela vigência. `app/ponto/management/commands/diff_calculador.py:107–111`, `app/core/regua_cct.py:276–294`
- A função pura tem teste de zero consultas em uma chamada e trinta repetições. `app/ponto/tests/test_v3_ajustes_semanais.py:110–112`
- O placar fornecido registra seis curas verdes e 18 defeitos mortos, todos com teste identificado. `x_5_placar.txt:1–24` (anexo) [nao verificado]
- S-13 presente, inclusive apelidos transitivos e censo temporal. `app/ponto/tests/test_s5b_porta_unica.py:68,97`, `app/core/tests/test_medida_turno_do_par.py:419`
- Teto pelo patch fornecido: **174/175 de produto e 124/124 de testes**, incluindo o dublê. Nenhum arquivo expressamente proibido aparece no patch. `x_1_peca.patch` (anexo) [nao verificado]

**Fila**

1. Contagem contra o pai [nao verificado]. A cópia disponível não possui metadados Git.
2. Consultas medidas na cadeia completa com uma e 30 pessoas [nao verificado].
3. RED na BASE e motivo interno dos dois mutantes mortos por erro [nao verificado].
4. Medida de produção das 174 pessoas e igualdade da folha paga [nao verificado].

## 01/01 11:21 · sessao cea7467a470a · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: verificação do Code e opus final com APROVA-DIFF | onde: bin/tests/test_prova.sh:84

Construção entregue na cópia, sem commit. [nao verificado]

**R-1 a R-8**

- **R-1:** execução em segundo plano, fotos descartáveis, paralelismo 3/1 e formatos de veredito preservados. `bin/prova.sh:25-34`
- **R-2:** recusas anteriores aos traps, incluindo `r.rc` vazio. `bin/prova.sh:3-14`
- **R-3:** TERM, INT e HUP saem por 9. EXIT grava o recibo de morte quando necessário. `bin/prova.sh:17-18`
- **R-4:** bibliotecas recortadas com `cabe` de r_f8k e somente `p2espera` de x_6. As três adaptações são caminho da casa dinâmico, abertura da vez com `>>` e `sleep` pelo PATH. `bin/prova_pistas.sh:3-15`, `bin/prova_p2.sh:1-2`
- **R-5:** casa resolvida pelo Git common dir, ordem `pista pista3` e trava compartilhada. `bin/prova.sh:16-24`, `bin/prova_pistas.sh:6`
- **R-6:** receita limitada à execução e ao veredito. Permanecem os defeitos herdados da lista sem quebra final e do ponto no nome usado como regex. `bin/prova.sh:30-34`
- **R-7:** linha literal do dossiê incorporada à skill e hash acrescentado à referência. `.claude/skills/suite-e-pistas/SKILL.md:29`, `bin/tests/claude_md_linhas.ref:221`
- **R-8:** selo com repositório próprio, worktree, pista falsa, árvores esperadas independentes e 16 casos. `bin/tests/test_prova.sh:6-84`

**RED e medições locais**

- RED anterior à construção observado — `FALHA -- receita ausente`. `bin/tests/test_prova.sh:16`
- Versão final — **16 casos passaram em 5,672 s**. `bin/tests/test_prova.sh:84`
- Selo das regras preservadas passou, com 945 linhas congeladas. `bin/tests/test_claude_md_regras_preservadas.sh:225`

**Teto**

| Arquivo | Linhas novas | Isentas |
|---|---:|---:|
| `bin/prova.sh` | 34 | 0 |
| `bin/prova_pistas.sh` | 15 | 9 |
| `bin/prova_p2.sh` | 2 | 2 |
| Skill e referência | 2 | 0 |
| **Ferramenta** | **53** | **11** |
| `bin/tests/test_prova.sh` | **84** | 0 |

Ferramenta **42/60**. Teste **84/90**. [nao verificado]

Linhas idênticas trazidas de x_5 — 7, 8, 10 e 13–18, correspondentes a `bin/prova_pistas.sh:4-15`. De x_6 — 3–4, correspondentes a `bin/prova_p2.sh:1-2`. Arquivos novos contados com `git diff --no-index`, pois continuam sem staging.

**Oito defeitos para plantar**

Nas cópias temporárias, os oito produziram saída 1 pelo caso indicado. A certificação cabe ao verificador.

1. **Omitir patch** — trocar `[ "$3" = - ] || GIT_INDEX_FILE=$I git apply --cached "$3" || { rm -f $I; return 1; }` por `:`. `bin/prova_pistas.sh:14`. Cai a comparação de árvores. `bin/tests/test_prova.sh:51`
2. **Paralelo errado** — trocar `&& echo 3 || echo 1` por `&& echo 1 || echo 1`. `bin/prova.sh:27`. Cai a comparação de pedidos. `bin/tests/test_prova.sh:51`
3. **Perder label** — trocar `--only "$@"` por `--only "$1"`. `bin/prova_pistas.sh:8`. Cai o pedido de d1. `bin/tests/test_prova.sh:51`
4. **Retirar folga de três núcleos** — trocar `-le $((n - 3))` por `-le "$n"`. `bin/prova_pistas.sh:3`. Cai o caso peso. `bin/tests/test_prova.sh:66`
5. **Aceitar falha de teste errado** — apagar `&& ! grep -q 'certo=NAO' "$PROVA_PASTA/$n.v"`. `bin/prova.sh:32`. Cai o caso errado. `bin/tests/test_prova.sh:62`
6. **Perder 71** — trocar `P2RC=71;` por `P2RC=0;`. `bin/prova.sh:27`. Cai a recusa das pistas. `bin/tests/test_prova.sh:66`
7. **Reabrir prova concluída** — trocar `[ ! -e "$PROVA_PASTA/r.rc" ] && [ ! -L "$PROVA_PASTA/r.rc" ] || recusa 'r.rc ja existe'` por `:`. `bin/prova.sh:14`. Cai a recusa do recibo existente. `bin/tests/test_prova.sh:74-79`
8. **Retirar recibo de morte** — trocar `trap '[ -s "$PROVA_PASTA/r.rc" ] || echo "rc=9 lancador saiu sem veredito $(date +%H:%M:%S)" > "$PROVA_PASTA/r.rc"' EXIT` por `:`. `bin/prova.sh:17`. Cai o caso TERM. `bin/tests/test_prova.sh:73`

**Ficou sem prova**

- Equivalência histórica das 20 pastas e primeiras três provas reais. Os respectivos recibos históricos não foram fornecidos. [nao verificado]
- INT e HUP em execução, suite integral do comboio e certificação independente. [nao verificado] [nao verificado]

LEI-AKITA: origem=bin/prova.sh, testemunha=r.rc e placar.txt, RED=bin/tests/test_prova.sh, quem-mais-le=bin/rc_sem_colher.py:219 e bin/acorda.py:81 e lançadores dos verificadores, juizes novos=0, padrao=n/a (instrumento).

**Perguntas de lei: 0.**

## 01/01 11:12 · sessao b99e6cacfea9 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/ponto/calculador/lavratura_dia.py:61

### N-1 a N-5

- **N-1.** Aplicada a limpeza a nove casas na origem de `saldo`, `disponivel`, `extra`, `residuo` e `tolerado`, preservando as frações não nulas. `lavratura_dia.py:61,88,91,93,99`. [nao verificado]
- **N-2.** Corrigi a proposta de x_3 porque o `residuo` ainda chegava com poeira às comparações de sinal. A quinta limpeza cobre esse caminho. `lavratura_dia.py:93,95,98`.
- **N-3.** Corte de um segundo preservado integralmente. `lavratura_dia.py:100-103`.
- **N-4.** Dois casos acrescentados à tabela, com conferência explícita do furo antes das demais respostas. `test_v3_lavratura_dia.py:82-86,111`.
- **N-5.** Todos os casos e gabaritos anteriores preservados no diff. Igualdade na suíte [nao verificado]. [nao verificado]

### Contas à mão

**Caso A — furo falso de origem**

- Trabalho = 43min25s + 98min52s + 337min43s = **480 minutos**.
- Variações absolutas = 25s + 8s + 17s = 50s, dentro da tolerância.
- BASE calcula trabalho `479.99999999999994` e saldo `5.684341886080802e-14`.
- BASE responde descoberto `0`, pontas `None`, furo `True`.
- Cura responde descoberto `0`, pontas `0`, furo `False`. Realizado inteiro 478, abono, falta, crédito, extra e tolerado zero.

`test_v3_lavratura_dia.py:82-83`; `lavratura_dia.py:60-61,84-85,102-107`; `app/ponto/turnos.py:602-603`.

**Caso B — furo verdadeiro**

- Trabalho = 49min + 99min + 331min59s = **479min59s**.
- Variações absolutas = 6min + 6min01s = 12min01s, acima da tolerância.
- Saldo e descoberto = 1s, representado por `0.01666666666665151` minuto.
- Realizado inteiro 479. Abono, falta, crédito, extra e tolerado zero. Pontas indeterminadas pela justificativa pendente.
- BASE e cura respondem furo `True`.

`test_v3_lavratura_dia.py:84-86`; `lavratura_dia.py:84-85,92-107`; `pontualidade.py:164-173`.

### Lista integral de x_3

Numeração após o diff. A indicação “inteiro, não precisa” inclui durações cujo zero é exato, mesmo quando seu valor positivo é fracionário.

| Lugar | Cobertura |
|---|---|
| lavratura_dia.py:21 — cobertura | inteiro, não precisa |
| lavratura_dia.py:22 — cobertura | inteiro, não precisa |
| lavratura_dia.py:57 — devido | inteiro, não precisa |
| lavratura_dia.py:60 — saldo | arredondado em 61 |
| lavratura_dia.py:73 — previsto | inteiro, não precisa |
| lavratura_dia.py:73 — trabalho | inteiro, não precisa |
| lavratura_dia.py:82 — previsto | inteiro, não precisa |
| lavratura_dia.py:84 — saldo | arredondado em 61 |
| lavratura_dia.py:87 — disponível | arredondado em 88 |
| lavratura_dia.py:87 — falta | inteiro, não precisa |
| lavratura_dia.py:87 — atraso | resultado arredondado em 88 |
| lavratura_dia.py:87 — antecipada | resultado arredondado em 88 |
| lavratura_dia.py:89 — crédito | inteiro, não precisa |
| lavratura_dia.py:90 — trabalho | inteiro, não precisa |
| lavratura_dia.py:92 — atraso | resultado arredondado em 93 |
| lavratura_dia.py:92 — antecipada | resultado arredondado em 93 |
| lavratura_dia.py:92 — extra | arredondado em 91 |
| lavratura_dia.py:95 — pontas toleradas | inteiro, não precisa |
| lavratura_dia.py:95 — resíduo | arredondado em 93 |
| lavratura_dia.py:98 — máximo | arredondado em 99 |
| lavratura_dia.py:98 — sinal do resíduo | arredondado em 93 |
| lavratura_dia.py:98 — mínimo | arredondado em 99 |
| lavratura_dia.py:104 — saldo | arredondado em 61 |
| lavratura_dia.py:104 — resto | arredondado em 102, pelo corte existente |
| lavratura_dia.py:105 — resto | arredondado em 102, pelo corte existente |
| lavratura_dia.py:107 — previsto | inteiro, não precisa |
| lavratura_dia.py:107 — descoberto | protegido pelo corte em 102 e pelo saldo em 61 |
| lavratura_dia.py:108 — tolerado | arredondado em 99 |
| lavratura_dia.py:110 — realizado | inteiro, não precisa |
| lavratura_dia.py:113 — falta | inteiro, não precisa |
| pontualidade.py:103 — delta positivo | inteiro, não precisa |
| pontualidade.py:105 — delta negativo | inteiro, não precisa |
| pontualidade.py:146 — teto | campo sem consumo na lavratura |
| pontualidade.py:152 — previsto | inteiro, não precisa |
| pontualidade.py:164 — parâmetros | inteiro, não precisa |
| pontualidade.py:173 — cobertura | inteiro, não precisa |
| pontualidade.py:177 — duração | inteiro, não precisa |
| pontualidade.py:179 — teto das pontas | resultados arredondados em lavratura_dia.py:88,93 |
| pontualidade.py:182 — antecipada | inteiro, não precisa neste ramo |
| cadastro.py:75 — previsto | inteiro, não precisa |
| cadastro.py:90 — cadastrado | inteiro, não precisa |

A guarda de crédito de x_3 foi preservada para proteger as frações legítimas do rateio. `lavratura_dia.py:88`; `pontualidade.py:182-185`.

### Quatro defeitos para plantar

**1. Poeira do saldo**

- Trecho `saldo = 0 if saldo is not None and round(saldo, 9) == 0 else saldo`
- Troca — remover a linha.
- Cai `poeira a`, furo `True` em vez de `False`. `lavratura_dia.py:61`; `test_v3_lavratura_dia.py:111`.

**2. Poeira da extra**

- Trecho `extra = 0 if extra is not None and round(extra, 9) == 0 else extra`
- Troca — remover a linha.
- Cai a conferência complementar de `poeira a`, que injeta a mesma sobra aritmética na cota HE50. Extra `5.684341886080802e-14` em vez de zero. `lavratura_dia.py:91`; `test_v3_lavratura_dia.py:115-119`.

**3. Uma casa decimal**

- Trecho `round(saldo, 9)`
- Troca — `round(saldo, 1)`.
- Cai `poeira b`. O segundo real desaparece do saldo e o furo fica falso. `lavratura_dia.py:61`; `test_v3_lavratura_dia.py:111`.

**4. Furo verdadeiro apagado**

- Trecho `furo = bool(previsto and not decidido and not encerramento and not isento_ponto(colab) and (descoberto != 0 or atraso is None or antecipada is None))`
- Troca — `furo = False`.
- Cai `poeira b`. `lavratura_dia.py:107`; `test_v3_lavratura_dia.py:111`.

Os quatro efeitos foram conferidos em memória na função isolada, com entradas aritméticas controladas. Certificação pelo Code [nao verificado].

### Teto e entrega

| Arquivo | Linhas acrescidas | Teto |
|---|---:|---:|
| `app/ponto/calculador/lavratura_dia.py` | 5 | 5 |
| `app/ponto/tests/test_v3_lavratura_dia.py` | 12 | 12 |

Diff entregue na cópia, sem commit. HEAD conferido na BASE solicitada. `git diff --check` limpo e nenhuma linha nova acima de 160 colunas. [nao verificado]

**Sem prova** — RED executado no Django, mutantes na bateria real, lint, suíte integral, igualdade financeira e APROVA-DIFF [nao verificado]. Os anexos foram lidos pelo conteúdo fornecido no brief. O registro do aval mais recente no CORTES da BASE [nao verificado]. [nao verificado]

## 01/01 11:10 · sessao bd74f3f840eb · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO e medir as duas rodadas | onde: app/core/tests/test_ia_operador.py:276

Diff entregue na cópia, dentro do teto e sem commit. [nao verificado]

## H-1 a H-8

| Regra | Entrega | Onde |
|---|---|---|
| H-1 | Nome parecido pede confirmação. Posto, horário e complementos da frase são considerados. | `app/core/intake_operador.py:128` |
| H-2 | Conferência dos primeiros nomes do cadastro inteiro, com pergunta genérica e as exceções previstas. | `app/core/intake_operador.py:265` |
| H-3 | Prévia começa com “Continuando com NOME” quando a pessoa vem da ação em curso. | `app/core/views_ia.py:541` |
| H-4 | Prévia apresenta entrada e saída quando existe horário único no cadastro. | `app/colaboradores/services/troca_pelo_chat.py:64` |
| H-5 | Leitura do mês relativo, inclusive na virada do ano. Dia inexistente pede esclarecimento. | `app/core/intake_operador.py:67` |
| H-6 | Preservados o leitor de escalas e o escritor da confirmação. | `app/core/intake_operador.py:169`, `app/core/views_ia.py:167` |
| H-7 | Conferência manual dos 100 pedidos fornecidos, resultado abaixo. | `app/core/intake_operador.py:135` |
| H-8 | REDs escritos antes da cura, incluindo os três casos de origem. | `app/core/tests/test_ia_operador.py:276`, `:312`, `:344`, `:393` |

## Conferência dos 100 pedidos

Mudanças previstas pela leitura individual das frases e do elenco fornecido.

| Pedido | Regra | Resultado previsto |
|---|---|---|
| 53 | H-1 | “Neide orn” pede escolha, mostrando P15. |
| 87 | H-1 | “Neide orn” pede escolha, mostrando P15. |

Ambos contam como certos pelo critério do aval. A previsão estática é de zero novas perguntas sem a pessoa correta. `app/core/intake_operador.py:153`, `:262`

Há nomes mascarados no elenco e faltam as chamadas individuais do modelo. A nota efetiva de pelo menos 95/100 nas duas rodadas permanece **[nao verificado]**.

## Teto

Contagem obtida por `git diff --numstat HEAD`.

| Arquivo | Linhas |
|---|---:|
| `app/core/intake_operador.py` | 52 |
| `app/core/views_ia.py` | 2 |
| `app/colaboradores/services/troca_pelo_chat.py` | 5 |
| **Produto** | **59/60** |
| `app/core/tests/test_ia_operador.py` | **77/80** |

Sintaxe Python e `git diff --check` conferidos. Linhas acrescentadas dentro de 160 colunas.

## Oito defeitos para plantar

Todos aguardam execução pela sessão.

| Nº | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| 1 | Remover `and ativos[0].get('palavras_exatas', 1)` — `intake_operador.py:262` | `test_nomes_e_situacoes` |
| 2 | Trocar a atribuição de `do_nome` por `do_nome = ditas` — `intake_operador.py:161` | `test_nome_com_posto_e_horario` |
| 3 | Remover o bloco `if fim < len(ps) and any(...)` que amplia o trecho do nome — `intake_operador.py:153` | `test_nome_cortado_com_trecho_menor_e_visibilidade` |
| 4 | Trocar `Colaborador.objects.values_list('nome', flat=True)` por `visiveis.values_list('nome', flat=True)` — `intake_operador.py:275` | `test_completa_ou_substitui_acao_aberta`, Joana invisível |
| 5 | Remover a atribuição que acrescenta `Continuando com` — `views_ia.py:542` | `test_completa_ou_substitui_acao_aberta` |
| 6 | Trocar a atribuição de `para` por `para = rotulo(te)` — `troca_pelo_chat.py:66` | `test_escala_horarios_e_linha` |
| 7 | Remover a conversão iniciada por `for m in reversed(list(re.finditer(...)))` — `intake_operador.py:68` | `test_regras_de_data_e_escala` |
| 8 | Remover `+ (' ' + mes[1] if mes else '')` — `intake_operador.py:110` | `test_mes_relativo_na_frase_e_previa` |

Duas expectativas existentes foram endurecidas conforme o aval. `jaoo da silva` e `da maria amanha`, quando Maria não foi identificada pelo modelo, passam a exigir a pergunta. `app/core/tests/test_ia_operador.py:281`, `:356`

## Provas pendentes

- Vermelho na BASE, motivo do RED, verde da cura e os oito mutantes **[nao verificado]**. [nao verificado]
- Suíte, duas notas e leitura final do opus **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/core/intake_operador.py:234, testemunha=cadastro e frase escrita, RED=app/core/tests/test_ia_operador.py:276, quem-mais-le=app/core/views_ia.py:483, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 01/01 11:05 · sessao 6ef9db52627a · O280 · leitura · origem=Code

RESUMO: lugares 41 | com poeira 16 | troca 5 linhas | proximo: construtor | onde: app/ponto/calculador/lavratura_dia.py:60

**1. Lista.** Contagem por expressão, agrupando as da mesma linha. Incluí conservadoramente toda a pontualidade e o cadastro. O recorte histórico exato da fatia está [nao verificado], pois a cópia veio sem histórico Git.

Arquivo:linha | comparação | origem | recebe poeira de zero? | efeito e cura
---|---|---|---|---
lavratura_dia.py:21 | `_cobertura(...)` | soma de interseções positivas | não | destino correto
lavratura_dia.py:22 | `_cobertura(...)` | idem | não | destino correto
lavratura_dia.py:57 | `intra.devido == 0` | cadastro e piso legal | não | nada
lavratura_dia.py:60 | `max(0, previsto-trabalho)` | subtração | sim | saldo falso, limpar na origem
lavratura_dia.py:72 | `previsto != 0` | cadastro | não | nada
lavratura_dia.py:72 | `trabalho != 0` | soma de trechos positivos | não | nada
lavratura_dia.py:81 | `previsto == 0` | cadastro | não | nada
lavratura_dia.py:83 | `saldo != 0` | saldo | sim | pontas indeterminadas, furo falso, cura em 60
lavratura_dia.py:86 | `max(0, saldo-...)` | subtração | sim | abono residual, limpar disponível
lavratura_dia.py:86 | `falta or 0` | previsto | não | nada
lavratura_dia.py:86 | `atraso or 0` | pontualidade | sim | sobra na conta
lavratura_dia.py:86 | `antecipada or 0` | pontualidade | sim | sobra na conta
lavratura_dia.py:87 | `credito == 0` | inteiros positivos e cobertura positiva | não | nada
lavratura_dia.py:88 | `trabalho == 0` | soma positiva | não | nada
lavratura_dia.py:89 | `atraso or 0` | pontualidade | sim | poeira no resíduo
lavratura_dia.py:89 | `antecipada or 0` | pontualidade | sim | poeira no resíduo
lavratura_dia.py:89 | `extra or 0` | soma de cotas | sim | limpar extra na origem
lavratura_dia.py:91 | `atraso == antecipada == 0` | pontas | não neste ramo | `p.tolerada` garante zeros, pontualidade.py:167–173
lavratura_dia.py:91 | `residuo >= 0` | identidade | sim | troca de ramo, neutralizada pelo corte do resto
lavratura_dia.py:94 | `max(0, min(...))` | variação e resíduo | sim | tolerado falso
lavratura_dia.py:94 | `residuo >= 0` | identidade | sim | sinal residual
lavratura_dia.py:94 | `min(0, max(...))` | variação e resíduo | sim | tolerado falso
lavratura_dia.py:99 | `saldo != 0` | saldo | sim | descoberto indeterminado, cura em 60
lavratura_dia.py:99 | `max(0, resto)` | resto | não, após 97 | protegido
lavratura_dia.py:100 | `resto < 0` | resto | não, após 97 | protegido
lavratura_dia.py:102 | `bool(previsto ...)` | cadastro | não | nada
lavratura_dia.py:102 | `descoberto != 0` | resto ou dúvida | não diretamente | protegido por 60 e 97
lavratura_dia.py:103 | `(tolerado, causa) ... if cond` | variação | sim | causa falsa, cura em 94
lavratura_dia.py:105 | `real.minutos or 0` | inteiro | não | turnos.py:768
lavratura_dia.py:108 | `True if falta` | previsto | não | nada
pontualidade.py:103 | `delta > 0` | diferença direta de instantes | não | zero exato
pontualidade.py:105 | `delta < 0` | idem | não | zero exato
pontualidade.py:146 | `max(0, previsto-real)` | subtração | sim | teto residual
pontualidade.py:152 | `not c.regua.previsto_min` | cadastro | não | nada
pontualidade.py:164 | `parametros.get(k) or REGUA_LEGAL[k]` | parâmetro | não | nada
pontualidade.py:173 | `max(0, b-a)` | cobertura | não para zero real | cobertura integral soma os mesmos trechos
pontualidade.py:177 | `0 < duracao` | cadastro | não | nada
pontualidade.py:179 | `max(0, previsto-real)` | subtração | sim | teto residual nas pontas
pontualidade.py:182 | `if antecipada` | pontas antes do rateio | não | zero exato
cadastro.py:75 | `previsto > 0` | cadastro | não | nada
cadastro.py:90 | `0 < cad` | cadastro | não | nada

Em dia_e_pares.py:58, `previsto` é booleano (turnos.py:73–90). Em diff_calculador.py:70–102, nenhuma comparação de minutos com zero.

**2–3. Nascimento e troca.** `trabalho` e `credito` somam durações positivas. `saldo`, `disponivel`, `abono`, `extra`, `residuo` e `tolerado` podem carregar sobra. As pontas também recebem o rateio de pontualidade.py:179–185. Conservar seus valores, pois os `or 0` preservam o número e o corte em lavratura_dia.py:97 protege a identidade. Cinco linhas propostas, preservando as frações genuínas:

- Antes de lavratura_dia.py:10: `def _sem_poeira(v): return 0 if v is not None and round(v, 9) == 0 else v`
- lavratura_dia.py:60: `saldo = max(0, _sem_poeira(previsto-trabalho)) if previsto is not None and trabalho is not None else None`
- Após lavratura_dia.py:86: `if not (p and p.credito): disponivel = _sem_poeira(disponivel)`
- lavratura_dia.py:88: `extra = 0 if trabalho == 0 else _sem_poeira(sum((n.he50_min, n.he100_min))) if n and None not in (n.he50_min, n.he100_min) else sem_medida`
- lavratura_dia.py:94: `tolerado = _sem_poeira(max(0, min(residuo, variacao)) if residuo >= 0 else min(0, max(residuo, variacao)))`

**4. Contraexemplo.** Um microssegundo vale 1,6667e-8 min (models.py:28). Porém o rateio pode produzir fração legítima menor. Conferi em Python, com crédito de 1 min e marcas `08:00:00.000001 08:43 09:13 11:02:59.000001 11:52 17:19`, abono de `2.525252576490722e-11`. Arredondar indiscriminadamente o disponível apagaria esse crédito. Daí a guarda da terceira linha (pontualidade.py:182–185; lavratura_dia.py:86–87).

O gabarito `segundos limite` exige exatamente trabalho `473.98333333333335` e descoberto `0.01666666666665151`. Arredondar todo o resíduo a nove casas quebraria a igualdade. Manter o corte de um segundo da BASE (test_v3_lavratura_dia.py:81; lavratura_dia.py:97).

**5. Testes, três linhas acrescidas à tabela existente** (test_v3_lavratura_dia.py:67–107). [nao verificado]

- `('poeira a','08:00 08:43:25 09:13 10:51:52 11:52 17:29:43','08:00 17:30 08:43 09:13',480,dict(decisao='nao'),[],[(DIA,'pendente')],(480,479.99999999999994,0,0,0,0,0,0,False),dict(realizado=478,extra=0,credito=0,falta_descoberta=False),{'decisão administrativa pendente':False}),`
- `('poeira b','08:00 08:43 09:13 10:52 11:52 17:19','08:00 17:30 08:43 09:13',480,dict(decisao='nao'),[],[(DIA,'pendente')],(480,469,0,0,None,None,11,0,True),dict(realizado=469,extra=0,credito=0,falta_descoberta=None),{'decisão administrativa pendente':True}),`
- Após a configuração do caso 4: `if caso.startswith('poeira '): c = c._replace(pausas=c.pausas+((time(10,52),time(11,52)),),regua=cadastro.Regua(480,90,90))`
- BASE a conferida por execução das funções puras extraídas da cópia: previsto 480, realizado 478, trabalho e conhecido `479.99999999999994`, pontas None, abono/falta/crédito/descoberto/tolerado/extra/noturnos/indenização zero, furo True, falta descoberta None. A troca põe pontas zero, furo False, falta descoberta False. BASE b: `43+99+327=469`, descoberto 11, acima da tolerância de 10. Demais campos conforme a tabela (lavratura_dia.py:105–111). Execução integral Django [nao verificado].

**6. Defeitos plantados.** Conferidos em memória: retirar limpeza do saldo → a fica vermelha; forçar furo False → b fica vermelha; retirar corte do resto → a volta a ter descoberto `5.684341886080802e-14` e furo True (lavratura_dia.py:60,97,102). Nenhum arquivo alterado. Suíte integral e aprovação final [nao verificado].

## 01/01 10:57 · sessao 5e49803f42f2 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: fechar o brief e o censo da fatia 10 | onde: CLAUDE.md:222 [nao verificado]

**a) Conferência individual**

- (1) Verde. B3 exige liberação do Ronald. A fatia 8 pode sair do c73 sem segurar as outras três. `.claude/skills/paradas-e-avais/SKILL.md:20`, anexo `x_1_aval.txt:4`.
- (2) Verde. O corte autoriza expressamente a última volta pela classe do defeito e emenda o teto anterior. `CLAUDE.md:222`, `app/docs/CORTES.md:5095`, anexo `x_1_aval.txt:5`.
- (3) Verde. A contagem informativa e o aviso mensal respeitam a saída simples autorizada pelo Ronald. `CLAUDE.md:270`, anexo `x_1_aval.txt:6`. [nao verificado]

**b) Tetos e condições**

- Fatia 10: uma volta, 5 linhas de produto e 12 de teste. Seguram os três pontos enumerados no aval. Se falhar, guarda com AVISO, sem PAREI. Anexo `x_1_aval.txt:5`. [nao verificado]
- Descartadas: uma volta, 15 linhas de produto e 25 de teste. Sem alarme ou cron novo. Aviso mensal e cura do push na fila. Anexo `x_1_aval.txt:6`. [nao verificado]
- O rito proposto confere com `CLAUDE.md:150`, `CLAUDE.md:175` e `.claude/skills/cura-e-selos/SKILL.md:51`.

**c) Competência, carimbo e ESTADO**

- `competencia_do_dia_entregue(dia, empresa, memo=None)` compõe a janela da empresa com o juiz K6. `app/chamados/services/vigia_fio.py:839`.
- Cabe no recorte por empresa e janela de competência, com exclusão em consulta das janelas entregues. Há precedente de leitura em lote do K6 em `app/chamados/services/tarefa_do_dia.py:640`. A função `descartadas(qs)` aceita o recorte. `app/api/hora_do_aparelho.py:156`.

**d) Horas**

- Reusar `JANELA_ATRASO_H = 48`. O recorte é estritamente `timestamp - timestamp_dispositivo > 48h`, excluindo relógio adiantado. `descartadas` conserva sua tolerância original de 0,05h. `app/api/hora_do_aparelho.py:63`, `app/api/hora_do_aparelho.py:174`.

**Observações para os briefs**

1. Aval novo lido pelo anexo. Ref guardada, código da fatia 10 e estado efetivo da produção [nao verificado].
2. Preservar B11 e a prova anterior do dinheiro, nas quatro competências, com mesmo banco e relógio, incluindo a medida de desempenho. `app/docs/CORTES.md:3934`, `app/docs/CORTES.md:5095`.
3. Fixar no brief qual dia governa o recorte quando aparelho e gravado atravessam a competência. `app/ponto/janelas.py:72`, `app/docs/LEIS.md:125`.
4. Há precedente de contador sem esperado. Nenhum selo geral exigindo esperado ou dono foi identificado [nao verificado]. O selo compara o dicionário inteiro do censo e precisa acompanhar a chave nova. `app/core/tests/test_fio_mudo_placar.py:292`, `app/chamados/tests/test_o261_vigia_fio.py:950`.
5. O ESTADO percorre automaticamente apenas os esperados divergentes. O contador informativo precisa de leitura explícita para aparecer inclusive quando zero, dentro do teto. `bin/fio_estado.py:125`, `bin/fio_estado.py:191`.

## 01/01 10:57 · sessao a2e94757c2a8 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/templates/colaboradores/detalhe.html:7

Construção entregue na cópia, sem commit. HEAD permanece em `366072e09f7182943f2bd09dfed79f3cf94043cf`.

## Entrega

| Decisão | Implementação | Onde |
|---|---|---|
| F-1 | Título da casa, subtítulo e Voltar. | `detalhe.html:7-15` |
| F-2 | Barra com Batidas, Nota e Mês, valores existentes, condições e cores aprovadas. | `services/detalhe.py:120-144` |
| F-3 | Pílulas estáticas, sem mãozinha, movimento ou sombra. | `detalhe.html:26-29` |
| F-4 | Seis quadros da casa, na ordem original, com duas `hx-table-modelo`. | `detalhe.html:35-175` |
| F-5 | Campos, botões e quebra de linha do período. | `detalhe.html:123-129` |
| F-6 | Cinco emojis substituídos por SVGs. | `services/detalhe.py:120-127`, `detalhe.html:69,156` |
| F-7 | Editar e Vincular condicionados a `editar_cadastro`, com retorno à ficha. | `views.py:567-569`, `detalhe.html:17-22` |
| F-8 | Carga e miolo do calendário e script do mapa preservados literalmente. | `detalhe.html:177-224` |
| F-9 | **21 estilos inline, dos 110 originais**, mais a regra local das pílulas. | `detalhe.html:18-200` |
| F-10 | Matriz de oito combinações, permissões, consultas e prova de navegador nas duas cascas. | `test_detalhe_caracterizacao.py:118-162`, `test_ficha_no_modelo.py:15-67` |

A miniatura da selfie passou de 28 para 22 px para acomodar a linha de 28 px. A geometria efetiva aguarda prova no navegador. `detalhe.html:152` [nao verificado]

## Teto

| Arquivo | Linhas entrantes |
|---|---:|
| `templates/colaboradores/detalhe.html` | 84 |
| `colaboradores/services/detalhe.py` | 28 |
| `colaboradores/views.py` | 3 |
| **Produto** | **115/130** |
| `test_detalhe_caracterizacao.py` | 63 |
| `test_ficha_no_modelo.py` (novo) | 67 |
| **Testes** | **130/130** | [nao verificado]

Maior linha entrante: **239 colunas**. Contagem pelo diff e pelas 67 linhas do arquivo novo.

## Dez defeitos para plantar

Abreviações dos testes abaixo: [nao verificado]

- **T1** `test_barra_nota_fechamento_e_zeros`, `test_detalhe_caracterizacao.py:118`.
- **T2** `test_botoes_e_volta_custam_zero_consultas`, `test_detalhe_caracterizacao.py:144`.
- **T3** `test_ficha_no_modelo`, `test_ficha_no_modelo.py:50`.

| # | Trecho literal | Troca | Teste esperado vermelho | [nao verificado]
|---:|---|---|---|
| 1 | `'numero': total_batidas` | `'numero': total_geo` | T1 |
| 2 | `quadros = [{'titulo': 'Batidas', 'itens': batidas}]` | Inserir antes `if not total_batidas: batidas.pop(0)` | T1 |
| 3 | `if total_ponto_fora > 0:` | `if total_ponto_fora >= 0:` | T1 |
| 4 | `if fechamento_360:` | Desindentar o bloco Mês para fora da condição de nota | T1 |
| 5 | `{% if score_360 %}` | `{% if score_360 or ausencias_360 %}` | T1 |
| 6 | `'amarelo' if fechamento_360.semanas_dsr_perdido > 0 else 'azul'` | `'amarelo'` | T1 |
| 7 | `{% if pode_editar_cadastro %}` | `{% if request.user.is_staff %}` | T2 |
| 8 | `{% next_para 'colaboradores:editar_colaborador' colaborador.pk %}` | `{% url 'colaboradores:editar_colaborador' colaborador.pk %}` | T2 e T3 |
| 9 | `cursor:default!important;` | Remover a declaração | T3 |
| 10 | `id="mapa" style="height:130px;"` | `id="mapa" style="height:0px;"` | T3 |

Execução dos mutantes: **[nao verificado]**.

## Provas pendentes

AST dos quatro arquivos Python, `git diff --check`, teto e preservação literal do miolo foram conferidos.

Conforme o brief, ficam para a sessão:

- RED na BASE, mutantes e suíte. [nao verificado]
- Igualdade da quantidade total de consultas com a BASE.
- Navegador nas oito combinações e fotos antes/depois.

Resultados de execução **[nao verificado]**. Os testes foram escritos antes da alteração do produto. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 01/01 10:54 · sessao d11c4112be66 · ENTRADA-LOTE24-0101 · leitura · origem=Code

RESUMO: achado | proximo: HX-AUTOR-MUDO-REGEX, RED pela AST | onde: app/chamados/tests/test_contract_autor_muda.py:53

**ENTRADA-LOTE24-0101 — 01/01/2027.** Conferidas as 16 linhas em `app/docs/BACKLOG.md`. O anexo separado, os logs, o banco e a confirmação Git do hash estão [nao verificado].
**Régua comum:** L-099 separa estrutura, cadastro e batida. Abaixo de 10 colaboradores, sem dinheiro errado exportado, cabe saída existente. `!` para motor v2, gravado exportado, escala ou vínculo. CLAUDE.md:193,255-283.
**Sondas propostas, somente leitura:** para cada competência `(m,a)` em `[(12,2026),(1,2027)]`, cada colaborador `c`, use `i,f=janela_competencia(c.empresa,m,a)`. `N(S)` significa contar colaboradores distintos e pares distintos `(colaborador_id,dia)`. app/folha/export.py:51. Todas as medidas atuais estão [nao medido]. Horários de produção ausentes estão [nao verificado].

**BO-DISPUTA:** estacionada após 25 voltas. Em 14/11, 19:27, I1–I4 falharam. O emissor procura disputa aberta e pode criar outra antes de formar perguntas. A RAIZ recebe a matriz como F1, depois da E3. Corte de 14/11 manda registrar e aguardar. Sonda de disputas abertas vazias: `DisputaSupervisao.objects.filter(colaborador=c,fechada_em__isnull=True,perguntas__isnull=True,chamado__celula__data__range=(i,f)).values_list('colaborador_id','chamado__celula__data').distinct()`. Sem célula, dia [nao verificado]. Teto 0. Autoriza abrir F1 da RAIZ? app/docs/CORTES.md:923,983; app/chamados/services/disputa_emissao.py:623,749; app/chamados/models.py:1987,3030.
**E1:** C17, 07–19 sem pausa, HE 0 e intra 60 se indenizável. C16, pausa 12–12:30, supressão 30 se devidos 60. C06, prorrogação conforme CCT cadastrada. Exemplos de regra, sem ocorrência atual comprovada. C17 teve 346 dias/136 colabs/181,62 h em setembro. Sonda candidata: `turnos_do_colab(c,i,f)`, turnos fechados, duração pelas `entrada.timestamp` e `saida.timestamp`, pausa pela soma de `intervalos_do_turno(t)`. Estratificar pausa zero, pausa 30 e turno noturno prorrogado com `regua_para(c,t.data_turno)['fonte']` de Vigilantes. N por classe. DP confirma as três respostas. Teto 0. Cruza O280 em intrajornada/noturno. app/docs/PROMPTS.md:1702; app/docs/LEIS.md:79-85; app/ponto/motor_calculo_v2.py:2126; app/ponto/turnos.py:499,1993; app/core/regua_cct.py:446.
**HX:** vivo. O selo aceita `p.materializada_por_id=None` como autor presente. Em 03/09 havia 94 carimbos sem dono, 87 de recusas. Sonda `N(PerguntaDisputa.objects.filter(colaborador=c,data_evento__range=(i,f),materializada_em__isnull=False,materializada_por__isnull=True).values_list('colaborador_id','data_evento'))`. Candidatos incluem autor posteriormente excluído. Teto proposto 1 volta de teste. Sem arquivo de escrita comum às guardadas identificado. app/chamados/tests/test_contract_autor_muda.py:1,25,53,63; app/chamados/models.py:4345.
**O121 A1:** absorvida pela O121, restante fechado 24/12. A porta distingue ato humano, TXT gerado e competência efetivamente trancada. Origem: col309, 24 células de 21/08–20/09, geradora encerrada em 20/08. Sonda `CelulaDia.objects.filter(colaborador=c,data__range=(i,f),origem='gerada',escala_geradora__isnull=False)` e `vinculo_cobre_a_data(cel.escala_geradora,cel.data)`, classificando pela `motivo_que_barra_ato_humano(c,cel.data)`. Teto 0, novo apply de vínculo/exportada exige `!`. app/docs/PROMPTS.md:1674; app/docs/BACKLOG.md:1419; app/docs/CORTES.md:1225,1855; app/ponto/portas/celula.py:255,287,493; app/escala/models.py:1978.
**BUG-8792:** escritor corrigido. Col699 tinha 2.160 min de cinco dias concentrados no primeiro. Em 19/12, setembro tinha 5 colabs/8 dias e demais zero. A falta decidida usa rateio comum, distinta do furo lavrado. Sonda `N((c.pk,d) for d in set(datas_falta_janela(c,i,f,empresa=c.empresa)) ^ set(DiaPago.objects.filter(colaborador=c,mes=m,ano=a,versao='motor',tipo='dia',horas_falta__gt=0).values_list('data',flat=True)))`. Candidatos para DP. Teto 0. app/docs/BACKLOG.md:1416; app/folha/export.py:196,239; app/ponto/services/fechamento.py:1177; app/ponto/models.py:320,358.
**O125:** gap antigo de sete pessoas. Em 13/12, 18:12, restavam 2 pessoas/2 dias, abaixo do gatilho de dez. BATIDA: executar futuramente `supra_juiz --empresa ID --ini i --fim f --dump` em dry-run e contar `FURO_SEM_COBRANCA`. CADASTRO: comparar pares CADASTRO do `e6_oraculo` com `dias_na_lista(lista(hoje=hoje,agora=agora))`. Reusar chamado e lista existentes. Teto 0. app/docs/BACKLOG.md:1431; app/ponto/management/commands/supra_juiz.py:195,250; app/escala/services/cadastro_realidade.py:1417; app/ponto/management/commands/e6_oraculo.py:100.
**O117:** colisão permanece. Caso de teste 24/08, 08–17, pausa 12–13: 480 min hoje contra 540 pela R4. Em 02/10, das 53.435 células, 20.317 sem marcos e zero trabalhavam. Sonda `CelulaDia.objects.filter(colaborador=c,data__range=(i,f),trabalha=True).filter(Q(dna__marcos=None)|Q(dna__isnull=True)|Q(dna__marcos__isnull=True))`, conferir `minutos_previstos_do_dia(c,cel.data)`. Fecha pelo zero medido. Se desejar corte escrito, autoriza 480 min? Teto 0, eventual mudança cruza previsto do O280 e exige aval. app/docs/BACKLOG.md:1433; app/escala/utils.py:2489; app/escala/models.py:1978.
**F2:** art.130 já calculado. A visão e cadastro aguardam portão. Em 02/10, 7/1.046 projeções acima da tabela, zero adquirido/concedido. Exemplo sintético: seis faltas em registros separados dão 24 dias, um registro de seis dias pode contar como uma falta e dar 30. Sonda `PeriodoAquisitivo.objects.filter(colaborador=c,data_inicio__lte=f,data_fim__gte=i)`, selecionar `p.dias_direito>dias_direito_por_faltas(p.faltas_periodo)` e conferir dias pelos registros de ausência e `dias_do_registro_que_contam`. CCT/art.131 por classe [nao verificado]. Corte mudou meta para 20/20. Autoriza F2 antes do portão atual? Teto 0. Cruza ficha da PILULA em `painel_colaborador.html`. app/docs/CORTES.md:741; app/ferias/services.py:405; app/ferias/models.py:53,145; app/folha/export.py:174; app/templates/colaboradores/partials/painel_colaborador.html:223.
**O31:** corte LIMPEZA-1-1212-0850 extinguiu fabricante, desligada desde 26/09. (1) teto/alarme existem. (2) sorteio extinto. (3) placar por pergunta existe, execução por sítio extinta, cruza `app/core/juizes.py`. (4) ordem histórica superada. (5) leitura do BACKLOG existia. (6) alarme desativado. (7) handoff tem instrumento e teste. Sonda seria CPU, ticks, handoffs e pousos de 12/01 nos logs, indisponíveis. Pessoas/dias de folha inaplicáveis. Teto 0. app/docs/CORTES.md:714,1028,1123; app/docs/LAPIDES.md:1010; bin/esteira_teto.sh:30; bin/cpu_prod.sh:49; bin/sitios_por_pergunta.py:32; bin/handoff_sessao.sh:29.
**O43:** camada 1 parcial, camada 2 incompleta. Caso 25/09, 10:09 UTC, login #562742, usuário 657, zero sessões vivas entre 236, motivo perdido. Login/logout têm trilha, login falho e sessão perdida carecem do rastro pedido. Sonda mensal civil `LogAuditoria.objects.filter(usuario__is_staff=True,criado_em__date__range=(inicio,fim),acao__in=('login','logout','login_falho','sessao_perdida'))`, contar pares usuário/data e usuários por ação. Eventos não registrados são [nao verificado]. Um caso histórico, sem dano monetário provado. Teto 0. app/docs/PROMPTS.md:140-141; app/core/models.py:349; app/core/views.py:73; app/core/middleware.py:139.
**PREVISTO:** cura pousou 19/12, 02:32, dois mensais de setembro preservados. (1–2) guardas e ações ainda têm os riscos registrados. Histórico da corrida não se deduz de `FechamentoMensal.objects.filter(mes=m,ano=a)` e `competencia_entregue`; dias [nao verificado]. Corte PREVISTO-DOIS-INVALIDADORES-1812-2316 proíbe construtor até caso real. Autoriza retomar quando medido? (3) única guarda atual setembro. (4) UPDATE dentro do savepoint. (5) custo sem medida, sonda de consultas do caminho real em cópia. (6) pergunta repetida. (7) PK fixo. (8) comentário deslocado. Sem dano atual demonstrado. Teto 0, eventual alteração exportada/vínculo exige `!`, cruza O280 em `fechamento.py`. app/docs/CORTES.md:1097; app/ponto/services/fechamento.py:39,1659,1695,1817,2128,2168; app/ponto/tests/test_previsto_zerado_sem_guarda.py:49,291; app/ponto/portas/celula.py:131; app/folha/export.py:1295.
**INTERMITENTE:** regra vigente cumprida. Col348 em 11/10, 665 min, furo acusa e não cobra. Corte de 24/10 registrou 51 células/7 colabs, cinco furos parciais, zero emissões. Sonda `N((cel.colaborador_id,cel.data) for cel in CelulaDia.objects.filter(colaborador=c,data__range=(i,f)) if cel.veredito in CelulaDia.VEREDITOS_ACUSAM and dia_sem_trabalho(cel) and vinculo_do_dia_carregado(c.pk,cel.data).tipo_escala.tipo_ciclo=='intermitente')`, separar vínculo inexistente. Convocação real sem cadastro [nao verificado]. O10 absorve, porta `editar_dia` existente. Autoriza cadastro de convocação pela UI? Teto 0, escala/migration exigem aval. app/docs/RELATO-ARQUIVO.md:49545; app/docs/BACKLOG.md:2633,2842; app/escala/models.py:1079; app/chamados/juizes.py:529; app/ponto/portas/celula.py:696.
**PORTÃO A2–A5/B1–B4:** A1 fechada em 11/12. Os demais seguem registrados depois de EVENTO. Definição individual A2–A5 [nao verificado]. Sondas existentes `censo_alcance(agora=agora,competencia=(m,a),limite=...)['alcance_dias']`, cobrar universo sem omitidos. B: `ChamadoColaborador.objects.filter(colaborador=c,status_local__in=VIVOS)` pelo `dia_do_fato(ch)` e `PerguntaDisputa.objects.filter(colaborador=c,data_evento__range=(i,f))` pelo `pergunta_viva(p,agora=agora)`, agrupar motivo, estado e idade do fato. B2/B3 conferência humana. Nenhum número atual. L-120 exige manter o portão e zero ESTRUTURA. app/docs/BACKLOG.md:1757-1758; app/docs/LEIS.md:143; app/chamados/services/vigia_fio.py:524; app/chamados/models.py:52,3051,3728.
**PORTÃO C1/C2:** `folha.porta_export.medir(e,m,a)['fechamento_x_soma_dias_pagos']` conta pessoas/campos, sem atribuir dia à diferença mensal. C2, `['minuto_em_duas_rubricas']`, N pelos campos `colab,dia`. Vigias parciais toleram diferença e C2 recorta rubricas, abaixo da exigência L-120. Caso histórico C2, col626, 09/09, 730,5 min contra 720, HE 10,5 correta, intra 60. Nenhum erro atual comprovado. app/folha/porta_export.py:247,321,521,591,727.
**PORTÃO C3–C6:** C3 janela noturna deve considerar hora reduzida e prorrogação da CCT. Comparação exata atual [nao verificado]. C4 `N((dp.colaborador_id,dp.data) for dp in DiaPago.objects.filter(mes=m,ano=a,versao='motor',tipo='dia',horas_extras_100_feriado__gt=0) if dp.data not in feriados_do_colab(dp.colaborador,dp.data,dp.data))`, candidatos sujeitos à virada. C5 mesmos dias lavrados com `F('horas_falta')*60>F('minutos_previstos')`, via `annotate`. C6 idempotência teve segunda rodada zero em sombra de outubro, produção atual impossível medir por snapshot. Cruza O280, `diff_calculador.py` e `dia_pago.py`. Teto 0 para nova obra independente, motor/exportada exigem `!`. app/core/feriados.py:135; app/ponto/models.py:326,355; app/core/placar_estrutural.py:419; app/ponto/management/commands/diff_calculador.py:323.
**EMIS-CATRACA:** AST ainda comprova presença da função no comando, porém existem testes pela porta da grade e pelo cartório. Fluxo específico dos dois comandos ainda carece de selo integral. Sonda real de contraste: `supra_juiz` dry-run com dump, contar `COBRANCA_EM_DIA_SEM_TRABALHO`, por competência. Ausência de caso atual de fluxo errado. Teto 0. app/ponto/tests/test_f1c4_3_supra_pergunta_ao_juiz.py:37,105,217; app/ponto/supra_juiz.py:575.
**ESMERIL-GRUPOS:** trecho deslocado para 389–414. `veto([])` devolve False, portanto todos sem data escapam do ramo None. Perdedora sem data já fica fora da escrita. Sonda `PerguntaDisputa.objects.filter(data_evento__isnull=True).values('colaborador_id').distinct()` e conferir grupos reais via `grupos_de_colisao()`/`universo_do_grupo()`. Competência e dias dos nulos [nao verificado]. Corte específico de 17/11 [nao verificado]. ESMERIL-V2-DISPARO, 29/12, libera somente leitura até nova palavra. Autoriza corrigir o ramo e seu contrato? Teto 0. app/chamados/management/commands/backfill_decisoes_pergunta.py:313,389; app/chamados/services/fio.py:1995,2785; app/docs/CORTES.md:3751.
**LENVIVOS:** (2) teste já assegura chamado vivo e contagem. (3) alarme ainda não inclui CSF_SEM_LAVRA. (4) referências antigas deslocadas, omissão atual [nao verificado]. (5) filtro de colaborador sem batida permanece. Sonda dos vivos em `FURO_MODULES`, dia por `dia_do_fato(ch,fortes=True)`, célula desse dia, `pode_executar_csf(ch,cel,agora=agora,janelas_regen=lambda:janelas_de_regeneracao(c.pk),motivos=True)` contém CSF_SEM_LAVRA. N separando quem não possui marca apurável na janela. Corte ESMERIL-V2 exige nova palavra. Autoriza tratar (3)/(5) como fatias do esmeril? Teto 0. app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134; app/ponto/management/commands/supra_juiz.py:107,214,243; app/ponto/supra_juiz.py:808; app/chamados/models.py:52; app/docs/CORTES.md:3751.

**Fecho**

| Linha em app/docs/BACKLOG.md | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 793 | BO | ESPERA PALAVRA | RAIZ F1, obra estacionada | app/docs/CORTES.md:923 |
| 1050 | C17 | LISTA AO DP | Confirmar indenização pelo cadastro | app/docs/LEIS.md:79 |
| 1050 | C16 | LISTA AO DP | Confirmar intervalo devido | app/docs/LEIS.md:80 |
| 1050 | C06 | LISTA AO DP | Confirmar CCT aplicável | app/docs/LEIS.md:85 |
| 1150 | HX | OBRA | Selo aceita autor nulo | app/chamados/tests/test_contract_autor_muda.py:53 |
| 1215 | A1 | JA FAZ | Ato humano passa pelas guardas | app/ponto/portas/celula.py:287 |
| 1416 | 8792 | FECHAR | Rateio corrigido, saldo setembro ao DP | app/folha/export.py:196 |
| 1431 | BATIDA | LISTA AO DP | Dois casos, cobrança existente | app/docs/BACKLOG.md:1431 |
| 1431 | CADASTRO | LISTA AO DP | Mesma fonte da lista | app/escala/services/cadastro_realidade.py:1417 |
| 1433 | O117 | FECHAR | Colisão sem trabalho afetado medido | app/docs/BACKLOG.md:1433 |
| 1503 | F2 | ESPERA PALAVRA | Visão aguarda portão estrutural | app/docs/CORTES.md:741 |
| 1511 | 1 | JA FAZ | Teto e alarme existentes | bin/cpu_prod.sh:49 |
| 1511 | 2 | FECHAR | Fabricante desligada | app/docs/CORTES.md:1028 |
| 1511 | 3 | JA FAZ | Placar por pergunta existente | bin/sitios_por_pergunta.py:32 |
| 1511 | 4 | FECHAR | Ordem superada | app/docs/CORTES.md:1123 |
| 1511 | 5 | FECHAR | Executor extinto | app/docs/CORTES.md:1028 |
| 1511 | 6 | FECHAR | Alarme perdeu finalidade | app/core/esteira_vigia.py:510 |
| 1511 | 7 | JA FAZ | Handoff tem instrumento | bin/handoff_sessao.sh:29 |
| 1523 | Camada 1 | LISTA AO DP | Caso histórico isolado, trilha parcial | app/core/views.py:73 |
| 1523 | Camada 2 | FECHAR | Dano atual sem medida | app/core/middleware.py:139 |
| 1556 | 1 | ESPERA PALAVRA | Corte exige caso real medido | app/docs/CORTES.md:1097 |
| 1556 | 2 | ESPERA PALAVRA | Mesmo corte, competência exportada | app/docs/CORTES.md:1097 |
| 1556 | 3 | FECHAR | Guarda atual restrita a setembro | app/ponto/services/fechamento.py:39 |
| 1556 | 4 | JA FAZ | UPDATE dentro do savepoint | app/ponto/services/fechamento.py:2168 |
| 1556 | 5 | FECHAR | Custo sem medida | app/docs/BACKLOG.md:1556 |
| 1556 | 6 | FECHAR | Repetição sem dano provado | app/ponto/portas/celula.py:131 |
| 1556 | 7 | FECHAR | PK fixo sem caso de produção | app/ponto/tests/test_previsto_zerado_sem_guarda.py:49 |
| 1556 | 8 | FECHAR | Comentário antigo | app/folha/export.py:1295 |
| 1748 | Convocação | ESPERA PALAVRA | Fatia da O10 aguardando aval | app/docs/BACKLOG.md:2842 |
| 1758 | A2 | FATIA DE PORTAO-DE-FATURAMENTO | Medir pelo vigia existente | app/docs/LEIS.md:143 |
| 1758 | A3 | FATIA DE PORTAO-DE-FATURAMENTO | Mesma autoridade | app/docs/LEIS.md:143 |
| 1758 | A4 | FATIA DE PORTAO-DE-FATURAMENTO | Definição individual pendente | app/docs/BACKLOG.md:1758 |
| 1758 | A5 | FATIA DE PORTAO-DE-FATURAMENTO | Definição individual pendente | app/docs/BACKLOG.md:1758 |
| 1758 | B1 | FATIA DE PORTAO-DE-FATURAMENTO | Censo existente, medir alcance | app/chamados/services/vigia_fio.py:524 |
| 1758 | B2 | LISTA AO DP | Conferência humana | app/docs/BACKLOG.md:1758 |
| 1758 | B3 | LISTA AO DP | Conferência humana | app/docs/BACKLOG.md:1758 |
| 1758 | B4 | FATIA DE PORTAO-DE-FATURAMENTO | Censo de estados | app/chamados/services/vigia_fio.py:524 |
| 1758 | C1 | FATIA DE PORTAO-DE-FATURAMENTO | Vigia parcial, tolerância existente | app/folha/porta_export.py:521 |
| 1758 | C2 | FATIA DE O280 | Rubricas e teto do motor | app/folha/porta_export.py:321 |
| 1758 | C3 | FATIA DE O280 | Autoridade do noturno | app/ponto/calculador/noturno.py:111 |
| 1758 | C4 | FATIA DE O280 | Feriado e dia da jornada | app/ponto/management/commands/diff_calculador.py:325 |
| 1758 | C5 | FATIA DE O280 | Falta e previsto lavrados | app/ponto/models.py:341,355 |
| 1758 | C6 | FATIA DE PORTAO-DE-FATURAMENTO | Repetição já medida parcialmente | app/core/placar_estrutural.py:419 |
| 1098 | EMIS | FECHAR | Sem falha de fluxo demonstrada | app/ponto/tests/test_f1c4_3_supra_pergunta_ao_juiz.py:37 |
| 1070 | GRUPOS | ESPERA PALAVRA | Esmeril registrado, construção espera | app/docs/CORTES.md:3751 |
| 1060 | 2 | JA FAZ | Teste verifica preservação e contagem | app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134 |
| 1060 | 3 | ESPERA PALAVRA | Alarme ausente, esmeril espera | app/ponto/management/commands/supra_juiz.py:243 |
| 1060 | 4 | FECHAR | Omissão atual não comprovada | app/docs/BACKLOG.md:1060 |
| 1060 | 5 | ESPERA PALAVRA | Recorte permanece, esmeril espera | app/ponto/management/commands/supra_juiz.py:107 |

**Pedido do construtor — HX-AUTOR-MUDO-REGEX**
**CASO-DE-ORIGEM** 03/09, 94 carimbos sem autor. Selo ainda aceita `materializada_por_id=None`. app/chamados/tests/test_contract_autor_muda.py:1,53.
**ARQUIVOS** `app/chamados/tests/test_contract_autor_muda.py`.
**decisoes** AST para verificar carimbo, autor da mesma instância e bloco de gravação. L-007, app/docs/LEIS.md:65.
**RED** Fonte sintética com `p.materializada_em=agora`, `p.materializada_por_id=None` e `p.save(...)` deve ser acusada. Hoje a atribuição textual satisfaz a regex. app/chamados/tests/test_contract_autor_muda.py:25,53,72.
**leitores** Selo de autor e seu teste de não vacuidade. app/chamados/tests/test_contract_autor_muda.py:30,63.
**escritores** Censo das portas existentes, incluindo `_escrever_carimbo`. app/chamados/models.py:3821.
**perguntas de lei (número)** L-001 e L-007 respondem. app/docs/LEIS.md:59,65.
**PROIBIDO** Alterar produto, autores históricos, motor, migrations ou criar exceções ao selo. CLAUDE.md:193.
**TETO** Uma volta de instrumento e RED, proposto nesta entrada conforme CLAUDE.md:276.

_2908 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
