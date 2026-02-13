**Descrição dos casos de usos**

  -----------------------------------------------------------------------
  **Campo**                           **Descrição**
  ----------------------------------- -----------------------------------
  **Identificação**                   UC_01

  **Descrição breve**                 Cadastrar categorias de
                                      meia-entrada

  **Ator**                            Administrador do sistema

  **Fluxo principal**                 1\. Administrador acessa o sistema\
                                      2. Administrador seleciona a opção
                                      cadastrar categorias de
                                      meia-entrada\
                                      3. Sistema exibe formulário de
                                      cadastro\
                                      4. Administrador informa os dados
                                      da categoria\
                                      5. Administrador confirma o
                                      cadastro\
                                      6. Sistema valida os dados
                                      \[FS001\]\
                                      7. Sistema salva a nova categoria\
                                      8. Sistema exibe mensagem de
                                      sucesso

  **Fluxo Secundário \[FS001\]**      Dados inválidos ou incompletos\
                                      1. Sistema exibe mensagem
                                      informando que os dados não são
                                      validos\
                                      2. Sistema solicita correção dos
                                      dados
  -----------------------------------------------------------------------

+-----------------------------------+-----------------------------------+
| **Campo**                         | **Descrição**                     |
+===================================+===================================+
| **Identificação**                 | UC_02                             |
+-----------------------------------+-----------------------------------+
| **Descrição breve**               | Gerenciar usuários do sistema     |
+-----------------------------------+-----------------------------------+
| **Ator**                          | Administrador do sistema          |
+-----------------------------------+-----------------------------------+
| **Fluxo principal**               | 1\. Administrador acessa o        |
|                                   | sistema\                          |
|                                   | 2. Administrador seleciona a      |
|                                   | opção gerenciar usuários\         |
|                                   | 3. Sistema exibe lista de         |
|                                   | usuários \[FS0002\]\              |
|                                   | 4. Administrador seleciona ação   |
|                                   | (criar, editar ou excluir         |
|                                   | usuário)\                         |
|                                   | 5. Sistema executa a ação         |
|                                   | solicitada \[FS001\]\             |
|                                   | 6. Sistema atualiza os dados\     |
|                                   | 7. Sistema exibe mensagem de      |
|                                   | confirmação                       |
+-----------------------------------+-----------------------------------+
| **Fluxo Secundário \[FS001\]**    | Usuário não encontrado ou ação    |
|                                   | inválida\                         |
|                                   | 1. Sistema exibe mensagem de      |
|                                   | erro\                             |
|                                   | 2. Sistema retorna à tela de      |
|                                   | gerenciamento                     |
+-----------------------------------+-----------------------------------+
| **Fluxo Secundário \[FS002\]**    | Não há usuários na plataforma     |
|                                   |                                   |
|                                   | 1\. Sistema informa que não há    |
|                                   | usuários\                         |
|                                   | 2. Sistema retorna à tela de      |
|                                   | gerenciamento                     |
+-----------------------------------+-----------------------------------+

+-----------------------------------+-------------------------------------+
| **Campo**                         | **Descrição**                       |
+===================================+=====================================+
| **Identificação**                 | UC_04                               |
+-----------------------------------+-------------------------------------+
| **Descrição breve**               | Fornecer lista de filmes            |
|                                   | disponíveis                         |
+-----------------------------------+-------------------------------------+
| **Ator**                          | Ancine                              |
+-----------------------------------+-------------------------------------+
| **Fluxo principal**               |   --                                |
|                                   |                                     |
|                                   |   --                                |
|                                   |                                     |
|                                   |   --------------------------------- |
|                                   |   1\. Ancine acessa o seu próprio   |
|                                   |   sistema\                          |
|                                   |   2. Ancine seleciona a opção       |
|                                   |   fornecer lista de filmes\         |
|                                   |   3. Sistema solicita filtros       |
|                                   |   (opcional) para pesquisa (ex.:    |
|                                   |   período, gênero, status)\         |
|                                   |   4. Ancine informa filtros ou      |
|                                   |   confirma sem filtros\             |
|                                   |   5. Sistema busca os filmes        |
|                                   |   cadastrados\                      |
|                                   |   6. Sistema exibe a lista de       |
|                                   |   filmes **\[FS001\]**              |
|                                   |   --------------------------------- |
|                                   |                                     |
|                                   |   --------------------------------- |
+-----------------------------------+-------------------------------------+
| **Fluxo Secundário \[FS001\]**    | Nenhum filme encontrado\            |
|                                   | 1. Sistema exibe mensagem           |
|                                   | informando que não há filmes para   |
|                                   | os critérios informados\            |
|                                   | 2. Sistema permite nova consulta    |
|                                   | com outros filtros                  |
+-----------------------------------+-------------------------------------+

