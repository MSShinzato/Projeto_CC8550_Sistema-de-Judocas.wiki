# Projeto CC8550 - Sistema de Judocas

## 1 Introdução

### 1.1 Propósito

Este documento define os requisitos específicos para o Sistema para a Federação Piauiense de Judô e detalha as especificações das funcionalidades, capacidades, atributos críticos e outras características do sistema proposto.


### 1.2 Escopo

O Sistema prosposto irá ajudar na parte adminstrativa da Federação Piauiense de Judô (FPIJ), sendo responsável por manter dados cadastrais de alunos e professores filiados à mesma, bem como das entidades e outras entidades que oferecem prática de Judô no estado do Piauí. Será responsável também por gerenciar e emitir a carteira de filiado da Federação. 
Atualmente a FPIJ já utiliza um pequeno banco de dados desenvolvido com a tecnologia Microsoft Access que armazena do registro dos filiados da federação. Este projeto visa realizar uma remodelagem do sistema existente e a migração dos dados já existentes, minimizando a inconsistência e a redundância de dados do sistema atual.

### 1.3 Stakeholders Principais

Durante as entrevistas foram encontrados os seguites Stakeholders: 
*	Presidente da Federação Piauiense de Judô;
*	Secretário da Federação Piauiense de Judô;
*	Os atletas e professores filiados à Federação

### 1.4 Acrônimos e Abreviações

| Acrônimos/Abreviação | Termo Expandido |
|---------|----------------------------------------|
|FPIJ | 	Federação Piauiense de Judô do Piauí |
|SGBD |	Sistema Gerenciador de Banco de Dados |
|RF 	|Requisito Funcional |
|RNF 	|Requisito Não Funcional |
|Banco de Dados Embarcado |	Banco de dados embutido na aplicação, sem a necessidade de uma instalação à parte|
|GUI |	Interface Gráfica de Usuário (Graphic User Interface)|


## 2 Restrições

### 2.1 Restrições de Equipe e Processo de Desenvolvimento

Uma restrição é o fato de a equipe ser formada por apenas dois desenvolvedores, que ficaram responsáveis tanto pela parte de projeto do sistema, quanto pela administração do banco de dados e pela implementação do sistema.

### 2.2 Restrições Ambientais e de Tecnologia

Pelo fato de a Federação não poder bancar os custos da compra de ambientes integrados para desenvolvimento e sistemas de gerenciamento de banco de dados proprietários, a implementação do sistema proposto deverá ser baseada em software livre.

### 2.3 Restrições de Entrega e Implantação

Deve-se preferencialmente optar pela utilização de um SGBD embarcado, evitando assim que o usuário tenha necessidade de instalar e configurar o mesmo além da própria instalação da aplicação.

## 3. RISCOS 
### 3.1 Riscos Tecnológicos

O principal risco é a migração de dados, sujeita a conflitos de generalização (quando um atributo ou classe assume valor de muitos atributos ou representa várias classes em outro banco de dados) e conflitos de tipos de dados (um tipo de dado difere de outro tipo de dado do atributo com mesmo significado em outro banco de dados). A aplicação atual é totalmente baseada no Microsoft Access que é uma tecnologia proprietária. O Sistema proposto deverá utilizar um Sistema Gerenciador de Banco de Dados (SGBD) livre que melhor se adeque ao problema. As adaptações podem representar também riscos no que diz respeito ao prazo de entrega.

### 3.2 Riscos de Habilidades e Recursos

Apesar do time de desenvolvedores ter familiaridade com Java, existe o fato de não terem antes executado migração de dados de tabelas não normalizadas.

