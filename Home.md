## 🧾 Visão Geral
O projeto "APP Recursos Humanos" é uma aplicação de gestão de Recursos Humanos que permite o registo e o controlo de funcionários, departamentos e atividades administrativas. O sistema suporta diferentes níveis de acesso: Funcionário, Gestor de Departamento e Administrador.

## 👥 Tipos de Utilizador e Funcionalidades
### 1. Funcionário
Atualização de Dados Pessoais: Ver e editar informações como Nome, Morada, Telemóvel, NIF, Sexo, IBAN e Doenças.​

Consulta e Gestão de Férias: Verificar o número de dias de férias disponíveis e solicitar dias de férias.​

Registo de Faltas: Consultar faltas justificadas e injustificadas.​

Visualização de Salário: Consultar o salário com base no número de faltas e função.​

Horário de Trabalho e Folgas: Ver o horário de trabalho e dias de folga.​

### 2. Gestor de Departamento
Gestão de Funcionários: Ver e gerir os funcionários do seu departamento.​

Atribuição de Horários: Definir e ajustar os horários de trabalho dos funcionários do seu departamento.​

Aprovação de Férias: Aprovar ou rejeitar pedidos de férias dos funcionários do seu departamento.​

Relatórios de Presença: Criar relatórios sobre a presença e as faltas dos funcionários do seu departamento.​

### 3. Administrador
Gestão Completa: Criar, editar e remover funcionários e departamentos.​

Acesso Total: Ver e modificar todos os dados do sistema.​

Configuração do Sistema: Ajustar configurações globais e permissões de utilizadores.

## 🗂️ Estrutura do Projeto
### O projeto está organizado da seguinte forma:
* `ADC/`
* `├── data/                         # Dados persistentes em formato JSON`
* `│   ├── departamentos.json        # Registo da informação dos departamentos`
* `│   └── funcionarios.json         # Registo da informação dos funcionários`
* `│`
* `├── source/                       # Código-fonte principal`
* `│   ├── __pycache__/              # Cache gerada automaticamente pelo Python`
* `│   ├── app.py                    # Ponto de entrada principal da aplicação`
* `│   ├── auth.py                   # Sistema de autenticação (login)`
* `│   ├── departamentos.py          # Funções de gestão de departamentos`
* `│   ├── funcionarios.py           # Funções de gestão de funcionários`
* `│   ├── funcoes.py                # Funções diversas`
* `│   └── menu.py                   # Menus e navegação da interface`
* `│`
* `├── .gitignore                    # Ficheiros/pastas ignorados pelo Git`
* `└── README.md                     # Documentação inicial do projeto`

## 🛠️ Tecnologias Utilizadas
Linguagem de Programação: Python 3​

**Bibliotecas/Módulos:** json, getpass
* Utilização do json: Manipulação de ficheiros
* Utilização do getpass: Para colocar inputs sem que eles sejam vistos. (Simular a introdução de uma palavra-passe)​

Armazenamento dos Dados: Ficheiros locais (JSON).​

## 🚀 Como Executar o Projeto
### 1. Clonar o Repositório:
> `git clone https://github.com/gabrielpedro06/ADC.git`
> `cd ADC`

### 2. Executar a aplicação:
> `python app.py`

## 📌 Notas Adicionais
As contas dos utilizadores são previamente criadas no código. Consulte o ficheiro _funcionarios.json_ para obter as credenciais padrão.​

Certifique-se que os ficheiros na pasta data/ estão corretamente formatados e acessíveis.​