+-----------------------------------+-------------------------------------+
| **Campo**                         | **Descrição**                       |
+===================================+=====================================+
| **Identificação**                 | UC_05                               |
+-----------------------------------+-------------------------------------+
| **Descrição breve**               | Receber relatório do nosso sistema  |
+-----------------------------------+-------------------------------------+
| **Ator**                          | Ancine                              |
+-----------------------------------+-------------------------------------+
| **Fluxo principal**               |   --                                |
|                                   |                                     |
|                                   |   --                                |
|                                   |                                     |
|                                   |   --------------------------------- |
|                                   |   1\. Ancine acessa o sistema\      |
|                                   |   2. Ancine seleciona a opção       |
|                                   |   buscar relatórios\                |
|                                   |   3. Sistema solicita os parâmetros |
|                                   |   do relatório (ex.: tipo, período, |
|                                   |   empresa etc.)\                    |
|                                   |   4. Ancine informa os parâmetros   |
|                                   |   solicitados\                      |
|                                   |   5. Sistema gera o relatório       |
|                                   |   \[FS001\]\                        |
|                                   |   6. Sistema disponibiliza o        |
|                                   |   relatório para visualização e/ou  |
|                                   |   download                          |
|                                   |   --------------------------------- |
|                                   |                                     |
|                                   |   --------------------------------- |
+-----------------------------------+-------------------------------------+
| **Fluxo Secundário \[FS001\]**    | Falha na geração do relatório\      |
|                                   | 1. Sistema exibe mensagem indicando |
|                                   | que o relatório solicitado não foi  |
|                                   | encontrado\                         |
|                                   | 2. Sistema solicita nova tentativa  |
|                                   | ou ajuste dos parâmetros            |
+-----------------------------------+-------------------------------------+

+-----------------------------------+-------------------------------------+
| **Campo**                         | **Descrição**                       |
+===================================+=====================================+
| **Identificação**                 | UC_06                               |
+-----------------------------------+-------------------------------------+
| **Descrição breve**               | Cliente consulta os filmes e        |
|                                   | sessões disponíveis nos cinemas da  |
|                                   | rede.                               |
+-----------------------------------+-------------------------------------+
| **Ator**                          | Cliente                             |
+-----------------------------------+-------------------------------------+
| **Fluxo principal**               |   --                                |
|                                   |                                     |
|                                   |   --                                |
|                                   |                                     |
|                                   |   --------------------------------- |
|                                   |   1\. Cliente acessa o sistema\     |
|                                   |   2. Cliente seleciona a cidade ou  |
|                                   |   unidade do cinema\                |
|                                   |   3. Sistema exibe lista de filmes  |
|                                   |   em cartaz com datas e horários\   |
|                                   |   4. Cliente seleciona um filme\    |
|                                   |   5. Sistema exibe sessões          |
|                                   |   disponíveis com informações de    |
|                                   |   sala, horário e assentos livres.  |
|                                   |   \[FS001\]\                        |
|                                   |   6. Cliente escolhe uma sessão     |
|                                   |   para prosseguir com a reserva.    |
|                                   |   --------------------------------- |
|                                   |                                     |
|                                   |   --------------------------------- |
+-----------------------------------+-------------------------------------+
| **Fluxo Secundário \[FS001\]**    | Não há sessões disponíveis para o   |
|                                   | filme selecionado                   |
|                                   |                                     |
|                                   | 1\. Sistema informa: "Não há        |
|                                   | sessões disponíveis para este       |
|                                   | filme."                             |
|                                   |                                     |
|                                   | 2\. Sistema sugere outros filmes ou |
|                                   | locais.                             |
|                                   |                                     |
|                                   | 3\. Cliente pode voltar à lista de  |
|                                   | filmes.                             |
+-----------------------------------+-------------------------------------+