## 4. Requisitos Funcionais 
### 4.1 Funcionalidades Principais 
#### 4.1.1 Características Essenciais 
*	Cadastro de Alunos (Inserção, Atualização, Busca e Deleção) 
*	Cadastro de Professores (Inserção, Atualização, Busca e Deleção) 
*	Cadastro de Entidades (Inserção, Atualização, Busca e Deleção) 
#### 4.1.2 Características de Alto Valor 
*	Emissão de relatórios de Alunos, Entidades e Professores 
*	Emissão da Carteira de Filiado 
*	Relatório de aniversariantes do mês 
### 4.2 Atores 

| Nome do Ator	| Descrição  |
|---------|----------------------------------------|
|Secretário|	Responsável pela utilização direta do sistema, cadastrando aluno, professores, entidades e emitindo carteira de filiados. 
|Professor |	Informa seus dados para que o Secretário possa cadastrá-lo; Recebe a carteira de filiado gerada pelo sistema. 
|Aluno	| Informa seus dados para que o Secretário possa cadastrá-lo; Recebe a carteira de filiado gerada pelo sistema.|

#### 4.2.1 Ator: Secretário

Esta pessoa é responsável pela utilização direta do sistema, cadastrando alunos, professores, entidades e emitindo carteira de filiados. 
A esta pessoa não é necessário ter um alto grau de escolaridade, bastando um grau equivalente ao Ensino Médio. Mas é preciso que tenha familiaridade com o sistema operacional Microsoft Windows, além de habilidades de digitação. Esta pessoa será treinada para utilizar o sistema.

#### 4.2.2 Ator: Professor

Esta pessoa não irá interagir diretamente com o sistema. É responsável por informar os dados para que o Secretário possa cadastrá-lo no sistema e receber a carteira assim gerada.

#### 4.2.3 Ator: Aluno

Esta pessoa não irá interagir diretamente com o sistema. É responsável por informar os dados para que o Secretário possa cadastrá-lo no sistema e receber a carteira assim gerada.

### 4.3 Casos de Uso

| Caso de Usos| E1 - Adicionar Aluno                                                                                                                                          |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Atores             | Primário: Secretário<br>Secundário: Aluno, Professor|
| Descrição | Registra dados do aluno no sistema. |
| Prioridade| Alta|
| Risco|  Baixo|
| Pré-condições      | 1. O secretário está com o sistema iniciado na tela principal.<br> 2. A taxa de filiação já foi paga;|
|Trigger |O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação;|
|Fluxo de Eventos |1. O Aluno ou Professor solicita filiação de um aluno;<br>2. O Secretário seleciona a opção “Cadastrar Aluno” do sistema;<br>3. O Sistema exibe a tela de cadastro de alunos;<br>4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado;<br>5. O Secretário insere os dados do Aluno no sistema;<br>6. O Secretário seleciona a opção “Confirmar Cadastro”;<br>7. O Sistema confirma a filiação do Aluno e fornece o número de filiado;|
|Fluxo Alternativo| 6.a Dados inválidos foram fornecidos;<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;<br>6.a.2 Retorna para o passo 3;<br>6.b Dados obrigatórios não foram fornecidos;<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>6.b.2 Retorna para o passo 3.|
| Pós-condição       | 1. O Sistema emitir carteira de filiado.|
|Requisitos nãofuncionais relacionados| E1-1. Usabilidade<br>E1-2. Confiabilidade|


| Caso de Usos| E2 - Buscar Aluno                                                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Atores             | Primário: Secretário|
| Descrição | Pesquisa por alunos cadastrados no sistema. |
| Prioridade| Alta|
| Risco|  Baixo|
| Pré-condições      | 1. Já existem alunos cadastrados no sistema;<br>2. O secretário já sabe qual aluno vai buscar e algumas dados sobre ele;<br>3. O secretário está com o sistema iniciado na tela principal.|
|Trigger |O Secretário necessita dos dados de um aluno; Atualização de aluno;|
|Fluxo de Eventos |1. O Secretário seleciona a opção “Pesquisar Aluno” no sistema;<br>2. O Sistema exibe a tela de busca de alunos;<br>3. O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;<br>4. O Secretário seleciona a opção “Buscar”;<br>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.|
|Fluxo Alternativo| 4.a O Sistema não encontrou nenhum Aluno com os dados informados;<br>4.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos;<br>4.a.2 Retorna para o passo 2.|
| Pós-condição       | N/D.|
|Requisitos nãofuncionais relacionados| E1-1. Performance|

