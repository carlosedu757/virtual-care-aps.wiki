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
 <li>CDU005 - </li> 
  <ul>
   <li></li>
  </ul>
 <li>CDU006 - </li> 
  <ul>
   <li></li>
  </ul>
 <li>CDU007 - </li>
  <ul>
   <li></li>
  </ul> 
 <li>CDU008 - </li> 
  <ul>
   <li></li>
  </ul>
</ul>

<h1>Casos de Uso Resumidos</h1>

<ul>
 <li>CDU009 - </li> 
  <ul>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
  </ul>
 <li>CDU010 - </li> 
  <ul>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
  </ul>
 <li>CDU011 - </li>
  <ul>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
  </ul> 
 <li>CDU012 - </li> 
  <ul>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
  </ul>
</ul>

* ### Agendar Consulta Médica Online:
<p>Ator: Paciente</p>
<p>Descrição: O paciente inicia o processo de agendamento de uma consulta médica online. Ele seleciona a data e horário desejados, escolhe a especialidade médica e o profissional de saúde, se aplicável. O sistema verifica a disponibilidade e confirma o agendamento.</p>
<p>Tratamento de Devolução: O sistema verifica a disponibilidade, e então se a data e horário estiverem disponíveis, o sistema confirma o agendamento e envia uma confirmação por e-mail ao paciente. Se a data e horário não estiverem disponíveis, o sistema notifica o paciente e oferece opções alternativas.</p>

* ### Realizar Consulta Médica Online:
<p>Ator: Paciente, Médico</p>
<p>Descrição: O paciente e o médico participam de uma consulta médica online por meio de vídeoconferência. O paciente pode discutir sintomas, fazer perguntas e o médico pode fazer diagnósticos, prescrever tratamentos ou solicitar exames.</p>
<p>Tratamento de Devolução: O sistema inicia a vídeoconferência e fornece uma plataforma de comunicação. Durante a consulta, o sistema registra a interação, incluindo notas médicas e prescrições. Após a consulta, o sistema armazena a gravação da vídeoconferência e as informações relevantes no histórico médico do paciente.</p>

* ### Acesso a Resultados de Exames:
<p>Ator: Paciente</p>
<p>Descrição: O paciente acessa os resultados de exames laboratoriais ou de imagem realizados. Ele visualiza os resultados e pode receber explicações detalhadas do médico. O sistema garante a segurança e confidencialidade dos dados médicos.</p>
<p>Tratamento de Devolução: O sistema verifica a autenticação do paciente e exibe os resultados dos exames, com opções para download.</p>

* ### Solicitar Prescrição Médica Eletrônica:
<p>Ator: Paciente</p>
<p>Descrição: O paciente solicita uma prescrição médica eletrônica para medicamentos. Ele fornece as informações necessárias, como nome do medicamento e dosagem. O médico avalia a solicitação e emite a prescrição eletrônica, que fica disponível para o paciente.</p>
<p>Tratamento de Devolução: O médico avalia a solicitação e verifica o histórico médico do paciente. Se a solicitação for aprovada, o sistema emite a prescrição eletrônica, que pode ser acessada e impressa pelo paciente.</p>

* ### Consulta de Especialidades Médicas:
<p>Ator: Paciente</p>
<p>Descrição: O paciente pode agendar consultas online com especialistas em áreas como cardiologia, dermatologia, ginecologia, entre outras. Ele escolhe a especialidade desejada e agenda a consulta com um especialista.</p>
<p>Tratamento de Devolução: O sistema apresenta uma lista de especialistas disponíveis nessa especialidade. O paciente escolhe um especialista e agenda a consulta. O sistema confirma o agendamento e envia uma confirmação por e-mail ao paciente.</p>
***

***
1. 1. 1. > > 1. * 