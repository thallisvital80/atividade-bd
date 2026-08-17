# Atividade Teórica: Usuários Especialistas, IA e Distribuição Segura de Dados

**Aluno(s):** Thallis Gabriel

**Turma:** Banco de Dados 2026

**Data:** 17/08/2026

**Repositório do Git:** https://github.com/thallisvital80/atividade-bd

## Resumo Executivo

## 1. Desenvolvimento Teórico

### 1.1 O que é o DBA e quais suas funções?
O DBA (Database Administrator) é o profissional responsável por administrar e proteger o banco de dados. Ele cuida da organização dos dados, controla o acesso dos usuários, define permissões e garante a integridade e o bom funcionamento do banco.

No cenário de uso de IA, o DBA é importante para controlar o que os usuários especialistas podem consultar. Ele pode, por exemplo, limitar o acesso a dados sensíveis e impedir que consultas geradas pela IA prejudiquem a segurança ou o desempenho do banco.


### 1.2 Perfis de usuários de banco de dados
Existem diferentes tipos de usuários de banco de dados. Os programadores de aplicações desenvolvem sistemas que utilizam o banco. Os usuários sofisticados possuem conhecimento técnico e conseguem realizar consultas diretamente. Os usuários especialistas utilizam seus conhecimentos da área junto com ferramentas de análise, podendo agora contar também com IA para criar consultas SQL. Já os usuários navegantes normalmente utilizam sistemas e relatórios prontos, sem precisar conhecer SQL.

Neste cenário, o usuário especialista é o principal foco porque possui maior liberdade para consultar os dados. Com o uso de IA, ele consegue gerar consultas mais complexas rapidamente, aumentando tanto a produtividade quanto os riscos de acessar dados indevidos ou executar consultas muito pesadas.


### 1.3 Riscos do uso de IA por usuários especialistas
O uso de IA para gerar consultas pode trazer alguns riscos. A IA pode criar consultas com erros de lógica, mostrando resultados incorretos. Também pode gerar consultas que exponham dados pessoais, como CPF e endereço.

Outro problema são consultas muito pesadas, que podem deixar o banco lento. Além disso, usuários podem enviar informações do banco para ferramentas de IA externas, causando vazamento de dados. Por isso, as consultas geradas pela IA precisam de controle e revisão.


### 1.4 Distribuição segura de dados
A distribuição dos dados deve seguir o princípio do menor privilégio, dando a cada usuário somente o acesso necessário. No PostgreSQL, isso pode ser feito com roles e permissões específicas.

Também podem ser usadas views para mostrar apenas as colunas e linhas necessárias, evitando a exposição de dados sensíveis. Consultas muito pesadas podem ser controladas com limites de tempo e monitoramento. Além disso, logs ajudam a identificar quem acessou ou modificou os dados.

Essas medidas também ajudam a empresa a seguir a LGPD, protegendo dados pessoais e evitando acessos desnecessários.


### 1.5 Atuação do DBA no cenário de IA
Nesse cenário, o DBA deve controlar os acessos, acompanhar as consultas geradas pela IA e identificar operações lentas ou suspeitas. Ele também deve criar políticas de segurança, orientar os usuários sobre o uso correto da IA e cuidar da performance, dos índices e dos backups.

Assim, o DBA ajuda a garantir que a IA seja usada de forma segura sem prejudicar o banco de dados.


### 1.6 Análise crítica: qual a melhor abordagem?
Na nossa opinião, a melhor opção não é proibir o uso de IA, mas também não liberar acesso total ao banco. O ideal é permitir que os usuários utilizem IA com permissões limitadas, views, controle de consultas e auditoria.

Dessa forma, a empresa consegue aproveitar a praticidade da IA sem deixar os dados desprotegidos. O DBA continua sendo importante para definir e fiscalizar essas regras.


## 2. Exemplos e Casos
Exemplo de View

Uma view pode esconder informações que não são necessárias para o usuário:

CREATE VIEW clientes_visiveis AS
SELECT id, nome, email, cidade
FROM clientes;

Assim, o usuário consegue consultar alguns dados dos clientes sem ter acesso direto a informações como CPF e endereço.

Exemplo de Role e Permissão

Podemos criar uma role para um usuário que trabalha com consultas:

CREATE ROLE analista_ia NOLOGIN;

GRANT SELECT ON clientes_visiveis TO analista_ia;

Dessa forma, a role pode consultar a view, mas não precisa ter acesso total à tabela de clientes.

Caso prático: sistema de vendas

Em uma empresa de vendas, os usuários especialistas podem utilizar IA para gerar consultas sobre produtos e vendas. Para evitar problemas, eles podem receber acesso somente às views necessárias, enquanto dados pessoais dos clientes ficam protegidos. O DBA acompanha os acessos e limita consultas que possam prejudicar o banco.

## 3. Referências
https://www.postgresql.org/docs/

https://www.postgresql.org/docs/current/user-manag.html

https://www.postgresql.org/docs/current/ddl-rowsecurity.html

https://www.postgresql.org/docs/current/sql-createview.html

https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm

## 4. Conclusões
Com este trabalho, podemos entender que o uso de IA facilita a criação de consultas, mas também pode trazer riscos para os dados. Por isso, é importante limitar os acessos, proteger informações pessoais e acompanhar as consultas realizadas.

O DBA tem um papel importante nesse processo, garantindo a segurança, a integridade e o bom funcionamento do banco. Assim, a IA pode ser utilizada de forma útil sem comprometer a segurança dos dados.

## Link do Repositório Git
https://github.com/thallisvital80/atividade-bd
