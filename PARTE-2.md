# 10. Desenvolvimento do Projeto

## Dia 1 — 15/05/2026

### Início do Projeto

O primeiro dia foi dedicado à busca e preparação dos equipamentos que seriam utilizados durante o desenvolvimento da infraestrutura.

Inicialmente foram selecionados notebooks para utilização como estações de trabalho. Alguns equipamentos apresentaram defeitos e precisaram ser substituídos até que fossem encontrados dois notebooks funcionais com Windows 10 instalado.

Como os equipamentos foram encontrados apenas no final do período, poucas configurações puderam ser realizadas.

---

### Preparação do Windows Server

Foi localizado o computador destinado ao Windows Server.

Como ainda não existia mídia de instalação disponível, foi criado um pendrive bootável utilizando:

* Ventoy;
* ISO do Windows Server 2025.

---

### Linux Firewall

Também foi identificado o equipamento que seria utilizado como Linux Firewall.

Após diversos testes em máquinas disponíveis, foi encontrado um equipamento funcional.

Devido ao tempo disponível, o Debian ainda não foi instalado nesse dia.

---

### Linux Aplicação

Foi realizada apenas a instalação inicial do Debian Linux no servidor destinado ao MySQL e Apache Tomcat.

---

### Organização Física

Todos os equipamentos receberam identificação através de etiquetas.

Foram identificados:

* servidores;
* notebooks;
* roteador;
* cabos de rede.

Essa prática facilitou a organização da infraestrutura durante o restante do projeto.

---

## Dia 2 — 18/05/2026

### Preparação dos Notebooks

Os notebooks receberam os softwares necessários para o projeto.

Softwares instalados:

| Software        | Versão |
| --------------- | ------ |
| Java            | 25.0.1 |
| Eclipse         | 4.37.0 |
| XAMPP           | 3.3.0  |
| MySQL Workbench | 8.0.45 |

Durante o processo, um notebook apresentou defeito e precisou ser substituído.

---

### Windows Server

O pendrive criado anteriormente apresentou problemas.

Foi necessário criar uma nova mídia de instalação utilizando:

* Rufus;
* Windows Server 2025.

---

### Linux Firewall

Foi identificada falha relacionada ao DNSMasq.

Como solução, foi realizada uma reinstalação completa do sistema.

Após a reinstalação foram configurados:

* NAT;
* DNSMasq;
* Firewall;
* Gateway.

Endereço configurado:

```text
192.168.0.1
```

Ao final do dia o servidor já conseguia transmitir acesso à internet.

---

### Linux Aplicação

Foi identificado que versões incorretas dos softwares haviam sido instaladas.

Por esse motivo ficou definido que o ambiente seria reinstalado posteriormente.

---

## Dia 3 — 19/05/2026

### Problemas Iniciais

No início do dia houve dificuldade na conectividade do firewall devido a problemas no roteador.

Foi realizado um reset no equipamento para continuidade dos trabalhos.

---

### Instalação do Windows Server

Foi concluída a instalação do Windows Server 2025.

Serviços instalados:

* Active Directory;
* DNS;
* DHCP.

---

### Configuração da Rede

IP do servidor:

```text
192.168.0.10
```

Configuração DHCP:

| Configuração | Valor         |
| ------------ | ------------- |
| Início       | 192.168.0.50  |
| Fim          | 192.168.0.200 |
| Gateway      | 192.168.0.1   |
| DNS          | 192.168.0.10  |

---

### Domínio

Foi criado o domínio:

```text
auto.tec
```

---

### Testes

Foi realizado teste de resolução de nomes utilizando:

```bash
ping auto.tec
```

Resultado:

✅ Funcionando corretamente.

---

### Linux Aplicação

Foram instalados:

* Java 25.0.1;
* Apache Tomcat.

O MySQL ainda permaneceu pendente.

---

## Dia 4 — 20/05/2026

### Organização da Infraestrutura

Foi realizada a reorganização dos equipamentos e adicionado um switch para centralização da rede.

---

### Troca do Roteador

O roteador utilizado inicialmente apresentou falhas.

Foi substituído por:

```text
D-Link Wi-Fi Gigabit AC1300 MU-MIMO
```

Configurado como Access Point.

---

### Linux Firewall

Foram configurados:

* NAT;
* DNSMasq;
* Gateway.

Entretanto a internet apresentava comportamento instável.

Sintoma:

* funcionava por alguns minutos;
* depois parava completamente.

---

### Linux Aplicação

Instalações concluídas:

| Serviço | Versão  |
| ------- | ------- |
| Java    | 25.0.1  |
| MySQL   | 8.4.9   |
| Tomcat  | 11.0.22 |

---

### Problemas Encontrados

* Internet instável;
* Wi-Fi não conectava corretamente;
* dificuldades de comunicação na rede.

---

## Dia 5 — 21/05/2026

### Active Directory

Foi criada a Unidade Organizacional:

```text
AutoLock
```

---

### Usuários

Foram criados os usuários:

* Convidado1
* Convidado2

---

### Integração ao Domínio

Os dois notebooks foram adicionados ao domínio:

```text
auto.tec
```

Testes realizados:

* Notebook 1 → Convidado1
* Notebook 2 → Convidado2

Resultado:

✅ Login funcional.

---

### Access Point

O endereço IP foi alterado para:

```text
192.168.0.2
```

---

### Problema de DNS

Durante os testes foi identificado que os dispositivos recebiam conectividade, porém não conseguiam navegar na internet.

Diagnóstico inicial:

* possível falha de DNS.

A correção ficou pendente para o próximo dia.

---

## Dia 6 — 22/05/2026

### Reinstalação do Firewall

Como os problemas persistiam, foi realizada nova reinstalação do Linux Firewall.

---

### Planejamento de Monitoramento

Foi definido o uso do Netdata para monitoramento dos servidores.

Servidores previstos:

* Linux Firewall;
* Linux MySQL/Tomcat.

---

### Desenvolvimento da Planta

Também foi iniciada a criação da planta física da empresa Synccode para utilização na apresentação.

---

### Problema de Rede

Mesmo após as configurações, os dispositivos não conseguiam acessar a internet.

Após diversos testes foi identificado um detalhe importante:

As interfaces de rede estavam sendo utilizadas em posições inadequadas.

---

### Correção

Após nova configuração das placas de rede, NAT e DNSMasq:

✅ Internet funcionando.

---

### Situação ao Final do Dia 6

Concluído:

* Linux Firewall funcional;
* NAT configurado;
* DNSMasq configurado;
* Gateway operacional;
* Internet funcionando.

Pendente:

* Instalação do Netdata;
* Continuação da infraestrutura corporativa.

---