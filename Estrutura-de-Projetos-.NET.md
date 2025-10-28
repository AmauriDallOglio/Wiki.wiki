# Tipos de projetos .NET

O ecossistema .NET oferece uma variedade de modelos de projeto (templates) para diferentes tipos de aplicações. Compreender esses tipos é fundamental para iniciar um novo projeto com a estrutura correta para suas necessidades. Os mais comuns incluem:

Aplicativo de Console ( console ): Projetos de console são os mais simples, ideais para ferramentas de linha de comando, scripts, ou aplicações que não
requerem uma interface gráfica complexa. Eles executam uma sequência de operações e geralmente terminam após a conclusão da tarefa. São excelentes
para aprender os fundamentos do C# e do .NET.

API Web ASP.NET Core ( webapi ): Projetos de API Web são usados para construir serviços HTTP que expõem dados e funcionalidades através de endpoints
RESTful. São a espinha dorsal de muitas aplicações modernas, servindo como backend para aplicações web frontend (SPA), móveis ou outras APIs. Utilizam o
ASP.NET Core, que é otimizado para alto desempenho e escalabilidade.

Biblioteca de Classes ( classlib ): Uma biblioteca de classes é um projeto que contém classes e outros tipos que podem ser referenciados por outros projetos. Elas são usadas para encapsular lógica de negócios, modelos de dados, utilitários ou qualquer código reutilizável. Promovem a modularidade e a
reutilização de código em uma solução maior.

Aplicativo Web ASP.NET Core ( webapp ): Para aplicações web tradicionais com interface de usuário renderizada no servidor (Razor Pages ou MVC).

MAUI ( maui ): Para construir aplicações nativas multiplataforma para desktop e mobile a partir de uma única base de código.

xUnit ( xunit ) ou MSTest ( mstest ): Para projetos de testes unitários.

# Padrões de Projeto com .NET
Padrões de projeto são soluções reutilizáveis para problemas comuns de design de software. Eles são descrições de como resolver um problema que pode ser aplicado em diferentes situações. Usar padrões de projeto pode levar a um código mais robusto, flexível e fácil de manter. Nesta seção, exploraremos alguns padrões de projeto amplamente utilizados no desenvolvimento .NET.


## Singleton Pattern
O padrão Singleton garante que uma classe tenha apenas uma instância e fornece um ponto de acesso global a ela. É útil quando você precisa de uma única instância de uma classe para coordenar ações em todo o sistema, como um gerenciador de logs, um pool de conexões de banco de dados ou um objeto de configuração.


## Factory Pattern

O padrão Factory (Método de Fábrica) define uma interface para criar um objeto, mas permite que as subclasses decidam qual classe instanciar. Isso delega a responsabilidade de instanciação para as subclasses, tornando o sistema mais flexível e desacoplado. É útil quando o tipo exato de objeto a ser criado é determinado em tempo de execução.

## Repository Pattern

O padrão Repository (Repositório) isola a lógica de acesso a dados do restante da aplicação. Ele atua como uma camada de abstração entre o domínio da aplicação e a camada de persistência de dados. Isso torna o código mais testável, flexível e independente da tecnologia de banco de dados subjacente.

## Observer Pattern

O padrão Observer (Observador) define uma dependência um-para-muitos entre objetos, de modo que quando um objeto muda de estado, todos os seus dependentes são notificados e atualizados automaticamente. É comumente usado para implementar sistemas de eventos e notificações.


## Dependency Injection Pattern

O padrão Dependency Injection (Injeção de Dependência - DI) é um dos padrões mais importantes e amplamente utilizados no desenvolvimento .NET moderno,
especialmente com ASP.NET Core. Ele permite que você remova as dependências deuma classe de dentro da própria classe, injetando-as externamente. Isso leva a um código mais modular, testável e fácil de manter.

Inversão de Controle (IoC): DI é uma forma de Inversão de Controle, onde o controle da criação e gerenciamento de dependências é invertido do objeto para um container de DI. * Testabilidade: Com DI, você pode facilmente substituir EmailService por uma implementação de IEmailService para testes (um "mock"
ou "stub") que não envia e-mails reais, tornando os testes unitários mais rápidos e isolados. * Containers de DI: Frameworks como ASP.NET Core possuem containers de DI embutidos que gerenciam automaticamente a criação e injeção de dependências, simplificando muito o desenvolvimento.

# Arquitetura em Camadas

Uma arquitetura bem definida é fundamental para o sucesso de qualquer projeto de software, especialmente à medida que ele cresce em complexidade. A arquitetura em camadas é uma abordagem comprovada para organizar o código de uma aplicação em grupos lógicos (camadas), onde cada camada tem uma responsabilidade específica. Isso promove a separação de preocupações (Separation of Concerns - SoC), tornando a aplicação mais fácil de entender, manter e evoluir.

## Conceitos de Clean Architecture

A Clean Architecture, popularizada por Robert C. Martin (Uncle Bob), é um conjunto de princípios de design que visa criar sistemas com baixo acoplamento e alta coesão. A ideia central é organizar o software em camadas concêntricas, com as regras de negócio mais importantes e independentes no centro, e os detalhes deimplementação (como frameworks, bancos de dados e interfaces de usuário) nas camadas externas.