+-----------------------------------+-------------------------------------+
| **Campo**                         | **Descrição**                       |
+===================================+=====================================+
| **Identificação**                 | UC_07                               |
+-----------------------------------+-------------------------------------+
| **Descrição breve**               | Cliente seleciona assento, aplica   |
|                                   | benefícios (se aplicável) e efetua  |
|                                   | a compra do ingresso.               |
+-----------------------------------+-------------------------------------+
| **Ator**                          | Cliente                             |
+-----------------------------------+-------------------------------------+
| **Fluxo principal**               |   --                                |
|                                   |                                     |
|                                   |   --                                |
|                                   |                                     |
|                                   |   --------------------------------- |
|                                   |   1\. Cliente seleciona a sessão    |
|                                   |   desejada (UC_06).\                |
|                                   |   2. Sistema exibe mapa de assentos |
|                                   |   disponíveis.\                     |
|                                   |   3. Cliente escolhe um assento     |
|                                   |   disponível.\                      |
|                                   |   4. Cliente confirma dados         |
|                                   |   pessoais e tipo de ingresso       |
|                                   |   (digital/impresso).\              |
|                                   |   5. Sistema aplica benefícios      |
|                                   |   automáticos (fidelidade,          |
|                                   |   meia-entrada, etc.) \[FS001\].\   |
|                                   |   6. Cliente seleciona forma de     |
|                                   |   pagamento e insere dados.\        |
|                                   |   7. Sistema processa pagamento.    |
|                                   |   \[FS002\]\                        |
|                                   |   8. Sistema confirma a compra e    |
|                                   |   emite ingresso.\                  |
|                                   |   9. Sistema envia ingresso por     |
|                                   |   e-mail ou disponibiliza para      |
|                                   |   impressão.                        |
|                                   |   --------------------------------- |
|                                   |                                     |
|                                   |   --------------------------------- |
+-----------------------------------+-------------------------------------+
| **Fluxo Secundário \[FS001\]**    | Cliente é beneficiário de           |
|                                   | meia-entrada                        |
|                                   |                                     |
|                                   | 1\. Sistema solicita comprovação    |
|                                   | (documento digital ou seleção de    |
|                                   | categoria).                         |
|                                   |                                     |
|                                   | 2\. Cliente anexa comprovante ou    |
|                                   | seleciona categoria.                |
|                                   |                                     |
|                                   | 3\. Sistema aplica desconto e       |
|                                   | prossegue com pagamento.            |
+-----------------------------------+-------------------------------------+
| **Fluxo Secundário \[FS002\]**    | Pagamento recusado                  |
|                                   |                                     |
|                                   | 1\. Sistema informa: "Pagamento não |
|                                   | autorizado."                        |
|                                   |                                     |
|                                   | 2\. Cliente pode tentar novamente   |
|                                   | com outro método ou cancelar.       |
+-----------------------------------+-------------------------------------+

