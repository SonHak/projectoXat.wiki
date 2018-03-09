<h1>formularioNoticia</h1>
<table class="wikitable" style="border-collapse:collapse;" border="1">
<tbody>
<tr>
<th colspan="3"> POST &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <a rel="nofollow" target="_blank" class="external free" href="#">http://exemple.com/api/noticiasRequest</a>
</th>
</tr>
<tr>
<th colspan="3"> REQUEST (entrada <i>formulario</i>)
</th></tr>
<tr>
<th> Parametro </th>
<th> Valor </th>
<th> Comentario </th>
</tr>
<tr>
<td> titulo </td>
<td> string </td>
<td> Texto que saldra como titulo de la noticia </td>
</tr>
<tr>
<td> desc </td>
<td> text </td>
<td> Descripcion que ira debajo del titulo </td>
</tr>
<tr>
<td> foto </td>
<td> blob/file </td>
<td> Foto de la noticia </td>
</tr>
<tr>
<td> importnate </td>
<td> tinyint </td>
<td> Marcar si es o no para mostrar en primer puesto </td>
</tr>
<tr>
<td> created_at </td>
<td> date </td>
<td> Guardar la fecha de la subida de la noticia </td>
</tr>
<tr>
<td> categoria </td>
<td> string </td>
<td> Asigna la categoria a la noticia </td>
</tr>
<tr>
<th colspan="3"> RESPONSE </th>
</tr>
<tr>
<th> Parametro </th>
<th> Acción </th>
<th> Comentario </th>
</tr>
<tr>
<td> done </td>
<td> reload de la pagina </td>
<td> Si recarga la pagina significa que ha añadidio correctament la noticia </td>
</tr>
<tr>
<td> fail </td>
<td> Mensaje en la consola: "Error al subir la noticia!" </td>
<td> llista de missatges del canal </td>
</tr>
</tbody>
</table>


<h1>recibirMensajes</h1>
<table class="wikitable" style="border-collapse:collapse;" border="1">
<tbody>
<tr>
<th colspan="3"> POST &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <a rel="nofollow" target="_blank" class="external free" href="#">http://exemple.com/api/recibirMensajes</a>
</th>
</tr>
<tr>
<th colspan="3"> REQUEST (entrada <i>inputs</i>)
</th></tr>
<tr>
<th> Parametro </th>
<th> Valor </th>
<th> Comentario </th>
</tr>
<tr>
<td> user (input id="usuario") </td>
<td> integer </td>
<td> Id del usuario que esta demandando los mensajes </td>
</tr>
<tr>
<td> idChat (input id="idChat") </td>
<td> integer </td>
<td> Id del chat en el que se piden los mensajes </td>
</tr>
<tr>
<th colspan="3"> RESPONSE (JSON)</th>
</tr>
<tr>
<th> Parametro </th>
<th> Valor </th>
<th> Comentario </th>
</tr>
<tr>
<td> id_user </td>
<td> int </td>
<td> Id del usuario creador del mensaje </td>
</tr>
<tr>
<td> name </td>
<td> string </td>
<td> Nombre del usuario que ha creado el mensaje </td>
</tr>
<tr>
<td> mensaje </td>
<td> int </td>
<td> Mensaje del usuario </td>
</tr>
<tr>
<td> fail </td>
<td> Mensaje en la consola: "no recibe nada" </td>
<td> llista de missatges del canal </td>
</tr>
</tbody>
</table>