A regra mais importante da Clean Architecture é que as dependências só podem apontar para dentro. Ou seja, o código em uma camada externa só pode depender do código em uma camada interna. Nada em uma camada interna pode saber sobre qualquer coisa em uma camada externa.

As camadas típicas em uma Clean Architecture são:

1. Domain (Domínio): O coração da aplicação. Contém as entidades de negócio e as regras de negócio mais puras e independentes. A camada de Domínio é o núcleo da aplicação. Ela contém as entidades, os objetos de valor (Value Objects) e as regras de negócio que são independentes de qualquer outra camada. Esta camada não deve ter dependências de frameworks ou tecnologias externas.

2. Application (Aplicação): Orquestra o fluxo de dados e contém a lógica de aplicação (casos de uso). Depende do Domínio, mas não dos detalhes de implementação. A camada de Aplicação contém a lógica que é específica da aplicação, mas não do domínio. Ela orquestra as entidades de domínio para executar os casos de uso do sistema. Esta camada define interfaces para as dependências externas (como repositórios) que serão implementadas na camada de Infraestrutura.

3. Infrastructure (Infraestrutura): Contém as implementações concretas de interfaces definidas na camada de Aplicação, como acesso a banco de dados,
envio de e-mails, logging, etc. A camada de Infraestrutura é onde os detalhes de implementação vivem. Ela implementa as interfaces definidas nas camadas de Aplicação e Domínio. Esta é a camada que interage com o mundo exterior: bancos de dados, sistemas de arquivos, serviços de e-mail, APIs externas, etc.

4. Presentation (Apresentação): A camada mais externa, responsável pela interação com o usuário (UI) ou por expor uma API. Depende da camada de
Aplicação. A camada de Apresentação é o ponto de entrada da aplicação. Sua principal responsabilidade é receber as requisições do usuário (ou de outro sistema) e retornar uma resposta. Ela não deve conter lógica de negócio.

Em um projeto .NET, esta camada geralmente é implementada como:

* ASP.NET Core Web API: Para expor endpoints RESTful.
* ASP.NET Core Web App (MVC ou Razor Pages): Para aplicações web com interface de usuário.
* MAUI App: Para aplicações desktop ou mobile.
* Console App: Para ferramentas de linha de comando.


# Consumo de APIs HTTP com HttpClient

No desenvolvimento de aplicações modernas, é muito comum que elas precisem se comunicar com outros serviços através de APIs HTTP. O .NET fornece a classe
HttpClient para enviar requisições HTTP e receber respostas de recursos identificados por URIs. Este capítulo abordará como usar HttpClient de forma eficaz, incluindo boas práticas, tratamento de diferentes métodos HTTP, serialização/deserialização de JSON e tratamento de erros.

HttpClient é a classe principal no .NET para fazer requisições HTTP. Ela fornece uma API simples para enviar requisições GET, POST, PUT, DELETE e outras, e para lidar com as respostas. É importante entender que HttpClient foi projetado para ser reutilizado ao longo da vida de uma aplicação, e não instanciado para cada requisição.

Embora instanciar HttpClient uma única vez seja uma boa prática, gerenciar sua vida útil e configurações pode ser complexo em aplicações maiores. Para isso, o .NET Core introduziu IHttpClientFactory. Evite criar uma nova instância de HttpClient para cada requisição. Use uma única instância estática ou
IHttpClientFactory . * Use IHttpClientFactory : Em aplicações ASP.NET Core, sempre prefira IHttpClientFactory para gerenciar HttpClient s. * Tratamento de Erros: Sempre inclua blocos try-catch para lidar com HttpRequestException e outras exceções de rede. * Timeouts: Configure timeouts para suas requisições para evitar que a aplicação fique travada esperando por uma resposta que nunca chega. Isso pode ser feito no HttpClient ou via CancellationTokenSource.

# Serialização e deserialização JSON

Para trabalhar com APIs RESTful, é essencial converter objetos C# para JSON (serialização) e JSON para objetos C# (deserialização). O .NET 5+ inclui
System.Text.Json como a biblioteca padrão, que é de alto desempenho e eficiente. Alternativamente, Newtonsoft.Json (Json.NET) é uma opção popular e madura.  Para consumir APIs que exigem autenticação, você pode configurar o HttpClient para incluir os cabeçalhos de autenticação necessários. Impotante saber ao consumir APIs HTTP em aplicações .NET usando a classe HttpClient . 

Cobrimos a importância de reutilizar instâncias de HttpClient e a melhor prática de usar IHttpClientFactory em aplicações ASP.NET Core para gerenciar a vida útil e a configuração dos clientes HTTP. Exploramos como realizar diferentes tipos de requisições (GET, POST, PUT, DELETE), como serializar e deserializar dados JSON usando System.Text.Json , e a importância do tratamento robusto de erros e timeouts. Finalmente, vimos como configurar a autenticação para acessar APIs protegidas. Com este conhecimento, você está bem equipado para integrar sua aplicação .NET com uma variedade de serviços externos.