| Caso de Usos| E3 – Atualizar Aluno                                                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Atores             | Primário: Secretário<br>Secundário:Aluno, Professor|
| Descrição | Atualiza os dados pessoais de um aluno previamente cadastrado no sistema. |
| Prioridade| Alta|
| Risco|  Baixo|
| Pré-condições      | 1. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema;<br>2. O secretário está com o sistema iniciado na tela principal.|
|Trigger |Mudanças nos dados pessoais do Aluno são notificados ao Secretário por Professor ou Aluno.|
|Fluxo de Eventos |1. O Secretário seleciona a opção “Atualizar Aluno” no sistema;<br>2. O Sistema exibe a tela de atualização de alunos;<br>3. O Secretário fornece ao sistema o número de registro do Aluno a ser atualizado;<br>4. O Sistema exibe os dados do Aluno a ser atualizado;<br>5. O Secretário fornece os novos dados do Aluno;<br>6. O Secretário seleciona a opção “Atualizar Dados”;<br>7. O Sistema confirma a atualização dos dados do Aluno;|
|Fluxo Alternativo| 3.a. O Secretário não sabe o número de registro do Aluno;<br>3.a.1 O Secretário seleciona a opção “Procurar Aluno”;<br>3.a.2 O Sistema mostra a tela de busca de alunos;<br>3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;<br>3.a.4 O Secretário seleciona a opção “Buscar”;<br>3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.<br>3.a.6 O Secretário seleciona o Aluno que está procurando;<br>6.a Dados inválidos foram fornecidos;<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;<br>6.a.2 Retorna para o passo 3.<br>6.b Dados obrigatórios não foram fornecidos;<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>6.b.2 Retorna para o passo 3.|
| Pós-condição       | N/D.|
|Requisitos nãofuncionais relacionados| E1-1. Usabilidade<br>E1-2. Confiabilidade|

| Caso de Usos| E4 - Adicionar Professor                                                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Atores             | Primário: Secretário<br>Secundário: Professor|
| Descrição | Registra um professor no sistema. |
| Prioridade| Alta|
| Risco|  Baixo|
| Pré-condições      | 1. O secretário está com o sistema iniciado na tela principal.<br>2. O Professor foi autorizado pela Federação para ministar aulas de judô;|
|Trigger |O Professor solicita ao secretário sua filiação.|
|Fluxo de Eventos |1. O Professor solicita seu cadastro;<br>2. O Secretário seleciona a opção “Cadastrar Professor” no sistema;<br>3. O Sistema exibe a tela de cadastro de professore;<br>4. Se o Professor já tem registro no Sistema como Aluno;<br>4.1 O Secretário seleciona a opção “Buscar Filiado”;<br>4.2 O Sistema mostra a tela de busca de filiados;<br>4.3 O Secretário informa os dados que sabe sobre o Professor;<br>4.4 O Secretário seleciona a opção “Buscar”;<br>4.5 O Sistema mostra uma lista de possíveis Professores;<br>4.6 O Secretário seleciona o professor que está procurando;<br>5. Senão;<br>5.1 O Secretário insere os dados do Professor ao Sistema;<br>6. O Secretário insere as Entidades em que o professor ministra aulas;<br>7. O Secretário seleciona a opção “Confirmar Cadastro”;<br>8. O Sistema confirma o cadastro do Professor e informa o número de filiado do mesmo;|
|Fluxo Alternativo| 4.4.a O Sistema não encontra nenhum Professor;<br>4.4.a.1 O Sistema informa que não encontrou nenhum resultado para aquela busca;<br>4.4.a.1 Retorna para o passo 4.2;<br> 7.a Dados inválidos foram fornecidos;<br>7.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;<br>7.a.2 Retorna para o passo 3.<br>7.b Dados obrigatórios não foram fornecidos;<br>7.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>7.b.2 Retorna para o passo 3.|
| Pós-condição       | N/D.|
|Requisitos nãofuncionais relacionados| E1-1. Usabilidade<br>E1-2. Confiabilidade|

