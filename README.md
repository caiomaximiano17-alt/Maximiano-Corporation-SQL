# 🗄️ Maximiano Corporation - Banco de Dados Relacional em MySQL

Meu primeiro projeto prático de modelagem e consulta de dados relacionais desenvolvido para gerenciar funcionários, departamentos, fornecedores e compras na empresa fictícia **Maximiano Corporation**.

---

## 📌 Estrutura do Banco de Dados

O banco é composto por 4 tabelas interligadas através de Chaves Primárias (`PRIMARY KEY`) e Estrangeiras (`FOREIGN KEY`):

- **`Funcionarios`**: Cadastro de colaboradores (Nome, E-mail, Idade, Cidade, Estado).
- **`Departamento`**: Alocação de cargos e hierarquia vinculados aos funcionários.
- **`Fornecedores`**: Empresas parceiras e seus respectivos estados.
- **`item_pedido`**: Registro de ordens de compra, quantidades e preços unitários.

---

## 🛠️ Tecnologias e Recursos Utilizados

- **SGBD:** MySQL 8.0 / MySQL Workbench
- **Recursos SQL:**
  - Definição de Estrutura (`CREATE TABLE`, `DECIMAL`, `AUTO_INCREMENT`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`).
  - Manipulação de Dados (`INSERT INTO`, `UPDATE`).
  - Consultas Avançadas (`INNER JOIN`, `LEFT JOIN`, `LIKE`, `CONCAT`, Cálculos de Campos Derivados).

---

## 📊 Todos os códigos e Consulta Principal (Unindo as 4 Tabelas)

CREATE DATABASE Maximiano_Corporation;

USE Maximiano_Corporation;

-- Criacão das Tabelas --


create table Funcionarios(
id_funcionario int auto_increment primary key,
Nome varchar(100) not null unique,
Email varchar(100) not null unique,
Idade int not null,
Estado varchar(100) not null,
Cidade varchar(100) not null
);

desc Funcionarios;






create table Departamento(
id_setor int primary key,
Nome varchar(100) not null,
Cargo varchar(100),
Hierarquia varchar(100),
foreign key (nome) references funcionarios(nome)
);

desc departamento;





create table Fornecedores(
id_fornecedor int auto_increment primary key,
Nome_fornecedor varchar(100),
Estado varchar(100) not null
);

desc fornecedores;





create table item_pedido(
id_pedido int auto_increment primary key,
id_fornecedor int ,
Produto varchar(100) not null,
Quantidade int default 1,
Preco_Unitario decimal(10,2) not null,
Ordem_de_Compra varchar(100) not null,
foreign key (id_fornecedor) references fornecedores(id_fornecedor)
);




desc item_pedido;


-- Inserir Dados nas tabelas --





insert into Funcionarios (Nome, Email, Idade, Estado, Cidade)
values( 'Caio Maximiano', 'Caiomax@yahoo.com', '23', 'Rio de Janeiro', 'São Gonçalo'),
	  ( 'Sarah Maximiano', 'sarahmax@gmail.com', '24', 'São Paulo', 'Morumbi'),
	  ('Victor Maximiano', 'victorsantos@yahoo.com', '23', 'Ceará', 'Ceará'),
	  ('Sheila Maximiano', 'sheilateixeira@htotmail.com', '46', 'Rio Grande do Sul', 'Pelotas'),
	  ('Ismael Maximiano' ,'Ismaelmaximiano@yahoo.com', '51', 'Espirito Santo', 'Vitória');
      
 
 
 
 Select*from funcionarios;  


 
 
 insert into departamento (id_setor,Nome,Cargo,Hierarquia)
 values (1, 'Caio Maximiano', 'Ceo', 'Diretoria'),
        (2, 'Sarah Maximiano', 'Advogada', 'Sênior'),
        (3, 'Victor Maximiano', 'Analista de Logística', 'Pleno'),
        (4, 'Sheila Maximiano', 'Gerente', 'Supervisão'),
        (5, 'Ismael Maximiano', 'Diretor Financeiro', 'Executivo');
        
  
  
  
  select*from departamento;   


  
  
  
  insert into fornecedores(id_fornecedor, nome_fornecedor, estado)
  values('1', 'Informática&cia', 'São Paulo'),
		('2', 'Produtos de limpeza', 'Rio de Janeiro'),
        ('3', 'Manutenções Pai e Filho', 'Rio de Janeiro'),
        ('4', 'Materia de Construções', 'Minas Gerais'),
        ('5', 'Top Lanches', 'Rio de Janeiro');
        
 
  
  
  Select*from fornecedores;

  
  

  insert into item_pedido(id_fornecedor,produto,quantidade,preco_unitario,ordem_de_compra)
  values('1', 'Impressora', '5', '1200', 'Sheila Maximiano'),
		('1', 'Monitor', '6', '1300', 'Sheila Maximiano'),
        ('1', 'Teclado', '8', '350', 'Sheila Maximiano'),
        ('2', 'Vassoura', '5', '19.99', 'Victor Maximiano'),
        ('2', 'Pano de chão', '10', '2.99', 'Victor Maximiano'),
        ('3', 'Conserto da porta', '1', '250', 'Ismael Maximiano'),
        ('3', 'Manutenção do elevador', '2', '2000', 'Ismael Maximiano'),
        ('4', 'Porta de Madeira', '5', '1200', 'Ismael Maximiano'),
        ('1', 'Pizza', '4', '300', 'Caio Maximiano'),
        ('2', 'Sushi', '3', '120', 'Sarah Maximiano');
        
 
 
 
 select*from item_pedido;
 
 
 
 -- Unindo as 4 Tabelas --
 



SELECT 
    i.id_pedido,
    i.Produto,
    i.Quantidade,
    i.Preco_Unitario,
    (i.Quantidade * i.Preco_Unitario) AS Soma_total,
    f.Nome_fornecedor,
    func.Nome AS Funcionario_Responsavel,
    d.Cargo
FROM item_pedido i
INNER JOIN Fornecedores f ON i.id_fornecedor = f.id_fornecedor
INNER JOIN Funcionarios func ON i.Ordem_de_Compra LIKE CONCAT('%', func.Nome, '%')
INNER JOIN Departamento d ON func.Nome = d.Nome;