+-----------------------------------+-----------------------------------+
| **Campo**                         | **Descrição**                     |
+===================================+===================================+
| **Identificação**                 | UC_08                             |
+-----------------------------------+-----------------------------------+
| **Descrição breve**               | API de pagamento processa o       |
|                                   | pagamento do ingresso reservado.  |
+-----------------------------------+-----------------------------------+
| **Ator**                          | Pagamento                         |
+-----------------------------------+-----------------------------------+
| **Fluxo principal**               | 1\. Cliente confirma valor        |
|                                   | total.\                           |
|                                   | 2. Cliente seleciona forma de     |
|                                   | pagamento (cartão, PIX, etc.).\   |
|                                   | 3. Cliente insere dados           |
|                                   | necessários.\                     |
|                                   | 4. API valida dados e envia para  |
|                                   | processadora \[FS001\].\          |
|                                   | 5. Processadora autoriza          |
|                                   | transação.\                       |
|                                   | 6. API registra pagamento como    |
|                                   | concluído.\                       |
|                                   | 7. API retorna ao fluxo de        |
|                                   | confirmação da compra.            |
+-----------------------------------+-----------------------------------+
| **Fluxo Secundário \[FS001\]**    | Dados inválidos                   |
|                                   |                                   |
|                                   | • Sistema informa: "Dados         |
|                                   | incorretos."                      |
|                                   |                                   |
|                                   | • Cliente pode corrigir os dados  |
|                                   | ou cancelar.                      |
+-----------------------------------+-----------------------------------+

+-----------------------------------+-------------------------------------+
| **Campo**                         | **Descrição**                       |
+===================================+=====================================+
| **Identificação**                 | UC_09                               |
+-----------------------------------+-------------------------------------+
| **Descrição breve**               | Cliente fidelizado reserva assentos |
|                                   | premium com antecedência de até 2   |
|                                   | dias.                               |
+-----------------------------------+-------------------------------------+
| **Ator**                          | Cliente Fidelizado                  |
+-----------------------------------+-------------------------------------+
| **Fluxo principal**               |   --                                |
|                                   |                                     |
|                                   |   --                                |
|                                   |                                     |
|                                   | +---------------------------------+ |
|                                   | | 1\. Cliente fidelizado acessa o | |
|                                   | | sistema.                        | |
|                                   | |                                 | |
|                                   | | 2\. Cliente seleciona sessão    | |
|                                   | | com pelo menos 2 dias de        | |
|                                   | | antecedência.                   | |
|                                   | |                                 | |
|                                   | | 3\. Sistema exibe mapa de       | |
|                                   | | assentos com os "melhores       | |
|                                   | | assentos" destacados.           | |
|                                   | |                                 | |
|                                   | | 4\. Cliente escolhe um assento  | |
|                                   | | premium.                        | |
|                                   | |                                 | |
|                                   | | 5\. Sistema valida se a reserva | |
|                                   | | está dentro do prazo permitido  | |
|                                   | | \[FS001\].                      | |
|                                   | |                                 | |
|                                   | | 6\. Cliente prossegue com a     | |
|                                   | | compra (UC_07).                 | |
|                                   | +=================================+ |
+-----------------------------------+-------------------------------------+
| **Fluxo Secundário \[FS001\]**    | Reserva fora do prazo de            |
|                                   | antecedência                        |
|                                   |                                     |
|                                   | 1\. Sistema informa: "Reserva de    |
|                                   | assento premium permitida apenas    |
|                                   | com 2 dias de antecedência."        |
|                                   |                                     |
|                                   | 2\. Cliente pode escolher assento   |
|                                   | comum ou cancelar.                  |
+-----------------------------------+-------------------------------------+

