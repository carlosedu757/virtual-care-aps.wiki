<h1>Casos de Uso Completos</h1>
<ul>
 <li><h3>CDU001 - Agendar Consulta com Especialista</h3></li> 
  <ul>
   <li><b>Pré-Requisito</b>: 
    <ul>
     <li>Agendar Consulta com Especialista</li>
     <li>Existem especialistas em cardiologia disponíveis para agendamento.</li>
    </ul>
   </li>
   <li><b>Ator principal</b>: 
    <ul>
     <li>Paciente</li>
    </ul>
   </li>
   <li><b>Interessados</b>: 
    <ul>
     <li>Paciente</li>
     <li>Sistema de Consultas Online</li>
     <li>Especialistas</li>
    </ul>
   </li>
   <li><b>Garantia de sucesso</b>: 
    <ul>
     <li>O agendamento é concluído com sucesso.</li>
     <li>O paciente recebe uma confirmação por e-mail.</li>
    </ul>
   </li>
   <li><b>Fluxo Principal</b>: 
    <ol type=1>
     <li>O paciente inicia o processo de agendamento.</li>
     <li>O sistema exibe uma lista de especialidades médicas e o paciente seleciona algo como "Cardiologia."</li>
     <li>O sistema apresenta uma lista de especialistas em cardiologia disponíveis.</li>
     <li>O paciente escolhe um especialista.</li>
     <li>O paciente insere a data e horário desejados.</li>
     <li>O sistema verifica a disponibilidade do especialista e da agenda do paciente.</li>
     <li>Se a data e horário estiverem disponíveis, o sistema confirma o agendamento.</li>
     <li>O sistema envia uma confirmação por e-mail ao paciente.</li>
    </ol>
   </li>
   <li><b>Fluxo Alternativo</b>: 
    <ol type=1>
     <li>Se a data e horário escolhidos pelo paciente não estiverem disponíveis, o sistema notifica o paciente e oferece opções alternativas.</li>
    </ol>
   </li>
  </ul>
 <li><h3>CDU002 - Participar de Consulta Médica de Dermatologia Online</h3></li> 
  <ul>
   <li><b>Pré-Requisito</b>: 
    <ul>
     <li>Paciente e médico estão autenticados no sistema.</li>
     <li>A consulta foi previamente agendada.</li>
    </ul>
   </li>
   <li><b>Ator principal</b>: 
    <ul>
     <li>Paciente</li>
     <li>Médico</li>
    </ul>
   </li>
   <li><b>Interessados</b>: 
    <ul>
     <li>Paciente</li>
     <li>Sistema de Consultas Online</li>
     <li>Médico</li>
    </ul>
   </li>
   <li><b>Garantia de sucesso</b>: 
    <ul>
     <li>A consulta online é realizada com sucesso.</li>
     <li>Informações relevantes são registradas no histórico médico do paciente.</li>
    </ul>
   </li>
   <li><b>Fluxo Principal</b>: 
    <ol type=1>
     <li>Paciente e médico acessam a consulta online, utilizando a plataforma de vídeoconferência do sistema.</li>
     <li>Paciente e médico discutem problemas de pele, tratamentos e outros tópicos relacionados à dermatologia.
</li>
     <li>O médico pode prescrever tratamentos e registrar notas médicas.
</li>
     <li>Após a consulta, o sistema armazena a gravação da vídeoconferência e as informações relevantes no histórico médico do paciente.</li>
    </ol>
   </li>
  </ul>
 <li><h3>CDU003 - Acesso a Resultados de Exames de Sangue</h3></li>
  <ul>
   <li><b>Pré-Requisito</b>: 
    <ul>
     <li>Paciente está autenticado no sistema.</li>
     <li>Os resultados dos exames de sangue estão disponíveis.</li>
    </ul>
   </li>
   <li><b>Ator principal</b>: 
    <ul>
     <li>Paciente</li>
    </ul>
   </li>
   <li><b>Interessados</b>: 
    <ul>
     <li>Paciente</li>
     <li>Sistema de Consultas Online</li>
    </ul>
   </li>
   <li><b>Garantia de sucesso</b>: 
    <ul>
     <li>O paciente acessa com sucesso os resultados dos exames de sangue.</li>
    </ul>
   </li>
   <li><b>Fluxo Principal</b>: 
    <ol type=1>
     <li>O paciente seleciona "Resultados de Exames" no sistema.</li>
     <li>O sistema verifica a autenticação do paciente.</li>
     <li>O sistema exibe os resultados dos exames de sangue.</li>
     <li>O paciente pode visualizar e fazer o download dos resultados.</li>
    </ol>
   </li>
  </ul>
 <li><h3>CDU004 - Solicitar Prescrição Médica Eletrônica para Medicamento</h3></li> 
  <ul>
   <li><b>Pré-Requisito</b>: 
    <ul>
     <li>Paciente está autenticado no sistema.</li>
     <li>O pedido de prescrição foi enviado.</li>
    </ul>
   </li>
   <li><b>Ator principal</b>: 
    <ul>
     <li>Paciente</li>
    </ul>
   </li>
   <li><b>Interessados</b>: 
    <ul>
     <li>Paciente</li>
     <li>Sistema de Consultas Online</li>
     <li>Médico</li>
    </ul>
   </li>
   <li><b>Garantia de sucesso</b>: 
    <ul>
     <li>A solicitação de prescrição é processada com sucesso.</li>
     <li>O paciente pode acessar a prescrição eletrônica.</li>
    </ul>
   </li>
   <li><b>Fluxo Principal</b>: 
    <ol type=1>
     <li>O sistema recebe a solicitação de prescrição.</li>
     <li>O médico insere os detalhes do medicamento desejado no sistema.</li>
     <li>O sistema encaminha a solicitação para o médico.</li>
     <li>O médico avalia a solicitação, considera o histórico médico do paciente e aprova a prescrição eletrônica.</li>
     <li>O sistema emite a prescrição eletrônica, que fica disponível para o paciente acessar e imprimir.</li>
    </ol>
   </li>
  </ul>
