# Arquitetura cliente-servidor

O Docker utiliza uma arquitetura cliente-servidor em que o _Daemon_ é o servidor. O usuário não interage diretamente com o _Daemon_, mas sim com o cliente Docker. O cliente Docker é a interface primária de uso do Docker. Ele recebe comandos do usuário e se comunica com o Docker _Deamon_.

Há dois tipos de cliente Docker: _command line_ e o _Kitematic_ (um cliente Docker com interface gráfica).

O _Deamon_ is é o processo persistente que se encarrega de construir, executar e distribuir os Docker _containers_. É também conhecido como Docker _Engine_ ou Docker _Server_.

Em uma instalação linux típica, o cliente Docker, o Docker _Deamon_ e os containers rodam no mesmo _host_. Também é possível conectar um cliente Docker a um _Deamon_ remoto.

Entretanto, não é possível rodar o _Daemon_ nativamente no OS X ou no Windows, pois ele exige funcionalidades específicas do kernel Linux. Por isso, em uma instalação OS X ou Windows, o Docker _Daemon_ roda dentro de uma Docker _machine_ (Linux VM específica para a execução do Docker _Deamon_ no OS X ou no Windows).