| Caso de Usos| E5 - Buscar Professor                                                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Atores             | Primário: Secretário|
| Descrição | Pesquisa por professores cadastrados no sistema. |
| Prioridade| Alta|
| Risco|  Baixo|
| Pré-condições      | 1. Já existem professores cadastrados no sistema;<br>2. O secretário já sabe qual professor vai buscar e algumas dados sobre ele;<br>3. O secretário está com o sistema iniciado na tela principal.|
|Trigger |O Secretário necessecita dos dados de um professor; Atualização de professor.|
|Fluxo de Eventos |1. O Secretário seleciona a opção “Pesquisar Professor” no sistema;<br>2. O Sistema exibe a tela de busca de professores;<br>3. O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;<br>4. O Secretário seleciona a opção “Buscar”;<br>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando|
|Fluxo Alternativo| 4.a O Sistema não encontrou nenhum Professor com os dados informados;<br>4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos;<br>4.a.2 Retorna para o passo 2.|
| Pós-condição       | N/D.|
|Requisitos nãofuncionais relacionados| E1-1. Performance|

| Caso de Usos| E6 – Atualizar Professor                                                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Atores             | Primário: Secretário Secundário: Professor|
| Descrição | Atualiza os dados pessoais de um professor previamente cadastrado no sistema. |
| Prioridade| Alta|
| Risco|  Baixo|
| Pré-condições      | 1. O Secretário sabe o número de registro do Professor, ou sabe outras informações para que possa localizá-lo no sistema;<br>2. O Secretário está com o sistema iniciado na tela principal.|
|Trigger |Mudanças nos dados pessoais do Professor são notificados ao Secretário pelo mesmo.|
|Fluxo de Eventos |1. O Secretário seleciona a opção “Atualizar Professor” no sistema;<br>2. O Sistema exibe a tela de atualização de professores;<br>3. O Secretário fornece ao sistema o número de registro do Professor a ser atualizado;<br>4. O Sistema exibe os dados do Professor a ser atualizado;<br>5. O Secretário fornece os novos dados do Professor;<br>6. O Secretário seleciona a opção “Atualizar Dados”;<br>7. O Sistema confirma a atualização dos dados do Professor;|
|Fluxo Alternativo|3.a. O Secretário não sabe o número de registro do Professor;<br>3.a.1 O Secretário seleciona a opção “Procurar Professor”;<br>3.a.2 O Sistema mostra a tela de busca de professores;<br>3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;<br>3.a.4 O Secretário seleciona a opção “Buscar”;<br>3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando;<br>3.a.6 O Secretário seleciona o Professor que está procurando.<br>6.a Dados inválidos foram fornecidos;<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;<br>6.a.2 Retorna para o passo;<br>3.6.b Dados obrigatórios não foram fornecidos;<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>6.b.2 Retorna para o passo 3.|
| Pós-condição       | N/D.|
|Requisitos nãofuncionais relacionados| E1-1. Usabilidade<br>E1-2. Confiabilidade|

