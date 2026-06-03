## 1° passo:
**TEMA ESCOLHIDO** : Cadastro dos Filinhos

## 2° Passo:
**DEFINIÇÃO REQUISITOS**: 
	-> FIlinho
		- id
		- nome
		- peso
		- altura
		- cores predominantes
		- data do cadastro

-> Funções:
	- Criar usuários (filinho)
	- Listar usuários
	- Buscar usuários por ID
	- Editar usuários
	- Excluir usuários (caso erro de cadastro)

## 3° Passo:
**CRIAÇÃO DO PROJETO NO VSCODE**
-> Comando utilizado:
		- dotnet new webapi -n "Controle dos filhos"

## 4° Passo:
**CRIAÇÃO DA ESTRUTURA BÁSICA**
- Controllers 
	- -> Filhoscontrollers.cs
- Data
	- ->DataDbContext.cs
- Models
	- -> Filhos.cs

- Program.cs
- appsettings.json


## 5° Passo:
**CRIAÇÃO ENTIDADE**
- Criação dos requisitos de cadastro por public class no arquivo Models/Filhos.cs


## 6° Passo:
**ADIÇÃO FRAMEWORK** 
- Add Entity Framework pelo dotnet, implementado SQLite para melhor estudo.
	- Comando utilizado: dotnet add package Microsoft.EntityFrameworkCore.Sqlite

## 7° Passo:
**CRIAÇÃO DBCONTEXT**
- Criação realizada no arquivo Data/appdbcontext.cs

## 8° Passo:
**FAZER MIGRATION**
- Realização do migration com dotnet
	- Comando utilizado: dotnet ef migrations add InitialCreate
	- 2° Comando utlizado: dotnet ef database update
Tive alguns problemas para executar os comandos:
	- Após uso do 1° comando, foi necessário instalar o pacote que permite criar migrations pelo Entity Framework:
		- Comando utilizado: dotnet add package Microsoft.EntityFrameworkCore.Design
		- 2° comando utilizado: dotnet restore
		- 3° comando utilizado: dotnet build
		- Nova tentativa do comando InitialCreate 
		- Uso do 2° comando -  database update


## 9° Passo:
**IMPLEMENTAÇÃO CONTROLLER**
- Endpoints criados no arquivo "Controle dos Filhos.http"


