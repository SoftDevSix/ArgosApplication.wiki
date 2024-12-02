<h2><strong>Endpoint: POST Project Rules</strong></h2>
<h3><strong>Descripción</strong></h3>
<p>Este endpoint permite guardar las reglas de configuración relacionadas con la cobertura del proyecto y la calificación del código. Además, incluye información básica sobre el proyecto como el nombre y la descripción.</p>
<hr>
<h3><strong>URL</strong></h3>
<p><strong>POST</strong> <code inline="">/project/{projectId}</code></p>
<hr>
<h3><strong>Parámetros del Body (JSON)</strong></h3>

Parámetro | Tipo | Requerido | Descripción
-- | -- | -- | --
projectName | String | Sí | Nombre del proyecto.
projectDescription | String | No | Breve descripción del proyecto.
projectCoverage | Boolean | Sí | Define si la cobertura del proyecto está habilitada (true) o deshabilitada (false).
minimumCoverage | Float | Sí | Porcentaje mínimo de cobertura requerido para el proyecto.
codeRating | Boolean | Sí | Define si la calificación de código está habilitada (true) o deshabilitada (false).
minimumRating | String | Sí | Calificación mínima aceptada para el código (valores permitidos: A, B, C, D).


<hr>
<h3><strong>Ejemplo de Solicitud (Curl)</strong></h3>
<pre><code class="language-bash">curl -X POST "http://localhost:8080/project/{projectId}" \
-H "Content-Type: application/json" \
-d '{
  "projectName": "My Awesome Project",
  "projectDescription": "Este proyecto utiliza SonarQube para asegurar calidad de código.",
  "projectCoverage": true,
  "minimumCoverage": 80.5,
  "codeRating": true,
  "minimumRating": "B"
}'
</code></pre>
<hr>
<p>Esta documentación cubre todos los parámetros solicitados, los campos adicionales, y el comportamiento esperado del endpoint.</p></body></html>