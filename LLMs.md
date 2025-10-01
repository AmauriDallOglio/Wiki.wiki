Introdução às Arquiteturas e Estruturas de LLMs

Como você vai dominar arquiteturas e estruturas de LLMs, você irá passar pela introdução das arquiteturas e estruturas do LLM, o qual é o vídeo que estamos estudando. Nele, veremos as evoluções das arquiteturas de modelos de linguagem, o funcionamento das camadas de atenção, a estrutura interna dos LLMs e as tendências e inovações em arquiteturas de LLMs.

Mas você deve estar se perguntando: por que devo entender essas arquiteturas e estruturas de LLMs? Porque quem entende como funciona a IA por dentro se torna capaz de otimizar modelos, resolver problemas de desempenho e fazer escolhas mais inteligentes entre os modelos disponíveis no mercado. Além disso, pode trabalhar no desenvolvimento de agentes, aplicações e produtos baseados em IA.

Então, dominar arquitetura é sair do papel de usuário. E eu tenho certeza que você quer ser um criador de novas ideias e inovações. Antes de começar, é muito importante que você entenda que, para aproveitar ao máximo este curso, é recomendado ter conhecimento dos fundamentos de LLMs.

Ao concluir este curso, você será capaz de identificar as principais arquiteturas de LLMs, como os Transformers. Você também vai aprimorar as suas habilidades em NLP através das arquiteturas. E lembre-se: o seu feedback é muito importante para nós. Utilize a sessão de feedbacks, que fica no canto superior direito, logo acima do vídeo, para compartilhar suas sugestões. Fique tranquilo, pois estamos aqui para te ajudar a aprender e crescer.

Evolução das Arquiteturas de Modelos de Linguagem

Seguindo essa jornada, agora você está na aula sobre a evolução da arquitetura de modelos de linguagem e o que são os modelos de linguagens tradicionais. O primeiro tópico que vamos abordar é: o que são os modelos de linguagens tradicionais?

Eles funcionam como calculadoras de texto, tentando prever ou entender palavras e frases baseados em probabilidades e padrões do que já viram antes. Porém, eles não entendem de fato o que estão lendo; apenas “chutam” o que vem depois, com base no que apareceu antes.

O primeiro modelo conhecido é o N-Gramas. Ele funciona como um contador de palavras. Imagine que você tem um texto e começa a contar quantas vezes certas sequências de palavras aparecem. Por exemplo: se toda vez que aparece “eu gosto de”, logo depois vem “pizza”, o modelo aprende isso.

O problema é que ele só olha para poucas palavras anteriores. Se o n for dois ou três, ele só verá duas ou três palavras para trás. Assim, se a informação estava no início da frase, ele já esqueceu.

Depois surgiram os modelos lineares, como o Naive Bayes e a Regressão Logística. Eles não geravam texto, mas eram bons em classificar, por exemplo: “esse comentário é positivo ou negativo?”. Rápidos e simples, mas limitados para compreender linguagem natural de forma profunda.

Para superar essa limitação, surgiram as Redes Neurais Recorrentes (RNNs). Elas conseguiam ler sequências completas, lembrando do que vinha antes. Porém, tinham memória curta: se o início da frase estava distante, esqueciam ao gerar o final. Esse problema é chamado de desvanecimento do gradiente.

Para resolver, surgiram LSTMs e GRUs, que usam portões para decidir o que lembrar, esquecer ou descartar. Isso permitia lembrar de informações mais distantes, mas ainda falhavam em contextos muito longos ou complexos.

Assim nasceu uma nova arquitetura: os Transformers.

Antes de falar deles, alguns exemplos de usos dos modelos tradicionais que ainda existem: corretores ortográficos, análise de sentimentos em redes sociais, classificação de e-mails como spam, traduções simples (como no antigo Google Translate) e sistemas de busca antes da chegada do Google BERT.

Os problemas principais dos modelos tradicionais eram: dificuldade de entender dependências longas, processamento lento e sequencial, contexto limitado e incapacidade de capturar relações globais.

Com os Transformers, houve uma revolução. Enquanto os modelos antigos liam palavra por palavra, o Transformer processa tudo em paralelo. Ele transforma palavras em vetores que representam significado e relações.