+-----------------------------------+-------------------------------------+
| **Campo**                         | **Descrição**                       |
+===================================+=====================================+
| **Identificação**                 | UC_10                               |
+-----------------------------------+-------------------------------------+
| **Descrição breve**               | Sistema concede ingresso gratuito   |
|                                   | automaticamente no mês do           |
|                                   | aniversário do cliente fidelizado.  |
+-----------------------------------+-------------------------------------+
| **Ator**                          | Cliente Fidelizado                  |
+-----------------------------------+-------------------------------------+
| **Fluxo principal**               |   --                                |
|                                   |                                     |
|                                   |   --                                |
|                                   |                                     |
|                                   | +---------------------------------+ |
|                                   | | 1\. Sistema identifica cliente  | |
|                                   | | fidelizado no mês de seu        | |
|                                   | | aniversário.                    | |
|                                   | |                                 | |
|                                   | | 2\. Sistema adiciona 1 ingresso | |
|                                   | | gratuito à conta do cliente.    | |
|                                   | |                                 | |
|                                   | | 3\. Cliente acessa o sistema e  | |
|                                   | | vê o benefício disponível.      | |
|                                   | |                                 | |
|                                   | | 4\. Cliente seleciona sessão e  | |
|                                   | | assento.                        | |
|                                   | |                                 | |
|                                   | | 5\. Sistema aplica desconto     | |
|                                   | | total no valor do ingresso.     | |
|                                   | |                                 | |
|                                   | | 6\. Cliente finaliza reserva    | |
|                                   | | sem custo (exceto taxas         | |
|                                   | | opcionais).                     | |
|                                   | |                                 | |
|                                   | | 7\. Sistema emite ingresso      | |
|                                   | | gratuito.                       | |
|                                   | +=================================+ |
+-----------------------------------+-------------------------------------+
| **Fluxo Secundário \[FS001\]**    | Cliente já usou o benefício no mês  |
|                                   |                                     |
|                                   | • Sistema informa: "Benefício de    |
|                                   | aniversário já utilizado."          |
|                                   |                                     |
|                                   | • Cliente prossegue com compra      |
|                                   | normal.                             |
+-----------------------------------+-------------------------------------+

+-----------------------------------+-------------------------------------+
| **Campo**                         | **Descrição**                       |
+===================================+=====================================+
| **Identificação**                 | UC_11                               |
+-----------------------------------+-------------------------------------+
| **Descrição breve**               | Cliente beneficiário solicita       |
|                                   | desconto de meia-entrada durante a  |
|                                   | compra.                             |
+-----------------------------------+-------------------------------------+
| **Ator**                          | Cliente Beneficiário                |
+-----------------------------------+-------------------------------------+
| **Fluxo principal**               |   --                                |
|                                   |                                     |
|                                   |   --                                |
|                                   |                                     |
|                                   | +---------------------------------+ |
|                                   | | 1\. Durante a compra (UC_07),   | |
|                                   | | cliente seleciona opção         | |
|                                   | | "Meia-entrada".                 | |
|                                   | |                                 | |
|                                   | | 2\. Sistema exibe categorias    | |
|                                   | | disponíveis (estudante, maior   | |
|                                   | | de 65 anos, professor).         | |
|                                   | |                                 | |
|                                   | | 3\. Cliente seleciona sua       | |
|                                   | | categoria e anexa comprovante,  | |
|                                   | | se necessário \[FS001\].        | |
|                                   | |                                 | |
|                                   | | 4\. Sistema valida a            | |
|                                   | | elegibilidade.                  | |
|                                   | |                                 | |
|                                   | | 5\. Sistema aplica desconto de  | |
|                                   | | 50% no valor do ingresso.       | |
|                                   | |                                 | |
|                                   | | 6\. Cliente prossegue com       | |
|                                   | | pagamento.                      | |
|                                   | +=================================+ |
+-----------------------------------+-------------------------------------+
| **Fluxo Secundário \[FS001\]**    | Comprovante não aceito              |
|                                   |                                     |
|                                   | 1\. Sistema informa: "Comprovante   |
|                                   | inválido."                          |
|                                   |                                     |
|                                   | 2\. Cliente pode tentar novamente   |
|                                   | ou prosseguir com ingresso inteiro. |
+-----------------------------------+-------------------------------------+

