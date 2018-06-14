Welcome to the Messages_Project wiki!

table messages
String message_id
String name
String message

kh.web.controller 
 : FrontController

kh.web.messagesDAO
 : MessagesDAO

public int insertData(MessagesDTO DTO);
public List<MessagesDTO> selectData();

kh.web.messagesDTO
 : MessagesDTO

Webcontens
 : index.jsp
  -> <button id=input> :: input.jsp
  -> <button id=output> :: output.jsp 

 : input.jsp 
  -> <input text name=id>
     <input text name=name>
     <input text name=message>
     <button id=insert>
     <button id=return>

복희 : controller :: int insert_result = int insertData()
                       request.setAttribute("insert_result", insert_result);
                  :: List list = selectData()
                         request.setAttribute("select_result", insert_result);


웅래 : index.jsp <button id = output> -> output.do
 / input.jsp -> input.do
 / ouput.jsp 
희영 : dto dao



