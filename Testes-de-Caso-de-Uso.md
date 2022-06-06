# Caso de Teste E1 - Adicionar Aluno
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |                     |
|-----------|-----------------|---------------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |                     |
| Cenário 3 | Fluxo principal | Fluxo alternativo 2 |                     |
| Cenário 4 | Fluxo principal | Fluxo alternativo 1 | Fluxo alternativo 2 |

## Tabela de Decisão

| ID                      | 1 | 2 | 3 | 4 |
|-------------------------|---|---|---|---|
| ID Filiado              | válido  |  válido | válido  | válido  |
| Nome Filiado            | válido  |  válido | não informado  |  válido |
| Registro CBJ Filiado    | válido  | inválido | não informado  | inválido |
| Data Nascimento Filiado | válido  | válido  | não informado  |  válido |
| Data Cadastro Filiado   | válido  |  válido | válido  | válido  |
| Telefone1 Filiado       | válido  |  válido | não informado  |  válido |
| Telefone2 Filiado       | válido  |  válido |  válido | válido  |
| E-mail Filiado          | válido  | inválido | não informado  | não informado  |
| CPF Filiado             | válido  | inválido | não informado  | não informado  |
| Número RG               | válido  | inválido | não informado  | inválido  |
| Órgão Expedidor RG      | válido  |  válido | não informado  |  válido |
| Cor Faixa               | válido  |  válido | não informado  | válido  |
| Data de Entrega Faixa   | válido  |  válido |  válido |  válido |
| Rua                     | válido  |  válido | não informado  | válido  |
| Número                  | válido  | válido  | não informado  |  válido |
| Bairro                  | válido  | válido  | não informado  | válido  |
| Cidade                  | válido  | válido  | não informado  |  válido |
| Estado                  | válido  | válido  | não informado  |  válido |
| CEP                     | válido  |  válido | não informado  |  válido |
| Entidade                     | válido  |  válido | não informado  |  válido |
| CNPJ                     | válido  |  válido | não informado  |  válido |

## Roteiro de teste
### Cenário 1

1. Aluno/Professor solicita o cadastro no sistema;
2. Aluno/Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Aluno";
6. Secretário entra com as informações fornecidas pelo Aluno/Professor;
   1. Secretário entra com o nome "José Silva";
   2. Secretário entra com a Data de Nascimento "12/07/1998";
   3. Secretário entra com o e-mail "jose.silva98gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
   6. Secretário entra com o CPF "12345678901";
   7. Secretário entra com o RG "551234567";
   8. Secretário entra com o órgão "SSP";
   9. Secretário entra com a Cor da Faixa "Marron";
   10. Secretário entra com a data de Entrega da Faixa "29/11/2020;
   11. Secretário entra com o nome da rua "Rua São Caetano";
   12. Secretário entra com o nome do bairro "Centro";
   13. Secretário entra com o nome da cidade "Teresina";
   14. Secretário entra com o UF "PI";
   15. Secretário entra com o CEP "029540-100";
   16. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   17. Secretário entra com o CNPJ "42639601000199";
7. Secretário clica no botão "Cadastrar";
8. Aparece mensagem de Aluno cadastrado com sucesso;

### Cenário 2

1. Aluno/Professor solicita o cadastro no sistema;
2. Aluno/Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Aluno";
6. Secretário entra com as informações fornecidas pelo Aluno/Professor;
   1. Secretário entra com o nome "José Silva";
   2. Secretário entra com a Data de Nascimento "12/07/1998";
   3. Secretário entra com o e-mail "jose.silva98gmai.com";
   4. Secretário entra com o telefone "(100)912345678";
   5. Secretário entra com o telefone "(100)912345679";
   6. Secretário entra com o CPF "12345678901";
   7. Secretário entra com o RG "551234567";
   8. Secretário entra com o órgão "SSP";
   9. Secretário entra com a Cor da Faixa "Marron";
   10. Secretário entra com a data de Entrega da Faixa "29/11/2020;
   11. Secretário entra com o nome da rua "Rua São Caetano";
   12. Secretário entra com o nome do bairro "Centro";
   13. Secretário entra com o nome da cidade "Teresina";
   14. Secretário entra com o UF "PI";
   15. Secretário entra com o CEP "029540-100";
   16. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   17. Secretário entra com o CNPJ "42639601000199";
