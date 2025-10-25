
Google Colab

O Google Colab (ou Google Colaboratory) é uma ferramenta gratuita do Google que permite escrever e executar códigos Python diretamente no navegador, sem precisar instalar nada no computador.

Em resumo: é como um Jupyter Notebook na nuvem, com o diferencial de que ele oferece recursos computacionais gratuitos (como CPU, GPU e TPU) e integração com o Google Drive.

Ao longo de sua carreira como Técnico(a) de IA Expert, será essencial dominar ferramentas de IA que permitam a criação de soluções interativas e
dinâmicas. Uma das plataformas mais poderosas e populares atualmente é o Hugging Face, que oferece uma ampla variedade de modelos pré-treinados,
como o Zephyr-3B, que podem ser usados para criar sistemas baseados em linguagem natural. Para continuar expandindo suas habilidades e
aprofundar seu conhecimento prático vamos explorar a criação de um chatbot utilizando o Google Colab e os recursos disponíveis no Hugging Face.
Este projeto irá guiá-lo por todas as etapas, desde a utilização da biblioteca AutoTokenizer, que transforma o texto em uma sequência de tokens, até a implementação de um chatbot funcional que responde a perguntas e interage em tempo real. Além disso, você também aprenderá a criar uma
interface gráfica simples para tornar a interação mais dinâmica e intuitiva. Portanto, para apoiá-lo nesse desafio final e reforçar os principais conceitos abordados ao longo deste curso, vamos realizar as seguintes práticas:

Criação de Conta no Google
1. Caso ainda não tenha uma conta, acesse https://accounts.google.com e siga as instruções para criar conta no Google.

Acessar o Google Colab
1. Entre no Google Colab através do link: https://colab.research.google.com
2. Faça login com sua conta Google

<img width="1916" height="418" alt="image" src="https://github.com/user-attachments/assets/398ad35b-3751-4c6a-aba9-0a36e84b687a" />

Importar o Script no Google Colab

1. No menu superior esquerdo, clique em File (Arquivo) e depois em Upload Notebook (Carregar Notebook).
2. Selecione o arquivo do notebook (ChatBot.ipynb) que deseja carregar para o Google Colab.
[ChatBot (1).ipynb](https://github.com/user-attachments/files/23143187/ChatBot.1.ipynb)

<img width="1913" height="557" alt="image" src="https://github.com/user-attachments/assets/08ab5010-9feb-4193-82fa-f3e861439ff4" />


Executar Trecho a Trecho do Código no Google Colab

1. O código está dividido em células. Para executar cada célula, clique no ícone de “play” que aparece à esquerda de cada bloco de código.
2. Aguarde o término da execução de cada célula antes de prosseguir para a próxima.
3. Opcional: Uma alternativa para executar todas as células automaticamente é selecionar a seguinte opção no menu principal: “Runtime 🡪 Restart Session and Run All”

Interagir com o Chatbot através da Interface Gráfica Criada com Gradio:

1. Após executar todas as células, uma interface gráfica será gerada utilizando a biblioteca gradio.
2. Você verá um campo de texto chamado “user_input” onde poderá inserir suas perguntas e interagir com o chatbot.
3. Digite suas perguntas na interface e o chatbot responderá com base no modelo pré-treinado Zephyr-3B.

Instruções de uso

1. Teste o chatbot digitando perguntas ou mensagens. Por exemplo: Sugestões de parâmetros que podem ser modificados para alterar o
comportamento do Chatbot: 
1. Temperature: O parâmetro temperature controla a aleatoriedade das respostas do chatbot:

● Valores baixos (próximos de 0) resultam em respostas mais precisas e diretas.

● Valores mais altos (próximos de 1) tornam as respostas mais criativas e variadas.

2. Max_new_tokens: O parâmetro max_new_tokens define o número máximo de tokens (palavras ou subpalavras) que o modelo pode gerar em uma resposta.
Aumente esse valor para respostas mais longas.
3. Do_sample: O parâmetro do_sample determina se a geração de texto será baseada em amostragem:

● True permite a geração mais criativa e imprevisível.

● False gera respostas mais determinísticas e seguras.

4. System_prompt:O parâmetro system_prompt define o contexto ou a "personalidade" do chatbot. Você pode ajustar esse prompt para que o chatbot tenha um comportamento mais específico:

● Por exemplo, use "You are an expert analyst and provide detailed insights:" para obter respostas mais analíticas. Você pode personalizar o prompt para orientar o estilo de resposta do chatbot, como ser mais formal ou descontraído.