A mágica acontece na operação de Self-Attention. Cada palavra (vetor) olha para todas as outras ao mesmo tempo, ajustando seu significado com base no contexto. Assim, a palavra “banco” pode ser entendida como “instituição financeira” ou “lugar para sentar”, dependendo do contexto.

Isso resolveu problemas de velocidade, dependências longas e perda de informação. O Transformer escala bem: quanto mais dados, mais forte ele fica. Diferente dos modelos antigos, não sofre com o desvanecimento do gradiente.

O impacto foi enorme: surgiram os LLMs modernos, como GPT, Claude, LLaMA, Gemini e PaLM. Eles aceleraram a evolução de agentes inteligentes, copilotos, assistentes de conversação e viabilizaram modelos multimodais (texto, imagem, áudio). Transformaram negócios, profissões, educação e a sociedade.

Explorando os Modelos de Linguagem

Agora que sabemos como os Transformers revolucionaram a IA, veremos na prática como isso aconteceu. No hands-on, testaremos os modelos tradicionais e os modernos.

N-Gramas: ao completar a frase “Eu gosto de comer no café da manhã”, o modelo sugere “pão”, pois essa é a palavra com maior frequência histórica. Isso mostra como esses modelos previam sempre com base em palavras vizinhas.

RNNs/LSTMs: ao completar a frase “A menina que viu o cachorro que estava latindo para o homem que vendia balões...”, o modelo pode gerar: “...começou a chorar quando percebeu que ele havia desaparecido”. Aqui, ele consegue manter uma dependência longa, mas ainda limitado.

Transformers: para a mesma frase, um Transformer pode gerar: “...ficou assustada e correu para chamar a mãe”. A resposta é mais realista e coerente.

Depois, testamos o raciocínio de um Transformer com a pergunta: “Por que, quando no Brasil é dia, no Japão é noite?”. Ele explica corretamente sobre a rotação da Terra, mostrando sua capacidade de lógica contextual.

Por fim, testamos multitarefas: pedimos tradução e criação de tabela comparativa entre LLMs e modelos tradicionais. O modelo traduziu e criou a tabela instantaneamente, provando sua capacidade paralela.

Funcionamento das Camadas de Atenção

As camadas de atenção são o coração do Transformer. Elas decidem o que realmente importa em uma frase, não importando se a palavra está no início ou no fim.

Exemplo: “A gata subiu na árvore porque ela estava com medo”. Quem é “ela”? A árvore ou a gata? Para nós, é óbvio que é a gata. A camada de atenção faz exatamente essa análise.

Cada palavra é convertida em três vetores: Query (o que procuro), Key (o que ofereço) e Value (a informação que carrego). A atenção calcula pesos para determinar quais palavras são mais relevantes.

Esse processo ocorre várias vezes em paralelo, no chamado Multi-Head Attention. Algumas cabeças analisam gramática, outras semântica, outras padrões mais sutis.

A vantagem é que o Transformer entende dependências longas, processa rápido e em paralelo, e funciona não só para texto, mas também para imagens, áudios e vídeos.

Estrutura Interna dos LLMs

Quando conversamos com um LLM, como o ChatGPT, há uma grande engenharia por trás. Tudo começa com os tokens, que transformam palavras em números. Palavras semelhantes, como “gato” e “felino”, têm vetores próximos.

Depois entram as camadas de atenção, que determinam para onde olhar. Em seguida, o Feed-Forward, que processa cada token localmente, aplicando transformações e refinando informações.

Entre essas etapas, existem normalizações e conexões residuais, que mantêm a estabilidade do treinamento e evitam perda de informação.

Esse processo se repete em várias camadas. No final, os resultados passam por uma camada de saída que gera probabilidades para prever a próxima palavra.

Assim, o LLM transforma texto em números, números em representações, representações em entendimentos e, por fim, novamente em texto.


