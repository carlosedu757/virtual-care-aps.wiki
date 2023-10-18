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
 <li><h3>CDU005 - Segunda Opinião Médica</h3></li> 
  <ul>
   <li>Este caso de uso permite ao paciente buscar uma segunda opinião médica sobre um diagnóstico ou plano de tratamento existente. O paciente inicia o processo enviando informações relevantes, como relatórios médicos, histórico de tratamento e detalhes sobre a condição. O sistema encaminha essas informações para um especialista médico adequado para avaliação. O especialista revisa as informações e fornece uma avaliação detalhada, incluindo uma segunda opinião sobre o diagnóstico, tratamento e possíveis alternativas. A avaliação do especialista é enviada de volta ao paciente por meio do sistema. O paciente tem a oportunidade de discutir a segunda opinião com seu médico atual e tomar decisões informadas sobre seu tratamento. Esse caso de uso oferece ao paciente a tranquilidade de procurar aconselhamento 
 dicional quando necessário e ajuda a tomar decisões informadas sobre sua saúde.</li>
  </ul>
 <li><h3>CDU006 - Acesso a Recursos Educacionais em Saúde</h3></li> 
  <ul>
   <li>O sistema oferece uma seção dedicada a recursos educacionais em saúde, projetada para informar e educar o paciente sobre uma variedade de tópicos relacionados à saúde e ao bem-estar. Os recursos incluem artigos escritos por profissionais de saúde, vídeos explicativos, infográficos e documentos informativos. Os tópicos abordados nos recursos podem variar desde prevenção de doenças, hábitos alimentares saudáveis, exercícios, dicas de sono, até informações sobre condições médicas específicas. O paciente pode explorar livremente os recursos, escolher tópicos de interesse e acessar informações confiáveis e baseadas em evidências para melhorar sua compreensão da saúde e do autocuidado. A seção de recursos educacionais visa capacitar o paciente a tomar decisões informadas sobre sua saúde e promover um estilo de vida saudável.</li>
  </ul>
 <li><h3>CDU007 - </h3></li> 
  <ul>
   <li></li>
  </ul> 
 <li><h3>CDU008 - </h3></li> 
  <ul>
   <li></li>
  </ul>
</ul>

<h1>Casos de Uso Resumidos</h1>

<ul>
 <li><h3>CDU009 - Agendar Consulta com Especialista</li> 
  <ul>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
  </ul>
 <li><h3>CDU010 - Participar de Consulta Médica de Dermatologia Online</h3></li> 
  <ul>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
  </ul>
 <li><h3>CDU011 - Acesso a Resultados de Exames de Sangue</li> 
  <ul>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
  </ul> 
 <li><h3>CDU012 - CDU004 - Solicitar Prescrição Médica Eletrônica para Medicamento </h3></li> 
  <ul>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
   <li></li>
  </ul>
</ul>