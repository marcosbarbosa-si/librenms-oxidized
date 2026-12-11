# Monitoramento de switches HP/HPE com LibreNMS e Oxidized

O LibreNMS e o Oxidized são ferramentas de código aberto. Neste piloto, o LibreNMS acompanha a disponibilidade dos switches, o tráfego e os erros por porta. O Oxidized lê a configuração por SSH e guarda as versões em Git. Quando um link cai, a equipe pode consultar o gráfico da porta, os eventos do switch e as diferenças entre configurações no mesmo painel.

## Como funciona

```mermaid
flowchart LR
    L[LibreNMS] -->|Consulta SNMP · UDP 161| S[Switches HP/HPE]
    S -->|Eventos syslog · UDP 514| L
    O[Oxidized] -->|Obtém inventário pela API| L
    O -->|Lê configurações por SSH · TCP 22| S
    O -->|Salva versões| G[(Git local)]
    L -->|Consulta histórico pela API| O
    E[Equipe de redes] -->|Consulta portas, eventos e configurações| L
```

O LibreNMS fornece o inventário ao Oxidized. Para cada switch, o Oxidized usa uma conta de coleta para ler a configuração e cria uma versão quando detecta uma diferença. Na aba **Configs**, a equipe compara revisões. Na aba **Syslog**, consulta os eventos que o equipamento enviou. [Integração com Oxidized](https://docs.librenms.org/Extensions/Oxidized/) · [Recepção de syslog](https://docs.librenms.org/Extensions/Syslog/)

## Que perguntas o painel responde?

| Pergunta | Onde consultar |
|---|---|
| Quando a porta caiu ou começou a apresentar erros? | Estado, gráficos e eventos da interface no LibreNMS. |
| A VLAN da porta mudou? | Diferença entre duas versões na aba **Configs**. O intervalo entre as coletas delimita a janela da alteração. |
| Quem entrou no switch? | Eventos de autenticação enviados por syslog, conforme o firmware e a configuração do equipamento. |
| Quem executou um comando específico? | Um registro administrativo que associe usuário e comando. Dependendo do modelo, isso exige *command accounting* via TACACS+. |

O autor do commit no Git é a conta do coletor. Para atribuir a mudança a uma pessoa, é preciso consultar os eventos administrativos do switch. Um comando de consulta como `display version` também pode exigir auditoria própria, pois não altera a configuração.

## Como validar o piloto

A VM Ubuntu 24.04 LTS foi criada no Multipass. A implantação proposta usa Docker Compose. A instalação dos serviços e a coleta nos switches ainda precisam de validação.

1. **Monitoramento.** Cadastre um HP 5120 EI por SNMP de leitura. Confira se o LibreNMS identifica as interfaces e atualiza os gráficos. [Compose oficial do LibreNMS](https://github.com/librenms/docker/tree/master/examples/compose)
2. **Backup.** Valide que a conta SSH consegue ler a configuração. Configure o Oxidized com o inventário da API do LibreNMS e a saída Git. Verifique se a primeira coleta contém interfaces e VLANs. [Oxidized em Docker](https://github.com/ytti/oxidized/blob/master/docs/Docker.md)
3. **Histórico.** Em uma porta de teste, altere a descrição com uma conta individual. Faça uma nova coleta, confira a diferença na aba **Configs** e restaure a descrição original.
4. **Eventos.** Envie o syslog ao endereço da VM acessível pela rede de gerenciamento. Faça login no switch e confira quais campos aparecem na aba **Syslog**.
5. **Cobertura por modelo.** Repita o teste em um OfficeConnect 1950 e confira as permissões de leitura da CLI no firmware instalado. Valide também as famílias 5800 e FlexFabric 5940 antes de ampliar a coleta. [Modelo Comware do Oxidized](https://github.com/ytti/oxidized/blob/master/lib/oxidized/model/comware.rb)

## Projetos de código aberto

- **LibreNMS** fornece a descoberta dos equipamentos, as métricas, os alertas e o painel web. [Repositório do LibreNMS](https://github.com/librenms/librenms)
- **Oxidized** automatiza a coleta e o versionamento das configurações de rede. [Repositório do Oxidized](https://github.com/ytti/oxidized)
