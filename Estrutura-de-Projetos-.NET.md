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
System.Text.Json como a biblioteca padrão, que é de alto desempenho e eficiente. Alternativamente, Newtonsoft.Json (Json.NET) é uma opção popular e madura.  Para consumir APIs que exigem autenticação, você pode configurar o HttpClient para incluir os cabeçalhos de autenticação necessários. Impotante saber ao consumir APIs HTTP em aplicações .NET usando a classe HttpClient . Cobrimos a importância de reutilizar instâncias de HttpClient e
a melhor prática de usar IHttpClientFactory em aplicações ASP.NET Core para gerenciar a vida útil e a configuração dos clientes HTTP. Exploramos como realizar diferentes tipos de requisições (GET, POST, PUT, DELETE), como serializar e deserializar dados JSON usando System.Text.Json , e a importância do tratamento robusto de erros e timeouts. Finalmente, vimos como configurar a autenticação para acessar APIs protegidas. Com este conhecimento, você está bem equipado para integrar sua aplicação .NET com uma variedade de serviços externos.




