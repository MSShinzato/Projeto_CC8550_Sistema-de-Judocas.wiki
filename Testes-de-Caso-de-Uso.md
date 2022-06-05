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


# Caso de Teste E2 - Buscar Aluno
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |
|-----------|-----------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |

## Tabela de Decisão

| ID                      | 1 | 2 |
|-------------------------|---|---|
| ID Filiado              | válido | não encontrado  |
| Nome Filiado            | válido | não encontrado  |
| Registro CBJ Filiado    | válido | não encontrado  |

## Roteiros de teste
### Cenário 1

1. Secretário acessa a opção "Pesquisar Aluno";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Aluno;
3.1. Secretário entra com o ID "3331L";
3.2. Secretário entra com o nome "José Alves";
3.3. Secretário entra com o Regitro CBJ "123456789-2";
4. Secretário aperta o botão "Buscar";
5.  Sistema traz as informações referentes ao Aluno;

### Cenário 2

1. Secretário acessa a opção "Pesquisar Aluno";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Aluno;
3.1. Secretário entra com o ID "3332L";
3.2. Secretário entra com o nome "José Silva";
3.3. Secretário entra com o Regitro CBJ "123456789-1";
4. Secretário aperta o botão "Buscar";
5. Sistema não encontra o Aluno;
5.1. Sistema informa que o Aluno não está cadastrado;
5.2. Sistema retorna para a tela de pesquisa;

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
| ID Filiado              | válido  | - |válido | válido  | válido  |
| Nome Filiado            | válido  |  válido|válido | não informado  |  válido |
| Registro CBJ Filiado    | válido  | válido |inválido | não informado  | inválido |
| Data Nascimento Filiado | válido  | -|válido  | não informado  |  válido |
| Data Cadastro Filiado   | válido  | -|válido | válido  | válido  |
| Telefone1 Filiado       | válido  | -| válido | não informado  |  válido |
| Telefone2 Filiado       | válido  | -| válido |  válido | válido  |
| E-mail Filiado          | válido  | -|inválido | não informado  | não informado  |
| CPF Filiado             | válido  | -|inválido | não informado  | não informado  |
| Número RG               | válido  | -|inválido | não informado  | inválido  |
| Órgão Expedidor RG      | válido  |  -|válido | não informado  |  válido |
| Cor Faixa               | válido  |  -|válido | não informado  | válido  |
| Data de Entrega Faixa   | válido  |  -|válido |  válido |  válido |
| Rua                     | válido  |  -|válido | não informado  | válido  |
| Número                  | válido  | -|válido  | não informado  |  válido |
| Bairro                  | válido  | -|válido  | não informado  | válido  |
| Cidade                  | válido  | -|válido  | não informado  |  válido |
| Estado                  | válido  | -|válido  | não informado  |  válido |
| CEP                     | válido  |  -|válido | não informado  |  válido |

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
| ID Filiado              |   |   |   |   |
| Nome Filiado            |   |   |   |   |
| Registro CBJ Filiado    |   |   |   |   |
| Data Nascimento Filiado |   |   |   |   |
| Data Cadastro Filiado   |   |   |   |   |
| Telefone1 Filiado       |   |   |   |   |
| Telefone2 Filiado       |   |   |   |   |
| E-mail Filiado          |   |   |   |   |


# Caso de Teste E5 - Buscar Professor
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |
|-----------|-----------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |

| ID                      | 1 | 2 |
|-------------------------|---|---|
| ID Filiado              | válido | não encontrado  |
| Nome Filiado            | válido | não encontrado  |
| Registro CBJ Filiado    | válido | não encontrado  |

## Roteiros de teste
### Cenário 1

1. Secretário acessa a opção "Pesquisar Professor";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Professor;
3.1. Secretário entra com o ID "3332L";
3.2. Secretário entra com o nome "Augusto Flores";
3.3. Secretário entra com o Regitro CBJ "123456789-3";
4. Secretário aperta o botão "Buscar";
5.  Sistema traz as informações referentes ao Professor;

### Cenário 2

1. Secretário acessa a opção "Pesquisar Professor";
2. É exibido a tela pelo sistema;
3. Secretário entra com as informações do Professor;
3.1. Secretário entra com o ID "3333L";
3.2. Secretário entra com o nome "Arthur Gomes";
3.3. Secretário entra com o Regitro CBJ "123456780-1";
4. Secretário aperta o botão "Buscar";
5. Sistema não encontra o Professor;
5.1. Sistema informa que o Professor não está cadastrado;
5.2. Sistema retorna para a tela de pesquisa;


# Caso de Teste E6 - Atualizar Professor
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
| ID Filiado              |   |   |   |   |
| Nome Filiado            |   |   |   |   |
| Registro CBJ Filiado    |   |   |   |   |
| Data Nascimento Filiado |   |   |   |   |
| Data Cadastro Filiado   |   |   |   |   |
| Telefone1 Filiado       |   |   |   |   |
| Telefone2 Filiado       |   |   |   |   |
| E-mail Filiado          |   |   |   |   |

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
| ID Filiado              |   |   |   |   |
| Nome Filiado            |   |   |   |   |
| Registro CBJ Filiado    |   |   |   |   |
| Data Nascimento Filiado |   |   |   |   |
| Data Cadastro Filiado   |   |   |   |   |
| Telefone1 Filiado       |   |   |   |   |
| Telefone2 Filiado       |   |   |   |   |
| E-mail Filiado          |   |   |   |   |
| CPF Filiado             |   |   |   |   |
| Número RG               |   |   |   |   |
| Órgão Expedidor RG      |   |   |   |   |
| Cor Faixa               |   |   |   |   |
| Data de Entrega Faixa   |   |   |   |   |
| Rua                     |   |   |   |   |

# Caso de Teste E8 - Buscar Entidade
## Tabela de Cenário

| Cenário 1 | Fluxo principal |                     |
|-----------|-----------------|---------------------|
| Cenário 2 | Fluxo principal | Fluxo alternativo 1 |

## Tabela de Decisão

| ID                      | 1 | 2 |
|-------------------------|---|---|
| ID Filiado              |   |   |
| Nome Filiado            |   |   |
| Registro CBJ Filiado    |   |   |
| Data Nascimento Filiado |   |   |
| Data Cadastro Filiado   |   |   |
| Telefone1 Filiado       |   |   |
| Telefone2 Filiado       |   |   |
| E-mail Filiado          |   |   |

# Caso de Teste E9 - Atualizar Entidade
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
| ID Filiado              |   |   |   |   |
| Nome Filiado            |   |   |   |   |
| Registro CBJ Filiado    |   |   |   |   |
| Data Nascimento Filiado |   |   |   |   |
| Data Cadastro Filiado   |   |   |   |   |
| Telefone1 Filiado       |   |   |   |   |
| Telefone2 Filiado       |   |   |   |   |
| E-mail Filiado          |   |   |   |   |