Explorando aplicações práticas de LLMs em fluxos de trabalho, esta aula tem como objetivo mostrar como esses modelos estão sendo aplicados na prática, com exemplos reais, integrações efetivas e desafios que surgem junto ao uso. Modelos poderosos, como o ChatGPT, aparecem em aplicativos de suporte ou em campos de busca inteligente de sistemas, e a mágica normalmente acontece via APIs. Em fluxos típicos de integração, um sistema de usuários – seja um site, aplicativo, chatbot ou painel interno – envia uma requisição com texto, pergunta, comando ou instrução para um modelo de linguagem. O modelo analisa a entrada, gera uma resposta coerente com base em dados, contexto e instruções do prompt, e o sistema recebe a resposta pronta, exibindo-a ao usuário, seja em chat, campo preenchido, sugestão de texto ou resumo automático. Todo esse processo pode ocorrer em menos de um segundo, dependendo da infraestrutura e do modelo.

Existem diversas plataformas e ferramentas que facilitam essas integrações. O LangChain, por exemplo, é um framework que ajuda a orquestrar fluxos complexos com LLMs, permitindo montar cadeias de prompts, armazenar memórias de conversas, integrar fases de dados e conectar múltiplas ferramentas, como agentes, bancos vetoriais e APIs externas. É ideal para desenvolvedores que querem criar aplicações com buscas complexas ou contextos dinâmicos. O OpenAI API oferece um caminho direto para utilizar modelos como ChatGPT ou GPT-4, sendo rápido e bem documentado, ideal para protótipos e sistemas que usam linguagem natural. Plataformas como Hugging Face oferecem modelos prontos para uso, ideais para projetos que exigem controle, portabilidade ou transparência. Já soluções corporativas, com governança e escalabilidade, fornecem gestão de usuários, controle de acesso e dashboards integrados, sendo indicadas para empresas maiores e dados sensíveis.

Além disso, ferramentas específicas permitem criar fluxos mais complexos. Um exemplo é a criação de agentes autônomos, onde cada agente tem um papel e colabora com outros para resolver tarefas, ideal para automações com divisão de tarefas e fluxos longos. Outra ferramenta é o Make, que permite criar fluxos de integração visuais, conectando diferentes serviços de forma prática e funcional.

Os benefícios de integrar LLMs aos sistemas são significativos. Eles reduzem custos ao minimizar a intervenção humana em chatbots, fornecem respostas rápidas e personalizadas em linguagem natural, aumentam a escala de produção de conteúdo e aceleram tarefas repetitivas, como escrever e-mails, montar relatórios, gerar resumos ou preencher formulários. Além disso, ajudam na tomada de decisão, transformando dados soltos em informações úteis e sugerindo ações com base em análise semântica.

Exemplos reais mostram o impacto desses modelos. A Shopify, por exemplo, implementou assistentes internos baseados em GPT-3 para auxiliar lojistas, oferecendo respostas rápidas e contextualizadas, reduzindo a pressão sobre a equipe de suporte e aumentando a independência e satisfação dos usuários. O Duolingo utiliza LLMs para gerar exercícios personalizados, adaptando conteúdos ao nível de proficiência, desempenho recente e tipos de erros dos alunos, promovendo aprendizado mais eficiente e engajado. Já o Notion integra LLMs diretamente no editor, permitindo resumir notas, reescrever parágrafos com diferentes tons, gerar textos a partir de prompts e organizar ideias, aumentando produtividade e facilitando o trabalho sem depender de ferramentas externas.

Esses exemplos demonstram como os LLMs podem sair da teoria e se transformar em funcionalidades práticas que realmente melhoram processos existentes, tornando o trabalho mais eficiente e impactante no dia a dia de profissionais, estudantes e usuários. Não se trata apenas de criar algo futurista, mas de aprimorar e otimizar o que já existe.



Implementação de Chatbots com LLMs, casos de uso com chatbots e assistentes virtuais, você já deve ter interagido com um chatbot, talvez em e-commerces, no aplicativo do banco ou naquele suporte automático que você jura que vai transferir para um atendente. Agora, com LLMs, os chatbots estão deixando de ser aqueles bots engessados com respostas duras e se transformando em assistentes de verdade, com conversas mais fluidas e até um pouco de personalidade.

