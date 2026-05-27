# DIA 9 - Data: 27/05/2026

# 17. Objetivo do dia

O nono dia do projeto foi focado principalmente na identificação definitiva da causa da instabilidade da rede, reconfiguração do Access Point, continuidade da organização do ambiente Windows Server e finalização parcial do monitoramento da infraestrutura Linux.

---

**Organização da infraestrutura**

No início das atividades foi realizada novamente a montagem e organização dos equipamentos da infraestrutura.

Foram reorganizados:

- servidores;
- notebooks;
- switch;
- Access Point;
- cabeamento;
- monitores.

Objetivo:

- continuidade dos testes;
- reorganização física da infraestrutura;
- preparação para troubleshooting da conectividade.

---

**Diagnóstico da instabilidade da internet**

Durante os testes realizados anteriormente, a infraestrutura apresentava comportamento intermitente na conectividade.

Sintomas observados:

- internet funcionando temporariamente;
- perda repentina da conexão;
- retorno parcial da conectividade;
- instabilidade contínua.

Neste dia, surgiu forte suspeita de que o problema estivesse relacionado ao roteador utilizado como Access Point.

Para validação, foi decidido substituir temporariamente o equipamento.

Novo equipamento utilizado:

| Equipamento | Modelo |
|----------|--------|
| Roteador / Access Point | D-Link DIR-819 Dual Band |

Objetivo:

- verificar se a instabilidade era causada pelo roteador anterior.

---

**Teste sem o roteador**

Durante os testes, o roteador foi removido temporariamente da infraestrutura.

Resultado observado:

- internet estabilizada  
- conectividade funcionando corretamente  

Conclusão preliminar:

```
O problema de instabilidade estava relacionado ao roteador anterior.
````

Essa descoberta foi importante, pois confirmou que grande parte das falhas não estava relacionada ao Linux Firewall ou aos servidores, mas sim ao equipamento de rede wireless.

---

**Reconfiguração do Access Point**

Após a identificação do problema, iniciou-se nova configuração do Access Point utilizando o roteador D-Link DIR-819.

Atividades realizadas:

* redefinição das configurações;
* configuração do modo Access Point;
* integração à rede interna;
* testes de conectividade wireless.

Resultado:

- Access Point funcionando
- internet funcionando nos dispositivos

Entretanto, ainda foram identificadas limitações em alguns serviços de comunicação.

Problema restante:

* mensagens e determinados serviços não eram enviados corretamente pela rede wireless.

Mesmo assim, a navegação web e o acesso geral à internet estavam funcionando.

---

**Windows Server — pastas dos usuários**

No Windows Server foi iniciada a organização das pastas dos usuários do domínio.

Objetivo:

* separar arquivos por usuário;
* melhorar organização do ambiente;
* simular estrutura corporativa real;
* preparar compartilhamentos de rede.

Essa etapa complementa a estrutura do Active Directory implementada anteriormente.

Resultado:

- criação das pastas dos usuários iniciada

---

**Linux Aplicação — Netdata**

Foi concluída a instalação do Netdata no servidor Linux Debian de aplicação.

Servidor:

* Linux Debian MySQL + Tomcat

Resultado:

- Netdata instalado com sucesso

Objetivos do monitoramento:

* monitoramento em tempo real;
* uso de CPU;
* uso de memória;
* tráfego de rede;
* processos;
* desempenho geral do servidor.

---

**Linux Aplicação — MySQL Workbench e monitoramento**

Também foram realizados testes e verificações relacionados ao ambiente MySQL e ao monitoramento do servidor.

Ferramentas envolvidas:

* MySQL Workbench;
* Netdata.

Objetivo:

* validar funcionamento do banco de dados;
* verificar monitoramento do ambiente Linux;
* preparar infraestrutura para demonstração.

---

**Encerramento do dia**

Ao final do dia:

Concluído:

- identificação do roteador como causa da instabilidade
- substituição do roteador
- reconfiguração do Access Point
- internet estabilizada
- Netdata instalado no Linux Aplicação
- organização das pastas dos usuários iniciada

Pendências:

* corrigir falhas de envio de mensagens na rede wireless;
* validar completamente a estabilidade do novo Access Point;
* finalizar estrutura das pastas dos usuários.

---

**Impacto técnico do dia**

O nono dia representou um avanço importante no troubleshooting da infraestrutura.

Principais resultados:

* identificação definitiva da origem da instabilidade;
* estabilização parcial da conectividade;
* consolidação do monitoramento Linux;
* avanço na organização corporativa do Windows Server.

Esse dia aproximou significativamente a infraestrutura do cenário final esperado para apresentação do projeto.

---