# Testes Unitários com xUnit ou MSTest

Testes unitários são uma parte fundamental do desenvolvimento de software moderno. Eles permitem verificar se pequenas unidades de código (métodos, classes) funcionam como esperado, de forma isolada. Isso ajuda a identificar bugs precocemente, facilita a refatoração e garante a qualidade e a manutenibilidade do código. Neste capítulo, focaremos em como escrever testes unitários em .NET usando frameworks populares como xUnit ou MSTest.

xUnit.net é um framework de teste de unidade gratuito, de código aberto e orientado à comunidade para .NET. É uma escolha popular devido à sua simplicidade e extensibilidade. Para usá-lo, você precisa criar um projeto de teste e adicionar os pacotes NuGet necessários.

## Estrutura de um teste unitário

Um teste unitário geralmente segue o padrão Arrange-Act-Assert (AAA):

* Arrange (Preparar): Configure o ambiente de teste, inicialize objetos, prepare dados de entrada.
* Act (Agir): Execute a ação que você deseja testar (chame o método ou a função).
* Assert (Verificar): Verifique se o resultado da ação é o esperado

## Testes de integração

Enquanto testes unitários focam em unidades isoladas, testes de integração verificam a interação entre diferentes componentes ou camadas da aplicação (e.g., serviço de aplicação com repositório, ou API com banco de dados). Eles são mais lentos que os testes unitários, mas fornecem maior confiança na funcionalidade geral do sistema.Em ASP.NET Core, é comum usar WebApplicationFactory<TStartup> para criar um servidor de teste em memória que pode ser usado para enviar requisições HTTP para sua API, simulando um ambiente real sem a necessidade de implantar a aplicação.

A importância dos testes unitários para a qualidade e manutenibilidade do software. Configuramos um projeto de teste xUnit e aprendemos
a estruturar testes usando o padrão Arrange-Act-Assert. Exploramos como usar a biblioteca Moq para simular dependências e isolar unidades de código, tornando os testes mais focados e rápidos. Além disso, abordamos brevemente os testes de integração com WebApplicationFactory para verificar a interação entre componentes e a importância da métrica de cobertura de código. Dominar essas técnicas de teste é crucial para construir aplicações .NET robustas e confiáveis.

# Persistência com Entity Framework Core

Persistência de dados é a capacidade de armazenar e recuperar informações de forma duradoura, geralmente em um banco de dados. No ecossistema .NET, o Entity Framework Core (EF Core) é o Object-Relational Mapper (ORM) oficial e mais popular. Um ORM permite que você interaja com o banco de dados usando objetos C# e LINQ (Language Integrated Query), em vez de escrever SQL diretamente. Isso acelera o desenvolvimento e torna o código mais fácil de manter.

Um ORM (Object-Relational Mapper) é uma ferramenta que mapeia objetos de um domínio de aplicação para tabelas em um banco de dados relacional. Ele atua como uma ponte entre o mundo orientado a objetos da sua aplicação e o mundo relacional do banco de dados.

# Configuração do Entity Framework Core

Para usar o EF Core em seu projeto, você precisará instalar os pacotes NuGet apropriados e configurar o contexto do banco de dados.

O DbContext é a ponte principal entre suas entidades de domínio e o banco de dados. Ele representa uma sessão com o banco de dados e permite que você consulte e salve dados.

Em uma aplicação ASP.NET Core, você registra o DbContext no sistema de injeção de dependência, geralmente no Program.cs (ou Startup.cs ).

# Code First vs Database First

O EF Core suporta dois fluxos de trabalho principais para interagir com o banco de dados:
* Code First: Você define seu modelo de domínio (suas classes C#) primeiro, e o EF Core gera o esquema do banco de dados (tabelas, colunas, relacionamentos) com base nesse modelo. Este é o fluxo de trabalho mais comum e recomendado para novos projetos.
* Database First: Você tem um banco de dados existente, e o EF Core gera as classes C# (entidades e DbContext ) a partir desse esquema. Útil para integrar aplicações com bancos de dados legados.

# Migrations

Migrations (Migrações) são uma funcionalidade do EF Core que permite gerenciar alterações no esquema do banco de dados de forma incremental e controlada. Cadamigração representa um conjunto de alterações (ex: adicionar uma nova tabela, adicionar uma coluna) que podem ser aplicadas ao banco de dados.

No terminal, na pasta do projeto que contém o DbContext (ex: MinhaApp.Infrastructure ), execute: dotnet ef migrations add InitialCreate
Este comando criará uma nova pasta Migrations no seu projeto, contendo arquivos C# que descrev em as operações de banco de dados necessárias para criar ou atualizar o esquema.

Aplicar a migração ao banco de dados, para aplicar as alterações ao banco de dados, execute: dotnet ef database update . Este comando criará o banco de dados (se não existir) e aplicará todas as migrações pendentes. Você pode executar este comando em qualquer ambiente (desenvolvimento, produção).

Para reverter para uma migração anterior (ou remover todas as migrações e o banco de dados), você pode especificar o nome da migração de destino:
dotnet ef database update NomeDaMigracaoAnterior
dotnet ef database update 0