Mas, afinal, o que são os chatbots? Chatbots são programas que simulam conversas com seres humanos, geralmente por meio de texto ou voz. Eles podem responder perguntas frequentes, guiar usuários em processos, coletar informações, resolver dúvidas simples e, cada vez mais, agir como assistentes inteligentes.

O que muda com os LLMs? Tradicionalmente, chatbots utilizavam regras fixas: o usuário diz “oi” e o chatbot responde “Olá, tudo bem?”, ou seguia uma árvore de decisão com opções limitadas, resultando em conversas robóticas e restritas ao script. Já com LLMs, o modelo entende o contexto da conversa, gera respostas em linguagem natural adaptadas ao tom, interpreta perguntas fora do escopo pré-definido e aprende a responder com base no histórico do usuário. O resultado é uma experiência mais natural e eficaz.

Mesmo com toda a inteligência do modelo, o chatbot ainda é um sistema que precisa de algumas peças para funcionar. É necessária uma interface de usuário, onde a conversa acontece – como WhatsApp, site ou aplicativo –, e um backend que processa a conversa, recebe o input, envia para o LLM, processa a resposta e a devolve ao usuário. Além disso, é preciso manter o contexto ou memória para garantir coerência entre as mensagens, seja através de uma janela de contexto simples ou de um banco de memória conversacional.

Para que o uso de LLMs seja realmente útil, é preciso que ele “fale a língua” da sua empresa, entenda o negócio e atenda o público-alvo. Isso pode ser feito através do prompt engineering, que ajusta o que é enviado ao modelo, incluindo instruções sobre tom, formato, estilo e regras de resposta. Também é possível personalizar com textos customizados, inserindo histórico do usuário, dados da empresa e regras de negócio. O fine-tuning, já comentado em outros cursos, permite treinar o modelo com dados específicos da empresa, caso haja volume e necessidade. Por fim, há o pós-processamento das respostas, que aplica filtros ou verificações antes de enviar a resposta final.

Uma vantagem poderosa é que os LLMs podem não apenas responder, mas também analisar o clima da conversa. Com análises de sentimento, o chatbot pode detectar frustração ou raiva e encaminhar o atendimento para um humano, ajustar o tom da resposta para ser mais empático, direto ou leve, avaliar o humor do usuário e registrar no histórico. Isso melhora significativamente a experiência do usuário e a percepção da marca.

Um exemplo prático: você pode dizer ao chatbot “Analise a frase abaixo e indique se o sentimento é positivo, negativo ou neutro”. Se a frase for “Estou cansado de reclamar e ninguém resolver meu problema”, o modelo adapta a resposta em tempo real: “Poxa, entendo como isso pode ser frustrante. Mas vamos resolver isso agora.”

Mesmo assim, chatbots com LLMs apresentam desafios. A compreensão de contexto prolongado e a manutenção da memória entre sessões ainda exigem soluções complementares. Modelos maiores consomem mais tokens, aumentando o custo por requisição. Existe o risco de respostas inapropriadas ou incorretas, pois o modelo pode “alucinar”, inventando informações com aparência de verdade. Além disso, a personalização pode ser limitada, e em alguns casos apenas o prompt não é suficiente, sendo necessário testar, monitorar e definir limites claros sobre o que o chatbot pode ou não responder.

Exemplos reais de chatbots com LLMs incluem a Intercoon, plataforma de atendimento que usa GPT para sugerir respostas automáticas baseadas em perguntas anteriores ou documentos internos. O Cookies é um chatbot com personalidade própria, mantendo conversas longas e interativas com usuários, usando LLMs para manter tom e contexto. Outras implementações conectam o WhatsApp a equipes via APIs da OpenAI, criando assistentes de vendas, suporte e outros.

Você já aprendeu o que são os LLMs, como eles funcionam, como são treinados e como podem ser aplicados. Mas agora é hora de ver o que acontece quando empresas colocam esses modelos para rodar de verdade. Essa aula é sobre estudos de caso, histórias reais de empresas que integraram os LLMs aos seus produtos, serviços ou operações e conseguiram resultados relevantes. Um detalhe importante: algumas iniciativas deram certo, outras erraram antes de acertar, mas todas trazem aprendizados valiosos.

