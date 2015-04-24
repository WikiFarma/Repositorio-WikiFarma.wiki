Tópico para adicionar os Requisitos não Funcionais. (RNFxx)
           Descreveremos a seguir, os requisitos que envolvem restrições e aspectos de qualidade do sistema para gerenciamento de farmácias e drogarias. Os requisitos não funcionais serão classificados em: requisitos de processo, requisitos externos e requisitos de produto.

4.1 Requisitos de Processo
4.1.1 [RNF01] Utilizar NetBeans como IDE de Desenvolvimento
Identificação	[NFR01] – Desenvolvimento em SCRUM
Casos de Uso relacionados	Todos.
Descrição	O sistema deve ser desenvolvido na IDE NetBeans 8.0, que tem suporte para Java Web, também compatível com o servidor Apache Tomcat 7.0. 
Prioridade	 Essencial	• Importante	• Desejável

4.1.2 [RNF02] Utilizar SCRUM como Metodologia de Desenvolvimento
Identificação	[NFR01] – Desenvolvimento em SCRUM
Casos de Uso relacionados	Todos.
Descrição	O SCRUM será a metodologia empregada, pois permite agilidade e participação ativa dos stakeholders. Além disso, como o sistema será gerenciado pela empresa desenvolvedora, não será necessária a geração de uma documentação formal extensa.
Prioridade	 Essencial	• Importante	• Desejável

4.1.3 [NFR03] - Desenvolvimento em Java Web
Identificação	[NFR02] – Desenvolvimento em Java
Casos de Uso relacionados	Todos.
Descrição	O sistema deve ser desenvolvido utilizando a linguagem Java Web compatível com o servidor Apache Tomcat 7.0.
Prioridade	 Essencial	• Importante	• Desejável
4.1.4 [NFR04] – Utilizar Banco de Dados MySql
Identificação	[NFR03] - Utilizar Banco de Dados MySql
Casos de Uso relacionados	Todos.
Descrição	A empresa dispõe de um serviço de banco de dados em MySql, contratado e não utilizado. Portanto, a aplicação deverá fazer desse serviço ocioso para persistência dos dados.
Prioridade	 Essencial	• Importante	• Desejável

4.2 Requisitos de Externos
4.2.1 [NRF05] - Tempo de Desenvolvimento
Identificação	[NRF04] - Tempo de Desenvolvimento
Casos de Uso relacionados	Todos.
Descrição	O tempo para desenvolvimento do sistema não deve ultrapassar o prazo previsto no documento de viabilidade, visto a urgência da solução descrita no mesmo documento. Dessa forma, o tempo de desenvolvimento total não pode ser superior 01/06/2015.
Prioridade	 Essencial	• Importante	• Desejável

4.2.2 [RNF06] - Custo de Desenvolvimento
Identificação	[NRF05] - Custo de Desenvolvimento
Casos de Uso relacionados	Todos.
Descrição	O custo de desenvolvimento não deve ultrapassar o valor estimado no documento de viabilidade. Então, para o trabalho de 2 meses temos que não se deve ultrapassar o valor de R$ 400,0.
Prioridade	 Essencial	• Importante	• Desejável

4.2.3 [RNF07] - Risco de Desenvolvimento
Identificação	[NRF05] - Custo de Desenvolvimento
Casos de Uso relacionados	Todos.
Descrição	Falta de conhecimento pleno do sistema pelos consultores; Programadores despreocupados com as necessidades organizacionais; Falta de dedicação de consultores em atender às necessidades dos usuários. Resultando em atraso do projeto.
Prioridade	 Essencial	• Importante	• Desejável


4.3 Requisitos de Produto
4.3.1 [RNF08] - Permissão
Identificação	[NRF06] - Permissão
Casos de Uso relacionados	Todos.
Descrição	Cada usuário só poderá realizar ações que foram permitidas a ele na hora do seu cadastro.
Prioridade	 Essencial	• Importante	• Desejável
4.3.2 [RNF09] - Backup
Identificação	[NRF07] - Backup
Casos de Uso relacionados	Todos.
Descrição	O sistema deverá disparar Backups agendados a fim de aumentar a segurança em caso de perda de dados pela empresa contratada para o serviço de hospedagem do banco.
Prioridade	 Essencial	• Importante	• Desejável
4.3.3 [RNF10] - Mensagens de Retorno
Identificação	[NRF08] – Mensagens de Retorno
Casos de Uso relacionados	Todos.
Descrição	O sistema deverá exibir uma mensagem na tela para toda ação do usuário, seja ela bem sucedida ou não, bem como uma descrição do motivo quando for necessário.
Prioridade	 Essencial	• Importante	• Desejável

4.3.4 [RNF11] - Menus bem Estruturados
Identificação	[NRF09] – Menus bem Estruturados
Casos de Uso relacionados	Todos.
Descrição	Os menus devem ser bem estruturados de modo a permitir uma navegação simples e intuitiva, proporcionando uma interface simples, melhorando a usabilidade.
Prioridade	 Essencial	• Importante	• Desejável

