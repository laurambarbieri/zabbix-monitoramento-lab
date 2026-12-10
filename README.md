# Monitoramento de Infraestrutura com Zabbix

![Zabbix](https://img.shields.io/badge/Zabbix-7.0_LTS-D40000?style=flat-square)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-monitorado-009639?style=flat-square&logo=nginx&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-laborat%C3%B3rio-183A61?style=flat-square&logo=virtualbox&logoColor=white)

Laboratório prático de **Gerenciamento de Redes de Computadores**: implantação de um servidor Zabbix e monitoramento de um host Linux com Nginx, incluindo item e trigger personalizados, dashboard e testes de falha para validar os alertas.

> Todo o laboratório foi executado em ambiente virtualizado e isolado, com máquinas próprias.

📄 **Relatório completo em PDF:** [relatorio/Relatorio_Zabbix.pdf](relatorio/Relatorio_Zabbix.pdf)

---

## Resumo

| | |
|---|---|
| **Objetivo** | Implantar o Zabbix Appliance, monitorar um servidor web Linux e validar alertas em cenários de falha |
| **Resultado** | Host monitorado com status ZBX verde, trigger de indisponibilidade do Nginx funcionando (disparo e resolução automática) e dashboard com CPU, memória, problemas ativos e disponibilidade |
| **Testes** | Parada do serviço Nginx e estresse de CPU com a ferramenta `stress` |

## Tecnologias

| Componente | Detalhe |
|---|---|
| Hipervisor | VirtualBox |
| VM 1 – Servidor de monitoramento | Zabbix Appliance 7.0 (`192.168.5.14`) |
| VM 2 – Host monitorado | Ubuntu Server com Nginx (`192.168.5.13`) |
| Coleta | Zabbix Agent (modo passivo, porta TCP 10050) |
| Template | Linux by Zabbix agent |
| Rede | Modo bridge, `192.168.5.0/24` |

## Topologia

![Topologia do laboratório](imagens/00-topologia.png)

| Origem | Destino | Porta | Finalidade |
|---|---|---|---|
| PC hospedeiro | VM 1 | TCP 80 | Acesso à interface web do Zabbix |
| VM 1 (Zabbix Server) | VM 2 | TCP 10050 | Consulta ao Zabbix Agent (passivo) |
| VM 1 (Zabbix Server) | VM 2 | TCP 80 | Verificação do serviço Nginx |

---

## Passo a passo

### 1. Implantação e rede

O appliance do Zabbix e a VM Ubuntu foram importados/criados no VirtualBox e colocados na mesma rede. A conectividade foi validada com `ip a` e `ping`, e o acesso à interface web foi feito pelo navegador do computador hospedeiro.

![VMs no VirtualBox](imagens/01-vms-no-virtualbox.png)
*Figura 1 – Zabbix Appliance 7.0.32 e VM Ubuntu no VirtualBox.*

![IP da VM 1](imagens/02-ip-vm1.png)
*Figura 2 – Endereço IP da VM 1 (Zabbix Server): 192.168.5.14.*

![Ping da VM 2 para a VM 1](imagens/03-ping-vm2-para-vm1.png)
*Figura 3 – Teste de conectividade da VM 2 para a VM 1.*

![Dashboard inicial do Zabbix](imagens/04-zabbix-dashboard-inicial.png)
*Figura 4 – Interface web do Zabbix acessível a partir do hospedeiro.*

Após o primeiro login com as credenciais padrão, a **senha do usuário Admin foi alterada**, seguindo boas práticas de segurança.

![Alteração da senha do Admin](imagens/05-alteracao-senha-admin.png)
*Figura 5 – Alteração da senha padrão do usuário Admin.*

### 2. Preparação do host alvo (VM 2)

Instalação do Nginx e do Zabbix Agent:

```bash
sudo apt update && sudo apt install nginx -y
systemctl status nginx
sudo apt install zabbix-agent -y
```

![Instalação do Nginx](imagens/06-instalacao-nginx.png)
*Figura 6 – Instalação do Nginx.*

![Nginx ativo e instalação do agente](imagens/07-status-nginx-e-instalacao-agente.png)
*Figura 7 – Nginx em execução (`active (running)`) e instalação do Zabbix Agent.*

Configuração do agente em `/etc/zabbix/zabbix_agentd.conf`:

```ini
Server=192.168.5.14
ServerActive=192.168.5.14
Hostname=Servidor-Web-Lab
```

Reinício do serviço, habilitação na inicialização e liberação da porta do agente no firewall:

```bash
sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent
sudo ufw allow 10050/tcp
```

![Configuração do agente](imagens/08-configuracao-agente.png)
*Figura 8 – Edição da configuração, reinício do agente e regra de firewall.*

### 3. Cadastro do host no Zabbix

Em **Data collection > Hosts > Create host**, o host foi cadastrado com o nome `Servidor-Web-Lab` (idêntico ao `Hostname` do agente), template **Linux by Zabbix agent**, grupo `Servidores-Lab` e interface Agent apontando para `192.168.5.13:10050`.

![Cadastro do host](imagens/09-cadastro-host.png)
*Figura 9 – Formulário de cadastro do host.*

![Host com ZBX verde](imagens/10-host-zbx-verde.png)
*Figura 10 – Lista de hosts com o status **ZBX em verde**, indicando comunicação bem-sucedida com o agente.*

### 4. Item e trigger personalizados

Para monitorar o serviço web, foi criado um item que verifica se a porta 80 responde, e uma trigger que dispara quando o serviço fica indisponível.

| Elemento | Configuração |
|---|---|
| **Item** | Nome: `Nginx porta 80` · Tipo: Zabbix agent · Key: `net.tcp.service[http,,80]` · Intervalo: 30s |
| **Trigger** | Nome: `Serviço Web (Nginx) indisponível em {HOST.NAME}` · Severidade: **High** |
| **Expressão** | `last(/Servidor-Web-Lab/net.tcp.service[http,,80])=0` |

![Item personalizado](imagens/11-item-nginx.png)
*Figura 11 – Item personalizado para verificação da porta 80.*

![Trigger personalizada](imagens/12-trigger-nginx.png)
*Figura 12 – Trigger de indisponibilidade do Nginx (severidade High).*

### 5. Dashboard e simulação de falhas

Foi criado o dashboard **Painel de Monitoramento - Lab** com quatro widgets: utilização de CPU, utilização de memória, lista de problemas ativos e disponibilidade do host.

![Dashboard de monitoramento](imagens/13-dashboard-monitoramento.png)
*Figura 13 – Dashboard sem problemas ativos.*

#### Teste 1 – Indisponibilidade do serviço

```bash
sudo systemctl stop nginx     # a trigger dispara
sudo systemctl start nginx    # o problema é resolvido automaticamente
```

![Alerta ativo](imagens/14-alerta-nginx-ativo.png)
*Figura 14 – Alerta “Serviço Web (Nginx) indisponível” ativo no painel de problemas.*

![Alerta resolvido](imagens/15-alerta-resolvido.png)
*Figura 15 – Após reiniciar o Nginx, o problema aparece como **RESOLVED**.*

#### Teste 2 – Estresse de CPU

```bash
stress --cpu 2 --timeout 120
```

![Comando stress](imagens/16-comando-stress.png)
*Figura 16 – Execução do teste de carga na VM 2.*

![Pico de CPU](imagens/17-pico-cpu-stress.png)
*Figura 17 – Pico de utilização de CPU registrado no gráfico do Zabbix durante o teste.*

---

## Resultados

| Verificação | Resultado |
|---|---|
| Comunicação entre as VMs e acesso à interface web | ✅ Funcional |
| Senha padrão do Admin alterada | ✅ Concluído |
| Host cadastrado com template e status ZBX verde | ✅ Concluído |
| Item e trigger personalizados para o Nginx | ✅ Alerta disparou ao parar o serviço e foi resolvido ao reiniciá-lo |
| Dashboard com 4 widgets | ✅ Concluído |
| Teste de estresse de CPU | ✅ Pico visível no gráfico |

## Questões de reflexão

**Qual é a diferença prática entre o monitoramento passivo e ativo no Zabbix Agent?**

No modo passivo, o Zabbix Server abre a conexão e pergunta o valor ao agente (porta 10050), então o servidor controla quando coletar. No modo ativo, é o agente que pergunta ao servidor quais itens coletar e envia os dados por conta própria (porta 10051 do servidor). Na prática, o ativo é melhor quando o agente está atrás de firewall ou NAT e o servidor não consegue alcançá-lo, e reduz a carga no servidor. O passivo é mais simples de configurar e é o que usamos neste laboratório.

**Em um ambiente corporativo real com centenas de roteadores e switches, por que o protocolo SNMP costuma ser utilizado no lugar do Zabbix Agent?**

Roteadores e switches rodam firmwares fechados, onde não dá para instalar o Zabbix Agent. Como o SNMP já vem embutido nesses equipamentos e é um padrão da indústria, o Zabbix consegue coletar dados de centenas de dispositivos de fabricantes diferentes sem instalar nada neles. Isso também reduz o trabalho de manutenção e o consumo de recursos desses equipamentos.

## O que este projeto demonstra

- Implantação e configuração de uma plataforma de monitoramento (Zabbix)
- Instalação e configuração de agente de monitoramento em Linux
- Criação de itens, triggers e dashboards
- Validação de alertas por meio de simulação de falhas (serviço fora do ar e carga de CPU)
- Documentação técnica de laboratório

## Estrutura do repositório

```
zabbix-monitoramento-lab/
├── README.md
├── relatorio/
│   └── Relatorio_Zabbix.pdf
└── imagens/
```

## Autora

**Laura Martins Barbieri**
Estudante de Segurança da Informação · Fatec São Caetano do Sul

<!-- Adicione aqui o link do seu LinkedIn -->
