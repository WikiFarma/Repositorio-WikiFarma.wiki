[UC01] Efetuar logon 
Identificador:	[UC 01]
Descrição:	Autentica o usuário no sistema.
Atores:	Supervisor e Vendedor.
Prioridade:	Essencial
Pré-condições:	Não se aplica.
Pós-condições:	O ator terá acesso às funcionalidades do sistema que lhe dizem respeito.
Fluxo de Eventos Principal
1.	Estando na tela inicial do sistema, o ator deve preencher os campos “login” e “senha”;
2.	O ator então clica no botão “OK”.
Fluxo Secundário 1
1.	O ator fornece um login não cadastrado no sistema;
2.	A mensagem “Usuário inexistente” é exibida.
Fluxo Secundário 2
1.	O ator fornece um login e uma senha não correspondentes;
2.	A mensagem “Senha incorreta” é exibida.
Requisitos Não Funcionais Específicos	-

[UC02] Efetuar logoff
Identificador:	[UC 02]
Descrição:	Finaliza o acesso ao sistema.
Atores:	Supervisor e Vendedores
Prioridade:	Essencial
Pré-condições:	O ator deve estar logado no sistema no momento da execução dessa operação.
Pós-condições:	O ator deixa de ter acesso às funcionalidades do sistema. O sistema retorna à tela inicial.
Fluxo de Eventos Principal
1.	O ator clica no botão “Sair”;
2.	O sistema finaliza todas as operações que estão em execução devido às requisições feitas por esse ator.
Requisitos Não Funcionais Específicos	-

[UC03] Inserir Produto
Identificador:	[UC 03]
Descrição:	Insere um produto no sistema.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O ator deve estar logado no sistema. Não deve haver nenhum produto já cadastrado com o mesmo nome.
Pós-condições:	Haverá um novo produto cadastrado no sistema.
Fluxo de Eventos Principal
1.	O ator seleciona no menu “Produto” a opção “Cadastrar”;
2.	O sistema exibe o formulário de cadastro de um novo Produto;
3.	O ator informa os dados do produto a ser cadastrado;
4.	O ator clica no botão “OK”;
5.	O sistema cadastra as informações na base e retorna para o formulário de cadastro apresentando os campos limpos.



[UC04] Remover Produto
Identificador:	[UC 04]
Descrição:	Remove um produto do sistema e todos os registros relativos a ele.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O produto que se deseja remover deve estar cadastrado no sistema. 
Pós-condições:	O registro do produto e todos os outros registros relativos não se encontrarão mais no sistema.
Fluxo de Eventos Principal
1.	O ator seleciona o ícone de remoção de uma das entradas presentes na lista de Produto;
2.	O sistema exibe uma tela contendo um formulário com as informações do respectivo Produto e o botão “Excluir”;
3.	O ator seleciona o botão “Excluir”;
4.	O sistema exibe uma mensagem informando que o produto e outros registros relacionados a ele serão removidos do sistema e pede a confirmação do usuário;
5.	O ator confirma a exclusão;
Fluxo Secundário 1
1.	No passo quatro do fluxo principal, o ator seleciona o botão “Cancelar”;
2.	O sistema retorna para a tela de listar produtos.
Fluxo Secundário 2
1.	No passo seis do fluxo principal, o ator não confirma a exclusão;
2.	O sistema retorna para a tela de listar de produtos.
Requisitos Não Funcionais Específicos	-

[UC05] Atualizar Produto

Identificador:	[UC 05]
Descrição:	Atualiza as informações de um Produto.
Ator:	Administrador do sistema.
Prioridade:	Importante
Pré-condições:	O Produto a ser alterado deve estar presente no sistema.
Pós-condições:	Os dados do Produto informado na alteração serão persistidos no sistema.
Fluxo de Eventos Principal
1.	O ator seleciona o ícone de alteração de uma das entradas presentes na lista de Produto;
2.	O sistema exibe uma tela contendo um formulário com as informações do respectivo Produto e o botão “Alterar”;
3.	O ator altera as informações desejadas;
4.	O ator seleciona o botão “Alterar”;
5.	O sistema persiste os novos dados do Produto e volta para a tela de Produtos.
Fluxo Secundário 1
1.	No passo cinco do fluxo principal, o ator seleciona o botão “Cancelar”;
2.	O sistema retorna para a tela de listar Produtos.
Fluxo Secundário 2
1.	No passo quatro do fluxo principal, o ator altera os dados do Produto deixando-os iguais ao de outra já cadastrada;
2.	O sistema exibe uma mensagem avisando que já existe um Produto cadastrado com esses dados e permanece na mesma tela com os campos preenchidos.
Requisitos Não Funcionais Específicos	-