</ul>

<h1>Casos de Uso Informais</h1>

<ul>
 <li><h3>CDU001 - Agendar Consulta com Especialista</h3></li> 
  <ul>
   <li>O paciente abre uma lista de especialidades médicas, clica na especialidade que ele deseja agendar a consulta, insere a data e hora que deseja agendar a consulta no calendário. O sistema verifica a disponibilidade do especialista e, se a data e horário desejados estiverem disponíveis no calendário do médico e o médico confirmar a consulta agendada, o agendamento é confirmado e o paciente recebe uma confirmação por e-mail, juntamente com o link da videoconferência. Em caso de indisponibilidade, o sistema oferece opções alternativas de data e horário, de acordo com a disponibilidade do calendário do médico que o paciente queira se consultar.</li>
  </ul>
 <li><h3>CDU002 - Participar de Consulta Médica de Dermatologia Online</h3></li> 
  <ul>
   <li>O Paciente e o médico acessam o link enviado por o e-mail da videoconferência e se conectam por meio da plataforma de chamadas do próprio sistema para uma consulta de dermatologia online. Durante a consulta, eles discutem problemas de pele, tratamentos e tópicos relacionados à dermatologia, além da avaliação do paciente e seu histórico médico. Após isso, o médico pode fazer prescrições médicas, prescrever tratamentos e fazer anotações. E então, ao fim da consulta, as informações são registradas no histórico médico do paciente, e o mesmo poderá visualizar e posteriormente fazer o download desses dados</li>
  </ul>
 <li><h3>CDU003 - Acesso a Resultados de Exames de Sangue </h3></li> 
  <ul>
   <li>O paciente acessa a plataforma e na guia de exames poderá acessar os resultados dos exames de sangue. Após a autenticação bem-sucedida, o sistema exibe os resultados e permite que o paciente visualize e faça o download dos mesmos.</li>
  </ul> 
 <li><h3>CDU004 - Solicitar Prescrição Médica Eletrônica para Medicamento<h3></li> 
  <ul>
   <li>O paciente envia uma solicitação de prescrição médica eletrônica para um medicamento específico por meio do sistema. O sistema encaminha a solicitação ao médico, que avalia o pedido considerando o histórico médico do paciente. Após a avaliação, o médico aprova a prescrição eletrônica, que fica disponível para o paciente acessar e fazer o download.</li>
  </ul>
</ul>

<h1>Casos de Uso Resumidos</h1>

<ul>
 <li><h3>CDU001 - Agendar Consulta com Especialista</li> 
O paciente escolhe um especialista médico disponível na plataforma e agenda a consulta. Se disponível, a consulta é confirmada pro paciente por e-mail, senão é agendado outro horário recomendado por o sistema.

 <li><h3>CDU002 - Participar de Consulta Médica de Dermatologia Online</h3></li> 
O paciente e o médico participam de uma videoconferência, é feita a consulta e posteriormente é registrado os dados da videoconferência e suas respectivas prescrições médicas indicadas por o profissional. 

 <li><h3>CDU003 - Acesso a Resultados de Exames de Sangue</li> 
O paciente visualiza os dados e resultados do seu respectivo exame de sangue na plataforma, podendo também fazer o download dos dados

 <li><h3>CDU004 - Solicitar Prescrição Médica Eletrônica para Medicamento</h3></li> 
O paciente solicita a prescrição de determinado medicamento, a solicitação é encaminhada para o médico, e com base no histórico médico do paciente, a solicitação de prescrição é liberada ou não. Se liberada, o paciente tem acesso á prescrição médica, podendo fazer o download da mesma.
</ul>