7. Secretário clica no botão "Cadastrar";
8. Aparece a mensagem informando que algum dado(s) informado(s) é inválido;
9. Secretário envia um e-mail avisando que os dados não foram informados coretamente;
10. Secretário sai da tela de cadastro;


### Cenário 3

1. Aluno/Professor solicita o cadastro no sistema;
2. Aluno/Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Aluno";
6. Secretário entra com as informações fornecidas pelo Aluno/Professor;
7. O Aluno/Professor não informa os dados para o Secretário;
8. Aparece a mensagem informando que algum dado(s) informado(s) não foi/foram informado(s);
9. Secretário envia um e-mail avisando que os dados não foram informados coretamente;
10. Secretário sai da tela de cadastro;

### Cenário 4

1. Aluno/Professor solicita o cadastro no sistema;
2. Aluno/Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Aluno";
6. Secretário entra com as informações fornecidas pelo Aluno/Professor;
   1. Secretário entra com o nome "José Silva";
   2. Secretário entra com a Data de Nascimento "12/07/1998";
   3. Secretário entra com o e-mail "jose.silva98gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
   6. Secretário entra com o CPF "123456789";
   7. Secretário entra com o RG "";
   8. Secretário entra com o órgão "SSP";
   9. Secretário entra com a Cor da Faixa "Marron";
   10. Secretário entra com a data de Entrega da Faixa "29/11/2020;
   11. Secretário entra com o nome da rua "Rua São Caetano";
   12. Secretário entra com o nome do bairro "Centro";
   13. Secretário entra com o nome da cidade "Teresina";
   14. Secretário entra com o UF "PI";
   15. Secretário entra com o CEP "029540-100";
   16. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   17. Secretário entra com o CNPJ "42639601000199";
7. Secretário clica no botão "Cadastrar";
8. Aparece a mensagem informando que algum dado(s) informado(s) é/são inválido(s) e/ou não foi/foram informado(s);
9. Secretário envia um e-mail avisando que os dados não foram informados coretamente;
10. Secretário sai da tela de cadastro;

# Caso de Teste E2 - Buscar Aluno
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |
|-----------|-----------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |

## Tabela de Decisão

| ID                      | 1 | 2 |
|-------------------------|---|---|
| ID Filiado              | válido | inválido  |
| Nome Filiado            | válido | inválido  |
| Registro CBJ Filiado    | válido | inválido  |

## Roteiros de teste
### Cenário 1

1. Secretário acessa a opção "Pesquisar Aluno";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Aluno;
   1. Secretário entra com o ID "3331L";
   2. Secretário entra com o nome "José Alves";
   3. Secretário entra com o Regitro CBJ "123456789-2";
4. Secretário aperta o botão "Buscar";
5.  Sistema traz as informações referentes ao Aluno;

### Cenário 2

1. Secretário acessa a opção "Pesquisar Aluno";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Aluno;
   1. Secretário entra com o ID "3332L";
   2. Secretário entra com o nome "José Silva";
   3. Secretário entra com o Regitro CBJ "123456789-1";
4. Secretário aperta o botão "Buscar";
5. Sistema não encontra o Aluno;
   1. Sistema informa que o Aluno não está cadastrado;
   2. Sistema retorna para a tela de pesquisa;

# Caso de Teste E3 - Atualizar Aluno
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |                     |
|-----------|-----------------|---------------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |                     |
| Cenário 3 | Fluxo principal | Fluxo alternativo 2 |                     |
| Cenário 4 | Fluxo principal | Fluxo alternativo 3 |                     |
| Cenário 5 | Fluxo principal | Fluxo alternativo 2 | Fluxo alternativo 3 |

