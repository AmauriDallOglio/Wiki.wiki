# Observabilidade em Arquitetura .NET com Prometheus e Grafana

## Contexto da Arquitetura

Este projeto segue uma arquitetura moderna de microserviços em .NET, com autenticação centralizada via JWT e um frontend integrador (Maia/BFF).
Cada serviço expõe métricas via /metrics para serem coletadas pelo Prometheus e visualizadas no Grafana.

* Serviços monitorados
* AutenticadorJwt = autenticação e autorização centralizada.
* Maia (Frontend/BFF) = gateway único para o usuário.
* Ollama (IA local) = inteligência artificial offline.
* Email (Backend) = envio de mensagens.
* Dropbox (Backend) = manipulação de arquivos.
* Financeiro (Backend) = gestão financeira.
* Prometheus = coleta de métricas.
* Grafana = visualização e dashboards.

## Configuração do Prometheus

* É uma ferramenta de monitoramento e coleta de métricas.
* Funciona como um “radar”: ele acessa periodicamente os endpoints /metrics dos seus serviços e guarda os dados.
* Esses dados podem ser coisas como:
  * Quantidade de requisições recebidas.
  * Tempo de resposta (latência).
  * Uso de CPU e memória.
  * Status de disponibilidade (UP/DOWN).
* Benefício: você consegue entender o comportamento dos seus sistemas em tempo real, detectar falhas e prever gargalos.



Baixe o Prometheus em [prometheus.io/download](https://prometheus.io/download).

Crie o arquivo prometheus.yml com os jobs dos serviços:

O prometheus.yml atual está configurado apenas para o próprio Prometheus (localhost:9090). Se você quer que ele coletemétricas da sua API .NET, precisa adicionar um novo scrape_config apontando para o endpoint /metrics da sua aplicação.

global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "autenticacaojwt"
    static_configs:
      - targets: ["localhost:5135"]

  - job_name: "maia"
    static_configs:
      - targets: ["localhost:5035"]

  - job_name: "ollama"
    static_configs:
      - targets: ["localhost:5140"]

  - job_name: "email"
    static_configs:
      - targets: ["localhost:5050"]

  - job_name: "dropbox"
    static_configs:
      - targets: ["localhost:5055"]

  - job_name: "financeiro"
    static_configs:
      - targets: ["localhost:5057"]

Crie o script start-prometheus.bat:

'@echo off
cd /d C:\Prometheus
echo Iniciando Prometheus...
start prometheus.exe --config.file=prometheus.yml
timeout /t 5 >nul
start http://localhost:9090/targets
pause'


## Configuração do Grafana

* É uma plataforma de visualização de dados.
* Ele se conecta ao Prometheus (que coleta os dados) e transforma em gráficos, dashboards e alertas.
* Benefício: em vez de olhar números crus, você vê painéis visuais que facilitam a análise e tomada de decisão.
* Exemplo: um gráfico mostrando a latência p95 do serviço Financeiro ou um gauge mostrando se o AutenticadorJwt está UP ou DOWN.

### Para que servem os Dashboards

* São painéis visuais que mostram métricas importantes de cada aplicação.
* Com dashboards você pode:
  * Monitorar disponibilidade (se o serviço está UP/DOWN).
  * Acompanhar tráfego (quantas requisições cada serviço recebe).
  * Medir latência (tempo de resposta).
  * Ver consumo de recursos (CPU, memória).
  * Criar alertas (ex.: se o serviço cair ou se a latência passar de 2 segundos).

### Por que tantas aplicações?

* Em uma arquitetura moderna de microserviços em .NET, cada aplicação tem uma responsabilidade única:
  * AutenticadorJwt = autenticação centralizada.
  * Maia (BFF) = frontend integrador.
  * Ollama = IA local.
  * Email = envio de mensagens.
  * Dropbox = manipulação de arquivos.
  * Financeiro = gestão financeira.
* Benefício: desacoplamento. Cada serviço pode evoluir, escalar ou ser substituído sem impactar os outros.
* O Prometheus + Grafana entram como observabilidade centralizada, monitorando todos esses serviços em conjunto.


Baixe o Grafana em [grafana.com](https://grafana.com/grafana/download).
Rode o servidor (grafana-server.exe).
Acesse http://localhost:3000 (usuário/senha padrão: admin/admin).
Configure o Prometheus como Data Source:
* URL: http://localhost:9090
* Clique em Save & Test.


## Dashboards no Grafana

Métricas principais para .NET




