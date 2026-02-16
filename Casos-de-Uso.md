![new_uc drawio](https://github.com/user-attachments/assets/f08247c0-3fdf-41eb-ab54-b571d933742b)


**Descrição dos casos de usos**

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_01</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Cadastrar categorias de meia-entrada</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Administrador do sistema</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Administrador acessa o sistema<br />
2. Administrador seleciona a opção cadastrar categorias de meia-entrada<br />
3. Sistema exibe formulário de cadastro<br />
4. Administrador informa os dados da categoria<br />
5. Administrador confirma o cadastro<br />
6. Sistema valida os dados [FS001]<br />
7. Sistema salva a nova categoria<br />
8. Sistema exibe mensagem de sucesso</td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td>Dados inválidos ou incompletos<br />
1. Sistema exibe mensagem informando que os dados não são validos<br />
2. Sistema solicita correção dos dados</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_02</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Gerenciar usuários do sistema</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Administrador do sistema</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Administrador acessa o sistema<br />
2. Administrador seleciona a opção gerenciar usuários<br />
3. Sistema exibe lista de usuários [FS0002]<br />
4. Administrador seleciona ação (criar, editar ou excluir usuário)<br />
5. Sistema executa a ação solicitada [FS001]<br />
6. Sistema atualiza os dados<br />
7. Sistema exibe mensagem de confirmação</td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td>Usuário não encontrado ou ação inválida<br />
1. Sistema exibe mensagem de erro<br />
2. Sistema retorna à tela de gerenciamento</td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS002]</strong></td>
<td><p>Não há usuários na plataforma</p>
<p>1. Sistema informa que não há usuários<br />
2. Sistema retorna à tela de gerenciamento</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_04</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Fornecer lista de filmes disponíveis</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Ancine</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td><table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table>
<table style="width:47%;">
<colgroup>
<col style="width: 47%" />
</colgroup>
<thead>
<tr>
1. Ancine acessa o seu próprio sistema<br />
2. Ancine seleciona a opção fornecer lista de filmes<br />
3. Sistema solicita filtros (opcional) para pesquisa (ex.: período, gênero, status)<br />
4. Ancine informa filtros ou confirma sem filtros<br />
5. Sistema busca os filmes cadastrados<br />
6. Sistema exibe a lista de filmes <strong>[FS001]</strong>
</tr>
</thead>
<tbody>
</tbody>
</table></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td>Nenhum filme encontrado<br />
1. Sistema exibe mensagem informando que não há filmes para os critérios informados<br />
2. Sistema permite nova consulta com outros filtros</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_05</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Receber relatório do nosso sistema</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Ancine</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td><table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table>
<table style="width:47%;">
<colgroup>
<col style="width: 47%" />
</colgroup>
<thead>
<tr>
1. Ancine acessa o sistema<br />
2. Ancine seleciona a opção buscar relatórios<br />
3. Sistema solicita os parâmetros do relatório (ex.: tipo, período, empresa etc.)<br />
4. Ancine informa os parâmetros solicitados<br />
5. Sistema gera o relatório [FS001]<br />
6. Sistema disponibiliza o relatório para visualização e/ou download
</tr>
</thead>
<tbody>
</tbody>
</table></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td>Falha na geração do relatório<br />
1. Sistema exibe mensagem indicando que o relatório solicitado não foi encontrado<br />
2. Sistema solicita nova tentativa ou ajuste dos parâmetros</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_06</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Cliente consulta os filmes e sessões disponíveis nos cinemas da rede.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Cliente</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td><table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table>
<table style="width:47%;">
<colgroup>
<col style="width: 47%" />
</colgroup>
<thead>
<tr>
1. Cliente acessa o sistema<br />
2. Cliente seleciona a cidade ou unidade do cinema<br />
3. Sistema exibe lista de filmes em cartaz com datas e horários<br />
4. Cliente seleciona um filme<br />
5. Sistema exibe sessões disponíveis com informações de sala, horário e assentos livres. [FS001]<br />
6. Cliente escolhe uma sessão para prosseguir com a reserva.
</tr>
</thead>
<tbody>
</tbody>
</table></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td><p>Não há sessões disponíveis para o filme selecionado</p>
<p>1. Sistema informa: “Não há sessões disponíveis para este filme.”</p>
<p>2. Sistema sugere outros filmes ou locais.</p>
<p>3. Cliente pode voltar à lista de filmes.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_07</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Cliente seleciona assento, aplica benefícios (se aplicável) e efetua a compra do ingresso.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Cliente</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td><table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table>
<table style="width:47%;">
<colgroup>
<col style="width: 47%" />
</colgroup>
<thead>
<tr>
1. Cliente seleciona a sessão desejada (UC_06).<br />
2. Sistema exibe mapa de assentos disponíveis.<br />
3. Cliente escolhe um assento disponível.<br />
4. Cliente confirma dados pessoais e tipo de ingresso (digital/impresso).<br />
5. Sistema aplica benefícios automáticos (fidelidade, meia-entrada, etc.) [FS001].<br />
6. Cliente seleciona forma de pagamento e insere dados.<br />
7. Sistema processa pagamento. [FS002]<br />
8. Sistema confirma a compra e emite ingresso.<br />
9. Sistema envia ingresso por e-mail ou disponibiliza para impressão.
</tr>
</thead>
<tbody>
</tbody>
</table></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td><p>Cliente é beneficiário de meia-entrada</p>
<p>1. Sistema solicita comprovação (documento digital ou seleção de categoria).</p>
<p>2. Cliente anexa comprovante ou seleciona categoria.</p>
<p>3. Sistema aplica desconto e prossegue com pagamento.</p></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS002]</strong></td>
<td><p>Pagamento recusado</p>
<p>1. Sistema informa: “Pagamento não autorizado.”</p>
<p>2. Cliente pode tentar novamente com outro método ou cancelar.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_08</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>API de pagamento processa o pagamento do ingresso reservado.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Pagamento</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Cliente confirma valor total.<br />
2. Cliente seleciona forma de pagamento (cartão, PIX, etc.).<br />
3. Cliente insere dados necessários.<br />
4. API valida dados e envia para processadora [FS001].<br />
5. Processadora autoriza transação.<br />
6. API registra pagamento como concluído.<br />
7. API retorna ao fluxo de confirmação da compra.</td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td><p>Dados inválidos</p>
<p>• Sistema informa: “Dados incorretos.”</p>
<p>• Cliente pode corrigir os dados ou cancelar.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_09</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Cliente fidelizado reserva assentos premium com antecedência de até 2 dias.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Cliente Fidelizado</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td><table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table>
<table style="width:47%;">
<colgroup>
<col style="width: 47%" />
</colgroup>
<thead>
<tr>
<p>1. Cliente fidelizado acessa o sistema.</p>
<p>2. Cliente seleciona sessão com pelo menos 2 dias de antecedência.</p>
<p>3. Sistema exibe mapa de assentos com os “melhores assentos” destacados.</p>
<p>4. Cliente escolhe um assento premium.</p>
<p>5. Sistema valida se a reserva está dentro do prazo permitido [FS001].</p>
<p>6. Cliente prossegue com a compra (UC_07).</p>
</tr>
</thead>
<tbody>
</tbody>
</table></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td><p>Reserva fora do prazo de antecedência</p>
<p>1. Sistema informa: “Reserva de assento premium permitida apenas com 2 dias de antecedência.”</p>
<p>2. Cliente pode escolher assento comum ou cancelar.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_10</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Sistema concede ingresso gratuito automaticamente no mês do aniversário do cliente fidelizado.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Cliente Fidelizado</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td><table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table>
<table style="width:47%;">
<colgroup>
<col style="width: 47%" />
</colgroup>
<thead>
<tr>
<p>1. Sistema identifica cliente fidelizado no mês de seu aniversário.</p>
<p>2. Sistema adiciona 1 ingresso gratuito à conta do cliente.</p>
<p>3. Cliente acessa o sistema e vê o benefício disponível.</p>
<p>4. Cliente seleciona sessão e assento.</p>
<p>5. Sistema aplica desconto total no valor do ingresso.</p>
<p>6. Cliente finaliza reserva sem custo (exceto taxas opcionais).</p>
<p>7. Sistema emite ingresso gratuito.</p>
</tr>
</thead>
<tbody>
</tbody>
</table></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td><p>Cliente já usou o benefício no mês</p>
<p>• Sistema informa: “Benefício de aniversário já utilizado.”</p>
<p>• Cliente prossegue com compra normal.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_11</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Cliente beneficiário solicita desconto de meia-entrada durante a compra.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Cliente Beneficiário</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td><table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table>
<table style="width:47%;">
<colgroup>
<col style="width: 47%" />
</colgroup>
<thead>
<tr>
<p>1. Durante a compra (UC_07), cliente seleciona opção “Meia-entrada”.</p>
<p>2. Sistema exibe categorias disponíveis (estudante, maior de 65 anos, professor).</p>
<p>3. Cliente seleciona sua categoria e anexa comprovante, se necessário [FS001].</p>
<p>4. Sistema valida a elegibilidade.</p>
<p>5. Sistema aplica desconto de 50% no valor do ingresso.</p>
<p>6. Cliente prossegue com pagamento.</p>
</tr>
</thead>
<tbody>
</tbody>
</table></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td><p>Comprovante não aceito</p>
<p>1. Sistema informa: “Comprovante inválido.”</p>
<p>2. Cliente pode tentar novamente ou prosseguir com ingresso inteiro.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_12</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Cliente cadastra ou atualiza dados pessoais no sistema.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Cliente</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td><p>1. Cliente acessa sistema.</p>
<p>2. Cliente seleciona “Cadastrar” ou “Editar dados pessoais”.</p>
<p>3. Cliente insere ou altera informações.</p>
<p>4. Sistema valida formato e lógica das informações [FS001].</p>
<p>5. Sistema salva a conta.</p>
<p>6. Sistema confirma atualização.</p></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td><p>Dados inválidos</p>
<p>• Sistema informa dado(s) inválido(s)</p>
<p>• Cliente deve corrigir dado(s).</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_13</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Administrador do cinema cadastra e gerencia cinemas, salas, sessões e títulos disponibilizados na rede.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Administrador do Cinema</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td><table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table>
<table style="width:47%;">
<colgroup>
<col style="width: 47%" />
</colgroup>
<thead>
<tr>
<p>1. Administrador acessa o sistema.</p>
<p>2. Administrador seleciona a opção “Gerenciar estrutura do cinema”.</p>
<p>3. Sistema exibe as opções:<br />
Cadastrar cinema<br />
Cadastrar sala<br />
Cadastrar sessão<br />
Selecionar filme da lista oficial da ANCINE<br />
Definir melhores assentos</p>
<p>4. Administrador escolhe a operação desejada.</p>
<p>5. Sistema solicita os dados necessários conforme a operação escolhida.</p>
<p>6. Administrador informa os dados.</p>
<p>7. Sistema valida as informações [FS001].</p>
<p>8. Sistema salva os dados no sistema.</p>
<p>9. Sistema exibe mensagem de confirmação.</p>
</tr>
</thead>
<tbody>
</tbody>
</table></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td><p>Dados inválidos ou inconsistentes.</p>
<p>1. Sistema identifica erro (ex.: data inválida, capacidade negativa, sessão duplicada, filme não selecionado da lista oficial).</p>
<p>2. Sistema exibe mensagem informando o erro.</p>
<p>3. Sistema solicita correção dos dados.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_14</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Administrador do cinema gera relatórios de vendas e renda por sessão, sala, filme ou período.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Administrador do Cinema</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td><p>1. Administrador acessa o sistema.</p>
<p>2. Administrador seleciona a opção “Gerar relatório”.</p>
<p>3. Sistema solicita parâmetros (sessão, sala, filme, cinema ou período).</p>
<p>4. Administrador informa os parâmetros desejados.</p>
<p>5. Sistema consolida os dados de vendas e renda.</p>
<p>6. Sistema gera o relatório detalhado.</p>
<p>7. Sistema exibe relatório na tela e permite exportação.</p></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td><p>Nenhum dado encontrado.</p>
<p>1. Sistema informa que não há registros para os parâmetros informados.</p>
<p>2. Sistema permite nova consulta.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC_03</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Administrador do cinema visualiza histórico de reservas, vendas e sessões para auditoria e controle.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Administrador do Cinema</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td><p>1. Administrador acessa o sistema.</p>
<p>2. Administrador seleciona a opção “Visualizar histórico”.</p>
<p>3. Sistema solicita filtros de consulta (período, filme, sessão, sala ou cinema).</p>
<p>4. Administrador informa os filtros desejados.</p>
<p>5. Sistema consulta o histórico de reservas e vendas.</p>
<p>6. Sistema exibe lista detalhada contendo:
Sessões realizadas;
Quantidade de ingressos vendidos;
Quantidade de meias-entradas por categoria;
Renda obtida;
Cancelamentos (se houver).
</p>
<p>7. Administrador pode selecionar um registro para visualizar detalhes completos.</p></td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td><p>Nenhum registro encontrado.</p>
<p>1. Sistema informa: “Nenhum registro encontrado para os filtros informados.”</p>
<p>2. Sistema permite nova consulta.</p></td>
</tr>
</tbody>
</table>