## Tabela de Decisão

| ID                      | 1 | 2 | 3 | 4 | 5 |
|-------------------------|---|---|---|---|---|
| Telefone1 Filiado       | válido  | -| válido | não informado  |  válido |
| Telefone2 Filiado       | válido  | -| válido |  válido | válido  |
| E-mail Filiado          | válido  | -|inválido | não informado  | não informado  |
| Cor Faixa               | válido  |  -|válido | não informado  | válido  |
| Data de Entrega Faixa   | válido  |  -|válido |  válido |  válido |
| Rua                     | válido  |  -|válido | não informado  | válido  |
| Número                  | válido  | -|válido  | não informado  |  válido |
| Bairro                  | válido  | -|válido  | não informado  | válido  |
| Cidade                  | válido  | -|válido  | não informado  |  válido |
| Estado                  | válido  | -|válido  | não informado  |  válido |
| CEP                     | válido  |  -|válido | não informado  |  válido |
| Entidade                | válido  |  -|válido | não informado  |  válido |
| CNPJ                    | válido  |  -|válido | não informado  |  válido |

### Cenário 1

1. Secretário entra na tela de "Atualizar Aluno";
2. Sistema informa os dados que precisam ser atualizados;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-100";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "42639601000199";
   3. Secretário entra com o e-mail "jose.silva98gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;

### Cenário 2

1. Secretário acessa a opção "Pesquisar Aluno";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Professor;
   1. Secretário entra com o ID "3334L";
   2. Secretário entra com o nome "José Flores";
   3. Secretário entra com o Regitro CBJ "123456789-4";
4. Secretário aperta o botão "Buscar";
5. Sistema traz uma lista com os possíveis Professores;
6. Secretário seleciona o professor;

### Cenário 3

1. Secretário entra na tela de "Atualizar Aluno";
2. Sistema informa os dados que estão inválidos;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-100";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "42639601000199";
   3. Secretário entra com o e-mail "jose.silva98gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;

### Cenário 4

1. Secretário entra na tela de "Atualizar Aluno";
2. Sistema informa os dados não cadastrados;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-100";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "42639601000199";
   3. Secretário entra com o e-mail "jose.silva98gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;

### Cenário 5

1. Secretário entra na tela de "Atualizar Aluno";
2. Sistema informa os dados que são inválidos e/ou não foram cadastrados;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-100";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "42639601000199";
   3. Secretário entra com o e-mail "jose.silva98gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;

# Caso de Teste E4 - Adicionar Professor
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |                     |
|-----------|-----------------|---------------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |                     |
| Cenário 3 | Fluxo principal | Fluxo alternativo 2 |                     |
| Cenário 4 | Fluxo principal | Fluxo alternativo 3 |                     |
| Cenário 5 | Fluxo principal | Fluxo alternativo 2 | Fluxo alternativo 3 |


## Tabela de Decisão

| ID                      | 1 | 2 | 3 | 4 |
|-------------------------|---|---|---|---|
| ID Filiado              | válido  |  válido | válido  | válido  |
| Nome Filiado            | válido  |  válido | não informado  |  válido |
| Registro CBJ Filiado    | válido  | inválido | não informado  | inválido |
| Data Nascimento Filiado | válido  | válido  | não informado  |  válido |
| Data Cadastro Filiado   | válido  |  válido | válido  | válido  |
| Telefone1 Filiado       | válido  |  válido | não informado  |  válido |
| Telefone2 Filiado       | válido  |  válido |  válido | válido  |
| E-mail Filiado          | válido  | inválido | não informado  | não informado  |
| CPF Filiado             | válido  | inválido | não informado  | não informado  |
| Número RG               | válido  | inválido | não informado  | inválido  |
| Órgão Expedidor RG      | válido  |  válido | não informado  |  válido |
| Cor Faixa               | válido  |  válido | não informado  | válido  |
| Data de Entrega Faixa   | válido  |  válido |  válido |  válido |
| Rua                     | válido  |  válido | não informado  | válido  |
| Número                  | válido  | válido  | não informado  |  válido |
| Bairro                  | válido  | válido  | não informado  | válido  |
| Cidade                  | válido  | válido  | não informado  |  válido |
| Estado                  | válido  | válido  | não informado  |  válido |
| CEP                     | válido  |  válido | não informado  |  válido |
| Entidade                     | válido  |  válido | não informado  |  válido |
| CNPJ                     | válido  |  válido | não informado  |  válido |

