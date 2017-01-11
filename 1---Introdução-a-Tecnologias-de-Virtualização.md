# Introdução a Tecnologias de Virtualização

Docker é uma implementação das tecnologias de virtualização baseadas em containers.

## Mundo Pré-Virtualização
Cada máquina física só rodava um único sistema operacional

**Problemas**
- Alto custo
- Desperdício de recursos (CPU/memória)
- Tempo gasto para o deploy
- Dificuldade para migrar aplicações

## Hipervisores
Forma tradicional de virtualização.
Uma camada de virtualização que roda em cima do sistema operacional. Permite a instalação de múltiplas máquinas virtuais em uma única máquina física. Cada máquina virtual pode ter um sistema operacional e cada sistema operacional pode rodar diferentes aplicações.

**Ferramentas conhecidas**
- VMware
- VirtualBox

**Benefícios**
- Redução de custos
- Escalabilidade
    - Com as máquinas virtuais sendo enviadas para um ambiente em nuvem, caso haja necessidade de outras instâncias da mesma aplicação, não é necessário configurar servidores físicos.

**Limitações**
- Duplicação de recursos de kernel
    - Cada máquina virtual ainda exige um SO instalado
- Portabilidade da aplicação pode ficar comprometida
    - Embora melhorias estejam sendo realizadas, a portabilidade de VMs ainda se encontra em estágios iniciais

## Containers
Uma _container engine_ agnóstica ao hardware é instalada no sistema operacional de forma a permitir múltiplas _guest instances_. Cada instância é chamada de _container_. A aplicação e suas bibliotecas são instaladas em um container.

**Benefícios**
- Redução de custos
- Não há necessidade de criar um sistema operacional virtual inteiro. Ao invés disso, apenas os componentes necessários passam a fazer parte do _container_.
- Consome menos CPU, RAM e espaço de armazenamento que máquinas virtuais
- É possível ter mais containers funcionando em uma máquina física do que máquinas virtuais
- Maior velocidade no processo de deploy
    - Por conter apenas os componentes necessários, o tempo para a realização do deploy se torna muito menor comparado ao de uma VM
- Portabilidade
    - Por serem essencialmente independentes, os containers podem rodar em diferentes máquinas sem problemas de compatibilidade

## Hypervisor x Containers
A chave para entender a diferença entre os dois modelos é a replicação dos kernels. No modelo tradicional cada aplicação roda na sua pŕopria cópia do kernel. A virtualização ocorre no nível do hardware. No novo modelo, só há um kernel e este fornece diferentes binários para aplicações rodando em _containers_ isolados. Neste caso, a vitualização ocorre no nível do SO.

## Por que não rodar todas as aplicações em uma única VM
- Isolamento de tempo de execução
  - Ex: Como rodar duas diferentes aplicações Java com diferentes JREs? Em uma mesma VM, seria difícil conseguir fazer isso sem conflitos. Com o uso de containers, é possível isolar cada um dos ambientes.