+-----------------------------------+-----------------------------------+
| **Campo**                         | **Descrição**                     |
+===================================+===================================+
| **Identificação**                 | UC_12                             |
+-----------------------------------+-----------------------------------+
| **Descrição breve**               | Cliente cadastra ou atualiza      |
|                                   | dados pessoais no sistema.        |
+-----------------------------------+-----------------------------------+
| **Ator**                          | Cliente                           |
+-----------------------------------+-----------------------------------+
| **Fluxo principal**               | 1\. Cliente acessa sistema.       |
|                                   |                                   |
|                                   | 2\. Cliente seleciona "Cadastrar" |
|                                   | ou "Editar dados pessoais".       |
|                                   |                                   |
|                                   | 3\. Cliente insere ou altera      |
|                                   | informações.                      |
|                                   |                                   |
|                                   | 4\. Sistema valida formato e      |
|                                   | lógica das informações \[FS001\]. |
|                                   |                                   |
|                                   | 5\. Sistema salva a conta.        |
|                                   |                                   |
|                                   | 6\. Sistema confirma atualização. |
+-----------------------------------+-----------------------------------+
| **Fluxo Secundário \[FS001\]**    | Dados inválidos                   |
|                                   |                                   |
|                                   | • Sistema informa dado(s)         |
|                                   | inválido(s)                       |
|                                   |                                   |
|                                   | • Cliente deve corrigir dado(s).  |
+-----------------------------------+-----------------------------------+

**s**

+-----------------------------------+-------------------------------------+
| **Campo**                         | **Descrição**                       |
+===================================+=====================================+
| **Identificação**                 | UC_13                               |
+-----------------------------------+-------------------------------------+
| **Descrição breve**               | Administrador do cinema cadastra e  |
|                                   | gerencia cinemas, salas, sessões e  |
|                                   | títulos disponibilizados na rede.   |
+-----------------------------------+-------------------------------------+
| **Ator**                          | Administrador do Cinema             |
+-----------------------------------+-------------------------------------+
| **Fluxo principal**               |   --                                |
|                                   |                                     |
|                                   |   --                                |
|                                   |                                     |
|                                   | +---------------------------------+ |
|                                   | | 1\. Administrador acessa o      | |
|                                   | | sistema.                        | |
|                                   | |                                 | |
|                                   | | 2\. Administrador seleciona a   | |
|                                   | | opção "Gerenciar estrutura do   | |
|                                   | | cinema".                        | |
|                                   | |                                 | |
|                                   | | 3\. Sistema exibe as opções:\   | |
|                                   | | Cadastrar cinema\               | |
|                                   | | Cadastrar sala\                 | |
|                                   | | Cadastrar sessão\               | |
|                                   | | Selecionar filme da lista       | |
|                                   | | oficial da ANCINE\              | |
|                                   | | Definir melhores assentos       | |
|                                   | |                                 | |
|                                   | | 4\. Administrador escolhe a     | |
|                                   | | operação desejada.              | |
|                                   | |                                 | |
|                                   | | 5\. Sistema solicita os dados   | |
|                                   | | necessários conforme a operação | |
|                                   | | escolhida.                      | |
|                                   | |                                 | |
|                                   | | 6\. Administrador informa os    | |
|                                   | | dados.                          | |
|                                   | |                                 | |
|                                   | | 7\. Sistema valida as           | |
|                                   | | informações \[FS001\].          | |
|                                   | |                                 | |
|                                   | | 8\. Sistema salva os dados no   | |
|                                   | | sistema.                        | |
|                                   | |                                 | |
|                                   | | 9\. Sistema exibe mensagem de   | |
|                                   | | confirmação.                    | |
|                                   | +=================================+ |
+-----------------------------------+-------------------------------------+
| **Fluxo Secundário \[FS001\]**    | Dados inválidos ou inconsistentes.  |
|                                   |                                     |
|                                   | 1\. Sistema identifica erro (ex.:   |
|                                   | data inválida, capacidade negativa, |
|                                   | sessão duplicada, filme não         |
|                                   | selecionado da lista oficial).      |
|                                   |                                     |
|                                   | 2\. Sistema exibe mensagem          |
|                                   | informando o erro.                  |
|                                   |                                     |
|                                   | 3\. Sistema solicita correção dos   |
|                                   | dados.                              |
+-----------------------------------+-------------------------------------+