## Roteiro de teste
### Cenário 1

1. Professor solicita o cadastro no sistema;
2. Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Professor";
6. Secretário entra com as informações fornecidas pelo Professor;
   1. Secretário entra com o nome "José Flores";
   2. Secretário entra com a Data de Nascimento "12/07/1998";
   3. Secretário entra com o e-mail "jose.flores@gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
   6. Secretário entra com o CPF "12345678901";
   7. Secretário entra com o RG "551234567";
   8. Secretário entra com o órgão "SSP";
   9. Secretário entra com a Cor da Faixa "Marron";
   10. Secretário entra com a data de Entrega da Faixa "29/11/2020;
   11. Secretário entra com o nome da rua "Rua São Caetano";
   12. Secretário entra com o nome do bairro "Centro";
   13. Secretário entra com o nome da cidade "Teresina";
   14. Secretário entra com o UF "PI";
   15. Secretário entra com o CEP "029540-110";
   16. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   17. Secretário entra com o CNPJ "42639601000199";
7. Secretário clica no botão "Cadastrar";
8. Aparece mensagem de professor cadastrado com sucesso;

### Cenário 2

1. Professor solicita o cadastro no sistema;
2. Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Aluno";
6. Secretário entra com as informações fornecidas pelo Professor;
   1. Secretário entra com o nome "José Flores";
   2. Secretário entra com a Data de Nascimento "12/07/1998";
   3. Secretário entra com o e-mail "jose.flores98gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
   6. Secretário entra com o CPF "12345678901";
   7. Secretário entra com o RG "551234567";
   8. Secretário entra com o órgão "SSP";
   9. Secretário entra com a Cor da Faixa "Marron";
   10. Secretário entra com a data de Entrega da Faixa "29/11/2020;
   11. Secretário entra com o nome da rua "Rua São Caetano";
   12. Secretário entra com o nome do bairro "Centro";
   13. Secretário entra com o nome da cidade "Teresina";
   14. Secretário entra com o UF "PI";
   15. Secretário entra com o CEP "029540-110";
   16. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   17. Secretário entra com o CNPJ "42639601000199";
7. Secretário clica no botão "Cadastrar";
8. Aparece a mensagem informando que algum dado(s) informado(s) é inválido;
9. Secretário envia um e-mail avisando que os dados não foram informados coretamente;
10. Secretário sai da tela de cadastro;


### Cenário 3

1. Professor solicita o cadastro no sistema;
2. Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Professor";
6. Secretário entra com as informações fornecidas pelo Professor;
7. O Aluno/Professor não informa os dados para o Secretário;
8. Aparece a mensagem informando que algum dado(s) informado(s) não foi/foram informado(s);
9. Secretário envia um e-mail avisando que os dados não foram informados coretamente;
10. Secretário sai da tela de cadastro;

### Cenário 4

