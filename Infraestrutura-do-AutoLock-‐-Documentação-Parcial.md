# Dia 1 — 15/05/2026

## Separação e Organização dos Equipamentos

No primeiro dia do projeto foi iniciada a separação dos equipamentos que seriam utilizados na infraestrutura do sistema AutoLock.

A principal atividade do dia foi localizar máquinas funcionais para cada etapa da infraestrutura, além da organização inicial dos dispositivos de rede e preparação dos sistemas operacionais que serão utilizados no ambiente.

Devido à limitação de equipamentos disponíveis, parte do tempo foi utilizada para testes de hardware e substituição de máquinas que apresentavam falhas de funcionamento.

---

## Notebooks dos Clientes

Inicialmente foram separados dois notebooks para serem utilizados como máquinas clientes da rede.

Durante os testes foi identificado que os primeiros notebooks selecionados apresentavam problemas de funcionamento, sendo necessário realizar diversas trocas até encontrar equipamentos operacionais.

Após algumas substituições, foram encontrados dois notebooks funcionais contendo o sistema operacional Windows 10 já instalado.

Apesar do desempenho limitado dos equipamentos, ambos ficaram aptos para utilização no projeto.

Os notebooks foram encontrados apenas no final do período, o que limitou o avanço das configurações neste primeiro dia.

---

## Criação do Pen-drive Bootável

Com um dos notebooks já funcionando, foi possível realizar a criação do pen-drive bootável utilizando o software Ventoy.

O pen-drive foi preparado contendo a imagem ISO do Windows Server 2025, que será utilizada posteriormente na instalação do servidor Windows do projeto.

---

## Máquina do Linux Firewall

A separação da máquina destinada ao servidor Linux Firewall apresentou dificuldades devido à grande quantidade de equipamentos indisponíveis ou com defeito.

Diversas máquinas foram testadas até que fosse encontrado um computador funcional capaz de atender às necessidades do projeto.

O equipamento foi localizado apenas no final do dia, impossibilitando a instalação imediata do Debian Linux.

Este computador será responsável pelo firewall da infraestrutura e utilizará duas placas de rede:

- uma interface para conexão com a internet
- uma interface para comunicação com a rede interna

---

## Máquina do Windows Server

A máquina destinada ao Windows Server foi encontrada em funcionamento e pronta para utilização.

Entretanto, a instalação do sistema operacional não pôde ser realizada imediatamente, pois ainda não havia um pen-drive bootável disponível no início do período.

Somente após a preparação do pen-drive com Windows Server 2025 foi possível deixar o ambiente pronto para as próximas etapas de instalação.

---

## Servidor Linux — MySQL e Tomcat

O computador destinado ao servidor Linux da aplicação apresentou bom funcionamento durante os testes realizados.

Neste equipamento foi realizada a instalação inicial do Debian Linux.

Devido ao tempo reduzido disponível no final do período, apenas a instalação do sistema operacional foi concluída neste primeiro dia.

Posteriormente, esta máquina será utilizada para:

- hospedagem da aplicação AutoLock
- servidor Apache Tomcat
- banco de dados MySQL

---

## Configuração do Roteador

O roteador D-Link Dual Band selecionado para o projeto apresentou funcionamento adequado durante os testes iniciais.

O equipamento já foi configurado para espalhar internet para os equipamentos por enquanto, mas sem o Access Point.

---

## Identificação dos Equipamentos

Para melhorar a organização da infraestrutura e facilitar a identificação dos dispositivos durante o desenvolvimento do projeto, foram adicionadas etiquetas de identificação nos equipamentos.

As etiquetas foram aplicadas em:

- computadores
- notebooks
- cabos de rede
- equipamentos da infraestrutura

Essa organização facilitará a manutenção e identificação física dos dispositivos durante a montagem do ambiente.

---

## Equipamentos Utilizados no Projeto

Até o momento, os equipamentos separados para utilização na infraestrutura são:

| Equipamento | Quantidade |
|---|---|
| Computadores | 3 |
| Notebooks | 2 |
| Monitores | 2 |
| Roteador D-Link Dual Band | 1 |
| Cabos de Rede | 6 |

---

## Estrutura Inicial Planejada

A infraestrutura inicial do projeto será composta por:

**Servidor Linux Firewall**
- Debian Linux
- duas placas de rede
- controle de acesso da rede
- comunicação WAN/LAN

**Servidor Linux Aplicação**
- Debian Linux
- Apache Tomcat
- MySQL
- hospedagem do sistema AutoLock

**Windows Server 2025**
- gerenciamento de serviços Windows
- suporte à infraestrutura corporativa

**Clientes da Rede**
- dois notebooks com Windows 10
- acesso ao sistema AutoLock

**Rede Wireless**
- roteador D-Link Dual Band
- funcionamento como Access Point

---

**Considerações do Primeiro Dia**

O primeiro dia do projeto foi focado principalmente na separação, testes e organização dos equipamentos necessários para a infraestrutura.

Devido à dificuldade em encontrar máquinas funcionais e ao tempo reduzido disponível no laboratório, poucas instalações foram concluídas neste primeiro momento.

Mesmo assim, foi possível:

- organizar os equipamentos
- identificar os dispositivos
- configurar o roteador
- instalar o Debian Linux em um servidor
- preparar o pen-drive bootável do Windows Server 2025

Essas etapas prepararam o ambiente para o avanço das configurações nos próximos dias do projeto.

---