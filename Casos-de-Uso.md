<img width="2355" height="1441" alt="new_uc (1) drawio" src="https://github.com/user-attachments/assets/64c7d70e-bdbf-4a61-9892-e46048dacccf" />
[new_uc (1).drawio.pdf](https://github.com/user-attachments/files/25281741/new_uc.1.drawio.pdf)


**Descrição dos casos de usos**

|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_01|
|**Descrição breve**|Cadastrar categorias de meia-entrada|
|**Ator**|Administrador do sistema|
|**Fluxo principal**|1\. Administrador acessa o sistema<br>2\. Administrador seleciona a opção cadastrar categorias de meia-entrada<br>3\. Sistema exibe formulário de cadastro<br>4\. Administrador informa os dados da categoria<br>5\. Administrador confirma o cadastro<br>6\. Sistema valida os dados [FS001]<br>7\. Sistema salva a nova categoria<br>8\. Sistema exibe mensagem de sucesso|
|**Fluxo Secundário [FS001]**|Dados inválidos ou incompletos<br>1\. Sistema exibe mensagem informando que os dados não são validos<br>2\. Sistema solicita correção dos dados|

|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_02|
|**Descrição breve**|Gerenciar usuários do sistema|
|**Ator**|Administrador do sistema|
|**Fluxo principal**|1\. Administrador acessa o sistema<br>2\. Administrador seleciona a opção gerenciar usuários<br>3\. Sistema exibe lista de usuários [FS0002]<br>4\. Administrador seleciona ação (criar, editar ou excluir usuário)<br>5\. Sistema executa a ação solicitada [FS001]<br>6\. Sistema atualiza os dados<br>7\. Sistema exibe mensagem de confirmação|
|**Fluxo Secundário [FS001]**|Usuário não encontrado ou ação inválida<br>1\. Sistema exibe mensagem de erro<br>2\. Sistema retorna à tela de gerenciamento|
|**Fluxo Secundário [FS002]**|<p>Não há usuários na plataforma</p><p>1\. Sistema informa que não há usuários<br>2\. Sistema retorna à tela de gerenciamento</p>|



|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_04|
|**Descrição breve**|Fornecer lista de filmes disponíveis|
|**Ator**|Ancine|
|**Fluxo principal**||

||
| :- |

|||
| :- | :- |

|1\. Ancine acessa o seu próprio sistema<br>2\. Ancine seleciona a opção fornecer lista de filmes<br>3\. Sistema solicita filtros (opcional) para pesquisa (ex.: período, gênero, status)<br>4\. Ancine informa filtros ou confirma sem filtros<br>5\. Sistema busca os filmes cadastrados<br>6\. Sistema exibe a lista de filmes **[FS001]**|
| :- |

|||
| :- | :- |
|**Fluxo Secundário [FS001]**|Nenhum filme encontrado<br>1\. Sistema exibe mensagem informando que não há filmes para os critérios informados<br>2\. Sistema permite nova consulta com outros filtros|



|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_05|
|**Descrição breve**|Receber relatório do nosso sistema|
|**Ator**|Ancine|
|**Fluxo principal**||

||
| :- |

|||
| :- | :- |

|1\. Ancine acessa o sistema<br>2\. Ancine seleciona a opção buscar relatórios <br>3\. Sistema solicita os parâmetros do relatório (ex.: tipo, período, empresa etc.)<br>4\. Ancine informa os parâmetros solicitados<br>5\. Sistema gera o relatório [FS001]<br>6\. Sistema disponibiliza o relatório para visualização e/ou download|
| :- |

|||
| :- | :- |
|**Fluxo Secundário [FS001]**|Falha na geração do relatório<br>1\. Sistema exibe mensagem indicando que o relatório solicitado não foi encontrado<br>2\. Sistema solicita nova tentativa ou ajuste dos parâmetros|

|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_06|
|**Descrição breve**|Cliente consulta os filmes e sessões disponíveis nos cinemas da rede.|
|**Ator**|Cliente|
|**Fluxo principal**||

||
| :- |

|||
| :- | :- |

|1\. Cliente acessa o sistema<br>2\. Cliente seleciona a cidade ou unidade do cinema <br>3\. Sistema exibe lista de filmes em cartaz com datas e horários<br>4\. Cliente seleciona um filme<br>5\. Sistema exibe sessões disponíveis com informações de sala, horário e assentos livres. [FS001]<br>6\. Cliente escolhe uma sessão para prosseguir com a reserva.|
| :- |

|||
| :- | :- |
|**Fluxo Secundário [FS001]**|<p>Não há sessões disponíveis para o filme selecionado</p><p>1\. Sistema informa: “Não há sessões disponíveis para este filme.”</p><p>2\. Sistema sugere outros filmes ou locais.</p><p>3\. Cliente pode voltar à lista de filmes.</p>|


|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_07|
|**Descrição breve**|Cliente seleciona assento, aplica benefícios (se aplicável) e efetua a compra do ingresso.|
|**Ator**|Cliente|
|**Fluxo principal**||

||
| :- |

|||
| :- | :- |

|1\. Cliente seleciona a sessão desejada (UC\_06).<br>2\. Sistema exibe mapa de assentos disponíveis.<br>3\. Cliente escolhe um assento disponível. <br>4\. Cliente confirma dados pessoais e tipo de ingresso (digital/impresso).<br>5\. Sistema aplica benefícios automáticos (fidelidade, meia-entrada, etc.) [FS001].<br>6\. Cliente seleciona forma de pagamento e insere dados.<br>7\. Sistema processa pagamento. [FS002]<br>8\. Sistema confirma a compra e emite ingresso.<br>9\. Sistema envia ingresso por e-mail ou disponibiliza para impressão.|
| :- |

|||
| :- | :- |
|**Fluxo Secundário [FS001]**|<p>Cliente é beneficiário de meia-entrada</p><p>1\. Sistema solicita comprovação (documento digital ou seleção de categoria).</p><p>2\. Cliente anexa comprovante ou seleciona categoria.</p><p>3\. Sistema aplica desconto e prossegue com pagamento.</p>|
|**Fluxo Secundário [FS002]**|<p>Pagamento recusado</p><p>1\. Sistema informa: “Pagamento não autorizado.”</p><p>2\. Cliente pode tentar novamente com outro método ou cancelar.</p>|

|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_08|
|**Descrição breve**|API de pagamento processa o pagamento do ingresso reservado.|
|**Ator**|Pagamento|
|**Fluxo principal**|1\. Cliente confirma valor total.<br>2\. Cliente seleciona forma de pagamento (cartão, PIX, etc.).<br>3\. Cliente insere dados necessários.<br>4\. API valida dados e envia para processadora [FS001].<br>5\. Processadora autoriza transação.<br>6\. API registra pagamento como concluído.<br>7\. API retorna ao fluxo de confirmação da compra.|
|**Fluxo Secundário [FS001]**|<p>Dados inválidos</p><p>• Sistema informa: “Dados incorretos.”</p><p>• Cliente pode corrigir os dados ou cancelar.</p>|

|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_09|
|**Descrição breve**|Cliente fidelizado reserva assentos premium com antecedência de até 2 dias.|
|**Ator**|Cliente Fidelizado|
|**Fluxo principal**||

||
| :- |

|||
| :- | :- |

|<p>1\. Cliente fidelizado acessa o sistema.</p><p>2\. Cliente seleciona sessão com pelo menos 2 dias de antecedência.</p><p>3\. Sistema exibe mapa de assentos com os “melhores assentos” destacados.</p><p>4\. Cliente escolhe um assento premium.</p><p>5\. Sistema valida se a reserva está dentro do prazo permitido [FS001].</p><p>6\. Cliente prossegue com a compra (UC\_07).</p>|
| :- |

|||
| :- | :- |
|**Fluxo Secundário [FS001]**|<p>Reserva fora do prazo de antecedência</p><p>1\. Sistema informa: “Reserva de assento premium permitida apenas com 2 dias de antecedência.”</p><p>2\. Cliente pode escolher assento comum ou cancelar.</p>|

|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_10|
|**Descrição breve**|Sistema concede ingresso gratuito automaticamente no mês do aniversário do cliente fidelizado.|
|**Ator**|Cliente Fidelizado|
|**Fluxo principal**||

||
| :- |

|||
| :- | :- |

|<p>1\. Sistema identifica cliente fidelizado no mês de seu aniversário.</p><p>2\. Sistema adiciona 1 ingresso gratuito à conta do cliente.</p><p>3\. Cliente acessa o sistema e vê o benefício disponível.</p><p>4\. Cliente seleciona sessão e assento.</p><p>5\. Sistema aplica desconto total no valor do ingresso.</p><p>6\. Cliente finaliza reserva sem custo (exceto taxas opcionais).</p><p>7\. Sistema emite ingresso gratuito.</p>|
| :- |

|||
| :- | :- |
|**Fluxo Secundário [FS001]**|<p>Cliente já usou o benefício no mês</p><p>• Sistema informa: “Benefício de aniversário já utilizado.”</p><p>• Cliente prossegue com compra normal.</p>|

|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_11|
|**Descrição breve**|Cliente beneficiário solicita desconto de meia-entrada durante a compra.|
|**Ator**|Cliente Beneficiário|
|**Fluxo principal**||

||
| :- |

|||
| :- | :- |

|<p>1\. Durante a compra (UC\_07), cliente seleciona opção “Meia-entrada”.</p><p>2\. Sistema exibe categorias disponíveis (estudante, maior de 65 anos, professor).</p><p>3\. Cliente seleciona sua categoria e anexa comprovante, se necessário [FS001].</p><p>4\. Sistema valida a elegibilidade.</p><p>5\. Sistema aplica desconto de 50% no valor do ingresso.</p><p>6\. Cliente prossegue com pagamento.</p>|
| :- |

|||
| :- | :- |
|**Fluxo Secundário [FS001]**|<p>Comprovante não aceito</p><p>1\. Sistema informa: “Comprovante inválido.”</p><p>2\. Cliente pode tentar novamente ou prosseguir com ingresso inteiro.</p>|

|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_12|
|**Descrição breve**|Cliente cadastra ou atualiza dados pessoais no sistema.|
|**Ator**|Cliente |
|**Fluxo principal**|<p>1\. Cliente acessa sistema.</p><p>2\. Cliente seleciona “Cadastrar” ou “Editar dados pessoais”.</p><p>3\. Cliente insere ou altera informações.</p><p>4\. Sistema valida formato e lógica das informações [FS001].</p><p>5\. Sistema salva a conta.</p><p>6\. Sistema confirma atualização.</p>|
|**Fluxo Secundário [FS001]**|<p>Dados inválidos </p><p>• Sistema informa dado(s) inválido(s)</p><p>• Cliente deve corrigir dado(s).</p>|

**s**




|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_13|
|**Descrição breve**|Administrador do cinema cadastra e gerencia cinemas, salas, sessões e títulos disponibilizados na rede.|
|**Ator**|Administrador do Cinema|
|**Fluxo principal**||

||
| :- |

|||
| :- | :- |

|<p>1\. Administrador acessa o sistema.</p><p>2\. Administrador seleciona a opção “Gerenciar estrutura do cinema”.</p><p>3\. Sistema exibe as opções:<br>Cadastrar cinema<br>Cadastrar sala<br>Cadastrar sessão<br>Selecionar filme da lista oficial da ANCINE<br>Definir melhores assentos</p><p>4\. Administrador escolhe a operação desejada.</p><p>5\. Sistema solicita os dados necessários conforme a operação escolhida.</p><p>6\. Administrador informa os dados.</p><p>7\. Sistema valida as informações [FS001].</p><p>8\. Sistema salva os dados no sistema.</p><p>9\. Sistema exibe mensagem de confirmação.</p>|
| :- |

|||
| :- | :- |
|**Fluxo Secundário [FS001]**|<p>Dados inválidos ou inconsistentes.</p><p>1\. Sistema identifica erro (ex.: data inválida, capacidade negativa, sessão duplicada, filme não selecionado da lista oficial).</p><p>2\. Sistema exibe mensagem informando o erro.</p><p>3\. Sistema solicita correção dos dados.</p>|

|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_14|
|**Descrição breve**|Administrador do cinema gera relatórios de vendas e renda por sessão, sala, filme ou período.|
|**Ator**|Administrador do Cinema|
|<p>**Fluxo principal**</p><p></p><p></p><p></p><p></p><p></p><p></p><p></p><p></p><p></p><p></p><p></p><p></p>|<p>1\. Administrador acessa o sistema.</p><p>2\. Administrador seleciona a opção “Gerar relatório”.</p><p>3\. Sistema solicita parâmetros (sessão, sala, filme, cinema ou período).</p><p>4\. Administrador informa os parâmetros desejados.</p><p>5\. Sistema consolida os dados de vendas e renda.</p><p>6\. Sistema gera o relatório detalhado.</p><p>7\. Sistema exibe relatório na tela e permite exportação.</p>|
|**Fluxo Secundário [FS001]**|<p>Nenhum dado encontrado.</p><p>1\. Sistema informa que não há registros para os parâmetros informados.</p><p>2\. Sistema permite nova consulta.</p>|


|**Campo**|**Descrição**|
| :-: | :-: |
|**Identificação**|UC\_04|
|**Descrição breve**|Administrador do cinema visualiza histórico de reservas, vendas e sessões para auditoria e controle.|
|**Ator**|Administrador do Cinema|
|<p>**Fluxo principal**</p><p></p><p></p><p></p><p></p><p></p><p></p><p></p><p></p><p></p><p></p><p></p><p></p>|<p>1\. Administrador acessa o sistema.</p><p>2\. Administrador seleciona a opção “Gerar relatório”.</p><p>3\. Sistema solicita parâmetros (sessão, sala, filme, cinema ou período).</p><p>4\. Administrador informa os parâmetros desejados.</p><p>5\. Sistema consolida os dados de vendas e renda.</p><p>6\. Sistema gera o relatório detalhado.</p><p>7\. Sistema exibe relatório na tela e permite exportação.</p>|
|**Fluxo Secundário [FS001]**|<p>Nenhum dado encontrado.</p><p>1\. Sistema informa que não há registros para os parâmetros informados.</p><p>2\. Sistema permite nova consulta.</p>|