| Caso de Usos| E7 - Adicionar Entidade                                                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Atores             | Primário: Secretário|
| Descrição | Registra uma Entidade no sistema. |
| Prioridade| Alta|
| Risco|  Baixo|
| Pré-condições      | 1. O secretário está com o sistema iniciado na tela principal.|
|Trigger |Uma nova entidade oferecer prática de Judô;|
|Fluxo de Eventos |1. O Professor informa que ministra aulas em uma entidade que ainda não está cadastrada no sistema e fornece-lhe os dados sobre a Entidade;<br>2. O Secretário seleciona a opção “Cadastrar Entidade” no sistema;<br>3. O Sistema exibe a tela de cadastro de entidades;<br>4. O Secretário insere os dados da Entidade no Sistema;<br>5. O Secretário seleciona a opção “Confirmar Cadastro”;<br>6. O Sistema confirma o cadastro da Entidade.|
|Fluxo Alternativo| 5.a Dados inválidos foram fornecidos;<br>5.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;<br>5.a.2 Retorna para o passo 3. 5.b Dados obrigatórios não foram fornecidos;<br>5.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>5.b.2 Retorna para o passo 3.|
| Pós-condição       | N/D.|
|Requisitos nãofuncionais relacionados| E1-1. Usabilidade<br>E1-2. Confiabilidade|

| Caso de Usos| E8 - Buscar Entidade                                                                                                                                        |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Atores             | Primário: Secretário|
| Descrição | Pesquisa por entidades cadastradas no sistema. |
| Prioridade| Alta|
| Risco|  Baixo|
| Pré-condições      | 1. Já existem entidades cadastradas no sistema;<br>2. O secretário já sabe qual entidade vai buscar e algumas dados sobre ela;<br>3. O secretário está com o sistema iniciado na tela principal.|
|Trigger |O Secretário necessecita dos dados de um entidade; Atualização de entidade;|
|Fluxo de Eventos |1. O Secretário seleciona a opção “Pesquisar Entidades” no sistema;<br>2. O Sistema exibe a tela de busca de entidades;<br>3. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;<br>4. O Secretário seleciona a opção “Buscar”;<br>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidadees que o Secretário estava procurando.|
|Fluxo Alternativo| 4.a O Sistema não encontrou nenhuma Entidade com os dados informados<br>4.a.1 O Sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos;<br>4.a.2 Retorna para o passo 2.|
| Pós-condição       | N/D.|
|Requisitos nãofuncionais relacionados| E1-1. Performance|

| Caso de Usos| E9 - Atualizar Entidade                                                                                                                                        |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Atores             | Primário: Secretário|
| Descrição | Atualiza os dados de uma Entidade previamente cadastrada no sistema. |
| Prioridade| Alta|
| Risco|  Baixo|
| Pré-condições      | 1. O Secretário está com o sistema iniciado na tela principal.|
|Trigger |Mudanças nos dados da Entidade são notificados ao Secretário.|
|Fluxo de Eventos |1. O Secretário seleciona a opção “Atualizar Entidade” no sistema;<br>2. O Sistema exibe a tela de atualização de entidades;<br>3. O Secretário fornece ao sistema o número de registro da Entidade a ser atualizada;<br>4. O Sistema exibe os dados da Entidade a ser atualizada;<br>5. O Secretário fornece os novos dados da Entidade;<br>6. O Secretário seleciona a opção “Atualizar Dados”;<br>7. O Sistema confirma a atualização dos dados da Entidade;|
|Fluxo Alternativo| 3.a. O Secretário não sabe o número de registro da Entidade;<br>3.a.1 O Secretário seleciona a opção “Procurar Entidade”;<br>3.a.2 O Sistema mostra a tela de busca de entidades;<br>3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;<br>3.a.4 O Secretário seleciona a opção “Buscar”;<br>3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando;<br>3.a.6 O Secretário seleciona a Entidade que está procurando.<br>6.a Dados inválidos foram fornecidos;<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;<br>6.a.2 Retorna para o passo 3.<br>6.b Dados obrigatórios não foram fornecidos;<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>6.b.2 Retorna para o passo 3.|
| Pós-condição       | N/D.|
|Requisitos nãofuncionais relacionados| E1-1. Usabilidade<br>E1-2. Integridade de Dados|