1. Professor solicita o cadastro no sistema;
2. Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Aluno";
6. Secretário entra com as informações fornecidas pelo Professor;
      1. Secretário entra com o nome "José Fl0r3s";
   2. Secretário entra com a Data de Nascimento "12/07/1998";
   3. Secretário entra com o e-mail "";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
   6. Secretário entra com o CPF "";
   7. Secretário entra com o RG "551234567";
   8. Secretário entra com o órgão "SSP";
   9. Secretário entra com a Cor da Faixa "Marron";
   10. Secretário entra com a data de Entrega da Faixa "29/11/2020;
   11. Secretário entra com o nome da rua "Rua São Caetano";
   12. Secretário entra com o nome do bairro "Centro";
   13. Secretário entra com o nome da cidade "Teresina";
   14. Secretário entra com o UF "PI";
   15. Secretário entra com o CEP "029540-110";
   16. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   17. Secretário entra com o CNPJ "42639601000199";
7. Secretário clica no botão "Cadastrar";
8. Aparece a mensagem informando que algum dado(s) informado(s) é/são inválido(s) e/ou não foi/foram informado(s);
9. Secretário envia um e-mail avisando que os dados não foram informados coretamente;
10. Secretário sai da tela de cadastro;

# Caso de Teste E5 - Buscar Professor
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |
|-----------|-----------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |

| ID                      | 1 | 2 |
|-------------------------|---|---|
| ID Filiado              | válido | inválido  |
| Nome Filiado            | válido | inválido  |
| Registro CBJ Filiado    | válido | inválido  |

## Roteiros de teste
### Cenário 1

1. Secretário acessa a opção "Pesquisar Professor";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Professor;
   1. Secretário entra com o ID "3334L";
   2. Secretário entra com o nome "José Flores";
   3. Secretário entra com o Regitro CBJ "123456789-4";
4. Secretário aperta o botão "Buscar";
5.  Sistema traz as informações referentes ao Professor;

### Cenário 2

1. Secretário acessa a opção "Pesquisar Professor";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Professor;
   1. Secretário entra com o ID "3330L";
   2. Secretário entra com o nome "Adriano Silva";
   3. Secretário entra com o Regitro CBJ "123456789-9";
4. Secretário aperta o botão "Buscar";
5. Sistema não encontra o Professor;
   1. Sistema informa que o Professor não está cadastrado;
   2. Sistema retorna para a tela de pesquisa;


# Caso de Teste E6 - Atualizar Professor
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |                     |
|-----------|-----------------|---------------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |                     |
| Cenário 3 | Fluxo principal | Fluxo alternativo 2 |                     |
| Cenário 4 | Fluxo principal | Fluxo alternativo 3 |                     |
| Cenário 5 | Fluxo principal | Fluxo alternativo 2 | Fluxo alternativo 3 |

## Tabela de Decisão

| ID                      | 1 | 2 | 3 | 4 | 5 |
|-------------------------|---|---|---|---|---|
| Telefone1 Filiado       | válido  | -| válido | não informado  |  válido |
| Telefone2 Filiado       | válido  | -| válido |  válido | válido  |
| E-mail Filiado          | válido  | -|inválido | não informado  | não informado  |
| Rua                     | válido  |  -|válido | não informado  | válido  |
| Número                  | válido  | -|válido  | não informado  |  válido |
| Bairro                  | válido  | -|válido  | não informado  | válido  |
| Cidade                  | válido  | -|válido  | não informado  |  válido |
| Estado                  | válido  | -|válido  | não informado  |  válido |
| CEP                     | válido  |  -|válido | não informado  |  válido |
| Entidade                | válido  |  -|válido | não informado  |  válido |
| CNPJ                    | válido  |  -|válido | não informado  |  válido |

## Roteiro de teste
### Cenário 1

1. Secretário entra na tela de "Atualizar Professor";
2. Sistema informa os dados que precisam ser atualizados;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-110";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "42639601000199";
   3. Secretário entra com o e-mail "jose.flores98gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;

### Cenário 2

1. Secretário acessa a opção "Pesquisar Professor";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Professor;
   1. Secretário entra com o ID "3334L";
   2. Secretário entra com o nome "José Flores";
   3. Secretário entra com o Regitro CBJ "123456789-4";
