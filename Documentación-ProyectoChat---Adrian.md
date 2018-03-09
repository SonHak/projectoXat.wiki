<html>
 <h1>API AJAXREQUEST </h1>
    <table border="1" class="wikitable" style="border-collapse:collapse;">
<tbody><tr>
<th colspan="3"> POST &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <a rel="nofollow" target="_blank" class="external free" href="http://localhost:8000/api/ajaxRequest">http://localhost:8000/api/ajaxRequest</a>
</th></tr>
<tr>
<th colspan="3"> REQUEST (entrada <i>plain text</i>)
</th></tr>
<tr>
<th> Paràmetre</th>
<th> Valor</th>
<th> Comentari</th></tr>
<tr>
<td> id_user</td>
<td> integer</td>
<td> identificador del usuario dentro de la base de datos</td></tr>
<tr>
<td>fecha</td>
<td>date</td>
<td>Recoge la fecha y hora actual en el momento que se envia el mensaje</td></tr>
<tr>
<td>mensaje</td>
<td>string</td>
<td>mensaje que se envia</td></tr>
<tr>
<td>id_chat</td>
<td>integer</td>
<td>id del chat del barrio en el que se encuentra</td>
</tr>
<tr>
<th colspan="3"> RESPONSE (JSON)
</th></tr>
<tr>
<th> Paràmetre
</th>
<th> Valor
</th>
<th> Acció
</th></tr>
<tr>
<td> status
</td>
<td> fail/done
</td>
<td> 
</td></tr>
<tr>
<td> fail
</td>
<td> textStatus + errorThrown
</td>
<td> Error propio de JQuery
</td></tr>
<tr>
<td>  done
</td>
<td> "consigue insertar"
</td>
<td> muestra un console.log,vacía el campo y llama a la funcion mostrar()
</td></tr></tbody></table>



<h1>API ajaxCategorias </h1>
    <table border="1" class="wikitable" style="border-collapse:collapse;">
<tbody><tr>
<th colspan="3"> POST &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <a rel="nofollow" target="_blank" class="external free" href="localhost:8000/api/ajaxCategorias">localhost:8000/api/ajaxCategorias</a>
</th></tr>
<tr>
<th colspan="3"> REQUEST (entrada <i>plain text</i>)
</th></tr>
<tr>
<th> Paràmetre</th>
<th> Valor</th>
<th> Comentari</th></tr>
<tr>
<td> $categoria</td>
<td> string </td>
<td> String que contiene el nombre de la categoria </td></tr>

<tr>
<th colspan="3"> RESPONSE (JSON)
</th></tr>
<tr>
<th> Paràmetre
</th>
<th> Valor
</th>
<th> 
   comentari
</th></tr>
<tr>
<td> status
</td>
<td> fail/done
</td>
<td> 
</td></tr>
<tr>
<td>  fail
</td>
<td> textStatus + errorThrown
</td>
<td> Error propio de JQuery
</td></tr>
<tr>
<td>mensaje</td>
<td>[
    {
        "categoria": "hola",
        "created_at": "2018-03-05 15:21:21",
        "desc": "eyyyyy",
        "id": 1,
        "imagen": "App/storage/phpWWa3pc",
        "importante": 0,
        "titulo": "prueba numero 2",
        "updated_at": "2018-03-05 15:21:21"
    }]</td>
<td>json con las noticias</td>
</tr>
<tr>
<td>  done
</td>
<td> "consigue categoria"
</td>
<td> muestra mensaje si consigue enseñar
</td></tr></tbody></table>


</html>