# CSAT (Customer Satisfaction Score)

El `Customer Satisfaction Score` (CSAT) es una métrica cuantitativa utilizada para medir el nivel de satisfacción de un cliente con una interacción, producto o servicio específico. Su principal fortaleza reside en su simplicidad y su capacidad para capturar un sentimiento inmediato y contextual.

---

## 1. Anatomía de la Métrica

Técnicamente, CSAT se compone de tres elementos fundamentales: la pregunta, la escala de respuesta y la fórmula de cálculo.

### a. La Pregunta Fundamental

La pregunta debe ser directa, inequívoca y estar anclada a una experiencia concreta. La formulación canónica es:

> **"¿Qué tan satisfecho/a estás con [interacción específica]?"**

Donde `[interacción específica]` es el punto de contacto que se desea medir. Ejemplos:
* "...el proceso de compra que acabas de completar?"
* "...la ayuda que recibiste de nuestro agente de soporte?"
* "...la nueva funcionalidad de 'Exportar a PDF'?"

### b. La Escala de Respuesta

Aunque existen variaciones, la escala más estandarizada y recomendada es la **escala Likert de 5 puntos**:

* **1:** Muy insatisfecho/a
* **2:** Insatisfecho/a
* **3:** Neutral
* **4:** Satisfecho/a
* **5:** Muy satisfecho/a

Otras escalas comunes incluyen 1-3, 1-7 o incluso escalas no numéricas (caras tristes/felices), pero la de 5 puntos ofrece un buen equilibrio entre granularidad y simplicidad para el usuario.

### c. El Cálculo

El cálculo del CSAT se enfoca exclusivamente en las respuestas positivas. Se considera una respuesta como "satisfecha" si el usuario selecciona las dos opciones más altas de la escala (en una escala de 5 puntos, serían los valores **4 y 5**).

La fórmula matemática es:

$$
CSAT = \frac{\text{Número de respuestas 'Satisfechas' (4 y 5)}}{\text{Número total de respuestas recibidas}} \times 100
$$

El resultado es un porcentaje que representa la proporción de clientes satisfechos.

**Ejemplo:**
Si se reciben 200 respuestas a una encuesta CSAT:
* 100 personas responden "5 - Muy satisfecho/a"
* 50 personas responden "4 - Satisfecho/a"
* 30 personas responden "3 - Neutral"
* 20 personas responden "2 - Insatisfecho/a"
* 0 personas responden "1 - Muy insatisfecho/a"

El cálculo sería:
* Respuestas satisfechas = 100 + 50 = 150
* Respuestas totales = 200
* CSAT = (150 / 200) * 100 = **75%**

---

## 2. Implementación Técnica

La implementación efectiva de CSAT requiere una estrategia sobre los puntos de activación (triggers) y los canales de recolección.

### a. Cuándo Medir (Triggers Transaccionales)

CSAT es una métrica **transaccional**. Mide la satisfacción en un punto específico del *customer journey*, no la lealtad general (para eso se usa [[NPS]]). Los triggers de implementación más efectivos son:

* **Post-Interacción de Soporte:** Inmediatamente después de cerrar un ticket de soporte vía chat, email o llamada.
* **Post-Compensación:** Después de que un usuario completa una transacción clave (ej. compra, suscripción, reserva).
* **Después del Uso de una Funcionalidad Clave:** Tras la primera o n-ésima vez que un usuario interactúa con una nueva funcionalidad crítica.
* **Post-Onboarding:** Al finalizar el flujo de bienvenida de un nuevo usuario para medir la efectividad del mismo.

### b. Canales de Recolección

* **Widgets In-App/Web:** Modales o banners no intrusivos que aparecen después de una acción. Tienen la tasa de respuesta más alta debido al contexto inmediato.
* **Email:** Encuestas enviadas por correo electrónico. Menos intrusivas pero con menor tasa de respuesta. Requieren un delay estratégico (ej. 1 hora después de la interacción).
* **SMS:** Efectivo para servicios donde la interacción principal es móvil.
* **Terminales Físicos:** En entornos retail, para medir la experiencia en tienda.

### c. Ejemplo de Lógica de Implementación (Python)

Este script muestra cómo calcular el score y clasificar los resultados.

```python
def analyze_csat_responses(responses: list[int], scale_max: int = 5) -> dict:
    """
    Calcula el CSAT score y distribuye las respuestas.
    
    Args:
        responses: Una lista de respuestas numéricas (enteros).
        scale_max: El valor máximo de la escala (ej. 5 para una escala 1-5).

    Returns:
        Un diccionario con el score y el conteo de cada categoría.
    """
    if not responses:
        return {"csat_score": 0, "total_responses": 0, "distribution": {}}

    # Se consideran satisfechas las respuestas en los dos valores más altos.
    satisfied_threshold = scale_max - 1
    
    satisfied_count = sum(1 for r in responses if r >= satisfied_threshold)
    total_count = len(responses)
    
    csat_score = (satisfied_count / total_count) * 100 if total_count > 0 else 0
    
    # Calcular la distribución de respuestas para un análisis más profundo.
    distribution = {i: responses.count(i) for i in range(1, scale_max + 1)}
    
    return {
        "csat_score": round(csat_score, 2),
        "total_responses": total_count,
        "satisfied_responses": satisfied_count,
        "distribution": distribution
    }

# Ejemplo de uso:
survey_data = [5, 4, 5, 5, 4, 3, 5, 4, 2, 5, 4, 4, 3]
analysis = analyze_csat_responses(survey_data)
print(analysis)
# Output: {'csat_score': 84.62, 'total_responses': 13, 'satisfied_responses': 11, 'distribution': {1: 0, 2: 1, 3: 2, 4: 5, 5: 5}}