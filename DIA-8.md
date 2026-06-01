# DIA 8 - Data: 26/05/2026

# 16. Objetivo do dia

O oitavo dia do projeto foi dedicado à continuidade da preparação da infraestrutura final, com foco na finalização dos materiais da apresentação técnica, implementação dos serviços web no Windows Server, tentativa de implantação do monitoramento da infraestrutura Linux e investigação da instabilidade de conectividade da rede.

---

**Organização da infraestrutura**

No início das atividades foi realizada novamente a organização física completa da infraestrutura.

Foram reorganizados:

- servidores;
- notebooks;
- switch;
- Access Point;
- cabeamento de rede;
- monitores.

Objetivos:

- preparar a infraestrutura para testes;
- manter organização física do ambiente;
- facilitar troubleshooting;
- permitir continuidade das implementações.

---

**Diagrama da infraestrutura**

Foi dada continuidade ao desenvolvimento do diagrama técnico da infraestrutura utilizando **Cisco Packet Tracer**.

Atividades realizadas:

- finalização da topologia lógica da rede;
- representação dos equipamentos da infraestrutura;
- organização visual dos componentes;
- validação do fluxo de conectividade.

Equipamentos representados:

- Linux Firewall;
- Windows Server;
- Linux Debian Aplicação;
- Switch;
- Access Point;
- notebooks clientes;
- internet.

Resultado:

- diagrama lógico concluído

Pendência:

- adaptação visual utilizando a planta física da empresa Synccode.

Objetivos:

- enriquecer a apresentação;
- facilitar explicação técnica;
- representar visualmente a arquitetura implementada.

---
<img width="699" height="539" alt="topologia" src="https://github.com/user-attachments/assets/98d300dd-9875-4df0-a5ae-596e5423e412" />

---

**Windows Server — Serviços Web**

Durante este dia, o Windows Server passou a ser utilizado também como servidor web.

Serviço utilizado:

- **IIS (Internet Information Services)**

Foram desenvolvidos e publicados dois websites.

---

**Site institucional da ConnectStar**

Foi criado e hospedado no Windows Server o site institucional da empresa ConnectStar.

Objetivos:

- representar a empresa prestadora de serviços;
- demonstrar funcionamento do servidor web;
- agregar valor visual à apresentação;
- demonstrar implementação prática de hospedagem web.

Resultado:

- site funcional

---

**Portal de abertura de chamados**

Também foi criado um segundo website simulando um portal corporativo de abertura de chamados técnicos.

Características:

- ambiente funcional;
- estrutura básica;
- conteúdo propositalmente incompleto.

Ao acessar o portal, é exibida no final a mensagem:

`Em construção`

Objetivo:

* representar expansão futura dos serviços da ConnectStar;
* demonstrar conceito de central de suporte corporativo.

Resultado:

- portal implementado

---

**Linux Debian Aplicação — Monitoramento**

Foi iniciada a tentativa de instalação da ferramenta **Netdata** no servidor Linux Debian de aplicação.

Servidor alvo:

* Linux Debian Aplicação (MySQL + Tomcat)

Objetivos do monitoramento:

* monitoramento em tempo real;
* uso de CPU;
* uso de memória;
* tráfego de rede;
* processos ativos;
* desempenho geral dos serviços.

Entretanto, a instalação não foi concluída.

Motivo:

* falhas persistentes na conectividade da rede.

---

**Problemas de conectividade**

Durante os testes, o servidor Linux Debian de aplicação apresentou dificuldades de comunicação com a rede.

Sintomas observados:

* dificuldade de conectividade;
* internet oscilando;
* perda intermitente da conexão;
* retorno temporário da conectividade.

Impactos:

* Netdata não concluído;
* atraso nas implementações;
* instabilidade geral da infraestrutura.

---

**Troubleshooting do Linux Firewall**

Foi realizada nova análise da instabilidade da conectividade.

Após investigação técnica, surgiu forte indício de falha de hardware na interface de rede do servidor Linux Firewall.

Hardware identificado:

`Realtek RTL8169`

Diagnóstico preliminar:

Possível defeito ou comportamento instável da placa de rede.

Impactos potenciais:

* perda intermitente de conectividade;
* interrupção no encaminhamento de tráfego;
* falhas no NAT;
* internet instável.

Possível ação corretiva:

* substituição da interface de rede.

Esse diagnóstico foi importante, pois indicou que a causa do problema pode estar relacionada ao hardware, e não apenas à configuração lógica da infraestrutura.

---

**17. Encerramento do dia**

Ao final do dia:

Concluído:

- infraestrutura reorganizada
- diagrama lógico da rede concluído
- site institucional da ConnectStar implementado
- portal de abertura de chamados implementado

Não concluído:

* instalação do Netdata;
* estabilização definitiva da conectividade;
* substituição da interface de rede.

---

**Impacto técnico do dia**

O oitavo dia representou avanço importante em:

* documentação visual da infraestrutura;
* implementação de serviços web;
* fortalecimento da apresentação técnica;
* diagnóstico aprofundado da falha de conectividade.

Mesmo com a instabilidade persistente, a infraestrutura evoluiu significativamente em funcionalidade e apresentação.

---