Efetivamente, na máquina virtual, vamos clicar no botão Criar, e então seremos levados ao painel de criação da máquina virtual na Azure. Nesse painel, existe uma funcionalidade interessante: o Cobalt, que pode auxiliar caso você queira, por exemplo, criar uma VM de baixo custo, otimizada para alta disponibilidade, e assim por diante. Você pode pedir isso para ele, e a ferramenta realizará automaticamente, mas neste momento não vamos usar essa opção.

Primeiro, vamos selecionar nossa assinatura padrão e, como ainda não temos nenhum grupo de recursos, vamos criar um novo. Criamos um grupo com o nome MV1-RG01. Em seguida, damos um nome à nossa máquina virtual — vamos usar Instância01, mas você pode colocar o nome que quiser.

Na região, vamos selecionar West US 2, que é uma região barata e possui várias zonas de disponibilidade. Essa região possui até três zonas possíveis. Você pode deixar que a Azure selecione automaticamente, ou você mesmo pode escolher. Também é possível configurar conjuntos de dimensionamento de máquinas virtuais e conjuntos de disponibilidade, que veremos posteriormente. Por enquanto, vamos deixar no modo simples, utilizando a zona 1.

Em “Tipo de Segurança”, deixamos a opção básica, em que a máquina virtual será configurada com segurança padrão. Existe a alternativa de computação virtual com inicialização confiável, que utiliza um vTPM virtual (um Trusted Platform Module virtualizado), mas não usaremos isso agora. Assim, manteremos a versão padrão.

A imagem indica o sistema operacional que será instalado na máquina virtual. Podemos deixar o Ubuntu, que é uma opção interessante. Também há opções como Windows, Oracle Linux e várias outras, mas manteremos o Ubuntu. A arquitetura pode ser x86 ou ARM64. Ambas são opções válidas.

Existe também a possibilidade de habilitar o desconto do tipo Low Priority/Spot, vendendo sobras de computação, o que reduz bastante o custo, embora seja menos estável. Por enquanto, deixaremos desabilitado.

No tamanho da máquina — o SKU — vamos selecionar uma configuração econômica. Observamos, por exemplo, um modelo que custa aproximadamente US$ 7,59 por mês, que está dentro do limite de serviços gratuitos disponibilizados como crédito na Azure.

O suporte à hibernação é mais voltado ao Windows. Na autenticação, podemos escolher entre senha ou chave SSH. A chave SSH é sempre mais segura e recomendada. Assim, geraremos um novo par de chaves. Podemos escolher qualquer formato e dar um nome, como azure-chave. O sistema marcará como válido e fará o download da chave automaticamente no momento da criação.

As regras de portas de entrada representam o Security Group, equivalente a um firewall que filtra acessos. Por padrão, ele permite que a porta 22 (SSH) seja acessada por qualquer IP. Não é uma boa prática, pois é uma regra extremamente ampla, mas para este primeiro momento será suficiente — depois vamos reforçar essa segurança.

Avançando para a parte de discos, podemos escolher o tamanho. Os tamanhos de 30 e 32 GB, por exemplo, possuem o mesmo custo. Se quiser economizar, é possível trocar o disco Premium SSD por um Standard SSD, reduzindo um pouco o preço. Existe a opção de excluir automaticamente o disco junto com a VM; caso queira preservar o disco após excluir a máquina, basta desmarcar essa opção. A criptografia será padrão, gerenciada pela plataforma.

Também é possível anexar novos discos ou discos existentes, mas não faremos isso agora. Em configurações avançadas, existem opções como discos efêmeros, mas manteremos o padrão.

Na aba Rede, vamos deixar que a Azure crie automaticamente a VNet, a sub-rede e também atribua um IP público. O grupo de segurança criado permitirá SSH na porta 22 de qualquer IP, o que depois ajustaremos como boa prática. Há a opção de excluir automaticamente o IP público e a interface de rede (NIC) ao apagar a VM, o que é útil para evitar recursos órfãos. A aceleração de rede não está disponível para o tipo de máquina selecionada.

No Gerenciamento, o plano básico gratuito está habilitado por padrão. Existe a opção de habilitar login com identidade federada, configurar RBAC, desligamento automático agendado e backup automático. Podemos, por exemplo, configurar o desligamento automático para 23h59 e enviar um e-mail notificando. O backup também pode ser configurado de forma simples, mas deixaremos desativado por enquanto.

O sistema também possui opções de atualização automática do SO, que não habilitaremos.

Em Monitoramento, desabilitamos as opções pagas para evitar custos desnecessários. Há a possibilidade de enviar alertas com base em métricas, o que é útil e custa centavos, como alertar quando CPU passar de 80% ou memória atingir determinado limite, mas deixaremos desligado.

Na aba Avançado, podemos instalar extensões na VM, aplicar scripts, definir dados personalizados, melhorar desempenho com host dedicado, reservar capacidade ou usar grupos de proximidade para manter máquinas físicas próximas entre si. Não utilizaremos essas funcionalidades agora.

Em Tags, poderíamos adicionar marcações, mas seguiremos adiante até a aba final: Revisar e Criar. Aqui vemos o custo total estimado — algo em torno de poucos centavos por hora — bastante barato para uma máquina simples, especialmente considerando que estamos usando créditos gratuitos.

Após revisar, clicamos em Criar. A Azure gera o par de chaves e faz automaticamente o download. Após isso, inicia-se a criação da VM. O processo leva alguns minutos — geralmente uns três ou quatro — e, quando concluído, podemos acessar o recurso.

Com a VM criada, acessamos sua página. Podemos conectar usando várias opções, sendo a principal o SSH. Selecionamos a opção de SSH via Azure Cloud Shell, que realiza algumas pré-configurações e validações. Após a preparação, ele abre o terminal diretamente no navegador e completa a conexão com a VM. O processo inicial demora um pouco, mas depois fica rápido.

Dentro da máquina, podemos executar comandos como ls, navegar pelos diretórios e operar normalmente, como se fosse nossa própria máquina local.

Uma segunda alternativa para conexão é o SSH nativo no nosso computador local, que veremos mais adiante.