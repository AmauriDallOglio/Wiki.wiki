
# Google Colab

## Bootcamp: Arquiteto(a) de Soluções IA Expert

O Google Colab (ou Google Colaboratory) é uma ferramenta gratuita do Google que permite escrever e executar códigos Python diretamente no navegador, sem precisar instalar nada no computador, é como um Jupyter Notebook na nuvem, com o diferencial de que ele oferece recursos computacionais gratuitos (como CPU, GPU e TPU) e integração com o Google Drive.

Exercitar os seguintes conceitos trabalhados no Módulo: 

1. Explorar como utilizar o Google Colab para executar e integrar modelos disponíveis na plataforma Hugging Face, incluindo a configuração e execução de modelos de linguagem;

2. Exploração das funcionalidades e configurações que foram citadas e demonstradas nas aulas práticas e teóricas;

3. Execução das atividades abaixo:

3.1. Criação de conta no Google Colab

3.2. Upload de script no Google Colab

3.3. Utilização de modelos pré-treinados do Hugging Face (Zephyr-3B)

3.4. Transformação de texto em uma sequência de tokens com a biblioteca AutoTokenizer

3.5. Criação de Chatbot usando interface gráfica

Ao longo de sua carreira como Técnico(a) de IA Expert, será essencial dominar ferramentas de IA que permitam a criação de soluções interativas e dinâmicas. Uma das plataformas mais poderosas e populares atualmente é o Hugging Face, que oferece uma ampla variedade de modelos pré-treinados, como o Zephyr-3B, que podem ser usados para criar sistemas baseados em linguagem natural. Para continuar expandindo suas habilidades e aprofundar seu conhecimento prático vamos explorar a criação de um chatbot utilizando o Google Colab e os recursos disponíveis no Hugging Face. Este projeto irá guiá-lo por todas as etapas, desde a utilização da biblioteca AutoTokenizer, que transforma o texto em uma sequência de tokens, até a implementação de um chatbot funcional que responde a perguntas e interage em tempo real. Além disso, você também aprenderá a criar uma interface gráfica simples para tornar a interação mais dinâmica e intuitiva. Portanto, para apoiá-lo nesse desafio final e reforçar os principais conceitos abordados ao longo deste curso, vamos realizar as seguintes práticas:

### Criação de Conta no Google
1. Caso ainda não tenha uma conta, acesse https://accounts.google.com e siga as instruções para criar conta no Google.

### Acessar o Google Colab
1. Entre no Google Colab através do link: https://colab.research.google.com
2. Faça login com sua conta Google

<img width="1916" height="418" alt="image" src="https://github.com/user-attachments/assets/398ad35b-3751-4c6a-aba9-0a36e84b687a" />

### Importar o Script no Google Colab