4. Secretário aperta o botão "Buscar";
5. Sistema traz uma lista com os possíveis Professores;
6. Secretário seleciona o professor;

### Cenário 3

1. Secretário entra na tela de "Atualizar Professor";
2. Sistema informa os dados que estão inválidos;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-110";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "42639601000199";
   3. Secretário entra com o e-mail "jose.flores98gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;

### Cenário 4

1. Secretário entra na tela de "Atualizar Professor";
2. Sistema informa os dados não cadastrados;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-110";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "42639601000199";
   3. Secretário entra com o e-mail "jose.flores98gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;

### Cenário 5

1. Secretário entra na tela de "Atualizar Professor";
2. Sistema informa os dados que são inválidos e/ou não foram cadastrados;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-110";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "42639601000199";
   3. Secretário entra com o e-mail "jose.flores98gmai.com";
   4. Secretário entra com o telefone "(96)912345678";
   5. Secretário entra com o telefone "(96)912345679";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;


# Caso de Teste E7 - Adicionar Entidade
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |                     |
|-----------|-----------------|---------------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |                     |
| Cenário 3 | Fluxo principal | Fluxo alternativo 2 |                     |
| Cenário 4 | Fluxo principal | Fluxo alternativo 1 | Fluxo alternativo 2 |

## Tabela de Decisão

| ID                      | 1 | 2 | 3 | 4 |
|-------------------------|---|---|---|---|
| Rua                     | válido  |  válido | não informado  | não informado  |
| Número                  | válido  | válido  | não informado  |  válido |
| Bairro                  | válido  | válido  | não informado  | válido  |
| Cidade                  | válido  | válido  | não informado  |  válido |
| Estado                  | válido  | válido  | não informado  |  válido |
| CEP                     | válido  |  válido | não informado  |  válido |
| Nome Entidade           | válido  |  válido | não informado  |  válido |
| CNPJ                    | válido  |  inválido | não informado  |  inválido |
| Telefone                | válido  | inválido| válido | não informado  |  não informado |

## Roteiro de teste
### Cenário 1

1. Professor solicita o cadastro no sistema;
2. Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Entidade";
6. Secretário entra com as informações fornecidas pelo Professor;
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-110";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "4263960100030";
   8. Secretário entra com o telefone "(96)11115555";
7. Secretário clica no botão "Cadastrar";
8. Aparece mensagem de Entidade cadastrada com sucesso;

### Cenário 2

1. Professor solicita o cadastro no sistema;
2. Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Entidade";
6. Secretário entra com as informações fornecidas pelo Professor;
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-110";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "42639601000199";
   8. Secretário entra com o telefone "(96)11125555"
7. Secretário clica no botão "Cadastrar";
8. Aparece mensagem de Entidade cadastrada com sucesso;

### Cenário 3

1. Professor solicita o cadastro no sistema;
2. Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Entidade";
6. Secretário entra com as informações fornecidas pelo Professor;
7. O professor não informa os dados da entidade;
8. Secretário envia um e-mail avisando que os dados não foram informados;
9. Secretário sai da tela de cadastro;

### Cenário 4

1. Professor solicita o cadastro no sistema;
2. Professor envia as informações para o Secretário;
3. Secretário acessa o software;
4. Secretário visualiza a tela principal do software;
5. Secretário acessa a tela de "Cadastrar Entidade";
6. Secretário entra com as informações fornecidas pelo Professor;
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-110";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "42639601000123";
   8. Telefone não é informado;
7. Secretário clica no botão "Cadastrar";
8. Secretário não consegue finalizar o cadastro;

# Caso de Teste E8 - Buscar Entidade
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |
|-----------|-----------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |

## Tabela de Decisão

| ID                      | 1 | 2 |
|-------------------------|---|---|
| CNPJ              |  válido |  inválido |
| Nome Entidade     |  válido |  inválido |

## Roteiros de teste
### Cenário 1