[UC06] Listar Produto

Identificador:	[UC 06]
Descrição:	Lista os Produtos que estão cadastradas no sistema.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O usuário deve estar logado no sistema.
Pós-condições:	Nenhum registro do sistema deve ser alterado pela realização dessa funcionalidade.
Fluxo de Eventos Principal
1.	O ator seleciona no menu “Produto” a opção “Listar”;
2.	O sistema exibe uma tela com a lista completa dos Produtos ordenado alfabeticamente por: nome do Produto, banco.
Fluxo Secundário 2
1.	No primeiro passo do fluxo principal, não há nenhum Produto cadastrado;
2.	O sistema permanece na mesma tela e exibe uma mensagem informando que não existe nenhum Produto cadastrado.
Requisitos Não Funcionais Específicos	-

[UC07] Inserir Cliente
Identificador:	[UC 07]
Descrição:	Insere um Cliente no sistema.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O ator deve estar logado no sistema. Não deve haver nenhum Cliente já cadastrada com o mesmo nome.
Pós-condições:	Haverá um novo Cliente cadastrado no sistema.
Fluxo de Eventos Principal
1.	O ator seleciona no menu “Cliente” a opção “Cadastrar”;
2.	O sistema exibe o formulário de cadastro de um novo Cliente;
3.	O ator informa os dados do Cliente a ser cadastrado;
4.	O ator clica no botão “OK”;
5.	O sistema cadastra as informações na base e retorna para o formulário de cadastro apresentando os campos limpos.


[UC08] Remover Cliente
Identificador:	[UC 04]
Descrição:	Remove um Cliente do sistema e todos os registros relativos a ele.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O Cliente que se deseja remover deve estar cadastrado no sistema. 
Pós-condições:	O registro do Cliente e todos os outros registros relativos não se encontrarão mais no sistema.
Fluxo de Eventos Principal
1.	O ator seleciona o ícone de remoção de uma das entradas presentes na lista de Cliente;
2.	O sistema exibe uma tela contendo um formulário com as informações do respectivo Cliente e o botão “Excluir”;
3.	O ator seleciona o botão “Excluir”;
4.	O sistema exibe uma mensagem informando que o Cliente e outros registros relacionados a ele serão removidos do sistema e pede a confirmação do usuário;
5.	O ator confirma a exclusão;
Fluxo Secundário 1
3.	No passo quatro do fluxo principal, o ator seleciona o botão “Cancelar”;
4.	O sistema retorna para a tela de listar Clientes.
Fluxo Secundário 2
3.	No passo seis do fluxo principal, o ator não confirma a exclusão;
4.	O sistema retorna para a tela de listar de Clientes.
Requisitos Não Funcionais Específicos	-

 [UC09] Atualizar Cliente

Identificador:	[UC 09]
Descrição:	Atualiza as informações de um Cliente.
Ator:	Administrador do sistema.
Prioridade:	Importante
Pré-condições:	O Cliente a ser alterado deve estar presente no sistema.
Pós-condições:	Os dados do Cliente informado na alteração serão persistidos no sistema.
Fluxo de Eventos Principal
6.	O ator seleciona o ícone de alteração de uma das entradas presentes na lista de Cliente;
7.	O sistema exibe uma tela contendo um formulário com as informações do respectivo Cliente e o botão “Alterar”;
8.	O ator altera as informações desejadas;
9.	O ator seleciona o botão “Alterar”;
10.	O sistema persiste os novos dados do Cliente e volta para a tela de Clientes.
Fluxo Secundário 1
3.	No passo cinco do fluxo principal, o ator seleciona o botão “Cancelar”;
4.	O sistema retorna para a tela de listar Clientes.
Fluxo Secundário 2
3.	No passo quatro do fluxo principal, o ator altera os dados do Cliente deixando-os iguais ao de outra já cadastrada;
4.	O sistema exibe uma mensagem avisando que já existe um Cliente cadastrado com esses dados e permanece na mesma tela com os campos preenchidos.
Requisitos Não Funcionais Específicos	-

