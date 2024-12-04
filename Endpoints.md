<h1>Documentación de API</h1>
<h2>Get Project Coverage</h2>
<pre><code>GET /coverage/project/{projectId}</code></pre>
/coverage/{project-id}
<p>Returns the project Result of test coverage and static analysis.</p>
<h3>Response</h3>
<pre><code>
{
    "projectStatus": "PASSED",
    "coverage": {
        "actualCoverage": 80.56,
        "requiredCoverage": 80.56
    },
    "rating": {
        "actualRating": "B",
        "requiredCodeRating": "B"
    }
}
</code></pre>
<p>projectStatus: This is the status of the project, it is defined with the actual results and the expected results</p>
<p>actualCoverage: This is the actual coverage of the projec, obtained of the test coverage service</p>
<p>projectStatus: This is the actual rating of the project obtained of the static analysis service</p>


<h3>Respuestas</h3>
<h4>200 OK</h4>
<ul>
<li><strong>Descripción</strong>: La solicitud fue exitosa y la respuesta contiene la información sobre la cobertura del proyecto.</li>
<li><strong>Cuerpo de la Respuesta</strong>: Se devuelve un objeto JSON con los detalles de cobertura.</li>
</ul>
<h3>Errores Comunes</h3>
<ul>
<li><strong>404 - Not Found</strong>: El proyecto con el projectId proporcionado no existe.</li>
<li><strong>500 - Internal Server Error</strong>: Error en el servidor al procesar la solicitud.</li>
</ul>
<h2>Get Project Information</h2>
<h3>Descripción</h3>
<p>Este endpoint devuelve información detallada sobre un proyecto específico, incluyendo su nombre y descripción.</p>
<h3>URL</h3>
<pre><code>GET /coverage/project/description/{id}
</code></pre>
<h3>Parámetros</h3>
<ul>
<li><strong>id</strong> (Path Parameter):<br>
El identificador único (UUID) del proyecto cuya información se desea obtener. Este parámetro es obligatorio.</li>
</ul>
<h3>Respuesta</h3>
<p>La respuesta será un objeto JSON que contiene la información del proyecto.</p>
<h4>Campos en la Respuesta</h4>

Campo | Tipo | Descripción
-- | -- | --
projectName | String | Nombre del proyecto.
projectDescription | String | Descripción detallada del proyecto.

<h3>Ejemplo de Respuesta</h3>
<pre><code>{
  "projectName": "Argos",
  "projectDescription": "This project uses Argos to ensure code quality"
}
</code></pre>
<h2>Get FIle Coverage</h2>
<h3>Descripción</h3>
<p>Este endpoint devuelve información sobre la cobertura de un archivo, incluyendo el porcentaje de cobertura de las líneas de código y los métodos. </p>
<h3>URL</h3>
<pre><code>GET /coverage/file?path={path}
</code></pre>
<h3>Parámetros</h3>
<ul>
<li><strong>path</strong> (Query Parameter):<br>
El path del archivo para el cual se desea obtener la información de cobertura. Este parámetro es obligatorio.</li>
</ul>
<h3>Respuesta</h3>
<p>La respuesta será un objeto JSON que contiene la información sobre la cobertura del archivo.</p>
<h4>Campos en la Respuesta</h4>

Campo | Tipo | Descripción
-- | -- | --
fileName | String | Nombre del archivo.
pathFile | String | Path completo del archcivo.
linesCode | Integer | Número total de líneas de código en el archivo.
methodCoverage | Long | Porcentaje de cobertura de métodos en el archivo. Ejemplo: 60.00
coveragePercentage | Long | Porcentaje total de cobertura de líneas en el archivo. Ejemplo: 80.00


<h3>Respuestas</h3>
<h4>200 OK</h4>
<ul>
<li><strong>Descripción</strong>: La solicitud fue exitosa y la respuesta contiene la información sobre la cobertura del archivo.</li>
<li><strong>Cuerpo de la Respuesta</strong>: Se devuelve un objeto JSON con los detalles de cobertura.</li>
</ul>
<h4>404 Not Found</h4>
<ul>
<li><strong>Descripción</strong>: Si no se encuentra un archivo con el <code inline="">path</code> proporcionado.</li>
<li><strong>Cuerpo de la Respuesta</strong>: Un mensaje de error que describe el problema.</li>
</ul>
<h3>Errores Comunes</h3>
<ul>
<li><strong>404 - Not Found</strong>: El archivo con el <code inline="">path</code> proporcionado no existe.</li>
<li><strong>500 - Internal Server Error</strong>: Error en el servidor al procesar la solicitud.</li>
</ul>
<h3>Ejemplo de Solicitud</h3>
<pre><code class="language-bash">curl -X GET "http://localhost:8080/coverage/file?path=src/org/example/AppTest"
</code></pre>
<h4>Respuesta:</h4>
<pre><code class="language-json">{
  "fileName": "File2.java",
  "pathFile": "src/org/example/AppTest",
  "linesCode": 100,
  "methodCoverage": 60.00,
  "coveragePercentage": 80.00
  "uncoveredLines": [40, 52, 64]
}
</code></pre>
  <h2>Parámetros</h2>

  <h3>projectCoverageEnabled (boolean)</h3>
  <p>Define si la cobertura del proyecto está habilitada.</p>
  <p><strong>Valor por defecto:</strong> true</p>

  <h3>projectCoverageThreshold (integer)</h3>
  <p>Umbral mínimo de cobertura para el proyecto. Si la cobertura calculada es menor que este valor, el proyecto se considerará fallido.</p>
  <p><strong>Valor por defecto:</strong> 50 (es decir, 50% de cobertura mínima).</p>

  <h3>codeRatingEnabled (boolean)</h3>
  <p>Define si la calificación del código está habilitada.</p>
  <p><strong>Valor por defecto:</strong> true</p>

  <h3>codeRating (string)</h3>
  <p>La calificación del código que debe alcanzarse.</p>
  <p><strong>Valor por defecto:</strong> 'B' (calificación mínima requerida).</p>

  <h3>Ejemplo de Configuración</h3>
  <pre><code class="language-json">{
  "rules": {
    "projectCoverageEnabled": true,
    "projectCoverageThreshold": 50,
    "codeRatingEnabled": true,
    "codeRating": "B"
  }
}
  </code></pre>