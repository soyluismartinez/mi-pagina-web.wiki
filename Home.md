Welcome to the mi-pagina-web wiki!
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Reciclaje en Acapulco, Guerrero</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
            margin: 0;
            padding: 0;
            color: #333;
        }
        
        header {
            background-color: #4caf50;
            color: #fff;
            padding: 20px;
            text-align: center;
        }

        header img {
            width: 100px;
            height: auto;
            margin-right: 10px;
            vertical-align: middle;
        }
        
        nav {
            background-color: #007bff;
            color: #fff;
            padding: 10px;
            text-align: center;
        }
        
        nav a {
            color: #fff;
            text-decoration: none;
            margin: 0 10px;
            transition: color 0.3s;
        }
        
        nav a:hover {
            color: #f9f9f9;
        }
        
        section {
            padding: 20px;
            background-color: #fff;
            margin-bottom: 20px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }
        
        section h2 {
            color: #007bff;
            border-bottom: 2px solid #007bff;
            padding-bottom: 10px;
            margin-bottom: 20px;
        }
        
        section p {
            line-height: 1.6;
        }
        
        section img {
            max-width: 100%;
            height: auto;
            margin-bottom: 20px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }
        
        footer {
            background-color: #333;
            color: #fff;
            text-align: center;
            padding: 10px;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
        
        .comment-box {
            background-color: #fff;
            padding: 20px;
            margin-top: 20px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }
        
        .comment-box h2 {
            margin-bottom: 10px;
        }
        
        .comment-box form textarea {
            width: 100%;
            margin-bottom: 10px;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
        }
        
        .comment-box form button {
            padding: 10px 20px;
            background-color: #007bff;
            color: #fff;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        
        .comment-box form button:hover {
            background-color: #0056b3;
        }
        
        .comments {
            margin-top: 20px;
        }
        
        .comment {
            margin-bottom: 20px;
            padding: 10px;
            background-color: #f9f9f9;
            border: 1px solid #ccc;
            border-radius: 5px;
        }
        
        .visit-counter {
            text-align: center;
            margin-bottom: 20px;
            color: #007bff;
        }
    </style>
</head>
<body>
    <header>
        <img src="https://w7.pngwing.com/pngs/869/382/png-transparent-waste-management-recycling-municipal-solid-waste-consultant-recycle-bin-miscellaneous-leaf-company-thumbnail.png">
        <h1>Reciclaje en Acapulco, Guerrero</h1>
    </header>
    
    <nav>
        <a href="#beneficios">Beneficios</a>
        <a href="#proceso">Proceso de Reciclaje</a>
        <a href="#lugares-reciclaje">Lugares de Reciclaje</a>
        <a href="#contacto">Contacto</a>
    </nav>
    
    <section id="beneficios" style="background-color: #dff0d8;">
        <h2>Beneficios del Reciclaje</h2>
        <p>El reciclaje es una práctica esencial para proteger nuestro medio ambiente. Al reciclar, contribuimos a la conservación de los recursos naturales, reducimos la contaminación y ayudamos a combatir el cambio climático.</p>
        <img src="https://www.raeeandalucia.es/sites/default/files/images/beneficios-economicos2.jpg" alt="Beneficios del reciclaje"Beneficios del reciclaje">
    </section>
    
    <section id="proceso" style="background-color: #d9edf7;">
        <h2>Proceso de Reciclaje</h2>
        <p>El proceso de reciclaje comprende varias etapas, que incluyen la recolección, la clasificación, el procesamiento y la fabricación de nuevos productos. Es importante separar adecuadamente los materiales reciclables para facilitar su reciclaje.</p>
        <img src="https://static.wixstatic.com/media/612e95_0bcf8cbef99045daa05c9951a732f298.gif" alt="Proceso de reciclaje">
    </section>
    
    <section id="lugares-reciclaje" style="background-color: #fcf8e3;">
        <h2>Lugares de Reciclaje en Acapulco, Guerrero</h2>
        <p>En Acapulco, existen varios puntos donde puedes llevar tus materiales reciclables. Algunos de ellos son:</p>
        <ul>
            <li><a href="https://www.economiaacapulco.gob.mx/ciudadanos/reciclaje">Programa de Reciclaje Acapulco</a></li>
            <li><a href="https://www.seay.org.mx/reciclaje/">Reciclaje SEAY</a></li>
            <li><a href="https://www.reciclajeacapulco.com/">Reciclaje Acapulco</a></li>
        </ul>
        <img src="https://i0.wp.com/viajerodemexico.com/wp-content/uploads/2019/03/Pez-Contenedor.jpg?w=700&ssl=1"alt=" alt="Lugares de reciclaje en Acapulco">
    </section>
    
    <section id="contacto" class="comment-box" style="background-color: #f2dede;">
        <h2>Comentarios</h2>
        <form id="comment-form">
            <textarea name="comment" id="comment" cols="30" rows="5" placeholder="Escribe tu comentario aquí"></textarea>
            <button type="submit">Enviar</button>
        </form>
        <div class="comments" id="comments-container">
            <!-- Aquí se cargarán los comentarios -->
        </div>
    </section>

    <div class="visit-counter">
        <p>Visitas: <span id="visit-count">0</span></p>
    </div>
    
    <footer style="background-color: #343a40;">
        <p style="color: #fff;">&copy;  Página sobre Reciclaje LUIS MARTINEZ Y ARIANA MARTINEZ - Acapulco, Guerrero</p>
    </footer>

    <script>
        function guardarComentario(comment) {
            let comments = JSON.parse(localStorage.getItem('comments')) || [];
            comments.push(comment);
            localStorage.setItem('comments', JSON.stringify(comments));
        }

        function cargarComentarios() {
            let comments = JSON.parse(localStorage.getItem('comments')) || [];
            let commentsContainer = document.getElementById('comments-container');
            commentsContainer.innerHTML = '';
            comments.forEach(comment => {
                let div = document.createElement('div');
                div.classList.add('comment');
                div.innerHTML = `
                    <p>${comment}</p>
                    <span>Por: Usuario</span>
                `;
                commentsContainer.appendChild(div);
            });
        }

        cargarComentarios();

        document.getElementById('comment-form').addEventListener('submit', function(event) {
            event.preventDefault();
            let commentInput = document.getElementById('comment');
            let commentText = commentInput.value.trim();
            if (commentText !== '') {
                guardarComentario(commentText);
                cargarComentarios();
                commentInput.value = '';
            }
        });

        function actualizarContadorVisitas() {
            let visitCount = localStorage.getItem('visitCount');
            visitCount = visitCount ? parseInt(visitCount) + 1 : 1;
            localStorage.setItem('visitCount', visitCount);
            document.getElementById('visit-count').textContent = visitCount;
        }

        actualizarContadorVisitas();

    </script>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Contador de Visitas</title>
<script>
  // Función para obtener y actualizar el contador de visitas
  function actualizarContador() {
    // Obtener el contador actual almacenado en localStorage
    var contador = localStorage.getItem('contador');
    
    // Verificar si el contador existe en localStorage
    if (contador === null) {
      // Si no existe, establecer el contador en 1
      contador = 1;
    } else {
      // Si existe, incrementar el contador en 1
      contador = parseInt(contador) + 1;
    }
    
    // Guardar el contador actualizado en localStorage
    localStorage.setItem('contador', contador);
    
    // Mostrar el contador en el elemento con el id "contador"
    document.getElementById('contador').innerText = contador;
  }
  
  // Llamar a la función actualizarContador al cargar la página
  window.onload = function() {
    actualizarContador();
  };
</script>
</head>
<body>
<h1>1</h1>
<p>Esta página ha sido visitada <span id="contador"></span> veces.</p>
<script>
  // Llamar a la función actualizarContador cada vez que la página se cargue
  actualizarContador();
</script>
</body>
</html>
   
</body>
</html>
