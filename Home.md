Welcome to the Mergulhão wiki!

Para ter acesso ao arquivo de modelagem 3D do veículo no OnShape acesse o link: https://cad.onshape.com/documents/96ae5351ab1dba0ef9ee6292/w/da9a80516ddb205a94226402/e/22e2710b028e0511f42f3900?renderMode=0&uiState=63ed93f95466d94f8a57f059

Requisitos para rodar a simulação é necessário obter alguma das seguintes distribuições do ROS: Kinect, Lunar ou Melodic.
- Acesse a documentação das distribuições do ROS em: http://wiki.ros.org/Distributions

Para rodar a simulação é necessário criar uma workspace no ROS e baixar o pacote de simulação UUV Simulator.
- Verifique como criar uma workspace em: http://wiki.ros.org/catkin/Tutorials/create_a_workspace
- Acesse a documentação do UUV Simulator em: https://uuvsimulator.github.io/
- Comando para baixar o pacote na workspace: https://github.com/uuvsimulator/uuv_simulator.git

Após baixar o pacote de simulação, é necessário baixar este repositório na workspace do ROS.

Comando: git clone https://github.com/enriquefarias/Mergulhao.git


Mover a pasta oil_spill para o diretório: ~/catkin_ws/src/uuv_simulator/uuv_gazebo_worlds/models

Mover o arquivo adapted.launch para a pasta: ~/catkin_ws/src/rexrov2/rexrov2_control/launch




*editar cenário para colocação da ilustração da mancha.

Antes de rodar, é necessário rodar na raiz da workspace os comandos: catkin_make e o comando: source devel/setup.bash

Para rodar o pacote de simulação do mergulhão, siga os comandos listados abaixo (abra 4 janelas diferentes no terminal).

- Rodar o mundo no gazebo: roslaunch uuv_gazebo_worlds ocean_waves.launch 
- Incluir o robô na simulação: roslaunch rexrov2_description upload_rexrov2.launch 
- Habilitar o controle do propulsor: roslaunch rexrov2_control start_thruster_manager.launch
- Ativar o propulsor na simulação:   rostopic pub /rexrov2/thruster_manager/input geometry_msgs/Wrench (siga completando com TAB)