O primeiro caso é o do Duolingo. Por mais que ele já tenha sido citado em outra aula, é importante aprofundar nesse estudo. O Duolingo já era uma das maiores plataformas de aprendizado de idiomas do mundo, mas queria ir além dos exercícios padronizados. A missão era criar uma experiência mais próxima de um professor particular, capaz de entender o aluno, responder dúvidas no contexto e estimular a prática real da linguagem.

A solução encontrada foi integrar o GPT-4 como base para um novo recurso chamado Duolingo Max, que trouxe dois superpoderes para o app. O primeiro foi o Explain My Answer, em que o aluno, ao errar uma questão, pode pedir uma explicação. O LLM analisa a resposta, explica o motivo do erro e oferece um exemplo similar em linguagem natural, de forma leve e instrutiva. O segundo foi o Roleplay, que oferece situações reais, como pedir um café ou conversar com o recepcionista de um hotel. O usuário fala com o LLM como se fosse uma pessoa, e o modelo adapta o vocabulário, corrige e dá dicas em tempo real.

Além disso, todo o sistema foi ajustado com o conteúdo didático da própria Duolingo, garantindo que o modelo seguisse o estilo, o nível e o objetivo pedagógico da empresa. O resultado foi um aumento significativo da retenção entre os usuários do plano pago. Os alunos passaram mais tempo praticando conversas simuladas, o que elevou o engajamento e trouxe feedback positivo, com a sensação de aprender com alguém real. A equipe pedagógica conseguiu escalar o suporte ao aluno sem precisar aumentar o time.

Algumas lições foram aprendidas: os LLMs podem ser excelentes tutores personalizados quando usados como guia e não como atalho. O diferencial está em alinhar o modelo ao conteúdo da empresa, às regras e ao estilo. Interações conversacionais geram mais confiança, fluência e retenção. Como detalhe técnico, o Duolingo usa a API do OpenAI GPT-4 integrada diretamente à web, técnicas de prompt engineering, memória curta e regras de output. Toda resposta do modelo passa por um filtro interno antes de chegar ao usuário.

Outro estudo de caso é o da Morgan Stanley. Consultores financeiros precisavam acessar milhares de documentos e relatórios internos para responder dúvidas dos clientes, o que tomava tempo e gerava inconsistências. A solução foi integrar o GPT-4 à base documental interna. Assim, os consultores digitavam perguntas em linguagem natural e o modelo buscava as informações nos documentos, entregando respostas rápidas, precisas e documentadas. Isso reduziu significativamente o tempo de resposta ao cliente, aumentou a confiança no conteúdo fornecido e otimizou reuniões, com dados mais preparados. A lição aqui é clara: LLMs aliados a documentos estruturados são uma solução poderosa, mas a segurança e o controle das fontes de dados são cruciais.

Já a Zendesk, plataforma de atendimento ao cliente, queria melhorar a produtividade dos agentes humanos sem comprometer a qualidade das respostas. A solução foi criar um sistema em que os LLMs sugerem rascunhos de respostas com base em tickets anteriores, resumem conversas longas, classificam automaticamente sentimentos e identificam urgências. O resultado foi uma economia média de 20% do tempo por ticket, redução de respostas copiadas e coladas sem contexto e feedback positivo dos atendentes quanto à fluidez e utilidade. A lição aprendida: a IA não substituiu, mas ampliou a capacidade da equipe, e a curadoria humana continuou essencial.

Pensando em todos esses casos, quais foram as ferramentas usadas? Em todos eles, o modelo de linguagem foi o coração da solução, mas a mágica aconteceu com um conjunto de elementos. Primeiro, o LLM em si — seja o OpenAI, o LLaMA ou outro —, às vezes combinado com fine-tuning. Depois, pipelines de integração para conectar o modelo ao sistema da empresa. Também foram usados sistemas de memória e contexto, com bancos de dados, indexação semântica e recuperação de informações. Por fim, interfaces adaptadas, com experiências simples, conversacionais e feedback rápido.

Esses estudos de caso mostram não só os resultados práticos, mas também os desafios e aprendizados. Agora, é hora de estudar os detalhes, entender cada cenário e tentar aplicar ideias semelhantes em soluções reais.


