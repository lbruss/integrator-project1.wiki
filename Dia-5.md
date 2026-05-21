# DIA 5 - Data: 21/05/2026

# 10. Atividades realizadas 

---

**10.1 Objetivo do dia**

O quinto dia do projeto foi focado na consolidação da infraestrutura corporativa Microsoft, incluindo:

- reorganização física dos equipamentos;
- integração dos notebooks ao domínio corporativo;
- criação da estrutura organizacional no Active Directory;
- criação de contas de usuários;
- autenticação centralizada nos clientes;
- testes de conectividade com internet.

---

**10.2 Reorganização da infraestrutura**

No início das atividades, foi realizada nova reorganização física da infraestrutura para garantir melhor disposição dos equipamentos e estabilidade nas conexões.

Foram remontados:

- servidores;
- notebooks clientes;
- switch;
- Access Point;
- cabeamento de rede.

Essa etapa foi necessária para continuidade dos testes operacionais.

---

**10.3 Ajuste documentacional do Access Point**

Correção importante identificada durante a documentação:

No dia anterior, durante a configuração do roteador utilizado como Access Point, foi definido endereço IP fixo para gerenciamento do equipamento.

Configuração:

| Equipamento | IP |
|----------|------|
| Access Point D-Link | 192.168.0.2 |

Essa configuração permite:

- gerenciamento administrativo do equipamento;
- separação lógica entre gateway e Access Point;
- prevenção de conflito de endereçamento.

Distribuição atual da infraestrutura:

| Equipamento | Endereço IP |
|----------|--------------|
| Linux Firewall (Gateway) | 192.168.0.1 |
| Access Point | 192.168.0.2 |
| Windows Server | 192.168.0.10 |

---

**10.4 Estrutura do Active Directory**

No Windows Server foi iniciada a organização lógica do domínio corporativo.

Foi criada uma **Unidade Organizacional (OU)** com o nome:

`AutoLock`

Objetivo da OU:

organização administrativa dos recursos;

separação lógica dos usuários do projeto;

melhor gerenciamento do domínio;

aplicação futura de políticas administrativas.

---

**10.5 Criação de usuários corporativos**

Dentro da estrutura organizacional criada, foram cadastrados dois usuários de domínio:

| Usuário |
|---------|
| Convidado1 |
| Convidado2 |


Essas contas foram criadas para simular autenticação corporativa real no ambiente da empresa Synccode.

Finalidade:

- login centralizado;
- autenticação via Active Directory;
- testes de integração com domínio;
- validação da infraestrutura corporativa.

---

**10.6 Integração dos notebooks ao domínio**

Os dois notebooks clientes foram adicionados com sucesso ao domínio corporativo:

`auto.tec`

Esse processo permitiu integração entre os dispositivos clientes e o ambiente Windows Server.

Após a associação ao domínio:

- um notebook foi autenticado com Convidado1;

- outro notebook foi autenticado com Convidado2.

Resultado:

- notebooks integrados ao domínio
- autenticação centralizada funcional
- comunicação com Active Directory validada

---

**10.7 Testes de conectividade com internet**

Após a integração dos clientes ao domínio, foram realizados testes de acesso à internet nas estações de trabalho e no Windows Server.

Resultado observado:

- os dispositivos indicavam conexão de rede ativa;
- havia comunicação física com a infraestrutura;
- porém a navegação web não funcionava.

Sintoma identificado:

- páginas não carregavam;
- pesquisas não retornavam resultados;
- erro relacionado à resolução DNS.

Comportamento observado:

- Rede conectada, porém sem navegação funcional.

Diagnóstico preliminar:

Possível falha em:

- resolução DNS;
- encaminhamento do gateway;
- integração entre firewall Linux e DNS do Windows Server;
- NAT;
- configuração do DNSMasq;
- regras de firewall.

A investigação foi adiada para o próximo dia.

---

# 11. Conclusão do Dia 5

O quinto dia representou avanço importante na consolidação da infraestrutura corporativa.

Resultados obtidos:

- infraestrutura reorganizada
- IP administrativo do Access Point documentado
- Unidade Organizacional AutoLock criada
- usuários corporativos criados
- notebooks integrados ao domínio auto.tec
- autenticação com Active Directory funcionando
- login com usuários de domínio validado

Pendências:

- correção do problema de DNS;
- restauração do acesso completo à internet;
- validação da comunicação externa da infraestrutura.

Apesar da falha de conectividade externa, a estrutura interna do ambiente Microsoft foi configurada com sucesso.

---