1. Secretário acessa a opção "Pesquisar Aluno";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Aluno;
   1. Secretário entra com o nome "Academia de Judô Jitakyoei";
   2. Secretário entra com o CNPJ "42639601000199";
4. Secretário aperta o botão "Buscar";
5.  Sistema traz as informações referentes a Entidade;

### Cenário 2

1. Secretário acessa a opção "Pesquisar Entidade";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Aluno;
   1. Secretário entra com o nome "Academia Jigoro kano";
   2. Secretário entra com o CNPJ "42639601000105";
4. Secretário aperta o botão "Buscar";
5. Sistema não encontra a Entidade;
   1. Sistema informa que a Entidade não está cadastrado;
   2. Sistema retorna para a tela de pesquisa;

# Caso de Teste E9 - Atualizar Entidade
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |                     |
|-----------|-----------------|---------------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |                     |
| Cenário 3 | Fluxo principal | Fluxo alternativo 2 |                     |
| Cenário 4 | Fluxo principal | Fluxo alternativo 3 |                     |
| Cenário 5 | Fluxo principal | Fluxo alternativo 2 | Fluxo alternativo 3 |

## Tabela de Decisão

| ID                      | 1 | 2 | 3 | 4 | 5 |
|-------------------------|---|---|---|---|---|
| Rua                     | válido  | -|válido | não informado  | não informado  |
| Número                  | válido  | -|válido  | não informado  |  válido |
| Bairro                  | válido  | -|válido  | não informado  | válido  |
| Cidade                  | válido  | -|válido  | não informado  |  válido |
| Estado                  | válido  | -|válido  | não informado  |  válido |
| CEP                     | válido  | -|válido | não informado  |  válido |
| Nome Entidade           | válido  |  válido|válido | não informado  |  válido |
| CNPJ                    | válido  |  válido|inválido | não informado  |  inválido |
| Telefone                | válido  | -|inválido| válido | não informado  |  não informado |

## Roteiro de teste
### Cenário 1

1. Secretário entra na tela de "Atualizar Entidade";
2. Sistema informa os dados que precisam ser atualizados;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-110";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "4263960100030";
   8. Secretário entra com o telefone "(96)11115555";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;

### Cenário 2

1. Secretário acessa a opção "Pesquisar Entidade";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Entidade;
   1. Secretário entra com o nome "Academia Jigoro kano";
   2. Secretário entra com o CNPJ "42639601000105";
4. Secretário aperta o botão "Buscar";
5. Sistema traz uma lista com os possíveis Entidades;
6. Secretário seleciona a Entidade;

### Cenário 3

1. Secretário entra na tela de "Atualizar Entidade";
2. Sistema informa os dados que estão inválidos;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-110";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "4263960100030";
   8. Secretário entra com o telefone "(96)11115555";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;

### Cenário 4

1. Secretário entra na tela de "Atualizar Entidade";
2. Sistema informa os dados não cadastrados;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-110";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "4263960100030";
   8. Secretário entra com o telefone "(96)11115555";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;

### Cenário 5

1. Secretário entra na tela de "Atualizar Entidade";
2. Sistema informa os dados que são inválidos e/ou não foram cadastrados;
3. Secretário informa o professor quais são os dados a serem atualizados;
4. Professor retorna com os dados;
5. Secretário entra com as informações fornecidas:
   1. Secretário entra com o nome da rua "Rua São Caetano";
   2. Secretário entra com o nome do bairro "Centro";
   3. Secretário entra com o nome da cidade "Teresina";
   4. Secretário entra com o UF "PI";
   5. Secretário entra com o CEP "029540-110";
   6. Secretárui entra com a entidade "Academia de Judô Jitakyoei";
   7. Secretário entra com o CNPJ "4263960100030";
   8. Secretário entra com o telefone "(96)11115555";
6. Sistema informa que foi atualizado com sucesso;
7. Secretário sai da tela de atualização;