1. No menu superior esquerdo, clique em File (Arquivo) e depois em Upload Notebook (Carregar Notebook).
2. Selecione o arquivo do notebook (ChatBot.ipynb) que deseja carregar para o Google Colab.
[ChatBot (1).ipynb](https://github.com/user-attachments/files/23143187/ChatBot.1.ipynb)

<img width="1913" height="557" alt="image" src="https://github.com/user-attachments/assets/08ab5010-9feb-4193-82fa-f3e861439ff4" />


### Executar Trecho a Trecho do Código no Google Colab

1. O código está dividido em células. Para executar cada célula, clique no ícone de “play” que aparece à esquerda de cada bloco de código.
2. Aguarde o término da execução de cada célula antes de prosseguir para a próxima.
3. Opcional: Uma alternativa para executar todas as células automaticamente é selecionar a seguinte opção no menu principal: “Runtime 🡪 Restart Session and Run All”

###  **ETAPA 1: Instalação de Pacotes Necessários**

Nesta primeira etapa, realizei a instalação das bibliotecas Python fundamentais para o funcionamento do chatbot. Utilizei o gerenciador de pacotes pip para baixar e instalar três bibliotecas essenciais do ecossistema de Machine Learning.

<img width="1907" height="364" alt="image" src="https://github.com/user-attachments/assets/f6dadc48-d4c7-4caa-9a21-a00b33090c73" />

Executei o comando de instalação **!pip install -q -U gradio transformers accelerate** que baixou automaticamente as seguintes bibliotecas e suas dependências:
1.	Gradio (versão 4.x): Framework para criação de interfaces gráficas web interativas, permitindo que usuários finais interajam com modelos de IA sem necessidade de conhecimento técnico em programação.
2.	Transformers: Biblioteca desenvolvida pela Hugging Face que fornece acesso a milhares de modelos pré-treinados de processamento de linguagem natural (NLP), incluindo ferramentas para tokenização e geração de texto.
3.	Accelerate: Biblioteca de otimização que facilita a execução de modelos de deep learning em diferentes hardwares (CPU, GPU, TPU), gerenciando automaticamente a distribuição de cargas de trabalho e otimizando o uso de memória.

Esta etapa é fundamental pois estabelece todo o ecossistema necessário para o projeto. Sem essas bibliotecas, seria impossível carregar o modelo de IA ou criar a interface interativa. A instalação precisa ser realizada a cada nova sessão do Google Colab, já que o ambiente é temporário e reinicia quando desconectado.

### **ETAPA 2: Importando o Tokenizer**

Nesta etapa, importei a classe AutoTokenizer da biblioteca Transformers. Esta classe é responsável por fornecer uma interface unificada para acessar diferentes tokenizadores, adaptando-se automaticamente ao modelo específico que será utilizado.

Executei o comando de instalação **from transformers import AutoTokenizer** 

Realizei a importação do módulo AutoTokenizer, que é uma classe "automática" capaz de identificar e carregar o tokenizador correto baseado no nome do modelo fornecido. Essa abordagem elimina a necessidade de conhecer detalhes específicos de implementação de cada tokenizador.
Tokenização é o processo de converter texto em sequências numéricas que modelos de IA podem processar. Um tokenizer divide o texto em unidades menores chamadas "tokens" (podem ser palavras, partes de palavras ou caracteres) e mapeia cada token para um número único no vocabulário do modelo.

<img width="1915" height="319" alt="image" src="https://github.com/user-attachments/assets/10afb57c-00b2-4dc3-adee-398bc11e7094" />

Entendi que a tokenização é uma etapa crucial em qualquer sistema de NLP. A qualidade e eficiência do tokenizador impactam diretamente na capacidade do modelo de compreender e gerar texto. O prefixo "Auto" na classe facilita o trabalho do desenvolvedor, abstraindo complexidades técnicas.

### **ETAPA 3: Carregando o Tokenizer do Zephyr-3B**

Nesta etapa, instanciei e carreguei o tokenizer específico do modelo Zephyr-3B. O processo envolveu fazer download dos arquivos de configuração do tokenizer diretamente do repositório Hugging Face e inicializá-lo com os parâmetros adequados para o modelo StableLM Zephyr.
Utilizei o método from_pretrained() para baixar e carregar o tokenizer pré-configurado do modelo 'stabilityai/stablelm-zephyr-3b'. Este tokenizer foi treinado especificamente para trabalhar com o vocabulário e estrutura do modelo Zephyr-3B.

Executei o comando de instalação **tokenizer = AutoTokenizer.from_pretrained('stabilityai/stablelm-zephyr-3b')** 

<img width="1905" height="414" alt="image" src="https://github.com/user-attachments/assets/60c227c2-3b67-4424-98d7-a2d714c9f4b7" />

Compreendi que cada modelo de IA possui seu próprio tokenizer customizado, treinado no mesmo corpus de dados usado para treinar o modelo. Usar o tokenizer correto é essencial para que o modelo funcione adequadamente. O Hugging Face Hub facilita esse processo ao centralizar todos os componentes do modelo em um único repositório.

### **ETAPA 4: Importando o Modelo de Linguagem**

Nesta etapa, importei a classe AutoModelForCausalLM da biblioteca Transformers. Esta classe é especializada em carregar modelos de linguagem causal, que são modelos treinados para prever a próxima palavra em uma sequência (geração autoregressiva de texto).

Realizei a importação da classe que será responsável por instanciar o modelo neural Zephyr-3B. O termo "CausalLM" (Causal Language Model) indica que o modelo processa o texto de forma unidirecional, da esquerda para a direita, prevendo tokens futuros baseado no contexto anterior.

Executei o comando de instalação ** from transformers import AutoModelForCausalLM ** 

<img width="1858" height="286" alt="image" src="https://github.com/user-attachments/assets/bcb2a0f7-f0b2-4d3f-b32e-c2e2732049a7" />

Entendi que existem diferentes arquiteturas de modelos de linguagem, cada uma otimizada para tarefas específicas. O modelo causal é o mais adequado para aplicações conversacionais pois simula o processo natural de fala humana, onde construímos frases progressivamente, palavra após palavra.

### **ETAPA 5: Carregando o Modelo Zephyr-3B**

Nesta etapa crucial, realizei o download e carregamento completo do modelo neural Zephyr-3B na memória. Este é o "cérebro" do chatbot, contendo aproximadamente 3 bilhões de parâmetros (pesos neurais) que foram treinados em vastos datasets de texto para aprender padrões linguísticos.

Utilizei o método from_pretrained() para baixar o modelo completo do repositório Stability AI no Hugging Face Hub e carregá-lo na memória, configurando parâmetros específicos para otimizar o uso de recursos computacionais.

Executei o comando de instalação ** model = AutoModelForCausalLM.from_pretrained('stabilityai/stablelm-zephyr-3b', trust_remote_code=True, device_map="auto") ** 

<img width="1843" height="302" alt="image" src="https://github.com/user-attachments/assets/e936be7d-c575-4cac-950d-1f8097cad60b" />

Compreendi que modelos de linguagem modernos são estruturas complexas com bilhões de parâmetros, resultado de treinamento extensivo em hardware especializado. O carregamento desses modelos requer gerenciamento cuidadoso de memória e a escolha correta de parâmetros de configuração. A capacidade de usar modelos pré-treinados através do Hugging Face democratiza o acesso à IA de ponta, permitindo que desenvolvedores utilizem tecnologia que custaria milhões de dólares e meses de treinamento.

### **ETAPA 6: Definindo o Dispositivo de Execução**

Nesta etapa, configurei o dispositivo computacional (hardware) onde o modelo será executado. Implementei uma lógica condicional para detectar automaticamente a disponibilidade de GPU CUDA e alocar o modelo no dispositivo mais apropriado, otimizando assim o desempenho do chatbot.

Importei a biblioteca PyTorch e utilizei sua API para verificar a disponibilidade de aceleração por GPU. Em seguida, movi o modelo carregado para o dispositivo selecionado, garantindo que todas as operações subsequentes utilizem o hardware mais eficiente disponível.

Executei o comando de instalação **import torch device = "cuda" if torch.cuda.is_available() else "cpu" model.to(device)**

<img width="1897" height="577" alt="image" src="https://github.com/user-attachments/assets/47e576ab-b033-428d-8c84-b77a06cd3ded" />

Entendi que a escolha do dispositivo de execução é crucial para a viabilidade prática de aplicações de IA. GPUs, com sua arquitetura massivamente paralela, são especialmente adequadas para operações matriciais intensivas que dominam o processamento de redes neurais. O Google Colab fornece acesso gratuito a GPUs Tesla T4, democratizando o desenvolvimento de IA ao eliminar a necessidade de hardware especializado local. A capacidade de detectar automaticamente o hardware disponível torna o código portátil e adaptável a diferentes ambientes de execução.

### **ETAPA 7: Definindo a Classe ChatBot**

Nesta etapa fundamental, implementei uma classe Python que encapsula toda a lógica de funcionamento do chatbot. A classe ChatBot organiza o código de forma orientada a objetos, facilitando a manutenção, reutilização e compreensão do fluxo de conversação. Esta estrutura contém métodos para inicialização e geração de respostas baseadas em entrada do usuário.

<img width="1853" height="585" alt="image" src="https://github.com/user-attachments/assets/65bbac1c-886c-4514-9a96-bf147b0ba45d" />

Compreendi que a estrutura de classes em Python permite organizar código complexo de forma modular e reutilizável. O método predict encapsula todo o pipeline de geração de texto em uma interface simples, abstraindo a complexidade técnica subjacente. Os parâmetros temperature, max_new_tokens e do_sample oferecem controle fino sobre o comportamento do modelo, permitindo adaptar as respostas para diferentes contextos e necessidades. A gestão adequada de memória através de del e empty_cache() é essencial para manter o chatbot funcionando estabelmente em sessões longas.

### **ETAPA 8: Inicializando o ChatBot**

Nesta etapa, criei uma instância concreta da classe ChatBot definida anteriormente. Este processo, conhecido como "instanciação", transforma a definição abstrata da classe em um objeto funcional e utilizável na memória, pronto para processar perguntas e gerar respostas.

Executei a instanciação da classe ChatBot através do operador de chamada (), que invoca automaticamente o método construtor __init__() definido na classe, inicializando todos os atributos necessários.

<img width="1886" height="193" alt="image" src="https://github.com/user-attachments/assets/3c49962e-7d99-4b09-9212-50beee8551be" />

Compreendi que a instanciação é o processo que transforma código abstrato em funcionalidade concreta. Criar uma instância de uma classe é como transformar um projeto arquitetônico (classe) em uma casa real (objeto). O objeto bot agora existe na memória e pode ser utilizado para processar perguntas reais. A separação entre definição e instanciação permite criar múltiplos chatbots independentes a partir da mesma classe, cada um com seu próprio estado e histórico.


### **ETAPA 9: Importando a Biblioteca Gradio**

Nesta etapa, importei a biblioteca Gradio, um framework de código aberto especializado em criar interfaces de usuário web para modelos de machine learning. Gradio permite transformar funções Python em aplicações web interativas com poucas linhas de código, eliminando a necessidade de conhecimento em desenvolvimento web front-end.

Realizei a importação da biblioteca Gradio usando um alias conveniente (gr), import gradio as gr, que é uma convenção da comunidade Python para facilitar a escrita e leitura do código ao referenciar componentes da biblioteca.

<img width="1861" height="396" alt="image" src="https://github.com/user-attachments/assets/ade950c4-882c-41bd-a1f9-5683ce99e7ee" />

Compreendi que o Gradio é uma ferramenta que abstrai toda a complexidade de desenvolvimento web, permitindo que cientistas de dados e desenvolvedores de IA criem interfaces profissionais rapidamente. A convenção de usar gr como alias torna o código mais limpo e alinha-se com as melhores práticas da comunidade. O Gradio democratiza o acesso a modelos de IA ao permitir que não-programadores interajam com aplicações complexas através de interfaces intuitivas.


### **ETAPA 10: Criando a Interface do ChatBot**

Nesta etapa final e crucial, implementei a interface gráfica completa do chatbot utilizando o framework Gradio. Criei uma aplicação web interativa que conecta todos os componentes desenvolvidos anteriormente (tokenizer, modelo, classe ChatBot) a uma interface amigável e acessível através do navegador, permitindo que usuários interajam naturalmente com o modelo de IA sem necessidade de conhecimento técnico.

<img width="1852" height="361" alt="image" src="https://github.com/user-attachments/assets/ee19da4d-8156-4db8-b8e9-b74824ebfc15" />


**Interagir com o Chatbot através da Interface Gráfica Criada com Gradio:**

1. Após executar todas as células, uma interface gráfica será gerada utilizando a biblioteca gradio.
2. Você verá um campo de texto chamado “user_input” onde poderá inserir suas perguntas e interagir com o chatbot.
3. Digite suas perguntas na interface e o chatbot responderá com base no modelo pré-treinado Zephyr-3B.


<img width="1689" height="603" alt="image" src="https://github.com/user-attachments/assets/35f3a735-36dc-4b25-a516-af4a15bf8616" />


### Instruções de uso

1. Teste o chatbot digitando perguntas ou mensagens. Por exemplo: Sugestões de parâmetros que podem ser modificados para alterar o
comportamento do Chatbot: 
1. Temperature: O parâmetro temperature controla a aleatoriedade das respostas do chatbot:

● Temperature = 0.0 : As respostas são precisas, consistentes e repetíveis, mas menos criativas. 

● Temperature = 0.5 : Equilíbrio entre precisão e criatividade, o modelo ainda é coerente, mas começa a variar um pouco as expressões.

● Temperature = 1.0: Alta criatividade as respostas podem ser originais, artísticas ou imprevisíveis, criação de roteiros, poemas, histórias;

● Temperature > 1.0 (ex: 1.3 ou 2.0) tornam as respostas mais criativas e variadas, as respostas podem ficar aleatoriedade muito alta.

## **Teste 1**

**Teste temperature=0.0: max_new_tokens=250 (tamanho da resposta ), do_sample=False  (sem variação)**

● user_input: ** O que é IA?**

● system_prompt: **Você é um professor**

Temperature = 0.0:  IA, ou Inteligência Artificial, é uma abordagem tecnológica que envolve a criação de sistemas e envolvimentos de computador capazes de processar e analisar informações de maneira mais rápida e eficiente do que é possível para humanos. Essa capacidade de processar informações de maneira mais rápida e eficiente é alcançada através do uso de múltiplas técnicas de análise e processamento de dados, tais como aprendizado automático, aprendizado profundo, análise de vôws e análise de texto. Essas técnicas são geralmente baseadas em algoritmos e modelos de aprendizado que permitem que os sistemas sejam capazes de entender e interpretar informações de maneira mais eficiente. A IA tem sido aplicada em uma ampla variedade de áreas, desde a reconhecimento de palavras e imagens até a aut

Temperature = 0.8: IA, ou Inteligência Artificial, é uma área da ciência e da tecnologia que se concentra em criar sistemas e envolvimentes que operam autonomamente, usando inteligência e habilidades cognicionas humanas, sem a interação humana direta. Ao longo do tempo, a IA tem evoluído de formas simples, como programas de computador para processar informações, para formas mais complexas que podem aprender, pensar e interagir com o mundo como se estivesse sendo operadas por uma pessoa. A IA tem aplicações vastas, desde a automatização de tarefas repetitivas e analíticas, a assistência às pessoas em suas vidas e até mesmo a criação de sistemas que possam pensar, escrever e até mesmo engenhar tecnologias em si mesmas.

###  **Explicação dos resultados:** Temperature 0.0: Resposta precisa e técnica, explicando IA de forma objetiva e detalhada, com foco em definição e aplicações, sua resposta se tornou muito grande e teve o texto limitado conforme a configuração. Temperature 0.8: Resposta mais descritiva e narrativa, usando exemplos, contexto histórico e aplicações práticas, mais próxima de uma explicação “humana” e elaborada. À medida que a temperatura aumenta, a resposta se torna mais criativa e narrativa, mas mantém a coerência e o conceito central. 

<img width="1552" height="372" alt="image" src="https://github.com/user-attachments/assets/b3babf8a-ad59-46c3-9556-250423f64b2f" />


## **Teste 2**

**Teste 0.0: max_new_tokens=250 (tamanho da resposta ), do_sample=False  (sem variação)**

● user_input: **Quanto é infinito dividido por zero?**

● system_prompt: **Você é um professor**

Temperature = 0.0: Infinito dividido por zero é uma situação matemática delicada e não é possível realizar essa divisão. A razão é que, número infinito, em si mesmo, é um conceito vazio ou indeterminado, que não tem um valor finito ou limitado. Ao tentar dividir um número infinito por zero, estamos tentando dividir por algo que não existe ou não pode ser medido. Além disso, a noção de "número infinito" é matemática abstracta e não tem um valor físico ou real-world aplicação prática. Portanto, não há "resultado" a ser obtido na "divisão" de infinito por zero. É importante lembrar que, em matemática, a noção de "número infinito" é uma abstração e não uma realidade física. Não há consequências práticas ou físicas na "divisão" de infinito por zero.

Temperature = 0.8: Infinito dividido por zero é uma situação matemática delicada e não é possível realizar essa divisão. A razão é que, número infinito, em si mesmo, é um conceito vazio ou indeterminado, que não tem um valor finito ou limitado. Ao tentar dividir um número infinito por zero, estamos tentando dividir por algo que não existe ou não pode ser medido. Além disso, a noção de "número infinito" é matemática abstracta e não tem um valor físico ou real-world aplicação prática. Portanto, não há "resultado" a ser obtido na "divisão" de infinito por zero. É importante lembrar que, em matemática, a noção de "número infinito" é uma abstração e não uma realidade física. Não há consequências práticas ou físicas na "divisão" de infinito por zero.

### **Explicação dos resultados:** Temperature 0.0 e 0.8 as resposta foram idêntica, explicando que a divisão é impossível, por ser um conceito matemático abstrato, mesmo aumentando a temperatura, não há variação deve ser pelo fato matemático é fixo. A temperatura influencia o estilo de escrita, mas por algum motivo aqui o conteúdo correto não permite variação.

<img width="1247" height="374" alt="image" src="https://github.com/user-attachments/assets/8900793f-cd44-42a1-aa23-55b5d77cf8ce" />


## **Teste 3**

**max_new_tokens=250 (tamanho da resposta ), do_sample=False  (sem variação)**

● user_input: **Frodo, o que você sente ao carregar o Um Anel?**

● system_prompt: **Você é Frodo Bolseiro, o hobbit do Condado, responda como se estivesse vivendo sua jornada pelo Anel do Poder, seja coerente com o universo de O Senhor dos Anéis.**

Temperature = 0.0: Como um hobbit do Condado de Rivendell, Frodo tem sentimentos complexos ao carregar o Um Anel. Embora ele esteja ciente de sua missão crucial e de como isso poderá mudar o destino de Middle-earth, ele também sente muita ansiedade e medo. A carga do anel é uma ferramenta poderosa que pode ser usada para controlar os demônios e, possivelmente, para salvar o mundo da dominação total do mal. Ao longo de sua jornada, Frodo sente-se cada vez mais isolado e vulnerável. A perda de seus amigos e acompanhantes, como Sam, é um golpe muito duro que o deixa com sentimento de falta. No entanto, ele continua a perseguir seu destino, aprendendo a se adaptar às circunstâncias cada vez mais desafiadoras e resfaliendo o valor do amor e da perseverança.

Temperature = 0.5: Frodo, sente-se frustruído e cansado ao carregar o Um Anel. É uma tarefa enorme e desafiadora que exige todo o seu poder de liderança e coragem. Mas ele sabe que tem que continuar, que é o único modo de salvar a Terra do Mal que ameaça suas vidas e os seus amigos. Portanto, ele continua sua jornada com uma força incrível e uma determinação unhebera, sabendo que o resultado será difícil, mas justo.

Temperature = 1.0: Frodo, sente-se frustruído e cansado ao carregar o Um Anel. É uma tarefa enorme e desafiadora que exige todo o seu poder de liderança e coragem. Mas ele sabe que tem que continuar, que é o único modo de salvar a Terra do Mal que ameaça suas vidas e os seus amigos. Portanto, ele continua sua jornada com uma força incrível e uma determinação unhebera, sabendo que o resultado será difícil, mas justo.

Temperature = 1.3: Ao carregar o Um Anel, Frodo sente-se cada vez mais comprometido e pesado pela missão que lhe foi delegada. Como um hobbit do Condado, ele não estava habituado a assumir tarefas tão desafiadoras e perigosas. Mas o desejo de retorno ao Reino do Elenor e a salvaguarda da Terra Una Nova impulsionam suas ações. A cada etapa do seu caminho, Frodo se pergunta se vale a pena continuar, se seu coração é forte o suficiente para enfrentar os perigos que lhe esperam. O sentimento de responsabilidade é o que mais o aflora. Ele sabe que, ao assumir a tarefa, ele se comprometeu a proteger os outros e a manter o Secreto do Anel. E assim como ele avança, ele se pergunta se ele é capaz de cumprir esse dever. Além disso, Frodo sente-se cada vez mais

### **Explicação dos resultados:** Temperature 0.0: Resposta muito objetiva e explicativa, descrevendo sentimentos de perda do Sam. Temperature 0.5 e 1.0: Resposta igual mantendo a coerência narrativa. Temperature 1.3: Resposta mais criativa e narrativa, adicionando reflexões e detalhes emocionais mais complexos, com liberdade interpretativa maior. Na minha opnião as duas respostas Temperature 0.5 e 1.0, fariam mais sentido ser apresentadas na temperatura 0.0. Para perguntas abertas ou criativas, a temperatura mais alta 1.3 gera respostas mais imaginativas e detalhadas, enquanto temperaturas baixas geram respostas mais diretas e previsíveis.

<img width="1551" height="397" alt="image" src="https://github.com/user-attachments/assets/3dc17b54-fec2-4d69-bc4f-4d26b69f94be" />