[UC10] Listar Cliente

Identificador:	[UC 10]
Descrição:	Lista os Clientes que estão cadastradas no sistema.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O usuário deve estar logado no sistema.
Pós-condições:	Nenhum registro do sistema deve ser alterado pela realização dessa funcionalidade.
Fluxo de Eventos Principal
3.	O ator seleciona no menu “Cliente” a opção “Listar”;
4.	O sistema exibe uma tela com a lista completa dos Clientes ordenado alfabeticamente por: nome do Cliente, banco.
Fluxo Secundário 2
3.	No primeiro passo do fluxo principal, não há nenhum Cliente cadastrado;
4.	O sistema permanece na mesma tela e exibe uma mensagem informando que não existe nenhum Cliente cadastrado.
Requisitos Não Funcionais Específicos	-

[UC11] Inserir Funcionário
Identificador:	[UC 11]
Descrição:	Insere um funcionário no sistema.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O ator deve estar logado no sistema. Não deve haver nenhum Funcionário  já cadastrado com o mesmo nome.
Pós-condições:	Haverá um novo Funcionário cadastrado no sistema.
Fluxo de Eventos Principal
1.	O ator seleciona no menu “Funcionário” a opção “Cadastrar”;
2.	O sistema exibe o formulário de cadastro de um novo Funcionário;
3.	O ator informa os dados do funcionário a ser cadastrado;
4.	O ator clica no botão “OK”;
5.	O sistema cadastra as informações na base e retorna para o formulário de cadastro apresentando os campos limpos.

[UC12] Remover Funcionário
Identificador:	[UC 12]
Descrição:	Remove um Funcionário do sistema e todos os registros relativos a ele.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O Funcionário que se deseja remover deve estar cadastrado no sistema. 
Pós-condições:	O registro do Funcionário e todos os outros registros relativos não se encontrarão mais no sistema.
Fluxo de Eventos Principal
1.	O ator seleciona o ícone de remoção de uma das entradas presentes na lista de Funcionário;
2.	O sistema exibe uma tela contendo um formulário com as informações do respectivo projeto e o botão “Excluir”;
3.	O ator seleciona o botão “Excluir”;
4.	O sistema exibe uma mensagem informando que o Funcionário e outros registros relacionados a ele serão removidos do sistema e pede a confirmação do usuário;
5.	O ator confirma a exclusão;
Fluxo Secundário 1
5.	No passo quatro do fluxo principal, o ator seleciona o botão “Cancelar”;
6.	O sistema retorna para a tela de listar Funcionário.
Fluxo Secundário 2
5.	No passo seis do fluxo principal, o ator não confirma a exclusão;
6.	O sistema retorna para a tela de listar de Funcionário.
Requisitos Não Funcionais Específicos	-

[UC13] Atualizar Funcionário

Identificador:	[UC 13]
Descrição:	Atualiza as informações de um Funcionário.
Ator:	Administrador do sistema.
Prioridade:	Importante
Pré-condições:	O Funcionário a ser alterado deve estar presente no sistema.
Pós-condições:	Os dados do Funcionário informado na alteração serão persistidos no sistema.
Fluxo de Eventos Principal
11.	O ator seleciona o ícone de alteração de uma das entradas presentes na lista de Funcionário;
12.	O sistema exibe uma tela contendo um formulário com as informações do respectivo Funcionário e o botão “Alterar”;
13.	O ator altera as informações desejadas;
14.	O ator seleciona o botão “Alterar”;
15.	O sistema persiste os novos dados do Funcionário e volta para a tela de Funcionários.
Fluxo Secundário 1
5.	No passo cinco do fluxo principal, o ator seleciona o botão “Cancelar”;
6.	O sistema retorna para a tela de listar Funcionários.
Fluxo Secundário 2
5.	No passo quatro do fluxo principal, o ator altera os dados do Funcionário deixando-os iguais ao de outra já cadastrada;
6.	O sistema exibe uma mensagem avisando que já existe um Funcionário cadastrado com esses dados e permanece na mesma tela com os campos preenchidos.
Requisitos Não Funcionais Específicos	-

