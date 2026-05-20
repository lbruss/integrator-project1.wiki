# DIA 4 - Data: 20/05/2026

# 8. Atividades realizadas — Dia 4

**8.1 Objetivo do dia**

O quarto dia do projeto foi dedicado à consolidação da infraestrutura física e lógica da rede, incluindo:

- reorganização completa dos equipamentos;
- integração dos dispositivos por meio de switch dedicado;
- substituição do roteador da infraestrutura;
- configuração do novo Access Point;
- continuidade da configuração do Linux Firewall;
- finalização da instalação do servidor Linux de aplicação.

---

**8.2 Reorganização física da infraestrutura**

No início das atividades foi realizada a reorganização física completa dos equipamentos da infraestrutura.

Todos os dispositivos foram reposicionados para facilitar:

- conectividade física;
- gerenciamento da rede;
- organização do ambiente;
- integração entre os servidores.

Além disso, foi incorporado à infraestrutura um **switch dedicado**, permitindo interligação centralizada entre os equipamentos.

Função do switch:

- conectar servidores;
- conectar notebooks;
- conectar Access Point;
- centralizar tráfego interno da rede.

Essa alteração aproximou a infraestrutura do cenário final planejado para apresentação do projeto.

---

**8.3 Substituição do roteador**

Durante os testes, foi identificado comportamento inadequado no roteador anteriormente utilizado.

Problemas observados:

- falhas de conectividade;
- instabilidade operacional;
- impossibilidade de utilização adequada como ponto de acesso.

Como medida corretiva, foi realizada a substituição do equipamento.

Novo equipamento utilizado:

| Equipamento | Modelo |
|----------|--------|
| Roteador / Access Point | D-Link Wi-Fi Gigabit AC1300 MU-MIMO |

Após a substituição, iniciou-se nova configuração da infraestrutura wireless.

- IP do roteador alterado de **192.168.0.1** para **192.168.0.2**

---

**8.4 Configuração do Access Point**

O novo roteador foi configurado para operação exclusivamente como **Access Point.

Configurações aplicadas:

- desativação de roteamento principal;
- operação em modo bridge / ponto de acesso;
- integração com a rede interna existente;
- utilização apenas para conectividade wireless.

Objetivo:

Permitir acesso Wi-Fi aos dispositivos clientes sem interferir na distribuição de serviços centrais da rede.

---

**8.5 Continuidade da configuração do Linux Firewall**

A configuração do servidor Linux Debian Firewall foi retomada.

Configuração aplicada:

| Função | Configuração |
|------|--------------|
| Gateway da rede | 192.168.0.1 |
| Interface LAN | Configurada |
| NAT | Configurado |
| DNSMasq | Instalado e configurado |

O servidor passou a atuar como gateway principal da rede interna.

Objetivo funcional:

- receber tráfego externo;
- realizar NAT;
- encaminhar pacotes;
- distribuir conectividade para rede interna.

---

**8.6 Funcionamento parcial da internet**

Durante os testes, a conectividade chegou a funcionar temporariamente.

Resultado observado:

- internet inicialmente funcional  
- perda de conectividade após período de uso  

Comportamento identificado:

- o firewall transmitia internet por determinado período;
- posteriormente o tráfego era interrompido;
- a conectividade não se mantinha estável.

Esse comportamento indicou instabilidade operacional ainda não identificada.

---

**8.7 Problemas de conectividade wireless**

Mesmo com o novo roteador configurado, persistiram falhas de conectividade Wi-Fi.

Problema observado:

- impossibilidade de conexão estável ao Wi-Fi do Access Point.

Possíveis fatores investigados futuramente:

- conflito DHCP;
- configuração incorreta do modo Access Point;
- gateway inconsistente;
- problema no Linux Firewall;
- conflito entre DNSMasq e DHCP do Windows Server;
- falhas físicas de rede.

A causa definitiva ainda não havia sido determinada ao final do dia.

---

**8.8 Finalização do servidor Linux de aplicação**

O servidor Linux Debian destinado à aplicação AutoLock foi finalmente preparado com os componentes corretos.

Softwares instalados:

| Software | Versão |
|--------|--------|
| Java | 25.0.1 |
| MySQL | 8.4.9 |
| Apache Tomcat | 11.0.22 |

Esse servidor será responsável por:

- hospedagem da aplicação backend AutoLock;
- execução Java;
- integração com banco de dados;
- suporte à API da aplicação.

Com isso, o ambiente de aplicação ficou tecnicamente preparado.

---

# 9. Conclusão do Dia 4

O quarto dia representou avanço importante na montagem definitiva da infraestrutura.

Resultados obtidos:

- reorganização física dos equipamentos  
- integração com switch dedicado  
- substituição do roteador defeituoso  
- novo Access Point configurado  
- Linux Firewall parcialmente operacional  
- NAT configurado  
- DNSMasq configurado  
- servidor Linux de aplicação finalizado  
- Java instalado  
- MySQL instalado  
- Apache Tomcat instalado  

Pendências identificadas:

- instabilidade no Linux Firewall;
- interrupção da conectividade após período de uso;
- falhas no acesso Wi-Fi;
- validação definitiva da infraestrutura.

Apesar das dificuldades técnicas, a infraestrutura já se aproxima significativamente do cenário final do projeto.

---