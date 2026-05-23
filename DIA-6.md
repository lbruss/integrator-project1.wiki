# DIA 6 - Data: 22/05/2026

# 12. Atividades realizadas

**12.1 Objetivo do dia**

O sexto dia do projeto foi dedicado à estabilização definitiva da infraestrutura de rede, com foco principal na correção do servidor Linux Firewall, restabelecimento da conectividade com internet e preparação para futuras ferramentas de monitoramento.

Também foi iniciada a elaboração da estrutura física da empresa cliente Synccode para fins documentacionais e apresentação do projeto.

---

**12.2 Organização inicial da infraestrutura**

No início das atividades, foi realizada novamente a organização física dos equipamentos da infraestrutura.

Foram executadas as seguintes atividades:

- reorganização dos dispositivos;
- reconexão dos equipamentos;
- integração de todos os dispositivos ao switch central;
- revisão do cabeamento físico.

Essa etapa foi necessária para reinício controlado dos testes da infraestrutura.

---

**12.3 Correção do servidor Linux Firewall**

O principal objetivo técnico do dia foi solucionar definitivamente a falha do servidor Linux Firewall, que até então apresentava instabilidade severa de conectividade.

Problemas observados anteriormente:

- internet intermitente;
- falha total de conectividade;
- clientes sem acesso externo;
- Windows Server sem navegação;
- notebooks sem resolução funcional.

Como medida corretiva, foi realizada nova reinstalação completa do Debian Linux no servidor firewall.

Objetivo da reinstalação:

- eliminar possíveis inconsistências anteriores;
- reaplicar a configuração do zero;
- validar interfaces de rede corretamente;
- reconstruir ambiente de NAT e roteamento.

---

**12.4 Reconfiguração do Linux Firewall**

Após a reinstalação, iniciou-se nova configuração do servidor firewall.

Serviços configurados:

- DNSMasq
- NAT
- roteamento
- gateway
- interfaces de rede

Configuração lógica:

| Função | Configuração |
|------|--------------|
| Gateway principal | 192.168.0.1 |
| NAT | Ativo |
| DNSMasq | Configurado |
| Encaminhamento de pacotes | Ativo |

Inicialmente, mesmo após configuração, a conectividade ainda não funcionava.

Sintoma observado:

- estações não identificavam acesso à internet;
- Windows Server permanecia sem conectividade externa;
- clientes sem navegação.

---

**12.5 Diagnóstico da causa da falha**

Durante a investigação, foi identificado um detalhe crítico na conectividade física do servidor firewall.

Configuração inicialmente utilizada:

- interface de rede adicional recebendo conexão WAN;
- interface onboard (placa-mãe) conectada ao switch.

Foi identificado que essa disposição de interfaces estava impactando o funcionamento esperado do firewall.

Esse comportamento reforçou a necessidade de revisão completa da configuração física e lógica das interfaces de rede.

Esse foi um ponto crítico do troubleshooting da infraestrutura.

---

**12.6 Correção definitiva da conectividade**

Após ajustes na reinstalação e reconfiguração das interfaces, a conectividade foi finalmente restabelecida com sucesso.

Resultado:

- internet funcional na infraestrutura  
- firewall transmitindo corretamente  
- gateway operacional  
- comunicação entre rede interna e externa restabelecida  

Esse foi um marco importante no projeto, pois o Linux Firewall passou a operar conforme esperado.

---

**12.7 Planejamento de monitoramento da infraestrutura**

Também foi definido o uso da ferramenta **Netdata** para monitoramento dos servidores Linux.

Planejamento:

Instalação em:

- servidor Linux Firewall;
- servidor Linux de aplicação (MySQL + Tomcat).

Objetivos do Netdata:

- monitoramento em tempo real;
- uso de CPU;
- uso de memória;
- tráfego de rede;
- processos;
- desempenho geral dos servidores.

Entretanto, a instalação não foi concluída neste dia.

Motivo:

- indisponibilidade de internet durante parte significativa do troubleshooting.

---

**12.8 Estrutura física da empresa cliente**

Durante as atividades também foi desenvolvida a planta física da empresa cliente **Synccode**.

Essa estrutura será incorporada à documentação final para contextualização do ambiente empresarial atendido.

Ambientes representados:

- sala Windows Server;
- sala Linux Server;
- sala de redes / roteadores;
- sala de documentação;
- suporte técnico;
- help desk;
- sala de reunião;
- recepção;
- backup / storage;
- monitoramento;
- área de desenvolvimento;
- rack técnico.

Esse material fortalece a apresentação do projeto ao aproximar a infraestrutura de um cenário corporativo real.

---

<img width="1431" height="787" alt="synccode" src="https://github.com/user-attachments/assets/ef5d830d-d1fb-4e48-b265-9bcddc8d0748" />

---

# 13. Conclusão do Dia 6

O sexto dia foi um dos mais importantes tecnicamente, pois concentrou o troubleshooting crítico da infraestrutura.

Resultados obtidos:

- reorganização física da infraestrutura  
- reinstalação do Linux Firewall  
- reconfiguração do DNSMasq  
- reconfiguração do NAT  
- correção das interfaces de rede  
- internet restaurada  
- conectividade funcional entre rede interna e externa  
- planejamento do monitoramento com Netdata  
- criação da planta física da empresa cliente  

Pendências:

- instalação do Netdata;
- validação completa do monitoramento;
- testes adicionais de estabilidade.

A estabilização do firewall representou um avanço decisivo para continuidade do projeto.

---