[UC14] Listar Funcionário

Identificador:	[UC 14]
Descrição:	Lista os Funcionário que estão cadastradas no sistema.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O usuário deve estar logado no sistema.
Pós-condições:	Nenhum registro do sistema deve ser alterado pela realização dessa funcionalidade.
Fluxo de Eventos Principal
5.	O ator seleciona no menu “Funcionário” a opção “Listar”;
6.	O sistema exibe uma tela com a lista completa dos Funcionário ordenado alfabeticamente por: nome do projeto, banco.
Fluxo Secundário 2
5.	No primeiro passo do fluxo principal, não há nenhum Funcionário cadastrado;
6.	O sistema permanece na mesma tela e exibe uma mensagem informando que não existe nenhum Funcionário cadastrado.
Requisitos Não Funcionais Específicos	-

[UC15] Controlar Estoque de Produtos

Identificador:	[UC 15]
Descrição:	Controla a quantidade de produtos que estão cadastrados no estoque.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O usuário deve estar logado no sistema.
Pós-condições:	Nenhum registro do sistema deve ser alterado pela realização dessa funcionalidade.
Fluxo de Eventos Principal
7.	O ator seleciona no menu “Produto” a opção “Controlar Estoque”;
8.	O sistema exibe uma tela com a lista completa dos produtos ordenada alfabeticamente por: nome do projeto, de acordo com o banco, informando a respectiva quantidade dos produtos.
Fluxo Secundário 2
7.	No primeiro passo do fluxo principal, não há nenhum produto cadastrado;
8.	O sistema permanece na mesma tela e exibe uma mensagem informando que não existe nenhum produto cadastrado.
Requisitos Não Funcionais Específicos	-

[UC16] Gerenciar Estoque de Produtos

Identificador:	[UC 16]
Descrição:	Gerencia os produtos cadastrados de acordo com o que se tem no estoque.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O usuário deve estar logado no sistema.
Pós-condições:	Nenhum registro do sistema deve ser alterado pela realização dessa funcionalidade.
Fluxo de Eventos Principal
9.	O ator seleciona no menu “Produto” a opção “Gerenciar Estoque”;
10.	O sistema exibe uma tela com a lista completa dos produtos ordenado alfabeticamente por: nome do produto, de acordo com o banco. Listando produtos por quantidade de acordo com o estoque;
Fluxo Secundário 2
9.	No primeiro passo do fluxo principal, não há nenhum produto cadastrado;
10.	O sistema permanece na mesma tela e exibe uma mensagem informando que não existe nenhum produto cadastrado.
Requisitos Não Funcionais Específicos	-


[UC17] Realizar Vendas
Identificador:	[UC 17]
Descrição:	Realiza vendas de produtos que estão cadastrados no sistema e que contém pelo menos um produto em estoque. Ao fazer a venda é retirado do estoque a quantidade vendida.
Atores:	Vendedores
Prioridade:	Essencial
Pré-condições:	O usuário deve estar logado no sistema.
Pós-condições:	O ator deixa de ter acesso às funcionalidades do sistema. O sistema retorna à tela inicial. Alterando a quantidade de estoque de acordo com a quantidade de produtos vendidos.
Fluxo de Eventos Principal
1.	O ator clica no botão “Voltar”;
2.	O sistema volta para o menu.
Requisitos Não Funcionais Específicos	-

 [UC18] Extrair Relatórios

Identificador:	[UC 18]
Descrição:	Relatórios são feitos a partir de dados coletados pelas vendas dos produtos.
Ator:	Administrador do sistema.
Prioridade:	Essencial
Pré-condições:	O usuário deve estar logado no sistema.
Pós-condições:	Nenhum registro do sistema deve ser alterado pela realização dessa funcionalidade.
Fluxo de Eventos Principal
11.	O ator seleciona no menu “Relatório” a opção “Extrair”;
12.	O sistema exibe uma tela com a informação completa dos produtos ordenado alfabeticamente por: nome do projeto, banco. Mostrando as respectivas vendas.
Fluxo Secundário 2
11.	No primeiro passo do fluxo principal, não há nenhum produto cadastrado;
12.	O sistema permanece na mesma tela e exibe uma mensagem informando que não existe relatório.
Requisitos Não Funcionais Específicos	-
