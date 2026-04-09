# Índice

- [Índice](#índice)
- [Introdução](#introdução)
- [Objetivos](#objetivos)
- [1. Diagrama de Rede](#diagrama-de-rede)
  - [1.1 Dispositivos na Rede](#dispositivos-na-rede)
      - [Identificação de IPs internos, hostnames](#identificação-de-ips-internos-hostnames)
      - [Inventário do laboratório (rede IntNet)](#inventário-do-laboratório-rede-intnet)
- [2. Wazuh](#wazuh)
  - [2.1 O que é o Wazuh?](#o-que-é-o-wazuh)
    - [2.1.1 Como funciona (arquitetura e fluxo de dados)](#como-funciona-arquitetura-e-fluxo-de-dados)
  - [2.2 Para que serve (no meu projeto)](#para-que-serve-no-meu-projeto)
- [3. Instalação do Wazuh](#instalação-do-wazuh)
  - [3.1. Wazuh Server (rodriguesm)](#wazuh-server-rodriguesm)
  - [3.2. Criação de grupos](#criação-de-grupos)
  - [3.3. Instalação dos Wazuh Agents](#instalação-dos-wazuh-agents)
    - [3.3.1. Debian (Mrodrigues)](#debian-mrodrigues)
    - [3.3.2. Rocky (MR)](#rocky-mr)
    - [3.3.3. Windows 10 (MarcioRodrigues)](#windows-10-marciorodrigues)
- [4. FIM – File Integrity Monitoring](#fim-file-integrity-monitoring)
  - [4.1. Instalar/activar o Audit e preparar o modo whodata](#instalaractivar-o-audit-e-preparar-o-modo-whodata)
    - [4.1.1. Instalar no Debian (Mrodrigues)](#instalar-no-debian-mrodrigues)
    - [4.1.2. Instalar no Rocky (MR)](#instalar-no-rocky-mr)
    - [4.1.3. Ativar no Windows 10 (MarcioRodrigues)](#ativar-no-windows-10-marciorodrigues)
  - [4.2. Configuração no Wazuh Server (via grupos)](#configuração-no-wazuh-server-via-grupos)
  - [4.3. Testes e Provas](#testes-e-provas)
    - [4.3.1 Debian](#debian)
    - [4.3.2 Rocky](#rocky)
    - [4.3.3 Windows](#windows)
- [5. Active Response com Virustotal](#active-response-com-virustotal)
  - [5.1. O que é o VirusTotal?](#o-que-é-o-virustotal)
  - [5.2 Configurações no Wazuh Server](#configurações-no-wazuh-server)
    - [5.2.1 Criação de Local Rules](#criação-de-local-rules)
    - [5.2.2 Edição do ficheiro de configuração ossec.conf](#edição-do-ficheiro-de-configuração-ossec.conf)
  - [5.3 Debian Active Response](#debian-active-response)
    - [5.3.1 Instalação do jq](#instalação-do-jq)
    - [5.3.2 Criação do script para Active Response](#criação-do-script-para-active-response)
    - [5.3.3 Testes para prova](#testes-para-prova)
  - [5.4 Rocky Active Response](#rocky-active-response)
    - [5.4.1 Instalação do jq e criação do script](#instalação-do-jq-e-criação-do-script)
    - [5.4.2 Teste para prova](#teste-para-prova)
  - [5.5 Windows Active Response](#windows-active-response)
    - [5.5.1 Instalação de Python e criação do script](#instalação-de-python-e-criação-do-script)
    - [5.5.2 Testes para Prova](#testes-para-prova-1)
- [6. Active Response com Suricata](#active-response-com-suricata)
  - [6.1 O que é o Suricata](#o-que-é-o-suricata)
  - [6.2 Instalação e Configuração Suricata](#instalação-e-configuração-suricata)
    - [6.2.1 Integração no Grupo de Agentes Linux](#integração-no-grupo-de-agentes-linux)
    - [6.2.2 Instalação e Configuração Suricata no Debian](#instalação-e-configuração-suricata-no-debian)
      - [Instalação do Suricata (Debian)](#instalação-do-suricata-debian)
      - [Atualização de regras (suricata-update)](#atualização-de-regras-suricata-update)
      - [Identificação da interface de rede e edição do ficheiro de configuração](#identificação-da-interface-de-rede-e-edição-do-ficheiro-de-configuração)
      - [Teste rápido de funcionamento](#teste-rápido-de-funcionamento)
    - [6.2.3 Instalação e Configuração Suricata no Rocky](#instalação-e-configuração-suricata-no-rocky)
      - [Instalação do Suricata](#instalação-do-suricata)
      - [Atualização de regras (suricata-update)](#atualização-de-regras-suricata-update-1)
      - [Identificação da interface e configuração](#identificação-da-interface-e-configuração)
      - [Teste de funcionamento e validação local (fast.log)](#teste-de-funcionamento-e-validação-local-fast.log)
  - [6.3 Preparação para os cenários propostos](#preparação-para-os-cenários-propostos)
    - [6.3.1 Preparação dos Agentes](#preparação-dos-agentes)
      - [Instalação do firewalld no Debian (uniformização do cenário)](#instalação-do-firewalld-no-debian-uniformização-do-cenário)
      - [Criação dos sites conforme o enunciado](#criação-dos-sites-conforme-o-enunciado)
    - [6.3.2 Preparação do servidor Wazuh](#preparação-do-servidor-wazuh)
  - [6.4 Active response ao Nmap](#active-response-ao-nmap)
    - [6.4.1 O que é o Nmap](#o-que-é-o-nmap)
    - [6.4.2 Configuração do cenário de testes](#configuração-do-cenário-de-testes)
      - [Redução de “ruído” no Suricata (thresholds).](#redução-de-ruído-no-suricata-thresholds.)
      - [Regras no Wazuh (deteção específica por destino)](#regras-no-wazuh-deteção-específica-por-destino)
      - [Active response no Wazuh Manager (ossec.conf)](#active-response-no-wazuh-manager-ossec.conf)
    - [6.4.3 Testes e provas](#testes-e-provas-1)
      - [Execução do scan (Kali)](#execução-do-scan-kali)
      - [Evidência no Wazuh (alerta + ação)](#evidência-no-wazuh-alerta-ação)
      - [Prova do bloqueio local (auditoria do firewalld)](#prova-do-bloqueio-local-auditoria-do-firewalld)
  - [6.5 Active response a um ataque DOS](#active-response-a-um-ataque-dos)
    - [6.5.1 O que é um ataque DOS](#o-que-é-um-ataque-dos)
    - [6.5.2 Instalação e primeiro uso de GoldenEye](#instalação-e-primeiro-uso-de-goldeneye)
      - [Captura dos primeiros eventos no Wazuh](#captura-dos-primeiros-eventos-no-wazuh)
    - [6.5.3 Criação de regra no Wazuh](#criação-de-regra-no-wazuh)
      - [Regras no Wazuh (correlação por destino)](#regras-no-wazuh-correlação-por-destino)
    - [6.5.4 Active response no Wazuh Manager (ossec.conf)](#active-response-no-wazuh-manager-ossec.conf-1)
    - [6.5.5 Testes finais e Provas](#testes-finais-e-provas)
      - [Validação no Wazuh (threat hunting)](#validação-no-wazuh-threat-hunting)
      - [Validação Local (Agentes)](#validação-local-agentes)
  - [6.6 Active Response a um scan ZAP](#active-response-a-um-scan-zap)
    - [6.6.1 O que é um Web Scan (ex.: ZAP)](#o-que-é-um-web-scan-ex.-zap)
    - [6.6.2 Instalação e primeiro Scan do ZAP](#instalação-e-primeiro-scan-do-zap)
    - [6.6.3 Criação de regra no Suricata dos Agentes.](#criação-de-regra-no-suricata-dos-agentes.)
      - [Confirmação no Wazuh (Threat Hunting) de que a regra dispara](#confirmação-no-wazuh-threat-hunting-de-que-a-regra-dispara)
    - [6.6.4 Criação de regras Wazuh para Active Response](#criação-de-regras-wazuh-para-active-response)
      - [Active Response no Wazuh-manager (ossec.conf)](#active-response-no-wazuh-manager-ossec.conf-2)
    - [6.6.5 Testes finais e Prova](#testes-finais-e-prova)
      - [Execução do scan e criação de evidência (Kali/OWASP ZAP)](#execução-do-scan-e-criação-de-evidência-kaliowasp-zap)
      - [Confirmação no Wazuh](#confirmação-no-wazuh)
      - [Prova local no Rocky e no Debian (auditd)](#prova-local-no-rocky-e-no-debian-auditd)
- [Conclusão](#conclusão)
- [Bibliografia / Webgrafia](#bibliografia-webgrafia)

---

# Introdução

Este relatório documenta o desenvolvimento de um laboratório prático de monitorização e resposta a incidentes com **Wazuh**, com o objetivo de simular um cenário realista de SOC (Security Operations Center): recolha centralizada de eventos, deteção de comportamentos suspeitos e aplicação de respostas automáticas (Active Response) para mitigação de ameaças. O ambiente foi montado em VMware com duas interfaces por máquina (**NAT** para acesso/updates e **IntNet 172.23.110.0/29** para comunicações internas do laboratório), garantindo isolamento e controlo do tráfego durante os testes.

A infraestrutura do laboratório inclui um servidor Ubuntu como **Wazuh Server** (manager/indexer/dashboard), dois endpoints Linux como **agentes** (Rocky e Debian), um endpoint **Windows 10** também como agente, e uma máquina **Kali** de apoio para acesso remoto, validações no Dashboard e execução de ataques/simulações (ex.: OWASP ZAP e outros testes).

Ao longo do trabalho, a abordagem foi sempre **evidence-based**: para cada configuração realizada, foram executados testes controlados e recolhida prova tanto no **Wazuh Dashboard (Threat Hunting/Discover)** como localmente nos sistemas (ex.: logs de auditoria no Windows e registos auditd/firewalld no Linux). Isto permitiu validar não só a geração correta de alertas, mas também a execução efetiva das ações automáticas — como remoção de ficheiros maliciosos e bloqueios temporários de IPs atacantes — alinhadas com os requisitos do enunciado.

# Objetivos

- **Criar e validar o laboratório**

  - Definir inventário de máquinas, IPs e funções na rede interna (IntNet) e garantir conectividade e acesso ao Dashboard.

- **Implementar gestão centralizada por grupos e endpoints**

  - Organizar agentes por sistema operativo (Linux/Windows) para aplicar configurações de forma centralizada.

- **Ativar e testar File Integrity Monitoring (FIM) com whodata**

  - Configurar monitorização de diretórios específicos por agente, com **whodata (audit)** e **report_changes**, garantindo visibilidade de utilizador/processo quando aplicável.


- **Demonstrar Active Response para malware com VirusTotal**

  - Implementar o fluxo completo: detetar ficheiro suspeito via FIM → extrair hash → consultar reputação no VirusTotal → acionar resposta automática para remoção do ficheiro → manter registo auditável de todo o processo.

- **Correlacionar prova no Windows (auditoria do SO)**

  - Confirmar localmente, via Event Viewer/PowerShell, a relação entre criação/escrita do ficheiro e a eliminação efetuada pelo executável do Active Response (remove-threat.exe), usando eventos relevantes (ex.: 4663/4659).

- **Aplicar deteção de ataques a nível de rede com Suricata + Wazuh**

  - Identificar padrões de tráfego anómalo (ex.: nmap, DoS e Web Scans), criar regras locais e correlacionar no Wazuh para acionar respostas automáticas individualizadas por servidor.


- **Cumprir os requisitos do enunciado em bloqueios temporários**

  - Garantir que o IP atacante fica bloqueado com timeouts específicos por alvo (ex.: bloqueios distintos para Rocky e Debian em cenários de ataque), validando via eventos no Wazuh e registos locais (auditd/firewalld).


# 1. Diagrama de Rede

![](images/image2.png)

## 1.1 Dispositivos na Rede

### Identificação de IPs internos, hostnames

**Objetivo:**

Nesta fase configurei os **hostnames** e os **endereços IP internos** atribuídos a cada máquina do laboratório, para garantir que tenho um inventário claro antes de iniciar a instalação e o registo de agentes no Wazuh.

**Nota:** em VMware, configurei **duas interfaces de rede por máquina**: uma em **NAT** (endereços 192.168.x.x) e outra em **IntNet** (172.23.110.X).

**Passos:**

1.  Em cada máquina Linux, executei o comando ip a para listar as interfaces e mostrar qual delas pertence à rede interna (Intnet).

2.  Em seguida, executei hostname para mostrar o nome da máquina.

3.  Na máquina Windows 10, executei ipconfig /all para obter o hostname e os endereços IPv4, mostrando igualmente a interface da rede interna (Intnet).

4.  Registei os dados (hostname + IP IntNet + função da máquina no laboratório) no inventário abaixo (ver Figuras 1 a 5).

### Inventário do laboratório (rede IntNet)

- **rodriguesm** — 172.23.110.1/29 — **Ubuntu** **Wazuh Server** (ver Figura 1).

- **Mrodrigues** — 172.23.110.2/29 — **Debian Wazuh Agent** (ver Figura 2).

- **MR** — 172.23.110.3/29 — **Rocky Wazuh Agent** (ver Figura 3).

- **MarcioRodrigues** — 172.23.110.4/29 — **Windows** **Wazuh Agent** (ver Figura 4).

- **rmarcio** (**Kali**) — 172.23.110.6/29 — **Máquina de apoio**: acesso remoto por SSH às máquinas, acesso ao **Wazuh Dashboard**, execução de **ataques de teste** e **scans,** escolhi o último endereço da rede. (ver Figura 5).

![](images/image3.png)
<sub>**Figura 1 —** ip a e hostname na máquina **rodriguesm** (Ubuntu Server / Wazuh Server), com identificação da interface **em intnet 172.23.110.1/29**.</sub>

![](images/image4.png)
<sub>**Figura 2 —** ip a e hostname na máquina **Mrodrigues** (Debian), com identificação da interface em **Intnet 172.23.110.2/29**.</sub>

![](images/image5.png)
<sub>**Figura 3 —** ip a e hostname na máquina **MR** (Rocky), com identificação da interface em **Intnet 172.23.110.3/29**.</sub>

![](images/image6.png)
<sub>**Figura 4 —** ipconfig /all na máquina **MarcioRodrigues** (Windows 10 / Wazuh Agent), com identificação do IPv4 em **Intnet 172.23.110.4/29**.</sub>

![](images/image7.png)
<sub>**Figura 5 —** ip a e hostname na máquina **rmarcio** (Kali), com identificação da interface em **Intnet 172.23.110.6/29**.</sub>

# 2. Wazuh

## 2.1 O que é o Wazuh?

O **Wazuh** é uma plataforma **open-source** de segurança utilizada para **prevenção, deteção e resposta a ameaças**, com capacidade de monitorizar workloads **on-premises**, virtualizados e em ambientes cloud. No contexto deste projeto, vou usar o Wazuh como solução central para recolher eventos dos sistemas, analisá-los e apresentar alertas e indicadores num painel (dashboard) para posterior validação com testes e simulações.

### 2.1.1 Como funciona (arquitetura e fluxo de dados)

Para compreender a instalação e a integração dos endpoints, é possível visualizar a arquitetura base indicada na documentação e no overview oficial (ver Figura 6).

![](images/image8.png)
<sub>**Figura 6 —** Visão geral da arquitetura do Wazuh: endpoints com **Wazuh Agent** a enviar dados para os componentes centrais (**Wazuh Server**, **Wazuh Indexer** e **Wazuh Dashboard**).</sub>

De forma resumida, o funcionamento é o seguinte:

- **Wazuh Agent (nos endpoints)**: instala-se um agente em cada máquina que pretendo monitorizar (por exemplo, os meus Wazuh Agents em Linux e Windows). Este agente recolhe e encaminha dados de segurança para o componente central de análise.

- **Wazuh Server (componente central)**: o Wazuh Server recebe os dados recolhidos e faz a **análise** para detetar **ameaças, anomalias e potenciais violações de compliance**, gerando alertas quando identifica atividade suspeita.

- **Wazuh Indexer (armazenamento/pesquisa)**: os alertas/eventos analisados são encaminhados para o Wazuh Indexer (no meu cenário, o Wazuh Server também é indexer), que é responsável por **indexar e armazenar** informação, permitindo pesquisa e análises com baixa latência.

- **Wazuh Dashboard (gestão e visualização)**: o Dashboard é a interface web onde visualizo alertas e métricas, monitorizo o estado dos agentes e faço gestão de configurações de monitorização.

Na prática, isto significa que eu configuro os endpoints (com agente) para enviarem telemetria para o servidor, o servidor gera alertas a partir da análise, o indexer guarda e disponibiliza a informação, e o dashboard apresenta tudo de forma consolidada (ver Figura 6).

## 2.2 Para que serve (no meu projeto)

Vou utilizar o Wazuh principalmente para:

- **Monitorização centralizada** do estado e atividade dos endpoints (Linux e Windows), com visibilidade em tempo real no dashboard.

- **Deteção e alerta** de atividade suspeita, anomalias e eventos relevantes de segurança, com base na análise feita pelo Wazuh Server.

- **Pesquisa e correlação** de eventos/alertas, garantindo que consigo consultar rapidamente histórico e evidências durante os cenários de teste.

**Referências:**

<https://wazuh.com/>

<https://wazuh.com/platform/overview/>

# 3. Instalação do Wazuh

**Objetivo**  
Nesta secção mostrarei a instalação do **Wazuh Server** (com os componentes necessários para indexação e dashboard) e preparei o ambiente para, de seguida, mostrar a instalação e o registo dos **Wazuh Agents** nas restantes máquinas.

## 3.1. Wazuh Server (rodriguesm)

Instalei o Wazuh Server na máquina **rodriguesm (172.23.110.1)**, validei o acesso ao **Wazuh Dashboard** e apliquei ajustes recomendados: desativação de atualizações automáticas (conforme documentação oficial) e ativação de logging completo (logall).

Referência: documentação “Quickstart” do Wazuh:

([https://documentation.wazuh.com/current/quickstart.html](https://documentation.wazuh.com/current/quickstart.html?utm_source=chatgpt.com)).

**Passos:**

1.  **Acedi ao servidor por SSH a partir da máquina Kali (rmarcio)**, usando o IP interno da rede Intnet (ver Figura 7).

![](images/image9.png)
<sub>**Figura 7 —** Acesso por SSH a partir do Kali (**rmarcio**) para o Wazuh Server (**rodriguesm / 172.23.110.1**).</sub>

2.  **Executei o instalador oficial (assistente de instalação)**, descarregando o script e iniciando a instalação “all-in-one” com a opção -a (ver Figura 8).

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```


![](images/image10.png)
<sub>**Figura 8 —** Execução do instalador oficial (wazuh-install.sh -a) e início do assistente de instalação no servidor.</sub>

3.  **Confirmei o fim da instalação** e guardei as credenciais geradas automaticamente para o acesso ao dashboard (ver Figura 9).

![](images/image11.png)
<sub>**Figura 9 —** Conclusão da instalação: credenciais geradas automaticamente.</sub>

4.  **Validei o acesso ao Wazuh Dashboard** a partir do Kali, via browser para o IP do servidor (ver Figuras 10 e 11).

**No navegador, acedi a:**

*https://172.23.110.1*

![](images/image12.png)
<sub>**Figura 10 —** Página de login do Wazuh Dashboard acedida a partir do Kali em https://172.23.110.1.</sub>

![](images/image13.png)
<sub>**Figura 11 —** Dashboard (overview) após autenticação: instância funcional, ainda sem agentes registados.</sub>

5.  **Desativei atualizações automáticas do repositório Wazuh**, conforme recomendado na documentação, para não haver updates indesejáveis que comprometam o ambiente, comentando as entradas do repositório e atualizando o índice de pacotes (ver Figura 12).

```bash
sudo sed -i 's/^deb /#deb /' /etc/apt/sources.list.d/wazuh.list
sudo apt update
```


![](images/image14.png)
<sub>**Figura 12 —** Desativação de updates automáticos do repositório Wazuh (comentário das linhas deb em wazuh.list) e apt update subsequente.</sub>

6.  **Ativei logall no Wazuh Manager**, fazendo backup do ficheiro de configuração, editando ossec.conf e reiniciando o serviço wazuh-manager (ver Figuras 13 e 14).

> Garantindo recolha mais completa de logs para facilitar validação e troubleshooting dos cenários seguintes.

```bash
sudo cp -va /var/ossec/etc/ossec.conf /var/ossec/etc/ossec_original.conf
sudo nano /var/ossec/etc/ossec.conf
sudo systemctl restart wazuh-manager
```


**Alteração aplicada no ficheiro /var/ossec/etc/ossec.conf:**

```xml
<logall>yes</logall>
```


![](images/image15.png)
<sub>**Figura 13 —** Backup do ficheiro ossec.conf, edição e reinício do serviço wazuh-manager.</sub>

![](images/image16.png)
<sub>**Figura 14 —** Configuração do Wazuh Manager: ativação de `<logall>yes</logall>` em /var/ossec/etc/ossec.conf.</sub>

## 3.2. Criação de grupos

Antes de instalar os Wazuh Agents, criei grupos no Wazuh Dashboard para **agrupar os agentes por sistema operativo**. Assim, mais tarde, quando eu editar a configuração de um grupo, as mudanças serão aplicadas a todas as máquinas desse grupo. Durante a instalação dos agentes, vou atribuir a cada máquina o grupo correspondente (Linux/Windows), como irei mostrar durante essa secção.

**Passos:**

1.  **Acedi ao Wazuh Dashboard** a partir do Kali e naveguei para **Agents management → Groups** (ver Figura 15).

![](images/image17.png)
<sub>**Figura 15 —** Barra lateral do Wazuh Dashboard com acesso à secção **Groups** em *Agents management*.</sub>

2.  Cliquei em **Add new group**, introduzi o nome **Linux** e confirmei a criação do grupo (ver Figura 16).

![](images/image18.png)
<sub>**Figura 16 —** Criação do grupo **Linux** no Wazuh Dashboard através da opção **Add new group**.</sub>

3.  Repeti o mesmo procedimento para criar o grupo **Windows** e confirmei que ambos os grupos ficaram listados, juntamente com o grupo **default** (ver Figura 17).

![](images/image19.png)
<sub>**Figura 17 —** Lista de grupos no Wazuh Dashboard após criação: **Linux** e **Windows**.</sub>

**Resultado esperado:**

No final deste passo, os grupos **Linux** e **Windows** ficam criados no Wazuh Dashboard e prontos a serem atribuídos aos agentes durante a instalação. Desta forma, consigo aplicar configurações específicas por sistema operativo de forma centralizada (por grupo), sem ter de alterar máquina a máquina.

## 3.3. Instalação dos Wazuh Agents

O objetivo desta secção é instalar e registar os **Wazuh Agents** nas máquinas do laboratório, atribuindo a cada endpoint o **grupo correto** (Linux/Windows) criado anteriormente, para que a gestão de configuração fique centralizada por sistema operativo.

### 3.3.1. Debian (Mrodrigues)

Nesta etapa, instalei o Wazuh Agent na máquina **Debian (hostname: Mrodrigues)**, recorrendo ao assistente do Wazuh Dashboard para gerar os comandos de instalação com o **Wazuh Manager = 172.23.110.1** e com atribuição ao grupo **Linux**.

**Passos:**

1.  No Wazuh Dashboard, a partir da página *Overview*, cliquei em **Deploy new agent** para iniciar o assistente de instalação de um novo agente (ver Figura 18).

![](images/image20.png)
<sub>**Figura 18 —** Botão **Deploy new agent** no *Overview* do Wazuh Dashboard para iniciar a instalação de um novo agente.</sub>

2.  No assistente, selecionei o pacote para **Linux (DEB amd64)** e confirmei o **Server address = 172.23.110.1**. Defini também o nome do agente como **Mrodrigues** (ver Figura 19).

![](images/image21.png)
<sub>**Figura 19 —** Seleção do tipo de agente (Linux/DEB) e definição do endereço do servidor (**172.23.110.1**) e do nome do agente (**Mrodrigues**).</sub>

3.  Ainda no assistente, escolhi o grupo **Linux** (criado na secção anterior) e copiei os comandos apresentados para instalação e arranque do agente (ver Figura 20).

![](images/image22.png)  
<sub>**Figura 20 —** Comandos gerados pelo Wazuh Dashboard para instalação do agente, já com o grupo **Linux** e o servidor **172.23.110.1**.</sub>

4.  Na máquina Debian **Mrodrigues**, colei e executei os comandos fornecidos pelo Dashboard: primeiro descarreguei e instalei o pacote .deb, e depois ativei/iniciei o serviço wazuh-agent (ver Figura 21).

**Comandos executados (Debian):**

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.1-1_amd64.deb && sudo WAZUH_MANAGER='172.23.110.1' WAZUH_AGENT_GROUP='Linux' WAZUH_AGENT_NAME='Mrodrigues' dpkg -i ./wazuh-agent_4.14.1-1_amd64.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```


![](images/image23.png)
<sub>**Figura 21 —** Execução dos comandos no Debian: download e instalação do pacote do Wazuh Agent e ativação/arranque do serviço wazuh-agent.</sub>

5.  Voltei ao Wazuh Dashboard e confirmei que o agente **Mrodrigues** ficou registado com o IP **172.23.110.2**, no grupo **Linux**, e com estado **active** (ver Figura 22).

![](images/image24.png)  
<sub>**Figura 22 —** Agente **Mrodrigues** visível na lista de *Endpoints/Agents*, associado ao grupo **Linux** e com estado **active**.</sub>

**Resultado esperado:**  
No final desta etapa, a máquina **Debian (Mrodrigues)** fica com o **Wazuh Agent instalado e em execução**, registado no Wazuh Server (**172.23.110.1**) e corretamente associado ao grupo **Linux**, aparecendo no Dashboard com estado **ativo**.

### 3.3.2. Rocky (MR)

Nesta etapa instalei o Wazuh Agent na máquina **Rocky Linux (hostname: MR)**, recorrendo novamente ao assistente do Wazuh Dashboard para gerar os comandos corretos com o **Wazuh Manager = 172.23.110.1** e com atribuição ao grupo **Linux**.

**Passos:**

1.  No Wazuh Dashboard, na lista de agentes (*Endpoints/Agents*), cliquei em **Deploy new agent** para iniciar a adição de mais um endpoint (ver Figura 23).

![](images/image25.png)
<sub>**Figura 23 —** Lista de agentes no Wazuh Dashboard com a opção **Deploy new agent** para adicionar um novo agente.</sub>

2.  No assistente, selecionei **Linux (RPM amd64)**, confirmei o **Server address = 172.23.110.1** e defini o nome do agente como **MR** (ver Figura 24).

![](images/image26.png)
<sub>**Figura 24 —** Seleção do pacote **Linux (RPM)**, definição do servidor (**172.23.110.1**) e nome do agente (**MR**) no assistente.</sub>

3.  Ainda no assistente, escolhi o grupo **Linux** e copiei os comandos apresentados para instalação e arranque do agente (ver Figura 25).

![](images/image27.png)
<sub>**Figura 25 —** Comandos gerados pelo Dashboard para instalação do agente **MR** com grupo **Linux** e servidor **172.23.110.1**.</sub>

4.  A partir do Kali, liguei-me por **SSH** à máquina Rocky (**172.23.110.3**) para executar os comandos diretamente no endpoint (ver Figura 26).

![](images/image28.png)
<sub>**Figura 26 —** Acesso por SSH a partir do Kali para a máquina Rocky **MR (172.23.110.3)**.</sub>

5.  Na máquina Rocky, colei e executei os comandos fornecidos pelo Dashboard: primeiro descarreguei e instalei o pacote .rpm e depois ativei/iniciei o serviço wazuh-agent (ver Figura 27).

**Comandos executados (Rocky):**

```bash
curl -o wazuh-agent-4.14.1-1.x86_64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.14.1-1.x86_64.rpm && sudo WAZUH_MANAGER='172.23.110.1' WAZUH_AGENT_GROUP='Linux' WAZUH_AGENT_NAME='MR' rpm -ihv wazuh-agent-4.14.1-1.x86_64.rpm
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```


![](images/image29.png)
<sub>**Figura 27 —** Execução dos comandos no Rocky: instalação do pacote do Wazuh Agent e ativação/arranque do serviço wazuh-agent.</sub>

6.  Voltei ao Wazuh Dashboard e confirmei que o agente **MR** ficou registado com o IP **172.23.110.3**, associado ao grupo **Linux**, e com estado **active** (ver Figura 28).

![](images/image30.png)
<sub>**Figura 28 —** Lista de agentes no Dashboard com **Mrodrigues (Debian)** e **MR (Rocky)** registados e com estado **active**.</sub>

**Resultado:**

No final desta etapa, a máquina **Rocky (MR)** fica com o **Wazuh Agent instalado e em execução**, registado no Wazuh Server (**172.23.110.1**) e corretamente associado ao grupo **Linux**, aparecendo no Dashboard com estado **ativo**.

### 3.3.3. Windows 10 (MarcioRodrigues)

Nesta etapa instalei o **Wazuh Agent** na máquina **Windows 10 (hostname: MarcioRodrigues)** e associei o endpoint ao grupo **Windows**, garantindo que as configurações específicas para este sistema operativo possam ser aplicadas centralmente.

**Passos:**

1.  No Wazuh Dashboard, iniciei a instalação de um novo agente e selecionei a opção **Windows (MSI 32/64 bits)**. Confirmei também o **Server address = 172.23.110.1** e defini o nome do agente como **MarcioRodrigues** (ver Figura 29).

![](images/image31.png)
<sub>**Figura 29 —** Assistente *Deploy new agent*: seleção de **Windows (MSI)**, definição do servidor **172.23.110.1** e nome do agente **MarcioRodrigues**.</sub>

2.  Ainda no assistente, atribuí o grupo **Windows** e copiei os comandos apresentados para instalação do agente via **PowerShell** (ver Figura 30).

![](images/image32.png)
<sub>**Figura 30 —** Comandos gerados pelo Dashboard para instalação do agente Windows com o grupo **Windows** e servidor **172.23.110.1**.</sub>

3.  Na máquina Windows 10, abri o **Windows PowerShell como Administrador**, colei e executei os comandos fornecidos pelo Dashboard para descarregar e instalar o agente, e em seguida iniciei o serviço do Wazuh (ver Figura 31).

**Comandos executados (Windows PowerShell – Administrador):**

```bash
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.1-1.msi -OutFile \$env:tmp\wazuh-agent
```


msiexec.exe /i \$env:tmp\wazuh-agent /q WAZUH_MANAGER='172.23.110.1' WAZUH_AGENT_GROUP='Windows' WAZUH_AGENT_NAME='MarcioRodrigues'

```bash
NET START Wazuh
```


![](images/image33.png)
<sub>**Figura 31 —** Execução dos comandos no PowerShell: instalação do Wazuh Agent e arranque do serviço **Wazuh** com sucesso.</sub>

4.  Voltei ao Wazuh Dashboard e confirmei que o agente **MarcioRodrigues** ficou registado com o IP interno **172.23.110.4**, associado ao grupo **Windows**, e com estado **active** (ver Figura 32).

![](images/image34.png)
<sub>**Figura 32 —** Lista de agentes no Dashboard com o agente **MarcioRodrigues (Windows 10)** registado, no grupo **Windows**, com estado **active**.</sub>

**Resultado:**

No final desta etapa, a máquina **Windows 10 (MarcioRodrigues)** fica com o **Wazuh Agent instalado e em execução**, registado no Wazuh Server (**172.23.110.1**) e corretamente associado ao grupo **Windows**, aparecendo no Dashboard como **ativo**.

**Conclusão da instalação dos Wazuh Agents.**

Após a instalação do Wazuh Server, concluí o processo de **instalação e registo dos agentes** nos endpoints do laboratório. Instalei com sucesso os agentes em **Debian (Mrodrigues)**, **Rocky Linux (MR)** e **Windows 10 (MarcioRodrigues)**, garantindo que cada máquina ficou associada ao **grupo correto** (Linux ou Windows) e com estado **active** no Wazuh Dashboard. Com isto, a infraestrutura fica pronta para as próximas fases do projeto, onde irei aplicar configurações por grupo e executar cenários de teste para validar deteções e geração de alertas.

# 4. FIM – File Integrity Monitoring 

O objetivo desta secção é configurar o **FIM** de forma a que o Wazuh gere alertas quando existirem **adições, alterações ou eliminações de ficheiros** nos diretórios definidos para monitorização.

**Locais a “vigiar” (neste projeto):**

- **Rocky (MR):** /home/formando

- **Debian (Mrodrigues):** /home/formando/Downloads

- **Windows 10/11 (MarcioRodrigues):** para **todos os utilizadores locais**, a pasta C:\Users\username\Documents (vou demonstrar com 2 utilizadores: **formando** e **bacalhau**).

## 4.1. Instalar/activar o Audit e preparar o modo whodata

Para que o FIM consiga indicar **“quem fez o quê”** (utilizador/processo), vou usar o modo **whodata**.

No **Linux**, isto depende do subsistema **auditd** (Audit) e respetivos plugins, pelo que instalei e ativei os componentes necessários antes de avançar para a configuração do Wazuh.

No **Windows**, ativei a auditoria necessária via políticas locais e reiniciei o serviço do agente, para garantir que os eventos passam a ser recolhidos.

### 4.1.1. Instalar no Debian (Mrodrigues)

**Comandos:**

```bash
sudo apt install auditd audispd-plugins
sudo systemctl restart auditd wazuh-agent
```


**Passos:**

1.  Na máquina **Debian (Mrodrigues)** instalei os pacotes auditd e audispd-plugins, necessários para suporte ao *whodata* (ver Figura 33).

![](images/image35.png)
<sub>**Figura 33 —** Instalação de auditd e audispd-plugins no Debian.</sub>

2.  No final, reiniciei o serviço auditd e o serviço wazuh-agent para garantir que o agente passa a conseguir usar o Audit (ver Figura 34).

![](images/image36.png)
<sub>**Figura 34 —** Reinício dos serviços auditd e wazuh-agent após instalação no Debian.</sub>

**Resultado esperado:**

O auditd fica instalado e operacional no Debian, e o wazuh-agent fica reiniciado para que, mais à frente, o FIM em modo *whodata* consiga identificar utilizador/ação nos diretórios monitorizados.

### 

### 4.1.2. Instalar no Rocky (MR)

**Comandos:**

```bash
sudo yum install audit audispd-plugins
sudo dnf install -y audit-rules
```


**Passos:**

1.  Acedi à máquina **Rocky (MR)** (via SSH a partir do Kali) e instalei audit e audispd-plugins (ver Figura 35).

![](images/image37.png)
<sub>**Figura 35 —** Instalação de audit e audispd-plugins no Rocky.</sub>

2.  Instalei também o pacote audit-rules, necessário para disponibilizar regras base do audit no sistema (ver Figura 36).

![](images/image38.png)
<sub>**Figura 36 —** Instalação de audit-rules no Rocky.</sub>

3.  Ao tentar reiniciar manualmente o serviço auditd, obtive o erro **“Operation refused”** (o serviço estava configurado para recusar start/stop manual). Para resolver, editei o serviço com systemctl edit e apliquei um *override* para permitir o restart manual; de seguida reiniciei auditd e o wazuh-agent (ver Figuras 37 e 38).

**Comandos**:

```bash
sudo systemctl edit auditd.service
sudo systemctl restart auditd
sudo systemctl restart wazuh-agent
```


**Conteúdo aplicado no override do serviço (override.conf):**

\[Unit\]

RefuseManualStart=no

RefuseManualStop=no

![](images/image39.png)
<sub>**Figura 37 —** Erro ao reiniciar auditd (“Operation refused”) e execução de systemctl edit auditd.service, seguido do reinício de auditd e wazuh-agent com sucesso .</sub>

![](images/image40.png)
<sub>**Figura 38 —** Ficheiro *override.conf* do auditd.service com RefuseManualStart=no e RefuseManualStop=no para permitir reinícios manuais.</sub>

**Resultado esperado:**

O Audit fica instalado no Rocky e o auditd fica funcional, permitindo que o Wazuh (em modo *whodata*) consiga associar alterações de ficheiros a utilizadores/ações. O wazuh-agent é reiniciado para garantir que passa a recolher eventos com a configuração atualizada.

### 4.1.3. Ativar no Windows 10 (MarcioRodrigues)

**Passos:**

1.  Na máquina Windows, abri a janela **Run** e executei gpedit.msc para aceder ao **Local Group Policy Editor** (ver Figura 39).

![](images/image41.png)
<sub>**Figura 39 —** Abertura do editor de políticas locais através do comando gpedit.msc.</sub>

2.  No **Local Group Policy Editor**, naveguei até às políticas de auditoria avançada e confirmei/ativei categorias relevantes de auditoria para monitorização de acessos a objetos (FIM), garantindo que o Windows gera eventos necessários para o agente (ver Figura 40).

![](images/image42.png)
<sub>**Figura 40 —** Políticas de auditoria avançada no Windows (Object Access), com auditoria ativa para subcategorias relevantes.</sub>

3.  Após a alteração das políticas, reiniciei o serviço do agente Wazuh no Windows para aplicar de imediato as novas definições (ver Figura 41).

**Comandos:**

Restart-Service -Name wazuh

![](images/image43.png)
<sub>**Figura 41 —** Reinício do serviço do agente Wazuh via PowerShell (Restart-Service -Name wazuh).</sub>

4.  Por fim, criei/validei a existência de **dois utilizadores locais** (conforme pedido no enunciado) para garantir que o FIM vai produzir resultados consistentes por utilizador na pasta C:\Users\username\Documents (ver Figura 42).

![](images/image44.png)
<sub>**Figura 42 —** Pasta C:\Users\\ com múltiplos utilizadores locais (ex.: bacalhau e Formando), para demonstração do FIM por utilizador.</sub>

**Resultado esperado:**

A auditoria necessária no Windows fica ativa e o agente Wazuh reiniciado, ficando o sistema preparado para, na configuração seguinte, monitorizar C:\Users\\\Documents e gerar alertas de criação/alteração/remoção de ficheiros para qualquer utilizador local (incluindo utilizadores adicionados posteriormente).

## 4.2. Configuração no Wazuh Server (via grupos)

Utilizei os **grupos criados na secção 3.2** para aplicar configurações de FIM de forma centralizada. Ao clicar em **Save**, o Wazuh guarda a configuração do grupo e propaga-a para os agentes desse grupo, sem necessidade de editar individualmente em cada agente.

**Passos:**

1.  No dashboard, acedi a **Agents management → Groups** e selecionei a opção de **editar a configuração do grupo** (ver Figura 25).

![](images/image45.png)
<sub>**Figura 25 —** Acesso aos grupos e opção *Edit group configuration* dos Linux.</sub>

2.  No grupo **Linux**, configurei o syscheck com **whodata** e report_changes, aplicando diretórios diferentes por agente name (conforme o enunciado):

    - Rocky (MR): /home/formando

    - Debian (Mrodrigues): /home/formando/Downloads (ver Figura 26).

    - **whodata="yes"** (utilização do audit)

    - **report_changes="yes"** (para guardar diffs quando aplicável)

```xml
<agent_config name="MR">
  <syscheck>
    <directories check_all="yes" whodata="yes" report_changes="yes">/home/formando</directories>
    <whodata>
      <provider>audit</provider>
    </whodata>
  </syscheck>
</agent_config>
<agent_config name="Mrodrigues">
  <syscheck>
    <directories check_all="yes" whodata="yes" report_changes="yes">/home/formando/Downloads</directories>
    <whodata>
      <provider>audit</provider>
    </whodata>
  </syscheck>
</agent_config>
```


![](images/image46.png)
<sub>**Figura 26 —** agent.conf do grupo Linux com FIM (whodata="yes" + provider audit) e diretórios por agente.</sub>

3.  Depois parti para a configuração do grupo Windows (ver Figura 27).

![](images/image47.png)
<sub>**Figura 27 —** Acesso aos grupos e opção *Edit group configuration* do Windows.</sub>

4.  No grupo **Windows**, editei a configuração e defini a monitorização para todos os utilizadores locais com wildcard (ver Figura 28).

```xml
<agent_config os="Windows">
  <syscheck>
    <directories whodata="yes" report_changes="yes">C:\Users\\\Documents</directories>
  </syscheck>
</agent_config>
```


![](images/image48.png)
<sub>**Figura 28 —** agent.conf do grupo Windows com FIM em C:\Users\\\Documents.</sub>

**Resultado esperado:**

Todos os agentes do grupo passam a reportar eventos FIM de acordo com a pasta definida.

- Rocky (MR) → /home/formando

- Debian (Mrodrigues) → /home/formando/Downloads

- Windows (MarcioRodrigues) → C:\Users\\\Documents

O Wazuh começa a gerar alertas de **added / modified / deleted**, e quando possível inclui dados do **utilizador/processo** (whodata).

## 4.3. Testes e Provas

### 4.3.1 Debian

Realizei testes no Debian criando, alterando e removendo um ficheiro no diretório monitorizado (/home/formando/Downloads) e validei a geração de eventos no Wazuh Dashboard (ver Figuras 29 a 34).

**Passos:**

1.  No Debian, executei ações de criação/edição/remoção do ficheiro:

cd ~/Downloads

```bash
touch ficheiro.txt
nano ficheiro.txt
rm ficheiro.txt
```


![](images/image49.png)
<sub>**Figura 29 —** Criação, edição e remoção do ficheiro no Debian (diretório monitorizado).</sub>

![](images/image50.png)
<sub>**Figura 30 —** Conteúdo inserido no ficheiro.txt durante a edição.</sub>

2.  **Verificação no Wazuh Dashboard** (ver Figura 31).

- Acedi ao menu **File Integrity Monitoring → Events** e confirmei que surgiram 3 eventos correspondentes:

  - **added** (ficheiro criado)

  - **modified** (checksum alterado e/ou diff registado)

  - **deleted** (ficheiro removido)

![](images/image51.png)
<sub>**Figura 31 —** Eventos FIM no dashboard para Mrodrigues (Debian).</sub>

3.  Abri o detalhe do evento de criação e visualizei campos do whodata, que permitem provar que o FIM funcionou incluindo (ver Figura 32).

    - processo (ex.: /usr/bin/touch)

    - utilizador (ex.: formando)

    <!-- -->

    - Path que foi monitorizado (/home/formando/Downloads/ficheiro.txt).

![](images/image52.png)
<sub>**Figura 32 —** Detalhe do evento com utilizador/processo e path.</sub>

4.  Confirmei também o conteúdo/diff e alterações de hash no alerta de checksum changed (ver Figura 33).

![](images/image53.png)
<sub>**Figura 33 —** Diff/conteúdo alterado e hashes após modificação.</sub>

5.  Por fim, validei o registo do evento de eliminação (“File deleted”) no detalhe do alerta (ver Figura 34).

![](images/image54.png)
<sub>**Figura 34 —** Detalhe do alerta com “File deleted”.</sub>

6.  Para fechar a prova, validei também diretamente pelo log do audit:

```bash
sudo tail -n 300 /var/log/audit/audit.log \| grep ficheiro
```


![](images/image55.png)
<sub>**Figura 35 —** Logs do audit, onde aparecem entradas associadas ao ficheiro.txt, incluindo ações como CREATE, NORMAL (edição) e DELETE.</sub>

**Resultado e conclusão Debian:**

No Wazuh ficam registados 3 eventos FIM (added/modified/deleted) para /home/formando/Downloads/ficheiro.txt, e nos detalhes do evento existe prova do nome do ficheiro, do utilizador e do conteúdo alterado.

Em paralelo, o audit.log mostra eventos consistentes (CREATE/NORMAL/DELETE) associados ao mesmo ficheiro, comprovando a recolha pelo auditd.

### 4.3.2 Rocky

Realizei testes no Rocky (agente **MR**) criando, alterando e removendo um ficheiro no diretório monitorizado (**/home/formando**) e validei a geração de eventos no Wazuh Dashboard (FIM) e nos logs do audit.

**Passos:**

1.  No Rocky, executei ações de criação/edição/remoção do ficheiro no diretório monitorizado e depois comprovei com os logs do audit:

**Comandos:**

```bash
touch ficheiroRocky.txt
nano ficheiroRocky.txt
rm ficheiroRocky.txt
sudo tail -n 400 /var/log/audit/audit.log \| grep ficheiroRocky
```


![](images/image56.png)
<sub>**Figura 36** — Comandos executados no Rocky e evidência no audit.log (CREATE/NORMAL/DELETE) para ficheiroRocky.txt.</sub>

2.  No Wazuh Dashboard, acedi a **File Integrity Monitoring → Events** e confirmei que surgiram os eventos para o agente **MR**.

![](images/image57.png)
<sub>**Figura 37** — Lista de eventos FIM (added/modified/deleted) para /home/formando/ficheiroRocky.txt.</sub>

3.  Abri o detalhe do evento de criação (**added**) e comprovei o caminho do ficheiro e a informação do evento.

![](images/image58.png)
<sub>**Figura 38** — Detalhe do evento “added” com syscheck.path e metadados do alerta.</sub>

4.  No evento de modificação (**modified**), confirmei a informação registada pelo syscheck/whodata e pelo wazuh (incluindo utilizador/processo e o que foi modificado).

![](images/image59.png)
<sub>**Figura 39** — Detalhe do evento “modified”.</sub>

5.  Por fim, validei o evento de eliminação (**deleted**) no detalhe do alerta.

![](images/image60.png)
<sub>**Figura 40** — Detalhe do evento “deleted” (“File deleted”) para /home/formando/ficheiroRocky.txt.</sub>

**Resultado e Conclusão Rocky:**

- O Wazuh regista **3 eventos FIM** para o ficheiro monitorizado (**added / modified / deleted**).

- Os logs do **auditd** no Rocky apresentam eventos coerentes com as ações efetuadas.

### 4.3.3 Windows

Criação de dois ficheiros para **2 utilizadores locais diferentes**, edição e eliminação com o comando **del**. Confirmação da geração de alertas no Wazuh para o agente Windows e validação de cada evento para cada ficheiro.

**Passos:**

1.  No Windows, criei e editei um ficheiro no diretório monitorizado do utilizador **Formando** (**C:\Users\Formando\Documents**), usando o Notepad.

![](images/image61.png)
<sub>**Figura 41 —** Criação/edição do ficheiro ficheiroWin.txt no perfil do utilizador Formando.</sub>

2.  Repeti o mesmo procedimento para o utilizador **bacalhau** (**C:\Users\bacalhau\Documents**), garantindo a demonstração para dois utilizadores locais distintos (como pedido no enunciado).

![](images/image62.png)
<sub>**Figura 42 —** Criação/edição do ficheiro ficheiroBacalhau.txt no perfil do utilizador bacalhau.</sub>

3.  No Wazuh Dashboard (File Integrity Monitoring → Events), confirmei que surgiram **6 eventos**, correspondentes a **added/modified/deleted** para cada um dos ficheiros (Formando e bacalhau).

![](images/image63.png)
<sub>**Figura 43 —** Eventos FIM no dashboard para o agente Windows (dois utilizadores, dois ficheiros).</sub>

4.  Validei o evento **added** do ficheiro do utilizador **Formando**, confirmando o caminho **C:\Users\Formando\Documents\ficheiroWin.txt**.

![](images/image64.png)
<sub>**Figura 44 —** Detalhe do evento “File added” (ficheiroWin.txt).</sub>

5.  Validei o evento **modified** do ficheiro do utilizador **Formando**, confirmando o **diff/conteúdo** e a alteração de **hash/checksum**.

![](images/image65.png)
<sub>**Figura 45 —** Detalhe do evento “Integrity checksum changed” (diff e hashes) para ficheiroWin.txt.</sub>

6.  Validei o evento **deleted** do ficheiro do utilizador **Formando**, confirmando a eliminação (ex.: comando **del**).

![](images/image66.png)
<sub>**Figura 46 —** Detalhe do evento “File deleted” para ficheiroWin.txt.</sub>

7.  Validei o evento **added** do ficheiro do utilizador **bacalhau**, confirmando o caminho **C:\Users\bacalhau\Documents\ficheiroBacalhau.txt**.

![](images/image67.png)
<sub>**Figura 47 —** Detalhe do evento “File added” para ficheiroBacalhau.txt.</sub>

8.  Validei o evento **modified** do ficheiro do utilizador **bacalhau**, confirmando a alteração (checksum/hashes e evidência no detalhe do evento).

![](images/image68.png)
<sub>**Figura 48 —** Detalhe do evento “Integrity checksum changed” para ficheiroBacalhau.txt.</sub>

9.  Validei o evento **deleted** do ficheiro do utilizador **bacalhau**, confirmando a remoção do ficheiro monitorizado.

![](images/image69.png)
<sub>**Figura 49 —** Detalhe do evento “File deleted” para ficheiroBacalhau.txt.</sub>

10. Para validar a origem dos eventos diretamente no Windows, utilizei o **Event Viewer** em *Windows Logs → Security*, onde foram selecionados os eventos relevantes (associados a auditoria de acesso a objetos/ficheiros, como os IDs **4663** e **4659**). De seguida, estes eventos foram **isolados** e **exportados** através da opção **“Save Selected Events…”**, guardando um ficheiro l**og.evtx** com apenas os registos necessários para análise.

![](images/image70.png)
<sub>**Figura 50** — Event Viewer (Security): seleção de eventos e exportação via “Save Selected Events…”.</sub>

11. Após a exportação, foi confirmada a existência dos eventos nos **Saved Logs**, permitindo validar em detalhe o conteúdo do evento, nomeadamente o **Object Name** (caminho completo do ficheiro monitorizado), comprovando que os registos correspondem às ações realizadas nos ficheiros dentro de **C:\Users\<utilizador\>\Documents**.

![](images/image71.png)
<sub>**Figura 51** — Saved Logs: detalhe do evento com o caminho do ficheiro (Object Name) na pasta Documents do utilizador.</sub>

12. Por fim, foi utilizado **PowerShell** para analisar o ficheiro **.evtx** exportado, através do comando **Get-WinEvent**, permitindo visualizar o detalhe dos eventos e respetivas ações, incluindo permissões/operações como **WriteData (or AddFile)** (edição/escrita) e **DELETE** (eliminação), confirmando tecnicamente as operações executadas durante o teste.

**Comando:**

```bash
Get-WinEvent -Path "C:\Users\Formando\Desktop\logs.evtx" \| Format-List TimeCreated, Id, ProviderName, Message
```


![](images/image72.png)
<sub>**Figura 52** — PowerShell (Get-WinEvent): detalhe do evento com ação **DELETE** e **WriteData/AddFile** (ex.: ficheiroBacalhau.txt).</sub>

![](images/image73.png)  
<sub>**Figura 53** — PowerShell (Get-WinEvent): detalhe do evento com ação **DELETE** e **WriteData/AddFile** (ex.: ficheiroWin.txt).</sub>

**Resultados e conclusão Windows:**

Ficou comprovado que a criação, edição e eliminação de ficheiro geraram eventos para o agente Windows, que correspondem diretamente a eventos registados no **Event Viewer (Security)**. As ações de **criação, edição e eliminação** de ficheiros em **C:\Users\\user\>\Documents**, executadas para os utilizadores locais **formando** e **bacalhau**, produziram eventos auditáveis (ex.: **4663/4659**) e, em paralelo, alertas no **Wazuh**, validando o funcionamento correto da monitorização para múltiplos utilizadores locais.

# 5. Active Response com Virustotal

Nesta secção vou implementar e demonstrar **Active Response** no Wazuh, aplicado a cenários de **Threat Hunting** para deteção e resposta a **ficheiros maliciosos** (vírus, worms, malware em geral).

Ao contrário de uma abordagem apenas passiva (deteção e alerta), o **Active Response** permite ao Wazuh **agir automaticamente** quando uma ameaça é confirmada, executando ações no endpoint afetado (por exemplo, **eliminar um ficheiro malicioso**).

O cenário que vou implementar baseia-se na abordagem descrita na documentação oficial do Wazuh (<https://documentation.wazuh.com/current/proof-of-concept-guide/detect-remove-malware-virustotal.html>) e nos requisitos definidos no enunciado do projeto. Em termos práticos, o fluxo será o seguinte:

1.  Um ficheiro suspeito (ex.: **EICAR**, usado como ficheiro de teste de malware) é colocado numa pasta monitorizada pelo Wazuh.

2.  O **Wazuh Agent** deteta o ficheiro através do FIM (File Integrity Monitoring) já configurado na seção anterior.

3.  O **Wazuh Manager** extrai a **hash** do ficheiro detetado.

4.  Essa hash é enviada para o **VirusTotal**, para validação da reputação do ficheiro.

5.  Caso o VirusTotal confirme que o ficheiro é malicioso, é acionada uma **Active Response**.

6.  A resposta ativa consiste na **remoção automática do ficheiro** do sistema afetado.

7.  Todo o processo fica registado em **logs**, tanto no agente como no servidor, permitindo auditoria e validação do funcionamento.

Este mecanismo será demonstrado nos seguintes sistemas e diretórios (conforme o enunciado):

- **Rocky Linux**

> Diretório: /home/formando
>
> Ação: deteção de ficheiro EICAR → envio da hash ao VirusTotal → eliminação automática do ficheiro.

- **Debian**  
  Diretório: /home/formando/Downloads

> Ação idêntica à do Rocky, validando que a resposta ativa funciona igualmente neste endpoint.

- **Windows 10**

> Diretório: C:\Users\\username\>\Downloads **(vai ser necessário adicionar whodata para este novo caminho ao Grupo Windows)**
>
> Demonstração para **ambos os utilizadores locais** definidos anteriormente, comprovando que o comportamento é consistente independentemente do utilizador.

O objetivo desta secção é provar que o Wazuh não se limita a detetar ameaças, mas que consegue **correlacionar eventos, consultar serviços externos de reputação e executar respostas automáticas**, reduzindo o tempo de exposição a malware e aumentando a eficácia da defesa.

## 5.1. O que é o VirusTotal?

O **VirusTotal** é um serviço online que permite analisar ficheiros, hashes, URLs e endereços IP, comparando-os com dezenas de **motores antivírus** e bases de dados de reputação de múltiplos fornecedores de segurança.

Em vez de depender de um único antivírus, o VirusTotal agrega resultados de vários fabricantes, permitindo obter uma avaliação mais fiável sobre se um ficheiro é:

- **Malicioso**

- **Suspeito**

- **Limpo** (ou ainda desconhecido)

No contexto do Wazuh, o VirusTotal é utilizado através da sua **API**, permitindo que o Wazuh Manager:

- envie automaticamente a **hash** (ex.: SHA256) de um ficheiro detetado;

- receba a classificação do ficheiro (quantos motores o detetam como malware);

- tome decisões com base nesse resultado.

A integração entre **FIM + VirusTotal + Active Response** permite criar um cenário completo de **Threat Hunting automatizado**, onde:

- o sistema deteta uma alteração suspeita,

- valida a ameaça com uma fonte externa,

- e reage automaticamente, removendo o ficheiro malicioso e registando todas as ações em log.

Nas secções seguintes vou configurar esta integração, incluindo as regras, scripts de Active Response e parâmetros necessários para que o processo funcione de forma automática em Linux e Windows.

## 5.2 Configurações no Wazuh Server

### 5.2.1 Criação de Local Rules

Para suportar o fluxo de deteção e resposta associado ao VirusTotal, foram criadas **regras locais personalizadas** no Wazuh Manager. Estas regras permitem identificar, de forma clara, se a remoção do ficheiro malicioso foi realizada com sucesso ou se ocorreu algum erro durante a execução da resposta ativa.

**Passos:**

1.  Acedeu-se ao menu **Server management → Rules**.

![](images/image74.png)
<sub>**Figura 54** – Acesso ao menu *Rules* no Wazuh.</sub>

2.  Na listagem de regras, foi selecionada a opção **Manage rules files** para gerir os ficheiros de regras.

![](images/image75.png)
<sub>**Figura 55** – Opção *Manage rules files*.</sub>

3.  Foi localizado o ficheiro **local_rules.xml**, usado para regras personalizadas.

![](images/image76.png)
<sub>**Figura 56** – Pesquisa pelo ficheiro local_rules.xml e botão para edição.</sub>

4.  No editor do **local_rules.xml** foram adicionadas regras dedicadas ao contexto **virustotal**, distinguindo sucesso/erro na remoção.

**Nota operacional:** após gravar, foi executado **Reload** para aplicar as alterações às regras (sem necessidade de reiniciar manualmente via CLI quando a interface disponibiliza o reload).

![](images/image77.png)
<sub>**Figura 57** – Edição do *local_rules.xml* com regras personalizadas e opção *Reload*.</sub>

**Excerto das regras adicionadas (local_rules.xml):**

```xml
<group name="virustotal,">
  <rule id="100002" level="12">
    <if_sid>657</if_sid>
    <match>Successfully removed threat</match>
    <description>\$(parameters.program) removed threat located at \$(parameters.alert.data.virustotal.source.file)</description>
  </rule>
  <rule id="100003" level="12">
    <if_sid>657</if_sid>
    <match>Error removing threat</match>
    <description>Error removing threat located at \$(parameters.alert.data.virustotal.source.file)</description>
  </rule>
</group>
```


Estas duas regras estão no grupo **virustotal** e funcionam como “regras de detalhe” por cima da **regra 657** (`<if_sid>657</if_sid>`), ou seja, só disparam quando o Wazuh já identificou um evento de **Active Response** (tipicamente uma ação com command **add** ou **delete**).

- **Regra 100002 (level 12):** quando o log contém **Successfully removed threat**, considera que a ação de resposta foi bem sucedida e gera um alerta crítico a indicar qual o **programa/script** que executou a ação (\$(parameters.program)) e o **ficheiro** associado no contexto do VirusTotal (\$(parameters.alert.data.virustotal.source.file)).

- **Regra 100003 (level 12):** quando o log contém **Error removing threat**, assume falha na mitigação e gera um alerta crítico com o caminho do **ficheiro** (…virustotal.source.file) onde ocorreu o erro ao tentar remover a ameaça.

Em resumo: ambas elevam a severidade para **12** e distinguem **sucesso vs erro** na remoção de uma ameaça, registando o programa/script responsável e o ficheiro envolvido.

### 5.2.2 Edição do ficheiro de configuração ossec.conf

Em seguida foi configurada a integração com o VirusTotal e a **Active Response**, através do ficheiro de configuração do Manager:

5.  Foi editado o ficheiro /var/ossec/etc/ossec.conf, adicionando os comandos de resposta ativa para Linux e Windows e as respetivas secções \<active-response\>.

![](images/image78.png)
<sub>**Figura 58** – Configuração de comandos e *active-response* no ossec.conf.</sub>

**Excerto das Configurações:**

```xml
<command>
  <name>remove-threat</name>
  <executable>remove-threat.sh</executable>
  <timeout_allowed>no</timeout_allowed>
</command>
<command>
  <name>remove-threat-windows</name>
  <executable>remove-threat.exe</executable>
  <timeout_allowed>no</timeout_allowed>
</command>
<active-response>
  <disabled>no</disabled>
  <command>remove-threat</command>
  <location>local</location>
  <rules_id>87105</rules_id>
</active-response>
<active-response>
  <disabled>no</disabled>
  <command>remove-threat-windows</command>
  <location>local</location>
  <rules_id>87105</rules_id>
</active-response>
```


Estas configurações criam dois comandos de **Active Response**:

**remove-threat →** executa o script remove-threat.sh (Linux/macOS)

**remove-threat-windows →** executa o executável remove-threat.exe (Windows)

Depois, ativam duas ações de Active Response que ficam ligadas (disabled=no) e que executam o comando correspondente localmente no agente (location=local) sempre que disparar a regra 87105 (rules_id=87105).

Como nota, a regra 87105 gera um alerta crítico (level 12) quando, a partir da regra 87100, o campo virustotal.malicious é 1, indicando que o ficheiro \$(virustotal.source.file) foi detetado como malicioso por \$(virustotal.positives) que são os motores de busca do VirusTotal. Ou seja, a regra esta ligado à integração com o Virustotal que irei mostrar de seguida.

6.  Foi então configurada a **integração do VirusTotal**, incluindo a **API key(escondida por motivos de segurança)** e o grupo associado (syscheck), garantindo que os alertas são emitidos em formato apropriado para consumo/correlação. É necessário registo no site do Virustotal e aceder a parte do site que mostra a API key como mostra a imagem 59.

![](images/image79.png)
<sub>**Figura 59 –** Onde aceder no site do Virustotal para obter a API key.</sub>

![](images/image80.png)
<sub>**Figura 60** – Integração VirusTotal no ossec.conf com API key.</sub>

**Excerto (integração VirusTotal):**

```xml
<integration>
  <name>virustotal</name>
  <api_key>...</api_key>
  <group>syscheck</group>
  <alert_format>json</alert_format>
</integration>
```


7.  Por fim, foi reiniciado o serviço do Manager para garantir aplicação imediata das alterações feitas ao ossec.conf.

**Comando executado:**

```bash
sudo systemctl restart wazuh-manager
```


![](images/image81.png)
<sub>**Figura 61** – Reinício do serviço wazuh-manager.</sub>

**Resumo do workflow:**

1.  **Deteção de ficheiro (Syscheck/FIM)**

> Um ficheiro é criado/alterado e gera evento no grupo **syscheck (**que é o grupo típico do FIM/Syscheck).

2.  **Integração com o VirusTotal**

> O Wazuh envia/consulta o ficheiro no **VirusTotal** (via API key) e recebe o resultado em **JSON** (alert_format=json), permitindo correlação pelos campos virustotal.\*.
>
> Ou seja: **FIM gera um evento →** esse evento pertence ao grupo **syscheck** → a integração do VirusTotal é chamada para esse evento → o resultado volta com campos virustotal.\*.

3.  **Gatilho de alerta crítico (regra 87105)**

> Quando o resultado indica **malicioso** (virustotal.malicious = 1, vindo da 87100), a **regra 87105** dispara com **level 12**, registando o **ficheiro** e o número de **deteções** (virustotal.source.file e virustotal.positives).

4.  **Active Response automática (ossec.conf)**

> Ao disparar a **87105**, o Wazuh executa uma resposta ativa **local no agente** (location=local):

- Linux: remove-threat.sh (comando remove-threat)

- Windows: remove-threat.exe (comando remove-threat-windows)

5.  **Confirmação do resultado da mitigação (regras 100002/100003)**

> Depois da execução, os logs do Active Response são avaliados e:

- **100002** dispara se houver **sucesso** (“Successfully removed threat”)

- **100003** dispara se houver **falha** (“Error removing threat”)

> Ambas geram alertas **level 12** e indicam o **programa/script** e o **ficheiro** afetado.

**Importante realçar que:**

O FIM e os paths a monitorizar pelo Wazuh **já foram previamente configurados nas secções anteriores**, para os caminhos pedidos no enunciado para as máquinas Debian e Rocky. **Em relação ao Windows, é necessário adicionar o novo caminho pedido no enunciado**; irei mostrar esse passo mais à frente quando abordar o active response para o Windows.

**Assim, de seguida, passarei para as configurações necessárias em cada agente e os respectivos testes.**

## 5.3 Debian Active Response

Nesta secção é demonstrada a implementação e validação do mecanismo de **Active Response** no sistema Debian. O objetivo é comprovar que, após a deteção de um ficheiro malicioso (EICAR) na pasta /home/formando/Downloads, o Wazuh é capaz de correlacionar os eventos de **File Integrity Monitoring**, validar a ameaça através do **VirusTotal** e executar automaticamente a resposta ativa para remoção do ficheiro, garantindo simultaneamente o registo detalhado dos eventos no sistema local e no Wazuh.

### 5.3.1 Instalação do jq

Para permitir o correto processamento das respostas em formato JSON devolvidas pelo VirusTotal, foi necessária a instalação da ferramenta **jq** no sistema Debian.

Esta ferramenta é essencial, pois permite extrair campos específicos do JSON recebido pelo Wazuh, nomeadamente o caminho do ficheiro identificado como malicioso.

![](images/image82.png)
<sub>**Figura 62 –** Instalação do jq no Debian após atualização dos repositórios (apt update e apt install jq -y).</sub>

### 5.3.2 Criação do script para Active Response

Após a instalação do jq, foi criado o script responsável pela remoção automática do ficheiro identificado como malicioso em /var/ossec/active-response/bin/. O script encontra-se no ponto 4 neste link pronto a ser copiado:

<https://documentation.wazuh.com/current/proof-of-concept-guide/detect-remove-malware-virustotal.html#configuration-for-the-ubuntu-endpoint>

![](images/image83.png)
<sub>**Figura 63 –** Conteúdo do script /var/ossec/active-response/bin/remove-threat.sh</sub>

Após a criação do script, foram aplicadas permissões e ownership adequados e reiniciado o serviço do agente para aplicar as alterações, garantindo que este pode ser executado pelo serviço do Wazuh.

**Comandos**:

```bash
chmod 750 /var/ossec/active-response/bin/remove-threat.sh
chown root:wazuh /var/ossec/active-response/bin/remove-threat.sh
systemctl restart wazuh-agent
```


![](images/image84.png)
<sub>**Figura 64 –** Aplicação de permissões/owner ao remove-threat.sh e reinício do serviço wazuh-agent.</sub>

De seguida foi confirmada a existência do script e as permissões no diretório dos active-responses/bin.

![](images/image85.png)
<sub>**Figura 65 –** Validação com ls -al /var/ossec/active-response/bin confirmando o remove-threat.sh com permissões e owner definidos.</sub>

### 5.3.3 Testes para prova

*(prova no Wazuh + correlação com logs locais do Debian)*

Para simular um ficheiro malicioso foi descarregado o ficheiro de teste **EICAR** para a pasta monitorizada /home/formando/Downloads. Os eventos no Wazuh mostram que o ficheiro é criado e, posteriormente, removido, e os logs locais evidenciam e permitem correlacionar os eventos associados tendo sido criados à mesma hora, provando assim que o active response está a funcionar como pretendido.

**Passos**:

1.  Download do ficheiro Eicar.com

![](images/image86.png)
<sub>**Figura 66 –** Download do eicar.com para /home/formando/Downloads e validação inicial local via logs (criação e eliminação do ficheiro).</sub>

2.  No Wazuh (**Threat Hunting -\> Events**), selecionando o agente Debian é possível observar a sequência de eventos: alerta do VirusTotal a indicar deteção por múltiplos engines e o registo de execução do Active Response com remoção do ficheiro.

![](images/image87.png)
<sub>**Figura 67 –** Eventos no Wazuh a indicar: alerta VirusTotal (deteção) + execução do Active Response remove-threat.sh + evento “File deleted”.</sub>

3.  Ao abrir o detalhe do alerta do VirusTotal, confirma-se que o ficheiro foi classificado como malicioso e é apresentado o total de deteções e os metadados relevantes (hashes/permalink/origem).

![](images/image88.png)
<sub>**Figura 68 –** Detalhe do alerta VirusTotal no Wazuh com indicação de “malicious” e número de positivos, incluindo o caminho do ficheiro analisado.</sub>

4.  Também é possível validar no detalhe do evento que o **programa executado** foi o script de Active Response e que o evento ficou associado ao log de active responses.

![](images/image89.png)
<sub>**Figura 69 –** Detalhe do evento mostrando que active-response/bin/remove-threat.sh foi executado.</sub>

5.  Por fim, foi feita a correlação adicional no Debian com pesquisa direta por eventos do ficheiro, mostrando que a criação/uso e a remoção do eicar.com foram realizadas muito próximos da hora, minuto e segundo dos eventos mostrados no wazuh, reforçando assim a prova do que aconteceu.

```bash
sudo ausearch -f eicar.com
```


Procura nos logs do **auditd,** eventos relacionados ao ficheiro **eicar.com** (-f filtra por ficheiro).

![](images/image90.png)
<sub>**Figura 70 –** Correlação no Debian com ausearch -f eicar.com, evidenciando os eventos associados ao ficheiro e a sua remoção.</sub>

De seguida mostrarei o mesmo para o Rocky.

## 5.4 Rocky Active Response

Nesta secção é demonstrada a implementação e validação do mecanismo de **Active Response** no sistema **Rocky Linux (MR)**. O objetivo é comprovar que, após a deteção de um ficheiro malicioso (EICAR) no diretório **/home/formando**, o Wazuh é capaz de correlacionar os eventos de **File Integrity Monitoring**, validar a ameaça através do **VirusTotal** e executar automaticamente a resposta ativa para remoção do ficheiro, garantindo simultaneamente evidência no **Rocky** e no **Wazuh Dashboard**.

### 5.4.1 Instalação do jq e criação do script

Para permitir o processamento correto das respostas em formato **JSON** devolvidas pelo VirusTotal, é necessária a ferramenta **jq**.

**Nota:** na versão de Rocky instalada neste laboratório, o **jq já vem pré-instalado**, o que foi confirmado ao executar a instalação via dnf (não foi necessário instalar nada adicional).

De seguida, foi criado o script **remove-threat.sh** no diretório /var/ossec/active-response/bin/, responsável por remover automaticamente o ficheiro identificado como malicioso e registar o resultado em log. Por fim, foram aplicadas permissões e ownership adequados ao script, garantindo que pode ser executado pelo serviço do Wazuh.

O script encontra-se no ponto 4 neste link pronto a ser copiado:

<https://documentation.wazuh.com/current/proof-of-concept-guide/detect-remove-malware-virustotal.html#configuration-for-the-ubuntu-endpoint>

**Comandos (Rocky):**

```bash
sudo dnf install jq -y
sudo nano /var/ossec/active-response/bin/remove-threat.sh
sudo chmod 750 /var/ossec/active-response/bin/remove-threat.sh
sudo chown root:wazuh /var/ossec/active-response/bin/remove-threat.sh
```


![](images/image91.png)
<sub>**Figura 71 –** Validação do jq (já instalado) e aplicação de permissões e owner ao script /var/ossec/active-response/bin/remove-threat.sh.</sub>

![](images/image92.png)
<sub>**Figura 72 –** Rocky (MR): conteúdo do script /var/ossec/active-response/bin/remove-threat.sh.</sub>

### 5.4.2 Teste para prova

Para simular um ficheiro malicioso foi descarregado o ficheiro de teste **EICAR** para o diretório monitorizado **/home/formando** e pedido no enunciado. A prova foi feita de duas formas:

- **correlação local no Rocky** (eventos de criação e eliminação do ficheiro), e

- **validação no Wazuh** (alerta VirusTotal + execução do Active Response + evento “File deleted”).

**Passos:**

1.  **Download do ficheiro eicar.com** para o diretório monitorizado e correlação local com auditoria:

```bash
sudo curl -LO eicar.com https://secure.eicar.org/eicar.com
sudo ausearch -f eicar.com
```


O ausearch permite evidenciar os eventos do ficheiro com **timestamps** e as operações **CREATE** e **DELETE**, demonstrando localmente que o ficheiro foi criado e removido (chave wazuh_fim).

![](images/image93.png)
<sub>**Figura 73 –** Download do eicar.com para /home/formando e correlação local com ausearch -f eicar.com, evidenciando eventos de **CREATE** e **DELETE** (key wazuh_fim) e timestamps.</sub>

2.  **Validação no Wazuh (Threat Hunting → Events)**, filtrando o agente **MR**, observando a sequência de eventos:

    - alerta do **VirusTotal** (com deteção por múltiplos engines),

    - registo de execução do **Active Response** (remove-threat.sh) com remoção do ficheiro,

    - e evento “**File deleted**”.

![](images/image94.png)
<sub>**Figura 74 –** Eventos no Wazuh (MR) a indicar: alerta do VirusTotal + execução do Active Response remove-threat.sh + evento “File deleted”.</sub>

3.  Ao abrir o **detalhe do alerta do VirusTotal**, confirma-se que o ficheiro foi classificado como malicioso e é apresentado o total de deteções e metadados relevantes (incluindo o caminho do ficheiro analisado em /home/formando/eicar.com).

![](images/image95.png)
<sub>**Figura 75 –** Detalhe do alerta VirusTotal no Wazuh com indicação do ficheiro /home/formando/eicar.com e número de positivos (deteções).</sub>

4.  Por fim, ao abrir o **detalhe do evento de Active Response**, confirma-se que o programa executado foi o script active-response/bin/remove-threat.sh, comprovando a execução e o registo da ação no endpoint.

![](images/image96.png)
<sub>**Figura 76 –** Detalhe do evento de Active Response com data.parameters.program = active-response/bin/remove-threat.sh e referência ao log /var/ossec/logs/active-responses.log.</sub>

**Resultados e conclusão Rocky:**

Ficou comprovado que, no Rocky Linux, a criação do ficheiro EICAR no diretório monitorizado desencadeia a validação via VirusTotal e a execução automática do **Active Response**, removendo o ficheiro. A prova é suportada tanto pela correlação local (eventos CREATE/DELETE + timestamps) como pela sequência de eventos visível no Wazuh (VirusTotal + execução do script + “File deleted”+ timestamps).

## 5.5 Windows Active Response

Nesta secção é demonstrada a configuração e validação do **Active Response** no endpoint **Windows**, com o objetivo de remover automaticamente ficheiros maliciosos detetados via **VirusTotal** e comprová-lo através dos eventos de **FIM** e dos registos no **Wazuh Dashboard**.

De acordo com os requisitos do enunciado, foi necessário **alargar a monitorização do FIM no grupo Windows** (já configurada anteriormente) para incluir um novo diretório onde ocorre o cenário de teste (Downloads dos utilizadores). Para isso, foi adicionado o path C:\Users\\\Downloads\\ à configuração do grupo **Windows** no Wazuh.

![](images/image97.png)
<sub>**Figura 77 –** Wazuh (Endpoint Groups → Windows): adição do novo path monitorizado pelo FIM (C:\Users\\\Downloads\\ na configuração agent.conf do grupo Windows.</sub>

### 5.5.1 Instalação de Python e criação do script

Para executar a remoção automática do ficheiro no Windows através de **Active Response**, foi necessário preparar o endpoint com **Python** e compilar o script para um executável, garantindo compatibilidade com o mecanismo do agente.

1.  **Instalação do Python (Windows)**

> Foi descarregado e instalado o **Python 3.14.2 (64-bit)**, garantindo:

- ativação da opção **Add python.exe to PATH** (para permitir execução via terminal);

- instalação com permissões elevadas (admin), conforme necessário.

![](images/image98.png)
<sub>**Figura 78 –** Windows: instalação do Python com as opções Add python.exe to PATH e Use admin privileges when installing py.exe selecionadas.</sub>

![](images/image99.png)
<sub>**Figura 79 –** Windows: opções avançadas com **Install Python 3.14 for all users** selecionado (instalação para todos os utilizadores).</sub>

2.  **Instalação do PyInstaller**

> De forma a converter o script Python para um binário executável (.exe), foi instalado o **PyInstaller** via pip.

**Comando:**

```bash
pip install pyinstaller
```


![](images/image100.png)
<sub>**Figura 80 –** Windows PowerShell: instalação do **PyInstaller** via pip, concluída com sucesso.</sub>

3.  **Criação do script “remove-threat.py” (baseado na documentação oficial do Wazuh)**  
    O script foi obtido a partir do guia oficial do Wazuh (Proof of Concept) e copiado para o endpoint Windows para posterior compilação.

**Referência (documentação utilizada):**

<https://documentation.wazuh.com/current/proof-of-concept-guide/detect-remove-malware-virustotal.html#configuration-for-the-windows-endpoint>

![](images/image101.png)
<sub>**Figura 81 –** Windows: criação/edição do script remove-threat.py (com definição do caminho do log em C:\Program Files (x86)\ossec-agent\active-response\active-responses.log).</sub>

4.  **Compilação do script para executável e integração no Wazuh Agent**  
    O script foi compilado com o PyInstaller para gerar o executável **remove-threat.exe** e, de seguida, foi copiado para a pasta do Wazuh Agent destinada a **Active Response**. Por fim, foi reiniciado o serviço do agente para aplicar as alterações.

**Comandos (PowerShell):**

pyinstaller -F .\remove-threat.py

Copy-Item ".\dist\remove-threat.exe" "C:\Program Files (x86)\ossec-agent\active-response\bin\\

Get-Item "C:\Program Files (x86)\ossec-agent\active-response\bin\remove-threat.exe"

Restart-Service -Name Wazuh

![](images/image102.png)
<sub>**Figura 82 –** Windows PowerShell: compilação do script com pyinstaller -F, gerando o executável.</sub>

![](images/image103.png)
<sub>**Figura 83 –** Validação do executável em dist, cópia para ...\active-response\bin\\ e reinício do serviço **Wazuh**.</sub>

### 5.5.2 Testes para Prova

Para validar o funcionamento em ambiente Windows, foi realizado um teste controlado com o ficheiro **EICAR**, simulando downloads feito por dois utilizadores.

**Nota (para teste):** foi necessário desativar temporariamente a opção **Real-time protection** do Microsoft Defender, para permitir que o ficheiro EICAR seja descarregado para o diretório monitorizado, sem ser removido imediatamente pelo antivírus antes de o Wazuh processar os eventos.

![](images/image104.png)
<sub>**Figura 84 –** Windows Security: desativação temporária do **Real-time protection** no Microsoft Defender.</sub>

**Simulação de downloads por dois utilizadores locais:**

O teste foi executado de modo a simular o download do EICAR por **dois utilizadores locais diferentes** (ex.: formando e bacalhau), gravando o ficheiro no diretório **Downloads** (monitorizado pelo FIM).

**Comandos (PowerShell):**

```bash
Invoke-WebRequest -Uri https://secure.eicar.org/eicar.com.txt -OutFile
```


C:\Users\formando\Downloads\eicar.txt

```bash
Invoke-WebRequest -Uri https://secure.eicar.org/eicar.com.txt -OutFile
```


C:\Users\bacalhau\Downloads\eicar.txt

![](images/image105.png)
<sub>**Figura 85 –** Download do EICAR para C:\Users\formando\Downloads\\ e C:\Users\bacalhau\Downloads\\</sub>

**Validação no Wazuh e local**

No Wazuh, foi possível observar a sequência esperada:

- Evento de **“File added to the system”** (criação/entrada do ficheiro no diretório monitorizado);

- Execução do **Active Response** com o executável remove-threat.exe (remoção do ficheiro);

- Evento de **“File deleted”** (confirmação de eliminação).

O Wazuh registou a remoção automática do ficheiro para ambos os caminhos (um para cada diretório do utilizador), comprovando o funcionamento do Active Response no endpoint Windows.

![](images/image106.png)
<sub>**Figura 86 –** Eventos do agente Windows a evidenciar active response bem-sucedido, bem como os eventos de **File added** e **File deleted**.</sub>

Para reforçar a evidência, foi aberto o **Document Details** dos eventos de Active Response no Wazuh. Desta forma, fica comprovado qual o executável invocado e qual o caminho do ficheiro removido, para cada utilizador local.

No evento relativo ao utilizador **formando**, é possível observar:

- data.parameters.program = active-response/bin/remove-threat.exe

- rule.description com a indicação explícita da remoção do ficheiro em c:\users\formando\downloads\eicar.txt

![](images/image107.png)
<sub>**Figura 87 –** Confirmação do programa executado active-response/bin/remove-threat.exe e descrição da remoção em c:\users\formando\downloads\eicar.txt.</sub>

No evento relativo ao utilizador **bacalhau**, é possível observar:

- data.parameters.program = active-response/bin/remove-threat.exe

- rule.description com a indicação explícita da remoção do ficheiro em c:\users\bacalhau\downloads\eicar.txt

![](images/image108.png)
<sub>**Figura 88 –** Confirmação do programa executado active-response/bin/remove-threat.exe e descrição da remoção em c:\users\bacalhau\downloads\eicar.txt.</sub>

Além da evidência no Wazuh, foi também validado localmente no endpoint Windows através do **Event Viewer / Security log** (Microsoft-Windows-Security-Auditing). O objetivo foi confirmar, ao nível do sistema operativo, que:

- o ficheiro foi **criado/escrito** via **PowerShell** (ação do utilizador durante o download), e

- o ficheiro foi **apagado** pelo executável do Active Response (remove-threat.exe).

Foi utilizado o PowerShell para filtrar eventos associados ao ficheiro eicar.txt (IDs de auditoria relevantes, como por exemplo **4663**), permitindo visualizar diretamente os detalhes do objeto (caminho do ficheiro) e o processo responsável pela ação.

Exemplo de comando utilizado:

```bash
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4663,4660,4659} \| Where-Object {\$\_.Message -match 'eicar.txt'} \| Select-Object TimeCreated, Id, ProviderName, Message \| Format-List
```


No caso do utilizador **bacalhau**, o log evidencia:

- remove-threat.exe com **Accesses: DELETE** sobre

> C:\Users\bacalhau\Downloads\eicar.txt;

- E powershell.exe associado ao evento de escrita/criação do ficheiro.

No caso do utilizador **formando**, o mesmo comportamento foi confirmado:

- Processo ...\active-response\bin\remove-threat.exe com **Accesses: DELETE** sobre C:\Users\Formando\Downloads\eicar.txt;

- Separadamente, o processo ...\WindowsPowerShell...\powershell.exe associado à escrita/criação do ficheiro durante o download.

![](images/image109.png)
<sub>**Figura 89 –** Evidência local de eliminação do eicar.txt em C:\Users\Formando\Downloads\\ pelo processo remove-threat.exe e registo do powershell.exe associado ao download/criação.</sub>

![](images/image110.png)
<sub>**Figura 90 –** Evidência local da eliminação do eicar.txt em C:\Users\bacalhau\Downloads\\ pelo processo remove-threat.exe e registo do powershell.exe associado ao download/criação.</sub>

**Resultados e nova conclusão Windows**

Com base nos testes realizados, ficou comprovado que o endpoint Windows executa corretamente o **Active Response** para remoção automática de ameaças. A evidência é suportada por duas camadas de validação: (1) no **Wazuh Dashboard**, onde os eventos mostram a execução do active-response/bin/remove-threat.exe e a remoção explícita dos ficheiros eicar.txt nos diretórios de Downloads de **dois utilizadores locais diferentes**; e (2) localmente no **Windows Security Auditing**, onde os logs confirmam que o ficheiro foi inicialmente criado via powershell.exe (download) e posteriormente eliminado pelo processo remove-threat.exe com ação **DELETE** sobre o objeto monitorizado. Desta forma, fica demonstrada a eficácia do fluxo FIM → VirusTotal → Active Response no endpoint Windows, cumprindo os requisitos do enunciado.

# 6. Active Response com Suricata

Nesta secção vou implementar **deteção com Suricata** e **resposta ativa (Active Response)** no Wazuh, desta vez focada em **ataques de rede e web** (ex.: *port scans* com Nmap, ataques DoS a serviços HTTP e *scans* intensivos com OWASP ZAP). Tal como na secção anterior (Active Response com VirusTotal), o objetivo não é apenas gerar alertas, mas sim **automatizar a mitigação**, bloqueando temporariamente o IP atacante através do **firewalld-drop** nos endpoints Linux.

**No meu cenário, o workflow base será:**

1.  O atacante (Kali/Parrot) executa um scan/ataque contra o Rocky ou Debian.

2.  O **Suricata** deteta o padrão (port scan / DoS / scan intensivo web) e gera alertas.

3.  O **Wazuh Agent** recolhe esses alertas (logs do Suricata) e envia-os para o **Wazuh Manager**.

4.  O Wazuh correlaciona os eventos através de regras e, quando a condição é cumprida, dispara **Active Response**.

5.  O Active Response executa o **firewalld-drop** no endpoint alvo, bloqueando o IP do atacante durante o período definido no enunciado (10 min, 15 min, 30 min, 40 min, 1 h, 2 h).

**Ao longo da secção 6 vou documentar:**

- Instalação e configuração do Suricata em **Rocky** e **Debian e integração no Wazuh Server**;

- Criação/ajuste de regras no Wazuh para identificar os cenários pedidos;

- Execução dos testes (Nmap / DoS / ZAP) e validação dos alertas no Wazuh;

- Prova do bloqueio efetivo via firewall (com temporizadores diferentes por cenário).

## 6.1 O que é o Suricata

O **Suricata** é um motor **IDS/IPS/NSM** (Intrusion Detection System / Intrusion Prevention System / Network Security Monitoring) open-source, usado para **inspeção de tráfego de rede** e deteção de atividades maliciosas ou suspeitas. Na prática, o Suricata analisa pacotes em tempo real e aplica **regras de deteção** (signatures) para identificar eventos como:

- *Port scanning* (ex.: Nmap)

- Tentativas de exploração e padrões típicos de ataque

- Anomalias e tráfego malicioso

- Ataques DoS e comportamentos de alta frequência

- Atividade suspeita em protocolos (HTTP, DNS, TLS, etc.)

No contexto deste projeto, o Suricata vai funcionar como “sensor” nos endpoints **Rocky** e **Debian**: quando detetar um padrão de scan/ataque, vai gerar alertas que serão enviados ao Wazuh. Depois, o Wazuh vai usar esses alertas como gatilho para executar **Active Response** (firewalld-drop), bloqueando automaticamente o IP do Kali/Parrot pelo tempo exigido no enunciado.

## 6.2 Instalação e Configuração Suricata

Nesta subsecção é iniciada a implementação do **Suricata** no laboratório, preparando o Wazuh para receber e correlacionar os alertas gerados pelos sensores nos endpoints **Linux** (Rocky e Debian) onde será instalado o Suricata.

### 6.2.1 Integração no Grupo de Agentes Linux

Antes de avançar para a instalação e configuração do Suricata em cada sistema, é necessário garantir que o **Wazuh Agent** está preparado para recolher os logs do Suricata (formato JSON) e enviá-los para o **Wazuh Manager**.

Para integrar o Suricata no ecossistema Wazuh, foi adicionada uma configuração no **grupo Linux** (via agent.conf) para que todos os endpoints Linux recolham automaticamente o ficheiro de eventos do Suricata **eve.json**.

Documentação: <https://documentation.wazuh.com/current/proof-of-concept-guide/integrate-network-ids-suricata.html>

**Nesta configuração foi definido:**

- log_format como **json** (uma vez que o Suricata escreve eventos estruturados em json);

- location como **/var/log/suricata/eve.json**, que é o caminho padrão onde o Suricata regista alertas e eventos.

**Configuração aplicada no grupo Linux (Wazuh → Endpoint Groups → Linux):**

```xml
<agent_config OS="Linux">
  <localfile>
    <log_format>json</log_format>
    <location>/var/log/suricata/eve.json</location>
  </localfile>
</agent_config>
```


![](images/image111.png)
<sub>**Figura 91 –** Integração do Suricata através da propagação da configuração para os endpoints no grupo Linux.</sub>

### 6.2.2 Instalação e Configuração Suricata no Debian

Nesta subsecção foi realizada a instalação e configuração do **Suricata** no endpoint **Debian**, garantindo que o serviço fica a inspecionar o tráfego na interface correta e a gerar alertas que serão posteriormente recolhidos pelo **Wazuh Agent** (via eve.json, conforme definido no grupo Linux).  
Documentação: <https://docs.suricata.io/en/suricata-8.0.2/install/debian.html>

#### Instalação do Suricata (Debian)

Foi efetuada a atualização do sistema e a instalação do pacote **suricata** através do repositório.

**Comando:**

```bash
sudo apt update && sudo apt upgrade -y && sudo apt install suricata -y
```


![](images/image112.png)
<sub>**Figura 92 –** Atualização do sistema e instalação do Suricata com apt (sudo apt update && sudo apt upgrade -y && sudo apt install suricata -y).</sub>

#### Atualização de regras (suricata-update)

Após a instalação, foi executado o suricata-update para descarregar e aplicar regras adicionais (*Emerging Threats*), garantindo um conjunto de assinaturas atualizado para deteção.

**Comando:**

```bash
sudo suricata-update
```


Tomei nota do caminho onde são guardadas as rules, para confirmar depois no ficheiro de configuração **suricata.yaml.**

![](images/image113.png)
<sub>**Figura 93 –** Execução do suricata-update com download de regras (Emerging Threats) e escrita do ficheiro suricata.rules.</sub>

#### Identificação da interface de rede e edição do ficheiro de configuração

Antes de iniciar a captura, foi verificada a interface de rede que recebe tráfego do laboratório (rede 172.23.110.0/29). No Debian, a interface utilizada é a **ens37**, com o IP **172.23.110.2**. Em seguida foi aberto o ficheiro de configuração principal do Suricata.

**Comandos:**

ip a

```bash
sudo nano /etc/suricata/suricata.yaml
```


![](images/image114.png)
<sub>**Figura 94 –** Identificação da interface ens37 (IP 172.23.110.2) e acesso ao ficheiro /etc/suricata/suricata.yaml.</sub>

**Ajuste das variáveis HOME_NET e EXTERNAL_NET**

Para aumentar a precisão, foi definido o **HOME_NET** como o IP do endpoint Debian (172.23.110.2) e mantido o **EXTERNAL_NET** como any, permitindo que o Suricata trate qualquer origem externa como potencial fonte de tráfego a analisar.

**Configuração (excerto):**

- *HOME_NET: "\[172.23.110.2\]"*

- *EXTERNAL_NET: "any"*

![](images/image115.png)
<sub>**Figura 95 –** Debian (suricata.yaml): configuração de HOME_NET com o IP do Debian (172.23.110.2) e EXTERNAL_NET como any.</sub>

**Configuração do caminho e ficheiro de regras**

Foi confirmada a utilização do caminho padrão de regras do ficheiro **suricata.rules**, que foi o ficheiro gerado/atualizado pelo **suricata-update**.

**Configuração (excerto):**

> *default-rule-path: /var/lib/suricata/rules*
>
> *rule-files:*
>
> *suricata.rules*

![](images/image116.png)
<sub>**Figura 96 –** Debian (suricata.yaml): definição do default-rule-path e do ficheiro de regras suricata.rules.</sub>

**Configuração da captura de tráfego (af-packet)**

Para garantir que o Suricata analise o tráfego na interface correta, foi definido no bloco **af-packet** que a interface de captura é a **ens37**.

**Configuração (excerto):**

> *af-packet:*
>
> *- interface: ens37*

![](images/image117.png)
<sub>**Figura 97 –** Debian (suricata.yaml): seleção da interface de captura ens37 no bloco af-packet.</sub>

**Reinício e validação do serviço**

Após as alterações, o serviço foi reiniciado e validado com systemctl, confirmando que o Suricata ficou **ativo (running)**.

**Comandos:**

```bash
sudo systemctl restart suricata
sudo systemctl status suricata
```


![](images/image118.png)
<sub>**Figura 98 –** Debian: reinício do serviço e validação do estado do suricata.service como **active (running)**.</sub>

#### Teste rápido de funcionamento

Para comprovar que a configuração básica do Suricata funciona, foi realizado um **ping** a partir do Kali para o Debian (172.23.110.2). De seguida, foi confirmada a geração de alertas no fast.log, que é o ficheiro onde são guardados os logs de alertas que disparam no Suricata. É possível verificar que surgem eventos do tipo \**GPL ICMP PING NIX*.

**Comandos:**

(Kali) ping 172.23.110.2

(Debian) tail -3 /var/log/suricata/fast.log

![](images/image119.png)
<sub>**Figura 99 –** Kali: teste de conectividade com ping para o Debian (172.23.110.2).</sub>

![](images/image120.png)
<sub>**Figura 100 –** Debian: validação local no fast.log com alertas gerados para ICMP</sub>

**Validação no Wazuh (Threat Hunting)**

Por fim, foi confirmada a integração com o Wazuh, observando os eventos do agente Debian no **Threat Hunting**, já decodificados como alerta Suricata (Suricata: Alert - GPL ICMP PING \*NIX) com **rule.id 86601**.

![](images/image121.png)
<sub>**Figura 101 –** Wazuh (Threat Hunting): eventos Suricata recebidos do agente Debian (rule.id **86601**) confirmando a ingestão e descodificação dos alertas vindos do Suricata.</sub>

Assim ficou corroborado que o Suricata está a capturar tráfego, a acionar alertas e a enviar informação para o Wazuh que, por sua vez, ingere, descodifica e mostra esses alertas de forma centralizada no dashboard.

### 6.2.3 Instalação e Configuração Suricata no Rocky

Nesta subsecção foi realizada a instalação e configuração do **Suricata** no endpoint **Rocky Linux**, recorrendo ao repositório EPEL e ao repositório COPR (OISF) para obter a versão mais recente disponível. Tal como no Debian, o objetivo foi deixar o Suricata operacional (serviço ativo), com regras atualizadas e a capturar tráfego na interface correta, garantindo geração de alertas localmente e ingestão posterior no **Wazuh**.

Documentação:<https://docs.suricata.io/en/suricata-8.0.2/install/rpm.html>

Tutorial configuração: <https://cloudspinx.com/install-suricata-on-rocky-linux-8almalinux-8/>

#### Instalação do Suricata

**Atualização do sistema e ativação de repositórios (EPEL)**

O processo iniciou-se com a atualização do sistema e instalação do **EPEL** (Extra Packages for Enterprise Linux), necessário para disponibilizar dependências e ferramentas adicionais.

**Comandos:**

```bash
sudo dnf update
sudo dnf install epel-release dnf-plugins-core
```


![](images/image122.png)
<sub>**Figura 102 –** Rocky via ssh: atualização do sistema com dnf update e instalação do epel-release e dnf-plugins-core.</sub>

Após instalação do EPEL foi executado novamente dnf update para garantir a atualização dos repositórios.

![](images/image123.png)
<sub>**Figura 103 –** Rocky via ssh: execução de sudo dnf update após instalação do EPEL.</sub>

**Instalação do Suricata via COPR (OISF)**

Para instalar o Suricata, foi ativado o repositório **COPR** da OISF (suricata-8.0), e de seguida instalado o pacote.

**Comandos:**

```bash
sudo dnf copr enable @oisf/suricata-8.0
sudo dnf install suricata
```


![](images/image124.png)
<sub>**Figura 104 –** Rocky via ssh: ativação do repositório COPR @oisf/suricata-8.0 e instalação do Suricata (dnf install suricata).</sub>

**Validação da versão e ativação do serviço**

Após a instalação, foi confirmada a versão do Suricata e foi verificado o estado do serviço. Como o serviço estava inicialmente **disabled/inactive**, foi ativado para iniciar automaticamente no boot e depois com start, arrancado manualmente.

**Comandos:**

```bash
suricata -V
sudo systemctl status suricata
sudo systemctl enable suricata
sudo systemctl start suricata
```


![](images/image125.png)
<sub>**Figura 105 –** Rocky via ssh: validação da versão (suricata -V) e gestão do serviço (systemctl status/enable/start suricata).</sub>

#### Atualização de regras (suricata-update)

De seguida, à semelhança com o que foi feito no Debian, foi executado o suricata-update para descarregar e aplicar regras adicionais (Emerging Threats), assegurando que o motor IDS trabalha com assinaturas atualizadas.

Comando:

```bash
sudo suricata-update
```


![](images/image126.png)
<sub>**Figura 106 –** Rocky via ssh: execução do suricata-update e escrita das regras (suricata.rules/classification) após download.</sub>

#### Identificação da interface e configuração

Antes de iniciar a configuração, foi identificada a interface de rede usada no laboratório. No Rocky, o tráfego relevante encontra-se na interface **ens192**, com IP **172.23.110.3/29**. Foi depois editado o ficheiro de configuração do Suricata e o ficheiro de opções do serviço, para garantir que o daemon arranca com a interface e configurações corretas.

**Comandos (verificação edição, e validação do serviço):**

ip a

```bash
sudo nano /etc/sysconfig/suricata
sudo nano /etc/suricata/suricata.yaml
sudo systemctl restart suricata
sudo systemctl status suricata
```


![](images/image127.png)
<sub>**Figura 107 –** Rocky via ssh: identificação da interface ens192 e validação do serviço após alterações (restart + status).</sub>

**Ajuste das opções do daemon (interface)**

No ficheiro /etc/sysconfig/suricata foi definido o arranque do Suricata com captura na interface **ens192**, garantindo que o serviço utiliza o NIC correto ao iniciar.

**Configuração (excerto):**

> *OPTIONS="-i ens192 --user suricata"*

![](images/image128.png)
<sub>**Figura 108 –** Rocky via ssh (/etc/sysconfig/suricata): definição de OPTIONS="-i ens192 --user suricata" para captura na interface correta.</sub>

**Ajuste das variáveis HOME_NET e EXTERNAL_NET**

Tal como no Debian, foram ajustadas as variáveis para contextualizar o tráfego do ambiente. No Rocky foi definido **HOME_NET** com o IP do endpoint (172.23.110.3) e **EXTERNAL_NET** como any.

**Configuração (excerto):**

> *HOME_NET: "\[172.23.110.3\]"*
>
> *EXTERNAL_NET: "any"*

![](images/image129.png)
<sub>**Figura 109 –** Rocky via ssh (suricata.yaml): configuração de HOME_NET para 172.23.110.3 e EXTERNAL_NET como any.</sub>

**Configuração da captura (af-packet)**

Foi definida a interface **ens192** no bloco af-packet, assegurando captura contínua pelo motor Suricata na interface correcta.

**Configuração (excerto):**

> *af-packet:*
>
> *- interface: ens192*

![](images/image130.png)
<sub>**Figura 110 –** Rocky via ssh (suricata.yaml): seleção da interface ens192 no bloco af-packet.</sub>

#### Teste de funcionamento e validação local (fast.log)

Tal como feito no Debian para validar rapidamente a geração de alertas, foi efetuado um teste simples de conectividade (ICMP) a partir do Kali e confirmada a existência de eventos no fast.log, surgindo alertas do tipo \**GPL ICMP PING NIX*.

**Comandos:**

```bash
sudo tail -3 /var/log/suricata/fast.log
```


![](images/image131.png)
<sub>**Figura 111 –** Rocky via ssh: validação local no fast.log com alertas ICMP (*GPL ICMP PING \*NIX*) após tráfego de teste.</sub>

**Validação no Wazuh (Threat Hunting)**

Após confirmada a geração local de alertas, o passo seguinte foi validar no **Wazuh** que o agente Rocky enviou estes alertas e que os eventos estão a ser descodificados corretamente no **Threat Hunting**, de forma semelhante ao verificado no Debian.

![](images/image132.png)
<sub>**Figura 112 –** Wazuh (Threat Hunting): eventos Suricata recebidos do agente Rocky confirmando ingestão e descodificação dos alertas.</sub>

**Conclusão (Instalação e Configuração do Suricata)**

Nesta secção foi possível instalar e configurar com sucesso o **Suricata** nos endpoints **Debian** e **Rocky**, garantindo que o serviço fica ativo e monitoriza a interface de rede correta. Por fim, a configuração foi validada através de testes práticos (ICMP), confirmando a geração de alertas localmente (*fast.log*) e a sua posterior visualização no **Wazuh**, ficando assim o ambiente preparado para avançar para a fase de **Active Response** com bloqueio automático de IPs.

## 6.3 Preparação para os cenários propostos

Antes de executar os cenários do enunciado (Nmap, DoS e ZAP com bloqueios temporizados), foi necessário preparar o ambiente de forma a garantir:

- **Uniformidade** na firewall para Debian e Rocky;

- **Evidência (prova)** local dos bloqueios executados (via auditd);

- **Alvos HTTP/VirtualHosts** prontos para serem atacados/monitorizados;

- **Capacidade do Wazuh** interpretar corretamente os eventos do Suricata e acionar **active response** (firewalld-drop) quando aplicável.

### 6.3.1 Preparação dos Agentes

#### Instalação do firewalld no Debian (uniformização do cenário)

Como o **Rocky** já utiliza *firewalld* por defeito, foi instalada a mesma firewall no **Debian (que no meu caso vinha sem firewall)**, de forma a uniformizar a estratégia de bloqueio de IPs nos dois servidores.

**Comando utilizado:**

```bash
sudo apt -y install firewalld
```


![](images/image133.png)
<sub>**Figura 113 –** Debian: instalação do firewalld.</sub>

Após a instalação, o serviço foi activado e configurado para permitir, de forma explícita, os serviços necessários ao laboratório (SSH e HTTP).

**Comandos utilizados:**

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --state
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```


![](images/image134.png)
<sub>**Figura 114 –** Debian: activação do firewalld e permissão de serviços (SSH/HTTP).</sub>

O comando: **sudo firewall-cmd --permanent --add-service=http && sudo firewall-cmd --reload**

Foi também executado no Rocky para permitir o serviço http.

![](images/image135.png)
<sub>**Figura 115 –** Rocky via ssh: Permissão de serviço HTTP no firewalld.</sub>

**Regra de audit para criar “prova” dos bloqueios (firewall-cmd)**

Para conseguir evidência local (logs) de que os bloqueios foram realmente executados pelos scripts de Active Response, foi criada uma regra de auditoria **temporária** (auditd) para monitorizar a execução do binário firewall-cmd.

**Comandos utilizados:**

```bash
sudo auditctl -w /usr/bin/firewall-cmd -p x -k wazuh-firewalld
sudo auditctl -l
```


.

**-w /usr/bin/firewall-cmd**: cria uma “watch rule” para **vigiar** esse ficheiro/binário (o firewall-cmd do firewalld).

**-p x**: define a permissão/evento a monitorizar: **x = execução** (isto dispara quando alguém executa o firewall-cmd).

**-k wazuh-firewalld**: adiciona uma **chave/etiqueta** (“key”) ao evento, para filtrar/pesquisar facilmente nos logs (por exemplo no Wazuh), usando essa tag.

**auditctl -l** lista as **regras ativas** atualmente carregadas no auditd.

![](images/image136.png)
<sub>**Figura 116 –** Debian: criação e validação da regra auditd para firewall-cmd.</sub>

![](images/image137.png)
<sub>**Figura 117 –** Rocky via ssh: criação e validação da regra auditd para firewall-cmd.</sub>

**Nota:** A regra para FIM wazuh_fim que mostra nas imagens foi adicionada automaticamente pelo wazuh a quando da configuração do FIM numa das secções anteriores, não foi necessário nenhuma adição da minha parte.

#### Criação dos sites conforme o enunciado

Para suportar os cenários de DoS e ZAP, foram criados dois VirtualHosts (um em cada servidor), servindo como alvos HTTP:

- **Rocky:** http://www.marcio.local (conteúdo: nome completo)

- **Debian:** http://www.rodrigues.local (conteúdo: Nome + Apelido + nº aluno)

No **Debian**, o VirtualHost foi criado em:

- /etc/apache2/sites-available/rodrigues.local.conf

![](images/image138.png)
<sub>**Figura 118 –** Debian (Apache2): VirtualHost **www.rodrigues.local** configurado.</sub>

No **Rocky**, o VirtualHost foi criado em:

- /etc/httpd/conf.d/marcio.local.conf

![](images/image139.png)
<sub>**Figura 119 –** Rocky (httpd): VirtualHost [**www.marcio.local**](http://www.marcio.local) configurado.</sub>

Com os VirtualHosts definidos, foi realizada validação a partir do **Kali**, confirmando que ambos os sites estavam acessíveis e a servir o conteúdo esperado.

![](images/image140.png)
<sub>**Figura 120 –** Kali via terminal: validação de conteúdo dos sites (curl) em Debian e Rocky.</sub>

**Foram só mostrados os virtualhosts e o conteúdo dos sites como validação, e tal como pedido pelo enunciado a criação dos sites foi omitida.**

### 6.3.2 Preparação do servidor Wazuh

**Necessidade de decoder para estes cenários:**

Para que o Wazuh consiga executar Active Response com bloqueio automático, é fundamental que o evento recebido do Suricata contenha (e o Wazuh consiga **extrair**) um campo com o **IP de origem** (ex.: src_ip).

Sem esta extração, o Wazuh até pode visualizar o alerta, mas não consegue “saber” que IP deve ser bloqueado.

Neste laboratório, foi utilizado como base um decoder publicado pela Wazuh, especificamente orientado à resposta a ataques de rede com Suricata e Wazuh (fonte em bloco de citação técnica):

<https://wazuh.com/blog/responding-to-network-attacks-with-suricata-and-wazuh-xdr/>

Foi feita a preparação no **Wazuh-manager** através do ficheiro:

**/var/ossec/etc/decoders/local_decoder.xml**

O objectivo é garantir parsing correcto de logs JSON e a extração de campos essenciais (nomeadamente IPs), permitindo mais tarde aplicar regras e acções automáticas.

![](images/image141.png)
<sub>**Figura 121 –** Wazuh-manager: edição do ficheiro local_decoder.xml para suportar parsing de eventos relevantes.</sub>

**Integração com firewalld-drop (Active Response)**

Para que o Wazuh consiga aplicar bloqueios em hosts que usam *firewalld* (Debian e Rocky), foi preparada a configuração do comando **firewalld-drop** no ficheiro **/var/ossec/etc/ossec.conf.  
**Por defeito, os agentes já contêm este script (firewalld-drop) na sua diretoria de active response.

Isto permite que, nas secções seguintes, quando o bloco active response propriamente dito for adicionado, as regras do Wazuh possam acionar automaticamente o script apropriado para bloquear o IP atacante na firewall do agente

![](images/image142.png)
<sub>**Figura 122 –** Wazuh-manager (ossec.conf): activação/adição do comando firewalld-drop para Active Response.</sub>

Após as alterações, foi reiniciado o serviço do manager para aplicar a configuração:

```bash
sudo systemctl restart wazuh-manager
```


![](images/image143.png)
<sub>**Figura 123 –** Wazuh-manager: reinício do serviço após alterações (ossec.conf).</sub>

## 6.4 Active response ao Nmap

Nesta secção foi implementado um mecanismo de **deteção + resposta automática (active response)** para lidar com scans de portas executados a partir do Kali, conforme o enunciado: **bloquear 10 minutos o ip de origem quando o scan é ao Rocky** e **15 minutos quando o scan é ao Debian**. A deteção é suportada pelos alertas (Suricata/ET SCAN), a correlação é feita no **Wazuh**, e o bloqueio é aplicado via **firewalld** através do script **firewalld-drop**.

### 6.4.1 O que é o Nmap

O **Nmap (Network Mapper)** é uma ferramenta usada para discovery e auditoria de segurança, frequentemente utilizada para:

- deteção de hosts ativos,

- enumeração de portas/serviços,

- identificação de versões,

- execução de scripts (NSE – Nmap Scripting Engine), frequentemente associados a comportamento suspeito quando usado de forma agressiva contra um servidor.

No contexto deste trabalho, o Nmap é utilizado como ferramenta de ataque/validação para disparar eventos no Suricata e permitir a resposta automática via Wazuh.

Num contexto defensivo, este comportamento é frequentemente classificado como **reconhecimento** e deve ser monitorizado, pois pode representar a fase inicial de um ataque.

### 6.4.2 Configuração do cenário de testes

#### Redução de “ruído” no Suricata (thresholds).

Para evitar excesso de alertas repetidos no Wazuh durante a execução de scans, foram adicionados **thresholds** no Suricata tanto no Debian como no Rocky para limitar a geração de alertas associados ao script Nmap (para limitar 1 alerta por 60s por IP de origem).

**Para efeitos de prova, e visto que a configuração é a mesma tanto para o Debian como para o Rocky, apenas mostro nas imagens 124 e 125 a configuração no Debian. Exactamente o mesmo foi realizado no Rocky.**

O ficheiro threshold está localizado em **/etc/suricata/threshold.config.**

![](images/image144.png)
<sub>**Figura 124 –** Debian: Configuração de thresholds no Suricata para reduzir alertas repetitivos do Nmap Scripting Engine (1 alerta por 60s por IP de origem).</sub>

*threshold gen_id 1, sig_id 2009358, type limit, track by_src, count 1, seconds 60*

*threshold gen_id 1, sig_id 2009359, type limit, track by_src, count 1, seconds 60*

**O que cada parte significa**

- **threshold**: estás a definir um *threshold global* (regra de limiar) para alertas.

- **gen_id 1**: indica que a assinatura vem do motor “normal” de regras do Suricata (generator id padrão das regras).

- **sig_id 2009358 / sig_id 2009359**: são os **SIDs** (IDs) das duas regras/assinaturas às quais isto se aplica, relacionadas com “Nmap Scripting Engine”.

- **type limit**: significa **limitar** a frequência de alertas. Depois de atingir o limite, os alertas repetidos ficam suprimidos até passar a janela de tempo.

- **track by_src**: o limite é contado **por IP de origem** (cada source host tem o seu próprio contador).

- **count 1, seconds 60**: permite **no máximo 1 alerta a cada 60 segundos** (por IP de origem) para essa assinatura.

Garantir que a linha threshold-file não está comentada e que aponta para a localização do ficheiro **/etc/suricata/threshold.config.**

![](images/image145.png)
<sub>**Figura 125 –** Debian: Referência ao threshold.config no suricata.yaml através do parâmetro threshold-file.</sub>

**Efeito prático:**

Se um mesmo IP de origem disparar a regra 2009358 (ou 2009359) muitas vezes num minuto, o Suricata **regista só o primeiro alerta** e **corta o “spam”** dos seguintes durante 60s. Depois desse período, pode voltar a registar 1 novo alerta.

```xml
<u>**Nota:** isto **não desativa** a deteção — apenas reduz a repetição de alertas.</u>
```


####  Regras no Wazuh (deteção específica por destino)

Como o enunciado exige um comportamento **individualizado por alvo**, foram criadas duas regras no local_rules.xml, cada uma com o seu destino e tempo de bloqueio:

- **Regra 100204 (Rocky)**: dispara quando o evento corresponde ao padrão de scan nmap e o **destino é o Rocky (172.23.110.3)**, aplicando bloqueio por **10 minutos**.

- **Regra 100205 (Debian)**: dispara quando o evento corresponde ao padrão de scan nmap e o **destino é o Debian (172.23.110.2)**, aplicando bloqueio por **15 minutos**.

![](images/image146.png)
<sub>**Figura 126 –** Wazuh Manager: Regras customizadas no local_rules.xml para deteção de Nmap NSE por destino (Rocky 10 min / Debian 15 min).</sub>

**O que elas fazem:**

- **if_sid 86600** → só aplicam se o evento já tiver sido identificado pela regra/base 86600 (alertas vindos do Suricata/IDS).

<!-- -->

- **field event_type "^alert\$"** → só quando o evento é um **alerta**.

- **match "ET SCAN Nmap Scripting Engine User-Agent Detected..."** → casa com esse alerta específico (Nmap Scripting Engine).

- **mitre T1595** → classifica como **Active Scanning** (MITRE ATT&CK).

**Diferença entre as duas**

- **Regra id="100204"**

  - **dest_ip**: 172.23.110.3

  - Descrição: “detetado no Rocky (block 10 minutes)”

- **Regra id="100205"**

  - **dest_ip**: 172.23.110.2

  - Descrição: “detetado no Debian (block 15 minutes)”

Estas regras vão servir como base para o active response saber quando ser acionado.

#### Active response no Wazuh Manager (ossec.conf)

Após as regras de deteção, foi configurado o **active response** no ossec.conf para executar o comando **firewalld-drop** quando as regras anteriores dispararem:

- rules_id 100204 com timeout 600 (10 minutos)

- rules_id 100205 com timeout 900 (15 minutos)

**Depois de guardado, é necessário reiniciar o serviço.**

```bash
sudo systemctl restart wazuh-manager
```


![](images/image147.png)
<sub>**Figura 127 –** Configuração do active-response no ossec.conf para executar firewalld-drop com timeouts distintos (600s e 900s).</sub>

![](images/image148.png)
<sub>**Figura 128 –** Wazuh Server via ssh:Reinício do serviço wazuh-manager após alterações ao ossec.conf.</sub>

### 6.4.3 Testes e provas

#### Execução do scan (Kali)

Foram executados vários testes com Nmap. Para esta validação devem ser considerados **apenas os dois últimos scans**, pois são os que correspondem ao cenário final já com o active response aplicado (os anteriores foram realizados antes e fora da configuração final).

```bash
sudo nmap -sS --script=vuln 172.23.110.\*
```


- **-sS**: **SYN scan** (“half-open”) — envia SYN e não completa o 3-way handshake; é rápido e comum em scans.

- **--script=vuln**: executa os **NSE scripts** da categoria **vuln**, que tentam detetar vulnerabilidades conhecidas nos serviços encontrados.

- **172.23.110.\***: o **alvo** do scan (IP a analisar .2 e .3).

![](images/image149.png)
<sub>**Figura 129 –** Kali: Execução dos scans Nmap finais a partir do Kali/Parrot (Rocky e Debian) com timestamps que permitem correlação com os alertas.</sub>

#### Evidência no Wazuh (alerta + ação)

**No Wazuh, é possível observar:**

- o alerta de deteção (regra 100204/100205, nível 12), e

- os eventos de active response (regra 657 add/delete) associados ao bloqueio temporário do IP atacante, **com os timestamps e a duração do bloqueio a bater certo**.

**Filtro utilizado:** *rule.id:(100205 or 100204 or 657)*

![](images/image150.png)
<sub>**Figura 130 –** Wazuh Threat Hunting: eventos que mostram a deteção do scan (Rocky/Debian) e a execução do active response (add/delete).</sub>

#### Prova do bloqueio local (auditoria do firewalld)

Para evidenciar tecnicamente o bloqueio, foram recolhidos logs de auditoria que mostram a execução do firewall-cmd pelo utilizador/grupo do Wazuh (ex.: gid=wazuh), incluindo:

- **Timestamps correctos** que correlacionam **a mesma hora do scan e dos alertas** do Wazuh bem como a duração do bloqueio.

<!-- -->

- **Momento em que a regra “drop” é adicionada** (--add-rich-rule)

- **Momento em que é removida** (--remove-rich-rule)

Isto valida de forma objetiva os **10 minutos no Rocky** e os **15 minutos no Debian.**

![](images/image151.png)
<sub>**Figura 131 –** Prova no Rocky: auditoria do firewalld evidencia add-rich-rule e remove-rich-rule (bloqueio 10 minutos).</sub>

![](images/image152.png)
<sub>**Figura 132 –** Prova no Debian: auditoria do firewalld evidencia add-rich-rule e remove-rich-rule (bloqueio 15 minutos).</sub>

**Conclusão Active response ao Nmap**

Nesta secção foi possível validar um fluxo completo de **deteção → correlação → resposta automática** a scans de Nmap a partir do Kali. No Wazuh-manager foram criadas **regras dedicadas por agente/destino (Rocky e Debian)**, permitindo cumprir o requisito do enunciado com uma resposta **individualizada**: bloqueio de **10 minutos no Rocky** e **15 minutos no Debian**. Por fim, os testes demonstraram que é possível **correlacionar a hora do scan com os eventos no Threat Hunting e com os registos do auditd/firewalld**, servindo como prova clara de que o active response foi executado e removido automaticamente no tempo configurado.

## 6.5 Active response a um ataque DOS

Nesta secção foi implementado um mecanismo de deteção + resposta automática (active response) para lidar com um ataque DoS (Denial of Service) executado a partir do Kali contra os websites publicados no Rocky e no Debian. Tal como nas secções anteriores, a deteção é suportada pelos alertas do Suricata, a correlação é feita no Wazuh (regras locais) e a mitigação é aplicada automaticamente no endpoint alvo através do **firewalld-drop**, bloqueando temporariamente o IP atacante pelo período definido no enunciado.

### 6.5.1 O que é um ataque DOS

Um ataque DoS (Denial of Service) tem como objetivo degradar ou indisponibilizar um serviço através de consumo excessivo de recursos (CPU, memória, ligações TCP, threads do servidor web, largura de banda, etc.). Em contexto de HTTP/WEB, este comportamento manifesta-se tipicamente como uma quantidade anormal de pedidos em pouco tempo, causando lentidão extrema ou indisponibilidade do serviço para utilizadores legítimos.

### 6.5.2 Instalação e primeiro uso de GoldenEye

Para efeitos de simulação de um ataque DOS usei a ferramenta GoldenEye

**O que faz o GoldenEye**

O **GoldenEye** é uma ferramenta que gera carga elevada contra um alvo HTTP/HTTPS através de múltiplos “workers” e várias ligações simultâneas, simulando um volume massivo de pedidos ao servidor web. No contexto deste laboratório, foi usado para **disparar alertas no Suricata** e permitir construir a regra de correlação no Wazuh para resposta automática.

**Instalação e preparação da ferramenta.**

**Passos**:

1.  No Kali, foi obtido o GoldenEye atavés do git e preparada a pasta de trabalho.

2.  Foi confirmada a existência do ficheiro executável (script) principal e executado um primeiro teste contra o website alvo, validando que o servidor começa a receber um volume elevado de requests.

**Comandos (Kali):**

git clone https://github.com/jseidl/GoldenEye.git

cd GoldenEye

./goldeneye.py http://www.marcio.local

![](images/image153.png)
<sub>**Figura 133 –** Kali: obtenção do GoldenEye e primeira execução para gerar carga HTTP contra o alvo.</sub>

#### Captura dos primeiros eventos no Wazuh 

Após a execução do ataque, foi efetuada validação no Wazuh Dashboard. Ao analisar os eventos no **Threat Hunting** e no **Discover**, foi possível observar que determinados alertas do Suricata surgiam de forma consistente durante a execução do DoS. Em particular, a análise dos campos permitiu identificar **signature_id** recorrentes que servirão de base para a regra de correlação.

Como se pode ver na imagem abaixo, adicionei mais um campo de visualização que permitiu verificar que há vários diferentes signature ids (regras) que disparam durante este ataque.

![](images/image154.png)
<sub>**Figura 134 –** Wazuh Threat Hunting: eventos Suricata durante o DoS e identificação de data.alert.signature_id associados ao pico de tráfego.</sub>

Para confirmar quais as assinaturas mais frequentes (e evitar escolher um evento isolado), foi utilizada a visualização de “Top values” do campo data.alert.signature_id, no Painel **Explore -\> Discover** permitindo obter rapidamente os IDs mais recorrentes no período do ataque.

![](images/image155.png)
<sub>**Figura 135 –** Wazuh Dashboard: Localização do Menu Discover</sub>

![](images/image156.png)
<sub>**Figura 136 –** Wazuh Discover: distribuição (“Top values”) dos data.alert.signature_id mais frequentes durante o ataque DoS</sub>

Com base na análise em Discovery/Threat Hunting, foi possível identificar um conjunto de **signature_id** recorrentes durante o ataque. Estes IDs serão usados como condição de deteção/correlação no Wazuh para acionar o bloqueio automático do IP atacante.

### 6.5.3 Criação de regra no Wazuh

Nesta subsecção foram criadas regras no **local_rules.xml** com base nos **signature_id** identificados durante o ataque DOS, e foi aplicado o **Active Response** no ossec.conf do Wazuh-manager para executar automaticamente o **firewalld-drop** no endpoint alvo.

#### Regras no Wazuh (correlação por destino)

Como o enunciado exige tempos diferentes por alvo, foram criadas **duas regras** distintas.

Para evitar o excesso de ruído criado com uma imensidão de alertas (porque para cada signature id iria disparar uma regra e, consequentemente, um active response), adicionei um cooldown às regras criadas, ou seja, a regra dispara 1 vez na janela estabelecida, 30/40 min, enviando na mesma o trigger para o active response, mas criando muito menos ruído.

- **Regra 100301 (Rocky)**: dispara quando existe um volume elevado de alertas Suricata associados ao padrão DoS e o destino é o Rocky (172.23.110.3). Configurada para entrar em “cooldown” e garantir bloqueio de **30 minutos**.

- **Regra 100302 (Debian)**: igual lógica, mas aplicada ao Debian (172.23.110.2), com bloqueio de **40 minutos**.

![](images/image157.png)
<sub>**Figura 137 –** Wazuh Manager (local_rules.xml): regras customizadas para deteção de DoS com base em alert.signature_id, com lógica por destino (Rocky/Debian) e cooldown.</sub>

**O que estas regras fazem (explicação dos campos):**

- *`<if_matched_group>suricata</if_matched_group>`*: só avalia eventos que já foram classificados como Suricata pelo pipeline/decoder do Wazuh.

- *\<field name="alert.signature_id"\>...\</field\>*: limita a deteção às assinaturas observadas anteriormente durante o primeiro ataque (signature_id mais frequentes no período de DoS).

- *\<field name="dest_ip"\>...\</field\>:* garante comportamento individualizado por alvo (Rocky vs Debian).

- \<same_source_ip/\>: obriga a que a contagem (frequency/timeframe) seja por **mesmo IP de origem**, evitando misturar fontes diferentes.

- *frequency="100" timeframe="60":* apenas dispara se forem observados **100 alertas em 60 segundos** (limiar típico para reduzir falsos positivos e evitar disparos por ruído).

- *ignore="1800" / ignore="2400"* após disparar, a regra entra em “cooldown” durante **1800s (30 min)** no Rocky e **2400s (40 min)** no Debian, impedindo múltiplos disparos repetidos.

**Nota:** neste cenário, o ignore funciona como “janela de supressão” (cooldown) no Wazuh, enquanto o bloqueio efetivo (tempo) é garantido pelo timeout do active response (configurado no ossec.conf, irei mostrar de seguida) com os mesmos valores. Esta supressão só acontece se o ip de origem do ataque for o mesmo; não inibe a regra de disparar novamente e posterior bloqueio de IP, se voltar a acontecer um ataque com uma origem diferente na janela de tempo da supressão do alerta.

**Excerto (local_rules.xml):**

```xml
<group name="local,suricata,">
  <rule id="100301" level="12" frequency="100" timeframe="60" ignore="1800">
    <if_matched_group>suricata</if_matched_group>
    <field name="alert.signature_id">^2210036\$\|^2210045\$\|^2210046\$\|^2210035\$</field>
    <field name="dest_ip">^172\\23\\110\\3\$</field>
    <same_source_ip/>
    <description>DOS: Origin IP \$(src_ip) blocked for 30 minutes on Rocky due to a possible DOS attack</description>
  </rule>
  <rule id="100302" level="12" frequency="100" timeframe="60" ignore="2400">
    <if_matched_group>suricata</if_matched_group>
    <field name="alert.signature_id">^2210036\$\|^2210045\$\|^2210046\$\|^2210035\$</field>
    <field name="dest_ip">^172\\23\\110\\2\$</field>
    <same_source_ip/>
    <description>DOS: Origin IP \$(src_ip) blocked for 40 minutes on Debian due to a possible DOS attack</description>
  </rule>
</group>
```


### 6.5.4 Active response no Wazuh Manager (ossec.conf)

Depois de criadas as regras de deteção, foi configurado o **active response** no ossec.conf do manager para executar o comando **firewalld-drop** sempre que as regras 100301 e 100302 dispararem, com timeouts alinhados com o enunciado:

- rules_id 100301 com timeout 1800 → **30 minutos** (Rocky)

- rules_id 100302 com timeout 2400 → **40 minutos** (Debian)

![](images/image158.png)
<sub>**Figura 138 –** Wazuh-manager (ossec.conf): adição dos blocos \<active-response\> para executar firewalld-drop com timeouts de 30min (Rocky) e 40min (Debian).</sub>

**Excerto (ossec.conf):**

```xml
<active-response>
  <command>firewalld-drop</command>
  <location>local</location>
  <rules_id>100301</rules_id>
  <timeout>1800</timeout>
</active-response>
<active-response>
  <command>firewalld-drop</command>
  <location>local</location>
  <rules_id>100302</rules_id>
  <timeout>2400</timeout>
</active-response>
```


**Aplicação das alterações (reinício do serviço)**

Após gravar o ossec.conf, foi reiniciado o serviço do **wazuh-manager** para aplicar a configuração.

![](images/image159.png)
<sub>**Figura 139 –** Wazuh Server via SSH: edição do ossec.conf e reinício do serviço wazuh-manager para aplicar o active response.</sub>

**Comando executado**

```bash
sudo systemctl restart wazuh-manager
```


### 

### 6.5.5 Testes finais e Provas

Por fim, foi executado novamente o teste DOS no Kali contra os dois websites (Rocky e Debian), com o objetivo de gerar tráfego suficiente para ultrapassar o limiar das regras e permitir a fase seguinte (provas do bloqueio).

![](images/image160.png)
<sub>**Figura 140 –** Kali: execução do teste de carga HTTP contra www.marcio.local (alvo Rocky) para disparar alertas e permitir a correlação no Wazuh.</sub>

![](images/image161.png)
<sub>**Figura 141 –** Kali: execução do teste de carga HTTP contra www.rodrigues.local (alvo Debian) para disparar alertas e permitir a correlação no Wazuh.</sub>

**Comandos (Kali):**

./goldeneye.py http://www.marcio.local

./goldeneye.py http://www.rodrigues.local

#### Validação no Wazuh (threat hunting)

Após a execução do ataque, foi validado no **Threat Hunting** que as regras customizadas **100301 (Rocky)** e **100302 (Debian)** foram efetivamente disparadas, e que o Wazuh executou o **active response** associado ao comando firewalld-drop.

Para esta validação foi aplicado um filtro por rule.id, incluindo:

- 100301 e 100302 (regras locais criadas para deteção DoS)

- 657 (evento gerado pelo Wazuh quando executa o active response firewalld-drop em modo **add/delete**)

![](images/image162.png)
<sub>**Figura 142 –** Wazuh Threat Hunting: evidência do disparo das regras **100301/100302** e dos eventos **657** (“Active response: … firewalld-drop - add/delete”).</sub>

#### Validação Local (Agentes)

Em complemento, foi ainda confirmada a execução ao nível do sistema através dos logs de auditoria (auditd), usando o *key* wazuh-firewalld, onde se observa explicitamente o comando executado pelo Wazuh (gid=wazuh):

- *firewall-cmd --add-rich-rule rule family=ipv4 source address=172.23.110.6 drop*

- *firewall-cmd --remove-rich-rule rule family=ipv4 source address=172.23.110.6 drop*

É ainda possível correlacionar os timestamps no audit, com os timestamps que foram vistos no Wazuh na figura 142, provando assim que o active response foi bem-sucedido e, dentro da janela de tempo pedida no enunciado para cada um dos agentes.

**Comando utilizado :**

```bash
sudo ausearch -ts 15:00:00 -te now -k wazuh-firewalld -i \\
```


\| awk 'BEGIN{RS="type=PROCTITLE"} /--add-rich-rule\|--remove-rich-rule/ {print "type=PROCTITLE" \$0 "\n"}' \\

\| sed -n '1,200p'

- **-ts 15:00:00**: *time start* → começa a buscar a partir das **15:00:00** (do dia atual, por padrão).

- **-te now**: *time end* → vai até **agora**.

- **-k wazuh-firewalld**: filtra apenas eventos marcados com a **audit key** wazuh-firewalld (essa key foi definida nas regras do auditd).

<!-- -->

- **-i**: “interpreta”/humaniza a saída (ex.: converte UID num nome de usuário, decodifica alguns campos etc.), deixando mais legível.

- **RS** no awk é o *Record Separator* (separador de registros).

- *BEGIN{RS="type=PROCTITLE"}* faz o awk tratar cada “registo” como um bloco de texto **delimitado** pela string type=PROCTITLE.

**Por que usar type=PROCTITLE?**

Nos logs do audit, eventos vêm em múltiplas linhas (type=SYSCALL, type=EXECVE, type=PROCTITLE, etc.). A linha **type=PROCTITLE** costuma conter (ou ajudar a reconstruir) o “título do processo”, ou seja, o comando executado (às vezes em formato hex/representação), e é um bom ponto para “cortar” o texto em blocos.

**O filtro:**

*/--add-rich-rule\|--remove-rich-rule/*

- Mantém **apenas** registros em que apareça:

  - --add-rich-rule **ou**

  - --remove-rich-rule

Esses são parâmetros típicos de firewall-cmd para adicionar/remover **rich rules** no firewalld.

**Uma ação:**

*{print "type=PROCTITLE" \$0 "\n"}*

- Recoloca o prefixo *type=PROCTITLE* (porque ao usar isso como separador ele desapareceria do começo do bloco).

- Imprime o bloco inteiro \$0 e uma linha em branco extra (\n) para separar visualmente.

![](images/image163.png)
<sub>**Figura 143 –** Rocky auditd (ausearch): execução do firewall-cmd --add-rich-rule ... drop para bloquear o IP atacante **172.23.110.6**, seguida do --remove-rich-rule para remoção automática do bloqueio executado pelo gid=wazuh.</sub>

![](images/image164.png)
<sub>**Figura 144 –** Debian auditd: registo do --add-rich-rule e do --remove-rich-rule para o IP atacante **172.23.110.6** no debian.</sub>

**Conclusão Active Response a um DOS**

Nesta secção foi demonstrado um processo completo de **deteção e mitigação automática** de um ataque DoS aos websites do **Rocky** e do **Debian**. O ataque foi gerado a partir do Kali com o GoldenEye e, através da análise no Wazuh (Threat Hunting/Discover), foram identificados **signature_id** do Suricata consistentes com o padrão de tráfego anómalo. Com base nesses indicadores, foram criadas regras locais (100301 e 100302) com limiar de disparo por **mesma origem** e por **destino**, permitindo uma resposta individualizada por servidor.

Por fim, a configuração de **Active Response** no Wazuh-manager acionou automaticamente o firewalld-drop, aplicando regras de firewall dinâmicas para bloquear o IP atacante durante **30 minutos no Rocky** e **40 minutos no Debian**, conforme o enunciado. A eficácia foi comprovada tanto no Wazuh (eventos de add/delete) como localmente em cada servidor, através dos registos auditd/firewalld que evidenciam a execução do firewall-cmd --add-rich-rule e a respetiva remoção após o timeout.

## 6.6 Active Response a um scan ZAP

Nesta secção foi realizado um **Web Scan** aos websites alojados no laboratório (Rocky/Debian), com o objetivo de gerar tráfego típico de enumeração e testes automáticos, permitindo **detetar o comportamento no Suricata** e posteriormente correlacionar no Wazuh para aplicar **active response** (bloqueio temporário do IP atacante), conforme o enunciado.

**A abordagem seguida foi:**

1.  Executar um scan com **OWASP ZAP** a partir do Kali/Parrot;

2.  Observar o padrão de requests gerados (muitos pedidos curtos, tentativa de aceder a paths comuns e ficheiros sensíveis);

3.  Criar uma regra **local.rules** no Suricata (nos agentes) para detetar este padrão;

4.  Confirmar que a regra dispara no Wazuh (Threat Hunting).

5.  Criar regras customizadas no wazuh para disparar active response.

6.  Configurar active response com timeout pretendido no enunciado.

7.  Teste final e prova.

### 6.6.1 O que é um Web Scan (ex.: ZAP)

Um **Web Scan** consiste num conjunto automatizado de técnicas usadas para **mapear e testar** uma aplicação web, incluindo:

- **Spider/Crawling**: descoberta de páginas, diretórios e endpoints a partir de links e respostas do servidor;

- **Enumeração de recursos comuns**: pedidos a paths típicos como /robots.txt, /sitemap.xml, /admin, etc.;

- **Testes a parâmetros e payloads**: variações de requests para identificar comportamento anómalo, erros e potenciais vulnerabilidades.

Ferramentas como o **OWASP ZAP** (Zed Attack Proxy) automatizam estas fases, gerando um volume elevado de pedidos HTTP e padrões muito característicos, sendo por isso considerado um fuzzer.

**Nota sobre “fuzzing”**: *fuzzing* é um método que envia múltiplas variações de inputs/payloads (ou tentativas de acesso a ficheiros/paths conhecidos) para observar respostas e identificar falhas. **Num web scan, isto traduz-se frequentemente em muitos pedidos repetidos** e tentativas de acesso a endpoints e ficheiros comuns/sensíveis.

### 6.6.2 Instalação e primeiro Scan do ZAP

**Instalação (Kali/Parrot)**

No Kali, foi confirmada a instalação do ZAP através do gestor de pacotes (neste caso já se encontrava instalado/atualizado). O mesmo comando pode ser utilizado para instalar o ZAP no kali caso ele não exista.

**Comando (Kali):**

```bash
sudo apt install zaproxy
```


![](images/image165.png)
<sub>**Figura 145 –** Kali: instalação/validação do pacote zaproxy via APT.</sub>

**Primeiro arranque e escolha do modo de scan**

Após a instalação, foi iniciado o ZAP e selecionada a opção de scan automatizado (*Automated Scan*), adequada para rapidamente gerar tráfego típico de spider + testes iniciais.

![](images/image166.png)
<sub>**Figura 146 –** OWASP ZAP: ecrã inicial com opção **Automated Scan** para iniciar o scan ao alvo.</sub>

**Observações do scan e conclusões para criação da regra no Suricata**

Durante o scan ao website alvo, verificou-se um aumento significativo do número de requests, incluindo muitos pedidos a recursos comuns e respostas **404** (indicando tentativas de descoberta/enumeração). Este comportamento é típico de web scanning, pois a ferramenta tenta identificar ficheiros, vulnerabilidades e endpoints existentes.

![](images/image167.png)
<sub>**Figura 147 –** OWASP ZAP: evidência do scan (elevado número de requests) e múltiplas respostas, refletindo enumeração automática do website.</sub>

- **Conclusão que tirei:**

A análise do tráfego gerado pelo ZAP mostrou padrões claros de **enumeração/fuzzing** (muitos pedidos em pouco tempo, tentativa de acesso a paths e ficheiros comuns). Com base nisso, foi criada uma regra no Suricata para detetar **URIs suspeitas** e disparar um alerta específico para “web scan/fuzzing”.

### 6.6.3 Criação de regra no Suricata dos Agentes.

Nesta fase, foi aplicada **a mesma configuração** do Suricata em **cada agente** (Rocky e Debian), criando uma regra local (local.rules) para detetar padrões típicos de **web scan/fuzzing** gerados pelo OWASP ZAP. O objetivo foi produzir um alerta consistente no Suricata (SID próprio), que depois pode ser usado pelo Wazuh para correlação e Active Response.

Para detetar o padrão do ZAP (scan/fuzzing), foi criada uma regra em /var/lib/suricata/rules/local.rules com as seguintes características:

- **Condição principal**: tráfego HTTP em direção ao servidor (flow to_server, established);

- **Deteção por URI**: uso de regex (PCRE) para identificar **URIs/padrões frequentemente associados a enumeração e tentativas de acesso a ficheiros sensíveis**, tais como:

  - tentativa de acesso a ficheiros comuns **(/robots.txt, /sitemap.xml);**

  - tentativa de acesso a ficheiros sensíveis **(/.env, /.htaccess);**

  - padrões frequentemente usados em payloads de testes **(php://input**, **allow_url_include, auto_prepend_file, etc.);**

- **Threshold**: aplicação de um limiar (*threshold*) para apenas alertar quando existe repetição de comportamento (múltiplos hits em pouco tempo).

**Comandos utilizados :**

```bash
sudo nano /var/lib/suricata/rules/local.rules
```


- criado e editado ficheiro local.rules

```bash
sudo cat /var/lib/suricata/rules/local.rules
```


- **mostrando a regra adicionada (one liner com sid que eu atribuí 910040):**

*alert http any any -\> \$HOME_NET any (msg:"LOCAL ZAP-like web scan/fuzzing: suspicious URIs (payloads + sensitive files)"; flow:to_server,established; http.uri; pcre:"/(allow_url_include%3d\|auto_prepend_file%3dphp:\\\\input\|php:\\\\input\|\\\\(env\|htaccess)\|\\(robots\\txt\|sitemap\\xml)\b)/Ui"; threshold:type both, track by_src, count 10, seconds 60; classtype:web-application-attack; sid:910040; rev:1;)*

```bash
sudo chown root:root /var/lib/suricata/rules/local.rules
```


- Define o **dono** e o **grupo** do ficheiro como root, garantindo controlo/consistência de permissões no diretório de regras.

```bash
sudo chmod 644 /var/lib/suricata/rules/local.rules
```


- Define permissões 644 (root escreve; restantes apenas leem), evitando alterações acidentais e garantindo leitura pelo Suricata.

```bash
sudo nano /etc/suricata/suricata.yaml
```


- Abre o ficheiro de configuração principal do Suricata para confirmar que o ficheiro local.rules é carregado.

```bash
sudo ls -al /var/lib/suricata/rules/
```


- Lista os ficheiros da pasta de regras com detalhes (permissões/dono/tamanho), confirmando que local.rules existe e está com permissões corretas.

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```


- Executa o Suricata em modo **teste** (-T) usando a configuração indicada (-c), validando sintaxe e carregamento das regras **sem iniciar captura real**. É a confirmação mais importante antes de reiniciar o serviço.

```bash
sudo systemctl restart suricata
```


- Reinicia o serviço do Suricata, aplicando as alterações (carregando a nova regra).

![](images/image168.png)
<sub>**Figura 148 –** Agente Rocky: criação/edição do ficheiro local.rules com uma regra “ZAP-like web scan/fuzzing” e aplicação de permissões/validação da configuração.</sub>

![](images/image169.png)
<sub>**Figura 149 –** Agente Rocy (Suricata): Adição no suricata.yaml de local.rules incluído no rule-files.</sub>

Foi repetido o mesmo procedimento no **Debian**, garantindo que ambos os servidores (Rocky e Debian) conseguem detetar o comportamento de web scan/fuzzing localmente no Suricata e enviar os alertas para o Wazuh.

![](images/image170.png)
<sub>**Figura 150 –** Agente Debian: criação/edição do ficheiro local.rules com uma regra “ZAP-like web scan/fuzzing” e aplicação de permissões/validação da configuração.</sub>

![](images/image171.png)
<sub>**Figura 151 –** Agente Debian (Suricata): Adição no suricata.yaml de local.rules incluído no rule-files.</sub>

**Porque é que esta regra foi construída desta forma (raciocínio)**

**O OWASP ZAP, durante um scan, tende a gerar muitos pedidos a:**

- **paths comuns** (descoberta/enumeração): /robots.txt, /sitemap.xml, diretórios e endpoints típicos;

- **ficheiros sensíveis** ou frequentemente expostos por má configuração: /.env, /.htaccess, etc.;

- **padrões/payloads** de teste associados a exploração e fuzzing: strings como allow_url_include, auto_prepend_file e php://input.

Ao colocar estes padrões no http.uri com **PCRE**, a regra torna-se eficaz para apanhar este tipo de tráfego anómalo, mesmo que varie ligeiramente o conteúdo do scan. O uso de **threshold** disparando apenas quando existe repetição suficiente do padrão (comportamento típico de scan automatizado).

#### Confirmação no Wazuh (Threat Hunting) de que a regra dispara

Após repetir o scan no ZAP, foi possível confirmar no Wazuh (Threat Hunting) que a regra criada no Suricata começou a surgir no índice de eventos (“LOCAL ZAP-like web scan/fuzzing: suspicious URIs…”). Isto valida que:

- a regra funciona e está ativa;

- o comportamento do scan é detetado localmente;

- os eventos chegam ao Wazuh, ficando prontos para correlação e Active Response na secção seguinte.

![](images/image172.png)
<sub>**Figura 152 –** Wazuh Threat Hunting: alertas Suricata durante o Web Scan, incluindo o alerta “LOCAL ZAP-like web scan/fuzzing…”, confirmando o disparo da regra.</sub>

### 6.6.4 Criação de regras Wazuh para Active Response

Nesta etapa foi criado o mecanismo de **correlação no Wazuh-manager** e configurado o **Active Response** para que, quando for detetado um **scan intenso** (OWASP ZAP) ao website, o **IP do Kali/Parrot** seja bloqueado automaticamente no servidor alvo durante o tempo pedido no enunciado:

- **Rocky (www.marcio.local)** → bloquear o IP atacante por **1 hora**

- **Debian (www.rodrigues.local)** → bloquear o IP atacante por **2 horas**

Foram criadas duas regras no local_rules.xml, uma para cada servidor, garantindo que o bloqueio é **individualizado por destino** e que cada alvo tem a sua política de duração do próprio bloqueio (1h vs 2h).

- **Regra 100401 (Rocky)**: reage ao alerta do Suricata com alert.signature_id = 910040 e dest_ip = 172.23.110.3 (Rocky).

- **Regra 100402 (Debian)**: reage ao mesmo signature_id = 910040, mas com dest_ip = 172.23.110.2 (Debian).

![](images/image173.png)
<sub>**Figura 153 –** Wazuh Manager (local_rules.xml): regras **100401** e **100402** para correlacionar com o SID 910040 e diferenciar o destino (Rocky/Debian), preparando o gatilho para o Active Response.</sub>

**Excerto (local_rules.xml):**

```xml
<group name="local,suricata,">
  <rule id="100401" level="12">
    <if_matched_group>suricata</if_matched_group>
    <field name="alert.signature_id">^910040\$</field>
    <field name="dest_ip">^172\\23\\110\\3\$</field>
    <description>IP \$(src_ip) blocked for 1 hour on Rocky due to a possible Web Scan</description>
  </rule>
  <rule id="100402" level="12">
    <if_matched_group>suricata</if_matched_group>
    <field name="alert.signature_id">^910040\$</field>
    <field name="dest_ip">^172\\23\\110\\2\$</field>
    <description>IP \$(src_ip) blocked for 2 hours on Debian due to a possible Web Scan</description>
  </rule>
</group>
```


**O que esta regra faz na prática:**

- ***`<if_matched_group>suricata</if_matched_group>`***  
  Garante que o Wazuh só avalia eventos que já foram identificados como alertas do Suricata.

- ***\<field name="alert.signature_id"\>^910040\$\</field\>***

> Seleciona **apenas** os alertas com o SID criado no Suricata (910040), ou seja, o alerta “LOCAL ZAP-like web scan/fuzzing…”.

- ***\<field name="dest_ip"\>...\</field\>***

> Faz o “split” por alvo: se o scan for contra o **Rocky**, dispara 100401; se for contra o **Debian**, dispara 100402.

- ***`<description>...</description>`***  
  Produz uma mensagem clara no dashboard, incluindo o **IP de origem** do scan (\$(src_ip)).

#### Active Response no Wazuh-manager (ossec.conf)

Após criar as regras, foram adicionados dois blocos de *\<active-response\>* no ossec.conf do manager, ambos a usar o comando **firewalld-drop** (bloqueio via firewalld/rich-rule), mas com timeouts diferentes conforme o enunciado:

- rules_id 100401 com timeout 3600 → **1 hora** (Rocky)

- rules_id 100402 com timeout 7200 → **2 horas** (Debian)

![](images/image174.png)
<sub>**Figura 154 –** Wazuh-manager (ossec.conf): blocos \<active-response\> para firewalld-drop com timeouts de **3600s (1h)** e **7200s (2h)**, associados às regras 100401/100402.</sub>

**Excerto (ossec.conf):**

```xml
<active-response>
  <command>firewalld-drop</command>
  <location>local</location>
  <rules_id>100401</rules_id>
  <timeout>3600</timeout>
</active-response>
<active-response>
  <command>firewalld-drop</command>
  <location>local</location>
  <rules_id>100402</rules_id>
  <timeout>7200</timeout>
</active-response>
```


Depois de guardar o ossec.conf, foi reiniciado o serviço wazuh-manager para que as novas configurações do Active Response fiquem ativas.

```bash
sudo systemctl restart wazuh-manager
```


![](images/image175.png)
<sub>**Figura 155 –** Ubuntu server Wazuh-manager: edição do ossec.conf (conteúdo na figura 154) e reinício do serviço wazuh-manager para aplicar as regras de Active Response.</sub>

**Este cenário fica assim pronto para o derradeiro teste e para as provas finais.**

### 6.6.5 Testes finais e Prova

**Nesta fase foram realizados os testes finais para comprovar que:**

1.  As regras do Wazuh (**100401** para Rocky e **100402** para Debian) **disparam corretamente**;

2.  O Active Response executa o firewalld-drop com sucesso.

3.  O bloqueio é aplicado e removido automaticamente com tempos **coerentes com o enunciado** (**1h** no Rocky e **2h** no Debian).

#### 

#### Execução do scan e criação de evidência (Kali/OWASP ZAP)

Foi efetuado um scan ao site [**www.marcio.local**](http://www.marcio.local) (servidor Rocky). No ZAP observa-se que o scan parou a meio, não tendo sim completado, o que é um bom indicador de que foi bloqueado. Ainda para prova é possível ver o timestamp do momento do teste, confirmando o período em que o tráfego foi gerado.

![](images/image176.png)
<sub>**Figura 156 –** OWASP ZAP: execução do scan ao [**www.marcio.local**](http://www.marcio.local) (Rocky) e evidência temporal do início do tráfego gerado.</sub>

De seguida, foi repetido o procedimento para o site [**www.rodrigues.local**](http://www.rodrigues.local) (servidor Debian), garantindo o mesmo tipo de comportamento de scan/enumeração para validar o bloqueio com tempo diferente (2h).

![](images/image177.png)
<sub>**Figura 157 –** OWASP ZAP: execução do scan ao [**www.rodrigues.local**](http://www.rodrigues.local) (Debian) e evidência temporal do tráfego gerado.</sub>

#### Confirmação no Wazuh 

Após os scans, foi validado no **Wazuh Threat Hunting** que:

- A regra **100401** foi acionada para o Rocky (bloqueio 1 hora);

- A regra **100402** foi acionada para o Debian (bloqueio 2 horas);

- O Wazuh registou também os eventos de Active Response (**rule.id 657**) com as ações firewalld-drop - add e posteriormente firewalld-drop – delete com a duração correcta, confirmando o ciclo completo (aplicar e remover).

![](images/image178.png)
<sub>**Figura 158 –** Wazuh Threat Hunting: evidência do disparo das regras **100401/100402** e eventos **657** (add/delete), mostrando o IP **172.23.110.6** bloqueado 1h (Rocky) e 2h (Debian).</sub>

#### Prova local no Rocky e no Debian (auditd)

Para além da evidência no dashboard, foi confirmada a execução localmente através do **auditd**, filtrando pelo *key* wazuh-firewalld. Assim é possível ver exatamente o comando que o Wazuh executou no sistema (firewall-cmd --add-rich-rule e depois --remove-rich-rule).

**Prova no Rocky (bloqueio 1 hora)**

No Rocky, o log mostra:

- **Add rule** às **18:19:44s** (bloqueio do IP 172.23.110.6)

- **Remove rule** às **19:19:45s** (remoção automática após ~1h)

O detalhe **gid=wazuh** reforça que a ação foi executada pelo contexto do Wazuh/Active Response.

![](images/image179.png)
<sub>**Figura 159 –** Rocky (auditd): evidência de --add-rich-rule e --remove-rich-rule para **172.23.110.6**, com timestamps coerentes com bloqueio de **1 hora**.</sub>

**Comando usado:**

```bash
sudo ausearch -ts 18:19:00 -te now -k wazuh-firewalld -i
```


- **ausearch**: pesquisa eventos no audit log.

- **-ts** 18:19:00: define o início da pesquisa (start time) a partir do momento do teste.

- **-te** now: pesquisa até “agora”.

- **-k wazuh-firewalld**: filtra apenas eventos marcados com a key wazuh-firewalld (os que interessam para o active response).

- **-**i: mostra a saída em formato interpretado/humano (útil para leitura).

**Prova no Debian (bloqueio 2 horas)**

No Debian, o log mostra:

- **Add rule** às **18:21:57s**

- **Remove rule** às **20:21:58s** (remoção automática após ~2h)

Mais uma vez, é visível **gid=wazuh**, confirmando execução pelo Active Response.

![](images/image180.png)
<sub>**Figura 160 –** Debian (auditd): evidência de --add-rich-rule e --remove-rich-rule para **172.23.110.6**, com timestamps coerentes com bloqueio de **2 horas**.</sub>

**Conclusão Active response ao ZAP**

Nesta secção foi demonstrado um fluxo completo de **deteção e mitigação automática** de um **Web Scan** executado com o **OWASP ZAP** a partir do Kali/Parrot contra os websites [**www.marcio.local**](http://www.marcio.local) (Rocky) e [**www.rodrigues.local**](http://www.rodrigues.local) (Debian). Através da observação do comportamento típico do scan (múltiplos pedidos em pouco tempo, enumeração de recursos comuns e tentativas de acesso a URIs/payloads suspeitos), foi criada uma regra **customizada no Suricata** (local.rules) capaz de identificar este padrão e gerar um alerta dedicado (SID **910040**).

Com base nesse alerta, foram implementadas no Wazuh-manager regras de correlação distintas (**100401** para o Rocky e **100402** para o Debian), permitindo uma resposta individualizada por destino, conforme o enunciado. Por fim, o **Active Response** foi aplicado com o comando firewalld-drop, bloqueando automaticamente o IP do Kali/Parrot durante **1 hora no Rocky** e **2 horas no Debian**. A eficácia do mecanismo foi comprovada tanto no **Threat Hunting** (eventos de add/delete) como localmente em cada servidor através dos registos do **auditd**, que evidenciam a adição e remoção das rich-rules com timestamps coerentes com os timeouts configurados.

# Conclusão

O laboratório desenvolvido cumpriu o propósito de simular, de forma realista e controlada, um cenário de **SOC** orientado à **recolha centralizada de eventos**, **deteção de atividade suspeita** e **mitigação automática** através de *Active Response*. A implementação em **VMware**, com rede **Intnet 172.23.110.0/29** (comunicações internas isoladas), garantiu um ambiente seguro para execução de testes e ataques controlados, mantendo rastreabilidade e repetibilidade dos cenários.

A infraestrutura foi corretamente operacionalizada com **Wazuh Server (manager/indexer/dashboard)** e agentes em **Debian, Rocky Linux e Windows 10**, organizados por **grupos (Linux/Windows)**, permitindo **gestão centralizada de configuração** e escalabilidade do modelo.

**Do ponto de vista funcional, ficou demonstrado que:**

- O **FIM (File Integrity Monitoring)**, com **whodata** e *report_changes*, gerou eventos consistentes de **criação/alteração/remoção** e permitiu associar ações a utilizador/processo quando aplicável, reforçando a utilidade forense do controlo de integridade.

- O fluxo **FIM → VirusTotal → Active Response** foi validado como mecanismo de resposta a malware, com **remoção automática** de ficheiros detetados como maliciosos e evidência correlacionada tanto no **Wazuh Dashboard** como nos **logs locais** (incluindo auditoria do Linux e Windows, com confirmação do responsável pela eliminação).

- A integração **Suricata + Wazuh** permitiu evoluir a deteção para a componente de rede e web, com criação de regras e correlação por **destino/servidor**, acionando **bloqueios temporários via firewalld-drop**. Em todos os cenários (**Nmap, DoS com GoldenEye e Web Scan com OWASP ZAP**), a eficácia foi comprovada por dupla validação: eventos no Wazuh (deteção + *active response*) e confirmação local via auditoria (adição e remoção automáticas das *rich-rules* com *timeouts* coerentes com o enunciado).

Em síntese, o projeto evidencia a capacidade de desenhar e validar uma cadeia completa de **monitorização, deteção, correlação e resposta**, suportada por recolha de prova *evidence-based* no SIEM/EDR (Wazuh) e nos sistemas-alvo. Como evolução natural, este laboratório fica bem posicionado para incorporar melhorias típicas de produção, como por exemplo, redução de falsos positivos, enriquecimento por *threat intelligence*, alertas operacionais, integração com processos de *incident response* e endurecimento adicional dos endpoints e do próprio servidor.

Ao longo deste projeto, mantive sempre a mesma disciplina de validação e auditoria demonstrada ao longo do trabalho, e foi até à data o projeto que me deu mais satisfação realizar (cibersegurança pura e dura). Senti que cada passo que dei me tornou melhor e mais preparado para integrar num futuro próximo o mercado de trabalho na área de SOC no mundo vasto da cibersegurança.


# Bibliografia / Webgrafia

**Wazuh (documentação e artigos)**

1.  Wazuh. **Wazuh – The Open Source Security Platform**. Disponível em: [https://wazuh.com/](https://wazuh.com/?utm_source=chatgpt.com)

2.  Wazuh. **Platform overview**. Disponível em: [https://wazuh.com/platform/overview/](https://wazuh.com/platform/overview/?utm_source=chatgpt.com)

3.  Wazuh Documentation. **Quickstart**. Disponível em:

> <https://documentation.wazuh.com/current/quickstart.html>

4.  Wazuh Documentation. **Detecting and removing malware using VirusTotal integration (PoC)**. Disponível em: [https://documentation.wazuh.com/current/proof-of-concept-guide/detect-remove-malware-virustotal.html](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-remove-malware-virustotal.html?utm_source=chatgpt.com)

5.  Wazuh Documentation. **VirusTotal integration**. Disponível em: [https://documentation.wazuh.com/current/user-manual/capabilities/malware-detection/virus-total-integration.html](https://documentation.wazuh.com/current/user-manual/capabilities/malware-detection/virus-total-integration.html?utm_source=chatgpt.com)

6.  Wazuh Documentation. **Integrate network IDS (Suricata) (PoC)**. Disponível em: [https://documentation.wazuh.com/current/proof-of-concept-guide/integrate-network-ids-suricata.html](https://documentation.wazuh.com/current/proof-of-concept-guide/integrate-network-ids-suricata.html?utm_source=chatgpt.com)

7.  Wazuh Documentation. **Active Response – How to configure**. Disponível em: [https://documentation.wazuh.com/current/user-manual/capabilities/active-response/how-to-configure.html](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/how-to-configure.html?utm_source=chatgpt.com)

8.  Wazuh Documentation. **Default active response scripts**. Disponível em: [https://documentation.wazuh.com/current/user-manual/capabilities/active-response/default-active-response-scripts.html](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/default-active-response-scripts.html?utm_source=chatgpt.com)

9.  Wazuh Documentation. **active-response (ossec.conf) – referência**. Disponível em: [https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/active-response.html](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/active-response.html?utm_source=chatgpt.com)

10. Wazuh Documentation. **Rules Syntax (Ruleset XML syntax)**. Disponível em: [https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/rules.html](https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/rules.html?utm_source=chatgpt.com)

11. Wazuh Blog. **Responding to network attacks with Suricata and Wazuh XDR**. Disponível em: [https://wazuh.com/blog/responding-to-network-attacks-with-suricata-and-wazuh-xdr/](https://wazuh.com/blog/responding-to-network-attacks-with-suricata-and-wazuh-xdr/?utm_source=chatgpt.com)

**Suricata (documentação e gestão de regras)**

12. Open Information Security Foundation (OISF). **Suricata User Guide (8.0.2)**. Disponível em: [https://docs.suricata.io/](https://docs.suricata.io/?utm_source=chatgpt.com)

13. OISF. **Suricata 8.0.2 – Debian installation**. Disponível em: [https://docs.suricata.io/en/suricata-8.0.2/install/debian.html](https://docs.suricata.io/en/suricata-8.0.2/install/debian.html?utm_source=chatgpt.com)

14. OISF. **Suricata 8.0.2 – RPM installation**. Disponível em: <https://docs.suricata.io/en/suricata-8.0.2/install/rpm.html>

15. OISF. **Rule Management with suricata-update**. Disponível em: [https://docs.suricata.io/en/latest/rule-management/suricata-update.html](https://docs.suricata.io/en/latest/rule-management/suricata-update.html?utm_source=chatgpt.com)

16. Cloudspinx. **Install Suricata on Rocky Linux 8/AlmaLinux 8**. Disponível em: <https://cloudspinx.com/install-suricata-on-rocky-linux-8almalinux-8/>

**Ferramentas de teste**

17. Nmap Project. **Nmap Reference Guide (man page)**. Disponível em: <https://nmap.org/book/man.html>

18. Seidl, J. **GoldenEye (GitHub repository)**. Disponível em: <https://github.com/jseidl/GoldenEye>

19. OWASP. **Zed Attack Proxy (ZAP) – Getting Started**. Disponível em: [https://www.zaproxy.org/getting-started/](https://www.zaproxy.org/getting-started/?utm_source=chatgpt.com)

**Threat intelligence**

20. **VirusTotal site oficial**. Disponível em: <https://www.virustotal.com/>

**Comandos e manuais de suporte (Linux/Windows tooling usado no projeto)**

21. Linux Audit Project. **audit-userspace** (repositório oficial). Disponível em: [https://github.com/linux-audit/audit-userspace](https://github.com/linux-audit/audit-userspace?utm_source=chatgpt.com)

22. Microsoft Learn. **Get-WinEvent (Microsoft.PowerShell.Diagnostics)**. Disponível em: [https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent?view=powershell-7.5](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent?view=powershell-7.5&utm_source=chatgpt.com)

23. Microsoft Learn. **Appendix L: Events to Monitor**. Disponível em: [https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor?utm_source=chatgpt.com)

24. firewalld. **firewall-cmd (man page)**. Disponível em: [https://firewalld.org/documentation/man-pages/firewall-cmd.html](https://firewalld.org/documentation/man-pages/firewall-cmd.html?utm_source=chatgpt.com)

25. Nmap Project. **Nmap man page (pt_PT)**. Disponível em:

<https://nmap.org/man/pt_PT/index.html>

26. **Instalador Python para Windows**. Disponivel em:

<https://www.python.org/downloads/windows/>

27. PyInstaller. **Usage**. Disponível em: [https://pyinstaller.org/en/stable/usage.html](https://pyinstaller.org/en/stable/usage.html?utm_source=chatgpt.com)

--------------------------------------------------FIM-------------------------------------------------------------------------