+-----------------------------------+-----------------------------------+
| **Campo**                         | **Descrição**                     |
+===================================+===================================+
| **Identificação**                 | UC_14                             |
+-----------------------------------+-----------------------------------+
| **Descrição breve**               | Administrador do cinema gera      |
|                                   | relatórios de vendas e renda por  |
|                                   | sessão, sala, filme ou período.   |
+-----------------------------------+-----------------------------------+
| **Ator**                          | Administrador do Cinema           |
+-----------------------------------+-----------------------------------+
| **Fluxo principal**               | 1\. Administrador acessa o        |
|                                   | sistema.                          |
|                                   |                                   |
|                                   | 2\. Administrador seleciona a     |
|                                   | opção "Gerar relatório".          |
|                                   |                                   |
|                                   | 3\. Sistema solicita parâmetros   |
|                                   | (sessão, sala, filme, cinema ou   |
|                                   | período).                         |
|                                   |                                   |
|                                   | 4\. Administrador informa os      |
|                                   | parâmetros desejados.             |
|                                   |                                   |
|                                   | 5\. Sistema consolida os dados de |
|                                   | vendas e renda.                   |
|                                   |                                   |
|                                   | 6\. Sistema gera o relatório      |
|                                   | detalhado.                        |
|                                   |                                   |
|                                   | 7\. Sistema exibe relatório na    |
|                                   | tela e permite exportação.        |
+-----------------------------------+-----------------------------------+
| **Fluxo Secundário \[FS001\]**    | Nenhum dado encontrado.           |
|                                   |                                   |
|                                   | 1\. Sistema informa que não há    |
|                                   | registros para os parâmetros      |
|                                   | informados.                       |
|                                   |                                   |
|                                   | 2\. Sistema permite nova          |
|                                   | consulta.                         |
+-----------------------------------+-----------------------------------+

+-----------------------------------+-----------------------------------+
| **Campo**                         | **Descrição**                     |
+===================================+===================================+
| **Identificação**                 | UC_04                             |
+-----------------------------------+-----------------------------------+
| **Descrição breve**               | Administrador do cinema visualiza |
|                                   | histórico de reservas, vendas e   |
|                                   | sessões para auditoria e          |
|                                   | controle.                         |
+-----------------------------------+-----------------------------------+
| **Ator**                          | Administrador do Cinema           |
+-----------------------------------+-----------------------------------+
| **Fluxo principal**               | 1\. Administrador acessa o        |
|                                   | sistema.                          |
|                                   |                                   |
|                                   | 2\. Administrador seleciona a     |
|                                   | opção "Gerar relatório".          |
|                                   |                                   |
|                                   | 3\. Sistema solicita parâmetros   |
|                                   | (sessão, sala, filme, cinema ou   |
|                                   | período).                         |
|                                   |                                   |
|                                   | 4\. Administrador informa os      |
|                                   | parâmetros desejados.             |
|                                   |                                   |
|                                   | 5\. Sistema consolida os dados de |
|                                   | vendas e renda.                   |
|                                   |                                   |
|                                   | 6\. Sistema gera o relatório      |
|                                   | detalhado.                        |
|                                   |                                   |
|                                   | 7\. Sistema exibe relatório na    |
|                                   | tela e permite exportação.        |
+-----------------------------------+-----------------------------------+
| **Fluxo Secundário \[FS001\]**    | Nenhum dado encontrado.           |
|                                   |                                   |
|                                   | 1\. Sistema informa que não há    |
|                                   | registros para os parâmetros      |
|                                   | informados.                       |
|                                   |                                   |
|                                   | 2\. Sistema permite nova          |
|                                   | consulta.                         |
+-----------------------------------+-----------------------------------+
<img width="2355" height="1441" alt="new_uc (1) drawio (1)" src="https://github.com/user-attachments/assets/107cc1c4-7a35-4601-a360-62c61d7ad9da" />
