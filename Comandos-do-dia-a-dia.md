**Comandos do dia a dia**

- Exibir configurações do dispositivo <br>
  show run <br>

- Habilitar uso de comandos <br>
  Enable <br>

- Exibir status das portas do Switch <br>
  show ip interface brief <br>

- Exibir status / contado / desconectado das portas do Switch <br>
  show interfaces stats <br>

- Exibir informações completas das Interfaces <br>
  show interfaces <br>

- Exibir a estrutura de ligação de portas e outros dispositivos <br>
  show cdp neighbors

- Exibir status de uma interface especifica. Ignorar os couchetes <br>
  show running-config fast [ 0/01 ] <br>

- Acessar uma interface. Obs: Precisa estar em modo de configuração <br>
  interface gigabitEthernet 0/0 

- Remover ip de uma interface <br>
  no ip add

- Atualizar interface/após setar ip /deixar up
  no shu

- Entrar no modo interface <br>
  int [numero da interface]

- Adicionar IP <br>
  ip add [ip] [mascara]

- Sair do modo de configuração <br>
  end

- Salvar uma alteração enquanto o aparelho estiver ligado<br>
  wr <br>

  ou <br>

  copy run start <br>
 
- Salvar alterações mesmo o dispositivo desligando <br>
  copy running-config startup-config <br>

- Exibir sessãoes ativas no equipamento que você está acessando <br>
  show users <br>

-  Exibir as vlasn e portas <br>
   show vlan brief

-  Exibir as a tabela de associação e portas e dispositivos - [[TOP]] <br>
   show cdp neighbors