Criando Novas Aplicações com LLM. Depois de ver como os LLMs funcionam, onde são aplicados e o que as grandes empresas têm feito com eles, vem o passo mais interessante: pensar em novas ideias, soluções próprias e aplicações que ainda nem existem, mas que poderiam existir. Agora é com você. Essa aula tem como objetivo ajudar a mapear oportunidades, gerar ideias e tirar do papel projetos inovadores usando LLMs.

Mas por que a inovação com LLMs é tão importante? Basicamente, esses modelos funcionam como blocos de Lego: você encaixa, conecta e constrói do seu jeito. Eles não têm um formato fixo e podem ser adaptados a qualquer domínio, seja jurídico, marketing, financeiro, saúde, logística ou outros. Além disso, ainda estão em um estágio em que pouca gente os utiliza com profundidade, ou seja, há muito espaço para criar, experimentar e se destacar.

Você não precisa ser um gênio nem um futurista. Basta observar com atenção o que acontece ao seu redor e se perguntar: onde as pessoas perdem tempo com tarefas repetitivas? Quais processos exigem muito esforço para pouco resultado? O que poderia ser automatizado sem perder o toque humano? Que tipo de dúvida ou decisão aparece com frequência? Que informações as pessoas procuram, mas nunca encontram? Esses pontos são as portas de entrada para ideias com LLMs.

Para estruturar isso, existem seis etapas para desenvolver uma proposta de aplicação. A primeira é entender o contexto, conversando com usuários, times ou clientes para mapear o que eles fazem hoje e identificar suas dores. A segunda é formular o problema. Por exemplo: um time de suporte perde várias horas respondendo às mesmas perguntas sobre o uso da plataforma. A terceira é definir o que o LLM vai resolver — nesse caso, gerar respostas automáticas com base no manual da empresa.

A quarta etapa é projetar um protótipo, que pode ser simples: um fluxo de conversa em uma ferramenta de design, um formulário com campo de texto e botão ou até uma integração básica via API. Depois, a quinta etapa é a validação com usuários reais, com um teste pequeno para verificar se o problema foi resolvido e colher feedbacks. Por fim, a sexta etapa é refinar, iterar e documentar, sempre ajustando e aprendendo com falhas.

Alguns exemplos de aplicações inovadoras com LLMs incluem:

Assistente jurídico personalizado, em que escritórios de advocacia usam um bot interno para responder dúvidas sobre prazos processuais com base em regras da OAB e contratos da empresa.

Revisor criativo de conteúdo, onde agências de marketing treinam o modelo com campanhas anteriores para sugerir títulos, CTAs e ideias de posts.

Navegação guiada em sistemas complexos, como um ERP que oferece suporte em tempo real, respondendo dúvidas sobre como executar tarefas específicas.

Educação personalizada, com tutores virtuais que acompanham o progresso dos alunos, sugerindo atividades de reforço de acordo com o desempenho.

Gerador de e-mails comerciais, onde empreendedores digitam apenas um lembrete básico e o modelo cria automaticamente um e-mail completo, com saudação, contexto e chamada para ação.

O processo criativo, no entanto, pode ser desafiador. Algumas dicas para soltar a mente incluem: combinar coisas improváveis, como finanças pessoais com hábitos de vida, criando modelos que analisam gastos e ainda oferecem dicas baseadas no humor ou nas metas do usuário. Outra dica é repensar fluxos, entendendo como o modelo entra, onde começa, onde termina e qual o papel no processo. Também é importante usar exemplos reais como ponto de partida, buscando soluções mais rápidas e específicas para cada realidade. Além disso, é válido brincar com prompts, testando variações de tom, formato e instruções como em um laboratório criativo. E, por último, conversar com pessoas de outras áreas, como financeiro, RH ou atendimento, que enfrentam desafios invisíveis para você, mas que podem ser resolvidos com IA.

Criar coisas com LLMs é mais sobre imaginar novos fluxos de interação do que programar algo do zero. Já existem ferramentas no-code e APIs prontas que permitem começar pequeno e crescer aos poucos. Pense assim: se você tivesse um robô treinável, bom de conversa, rápido e disponível 24 horas por dia, o que faria com ele?
