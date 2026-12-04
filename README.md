# Gestión del conocimiento · Fitmesh

Base de conocimiento reutilizable del equipo: aquí viven las decisiones, errores, lecciones y guías, para consultarlas desde cualquier proyecto (D-008). Nace en el proyecto *Sistema Escalable de Asignación de Rutinas Multidisciplinarias*. La estrategia completa está en Confluence, espacio GDP, página *Gestión del Conocimiento*.

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `decisiones/` | Registros D-nnn: qué se decidió, alternativas y motivo |
| `errores/` | Registros E-nnn: síntoma, causa raíz, solución y prevención |
| `lecciones/` | Registros L-nnn: qué pasó, qué aprendimos y qué recomendamos |
| `reuniones/` | Los registros de reuniones se llevan en Confluence (D-008) |
| `guias/` | Guías técnicas reutilizables |
| `plantillas/` | Una plantilla por tipo de registro |
| `scripts/` | Validación de los registros |

## Cómo se agrega un registro

1. Una persona pasa la transcripción, el ticket o el pull request a un asistente de IA con la instrucción de la sección 9 de la estrategia.
2. El asistente devuelve borradores con la plantilla que corresponde. Se suben en una rama `registro/<id>` y se abre un pull request.
3. Una persona **distinta del autor** revisa: corrige nombres y términos, comprueba que no haya datos inventados y asigna la confidencialidad.
4. El chequeo automático (`scripts/validar_registros.py`) verifica los campos obligatorios, que autor y revisor sean distintos y que solo haya registros de nivel `equipo`.
5. Con la aprobación del revisor se fusiona. Desde ese momento el registro es vigente.

## Cómo se busca

1. Escribir una palabra clave o etiqueta en el buscador de GitHub, dentro de este repositorio (por ejemplo, *base de datos*).
2. Abrir el registro y revisar que su estado sea `vigente`.
3. Si no aparece ningún registro, no consta.

## Reglas

- Nada se borra: lo que deja de valer pasa a `obsoleto` y se enlaza al registro que lo reemplaza.
- El repositorio es público: solo se suben registros de nivel `equipo`. Los de nivel `restringido` o `rojo` (credenciales, datos personales, acuerdos confidenciales) **no se suben**.
- Todo se escribe en español (D-006).
- Si no hay un registro sobre un tema, la consulta debe responder «no consta».
- El agente de IA solo puede crear ramas y pull requests; nunca aprueba ni fusiona.
